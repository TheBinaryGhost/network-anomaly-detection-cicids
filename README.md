# Network Anomaly Detection Benchmark (CICIDS2017)

A detection-engineering benchmark evaluating binary network intrusion detection on CICIDS2017 under **chronological (temporal)** and **leave-one-family-out (LOFO)** validation protocols—contrasted against conventional random splits—paired with a **NIST AI RMF 1.0** operational risk analysis.

---

## Executive Summary

Most published IDS benchmarks report >99% F1-score using random stratified train/test splits. When flows from the same attack capture session are split across both partitions, supervised classifiers can memorize session-level statistics rather than generalize to future or unseen attacks.

This benchmark evaluates four models—**Logistic Regression**, **Decision Tree**, **Random Forest**, and **Isolation Forest**—across two split protocols on cleaned CICIDS2017 traffic (2,520,798 deduplicated, finite flows):

- **Protocol A (Primary — Temporal / Unseen-Attack):** Train on Monday–Wednesday (1,526,504 flows; 13.29% attack), test on Thursday–Friday (994,294 flows; 22.41% attack).
- **Protocol B (Contrast — Random 70/30 Stratified Split):** Train on 1,764,558 flows (16.89% attack), test on 756,240 flows (16.89% attack).

Key empirical finding: **Random Forest** leads the primary temporal evaluation (**F1: 0.7090, PR-AUC: 0.8320, ROC-AUC: 0.9256, Recall: 0.6053**), yet suffers a **0.2665 F1 drop** relative to its random-split score (0.9755). Decision Tree exhibits an even steeper **0.4607 F1 drop** (0.9958 → 0.5351).

---

## Threat Model & Why Random Splits Inflate IDS Performance

| Threat Dimension | Random Split Assumption | Production SOC Reality |
| --- | --- | --- |
| Attack timing | Flows from the same attack burst appear in both train and test | Future attacks occur strictly after model training |
| Attack novelty | All attack families are represented during training | Novel or unlabelled attack families emerge post-deployment |
| False-alarm calibration | Test benign distribution mirrors training benign traffic | Distribution shift inflates FPR beyond the calibrated budget |
| Feature leakage | High-cardinality or session-specific artifacts boost interpolation | Port numbers and packet timing distributions shift across hosts/days |

### Dataset Hygiene & Leakage Audit

Source dataset: CICIDS2017 (8 session CSV files, combined raw size: **2,830,743 records, 80 columns**, 78 numerical features + `Label` + `SourceFile`).

| Data Quality Finding | Count / Detail | Remediation Applied |
| --- | --- | --- |
| Infinite values | `Flow Bytes/s`: 1,509; `Flow Packets/s`: 2,867 | Converted infinities to NaN and removed |
| Missing values | `Flow Bytes/s`: 1,358 | Removed incomplete rows |
| Duplicate rows | 308,381 exact feature+label duplicates (10.89%) | Deduplicated **prior** to train/test splitting |
| Constant columns | 8 constant columns | Dropped |
| Duplicate feature column | `Fwd Header Length.1` duplicated `Fwd Header Length` | Dropped duplicate |
| Sentinel negative values | `-1` in `Init_Win_bytes_forward` / `Init_Win_bytes_backward` | Preserved (valid unavailable TCP-window sentinel) |
| Feature skew & redundancy | 41/69 features with \|skew\| > 5; 44 pairs with \|r\| > 0.95 | Signed log transform; correlation filter fit on training split only |
| Exact row-index overlap | 0 in Protocol A; 0 in Protocol B | Verified via leakage audit |
| Identical feature-vector overlap | Protocol A: 7,203 test flows (0.724%); Protocol B: 9,874 (1.306%) | Documented residual limitation of CICIDS2017 flow features |

Cleaned binary class distribution: **83.11% BENIGN**, **16.89% ATTACK** (2,520,798 total flows).

---

## Pipeline Overview

