# مرجع التصميم المعماري والبنية التحتية لمشروع التخرج

## Architecture & Infrastructure Design Reference

**الحالة:** وثيقة مرجعية لمرحلة التصميم والتخطيط قبل التنفيذ\
**آخر تحديث:** 11 نوفمبر 2026\
**النطاق:** القرارات والتصاميم التي وصلنا إليها في نقاشات هذه المرحلة

> **مهم:** هذه الوثيقة تثبّت ما اتفقنا عليه وتفصل بين القرارات المعتمدة،
> والخيارات المقترحة، والنقاط التي ما زالت تحتاج تحققاً. لا تعتبر جداول
> الموارد أو عناوين IP النهائية محسومة؛ سنعدّها في وثيقة منفصلة لاحقاً.

------------------------------------------------------------------------

# 1. لماذا نحتاج هذه الوثيقة؟

خلال النقاشات اتخذنا قرارات كثيرة تخص شكل النظام، توزيع الأجهزة
الافتراضية، فصل الشبكات، طريقة استضافة خدمات الـSOC، والتوسع مستقبلاً.
الهدف من هذا المرجع هو جمع الصورة في مكان واحد حتى تكون الإجابة عن
الأسئلة التالية واضحة:

-   ما النظام الذي نبنيه؟ وما حدود ما سيقوم به؟
-   ما المكونات الرئيسية؟ وما وظيفة كل مكوّن؟
-   كيف تنتقل البيانات من الأجهزة إلى التنبيهات ثم إلى الاستجابة؟
-   كيف سنقسم الشبكات ولماذا؟
-   كيف سيبدو التنفيذ على السيرفر الحالي؟
-   كيف يمكن نقل خدمات الـSOC إلى سيرفر مستقل مستقبلاً دون إعادة تصميم
    النظام من الصفر؟
-   ما الذي حُسم، وما الذي ما زال يحتاج دراسة أو اختباراً؟

هذه وثيقة **تصميم معماري** وليست دليلاً لتثبيت الأدوات. لذلك لا تتضمن
أوامر تثبيت أو إعدادات نهائية غير محسومة.

# 2. ملخص المشروع والنظام المقترح

المشروع عبارة عن نموذج أولي لمنظومة **SOC مدعومة بالأتمتة والتحليل
الذكي**. الفكرة هي جمع بيانات أمنية من أجهزة وشبكة مختبر اختبار معزول،
تحليلها باستخدام SIEM وNetwork IDS، ثم تمرير التنبيهات إلى طبقة SOAR
لإثرائها وتقييمها، مع استخدام نموذج تعلم آلي للمساعدة في فرز التنبيهات.

## 2.1 الهدف العام

إنشاء مسار عملي يوضح كيف يمكن لمنظومة SOC أن:

1.  تجمع سجلات الأجهزة والأحداث الشبكية.
2.  تحلل الأحداث وتنتج تنبيهات أمنية.
3.  تمرر التنبيهات إلى نظام تنسيق وأتمتة.
4.  تستخدم نموذجاً قائماً على Isolation Forest للمساعدة في تقييم التنبيه
    أو اكتشاف السلوك غير المعتاد.
5.  تنفذ إجراءات استجابة محددة ومسموحاً بها، مع الاحتفاظ بسجل لما حدث.

**حدود مهمة:** المشروع نموذج أولي داخل مختبر معزول، وليس منصة SOC
إنتاجية كاملة. نتائج النموذج ستكون مرتبطة بالأجهزة والسيناريوهات
والبيانات التي نختبرها.

## 2.2 المكونات الرئيسية المقترحة

  -----------------------------------------------------------------------
  المكوّن                  الأداة / التقنية        المسؤولية
  ----------------------- ----------------------- -----------------------
  SIEM                    Wazuh                   استقبال سجلات الأجهزة
                                                  والأحداث، فكّها وتحليلها
                                                  وفق القواعد وإنتاج
                                                  التنبيهات

  Network IDS             Suricata                مراقبة حركة الشبكة
                                                  واكتشاف الأنماط أو
                                                  التواقيع الشبكية وإنتاج
                                                  أحداث

  Firewall / Router       OPNsense                فصل الشبكات، توجيه
                                                  الحركة بين الشبكات،
                                                  وتطبيق قواعد السماح
                                                  والمنع

  SOAR                    Shuffle                 استقبال التنبيهات
                                                  وتنظيم خطوات المعالجة
                                                  والإثراء والاستجابة

  ML component            Python + Isolation      إعطاء تقييم مساعد
                          Forest                  للتنبيه أو رصد أنماط
                                                  غير معتادة

  Virtualization          Proxmox VE              تشغيل وإدارة الأجهزة
                                                  الافتراضية والشبكات
                                                  الافتراضية

  Containerization        Docker / Docker Compose تشغيل خدمات SOC التي
                                                  تدعم النشر بالحاويات
                                                  وإدارة إعداداتها
  -----------------------------------------------------------------------

قد نحتاج إلى مكونات إضافية لاحقاً، لكن لا نضيفها لمجرد أنها ظهرت في مقال
أو مثال. أي أداة إضافية يجب أن يكون لها احتياج واضح ومبرر وموارد متاحة.

# 3. التصميم المنطقي للنظام (Logical System Architecture)

