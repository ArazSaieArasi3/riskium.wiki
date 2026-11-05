# Assessment Information

**Source ID:** `RKM-C032` · **Subdomain:** [D05 · Risk Assessment](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A managed information artifact documenting an assessment and its scope, basis, methods, time context, participants and results. It is distinct from performing that assessment.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-11` | outgoing `assesses` | [Risk Case](RKM-X01) | 0..* → 1 |
| `R-12` | outgoing `hasBasis` | [Assessment Basis](RKM-C033) | 0..* → 1 |
| `R-13` | outgoing `hasDimensionResult` | [Dimension Assessment Result](RKM-C034) | 1 → 0..* |
| `R-17` | outgoing `hasScoreResult` | [Risk Score Result](RKM-C037) | 1 → 0..* |
| `R-26` | incoming `producesAssessmentInformation` | [Assessment Activity](RKM-C031) | 0..* → 0..* |
| `R-28` | incoming `documentsAssessment` | [Entry Revision](RKM-C023) | 1..* → 0..* |
| `R-45` | outgoing `assessmentContext` | [Risk Context Specification](RKM-C002) | 0..* → 0..1 |
| `R-46` | outgoing `usesMethod` | [Assessment Method Specification](RKM-C035) | 0..* → 0..1 |
| `R-47` | outgoing `epistemicStatus` | [Epistemic Status Term](RKM-C040) | 0..* → 0..1 |
| `RK2-013` | outgoing `recordsUncertainty` | [Uncertainty Statement](RKM-X03) | 0..* → 0..* |
| `RK2-015` | incoming `recordsRemainingRiskAssessment` | [Treatment Decision Information](RKM-C041) | 0..* → 0..* |
| `RX-012` | incoming `usesAssessment` | [Risk Evaluation Outcome](RKM-X04) | 0..* → 1..* |
| `RX-014` | outgoing `usesContextVersion` | [Artifact Version](RKM-C015) | 0..* → 1 |
| `RX-015` | outgoing `usesMethodVersion` | [Artifact Version](RKM-C015) | 0..* → 0..1 |

Generalizes: [Information Artifact](RKM-C014).  
Specialized by: none recorded.

## External definition and alignment status

**Documentary disposition:** `ANALOGY` · reviewed 2026-11-05.

**Authored comparison:** A security assessment report is a relevant documentary precedent; Riskium information also binds versions, methods, basis and temporal interpretation.

### Risk Assessment Report

**External source definition (paraphrase):** The formal documented output of risk assessment.

**Source:** Guide for Conducting Risk Assessments, NIST SP 800-30 Revision 1. September 2012; DOI 10.6028/NIST.SP.800-30r1. [Appendix B, printed B-9, PDF page 59](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf#page=59). Accessed 2026-11-05.

**Inspected scope:** Security-specific terms, selected glossary entries and tables only; not a universal enterprise-risk vocabulary. Glossary entries retain their original attributions.

Formal equivalence and subsumption remain **unassessed**. This documentary comparison asserts no OWL or SKOS alignment axiom and records no independent semantic rating.

[Review method, source register and all 80 decisions](External-Definitions).

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/ontology/riskium-model.json)


Reader **0.4.8** · documentary review **0.1.0** · [Source dossier](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/documentation/0.4.8/concepts/RKM-C032.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C032.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
