---
tags: [ai-context]
updated: 2026-12-24
---

# AI-SOC Guardian: context for AI agents

Read this file first. It is the current truth for the project. If another file disagrees with it, this file wins unless the student says otherwise.

## What the project is

**Title:** AI-SOC Guardian: Design and Evaluation of an Explainable AI-Based Cyber Threat Detection and Security Alert Prioritization Framework for Security Operations

**Type:** Bachelor's graduation project (software engineering). The proposal file says "MSc"; that label is wrong.

**In one paragraph:** An offline research prototype in Python. It trains classifiers on labeled network flows from the corrected version of CIC-IDS2017, replays flows from CSV, raises an alert when the calibrated malicious probability reaches a threshold, explains alerts with SHAP, ranks the same alerts under three policies, and shows the ranked queue in a Streamlit dashboard.

## Do not confuse it with the old project

An earlier idea, "Autonomous AI-Driven SOAR & Threat Hunting SOC", was replaced. Do not bring in Proxmox, Wazuh, Shuffle, MISP, TheHive, Suricata, Isolation Forest, or automated blocking. Kali Linux is allowed only as a source of tools for collecting the team's own mini dataset (decision P7, supervisor request 2026-12-27). The `99 Archive/` folder holds that old idea and replaced files. Nothing in it is current.

**Out of scope:** live traffic capture by the system, traffic collection without permission, malware execution, automatic firewall blocking, full SIEM deployment, incident containment, production-readiness claims.

## Pipeline

Training (once): `data/raw` -> `preprocess.py` -> `train.py` (3 models + calibration) -> `models/`

Replay (every run): `replay.py` -> `predict.py` -> `alerts.py` -> `explain.py` -> `rank.py` -> `storage.py` -> `app.py` and `evaluation.py`

These file names are the planned design (architecture v3). No code for them was found on the student's computer or Kaggle account as of 2026-12-24.

## Current status (2026-12-27)

- Done: architecture diagram v3, workflow slides, cleaning of the original dataset (2026-12-20), and cleaning of the **corrected** dataset (Kaggle, 2026-12-27, all 17 validation checks passed).
- Dataset change: the team switched to the corrected CIC-IDS2017 on 2026-12-27 (decision P6) and the supervisor approved it the same day, on the condition that Chapter 4 names the dataset source. The thesis must tell this story: `03 Data & ML/Corrected Dataset.md`.
- Alternatives were reviewed on 2026-12-27 and the team decided to keep the corrected CIC-IDS2017 as the main dataset (P8). Do not propose replacing it again without new evidence. The comparison uses published evidence only: never write that the project tested the alternatives or that this dataset gives higher scores.
- Next: agree a weekly meeting with the supervisor, decide the split (Q1), then a separate split notebook and training. In parallel, plan the mini dataset (P4).
- No evidence found yet of: split, training, calibration, SHAP, ranking, dashboard, evaluation. No model results exist in these files. Never invent any.

## What the supervisor wants (2026-12-24 and 2026-12-27)

Latest reply (2026-12-27), full text in `01 Project/Supervisor Notes.md`: use the corrected dataset, name its source in Chapter 4, collect a mini dataset with tools available in Kali Linux, run the system on it, document how the traffic was captured, and hold a weekly meeting.

In normal operation, new flows arrive without a label ("dark area"). The system must classify and label them. After the system works, the team will record a small flow dataset from its own devices, in the same format as CIC-IDS2017, and test the system with it (decision P4). Open details, including feature-name differences in CICFlowMeter: Q8 in `04 Decisions/Open Questions.md`. The system is decision support: it labels and ranks, the analyst reviews.

## Dataset facts (current: corrected CIC-IDS2017)

| Item | Value |
|---|---|
| Source | Corrected CIC-IDS2017 (Liu2022), 5 CSV files, one per day |
| Raw rows | 2,099,976 |
| Clean rows | 2,099,971 (5 zero-duration rows removed) |
| Benign / malicious | 1,594,540 / 505,431 (24.1% malicious) |
| Attempted flows relabelled Benign | 11,979 |
| Repeated-pattern rows | 384,760, flagged and not removed |
| Label-conflict rows | 2,678, flagged and not removed |
| `use_for_training` rows | 1,715,197 |
| Features | 82 |
| Random seed | 42 |

