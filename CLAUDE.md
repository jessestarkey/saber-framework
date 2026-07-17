# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a documentation-only repository, not a codebase. There is no build, lint, or test tooling — the entire deliverable is a single markdown outline:

- `full-stack-security-design-framework-outline.md` — the security design framework itself
- `OpenSSF_MLSecOps_Whitepaper.pdf` — reference material informing the `model` pillar (ML/AI security)

Work here consists of editing and extending the outline document, not writing or running code.

## Purpose and audience

The framework is authored by the ISSE SETA, translating NIST RMF requirements (as scoped by the AO) into an implementable security architecture. Performer engineers use it to derive their Jira implementations (epics, stories, tasks) — it is **not** the RMF requirements traceability artifact itself; that's maintained separately. Keep this distinction in mind when editing: content here should read as an implementable architecture, not as a compliance-traceability document.

## Document structure and conventions

The outline uses nested markdown bullets to express a fixed hierarchy that maps to Jira:

```
initiative > epic > story > task
```

Concretely, this is realized as:

```
pillar (protect / operate / manage)
  category
    subcategory
      item (leaf)
```

Key conventions to preserve when editing:

- **Stage/category names are lifecycle-phase labels, not literal manifests.** A name like "development and continuous integration" or "continuous training" mirrors industry lifecycle conventions (à la CI/CD) — it does not imply that only CI-sounding content belongs there. The concrete controls and deliverables live at the leaf (item) level, not in the parent category name. Don't over-index on making a category name literally describe every child item.
- **Leaf items are the actual controls/deliverables.** These are what performer engineers turn into stories/tasks. Category and subcategory levels exist purely for organization.
- Cross-pillar inheritance is called out inline when it happens, e.g. `data provenance verification (inherited from data pillar)` under the `model` pillar — preserve this annotation style rather than duplicating full definitions across pillars.
- Plan-type deliverables are named consistently with a trailing acronym in parens, e.g. `account management plan (amp)`, `configuration management plan (cmp)`, `key management plan (kmp)`, `incident response plan (irp)`, `contingency plan (cp)`. Follow this pattern for any new plan-type deliverables.
- The three top-level pillars currently are `protect`, `operate`, and `manage`. `protect` and `operate` are fully fleshed out into categories/subcategories/items; `manage` is currently a stub (governance, risk, compliance) — expect it to be expanded the same way.

## Working style for this repo

- Changes are typically discussed and reasoned about category-by-category (e.g., "what are your thoughts on the 4 categories under identity?") before edits are made — treat requests to review a section as a discussion first, not an immediate edit, unless asked to make changes.
- When proposing additions or restructuring, check for consistency with sibling categories already in the outline (naming style, granularity, lifecycle-stage framing) before introducing new patterns.
