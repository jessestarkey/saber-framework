# Contingency Plan (CP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Contingency Plan under the SABER (`RC-4.1`, in [10-saber-recovery.md](../framework/10-saber-recovery.md)), where it is the Recovery focus area's governing plan-type deliverable. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 13 activities from the Recovery focus area, plus one from the Risk focus area, route into the CP. That is the right unit for tracing NIST control coverage, but the wrong unit for a document a person reads. Thus, this template groups them by subject into **7 thematic sections** instead of by the SABER capability that produced them. The one item from another focus area is the essential-functions determination, which comes from the Risk focus area's business impact analysis because that focus area has no plan of its own to hold it. Unlike the IRP, none of the 14 items here is reference data a system consults rather than policy a person reads. Every one is a genuine decision, roster, or procedure, so this template has no appendix. Every section still names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **The Incident Response Plan (IRP).** The two divide by subject, not by phase. This plan governs restoration of the mission after a disruption, such as essential functions, RTOs/RPOs, backups, and alternate sites. The IRP (Response focus area), on the other hand, governs the program's response to an adversary, such as team structure, classification, containment, and reporting. An incident response exercise rehearses the handoff between the two rather than merging them.
> - **The Business Impact Analysis (BIA).** The Risk focus area's BIA makes the essential-functions and recovery tier determination behind Section 1 below. This document consumes that determination and builds the coverage baseline, objectives, and restoration priorities on top of it without re-deriving it.
> - **The Security Implementation Plan.** It selects the backup platform, replication product, or DR orchestration tool that implements this plan, and it is the record of that selection. This plan states each determination, such as the RTO/RPO for each tier, which site is contracted as the alternate, and who is on the recovery roster, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Recovery focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `CP-1 (partial)`, `CP-2 (full)`, `CP-10 (partial)` (`RC-4.1`). The plan defines the known state and the restoration sequence, and System Restoration and Reconstitution (`RC-3.6`) performs them. CP-2 is claimed full rather than partial, which makes it the exception among the framework's plan-type outcomes. The AMP, KMP, DMP, VPMP, ASP, and AISP each operationalize one slice of a policy control written far more broadly than the plan itself, while CP-2's own subject is the contingency plan. The CP is the third and last plan-type document in the framework grounded this way, alongside the CMP (`CM-9`, full) and the IRP (`IR-8`, full). Each of the three stays a separate document for that reason, not because of a folding choice the SABER made on its own.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| CP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Recovery focus area ISSE / PMO ISSE, with the backup platform lead, the disaster recovery coordinator, and the mission owners for the systems in scope]` |
| Approved By | `[the accountable authority per RC-4.1.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Recovery focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, although the triggers that actually drive revision are event-driven, as Periodic Review and Revision below describes. This is a One-Time issuance (`RC-4.1.1`) that Periodic Review and Revision (`RC-4.1.3`) keeps current afterward, not a document rewritten from scratch each cycle. Author this plan only after the Risk focus area's business impact analysis has run. A CP written before the program knows which functions are actually essential documents an assumed criticality rather than the real one.

---

## Purpose and Scope

`[One paragraph: this CP gives [program name] a single governing document, so every outcome across the program that records a figure, a schedule, or a procedure "in the CP" has one referenceable source. It consolidates the determinations produced across the Recovery focus area. These include the essential functions and critical assets the business impact analysis identified, the contingency roster and contact information, and the recovery objectives and restoration priorities per tier. They also include the backup policy, retention, and geographic protection arrangements, and the tested restoration procedures and manual fallbacks with the conditions that trigger them. Finally, they include the alternate site and telecommunications arrangements and the coordination and information-sharing procedures.]`

---

## 1. Essential Functions, Critical Assets, and Coverage Scope

*Traces to `RK-3.2.2`, `RC-1.1.1`.*

`[This section records, for each system and mission-critical process, the essential functions it supports and the impact of losing it across the time horizons the program measures. It also records the upstream dependencies it cannot run without and the recovery tier that results from how long its outage can last. It then uses those tiers to set the backup coverage baseline, naming which systems, data classes, and pieces of documentation must be backed up, and how often, for each tier.]`

---

## 2. Contingency Roster and Contact Information

*Traces to `RC-4.1.4`.*

`[This section names the recovery coordinator, the disaster recovery execution team, and the alternate site and telecommunications liaisons. Where a control-system segment is in scope, it also names the plant operations authority. Each person needs a contact method that reaches them outside business hours, and any role that would otherwise be a single point of failure needs a named backup.]`

---

## 3. Recovery Objectives and Restoration Priorities

*Traces to `RC-3.1.1`, `RC-4.1.1`.*

`[This section states the recovery time objective and recovery point objective assigned to each recovery tier. Each is derived from the outage impact the business impact analysis established, and published as the figures the backup schedule, replication windows, and failover design must meet. The section also records the order in which systems are restored after a disruption. Mission owners agree to that order in advance, so the sequence is not contested during the actual event. It defines the known state each restored system is validated against before return to service, namely controls enabled, configuration on the approved baseline, and data reconciled to the recovery point, and names the role that makes the return-to-service decision. It designates the source each system is restored from, which after a security incident is the one Pre-Restoration Clean-State Verification released.]`

---

## 4. Backup Policy, Retention, and Geographic Protection

*Traces to `RC-1.5.2`, `RC-2.3.1`, `RC-2.3.2`.*

`[This section defines the program's backup policy tiers, stating the schedule, retention period, and scope of data captured for each. It states how long each tier's stored copies are locked under a write-once, read-many retention hold that no privileged account can shorten or remove. It also describes how a copy of each critical system's backup is replicated to a distant facility or region. That site must be far enough away that no single fire, flood, power loss, or regional outage can reach both the primary and the copy. Transfers must also run often enough that the copy is never staler than its tier's recovery point objective.]`

---

## 5. Restoration Testing and Manual/Degraded-Mode Fallback

*Traces to `RC-3.2.1`, `RC-3.5.1`, `RC-3.5.3`.*

`[This section states which systems are restore-tested, how often, from which population of backup copies, and against what pass/fail criterion. The sample rotates so every recovery tier is covered over a full cycle. For each mission-critical process, it also gives the manual procedure that keeps the process running without its supporting systems. That procedure covers what is captured by hand, what approvals substitute for automated ones, what the process cannot do in that mode, and how the manual record is reconciled back into the system afterward. Finally, it fixes the observable conditions that trigger the fallback, plus the roles authorized to declare it and to end it.]`

---

## 6. Alternate Site and Telecommunications Arrangements

*Traces to `RC-3.4.1`, `RC-3.4.2`, `RC-4.1.1`.*

`[This section names the alternate storage site and the contracted alternate processing and work site, including their priority-of-service terms and activation windows, and the replicated secondary instance kept for each mission-critical system. It also covers the equipment, connectivity, capacity, and access staged there for essential functions, along with the conditions that could still leave that site unreachable during a wide-area event. It names the contracted alternate telecommunications service and confirms its physical path, carrier, and building entry are independent of the primary's. It states the cycle on which production traffic is failed over to prove the service holds the load. Finally, it states the circumstances under which the program would not return to the primary site at all.]`

---

## 7. Coordination with Related Plans and Information Sharing

*Traces to `RC-4.1.1`, `RC-4.1.5`.*

`[This section names the other plans and parties a real disruption would activate alongside this one. These include the incident response plan owner, the organization's continuity of operations and occupant emergency plans, and the alternate site operator. They also include the plant operations authority for any control-system segment and any external service provider this plan depends on. The section records that coordination happened while this plan was written. In addition, it states what contingency-plan information may be shared during an active disruption with a mutual aid partner, another agency, or an external provider. It also states the classification or handling restriction that applies and who is authorized to release it, consistent with the program's legal and regulatory obligations.]`

---

## Approval

> Per CP Review and Approval (`RC-4.1.2`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[contingency personnel and organizational elements the plan names, the alternate site operator, the telecommunications provider, the plant operations authority for any control-system segment, and stakeholders across the focus area's contributing capabilities]`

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
- A product substitution recorded in the Security Implementation Plan, for any product this document names
