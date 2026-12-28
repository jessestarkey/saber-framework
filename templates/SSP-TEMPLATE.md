# System Security Plan (SSP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's System Security Plan under the SABER (`GV-5.3`, in [11-saber-governance.md](../framework/11-saber-governance.md)). As the framework puts it, "An architecture states what a program intends to build, and the SSP records what it did." In other words, this plan is the realized counterpart to the SADD's prospective design and the Security Implementation Plan's prospective tool choices. It carries `High` Security Impact for two reasons. First, `PL-2` and `PL-1` are both drawn into every categorization tier's baseline. Second, it is the single document an assessor reads to learn what the program claims to have done.
>
> **Write every capability narrative from what the Security Implementation Plan actually delivered, not from what the SADD designed.** A narrative describing an intended product rather than the deployed one is the defect an assessor finds first.
>
> **How this document relates to others:**
> - **The SADD.** The SADD states design intent, while this plan states realized fact. Don't restate Design Intent here, but reference the SADD outcome ID and write what was actually built against it.
> - **The Security Implementation Plan.** That plan is still prospective, since a tool may be chosen but not yet deployed everywhere. This plan, on the other hand, records what's actually in place. Reference the SIP's implementation record by outcome ID rather than re-deriving tool choices here.
> - **The SCTM.** The Security Controls Traceability Matrix is the control-by-control checklist an assessor traverses row by row, while this document is organized by capability rather than by control. Section 5's reusable unit is the SADD **capability**, not the control. Each capability gets one narrative that tells the story of what the system does, doesn't do, or plans to do across all of its outcomes, followed by a table that lists each outcome's status and related controls without re-arguing them. `PL-2`'s "every control is implemented or planned" element is still satisfied. However, it is satisfied through the outcome-to-control chain the SCTM makes traceable, not by this document enumerating controls one at a time. Citing `PL-2` against both would count one obligation twice. Thus, the SCTM's row-by-row claim and this document's narrative claim stay reconciled rather than duplicated, and the SCTM's own review activity does that reconciling.
> - **The requirements traceability artifact.** That artifact is a separately maintained evidentiary record outside the SABER's own scope, and this plan feeds it.
>
> **This document's own NIST Control Mapping** comes from the SABER's `GV-5.3` outcome, which this template as a whole exists to satisfy. `PL-2 (full)` is split clause by clause across three activities of authorship. First, *developing* the plan's content (Sections 1-6, the bulk of this template) and *protecting* it (Section 7's marking and storage restrictions) both happen at authoring time. Second, *approving and distributing* it happens at Section 8. Third, *reviewing and updating* it on an ongoing basis happens at Section 9. Review belongs to Section 9 alone, since Section 8's stakeholder circulation is a different, non-`PL-2` sense of "review." The "every control implemented or planned" element of the same `PL-2` claim is discharged capability by capability in Section 5/6. Each capability narrative covers whatever controls its outcomes' NIST Control Mappings already cite, and its table lists them outcome by outcome, and the SCTM is the artifact that proves the chain from outcome to control is complete. `PL-1 (partial)` covers the planning-family *procedures* dimension. The *policy* tier is held elsewhere, by the Governance focus area's Security Policy Framework, which is the same disjoint-by-layer split that outcome records for `SC-1`/KMP, `IR-1`/IRP, and `SR-1`/SCRM. This document is the still-missing procedures counterpart. `PL-7 (partial)` covers the CONOPS content in Section 2's Operational Context and Security Role Holders fields, namely how the system is used to accomplish the mission, its operational environment, and the individuals holding its key roles. It is partial because `PL-7` also covers relationships with other organizations, which can extend past what fits here. **Declined:** `PL-4` is not touched, since the Governance focus area's Rules of Behavior and Acceptable Use Policy holds it in full.
>
> **Organizing principle.** The SABER's own introduction states that a program's System Security Plan can adopt the same pillar, focus area, and capability structure in place of an ad hoc control-family ordering. The plan gains the same navigability without the SABER governing or producing it, and this template does exactly that. Section 6 follows the same twelve focus areas that SADD-TEMPLATE.md and SECURITY-IMPLEMENTATION-PLAN-TEMPLATE.md use, not NIST SP 800-53 control families, so a reader can trace one outcome across all three documents without re-sorting. That last point matters, since adopting this structure is this program's own choice, not something the SABER itself governs or produces for this document.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SSP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[PMO ISSE name/role]` |
| Approving Authority | `[the authorizing official (AO) or their designated representative]` |
| Security Categorization | `[Low / Moderate / High, see Section 3, recorded here per Security Categorization's own requirement, GV-5.5, that this plan is where the categorization result is documented]` |
| Source SADD Version | `[the SADD this plan's capability narratives trace to]` |
| Source SIP Version | `[the Security Implementation Plan this plan's statements are written from]` |
| Classification / Handling | `[marking]` |

