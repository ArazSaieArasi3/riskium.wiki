# Artifact Version

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C015`; **source title:** `ArtifactVersion`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D02 · Risk Information](Subdomains#d02)

## Authored source definition

An identifiable issued documentary version of a managed information artifact. Its issued semantic content and effective dependency versions are immutable; revisions receive distinct version identities.

## Identity and source typing

- OntoUML stereotype: `kind`; abstract: `false`.
- Identity supplier: [Artifact Version](RKM-C015)
- Identity basis: Provides an explicitly governed individuation principle within the declared profile; surrogate keys are identifiers of that policy, not independent ontological proof.
- Typing rationale: Proposed identity-supplying kind for a distinct artifact version. Version identity and issuance are separate from RiskCase identity and operational admission.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| RX-006 | outgoing `versionOf` | [Information Artifact](RKM-C014) | 0..* | 1 | FORMAL_CORE |
| RX-007 | outgoing `expressesContent` | [Information Content](RKM-C016) | 0..* | 1..* | FORMAL_CORE |
| RX-013 | incoming `usesCriteriaVersion` | [Risk Evaluation Outcome](RKM-X04) | 0..* | 1 | FORMAL_CORE |
| RX-014 | incoming `usesContextVersion` | [Assessment Information](RKM-C032) | 0..* | 1 | FORMAL_CORE |
| RX-015 | incoming `usesMethodVersion` | [Assessment Information](RKM-C032) | 0..* | 0..1 | FORMAL_CORE |
| RX-016 | incoming `usesScaleVersion` | [Dimension Assessment Result](RKM-C034) | 0..* | 0..1 | FORMAL_CORE |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: None recorded.<br>
Direct subtypes: [Entry Revision](RKM-C023), [Workflow Scheme Version](RKM-C063)

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/plans/v0.3.9.md) separately report the current bounded structural and engine checks. Neither the source label nor this generated page supplies independent semantic acceptance, a sourced external definition or standards equivalence. Term-level external alignment is not inferred here.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/RKM-C015.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C015.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
