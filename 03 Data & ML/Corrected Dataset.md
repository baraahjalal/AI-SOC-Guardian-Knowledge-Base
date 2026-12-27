---
tags: [data, decision]
status: adopted-by-team
updated: 2026-12-27
---

# Corrected Dataset

> [!note] قرار الفريق، 2026-12-27
> انتقلنا للنسخة المصححة (P6 في [[Decision Log]]). تأكيد المشرف مازال ما وصلش، والرسالة في [[Message to Supervisor]]. الأرقام الحالية في [[Dataset and Cleaning]].

## علاش بدلنا؟

1. بدينا بالنسخة الأصلية، ونظفناها يوم 2026-12-20 ([[Original Dataset]]).
2. وقت مراجعة الأبحاث لقينا إن أكثر من 25% من الـ flows فيها بقايا بلا دلالة حقيقية (Engelen2021)، وفيها أخطاء إضافية في التصنيف وحساب الـ features (Liu2022).
3. الأخطاء صارت قبل ملفات CSV، فالتنظيف ما يصلحهاش.
4. النسخة المصححة فيها كذلك وقت كل flow وعناوين الأجهزة، والمشروع يحتاجهم في الـ replay والتجميع والترتيب.
5. ما بداش أي تدريب، فالتغيير ما ضيعش نتائج.

نص جاهز للرسالة بالإنجليزي: [[Chapter 3 - Dataset Section]].

## شن هي؟

نفس تسجيلات CIC-IDS2017 الأصلية، لكن مؤلفين Liu2022 استخرجوا منها الـ flows من جديد بأداة مصلحة، وصلحوا الـ labels.

- المصدر الرسمي: https://intrusion-detection.distrinet-research.be/CNS2022/ (ملف `CICIDS2017_improved.zip`، 328 MB)
- الأداة المصلحة: https://github.com/GintsEngelen/CICFlowMeter
- نسخة عامة على Kaggle: [ernie55ernie/improved-cicids2017-and-csecicids2018](https://www.kaggle.com/datasets/ernie55ernie/improved-cicids2017-and-csecicids2018). نستعملوا مجلد `CICIDS2017_improved` بس.

## فحص نسخة Kaggle (2026-12-27)

أحجام الملفات الخمسة مطابقة للرسمي بالبايت. والمحتوى كذلك مطابق: الـ CRC32 متاع كل ملف تفحص داخل الـ notebook يوم 2026-12-27 وطلع نفس الرسمي. القيم الرسمية مقروءة من ملف الـ zip:

| الملف | الحجم (bytes) | CRC32 الرسمي |
|---|---|---|
| friday.csv | 285,188,226 | `2acdecd2` |
| monday.csv | 207,875,155 | `e08d4445` |
| thursday.csv | 189,519,159 | `fe95440c` |
| tuesday.csv | 178,397,720 | `df090cf7` |
| wednesday.csv | 291,290,505 | `f5b1c8f4` |

نسخ ثانية على Kaggle ما نستعملوهاش: `sonaxx/cicids2017-engelen-corrected` و`bertvankeulen/cicids-2017` أحجامها مختلفة عن الرسمي، و`sayyadsabiha/cleaned-improved-cicids2017` و`francescocucinella21/cicids2017-improved-preprocessed` معدلات من ناس ثانية.

رخصة نسخة Kaggle مكتوبة "other"، وما لقيناش رخصة في صفحة التحميل الرسمية. نذكروا Liu2022 كمصدر.

## الفرق على مشروعنا

| النقطة | الأصلية | المصححة |
|---|---|---|
| الـ labels | فيها أخطاء منشورة | مصححة وموثقة |
| الوقت | غير موجود | موجود، فالـ FIFO والـ replay يمشوا بترتيب حقيقي |
| عناوين الأجهزة | غير موجودة | موجودة، تساعد في محاكاة الـ criticality (Q3) |
| داتا الفريق (P4) | أداة قديمة فيها أخطاء | نقدروا نستعملوا نفس الأداة المصلحة |
| داتا اختبار ثانية | UNSW-NB15 بأعمدة مختلفة | CSE-CIC-IDS2018 مصححة من نفس الفريق |
| التنظيف | تم 2026-12-20 | تم 2026-12-27 |

**الأعمدة:** 91 عمود، منها 82 feature: 57 بنفس الاسم القديم، و19 باسم جديد، و6 جديدة (`Protocol`, `Fwd RST Flags`, `Bwd RST Flags`, `ICMP Code`, `ICMP Type`, `Total TCP Flow Time`). جدول الأسماء: `column_name_map.csv` في output الـ notebook.

> [!warning] ما تحلش كل شي
> النسخة المصححة تحسن جودة الـ labels، وما تضمنش نتيجة عالية على شبكة ثانية. شوف خطة E5 في [[Models and Evaluation]].