**This approval is a separate act from the authorization (ATO) decision.** Approving this SSP accepts the plan as the description the system will be assessed against, while the ATO Process (`GV-5.7`) separately accepts the risk of operating the system so described. A program that collapses the two discovers the cost when an assessment begins against a plan the AO never actually agreed was the right one. Thus, don't let SSP approval stand in for authorization, and don't let authorization stand in for SSP approval.

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review annually at minimum, although the changes that actually drive revision arrive event by event rather than on the calendar, as Section 9 describes.

---

## 1. Purpose and Source

`[One paragraph: this SSP records how [program name] has actually implemented the tailored control set that the SADD (version [x]) designed and the Security Implementation Plan (version [y]) selected tools and sequencing for. An assessor should be able to read it for basic orientation without the SADD or SIP open beside it, though full traceability runs back to both.]`

---

## 2. System Identification

> **Draft this section first.** Categorization depends on a stable picture of the system, so the PMO ISSE writes this section before the CCSD and keeps it current here once the rest of the SSP exists. The CCSD's System Summary points to this draft rather than restating it. Where one program fields several systems, each system's SSP carries its own Section 2. A program-level description covering all of them may sit in front of the SSPs, while the SADD covers the program once.

**Authorization Boundary:** `[carry the boundary unchanged from the CCSD (`GV-5.4.5`), describing it, stating what is in scope, what is not, and why. Where the program fields more than one system, name the others and the path that connects this system to them.]`

**Inherited Services:**

| Provider | What the System Inherits | Basis |
|---|---|---|
| `[e.g. cloud service provider]` | `[e.g. physical, environmental, and infrastructure controls]` | `[e.g. DoD Provisional Authorization at the stated impact level]` |
| `[e.g. cloud access point or cyber defense service provider]` | `[...]` | `[...]` |

> State inheritance at the level of the service here. The SCTM records it control by control (`GV-5.9`), and Inherited Control Validation (`GV-5.12`) confirms the provider still delivers it.

**Component Inventory:**

| Component | Function | Deployment Type | Affected Components |
|---|---|---|---|
| `[component]` | `[what it does for the mission]` | `[Cloud / On-Premises / Hybrid / Cyber-Physical System (OT/ICS) / Air-Gapped/Isolated]` | `[the most specific Affected Components values that are true]` |

> Group the rows by segment where the system has more than one. Use the SABER's own Deployment Type and Affected Components values, as defined in the introduction's Outcome and Activity Metadata Methodology, so the SADD can filter outcomes against this footprint without translating terms. This is the architecture-level inventory. The inventory of record belongs to Asset Inventory and Discovery (`DI-1.1`), which also holds the application and model records `AP-4.7`, `AI-6.7`, `GV-3.1.4`, and `GV-4.6.3` write.

**Operational Context:** `[how the system is used to accomplish the mission, and its operational environment. This is the CONOPS content PL-7 covers, held as a section here rather than as a standalone document. Note: PL-7 is only partial here because it also covers the system's relationships with other organizations, which can extend beyond what fits in this section. Reference an external CONOPS or interconnection agreement if the program maintains one separately.]`

**Data Flows:**

| # | From | To | Data | Crosses | Protection |
|---|---|---|---|---|---|
| `[F1]` | `[source]` | `[destination]` | `[what moves, and how often]` | `[the segment, zone, or boundary crossed]` | `[how the flow is authenticated, encrypted, filtered, or approved]` |

> List every flow that crosses a segment, zone, or authorization boundary. Flows inside a single component can be left out.

**Users and Roles:**

| Role | Access | Approximate Number |
|---|---|---|
| `[role]` | `[what the role reaches, and from where]` | `[count]` |

**Non-Person Entities:** `[the workload, pipeline, device, and AI agent identities that act in the system, and what each may do]`

**Interconnections and External Dependencies:**

| Party | Connects To | Basis |
|---|---|---|
| `[external system, service, or organization]` | `[the component it reaches]` | `[interconnection agreement, service agreement, or the service's own authorization]` |

> Each interconnection needs an agreement under System Interconnection Agreements (ISA/MOU/MOA) (`GV-5.6`) or rests on the connected service's own authorization. Each is also a likely source of an information type in the CCSD.

**Assumptions and Exclusions:** `[what the system relies on others to provide, such as enterprise services or facility security, and anything deliberately left outside the boundary, with the reason]`

**Security Role Holders:**

| Role | Named Individual | Contact |
|---|---|---|
| Authorizing Official (AO) | | |
| ISSM | | |
| ISSO | | |
| System Owner | | |
| `[other roles the program designates]` | | |

---

## 3. Information Types and Categorization

