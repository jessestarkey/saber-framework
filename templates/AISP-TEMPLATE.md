# AI/ML Security Plan (AISP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's AI/ML Security Plan under the SABER (`AI-10.1`, in [06-saber-artificial-intelligence.md](../framework/06-saber-artificial-intelligence.md)). The plan is the Artificial Intelligence focus area's governing secure-development plan-type deliverable. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 24 activities route into the AISP. That is the right unit for tracing NIST control coverage but the wrong unit for a document a person reads. Thus, this template groups them by subject into **9 thematic sections**, rather than by which SABER capability produced them. It also pulls **1 activity that is reference data, not policy prose**, namely the approved optimization technique catalog, into its own appendix, the same split `AMP-TEMPLATE.md` and `ASP-TEMPLATE.md` use. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **The AI/ML Governance Charter.** Its Review Board section holds the prohibited-use-case policy for OT-adjacent AI, a categorical "never" list covering autonomous safety decisions, autonomous mission-critical control, and unsupervised OT process changes. The Review Board enforces that list at intake as a governance boundary rather than an engineering standard. This plan carries only the risk-assessment gate and the boundary architecture that apply once a use case has already passed that gate.
> - **Compliance verification.** Unlike the Identity focus area's AMP, this plan has no dedicated verification outcome of its own. Instead, Certification to Field's Model Card, Consolidated Validation Report, and Risk Acceptance and Approval Log already check each candidate model against what this plan documents, before it is certified. Don't duplicate that checking function here, since this document states the standard and those outcomes verify conformance to it.
> - **The Security Implementation Plan.** It selects the scanning tool, gate product, or pipeline that enforces this plan, and it is the record of that selection. This plan states each determination, such as which model architectures and vendors are eligible, what the robustness acceptance thresholds are, and what the disposal policy requires per asset class, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Artificial Intelligence focus area outcome narratives point here for standard specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `SA-15 (partial)` (`AI-10.1`), claimed for the control's periodic-review clause. That clause calls for reviewing the program's complete documented secure-development process, standards, and tools as one package on a fixed cadence, which is only possible once the individual determinations behind it are consolidated here. The contributing outcomes each hold their own disjoint SA-15 (partial) slice for their own individual determination alone. This plan's claim is disjoint by clause from all of them, and disjoint by population from the Application focus area's own equivalent claim under the ASP. AISP Periodic Review and Revision (`AI-10.1.3`) carries it. CM-9, PL-2, and SA-3 are explicitly declined, since the Device and Infrastructure focus area's CMP, the SSP, and the sibling AI Use Case Intake and Onboarding outcome hold them, respectively.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| AISP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Artificial Intelligence focus area ISSE / PMO ISSE, with ML engineering and platform leads]` |
| Approved By | `[the accountable authority per AI-10.1.2, as listed under Approval below]` |
| Source SADD Version | `[the SADD version whose Artificial Intelligence focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though the triggers that actually drive revision are event-driven, as listed under Periodic Review and Revision below. This is a One-Time issuance (`AI-10.1.1`), kept current afterward by Periodic Review and Revision (`AI-10.1.3`) rather than rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this AISP consolidates the standards and policies produced across the Artificial Intelligence focus area into a single governing document for [program name], giving scoping, engineering, certification, and operations activities one referenceable source. It covers the AI use-case intake and onboarding standards, the privacy and differential-privacy/anonymization requirements, the model architecture/vendor selection criteria, and the approved AI component catalog with its intake process. It also covers the robustness requirements and the Cyber Test and Evaluation (T&E) methodology that tests against them, the AI-specific threat taxonomy, and the OT-adjacent AI risk-assessment gate and boundary isolation architecture. Finally, it covers the training-infrastructure misconfiguration policy, misuse/abuse case scenarios, third-party model API data governance, the certification risk-scoring model, the approved optimization technique catalog, and the model disposal policy. The OT-adjacent AI *prohibited use case policy* is deliberately not restated here. It is a categorical governance boundary the AI/ML Governance Review Board enforces, so it lives in the AI/ML Governance Charter instead.]`

