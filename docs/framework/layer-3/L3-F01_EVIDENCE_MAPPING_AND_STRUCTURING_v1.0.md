---
title: "L3-F01 | Evidence Mapping & Structuring"
record_id: "L3-F01"
version: "1.0"
status: "Approved and Closed"
source: "الصياغة والاعداد.md"
source_lines: "15307-16214"
---

# L3-F01 | Evidence Mapping & Structuring

**Version:** 1.0  
**Status:** Approved and Closed

## Source preservation and approval note

The source presents a consolidated final specification with all six sections and a subsequent approval record.

**Recorded approval status:** Approved & Closed | Integrated Specification v1.0. The source records explicit user approval immediately after the integrated specification review.

The source body is preserved below. Intermediate “For Review”, “Draft”, or “Pending Approval” labels within the historical sequence are superseded by the explicit final approval recorded later in the same source range. They are retained as part of the audit trail and are not the current status.

## Original specification, integration review, and approval record

# L3-F01 | Evidence Mapping & Structuring

**Integrated Specification v1.0** **For Final Review**

## 1. Purpose & Functional Boundaries

### 1.1 Purpose

تنظيم الأدلة المتاحة وربطها بالفرضيات والادعاءات والأسئلة محل التقييم، مع إنشاء سجلات واضحة لمصادر الأدلة وأنواعها وسياقاتها وعلاقاتها بالادعاءات.

تضمن هذه الوظيفة أن تكون الأدلة قابلة للتحديد والتصنيف والتتبع والمراجعة، وأن تكون الفجوات والقيود السياقية موثقة قبل انتقال الأدلة إلى وظائف التقييم اللاحقة.

### 1.2 Central Question

**What evidence is available, where does it come from, and which claims or hypotheses does it support or challenge?**

### 1.3 Core Functional Scope

| الرمز | الوظيفة الفرعية | النطاق |
|---|---|---|
| F01-SF01 | Evidence Identification | تحديد الأدلة وإنشاء معرفات فريدة لها. |
| F01-SF02 | Evidence Collection Mapping | توثيق الأدلة المتاحة ومصادر الحصول عليها. |
| F01-SF03 | Evidence Classification | تصنيف الأدلة وفق طبيعتها ومصدرها وأصلها. |
| F01-SF04 | Evidence-to-Claim Mapping | ربط الأدلة بالادعاءات والفرضيات. |
| F01-SF05 | Evidence Traceability | حفظ مسار التتبع من الدليل إلى مصدره وسياق إنتاجه. |
| F01-SF06 | Evidence Context Documentation | توثيق السياق الزمني والجغرافي والتشغيلي والمنهجي. |
| F01-SF07 | Evidence Gap Identification | تحديد الأدلة المفقودة أو غير المتاحة أو غير المرتبطة. |
| F01-SF08 | Evidence Structure Maintenance | تحديث بنية الأدلة وعلاقاتها مع المحافظة على تاريخ التغييرات. |

### 1.4 Evidence Classification Model

يُعتمد التصنيف متعدد الأبعاد، بحيث يمكن للدليل الواحد أن يحمل أكثر من تصنيف.

| البعد | التصنيفات |
|---|---|
| Evidence Nature | Quantitative, Qualitative, Mixed-Methods, Documentary, Observational, Experimental |
| Evidence Source | Primary, Secondary, Internal, External |
| Evidence Origin | Customer, Market, Technical, Operational, Financial, Regulatory, Research Literature |

هذه الأبعاد ليست بدائل متنافسة. فمثلاً، قد يكون الدليل كمياً، أولياً، وذا أصل تشغيلي في الوقت نفسه.

### 1.5 Evidence-to-Claim Relationship

تُستخدم العلاقات التالية عند ربط الدليل بالادعاء أو الفرضية:

- Supports
- Challenges
- Contradicts
- Contextualizes
- Neutral
- Insufficient to Assess

يجب التمييز بين عدم وجود دليل داعم وبين وجود دليل يناقض الادعاء. غياب الدليل لا يُسجل تلقائياً باعتباره دليلاً مضاداً.

### 1.6 Inputs

- Hypotheses and Claims.
- Evidence Requirements.
- Test Execution Records.
- Validation Reports.
- Customer and Market Evidence.
- Technical and Operational Findings.
- Financial and Economic Assessment Records.
- Research Sources.
- Assumptions and Risk Records.

### 1.7 Outputs

- Evidence Inventory.
- Evidence Map.
- Evidence Classification Record.
- Evidence Source Register.
- Evidence Traceability Record.
- Evidence Gap Report.
- Evidence Context Record.

### 1.8 Functional Boundary

تتولى L3-F01 تنظيم الأدلة وتوثيق علاقاتها ومصادرها وسياقاتها.

لا تتولى هذه الوظيفة إصدار أحكام علمية حول موثوقية الأدلة أو صلاحيتها أو ملاءمتها أو قوتها أو كفايتها. تُحال هذه المسائل إلى الوظائف المختصة داخل Layer 3.

