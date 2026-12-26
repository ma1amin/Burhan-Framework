---
title: "L3-F05 | Uncertainty & Confidence Assessment"
record_id: "L3-F05"
version: "1.0"
status: "Approved and Closed"
source: "الصياغة والاعداد.md"
source_lines: "22867-25222"
---

# L3-F05 | Uncertainty & Confidence Assessment

**Version:** 1.0  
**Status:** Approved and Closed

## Source preservation and approval note

The source contains six approved sections, the integrated review, four approved refinements, the final approval record, and the Layer 3 progress table.

**Recorded approval status:** Approved & Closed | Integrated Specification v1.0. The source records approval of all four integration refinements and completed research verification.

The source body is preserved below. Intermediate “For Review”, “Draft”, or “Pending Approval” labels within the historical sequence are superseded by the explicit final approval recorded later in the same source range. They are retained as part of the audit trail and are not the current status.

## Original specification, integration review, and approval record

# L3-F05 | Uncertainty & Confidence Assessment

## المرحلة الأولى: Purpose & Functional Boundaries

**مسودة للمراجعة**

### 1. الغرض | Purpose

تهدف هذه الوظيفة إلى تقييم مصادر عدم اليقين المرتبطة بالأدلة والنتائج والاستنتاجات، وتحديد مدى الثقة التي يمكن تبريرها في التقييمات الناتجة عن الوظائف السابقة.

تركز الوظيفة على فهم ما يلي:

- ما مصادر عدم اليقين الموجودة؟
- ما مدى تأثيرها على الاستنتاجات؟
- ما الافتراضات التي تعتمد عليها النتائج؟
- ما المعلومات التي لا تزال غير مؤكدة؟
- ما مستوى الثقة الذي يمكن تبريره في ضوء الأدلة والقيود المتاحة؟
- هل يمكن تقليل عدم اليقين من خلال جمع أدلة إضافية أو تنفيذ اختبارات أخرى؟

**Central Question:**

How much uncertainty remains in the available evidence and assessment results, and what level of confidence can be justified in the conclusions under consideration?

### 2. الحدود الوظيفية | Functional Boundaries

تقع F05 في نهاية محرك الأدلة والتقييم، وتستخدم مخرجات الوظائف السابقة:

| الوظيفة | مساهمتها في F05 |
|---|---|
| F01 | تحديد الأدلة وسياقها ومصادرها وفجواتها |
| F02 | نتائج جودة الأدلة والموثوقية والصلاحية والقيود |
| F03 | نتائج تركيب الأدلة والاتساق والتعارض |
| F04 | نتائج قوة الأدلة وكفايتها والمتانة والحساسية |

تقوم F05 بتقييم عدم اليقين والثقة في النتائج، مع المحافظة على استقلالية كل وظيفة.

**التمييز الأساسي:**

- Evidence Quality: جودة الأدلة الفردية.
- Evidence Strength: قوة مجموعة الأدلة في دعم الاستنتاج.
- Evidence Sufficiency: مدى كفاية الأدلة للإجابة عن السؤال.
- Uncertainty: ما لا يزال غير معروف أو غير محسوم، ومدى تأثيره.
- Confidence: مقدار الثقة المبررة في الاستنتاج بعد مراعاة الأدلة والافتراضات والقيود وعدم اليقين.

لا يجوز استخدام هذه المصطلحات باعتبارها مترادفات.

### 3. الوظائف الفرعية | Subfunctions

أقترح اعتماد سبع وظائف فرعية:

| الرمز | الوظيفة الفرعية | الغرض |
|---|---|---|
| L3-F05-SF01 | Uncertainty Identification | تحديد مصادر عدم اليقين |
| L3-F05-SF02 | Uncertainty Classification | تصنيف أنواع عدم اليقين |
| L3-F05-SF03 | Uncertainty Impact Assessment | تقييم أثر عدم اليقين |
| L3-F05-SF04 | Assumption Assessment | تقييم الافتراضات المؤثرة |
| L3-F05-SF05 | Confidence Assessment | تقييم مستوى الثقة المبررة |
| L3-F05-SF06 | Uncertainty Reduction Assessment | تقييم إمكانية تقليل عدم اليقين |
| L3-F05-SF07 | Uncertainty & Confidence Documentation | توثيق النتائج والمبررات |

#### SF01 | Uncertainty Identification

تحديد مصادر عدم اليقين في الأدلة والافتراضات والقياسات والنتائج والاستنتاجات.

أمثلة:

- Missing Information.
- Incomplete Evidence.
- Measurement Uncertainty.
- Methodological Uncertainty.
- Conflicting Evidence.
- Assumption Uncertainty.
- Contextual Uncertainty.
- Future Outcome Uncertainty.

#### SF02 | Uncertainty Classification

تصنيف مصادر عدم اليقين وفق طبيعتها وموقعها وتأثيرها المحتمل.

يجب التمييز بين:

- Uncertainty arising from missing knowledge.
- Variability arising from natural or operational differences.
- Measurement Uncertainty.
- Model or Method Uncertainty.
- Scenario and Future Uncertainty.

وجود تباين طبيعي في البيانات لا يعني بالضرورة وجود خطأ في الأدلة أو ضعف في جودتها.

#### SF03 | Uncertainty Impact Assessment

تقييم أثر مصادر عدم اليقين على:

- تفسير الأدلة.
- قوة الاستنتاجات.
- كفاية الأدلة.
- ثبات النتائج.
- الافتراضات الرئيسية.
- النتائج المحتملة للقرار اللاحق.

يجب توثيق درجة التأثير ومبرراتها، دون افتراض وجود مقياس موحد لجميع أنواع المشروعات.

#### SF04 | Assumption Assessment

تقييم الافتراضات التي تعتمد عليها النتائج والاستنتاجات.

يشمل ذلك:

- تحديد الافتراضات.
- مصدر كل افتراض.
- مدى دعمه بالأدلة.
- أهميته للنتيجة.
- احتمالية فشله.
- أثر فشله.
- إمكانية اختباره.
- الحاجة إلى إعادة التقييم عند تغيره.

#### SF05 | Confidence Assessment

تحديد مستوى الثقة المبرر في الاستنتاجات استناداً إلى:

1. Evidence Quality.
2. Evidence Strength.
3. Evidence Sufficiency.
4. Evidence Consistency.
5. Uncertainty Sources.
6. Assumption Reliability.
7. Contextual Limitations.
8. Robustness of Findings.

يجب توثيق مستوى الثقة وأسبابه بصورة واضحة. ولا ينبغي تحويله إلى نسبة مئوية تلقائية دون أساس قياسي أو احتمالي صالح.

#### SF06 | Uncertainty Reduction Assessment

تقييم إمكانية تقليل عدم اليقين من خلال:

- Additional Evidence Collection.
- Further Testing.
- Improved Measurement.
- Independent Verification.
- Alternative Analysis.
- Assumption Testing.
- Expert Review.
- Scenario Analysis.

كما يجب تقييم ما إذا كانت المعلومات الإضافية المحتملة ستؤثر فعلياً في فهم النتائج أو القرارات اللاحقة.

#### SF07 | Uncertainty & Confidence Documentation

تجميع نتائج الوظائف السابقة في سجلات وتقارير قابلة للتتبع، تتضمن مصادر عدم اليقين والافتراضات وأثرها ومستوى الثقة ومبرراته.

### 4. مبادئ التقييم | Assessment Principles

أقترح اعتماد عشرة مبادئ:

1. **Explicit Uncertainty:** يجب تحديد عدم اليقين وتوثيقه.
2. **Evidence-Based Confidence:** يجب أن تستند الثقة إلى أدلة ومبررات.
3. **Assumption Transparency:** يجب كشف الافتراضات المؤثرة.
4. **Contextual Assessment:** يجب مراعاة سياق المشروع وطبيعة السؤال.
5. **Uncertainty Differentiation:** يجب التمييز بين مصادر عدم اليقين المختلفة.
6. **Proportionality:** يجب أن يتناسب عمق التقييم مع أهمية النتائج وعواقب الخطأ.
7. **No False Precision:** يجب تجنب الدقة الرقمية غير المبررة.
8. **Sensitivity Awareness:** يجب مراعاة مدى تأثر النتائج بتغير الافتراضات.
9. **Traceability:** يجب ربط كل حكم بمصدره ومبرراته.
10. **Reassessment Readiness:** يجب تحديد الظروف التي تستدعي إعادة التقييم.

### 5. المدخلات | Inputs

تستقبل F05 المدخلات التالية:

**من Layer 1:**
- Problem Definition Records.
- Context & Environment Records.
- Stakeholder & Customer Records.
- Root Cause Analysis Records.
- Opportunity Assessment Records.
- Assumptions and Contextual Limitations.

**من Layer 2:**
- Solution Validation Results.
- Business Model Validation Results.
- Feasibility Assessment Results.
- Technical and Operational Limitations.
- Financial and Economic Assumptions.

**من L3-F01:**
- Evidence Inventory.
- Evidence Map.
- Evidence Context Records.
- Evidence Gap Reports.
- Evidence Traceability Records.

**من L3-F02:**
- Evidence Quality Appraisal Report.
- Evidence Quality Summary.
- Bias & Limitation Records.
- Reliability and Validity Assessment Records.

**من L3-F03:**
- Evidence Synthesis Report.
- Integrated Evidence Findings.
- Consistency Assessment Records.
- Contradiction & Divergence Records.

**من L3-F04:**
- Evidence Strength Assessment Records.
- Evidence Sufficiency Assessment Records.
- Evidence Limitations & Gaps Records.
- Robustness & Sensitivity Assessment Records.
- Evidence Strength & Sufficiency Summary.

### 6. المخرجات | Outputs

أقترح اعتماد تسعة مخرجات:

1. Uncertainty Identification Records.
2. Uncertainty Classification Records.
3. Uncertainty Impact Assessment Records.
4. Assumption Assessment Records.
5. Confidence Assessment Records.
6. Uncertainty Reduction Assessment Records.
7. Uncertainty & Confidence Assessment Report.
8. Uncertainty & Confidence Summary.
9. Uncertainty Assessment Traceability Records.

### 7. الحدود الوظيفية مع Layer 4

هذه نقطة أساسية في تصميم الوظيفة.

F05 لا تصدر قرار Proceed أو Iterate أو Pivot أو Hold أو Stop.

دورها هو توفير تقييم موثق لعدم اليقين والثقة، بحيث تستخدم Layer 4 هذه النتائج مع:

- Evidence Strength.
- Evidence Sufficiency.
- Decision Thresholds.
- Decision Impact.
- Error Consequences.
- Decision Reversibility.
- Value of Additional Information.

كما يجب التمييز بين:

**Confidence in Evidence-Based Assessment:** الثقة المبررة في الاستنتاج الناتج عن تقييم الأدلة.

**Confidence in Decision:** الثقة في القرار بعد مراعاة الأدلة والافتراضات والمخاطر والنتائج المحتملة.

الأولى تقع ضمن F05. الثانية تدخل ضمن منطق القرار في Layer 4.

### 8. الأساس البحثي الأولي | Initial Research Foundation

تحتاج الوظيفة إلى مراجعة بحثية تركز على المجالات التالية:

- Uncertainty Analysis.
- Epistemic and Aleatory Uncertainty.
- Assumption-Based Reasoning.
- Confidence Assessment.
- Sensitivity Analysis.
- Decision Theory.
- Value of Information.

ومن المصادر الأولية التي تستحق الفحص:

1. EFSA (2018), *Guidance on Uncertainty Analysis in Scientific Assessments*. DOI: 10.2903/j.efsa.2018.5123.
2. Spiegelhalter & Riesch (2011), *Don't Know, Can't Know: Embracing Deeper Uncertainties When Analysing Risks*. Philosophical Transactions of the Royal Society A.
3. Morgan & Henrion (1990), *Uncertainty: A Guide to Dealing with Uncertainty in Quantitative Risk and Policy Analysis*.
4. Saltelli et al. (2008), *Global Sensitivity Analysis: The Primer*.
5. Howard (1966), *Information Value Theory*. IEEE Transactions on Systems Science and Cybernetics.

هذه قائمة بحث أولية، وليست بعد قائمة مراجع موثقة ومغلقة. كما يجب التحقق من مدى ملاءمة كل مصدر لنطاق الإطار قبل اعتماده.

---

## نتيجة المرحلة الأولى

تم إعداد الهيكل الوظيفي الأولي لـL3-F05، ويتضمن:

- سبع وظائف فرعية.
- عشرة مبادئ تقييم.
- مدخلات من Layer 1 وLayer 2 وF01 إلى F04.
- تسعة مخرجات.
- حدوداً واضحة تفصل تقييم الثقة عن اتخاذ القرار.

**الحالة: Section 1 | Purpose & Functional Boundaries، مسودة للمراجعة والاعتماد.**

بعد اعتماد هذا القسم، ننتقل إلى Section 2 | Dependencies، مع الحفاظ على التسلسل نفسه المعتمد في الوظائف السابقة.

