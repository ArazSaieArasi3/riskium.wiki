# Treatment Decision Information

**Source ID:** `RKM-C041` · **Subdomain:** [D06 · Risk Treatment](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A recorded decision about treating risk, including the selected option, rationale, responsible authority and relevant basis.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-19` | outgoing `decisionAbout` | [Risk Case](RKM-X01) | 0..* → 1 |
| `R-20` | outgoing `selectsStrategy` | [Treatment Strategy Term](RKM-C042) | 0..* → 1 |
| `R-60` | incoming `recordsDecision` | [Entry Revision](RKM-C023) | 1..* → 0..* |
| `R-63` | outgoing `isSpecifiedByPlan` | [Plan Specification](RKM-C043) | 0..* → 0..* |
| `RK2-014` | outgoing `basedOnEvaluation` | [Risk Evaluation Outcome](RKM-X04) | 0..* → 0..* |
| `RK2-015` | outgoing `recordsRemainingRiskAssessment` | [Assessment Information](RKM-C032) | 0..* → 0..* |

Generalizes: [Information Artifact](RKM-C014).  
Specialized by: none recorded.

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C041.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
