# Final Robust Ensemble Sector Outperformance Predictions

Generated: 2026-12-02 17:43:02

This uses the best ensemble-only recipe per sector from the sector outperformance ensemble experiment. The test metrics are from the held-out 2025-10-01+ period. The latest prediction uses the newest feature row in the databases and is not a labeled test result.

| Ticker | Sector | Latest Date | Probability | Predicts >1% Outperformance | Test Acc | Test AUC | Ensemble |
|---|---|---|---:|---:|---:|---:|---|
| XLI | Industrials | 2026-11-30 | 0.924 | 1 | 0.730 | 0.789 | ensemble_aucw_all_base |
| XLP | Consumer Staples | 2026-12-02 | 0.623 | 1 | 0.698 | 0.681 | ensemble_equal_logit_et_hgb |
| XLB | Materials | 2026-12-02 | 0.600 | 1 | 0.641 | 0.603 | ensemble_equal_extra_trees_pair |
| XLV | Health Care | 2026-12-02 | 0.583 | 1 | 0.684 | 0.752 | ensemble_aucw_all_base |
| XLY | Consumer Discretionary | 2026-12-02 | 0.506 | 0 | 0.696 | 0.616 | ensemble_equal_extra_trees_pair |
| XLK | Information Technology | 2026-12-02 | 0.418 | 1 | 0.657 | 0.537 | ensemble_aucw_logit_et_hgb |
| XLU | Utilities | 2026-12-02 | 0.351 | 0 | 0.703 | 0.817 | ensemble_equal_extra_trees_pair |
| XLF | Financials | 2026-12-02 | 0.072 | 0 | 0.711 | 0.793 | ensemble_aucw_all_base |
| XLE | Energy | 2026-12-02 | 0.063 | 0 | 0.512 | 0.775 | ensemble_equal_logit_et_hgb |

Interpretation: `1` means the ensemble probability is above the validation-selected threshold for that sector recipe. The model is predicting the positive class: sector 21-day return minus SPY 21-day return greater than +1%.