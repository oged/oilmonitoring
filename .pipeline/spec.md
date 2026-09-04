# Spec: Strait of Hormuz Openness Index — real-time dashboard panel

Feature request: *"Design a better dashboard to pull real-time data to determine
how open the Strait of Hormuz (SoH) is"* — extended with *"add delayed and
cancelled flights to/from Gulf states, airport warnings."*

Replace the decorative, hard-coded Hormuz section in
`oil_dashboard_auto_tweets.html` with a live **Openness Index (0–100)** computed
server-side from real feeds, plus a component breakdown, trend, and real vessel
positions — and add a **Gulf aviation disruption** panel feeding a sixth index
component. Airspace closures, hub cancellations and NOTAM warnings tend to *lead*
maritime disruption, since airlines and civil aviation authorities act on
intelligence before shipping reacts.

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

**Q5 — Flight data provider?**
Airspace *activity* is free (OpenSky ADS-B, §4). Scheduled *cancellation and
delay* status at named airports is not — AeroDataBox (~$20/mo) or AviationStack
(~$50/mo). With no budget the aviation component still works from OpenSky traffic
volume plus scraped airspace warnings, but the per-airline route-suspension detail
in §6c cannot be built.

Do not invent answers to Q1/Q2/Q5 — they change what gets built.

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
| `api/_lib/aviation.js` | Create — ADS-B traffic, hub flight status, airspace warnings |
| `api/_lib/cache.js` | Create — TTL cache + stale-while-error |
| `public/js/hormuz-panel.js` | Create — render + poll |
| `data/baseline.json` | Create — seeded 90-day baselines |
| `test/index-calc.test.js` | Create — unit tests for scoring |
| `.env.example` | Create |
| `vercel.json` | Create |

---

## 2. The index

**SoH Openness Index: 0 = closed, 100 = normal open traffic.**

Six components, weighted. Each scores 0–100 against a trailing 90-day baseline.

| Key | Weight | Measures | Source |
|---|---|---|---|
| `throughput` | 0.32 | Laden tanker transits, rolling 24h, vs baseline | AIS |
| `congestion` | 0.13 | Tankers idle >12h in Gulf of Oman anchorages vs baseline | AIS |
| `behaviour` | 0.13 | Mean SOG through the TSS, lane deviation %, AIS-gap % | AIS |
| `market` | 0.18 | Brent M1–M6 spread, Brent–Dubai EFS, VLCC TD3C — z-scored | Market |
| `advisory` | 0.14 | UKMTO advisories in 72h, GPS jamming severity | Feeds |
| `aviation` | 0.10 | Gulf airspace traffic vs baseline, hub cancel/delay rate, airspace warnings | ADS-B + flight status |

**Why aviation is weighted low despite being a good signal.** It is a *leading*
indicator, not a measurement of the strait: ships transit fine while airspace is
shut, and vice versa. It earns 0.10 for early warning, not more.

**Correlation caveat — the implementer must not ignore this.** `aviation` and
`advisory` both spike on geopolitical escalation and are *not* independent. A
naive weighted sum double-counts escalation risk relative to actual maritime
transit. Mitigation: cap their **combined** contribution at 0.20 of the final
index — if both score below 50, scale the pair back so their joint weight does not
exceed 0.20, redistributing the surplus to `throughput`. The maritime components
must stay the dominant voice in a maritime index.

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
 * @param {Object} obs
 * @param {number|null} obs.airborneCount   distinct aircraft over Gulf FIRs now
 * @param {number|null} obs.cancelRate      0-1, cancelled ÷ scheduled, 24h, hub-weighted
 * @param {number|null} obs.delayRate       0-1, departures >45min late, 24h
 * @param {0|1|2|3|null} obs.warningLevel   worst airspace warning over monitored FIRs
 * @param {boolean} obs.weatherConfounded   true if METAR shows low-vis/sandstorm at a driving hub
 * @param {Object} baselines
 * @returns {Signal}
 */
