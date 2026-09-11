# AI/ML Security Plan (AISP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's AI/ML Security Plan per the SABER framework (`saber-framework` repo, `AI-10.1`) — the Artificial Intelligence domain's governing secure-development plan-type deliverable. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 18 activities route into the AISP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **8 thematic sections** by subject instead of by which SABER capability produced them. It also pulls **1 activity that is reference data, not policy prose** — the approved optimization technique catalog — into its own appendix, the same split `AMP-TEMPLATE.md` and `ASP-TEMPLATE.md` use. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **What this document is, and is not:**
> - **Not the home for OT-adjacent AI's prohibited-use-case policy.** That categorical "never" list — autonomous safety decisions, autonomous mission-critical control, unsupervised OT process changes — is a governance boundary the AI/ML Governance Review Board enforces at intake, not an engineering standard. It lives in the AI/ML Governance Charter's Review Board section instead; this plan carries only the risk-assessment gate and the boundary architecture that apply once a use case has already passed that gate.
> - **Not a compliance-verification report.** Unlike the Identity domain's AMP, this plan has no dedicated verification outcome of its own: Continuous Certification to Field's Model Card, Consolidated Validation Report, and Risk Acceptance and Approval Log already check each candidate model against what this plan documents, before it is certified. Don't duplicate that checking function here — this document states the standard, those outcomes verify conformance to it.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which model architectures/vendors are eligible, what the robustness acceptance thresholds are, what the disposal policy requires per asset class — not the specific scanning tool, gate product, or pipeline that enforces it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Artificial Intelligence domain outcome narratives point here for standard specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `SA-15 (partial)` (`AI-10.1`) — claimed for the control's periodic-review clause, reviewing the program's complete documented secure-development process, standards, and tools as one package on a fixed cadence, a review only possible once the individual determinations behind it are consolidated here. The contributing outcomes each hold their own disjoint SA-15 (partial) slice for their own individual determination alone; this plan's claim is disjoint by clause from all of them, disjoint by population from the Application domain's own equivalent claim under the ASP, and carried by AISP Periodic Review and Revision (`AI-10.1.3`). CM-9, PL-2, and SA-3 are explicitly declined — held instead by the Device and Infrastructure domain's CMP, the SSP, and the sibling AI Use Case Intake and Onboarding outcome, respectively.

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

`[One paragraph: this AISP consolidates the AI use-case intake and onboarding standards, privacy and differential-privacy/anonymization requirements, model architecture/vendor selection criteria, approved AI component catalog and its intake process, robustness requirements and acceptance criteria/testing scope, AI-specific threat taxonomy, the OT-adjacent AI risk-assessment gate and boundary isolation architecture, training-infrastructure misconfiguration policy, misuse/abuse case scenarios, third-party model API data governance, certification risk-scoring model, approved optimization technique catalog, and model disposal policy produced across the Artificial Intelligence domain into a single governing document for [program name], giving scoping, engineering, certification, and operations activities one referenceable source. The OT-adjacent AI *prohibited use case policy* is deliberately not restated here — it is a categorical governance boundary the AI/ML Governance Review Board enforces, and lives in the AI/ML Governance Charter instead.]`

---

## 1. Use Case Intake and Privacy Requirements

*Traces to `AI-1.1.1`, `AI-1.1.2`, `AI-1.2.1`, `AI-1.2.2`.*

`[This section names the single intake path through which a data scientist or product owner proposes a new ML use case or a materially new use of a fielded model, and lists the required intake fields: the decision or action the model supports, the named model owner and program sponsor, and the expected delivery timeline. It gives the fixed questionnaire every requesting team must answer at intake — the data sources and personal information categories the use case expects to consume, whether the model is trained from scratch, fine-tuned, or obtained externally, who and what can reach the inference interface, and whether the model's output is advisory or acted on automatically without human review. It states which regulatory regimes and data categories apply to the datasets and inference inputs in scope, and lists the numbered set of privacy requirements the ML system must satisfy, derived directly from the classifications the Data domain has assigned to that data. It also specifies, for each data category in scope, which de-identification technique applies — removal/masking, generalization, or differential privacy — along with the specific parameters (e.g., epsilon budget, generalization level) and the minimum utility floor the chosen technique must preserve.]`

---

## 2. Model Selection, Component Vetting, and Third-Party API Governance

*Traces to `AI-1.3.1`, `AI-1.4.1`, `AI-1.4.4`, `AI-6.3.1`.*

