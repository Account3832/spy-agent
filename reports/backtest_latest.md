# Backtest report
**UNDERLYING SIGNAL RESEARCH (SPY share prices). NOT option profitability.**

Data: SPY 2021-11-08 09:30:00-05:00 to 2026-12-04 15:55:00-05:00 (1273 trading days). Generated 2026-12-04 22:05:12.556331-05:00.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Verdict |
|---|---|---|---|---|
| trend_pullback | 403 | 0.11 | [-0.07, 0.276] | NOT_DEMONSTRATED |
| orb_retest | 293 | 0.017 | [-0.194, 0.239] | NOT_DEMONSTRATED |
| failed_breakout | 256 | -0.016 | [-0.245, 0.218] | NOT_DEMONSTRATED |
| range_reversion | 31 | -0.015 | [-0.515, 0.55] | INSUFFICIENT_SAMPLE |
| vol_expansion | 133 | 0.031 | [-0.293, 0.334] | NOT_DEMONSTRATED |
| orb_breakout | 192 | 0.089 | [-0.175, 0.371] | NOT_DEMONSTRATED |
| vwap_reclaim | 181 | 0.04 | [-0.231, 0.329] | NOT_DEMONSTRATED |
| gap_fade | 171 | 0.014 | [-0.229, 0.257] | NOT_DEMONSTRATED |
| prior_day_break | 78 | -0.153 | [-0.532, 0.206] | INSUFFICIENT_SAMPLE |
| support_bounce | 117 | -0.066 | [-0.406, 0.266] | NOT_DEMONSTRATED |
| swing_breakout | 126 | -0.118 | [-0.393, 0.167] | NOT_DEMONSTRATED |
| steady_scalper | 461 | 0.014 | [-0.081, 0.101] | NOT_DEMONSTRATED |
| zone_rejection | 13 | -0.28 | [-1.022, 0.661] | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **NOT_DEMONSTRATED** - the 95% range for the per-trade difference includes zero
Pooled out-of-sample: {'paired_trades': 197, 'mean_difference_R': -0.117, 'ci_low': -0.235, 'ci_high': 0.005, 'atr_exp_R': 0.139, 'chart_exp_R': 0.022}

Baseline (1h-trend, one trade/day) OOS: {'trades': 267, 'win_rate': 0.438, 'avg_win_R': 1.52, 'avg_loss_R': -0.997, 'gross_expectancy_R': 0.137, 'net_expectancy_R': 0.106, 'total_net_R': 28.34, 'profit_factor': 1.19, 'max_drawdown_R': 15.1, 'longest_losing_streak': 14, 't_stat': 1.31, 'ci_level': 0.9962, 'ci_low': -0.107, 'ci_high': 0.323}

**Options research: UNAVAILABLE** - No free source of historical SPY option bid/ask quotes was found. Alpaca's free feed is indicative, not actual quotes, and cannot support execution-realistic option backtests.

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- Free intraday history is short; regime coverage may be poor.
- IEX-only volume understates real volume; VWAP/relative volume are approximations.
- Past results do not predict future results.