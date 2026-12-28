# RK: Risk

Risk analyzes threats and vulnerabilities, processes findings from across the program, and converts them into prioritized, resourced remediation work. It gives the program a defensible basis for deciding which exposures to accept, which to mitigate, and in what order. The focus area is organized into three capabilities. First, risk assessment and treatment establishes the methodology, appetite and tolerance, and risk register, along with the assessment and reporting artifacts, namely the security assessment plan, security assessment report, risk assessment report, and plan of action and milestones. Second, threat intelligence adds a strategic, program-level view of the threat landscape that complements the operational intelligence work in the Operate pillar's Detection focus area. Third, enterprise risk prioritization ranks remediation across teams and grounds the business impact analysis, so that limited effort goes to the highest-consequence exposures first. Essentially, the focus area moves from measuring risk, to understanding the threats behind it, to sequencing the work that reduces it.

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

- **PM-9 (partial):** Claimed by prior reservation for the method component of the risk management strategy, which the scoring model, its guidance, and its recalibration produce. The tolerance component is held by the sibling Risk Appetite and Tolerance Definition, and the two claims are tracked together. The third component, risk mitigation approaches, is claimed by no outcome, though the sibling Risk Acceptance Process and Plan of Action and Milestones (POA&M) discharge it in practice. PM-9 has no enhancements in SP 800-53 Rev 5.
- **Declined:** RA-3's conduct, integration, and documentation elements are already held elsewhere, and defining the scoring method is not conducting an assessment. RA-1's family policy belongs to Security Governance Structure's Security Policy Framework, with a procedure slice in the Vulnerability and Patch Management Plan (VPMP). PM-28 belongs to the sibling Risk Appetite and Tolerance Definition.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** One scale must cover every environment so findings from any of them can compete for the same remediation budget.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** A finding against any component class is scored on this one scale.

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

**Supplemental Guidance:** This activity carries the develop element of the outcome's PM-9 (partial) mapping. Choose qualitative or quantitative honestly, since a quantitative model the program cannot feed with loss data produces false precision. Make the top band reachable, and treat any change to the units as a change to the outcomes that consume them, such as Supply Chain Risk Assessment and Dependency Mapping and the Enterprise Remediation Ranking Model.

#### RK-1.1.2: Methodology Application Guidance and Training

**Description:** Write worked examples applying the methodology to real findings from the program's own estate, and instruct the roles that score risk through the Security Awareness and Training Program's role-based curriculum rather than a parallel training program.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the implement-consistently element of the outcome's PM-9 (partial) mapping. Draw worked examples from findings the program has already scored, including at least one scored wrongly the first time. AT-2 and AT-3 stay with the Security Awareness and Training Program.

#### RK-1.1.3: Methodology Periodic Review and Update

**Description:** Recalibrate the methodology on the cadence its approval fixed, adjusting the scales when the register shows ratings clustering at one end, when a scored decision is overturned on appeal, or when the program's mission, categorization, or threat picture changes.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review-and-update element of the outcome's PM-9 (partial) mapping. Read the score distribution, since a register where nearly everything is moderate has a scale that stopped discriminating. After a scale change, rescore the existing population and re-express the sibling Risk Appetite and Tolerance Definition's bands in the new units in the same cycle.

### RK-1.2: Risk Appetite and Tolerance Definition

**Description:** A program that has not said how much risk it will carry will discover its answer one acceptance at a time. State the appetite and tolerance the program operates under against mission criticality and data sensitivity rather than as one organization-wide number, then bind each tolerance band to the authority entitled to decide a risk that reaches it, with acceptance of residual risk reserved to the authorizing official. This outcome deliberately operationalizes both as one banded artifact rather than two separately tracked documents, even though enterprise risk management guidance treats appetite as a broad, qualitative, organization-wide statement of risk-taking willingness and tolerance as the tier- or category-specific quantified threshold derived from it. Here, the appetite is risk-averse for mission-critical or classified holdings and more risk-tolerant for lower-consequence environments such as development sandboxes, and it is expressed through the tier-specific tolerance bands, while both the bands and the authorities bound to them are distributed to the people who apply them, and both are revised when the mission, categorization, or acceptance record says they no longer describe reality.

**NIST Control Mapping:**

- **PM-28 (partial):** Its tolerance, trade-off, distribution, and review elements map directly onto this outcome's three activities. The assumptions and constraints elements stay with the sibling Risk Assessment Methodology's scoring model, so the claim is partial. PM-28 has no enhancements in SP 800-53 Rev 5.
- **PM-9 (partial):** Claimed by the same prior reservation for the tolerance component of the risk management strategy, while the sibling Risk Assessment Methodology holds the method component.
- **Declined:** RA-7 belongs to the outcomes that actually respond to findings, including the sibling Risk Acceptance Process. Setting the tolerance is not responding to a finding, so claiming RA-7 here would misstate what this outcome does.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** Tolerance is set per mission and data criticality, and the control-system and isolated enclaves need their own bands.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** A band derived from mission and data criticality applies to whatever component carries the holding.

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

**Supplemental Guidance:** This activity carries the tolerance and trade-off elements of the outcome's PM-28 (partial) mapping and the whole of its PM-9 (partial) slice. Express the bands in the sibling Risk Assessment Methodology's units so a rating maps to a band without translation. Avoid a single organization-wide band, and publish the statement where risk owners and approval workflows will see it.

#### RK-1.2.2: Tolerance-to-Acceptance-Authority Tier Alignment

