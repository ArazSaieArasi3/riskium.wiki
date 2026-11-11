<!-- BEGIN CURATION BODY -->
# Entry Revision

Scientific source **0.3.2** · documentary review **0.2.0** · reader **0.4.10**. Published source package **v0.3.10**; channel verification is recorded separately. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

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

## Current documentary comparisons

**Disposition:** `CONTRAST` · reviewed 2026-11-10.

Retain the object/derivation distinction. Riskium EntryRevision is a version object with effective links; a qualified revision describes derivation rather than being that version or its creation activity.

Do not substitute a derivation qualification for an entry-version individual.

### prov:Entity

**Selected source meaning (paraphrase):** A thing considered through fixed aspects, including conceptual or imaginary things.

**Source and locator:** [PROV-O: The PROV Ontology](https://www.w3.org/TR/2013/REC-prov-o-20130430/), W3C Recommendation, 30 April 2013; [§4.1, Entity](https://www.w3.org/TR/2013/REC-prov-o-20130430/#Entity). Inspected 2026-11-10.

**Inspected scope:** Terms listed below only; no PROV conformance or import asserted.

### prov:Revision

**Selected source meaning (paraphrase):** A qualified derivation whose result revises an original while retaining substantial content.

**Source and locator:** [PROV-O: The PROV Ontology](https://www.w3.org/TR/2013/REC-prov-o-20130430/), W3C Recommendation, 30 April 2013; [§4.3, Revision](https://www.w3.org/TR/2013/REC-prov-o-20130430/#Revision). Inspected 2026-11-10.

**Inspected scope:** Terms listed below only; no PROV conformance or import asserted.

**Review role:** Assistant-supported reinspection of selected primary passages and unchanged authored/local structural context; not an independent expert judgment.

[Original decision and evidence route](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/evaluation/releases/v0.3.9/followups/issue85-reuse-review/review.json) · [Current review component](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/references/concept-definitions/0.2.0/review.json) · [All 82 dispositions](External-Definitions).

Formal alignment remains **unassessed**; no OWL/SKOS equivalence, imported source restriction or independent semantic rating is generated.

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/plans/v0.3.9.md) separately report the current bounded structural and engine checks. The source status and documentary comparisons do not supply independent semantic acceptance or formal standards equivalence. Domain comparisons and modeling foundations are distinguished below.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

[Current documentary review](External-Definitions) · [Curation and version status](Curation-Status)
<!-- END CURATION BODY -->

---

Package v0.3.10 · model 0.3.2 · documentary review 0.2.0 · reader 0.4.10 · [Frozen source](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/RKM-C023.md) · [Pages](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C023.html) · [Wiki Home](Home) · [Repository](https://github.com/ArazSaieArasi3/riskium)