## User

اعتمدي واكملي

## ChatGPT

تم اعتماد **L3-F05 | Section 1: Purpose & Functional Boundaries**.

ننتقل إلى القسم الثاني، مع تثبيت الوظائف الفرعية السبع والمبادئ العشرة والمخرجات التسعة كما وردت في القسم المعتمد.

# L3-F05 | Uncertainty & Confidence Assessment

## Section 2: Dependencies

**مسودة للمراجعة**

### 1. الغرض | Purpose

يحدد هذا القسم الاعتماديات والمدخلات اللازمة لتنفيذ تقييم عدم اليقين والثقة، ويوضح العلاقة بين F05 والوظائف السابقة، والمعلومات التي يجب توافرها قبل بدء التقييم.

الهدف هو ضمان أن تقييم عدم اليقين يستند إلى نتائج موثقة من الوظائف السابقة، وأن أي نقص في المعلومات أو تعارض في النتائج يُسجل ويُعالج وفق أثره، دون افتراض اكتمال الأدلة أو سلامة الافتراضات.

### 2. مبادئ الاعتماديات | Dependency Principles

تعتمد الوظيفة على عشرة مبادئ:

1. **Evidence Traceability:** يجب أن تكون مصادر المعلومات والنتائج قابلة للتتبع.
2. **Assessment Continuity:** يجب أن تستند F05 إلى نتائج الوظائف السابقة دون إعادة تنفيذ مهامها.
3. **Uncertainty Source Transparency:** يجب تحديد مصدر كل حالة عدم يقين.
4. **Context Preservation:** يجب الحفاظ على سياق الأدلة والافتراضات والنتائج.
5. **Assumption Traceability:** يجب ربط الافتراضات بمصادرها وأثرها.
6. **Quality-Aware Assessment:** يجب مراعاة جودة الأدلة عند تقييم عدم اليقين والثقة.
7. **Synthesis-Aware Assessment:** يجب استخدام نتائج الاتساق والتعارض من F03.
8. **Strength & Sufficiency Integration:** يجب استخدام نتائج F04 مع المحافظة على استقلال تقييم القوة عن الكفاية.
9. **Dependency Completeness:** يجب تحديد المدخلات المفقودة أو غير المكتملة بوضوح.
10. **Controlled Updates:** يجب إخضاع التغييرات وإعادة التقييم لضوابط موثقة.

### 3. الاعتماديات الداخلية | Internal Dependencies

تعتمد F05 على مخرجات الوظائف السابقة وفق التوزيع التالي:

#### A. Layer 1 | Problem & Opportunity Foundation

| الوظيفة | المدخلات المطلوبة | الغرض من الاعتماد |
|---|---|---|
| L1-F01 | Problem Identification Records | تحديد نطاق المشكلة والادعاءات المرتبطة بها |
| L1-F02 | Problem Structuring Records | فهم بنية المشكلة والعلاقات بين عناصرها |
| L1-F03 | Context & Environment Records | تحديد القيود والتغيرات السياقية |
| L1-F04 | Stakeholder & Customer Records | فهم محدودية المعلومات المتعلقة بأصحاب المصلحة والعملاء |
| L1-F05 | Root Cause Analysis Records | تحديد الافتراضات والشكوك المتعلقة بالأسباب |
| L1-F06 | Opportunity Assessment Records | تقييم عدم اليقين المرتبط بالفرصة |

#### B. Layer 2 | Solution & Feasibility Assessment

| الوظيفة | المدخلات المطلوبة | الغرض من الاعتماد |
|---|---|---|
| L2-F01 | Solution & Innovation Design Records | تحديد افتراضات التصميم ومناطق عدم اليقين |
| L2-F02 | Solution Validation Records | استخدام نتائج الاختبارات وحدودها |
| L2-F03 | Business Model Design Records | تحديد افتراضات نموذج العمل |
| L2-F04 | Business Model Validation Records | استخدام نتائج التحقق التجاري والاقتصادي |
| L2-F05 | Feasibility & Viability Assessment Records | تحديد القيود والافتراضات المرتبطة بالجدوى |

#### C. Layer 3 | Evidence & Validation Engine

**من F01 | Evidence Mapping & Structuring**

- Evidence Inventory.
- Evidence Map.
- Evidence Classification Records.
- Evidence Context Records.
- Evidence Traceability Records.
- Evidence Gap Reports.

**من F02 | Evidence Quality Appraisal**

- Evidence Quality Appraisal Report.
- Evidence Quality Summary.
- Evidence Reliability Assessment Records.
- Evidence Validity Assessment Records.
- Bias & Limitation Records.
- Methodological Quality Assessment Records.

**من F03 | Evidence Synthesis & Consistency Assessment**

- Evidence Synthesis Report.
- Integrated Evidence Findings.
- Evidence Consistency Assessment Records.
- Evidence Contradiction & Divergence Records.
- Evidence Synthesis Traceability Records.

**من F04 | Evidence Strength & Sufficiency Assessment**

- Evidence Strength Assessment Records.
- Evidence Sufficiency Assessment Records.
- Evidence Strength & Sufficiency Assessment Report.
- Evidence Strength & Sufficiency Summary.
- Evidence Limitations & Gaps Records.
- Evidence Robustness & Sensitivity Assessment Records.

### 4. الاعتماديات الخارجية | External Dependencies

قد تحتاج F05 إلى مصادر خارجية بحسب طبيعة المشروع والسؤال محل التقييم:

| المصدر | الاستخدام |
|---|---|
| Original Research Sources | مراجعة المعلومات والنتائج الأصلية |
| Customer & Market Data | تقييم عدم اليقين المرتبط بالسوق والعملاء |
| Technical Testing Records | تقييم حدود الاختبارات والنتائج التقنية |
| Operational Records | مراجعة التباين والقيود التشغيلية |
| Financial & Economic Data | تقييم الافتراضات المالية والاقتصادية |
| Regulatory Sources | تحديد عدم اليقين التنظيمي والقانوني |
| Industry Reports | تقييم الافتراضات المتعلقة بالسوق والقطاع |
| Expert Assessments | مراجعة الحالات التي تتطلب خبرة تخصصية |
| Historical & Longitudinal Data | فهم التغيرات والأنماط عبر الزمن |
| Scenario & Forecasting Models | تقييم عدم اليقين المرتبط بالنتائج المستقبلية |

لا تُعد جميع هذه المصادر إلزامية. يتحدد استخدامها وفق نطاق التقييم وطبيعة الادعاء وتوافر المعلومات.

### 5. تصنيف الاعتماديات | Dependency Categories

تعتمد ثلاثة تصنيفات:

**A. Mandatory Dependencies**

مدخلات لا يمكن إجراء التقييم المعني بصورة سليمة دونها.

أمثلة:

- Related Claim or Hypothesis.
- Assessment Question.
- Evidence References.
- Relevant Quality Appraisal Results.
- Relevant Synthesis Findings.
- Evidence Strength and Sufficiency Results.

**B. Conditional Dependencies**

مدخلات تصبح مطلوبة عندما تنطبق ظروف معينة.

أمثلة:

- Sensitivity Analysis Results.
- Expert Assessments.
- Scenario Models.
- Forecasting Data.
- Longitudinal Evidence.
- Additional Measurement Information.

**C. Informational Dependencies**

معلومات مساندة تساعد في تفسير النتائج، دون أن تكون شرطاً أساسياً في جميع الحالات.

أمثلة:

- Industry Background.
- Historical Context.
- Supplementary Research.
- Related Project Documentation.

### 6. الحد الأدنى لمتطلبات المدخلات | Minimum Input Requirements

قبل بدء التقييم، يجب أن تتوافر المعلومات التالية بحسب طبيعة الحالة:

| المتطلب | الوصف |
|---|---|
| Claim or Hypothesis ID | معرف الادعاء أو الفرضية |
| Assessment Question | السؤال الذي يخضع للتقييم |
| Assessment Objective | الهدف من التقييم |
| Assessment Scope | نطاق التقييم |
| Evidence References | مراجع الأدلة المرتبطة |
| Evidence Quality Results | نتائج تقييم جودة الأدلة |
| Evidence Synthesis Findings | نتائج تركيب الأدلة |
| Evidence Strength Result | نتيجة تقييم قوة الأدلة |
| Evidence Sufficiency Result | نتيجة تقييم كفاية الأدلة |
| Assumption Records | الافتراضات المرتبطة |
| Known Limitations | القيود المعروفة |
| Context Information | المعلومات السياقية |
| Related Assessment Records | سجلات التقييم المرتبطة |

إذا غاب أحد المدخلات، يجب تحديد ما إذا كان غيابه:

- لا يؤثر جوهرياً في نطاق التقييم.
- يحد من دقة التقييم.
- يمنع إصدار نتيجة موثوقة.
- يتطلب العودة إلى وظيفة سابقة لاستكمال العمل.

لا يجوز افتراض أن عدم وجود سجل يعني عدم وجود حالة عدم يقين.

### 7. الاعتماديات حسب نوع عدم اليقين | Uncertainty-Specific Dependencies

تختلف المدخلات المطلوبة باختلاف طبيعة عدم اليقين.

| نوع عدم اليقين | الاعتماديات ذات الصلة |
|---|---|
| Epistemic Uncertainty | الأدبيات والبيانات المتاحة والفجوات المعرفية |
| Aleatory Uncertainty | بيانات التباين الطبيعي أو التشغيلي |
| Measurement Uncertainty | أدوات القياس ودقتها ومعايرتها |
| Methodological Uncertainty | تصميم الاختبارات وطرق التحليل والقيود المنهجية |
| Model Uncertainty | افتراضات النماذج وبنيتها وبياناتها |
| Assumption Uncertainty | سجلات الافتراضات والأدلة الداعمة |
| Contextual Uncertainty | البيانات السياقية والتغيرات الخارجية |
| Future Outcome Uncertainty | السيناريوهات والاتجاهات والبيانات التاريخية |

يجب مراعاة أن بعض أنواع عدم اليقين قد تتداخل. فمثلاً، قد تتأثر النتائج بعدم اليقين المعرفي وعدم اليقين المرتبط بالتباين الطبيعي في الوقت نفسه.

ولا ينبغي تصنيف كل اختلاف بين النتائج على أنه Uncertainty دون تحديد مصدر الاختلاف وطبيعته.

### 8. التعامل مع حالات فشل الاعتماديات | Dependency Failure Handling

يجب تسجيل الحالات التالية عند حدوثها:

| الحالة | الوصف | المعالجة |
|---|---|---|
| Missing Assessment Results | غياب نتائج تقييم سابقة | طلب استكمال النتائج |
| Incomplete Evidence Traceability | عدم اكتمال التتبع | مراجعة سجلات F01 |
| Missing Quality Appraisal | غياب تقييم الجودة | الرجوع إلى F02 |
| Missing Synthesis Findings | غياب نتائج تركيب الأدلة | الرجوع إلى F03 |
| Missing Strength or Sufficiency Assessment | غياب نتيجة F04 | استكمال التقييم السابق |
| Unclear Assumption | افتراض غير محدد أو غير موثق | توضيح الافتراض ومصدره |
| Incomplete Context | نقص المعلومات السياقية | استكمال السياق أو توثيق أثر النقص |
| Unclassified Uncertainty | مصدر عدم يقين غير مصنف | إجراء مراجعة وتصنيف مناسب |
| Conflicting Assessment Results | اختلاف نتائج التقييمات السابقة | تحديد مصدر الاختلاف وأثره |
| Outdated Information | معلومات لم تعد تمثل السياق الحالي | التحقق من صلاحيتها وتحديثها |
| Inaccessible Source | تعذر الوصول إلى المصدر | توثيق الحالة وأثرها |
| Unclear Measurement Basis | غياب أساس القياس أو حدوده | مراجعة بيانات القياس والمنهجية |
| Unverified Assumption | افتراض لم يخضع للتحقق | توثيق وضعه ودرجة تأثيره |
| Incomplete Uncertainty Context | نقص سياق حالة عدم اليقين | استكمال المعلومات أو توثيق القيود |

#### تصنيف أثر فشل الاعتماديات

تُصنف المشكلات إلى ثلاث فئات:

1. **Correctable Dependency Issue:** مشكلة يمكن معالجتها باستكمال المعلومات أو تصحيح السجل.
2. **Assessment Limitation:** نقص لا يمنع التقييم، لكنه يفرض قيوداً على النتائج.
3. **Assessment Blocker:** نقص جوهري يمنع إصدار تقييم يمكن الدفاع عنه.

يجب تسجيل سبب التصنيف وأثره والإجراء المطلوب.

### 9. سجل الاعتماديات | Dependency Record

يُقترح إنشاء:

**L3-F05-R01 | Uncertainty & Confidence Dependency Record**

الحقول المطلوبة:

