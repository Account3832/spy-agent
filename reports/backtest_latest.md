# Backtest report
**UNDERLYING SIGNAL RESEARCH (SPY share prices). NOT option profitability.**

Data: SPY 2021-11-08 09:30:00-05:00 to 2026-12-11 15:55:00-05:00 (1278 trading days). Generated 2026-12-12 06:30:49.690293-05:00.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Verdict |
|---|---|---|---|---|
| trend_pullback | 407 | 0.116 | [-0.05, 0.297] | NOT_DEMONSTRATED |
| orb_retest | 292 | 0.032 | [-0.191, 0.257] | NOT_DEMONSTRATED |
| failed_breakout | 256 | -0.023 | [-0.253, 0.193] | NOT_DEMONSTRATED |
| range_reversion | 31 | -0.015 | [-0.515, 0.55] | INSUFFICIENT_SAMPLE |
| vol_expansion | 133 | 0.006 | [-0.295, 0.363] | NOT_DEMONSTRATED |
| orb_breakout | 192 | 0.102 | [-0.169, 0.368] | NOT_DEMONSTRATED |
| vwap_reclaim | 182 | 0.039 | [-0.207, 0.297] | NOT_DEMONSTRATED |
| gap_fade | 170 | 0.029 | [-0.218, 0.259] | NOT_DEMONSTRATED |
| prior_day_break | 80 | -0.175 | [-0.505, 0.164] | INSUFFICIENT_SAMPLE |
| support_bounce | 118 | -0.047 | [-0.337, 0.286] | NOT_DEMONSTRATED |
| swing_breakout | 127 | -0.111 | [-0.438, 0.211] | NOT_DEMONSTRATED |
| steady_scalper | 468 | 0.015 | [-0.077, 0.1] | NOT_DEMONSTRATED |
| zone_rejection | 13 | -0.28 | [-1.022, 0.661] | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **CHART_EXITS_WORSE** - the 95% range for the per-trade difference is below zero
Pooled out-of-sample: {'paired_trades': 204, 'mean_difference_R': -0.121, 'ci_low': -0.233, 'ci_high': -0.002, 'atr_exp_R': 0.13, 'chart_exp_R': 0.009}

Baseline (1h-trend, one trade/day) OOS: {'trades': 270, 'win_rate': 0.437, 'avg_win_R': 1.516, 'avg_loss_R': -0.997, 'gross_expectancy_R': 0.132, 'net_expectancy_R': 0.101, 'total_net_R': 27.34, 'profit_factor': 1.18, 'max_drawdown_R': 15.1, 'longest_losing_streak': 14, 't_stat': 1.25, 'ci_level': 0.9962, 'ci_low': -0.121, 'ci_high': 0.322}

**Options research: UNAVAILABLE** - No free source of historical SPY option bid/ask quotes was found. Alpaca's free feed is indicative, not actual quotes, and cannot support execution-realistic option backtests.

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- Free intraday history is short; regime coverage may be poor.
- IEX-only volume understates real volume; VWAP/relative volume are approximations.
- Past results do not predict future results.