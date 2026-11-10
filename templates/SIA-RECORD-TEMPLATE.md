# Security Impact Analysis (SIA) Record — Template

> **How to use this template.** This is a fill-in scaffold for one Security Impact Analysis record under the SABER (`GV-5.11`, in [11-saber-governance.md](../framework/11-saber-governance.md)). Unlike the plan templates, it is not a document issued once and then revised. Instead, copy it for every proposed change that reaches the SIA intake, and retain the completed record with the change record it analyzes. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **How it is organized.** Each section is one step of the analysis, in the order the four activities run, namely intake and classification (`GV-5.11.1`), impact determination (`GV-5.11.2`), significance determination and routing (`GV-5.11.3`), and post-change control verification (`GV-5.11.4`). Sections 1 through 4 are completed before the change is approved, and Section 5 after it is implemented.
>
> **What this record is, and is not:**
> - **Not the change approval.** The change process that owns the change approves it, under the Configuration Control Board (`GV-1.5`) where the change goes there. This record informs that approval and, for a significant change, the AO's decision, but it grants neither.
> - **Not the asset-level analysis.** Several outcomes each analyze a change's impact on what they govern and hand the result here. These are the Device and Infrastructure focus area's Change Risk Assessment (`DI-2.2.2`), System Prompt Governance (`AI-8.10`), Deployment Risk Threshold Evaluation (`AP-4.5`), Model Deployment Risk Threshold Evaluation (`AI-6.5`), and Model Optimization Governance (`AI-6.8`). This record asks a different question, namely whether the change alters anything the authorization was granted against.
> - **Not the Privacy Impact Assessment.** A change touching personally identifiable information goes to Privacy Impact Assessments (`CO-4.2`) through its trigger criteria (`CO-4.2.1`), and this record notes the referral.
> - **Not the documentation update.** Section 4 flags the SSP, SCTM, CCSD, and authorization package updates a change requires, while the outcomes that own those artifacts make them.
>
> **This record's NIST Control Mapping:** `CM-4 (partial)` covers the system-level slice of security and privacy impact analysis, held jointly with the asset-level slices in Asset Lifecycle Change Control (`DI-2.2`) and System Prompt Governance (`AI-8.10`). `CM-4(2) (full)` covers the post-change verification in Section 5.
>
> **Standard changes.** The Configuration Control Board may classify a routine change in advance as standard, such as a patch applied within an approved baseline. Such a change is recorded against that standing classification in Section 1 and does not need Sections 2 through 5 completed one by one. Keep the standing classification itself, with the change classes it covers, as a single record that Section 1 of this template references.

---

## Record Control

| Field | Value |
|---|---|
| SIA Record ID | `[e.g., SIA-2026-0142]` |
| Change Record ID | `[the identifier in the originating change process's own system]` |
| Originating Change Process | `[asset change control (DI-2.2) / network configuration / identity platform / application release / model or prompt change / OT/ICS maintenance / emergency change (DI-2.2.5)]` |
| Requested By | `[name, role]` |
| Analyst | `[name, role]` |
| Date Opened | `[YYYY-MM-DD]` |
| Status | `[Open / Awaiting AO / Approved to implement / Implemented, verification pending / Closed]` |
| Classification / Handling | `[marking, noting that an SIA record describes the boundary and the controls a change weakens or strengthens]` |

---

## 1. Change Description and Classification

*Traces to `GV-5.11.1`.*

**What is changing, and why:** `[a description someone who was not in the room can follow]`

**Standard change:** `[No / Yes. If Yes, cite the standing classification it falls under, and stop here unless the change departs from it.]`

| Touches | Yes / No | Which |
|---|---|---|
| Components | `[Yes/No]` | `[component classes and named components]` |
| Authorization boundary | `[Yes/No]` | `[what moves across or within it]` |
| Interconnections | `[Yes/No]` | `[which agreements under GV-5.6]` |
| Information types | `[Yes/No]` | `[types added, removed, or newly held in a different place]` |
| Control implementations | `[Yes/No]` | `[control IDs, as recorded in the SCTM]` |

