---
tags: [source, readable-copy]
original: "AI-SOC Guardian Proposal.docx"
---

> [!warning] Readable copy of the .docx
> The proposal says MSc. That label is wrong: see [[Known Source Errors]].

# AI-SOC Guardian

Design and Evaluation of an Explainable AI-Based Cyber Threat Detection and Security Alert Prioritization Framework for Security Operations

## Abstract

Security Operations Centers (SOCs) depend on timely threat detection and alert investigation, but high alert volumes, false positives, and limited interpretability can hinder analyst triage. This study proposes AI-SOC Guardian, a research prototype combining network-flow-based machine-learning intrusion detection, explanation of model predictions, and a transparent risk-informed alert ranking mechanism. Using CIC-IDS2017 as a primary public benchmark, the research will compare interpretable and ensemble classifiers under leakage-aware evaluation; generate local explanations for selected alerts; and assess whether a prioritized alert queue improves the identification of true malicious events within a constrained analyst review budget. The experimental design will include held-out capture/day testing when feasible, ablation studies, timing measurements, and an exploratory external dataset assessment using harmonized features. The resulting artifact will be a reproducible Python pipeline and a Streamlit-based SOC dashboard. Success will be judged by independently measured detection metrics, top-k alert effectiveness, explanation overhead, and transparent reporting of failure cases—not by unverified claims of operational readiness.

## 1. Background

Network intrusion detection tools can generate large quantities of events that require human analysis. Identifying true incidents and deciding what to investigate first is an operational challenge known as alert fatigue. Research on SOC alert fatigue highlights the importance of effective alert triage, analyst support, and human–AI collaboration [1]. Machine learning can identify patterns in network-flow data, but high benchmark accuracy alone does not establish reliability in a production SOC. Additional concerns include dataset leakage, distribution shift, unexplained predictions, and the time cost of analyzing alerts [2, 3].

The proposed AI-SOC Guardian framework is intended to evaluate a practical research question: whether an explainable detector combined with transparent prioritization can provide better analyst-facing alert queues than an unranked or score-only baseline while preserving acceptable detection performance. NIST incident-response guidance [4] informs the proposed investigation workflow, and the NIST AI Risk Management Framework [5] informs model transparency and reliability considerations.

## 2. Problem statement and research gap

Many experimental intrusion-detection studies emphasize aggregate classification accuracy. However, SOC analysts care about missed attacks, false alarms, alert order, diagnostic evidence, and processing delay. Published studies have already explored explainable alert triage, so the contribution of this MSc is not the first combination of AI and SOC alert ranking. The defensible research gap is a reproducible, controlled evaluation of how detection quality, model explanations, and ranking rules interact under leakage-aware testing and limited review capacity [1–3].

The system will therefore distinguish three separate claims: (i) identifying suspicious flow records; (ii) explaining which measured features influence model outputs; and (iii) improving the order in which generated alerts are presented. An improvement in one dimension will not be treated as proof of improvement in the others.

## 3.  Objectives

Aim: To design, implement, and rigorously evaluate AI-SOC Guardian as an explainable machine-learning framework for detecting suspicious enterprise network flows and prioritizing SOC investigation alerts.

- Review published work on network-flow intrusion detection, explainable AI, and SOC alert triage.
- Prepare and document a reproducible, leakage-aware evaluation dataset and preprocessing pipeline.
- Train and compare at least three classifiers using identical splits and appropriate tuning procedures.
- Integrate local model explanations and a transparent, configurable alert-ranking scheme.
- Implement a dashboard demonstrating replayed detection events, alert ranking, and investigation evidence.
- Evaluate detection accuracy, false-positive burden, ranked alert utility, latency, and limitations.
- Discuss practical deployment requirements, responsible use, and avenues for future work.

## 4. Research questions and hypotheses

| Research question | Evaluation approach |
|---|---|
| RQ1. How reliably can the selected models detect malicious network-flow records? | Compare precision, recall, macro-F1, PR-AUC and false-positive rate on held-out data. |
| RQ2. Does risk-informed prioritization improve analyst-facing alert order over baselines? | Compare precision@k, recall@k and malicious-event discovery at fixed review budgets. |
| RQ3. What explanatory value and computational cost does the explanation layer introduce? | Assess local explanation consistency, feature relevance checks and per-alert time overhead. |
| RQ4. How sensitive is the framework to different capture conditions or datasets? | Run grouped/temporal evaluation; attempt cross-dataset testing only with justified feature alignment. |

Working hypotheses (to be tested, not assumed): H1—at least one trained classifier will outperform a simple baseline on macro-F1 or PR-AUC; H2—the proposed alert-ranking policy will improve precision@k over FIFO and model-score-only rankings under the same alert-review budget; H3—explanations will impose measurable computational overhead, requiring a trade-off between interpretability and response time. If evidence does not support these hypotheses, the dissertation will report the negative findings.

## 5. Project scope and boundaries

