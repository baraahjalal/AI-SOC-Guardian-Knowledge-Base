---
tags: [project, chapter-4]
source: "chapter4-requirements.jpeg"
---

# Chapter 4 Requirements

منقول من صورة المتطلبات. الحالة حسب الملفات الموجودة على الجهاز يوم 2026-12-24.

| القسم | المطلوب | يتحط في الفصل | الحالة |
|---|---|---|---|
| 4.1 Design the system | رسم الـ training workflow والـ alert workflow | رسمة معمارية وجدول components, inputs, outputs | الرسمة موجودة |
| 4.2 Prepare the dataset | تصنيف benign/malicious، فحص المكرر والناقص، split حسب capture أو session لو أمكن، ثم fit على training فقط | جدول الأعداد في كل split، الـ features، قرارات التنظيف، **ومصدر الداتا (طلب المشرف 2026-12-27)** | التنظيف تم، الـ split باقي |
| 4.3 Train and save the detector | تدريب LR وRF وgradient-boosted trees بنفس الـ splits، calibration، واختيار threshold من validation | جدول إعدادات الموديل، الـ pipeline المحفوظ، الـ threshold | لا يوجد دليل بعد |
| 4.4 Replay flows and generate alerts | قراءة validation CSV بترتيب موثق وتسجيل prediction لكل flow، وإنشاء alert عند الوصول للـ threshold | مثال واحد يتبع CSV row لين الـ alert المخزن | لا يوجد دليل بعد |
| 4.5 Explain an alert with SHAP | شرح أقوى 3 تأثيرات بلغة بسيطة | SHAP waterfall plot واحد مع alert ID وتفسير قصير | لا يوجد دليل بعد |
| 4.6 Implement alert prioritization | ترتيب **نفس التنبيهات** بثلاث طرق، بدون true labels | جدول صغير يوري كيف تتحرك الـ alert IDs وليش | لا يوجد دليل بعد |
| 4.7 Build the Streamlit dashboard | عرض الـ flows والـ alerts والترتيب، وتبديل السياسة، وفتح أي alert | صورتين من نفس الـ replay: القائمة وتفاصيل alert | لا يوجد دليل بعد |
| 4.8 Verify the complete workflow | اختبار score تحت الـ threshold، وscore يساويه بالضبط، وملف ناقص عمود، وتنبيهين يتغير ترتيبهم. تسجيل وقت prediction والشرح منفصلين | جدول input, expected, actual, pass/fail | لا يوجد دليل بعد |

**إضافة من المشرف، 2026-12-27:** جزئية على كيف نلقطوا الداتا متاعنا (الـ mini dataset)، وبأي برامج. المكان بالضبط يتأكد معاه.

![[chapter4-requirements.jpeg|600]]
