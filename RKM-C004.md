# Risk Occurrence

**Source ID:** `RKM-C004` · **Subdomain:** [D01 · Risk Phenomena](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

An actual occurrence or change relevant to a risk scenario; a scenario or report alone does not establish that it happened.

## Identity and modeling

- OntoUML stereotype: `event`; abstract: `false`.
- Identity supplier: `None`.
- Identity basis: An actual happening individuated by supported temporal extent, participants and occurrence boundaries.
- Typing rationale: Event interpretation; a description, plan or possibility is not an event instance.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-25` | incoming `mayBeRealizedBy` | [Risk Scenario Specification](RKM-C003) | 0..* → 0..* |
| `R-69` | incoming `refersToOccurrence` | [Evidence Reference](RKM-C065) | 0..* → 0..* |
| `RK2-005` | outgoing `initiatedBy` | [Trigger](RKM-C009) | 0..* → 0..* |
| `RK2-006` | outgoing `hasEstablishedConsequence` | [Consequence](RKM-C010) | 0..* → 0..* |

Generalizes: none recorded.  
Specialized by: [Trigger](RKM-C009).

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C004.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
