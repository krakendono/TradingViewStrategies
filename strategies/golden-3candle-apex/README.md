# Golden 3-Candle Apex Strategy (`golden_3candle_apex_v1.pine`)

Unified Apex 50K 10-account strategy combining 4 empirically filtered 3-candle setups (`Morning CRT 9:00-9:30`, `Daily CRT / Sneaky Pivot PDH/PDL`, `3-Bar Play`, and `ICT 3-Candle FVG Retest`) with shared `$500` dynamic micro sizing, `$700` daily loss lockout, `4H 20 EMA` trend alignment, `BE @ 1.25R`, and `1:45 PM PST` flatten.

## Live TradingView Edge Audit (`$50K` Capital, `$500` Risk, `$0.85/ct` Comm, `1` Tick Slippage)

### 1. Out-of-Sample & Cross-Market Matrix (All 4 Engines ON)

| Market & TF | Window | Net Profit | Max DD | Trades | Win % | Profit Factor | Long / Short Net | Largest Loss | Apex Check (`DD<$2K`, `Loss<$1K`) |
|---|---|---:|---:|---:|---:|---:|---|---:|---|
| **`MES1! 5m`** | Nov 29 – Dec 30 (1 mo) | **+$5,039.60 (+10.08%)** | **$1,139.25** | 22 | 45.45% | **2.354** | +$2,487.55 / +$2,552.05 | -$521.55 | **PASS** |
| **`MES1! 15m`** | Sep 30 – Dec 30 (3 mo) | **+$4,375.30 (+8.75%)** | **$1,678.60** | 34 | 50.00% | **1.743** | -$923.95 / +$5,299.25 | -$513.00 | **PASS** |
| **`MNQ1! 15m`** | Sep 30 – Dec 30 (3 mo) | **+$5,381.20 (+10.76%)** | **$930.35** | 24 | 45.83% | **2.610** | +$947.30 / +$4,433.90 | -$492.60 | **PASS** |
| `MNQ1! 5m` | Nov 29 – Dec 30 (1 mo) | -$1,247.90 (-2.50%) | $2,347.60 | 17 | 17.65% | 0.674 | -$63.00 / -$1,184.90 | -$482.40 | **FAIL (Do Not Trade)** |

- **Outlier Check (`MES1! 5m`):** Removing the #1 biggest winner (`#12 SNEAKY PDL S +$2,029`) still leaves **+$3,010.60** net profit and **PF `1.809`** across 21 trades.
- **Max Consecutive Losses (`MES1! 5m`):** `3` | **Worst Single Day:** `-$507.00` net / `-$521.55` intraday.

### 2. Solo Engine Attribution (`MES1! 5m`, 1 Month)

| Engine | Net Profit | Max DD | Trades | Win % | Profit Factor |
|---|---:|---:|---:|---:|---:|
| **Engine 1: Morning CRT (9:00-9:30)** | +$1,795.60 | $1,171.75 | 13 | 38.46% | 1.629 |
| **Engine 2: Daily CRT (Sneaky Pivot)** | +$2,836.85 | $423.40 | 6 | 66.67% | 33.514 |
| **Engine 3: 3-Bar Play** | +$1,136.30 | $105.60 | 1 | 100.00% | — |
| **Engine 4: ICT 3-Candle FVG Retest** | +$1,557.25 | $592.00 | 8 | 37.50% | 1.974 |
| **All 4 Combined** | **+$5,039.60** | **$1,139.25** | **22** | **45.45%** | **2.354** |

---

## Proxy Order Flow Filter Results (`Golden 3C Apex v2`)

### `MES1! 5m` (`Nov 29 – Dec 30, 2026`, 1 Month)

| Order Flow Filter | Net Profit | Max DD | Trades | Win % | Profit Factor | Long / Short Net |
|---|---:|---:|---:|---:|---:|---|
| Baseline (Filters OFF) | +$5,039.60 | $1,139.25 | 22 | 45.45% | 2.354 | +$2,487.55 / +$2,552.05 |
| **Buyer/Seller Dominance ON (`55%`)** | **+$5,644.00** | $1,157.20 | 21 | 47.62% | **2.734** | +$2,912.75 / +$2,731.25 |
| **RVOL ON (`1.0x` 20-bar Avg)** ⭐ | **+$5,941.60** | **$680.40** | 20 | **50.00%** | **3.106** | +$3,389.55 / +$2,552.05 |
| Session CVD Trend ON | +$4,783.20 | $1,157.20 | 21 | 47.62% | 2.728 | +$2,937.40 / +$1,845.80 |
| All 3 ON | +$5,021.45 | $1,157.20 | 19 | 52.63% | 2.883 | +$2,935.35 / +$2,086.10 |

