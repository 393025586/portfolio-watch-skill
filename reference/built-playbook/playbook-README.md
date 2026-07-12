# NVDA · TSLA · AAPL Watch

## Overview

This playbook watches a three-stock portfolio the way its owner would: it
asks first who the owner is (risk appetite, trading rhythm, position sizes),
then keeps a live three-layer view — **macro → industry → company** — and
pushes only the information that clears explicit admission rules, ranked by
how much of the portfolio each item actually touches. Everything on the page
is read live from two backing automations at view time. Every push also lands
on the Alert Trail at the bottom of the page — phone and web never drift.

**Assessment used by this instance**: balanced sensitivity · swing horizon ·
**example weights NVDA 40% / TSLA 35% / AAPL 25%** (the owner did not supply
real weights; re-running the skill with actual percentages recalibrates
layout, ranking, and alerts).

## Data sources & freshness

**Fast lane** (`nvda-tsla-aapl-watch-signals`, every 15 min, 13:00–21:55 UTC
weekdays):

- US stock klines (Arrays `stocks/kline`): daily bars (420-day window) and
  5-min RTH bars for NVDA, TSLA, AAPL, sector ETFs SMH/XLY/XLK, and SPY.
- Macro (Arrays `macro/*`): VIX and S&P 500 (daily history + real-time
  quote), US 2Y/10Y treasury yields, gold (GCUSD) and WTI oil (CLUSD) daily
  bars.
- Earnings calendar (Arrays `stocks/earnings-calendar`), 90-day window.

**Slow lane** (`nvda-tsla-aapl-watch-pulse`, hourly 12:15–22:15 UTC
weekdays):

- Alva Platform KOL sentiment (`kol-ticker-sentiment` public feed): per-ticker
  bull/bear counts across tracked finance accounts, aggregated by Alva.
- The fast lane's own outputs (read upstream) for the daily digest.

**Fresh** means: during regular trading hours, company/industry data is at
most ~15 minutes + one 5-min bar old; VIX/S&P quotes are real-time at run
time; treasury/commodity values are daily and marked "as of" when stale.
Macro signals are display-only unless their data is from the current session
(stale data never fires an alert).

## The three layers

| Layer | Entities | Signals | Score |
|---|---|---|---|
| **Macro** (reach 3) | VIX, S&P 500, US 10Y, US 2Y, gold, oil | day move ≥ 2σ / 3σ of its own 20-day distribution | 3 / 5 |
| **Industry** (reach 2) | SMH (semis), XLY (consumer disc.), XLK (tech) | SECTOR_MOVE ≥ 1.5×/3× ATR; SECTOR_DIVERGENCE vs SPY; CYCLE_CROSS at 200d MA | 2–3 / 2 / 2 |
| **Company** (reach 1) | NVDA, TSLA, AAPL | PRICE_MOVE (0.8/1.5/3× ATR), VOLUME_SURGE (1.5/2.5× pace), LEVEL_BREAK (±0.3% of 52w/MA), DIVERGENCE vs sector ETF | 1–3 / 1–2 / 2 / 2 |

All thresholds are calibrated to each entity's **own** recent distribution
(ATR20 for prices, 20-day σ for macro deltas), recomputed every run. A "big
move" for TSLA (ATR ≈ 4.7%) is not a big move for AAPL (ATR ≈ 2.7%), and a
2σ VIX day is the macro equivalent.

## Alert rules

### Admission (what may buzz the phone)

1. **Personalized** — thresholds come from the assessment: balanced →
   NOTABLE at entity score ≥ 3, URGENT at ≥ 5.
2. **Noise aggregated, not discarded** — single KOL posts never alert.
   The pulse lane compresses them into per-holding bull/bear ratios
   (7-day KOL counts); only a material shift of the *aggregate* (≥ 20 pts
   of bull-ratio with ≥ 3 KOLs) is admissible.
3. **Fresh** — signals expire with their 90-min cooldown (PRICE_MOVE may
   re-fire early only if the move extends ≥ 0.5× ATR); macro signals
   require same-session data; sentiment shifts compare against the prior
   reading only.
4. **宁缺毋滥** — event runs with nothing admitted push nothing. The daily
   close digest always arrives and will say plainly: *"Nothing important
   happened — all signals quiet today."*

### Ranking (what comes first when several fire)

```
priority = layer_reach × exposure × magnitude
  layer_reach:  macro 3 · industry 2 · company 1
  exposure:     macro = 1.0 · industry = covered holdings' combined weight
                · company = that holding's weight
  magnitude:    the entity's fired signal score
```

A 2σ VIX spike (3 × 1.0 × 3 = 9) outranks NVDA testing its 50d MA
(1 × 0.4 × 2 = 0.8). The same signal on NVDA (40%) ranks 1.6× higher than
on AAPL (25%). Messages carry at most 3 items; the rest stay on the trail.

### Worked example (2026-07-10 session)

NVDA closed +4.5% intraday — 1.4× its ATR20 of 3.2%, scoring PRICE_MOVE +1.
Entity score 1 < 3 (balanced NOTABLE bar), so no push; the dashboard showed
WATCH. TSLA sat within 0.2% of its 50d MA (LEVEL_BREAK +2, still < 3).
Weighted portfolio move: 0.4×(+4.0%) + 0.35×(+0.3%) + 0.25×(−0.3%) = +1.6%,
which is exactly what that evening's digest reported, followed by "Nothing
important happened."

## Blind spots

- **Example weights.** Position sizes here are illustrative, not the owner's
  real book. All exposure-weighted numbers inherit that assumption.
- **No news/headline signal.** News endpoints are Pro-tier; the free-tier
  build reads price, volume, levels, rates, and aggregated KOL sentiment. A
  headline with no market or KOL footprint will not alert.
- **KOL sentiment coverage is finite.** Ratios are computed over Alva's
  tracked-account universe; a quiet week can mean "no tracked KOL posted",
  not "no opinion exists". The minimum-3-KOL rule guards against tiny bases.
- **RTH only for equities.** Pre/post-market gaps show up in the first
  regular-hours bars, not before.
- **Treasury/commodity values are daily.** An intraday yield shock appears
  only after the daily print; VIX and S&P are the intraday macro sentinels.
- **Deep-link params don't survive the hosted shell** (verified). The
  landing still matches the alert: cards and the default detail are sorted
  by priority, and the alerting entity is by construction on top. The
  direct render URL honors `?focus=NVDA` explicitly.
- **Cooldowns trade recall for calm** — a grinding move alerts at most ~4
  times a session by design.

## Legal

Not investment advice. Signals describe statistical unusualness, not
direction or recommendation.
