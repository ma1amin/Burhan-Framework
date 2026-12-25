# Layer 5 | Integrated Functional Specification & Cross-Functional Alignment

**الإصدار المعتمد في سجل المشروع:** v1.0  
**الحالة:** Approved.  
**هذه الوثيقة:** نقل تجميعي للقرارات التكاملية المعتمدة، ولا تستبدل المواصفة التفصيلية الكاملة.

## 1. الغرض

توحيد مواصفات الوظائف السبع في Layer 5، وتحديد ملكية السجلات وحدود الوظائف والواجهات والاعتماديات بينها، ومعالجة ملاحظات التكامل IR-01 إلى IR-04.

## 2. ملاحظات التكامل المعتمدة

### IR-01 | Record Ownership & Duplication
تُفصل السجلات التالية رغم تشابه موضوعها:
- F07 R03 Decision Status & Transition Register: الحالات الرسمية للقرار وانتقالاتها.
- F07 R04 Decision Lifecycle Event Register: أحداث دورة حياة القرار.
- F07 R05 Decision History & Version Register: إصدارات القرار وتاريخه.
- F07 R17 Decision Lifecycle Status & History Record: الحالة والتاريخ التشغيليان لوظيفة F07 نفسها.

ضوابط إضافية:
- F02 R02 Conditions & Commitments Register لا يدمج مع F02 R03 Responsibility & Ownership Record.
- F01 R03 Implementation Plan Register منفصل عن F01 R08 Implementation Plan Change Record.
- F03 R03 Performance Indicator Register منفصل عن F03 R04 Performance Data Register وعن F03 R05 Performance Monitoring Record.
- F04 مسؤول عن الاكتشاف والتحليل، وF05 مسؤول عن تحقق المحفز وتأهيله.
- F06 يصدر توصية، ولا يحل محل Final Decision Record الذي تملكه Layer 4.
- F07 R08 Outstanding Obligations Register يتتبع نقل الالتزامات ومراجعها، ولا يكرر بيانات المصدر التي تملكها F02.

### IR-02 | Decision Lifecycle Closure
يجب الفصل بين:
- Decision Lifecycle Closure.
- Outstanding Obligations Closure.

يمكن إغلاق دورة حياة القرار مع استمرار التزامات قائمة فقط إذا تم نقل مسؤوليتها رسمياً، وقبلتها الجهة المستلمة، ووُثقت آلية المتابعة وحُفظ مرجع سجل الالتزام الأصلي.

### IR-03 | Reassessment Authorization Interface
F06 يجري إعادة التقييم ويصدر توصية. Layer 4 تتولى تحديد القرار اللاحق واعتماده. لا تملك F06 صلاحية تغيير القرار المعتمد.

### IR-04 | Feedback & Knowledge Governance
التغذية الراجعة لا تتحول تلقائياً إلى درس مستفاد، والدروس لا تصبح معرفة مؤسسية معتمدة إلا بعد المراجعة والتحقق والحوكمة.

## 3. ضوابط التكامل IC-01 إلى IC-10

1. **IC-01 | Unique Decision Identification**
2. **IC-02 | Reassessment Instance Identification**
3. **IC-03 | Decision Lineage Preservation**
4. **IC-04 | Single Source of Record**
5. **IC-05 | Cross-Functional Record Referencing**
6. **IC-06 | Status & Authorization Separation**
7. **IC-07 | Reassessment Governance Compliance**
8. **IC-08 | Outstanding Obligations Transfer**
9. **IC-09 | Evidence & Knowledge Traceability**
10. **IC-10 | Lifecycle Closure Integrity**

## 4. حدود المسؤولية بين الوظائف

- F01 تتبع تنفيذ القرار.
- F02 تراقب الشروط والالتزامات.
- F03 تراقب الأداء والنتائج والقيمة.
- F04 تكتشف الانحرافات والتغيرات وتحللها.
- F05 تتحقق من محفزات إعادة التقييم وتؤهل الإحالات.
- F06 تنفذ إعادة التقييم وتصدر التوصية.
- F07 تدير دورة حياة القرار والتاريخ والتغذية الراجعة والمعرفة.

لا يجوز نقل ملكية السجل المصدر بمجرد انتقال القرار بين الوظائف. تستخدم الوظائف المستهلكة المعرفات والمراجع بدلاً من إنشاء نسخ مصدرية موازية.

## 5. الحالة

اعتماد المواصفة التكاملية لا يعني تنفيذ اختبارات التكامل أو التحقق من مخططات الحقول أو اختبار النظام في بيئة تشغيل. هذه الأعمال موثقة في ITP-01 وITP-02 وحالتها Not Tested أو Blocked حيث ينطبق.