اكتمال تنظيم الأدلة لا يعني اكتمال الأدلة المطلوبة، ولا يعني صلاحيتها للاستناد إليها في اتخاذ القرار.

## 2. Dependencies

### 2.1 Dependency Principles

1. **Source Traceability:** يجب أن يكون مصدر الدليل قابلاً للتحديد أو أن تسجل حالة تعذر تحديده.
2. **Claim Dependency:** ربط الأدلة بالادعاءات والفرضيات ذات الصلة عند توفرها.
3. **Input Completeness:** توثيق البيانات المتاحة والحقول الناقصة.
4. **Context Preservation:** الحفاظ على سياق إنتاج الدليل وجمعه.
5. **Evidence Independence:** عدم افتراض استقلال الأدلة لمجرد اختلاف سجلاتها أو مصادر عرضها.
6. **Controlled Updates:** تسجيل التغييرات على الأدلة ومصادرها وعلاقاتها.
7. **Cross-Functional Consistency:** ضمان توافق البيانات مع السجلات المستخدمة في الوظائف الأخرى.

### 2.2 Internal Dependencies

| الوظيفة المستقبلة | المدخلات المطلوبة من F01 | الغرض |
|---|---|---|
| L3-F02 Evidence Quality Appraisal | Evidence Inventory, Source Register, Context Records, Traceability Records | تمكين تقييم جودة الأدلة ومصادرها وسياقها. |
| L3-F03 Evidence Synthesis & Consistency Assessment | Evidence Map, Classification Records, Claim Relationships | تمكين تجميع الأدلة وفحص العلاقات والاتساق. |
| L3-F04 Evidence Strength & Sufficiency Assessment | Evidence Map, Evidence Gap Report, Claim Coverage | تمكين تقييم قوة الأدلة وكفايتها. |
| L3-F05 Uncertainty & Confidence Assessment | مخرجات الوظائف السابقة | دعم تقييم عدم اليقين والثقة في الاستنتاجات. |

### 2.3 External Dependencies

- Project Records.
- Customers and Users.
- Market Sources.
- Technical Sources.
- Operational Sources.
- Financial Sources.
- Regulatory Sources.
- Research Literature.

### 2.4 Dependency Categories

- **Mandatory Dependency:** مدخل ضروري لأداء الوظيفة.
- **Conditional Dependency:** مدخل مطلوب عند انطباق ظروف محددة.
- **Informational Dependency:** مصدر معلومات مساعد لا يمثل شرطاً إلزامياً.

### 2.5 Minimum Input Conditions

عند تسجيل أي دليل، ينبغي توثيق ما يتوفر من العناصر التالية:

- Evidence Description.
- Source Identification أو توثيق تعذر تحديد المصدر.
- Related Claim or Hypothesis عند توفره.
- Evidence Date أو Collection Date عند توفرهما.
- Evidence Context.
- Evidence Nature and Source Classification.
- Original Version أو Reference قابل للاسترجاع.
- Known Limitations.

لا يؤدي غياب أحد هذه العناصر تلقائياً إلى استبعاد الدليل. يجب توثيق النقص وأثره المحتمل.

### 2.6 Dependency Failure Handling

تسجل الحالات التالية عند حدوثها:

- Missing Evidence.
- Unknown Source.
- Incomplete Context.
- Duplicate Evidence.
- Conflicting Metadata.
- Unlinked Evidence.
- Outdated Evidence.
- Inaccessible Source.

تتولى F01 تسجيل المشكلة وتحديد علاقتها بالدليل. أما تقييم أثرها العلمي على جودة الدليل فيقع ضمن مسؤولية F02 أو الوظيفة المعنية.

## 3. Validation Requirements

### 3.1 Purpose

التحقق من دقة واتساق عملية تحديد الأدلة وتصنيفها وربطها بالادعاءات وتوثيق مصادرها وسياقاتها.

هذا التحقق يختبر سلامة عملية تنظيم الأدلة. ولا يمثل حكماً على جودتها العلمية أو قوتها أو كفايتها.

### 3.2 Validation Principles

1. Evidence Identification Accuracy.
2. Classification Consistency.
3. Claim Mapping Accuracy.
4. Source Traceability.
5. Context Preservation.
6. Completeness of Mapping.
7. Duplicate Identification.
8. Evidence Gap Transparency.
9. Change Traceability.
10. Neutral Evidence Representation.

### 3.3 Validation Dimensions and Methods

| بُعد التحقق | طرق التحقق |
|---|---|
| Evidence Identification | Evidence Record Review, Unique ID Check |
| Evidence Classification | Classification Review, Classification Consistency Check |
| Evidence-to-Claim Mapping | Claim Relationship Review, Cross-Reference Review |
| Source Traceability | Source Verification, Traceability Check |
| Context Documentation | Context Review, Metadata Review |
| Evidence Gap Identification | Coverage Review, Gap Registration Check |

### 3.4 Validation Methods

