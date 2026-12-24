---
tags: [source, readable-copy, data]
original: "01-data-cleaning.ipynb"
---

> [!info] Readable copy of `01-data-cleaning.ipynb` (code + text outputs, long outputs cut at 1500 characters)

# تنظيف وتدقيق بيانات CIC-IDS2017

**AI-SOC Guardian · المرحلة 01: تنظيف البيانات**

يحوّل هذا الدفتر ملفات CSV الثمانية الخام إلى بيانات نظيفة وموثّقة، جاهزة لمرحلة التقسيم والتدريب، مع سجلّ كامل لكل صف حُذف وسبب حذفه.

## النتيجة باختصار

| المؤشر | القيمة |
|---|---|
| الصفوف الخام | 2,830,743 |
| الصفوف النظيفة | 2,232,624 (78.9% من الخام) |
| عدد الـ features | 76 |
| Benign | 1,896,402 |
| Malicious | 336,222 (15.1%) |
| الفحوصات النهائية | 14 من 14 ناجحة |

## خريطة الخطوات

| # | الخطوة | الناتج |
|---|---|---|
| 0 | الإعداد والإصدارات | بيئة قابلة لإعادة الإنتاج |
| 1 | اكتشاف الملفات | جدول الملفات الثمانية وأحجامها |
| 2 | القراءة والتدقيق الخام | الأبعاد، الترميز، تطابق الأعمدة |
| 3 | العمود المكرر `Fwd Header Length.1` | تحقق ثم حذف |
| 4 | توحيد الـ Labels | جدول التحويل |
| 5 | فصل الـ Metadata (مثل `Destination Port`) | ملف metadata منفصل |
| 6 | القيم المفقودة واللانهائية | تحليل ثم حذف |
| 7 | الصفوف المكررة (على مستوى كل الأيام) | تحليل ثم حذف |
| 8 | الصفوف المتناقضة في الـ Label | تحليل ثم حذف |
| 9 | تدقيق ما تبقّى (قيم سالبة، أعمدة ثابتة) | تقرير فقط |
| 10 | تصغير الأنواع (بدون فقدان دقة) | توفير الذاكرة |
| 11 | الفحوصات النهائية | جدول نجاح/فشل |
| 12 | الحفظ والتحقق من الملفات المحفوظة | ملفات `/kaggle/working` |
| 13 | الملخص النهائي | الجداول والأشكال النهائية |

## خارج نطاق هذا الدفتر

| ما لا يفعله | السبب |
|---|---|
| تقسيم البيانات إلى train / validation / test | مرحلة مستقلة، حتى لا تختلط القرارات |
| Scaling أو Imputation أو Feature Selection أو معالجة عدم التوازن | تُضبط على بيانات التدريب **فقط** لمنع الـ data leakage |
| تعديل الملفات الأصلية | ملفات `/kaggle/input` للقراءة فقط، وكل المخرجات تُكتب في `/kaggle/working` |

## إعادة التشغيل

1. أضف داتاسيت `chethuhn/network-intrusion-dataset` كـ **Input**، ولا تضف غيره حتى لا تتكرر الملفات.
2. اختر **Save Version** ثم **Save & Run All (Commit)**، فتظهر الملفات في تبويب **Output**.
3. تُحفظ الأشكال البيانية كصور داخل `/kaggle/working/figures`، وعناوينها بالإنجليزية حتى تظهر الحروف بشكل صحيح.

## الخطوة 0 — الإعداد وتسجيل البيئة

**الهدف:** تثبيت الإعدادات في مكان واحد وتسجيل إصدارات المكتبات، لأن إعادة الإنتاج (Reproducibility) شرط أساسي في المقترح.

**قرارات الإعداد:**

- `RANDOM_SEED = 42`: يُستخدم فقط في أخذ عيّنة المعاينة (لا يوجد أي عشوائية أخرى في التنظيف).
- المخرجات تُكتب في `/kaggle/working` فقط.

**Cell 2**

```python
import os, re, gc, sys, json, time, hashlib, platform, warnings
from datetime import datetime, timezone
from pathlib import Path

import numpy as np
import pandas as pd
import matplotlib
import matplotlib.pyplot as plt
from IPython.display import display

warnings.filterwarnings("ignore", category=FutureWarning)
pd.set_option("display.max_columns", 120)
pd.set_option("display.width", 220)
pd.set_option("display.float_format", "{:,.3f}".format)

plt.rcParams.update({
    "figure.dpi": 110, "axes.grid": True, "grid.alpha": 0.3,
    "axes.spines.top": False, "axes.spines.right": False, "font.size": 10,
})
COLOR_BENIGN, COLOR_ATTACK, COLOR_NEUTRAL = "#14B8A6", "#EF4444", "#6366F1"

# ---------------- الإعدادات ----------------
INPUT_PATH = os.environ.get("CIC_INPUT_PATH", "/kaggle/input")
OUTPUT_DIR = Path(os.environ.get("CIC_OUTPUT_DIR", "/kaggle/working"))
FIG_DIR = OUTPUT_DIR / "figures"
OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
FIG_DIR.mkdir(parents=True, exist_ok=True)

RANDOM_SEED = 42
SAMPLE_PER_CLASS = 200          # حجم عيّنة المعاينة لكل فئة (ملف CSV صغير للتصفح عبر الواجهة)
LABEL_COL = "Label"
TARGET_COL = "is_malicious"
ID_COLS = ["flow_uid", "session", "day"]   # أعمدة تعريف وتقسيم وليست Features

# أي عمود من هذه الأسماء يُفصل عن الـ Features ويُحفظ في ملف metadata (إن وُجد في الداتا)
METADATA_CANDIDATES = [
    "Flow ID", "Source IP", "Src IP", "Source Port", "Src Port",
    "Destination IP", "Dst IP", "Destination Port", "Dst Port", "Timestamp",
]
REDUNDANT_COL, REDUNDANT_OF = "Fwd Header Length.1", "Fwd Header Length"

def show_fig(fig, name):
    """يحفظ الشكل كصورة ثم يعرضه."""
    fig.savefig(FIG_DIR / f"{name}.png", dpi=150, bbox_inches="tight")
    plt.show()

START_TIME = datetime.now(timezone.utc)
versions = {
    "python": sys.version.split()[0], "platform": platform.platform(),
    "pandas": pd.__version__, "numpy": np.__version__, "matplotlib": matplotlib.__version__,
}
try:
    import pyarrow
    versions["pyarrow"] = pyarrow.__version__
except ImportError:
    raise ImportError("pyarrow مطلوبة لحفظ ملفات parquet (موجودة افتراضياً في Kaggle).")
print("بدء التشغيل (UTC):", START_TIME.isoformat(timespec="seconds"))
for k, v in versions.items():
    print(f"{k:12s}: {v}")
```

```text
بدء التشغيل (UTC): 2026-12-20T18:11:20+00:00
python      : 3.13.18
platform    : Linux-6.18.55+-x86_64-with-glibc2.39
pandas      : 2.3.3
numpy       : 2.1.3
matplotlib  : 3.10.0
pyarrow     : 23.0.1
```

## الخطوة 1 — اكتشاف الملفات

**الهدف:** التأكد أن الملفات الثمانية موجودة مرة واحدة فقط، وربط كل ملف بـ **جلسة التقاط (session)** و**اليوم**.

**لماذا هذا مهم؟**

- هذه النسخة من الداتاسيت **لا تحتوي عمود Timestamp**، لذلك فإن **اسم الملف هو المعلومة الوحيدة** عن وقت الالتقاط. سنحوّله إلى عمودي `session` و`day` حتى نستطيع لاحقاً عمل تقسيم حسب اليوم (تجربة E2 في المقترح).
- نرتّب الملفات **زمنياً** (من الاثنين إلى الجمعة) وليس أبجدياً، لأن ترتيب الدمج يحدد أي نسخة تبقى عند حذف المكررات (تبقى **أول** نسخة ظهرت زمنياً).

إذا وُجد ملف مفقود أو مكرر (مثلاً إضافة داتاسيتين) يتوقف الدفتر برسالة واضحة بدل أن يُكمل بنتائج خاطئة.

**Cell 4**

```python
# (code, day, نمط اسم الملف بحروف صغيرة) بالترتيب الزمني
SESSIONS = [
    ("MON",    "Monday",    "monday"),
    ("TUE",    "Tuesday",   "tuesday"),
    ("WED",    "Wednesday", "wednesday"),
    ("THU_AM", "Thursday",  "thursday-workinghours-morning"),
    ("THU_PM", "Thursday",  "thursday-workinghours-afternoon"),
    ("FRI_AM", "Friday",    "friday-workinghours-morning"),
    ("FRI_PS", "Friday",    "friday-workinghours-afternoon-portscan"),
    ("FRI_DD", "Friday",    "friday-workinghours-afternoon-ddos"),
]
DAY_ORDER = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"]
SESSION_ORDER = [s[0] for s in SESSIONS]

all_csv = sorted(p for p in Path(INPUT_PATH).rglob("*") if p.is_file() and p.suffix.lower() == ".csv")
found, ignored = {}, []
for p in all_csv:
    name = p.name.lower()
    hits = [s for s in SESSIONS if s[2] in name]
    if not hits:
        ignored.append(p)
        continue
    best = max(hits, key=lambda s: len(s[2]))          # أكثر نمط تحديداً
    found.setdefault(best[0], []).append(p)

problems = []
for code, _, _ in SESSIONS:
    if code not in found:
        problems.append(f"ملف مفقود للجلسة {code}")
    elif len(found[code]) > 1:
        problems.append(f"أكثر من ملف للجلسة {code}: " + " | ".join(str(x) for x in found[code]))
if problems:
    raise RuntimeError("مشكلة في ملفات الإدخال:\n- " + "\n- ".join(problems))
if ignored:
    print("ملفات CSV تم تجاهلها (لا تطابق جلسات CIC-IDS2017):", [p.name for p in ignored])

session_paths = {code: found[code][0] for code, _, _ in SESSIONS}
files_df = pd.DataFrame([{
    "session": code, "day": day, "file": session_paths[code].name,
    "size_MB": session_paths[code].stat().st_size / 1024**2,
} for code, day, _ in SESSIONS])
display(files_df)
print(f"عدد الملفات: {len(files_df)} | الحجم الكلي: {files_df['size_MB'].sum():,.1f} MB")
```

