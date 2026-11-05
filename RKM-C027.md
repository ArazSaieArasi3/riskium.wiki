# Intake Channel Term

**Source ID:** `RKM-C027` · **Subdomain:** [D04 · Risk Registration](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A controlled value naming how risk information entered the registration process; it is not a risk source. This is a managed vocabulary resource with scheme-qualified identity, not a bare string.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-27` | incoming `declaresIntakeChannel` | [Identification Information](RKM-C026) | 0..* → 0..* |

Generalizes: [Classification Term](RKM-C019).  
Specialized by: none recorded.

## External definition and alignment status

**Documentary disposition:** `RELATED` · reviewed 2026-11-05.

**Authored comparison:** An intake channel value is a local vocabulary notion, separate from a real-world contributor to risk; SKOS supplies no specific channel taxonomy.

### skos:Concept

**External source definition (paraphrase):** A knowledge-organization notion; using it does not automatically identify an OWL class.

**Source:** SKOS Simple Knowledge Organization System Reference. W3C Recommendation, 18 August 2009. [§3, especially §§3.1 and 3.5.1](https://www.w3.org/TR/2009/REC-skos-reference-20090818/#concepts). Accessed 2026-11-05.

**Inspected scope:** Concept, scheme and lexical-label distinctions; no SKOS mapping triples asserted.

Formal equivalence and subsumption remain **unassessed**. This documentary comparison asserts no OWL or SKOS alignment axiom and records no independent semantic rating.

[Review method, source register and all 80 decisions](External-Definitions).

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/ontology/riskium-model.json)


Reader **0.4.8** · documentary review **0.1.0** · [Source dossier](https://github.com/ArazSaieArasi3/riskium/blob/488db8a2336ffe963681e91144d7561e16bddded/documentation/0.4.8/concepts/RKM-C027.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C027.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