1. Dependency Record ID.
2. Dependency ID.
3. Source Function.
4. Receiving Function.
5. Dependency Category.
6. Required Input.
7. Related Claim or Hypothesis.
8. Related Evidence IDs.
9. Related Assessment IDs.
10. Dependency Purpose.
11. Minimum Acceptance Condition.
12. Dependency Status.
13. Missing or Incomplete Information.
14. Impact if Unavailable.
15. Required Action.
16. Responsible Person.
17. Target Completion Date.
18. Evidence Reference.
19. Review Date.
20. Related Records.
21. Notes.

### 10. متطلبات التسليم | Handover Requirements

#### A. العلاقة مع الوظائف السابقة

يجب أن تحافظ F05 على سلامة النتائج الواردة من F01 إلى F04.

عند اكتشاف خلل في نتيجة سابقة، لا تقوم F05 بتعديلها مباشرة. تسجل المشكلة وتحدد الوظيفة المسؤولة عن مراجعتها.

#### B. التسليم إلى Layer 4

يجب أن تتيح F05 المعلومات التالية:

- مصادر عدم اليقين الرئيسية.
- تصنيف عدم اليقين.
- أثر عدم اليقين على الاستنتاجات.
- الافتراضات الحرجة.
- نتائج تقييم الثقة ومبرراتها.
- القيود المتبقية.
- إمكانية تقليل عدم اليقين.
- المعلومات الإضافية التي قد تغير التقييم.

تستخدم Layer 4 هذه النتائج ضمن عملية اتخاذ القرار. ولا تحدد F05 القرار النهائي أو عتباته.

### 11. شروط اكتمال الاعتماديات | Dependency Completion Conditions

تُعتبر متطلبات الاعتماديات مستوفاة عندما:

1. تكون مصادر المدخلات محددة.
2. تكون نتائج الوظائف السابقة متاحة أو موثقة القيود.
3. تكون الادعاءات والفرضيات مرتبطة بالمدخلات.
4. تكون مصادر عدم اليقين قابلة للتتبع.
5. تكون الافتراضات المؤثرة موثقة.
6. تكون طبيعة المدخلات وتصنيفاتها واضحة.
7. تكون حالات النقص والتعارض مسجلة.
8. يكون أثر غياب المدخلات محدداً.
9. تكون متطلبات التسليم واضحة.
10. تكون حالات منع التقييم أو تقييده موثقة.

---

## خلاصة Section 2

تحدد هذه المسودة اعتماديات F05 عبر ثلاث طبقات من المدخلات:

- نتائج تأسيس المشكلة والفرصة من Layer 1.
- نتائج تصميم الحل والتحقق والجدوى من Layer 2.
- نتائج محرك الأدلة والتقييم من F01 إلى F04.

كما تميز بين أنواع عدم اليقين، وتحدد حالات فشل الاعتماديات، ومتطلبات التتبع والتسليم.

**الحالة: Section 2 | Dependencies، مسودة للمراجعة والاعتماد.**

بعد اعتماد هذا القسم، ننتقل إلى **Section 3 | Validation Requirements**، مع التركيز على كيفية التحقق من سلامة تقييم عدم اليقين والثقة، والتمييز بين صحة عملية التقييم والنتيجة التي تصدر عنها.

## User

اعتمدي

## ChatGPT

تم اعتماد **L3-F05 | Section 2: Dependencies**.

أصبحت الأقسام المعتمدة حتى الآن:

1. Purpose & Functional Boundaries.
2. Dependencies.

ننتقل إلى القسم الثالث.

# L3-F05 | Uncertainty & Confidence Assessment

## Section 3: Validation Requirements

**مسودة للمراجعة**

### 1. الغرض | Purpose

يحدد هذا القسم متطلبات التحقق من سلامة عملية تقييم عدم اليقين والثقة، ومدى ملاءمة المعايير المستخدمة، ودقة تحديد مصادر عدم اليقين، وسلامة تفسير أثرها على النتائج.

يركز التحقق على سلامة العملية ومنهجيتها وقابلية مراجعة نتائجها.

يجب التمييز بين:

- **Process Validation:** التحقق من سلامة عملية التقييم.
- **Assessment Result:** النتيجة التي توصل إليها التقييم بشأن عدم اليقين أو الثقة.

اجتياز عملية التحقق لا يعني بالضرورة أن مستوى الثقة مرتفع، كما أن وجود عدم يقين مرتفع لا يعني أن عملية التقييم غير سليمة.

### 2. مبادئ التحقق | Validation Principles

تعتمد الوظيفة على اثني عشر مبدأ:

1. **Assessment Criteria Appropriateness:** ملاءمة معايير تقييم عدم اليقين والثقة.
2. **Uncertainty Identification Accuracy:** دقة تحديد مصادر عدم اليقين.
3. **Classification Integrity:** سلامة تصنيف أنواع عدم اليقين.
4. **Impact Assessment Integrity:** سلامة تقييم أثر عدم اليقين.
5. **Assumption Traceability:** إمكانية تتبع الافتراضات ومصادرها.
6. **Evidence Integration Integrity:** الاستخدام الصحيح لنتائج F01 إلى F04.
7. **Confidence Assessment Integrity:** سلامة تقييم الثقة ومبرراته.
8. **Uncertainty Reduction Integrity:** ملاءمة تقييم فرص تقليل عدم اليقين.
9. **Contextual Appropriateness:** مراعاة السياق وطبيعة التقييم.
10. **Interpretation Transparency:** وضوح التفسير وعدم المبالغة في النتائج.
11. **Reviewer Independence:** استقلالية المراجعة عند الحاجة.
12. **Controlled Reassessment:** ضبط إعادة التقييم والتغييرات.

### 3. أبعاد التحقق | Validation Dimensions

أقترح اعتماد اثني عشر بُعداً:

| الرمز | بُعد التحقق | الغرض |
|---|---|---|
| VD01 | Scope & Question Alignment | التأكد من ارتباط التقييم بالسؤال والنطاق |
| VD02 | Criteria Appropriateness | التأكد من ملاءمة معايير التقييم |
| VD03 | Uncertainty Identification | التحقق من تحديد مصادر عدم اليقين |
| VD04 | Uncertainty Classification | التحقق من سلامة التصنيف |
| VD05 | Impact Assessment | مراجعة تقدير أثر عدم اليقين |
| VD06 | Assumption Assessment | التحقق من الافتراضات ومصادرها |
| VD07 | Evidence Integration | التأكد من الاستخدام الصحيح لنتائج الوظائف السابقة |
| VD08 | Confidence Assessment | مراجعة سلامة تقييم الثقة |
| VD09 | Uncertainty Reduction Assessment | التحقق من تقييم فرص تقليل عدم اليقين |
| VD10 | Contextual & Limitation Transparency | التأكد من مراعاة السياق والقيود |
| VD11 | Reviewer Independence | مراجعة استقلالية التقييم |
| VD12 | Traceability & Interpretation Integrity | التحقق من التتبع وسلامة التفسير |

### 4. طرق التحقق | Validation Methods

تُستخدم طرق التحقق التالية بحسب طبيعة التقييم:

| الطريقة | الاستخدام |
|---|---|
| Assessment Criteria Review | مراجعة ملاءمة المعايير |
| Uncertainty Source Verification | التحقق من مصادر عدم اليقين |
| Classification Review | مراجعة التصنيف |
| Impact Assessment Review | مراجعة تقدير الأثر |
| Assumption Verification | فحص الافتراضات ومصادرها |
| Evidence Cross-Check | مقارنة نتائج F05 بمخرجات F01 إلى F04 |
| Confidence Rationale Review | مراجعة مبررات مستوى الثقة |
| Sensitivity Analysis Review | فحص أثر تغير الافتراضات والمدخلات |
| Alternative Interpretation Review | مراجعة التفسيرات البديلة |
| Independent Assessment | إجراء تقييم مستقل عند الحاجة |
| Expert Review | الاستعانة بخبير متخصص عند الضرورة |
| Traceability Audit | تدقيق مسارات التتبع |

لا يلزم استخدام جميع الطرق في كل حالة. يحدد الاختيار وفق أهمية التقييم، وطبيعة الأدلة، ومستوى التعقيد، وعواقب الخطأ.

### 5. سجل التحقق | Validation Record

يُقترح إنشاء:

**L3-F05-R02 | Uncertainty & Confidence Validation Record**

الحقول المطلوبة:

1. Validation Record ID.
2. Validation ID.
3. Related Claim or Hypothesis.
4. Related Assessment ID.
5. Related Evidence IDs.
6. Validation Objective.
7. Validation Dimension.
8. Validation Criteria.
9. Validation Method.
10. Expected Condition.
11. Observed Condition.
12. Validation Result.
13. Identified Issues.
14. Impact on Assessment.
15. Corrective Action.
16. Reviewer.
17. Review Date.
18. Evidence Reference.
19. Related Records.
20. Notes.

### 6. نتائج التحقق | Validation Result Classification

تعتمد خمسة تصنيفات:

| النتيجة | المعنى |
|---|---|
| Verified | استوفى التقييم متطلبات التحقق |
| Verified with Limitations | اجتاز التحقق مع وجود قيود موثقة |
| Not Verified | لم يستوفِ المتطلبات |
| Inconclusive | لا تتوافر معلومات كافية لإصدار نتيجة تحقق |
| Not Applicable | البُعد أو المتطلب غير منطبق على الحالة |

يجب عدم الخلط بين هذه التصنيفات وبين نتائج تقييم الثقة.

على سبيل المثال، يمكن أن تكون عملية التقييم Verified مع كون Confidence Assessment منخفضاً، إذا كانت العملية سليمة والأدلة تبرر مستوى ثقة محدوداً.

### 7. متطلبات اتساق التقييم | Assessment Consistency Requirements

يجب الالتزام بالآتي:

1. استخدام معايير متناسبة مع طبيعة عدم اليقين.
2. تطبيق التصنيفات بصورة متسقة.
3. توثيق مبررات اختلاف النتائج بين الحالات المتشابهة.
4. عدم استخدام درجات رقمية دون أساس مناسب.
5. عدم الخلط بين التباين الطبيعي ونقص المعرفة.
6. عدم اعتبار كل تعارض بين الأدلة دليلاً على ضعف الثقة دون تحليل.
7. مراعاة نتائج F02 وF03 وF04.
8. توثيق أثر الافتراضات على النتائج.
9. المحافظة على التفسيرات البديلة ذات الصلة.
10. عدم اعتبار غياب معلومات عدم اليقين دليلاً على غياب عدم اليقين نفسه.

### 8. متطلبات مراجعة الافتراضات | Assumption Validation Requirements

يجب التحقق من:

- وضوح الافتراض.
- وجود مصدر أو مبرر له.
- ارتباطه بالنتيجة.
- مدى دعمه بالأدلة.
- أثر فشله المحتمل.
- إمكانية اختباره.
- وجود افتراضات بديلة عند الحاجة.
- توثيق التغييرات التي تطرأ عليه.

يجب تحديد الافتراضات الحرجة التي قد يؤدي فشلها إلى تغيير جوهري في الاستنتاج.

### 9. متطلبات تقييم الثقة | Confidence Assessment Validation

يجب التأكد من أن تقييم الثقة:

1. يستند إلى نتائج الأدلة السابقة.
2. يراعي جودة الأدلة وقوتها وكفايتها.
3. يراعي التعارضات والقيود.
4. يوضح مصادر عدم اليقين.
5. يحدد الافتراضات المؤثرة.
6. يوضح أسباب مستوى الثقة المقرر.
7. يتجنب النسب الرقمية غير المبررة.
8. يميز بين الثقة في الاستنتاج والثقة في القرار.
9. يوضح ما يمكن أن يغير مستوى الثقة.
10. يحافظ على قابلية إعادة التقييم.

### 10. المراجعة المستقلة | Independent Review Requirements

عندما تستدعي أهمية التقييم مراجعة مستقلة، يجب:

- تحديد مسؤوليات المراجع.
- توثيق خبرته ذات الصلة.
- الإفصاح عن تضارب المصالح المحتمل.
- تسجيل تقييمه بصورة مستقلة قبل التسوية.
- توثيق الاختلافات.
- توثيق أسباب قبول أو رفض التعديلات.
- الاحتفاظ بالتقييمات السابقة.

لا يُفرض استخدام Inter-Rater Agreement Statistic بصورة موحدة. يُستخدم فقط عندما تكون طبيعة البيانات ومعايير التقييم تسمح بذلك.

### 11. معالجة نتائج التحقق | Validation Issue Handling

عند اكتشاف خلل، يجب:

1. تسجيل المشكلة.
2. تحديد بُعد التحقق المتأثر.
3. تحديد أثر المشكلة على تقييم عدم اليقين أو الثقة.
4. تحديد ما إذا كانت المشكلة قابلة للتصحيح.
5. تحديد الإجراء المطلوب.
6. تعيين المسؤول.
7. إعادة التحقق بعد المعالجة.
8. توثيق النتيجة الجديدة.