Included: supervised classification of labeled network-flow CSV records; model validation; local explanations; rules-based risk enrichment; replay-style event ingestion; a Streamlit dashboard; and empirical comparison against baselines. The primary output is a research prototype, not a certified production security product.

Excluded: unauthorized traffic collection, malware execution in real networks, autonomous firewall blocking, full enterprise SIEM deployment, endpoint malware analysis, incident containment orchestration, and claims of real-time packet capture based solely on dataset replay. No specialized network architecture is required.

## 6. Research design and methodology

### 6.1 Research approach

The study will employ a design-science methodology supported by quantitative experiments. The software artifact (AI-SOC Guardian) will be constructed iteratively and evaluated through reproducible experiments. Source code, package versions, dataset provenance, random seeds, configurations, and evaluation scripts will be documented.

### 6.2 Datasets and preprocessing

Primary dataset: CIC-IDS2017, released by the Canadian Institute for Cybersecurity, containing labeled benign and attack traffic and more than 80 extracted network-flow features [6]. Secondary dataset: UNSW-NB15 for optional external validation, subject to compatible feature definitions and label harmonization [7]. The external dataset will never be presented as a direct comparable test without documenting its schema and distribution differences.

- Audit class balance, duplicates, missing/infinite values, column names and availability of capture-day metadata.
- Remove target labels and identifiers or source artifacts that create leakage; justify each retained predictor.
- Create training, validation, and test partitions, preferring group-by-day/session or other non-overlapping partitions when suitable.
- Fit imputation, encoding, scaling, selection, and any rebalancing on training data only.
- Retain a final untouched test set and document any class exclusions or feature harmonization.

### 6.3 Candidate models

Baseline models: logistic regression and Random Forest. Additional candidate: gradient-boosted trees (such as HistGradientBoosting or XGBoost if available). A lightweight multilayer perceptron may be evaluated as an optional neural benchmark. Training will include controlled hyperparameter selection on development data and an unchanged final test set. Model complexity will be evaluated against latency and interpretability, not solely predictive scores.

### 6.4 Explainability module

Apply SHAP or an appropriate model-specific feature-attribution method to selected alerts to show influential observed flow attributes [8]. To avoid overstating explanation validity, report that feature attribution indicates model association, not proof of causality or attack intent. Quantify explanation computation time and check consistency across repeated runs or small, non-destructive perturbations. Where possible, compare explanations against known data-generating attributes and basic feature-removal tests.

### 6.5 Alert prioritization

Convert detector output into a structured event with a unique event ID, model score, observed flow evidence, explanatory features, timestamp (replay time), and triage recommendation. Compare three ranking policies: A—first-in-first-out (FIFO); B—descending calibrated model score; C—score plus transparent contextual impact rules. Contextual fields (for example, asset criticality) may be simulated in the prototype, but must be clearly labeled as assumptions. Ground-truth attack labels must never be included as inputs to the ranking engine. Ranking effectiveness will be evaluated under a fixed alert-review budget (e.g., top 10, top 50, top 100), using separate malicious labels only for scoring.

### 6.6 Prototype system architecture

Public labeled flow datasets → data validation and preprocessing → trained classifier → calibrated detection scores → explanation and alert-enrichment components → ranked event store → Streamlit SOC dashboard → evaluation/reporting module.

Proposed technologies: Python, pandas, NumPy, scikit-learn, SHAP, Streamlit, Plotly, SQLite/CSV event storage, Git, pytest, and optionally Docker. The project can be completed on an ordinary workstation; a dedicated GPU is useful only if neural models are included.

### 6.7 Experimental plan

| Experiment | Comparator / measure | Research purpose |
|---|---|---|
| E1: Detector benchmark | Logistic regression, Random Forest, boosted trees | Identify quality/complexity trade-offs. |
| E2: Leakage-aware testing | Random split vs grouped/day-based split if feasible | Assess optimism from common splits. |
| E3: Queue-prioritization ablation | FIFO vs score-only vs context-aware ranking | Assess top-k prioritization utility. |
| E4: Explanation costs | With vs without local explanations | Measure overhead and consistency. |
| E5: External stress test | Compatible features on alternate dataset, if feasible | Characterize distribution shift. |

### 6.8 Evaluation metrics and reporting

Detection: confusion matrix, precision, recall, macro-F1, per-class recall, area under the precision–recall curve (average precision), false-positive rate, and false positives per fixed number of benign flows. Ranking: precision@k, recall@k, number of true malicious flows discovered within a fixed review budget, and rank position of first true malicious event. Efficiency: median/p95 prediction latency, explanation latency, throughput, and memory use. Reliability: confidence intervals from appropriate grouped resampling, sensitivity to thresholds, and error analysis. Report test counts and class prevalence; avoid reporting accuracy alone.

Statistical comparisons will use paired bootstrap intervals or a suitable paired test when appropriate for the event dependence structure. Any small analyst usability exercise will be optional and reported separately from detector performance; it will not be used to claim reduced analyst investigation time without real participants and appropriate study design.

