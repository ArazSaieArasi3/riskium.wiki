# Entry Revision

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C023`; **source title:** `EntryRevision`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D04 · Risk Registration](Subdomains#d04)

## Authored source definition

An identifiable version of a register entry, preserving the content and qualified links effective at its issue.

## Identity and source typing

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Artifact Version](RKM-C015)
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| R-02 | outgoing `hasDescription` | [Risk Description](RKM-C024) | 1 | 0..* | FORMAL_CORE |
| R-23 | outgoing `hasStateAssertion` | [Record State Assertion](RKM-C062) | 1 | 0..* | FORMAL_CORE |
| R-24 | outgoing `hasTag` | [Tag](RKM-C021) | 0..* | 0..* | FORMAL_CORE |
| R-28 | outgoing `documentsAssessment` | [Assessment Information](RKM-C032) | 1..* | 0..* | FORMAL_CORE |
| R-29 | outgoing `documentsClassification` | [Classification Assertion](RKM-C020) | 1..* | 0..* | FORMAL_CORE |
| R-30 | outgoing `documentsAssignment` | [Responsibility Assignment Information](RKM-C051) | 1..* | 0..* | FORMAL_CORE |
| R-33 | outgoing `revisionOf` | [Risk Register Entry](RKM-C022) | 0..* | 1 | FORMAL_CORE |
| R-34 | incoming `previousRevision` | [Entry Revision](RKM-C023) | 0..* | 0..1 | FORMAL_CORE |
| R-34 | outgoing `previousRevision` | [Entry Revision](RKM-C023) | 0..* | 0..1 | FORMAL_CORE |
| R-38 | outgoing `recordsConsequence` | [Consequence Statement](RKM-C025) | 1 | 0..* | FORMAL_CORE |
| R-44 | outgoing `recordsNature` | [Risk Nature Assertion](RKM-C005) | 1..* | 0..* | FORMAL_CORE |
| R-52 | outgoing `recordsIdentification` | [Identification Information](RKM-C026) | 1..* | 0..* | FORMAL_CORE |
| R-60 | outgoing `recordsDecision` | [Treatment Decision Information](RKM-C041) | 1..* | 0..* | FORMAL_CORE |
| R-61 | outgoing `recordsPlan` | [Plan Specification](RKM-C043) | 1..* | 0..* | FORMAL_CORE |
| RK2-016 | outgoing `recordsControlReference` | [Control Reference](RKM-X05) | 0..* | 0..* | FORMAL_CORE |
| RK2-017 | outgoing `recordsObservation` | [Observation Result](RKM-C068) | 0..* | 0..* | FORMAL_CORE |
| RX-031 | incoming `assignmentForRevision` | [Workflow Assignment](RKM-C064) | 0..* | 1 | FORMAL_CORE |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: [Artifact Version](RKM-C015)<br>
Direct subtypes: None recorded.

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/plans/v0.3.9.md) separately report the current bounded structural and engine checks. Neither the source label nor this generated page supplies independent semantic acceptance, a sourced external definition or standards equivalence. Term-level external alignment is not inferred here.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/RKM-C023.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C023.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
