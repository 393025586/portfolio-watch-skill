---
name: portfolio-watch
description: Use this skill when the user wants to monitor stocks or a portfolio, watch for big moves or news, set up price alerts, or says things like "盯下我的 NVDA TSLA AAPL 有大事提醒我" / "watch my positions" / "alert me when X moves". Generates a complete Portfolio Watch Playbook with a live dashboard and Telegram alerts.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Bash(python3 *)
  - Bash(pip3 *)
  - Bash(mkdir *)
  - Bash(ls *)
  - Bash(cat *)
  - WebSearch
  - WebFetch
---

# /portfolio-watch — Portfolio Watch Playbook Generator

Parse a natural-language watchlist request and produce a self-contained, runnable
Portfolio Watch Playbook: a monitoring script, a live HTML dashboard, and
Telegram push alerts wired to the user's existing bot.

Arguments passed: `$ARGUMENTS`

---

## Overview

When this skill runs it produces four artifacts inside `~/.alva/playbooks/<slug>/`:

| Artifact | Role |
|---|---|
| `config.json` | Tickers, thresholds, calibration, Telegram wiring |
| `monitor.py` | Runs on schedule; computes signals; regenerates dashboard; sends alerts |
| `dashboard.html` | Self-contained HTML/JS dashboard; regenerated every cycle |
| `state.json` | Persisted signal state (dedup, cooldowns, last prices) |

The monitoring script is scheduled via CronCreate so it runs automatically.

---

## Phase 1 — Parse Intent

Extract from `$ARGUMENTS` (or ask if genuinely ambiguous):

1. **Ticker list** — recognize raw symbols (NVDA, TSLA, AAPL), Chinese (贵州茅台 → 600519.SS),
   crypto (BTC → BTC-USD), and handle multi-word company names via a quick WebSearch if unsure.
   Resolve each to a canonical yfinance-compatible symbol.

2. **Sensitivity** — default to `medium` unless the user says:
   - "大事 / big moves / major events" → `high` (fewer, higher-confidence alerts)
   - "任何动静 / anything / every move" → `low` (noisier but catches early signals)
   - "急涨急跌 / fast moves" → `high` with tighter intraday window

3. **Playbook name** — derive a short slug from the tickers, e.g. `nvda-tsla-aapl-watch`.
   If the user already named it, use that.

4. **Alert channel** — default to Telegram (check `~/.claude/channels/telegram/access.json`
   exists; if not found, note in output that the user needs `/telegram:configure` first but
   proceed with dashboard-only mode).

---

## Phase 2 — Ticker Context

For each resolved ticker, briefly research (one WebSearch per ticker is fine):

- **Sector / industry** — needed to detect correlation divergence
- **Typical daily volatility** — so "big move" is calibrated to the stock, not a fixed ±2%
  (NVDA moves more than KO; a fixed threshold would spam on NVDA and miss moves on KO)
- **Current price range** — to anchor the dashboard scale
- **Upcoming catalysts** — earnings date, known events in the next 30 days

Build a per-ticker calibration table:

```
ticker | sector | 20d_atr_pct | usual_volume_m | next_catalyst
NVDA   | Semis  | 3.8%        | 45M            | Earnings 2025-08-27
TSLA   | EV     | 4.2%        | 95M            | None known
AAPL   | Tech   | 1.6%        | 55M            | WWDC 2025-06-09
```

Use this table when writing config.json thresholds and when writing the signal
detection logic in monitor.py. Never hard-code fixed ±2% thresholds.

---

## Phase 3 — Signal Framework

The monitoring script detects five signal types. Each fires independently; scores
are additive for the same ticker in the same 30-minute window.

### Signal definitions

| Signal | What it checks | Score |
|---|---|---|
| **PRICE_MOVE** | Intraday % change vs ticker's ATR. Fires at 0.8× ATR (minor), 1.5× ATR (notable), 3× ATR (extreme) | 1 / 2 / 3 |
| **VOLUME_SURGE** | Volume pace (current volume ÷ elapsed trading-day fraction) vs 20d avg volume. Fires at 1.5× (notable), 2.5× (extreme) | 1 / 2 |
| **NEWS_BREAK** | Significant news in last 60 min (see detection below) | 1 / 2 |
| **LEVEL_BREAK** | Price crosses 52w-high, 52w-low, or 50/200-day MA (within ±0.3% buffer) | 2 |
| **DIVERGENCE** | Ticker moves >1.5× ATR while same-sector peers are flat (±0.3%). Indicates stock-specific event | 2 |