```text
session        day                                               file  size_MB
0     MON     Monday                  Monday-WorkingHours.pcap_ISCX.csv  168.732
1     TUE    Tuesday                 Tuesday-WorkingHours.pcap_ISCX.csv  128.821
2     WED  Wednesday               Wednesday-workingHours.pcap_ISCX.csv  214.735
3  THU_AM   Thursday  Thursday-WorkingHours-Morning-WebAttacks.pcap_...   49.613
4  THU_PM   Thursday  Thursday-WorkingHours-Afternoon-Infilteration....   79.253
5  FRI_AM     Friday          Friday-WorkingHours-Morning.pcap_ISCX.csv   55.615
6  FRI_PS     Friday  Friday-WorkingHours-Afternoon-PortScan.pcap_IS...   73.343
7  FRI_DD     Friday   Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv   73.551
```

```text
عدد الملفات: 8 | الحجم الكلي: 843.7 MB
```

## الخطوة 2 — القراءة والتدقيق الخام

**ما يحدث في هذه الخطوة لكل ملف:**

1. قراءة الملف بترميز `utf-8`، وإن فشل نستخدم `latin-1` (بعض أسماء الـ Web Attacks تحتوي حرفاً خاصاً قد يفشل في utf-8). ونسجّل الترميز المستخدم.
2. إزالة المسافات الزائدة من أسماء الأعمدة (الملفات الأصلية تحتوي أسماء مثل `' Flow Duration'` بمسافة في البداية).
3. التأكد أن **مجموعة الأعمدة متطابقة** في الملفات الثمانية قبل الدمج (وإلا يتوقف الدفتر).
4. إضافة أعمدة التتبع: `session`, `day`, `source_file`, `source_row` (رقم الصف داخل الملف الأصلي)، ومنها نبني `flow_uid` — معرّف فريد ثابت لكل flow يربط أي تنبيه لاحقاً بالصف الأصلي.

> **لا حذف ولا تعديل لقيم الـ features في هذه الخطوة.** القراءة والتدقيق فقط.

**Cell 6**

```python
def read_csv_safe(path):
    """قراءة CSV مع بديل للترميز. low_memory=False لتجنّب أنواع مختلطة."""
    try:
        return pd.read_csv(path, encoding="utf-8", low_memory=False), "utf-8"
    except UnicodeDecodeError:
        return pd.read_csv(path, encoding="latin-1", low_memory=False), "latin-1"

frames, load_info, ref_cols = [], [], None
for code, day, _ in SESSIONS:
    path = session_paths[code]
    t0 = time.time()
    d, enc = read_csv_safe(path)
    raw_shape = d.shape
    d.columns = d.columns.astype(str).str.strip()

    if LABEL_COL not in d.columns:
        raise KeyError(f"العمود {LABEL_COL} غير موجود في {path.name}")
    if d.columns.duplicated().any():
        raise ValueError(f"أسماء أعمدة مكررة بعد التنظيف في {path.name}: {d.columns[d.columns.duplicated()].tolist()}")

    if ref_cols is None:
        ref_cols = list(d.columns)
    elif set(d.columns) != set(ref_cols):
        missing, extra = set(ref_cols) - set(d.columns), set(d.columns) - set(ref_cols)
        raise ValueError(f"اختلاف أعمدة في {path.name}: ناقص={missing} زائد={extra}")
    d = d[ref_cols]                                   # نفس ترتيب الأعمدة في كل الملفات

    redundant_identical = None
    if REDUNDANT_COL in d.columns:
        redundant_identical = bool(d[REDUNDANT_OF].equals(d[REDUNDANT_COL]))

    d["session"], d["day"], d["source_file"] = code, day, path.name
    d["source_row"] = np.arange(len(d), dtype="int64")
    frames.append(d)
    load_info.append({
        "session": code, "file": path.name, "encoding": enc,
        "raw_rows": raw_shape[0], "raw_cols": raw_shape[1],
        "redundant_col_identical": redundant_identical,
        "seconds": round(time.time() - t0, 1),
    })
    print(f"✔ {code:7s} {raw_shape[0]:>9,} صف × {raw_shape[1]} عمود | ترميز {enc} | {time.time()-t0:.1f}s")

load_df = pd.DataFrame(load_info)
display(load_df)

df = pd.concat(frames, ignore_index=True)       # الترتيب زمني حسب SESSIONS
del frames
_ = gc.collect()
RAW_ROWS = len(df)
print(f"\nالمجموع بعد الدمج: {RAW_ROWS:,} صف × {df.shape[1]} عمود (يشمل أعمدة التتبع)")

df.insert(0, "flow_uid", df["session"] + "_" + df["source_row"].astype(str).str.zfill(7))
assert df["flow_uid"].is_unique, "flow_uid يجب أن يكون فريداً"
df["session"] = df["session"].astype("category")
df["day"] = df["day"].astype("category")
df["source_file"] = df["source_file"].astype("category")
```

```text
✔ MON       529,918 صف × 79 عمود | ترميز utf-8 | 7.7s
✔ TUE       445,909 صف × 79 عمود | ترميز utf-8 | 6.2s
✔ WED       692,703 صف × 79 عمود | ترميز utf-8 | 9.2s
✔ THU_AM    170,366 صف × 79 عمود | ترميز utf-8 | 2.7s
✔ THU_PM    288,602 صف × 79 عمود | ترميز utf-8 | 4.0s
✔ FRI_AM    191,033 صف × 79 عمود | ترميز utf-8 | 2.8s
✔ FRI_PS    286,467 صف × 79 عمود | ترميز utf-8 | 3.7s
✔ FRI_DD    225,745 صف × 79 عمود | ترميز utf-8 | 3.3s
```

```text
session                                               file encoding  raw_rows  raw_cols  redundant_col_identical  seconds
0     MON                  Monday-WorkingHours.pcap_ISCX.csv    utf-8    529918        79                     True    7.700
1     TUE                 Tuesday-WorkingHours.pcap_ISCX.csv    utf-8    445909        79                     True    6.200
2     WED               Wednesday-workingHours.pcap_ISCX.csv    utf-8    692703        79                     True    9.200
3  THU_AM  Thursday-WorkingHours-Morning-WebAttacks.pcap_...    utf-8    170366        79                     True    2.700
4  THU_PM  Thursday-WorkingHours-Afternoon-Infilteration....    utf-8    288602        79                     True    4.000
5  FRI_AM          Friday-WorkingHours-Morning.pcap_ISCX.csv    utf-8    191033        79                     True    2.800
6  FRI_PS  Friday-WorkingHours-Afternoon-PortScan.pcap_IS...    utf-8    286467        79                     True    3.700
7  FRI_DD   Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv    utf-8    225745        79                     True    3.300
```

```text
المجموع بعد الدمج: 2,830,743 صف × 83 عمود (يشمل أعمدة التتبع)
```

**Cell 7**

```python
# الشكل 1: عدد الصفوف الخام وحجم كل ملف
fig, axes = plt.subplots(1, 2, figsize=(13, 4))
plot_df = load_df.merge(files_df[["session", "size_MB"]], on="session")
axes[0].bar(plot_df["session"], plot_df["raw_rows"], color=COLOR_NEUTRAL)
axes[0].set_title("Fig 1a — Raw rows per capture session")
axes[0].set_ylabel("rows")
for i, v in enumerate(plot_df["raw_rows"]):
    axes[0].text(i, v, f"{v/1000:,.0f}k", ha="center", va="bottom", fontsize=8)
axes[1].bar(plot_df["session"], plot_df["size_MB"], color="#94A3B8")
axes[1].set_title("Fig 1b — Raw CSV size per session (MB)")
axes[1].set_ylabel("MB")
for ax in axes:
    ax.tick_params(axis="x", rotation=30)
plt.tight_layout()
show_fig(fig, "fig01_raw_rows_and_size")
```

## الخطوة 3 — العمود المكرر `Fwd Header Length.1`

**الملاحظة:** النسخة الأصلية من الداتاسيت تحتوي العمودين `Fwd Header Length` و`Fwd Header Length.1` (نتيجة خطأ معروف في تصدير الملفات).

**القاعدة التي نطبّقها:** لا نحذف العمود لمجرد الاسم، بل **نتحقق برمجياً** أنه مطابق تماماً للعمود الأصلي في **كل** ملف. إن كان مطابقاً في الملفات كلها نحذفه، وإن اختلف في أي ملف يتوقف الدفتر لنراجع الحالة يدوياً.

**لماذا الحذف سليم؟** عمودان متطابقان لا يضيفان أي معلومة، لكنهما يضخّمان أهمية feature واحدة في الموديلات وفي تفسيرات SHAP (تتوزع الأهمية بين نسختين).

**Cell 9**

```python
if REDUNDANT_COL in df.columns:
    flags = load_df["redundant_col_identical"].tolist()
    display(load_df[["session", "redundant_col_identical"]])
    if all(flags):
        df = df.drop(columns=[REDUNDANT_COL])
        print(f"✔ العمودان متطابقان في كل الملفات → تم حذف '{REDUNDANT_COL}'.")
    else:
        raise ValueError(f"'{REDUNDANT_COL}' غير مطابق للعمود الأصلي في بعض الملفات؛ راجِع يدوياً قبل الحذف.")
else:
    print("لا يوجد عمود مكرر بهذا الاسم في هذه النسخة من الداتاسيت.")
```

