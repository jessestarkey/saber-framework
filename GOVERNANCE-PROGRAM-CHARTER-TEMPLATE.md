# Governance Program Charter — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Governance Program Charter per the SABER framework (`saber-framework` repo, `GV-1` and `GV-2`). Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this document is architecturally different from the other nine templates in this set.** The AMP, CMP, VPMP, KMP, DMP, ASP, AISP, IRP, and CP are each grounded in a real NIST control's policy/procedure pairing — the AMP in AC-1, the IRP in IR-8, and so on. The Governance Program Charter is not. It is marked a **"proposed compendium"** in the framework's own artifact inventory: a pure document-management bundling of several independently-existing Governance domain outcomes into one file, grouped by the audience that reads them (governance leadership) rather than by any shared control. A full-text search of the framework's Governance domain file for "Governance Program Charter" returns zero matches — nothing in the source anticipates this document; building it is entirely a scope-and-grouping exercise, not a framework correction. Each section below keeps its own independent NIST Control Mapping rather than sharing one the way the other nine templates' content does.
>
> 22 activities across two capabilities (`GV-1: Security Governance Structure`, `GV-2: Policy and Awareness`) route into this compendium. This template groups them into **7 thematic sections** by subject. Five of the seven sections' source outcomes also produce a log, register, or dashboard that belongs in an **appendix** rather than the narrative body — the same reference-data split the AMP, CMP, and IRP templates use — except Section 2's Appointment Letter Register, which stays in the narrative body: it's a state-of-position record ("who currently holds a role"), not an event log.
>
> **What this document is, and is not:**
> - **Not a control-grounded plan.** Unlike the AMP/CMP/VPMP/KMP/DMP/ASP/AISP/IRP/CP, no single control names this document. Each section's content is independently required by its own control citation (see below); the compendium itself is optional document-management convenience, not an RMF or JSIG naming requirement.
> - **Not the AI/ML Governance Charter.** That is a separate proposed compendium for a different audience — AI/ML governance-specific determinations (risk tiering, the Responsible AI policy, the AI/ML Governance Review Board's own charter) — built the same way as this one but kept as its own document rather than folded in here.
> - **Not the Supply Chain Risk Management Plan (SCRM).** SCRM is a real, independently-named plan in its own right, not a compendium ingredient.
> - **Not the SSP.** The SSP's Governance domain outcome narratives point here for specifics rather than restating them.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** none as a whole — see each section below for its own independent citation: Section 1 (`PM-1` partial), Section 2 (`PM-1`/`PM-2` partial), Section 3 (`PM-29`/`PM-6` partial), Section 4 (`CM-3` partial), Section 5 (none — explicitly left unmapped in source), Section 6 (none — explicitly left unmapped in source), Section 7 (`PL-4` full, `PL-4(1)` full).

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Governance domain ISSE / PMO ISSE, with the ISSM and the chairs of the Steering Committee and Configuration Control Board]` |
| Approved By | `[the accountable authority for each section — see Approval, below, since no single outcome confers approval authority over the whole compendium the way RC-4.1.2 or RS-4.1.2 do for the CP and IRP]` |
| Source SADD Version | `[the SADD version whose Governance domain outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the other nine templates in this set, there is no single "periodic review" activity governing this whole document — each section revises on its own governing activity's cadence and event triggers. See Periodic Review and Revision, below, for the aggregated list.

---

## Purpose and Scope

`[One paragraph: this Governance Program Charter consolidates the security policy framework and its lifecycle, the governance roles/responsibilities/appointment structure, the Security Governance and Steering Committee's charter and decision authority, the Configuration Control Board's charter and coordination scope, the policy exception approval authority, the Zero Trust maturity assessment and roadmap, and the rules of behavior and acceptable use policy produced across the Governance domain's Security Governance Structure and Policy and Awareness capabilities into a single reference document for [program name]'s governance leadership.]`

---

## 1. Purpose, Scope, and Policy Framework

*Traces to `GV-1.1.1`, `GV-1.1.2`, `GV-1.1.3`, `GV-2.1.1`, `GV-2.1.2`, `GV-2.1.3`.*

`[This section defines the program's policy tier structure — what counts as a policy, a standard, and a procedure, which authority approves each tier, and how a lower-tier document cites the tier above it — and maps every policy and standard to the tailored control families and controls it satisfies, so a change to the control set can be traced back to the policies it affects. It states the taxonomy each policy is classified under and the scope and applicability statement naming the systems, enclaves, environments, and personnel each policy binds. It also names the drafting workflow (author, required contributors, template, and coordination completed before formal review), the review cadence and off-cycle triggers with the approval authority for each tier, and the retirement process by which a superseding document names what it replaces, the old version is withdrawn from circulation, and an archived copy is retained for a set period.]`

---

## 2. Governance Roles, Responsibilities, and Appointments

*Traces to `GV-1.2.1`, `GV-1.2.2`, `GV-1.2.3`, `GV-1.3.1`, `GV-1.3.2`, `GV-1.3.3`.*

`[This section defines each security function the program requires — including the ISSO, ISSM, ISSE, and AO — stating each role's accountabilities, decision authority, and presumed clearance or qualification, and binds every function to a named position in a responsibility matrix that distinguishes who performs an activity from who approves, is consulted on, and is informed of it. It states the cadence for reviewing the role definitions and matrix, including the reorganization, contract, or boundary changes that trigger an off-cycle correction. It also gives the appointment letter template's required fields (individual, role, covered system or boundary, authority conferred, responsibilities accepted, effective date, and signatures), the process for issuing a signed letter for every assigned role and tracking it in a register, and the trigger points — departure, position change, or a change in covered boundary or authority — that require a letter to be reissued or terminated and the register updated within a set period.]`

---

## 3. Security Governance and Steering Committee

*Traces to `GV-1.4.1`, `GV-1.4.2`.*

`[This section charters the Security Governance and Steering Committee: its purpose, scope, standing membership by position, quorum, its relationship to the AO, the ISSM, and the program's other decision forums, and what it is explicitly not authorized to decide on its own. It sets the committee's standing meeting cadence and out-of-cycle escalation path, and states which decisions the committee makes itself, which it only recommends to the AO, and the risk, cost, or schedule threshold that moves a decision from one tier to the other.]`

---

## 4. Configuration Control Board

*Traces to `GV-1.5.1`, `GV-1.5.2`.*

`[This section charters the Configuration Control Board: its purpose, scope, standing membership by position, quorum, and the authority threshold above which a change must escalate to the Steering Committee or the AO. It sets the board's standing meeting cadence, the out-of-cycle path for emergency changes, and which asset-scoped change-review processes route their changes through the board for coordination.]`

---

## 5. Policy Exception Authority

*Traces to `GV-2.2.1`.*

`[This section defines the exception request process: each request must state the specific policy requirement being deviated from, the justification, the scope of the deviation, the compensating measures proposed, and a requested duration — an exception without an expiration date is a policy change made through the wrong channel and is not permitted. It names the approval authority for each exception, tiered by the level of risk the deviation creates.]`

---

## 6. Zero Trust Maturity and Roadmap

*Traces to `GV-1.6.1`, `GV-1.6.2`, `GV-1.6.3`.*

`[This section states the program's current maturity rating against each pillar of the zero trust reference architecture, with every rating evidenced by an implemented outcome rather than by opinion. It compares that assessment against the required target level and translates each gap into a roadmap entry with a named owner, its dependencies, and a target date. It also states the cadence on which roadmap entries are tracked to closure and the maturity assessment is rerun, and how the roadmap is updated to reflect delivered capability or a revised target level.]`

---

## 7. Rules of Behavior and Acceptable Use

*Traces to `GV-2.4.1`, `GV-2.4.3`.*

`[This section states the rules of behavior and acceptable use provisions the bound population must follow — responsibilities and expected behavior for information and system use, restrictions on external sites, social media, and public posting, and the prohibition on reusing organization-issued identifiers and authenticators elsewhere — and names where they are published so every bound individual can reach them. It defines the escalation path for an individual who has not acknowledged the rules within the required period or is found to have violated them: the access consequence, the referral within the security organization, and the point at which the matter is handed off outside it. The process for collecting acknowledgments itself is tracked separately, not here.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations the same way the seven sections above are — but each is a log, register, or dashboard a person or system consults for current status, not policy prose. Maintain each as living data and reference it from here rather than transcribing it into the narrative.

**Governance Decision/Action Item Log** *(`GV-1.4.3`)* — `[the log of every committee decision and action item, its owner, due date, and current status, carried forward to each meeting until closed]`

**Security Program Metrics/Posture Dashboard** *(`GV-1.4.4`)* — `[the leadership-facing dashboard reporting the program's security posture, pulling its figures from the risk register, the POA&M, compliance status, the AI/ML governance estate, and detection/response feeds rather than recalculating them]`

**Board Decision and Escalation Log** *(`GV-1.5.3`)* — `[the log of every change the configuration control board coordinated or escalated, its disposition, and which asset-scoped process it came from]`

**Policy Exception Register and Trend Report** *(`GV-2.2.2`, `GV-2.2.3`)* — `[the register of every granted exception with its scope, compensating measures, and expiration date, checked against those expirations, plus the periodic report on the exception population showing where the policy set and operational reality diverge]`

**User Acknowledgment Record** *(`GV-2.4.2`)* — `[the record of each individual's acknowledgment that they have read, understood, and agree to the rules of behavior, including the version acknowledged, collected before access is granted and re-collected on cycle or whenever the rules change]`

---

## Approval

> Unlike the other nine templates, no single activity confers approval authority over this whole compendium. Each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Policy Framework | `[the authority each policy tier's structure assigns — see GV-1.1.1]` |
| 2. Roles, Responsibilities, and Appointments | `[the ISSM, per the appointing official's authority under GV-1.3]` |
| 3. Steering Committee | `[the AO]` |
| 4. Configuration Control Board | `[the AO or the Steering Committee, per the board's own charter]` |
| 5. Policy Exception Authority | `[the AO]` |
| 6. Zero Trust Maturity and Roadmap | `[the ISSM, reported to the Steering Committee]` |
| 7. Rules of Behavior and Acceptable Use | `[the AO]` |

**Circulated To:** `[the Security Governance and Steering Committee, the Configuration Control Board, and the ISSO/ISSM population named in the appointment register]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> No single cadence governs this whole document. Each section revises on its own governing activity's triggers, aggregated here:

- **Policy Framework and Lifecycle:** each policy tier's own review cadence, plus event triggers — a boundary change, a re-categorization, an AO retailoring of the control set, or a serious incident (`GV-1.1`, `GV-2.1`)
- **Roles, Responsibilities, and Appointments:** the program's defined cadence and after any reorganization, contract change, or boundary change; appointment letters specifically on personnel change, within the period the program sets (`GV-1.2`, `GV-1.3`)
- **Steering Committee and Configuration Control Board charters:** one-time issuance, revised when membership, scope, or decision-authority thresholds change (`GV-1.4`, `GV-1.5`)
- **Policy Exception Authority:** event-driven, revised when the approval-tier alignment to risk tolerance changes (`GV-2.2`)
- **Zero Trust Maturity and Roadmap:** annual reassessment, as a floor, plus whenever the target level itself is revised (`GV-1.6`)
- **Rules of Behavior and Acceptable Use:** event-driven, revised whenever the rules themselves change (`GV-2.4`)
