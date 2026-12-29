# Results

Summary evaluation metrics and diagnostic plots published from the CICIDS2017 benchmark run.

| File | Contents |
| --- | --- |
| `protocol_a_temporal_metrics.csv` | Protocol A aggregate metrics + TP/FP/FN/TN counts |
| `protocol_b_random_metrics.csv` | Protocol B aggregate metrics + TP/FP/FN/TN counts |
| `f1_split_gap.csv` | Random B − Temporal A F1-score gap comparison |
| `lofo_unseen_family_recall.csv` | Leave-one-family-out recall @ 1% FPR budget |
| `recall_at_fixed_fpr.csv` | Recall at fixed 1% and 5% FPR budgets |
| `five_seed_stability.csv` | Mean/std across seeds `[42, 7, 21, 99, 123]` |
| `timing_comparison.csv` | Train/predict times and flows/sec (machine-specific) |
| `figures/*.png` | 9 benchmark diagnostic charts (ROC/PR curves, confusion matrices, heatmaps, feature importance) |