**Description:** Map each tolerance band to the authority entitled to decide a risk that lands in it, reserving acceptance of residual risk to the authorizing official and letting lower tiers disposition findings only within limits the AO approves in writing, and record the mapping in the place the program's acceptance and exception workflows will read it from.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Write the ladder once here, since the sibling Risk Acceptance Process, Policy Exception Management, the AI/ML Governance Review Board, and the AI/ML Vendor/Model Risk Assessment all read it by name. Make the authorizing official the only tier that accepts residual risk, bind each tier to a role rather than a person, and state how a decision escalates when the entitled authority is unavailable. The system owner, ISSM, and PMO ISSE disposition findings inside the AO's written limits, such as false positives and fixes within the remediation window, and recommend everything else to the AO.

#### RK-1.2.3: Periodic Review and Revision

**Description:** Revisit the appetite and tolerance statement on the cadence its approval fixed and whenever the mission, categorization, threat picture, or the program's own acceptance record indicates the bands no longer describe what is actually being carried.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review-and-update element of the outcome's PM-28 (partial) mapping. Use the acceptance record as input, since a band that is routinely exceeded and accepted is a tolerance already revised in practice. When thresholds move, re-run the consuming outcomes and set a transition position for acceptances granted under the old band. The AI/ML Governance capability's Program-Level AI Threat Assessment feeds AI/ML threat changes here, and AI/ML tiers stay in these bands.

### RK-1.3: Risk Register and Tracking

**Description:** Risk the program has identified but is not holding in one place is risk it tracks several times and reconciles never. Stand up a single register that receives identified risks from every source the program has and carries each with an owner, a score on the program's methodology, a treatment decision, and a status. Review and report on it at a fixed cadence. Integrate it with the POA&M and the SCTM so that a risk, the remediation plan answering it, and the control it bears on are linked records rather than three copies, and give leadership a view of the whole population.

**NIST Control Mapping:**

- **RA-3 (partial):** Claimed for the element that integrates organization and mission-level results with system-level risk assessments, which a single register fed from every tier performs. Other outcomes hold the conduct element, and the sibling Risk Assessment Report (RAR) holds documentation and update. The base is cited because RA-3's enhancements do not address integration.
- **PM-6 (partial):** Claimed by prior reservation for the risk register population's own performance measures. Security Governance and Steering Committee holds the leadership-level aggregation above it. PM-6 has no enhancements in Rev 5.
- **CA-5(1) (full):** linking the register, the POA&M, and the SCTM as records maintained once keeps the POA&M accurate, current, and available by automated means, which is the whole of the enhancement.
- **Declined:** CA-5 and PM-4 belong to the sibling Plan of Action and Milestones (POA&M), which holds the remediation commitment while this register holds the risk. CA-7(4) belongs to the Application focus area's Architecture Risk Tracking, and CA-7's strategy and frequency to the Continuous Monitoring Plan (ConMon).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** The register must hold everything, or the control-system and isolated enclaves end up in someone else's spreadsheet.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** A class left off the register is a class whose exposures the program does not reconcile.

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

**Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) integration claim. Include fields for the source finding and the affected control, and populate the treatment decision from the SP 800-30/SP 800-39 response taxonomy of mitigate, accept, avoid, and transfer/share. Name the intake routes, such as STIG Risk Tracking, the sibling Emerging Technology Risk Assessment, and Architecture Risk Tracking, whose threat model risks are entered here rather than in a register of their own. Deduplicate on intake rather than at review.

#### RK-1.3.2: Risk Owner Assignment and Status Tracking

**Description:** Assign every register entry a named individual accountable for its treatment and hold each entry's status current through that owner, rather than through a periodic sweep performed by the security organization on everyone's behalf.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Assign each risk to a named person rather than a team. A risk the program cannot own, such as a supplier weakness or an inherited common control, is escalated rather than assigned to whoever is nearest. Owners maintain their own status, since status kept by the security organization goes stale between reviews.

#### RK-1.3.3: Risk Register Periodic Review and Reporting

**Description:** Work the register on a fixed cadence with the owners present, re-scoring entries whose circumstances changed and closing those whose treatment completed, then report the population's shape to the steering committee and the ISSM.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Report the population's shape, namely aging by score band and owner, rather than a list of open entries. Escalate decisions the review cannot settle through Governance Decision/Action Item Tracking. Send an entry nobody intends to treat to the sibling Risk Acceptance Process rather than leaving it open.

#### RK-1.3.4: Risk Register Automation/Integration with POA&M and SCTM

**Description:** Integrate the register with the POA&M and the SCTM so that a risk, the remediation plan answering it, and the control it bears on are linked records maintained once, and generate the views each of the three needs from that single store rather than from three synchronized copies.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CA-5(1) (full) mapping, the automation the sibling Plan of Action and Milestones (POA&M) relies on. Link records rather than synchronizing them, and pair the work with SCTM Automation via Machine-Readable Format (OSCAL) for Tool-Based Control Traceability. It is Level 2 because many programs maintain the three by hand.

#### RK-1.3.5: Enterprise Risk Posture Dashboard

**Description:** Build the view showing register status by score band and owner, POA&M item aging against milestone dates, and every entry currently sitting above the program's tolerance thresholds, refreshed from the integrated store rather than assembled by hand before each meeting.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-6 (partial) mapping. The threshold-breach panel matters most, showing each entry above tolerance as treated, accepted, or neither. Build it on the sibling integration activity rather than on exports, and feed the Security Program Metrics/Posture Dashboard for Leadership Reporting rather than duplicating it.

### RK-1.4: Risk Acceptance Process