## 7. Expected research contribution

- A reproducible experimental evaluation of network-flow intrusion detection beyond headline accuracy.
- A structured comparison of detection-oriented and analyst-review-oriented alert ranking metrics.
- An explainable SOC dashboard linked to measured classifier outputs and transparent ranking rules.
- A practical discussion of dataset leakage, distribution shift, model limitations, and incident-response integration.
- Openable code, test configurations, documented data-processing choices, and a defensible limitations section.

The expected deliverable is an evaluated artifact and evidence-based assessment. No numerical improvements are claimed before experiments are performed.

## 8. Proposed timeline (24 weeks)

| Weeks | Milestone | Outputs |
|---|---|---|
| 1–4 | Literature review and requirements | Research questions, review matrix, system requirements |
| 5–7 | Dataset audit and experimental protocol | Data dictionary, split policy, leakage checklist |
| 8–11 | Baseline and comparative modeling | Trained models, benchmark tables, error analysis |
| 12–14 | Explainability and alert ranking | Attribution component and ranking policies |
| 15–17 | Dashboard and end-to-end integration | Working replay-based prototype |
| 18–20 | Evaluation and ablation studies | Metrics, latency profiles, uncertainty analysis |
| 21–22 | Dissertation drafting and revision | Methods, results, discussion, references |
| 23–24 | Final validation and defense | Final dissertation, code, demo and slides |

## 9. Risks, ethics, and limitations

| Risk / limitation | Mitigation |
|---|---|
| Training–test leakage and duplicate flows | Split before preprocessing; inspect near-duplicates and capture groups. |
| Benchmark data differ from live enterprise traffic | Explicit domain-shift caveat; use external testing where feasible. |
| Class imbalance and false-positive burden | Use macro metrics, PR-AUC, per-class outcomes and threshold curves. |
| Unreliable confidence scores | Perform probability calibration on validation data; report calibration quality. |
| Explanations appear authoritative but are only correlational | Present them as model attributions and provide cautionary text. |
| Artificial asset criticality may distort ranking outcomes | Mark simulated context clearly; include score-only ablation. |
| Sensitive network metadata or misuse risks | Use public datasets, safe local testing and no unauthorized monitoring. |
| Time constraints | Build binary detection and rank-based MVP before optional extensions. |

Ethical practice: the work will use authorized public datasets or consented lab data; store data locally with access control where needed; document privacy implications of network metadata; and keep all response recommendations human-reviewed. The framework is decision support, not an automatic incident-confirmation or enforcement system.

## 10. Deliverables and dissertation structure

- An MSc proposal and literature review with identified research gap.
- Clean, versioned training and evaluation scripts plus an experiment log.
- Trained models, explanation logic, risk-ranking module and Streamlit dashboard.
- An evaluation report with tables, confidence intervals, latency, and documented failure cases.
- A final dissertation, Git repository, installation guide, and recorded demonstration.

Suggested dissertation chapters: (1) Introduction; (2) Literature Review; (3) Research Methodology; (4) System Design and Implementation; (5) Experiments and Results; (6) Discussion, Limitations and Ethical Considerations; (7) Conclusion and Future Work.

## 11. Selected references

[1] Alert Fatigue in Security Operations Centres: Research Challenges and Opportunities. ACM Computing Surveys, 2025. https://doi.org/10.1145/3723158

[2] On the Cross-Dataset Generalization of Machine Learning for Network Intrusion Detection, 2024. https://arxiv.org/abs/2402.10974

[3] A dynamic explainable AI framework for real-time intrusion detection and automated alert prioritization in security operation centers. Scientific Reports, 2026. https://www.nature.com/articles/s41598-026-72373-6

[4] NIST SP 800-61 Rev. 3. Incident Response Recommendations and Considerations for Cybersecurity Risk Management, 2025. https://doi.org/10.6028/NIST.SP.800-61r3

[5] NIST AI 100-1. Artificial Intelligence Risk Management Framework (AI RMF 1.0), 2023. https://doi.org/10.6028/NIST.AI.100-1

[6] Canadian Institute for Cybersecurity. CIC-IDS2017 Dataset. https://www.unb.ca/cic/datasets/ids-2017.html

[7] UNSW Research. The UNSW-NB15 Dataset. https://research.unsw.edu.au/projects/unsw-nb15-dataset

[8] Lundberg, S. M. and Lee, S.-I. A Unified Approach to Interpreting Model Predictions. NeurIPS, 2017. https://proceedings.neurips.cc/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html

[9] MITRE ATT&CK. Enterprise adversary behavior knowledge base. https://attack.mitre.org/

[10] scikit-learn. Model Evaluation: Quantifying the Quality of Predictions. https://scikit-learn.org/stable/modules/model_evaluation.html

## Submission note

This is an academically structured draft. Replace the student, university and supervisor placeholders and adapt the methodology, length, citation style and approval requirements to the relevant MSc programme. Experimental performance is intentionally not invented.

