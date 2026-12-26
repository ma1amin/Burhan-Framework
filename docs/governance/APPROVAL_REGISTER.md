# سجل الاعتمادات | Approval Register

**معرّف السجل:** APR-001  
**الإصدار:** 0.6  
**الحالة:** سجل تجميعي للاعتمادات المعروفة في سجل المشروع السابق.

## 1. الغرض

يوثق هذا السجل ما اعتمد في تطوير إطار بُرهان، ويفصل بين اعتماد التصميم وإعداد الاختبارات والتنفيذ الفعلي والتحقق التجريبي.

## 2. اعتماد الطبقات الوظيفية

| ID | المخرج | الحالة المعتمدة | نطاق الاعتماد |
|---|---|---|---|
| APR-L1 | Layer 1 | Problem & Opportunity Foundation | Specification v1.0 Approved | Research Traceability Completed | Closed | الوظائف الست |
| APR-L2 | Layer 2 | Solution & Feasibility Assessment | Integrated Specification Approved | Closed | الوظائف الخمس |
| APR-L3 | Layer 3 | Evidence & Validation Engine | Five Functional Specifications v1.0 Approved & Closed; Integrated Functional Review v1.0 Approved & Closed on 2026-12-26 | Closed | الوظائف الخمس والمراجعة التكاملية والضوابط L3-IC-01 إلى L3-IC-08 |
| APR-L4 | Layer 4 | Decision Assessment | Five Functions Approved & Closed | Integrated Functional Review Approved | الوظائف الخمس |
| APR-L5 | Layer 5 | Decision Tracking & Reassessment | Seven Functional Specifications v1.0 Approved & Closed | Integrated Functional Specification v1.0 Approved | الوظائف السبع |

## 3. الوظائف المعتمدة

### Layer 1
- L1-F01 | Problem Identification
- L1-F02 | Problem Structuring
- L1-F03 | Context & Environment Analysis
- L1-F04 | Stakeholder & Customer Understanding
- L1-F05 | Root Cause Analysis
- L1-F06 | Opportunity Assessment

### Layer 2
- L2-F01 | Solution & Innovation Design
- L2-F02 | Solution Validation
- L2-F03 | Business Model Design
- L2-F04 | Business Model Validation
- L2-F05 | Feasibility & Viability Assessment

### Layer 3
- L3-F01 | Evidence Mapping & Structuring
- L3-F02 | Evidence Quality Appraisal
- L3-F03 | Evidence Synthesis & Consistency Assessment
- L3-F04 | Evidence Strength & Sufficiency Assessment
- L3-F05 | Uncertainty & Confidence Assessment

### Layer 4
- L4-F01 | Decision Criteria & Thresholds
- L4-F02 | Integrated Assessment
- L4-F03 | Decision Analysis & Determination
- L4-F04 | Decision Governance & Authorization
- L4-F05 | Decision Documentation & Handover

### Layer 5
- L5-F01 | Decision Implementation Tracking
- L5-F02 | Conditions & Commitments Monitoring
- L5-F03 | Decision Performance & Outcome Monitoring
- L5-F04 | Deviation & Change Detection
- L5-F05 | Reassessment Trigger Management
- L5-F06 | Decision Reassessment
- L5-F07 | Decision Lifecycle & Feedback Management

## 4. اعتمادات التدقيق والمراجعة

| ID | المخرج | الحالة | حدود الاعتماد |
|---|---|---|---|
| APR-AUD | Layer 5 | Final Structural & Traceability Audit | Seven preliminary audit reviews approved | مراجعات مفاهيمية ووظيفية وليست اختبارات تنفيذية |
| APR-ITP01 | ITP-01 | Record Structure & Ownership Verification | Protocol and preliminary reviews approved | Field-level verification remains Blocked |
| APR-ITP02 | ITP-02 | Cross-Functional Integration Testing | Nine test packages prepared and approved | 172 scenarios and 163 acceptance criteria; execution Not Tested |
| APR-ITP03 | ITP-03 | Cross-Layer Traceability Testing | Planned | Detailed scenario preparation paused |