**Description:** Some residual risk will be carried rather than removed, and the only question is whether the program decides that deliberately or by attrition. Provide the route by which a residual risk is proposed for acceptance, assessed against the program's tolerance bands, and granted by the authorizing official, or dispositioned at the tier the bands name where the AO's written limits allow. Record every granted acceptance with its scope, its compensating measures, its accepting authority, and the date it expires. Re-decide acceptances on their own cadence, since one that nobody revisits is indistinguishable from a control the program quietly stopped intending to build.

**NIST Control Mapping:**

- **RA-7 (partial):** Claimed for the population no gate covers, namely general risk register entries and residuals routed here by name from other outcomes. Seven other outcomes hold gate-level slices, such as Vulnerability and Patch Management. A request under Policy Exception Management whose residual exceeds tolerance is escalated here. RA-7 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CA-6 belongs to the Authorization Management capability, since a disposition inside AO-approved limits is not a CA-6 authorization act, and an acceptance the AO makes is recorded here and feeds Ongoing Authorization. CA-5 and PM-4 belong to the sibling Plan of Action and Milestones (POA&M), and a finding both accepted now and scheduled later carries an entry in each.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** A residual can arise anywhere, and control-system and isolated enclaves produce the most unavoidable acceptances.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** The residual is carried against whichever component the underlying finding arose on.

**Security Impact:** Moderate, because the acceptances themselves are proposed and enforced at outcomes carrying their own ratings. What this outcome adds is that they are decided by the entitled authority, bounded in time, and visible in one place instead of taken informally by whoever was blocked.

#### RK-1.4.1: Risk Acceptance Request and Approval Workflow

**Description:** Open the route by which a risk owner proposes an acceptance with its residual score, the compensating measures relied on, and a proposed duration, and send each request to the tier the sibling Risk Appetite and Tolerance Definition's tier alignment names, which dispositions it within the limits the AO approved in writing or recommends it to the AO.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping, and routing by tolerance band is what enforces it. The entitled authority is never the team whose delivery the finding blocks. Require compensating measures in each request, and send a request that cannot state a duration to Policy Exception Management or to the AO.

#### RK-1.4.2: Risk Acceptance Documentation and Expiration Tracking

**Description:** Record each granted acceptance in the risk register as an entry carrying the accepted risk, the deciding authority, the compensating measures, and a mandatory expiration date, and track those dates so an expiry surfaces before it passes rather than after.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Give every acceptance an expiration, following the Artificial Intelligence focus area's log. Hold acceptances in the sibling risk register so the dashboard shows accepted risk beside open risk. Reference the source finding rather than restating it, so a re-tested finding updates one record.

#### RK-1.4.3: Risk Acceptance Periodic Re-Review

**Description:** Re-decide each acceptance at its expiration and on the program's review cadence against the current tolerance bands, and treat one that has been extended repeatedly as a finding about the program rather than about the risk.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Re-decide rather than renew, against the tolerance bands as they now stand. Report the extension count, since it separates a program that keeps re-deciding from one that decided once. Where the condition has become remediable, close the acceptance and open a sibling Plan of Action and Milestones (POA&M) item.

### RK-1.5: Security Assessment Plan

**Description:** An assessment nobody scoped in advance produces findings nobody agreed were in scope. Have the SCA develop and own the plan, naming the controls and enhancements to be assessed, the procedures that will determine whether each is effective, and the environment, team, and role assignments the assessment will run under. The PMO ISSE drafts the system-specific content the plan rests on, namely the system description, the control-to-component crosswalk to the SCTM, and the evidence locations, and the authorizing official approves the plan before any assessment activity begins. Revise it as the tailored control set, the system, or the assessment scope changes, so every assessment runs against a plan the AO has actually seen.

**NIST Control Mapping:**

- **CA-2 (partial):** Claimed for developing the control assessment plan and having the AO approve it before the assessment. The sibling Security Assessment Report (SAR) holds the report elements, while Control Assessment Scheduling and Security Control Assessment hold assessor selection and execution. Outcomes that declined CA-2 toward the Compliance focus area assess nothing, so this split by element honors them. Treat CA-2 as met only when all of these are built.
- **Declined:** CA-2(1), CA-2(2), and CA-2(3) concern who assesses and how, so they stay with Control Assessment Scheduling and Security Control Assessment. None describes plan authoring more precisely than the CA-2 base. PL-2 belongs to the System Security Plan (SSP), since the plan describes testing rather than implementation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** The plan scopes the whole authorization boundary, and omitting an enclave misleads the AO.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** The plan places controls in scope wherever in the boundary they are implemented.

**Security Impact:** Moderate, because an unscoped assessment weakens the AO's basis for accepting its coverage, but the assessment still runs and the SAR still records what was examined and found.

#### RK-1.5.1: Security Assessment Plan Development and Authoring

**Description:** Develop the security assessment plan under the SCA's ownership, listing each control and enhancement in the tailored set that the cycle will assess, the examine, interview, and test procedures that determine effectiveness for each, and the assessment environment, team composition, and role assignments it will run under.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the plan-development element of the outcome's CA-2 (partial) mapping. Draw the control list from the Security Controls Traceability Matrix (SCTM) rather than a second copy. Use the catalog's assessment procedures and write local ones only for tailored and overlay controls. The PMO ISSE supplies the system description, crosswalk, and evidence locations, while the SCA decides scope, methods, sampling, and depth, since a plan the assessed team writes alone chooses what gets tested.

#### RK-1.5.2: Security Assessment Plan Review and Approval

**Description:** Circulate the SCA's plan to the ISSM and the PMO ISSE for review, and obtain the authorizing official's or designated representative's approval of it before any assessment activity begins.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-approval element of the outcome's CA-2 (partial) mapping. Obtain approval before fieldwork, since approval after it does not meet the control. An approved plan ends the scope argument, and it also fixes the cadence the sibling revision activity runs on.

