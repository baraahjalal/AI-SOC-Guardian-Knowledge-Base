---
tags: [ml, evaluation]
source: "AI-SOC Guardian Proposal.docx"
---

# Models and Evaluation

> [!warning] ما فيش نتائج موديلات في الملفات لحد 2026-12-24
> كل اللي هنا خطة. ما تنكتب حتى نتيجة إلا من تجربة حقيقية.

## الموديلات

| الموديل | الدور |
|---|---|
| Logistic Regression | Baseline |
| Random Forest | Baseline |
| Gradient-boosted trees | المرشح الثالث |
| MLP | اختياري |

بعد التدريب: مقارنة على validation، ثم calibration على records ما دخلتش في التدريب، ثم اختيار threshold من validation. الـ test يقعد مقفول للآخر.

## الشرح

SHAP على تنبيهات مختارة. يوري شن أثر على الموديل، وما يثبتش سبب الهجوم. نقيسوا وقته وثباته.

## سياسات الترتيب

| السياسة | القاعدة |
|---|---|
| A: FIFO | حسب الوصول |
| B: Score | الأعلى calibrated probability أول |
| C: Context | الـ score مع asset criticality |

الـ criticality محاكاة، ولازم تنكتب "simulated".

## التجارب

| # | التجربة | الغرض |
|---|---|---|
| E1 | مقارنة LR وRF وBoosting | الجودة مقابل التعقيد |
| E2 | Random split مقابل grouped split | قياس التفاؤل الزائد |
| E3 | FIFO وScore وContext | فائدة الترتيب |
| E4 | مع الشرح وبدونه | تكلفة SHAP |
| E5 | داتا خارجية: داتا الفريق (P4)، وUNSW-NB15 اختيارية | تغير التوزيع |

## خطة E5: الأداء على شبكة ثانية

> [!note] اقتراح، مازال ما اعتمدش

ما فيش دليل على موديل يعطي نفس النتيجة على أي داتا (Cantone2024, Kilic2026, Silva2026 في [[References]]). الهدف الواقعي: نقيسوا الانخفاض، ونقللوه.

1. **نفس الأداة** للتدريب ولداتا الفريق.
2. **بدون features مرتبطة بالمختبر:** IP وport وtimestamp.
3. **اختبار مبدئي** على CSE-CIC-IDS2018 المصححة، قبل داتا الفريق.
4. **قياس أول** على داتا الفريق بدون أي تعديل.
5. **تكييف:** معايرة الـ threshold، ثم إضافة عينة صغيرة مصنفة من داتا الفريق للتدريب. العينة لازم تكون متنوعة وموزعة على فترة التسجيل كلها (Jeon2026).
6. **قياس ثاني** على جزء من داتا الفريق ما دخلش في التكييف.

النتيجة تنكتب بالأرقام الاثنين: قبل التكييف وبعده.

## المقاييس

- **الكشف:** confusion matrix, precision, recall, macro-F1, per-class recall, PR-AUC, FPR
- **الترتيب:** Precision@k, Recall@k، عدد الهجمات داخل budget ثابت (مثلاً 10 و50 و100)، وترتيب أول هجوم حقيقي
- **السرعة:** median وp95 للـ prediction، وقت الشرح، throughput، memory
- **الموثوقية:** confidence intervals وتحليل الأخطاء

الـ accuracy بروحها ما تكفيش.
