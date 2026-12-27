---
tags: [data, decision-support]
status: proposal
updated: 2026-12-27
---

# Corrected Dataset

> [!note] اقتراح، مش قرار
> يستنى موافقة الفريق والمشرف. السؤال Q10 في [[Open Questions]]، والرسالة جاهزة في [[Message to Supervisor]].

## شن هي؟

نفس تسجيلات CIC-IDS2017 الأصلية، لكن مؤلفين Liu2022 استخرجوا منها الـ flows من جديد بأداة مصلحة، وصلحوا الـ labels.

- المصدر الرسمي: https://intrusion-detection.distrinet-research.be/CNS2022/ (ملف `CICIDS2017_improved.zip`، 328 MB)
- الأداة المصلحة: https://github.com/GintsEngelen/CICFlowMeter
- نسخة عامة على Kaggle: [ernie55ernie/improved-cicids2017-and-csecicids2018](https://www.kaggle.com/datasets/ernie55ernie/improved-cicids2017-and-csecicids2018). نستعملوا مجلد `CICIDS2017_improved` بس.

## فحص نسخة Kaggle (2026-12-27)

أحجام الملفات الخمسة مطابقة للرسمي بالبايت. المحتوى يتأكد بالـ CRC32 في أول خلية من الـ notebook. القيم هذي مقروءة من ملف الـ zip الرسمي:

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

تفحصنا أسماء الأعمدة وأول صفوف من الملفات الرسمية بس، بدون تنزيل الداتا كاملة.

| النقطة | نسختنا الحالية | المصححة |
|---|---|---|
| الـ labels | فيها أخطاء منشورة | مصححة وموثقة |
| الوقت | غير موجود | موجود، فالـ FIFO والـ replay يمشوا بترتيب حقيقي |
| عناوين الأجهزة | غير موجودة | موجودة، تساعد في محاكاة الـ criticality (Q3) |
| داتا الفريق (P4) | أداة قديمة فيها أخطاء | نقدروا نستعملوا نفس الأداة المصلحة |
| داتا اختبار ثانية | UNSW-NB15 بأعمدة مختلفة | CSE-CIC-IDS2018 مصححة من نفس الفريق |
| التنظيف | جاهز | لازم ينعاد |

**الأعمدة:** 91 عمود. من الـ 76 feature متاعنا 57 بنفس الاسم و19 باسم مختلف، وفيه 5 جديدة.

## الخطوات لو اعتمدناها

1. notebook جديد على Kaggle، وتسجيل SHA-256 للملفات.
2. توحيد أسماء الـ 19 عمود.
3. فصل `id` و`Flow ID` والـ IPs والـ ports و`Timestamp` في metadata. **ما يدخلوش كـ features.**
4. تحويل flows الـ "Attempted" إلى Benign. هذي توصية المؤلفين وقت الشك، ويمنعوا استعمالها كـ class منفصل.
5. نفس قواعد التنظيف والفحوصات والرسومات.
6. تحديث الأرقام في القاعدة. النسخة الحالية تقعد محفوظة للمقارنة.

ما بدا أي تدريب لحد توّا، فالتغيير ما يضيعش نتائج موديلات.

> [!warning] ما تحلش كل شي
> النسخة المصححة تحسن جودة الـ labels، وما تضمنش نتيجة عالية على شبكة ثانية. شوف خطة E5 في [[Models and Evaluation]].
