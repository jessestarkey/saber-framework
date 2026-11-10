# RK: Risk

Risk analyzes threats and vulnerabilities, processes findings from across the program, and converts them into prioritized, resourced remediation work. It gives the program a defensible basis for deciding which exposures to accept, which to mitigate, and in what order. The domain is organized into three capabilities. First, risk assessment and treatment establishes the methodology, appetite and tolerance, and risk register, along with the assessment and reporting artifacts, namely the security assessment plan, security assessment report, risk assessment report, and plan of action and milestones. Second, threat intelligence adds a strategic, program-level view of the threat landscape that complements the operational intelligence work in the Operate pillar's Detection domain. Third, enterprise risk prioritization ranks remediation across teams and grounds the business impact analysis, so that limited effort goes to the highest-consequence exposures first. Essentially, the domain moves from measuring risk, to understanding the threats behind it, to sequencing the work that reduces it.

## RK-1: Risk Assessment and Treatment

This capability is where the program's risk work becomes analytical and evidentiary rather than declarative. It starts with how risk is measured and how much of it the program will carry. It then runs through the register that holds every open exposure and the authority-tiered route by which one is formally accepted, and it ends with the assessment and reporting artifacts an authorizing official adjudicates against. Horizon scanning for the risk a new technology brings closes the set, so that the first assessment of a new capability does not happen after it is already in production. The risk assessment and treatment flow diagram below traces this work from methodology through the assessment and reporting chain to the register, which branches into acceptance or remediation.

```mermaid
%%| label: fig-risk-assessment-flow
%%| caption: Figure 12-1: Risk Assessment and Treatment Flow
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"assessment and treatment flow"| LB(" ")
        LC(" ") -.->|"standing input or feedback loop"| LD(" ")
    end

    METH["Risk Assessment Methodology<br/>RK-1.1"] --> PLAN["Security Assessment Plan<br/>RK-1.5"]
    PLAN --> SAR["Security Assessment Report (SAR)<br/>RK-1.6"]
    SAR --> RAR["Risk Assessment Report (RAR)<br/>RK-1.7"]
    RAR --> REG["Risk Register and Tracking<br/>RK-1.3"]

    REG --> ACCEPT["Risk Acceptance Process<br/>RK-1.4"]
    REG --> POAM["Plan of Action and<br/>Milestones (POA&M)<br/>RK-1.8"]
    POAM -.-> REG

    APPETITE["Risk Appetite and<br/>Tolerance Definition<br/>RK-1.2"] -.-> ACCEPT
    EMERGING["Emerging Technology<br/>Risk Assessment<br/>RK-1.9"] -.-> REG
```

### RK-1.1: Risk Assessment Methodology

**Description:** Two engineers scoring the same finding differently is not a disagreement about risk, since it shows the absence of a method. Define the scoring model the program will use, whether qualitative, quantitative, or a hybrid. Fix the likelihood and impact scales, how the two combine into a rating, and what evidence a scorer must hold before assigning one. Publish it with worked application guidance, instruct the roles that will apply it, and recalibrate it on a set cadence so the scale keeps discriminating between the risks the program is actually seeing.

**NIST Control Mapping:**

- **PM-9 (partial):** Claimed here by prior reservation. The sibling capability's Security Governance and Steering Committee and Policy Exception Management, and the AI/ML Governance capability's Responsible AI Policy and Principles, each declined the control and named this outcome together with the sibling Risk Appetite and Tolerance Definition as its home. The slice taken here is the method of the risk management strategy. The control's discussion lists acceptable risk assessment methodologies and a process for evaluating risk across the organization among the strategy's contents, which is what the scoring model, its application guidance, and its recalibration produce. Thus, this outcome discharges the develop, implement-consistently, and review-and-update elements for that component. The tolerance component of the same strategy belongs to the sibling Risk Appetite and Tolerance Definition, which is why both claims stay partial and are tracked together. A program that builds one without the other has either a scale with no threshold or a threshold with no scale. The strategy's remaining component, risk mitigation approaches, is not formally claimed by any outcome in this framework. However, it is substantively discharged by the sibling Risk Acceptance Process, the sibling Plan of Action and Milestones (POA&M), and the Enterprise Remediation Ranking Model, which together define the program's mitigate, accept, and prioritization posture even though none cites PM-9 for it. PM-9 has no enhancements in SP 800-53 Rev 5.
- **Declined:** RA-3 is deliberately not claimed even though it is the catalog's risk assessment control. Its conduct-an-assessment element is already held as three disjoint slices by the AI/ML Governance capability's AI/ML Use Case Inventory and by the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation. Its integrate-across-tiers element is held by the sibling Risk Register and Tracking, and its documentation, review, dissemination, and update elements by the sibling Risk Assessment Report (RAR). Defining the method by which an assessment is scored is not conducting one, since this outcome is the shared foundation those claimants rest on rather than a fourth claimant beside them. RA-1 is not reopened either. The family-level policy is issued by Security Governance Structure's Security Policy Framework. The risk-assessment procedure slice covering prioritization and the risk-acceptance path is held by the Device and Infrastructure domain's Vulnerability and Patch Management Plan (VPMP), which recorded the subject split from its own side. PM-28 belongs to the sibling Risk Appetite and Tolerance Definition.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because a single scale is the point. A control-system finding, a model finding, and an enclave finding that cannot be compared against each other cannot compete for the same remediation budget. The framework already depends on that comparability in the Third-Party and Supply Chain Governance capability's Supply Chain Risk Assessment and Dependency Mapping, which states that its results are scored on this outcome's scale rather than on a supply-chain-specific one.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same comparability reasoning, since a finding raised against any of them is scored on this one scale rather than on a class-specific one.

**Security Impact:** High, because every score, threshold, prioritization, and acceptance in the framework is expressed in the units this outcome defines.

#### RK-1.1.1: Risk Assessment Methodology Definition

**Description:** Select the scoring model the program will use, fix the likelihood and impact scales and the matrix or formula that combines them, and document the resulting methodology together with the evidence a scorer must hold before assigning a rating.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the develop element of the outcome's PM-9 (partial) mapping. Choose between qualitative and quantitative honestly rather than aspirationally, since a quantitative model the program cannot feed with loss data produces false precision that is harder to argue with than a coarse qualitative band. A hybrid that scores qualitatively and reports numerically is the worst of both. Define the scales so that the top band is reachable, because a scale on which nothing the program has ever seen would score critical will be quietly ignored.

The units settled here are consumed by name elsewhere in the framework. Specifically, the Third-Party and Supply Chain Governance capability's Supply Chain Risk Assessment and Dependency Mapping and the domain's Enterprise Remediation Ranking Model both read them. Thus, a change to them is a change to those outcomes rather than a local edit.

#### RK-1.1.2: Methodology Application Guidance and Training

**Description:** Write worked examples applying the methodology to real findings from the program's own estate, and instruct the roles that score risk through the Security Awareness and Training Program's role-based curriculum rather than a parallel training program.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the implement-consistently element of the outcome's PM-9 (partial) mapping, which is the element a written methodology alone never satisfies. Worked examples do the work that definitions cannot, since the disagreements that actually arise are about whether a specific compensating control lowers likelihood or impact, and no scale settles that in the abstract. Draw the examples from findings the program has already scored, including at least one that was scored wrongly the first time.

AT-2 and AT-3 are not claimed here, since the Security Awareness and Training Program holds both full. The AI/ML Governance capability's Responsible AI Policy and Principles recorded the same arrangement for its own awareness activity.

It is Level 2 rather than Level 1 because an assessor will not withhold an authorization for want of worked examples, while a register scored inconsistently across three teams is a real and common defect.

#### RK-1.1.3: Methodology Periodic Review and Update

**Description:** Recalibrate the methodology on the cadence its approval fixed, adjusting the scales when the register shows ratings clustering at one end, when a scored decision is overturned on appeal, or when the program's mission, categorization, or threat picture changes.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review-and-update element of the outcome's PM-9 (partial) mapping. The signal to read is the distribution rather than any individual score. A register on which nearly everything is moderate is a register whose scale has stopped discriminating, and that is a methodology defect rather than a property of the program's risk. Rescoring the existing population after a scale change is the step programs skip, which leaves a register holding two vintages of rating that cannot be ranked against each other.

Where the scales move, the sibling Risk Appetite and Tolerance Definition's bands are re-expressed in the new units in the same cycle, since a threshold stated in retired units silently changes meaning.

### RK-1.2: Risk Appetite and Tolerance Definition

**Description:** A program that has not said how much risk it will carry will discover its answer one acceptance at a time. State the appetite and tolerance the program operates under against mission criticality and data sensitivity rather than as one organization-wide number, then bind each tolerance band to the authority entitled to accept a risk that reaches it. This outcome deliberately operationalizes both as one banded artifact rather than two separately tracked documents, even though NIST SP 800-39 treats appetite as a broad, qualitative, organization-wide statement of risk-taking willingness and tolerance as the tier- or category-specific quantified threshold derived from it. Here, the appetite is risk-averse for mission-critical or classified holdings and more risk-tolerant for lower-consequence environments such as development sandboxes, and it is expressed through the tier-specific tolerance bands, while both the bands and the authorities bound to them are distributed to the people who apply them, and both are revised when the mission, categorization, or acceptance record says they no longer describe reality.

**NIST Control Mapping:**

- **PM-28 (partial):** This is the more precise of the two citations, since its elements directly name organizational risk tolerance and the priorities and trade-offs considered for managing risk. They also name the distribution of risk framing results to designated personnel and their review and update at a defined frequency. Those four map onto this outcome's three activities without residue. The claim stays partial because the control's other two identification elements, namely the assumptions and the constraints affecting risk assessments, risk responses, and risk monitoring, are recorded by the sibling Risk Assessment Methodology as part of the scoring model rather than claimed separately there. This follows the treatment Security Governance and Steering Committee applied to PM-29's appointment clause, and the two outcomes are tracked together. PM-28 has no enhancements in SP 800-53 Rev 5.
- **PM-9 (partial):** Claimed by the same prior reservation the sibling Risk Assessment Methodology records, for the tolerance component of the risk management strategy. It is disjoint by component from that outcome's claim on the strategy's method.
- **Declined:** RA-7 is deliberately not claimed here, even though this outcome exists to make the control's language meaningful. The control requires findings to be responded to in accordance with organizational risk tolerance, and it is held as eight disjoint slices by the outcomes that actually respond, including the sibling Risk Acceptance Process. Setting the tolerance is not responding to a finding, and claiming RA-7 here would put a response in the mapping that this outcome never performs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because tolerance is set per mission and data criticality rather than per environment. The bands that matter most are the ones covering the estate a general statement would omit. Examples include a control-system enclave whose availability tolerance is far narrower than the enterprise IT estate's, and an isolated enclave where a routine remediation timeline is not achievable.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since a band derived from mission and data criticality applies to whatever component carries the holding rather than to a subset of the estate.

