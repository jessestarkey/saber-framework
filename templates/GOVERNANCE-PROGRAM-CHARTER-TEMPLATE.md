# Governance Program Charter — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Governance Program Charter under the SABER (`GV-1` and `GV-2`, in [11-saber-governance.md](../framework/11-saber-governance.md)). Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this document is architecturally different from the other nine templates in this set.** The AMP, CMP, VPMP, KMP, DMP, ASP, AISP, IRP, and CP each rest on a real NIST control's policy and procedure pairing, such as AC-1 for the AMP and IR-8 for the IRP. The Governance Program Charter does not, since the framework's own artifact inventory marks it a **"proposed compendium"**. In other words, it simply bundles several independent Governance focus area outcomes into one file, grouping them by the audience that reads them, namely governance leadership, rather than by any shared control. The framework's Governance focus area file never mentions a "Governance Program Charter", so nothing in the source anticipates this document. Thus, building it is purely a scope and grouping exercise, not a framework correction. Each section below keeps its own independent NIST Control Mapping instead of sharing one, as the other nine templates do.
>
> 23 activities across two capabilities (`GV-1: Security Governance Structure`, `GV-2: Policy and Awareness`) route into this compendium. This template groups them by subject into **7 thematic sections**. Five of the seven sections' source outcomes also produce a log, register, or dashboard, which belongs in an **appendix** rather than the narrative body. This is the same reference-data split the AMP, CMP, and IRP templates use. The one exception is Section 2's Appointment Letter Register, which stays in the narrative body because it records who currently holds a role rather than logging events.
>
> **How this document relates to others:**
> - **Control grounding.** Unlike the AMP/CMP/VPMP/KMP/DMP/ASP/AISP/IRP/CP, no single control names this document. Each section's content is required by its own control citation, as listed below. The compendium itself is an optional document-management convenience, not an RMF naming requirement.
> - **The AI/ML Governance Charter.** That is a separate proposed compendium for a different audience, covering AI/ML governance determinations such as risk tiering, the Responsible AI policy, and the AI/ML Governance Review Board's own charter. It is built the same way as this one but kept as its own document.
> - **The Supply Chain Risk Management Plan (SCRM).** SCRM is a plan named in its own right and stays outside this compendium.
> - **The SSP.** Its Governance focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** none as a whole, since each section below carries its own independent citation. Sections 1 through 4 cite `PM-1` partial, `PM-1`/`PM-2`/`PM-13` partial, `PM-29`/`PM-6` partial, and `CM-3` partial, in that order. Sections 5 and 6 are explicitly left unmapped in source. Section 7 cites `PL-4` full and `PL-4(1)` full.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Governance focus area ISSE / PMO ISSE, with the ISSM and the chairs of the Steering Committee and Configuration Control Board]` |
| Approved By | `[the accountable authority for each section, as listed under Approval below. No single outcome confers approval authority over the whole compendium the way RC-4.1.2 or RS-4.1.2 do for the CP and IRP.]` |
| Source SADD Version | `[the SADD version whose Governance focus area outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the other nine templates in this set, no single "periodic review" activity governs this whole document. Instead, each section revises on its own governing activity's cadence and event triggers. See Periodic Review and Revision, below, for the aggregated list.

---

## Purpose and Scope

`[One paragraph: this Governance Program Charter consolidates the outputs of the Governance focus area's Security Governance Structure and Policy and Awareness capabilities into a single reference document for [program name]'s governance leadership. It covers the security policy framework and its lifecycle, the governance roles, responsibilities, and appointment structure, and the Security Governance and Steering Committee's charter and decision authority. It also covers the Configuration Control Board's charter and coordination scope, the policy exception approval authority, the Zero Trust maturity assessment and roadmap, and the rules of behavior and acceptable use policy.]`

---

## 1. Purpose, Scope, and Policy Framework

*Traces to `GV-1.1.1`, `GV-1.1.2`, `GV-1.1.3`, `GV-2.1.1`, `GV-2.1.2`, `GV-2.1.3`.*

`[This section defines the program's policy tier structure. It states what counts as a policy, a standard, and a procedure, which authority approves each tier, and how a lower-tier document cites the tier above it. It maps every policy and standard to the tailored control families and controls it satisfies, so a change to the control set can be traced back to the policies it affects. It states the taxonomy each policy is classified under, along with a scope and applicability statement naming the systems, enclaves, environments, and personnel each policy binds. It also names the drafting workflow, namely the author, required contributors, template, and coordination completed before formal review. Additionally, it sets the review cadence, off-cycle triggers, and approval authority for each tier. Finally, it defines the retirement process, where a superseding document names what it replaces, the old version is withdrawn from circulation, and an archived copy is retained for a set period.]`

---

## 2. Governance Roles, Responsibilities, and Appointments

*Traces to `GV-1.2.1`, `GV-1.2.2`, `GV-1.2.3`, `GV-1.2.4`, `GV-1.3.1`, `GV-1.3.2`, `GV-1.3.3`.*

`[This section defines each security function the program requires, including the ISSO, ISSM, ISSE, and AO. For each role, it states the accountabilities, decision authority, and presumed clearance or qualification. It binds every function to a named position in a responsibility matrix, which distinguishes who performs an activity from who approves it, is consulted on it, and is informed of it. For a DoD program, it codes each position to its DoD Cyber Workforce Framework work role and states the qualification DoDM 8140.03 requires for it. It states how each assigned person's qualification status is tracked against the responsibility matrix, so no one performs a role before qualifying. It states the cadence for reviewing the role definitions and matrix, including the reorganization, contract, or boundary changes that trigger an off-cycle correction. It also gives the appointment letter template's required fields, namely the individual, role, covered system or boundary, authority conferred, responsibilities accepted, effective date, and signatures. It describes the process for issuing a signed letter for every assigned role and tracking it in a register. Finally, it names the triggers that require reissuing or terminating a letter and updating the register within a set period. These triggers are a departure, a position change, or a change in covered boundary or authority.]`

---

## 3. Security Governance and Steering Committee

*Traces to `GV-1.4.1`, `GV-1.4.2`.*

`[This section charters the Security Governance and Steering Committee. It states the committee's purpose, scope, standing membership by position, and quorum, along with its relationship to the AO, the ISSM, and the program's other decision forums. It also states what the committee is explicitly not authorized to decide on its own. It sets the standing meeting cadence and the out-of-cycle escalation path for decisions. Finally, it states which decisions the committee makes itself, which it only recommends to the AO, and the risk, cost, or schedule threshold that moves a decision from one tier to the other.]`

---

## 4. Configuration Control Board

*Traces to `GV-1.5.1`, `GV-1.5.2`.*

`[This section charters the Configuration Control Board. It states the board's purpose, scope, standing membership by position, and quorum, plus the authority threshold above which a change must escalate to the Steering Committee or the AO. It sets the board's standing meeting cadence and the out-of-cycle path for emergency changes. It also names which asset-scoped change-review processes route their changes through the board for coordination.]`

---

## 5. Policy Exception Authority

*Traces to `GV-2.2.1`.*

`[This section defines the exception request process. Each request must state the specific policy requirement being deviated from, the justification, the scope of the deviation, the compensating measures proposed, and a requested duration. An exception without an expiration date is not permitted, since it amounts to a policy change made through the wrong channel. The section also names the approval authority for each exception, tiered by the level of risk the deviation creates.]`

---

## 6. Zero Trust Maturity and Roadmap

*Traces to `GV-1.6.1`, `GV-1.6.2`, `GV-1.6.3`.*

`[This section states the program's current maturity rating against each pillar of the zero trust reference architecture. Every rating is evidenced by an implemented outcome rather than by opinion. It compares that assessment against the required target level and turns each gap into a roadmap entry with a named owner, its dependencies, and a target date. It also states the cadence for tracking roadmap entries to closure and rerunning the maturity assessment, and how the roadmap is updated to reflect delivered capability or a revised target level.]`

---

## 7. Rules of Behavior and Acceptable Use

*Traces to `GV-2.4.1`, `GV-2.4.3`.*

`[This section states the rules of behavior and acceptable use provisions the bound population must follow. These cover responsibilities and expected behavior for information and system use, restrictions on external sites, social media, and public posting, and the prohibition on reusing organization-issued identifiers and authenticators elsewhere. It names where the rules are published so every bound individual can reach them. It also defines the escalation path for an individual who has not acknowledged the rules within the required period or is found to have violated them. That path covers the access consequence, the referral within the security organization, and the point at which the matter is handed off outside it. The process for collecting acknowledgments is tracked separately, not here.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations, just like the seven sections above. However, each is a log, register, or dashboard that a person or system consults for current status, not policy prose. Maintain each as living data and reference it from here instead of transcribing it into the narrative.

**Governance Decision/Action Item Log** *(`GV-1.4.3`)*: `[the log of every committee decision and action item, with its owner, due date, and current status, carried forward to each meeting until closed]`

**Security Program Metrics/Posture Dashboard** *(`GV-1.4.4`)*: `[the leadership-facing dashboard reporting the program's security posture. It pulls its figures from the risk register, the POA&M, compliance status, the AI/ML governance estate, and detection and response feeds instead of recalculating them]`

**Board Decision and Escalation Log** *(`GV-1.5.3`)*: `[the log of every change the configuration control board coordinated or escalated, its disposition, and the asset-scoped process it came from]`

**Policy Exception Register and Trend Report** *(`GV-2.2.2`, `GV-2.2.3`)*: `[the register of every granted exception with its scope, compensating measures, and expiration date, checked against those expirations. It also includes the periodic report on the exception population, which shows where the policy set and operational reality diverge]`

**User Acknowledgment Record** *(`GV-2.4.2`)*: `[the record of each individual's acknowledgment that they have read, understood, and agree to the rules of behavior, including the version acknowledged. It is collected before access is granted and re-collected on cycle or whenever the rules change]`

---

## Approval

> Unlike the other nine templates, no single activity confers approval authority over this whole compendium. Instead, each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Policy Framework | `[the authority each policy tier's structure assigns, see GV-1.1.1]` |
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

- **Policy Framework and Lifecycle:** each policy tier's own review cadence, plus event triggers such as a boundary change, a re-categorization, an AO retailoring of the control set, or a serious incident (`GV-1.1`, `GV-2.1`)
- **Roles, Responsibilities, and Appointments:** the program's defined cadence, and after any reorganization, contract change, or boundary change. Appointment letters revise on personnel change, within the period the program sets (`GV-1.2`, `GV-1.3`)
- **Steering Committee and Configuration Control Board charters:** one-time issuance, revised when membership, scope, or decision-authority thresholds change (`GV-1.4`, `GV-1.5`)
- **Policy Exception Authority:** event-driven, revised when the approval-tier alignment to risk tolerance changes (`GV-2.2`)
- **Zero Trust Maturity and Roadmap:** annual reassessment at minimum, plus whenever the target level itself is revised (`GV-1.6`)
- **Rules of Behavior and Acceptable Use:** event-driven, revised whenever the rules themselves change (`GV-2.4`)
