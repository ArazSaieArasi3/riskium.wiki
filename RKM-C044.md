# Treatment Activity

**Source ID:** `RKM-C044` · **Subdomain:** [D06 · Risk Treatment](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

An actual performance of actions intended to modify or otherwise respond to risk, distinct from the plan describing them.

## Identity and modeling

- OntoUML stereotype: `event`; abstract: `false`.
- Identity supplier: `None`.
- Identity basis: An actual happening individuated by supported temporal extent, participants and occurrence boundaries.
- Typing rationale: Event interpretation; a description, plan or possibility is not an event instance.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-64` | outgoing `executesPlan` | [Plan Specification](RKM-C043) | 0..* → 0..* |
| `R-65` | outgoing `treatmentPerformer` | [Agent](RKM-C047) | 0..* → 0..* |
| `R-66` | outgoing `implementsControl` | [Risk Control](RKM-C045) | 0..* → 0..* |
| `R-72` | incoming `refersToTreatmentActivity` | [Evidence Reference](RKM-C065) | 0..* → 0..* |

Generalizes: none recorded.  
Specialized by: none recorded.

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C044.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