export function scoreAviation(obs, baselines)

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
                "sog": 11.4, "cog": 118, "type": "tanker", "laden": true }],
  "aviation": {
    "airborneCount": 214,
    "airborneBaseline": 380,
    "weatherConfounded": false,
    "airports": [
      { "icao": "OMDB", "iata": "DXB", "name": "Dubai Intl",
        "scheduled": 612, "cancelled": 44, "delayed": 121,
        "cancelRate": 0.072, "delayRate": 0.198, "status": "live" }
    ],
    "airspaceWarnings": [
      { "fir": "OIIX", "country": "Iran", "level": 3,
        "text": "Do not enter — active conflict airspace",
        "source": "safeairspace.net", "issued": "2026-09-02T18:00:00Z" }
    ],
    "suspendedRoutes": [
      { "airline": "Emirates", "route": "DXB-THR", "since": "2026-09-02" }
    ]
  }
}
```

`aviation` is omitted entirely when the component is unavailable. `airports`,
`airspaceWarnings` and `suspendedRoutes` may each be `[]` independently.

- Cache 60s server-side (shared across all viewers) via `cache.js`.
- On upstream failure serve last good payload with `status: "stale"` on the
  affected components and a top-level `stale: true`. **Never 500 the whole
  endpoint because one feed is down.**
- `vessels` capped at 200, rounded to 3dp. Omit entirely if AIS unavailable.

### `public/js/hormuz-panel.js`

```js
export function renderHormuzPanel(data)     // idempotent full re-render
export function renderAviationPanel(data)   // no-op when data.aviation is absent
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
| Airspace traffic | **OpenSky Network `/states/all`** — free | bbox below; anonymous 400 req/day, registered 4000/day → poll at 5min, not 60s |
| Flight status | AeroDataBox or AviationStack (Q5) | per-airport departures+arrivals, 24h window |
| Airspace warnings | safeairspace.net (OPSGROUP), FAA NOTAM API | country/FIR level 0–3 |
| Weather control | NOAA/aviationweather.gov METAR — free | confounder check, see §5.14 |

Every component must degrade independently. Missing a source is a normal state,
not an error.

### 4a. Aviation watchlist

**ADS-B bbox** (Gulf + approaches): `lon 46.0–60.0, lat 22.0–32.0`.
`airborneCount` = distinct ICAO24 addresses in bbox, sampled every 5 min,
compared against a same-weekday same-hour baseline (traffic is strongly diurnal —
a flat daily mean is wrong here).

**Hub airports**, cancel/delay weighted by normal daily movements:

| ICAO | IATA | Airport | Weight |
|---|---|---|---|
| OMDB | DXB | Dubai Intl | 0.22 |
| OTHH | DOH | Doha Hamad | 0.16 |
| OMAA | AUH | Abu Dhabi Zayed | 0.11 |
| OERK | RUH | Riyadh King Khalid | 0.11 |
| OEJN | JED | Jeddah King Abdulaziz | 0.10 |
| OKKK | KWI | Kuwait Intl | 0.08 |
| OBBI | BAH | Bahrain Intl | 0.07 |
| OOMS | MCT | Muscat Intl | 0.07 |
| OIIE | IKA | Tehran Imam Khomeini | 0.05 |
| OIKB | BND | **Bandar Abbas** — on the strait itself | 0.03 |

Bandar Abbas carries low movement weight but high signal value: it is the Iranian
naval and air hub *at* the chokepoint. Surface it in the UI regardless of weight.

**FIRs for airspace warnings:** OIIX (Tehran), OMAE (Emirates), OTDF (Doha),
OBBB (Bahrain), OKAC (Kuwait), OEJD (Jeddah), OOMM (Muscat), ORBB (Baghdad).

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

### Aviation-specific

14. **Weather is the dominant false positive.** Dubai fog (Dec–Feb) and
    sandstorms routinely cancel dozens of flights with zero geopolitical content.
    Before scoring a cancellation spike, check METAR at the hubs driving it; if
    visibility <1000m or a duststorm is reported, set `weatherConfounded: true`,
    halve the cancellation sub-signal's contribution, and label it in the UI.
    **Never render a weather delay as an escalation signal.**
15. **ADS-B traffic is diurnal and weekly.** Gulf traffic troughs ~02:00–05:00
    local every night. Baseline must be same-weekday **and** same-hour, or every
    night reads as an airspace closure.
16. **OpenSky coverage is volunteer-fed and uneven** — sparse over Iranian
    territory and open water. A low `airborneCount` is partly a coverage artifact.
    Track only *relative* change vs the bbox's own baseline; never compare
    absolute counts across regions.
