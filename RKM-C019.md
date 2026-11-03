# Classification Term

**Source ID:** `RKM-C019` · **Subdomain:** [D03 · Risk Classification](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A managed vocabulary item expressing a controlled classification value within an identified scheme. Scheme membership and version context constrain its interpretation. This is a managed vocabulary resource with scheme-qualified identity, not a bare string.

## Identity and modeling

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-04` | incoming `selectsTerm` | [Classification Assertion](RKM-C020) | 0..* → 1 |
| `R-05` | outgoing `belongsToScheme` | [Classification Scheme](RKM-C018) | 0..* → 1 |
| `R-06` | outgoing `hasBroaderTerm` | [Classification Term](RKM-C019) | 0..* → 0..* |
| `R-06` | incoming `hasBroaderTerm` | [Classification Term](RKM-C019) | 0..* → 0..* |

Generalizes: [Vocabulary Concept](RKM-C017).  
Specialized by: [Nature Term](RKM-C006), [Intake Channel Term](RKM-C027), [Description Role Term](RKM-C028), [Consequence Slot Term](RKM-C029), [Epistemic Status Term](RKM-C040), [Treatment Strategy Term](RKM-C042), [Plan Role Term](RKM-C046), [Responsibility Role Term](RKM-C059), [Analysis State Term](RKM-C060), [Workflow State Term](RKM-C061).

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C019.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
