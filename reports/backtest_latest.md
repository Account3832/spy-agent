# Backtest report
**UNDERLYING SIGNAL RESEARCH (SPY share prices). NOT option profitability.**

Data: SPY 2021-11-08 09:30:00-05:00 to 2026-12-24 12:55:00-05:00 (1287 trading days). Generated 2026-12-25 20:45:56.077531-05:00.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Verdict |
|---|---|---|---|---|
| trend_pullback | 411 | 0.154 | [-0.018, 0.337] | NOT_DEMONSTRATED |
| orb_retest | 293 | 0.089 | [-0.152, 0.309] | NOT_DEMONSTRATED |
| failed_breakout | 253 | -0.023 | [-0.246, 0.225] | NOT_DEMONSTRATED |
| range_reversion | 32 | -0.046 | [-0.489, 0.468] | INSUFFICIENT_SAMPLE |
| vol_expansion | 134 | -0.005 | [-0.305, 0.296] | NOT_DEMONSTRATED |
| orb_breakout | 191 | 0.153 | [-0.111, 0.405] | NOT_DEMONSTRATED |
| vwap_reclaim | 181 | 0.071 | [-0.194, 0.35] | NOT_DEMONSTRATED |
| gap_fade | 171 | 0.002 | [-0.212, 0.23] | NOT_DEMONSTRATED |
| prior_day_break | 80 | -0.162 | [-0.5, 0.234] | INSUFFICIENT_SAMPLE |
| support_bounce | 118 | -0.053 | [-0.338, 0.299] | NOT_DEMONSTRATED |
| swing_breakout | 127 | -0.081 | [-0.377, 0.241] | NOT_DEMONSTRATED |
| steady_scalper | 477 | 0.033 | [-0.056, 0.121] | NOT_DEMONSTRATED |
| zone_rejection | 13 | -0.28 | [-1.022, 0.661] | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **NOT_DEMONSTRATED** - the 95% range for the per-trade difference includes zero
Pooled out-of-sample: {'paired_trades': 205, 'mean_difference_R': -0.108, 'ci_low': -0.221, 'ci_high': 0.008, 'atr_exp_R': 0.098, 'chart_exp_R': -0.01}

Baseline (1h-trend, one trade/day) OOS: {'trades': 272, 'win_rate': 0.452, 'avg_win_R': 1.526, 'avg_loss_R': -0.996, 'gross_expectancy_R': 0.174, 'net_expectancy_R': 0.144, 'total_net_R': 39.28, 'profit_factor': 1.26, 'max_drawdown_R': 15.1, 'longest_losing_streak': 14, 't_stat': 1.78, 'ci_level': 0.9962, 'ci_low': -0.078, 'ci_high': 0.377}

**Options research: UNAVAILABLE** - No free source of historical SPY option bid/ask quotes was found. Alpaca's free feed is indicative, not actual quotes, and cannot support execution-realistic option backtests.

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- Free intraday history is short; regime coverage may be poor.
- IEX-only volume understates real volume; VWAP/relative volume are approximations.
- Past results do not predict future results.