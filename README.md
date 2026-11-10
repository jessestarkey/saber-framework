# SABER Framework

[![SABER Quarto Export](https://github.com/jessestarkey/saber-framework/actions/workflows/build-quarto.yml/badge.svg)](https://github.com/jessestarkey/saber-framework/actions/workflows/build-quarto.yml)

Source for the **Security Architecture & Baseline Engineering Reference (SABER) Framework**, a security architecture and design framework for DoW programs operating in IL5, IL6, and higher classification environments, whether authorized under DoD RMF (DoDI 8510.01), the Joint Special Access Program Implementation Guide (JSIG), or ICD 503. It translates a program's AO-approved, NIST SP 800-53 Rev 5 requirements into an implementable security architecture, organized around the POMAV model (Protect, Operate, Manage, Automate, Visualize).

This is a documentation-only repository. There is no application code; the only build step is the Quarto workflow described below, which renders the markdown source into a PDF and DOCX book.

## Contents

- `index.md` and `framework/01-saber-intro.md` through `framework/14-saber-conclusion.md` — the book's chapters, in reading order. `framework/01-saber-intro.md` covers the framework's purpose, its relationship to RMF, the POMAV model, and the control-mapping and metadata methodologies; `02` through `13` are the twelve pillar domains (Identity, Device and Infrastructure, Network and Environment, Application, Artificial Intelligence, and Data under Protect; Detection, Response, and Recovery under Operate; Governance, Risk, and Compliance under Manage).
- `templates/` — fill-in templates for the plan-type deliverables and authorization documents the framework names (SADD, CCSD, SSP, Security Implementation Plan, SIA record, and each governing plan such as the AMP, CMP, KMP, IRP, and CP). Each template traces its sections to the SABER outcome and activity IDs it implements.
- `SABER-ARTIFACT-INVENTORY.md` — an author-facing inventory of every concrete artifact the framework names, used to build the templates. It is not part of the rendered book.
- `SABER-Framework-Overview.pptx` — a companion ~30-minute slide deck covering the framework at a survey level: overview, RMF relationship, POMAV, pillar domains with diagrams, the control-mapping and metadata methodologies, worked examples, and references.
- `_quarto.yml`, `saber-reference-doc.docx`, `_extensions/` — the Quarto book project configuration, the Word styling template, and the vendored diagram-rendering filter.

See `CLAUDE.md` for the full documentation of this repository's structure and editing conventions.

## Building

Rendering requires [Quarto](https://quarto.org), [TinyTeX](https://quarto.org/docs/output-formats/pdf-basics.html) (`quarto install tinytex`), and [`mmdc`](https://github.com/mermaid-js/mermaid-cli) (`npm install -g @mermaid-js/mermaid-cli`) on `PATH`. From the repo root:

```
quarto render
```

produces `saber-framework.pdf` and `saber-framework.docx` in `_book/`. GitHub Actions renders both automatically on any push that touches a build-relevant file, and the results are uploaded as a downloadable `SABER-Package` artifact on the corresponding workflow run.

## Access and Usage

The framework's structure, decisions, and content were directed by the author. Prose throughout the document was drafted with AI assistance, and all content was reviewed and approved by the author prior to publication.

This framework and its source material are for internal program use only. To request direct access to the source repository, for self-use, adaptation, or edits, reach out to the author on GitHub ([@jessestarkey](https://github.com/jessestarkey)).
