---
title: "Layer 3 | Integrated Functional Review"
record_id: "L3-IFR-001"
version: "1.0"
status: "Approved and Closed"
approval_date: "2026-12-26"
source_basis:
  - "L3-F01 v1.0 Approved and Closed"
  - "L3-F02 v1.0 Approved and Closed"
  - "L3-F03 v1.0 Approved and Closed"
  - "L3-F04 v1.0 Approved and Closed"
  - "L3-F05 v1.0 Approved and Closed"
  - "L3 Preliminary Architectural Review"
---

# Layer 3 | Evidence & Validation Engine
# Integrated Functional Review

**Document ID:** L3-IFR-001  
**Version:** 1.0  
**Status:** Approved and Closed  
**Approval date:** 26 December 2026  
**Approval basis:** Explicit user approval of the five integration decisions and eight Layer 3 integration controls.  
**Review type:** Desktop functional and documentary integration review  
**Scope:** Interfaces, shared records, handover conditions, duplicate controls, record traceability, and cumulative assessment logic.

## 1. Purpose and status

This review examines the five approved Layer 3 functional specifications as one evidence-assessment engine. It does not reopen or replace any approved function specification.

The source conversation records the five functions as **v1.0 Approved & Closed**. It also records an earlier preliminary architecture review, completed after F01 and F02 and before F03–F05 were finished. The same conversation then identifies a further review of the completed engine as the next architectural step: interfaces, shared records, handover conditions, duplicate controls, and cumulative assessment logic.

The historical conversation identified this review as the next architectural step but did not record its completion. This review was prepared against the five recovered specifications and was subsequently approved by the user on 26 December 2026. The decisions and eight controls recorded in this v1.0 document now constitute the approved Layer 3 integration baseline.

## 2. Approved baseline reviewed

| Function | Approved responsibility | Final specification |
|---|---|---|
| L3-F01 | Evidence Mapping & Structuring | v1.0 Approved & Closed |
| L3-F02 | Evidence Quality Appraisal | v1.0 Approved & Closed |
| L3-F03 | Evidence Synthesis & Consistency Assessment | v1.0 Approved & Closed |
| L3-F04 | Evidence Strength & Sufficiency Assessment | v1.0 Approved & Closed |
| L3-F05 | Uncertainty & Confidence Assessment | v1.0 Approved & Closed |

The reviewed files retain the approved six-section structures, function-specific records, validation requirements, exit criteria, quality controls, research traceability, integration refinements, and approval records.

## 3. Integrated functional architecture

The responsibilities form a coherent sequence without turning the five functions into a rigid one-way pipeline. Later functions reuse selected upstream records and may need direct access to source records.

```mermaid
flowchart TD
    L2["Layer 2 outputs: claims, hypotheses, tests, validation records"]
    F1["L3-F01: Evidence Mapping & Structuring"]
    F2["L3-F02: Evidence Quality Appraisal"]
    F3["L3-F03: Evidence Synthesis & Consistency"]
    F4["L3-F04: Evidence Strength & Sufficiency"]
    F5["L3-F05: Uncertainty & Confidence"]
    L4["Layer 4: Decision Assessment"]

    L2 --> F1
    F1 --> F2
    F1 --> F3
    F1 --> F4
    F1 --> F5
    F2 --> F3
    F2 --> F4
    F2 --> F5
    F3 --> F4
    F3 --> F5
    F4 --> F5
    F4 -. "Supporting strength/sufficiency records" .-> L4
    F5 --> L4
```

**Interpretation:** F01 establishes the evidence structure. F02 appraises individual evidence and its sources. F03 examines relationships among findings, including consistency and contradiction. F04 evaluates the strength and sufficiency of the body of evidence separately. F05 evaluates remaining uncertainty and the confidence justified by the preceding assessments. Layer 4 uses these assessment results for decision analysis; Layer 3 does not issue the project decision.

## 4. Interface and handover review