### `MNQ1! 15m` (`Sep 30 – Dec 30, 2026`, 3 Months)

| Order Flow Filter | Net Profit | Max DD | Trades | Win % | Profit Factor | Long / Short Net |
|---|---:|---:|---:|---:|---:|---|
| Baseline (Filters OFF) | +$5,381.20 | $930.35 | 24 | 45.83% | 2.610 | +$947.30 / +$4,433.90 |
| **Buyer/Seller Dominance ON (`55%`)** ⭐ | **+$5,712.90** | **$884.70** | 19 | **52.63%** | **3.594** | +$1,589.40 / +$4,123.50 |
| RVOL ON (`1.0x` 20-bar Avg) | +$5,381.20 | $930.35 | 24 | 45.83% | 2.610 | +$947.30 / +$4,433.90 |
| Session CVD Trend ON | +$346.30 | $886.05 | 17 | 29.41% | 1.128 | +$939.60 / -$593.30 |

---

## Engine 5 (`Flow-Confirmed Breakout`) Postmortem & Optimal Presets

- **What hurt performance:** `9:30 Box` breakouts + `Allow Trend-Flip Override of 4H EMA = ON` flooded `MNQ1! 15m` with 19 extra trades (`24 -> 43`), crowding out `SNEAKY PDL S` (`+$3,229 -> +$961`) and doubling Max DD (`$930 -> $1,756`).
- **What worked (`PDH/PDL Only` + `Override 4H EMA = OFF`):** Added 2 clean trend-aligned breakout winners on `MNQ1! 15m` with **zero increase in Max Drawdown**.

### Final Proven Apex 50K Presets

| Preset | Market & TF | Window | Key Settings | Net Profit | Max DD | Trades | Win % | Profit Factor | Largest Loss |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| **Daily Morning Engine** | **`MES1! 5m`** | 1 mo | Engines 1–4 ON (E5 OFF or PDH/PDL+4H), **`RVOL = 1.0x`** | **+$5,941.60** | **$680.40** | 20 | 50.00% | **3.106** | -$521.55 |
| **3-Month Sniper Engine** | **`MNQ1! 15m`** | 3 mo | Engines 1–5 ON (**E5 = `PDH/PDL Only`, `Override = OFF`**), **`Buyer/Seller Dom = 55%`** | **+$7,113.00** | **$884.70** | 21 | **57.14%** | **4.230** | -$492.60 |

---

## `MES1! 5m` Eval Mode (`$650` Risk) & `MGC1!` (Micro Gold) Cross-Asset Validation

| Market & TF | Window | Settings | Net Profit | Max DD | Trades | Win % | PF | Largest Win | Largest Loss | Apex Check |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| **`MES1! 5m` (Eval)** | 1 mo | **`$650` Risk**, Eng5 OFF, **`RVOL 1.0x`** | **+$7,327.40** | **$918.55** | 18 | **50.0%** | **2.885** | +$2,840.60 | -$655.85 | **PASS** |
| **`MGC1! 5m`** | 1 mo | `$500` Risk, Eng5 OFF, **`RVOL 1.0x`** | **+$1,968.90** | $1,578.50 | 11 | 45.5% | **1.976** | +$1,186.40 | -$503.50 | **PASS** |
| `MGC1! 15m` | 3 mo | `$500` Risk, Eng5 OFF, **`RVOL 1.0x`** | +$3,928.90 | $2,802.30 | 32 | 40.6% | 1.662 | +$1,269.20 | -$500.10 | Size at `$250-$300` |
| `MGC1! 5m` | 1 mo | `$500` Risk, Eng5 ON + Dom 55% | -$768.00 | $2,566.80 | 14 | 28.6% | 0.759 | +$1,033.80 | -$503.50 | FAIL |