- Source Verification.
- Metadata Review.
- Classification Review.
- Traceability Check.
- Cross-Reference Review.
- Duplicate Detection.
- Coverage Review.
- Context Review.
- Independent Record Review.

### 3.5 Evidence Mapping Validation Record

| الحقل | الوصف |
|---|---|
| Validation ID | معرف عملية التحقق |
| Evidence ID | معرف الدليل |
| Related Claim or Hypothesis | الادعاء أو الفرضية المرتبطة |
| Validation Objective | هدف التحقق |
| Validation Method | طريقة التحقق |
| Expected Condition | الحالة المتوقعة |
| Observed Condition | الحالة الفعلية |
| Validation Result | نتيجة التحقق |
| Identified Issues | المشكلات المكتشفة |
| Limitations | القيود |
| Evidence Reference | مرجع الدليل |
| Reviewer | المراجع |
| Review Date | تاريخ المراجعة |

### 3.6 Validation Result Classification

- **Verified:** تحقق الشرط المحدد.
- **Verified with Limitations:** تحقق الشرط مع وجود قيود موثقة.
- **Not Verified:** لم يتحقق الشرط.
- **Inconclusive:** لا تسمح المعلومات المتاحة بتحديد النتيجة.
- **Not Applicable:** لا ينطبق شرط التحقق على الحالة.

### 3.7 Completion Conditions

تعتبر عملية التحقق مكتملة عندما:

1. يكون نطاق الأدلة المحدد واضحاً.
2. تكون الأدلة المسجلة قابلة للتحديد.
3. تكون المصادر موثقة أو حالة تعذر تحديدها مسجلة.
4. تتم مراجعة التصنيفات.
5. تتم مراجعة علاقات الأدلة بالادعاءات والفرضيات.
6. يتم اختبار قابلية التتبع.
7. يتم توثيق السياق والقيود.
8. تسجل الأدلة المكررة والفجوات.
9. تسجل نتائج التحقق والملاحظات.

### 3.8 Handover

تُسلم سجلات التحقق والمخرجات ذات الصلة إلى الوظائف المستقبلة وفق جدول Dependencies، مع المحافظة على معرفات السجلات والمراجع الأصلية.

## 4. Exit Criteria

### 4.1 Purpose

تحديد الشروط التي يجب استيفاؤها لإغلاق وظيفة Evidence Mapping & Structuring وتسليم مخرجاتها إلى الوظائف اللاحقة.

الإغلاق يعني اكتمال تنظيم الأدلة ضمن النطاق المحدد، ولا يعني أن جميع الأدلة المطلوبة متوفرة أو صالحة علمياً.

### 4.2 Exit Criteria

| الرمز | المعيار | شرط الإغلاق |
|---|---|---|
| L3-F01-EC01 | Defined Scope | تحديد نطاق الأدلة والادعاءات والفرضيات محل العمل. |
| L3-F01-EC02 | Evidence Identification | تسجيل الأدلة التي تم تحديدها بمعرفات واضحة. |
| L3-F01-EC03 | Source Documentation | توثيق المصادر أو تعذر تحديدها. |
| L3-F01-EC04 | Evidence Classification | تصنيف الأدلة وفق الأبعاد المعتمدة. |
| L3-F01-EC05 | Claim Mapping | تسجيل علاقات الأدلة بالادعاءات والفرضيات. |
| L3-F01-EC06 | Traceability | توفير سجلات التتبع والمراجع. |
| L3-F01-EC07 | Context Documentation | تسجيل السياق والقيود المتاحة. |
| L3-F01-EC08 | Evidence Gap Identification | تحديد الفجوات وتوثيقها. |
| L3-F01-EC09 | Duplicate Identification | تحديد الأدلة المكررة ومعالجة روابطها. |
| L3-F01-EC10 | Validation Completion | إتمام عمليات التحقق المطلوبة وتسجيل نتائجها. |
| L3-F01-EC11 | Unresolved Issues | توثيق المسائل غير المحسومة وأثرها. |
| L3-F01-EC12 | Handover Readiness | تجهيز السجلات المطلوبة للوظائف المستقبلة. |

### 4.3 Required Closure Outputs

- Evidence Inventory.
- Evidence Map.
- Evidence Classification Record.
- Evidence Source Register.
- Evidence Traceability Record.
- Evidence Gap Report.
- Evidence Context Record.
- Validation Records.

### 4.4 Closure Status

| الحالة | المعنى |
|---|---|
| Complete | استيفاء معايير الإغلاق ضمن النطاق المحدد. |
| Complete with Limitations | اكتمال العمل مع وجود قيود أو فجوات موثقة. |
| Incomplete | عدم استيفاء بعض متطلبات الإغلاق. |
| Blocked | تعذر استكمال العمل بسبب عائق موثق. |
| Reopened | إعادة فتح الوظيفة بعد إغلاق سابق. |

يمكن إغلاق الوظيفة بحالة Complete with Limitations عندما تكون الفجوات والقيود موثقة، ويكون نطاق العمل واضحاً، ولا توجد متطلبات إغلاق غير موثقة.

