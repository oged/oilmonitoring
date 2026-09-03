# Spec: Strait of Hormuz Openness Index — real-time dashboard panel

Feature request: *"Design a better dashboard to pull real-time data to determine
how open the Strait of Hormuz (SoH) is."*

Replace the decorative, hard-coded Hormuz section in
`oil_dashboard_auto_tweets.html` with a live **Openness Index (0–100)** computed
server-side from real feeds, plus a component breakdown, trend, and real vessel
positions.

---

## OPEN QUESTIONS

**Q1 — Backend allowed? (BLOCKING)**
The app is currently one static HTML file. Real-time data cannot be fetched
directly from it: AIS/market APIs require keys (which would be public in
client-side HTML) and nearly all of them block browser CORS. This spec assumes
**a thin serverless proxy is acceptable** and specs it against Vercel Functions.
If the deliverable must stay a single static file, the whole live-data half of
this spec is impossible and only the layout changes (§6) can be built.

**Q2 — Budget for AIS data?**
The transit/congestion/behaviour components (65% of index weight) need a
terrestrial+satellite AIS feed. Realistic options: Datalastic (~$50/mo),
Spire, MarineTraffic (~$200+/mo). This spec is written provider-agnostic behind
`api/_lib/ais.js` — the implementer needs one key. **If there is no AIS budget,
say so**: the index then runs market+advisory only (35% weight) and must be
relabelled "Market-Implied Openness", not a transit measurement.

**Q3 — Deploy target.** Vercel is assumed (`vercel.json`, `api/` convention).
Netlify/Cloudflare Workers would change file paths only.

**Q4 — Additive or rewrite?** Assumed **additive**: modify the existing HTML in
place, extract new JS to a separate file. The rest of the dashboard is untouched.

Do not invent answers to Q1/Q2 — they change what gets built.

---

## 1. Files

| Path | Action |
|---|---|
| `oil_dashboard_auto_tweets.html` | **Modify** — replace §1167–1230, replace one stat card, add `<script src>` |
| `api/hormuz.js` | Create — the single public endpoint |
| `api/_lib/index-calc.js` | Create — **pure** scoring functions, no I/O |
| `api/_lib/ais.js` | Create — AIS provider adapter |
| `api/_lib/market.js` | Create — Brent curve / spreads / freight |
| `api/_lib/advisories.js` | Create — UKMTO + GPS-jamming feeds |
| `api/_lib/cache.js` | Create — TTL cache + stale-while-error |
| `public/js/hormuz-panel.js` | Create — render + poll |
| `data/baseline.json` | Create — seeded 90-day baselines |
| `test/index-calc.test.js` | Create — unit tests for scoring |
| `.env.example` | Create |
| `vercel.json` | Create |

---

## 2. The index

**SoH Openness Index: 0 = closed, 100 = normal open traffic.**

Five components, weighted. Each scores 0–100 against a trailing 90-day baseline.

| Key | Weight | Measures | Source |
|---|---|---|---|
| `throughput` | 0.35 | Laden tanker transits, rolling 24h, vs baseline | AIS |
| `congestion` | 0.15 | Tankers idle >12h in Gulf of Oman anchorages vs baseline | AIS |
| `behaviour` | 0.15 | Mean SOG through the TSS, lane deviation %, AIS-gap % | AIS |
| `market` | 0.20 | Brent M1–M6 spread, Brent–Dubai EFS, VLCC TD3C — z-scored | Market |
| `advisory` | 0.15 | UKMTO advisories in 72h, GPS jamming severity | Feeds |

Bands (drive colour via existing CSS vars, no new hex):

| Band | Range | Colour var |
|---|---|---|
| `open` | 85–100 | `--success` |
| `constrained` | 65–84 | `--warning` |
| `disrupted` | 40–64 | `--secondary` |
| `closed` | 0–39 | `--danger` |

**Normalisation:** each raw signal → z-score vs its 90-day baseline
(median + MAD, not mean/σ — the series is spiky), then mapped to 0–100 via
`clamp(50 + 50 * (z / 2.5), 0, 100)` with sign flipped for
congestion/advisory (higher raw = less open).

---

## 3. Interfaces

### `api/_lib/index-calc.js` — pure, no network, no clock reads