يجب التمييز بين خلل في عملية التقييم وبين وجود قيد حقيقي في الأدلة لا يمكن إزالته.

### 12. شروط اكتمال التحقق | Validation Completion Conditions

تُعتبر متطلبات التحقق مستوفاة عندما:

1. تكون معايير التقييم مناسبة.
2. تكون مصادر عدم اليقين محددة.
3. يكون تصنيف عدم اليقين مبرراً.
4. يكون أثر عدم اليقين موثقاً.
5. تكون الافتراضات قابلة للتتبع.
6. تكون نتائج F01 إلى F04 مستخدمة بصورة صحيحة.
7. تكون مبررات الثقة واضحة.
8. تكون فرص تقليل عدم اليقين مقيمة.
9. تكون القيود والتفسيرات البديلة موثقة.
10. تكون المراجعة المستقلة منفذة عند الحاجة.
11. تكون نتائج التحقق مسجلة.
12. تكون الإجراءات التصحيحية موثقة.
13. تكون النتائج قابلة للمراجعة وإعادة التحقق.

### 13. الأساس البحثي | Research Foundation

تستند متطلبات التحقق المقترحة إلى مبادئ من:

- **EFSA (2018):** منهجية تحليل عدم اليقين وتحديد مصادره وتوثيق أثره.
- **Morgan & Henrion (1990):** تحليل عدم اليقين والافتراضات في النماذج والتحليلات الكمية.
- **Spiegelhalter & Riesch (2011):** التمييز بين أنواع عدم اليقين وحدود المعرفة.
- **Saltelli et al. (2008):** تحليل الحساسية وتأثير الافتراضات والمدخلات على النتائج.
- **Howard (1966):** العلاقة بين المعلومات وعدم اليقين وقيمة المعلومات في دعم القرارات.

هذه المصادر تدعم المبادئ والمنهجيات العامة. أما أبعاد التحقق الاثنا عشر وسجل التحقق وتصنيف نتائجه فهي عناصر تصميمية مقترحة خاصة بالإطار.

---

## نتيجة Section 3

تحدد هذه المسودة آلية للتحقق من سلامة عملية تقييم عدم اليقين والثقة، مع المحافظة على الفصل بين:

- سلامة عملية التقييم.
- مستوى عدم اليقين الفعلي.
- مستوى الثقة المبرر.
- الثقة في القرار النهائي.

**الحالة: Section 3 | Validation Requirements، مسودة للمراجعة والاعتماد.**

بعد اعتماد القسم، ننتقل إلى **Section 4 | Exit Criteria**.

## User

اعتمدي واكملي

## ChatGPT

تم اعتماد **L3-F05 | Section 3: Validation Requirements**.

أصبحت ثلاثة أقسام معتمدة. ننتقل إلى القسم الرابع.

# L3-F05 | Uncertainty & Confidence Assessment

## Section 4: Exit Criteria

**مسودة للمراجعة**

### 1. الغرض | Purpose

يحدد هذا القسم الشروط التي يجب استيفاؤها قبل اعتبار وظيفة L3-F05 مكتملة، والتأكد من أن نتائج تقييم عدم اليقين والثقة موثقة وقابلة للمراجعة والتسليم إلى Layer 4.

إغلاق الوظيفة لا يعني بالضرورة انخفاض عدم اليقين أو ارتفاع مستوى الثقة. فقد تكون النتيجة النهائية موثقة وسليمة منهجياً، مع بقاء عدم يقين مرتفع أو ثقة محدودة.

### 2. مبادئ الإغلاق | Exit Principles

تعتمد عشرة مبادئ:

1. **Scope Completion:** استكمال التقييم ضمن النطاق المحدد.
2. **Uncertainty Identification:** تحديد مصادر عدم اليقين ذات الصلة.
3. **Classification Completeness:** تصنيف مصادر عدم اليقين بصورة مناسبة.
4. **Impact Transparency:** توثيق أثر عدم اليقين.
5. **Assumption Coverage:** تحديد الافتراضات المؤثرة وتقييمها.
6. **Confidence Justification:** توثيق مبررات مستوى الثقة.
7. **Evidence Integration:** استخدام نتائج الوظائف السابقة بصورة صحيحة.
8. **Validation Completion:** استكمال متطلبات التحقق.
9. **Traceability Integrity:** ضمان إمكانية تتبع النتائج ومبرراتها.
10. **Handover Readiness:** ضمان جاهزية النتائج للتسليم.

### 3. معايير الإغلاق | Exit Criteria

أقترح اعتماد أربعة عشر معياراً:

| الرمز | المعيار | متطلبات الاستيفاء |
|---|---|---|
| L3-F05-EC01 | Scope Completion | اكتمال التقييم ضمن النطاق المحدد |
| L3-F05-EC02 | Input Completeness | توفر المدخلات أو توثيق القيود الناتجة عن نقصها |
| L3-F05-EC03 | Uncertainty Identification | تحديد مصادر عدم اليقين ذات الصلة |
| L3-F05-EC04 | Uncertainty Classification | تصنيف مصادر عدم اليقين وتوثيق مبررات التصنيف |
| L3-F05-EC05 | Uncertainty Impact Assessment | توثيق أثر عدم اليقين على النتائج |
| L3-F05-EC06 | Assumption Assessment | تحديد الافتراضات المؤثرة وتقييمها |
| L3-F05-EC07 | Evidence Integration | دمج نتائج F01 إلى F04 دون تغيير نتائجها الأصلية |
| L3-F05-EC08 | Confidence Assessment | استكمال تقييم الثقة وتوثيق مبرراته |
| L3-F05-EC09 | Uncertainty Reduction Assessment | تقييم إمكانية تقليل عدم اليقين |
| L3-F05-EC10 | Limitations & Alternative Interpretations | توثيق القيود والتفسيرات البديلة ذات الصلة |
| L3-F05-EC11 | Validation Completion | استكمال متطلبات التحقق |
| L3-F05-EC12 | Assessment Traceability | اكتمال التتبع بين الأدلة والنتائج |
| L3-F05-EC13 | Unresolved Issues Documentation | توثيق المسائل غير المحسومة وأثرها |
| L3-F05-EC14 | Handover Readiness | جاهزية النتائج للتسليم إلى Layer 4 |

### 4. متطلبات الإغلاق حسب طبيعة عدم اليقين

يجب مراعاة اختلاف متطلبات الإغلاق بحسب طبيعة الحالة:

| النوع | متطلبات الإغلاق |
|---|---|
| Epistemic Uncertainty | توثيق الفجوات المعرفية ومصادر المعلومات غير المتاحة |
| Aleatory Uncertainty | توثيق التباين الطبيعي أو التشغيلي وطريقة تمثيله |
| Measurement Uncertainty | توثيق دقة القياس وحدوده وأثرها |
| Methodological Uncertainty | توثيق القيود المرتبطة بالتصميم والمنهجية |
| Model Uncertainty | توثيق افتراضات النموذج وحدود صلاحيته |
| Assumption Uncertainty | تحديد الافتراضات ومبرراتها وأثر فشلها |
| Contextual Uncertainty | توثيق المتغيرات السياقية غير المستقرة |
| Future Outcome Uncertainty | توثيق السيناريوهات والافتراضات المرتبطة بالمستقبل |

قد تنطبق أكثر من فئة على التقييم نفسه. ولا يُشترط تقليل جميع مصادر عدم اليقين حتى يتم الإغلاق، وإنما يجب تحديدها وفهم أثرها وتوثيقها.

### 5. حالات الإغلاق | Closure Status

تعتمد خمس حالات:

| الحالة | المعنى |
|---|---|
| Complete | استيفاء جميع متطلبات الإغلاق |
| Complete with Limitations | استيفاء المتطلبات مع وجود قيود موثقة |
| Incomplete | وجود متطلبات لم تستكمل |
| Blocked | وجود عائق يمنع إصدار تقييم قابل للدفاع عنه |
| Reopened | إعادة فتح تقييم سبق إغلاقه بسبب معلومات أو تغييرات جديدة |

**ضوابط التطبيق:**

- Complete لا تعني أن عدم اليقين منخفض.
- Complete with Limitations تسمح بالتسليم مع توضيح القيود وأثرها.
- Incomplete تعني وجود أعمال قابلة للاستكمال.
- Blocked تعني أن النتيجة غير جاهزة للاعتماد بسبب عائق جوهري.
- Reopened تحفظ تاريخ التقييم السابق وتوثق سبب إعادة فتحه.

### 6. معالجة المسائل غير المحسومة | Unresolved Issues Handling

تصنف المسائل غير المحسومة إلى:

**A. Correctable Assessment Issue**

مشكلة يمكن معالجتها باستكمال البيانات أو تحسين التقييم.

**B. Uncertainty Limitation**

مصدر عدم يقين حقيقي لا يمكن إزالته بالكامل في الوقت الحالي، لكنه قابل للتوثيق والتقييم.

**C. Assessment Blocker**

مشكلة تمنع إصدار نتيجة موثوقة، مثل غياب مدخل جوهري أو عدم إمكانية التحقق من أساس التقييم.

يجب تسجيل كل حالة مع تحديد أثرها والمسؤول والإجراء المطلوب.

### 7. تقرير الإغلاق | Closure Report

يُقترح إنشاء:

**L3-F05-CR01 | Uncertainty & Confidence Closure Report**

الحقول المطلوبة:

1. Closure Report ID.
2. Function ID.
3. Function Name.
4. Assessment Scope.
5. Related Claims & Hypotheses.
6. Assessment Objectives.
7. Input Completeness Status.
8. Uncertainty Identification Summary.
9. Uncertainty Classification Summary.
10. Uncertainty Impact Assessment Summary.
11. Assumption Assessment Summary.
12. Confidence Assessment Result.
13. Confidence Assessment Rationale.
14. Uncertainty Reduction Assessment.
15. Remaining Uncertainty.
16. Known Limitations.
17. Alternative Interpretations.
18. Validation Results.
19. Unresolved Issues.
20. Closure Status.
21. Handover to Layer 4.
22. Closure Rationale.
23. Prepared By.
24. Reviewed By.
25. Approval Status.
26. Closure Date.
27. Version.
28. Related Records.
29. Notes.

### 8. متطلبات التسليم | Handover Requirements

#### إلى Layer 4 | Decision Assessment

يجب أن تتضمن حزمة التسليم:

- Uncertainty Identification Results.
- Uncertainty Classification Results.
- Uncertainty Impact Assessment.
- Assumption Assessment Results.
- Confidence Assessment Results.
- Uncertainty Reduction Assessment.
- Remaining Limitations.
- Unresolved Issues.
- Validation Results.
- Evidence References and Traceability.

يجب أن تكون النتائج واضحة بما يكفي لتسمح لـLayer 4 باستخدامها ضمن منطق القرار، دون أن تحدد F05 القرار نيابة عنها.

كما يجب أن توضح الحزمة الحالات التي قد يستدعي فيها ارتفاع عدم اليقين جمع معلومات إضافية قبل اتخاذ قرار يتطلب التزاماً كبيراً أو يصعب الرجوع عنه.

### 9. محفزات إعادة الفتح | Reopening Triggers

تُعاد مراجعة F05 عند حدوث أحد الآتي:

1. ظهور أدلة جديدة ذات أثر جوهري.
2. تغيير نتائج جودة الأدلة في F02.
3. تغيير نتائج تركيب الأدلة في F03.
4. تغيير نتائج القوة أو الكفاية في F04.
5. اكتشاف افتراض غير صحيح أو غير مدعوم.
6. تغير السياق المؤثر في النتائج.
7. ظهور مصدر جديد لعدم اليقين.
8. اكتشاف خطأ في تصنيف عدم اليقين.
9. تغير مستوى الثقة نتيجة معلومات جديدة.
10. ظهور نتيجة اختبار أو تجربة تؤثر في الاستنتاج.

يجب توثيق سبب إعادة الفتح والنتائج السابقة والمعلومات الجديدة والنتائج المعدلة، مع الحفاظ على تاريخ التقييم الأصلي.

### 10. حزمة الإغلاق | Closure Package

تتضمن حزمة إغلاق F05 السجلات التالية:

| الرمز | السجل |
|---|---|
| R01 | Uncertainty & Confidence Dependency Record |
| R02 | Uncertainty & Confidence Validation Record |
| R03 | Uncertainty Identification Record |
| R04 | Uncertainty Classification Record |
| R05 | Uncertainty Impact Assessment Record |
| R06 | Assumption Assessment Record |
| R07 | Confidence Assessment Record |
| R08 | Uncertainty Reduction Assessment Record |
| R09 | Uncertainty & Confidence Assessment Report |
| R10 | Uncertainty & Confidence Summary |
| R11 | Quality Control & Review Record |
| R12 | Uncertainty Assessment Traceability Record |
| CR01 | Uncertainty & Confidence Closure Report |

تُدرج السجلات المنطبقة على الحالة، مع توثيق سبب عدم انطباق أي سجل مشروط.