### 4.5 Reopening Triggers

- New Evidence.
- Invalid Source.
- Changed Hypothesis or Claim.
- Classification Error.
- Source Conflict.
- Missing or Damaged Evidence Record.
- Context Update.
- Previously Unrecorded Material Gap.

### 4.6 Handover Requirements

| الوظيفة | السجلات المسلّمة |
|---|---|
| F02 | Evidence Inventory, Evidence Source Register, Evidence Context Records, Evidence Traceability Records |
| F03 | Evidence Map, Claim Mapping Records, Evidence Classification Records |
| F04 | Evidence Map, Evidence Gap Report, Claim Coverage Information |
| F05 | مخرجات تقييم الأدلة من الوظائف السابقة عند اكتمالها |

## 5. Quality Controls

### 5.1 Purpose

ضمان دقة واتساق وسلامة سجلات الأدلة وعمليات تصنيفها وربطها وتتبعها، مع المحافظة على إمكانية مراجعتها وتحديثها.

تركز هذه الضوابط على سلامة سجلات الأدلة. أما تقييم الجودة العلمية للأدلة فيتم ضمن الوظائف المختصة.

### 5.2 Quality Control Principles

1. Identification Accuracy.
2. Source Integrity.
3. Classification Consistency.
4. Mapping Accuracy.
5. Traceability Integrity.
6. Context Preservation.
7. Neutral Representation.
8. Completeness Control.
9. Version Integrity.
10. Reviewability.

### 5.3 Function-Specific Controls

| مجال الضبط | المتطلبات |
|---|---|
| Evidence Identification | معرف فريد، وصف واضح، بيانات تعريف كافية. |
| Source Integrity | مرجع صحيح، مصدر محدد، حالة الوصول موثقة. |
| Evidence Classification | تصنيف متسق مع السماح بتعدد التصنيفات. |
| Claim Mapping | علاقة محددة ومبررة مع الاحتفاظ بالروابط المتعددة. |
| Context Documentation | تسجيل السياق الزمني والجغرافي والتشغيلي والقيود. |
| Evidence Gap Management | وصف دقيق للفجوة وربطها بالادعاء المتأثر. |
| Duplicate Management | كشف التكرار مع المحافظة على العلاقات المرجعية. |
| Change Management | تسجيل التغييرات والإصدارات وأثرها على السجلات المرتبطة. |

### 5.4 Cross-Functional Quality Checks

- مطابقة Evidence Inventory مع Evidence Map.
- مطابقة الأدلة المرتبطة مع Hypothesis Records.
- التأكد من تطابق مراجع المصادر بين السجلات.
- عدم وجود ادعاءات غير معرفة ضمن علاقات الأدلة.
- عدم وجود أدلة غير مرتبطة دون توضيح.
- منع احتساب النسخ المكررة كأدلة مستقلة.
- الحفاظ على القيود والسياقات الأصلية.
- عدم تحويل وصف الدليل إلى حكم مسبق على جودته.

### 5.5 Bias and Integrity Risks

- Selection Bias.
- Confirmation Bias.
- Source Misrepresentation.
- Context Loss.
- Duplicate Inflation.
- Selective Documentation.
- Misclassification.
- Traceability Failure.

### 5.6 Quality Control Codes

| الرمز | الضابط |
|---|---|
| QC-M01 | Evidence Identification Accuracy |
| QC-M02 | Source Integrity |
| QC-M03 | Classification Consistency |
| QC-M04 | Claim Mapping Accuracy |
| QC-M05 | Traceability Integrity |
| QC-M06 | Context Preservation |
| QC-M07 | Neutral Evidence Representation |
| QC-M08 | Duplicate Detection |
| QC-M09 | Version and Change Integrity |
| QC-M10 | Evidence Gap Transparency |
| QC-M11 | Bias Awareness |
| QC-M12 | Record Completeness |

### 5.7 Review Process

1. تحديد السجلات الخاضعة للمراجعة.
2. تحديد ضوابط الجودة المنطبقة.
3. مراجعة بيانات الدليل والمصدر.
4. مراجعة التصنيف والربط بالادعاءات.
5. اختبار التتبع.
6. مراجعة السياق والقيود.
7. تسجيل حالات عدم المطابقة.
8. تحديد الإجراءات التصحيحية.
9. إعادة المراجعة عند الحاجة.
10. توثيق النتيجة النهائية.

### 5.8 Finding Categories

- **Minor Finding:** خلل محدود لا يؤثر بصورة جوهرية على سلامة السجل.
- **Major Finding:** خلل مؤثر يتطلب تصحيحاً قبل الاعتماد أو التسليم.
- **Critical Finding:** خلل جوهري يهدد سلامة السجل أو إمكانية تتبع الدليل أو صحة تمثيله.

### 5.9 Corrective Actions

