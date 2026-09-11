# AI/ML Governance Charter — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's AI/ML Governance Charter per the SABER framework (`saber-framework` repo, `GV-4: AI/ML Governance`). Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this document is architecturally like the Governance Program Charter, not the AMP/CMP/IRP/CP/SCRM.** No outcome under `GV-4` claims a control whose own subject is a named plan or charter document the way `GV-3.5` claims `SR-2` for the SCRM. `GV-4.3` (Responsible AI Policy) and `GV-4.5` (Regulatory Mapping) carry **no NIST Control Mapping at all** — both explicitly declined at length in their own source text. `GV-4.1`, `GV-4.2`, `GV-4.4`, and `GV-4.6` each carry only partial claims on controls whose subject is an inventory, an assessment, or a review process. A full-text search of the Governance domain file for "AI/ML Governance Charter" and "compendium" returns zero matches. This is a **proposed compendium**: a document-management bundling for the audience that reads AI/ML governance material, not a control-grounded plan.
>
> 16 activities route into this compendium: 13 across six capabilities (`GV-4.1` through `GV-4.6`), plus three cross-domain contributors from the Artificial Intelligence domain. `AI-1.8.1` (the OT-adjacent AI prohibited-use-case policy): its own Description originally cited the AISP, but its content and audience are governance-shaped, not engineering-shaped — a categorical "never" boundary the Review Board enforces at intake, the same shape as a risk-appetite statement's never-carried band, not a technical standard an ML engineer implements. Moved here and re-cited at the source. `AI-8.7.1`/`AI-8.7.2` (Model Registration and Inventory Logging, base registration and enrichment): folded into the Posture Report's own rollup as a fifth source, on the same "extract, don't duplicate" logic that activity already applies to its other four sources — but only the identifying and governance-facing fields (registry identifier, vendor, approved environments, owner, criticality, classification), not the registry's purely technical fields (artifact digest, training run/dataset versions, serving configuration), which stay excluded. Of the 13 native activities, one is new: `GV-4.6.3` (Third-Party Model Registration in Authoritative Inventory), written once the framework's own component-inventory obligation (`CM-8`) turned out to have no holder for vendor-hosted or supplier-delivered models — `AI-8.7`'s own registry scopes itself to self-hosted models alone. `GV-4.6.3` folds into the same Posture Report rollup as `AI-8.7`, giving the AO one unified per-model view regardless of where a model runs. This template groups the content into **7 thematic sections**, the seventh being the AI/ML Governance Posture Report, embedded here as this document's own periodically-refreshed closing section rather than a separate file. Four items are logs, registers, or completed periodic outputs that belong in an **appendix** rather than the narrative body, plus three pointer notes correcting content that doesn't actually live in this document at all.
>
> **What this document is, and is not:**
> - **Not a control-grounded plan.** Unlike the AMP/CMP/VPMP/KMP/DMP/ASP/AISP/IRP/CP/SCRM, no single control names this document. Each section's content is independently required (or, for two sections, carries no NIST citation at all) by its own source outcome; the compendium itself is optional document-management convenience.
> - **Not the Governance Program Charter.** That compendium serves general security governance leadership (policy framework, the Steering Committee, the CCB, Zero Trust, Rules of Behavior). This one serves the AI/ML governance audience specifically — the Review Board, mission owners, legal, privacy, and data science stakeholders whose decisions gate AI/ML work before it starts.
> - **Not the AI Threat Model or the Model Card.** Both are per-model, per-application artifacts produced in the Artificial Intelligence domain. This document operates at the program level — the whole AI/ML estate's architecture, risk posture, and governance state — not any single model's.
> - **Not the Security Implementation Plan.** This document states the determination itself — the risk-tiering criteria, the board's charter, the responsible-AI commitments — not the specific governance tooling or workflow platform that implements it.
> - **Not the SSP.** The SSP's Artificial Intelligence and Governance domain outcome narratives point here for specifics rather than restating them.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** none as a whole — see each section below for its own independent citation: Section 1 (`PM-5`/`RA-3`/`PM-11` partial), Section 2 (no citation for the architecture baseline; `RA-3` partial for the ranking approach), Section 3 (none — explicitly declined in source), Section 4 (`PM-11` partial for the review workflow; the OT-adjacent prohibited-use-case clause carries no independent citation of its own — its outcome's `AC-3(2)` partial claim is carried by the technical enforcement activity `AI-1.8.4`, which stays in the Artificial Intelligence domain), Section 5 (none — explicitly declined in source), Section 6 (`RA-7` partial), Section 7/Posture Report (`PM-6` partial; the per-model inventory it draws in from `AI-8.7.1`/`AI-8.7.2` carries that outcome's own `CM-8`/`CM-8(1)` partial mapping, tracked separately in the Artificial Intelligence domain rather than claimed a second time here; `GV-4.6.3` carries its own `CM-8` partial mapping natively, the vendor-hosted/supplier-delivered model population `AI-8.7` does not reach).

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[AI/ML governance lead / PMO ISSE, with the AI/ML Governance Review Board chair and the mission, legal, privacy, and data science stakeholders it draws on]` |
| Approved By | `[the accountable authority for each section — see Approval, below, since no single outcome confers approval authority over the whole compendium]` |
| Source SADD Version | `[the SADD version whose Artificial Intelligence and Governance domain outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the control-grounded plans in this template set, there is no single "periodic review" activity governing this whole document — each section revises on its own governing activity's cadence and event triggers. Section 7, the AI/ML Governance Posture Report, is the exception: it is refreshed on a committed export cadence as this document's own closing section, not revised like the rest.

---

## Purpose and Scope

`[One paragraph: this AI/ML Governance Charter consolidates the AI/ML use case inventory and risk-tiering criteria, the program-level AI threat assessment, the responsible AI policy and its principle-to-control mapping, the AI/ML Governance Review Board's charter and review workflow, the AI-specific regulatory and framework mapping, the vendor/model risk tiering, and the periodically-refreshed governance posture report produced across the AI/ML Governance capability into a single reference document for [program name]'s AI/ML governance stakeholders.]`

---

## 1. AI/ML Use Case Inventory and Risk Tiering

*Traces to `GV-4.1.1`, `GV-4.1.2`, `GV-4.1.3`.*

`[This section states how the inventory is populated and kept accurate: intake driven primarily by the engineering team's own submissions, backed by periodic discovery sweeps across procurement records, cloud AI service usage, and vendor-enabled features already embedded in owned products, so AI/ML in use but never formally submitted still surfaces — with the use case itself registered, not the model artifact, so the entry survives retraining and model substitution. It names the risk tiering criteria (mission consequence of a wrong or manipulated output, sensitivity and processing authority of the data involved, whether a human reviews the output before it's acted on, and who can reach the inference interface) and what each tier buys in review depth, control rigor, and reassessment frequency, noting that autonomy and human oversight drive the tier more than model sophistication or size. It states the reassessment triggers — a change in purpose, data sources, autonomy, or user population, not only a model change — the inventory's review cadence, the process for closing out retired use cases, and that a tier increase routes the use case back through the Review Board for a fresh decision.

This addendum clarifies that the inventory entry is the use case itself — the decision or action the AI capability supports — not the model artifact behind it, and that a single use case can carry across retraining and model substitution while its links to model registry entries change underneath it. A use case can map to zero, one, or several model registry entries at a given time; a vendor-hosted API call or a vendor-enabled feature inside a purchased product is a use case with no model registry entry at all, since no model is trained or hosted by the program. The model registry — the certified record of each self-hosted model version, its lineage, and its serving configuration — is a separate, automatically-populated technical record kept elsewhere, not reproduced in this document.]`

---

## 2. Program-Level AI Threat Assessment

*Traces to `GV-4.2.1`, `GV-4.2.2`.*

`[This section states the AI program's architecture baseline for threat assessment: the system boundaries, data flows, trust zones, and external interfaces, drawn from the program's architecture design document and updated whenever a new data domain, deployment path, or external interface represents a material change. It also states the methodology for ranking the program against the adopted threat taxonomy (typically MITRE ATLAS) — ranking each applicable attack category by likelihood and impact at the program level, incorporating per-model findings already produced by threat modeling and red teaming rather than re-deriving them, and ranking by likelihood and impact rather than by raw finding count, since the category with the most findings isn't necessarily the one most damaging if realized. This section describes the approach only; the ranking's actual output belongs in the appendix.]`

---

## 3. Responsible AI Policy and Principles

*Traces to `GV-4.3.1`, `GV-4.3.2`.*

`[This section states the program's commitments on fairness and unwanted bias, on disclosing when and how an AI system participates in a decision, on who is accountable for a model's output, and on safety and human oversight — each written as a testable commitment a reviewer can check a specific design against, not an aspiration, so a fairness commitment names the affected population and the measure used to evaluate it. It also maps each stated principle to the specific technical outcomes that enforce it, so that a principle with nothing implementing it shows up as a gap instead of standing as an unverified claim.]`

> **Note:** this policy's subject is deliberately not privacy. `GV-4.3`'s own source text states its principles "neither restate nor compete with" the Compliance domain's Privacy Program Charter and Policy Development (`PT-1`) or the Artificial Intelligence domain's Privacy Requirements Definition (`PT-2`/`PT-3`/`RA-8`). The program-wide privacy position lives in the Privacy Program Charter and Policy, not here — this section states only what's specific to AI/ML use cases on top of it.

---

## 4. AI/ML Governance Review Board

*Traces to `GV-4.4.1`, `GV-4.4.2`, `AI-1.8.1`.*

`[This section charters the board: its purpose, its standing membership by position across the mission, security, legal, privacy, and data science functions, its quorum, which decisions it makes itself versus escalates upward, its committed turnaround time at each risk tier, and what it is explicitly not authorized to decide on its own. It also defines the review path each risk tier follows — from a recorded desk review at the lowest tier to full board adjudication at the highest — and requires that every use case receive a recorded approval, a conditioned approval naming its conditions and owner, or a rejection stating its basis, before any engineering or training work may begin.

This clause names the standing list of AI use cases the board rejects outright in or adjacent to an OT or safety-critical environment, without review — autonomous safety decisions, autonomous mission-critical control, and unsupervised process changes among them — and requires the restrictions to be communicated to OT and AI program staff. A proposed use case matching the list is routed straight to rejection rather than through the board's ordinary tiered review, since this is a categorical boundary the board enforces, not a case-by-case judgment applied within that review.]`

---

## 5. AI/ML Regulatory and Framework Mapping

*Traces to `GV-4.5.1`.*

`[This section names which AI-specific frameworks, directives, and departmental policies bind the program and on what basis — voluntary alignment or binding obligation, since the two call for different responses to the same unmet requirement — decomposes each into discrete testable requirements, and maps every requirement to the outcome that satisfies it, recording anything unmatched as a gap with a named owner. It also records three gaps that recur across programs and have no technical control to map to — documented human oversight, evaluation of disparate performance across populations, and disclosure to people an automated decision affects — as permanently open, owned gap items rather than force-mapping them to the nearest available test.]`

---

## 6. AI/ML Vendor/Model Risk Tiering

*Traces to `GV-4.6.1`.*

`[This section places each AI/ML supplier and adopted model in a risk tier by folding AI-specific exposures onto the tier the general vendor process already assigned — exposures a standard security questionnaire doesn't ask about, such as what the producer won't attest to regarding its training corpus, how often a model behind a stable API endpoint changes without notice, and whether the program may keep using a model whose license or availability the supplier later restricts, along with the fallback if it can't. It states that any residual risk the program chooses to carry is routed to the formal risk acceptance process for an authority-tiered decision, not accepted here.]`

---

## 7. AI/ML Governance Posture Report

*Traces to `GV-4.4.4`, `AI-8.7.1`, `AI-8.7.2`, `GV-4.6.3`. This is this document's own periodically-refreshed closing section, not a one-time narrative section; its per-model risk tier is read from Section 6 (`GV-4.6.1`) rather than recomputed.*

`[This section — a periodically refreshed closing record rather than a one-time narrative — maintains the AI/ML estate's governance state as a single view: the use-case count by risk tier, the board's decision backlog and condition-closure status, outstanding vendor/model risk findings, open regulatory-mapping gaps, and a unified per-model inventory spanning both self-hosted and vendor-hosted models, all drawn from the other sections' own tracking or from the AI/ML Model Registry rather than recomputed here. The per-model inventory gives, for every fielded model regardless of where it runs, its registry identifier, vendor or publisher, deployment environment or endpoint, accountable owner, mission criticality, classification, and organizational risk tier (read from Section 6 rather than recomputed) — the fields a governance reader needs to identify and assess a model, whether it's a model the program trained itself or one it calls at a vendor's API. It deliberately excludes the fields only an engineering or incident-response reader needs — the artifact digest, training run and dataset versions, and serving configuration, which apply only to self-hosted models — which stay in the registry itself; an AO who needs those reads the registry directly. It states the committed export cadence so the AO can read current posture and per-model detail without needing standing access to the underlying registers, and it is updated each cycle rather than kept as a live dashboard.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations the same way the seven sections above are — but each is a log, register, or completed periodic output a person or system consults for current status, not policy prose. Maintain each as living data and reference it from here rather than transcribing it into the narrative.

**Review Board Decision/Condition Tracking Record** *(`GV-4.4.3`)* — `[the log of every board decision against its use case, with the assigned tier, any conditions imposed and their owners, verification that conditions closed before certification, and escalation when the board can't decide or a team won't accept a condition]`

**AI/ML Vendor/Model Risk Escalation and Remediation Register** *(`GV-4.6.2`)* — `[the log of every AI/ML supplier or model finding escalated from technical assessments, with its severity, decided treatment, owner, and target date, tracked through to a closed disposition]`

**MITRE ATLAS Program-Level Threat Ranking, completed output** *(`GV-4.2.2`)* — `[the current ranking produced by applying Section 2's methodology to the program's actual mapped architecture and per-model findings]`

**AI/ML Use Case Inventory, populated register** *(`GV-4.1.1`, `GV-4.1.3`)* — `[the actual list of use-case entries found and tiered through Section 1's intake and discovery process, kept current as entries are added, reassessed, or closed]`

> **Note:** the Control-to-Requirement Traceability Record (`GV-4.5.2`) is not tracked here. Its own Supplemental Guidance states it "lives with the program's existing traceability tooling rather than in a document maintained by this capability" — reconciled against the OSCAL/SSP authoring path and the Security Controls Traceability Matrix (SCTM), not a document this compendium holds.
>
> **Note:** Section 5's row-level requirement-to-outcome crosswalk joins the Compliance domain's own Regulatory Compliance Mapping register rather than a second one kept here. This document carries the narrative determination and the named, owned gaps — not the granular crosswalk rows.
>
> **Note:** neither AI/ML model registry is tracked here as a document. The self-hosted registry (`AI-8.7`) is a separate, automatically-populated technical record; the vendor-hosted registry (`GV-4.6.3`) is a separate, event-driven record written once a model's organizational risk tier is assigned. A use case inventory entry may link to zero, one, or several entries in either. Both registries' identifying and governance-facing fields (registry identifier, vendor, deployment environment or endpoint, owner, criticality, classification) are summarized per model, together, in Section 7's Posture Report rather than restated here; the self-hosted registry's purely technical fields (artifact digest, training run and dataset versions, serving configuration) have no equivalent for a vendor-hosted model and, where they exist, stay in the registry itself rather than surfacing anywhere in this Charter.

---

## Approval

> Unlike the control-grounded plans in this template set, no single activity confers approval authority over this whole compendium. Each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Use Case Inventory and Risk Tiering | `[the AI/ML Governance Review Board chair]` |
| 2. Program-Level AI Threat Assessment | `[the ISSM, consistent with the SADD's own approval authority]` |
| 3. Responsible AI Policy and Principles | `[the authority the Security Policy Framework's tier structure assigns — mission owners, legal counsel, and the privacy function contribute]` |
| 4. AI/ML Governance Review Board | `[the AO, or the Security Governance and Steering Committee for a program small enough to discharge the board as a standing agenda item]` |
| 5. AI/ML Regulatory and Framework Mapping | `[the ISSM]` |
| 6. AI/ML Vendor/Model Risk Tiering | `[the ISSM, with Risk domain coordination for any residual routed to formal risk acceptance]` |
| 7. AI/ML Governance Posture Report | `[the AO, as the report's intended reader]` |

**Circulated To:** `[the AI/ML Governance Review Board, mission owners, legal counsel, the privacy function, and the data science population the charter's determinations bind]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> No single cadence governs this whole document. Each section revises on its own governing activity's triggers, aggregated here:

- **Use Case Inventory and Risk Tiering:** the program's defined review cadence, plus event triggers — a change to a use case's purpose, data sources, autonomy, or user population; a tier increase routes back through the Review Board (`GV-4.1`)
- **Program-Level AI Threat Assessment:** inherits the SADD's own revision trigger for the architecture baseline; annual for the threat ranking (`GV-4.2`)
- **Responsible AI Policy and Principles:** reviewed and revised through the Security Policy Framework's own Policy Lifecycle Management cadence rather than a workflow of its own (`GV-4.3`)
- **AI/ML Governance Review Board:** one-time charter issuance, revised when membership, scope, or decision-authority thresholds change; the review/approval workflow is event-driven; the OT-adjacent prohibited-use-case list is reviewed annually (`GV-4.4`, `AI-1.8.1`)
- **AI/ML Regulatory and Framework Mapping:** annual, plus whenever a binding framework, directive, or departmental policy changes (`GV-4.5`)
- **AI/ML Vendor/Model Risk Tiering:** annual, plus whenever the program's tailored baseline or supplier population changes (`GV-4.6`)
- **AI/ML Governance Posture Report:** exported on a committed cadence (quarterly, as a floor) as this document's own closing section, not revised like the rest; its per-model inventory refreshes continuously for self-hosted models as they're registered and event-driven for vendor-hosted models as they're onboarded and tiered (`GV-4.4.4`, `AI-8.7.1`, `AI-8.7.2`, `GV-4.6.3`)
