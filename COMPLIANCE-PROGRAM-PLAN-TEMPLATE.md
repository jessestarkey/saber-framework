# Compliance Program Plan — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Compliance Program Plan per the SABER framework (`saber-framework` repo, `CO-1`, `CO-2.2`, `CO-2.3`, `CO-3`). Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this document is architecturally like the Governance Program Charter, the AI/ML Governance Charter, and the Risk Management Program Charter.** No outcome under `CO-1`, `CO-2.2`, `CO-2.3`, or `CO-3` claims a control whose own subject is a named plan. `CO-1.1` (Regulatory Compliance Mapping) carries **no NIST Control Mapping at all**, explicitly declined at length in its own source text; `CO-2.2`, `CO-2.3`, and `CO-3.1`/`CO-3.2` each carry only partial claims split across as many as four disjoint sibling outcomes — `CA-2` alone is split four ways across the Risk domain's Security Assessment Plan and SAR and two of this plan's own sections, the widest disjoint split found anywhere in this framework. A full-text search of the Compliance domain file for "Compliance Program Plan" and "compendium" returns zero matches. This is a **proposed compendium**: a document-management bundling for the audience that reads compliance-program policy material, not a control-grounded plan.
>
> **A privacy plan used to live here and doesn't anymore.** This compendium originally bundled Privacy Program Charter and Policy content as one of three ingredients — but that outcome (`CO-4.1`) claims six full controls, including `PM-18`, whose own NIST title is literally "Privacy Program Plan." That's not ungrounded bundling; it's a real governing plan that had been mis-filed. It was elevated to its own standalone document, `PRIVACY-PROGRAM-CHARTER-AND-POLICY-TEMPLATE.md`, in the same pass that built this one.
>
> 12 activities across four capabilities (`CO-1.1`, `CO-2.2`, `CO-2.3`, `CO-3`) route into this compendium. Three of them — `CO-2.2`, `CO-2.3`, and `CO-3.2` — had no narrative representation anywhere in this framework's inventory before this template's construction; only their live outputs (a dated calendar, a determination record, an intake record) were tracked, with no governing-plan home for the decide-once content that produces them. This template groups the narrative content into **5 thematic sections**. Nine items are dated schedules, populated registers, or completed reports that belong in an **appendix** rather than the narrative body — every section this compendium holds throws off at least one.
>
> **What this document is, and is not:**
> - **Not the Continuous Monitoring Plan (ConMon).** `CO-2.1` is independently grounded via `CA-1` on the same `-1`-family pattern as the AMP (`AC-1`) and the CMP (`CM-1`) — a real, separate governing plan, not part of this compendium.
> - **Not the Privacy Impact Assessment (PIA).** `CO-4.2` is named explicitly in the framework's own rule-1 list of RMF/JSIG artifacts that stay separate no matter what.
> - **Not the Privacy Program Charter and Policy.** See above — elevated to its own standalone plan; this compendium never restates its content.
> - **Not the Security Assessment Plan, SAR, or RAR.** These are RMF/JSIG-named package artifacts the Risk domain owns. This plan's Sections 2 and 3 state the scheduling and scope *methodology* those artifacts are built against; they don't restate the artifacts themselves.
> - **Not the Security Implementation Plan.** This plan states the determination itself — the assessor-independence criteria, the audit charter's scope — not the specific GRC platform or audit-management tool that implements it.
> - **Not the SSP.** The SSP's Compliance domain outcome narratives point here for specifics rather than restating them.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** none as a whole — see each section below for its own independent citation: Section 1 (none — explicitly declined in source), Section 2 (`CA-2` partial, `CA-2(1)` full, `CA-2(3)` full, `CA-7(1)` full), Section 3 (`CA-2` partial, `CA-2(2)` full, `CA-7(5)` full), Section 4 (`PM-14` full), Section 5 (none — explicitly declined in source).

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Plan Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Compliance domain ISSE / PMO ISSE, with the internal audit function and program counsel]` |
| Approved By | `[the accountable authority for each section — see Approval, below, since no single outcome confers approval authority over the whole compendium]` |
| Source SADD Version | `[the SADD version whose Compliance domain outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the control-grounded plans in this template set, there is no single "periodic review" activity governing this whole document — each section revises on its own governing activity's cadence and event triggers. See Periodic Review and Revision, below, for the aggregated list.

---

## Purpose and Scope

`[One paragraph: this Compliance Program Plan consolidates the regulatory and framework requirement mapping methodology, the control assessment scheduling and assessor coordination criteria, the annual security review's scope and methodology, the internal audit program's charter and schedule, and the external audit coordination process produced across the Compliance domain into a single reference document for [program name]'s compliance-program stakeholders.]`

---

## 1. Regulatory and Framework Requirement Mapping

*Traces to `CO-1.1.1`, `CO-1.1.2`, `CO-1.1.3`.*

`[This section identifies every statutory, contractual, and framework obligation binding the program — the instrument, the authority or contract clause that binds the program to it, and which part of the program it reaches — noting that obligations most often enter through contract flow-down rather than published statute, so the contract file is read alongside public sources rather than instead of them. It states the method for decomposing each instrument into discrete, testable requirements and mapping each one to the specific outcomes or control implementations that satisfy it, decomposing down to the requirement itself rather than stopping at a framework's top-level domain, since a crosswalk drawn at that altitude cannot be checked for truth. It records any requirement with no matching control as a gap with a named owner and a path to closure. It assigns a named position to monitor the statutory, acquisition, and framework landscape and to re-run the inventory and gap analysis whenever an instrument changes, a new clause is flowed down, or the program takes on a new holding or mission — noting that a contract modification, not a new publication, is the trigger most often missed.]`

---

## 2. Control Assessment Scheduling and Assessor Coordination

*Traces to `CO-2.2.1`, `CO-2.2.2`.*

`[This section states the method for placing each control into a frequency tier and laying those tiers onto a recurring calendar, within whatever frequencies the program's continuous monitoring plan permits, tiering by how quickly a control's implementation decays and by what its failure would cost rather than by spreading control families evenly across the year. It names the assessor or team assigned to each scheduled cycle and states the degree of independence that cycle requires, treating independence as a property of the reporting line rather than of the employer — an assessor who reports to the owner of the system they assess is not independent no matter what the contract says. It sets in advance the criteria for accepting an external assessment result in place of assessing a control directly, including what a cloud provider's or shared-service provider's authorization package must contain and how current it must be. The dated calendar produced from this method is maintained separately; this section covers only the method and the assessor and acceptance criteria behind it.]`

---

## 3. Annual Security Review Scope and Methodology

*Traces to `CO-2.3.1`, `CO-2.3.3`.*

`[This section fixes which controls the annual review cycle covers, which examine, interview, or test methods are used to determine effectiveness for each, and which specialized assessment forms — vulnerability scanning, malicious user testing, insider threat assessment, and similar — are included in that cycle's scope. It states that specialized forms are chosen against the program's actual threat picture rather than included wholesale, since committing to more than the cycle can complete means something gets silently dropped instead of deliberately excluded. It requires any surface that genuinely cannot be assessed within the cycle to be stated explicitly, since an unstated gap reads as coverage in the resulting determination. It states that findings produced by the cycle are routed into the program's existing risk register and POA&M rather than tracked in a separate record kept here. The execution record and the completed determination themselves are maintained elsewhere; this section covers only scope, methodology, and the routing of findings.]`

---

## 4. Internal Audit Program

*Traces to `CO-3.1.1`, `CO-3.1.2`, `CO-3.1.4`.*

`[This section charters the internal audit function: the authority under which it may examine any program process, the reporting line that keeps it independent of what it audits, the specific population of plans and procedures in scope, and the criteria for recording a divergence from documented process as a finding. It treats independence as a property of the reporting line rather than of title, so that, for example, an ISSM auditing plans the ISSM wrote counts as self-review regardless of how the role is labeled, and it names the in-scope population as specific plans and procedures rather than as a general category, since a vaguely scoped audit only ever reaches whatever records happen to be convenient. It lays the audit schedule against the program's approved assessment cadence and against remediation-priority risk rather than an even rotation, and it states that each engagement is executed by comparing documented process against the records it should have produced, the system state it should have left, and the accounts of the people who actually perform the process, not only the people who own it, since the divergence worth finding is usually between what an owner believes happens and what the performer has actually found workable. It closes by stating that the charter itself is reviewed on the program's defined cadence and whenever the audit function's mandate or the program's structure changes, with its scope, independence arrangement, and finding criteria updated to match, and that the independence and reporting-line arrangement is checked first, since organizational growth is what most often erodes it without anyone deciding to.]`

---

## 5. External Audit Coordination

*Traces to `CO-3.2.1`, `CO-3.2.2`.*

`[This section establishes the intake path by which an external audit request or notification reaches a named position rather than a shared inbox, recording the requesting body, the authority it audits under, the scope and period the request covers, and the response deadline, and it states that a request exceeding what that body's governing instrument entitles it to reach is negotiated before it is answered, not after. It routes the response through a single coordinating point that assembles the requested artifacts from the program's existing evidence repository rather than asking each artifact's original author for a fresh copy, reviews every artifact for classification, marking, and releasability before it leaves the program, and records what was furnished, to whom, and when. It states that the releasability review is the step that cannot be skipped under deadline pressure, since an artifact fine for internal use can carry markings or sensitivity that changes once it leaves the program, and an aggregate response can be more sensitive than any single document inside it.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations the same way the five sections above are — but each is a dated schedule, a populated register, or a completed report a person or system consults for current status, not policy prose. Maintain each as living data and reference it from here rather than transcribing it into the narrative.

**Requirement-to-Control Mapping / Gap Analysis Register** *(`CO-1.1.2`)* — `[the populated crosswalk itself: every decomposed requirement, the outcome or control implementation that satisfies it, and every unmatched requirement recorded as a gap with its owner]`

**Control Assessment Calendar/Cadence** *(`CO-2.2.1`)* — `[the actual dated calendar produced by applying Section 2's tiering method to the program's tailored control set]`

**Assessment Completion Tracking** *(`CO-2.2.3`)* — `[tracking of each scheduled cycle from assignment through delivered determination, surfaced through the Compliance Posture Dashboard rather than a tracker of its own]`

**Annual Security Review Determination Record** *(`CO-2.3.2`)* — `[the completed determination for every control in the annual cycle's scope, with supporting evidence and the specific weakness behind any determination other than satisfied]`

**Audit Schedule/Cadence** *(`CO-3.1.2`)* — `[the actual dated internal audit schedule, laid against the ConMon's approved cadence and the program's remediation priorities]`

**Audit Findings Tracking** *(`CO-3.1.3`)* — `[tracking of every internal audit finding to a disposition, surfaced through the Compliance Posture Dashboard rather than a tracker of its own]`

**External Audit Intake Record** *(`CO-3.2.1`)* — `[the log of every external audit request or notification received, its requesting body, authority, scope, period, and deadline]`

**External Audit Response Package** *(`CO-3.2.2`)* — `[the furnished evidence set for a specific external audit engagement — what was assembled, reviewed for releasability, and provided, to whom, and when]`

**External Audit Findings Tracking** *(`CO-3.2.3`)* — `[tracking of every external audit finding through the program's own registers to a recorded closure, confirmed on the auditor's record as well as the program's]`

---

## Approval

> Unlike the control-grounded plans in this template set, no single activity confers approval authority over this whole compendium. Each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Regulatory and Framework Requirement Mapping | `[the ISSM]` |
| 2. Control Assessment Scheduling and Assessor Coordination | `[the AO, as the party who accepts an external assessment result in place of the program's own]` |
| 3. Annual Security Review Scope and Methodology | `[the AO]` |
| 4. Internal Audit Program | `[the accountable authority the audit function's reporting line names, independent of the processes it audits]` |
| 5. External Audit Coordination | `[the ISSM, with program counsel for releasability determinations]` |

**Circulated To:** `[the internal audit function, the assessor population and any leveraged external assessors, mission owners whose processes are in scope, and program counsel]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> No single cadence governs this whole document. Each section revises on its own governing activity's triggers, aggregated here:

- **Regulatory and Framework Requirement Mapping:** annual, plus event-driven whenever an instrument is revised, a new clause is flowed down, or the program takes on a holding or mission bringing new requirements into scope (`CO-1.1`)
- **Control Assessment Scheduling and Assessor Coordination:** annual, bounded by the ConMon's own approved frequencies (`CO-2.2`)
- **Annual Security Review Scope and Methodology:** annual, as the cycle itself recurs (`CO-2.3`)
- **Internal Audit Program:** the charter is reviewed annually and whenever the audit function's mandate or the program's organizational structure changes; the schedule runs against the ConMon's cadence and remediation priorities (`CO-3.1`)
- **External Audit Coordination:** event-driven, revised as intake and coordination practice matures with experience (`CO-3.2`)
