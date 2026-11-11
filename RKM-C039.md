<!-- BEGIN CURATION BODY -->
# Assessment Dimension

Scientific source **0.3.2** · documentary review **0.2.0** · reader **0.4.10**. Published source package **v0.3.10**; channel verification is recorded separately. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C039`; **source title:** `AssessmentDimension`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D05 · Risk Assessment](Subdomains#d05)

## Authored source definition

A managed vocabulary resource specifying an assessment aspect, such as likelihood or consequence severity. The vocabulary item, the aspect denoted and its measured or judged value remain distinct.

## Identity and source typing

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014)
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| R-48 | incoming `dimension` | [Dimension Assessment Result](RKM-C034) | 0..* | 1 | FORMAL_CORE |
| RK2-018 | incoming `specifiesDimension` | [Assessment Method Specification](RKM-C035) | 0..* | 0..* | FORMAL_CORE |
| RK2-019 | incoming `scaleForDimension` | [Assessment Scale](RKM-C036) | 0..* | 1 | FORMAL_CORE |

The source-end multiplicity counts sources per target; the target-end multiplicity counts targets per source. Position describes the source record, not asserted navigability. Optional bridges are catalog information, not typed-core relations.

## Direct inheritance

Direct supertypes: [Vocabulary Concept](RKM-C017)<br>
Direct subtypes: None recorded.

## Current documentary comparisons

**Disposition:** `ANALOGY` · reviewed 2026-11-10.

Retain the DQV dimension/metric separation as a pattern analogy within its dataset-quality scope. Riskium uses a managed term for a risk-assessment aspect, distinct from the aspect denoted and the judged result.

The path through ClassificationTerm/VocabularyConcept preserves scheme-qualified identity. R-48, RK2-018 and RK2-019 connect result, method and scale to the dimension. DQV metric requirements are not automatically added to the Riskium profile.

### dqv:Dimension

**Selected source meaning (paraphrase):** A dataset-quality assessment criterion associated with one or more metrics.

**Source and locator:** [Data on the Web Best Practices: Data Quality Vocabulary](https://www.w3.org/TR/2016/NOTE-vocab-dqv-20161215/), W3C Working Group Note, 15 December 2016; [§4.3](https://www.w3.org/TR/2016/NOTE-vocab-dqv-20161215/#dqv:Dimension). Inspected 2026-11-10.

**Inspected scope:** Dataset-quality vocabulary used by analogy only. This Note is work in progress, not a W3C Recommendation.

**Review role:** Assistant-supported primary-passage comparison, current ancestry/neighbor/set-policy and selected assessment source-contract checks; not an instance or independent expert evaluation.

[Original decision and evidence route](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/evaluation/releases/v0.3.9/followups/issue85-structural-review/batch-04/review.json) · [Current review component](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/references/concept-definitions/0.2.0/review.json) · [All 82 dispositions](External-Definitions).

Formal alignment remains **unassessed**; no OWL/SKOS equivalence, imported source restriction or independent semantic rating is generated.

## Evidence and alignment boundary

**Authored source status:** Bounded review and finite tests; native OntoUML and independent semantic validation pending

The source status is preserved verbatim. The [qualification and publication plan](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/plans/v0.3.9.md) separately report the current bounded structural and engine checks. The source status and documentary comparisons do not supply independent semantic acceptance or formal standards equivalence. Domain comparisons and modeling foundations are distinguished below.

[Rebuildable source recipe](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/tools/releases/v039/source.py) · [Export contract](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/ontology/0.3.2/source-contract.json) · [Structural binding](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/structural-binding.json)

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

[Current documentary review](External-Definitions) · [Curation and version status](Curation-Status)
<!-- END CURATION BODY -->

---

Package v0.3.10 · model 0.3.2 · documentary review 0.2.0 · reader 0.4.10 · [Frozen source](https://github.com/ArazSaieArasi3/riskium/blob/4ae0cdc72a1008e8107be320694d90324890b696/documentation/0.4.10/reader/RKM-C039.md) · [Pages](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C039.html) · [Wiki Home](Home) · [Repository](https://github.com/ArazSaieArasi3/riskium)