```text
session  redundant_col_identical
0     MON                     True
1     TUE                     True
2     WED                     True
3  THU_AM                     True
4  THU_PM                     True
5  FRI_AM                     True
6  FRI_PS                     True
7  FRI_DD                     True
```

```text
✔ العمودان متطابقان في كل الملفات → تم حذف 'Fwd Header Length.1'.
```

## الخطوة 4 — توحيد أسماء الـ Labels

**المشكلة:** بعض أسماء الفئات تحتوي حرفاً تالفاً (مثل `Web Attack � Brute Force`) بسبب اختلاف الترميز، والفئة السليمة مكتوبة `BENIGN` بحروف كبيرة.

**القواعد (بسيطة وشفّافة):**

1. إزالة المسافات من الطرفين.
2. أي حرف غير ASCII يُستبدل بـ `-` (فيصبح الاسم `Web Attack - Brute Force`).
3. توحيد `BENIGN` → `Benign`.
4. بقية الأسماء (`DoS Hulk`, `PortScan`, `FTP-Patator`, ...) تبقى كما هي.

بعدها نبني **هدفاً ثنائياً** `is_malicious` (0 = Benign، 1 = أي هجوم) **مع الاحتفاظ بالـ Label الأصلي** كي يبقى التصنيف متعدد الفئات ممكناً.

نعرض جدول التحويل كاملاً لأن هذه الخطوة تغيّر نصوصاً وليست أرقاماً، فيجب أن تكون قابلة للمراجعة.

**Cell 11**

```python
def clean_label(s):
    s = str(s).strip()
    s = re.sub(r"[^\x00-\x7F]+", "-", s)
    s = re.sub(r"\s+", " ", s)
    return "Benign" if s.upper() == "BENIGN" else s

raw_unique = pd.Series(df[LABEL_COL].astype(str).unique())
label_map = {u: clean_label(u) for u in raw_unique}
mapping_df = pd.DataFrame({"raw_label": list(label_map.keys()),
                           "clean_label": list(label_map.values())})
mapping_df["raw_label_repr"] = mapping_df["raw_label"].map(repr)
mapping_df["changed"] = mapping_df["raw_label"] != mapping_df["clean_label"]
display(mapping_df[["raw_label_repr", "clean_label", "changed"]].sort_values("clean_label").reset_index(drop=True))

df[LABEL_COL] = df[LABEL_COL].astype(str).map(label_map).astype(object)
assert "Benign" in set(df[LABEL_COL]), "لا توجد فئة Benign بعد التوحيد؛ راجِع جدول التحويل."
assert df[LABEL_COL].nunique() == len(set(label_map.values())), "عدد الفئات غير متوافق مع جدول التحويل"

CLASS_ORDER = (df[LABEL_COL].value_counts().index.tolist())
print("الفئات:", CLASS_ORDER)
```

```text
raw_label_repr                 clean_label  changed
0                       'BENIGN'                      Benign     True
1                          'Bot'                         Bot    False
2                         'DDoS'                        DDoS    False
3                'DoS GoldenEye'               DoS GoldenEye    False
4                     'DoS Hulk'                    DoS Hulk    False
5             'DoS Slowhttptest'            DoS Slowhttptest    False
6                'DoS slowloris'               DoS slowloris    False
7                  'FTP-Patator'                 FTP-Patator    False
8                   'Heartbleed'                  Heartbleed    False
9                 'Infiltration'                Infiltration    False
10                    'PortScan'                    PortScan    False
11                 'SSH-Patator'                 SSH-Patator    False
12    'Web Attack � Brute Force'    Web Attack - Brute Force     True
13  'Web Attack � Sql Injection'  Web Attack - Sql Injection     True
14            'Web Attack � XSS'            Web Attack - XSS     True
```

```text
الفئات: ['Benign', 'DoS Hulk', 'PortScan', 'DDoS', 'DoS GoldenEye', 'FTP-Patator', 'SSH-Patator', 'DoS slowloris', 'DoS Slowhttptest', 'Bot', 'Web Attack - Brute Force', 'Web Attack - XSS', 'Infiltration', 'Web Attack - Sql Injection', 'Heartbleed']
```

**Cell 12**

```python
# سجلّ الخطوات: كل خطوة تحذف صفوفاً تُسجَّل هنا
step_log, removal_records = [], []

def class_split(frame):
    mal = int((frame[LABEL_COL] != "Benign").sum())
    return len(frame) - mal, mal

def snapshot(step, desc, frame, removed=0):
    b, m = class_split(frame)
    step_log.append({"step": step, "description": desc, "rows": len(frame),
                     "removed": int(removed), "benign": b, "malicious": m})

def drop_rows(frame, mask, reason, step, desc):
    """يحذف الصفوف حيث mask=True، ويسجّل عدد المحذوف لكل (session, Label)."""
    mask = np.asarray(mask, dtype=bool)
    if mask.any():
        rec = (frame.loc[mask, ["session", LABEL_COL]].astype({"session": str})
                    .groupby(["session", LABEL_COL]).size().reset_index(name="rows"))
        rec["reason"] = reason
        removal_records.append(rec)
    out = frame.loc[~mask].reset_index(drop=True)
    snapshot(step, desc, out, removed=int(mask.sum()))
    return out

snapshot("S0", "بعد القراءة والدمج وتوحيد الـ Labels (قبل أي حذف)", df)
raw_class_counts = df[LABEL_COL].value_counts().rename("raw_count")
display(raw_class_counts.to_frame().assign(share_pct=lambda t: t["raw_count"] / t["raw_count"].sum() * 100))
```

```text
raw_count  share_pct
Label                                           
Benign                        2273097     80.300
DoS Hulk                       231073      8.163
PortScan                       158930      5.614
DDoS                           128027      4.523
DoS GoldenEye                   10293      0.364
FTP-Patator                      7938      0.280
SSH-Patator                      5897      0.208
DoS slowloris                    5796      0.205
DoS Slowhttptest                 5499      0.194
Bot                              1966      0.069
Web Attack - Brute Force         1507      0.053
Web Attack - XSS                  652      0.023
Infiltration                       36      0.001
Web Attack - Sql Injection         21      0.001
Heartbleed                         11      0.000
```

**Cell 13**

```python
# الشكل 2: توزيع الفئات الخام (مقياس لوغاريتمي)
fig, ax = plt.subplots(figsize=(9, 4.8))
vc = raw_class_counts.sort_values()
ax.barh(vc.index, vc.values, color=[COLOR_BENIGN if i == "Benign" else COLOR_ATTACK for i in vc.index])
ax.set_xscale("log")
ax.set_title("Fig 2 — Raw class distribution (log scale)")
ax.set_xlabel("rows (log)")
for i, v in enumerate(vc.values):
    ax.text(v, i, f" {v:,}", va="center", fontsize=8)
plt.tight_layout()
show_fig(fig, "fig02_raw_class_distribution")
```

## الخطوة 5 — فصل الـ Metadata عن الـ Features

**القرار:** عمود `Destination Port` (وأي عمود هوية آخر موجود مثل IP أو Timestamp أو Flow ID) **لا يدخل ضمن الـ features**.

**السبب:** أعمدة الهوية تعمل كـ *shortcut* قوي للموديل: بدل أن يتعلم سلوك الشبكة، يحفظ أن "المنفذ كذا = هجوم كذا" في هذه الالتقاطات تحديداً. هذا يعطي دقة مرتفعة مضلِّلة لا تعمّم خارج هذه البيانات (مصدر معروف للـ leakage في أبحاث NIDS).

**لكننا لا نرميه:** نحفظه في **ملف metadata منفصل** مربوط بـ `flow_uid`، لأن الداشبورد وسياسة الترتيب Context-aware (مثل *asset criticality*) قد تحتاج منه معلومات للعرض.

**قاعدة صارمة في المشروع:** ملف الـ metadata **لا يحتوي الـ Label** ولا يُستخدم كمدخل للموديل؛ والـ Labels لا تدخل أبداً في الـ ranking، فقط في التقييم.

**Cell 15**

```python
present_meta = [c for c in METADATA_CANDIDATES if c in df.columns]
print("أعمدة الـ metadata الموجودة في هذه النسخة:", present_meta)

meta = df[["flow_uid", "session", "day", "source_file", "source_row"] + present_meta].copy()
df = df.drop(columns=present_meta + ["source_file", "source_row"])

NON_FEATURE = set(ID_COLS + [LABEL_COL])
FEATURE_COLUMNS = [c for c in df.columns if c not in NON_FEATURE]
print(f"عدد الـ features بعد الفصل: {len(FEATURE_COLUMNS)} (المتوقع لهذه النسخة: 76 = 79 عموداً − Label − العمود المكرر − Destination Port)")
if len(FEATURE_COLUMNS) != 76:
    print("⚠ العدد يختلف عن المتوقع؛ راجِع القائمة أدناه قبل المتابعة.")
snapshot("S1", "بعد فصل الـ metadata وحذف العمود المكرر (بدون حذف صفوف)", df)

# التحقق أن كل الـ features رقمية
non_numeric = [c for c in FEATURE_COLUMNS if not pd.api.types.is_numeric_dtype(df[c])]
if non_numeric:
    print("⚠ أعمدة غير رقمية سيتم تحويلها (والقيم غير القابلة للتحويل تصبح NaN وتُعالَج في الخطوة 6):", non_numeric)
    for c in non_numeric:
        before_na = int(df[c].isna().sum())
        df[c] = pd.to_numeric(df[c], errors="coerce")
        print(f"  {c}: NaN جديدة بعد التحويل = {int(df[c].isna().sum()) - before_na}")
else:
    print("✔ كل الـ features رقمية.")
```

```text
أعمدة الـ metadata الموجودة في هذه النسخة: ['Destination Port']
عدد الـ features بعد الفصل: 76 (المتوقع لهذه النسخة: 76 = 79 عموداً − Label − العمود المكرر − Destination Port)
✔ كل الـ features رقمية.
```

