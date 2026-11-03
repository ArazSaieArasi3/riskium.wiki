# Subdomains and their relationships

Riskium has **one general domain** and eleven catalog **subdomains**. The table below is generated from model 0.3.1. Concept pages retain stable source identifiers and explicit membership.

[Package map SVG](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/diagrams/subdomain-relationships.svg) · [Matrix SVG](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/diagrams/subdomain-relationships-matrix.svg) · [Concept index](Concept-Index)

| ID and subdomain | Purpose | Concepts | Direct neighbor subdomains |
| --- | --- | --- | --- |
| D01 · Risk Phenomena | Preserve the distinction between what risk knowledge is about and the information expressing it. | [Risk Pattern Specification](RKM-C001), [Risk Context Specification](RKM-C002), [Risk Scenario Specification](RKM-C003), [Risk Occurrence](RKM-C004), [Risk Nature Assertion](RKM-C005), [Nature Term](RKM-C006), [Risk Source](RKM-C007), [Predisposing Condition](RKM-C008), [Trigger](RKM-C009), [Consequence](RKM-C010), [Vulnerability](RKM-C011), [Exposure](RKM-C012), [Risk State](RKM-C013), [Risk Case](RKM-X01), [Risk Source Reference](RKM-X06) | [D03](#d03-risk-classification) (1), [D04](#d04-risk-registration) (10), [D05](#d05-risk-assessment) (5), [D06](#d06-risk-treatment) (3), [D07](#d07-risk-responsibility) (2), [D09](#d09-risk-evidence) (1), [D10](#d10-risk-monitoring) (3), [D11](#d11-risk-policy) (5) |
| D02 · Risk Information | Preserve documentary identity, interpretation and version lineage. | [Information Artifact](RKM-C014), [Artifact Version](RKM-C015), [Information Content](RKM-C016) | [D05](#d05-risk-assessment) (4), [D09](#d09-risk-evidence) (1) |
| D03 · Risk Classification | Organize risk content without confusing a term, its label and its referent. | [Vocabulary Concept](RKM-C017), [Classification Scheme](RKM-C018), [Classification Term](RKM-C019), [Classification Assertion](RKM-C020), [Tag](RKM-C021) | [D01](#d01-risk-phenomena) (1), [D04](#d04-risk-registration) (2) |
| D04 · Risk Registration | Provide an advanced register representation with recoverable historical content. | [Risk Register Entry](RKM-C022), [Entry Revision](RKM-C023), [Risk Description](RKM-C024), [Consequence Statement](RKM-C025), [Identification Information](RKM-C026), [Intake Channel Term](RKM-C027), [Description Role Term](RKM-C028), [Consequence Slot Term](RKM-C029), [Risk Register](RKM-C030) | [D01](#d01-risk-phenomena) (10), [D03](#d03-risk-classification) (2), [D05](#d05-risk-assessment) (1), [D06](#d06-risk-treatment) (3), [D07](#d07-risk-responsibility) (2), [D08](#d08-risk-workflow) (2), [D10](#d10-risk-monitoring) (1) |
| D05 · Risk Assessment | Support interpretation and comparison of results without prescribing an assessment process. | [Assessment Activity](RKM-C031), [Assessment Information](RKM-C032), [Assessment Basis](RKM-C033), [Dimension Assessment Result](RKM-C034), [Assessment Method Specification](RKM-C035), [Assessment Scale](RKM-C036), [Risk Score Result](RKM-C037), [Assessment Scale Level](RKM-C038), [Assessment Dimension](RKM-C039), [Epistemic Status Term](RKM-C040), [Uncertainty Statement](RKM-X03), [Risk Evaluation Outcome](RKM-X04) | [D01](#d01-risk-phenomena) (5), [D02](#d02-risk-information) (4), [D04](#d04-risk-registration) (1), [D06](#d06-risk-treatment) (3), [D07](#d07-risk-responsibility) (1), [D09](#d09-risk-evidence) (1), [D10](#d10-risk-monitoring) (1) |
| D06 · Risk Treatment | Connect decisions and reported actions to their evidential basis and risk subject. | [Treatment Decision Information](RKM-C041), [Treatment Strategy Term](RKM-C042), [Plan Specification](RKM-C043), [Treatment Activity](RKM-C044), [Risk Control](RKM-C045), [Plan Role Term](RKM-C046), [Control Reference](RKM-X05) | [D01](#d01-risk-phenomena) (3), [D04](#d04-risk-registration) (3), [D05](#d05-risk-assessment) (3), [D07](#d07-risk-responsibility) (1), [D09](#d09-risk-evidence) (1) |
| D07 · Risk Responsibility | Answer who was recorded as responsible, for what, and under which temporal and authority context. | [Agent](RKM-C047), [Person](RKM-C048), [Organization](RKM-C049), [Actor Reference](RKM-C050), [Responsibility Assignment Information](RKM-C051), [Responsibility Relator](RKM-C052), [Responsible Agent Role](RKM-C053), [Authorizing Agent Role](RKM-C054), [Responsible Person](RKM-C055), [Responsible Organization](RKM-C056), [Authorizing Person](RKM-C057), [Authorizing Organization](RKM-C058), [Responsibility Role Term](RKM-C059) | [D01](#d01-risk-phenomena) (2), [D04](#d04-risk-registration) (2), [D05](#d05-risk-assessment) (1), [D06](#d06-risk-treatment) (1), [D09](#d09-risk-evidence) (1) |
| D08 · Risk Workflow | Preserve administrative history while keeping it distinct from real-world risk conditions. | [Analysis State Term](RKM-C060), [Workflow State Term](RKM-C061), [Record State Assertion](RKM-C062), [Workflow Scheme Version](RKM-C063), [Workflow Assignment](RKM-C064) | [D04](#d04-risk-registration) (2) |
| D09 · Risk Evidence | Preserve provenance and prevent an evidence link from automatically endorsing a claim. | [Evidence Reference](RKM-C065), [Evidence Item](RKM-C066) | [D01](#d01-risk-phenomena) (1), [D02](#d02-risk-information) (1), [D05](#d05-risk-assessment) (1), [D06](#d06-risk-treatment) (1), [D07](#d07-risk-responsibility) (1) |
| D10 · Risk Monitoring | Represent monitoring content and interpretation without designing an organizational monitoring process. | [Observation Activity](RKM-C067), [Observation Result](RKM-C068), [Indicator](RKM-C069), [Threshold](RKM-C070), [Signal](RKM-C071) | [D01](#d01-risk-phenomena) (3), [D04](#d04-risk-registration) (1), [D05](#d05-risk-assessment) (1) |
| D11 · Risk Policy | Preserve decision context and source-specific meanings without modeling a complete governance framework. | [Risk Criteria](RKM-C072), [Risk Appetite Statement](RKM-C073), [Risk Tolerance Statement](RKM-C074), [Objective Reference](RKM-X02) | [D01](#d01-risk-phenomena) (5) |

## How to read the package map and matrix

The package map shows one card per subdomain and a line for every directly associated pair. An edge label counts concept-level associations; an unlabelled line means one. Package notation organizes the catalog without claiming a formal module import or dependency.

The upper triangle contains **23 unordered subdomain pairs** representing **55 distinct concept-level associations**. A number in a cell counts direct associations between concepts in that pair; the diagonal marks self-comparison. It does not count generalizations, rank importance, prescribe process order, or assign navigability. Optional catalog boundary bridges are included. Blank upper cells have no direct association in this catalog version; they do not prove that the topics are unrelated. The short reading path in the figure is explanatory, not a formal edge direction.

## Relationship evidence

| Pair | Distinct associations |
| --- | ---: |
| D01 · Risk Phenomena ↔ D03 · Risk Classification | 1 |
| D01 · Risk Phenomena ↔ D04 · Risk Registration | 10 |
| D01 · Risk Phenomena ↔ D05 · Risk Assessment | 5 |
| D01 · Risk Phenomena ↔ D06 · Risk Treatment | 3 |
| D01 · Risk Phenomena ↔ D07 · Risk Responsibility | 2 |
| D01 · Risk Phenomena ↔ D09 · Risk Evidence | 1 |
| D01 · Risk Phenomena ↔ D10 · Risk Monitoring | 3 |
| D01 · Risk Phenomena ↔ D11 · Risk Policy | 5 |
| D02 · Risk Information ↔ D05 · Risk Assessment | 4 |
| D02 · Risk Information ↔ D09 · Risk Evidence | 1 |
| D03 · Risk Classification ↔ D04 · Risk Registration | 2 |
| D04 · Risk Registration ↔ D05 · Risk Assessment | 1 |
| D04 · Risk Registration ↔ D06 · Risk Treatment | 3 |
| D04 · Risk Registration ↔ D07 · Risk Responsibility | 2 |
| D04 · Risk Registration ↔ D08 · Risk Workflow | 2 |
| D04 · Risk Registration ↔ D10 · Risk Monitoring | 1 |
| D05 · Risk Assessment ↔ D06 · Risk Treatment | 3 |
| D05 · Risk Assessment ↔ D07 · Risk Responsibility | 1 |
| D05 · Risk Assessment ↔ D09 · Risk Evidence | 1 |
| D05 · Risk Assessment ↔ D10 · Risk Monitoring | 1 |
| D06 · Risk Treatment ↔ D07 · Risk Responsibility | 1 |
| D06 · Risk Treatment ↔ D09 · Risk Evidence | 1 |
| D07 · Risk Responsibility ↔ D09 · Risk Evidence | 1 |

[Structural receipt](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/evaluation/manuscript-review/v7.1.0/supplement/structural-report.json) · [Model source](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/ontology/riskium-model.json) · [Diagram generator](https://github.com/ArazSaieArasi3/riskium/blob/20b2983352d2a6491600fcdbd765259d3da456c2/tools/build_subdomain_relationships.py).


## D01 Risk Phenomena

Preserve the distinction between what risk knowledge is about and the information expressing it.

## D02 Risk Information

Preserve documentary identity, interpretation and version lineage.

## D03 Risk Classification

Organize risk content without confusing a term, its label and its referent.

## D04 Risk Registration

Provide an advanced register representation with recoverable historical content.

## D05 Risk Assessment

Support interpretation and comparison of results without prescribing an assessment process.

## D06 Risk Treatment

Connect decisions and reported actions to their evidential basis and risk subject.

## D07 Risk Responsibility

Answer who was recorded as responsible, for what, and under which temporal and authority context.

## D08 Risk Workflow

Preserve administrative history while keeping it distinct from real-world risk conditions.

## D09 Risk Evidence

Preserve provenance and prevent an evidence link from automatically endorsing a claim.

## D10 Risk Monitoring

Represent monitoring content and interpretation without designing an organizational monitoring process.

## D11 Risk Policy

Preserve decision context and source-specific meanings without modeling a complete governance framework.


## Relationship map

![Subdomain association map](https://arazsaiearasi3.github.io/riskium/current/assets/subdomain-relationships.svg)


[Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/subdomains.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
