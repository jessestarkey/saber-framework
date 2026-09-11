# Privacy Program Charter and Policy — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Privacy Program Charter and Policy per the SABER framework (`saber-framework` repo, `CO-4.1`) — the Compliance domain's Privacy Compliance capability's governing plan-type deliverable. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** Only 3 activities route into this plan's narrative body — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads, but there's little to reorganize here regardless. This template groups them into **3 thematic sections** by subject. Unlike the other plans in this set, there's no separate appendix: the one piece of reference data this plan touches, the PII System/Collection Inventory, is small enough to note as a callout inside Section 1 (the activity that establishes it) rather than warrant its own heading.
>
> **This document was discovered mid-audit, not built from scratch.** It was originally bundled as one ingredient in the Compliance domain's "Compliance Program Plan" proposed compendium — but `CO-4.1`'s own NIST Control Mapping claims **six full controls**, the strongest grounding of any plan-type document in this framework, including `PM-18`, whose own NIST title is literally **"Privacy Program Plan."** That's not a document-management bundling choice; it's exactly the pattern that keeps the CMP, IRP, CP, and SCRM as separate documents. Elevated here to its own standalone plan.
>
> **What this document is, and is not:**
> - **Not the Privacy Impact Assessment (PIA).** The PIA (`CO-4.2`) is a separate, RMF/JSIG-named artifact — a per-system assessment triggered by a specific system's processing of personal information. This document is the program-wide policy and structure the PIA process operates under; the PIA capability's own intake activity (`CO-4.2.1`) is what actually populates this plan's PII inventory.
> - **Not the Data Management Plan (DMP).** The DMP governs data classification, minimization, and encryption requirements broadly, across every data type the program holds. This plan governs specifically how the program treats *personal* information as a privacy matter — who's accountable, what the correction process is, who's a data steward — not the technical classification scheme the DMP already sets.
> - **Not the Responsible AI Policy.** The AI/ML Governance Charter's Responsible AI Policy (`GV-4.3`) explicitly declines to restate this plan's general privacy policy, citing this outcome by name as the place the program-wide privacy position is stated; the Responsible AI Policy adds only what's specific to AI/ML use cases on top of it.
> - **Not the Security Implementation Plan.** This plan states the determination itself — the privacy policy's rules, who the accountable official is — not the specific tool (a subject-rights-request platform, a data-mapping tool) that implements it.
> - **Not the SSP.** The SSP's Compliance domain outcome narratives point here for specifics rather than restating them.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `PT-1 (full)`, `PM-18 (full)`, `PM-19 (full)`, `PM-5(1) (full)`, `AT-3(5) (full)`, `PM-22 (full)` (`CO-4.1`) — the fifth plan in the framework grounded in a control whose own subject is a named plan, alongside the CMP (`CM-9`), the IRP (`IR-8`), the CP (`CP-2`), and the SCRM (`SR-2`). `PT-1` is claimed in full rather than partial because no other outcome holds the privacy family's policy tier — the same "nothing else claims it, so the claim is complete" reasoning the Governance Program Charter's Security Policy Framework applies to every other `-1`-family control it does hold.
>
> **One structural note: there is no dedicated "Review and Approval" activity.** Unlike the AMP, KMP, DMP, VPMP, or SCRM, `CO-4.1` has only four activities, and none of them is a review-and-approval step distinct from authoring. `CO-4.1.1`'s own guidance explains why: this document "is versioned, approved, and republished through Policy Lifecycle Management like every other program policy" — approval runs through the Governance domain's own Policy Review and Approval Cadence (`GV-2.1.2`), not through an activity native to this plan. The Approval section below reflects that rather than inventing a step that doesn't exist.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Compliance domain ISSE / PMO ISSE, with program counsel, the privacy official, and mission owners whose collection activities the policy constrains]` |
| Approved By | `[the senior official accountable for the program's privacy risk — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Compliance domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`CO-4.1.1`) kept current by Periodic Review and Revision (`CO-4.1.4`) thereafter, not a document rewritten from scratch each cycle. This capability, and this plan, are conditioned on the program processing personally identifiable information at all — where the AO has not tailored the `PT` family and `RA-8` in, these activities are tailored out entirely rather than carried at a lower tier.

---

## Purpose and Scope

`[One paragraph: this Privacy Program Charter and Policy consolidates the privacy program's charter and policy, its roles and responsibilities, and its PII accuracy/correction process produced by the Compliance domain's Privacy Compliance capability into a single governing document for [program name], giving every system, mission owner, and process that collects, uses, retains, discloses, or disposes of personal information one referenceable source.]`

---

## 1. Privacy Policy and Program Charter

*Traces to `CO-4.1.1`.*

`[This section charters the privacy program and states the policy itself: what personal information the program collects, how it is used, retained, disclosed, and disposed of, and the procedures that implement each of those steps written alongside the policy rather than left for later. It names the structure and resources given to the program, the statutory, regulatory, and contractual requirements the policy answers to, and the senior official who approves it. It states that a standing inventory of systems processing personally identifiable information is maintained under the program. Draft this with counsel and the mission owners whose collection activities the policy constrains, not with the security organization alone.]`

> **On the PII System/Collection Inventory this section establishes:** the inventory itself is a continuously-maintained register, not narrative — populated by the sibling PIA capability's `CO-4.2.1` as each system trips the PIA trigger, and kept current by `CO-4.1.4`'s periodic review. Maintain it as living data alongside this document rather than transcribing it into prose here.

---

## 2. Privacy Roles and Responsibilities

*Traces to `CO-4.1.2`.*

`[This section names the official accountable for the privacy program and confirms that role carries real authority and resources rather than being an added duty on top of an unrelated job. It names the data steward responsible for each system that processes personal information. It identifies the personnel whose work involves processing personal information, specifically enough that their required privacy training can be scoped to what they actually do rather than delivered as a general briefing.]`

---

## 3. PII Accuracy and Correction Request Handling

*Traces to `CO-4.1.3`.*

`[This section defines the process by which an individual, or their data steward, requests correction of inaccurate personal information held about them. It states that an approved correction is propagated to the authoritative record and to every downstream system or recipient that received the uncorrected value, with that distribution list pulled from the PII inventory rather than reconstructed from memory at the time of the request. It routes a disputed correction, or one reaching a system outside the requesting steward's authority, to the privacy official for adjudication. It requires every request and its disposition to be logged, including requests that are declined, so the record can show the process actually reviews requests rather than granting all of them by default.]`

---

## Approval

> Unlike the AMP/KMP/SCRM's dedicated review-and-approval activity, this plan has none of its own — it is approved, versioned, and republished through the Governance domain's Policy Review and Approval Cadence (`GV-2.1.2`), the same workflow every other program policy runs through.

**Approved By:** `[name, role — the senior official accountable for the program's privacy risk]`

**Circulated To:** `[the data stewards and mission owners the policy binds, and personnel whose work involves processing personal information]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per Privacy Program Periodic Review (`CO-4.1.4`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change in what the program collects
- A change in the authority the program collects under
- A finding from the PIA capability's periodic reassessment indicating a system's processing has outgrown its last assessment
- A change to a governing statutory, regulatory, or contractual requirement