## الخطوة 6 — القيم المفقودة (NaN) واللانهائية (inf)

**الخطوة الأولى — تحليل قبل أي حذف:**

- أي أعمدة فيها NaN أو inf؟ وكم عددها؟
- في أي فئات تقع الصفوف المتأثرة؟ (مهم حتى لا نحذف فئة نادرة دون أن ننتبه)
- هل هناك نمط واضح (مثل `Flow Duration = 0`)؟

**التفسير المتوقع:** عمودا `Flow Bytes/s` و`Flow Packets/s` يُحسبان بالقسمة على مدة الـ flow، فإذا كانت المدة صفراً تنتج قيمة **غير معرَّفة** (NaN عند 0/0، وinf عند n/0). أي أنها **ليست قياسات حقيقية** بل نتيجة قسمة على صفر. سنتحقق من هذا الفرض ولا نفترضه.

**القرار المتّبع:** حذف الصفوف التي تحتوي أي قيمة غير منتهية (NaN أو ±inf)، لأنها حوالي 0.1% من البيانات ولا قيمة معرَّفة لهذين الـ feature فيها. **نسجّل عدد المحذوف لكل فئة** للتأكد أنه لا يمسّ الفئات النادرة.

> **بديل مقبول** (لم نختره): إبقاء الصفوف واستبدال القيمة بـ 0 مع عمود مؤشر. تركناه لأنه يضيف feature اصطناعياً ويحتاج قراراً داخل الـ pipeline على بيانات التدريب فقط.

**Cell 17**

```python
rows_nonfinite_cols, bad_any = [], np.zeros(len(df), dtype=bool)
for c in FEATURE_COLUMNS:
    a = df[c].to_numpy()
    if a.dtype.kind == "f":
        n_nan, n_inf = int(np.isnan(a).sum()), int(np.isinf(a).sum())
    else:
        n_nan = n_inf = 0
    if n_nan or n_inf:
        rows_nonfinite_cols.append({"column": c, "NaN": n_nan, "+/-inf": n_inf})
    bad_any |= ~np.isfinite(a)

nonfinite_cols_df = pd.DataFrame(rows_nonfinite_cols)
print("الأعمدة التي فيها قيم غير منتهية:")
display(nonfinite_cols_df if len(nonfinite_cols_df) else "لا يوجد")

bad_by_label = df.loc[bad_any, LABEL_COL].value_counts().rename("rows_with_NaN_or_inf")
bad_by_label_df = pd.concat([bad_by_label, raw_class_counts], axis=1).fillna(0)
bad_by_label_df["rows_with_NaN_or_inf"] = bad_by_label_df["rows_with_NaN_or_inf"].astype(int)
bad_by_label_df["affected_pct_of_class"] = bad_by_label_df["rows_with_NaN_or_inf"] / bad_by_label_df["raw_count"] * 100
display(bad_by_label_df.sort_values("rows_with_NaN_or_inf", ascending=False))

n_bad = int(bad_any.sum())
if n_bad:
    zero_dur_share = float((df.loc[bad_any, "Flow Duration"] == 0).mean() * 100)
    print(f"\nالصفوف المتأثرة: {n_bad:,} ({n_bad / len(df) * 100:.3f}% من الداتا)")
    print(f"نسبة الصفوف المتأثرة التي فيها Flow Duration = 0: {zero_dur_share:.2f}%")
    print("→ إذا كانت النسبة 100% فالفرضية (قسمة على صفر) مؤكَّدة." if zero_dur_share == 100
          else "→ ⚠ الفرضية غير مؤكدة بالكامل؛ راجِع الصفوف المتأثرة يدوياً.")
```

```text
الأعمدة التي فيها قيم غير منتهية:
```

```text
column   NaN  +/-inf
0    Flow Bytes/s  1358    1509
1  Flow Packets/s     0    2867
```

```text
rows_with_NaN_or_inf  raw_count  affected_pct_of_class
Label                                                                             
Benign                                      1777    2273097                  0.078
DoS Hulk                                     949     231073                  0.411
PortScan                                     126     158930                  0.079
Bot                                           10       1966                  0.509
FTP-Patator                                    3       7938                  0.038
DDoS                                           2     128027                  0.002
DoS GoldenEye                                  0      10293                  0.000
SSH-Patator                                    0       5897                  0.000
DoS slowloris                                  0       5796                  0.000
DoS Slowhttptest                               0       5499                  0.000
Web Attack - Brute Force                       0       1507                  0.000
Web Attack - XSS                               0        652                  0.000
Infiltration                                   0         36                  0.000
Web Attack - Sql Injection                     0         21                  0.000
Heartbleed                                     0         11                  0.000
```

```text
الصفوف المتأثرة: 2,867 (0.101% من الداتا)
نسبة الصفوف المتأثرة التي فيها Flow Duration = 0: 100.00%
→ إذا كانت النسبة 100% فالفرضية (قسمة على صفر) مؤكَّدة.
```

**Cell 18**

```python
# الشكل 3: الصفوف ذات NaN/inf حسب العمود وحسب الفئة
fig, axes = plt.subplots(1, 2, figsize=(13, 4.2))
if len(nonfinite_cols_df):
    t = nonfinite_cols_df.set_index("column")
    t.plot(kind="bar", stacked=True, ax=axes[0], color=["#F59E0B", COLOR_ATTACK], rot=0)
axes[0].set_title("Fig 3a — Non-finite values per column")
axes[0].set_ylabel("count")
if n_bad:
    s = bad_by_label_df["rows_with_NaN_or_inf"].sort_values()
    s = s[s > 0]
    axes[1].barh(s.index, s.values, color=[COLOR_BENIGN if i == "Benign" else COLOR_ATTACK for i in s.index])
    for i, v in enumerate(s.values):
        axes[1].text(v, i, f" {v:,}", va="center", fontsize=8)
axes[1].set_title("Fig 3b — Rows with NaN/inf per class")
axes[1].set_xlabel("rows")
plt.tight_layout()
show_fig(fig, "fig03_nonfinite_values")
```

**Cell 19**

```python
df = drop_rows(df, bad_any, reason="NaN_or_inf", step="S2",
               desc="حذف الصفوف التي فيها NaN أو inf")
print(f"✔ تم حذف {n_bad:,} صف. المتبقي: {len(df):,}")
del bad_any
_ = gc.collect()
```

```text
✔ تم حذف 2,867 صف. المتبقي: 2,827,876
```

## الخطوة 7 — الصفوف المكررة (على مستوى كل الأيام)

**لماذا المكررات خطيرة؟** لو وُجد نفس الـ flow في مجموعة التدريب والاختبار فالموديل يُختبر على شيء رآه، فتظهر دقة أعلى من الواقع (Data Leakage). ولو وُجد في التدريب فقط فهو يضخّم وزن حالات معيّنة.

**كيف نعرّف "المكرر"؟**
صفان لهما **نفس قيم كل الـ features ونفس الـ Label**. ويُحسب ذلك **بعد** فصل `Destination Port` (لأن صفين يختلفان في المنفذ فقط يصبحان متطابقين من وجهة نظر الموديل).

**ثلاثة قرارات مهمة:**

1. **على مستوى الداتا كاملة** وليس ملفاً بملف، لأن نفس الـ flow قد يتكرر بين يومين.
2. **نبقي أول نسخة زمنياً** (الدمج مرتَّب من الاثنين إلى الجمعة).
3. **الحذف يتم قبل تصغير الأنواع** (الخطوة 10)، لأن تحويل float64 إلى float32 قد يخلق مكررات مصطنعة.

ثم نعرض: كم مكرراً في كل جلسة وفي كل فئة، وكم منها **عبر جلسات/أيام مختلفة** (وهي الأخطر).

**Cell 21**

```python
SUBSET_EXACT = FEATURE_COLUMNS + [LABEL_COL]
t0 = time.time()
dup_mask = df.duplicated(subset=SUBSET_EXACT, keep="first").to_numpy()
n_dup = int(dup_mask.sum())
print(f"مكررات مطابقة (features + Label): {n_dup:,} ({n_dup/len(df)*100:.2f}%) | {time.time()-t0:.0f}s")

# إحصاء المكررات عبر الجلسات/الأيام: نفحص فقط الصفوف التي تنتمي لمجموعات مكررة
in_dup_group = df.duplicated(subset=SUBSET_EXACT, keep=False).to_numpy()
sub = df.loc[in_dup_group, ["session", "day"] + SUBSET_EXACT]
key = pd.util.hash_pandas_object(sub[SUBSET_EXACT], index=False).to_numpy()
sess_str, day_str = sub["session"].astype(str).to_numpy(), sub["day"].astype(str).to_numpy()
first_sess = pd.Series(sess_str).groupby(key).transform("first").to_numpy()
first_day = pd.Series(day_str).groupby(key).transform("first").to_numpy()
dup_in_sub = dup_mask[in_dup_group]
cross_session = int((dup_in_sub & (sess_str != first_sess)).sum())
cross_day = int((dup_in_sub & (day_str != first_day)).sum())
n_groups = len(np.unique(key))
consistent = (len(sub) - n_groups) == n_dup
print(f"مكررات تقع في جلسة مختلفة عن النسخة الأولى: {cross_session:,}")
print(f"مكررات تقع في يوم مختلف عن النسخة الأولى:   {cross_day:,}")
print("فحص اتساق الـ hash:", "✔ متسق" if consistent else "⚠ غير متسق (تصادم hash نادر؛ لا يؤثر على الحذف نفسه)")
del sub, key, sess_str, day_str, first_sess, first_day, in_dup_group
_ = gc.collect()

dup_by_session = (df.loc[dup_mask, "session"].astype(str).value_counts()
                    .reindex(SESSION_ORDER).fillna(0).astype(int).rename("duplicates"))
sess_rows = df["session"].astype(str).value_counts().reindex(SESSION_ORDER)
dup_session_df = pd.concat([sess_rows.rename("rows_before"), dup_by_session], axis=1)
dup_session_df["duplicates_pct"] = dup_session_df["duplicates"] / dup_session_df["rows_before"] * 100
display(dup_session_df)

dup_by_label = df.loc[dup_mask, LABEL_COL].value_counts().rename("duplicates")
cls_now = df[LABEL_COL].value_counts().rename("rows_before")
dup_label_df = pd.concat([cls_now, dup_by_label], axis=1).fillna(0)
dup_label_df["duplicates"] = dup_label_df["duplicates"].astype(int)
dup_label_df["duplicates_pct"] = dup_label_df["duplicates"] / dup_label_df["rows_before"] * 100
dup_label_df["rows_after_dedup"] = dup_label_df["rows_before"] - dup_label_df["duplicates"]
display(dup_label_df.sort_values("duplicates_pct", ascending=False))
```