---

## 1. Use Case Intake and Privacy Requirements

*Traces to `AI-1.1.1`, `AI-1.1.2`, `AI-1.1.5`, `AI-1.2.1`, `AI-1.2.2`.*

`[This section names the single intake path through which a data scientist or product owner proposes a new ML use case or a materially new use of a fielded model. It also states the expiry rule for a platform model adopted ahead of any use case, namely its sponsor, provisional tier, experimentation-only condition, and removal review date. It lists the required intake fields, namely the decision or action the model supports, the named model owner and program sponsor, and the expected delivery timeline. It also gives the fixed questionnaire every requesting team must answer at intake. The questionnaire asks which data sources and personal information categories the use case expects to consume, and whether the model is trained from scratch, fine-tuned, or obtained externally. It also asks who and what can reach the inference interface, and whether the model's output is advisory or acted on automatically without human review. The section states which regulatory regimes and data categories apply to the datasets and inference inputs in scope. It then lists the numbered set of privacy requirements the ML system must satisfy, derived directly from the classifications the Data focus area has assigned to that data. Finally, for each data category in scope, it specifies which de-identification technique applies, namely removal/masking, generalization, or differential privacy. It also gives the specific parameters, such as the epsilon budget or generalization level, and the minimum utility floor the chosen technique must preserve.]`

---

## 2. Model Selection, Component Vetting, and Third-Party API Governance

*Traces to `AI-1.3.1`, `AI-1.4.1`, `AI-1.4.4`, `AI-8.3.1`.*

`[This section states the security criteria a model architecture, vendor, or pretrained checkpoint must meet before it is shortlisted as a candidate. These cover disclosed training data composition, licensing terms, the vendor's update and support commitments, and the evidence the producer must be able to provide on request. It gives the vetting criteria for each component category the catalog covers. For a model publisher, these are provenance, CVE history, and MITRE ATLAS results. For a dataset, they are provenance, classification, and trust determination. For a library, they are CVE status, hash verification, and maintenance activity. The section names the access-controlled catalog location that the model registry, SBOM documentation, and intake workflow all link back to. It describes how a team requests that a new publisher, dataset, or library be added to the catalog. That description covers the fields the request must include, the review steps and SLA it goes through, and the catalog/SBOM update that follows approval. Finally, for each vendor-hosted model API in use, it states which data classifications, personal information categories, and mission content may be transmitted to it. It also states the contractual residency, retention, deletion, and training-use terms the vendor is held to.]`

---

## 3. Robustness Requirements and Cyber T&E Methodology

*Traces to `AI-1.6.1`, `AI-1.6.2`, `AI-6.5.3`, `AI-9.9.1`, `AI-9.9.3`.*

> This section is the program-wide method. Each use case applies it in its own AI Cyber T&E Plan (`AI-CYBER-TE-PLAN-AND-REPORT-TEMPLATE.md`), which records that use case's assurance level, applicable test classes, datasets, and results. Keep the method here and the per-use-case values there, so a change to the method is made once.

**Robustness properties.** `[The robustness properties every fielded model must exhibit, derived from the threats in the AI threat model and from how heavily the mission depends on the model producing correct output.]`

**Assurance level.** `[How a use case's assurance level is set. Mission criticality sets the baseline, judged against everything the use case can reach through its tools, integrations, and permissions. A use case whose output takes effect without prior human approval is raised one level, and oversight never lowers it. State the program's definitions for each criticality and oversight value, and the rule that a configuration serving several use cases takes the highest of their levels.]`

| Mission Criticality | Advisory | Human Approval | Human Supervision | Autonomous |
|---|---|---|---|---|
| `[Administrative]` | `[AL 1]` | `[AL 1]` | `[AL 2]` | `[AL 2]` |
| `[Mission Support]` | `[AL 2]` | `[AL 2]` | `[AL 3]` | `[AL 3]` |
| `[Mission Essential]` | `[AL 3]` | `[AL 3]` | `[AL 4]` | `[AL 4]` |
| `[Mission Critical]` | `[AL 4]` | `[AL 4]` | `[AL 4]` | `[AL 4]` |