- Record Correction.
- Source Verification.
- Reclassification.
- Mapping Correction.
- Context Restoration.
- Duplicate Consolidation.
- Evidence Gap Registration.
- Record Reopening.

### 5.10 Quality Control Record

| الحقل | الوصف |
|---|---|
| QC Record ID | معرف سجل ضبط الجودة |
| Related Evidence ID | معرف الدليل |
| Related Record ID | السجل محل المراجعة |
| QC Code | رمز الضابط |
| Review Criteria | معيار المراجعة |
| Review Finding | نتيجة المراجعة |
| Finding Severity | درجة المخالفة |
| Corrective Action | الإجراء التصحيحي |
| Reviewer | المراجع |
| Review Date | تاريخ المراجعة |
| Closure Status | حالة الإغلاق |
| Evidence Reference | مرجع الإثبات |

### 5.11 Functional Boundary

تضمن F01 سلامة تنظيم الأدلة وسجلاتها. ولا تتولى إصدار أحكام عن Reliability أو Validity أو Relevance أو Evidence Strength أو Evidence Sufficiency.

---

## 6. Record Structure

### 6.1 Purpose

تحديد بنية موحدة لسجلات الأدلة التي تنشئها L3-F01، بما يضمن تنظيم الأدلة ومصادرها وتصنيفاتها وعلاقاتها بالادعاءات وسياقاتها وفجواتها، مع المحافظة على التتبع والإصدارات وتاريخ التغييرات.

### 6.2 Record Structure Principles

| الرمز | المبدأ | المتطلب |
|---|---|---|
| RS-M01 | Standardization | اعتماد بنية موحدة لكل نوع سجل. |
| RS-M02 | Unique Identification | تخصيص معرف فريد لكل سجل. |
| RS-M03 | Traceability | إمكانية تتبع الدليل إلى مصدره والبيانات المرتبطة به. |
| RS-M04 | Relationship Management | توثيق العلاقات بين الأدلة والادعاءات والفرضيات والسجلات. |
| RS-M05 | Context Preservation | المحافظة على سياق إنتاج الدليل وجمعه. |
| RS-M06 | Classification Consistency | تطبيق تصنيفات موحدة. |
| RS-M07 | Version Control | ضبط الإصدارات والتغييرات. |
| RS-M08 | Evidence Integrity | المحافظة على سلامة المرجع الأصلي ومحتواه. |
| RS-M09 | Status Management | تسجيل حالة كل سجل بصورة مستقلة. |
| RS-M10 | Change History | الاحتفاظ بتاريخ التغييرات ومبرراتها. |

### 6.3 Required Record Types

تتكون البنية الأساسية من سبعة أنواع سجلات:

| الرمز | اسم السجل | الغرض |
|---|---|---|
| L3-F01-R01 | Evidence Inventory | تسجيل الأدلة وتحديد خصائصها الأساسية. |
| L3-F01-R02 | Evidence Map | ربط الأدلة بالادعاءات والفرضيات. |
| L3-F01-R03 | Evidence Classification Record | توثيق تصنيفات الأدلة. |
| L3-F01-R04 | Evidence Source Register | توثيق مصادر الأدلة ومعلوماتها. |
| L3-F01-R05 | Evidence Traceability Record | حفظ مسار التتبع والعلاقات المرجعية. |
| L3-F01-R06 | Evidence Gap Report | تسجيل الفجوات في الأدلة المطلوبة. |
| L3-F01-R07 | Evidence Context Record | توثيق سياق الأدلة والقيود المرتبطة بها. |

### 6.4 Record Fields

**L3-F01-R01 | Evidence Inventory**

- Evidence ID.
- Evidence Title.
- Evidence Description.
- Evidence Type.
- Evidence Nature.
- Evidence Source.
- Origin Classification.
- Related Claim IDs.
- Related Hypothesis IDs.
- Collection Date.
- Evidence Date.
- Source Reference.
- Context Reference.
- Record Status.
- Version.

**L3-F01-R02 | Evidence Map**

- Evidence Map ID.
- Evidence ID.
- Claim ID.
- Hypothesis ID.
- Relationship Type.
- Relationship Rationale.
- Context Reference.
- Related Evidence IDs.
- Mapping Status.
- Reviewer.
- Review Date.
- Version.

Relationship Types: Supports, Challenges, Contradicts, Contextualizes, Neutral, Insufficient to Assess.

**L3-F01-R03 | Evidence Classification Record**

- Classification ID.
- Evidence ID.
- Evidence Nature.
- Evidence Source.
- Evidence Origin.
- Classification Category.
- Classification Rationale.
- Additional Classification.
- Classification Status.
- Reviewer.
- Review Date.
- Version.

**L3-F01-R04 | Evidence Source Register**

- Source ID.
- Source Name.
- Source Type.
- Source Category.
- Author or Organization.
- Publication or Creation Date.
- Access Date.
- Original Reference.
- Source Location.
- Source Version.
- Accessibility Status.
- Related Evidence IDs.
- Source Limitations.
- Verification Status.

