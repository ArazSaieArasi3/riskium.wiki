# Evidence Use Relator

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C075`; **source title:** `EvidenceUseRelator`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D09 · Risk Evidence](Subdomains#d09)

## Authored source definition

A context-qualified evidential-use relationship connecting a qualified reference and a distinct information artifact used as support, challenge or context in an analysis. Its grounding concerns that use, not the truth of the referenced claim.

## Identity and source typing

- OntoUML stereotype: `relator`; abstract: `false`.
- Identity supplier: [Evidence Use Relator](RKM-C075)
- Identity basis: One grounded use episode qualified by its reference, evidence artifact, analysis context and evidential purpose; different descriptions of that same use do not supply new identities.
- Typing rationale: Relator candidate: a grounded evidential-use relationship, with two distinct mediated documentary participants. The information describing a proposed use is not automatically an instance of this relator.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| RE-001 | outgoing `mediatesEvidenceItem` | [Evidence Item](RKM-C066) | 1..* | 1 | FORMAL_CORE |
| RE-002 | outgoing `mediatesEvidenceReference` | [Evidence Reference Role](RKM-C076) | 1..* | 1 | FORMAL_CORE |
| RE-003 | outgoing `groundedInUseRecord` | [Information Artifact](RKM-C014) | 0..* | 1 | FORMAL_CORE |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: None recorded.<br>
Direct subtypes: None recorded.

## Evidence and alignment boundary

**Authored source status:** ISOLATED_CANDIDATE; scoped source, OWL and explicit-data tests recorded separately

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/plans/v0.3.9.md) separately report the current bounded structural and engine checks. Neither the source label nor this generated page supplies independent semantic acceptance, a sourced external definition or standards equivalence. Term-level external alignment is not inferred here.

[Selected integration interpretation](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/evaluation/manuscript-review/v7.2.3/issue93-integration/definitions/RKM-C075.md) preserves the separate candidate design decision.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/RKM-C075.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C075.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
