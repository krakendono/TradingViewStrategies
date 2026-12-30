# The Sneaky Pivot Strategy (`15m`)

Pine Script v6 implementation of the **"Sneaky Pivot"** intraday failed-breakout / liquidity-sweep strategy (adapted from [THE RUMERS Instagram Reel](https://www.instagram.com/reel/Dg5ZYNqFu9F/)).

- **Script:** [sneaky_pivot_v2.pine](sneaky_pivot_v2.pine)

## Strategy Logic

1. **4-Line Zone Map (RTH by default):**
   - Plots **Previous Day's High (PDH)** and **Previous Day's Low (PDL)**.
   - Searches historical confirmed swing pivots (and prior days' H/L) to plot the **Next High Above PDH** and **Next Low Below PDL** (with optional ATR fallback at all-time highs/lows).
   - **Upper Zone** (`PDH` → `Next High`): Short bias only.
   - **Lower Zone** (`PDL` → `Next Low`): Long bias only.
   - **Middle Zone** (`PDL` ↔ `PDH`): No trades.
2. **Entry Model (Sweep → Reclaim → Break):**
   - Price sweeps beyond `PDH` or `PDL` within the last `Zone Sweep Lookback` bars (default `3`, or `1` for strict back-to-back 3-candle mode).
   - **Sneaky Candle:** Opposite-color candle closing back inside `PDH`/`PDL` (reclaim) without consuming more than `50%` of the prior day's range.
   - **Entry Trigger:** Stop order placed `1` tick beyond the Sneaky Candle's high (Long) or low (Short), active for `2` bars (`1` for strict Candle 3 only).
3. **Stops, Targets & Optional Upgrades:**
   - **Stop Loss:** Beyond the actual `Candle Sweep Extreme` (default) or `Outer Line / Swing Extreme` + buffer.
   - **Target:** `Opposite PDH/PDL` (default), `Opposite Outer Line`, or `Fixed R Multiple`.
   - **Built-in A/B Test Toggles:** Partial Take Profit (Midpoint / VWAP / 1R) + Move Stop to Breakeven, Max Stop ATR Cap, Opening Gap Filter, Session Timing Filter, and EOD Flatten.

---

## Baseline Backtest Results (`NQ1! 15m`, v2 Defaults)

- **Chart:** `NQ1!` (CME, Indicative Data), `15m`, `ETH` | **Window:** `Sep 30, 2026 — Dec 29, 2026`
- **Account Settings:** `50,000 USD` initial capital, `2` contracts fixed, `$2.50`/contract commission, `1` tick slippage, `100x` leverage (`margin_long = 0, margin_short = 0`)
- **Dashboard Snapshot (Dec 29, 2026):** `Zone Bars: 942` | `Armed / Blocked: 23 / 9`

| Metric | Overall | Longs | Shorts |
|---|---:|---:|---:|
| **Net Profit** | **+$40,400 (+80.80%)** | -$17,580 (-35.16%) | **+$57,980 (+115.96%)** |
| **Total Trades** | 18 | 7 | 11 |
| **Win Rate** | 38.89% (7/18) | 28.57% (2/7) | 45.45% (5/11) |
| **Profit Factor** | 1.758 | 0.252 | 2.943 |
| **Gross Profit / Loss** | +$93,730 / -$53,330 | +$5,910 / -$23,490 | +$87,820 / -$29,840 |
| **Avg Win / Avg Loss** | +$13,390 / -$4,848 (2.76R) | +$2,955 / -$4,698 | +$17,564 / -$4,973 (3.53R) |
| **Max Drawdown** | -$20,415 (-40.65%) | — | — |
| **Max Consecutive W / L** | 4 W / 5 L | — | — |

### Key Findings & Next Tests

1. **Higher-timeframe trend bias:** `NQ1!` dropped ~14% (`30,135` → `25,961`) over the test window; Shorts carried all profit (PF `2.94`) while Longs hit zero full PDH targets (PF `0.25`). Next step: test a 4H/Daily trend filter.
2. **Unrealized profit giveback:** 6 of 18 trades reached `+$2,475` to `+$13,845` MFE and gave back >`$44,000` combined (4 finished red). Next step: test `Enable Partial Take Profit = ON` (50% at Midpoint + Breakeven stop).
3. **Opening-bar blowouts:** Every major winner entered at `10:00 AM NY` or later, while the worst loss (`-$9,270`, 231.5-pt stop) occurred on the `09:45 NY` bar. Next step: test `Wait for 1st Bar to Pass` + `Cap Max Stop Distance = 2.5x ATR`.
4. **Position sizing:** 2 full `NQ` contracts (`$40/pt`) is oversized for `$50K` (40.65% drawdown). Test on `MNQ1!` and cross-check `ES1!` / `YM1!`.

---

## Apex 50K Edition (`v3`) Backtest Results (`MNQ1!` & `MES1!`)

Tested live on TradingView (`50,000 USD` capital, `$0.85/contract` commission, `1` tick slippage, `ETH`, dynamic micro sizing, `Daily Loss Lockout = $700`).

| Test | Symbol & TF | Risk / 4H EMA / Partial | Window | Net Profit | Max DD | Trades | Win % | PF | Largest Win | Largest Loss |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 (Base) | `MNQ1! 15m` | `$300` / OFF / ON | 3 mo | +$428.70 | $1,086.65 | 9 | 22.2% | 1.32 | +$1,133.80 | -$280.70 |
| 4b | `MNQ1! 15m` | `$450` / ON / OFF | 3 mo | +$2,776.80 | $452.95 | 3 | 66.7% | 7.14 | +$2,267.60 | -$452.10 |
| **3a (Best)** | **`MES1! 15m`** | **`$550` / ON / OFF** | **3 mo** | **+$3,789.55** | **$591.05** | **9** | **66.7%** | **5.18** | **+$1,269.90** | **-$521.80** |
| 1c | `MES1! 5m` | `$450` / ON / OFF | 1 mo | +$2,114.70 | $688.75 | 6 | 50.0% | 4.19 | +$2,029.00 | -$415.20 |
| **3c** | **`MES1! 5m`** | **`$550` / ON / OFF** | **1 mo** | **+$2,137.55** | **$796.30** | **6** | **50.0%** | **3.47** | **+$2,434.80** | **-$553.60** |
| 1a | `MNQ1! 5m` | `$450` / ON / OFF | 1 mo | -$1,352.10 | $1,352.10 | 4 | 0.0% | 0.00 | $0.00 | -$397.40 |