هذا الرسم يوضح وظائف الطبقات والعلاقة بينها، بغض النظر عن مكان استضافة
كل خدمة.

``` mermaid
flowchart LR
    subgraph SOURCES["Telemetry Sources"]
        EP["Monitored Endpoints"]
        NET["Network Traffic"]
    end

    subgraph COLLECTION["Collection & Detection Layer"]
        AG["Wazuh Agents"]
        FW["OPNsense"]
        SUR["Suricata IDS"]
        WZ["Wazuh SIEM"]
    end

    subgraph AUTOMATION["Triage & Orchestration Layer"]
        WH["Wazuh-to-Shuffle Webhook"]
        SH["Shuffle SOAR"]
        ML["Python ML Service"]
        IF["Isolation Forest"]
    end

    subgraph RESPONSE["Response Layer"]
        DEC["Decision / Approval Logic"]
        ACT["Approved Response Actions"]
        AUD["Execution / Audit Records"]
    end

    EP --> AG --> WZ
    NET --> FW --> SUR
    SUR -->|"Selected EVE events"| WZ
    WZ -->|"Generated alerts"| WH --> SH
    SH <--> ML
    ML --> IF
    SH --> DEC --> ACT
    ACT --> AUD
```

## 3.1 شرح تدفق البيانات

1.  **مصادر البيانات:** أجهزة الاختبار، مثل Windows وربما Linux، إضافة
    إلى حركة الشبكة بين شبكات المختبر.
2.  **جمع بيانات الأجهزة:** Wazuh Agent على الجهاز المراقَب يرسل بياناته
    إلى Wazuh Manager.
3.  **مراقبة الشبكة:** Suricata تعمل على OPNsense وتراقب الواجهات التي
    نحددها. الأحداث التي نختارها تُرسل إلى Wazuh.
4.  **التحليل والتنبيه:** Wazuh يستقبل البيانات ويعالجها وفق الـDecoders
    والـRules المتاحة أو المخصصة. ليس كل سجل خام يتحول تلقائياً إلى
    Alert.
5.  **التكامل:** التنبيهات التي تحقق شروط التكامل تُرسل من Wazuh إلى
    Shuffle عبر Webhook.
6.  **الفرز الذكي:** Shuffle يستدعي خدمة Python عند الحاجة، والخدمة
    تستخدم Isolation Forest لإنتاج تقييم مساعد.
7.  **القرار والاستجابة:** Workflow يقرر الخطوة التالية وفق شروط محددة.
    أي إجراء مؤثر يجب أن يكون ضمن نطاق المختبر ومسموحاً به، مع تسجيل
    النتيجة.

## 3.2 التمييز بين Event وAlert

من الضروري عدم استخدام المصطلحات كأنها شيء واحد:

-   **Raw event / log:** سجل أو حدث وارد من مصدر مثل Suricata أو Wazuh
    Agent.
-   **Suricata alert event:** حدث من نوع `alert` أصدرته Suricata نتيجة
    قاعدة كشف.
-   **Wazuh alert:** تنبيه أنشأه Wazuh بعد معالجة سجل وفق Decoder وRule.

قد تستقبل Wazuh سجلات Suricata دون أن تتحول كلها إلى تنبيهات. لذلك يجب
تحديد أنواع أحداث EVE التي نريد جمعها، ثم اختبار فكّها وقواعد التنبيه
المناسبة.

# 4. التصميم الوظيفي وتدفق التكامل

``` mermaid
sequenceDiagram
    participant E as Windows/Linux Endpoint
    participant A as Wazuh Agent
    participant W as Wazuh Manager
    participant S as Suricata on OPNsense
    participant H as Shuffle
    participant M as Python ML API
    participant R as Response Target

    E->>A: Endpoint telemetry
    A->>W: Agent events
    S->>W: Selected EVE JSON events
    W->>W: Decode, evaluate rules, generate alerts
    W->>H: Alert webhook (configured alerts)
    H->>M: Submit alert features
    M->>M: Isolation Forest scoring
    M-->>H: Score / classification result
    H->>H: Workflow decision
    H->>R: Approved response action
    H->>H: Record workflow outcome
```

## 4.1 تكامل Wazuh مع Shuffle

القرار المعماري هو اعتماد فكرة **Webhook Integration** بين Wazuh
وShuffle.

لكن تفاصيل التكامل التالية لا تُعد نهائية بعد:

-   عنوان Webhook الفعلي.
-   مستوى التنبيهات الذي سيُرسل.
-   شكل الـPayload الفعلي.
-   هل سنرسل كل تنبيهات Wazuh أم مجموعة محددة؟
-   طريقة التعامل مع فشل الاتصال أو تكرار التنبيه.
-   آلية توثيق الطلب وحماية نقطة الاستقبال.

سنثبت هذه التفاصيل عند اختيار الإصدارات وطريقة النشر، ثم نختبر التكامل
بتنبيه معروف قبل بناء Workflows كاملة.

## 4.2 دور Isolation Forest

Isolation Forest جزء مساعد في مسار الفرز، وليس بديلاً عن Wazuh أو
Suricata.

-   Wazuh وSuricata مسؤولان عن جمع/تحليل الأحداث وفق قواعدهما وآليات
    الكشف.
-   خدمة Python تستقبل مجموعة Features مناسبة من التنبيه أو الحدث.
-   Isolation Forest ينتج درجة أو نتيجة تساعد في ترتيب الأولوية أو تمييز
    السلوك غير المعتاد.