**Security Impact:** Moderate, since thresholds that were never written down leave each acceptance decided case by case, while the methodology still scores the risk and the acceptance process still sends it to a named authority.

#### RK-1.2.1: Risk Appetite/Tolerance Statement Development

**Description:** Write the appetite and tolerance statement, setting for each mission-criticality and data-sensitivity tier the residual risk the program will carry without further action, the band that requires treatment, and the band never carried, along with the priorities and trade-offs behind each.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the tolerance and trade-off elements of the outcome's PM-28 (partial) mapping and the whole of its PM-9 (partial) slice. Express the bands in the sibling Risk Assessment Methodology's units so that a rating maps to a band without translation. A tolerance stated in words against a scale stated in numbers is a tolerance somebody will have to interpret, and that happens at exactly the moment interpretation is contested.

A single organization-wide band is the failure mode worth naming. It is either too permissive for the mission-critical tier or too restrictive for everything else, and in practice it becomes the second while being waived into the first.

The distribution the control requires is not incidental, because thresholds held inside the security organization are applied only when the security organization happens to be in the room. Therefore, publish the statement where the risk owners and the approval workflows will encounter it.

#### RK-1.2.2: Tolerance-to-Acceptance-Authority Tier Alignment

**Description:** Map each tolerance band to the authority entitled to accept a risk that lands in it, from the ISSO and ISSM through the PMO ISSE to the authorizing official, and record the mapping in the place the program's acceptance and exception workflows will read it from.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This ladder is read by name from four places in the framework, and it is written once here rather than restated in any of them. The first is the sibling Risk Acceptance Process's approval workflow. The second is the sibling capability's Policy Exception Management, which states that its approval tiers align here rather than establishing a competing ladder. The third is the AI/ML Governance Review Board's escalation path, and the fourth is the AI/ML Vendor/Model Risk Assessment's routing of residual vendor risk.

A ladder whose top rung is not the authorizing official will eventually accept, at a level below the AO, a risk the AO would not have accepted, which is the specific failure the tiering exists to prevent. Bind each tier to a role rather than a person so that the ladder survives a reassignment. Also state what happens when the entitled authority is unavailable, because otherwise urgency decides the tier.

#### RK-1.2.3: Periodic Review and Revision

**Description:** Revisit the appetite and tolerance statement on the cadence its approval fixed and whenever the mission, categorization, threat picture, or the program's own acceptance record indicates the bands no longer describe what is actually being carried.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review-and-update element of the outcome's PM-28 (partial) mapping. The acceptance record is the honest input, though it is the one most likely to be ignored. A band that is routinely exceeded and accepted anyway is a tolerance the program has already revised without saying so, and writing that down is more useful than defending the original number.

Where the thresholds move, the outcomes that consume them re-run against the new values rather than waiting for their own cycles. The AI/ML Governance capability's own periodic review already records this arrangement from its side. A revision that tightens a band needs a transition position for the acceptances granted under the old one, since silently reclassifying them turns a compliant population into a backlog overnight.

The threat picture named as a revision trigger has a specific source for the AI/ML population rather than standing as a general appeal to judgment. Namely, the AI/ML Governance capability's Program-Level AI Threat Assessment delivers its ranked findings here on the same event-driven basis. An AI/ML tier's threshold is expressed in these bands rather than in a competing AI-specific tolerance document. The same reasoning keeps the control-system and isolated-enclave tiers in this one artifact instead of documents of their own.

### RK-1.3: Risk Register and Tracking

**Description:** Risk the program has identified but is not holding in one place is risk it tracks several times and reconciles never. Stand up a single register that receives identified risks from every source the program has and carries each with an owner, a score on the program's methodology, a treatment decision, and a status. Review and report on it at a fixed cadence. Integrate it with the POA&M and the SCTM so that a risk, the remediation plan answering it, and the control it bears on are linked records rather than three copies, and give leadership a view of the whole population.

**NIST Control Mapping:**

- **RA-3 (partial):** Claimed for the element requiring risk assessment results and risk management decisions from the organization and mission or business process perspectives to be integrated with system-level risk assessments. A single register receiving findings from every tier and every source performs exactly that, and no other outcome in the framework does. The claim is disjoint by element from the three the framework already holds for the control's conduct-an-assessment element, namely the AI/ML Governance capability's AI/ML Use Case Inventory and the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation. It is also disjoint from the sibling Risk Assessment Report (RAR)'s claim on the documentation, review, dissemination, and update elements. This is the same element and population arrangement the framework uses for PM-11 across AI/ML Use Case Inventory and AI/ML Governance Review Board. The base is cited because RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than integration, which is the reason both of those outcomes recorded. RA-3(1) is held by Supply Chain Risk Assessment and Dependency Mapping and by the Artificial Intelligence domain's Model Selection and Justification.
- **PM-6 (partial):** Claimed for the dashboard activity by prior reservation. Security Governance and Steering Committee claimed PM-6 partial for the leadership-facing program view. It named this outcome's Enterprise Risk Posture Dashboard, the Compliance domain's Compliance Posture Dashboard, and the Governance domain's AI/ML Governance Review Board as the feeder views, each of which settles its own slice in its own capability. The slice taken here is the register population's own measures of performance, which is disjoint from the leadership aggregation above it and tracked with it. PM-6 has no enhancements in Rev 5.
- **Declined:** CA-5 and PM-4 belong to the sibling Plan of Action and Milestones (POA&M) and are not opened here. The register holds the risk while the POA&M holds the remediation commitment answering it. The integration activity below exists precisely so that the two are one record rather than a second plan of action, which every remediation tracker in this pillar has been told not to build. CA-7(4) is not reopened, since the Application domain's Architecture Risk Tracking holds it for risk monitoring within the continuous monitoring strategy. CA-7's strategy and frequency elements remain with the Compliance domain's Continuous Monitoring Plan (ConMon).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because the register's value is that it holds everything. A register scoped to the connected enterprise estate leaves the control-system and isolated enclaves tracked in a spreadsheet somebody else owns.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since a class left off the register is a class whose exposures are tracked somewhere the program does not reconcile.

**Security Impact:** Moderate rather than High, because every risk in the register is identified, treated, and enforced by outcomes carrying their own ratings. What this outcome adds is visibility and ranking in one place, which materially increases risk when missing but does not itself open an uncompensated path.

#### RK-1.3.1: Risk Register Structure and Intake Process

**Description:** Define the register's schema, namely the fields every entry carries and the states it can occupy, and open a named intake route from each finding source the program has so that a risk identified anywhere reaches the register regardless of who happened to notice it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) integration claim, since integration across tiers is a schema and intake property before it is a review property. The schema decides what can be asked later. Without fields naming the source finding and the control the risk bears on, the register cannot answer whether a given assessment finding was ever dispositioned, which is the first question an assessor asks of it.

The treatment decision field is populated from the standard SP 800-30/SP 800-39 risk-response taxonomy. Mitigate and accept are the two dispositions this framework already implements, through the sibling Plan of Action and Milestones (POA&M) and the sibling Risk Acceptance Process respectively. Avoid is a live option, for example decommissioning an asset rather than remediating it. Transfer/share is uncommon in a government context, though it is named as available in principle even where it is rarely exercised.

Name the routes rather than inviting submissions, since a general mailbox collects what people remember to send. The sources this framework already produces are the Application domain's STIG Risk Tracking and Architecture Risk Tracking, and the Artificial Intelligence domain's certification gates and Risk Acceptance and Approval Log. They also include the sibling capability's Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking, the Compliance domain's Annual Security Review and audit findings, and the sibling Emerging Technology Risk Assessment.

Deduplicate on intake rather than at review, because the same weakness arriving from a scan and from an assessment will otherwise be treated twice and closed once.

#### RK-1.3.2: Risk Owner Assignment and Status Tracking

**Description:** Assign every register entry a named individual accountable for its treatment and hold each entry's status current through that owner, rather than through a periodic sweep performed by the security organization on everyone's behalf.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** An owner is a person rather than a team, and a register whose entries are owned by organizations is one where no individual is answerable for any of them.

Assignment is also the moment a risk the program cannot own becomes visible. A supplier weakness, a shared-service dependency, or an inherited common control has no owner inside the program, and the honest result is an escalation rather than an assignment to whoever sits nearest the problem.

Status maintained by the security organization on the owner's behalf is the pattern to avoid. It produces a register that is accurate on review day and stale on every other, and it quietly relocates accountability to the people keeping the record.

#### RK-1.3.3: Risk Register Periodic Review and Reporting

**Description:** Work the register on a fixed cadence with the owners present, re-scoring entries whose circumstances changed and closing those whose treatment completed, then report the population's shape to the steering committee and the ISSM.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Report the population's shape rather than its contents, since a list of every open entry is unreadable and an aging profile broken out by score band and owner is not. Aging carries more information than count. A register whose total holds steady while its oldest quartile keeps aging is a program closing easy items and accumulating hard ones, and no open-item total shows that.

Decisions the review cannot settle escalate through the sibling capability's Governance Decision/Action Item Tracking rather than being carried as recurring agenda items. An entry the review finds nobody intends to treat goes to the sibling Risk Acceptance Process for an authority-tiered decision rather than being left open as a form of deferral.

#### RK-1.3.4: Risk Register Automation/Integration with POA&M and SCTM

**Description:** Integrate the register with the POA&M and the SCTM so that a risk, the remediation plan answering it, and the control it bears on are linked records maintained once, and generate the views each of the three needs from that single store rather than from three synchronized copies.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This is where the automation and currency content that CA-5(1) contributed to PM-4 when it was withdrawn is discharged in practice. However, the claim itself stays with the sibling Plan of Action and Milestones (POA&M) so that nothing here reads as a second plan of action, which is the position every remediation tracker in this pillar has been held to.

Linked records beat synchronized ones for the reason the Authorization Management capability's SCTM Automation via Machine-Readable Format (OSCAL) for Tool-Based Control Traceability gives. Two stores that cannot disagree need no reconciling, and a reconciliation job is an admission that they can. Pair the work with that activity rather than doing it alone, since the SCTM is one of the three endpoints.

It is Level 2 because a program can maintain the three by hand and many do, and the return scales with the size of the finding population rather than with the tailored control count.

#### RK-1.3.5: Enterprise Risk Posture Dashboard

