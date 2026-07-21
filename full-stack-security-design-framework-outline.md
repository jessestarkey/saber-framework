# Full Stack Security Design Framework (FSSDF) — Outline

See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar sub-domains, document conventions, and the control mapping and item metadata methodologies.

The outline is split into one file per pillar:

- `full-stack-security-design-framework-outline-protect.md` — identity, endpoint, network, application, model, data
- `full-stack-security-design-framework-outline-operate.md` — detect, respond, recover
- `full-stack-security-design-framework-outline-manage.md` — governance, risk, compliance

issue-tracker hierarchy:

- initiative
    - initiative
        - epic
            - story
                - task

Concretely, this is realized as:

- pillar (protect / operate / manage)
    - category
        - subcategory
            - item (leaf/story)
                - task

## Cross-pillar and cross-layer annotation convention

Items reference related items in other pillars or other layers of the same pillar using a narrative parenthetical, e.g. `secrets continuous monitoring (secrets-consumption/rotation layer; complements data pillar vault-infrastructure monitoring)` or `data provenance verification (inherited from data pillar)`. This convention now spans file boundaries: a reference to "network pillar" or "data pillar" points to the corresponding pillar file, not a section within the same file. Preserve this style rather than duplicating full definitions across files.

The `[A]` (Automate) and `[V]` (Visualize) bracket tags mark cross-cutting capability coverage per item, independent of the narrative annotation convention above. See the introduction document for tagging criteria.
