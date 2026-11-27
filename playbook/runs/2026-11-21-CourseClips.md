# Run report — 2026-11-21 — CourseClips

**Source:** `~/MEGA downloads/stocks`. It holds partial downloads of six paid trading courses, and only 9 files were actually present: 7 video lessons (about 4.4 h) and 2 PDFs. The videos were machine-transcribed with Whisper base.en into `text/CourseClips.md` (125 locs). **Read loc.1–125 of 125, in order.**

| Item | What it is | Used? |
|---|---|---|
| v01–v03 | Price Action Volume Trader, *Day Trading With Volume Profile & Orderflow*: intro, profile shapes, higher-timeframe levels | Yes |
| v04 | Julian Komar, *Growth Traders Toolbox*: new companies take over leadership | Yes |
| v05 | Top Trade Tools, *Hedge Fund Trender* workshop, part 3 | Yes, but the entries use a proprietary indicator |
| v06 | TritonTrades, *Bulletproof Psychology* workshop (101 min) | Yes |
| v07 | Tori Trades, chart platform tour | No rules |
| pdf1 | OrderFlows.com Module 6, footprint setups (42 slides) | Yes |
| pdf2 | TritonTrades onboarding note | No content |

**Rules added: 5, all graded D**
- R-314 Trend gate: daily ADX(14) of at least 20, and trade only on the Ichimoku cloud's side (swing-technical)
- R-315 Volume-profile nodes: buy the bottom edge, sell the top edge, target the next point of control (swing-technical)
- R-316 Take about 80% at the planned target and never move the target out (risk/sizing)
- R-317 Open-POC two-bar footprint setup (day-trading, recorded only)
- R-318 Initiative imbalance outside the bar's value area (day-trading, recorded only)

**Merged: 6.**
- R-049: count-based daily stop, after 2–3 straight stop-outs.
- R-047: raise risk only after documented rule-following.
- R-010: checklist R:R ≥ 2.
- R-011: top-down levels.
- R-009: fixed risk, never size up on conviction.
- R-069: challengers beat incumbents.

**Conflicts: 2.**
- R-314 vs R-007 (range trading): decided by regime.
- R-316 vs R-061 (20% trailing stop): decided by trade type.

**Principles:** 13 new + 4 agreements, covering profile shapes, footprint patterns, fear of missing out, accepting the loss up front, good versus bad losses, an A/B/C setup database, and Kelly arithmetic.

**Flags:**
- Nothing here is proven. There are no backtests, tallies or audited results; the examples are hand-picked charts and a live scan with no outcomes.
- The courses are aimed at intraday futures, so the footprint rules are recorded only.
- Hedge Fund Trender's actual entry signal is proprietary and was not carried.
- The files carry reseller watermarks.
- `check_playbook` printed ok: true (318 rules, 2,436 citations).

**Test first: R-314.** It needs only daily bars, and it is the one rule that changes what the scout looks at. A backtest of trend-rule entries with and without the ADX ≥ 20 plus above-cloud gate would show whether it filters out losers or just cuts trade count.