## 5. قرارات تصميمية معتمدة

- فصل Decision Outcome عن Authorization Status.
- اعتماد Decision Outcomes: Proceed, Proceed with Conditions, Iterate, Pivot, Hold, Stop.
- اعتماد Authorization Status: Approved, Approved with Conditions, Returned for Revision, Rejected, Deferred, Escalated.
- L5-F06 يصدر توصية إعادة تقييم ولا يعتمد تغيير القرار.
- Layer 4 تظل الجهة المخولة بتحليل القرار اللاحق واعتماده.
- Layer 5 تستقبل جميع النتائج المعتمدة، بما فيها القرارات التي لا يبدأ عنها تنفيذ.
- لا تنتقل ملكية السجل المصدر لمجرد انتقال القرار إلى وظيفة أخرى.
- إعادة التقييم تفتح الأجزاء المتأثرة فقط ما لم يبرر الدليل نطاقاً أوسع.
- Lifecycle Closure منفصل عن Outstanding Obligations Closure.
- Feedback منفصلة عن Lessons، والدروس المتحقق منها منفصلة عن المعرفة المعتمدة.
- لا تسجل الاختبارات Pass دون دليل تنفيذ.

## 6. قرار تسمية مخرج Layer 4

تم تغيير تسمية مخرج L4-F04 وR12 من **Authorized Decision Handover Package** إلى **Authorization & Approval Package**، لتمييزه عن حزمة التسليم النهائية التي يعدها L4-F05.

## 7. مخرجات منقولة إلى GitHub

تضم القائمة كتالوجات ومواصفات متكاملة مستعادة من المحادثة؛ ويحدد اسم كل ملف ونطاقه ما إذا كان كتالوجاً أو مواصفة تفصيلية:
- `docs/framework/layer-1/L1_FUNCTION_CATALOG.md`
- `docs/framework/layer-1/L1_INTEGRATED_FUNCTIONAL_SPECIFICATION_v1.0.md`
- `docs/framework/layer-1/L1_RESEARCH_VERIFICATION_TRACEABILITY_v1.0.md`
- `docs/framework/layer-2/L2_FUNCTION_CATALOG.md`
- `docs/framework/layer-2/L2_INTEGRATED_FUNCTIONAL_SPECIFICATION_v1.0.md`
- `docs/framework/layer-3/L3_FUNCTION_CATALOG.md`
- `docs/framework/layer-3/L3-F01_EVIDENCE_MAPPING_AND_STRUCTURING_v1.0.md`
- `docs/framework/layer-3/L3-F02_EVIDENCE_QUALITY_APPRAISAL_v1.0.md`
- `docs/framework/layer-3/L3-F03_EVIDENCE_SYNTHESIS_AND_CONSISTENCY_ASSESSMENT_v1.0.md`
- `docs/framework/layer-3/L3-F04_EVIDENCE_STRENGTH_AND_SUFFICIENCY_ASSESSMENT_v1.0.md`
- `docs/framework/layer-3/L3-F05_UNCERTAINTY_AND_CONFIDENCE_ASSESSMENT_v1.0.md`
- `docs/framework/layer-3/L3_PRELIMINARY_ARCHITECTURAL_REVIEW.md`
- `docs/framework/layer-3/L3_INTEGRATED_FUNCTIONAL_REVIEW_v1.0.md`
- `docs/framework/layer-3/L3_INTEGRATED_FUNCTIONAL_REVIEW_DRAFT_v0.1.md` (historical draft)
- `docs/framework/layer-4/L4_FUNCTION_CATALOG.md`
- `docs/framework/layer-5/L5_FUNCTION_AND_RECORD_CATALOG.md`
- `docs/framework/layer-5/L5_INTEGRATED_FUNCTIONAL_REVIEW.md`
- `docs/verification/LAYER5_FINAL_AUDIT.md`
- `docs/verification/ITP-01_PRELIMINARY_VERIFICATION_REPORT.md`
- `docs/verification/ITP-02_SCENARIO_CATALOG.md`

