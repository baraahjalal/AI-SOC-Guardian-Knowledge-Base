---
tags: [ai-context]
updated: 2026-12-24
---

# AI-SOC Guardian: context for AI agents

Read this file first. It is the current truth for the project. If another file disagrees with it, this file wins unless the student says otherwise.

## What the project is

**Title:** AI-SOC Guardian: Design and Evaluation of an Explainable AI-Based Cyber Threat Detection and Security Alert Prioritization Framework for Security Operations

**Type:** Bachelor's graduation project (software engineering). The proposal file says "MSc"; that label is wrong.

**In one paragraph:** An offline research prototype in Python. It trains classifiers on labeled network flows from CIC-IDS2017, replays flows from CSV, raises an alert when the calibrated malicious probability reaches a threshold, explains alerts with SHAP, ranks the same alerts under three policies, and shows the ranked queue in a Streamlit dashboard.

## Do not confuse it with the old project

An earlier idea, "Autonomous AI-Driven SOAR & Threat Hunting SOC", was replaced. Do not bring in Proxmox, Wazuh, Shuffle, MISP, TheHive, Suricata, Kali, Isolation Forest, or automated blocking. The `99 Archive/` folder holds that old idea and replaced files. Nothing in it is current.

**Out of scope:** live traffic capture by the system, traffic collection without permission, malware execution, automatic firewall blocking, full SIEM deployment, incident containment, production-readiness claims.

## Pipeline

Training (once): `data/raw` -> `preprocess.py` -> `train.py` (3 models + calibration) -> `models/`

Replay (every run): `replay.py` -> `predict.py` -> `alerts.py` -> `explain.py` -> `rank.py` -> `storage.py` -> `app.py` and `evaluation.py`

These file names are the planned design (architecture v3). No code for them was found on the student's computer or Kaggle account as of 2026-12-24.

## Current status (2026-12-24)

- Done: architecture diagram v3, workflow slides, dataset cleaning (run on Kaggle 2026-12-20, all validation checks passed; three runs gave the same SHA-256).
- Next: decide between the original and the corrected dataset (Q10), then a separate split notebook.
- No evidence found yet of: split, training, calibration, SHAP, ranking, dashboard, evaluation. No model results exist in these files. Never invent any.

## What the supervisor wants (clarified by the team 2026-12-24)

In normal operation, new flows arrive without a label ("dark area"). The system must classify and label them. After the system works, the team will record a small flow dataset from its own devices, in the same format as CIC-IDS2017, and test the system with it (decision P4). Open details, including feature-name differences in CICFlowMeter: Q8 in `04 Decisions/Open Questions.md`. The system is decision support: it labels and ranks, the analyst reviews.

## Dataset facts (from `cleaning_report.json`)

| Item | Value |
|---|---|
| Source | CIC-IDS2017, 8 CSV files |
| Raw rows | 2,830,743 |
| Clean rows | 2,232,624 |
| Benign / malicious | 1,896,402 / 336,222 (15.1% malicious) |
| Features | 76 |
| Removed: exact duplicates | 594,712 |
| Removed: NaN or infinite | 2,867 |
| Removed: conflicting labels | 540 |
| Random seed | 42 |

- `Destination Port` is kept in a separate metadata file, not used as a feature.
- This version of the dataset has no IP addresses and no timestamps. Order inside a session is unknown.
- 8 features are constant across the whole dataset. They were kept on purpose; selection must be decided on training data only.
- Raw dataset on Kaggle: `chethuhn/network-intrusion-dataset`. Do not use `dhoogla/cicids2017`; it is a different version.
- Cleaned file: `cicids2017_clean.parquet`, in the output of the Kaggle notebook `baraaharebi/ai-soc-guardian-01-data-cleaning`. It is not on the student's computer.
- Ordered feature list: `07 Sources/results/feature_columns.json`.

## Rules that must not be broken

