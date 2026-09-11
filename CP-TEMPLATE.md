# Contingency Plan (CP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Contingency Plan per the SABER framework (`saber-framework` repo, `RC-4.1`) — the Recovery domain's governing plan-type deliverable. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 12 activities from the Recovery domain, plus one from the Risk domain, route into the CP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **7 thematic sections** by subject instead of by which SABER capability produced them. The one cross-domain item, the essential-functions determination, comes from the Risk domain's business impact analysis, which has no plan of its own to deposit it in. Unlike the IRP, none of the 13 items here turned out to be reference data a system consults rather than policy a person reads — every one is a genuine decision, roster, or procedure — so there's no appendix in this template. Every section still names the SABER activity IDs it traces to.
>
> **What this document is, and is not:**
> - **Not the Incident Response Plan (IRP).** The two divide by subject, not by phase: this plan governs restoration of the mission after a disruption — essential functions, RTOs/RPOs, backups, alternate sites; the IRP (Response domain) governs the program's response to an adversary — team structure, classification, containment, reporting. An incident response exercise rehearses the handoff between the two rather than merging them.
> - **Not the Business Impact Analysis (BIA).** The essential-functions and criticality-tier determination behind Section 1 below is made by the Risk domain's BIA, not by this plan. This document consumes that determination and builds the coverage baseline, objectives, and restoration priorities on top of it; it does not re-derive it.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the RTO/RPO is for each tier, which site is contracted as the alternate, who is on the recovery roster — not the specific backup platform, replication product, or DR orchestration tool that implements it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Recovery domain outcome narratives point here for specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `CP-1 (partial)`, `CP-2 (full)` (`RC-4.1`) — claimed full rather than partial on CP-2, the exception among the framework's plan-type outcomes: the AMP, KMP, DMP, VPMP, ASP, and AISP each operationalize one slice of a policy control written far more broadly than the plan itself, while CP-2's own subject is the contingency plan. The CP is the third and last plan-type document in the framework grounded this way, alongside the CMP (`CM-9`, full) and the IRP (`IR-8`, full) — each of the three stays a separate document for that reason, not a folding choice SABER made on its own.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| CP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Recovery domain ISSE / PMO ISSE, with the backup platform lead, the disaster recovery coordinator, and the mission owners for the systems in scope]` |
| Approved By | `[the accountable authority per RC-4.1.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Recovery domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`RC-4.1.1`) kept current by Periodic Review and Revision (`RC-4.1.3`) thereafter, not a document rewritten from scratch each cycle. Author this plan only after the Risk domain's business impact analysis has run — a CP written before the program knows which functions are actually essential documents an assumed criticality rather than the real one.

---

## Purpose and Scope

`[One paragraph: this CP consolidates the essential functions and critical assets the business impact analysis identified, the contingency roster and contact information, the recovery objectives and restoration priorities per tier, the backup policy, retention, and geographic protection arrangements, the tested restoration procedures and manual fallbacks with the conditions that trigger them, the alternate site and telecommunications arrangements, and the coordination and information-sharing procedures produced across the Recovery domain into a single governing document for [program name], giving every outcome across the program that records a figure, a schedule, or a procedure "in the CP" one referenceable source.]`

---

## 1. Essential Functions, Critical Assets, and Coverage Scope

*Traces to `RK-3.2.2`, `RC-1.1.1`.*

`[This section records, for each system and mission-critical process, the essential functions it supports, the impact of losing it across the time horizons the program measures, the upstream dependencies it cannot run without, and the criticality tier that results; it then uses those tiers to set the backup coverage baseline, naming which systems, data classes, and pieces of documentation must be backed up and at what frequency for each tier.]`

---

## 2. Contingency Roster and Contact Information

*Traces to `RC-4.1.4`.*

`[This section names the recovery coordinator, the disaster recovery execution team, the alternate site and telecommunications liaisons, and, where a control-system segment is in scope, the plant operations authority, along with a contact method that reaches each person outside business hours and a named backup for any role that would otherwise be a single point of failure.]`

---

## 3. Recovery Objectives and Restoration Priorities

*Traces to `RC-3.1.1`, `RC-4.1.1`.*

`[This section states the recovery time objective and recovery point objective assigned to each criticality tier, derived from the impact the business impact analysis established and published as the figures the backup schedule, replication windows, and failover design must meet; it also records the order in which systems are restored after a disruption, agreed with the mission owners in advance so the sequence is not contested during the actual event.]`

---

## 4. Backup Policy, Retention, and Geographic Protection

*Traces to `RC-1.5.2`, `RC-2.3.1`, `RC-2.3.2`.*

`[This section defines the program's backup policy tiers, stating for each the schedule, retention period, and scope of data captured; it states how long each tier's stored copies are locked under a write-once, read-many retention hold that no privileged account can shorten or remove; and it describes how a copy of each critical system's backup is replicated to a facility or region distant enough that no single fire, flood, power loss, or regional outage can reach both the primary and the copy, transferred often enough that the copy is never staler than its tier's recovery point objective.]`

---

## 5. Restoration Testing and Manual/Degraded-Mode Fallback

*Traces to `RC-3.2.1`, `RC-3.5.1`, `RC-3.5.3`.*

`[This section states which systems are restore-tested, how often, from which population of backup copies, and against what pass/fail criterion, rotating the sample so every criticality tier is covered over a full cycle; it also gives, for each mission-critical process, the manual procedure that keeps it running without its supporting systems — what is captured by hand, what approvals substitute for automated ones, what the process cannot do in that mode, and how the manual record is reconciled back into the system afterward — and it fixes the observable conditions that trigger the fallback plus the roles authorized to declare it and to end it.]`

---

## 6. Alternate Site and Telecommunications Arrangements

*Traces to `RC-3.4.1`, `RC-3.4.2`, `RC-4.1.1`.*

`[This section names the contracted alternate processing and work site, including its priority-of-service terms, activation window, and the equipment, connectivity, capacity, and access staged there for essential functions, along with the conditions that could still leave that site unreachable during a wide-area event; it names the contracted alternate telecommunications service, confirms its physical path, carrier, and building entry are independent of the primary's, and states the cycle on which production traffic is failed over to prove it holds the load; and it states the circumstances under which the program would not return to the primary site at all.]`

---

## 7. Coordination with Related Plans and Information Sharing

*Traces to `RC-4.1.1`, `RC-4.1.5`.*

`[This section names the other plans and parties a real disruption would activate alongside this one — the incident response plan owner, the organization's continuity of operations and occupant emergency plans, the alternate site operator, the plant operations authority for any control-system segment, and any external service provider this plan depends on — and records that coordination happened while this plan was written; it also states what contingency-plan information may be shared with a mutual aid partner, another agency, or an external provider during an active disruption, under what classification or handling restriction, and who is authorized to release it, consistent with the program's legal and regulatory obligations.]`

---

## Approval

> Per CP Review and Approval (`RC-4.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[contingency personnel and organizational elements the plan names, the alternate site operator, the telecommunications provider, the plant operations authority for any control-system segment, and stakeholders across the domain's contributing capabilities]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per CP Periodic Review and Revision (`RC-4.1.3`).

**Review Cadence:** Annual, as a floor, with an event-driven trigger on any change to the organization, the systems the plan covers, or the environment of operation.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the organization, the systems the plan covers, or the environment of operation
- A problem encountered during the plan's execution or testing
- A finding from a disaster recovery exercise or tabletop that indicates an objective, a site, or a procedure no longer matches actual capability
- A change to a governing requirement
