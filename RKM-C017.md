<!-- BEGIN CURATION BODY -->
# Vocabulary Concept

Scientific source **0.3.2** · documentary review **0.2.0** · reader **0.4.10**. Published source package **v0.3.10**; channel verification is recorded separately. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C017`; **source title:** `VocabularyConcept`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D03 · Risk Classification](Subdomains#d03)

## Authored source definition

A managed terminological information artifact that identifies a vocabulary meaning independently of its labels. It is a vocabulary resource, not automatically a domain universal or the real-world entity denoted.

## Identity and source typing

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014)
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| — | No direct catalog association recorded. | — | — | — | — |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: [Information Artifact](RKM-C014)<br>
Direct subtypes: [Classification Term](RKM-C019), [Assessment Scale Level](RKM-C038), [Assessment Dimension](RKM-C039)

## Current documentary comparisons

**Disposition:** `RELATED` · reviewed 2026-11-10.

Retain vocabulary-concept and lexical-label context. A Riskium vocabulary resource is not automatically its referent or an OWL domain universal; the source also permits dual typing, so no global disjointness is inferred.

G2-052 preserves documentary identity and the explicit GS-RKM-C017 policy does not make its listed subtypes exhaustive. Excluding the blanket artifact set leaves these subtype edges intact.

### skos:Concept

**Selected source meaning (paraphrase):** A knowledge-organization notion; using it does not automatically identify an OWL class.

**Source and locator:** [SKOS Simple Knowledge Organization System Reference](https://www.w3.org/TR/2009/REC-skos-reference-20090818/), W3C Recommendation, 18 August 2009; [§3, especially §§3.1 and 3.5.1](https://www.w3.org/TR/2009/REC-skos-reference-20090818/#concepts). Inspected 2026-11-10.

**Inspected scope:** Concept, scheme and lexical-label distinctions; no SKOS mapping triples asserted.

### Lexical labels

**Selected source meaning (paraphrase):** A natural-language string associated with a resource, distinct from the resource.

**Source and locator:** [SKOS Simple Knowledge Organization System Reference](https://www.w3.org/TR/2009/REC-skos-reference-20090818/), W3C Recommendation, 18 August 2009; [§5.1](https://www.w3.org/TR/2009/REC-skos-reference-20090818/#labels). Inspected 2026-11-10.

**Inspected scope:** Concept, scheme and lexical-label distinctions; no SKOS mapping triples asserted.

**Review role:** Assistant-supported selected primary-passage comparison plus explicit source ancestry, changed-neighbor and set-policy review; no independent expert rating.

[Original decision and evidence route](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/evaluation/releases/v0.3.9/followups/issue85-structural-review/batch-01/review.json) · [Current review component](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/references/concept-definitions/0.2.0/review.json) · [All 82 dispositions](External-Definitions).

Formal alignment remains **unassessed**; no OWL/SKOS equivalence, imported source restriction or independent semantic rating is generated.

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/plans/v0.3.9.md) separately report the current bounded structural and engine checks. The source status and documentary comparisons do not supply independent semantic acceptance or formal standards equivalence. Domain comparisons and modeling foundations are distinguished below.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

[Current documentary review](External-Definitions) · [Curation and version status](Curation-Status)
<!-- END CURATION BODY -->

---

Package v0.3.10 · model 0.3.2 · documentary review 0.2.0 · reader 0.4.10 · [Frozen source](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/RKM-C017.md) · [Pages](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C017.html) · [Wiki Home](Home) · [Repository](https://github.com/ArazSaieArasi3/riskium)