```text
مكررات مطابقة (features + Label): 594,712 (21.03%) | 13s
مكررات تقع في جلسة مختلفة عن النسخة الأولى: 155,617
مكررات تقع في يوم مختلف عن النسخة الأولى:   151,483
فحص اتساق الـ hash: ✔ متسق
```

```text
rows_before  duplicates  duplicates_pct
session                                         
MON           529481       70650          13.343
TUE           445645       56351          12.645
WED           691406      118147          17.088
THU_AM        170231       27202          15.979
THU_PM        288395       97435          33.785
FRI_AM        190911       32078          16.803
FRI_PS        286096      180277          63.013
FRI_DD        225711       12572           5.570
```

```text
rows_before  duplicates  duplicates_pct  rows_after_dedup
Label                                                                                
PortScan                         158804      156848          98.768              1956
SSH-Patator                        5897        2678          45.413              3219
Bot                                1956         519          26.534              1437
FTP-Patator                        7935        2004          25.255              5931
DoS Hulk                         230124       57278          24.890            172846
Benign                          2271320      374648          16.495           1896672
DoS slowloris                      5796         411           7.091              5385
DoS Slowhttptest                   5499         271           4.928              5228
Web Attack - Brute Force           1507          37           2.455              1470
DoS GoldenEye                     10293           7           0.068             10286
DDoS                             128025          11           0.009            128014
Web Attack - XSS                    652           0           0.000               652
Infiltration                         36           0           0.000                36
Web Attack - Sql Injection           21           0           0.000                21
Heartbleed                           11           0           0.000                11
```

**Cell 22**

```python
# الشكل 4: المكررات حسب الجلسة وحسب الفئة
fig, axes = plt.subplots(1, 2, figsize=(13, 4.4))
axes[0].bar(dup_session_df.index, dup_session_df["duplicates_pct"], color=COLOR_NEUTRAL)
axes[0].set_title("Fig 4a — Exact duplicates per session (% of session rows)")
axes[0].set_ylabel("%")
axes[0].tick_params(axis="x", rotation=30)
s = dup_label_df["duplicates_pct"].sort_values()
axes[1].barh(s.index, s.values, color=[COLOR_BENIGN if i == "Benign" else COLOR_ATTACK for i in s.index])
axes[1].set_title("Fig 4b — Exact duplicates per class (% of class rows)")
axes[1].set_xlabel("%")
plt.tight_layout()
show_fig(fig, "fig04_duplicates")
```

**Cell 23**

```python
df = drop_rows(df, dup_mask, reason="exact_duplicate", step="S3",
               desc="حذف المكررات المطابقة (features + Label) مع إبقاء أول نسخة زمنياً")
print(f"✔ تم حذف {n_dup:,} صف مكرر. المتبقي: {len(df):,}")
del dup_mask
_ = gc.collect()
```

```text
✔ تم حذف 594,712 صف مكرر. المتبقي: 2,233,164
```

## الخطوة 8 — الصفوف المتناقضة في الـ Label (Conflicting Labels)

**الحالة:** بعد حذف المكررات المطابقة، قد يبقى صفّان لهما **نفس قيم الـ features تماماً لكن Label مختلف** (مثلاً مرة `Benign` ومرة `DoS Hulk`).

**لماذا هذا مشكلة؟** لا يمكن لأي موديل أن يصيب الاثنين معاً، وأي نتيجة تعتمد على أيٍّ منهما اعتباطية. وجودها في التدريب يعطي إشارة متناقضة، وفي الاختبار يضيف خطأً لا يمكن تفاديه.

**القرار:** نحذف **كل** الصفوف في مجموعات التناقض (لا نختار أحدها)، لأننا لا نملك دليلاً على أي Label هو الصحيح. نعرض أولاً أي الفئات تتعارض مع بعضها، ثم نحذف ونسجّل.

**Cell 25**

```python
conf_mask = df.duplicated(subset=FEATURE_COLUMNS, keep=False).to_numpy()
n_conf = int(conf_mask.sum())
print(f"صفوف في مجموعات متناقضة: {n_conf:,} ({n_conf/len(df)*100:.4f}% من الداتا)")

if n_conf:
    csub = df.loc[conf_mask, [LABEL_COL] + FEATURE_COLUMNS]
    ckey = pd.util.hash_pandas_object(csub[FEATURE_COLUMNS], index=False).to_numpy()
    combos = (pd.Series(csub[LABEL_COL].to_numpy()).groupby(ckey)
                .agg(lambda s: " | ".join(sorted(set(s)))))
    combo_df = combos.value_counts().rename_axis("conflicting_labels").reset_index(name="groups")
    display(combo_df)
    conf_by_label = df.loc[conf_mask, LABEL_COL].value_counts().rename("rows_in_conflict")
    display(conf_by_label.to_frame())
    del csub, ckey, combos
else:
    combo_df, conf_by_label = pd.DataFrame(), pd.Series(dtype=int)
    print("لا توجد تناقضات.")

df = drop_rows(df, conf_mask, reason="conflicting_label", step="S4",
               desc="حذف الصفوف ذات الـ features المتطابقة والـ Labels المختلفة")
print(f"✔ تم حذف {n_conf:,} صف. المتبقي: {len(df):,}")
del conf_mask
_ = gc.collect()
```

```text
صفوف في مجموعات متناقضة: 540 (0.0242% من الداتا)
```

```text
conflicting_labels  groups
0       Benign | DoS Hulk     134
1       Benign | PortScan     106
2            Benign | Bot      25
3           Benign | DDoS       3
4  Benign | DoS slowloris       2
```

```text
rows_in_conflict
Label                          
Benign                      270
DoS Hulk                    134
PortScan                    106
Bot                          25
DDoS                          3
DoS slowloris                 2
```

```text
✔ تم حذف 540 صف. المتبقي: 2,232,624
```

## الخطوة 9 — تدقيق ما تبقّى (تقرير فقط، بدون تعديل)

**أ) القيم السالبة:** بعض الـ features قد تحتوي قيماً سالبة. قد يكون ذلك له معنى (مثل `-1` كقيمة تعني "غير متاح") أو أثراً لطريقة حساب CICFlowMeter. **لا نعدّل شيئاً هنا** لأن أي تعديل يحتاج مبرراً موثقاً؛ نكتفي بالإبلاغ حتى تُذكر في حدود البحث.

**ب) الأعمدة الثابتة:** عمود له قيمة واحدة في كل الداتا لا يحمل أي معلومة تمييزية. نسجّلها فقط، والحذف الفعلي يتم لاحقاً داخل الـ pipeline (VarianceThreshold على التدريب) كي يبقى قرار اختيار الـ features خاضعاً للقاعدة "التدريب فقط".

**Cell 27**

```python
neg_rows = []
for c in FEATURE_COLUMNS:
    a = df[c].to_numpy()
    n_neg = int((a < 0).sum())
    if n_neg:
        neg_rows.append({"column": c, "negative_values": n_neg,
                         "pct_of_rows": n_neg / len(df) * 100, "min_value": float(a.min())})
neg_df = pd.DataFrame(neg_rows).sort_values("negative_values", ascending=False).reset_index(drop=True)
print("أعمدة فيها قيم سالبة (لم يتم تعديلها):")
display(neg_df if len(neg_df) else "لا يوجد")

nun = df[FEATURE_COLUMNS].nunique()
constant_cols = nun[nun == 1].index.tolist()
print(f"\nالأعمدة الثابتة في كل الداتا ({len(constant_cols)}):", constant_cols)
```

```text
أعمدة فيها قيم سالبة (لم يتم تعديلها):
```

```text
column  negative_values  pct_of_rows           min_value
0   Init_Win_bytes_backward          1121688       50.241              -1.000
1    Init_Win_bytes_forward           909998       40.759              -1.000
2              Flow IAT Min             2801        0.125             -14.000
3             Flow Duration               82        0.004             -13.000
4            Flow Packets/s               82        0.004      -2,000,000.000
5             Flow IAT Mean               82        0.004             -13.000
6              Flow IAT Max               82        0.004             -13.000
7              Flow Bytes/s               53        0.002    -261,000,000.000
8      min_seg_size_forward               35        0.002    -536,870,661.000
9         Fwd Header Length               35        0.002 -32,212,234,632.000
10        Bwd Header Length               22        0.001  -1,073,741,320.000
11              Fwd IAT Min               17        0.001             -12.000
```

```text
الأعمدة الثابتة في كل الداتا (8): ['Bwd PSH Flags', 'Bwd URG Flags', 'Fwd Avg Bytes/Bulk', 'Fwd Avg Packets/Bulk', 'Fwd Avg Bulk Rate', 'Bwd Avg Bytes/Bulk', 'Bwd Avg Packets/Bulk', 'Bwd Avg Bulk Rate']
```

**Cell 28**