| Source | Receiving function | Required information established in the specifications | Integration assessment |
|---|---|---|---|
| Layer 2 | F01 | Claims, hypotheses, tests, validation records, and project context | Appropriate starting input |
| F01 | F02 | Evidence Inventory, Source Register, Context Records, Traceability Records | Enables source and evidence appraisal |
| F01 | F03 | Evidence Map, Classification Records, Claim Relationships | Enables grouping and cross-evidence synthesis |
| F01 | F04 | Evidence Map, Evidence Gap Report, Coverage Information | Supports coverage and sufficiency assessment |
| F01 | F05 | Evidence identity, context, classification, traceability, and relevant earlier outputs | Foundational inputs; not a substitute for F02–F04 |
| F02 | F03 | Quality, reliability, validity, relevance, bias, and limitation findings | Necessary context for interpreting differences among evidence items |
| F02 | F04 | Evidence appraisal results and methodological limitations | Informs strength assessment without replacing synthesis |
| F02 | F05 | Bias, limitations, uncertainty sources, and validation results | Informs uncertainty analysis |
| F03 | F04 | Synthesis, comparison, consistency, contradiction, integrated findings, validation results, and unresolved issues | Appropriate input to strength and sufficiency assessment |
| F03 | F05 | Integrated findings, contradictions, source dependencies, methodological/contextual limitations, and unresolved issues | Preserves uncertainty arising from disagreement or heterogeneity |
| F04 | F05 | Strength, sufficiency, limitations, gaps, robustness, and sensitivity findings | Supports confidence and residual-uncertainty assessment |
| F04 | Layer 4 | Source-owned Evidence Strength and Evidence Sufficiency results, reports, summaries, limitations, gaps, robustness, and traceability records | Direct supporting inputs to Layer 4; F04 remains the owner of these conclusions |
| F05 | Layer 4 | Uncertainty and Confidence report, summary, underlying records, validation/QC records, traceability, and closure report, referencing the relevant F01–F04 records | Consolidated uncertainty/confidence synthesis; it does not replace or duplicate F04's source-owned results |

**Approved Layer 4 receiving contract:** Layer 4 receives F04's source-owned Strength and Sufficiency outputs as direct supporting records, and receives F05's consolidated Uncertainty and Confidence assessment as a separate assessment package that references the relevant F01–F04 source records. Layer 4 consumes both; it must not interpret them as competing assessments or treat the F05 package as replacing F04's records.

A receiving function may inspect or assess an input within its own scope, but it must not silently overwrite the source function's approved result.

## 5. Record ownership and shared identity

### 5.1 Record ownership

The specifications define function-specific records. The review therefore proposes the following ownership rule for the integrated engine:

- F01 owns evidence inventory, mapping, classification, source, context, traceability, and gap records.
- F02 owns appraisal records and the records that validate and review its appraisal process.
- F03 owns grouping, extraction, comparison, consistency, contradiction, synthesis, integrated findings, and synthesis traceability records.
- F04 owns coverage, support, strength, sufficiency, limitations/gaps, robustness/sensitivity, and its traceability records.
- F05 owns uncertainty, classification, impact, assumptions, confidence, uncertainty reduction, and its traceability records.

A downstream function should reference the source record and its version. It should not create an indistinguishable duplicate or modify a record owned by another function. A downstream analysis record remains a distinct record with its own identifier and rationale.

### 5.2 Cross-functional identity

The specifications already use or require identifiers such as:

- Evidence ID
- Source ID
- Claim ID
- Hypothesis ID
- Record ID
- Function ID
- Record Version / Version
- Related Record references

**Approved integration requirement:** every cross-functional reference must retain the source Record ID, source Function ID, source Record Version, and the relevant Evidence ID, Claim ID, and/or Hypothesis ID when applicable. A receiving record must preserve the identity and version of the source it used.

This is an approved integration-level reference rule. It does not renumber or silently rewrite any approved v1.0 function-specific record schema. Any physical schema change or addition of fields within an individual function specification remains subject to documented change control.

## 6. Duplicate evidence and source independence

The current specifications establish complementary responsibilities:

