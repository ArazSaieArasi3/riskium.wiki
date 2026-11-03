# Responsibility Relator

**Source ID:** `RKM-C052` · **Subdomain:** [D07 · Risk Responsibility](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A temporally qualified responsibility relationship connecting its participants, responsibility scope and grounding assignment.

## Identity and modeling

- OntoUML stereotype: `relator`; abstract: `false`.
- Identity supplier: [Responsibility Relator](RKM-C052).
- Identity basis: A grounded responsibility relationship with at least two distinct mediated individuals.
- Typing rationale: Relator proposal. Same actor at both named role ends is insufficient to establish two distinct participants; retain only assignment information until grounding is resolved.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-55` | incoming `documentsActualMandate` | [Responsibility Assignment Information](RKM-C051) | 0..* → 0..1 |
| `R-56` | outgoing `mediatesBearer` | [Responsible Agent Role](RKM-C053) | 1..* → 1 |
| `R-57` | outgoing `mediatesAuthority` | [Authorizing Agent Role](RKM-C054) | 1..* → 1 |
| `R-58` | outgoing `mandateAbout` | [Risk Case](RKM-X01) | 0..* → 1..* |
| `R-59` | outgoing `mandateRole` | [Responsibility Role Term](RKM-C059) | 0..* → 1 |

Generalizes: none recorded.  
Specialized by: none recorded.

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C052.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
