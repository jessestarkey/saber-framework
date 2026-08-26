# Full Stack Security Design Framework (FSSDF) — Outline

See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

The outline is split into one file per pillar:

- `full-stack-security-design-framework-outline-protect.md` — identity, endpoint, network, application, model, data
- `full-stack-security-design-framework-outline-operate.md` — detection, response, recovery
- `full-stack-security-design-framework-outline-manage.md` — governance, risk, compliance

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

Outcomes reference related outcomes in other pillars or other layers of the same pillar using a narrative parenthetical, e.g. `secrets continuous monitoring (secrets-consumption/rotation layer; complements data pillar vault-infrastructure monitoring)` or `data provenance verification (inherited from data pillar)`. This convention now spans file boundaries: a reference to "network pillar" or "data pillar" points to the corresponding pillar file, not a section within the same file. Preserve this style rather than duplicating full definitions across files.

The `[A]` (Automate) and `[V]` (Visualize) bracket tags mark cross-cutting discipline coverage per outcome, independent of the narrative annotation convention above. See the introduction document for tagging criteria.