```python
# الشكل 5: أكثر الأعمدة التي فيها قيم سالبة
fig, ax = plt.subplots(figsize=(9, 4.2))
if len(neg_df):
    top = neg_df.head(12).iloc[::-1]
    ax.barh(top["column"], top["negative_values"], color="#F59E0B")
    ax.set_xscale("log")
    for i, v in enumerate(top["negative_values"]):
        ax.text(v, i, f" {v:,}", va="center", fontsize=8)
ax.set_title("Fig 5 — Features containing negative values (not modified)")
ax.set_xlabel("rows (log)")
plt.tight_layout()
show_fig(fig, "fig05_negative_values")
```

## الخطوة 10 — تصغير الأنواع بدون فقدان دقة

**الهدف:** تقليل الذاكرة وحجم الملف المحفوظ.

**ما نفعله وما لا نفعله:**

- **الأعمدة الصحيحة (int):** نصغّرها إلى أصغر نوع صحيح يتّسع للقيم (بدون أي فقدان)، ونتحقق من تطابق القيم بعد التحويل.
- **الأعمدة العشرية (float64):** **نتركها كما هي** حتى لا نفقد دقة، لأن تحويلها إلى float32 يغيّر القيم قليلاً وقد يؤثر على التكرار وعلى SHAP.

**Cell 30**

```python
mem_before = df.memory_usage(deep=True).sum() / 1024**2
converted = 0
for c in FEATURE_COLUMNS:
    if pd.api.types.is_integer_dtype(df[c]):
        small = pd.to_numeric(df[c], downcast="integer")
        if not (small.astype("int64").to_numpy() == df[c].astype("int64").to_numpy()).all():
            raise ValueError(f"فقدان دقة غير متوقع في العمود {c}")
        if small.dtype != df[c].dtype:
            df[c] = small
            converted += 1
mem_after = df.memory_usage(deep=True).sum() / 1024**2
print(f"أعمدة تم تصغيرها: {converted} | الذاكرة: {mem_before:,.0f} MB → {mem_after:,.0f} MB")
dtype_counts = df[FEATURE_COLUMNS].dtypes.astype(str).value_counts()
display(dtype_counts.to_frame("columns"))

# بناء الهدف الثنائي
df[TARGET_COL] = (df[LABEL_COL] != "Benign").astype("int8")
snapshot("S5", "النسخة النهائية بعد تصغير الأنواع وبناء الهدف الثنائي", df)

# ترتيب الأعمدة النهائي
df = df[ID_COLS + FEATURE_COLUMNS + [LABEL_COL, TARGET_COL]]
```

```text
أعمدة تم تصغيرها: 51 | الذاكرة: 1,546 MB → 967 MB
```

```text
columns
int32         26
float64       24
int8          18
int16          7
int64          1
```

## الخطوة 11 — الفحوصات النهائية (Validation Checks)

قبل الحفظ نتحقق آلياً من الشروط التي يتطلبها المقترح. **إن فشل أي فحص يتوقف الدفتر ولا يُحفظ شيء.**

| الفحص | لماذا |
|---|---|
| لا NaN ولا inf في الـ features | الموديلات لا تقبلها |
| لا صفوف مكررة (features + Label) | منع تسرّب التكرار |
| لا features متطابقة بـ Labels مختلفة | منع التناقض |
| `flow_uid` فريد | تتبّع كل تنبيه إلى صفه الأصلي |
| `Destination Port` وأعمدة الهوية غير موجودة في الـ features | منع الـ shortcut |
| `Label` و`is_malicious` ليسا ضمن الـ features | منع تسرّب الهدف |
| كل الـ features رقمية |  |
| `is_malicious` متسق مع `Label` |  |
| الترتيب الزمني محفوظ | يضمن أن "أول نسخة" فعلاً الأقدم |
| metadata تطابق الداتا الرئيسية |  |

**Cell 32**

```python
meta = meta[meta["flow_uid"].isin(df["flow_uid"])].reset_index(drop=True)
meta = meta.set_index("flow_uid").loc[df["flow_uid"]].reset_index()      # نفس ترتيب الداتا الرئيسية

sess_rank = df["session"].astype(str).map({c: i for i, c in enumerate(SESSION_ORDER)}).to_numpy()
feat_arrays = [df[c].to_numpy() for c in FEATURE_COLUMNS]

checks = [
    ("لا NaN في الـ features", int(df[FEATURE_COLUMNS].isna().sum().sum()) == 0),
    ("لا inf في الـ features", all(np.isfinite(a).all() for a in feat_arrays)),
    ("لا مكررات (features + Label)", int(df.duplicated(subset=FEATURE_COLUMNS + [LABEL_COL]).sum()) == 0),
    ("لا تناقض Labels (features فريدة)", int(df.duplicated(subset=FEATURE_COLUMNS).sum()) == 0),
    ("flow_uid فريد", bool(df["flow_uid"].is_unique)),
    ("لا أعمدة هوية/metadata بين الـ features", not (set(FEATURE_COLUMNS) & set(METADATA_CANDIDATES + [REDUNDANT_COL]))),
    ("Label و is_malicious خارج الـ features", LABEL_COL not in FEATURE_COLUMNS and TARGET_COL not in FEATURE_COLUMNS),
    ("كل الـ features رقمية", all(pd.api.types.is_numeric_dtype(df[c]) for c in FEATURE_COLUMNS)),
    ("is_malicious متسق مع Label", bool(((df[LABEL_COL] != "Benign").astype(int) == df[TARGET_COL]).all())),
    ("الترتيب الزمني للجلسات محفوظ", bool((np.diff(sess_rank) >= 0).all())),
    ("metadata تطابق الداتا الرئيسية (العدد والترتيب)", len(meta) == len(df) and bool((meta["flow_uid"].to_numpy() == df["flow_uid"].to_numpy()).all())),
    ("metadata لا تحتوي Label", LABEL_COL not in meta.columns and TARGET_COL not in meta.columns),
    ("كل جلسة ممثَّلة بصف واحد على الأقل", set(df["session"].astype(str)) == set(SESSION_ORDER)),
    ("وجود فئة Benign وفئة هجوم واحدة على الأقل", 0 < df[TARGET_COL].mean() < 1),
]
checks_df = pd.DataFrame(checks, columns=["check", "passed"])
checks_df["result"] = checks_df["passed"].map({True: "✅ نجح", False: "❌ فشل"})
display(checks_df[["check", "result"]])
if not checks_df["passed"].all():
    raise AssertionError("فشل فحص واحد أو أكثر — لن يتم الحفظ. راجِع الجدول أعلاه.")
print("✔ كل الفحوصات نجحت.")
del feat_arrays
_ = gc.collect()
```

```text
check result
0                            لا NaN في الـ features  ✅ نجح
1                            لا inf في الـ features  ✅ نجح
2                      لا مكررات (features + Label)  ✅ نجح
3                  لا تناقض Labels (features فريدة)  ✅ نجح
4                                     flow_uid فريد  ✅ نجح
5           لا أعمدة هوية/metadata بين الـ features  ✅ نجح
6            Label و is_malicious خارج الـ features  ✅ نجح
7                             كل الـ features رقمية  ✅ نجح
8                        is_malicious متسق مع Label  ✅ نجح
9                      الترتيب الزمني للجلسات محفوظ  ✅ نجح
10  metadata تطابق الداتا الرئيسية (العدد والترتيب)  ✅ نجح
11                          metadata لا تحتوي Label  ✅ نجح
12               كل جلسة ممثَّلة بصف واحد على الأقل  ✅ نجح
13        وجود فئة Benign وفئة هجوم واحدة على الأقل  ✅ نجح
```

```text
✔ كل الفحوصات نجحت.
```

## الخطوة 12 — الحفظ والتحقق من الملفات المحفوظة

**الملفات التي تُكتب في `/kaggle/working` (تظهر في تبويب Output):**

| الملف | المحتوى |
|---|---|
| `cicids2017_clean.parquet` | **الداتا النظيفة**: `flow_uid, session, day` + الـ features + `Label` + `is_malicious` |
| `cicids2017_metadata.parquet` | بيانات الهوية (مثل `Destination Port`) مربوطة بـ `flow_uid` — **بدون Labels** |
| `feature_columns.json` | قائمة الـ features بالترتيب (المرجع الوحيد لما يدخل الموديل) |
| `cleaning_log.csv` | عدد الصفوف بعد كل خطوة |
| `removed_rows_by_session_and_class.csv` | كل صف محذوف: الخطوة × الجلسة × الفئة |
| `class_counts_before_after.csv` | عدد كل فئة قبل/بعد |
| `class_counts_by_session.csv` | عدد كل فئة في كل جلسة (أساس تصميم التقسيم) |
| `cleaned_preview_sample.csv` | عيّنة صغيرة (≤200 لكل فئة) **لمعاينتها من واجهة Kaggle بدون كود** |
| `cleaning_report.json` | الإعدادات والإصدارات والأعداد النهائية وبصمة الملف (SHA-256) |
| `figures/*.png` | كل الأشكال البيانية |

بعد الحفظ **نعيد قراءة الملف من القرص ونقارنه بالنسخة في الذاكرة** للتأكد أن ما حُفظ هو ما نراه تماماً.

**Cell 34**

