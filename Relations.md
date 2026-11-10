# catalog associations

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

All 137 catalog associations are listed; 130 are typed-core relations. The remaining seven retain their optional-boundary scope.

| ID | Source | Predicate | Target | Source-end | Target-end | Layer |
|---|---|---|---|---|---|---|
| R-01 | [Risk Register Entry](RKM-C022) | recordsAbout | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-02 | [Entry Revision](RKM-C023) | hasDescription | [Risk Description](RKM-C024) | 1 | 0..* | FORMAL_CORE |
| R-03 | [Classification Assertion](RKM-C020) | classifies | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-04 | [Classification Assertion](RKM-C020) | selectsTerm | [Classification Term](RKM-C019) | 0..* | 1 | FORMAL_CORE |
| R-05 | [Classification Term](RKM-C019) | belongsToScheme | [Classification Scheme](RKM-C018) | 0..* | 1 | FORMAL_CORE |
| R-06 | [Classification Term](RKM-C019) | hasBroaderTerm | [Classification Term](RKM-C019) | 0..* | 0..* | FORMAL_CORE |
| R-07 | [Identification Information](RKM-C026) | identifiedRisk | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-08 | [Identification Information](RKM-C026) | hasParticipantReference | [Actor Reference](RKM-C050) | 0..* | 0..* | FORMAL_CORE |
| R-09 | [Responsibility Assignment Information](RKM-C051) | assignmentAbout | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-10 | [Responsibility Assignment Information](RKM-C051) | hasBearerReference | [Actor Reference](RKM-C050) | 0..* | 1 | FORMAL_CORE |
| R-11 | [Assessment Information](RKM-C032) | assesses | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-12 | [Assessment Information](RKM-C032) | hasBasis | [Assessment Basis](RKM-C033) | 0..* | 1 | FORMAL_CORE |
| R-13 | [Assessment Information](RKM-C032) | hasDimensionResult | [Dimension Assessment Result](RKM-C034) | 1 | 0..* | FORMAL_CORE |
| R-14 | [Dimension Assessment Result](RKM-C034) | usesScale | [Assessment Scale](RKM-C036) | 0..* | 0..1 | FORMAL_CORE |
| R-15 | [Dimension Assessment Result](RKM-C034) | selectsLevel | [Assessment Scale Level](RKM-C038) | 0..* | 0..1 | FORMAL_CORE |
| R-16 | [Assessment Scale Level](RKM-C038) | levelOf | [Assessment Scale](RKM-C036) | 0..* | 1 | FORMAL_CORE |
| R-17 | [Assessment Information](RKM-C032) | hasScoreResult | [Risk Score Result](RKM-C037) | 1 | 0..* | FORMAL_CORE |
| R-18 | [Risk Score Result](RKM-C037) | derivedFrom | [Dimension Assessment Result](RKM-C034) | 0..* | 0..* | FORMAL_CORE |
| R-19 | [Treatment Decision Information](RKM-C041) | decisionAbout | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-20 | [Treatment Decision Information](RKM-C041) | selectsStrategy | [Treatment Strategy Term](RKM-C042) | 0..* | 1 | FORMAL_CORE |
| R-21 | [Plan Specification](RKM-C043) | planAbout | [Risk Case](RKM-X01) | 0..* | 1..* | FORMAL_CORE |
| R-22 | [Consequence Statement](RKM-C025) | statementAbout | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-23 | [Entry Revision](RKM-C023) | hasStateAssertion | [Record State Assertion](RKM-C062) | 1 | 0..* | FORMAL_CORE |
| R-24 | [Entry Revision](RKM-C023) | hasTag | [Tag](RKM-C021) | 0..* | 0..* | FORMAL_CORE |
| R-25 | [Risk Scenario Specification](RKM-C003) | mayBeRealizedBy | [Risk Occurrence](RKM-C004) | 0..* | 0..* | FORMAL_CORE |
| R-26 | [Assessment Activity](RKM-C031) | producesAssessmentInformation | [Assessment Information](RKM-C032) | 0..* | 0..* | FORMAL_CORE |
| R-27 | [Identification Information](RKM-C026) | declaresIntakeChannel | [Intake Channel Term](RKM-C027) | 0..* | 0..* | FORMAL_CORE |
| R-28 | [Entry Revision](RKM-C023) | documentsAssessment | [Assessment Information](RKM-C032) | 1..* | 0..* | FORMAL_CORE |
| R-29 | [Entry Revision](RKM-C023) | documentsClassification | [Classification Assertion](RKM-C020) | 1..* | 0..* | FORMAL_CORE |
| R-30 | [Entry Revision](RKM-C023) | documentsAssignment | [Responsibility Assignment Information](RKM-C051) | 1..* | 0..* | FORMAL_CORE |
| R-31 | [Record State Assertion](RKM-C062) | declaresAnalysisState | [Analysis State Term](RKM-C060) | 0..* | 0..1 | FORMAL_CORE |
| R-32 | [Record State Assertion](RKM-C062) | declaresWorkflowState | [Workflow State Term](RKM-C061) | 0..* | 0..1 | FORMAL_CORE |
| R-33 | [Entry Revision](RKM-C023) | revisionOf | [Risk Register Entry](RKM-C022) | 0..* | 1 | FORMAL_CORE |
| R-34 | [Entry Revision](RKM-C023) | previousRevision | [Entry Revision](RKM-C023) | 0..* | 0..1 | FORMAL_CORE |
| R-35 | [Risk Case](RKM-X01) | analyzedInContext | [Risk Context Specification](RKM-C002) | 0..* | 0..* | FORMAL_CORE |
| R-36 | [Risk Scenario Specification](RKM-C003) | scenarioAbout | [Risk Case](RKM-X01) | 0..* | 1..* | FORMAL_CORE |
| R-37 | [Risk Description](RKM-C024) | expressesScenario | [Risk Scenario Specification](RKM-C003) | 0..* | 0..* | FORMAL_CORE |
| R-38 | [Entry Revision](RKM-C023) | recordsConsequence | [Consequence Statement](RKM-C025) | 1 | 0..* | FORMAL_CORE |
| R-39 | [Risk Description](RKM-C024) | descriptionRole | [Description Role Term](RKM-C028) | 0..* | 1 | FORMAL_CORE |
| R-40 | [Consequence Statement](RKM-C025) | sourceSlot | [Consequence Slot Term](RKM-C029) | 0..* | 1 | FORMAL_CORE |
| R-41 | [Risk Nature Assertion](RKM-C005) | natureOf | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| R-42 | [Risk Nature Assertion](RKM-C005) | declaresNature | [Nature Term](RKM-C006) | 0..* | 1 | FORMAL_CORE |
| R-43 | [Risk Nature Assertion](RKM-C005) | natureInContext | [Risk Context Specification](RKM-C002) | 0..* | 0..1 | FORMAL_CORE |
| R-44 | [Entry Revision](RKM-C023) | recordsNature | [Risk Nature Assertion](RKM-C005) | 1..* | 0..* | FORMAL_CORE |
| R-45 | [Assessment Information](RKM-C032) | assessmentContext | [Risk Context Specification](RKM-C002) | 0..* | 0..1 | FORMAL_CORE |
| R-46 | [Assessment Information](RKM-C032) | usesMethod | [Assessment Method Specification](RKM-C035) | 0..* | 0..1 | FORMAL_CORE |
| R-47 | [Assessment Information](RKM-C032) | epistemicStatus | [Epistemic Status Term](RKM-C040) | 0..* | 0..1 | FORMAL_CORE |
| R-48 | [Dimension Assessment Result](RKM-C034) | dimension | [Assessment Dimension](RKM-C039) | 0..* | 1 | FORMAL_CORE |
| R-49 | [Assessment Method Specification](RKM-C035) | permitsScale | [Assessment Scale](RKM-C036) | 0..* | 0..* | FORMAL_CORE |
| R-50 | [Risk Score Result](RKM-C037) | scoreMethod | [Assessment Method Specification](RKM-C035) | 0..* | 1 | FORMAL_CORE |
| R-51 | [Assessment Activity](RKM-C031) | assessmentPerformer | [Agent](RKM-C047) | 0..* | 0..* | FORMAL_CORE |
| R-52 | [Entry Revision](RKM-C023) | recordsIdentification | [Identification Information](RKM-C026) | 1..* | 0..* | FORMAL_CORE |
| R-53 | [Actor Reference](RKM-C050) | resolvesToAgent | [Agent](RKM-C047) | 0..* | 0..1 | FORMAL_CORE |
| R-54 | [Responsibility Assignment Information](RKM-C051) | assignmentRole | [Responsibility Role Term](RKM-C059) | 0..* | 1 | FORMAL_CORE |
| R-55 | [Responsibility Assignment Information](RKM-C051) | documentsActualMandate | [Responsibility Relator](RKM-C052) | 0..* | 0..1 | FORMAL_CORE |
| R-56 | [Responsibility Relator](RKM-C052) | mediatesBearer | [Responsible Agent Role](RKM-C053) | 1..* | 1 | FORMAL_CORE |
| R-57 | [Responsibility Relator](RKM-C052) | mediatesAuthority | [Authorizing Agent Role](RKM-C054) | 1..* | 1 | FORMAL_CORE |
| R-58 | [Responsibility Relator](RKM-C052) | mandateAbout | [Risk Case](RKM-X01) | 0..* | 1..* | FORMAL_CORE |
| R-59 | [Responsibility Relator](RKM-C052) | mandateRole | [Responsibility Role Term](RKM-C059) | 0..* | 1 | FORMAL_CORE |
| R-60 | [Entry Revision](RKM-C023) | recordsDecision | [Treatment Decision Information](RKM-C041) | 1..* | 0..* | FORMAL_CORE |
| R-61 | [Entry Revision](RKM-C023) | recordsPlan | [Plan Specification](RKM-C043) | 1..* | 0..* | FORMAL_CORE |
| R-62 | [Plan Specification](RKM-C043) | planRole | [Plan Role Term](RKM-C046) | 0..* | 1 | FORMAL_CORE |
| R-63 | [Treatment Decision Information](RKM-C041) | isSpecifiedByPlan | [Plan Specification](RKM-C043) | 0..* | 0..* | FORMAL_CORE |
| R-64 | [Treatment Activity](RKM-C044) | executesPlan | [Plan Specification](RKM-C043) | 0..* | 0..* | FORMAL_CORE |
| R-65 | [Treatment Activity](RKM-C044) | treatmentPerformer | [Agent](RKM-C047) | 0..* | 0..* | FORMAL_CORE |
| R-66 | [Treatment Activity](RKM-C044) | implementsControl | [Risk Control](RKM-C045) | 0..* | 0..* | OPTIONAL_EXTERNAL_BRIDGE |
| R-67 | [Risk Control](RKM-C045) | controlAddressing | [Risk Case](RKM-X01) | 0..* | 0..* | OPTIONAL_EXTERNAL_BRIDGE |
| R-68 | [Evidence Reference](RKM-C065) | supportsRecordedArtifact | [Information Artifact](RKM-C014) | 0..* | 1..* | FORMAL_CORE |
| R-69 | [Evidence Reference](RKM-C065) | refersToOccurrence | [Risk Occurrence](RKM-C004) | 0..* | 0..* | FORMAL_CORE |
| R-70 | [Evidence Reference](RKM-C065) | refersToAgent | [Agent](RKM-C047) | 0..* | 0..* | FORMAL_CORE |
| R-71 | [Evidence Reference](RKM-C065) | refersToAssessmentActivity | [Assessment Activity](RKM-C031) | 0..* | 0..* | FORMAL_CORE |
| R-72 | [Evidence Reference](RKM-C065) | refersToTreatmentActivity | [Treatment Activity](RKM-C044) | 0..* | 0..* | FORMAL_CORE |
| RX-001 | [Risk Case](RKM-X01) | hasContext | [Risk Context Specification](RKM-C002) | 0..* | 1..* | FORMAL_CORE |
| RX-002 | [Risk Case](RKM-X01) | appliesPattern | [Risk Pattern Specification](RKM-C001) | 0..* | 0..* | FORMAL_CORE |
| RX-003 | [Risk Case](RKM-X01) | concernsObjective | [Objective Reference](RKM-X02) | 0..* | 1..* | FORMAL_CORE |
| RX-004 | [Uncertainty Statement](RKM-X03) | uncertaintyAbout | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| RX-005 | [Risk Case](RKM-X01) | hasSource | [Risk Source](RKM-C007) | 0..* | 0..* | OPTIONAL_EXTERNAL_BRIDGE |
| RX-006 | [Artifact Version](RKM-C015) | versionOf | [Information Artifact](RKM-C014) | 0..* | 1 | FORMAL_CORE |
| RX-007 | [Artifact Version](RKM-C015) | expressesContent | [Information Content](RKM-C016) | 0..* | 1..* | FORMAL_CORE |
| RX-008 | [Risk Register Entry](RKM-C022) | memberOfRegister | [Risk Register](RKM-C030) | 0..* | 1 | FORMAL_CORE |
| RX-009 | [Risk Scenario Specification](RKM-C003) | hasPossibleConsequenceStatement | [Consequence Statement](RKM-C025) | 0..* | 0..* | FORMAL_CORE |
| RX-010 | [Consequence Statement](RKM-C025) | refersToActualOutcome | [Consequence](RKM-C010) | 0..* | 0..1 | OPTIONAL_EXTERNAL_BRIDGE |
| RX-011 | [Risk Evaluation Outcome](RKM-X04) | evaluatesCase | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| RX-012 | [Risk Evaluation Outcome](RKM-X04) | usesAssessment | [Assessment Information](RKM-C032) | 0..* | 1..* | FORMAL_CORE |
| RX-013 | [Risk Evaluation Outcome](RKM-X04) | usesCriteriaVersion | [Artifact Version](RKM-C015) | 0..* | 1 | FORMAL_CORE |
| RX-014 | [Assessment Information](RKM-C032) | usesContextVersion | [Artifact Version](RKM-C015) | 0..* | 1 | FORMAL_CORE |
| RX-015 | [Assessment Information](RKM-C032) | usesMethodVersion | [Artifact Version](RKM-C015) | 0..* | 0..1 | FORMAL_CORE |
| RX-016 | [Dimension Assessment Result](RKM-C034) | usesScaleVersion | [Artifact Version](RKM-C015) | 0..* | 0..1 | FORMAL_CORE |
| RX-017 | [Risk Criteria](RKM-C072) | criteriaForContext | [Risk Context Specification](RKM-C002) | 0..* | 1..* | FORMAL_CORE |
| RX-018 | [Risk Criteria](RKM-C072) | considersAppetiteStatement | [Risk Appetite Statement](RKM-C073) | 0..* | 0..* | FORMAL_CORE |
| RX-019 | [Risk Criteria](RKM-C072) | considersToleranceStatement | [Risk Tolerance Statement](RKM-C074) | 0..* | 0..* | FORMAL_CORE |
| RX-020 | [Control Reference](RKM-X05) | resolvesToControl | [Risk Control](RKM-C045) | 0..* | 0..1 | OPTIONAL_EXTERNAL_BRIDGE |
| RX-021 | [Evidence Reference](RKM-C065) | pointsToEvidence | [Evidence Item](RKM-C066) | 1..* | 1 | FORMAL_CORE |
| RX-022 | [Observation Activity](RKM-C067) | producesObservation | [Observation Result](RKM-C068) | 1 | 0..* | FORMAL_CORE |
| RX-023 | [Observation Result](RKM-C068) | reportsIndicator | [Indicator](RKM-C069) | 0..* | 1 | FORMAL_CORE |
| RX-024 | [Observation Result](RKM-C068) | observesCase | [Risk Case](RKM-X01) | 0..* | 1 | FORMAL_CORE |
| RX-025 | [Threshold](RKM-C070) | thresholdForIndicator | [Indicator](RKM-C069) | 0..* | 0..1 | FORMAL_CORE |
| RX-026 | [Signal](RKM-C071) | basedOnObservation | [Observation Result](RKM-C068) | 0..* | 1..* | FORMAL_CORE |
| RX-027 | [Signal](RKM-C071) | evaluatedAgainstThreshold | [Threshold](RKM-C070) | 0..* | 0..* | FORMAL_CORE |
| RX-028 | [Signal](RKM-C071) | promptsReviewOf | [Risk Case](RKM-X01) | 0..* | 0..* | FORMAL_CORE |
| RX-029 | [Workflow Assignment](RKM-C064) | assignsState | [Workflow State Term](RKM-C061) | 0..* | 1 | FORMAL_CORE |
| RX-030 | [Workflow Assignment](RKM-C064) | underSchemeVersion | [Workflow Scheme Version](RKM-C063) | 0..* | 1 | FORMAL_CORE |
| RX-031 | [Workflow Assignment](RKM-C064) | assignmentForRevision | [Entry Revision](RKM-C023) | 0..* | 1 | FORMAL_CORE |
| RX-032 | [Record State Assertion](RKM-C062) | documentsWorkflowAssignment | [Workflow Assignment](RKM-C064) | 0..* | 0..1 | FORMAL_CORE |
| RK2-001 | [Risk Context Specification](RKM-C002) | refersToCondition | [Predisposing Condition](RKM-C008) | 0..* | 0..* | FORMAL_CORE |
| RK2-002 | [Risk Context Specification](RKM-C002) | refersToVulnerability | [Vulnerability](RKM-C011) | 0..* | 0..* | FORMAL_CORE |
| RK2-003 | [Risk Context Specification](RKM-C002) | refersToExposure | [Exposure](RKM-C012) | 0..* | 0..* | FORMAL_CORE |
| RK2-004 | [Risk Case](RKM-X01) | hasEstablishedState | [Risk State](RKM-C013) | 0..* | 0..* | FORMAL_CORE |
| RK2-005 | [Risk Occurrence](RKM-C004) | initiatedBy | [Trigger](RKM-C009) | 0..* | 0..* | FORMAL_CORE |
| RK2-006 | [Risk Occurrence](RKM-C004) | hasEstablishedConsequence | [Consequence](RKM-C010) | 0..* | 0..* | OPTIONAL_EXTERNAL_BRIDGE |
| RK2-007 | [Risk Description](RKM-C024) | describesCase | [Risk Case](RKM-X01) | 0..* | 0..* | FORMAL_CORE |
| RK2-008 | [Risk Description](RKM-C024) | describesPattern | [Risk Pattern Specification](RKM-C001) | 0..* | 0..* | FORMAL_CORE |
| RK2-009 | [Risk Description](RKM-C024) | descriptionContext | [Risk Context Specification](RKM-C002) | 0..* | 0..1 | FORMAL_CORE |
| RK2-010 | [Risk Scenario Specification](RKM-C003) | scenarioContext | [Risk Context Specification](RKM-C002) | 0..* | 0..* | FORMAL_CORE |
| RK2-011 | [Risk Context Specification](RKM-C002) | referencesObjective | [Objective Reference](RKM-X02) | 0..* | 0..* | FORMAL_CORE |
| RK2-012 | [Uncertainty Statement](RKM-X03) | uncertaintyContext | [Risk Context Specification](RKM-C002) | 0..* | 0..1 | FORMAL_CORE |
| RK2-013 | [Assessment Information](RKM-C032) | recordsUncertainty | [Uncertainty Statement](RKM-X03) | 0..* | 0..* | FORMAL_CORE |
| RK2-014 | [Treatment Decision Information](RKM-C041) | basedOnEvaluation | [Risk Evaluation Outcome](RKM-X04) | 0..* | 0..* | FORMAL_CORE |
| RK2-015 | [Treatment Decision Information](RKM-C041) | recordsRemainingRiskAssessment | [Assessment Information](RKM-C032) | 0..* | 0..* | FORMAL_CORE |
| RK2-016 | [Entry Revision](RKM-C023) | recordsControlReference | [Control Reference](RKM-X05) | 0..* | 0..* | FORMAL_CORE |
| RK2-017 | [Entry Revision](RKM-C023) | recordsObservation | [Observation Result](RKM-C068) | 0..* | 0..* | FORMAL_CORE |
| RK2-018 | [Assessment Method Specification](RKM-C035) | specifiesDimension | [Assessment Dimension](RKM-C039) | 0..* | 0..* | FORMAL_CORE |
| RK2-019 | [Assessment Scale](RKM-C036) | scaleForDimension | [Assessment Dimension](RKM-C039) | 0..* | 1 | FORMAL_CORE |
| RK2-020 | [Threshold](RKM-C070) | thresholdOnScale | [Assessment Scale](RKM-C036) | 0..* | 0..1 | FORMAL_CORE |
| RK2-021 | [Workflow State Term](RKM-C061) | availableInWorkflowScheme | [Workflow Scheme Version](RKM-C063) | 0..* | 1..* | FORMAL_CORE |
| RK2-022 | [Assessment Basis](RKM-C033) | referencesControlBaseline | [Control Reference](RKM-X05) | 0..* | 0..* | FORMAL_CORE |
| RK2-023 | [Risk Appetite Statement](RKM-C073) | appetiteContext | [Risk Context Specification](RKM-C002) | 0..* | 1..* | FORMAL_CORE |
| RK2-024 | [Risk Tolerance Statement](RKM-C074) | toleranceContext | [Risk Context Specification](RKM-C002) | 0..* | 1..* | FORMAL_CORE |
| RK2-025 | [Responsibility Assignment Information](RKM-C051) | authorizerReference | [Actor Reference](RKM-C050) | 0..* | 0..* | FORMAL_CORE |
| RK2-026 | [Observation Result](RKM-C068) | observationContext | [Risk Context Specification](RKM-C002) | 0..* | 0..1 | FORMAL_CORE |
| RK3-001 | [Risk Case](RKM-X01) | hasSourceReference | [Risk Source Reference](RKM-X06) | 0..* | 0..* | FORMAL_CORE |
| RK3-002 | [Risk Source Reference](RKM-X06) | resolvesToSource | [Risk Source](RKM-C007) | 0..* | 0..1 | OPTIONAL_EXTERNAL_BRIDGE |
| RK3-003 | [Risk Source Reference](RKM-X06) | sourceReferenceContext | [Risk Context Specification](RKM-C002) | 0..* | 0..1 | FORMAL_CORE |
| RK3-004 | [External Object](EXT-OBJECT) | bearsVulnerability | [Vulnerability](RKM-C011) | 1 | 0..* | FORMAL_CORE |
| RE-001 | [Evidence Use Relator](RKM-C075) | mediatesEvidenceItem | [Evidence Item](RKM-C066) | 1..* | 1 | FORMAL_CORE |
| RE-002 | [Evidence Use Relator](RKM-C075) | mediatesEvidenceReference | [Evidence Reference Role](RKM-C076) | 1..* | 1 | FORMAL_CORE |
| RE-003 | [Evidence Use Relator](RKM-C075) | groundedInUseRecord | [Information Artifact](RKM-C014) | 0..* | 1 | FORMAL_CORE |

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/Relations.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/Relations.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