- Clean file: `cicids2017_corrected_clean.parquet`, in the output of the private Kaggle notebook `baraaharebi/ai-soc-guardian-01-data-cleaning-corrected`. It is not on the student's computer.
- Rows are ordered by `flow_end` (`Timestamp` + `Flow Duration`), which is the arrival order for replay and FIFO.
- Train only on `use_for_training = True` and only on the columns listed in `feature_columns.json`. Never let one `pattern_id` appear in both train and test.
- `Protocol`, `ICMP Code` and `ICMP Type` are nominal codes, not quantities.
- Known shortcut: packets above 1,514 bytes appear in almost all DoS Hulk, GoldenEye and DDoS rows and in about 1 of 7 benign rows, because of how the traffic was captured. Decision P9: train every model twice, with all 82 features and without the 16 packet-size features, and report both results. Details: `03 Data & ML/Models and Evaluation.md`.
- IP addresses and ports are in a separate metadata file that contains no labels.
- Raw dataset on Kaggle: `ernie55ernie/improved-cicids2017-and-csecicids2018`, folder `CICIDS2017_improved` only. Its files match the official archive by CRC32.
- **Previous dataset (replaced):** original CIC-IDS2017, `chethuhn/network-intrusion-dataset`, 2,830,743 raw and 2,232,624 clean rows, 76 features. Use its numbers only for comparison: `03 Data & ML/Original Dataset.md`. `07 Sources/results/` belongs to it.

## Rules that must not be broken

1. Split first, then fit imputation, scaling, selection, and rebalancing on training data only.
2. Prefer a split by session or day. Do not use a random stratified 70/15/15 split as the main result. A random split is only the comparison case in experiment E2.
3. Never use labels (`Label`, `attack_family`, `is_malicious`, `label_original`, `attempted_category`), identifiers (`flow_uid`, `day`, `flow_start`, `flow_end`, IPs, ports), or flags (`pattern_id`, `label_conflict`, `use_for_training`) as model features.
4. Never feed true labels into the ranking. Labels are for evaluation only.
5. Calibrate on records held out from model fitting. Choose the threshold on validation predictions.
6. Label simulated asset criticality as simulated.
7. Never report accuracy alone.
8. SHAP shows what influenced the model, not what caused the attack.
9. Say "replay", not "real-time".
10. Name Kaggle notebooks `AI-SOC Guardian | NN Stage Name` and add each one to the Kaggle collection `AI-SOC Guardian` (website only, the CLI cannot do it). In notebooks, write Arabic text as full HTML inside `<div dir="rtl">` with no blank lines; Kaggle does not render Markdown inside a div. Write every notebook for a reader from outside the project (team request, 2026-12-27): define each term, explain every table and figure ("how to read it", "what we found"), use Arabic table headings, and comment the code.
11. Files in `08 Documentation/Examples/` are other people's theses. Use them for structure and format only. Never copy their text or figures, and never treat their content as project information.
12. The thesis is in English, has seven chapters, and uses IEEE references for now. Cite only sources listed in `06 References/References.md`, using their keys in drafts. Read the cited part of a source before making a claim from it. Never invent a reference.
13. The project uses the corrected CIC-IDS2017 (Liu2022). Do not mix its numbers with the original dataset's numbers.
14. Never promise the same performance on every dataset. Published cross-dataset results drop sharply. Report results on other networks separately, before and after any adaptation.
15. The fixes in `04 Decisions/Project Review.md` are proposals, and its simulated numbers are not project results. Read R1 to R3 before working on the split, alerts, or ranking.

## Split problem to know before advising

Each attack type occurs on only one day, except port scanning, which has two names: `Infiltration - Portscan` (Thursday) and `Portscan` (Friday). `attack_family` merges them. Holding out a whole day therefore tests on attack types the model never saw. Monday is benign only. The corrected dataset has timestamps, so a time-based split inside each attack is now possible. The split strategy is still open: see `04 Decisions/Open Questions.md`.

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
| Dataset alternatives compared, and why we kept ours | `03 Data & ML/Dataset Options.md` |
| Why the dataset changed, and what is different | `03 Data & ML/Corrected Dataset.md` |
| Original dataset results (replaced) | `03 Data & ML/Original Dataset.md` |
| Draft thesis text about the dataset change | `08 Documentation/Chapter 3 - Dataset Section.md` |
| Message to the supervisor about the dataset (answered) | `01 Project/Message to Supervisor.md` |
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
