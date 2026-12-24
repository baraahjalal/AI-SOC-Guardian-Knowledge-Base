---
tags: [project, supervisor]
status: draft
updated: 2026-12-24
---

# Message to Supervisor

> [!note] مسودة، ما انبعثتش

السلام عليكم أستاذ عبد الباسط،

أثناء مراجعة الأبحاث السابقة، وجدنا دراسات محكّمة تثبت وجود أخطاء في النسخة الأصلية من CIC-IDS2017، وهي الداتا التي نستخدمها:

- وجد Engelen وآخرون أن أكثر من 25% من الـ flows بقايا بلا دلالة حقيقية، سببها طريقة عمل أداة الاستخراج، وأعادوا بناء أو تصنيف أكثر من 20% من تسجيلات الترافيك الأصلية [1].
- وجد Lanvin وآخرون هجمات لم تُصنف بشكل صحيح، وحزمًا مكررة أو غير مرتبة [2].
- وثّق Liu وآخرون أخطاء إضافية، ونشروا نسخة مصححة من الداتا [3].

التنظيف الذي أنجزناه يزيل التكرار والقيم الناقصة، لكنه لا يصلح هذه الأخطاء لأنها حدثت قبل إنشاء ملفات CSV.

نقترح الانتقال إلى النسخة المصححة وإعادة التنظيف عليها، للأسباب التالية:

1. التصنيفات فيها مصححة وموثقة في بحث منشور.
2. تحتوي على وقت كل flow، فيصبح ترتيب التنبيهات حسب الوصول حقيقيًا.
3. أداتها متاحة، فنستطيع استخدامها على بيانات أجهزتنا. وتشير دراسة حديثة إلى أن اختلاف أدوات الاستخراج يغيّر قيم الخصائص [4].

لم نبدأ التدريب بعد، ولذلك فالتغيير الآن لا يلغي أي نتائج.

هل توافقون على استخدام النسخة المصححة، أم تفضلون الاستمرار بالأصلية مع ذكر هذه الأخطاء ضمن قيود الدراسة؟

**المراجع**

[1] G. Engelen, V. Rimmer, and W. Joosen, "Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study," IEEE SPW, 2021. https://doi.org/10.1109/SPW53761.2021.00009

[2] M. Lanvin et al., "Errors in the CICIDS2017 Dataset and the Significant Differences in Detection Performances It Makes," CRiSIS 2022, Springer, 2023. https://doi.org/10.1007/978-3-031-31108-6_2

[3] L. Liu et al., "Error Prevalence in NIDS datasets: A Case Study on CIC-IDS-2017 and CSE-CIC-IDS-2018," IEEE CNS, 2022. https://doi.org/10.1109/CNS56114.2022.9947235

[4] M. Silva et al., "Generalizing across Networks: Evaluating Model Transferability for Intrusion Detection," SECRYPT, 2026. https://doi.org/10.5220/0015002100004103

---

**لو سأل "من وين النسب؟"** من بحث Engelen، على الداتا الأصلية كاملة. ما قسناهاش على ملفنا النظيف.