#### RK-1.5.3: Security Assessment Plan Periodic Review and Revision

**Description:** Revise the assessment plan whenever the AO retailors the control set, the system changes materially, or a previous cycle showed a procedure that could not produce a determination, and re-approve it on the cadence its approval fixed.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Use the previous report as the main input, since a control failed for want of evidence signals a procedure defect. Control Assessment Scheduling sets which controls each cycle covers, while this activity revises the plan. AO retailoring arrives through the SCTM, so a current SCTM makes revision a diff.

### RK-1.6: Security Assessment Report (SAR)

**Description:** What the assessor found is the program's only independent account of whether its controls work. Have the SCA, or the assessor Control Assessment Scheduling assigns, produce the SAR documenting the determination reached for each control and enhancement assessed, the evidence examined to reach it, and the specific weakness behind any determination other than satisfied. Have the PMO ISSE check it for factual accuracy and coverage against the plan it was run under, then deliver it to the authorizing official and to the stakeholders whose decisions depend on what it says.

**NIST Control Mapping:**

- **CA-2 (partial):** Claimed for producing the assessment report and providing results to defined roles. The sibling Security Assessment Plan holds the plan elements, and Control Assessment Scheduling and Security Control Assessment hold the rest. Recurring cycle findings are reported through this outcome rather than a second format.
- **Declined:** CA-2(1), CA-2(2), and CA-2(3) go with assessor selection. RA-3 belongs to the sibling Risk Assessment Report (RAR), since a control determination is not a statement of risk. CA-5 and PM-4 belong to the sibling Plan of Action and Milestones (POA&M), which keeps remediation commitments out of the assessor's report.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** The report covers whatever the approved plan scoped, which is the whole boundary.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** A determination is recorded for each scoped control wherever it is implemented.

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

**Supplemental Guidance:** This activity carries the report-production element of the outcome's CA-2 (partial) mapping. Protect the evidence citation when the schedule compresses, and record a determination for every scoped control, including those that passed. Write each weakness with its component and condition so a POA&M item can be opened directly from it.

#### RK-1.6.2: SAR Review and Validation

**Description:** Check the report against the approved assessment plan for coverage, confirm that every determination is supported by the evidence cited, and resolve factual disputes with the system owner before delivery rather than after.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Keep validation factual rather than editorial, which preserves the report's independence. Check coverage against the plan to catch scoped controls no procedure was run against. Record both positions on an unresolved dispute rather than dropping the finding.

#### RK-1.6.3: SAR Delivery to AO/Stakeholders

**Description:** Deliver the validated SAR to the authorizing official and to the ISSM, system owner, and program stakeholders the program's distribution list names, and record each delivery together with the handling caveats the report carries.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the results-provision element of the outcome's CA-2 (partial) mapping. Settle the recipient list in advance, including the risk owners in the sibling Risk Register and Tracking, not the AO alone. The SAR keeps the system's marking and PSO handling path. It enters the package through Authorization Package Compilation, while its weaknesses go to the sibling Plan of Action and Milestones (POA&M).

### RK-1.7: Risk Assessment Report (RAR)

**Description:** Control determinations are not risk, and they become risk only once someone reasons about what the deficiencies mean together, against this mission, in this threat environment. Synthesize the SAR's findings, the register's open entries, and the program's threat picture into the RAR. For each material risk, state the threat and vulnerability behind it, its likelihood and impact under the program's methodology, and the residual left after the controls actually in place. Review it against its sources, deliver it to the authorizing official as the risk basis the authorization decision rests on, and update it when a significant change invalidates what it described.

**NIST Control Mapping:**

- **RA-3 (partial):** Claimed for documenting results in a risk assessment report and for reviewing, disseminating, and updating them. Other outcomes hold the conduct element, and the sibling Risk Register and Tracking holds integration. The base is cited because RA-3's enhancements do not address reporting. The RAR stays separate from the SSP, which records implementation rather than remaining risk.
- **Declined:** CA-2 belongs to the sibling Security Assessment Plan and Security Assessment Report (SAR), since a risk synthesis is not a control determination. CA-5 and PM-4 remain with the sibling Plan of Action and Milestones (POA&M), since stating a risk is not committing to remediate it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** The report states risk to the whole boundary, and omitting an enclave misstates the residual.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Dropping any class understates the residual the AO adjudicates.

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

**Supplemental Guidance:** This activity carries the documentation element of the outcome's RA-3 (partial) mapping. Synthesize rather than transcribe, since five low findings that defeat one control objective are one material risk, and a lone high finding may be less. Take threat context from the Threat Intelligence capability, and score in the sibling Risk Assessment Methodology's units.

#### RK-1.7.2: RAR Review and Validation

**Description:** Review the report with the ISSM and the risk owners, confirming that each stated risk traces to a SAR finding or register entry, that scores were applied consistently with the methodology, and that no material finding was lost in the synthesis.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review element of the outcome's RA-3 (partial) mapping. Check traceability both ways, so every risk has a finding and every finding is either in a risk statement or recorded as immaterial. Check scoring consistency across authors, and turn any assumed compensating control into a register entry.

#### RK-1.7.3: RAR Delivery to AO/Stakeholders

**Description:** Issue the reviewed RAR to the authorizing official and the stakeholders the program names, then update and reissue it when a significant change to the system, its environment of operation, or its threat picture invalidates the risk it described.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the dissemination and update elements of the outcome's RA-3 (partial) mapping. Significant change is defined by Risk-Based Reauthorization Trigger Criteria, so a reauthorization trigger also triggers a risk restatement. The report enters the package through Authorization Package Compilation, and under ongoing authorization it anchors the AO's status reporting.