**L3-F01-R05 | Evidence Traceability Record**

- Traceability ID.
- Evidence ID.
- Original Source ID.
- Source Reference.
- Related Claim ID.
- Related Hypothesis ID.
- Related Test ID.
- Related Project Record ID.
- Data Origin.
- Transformation or Processing History.
- Version Reference.
- Traceability Status.
- Verification Notes.

**L3-F01-R06 | Evidence Gap Report**

- Gap ID.
- Related Claim ID.
- Related Hypothesis ID.
- Required Evidence.
- Missing Evidence Description.
- Gap Category.
- Reason for Gap.
- Potential Impact.
- Priority.
- Additional Evidence Requirement.
- Responsible Function.
- Status.
- Review Date.

Gap Categories:

- Missing Evidence.
- Inaccessible Evidence.
- Incomplete Evidence.
- Unverified Source.
- Insufficient Coverage.
- Context Gap.
- Unlinked Evidence.

**L3-F01-R07 | Evidence Context Record**

- Context ID.
- Evidence ID.
- Context Description.
- Geographic Context.
- Temporal Context.
- Population or Sample Context.
- Collection Environment.
- Production Method.
- Known Constraints.
- Potential Contextual Bias.
- Related Assumptions.
- Context Reference.
- Version.

### 6.5 Common Record Fields

تستخدم الحقول التالية في السجلات بحسب طبيعة كل نوع:

- Record ID.
- Record Title.
- Layer & Function.
- Project Reference.
- Record Type.
- Description.
- Related Records.
- Evidence References.
- Assumptions.
- Status.
- Version.
- Created Date.
- Updated Date.
- Responsible Party.
- Review Status.
- Change History.

لا يشترط وجود جميع الحقول في كل سجل. تحدد الحقول الإلزامية والشرطية وفق نوع السجل والغرض منه.

### 6.6 Record Lifecycle

تُستخدم الحالات التالية لإدارة دورة حياة السجل:

1. Draft.
2. Under Review.
3. Approved.
4. Rejected.
5. Superseded.
6. Archived.

يجب الفصل بين اعتماد السجل إدارياً وبين قبول محتواه باعتباره دليلاً علمياً صالحاً. حالة Approved تعني اجتياز السجل لمتطلبات المراجعة المحددة، ولا تعني تلقائياً اعتماد الاستنتاجات التي قد يستند إليها.

### 6.7 Change Record

يسجل كل تغيير مؤثر باستخدام الحقول التالية:

- Change ID.
- Affected Record ID.
- Previous Version.
- New Version.
- Change Description.
- Change Rationale.
- Source or Trigger.
- Impact on Related Records.
- Review Status.
- Approval Status.

### 6.8 L3-F01 Closure Package

يتكون ملف الإغلاق من ست مجموعات:

| المجموعة | المحتويات |
|---|---|
| A. Evidence Records | Evidence Inventory, Evidence Classification Record |
| B. Mapping Records | Evidence Map |
| C. Source Records | Evidence Source Register, Evidence Traceability Record |
| D. Context Records | Evidence Context Record |
| E. Gap Records | Evidence Gap Report |
| F. Closure Record | L3-F01 Closure Report |

### 6.9 L3-F01 Closure Report

الحقول المطلوبة:

- Function Reference.
- Closure Status.
- Scope of Evidence Mapping.
- Total Evidence Records.
- Evidence Classification Summary.
- Claim and Hypothesis Mapping Summary.
- Source Traceability Status.
- Identified Evidence Gaps.
- Known Limitations.
- Unresolved Issues.
- Quality Review Results.
- Handover Status.
- Closure Date.
- Version.

### 6.10 Handover

| الوظيفة المستقبلة | المخرجات |
|---|---|
| F02 | Evidence Inventory, Source Register, Context Records, Traceability Records |
| F03 | Evidence Map, Classification Records, Claim Relationships |
| F04 | Evidence Map, Evidence Gap Report, Coverage Information |
| F05 | مخرجات تقييم الأدلة السابقة ذات الصلة بتقييم عدم اليقين والثقة |

---

# 7. Integrated Functional Architecture

يوضح التسلسل التالي موقع F01 داخل Layer 3، والعلاقة بين تنظيم الأدلة وتقييمها.

```mermaid
flowchart TD
    A["Layer 2 Outputs<br/>Claims, Hypotheses, Tests, Validation Records"]
    B["L3-F01<br/>Evidence Mapping & Structuring"]
    C["L3-F02<br/>Evidence Quality Appraisal"]
    D["L3-F03<br/>Evidence Synthesis & Consistency Assessment"]
    E["L3-F04<br/>Evidence Strength & Sufficiency Assessment"]
    F["L3-F05<br/>Uncertainty & Confidence Assessment"]
    G["Layer 4<br/>Decision Assessment"]

    A --> B
    B --> C
    B --> D
    B --> E
    C --> D
    C --> E
    D --> E
    C --> F
    D --> F
    E --> F
    F --> G

    C -. "Mapping or source issue" .-> B
    D -. "Missing relationship or context" .-> B
    E -. "Coverage gap" .-> B
```

