# TradingView Strategies

Personal archive of TradingView Pine Script v6 strategies, indicators, and backtest notes.

## Strategies

| Strategy | Timeframe | Markets | Script | Notes |
|---|---|---|---|---|
| **Golden 3-Candle Apex v2 (+ Proxy Order Flow)** | `5m` / `15m` | `MES1!`, `MNQ1!` | [golden_3candle_apex_v2.pine](strategies/golden-3candle-apex/golden_3candle_apex_v2.pine) | Adds `1m` intrabar Buyer/Seller Delta, Session CVD, & Absorption dots |
| **Golden 3-Candle Apex v1** | `5m` / `15m` | `MES1!`, `MNQ1!` | [golden_3candle_apex_v1.pine](strategies/golden-3candle-apex/golden_3candle_apex_v1.pine) | [Edge Audit](strategies/golden-3candle-apex/README.md) (`+$5,040/mo` `MES1! 5m`; `+$5,381/3mo` `MNQ1! 15m`) |
| **9:00–9:30 Morning ORB + ICT Judas (Apex 50K)** | `5m` | `MES1!`, `MNQ1!` | [morning_930_apex_v1.pine](strategies/morning-930-orb-ict/morning_930_apex_v1.pine) | [Backtest Results](strategies/morning-930-orb-ict/README.md) (`+$3,125/mo` on `MES1! 5m`) |
| **The Sneaky Pivot (v3 — Apex 50K)** | `15m` / `5m` | `MES1!`, `MNQ1!` | [sneaky_pivot_apex_v3.pine](strategies/sneaky-pivot/sneaky_pivot_apex_v3.pine) | [Backtest Results](strategies/sneaky-pivot/README.md) (`+$3,790/3mo` on `MES1! 15m`) |
| **The Sneaky Pivot (v2 — Baseline)** | `15m` | `NQ1!`, `ES1!`, `YM1!` | [sneaky_pivot_v2.pine](strategies/sneaky-pivot/sneaky_pivot_v2.pine) | Raw baseline version |

## Quick TradingView Setup

1. Open **Pine Editor** in TradingView → **Create new → Strategy**.
2. Replace the default template with the contents of any `.pine` file in `strategies/`.
3. Click **Add to chart**, then open **Strategy Tester**.
4. **Futures Leverage Note (Pine Script v6):** v6 defaults `margin_long` / `margin_short` to `100` (1× leverage), which blocks futures orders on smaller accounts. Scripts in this repo explicitly set `margin_long = 0, margin_short = 0`—if TradingView overrides it in **Settings → Properties**, set **Long/Short leverage** to `50` or `100`.