### RK-1.8: Plan of Action and Milestones (POA&M)

**Description:** A finding without a dated plan and a named owner is a finding the program has noticed rather than answered. Open a POA&M item for every weakness the program intends to remediate, carrying the corrective action, the resources required, the milestones and dates it will close against, and the accountable owner. Monitor those milestones as they come due rather than at the end. Verify closure against evidence rather than an owner's assertion, and report the plan's state on the cadence the program's reporting requirements set.

**NIST Control Mapping:**

- **CA-5 (partial):** Claimed by prior reservation for the program-level POA&M process, milestone monitoring, and closure verification. The Application focus area's STIG Risk Tracking holds the application-layer register feeding it. CA-5 is cited at the base, since Risk Register and Tracking holds CA-5(1) through its POA&M integration.
- **PM-4 (partial):** Claimed for the process that develops, maintains, and reports plans of action and reviews them against the risk strategy. The strategy and priorities are held by the sibling Risk Assessment Methodology, the sibling Risk Appetite and Tolerance Definition, and the Enterprise Risk Prioritization capability. PM-4 has no enhancements in Rev 5.
- **Declined:** RA-7 belongs to the sibling Risk Acceptance Process, so a finding both remediated and accepted carries an entry in each. CA-7 remains with the Continuous Monitoring Plan (ConMon). ATO Condition/POA&M Closure Tracking reads this plan rather than keeping a second register.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** A weakness can arise anywhere, and control-system and isolated items usually age longest.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** An item is opened against whichever component the weakness was found on.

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

**Supplemental Guidance:** This activity carries the development and maintenance elements of the outcome's CA-5 (partial) and PM-4 (partial) mappings. Every SAR weakness needs an item or an acceptance, and every item needs a source finding. Items arrive from every finding source, such as STIG Risk Tracking and Vulnerability and Patch Management. Fill the resource estimate, which CA-5 names explicitly.

#### RK-1.8.2: POA&M Milestone Monitoring and Status Reporting

**Description:** Track each item against its milestone dates as they come due, escalating a slip before the scheduled completion date rather than reporting it afterwards, and report the plan's status on the cadence the program's reporting requirements set.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the reporting element of the outcome's PM-4 (partial) mapping. Watch for a missed interim milestone with an unchanged end date. Report slip rate and aging through the sibling Enterprise Risk Posture Dashboard. Escalate slips on authorization-condition items on the authorization's terms, since ATO Condition/POA&M Closure Tracking reads them from here.

#### RK-1.8.3: POA&M Closure Verification and Evidence Collection

**Description:** Close an item only against evidence that the weakness is actually corrected, retesting or rescanning where the finding originated in a test or a scan, and file that evidence through the program's evidence repository rather than inside the plan itself.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Verify closure separately rather than on the owner's assertion, and retest by the method that produced the finding. Where the fix changed an implementation, update the SSP through SSP Periodic Review and Revision. File closure evidence through Compliance Evidence Collection and Retention.

#### RK-1.8.4: POA&M Consistency Review

**Description:** Review open POA&M items with an AI assistant, and flag each item whose milestones, dates, or risk rating disagree with current scan results, with its closure evidence, or with related items, for its owner to correct.

**Control Type:** Process

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's CA-5 (partial) mapping for updating the plan from assessment and monitoring findings. Govern the assistant under AI Assistance in Security Functions. It is Level 3 because POA&M Milestone Monitoring and Status Reporting meets the obligation without it.

### RK-1.9: Emerging Technology Risk Assessment

**Description:** A technology reaches a program as a decision already made unless somebody was looking at it a year earlier. Watch the technologies plausibly heading for this program's estate, and assess what risk each would introduce and which of those risks the tailored control set could not cover before an adoption decision forces the question. Enter the findings into the risk register as owned entries, so a technology's exposures are visible alongside everything else the program is carrying rather than argued about at the point of purchase.

**NIST Control Mapping:** None

- **Declined:** No SP 800-53 Rev 5 control covers assessing a technology the program has not adopted, so this outcome is unmapped. Its exposures enter the register and are treated under cited outcomes. RA-3's elements are fully allocated, and a candidate outside the boundary is not a system in the RA-3 sense. PM-15 and PM-16 belong to the Threat Intelligence capability. SA-2 and SA-3 belong to Capability Gap Identification and Planning. SI-5 covers advisories, and a technology trend is not an SI-5 advisory.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** A candidate is assessed for wherever it would be fielded, and control-system and isolated cases fail most expensively.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** A candidate is assessed for whichever part of the estate it would land in.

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

**Supplemental Guidance:** Scope the watch list to what could plausibly reach this program. Use the program's own engineering roadmap and prototypes as the main input, since most new technology arrives from inside. It is Level 3 because no assessor requires a watch list.

#### RK-1.9.2: Technology Adoption Risk Assessment Process

**Description:** Assess each watch-list technology that reaches a serious adoption discussion for the exposures it would introduce, the controls the program would need before fielding it, and the exposures the existing tailored control set could not cover, and score the result on the program's risk methodology.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Focus on the control gap rather than the score, since uncovered risks need a design answer before purchase. Hand AI or ML candidates to AI/ML Use Case Inventory and AI/ML Vendor/Model Risk Assessment. Record an environment where the technology cannot be fielded as a scoped exclusion.

#### RK-1.9.3: Emerging Tech Risk Findings Integration into Risk Register

**Description:** Enter each assessed technology's material exposures into the risk register as owned entries carrying a treatment decision, so that an exposure identified before adoption stays visible after it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Enter findings through the sibling Risk Register Structure and Intake Process's named routes, scored on the same methodology as live risks. Close an entry for a declined technology with its reasoning rather than deleting it, since the question usually returns.