**Description:** Build the view showing register status by score band and owner, POA&M item aging against milestone dates, and every entry currently sitting above the program's tolerance thresholds, refreshed from the integrated store rather than assembled by hand before each meeting.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-6 (partial) mapping and is the activity that reservation was written for. The threshold-breach panel is the one that changes behavior, because it is the only view in the program that answers a question with a defined right answer. An entry above tolerance is either being treated, accepted by the entitled authority, or neither, and only the third case needs anyone's attention.

Build it on the sibling integration activity rather than beside it, since a dashboard assembled from exports is stale by construction and will be trusted anyway. It feeds rather than duplicates the sibling capability's Security Program Metrics/Posture Dashboard for Leadership Reporting, which aggregates this view with the Compliance domain's, on the aggregation reasoning that outcome records.

### RK-1.4: Risk Acceptance Process

**Description:** Some residual risk will be carried rather than removed, and the only question is whether the program decides that deliberately or by attrition. Provide the route by which a residual risk is proposed for acceptance, assessed against the program's tolerance bands, and granted by the authority those bands entitle. Record every granted acceptance with its scope, its compensating measures, its accepting authority, and the date it expires. Re-decide acceptances on their own cadence, since one that nobody revisits is indistinguishable from a control the program quietly stopped intending to build.

**NIST Control Mapping:**

- **RA-7 (partial):** Claimed as an eighth slice, disjoint by population from the seven the framework already holds. Those seven are the remediation prioritization held by the Device and Infrastructure domain's Vulnerability and Patch Management, the compensating-control disposition held by Unpatchable/Legacy Asset Compensating Controls, and the design-level disposition held by the Application domain's Architecture Risk Tracking. They also include the release-gate and model-gate responses held by the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation, the per-model-version acceptance record held by the Artificial Intelligence domain's Risk Acceptance and Approval Log, and the AI/ML supplier residual held by the AI/ML Vendor/Model Risk Assessment. The population left for this outcome is the one none of those covers, namely general risk register entries and any finding the program elects to accept that is not already dispositioned at one of those gates. That includes the residuals routed here by name from the AI/ML Governance Review Board, Vendor Assessment Findings Remediation Tracking, Supply Chain Risk Finding Remediation Tracking, the Authorization Management capability's ATO Condition/POA&M Closure Tracking and Interconnection Agreement Periodic Review and Renewal, and Policy Exception Management's escalation path. The reasoning applies, one level up, the distinction the Artificial Intelligence domain's log drew between a durable acceptance record and the gate responses beside it. Those seven decide within a scope, while this one is the program's general instrument for a decision no gate owns. The boundary against the sibling capability's Policy Exception Management is stated there from the other side and matters in practice. An exception is the approved, time-bound deviation from a written requirement, and an acceptance is the decision to carry the residual risk that deviation leaves. Thus, a request whose residual exceeds the program's tolerance is escalated here for an authority-tiered decision rather than granted there. RA-7 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CA-6 is deliberately not claimed, which extends the reasoning the Artificial Intelligence domain's log set out at length. No authorizing official is assigned here, no system is authorized, and no authorization is updated on a frequency. The decisions taken here are made under a delegation inside an authorization the AO has already granted, so treating a per-finding acceptance as the authorization act would misstate who authorized what. CA-6 belongs to the Authorization Management capability. CA-5 and PM-4 belong to the sibling Plan of Action and Milestones (POA&M). An acceptance is the commitment not to remediate while a POA&M item is the commitment to remediate. Thus, a finding treated as both, accepted now and scheduled for later, carries an entry in each rather than one entry in the wrong register.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because a residual can arise against any finding anywhere. The acceptances hardest to avoid come from the control-system and isolated enclaves, where a required control frequently has no implementable form.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since the residual is carried against whichever component the underlying finding arose on.

**Security Impact:** Moderate, because the acceptances themselves are proposed and enforced at outcomes carrying their own ratings. What this outcome adds is that they are decided by the entitled authority, bounded in time, and visible in one place instead of taken informally by whoever was blocked.

#### RK-1.4.1: Risk Acceptance Request and Approval Workflow

**Description:** Open the route by which a risk owner proposes an acceptance with its residual score, the compensating measures relied on, and a proposed duration, and send each request to the authority the sibling Risk Appetite and Tolerance Definition's tier alignment entitles to grant it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. The control's operative requirement is that the response accord with organizational risk tolerance, and routing by band enforces exactly that. The routing rule is the substance rather than the form, on the terms the Artificial Intelligence domain's Risk Acceptance Decision Capture and Approval Routing set. An acceptance granted by whoever was available is a decision the program cannot defend afterwards. Additionally, the entitled authority is never the team whose delivery the finding is blocking.

Requiring the compensating measures in the request is what separates an acceptance from a surrender, since a residual stated with nothing beside it is usually an unstated assumption that some other control covers it.

A request that cannot state a duration is a request to change a requirement, and it belongs to Policy Exception Management or to a retailoring conversation with the AO rather than here.

#### RK-1.4.2: Risk Acceptance Documentation and Expiration Tracking

**Description:** Record each granted acceptance in the risk register as an entry carrying the accepted risk, the granting authority, the compensating measures, and a mandatory expiration date, and track those dates so an expiry surfaces before it passes rather than after.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** An entry with no expiration is not an entry, since an acceptance that never comes up again is a control the program decided not to implement without recording that decision. The Artificial Intelligence domain's log took this position for its own population, and this outcome depends on it entirely.

Hold acceptances in the sibling risk register rather than in a separate log. That lets the sibling dashboard show accepted risk beside open risk, and it stops the program from answering the question of its posture twice.

Reference the source finding rather than restating it, on the pattern the Application domain's Architecture Risk Register Maintenance established, so that a re-tested finding updates one record instead of leaving two accounts to drift apart.

#### RK-1.4.3: Risk Acceptance Periodic Re-Review

**Description:** Re-decide each acceptance at its expiration and on the program's review cadence against the current tolerance bands, and treat one that has been extended repeatedly as a finding about the program rather than about the risk.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Re-decide rather than renew. Re-decide against the tolerance bands as they now stand rather than as they stood when the acceptance was granted, since a tightened band is exactly the condition that should reopen a carried risk.

The extension count is the figure worth reporting and the one a live register will never show. A risk accepted for thirty days and extended eleven times reads identically to one accepted for a year, and only the extension history distinguishes a program that keeps re-deciding from one that decided once and meant it.

Where the underlying condition has become remediable, close the acceptance and open an item on the sibling Plan of Action and Milestones (POA&M) rather than extending on the basis that remediation is now planned.

### RK-1.5: Security Assessment Plan

**Description:** An assessment nobody scoped in advance produces findings nobody agreed were in scope. Author the plan naming the controls and enhancements to be assessed, the assessment procedures that will determine whether each is effective, and the environment, team, and role assignments the assessment will run under. Secure the authorizing official's approval of that plan before any assessment activity begins. Revise it as the tailored control set, the system, or the assessment scope changes, so every cycle runs against a plan the AO has actually seen.

**NIST Control Mapping:**

- **CA-2 (partial):** Claimed for two of its elements. The first is developing a control assessment plan that describes the controls and enhancements under assessment, the assessment procedures used to determine effectiveness, and the assessment environment, team, and roles and responsibilities. The second is ensuring the authorizing official or designated representative reviews and approves that plan before the assessment is conducted. Those two elements map onto this outcome's authoring and approval activities without residue. The sibling Security Assessment Report (SAR) holds the control's report-production and results-provision elements on the same element-disjoint basis, so the two claims are partial, disjoint, and tracked together. The control's remaining elements, selecting the assessor or assessment team and assessing the controls themselves, are left to the Compliance domain's Control Assessment Scheduling and Annual Security Review, whose own activities name assessor assignment and coordination and annual review execution directly. This division needs stating plainly because five existing passages reserve CA-2 by name for the Compliance domain. Specifically, Zero Trust Maturity Assessment and Roadmap, the AI/ML Governance capability's AI/ML Regulatory Mapping, and the Authorization Management capability's Authorization to Operate (ATO) Process, Authorization Package Compilation, and Security Controls Traceability Matrix (SCTM) each declined CA-2 and pointed at Control Assessment Scheduling and Annual Security Review. Each declination is honored in the sense that mattered to it, since none of those five assesses anything and none is a control assessment plan or an assessment report. Thus, none of them was deciding where the plan and report elements land. One of them in fact points in this direction from the other side. Authorization Package Compilation states that the package's assessment and risk citations come from the Risk domain's Security Assessment Report (SAR) and Risk Assessment Report (RAR). Its Package Accuracy Attestation also keeps the assessor's report and the program's own attestation as different documents with different authors. The Operate pillar's Adversary Emulation and Detection Validation states the position outright when it declines CA-2. It records that the assessment apparatus belongs to the Manage pillar's Security Assessment Plan, Security Assessment Report (SAR), and Control Assessment Scheduling outcomes, the first two of which are this capability's. The split adopted here is therefore by element rather than by domain. What remains for the Compliance domain is the recurring cycle's cadence, its assessor selection, and its execution, which is what those two outcomes' headings and activities describe. A program should read the two claims as one obligation met in two places and should not treat CA-2 as satisfied until both are built.
- **Declined:** CA-2(1), CA-2(2), and CA-2(3) are left with the Compliance domain's Control Assessment Scheduling and Annual Security Review, since all three attach to who assesses and how rather than to the plan or the report. The base control is therefore cited rather than an enhancement, following the framework's general rule, because none of CA-2's three enhancements describes plan authoring or AO approval more precisely than the element itself already does. PL-2 belongs to the Authorization Management capability's System Security Plan (SSP) and is not touched here, since an assessment plan describes how the controls will be tested rather than how they were implemented.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because the plan scopes the assessment of the whole authorization boundary. A plan that silently omits the control-system or isolated enclave produces an assessment report the AO will read as covering them.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since the plan places controls in scope wherever in the boundary they are implemented.

**Security Impact:** Moderate, because an unscoped assessment weakens the AO's basis for accepting its coverage, but the assessment still runs and the SAR still records what was examined and found.

#### RK-1.5.1: Security Assessment Plan Development and Authoring

**Description:** Author the security assessment plan, listing each control and enhancement in the tailored set that the cycle will assess, the examine, interview, and test procedures that determine effectiveness for each, and the assessment environment, team composition, and role assignments it will run under.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the plan-development element of the outcome's CA-2 (partial) mapping. Draw the control list from the Authorization Management capability's Security Controls Traceability Matrix (SCTM) rather than restating the tailored set here, since a plan built from a second copy will eventually assess a control the AO retailored out and miss one the AO added.

