# Strategy Validation Report

## Scope

This report validates the current prototype stock-alpha strategies using the same no-lookahead backtest outputs that feed the dashboard.

- Macro regime: Rising growth + falling inflation (Risk-on)
- Macro source: FRED + Yahoo ETF proxy
- Fallback note: none
- IS/OOS split: 2016-12-27 to 2022-12-19 / 2022-12-20 to 2026-12-22

## Validation Table

| ID | Strategy | IS Sharpe | OOS Sharpe | Sharpe Decay | IS DD | OOS DD | OOS Hit Rate | OOS Status | Reason |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| STR-01 | WQ Alpha 001 - Short-Term Reversal | 0.27 | 1.08 | 0.81 | -53.11% | -23.91% | 53.8% | Watch | OOS performance is usable but needs monitoring before more capital is assigned. |
| STR-02 | WQ Alpha 004 - Rank Momentum | 0.68 | 1.21 | 0.53 | -36.11% | -37.17% | 55.1% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-03 | WQ Alpha 006 - Volume Price Divergence | 0.05 | 0.81 | 0.76 | -38.13% | -39.88% | 53.0% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-04 | WQ Alpha 012 - Open-Close Pressure | -0.45 | 0.43 | 0.88 | -66.86% | -31.12% | 51.5% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-05 | WQ Alpha 021 - Trend Stability | 0.69 | 1.05 | 0.36 | -28.39% | -28.35% | 52.2% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-06 | WQ Alpha 024 - Delayed Momentum | 0.63 | 1.05 | 0.43 | -32.49% | -25.68% | 52.6% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-07 | WQ Alpha 028 - Correlation Reversal | 0.50 | 1.00 | 0.50 | -35.34% | -17.36% | 53.7% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-08 | WQ Alpha 032 - VWAP Mean Reversion | 0.54 | 1.07 | 0.53 | -44.45% | -17.59% | 56.2% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-09 | WQ Alpha 041 - High-Low Range | -0.23 | -0.29 | -0.07 | -44.50% | -34.93% | 50.4% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-10 | WQ Alpha 043 - Volume Acceleration | -0.01 | 1.02 | 1.03 | -52.72% | -17.30% | 53.9% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-11 | WQ Alpha 051 - Decay Momentum | 0.52 | 1.11 | 0.60 | -33.92% | -30.69% | 51.2% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-12 | WQ Alpha 055 - Turnover Reversal | 0.14 | 1.20 | 1.07 | -57.22% | -19.16% | 54.1% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-13 | WQ Alpha 060 - Price Volume Rank | 0.35 | 1.28 | 0.93 | -31.69% | -28.70% | 53.2% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-14 | WQ Alpha 071 - Composite Rank | 0.46 | 1.40 | 0.94 | -27.62% | -19.65% | 52.2% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-15 | WQ Alpha 078 - Correlation Break | 0.58 | 1.06 | 0.48 | -34.55% | -17.86% | 51.8% | Pass | OOS performance remains positive with acceptable drawdown degradation. |
| STR-16 | WQ Alpha 083 - Range Momentum | 0.21 | 0.92 | 0.71 | -33.71% | -33.27% | 50.3% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-17 | WQ Alpha 088 - Liquidity Adjusted Momentum | 0.43 | 1.14 | 0.71 | -27.56% | -28.21% | 52.4% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-18 | WQ Alpha 092 - Delayed Reversal | 0.56 | 0.65 | 0.09 | -39.67% | -28.04% | 53.0% | Fail | OOS performance or drawdown indicates the signal may not generalize. |
| STR-19 | WQ Alpha 096 - Risk Controlled Momentum | 0.90 | 0.98 | 0.09 | -30.79% | -20.94% | 53.8% | Watch | OOS performance is usable but needs monitoring before more capital is assigned. |
| STR-20 | WQ Alpha 101 - Close To Open Reversal | -0.10 | 0.38 | 0.48 | -53.80% | -28.01% | 52.4% | Fail | OOS performance or drawdown indicates the signal may not generalize. |

## Methodology Notes

- Each strategy ranks the same large-cap universe and selects the latest top holdings from its own signal.
- Signals use only information available before the return period being evaluated: t-1 signal determines day t holdings and day t PnL.
- The backtest engine stays in cash until each strategy has enough minimum history.
- Current stock allocation inside each strategy is top-N equal weight.
- Transaction costs use 5 bps for buys and 5 bps for sells.
- Current universe and strategy formulas are prototype research assumptions.
- The current public-data version still has survivorship bias because the equity universe is not point-in-time.
- Current FRED macro data can contain revision bias; production-grade macro backtests should use ALFRED vintage data.
