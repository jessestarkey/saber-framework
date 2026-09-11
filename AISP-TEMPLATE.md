# AI/ML Security Plan (AISP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's AI/ML Security Plan per the SABER framework (`saber-framework` repo, `AI-10.1`) — the Artificial Intelligence domain's governing secure-development plan-type deliverable. Scoping, Requirements, and Design; Development and Continuous Integration; Continuous Certification to Field; and Operations and Continuous Monitoring each hand their standards, criteria, and policy determinations to this single document rather than leaving them scattered across their own outcomes; this template's five capability sections (below) are exactly the AISP Document Outline in `SABER-ARTIFACT-INVENTORY.md`, carried over item for item. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **What this document is, and is not:**
> - **Not a compliance-verification report.** Unlike the Identity domain's AMP, this plan has no dedicated verification outcome of its own: Continuous Certification to Field's Model Card, Consolidated Validation Report, and Risk Acceptance and Approval Log already check each candidate model against what this plan documents, before it is certified. Don't duplicate that checking function here — this document states the standard, those outcomes verify conformance to it.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which model architectures/vendors are eligible, what the robustness acceptance thresholds are, what the disposal policy requires per asset class — not the specific scanning tool, gate product, or pipeline that enforces it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Artificial Intelligence domain outcome narratives point here for standard specifics rather than restating them — "see AISP `AI-1.7`: AI Threat Modeling for the full threat taxonomy," not a second copy of it. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `SA-15 (partial)` (`AI-10.1`) — claimed for the control's periodic-review clause, reviewing the program's complete documented secure-development process, standards, and tools as one package on a fixed cadence, a review only possible once the individual determinations behind it are consolidated here. The contributing outcomes each hold their own disjoint SA-15 (partial) slice for their own individual determination alone (AI-Specific Threat Taxonomy Adoption, Approved AI Component Catalog, Reproducibility Validation, Robustness Acceptance Criteria and Testing Scope Definition's more specific SA-15(1), and Approved Optimization Technique Catalog); this plan's claim is disjoint by clause from all of them, disjoint by population from the Application domain's own equivalent claim under the ASP, and carried by AISP Periodic Review and Revision (`AI-10.1.3`), not by AISP Development and Authoring (`AI-10.1.1`) or AISP Review and Approval (`AI-10.1.2`), neither of which carries an independent mapping. CM-9, PL-2, and SA-3 are explicitly declined — held instead by the Device and Infrastructure domain's CMP, the SSP, and the sibling AI Use Case Intake and Onboarding outcome, respectively.
>
> **A note on citation granularity.** This document's reusable unit is the *activity*, not its parent outcome — each item in the five capability sections below traces to one specific activity, cited at that granularity. Like the ASP, the AISP is a very recent addition to the framework and was barely referenced outside its own governing outcome before this template was built: every one of the 18 items below has had an explicit "document this in the AISP" clause added to its own Description in `06-saber-artificial-intelligence.md` as part of constructing this template and the matching AISP Document Outline — see that outline in `SABER-ARTIFACT-INVENTORY.md` for the full methodology, including which items `AI-10.1` names directly, which were found by shape-matching, which were recovered from activities that already contained the needed content blended with per-instance execution, and which three (an entire outcome plus one sibling activity) were caught on a later, independent re-sweep of the domain.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| AISP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Artificial Intelligence domain ISSE / PMO ISSE, with ML engineering and platform leads]` |
| Approved By | `[the accountable authority per AI-10.1.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Artificial Intelligence domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`AI-10.1.1`) kept current by Periodic Review and Revision (`AI-10.1.3`) thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this AISP consolidates the AI use-case intake and onboarding standards, privacy and differential-privacy/anonymization requirements, model architecture/vendor selection criteria, approved AI component catalog and its intake process, robustness requirements and acceptance criteria/testing scope, AI-specific threat taxonomy, OT-adjacent AI governance policy and boundary isolation architecture, training-infrastructure misconfiguration policy, misuse/abuse case scenarios, third-party model API data governance, certification risk-scoring model, approved optimization technique catalog, and model disposal policy produced across the Artificial Intelligence domain's five capabilities (AI-1, AI-4, AI-6, AI-8, AI-9) into a single governing document for [program name], giving scoping, engineering, certification, and operations activities one referenceable source.]`