Procedures come from the assessment procedure catalog the framework's references name rather than being written fresh. The ones that need local work are the tailored and overlay-added controls the catalog does not cover. Where an independent security control assessor performs the assessment, the plan is authored with them rather than handed to them. A procedure the assessor will not accept is a scoping argument deferred to the worst possible moment.

Effort is High because the interpretive work is the product rather than the transcription. That work means deciding what evidence would actually determine effectiveness for a control that three outcomes partly implement.

#### RK-1.5.2: Security Assessment Plan Review and Approval

**Description:** Circulate the plan to the ISSM and the assessment team for review, and obtain the authorizing official's or designated representative's approval of it before any assessment activity begins.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-approval element of the outcome's CA-2 (partial) mapping. It is the one element the control places explicitly before the assessment rather than around it. An approval obtained after the fieldwork is not the control's requirement, however complete the resulting package looks. What approval buys the program is the end of the scope argument, since a finding produced under an approved plan cannot later be dismissed as out of scope, and a control omitted under an approved plan is the AO's omission rather than the program's.

Approval also fixes the cadence the sibling revision activity runs on, rather than leaving that cadence to be chosen there, which is the arrangement every plan-type deliverable in this framework uses.

#### RK-1.5.3: Security Assessment Plan Periodic Review and Revision

**Description:** Revise the assessment plan whenever the AO retailors the control set, the system changes materially, or a previous cycle showed a procedure that could not produce a determination, and re-approve it on the cadence its approval fixed.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The most useful revision input is the previous cycle's report. A control determined other than satisfied for want of evidence rather than for want of implementation is a procedure defect, and repeating the same procedure the next year produces the same unusable determination.

Which controls a given cycle covers is set by the Compliance domain's Control Assessment Scheduling. This activity revises the plan those cycles run against rather than setting the cadence itself, which is the practical shape of the element split the outcome records. A retailoring by the AO reaches this plan through the SCTM, so a program whose SCTM is current has this revision as a diff rather than a rewrite.

### RK-1.6: Security Assessment Report (SAR)

**Description:** What the assessor found is the program's only independent account of whether its controls work. Produce the SAR documenting the determination reached for each control and enhancement assessed, the evidence examined to reach it, and the specific weakness behind any determination other than satisfied. Validate it for coverage and accuracy against the plan it was run under, then deliver it to the authorizing official and to the stakeholders whose decisions depend on what it says.

**NIST Control Mapping:**

- **CA-2 (partial):** Claimed for the elements requiring a control assessment report documenting the results of the assessment to be produced, and requiring those results to be provided to organization-defined individuals or roles. The claim is disjoint by element from the sibling Security Assessment Plan's claim on the plan-development and plan-approval elements, and both are disjoint from the assessor-selection and control-assessment elements left to the Compliance domain's Control Assessment Scheduling and Annual Security Review. The full reasoning for that three-way split, including how it reconciles against the passages that reserve CA-2 for the Compliance domain by name, is recorded once under the sibling Security Assessment Plan and is not repeated here. One arrangement concerns the Compliance domain directly. The recurring cycle's findings, including those the Annual Security Review's execution activity produces, are reported through this outcome rather than through a second report format, and that capability should record the position from its side. The authorship distinction drawn by Authorization Package Compilation's Package Accuracy Attestation is the one to preserve in implementation. An assessor reports what they found and the attestation records what the program asserts, so a SAR edited into agreement with the program's own position has become the second document while still being labeled the first.
- **Declined:** CA-2(1), CA-2(2), and CA-2(3) go with the assessor-selection element rather than with the report. RA-3 is not claimed here, since the risk-focused synthesis of these findings belongs to the sibling Risk Assessment Report (RAR) and a control determination is not a statement of program risk. CA-5 and PM-4 belong to the sibling Plan of Action and Milestones (POA&M). A weakness recorded here becomes an item there rather than carrying a remediation plan inside the report, which keeps the assessor's product free of the program's commitments.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because the report covers whatever the approved plan scoped, which is the whole boundary.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since a determination is recorded for each scoped control wherever in the estate it is implemented.

**Security Impact:** High, because it is the only independent account in the package of whether the controls work, and the authorization decision rests on it.

#### RK-1.6.1: SAR Development and Authoring

**Description:** Document, for every control and enhancement the approved plan placed in scope, the assessor's determination, the evidence examined to reach it, and the specific weakness or deficiency behind any determination other than satisfied.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the report-production element of the outcome's CA-2 (partial) mapping. A determination with no evidence cited is an opinion, and it is the form a report takes when the assessment ran short of time. Thus, the evidence citation is the field to protect when the schedule compresses.

Record a determination for every control the plan scoped, including the ones that passed, because a report listing only failures cannot demonstrate coverage and leaves the AO unable to tell an assessed control from an unassessed one.

Write each weakness so that a POA&M item can be opened directly from it, naming the affected component and the condition rather than the control number alone, since a finding stated only as a control identifier is re-diagnosed by whoever has to fix it.

#### RK-1.6.2: SAR Review and Validation

**Description:** Check the report against the approved assessment plan for coverage, confirm that every determination is supported by the evidence cited, and resolve factual disputes with the system owner before delivery rather than after.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Validation is factual rather than editorial, and holding that line is what preserves the report's independence. The program may dispute whether the assessor read a configuration correctly, though it may not dispute the determination that follows once the reading is agreed.

The coverage check against the plan catches the failure that otherwise surfaces at the worst time. That failure is a control the plan scoped that no procedure was actually run against, which reads in the report as an absence rather than as an error.

Where a dispute cannot be resolved, record both positions rather than dropping the finding, since an unresolved disagreement is information the AO needs and a silently removed finding is not something anyone can later reconstruct.

#### RK-1.6.3: SAR Delivery to AO/Stakeholders

**Description:** Deliver the validated SAR to the authorizing official and to the ISSM, system owner, and program stakeholders the program's distribution list names, and record each delivery together with the handling caveats the report carries.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the results-provision element of the outcome's CA-2 (partial) mapping. The control names the recipients as an organization-defined assignment, which means the list is settled in advance rather than assembled at delivery.

Delivering to the AO alone is the common shortfall, and it leaves the people who must remediate reading about their own findings in a decision letter. The risk owners named in the sibling Risk Register and Tracking are recipients for the same reason.

The report inherits the system's own marking and handling caveats, and in a program operating under a Program Security Officer's direction the distribution runs through the established path rather than a channel invented for this artifact.

Onward routing is fixed. The SAR enters the authorization package through the Authorization Management capability's Authorization Package Compilation, and its weaknesses enter the sibling Plan of Action and Milestones (POA&M), while its determinations are synthesized by the sibling Risk Assessment Report (RAR).

### RK-1.7: Risk Assessment Report (RAR)

**Description:** Control determinations are not risk, and they become risk only once someone reasons about what the deficiencies mean together, against this mission, in this threat environment. Synthesize the SAR's findings, the register's open entries, and the program's threat picture into the RAR. For each material risk, state the threat and vulnerability behind it, its likelihood and impact under the program's methodology, and the residual left after the controls actually in place. Review it against its sources, deliver it to the authorizing official as the risk basis the authorization decision rests on, and update it when a significant change invalidates what it described.

**NIST Control Mapping:**

- **RA-3 (partial):** Claimed for four of its elements. The first is documenting risk assessment results, which the control's selection permits in the security and privacy plans, the risk assessment report, or an organization-defined document, and this outcome is the second of those. The others are reviewing the results at an organization-defined frequency, disseminating them to organization-defined personnel, and updating them at a defined frequency or when significant changes occur. The claim is disjoint by element rather than by population from the three the framework holds for the control's conduct-an-assessment element, namely the AI/ML Governance capability's AI/ML Use Case Inventory and the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation. Each of those assesses at a use-case or release gate, and none produces the program-level report. The claim is also disjoint from the sibling Risk Register and Tracking's claim on the integrate-across-tiers element. This is the same element and population arrangement the framework uses for PM-11. The base is cited because RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than the report, which is the reason both of those outcomes recorded. RA-3(1) is held by Supply Chain Risk Assessment and Dependency Mapping and by the Artificial Intelligence domain's Model Selection and Justification. The control's documentation element also permits recording results in the security plan instead, and a program that chooses that route still owes the review, dissemination, and update elements somewhere. The framework keeps the RAR separate because the SSP records what was implemented while the RAR records what remains risky, and a document merging the two is one an AO cannot read for either purpose.
- **Declined:** CA-2 is not claimed, since the assessment plan and the assessor's report belong to the sibling Security Assessment Plan and Security Assessment Report (SAR), and a risk synthesis is not a control determination. CA-5 and PM-4 remain with the sibling Plan of Action and Milestones (POA&M), since stating a risk is not committing to remediate it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because the report states the risk to the authorization boundary as a whole. A risk picture that omits the control-system or model estate misstates the residual the AO is being asked to accept.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since a synthesis that silently drops one class understates the residual the AO adjudicates.

**Security Impact:** High, because it is where the authorization's central question, whether the residual risk is acceptable, is actually argued.

#### RK-1.7.1: RAR Development and Authoring

**Description:** Convert the SAR's deficiency determinations, the register's open entries, and the current threat picture into stated risks, scoring each on the program's methodology and recording the threat source, the vulnerability, the mission function affected, and the residual remaining after in-place controls.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the documentation element of the outcome's RA-3 (partial) mapping, and the synthesis is the work rather than the transcription. For example, five low-severity deficiencies that together defeat one control objective are one material risk, and a report listing them as five is a spreadsheet with prose around it.

Aggregation runs in both directions, since a single high-severity finding confined to a decommissioning subsystem is often less risk than its determination suggests, and saying so is more useful than inheriting the severity.

Threat context comes from the domain's Threat Intelligence capability rather than from generic threat language, because a likelihood argued without reference to who would actually do this is a number the AO cannot check.

Scores use the sibling Risk Assessment Methodology's units so that the report's risks are rankable against everything else on the register.

#### RK-1.7.2: RAR Review and Validation

**Description:** Review the report with the ISSM and the risk owners, confirming that each stated risk traces to a SAR finding or register entry, that scores were applied consistently with the methodology, and that no material finding was lost in the synthesis.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review element of the outcome's RA-3 (partial) mapping. The traceability check is the one worth insisting on in both directions. A risk in the report with no finding behind it is either an unrecorded finding or an opinion. A finding that appears in no risk statement was either judged immaterial, which should be recorded, or dropped, which should not have happened.

Consistency of scoring across authors is the second check and the one that gets skipped when the report is written under deadline by several people, which is also when it is most needed.

Where the review reveals that a risk is material only because a compensating control is assumed rather than implemented, the assumption becomes a register entry rather than a footnote.