## RK-2: Threat Intelligence

Every risk figure the program produces rests on some picture of who would attack it and how. A program that has never written that picture down is carrying one anyway, assembled from whatever its engineers last happened to read. This capability makes that picture deliberate through three parts, namely the chartered function that produces it, the standing watch on the actors, campaigns, and tradecraft relevant to this mission and sector, and the two-way exchange with the sharing communities the program belongs to. What is built here is strategic rather than operational. The Operate pillar's Correlated Threat Detection and Analytics is where this output becomes alert context and indicator feeds.

### RK-2.1: Threat Intelligence Program

**Description:** A subscription is not a program, and a program that starts by buying feeds ends with more indicators than analysts and no statement of what any of it was for. Charter the threat intelligence function, stating the intelligence requirements the program actually has, the sources and feeds selected to answer each, and the analyst role accountable for turning what arrives into something actionable. Assess the function against a stated maturity model on a cadence, so that what began as a source list is periodically re-argued against the requirements it was meant to serve.

**NIST Control Mapping:**

- **PM-16 (partial):** Claimed by prior reservation from Correlated Threat Detection and Analytics for the threat awareness program itself, namely its requirements, sources, analysts, and maturity review. The sibling Indicator Sharing and Enrichment holds the sharing capability the control requires, and the two are tracked together.
- **Declined:** PM-16(1) belongs to the sibling Indicator Sharing and Enrichment. PM-15's contact is performed by that sibling and Threat Landscape Monitoring rather than by the charter. SI-5 is held by Correlated Threat Detection and Analytics and Vulnerability and Patch Management, since the charter chooses sources rather than receiving advisories. RA-10 belongs to the Enterprise Threat Hunting Program.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** Intelligence requirements cover the whole estate, and control-system and isolated ones are hardest to answer commercially.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** The charter's requirements cover the whole estate, not just what the feeds cover well.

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

**Supplemental Guidance:** This activity carries the program-implementation half of the outcome's PM-16 (partial) mapping. Write requirements before the source list, focusing on questions whose answer would change a decision. Review the recurring feed cost at renewal. The sources set here are the means for the sibling Threat Landscape Monitoring's RA-3(3) claim.

#### RK-2.1.2: Threat Intelligence Analyst Function/Roles Definition

**Description:** Define the analyst function by position rather than by name, stating who is accountable for producing the program's threat assessments, the skills and access the role requires, and whether the function is staffed internally, drawn from a parent organization, or bought as a service.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** In most programs this function is a fraction of one position, so state that plainly while keeping accountability with a named role. Where the function is bought or drawn from a parent organization, the program still owns requirements and tasking. Train the role through the Security Awareness and Training Program's role-based curriculum.

#### RK-2.1.3: Program Maturity Assessment and Periodic Review

**Description:** Assess the threat intelligence function against a stated maturity model on the program's cadence, scoring requirements coverage, source utility, analyst throughput, and whether anything the function produced changed a decision, and record the shortfalls as improvement items.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review dimension of the outcome's PM-16 (partial) mapping. Measure whether intelligence changed any detection, remediation order, or risk score, rather than reporting volume. Send shortfalls that represent real exposure to the sibling capability's Risk Register and Tracking. It is Level 3 because no assessor requires a maturity score.

### RK-2.2: Threat Landscape Monitoring

**Description:** The threat picture a program wrote at fielding describes an adversary that has since changed its tooling twice. Keep a standing watch on the actors and campaigns that plausibly target this mission and sector, and on the tactics, techniques, and procedures those actors are currently observed using. Weigh what each means for the controls this program has actually built rather than for the industry at large. Report the result to leadership and the risk function in terms of what should change, so the output is a decision input rather than a summary of the news.

**NIST Control Mapping:**

- **RA-3(3) (full):** The three activities determine the current threat environment on an ongoing basis, using the sources the sibling Threat Intelligence Program selects. No other outcome claims the enhancement.
- **PM-15 (partial):** Claimed for maintaining currency with security practices through community contact, which the tradecraft watch performs. The sibling Indicator Sharing and Enrichment holds the information-sharing purpose, and the Security Awareness and Training Program serves education. PM-15 has no enhancements in Rev 5.
- **Declined:** The RA-3 base stays with its existing holders, since threat context is an input to assessments rather than one. RA-3(2) belongs in the Risk Assessment Report (RAR) where a program has all-source access. RA-3(4) is out of SABER scope, since predictive analytics needs a dedicated analytic capability no program architecture defines. SI-5 is held by Correlated Threat Detection and Analytics and Vulnerability and Patch Management. SI-5(1) stays unclaimed because a leadership report is not an automated alert.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** Tradecraft is watched across the whole estate, including the control-system and isolated enclaves a threat picture often drops.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Techniques are mapped against everything the program built, not a subset.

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

**Supplemental Guidance:** This activity carries part of the outcome's RA-3(3) (full) mapping. Keep the tracked set short and relevant to this program. End each profile with observable expectations the Enterprise Threat Hunting Program can hunt from, and do not argue attribution.

#### RK-2.2.2: Emerging TTP (tactics, techniques, procedures) Monitoring

**Description:** Watch for tradecraft newly observed in the wild, map each technique against the controls and detections the program has actually built, and record the ones that would currently succeed as findings rather than as reading.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's RA-3(3) (full) mapping together with its PM-15 (partial) claim. Map techniques to a common taxonomy so each can be compared against existing coverage. Enter a technique that would currently succeed into the sibling capability's Risk Register and Tracking. Do not tune only for novelty, since most intrusions use old tradecraft.