### Alert tiers (total score in window)

| Tier | Score | Action |
|---|---|---|
| `WATCH` | 1 | Update dashboard silently, no alert |
| `NOTABLE` | 2–3 | Send Telegram alert |
| `URGENT` | 4+ | Send Telegram alert with 🚨 prefix |

When `sensitivity = high`: raise NOTABLE threshold to 3 (fewer alerts).
When `sensitivity = low`: lower NOTABLE threshold to 1 (alert on every signal).

### Deduplication

Before sending an alert, check `state.json` cooldowns:
- Same ticker + same signal type: suppress if fired within last 90 minutes
- PRICE_MOVE specifically: suppress if price has not moved an additional 0.5× ATR since
  last alert for this ticker

---

## Phase 4 — Generate `config.json`

Write to `~/.alva/playbooks/<slug>/config.json`:

```json
{
  "playbook": "<slug>",
  "created_at": "<ISO timestamp>",
  "sensitivity": "<low|medium|high>",
  "tickers": [
    {
      "symbol": "NVDA",
      "display": "NVIDIA",
      "sector": "Semiconductors",
      "atr_pct": 3.8,
      "avg_volume": 45000000,
      "next_catalyst": "Earnings 2025-08-27"
    }
  ],
  "thresholds": {
    "notable_score": 2,
    "urgent_score": 4,
    "cooldown_minutes": 90,
    "news_lookback_minutes": 60
  },
  "schedule": {
    "cron": "*/5 9-16 * * 1-5",
    "timezone": "America/New_York",
    "note": "Every 5 min, 9 AM–4 PM ET, Mon–Fri"
  },
  "telegram": {
    "token_file": "~/.claude/channels/telegram/.env",
    "access_file": "~/.claude/channels/telegram/access.json"
  },
  "dashboard_path": "~/.alva/playbooks/<slug>/dashboard.html"
}
```

Substitute real values derived from Phase 2 research. Do not leave placeholder strings.

---

## Phase 5 — Generate `monitor.py`

Write to `~/.alva/playbooks/<slug>/monitor.py`. The script must:

1. Load `config.json` and `state.json` (create state if missing).
2. For each ticker, fetch via yfinance:
   - `ticker.history(period="1d", interval="5m")` for intraday data
   - `ticker.info` for 52w high/low, avg volume, current price
   - `ticker.news` for recent news items (last 60 min)