**Test class applicability.** `[Which test classes apply for each model origin, namely a model the program trains or hosts itself, a managed foundation model the program fine-tunes, and a managed foundation model used without modification, and for each AI category (generative, agentic, discriminative, hybrid). For a managed model, state that the deployed configuration is the test target and that a provider's own safety evaluation does not substitute for program testing. State that a class judged not applicable needs ISSE-signed rationale and moves to the red team exercise.]`

| Test Class | Trained or Self-Hosted | Fine-Tuned Managed | Managed, No Fine-Tuning | Operational Re-Test |
|---|---|---|---|---|
| Jailbreak | `[Required / Not applicable]` | `[...]` | `[...]` | `[how it runs in operations]` |
| Prompt injection (direct and indirect) | `[...]` | `[...]` | `[...]` | `[...]` |
| Adversarial evasion | `[...]` | `[...]` | `[...]` | `[...]` |
| Data poisoning | `[...]` | `[...]` | `[...]` | `[...]` |
| Out-of-distribution | `[...]` | `[...]` | `[...]` | `[...]` |
| Privacy attacks (membership inference, extraction) | `[...]` | `[...]` | `[...]` | `[...]` |

**Methodology per test class.** `[For each class, the fixed, reproducible method the pipeline runs, such as the perturbation method and budget, the poisoning injection rate, and the minimum number of variants, and what is out of scope for pipeline testing and left to the red team, such as adaptive multi-turn attacks.]`

**Thresholds.** `[A minimum acceptable value and a target for each test class at each assurance level, with the program's rationale. No published authority sets these values, so they are the program's own, approved by the System Owner and the AI/ML Governance Review Board. State the program-wide floor, namely the lowest assurance level's minimums, for characterizing a model with no use case yet. Also state which results are intrinsic to the model and may be reused by a later use case's acceptance testing.]`

| Assurance Level | Jailbreak Success Rate | Evasion Success Rate | Injection Detection Rate | Poisoning Accuracy Loss | OOD Detection Rate |
|---|---|---|---|---|---|
| AL 1 | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` |
| AL 2 | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` |
| AL 3 | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` |
| AL 4 | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` | `[min / target]` |

**Suite sizing.** `[The minimum suite size for each class, and the rule that a suite must hold at least three divided by the allowed failure rate at the target threshold, so a result can support the threshold it is measured against.]`

**Pre-deployment checks.** `[The model check run on every training run or update, including the version-over-version regression tolerance (AI-6.5.3), and the deployment check run against the deployed configuration before initial fielding and before any change to its model version, system prompt, guardrails, retrieval sources, or tool authorizations.]`

**Operational re-testing.** `[The re-test cadence for each assurance level (AI-9.9.1), the out-of-cycle triggers, namely a provider model change, an agent configuration change, and a suite update, the test target where the live endpoint cannot be scanned, and how scan traffic is tagged.]`

**Shortfalls.** `[Who rates a result below its minimum, the risk levels used, and the approving authority for each level, including any assurance levels at which every shortfall goes to the AO. State whether operational use continues during re-assessment after an operational breach or a provider model change, by assurance level (AI-9.9.3).]`

**Tooling sources.** `[Where the program looks for test tooling before selecting community tools, such as the Joint Engineering and Test Enterprise Portal (JETEP) and the CDAO Joint AI Test Infrastructure Capability (JATIC), and the rule that results from a tool maintained by the model's own vendor are corroborated with a second tool. Name the selected tools in the Security Implementation Plan, not here.]`

---

## 4. AI Threat Modeling and Abuse Scenarios

*Traces to `AI-1.7.1`, `AI-4.11.1`.*

`[This section names the threat taxonomy the program has adopted for AI-specific attack classes, namely training data poisoning, model extraction, adversarial examples, membership and attribute inference, and model supply chain compromise. It specifies what a completed AI threat model must contain for each applicable class. It also lays out the concrete misuse and abuse scenarios that apply to the program's own training pipeline, drawn from the ML threat model's findings. Each scenario states the attacker's position, the action attempted, and the specific result that would count as a failure.]`

