# Security Architecture & Baseline Engineering Reference (SABER) — Outline

See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

The outline is split into one file per domain, grouped here by pillar:

**Protect**
- `full-stack-security-design-framework-outline-identity.md`
- `full-stack-security-design-framework-outline-device-and-infrastructure.md`
- `full-stack-security-design-framework-outline-network-and-environment.md`
- `full-stack-security-design-framework-outline-application.md`
- `full-stack-security-design-framework-outline-artificial-intelligence.md`
- `full-stack-security-design-framework-outline-data.md`

**Operate**
- `full-stack-security-design-framework-outline-detection.md`
- `full-stack-security-design-framework-outline-response.md`
- `full-stack-security-design-framework-outline-recovery.md`

**Manage**
- `full-stack-security-design-framework-outline-governance.md`
- `full-stack-security-design-framework-outline-risk.md`
- `full-stack-security-design-framework-outline-compliance.md`

issue-tracker hierarchy:

- initiative
    - initiative
        - epic
            - story
                - task

Concretely, this is realized as:

- pillar (protect / operate / manage)
    - domain
        - capability
            - outcome (leaf/story)
                - activity

## Cross-pillar and cross-layer annotation convention

Outcomes reference related outcomes in other pillars, other domains, or other layers of the same domain using a narrative parenthetical, e.g. `secrets continuous monitoring (secrets-consumption/rotation layer; complements data pillar vault-infrastructure monitoring)` or `data provenance verification (inherited from data pillar)`. This convention spans file boundaries at both the pillar and domain level: a reference to "network pillar" or "data pillar" points to the corresponding domain file the same way a reference to "the Identity domain" or "the Response domain" does, not a section within the same file. Preserve this style rather than duplicating full definitions across files.

The `[A]` (Automate) and `[V]` (Visualize) bracket tags mark cross-cutting discipline coverage per outcome, independent of the narrative annotation convention above. See the introduction document for tagging criteria.
