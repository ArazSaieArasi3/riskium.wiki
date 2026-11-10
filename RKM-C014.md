# Information Artifact

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C014`; **source title:** `InformationArtifact`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D02 · Risk Information](Subdomains#d02)

## Authored source definition

A managed documentary object with an instituted identity that persists across its descriptions and issued versions. Artifact identity is distinct from a file path, a storage row and semantic content.

## Identity and source typing

- OntoUML stereotype: `kind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014)
- Identity basis: Provides an explicitly governed individuation principle within the declared profile; surrogate keys are identifiers of that policy, not independent ontological proof.
- Typing rationale: Proposed identity-supplying documentary kind. Artifact identity persists across descriptions and versions; institution of documentary identity does not impose register approval on a RiskCase.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| R-68 | incoming `supportsRecordedArtifact` | [Evidence Reference](RKM-C065) | 0..* | 1..* | FORMAL_CORE |
| RE-003 | incoming `groundedInUseRecord` | [Evidence Use Relator](RKM-C075) | 0..* | 1 | FORMAL_CORE |
| RX-006 | incoming `versionOf` | [Artifact Version](RKM-C015) | 0..* | 1 | FORMAL_CORE |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: None recorded.<br>
Direct subtypes: [Risk Register Entry](RKM-C022), [Risk Description](RKM-C024), [Classification Assertion](RKM-C020), [Identification Information](RKM-C026), [Actor Reference](RKM-C050), [Responsibility Assignment Information](RKM-C051), [Risk Nature Assertion](RKM-C005), [Assessment Information](RKM-C032), [Assessment Basis](RKM-C033), [Dimension Assessment Result](RKM-C034), [Assessment Method Specification](RKM-C035), [Assessment Scale](RKM-C036), [Risk Score Result](RKM-C037), [Treatment Decision Information](RKM-C041), [Plan Specification](RKM-C043), [Consequence Statement](RKM-C025), [Record State Assertion](RKM-C062), [Evidence Reference](RKM-C065), [Risk Pattern Specification](RKM-C001), [Risk Context Specification](RKM-C002), [Risk Scenario Specification](RKM-C003), [Classification Scheme](RKM-C018), [Risk Register](RKM-C030), [Evidence Item](RKM-C066), [Observation Result](RKM-C068), [Indicator](RKM-C069), [Threshold](RKM-C070), [Signal](RKM-C071), [Risk Criteria](RKM-C072), [Risk Appetite Statement](RKM-C073), [Risk Tolerance Statement](RKM-C074), [Objective Reference](RKM-X02), [Uncertainty Statement](RKM-X03), [Risk Evaluation Outcome](RKM-X04), [Control Reference](RKM-X05), [Vocabulary Concept](RKM-C017), [Tag](RKM-C021), [Risk Source Reference](RKM-X06)

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/plans/v0.3.9.md) separately report the current bounded structural and engine checks. Neither the source label nor this generated page supplies independent semantic acceptance, a sourced external definition or standards equivalence. Term-level external alignment is not inferred here.

[Selected integration interpretation](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/evaluation/manuscript-review/v7.2.3/issue93-integration/definitions/RKM-C014.md) preserves the separate candidate design decision.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/RKM-C014.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C014.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