## 8. عناصر لم تعتمد بعد

- قيم Lifecycle Status المقترحة: Registered, Active, Under Monitoring, Under Reassessment, Suspended, Pending Closure, Closed.
- قواعد انتقال Lifecycle Status.
- الأوزان والدرجات العامة للمعايير.
- نتائج الاختبارات العملية.
- صلاحية الإطار التجريبية أو فعاليته.
- الادعاء النهائي بالفجوة البحثية أو الجدة.

## 9. حالة نقل مواصفات Layer 1

الاعتماد التاريخي لـLayer 1 محفوظ كما ورد في سجل المحادثة: **Functional Specification v1.0 Approved** بتاريخ 21 ديسمبر 2026، ثم **Research Traceability Completed** و**Layer Closed**. تم نقل المواصفة المتكاملة وتقرير التحقق البحثي إلى GitHub في الملفين المشار إليهما في القسم 7. لا يثبت المصدر وجود ست وثائق مستقلة لكل وظيفة؛ المنقول هو المواصفة المتكاملة على مستوى الطبقة، وتشمل الوظائف الست وحدودها ومخرجاتها وضوابطها.

## 10. استعادة مواصفة Layer 2

يسجل مصدر المحادثة اعتماد **Layer 2 | Part 2: Solution & Feasibility Assessment** بصيغتها المتكاملة v1.0، مع خمس وظائف أساسية وستة أقسام معتمدة، واكتمال Research Verification مع الاحتفاظ بأربع ملاحظات توثيقية. الحالة المسجلة: **Approved and Closed**. نُقلت المواصفة إلى `docs/framework/layer-2/L2_INTEGRATED_FUNCTIONAL_SPECIFICATION_v1.0.md`.

## 11. استعادة مواصفات Layer 3

يسجل مصدر المحادثة اعتماد الوظائف الخمس L3-F01 إلى L3-F05 بإصدار v1.0 وإغلاقها. تم نقل نصوص المواصفات وأقسامها ومراجعاتها التكاملية وسجلات اعتمادها إلى الملفات المدرجة في القسم 7. كما نُقلت المراجعة المعمارية الأولية التي اعتمدت هيكل الوظائف الخمس قبل استكمال F03–F05.

**قيد مهم:** اعتماد الوظائف الخمس منفصل عن اعتماد المراجعة التكاملية النهائية. وقد أُغلقت المراجعة التكاملية لاحقاً بتاريخ 26 ديسمبر 2026 وفق القسم 12 والوثيقة المشار إليها فيه. يظل التحقق العملي والتجريبي غير منفذ.

## 12. اعتماد المراجعة التكاملية النهائية لـLayer 3

بتاريخ 26 ديسمبر 2026، اعتمد المستخدم **Layer 3 | Integrated Functional Review v1.0** وأغلقها على مستوى التصميم الوظيفي. شمل الاعتماد قرارات الواجهات بين F04/F05 وLayer 4، ومعالجة نقص المدخلات في F05، والمحافظة على معرفات السجلات القائمة مع اعتماد قاعدة مرجعية موحدة للربط، وتتبع إصدارات المصادر وأثر التغييرات، والضوابط L3-IC-01 إلى L3-IC-08. لا يعد هذا الاعتماد تنفيذاً أو اختباراً عملياً أو إثباتاً تجريبياً.

المرجع: `docs/framework/layer-3/L3_INTEGRATED_FUNCTIONAL_REVIEW_v1.0.md`.

## 13. استكمال السجل

عند نقل أي اعتماد تفصيلي، يضاف مرجع المحادثة أو الرسالة وتاريخ الاعتماد والإصدار ونطاق الاعتماد وأي تعديلات لاحقة. إذا تعذر تحديد التاريخ أو النص بدقة، تترك الخانة غير محسومة بدلاً من التخمين.
