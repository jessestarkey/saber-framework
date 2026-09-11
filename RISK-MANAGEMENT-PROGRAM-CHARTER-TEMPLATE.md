# Risk Management Program Charter — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Risk Management Program Charter per the SABER framework (`saber-framework` repo, `RK-1` through `RK-3`). Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **On the name.** The SABER framework's own inventory originally proposed calling this document the "Risk Management Framework" — but that collides directly with NIST's own well-known Risk Management Framework (RMF), the seven-step Categorize/Select/Implement/Assess/Authorize/Monitor process this entire SABER framework exists to feed into. A SABER-native document sharing that name would confuse the two at exactly the moment an assessor or AO needs them kept apart. "Risk Management Program Charter" follows the naming shape the Governance Program Charter and Compliance Program Plan already use, and this document is a program-level artifact that *supports* the program's execution of the real RMF — it is not a restatement of it.
>
> **Why this document is architecturally like the Governance Program Charter and the AI/ML Governance Charter, not the AMP/CMP/IRP/CP/SCRM.** No outcome under `RK-1`, `RK-2`, or `RK-3` claims a control whose own subject is a named plan the way `GV-3.5` claims `SR-2` for the SCRM. Every control citation touching this compendium's content is marked partial and split across multiple sibling outcomes, often across domains. A full-text search of the Risk domain file for "Risk Management Framework," "Risk Management Program Charter," and "compendium" returns zero matches. This is a **proposed compendium**: a document-management bundling for the audience that reads risk-management policy material, not a control-grounded plan.
>
> 18 activities across three capabilities (`RK-1: Risk Assessment and Treatment`, `RK-2: Threat Intelligence`, `RK-3: Enterprise Risk Prioritization`) route into this compendium. This template groups the content-producing activities into **6 thematic sections**. Four items are reference tables or live registers a person or system consults rather than narrative policy — pulled into an **appendix**, the same split the Governance Program Charter and AI/ML Governance Charter templates use.
>
> **What this document is, and is not:**
> - **Not NIST's Risk Management Framework (RMF) itself.** This document states the program's own risk methodology, appetite, threat intelligence function, and prioritization model — the machinery a program builds to execute Categorize/Select/Implement/Assess/Authorize/Monitor well. It is not a restatement of the RMF's own steps.
> - **Not the Risk Register, the Security Assessment Plan, the SAR, the RAR, or the POA&M.** These five are RMF/JSIG-named package artifacts an assessor expects to see by that specific name — merging any of them into this charter would break assessor expectations. This document states the methodology and criteria those artifacts are built and scored against; it does not replace any of them.
> - **Not the BIA's per-process execution results.** The methodology and criticality tiers are this document's content; the actual per-system determinations, produced by applying that methodology to the program's real estate, live in the shared asset register the Recovery and Response domains also read from — see the appendix pointer.
> - **Not the Security Implementation Plan.** This document states the determination itself — the scoring model, the tolerance bands, the ranking function's inputs — not the specific GRC platform or risk-register tool that implements it.
> - **Not the SSP.** The SSP's Risk domain outcome narratives point here for specifics rather than restating them.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** none as a whole — see each section below for its own independent citation: Section 1 (`PM-9` partial), Section 2 (`PM-28`/`PM-9` partial), Section 3 (`PM-16` partial), Section 4 (`RA-3(3)` full, `PM-15` partial), Section 5 (`PM-4` partial), Section 6 (`PM-11` partial).

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| Charter Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Risk domain ISSE / PMO ISSE, with the threat intelligence analyst function and the mission owners the BIA and acceptance-authority tiering draw on]` |
| Approved By | `[the accountable authority for each section — see Approval, below, since no single outcome confers approval authority over the whole compendium]` |
| Source SADD Version | `[the SADD version whose Risk domain outcomes this document operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Unlike the control-grounded plans in this template set, there is no single "periodic review" activity governing this whole document — each section revises on its own governing activity's cadence and event triggers. See Periodic Review and Revision, below, for the aggregated list.

---

## Purpose and Scope

`[One paragraph: this Risk Management Program Charter consolidates the risk assessment methodology, the risk appetite/tolerance statement and acceptance-authority tiering, the threat intelligence program's charter and analyst function, the threat landscape monitoring and reporting approach, the enterprise remediation ranking model, and the business impact analysis methodology produced across the Risk domain into a single reference document for [program name]'s risk-management stakeholders.]`

---

## 1. Risk Assessment Methodology

*Traces to `RK-1.1.1`, `RK-1.1.2`, `RK-1.1.3`.*

`[This section names the scoring model the program actually uses — qualitative, quantitative, or hybrid, chosen for what the program can really do rather than what looks rigorous — and fixes the likelihood and impact scales, how they combine into a rating, and the evidence a scorer must hold before assigning one, with the top band genuinely reachable so the scale doesn't get quietly ignored. It gives worked examples applying the methodology to real findings from this program's own estate, including at least one that was scored wrong on the first pass, and states which roles are trained on those examples before they score risk. It sets the cadence for recalibrating the methodology and the conditions that trigger it off-cycle — ratings clustering at one end, a scored decision getting overturned, or a shift in mission, categorization, or threat picture — and requires re-scoring the existing population after any scale change so two vintages of rating never coexist.]`

---

## 2. Risk Appetite, Tolerance, and Acceptance-Authority Tiering

*Traces to `RK-1.2.1`, `RK-1.2.2`, `RK-1.2.3`.*

`[This section states, for each mission-criticality and data-sensitivity tier, the residual risk the program carries without further action, the band that requires treatment, and the band it never carries, along with the priorities and trade-offs behind those lines — expressed in the risk methodology's own scoring units, not a separate scale, and broken out by tier rather than collapsed into one organization-wide band. It explains the reasoning behind mapping each tolerance band to the authority entitled to accept a risk landing in it (the actual role-to-band table is kept in an appendix), including why that entitlement is bound to a role rather than a named person and what happens when the entitled role is unavailable. It sets the cadence for revisiting the statement and the conditions that force an earlier revision — a mission, categorization, or threat change, or an acceptance record showing a band is routinely exceeded and accepted anyway, which means the tolerance has already shifted whether or not the document says so.]`

---

## 3. Threat Intelligence Program Charter

*Traces to `RK-2.1.1`, `RK-2.1.2`, `RK-2.1.3`.*

`[This section charters the threat intelligence function by first stating the intelligence requirements the program needs answered, then naming the commercial, government, open-source, and community feeds selected to answer each one, and the review point at which a feed that isn't producing gets dropped. It defines the analyst function by position rather than by name — who is accountable for producing threat assessments, what skills and access the role requires, and whether it is staffed internally, drawn from a parent organization, or bought as a service — sized honestly rather than chartered for staff that won't exist. It states the maturity model the function is assessed against and the cadence for that assessment, covering requirements coverage, source utility, analyst throughput, and whether the output has actually changed a decision, with shortfalls logged as improvement items.]`

---

## 4. Threat Landscape Monitoring and Reporting

*Traces to `RK-2.2.1`, `RK-2.2.2`, `RK-2.2.3`.*

`[This section states the relevance criteria for deciding which threat actors and campaigns are worth tracking for this program's mission, sector, and technology estate — what each targets, how it gains and keeps access, and what the program would expect to observe if it were present — kept short enough that an analyst can say what every entry means for this specific program, since attribution isn't the point and the tradecraft and targeting are usable on their own. It states the approach for watching newly observed techniques: mapping each one against the controls and detections the program has actually built, recording any technique that would currently succeed as a finding rather than reading material, and using a common technique taxonomy so new activity can be compared against prior coverage. It sets the reporting cadence, audience, and structure for the periodic threat landscape report — what changed since the last report, which controls the change bears on, and what's recommended — written against decisions rather than a chronology of other organizations' incidents. The tracked register itself and the completed reports are held in the appendix.]`

---

## 5. Enterprise Remediation Ranking Model

*Traces to `RK-3.1.1`, `RK-3.1.2`, `RK-3.1.3`.*

`[This section defines the function that orders remediation work across the program: the finding's risk-methodology score, its tolerance band, the mission criticality the BIA assigned to the affected process, and the effort the fix requires, plus the rule for breaking ties — effort is included specifically because leaving it out produces a queue that gets quietly worked from the bottom. It describes the recurring cross-team forum where the ranked backlog is actually worked, capacity allocated against the model's order, and every deviation recorded with its reason and the authority who approved it, since an unrecorded deviation means the model has already been replaced without anyone saying so. It sets the cadence for recalibrating the model's weights against what the program actually worked, the trigger for an earlier recalibration when the deviation record shows the model and practice consistently disagreeing in the same direction, and requires re-ranking the existing backlog after any change, not just new findings.]`

---

## 6. Business Impact Analysis Methodology and Criticality Tiering

*Traces to `RK-3.2.1`, `RK-3.2.3`.*

`[This section defines how business impact is measured: the consequence categories a process is scored against, the time horizons over which loss is assessed — what's lost after an hour, a day, a week, not loss in general — and the criticality tiers a scored process can land in, scored against mission consequence rather than cost alone and kept aligned to the same criticality scale other domains in the program already use rather than a competing one. It states the review cadence and the triggers, such as a mission taking on or retiring a function, that force an off-cycle re-run of the methodology for the affected process. The per-process results produced by executing this methodology are tracked in a shared asset register referenced from the appendix, not restated here.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations the same way the six sections above are — but each is a reference table or a continuously-maintained register a person or system consults for current status, not policy prose. Maintain each as living data and reference it from here rather than transcribing it into the narrative.

**Tolerance-to-Acceptance-Authority Tier Table** *(`RK-1.2.2`)* — `[the actual table mapping each tolerance band to the specific role authorized to accept a risk landing in it, and what happens when that role is unavailable]`

**Threat Actor/Campaign Tracking Register** *(`RK-2.2.1`)* — `[the continuously maintained list of tracked threat actors and campaigns — what each targets, how it operates, and what the program would expect to observe if it were active]`

**Threat Landscape Assessment Reports, completed instances** *(`RK-2.2.3`)* — `[the actual completed periodic threat landscape reports produced by applying Section 4's reporting methodology]`

> **Note:** the BIA's per-process execution results (`RK-3.2.2`) are not tracked here. They live in the shared asset register the Recovery domain's Recovery Objective Definition (RTO/RPO) and Contingency Plan (CP), and the Response domain's Business Impact Classifications, all read from — the same register Section 6's methodology is applied against. This document carries the methodology and tiering approach, not the per-system determinations.

---

## Approval

> Unlike the control-grounded plans in this template set, no single activity confers approval authority over this whole compendium. Each section is approved by its own governing authority:

| Section | Approved By |
|---|---|
| 1. Risk Assessment Methodology | `[the ISSM]` |
| 2. Risk Appetite, Tolerance, and Acceptance-Authority Tiering | `[the AO, as the top rung of the acceptance-authority ladder]` |
| 3. Threat Intelligence Program Charter | `[the ISSM]` |
| 4. Threat Landscape Monitoring and Reporting | `[the ISSM, reported to the Steering Committee]` |
| 5. Enterprise Remediation Ranking Model | `[the ISSM, with the cross-team prioritization forum's participation]` |
| 6. Business Impact Analysis Methodology and Criticality Tiering | `[the ISSM, coordinated with the Recovery and Response domain owners who read this tiering]` |

**Circulated To:** `[the risk owners and approval workflows the appetite/tolerance statement binds, the threat intelligence analyst function, the cross-team remediation prioritization forum, and the Recovery and Response domain owners who read the BIA's criticality tiers]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> No single cadence governs this whole document. Each section revises on its own governing activity's triggers, aggregated here:

- **Risk Assessment Methodology:** the program's defined cadence, plus event triggers — ratings clustering at one end of the scale, a scored decision overturned on appeal, or a shift in mission, categorization, or threat picture (`RK-1.1`)
- **Risk Appetite, Tolerance, and Acceptance-Authority Tiering:** the program's defined cadence, plus a mission/categorization/threat change or an acceptance record showing a band is routinely exceeded (`RK-1.2`)
- **Threat Intelligence Program Charter:** annual maturity reassessment; the charter itself is revised as feeds and the analyst function change (`RK-2.1`)
- **Threat Landscape Monitoring and Reporting:** continuous tracking; quarterly reporting, as a floor (`RK-2.2`)
- **Enterprise Remediation Ranking Model:** semi-annual recalibration, as a floor, plus whenever the risk methodology's scales or the tolerance bands change (`RK-3.1`)
- **Business Impact Analysis Methodology and Criticality Tiering:** the program's defined cadence, plus event-driven re-runs when a mission takes on or retires a function (`RK-3.2`)
