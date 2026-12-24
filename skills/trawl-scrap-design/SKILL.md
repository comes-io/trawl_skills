---
name: trawl-scrap-design
description: Use when writing or fixing the Puppeteer script body for a Trawl scrap. Triggers on "create a scrap that...", "fix my scrap", "why does my scrap return 0 items", "scrape <site>", or any prompt about what to put inside the script. Does NOT cover CLI commands (see trawl-cli), authentication flows (see trawl-scrap-account), or local test runs (see trawl-scrap-local-test).
---

# Trawl Scrap Design

Use when writing the Puppeteer script body that runs on a Trawl worker.

## The worker boundary

The worker handles fingerprinting, proxy escalation, AI Fix, and run-outcome classification (`statusDetail`: success/error/empty/regression). Your script handles selectors, returnData shape, params, and graceful failure. See `references/anti-patterns.md`.

> **Don't add stealth in your script.** Trawl's worker handles fingerprinting, proxy rotation, and bot-detection countermeasures centrally. Adding stealth plugins, UA spoofing, viewport randomisation, or aggressive jitter in your script duplicates worker policy and causes drift. The worker's policy evolves; your script's hardcoded tricks won't.

## Selectors

Selector priority (most to least resilient):

1. `data-*` attribute — stable across visual redesigns
2. `aria-*` / `role` — semantically meaningful
3. Stable class (short, non-generated, meaningful name)
4. XPath with text anchor — use when no attribute is reliable

**One named selector per logical field.** Declare as constants at the top with a comment explaining the choice — AI Fix uses that context to pick a replacement when the selector breaks. AI Fix is toggled per-scrap with `trawl scraps update <id> --autofix` / `--no-autofix`; inspect what it actually did with `trawl scraps doctor <id> --autofix` (last-run diagnosis + autofix outcome) or `trawl scraps autofix <id>` (decision, diff, dry-run, knowledge) — see the `trawl-cli` skill.

```js
// data-testid is stable — the engineering team committed to never removing it
const PRICE_SEL = '[data-testid="product-price"]';
// Aria role used because the class name is generated (hash suffix)
const ADD_TO_CART_SEL = '[role="button"][aria-label="Add to cart"]';

const price = await page.$eval(PRICE_SEL, (el) => el.textContent.trim());
```

**Avoid obfuscated hash classes** (`css-1a2b3c`, styled-components like `fPSBzf`) — they rotate every deploy. When the only classes are hashes:
- prefer `data-*` / `aria-*` / `role` / semantic tags (`<article>`, `<address>`) / `time[datetime]`
- module-CSS (stable prefix + hash suffix) → match the prefix: `[class*="ListingCard_price"]`
- `aria-label` often encodes the value (`[aria-label*="Current price"]`) — more stable than any class
- **JSON beats DOM**: `window.__NEXT_DATA__` (Next.js SSR) and JSON-LD (`script[type="application/ld+json"]`, schema.org) carry the data pre-render — use as primary, DOM as fallback.
- **An XHR is not the data**: before you build on a JSON call the page makes, open its response body in a local run (`trawl-scrap-local-test`) and check it holds the rows and fields the user asked for — many JSON calls are analytics, ads or tracking.

## Waits

- **`page.waitForSelector(selector)`** — most targeted; use as the default.
- **`page.waitForNetworkIdle()`** — for SPA-heavy pages where DOM updates trail XHR completion.
- **`page.waitForFunction(fn)`** — for state conditions that don't map to a single selector (e.g. item count growing).
- **`page.waitForResponse(urlMatcher)`** — to gate on a specific API call completing.

**Never use `page.waitForTimeout(N)`** — it is deprecated, flaky, and slow. Always use state-based waits.

```js
// Good: state-based wait
await page.waitForSelector('[data-testid="results-loaded"]');

// Bad: fixed delay — never do this
// await page.waitForTimeout(3000);
```

## returnData shape

Return a flat JSON array. Each item is a plain object.

- Explicit `null` for optional fields that are absent — do not omit the key.
- Numbers as numbers, not strings — parse before returning.
- Dates as ISO-8601 UTC — `new Date(...).toISOString()`.

See `references/returndata-shapes.md` for full rules and examples.

```js
returnData([
  {
    title: 'Widget Pro',
    price: 29.99,           // number, not "€29.99"
    currency: 'EUR',
    published_at: new Date('2024-03-15').toISOString(), // ISO-8601 UTC
    discount_pct: null,     // explicit null, not omitted
  },
]);
```

## Params