```mermaid
flowchart LR
    A["8 CICIDS2017 CSVs<br/>(2,830,743 rows)"] --> B["Clean & Deduplicate<br/>(drop NaN/Inf, const, dup)"]
    B --> C["Dual Split Design<br/>Protocol A: Mon-Wed / Thu-Fri<br/>Protocol B: 70/30 Stratified"]
    C --> D["Leakage-Safe Preprocessing<br/>Signed log + Corr filter + Scale<br/>(fit on train only)"]
    D --> E["1D Hyperparam Tuning<br/>500k train sample (PR-AUC)"]
    E --> F["Benign Calibration<br/>15% benign train (99th pct -> ~1% FPR)"]
    F --> G["Evaluation Suite<br/>Metrics, LOFO, 5-Seed Stability,<br/>Timing, Importance"]
```

Selected hyperparameters (validated via PR-AUC on 500k sample):
- **Protocol A (Mon–Tue train / Wed val):** `lr_C = 0.1`, `dt_max_depth = 5`, `rf_max_depth = 25`, `if_max_samples = 16384`
- **Protocol B (80/20 stratified train val):** `lr_C = 1.0`, `dt_max_depth = 20`, `rf_max_depth = 25`, `if_max_samples = 16384`

*(Isolation Forest is trained strictly on benign traffic; supervised models train on both benign and attack flows.)*

---

## Benchmark Results

### Protocol A — Temporal / Unseen-Attack Evaluation (Primary)

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC | FPR | TP | FP | FN | TN |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.9318 | 0.5208 | 0.6682 | 0.6830 | 0.6677 | 0.0110 | 116,062 | 8,496 | 106,773 | 762,963 |
| Decision Tree | 0.9993 | 0.3654 | 0.5351 | 0.6578 | 0.6531 | 0.0001 | 81,419 | 57 | 141,416 | 771,402 |
| **Random Forest** | **0.8556** | **0.6053** | **0.7090** | **0.9256** | **0.8320** | **0.0295** | **134,876** | **22,766** | **87,959** | **748,693** |
| Isolation Forest | 0.6080 | 0.2706 | 0.3745 | 0.9000 | 0.5554 | 0.0504 | 60,304 | 38,878 | 162,531 | 732,581 |

### Protocol B — Conventional Random 70/30 Split (Contrast)

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC | FPR | TP | FP | FN | TN |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.9461 | 0.8738 | 0.9085 | 0.9917 | 0.9487 | 0.0101 | 111,601 | 6,361 | 16,121 | 622,157 |
| Decision Tree | 0.9923 | 0.9994 | 0.9958 | 0.9996 | 0.9983 | 0.0016 | 127,642 | 990 | 80 | 627,528 |
| Random Forest | 0.9522 | 0.9999 | 0.9755 | 1.0000 | 0.9998 | 0.0102 | 127,713 | 6,412 | 9 | 622,106 |
| Isolation Forest | 0.7009 | 0.1160 | 0.1990 | 0.9561 | 0.7155 | 0.0101 | 14,813 | 6,321 | 112,909 | 622,197 |

### F1-Score Gap (Random B − Temporal A)

| Model | Temporal A F1 | Random B F1 | B − A Gap |
| --- | ---: | ---: | ---: |
| Decision Tree | 0.5351 | 0.9958 | +0.4607 |
| Random Forest | 0.7090 | 0.9755 | +0.2665 |
| Logistic Regression | 0.6682 | 0.9085 | +0.2403 |
| Isolation Forest | 0.3745 | 0.1990 | −0.1755 |

![F1 comparison between temporal split A and random split B](results/figures/f1-temporal-vs-random.png)

### Leave-One-Family-Out (LOFO) Recall on Unseen Attack Families (1% FPR Budget)

Infiltration (36 flows), SQL Injection (21 flows), and Heartbleed (11 flows) were excluded from LOFO due to very small sample sizes.