`[This section states the security criteria a model architecture, vendor, or pretrained checkpoint must meet before it is shortlisted as a candidate — disclosed training data composition, licensing terms, the vendor's update and support commitments, and the evidence the producer must be able to provide on request. It gives the vetting criteria for each component category the catalog covers: provenance, CVE history, and MITRE ATLAS results for a model publisher; provenance, classification, and trust determination for a dataset; CVE status, hash verification, and maintenance activity for a library — and names the access-controlled catalog location that the model registry, SBOM documentation, and intake workflow all link back to. It describes the process by which a team requests a new publisher, dataset, or library be added to the catalog — the fields the request must include, the review steps and SLA the request goes through, and the catalog/SBOM update that follows approval. It also states, for each vendor-hosted model API in use, which data classifications, personal information categories, and mission content are permitted to be transmitted to it, and the contractual residency, retention, deletion, and training-use terms the vendor is held to.]`

---

## 3. Robustness Requirements

*Traces to `AI-1.6.1`, `AI-1.6.2`.*

`[This section states the robustness properties the model must exhibit, derived from the threats identified in the AI threat model and from an assessment of how heavily the mission depends on the model producing correct output. It gives the measurable acceptance thresholds the model must meet under adversarial perturbation, distribution shift, and degraded or malformed input, and defines the scope of robustness testing required to demonstrate them — the attack classes covered, the perturbation budgets applied, and the datasets used.]`

---

## 4. AI Threat Modeling and Abuse Scenarios

*Traces to `AI-1.7.1`, `AI-4.11.1`.*

`[This section names the threat taxonomy the program has adopted for AI-specific attack classes — training data poisoning, model extraction, adversarial examples, membership and attribute inference, and model supply chain compromise — and specifies what a completed AI threat model must contain for each applicable class. It also lays out the concrete misuse and abuse scenarios, drawn from the ML threat model's findings, that apply to the program's own training pipeline, with each scenario stating the attacker's position, the action attempted, and the specific result that would count as a failure.]`

---

## 5. OT and Safety-Critical AI Risk Assessment and Architecture

*Traces to `AI-1.8.2`, `AI-1.8.3`.*

`[This section states the risk-assessment gate an AI capability must pass before it deploys in or adjacent to an OT environment, and on a recurring annual and trigger-driven cadence afterward — naming the triggers that force re-assessment (a material change to the OT environment, a model update or redeployment, a new OT integration point, or a red team finding touching an OT-adjacent control), the inputs the assessment must combine (the domain's existing adversarial-risk and mission-dependency findings with a current safety-impact determination from the systems-safety discipline), the escalation path for a high-risk finding (to the AI/ML Governance Review Board and the ISSO), and the requirement to link the completed assessment to the model's registry entry. It also states the architecture requirement that keeps AI decision-making separated from OT control paths, so no AI output can reach an actuator without passing through a human-authorized mediation point, and requires that this boundary be documented as a diagram and signed off by the ISSO and the OT security lead before it is fielded.]`

---

## 6. Training Infrastructure Configuration

*Traces to `AI-4.8.2`.*

`[This section defines the policy rules that express the program's approved training-platform configuration baseline, states the severity level at which a proposed template change is blocked outright rather than merely reported, and lists each accepted deviation from the baseline along with its expiration date.]`

---

## 7. Deployment Risk and Optimization Governance

*Traces to `AI-8.5.1`; the approved optimization technique catalog (`AI-8.8.1`) is in the Appendix.*

`[This section defines how the results of the domain's robustness, jailbreak, prompt-injection, data-poisoning, out-of-distribution, and privacy-attack test suites are normalized and weighted, together with any open red-team findings and the limitations disclosed in the model's model card, into a single risk score for a candidate model version, including the score's accept/block thresholds.]`

---

## 8. Model Disposal

*Traces to `AI-9.8.1`.*

`[This section specifies the disposal or destruction method required for each asset class a fielded model accumulates — weights, training data, embeddings, inference logs, cryptographic keys, and SBOM records — mapped to its classification level, and states the contractual notification, deletion-confirmation, and evidence-retention requirements the program holds over any vendor-hosted or third-party API model when that model or its associated data is disposed of.]`

---

## Appendix: Reference Catalogs

> The item below is a reusable, program-wide determination the same way the eight sections above are — but it's a structured catalog a pipeline consults, not policy a person reads, so it doesn't belong in the plan's narrative body. Maintain it as living data and reference it from here rather than transcribing it into prose.

**Approved Optimization Technique Catalog** *(`AI-8.8.1`)* — `[each optimization technique the program permits — quantization, pruning, distillation among them — with its use cases, known trade-offs, quality-impact risks, and security implications, the requirement for ISSO and governance board approval before an unlisted technique may be applied, and the at-least-annual catalog review]`

---

## Approval

> Per AISP Review and Approval (`AI-10.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the domain's contributing capabilities whose determinations this plan consolidates]`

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
