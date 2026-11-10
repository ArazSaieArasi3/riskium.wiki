# Assessment Information

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C032`; **source title:** `AssessmentInformation`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D05 · Risk Assessment](Subdomains#d05)

## Authored source definition

A managed information artifact documenting an assessment and its scope, basis, methods, time context, participants and results. It is distinct from performing that assessment.

## Identity and source typing

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014)
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| R-11 | outgoing `assesses` | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-12 | outgoing `hasBasis` | [Assessment Basis](RKM-C033) | 0..* | 1 | FORMAL_CORE |
| R-13 | outgoing `hasDimensionResult` | [Dimension Assessment Result](RKM-C034) | 1 | 0..* | FORMAL_CORE |
| R-17 | outgoing `hasScoreResult` | [Risk Score Result](RKM-C037) | 1 | 0..* | FORMAL_CORE |
| R-26 | incoming `producesAssessmentInformation` | [Assessment Activity](RKM-C031) | 0..* | 0..* | FORMAL_CORE |
| R-28 | incoming `documentsAssessment` | [Entry Revision](RKM-C023) | 1..* | 0..* | FORMAL_CORE |
| R-45 | outgoing `assessmentContext` | [Risk Context Specification](RKM-C002) | 0..* | 0..1 | FORMAL_CORE |
| R-46 | outgoing `usesMethod` | [Assessment Method Specification](RKM-C035) | 0..* | 0..1 | FORMAL_CORE |
| R-47 | outgoing `epistemicStatus` | [Epistemic Status Term](RKM-C040) | 0..* | 0..1 | FORMAL_CORE |
| RK2-013 | outgoing `recordsUncertainty` | [Uncertainty Statement](RKM-X03) | 0..* | 0..* | FORMAL_CORE |
| RK2-015 | incoming `recordsRemainingRiskAssessment` | [Treatment Decision Information](RKM-C041) | 0..* | 0..* | FORMAL_CORE |
| RX-012 | incoming `usesAssessment` | [Risk Evaluation Outcome](RKM-X04) | 0..* | 1..* | FORMAL_CORE |
| RX-014 | outgoing `usesContextVersion` | [Artifact Version](RKM-C015) | 0..* | 1 | FORMAL_CORE |
| RX-015 | outgoing `usesMethodVersion` | [Artifact Version](RKM-C015) | 0..* | 0..1 | FORMAL_CORE |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: [Information Artifact](RKM-C014)<br>
Direct subtypes: None recorded.

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/plans/v0.3.9.md) separately report the current bounded structural and engine checks. Neither the source label nor this generated page supplies independent semantic acceptance, a sourced external definition or standards equivalence. Term-level external alignment is not inferred here.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/RKM-C032.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C032.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