3. Compute all five signals against the thresholds from config.
4. Score and tier each fired signal.
5. Deduplicate against `state.json`.
6. Update `state.json` with new signal state.
7. If any NOTABLE or URGENT signals:
   a. Compose Telegram message (see Phase 6 format)
   b. Send via Telegram Bot API (credentials from config's token_file)
8. Regenerate `dashboard.html` (see Phase 7 template)
9. Print a one-line status log: `[HH:MM] Checked 3 tickers. 1 alert sent. Dashboard updated.`

Use this exact Python structure as the starting point (customize thresholds and ticker
list to match config.json):

```python
#!/usr/bin/env python3
"""Portfolio Watch monitor — generated by /portfolio-watch skill."""

import json, os, sys, time, re
from datetime import datetime, timezone, timedelta
from pathlib import Path
import urllib.request, urllib.parse

PLAYBOOK_DIR = Path(__file__).parent
CONFIG = json.loads((PLAYBOOK_DIR / "config.json").read_text())
STATE_FILE = PLAYBOOK_DIR / "state.json"
DASHBOARD_FILE = PLAYBOOK_DIR / "dashboard.html"

# ── helpers ──────────────────────────────────────────────────────────────────

def load_state():
    if STATE_FILE.exists():
        return json.loads(STATE_FILE.read_text())
    return {"signals": [], "cooldowns": {}, "last_prices": {}}

def save_state(state):
    STATE_FILE.write_text(json.dumps(state, indent=2, default=str))

def now_et():
    try:
        import zoneinfo
        tz = zoneinfo.ZoneInfo("America/New_York")
    except Exception:
        tz = timezone(timedelta(hours=-5))
    return datetime.now(tz)

def tg_send(text: str):
    token_path = Path(CONFIG["telegram"]["token_file"]).expanduser()
    if not token_path.exists():
        print("  [telegram] token file not found — skipping alert")
        return
    token = ""
    for line in token_path.read_text().splitlines():
        if line.startswith("TELEGRAM_BOT_TOKEN="):
            token = line.split("=", 1)[1].strip()
    if not token:
        print("  [telegram] no token found — skipping alert")
        return

    access_path = Path(CONFIG["telegram"]["access_file"]).expanduser()
    chat_ids = []
    if access_path.exists():
        access = json.loads(access_path.read_text())
        chat_ids = access.get("allowFrom", [])
    if not chat_ids:
        print("  [telegram] no allowFrom recipients — skipping alert")
        return

    url = f"https://api.telegram.org/bot{token}/sendMessage"
    for chat_id in chat_ids:
        payload = json.dumps({
            "chat_id": chat_id,
            "text": text,
            "parse_mode": "HTML",
            "disable_web_page_preview": True
        }).encode()
        req = urllib.request.Request(url, data=payload,
                                     headers={"Content-Type": "application/json"})
        try:
            urllib.request.urlopen(req, timeout=10)
        except Exception as e:
            print(f"  [telegram] send failed: {e}")

# ── signal detection ─────────────────────────────────────────────────────────

def compute_signals(ticker_cfg: dict, info: dict, hist, news_items: list) -> list:
    """Return list of {type, score, detail} for this ticker."""
    signals = []
    symbol = ticker_cfg["symbol"]
    atr_pct = ticker_cfg["atr_pct"] / 100.0
    avg_vol = ticker_cfg["avg_volume"]

    if hist is None or hist.empty:
        return signals

    open_price = float(hist.iloc[0]["Open"])
    current_price = float(hist.iloc[-1]["Close"])
    intraday_pct = (current_price - open_price) / open_price if open_price else 0

    # PRICE_MOVE
    ratio = abs(intraday_pct) / atr_pct if atr_pct > 0 else 0
    if ratio >= 3.0:
        signals.append({"type": "PRICE_MOVE", "score": 3,
                        "detail": f"{intraday_pct:+.1%} ({ratio:.1f}× ATR)"})
    elif ratio >= 1.5:
        signals.append({"type": "PRICE_MOVE", "score": 2,
                        "detail": f"{intraday_pct:+.1%} ({ratio:.1f}× ATR)"})
    elif ratio >= 0.8:
        signals.append({"type": "PRICE_MOVE", "score": 1,
                        "detail": f"{intraday_pct:+.1%} ({ratio:.1f}× ATR)"})

    # VOLUME_SURGE
    et = now_et()
    market_open = et.replace(hour=9, minute=30, second=0, microsecond=0)
    market_close = et.replace(hour=16, minute=0, second=0, microsecond=0)
    elapsed_frac = max(0.05, min(1.0,
        (et - market_open).total_seconds() /
        (market_close - market_open).total_seconds()
    ))
    current_vol = float(hist["Volume"].sum())
    vol_pace = current_vol / elapsed_frac
    vol_ratio = vol_pace / avg_vol if avg_vol > 0 else 0
    if vol_ratio >= 2.5:
        signals.append({"type": "VOLUME_SURGE", "score": 2,
                        "detail": f"{vol_ratio:.1f}× avg volume pace"})
    elif vol_ratio >= 1.5:
        signals.append({"type": "VOLUME_SURGE", "score": 1,
                        "detail": f"{vol_ratio:.1f}× avg volume pace"})

    # NEWS_BREAK
    cutoff = time.time() - CONFIG["thresholds"]["news_lookback_minutes"] * 60
    recent_news = [n for n in (news_items or []) if n.get("providerPublishTime", 0) > cutoff]
    if len(recent_news) >= 3:
        signals.append({"type": "NEWS_BREAK", "score": 2,
                        "detail": f"{len(recent_news)} news items in last {CONFIG['thresholds']['news_lookback_minutes']}min"})
    elif len(recent_news) >= 1:
        signals.append({"type": "NEWS_BREAK", "score": 1,
                        "detail": recent_news[0].get("title", "Breaking news")[:80]})

    # LEVEL_BREAK
    week52_high = info.get("fiftyTwoWeekHigh")
    week52_low = info.get("fiftyTwoWeekLow")
    ma50 = info.get("fiftyDayAverage")
    ma200 = info.get("twoHundredDayAverage")
    buffer = 0.003
    for level_name, level_val in [("52w-high", week52_high), ("52w-low", week52_low),
                                   ("50d-MA", ma50), ("200d-MA", ma200)]:
        if level_val and abs(current_price - level_val) / level_val < buffer:
            signals.append({"type": "LEVEL_BREAK", "score": 2,
                            "detail": f"Testing {level_name} ${level_val:.2f}"})
            break

    return signals

def is_in_cooldown(state: dict, symbol: str, sig_type: str) -> bool:
    key = f"{symbol}:{sig_type}"
    last_fire = state["cooldowns"].get(key)
    if not last_fire:
        return False
    cooldown_sec = CONFIG["thresholds"]["cooldown_minutes"] * 60
    return (time.time() - last_fire) < cooldown_sec

def set_cooldown(state: dict, symbol: str, sig_type: str):
    state["cooldowns"][f"{symbol}:{sig_type}"] = time.time()

# ── Telegram message format ───────────────────────────────────────────────────

def format_alert(symbol: str, ticker_cfg: dict, signals: list,
                 total_score: int, current_price: float, intraday_pct: float) -> str:
    notable = CONFIG["thresholds"]["notable_score"]
    urgent = CONFIG["thresholds"]["urgent_score"]
    if total_score >= urgent:
        prefix = "🚨 URGENT"
    else:
        prefix = "🔔 NOTABLE"

    et_str = now_et().strftime("%H:%M ET")
    display = ticker_cfg.get("display", symbol)
    lines = [f"{prefix} | <b>{symbol}</b> ({display}) — {et_str}"]
    lines.append(f"Price: <b>${current_price:.2f}</b>  ({intraday_pct:+.1%} today)")
    lines.append("")
    for s in signals:
        icon = "●" if s["score"] >= 2 else "○"
        lines.append(f"{icon} [{s['type']}] {s['detail']}")

    catalyst = ticker_cfg.get("next_catalyst")
    if catalyst:
        lines.append(f"\n<i>Upcoming: {catalyst}</i>")

    dashboard = Path(CONFIG["dashboard_path"]).expanduser()
    lines.append(f"\n📊 Dashboard: <code>{dashboard}</code>")
    return "\n".join(lines)

# ── dashboard regeneration ────────────────────────────────────────────────────

def regenerate_dashboard(all_data: list):
    """Writes a fresh dashboard.html from all_data collected this cycle."""
    tickers_json = json.dumps(all_data, default=str)
    config_json = json.dumps(CONFIG, default=str)
    updated = now_et().strftime("%Y-%m-%d %H:%M ET")
    html = DASHBOARD_HTML_TEMPLATE.replace("__TICKERS_JSON__", tickers_json)
    html = html.replace("__CONFIG_JSON__", config_json)
    html = html.replace("__UPDATED__", updated)
    DASHBOARD_FILE.write_text(html)

# ── main loop ─────────────────────────────────────────────────────────────────

def main():
    try:
        import yfinance as yf
    except ImportError:
        print("Installing yfinance...")
        os.system(f"{sys.executable} -m pip install yfinance -q")
        import yfinance as yf

    state = load_state()
    alerts_sent = 0
    all_data = []
    et_now = now_et().strftime("%H:%M")

    for ticker_cfg in CONFIG["tickers"]:
        symbol = ticker_cfg["symbol"]
        try:
            t = yf.Ticker(symbol)
            hist = t.history(period="1d", interval="5m")
            info = t.info or {}
            news = t.news or []

            current_price = float(hist.iloc[-1]["Close"]) if not hist.empty else 0
            open_price = float(hist.iloc[0]["Open"]) if not hist.empty else current_price
            intraday_pct = (current_price - open_price) / open_price if open_price else 0
            prev_close = info.get("previousClose") or open_price
            day_change_pct = (current_price - prev_close) / prev_close if prev_close else 0

            signals = compute_signals(ticker_cfg, info, hist, news)

            # Filter cooldowns
            new_signals = [s for s in signals
                           if not is_in_cooldown(state, symbol, s["type"])]

            total_score = sum(s["score"] for s in new_signals)
            notable_threshold = CONFIG["thresholds"]["notable_score"]
            urgent_threshold = CONFIG["thresholds"]["urgent_score"]

            if total_score >= notable_threshold:
                msg = format_alert(symbol, ticker_cfg, new_signals,
                                   total_score, current_price, intraday_pct)
                tg_send(msg)
                alerts_sent += 1
                for s in new_signals:
                    set_cooldown(state, symbol, s["type"])

            # Save to all_data for dashboard
            all_data.append({
                "symbol": symbol,
                "display": ticker_cfg.get("display", symbol),
                "sector": ticker_cfg.get("sector", ""),
                "price": round(current_price, 2),
                "intraday_pct": round(intraday_pct * 100, 2),
                "day_change_pct": round(day_change_pct * 100, 2),
                "signals": signals,
                "new_signals": new_signals,
                "total_score": total_score,
                "next_catalyst": ticker_cfg.get("next_catalyst", ""),
                "week52_high": info.get("fiftyTwoWeekHigh"),
                "week52_low": info.get("fiftyTwoWeekLow"),
                "ma50": info.get("fiftyDayAverage"),
                "ma200": info.get("twoHundredDayAverage"),
                "history": [
                    {"t": str(idx), "c": round(float(row["Close"]), 2),
                     "v": int(row["Volume"])}
                    for idx, row in hist.iterrows()
                ] if not hist.empty else [],
                "recent_news": [
                    {"title": n.get("title", ""), "url": n.get("link", ""),
                     "ts": n.get("providerPublishTime", 0)}
                    for n in (news or [])[:5]
                ]
            })

            state["last_prices"][symbol] = current_price
            status = "🔔" if total_score >= notable_threshold else "✓"
            print(f"  {status} {symbol}: ${current_price:.2f} ({intraday_pct:+.1%}) "
                  f"score={total_score}")

        except Exception as e:
            print(f"  ✗ {symbol}: error — {e}")
            all_data.append({"symbol": symbol, "error": str(e)})

    # Record signal history (keep last 200 events)
    new_events = []
    for d in all_data:
        for s in d.get("new_signals", []):
            new_events.append({
                "ts": now_et().isoformat(),
                "symbol": d["symbol"],
                "type": s["type"],
                "score": s["score"],
                "detail": s["detail"]
            })
    state["signals"] = (new_events + state.get("signals", []))[:200]
    save_state(state)

    regenerate_dashboard(all_data)
    print(f"[{et_now}] Checked {len(CONFIG['tickers'])} tickers. "
          f"{alerts_sent} alert(s) sent. Dashboard updated.")

# ── HTML dashboard template (inline) ─────────────────────────────────────────

DASHBOARD_HTML_TEMPLATE = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Portfolio Watch</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4/dist/chart.umd.min.js"></script>
<style>
  :root{--bg:#0f1117;--card:#1a1d27;--border:#2a2d3a;--text:#e2e4ed;
    --muted:#6b7280;--green:#22c55e;--red:#ef4444;--yellow:#f59e0b;--blue:#3b82f6}
  *{box-sizing:border-box;margin:0;padding:0}
  body{background:var(--bg);color:var(--text);font-family:system-ui,sans-serif;
    font-size:14px;line-height:1.5}
  header{padding:16px 24px;border-bottom:1px solid var(--border);
    display:flex;justify-content:space-between;align-items:center}
  header h1{font-size:18px;font-weight:600;letter-spacing:.5px}
  .updated{color:var(--muted);font-size:12px}
  main{padding:20px 24px;display:grid;gap:20px}
  .overview{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:12px}
  .ticker-card{background:var(--card);border:1px solid var(--border);border-radius:10px;
    padding:16px;cursor:pointer;transition:border-color .2s}
  .ticker-card:hover{border-color:var(--blue)}
  .ticker-card.has-alert{border-left:3px solid var(--yellow)}
  .ticker-card.urgent{border-left:3px solid var(--red)}
  .tc-symbol{font-size:18px;font-weight:700;margin-bottom:2px}
  .tc-display{font-size:12px;color:var(--muted);margin-bottom:8px}
  .tc-price{font-size:22px;font-weight:600}
  .tc-change{font-size:13px;margin-top:2px}
  .up{color:var(--green)} .down{color:var(--red)} .flat{color:var(--muted)}
  .tc-signals{margin-top:10px;display:flex;flex-wrap:wrap;gap:4px}
  .signal-badge{font-size:11px;padding:2px 7px;border-radius:4px;font-weight:500}
  .badge-PRICE_MOVE{background:#1d3a2e;color:var(--green)}
  .badge-VOLUME_SURGE{background:#2d2a1a;color:var(--yellow)}
  .badge-NEWS_BREAK{background:#1a2a3d;color:var(--blue)}
  .badge-LEVEL_BREAK{background:#2d1a2d;color:#c084fc}
  .badge-DIVERGENCE{background:#2d1a1a;color:var(--red)}
  .detail-panel{background:var(--card);border:1px solid var(--border);
    border-radius:10px;padding:20px;display:none}
  .detail-panel.open{display:block}
  .detail-header{display:flex;justify-content:space-between;align-items:flex-start;
    margin-bottom:16px}
  .detail-symbol{font-size:22px;font-weight:700}
  .detail-meta{font-size:12px;color:var(--muted);margin-top:4px}
  .chart-container{height:160px;margin-bottom:16px}
  .section-title{font-size:12px;font-weight:600;color:var(--muted);
    text-transform:uppercase;letter-spacing:.8px;margin-bottom:8px}
  .news-list{list-style:none}
  .news-list li{padding:6px 0;border-bottom:1px solid var(--border);font-size:13px}
  .news-list li:last-child{border:none}
  .news-list a{color:var(--blue);text-decoration:none}
  .news-list a:hover{text-decoration:underline}
  .signal-timeline{background:var(--card);border:1px solid var(--border);
    border-radius:10px;padding:20px}
  .event-row{display:flex;align-items:flex-start;gap:12px;padding:8px 0;
    border-bottom:1px solid var(--border)}
  .event-row:last-child{border:none}
  .event-time{font-size:11px;color:var(--muted);min-width:80px}
  .event-sym{font-weight:600;min-width:50px}
  .event-detail{font-size:12px;color:var(--muted)}
  .levels-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:12px}
  .level-item{background:var(--bg);border-radius:6px;padding:8px 10px}
  .level-label{font-size:11px;color:var(--muted)}
  .level-val{font-size:14px;font-weight:600;margin-top:2px}
  .close-btn{background:none;border:1px solid var(--border);color:var(--muted);
    padding:4px 10px;border-radius:6px;cursor:pointer;font-size:12px}
  .close-btn:hover{color:var(--text)}
  .catalyst-tag{display:inline-block;margin-top:8px;font-size:11px;
    background:#1a2035;color:#93c5fd;padding:3px 8px;border-radius:4px}
  .no-events{color:var(--muted);font-size:13px;padding:8px 0}
  .tabs{display:flex;gap:8px;margin-bottom:12px;flex-wrap:wrap}
  .tab{padding:5px 12px;border-radius:6px;border:1px solid var(--border);
    cursor:pointer;font-size:12px;background:none;color:var(--muted)}
  .tab.active{background:var(--blue);color:#fff;border-color:var(--blue)}
</style>
</head>
<body>
<header>
  <h1>Portfolio Watch</h1>
  <span class="updated">Updated __UPDATED__</span>
</header>
<main>
  <div class="overview" id="overview"></div>
  <div class="detail-panel" id="detail"></div>
  <div class="signal-timeline">
    <div class="section-title">Signal Timeline</div>
    <div class="tabs" id="timeline-tabs"></div>
    <div id="timeline"></div>
  </div>
</main>

<script>
const TICKERS = __TICKERS_JSON__;
const CONFIG = __CONFIG_JSON__;

function chg(v){
  if(v===undefined||v===null)return '';
  const c=v>0?'up':v<0?'down':'flat';
  const s=v>0?'+':'';
  return `<span class="${c}">${s}${v.toFixed(2)}%</span>`;
}

function scoreColor(score){
  if(score>=CONFIG.thresholds.urgent_score)return'var(--red)';
  if(score>=CONFIG.thresholds.notable_score)return'var(--yellow)';
  return'var(--muted)';
}

const charts={};

function renderOverview(){
  const el=document.getElementById('overview');
  el.innerHTML=TICKERS.map((t,i)=>{
    if(t.error)return`<div class="ticker-card"><div class="tc-symbol">${t.symbol}</div>
      <div class="tc-display" style="color:var(--red)">Error: ${t.error}</div></div>`;
    const cls=t.total_score>=(CONFIG.thresholds.urgent_score)?'urgent':
      t.total_score>=(CONFIG.thresholds.notable_score)?'has-alert':'';
    const badges=(t.signals||[]).map(s=>
      `<span class="signal-badge badge-${s.type}">${s.type.replace('_',' ')}</span>`
    ).join('');
    return`<div class="ticker-card ${cls}" onclick="openDetail(${i})">
      <div class="tc-symbol">${t.symbol}</div>
      <div class="tc-display">${t.display||''} <span style="color:var(--muted);font-size:11px">${t.sector||''}</span></div>
      <div class="tc-price">$${(t.price||0).toFixed(2)}</div>
      <div class="tc-change">Today: ${chg(t.day_change_pct)} &nbsp; Intraday: ${chg(t.intraday_pct)}</div>
      ${t.next_catalyst?`<div class="catalyst-tag">📅 ${t.next_catalyst}</div>`:''}
      ${badges?`<div class="tc-signals">${badges}</div>`:''}
    </div>`;
  }).join('');
}

function openDetail(i){
  const t=TICKERS[i];
  const panel=document.getElementById('detail');
  if(!t||t.error){panel.className='detail-panel';return;}

  const history=t.history||[];
  const labels=history.map(h=>h.t.slice(11,16));
  const prices=history.map(h=>h.c);

  const newsHtml=(t.recent_news||[]).length>0
    ?'<ul class="news-list">'+
      (t.recent_news||[]).map(n=>
        `<li><a href="${n.url}" target="_blank">${n.title}</a></li>`
      ).join('')+'</ul>'
    :'<p class="no-events">No recent news</p>';

  const sigHtml=(t.signals||[]).length>0
    ?(t.signals||[]).map(s=>
      `<div style="padding:6px 0;border-bottom:1px solid var(--border)">
        <span class="signal-badge badge-${s.type}">${s.type.replace('_',' ')}</span>
        <span style="margin-left:8px;font-size:13px">${s.detail}</span>
        <span style="float:right;font-size:11px;color:${scoreColor(s.score)}">score +${s.score}</span>
      </div>`
    ).join('')
    :'<p class="no-events">No signals this cycle</p>';

  panel.innerHTML=`
    <div class="detail-header">
      <div>
        <div class="detail-symbol">${t.symbol} <span style="font-size:16px;font-weight:400">${t.display||''}</span></div>
        <div class="detail-meta">${t.sector||''} &nbsp;|&nbsp; $${(t.price||0).toFixed(2)} &nbsp;
          Today: ${chg(t.day_change_pct)}</div>
      </div>
      <button class="close-btn" onclick="document.getElementById('detail').className='detail-panel'">✕ Close</button>
    </div>
    <div class="chart-container"><canvas id="price-chart-${i}"></canvas></div>
    <div class="levels-grid">
      ${t.week52_high?`<div class="level-item"><div class="level-label">52w High</div><div class="level-val">$${t.week52_high.toFixed(2)}</div></div>`:''}
      ${t.week52_low?`<div class="level-item"><div class="level-label">52w Low</div><div class="level-val">$${t.week52_low.toFixed(2)}</div></div>`:''}
      ${t.ma50?`<div class="level-item"><div class="level-label">50d MA</div><div class="level-val">$${t.ma50.toFixed(2)}</div></div>`:''}
      ${t.ma200?`<div class="level-item"><div class="level-label">200d MA</div><div class="level-val">$${t.ma200.toFixed(2)}</div></div>`:''}
    </div>
    <div style="margin-top:16px">
      <div class="section-title">Signals This Cycle</div>
      ${sigHtml}
    </div>
    <div style="margin-top:16px">
      <div class="section-title">Recent News</div>
      ${newsHtml}
    </div>
  `;
  panel.className='detail-panel open';
  panel.scrollIntoView({behavior:'smooth',block:'start'});

  if(charts[i])charts[i].destroy();
  const ctx=document.getElementById(`price-chart-${i}`);
  if(ctx&&prices.length>0){
    charts[i]=new Chart(ctx,{
      type:'line',
      data:{
        labels,
        datasets:[{data:prices,borderColor:'#3b82f6',borderWidth:1.5,
          pointRadius:0,fill:true,
          backgroundColor:(ctx2=>{
            const g=ctx2.chart.ctx.createLinearGradient(0,0,0,160);
            g.addColorStop(0,'rgba(59,130,246,.25)');
            g.addColorStop(1,'rgba(59,130,246,0)');
            return g;
          })}]
      },
      options:{responsive:true,maintainAspectRatio:false,
        plugins:{legend:{display:false},tooltip:{
          callbacks:{label:c=>`$${c.raw.toFixed(2)}`}}},
        scales:{x:{ticks:{maxTicksLimit:6,color:'#6b7280'},grid:{color:'#2a2d3a'}},
          y:{ticks:{color:'#6b7280',callback:v=>'$'+v.toFixed(0)},grid:{color:'#2a2d3a'}}}}
    });
  }
}

function renderTimeline(){
  // Collect events from state; also current cycle signals
  const allEvents=[];
  TICKERS.forEach(t=>{
    (t.new_signals||[]).forEach(s=>{
      allEvents.push({ts:'Latest',symbol:t.symbol,type:s.type,score:s.score,detail:s.detail});
    });
  });

  const symbols=['All',...new Set(TICKERS.map(t=>t.symbol))];
  const tabsEl=document.getElementById('timeline-tabs');
  let active='All';

  function renderRows(){
    const el=document.getElementById('timeline');
    const filtered=active==='All'?allEvents:allEvents.filter(e=>e.symbol===active);
    if(!filtered.length){
      el.innerHTML='<div class="no-events">No signals recorded yet</div>';return;
    }
    el.innerHTML=filtered.map(e=>`
      <div class="event-row">
        <span class="event-time">${e.ts}</span>
        <span class="event-sym">${e.symbol}</span>
        <span class="signal-badge badge-${e.type}" style="align-self:center">${e.type.replace('_',' ')}</span>
        <span class="event-detail">${e.detail} <span style="color:${scoreColor(e.score)}">+${e.score}</span></span>
      </div>`).join('');
  }

  tabsEl.innerHTML=symbols.map(s=>
    `<button class="tab${s===active?' active':''}" onclick="setTab('${s}')">${s}</button>`
  ).join('');
  window.setTab=s=>{active=s;
    tabsEl.querySelectorAll('.tab').forEach(b=>b.classList.toggle('active',b.textContent===s));
    renderRows();};
  renderRows();
}

renderOverview();
renderTimeline();
</script>
</body>
</html>
"""

if __name__ == "__main__":
    main()
```

After writing monitor.py, make it executable: `chmod +x ~/.alva/playbooks/<slug>/monitor.py`

Verify it runs without errors by executing it once:
```
python3 ~/.alva/playbooks/<slug>/monitor.py
```
Fix any import errors (usually just `pip3 install yfinance`).

---

## Phase 6 — Telegram Alert Format

The `format_alert` function in monitor.py already produces the correct format.
Verify the output looks like this before finishing:

```
🔔 NOTABLE | NVDA (NVIDIA) — 14:32 ET
Price: $875.40  (+4.2% today)

● [PRICE_MOVE] +4.2% (1.8× ATR)
● [VOLUME_SURGE] 2.1× avg volume pace

📊 Dashboard: /Users/you/.alva/playbooks/nvda-tsla-aapl-watch/dashboard.html
```

```
🚨 URGENT | TSLA (Tesla) — 10:18 ET
Price: $312.80  (-6.1% today)

● [PRICE_MOVE] -6.1% (3.2× ATR)
● [VOLUME_SURGE] 3.1× avg volume pace
○ [NEWS_BREAK] Tesla recalling 200k vehicles over software defect

Upcoming: None known

📊 Dashboard: /Users/you/.alva/playbooks/nvda-tsla-aapl-watch/dashboard.html
```

If the Telegram token or allowFrom list is missing, print a clear warning and
continue in dashboard-only mode. Do not exit.

---

## Phase 7 — Schedule Monitoring

Use CronCreate to schedule the monitoring script. The schedule string from config.json
is `"*/5 9-16 * * 1-5"` (every 5 min during market hours Mon–Fri ET).

Create the cron task with a prompt like:
```
Run portfolio watch monitor for playbook <slug>.
Execute: python3 ~/.alva/playbooks/<slug>/monitor.py
Schedule: every 5 minutes between 9:00 AM and 4:00 PM ET on weekdays.
```

After CronCreate succeeds, note the cron job ID so the user can stop it with CronDelete.

---

## Phase 8 — Confirmation Output

After all artifacts are written and the schedule is created, output a clean summary:

```
✅ Portfolio Watch Playbook created: <slug>

Watching:
  NVDA (NVIDIA, Semis) — ATR 3.8%, next event: Earnings 2025-08-27
  TSLA (Tesla, EV)     — ATR 4.2%
  AAPL (Apple, Tech)   — ATR 1.6%, next event: WWDC 2025-06-09

Signal thresholds (sensitivity: high):
  Notable alert: score ≥ 3   |   Urgent alert: score ≥ 4
  Cooldown: 90 min per signal per ticker

Schedule: every 5 min, 9 AM–4 PM ET, Mon–Fri
Dashboard: ~/.alva/playbooks/<slug>/dashboard.html
Telegram: <configured / not configured — run /telegram:configure to enable>

First run complete — open the dashboard to verify data is loading.
```

Open the dashboard HTML in the default browser:
```bash
open ~/.alva/playbooks/<slug>/dashboard.html
```

---

## Reusability contract

Every step above must derive its values from `$ARGUMENTS` or from live research —
never hard-code ticker symbols, prices, or thresholds from a previous invocation.
A new call with `"盯下我的 BTC ETH SOL 大跌提醒我"` must produce a fresh, correctly
calibrated playbook for those three crypto assets, independent of any earlier run.

If the user invokes this skill again with the same tickers, check whether a playbook
already exists for that slug. If it does, offer to update the config and
regenerate monitor.py, or create a new slug. Default to updating.