**التفسير الوظيفي:**

- F01 تنظم الأدلة وتحدد علاقاتها.
- F02 تقيّم جودة الأدلة.
- F03 تجمع الأدلة وتفحص الاتساق والتعارض.
- F04 تقيّم قوة الأدلة وكفايتها.
- F05 تقيّم عدم اليقين والثقة في ضوء نتائج الوظائف السابقة.
- Layer 4 تستخدم مخرجات Layer 3 ضمن آلية اتخاذ القرار.

الأسهم الراجعة تعني إمكانية إعادة فتح سجلات F01 عند اكتشاف مشكلة في المصدر أو السياق أو الربط. لا تعني إعادة تنفيذ الوظيفة كاملة في كل مرة.

# 8. Research Traceability & Verification

يجب أن نفرّق هنا بين ثلاثة مستويات:

1. ما تدعمه الأدبيات بصورة مباشرة.
2. ما تم استخلاصه تحليلياً من أكثر من مرجع.
3. ما تم اقتراحه كتصميم وظيفي خاص بالإطار.

## 8.1 Literature-to-Function Traceability

| المكوّن | الأساس البحثي | نوع الارتباط |
|---|---|---|
| Evidence Identification | EFSA 2017, Gough 2021 | دعم مباشر لمتطلبات تحديد الأدلة وتوثيقها. |
| Evidence Classification | EFSA 2017 | دعم لمبادئ تنظيم الأدلة وتحديد طبيعتها ومصادرها. |
| Evidence-to-Claim Mapping | Gough 2021, EFSA 2017 | دعم للعلاقة بين الأدلة والادعاءات والاستنتاجات. |
| Evidence Traceability | EFSA 2017, EFSA 2018 | دعم للشفافية وقابلية التتبع وتوثيق المصادر والقيود. |
| Evidence Context Documentation | EFSA 2018, Gough 2021 | دعم لمراعاة السياق والقيود عند تفسير الأدلة. |
| Evidence Gap Identification | EFSA 2017, EFSA 2018 | دعم لتوثيق نقص المعلومات والقيود. |
| Evidence Structure Maintenance | Analytical Synthesis | استنتاج تصميمي مستند إلى الحاجة إلى تحديث السجلات والمحافظة على العلاقات. |
| Seven Record Types | Framework Design | بنية مقترحة خاصة بالإطار، وليست تصنيفاً معيارياً مفروضاً من الأدبيات. |
| Validation Results | Framework Design | تصنيف تشغيلي مقترح للتحقق من سلامة تنظيم الأدلة. |
| Quality Control Codes | Framework Design | ضوابط داخلية مقترحة لإدارة جودة السجلات. |
| Closure States | Framework Design | آلية إدارية مقترحة لضبط الإغلاق وإعادة الفتح. |

## 8.2 Core References

**R01. EFSA Scientific Committee (2017)**

*Guidance on the use of the weight of evidence approach in scientific assessments.*

EFSA Journal, 15(8), 4971.

DOI: https://doi.org/10.2903/j.efsa.2017.4971

علاقته بالوظيفة: تنظيم الأدلة، توثيق مصادرها، وتهيئة قاعدة واضحة لتقييم الأدلة لاحقاً.

**R02. EFSA Scientific Committee (2018)**

*Guidance on uncertainty analysis in scientific assessments.*

EFSA Journal, 16(1), 5123.

DOI: https://doi.org/10.2903/j.efsa.2018.5123

علاقته بالوظيفة: توثيق القيود ومصادر عدم اليقين والمحافظة على المعلومات اللازمة لتفسير الأدلة.

**R03. Gough, D. (2021)**

*Appraising Evidence Claims.*

Review of Research in Education, 45(1), 1-26.

DOI: https://doi.org/10.3102/0091732X20985072

علاقته بالوظيفة: تقييم العلاقة بين الادعاءات والأدلة، وأهمية النظر في طبيعة الأدلة وملاءمتها عند بناء الاستنتاجات.

## 8.3 Research Limitations

هناك حدود يجب تسجيلها في Research Traceability:

- مراجع EFSA تنطلق من سياق التقييمات العلمية، ولذلك لا يجوز نقل جميع إجراءاتها إلى المشاريع التجارية والتقنية دون تكييف.
- مبادئ تقييم الادعاءات لا تحدد بمفردها البنية التشغيلية للسجلات المقترحة.
- تقسيم الوظيفة إلى ثماني وظائف فرعية هو قرار تصميمي يحتاج إلى تقييم لاحق.
- لا تثبت المراجع الثلاثة أن حالات الإغلاق أو رموز ضبط الجودة المقترحة هي تصنيفات معيارية متفقاً عليها.
- قابلية تطبيق هذه البنية على أنواع مختلفة من المشاريع تحتاج إلى اختبار وتقييم تجريبي.

## 8.4 Research Verification Conclusion

