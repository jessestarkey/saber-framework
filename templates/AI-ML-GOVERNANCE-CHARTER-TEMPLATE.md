# AI/ML Governance Charter — Template

> **How to use this template.** This template is a fill-in scaffold for a program's AI/ML Governance Charter under the SABER (`GV-4: AI/ML Governance`, in [11-saber-governance.md](../framework/11-saber-governance.md)). Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this document is architecturally like the Governance Program Charter, not the AMP/CMP/IRP/CP/SCRM.** No outcome under `GV-4` claims a control whose own subject is a named plan or charter document, the way `GV-3.5` claims `SR-2` for the SCRM. `GV-4.3` (Responsible AI Policy), `GV-4.5` (Regulatory Mapping), and `GV-4.7` (AI Assistance) carry **no NIST Control Mapping at all**, and each explains its declined controls at length in its own source text. `GV-4.1`, `GV-4.2`, `GV-4.4`, and `GV-4.6` each carry only partial claims on controls whose subject is an inventory, an assessment, or a review process. The Governance focus area also never names an "AI/ML Governance Charter" or a "compendium." Thus, this is a **proposed compendium**, namely a document-management bundle for the audience that reads AI/ML governance material rather than a control-grounded plan.
>
> 21 activities route into this compendium, namely eighteen from seven outcomes (`GV-4.1` through `GV-4.7`) and three contributors from the Artificial Intelligence focus area. The first is `AI-1.8.1`, the OT-adjacent AI prohibited-use-case policy, whose source Description records it in the Review Board's charter, a section of this compendium, rather than in the AISP. Its content and audience are governance-shaped rather than engineering-shaped, since it is a categorical "never" boundary the Review Board enforces at intake. That is the same shape as the never-carried band of a risk-appetite statement, not a technical standard an ML engineer implements. The other two are `AI-6.7.1` and `AI-6.7.2` (Model Registration and Inventory Logging, base registration and enrichment). They fold into the Posture Report's rollup as a fifth source, on the same "extract, do not duplicate" logic that activity applies to its other four sources. However, only the identifying and governance-facing fields fold in, namely registry identifier, vendor, approved environments, owner, criticality, and classification. The registry's purely technical fields, such as artifact digest, training run and dataset versions, and serving configuration, stay excluded. Among the eighteen native activities, `GV-4.6.3` (Third-Party Model Registration in Authoritative Inventory) holds the component-inventory obligation (`CM-8`) for vendor-hosted and supplier-delivered models. It exists because the `AI-6.7` registry scopes itself to self-hosted models alone. `GV-4.6.3` folds into the same Posture Report rollup as `AI-6.7`, which gives the AO one unified per-model view regardless of where a model runs. This template groups the content into **7 thematic sections**, and the seventh is the AI/ML Governance Posture Report, which this document embeds as its own periodically refreshed closing section rather than a separate file. Four items are logs, registers, or completed periodic outputs that belong in an **appendix** rather than the narrative body, while three pointer notes flag content that does not live in this document at all.
>
> **How this document relates to others:**
> - **Control grounding.** Unlike the AMP/CMP/VPMP/KMP/DMP/ASP/AISP/IRP/CP/SCRM, this document is named by no single control. Each section's content comes from its own source outcome, which requires it independently, though the outcomes behind three sections carry no NIST citation at all. The compendium itself is an optional document-management convenience.
> - **The Governance Program Charter.** That compendium serves general security governance leadership, covering the policy framework, the Steering Committee, the CCB, Zero Trust, and Rules of Behavior. This one serves the AI/ML governance audience specifically, namely the Review Board, mission owners, legal, privacy, and data science stakeholders whose decisions gate AI/ML work before it starts.
> - **The AI Threat Model and the Model Card.** Both are per-model, per-application artifacts produced in the Artificial Intelligence focus area. This document instead operates at the program level, covering the whole AI/ML estate's architecture, risk posture, and governance state rather than any single model's.
> - **The Security Implementation Plan.** It selects the governance tooling or workflow platform that implements this document, and it is the record of that selection. This document states each determination, such as the risk-tiering criteria, the board's charter, and the responsible-AI commitments, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Artificial Intelligence and Governance focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** none as a whole, since each section below carries its own independent citation. Section 1 carries `PM-5`/`RA-3`/`PM-11` partial, and Section 2 carries no citation for the architecture baseline and `RA-3` partial for the ranking approach. Section 3 carries none, since its source explicitly declines them, while Section 4 carries `PM-11` partial for the review workflow. Its OT-adjacent prohibited-use-case clause carries no independent citation, because the technical enforcement activity `AI-1.8.4` carries that outcome's `AC-3(2)` partial claim and stays in the Artificial Intelligence focus area. Section 5 carries none, since its source explicitly declines them, and Section 6 carries `RA-7` partial. Section 7 carries none, since its source declines them, and Section 8, the Posture Report, carries `PM-6` partial. The per-model inventory it draws in from `AI-6.7.1`/`AI-6.7.2` carries that outcome's own `CM-8`/`CM-8(1)` partial mapping, which the Artificial Intelligence focus area tracks rather than this document claiming it a second time. `GV-4.6.3` carries its own `CM-8` partial mapping natively, covering the vendor-hosted and supplier-delivered model population that `AI-6.7` does not reach.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[AI/ML governance lead / PMO ISSE, with the AI/ML Governance Review Board chair and the mission, legal, privacy, and data science stakeholders it draws on]` |
| Approved By | `[the accountable authority for each section, see Approval, below, since no single outcome confers approval authority over the whole compendium]` |
| Source SADD Version | `[the SADD version whose Artificial Intelligence and Governance focus area outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the control-grounded plans in this template set, no single "periodic review" activity governs this whole document. Instead, each section revises on its own governing activity's cadence and event triggers. Section 8, the AI/ML Governance Posture Report, is the exception, since it is refreshed on a committed export cadence as this document's own closing section rather than revised like the rest.

---

## Purpose and Scope

`[One paragraph. This AI/ML Governance Charter consolidates what the AI/ML Governance capability produces into a single reference document for [program name]'s AI/ML governance stakeholders. It covers the AI/ML use case inventory and risk-tiering criteria, the program-level AI threat assessment, and the responsible AI policy and its principle-to-control mapping. It also covers the AI/ML Governance Review Board's charter and review workflow, the AI-specific regulatory and framework mapping, and the vendor/model risk tiering. Finally, it carries the periodically refreshed governance posture report.]`

---

## 1. AI/ML Use Case Inventory and Risk Tiering

*Traces to `GV-4.1.1`, `GV-4.1.2`, `GV-4.1.3`, `GV-4.1.4`.*

`[This section states how the inventory is populated and kept accurate, with intake driven primarily by the engineering team's own submissions. Periodic discovery sweeps back it up across procurement records, cloud AI service usage, and vendor-enabled features already embedded in owned products, so AI/ML in use but never formally submitted still surfaces. The use case itself is registered rather than the model artifact, so the entry survives retraining and model substitution. The section names the risk-tiering criteria, namely the mission consequence of a wrong or manipulated output and the sensitivity and processing authority of the data involved. The other criteria are whether a human reviews the output before it's acted on and who can reach the inference interface. It also states what each tier buys in review depth, control rigor, and reassessment frequency, and names the assurance level each tier requires, so the depth of test and evaluation follows from the tier, since autonomy and human oversight drive the tier more than model sophistication or size. The section states the reassessment triggers, which include a change in purpose, data sources, autonomy, or user population, not only a model change. It also states the inventory's review cadence and the process for closing out retired use cases. Finally, a tier increase routes the use case back through the Review Board for a fresh decision.]`

`[The inventory entry is the use case itself, meaning the decision or action the AI capability supports, rather than the model artifact behind it. A single use case can carry across retraining and model substitution while its links to model registry entries change underneath it. At a given time, a use case can map to zero, one, or several model registry entries. For example, a vendor-hosted API call links to its Third-Party Model Registration record (`GV-4.6.3`) rather than to the self-hosted registry. Record the links, and list platform models adopted ahead of any use case with their sponsor and removal review date. The model registry is the certified record of each self-hosted model version, its lineage, and its serving configuration. It is a separate, automatically populated technical record kept elsewhere, and this document does not reproduce it.]`

---

## 2. Program-Level AI Threat Assessment

*Traces to `GV-4.2.1`, `GV-4.2.2`.*

`[This section states the AI program's architecture baseline for threat assessment, namely the system boundaries, data flows, trust zones, and external interfaces. The baseline is drawn from the program's architecture design document and updated whenever a new data type, deployment path, or external interface represents a material change. The section also states the methodology for ranking the program against the adopted threat taxonomy, which is typically MITRE ATLAS. Each applicable attack category is ranked by likelihood and impact at the program level, incorporating per-model findings that threat modeling and red teaming already produced rather than re-deriving them. The ranking uses likelihood and impact rather than raw finding count, since the category with the most findings is not necessarily the one most damaging if realized. This section describes the approach only, and the ranking's actual output belongs in the appendix.]`

---

## 3. Responsible AI Policy and Principles

*Traces to `GV-4.3.1`, `GV-4.3.2`.*

`[This section states the program's commitments on fairness and unwanted bias, and on disclosing when and how an AI system participates in a decision. It also states commitments on who is accountable for a model's output, and on safety and human oversight. Each is written as a testable commitment a reviewer can check a specific design against, not an aspiration. For example, a fairness commitment names the affected population and the measure used to evaluate it. The section also maps each stated principle to the specific technical outcomes that enforce it. As a result, a principle with nothing implementing it shows up as a gap instead of standing as an unverified claim. The disclosure commitment maps to AI Participation Marking on Released Output (`AI-8.6.3`), and this section names the product types that carry the mark.]`

> **Note:** this policy's subject is deliberately not privacy. `GV-4.3`'s own source text states that its principles "neither restate nor compete with" the Compliance focus area's Privacy Program Charter and Policy Development (`PT-1`) or the Artificial Intelligence focus area's Privacy Requirements Definition (`PT-2`/`PT-3`/`RA-8`). The program-wide privacy position lives in the Privacy Program Charter and Policy, not here. This section states only what is specific to AI/ML use cases on top of it.

---

## 4. AI/ML Governance Review Board

*Traces to `GV-4.4.1`, `GV-4.4.2`, `AI-1.8.1`.*

`[This section charters the board, covering its purpose and its standing membership by position across the mission, security, legal, privacy, and data science functions. It also sets the board's quorum, which decisions it makes itself versus escalates upward, and its committed turnaround time at each risk tier. It states what the board is explicitly not authorized to decide on its own. It defines the review path each risk tier follows, from a recorded desk review at the lowest tier to full board adjudication at the highest. Every use case must receive a recorded approval, a conditioned approval naming its conditions and owner, or a rejection stating its basis, before any engineering or training work may begin. A platform model is approved for experimentation only, and the board reviews it for removal if no use case is certified on it by its recorded date.]`

`[This clause names the standing list of AI use cases the board rejects outright, without review, in or adjacent to an OT or safety-critical environment. The list includes autonomous safety decisions, autonomous mission-critical control, and unsupervised process changes. The clause also requires the restrictions to be communicated to OT and AI program staff. A proposed use case matching the list goes straight to rejection rather than through the board's ordinary tiered review. This is a categorical boundary the board enforces, not a case-by-case judgment applied within that review.]`

---

## 5. AI/ML Regulatory and Framework Mapping

*Traces to `GV-4.5.1`.*

`[This section names which AI-specific frameworks, directives, and departmental policies bind the program and on what basis, namely voluntary alignment or binding obligation. The basis matters, since the two call for different responses to the same unmet requirement. The section decomposes each source into discrete testable requirements and maps every requirement to the outcome that satisfies it. Anything unmatched is recorded as a gap with a named owner. Three gaps recur across programs and have no technical control to map to, namely documented human oversight, evaluation of disparate performance across populations, and disclosure to people an automated decision affects. The section records these as permanently open, owned gap items rather than force-mapping them to the nearest available test.]`

---

## 6. AI/ML Vendor/Model Risk Tiering

*Traces to `GV-4.6.1`.*

`[This section places each AI/ML supplier and adopted model in a risk tier by folding AI-specific exposures onto the tier the general vendor process already assigned. These are exposures a standard security questionnaire doesn't ask about. Examples include what the producer won't attest to regarding its training corpus, and how often a model behind a stable API endpoint changes without notice. Another is whether the program may keep using a model whose license or availability the supplier later restricts, along with the fallback if it can't. The section states that any residual risk the program chooses to carry is routed to the formal risk acceptance process for an authority-tiered decision, not accepted here.]`

---

## 7. AI Assistance in Security Functions

*Traces to `GV-4.7.1`, `GV-4.7.2`, `GV-4.7.3`, `GV-4.7.4`.*

`[This section sets the terms for every AI assistant the program uses in its own security work, such as one that drafts threat models, detection rules, or incident timelines. It lists each assistant with its use case inventory entry, what it may read and produce, and which decisions stay with a named person. It states the rule that assistant output informs a decision but never makes or approves it, and that every claim must link to its source record. It names the data each assistant's model is accredited to handle and the manual procedure each function follows without it. It also sets each assistant's accuracy thresholds and sampling cadence, and states that an assistant past its threshold is withdrawn. Name the products the Security Implementation Plan selects for each assistant.]`

---

## 8. AI/ML Governance Posture Report

*Traces to `GV-4.4.4`, `AI-6.7.1`, `AI-6.7.2`, `GV-4.6.3`. This is this document's own periodically refreshed closing section rather than a one-time narrative section. Its per-model risk tier is read from Section 6 (`GV-4.6.1`) rather than recomputed.*

`[This section is a periodically refreshed closing record rather than a one-time narrative, and it maintains the AI/ML estate's governance state as a single view. That view covers the use-case count by risk tier, the board's decision backlog and condition-closure status, outstanding vendor/model risk findings, and open regulatory-mapping gaps. It also includes a unified per-model inventory spanning both self-hosted and vendor-hosted models. All of it is drawn from the other sections' own tracking or from the AI/ML Model Registry rather than recomputed here. For every fielded model regardless of where it runs, the per-model inventory gives its registry identifier, vendor or publisher, deployment environment or endpoint, accountable owner, mission criticality, and classification. It also gives the organizational risk tier, read from Section 6 rather than recomputed. These are the fields a governance reader needs to identify and assess a model, whether the program trained it or calls it at a vendor's API. The inventory deliberately excludes the fields only an engineering or incident-response reader needs, namely the artifact digest, training run and dataset versions, and serving configuration. Those fields apply only to self-hosted models and stay in the registry itself, so an AO who needs them reads the registry directly. The section states the committed export cadence, so the AO can read current posture and per-model detail without standing access to the underlying registers. It is updated each cycle rather than kept as a live dashboard.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations, just as the eight sections above are. However, each is a log, register, or completed periodic output a person or system consults for current status, not policy prose. Maintain each as living data, and reference it from here rather than transcribing it into the narrative.

**Review Board Decision/Condition Tracking Record** *(`GV-4.4.3`)*: `[the log of every board decision against its use case, with the assigned tier, any conditions imposed and their owners, verification that conditions closed before certification, and escalation when the board can't decide or a team won't accept a condition]`

**AI/ML Vendor/Model Risk Escalation and Remediation Register** *(`GV-4.6.2`)*: `[the log of every AI/ML supplier or model finding escalated from technical assessments, with its severity, decided treatment, owner, and target date, tracked through to a closed disposition]`

**MITRE ATLAS Program-Level Threat Ranking, completed output** *(`GV-4.2.2`)*: `[the current ranking produced by applying Section 2's methodology to the program's actual mapped architecture and per-model findings]`

**AI/ML Use Case Inventory, populated register** *(`GV-4.1.1`, `GV-4.1.3`)*: `[the actual list of use-case entries found and tiered through Section 1's intake and discovery process, kept current as entries are added, reassessed, or closed]`

> **Note:** the Control-to-Requirement Traceability Record (`GV-4.5.2`) is not tracked here. Its own Supplemental Guidance states that it "lives with the program's existing traceability tooling rather than in a document maintained by this capability." It is reconciled against the OSCAL/SSP authoring path and the Security Controls Traceability Matrix (SCTM) rather than held in this compendium.
>
> **Note:** Section 5's row-level requirement-to-outcome crosswalk joins the Compliance focus area's own Regulatory Compliance Mapping register rather than forming a second register here. This document carries the narrative determination and the named, owned gaps, not the granular crosswalk rows.
>
> **Note:** model records are not tracked here as a document. Self-hosted (`AI-6.7`) and vendor-hosted (`GV-4.6.3`) models are both entries in the program's authoritative inventory (`DI-1.1.1`). The gate writes self-hosted entries, and vendor-hosted entries follow the model's organizational risk tier. A use case inventory entry may link to zero, one, or several entries in either. Section 8's Posture Report summarizes both registries' identifying and governance-facing fields per model, together, rather than this note restating them. Those fields are registry identifier, vendor, deployment environment or endpoint, owner, criticality, and classification. The self-hosted registry's purely technical fields, namely artifact digest, training run and dataset versions, and serving configuration, have no equivalent for a vendor-hosted model. Where they exist, they stay in the registry itself rather than surfacing anywhere in this Charter.

---

## Approval

> Unlike the control-grounded plans in this template set, no single activity confers approval authority over this whole compendium. Each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Use Case Inventory and Risk Tiering | `[the AI/ML Governance Review Board chair]` |
| 2. Program-Level AI Threat Assessment | `[the ISSM, consistent with the SADD's own approval authority]` |
| 3. Responsible AI Policy and Principles | `[the authority the Security Policy Framework's tier structure assigns, such as mission owners, legal counsel, and the privacy function contribute]` |
| 4. AI/ML Governance Review Board | `[the AO, or the Security Governance and Steering Committee for a program small enough to discharge the board as a standing agenda item]` |
| 5. AI/ML Regulatory and Framework Mapping | `[the ISSM]` |
| 6. AI/ML Vendor/Model Risk Tiering | `[the ISSM, with Risk focus area coordination for any residual routed to formal risk acceptance]` |
| 7. AI Assistance in Security Functions | `[the AI/ML Governance Review Board chair, with the ISSM]` |
| 8. AI/ML Governance Posture Report | `[the AO, as the report's intended reader]` |

**Circulated To:** `[the AI/ML Governance Review Board, mission owners, legal counsel, the privacy function, and the data science population the charter's determinations bind]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> No single cadence governs this whole document. Each section revises on its own governing activity's triggers, aggregated here:

- **Use Case Inventory and Risk Tiering:** the program's defined review cadence, plus event triggers such as a change to a use case's purpose, data sources, autonomy, or user population. A tier increase routes back through the Review Board (`GV-4.1`)
- **Program-Level AI Threat Assessment:** the architecture baseline inherits the SADD's own revision trigger, and the threat ranking is annual (`GV-4.2`)
- **Responsible AI Policy and Principles:** reviewed and revised through the Security Policy Framework's own Policy Lifecycle Management cadence rather than a workflow of its own (`GV-4.3`)
- **AI/ML Governance Review Board:** one-time charter issuance, revised when membership, scope, or decision-authority thresholds change. The review and approval workflow is event-driven, and the OT-adjacent prohibited-use-case list is reviewed annually (`GV-4.4`, `AI-1.8.1`)
- **AI/ML Regulatory and Framework Mapping:** annual, plus whenever a binding framework, directive, or departmental policy changes (`GV-4.5`)
- **AI/ML Vendor/Model Risk Tiering:** annual, plus whenever the program's tailored baseline or supplier population changes (`GV-4.6`)
- **AI Assistance in Security Functions:** annual for the decision rule, quarterly for each assistant's accuracy sample, plus whenever an assistant gains a data source, a tool, or a function, or its model version changes (`GV-4.7`)
- **AI/ML Governance Posture Report:** exported on a committed cadence, quarterly as a floor, as this document's own closing section rather than revised like the rest. Its per-model inventory refreshes continuously for self-hosted models as they're registered, and on events for vendor-hosted models as they're onboarded and tiered (`GV-4.4.4`, `AI-6.7.1`, `AI-6.7.2`, `GV-4.6.3`)
- **Any section:** a product substitution recorded in the Security Implementation Plan, for any product the section names
