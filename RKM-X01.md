# Risk Case

**Source ID:** `RKM-X01` · **Subdomain:** [D01 · Risk Phenomena](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

An instituted, identifiable subject of enterprise-risk analysis and tracking. It persists across its descriptions, reassessments, responsibilities and administrative record states under a governed identity policy. It is neither its register entry nor a scenario specification nor an actual occurrence.

## Identity and modeling

- OntoUML stereotype: `kind`; abstract: `false`.
- Identity supplier: [Risk Case](RKM-X01).
- Identity basis: Stable case identifier in a governed namespace. Text similarity never automatically merges cases. Change of objective or context triggers a documented identity review; split/merge decisions preserve original identifiers and evidence.
- Typing rationale: Proposed identity-supplying sortal; external Person/Organization and instituted case identities require their owning-domain commitments.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-01` | incoming `recordsAbout` | [Risk Register Entry](RKM-C022) | 0..* → 1 |
| `R-03` | incoming `classifies` | [Classification Assertion](RKM-C020) | 0..* → 1 |
| `R-07` | incoming `identifiedRisk` | [Identification Information](RKM-C026) | 0..* → 1 |
| `R-09` | incoming `assignmentAbout` | [Responsibility Assignment Information](RKM-C051) | 0..* → 1 |
| `R-11` | incoming `assesses` | [Assessment Information](RKM-C032) | 0..* → 1 |
| `R-19` | incoming `decisionAbout` | [Treatment Decision Information](RKM-C041) | 0..* → 1 |
| `R-21` | incoming `planAbout` | [Plan Specification](RKM-C043) | 0..* → 1..* |
| `R-22` | incoming `statementAbout` | [Consequence Statement](RKM-C025) | 0..* → 1 |
| `R-35` | outgoing `analyzedInContext` | [Risk Context Specification](RKM-C002) | 0..* → 0..* |
| `R-36` | incoming `scenarioAbout` | [Risk Scenario Specification](RKM-C003) | 0..* → 1..* |
| `R-41` | incoming `natureOf` | [Risk Nature Assertion](RKM-C005) | 0..* → 1 |
| `R-58` | incoming `mandateAbout` | [Responsibility Relator](RKM-C052) | 0..* → 1..* |
| `R-67` | incoming `controlAddressing` | [Risk Control](RKM-C045) | 0..* → 0..* |
| `RK2-004` | outgoing `hasEstablishedState` | [Risk State](RKM-C013) | 0..* → 0..* |
| `RK2-007` | incoming `describesCase` | [Risk Description](RKM-C024) | 0..* → 0..* |
| `RK3-001` | outgoing `hasSourceReference` | [Risk Source Reference](RKM-X06) | 0..* → 0..* |
| `RX-001` | outgoing `hasContext` | [Risk Context Specification](RKM-C002) | 0..* → 1..* |
| `RX-002` | outgoing `appliesPattern` | [Risk Pattern Specification](RKM-C001) | 0..* → 0..* |
| `RX-003` | outgoing `concernsObjective` | [Objective Reference](RKM-X02) | 0..* → 1..* |
| `RX-004` | incoming `uncertaintyAbout` | [Uncertainty Statement](RKM-X03) | 0..* → 1 |
| `RX-005` | outgoing `hasSource` | [Risk Source](RKM-C007) | 0..* → 0..* |
| `RX-011` | incoming `evaluatesCase` | [Risk Evaluation Outcome](RKM-X04) | 0..* → 1 |
| `RX-024` | incoming `observesCase` | [Observation Result](RKM-C068) | 0..* → 1 |
| `RX-028` | incoming `promptsReviewOf` | [Signal](RKM-C071) | 0..* → 0..* |

Generalizes: none recorded.  
Specialized by: none recorded.

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-X01.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