### 11. الأساس البحثي | Research Foundation

تستند معايير الإغلاق المقترحة إلى مبادئ من:

- EFSA (2018): تحليل مصادر عدم اليقين وتوثيق أثرها.
- Spiegelhalter & Riesch (2011): التعامل مع حدود المعرفة وعدم اليقين العميق.
- Morgan & Henrion (1990): توثيق الافتراضات ومصادر عدم اليقين.
- Saltelli et al. (2008): استخدام تحليل الحساسية لفهم تأثير المتغيرات والافتراضات.

هذه المراجع تدعم الأساس المنهجي العام، بينما معايير الإغلاق الأربعة عشر وحالات الإغلاق وبنية تقرير الإغلاق هي مقترحات تصميمية خاصة بالإطار.

---

## خلاصة Section 4

تتضمن مسودة الإغلاق:

- عشرة مبادئ.
- أربعة عشر معياراً.
- متطلبات خاصة بأنواع عدم اليقين.
- خمس حالات للإغلاق.
- ثلاثة تصنيفات للمسائل غير المحسومة.
- تقرير إغلاق من 29 حقلاً.
- متطلبات تسليم إلى Layer 4.
- عشرة محفزات لإعادة الفتح.
- حزمة إغلاق تضم R01 إلى R12 وCR01.

**الحالة: Section 4 | Exit Criteria، مسودة للمراجعة والاعتماد.**

بعد اعتمادك، ننتقل إلى **Section 5 | Quality Controls**.

## User

اعتمدي واكملي

## ChatGPT

تم اعتماد **L3-F05 | Section 4: Exit Criteria**.

ننتقل إلى القسم الخامس، مع المحافظة على حدود الوظيفة وعلاقتها بالوظائف السابقة واللاحقة.

# L3-F05 | Uncertainty & Confidence Assessment

## Section 5: Quality Controls

**مسودة للمراجعة**

### 1. الغرض | Purpose

تهدف ضوابط الجودة إلى ضمان سلامة عملية تحديد عدم اليقين وتصنيفه وتقييم أثره، ومراجعة الافتراضات وتقدير مستوى الثقة.

تركز هذه الضوابط على دقة التقييم، وشفافية المبررات، وسلامة التكامل مع نتائج L3-F01 إلى L3-F04، وإمكانية إعادة التقييم عند ظهور معلومات جديدة.

يجب التمييز بين:

- **Quality Control of Assessment:** مراقبة جودة عملية التقييم وسلامة تطبيقها.
- **Uncertainty & Confidence Assessment:** تنفيذ التقييم وإصدار نتائجه.

اجتياز ضوابط الجودة لا يعني أن مستوى الثقة مرتفع، وإنما يعني أن عملية التقييم خضعت للضوابط المطلوبة.

### 2. مبادئ ضبط الجودة | Quality Control Principles

تعتمد الوظيفة أربعة عشر مبدأ:

1. **Assessment Criteria Integrity:** ملاءمة معايير التقييم لطبيعة عدم اليقين.
2. **Uncertainty Identification Accuracy:** دقة تحديد مصادر عدم اليقين.
3. **Classification Consistency:** اتساق تصنيف مصادر عدم اليقين.
4. **Impact Assessment Integrity:** سلامة تقييم أثر عدم اليقين.
5. **Assumption Verification:** التحقق من الافتراضات المؤثرة.
6. **Evidence Integration Integrity:** سلامة استخدام نتائج الوظائف السابقة.
7. **Confidence Assessment Transparency:** وضوح مبررات تقييم الثقة.
8. **Uncertainty Reduction Integrity:** سلامة تقييم خيارات تقليل عدم اليقين.
9. **Contextual Consistency:** مراعاة السياق عند تفسير النتائج.
10. **No False Precision:** منع الدقة الرقمية غير المدعومة.
11. **Reviewer Independence:** استقلالية المراجعة.
12. **Controlled Reassessment:** ضبط عمليات إعادة التقييم.
13. **Traceability Integrity:** ضمان تتبع النتائج ومصادرها.
14. **Record Completeness & Integrity:** اكتمال السجلات وسلامة محتواها.

### 3. ضوابط الجودة | Quality Controls

| الرمز | ضابط الجودة | نطاق الرقابة |
|---|---|---|
| L3-F05-QC01 | Assessment Criteria Appropriateness | التأكد من ملاءمة معايير التقييم |
| L3-F05-QC02 | Uncertainty Identification Accuracy | التأكد من تحديد مصادر عدم اليقين ذات الصلة |
| L3-F05-QC03 | Uncertainty Classification Integrity | مراجعة صحة التصنيف واتساقه |
| L3-F05-QC04 | Impact Assessment Accuracy | مراجعة مبررات تقدير الأثر |
| L3-F05-QC05 | Assumption Assessment Integrity | التأكد من توثيق الافتراضات ومصادرها |
| L3-F05-QC06 | Evidence Integration Integrity | التأكد من استخدام نتائج F01-F04 دون تحريف |
| L3-F05-QC07 | Confidence Assessment Integrity | مراجعة الأساس الذي استند إليه تقييم الثقة |
| L3-F05-QC08 | Uncertainty Reduction Assessment | مراجعة واقعية خيارات تقليل عدم اليقين |
| L3-F05-QC09 | Context & Limitation Transparency | التأكد من توثيق القيود والسياق |
| L3-F05-QC10 | False Precision Prevention | منع استخدام درجات أو نسب غير مبررة |
| L3-F05-QC11 | Reviewer Independence | التحقق من استقلالية المراجعة |
| L3-F05-QC12 | Reassessment & Change Control | ضبط التغييرات وإعادة التقييم |
| L3-F05-QC13 | Assessment Rationale Traceability | ربط النتائج بمبرراتها ومصادرها |
| L3-F05-QC14 | Record Completeness & Integrity | ضمان اكتمال السجلات وسلامتها |

### 4. مراحل تطبيق ضوابط الجودة | Quality Control Stages

تطبق الضوابط عبر أربع مراحل:

**A. Pre-Assessment Review**

قبل بدء التقييم:

- التأكد من اكتمال المدخلات الأساسية.
- مراجعة نتائج الوظائف السابقة.
- التحقق من وضوح نطاق التقييم والأسئلة المرتبطة به.
- التأكد من ملاءمة معايير التصنيف والتقييم.
- تحديد متطلبات المراجعة المستقلة عند الحاجة.

**B. Assessment Process Review**

أثناء التقييم:

- مراجعة دقة تحديد مصادر عدم اليقين.
- التأكد من التمييز بين Epistemic وAleatory Uncertainty.
- مراجعة الافتراضات ومصادرها.
- التأكد من عدم إغفال القيود المؤثرة.
- التحقق من ارتباط كل نتيجة بمبرراتها.

**C. Post-Assessment Review**

بعد استكمال التقييم:

- مراجعة اتساق النتائج.
- التحقق من سلامة تقييم الثقة.
- التأكد من عدم وجود دقة رقمية مصطنعة.
- مراجعة التفسيرات البديلة.
- التأكد من وضوح القيود المتبقية.
- مراجعة جاهزية النتائج للتسليم.

**D. Independent Quality Review**

عند الحاجة إلى مراجعة مستقلة:

- فحص عينة من سجلات التقييم أو كاملها حسب مستوى المخاطر.
- مراجعة الافتراضات المؤثرة.
- فحص المبررات المرتبطة بمستوى الثقة.
- التحقق من سلامة الاستنتاجات في ضوء الأدلة المتاحة.
- توثيق الاختلافات بين المقيّمين وطرق معالجتها.

لا يشترط تطبيق مراجعة مستقلة على كل حالة؛ ويحدد نطاقها وفق أهمية التقييم وحساسية النتائج ومستوى المخاطر.

### 5. تصنيف ملاحظات الجودة | Quality Findings Classification

تعتمد ثلاثة مستويات:

| التصنيف | التعريف | مثال |
|---|---|---|
| Minor | قصور محدود لا يغير جوهر نتيجة التقييم | نقص توثيق تفصيلي غير مؤثر |
| Major | قصور يؤثر في موثوقية التقييم أو تفسير نتائجه | عدم تقييم افتراض مؤثر |
| Critical | خلل جوهري يجعل نتائج التقييم غير قابلة للاعتماد | تجاهل مصدر عدم يقين جوهري أو إصدار مستوى ثقة دون أساس قابل للتحقق |

**قواعد المعالجة:**

- Minor: يوثق ويعالج وفق متطلبات المراجعة.
- Major: يتطلب إجراءً تصحيحياً وإعادة تقييم الجزء المتأثر.
- Critical: يوقف اعتماد النتيجة المتأثرة إلى حين معالجة الخلل والتحقق من سلامة التقييم.

لا يحدد التصنيف بناءً على حجم الملاحظة وحده، وإنما بناءً على أثرها الفعلي أو المحتمل على نتائج التقييم.

### 6. ضوابط الافتراضات وعدم اليقين | Assumption & Uncertainty Controls

تخضع الافتراضات ومصادر عدم اليقين للضوابط التالية:

- عدم قبول الافتراضات الجوهرية دون مصدر أو مبرر موثق.
- تحديد الافتراضات التي قد يؤدي فشلها إلى تغيير النتيجة.
- التمييز بين الافتراض المدعوم والافتراض الذي ينتظر الاختبار.
- عدم اعتبار نقص المعلومات دليلاً على غياب عدم اليقين.
- عدم الخلط بين التباين الطبيعي ونقص المعرفة.
- توثيق مصادر عدم اليقين التي لا يمكن تقليلها حالياً.
- عدم اعتبار جميع التناقضات في الأدلة مؤشراً تلقائياً على انخفاض الثقة.
- توضيح أثر كل مصدر عدم يقين على النتيجة ذات الصلة.

### 7. ضوابط تقييم الثقة | Confidence Assessment Controls

يجب أن يستند تقييم الثقة إلى مراجعة متكاملة للعناصر التالية:

1. Evidence Quality.
2. Evidence Strength.
3. Evidence Sufficiency.
4. Evidence Consistency.
5. Identified Uncertainty Sources.
6. Assumption Reliability.
7. Contextual Limitations.
8. Robustness & Sensitivity Results.

ويجب التأكد من الآتي:

- أن مستوى الثقة لا يتجاوز ما تسمح به الأدلة.
- أن المبررات واضحة وقابلة للمراجعة.
- أن القيود الجوهرية تنعكس في التقييم.
- أن التغييرات في المدخلات تنعكس على النتائج عند الحاجة.
- أن Confidence in Assessment لا يتم تقديمها على أنها Confidence in Decision.

لا تُفرض درجات رقمية أو نسب مئوية موحدة على جميع أنواع المشاريع. ويمكن استخدام المقاييس الكمية عندما تكون هناك آلية قياس مناسبة ومبررة.

### 8. ضوابط المراجعة وإعادة التقييم | Review & Reassessment Controls

تتم إعادة التقييم عند:

- ظهور أدلة جديدة تؤثر في النتيجة.
- تغير الافتراضات الأساسية.
- تغير السياق المؤثر.
- اكتشاف خطأ في تصنيف عدم اليقين.
- ظهور خلل في تقييم الثقة.
- تغير نتائج F02 أو F03 أو F04.
- اكتشاف ملاحظة Major أو Critical.
- ظهور معلومات تؤثر في صلاحية النموذج أو التوقعات المستخدمة.

يجب الاحتفاظ بالنتائج السابقة، وتسجيل أسباب التغيير، وتحديد الأجزاء المتأثرة، وعدم استبدال التقييم السابق دون سجل تاريخي.

### 9. الإجراءات التصحيحية والوقائية | Corrective & Preventive Actions

عند اكتشاف قصور، يجب تسجيل:

- Finding ID.
- Related Quality Control ID.
- Description of Finding.
- Finding Classification.
- Root Cause.
- Impact Assessment.
- Corrective Action.
- Preventive Action.
- Responsible Person.
- Target Completion Date.
- Verification Method.
- Verification Result.
- Closure Status.
- Related Evidence.
- Review Notes.

يجب التمييز بين معالجة الخطأ الحالي ومنع تكراره في التقييمات المستقبلية.

### 10. سجل ضبط الجودة والمراجعة | Quality Control & Review Record

يُقترح اعتماد:

**L3-F05-R11 | Quality Control & Review Record**

ويتضمن:

1. Quality Control Record ID.
2. Function ID.
3. Related Assessment ID.
4. Related Claim/Hypothesis ID.
5. Quality Control ID.
6. Control Objective.
7. Review Stage.
8. Review Scope.
9. Expected Condition.
10. Observed Condition.
11. Finding Description.
12. Finding Classification.
13. Impact Assessment.
14. Root Cause.
15. Corrective Action.
16. Preventive Action.
17. Responsible Person.
18. Reviewer.
19. Review Date.
20. Verification Method.
21. Verification Result.
22. Closure Status.
23. Related Evidence Reference.
24. Version.
25. Notes.