#### RK-1.7.3: RAR Delivery to AO/Stakeholders

**Description:** Issue the reviewed RAR to the authorizing official and the stakeholders the program names, then update and reissue it when a significant change to the system, its environment of operation, or its threat picture invalidates the risk it described.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the dissemination and update elements of the outcome's RA-3 (partial) mapping, and the update element is what keeps the RAR from becoming an annual artifact that is accurate on the day it is signed.

What counts as a significant change is not decided here. The criteria are the Authorization Management capability's Risk-Based Reauthorization Trigger Criteria, written once and read from three places. As a result, a change that triggers a reauthorization question also triggers a risk restatement rather than the two being judged separately.

The report enters the authorization package through Authorization Package Compilation, and where the program operates under ongoing authorization it is the RAR rather than the ATO letter that the AO's periodic status reporting is argued against.

### RK-1.8: Plan of Action and Milestones (POA&M)

**Description:** A finding without a dated plan and a named owner is a finding the program has noticed rather than answered. Open a POA&M item for every weakness the program intends to remediate, carrying the corrective action, the resources required, the milestones and dates it will close against, and the accountable owner. Monitor those milestones as they come due rather than at the end. Verify closure against evidence rather than an owner's assertion, and report the plan's state on the cadence the program's reporting requirements set.

**NIST Control Mapping:**

- **CA-5 (partial):** Claimed here by prior reservation. Seven passages across the Third-Party and Supply Chain Governance, AI/ML Governance, and Authorization Management capabilities declined CA-5 and PM-4 by name for this outcome. The Application domain's STIG Risk Tracking recorded the same arrangement from the other side while holding CA-5 (partial) for the application-layer STIG finding register and its linkage into the plan of action. That existing slice is why the claim here is partial rather than full. This outcome holds the program-level POA&M process, its milestone monitoring, and its closure verification, while that outcome holds the application-layer register feeding it, and the two are tracked jointly on the terms it set. CA-5 is cited at the base because it carries no active enhancement in SP 800-53 Rev 5, since CA-5(1) was withdrawn with its content incorporated into PM-4.
- **PM-4 (partial):** Claimed under that same reservation for implementing the process that ensures plans of action are developed and maintained, document the remedial actions needed to respond to risk, and are reported in accordance with established reporting requirements. It also covers reviewing them for consistency with the organizational risk management strategy and organization-wide priorities for risk response. The strategy and the priorities themselves belong to the sibling Risk Assessment Methodology, the sibling Risk Appetite and Tolerance Definition, and the domain's Enterprise Risk Prioritization capability. This outcome reviews against them rather than setting them, which is the second reason the claim stays partial. The automation and currency content CA-5(1) contributed to PM-4 is discharged by the sibling Risk Register and Tracking's integration activity. That activity is deliberately given no claim of its own so that nothing in the framework reads as a second plan of action. PM-4 has no enhancements in Rev 5.
- **Declined:** RA-7 belongs to the sibling Risk Acceptance Process. An item here is the commitment to remediate and an acceptance there is the decision not to, so a finding treated as both carries an entry in each. CA-7 remains with the Compliance domain's Continuous Monitoring Plan (ConMon). The authorization-condition view that the Authorization Management capability's ATO Condition/POA&M Closure Tracking maintains is read from this plan rather than kept as a second register, which that outcome records from its side.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because a weakness can arise anywhere in the boundary. The items that age longest are usually the control-system and isolated-enclave ones, where the remediation path is slowest.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since an item is opened against whichever component the weakness was found on.

**Security Impact:** High, because the AO conditions the authorization on it, and without it assessment findings have no owner and no date to close against.

#### RK-1.8.1: POA&M Item Creation and Tracking

**Description:** Open an item for each finding the program will remediate, linking it to the source finding and the control it bears on and recording the planned corrective action, the resources required, the milestones, the scheduled completion date, and the accountable owner.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the development and maintenance elements of the outcome's CA-5 (partial) and PM-4 (partial) mappings. The mapping matters in both directions. A SAR weakness with neither an item nor an acceptance is an unanswered control obligation, and an item with no source finding is work the program cannot justify when the plan is reviewed.

Items arrive from every finding source the framework produces. The named ones are the Application domain's STIG Risk Tracking register, the sibling capability's Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking, the Compliance domain's Annual Security Review and audit findings, and the Device and Infrastructure domain's Vulnerability and Patch Management. Each of these has already recorded that its findings land here rather than in a register of its own.

Resource estimation is the field programs leave blank and the one CA-5 names explicitly, since an item with no resources named is a schedule commitment nobody has agreed to fund.

#### RK-1.8.2: POA&M Milestone Monitoring and Status Reporting

**Description:** Track each item against its milestone dates as they come due, escalating a slip before the scheduled completion date rather than reporting it afterwards, and report the plan's status on the cadence the program's reporting requirements set.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the reporting element of the outcome's PM-4 (partial) mapping. Milestones exist so that a slip is visible before the completion date, and a plan monitored only at completion has milestones as decoration. The first useful signal is an interim milestone missed with the end date unchanged, which is almost always an end date that has already moved.

Report slip rate and aging rather than open counts, on the same reasoning the sibling Risk Register Periodic Review and Reporting records, and surface the figures through the sibling Enterprise Risk Posture Dashboard rather than compiling them separately.

Items the authorization was conditioned on are read from here by the Authorization Management capability's ATO Condition/POA&M Closure Tracking, so a slip on one of those is escalated on the authorization's terms rather than as an ordinary schedule matter.

#### RK-1.8.3: POA&M Closure Verification and Evidence Collection

**Description:** Close an item only against evidence that the weakness is actually corrected, retesting or rescanning where the finding originated in a test or a scan, and file that evidence through the program's evidence repository rather than inside the plan itself.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A closure taken on an owner's assertion is the most common route by which a plan of action becomes fiction, and it is undetectable afterwards. That is why verification is a separate activity rather than a step inside the tracking one.

Retest by the method that produced the finding, since a scan finding closed on the strength of a configuration change that was never rescanned is a finding that will reappear in the next cycle as a new item.

Where the correction changed an implementation, correct the implementation statement too, through the route the Authorization Management capability's SSP Periodic Review and Revision records, or the plan closes an item while leaving the SSP describing the condition that produced it.

Closure evidence is filed through the Compliance domain's Compliance Evidence Collection and Retention so that it is retained under the program's rules rather than for as long as the plan happens to be kept.

### RK-1.9: Emerging Technology Risk Assessment

**Description:** A technology reaches a program as a decision already made unless somebody was looking at it a year earlier. Watch the technologies plausibly heading for this program's estate, and assess what risk each would introduce and which of those risks the tailored control set could not cover before an adoption decision forces the question. Enter the findings into the risk register as owned entries, so a technology's exposures are visible alongside everything else the program is carrying rather than argued about at the point of purchase.

**NIST Control Mapping:** None

- **Declined:** No SP 800-53 Rev 5 control takes as its subject the assessment of a technology the program has not adopted. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning that Zero Trust Maturity Assessment and Roadmap, Policy Exception Management, and AI/ML Regulatory Mapping each recorded. Its contribution to the control mapping is indirect and demonstrable, because an exposure identified here becomes a register entry treated under outcomes that do carry citations. The two clearest cases in this framework, the Data domain's Post-Quantum Cryptography Readiness and the Artificial Intelligence domain's entire model estate, are both technologies that arrived this way and are now controlled work. RA-3's subject is the system and the information it processes, stores, or transmits, and its elements are already fully allocated within this framework. The conduct element goes to three gate-level claimants, the integrate element to the sibling Risk Register and Tracking, and the documentation, review, dissemination, and update elements to the sibling Risk Assessment Report (RAR). A candidate technology sitting outside the authorization boundary is not a system in RA-3's sense, and claiming the control here would put an assessment in the mapping that this outcome performs on nothing the authorization covers. PM-15's subject is contact with groups and associations in the security and privacy communities for education, currency, and information sharing. That work belongs to the domain's Threat Intelligence capability's Indicator Sharing and Enrichment and Threat Landscape Monitoring rather than to technology scanning. PM-16's threat awareness program is reserved by name for that same capability, a reservation the Operate pillar's Correlated Threat Detection and Analytics recorded. SA-2 and SA-3 are held by the Application domain's Capability Gap Identification and Planning, whose subject is resourcing and lifecycle placement for a capability the program has already decided to build. SI-5's subject is security alerts, advisories, and directives concerning vulnerabilities, which the Device and Infrastructure domain's Vulnerability and Patch Management and the Operate pillar hold. A technology trend is not an advisory in that sense, which is the same distinction AI/ML Regulatory Mapping drew when it declined SI-5 for framework revisions.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because a candidate technology is assessed for wherever it would be fielded. The control-system and isolated cases are the ones where an adoption assumption fails most expensively.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed on the same reasoning, since a candidate technology is assessed for whichever part of the estate it would land in.

**Security Impact:** Low, following the divergence AI/ML Regulatory Mapping recorded for its own rating, since what this outcome adds is lead time rather than a change in posture. Every exposure it identifies is treated by an outcome carrying its own rating.

#### RK-1.9.1: Emerging Technology Horizon Scanning

**Description:** Maintain a watch list of technologies plausibly reaching the program's estate within its planning horizon, drawn from standards bodies, vendor roadmaps, research publications, and the program's own engineering intentions, and refresh it on a set cadence.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Scope the list to what could plausibly reach this program rather than to the technology landscape generally, since a watch list nobody can finish reading is one nobody reads.

The most reliable input is the program's own engineering roadmap, since most emerging technology arrives because someone inside the program wanted it rather than because it appeared on an industry trend list. An engineer's prototype is also an earlier signal than any external source.

It is Level 3 because no assessor will withhold an authorization for the absence of a watch list, while a program that has one is the only kind that gets to make a design decision about a technology instead of a procurement decision.

#### RK-1.9.2: Technology Adoption Risk Assessment Process

**Description:** Assess each watch-list technology that reaches a serious adoption discussion for the exposures it would introduce, the controls the program would need before fielding it, and the exposures the existing tailored control set could not cover, and score the result on the program's risk methodology.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The output that matters is the control gap rather than the score. A technology whose risks are all coverable by controls the program already operates is a procurement decision, while one whose risks are not needs a design answer before a purchase order exists.

Where the candidate is an AI or ML capability, the assessment is handed to the AI/ML Governance capability's AI/ML Use Case Inventory and AI/ML Vendor/Model Risk Assessment rather than duplicated here. This outcome's role ends at identifying that the question belongs there.

Assess against the environments the technology would actually be fielded in. Record an environment where it cannot be fielded as a scoped exclusion rather than leaving it as an unexamined case, since a cloud-delivered capability assumed into an isolated enclave is the adoption failure this activity exists to catch early.

