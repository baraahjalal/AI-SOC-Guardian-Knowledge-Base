---
tags: [documentation, draft]
status: draft
updated: 2026-12-27
---

# Chapter 3 - Dataset Section

> [!note] مسودة، تستنى مراجعة الفريق
> قصة تغيير الداتا: شن بدلنا وعلاش. المفاتيح بين القوسين من [[References]]، والأرقام من [[Dataset and Cleaning]] و[[Original Dataset]].

## 3.x Dataset selection and revision

This project uses CIC-IDS2017 [Sharafaldin2018], a public dataset of labelled benign and attack traffic recorded over five days. Work started with the original CSV release, which was cleaned and documented first. That release contained 2,830,743 flows, and cleaning reduced it to 2,232,624.

A review of earlier studies then showed a problem that cleaning cannot solve. Engelen et al. reported that more than 25% of the flows in the original release are meaningless artefacts caused by the way flows were constructed [Engelen2021]. Liu et al. documented further errors in attack execution, feature generation and labelling, and published a recreated version of the dataset with its labelling logic [Liu2022]. These errors occur before the CSV files are produced, so removing duplicates or invalid values does not correct them.

The project therefore moved to the corrected version before any model was trained. The change also provides two fields that the available copy of the original release lacks: the start time of each flow, which allows alerts to be replayed in arrival order, and host addresses, which allow alerts to be grouped and linked to assets. Neither field is used as a model feature.

The corrected files were checked against the official archive using CRC-32 and then cleaned. Of 2,099,976 flows, five were removed because their duration was zero and their rates were undefined. A further 11,979 flows marked "Attempted", which belong to an attack but show no malicious behaviour, were relabelled as benign, following the recommendation of the dataset authors. Repeated feature patterns were marked rather than deleted: they are excluded from training but kept for replay, because they represent separate network events. The resulting dataset contains 2,099,971 flows, of which 505,431 (24.1%) are malicious.

The corrected version remains laboratory traffic from 2017, and its share of attacks reflects the design of the experiment, not a real network. These limits are discussed in Chapter 6.

## للمراجعة قبل الاعتماد

- [x] تأكيد المشرف على التغيير (Q10)، 2026-12-27
- [ ] ذكر مصدر الداتا في الفصل 4 كذلك، حسب طلب المشرف
- [ ] قراءة النص الكامل لـ Liu2022 وSharafaldin2018 (قرينا الملخص وصفحة المشروع بس)
