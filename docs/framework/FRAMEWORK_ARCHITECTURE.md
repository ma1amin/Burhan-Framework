# معمارية إطار بُرهان | Framework Architecture

## 1. المبدأ الحاكم

تُنظم معمارية بُرهان حول السؤال:

**هل ينبغي أن نبني هذا المشروع من الأساس؟**

تساعد الطبقات الخمس على بناء إجابة قابلة للتبرير والتتبع، من فهم المشكلة والفرصة إلى تقييم الحل والأدلة والقرار ثم متابعة القرار وإعادة تقييمه.

## 2. المعمارية العامة

1. **Layer 1 | Problem & Opportunity Foundation**
2. **Layer 2 | Solution & Feasibility Assessment**
3. **Layer 3 | Evidence & Validation Engine**
4. **Layer 4 | Decision Assessment**
5. **Layer 5 | Decision Tracking & Reassessment**

هذه طبقات وظيفية مترابطة، وليست قائمة إلزامية بأن كل مشروع يجب أن ينفذ جميع الوظائف بالعمق نفسه. يحدد نطاق التطبيق وعمقه وفق طبيعة المشروع ومخاطره وعدم يقينه والموارد المتاحة.

## 3. Layer 1 | Problem & Opportunity Foundation

**الغرض:** فهم المشكلة والفرصة وتحديد ما إذا كانت تستحق الانتقال إلى تطوير حل.

**الوظائف:**
- L1-F01 | Problem Identification
- L1-F02 | Problem Structuring
- L1-F03 | Context & Environment Analysis
- L1-F04 | Stakeholder & Customer Understanding
- L1-F05 | Root Cause Analysis
- L1-F06 | Opportunity Assessment

**الحدود:** لا تصمم هذه الطبقة الحل ولا تثبت جدواه؛ تركز على تعريف المشكلة والفرصة.

**الحالة:** Specification v1.0 Approved | Research Traceability Completed | Closed.

## 4. Layer 2 | Solution & Feasibility Assessment

**الغرض:** تصميم الحل وتقييمه وفحص نموذج العمل والجدوى.

**الوظائف:**
- L2-F01 | Solution & Innovation Design
- L2-F02 | Solution Validation
- L2-F03 | Business Model Design
- L2-F04 | Business Model Validation
- L2-F05 | Feasibility & Viability Assessment

**حدود مهمة:**
- Economic Feasibility وFinancial Viability مفهومان منفصلان.
- Technical Feasibility لا تثبت Commercial Viability.
- قبول المستخدم للنموذج الأولي لا يثبت الاستعداد للدفع.
- القيود القانونية والأمنية والتنظيمية الإلزامية لا تُعوض بنتيجة إيجابية في معيار آخر.

**الحالة:** Integrated Specification Approved | Closed.

## 5. Layer 3 | Evidence & Validation Engine

**الغرض:** تنظيم الأدلة وتقييم جودتها وتركيبها وفحص قوتها وكفايتها وعدم اليقين.

**الوظائف:**
- L3-F01 | Evidence Mapping & Structuring
- L3-F02 | Evidence Quality Appraisal
- L3-F03 | Evidence Synthesis & Consistency Assessment
- L3-F04 | Evidence Strength & Sufficiency Assessment
- L3-F05 | Uncertainty & Confidence Assessment

**الحدود:** تقيم Layer 3 الأدلة والثقة وعدم اليقين. لا تتخذ القرار النهائي؛ Decision Confidence مدخل إلى Layer 4.

**الحالة:** Five Functional Specifications v1.0 Approved | Closed.

## 6. Layer 4 | Decision Assessment

**الغرض:** وضع معايير القرار، ودمج نتائج التقييم، وتحليل البدائل، وتحديد القرار، واعتماده وتوثيقه وتسليمه.

**الوظائف:**
- L4-F01 | Decision Criteria & Thresholds
- L4-F02 | Integrated Assessment
- L4-F03 | Decision Analysis & Determination
- L4-F04 | Decision Governance & Authorization
- L4-F05 | Decision Documentation & Handover

**Decision Outcomes:**
- Proceed
- Proceed with Conditions
- Iterate
- Pivot
- Hold
- Stop

**Authorization Status:**
- Approved
- Approved with Conditions
- Returned for Revision
- Rejected
- Deferred
- Escalated

النتيجة وحالة الاعتماد حقول منفصلة.

**قرار تسمية معتمد:** يسمى مخرج L4-F04 وR12 **Authorization & Approval Package** لتمييزه عن حزمة التسليم النهائية لدى L4-F05.

**الحالة:** All Five Functions Approved & Closed | Integrated Functional Review Approved.

## 7. Layer 5 | Decision Tracking & Reassessment

**الغرض:** متابعة القرارات المعتمدة، والتنفيذ والشروط والالتزامات والأداء والنتائج والتغيرات، وإدارة محفزات إعادة التقييم وإجراء إعادة التقييم ودورة حياة القرار والتغذية الراجعة.

**الوظائف:**
- L5-F01 | Decision Implementation Tracking
- L5-F02 | Conditions & Commitments Monitoring
- L5-F03 | Decision Performance & Outcome Monitoring
- L5-F04 | Deviation & Change Detection
- L5-F05 | Reassessment Trigger Management
- L5-F06 | Decision Reassessment
- L5-F07 | Decision Lifecycle & Feedback Management

**الحدود الأساسية:**
- F04 تكتشف الانحرافات والتغيرات وتحللها؛ F05 يدير التحقق من المحفزات وتأهيلها.
- وقوع المحفز لا يعني تلقائياً تغيير القرار.
- F06 ينفذ إعادة التقييم ويصدر توصية، ولا يعتمد القرار المتغير.
- Layer 4 تظل صاحبة سلطة تحديد القرار واعتماده.
- إعادة التقييم تعيد فتح الأجزاء المتأثرة فقط ما لم يبرر التحليل نطاقاً أوسع.
- Lifecycle Closure منفصل عن Outstanding Obligations Closure.
- Feedback لا تتحول تلقائياً إلى Lesson، والدروس لا تصبح معرفة معتمدة إلا بعد التحقق والحوكمة.

**الحالة:** Seven Functional Specifications v1.0 Approved & Closed | Integrated Functional Specification v1.0 Approved.

## 8. الحالات والمفاهيم التي يجب فصلها

- **Decision Outcome:** ماذا قرر صاحب الصلاحية؟
- **Authorization Status:** هل تم اعتماد القرار وما حالة الاعتماد؟
- **Lifecycle Status:** أين وصل القرار في دورة حياته التشغيلية؟

قيم Lifecycle Status التي نوقشت سابقاً كانت مقترحة، ولم تعتمد نهائياً:
Registered, Active, Under Monitoring, Under Reassessment, Suspended, Pending Closure, Closed.

لا تستخدم هذه القيم كقائمة معتمدة أو قواعد انتقال نهائية قبل قرار صريح.

## 9. التدفق العام

Problem & Opportunity → Solution & Feasibility → Evidence & Validation → Decision Assessment & Authorization → Decision Tracking & Reassessment.

تنتج Layer 5 تغذية راجعة قد تستدعي إعادة تقييم أجزاء من الطبقات السابقة. أي تغيير في القرار يعود إلى Layer 4 للاعتماد.

## 10. حالة المبرر البحثي

هذه الوثيقة تسجل خط الأساس الوظيفي المعتمد في المشروع. لا تثبت بذاتها الجدة البحثية أو كفاية الأدبيات أو صلاحية الإطار تجريبياً. يجب ربط كل طبقة ووظيفة بالأدبيات وأهداف البحث وتقييم الحاجة إليها.