### 11. متطلبات اكتمال ضبط الجودة | Quality Control Completion Requirements

لا تعتبر ضوابط الجودة مكتملة إلا عند:

- تطبيق الضوابط المنطبقة على التقييم.
- توثيق نتائج المراجعة.
- معالجة الملاحظات الجوهرية.
- تسجيل الملاحظات غير المعالجة وأثرها.
- التحقق من الإجراءات التصحيحية.
- التأكد من سلامة سجلات التقييم.
- الحفاظ على استقلالية المراجعة عند تطبيقها.
- ضمان إمكانية تتبع النتائج ومبرراتها.
- توثيق أي استثناء من ضوابط الجودة ومبرراته.

### 12. الأساس البحثي | Research Foundation

تستند ضوابط الجودة المقترحة إلى مبادئ منهجية من:

- **EFSA (2018):** إرشادات تحليل عدم اليقين وتوثيق مصادره.
- **Morgan & Henrion (1990):** تحليل عدم اليقين والافتراضات والنماذج.
- **Saltelli et al. (2008):** تحليل الحساسية وفحص أثر الافتراضات والمتغيرات.
- **Spiegelhalter & Riesch (2011):** حدود المعرفة والتعامل مع عدم اليقين العميق.

تدعم هذه الأعمال الأساس التحليلي العام. أما الضوابط الأربعة عشر ومراحل المراجعة وسجل الجودة المقترح فهي عناصر تصميمية خاصة بالإطار، ولا تُنسب إلى المراجع باعتبارها معايير منشورة جاهزة.

---

## خلاصة Section 5

تتضمن المسودة:

- 14 مبدأ لضبط الجودة.
- 14 Quality Controls.
- أربع مراحل للمراجعة.
- ثلاثة مستويات لتصنيف الملاحظات.
- ضوابط خاصة بالافتراضات وعدم اليقين والثقة.
- آلية للمراجعة وإعادة التقييم.
- إجراءات تصحيحية ووقائية.
- سجل جودة ومراجعة يتضمن 25 حقلاً.

**الحالة: Section 5 | Quality Controls، مسودة للمراجعة والاعتماد.**

بعد اعتماد هذا القسم، يتبقى **Section 6 | Record Structure**، ثم المراجعة التكاملية والتحقق البحثي لإصدار المواصفة المتكاملة لـL3-F05.

## User

اعتمدي واكملي

## ChatGPT

تم اعتماد **L3-F05 | Section 5: Quality Controls**.

ننتقل إلى القسم السادس والأخير من المواصفة التفصيلية.

# L3-F05 | Uncertainty & Confidence Assessment

## Section 6: Record Structure

**مسودة للمراجعة**

### 1. الغرض | Purpose

يحدد هذا القسم بنية السجلات المطلوبة لتوثيق أعمال L3-F05 ونتائجها، وضمان ترابط المعلومات وإمكانية تتبع مصادر عدم اليقين والافتراضات ونتائج تقييم الثقة.

يجب أن تتيح بنية السجلات:

- توثيق كل مصدر من مصادر عدم اليقين.
- ربط مصادر عدم اليقين بالأدلة والادعاءات والفرضيات.
- توثيق الافتراضات وأثرها.
- تسجيل مبررات تقييم الثقة.
- حفظ نتائج التقييم وإصداراتها.
- تتبع نتائج المراجعة وضبط الجودة.
- تسليم نتائج قابلة للاستخدام في Layer 4.

### 2. السجلات الرئيسية | Core Records

أقترح اعتماد اثني عشر سجلاً رئيسياً، إضافة إلى تقرير الإغلاق.

| الرمز | اسم السجل | الغرض |
|---|---|---|
| L3-F05-R01 | Uncertainty & Confidence Dependency Record | توثيق الاعتماديات والمدخلات المطلوبة |
| L3-F05-R02 | Uncertainty & Confidence Validation Record | توثيق التحقق من سلامة عملية التقييم |
| L3-F05-R03 | Uncertainty Identification Record | تسجيل مصادر عدم اليقين |
| L3-F05-R04 | Uncertainty Classification Record | تصنيف مصادر عدم اليقين |
| L3-F05-R05 | Uncertainty Impact Assessment Record | تقييم أثر عدم اليقين |
| L3-F05-R06 | Assumption Assessment Record | توثيق الافتراضات وتقييمها |
| L3-F05-R07 | Confidence Assessment Record | تسجيل نتائج تقييم الثقة ومبرراتها |
| L3-F05-R08 | Uncertainty Reduction Assessment Record | تقييم خيارات تقليل عدم اليقين |
| L3-F05-R09 | Uncertainty & Confidence Assessment Report | تقديم نتائج التقييم بصورة تفصيلية ومترابطة |
| L3-F05-R10 | Uncertainty & Confidence Summary | عرض النتائج الرئيسية والقيود المتبقية |
| L3-F05-R11 | Quality Control & Review Record | توثيق مراجعات الجودة والملاحظات والإجراءات |
| L3-F05-R12 | Uncertainty Assessment Traceability Record | حفظ روابط التتبع بين المدخلات والنتائج |

**L3-F05-CR01 | Uncertainty & Confidence Closure Report**

تقرير مستقل لتوثيق حالة الإغلاق ونتائجه ومتطلبات التسليم.

### 3. تفاصيل السجلات | Record Specifications

#### R01 | Uncertainty & Confidence Dependency Record

**الغرض:** تحديد المدخلات والاعتماديات اللازمة لتنفيذ التقييم.

الحقول:

1. Dependency Record ID.
2. Function ID.
3. Dependency ID.
4. Source Function.
5. Receiving Function.
6. Dependency Type.
7. Required Input.
8. Related Claim/Hypothesis ID.
9. Related Evidence ID.
10. Source Record Reference.
11. Minimum Acceptance Condition.
12. Dependency Status.
13. Missing Information.
14. Impact if Unavailable.
15. Required Action.
16. Responsible Person.
17. Dependency Date.
18. Review Date.
19. Version.
20. Evidence Reference.
21. Notes.

#### R02 | Uncertainty & Confidence Validation Record

**الغرض:** توثيق التحقق من سلامة عملية تقييم عدم اليقين والثقة.

الحقول:

1. Validation Record ID.
2. Function ID.
3. Related Assessment ID.
4. Related Claim/Hypothesis ID.
5. Validation Objective.
6. Validation Dimension.
7. Validation Criteria.
8. Validation Method.
9. Expected Condition.
10. Observed Condition.
11. Validation Result.
12. Identified Issues.
13. Impact of Issues.
14. Corrective Action.
15. Reviewer.
16. Independent Reviewer, if applicable.
17. Review Date.
18. Evidence Reference.
19. Version.
20. Notes.

#### R03 | Uncertainty Identification Record

**الغرض:** تسجيل مصادر عدم اليقين التي قد تؤثر في الأدلة أو التقييم أو النتائج.

الحقول:

1. Uncertainty ID.
2. Related Claim/Hypothesis ID.
3. Uncertainty Description.
4. Uncertainty Source.
5. Originating Function.
6. Related Evidence ID.
7. Related Assessment ID.
8. Uncertainty Context.
9. Identification Method.
10. Potentially Affected Result.
11. Identification Rationale.
12. Initial Impact Indication.
13. Identification Date.
14. Identified By.
15. Evidence Reference.
16. Version.
17. Status.
18. Notes.

#### R04 | Uncertainty Classification Record

**الغرض:** تصنيف مصادر عدم اليقين وفق طبيعتها وأصلها.

الحقول:

1. Classification Record ID.
2. Uncertainty ID.
3. Primary Uncertainty Type.
4. Secondary Uncertainty Type.
5. Classification Criteria.
6. Classification Rationale.
7. Epistemic/Aleatory Classification.
8. Related Evidence.
9. Related Assumption.
10. Context.
11. Classification Confidence.
12. Reviewer.
13. Review Date.
14. Evidence Reference.
15. Version.
16. Status.
17. Notes.

يجب أن يسمح السجل بتعدد التصنيفات عند انطباق أكثر من نوع على المصدر نفسه، مع تحديد التصنيف الأساسي ومبرراته.

#### R05 | Uncertainty Impact Assessment Record

**الغرض:** توثيق كيفية تأثير مصادر عدم اليقين على نتائج التقييم والادعاءات والفرضيات.

الحقول:

1. Impact Assessment ID.
2. Uncertainty ID.
3. Related Claim/Hypothesis ID.
4. Affected Assessment.
5. Impact Description.
6. Impact Dimension.
7. Impact Mechanism.
8. Potential Impact on Findings.
9. Potential Impact on Confidence.
10. Impact Severity.
11. Impact Likelihood, where applicable.
12. Impact Assessment Method.
13. Assessment Rationale.
14. Existing Mitigation.
15. Residual Impact.
16. Reviewer.
17. Assessment Date.
18. Evidence Reference.
19. Version.
20. Notes.

يجب عدم الخلط بين أثر عدم اليقين ومستوى المخاطر؛ فالأثر هنا يصف كيفية تأثير عدم اليقين في النتائج والتقييمات.

#### R06 | Assumption Assessment Record

**الغرض:** توثيق الافتراضات المؤثرة وتقييم أساسها وحدودها.

الحقول:

1. Assumption ID.
2. Assumption Description.
3. Related Claim/Hypothesis ID.
4. Related Assessment ID.
5. Assumption Source.
6. Assumption Rationale.
7. Supporting Evidence.
8. Evidence Strength Reference.
9. Assumption Type.
10. Verification Status.
11. Testability.
12. Potential Failure Condition.
13. Impact if Invalid.
14. Alternative Assumptions.
15. Uncertainty Link.
16. Assessment Result.
17. Reviewer.
18. Assessment Date.
19. Evidence Reference.
20. Version.
21. Status.
22. Notes.

#### R07 | Confidence Assessment Record

**الغرض:** توثيق مستوى الثقة الذي تبرره نتائج تقييم الأدلة والافتراضات ومصادر عدم اليقين.

الحقول:

1. Confidence Assessment ID.
2. Related Claim/Hypothesis ID.
3. Assessment Question.
4. Assessment Scope.
5. Evidence Quality Reference.
6. Evidence Strength Reference.
7. Evidence Sufficiency Reference.
8. Evidence Consistency Reference.
9. Uncertainty Sources.
10. Assumption Assessment References.
11. Contextual Limitations.
12. Robustness & Sensitivity References.
13. Confidence Assessment Result.
14. Confidence Assessment Rationale.
15. Factors Limiting Confidence.
16. Factors Supporting Confidence.
17. Conditions That May Change Confidence.
18. Alternative Interpretations.
19. Reviewer.
20. Assessment Date.
21. Evidence Reference.
22. Version.
23. Status.
24. Notes.

يجب أن يحتفظ السجل بنتيجة الثقة ومبرراتها دون فرض مقياس رقمي موحد على جميع الحالات.

#### R08 | Uncertainty Reduction Assessment Record

**الغرض:** تقييم الإجراءات الممكنة لتقليل عدم اليقين، ومدى جدواها وإمكانية تطبيقها.

الحقول:

1. Reduction Assessment ID.
2. Uncertainty ID.
3. Reduction Objective.
4. Proposed Reduction Action.
5. Reduction Method.
6. Required Information.
7. Required Resources.
8. Expected Reduction Outcome.
9. Expected Impact on Confidence.
10. Implementation Constraints.
11. Cost and Effort Considerations.
12. Feasibility of Reduction.
13. Residual Uncertainty.
14. Alternative Reduction Options.
15. Priority.
16. Responsible Person.
17. Assessment Rationale.
18. Assessment Date.
19. Evidence Reference.
20. Version.
21. Status.
22. Notes.

هذا السجل يقيم خيارات تقليل عدم اليقين. ولا يقرر تنفيذها أو تخصيص الموارد لها، فذلك يخضع للوظائف المسؤولة عن القرار والتنفيذ.

#### R09 | Uncertainty & Confidence Assessment Report

**الغرض:** تقديم تحليل متكامل لمصادر عدم اليقين والافتراضات وأثرها ومستوى الثقة الناتج.

الحقول:

1. Report ID.
2. Function ID.
3. Assessment Scope.
4. Related Claims & Hypotheses.
5. Assessment Objectives.
6. Input References.
7. Uncertainty Identification Findings.
8. Uncertainty Classification Findings.
9. Uncertainty Impact Findings.
10. Assumption Assessment Findings.
11. Confidence Assessment Results.
12. Uncertainty Reduction Findings.
13. Remaining Uncertainty.
14. Key Limitations.
15. Alternative Interpretations.
16. Assessment Methodology.
17. Validation Results.
18. Quality Control Findings.
19. Overall Assessment Interpretation.
20. Assessment Conclusion.
21. Reviewer.
22. Approval Status.
23. Report Date.
24. Version.
25. Related Records.
26. Notes.

#### R10 | Uncertainty & Confidence Summary

**الغرض:** تقديم عرض مركز للنتائج الرئيسية لدعم استخدامها في Layer 4.

