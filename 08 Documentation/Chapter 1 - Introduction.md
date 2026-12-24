---
tags: [documentation, chapter-1]
status: outline
updated: 2026-12-24
---

# Chapter 1: Introduction

> [!note] الحالة
> النقاط تستنى موافقة الفريق. القسم 1.1 مكتوب كمثال على الأسلوب.

## النقاط

| القسم | شن نكتبوا | المصدر |
|---|---|---|
| 1.1 Background | الـ SOC، كثرة التنبيهات، دور الـ ML، وليش الـ score لوحده ما يكفيش | Alahmadi2022, Tariq2025, Sommer2010, Cantone2024 |
| 1.2 Problem Statement | المحلل عنده وقت محدود، وflows جديدة بدون label، وتنبيهات بدون شرح ولا ترتيب | [[Supervisor Notes]], Alahmadi2022, Jalalvand2025 |
| 1.3 Aim and Objectives | هدف واحد وسبع أهداف فرعية | [[Project Overview]] |
| 1.4 Research Questions | RQ1 إلى RQ4 وH1 إلى H3 | [[Project Overview]] |
| 1.5 Scope and Limitations | داخل وخارج النطاق، replay مش real-time، والقيود المعروفة للداتا | [[Project Overview]], Engelen2021, Liu2022 |
| 1.6 Project Method | الخطوات من الداتا للـ dashboard، مع رسمة المعمارية | [[System Architecture]] |
| 1.7 Expected Contributions | المقارنة المضبوطة، مش "أول نظام" | [[Literature Matrix]] |
| 1.8 Thesis Outline | سطر لكل فصل | [[Thesis Plan]] |

الطول المتوقع: من 5 إلى 7 صفحات.

## Draft: 1.1 Background

Organizations use security operations centers (SOCs) to monitor their networks. SOC analysts review the alerts that security tools produce and decide which ones need action. Many alerts turn out to be harmless. In a study of SOC practitioners, Alahmadi et al. found that the tools in use had high false positive rates and that analysts had to validate alarms by hand, a tedious task that can lead to burnout and desensitization [Alahmadi2022]. A recent review of the literature and of industry solutions describes this problem as alert fatigue [Tariq2025].

Machine learning can support this work. A network flow summarizes the traffic between two endpoints as numerical features, such as its duration and its number of packets. A classifier trained on labeled flows can assign a label and a score to new flows that arrive without a label. High scores on a benchmark do not guarantee good results in practice, however. Sommer and Paxson argue that finding attacks is a harder task for machine learning than many of the applications where it succeeds [Sommer2010]. Cantone et al. trained and tested four classifiers on different intrusion datasets. Results were nearly perfect within one dataset, but in most cross-dataset tests they were close to random chance [Cantone2024].

A label and a score are also not enough for an analyst who must act on an alert. Alahmadi et al. list five properties that help analysts validate alarms quickly, and two of them are that alarms should be explainable and contextual [Alahmadi2022]. This project therefore studies three functions together: detecting malicious flows, explaining each alert, and ordering the alerts so that analysts with limited time can review the most important ones first.
