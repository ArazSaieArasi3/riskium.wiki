# Problem, approach and contribution

Risk records can mix the subject being monitored with descriptions, possible scenarios, scores and source documents. Riskium makes their different identity and interpretation roles explicit. A continuing RiskCase can have several entries and scenarios; a scenario specification is different from an actual occurrence.

## What the model contributes

The conceptual model separates cases, records, information artifacts and issued versions. Assessment information carries the method, scale, dimension, basis, context and time needed to interpret a result. Responsibility information does not by itself establish a real mandate, and administrative closure does not establish that a risk ceased.

These distinctions support traceable interpretation of incomplete or conflicting information. They do not establish predictive accuracy, risk reduction, regulatory compliance or production readiness. [Scope](Scope) states the boundaries, and [modeling decisions](Modeling-Decisions) explains the rationale.

## How the artifacts fit together

The [conceptual source](https://github.com/ArazSaieArasi3/riskium/blob/58ff468ec4e8f3500ace6869601a25ea263c3d9f/ontology/riskium-model.json) defines the design. A native OntoUML exchange preserves the source and records explicit generalization-set decisions. The bounded OWL export represents selected formal commitments; SHACL profiles and database checks address separate explicit-data and history tasks.

Use the [formal-method guide](Formalization) to understand those assumptions, then [evaluation](Evaluation) to inspect actual results and their populations. [Traceability](Traceability) connects requirements and claims to source and evidence. The [source register](References) records inspected comparisons and remaining related-work limits; it does not establish universal novelty or superiority.

## Where to continue

For a concrete inspection task, read [using the model](Using-the-Model). For a review, continue through [evaluation](Evaluation), [limitations](Limitations), [reproduction](Reproduce) and the [exact published release](Publication).

<details>
<summary>Sources and publication record</summary>

[Explanatory source](https://github.com/ArazSaieArasi3/riskium/blob/50f731aa5e065233c81fceeadaab8d87f5569de6/documentation/0.4.5/guides/Overview.md) · [Equivalent Pages guide](https://arazsaiearasi3.github.io/riskium/current/guide/Overview.html) · [Published source v0.3.7](https://github.com/ArazSaieArasi3/riskium/releases/tag/v0.3.7).

Documentation **0.4.5** · Model **0.3.1**. Guide SHA-256: `cb0d8b99c9de9b242c62e3914cbbda9e1de80128e7320057904bee18821db88b`. [Reader maintenance verification](https://github.com/ArazSaieArasi3/riskium/issues/66).

</details>

[Concept dictionary](Concept-Index) · [Reader 0.4.6](https://arazsaiearasi3.github.io/riskium/current/index.html)
