# Security Assessment Plan — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Security Assessment Plan under the SABER (`RK-1.5`, in [12-saber-risk.md](../framework/12-saber-risk.md)). Write one for each assessment cycle, whether that is the initial assessment for authorization, an annual cycle, or a change-driven assessment. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Who writes it.** `RK-1.5.1` has the SCA develop and own the plan, with the PMO ISSE drafting the system description, the control-to-component crosswalk to the SCTM, and the evidence locations, and `RK-1.5.2` has the AO approve it before fieldwork begins. Many SCAs and DoD components require their own plan format. Where one does, map this template's content onto the required format, rather than submitting both.
>
> **Why this template is organized like the SABER outline.** The governing plan templates group activities by theme, because a person reads them as policy. An assessment plan is used differently. The assessor works through the boundary one area at a time, and every finding must land on the outcome that owns the fix. So Sections 5 to 7 follow the POMAV model's three pillars and their twelve focus areas, in the framework's reading order. Section 8 covers the two cross-cutting disciplines, Automate and Visualize, which change how evidence is gathered rather than what is assessed. Sections 1 to 4 set the basis, team, environment, and methods every focus area section relies on, and Section 9 sets the schedule and deliverables.
>
> **How the focus area sections use the control list.** The SCTM remains the only copy of the assessed control set. Each SCTM row names the SADD outcome that implements the control, and that outcome's focus area places the row in a section here. A control that several outcomes claim in partial slices is assessed slice by slice in each owning section. The SAR then records one determination for it, made only once every slice is assessed.
>
> **How this document relates to others:**
> - **The SCTM.** It supplies the control list, each control's outcome, and its System-Specific, Hybrid, or Inherited classification (`GV-5.9`). The appendix's matrix is drawn from it, not typed in again.
> - **The SADD.** Sections 5 to 7 assess its tailored outcomes. Its external dependency table names the providers whose results Section 1 may accept.
> - **The Compliance Program Plan.** Its Section 2 sets the scheduling method, assessor independence, and the criteria for accepting external results (`CO-2.2`). Its Section 3 sets the security control assessment's scope and specialized assessment forms (`CO-2.3`). This plan applies them to one cycle and does not restate them.
> - **The Continuous Monitoring Plan (ConMon).** It fixes how often each control family is assessed (`CO-2.1`). This plan covers the controls that cadence places in this cycle.
> - **The AI Cyber T&E Plan and Report.** Each use case's report is the adversarial test evidence that Section 5.5 examines (`AI-5`, `AI-9.9`).
> - **The SAR, RAR, and POA&M.** The assessor reports results in the SAR (`RK-1.6`). The RAR synthesizes risk from them (`RK-1.7`), and the POA&M tracks remediation (`RK-1.8`).
> - **The Security Implementation Plan.** A finding's fix is built in its issues. So Section 9 asks the SAR to cite each finding's outcome ID.
>
> **This document's own NIST Control Mapping:** `CA-2 (partial)` (`RK-1.5`), for developing the control assessment plan and having the AO approve it before the assessment. The SAR holds the reporting elements of `CA-2`. Control Assessment Scheduling and Security Control Assessment hold assessor selection and execution, along with `CA-2(1)`, `CA-2(2)`, and `CA-2(3)`.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Assessment Cycle | `[initial assessment for authorization / annual cycle YYYY / change-driven assessment for the change named]` |
| Plan Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[the SCA or lead assessor, with system content drafted by the PMO ISSE]` |
| Approved By | `[the AO or designated representative, per RK-1.5.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose outcomes this cycle assesses]` |
| Source SCTM Version | `[the SCTM version the control list is drawn from]` |
| Classification / Handling | `[marking, noting that test procedures and results describe how the system can be attacked]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Revise the plan when the AO retailors the control set or the system changes materially. Also revise it when a previous cycle shows a procedure that could not reach a determination (`RK-1.5.3`). See Periodic Review and Revision, below.

---

## Purpose and Scope

