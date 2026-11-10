# Risk Control

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C045`; **source title:** `RiskControl`; **layer:** `OPTIONAL_PHENOMENON_BOUNDARY`; **native representation:** `Note`.

**Subdomain:** [D06 · Risk Treatment](Subdomains#d06)

## Authored source definition

A contextual measure intended to maintain or modify risk. A policy, device, practice or activity may serve as its bearer. Implementation and observed effectiveness are separate claims; one cross-category stereotype is not asserted.

## Identity and source typing

- OntoUML stereotype: `not assigned`; abstract: `false`.
- Identity supplier: No identity supplier is assigned in this source record.
- Identity basis: Bearer-specific; no uniform identity principle over objects, events, situations and aspects.
- Typing rationale: Broad domain notion retained in the catalog and optional external bridge; no uniform native OntoUML class asserted.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| R-66 | incoming `implementsControl` | [Treatment Activity](RKM-C044) | 0..* | 0..* | OPTIONAL_EXTERNAL_BRIDGE |
| R-67 | outgoing `controlAddressing` | [Risk Case](RKM-X01) | 0..* | 0..* | OPTIONAL_EXTERNAL_BRIDGE |
| RX-020 | incoming `resolvesToControl` | [Control Reference](RKM-X05) | 0..* | 0..1 | OPTIONAL_EXTERNAL_BRIDGE |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: None recorded.<br>
Direct subtypes: None recorded.

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/plans/v0.3.9.md) separately report the current bounded structural and engine checks. Neither the source label nor this generated page supplies independent semantic acceptance, a sourced external definition or standards equivalence. Term-level external alignment is not inferred here.

This is an optional catalog boundary represented as a native Note; its displayed source stereotype does not make it an exported typed-core class.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/RKM-C045.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C045.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
