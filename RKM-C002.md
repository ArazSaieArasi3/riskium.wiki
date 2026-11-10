# Risk Context Specification

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

**Source ID:** `RKM-C002`; **source title:** `RiskContextSpecification`; **layer:** `FORMAL_CORE`; **native representation:** `Class`.

**Subdomain:** [D01 · Risk Phenomena](Subdomains#d01)

## Authored source definition

A versioned information specification of analysis boundaries, circumstances, time horizon and objective references under which risk statements and results are interpreted.

## Identity and source typing

- OntoUML stereotype: `subkind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014)
- Identity basis: Inherits documentary identity from InformationArtifact, or version identity from ArtifactVersion through an explicit generalization path.
- Typing rationale: Essential documentary specialization in the bounded risk-knowledge profile; label equality does not establish identity.
- Source aliases: None recorded.

## Direct catalog associations

| ID | Position and source predicate | Other endpoint | Source-end multiplicity | Target-end multiplicity | Layer |
|---|---|---|---|---|---|
| R-35 | incoming `analyzedInContext` | [Risk Case](RKM-X01) | 0..* | 0..* | FORMAL_CORE |
| R-43 | incoming `natureInContext` | [Risk Nature Assertion](RKM-C005) | 0..* | 0..1 | FORMAL_CORE |
| R-45 | incoming `assessmentContext` | [Assessment Information](RKM-C032) | 0..* | 0..1 | FORMAL_CORE |
| RK2-001 | outgoing `refersToCondition` | [Predisposing Condition](RKM-C008) | 0..* | 0..* | FORMAL_CORE |
| RK2-002 | outgoing `refersToVulnerability` | [Vulnerability](RKM-C011) | 0..* | 0..* | FORMAL_CORE |
| RK2-003 | outgoing `refersToExposure` | [Exposure](RKM-C012) | 0..* | 0..* | FORMAL_CORE |
| RK2-009 | incoming `descriptionContext` | [Risk Description](RKM-C024) | 0..* | 0..1 | FORMAL_CORE |
| RK2-010 | incoming `scenarioContext` | [Risk Scenario Specification](RKM-C003) | 0..* | 0..* | FORMAL_CORE |
| RK2-011 | outgoing `referencesObjective` | [Objective Reference](RKM-X02) | 0..* | 0..* | FORMAL_CORE |
| RK2-012 | incoming `uncertaintyContext` | [Uncertainty Statement](RKM-X03) | 0..* | 0..1 | FORMAL_CORE |
| RK2-023 | incoming `appetiteContext` | [Risk Appetite Statement](RKM-C073) | 0..* | 1..* | FORMAL_CORE |
| RK2-024 | incoming `toleranceContext` | [Risk Tolerance Statement](RKM-C074) | 0..* | 1..* | FORMAL_CORE |
| RK2-026 | incoming `observationContext` | [Observation Result](RKM-C068) | 0..* | 0..1 | FORMAL_CORE |
| RK3-003 | incoming `sourceReferenceContext` | [Risk Source Reference](RKM-X06) | 0..* | 0..1 | FORMAL_CORE |
| RX-001 | incoming `hasContext` | [Risk Case](RKM-X01) | 0..* | 1..* | FORMAL_CORE |
| RX-017 | incoming `criteriaForContext` | [Risk Criteria](RKM-C072) | 0..* | 1..* | FORMAL_CORE |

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

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/RKM-C002.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C002.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
