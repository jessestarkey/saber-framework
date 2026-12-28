# Compliance Program Plan — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Compliance Program Plan under the SABER (`CO-1`, `CO-2.2`, `CO-2.3`, `CO-3`, in [13-saber-compliance.md](../framework/13-saber-compliance.md)). Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this document is architecturally like the Governance Program Charter, the AI/ML Governance Charter, and the Risk Management Program Charter.** No outcome under `CO-1`, `CO-2.2`, `CO-2.3`, or `CO-3` claims a control whose own subject is a named plan. `CO-1.1` (Regulatory Compliance Mapping) carries **no NIST Control Mapping at all**, which its own source text declines at length. Meanwhile, `CO-2.2`, `CO-2.3`, and `CO-3.1`/`CO-3.2` each carry only partial claims, split across as many as four disjoint sibling outcomes. For example, `CA-2` alone is split four ways, across the Risk focus area's Security Assessment Plan and SAR and two of this plan's own sections. That is the widest disjoint split anywhere in this framework. The Compliance focus area file never uses the terms "Compliance Program Plan" or "compendium" at all. Thus, this is a **proposed compendium**, namely a document-management bundle for the audience that reads compliance-program policy material, not a control-grounded plan.
>
> **The privacy plan is a separate document.** The Privacy Program Management outcome (`CO-4.1`), whose plan is the Privacy Program Charter and Policy, claims nine controls in full and `PM-22` in part, including `PM-18`, whose own NIST title is literally "Privacy Program Plan." That makes it a real governing plan rather than ungrounded bundling, so it belongs in no compendium. Instead, it stands as its own document, `PRIVACY-PROGRAM-CHARTER-AND-POLICY-TEMPLATE.md`, which this compendium sits alongside.
>
> 12 activities across four capabilities (`CO-1.1`, `CO-2.2`, `CO-2.3`, `CO-3`) route into this compendium. Three of them, `CO-2.2`, `CO-2.3`, and `CO-3.2`, have no other narrative home in this framework's inventory. Only their live outputs are tracked elsewhere, namely a dated calendar, a determination record, and an intake record. Therefore, this template gives the decide-once content that produces those outputs its governing-plan home. The template groups the narrative content into **5 thematic sections**. Nine items are dated schedules, populated registers, or completed reports, which belong in an **appendix** rather than the narrative body, and every section in this compendium produces at least one of them.
>
> **How this document relates to others:**
> - **The Continuous Monitoring Plan (ConMon).** `CO-2.1` is independently grounded in `CA-1`, following the same `-1`-family pattern as the AMP (`AC-1`) and the CMP (`CM-1`). It is a separate governing plan outside this compendium.
> - **The Privacy Impact Assessment (PIA).** The framework's own rule-1 list explicitly names `CO-4.2` among the RMF artifacts that stay separate no matter what.
> - **The Privacy Program Charter and Policy.** As noted above, it is its own standalone plan, and this compendium never restates its content.
> - **The Security Assessment Plan, SAR, and RAR.** These are RMF-named package artifacts the Risk focus area owns. This plan's Sections 2 and 3 state the scheduling and scope *methodology* those artifacts are built against, but they don't restate the artifacts themselves.
> - **The Security Implementation Plan.** It selects the GRC platform or audit-management tool that implements this plan, and it is the record of that selection. This plan states each determination, such as the assessor-independence criteria and the audit charter's scope, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Compliance focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** none as a whole, since each section below carries its own independent citation. Sections 1 and 5 carry none, as explicitly declined in source. Section 2 cites `CA-2` partial, `CA-2(1)` full, `CA-2(3)` full, and `CA-7(1)` full. Section 3 cites `CA-2` partial, `CA-2(2)` full, and `CA-7(5)` full. Section 4 cites `PM-14` full.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Plan Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Compliance focus area ISSE / PMO ISSE, with the internal audit function and program counsel]` |
| Approved By | `[the accountable authority for each section, as listed under Approval below, since no single outcome confers approval authority over the whole compendium]` |
| Source SADD Version | `[the SADD version whose Compliance focus area outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the control-grounded plans in this template set, no single "periodic review" activity governs this whole document. Instead, each section revises on its own governing activity's cadence and event triggers. See Periodic Review and Revision, below, for the aggregated list.

---

## Purpose and Scope

`[One paragraph: this Compliance Program Plan consolidates content produced across the Compliance focus area into a single reference document for [program name]'s compliance-program stakeholders. It covers the regulatory and framework requirement mapping methodology, the control assessment scheduling and assessor coordination criteria, and the security control assessment's scope and methodology. It also covers the internal audit program's charter and schedule and the external audit coordination process.]`

---

## 1. Regulatory and Framework Requirement Mapping

*Traces to `CO-1.1.1`, `CO-1.1.2`, `CO-1.1.3`.*

`[This section identifies every statutory, contractual, and framework obligation binding the program. For each one, it names the instrument, the authority or contract clause that binds the program to it, and the part of the program it reaches. Obligations most often enter through contract flow-down rather than published statute, so the contract file is read alongside public sources rather than instead of them. The section states the method for decomposing each instrument into discrete, testable requirements and mapping each one to the specific outcomes or control implementations that satisfy it. Decomposition goes down to the requirement itself rather than stopping at a framework's top-level focus area, since a crosswalk drawn at that altitude cannot be checked for truth. Any requirement with no matching control is recorded as a gap with a named owner and a path to closure. Finally, the section assigns a named position to monitor the statutory, acquisition, and framework landscape. That position re-runs the inventory and gap analysis whenever an instrument changes, a new clause is flowed down, or the program takes on a new holding or mission. Notably, a contract modification, not a new publication, is the trigger most often missed.]`

---

## 2. Control Assessment Scheduling and Assessor Coordination

*Traces to `CO-2.2.1`, `CO-2.2.2`.*

`[This section states the method for placing each control into a frequency tier and laying those tiers onto a recurring calendar, within whatever frequencies the program's continuous monitoring plan permits. Tiers reflect how quickly a control's implementation decays and what its failure would cost, rather than spreading control families evenly across the year. The section names the assessor or team assigned to each scheduled cycle and states the degree of independence that cycle requires. Independence is a property of the reporting line rather than of the employer, so an assessor who reports to the owner of the system they assess is not independent, no matter what the contract says. The section also sets in advance the criteria for accepting an external assessment result in place of assessing a control directly. These criteria include what a cloud provider's or shared-service provider's authorization package must contain and how current it must be. The dated calendar produced from this method is maintained separately. This section covers only the method and the assessor and acceptance criteria behind it.]`

---

## 3. Security Control Assessment Scope and Methodology

*Traces to `CO-2.3.1`, `CO-2.3.3`.*

`[This section fixes which controls each assessment covers, whether the initial assessment for authorization, the annual cycle, or a change-driven assessment, and which examine, interview, or test methods determine effectiveness for each. It also fixes which specialized assessment forms each assessment's scope includes, such as vulnerability scanning, malicious user testing, and insider threat assessment. Specialized forms are chosen against the program's actual threat picture rather than included wholesale. Committing to more than an assessment can complete means something gets silently dropped instead of deliberately excluded. Any surface that genuinely cannot be assessed within an assessment must be stated explicitly, since an unstated gap reads as coverage in the resulting determination. Findings from each assessment are routed into the program's existing risk register and POA&M rather than tracked in a separate record kept here. The execution record and the completed determination are maintained elsewhere, so this section covers only scope, methodology, and the routing of findings.]`

---

## 4. Internal Audit Program

*Traces to `CO-3.1.1`, `CO-3.1.2`, `CO-3.1.4`.*

`[This section charters the internal audit function. It states the authority under which the function may examine any program process and the reporting line that keeps it independent of what it audits. It also names the specific population of plans and procedures in scope and the criteria for recording a divergence from documented process as a finding. Independence is a property of the reporting line rather than of title. For example, an ISSM auditing plans the ISSM wrote counts as self-review, regardless of how the role is labeled. The in-scope population is named as specific plans and procedures rather than a general category, since a vaguely scoped audit only ever reaches whatever records happen to be convenient. The audit schedule is laid against the program's approved assessment cadence and against remediation-priority risk, rather than an even rotation. Each engagement compares documented process against the records it should have produced, the system state it should have left, and the accounts of the people who actually perform the process. It does not rely only on the people who own the process, since the divergence worth finding usually lies between what an owner believes happens and what the performer has found workable. Finally, the charter itself is reviewed on the program's defined cadence and whenever the audit function's mandate or the program's structure changes. Its scope, independence arrangement, and finding criteria are then updated to match. The independence and reporting-line arrangement is checked first, since organizational growth most often erodes it without anyone deciding to.]`

---

## 5. External Audit Coordination

*Traces to `CO-3.2.1`, `CO-3.2.2`.*

`[This section establishes the intake path by which an external audit request or notification reaches a named position rather than a shared inbox. The intake records the requesting body, the authority it audits under, the scope and period the request covers, and the response deadline. A request that exceeds what the body's governing instrument entitles it to reach is negotiated before it is answered, not after. The response is routed through a single coordinating point, which assembles the requested artifacts from the program's existing evidence repository instead of asking each artifact's original author for a fresh copy. That point reviews every artifact for classification, marking, and releasability before it leaves the program, and it records what was furnished, to whom, and when. The releasability review is the step that cannot be skipped under deadline pressure. An artifact that is fine for internal use can carry markings or sensitivity that change once it leaves the program, and an aggregate response can be more sensitive than any single document inside it.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations, just like the five sections above. However, each is a dated schedule, a populated register, or a completed report that a person or system consults for current status, not policy prose. Maintain each as living data and reference it from here instead of transcribing it into the narrative.

**Requirement-to-Control Mapping / Gap Analysis Register** *(`CO-1.1.2`)*: `[the populated crosswalk itself, listing every decomposed requirement, the outcome or control implementation that satisfies it, and every unmatched requirement recorded as a gap with its owner]`

**Control Assessment Calendar/Cadence** *(`CO-2.2.1`)*: `[the actual dated calendar produced by applying Section 2's tiering method to the program's tailored control set]`

**Assessment Completion Tracking** *(`CO-2.2.3`)*: `[tracking of each scheduled cycle from assignment through delivered determination, surfaced through the Compliance Posture Dashboard rather than a tracker of its own]`

**Security Control Assessment Determination Record** *(`CO-2.3.2`)*: `[the completed determination for every control in each assessment's scope, with supporting evidence and the specific weakness behind any determination other than satisfied]`

**Audit Schedule/Cadence** *(`CO-3.1.2`)*: `[the actual dated internal audit schedule, laid against the ConMon's approved cadence and the program's remediation priorities]`

**Audit Findings Tracking** *(`CO-3.1.3`)*: `[tracking of every internal audit finding to a disposition, surfaced through the Compliance Posture Dashboard rather than a tracker of its own]`

**External Audit Intake Record** *(`CO-3.2.1`)*: `[the log of every external audit request or notification received, with its requesting body, authority, scope, period, and deadline]`

**External Audit Response Package** *(`CO-3.2.2`)*: `[the furnished evidence set for a specific external audit engagement, recording what was assembled, reviewed for releasability, and provided, to whom, and when]`

**External Audit Findings Tracking** *(`CO-3.2.3`)*: `[tracking of every external audit finding through the program's own registers to a recorded closure, confirmed on the auditor's record as well as the program's]`

---

## Approval

> Unlike the control-grounded plans in this template set, no single activity confers approval authority over this whole compendium. Instead, each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Regulatory and Framework Requirement Mapping | `[the ISSM]` |
| 2. Control Assessment Scheduling and Assessor Coordination | `[the AO, as the party who accepts an external assessment result in place of the program's own]` |
| 3. Security Control Assessment Scope and Methodology | `[the AO]` |
| 4. Internal Audit Program | `[the accountable authority the audit function's reporting line names, independent of the processes it audits]` |
| 5. External Audit Coordination | `[the ISSM, with program counsel for releasability determinations]` |

**Circulated To:** `[the internal audit function, the assessor population and any leveraged external assessors, mission owners whose processes are in scope, and program counsel]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> No single cadence governs this whole document. Each section revises on its own governing activity's triggers, aggregated here:

- **Regulatory and Framework Requirement Mapping:** annual, plus whenever an instrument is revised, a new clause is flowed down, or the program takes on a holding or mission that brings new requirements into scope (`CO-1.1`)
- **Control Assessment Scheduling and Assessor Coordination:** annual, bounded by the ConMon's own approved frequencies (`CO-2.2`)
- **Security Control Assessment Scope and Methodology:** annual, as the cycle recurs, and before any change-driven assessment whose scope differs (`CO-2.3`)
- **Internal Audit Program:** the charter is reviewed annually and whenever the audit function's mandate or the program's organizational structure changes. The schedule runs against the ConMon's cadence and remediation priorities (`CO-3.1`)
- **External Audit Coordination:** event-driven, revised as intake and coordination practice matures with experience (`CO-3.2`)
- **Any section:** a product substitution recorded in the Security Implementation Plan, for any product the section names
