# Categorization and Control Selection Document (CCSD) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Categorization and Control Selection Document per the SABER framework (`saber-framework` repo, `GV-5.4`), RMF Step 2 (Select) for the program. The PMO ISSE drafts it, the SCA reviews it, and the AO approves it; the SADD is then built against the approved version, never the draft. Under JSIG this document is the Information Technology Categorization and Selection Checklist (ITCSC). Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **How it is organized.** Four activities route into the CCSD: `GV-5.4.1` (information type inventory), `GV-5.4.2` (provisional impact values), `GV-5.4.3` (periodic update), and `GV-5.4.4` (control selection and tailoring draft). Sections 2 and 3 carry the first two, Sections 5 through 7 carry the tailoring draft, and Periodic Review and Revision carries the update. Section 4 is not produced here: it carries in the system-level determination from Security Categorization (`GV-5.5`), because the baseline in Section 5 cannot be selected without it and a reviewer reading this document should not have to open the SSP to see it.
>
> **What this document is, and is not:**
> - **Not the system categorization of record.** The system-level confidentiality, integrity, and availability levels are determined by Security Categorization (`GV-5.5.1`) and recorded, with the AO's concurrence, in the SSP (`GV-5.5.2`). This document holds the per-type inputs and repeats the result for reference.
> - **Not the SCTM.** The approved control set is recorded per control, with its inherited, shared, or program-owned designation, in the Security Controls Traceability Matrix (`GV-5.9.1`). This document holds the selection and the tailoring rationale; the SCTM holds the per-control record that follows from it.
> - **Not the requirements traceability artifact.** Where the program's authorization framework publishes baselines or overlays against NIST SP 800-53 Revision 4, this document still cites Rev 5 identifiers, and the Rev 4 to Rev 5 reconciliation lives in the program's requirements traceability artifact.
> - **Not the SADD.** This document says which controls the program must satisfy; the SADD says how the program's architecture satisfies them.
>
> **This document's own NIST Control Mapping:** `RA-2 (partial)` for the information half of the control's first element, the per-type categorization and provisional values, held jointly with Security Categorization (`GV-5.5`); `PL-11 (partial)` for drafting the tailoring of the selected baseline, the AO's approval being the act that makes it the program's baseline.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| CCSD Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[PMO ISSE]` |
| Reviewed By | `[SCA]` |
| Approved By | `[AO or designated representative — see Review and Approval, below]` |
| Authorization Framework | `[DoD RMF (DoDI 8510.01) / JSIG / ICD 503]` |
| Cloud Impact Level (DoD Cloud Computing SRG) | `[IL5 / IL6 / not cloud-hosted]` |
| Classification / Handling | `[marking; an aggregated inventory of a program's information types is often more sensitive than any single type in it]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft for SCA review |

> Append a row for every revision; never edit or renumber a prior row. Record the AO approval date against the version it approved, since the SADD and the SSP cite this document by approved version.

---

## Purpose and Scope

`[One paragraph: this CCSD enumerates the information types [program name] processes, stores, and transmits, assigns each a provisional impact value, and drafts the control selection and tailoring the program proposes against the resulting baseline, for SCA review and AO approval. State the authorization boundary it covers, naming any enclave categorized separately, and the authorizing authority or authorities it is submitted to.]`

---

## 1. System Summary

`[A short description of the system's mission, users, and boundary: enough for the SCA and AO to judge whether the information type inventory below is complete. Point to the SADD and SSP for the full description rather than reproducing it. Name every interconnection that brings information into or out of the boundary, since each is a likely source of an information type.]`

---

## 2. Information Type Inventory

*Traces to `GV-5.4.1`.*

> Completeness is the whole difficulty. The types that go missing are predictable: the security telemetry and audit records the system generates about itself, backup and archive copies held under a different retention rule, information the system only transits for another party, and, in a program with an AI/ML or OT/ICS estate, training corpora and process and telemetry data. Where mission data does not map cleanly to a catalog type, record the closest match and the deviation rather than inventing a type. The Data domain's Data Discovery, Labeling, and Classification (`DA-1.1`) is the check on this list, not its source: a discovery result with no row here is a finding.

| # | Information Type | NIST SP 800-60 / CNSSI 1253 Identifier | Source | Owner | Where Held Inside the Boundary | Notes |
|---|---|---|---|---|---|---|
| 1 | `[information type]` | `[catalog identifier]` | `[originating system, interconnection, or user population]` | `[information owner]` | `[components or enclaves]` | `[deviation from the catalog type, if any]` |

---

## 3. Provisional Impact Values

*Traces to `GV-5.4.2`.*

> Use the FIPS 199 levels as qualified by CNSSI 1253 for national security systems. Write a rationale for every value that departs from the catalog's recommended provisional value. Aggregation of otherwise unremarkable types routinely pushes a value above the catalog default, and integrity and availability are the values most often set carelessly: a program reasoning only about disclosure finds at contingency planning time that its recovery objectives are not supportable under the baseline it selected.

| # | Information Type | Confidentiality | Integrity | Availability | Catalog Recommended (C/I/A) | Rationale for Any Departure |
|---|---|---|---|---|---|---|
| 1 | `[information type]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | `[L/M/H]` | `[rationale, or "matches catalog"]` |

---

## 4. System-Level Categorization (carried in)

> Carried in from Security Categorization (`GV-5.5.1`), which computes it from the values above under the aggregation rule the program is bound by, and recorded in the SSP with the AO's concurrence (`GV-5.5.2`). Don't determine it here. If this section and the SSP disagree, the SSP is the record and this section is out of date.

| Objective | System Impact Level | Basis |
|---|---|---|
| Confidentiality | `[Low/Moderate/High]` | `[high-water mark, or the documented reason for a departure]` |
| Integrity | `[Low/Moderate/High]` | `[basis]` |
| Availability | `[Low/Moderate/High]` | `[basis]` |

**AO concurrence:** `[date and reference of the AO's concurrence in the categorization]`

---

## 5. Baseline Selection

*Traces to `GV-5.4.4`.*

`[State the NIST SP 800-53 Rev 5 baseline the categorization selects. For a national security system, state that controls are selected per value under CNSSI 1253 rather than from a single collapsed high-water-mark baseline, and identify the CNSSI 1253 baseline tables applied.]`

---

## 6. Overlays and Cloud Impact-Level Requirements

*Traces to `GV-5.4.4`.*

> CNSSI 1253 overlays stack independently of one another. Check every one that applies rather than assuming only one is relevant. Where the system answers to more than one authorizing authority, such as a system holding both sensitive compartmented information and special access program data, the selection has to satisfy each authority's overlays at once; record the terms on which each accepts the other's decisions under Inherited Control Validation (`GV-5.12.4`).

| Overlay or Requirement Set | Applies? | Notes |
|---|---|---|
| Classified Information Overlay | `[Yes/No]` | |
| SAP Overlay(s) | `[Yes/No]` | `[name the specific SAP overlay(s), where the program is a SAP under JSIG]` |
| Intelligence Community (IC) Overlay | `[Yes/No]` | |
| Privacy Overlay (Low / Moderate / High) | `[Yes/No — if yes, which tier]` | `[based on PII sensitivity, not the system's own categorization]` |
| Space Platform Overlay | `[Yes/No]` | |
| Cross Domain Solution (CDS) Overlay | `[Yes/No]` | |
| Cloud Computing Overlay | `[Yes/No]` | |
| DoD Cloud Computing SRG Impact-Level Requirements | `[IL5 / IL6 / N/A]` | `[the SRG requirements beyond the baseline that the impact level adds]` |
| `[other overlay or requirement set]` | `[Yes/No]` | |

---

## 7. Tailoring Actions

*Traces to `GV-5.4.4`.*

> Record every tailoring action with its rationale. The rationale is what the SCA's review and the AO's approval actually examine, so an action without one is a decision the program will be asked to reconstruct at assessment. Drafting with the SABER in hand lets the PMO ISSE see which outcomes an action would remove before proposing it; list them, since an action the AO declines puts those outcomes back in scope of the SADD. Cite Rev 5 identifiers throughout.

| # | Control / Enhancement (Rev 5) | Action | Rationale | SABER Outcomes Affected | SCA Comment | AO Decision |
|---|---|---|---|---|---|---|
| 1 | `[e.g., AC-2(5)]` | `[Added / Removed / Parameter set / Compensating control / Scoped]` | `[why]` | `[outcome IDs]` | `[comment and disposition]` | `[Approved / Declined / Modified]` |

**Organization-defined parameters:** `[where parameter values are set, list them here or reference the parameter table maintained with the SCTM]`

---

## 8. Approved Control Set

`[After AO approval, state the approved control set's size by family and the number of controls added and removed by tailoring, and reference the SCTM (`GV-5.9.1`) where each approved control is recorded with its inherited, shared, or program-owned designation. The SADD is built against this approved set.]`

---

## Review and Approval

> The PMO ISSE drafts, the SCA reviews, and the AO approves (`GV-5.4.4`). Keep the three acts and their dates distinct, since the categorization concurrence in Section 4 and the approval of the control selection below are separate decisions.

**Drafted By:** `[PMO ISSE name, role]` — `[date]`

**SCA Review:** `[SCA name, role]` — `[date]`; comments dispositioned in Section 7

**AO Approval:** `[AO or designated representative]` — `[date]`; approved version `[version]`

---

## Periodic Review and Revision

> Per CCSD Periodic Update (`GV-5.4.3`).

**Review Cadence:** The trigger is change rather than a calendar, because an information type arrives with a system change and never with the passage of time.

**Revision Triggers (event-driven):**
- A new data source, mission, interconnection, or user population, including a connection agreed under System Interconnection Agreements (`GV-5.6`), a new feed into a training corpus, or a new mission customer
- An information type retired
- A Security Impact Analysis record (`GV-5.11.3`) that flags a CCSD update because a change admits an information type
- A change in an overlay or cloud impact-level requirement that binds the program

An update that moves a provisional value is handed to Security Categorization (`GV-5.5.3`) for reassessment rather than applied to Section 4 here, and the tailoring in Sections 5 through 7 is re-run on the same triggers, since a categorization that moves takes the baseline with it. A revised control selection goes back through SCA review and AO approval before the SADD is revised against it.
