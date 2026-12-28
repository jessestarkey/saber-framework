# Continuous Monitoring Plan (ConMon) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Continuous Monitoring Plan under the SABER (`CO-2.1`, in [13-saber-compliance.md](../framework/13-saber-compliance.md)). The ConMon is the Compliance focus area's governing plan. It fixes what the program monitors, how often each control is monitored and assessed, and who hears the result. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **How it is organized.** Four activities route into the ConMon. The authoring activity (`CO-2.1.1`) names four things the plan must state: metrics, frequencies, status reporting, and procedures. Each becomes a section here. Section 5 holds the trend analysis that the revision activity (`CO-2.1.3`) runs, and the approval activity (`CO-2.1.2`) is the Approval block. Section 4 also holds the authorization submission procedure that ATO Package Submission (`GV-5.7.1`) documents here. The metric and frequency tables list rows by focus area, in the framework's reading order, so each row traces to the outcome that produces it.
>
> **How this document relates to others:**
> - **The Compliance Program Plan.** It turns this plan's frequencies into a dated assessment calendar. It also holds assessor selection and the security control assessment's scope (`CO-2.2`, `CO-2.3`). This plan sets the frequencies, and that plan schedules against them.
> - **The Security Assessment Plan.** Each assessment cycle covers the controls this plan's cadence places in it (`RK-1.5`).
> - **Automated Technical Control Compliance Monitoring.** It builds its check schedules from Section 2 without interpretation (`CO-1.2`), so write each frequency precisely.
> - **Ongoing Authorization.** It consumes the monitoring results this plan directs, and its periodic status reporting draws on Section 3 (`GV-5.10`).
> - **The POA&M.** A monitoring finding that cannot be fixed within its window becomes a POA&M item (`RK-1.8`), rather than a record kept here.
> - **The Security Implementation Plan.** It selects the tools that collect each metric. This plan states the metric, its frequency, and its threshold.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `CA-1 (partial)`, `CA-7 (partial)`, `CA-7(3) (partial)`, and `PM-31 (partial)` (`CO-2.1`). `CA-1` is claimed for the family's procedures dimension. It follows the plan-type pattern that pairs `AC-1` with the AMP and `CP-1` with the CP. `CA-7` and `PM-31` are claimed for the strategy, metrics, and frequencies, with `PM-31` adding program-level status reporting. `CA-7(3)` is claimed for trend analysis over the monitoring results as a whole. The outcomes this plan directs perform the monitoring itself, so every claim stays partial.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| ConMon Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Compliance focus area ISSE / PMO ISSE, with the owners of the monitoring tools]` |
| Approved By | `[the AO, per CO-2.1.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose outcomes this plan monitors, where the program maintains a SADD]` |
| Source SCTM Version | `[the SCTM version whose control set the frequencies cover]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> This is a One-Time issuance (`CO-2.1.1`) that Periodic Review and Revision (`CO-2.1.3`) keeps current. Revise it against what the monitoring actually produced, as Section 5 and Periodic Review and Revision describe.

---

## Purpose and Scope

`[One paragraph: this ConMon sets [program name]'s continuous monitoring strategy across the whole authorization boundary, including any OT, AI/ML, and isolated enclaves. It names the metrics the program monitors, how often each is monitored, and how often each control family's effectiveness is assessed. It also names who receives security status and how often, and the procedures the monitoring and assessment functions follow. Every dependent outcome schedules against the frequencies the AO approves here.]`

---

## 1. Monitoring Strategy and Metrics

*Traces to `CO-2.1.1`.*

`[This section states what the program monitors and why. It names each metric, the outcome that produces it, and the decision that changes when it moves. A metric no decision depends on is dropped, however easy it is to collect. Each metric carries a threshold that triggers action and a named owner who acts on it. The section covers every enclave in the boundary, so a control-system or isolated enclave does not set its own metrics.]`

| Focus Area | Metric | Producing Outcome | Threshold That Triggers Action | Owner |
|---|---|---|---|---|
| `[e.g., Device and Infrastructure]` | `[e.g., critical patches past their window]` | `[e.g., DI-4.8]` | `[e.g., any critical patch past its window]` | `[team]` |

---

## 2. Monitoring and Assessment Frequencies

*Traces to `CO-2.1.1`.*

`[This section fixes how often each metric is collected and how often each control family's effectiveness is assessed. It tiers frequencies by how quickly a control decays and what its failure would cost, rather than spreading families evenly across the year. It writes each frequency as a number with a unit. Then Automated Technical Control Compliance Monitoring and Control Assessment Scheduling can schedule from it without interpretation. Any cadence the program cannot resource is raised before approval. An agreed quarterly check is a decision, while a monthly one performed twice a year is a finding.]`

| Control Family | Assessment Frequency | Basis for the Tier |
|---|---|---|
| `[e.g., AC]` | `[e.g., quarterly for privileged accounts, annual otherwise]` | `[e.g., privileged access decays quickly and its failure is severe]` |

---

## 3. Security Status Reporting

*Traces to `CO-2.1.1`.*

`[This section names who receives security status, such as the AO, the ISSM, the system owner, and the CSSP, and the cadence and content each receives. It states which thresholds from Section 1 are reported at once rather than at the next scheduled report. It states how program-level status feeds Periodic Authorization Status Reporting (GV-5.10.3), so the AO receives one consistent picture rather than one report from each tool.]`

| Recipient | Cadence | Content | Out-of-Cycle Trigger |
|---|---|---|---|
| `[e.g., AO]` | `[e.g., monthly]` | `[e.g., metric status against thresholds, open POA&M items, accepted risks]` | `[e.g., any threshold breach on a high-impact information type]` |

---

## 4. Monitoring and Assessment Procedures

*Traces to `CO-2.1.1`, `GV-5.7.1`.*

`[This section states the procedures the monitoring and assessment functions run under. It names who operates each monitor and who reviews its output. It states how a failed check becomes a tracked finding, and when a finding that cannot be fixed in its window becomes a POA&M item. It states where results are kept as evidence, under Compliance Evidence Collection and Retention (CO-1.3). It also states how monitoring results feed each assessment cycle's Security Assessment Plan, so the assessor does not repeat a check the monitor already performs. Finally, it states how the authorization package is submitted, how the AO's adjudication is received, and how any conditions the decision attaches are tracked to closure (`GV-5.7.1`).]`

---

## 5. Trend Analysis and Cadence Adjustment

*Traces to `CO-2.1.3`.*

`[This section states how the program analyzes its monitoring results as a whole, how often, and who does it. It looks for a frequency, metric, or activity type that produces findings nobody acts on, and for findings the program learned by other means. Those other means include audits, incidents, and vendor notices, and each points to a missing metric or activity type. The analysis relaxes a frequency as readily as it tightens one, since several clean cycles justify a longer interval. Each proposed change goes to the AO for re-approval under Periodic Review and Revision.]`

---

## Appendix: Live Records

> The item below is a dated record that a person consults for current status, not policy prose. Maintain it as living data and reference it from here.

**Monitoring Trend Analysis Record** *(`CO-2.1.3`)*: `[each analysis cycle's date, the results reviewed, the frequency, metric, or activity changes proposed, and the AO's decision on each]`

---

## Approval

> Per ConMon Review and Approval (`CO-2.1.2`). AO approval makes each frequency binding, and it fixes the cadence every dependent outcome schedules against.

**Reviewed By:** `[the ISSM and the system owner]`

**Approved By:** `[name and role of the AO]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per ConMon Periodic Review and Revision (`CO-2.1.3`).

**Review Cadence:** `[the cadence the approval fixed, annual as a floor]`

**Revision Triggers (event-driven, not calendar-driven):**
- Trend analysis shows a frequency, metric, or activity type producing findings nobody acts on
- A finding learned from an audit, an incident, or a vendor notice shows a missing metric or activity type
- The AO retailors the control set, which arrives through a new SCTM version
- A material change to the system or its boundary
