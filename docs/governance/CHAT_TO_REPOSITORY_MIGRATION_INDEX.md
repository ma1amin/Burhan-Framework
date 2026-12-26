# فهرس نقل مخرجات المحادثات إلى المستودع | Chat-to-Repository Migration Index

**المعرف:** MRI-001  
**الإصدار:** 0.6  
**تاريخ الإنشاء:** 2026-12-25  
**آخر تحديث:** 2026-12-26  
**الحالة:** قيد التنفيذ.

## 1. الغرض

يستخدم هذا الفهرس لضبط نقل ما سبق مناقشته واعتماده في محادثات مشروع بُرهان إلى GitHub. وجود ملخص أو عنوان في المستودع لا يعني أن النص التفصيلي الأصلي قد نُقل بالكامل.

## 2. السجلات المركزية

| المخرج | مسار GitHub | حالة النقل |
|---|---|---|
| Master Project Register | `docs/governance/MASTER_PROJECT_REGISTER.md` | إصدار 0.7 منشور؛ المطابقة التاريخية مستمرة |
| Cross-Reference Map | `docs/governance/CROSS_REFERENCE_MAP.md` | إصدار 0.2 منشور؛ العلاقات الوظيفية موثقة، ومصفوفة الأدبيات التفصيلية مستمرة |
| Vision & Analysis Brief | `docs/governance/VISION_ANALYSIS_BRIEF.md` | إصدار 0.2 منشور؛ المطابقة التاريخية مستمرة |
| Internal Review Checklist | `docs/governance/INTERNAL_REVIEW_CHECKLIST.md` | إصدار 0.2 منشور؛ المطابقة التاريخية مستمرة |
| Preventive Review Knowledge Base | `docs/governance/PREVENTIVE_REVIEW_KNOWLEDGE_BASE.md` | إصدار 0.2 منشور؛ المطابقة التاريخية مستمرة |
| Register Recovery Log | `docs/governance/REGISTER_RECOVERY_LOG.md` | إصدار 0.5 منشور |
| Approval Register | `docs/governance/APPROVAL_REGISTER.md` | إصدار 0.4 منشور |
| Decision Log | `docs/governance/DECISION_LOG.md` | إصدار تأسيسي 0.1 منشور |
| Records & Governance Index | `docs/governance/RECORDS_AND_GOVERNANCE.md` | إصدار تأسيسي 0.1 منشور |
| Migration Index | `docs/governance/CHAT_TO_REPOSITORY_MIGRATION_INDEX.md` | إصدار 0.6 منشور |

## 3. معمارية الطبقات والكتالوجات الوظيفية

| المخرج | الحالة المعتمدة | حالة GitHub |
|---|---|---|
| Layer 1 \| Part 1 | ست وظائف؛ Integrated Functional Specification v1.0 Approved and Closed؛ Research Traceability Completed | المواصفة المتكاملة وتقرير التحقق البحثي والكتالوج منشورة؛ مطابقة بيانات المراجع مستمرة |
| Layer 2 \\| Part 2 | خمس وظائف؛ Integrated Functional Specification v1.0 Approved and Closed؛ Research Verification Completed مع أربع ملاحظات محفوظة | المواصفة المتكاملة والكتالوج منشوران؛ المطابقة الببليوغرافية والملاحظات الأربع مستمرة |
| Layer 3 | خمس وظائف؛ المواصفات v1.0 Approved and Closed | كتالوج الوظائف والحدود منشور؛ المواصفات التفصيلية لم تنقل |
| Layer 4 | خمس وظائف؛ Integrated Functional Review Approved and Closed | كتالوج الوظائف والقرارات الرئيسية منشور؛ المواصفات التفصيلية لم تنقل |
| Layer 5 | سبع وظائف؛ المواصفات الوظيفية والتكاملية v1.0 Approved and Closed | كتالوج الوظائف والسجلات والمراجعة التكاملية منشورة؛ المواصفات التفصيلية لم تنقل كاملة |

### 3.1 استعادة المواصفات التفصيلية لـLayer 1

بعد استلام سجل المحادثة الكامل، استعيدت المواصفة المتكاملة لـLayer 1 من الأسطر 9381–9774، وسجل الاعتماد الصريح من الأسطر 9777–9827، وتقرير Research Verification & Traceability من الأسطر 9837–10035. نُشرت الملفات: `docs/framework/layer-1/L1_INTEGRATED_FUNCTIONAL_SPECIFICATION_v1.0.md` و`docs/framework/layer-1/L1_RESEARCH_VERIFICATION_TRACEABILITY_v1.0.md`. يوضح سجل `docs/governance/LAYER1_SPECIFICATION_RECOVERY_REGISTER.md` نطاق النقل ومصدره. المصدر يقدم مواصفة متكاملة على مستوى الطبقة، ولا يثبت وجود ست وثائق مستقلة ذات قالب موحد.

### 3.2 استعادة المواصفة المتكاملة لـLayer 2