#### RK-2.2.3: Threat Landscape Reporting to Leadership/Risk Function

**Description:** Issue a periodic threat landscape assessment to the steering committee, the ISSM, and the risk function, stating what changed since the last one, which of the program's controls the change bears on, and what it recommends be done differently.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Write the report against decisions rather than events. It supplies the threat context for the Risk Assessment Report (RAR) and informs the Enterprise Remediation Ranking Model. Track resulting decisions through Governance Decision/Action Item Tracking.

### RK-2.3: Indicator Sharing and Enrichment

**Description:** An indicator the program holds and never shares buys one detection, while an indicator it accepts without vetting buys a false positive at scale. Join the sharing organizations and information sharing and analysis centers the mission's sector and the program's sponsor support, and contribute back what the program's own detections and incidents produce under agreed handling rules. Vet what arrives for provenance, confidence, and relevance before any of it becomes detection content. Hand the surviving set to the Operate pillar in machine-readable form so that curation ends in a feed rather than a report.

**NIST Control Mapping:**

- **PM-16 (partial):** Claimed for the cross-organization information-sharing capability the control requires. The sibling Threat Intelligence Program holds the program itself, and the two are tracked together.
- **PM-16(1) (full):** The structured exchange and machine-readable hand-off are the automated sharing mechanisms, and no other outcome shares intelligence outside the program.
- **PM-15 (partial):** Claimed for sharing security information through institutionalized contact with selected groups. The sibling Threat Landscape Monitoring holds the currency purpose, and the Security Awareness and Training Program serves education. PM-15 has no enhancements in Rev 5.
- **Declined:** Internal indicator distribution belongs to Indicator of Compromise (IOC) Feed Management under SI-4(24) and SI-5, and alert-time context to Threat Intelligence Enrichment under SI-5. This outcome supplies the vetted indicators those mechanisms distribute.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** All apply, though in an air-gapped enclave exchange runs periodically through the approved transfer path under the PSO's release process.

**Affected Components:**

- **Self-Hosted Third-Party Application (COTS):** This is the exchange platform the participation activity stands up and curation runs on, while the surfaces indicators describe are cited by the outcomes that act on them.
- **Security Information and Event Management (SIEM) Platform:** The hand-off activity delivers the vetted set into this platform.
- **Cross-Domain/Boundary Transfer:** This applies only to the air-gapped case, where both directions run through the approved transfer path.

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

**Supplemental Guidance:** This activity carries the outcome's PM-15 (partial) mapping and part of its PM-16 (partial) and PM-16(1) (full) mappings. Contribute as well as consume. Settle handling rules, including any PSO release determination, before an indicator is queued. The exchange typically uses STIX and TAXII. It is not tagged Automate because the substance is membership and release discipline rather than transport.

#### RK-2.3.2: Strategic Indicator Curation and Quality Vetting

**Description:** Vet each candidate indicator for provenance, confidence, age, and relevance to the program's own estate before admitting it, and reject or down-confidence the ones whose only claim is that they appeared on a list.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's PM-16 (partial) mapping. Vet on provenance and relevance rather than volume. Assign confidence and expiry here, while Indicator of Compromise (IOC) Feed Management enforces aging under the CMP. It is not tagged Automate because it is analyst judgment.

#### RK-2.3.3: Indicator Hand-Off to Operate Pillar's IOC Feed Management

**Description:** Deliver the vetted indicator set to the Operate pillar's Indicator of Compromise (IOC) Feed Management in the structured, machine-readable form its ingestion path consumes, carrying each indicator's source, confidence, and expiry rather than the value alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's PM-16(1) (full) mapping. Ship source, confidence, and expiry with each indicator, typically as STIX over TAXII. In an air-gapped enclave delivery follows the approved transfer rotation, which is why the outcome cites Cross-Domain/Boundary Transfer.

## RK-3: Enterprise Risk Prioritization

Prioritization is where the program's risk work either becomes a schedule or stays an argument. This capability supplies the two determinations that decide the order in which work is actually done. The first is the ranking model that sequences remediation across teams competing for the same engineers and the same maintenance windows. The second is the business impact analysis that establishes what the mission loses when a given process stops. Other outcomes read both by name, since the plan of action and milestones uses the ranking and the Operate pillar's recovery objectives and incident prioritization use the impact figures. As a result, what is settled here is consulted far more often than it is revised.

### RK-3.1: Risk-Based Remediation Prioritization

**Description:** Every team in the program can produce a list of what it should fix first, and the lists will not agree, because each was ranked against its author's idea of what matters. Build the model that orders remediation work across the whole program. It starts each vulnerability from the remediation tier Vulnerability and Patch Management already assigned it, scores every other finding on the risk methodology and its tolerance band, and orders both by the mission criticality the business impact analysis established and the effort the fix requires. Run the cross-team workflow that applies it when two teams' work competes for one window. Recalibrate the model when its order stops matching what the program actually does, since a ranking that is routinely overridden has already been replaced by an unwritten one.

**NIST Control Mapping:**

- **PM-4 (partial):** Claimed by prior reservation for the organization-wide priorities for risk response, which the ranking model, workflow, and recalibration write down. The sibling Plan of Action and Milestones (POA&M) holds the rest of PM-4 and reviews against these priorities. PM-4 has no enhancements in SP 800-53 Rev 5.
- **Declined:** RA-7 belongs to outcomes that dispose of findings, and ordering work disposes of none. Holders of RA-7 slices include Vulnerability and Patch Management and the sibling Risk Acceptance Process, so claiming RA-7 here would misstate this outcome. PM-28 and PM-9 stay with the sibling Risk Appetite and Tolerance Definition and Risk Assessment Methodology. RA-5 stays with Vulnerability and Patch Management, whose ranking this model consumes. CA-5 remains with the sibling Plan of Action and Milestones (POA&M), since re-ranking reorders that plan.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** Remediation across these competes for the same engineers and maintenance windows.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** The model must price the outage window a routine fix costs in these environments.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** Findings on every class compete for one pool of engineers and maintenance windows.

