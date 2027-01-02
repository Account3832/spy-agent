# Backtest report
**UNDERLYING SIGNAL RESEARCH (SPY share prices). NOT option profitability.**

Data: SPY 2021-11-08 09:30:00-05:00 to 2026-12-31 15:55:00-05:00 (1291 trading days). Generated 2027-01-01 21:13:04.262279-05:00.


| Strategy | OOS trades | OOS net exp (R) | OOS CI | Verdict |
|---|---|---|---|---|
| trend_pullback | 416 | 0.161 | [-0.012, 0.341] | NOT_DEMONSTRATED |
| orb_retest | 293 | 0.097 | [-0.146, 0.327] | NOT_DEMONSTRATED |
| failed_breakout | 252 | -0.012 | [-0.224, 0.237] | NOT_DEMONSTRATED |
| range_reversion | 32 | -0.046 | [-0.489, 0.468] | INSUFFICIENT_SAMPLE |
| vol_expansion | 131 | 0.005 | [-0.316, 0.329] | NOT_DEMONSTRATED |
| orb_breakout | 192 | 0.156 | [-0.115, 0.444] | NOT_DEMONSTRATED |
| vwap_reclaim | 180 | 0.085 | [-0.164, 0.344] | NOT_DEMONSTRATED |
| gap_fade | 171 | 0.002 | [-0.243, 0.239] | NOT_DEMONSTRATED |
| prior_day_break | 80 | -0.162 | [-0.5, 0.234] | INSUFFICIENT_SAMPLE |
| support_bounce | 119 | -0.061 | [-0.376, 0.276] | NOT_DEMONSTRATED |
| swing_breakout | 124 | -0.071 | [-0.4, 0.223] | NOT_DEMONSTRATED |
| steady_scalper | 482 | 0.032 | [-0.057, 0.113] | NOT_DEMONSTRATED |
| zone_rejection | 13 | -0.28 | [-1.022, 0.661] | INSUFFICIENT_SAMPLE |

## Chart-based exits vs fixed exits (same entries)
Verdict: **NOT_DEMONSTRATED** - the 95% range for the per-trade difference includes zero
Pooled out-of-sample: {'paired_trades': 203, 'mean_difference_R': -0.1, 'ci_low': -0.215, 'ci_high': 0.018, 'atr_exp_R': 0.096, 'chart_exp_R': -0.005}

Baseline (1h-trend, one trade/day) OOS: {'trades': 272, 'win_rate': 0.456, 'avg_win_R': 1.532, 'avg_loss_R': -0.996, 'gross_expectancy_R': 0.186, 'net_expectancy_R': 0.157, 'total_net_R': 42.57, 'profit_factor': 1.29, 'max_drawdown_R': 15.1, 'longest_losing_streak': 14, 't_stat': 1.92, 'ci_level': 0.9962, 'ci_low': -0.062, 'ci_high': 0.388}

**Options research: UNAVAILABLE** - No free source of historical SPY option bid/ask quotes was found. Alpaca's free feed is indicative, not actual quotes, and cannot support execution-realistic option backtests.

Limitations:
- Bootstrap CIs ignore serial correlation between trades.
- Free intraday history is short; regime coverage may be poor.
- IEX-only volume understates real volume; VWAP/relative volume are approximations.
- Past results do not predict future results.