استعيدت المواصفة المتكاملة لـLayer 2 من الأسطر 12927–13729 في سجل المحادثة، واعتماد المستخدم من الأسطر 13731–13747. نُشرت في `docs/framework/layer-2/L2_INTEGRATED_FUNCTIONAL_SPECIFICATION_v1.0.md`. تتضمن الوظائف الخمس والأقسام الستة وResearch Verification & Traceability. سجّل المصدر أربع ملاحظات توثيقية محفوظة بعد الاعتماد؛ لا تُعد هذه الملاحظات إلغاءً للاعتماد أو فتحاً للطبقة.

## 4. مخرجات Layer 5 المعتمدة

- `docs/framework/layer-5/L5_FUNCTION_AND_RECORD_CATALOG.md`: الوظائف الفرعية السبعة لكل وظيفة، وأنواع السجلات الـ97 وتقارير الإغلاق السبعة، والتمييزات الوظيفية.
- `docs/framework/layer-5/L5_INTEGRATED_FUNCTIONAL_REVIEW.md`: IR-01 إلى IR-04 وضوابط IC-01 إلى IC-10.

لم تنقل بعد نصوص الأقسام الستة كاملة أو مخططات حقول السجلات الفعلية. الكتالوج ليس بديلاً عن المواصفات التفصيلية.

## 5. التدقيق والاختبارات

| المخرج | الحالة المعتمدة | حالة النقل |
|---|---|---|
| AUD-01 إلى AUD-07 | مراجعات مفاهيمية ووظيفية أولية معتمدة | ملف التدقيق الموحد منشور؛ التفاصيل الفردية تحتاج مطابقة |
| ITP-01 | بروتوكول ومراجعات أولية معتمدة؛ التحقق الحقلي Blocked | التقرير الأولي للوظائف السبع منشور؛ الحقول الفعلية لم تتحقق |
| ITP-02 | 9 حزم، 172 سيناريو، 163 معيار قبول؛ Execution Not Tested | فهرس السيناريوهات منشور؛ تفاصيل معايير القبول الكاملة قيد النقل |
| ITP-03 | 7 مجموعات تتبع مخططة؛ الإعداد التفصيلي مؤجل | ملخص الحالة منشور؛ لا تنشأ سيناريوهات جديدة حالياً |

## 6. تفاصيل ITP-02 المنقولة

ملف `docs/verification/ITP-02_SCENARIO_CATALOG.md` ينقل أسماء السيناريوهات الـ172 موزعة على INT-01 إلى INT-09، مع عدد معايير القبول لكل حزمة، ومحاور التحقق وحالة التنفيذ.

لا تتضمن هذه النسخة النص الحرفي لكل معيار من معايير القبول الـ163؛ يجب استكمال ذلك من نصوص الاختبارات المعتمدة قبل تنفيذها.

## 7. التدقيق النهائي لـLayer 5

ملف `docs/verification/LAYER5_FINAL_AUDIT.md` ينقل AUD-01 إلى AUD-07 وضوابط التتبع والهوية والإصدارات والإغلاق. هذه مراجعات أولية، وليست نتائج اختبارات عملية.

## 8. البحث والمنهجية

| المخرج | الحالة | مسار GitHub |
|---|---|---|
| Research Purpose | موثق مبدئياً | `docs/research/RESEARCH_PURPOSE.md` |
| Research Methodology | DSR كتوجه منهجي؛ الاختيارات تحتاج إلى توثيق | `docs/research/METHODOLOGY.md` |
| Research Paper Structure | هيكل من 14 قسماً | `docs/research/RESEARCH_PAPER_STRUCTURE.md` |
| Literature Review | غير مكتملة | مصفوفة المصادر وبروتوكول البحث التفصيلي قيد الاستكمال |
| Research Gap | غير مثبتة نهائياً | لا يوجد نص نهائي معتمد |
| Evaluation | لم ينفذ تجريبياً | لا توجد نتائج تقييم تجريبي |

## 9. مجموعات RG وQC

توجد إشارات إلى RG-01 إلى RG-12 وQC-01 إلى QC-05 في سجل المشروع السابق. يلزم استخراج تعريف كل سجل وحقوله واسمه وإصداره وحالة اعتماده من محادثته ذات الصلة. لا تستنتج الأسماء أو البنية من المعرف وحده.

## 10. قواعد النقل

1. نقل أحدث نص معتمد، لا أحدث مسودة.
2. الحفاظ على المعرفات والتسميات والإصدارات.
3. عدم اختصار المواصفات الأصلية عند نقلها.
4. إذا كان النقل مبنياً على ملخص سياقي، يوسم بوضوح ولا يعامل كنص كامل.
5. ربط كل ملف بالسجل أو القرار أو الاعتماد الذي يفسر وجوده.
6. تسجيل الفروقات بين النسخة التاريخية والنسخة المنشورة.
7. عدم تغيير خط الأساس أثناء النقل؛ التغييرات التصميمية تسجل كقرارات مستقلة.