1. F01 identifies duplicate evidence items and prevents duplicate copies from being counted as independent evidence.
2. F02 verifies source identity and appraisal quality, while recording source limitations and the basis for appraisal.
3. F03 compares findings and records agreement, contradiction, divergence, and source relationships.
4. F04 includes a specific Source Independence Control (QC07), preventing the apparent strength of a body of evidence from being inflated by dependent sources.
5. F05 uses the preceding outputs and preserves unresolved dependence and uncertainty when assessing confidence.

**Integration conclusion:** these controls are complementary, not duplicate functions. The distinction to preserve is:
- duplicate artifact detection and evidence identity belong to F01;
- source appraisal belongs to F02;
- cross-evidence comparison belongs to F03;
- the effect of source dependence on strength belongs to F04;
- its residual effect on uncertainty and confidence belongs to F05.

A repeated document, multiple reports derived from one underlying dataset, and genuinely independent evidence are not equivalent cases. The integrated process must preserve those distinctions.

## 7. Cumulative assessment logic

The five functions should not collapse their results into one undocumented score.

| Dimension | Function | Result that must remain distinguishable |
|---|---|---|
| Evidence structure and coverage inputs | F01 | What evidence exists, its source/context, its claim relationships, and identified gaps |
| Individual evidence quality | F02 | Source/methodological quality, reliability, validity, relevance, bias, and limitations |
| Cross-evidence synthesis | F03 | Agreement, inconsistency, contradiction, divergence, and integrated findings |
| Body-of-evidence assessment | F04 | Evidence Strength and Evidence Sufficiency reported separately |
| Residual uncertainty and confidence | F05 | Uncertainty sources, assumptions, impact, reduction options, and justified confidence |

The approved F04 specification explicitly separates strength from sufficiency. The approved F05 specification also rejects a universal confidence score or weighting system and allows a completed assessment to conclude that confidence is limited.

**Integration rule proposed:** preserve the original outputs of every function. A later function may derive a new assessment from them, but it must not recast an upstream result as though it had been produced by the later function.

## 8. Findings and matters requiring a decision

### Finding 1 — Functional boundaries are coherent

The five functions address different assessment questions. No additional function or change to the approved five-function structure is indicated by this documentary review.

**Disposition:** No change proposed.

### Finding 2 — The handover from F04 and F05 to Layer 4 needs one receiving contract

F04 specifies handover of strength/sufficiency results to Layer 4. F05 separately provides a consolidated uncertainty/confidence package based on F01–F04. The specifications do not yet state one explicit Layer 4 intake rule explaining whether F04 records arrive as direct supporting records referenced by F05, as parallel inputs, or both.

**Approved decision:** F04 remains the sole owner of its Evidence Strength and Evidence Sufficiency conclusions and their source records. F04 makes those records directly available to Layer 4 as supporting inputs. F05 prepares the integrated Uncertainty and Confidence package and references the relevant F01–F04 source records, including F04's assessment records. Layer 4 consumes both packages as complementary inputs. F05 does not reproduce, replace, or overrule F04's findings.

### Finding 3 — F05 dependency completion needs an explicit partial-input rule

F05 depends on outputs from F01–F04. Its specification allows mandatory and conditional dependencies and requires failure handling. The integrated engine should make visible whether an unavailable upstream result blocks F05, allows a qualified assessment, or is not applicable.

**Approved decision:** F05 must classify every dependency as mandatory, conditional, or informational and record its availability and applicability. A missing or invalid mandatory input blocks an unqualified complete assessment and normal closure. A qualified/limited assessment may proceed only where the approved scope and dependency rules permit it, with the missing input, reason, impact, limitation, and resulting qualification documented. A conditional input may be absent only with a recorded applicability decision and rationale. An input marked Not Applicable requires an explicit reason. A missing input must never be interpreted as a negative result, as proof that uncertainty is absent, or as a completed assessment.

### Finding 4 — Record and output coding is not fully uniform across functions

The approved specifications use function-specific record identities, but differ in how closure reports and output identifiers are represented. For example, F03's final approved record set includes R01–R12 after the four integrated refinements; F04 and F05 use CR01 for closure reporting; F02 lists a closure report among its outputs; F01 includes a closure report in its closure package. Output identifiers are explicit in some functions and are not uniformly presented across all five.

