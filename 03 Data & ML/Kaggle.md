---
tags: [data, kaggle]
source: "kaggle.com/baraaharebi"
updated: 2026-12-24
---

# Kaggle

الحساب مربوط عن طريق أداة Kaggle الرسمية. ما فيش token محفوظ في القاعدة.

**الداتا المستخدمة:** https://www.kaggle.com/datasets/chethuhn/network-intrusion-dataset

## الـ Notebooks

| المرحلة | Notebook | الحالة |
|---|---|---|
| 01 | [AI-SOC Guardian \| 01 Data Cleaning](https://www.kaggle.com/code/baraaharebi/ai-soc-guardian-01-data-cleaning) | مكتمل |

ما فيش notebook للـ split ولا للتدريب لحد 2026-12-24.

> [!info] تنظيف الحساب
> يوم 2026-12-24 انحذفت 8 notebooks قديمة أو فاضية بعد التأكيد. نسخة من أول فحص للداتا محفوظة: [[OLD - cleaning-data (first exploration).ipynb]]
>
> الداتا `dhoogla/cicids2017` كانت في تجارب قديمة، وما نستخدموهاش.

## مجلد المشروع في Kaggle

الـ Collection: [AI-SOC Guardian](https://www.kaggle.com/work/collections/19925426)، وانعمل يوم 2026-12-24. الرابط يفتح من حساب `baraaharebi` بس، لأن صفحة Your Work خاصة.

كل notebook جديد لازم ينضاف ليه: من **Your Work** يتحدد الـ notebook، وبعدها أيقونة المجلد، وبعدها `AI-SOC Guardian`. الإضافة من الموقع بس، أداة Kaggle ما تدعمهاش.

## التحقق

- كود الـ notebook المعتمد على Kaggle مطابق لـ [[01-data-cleaning.ipynb]].
- ثلاثة تشغيلات عطوا نفس الـ SHA-256 للملف النظيف، آخرها يوم 2026-12-24 بعد تعديل التنسيق. يعني التنظيف قابل للتكرار.

## ملفات الـ Output على Kaggle

- الداتا: `cicids2017_clean.parquet`, `cicids2017_metadata.parquet`
- الجداول: `removed_rows_by_session_and_class.csv`, `cleaned_preview_sample.csv` والملفات الموجودة في `07 Sources/results`
- الرسومات: `fig01` إلى `fig09`. الموجودة هنا هي `fig05` بس.

لاستخدام الداتا النظيفة في notebook جديد على Kaggle: **Add Input**، وبعدها اختيار output متاع `AI-SOC Guardian | 01 Data Cleaning`.

## نظام التسمية

كل notebook جديد: `AI-SOC Guardian | رقم المرحلة + اسمها`. مثلاً `AI-SOC Guardian | 02 Data Split`.

الاسم القديم متاع المعتمد كان `Cleaning data -v2`، واتبدل يوم 2026-12-24 مع تنسيق النص. الكود ما تغيرش.

**GitHub:** https://github.com/baraahjalal/AI_SOC_Guardian، والـ notebooks في مجلد `notebooks/`.

> [!warning] تنسيق النص العربي في Kaggle
> Kaggle ما يعرضش Markdown داخل `<div dir="rtl">`. النص العربي لازم ينكتب HTML كامل داخل الـ div، بدون سطور فاضية.

## أوامر

عرض الـ notebooks:

```bash
~/.local/share/kaggle-cli/bin/kaggle kernels list -m
```

لو انقطع الربط:

```bash
~/.local/share/kaggle-cli/bin/kaggle auth login
```
