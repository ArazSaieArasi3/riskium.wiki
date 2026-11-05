# Risk Context Specification

**Source ID:** `RKM-C002` · **Subdomain:** [D01 · Risk Phenomena](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A versioned information specification of analysis boundaries, circumstances, time horizon and objective references under which risk statements and results are interpreted.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-35` | incoming `analyzedInContext` | [Risk Case](RKM-X01) | 0..* → 0..* |
| `R-43` | incoming `natureInContext` | [Risk Nature Assertion](RKM-C005) | 0..* → 0..1 |
| `R-45` | incoming `assessmentContext` | [Assessment Information](RKM-C032) | 0..* → 0..1 |
| `RK2-001` | outgoing `refersToCondition` | [Predisposing Condition](RKM-C008) | 0..* → 0..* |
| `RK2-002` | outgoing `refersToVulnerability` | [Vulnerability](RKM-C011) | 0..* → 0..* |
| `RK2-003` | outgoing `refersToExposure` | [Exposure](RKM-C012) | 0..* → 0..* |
| `RK2-009` | incoming `descriptionContext` | [Risk Description](RKM-C024) | 0..* → 0..1 |
| `RK2-010` | incoming `scenarioContext` | [Risk Scenario Specification](RKM-C003) | 0..* → 0..* |
| `RK2-011` | outgoing `referencesObjective` | [Objective Reference](RKM-X02) | 0..* → 0..* |
| `RK2-012` | incoming `uncertaintyContext` | [Uncertainty Statement](RKM-X03) | 0..* → 0..1 |
| `RK2-023` | incoming `appetiteContext` | [Risk Appetite Statement](RKM-C073) | 0..* → 1..* |
| `RK2-024` | incoming `toleranceContext` | [Risk Tolerance Statement](RKM-C074) | 0..* → 1..* |
| `RK2-026` | incoming `observationContext` | [Observation Result](RKM-C068) | 0..* → 0..1 |
| `RK3-003` | incoming `sourceReferenceContext` | [Risk Source Reference](RKM-X06) | 0..* → 0..1 |
| `RX-001` | incoming `hasContext` | [Risk Case](RKM-X01) | 0..* → 1..* |
| `RX-017` | incoming `criteriaForContext` | [Risk Criteria](RKM-C072) | 0..* → 1..* |

Generalizes: [Information Artifact](RKM-C014).  
Specialized by: none recorded.

## External definition and alignment status

**Documentary disposition:** `RELATED` · reviewed 2026-11-05.

**Authored comparison:** Riskium adds boundaries, horizon and objective references to a versioned information specification; PROV Entity supplies no such context schema.

### prov:Entity

**External source definition (paraphrase):** A thing considered through fixed aspects, including conceptual or imaginary things.

**Source:** PROV-O: The PROV Ontology. W3C Recommendation, 30 April 2013. [§4.1, Entity](https://www.w3.org/TR/2013/REC-prov-o-20130430/#Entity). Accessed 2026-11-05.

**Inspected scope:** Terms listed below only; no PROV conformance or import asserted.

Formal equivalence and subsumption remain **unassessed**. This documentary comparison asserts no OWL or SKOS alignment axiom and records no independent semantic rating.

[Review method, source register and all 80 decisions](External-Definitions).

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/ontology/riskium-model.json)


Reader **0.4.8** · documentary review **0.1.0** · [Source dossier](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/documentation/0.4.8/concepts/RKM-C002.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C002.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
