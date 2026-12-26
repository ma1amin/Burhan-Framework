---
title: "Layer 3 | Integrated Functional Review"
record_id: "L3-IFR-001"
version: "0.1"
status: "Draft for user review and approval"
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
**Version:** 0.1  
**Status:** Draft for user review and approval  
**Review type:** Desktop functional and documentary integration review  
**Scope:** Interfaces, shared records, handover conditions, duplicate controls, record traceability, and cumulative assessment logic.

## 1. Purpose and status

This review examines the five approved Layer 3 functional specifications as one evidence-assessment engine. It does not reopen or replace any approved function specification.

The source conversation records the five functions as **v1.0 Approved & Closed**. It also records an earlier preliminary architecture review, completed after F01 and F02 and before F03–F05 were finished. The same conversation then identifies a further review of the completed engine as the next architectural step: interfaces, shared records, handover conditions, duplicate controls, and cumulative assessment logic.

That final cross-function review was not recorded as completed or approved in the source material. This document is therefore a new review draft prepared against the recovered specifications. Its findings and proposed integration controls are not approved design changes until the user accepts them.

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
| F04 | Layer 4 | Strength/sufficiency results and supporting records | Direct supporting evidence; its relationship to the consolidated F05 package needs an explicit receiving contract |
| F05 | Layer 4 | Uncertainty and Confidence report, summary, underlying records, validation/QC records, traceability, and closure report | Appropriate consolidated Layer 3 handover |

The handover design is functionally coherent. The specifications also preserve a key safeguard: a receiving function may inspect or reassess an input within its own scope, but it must not silently overwrite the source function's approved result.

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

**Proposed integration requirement:** every cross-functional reference should retain the source Record ID, source Function ID, source Version, and relevant Evidence/Claim/Hypothesis IDs. If the source record changes, the receiving function should be able to identify which of its assessments may be affected.

This is an integration rule proposed by this review. It does not add a new field to an approved schema until the user approves it and the affected specifications are updated through change control.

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

**Proposed disposition:** F04 remains the owner of strength/sufficiency conclusions and provides their source records. F05 adds the uncertainty/confidence synthesis and references the relevant F01–F04 records. Layer 4 consumes both without treating them as separate or competing assessments of the same dimension. The exact package structure and acceptance gate require approval.

### Finding 3 — F05 dependency completion needs an explicit partial-input rule

F05 depends on outputs from F01–F04. Its specification allows mandatory and conditional dependencies and requires failure handling. The integrated engine should make visible whether an unavailable upstream result blocks F05, allows a qualified assessment, or is not applicable.

**Proposed disposition:** retain the dependency category and failure rationale in F05; do not silently treat a missing upstream assessment as a negative result or as evidence of no uncertainty. The acceptable partial-input conditions should be made explicit in the integration contract.

### Finding 4 — Record and output coding is not fully uniform across functions

The approved specifications use function-specific record identities, but differ in how closure reports and output identifiers are represented. For example, F03's final approved record set includes R01–R12 after the four integrated refinements; F04 and F05 use CR01 for closure reporting; F02 lists a closure report among its outputs; F01 includes a closure report in its closure package. Output identifiers are explicit in some functions and are not uniformly presented across all five.

**Proposed disposition:** do not renumber or rewrite approved records during this review. Decide whether a common naming convention is required for future schemas, while preserving each v1.0 baseline and its historical references.

### Finding 5 — Cross-functional version impact should be explicit

The functions preserve record versions, change history, traceability, and reassessment/reopening provisions. The integrated layer needs a consistent way to identify downstream assessments that reference an earlier version of an upstream record.

**Proposed disposition:** every downstream assessment records the source version it used. A later source change triggers an impact check; it does not automatically invalidate every downstream assessment. The receiving function documents whether reassessment is required.

## 9. Proposed integration controls for approval

The following are proposed controls for the integrated Layer 3 baseline. They are not currently approved controls.

| Proposed ID | Control | Acceptance condition |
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

**Preliminary conclusion:** the five approved functional specifications form a coherent evidence-assessment engine at the conceptual and documentary level. Their functional sequence, responsibilities, and core assessment distinctions are compatible.

The review does not recommend reopening the five v1.0 specifications or changing their approved functional boundaries.

The integrated design is **not yet ready for final closure** until the user resolves the receiving contract for F04/F05 to Layer 4, the treatment of incomplete F05 dependencies, the desired record/output coding convention, and the cross-functional source-version impact rule.

This is a documentary design review. No database schemas, implementation, live records, integration tests, or empirical effectiveness results were examined. It therefore does not establish operational validity or practical success.

## 11. Decisions requested

Please review and decide whether to approve:

1. The F04/F05-to-Layer 4 receiving contract described in Finding 2.
2. The partial-input handling rule for F05 described in Finding 3.
3. The record/output coding approach described in Finding 4, without renumbering existing v1.0 records.
4. The source-version and downstream-impact rule described in Finding 5.
5. The eight proposed integration controls in Section 9.

Upon approval, these decisions can be integrated into **L3 Integrated Functional Review v1.0**. Until then, this document remains **Draft v0.1** and the Layer 3 final integrated review remains open.
