# Strategy Validation Report

## Scope

This report validates the current prototype stock-alpha strategies using the same no-lookahead backtest outputs that feed the dashboard.

- Macro regime: Falling growth + falling inflation (Defensive slowdown)
- Macro source: Yahoo ETF proxy fallback
- Fallback note: No FRED series available
- IS/OOS split: 2016-12-20 to 2022-12-13 / 2022-12-14 to 2026-12-16

## Validation Table

| ID | Strategy | IS Sharpe | OOS Sharpe | Sharpe Decay | IS DD | OOS DD | OOS Hit Rate | OOS Status | Reason |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| STR-01 | WQ Alpha 001 - Short-Term Reversal | 0.29 | 1.00 | 0.71 | -53.11% | -23.91% | 53.6% | Watch | OOS performance is usable but needs monitoring before more capital is assigned. |
| STR-02 | WQ Alpha 004 - Rank Momentum | 0.71 | 1.14 | 0.43 | -36.11% | -37.17% | 54.8% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-03 | WQ Alpha 006 - Volume Price Divergence | 0.13 | 0.68 | 0.55 | -38.13% | -39.88% | 52.8% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-04 | WQ Alpha 012 - Open-Close Pressure | -0.40 | 0.30 | 0.70 | -66.86% | -31.12% | 51.2% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-05 | WQ Alpha 021 - Trend Stability | 0.75 | 0.94 | 0.19 | -28.39% | -28.35% | 51.9% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-06 | WQ Alpha 024 - Delayed Momentum | 0.68 | 0.97 | 0.29 | -32.49% | -25.68% | 52.3% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-07 | WQ Alpha 028 - Correlation Reversal | 0.52 | 0.89 | 0.37 | -35.34% | -17.36% | 53.5% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-08 | WQ Alpha 032 - VWAP Mean Reversion | 0.57 | 0.98 | 0.41 | -44.45% | -17.59% | 56.0% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-09 | WQ Alpha 041 - High-Low Range | -0.18 | -0.40 | -0.22 | -44.50% | -34.93% | 50.2% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-10 | WQ Alpha 043 - Volume Acceleration | 0.05 | 0.89 | 0.85 | -52.72% | -17.30% | 53.6% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-11 | WQ Alpha 051 - Decay Momentum | 0.59 | 0.97 | 0.38 | -33.92% | -30.69% | 50.9% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-12 | WQ Alpha 055 - Turnover Reversal | 0.17 | 1.12 | 0.95 | -57.22% | -19.16% | 53.9% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-13 | WQ Alpha 060 - Price Volume Rank | 0.42 | 1.16 | 0.74 | -31.69% | -28.70% | 52.9% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-14 | WQ Alpha 071 - Composite Rank | 0.52 | 1.28 | 0.77 | -27.62% | -19.65% | 51.9% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-15 | WQ Alpha 078 - Correlation Break | 0.64 | 0.93 | 0.29 | -34.55% | -17.86% | 51.6% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-16 | WQ Alpha 083 - Range Momentum | 0.28 | 0.78 | 0.50 | -33.71% | -33.27% | 50.0% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-17 | WQ Alpha 088 - Liquidity Adjusted Momentum | 0.49 | 1.01 | 0.52 | -27.56% | -28.21% | 52.1% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-18 | WQ Alpha 092 - Delayed Reversal | 0.60 | 0.54 | -0.06 | -39.67% | -28.04% | 52.8% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-19 | WQ Alpha 096 - Risk Controlled Momentum | 0.92 | 0.90 | -0.02 | -30.79% | -20.94% | 53.5% | Watch | OOS performance is usable but needs monitoring before more capital is assigned. |
| STR-20 | WQ Alpha 101 - Close To Open Reversal | -0.08 | 0.30 | 0.37 | -53.80% | -28.01% | 52.2% | Fail | OOS performance or drawdown indicates the signal may not generalize. |

## Methodology Notes

- Each strategy ranks the same large-cap universe and selects the latest top holdings from its own signal.
- Signals use only information available before the return period being evaluated: t-1 signal determines day t holdings and day t PnL.
- The backtest engine stays in cash until each strategy has enough minimum history.
- Current stock allocation inside each strategy is top-N equal weight.
- Transaction costs use 5 bps for buys and 5 bps for sells.
- Current universe and strategy formulas are prototype research assumptions.
- The current public-data version still has survivorship bias because the equity universe is not point-in-time.
- Current FRED macro data can contain revision bias; production-grade macro backtests should use ALFRED vintage data.
