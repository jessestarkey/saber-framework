# System Security Plan (SSP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's System Security Plan per the SABER framework (`saber-framework` repo, `GV-5.3`). "An architecture states what a program intends to build and the SSP records what it did" — this is the realized counterpart to the SADD's prospective design and the Security Implementation Plan's prospective tool choices. It carries `High` Security Impact for two reasons: `PL-2` and `PL-1` are both drawn into every categorization tier's baseline, and it is the single document an assessor reads to learn what the program claims to have done.
>
> **Write every implementation statement from what the Security Implementation Plan actually delivered, not from what the SADD designed.** A statement describing an intended product rather than the deployed one is the defect an assessor finds first.
>
> **What this document is not:**
> - **Not the SADD.** The SADD states design intent; this states realized fact. Don't restate Design Intent here — reference the SADD outcome ID and write what was actually built against it.
> - **Not the Security Implementation Plan.** That plan is still prospective (tool chosen, not yet necessarily deployed everywhere); this plan is the record of what's actually in place. Reference the SIP's implementation record by outcome ID rather than re-deriving tool choices here.
> - **Not the SCTM.** The Security Controls Traceability Matrix renders this same obligation as a matrix rather than narrative — citing `PL-2` against both would count one obligation twice. Keep the two reconciled (the SCTM's own review activity does this), but don't maintain a third copy of the same coverage index anywhere else.
> - **Not the JSIG requirements traceability artifact.** That's a separately maintained evidentiary record outside the SABER's own scope; this plan feeds it, it isn't it.
>
> **This document's own NIST Control Mapping** (the SABER's `GV-5.3` outcome, which this template as a whole exists to satisfy): `PL-2 (full)`, split clause by clause across three activities of authorship — *developing* the plan's content (Sections 1-6, the bulk of this template) and *protecting* it (Section 7's marking and storage restrictions) both happen at authoring time; *approving and distributing* it happens at Section 8; *reviewing and updating* it on an ongoing basis happens at Section 9 — review is Section 9's clause alone, not Section 8's; Section 8's own stakeholder circulation is a different, non-`PL-2` sense of "review." `PL-1 (partial)`, the planning-family *procedures* dimension — the *policy* tier is held elsewhere, by the Governance domain's Security Policy Framework, the same disjoint-by-layer split that outcome records for `SC-1`/KMP, `IR-1`/IRP, and `SR-1`/SCRM; this document is the still-missing procedures counterpart. `PL-7 (partial)`, the CONOPS content in Section 2's Operational Context and Security Role Holders fields (how the system is used to accomplish the mission, its operational environment, and the individuals holding its key roles), partial because `PL-7` also covers relationships with other organizations that can extend past what fits here. **Declined:** `PL-4` is not touched — the Governance domain's Rules of Behavior and Acceptable Use Policy holds it in full.
>
> **Organizing principle.** The SABER's own introduction states that "a program's System Security Plan... can adopt the same pillar, domain, and capability structure [as the SABER's own outline] to organize its own content instead of an ad hoc control-family ordering, inheriting the same navigability without the SABER governing or producing either document." This template does exactly that — Section 6 is organized by the same twelve domains SADD-TEMPLATE.md and SECURITY-IMPLEMENTATION-PLAN-TEMPLATE.md use, not by NIST SP 800-53 control family, so a reader can trace one outcome across all three documents without re-sorting. The trailing clause matters: adopting this structure is this program's own choice, not something the SABER itself governs or produces for this document.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SSP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[PMO ISSE name/role]` |
| Approving Authority | `[the authorizing official (AO) or their designated representative]` |
| Security Categorization | `[Low / Moderate / High — see Section 3; recorded here per Security Categorization's own requirement, GV-5.5, that this plan is where the categorization result is documented]` |
| Source SADD Version | `[the SADD this plan's implementation statements trace to]` |
| Source SIP Version | `[the Security Implementation Plan this plan's statements are written from]` |
| Classification / Handling | `[marking]` |

**This approval is a separate act from the authorization (ATO) decision.** Approving this SSP accepts the plan as the description the system will be assessed against; the ATO Process (`GV-5.8`) separately accepts the risk of operating the system so described. A program that collapses the two discovers the cost when an assessment begins against a plan the AO never actually agreed was the right one — don't let SSP approval stand in for authorization, and don't let authorization stand in for SSP approval.

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review annually at minimum, but the changes that actually drive revision arrive event by event, not on the calendar — see Section 9.

---

## 1. Purpose and Source

`[One paragraph: this SSP records how [program name] has actually implemented the tailored control set the SADD (version [x]) designed and the Security Implementation Plan (version [y]) selected tools and sequencing for. It is written to be read by an assessor without requiring the SADD or SIP open beside it for basic orientation, though full traceability runs back to both.]`

---

## 2. System Identification

**Components and Boundary:** `[describe the system's components and the authorization boundary they sit inside — what's in scope, what isn't, and why]`

**Operational Context:** `[how the system is used to accomplish the mission, and its operational environment — this is the CONOPS content PL-7 covers, held as a section here rather than as a standalone document. Note: PL-7 is only partial here because it also covers the system's relationships with other organizations, which can extend beyond what fits in this section — reference an external CONOPS or interconnection agreement if the program maintains one separately.]`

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

> Carry these in from their owning outcomes — don't re-derive them here. The information types come from the Information Categorization and Selection Checklist (ITCSC, `GV-5.4`); the categorization and its rationale come from Security Categorization (`GV-5.5`), which also holds the requirement that this result be documented in this plan. An update that moves a provisional ITCSC value is handled by Security Categorization's own reassessment, not by editing the table below directly.

| Information Type | Confidentiality | Integrity | Availability | Source |
|---|---|---|---|---|
| `[information type]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | ITCSC |

**System-Level Impact, computed from the ITCSC's per-type values above** (per Security Categorization, `GV-5.5.1`):

| Confidentiality | Integrity | Availability | Resulting Baseline |
|---|---|---|---|
| `[Low / Moderate / High]` | `[Low / Moderate / High]` | `[Low / Moderate / High]` | `[Low / Moderate / High]` |

**Categorization Rationale:** `[carried from Security Categorization's own documented rationale, not re-argued here — including any high-water-mark departure, whether aggregation raised a level above every individual information type or a named, real compensating architectural separation justified a lower one]`

**AO Concurrence on Categorization:** `[name, date — this is a distinct, earlier act from this document's own Approval in Section 8, required before the categorization above is used to select the control baseline. Recording the categorization here without it satisfies only half the requirement: the result must be documented in this plan, and separately, the AO's review and concurrence on it must be verified. Don't conflate this with the SSP-wide approval in Section 8 — that approves the whole plan once it's complete; this concurs in the categorization specifically, upstream of the baseline it selects.]`

---

## 4. Baseline and Overlays in Force

`[Carry this in from the SADD's Section 2 — the resulting NIST SP 800-53 baseline (Low/Moderate/High) and every applicable overlay (SAP-specific, classified information, privacy, intelligence community, cloud computing, cross domain solution, or otherwise) that was checked there. Don't re-tailor here; this section states what's already in force.]`

---

## 5. Reusable Control Implementation Statement (copy this pattern into Section 6)

> One statement per control or enhancement in the tailored set. Copy this pattern into the relevant domain subsection in Section 6. Trace every statement back to the SADD outcome(s) that satisfy the control and the SIP record that chose how — this section is where those two prospective documents become one realized fact.

#### `[Control ID, e.g. AC-2(1)]`

**Implementation Status:** `[Implemented / Partially Implemented / Planned / Alternative Implementation / Not Applicable]`

**Responsibility:** `[System-Specific / Hybrid / Inherited — if inherited, name the common control provider]`

**Implementation Statement:** `[what was actually built and how it satisfies this control — written from the SIP's deployed choice, not the SADD's design intent. State the realized fact: what runs, where, configured how, not what was planned to run.]`

**Source SADD Outcome(s):** `[outcome ID(s) this control's design intent traces to]`

**Source SIP Record:** `[the SIP outcome record naming the actual tool/product/service deployed]`

---

## 6. Control Implementation Statements by Domain

> Mirror the SADD's and SIP's own domain structure so every control traces across all three documents by the same outcome ID. Only include domains/outcomes the SADD actually selected into scope.

### Protect (Zero Trust Protections)

#### ID: Identity
`[Control implementation statements]`

#### DI: Device and Infrastructure
`[Control implementation statements]`

#### NE: Network and Environment
`[Control implementation statements]`

#### AP: Application
`[Control implementation statements]`

#### AI: Artificial Intelligence
`[Control implementation statements]`

#### DA: Data
`[Control implementation statements]`

### Operate (Defensive Cyber Operations)

#### DE: Detection
`[Control implementation statements]`

#### RS: Response
`[Control implementation statements]`

#### RC: Recovery
`[Control implementation statements]`

### Manage (Mission Assurance Management)

#### GV: Governance
`[Control implementation statements]`

#### RK: Risk
`[Control implementation statements]`

#### CO: Compliance
`[Control implementation statements]`

---

## 7. Distribution and Protection

> This document, in full, is a targeting aid for anyone who obtains it — it lists every control, its implementation, and by implication its weaknesses. Bound its distribution deliberately rather than treating it as generally readable.

**Distribution model:** a scoped extract to the operating elements that need it, with the full document held to the approving authority and the security organization. `[name the program's actual extract/full-document split here]`

**Marking:** `[the classification/handling markings this document carries, inherited from the system's own categorization]`

**Storage and Access Restriction:** `[where this document is held and who has access — version-controlled, access-restricted, consistent with how the program protects its other authorization artifacts]`

---

## 8. Approval

**Approved By:** `[the authorizing official or their designated representative — see the Document Control note above distinguishing this from the ATO decision]`

**Reviewed By (prior to approval):** `[ISSM and stakeholders circulated for review]`

**Approval Date:** `[date]`

**Distributed To:** `[confirm distribution per Section 7's model]`

---

## 9. Periodic Review and Revision

**Review Cadence:** Annual, as a floor — this is not the document's actual revision trigger.

**Revision Triggers (event-driven, not calendar-driven):** `GV-5.3.3` names four — changes to the system, changes to its environment of operation, problems identified during plan implementation, and problems identified during control assessments. In practice, two feeder mechanisms carry nearly all four:
- **System and environment changes:** a security impact analysis performed under Asset Lifecycle Change Control (`DI` domain, which holds `CM-4` in full) is the most reliable single source. Connect the two so this plan stays current without anyone having to separately audit it for currency.
- **Problems identified during plan implementation or control assessments:** enters through the Security Assessment Report (SAR) and the Plan of Action and Milestones (POA&M). A finding closable only by correcting an implementation statement closes here, not against an outcome elsewhere that can't close it — this covers both implementation-time problems the program finds itself and assessment-time problems an assessor finds.

---

## 10. Machine-Readable Authoring (Optional — Level 3 / Optimal)

> Author and maintain this SSP as OSCAL source held under version control, generating the human-readable document from that source and validating every change against the OSCAL schema in the same pipeline the program uses for code. This is optional beyond minimum ATO requirements, but it buys real downstream value: an OSCAL-native SSP is consumed without a transcription step by the SCTM's own automation, by the Application domain's Evidence Export Pipeline, and by an assessor's own tooling.
>
> **Settle the direction of authorship before the first generation runs.** A program that generates OSCAL from a document it continues to edit by hand ends up with two sources of truth and a rendering that drifts silently from the record. Pick one direction — OSCAL source generating the prose, never the reverse — and hold to it.

**Authoring format:** `[prose / OSCAL-native / OSCAL-generated-from-source]`

**If OSCAL-native:** `[repository location, validation pipeline, rendering mechanism]`