```python
CLEAN_PATH = OUTPUT_DIR / "cicids2017_clean.parquet"
META_PATH = OUTPUT_DIR / "cicids2017_metadata.parquet"

df.to_parquet(CLEAN_PATH, index=False, compression="snappy")
meta.to_parquet(META_PATH, index=False, compression="snappy")
with open(OUTPUT_DIR / "feature_columns.json", "w", encoding="utf-8") as f:
    json.dump({"n_features": len(FEATURE_COLUMNS), "features": FEATURE_COLUMNS,
               "target": TARGET_COL, "label": LABEL_COL, "id_columns": ID_COLS,
               "constant_features_in_all_data": constant_cols}, f, ensure_ascii=False, indent=2)

# جداول
log_df = pd.DataFrame(step_log)
removal_df = (pd.concat(removal_records, ignore_index=True) if removal_records
              else pd.DataFrame(columns=["session", LABEL_COL, "rows", "reason"]))
final_class_counts = df[LABEL_COL].value_counts().rename("clean_count")
class_ba = pd.concat([raw_class_counts, final_class_counts], axis=1).fillna(0).astype(int)
class_ba["removed"] = class_ba["raw_count"] - class_ba["clean_count"]
class_ba["retained_pct"] = class_ba["clean_count"] / class_ba["raw_count"] * 100
class_ba = class_ba.sort_values("raw_count", ascending=False)
class_by_session = (df.groupby([df["session"].astype(str), LABEL_COL]).size()
                      .unstack(fill_value=0).reindex(SESSION_ORDER))

log_df.to_csv(OUTPUT_DIR / "cleaning_log.csv", index=False)
removal_df.to_csv(OUTPUT_DIR / "removed_rows_by_session_and_class.csv", index=False)
class_ba.to_csv(OUTPUT_DIR / "class_counts_before_after.csv")
class_by_session.to_csv(OUTPUT_DIR / "class_counts_by_session.csv")

parts = [g.sample(n=min(len(g), SAMPLE_PER_CLASS), random_state=RANDOM_SEED)
         for _, g in df.groupby(LABEL_COL, sort=True)]
preview = pd.concat(parts).sort_values("flow_uid").reset_index(drop=True)
preview.to_csv(OUTPUT_DIR / "cleaned_preview_sample.csv", index=False)

# بصمة الملف
sha = hashlib.sha256()
with open(CLEAN_PATH, "rb") as f:
    for chunk in iter(lambda: f.read(1024 * 1024), b""):
        sha.update(chunk)

report = {
    "project": "AI-SOC Guardian",
    "dataset": "CIC-IDS2017 (8 CSV files)",
    "started_utc": START_TIME.isoformat(timespec="seconds"),
    "finished_utc": datetime.now(timezone.utc).isoformat(timespec="seconds"),
    "versions": versions,
    "config": {"random_seed": RANDOM_SEED, "metadata_separated": present_meta,
               "nan_inf_strategy": "drop rows", "duplicate_definition": "all features + Label, keep first (chronological)",
               "conflict_strategy": "drop all rows of conflicting groups",
               "float_downcast": False},
    "counts": {"raw_rows": int(RAW_ROWS), "clean_rows": int(len(df)),
               "n_features": len(FEATURE_COLUMNS),
               "benign": int((df[TARGET_COL] == 0).sum()), "malicious": int((df[TARGET_COL] == 1).sum()),
               "duplicates_removed": int(n_dup), "duplicates_cross_session": cross_session,
               "duplicates_cross_day": cross_day, "nan_inf_rows_removed": int(n_bad),
               "conflicting_rows_removed": int(n_conf)},
    "constant_features": constant_cols,
    "clean_file": {"name": CLEAN_PATH.name, "sha256": sha.hexdigest(),
                   "size_MB": round(CLEAN_PATH.stat().st_size / 1024**2, 2)},
    "validation_checks_all_passed": bool(checks_df["passed"].all()),
}
with open(OUTPUT_DIR / "cleaning_report.json", "w", encoding="utf-8") as f:
    json.dump(report, f, ensure_ascii=False, indent=2)
print("تمت كتابة الملفات.")
```

```text
تمت كتابة الملفات.
```

**Cell 35**

```python
# إعادة القراءة من القرص ومقارنتها بالنسخة في الذاكرة
reloaded = pd.read_parquet(CLEAN_PATH)
reloaded_meta = pd.read_parquet(META_PATH)
assert reloaded.shape == df.shape, "اختلاف في الأبعاد بعد إعادة القراءة"
assert list(reloaded.columns) == list(df.columns), "اختلاف في الأعمدة"
for c in df.columns:
    a, b = df[c], reloaded[c]
    if c in ("session", "day"):
        ok = (a.astype(str).to_numpy() == b.astype(str).to_numpy()).all()
    elif pd.api.types.is_float_dtype(a):
        ok = np.array_equal(a.to_numpy(), b.to_numpy(), equal_nan=True)
    else:
        ok = (a.to_numpy() == b.to_numpy()).all()
    assert ok, f"اختلاف في القيم في العمود {c}"
assert reloaded_meta.shape[0] == df.shape[0]
print(f"✔ الملف المحفوظ مطابق تماماً للنسخة في الذاكرة: {reloaded.shape[0]:,} صف × {reloaded.shape[1]} عمود")
del reloaded, reloaded_meta
_ = gc.collect()
```

```text
✔ الملف المحفوظ مطابق تماماً للنسخة في الذاكرة: 2,232,624 صف × 81 عمود
```

## الخطوة 13 — الملخص النهائي

تعرض هذه الخطوة أثر كل مرحلة تنظيف، وأعداد Benign/Malicious، وتوزيع الفئات حسب الجلسة.

**Cell 37**

```python
# جدول 1: قمع التنظيف
display(log_df)

fig, ax = plt.subplots(figsize=(9.5, 4.2))
ax.bar(log_df["step"], log_df["rows"], color=COLOR_NEUTRAL)
for i, (v, r) in enumerate(zip(log_df["rows"], log_df["removed"])):
    ax.text(i, v, f"{v:,}" + (f"\n(-{r:,})" if r else ""), ha="center", va="bottom", fontsize=8)
ax.set_ylim(0, log_df["rows"].max() * 1.18)
ax.set_title("Fig 6 — Rows remaining after each cleaning step")
ax.set_ylabel("rows")
plt.tight_layout()
show_fig(fig, "fig06_cleaning_funnel")
```

```text
step                                        description     rows  removed   benign  malicious
0   S0  بعد القراءة والدمج وتوحيد الـ Labels (قبل أي حذف)  2830743        0  2273097     557646
1   S1  بعد فصل الـ metadata وحذف العمود المكرر (بدون ...  2830743        0  2273097     557646
2   S2                    حذف الصفوف التي فيها NaN أو inf  2827876     2867  2271320     556556
3   S3  حذف المكررات المطابقة (features + Label) مع إب...  2233164   594712  1896672     336492
4   S4  حذف الصفوف ذات الـ features المتطابقة والـ Lab...  2232624      540  1896402     336222
5   S5  النسخة النهائية بعد تصغير الأنواع وبناء الهدف ...  2232624        0  1896402     336222
```

**Cell 38**

```python
# الشكل 7: المحذوف حسب الجلسة وسبب الحذف
if len(removal_df):
    piv = (removal_df.groupby(["session", "reason"])["rows"].sum().unstack(fill_value=0)
                     .reindex(SESSION_ORDER).fillna(0))
    fig, ax = plt.subplots(figsize=(10, 4.4))
    piv.plot(kind="bar", stacked=True, ax=ax, color=["#F59E0B", COLOR_ATTACK, COLOR_NEUTRAL, "#94A3B8"][:piv.shape[1]], rot=30)
    ax.set_title("Fig 7 — Removed rows per session and reason")
    ax.set_ylabel("rows")
    plt.tight_layout()
    show_fig(fig, "fig07_removed_by_session_reason")
    display(piv.astype(int))
```

```text
reason   NaN_or_inf  conflicting_label  exact_duplicate
session                                                
MON             437                  5            70650
TUE             264                 31            56351
WED            1297                183           118147
THU_AM          135                 10            27202
THU_PM          207                154            97435
FRI_AM          122                 36            32078
FRI_PS          371                115           180277
FRI_DD           34                  6            12572
```

**Cell 39**

```python
# الشكل 8: الفئات قبل/بعد + نسبة الاحتفاظ
cb = class_ba.sort_values("raw_count")
fig, axes = plt.subplots(1, 2, figsize=(13, 4.8))
y = np.arange(len(cb))
axes[0].barh(y + 0.2, cb["raw_count"], height=0.4, label="raw", color="#94A3B8")
axes[0].barh(y - 0.2, cb["clean_count"], height=0.4, label="clean", color=COLOR_NEUTRAL)
axes[0].set_yticks(y)
axes[0].set_yticklabels(cb.index)
axes[0].set_xscale("log")
axes[0].set_title("Fig 8a — Class counts before vs after cleaning (log)")
axes[0].legend()
axes[1].barh(cb.index, cb["retained_pct"], color=[COLOR_BENIGN if i == "Benign" else COLOR_ATTACK for i in cb.index])
axes[1].set_xlim(0, 105)
axes[1].set_title("Fig 8b — Retention per class (%)")
for i, v in enumerate(cb["retained_pct"]):
    axes[1].text(v, i, f" {v:.1f}%", va="center", fontsize=8)
plt.tight_layout()
show_fig(fig, "fig08_class_before_after")
display(class_ba)
```

```text
raw_count  clean_count  removed  retained_pct
Label                                                                    
Benign                        2273097      1896402   376695        83.428
DoS Hulk                       231073       172712    58361        74.743
PortScan                       158930         1850   157080         1.164
DDoS                           128027       128011       16        99.988
DoS GoldenEye                   10293        10286        7        99.932
FTP-Patator                      7938         5931     2007        74.717
SSH-Patator                      5897         3219     2678        54.587
DoS slowloris                    5796         5383      413        92.874
DoS Slowhttptest                 5499         5228      271        95.072
Bot                              1966         1412      554        71.821
Web Attack - Brute Force         1507         1470       37        97.545
Web Attack - XSS                  652          652        0       100.000
Infiltration                       36           36        0       100.000
Web Attack - Sql Injection         21           21        0       100.000
Heartbleed                         11           11        0       100.000
```

**Cell 40**