17. **Rate limits.** OpenSky allows 400 req/day anonymous, 4000 registered. Poll
    at **5-minute** intervals (288/day), not the 60s used elsewhere. The aviation
    component's `asOf` will lag the rest of the payload — display its own
    timestamp, do not inherit the top-level one.
18. **Reroute ≠ cancel.** Airlines avoiding Iranian/Iraqi airspace reroute south
    over Saudi or via Egypt — longer flights, no cancellation. Cancel-rate alone
    misses this entirely, which is the most common real escalation response. If
    the provider exposes actual routing or block time, flag mean block-time
    inflation on Europe↔Gulf sectors as a sub-signal; if not, note the blind spot
    in the UI rather than implying the absence of cancellations means calm.
19. **Seasonal schedule shifts.** Hajj/Umrah surges at JED/RUH and the IATA season
    boundaries (late Mar, late Oct) step-change scheduled movements. Baselines
    must be rebuilt at season boundaries, not carried across them.
20. **Airport list may partially fail** — one hub 404ing must not void the
    component. Re-weight across the hubs that returned, exactly as §3 does for
    components, and drop `aviation` to `unavailable` only if hubs totalling >50%
    of movement weight are missing.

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
- **Component breakdown** — 6 horizontal bars, one per component, each showing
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

**c) New "Gulf Aviation Disruption" section**, placed directly after the Hormuz
section and before `.production-section` (line 1232). Copy the
`.hormuz-section` wrapper and `h3` pattern from **lines 1168–1170** (CSS lines
571–592) so it reads as a sibling panel, not a bolt-on.

Contents:

- **Four summary tiles** — `.ship-stat` markup (**lines 1212–1215**): Gulf
  aircraft airborne (with % vs baseline), 24h cancellations, 24h delay rate,
  highest airspace warning level.
- **Airport table** — reuse the `.production-section` table markup verbatim from
  **lines 1236–1283**; it already has the right column/badge idiom. Columns:
  Airport · Scheduled · Cancelled · Delayed · Cancel rate · Status. Sort by
  cancel rate descending. Use `.status-badge .status-stable` /
  `.status-critical-status` (**lines 1251–1252**) for the status column.
  **Pin OIKB Bandar Abbas visible** even when its rate is unremarkable — §4a.
- **Airspace warning list** — one row per FIR at level ≥1, coloured by level via
  `--warning` / `--secondary` / `--danger`. Reuse the news-item markup at
  **lines 962–982**.
- **Suspended routes** — plain list, hidden entirely when `[]`.
- **Weather confounder banner** — when `weatherConfounded` is true, show an
  explicit "cancellations partly weather-driven (low visibility at DXB)" note
  above the table. This is required, not decorative: it is the difference between
  the panel informing the reader and misleading them.
- **Airspace traffic sparkline** — 24h `airborneCount`, Chart.js line, same
  options shape as **lines 1434–1474**, with the baseline as a second dashed
  dataset so the gap is the story.

**d) Status badges** for band labels — copy `.status-badge` usage from
**lines 1251–1252**, CSS line 691.

**e)** Add `<script src="/public/js/hormuz-panel.js" type="module"></script>`
before the closing `</script>` block at line 1487, and call
`startHormuzPolling()` on load. Add a `#aviation` nav link alongside the existing
nav items so the new section is reachable.

---

## 7. Tests — `test/index-calc.test.js`

Cover `index-calc.js` only (it is pure — no mocks needed):

- Weight redistribution when 1, 2, and 3 components are unavailable.
- `confidence` drops correctly with stale vs unavailable components.
- Available weight < 0.50 → `band: 'unknown'`, `index: null`.
- `baseline === 0` and `mad === 0` → `null`, no `NaN`/`Infinity`.
- Band boundaries at exactly 39/40, 64/65, 84/85.
- Inverted signals (congestion, advisory, aviation) score *down* as raw value rises.
- Index clamps at 0 and 100.
- **Aviation/advisory correlation cap** — both at score 20 must not contribute
  more than 0.20 of the final index; surplus lands on `throughput`.
- **Weather confounding** — identical cancellation spike with
  `weatherConfounded: true` vs `false` produces a materially higher (less alarmed)
  aviation score in the confounded case.
- Aviation hub re-weighting when hubs are missing; `unavailable` only past the
  50% movement-weight threshold.
- A quiet 03:00 local `airborneCount` against a same-hour baseline scores near
  100, not near 0 (the diurnal trap, §5.15).