```js
/**
 * @typedef {Object} Signal
 * @property {number|null} value      raw observation
 * @property {number|null} baseline   trailing 90d median
 * @property {number|null} score      0-100, null when unavailable
 * @property {'live'|'stale'|'unavailable'} status
 * @property {string} source          human label, e.g. "Datalastic AIS"
 * @property {string|null} asOf       ISO8601 UTC of the observation
 */

/** Median + MAD z-score → 0-100. invert=true for "higher is worse" signals. */
export function normalise(value, baseline, mad, invert = false) // → number|null

export function scoreThroughput(transits24h, baseline)          // → Signal
export function scoreCongestion(idleTankers, baseline)          // → Signal
export function scoreBehaviour({ meanSog, laneDeviationPct, aisGapPct }, baselines) // → Signal
export function scoreMarket({ m1m6Spread, brentDubaiEfs, td3cWorldscale }, baselines) // → Signal
export function scoreAdvisory({ advisories72h, jammingSeverity }) // → Signal

/**
 * @param {Record<string, Signal>} components
 * @param {Record<string, number>} weights
 * @returns {{
 *   index: number|null,
 *   band: 'open'|'constrained'|'disrupted'|'closed'|'unknown',
 *   confidence: number,        // 0-1 = share of weight that was live
 *   components: Record<string, Signal>,
 *   degraded: string[]         // keys that were stale/unavailable
 * }}
 */
export function computeOpennessIndex(components, weights)
```

**Re-weighting rule (important):** when a component is `unavailable`, drop it and
redistribute its weight proportionally across the remaining components.
`confidence` = summed weight of `live` components ÷ 1.0 (stale counts half).
If available weight < 0.50, return `band: 'unknown'` and `index: null` — the UI
must show "insufficient data", never a fabricated number.

### `api/hormuz.js`

`GET /api/hormuz` → 200

```json
{
  "asOf": "2026-09-03T14:22:00Z",
  "index": 72,
  "band": "constrained",
  "confidence": 0.82,
  "trend24h": -6,
  "components": { "throughput": { "value": 84, "baseline": 108, "score": 61,
                                  "status": "live", "source": "…", "asOf": "…" } },
  "degraded": ["advisory"],
  "history": [{ "t": "2026-08-27T00:00:00Z", "index": 78 }],
  "vessels": [{ "mmsi": 636019... , "lat": 26.57, "lon": 56.25,
                "sog": 11.4, "cog": 118, "type": "tanker", "laden": true }]
}
```

- Cache 60s server-side (shared across all viewers) via `cache.js`.
- On upstream failure serve last good payload with `status: "stale"` on the
  affected components and a top-level `stale: true`. **Never 500 the whole
  endpoint because one feed is down.**
- `vessels` capped at 200, rounded to 3dp. Omit entirely if AIS unavailable.

### `public/js/hormuz-panel.js`

```js
export function renderHormuzPanel(data)   // idempotent full re-render
export function startHormuzPolling({ intervalMs = 60000 })
```

Polling: 60s. On error, exponential backoff 60→120→240→300s (cap), keep showing
last data with a visible staleness badge. Reset backoff on success. Pause polling
while `document.hidden`, refresh immediately on `visibilitychange` → visible.

---

## 4. Data sources

| Component | Source | Notes |
|---|---|---|
| AIS | Datalastic / Spire / MarineTraffic (Q2) | bbox `54.5,25.0,57.5,27.5`; TSS gate line at ~26.57N 56.25E |
| Brent curve | ICE via provider, or Yahoo `BZ=F`/`CL=F` | server-side only |
| Brent–Dubai EFS | Platts if available, else omit → component degrades | |
| VLCC TD3C | Baltic Exchange (paid) — omit if unavailable | |
| Advisories | UKMTO incident feed, JMIC weekly | scrape/RSS, 72h window |
| GPS jamming | gpsjam.org daily tiles | severity 0–3 over the strait tiles |

Every component must degrade independently. Missing a source is a normal state,
not an error.

---

## 5. Edge cases the implementation must handle

