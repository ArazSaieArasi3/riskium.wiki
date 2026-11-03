# Risk Description

**Source ID:** `RKM-C024` · **Subdomain:** [D04 · Risk Registration](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A descriptive information item about a risk case, pattern or scenario with an explicit description role and source.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-02` | incoming `hasDescription` | [Entry Revision](RKM-C023) | 1 → 0..* |
| `R-37` | outgoing `expressesScenario` | [Risk Scenario Specification](RKM-C003) | 0..* → 0..* |
| `R-39` | outgoing `descriptionRole` | [Description Role Term](RKM-C028) | 0..* → 1 |
| `RK2-007` | outgoing `describesCase` | [Risk Case](RKM-X01) | 0..* → 0..* |
| `RK2-008` | outgoing `describesPattern` | [Risk Pattern Specification](RKM-C001) | 0..* → 0..* |
| `RK2-009` | outgoing `descriptionContext` | [Risk Context Specification](RKM-C002) | 0..* → 0..1 |

Generalizes: [Information Artifact](RKM-C014).  
Specialized by: none recorded.

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C024.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