-   نتيجة النموذج لا ينبغي أن تتحول وحدها إلى استجابة خطرة دون قواعد
    قرار وحدود واضحة.

ما زال يلزم تحديد Features، وطريقة تجهيز البيانات، وكيفية تدريب/تهيئة
النموذج، ومقاييس تقييمه في مرحلة لاحقة.

# 5. تصميم الشبكات (Network Segmentation Design)

اعتمدنا فصل المختبر إلى شبكات منطقية مستقلة. الهدف هو تقليل الاتصال غير
الضروري، والتحكم في المسارات، وضمان أن حركة المرور بين الشبكات تمر عبر
OPNsense حتى تتمكن قواعد الجدار الناري وSuricata من التعامل معها.

## 5.1 الشبكات المعتمدة

  -----------------------------------------------------------------------
  Proxmox Bridge    اسم الشبكة        الغرض             الأجهزة الرئيسية
  ----------------- ----------------- ----------------- -----------------
  `vmbr0`           Management        إدارة Proxmox     Proxmox Host /
                    Network                             Administrator
                                                        access

  `vmbr1`           Attacker LAN      شبكة جهاز المهاجم Kali + OPNsense
                                                        interface

  `vmbr2`           Target LAN        شبكة الأجهزة      Windows /
                                      المستهدفة         optional Linux +
                                                        OPNsense
                                                        interface

  `vmbr3`           SOC LAN           شبكة خدمات        SOC VM + OPNsense
                                      المراقبة          interface
  -----------------------------------------------------------------------

## 5.2 رسم تقسيم الشبكات

``` mermaid
flowchart TB
    ADMIN["Administrator"]
    NIC0["Physical NIC 0"]
    NIC1["Physical NIC 1 - Reserved"]

    subgraph HOST["Proxmox Host"]
        B0["vmbr0 - Management"]
        B1["vmbr1 - Attacker LAN"]
        B2["vmbr2 - Target LAN"]
        B3["vmbr3 - SOC LAN"]

        K["Kali VM"]
        W["Windows Target VM"]
        L["Optional Linux Endpoint"]
        O["OPNsense VM"]
        SOC["SOC Infrastructure VM"]

        K --- B1
        W --- B2
        L --- B2
        O --- B1
        O --- B2
        O --- B3
        SOC --- B3
    end

    ADMIN --> NIC0 --> B0
    NIC1 -. "Reserved for future use" .-> HOST
```

## 5.3 لماذا فصلنا الشبكات؟

-   **Management:** حتى لا تكون إدارة الـHypervisor جزءاً من شبكات الهجوم
    والاختبار.
-   **Attacker:** لعزل جهاز تنفيذ سيناريوهات الهجوم عن الأجهزة الأخرى
    افتراضياً.
-   **Target:** لتجميع الأجهزة التي نراقبها في شبكة مستقلة.
-   **SOC:** لعزل خدمات المراقبة والتحليل والأتمتة عن شبكة المهاجم
    والأهداف.

هذا الفصل لا يعني أن كل شبكة لا يمكنها التواصل مع الأخرى مطلقاً؛ OPNsense
هو نقطة التوجيه والتحكم. نحدد لاحقاً قواعد Firewall دقيقة تسمح فقط
بالاتصالات المطلوبة.

## 5.4 حدود الرؤية الشبكية

هذه نقطة أساسية يجب ذكرها في التقرير:

-   الحركة **بين شبكات فرعية مختلفة** والمارة عبر OPNsense يمكن مراقبتها
    على الواجهات المناسبة.
-   الحركة بين جهازين داخل **نفس الشبكة الفرعية / نفس Layer 2 segment**
    قد تمر مباشرة عبر الـBridge ولا تمر عبر OPNsense.
-   لذلك لا ندّعي أن Suricata ترى كل حركة الشبكة في المختبر. نطاق الرؤية
    المضمون في التصميم هو الحركة المارة عبر OPNsense، مع التحقق من ذلك
    عملياً.

إذا احتجنا مستقبلاً رؤية حركة داخل نفس الشبكة، سنحتاج تصميماً إضافياً مثل
Network TAP / SPAN أو تغييراً في الـTopology، وليس افتراض أن OPNsense
يراها تلقائياً.

# 6. تصميم OPNsense وSuricata

## 6.1 وظيفة OPNsense

OPNsense سيكون VM مستقلاً، ويعمل كـ:

-   Router بين Attacker وTarget وSOC networks.
-   Firewall لتطبيق سياسة الاتصال.
-   Host لإضافة Suricata Plugin ومراقبة واجهات الشبكة المختارة.

## 6.2 وظيفة Suricata ومكانها

القرار الحالي هو تشغيل Suricata كـ **Plugin داخل OPNsense** بدلاً من
إنشاء Suricata VM مستقلة.

الأسباب التصميمية: - تقليل عدد الـVMs والخدمات التي يجب إدارتها على
السيرفر الحالي. - وجود Suricata عند نقطة عبور الشبكات التي يمر عبرها
الترافيك بين الـSubnets. - جعل إعداد المراقبة قريباً من إعدادات التوجيه
والجدار الناري.

## 6.3 وضع التشغيل الأولي

سنبدأ بوضع:

