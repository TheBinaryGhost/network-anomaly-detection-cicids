# NIST AI RMF 1.0 Operational Risk Assessment

This assessment applies the **NIST Artificial Intelligence Risk Management Framework (AI RMF 1.0)**—**Govern, Map, Measure, and Manage**—to the CICIDS2017 binary network anomaly detection benchmark. It treats the model strictly as a **SOC decision-support prototype**, not an autonomous blocking control.

---

## 1. Govern

| Governance Control | Benchmark Status | Operational Requirement |
| --- | --- | --- |
| Intended use boundary | Binary flow-level alert triage research prototype | Prohibit autonomous packet dropping or SIEM auto-isolation without human-in-the-loop validation |
| Accountability & ownership | Not reported in source artifact (research prototype) | Assign model owner (Detection Engineering), risk owner (SOC Lead), and periodic review cadence |
| Change & threshold control | Static 99th-percentile benign calibration | Require documented approval and regression testing before promoting threshold or feature changes |
| Auditability | Metrics extracted across 2 protocols, 5 seeds, and LOFO | Version-control datasets, hashes, preprocessing pipelines, and confusion matrices before production |

---

## 2. Map

| Context Dimension | Findings from Benchmark Evidence |
| --- | --- |
| Primary users & decisions | Tier-1 / Tier-2 SOC analysts triaging flagged network flows (`BENIGN` vs `ATTACK`) |
| Operating environment | Offline batch evaluation over CICIDS2017 week-long lab captures; live streaming *not* tested |
| Data lineage & quality | 2,830,743 raw rows → 2,520,798 cleaned flows after removing NaN/Inf and 308,381 exact duplicates (10.89%) |
| Key known bias / defects | CICIDS2017 lab-generated traffic, known flow-construction/labeling issues (Engelen et al., 2021), tiny counts for Infiltration (36), SQLi (21), and Heartbleed (11) |
| Shortcut-learning exposure | `Destination Port` dominates Random Forest permutation importance in both Protocol A and Protocol B |
| Residual leakage risk | 7,203 (0.724%) test flows in Protocol A and 9,874 (1.306%) in Protocol B share identical feature vectors with training rows |

---

## 3. Measure

Empirical risk indicators measured directly in the benchmark:

| Risk Category | Metric / Evidence | Measured Value | Risk Rating |
| --- | --- | --- | --- |
| Alert fatigue / FPR drift | Random Forest overall FPR vs. ~1% benign calibration target (Protocol A) | **2.95%** (22,766 false positives) | High |
| Session-specific alert spikes | Benign FPR on `Friday-Afternoon-DDoS` (Protocol A) | **15.64%** (RF); **35.51%** (Isolation Forest) | Critical |
| Temporal generalization drop | F1 delta between Random Split B and Temporal Split A | RF: **−0.2665**; DT: **−0.4607**; LR: **−0.2403** | High |
| Unseen-family blind spots | LOFO Recall @ 1% FPR on `Bot` and `PortScan` | Bot: **0.0000** (all supervised); PortScan: **0.0111–0.1211** | Critical |
| Low-FPR detection floor | Recall @ 1% FPR (Protocol A) | RF: **0.4279**; LR: **0.5045**; DT: **0.3747**; IF: **0.0000** | High |
| Seed sensitivity | 5-seed F1 standard deviation (Protocol A) | RF: **0.0051** (stable); DT: **0.2393** (unstable) | Medium (DT High) |
| Compute latency | Flows scored/sec (machine-specific reference) | RF: 3.34M/s; IF: 188k/s (slowest scoring) | Low–Medium |

---

## 4. Manage

| Risk | Mitigation Strategy | Priority |
| --- | --- | --- |
| Alert fatigue & FPR drift | Implement rolling benign threshold recalibration using recent verified baseline traffic; alert on session-level FPR spikes via shadow mode before enabling paging | P0 |
| Unseen attack blind spots (`Bot`, `PortScan`) | Pair ML flow classifiers with deterministic detections (Zeek/Suricata signatures, egress beacon heuristics, port-scan rate thresholds) and hybrid RF + anomaly scoring | P0 |
| Adversarial evasion via port/packet shaping | Evaluate ablations removing `Destination Port` and raw length artifacts; add behavioral graph/sequence features resilient to ephemeral port randomization | P1 |
| Concept drift | Replace single Mon–Wed / Thu–Fri split with rolling walk-forward validation; track PSI/KL feature drift and schedule periodic retraining | P1 |
| Benchmark overfitting | Cross-validate on UNSW-NB15, corrected CICIDS2017 (Engelen et al.), and internal sanitized enterprise netflow telemetry | P1 |
| Explainability gap | Integrate per-alert SHAP explanations for SOC analyst triage instead of relying solely on global built-in/permutation importance | P2 |

---

## Limitations & Unverified Controls

- Adversarial evasion attacks (e.g., crafted packet padding, mimicry, FGSM/flow perturbation) were **not experimentally simulated** in the source report—noted strictly as architectural risk derived from feature-importance evidence.
- Live SIEM latency, packet-loss tolerance, and analyst mean-time-to-triage (MTTT) are **Not reported in source artifact**.
