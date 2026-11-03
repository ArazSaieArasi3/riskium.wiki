# Agent

**Source ID:** `RKM-C047` · **Subdomain:** [D07 · Risk Responsibility](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

An entity capable of performing or being accountable for relevant actions, including persons and organizations within the declared profile.

## Identity and modeling

- OntoUML stereotype: `category`; abstract: `true`.
- Identity supplier: `None`.
- Identity basis: No new identity principle; Person and Organization supply different identities.
- Typing rationale: Rigid abstract non-sortal over the external actor kinds.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-51` | incoming `assessmentPerformer` | [Assessment Activity](RKM-C031) | 0..* → 0..* |
| `R-53` | incoming `resolvesToAgent` | [Actor Reference](RKM-C050) | 0..* → 0..1 |
| `R-65` | incoming `treatmentPerformer` | [Treatment Activity](RKM-C044) | 0..* → 0..* |
| `R-70` | incoming `refersToAgent` | [Evidence Reference](RKM-C065) | 0..* → 0..* |

Generalizes: none recorded.  
Specialized by: [Person](RKM-C048), [Organization](RKM-C049), [Responsible Agent Role](RKM-C053), [Authorizing Agent Role](RKM-C054).

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C047.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
