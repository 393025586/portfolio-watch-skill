---
name: portfolio-watch
description: >-
  Use this skill when the user wants to monitor a stock/crypto portfolio and
  get alerted on what matters — e.g. "盯下我的 NVDA TSLA AAPL 有大事提醒我",
  "watch my positions", "alert me when something big happens". Generates a
  personalized Alva Portfolio Watch Playbook: a preference assessment first,
  then a macro→industry→company dashboard weighted by real position sizes,
  and a curated alert stream (Telegram + web trail) with explicit admission
  and ranking rules. Requires the `alva` skill for platform procedure.
metadata:
  author: shangguanfuhao1994
  version: v3.0.0
---

# /portfolio-watch — Personalized Portfolio Watch Playbook Generator

Turn one sentence into a running Alva Playbook that answers two questions,
continuously:

1. **Dashboard** — "what is the state of the world my money lives in, right
   now?" A current-data slice in three layers (macro → industry → company),
   shaped by who the user is.
2. **Alerts** — "of everything that just happened, what deserves my phone to
   buzz?" A curated stream with explicit admission rules and ranking rules,
   pushed to Telegram and kept as a browsable trail on the web dashboard.

**This skill owns the product methodology** — the preference assessment, the
three-layer indicator structure, horizon mixing, position weighting, and the
alert admission/ranking rules. **The `alva` skill owns platform procedure** —
feed lifecycle, jagent runtime, design system, release gates, push
verification. Where this file says "per `alva` skill", open that reference
and follow it exactly; never bypass its HARD-GATEs.

```
Phase 0  Preference assessment   → risk / frequency / holdings+weights
Phase 1  Resolve & map           → symbols, industries, benchmarks, weights
Phase 2  Data coverage & tier    → verify sources; plan degradations
Phase 3  Calibration             → per-asset and per-layer baselines
Phase 4  Feeds (two lanes)       → fast quant lane + slow synthesis lane
Phase 5  Dashboard playbook      → 3 layers × horizon mix × weight emphasis
Phase 6  Alert pipeline          → admission rules, ranking, format, trail
Phase 7  Release & push wiring   → empirically verified platform sequence
Phase 8  Verify & hand over
```

---

## Phase 0 — Preference Assessment (before building anything)

The same market event means different things to a retiree holding 60% AAPL
and a day trader flipping NVDA. Do not build a generic playbook. Establish
three facts about the user first:

| Question | Values | Drives |
|---|---|---|
| **Risk appetite** | conservative / balanced / aggressive | alert sensitivity, which signals get extra weight, dashboard tone |
| **Trading frequency** | intraday / swing (days–weeks) / long-term (months+) | horizon mix on dashboard, alert cadence, digest schedule |
| **Holdings & weights** | list of {symbol, % of portfolio} | layout prominence, exposure-weighted alert ranking, portfolio header |

Procedure:

1. Check Alva memory first (`~/memory/` per `alva` skill `references/memory.md`)
   — a returning user may already have an assessment on file. Confirm it in
   one line instead of re-asking.
2. Extract what the user's sentence already answers ("大事提醒我" → fewer
   alerts; "day trade" → intraday; explicit weights → use them).
3. Ask **one** compact question covering only the missing fields. Do not
   interrogate; this is a 20-second card, not a KYC form.
4. If the user declines or doesn't answer: defaults are **balanced / swing /
   equal weights**, and say so in the hand-over.
5. Persist the assessment to Alva memory so re-invocations and other
   playbooks can reuse it. Weights are sensitive — store percentages only,
   never dollar amounts unless the user volunteers them.

Mapping to build parameters:

- **Risk appetite** → NOTABLE/URGENT score bars (aggressive: 4/6 — only
  extremes; balanced: 3/5; conservative: 2/4 — earlier warnings) and signal
  emphasis (conservative: drawdown, level breaks, vol spikes score +1 extra;
  aggressive: momentum/volume signals unmodified).
- **Trading frequency** → fast-lane cadence (intraday: 5 min; swing: 15 min;
  long-term: hourly), dashboard horizon mix (Phase 5), digest schedule
  (intraday: session open+close; swing: daily close; long-term: weekly).
- **Weights** → normalize to sum 1.0 (missing → equal); expose as
  `exposure[symbol]` to the ranking formula and the layout engine.

---

## Phase 1 — Resolve & Map

1. **Symbols** — resolve per `alva` skill `references/data-skills.md`
   discovery (US raw, non-US dotted-suffix, crypto spot pairs). Never
   fabricate data for an uncovered symbol; offer the closest covered proxy.
