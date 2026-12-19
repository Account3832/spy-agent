# Backtest report
**UNDERLYING SIGNAL RESEARCH (SPY share prices). NOT option profitability.**

Data: SPY 2021-11-08 09:30:00-05:00 to 2026-12-18 15:55:00-05:00 (1283 trading days). Generated 2026-12-18 19:54:30.274363-05:00.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Verdict |
|---|---|---|---|---|
| trend_pullback | 411 | 0.154 | [-0.018, 0.325] | NOT_DEMONSTRATED |
| orb_retest | 292 | 0.089 | [-0.133, 0.325] | NOT_DEMONSTRATED |
| failed_breakout | 253 | -0.024 | [-0.262, 0.191] | NOT_DEMONSTRATED |
| range_reversion | 32 | -0.046 | [-0.489, 0.468] | INSUFFICIENT_SAMPLE |
| vol_expansion | 134 | -0.005 | [-0.299, 0.348] | NOT_DEMONSTRATED |
| orb_breakout | 192 | 0.141 | [-0.158, 0.455] | NOT_DEMONSTRATED |
| vwap_reclaim | 180 | 0.069 | [-0.182, 0.359] | NOT_DEMONSTRATED |
| gap_fade | 169 | 0.029 | [-0.233, 0.266] | NOT_DEMONSTRATED |
| prior_day_break | 82 | -0.15 | [-0.498, 0.214] | INSUFFICIENT_SAMPLE |
| support_bounce | 119 | -0.035 | [-0.393, 0.302] | NOT_DEMONSTRATED |
| swing_breakout | 130 | -0.093 | [-0.391, 0.224] | NOT_DEMONSTRATED |
| steady_scalper | 475 | 0.031 | [-0.056, 0.116] | NOT_DEMONSTRATED |
| zone_rejection | 13 | -0.28 | [-1.022, 0.661] | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **CHART_EXITS_WORSE** - the 95% range for the per-trade difference is below zero
Pooled out-of-sample: {'paired_trades': 205, 'mean_difference_R': -0.115, 'ci_low': -0.23, 'ci_high': -0.003, 'atr_exp_R': 0.133, 'chart_exp_R': 0.018}

Baseline (1h-trend, one trade/day) OOS: {'trades': 271, 'win_rate': 0.454, 'avg_win_R': 1.52, 'avg_loss_R': -0.996, 'gross_expectancy_R': 0.176, 'net_expectancy_R': 0.146, 'total_net_R': 39.59, 'profit_factor': 1.27, 'max_drawdown_R': 15.1, 'longest_losing_streak': 14, 't_stat': 1.8, 'ci_level': 0.9962, 'ci_low': -0.082, 'ci_high': 0.368}

**Options research: UNAVAILABLE** - No free source of historical SPY option bid/ask quotes was found. Alpaca's free feed is indicative, not actual quotes, and cannot support execution-realistic option backtests.

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- Free intraday history is short; regime coverage may be poor.
- IEX-only volume understates real volume; VWAP/relative volume are approximations.
- Past results do not predict future results.