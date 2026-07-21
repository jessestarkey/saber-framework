# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a documentation-only repository, not a codebase. There is no build, lint, or test tooling — the entire deliverable is a single markdown outline:

- `full-stack-security-design-framework-outline.md` — the security design framework itself
- `OpenSSF_MLSecOps_Whitepaper.pdf` — reference material informing the `model` pillar (ML/AI security)

Work here consists of editing and extending the outline document, not writing or running code.

## Purpose and audience

The framework is authored by the ISSE SETA, translating NIST RMF requirements (as scoped by the AO) into an implementable security architecture. Performer engineers use it to derive their issue-tracker implementations (epics, stories, tasks) — it is **not** the RMF requirements traceability artifact itself; that's maintained separately. Keep this distinction in mind when editing: content here should read as an implementable architecture, not as a compliance-traceability document.

## Document structure and conventions

The outline uses nested markdown bullets to express a fixed hierarchy that maps to a generic issue-tracker hierarchy (Jira, Azure DevOps, Linear, GitLab, etc. all use an equivalent structure):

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
- The three top-level pillars are `protect`, `operate`, and `manage` — all three are fully fleshed out into categories/subcategories/items/tasks.
- **Cross-cutting capabilities (Automate, Visualize) are tagged, not structured.** Per the framework's POMAV model, `A` (Automate) and `V` (Visualize) are cross-cutting capabilities that never get their own initiatives/epics/stories/tasks. Instead, a trailing bracket tag — `[A]` or `[V]` — is appended directly to the text of an existing leaf item/task that embodies that capability. This is a distinct convention from the narrative parenthetical annotations (e.g. `(complements Y pillar's Z)`) — don't conflate the two. Criteria: `[A]` applies to any pipeline-integrated/tool-driven scan, gate, check, or automated-enforcement action that replaces manual human review/effort (a broad, substance-based test — not just literal "automated" wording), or a named automation-engineering practice (policy-as-code, pipeline-as-code, AI-powered, etc.); deliberately excludes human-led activities (e.g. penetration testing, red teaming) and generic config/definition tasks. `[V]` applies only to items with explicit dashboard/view/visualization wording (a narrower, wording-based test). New gap-fill content for either capability should be added as a task under an existing story, never as a new story.
- **Item metadata methodology.** The document has a "Item Metadata Methodology" section (before the `# Outline` header) defining a 12-field schema every leaf item/task is expected to carry once populated and carried into an issue tracker: Description, Control Type, Cross-Cutting Capability, Deployment Type, Affected Components, Security Impact, Maturity Model, ConMon Activity, Level of Effort, Cost, Time Estimation, Supplemental Guidance. NIST control mapping is deliberately excluded from this schema (owned by the separately-maintained RMF traceability artifact). An `Implementation Schedule` appendix is planned as a future program-level phasing view built from this metadata, not a per-item field. Populating these fields across existing leaf items is a distinct, not-yet-started follow-on effort — don't assume it's done.

## Working style for this repo

- Changes are typically discussed and reasoned about category-by-category (e.g., "what are your thoughts on the 4 categories under identity?") before edits are made — treat requests to review a section as a discussion first, not an immediate edit, unless asked to make changes.
- When proposing additions or restructuring, check for consistency with sibling categories already in the outline (naming style, granularity, lifecycle-stage framing) before introducing new patterns.
