# Notebooks

The original Jupyter notebook (`.ipynb`) used to generate the CICIDS2017 benchmark tables and plots was **not present** in the local source archive at staging time.

## Pipeline Stages Documented in Source Report

1. Environment setup and imports (`numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`)
2. Load and concatenate 8 CICIDS2017 session CSVs (2,830,743 rows × 80 columns + `SourceFile`)
3. Data quality checks & cleaning (drop infinities/NaNs, drop 308,381 exact duplicates, drop 8 constant columns + duplicate `Fwd Header Length.1`, cast to `float32`, retain `-1` sentinels in `Init_Win_bytes_*`)
4. Target construction (`AttackType` preserved; binary `IsAttack` target created)
5. Train/test splitting (Protocol A: Mon–Wed train / Thu–Fri test; Protocol B: 70/30 stratified random split)
6. Leakage audit (index overlap = 0; identical feature-vector overlap counted)
7. Correlation filter & signed log transform (fit on train split only)
8. Lightweight hyperparameter tuning on 500k-row sample (optimized by PR-AUC)
9. Benign 15% calibration split (99th percentile threshold targeting ~1% FPR)
10. Evaluation: aggregate metrics, confusion matrices, ROC/PR curves, attack-specific recall, session-level FPR, recall @ 1%/5% FPR, timing, 5-seed stability, leave-one-family-out, built-in & permutation feature importance.

## Planned Addition

Before archiving the production benchmark, export the original notebook here with all absolute local paths and user outputs stripped (`nbconvert --clear-output` or sanitized execution).