```python
# الشكل 9: Benign مقابل Malicious في كل يوم/جلسة (أساس التقسيم)
bm = (df.assign(session=df["session"].astype(str))
        .groupby("session")[TARGET_COL].agg(total="size", malicious="sum").reindex(SESSION_ORDER))
bm["benign"] = bm["total"] - bm["malicious"]
bm["malicious_pct"] = bm["malicious"] / bm["total"] * 100
fig, axes = plt.subplots(1, 2, figsize=(13, 4.4))
x = np.arange(len(bm))
axes[0].bar(x - 0.2, bm["benign"], width=0.4, color=COLOR_BENIGN, label="benign")
axes[0].bar(x + 0.2, bm["malicious"], width=0.4, color=COLOR_ATTACK, label="malicious")
axes[0].set_xticks(x)
axes[0].set_xticklabels(bm.index, rotation=30)
axes[0].set_yscale("symlog")
axes[0].set_title("Fig 9a — Benign vs malicious per session (symlog)")
axes[0].legend()
axes[1].bar(bm.index, bm["malicious_pct"], color=COLOR_ATTACK)
axes[1].set_title("Fig 9b — Malicious share per session (%)")
axes[1].tick_params(axis="x", rotation=30)
for i, v in enumerate(bm["malicious_pct"]):
    axes[1].text(i, v, f"{v:.1f}%", ha="center", va="bottom", fontsize=8)
plt.tight_layout()
show_fig(fig, "fig09_benign_malicious_per_session")
display(bm)

print("\nالأعداد لكل (جلسة × فئة):")
display(class_by_session)
```

```text
total  malicious  benign  malicious_pct
session                                          
MON      458826          0  458826          0.000
TUE      389263       9150  380113          2.351
WED      573076     193620  379456         33.786
THU_AM   143019       2143  140876          1.498
THU_PM   190806         36  190770          0.019
FRI_AM   158797       1412  157385          0.889
FRI_PS   105704       1850  103854          1.750
FRI_DD   213133     128011   85122         60.062
```

```text
الأعداد لكل (جلسة × فئة):
```

```text
Label    Benign   Bot    DDoS  DoS GoldenEye  DoS Hulk  DoS Slowhttptest  DoS slowloris  FTP-Patator  Heartbleed  Infiltration  PortScan  SSH-Patator  Web Attack - Brute Force  Web Attack - Sql Injection  \
session                                                                                                                                                                                                       
MON      458826     0       0              0         0                 0              0            0           0             0         0            0                         0                           0   
TUE      380113     0       0              0         0                 0              0         5931           0             0         0         3219                         0                           0   
WED      379456     0       0          10286    172712              5228           5383            0          11             0         0            0                         0                           0   
THU_AM   140876     0       0              0         0                 0              0            0           0             0         0            0                      1470                          21   
THU_PM   190770     0       0              0         0                 0              0            0           0            36         0            0                         0                           0   
FRI_AM   157385  1412       0              0        ...[cut]
```

**Cell 41**

```python
# ملخص نهائي مطبوع
b, m = class_split(df)
print("=" * 64)
print("الملخص النهائي")
print("=" * 64)
print(f"صفوف خام                   : {RAW_ROWS:,}")
print(f"صفوف نظيفة                 : {len(df):,}  ({len(df)/RAW_ROWS*100:.1f}% من الخام)")
print(f"عدد الـ features            : {len(FEATURE_COLUMNS)}")
print(f"Benign / Malicious         : {b:,} / {m:,}  (Malicious = {m/len(df)*100:.1f}%)")
print(f"المحذوف: NaN/inf={n_bad:,} | مكررات={n_dup:,} | متناقضة={n_conf:,}")
print(f"مكررات عبر الجلسات / الأيام  : {cross_session:,} / {cross_day:,}")
print(f"أعمدة ثابتة (للمراجعة)       : {constant_cols}")
print(f"الملف النظيف               : {CLEAN_PATH}")
print(f"SHA-256                    : {report['clean_file']['sha256']}")
```

```text
================================================================
الملخص النهائي
================================================================
صفوف خام                   : 2,830,743
صفوف نظيفة                 : 2,232,624  (78.9% من الخام)
عدد الـ features            : 76
Benign / Malicious         : 1,896,402 / 336,222  (Malicious = 15.1%)
المحذوف: NaN/inf=2,867 | مكررات=594,712 | متناقضة=540
مكررات عبر الجلسات / الأيام  : 155,617 / 151,483
أعمدة ثابتة (للمراجعة)       : ['Bwd PSH Flags', 'Bwd URG Flags', 'Fwd Avg Bytes/Bulk', 'Fwd Avg Packets/Bulk', 'Fwd Avg Bulk Rate', 'Bwd Avg Bytes/Bulk', 'Bwd Avg Packets/Bulk', 'Bwd Avg Bulk Rate']
الملف النظيف               : /kaggle/working/cicids2017_clean.parquet
SHA-256                    : 587a1ce03976a1bf3b0607f2d7bcfa51a7728287af6b82f1fb1bc906df714fed
```

## سجل القرارات (Decision Log)

| # | القرار | المبرر | البديل الذي لم نختره |
|---|---|---|---|
| D1 | حذف `Fwd Header Length.1` بعد التحقق من التطابق | نسخة طبق الأصل تضخّم أهمية feature واحدة | إبقاؤه |
| D2 | فصل `Destination Port` إلى ملف metadata | shortcut يسبب دقة مضلِّلة، ونحتاجه للعرض فقط | إبقاؤه كـ feature |
| D3 | حذف صفوف NaN/inf | قسمة على صفر؛ نسبة ضئيلة؛ لم تُحذف بسببها صفوف من Infiltration أو Heartbleed أو SQL Injection | استبدال بـ 0 + مؤشر |
| D4 | حذف المكررات على مستوى الداتا كاملة مع إبقاء الأقدم زمنياً | منع التسرب بين الأيام | حذف داخل كل ملف فقط |
| D5 | حذف مجموعات الـ Labels المتناقضة بالكامل | لا مرجع لتحديد الصحيح | إبقاء إحداها اعتباطياً |
| D6 | عدم تعديل القيم السالبة | قد تكون ذات معنى؛ التعديل يحتاج مبرراً | استبدال/قص |
| D7 | عدم حذف الأعمدة الثابتة هنا | قرار اختيار الـ features يتم على التدريب فقط | حذفها الآن |
| D8 | عدم تحويل float64 إلى float32 | حفظ الدقة وتفادي مكررات مصطنعة | تصغير كامل |
| D9 | الاحتفاظ بالـ Label الأصلي + هدف ثنائي | يسمح بتصنيف ثنائي ومتعدد | هدف ثنائي فقط |

## حدود هذا التنظيف

1. **التنظيف لا يصحّح أخطاء الداتاسيت نفسها.** لدى CIC-IDS2017 مشكلات موثّقة في الأدبيات حول **تسمية بعض الـ flows** وطريقة **بناء الـ flows** بواسطة CICFlowMeter، وهذا الدفتر لا يعالجها.
2. **لا يوجد Timestamp في هذه النسخة**، فالتقسيم الزمني المتاح هو **حسب الجلسة/اليوم فقط** (أي أن الترتيب داخل الجلسة غير معروف).
3. **الفئات النادرة جداً** (مثل Heartbleed وInfiltration وSQL Injection) موجودة في جلسة واحدة غالباً، لذلك سيؤثر تصميم التقسيم على إمكانية ظهورها في التدريب والاختبار معاً. راجِع جدول `class_counts_by_session.csv` قبل اختيار التقسيم.
4. الفصل بين `session` و`day` لأغراض التقسيم، ولا يجوز استخدامهما كـ features.

## الخطوة التالية (دفتر مستقل)

**دفتر التقسيم (Split Notebook):** يقرأ `cicids2017_clean.parquet` ويحدد استراتيجية التقسيم (ثنائي/متعدد، حسب اليوم)، ثم يضبط كل خطوات المعالجة (Imputation, Scaling, Feature Selection) على **بيانات التدريب فقط**، ويحتفظ باختبار نهائي لا يُمَس.

## قائمة الملفات النهائية في `/kaggle/working`

بعد **Save & Run All** ستجد هذه الملفات في تبويب **Output** على الجانب الأيمن. يمكنك فتح `cleaned_preview_sample.csv` و`cleaning_log.csv` ومعاينتهما مباشرة من الواجهة.

**Cell 44**

```python
out_files = sorted(p for p in OUTPUT_DIR.rglob("*") if p.is_file())
display(pd.DataFrame({"file": [str(p.relative_to(OUTPUT_DIR)) for p in out_files],
                      "size_MB": [p.stat().st_size / 1024**2 for p in out_files]}))
print(f"\nمدة التشغيل الكلية: {(datetime.now(timezone.utc) - START_TIME).total_seconds() / 60:.1f} دقيقة")
```

```text
file  size_MB
0     .virtual_documents/__notebook_source__.ipynb    0.032
1                         cicids2017_clean.parquet  296.518
2                      cicids2017_metadata.parquet   22.249
3                    class_counts_before_after.csv    0.001
4                      class_counts_by_session.csv    0.001
5                       cleaned_preview_sample.csv    0.932
6                                 cleaning_log.csv    0.001
7                             cleaning_report.json    0.001
8                             feature_columns.json    0.002
9              figures/fig01_raw_rows_and_size.png    0.065
10        figures/fig02_raw_class_distribution.png    0.078
11              figures/fig03_nonfinite_values.png    0.057
12                    figures/fig04_duplicates.png    0.094
13               figures/fig05_negative_values.png    0.067
14               figures/fig06_cleaning_funnel.png    0.038
15     figures/fig07_removed_by_session_reason.png    0.059
16            figures/fig08_class_before_after.png    0.099
17  figures/fig09_benign_malicious_per_session.png    0.063
18           removed_rows_by_session_and_class.csv    0.001
```

```text
مدة التشغيل الكلية: 2.6 دقيقة
```
