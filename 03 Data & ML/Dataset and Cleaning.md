---
tags: [data]
source: "Kaggle: AI-SOC Guardian | 01 Data Cleaning (Corrected)"
updated: 2026-12-27
---

# Dataset and Cleaning

**الداتا الحالية:** النسخة المصححة من CIC-IDS2017 (Liu2022)، خمسة ملفات CSV. علاش بدلنا: [[Corrected Dataset]]. النسخة القديمة: [[Original Dataset]].

الـ notebook: [AI-SOC Guardian \| 01 Data Cleaning (Corrected)](https://www.kaggle.com/code/baraaharebi/ai-soc-guardian-01-data-cleaning-corrected)، خاصة. التفاصيل في [[Kaggle]].

## النتيجة

| البند | العدد |
|---|---:|
| الصفوف الخام | 2,099,976 |
| المحذوف (مدة صفر وقيم لا نهائية) | 5 |
| **الصفوف النظيفة** | **2,099,971** |
| Benign | 1,594,540 |
| Malicious | 505,431 (24.1%) |
| Attempted تحولت لـ Benign | 11,979 |
| صفوف تكرر نمط سابق (موسومة، مش محذوفة) | 384,760 |
| صفوف في أنماط متناقضة (موسومة) | 2,678 |
| **`use_for_training`** | **1,715,197** |
| Features | 82 |

محتوى الملفات الخمسة مطابق للرسمي (CRC32)، والفحوصات النهائية كلها نجحت: 17 من 17.

## الهجمات

| الهجوم | اليوم | الوقت (UTC) | عدد الـ flows |
|---|---|---|---:|
| FTP-Patator | TUE | 12:19 إلى 13:20 | 3,972 |
| SSH-Patator | TUE | 17:09 إلى 19:04 | 2,961 |
| DoS Slowloris | WED | 12:48 إلى 13:11 | 3,859 |
| DoS Slowhttptest | WED | 13:15 إلى 13:36 | 1,740 |
| DoS Hulk | WED | 13:43 إلى 14:01 | 158,468 |
| DoS GoldenEye | WED | 14:10 إلى 14:20 | 7,567 |
| Heartbleed | WED | 18:12 إلى 18:32 | 11 |
| Web Attack - Brute Force | THU | 12:19 إلى 13:00 | 73 |
| Web Attack - XSS | THU | 13:16 إلى 13:35 | 18 |
| Web Attack - SQL Injection | THU | 13:35 إلى 13:42 | 13 |
| Infiltration - Portscan | THU | 17:00 إلى 18:46 | 71,767 |
| Infiltration | THU | 17:19 إلى 18:46 | 36 |
| Botnet | FRI | 13:04 إلى 14:02 | 736 |
| Portscan | FRI | 16:55 إلى 18:24 | 159,066 |
| DDoS | FRI | 18:56 إلى 19:16 | 95,144 |

Monday كله benign.

![[corrected_fig02_attack_windows.png|650]]

> [!warning] مهم للـ split
> كل هجوم في يوم واحد، إلا فحص المنافذ (الخميس والجمعة). ولأن عندنا وقت، نقدروا نقسموا كل هجوم زمنيًا: أوله للتدريب وآخره للاختبار. القرار مازال مفتوح (Q1 في [[Open Questions]]).

## كيف نستعملوا الملف

- **التدريب:** صفوف `use_for_training = True`، والأعمدة الموجودة في `feature_columns.json` بس.
- **الـ split:** نفس `pattern_id` ما يظهرش في التدريب والاختبار. فيه 48,158 نمط متكرر في أكثر من يوم.
- **الـ replay:** كل الصفوف بترتيبها. الترتيب حسب `flow_end`، لأن السجل ما يكملش قبل ما ينتهي الـ flow.
- **نتيجة كل هجوم:** `attack_family`، لأن فحص المنافذ عنده اسمين.
- **الـ criticality والتجميع:** عناوين الأجهزة في ملف الـ metadata، وما فيهش أي label.

## القيود اللي لازم تنذكر في الرسالة

1. ترافيك مختبر من 2017، ونسبة الهجمات فيه ناتجة عن تصميم التجربة، وما تمثلش شبكة حقيقية.
2. Heartbleed وSQL Injection وXSS أقل من 20 flow لكل واحد.
3. DoS Hulk منفذ بطريقة غير صحيحة حسب المؤلفين، وأربع قيم من عمود واحد تكشف 99.93% منه (R4 في [[Project Review]]).
4. `Fwd Header Length` فيه على الأقل 461 صف قيمتها مستحيلة، و`Bwd Header Length` فيه 657. السبب في كود التصنيف متاع المؤلفين: يخزن العمودين كـ `int16`، فأي رقم أكبر من 32,767 يلتف ويطلع غلط (تأكدنا من الكود يوم 2026-12-27).
5. فيه 4,128 flow مرتبطة بعنوان المهاجم ومصنفة سليمة من المؤلفين. ما بدلناهاش.
6. ثلاثة أزواج أعمدة تحمل نفس المعلومة: `Fwd Packet Length Mean` مع `Fwd Segment Size Avg`، و`Bwd Packet Length Mean` مع `Bwd Segment Size Avg`، و`Packet Length Mean` مع `Average Packet Size`. نقرروا في التدريب.

## شن معنى Attempted Category؟

رقم من المؤلفين يقول علاش الاتصال ما انحسبش هجوم. المصدر: قواعد التصنيف في [كودهم](https://github.com/GintsEngelen/CNS2022_Code).

| الرقم | المعنى | عدد الاتصالات |
|---|---|---:|
| 0 | المهاجم ما بعث أي بيانات | 4,845 |
| 1 | الجهاز أو المنفذ مقفل | 4,067 |
| 2 | تجهيز قبل الهجوم أو إغلاق بعده | 23 |
| 3 | بيانات قليلة بلا محتوى خبيث | 27 |
| 4 | اتصال جانبي وسط الهجوم | 75 |
| 5 | الأداة اشتغلت بطريقة غلط | 138 |
| 6 | الجهاز المستهدف ما ردش | 2,804 |

كلهم تحولوا لـ Benign (C3). الرقم 6 هو الأكثر قابلية للنقاش، لأن السيرفر وقف بسبب الهجوم. نقدروا بعد التدريب نحسبوه هجوم ونقيسوا الفرق.

أسباب كل قرار: [[Decision Log]].

## الملفات

على Kaggle في output الـ notebook: `cicids2017_corrected_clean.parquet` (331.5 MB) و`cicids2017_corrected_metadata.parquet` (74.7 MB).

هنا في مجلد `results-corrected`: [[corrected_cleaning_report.json]] · [[corrected_feature_columns.json]] · [[corrected_data_dictionary.csv]] · [[corrected_attack_windows.csv]] · [[corrected_original_vs_corrected.csv]] والرسومات الستة ونسخة من الـ notebook.

SHA-256 متاع الملف النظيف، نفسه في تشغيلين يوم 2026-12-27:
`dac74bd6c152b619e871b70a598a3a0fbcd506ecc0158500d4ac0ce6f08fafc7`
