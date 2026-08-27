# Security Architecture & Baseline Engineering Reference (SABER) Framework — Conventions

See `01-saber-intro.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

## Cross-pillar and cross-layer annotation convention

Outcomes reference related outcomes in other pillars, other domains, or other layers of the same domain using a narrative parenthetical, e.g. `secrets continuous monitoring (secrets-consumption/rotation layer; complements data pillar vault-infrastructure monitoring)` or `data provenance verification (inherited from data pillar)`. This convention spans file boundaries at both the pillar and domain level: a reference to "network pillar" or "data pillar" points to the corresponding domain file the same way a reference to "the Identity domain" or "the Response domain" does, not a section within the same file. Preserve this style rather than duplicating full definitions across files.

The `[A]` (Automate) and `[V]` (Visualize) bracket tags mark cross-cutting discipline coverage per outcome, independent of the narrative annotation convention above. See the introduction document for tagging criteria.