> Carry these in from their owning outcomes rather than re-deriving them here. The information types come from the Categorization and Control Selection Document (CCSD, `GV-5.4`), which the PMO ISSE drafts for SCA review and AO approval. The categorization and its rationale come from Security Categorization (`GV-5.5`), which also requires that this result be documented in this plan. Security Categorization's own reassessment handles any update that moves a provisional CCSD value, so don't edit the table below directly.

| Information Type | Confidentiality | Integrity | Availability | Source |
|---|---|---|---|---|
| `[information type]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | CCSD |

**System-Level Impact, computed from the CCSD's per-type values above** (per Security Categorization, `GV-5.5.1`):

| Confidentiality | Integrity | Availability | Resulting Baseline |
|---|---|---|---|
| `[Low / Moderate / High]` | `[Low / Moderate / High]` | `[Low / Moderate / High]` | `[Low / Moderate / High]` |

**Categorization Rationale:** `[carried from Security Categorization's own documented rationale, not re-argued here. Include any high-water-mark departure, whether aggregation raised a level above every individual information type or a named, real compensating architectural separation justified a lower one]`

**AO Concurrence on Categorization:** `[name, date. This concurrence is a distinct, earlier act than this document's own Approval in Section 8, and it is required before the categorization above is used to select the control baseline. Recording the categorization here without it satisfies only half the requirement. The result must be documented in this plan, and separately, the AO's review and concurrence on it must be verified. Don't conflate this with the SSP-wide approval in Section 8, which approves the whole plan once it's complete. This field concurs in the categorization specifically, upstream of the baseline it selects.]`

---

## 4. Baseline and Overlays in Force

`[Carry this in from the SADD's Section 2, which itself carries the AO-approved CCSD. That includes the authorization framework, the cloud impact level where the system is cloud-hosted, and the resulting NIST SP 800-53 Rev 5 baseline (Low/Moderate/High). It also includes every applicable overlay checked there, whether SAP-specific, classified information, privacy, intelligence community, cloud computing, cross domain solution, or otherwise. Don't re-tailor here, since this section states what's already in force. For controls inherited from a cloud or common control provider, name each provider and its authorization. Then point to the SCTM's inherited, shared, and program-owned designations that Inherited Control Validation (`GV-5.12`) maintains, rather than restating the provider's own narratives.]`

---

## 5. Reusable Capability Narrative (copy this pattern into Section 6)

> Write one narrative per SADD capability, **not** per outcome and not per control. This structural choice keeps the document a story someone can read start to finish, rather than a second, slower rendering of the SCTM's control-by-control matrix. Narrating one outcome at a time reads as a list of disconnected entries, and the same product or mechanism gets explained again in each outcome that uses it. A capability narrative follows the work in a logical order, introduces each product once, and doesn't name outcomes in its prose. The outcome table beneath it carries the traceability instead.
>
> List each outcome's related controls in the table so the mapping is visible, but don't describe or re-argue each one. That reasoning already lives in the SADD's own NIST Control Mapping, and repeating it is exactly the duplication this design avoids. A capability narrative implicitly covers every control its table lists, while the SCTM proves, control by control, that the chain from outcome to control is complete. Link the SCTM's per-control narratives to the capability heading, since no outcome has a heading of its own here.
>
> **Configuration specifics belong in the governing plan, not here.** If a program-wide plan (AMP, CMP, KMP, ASP, AISP, etc.) satisfies this outcome, the narrative says *that* and points to the plan's own section rather than restating its content. For example, the AMP's Privileged Access Management section carries the actual GBAC role list, while this document just says which system uses it and how. That split keeps this document readable at a high level while the specifics stay precise and in one place.

##### `[SADD Capability ID, e.g. ID-4]`: `[Capability Title]`

`[the story, in plain language, of what the system currently does across this capability's in-scope outcomes, what it doesn't do, and what's planned, written from what the SIP actually delivered rather than what the SADD designed. Several paragraphs, ordered so each leads into the next, with the deployed products named once where they first appear. Write planned work in the future tense and delivered work in the present tense, so a partly built capability mixes the two. Name a gap the program is carrying and reference the POA&M item tracking it. Leave configuration values to the governing plan the table points to.]`

| Outcome | Status | Related NIST Controls | Source SIP Record | Configuration Detail |
|---|---|---|---|---|
| `[ID-4.1: Outcome Title]` | `[Currently Does / Partially Does / Does Not / Planned]` | `[bare list carried from the outcome's NIST Control Mapping in the SADD, e.g., AC-2, AC-2(1), IA-2]` | `[the SIP outcome record naming the deployed product]` | `[optional, the governing plan section holding the specifics, e.g., AMP Section 10]` |

---

## 6. Capability Narratives by Focus Area

> Mirror the SADD's and SIP's own focus area structure so every outcome traces across all three documents by the same ID. Include only the focus areas and outcomes the SADD actually selected into scope. Within an in-scope focus area, add a `#####` capability heading per in-scope SABER capability, one level below the `####` focus area heading. Title it exactly as the framework does and as the SADD's and SIP's own Section 5/4 does, then place that capability's narrative and outcome table underneath it. The table rows keep the focus area→capability→outcome nesting every document in this family reuses, so an outcome still traces by ID even without a heading of its own.

### Protect (Zero Trust Protections)

#### ID: Identity
`[Capability narratives, each with its outcome table]`

#### DI: Device and Infrastructure
`[Capability narratives, each with its outcome table]`

#### NE: Network and Environment
`[Capability narratives, each with its outcome table]`

#### AP: Application
`[Capability narratives, each with its outcome table]`

#### AI: Artificial Intelligence
`[Capability narratives, each with its outcome table]`

#### DA: Data
`[Capability narratives, each with its outcome table]`

### Operate (Defensive Cyber Operations)

#### DE: Detection
`[Capability narratives, each with its outcome table]`

#### RS: Response
`[Capability narratives, each with its outcome table]`

#### RC: Recovery
`[Capability narratives, each with its outcome table]`

### Manage (Mission Assurance Management)

#### GV: Governance
`[Capability narratives, each with its outcome table]`

#### RK: Risk
`[Capability narratives, each with its outcome table]`

#### CO: Compliance
`[Capability narratives, each with its outcome table]`

---

## 7. Distribution and Protection

> This document, in full, is a targeting aid for anyone who obtains it, since its capability narratives name what's implemented, what isn't, and by implication where the weaknesses are. Bound its distribution deliberately rather than treating it as generally readable.

**Distribution model:** a scoped extract to the operating elements that need it, with the full document held to the approving authority and the security organization. `[name the program's actual extract/full-document split here]`

**Marking:** `[the classification/handling markings this document carries, inherited from the system's own categorization]`

**Storage and Access Restriction:** `[where this document is held and who has access. Keep it version-controlled and access-restricted, consistent with how the program protects its other authorization artifacts]`

---

## 8. Approval

**Approved By:** `[the authorizing official or their designated representative. The Document Control note above distinguishes this approval from the ATO decision]`

**Package Accuracy Attestation:** `[where the program's authorization framework requires a signed statement that the system was implemented as designed and the package is complete, name the signer and where it is filed. That statement is the Package Accuracy Attestation (GV-5.8.4), or the System Validation Letter under JSIG. Under DoD RMF and ICD 503, note that the system owner's approval of this plan carries that accountability]`

**Reviewed By (prior to approval):** `[ISSM and stakeholders circulated for review]`

**Approval Date:** `[date]`

**Distributed To:** `[confirm distribution per Section 7's model]`

---

## 9. Periodic Review and Revision

**Review Cadence:** Annual, as a floor, though this is not the document's actual revision trigger.

**Revision Triggers (event-driven, not calendar-driven):** `GV-5.3.3` names four, namely changes to the system, changes to its environment of operation, problems identified during plan implementation, and problems identified during control assessments. In practice, two feeder mechanisms carry nearly all four:
- **System and environment changes:** the Security Impact Analysis (`GV-5.11`) is the most reliable single source. Its significance determination (`GV-5.11.3`) flags each SSP update a change requires, on the per-change record in `SIA-RECORD-TEMPLATE.md`. Connect the two so this plan stays current without anyone having to audit it separately for currency.
- **Problems identified during plan implementation or control assessments:** these enter through the Security Assessment Report (SAR) and the Plan of Action and Milestones (POA&M). A finding that only a correction to an outcome's status narrative can close is closed here, not against an outcome elsewhere that can't close it. This covers both implementation-time problems the program finds itself and assessment-time problems an assessor finds.

---

## 10. Machine-Readable Authoring (Optional, Level 3 / Optimal)

> Author and maintain this SSP as OSCAL source under version control. Generate the human-readable document from that source, and validate every change against the OSCAL schema in the same pipeline the program uses for code. This is optional beyond minimum ATO requirements, but it buys real downstream value. Specifically, the SCTM's own automation, the Application focus area's Evidence Export Pipeline, and an assessor's own tooling all consume an OSCAL-native SSP without a transcription step.
>
> **Settle the direction of authorship before the first generation runs.** A program that generates OSCAL from a document it keeps editing by hand ends up with two sources of truth and a rendering that drifts silently from the record. Pick one direction, with OSCAL source generating the prose and never the reverse, and hold to it.

**Authoring format:** `[prose / OSCAL-native / OSCAL-generated-from-source]`

**If OSCAL-native:** `[repository location, validation pipeline, rendering mechanism]`