**IDS / Detection Only**

وليس IPS / Inline Blocking.

السبب: نريد في البداية مراقبة الهجمات ورؤية الأحداث والتأكد من وصولها
إلى Wazuh، دون أن تقوم Suricata بحجب الترافيك قبل أن نتمكن من تقييم مسار
الكشف والاستجابة. كما أن الحجب المبكر قد يغيّر نتيجة سيناريو الاختبار.

هذا لا يمنع دراسة IPS لاحقاً، لكنه ليس وضع البداية المعتمد.

## 6.4 الواجهات التي نريد مراقبتها

التصميم المقترح أن تراقب Suricata واجهتي Attacker وTarget الداخليتين حتى
نتمكن من رؤية الترافيك المار بينهما عبر OPNsense.

لكن يجب اختبار: - هل تصل الحزم المتوقعة إلى واجهة Attacker؟ - هل تظهر
أيضاً على واجهة Target؟ - هل ينتج عن المراقبة على الواجهتين أحداث
مكررة؟ - أي واجهة أو مجموعة واجهات تعطي رؤية كافية دون تضخيم البيانات؟

لا نعتبر عدم التكرار أو الرؤية المزدوجة حقيقة مؤكدة قبل الاختبار.

## 6.5 إثبات أن Suricata ترى الترافيك

سنستخدم سلسلة تحقق عملية:

1.  توليد حركة معروفة بين جهازين في شبكتين مختلفتين.
2.  استخدام Packet Capture في OPNsense على الواجهة المعنية للتأكد من
    مرور الحزم.
3.  التحقق من إحصاءات Suricata وعدادات الحزم.
4.  فحص EVE JSON والتأكد من ظهور الحدث المتوقع.
5.  التحقق من وصول السجل إلى Wazuh.
6.  التحقق من أن Wazuh فكّ السجل وأنتج Alert عند انطباق Rule.

نجاح خطوة لا يعني تلقائياً نجاح الخطوة التالية؛ يجب اختبار كل مرحلة
منفصلة.

# 7. تصميم استضافة خدمات SOC (SOC Deployment Architecture)

## 7.1 قرار الاستضافة الحالي

سنبدأ بـ **Ubuntu Server VM مخصصة لخدمات SOC** على Proxmox.

داخل هذه الـVM سنستخدم Docker / Docker Compose للخدمات التي تدعم النشر
بالحاويات.

التقسيم المنطقي المقترح:

  Service           طريقة الاستضافة المقترحة   الملاحظات
  ----------------- -------------------------- ------------------------
  Ubuntu Server     VM على Proxmox             نظام استضافة خدمات SOC
  Wazuh Manager     ضمن Wazuh deployment       يستقبل ويعالج الأحداث
  Wazuh Indexer     ضمن Wazuh deployment       الفهرسة والتخزين
  Wazuh Dashboard   ضمن Wazuh deployment       واجهة العرض
  Shuffle           Docker-based deployment    SOAR workflows
  Python ML API     Container مستقلة           واجهة خدمة النموذج

مهم: مكونات Wazuh Stack ليست Container واحدة بالضرورة. طريقة النشر
الفعلية يجب أن تتبع ملفات وإرشادات Wazuh الرسمية للإصدار الذي سنختاره.

## 7.2 لماذا VM مخصصة للـSOC؟

-   فصل خدمات SOC عن أجهزة الهجوم والأهداف.
-   وجود نقطة مركزية لإدارة خدمات المراقبة والأتمتة.
-   سهولة أخذ نسخة احتياطية أو نقل بيئة SOC لاحقاً.
-   جعل انتقال SOC إلى سيرفر فيزيائي مستقل مستقبلاً أقل تغييراً في التصميم
    المنطقي.

## 7.3 لماذا Docker / Compose؟

Docker يساعد على تنظيم الخدمات وإصداراتها وشبكاتها وVolumes الخاصة بها،
ويسهّل إعادة نشرها ونقل تعريفاتها.

لكن Docker **لا يلغي احتياج الخدمات للموارد**، ولا يجعل Wazuh أو Indexer
خفيفين تلقائياً. يجب حساب CPU وRAM وStorage على مستوى الـVM
والـContainers.

## 7.4 ما الذي لا نضيفه الآن؟

الأدوات مثل OpenCTI وDFIR-IRIS ظهرت في مثال تكامل خارجي، لكنها ليست جزءاً
ضرورياً من النسخة الحالية لمجرد ظهورها في المقال.

قرارنا هو تأجيل أي منصة إضافية إلى أن: - نحدد وظيفة مطلوبة لا تغطيها
الأدوات الحالية. - نثبت أنها تضيف قيمة واضحة لأهداف المشروع. - نتحقق من
موارد السيرفر وقدرتنا على إدارتها وتقييمها.

# 8. تصميم تدفق Suricata إلى Wazuh

هذه نقطة تحتاج عناية لأن مكان Suricata عندنا هو OPNsense، وليس Ubuntu
endpoint عادي.

## 8.1 ما الذي لا ينطبق مباشرة؟

بعض الشروحات تقترح إعداد Wazuh Agent لمراقبة ملف محلي مثل `eve.json`
باستخدام `localfile`. هذا الأسلوب يفترض أن الملف موجود على الجهاز الذي
يعمل عليه الـAgent أو أن المسار متاح له.

