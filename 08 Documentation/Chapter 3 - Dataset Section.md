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

## 3.x.1 Alternatives considered

Before the split and training stages, public alternatives were reviewed to check whether another dataset would suit the project better. Six criteria were used:

1. labelled benign and attack flows, with named attack types;
2. flow times and host addresses, needed for replay and alert grouping;
3. labels that independent researchers have examined;
4. an available extraction tool that can also process traffic recorded by the project team;
5. enough benign traffic to study false alarms;
6. a size that the available resources can process.

A survey of 89 public datasets gives similar advice: a dataset should be chosen by its fit with the research goals. The survey deliberately does not recommend specific datasets [Goldschmidt2025].

| Dataset | Strength for this project | Reason it was not selected as the main dataset |
|---|---|---|
| Corrected CSE-CIC-IDS2018 [Liu2022] | Same columns and extraction tool; about 63 million flows | Much larger and of similar age, so it would add cost without being more recent. It remains a candidate for testing on a second network |
| LSPR23 [Dijk2024] | Real attack teams in a live-fire exercise; about 16 million flows | The released example uses only a benign or malicious label, and few studies are available for comparison |
| GeNIS [Silva2025] | Recorded in 2025 with attacks from Kali Linux | About 93% of its flows are malicious [Silva2026], and benign and attack traffic were recorded on different days |
| NetFlow v3 family [Luay2026] | The same 53 features across four networks | Labels are derived from the original datasets, and a different extraction tool is required |
| UNSW-NB15 | Widely used | Time-to-live values reveal the operating system, and attack classes overlap [Flood2024] |
| ToN-IoT and Bot-IoT | Internet of Things traffic | DNS traffic is consistently labelled as malicious in the first, and almost no benign traffic exists in the second [Flood2024] |

Published evidence also suggests that changing the dataset would not by itself solve the problem of performance on other networks. Silva et al. rebuilt four datasets with one extraction tool and tested each model on the other datasets. A Random Forest trained on CIC-IDS2017 reached an F1-score of 100% on that dataset but 15% on GeNIS. A Random Forest trained on GeNIS transferred better, with 86% on CIC-IDS2017, but two other tree-based models trained on the same data reached only about 35%. With a reduced feature set, an XGBoost model trained on CIC-IDS2017 improved from 15% to 76% on GeNIS [Silva2026]. The choice of features can therefore matter as much as the choice of dataset.

No alternative met the six criteria better than the corrected CIC-IDS2017, so the project kept it as the main dataset. This decision rests on published evidence. The project did not train models on the alternatives, and it does not claim that the selected dataset produces higher scores than they would.

## 3.x.2 Training with and without packet-size features

The review also revealed a weakness in the selected dataset. Some recorded packets are larger than a normal Ethernet frame, which reflects how the traffic was captured and not how the attacks behave. In a sample of the cleaned data, packets above 1,514 bytes appeared in all 200 sampled DoS Hulk flows but in 14.5% of the 200 sampled benign flows. A model could use this difference as a shortcut.

Each classifier will therefore be trained twice with the same split and settings: once with all 82 features, and once without the 16 packet-size features. Both results will be reported. A small difference would indicate that the model does not depend on this shortcut alone. A large difference would be reported as a limitation.

## للمراجعة قبل الاعتماد

- [x] تأكيد المشرف على التغيير (Q10)، 2026-12-27
- [ ] ذكر مصدر الداتا في الفصل 4 كذلك، حسب طلب المشرف
- [ ] حساب نسبة الحزم الكبيرة على الداتا كلها بدل العينة، قبل تسليم 3.x.2
- [ ] قرار ذكر ورقة Pietikäinen (preprint) كمصدر لملاحظة حجم الحزم، أو نشرها محكمة قبل التسليم
- [ ] قراءة النص الكامل لـ Dijk2024 (قرينا الملخص والكود الرسمي)
- [ ] قراءة النص الكامل لـ Liu2022 وSharafaldin2018 (قرينا الملخص وصفحة المشروع بس)