**Note on section identity:** the five capability sections below (`AI-1`, `AI-4`, `AI-6`, `AI-8`, `AI-9`) are the AISP Document Outline's own five capability branches (`SABER-ARTIFACT-INVENTORY.md`), carried over by capability code, so each heading matches the outcome and activity headings nested beneath it — and matches the outline's own headings node for node. `AI-2` (Data Engineering), `AI-3` (Experimentation), `AI-5` (Continuous Training), and `AI-7` (Validation and Continuous Delivery) contribute nothing to this plan and have no section here. The other sections in this template — Purpose and Scope above, and Approval and Periodic Review and Revision below — are this template's own front and back matter, not part of the outline, and carry no code for the same reason.

---

## `AI-1`: Scoping, Requirements, and Design

> Ten items, grouped under the seven outcomes they trace to.

### `AI-1.1`: AI Use Case Intake and Onboarding

#### `AI-1.1.1`: Intake Request Submission and Initial Use-Case Registration

`[The single submission path through which a data scientist or product owner proposes a new ML use case or a materially new use of a model the program already fields — and the required fields the intake form captures: the decision the model is meant to support, the named model owner and program sponsor, and the expected delivery timeline.]`

#### `AI-1.1.2`: Self-Reported AI Risk and Data Profile Questionnaire

`[The fixed content of the short questionnaire every requesting team answers at intake, covering the data sources and personal information the use case expects to consume, whether the model is trained from scratch, fine-tuned, or obtained externally, who can reach the inference interface, and whether the output is advisory or acted on automatically.]`

### `AI-1.2`: Privacy Requirements Definition

#### `AI-1.2.1`: Privacy Requirement Derivation from Data Classification and Regulatory Scope

`[Which regulatory regimes and data categories apply to the datasets and inference inputs in scope, and the numbered set of privacy requirements the ML system must satisfy, derived from the Data domain's assigned classifications.]`

#### `AI-1.2.2`: Differential Privacy/Anonymization Requirement Definition

`[Which de-identification technique applies to each data category in scope — removal/masking of direct identifiers, generalization, or differential privacy — and the parameters and utility floor the chosen technique has to meet.]`

### `AI-1.3`: Model Selection and Justification

#### `AI-1.3.1`: Model Architecture/Vendor Selection Criteria Definition

`[The security criteria a model architecture, vendor, or pretrained checkpoint must satisfy to be eligible before candidates are shortlisted — disclosed training data, licensing terms, update and support commitments, and the evidence the producer is willing to provide.]`

### `AI-1.4`: Approved AI Component Catalog

#### `AI-1.4.1`: AI Component Vetting Criteria and Catalog Publication

`[The vetting criteria for each component category — provenance/CVE history/MITRE ATLAS results for a publisher, provenance/classification/trust determination for a dataset, CVE status/hash verification/maintenance activity for a library — and the access-controlled, authoritative catalog location linked from the model registry, SBOM documentation, and intake workflow.]`

#### `AI-1.4.4`: New Component Request Process

`[The path by which a team requests a new publisher, dataset, or library for the catalog: required fields (component name/category, use case, vetting evidence, business justification), the review steps and their SLA, and the catalog/SBOM update on approval.]`

### `AI-1.6`: Robustness Requirements Definition

#### `AI-1.6.1`: Robustness Requirement Derivation from Threat Model and Use Case Criticality

`[The robustness properties the model must exhibit, derived from the threats AI Threat Modeling identified and from an assessment of how much the mission depends on the model's output being correct.]`

#### `AI-1.6.2`: Robustness Acceptance Criteria and Testing Scope Definition

`[The measurable thresholds a model must meet under adversarial perturbation, distribution shift, and degraded input, and the attack classes, perturbation budgets, and datasets robustness testing has to cover.]`

