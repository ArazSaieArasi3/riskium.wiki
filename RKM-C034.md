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

**Documentary disposition:** `ANALOGY` · reviewed 2026-11-05.

**Authored comparison:** DQV evaluates dataset quality; Riskium records a risk-dimension result. A measurement pattern is relevant without equating the assessment domains.

### dqv:QualityMeasurement

**External source definition (paraphrase):** Evaluation of a dataset or distribution against a quality metric.

**Source:** Data on the Web Best Practices: Data Quality Vocabulary. W3C Working Group Note, 15 December 2016. [§4.1](https://www.w3.org/TR/2016/NOTE-vocab-dqv-20161215/#dqv:QualityMeasurement). Accessed 2026-11-05.

**Inspected scope:** Dataset-quality vocabulary used by analogy only. This Note is work in progress, not a W3C Recommendation.

Formal equivalence and subsumption remain **unassessed**. This documentary comparison asserts no OWL or SKOS alignment axiom and records no independent semantic rating.

[Review method, source register and all 80 decisions](External-Definitions).

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/ontology/riskium-model.json)


Reader **0.4.8** · documentary review **0.1.0** · [Source dossier](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/documentation/0.4.8/concepts/RKM-C034.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C034.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