**Approved decision:** all existing v1.0 Record IDs, output identifiers, closure-record identifiers, and historical references remain unchanged. No retrospective renumbering or forced schema rewrite is permitted as part of this review. For cross-functional references and future integration registers, identify a record using the owning Function ID, the exact Record ID used by that approved function specification, and the Record Version. Fully prefixed identifiers must be used where the approved specification defines them. A short identifier such as R01 may be used only within an explicitly identified function context; it must not be treated as a globally unique identifier by itself. New records must follow the owning function's approved identifier convention or be introduced through change control.

### Finding 5 — Cross-functional version impact should be explicit

The functions preserve record versions, change history, traceability, and reassessment/reopening provisions. The integrated layer needs a consistent way to identify downstream assessments that reference an earlier version of an upstream record.

**Approved decision:** every downstream assessment records the source record version used. A change to a source record triggers a documented downstream impact check identifying affected consuming records and functions. The impact check determines and records whether reassessment is required, its scope, and its rationale. A source change does not automatically invalidate all downstream assessments, and prior versions and their assessment lineage must be preserved.

## 9. Approved Layer 3 integration controls

The user approved all eight controls below on 26 December 2026. They are part of the Layer 3 Integrated Functional Review v1.0 baseline.

| Approved ID | Control | Acceptance condition |
|---|---|---|
| L3-IC-01 | Functional Boundary Integrity | Each assessment is performed by its designated function; downstream functions do not assume ownership of upstream responsibilities |
| L3-IC-02 | Dependency Completeness | Mandatory, conditional, unavailable, and not-applicable inputs are distinguished and recorded |
| L3-IC-03 | Evidence and Record Identity | Evidence, source, claim, hypothesis, and record references resolve to unique identifiers |
| L3-IC-04 | Single Record Ownership | Each source record has one owning function; consumers reference the source rather than replacing it |
| L3-IC-05 | Version and Change Traceability | Downstream assessments identify the versions used and document the impact of relevant source changes |
| L3-IC-06 | Duplicate and Independence Integrity | Repeated artifacts are not counted as independent evidence; source dependence is assessed in the appropriate function |
| L3-IC-07 | Assessment Dimension Separation | Quality, consistency, strength, sufficiency, uncertainty, and confidence remain separately interpretable |
| L3-IC-08 | Layer 4 Handover Integrity | Layer 4 receives complete, traceable F04/F05 outputs with a clear relationship between supporting records and the consolidated package |

## 10. Review conclusion

**Final review conclusion:** the five approved functional specifications form a coherent evidence-assessment engine at the conceptual and documentary level. Their functional sequence, responsibilities, handover interfaces, and core assessment distinctions are compatible. No additional function is required, and the review does not reopen or modify any of the five v1.0 function specifications.

The four integration decisions and all eight controls in this document are **Approved**. The Layer 3 Integrated Functional Review is therefore **Approved and Closed at the functional-design level, version 1.0**.

This closure is documentary and architectural. No database schemas, implementation, live records, integration tests, or empirical effectiveness results were examined. It does not establish operational validity or practical success. Practical verification remains a separate future activity.

## 11. Final approval record

**Layer 3 | Integrated Functional Review v1.0**

**Approved and Closed**  
**Approval date:** 26 December 2026  
**Approval authority:** User approval recorded in the project conversation.

**Approved scope:**
- Integrated review of L3-F01 through L3-F05.
- Cross-functional responsibility and interface boundaries.
- F04/F05-to-Layer 4 receiving contract.
- F05 mandatory, conditional, informational, unavailable, and not-applicable dependency handling.
- Record identity and coding convention, without changing existing v1.0 identifiers.
- Source-version traceability and downstream impact assessment.
- L3-IC-01 through L3-IC-08.

**Approval limits:**
- The five underlying functional specifications remain at their existing v1.0 baselines.
- No historical record identifiers are renumbered.
- The approved integration controls do not constitute completed implementation or test execution.
- Practical and empirical validation remains open and must be evidenced separately.

**Final status:** Layer 3 Integrated Functional Review v1.0 — **Approved & Closed**.
