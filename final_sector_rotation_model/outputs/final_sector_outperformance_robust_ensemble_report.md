# Final Robust Ensemble Sector Outperformance Predictions

Generated: 2026-12-05 03:44:34

This uses the best ensemble-only recipe per sector from the sector outperformance ensemble experiment. The test metrics are from the held-out 2025-10-01+ period. The latest prediction uses the newest feature row in the databases and is not a labeled test result.

| Ticker | Sector | Latest Date | Probability | Predicts >1% Outperformance | Test Acc | Test AUC | Ensemble |
|---|---|---|---:|---:|---:|---:|---|
| XLI | Industrials | 2026-12-04 | 0.745 | 1 | 0.733 | 0.793 | ensemble_aucw_all_base |
| XLP | Consumer Staples | 2026-12-04 | 0.631 | 1 | 0.692 | 0.677 | ensemble_equal_logit_et_hgb |
| XLB | Materials | 2026-12-04 | 0.607 | 1 | 0.636 | 0.598 | ensemble_equal_extra_trees_pair |
| XLY | Consumer Discretionary | 2026-12-04 | 0.495 | 0 | 0.690 | 0.610 | ensemble_equal_extra_trees_pair |
| XLK | Information Technology | 2026-12-04 | 0.411 | 1 | 0.651 | 0.531 | ensemble_aucw_logit_et_hgb |
| XLU | Utilities | 2026-12-04 | 0.393 | 0 | 0.697 | 0.809 | ensemble_equal_extra_trees_pair |
| XLV | Health Care | 2026-12-04 | 0.374 | 1 | 0.678 | 0.750 | ensemble_aucw_all_base |
| XLF | Financials | 2026-12-04 | 0.110 | 0 | 0.711 | 0.793 | ensemble_aucw_all_base |
| XLE | Energy | 2026-12-04 | 0.073 | 0 | 0.516 | 0.779 | ensemble_equal_logit_et_hgb |

Interpretation: `1` means the ensemble probability is above the validation-selected threshold for that sector recipe. The model is predicting the positive class: sector 21-day return minus SPY 21-day return greater than +1%.