الحقول:

1. Summary ID.
2. Related Assessment ID.
3. Related Claim/Hypothesis ID.
4. Main Uncertainty Sources.
5. Uncertainty Classification.
6. Major Impact Areas.
7. Critical Assumptions.
8. Confidence Assessment Result.
9. Confidence Rationale.
10. Remaining Limitations.
11. Unresolved Issues.
12. Potential Confidence-Changing Information.
13. Reduction Opportunities.
14. Evidence References.
15. Prepared By.
16. Review Status.
17. Date.
18. Version.
19. Notes.

#### R11 | Quality Control & Review Record

**الغرض:** حفظ نتائج تطبيق ضوابط الجودة وملاحظات المراجعة والإجراءات التصحيحية والوقائية.

الحقول:

1. Quality Control Record ID.
2. Function ID.
3. Related Assessment ID.
4. Related Claim/Hypothesis ID.
5. Quality Control ID.
6. Control Objective.
7. Review Stage.
8. Review Scope.
9. Expected Condition.
10. Observed Condition.
11. Finding Description.
12. Finding Classification.
13. Impact Assessment.
14. Root Cause.
15. Corrective Action.
16. Preventive Action.
17. Responsible Person.
18. Reviewer.
19. Review Date.
20. Verification Method.
21. Verification Result.
22. Closure Status.
23. Related Evidence Reference.
24. Version.
25. Notes.

#### R12 | Uncertainty Assessment Traceability Record

**الغرض:** ضمان تتبع العلاقة بين الأدلة والافتراضات ومصادر عدم اليقين ونتائج تقييم الثقة.

الحقول:

1. Traceability Record ID.
2. Related Claim/Hypothesis ID.
3. Related Question ID.
4. Evidence ID.
5. Evidence Appraisal Reference.
6. Evidence Synthesis Reference.
7. Evidence Strength Reference.
8. Evidence Sufficiency Reference.
9. Uncertainty ID.
10. Classification Record ID.
11. Impact Assessment ID.
12. Assumption ID.
13. Confidence Assessment ID.
14. Reduction Assessment ID.
15. Report Reference.
16. Source Function.
17. Receiving Function.
18. Relationship Type.
19. Traceability Status.
20. Change Reference.
21. Version.
22. Notes.

#### CR01 | Uncertainty & Confidence Closure Report

**الغرض:** توثيق اكتمال الوظيفة ونتائج الإغلاق والتسليم.

الحقول الأساسية:

1. Closure Report ID.
2. Function ID.
3. Function Name.
4. Assessment Scope.
5. Related Claims & Hypotheses.
6. Assessment Objectives.
7. Input Completeness Status.
8. Uncertainty Identification Summary.
9. Uncertainty Classification Summary.
10. Uncertainty Impact Assessment Summary.
11. Assumption Assessment Summary.
12. Confidence Assessment Result.
13. Confidence Assessment Rationale.
14. Uncertainty Reduction Assessment.
15. Remaining Uncertainty.
16. Known Limitations.
17. Alternative Interpretations.
18. Validation Results.
19. Unresolved Issues.
20. Closure Status.
21. Handover to Layer 4.
22. Closure Rationale.
23. Prepared By.
24. Reviewed By.
25. Approval Status.
26. Closure Date.
27. Version.
28. Related Records.
29. Notes.

### 4. الحقول المشتركة | Common Record Fields

لضمان اتساق السجلات، تعتمد الحقول المشتركة التالية حيثما تنطبق:

- Record ID.
- Function ID.
- Record Title.
- Related Claim/Hypothesis ID.
- Related Assessment ID.
- Created By.
- Creation Date.
- Last Updated By.
- Last Updated Date.
- Reviewer.
- Review Date.
- Approval Status.
- Version.
- Evidence References.
- Related Record References.
- Change History.
- Notes.

لا يلزم تكرار جميع هذه الحقول داخل كل سجل إذا كانت متاحة من خلال نظام إدارة السجلات، شريطة ضمان إمكانية الوصول إليها والتتبع بينها.

### 5. دورة حياة السجلات | Record Lifecycle

تعتمد دورة الحياة التالية:

**Draft**

إنشاء السجل وإدخال البيانات الأولية.

**Under Review**

تقديم السجل للمراجعة والتحقق.

**Approved**

اعتماد السجل إدارياً بعد استيفاء متطلبات المراجعة.

**Rejected**

رفض السجل لوجود قصور يستوجب المعالجة.

**Superseded**

استبدال السجل بإصدار أحدث مع الحفاظ على النسخة السابقة.

**Archived**

حفظ السجل بعد انتهاء استخدامه التشغيلي وفق سياسة الاحتفاظ المعتمدة.

**ضابط مهم:** اعتماد السجل إدارياً لا يعني أن الادعاء أو الفرضية المرتبطة به أصبحت مثبتة علمياً. يجب الفصل بين Administrative Approval وEvidence-Based Acceptance.

### 6. العلاقات بين السجلات | Record Relationships

تعمل السجلات ضمن تسلسل مترابط:

```mermaid
flowchart TD
    R01["R01: Dependency Record"]
    R03["R03: Uncertainty Identification"]
    R04["R04: Uncertainty Classification"]
    R05["R05: Impact Assessment"]
    R06["R06: Assumption Assessment"]
    R07["R07: Confidence Assessment"]
    R08["R08: Reduction Assessment"]
    R02["R02: Validation Record"]
    R11["R11: Quality Control & Review"]
    R12["R12: Traceability Record"]
    R09["R09: Assessment Report"]
    R10["R10: Assessment Summary"]
    CR01["CR01: Closure Report"]
    L4["Layer 4: Decision Assessment"]

    R01 --> R03
    R03 --> R04
    R04 --> R05
    R05 --> R07
    R06 --> R07
    R05 --> R08
    R07 --> R09
    R08 --> R09
    R03 --> R09
    R04 --> R09
    R06 --> R09
    R02 --> R09
    R11 --> R09
    R12 --> R09
    R09 --> R10
    R10 --> CR01
    R09 --> CR01
    CR01 --> L4
```

هذه العلاقة توضح تدفق المعلومات المقترح. ويمكن تنفيذ بعض الأنشطة بالتوازي، خصوصاً التحقق وضبط الجودة، مع المحافظة على الاعتماديات المنطقية بين النتائج.

### 7. ضوابط سلامة السجلات | Record Integrity Controls

تخضع جميع السجلات للضوابط التالية:

1. تخصيص معرف فريد لكل سجل.
2. الحفاظ على Version History.
3. ربط السجلات بالادعاءات والفرضيات ذات الصلة.
4. الاحتفاظ بمراجع الأدلة الأصلية.
5. منع التعديلات غير الموثقة.
6. الاحتفاظ بالنتائج السابقة عند إعادة التقييم.
7. تسجيل هوية المنشئ والمراجع والمعتمد.
8. حماية السجلات من التعديل غير المصرح به.
9. ضمان الاتساق بين التقارير والسجلات المصدرية.
10. تطبيق سياسة الاحتفاظ والأرشفة المعتمدة.

### 8. حزمة السجلات والتسليم | Record Package & Handover

تتكون حزمة التسليم إلى Layer 4 من:

- Uncertainty & Confidence Assessment Report.
- Uncertainty & Confidence Summary.
- Uncertainty Identification Records.
- Uncertainty Classification Records.
- Uncertainty Impact Assessment Records.
- Assumption Assessment Records.
- Confidence Assessment Records.
- Uncertainty Reduction Assessment Records.
- Validation Records.
- Quality Control & Review Records.
- Traceability Records.
- Closure Report.

يجب أن تكون الحزمة متسقة مع نتائج L3-F01 إلى L3-F04، وأن توضح مصادر عدم اليقين والقيود المتبقية ومبررات مستوى الثقة.

---

## خلاصة Section 6

تتضمن بنية السجلات المقترحة:

- 12 سجلاً رئيسياً.
- تقرير إغلاق مستقل.
- حقولاً مشتركة لضمان الاتساق.
- دورة حياة موحدة للسجلات.
- علاقات واضحة بين السجلات.
- ضوابط لحماية سلامة البيانات والتتبع.
- حزمة تسليم إلى Layer 4.

**الحالة: Section 6 | Record Structure، مسودة للمراجعة والاعتماد.**

بعد اعتماد هذا القسم، نكون قد أكملنا الأقسام الستة لـL3-F05. والخطوة التالية ستكون مراجعة المواصفة المتكاملة والتحقق من اتساقها البحثي والوظيفي، قبل طلب اعتماد **L3-F05 | Integrated Specification v1.0**.

## User

اعتمدي واكملي

## ChatGPT

تم اعتماد **L3-F05 | Section 6: Record Structure**.

وبذلك اكتملت الأقسام الستة للمواصفة التفصيلية. ننتقل الآن إلى المراجعة التكاملية والتحقق البحثي، قبل إصدار النسخة المتكاملة v1.0.

ستركز المراجعة على سلامة الحدود الوظيفية، واتساق السجلات والمخرجات، وعدم تداخل الوظيفة مع F01 إلى F04 أو Layer 4، ومدى استناد المبادئ المنهجية إلى مراجع موثوقة.

# L3-F05 | Integrated Specification Review

**الأقسام الستة مكتملة**

أُجريت المراجعة على مستوى الوظيفة كاملة، مع فحص الاتساق بين الأقسام الستة ومراجعة الأساس البحثي للمراجع المذكورة.

**النتيجة:** الهيكل الوظيفي متماسك، ولا توجد حاجة إلى إضافة وظيفة جديدة أو تغيير ترتيب الوظائف الخمس في Layer 3. ظهرت أربعة تحسينات توثيقية ومنهجية أوصي بإدراجها قبل اعتماد النسخة المتكاملة.

## 1. نتائج مراجعة الاتساق الوظيفي

| مجال المراجعة | النتيجة |
|---|---|
| الغرض والنطاق | متسق |
| الوظائف الفرعية السبع | متسقة مع الغرض |
| الاعتماديات مع F01-F04 | واضحة |
| متطلبات التحقق | متوافقة مع طبيعة الوظيفة |
| معايير الإغلاق | متوافقة مع متطلبات التسليم |
| ضوابط الجودة | تغطي المخاطر الرئيسية |
| بنية السجلات | مترابطة وقابلة للتتبع |
| حدود العلاقة مع Layer 4 | محفوظة |