1. **Missing API key** → component `unavailable`, endpoint still 200s.
2. **Upstream 429 / timeout** (5s per-source timeout) → serve cached, mark stale.
3. **AIS gap ambiguity** — a drop in AIS returns can mean jamming *or* a genuinely
   quiet day. `aisGapPct` alone must not push `behaviour` below 40; require
   corroboration from `throughput` before scoring it as severe.
4. **Baseline contamination** — if the trailing 90 days include a disruption, the
   index self-normalises toward "open" during a closure. Baselines must be
   recomputed from a **stored pre-crisis window** in `data/baseline.json`, not
   naively from the live trailing window. Flag when live baseline drifts >25%
   from the seeded one.
5. **Weekday seasonality** — transit counts differ by weekday. Compare
   same-weekday-of-week medians, not a flat 90-day median.
6. **Market data absent on weekends/holidays** → hold last close, mark `stale`,
   do not score as a crash to zero.
7. **`baseline === 0` or `mad === 0`** → return `null` score, not `Infinity`/`NaN`.
8. **First run, empty history** → omit `trend24h`, hide the trend arrow.
9. **NaN/null propagation** — `computeOpennessIndex` must reject non-finite
   component scores before the weighted sum.
10. **All times UTC.** Parse and store ISO8601 with explicit `Z`.
11. **Never present stale as live** — every displayed number carries its `asOf`
    and a staleness badge past 5 minutes.
12. **Vessel list may be empty** (`[]`) legitimately — render "no AIS returns",
    which is itself a signal, not a blank map.
13. **Index clamps to 0–100** after weighting; no rounding to a false precision —
    integers only.

---

## 6. UI changes — patterns to copy

All markup follows existing conventions in `oil_dashboard_auto_tweets.html`.
Use existing CSS variables (lines 23–37); **add no new colour literals.**

**a) Replace the "Hormuz Risk 20%" stat card** (lines 918–924) with a live
Openness card. Copy the `.stat-card` structure verbatim from **lines 902–908**;
CSS at lines 261–286. Swap `.critical`/`.warning` class by band.

**b) Replace the whole `.hormuz-section`** (lines 1167–1230) with:

- **Hero gauge** — Chart.js half-doughnut (`circumference: 180, rotation: 270`).
  Follow the Chart.js init pattern at **lines 1400–1475**; keep
  `responsive: true, maintainAspectRatio: true`.
- **Component breakdown** — 5 horizontal bars, one per component, each showing
  score, weight, source and `asOf`. Reuse `.ship-stat` markup from
  **lines 1212–1215** (CSS lines 617–628) for the numeric tiles.
- **7-day sparkline** of `history` — second Chart.js line chart, same options
  shape as lines 1434–1474.
- **Live vessel map** — keep the existing SVG at lines 1174–1208 as the basemap
  (Iran/Oman coast paths, viewBox `0 0 800 300`) but **delete the four hard-coded
  decorative circles at lines 1191–1203** and plot `data.vessels` instead.
  Projection over bbox `lon 54.5–57.5, lat 25.0–27.5`:
  ```
  x = (lon - 54.5) / 3.0 * 800
  y = (27.5 - lat) / 2.5 * 300
  ```
  Keep the existing per-type fill colours from lines 1192–1202. Radius 6 for
  laden tankers, 4 otherwise.
- **Provenance row** — every component names its source and timestamp. Non-
  negotiable: this is what makes the panel trustworthy rather than decorative.

**c) Status badges** for band labels — copy `.status-badge` usage from
**lines 1251–1252**, CSS line 691.

**d)** Add `<script src="/public/js/hormuz-panel.js" type="module"></script>`
before the closing `</script>` block at line 1487, and call
`startHormuzPolling()` on load.

---

## 7. Tests — `test/index-calc.test.js`

Cover `index-calc.js` only (it is pure — no mocks needed):

- Weight redistribution when 1, 2, and 3 components are unavailable.
- `confidence` drops correctly with stale vs unavailable components.
- Available weight < 0.50 → `band: 'unknown'`, `index: null`.
- `baseline === 0` and `mad === 0` → `null`, no `NaN`/`Infinity`.
- Band boundaries at exactly 39/40, 64/65, 84/85.
- Inverted signals (congestion, advisory) score *down* as raw value rises.
- Index clamps at 0 and 100.
