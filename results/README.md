# Results & Provenance

Standalone CSV exports from the original notebook run were **not present** in the source archive. The CSV files in this directory are **exact transcriptions** of the result tables embedded inside the original evaluation report (verified against the extracted PNG plots in `results/figures/`). No values have been interpolated or fabricated.

| File | Provenance |
| --- | --- |
| `protocol_a_temporal_metrics.csv` | Protocol A aggregate metrics + TP/FP/FN/TN counts |
| `protocol_b_random_metrics.csv` | Protocol B aggregate metrics + TP/FP/FN/TN counts |
| `f1_split_gap.csv` | Random B − Temporal A F1-score gap comparison |
| `lofo_unseen_family_recall.csv` | Leave-one-family-out recall @ 1% FPR budget |
| `recall_at_fixed_fpr.csv` | Recall at fixed 1% and 5% FPR budgets |
| `five_seed_stability.csv` | Mean/std across seeds `[42, 7, 21, 99, 123]` |
| `timing_comparison.csv` | Train/predict times and flows/sec (machine-specific) |
| `figures/*.png` | 9 clean plots extracted directly from the report PDF (cover sheet, metadata, and local paths excluded) |