هناك نقطة أساسية يجب الحفاظ عليها: وظيفة F05 تقيم عدم اليقين والثقة في نتائج التقييم، ولا تصدر قرار المشروع. هذا الفصل متوافق مع إرشادات EFSA التي تميز مسؤولية القائمين على التقييم عن مسؤولية متخذي القرار. ([EFSA](https://efsa.onlinelibrary.wiley.com/doi/10.2903/j.efsa.2018.5123?utm_source=chatgpt.com))

## 2. التحسينات المقترحة

### التحسين الأول: توحيد قائمة المخرجات مع بنية السجلات

في Section 1، حُددت تسعة مخرجات، بينما تتضمن Section 6 اثني عشر سجلاً رئيسياً وتقرير إغلاق مستقل.

أوصي بتوحيد القائمة لتصبح ثلاثة عشر مخرجاً:

| الرمز | المخرج |
|---|---|
| L3-F05-O01 | Uncertainty & Confidence Dependency Record |
| L3-F05-O02 | Uncertainty & Confidence Validation Record |
| L3-F05-O03 | Uncertainty Identification Records |
| L3-F05-O04 | Uncertainty Classification Records |
| L3-F05-O05 | Uncertainty Impact Assessment Records |
| L3-F05-O06 | Assumption Assessment Records |
| L3-F05-O07 | Confidence Assessment Records |
| L3-F05-O08 | Uncertainty Reduction Assessment Records |
| L3-F05-O09 | Uncertainty & Confidence Assessment Report |
| L3-F05-O10 | Uncertainty & Confidence Summary |
| L3-F05-O11 | Quality Control & Review Records |
| L3-F05-O12 | Uncertainty Assessment Traceability Records |
| L3-F05-O13 | L3-F05 Closure Report |

وبذلك يصبح لكل سجل مخرج مقابل، مع استثناء أن تقرير الإغلاق يظل مخرجاً مستقلاً.

### التحسين الثاني: ضبط حقل Classification Confidence

يتضمن R04 حقل `Classification Confidence`.

قد يسبب هذا الحقل التباساً بين الثقة في تصنيف مصدر عدم اليقين والثقة في نتائج التقييم نفسها.

أوصي باستبداله بـ:

**Classification Review Result**

بحيث يوثق نتيجة مراجعة التصنيف، مع الاحتفاظ بمبررات التصنيف في حقل مستقل.

### التحسين الثالث: ضبط استخدام التقييم الكمي والنوعي

تؤكد إرشادات EFSA أن التعبير الكمي عن عدم اليقين، باستخدام الاحتمالات عندما يكون ذلك مناسباً، يستحق النظر حتى في التقييمات التي تستخدم مناهج نوعية. وفي الوقت نفسه، تختلف درجة التحليل المطلوبة بحسب طبيعة الحالة والبيانات والموارد المتاحة. ([EFSA](https://efsa.onlinelibrary.wiley.com/doi/10.2903/j.efsa.2018.5123?utm_source=chatgpt.com))

لذلك أوصي بإضافة الضابط التالي إلى مبادئ F05:

**Context-Appropriate Quantification**

> Use quantitative uncertainty characterization, including probability-based methods, where the assessment question, evidence, assumptions, and available methods support it. Use qualitative characterization where quantification is not defensible, and document the rationale for the selected approach.

هذا يحافظ على منع الدقة الرقمية المصطنعة، دون استبعاد القياس الكمي عندما يكون مبرراً علمياً.

### التحسين الرابع: ضبط الأساس البحثي

نتائج التحقق من المراجع:

| المرجع | نتيجة التحقق | الاستخدام المقترح |
|---|---|---|
| EFSA (2018), DOI 10.2903/j.efsa.2018.5123 | **مؤكد** | مرجع رئيسي لتحديد عدم اليقين وتحليله وتوثيقه |
| Spiegelhalter & Riesch (2011), DOI 10.1098/rsta.2011.0163 | **مؤكد** | عدم اليقين العميق والافتراضات وحدود المعرفة |
| Morgan & Henrion (1990) | **مؤكد** | تحليل عدم اليقين والحكم الخبير والنماذج |
| Saltelli et al. (2008), DOI 10.1002/9780470725184 | **مؤكد** | تحليل الحساسية وتأثير الافتراضات والمتغيرات |
| Howard (1966) | **يحتاج تضييق الاستخدام** | مرجع في Information Value Theory، وليس مرجعاً عاماً لكل جوانب تقييم عدم اليقين |

المراجع الأربعة الأولى موثقة ببليوغرافياً، وتدعم جوانب مختلفة من الوظيفة. ([EFSA](https://efsa.onlinelibrary.wiley.com/doi/10.2903/j.efsa.2018.5123?utm_source=chatgpt.com))

أوصي بإبقاء Howard (1966) مرجعاً تكميلياً فقط عند مناقشة قيمة المعلومات وأثر الحصول على معلومات إضافية في القرار، وعدم الاعتماد عليه لتأسيس منهجية تقييم الثقة.

## 3. التحقق من الحدود بين الوظائف

هذا الفصل ضروري لمنع تكرار العمل داخل Layer 3:

| الوظيفة | مسؤوليتها |
|---|---|
| L3-F01 | تنظيم الأدلة وربطها بالادعاءات والفرضيات |
| L3-F02 | تقييم جودة الأدلة |
| L3-F03 | تركيب الأدلة وتحليل الاتساق والتعارض |
| L3-F04 | تقييم قوة الأدلة وكفايتها |
| L3-F05 | تقييم عدم اليقين والثقة المبررة في نتائج التقييم |
| Layer 4 | اتخاذ القرار باستخدام نتائج التقييم والقيود والمخاطر والسياق |

لا توجد حاجة إلى نقل أي وظيفة أو تكرار مسؤولية وظيفة أخرى.

## 4. القرارات المطلوبة لإغلاق المراجعة

أوصي باعتماد التحسينات الأربعة كما وردت أعلاه، دون تغيير الوظائف الفرعية السبع أو مبادئ الوظيفة العشرة المعتمدة سابقاً.

**مراجعة التحسينات المقترحة**

- [x] توحيد المخرجات لتصبح 13 مخرجاً متوافقة مع السجلات وتقرير الإغلاق.
- [x] استبدال Classification Confidence بـ Classification Review Result في R04.
- [x] إضافة Context-Appropriate Quantification إلى مبادئ التقييم.
- [x] تضييق استخدام Howard (1966) إلى قيمة المعلومات، مع اعتماد المراجع الأربعة الأخرى للأساس المنهجي.

**الحالة الحالية:** الأقسام الستة معتمدة، والمراجعة التكاملية والبحثية مكتملة. تبقى الموافقة على التحسينات الأربعة قبل تثبيت **L3-F05 | Integrated Specification v1.0**.

لم يتم تعديل أي سجل خارجي أو مستند فعلي حتى الآن.

## User

أعتمد التحسينات الأربعة جميعها. أكملي إصدار L3-F05 | Integrated Specification v1.0 مع تثبيت التعديلات في المواصفة المتكاملة.

## ChatGPT

تم تثبيت التحسينات الأربعة وإصدار المواصفة المتكاملة:

**معتمدة**

**Version 1.0**

# L3-F05 | Uncertainty & Confidence Assessment
**Integrated Functional Specification v1.0**

**Layer:** Layer 3 | Evidence & Validation Engine  
**Status:** Approved & Closed  
**Approval Basis:** Six approved sections + Integrated Review + Research Verification.

## 1. Purpose & Functional Definition

تهدف الوظيفة إلى تحديد مصادر عدم اليقين المرتبطة بالأدلة والنتائج والافتراضات والاستنتاجات، وتقييم أثرها، وتحديد مستوى الثقة الذي تبرره نتائج التقييم السابقة.

**Central Question**

How much uncertainty remains in the available evidence and assessment results, and what level of confidence can be justified in the conclusions under consideration?

## 2. Approved Functional Structure

### Seven Core Subfunctions

| ID | Subfunction |
|---|---|
| L3-F05-SF01 | Uncertainty Identification |
| L3-F05-SF02 | Uncertainty Classification |
| L3-F05-SF03 | Uncertainty Impact Assessment |
| L3-F05-SF04 | Assumption Assessment |
| L3-F05-SF05 | Confidence Assessment |
| L3-F05-SF06 | Uncertainty Reduction Assessment |
| L3-F05-SF07 | Uncertainty & Confidence Documentation |

### Eleven Functional Principles

1. Explicit Uncertainty.
2. Evidence-Based Confidence.
3. Assumption Transparency.
4. Contextual Assessment.
5. Uncertainty Differentiation.
6. Proportionality.
7. No False Precision.
8. Sensitivity Awareness.
9. Traceability.
10. Reassessment Readiness.
11. **Context-Appropriate Quantification.**

The eleventh principle is the approved addition. It requires quantitative characterization when the assessment question, evidence and available methods support it. Qualitative characterization remains appropriate when numerical quantification cannot be justified.

## 3. Functional Boundaries

| Component | Responsibility |
|---|---|
| L3-F01 | Evidence Mapping & Structuring |
| L3-F02 | Evidence Quality Appraisal |
| L3-F03 | Evidence Synthesis & Consistency Assessment |
| L3-F04 | Evidence Strength & Sufficiency Assessment |
| L3-F05 | Uncertainty & Confidence Assessment |
| Layer 4 | Decision Assessment |

F05 assesses confidence in the evidence-based assessment. Layer 4 evaluates confidence in the resulting decision.

F05 does not issue Proceed, Iterate, Pivot, Hold or Stop decisions.

## 4. Inputs & Outputs

### Inputs

- Layer 1: Problem, Opportunity, Context and Stakeholder Assessment Records.
- Layer 2: Solution, Business Model, Feasibility and Viability Assessment Records.
- F01: Evidence Inventory, Evidence Map, Classification and Traceability Records.
- F02: Evidence Quality Appraisal, Reliability, Validity, Bias and Limitation Records.
- F03: Evidence Synthesis, Consistency, Contradiction and Divergence Records.
- F04: Evidence Strength, Sufficiency, Limitations, Gaps and Robustness Records.
- External sources and relevant contextual information.

### Thirteen Approved Outputs

| ID | Output |
|---|---|
| L3-F05-O01 | Uncertainty & Confidence Dependency Record |
| L3-F05-O02 | Uncertainty & Confidence Validation Record |
| L3-F05-O03 | Uncertainty Identification Records |
| L3-F05-O04 | Uncertainty Classification Records |
| L3-F05-O05 | Uncertainty Impact Assessment Records |
| L3-F05-O06 | Assumption Assessment Records |
| L3-F05-O07 | Confidence Assessment Records |
| L3-F05-O08 | Uncertainty Reduction Assessment Records |
| L3-F05-O09 | Uncertainty & Confidence Assessment Report |
| L3-F05-O10 | Uncertainty & Confidence Summary |
| L3-F05-O11 | Quality Control & Review Records |
| L3-F05-O12 | Uncertainty Assessment Traceability Records |
| L3-F05-O13 | L3-F05 Closure Report |

The output list is now aligned with the approved record structure.

---

## 5. Integrated Specification: Six Approved Sections

**Section 1 | Purpose & Functional Boundaries**

**Approved**

Defines the purpose, central question, seven subfunctions, eleven principles, inputs, outputs and functional boundaries.

---

**Section 2 | Dependencies**

**Approved**

Defines ten dependency principles, internal and external dependencies, mandatory and conditional inputs, failure handling, dependency records and handover requirements.

---

**Section 3 | Validation Requirements**

**Approved**

Defines twelve validation principles, twelve validation dimensions, validation methods, the validation record, five validation results and reviewer independence requirements.

---

**Section 4 | Exit Criteria**

**Approved**

Defines ten exit principles, fourteen exit criteria, five closure statuses, uncertainty-specific requirements, unresolved issue handling, closure reporting and reopening triggers.

---

**Section 5 | Quality Controls**

**Approved**

Defines fourteen quality controls, four review stages, three finding classifications, corrective and preventive actions, reassessment controls and quality records.

---

**Section 6 | Record Structure**

**Approved**

Defines twelve main records, one closure report, common record fields, lifecycle, record relationships, integrity controls and handover package.

## 6. Approved Record Structure

| Record | Name |
|---|---|
| R01 | Uncertainty & Confidence Dependency Record |
| R02 | Uncertainty & Confidence Validation Record |
| R03 | Uncertainty Identification Record |
| R04 | Uncertainty Classification Record |
| R05 | Uncertainty Impact Assessment Record |
| R06 | Assumption Assessment Record |
| R07 | Confidence Assessment Record |
| R08 | Uncertainty Reduction Assessment Record |
| R09 | Uncertainty & Confidence Assessment Report |
| R10 | Uncertainty & Confidence Summary |
| R11 | Quality Control & Review Record |
| R12 | Uncertainty Assessment Traceability Record |
| CR01 | Uncertainty & Confidence Closure Report |

**Approved documentation refinement in R04:**

The field `Classification Confidence` is replaced with:

`Classification Review Result`

This records the outcome of classification review without confusing it with confidence in the overall assessment.

## 7. Exit and Quality Requirements

The integrated specification retains:

- 14 Exit Criteria: L3-F05-EC01 to EC14.
- 14 Quality Controls: L3-F05-QC01 to QC14.
- 12 Validation Dimensions: VD01 to VD12.
- Five Validation Results: Verified, Verified with Limitations, Not Verified, Inconclusive, Not Applicable.
- Five Closure Statuses: Complete, Complete with Limitations, Incomplete, Blocked, Reopened.

No universal confidence score or weighting system is imposed.

A completed assessment can legitimately conclude that confidence is limited or that significant uncertainty remains. Completion describes the quality and completeness of the assessment process, not the strength of its conclusion.

## 8. Research Foundation

The approved research foundation is:

1. **EFSA (2018)**, *Guidance on Uncertainty Analysis in Scientific Assessments*. DOI: `10.2903/j.efsa.2018.5123`.
2. **Spiegelhalter & Riesch (2011)**, work on deep uncertainty and the limits of scientific knowledge. DOI: `10.1098/rsta.2011.0163`.
3. **Morgan & Henrion (1990)**, *Uncertainty: A Guide to Dealing with Uncertainty in Quantitative Risk and Policy Analysis*.
4. **Saltelli et al. (2008)**, *Global Sensitivity Analysis: The Primer*. DOI: `10.1002/9780470725184`.
5. **Howard (1966)**, retained as a supplementary reference specifically for Information Value Theory and the value of additional information.

The literature supports the methodological foundations. The seven subfunctions, eleven principles, fourteen controls and proposed record architecture remain framework-specific design contributions. They are not presented as pre-existing published standards.

## 9. Final Approval Record

**L3-F05 Integrated Specification v1.0**

**Approved & Closed**

---

**6/6**

Approved sections

**7**

Core subfunctions

**13**

Approved outputs

**12+1**

Records and closure report

---

**Approval scope**
- Functional structure: Approved.
- Six detailed sections: Approved.
- Four integration refinements: Approved.
- Research verification: Completed.
- Integrated Specification v1.0: Approved and closed.

## 10. Layer 3 Progress

| Function | Specification Status |
|---|---|
| L3-F01 | **v1.0 Approved & Closed** |
| L3-F02 | **v1.0 Approved & Closed** |
| L3-F03 | **v1.0 Approved & Closed** |
| L3-F04 | **v1.0 Approved & Closed** |
| L3-F05 | **v1.0 Approved & Closed** |
