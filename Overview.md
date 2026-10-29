# Problem, approach and contribution

Risk records can mix the subject being monitored with descriptions, possible scenarios, scores and source documents. Riskium makes their different identity and interpretation roles explicit. A continuing RiskCase can have several entries and scenarios; a scenario specification is different from an actual occurrence.

## What the model contributes

The conceptual model separates cases, records, information artifacts and issued versions. Assessment information carries the method, scale, dimension, basis, context and time needed to interpret a result. Responsibility information does not by itself establish a real mandate, and administrative closure does not establish that a risk ceased.

These distinctions support traceable interpretation of incomplete or conflicting information. They do not establish predictive accuracy, risk reduction, regulatory compliance or production readiness. [Scope](Scope) states the boundaries, and [modeling decisions](Modeling-Decisions) explains the rationale.

## How the artifacts fit together

The [conceptual source](https://github.com/ArazSaieArasi3/riskium/blob/8a9a95bba17327d04c5560879819b2e61b48ff19/ontology/riskium-model.json) defines the design. A native OntoUML exchange preserves the source and records explicit generalization-set decisions. The bounded OWL export represents selected formal commitments; SHACL profiles and database checks address separate explicit-data and history tasks.

Use the [formal-method guide](Formalization) to understand those assumptions, then [evaluation](Evaluation) to inspect actual results and their populations. [Traceability](Traceability) connects requirements and claims to source and evidence. The [source register](References) records inspected comparisons and remaining related-work limits; it does not establish universal novelty or superiority.

## Where to continue

For a concrete inspection task, read [using the model](Using-the-Model). For a review, continue through [evaluation](Evaluation), [limitations](Limitations), [reproduction](Reproduce) and the [exact published release](Publication).

<details>
<summary>Sources and publication record</summary>

[Explanatory source](https://github.com/ArazSaieArasi3/riskium/blob/49e70f2042afd76081e65293f23070f88b216f0e/documentation/0.4.1/guides/Overview.md) · [Equivalent Pages guide](https://arazsaiearasi3.github.io/riskium/current/guide/Overview.html) · [Published source v0.3.5](https://github.com/ArazSaieArasi3/riskium/releases/tag/v0.3.5).

Documentation **0.4.1** · Model **0.3.1**. Guide SHA-256: `8858527854cb13b2e18c7916c9b0065c9f412bd399bf9697409545250472e11b`. [Documentation review and verification](https://github.com/ArazSaieArasi3/riskium/issues/60).

</details>