| Held-Out Attack Family | Logistic Regression | Decision Tree | Random Forest | Isolation Forest |
| --- | ---: | ---: | ---: | ---: |
| DoS | 0.1951 | 0.2986 | 0.8324 | 0.1526 |
| DDoS | 0.6301 | 0.5073 | 0.7785 | 0.1541 |
| PortScan | 0.0111 | 0.1211 | 0.0247 | 0.0059 |
| Bot | 0.0000 | 0.0000 | 0.0000 | 0.0051 |
| Web attacks | 0.0028 | 0.8745 | 0.9711 | 0.0000 |
| Brute force (Patator) | 0.2107 | 0.0645 | 0.2784 | 0.0019 |

![Leave-One-Family-Out recall and ROC-AUC heatmap](results/figures/lofo-generalization-heatmap.png)

### Recall at Fixed False-Positive Rate Budgets

| Protocol | Model | Recall @ 1% FPR | Recall @ 5% FPR |
| --- | --- | ---: | ---: |
| A (Temporal) | Logistic Regression | 0.5045 | 0.5939 |
| A (Temporal) | Decision Tree | 0.3747 | 0.5868 |
| A (Temporal) | Random Forest | 0.4279 | 0.6581 |
| A (Temporal) | Isolation Forest | 0.0000 | 0.2396 |
| B (Random) | Logistic Regression | 0.8720 | 0.9789 |
| B (Random) | Decision Tree | 0.9994 | 0.9994 |
| B (Random) | Random Forest | 0.9999 | 1.0000 |
| B (Random) | Isolation Forest | 0.1149 | 0.6923 |

### Five-Seed Stability (`[42, 7, 21, 99, 123]`)

| Protocol | Model | F1 Mean | F1 Std | Recall Mean | Recall Std | FPR Mean | FPR Std |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | Decision Tree | 0.4281 | 0.2393 | 0.2923 | 0.1634 | 0.0001 | 0.0000 |
| A | Isolation Forest | 0.1947 | 0.1008 | 0.1304 | 0.0785 | 0.0513 | 0.0011 |
| A | Logistic Regression | 0.6207 | 0.0456 | 0.4678 | 0.0486 | 0.0106 | 0.0003 |
| A | Random Forest | 0.7130 | 0.0051 | 0.6092 | 0.0074 | 0.0287 | 0.0009 |
| B | Decision Tree | 0.9960 | 0.0001 | 0.9994 | 0.0000 | 0.0015 | 0.0000 |
| B | Isolation Forest | 0.1826 | 0.0716 | 0.1069 | 0.0465 | 0.0100 | 0.0001 |
| B | Logistic Regression | 0.9085 | 0.0033 | 0.8734 | 0.0070 | 0.0100 | 0.0003 |
| B | Random Forest | 0.9753 | 0.0004 | 0.9999 | 0.0000 | 0.0103 | 0.0002 |

### Compute Timing (Machine-Specific Reference)

| Protocol | Model | Train (s) | Predict (s) | Flows Scored / sec |
| --- | --- | ---: | ---: | ---: |
| A | Logistic Regression | 2.7 | 0.3 | 3,561,467 |
| A | Decision Tree | 6.5 | 0.0 | 41,630,859 |
| A | Random Forest | 21.0 | 0.3 | 3,341,796 |
| A | Isolation Forest | 2.6 | 5.3 | 187,966 |
| B | Logistic Regression | 5.2 | 0.2 | 3,804,273 |
| B | Decision Tree | 19.1 | 0.0 | 26,501,186 |
| B | Random Forest | 27.0 | 0.4 | 2,120,792 |
| B | Isolation Forest | 2.8 | 5.8 | 131,520 |

### Additional Visual Diagnostics & Executed Outputs