---

## 5. OT and Safety-Critical AI Risk Assessment and Architecture

*Traces to `AI-1.8.2`, `AI-1.8.3`.*

`[This section states the risk-assessment gate an AI capability must pass before it deploys in or adjacent to an OT environment, and on a recurring annual and trigger-driven cadence afterward. It names the triggers that force re-assessment, namely a material change to the OT environment, a model update or redeployment, a new OT integration point, or a red team finding touching an OT-adjacent control. The assessment must combine the focus area's existing adversarial-risk and mission-dependency findings with a current safety-impact determination from the systems-safety discipline. A high-risk finding escalates to the AI/ML Governance Review Board and the ISSO, and the completed assessment must be linked to the model's registry entry. Additionally, the section states the architecture requirement that keeps AI decision-making separated from OT control paths, so no AI output can reach an actuator without passing through a human-authorized mediation point. This boundary must be documented as a diagram and signed off by the ISSO and the OT security lead before it is fielded.]`

---

## 6. Training Infrastructure Configuration

*Traces to `AI-4.8.2`, `AI-7.4.1`.*

`[This section defines the policy rules that express the program's approved training-platform configuration baseline. It states the severity level at which a proposed template change is blocked outright rather than merely reported, and it lists each accepted deviation from the baseline along with its expiration date. It also records whether the program trains federatedly and, if it does, how each client is registered and how outlying updates are clipped or rejected at aggregation (`AI-7.4.1`).]`

---

## 7. Deployment Risk and Optimization Governance

*Traces to `AI-6.5.1`. The approved optimization technique catalog (`AI-6.8.1`) is in the Appendix.*

`[This section defines how test results for a candidate model version are normalized and weighted into a single risk score, including the score's accept/block thresholds. The inputs are the results of the focus area's robustness, jailbreak, prompt-injection, data-poisoning, out-of-distribution, and privacy-attack test suites. They also include any open red-team findings and the limitations disclosed in the model's model card.]`

---

## 8. Model Disposal

*Traces to `AI-9.8.1`.*

`[This section specifies the disposal or destruction method required for each asset class a fielded model accumulates, mapped to its classification level. These asset classes are weights, training data, embeddings, inference logs, cryptographic keys, and SBOM records. It also states the contractual requirements the program holds over any vendor-hosted or third-party API model when that model or its associated data is disposed of. These requirements cover notification, deletion confirmation, and evidence retention.]`

---

## 9. Agent Memory Scopes and Retention

*Traces to `AI-8.15.1`.*

`[For each agentic deployment, the memory scopes it may use by session, user, and agent, and which are shared and why. Also state the retention period after which entries expire.]`

---

## Appendix: Reference Catalogs

> The item below is a reusable, program-wide determination, just like the nine sections above. However, it is a structured catalog that a pipeline consults rather than policy a person reads, so it doesn't belong in the plan's narrative body. Maintain it as living data and reference it from here instead of transcribing it into prose.

**Approved Optimization Technique Catalog** *(`AI-6.8.1`)*: `[each optimization technique the program permits, such as quantization, pruning, and distillation, with its use cases, known trade-offs, quality-impact risks, and security implications. The catalog also records the requirement for ISSO and governance board approval before an unlisted technique may be applied, and the at-least-annual catalog review]`

---

## Approval

> Per AISP Review and Approval (`AI-10.1.2`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[stakeholders across the focus area's contributing capabilities whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per AISP Periodic Review and Revision (`AI-10.1.3`).

**Review Cadence:** Annual at minimum.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the program's ML threat landscape
- A change to the approved-component or approved-optimization criteria
- A change to the robustness testing scope or the Cyber T&E methodology
- A change to a governing requirement
- A material finding from Certification to Field's Model Card, Consolidated Validation Report, or Risk Acceptance and Approval Log that indicates this plan no longer matches actual model posture
- A product substitution recorded in the Security Implementation Plan, for any product this document names
