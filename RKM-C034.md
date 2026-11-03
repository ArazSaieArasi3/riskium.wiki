# Dimension Assessment Result

**Source ID:** `RKM-C034` · **Subdomain:** [D05 · Risk Assessment](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A result for one assessment dimension, qualified by its method, scale, basis and relevant temporal context.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-13` | incoming `hasDimensionResult` | [Assessment Information](RKM-C032) | 1 → 0..* |
| `R-14` | outgoing `usesScale` | [Assessment Scale](RKM-C036) | 0..* → 0..1 |
| `R-15` | outgoing `selectsLevel` | [Assessment Scale Level](RKM-C038) | 0..* → 0..1 |
| `R-18` | incoming `derivedFrom` | [Risk Score Result](RKM-C037) | 0..* → 0..* |
| `R-48` | outgoing `dimension` | [Assessment Dimension](RKM-C039) | 0..* → 1 |
| `RX-016` | outgoing `usesScaleVersion` | [Artifact Version](RKM-C015) | 0..* → 0..1 |

Generalizes: [Information Artifact](RKM-C014).  
Specialized by: none recorded.

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C034.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
