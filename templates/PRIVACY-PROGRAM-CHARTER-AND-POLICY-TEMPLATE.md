# Privacy Program Charter and Policy — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Privacy Program Charter and Policy per the SABER (`CO-4.1`, in [13-saber-compliance.md](../framework/13-saber-compliance.md)). It is the governing plan-type deliverable of the Compliance focus area's Privacy Compliance capability. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** Only 3 activities route into this plan's narrative body. Activities are the right unit for tracing NIST control coverage but the wrong unit for a document a person reads, though there's little to reorganize here regardless. This template groups them into **3 thematic sections** by subject. Unlike the other plans in this set, it has no separate appendix. The one piece of reference data this plan touches, the PII System/Collection Inventory, is small enough to note as a callout inside Section 1, which holds the activity that establishes it.
>
> **This plan stands on its own rather than inside the Compliance Program Plan.** The Compliance focus area's compendium could have carried it as one more ingredient. However, `CO-4.1`'s own NIST Control Mapping claims **nine controls in full and `PM-22` in part**, the strongest grounding of any plan-type document in this framework. Those controls include `PM-18`, whose own NIST title is literally **"Privacy Program Plan."** That is the same pattern that keeps the CMP, IRP, CP, and SCRM as separate documents, not a document-management choice about bundling. Thus, this template treats it as its own standalone plan.
>
> **How this document relates to others:**
> - **The Privacy Impact Assessment (PIA).** The PIA (`CO-4.2`) is a separate, RMF-named artifact, namely a per-system assessment triggered by a specific system's processing of personal information. This document is the program-wide policy and structure the PIA process operates under. In fact, the PIA capability's own intake activity (`CO-4.2.1`) is what populates this plan's PII inventory.
> - **The Data Management Plan (DMP).** The DMP governs data classification, minimization, and encryption requirements broadly, across every data type the program holds. This plan governs how the program treats *personal* information as a privacy matter, such as who is accountable, what the correction process is, and who serves as a data steward. It does not repeat the technical classification scheme the DMP already sets.
> - **The Responsible AI Policy.** The AI/ML Governance Charter's Responsible AI Policy (`GV-4.3`) explicitly declines to restate this plan's general privacy policy. Instead, it cites this outcome by name as the place where the program-wide privacy position is stated, and it adds only what is specific to AI/ML use cases on top of it.
> - **The Security Implementation Plan.** It selects the tool that implements this plan, such as a subject-rights-request platform or a data-mapping tool, and it is the record of that selection. This plan states each determination, such as the privacy policy's rules and who the accountable official is, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Compliance focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `PT-1 (full)`, `PM-18 (full)`, `PM-19 (full)`, `PM-5(1) (full)`, `AT-3(5) (full)`, `PM-22 (partial)`, `AC-3(14) (full)`, `SI-18 (full)`, `SI-18(4) (full)`, `PT-7(2) (full)` (`CO-4.1`). It is the fifth plan in the framework grounded in a control whose own subject is a named plan, alongside the CMP (`CM-9`), the IRP (`IR-8`), the CP (`CP-2`), and the SCRM (`SR-2`). `PT-1` is claimed in full rather than partial because no other outcome holds the privacy family's policy tier. The Governance Program Charter's Security Policy Framework applies the same reasoning to every other `-1`-family control it holds, since nothing else claims them and the claim is therefore complete.
>
> **One structural note: there is no dedicated "Review and Approval" activity.** Unlike the AMP, KMP, DMP, VPMP, or SCRM, `CO-4.1` has only four activities, and none of them is a review-and-approval step distinct from authoring. `CO-4.1.1`'s own guidance explains why, since this document "is versioned, approved, and republished through Policy Lifecycle Management like every other program policy." Thus, approval runs through the Governance focus area's own Policy Review and Approval Cadence (`GV-2.1.2`) rather than through an activity native to this plan. The Approval section below reflects that rather than inventing a step that doesn't exist.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Compliance focus area ISSE / PMO ISSE, with program counsel, the privacy official, and mission owners whose collection activities the policy constrains]` |
| Approved By | `[the senior official accountable for the program's privacy risk, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Compliance focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though the triggers that actually drive revision are event-driven, as Periodic Review and Revision below describes. This is a One-Time issuance (`CO-4.1.1`) that Periodic Review and Revision (`CO-4.1.4`) keeps current, rather than a document rewritten from scratch each cycle. This capability and this plan apply only if the program processes personally identifiable information at all. Where the AO has not tailored the `PT` family and `RA-8` in, these activities are tailored out entirely rather than carried at a lower tier.

---

## Purpose and Scope

`[One paragraph: this Privacy Program Charter and Policy consolidates the outputs of the Compliance focus area's Privacy Compliance capability into a single governing document for [program name]. Those outputs are the privacy program's charter and policy, its roles and responsibilities, and its PII accuracy and correction process. As a result, every system, mission owner, and process that collects, uses, retains, discloses, or disposes of personal information has one referenceable source.]`

---

## 1. Privacy Policy and Program Charter

*Traces to `CO-4.1.1`.*

`[This section charters the privacy program and states the policy itself, namely what personal information the program collects and how it is used, retained, disclosed, and disposed of. It writes the procedures that implement each of those steps alongside the policy rather than leaving them for later. It names the structure and resources given to the program, the statutory, regulatory, and contractual requirements the policy answers to, and the senior official who approves it. It states that the program maintains a standing inventory of systems processing personally identifiable information, and it bars processing that describes how anyone exercises their First Amendment rights unless a statute or the individual authorizes it. Draft this with counsel and the mission owners whose collection activities the policy constrains, not with the security organization alone.]`

> **On the PII System/Collection Inventory this section establishes:** the inventory itself is a continuously maintained register rather than narrative. The sibling PIA capability's `CO-4.2.1` populates it as each system trips the PIA trigger, and `CO-4.1.4`'s periodic review keeps it current. Maintain it as living data alongside this document rather than transcribing it into prose here.

---

## 2. Privacy Roles and Responsibilities

*Traces to `CO-4.1.2`.*

`[This section names the official accountable for the privacy program and confirms that role carries real authority and resources rather than being an added duty on top of an unrelated job. It names the data steward responsible for each system that processes personal information. It also identifies the personnel whose work involves processing personal information, specifically enough that their required privacy training can be scoped to what they actually do rather than delivered as a general briefing.]`

---

## 3. PII Accuracy and Correction Request Handling

*Traces to `CO-4.1.3`.*

`[This section defines the process by which an individual, or their data steward, requests access to the personal information held about them, or correction of it where it is inaccurate. An approved correction propagates to the authoritative record and to every downstream system or recipient that received the uncorrected value. That distribution list comes from the PII inventory rather than being reconstructed from memory at the time of the request. The section routes a disputed correction, or one reaching a system outside the requesting steward's authority, to the privacy official for adjudication. It also requires logging every request and its disposition, including declined requests, so the record shows the process actually reviews requests rather than granting all of them by default.]`

---

## Approval

> Unlike the dedicated review-and-approval activity in the AMP/KMP/SCRM, this plan has none of its own. Instead, it is approved, versioned, and republished through the Governance focus area's Policy Review and Approval Cadence (`GV-2.1.2`), which is the same workflow every other program policy runs through.

**Approved By:** `[name and role of the senior official accountable for the program's privacy risk]`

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
- A product substitution recorded in the Security Implementation Plan, for any product this document names