- [Full sanitized benchmark report (PDF)](docs/benchmark-report.pdf)
- [Confusion matrices (Protocol A)](results/figures/confusion-matrices-protocol-a.png)
- [ROC and Precision-Recall curves (Protocol A)](results/figures/roc-pr-curves-protocol-a.png)
- [Attack-specific recall heatmap](results/figures/attack-specific-recall.png)
- [Precision-recall threshold trade-off](results/figures/precision-recall-threshold-tradeoff.png)
- [Feature correlation heatmap](results/figures/feature-correlation-heatmap.png)
- [Built-in feature importance (RF/DT)](results/figures/builtin-feature-importance.png)
- [Permutation importance (Random Forest)](results/figures/permutation-importance-rf.png)
- [Dataset initial exploration output](results/figures/dataset-initial-exploration.png)
- [Raw class distribution](results/figures/raw-class-distribution.png)
- [Negative sentinel values audit](results/figures/negative-values-audit.png)
- [Feature reduction & memory optimization](results/figures/feature-reduction-memory-opt.png)
- [Cleaned attack distribution](results/figures/cleaned-attack-distribution.png)
- [Leakage audit output](results/figures/leakage-audit-output.png)
- [Hyperparameter tuning output](results/figures/hyperparameter-tuning-output.png)
- [Session-level FPR analysis](results/figures/session-fpr-analysis.png)
- [Recall at fixed FPR output](results/figures/recall-at-fixed-fpr-output.png)
- [Timing comparison table](results/figures/timing-comparison-table.png)
- [Five-seed stability output](results/figures/five-seed-stability-output.png)

---

## NIST AI RMF 1.0 Operational Risk Summary

See [docs/ai-risk-assessment.md](docs/ai-risk-assessment.md) for the full Govern / Map / Measure / Manage breakdown. Key operational risks observed directly in the benchmark:

- **Alert Fatigue & FPR Drift:** Random Forest's FPR jumped from a ~1% calibration target to **2.95%** overall in Protocol A (and **15.64%** during `Friday-Afternoon-DDoS`, generating 22,766 false positives across 994,294 flows). Isolation Forest peaked at **35.51%** benign FPR on that same session.
- **Concept Drift:** Fixed thresholds calibrated on historical benign traffic fail to hold across shifted traffic distributions (Monday–Wednesday vs. Thursday–Friday).
- **Dataset Bias & Labeling Defects:** CICIDS2017 contains known flow-construction and labeling defects (documented in Engelen et al., 2021) and extreme scarcity for `Infiltration` (36), `SQL Injection` (21), and `Heartbleed` (11).
- **Adversarial Evasion / Shortcut Learning:** `Destination Port` is the **#1 feature by permutation importance** for Random Forest across both protocols—an attacker altering target ports or mimicking benign packet-length variance can evade flow classifiers.

---

## Reproducibility & Release Status

- **Raw dataset excluded:** Download CICIDS2017 CSVs from the official Canadian Institute for Cybersecurity dataset archive (`MachineLearningCVE`, 8 CSV files). Place them locally in a gitignored `data/` folder.
- **Notebook & scripts:** Summary metrics and plots are published under `results/`. Full runnable `.ipynb` notebooks and modular `.py` scripts are not included in this release (see [notebooks/README.md](notebooks/README.md) and [src/README.md](src/README.md) for the exact pipeline stages).
- **Planned roadmap:** Add modular Python pipeline scripts, SHAP/LIME per-alert explainability, rolling multi-window temporal splits, and cross-dataset evaluation on UNSW-NB15 / CIC-IDS2018.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## Portfolio Cross-Links

- Profile: [TheBinaryGhost](https://github.com/TheBinaryGhost)
- Application Security Blueprint: [flask-secure-auth-blueprint](https://github.com/TheBinaryGhost/flask-secure-auth-blueprint)
- Cloud Security Architecture: [azure-secure-landing-zone-blueprint](https://github.com/TheBinaryGhost/azure-secure-landing-zone-blueprint)
- GRC / DFIR Case Studies: [cybersecurity-grc-case-studies](https://github.com/TheBinaryGhost/cybersecurity-grc-case-studies)

## License

Released under the [MIT License](LICENSE).