#### RK-1.9.3: Emerging Tech Risk Findings Integration into Risk Register

**Description:** Enter each assessed technology's material exposures into the risk register as owned entries carrying a treatment decision, so that an exposure identified before adoption stays visible after it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This integration is what keeps the outcome from being a reading group, since an assessment whose conclusions live only in the assessment is one the program will repeat from scratch when the technology arrives.

Entries come in through the sibling Risk Register Structure and Intake Process's named routes rather than through a parallel channel, and they are scored on the same methodology as everything else so that a pre-adoption exposure can be ranked against a live one.

An entry for a technology the program then declines to adopt is closed with its reasoning rather than deleted, because the reasoning is the most useful part of the record on the day the question returns, which for most technologies it does.

## RK-2: Threat Intelligence

Every risk figure the program produces rests on some picture of who would attack it and how. A program that has never written that picture down is carrying one anyway, assembled from whatever its engineers last happened to read. This capability makes that picture deliberate through three parts, namely the chartered function that produces it, the standing watch on the actors, campaigns, and tradecraft relevant to this mission and sector, and the two-way exchange with the sharing communities the program belongs to. What is built here is strategic rather than operational. The Operate pillar's Correlated Threat Detection and Analytics is where this output becomes alert context and indicator feeds.

### RK-2.1: Threat Intelligence Program

**Description:** A subscription is not a program, and a program that starts by buying feeds ends with more indicators than analysts and no statement of what any of it was for. Charter the threat intelligence function, stating the intelligence requirements the program actually has, the sources and feeds selected to answer each, and the analyst role accountable for turning what arrives into something actionable. Assess the function against a stated maturity model on a cadence, so that what began as a source list is periodically re-argued against the requirements it was meant to serve.

**NIST Control Mapping:**

- **PM-16 (partial):** Claimed here by prior reservation, since the Operate pillar's Correlated Threat Detection and Analytics declined the control and named this capability as the strategic threat awareness program complementing its own operational enrichment and indicator activities. The control is a single sentence carrying two components, namely implementing a threat awareness program and the cross-organization information-sharing capability that program is required to include. The split follows that sentence. The program itself, its intelligence requirements, its selected sources, its analyst function, and its maturity review are held here, while the sharing capability belongs to the sibling Indicator Sharing and Enrichment. Both claims are partial and tracked together, since a program with no sharing capability fails the control's own definition while a sharing arrangement with no program behind it is a subscription.
- **Declined:** PM-16(1) belongs to the sibling Indicator Sharing and Enrichment, since its subject is the automated mechanisms the sharing runs on. PM-15 is deliberately not claimed here even though the charter names which communities the program will join. The control's operative action is establishing and institutionalizing the contact itself, which the sibling Indicator Sharing and Enrichment and the sibling Threat Landscape Monitoring perform. Accordingly, the sibling capability's Emerging Technology Risk Assessment named those two rather than this outcome when it declined the control. SI-5 is not reopened, since its two slices are held by the Operate pillar's Correlated Threat Detection and Analytics for threat-actor, campaign, and indicator intelligence and by the Device and Infrastructure domain's Vulnerability and Patch Management for vulnerability advisories and security directives. What is chartered here decides which sources those receipts come from rather than performing a receipt. RA-10 is likewise untouched. Hunting belongs to the Operate pillar's Enterprise Threat Hunting Program and the endpoint-scoped claim beside it, while this outcome supplies the intelligence a hypothesis is written from rather than executing one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because intelligence requirements are written against the whole estate. The requirements hardest to answer commercially are the control-system and isolated-enclave ones, where the relevant actor set is narrow and the open reporting covering it is thin.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed because the requirements the charter states are written against the whole estate rather than against whichever part of it the selected feeds happen to cover well.

**Security Impact:** Moderate, because what this outcome produces is direction for work performed elsewhere rather than a mechanism that prevents, detects, or contains anything itself.

#### RK-2.1.1: Threat Intelligence Program Charter and Source/Feed Strategy

**Description:** Charter the threat intelligence function, stating the intelligence requirements the program needs answered, the commercial, government, open-source, and community feeds selected to answer each one, and the review point at which a source answering none of them is dropped.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the program-implementation half of the outcome's PM-16 (partial) mapping. Write the requirements before the source list, because the reverse order produces a feed inventory the program then invents questions for. The requirements worth writing are the ones whose answer would change a decision. They ask which actors would target this mission, what those actors have been observed doing to systems built like this one, and which of the program's controls that tradecraft is known to defeat.

Cost carries a recurring component because commercial intelligence is a subscription, and renewal is the cheapest moment to remove a feed nothing has ever been decided from.

The sources settled here are what the sibling Threat Landscape Monitoring's RA-3(3) claim means by organization-defined means, so a change to the list changes how that determination is made rather than being a procurement detail.

#### RK-2.1.2: Threat Intelligence Analyst Function/Roles Definition

**Description:** Define the analyst function by position rather than by name, stating who is accountable for producing the program's threat assessments, the skills and access the role requires, and whether the function is staffed internally, drawn from a parent organization, or bought as a service.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The honest shape of this function in a program of this size is usually a fraction of one position rather than a dedicated team, and stating that plainly is more useful than chartering a staff that will not exist.

What cannot be diffuse is the accountability, since intelligence that is everybody's secondary interest gets produced when nothing else is urgent, which is never.

Where the function is bought as a service or drawn from a parent organization, the program still owns the requirements and the tasking, because a provider answering generic questions returns generic answers.

Instruction for the role runs through the Security Awareness and Training Program's role-based curriculum rather than as a parallel training effort. The sibling capability's Methodology Application Guidance and Training records the same arrangement for its own scoring roles.

#### RK-2.1.3: Program Maturity Assessment and Periodic Review

**Description:** Assess the threat intelligence function against a stated maturity model on the program's cadence, scoring requirements coverage, source utility, analyst throughput, and whether anything the function produced changed a decision, and record the shortfalls as improvement items.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review dimension of the outcome's PM-16 (partial) mapping, since the control names a program rather than a one-time establishment. The last measure is the one that separates a working function from a subscription. A year of intelligence production that changed no detection, no remediation order, and no risk score is a year of reading, and it should be recorded as such rather than reported as volume.

Shortfalls representing exposure the program is actually carrying go to the sibling capability's Risk Register and Tracking through its named intake routes, and the rest stay as local improvement items.

It is Level 3 because no assessor withholds an authorization for the absence of a maturity score, while the alternative is that the function's value is argued from feed count.

### RK-2.2: Threat Landscape Monitoring

**Description:** The threat picture a program wrote at fielding describes an adversary that has since changed its tooling twice. Keep a standing watch on the actors and campaigns that plausibly target this mission and sector, and on the tactics, techniques, and procedures those actors are currently observed using. Weigh what each means for the controls this program has actually built rather than for the industry at large. Report the result to leadership and the risk function in terms of what should change, so the output is a decision input rather than a summary of the news.

**NIST Control Mapping:**

- **RA-3(3) (full):** No other outcome in the framework claims the enhancement, which requires determining the current cyber threat environment on an ongoing basis using organization-defined means. The three activities below are that determination, and the means are the sources the sibling Threat Intelligence Program's charter selects, so no part of the enhancement is left with another outcome. The enhancement was left available deliberately rather than by oversight. The sibling Risk Register and Tracking and Risk Assessment Report (RAR) each recorded that RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than the integration and reporting work they claim, and dynamic threat awareness is this outcome.
- **PM-15 (partial):** Claimed for the purpose the control's second element names, namely maintaining currency with recommended security practices, techniques, and technologies through institutionalized contact with groups and associations, which the emerging tradecraft watch performs. It is disjoint by element from the sibling Indicator Sharing and Enrichment's claim on the information-sharing purpose, and the two are tracked together. The control's education purpose is served by the Security Awareness and Training Program, which holds AT-2 and AT-3 and opens no PM-15 claim of its own. Thus, a program should read the two partial claims as the control's operative action met in two places. PM-15 has no enhancements in Rev 5.
- **Declined:** The RA-3 base is not reopened. Its conduct element is held by the AI/ML Governance capability's AI/ML Use Case Inventory (risk tiering) and the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation. Its integrate element is held by Risk Register and Tracking, and its documentation, review, dissemination, and update elements by Risk Assessment Report (RAR). Determining the threat environment is an input those assessments consume rather than an assessment of a system. RA-3(2) is left unclaimed rather than stretched over this outcome, since its subject is the use of all-source intelligence in the analysis of risk, which is performed in the Risk Assessment Report (RAR). A program with genuine all-source access should open the claim there rather than here. RA-3(4) is likewise unclaimed because no predictive analytics capability is defined anywhere in this framework. Per the Control Mapping Methodology's gap identification step, it is resolved here as a deliberate out-of-SABER-scope decision rather than an open gap. Predictive threat analytics, which uses historical or aggregated threat data to forecast likely future adversary behavior or emerging risk trends, is a maturity level beyond what a typical program's PMO ISSE builds and operates as part of an architecture design. It requires a mature, resourced threat-intelligence analytic capability, often with dedicated data science or analytics staff, that goes beyond what this capability is scoped to define. SI-5 is not reopened either. The framework holds it as two slices, namely the Operate pillar's Correlated Threat Detection and Analytics for threat-actor, campaign, and indicator intelligence disseminated into detection content, and the Device and Infrastructure domain's Vulnerability and Patch Management for externally issued vulnerability advisories and directives. What this outcome issues is a periodic strategic assessment rather than an alert carrying a compliance clock. SI-5(1) stays unclaimed on the grounds both of those outcomes recorded. One found that its intake is analyst-performed and the other that what it broadcasts is machine-readable detection content, and a leadership report is neither.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed because tradecraft is watched against the whole estate. The environments most often dropped from a threat picture are the control-system estate and the isolated enclave. The control-system estate's relevant actor set is the narrowest and the most consequential, while in the isolated enclave the assumption that isolation removes the actor is exactly the assumption worth testing.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed because a technique is mapped against whatever the program actually built, and a watch scoped to a subset of the estate reports coverage it has not tested.

**Security Impact:** Moderate, because what this outcome produces is the input other outcomes score, detect, and remediate against.

#### RK-2.2.1: Strategic Threat Actor/Campaign Tracking

**Description:** Maintain the tracked set of threat actors and campaigns credibly relevant to this mission, sector, and technology estate, recording for each what it targets, how it gains and keeps access, and what the program would expect to observe if it were present.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's RA-3(3) (full) mapping. Relevance is the whole discipline. A tracked set containing every named actor in the public reporting is a reading list, while the useful version is short enough that an analyst can state what each entry would mean for this program specifically.

