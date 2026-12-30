# TradingView Strategies

Personal archive of TradingView Pine Script v6 strategies, indicators, and backtest notes.

## Strategies

| Strategy | Timeframe | Markets | Script | Notes |
|---|---|---|---|---|
| **9:00–9:30 Morning ORB + ICT Judas (Apex 50K)** | `5m` | `MES1!`, `MNQ1!` | [morning_930_apex_v1.pine](strategies/morning-930-orb-ict/morning_930_apex_v1.pine) | 1 trade/morning off 9:00–9:30 EST box, \$500 dynamic sizing, Tradovate ticket |
| **The Sneaky Pivot (v3 — Apex 50K)** | `15m` / `5m` | `MES1!`, `MNQ1!` | [sneaky_pivot_apex_v3.pine](strategies/sneaky-pivot/sneaky_pivot_apex_v3.pine) | Dynamic micro sizing, \$700 daily lock, Tradovate order ticket |
| **The Sneaky Pivot (v2 — Baseline)** | `15m` | `NQ1!`, `ES1!`, `YM1!` | [sneaky_pivot_v2.pine](strategies/sneaky-pivot/sneaky_pivot_v2.pine) | [Backtest & Analysis](strategies/sneaky-pivot/README.md) |

## Quick TradingView Setup

1. Open **Pine Editor** in TradingView → **Create new → Strategy**.
2. Replace the default template with the contents of any `.pine` file in `strategies/`.
3. Click **Add to chart**, then open **Strategy Tester**.
4. **Futures Leverage Note (Pine Script v6):** v6 defaults `margin_long` / `margin_short` to `100` (1× leverage), which blocks futures orders on smaller accounts. Scripts in this repo explicitly set `margin_long = 0, margin_short = 0`—if TradingView overrides it in **Settings → Properties**, set **Long/Short leverage** to `50` or `100`.
