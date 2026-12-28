# SABER Framework

[![SABER Quarto Export](https://github.com/jessestarkey/saber-framework/actions/workflows/build-quarto.yml/badge.svg)](https://github.com/jessestarkey/saber-framework/actions/workflows/build-quarto.yml)

Source for the **Security Architecture & Baseline Engineering Reference (SABER) Framework**, a security architecture and design framework for DoW programs operating in IL5, IL6, and higher classification environments, whether authorized under DoD RMF (DoDI 8510.01), the Joint Special Access Program Implementation Guide (JSIG), or ICD 503. It translates a program's AO-approved, NIST SP 800-53 Rev 5 requirements into an implementable security architecture, organized around the POMAV model (Protect, Operate, Manage, Automate, Visualize).

SABER is an independent personal project. It is not affiliated with, or produced for, any employer, customer, or government program, and it is built entirely from public standards and guidance.

This is a documentation-only repository with no application code. Its only build step is the Quarto workflow described below, which renders the markdown into a PDF and DOCX book.

## Contents

- `framework/`: the SABER itself, a self-contained Quarto book project. Its chapters are `index.md` and `01-saber-intro.md` through `14-saber-conclusion.md`, in reading order, beside the project's `_quarto.yml`, `saber-reference-doc.docx`, and `_extensions/`. The introduction covers the framework's purpose, its relationship to RMF, the POMAV model, and the control mapping and metadata methodologies. Files `02` through `13` are the twelve focus areas: Identity, Device and Infrastructure, Network and Environment, Application, Artificial Intelligence, and Data under Protect, Detection, Response, and Recovery under Operate, and Governance, Risk, and Compliance under Manage.
- `templates/`: fill-in templates for the plan-type deliverables and authorization documents the framework names (SADD, CCSD, SSP, Security Implementation Plan, SIA record, and each governing plan such as the AMP, CMP, KMP, IRP, and CP). Each template traces its sections to the SABER outcome and activity IDs it implements.
- `SABER-ARTIFACT-INVENTORY.md`: an author-facing inventory of every concrete artifact the framework names, used to build the templates. It is not part of the rendered book.
- `SABER-Framework-Overview.pptx`: a companion slide deck of about 30 minutes that surveys the framework, from its RMF relationship and POMAV model through the focus areas, methodologies, worked examples, and references.

`CLAUDE.md` documents the repository's structure and editing conventions in full.

## Building

Rendering requires [Quarto](https://quarto.org), [TinyTeX](https://quarto.org/docs/output-formats/pdf-basics.html) (`quarto install tinytex`), and [`mmdc`](https://github.com/mermaid-js/mermaid-cli) (`npm install -g @mermaid-js/mermaid-cli`) on `PATH`. From the repo root:

```
quarto render framework
```

produces `saber-framework.pdf` and `saber-framework.docx` in `framework/_book/`. GitHub Actions renders both on any push to `main` that touches `framework/`, and on manual dispatch, and uploads them as a `SABER-Package` artifact on the workflow run. Version branches don't trigger a render, which saves Actions minutes.

## License and Reuse

The SABER, its templates, and the other documents in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them for any purpose, including commercially, if you credit the SABER Framework, link to the license, and say what you changed. [`LICENSE`](LICENSE) states the terms and the exception below.

The vendored Quarto diagram filter in `framework/_extensions/pandoc-ext/diagram/` is the [pandoc-ext/diagram](https://github.com/pandoc-ext/diagram) project, under the MIT License in that folder.

`Securing-Agentic-Applications-v2.pdf` is the OWASP GenAI Security Project's [Securing Agentic Applications Guide](https://genai.owasp.org/resource/securing-agentic-applications-v2/), version 2.0, redistributed unmodified under the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license it carries. It informs the Identity focus area's AI Agent Identities and the agentic Model Serving outcomes.

The framework cites the [OpenSSF MLSecOps whitepaper](https://openssf.org/resources/visualizing-secure-mlops-mlsecops-a-practical-guide-for-building-robust-ai-ml-pipeline-security/) as reference material for the Artificial Intelligence focus area. Read it from OpenSSF's site, since this repository does not redistribute it.

[KESTREL](https://github.com/jessestarkey/Kestrel) is a notional program that applies the SABER end to end, from its SADD through implementation, evidence, and authorization.

## Authorship

The framework's structure, decisions, and content were directed by the author. Prose throughout the document was drafted with AI assistance, and all content was reviewed and approved by the author prior to publication. Questions and suggestions are welcome through the repository's issues, or by contacting the author on GitHub ([@jessestarkey](https://github.com/jessestarkey)).