The last field is what makes an entry actionable, since an actor profile that does not end in observable expectations produces nothing the Operate pillar's Enterprise Threat Hunting Program can write a hypothesis from.

Attribution is not the product and is not worth arguing here, because the tradecraft and the targeting are usable whether or not the name attached to them turns out to be right.

#### RK-2.2.2: Emerging TTP (tactics, techniques, procedures) Monitoring

**Description:** Watch for tradecraft newly observed in the wild, map each technique against the controls and detections the program has actually built, and record the ones that would currently succeed as findings rather than as reading.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's RA-3(3) (full) mapping together with its PM-15 (partial) claim. The control's second element requires currency, which is maintained through the community contact the sibling Indicator Sharing and Enrichment establishes.

Mapping to a common technique taxonomy is what makes the watch cumulative rather than episodic, since it lets this month's technique be compared against coverage the program has already claimed instead of being assessed on its own.

A technique that would currently succeed is a finding. It enters the sibling capability's Risk Register and Tracking through that outcome's named intake routes, rather than being carried in an intelligence report where no owner will ever see it.

Novelty is the trap worth naming. Most successful intrusions use tradecraft documented for years, so a watch tuned only to what is new will miss what is working.

#### RK-2.2.3: Threat Landscape Reporting to Leadership/Risk Function

**Description:** Issue a periodic threat landscape assessment to the steering committee, the ISSM, and the risk function, stating what changed since the last one, which of the program's controls the change bears on, and what it recommends be done differently.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Write the report against decisions rather than against events. A chronology of other organizations' incidents is read once, while a statement that the program's likeliest intrusion path is now a technique it has no detection for is acted on.

The recipients are the ones whose work consumes it. The threat context the sibling capability's Risk Assessment Report (RAR) requires comes from here rather than from generic threat language. The Enterprise Remediation Ranking Model also reads it when a technique's prevalence changes what should be fixed first.

Where reporting to the steering committee produces a decision, it is tracked through the Governance domain's Governance Decision/Action Item Tracking rather than restated in the next report.

### RK-2.3: Indicator Sharing and Enrichment

**Description:** An indicator the program holds and never shares buys one detection, while an indicator it accepts without vetting buys a false positive at scale. Join the sharing organizations and information sharing and analysis centers the mission's sector and the program's sponsor support, and contribute back what the program's own detections and incidents produce under agreed handling rules. Vet what arrives for provenance, confidence, and relevance before any of it becomes detection content. Hand the surviving set to the Operate pillar in machine-readable form so that curation ends in a feed rather than a report.

**NIST Control Mapping:**

- **PM-16 (partial):** Claimed for the clause the control writes into its own definition of a threat awareness program, namely the cross-organization information-sharing capability. It is the second half of a two-way split with the sibling Threat Intelligence Program, which holds the program itself. Both are partial and tracked together on the reservation the Operate pillar's Correlated Threat Detection and Analytics recorded by name for this capability.
- **PM-16(1) (full):** No other outcome in the framework claims the enhancement, which requires employing automated mechanisms to maximize the effectiveness of sharing threat intelligence information. The structured-format exchange with the sharing community and the machine-readable hand-off below are those mechanisms, and no other outcome in the framework shares intelligence outside the program.
- **PM-15 (partial):** Claimed for the purpose the control's third element names, namely sharing current security information, including threats, vulnerabilities, and incidents, through institutionalized contact with selected groups and associations, which the participation activity establishes. It is disjoint by element from the sibling Threat Landscape Monitoring's claim on the currency purpose, and the two are tracked together. The education purpose is served by the Security Awareness and Training Program, which holds AT-2 and AT-3 and opens no PM-15 claim. The sibling capability's Emerging Technology Risk Assessment declined PM-15 and named this outcome and Threat Landscape Monitoring together as its home, and the split here honors that. PM-15 has no enhancements in Rev 5, and PM-16's only enhancement is claimed above.
- **Declined:** The boundary against the Operate pillar is the one that pillar already drew from its side. Internal distribution of indicators to the program's detection platforms belongs to Indicator of Compromise (IOC) Feed Management under SI-4(24) and SI-5, and the alert-time attachment of context belongs to Threat Intelligence Enrichment under SI-5. Neither is reopened here, since what this outcome delivers is the vetted supply those mechanisms distribute.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All five are listed, and the isolated case carries a real difference rather than an exclusion. In an air-gapped enclave both directions of exchange run through the approved transfer path under the Program Security Officer's release process. As a result, the sharing is periodic and reviewed rather than continuous, and the hand-off activity's automation ends at the boundary.

**Affected Components:**

- **Self-Hosted Third-Party Application (COTS):** This is the structured-format exchange the participation activity stands up and the vetted set is curated on. The field is narrowed to the platforms the exchange itself runs on rather than to the surfaces an indicator can describe. The model-serving path and the control-system segment remain underrepresented in general-purpose feeds and are therefore the classes the program is most likely to have to contribute rather than consume. However, an indicator describing a surface is not a control acting on one, so those classes are cited by the outcomes that detect and respond on them rather than here. This is the position the Operate pillar's Automated Incident Creation and Enrichment took for its own incident record.
- **Security Information and Event Management (SIEM) Platform:** This is the detection platform the hand-off activity delivers the vetted set into.
- **Cross-Domain/Boundary Transfer:** This is the approved transfer path both directions run through in an air-gapped enclave, and the sub-value rests on the isolated case alone.

**Security Impact:** Moderate, since the sharing improves the quality and reach of detections that are built, tuned, and enforced by outcomes carrying their own ratings. A program without it detects on its own observations alone rather than failing to detect at all.

#### RK-2.3.1: Inter-Org/ISAC Indicator Sharing Participation

**Description:** Join the sharing organizations, information sharing and analysis centers, and government sharing programs relevant to the mission and sector, execute the membership and handling agreements each requires, and stand up the structured-format exchange the program will use to both receive and contribute indicators.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-15 (partial) mapping and part of its PM-16 (partial) and PM-16(1) (full) mappings. Contribution is the half programs skip. A member that only consumes is one whose requests the sharing community eventually stops prioritizing, and contribution is also the only route by which the program's own incidents produce value beyond the incident.

Handling rules bind before content does. They include traffic-light and equivalent markings, sponsor-imposed release conditions, and, in a classified or special-access context, a release determination made with the Program Security Officer. All of these are settled before an indicator is queued rather than at the moment of sharing.

The structured-format exchange stood up here is typically STIX for the indicator and observable data model and TAXII for its transport, or an equivalent. This is the de facto open standard for inter-organization indicator exchange.

It is not tagged Automate despite the exchange being machine to machine, since the substance of the activity is the membership, the agreements, and the release discipline rather than the transport.

#### RK-2.3.2: Strategic Indicator Curation and Quality Vetting

**Description:** Vet each candidate indicator for provenance, confidence, age, and relevance to the program's own estate before admitting it, and reject or down-confidence the ones whose only claim is that they appeared on a list.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's PM-16 (partial) mapping, and it is the reason the heading annotates this capability as strategic curation rather than feed operation. Vet on provenance and relevance rather than on volume. An indicator that has passed through four aggregators has no traceable source, so it cannot be down-weighted intelligently once it starts producing false positives. An indicator describing infrastructure the program does not run is noise however well sourced it is.

Confidence and expiry are assigned here and enforced downstream. The aging and deduplication mechanics belong to the Operate pillar's Indicator of Compromise (IOC) Feed Management, under the policy recorded in the CMP.

It is not tagged Automate, because what happens here is analyst judgment about which sources deserve the program's trust, a category the framework excludes alongside penetration testing and red teaming.

#### RK-2.3.3: Indicator Hand-Off to Operate Pillar's IOC Feed Management

**Description:** Deliver the vetted indicator set to the Operate pillar's Indicator of Compromise (IOC) Feed Management in the structured, machine-readable form its ingestion path consumes, carrying each indicator's source, confidence, and expiry rather than the value alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's PM-16(1) (full) mapping. It is the activity the Operate pillar's Correlated Threat Detection and Analytics named by heading when it declined PM-16 and pointed at this capability. It is tagged Automate as the tool-driven delivery that replaces a manual per-indicator load, on the same reading the receiving activity applies to its own ingestion and distribution pipeline.

Ship the metadata with the indicator rather than the value alone, since an indicator arriving without a source, a confidence, or an expiry cannot be aged or retired by the receiving mechanism and will therefore be carried forever.

The structured, machine-readable form is typically STIX bundles delivered over TAXII, or an equivalent. It matches the sibling Inter-Org/ISAC Indicator Sharing Participation's exchange format so that no translation step sits between vetting and ingestion.

In an air-gapped enclave the delivery runs on the enclave's approved transfer rotation rather than continuously. This is the exception the outcome's Deployment Type records, and it is also the reason its Affected Components cites Cross-Domain/Boundary Transfer, a sub-value no other environment's delivery path reaches.

## RK-3: Enterprise Risk Prioritization

Prioritization is where the program's risk work either becomes a schedule or stays an argument. This capability supplies the two determinations that decide the order in which work is actually done. The first is the ranking model that sequences remediation across teams competing for the same engineers and the same maintenance windows. The second is the business impact analysis that establishes what the mission loses when a given process stops. Other outcomes read both by name, since the plan of action and milestones uses the ranking and the Operate pillar's recovery objectives and incident prioritization use the impact figures. As a result, what is settled here is consulted far more often than it is revised.

### RK-3.1: Risk-Based Remediation Prioritization

**Description:** Every team in the program can produce a list of what it should fix first, and the lists will not agree, because each was ranked against its author's idea of what matters. Build the model that orders remediation work across the whole program from the risk methodology's score, the tolerance band the finding falls in, the mission criticality the business impact analysis established, and the effort the fix requires. Run the cross-team workflow that applies it when two teams' work competes for one window. Recalibrate the model when its order stops matching what the program actually does, since a ranking that is routinely overridden has already been replaced by an unwritten one.

**NIST Control Mapping:**

