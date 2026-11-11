<!-- BEGIN CURATION BODY -->
# Information Artifact

Scientific source **0.3.2** · documentary review **0.2.0** · reader **0.4.10**. Published source package **v0.3.10**; channel verification is recorded separately. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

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

## Current documentary comparisons

**Disposition:** `RELATED` · reviewed 2026-11-10.

Retain the documentary comparison. Riskium adds continuity across descriptions and issued versions; the revised typing rationale separates documentary institution from RiskCase approval. No universal admission rule follows.

### prov:Entity

**Selected source meaning (paraphrase):** A thing considered through fixed aspects, including conceptual or imaginary things.

**Source and locator:** [PROV-O: The PROV Ontology](https://www.w3.org/TR/2013/REC-prov-o-20130430/), W3C Recommendation, 30 April 2013; [§4.1, Entity](https://www.w3.org/TR/2013/REC-prov-o-20130430/#Entity). Inspected 2026-11-10.

**Inspected scope:** Selected Entity, Person, Organization, Revision, Role, Usage and qualifiedUsage passages only; no import or PROV conformance asserted.

**Authored illustration, not an executed test:** One managed risk policy survives replacement of its file and issue of a new version.

**Interpretation counterexample:** A copied file path or storage row alone does not establish a second artifact identity.

**Review role:** Assistant-supported inspection of selected primary-source passages and the current authored model; no independent human rating.

[Original decision and evidence route](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/evaluation/releases/v0.3.9/followups/issue85-changed-review/review.json) · [Current review component](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/references/concept-definitions/0.2.0/review.json) · [All 82 dispositions](External-Definitions).

Formal alignment remains **unassessed**; no OWL/SKOS equivalence, imported source restriction or independent semantic rating is generated.

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/plans/v0.3.9.md) separately report the current bounded structural and engine checks. The source status and documentary comparisons do not supply independent semantic acceptance or formal standards equivalence. Domain comparisons and modeling foundations are distinguished below.

[Selected integration interpretation](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/evaluation/manuscript-review/v7.2.3/issue93-integration/definitions/RKM-C014.md) preserves the separate candidate design decision.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

[Current documentary review](External-Definitions) · [Curation and version status](Curation-Status)
<!-- END CURATION BODY -->

---

Package v0.3.10 · model 0.3.2 · documentary review 0.2.0 · reader 0.4.10 · [Frozen source](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/RKM-C014.md) · [Pages](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C014.html) · [Wiki Home](Home) · [Repository](https://github.com/ArazSaieArasi3/riskium)