النتيجة الحالية:

**توجد قاعدة بحثية تدعم المبادئ الأساسية لوظيفة Evidence Mapping & Structuring. أما تفاصيل البنية التشغيلية والسجلات والضوابط وحالات الإغلاق فهي مقترحات تصميمية خاصة بالإطار، ويجب تقييمها ضمن عملية التحقق من الإطار نفسه.**

هذا استنتاج عن الأساس البحثي المتاح، وليس إثباتاً للفاعلية العملية.

---

# 9. Final Consistency Review

| مجال المراجعة | النتيجة |
|---|---|
| Functional Scope | متسق مع هدف Layer 3 |
| Dependencies | محددة مع الوظائف الداخلية والمصادر الخارجية |
| Validation Requirements | منفصلة عن التقييم العلمي لجودة الأدلة |
| Exit Criteria | لا تخلط بين اكتمال التنظيم وكفاية الأدلة |
| Quality Controls | تركز على سلامة السجلات والتتبع |
| Record Structure | تغطي الأدلة والمصادر والعلاقات والسياق والفجوات |
| Cross-Functional Handover | محدد لكل وظيفة مستقبلة |
| Research Traceability | يميز بين الدعم البحثي والتصميم المقترح |
| Iteration & Reopening | يسمح بالتحديث المنضبط دون فقدان تاريخ السجلات |

## 9.1 ملاحظات تصميمية قبل الاعتماد النهائي

أرى ضرورة تثبيت أربعة ضوابط تشغيلية في المواصفة:

**أولاً: فصل Evidence Type عن Evidence Nature**

يجب تعريف Evidence Type باعتباره تصنيفاً وصفياً إضافياً عند الحاجة، وتجنب استخدامه كمرادف لـ Evidence Nature. ويُفضّل ألا يكون حقلاً إلزامياً إلا إذا تم تحديد قائمة قيم واضحة له.

**ثانياً: عدم مساواة Source Verification ب Evidence Quality Appraisal**

التحقق من وجود المصدر وصحة بياناته لا يثبت أن محتواه موثوق أو صحيح. يجب إبقاء هذا الفصل واضحاً في جميع السجلات.

**ثالثاً: التعامل مع استقلالية الأدلة**

قد تعتمد عدة تقارير على مجموعة البيانات الأصلية نفسها. لذلك لا يجوز اعتبار اختلاف التقارير دليلاً على استقلال مصادرها. يسجل الارتباط المشترك عندما يكون معروفاً، وتُترك عملية تقييم أثره إلى الوظائف اللاحقة.

**رابعاً: الفصل بين حالة السجل ونتيجة التحقق**

مثلاً، قد يكون السجل Approved إدارياً، بينما نتيجة التحقق الخاصة بحقل معين Inconclusive. لا يوجد تناقض بين الحالتين لأنهما تقيسان أمرين مختلفين.

هذه الضوابط توضيحات تشغيلية، ولا تغير الأقسام الستة المعتمدة.

---

# 10. Approval Status

**L3-F01 | Evidence Mapping & Structuring**

**Pending Final Approval**

**Integrated Specification v1.0**

| العنصر | الحالة |
|---|---|
| Section 1 | **Approved** |
| Section 2 | **Approved** |
| Section 3 | **Approved** |
| Section 4 | **Approved** |
| Section 5 | **Approved** |
| Section 6 | **Approved** |
| Integrated Consistency Review | Completed |
| Research Traceability | Completed at current review level |
| Final Integrated Approval | Awaiting approval |

**المطلوب الآن هو مراجعة واعتماد المواصفة المتكاملة بكامل أقسامها.**

لن أعتبر L3-F01 مغلقة نهائياً أو أنتقل إلى L3-F02 قبل اعتمادك الصريح لهذه النسخة.

## User

ممتاز جدا تم الاعتماد

## ChatGPT

تم اعتماد وإغلاق:

# L3-F01 | Evidence Mapping & Structuring

**Approved & Closed**

**Integrated Specification v1.0**

تم تثبيت المواصفة المتكاملة بجميع أقسامها الستة، مع اعتماد نتائج مراجعة الاتساق والتتبع البحثي باعتبارها جزءاً من النسخة المعتمدة.

### تحديث حالة Layer 3

| الوظيفة | الحالة |
|---|---|
| L3-F01 Evidence Mapping & Structuring | **Approved & Closed** |
| L3-F02 Evidence Quality Appraisal | **Next** |
| L3-F03 Evidence Synthesis & Consistency Assessment | Pending |
| L3-F04 Evidence Strength & Sufficiency Assessment | Pending |
| L3-F05 Uncertainty & Confidence Assessment | Pending |

## الخطوة التالية

**L3-F02 | Evidence Quality Appraisal**

سنبدأ بالقسم الأول:

**Section 1: Purpose & Functional Boundaries**

السؤال المركزي لهذه الوظيفة:

*How reliable, valid, and relevant is the available evidence for assessing the claims and hypotheses under consideration?*

