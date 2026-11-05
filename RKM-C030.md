# Risk Register

**Source ID:** `RKM-C030` · **Subdomain:** [D04 · Risk Registration](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A managed informational register that organizes risk-entry records for a stated organizational scope and purpose. Its documentary identity does not make it an OntoUML collective or physical aggregate.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `RX-008` | incoming `memberOfRegister` | [Risk Register Entry](RKM-C022) | 0..* → 1 |

Generalizes: [Information Artifact](RKM-C014).  
Specialized by: none recorded.

## External definition and alignment status

**Documentary disposition:** `RELATED` · reviewed 2026-11-05.

**Authored comparison:** Membership organization is a useful information-level analogy; prov:Collection does not turn a register into an OntoUML collective or impose register governance.

### prov:Collection

**External source definition (paraphrase):** An entity structuring constituent entities as members.

**Source:** PROV-O: The PROV Ontology. W3C Recommendation, 30 April 2013. [§4.2, Collection](https://www.w3.org/TR/2013/REC-prov-o-20130430/#Collection). Accessed 2026-11-05.

**Inspected scope:** Terms listed below only; no PROV conformance or import asserted.

Formal equivalence and subsumption remain **unassessed**. This documentary comparison asserts no OWL or SKOS alignment axiom and records no independent semantic rating.

[Review method, source register and all 80 decisions](External-Definitions).

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/ontology/riskium-model.json)


Reader **0.4.8** · documentary review **0.1.0** · [Source dossier](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/documentation/0.4.8/concepts/RKM-C030.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C030.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