**Security Impact:** Moderate, because the outcome changes the order in which exposures are closed rather than whether they are closed, though a program without it closes the cheap ones first by default.

#### RK-3.1.1: Enterprise Remediation Ranking Model

**Description:** Define the ranking function that orders remediation work across the program, starting each vulnerability from its remediation tier and every other finding from its risk score and tolerance band, then ordering by the mission criticality of the affected process and the effort the fix requires, and state how ties are broken.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-4 (partial) mapping. Take each vulnerability's tier from Risk-Based Prioritization Criteria, and do not weigh its exposure or its Known Exploited Vulnerabilities status again, since the tier already counts both. Take other findings' scores from Risk Assessment Methodology, bands from Risk Appetite and Tolerance Definition, and criticality from the sibling Business Impact Analysis (BIA). Include effort, and state the tie-break.

#### RK-3.1.2: Cross-Team Remediation Prioritization Workflow

**Description:** Run the recurring forum in which the ranked backlog is worked across teams, allocating the program's remediation capacity against the model's order and recording every deviation from it with the reason and the authority that approved it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Record every deviation from the model. Plan against real capacity. Resequencing moves milestone dates on the sibling Plan of Action and Milestones (POA&M) rather than creating a second schedule. Send a finding that cannot be sequenced to the sibling Risk Acceptance Process.

#### RK-3.1.3: Prioritization Periodic Recalibration

**Description:** Recalibrate the ranking model on a set cadence against what the program actually worked, adjusting the weights when the deviation record shows the model and the practice disagreeing consistently in the same direction.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Use the deviation log as input, since a consistent one-way override means a weight is wrong. Recalibrate whenever the methodology scales or tolerance bands change. Re-rank the existing backlog after a change so the queue holds one vintage of priority.

### RK-3.2: Business Impact Analysis (BIA)

**Description:** Availability arguments made during an outage are won by whoever is loudest, and the figures they produce are the ones the program is held to afterwards. Conduct the enterprise business impact analysis by defining the methodology and the impact ratings it produces, then working each system and mission-critical process through it. Establish what the mission loses per unit of downtime and per unit of redone work, and which dependencies that loss propagates through. Re-run it when the mission or its supporting systems change, since otherwise the impact figures behind the recovery objectives and response priorities describe a program that no longer exists.

**NIST Control Mapping:**

- **PM-11 (partial):** Claimed for defining mission and business processes with their protection needs, which the analysis does. AI/ML Use Case Inventory and the AI/ML Governance Review Board hold the other two elements. PM-11 has no enhancements in SP 800-53 Rev 5.
- **Declined:** RA-9 covers components rather than mission processes, and Asset Criticality and Business Impact Assessment plus the AI robustness outcomes already hold it. CP-2(8) belongs to the Contingency Plan (CP), which reads this outcome. CP-2(3) belongs to Recovery Objective Definition (RTO/RPO). RA-2 belongs to Security Categorization, which bounds this analysis.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** The analysis follows each mission process through every hosting model beneath it.
- **Cyber-Physical System (OT/ICS):** Control-system downtime tolerance is a safety question that is often left unstated.
- **Air-Gapped/Isolated:** The isolated enclave runs without most enterprise dependencies, so its figures cannot be inherited.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** The dependency chain runs through every class, and an omitted class surfaces later as an unrated dependency.

**Security Impact:** Moderate, because this outcome supplies the mission-consequence input that the recovery objectives, the incident prioritization, and the sibling ranking model each act on under their own ratings rather than enforcing anything itself.

#### RK-3.2.1: BIA Methodology Definition and Impact Ratings

**Description:** Define how business impact will be measured, fixing the consequence categories the analysis scores against, the time horizons over which loss is assessed, and how a scored process yields its recovery tier and its mission criticality, and record both against the asset register the recovery and response determinations already read.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's PM-11 (partial) mapping. Score against mission consequence rather than cost, asking what is lost after an hour, a day, and a week. The first intolerable horizon sets the recovery tier that RTO/RPO Determination per Recovery Tier reads, while mission criticality is the worse of that outage and what a wrong or compromised output would affect. Keep the two separate, since restoring sooner does not undo a wrong output, and share the mission criticality scale with Business Impact Classifications.

#### RK-3.2.2: BIA Execution per System/Mission-Critical Process

**Description:** Work each system and mission-critical process through the methodology with its mission owner, recording the essential functions it supports, the impact of its loss over each defined horizon, the upstream dependencies it cannot run without, and the recovery tier and mission criticality that result.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the substance of the outcome's PM-11 (partial) mapping. Trace derivative dependencies such as identity, network, and data pipelines, which owners usually omit. Interview the mission owner rather than the system owner, and avoid reducing the work to a survey.

#### RK-3.2.3: BIA Periodic Review and Update

**Description:** Re-run the analysis for an affected process whenever the mission it supports, the systems supporting it, or its dependencies change materially, and review the whole population on the program's cadence so that no rating is older than the estate it describes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the update dimension of the outcome's PM-11 (partial) mapping. Trigger review on mission changes, which no configuration process notices. When a tier moves, re-run Recovery Objective Definition (RTO/RPO), the Contingency Plan (CP), and Asset Criticality and Business Impact Assessment.