في تصميمنا، Suricata تعمل داخل OPNsense، بينما Wazuh موجود على SOC VM
منفصلة. لذلك لا نفترض أن تعليمات مراقبة ملف محلي على Linux Agent يمكن
نسخها كما هي.

## 8.2 الاتجاه المعماري

المطلوب هو نقل أحداث Suricata من OPNsense إلى Wazuh عبر شبكة SOC.

``` mermaid
flowchart LR
    TRAFFIC["Observed Network Traffic"] --> SUR["Suricata on OPNsense"]
    SUR --> EVE["EVE JSON Events"]
    EVE --> FWD["Remote Forwarding / Relay Path"]
    FWD --> WZ["Wazuh Ingestion"]
    WZ --> DEC["Decoder"]
    DEC --> RULE["Wazuh Rules"]
    RULE --> ALERT["Wazuh Alert"]
```

## 8.3 ما زال يحتاج تحققاً

قبل التنفيذ يجب التحقق من الطريقة التي يدعمها إصدار OPNsense / Suricata
المختار لإرسال EVE JSON عن بعد، وهل النقل يحافظ على بنية JSON بالشكل
الذي نحتاجه.

لا نفترض أن أي Syslog forwarding يحافظ تلقائياً على EVE JSON كاملاً أو
يجعله قابلاً للتحليل دون تعديل.

قد نحتاج إلى: - إعداد Remote Logging مناسب. - Relay / Forwarder إذا لزم
الأمر. - Decoder مخصص في Wazuh. - Rules مخصصة لأحداث Suricata التي نريد
تحويلها إلى Alerts.

يجب اختبار عينة حقيقية من الرسالة الواصلة إلى Wazuh، وليس الاعتماد على
مثال عام من الإنترنت.

## 8.4 قواعد Wazuh

-   لا نعدل ملفات القواعد الافتراضية مباشرة دون حاجة.
-   نفضّل وضع Decoders وRules المخصصة في المسارات المخصصة لذلك وفق إصدار
    Wazuh.
-   نختبر السجلات باستخدام `wazuh-logtest`.
-   نبدأ بمجموعة أحداث محدودة ومفهومة، ثم نوسعها عند وجود مبرر.

# 9. التصميم الفيزيائي الأول: سيرفر واحد حالياً

`<mark>`{=html}هذا هو تصميم البداية المعتمد للتخطيط
والتنفيذ.`</mark>`{=html}

## 9.1 الموارد الفيزيائية المتاحة

  العنصر             المتاح حالياً
  ------------------ ---------------
  Physical Servers   1
  RAM                32 GB
  Storage            1 TB
  Hypervisor         Proxmox VE
  Physical NICs      NIC 0 + NIC 1

التفاصيل الدقيقة لتقسيم القرص والموارد بين الـVMs لم تُحسم بعد.

## 9.2 توزيع الـVMs المقترح

  VM     الدور                           النظام
  ------ ------------------------------- ----------------------------
  VM 1   SOC Infrastructure              Ubuntu Server
  VM 2   Routing / Firewall / IDS host   OPNsense + Suricata Plugin
  VM 3   Attacker                        Kali Linux
  VM 4   Monitored Endpoint              Windows
  VM 5   Optional Endpoint               Linux (اختياري/مؤجل)

## 9.3 الرسم الفيزيائي والمنطقي

``` mermaid
flowchart TB
    ADMIN["Administrator"]
    NIC0["Physical NIC 0"]
    NIC1["Physical NIC 1 - Reserved"]

    subgraph SERVER1["PHYSICAL SERVER 1 - 32 GB RAM / 1 TB"]
        subgraph PVE["Proxmox VE"]
            B0["vmbr0 - Management"]
            B1["vmbr1 - Attacker LAN"]
            B2["vmbr2 - Target LAN"]
            B3["vmbr3 - SOC LAN"]

            subgraph SOCVM["VM 1 - SOC Infrastructure"]
                UB["Ubuntu Server"]
                subgraph DOCKER["Docker / Docker Compose"]
                    WZ["Wazuh Stack"]
                    SH["Shuffle SOAR"]
                    ML["Python ML API"]
                end
            end

            subgraph FWVM["VM 2 - OPNsense"]
                OP["OPNsense Firewall / Router"]
                SU["Suricata Plugin - IDS"]
                OP --- SU
            end

            KA["VM 3 - Kali Linux"]
            WI["VM 4 - Windows Target"]
            LI["VM 5 - Optional Linux Endpoint"]
        end
    end

    ADMIN --> NIC0 --> B0
    NIC1 -. "Reserved" .-> PVE

    KA --- B1
    WI --- B2
    LI --- B2

    OP --- B1
    OP --- B2
    OP --- B3
    SOCVM --- B3
```

## 9.4 شرح الرسم

-   `NIC 0` مخصصة لاتصال إدارة Proxmox عبر `vmbr0`.
-   `NIC 1` غير مستخدمة في تصميم البداية، ونحتفظ بها لاحتمال استخدامها
    في الربط الفيزيائي مستقبلاً.
-   `vmbr1` و`vmbr2` و`vmbr3` هي Internal Proxmox Bridges ولا تحتاج كل
    واحدة منها إلى Physical NIC.
-   OPNsense VM تحتاج ثلاث واجهات افتراضية داخلية، واحدة لكل شبكة:
    Attacker وTarget وSOC.