2. **Industry mapping** — assign each holding an industry bucket and a
   liquid sector proxy ETF (semis→SMH, software/tech→XLK, consumer
   discretionary→XLY, energy→XLE, financials→XLF, healthcare→XLV,
   broad fallback→SPY; altcoins→BTC). Verify the guess against live company
   detail data, not memory. Holdings sharing a bucket share one industry
   panel and one industry data fetch.
3. **Playbook name** — subject-first, URL-safe, display name < 40 chars.

---

## Phase 2 — Data Coverage & Tier Plan

Run `alva whoami`; capture tier and channel. Verify each layer's sources in
this session (`list → summary → endpoint`), then write the degradation plan
into the build — tier-gated content is dropped **visibly**, never faked:

| Layer | Primary sources (verified free-tier) | Pro-tier enrichment | Degraded behavior |
|---|---|---|---|
| Macro | treasury rates (2Y/10Y), CPI & economic indicators, VIX + ^SPX/^IXIC via macro index, gold/oil via commodity | news for geopolitics narrative | quantitative proxies only, labeled "quant view — narrative off (tier)" |
| Industry | sector ETF klines (momentum, breadth vs SPY, 52w position) | industry news, X/KOL sentiment via Platform Data fintwit feeds | ETF quant panel only |
| Company | stock klines (daily+intraday), stock metrics (PE, margins, beta), earnings calendar, fundamentals | company news, KOL views | v2 signal engine + fundamentals snapshot |