`[One paragraph: this plan defines the [assessment cycle] for [program name]. It states which controls are assessed, against which outcomes, and the procedures that determine whether each is effective. It also sets the team, environment, and schedule. The AO approves it before fieldwork, so the cycle runs against a scope the AO has seen.]`

---

## 1. Assessment Basis and Boundary

*Traces to `RK-1.5.1`.*

`[This section states the authorization boundary being assessed, citing the SSP and the CCSD's categorization and tailoring. It names the assessment cycle, the SCTM version, and the controls the ConMon's cadence places in this cycle. It lists the inherited controls and how each is validated, under Inherited Control Validation (GV-5.12). It names each external result the program accepts in place of its own assessment, such as a provider's authorization package. Each must meet the Compliance Program Plan's acceptance criteria. Finally, it states every surface that cannot be assessed this cycle and why. An unstated gap reads as coverage in the SAR.]`

---

## 2. Assessment Team, Roles, and Independence

*Traces to `RK-1.5.1`.*

`[This section names the lead assessor, each assessor, and the focus areas each one covers. It states the independence each assessor holds and the reporting line that provides it, against the criteria in the Compliance Program Plan (CO-2.2.2). It names a point of contact for each focus area, normally the focus area ISSE and the team that operates its outcomes. It also names the CSSP and SOC contacts who deconflict testing, and the ISSM who resolves scope disputes during fieldwork.]`

| Role | Name | Organization | Focus Areas Covered | Independence Basis |
|---|---|---|---|---|
| Lead assessor | `[name]` | `[organization]` | `[all / list]` | `[reporting line]` |
| Assessor | `[name]` | `[organization]` | `[list]` | `[reporting line]` |
| Focus area point of contact | `[name]` | `[team]` | `[focus area]` | `[not applicable]` |

---

## 3. Assessment Environment and Rules of Engagement

*Traces to `RK-1.5.1`.*

`[This section names the environment each test runs in, such as production, a preproduction copy, or a lab. Where a preproduction result stands for production, it says why. It lists the access granted to assessors, how it is provisioned, and when it is removed. It sets the test windows, the actions that are prohibited, and the stop conditions that halt testing. Destructive or disruptive testing of flight-safety, OT, or other mission-critical components is excluded unless the AO approves it here by name. It states how testing is announced to the SOC and the CSSP. Then a test is not handled as an incident, and a real incident is not dismissed as a test. Finally, it states how assessment evidence is marked, stored, and retained, since that evidence describes weaknesses.]`

---

## 4. Assessment Methods and Determination Standard

*Traces to `RK-1.5.1`.*

`[This section states the examine, interview, and test methods and when each is required. It names SP 800-53A as the source of procedures for catalog controls, and requires local procedures only for tailored and overlay controls. It sets the sampling rule for populations such as accounts, hosts, changes, and incidents, and how sample size scales with population and risk. It defines the determination for each control: satisfied, or other than satisfied with the specific weakness found. It states that a control claimed in partial slices is determined only once every slice is assessed. Finally, it names the evidence repository the assessor draws from, under Compliance Evidence Collection and Retention (CO-1.3), and how far back evidence may date.]`

---

## 5. Protect Pillar Assessment Scope

> Each focus area section below lists the capabilities in scope, the procedures that need emphasis, and the evidence sources the assessor draws on. The matrix in the appendix carries the control-by-control detail. Delete any capability the SADD tailored out, and say so in Section 1.

### 5.1 Identity

*Assesses `ID-1` through `ID-5`.*

`[This section tests authenticator enforcement on every access path the SADD names, including privileged, remote, and non-person paths, rather than reading the configuration alone. It tests privileged elevation and break-glass use, and samples account creation, review, and removal records against the AMP. It examines AMP Compliance Verification (ID-5.2) results as evidence, and validates a sample of them directly.]`

### 5.2 Device and Infrastructure

*Assesses `DI-1` through `DI-7`.*

