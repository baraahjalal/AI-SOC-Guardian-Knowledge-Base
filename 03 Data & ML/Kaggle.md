---
tags: [data, kaggle]
source: "kaggle.com/baraaharebi"
updated: 2026-12-27
---

# Kaggle

الحساب مربوط عن طريق أداة Kaggle الرسمية. ما فيش token محفوظ في القاعدة.

**الداتا المستخدمة توّا:** [ernie55ernie/improved-cicids2017-and-csecicids2018](https://www.kaggle.com/datasets/ernie55ernie/improved-cicids2017-and-csecicids2018)، مجلد `CICIDS2017_improved` بس.

**الداتا السابقة:** https://www.kaggle.com/datasets/chethuhn/network-intrusion-dataset

## الـ Notebooks

| المرحلة | Notebook | الحالة |
|---|---|---|
| 01 | [AI-SOC Guardian \| 01 Data Cleaning (Corrected)](https://www.kaggle.com/code/baraaharebi/ai-soc-guardian-01-data-cleaning-corrected) | **المعتمد**، على الداتا المصححة، خاص |
| 01 (سابق) | [AI-SOC Guardian \| 01 Data Cleaning](https://www.kaggle.com/code/baraaharebi/ai-soc-guardian-01-data-cleaning) | للمقارنة، على الداتا الأصلية |

ما فيش notebook للـ split ولا للتدريب لحد 2026-12-27.

> [!info] تنظيف الحساب
> يوم 2026-12-24 انحذفت 8 notebooks قديمة أو فاضية بعد التأكيد. نسخة من أول فحص للداتا محفوظة: [[OLD - cleaning-data (first exploration).ipynb]]
>
> الداتا `dhoogla/cicids2017` كانت في تجارب قديمة، وما نستخدموهاش.

## مجلد المشروع في Kaggle

الـ Collection: [AI-SOC Guardian](https://www.kaggle.com/work/collections/19925426)، وانعمل يوم 2026-12-24. الرابط يفتح من حساب `baraaharebi` بس، لأن صفحة Your Work خاصة. فيه الاثنين: المعتمد والسابق (2026-12-27).

كل notebook جديد لازم ينضاف ليه: من **Your Work** يتحدد الـ notebook، وبعدها أيقونة المجلد، وبعدها `AI-SOC Guardian`. الإضافة من الموقع بس، أداة Kaggle ما تدعمهاش.

### مشاركة الزميلات

الـ Collection تنظيم شخصي داخل صفحة Your Work الخاصة، وما لقيناش في مصادر Kaggle الرسمية طريقة لمشاركتها مع أشخاص (2026-12-27، بدون تجربة من داخل الحساب).

البديل الرسمي: [Kaggle Groups](https://www.kaggle.com/docs/groups). مجموعة خاصة بدعوة، تنضاف مرة وحدة كـ collaborator لكل notebook، بصلاحية Can View أو Can Edit أو Can Administrate. كل notebook جديد يحتاج مشاركة مع المجموعة. **لسه ما انعملتش.**

## التحقق

- **الـ notebook المعتمد (Corrected):** كل تشغيلات يوم 2026-12-27 اللي قارناها عطت نفس SHA-256 للملف النظيف وللـ metadata، حتى بعد إعادة كتابة الشرح (آخرها Version 9). الكود المنشور مطابق لـ [[01-data-cleaning-corrected.ipynb]]. التشغيل ياخذ حوالي 3 دقائق.
- **السابق:** الكود مطابق لـ [[01-data-cleaning.ipynb]]، وثلاث تشغيلات عطوا نفس SHA-256.

## ملفات الـ Output

- المعتمد: مشروحة في [[Dataset and Cleaning]].
- السابق: `cicids2017_clean.parquet` و`cicids2017_metadata.parquet`، والباقي في `07 Sources/results`.

لاستخدام الداتا النظيفة في notebook جديد: **Add Input**، وبعدها اختيار output متاع `AI-SOC Guardian | 01 Data Cleaning (Corrected)`.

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