Sentiment aggregation (Phase 6's noise-refinement rule) uses Alva Platform
Data fintwit feeds (`references/fintwit.md`) when readable on the user's
tier; otherwise the sentiment panel is dropped with a visible note.

---

## Phase 3 — Calibration

Never fixed thresholds. Everything is calibrated to the asset's or
indicator's own recent distribution, recomputed inside the feed each run:

- **Company**: ATR20% per holding (big move = 1.5×ATR), 20d average volume,
  52w high/low, 50d/200d MA — from daily klines (420-day window).
- **Industry**: same ATR treatment applied to each sector ETF; industry
  "cycle position" = ETF price vs its 200d MA and 52w range percentile.
- **Macro**: per-indicator baselines — VIX level bands plus ΔVIX vs its own
  20d stdev; 10Y yield daily change vs 20d stdev; index moves vs their ATR.
  A "2σ move in the 10Y" is the macro layer's equivalent of a company's
  1.5×ATR day.

---

## Phase 4 — Feeds: Two Lanes

Build per `alva` skill (`references/feed-lifecycle.md`, `feed-sdk.md`,
`jagent-runtime.md`). Two cronjobs, two feeds — because signal math and
synthesis have different cadences and different failure modes:

### Fast lane — `<slug>-signals` (cadence from trading frequency)

Deterministic quant engine, no LLM. Computes per run:

- **Company signals** (per holding): PRICE_MOVE (0.8/1.5/3×ATR → +1/+2/+3),
  VOLUME_SURGE (1.5/2.5× pace → +1/+2), LEVEL_BREAK (±0.3% of 52w/MA → +2),
  DIVERGENCE (≥1.5×ATR while sector ETF < 0.3× its ATR → +2).
- **Industry signals** (per sector bucket): ETF PRICE_MOVE vs its ATR,
  ETF vs SPY divergence, 200d-MA cycle cross.
- **Macro signals**: ΔVIX ≥ 2σ or VIX band change; |Δ10Y| ≥ 2σ; index move
  ≥ 1.5×ATR; gold/oil ≥ 2σ (geopolitical stress proxy).

Output groups: `watch/snapshot` (per-entity state incl. layer, exposure,
score, tier), `watch/signals` (event log — the web trail), `market/<SYM>`
(intraday series for charts), `notify/message` (push sidecar).

State: cooldowns and last-alert magnitudes in `ctx.kv` (90 min per
signal-per-entity; PRICE_MOVE re-fires only on +0.5×ATR extension).

### Slow lane — `<slug>-pulse` (hourly during market days)

Synthesis over **real upstream data only** (per `alva` skill
`references/alpi.md` / `@alva/alvaask`, content-legitimacy rules):

- **Aggregation, not exclusion**: pull scattered low-density items —
  KOL posts via Platform Data fintwit feeds, individual predictions — and
  compress them into indicators: bull/bear ratio per holding, sentiment
  index vs its 7-day baseline. The aggregate is admissible as an alert only
  when it moves materially (≥2σ of its own history); single posts never are.
- **Macro/industry narrative**: upcoming CPI/FOMC calendar items entering
  the 48h window; industry developments when news access exists.
- **Digest**: on the user's digest schedule, write a short "state of your
  portfolio" summary. If nothing cleared admission since the last digest,
  the digest says exactly that (see Phase 6.4).

Output groups: `pulse/indicators` (aggregated sentiment/positioning time
series), `pulse/items` (admitted items with layer/exposure/freshness
metadata — the trail), `notify/message` (its own sidecar).

alpi prompts are fixed at build time; user-editable instructions go through
the feed's `AGENTS.md` mechanism, not prompt rewrites.

---

## Phase 5 — Dashboard: the Current Slice

Build per `alva` skill (`references/playbook-creation.md` + design refs).
Hard rules verified in practice: live reads via `AlvaToolkit.AlvaClient`
only, no inline data literals, design-system CSS + lint, no in-iframe
app chrome, ECharts + canonical tab-resize handler when tabs coexist with
charts.

Structure top-to-bottom mirrors the impact hierarchy — macro first, then
industry, then company — but **emphasis is inverted by horizon and weight**:

1. **Portfolio header strip** (always first): exposure-weighted portfolio
   day move (Σ wᵢ × moveᵢ), alert tier of the day, sentiment index (if
   available), next calendar catalyst. One glance = "am I okay?".
2. **Macro panel**: VIX (level + band), 10Y & 2Y (level + Δ vs σ), CPI
   latest vs prior, index moves, gold/oil. Compact KPI row — this layer is
   context, not the hero, unless a macro signal is active (then its card
   gains the alert accent and moves the panel's anomaly first).
3. **Industry panel**: one card per sector bucket held — ETF day move vs
   ATR, cycle position (vs 200d MA, 52w percentile), divergence vs SPY,
   which holdings it covers and their combined exposure.
4. **Company panel**: one card per holding, **sized and ordered by
   exposure** — largest position gets the widest card (col-4 vs col-2) and
   first slot; ties break by current score. Card: price, day move, active
   signal tags, calibrated "big move" line, next earnings.
5. **Detail + trail**: per-entity detail (intraday chart, key levels,
   active signals) and the signal/items timeline — the web留痕 of every
   pushed alert, filterable by layer and by holding.

**Horizon mix by trading frequency** — same layers, different defaults:

| Frequency | Chart default | Company card emphasis | Macro emphasis |
|---|---|---|---|
| intraday | 5-min session | intraday move, volume pace | VIX + index intraday |
| swing | 30-min, 5 sessions | day move vs ATR, level distances | ΔVIX, Δ10Y daily |
| long-term | daily, 6 months | 52w position, MA distances, valuation snapshot | CPI trend, yield trend, cycle position |

**Deep-link contract (empirical)**: the hosted shell at
`alva.ai/u/<user>/playbooks/<name>` strips both `?focus=` and `#hash`
before the iframe. Still implement both (the direct
`…playbook.alva.ai/<name>/<ver>/index.html?focus=SYM` render honors them),
but rely on the structural fallback: default selection and card order are
severity-sorted, and the entity that fired an alert is by construction the
top-severity entity at that moment — so tapping an alert lands on the
matching content without a parameter. Document this in the README.

---

## Phase 6 — Alert Pipeline

Beyond the dashboard, decide what deserves the user's phone. Every candidate
(quant signal or synthesized item) passes four admission rules, then ranking.

### 6.1 Admission rules

1. **Personalized** — thresholds and emphasis come from the Phase 0
   assessment (risk → score bars and signal emphasis; frequency → cadence)
   and from Alva memory of prior feedback. If the user has said "stop
   pinging me about X", record it in memory and honor it here.
2. **Noise refined, not discarded** — low-density items (single posts,
   scattered predictions) are never admitted alone and never simply thrown
   away: the slow lane aggregates them into indicators (bull/bear ratio,
   sentiment index), and the *indicator's material move* (≥2σ vs its own
   history) is what gets admitted.
3. **Fresh** — every candidate carries an as-of timestamp. Do not push
   yesterday's story: quant signals expire with the cooldown window;
   synthesized items expire when superseded or older than one digest cycle;
   calendar items are admissible only inside their 48h approach window.
4. **宁缺毋滥** — event alerts default to silence (`<|SKIP_NOTIFICATION|>`
   on quiet runs). The scheduled digest always arrives, and when nothing
   cleared admission it says plainly: **"Nothing important happened —
   portfolio moved ±x.x%, all signals quiet."** Saying "nothing" is a
   feature; it builds the trust that makes the loud alerts credible.

### 6.2 Ranking rules

Every admitted item gets one priority score, used for ordering within an
alert message and on the dashboard trail:

```
priority = layer_reach × exposure × magnitude
  layer_reach: macro 3, industry 2, company 1   (影响面: wider layer wins)
  exposure:    Σ weights of affected holdings   (macro → 1.0 by definition;
               industry → bucket's combined weight; company → that holding's
               weight; equal weights when the user gave none)
  magnitude:   signal score or σ-multiple of the aggregated indicator move
```

Consequences the user will feel: a 2σ VIX spike outranks a 1.5×ATR move in
a 5% position; the same company signal matters 6× more in a 30% position
than in a 5% one. State the formula in the README.

### 6.3 Message format

Ordered by priority, capped at 3 items per message (rest → dashboard trail):

```
🚨 URGENT | Portfolio Watch — 14:32 ET
1. [MACRO] VIX +2.3σ to 24.1 (risk-off shift; affects all holdings)
2. [NVDA · 40%] PRICE MOVE -5.1% (1.6× ATR) + VOLUME 2.4× pace
Next: CPI print Thu · NVDA earnings 08-26
→ https://alva.ai/u/<user>/playbooks/<slug>
```

Tier prefix first; each line names layer, affected holding + weight, and
magnitude in the entity's own units; catalyst line only inside 30 days;
share URL last. Digest uses the same structure with a one-line portfolio
summary on top — or the "nothing important" line.

### 6.4 Web trail (留痕)

Every pushed item is also a record in `watch/signals` or `pulse/items` and
renders in the dashboard timeline with its layer, priority, and freshness
stamp. The alert and the trail read from the same feed records — one source
of truth, no drift between phone and web.

---

## Phase 7 — Release & Push Wiring (empirically verified sequence)

The platform's live behavior differs from older docs in two places; follow
this order:

1. Feed scripts to ALFS → `alva run` test → verify output groups non-empty.
2. `alva deploy create` per lane (`--push-notify` on both).
3. `alva automation publish` per feed (description states real sources,
   computation, and outputs).
4. **`alva feed set-visibility --id <feed_id> --visibility public`** — a
   direct `alva fs grant special:user:*` on feed directories is rejected
   (`PERMISSION_DENIED`); set-visibility after publish is the working path.
   Then verify an **unauthenticated** read of a `@last` path returns 200
   with real data.
5. HTML + README to `~/playbooks/<name>/` → `alva release playbook-draft`
   (both feeds in `--feeds`; `--tags` includes every holding verbatim
   uppercase) → `alva lint playbook` clean → screenshot the draft and
   confirm real data renders → `alva release playbook` with absolute
   `--readme-url`.
6. `alva alert enable --automation <user>/<each-feed>` — `--push-notify`
   alone delivers nothing. Trigger a real run per lane
   (`alva deploy trigger`), then verify sidecar `@last/1` freshness **and**
   `alva notification-history list-feed … --channel telegram` shows
   `status: sent`.
7. Free tier: 1-playbook cap — re-invocations update in place
   (`alva playbook delete` first only with explicit user consent).

First run sends a bootstrap alert ("watch is live" + each holding's
calibrated big-move threshold + share URL) — it doubles as the end-to-end
push test and teaches the user what their thresholds mean.

---

## Phase 8 — Verify & Hand Over

All must pass before claiming success: both feeds ran fresh with non-empty
groups; released page screenshot shows feed-backed data (not shells); a
real run delivered to the user's channel (`status: sent`); trail renders
the same items; alert links open the dashboard with the firing entity
first. Hand-over states: share URL, the assessment used (and defaults
applied), each holding's calibrated threshold in plain %, the alert rules
in two lines (admission + ranking), digest schedule, delivery channel
state, and how to change preferences (re-invoke; assessment is remembered).

---

## Reusability Contract

- Every number derives from the user's holdings + live data. No example
  values from this file, no remembered field names, no WebSearch numbers as
  data.
- Must work unchanged for: all-crypto (24/7 cadence, BTC benchmark, no
  earnings/CPI panels → crypto-native macro: BTC dominance, funding),
  non-US (dotted-suffix daily klines, local-currency labels), mixed,
  single-ticker (weight = 1.0), and weightless portfolios (equal weights,
  say so).
- Preference assessment is remembered per user, confirmed on re-invocation,
  never re-interrogated from scratch.
- Tier-gated panels and signals degrade visibly with a labeled note — never
  silently, never with fabricated data.
- Re-invocation with the same name updates feeds and playbook in place.

## Repo Layout (for reviewers)

- `SKILL.md` — this file: product methodology + build directives.
- `reference/built-playbook/` — artifacts of a real v2-generation build on
  Alva (feed script, dashboard HTML, playbook README) — evidence and
  reference implementation for the quant lane.
- `reference/monitor.py` — standalone local prototype of the company-layer
  signal engine (Python/yfinance), for offline logic validation.
- `archive/` — v1 (local-runner architecture), kept for provenance.
- `THINKING.md` — design rationale (the one-pager).