### `AI-1.7`: AI Threat Modeling

#### `AI-1.7.1`: AI-Specific Threat Taxonomy Adoption

`[The adopted threat taxonomy covering AI-specific attack classes — training data poisoning, model extraction, adversarial examples, membership and attribute inference, model supply chain compromise — and what a completed AI threat model must contain.]`

### `AI-1.8`: OT and Safety-Critical AI Governance

#### `AI-1.8.1`: OT-Adjacent AI Prohibited Use Case Policy

`[The AI use cases prohibited outright in or adjacent to an OT environment — autonomous safety decisions, autonomous mission-critical control, unsupervised OT process changes among them — and the routing of any matching use case to rejection under the AI/ML Governance Review Board's decision workflow.]`

#### `AI-1.8.3`: AI/OT Boundary Isolation Architecture

`[The architecture separating AI decision-making functions from OT control paths, such that no path exists by which an AI system's output reaches an actuator without first passing through a human-authorized mediation point, with a boundary diagram and required ISSO/OT security lead sign-off before fielding.]`

---

## `AI-4`: Development and Continuous Integration

> Two items, grouped under the two outcomes they trace to.

### `AI-4.8`: Training Infrastructure IaC Scanning

#### `AI-4.8.2`: Misconfiguration Policy Baseline and Gating

`[The policy rules expressing the program's approved training-platform configuration, the severity at which a template change is blocked rather than reported, and each accepted deviation with its expiry.]`

### `AI-4.11`: Training Pipeline Misuse/Abuse Case Testing

#### `AI-4.11.1`: Misuse/Abuse Case Scenario Definition

`[The concrete abuse scenarios, drawn from the ML threat model's findings, that apply to the program's own training pipeline — the attacker's position, the action attempted, and the result that would count as a failure, for each scenario.]`

---

## `AI-6`: Model Serving

> One item, under the one outcome it traces to.

### `AI-6.3`: Third-Party/Foundation Model API Dependency Governance

#### `AI-6.3.1`: Third-Party Model API Data Governance

`[Which data classifications, personal information categories, and mission content may be transmitted to each vendor-hosted model API, and the residency, retention, deletion, and training-use terms the vendor is contractually held to for that content.]`

---

## `AI-8`: Continuous Certification to Field (CCTF)

> Two items, grouped under the two outcomes they trace to.

### `AI-8.5`: Deployment Risk Threshold Evaluation

#### `AI-8.5.1`: Risk Scoring Model Definition

`[How the results of this domain's robustness, jailbreak, injection, poisoning, out-of-distribution, and privacy-attack suites, the open red team findings, and the disclosed model card limitations are normalized and weighted into one score for a candidate model version.]`

### `AI-8.8`: Model Optimization Governance

#### `AI-8.8.1`: Approved Optimization Technique Catalog

`[Each optimization technique the program permits — quantization, pruning, distillation among them — with its use cases, known trade-offs, quality-impact risks, and security implications, the requirement for ISSO and governance board approval before an unlisted technique may be applied, and the at-least-annual catalog review.]`

---

## `AI-9`: Operations and Continuous Monitoring

> One item, under the one outcome it traces to.

### `AI-9.8`: Model Decommissioning and Disposal

#### `AI-9.8.1`: Model Disposal Policy and Vendor Coordination Requirements

`[The disposal or destruction method required for each asset class a fielded model accumulates — weights, training data, embeddings, inference logs, cryptographic keys, SBOM records — by classification, and the contractual notification, deletion confirmation, and evidence-retention requirements held over vendor-hosted or third-party API models.]`

---

## Approval

> Per AISP Review and Approval (`AI-10.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the domain's five contributing capabilities whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per AISP Periodic Review and Revision (`AI-10.1.3`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the program's ML threat landscape
- A change to the approved-component or approved-optimization criteria
- A change to the robustness testing scope
- A change to a governing requirement
- A material finding from Continuous Certification to Field's Model Card, Consolidated Validation Report, or Risk Acceptance and Approval Log that indicates this plan no longer matches actual model posture
