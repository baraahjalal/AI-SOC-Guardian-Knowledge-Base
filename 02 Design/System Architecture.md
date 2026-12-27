---
tags: [design]
source: "architecture-v3.drawio, workflow-diagrams.pptx"
---

# System Architecture

النسخة المعتمدة: **v3** (2 ديسمبر 2026). أسماء الملفات هي التصميم المخطط له.

![[architecture-v3.png]]

## Part 1: Training (مرة واحدة)

| المكون | Input | Output |
|---|---|---|
| `data/raw` | CIC-IDS2017 CSVs (النسخة المصححة، P6) | الداتا الخام |
| `preprocess.py` | الداتا الخام | داتا نظيفة ومقسمة، مع fit على train فقط |
| `train.py` | train وvalidation | 3 موديلات مع calibration |
| `models/` | الموديل المختار | model, pipeline, calibration, threshold |

## Part 2: Replay (كل تشغيل)

| المكون | Input | Output |
|---|---|---|
| `replay.py` | CSV rows | flows بترتيب موثق |
| `predict.py` | flow | calibrated score |
| `alerts.py` | score | alert لما `score >= threshold` |
| `explain.py` | alert | SHAP values |
| `rank.py` | alerts | 3 ترتيبات |
| `storage.py` | كل النتائج | SQLite أو CSV |
| `app.py` | التخزين | Streamlit dashboard |
| `evaluation.py` | التخزين والـ true labels | metrics وPrecision@k والوقت |

> [!important]
> الـ true labels تدخل في `evaluation.py` فقط، وما تدخلش أبداً في `rank.py`.

## الأدوات المقترحة

Python, pandas, NumPy, scikit-learn, SHAP, Streamlit, Plotly, SQLite/CSV, joblib, Git, pytest. وDocker اختياري.

الـ slides الأصلية فيها أخطاء معروفة: [[Known Source Errors]].
