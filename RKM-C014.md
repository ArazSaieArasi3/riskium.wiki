# Information Artifact

**Source ID:** `RKM-C014` · **Subdomain:** [D02 · Risk Information](Subdomains) · **Layer:** `FORMAL_CORE`

## Current authored definition

A managed documentary object with an instituted identity that persists across its descriptions and issued versions. Artifact identity is distinct from a file path, a storage row and semantic content.

## Identity and modeling

- OntoUML stereotype: `kind`; abstract: `false`.
- Identity supplier: [Information Artifact](RKM-C014).
- Identity basis: Provides an explicitly governed individuation principle within the declared profile; surrogate keys are identifiers of that policy, not independent ontological proof.
- Typing rationale: Proposed identity-supplying sortal; external Person/Organization and instituted case identities require their owning-domain commitments.

## Direct source relations

| ID | Source reading | Endpoint | Cardinalities |
| --- | --- | --- | --- |
| `R-68` | incoming `supportsRecordedArtifact` | [Evidence Reference](RKM-C065) | 0..* → 1..* |
| `RX-006` | incoming `versionOf` | [Artifact Version](RKM-C015) | 0..* → 1 |

Generalizes: none recorded.  
Specialized by: [Risk Register Entry](RKM-C022), [Risk Description](RKM-C024), [Classification Assertion](RKM-C020), [Identification Information](RKM-C026), [Actor Reference](RKM-C050), [Responsibility Assignment Information](RKM-C051), [Risk Nature Assertion](RKM-C005), [Assessment Information](RKM-C032), [Assessment Basis](RKM-C033), [Dimension Assessment Result](RKM-C034), [Assessment Method Specification](RKM-C035), [Assessment Scale](RKM-C036), [Risk Score Result](RKM-C037), [Treatment Decision Information](RKM-C041), [Plan Specification](RKM-C043), [Consequence Statement](RKM-C025), [Record State Assertion](RKM-C062), [Evidence Reference](RKM-C065), [Risk Pattern Specification](RKM-C001), [Risk Context Specification](RKM-C002), [Risk Scenario Specification](RKM-C003), [Classification Scheme](RKM-C018), [Risk Register](RKM-C030), [Evidence Item](RKM-C066), [Observation Result](RKM-C068), [Indicator](RKM-C069), [Threshold](RKM-C070), [Signal](RKM-C071), [Risk Criteria](RKM-C072), [Risk Appetite Statement](RKM-C073), [Risk Tolerance Statement](RKM-C074), [Objective Reference](RKM-X02), [Uncertainty Statement](RKM-X03), [Risk Evaluation Outcome](RKM-X04), [Control Reference](RKM-X05), [Vocabulary Concept](RKM-C017), [Tag](RKM-C021), [Risk Source Reference](RKM-X06).

## External definition and alignment status

No separately sourced external definition or term-level standards equivalence is recorded for this identifier in the model catalog. The [inspected source register](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/references/README.md) is context, not proof of one-to-one alignment. A future alignment requires the exact source passage, edition, relation type, reviewer and rationale; absent that record, status is **unassessed**.

## Evidence and limits

Bounded review and finite tests; native OntoUML and independent semantic validation pending
The authored definition and link inventory are source facts; they do not constitute independent semantic validation. [Quality evidence](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/quality/README.md) keeps formal and application outcomes separate.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Model JSON](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/RKM-C014.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
