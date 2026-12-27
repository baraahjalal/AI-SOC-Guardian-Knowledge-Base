---
tags: [data, replaced]
source: "01-data-cleaning.ipynb, results/"
---

# Original Dataset

> [!warning] النسخة السابقة
> هذي نتائج تنظيف النسخة **الأصلية**. تبدلت يوم 2026-12-27 بالنسخة المصححة: [[Dataset and Cleaning]]. نحتفظوا بيها للمقارنة وللتوثيق بس.

**الداتا:** CIC-IDS2017، ثمانية ملفات CSV. التنظيف اشتغل على Kaggle يوم 20 ديسمبر 2026، وكل الفحوصات نجحت.

## النتيجة

| الخطوة | المحذوف | الباقي |
|---|---:|---:|
| الخام | 0 | 2,830,743 |
| حذف NaN وinf | 2,867 | 2,827,876 |
| حذف المكرر | 594,712 | 2,233,164 |
| حذف الـ labels المتناقضة | 540 | **2,232,624** |

- **Benign:** 1,896,402
- **Malicious:** 336,222 (15.1%)
- **Features:** 76
- كل صفوف NaN/inf سببها `Flow Duration = 0`.

## الأعداد حسب الجلسة

| Session | Benign | Malicious | الهجمات |
|---|---:|---:|---|
| MON | 458,826 | 0 | لا يوجد |
| TUE | 380,113 | 9,150 | FTP-Patator, SSH-Patator |
| WED | 379,456 | 193,620 | DoS Hulk, GoldenEye, slowloris, Slowhttptest, Heartbleed |
| THU_AM | 140,876 | 2,143 | Web Attacks |
| THU_PM | 190,770 | 36 | Infiltration |
| FRI_AM | 157,385 | 1,412 | Bot |
| FRI_PS | 103,854 | 1,850 | PortScan |
| FRI_DD | 85,122 | 128,011 | DDoS |

> [!warning] مهم للـ split
> كل نوع هجوم موجود في جلسة واحدة بس. لو حجزنا جلسة كاملة للاختبار، الموديل هيتختبر على هجوم ما شافاش. التفاصيل في [[Open Questions]].

## الأعداد حسب الفئة

| Class | قبل | بعد |
|---|---:|---:|
| Benign | 2,273,097 | 1,896,402 |
| DoS Hulk | 231,073 | 172,712 |
| PortScan | 158,930 | 1,850 |
| DDoS | 128,027 | 128,011 |
| DoS GoldenEye | 10,293 | 10,286 |
| FTP-Patator | 7,938 | 5,931 |
| SSH-Patator | 5,897 | 3,219 |
| DoS slowloris | 5,796 | 5,383 |
| DoS Slowhttptest | 5,499 | 5,228 |
| Bot | 1,966 | 1,412 |
| Web Attack - Brute Force | 1,507 | 1,470 |
| Web Attack - XSS | 652 | 652 |
| Infiltration | 36 | 36 |
| Web Attack - Sql Injection | 21 | 21 |
| Heartbleed | 11 | 11 |

PortScan قل هلبا لأن 98.8% من صفوفه مكررة بعد فصل `Destination Port`.

## القيود اللي لازم تنذكر في الرسالة

1. التنظيف ما يصلحش أخطاء الـ labels وبناء الـ flows المعروفة في الداتا نفسها (Engelen2021, Liu2022 في [[References]]، وQ10 في [[Open Questions]]).
2. ما فيش timestamp، فالترتيب داخل الجلسة غير معروف.
3. ما فيش IP addresses.
4. Heartbleed وInfiltration وSQL Injection نادرة جداً.
5. فيه قيم سالبة انخلت زي ما هي، أكثرها `Init_Win_bytes_backward` (50.2% من الصفوف).

![[fig05_negative_values.png|500]]

## ملفات موجودة على Kaggle بس

- `cicids2017_clean.parquet`، حوالي 296.5 MB
- `cicids2017_metadata.parquet`

قائمة الـ 76 feature بالترتيب: [[feature_columns.json]] · كل الـ notebooks: [[Kaggle]]

SHA-256 متاع الملف النظيف:
`587a1ce03976a1bf3b0607f2d7bcfa51a7728287af6b82f1fb1bc906df714fed`

الكود كامل: [[Cleaning Notebook (readable)]] · أسباب القرارات: [[Decision Log]]
