# Actor Reference

**Source ID:** `RKM-C050` · **Subdomain:** [D07 · Risk Responsibility](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A source-level identifier or description referring to an actor whose identity may be unresolved.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-08` | incoming `hasParticipantReference` | [Identification Information](RKM-C026) | 0..* → 0..* |
| `R-10` | incoming `hasBearerReference` | [Responsibility Assignment Information](RKM-C051) | 0..* → 1 |
| `R-53` | outgoing `resolvesToAgent` | [Agent](RKM-C047) | 0..* → 0..1 |
| `RK2-025` | incoming `authorizerReference` | [Responsibility Assignment Information](RKM-C051) | 0..* → 0..* |

Generalizes: [Information Artifact](RKM-C014).  
Specialized by: none recorded.

## External definition and alignment status

**Documentary disposition:** `CONTRAST` · reviewed 2026-11-05.

**Authored comparison:** A source identifier or description is documentary information; it does not establish an actual agent or resolve the referred identity.

### prov:Entity

**External source definition (paraphrase):** A thing considered through fixed aspects, including conceptual or imaginary things.

**Source:** PROV-O: The PROV Ontology. W3C Recommendation, 30 April 2013. [§4.1, Entity](https://www.w3.org/TR/2013/REC-prov-o-20130430/#Entity). Accessed 2026-11-05.

**Inspected scope:** Terms listed below only; no PROV conformance or import asserted.

### prov:Agent

**External source definition (paraphrase):** Something bearing responsibility for an activity, entity or another agent’s activity.

**Source:** PROV-O: The PROV Ontology. W3C Recommendation, 30 April 2013. [§4.1, Agent](https://www.w3.org/TR/2013/REC-prov-o-20130430/#Agent). Accessed 2026-11-05.

**Inspected scope:** Terms listed below only; no PROV conformance or import asserted.

Formal equivalence and subsumption remain **unassessed**. This documentary comparison asserts no OWL or SKOS alignment axiom and records no independent semantic rating.

[Review method, source register and all 80 decisions](External-Definitions).

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/ontology/riskium-model.json)


Reader **0.4.8** · documentary review **0.1.0** · [Source dossier](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/documentation/0.4.8/concepts/RKM-C050.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C050.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
