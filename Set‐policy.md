# generalization-set policy

Published scientific source **0.3.2** in package **v0.3.9**; reader **0.4.9**. Source SHA-256: `060357495ee9c35d11e58ff9cf82bb7e64d88f1aa135a70c50966b44522226cb`.

[All concepts](Concept-Index) · [Subdomains](Subdomains) · [Relations](Relations) · [Inheritance](Generalizations) · [Constraints](Constraints) · [Set policy](Set-policy)

Emit only explicitly listed retained sets; common parenthood is not a set-creation rule.

## Explicitly retained sets

### GS-RKM-C015

Parent: [Artifact Version](RKM-C015); disjoint: `false`; complete: `false`.

Existing reviewed set policy retained; its broader semantic review remains separate.

No blanket exclusivity or covering constraint is imposed on this sibling group.

Members: `G-19`, `GX-051`.

Criterion status: `CARRIED_FORWARD_NOT_REASSESSED_IN_THIS_PACKET`.

### GS-RKM-C048

Parent: [Person](RKM-C048); disjoint: `false`; complete: `false`.

Existing reviewed set policy retained; its broader semantic review remains separate.

No blanket exclusivity or covering constraint is imposed on this sibling group.

Members: `G-24`, `G-28`.

Criterion status: `CARRIED_FORWARD_NOT_REASSESSED_IN_THIS_PACKET`.

### GS-RKM-C053

Parent: [Responsible Agent Role](RKM-C053); disjoint: `true`; complete: `false`.

Existing reviewed set policy retained; its broader semantic review remains separate.

The current person and organization role specializations inherit distinct human/social-entity identity; other bearer kinds are not ruled out.

Members: `G-25`, `G-27`.

Criterion status: `CARRIED_FORWARD_NOT_REASSESSED_IN_THIS_PACKET`.

### GS-RKM-C049

Parent: [Organization](RKM-C049); disjoint: `false`; complete: `false`.

Existing reviewed set policy retained; its broader semantic review remains separate.

No blanket exclusivity or covering constraint is imposed on this sibling group.

Members: `G-26`, `G-30`.

Criterion status: `CARRIED_FORWARD_NOT_REASSESSED_IN_THIS_PACKET`.

### GS-RKM-C054

Parent: [Authorizing Agent Role](RKM-C054); disjoint: `true`; complete: `false`.

Existing reviewed set policy retained; its broader semantic review remains separate.

The current person and organization role specializations inherit distinct human/social-entity identity; other bearer kinds are not ruled out.

Members: `G-29`, `G-31`.

Criterion status: `CARRIED_FORWARD_NOT_REASSESSED_IN_THIS_PACKET`.

### GS-RKM-C019

Parent: [Classification Term](RKM-C019); disjoint: `false`; complete: `false`.

Existing reviewed set policy retained; its broader semantic review remains separate.

No blanket exclusivity or covering constraint is imposed on this sibling group.

Members: `G2-050`, `G2-055`, `G2-056`, `G2-057`, `G2-060`, `G2-061`, `G2-062`, `G2-063`, `G2-064`, `G2-065`.

Criterion status: `CARRIED_FORWARD_NOT_REASSESSED_IN_THIS_PACKET`.

### GS-RKM-C017

Parent: [Vocabulary Concept](RKM-C017); disjoint: `false`; complete: `false`.

Existing reviewed set policy retained; its broader semantic review remains separate.

No blanket exclusivity or covering constraint is imposed on this sibling group.

Members: `G2-053`, `G2-058`, `G2-059`.

Criterion status: `CARRIED_FORWARD_NOT_REASSESSED_IN_THIS_PACKET`.

### GS-AgentKinds

Parent: [Agent](RKM-C047); disjoint: `true`; complete: `false`.

Bearer kind: human individual or organized social entity.

Person is defined as a human individual; Organization is an organized social entity. The current model does not close Agent to these two kinds.

Members: `G-20`, `G-21`.

Criterion status: `EXPLICITLY_RETAINED_BEARER_KIND_CRITERION`.

## Excluded blanket sets

### GS-RKM-C014

Shared documentary identity does not supply one specialization criterion for documentary subkinds and an evidential role. Retain every subtype edge; do not invent a replacement set for all subkinds.

### GS-RKM-C047

Retain the separate, disjoint and incomplete AgentKinds set; responsible and authorizing participation must not compete with Person/Organization classification.

---

Package v0.3.9 · scientific model 0.3.2 · task profile 0.1.0 · reader 0.4.9 · [Source](https://github.com/ArazSaieArasi3/riskium/blob/ce0baefa3495d1bc3b42f56ad578154d5bc4f178/documentation/0.4.9/reader/Set-policy.md) · [Equivalent Pages page](https://arazsaiearasi3.github.io/riskium/current/concepts/Set-policy.html) · [Repository](https://github.com/ArazSaieArasi3/riskium) · [Wiki Home](Home)