1. Split first, then fit imputation, scaling, selection, and rebalancing on training data only.
2. Prefer a split by session or day. Do not use a random stratified 70/15/15 split as the main result. A random split is only the comparison case in experiment E2.
3. Never use `Label`, `is_malicious`, `session`, `day`, `flow_uid`, or `Destination Port` as model features.
4. Never feed true labels into the ranking. Labels are for evaluation only.
5. Calibrate on records held out from model fitting. Choose the threshold on validation predictions.
6. Label simulated asset criticality as simulated.
7. Never report accuracy alone.
8. SHAP shows what influenced the model, not what caused the attack.
9. Say "replay", not "real-time".
10. Name Kaggle notebooks `AI-SOC Guardian | NN Stage Name` and add each one to the Kaggle collection `AI-SOC Guardian` (website only, the CLI cannot do it). In notebooks, write Arabic text as full HTML inside `<div dir="rtl">` with no blank lines; Kaggle does not render Markdown inside a div.
11. Files in `08 Documentation/Examples/` are other people's theses. Use them for structure and format only. Never copy their text or figures, and never treat their content as project information.
12. The thesis is in English, has seven chapters, and uses IEEE references for now. Cite only sources listed in `06 References/References.md`, using their keys in drafts. Read the cited part of a source before making a claim from it. Never invent a reference.
13. The original CIC-IDS2017 files have published errors in flows and labels that our cleaning does not fix. State this as a limitation. Whether to switch to the corrected version (Liu2022) is open: Q10. Switching is recommended but not approved; do not treat it as decided. Details: `03 Data & ML/Corrected Dataset.md`.
14. Never promise the same performance on every dataset. Published cross-dataset results drop sharply. Report results on other networks separately, before and after any adaptation.
15. The fixes in `04 Decisions/Project Review.md` are proposals, and its simulated numbers are not project results. Read R1 to R3 before working on the split, alerts, or ranking.

## Split problem to know before advising

Each attack type occurs in only one session. PortScan, for example, is only in FRI_PS, and DDoS only in FRI_DD. Holding out a whole session therefore tests on attack types the model never saw. Monday is benign only. The split strategy is still open: see `04 Decisions/Open Questions.md`.

## How to work with the student

- Answer in short, simple, natural Arabic. Keep technical terms in English.
- Do not repeat what is already in this vault.
- Ask when something is unclear. Do not assume, and do not change anything that was not requested.
- Report failures honestly and suggest the next step.
- Mark anything unverified as unverified.

## Where to look

| Need | File |
|---|---|
| Aim, questions, scope, team, supervisor | `01 Project/Project Overview.md` |
| What the supervisor asked for | `01 Project/Supervisor Notes.md` |
| What Chapter 4 must contain | `01 Project/Chapter 4 Requirements.md` |
| Architecture and stages | `02 Design/System Architecture.md` |
| Dataset and cleaning | `03 Data & ML/Dataset and Cleaning.md` |
| Kaggle notebooks and which one is current | `03 Data & ML/Kaggle.md` |
| Models, ranking, metrics | `03 Data & ML/Models and Evaluation.md` |
| Verified references and how much of each was read | `06 References/References.md` |
| Corrected dataset: differences and steps (proposal) | `03 Data & ML/Corrected Dataset.md` |
| Draft message to the supervisor (not sent) | `01 Project/Message to Supervisor.md` |
| Comparison with similar papers | `06 References/Literature Matrix.md` |
| Chapter 1 outline and sample | `08 Documentation/Chapter 1 - Introduction.md` |
| Thesis structure | `08 Documentation/Thesis Plan.md` |
| Lessons from other theses (format only) | `08 Documentation/Thesis Examples.md` |
| Decisions and reasons | `04 Decisions/Decision Log.md` |
| Undecided points | `04 Decisions/Open Questions.md` |
| Errors in source files | `04 Decisions/Known Source Errors.md` |
| Tools and skills: installed, proposed, rejected | `05 Progress/Tools and Skills.md` |
| Everything pending, in one list | `05 Progress/Pending.md` |
| Critical review: strengths, weaknesses, proposed fixes | `04 Decisions/Project Review.md` |
| Status | `05 Progress/Current Status.md` |
| Full proposal text | `07 Sources/Proposal (readable).md` |
| Cleaning code and output | `07 Sources/Cleaning Notebook (readable).md` |

## Keeping this up to date

If you can edit files, update this vault after every piece of work, without being asked: when a decision changes, update `Decision Log.md`; when work is finished, update `Current Status.md`; when anything is opened, answered, or finished, update `05 Progress/Pending.md`, which is the only list of pending items; then update this file if the fact appears here. Do not edit files in `07 Sources/`.

The vault is its own git repository, backed up to the **private** GitHub repo `baraahjalal/AI-SOC-Guardian-Knowledge-Base`. The student approved automatic backup on 2026-12-24: after every vault update, commit and push to this repo without asking. Before pushing, check that no passwords, keys, or personal contact details were added. Never force-push. This approval covers this private repo only, not the public code repo. Never make that repo public: it holds team names and another team's thesis. Project code goes in the separate public repo `baraahjalal/AI_SOC_Guardian`.