- **PM-4 (partial):** Claimed by prior reservation, and the reservation was written unusually precisely. The sibling capability's Plan of Action and Milestones (POA&M) holds PM-4 for the process, maintenance, and reporting elements and for reviewing plans of action for consistency with the organizational risk management strategy and organization-wide priorities for risk response. It records that the strategy and the priorities themselves belong to the sibling Risk Assessment Methodology, the sibling Risk Appetite and Tolerance Definition, and this capability, which that outcome reviews against rather than sets. The slice taken here is those organization-wide priorities for risk response. The ranking model, the workflow that applies it across teams, and its recalibration make the consistency review answerable against something written down rather than against an assumption. Both claims are partial and tracked together, and PM-4 has no enhancements in SP 800-53 Rev 5.
- **Declined:** RA-7 is left alone on the distinction the sibling Risk Appetite and Tolerance Definition drew when it declined the same control. RA-7 requires a finding to be responded to in accordance with organizational risk tolerance, and it is already held as eight disjoint slices by the outcomes that dispose of specific findings. Among them are the Device and Infrastructure domain's Vulnerability and Patch Management, whose slice is prioritization within the vulnerability population, and the sibling Risk Acceptance Process. Deciding the order in which work is done is not the disposition of any finding, and claiming RA-7 here would put a response in the mapping that this outcome never performs. PM-28 is not reopened either, since Risk Appetite and Tolerance Definition holds its priorities and trade-offs element as part of the program's risk framing. The boundary is worth stating plainly. Framing decides which kinds of risk the program will carry and at what threshold, while this outcome decides the sequence in which the work reducing them is actually scheduled. PM-9's two components belong to the sibling Risk Assessment Methodology and Risk Appetite and Tolerance Definition and are likewise untouched. RA-5 is not extended here, since the Device and Infrastructure domain's Vulnerability and Patch Management holds the slice for ranking discovered vulnerabilities in accordance with an organizational assessment of risk. This model consumes that ranking as one population among several rather than replacing it. CA-5 remains with the sibling Plan of Action and Milestones (POA&M), because a re-ranking changes the order of items in that plan rather than constituting a second one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** Remediation competes for the same engineers and the same maintenance windows across the whole estate, so a ranking scoped to one hosting model orders only part of the queue the program actually works.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** These are the environments a ranking most often mistreats. A routine fix there costs an outage window the enterprise estate never has to buy, and the model has to price that cost rather than ignore it.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed because the findings raised against each compete for one pool of engineers and one set of maintenance windows, and a class left out of the model is a class sequenced by whoever raised its findings.

**Security Impact:** Moderate, because the outcome changes the order in which exposures are closed rather than whether they are closed, though a program without it closes the cheap ones first by default.

#### RK-3.1.1: Enterprise Remediation Ranking Model

**Description:** Define the ranking function that orders remediation work across the program from the finding's score on the risk methodology, its tolerance band, the mission criticality the business impact analysis assigned the affected process, and the effort the fix requires, and state how ties are broken.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-4 (partial) mapping, since the organization-wide priorities for risk response are exactly what a ranking function makes writable. Its inputs are named rather than invented. Scores arrive in the units the sibling capability's Risk Assessment Methodology defines, and bands come from its Risk Appetite and Tolerance Definition. Mission criticality comes from the sibling Business Impact Analysis (BIA), which is why that outcome is a dependency rather than a convenience.

Including effort is what keeps the model honest and what most programs omit, since a ranking that ignores cost produces an order whose top item is never started and a queue that is quietly worked from the bottom.

State the tie-break, because ties are the common case once scores are banded, and an unbroken tie is resolved by whoever is asked.

#### RK-3.1.2: Cross-Team Remediation Prioritization Workflow

**Description:** Run the recurring forum in which the ranked backlog is worked across teams, allocating the program's remediation capacity against the model's order and recording every deviation from it with the reason and the authority that approved it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The recorded deviation is the whole mechanism, since a model applied without exception is one nobody consulted and a model overridden without record is one that has already been replaced.

Work the order against real capacity rather than an ideal one, because a plan assuming every team can start its top item simultaneously produces a schedule the program misses at the first competing maintenance window.

Items resequenced here are the same records the sibling capability's Plan of Action and Milestones (POA&M) carries. Thus, a change moves milestone dates there rather than creating a second schedule beside it, which is the position every remediation tracker in this pillar has been held to.

A finding that cannot be sequenced at all goes to the sibling Risk Acceptance Process for an authority-tiered decision rather than sitting permanently below the line.

#### RK-3.1.3: Prioritization Periodic Recalibration

**Description:** Recalibrate the ranking model on a set cadence against what the program actually worked, adjusting the weights when the deviation record shows the model and the practice disagreeing consistently in the same direction.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** The deviation log is the input, and a consistent one-directional override is a weight that is wrong rather than a workflow that is undisciplined, and that distinction is worth drawing before anyone is asked to comply harder.

Recalibrate whenever the model's inputs move, since a change to the sibling capability's Risk Assessment Methodology scales or its Risk Appetite and Tolerance Definition bands changes what the model's numbers mean without changing the model.

Re-rank the existing backlog after a change rather than applying new weights only to new findings. Otherwise the queue holds two vintages of priority that cannot be compared against each other, which is the defect Methodology Periodic Review and Update records for its own scales.

### RK-3.2: Business Impact Analysis (BIA)

**Description:** Availability arguments made during an outage are won by whoever is loudest, and the figures they produce are the ones the program is held to afterwards. Conduct the enterprise business impact analysis by defining the methodology and the criticality tiers, then working each system and mission-critical process through it. Establish what the mission loses per unit of downtime and per unit of redone work, and which dependencies that loss propagates through. Re-run it when the mission or its supporting systems change, since otherwise the impact figures behind the recovery objectives and response priorities describe a program that no longer exists.

**NIST Control Mapping:**

- **PM-11 (partial):** Claimed for the control's first element, defining the organizational mission and business processes with consideration for information security and privacy protection needs. A business impact analysis performs this when it enumerates the mission-essential processes, the systems and dependencies supporting each, and the consequence of their loss. The claim is disjoint by element from the two the framework already holds and is the last of the control's elements to be allocated. The AI/ML Governance capability's AI/ML Use Case Inventory (risk tiering) holds the second element, the determination of the information protection needs arising from a defined process. The AI/ML Governance Review Board holds the third, the review and revision of a process until an achievable set of protection needs is obtained. All three are partial and tracked together. PM-11 has no enhancements in SP 800-53 Rev 5, so the base citation is the maximum specificity available.
- **Declined:** RA-9 is not claimed despite criticality analysis being nominally its subject, for two reasons. First, the control's subject is system components and functions rather than mission processes. Second, its remaining room has already been taken. The Response domain's Asset Criticality and Business Impact Assessment holds the general criticality analysis across the program's systems, services, and data, and states that one shared asset register should serve both the response and the availability determinations. The Artificial Intelligence domain's Robustness Requirements Definition and Robustness Threshold Validation Against Acceptance Criteria hold the writing and verifying halves of the model-scoped slice. Thus, what this outcome adds is the mission-consequence determination those ratings are anchored to rather than a further rating of the same assets. CP-2(8) is not claimed either. The Recovery domain's Contingency Plan (CP) holds it full and states explicitly that the identification it records is read from that shared register and from this outcome, not a fourth rating of the same assets on a fourth scale. That closes what it calls the framework's longest-running deferral, and reopening it here would undo that. CP-2(3) belongs to the Recovery domain's Recovery Objective Definition (RTO/RPO), which derives the recovery time objective from what is determined here, and setting an objective is not measuring the impact it answers. RA-2 belongs to the Authorization Management capability's Security Categorization, whose impact-level determination against the program's information types bounds this analysis rather than being produced by it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** A mission process runs across whatever supports it, so the analysis follows the process through every hosting model beneath it rather than stopping at an environment boundary.
- **Cyber-Physical System (OT/ICS):** This is one of the two populations whose impact is most often left unstated, since control-system processes have a tolerable downtime that is a safety question rather than a service-level one.
- **Air-Gapped/Isolated:** This is the other, since the isolated enclave continues its mission without most of the enterprise dependencies the analysis normally traces, which is precisely why its figures cannot be inherited from the enterprise estate.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Every component class is listed because a mission process runs across whatever supports it. The dependency chain this analysis traces is the reason a component class omitted here surfaces later as the unrated thing an essential function could not run without.

**Security Impact:** Moderate, because this outcome supplies the mission-consequence input that the recovery objectives, the incident prioritization, and the sibling ranking model each act on under their own ratings rather than enforcing anything itself.

#### RK-3.2.1: BIA Methodology Definition and Criticality Tiering

**Description:** Define how business impact will be measured, fixing the consequence categories the analysis scores against, the time horizons over which loss is assessed, and the criticality tiers a scored process lands in, and record the tiers against the asset register the recovery and response determinations already read.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's PM-11 (partial) mapping. Score against mission consequence rather than cost alone, because a scale denominated in dollars will rate a mission-essential process that generates no revenue below a business system that does.

Time horizons are what turn a criticality label into a recovery objective. So ask what is lost after an hour, a day, and a week rather than what is lost in general, since the Recovery domain's RTO/RPO Determination per System/Data Criticality Tier reads those horizons directly.

Keep the tiers aligned to the ones the Response domain's Business Impact Classifications already assigns. The framework's stated position across three outcomes is that one shared register serves both determinations, rather than two scales that disagree.

#### RK-3.2.2: BIA Execution per System/Mission-Critical Process

**Description:** Work each system and mission-critical process through the methodology with its mission owner, recording the essential functions it supports, the impact of its loss over each defined horizon, the upstream dependencies it cannot run without, and the criticality tier that results.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the substance of the outcome's PM-11 (partial) mapping. The control's first element is met by the definition of the mission and business processes themselves, together with the protection considerations recorded against each.

Dependencies are where the analysis earns its cost. A process rated tolerable for a day is rated wrongly if the identity platform, the network, or the data pipeline it silently depends on is rated for three. The derivative dependencies are the ones every owner omits. Interview the mission owner rather than the system owner, since the question is what the mission cannot do and not what the system does.

Effort is High because the work is elicitation across the whole program rather than analysis of a document, and it is also the activity most often reduced to a survey, which returns the answers the owners already believed.

#### RK-3.2.3: BIA Periodic Review and Update

**Description:** Re-run the analysis for an affected process whenever the mission it supports, the systems supporting it, or its dependencies change materially, and review the whole population on the program's cadence so that no criticality tier is older than the estate it describes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the update dimension of the outcome's PM-11 (partial) mapping. The change most likely to invalidate an impact figure is a mission taking on a new function or retiring an old one, and it produces nothing a configuration process would notice. Thus, the trigger is written against the mission rather than against the system.

Where a tier moves, the outcomes derived from it are re-run instead of waiting for their own cycles. The Recovery domain's Recovery Objective Definition (RTO/RPO) and Contingency Plan (CP) both read this determination, while the Response domain's Asset Criticality and Business Impact Assessment also coordinates its annual review against it.

A process the review finds nobody claims as mission-essential is worth recording as such, since the assets supporting it then become candidates for a lower tier rather than permanent residents of the one they were first assigned.