- **`TRAWL.url`** — the target URL, set by the scrap schedule. Treat as immutable; never override it.
- **`TRAWL.<custom>`** — a custom parameter of the run. Where it comes from: the scrap's stored params (Settings → Parameters, or `trawl scraps update <id> -p/--params '[{"TRAWL.<name>":"<value>"}]'`, or `--params-file <path>` for bulk — see the `trawl-cli` skill) or the caller's own values (`trawl trigger <id> --param name=value`, CLI 3.15.0+). An on-demand run with values (`trawl trigger --param`, the public API, MCP) receives the caller's values instead of a stored set, limited to the keys of the FIRST stored set. Either way the script sees one flat value per key, never the array.
- **Stored params are scenarios.** The array holds alternative param sets, and each scheduled, dashboard, `trawl run` or `trawl trigger` run without `--param` receives **one set picked at random**. The script never sees the whole array, so every set must carry every key the script needs, and every set must use the same keys as set 0. A `--param` run replaces the pick with the caller's values for that run only.
- **Value generators** (written as a param VALUE and resolved server-side on every run before the script starts; the script only reads `TRAWL.<name>`). They are unrelated to the random pick of the stored set above.
  - `RANDOM(a,b,c)` returns one of the comma-separated values, e.g. `{"TRAWL.city":"RANDOM(paris,lyon)"}`. Spaces around a value are ignored.
  - `DATE(N,unit,format)` returns now + N `unit` (a moment unit, e.g. `days`) in the given moment format, e.g. `DATE(7,days,YYYY-MM-DD)`. A negative N is in the past: `DATE(-1,days,YYYY-MM-DD)` is yesterday. `DATE(1-5,days,YYYY-MM-DD)` is a random day from 1 to 5 days ahead: the first number is the first day, the second is how many days are possible, so `DATE(3-5,...)` gives 3 to 7 days ahead.
  - Parsing limits: the whole param value must be exactly the call, with no text before or after it (any prefix disables the generator; the last character is dropped as the `)`). The call is cut at the first `(`, so a value containing a second `(` is truncated. Neither the values nor the DATE format may contain a comma, so a format like `MMM D, YYYY` is cut off.

Validate inputs early — throw before any network call if a required param is missing.

```js
const { url, category } = TRAWL;
if (!category) throw new Error('Missing required param: category (set in Settings → Parameters, or `trawl scraps update <id> -p \'[{"TRAWL.category":"value"}]\'`)');

await page.goto(url, { waitUntil: 'domcontentloaded' });
```

**URL hygiene**: a page can return HTTP 200 with a soft-404 ("page not found") body — verify *content*, not status. Prefer search/category URLs over guessed deep-link IDs (product/hotel IDs go stale). Pre-wire locale in the URL (`/en/`, `intl=nosplash`, country path) to skip region splashes.

## Resilience

Wrap each logical field in its own `try/catch` and return what you have. Throw only for structural failures that make the entire run meaningless.

```js
let price = null;
try {
  price = parseFloat(await page.$eval(PRICE_SEL, (el) => el.textContent.replace(/[^0-9.]/g, '')));
} catch (err) {
  console.error('price extraction failed:', err.message);
  // continue — return partial data with price: null
}

