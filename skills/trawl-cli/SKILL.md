---
name: trawl-cli
description: Use the `trawl` CLI to manage scraps via @trawlme/cli — listing, creating, running, watching, debugging. Triggers when the user mentions trawl, scraps, scheduled scraping jobs they own, or uses the `trawl` command. Does NOT cover writing the Puppeteer script body (see trawl-scrap-design), authentication flows (see trawl-scrap-account), or local test runs (see trawl-scrap-local-test).
---

# Trawl CLI

The `trawl` CLI is the command-line client for [Trawl](https://trawl.me), a hosted scraping platform. Each scrap is a Puppeteer script that runs on a worker and produces structured data, optionally on a cron schedule.

## When to use this skill

Trigger when the user mentions:
- Trawl, scraps, or trawl.me
- Scheduled scraping jobs they own on Trawl
- The `trawl` CLI command (e.g. `trawl scraps list`)
- Wanting to create / run / inspect a scraping job

Do NOT trigger for generic "scrape this URL" requests with no Trawl context.

## Prerequisites

The user must have `@trawlme/cli` installed:

```bash
npm install -g @trawlme/cli
```

And be authenticated. Auth paths:

1. **Interactive (a human)** — `trawl login` opens the browser to sign in (`@trawlme/cli` 4.1 or later; an older CLI prompts for email/password, so ask the user to upgrade): the user picks an organization there, and the CLI stores a 7-day session that renews itself. It needs a terminal and a browser, so it is not for an agent (with no terminal and no credential passed it exits `2`). The JWT is stored via `conf`; on macOS that's `~/Library/Preferences/trawl-cli-nodejs/`, **not** `~/.config/trawl-cli/` — Conf's `env-paths` dependency hardcodes `Library/Preferences` and ignores XDG. Override the location with `TRAWL_CONFIG_DIR`.
1a. **API key (recommended for an agent)** — `export TRAWL_API_KEY=trawl_xxx`. A `trawl_*` key is created in the Trawl dashboard, sent as `Authorization: Bearer`, scoped and revocable on its own, and wins over `TRAWL_TOKEN` when both are set. It works on the Core commands (`create`/`list`/`get`/`data`/`runs`/`run-info`/`run`/`trigger`/`ping`, including the `--watch` flag on `run`/`trigger`) plus `scraps doctor`/`autofix`/`account status`; `whoami`, `scraps update`/`delete`/`banner`/`snapshot`/`watch` and `scraps account set`/`delete`/`clear-session`/`session …` stay JWT-only (exit `3`, kind `auth`, under a key). The key outranks `TRAWL_TOKEN` and the stored login, so for those commands run without it: `env -u TRAWL_API_KEY trawl scraps update …` after `trawl login`.
2. **Env var** — `export TRAWL_TOKEN=<jwt>` (a human session JWT: expiring, full-privilege; overrides stored token, ideal for CI; `trawl token` also resolves it — see MCP bridge below)
3. **Token flag** — `trawl login --token <jwt>`
4. **Email/password flags** — `trawl login -e <email> -p <password>` (non-interactive; `-p` on the command line is visible in process list/shell history — CI only, prefer the browser sign-in otherwise)

Custom API base: `trawl login --url https://self-hosted.example.com`. Default is `https://api.trawl.me`.

If the user gets `Session expired or invalid. Run: trawl login`, their stored JWT is dead — re-run `trawl login`.

CI-relevant env vars. The first three are per-invocation session overrides — they take precedence over stored config without writing to disk (for normal commands; note `trawl login` itself still persists a token even when `TRAWL_TOKEN` is set):
- `TRAWL_API_KEY` — `trawl_*` API key, the recommended agent credential; wins over `TRAWL_TOKEN`
- `TRAWL_TOKEN` — session JWT, takes precedence over `trawl login`'s stored token
- `TRAWL_API_URL` — API base URL, takes precedence over `trawl login --url`
- `TRAWL_TIMEOUT` — per-request fetch timeout in ms (default 30000; 1380000 for `scraps run`, `data --fresh`, `trigger --wait` (1380000), and 4800000 for `create` (a longer wizard budget) — these hit the server-side scrap-execute/AI-wizard paths, which legitimately run for minutes; this env var still overrides that longer default too, higher or lower — beware: a low global value clamps `create` and triggers the duplicate-on-retry trap described below)
- `DEBUG` — any truthy value prints the full error stack trace to stderr, same effect as the global `--debug` flag

`TRAWL_CONFIG_DIR` is different — it **redirects where the CLI reads and writes** its config file (so `trawl login` persists there). Point it at an ephemeral dir for hermetic runs, e.g. `TRAWL_CONFIG_DIR=$(mktemp -d)`.

## Core commands

All commands accept `--json` (where listed) for machine-readable or pipeable output.

The agent-facing verbs are also top-level: `trawl list / get / run / data / runs / run-info / trigger / whoami / ping / create` (`history` still works as an alias of `runs`) (the `trawl scraps <verb>` paths below still work as aliases; `trawl fetch` no longer exists — the AI-wizard `create` below replaced it).

### Create a scrap from a URL + a prompt (AI wizard — the flagship)

```bash
trawl create https://example.com/products --prompt "track product prices"
trawl create --url https://example.com/products --prompt "track product prices"   # --url alias
```

Optional flags: `--no-autofix` (skip the auto-fix retry on a failed first run), `--json` (raw API payload on stdout), `--url <url>` — an alias of the positional `url` argument, for callers that prefer a named flag. Exactly one URL is required: pass the positional OR `--url`, never neither. Passing both is fine only when they're identical; two *different* URLs is a usage error (exit 2) rather than the CLI silently picking one.

One call: the server generates the extraction code (AI), creates a **persistent, self-healing scrap**, and triggers its first run (auto-fix on failure by default). Requires an api-key scoped `trawl:scraps:create` (or a session JWT). Response: `{ success, scrap, historyId }` — newer servers also send `runId`, the same value (prefer `runId`, fall back to `historyId`).

Critical semantics for agents:
- **Ask the user before running it** — `trawl create` sends the URL + prompt to Trawl, creates a persistent scrap, enables a WEEKLY schedule, and consumes quota (LLM generation + a real run). Obtain explicit user confirmation immediately before executing; never fire it speculatively.
- **NOT idempotent + not instant** — generation + probes + first run legitimately take many minutes (it arms a 4800s ceiling for `create`, far above the 30s default; a global `TRAWL_TIMEOUT` override clamps it). On a client-side timeout the scrap **may still have been created server-side**: run `trawl list` before retrying — a retry creates a DUPLICATE scrap and burns quota.
- **Weekly schedule by default** — a wizard scrap is created with a weekly cron (Monday 07:00 UTC, `0 7 * * 1`); it re-runs and meters every week until you change it (`trawl scraps update <id> --cron <expr>` or `--no-cron`).
- **`success:false` (exit 1) ≠ retry** — the scrap EXISTS; the setup already made its one repair (none with `--no-autofix`) and nothing retries it in the background. Check `trawl data <id>` / `trawl run-info <runId>`, then fix it with `trawl scraps update` or wait for its next scheduled run (which can still self-heal unless autofix is off); never re-run `create`.
- **On success, human mode proves the value** — after a successful first run, `create` prints a small best-effort data sample (item count, field names, one truncated value) below the scrap summary, then `Next step: trawl data <id>` (with `trawl get <id>` noted as the secondary, metadata-only view). The sample is bonus output only: any fetch/parse failure is swallowed silently and never turns a successful create into an error. `--json` is unaffected — it always returns the raw `{ success, scrap, historyId }` payload (plus `runId` on newer servers) with no sample appended.
- Distinct from `trawl scraps create` below (raw Puppeteer script, no AI).

### List scraps

```bash
trawl scraps list                          # human-readable table
trawl scraps list --json                   # JSON array
trawl scraps list --status failure         # filter by last-run status
trawl scraps list --status success
trawl scraps list --status never           # never run
trawl scraps list --status running         # run currently executing (status: null)
trawl scraps list --status regression      # last run succeeded but item count regressed vs baseline
trawl scraps list --unhealthy              # only scraps whose last 3 or more runs failed
trawl scraps list --limit 10               # cap output client-side
trawl scraps list --page 2                 # single-page mode (one 50-row page)
```

> **Pagination:** `list` fetches **all** scraps by default (it auto-paginates internally at 200/page until a short page). `--page N` switches to single-page mode — one 50-row page, no auto-pagination. `--limit N` caps the output client-side. `--limit` and `--page` are mutually exclusive (usage error, exit 2). A non-numeric `--limit`/`--page` value (e.g. `abc`) is also a usage error, exit `2`. Because the default fetches everything, a `jq`-by-title lookup over `list --json` sees every scrap — no page-1 blind spot.

A scrap whose last run is still executing (`status: null` server-side) renders as `running` — a cyan `↻` in the table, matched by `--status running`. A run whose item count regressed vs baseline (`statusDetail: 'regression'`) renders as `regression` — an amber `▼`, matched by `--status regression` — distinct from the red `✗` a genuine failure gets (the write actually succeeded; only the count dropped). `doctor` shows the same distinction as its own amber `● regression` badge instead of bucketing it under `● failed`.

### Inspect a single scrap

```bash
trawl scraps get <id>                      # human-readable
trawl scraps get <id> --json               # full scrap object
trawl scraps data <id> --json              # last run output (the scraped data)
```

`data <id>` defaults to reading the **last persisted run** — read-only, no quota cost. Flags:
- `--fresh` — launches a **new** run instead (consumes execute quota, same cost as `scraps run`). Only reach for this when the caller explicitly needs current data.
- `--errors` — show failure diagnostics inline when the last run failed.
- `--json` — machine-readable output.

**Honest data states:** `[]` is reserved for a genuine zero-item run. Every other outcome is a distinct error envelope instead of a silent empty array — except a regression, which is a degraded *success*, not an error:

| State | Result |
|---|---|
| Genuine zero-item run (incl. a run with `statusDetail: 'empty'`) | `[]`, exit `0` |
| Run in progress (`status: null` — the run is still executing, node persists `{status:null, statusDetail:null, inFlight:true}` the instant a run starts) | error, exit `1`, kind `in_progress` — "Run in progress — retry shortly"; never suggests `--fresh` (the run already holds the server-side lock, so `--fresh` would just 429 against it) |
| Item count regressed vs baseline (`statusDetail: 'regression'`) | the **real, non-empty items** on stdout, exit `0` — plus a stderr warning pointing at `trawl scraps doctor <id>` for diagnosis. The write persisted before the regression was flagged, so treating it as a failure would hide genuine data behind a false negative |
| Scrap has never run | error, exit `4`, kind `not_found` — "Run it first... or pass --fresh" |
| Last run failed (`status: false`, not `empty`, not `regression`) | error, exit `1`, kind `run_failed` — points to `--errors` |
| Rows no longer kept. Trawl keeps the rows of a scrap's last successful run, and what its last two failed, empty or short (`regression`) runs returned; an older run keeps its status, date and row count, but its `data` is `null` — **including an aged-out regression row**, which gets this same envelope instead of fabricated items | error, exit `4`, kind `not_found` |

Never assume "no data" from an empty result without checking the exit code and `kind`.

**`--fresh` regression warning:** like the default persisted-data path (regression row above), `data --fresh` — after the live run finishes, the CLI does a follow-up `GET /api/scraps/:id` and prints a stderr warning pointing at `scraps doctor <id>` if the finalized run regressed vs baseline. It still prints the real items on stdout either way (exit `0`) — the check is best-effort and never gates the actual output. The `load()` response's own embedded `scrap.history[0]` can't be trusted for this. (Ordering caveat: the standalone `GET /api/scraps/:id` read — the one the output-shape section describes — returns `history` newest-first, so `history[0]` is the latest run there. The `load()` *response* embed is the exception: node appends the just-finished run onto the *end* of that array, and the regression flip lands via a raw DB patch issued after the response was already built, so `load()`'s echoed `history[0]` is both stale and not-newest. That's exactly why the CLI issues a fresh `GET` rather than reading `load()`'s embed.)

### Create a scrap

```bash
trawl scraps create -t "Daily prices" -u "https://example.com/products" \
  -d "Tracks product prices on Example.com daily" \
  -r '<puppeteer script>'
```

Flags:
- `-t, --title` (required) — display name
- `-u, --url` — target URL (required); also exposed as `TRAWL.url` in the script
- `-d, --description` — what the scrap does (used by wizard few-shot examples + future marketplace listing)
- `-r, --request` — the Puppeteer script body (must call `returnData(arr)`)
- `--tier tier0..tier4` — request a starting proxy tier (see Proxy tiers below)
- `--json` — output the full scrap object as JSON; a refused tier returns the standard error envelope (kind `refused`) + exit `1` instead (see Proxy tiers below)

For the script body, see the `trawl-scrap-design` skill.

### Update a scrap

```bash
trawl scraps update <id> -t "New title" --cron "0 9 * * *"
trawl scraps update <id> -d "Updated description"           # update what it does
trawl scraps update <id> --no-cron               # disable schedule
trawl scraps update <id> --alert ops@example.com # email on failure
trawl scraps update <id> --no-alert              # disable alerts
trawl scraps update <id> --autofix               # enable AI Fix (auto-repair on failure) — @trawlme/cli@1.11.0+
trawl scraps update <id> --no-autofix            # disable AI Fix
trawl scraps update <id> --digest                # AI summary email on — uses AI balance on each summary; needs a prompt and a recipient (recipient: web app)
trawl scraps update <id> --no-digest             # AI summary email off
trawl scraps update <id> --digest-mode changes_only         # latest | changes | changes_only (no summary when nothing changed)
trawl scraps update <id> --digest-prompt "<text>"           # prompt of the summary (empty string clears it)
trawl scraps update <id> -p '[{"TRAWL.page":"2"}]'          # scenarios: JSON array of param sets, e.g. [{"TRAWL.<name>":"<value>"}]
trawl scraps update <id> --params-file ./params.json        # scenarios from a file (same array shape)
trawl scraps update <id> --tier tier2                       # request a proxy tier
trawl scraps update <id> --force-tier tier4                 # raise the tier CEILING past the auto-cap
trawl scraps update <id> --tier tier2 --json                # full scrap JSON, or error envelope + exit 1 on refusal
```

> **GTM seed scraps:** always run `trawl scraps update <id> --autofix --cron '0 0 * * 0'` post-create (weekly schedule + AI Fix enabled).

### Params are scenarios

- Params stored on a scrap (`-p` / `--params-file`) are **scenarios**: an array of param sets. Each scheduled, dashboard or `trawl run` run picks **one set at random** — never "the last saved set". Put everything a run needs in each set; sets are alternatives, not additions.
- To run with your own values instead, use `trawl trigger <id> --param key=value` (repeatable). It is a one-off run: the stored scenarios are left untouched. **Since CLI 3.15.0.**
- Rules: the first stored set defines the schema. Keys are that set's keys, `TRAWL.` prefix optional. Values are typed like the stored value: number, `true`/`false`, or string. Every key is required; blank values and unknown, duplicate or wrongly typed keys are refused with exit 2 (a number error says `must be a number`, a boolean one `must be true or false`; unknown or missing keys list the expected keys). Works with `--wait`, `--watch` and the async default.
- A scrap without stored params takes no `--param`. On a scrap with stored params, without `--param`, one set is picked at random, like `trawl run` (CLI 4.0.8+). With an API key that lacks `trawl:scraps:read`, the CLI cannot read the sets and the run is refused (422): use a key that has this scope.
- `--param` reads the scrap first, so an API key needs `trawl:scraps:read` besides `trawl:scraps:run`. On a scrap without a cron, `trigger` prints a stderr warning that nothing runs it unattended.

### Proxy tiers

- `--tier tier0..tier4` (create + update) — requests a starting proxy tier. It's **clamped to tier3** if the target domain isn't allow-listed for tier4, even though the flag accepts `tier4` without error.
- **Both `create` and `update`** read `_tierOverride` back from the server and render the same honest truth: a clamp (`⚠ proxyTier requested tier4 → applied tier3`), an allowed ceiling raise (+ spend warning if any), or a refusal.
- **Old-server fallback:** if a tier was requested but the response carries no `_tierOverride` at all, the CLI no longer echoes the requested value as if it were applied — it prints `⚠ Server did not confirm the tier change (older server) — verify with: trawl scraps get <id>` instead. Never assume the requested tier was honored on an unconfirmed response. `--json` carries the same signal in machine-readable form: the emitted scrap object gets `"_tierUnconfirmed": true` under exactly this condition (tier requested, no `_tierOverride` in the response) — the counterpart to the stderr warning, since a `--json` caller has no reliable reason to read stderr. Never present when `_tierOverride` came back, never fabricated otherwise.
- `--force-tier tier0..tier4` (update only) — raises the tier **ceiling** past that auto-cap. History-gated: the server may refuse it (the CLI prints `✗ tier ceiling override refused: <reason>` and exits `1`) or it may cost more, depending on the scrap's run history.
- `--json` (create + update): success returns the full scrap object; when a tier was requested it carries **either** `_tierOverride` (the server confirmed — inspect it for the applied/clamped/refused truth) **or** `_tierUnconfirmed: true` (old server, unconfirmed — see the fallback bullet above), never both, and neither when no tier was requested. A refused tier returns the standard error envelope on stdout and exits `1` — same outcome as human mode, just machine-readable.
- Either way, verify what tier a run actually used with `trawl scraps history <id>` / `trawl scraps run-info <hid>` (on servers released before mid-July 2026 the `history` list shows these columns blank — `run-info` always has them) — don't assume the requested tier was honored.

### Run / trigger / watch

- `trawl scraps run <id>` — synchronous run via the load endpoint, blocks until done. Takes no params (see "Params are scenarios"). Arms a 1380s timeout (see `TRAWL_TIMEOUT` above) instead of the generic 30s default, because this endpoint can legitimately run for minutes server-side.
- `trawl scraps run <id> --watch` — same, then polls for progress (see below; it does **not** stream)
- `trawl scraps trigger <id>` — **async by default**: queues the worker run and returns immediately (no waiting on the run, which can take up to about 23 minutes with its digest)
- `trawl scraps trigger <id> --wait` — synchronous: block until the run completes (legacy behaviour). Same timeout as `run` (the server may wait up to 600s for a worker before the run's own 600s budget starts, then up to 180s for the digest).
- `trawl scraps trigger <id> --param key=value` — one-off run with your own param values, see "Params are scenarios" (CLI 3.15.0+)
- `trawl scraps trigger <id> --watch` — queue, then poll for progress (see below; it does **not** stream)
- `trawl scraps watch <id>` — the standalone command: attach to an in-progress run's activity stream over SSE. **Unchanged** by any of the above — this is the one that actually streams.

**`--watch` is poll-based, not a live stream:** `scraps run --watch` and `scraps trigger --watch` do not use the activities SSE stream: it has no backlog, so a *synchronous* run has already finished by the time it would emit, and the *async* `trigger` run executes in a separate cron-consumer pod whose events never reach the API pod holding the connection. Both flags instead poll two Mongo-backed REST reads every 2s, up to 1380s: `GET /api/scraps/:id` for terminal status, and the activities list endpoint for new lines — printing each new activity line as it appears, then the terminal status. Before doing so they print this notice:
> Live activity streaming has no signal for this run (async/cross-pod) — polling for progress instead…

Control flow depends on the path: for a **synchronous** run (`run`, or `trigger --wait`) the CLI first blocks on the run request itself (now with the 1380s long-run timeout), and the poll runs *afterward* — so it's a one-pass replay of the recorded activity for a run that has already finished, not live-during-execution progress. For the default **async** `trigger` (`?wait=false`, returns immediately), the poll runs *concurrently* while a separate cron pod executes the run, so there the lines appear as the run progresses. Either way, a run that never reaches a terminal status within the 1380s poll window prints an honest timeout notice pointing at `scraps doctor <id>`, instead of hanging silently or lying about completion. This poll also tracks a `trigger --watch` call that deduped onto an already-in-flight worker job (the scrap was triggered again while a run was still executing). `--watch` is now safe to use on retry or concurrent `trigger` calls.

`scraps watch <id>` (the standalone command above) is a separate code path and is unaffected by any of this — it still opens the live SSE stream directly.

### Inspect past runs

```bash
trawl scraps runs <id>                      # table of recent runs (status, time, tier, failureKind)
trawl scraps runs <id> --json               # JSON array, newest first
trawl scraps runs <id> --limit 50           # cap rows (default 20)
trawl scraps run-info <runId>               # one run's detail by its run id (status, tier, failureKind, error + selector)
trawl scraps run-info <runId> --json
```

`runs` needs CLI ≥ 3.14.0 (on older installs, use `history`); `history` still works as an alias on every version. A run id and a history id are the same value — in the table and in `--json` rows the field is still named `hid`. `doctor`/`autofix` (below) inspect the **last** run; `runs` + `run-info` reach **any** run: list with `runs`, then pass a row's `hid` to `run-info` for the full diagnosis. `run-info` hits `/api/historys/:hid`, which returns the proxy tier + `failureKind` to the scrap owner, plus the error snapshot (`errorMessage`/selector context) that `runs`' embedded list never carries. (On servers released before mid-July 2026, `runs` also shows the tier/failureKind columns blank — `run-info` always has them.)

### Delete

```bash
trawl scraps delete <id>                   # prompts for confirmation
trawl scraps delete <id> --force           # no prompt, useful in scripts
trawl scraps rm <id>                       # `rm` is an alias for `delete`, same flags
```

## Scrap accounts

For per-scrap authentication, see the `trawl-scrap-account` skill. CLI commands: `trawl scraps account set/status/clear-session/delete`, plus `trawl scraps account session capture <id>` (one-command login capture — the primary path) and `trawl scraps account session set <id> -c <file>` (manual upload — the fallback).

## MCP bridge

Trawl is also an MCP server at `https://api.trawl.me/api/mcp`. An AI client that supports connector sign-in (for example Claude web, Desktop, mobile, Code) adds it as a connector and signs in with the Trawl account: no API key, no `trawl login`. A client without sign-in sends a `trawl_*` API key as `Authorization: Bearer`. Setup: [Add Trawl to Claude](https://trawl.me/docs/use-with-claude/add-to-claude) (sign-in), [MCP Server](https://trawl.me/docs/use-with-claude/mcp) (key, Cursor and other clients).

**Connector tools, from chat** — when the connector is connected, prefer them for:
- list and read: `trawl_list_scraps`, `trawl_get_scrap`, `trawl_get_scrap_runs`, `trawl_get_run`, `trawl_get_run_snapshot`, `trawl_scrap_latest_result`, `trawl_diagnose_scrap`
- run: `trawl_trigger_scrap_run` (paid; answers at once with `status: "queued"`, then read `trawl_get_scrap_runs` or `trawl_scrap_latest_result`: look for a run that started after your call, `inFlight: true` = still running; `wait: true` keeps the blocking answer, and a credential without `trawl:history:read` always waits)
- create from a URL + goal: `trawl_create_scrap` (paid), then `trawl_create_status` to follow it
- check the credential: `trawl_whoami`, `trawl_health_ping`
- organization: `trawl_list_organizations`, `trawl_current_organization`, `trawl_switch_organization` (switch: session JWT only; an API key or a connector sign-in stays on one organization)

**CLI, for everything the connector does not do** (all but raw-script create need a session JWT, not a key: `trawl login` or `TRAWL_TOKEN` — see Prerequisites):
- edit a scrap: schedule (`--cron`), params/scenarios, alerts, autofix (`trawl scraps update <id> …`)
- delete (`trawl scraps delete <id>`)
- create or replace from a raw script (`trawl scraps create -r …`, `trawl scraps update <id> -r …`)
- login capture for a site behind a wall (`trawl scraps account session capture <id>`)
- banner upload (`trawl scraps banner <id> -f <path>`)

**Fallback, a hand-made MCP call**: `trawl token` prints the stored credential to stdout (advisory text goes to stderr; order: `TRAWL_API_KEY`, then `TRAWL_TOKEN`, then the stored login; missing or expired → exit `3`, kind `auth`). Send it, or a `trawl_*` key, as a Bearer:

```bash
TOKEN=$(trawl token)
curl --fail-with-body -X POST https://api.trawl.me/api/mcp \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

`POST` only (`GET`/`DELETE` → `405`), and `Accept` must list both types (else `406`). Raw REST (`/api/scraps`, …) does not take a session JWT as Bearer: pass it as the `TOKEN` cookie (`-H "Cookie: TOKEN=$TOKEN"`).

## Common patterns

**"Run my X scrap and show me the result"**
```bash
ID=$(trawl scraps list --json | jq -r '.[] | select(.title=="X") | ._id')
trawl scraps run "$ID" --watch
trawl scraps data "$ID" --json
```
> `list --json` auto-paginates, so this lookup searches all scraps — no page-1 blind spot.

**"Why did this scrap fail?"**
```bash
trawl scraps doctor <id>                          # last-run diagnosis: status/statusDetail, error message, failed selector, block status, empty-context, proxy Tier (0-4), regression, autofix summary
trawl scraps doctor <id> --autofix                # same + full autofix diff/dry-run/knowledge inline
trawl scraps doctor <id> --json                   # raw run + autofix JSON
trawl scraps autofix <id>                         # full last auto-fix attempt: decision, unified fix diff, dry-run X/Y, knowledge fingerprint + confidence%
trawl scraps autofix <id> --json                  # raw autofix JSON
trawl scraps data <id> --errors                   # failure diagnostics inline with the data command
trawl scraps snapshot <id> --error -o /tmp/error.html   # download the error-path HTML
trawl scraps snapshot <id> -o /tmp/page.html      # download the captured page HTML
trawl scraps snapshot <id> --json                 # {"status":"no_runs"} exit 0 if never run
```
Note: the CLI surfaces the abstract proxy Tier (0–4) + diagnostics + autofix, but **not** cost or proxy nature/IP/vendor — those are admin-only by design.

**No-runs shape, unified across commands:** `doctor --json`, `autofix --json`, `data --errors --json` and `snapshot --json` all return `{"status":"no_runs"}` (exit `0`) for a scrap that has **never run** — one shape for all four. Don't confuse it with `autofix --json`'s bare `null`, which means a run *did* happen but had no auto-fix attempt on it — genuinely "no data", a different state from "never ran at all". A run still **in progress** shows a `running` badge on `doctor`/`data --errors` (human mode) — never `failed`.

**`snapshot -o <file>` on a never-run scrap:** without `--json`, this exits `4` (`not_found`) rather than `0` with nothing written. `--json` takes priority when both flags are passed together.

**`failureKind: 'auth'` — the target site wants a login, not you.** `doctor`/`run-info`/`history` can show this on a run: the worker landed on a known login route and the run came back empty — the SITE is asking for a session, not blocking the request outright. Node ranks a worker-flagged block ABOVE this (precedence is block > auth > selector > nav > empty): `auth` only fires on an empty run that is NOT also block-flagged. Once it does fire, it skips auto-fix (a selector rewrite can never clear a login wall). Treat it as a distinct case from a blocked/wall run, not a subtype of one:
- **Send the user to the `trawl-scrap-account` skill**, not to a "no reliable bypass" explanation. The fix is that skill's `session capture` command, not a selector rewrite or a proxy-tier bump.
- A run can carry BOTH `failureKind: 'auth'` and a matched vendor wall when the vendor is one the server's block classifier doesn't yet recognize by name — e.g. `block.kind` naming Kasada. The server's block classifier and the CLI's own vendor list (`WALL_VENDOR_PATTERNS` in `doctor.ts`) are maintained separately: the CLI's list matches Kasada and reports a wall, but the server's classifier doesn't recognize it, so the block flag never gets set and `auth` still fires on the same run instead of `block` pre-empting it. For every vendor the server's classifier DOES match (Akamai, Cloudflare, DataDome, PerimeterX), `block` always wins first and the two never coexist. Don't collapse the Kasada case into one story — state both readings rather than choosing, the same way `doctor` hedges instead of asserting one.

**Don't confuse this with the CLI's own `kind: 'auth'`** (Errors to recognize / Exit codes below). The `--json` error envelope's `kind` field means **your Trawl session** is the problem — an expired or missing JWT, exit `3` — and the fix is `trawl login`. `failureKind: 'auth'` on a *run* means the **scraped site** wants credentials — the fix is `trawl scraps account session capture <id>` (see `trawl-scrap-account`). Same string, two unrelated axes (this CLI's own auth vs. the target site's auth) on two different objects (a thrown CLI error vs. a persisted run) — sending someone to `trawl login` for a `failureKind:'auth'` run fixes nothing.

**"Create a job that runs every morning"**
```bash
trawl scraps create -t "Morning crawl" -u "https://..." -d "Daily crawl at 8am" -r '...'
trawl scraps update <new-id> --cron "0 8 * * *"
```

**"Test my changes without scheduling"**
```bash
trawl scraps update <id> -r '<new script>'
trawl scraps run <id> --watch
```

## Other commands

- `trawl scraps banner <id> -f <path>` — upload a banner image (png/jpg/jpeg/webp) for a scrap; see the `trawl-scrap-banner` skill for the full generate + upload pipeline. Any other extension is a usage error, exit `2` (e.g. `Unsupported image type ".gif" — use png, jpg, or webp.`) `--json` (**since CLI 1.21.0**) returns the full updated scrap object.
- `trawl upgrade [--check] [--json]` — self-update the CLI itself (**since @trawlme/cli 3.0.0**; replaced the old top-level `trawl update`, which is now `trawl scraps update <id>` for a scrap). Compares the installed version to npm's `latest` and, with no flags, shells out to `npm install -g @trawlme/cli@latest`. `--check` only reports whether an update is available (never installs) and exits `1` when one is — a script-friendly gate. `--json` emits `{ package, current, latest, upToDate, upgraded }` on every SUCCESSFUL path (up-to-date, `--check`, or a completed install) instead of the human-readable lines. An install failure (missing `npm`, `EACCES` on the global prefix) prints the manual fallback command and exits `1`; under `--json` the failure emits the error envelope `{"error":{"message":"upgrade failed: …","kind":"upgrade_failed"}}` INSTEAD of the success object — automation must branch on the presence of `error`.
- `trawl logout` — clear stored credentials
- `trawl orgs current` — show the current organization (session JWT only, not an API key)
- `trawl orgs switch <id>` — switch it, for the web app too (session JWT only; `trawl orgs` lists the ids)
- `trawl spec --json` — the full, current list of commands and flags, plus exit codes and error kinds
- `trawl skills list/install/uninstall/update` — manage the bundled Claude Code skills (this package)
- `trawl telemetry` — inspect/toggle usage telemetry (`TRAWL_TELEMETRY=0` / `DO_NOT_TRACK=1` env overrides also work)

## Output shapes (JSON)

Scrap object shape:

```json
{
  "_id": "507f1f77bcf86cd799439011",
  "title": "...",
  "description": "What this scrap does",
  "url": "https://...",
  "request": "var page = ...",
  "scrapper": "puppeteer",
  "cron": "0 9 * * *",
  "autoFix": false,
  "params": [{"TRAWL.paramName": "value"}],
  "history": [
    {
      "_id": "...",
      "status": true,
      "statusDetail": "success",
      "time": 4200,
      "proxyTier": "tier1",
      "failureKind": null,
      "blockType": null,
      "createdAt": "..."
    }
  ],
  "createdAt": "...",
  "updatedAt": "...",
  "_tierOverride": { "requestedMaxTier": "tier4", "effectiveMaxTier": "tier3", "refused": false, "reason": "...", "provider": "...", "warning": null }
}
```

There is **no `lastRun` field** — that never existed. Last-run status/timing/error all derive from `history[0]` (newest first). Newer servers also send the same array as `runs` — read `runs ?? history`. The embedded row shape differs by command:
- `trawl scraps get <id>` — up to 100 rows, each with `status`, `statusDetail`, `time`, `proxyTier`, `failureKind`, `blockType`, `createdAt`
- `trawl scraps list` — only each scrap's newest row, with just `status` / `statusDetail` / `createdAt` (no `time`/`proxyTier`/`failureKind`/`blockType` — those come back `undefined`, not `null`); fetch `get <id>` if you need the triage fields
- `status` — tri-state: `true` (success) / `false` (failure) / `null` (in-flight, no result yet)
- `statusDetail` — `'success' | 'error' | 'empty' | 'regression' | null` — the fine-grained outcome (`empty` = ran clean but returned 0 items; `regression` = item count dropped sharply vs. history)
- `proxyTier` / `failureKind` / `blockType` — owner-safe triage fields (not stripped like the admin-only proxy vendor/cost internals), present on `get`'s rows (and therefore on `history`, which reads the same endpoint); never on `list`'s rows. Servers released before mid-July 2026 leave them blank — `run-info <hid>` is always authoritative
- Full error detail (`errorSnapshot`: `errorMessage`, `selector`, `emptyContext`) is **not** embedded on either — fetch it via `trawl scraps run-info <hid>` or `trawl scraps doctor <id>`

`_tierOverride` is present only on `create`/`update` responses when a tier was requested (see Proxy tiers above) — absent otherwise.

`trawl scraps data <id> --json` returns the array passed to `returnData(...)` — see the honest data states above for what a non-array outcome means.

## Errors to recognize

- `Session expired or invalid. Run: trawl login` → token dead, re-auth
- `Invalid credentials` → wrong email/password on `trawl login`
- HTTP 403 → user doesn't own the scrap
- HTTP 404 → wrong scrap ID
- HTTP 422 on create/update → missing required field or invalid cron expression
- HTTP 402 → quota/billing limit hit; message may carry `— upgrade: <url>` when the server provides one
- HTTP 429 → rate-limited; message may carry `(retry after <N>s)` when the server sends a `Retry-After` header

### Exit codes

Every command uses these exit codes — check `$?` instead of parsing stderr text:

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | unmapped API error (HTTP status other than 401/404) or an unhandled bug — also `scraps data`'s "last run failed" (kind `run_failed`) and "run in progress" (kind `in_progress`) states, and a refused tier override (kind `refused`) |
| `2` | usage error — invalid flag/value or malformed input (bad ObjectId, invalid `--tier` value, malformed `-p` JSON, missing file, `--limit`+`--page` conflict, a non-numeric `--limit`/`--page` value, an unsupported `banner -f` file extension) **and commander parse errors** (unknown option/command, missing required arg) |
| `3` | auth error — server **401** (token expired/invalid) **or no stored token at all**  |
| `4` | not found — 404, or (for `scraps data`) never-ran / retention-aged-out, or (for `scraps snapshot -o <file>` without `--json`) never-ran |
| `5` | network error (unreachable API, timeout) |

Edges to know:
- **No stored token at all** exits `3` with kind `auth` (`Not logged in. Run: trawl login`) — the same path a real 401 takes. `trawl token` follows the same rule.
- **Unknown flags / missing required args** exit `2` (usage), same bucket as bad flag *values*.
- **Local auth failures never carry `status:401`:** "no stored token" and `trawl token`'s own "locally-decoded expired token" check both fail entirely client-side — no HTTP call was made, so the `--json` envelope is `{"error":{"message":"...","kind":"auth"}}` with **no `status` field**. Only a real server-issued 401 response carries `status:401`. Exit code and `kind` are unchanged (still `3` / `auth`) — only the envelope shape differs.

### `--json` failure envelope

When a command fails **after argument parsing** with `--json` set, the error goes to **stdout** (not stderr) as the JSON payload itself, so you don't need to branch on stream:

```json
{"error":{"message":"Session expired or invalid. Run: trawl login","kind":"auth","status":401}}
```

A local auth failure (no token / expired-token check with no HTTP round trip — see the edge above) omits `status` entirely:

```json
{"error":{"message":"Not logged in. Run: trawl login","kind":"auth"}}
```

`kind` is one of `auth` / `not_found` / `api` / `network` / `usage` / `refused` (the action was refused, for example a tier override) / `unknown`, plus `run_failed` and `in_progress` (both `scraps data`-specific) and `upgrade_failed` (`trawl upgrade`). Every envelope also carries `retryable`: `true` means the same command can work later (`network`, `in_progress`, HTTP 429). After a timeout on `create`, `run` or `trigger`, the work may already be done: look at `trawl list` or `trawl runs <id>` before you send it again, each one is billed. `status` is only present for real HTTP-backed errors.

Commander-level parse errors (unknown flag, missing required arg) **also** emit the envelope — `{"error":{"message":"...","kind":"usage"}}` (no `status` field) — whenever `--json` appears anywhere on the command line (scanned from raw argv, since parsing fails before any command's own `--json` flag can be read). Exit code `2`. That argv scan stops at the first bare `--` (end-of-options): `scraps list -- --json` no longer triggers the envelope, because everything after a literal `--` is a positional argument to commander, not a flag — even one that reads `--json`.

## What this skill does NOT do

- Script body → `trawl-scrap-design`
- Authentication / session injection → `trawl-scrap-account`
- Local debugging runs → `trawl-scrap-local-test`
- Banner image generation + composition pipeline → `trawl-scrap-banner` (this skill only lists the raw `trawl scraps banner` upload command)