**Asset-level analysis received:** `[the originating process's own analysis and its result (e.g., DI-2.2.2 Change Risk Assessment). For network configuration, identity platform, and OT/ICS maintenance changes, which have no asset-level analysis of their own, write "none, analyzed here directly."]`

---

## 2. Security and Privacy Impact Determination

*Traces to `GV-5.11.2`.*

> Ask what the change does to what the authorization rests on, not what it does to the resource. A change can leave every configuration baseline intact and still move the authorization, as a new interconnection, a replaced control implementation, or a newly admitted information type each does.

| Authorization Element | Impact | Determination and Rationale |
|---|---|---|
| Boundary | `[None / Changes]` | `[what changes and why it matters]` |
| Interconnections | `[None / Changes]` | |
| Information types | `[None / Changes]` | `[a new type also triggers a CCSD update, flagged in Section 4]` |
| Categorization | `[None / Could move a level]` | `[which level, and why]` |
| Control implementations | `[None / Weakened / Strengthened / Replaced]` | `[per affected control ID]` |
| Privacy | `[None / Touches PII]` | `[if PII is touched: PIA referral reference under CO-4.2.1]` |

**Affected controls to verify after implementation (carried to Section 5):** `[control IDs]`

**Analyst's conclusion:** `[one or two sentences stating the net impact and why it follows from the table above]`

---

## 3. Emergency Change (complete only if applicable)

> An emergency change implemented through the Emergency Change Process (`DI-2.2.5`) is analyzed retrospectively on the same terms. If it is found significant after the fact, it is reported to the AO as such rather than quietly absorbed.

**Implemented on:** `[date]` **Analyzed on:** `[date]` **Found significant after the fact:** `[Yes/No]` **Reported to AO:** `[date and reference, if Yes]`

---

## 4. Significance Determination and Routing

*Traces to `GV-5.11.3`.*

> Apply the reauthorization trigger criteria that Ongoing Authorization publishes (`GV-5.10.2`) rather than defining new ones here. This section decides that the AO needs to act, but it does not act for them.

**Significant:** `[Yes / No]`

**Criterion met (or why none is met):** `[cite the specific GV-5.10.2 criterion]`

| Routing | Date | Decision / Reference |
|---|---|---|
| SCA review | `[date]` | `[comment]` |
| AO decision (significant changes only, before implementation) | `[date]` | `[approved / approved with conditions / reauthorization required / disapproved]` |
| Reported in Periodic Authorization Status Reporting (`GV-5.10.3`) (not-significant changes) | `[reporting period]` | `[report reference]` |

**Documentation updates required**, made by the owning outcome and tracked here until done:

| Artifact | Required? | Owner | Done |
|---|---|---|---|
| SSP (`GV-5.3`) | `[Yes/No]` | | `[date]` |
| SCTM (`GV-5.9`) | `[Yes/No]` | | `[date]` |
| CCSD (`GV-5.4`) | `[Yes/No]` | | `[date]` |
| Authorization package (`GV-5.8`) | `[Yes/No]` | | `[date]` |
| Interconnection agreement (`GV-5.6`) | `[Yes/No]` | | `[date]` |
| `[other]` | `[Yes/No]` | | `[date]` |

---

## 5. Post-Change Control Verification

*Traces to `GV-5.11.4`.*

> Verify the controls Section 2 identified as affected, rather than the whole control set or only the asset's configuration. Post-Change Configuration Validation (`DI-2.2.4`) confirms that an asset still matches its baseline. However, a firewall rule change can leave the device on baseline while opening a path the boundary control was meant to close. Where Automated Technical Control Compliance Monitoring (`CO-1.2`) already covers a control, cite its result rather than repeating the check.

**Change implemented on:** `[date]`

| Control ID | Implemented Correctly | Operating as Intended | Meeting Its Security and Privacy Requirements | Method / Evidence | Verified By / Date |
|---|---|---|---|---|---|
| `[control]` | `[Yes/No]` | `[Yes/No]` | `[Yes/No]` | `[test, inspection, or CO-1.2 result reference]` | `[name, date]` |

**Failures:** `[any control that failed verification, and the POA&M item or rollback it led to]`

---

## Closure

**Closed By:** `[analyst or ISSM]`, `[date]`

**Retention:** `[where this record is retained with its change record, and for how long]`
