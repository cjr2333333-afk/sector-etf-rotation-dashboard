# Final Robust Ensemble Sector Outperformance Predictions

Generated: 2026-12-03 21:41:45

This uses the best ensemble-only recipe per sector from the sector outperformance ensemble experiment. The test metrics are from the held-out 2025-10-01+ period. The latest prediction uses the newest feature row in the databases and is not a labeled test result.

| Ticker | Sector | Latest Date | Probability | Predicts >1% Outperformance | Test Acc | Test AUC | Ensemble |
|---|---|---|---:|---:|---:|---:|---|
| XLI | Industrials | 2026-12-03 | 0.891 | 1 | 0.732 | 0.791 | ensemble_aucw_all_base |
| XLP | Consumer Staples | 2026-12-03 | 0.625 | 1 | 0.695 | 0.679 | ensemble_equal_logit_et_hgb |
| XLB | Materials | 2026-12-03 | 0.603 | 1 | 0.639 | 0.601 | ensemble_equal_extra_trees_pair |
| XLV | Health Care | 2026-12-03 | 0.514 | 1 | 0.681 | 0.751 | ensemble_aucw_all_base |
| XLY | Consumer Discretionary | 2026-12-03 | 0.509 | 0 | 0.693 | 0.612 | ensemble_equal_extra_trees_pair |
| XLK | Information Technology | 2026-12-03 | 0.415 | 1 | 0.654 | 0.534 | ensemble_aucw_logit_et_hgb |
| XLU | Utilities | 2026-12-03 | 0.390 | 0 | 0.700 | 0.812 | ensemble_equal_extra_trees_pair |
| XLF | Financials | 2026-12-03 | 0.111 | 0 | 0.711 | 0.793 | ensemble_aucw_all_base |
| XLE | Energy | 2026-12-03 | 0.073 | 0 | 0.514 | 0.777 | ensemble_equal_logit_et_hgb |

Interpretation: `1` means the ensemble probability is above the validation-selected threshold for that sector recipe. The model is predicting the positive class: sector 21-day return minus SPY 21-day return greater than +1%.