// Structural failure: required param missing — throw immediately
// Do NOT sniff for bot-challenge markers ("Access Denied", "Just a moment") — see anti-patterns.md
```

**Throw only for:**
- Auth missing (session cookie expired, login redirect)
- Page never loaded or returned a fatal error
- Required param missing

## Run budget

One run has a **time budget**: about **10 minutes**. Count it from before your script starts: a scheduled or web-app run may queue for a worker first, inside that budget, and the guard below leaves about 3 minutes for it. A run you wait on through the API (`trawl scraps trigger --wait`, the n8n node) starts its 10 minutes when your script starts instead; keep the guard anyway, the same script also runs on a schedule. Past it the worker stops the run and nothing is returned. Time is almost always the limit, not size: the whole output may reach tens of MB before a run fails with `output too large`.

- Add a **deadline guard**: note `Date.now()` at the start, stop about **7 minutes** in, and `returnData` the rows read so far, with `truncated: true` on the last one (the platform reads it as a marker that the run stopped early, not as a data column). The guard runs between requests, so also give each request its own timeout (e.g. `fetch(url, { signal: AbortSignal.timeout(20000) })` inside `page.evaluate`, with a `try`/`catch` that breaks the loop): one stuck page must not carry the run past its budget.
- Read fewer, cheaper pages: each `page.goto` costs seconds on its own. For lists, prefer same-origin `fetch` from inside the page (`page.evaluate`) on JSON feeds, pagination or search APIs, sitemaps. One request at a time, never parallel tabs or `page.goto`s to the same site (several loads within a few seconds can get the run blocked). Between two requests to the same host, wait a random pause of 1.5 s or more (`1500 + Math.random() * 1000` ms), never a fixed one: that pause is rate-limit politeness (`references/anti-patterns.md`), never an anti-bot mechanism, never a wait for the page.
- A catalog that cannot fit one run is still scrapable:
  - **targeted** — only the items you need, by search or by their URLs (passed as a param), not the whole catalog;
  - **split** — one scrap per category or section, each small enough for one run; each scrap keeps its own rows. Slices of ONE scrap across runs (a different param per run) replace each other's rows, unless the scrap's `items` option keeps them (`keepData`, set by the Trawl team on request).

```js
const started = Date.now();
const STOP_AFTER_MS = 7 * 60 * 1000;
const rows = [];
for (const url of productUrls) { // your list, e.g. from a param or a sitemap
  if (Date.now() - started > STOP_AFTER_MS) {
    if (rows.length) rows[rows.length - 1].truncated = true; // marks where the run stopped
    break;
  }
  // … fetch one product (awaited), push it to rows
  await new Promise((r) => setTimeout(r, 1500 + Math.random() * 1000)); // politeness between requests
}
returnData(rows);
```

## Hard anti-bot sites

The platform auto-escalates proxy tiers when a run comes back empty — you usually don't manage tiers at all. For a site you *know* is heavily protected, there are two CLI knobs (see the `trawl-cli` skill for full flag docs):

- `trawl scraps update <id> --tier tier0..tier4` — requests a starting tier so the first run doesn't waste a cycle. **It's clamped to tier3 for domains that aren't allow-listed for tier4** — requesting `tier4` does not error, it just gets capped. Since CLI 1.18.2, both `create` and `update` echo the clamp (`⚠ proxyTier requested tier4 → applied tier3`); on an older server that doesn't confirm the change, the CLI warns instead of pretending the request was applied.
- `trawl scraps update <id> --force-tier tier0..tier4` — raises the tier **ceiling** past that auto-cap. History-gated: the server may refuse it (CLI exits `1`) or it may cost more, depending on the scrap's run history.

Don't assume the requested tier was honored — verify with `trawl scraps history <id>` / `trawl scraps run-info <hid>` after a run. Don't try to outsmart protection in your script — return what you can and let the platform escalate.

## Anti-patterns (don't do this)

Full detail in `references/anti-patterns.md`. Summary:

- No `puppeteer-extra-plugin-stealth` or any stealth plugin in your script.
- No `setUserAgent(...)` — conflicts with worker UA policy.
- No `waitForTimeout(N)` — deprecated and flaky.
- No deep CSS chains (`div > div > div > span`) — break on every redesign.
- No random jitter as anti-bot defence — detection happens at fingerprint level before timing matters.
- No bot-challenge detection or vendor-string sniffing (e.g. `if (html.includes('px-captcha'))`) — false-throws on pages that actually loaded. Throw only on structural failures.
- No silent `.catch(() => {})` around data extraction.

## Interaction patterns (when the page needs them)

Some pages hide data behind real UI interactions — scroll, hover, click, form fill. These are about **functional correctness**, not bot evasion. See `references/interaction-patterns.md` for patterns: lazy-load scroll, hover-to-reveal, click-to-expand, `page.type` form fill, state-transition waits, "next" pagination.

## Script helpers (`fetch`, `cursor`, `captcha`)

Besides `page` and `returnData`, a script on the worker can call `fetch` (a request from the script, outside the page: no page cookies), `cursor` (mouse moves along a path, for hover menus and controls that need a real pointer) and `captcha` (a token for a captcha inside a form the script submits). See `references/script-helpers.md` for each helper's arguments, return shape and an example, and the full list of globals a script can use.

## Canonical Trawl docs

- *Trawl Scraping docs (in-app help center)* — selector basics, `returnData`, scrap lifecycle.
- *Trawl Scraping Advanced docs* — proxy tiers, escalation triggers, rate-limit guidance.
- *Trawl Data Quality docs* — reading run outcomes: `history[].status` is tri-state (`true`/`false`/`null`); `history[].statusDetail` is the fine-grained enum `success` / `error` / `empty` / `regression` (`empty` = ran clean but `returnData([])`; `regression` = item count dropped sharply vs. prior runs). There is no `validation_failed` status — schema validation (`checkSchema`) was decommissioned.
- *Trawl AI Features docs* — AI Fix quotas, how selector comments improve AI Fix accuracy.
- *Trawl Schedule + Parameters docs* — `TRAWL.<custom>` params, `RANDOM(...)` and `DATE(...)` helpers.

## What this skill does NOT cover

- CLI commands → `trawl-cli`
- Authentication flows → `trawl-scrap-account`
- Local test runs → `trawl-scrap-local-test`