-   SOC VM متصلة بشبكة SOC فقط وفق التصميم الحالي.
-   Kali متصلة بشبكة Attacker.
-   Windows متصل بشبكة Target.
-   Linux Endpoint اختياري ويمكن تأجيله إذا ضغطت الموارد.

**ملاحظة:** الرسم يوضح الربط المنطقي، وليس خريطة نهائية لمنافذ الشبكة أو
عناوين IP. سنحدد تلك التفاصيل في جدول منفصل.

# 10. التصميم الفيزيائي الثاني: التوسع إلى سيرفرين

## 10.1 الهدف من التوسع

عند توفر سيرفر فيزيائي ثانٍ، يمكن نقل استضافة SOC إلى جهاز مستقل، مع
إبقاء أجهزة المختبر على السيرفر الأول.

هذا التغيير لا يتطلب إعادة تصميم منطق النظام إذا حافظنا على فصل الخدمات
والإعدادات والبيانات عن افتراضات مكان الاستضافة.

## 10.2 توزيع المسؤوليات

  -----------------------------------------------------------------------
  Physical Server         المسؤولية               المكونات
  ----------------------- ----------------------- -----------------------
  Server 1                Lab Infrastructure      Proxmox, OPNsense,
                                                  Suricata, Kali,
                                                  Windows, optional Linux

  Server 2                SOC Infrastructure      Proxmox, Ubuntu SOC VM,
                                                  Wazuh, Shuffle, Python
                                                  ML API
  -----------------------------------------------------------------------

## 10.3 الرسم المستقبلي

``` mermaid
flowchart TB
    subgraph MGMT["Management Network"]
        ADMIN["Administrator"]
        MSW["Management Switch / Network"]
    end

    ADMIN --> MSW

    subgraph S1["PHYSICAL SERVER 1 - LAB"]
        P1["Proxmox VE"]
        P1N0["NIC 0 - Management"]
        P1N1["NIC 1 - SOC Uplink"]
        P1B1["vmbr1 - Attacker LAN"]
        P1B2["vmbr2 - Target LAN"]
        P1B3["vmbr3 - SOC LAN"]

        OP["OPNsense VM"]
        SU["Suricata Plugin - IDS"]
        KA["Kali VM"]
        WI["Windows VM"]
        LI["Optional Linux VM"]

        OP --- SU
        OP --- P1B1
        OP --- P1B2
        OP --- P1B3
        KA --- P1B1
        WI --- P1B2
        LI --- P1B2
        P1 --- P1N0
        P1 --- P1N1
    end

    subgraph S2["PHYSICAL SERVER 2 - SOC"]
        P2["Proxmox VE"]
        P2N0["NIC 0 - Management"]
        P2N1["NIC 1 - SOC Uplink"]
        P2B3["vmbr3 - SOC LAN"]
        SOC["SOC Infrastructure VM"]
        UB["Ubuntu Server"]
        WZ["Wazuh Stack"]
        SH["Shuffle"]
        ML["Python ML API"]

        SOC --- UB
        UB --- WZ
        UB --- SH
        UB --- ML
        SOC --- P2B3
        P2 --- P2N0
        P2 --- P2N1
    end

    MSW --- P1N0
    MSW --- P2N0

    P1N1 --- VLAN["Dedicated SOC VLAN / Physical Link"]
    VLAN --- P2N1
```

## 10.4 نقطة هندسية مهمة: Proxmox Bridges محلية

`vmbr3` على Server 1 و`vmbr3` على Server 2 ليسا شبكة مشتركة تلقائياً. اسم
الـBridge قد يتكرر، لكن كل Bridge تنتمي إلى Proxmox Host الذي أنشأها.

لربط شبكة SOC بين السيرفرين نحتاج وسيطاً فيزيائياً، مثل:

**الخيار المقترح:** Managed Switch مع VLAN مخصصة ومعزولة لشبكة SOC.\
**بديل ممكن:** Ethernet link مباشر بين السيرفرين إذا كان مناسباً للتصميم.

في هذا السيناريو: - نربط NIC 1 في Server 1 وNIC 1 في Server 2 بشبكة
SOC. - نضبط الـBridge على كل Host لتصل الشبكة الافتراضية إلى ذلك الاتصال
الفيزيائي. - لا نمد Attacker LAN وTarget LAN إلى Server 2؛ المطلوب ربط
SOC LAN فقط. - نراجع قواعد Firewall وعناوين IP بعد النقل.

وجود Managed Switch أو كابل مباشر، وطريقة إعداد VLAN/Trunk، تفاصيل
مستقبلية تحتاج تأكيداً حسب المعدات المتاحة.

## 10.5 ما الذي يتغير وما الذي يبقى ثابتاً؟

  العنصر                          عند الانتقال إلى سيرفرين
  ------------------------------- --------------------------
  Logical System Architecture     يبقى
  Wazuh / Shuffle / ML roles      تبقى
  Detection & Response Workflow   يبقى منطقياً
  Lab VMs                         تبقى على Server 1
  SOC VM hosting                  تنتقل إلى Server 2
  Physical networking             يتغير
  SOC network uplink              يضاف
  IP / firewall configuration     قد يتغير ويحتاج مراجعة
  Resource allocation             يعاد ضبطه حسب السيرفرين

