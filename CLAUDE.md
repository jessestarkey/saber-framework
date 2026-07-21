# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a documentation-only repository, not a codebase. There is no build, lint, or test tooling — the deliverable is a set of markdown documents:

- `full-stack-security-design-framework-introduction-detailed.md` — the NIST-SP-styled introduction: framework purpose, the POMAV model, pillar sub-domains, document conventions, the control mapping and item metadata methodologies, and a References section (external standards/documents this framework is grounded in, e.g. JSIG, NIST SP 800-53, NIST CSF, FIPS 199, CNSSI 1253, OSCAL, DoW Zero Trust, DoW Enterprise DevSecOps Reference Design, Microsoft Cloud Security Benchmark v2, MLSecOps Whitepaper). Sections currently run 1-7 (Overview [Purpose, Scope, Audience], Relationship to RMF [RMF Step 2: Select, Missing RMF Step 2.5: Design, RMF Step 3: Implement], The POMAV Model, Pillar Sub-Domains In Depth, Control Mapping Methodology, Item Metadata Methodology, References) — there is no standalone Terminology/Acronyms section or GRC Engineering section; both were deliberately removed as redundant with content stated elsewhere. Section 2 (Relationship to RMF) frames JSIG's AO/SCA-tailored requirements process as RMF's Step 2 (Select) and the Security Implementation Plan as RMF's Step 3 (Implement), positioning the FSSDF itself as the missing "Step 2.5: Design" between them; JSIG remains the operative mechanism throughout, RMF is the scaffold used to explain where the FSSDF sits. A previously-existing concise sibling introduction file was deleted; this detailed file is now the sole introduction document.
- `full-stack-security-design-framework-outline.md` — index/manifest for the outline: the issue-tracker hierarchy legend, the cross-pillar annotation convention, and links to the three pillar files below. It no longer contains the tree itself.
- `full-stack-security-design-framework-outline-protect.md` — the protect pillar tree (identity, endpoint, network, application, model, data)
- `full-stack-security-design-framework-outline-operate.md` — the operate pillar tree (detect, respond, recover)
- `full-stack-security-design-framework-outline-manage.md` — the manage pillar tree (governance, risk, compliance)
- `OpenSSF_MLSecOps_Whitepaper.pdf` — reference material informing the `model` pillar (ML/AI security)

Work here consists of editing and extending these documents, not writing or running code.

## Purpose and audience

The framework is authored by the SETA ISSE, who translates the requirements JSIG establishes (as scoped by the AO) into an implementable security architecture, tailored to their specific program. The SETA ISSE is the FSSDF's primary audience; they work with performer engineers to derive an issue-tracker Implementation Plan (epics, stories, tasks) from that tailored architecture. The FSSDF is **not** the JSIG requirements traceability artifact itself; that's maintained separately. Each leaf item does record which NIST SP 800-53 control(s) it addresses (see the Control Mapping Methodology, full-stack-security-design-framework-introduction-detailed.md §5), but this reflects design intent, not compliance evidence — implementation narratives, assessment results, and control status remain part of the separately-maintained traceability artifact. Keep this distinction in mind when editing: content here should read as an implementable architecture, not as a compliance-traceability document. Note: refer to the framework as "the FSSDF" (a direct object, like "the RMF"), not bare "FSSDF."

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
- **Leaf items are the actual controls/deliverables.** These are what the SETA ISSE, working with performer engineers, turns into stories/tasks for the Implementation Plan. Category and subcategory levels exist purely for organization.
- Cross-pillar inheritance is called out inline when it happens, e.g. `data provenance verification (inherited from data pillar)` under the `model` pillar — preserve this annotation style rather than duplicating full definitions across pillars.
- Plan-type deliverables are named consistently with a trailing acronym in parens, e.g. `account management plan (amp)`, `configuration management plan (cmp)`, `key management plan (kmp)`, `incident response plan (irp)`, `contingency plan (cp)`. Follow this pattern for any new plan-type deliverables.
- The three top-level pillars are `protect`, `operate`, and `manage` — all three are fully fleshed out into categories/subcategories/items/tasks.
- **Cross-cutting capabilities (Automate, Visualize) are tagged, not structured.** Per the framework's POMAV model, `A` (Automate) and `V` (Visualize) are cross-cutting capabilities that never get their own initiatives/epics/stories/tasks. Instead, a trailing bracket tag — `[A]` or `[V]` — is appended directly to the text of an existing leaf item/task that embodies that capability. This is a distinct convention from the narrative parenthetical annotations (e.g. `(complements Y pillar's Z)`) — don't conflate the two. Criteria: `[A]` applies to any pipeline-integrated/tool-driven scan, gate, check, or automated-enforcement action that replaces manual human review/effort (a broad, substance-based test — not just literal "automated" wording), or a named automation-engineering practice (policy-as-code, pipeline-as-code, AI-powered, etc.); deliberately excludes human-led activities (e.g. penetration testing, red teaming) and generic config/definition tasks. `[V]` applies only to items with explicit dashboard/view/visualization wording (a narrower, wording-based test). New gap-fill content for either capability should be added as a task under an existing story, never as a new story.
- **Control mapping methodology.** `full-stack-security-design-framework-introduction-detailed.md` §5 ("Control Mapping Methodology") defines how leaf items are traced to the NIST SP 800-53 control catalog: baseline selection (from security categorization) → AO tailoring/overlays under JSIG → control-to-item mapping (`AC-2(1) (full)`-style notation) → gap identification for tailored controls with no corresponding leaf item. This mapping reflects design intent; it does not replace the separately-maintained JSIG traceability artifact's evidentiary record.
- **Item metadata methodology.** `full-stack-security-design-framework-introduction-detailed.md` §6 ("Item Metadata Methodology") defines a 13-field schema, split between story-level fields (Description, NIST Control Mapping, Deployment Type, Affected Components, Security Impact, Supplemental Guidance) and task-level fields (Control Type, Cross-Cutting Capability, Maturity Model, ConMon Activity, Level of Effort, Cost, Time Estimation — Description and Supplemental Guidance apply at both levels), every leaf item/task is expected to carry once populated and carried into an issue tracker. An `Implementation Schedule` appendix is planned as a future program-level phasing view built from this metadata, not a per-item field. Populating these fields across existing leaf items is a distinct, not-yet-started follow-on effort — don't assume it's done.

## Working style for this repo

- Changes are typically discussed and reasoned about category-by-category (e.g., "what are your thoughts on the 4 categories under identity?") before edits are made — treat requests to review a section as a discussion first, not an immediate edit, unless asked to make changes.
- When proposing additions or restructuring, check for consistency with sibling categories already in the outline (naming style, granularity, lifecycle-stage framing) before introducing new patterns.