`[This section reconciles the asset inventory against discovered assets, and samples configurations against the baselines the CMP adopts. It tests endpoint protection and execution control on a sample of each device class. It checks patch timeliness against the VPMP's windows. For OT and legacy devices it examines the compensating controls and tests them without disturbing operation, in the windows Section 3 allows.]`

### 5.3 Network and Environment

*Assesses `NE-1` through `NE-3`.*

`[This section tests segmentation from inside each zone rather than reading rule sets alone. It compares firewall rules against the Ports, Protocols, and Services Matrix (NE-2.12). It tests each remote access path, and examines the transfer procedures and rule sets of any cross domain solution or unidirectional gateway. Where the system has a command link, it covers the link's protection as the SADD designs it.]`

### 5.4 Application

*Assesses `AP-1` through `AP-6`.*

`[This section examines the pipeline's security gates in its configuration and run history, and tests that a gate stops a known-bad build. It does not rescan every build. It examines penetration testing results (AP-3.5) and decides whether to accept them or retest. It examines open findings under STIG Risk Tracking (AP-5.2) against the program's remediation timelines.]`

### 5.5 Artificial Intelligence

*Assesses `AI-1` through `AI-10`.*

`[This section examines each fielded use case's AI Cyber T&E Plan and Report, including the red team result (AI-5.7) and the operational re-test addenda (AI-9.9). It reruns a test only where a result looks unsupported by its evidence. It tests model serving controls, such as input and output guardrails and tool authorization, against the deployed configuration. It examines the continuous training gates, which stop a retrained model from fielding without validation.]`

### 5.6 Data

*Assesses `DA-1` through `DA-3`.*

`[This section samples labels and handling against the DMP's classification scheme. It tests encryption in transit with protocol scans, and checks encryption at rest in the configuration of each data store. It examines key management against the KMP, including separation of key custody roles and the recovery procedure. It tests certificate revocation by publishing one revocation and checking it propagates.]`

---

## 6. Operate Pillar Assessment Scope

### 6.1 Detection

*Assesses `DE-1` through `DE-3`.*

`[This section reconciles the log sources reaching the SIEM against the asset inventory, and names any source missing. It examines Adversary Emulation and Detection Validation (DE-1.2) results, and runs a sample of detections against known activity, deconflicted per Section 3. It checks retention, log integrity protection, and time synchronization against their stated values.]`

### 6.2 Response

*Assesses `RS-1` through `RS-4`.*

`[This section examines the IRP's latest test or exercise record (RS-1.3) and the findings it produced. It samples incident records for detection-to-containment timelines and required reporting, against the IRP. Where the cycle allows, the assessor observes a tabletop exercise rather than reading its record afterward.]`

### 6.3 Recovery

*Assesses `RC-1` through `RC-4`.*

`[This section reconciles backup coverage against the asset inventory. It examines Backup Recovery Testing (RC-3.2) results, or observes a restore, and checks each against its recovery objectives (RC-3.1). It examines the alternate site and telecommunications arrangements, and the CP's latest test record.]`

---

## 7. Manage Pillar Assessment Scope

> Most Manage controls are assessed by examining documents and interviewing the people who carry them out. The question is whether the program does what its documents say, so interviews include the people who perform each process, not only those who own it.

### 7.1 Governance

*Assesses `GV-1` through `GV-5`.*

`[This section examines the policy set, roles, and appointment letters, and samples training and rules of behavior records. It examines the supply chain and AI/ML governance records. It checks a sample of the SSP's implementation statements against the system as built, since an inaccurate SSP is itself a finding.]`

### 7.2 Risk

*Assesses `RK-1` through `RK-3`.*

`[This section samples risk acceptances and checks each was made at the authority the tolerance tiers require. It samples POA&M items for realistic milestones and timely updates. It confirms the business impact analysis matches the recovery objectives the CP uses.]`

### 7.3 Compliance

*Assesses `CO-1` through `CO-4`.*

`[This section checks that monitoring ran at the ConMon's approved frequencies, and that status went to the named recipients on cadence. It examines the evidence repository's completeness and retention. It examines the internal audit record and the privacy program, including each PIA's currency.]`