لتسهيل النقل، نحافظ على ملفات Compose والإعدادات والـVolumes والنسخ
الاحتياطية موثقة، ونفصل الإعدادات المتغيرة مثل عناوين الشبكة عن تعريف
الخدمات قدر الإمكان. النقل نفسه يحتاج خطة Backup/Restore واختباراً، ولا
نفترض أن كل شيء سينتقل دون تعديل.

# 11. قرارات التصميم (Design Decision Register)

الجدول التالي يسجل القرارات الحالية. كلمة **معتمد** تعني أننا اتفقنا
عليه كاتجاه تصميمي، ولا تعني أن كل إعداد تقني تفصيلي تم اختباره.

  -----------------------------------------------------------------------
  ID                القرار            الحالة            السبب / الملاحظة
  ----------------- ----------------- ----------------- -----------------
  DD-01             البدء بسيرفر      معتمد             نستفيد من الموارد
                    فيزيائي واحد                        المتاحة ولا نؤجل
                                                        المشروع بانتظار
                                                        سيرفر ثانٍ

  DD-02             الاحتفاظ بتصميم   معتمد             تسهيل التوسع دون
                    قابل لفصل Lab                       تغيير المنطق
                    وSOC مستقبلاً                        الأساسي

  DD-03             استضافة خدمات SOC معتمد             فصل خدمات SOC عن
                    في Ubuntu Server                    أجهزة الهجوم
                    VM مخصصة                            والأهداف

  DD-04             استخدام Docker /  معتمد مبدئياً      تنظيم النشر
                    Compose للخدمات                     والإعدادات وتسهيل
                    التي تدعم ذلك                       النقل؛ مع التزام
                                                        طريقة النشر
                                                        الرسمية لكل أداة

  DD-05             تشغيل OPNsense في معتمد             نقطة توجيه وفصل
                    VM مستقلة                           وتحكم في الشبكات

  DD-06             تشغيل Suricata    معتمد             تقليل عدد الـVMs
                    كـOPNsense Plugin                   ومراقبة الحركة
                                                        عند نقطة التوجيه

  DD-07             البدء بوضع IDS /  معتمد             مراقبة الهجمات
                    Detection Only                      دون حجبها قبل
                                                        اختبار مسار الكشف
                                                        والاستجابة

  DD-08             فصل Attacker      معتمد             العزل والتحكم في
                    وTarget وSOC إلى                    الاتصالات
                    شبكات مستقلة                        

  DD-09             فصل Proxmox       معتمد             حماية إدارة
                    Management عن                       الـHypervisor
                    شبكات المختبر                       

  DD-10             استخدام `vmbr0`   معتمد             تسمية وتقسيم
                    للإدارة و`vmbr1`                    واضحان للشبكات
                    للمهاجم و`vmbr2`                    الافتراضية
                    للهدف و`vmbr3`                      
                    للـSOC                              

  DD-11             إبقاء NIC 1       معتمد حالياً       احتمال استخدامها
                    محجوزة في تصميم                     مستقبلاً لربط SOC
                    السيرفر الواحد                      بين سيرفرين

  DD-12             جعل OPNsense يربط معتمد             التحكم في الاتصال
                    شبكات Attacker                      بين الشبكات
                    وTarget وSOC                        

  DD-13             مراقبة Suricata   مقترح يحتاج       لتحسين رؤية
                    لواجهتي Attacker  اختبار            الترافيك المار
                    وTarget مبدئياً                      عبر OPNsense
                                                        والتحقق من
                                                        التكرار

  DD-14             إرسال أحداث       هدف تصميمي معتمد؛ نحتاج مساراً يحافظ
                    Suricata إلى      آلية النقل تحتاج  على بيانات الحدث
                    Wazuh             تحقق              ويتيح تحليلها

  DD-15             تكامل Wazuh مع    معتمد كاتجاه      تفاصيل URL
                    Shuffle عبر                         وPayload ومستوى
                    Webhook                             التنبيه ستُختبر

  DD-16             استخدام Isolation معتمد كاتجاه      توفير تقييم مساعد
                    Forest عبر Python                   للتنبيهات ضمن
                    service                             مسار SOAR

  DD-17             تأجيل OpenCTI     معتمد حالياً       لا نضيف تعقيداً أو
                    وDFIR-IRIS وأدوات                   استهلاك موارد دون
                    إضافية                              حاجة مثبتة

  DD-18             اعتبار الحركة بين معتمد كحد تصميمي  الحركة داخل نفس
                    الشبكات المارة                      Layer 2 لا يُضمن
                    عبر OPNsense نطاق                   مرورها عبر
                    الرؤية الأساسي                      OPNsense

  DD-19             استخدام Managed   خيار مستقبلي مفضل ربط SOC LAN بين
                    Switch مع SOC                       المضيفين؛ يعتمد
                    VLAN عند فصل                        على المعدات
                    السيرفرين                           المتاحة
  -----------------------------------------------------------------------

# 12. ما الذي حُسم وما الذي لم يُحسم؟

## 12.1 حُسم على مستوى التصميم

