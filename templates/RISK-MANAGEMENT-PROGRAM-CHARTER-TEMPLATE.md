# Risk Management Program Charter — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Risk Management Program Charter under the SABER (`RK-1` through `RK-3`, in [12-saber-risk.md](../framework/12-saber-risk.md)). Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **On the name.** The SABER framework's own inventory proposed calling this document the "Risk Management Framework", but that name collides directly with NIST's own well-known Risk Management Framework (RMF). The RMF is the seven-step Categorize/Select/Implement/Assess/Authorize/Monitor process that this entire SABER framework exists to feed. A SABER-native document sharing that name would confuse the two at exactly the moment an assessor or AO needs them kept apart. Instead, "Risk Management Program Charter" follows the naming shape the Governance Program Charter and Compliance Program Plan already use. Essentially, this document is a program-level artifact that *supports* the program's execution of the real RMF, not a restatement of it.
>
> **Why this document is architecturally like the Governance Program Charter and the AI/ML Governance Charter, not the AMP/CMP/IRP/CP/SCRM.** No outcome under `RK-1`, `RK-2`, or `RK-3` claims a control whose own subject is a named plan, the way `GV-3.5` claims `SR-2` for the SCRM. Every control citation touching this compendium's content is marked partial and split across multiple sibling outcomes, often across focus areas. The Risk focus area file never uses the terms "Risk Management Framework," "Risk Management Program Charter," or "compendium" at all. Thus, this is a **proposed compendium**, namely a document-management bundle for the audience that reads risk-management policy material, not a control-grounded plan.
>
> 17 activities across three capabilities (`RK-1: Risk Assessment and Treatment`, `RK-2: Threat Intelligence`, `RK-3: Enterprise Risk Prioritization`) route into this compendium. This template groups the content-producing activities into **6 thematic sections**. Four items are reference tables or live registers that a person or system consults rather than narrative policy. These are pulled into an **appendix**, the same split the Governance Program Charter and AI/ML Governance Charter templates use.
>
> **How this document relates to others:**
> - **NIST's Risk Management Framework (RMF).** This document states the program's own risk methodology, appetite, threat intelligence function, and prioritization model. That is the machinery a program builds to execute Categorize/Select/Implement/Assess/Authorize/Monitor well, rather than a restatement of the RMF's own steps.
> - **The Risk Register, the Security Assessment Plan, the SAR, the RAR, and the POA&M.** These five are RMF-named package artifacts that an assessor expects to see by that specific name, so merging any of them into this charter would break assessor expectations. This document states the methodology and criteria those artifacts are built and scored against, but it does not replace any of them.
> - **The BIA's per-process results.** The methodology and impact ratings are this document's content. The actual per-system determinations come from applying that methodology to the program's real estate, and they live in the shared asset register the Recovery and Response focus areas also read from. See the appendix pointer for where to find them.
> - **The Security Implementation Plan.** It selects the GRC platform or risk-register tool that implements this document, and it is the record of that selection. This document states each determination, such as the scoring model, the tolerance bands, and the ranking function's inputs, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Risk focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** none as a whole, since each section below carries its own independent citation. Section 1 cites `PM-9` partial, and Section 2 cites `PM-28`/`PM-9` partial. Section 3 cites `PM-16` partial, and Section 4 cites `RA-3(3)` full and `PM-15` partial. Section 5 cites `PM-4` partial, and Section 6 cites `PM-11` partial.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Risk focus area ISSE / PMO ISSE, with the threat intelligence analyst function and the mission owners the BIA and acceptance-authority tiering draw on]` |
| Approved By | `[the accountable authority for each section, as listed under Approval below, since no single outcome confers approval authority over the whole compendium]` |
| Source SADD Version | `[the SADD version whose Risk focus area outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the control-grounded plans in this template set, no single "periodic review" activity governs this whole document. Instead, each section revises on its own governing activity's cadence and event triggers. See Periodic Review and Revision, below, for the aggregated list.

---

## Purpose and Scope

`[One paragraph: this Risk Management Program Charter consolidates content produced across the Risk focus area into a single reference document for [program name]'s risk-management stakeholders. It covers the risk assessment methodology, the risk appetite and tolerance statement with its acceptance-authority tiering, and the threat intelligence program's charter and analyst function. It also covers the threat landscape monitoring and reporting approach, the enterprise remediation ranking model, and the business impact analysis methodology.]`

---

## 1. Risk Assessment Methodology

*Traces to `RK-1.1.1`, `RK-1.1.2`, `RK-1.1.3`.*

`[This section names the scoring model the program actually uses, whether qualitative, quantitative, or hybrid. The model is chosen for what the program can really do rather than what looks rigorous. The section fixes the likelihood and impact scales, how they combine into a rating, and the evidence a scorer must hold before assigning one. The top band must be genuinely reachable, so the scale doesn't get quietly ignored. It gives worked examples applying the methodology to real findings from this program's own estate, including at least one that was scored wrong on the first pass. It also states which roles are trained on those examples before they score risk. Finally, it sets the cadence for recalibrating the methodology and the conditions that trigger an off-cycle recalibration. These include ratings clustering at one end, a scored decision getting overturned, or a shift in mission, categorization, or threat picture. After any scale change, the existing population is re-scored so two vintages of rating never coexist.]`

---

## 2. Risk Appetite, Tolerance, and Acceptance-Authority Tiering

*Traces to `RK-1.2.1`, `RK-1.2.2`, `RK-1.2.3`.*

`[This section states three lines for each mission-criticality and data-sensitivity tier, namely the residual risk the program carries without further action, the band that requires treatment, and the band it never carries. It also states the priorities and trade-offs behind those lines. The lines are expressed in the risk methodology's own scoring units rather than a separate scale, and they are broken out by tier rather than collapsed into one organization-wide band. The section explains the reasoning behind mapping each tolerance band to the authority entitled to decide a risk landing in it, while the actual role-to-band table is kept in an appendix. Only the AO accepts residual risk, and lower tiers disposition findings within limits the AO approves in writing. This includes why that entitlement is bound to a role rather than a named person, and what happens when the entitled role is unavailable. It sets the cadence for revisiting the statement and the conditions that force an earlier revision, such as a mission, categorization, or threat change. Another trigger is an acceptance record showing a band is routinely exceeded and accepted anyway, which means the tolerance has already shifted whether or not the document says so.]`

---

## 3. Threat Intelligence Program Charter

*Traces to `RK-2.1.1`, `RK-2.1.2`, `RK-2.1.3`.*

`[This section charters the threat intelligence function. It first states the intelligence requirements the program needs answered, then names the commercial, government, open-source, and community feeds selected to answer each one. It also sets the review point at which a feed that isn't producing gets dropped. It defines the analyst function by position rather than by name, stating who is accountable for producing threat assessments and what skills and access the role requires. Additionally, it states whether the role is staffed internally, drawn from a parent organization, or bought as a service. The function is sized honestly rather than chartered for staff that won't exist. Finally, it states the maturity model the function is assessed against and the cadence for that assessment. The assessment covers requirements coverage, source utility, analyst throughput, and whether the output has actually changed a decision, with shortfalls logged as improvement items.]`

---

## 4. Threat Landscape Monitoring and Reporting

*Traces to `RK-2.2.1`, `RK-2.2.2`, `RK-2.2.3`.*

`[This section states the relevance criteria for deciding which threat actors and campaigns are worth tracking for this program's mission, sector, and technology estate. For each one, it records what it targets, how it gains and keeps access, and what the program would expect to observe if it were present. The list stays short enough that an analyst can say what every entry means for this specific program. Attribution isn't the point, since the tradecraft and targeting are usable on their own. The section also states the approach for watching newly observed techniques. Each one is mapped against the controls and detections the program has actually built, and any technique that would currently succeed is recorded as a finding rather than reading material. A common technique taxonomy lets new activity be compared against prior coverage. Finally, the section sets the reporting cadence, audience, and structure for the periodic threat landscape report. Each report covers what changed since the last one, which controls the change bears on, and what's recommended. It is written against decisions rather than as a chronology of other organizations' incidents. The tracked register itself and the completed reports are held in the appendix.]`

---

## 5. Enterprise Remediation Ranking Model

*Traces to `RK-3.1.1`, `RK-3.1.2`, `RK-3.1.3`.*

`[This section defines the function that orders remediation work across the program. A vulnerability starts from the remediation tier the VPMP assigned it, and the model does not weigh its exposure or Known Exploited Vulnerabilities status again. Every other finding starts from its risk-methodology score and tolerance band. Both are then ordered by the mission criticality the BIA assigned to the affected process and the effort the fix requires, plus a rule for breaking ties. Effort is included specifically because leaving it out produces a queue that gets quietly worked from the bottom. The section describes the recurring cross-team forum where the ranked backlog is actually worked and capacity is allocated against the model's order. Every deviation is recorded with its reason and the authority who approved it, since an unrecorded deviation means the model has already been replaced without anyone saying so. Finally, the section sets the cadence for recalibrating the model's weights against what the program actually worked. An earlier recalibration is triggered when the deviation record shows the model and practice consistently disagreeing in the same direction. After any change, the existing backlog is re-ranked, not just new findings.]`

---

## 6. Business Impact Analysis Methodology and Impact Ratings

*Traces to `RK-3.2.1`, `RK-3.2.3`.*

`[This section defines how business impact is measured. It sets the consequence categories a process is scored against and the time horizons over which loss is assessed, such as what is lost after an hour, a day, or a week, rather than loss in general. It also sets how a scored process gets its two ratings. Its recovery tier comes from the first horizon at which an outage becomes intolerable, and its mission criticality is the worse of that outage and what a wrong or compromised output would affect. Processes are scored against mission consequence rather than cost alone, and mission criticality uses the scale of the IRP's Business Impact Classifications rather than a competing one. The section states the review cadence and the triggers that force an off-cycle re-run of the methodology for the affected process, such as a mission taking on or retiring a function. The per-process results from executing this methodology are tracked in a shared asset register referenced from the appendix, not restated here.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations, just like the six sections above. However, each is a reference table or a continuously maintained register that a person or system consults for current status, not policy prose. Maintain each as living data and reference it from here instead of transcribing it into the narrative.

**Tolerance-to-Acceptance-Authority Tier Table** *(`RK-1.2.2`)*: `[the actual table mapping each tolerance band to the specific role authorized to decide a risk landing in it, with acceptance of residual risk reserved to the AO, the written limits within which lower tiers disposition findings, and what happens when that role is unavailable]`

**Threat Actor/Campaign Tracking Register** *(`RK-2.2.1`)*: `[the continuously maintained list of tracked threat actors and campaigns, recording what each targets, how it operates, and what the program would expect to observe if it were active]`

**Threat Landscape Assessment Reports, completed instances** *(`RK-2.2.3`)*: `[the actual completed periodic threat landscape reports produced by applying Section 4's reporting methodology]`

> **Note:** the BIA's per-process execution results (`RK-3.2.2`) are not tracked here. They live in the shared asset register that Section 6's methodology is applied against. The Recovery focus area's Recovery Objective Definition (RTO/RPO) and Contingency Plan (CP) read from that register, as do the Response focus area's Business Impact Classifications. This document carries the methodology and tiering approach, not the per-system determinations.

---

## Approval

> Unlike the control-grounded plans in this template set, no single activity confers approval authority over this whole compendium. Instead, each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Risk Assessment Methodology | `[the ISSM]` |
| 2. Risk Appetite, Tolerance, and Acceptance-Authority Tiering | `[the AO, as the top rung of the acceptance-authority ladder]` |
| 3. Threat Intelligence Program Charter | `[the ISSM]` |
| 4. Threat Landscape Monitoring and Reporting | `[the ISSM, reported to the Steering Committee]` |
| 5. Enterprise Remediation Ranking Model | `[the ISSM, with the cross-team prioritization forum's participation]` |
| 6. Business Impact Analysis Methodology and Impact Ratings | `[the ISSM, coordinated with the Recovery and Response focus area owners who read this tiering]` |

**Circulated To:** `[the risk owners and approval workflows the appetite/tolerance statement binds, the threat intelligence analyst function, the cross-team remediation prioritization forum, and the Recovery and Response focus area owners who read the BIA's recovery tiers and mission criticality ratings]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> No single cadence governs this whole document. Each section revises on its own governing activity's triggers, aggregated here:

- **Risk Assessment Methodology:** the program's defined cadence, plus event triggers such as ratings clustering at one end of the scale, a scored decision overturned on appeal, or a shift in mission, categorization, or threat picture (`RK-1.1`)
- **Risk Appetite, Tolerance, and Acceptance-Authority Tiering:** the program's defined cadence, plus a mission/categorization/threat change or an acceptance record showing a band is routinely exceeded (`RK-1.2`)
- **Threat Intelligence Program Charter:** annual maturity reassessment, and the charter itself is revised as feeds and the analyst function change (`RK-2.1`)
- **Threat Landscape Monitoring and Reporting:** continuous tracking, with quarterly reporting at minimum (`RK-2.2`)
- **Enterprise Remediation Ranking Model:** semi-annual recalibration at minimum, plus whenever the risk methodology's scales or the tolerance bands change (`RK-3.1`)
- **Business Impact Analysis Methodology and Impact Ratings:** the program's defined cadence, plus event-driven re-runs when a mission takes on or retires a function (`RK-3.2`)
- **Any section:** a product substitution recorded in the Security Implementation Plan, for any product the section names