---

## 8. Cross-Cutting Disciplines

### 8.1 Automate

`[This section names the automated checks whose results the assessor accepts as evidence. Examples are Automated Technical Control Compliance Monitoring (CO-1.2) and the pipeline gates in Section 5.4. For each, it states the period the results must cover. It also tests the automation itself, by confirming that a known-bad case is caught and reported. A check that cannot be shown to fail on a real defect is not evidence that the defect is absent.]`

### 8.2 Visualize

`[This section treats dashboards, such as the Compliance Posture Dashboard (CO-1.3.4), as evidence of reporting and not of control effectiveness. The assessor captures dated snapshots, and reconciles a sample of each dashboard's figures against the source records behind them.]`

---

## 9. Schedule and Deliverables

*Traces to `RK-1.5.1`.*

`[This section sets the dates for kickoff, the evidence request, fieldwork for each focus area, the out-brief, and delivery of the SAR. It sets how the program raises a factual dispute with a draft finding, and the deadline for doing so. It asks the SAR to cite, for each finding, the control, the SADD outcome ID it traces to, and the evidence behind it. That lets each finding go straight to the RAR, the POA&M, and the Security Implementation Plan issue that builds the fix.]`

| Milestone | Date | Owner |
|---|---|---|
| Plan approved by the AO | `[date]` | `[AO]` |
| Kickoff and evidence request | `[date]` | `[lead assessor]` |
| Fieldwork, Protect pillar | `[dates]` | `[assessors]` |
| Fieldwork, Operate pillar | `[dates]` | `[assessors]` |
| Fieldwork, Manage pillar | `[dates]` | `[assessors]` |
| Out-brief | `[date]` | `[lead assessor]` |
| SAR delivered | `[date]` | `[lead assessor]` |

---

## Appendix: Assessment Data

> The items below are drawn from the SCTM and the evidence repository for this cycle. Maintain each as data and reference it from here rather than transcribing it into the sections above.

**Control-to-Procedure Assignment Matrix** *(`RK-1.5.1`)*: `[one row per control and enhancement in this cycle, laid out as in the table below]`

Generate the matrix from the SCTM version the scope reviewers saw rather than typing it, and name that version in Document Control. A control that several outcomes claim takes one row listing each owning focus area. Each focus area section states how many controls it assesses, and that count must match the matrix.

| Control | Focus Area | SADD Outcome(s) | Methods | Procedure Source | Environment | Assessor |
|---|---|---|---|---|---|---|
| `[e.g., IA-2(1)]` | `[Identity]` | `[ID-2.x]` | `[Examine, Test]` | `[SP 800-53A / local procedure ID]` | `[production]` | `[name]` |

**Local Assessment Procedures** *(`RK-1.5.1`)*: `[the procedures written for tailored and overlay controls, each with its objective, steps, and the evidence that satisfies it]`

**Sample Sets** *(`RK-1.5.1`)*: `[each population sampled, its size, the sample drawn, and how it was drawn]`

**Evidence Request List** *(`RK-1.5.1`)*: `[the artifacts requested from each focus area point of contact, with their due dates]`

---

## Approval

> Per Security Assessment Plan Review and Approval (`RK-1.5.2`). Approval must come before fieldwork, since approval after it does not meet the control.

**Reviewed By:** `[the ISSM and the PMO ISSE]`

**Approved By:** `[name and role of the AO or designated representative]`

**Approval Date:** `[date, which must precede the first fieldwork date in Section 9]`

---

## Periodic Review and Revision

> Per Security Assessment Plan Periodic Review and Revision (`RK-1.5.3`).

**Review Cadence:** `[the cadence the approval fixed, normally once for each assessment cycle]`

**Revision Triggers (event-driven, not calendar-driven):**
- The AO retailors the control set, which arrives through a new SCTM version
- A material change to the system or its boundary
- A previous cycle's procedure could not reach a determination, which the previous SAR shows
- A change to an accepted external result, such as a provider's reauthorization