-   البدء بسيرفر واحد.
-   تصميم قابل للتوسع إلى سيرفرين.
-   SOC VM منفصلة عن VMs الخاصة بالهجوم والأهداف.
-   OPNsense VM مستقلة.
-   Suricata Plugin داخل OPNsense.
-   وضع Suricata الأولي IDS / Detection Only.
-   أربع شبكات: Management وAttacker وTarget وSOC.
-   أسماء Proxmox Bridges: `vmbr0` إلى `vmbr3`.
-   استخدام Docker / Compose للخدمات المناسبة داخل SOC VM.
-   اعتماد Wazuh → Shuffle Webhook كاتجاه تكامل.
-   استخدام Python / Isolation Forest كخدمة مستقلة منطقياً.
-   تأجيل المنصات الإضافية غير الضرورية.

## 12.2 لم يُحسم بعد ويحتاج قراراً أو اختباراً

1.  **VM Resource Allocation:** عدد vCPU وRAM وDisk لكل VM، مع ترك موارد
    كافية لـProxmox.
2.  **Network Addressing:** عناوين IP النهائية، Gateways، وDNS.
3.  **Firewall Policy:** مصفوفة الاتصالات والمنافذ المسموحة بين الشبكات.
4.  **OPNsense Interface Mapping:** ربط كل Virtual NIC بالشبكة المقابلة
    وتأكيد الإعداد.
5.  **Suricata Interface Selection:** هل نراقب الواجهتين معاً أم نختار
    واجهة واحدة بعد اختبار الرؤية والتكرار؟
6.  **Suricata-to-Wazuh Transport:** طريقة نقل EVE JSON من OPNsense إلى
    SOC والتحقق من سلامة الرسالة.
7.  **Wazuh Decoders / Rules:** الأحداث التي سنحللها والقواعد اللازمة
    لإنتاج Alerts مفيدة.
8.  **Wazuh / Shuffle Versions:** الإصدارات وملفات النشر الرسمية
    المتوافقة.
9.  **Webhook Configuration:** عنوان الاستقبال والـPayload ومستوى
    التنبيهات.
10. **ML Design:** Features، إعداد النموذج، طريقة التقييم وحدود القرار.
11. **Response Actions:** الإجراءات التي يسمح بها المشروع، وكيفية
    اعتمادها وتسجيلها.
12. **Future physical link:** توفر Managed Switch/VLAN أو إمكانية الربط
    المباشر بين السيرفرين.

# 13. خطة التحقق قبل اعتبار التصميم جاهزاً للتنفيذ

هذه قائمة تحقق تصميمية/اختبارية، وليست خطوات تثبيت تفصيلية:

-   [ ] مراجعة قدرة السيرفر الحالي على تشغيل الـVMs والخدمات ضمن 32 GB
    RAM و1 TB Storage.
-   [ ] إعداد جدول vCPU/RAM/Disk لكل VM.
-   [ ] إعداد مخطط IP Addressing.
-   [ ] إعداد Firewall Matrix بين Management وAttacker وTarget وSOC.
-   [ ] التأكد من أن Kali لا تصل إلى SOC مباشرة إلا عبر مسارات مصرح بها.
-   [ ] التأكد من أن Windows يستطيع الوصول إلى Wazuh Manager عبر المنافذ
    المطلوبة.
-   [ ] التأكد من أن OPNsense يستطيع إرسال أحداث Suricata إلى SOC.
-   [ ] اختبار Packet Capture على واجهات OPNsense أثناء توليد حركة
    معروفة.
-   [ ] التحقق من Suricata packet counters وEVE JSON.
-   [ ] التحقق من وصول EVE event إلى Wazuh وفكّه بشكل صحيح.
-   [ ] التحقق من توليد Wazuh Alert لحدث اختباري معروف.
-   [ ] اختبار Webhook من Wazuh إلى Shuffle.
-   [ ] اختبار طلب Shuffle إلى Python ML API واستلام النتيجة.
-   [ ] التأكد من تسجيل نتيجة الـWorkflow وأي استجابة تم تنفيذها.

# 14. الخطوة التالية

بعد تثبيت هذا المرجع، الخطوة التالية المتفق عليها هي إعداد وثيقة:

## VM Resource Allocation & Network Addressing Table

وستشمل لكل VM: - الاسم والدور. - نظام التشغيل. - عدد vCPU. - RAM. -
Disk. - عدد واجهات الشبكة. - Proxmox Bridge لكل واجهة. - IP Address
وSubnet Mask. - Default Gateway. - الخدمات والمنافذ المطلوبة.

بعدها ننتقل إلى **Firewall Rules / Port Matrix** ثم نراجع Data Flow
والموارد والقياسات قبل بدء التنفيذ.

------------------------------------------------------------------------

**خلاصة التصميم:** نبدأ ببنية افتراضية على سيرفر واحد، مع فصل واضح بين
الإدارة والمهاجم والهدف والـSOC. OPNsense يتحكم في التوجيه بين الشبكات
ويستضيف Suricata في وضع IDS. Wazuh يجمع بيانات الأجهزة وأحداث الشبكة
ويولد التنبيهات، ثم يرسل التنبيهات المختارة إلى Shuffle، الذي يتكامل مع
خدمة Python/Isolation Forest للمساعدة في الفرز واتخاذ خطوات استجابة
محددة. ونحافظ على إمكانية نقل خدمات SOC إلى سيرفر مستقل مستقبلاً دون
تغيير منطق النظام، مع إعادة ضبط الربط الفيزيائي والشبكي والموارد حسب
الحاجة.
