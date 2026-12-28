# CO: Compliance

Compliance continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to show that requirements are met on an ongoing basis. It produces the evidentiary record that the design decisions made across Protect, Operate, and the rest of Manage are implemented and working as intended. The focus area covers four capabilities. First, regulatory and framework compliance maps external obligations such as CNSSI 1253, DFARS, and CMMC to controls, and it runs automated technical control monitoring alongside evidence collection and retention. Second, the continuous monitoring program maintains the ConMon plan, the formal control assessment cadence, and the security control assessments that feed the authorization's posture. Third, audit management coordinates internal and external audits and tracks their findings to closure. Fourth, privacy compliance adds program-level privacy management and privacy impact assessments that complement the Artificial Intelligence focus area's technical privacy controls. Ultimately, these capabilities keep the program's compliance state current between formal assessments rather than rebuilding it only when an audit arrives.

## CO-1: Regulatory and Framework Compliance

Regulatory and Framework Compliance answers the questions an external party asks, which are almost never phrased in the vocabulary of the tailored control baseline. It establishes which statutes, acquisition rules, and frameworks actually bind the program and what each one demands. It also keeps a running technical picture of whether the baselines beneath those demands still hold across the estate, and it retains the artifacts that let any of it be shown rather than asserted. The capability builds no protection of its own. Instead, it adds the ability to answer for protections built elsewhere, on someone else's schedule and in someone else's terms.

### CO-1.1: Regulatory Compliance Mapping

**Description:** An assessor asks whether a control works and a contracting officer asks whether a clause is met, and the two questions are answered out of different documents. Determine which statutes, acquisition regulations, and frameworks bind the program and on what authority each one binds it, break each into discrete requirements, and map every requirement to the outcomes that satisfy it. Record whatever nothing satisfies as an owned gap. Keep the register current as instruments are revised, since the obligations most likely to change reach the program through a contract modification rather than through anything it goes looking for.

**NIST Control Mapping:** None

- **Declined:** No SP 800-53 Rev 5 control takes conformance to an obligation outside the catalog as its subject, which is why AI/ML Regulatory Mapping declined every control it examined. PM-1 is not reopened, since its clauses already split across Security Policy Framework and two other outcomes. CA-1 stays with Security Policy Framework, and this outcome writes no assessment procedure. CA-2 and its three enhancements are reserved for Control Assessment Scheduling and Security Control Assessment, since a crosswalk is not an assessment result. SI-5 covers vulnerability advisories, and a revised acquisition rule is not one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** an obligation attaches to the program rather than to a surface, and every enclave sits inside the boundary the question is asked about.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** the instrument binds the program as a whole, so a register scoped to part of the estate answers only for that part.

**Security Impact:** Moderate, above the Low that AI/ML Regulatory Mapping rated itself, because an unmet obligation in this population carries a consequence its AI-specific sibling does not yet carry, namely a contract clause the program cannot demonstrate compliance with and that is enforceable against the program directly. That outcome's reasoning still holds here, since the substantive protections these requirements call for are implemented by outcomes elsewhere that carry their own ratings.

#### CO-1.1.1: Regulatory/Framework Requirement Inventory

**Description:** Identify every statutory, contractual, and framework obligation the program is bound by, recording for each one the instrument, the authority or contract clause that binds the program to it, and the part of the program it reaches.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The basis matters as much as the instrument, since a voluntarily adopted framework and a flowed-down contract clause call for different responses to the same unmet requirement. The instruments most often missed arrive by flow-down, so read the contract file and the subcontract terms that Contract Security Requirements maintains alongside the published sources. Record which holding, such as CUI, export-controlled data, or personal information, triggers which instrument so the inventory can be re-derived when holdings change.

#### CO-1.1.2: Requirement-to-Control Mapping and Gap Analysis

**Description:** Decompose each inventoried instrument into discrete testable requirements, map every requirement to the outcomes and control implementations that satisfy it, and record each requirement nothing satisfies as a gap with a named owner and a route to closure.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Decompose to the requirement rather than to a framework's top-level focus area, since a crosswalk drawn at that altitude reads as coverage it does not prove. Map to the outcome and control identifier the Security Controls Traceability Matrix (SCTM) already carries rather than restating implementations. The register also absorbs the AI-specific rows from Control-to-Requirement Traceability Maintenance, so carry the source instrument on every row. A gap with no owning outcome goes on the Plan of Action and Milestones (POA&M).

#### CO-1.1.3: Regulatory Landscape Monitoring and Update Process

**Description:** Assign a named position to watch the statutory, acquisition, and framework landscape that binds the program, and re-run the inventory and gap analysis whenever an instrument is revised, a new clause is flowed down, or the program takes on a holding or mission that brings it into scope of requirements that did not previously apply.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Run this watch and its AI/ML Regulatory Mapping counterpart as one function with two subject lists, since the same person usually notices both kinds of change. The trigger that produces the most missed obligations is a contract modification adding a clause, so the watch covers the contract file and not only the standards bodies. Where a revision changes an existing requirement, re-run as a diff against the current register, which keeps a quarterly cadence affordable.

### CO-1.2: Automated Technical Control Compliance Monitoring

**Description:** Every technical baseline in the program is already evaluated by something, yet no one place says whether the estate as a whole is holding. Schedule the STIG and benchmark evaluations across the endpoint, compute, storage, platform-service, application, and control-system surfaces, and pull their machine-readable results into a single compliance status view. Alert when a surface moves away from the posture it last reported, and carry each non-compliant finding through to a recorded disposition without opening a second plan of action beside the program's own.

**NIST Control Mapping:**

- **CA-7(6) (partial):** claimed for keeping technical control monitoring results accurate, current, and available through automated scheduling, consolidation, and a staleness signal. The Application focus area's Compliance Evidence Collection Automation holds the rest of the enhancement for its own evidence artifacts, and the two are tracked jointly.
- **Declined:** CM-6, CM-6(1), and CM-6(2) are not reopened, since Device Compliance, the configuration monitoring outcomes, and others already set and check those settings, and this outcome only consumes their results. CA-7 at the base is held in slices by other outcomes, with its strategy elements reserved for the Continuous Monitoring Plan (ConMon), so the scheduling activity follows the ConMon cadence. CA-7(1) goes with the assessor-selection element reserved for Control Assessment Scheduling and Security Control Assessment, alongside CA-2 and its three enhancements. CA-7(3) is trend analysis, held by STIG Risk Tracking and the ConMon. CA-7(5) covers determinations about results, which belong to the sibling capability. CA-5 and PM-4 remain the Plan of Action and Milestones (POA&M)'s, so remediation binds to existing POA&M items.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a STIG or benchmark evaluation runs wherever the program operates, and an isolated enclave's results arrive by transfer rather than being exempted.
- **Cyber-Physical System (OT/ICS):** included on the union rule because OT Baseline Configuration Drift Detection produces a result this view aggregates, though no automated correction follows from it.

**Affected Components:**

- **Compute, Database Service, Object/File Storage:** the server, storage, and platform-service classes whose configuration monitoring evaluations this view schedules and consolidates.
- **Network Infrastructure:** cited at the bare category because a device baseline reaches the whole network estate.
- **Directory/Platform Core Infrastructure:** a benchmark evaluates the directory and identity provider infrastructure itself, while the functions built on it are examined by process.
- **Managed Device (Laptop/Desktop), Mobile Device:** the UEM-managed device fleet Device Compliance evaluates.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the application build that ASD STIG Compliance checks, plus self-hosted COTS products evaluated against their own benchmarks.
- **Industrial Controller/SCADA, Legacy IT (Unpatchable, Non-Industrial):** the two classes OT Baseline Configuration Drift Detection produces a result for.
- **AI/ML System:** omitted, since a model artifact has no STIG or benchmark, and Model Drift Detection and Alerting covers model posture.

**Security Impact:** Moderate rather than High, because the technical checks themselves are implemented and rated at their source outcomes and each alerts locally. What goes uncompensated without this outcome is the program's ability to see that a surface has stopped reporting at all, which is the one failure a per-scanner view is structurally unable to show.

#### CO-1.2.1: Technical Control Compliance Status Aggregation and Scheduling

**Description:** Set the running order and frequency of the program's STIG and benchmark evaluations against the cadence the ConMon fixes, and ingest each evaluation's machine-readable output into a single compliance status store keyed to the asset and the baseline it was checked against.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the currency and availability dimensions of the outcome's CA-7(6) (partial) mapping. Ingest the machine-readable output rather than a rendered report, since the raw result carries the rule identifiers later comparison depends on. Flag any asset that has not reported inside its expected window, because a scanner that silently stopped covering a subnet otherwise produces a clean view.

#### CO-1.2.2: Compliance Drift Detection and Alerting

**Description:** Compare each incoming evaluation against the asset's last accepted state and alert the accountable owner when a rule that previously passed now fails, or when a newly covered rule fails on its first evaluation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the accuracy dimension of the outcome's CA-7(6) (partial) mapping. Alert on the transition rather than the standing state, so long-accepted deviations do not bury the one that changed. Route the alert to the asset owner rather than the compliance function. The OT/ICS case ends at the alert, with no automated correction.

#### CO-1.2.3: Non-Compliant Finding Remediation Tracking

**Description:** Track every non-compliant finding to a disposition of fixed, deviated, or accepted, and bind any finding that will not close inside the program's remediation window to the POA&M item that owns it rather than opening a milestone here.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity builds no second plan of action. The Plan of Action and Milestones (POA&M) holds the corrective action and closure, and this activity binds findings from surfaces STIG Risk Tracking does not cover. Record whether a finding closed by a fix or by an approved deviation granted through Policy Exception Management. An OT finding usually disposes as a tracked deviation with a compensating control, since its change window is a plant outage.

### CO-1.3: Compliance Evidence Collection and Retention

**Description:** Evidence that lives only in the tool that produced it is evidence the program will regenerate under time pressure and present as though it had been held all along. Stand up the program-level repository that receives the pillars' evidence feeds, and hold each artifact for the period its record class actually owes. Check the collection for the gaps and stale artifacts an assessor would otherwise find first, then publish the resulting posture so control status, audit findings, and POA&M aging are read from one place rather than assembled per audience.

**NIST Control Mapping:**

- **SI-12 (partial):** claimed for retaining the program's compliance and assessment evidence, such as assessment reports, scan results, attestations, POA&M history, and audit artifacts, a population no other outcome holds. Policy Lifecycle Management, the Data Management Plan (DMP), and others declined it and named this outcome for program records. The base is cited because SI-12(1), SI-12(2), and SI-12(3) address personal information and disposal techniques, held by the DMP, Inference-Time PII Handling, and Media Sanitization and Destruction Procedures.
- **PM-6 (partial):** claimed for the dashboard activity, which Security Governance and Steering Committee and other outcomes named as the control-level feeder view. The claims are disjoint by population and tracked together, and PM-6 has no enhancements in Rev 5.
- **Declined:** AU-11 and AU-11(1) are held in full by Log Retention Strategy over the audit record estate, which is a different store from this evidence repository. CA-7(6) belongs to the sibling Automated Technical Control Compliance Monitoring, which left only the retention half, the SI-12 claim above, to this outcome. CA-2 and its enhancements are reserved for Control Assessment Scheduling and Security Control Assessment. AU-9 is not reopened, since Audit Log Integrity Protection holds it for the audit record estate.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the repository retains evidence from every environment inside the boundary, an isolated enclave's artifacts included.
- **Cyber-Physical System (OT/ICS):** included because control-system evidence is retained here on the same terms, though it is entered by hand rather than received on a feed.

**Affected Components:**

- **Backup/Archive Repository:** the evidence store itself, since the surfaces the evidence describes are represented by the outcomes whose controls it answers for.
- **CI/CD Pipeline:** the feeds delivering artifacts into the repository, carried on the union rule for the collection activity alone, since control-system evidence arrives by hand.
- **First-Party/Custom Application Code:** the compliance posture dashboard and the repository front end built over the store.
- **Virtual Machine/Server, Serverless/Platform Service:** the server or platform service hosting the repository and that front end.

**Security Impact:** Moderate, since the controls this evidence describes are implemented and rated elsewhere. What is lost without this outcome is the ability to demonstrate that they operated across the period assessed, which turns a satisfied control into an undetermined one at exactly the moment the determination matters.

#### CO-1.3.1: Evidence Collection Automation (per control/assessment cycle)

**Description:** Receive each pillar's evidence feed into the program repository as artifacts are produced, tagging every artifact with the control it supports, the assessment cycle it falls in, and the system state it describes.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is unrelated to the identically named Response focus area activity, which captures forensic artifacts off a compromised system. Receive evidence from pipelines that already produce it, such as the Evidence Export Pipeline, rather than re-collecting it and creating two copies with two timestamps. Artifacts captured at production time show a control operated across the period, while a set regenerated before an assessment shows only that the tool still runs. Control-system evidence is entered by hand.

#### CO-1.3.2: Evidence Repository Management and Retention Policy Enforcement

**Description:** Operate the evidence repository under access control, immutability, and versioning appropriate to the classifications it holds, and enforce a retention period per evidence class that meets the longest obligation the requirement register carries for it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-12 (partial) mapping. Set retention from the longest applicable obligation in Regulatory Compliance Mapping's register rather than from the assessment cycle, since contract clauses often outlive the authorization. Keep the store append-only for artifacts and versioned for records that legitimately change, such as POA&M status history. Make disposition a deliberate, recorded action rather than a silent platform expiry.

#### CO-1.3.3: Evidence Completeness/Quality Validation

**Description:** Check the collected set against the controls the assessment cycle covers, flagging every control with no artifact, every artifact past the validity window its producing cadence implies, and every artifact that does not actually show what it is tagged as showing.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Report a control with no artifact and one with a stale artifact separately, since the first is a collection gap and the second is a cadence problem. The quality check is human, which is why Control Type is Process, because automation can confirm a screenshot exists but not that it shows the required setting. Run the check ahead of the cycle Control Assessment Scheduling sets, since a gap found a quarter early is a task rather than a finding.

#### CO-1.3.4: Compliance Posture Dashboard

**Description:** Build a view that shows each control's current status alongside the age of its supporting evidence, open audit findings by source and severity, and POA&M items aging against their milestone dates, refreshing it from the repository and the registers rather than assembling it ahead of each review.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-6 (partial) mapping. It feeds Security Program Metrics/Posture Dashboard for Leadership Reporting rather than duplicating it. Lead with control status read against evidence age, since a control reported satisfied on eleven-month-old evidence is the row an assessor opens first. Read audit findings from Internal Audit Program and External Audit Coordination rather than re-tracking them.

#### CO-1.3.5: AI-Assisted Evidence-to-Control Mapping

**Description:** Propose which controls each new evidence artifact supports with an AI assistant, and flag each control with no current evidence, for the assessor to confirm before either is recorded.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it supports Evidence Completeness/Quality Validation. Govern the assistant under AI Assistance in Security Functions, which keeps the assessor as the one who records the mapping. It is Level 3 because the evidence collection activities meet the obligation without it.

## CO-2: Continuous Monitoring Program

Continuous Monitoring Program settles how long a control determination stays true and what the program does when it stops being true. It fixes what is watched, how often, and who may reach a determination about it, and it then runs the security control assessments, the first before the initial authorization and each later one on the cadence the plan sets. Where the sibling capability watches technical baselines continuously and by machine, this one governs the human assessment process those results feed. The plan it produces is also the document every other monitoring outcome in the framework sets its cadence against rather than choosing one of its own. Unlike the other diagrams in this document set, the continuous monitoring cycle diagram below is drawn as a closed loop rather than a line with a dashed feedback edge, since there is no first or last stage here, only a cadence that keeps running:

```mermaid
%%| label: fig-conmon-cycle
%%| caption: Figure 13-1: Continuous Monitoring Cycle
flowchart TB
    PLAN["Continuous Monitoring<br/>Plan (ConMon)<br/>CO-2.1"] --> SCHED["Control Assessment<br/>Scheduling<br/>CO-2.2"]
    SCHED --> REVIEW["Security Control Assessment<br/>CO-2.3"]
    REVIEW --> PLAN
```

### CO-2.1: Continuous Monitoring Plan (ConMon)

**Description:** A monitoring program with no written strategy is a set of tools each reporting on its own schedule to nobody in particular. Author the plan that names the metrics the program will monitor, fixes how often each is monitored and how often each control's effectiveness is assessed, states who receives the resulting security status and how often, and documents the procedures the assessment and monitoring functions run under. Secure the authorizing official's approval of it. Then revise it against the empirical record of what the monitoring actually produced, tightening a cadence where findings cluster and relaxing one where successive clean results say it can be relaxed.

**NIST Control Mapping:**

- **CA-1 (partial):** claimed for the procedures dimension of the assessment, authorization, and monitoring family, which Security Policy Framework left to this plan. It follows the plan-type pattern that pairs AC-1 with the AMP, CM-1 with the CMP, SC-1 with the KMP, IR-1 with the IRP, and CP-1 with the CP. The assessment cadence is documented here, so Control Assessment Scheduling opens no separate CA-1 claim. Authorization to Operate (ATO) Process holds the authorization-procedures dimension, and the review and designated-official clauses are held by Policy Lifecycle Management and Security Roles and Responsibilities.
- **CA-7 (partial):** claimed for developing the continuous monitoring strategy, its metrics, and its monitoring and assessment frequencies, as reserved by Ongoing Authorization and two other outcomes. The ongoing-assessment and monitoring elements are held as partial slices by AMP Compliance Verification and other outcomes. This outcome tells those monitors how often to run rather than acting as another one.
- **CA-7(3) (partial):** claimed for trend analysis over the program's monitoring results as a whole, deciding whether frequencies, metrics, or activity types should change. STIG Risk Tracking holds the application-layer finding slice, and the two are tracked jointly.
- **PM-31 (partial):** claimed as the organization-level twin of CA-7 for the same three elements plus program-level status reporting. The ongoing-monitoring, correlation, and response clauses are performed by the outcomes this plan directs, so the claim stays partial. PM-31 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CA-7(4) is Architecture Risk Tracking's, and CA-7(6) is split between Compliance Evidence Collection Automation and Automated Technical Control Compliance Monitoring. CA-7(1) is Control Assessment Scheduling's and CA-7(5) is Security Control Assessment's, since the plan neither employs an assessor nor reaches a finding. CA-2 is split between the Security Assessment Plan, the Security Assessment Report (SAR), and the two sibling outcomes below. CA-6 is held by Ongoing Authorization and Authorization to Operate (ATO) Process, which also declined CA-6(1) and CA-6(2). CA-5 and PM-4 remain the Plan of Action and Milestones (POA&M)'s.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the plan fixes the monitoring cadence for the whole authorization boundary, most of which sits in the enterprise IT estate.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed so the control-system and isolated enclaves do not set their own monitoring frequencies.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** the cadence governs monitoring across the whole boundary.
- **AI/ML System, OT/ICS Device:** named explicitly because a plan written around conventional IT would otherwise leave these estates to set their own frequencies.

**Security Impact:** Moderate, because the monitoring tools keep running and alerting without it, and what is lost is the agreed cadence and reporting line that would show the authorizing official whether that monitoring is enough.

#### CO-2.1.1: ConMon Development and Authoring

**Description:** Author the continuous monitoring plan, naming the metrics the program will monitor, how often each is monitored and how often each control family's effectiveness is assessed, who receives security status reporting and on what cadence, and the procedures the program's assessment and monitoring functions run under.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the strategy, metric, and frequency elements of the outcome's CA-7 (partial) and PM-31 (partial) mappings and the whole of its CA-1 (partial) claim. Choose a metric only if a decision changes when it moves. Tier assessment frequencies by how fast each control decays rather than spreading them evenly across a calendar. Write frequencies precisely enough that Automated Technical Control Compliance Monitoring and Control Assessment Scheduling can build their schedules from them without interpretation.

#### CO-2.1.2: ConMon Review and Approval

**Description:** Circulate the plan to the ISSM and the system owner for review and obtain the authorizing official's approval of it, recording the approved monitoring and assessment frequencies as the cadence every dependent outcome schedules against.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** AO approval makes a frequency binding rather than aspirational. Raise any cadence the program cannot resource before approval, since an agreed quarterly check is a decision while a monthly one performed twice a year is a finding. Approval also fixes the cadence the sibling revision activity runs on.

#### CO-2.1.3: ConMon Periodic Review and Revision

**Description:** Revise the plan on the cadence its approval fixed and whenever the accumulated monitoring record shows that a frequency, metric, or type of monitoring activity is producing findings nobody acts on or missing findings the program discovers by other means, then re-approve the revised cadence.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7(3) (partial) mapping, covering monitoring results as a whole rather than the application-layer population STIG Risk Tracking holds. Revise downward as readily as upward, since several clean cycles justify relaxing a frequency. The most useful input is a finding learned from an audit, an incident, or a vendor notice, which shows a metric or activity type is missing. It is Level 2 because the CA-7(3) trend analysis it applies sits outside the baselines.

### CO-2.2: Control Assessment Scheduling

**Description:** Assessing every control every year is a schedule no program keeps, and assessing whichever controls are convenient is not a schedule at all. Lay out the calendar that places each control family into a frequency tier the ConMon's approved cadence allows, and name the assessor or assessment team for each cycle along with the independence that cycle requires. Track completion so a slipped cycle surfaces before an authorization decision depends on it. Where an external organization has already assessed a control to requirements the program accepts, leverage that result instead of scheduling a duplicate assessment.

**NIST Control Mapping:**

- **CA-2 (partial):** claimed for selecting the assessor or assessment team. The control is split four ways, with Security Assessment Plan holding plan development, Security Assessment Report (SAR) holding reporting, and Security Control Assessment holding the assessment itself. All four claims are partial, so treat CA-2 as satisfied only when all four are built. Earlier outcomes such as Zero Trust Maturity Assessment and Roadmap declined CA-2 in favor of this outcome and Security Control Assessment.
- **CA-2(1) (full):** employing independent assessors, claimed in full because nothing else in the framework employs an assessor.
- **CA-2(3) (full):** leveraging external assessment results that meet the program's acceptance requirements, claimed in full because nothing else decides whether an external result substitutes for the program's own.
- **CA-7(1) (full):** employing independent assessors for ongoing monitoring, taken from Automated Technical Control Compliance Monitoring. The assignment activity names assessors for every cycle, including each security control assessment's, so the enhancement is not split.
- **Declined:** CA-2(2) is left to Security Control Assessment, since choosing which forms of assessment to include is that outcome's methodology decision. CA-7 at the base is the Continuous Monitoring Plan (ConMon)'s, and this outcome only turns its frequencies into dated cycles. CA-1 is discharged at the ConMon, where the calendar is documented as a procedure. CA-5 and PM-4 remain the Plan of Action and Milestones (POA&M)'s.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the calendar covers the whole tailored control set wherever the program operates.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed because a schedule that omits these enclaves produces a completion report the AO reads as covering them.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** the tailored control set the calendar schedules spans the whole boundary.
- **AI/ML System, OT/ICS Device:** named explicitly because a conventionally scoped calendar is most likely to leave these estates' controls unscheduled.

**Security Impact:** Moderate, since the controls themselves keep operating and continuous monitoring partially compensates. However, a slipped or unscheduled assessment cycle leaves controls with no recent determination when an authorization decision depends on them.

#### CO-2.2.1: Control Assessment Calendar/Cadence Definition

**Description:** Place every control in the tailored set into a frequency tier and lay the tiers onto a dated calendar, giving each control family a cycle that the ConMon's approved assessment frequencies allow rather than one chosen here.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Draw the control list from the Security Controls Traceability Matrix (SCTM) rather than restating it, so the calendar never drifts from what the AO tailored. Tier by how quickly a control decays and what its failure costs, since a calendar with everything on an annual cycle is not a schedule. Each cycle runs against the Security Assessment Plan, so this activity sets the sequence and dates rather than the procedures.

#### CO-2.2.2: Assessor Assignment and Coordination

**Description:** Name the assessor or assessment team for each scheduled cycle, determine the independence that cycle requires, and coordinate access, scheduling, and any external organization's assessment results the program will leverage instead of assessing a control itself.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-2 (partial), CA-2(1) (full), CA-2(3) (full), and CA-7(1) (full) mappings in full. Independence depends on the reporting line, so record that an assessor does not report to the system owner being assessed. Settle in advance what a leveraged external assessment must contain and how recent it must be, which applies to the inherited and common controls the SCTM records. An engaged independent assessor develops the assessment plan on the SCA's behalf.

#### CO-2.2.3: Assessment Completion Tracking and Reporting

**Description:** Track each scheduled cycle from assignment through to a delivered determination, and report cycles completed, slipped, and not started against the calendar so a control that has gone unassessed past its tier's interval is visible as a finding rather than as a blank.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Surface any control whose last determination has aged past its tier's interval, since a determination without a date reads like one reached last week. Show it on the Compliance Posture Dashboard rather than a separate tracker. The determinations themselves are delivered through the Security Assessment Report (SAR), while this activity reports only whether each cycle ran.

### CO-2.3: Security Control Assessment

**Description:** Before the first authorization, once a year after it, on each cycle Control Assessment Scheduling sets, and after any change the Security Impact Analysis (SIA) sends to assessment, the program owes an answer to whether its controls are implemented correctly, operating as intended, and producing the intended outcome across the whole boundary. The SCA, or the assessor Control Assessment Scheduling assigns, performs each assessment against the approved Security Assessment Plan, while the PMO ISSE supplies evidence and access. Define each assessment's scope and methodology, document a determination and its evidence for every control in scope, including whether implementations are consistent across the estate, and route what it finds into the register and plan of action the program already keeps. Keep it distinct from the Audit Management capability's Internal Audit Program, which examines whether the program follows its own processes while this outcome determines whether the tailored controls are effective, since merging the two yields one exercise that answers neither question completely.

**NIST Control Mapping:**

- **CA-2 (partial):** claimed for assessing the controls, initially and then annually, to determine whether they are implemented correctly, operating as intended, and producing the desired outcome. Security Assessment Plan, Security Assessment Report (SAR), and Control Assessment Scheduling hold the other three elements. Findings are reported through the SAR rather than a second report format.
- **CA-2(2) (full):** including specialized forms of assessment, such as vulnerability scanning and malicious user testing, in the control assessment at a defined frequency. Red Teaming and Adversary Emulation and Detection Validation declined it in favor of this outcome, whose scope activity decides which of their techniques each assessment includes.
- **CA-7(5) (full):** validating that policies are established and controls operate consistently, taken from Automated Technical Control Compliance Monitoring. It is full because that outcome's view is only an input, and nothing else asks whether a control is implemented consistently across enclaves.
- **Declined:** CA-7 at the base belongs to the Continuous Monitoring Plan (ConMon), and CA-7(1) to Control Assessment Scheduling. CA-7(3) is split between the ConMon and STIG Risk Tracking, CA-7(4) is Architecture Risk Tracking's, and CA-7(6) is split between Compliance Evidence Collection Automation and Automated Technical Control Compliance Monitoring. CA-6 is held by Authorization to Operate (ATO) Process and Ongoing Authorization, which declined CA-6(1) and CA-6(2). CA-5 and PM-4 remain the Plan of Action and Milestones (POA&M)'s, so the integration activity opens items there.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the determination covers the whole authorization boundary, most of which sits in the enterprise estate.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed because a cycle that omits these enclaves produces a determination the AO reads as covering them.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** each determination covers the whole boundary, not just the parts that got looked at.
- **AI/ML System, OT/ICS Device:** named explicitly because a whole-boundary cycle is most likely to omit these estates silently.

**Security Impact:** Moderate, because automated compliance monitoring and internal audit partially compensate. Without this assessment, however, drift across the whole boundary goes unexamined until it has already broken a control.

#### CO-2.3.1: Assessment Scope and Methodology Definition

**Description:** Fix which controls each assessment covers, whether initial, annual, or change-driven, which examine, interview, and test methods determine effectiveness for each, and which specialized forms of assessment it includes, such as vulnerability scanning, malicious user testing, and insider threat assessment.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the scope element of the outcome's CA-2 (partial) mapping and the selection half of its CA-2(2) (full) mapping, and it defines the actions its CA-7(5) (full) mapping employs. Take the standing procedures from the Security Assessment Plan, and feed any defect back through that plan's revision activity. State any surface that cannot be assessed in the window, since an unstated omission reads as coverage. Choose specialized forms against the program's actual threat picture rather than including all of them.

#### CO-2.3.2: Assessment Execution and Findings Documentation

**Description:** Execute each assessment against the defined scope, recording for every control in scope a determination of whether it is implemented correctly, operating as intended, and producing the intended outcome, along with the evidence examined and the specific weakness behind any determination other than satisfied.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the assess-the-controls element of the outcome's CA-2 (partial) mapping, the execution half of its CA-2(2) (full) mapping, and the performing half of its CA-7(5) (full) mapping. Reach the consistency determination by comparing implementations across enclaves rather than assessing each in isolation. Record a determination for every control in scope, including satisfied ones, so the record demonstrates coverage. Recurring cost is High because assessment labor is usually the program's largest recurring compliance expense.

#### CO-2.3.3: Assessment Findings Integration into Risk Register/POA&M

**Description:** Open a POA&M item for every weakness the assessment recorded that the program intends to remediate and a risk register entry for every one it intends to carry, linking each back to the determination it came from rather than restating it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity creates no second plan of action or register. Remediated findings become Plan of Action and Milestones (POA&M) items, and carried exposures go to Risk Register and Tracking. The point is that no weakness ends up with neither an item nor an acceptance. Accept a carried exposure through the Risk Acceptance Process so it inherits an expiration date.

## CO-3: Audit Management

Audit Management is how the program handles being examined, whether it arranged the examination itself or an outside body did. It has two halves. The first runs the program's own periodic check on whether the processes it has written down are the processes people actually follow, which is a question no control assessment asks directly and no process owner reliably asks about their own work. The second receives an outside body's audit, assembles what that body asks for from evidence the program already holds, and carries what it finds through to closure. Neither half keeps its own population of findings. Instead, both feed the registers and the plan of action the rest of the pillar already maintains, so an audit finding competes for remediation attention on the same terms as every other exposure.

### CO-3.1: Internal Audit Program

**Description:** A plan approved two years ago and never opened since is indistinguishable at rest from one the program runs to the letter. Charter an internal audit function independent enough to examine whether the program's plans, procedures, and governance activities are executed as written. Run it on a scope and cadence that reach every process the program owes rather than only those with a convenient trail to follow, and record each divergence between documented process and observed practice as a finding. Verify remediation by re-examining the process rather than by accepting the owner's account that it has changed.

**NIST Control Mapping:**

- **PM-14 (full):** claimed because the control's subject is a process ensuring that security and privacy testing, training, and monitoring plans are developed, maintained, executed, and reviewed against the risk management strategy, which is what an audit does. The plans themselves keep their own citations, such as the ConMon's CA-7 and the AT-2, AT-3, AT-4, IR-3, and CP-4 holders. It is full because nothing else oversees the plan population as a whole. The outcome reviews against Risk Assessment Methodology and Risk-Based Remediation Prioritization rather than setting them. PM-14 has no enhancements in SP 800-53 Rev 5.
- **Declined:** Security Control Assessment asks whether controls work, while this outcome asks whether the program follows its own documents, and the two fail independently. CA-2 is split across Security Assessment Plan, Security Assessment Report (SAR), Control Assessment Scheduling, and Security Control Assessment. CA-2(1) and CA-2(3) are held full at Control Assessment Scheduling and CA-2(2) at Security Control Assessment. CA-7 and its enhancements are already placed, and an audit examines conduct rather than control state. The AU family covers system audit records, which an audit engagement reads as evidence rather than produces. CA-5 and PM-4 remain the Plan of Action and Milestones (POA&M)'s. PM-1 and CA-1 stay with Security Policy Framework and Policy Lifecycle Management, so an outdated policy finding routes to them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** process adherence covers the whole boundary, so the audit follows the program wherever it runs.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** these are the enclaves an audit most often skips and where undocumented local practice accumulates.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** the plans and procedures the audit examines govern the whole estate.
- **AI/ML System, OT/ICS Device:** named explicitly because their procedures are most often improvised locally and least often examined.

**Security Impact:** Moderate, because every process this outcome examines is built, rated, and separately assessed elsewhere. What goes uncompensated without it is the drift between the documented program and the operating one, which the annual control assessment catches only where that drift has already broken a control.

#### CO-3.1.1: Internal Audit Charter and Scope Definition

**Description:** Charter the internal audit function, fixing its authority to examine any process in the program, the reporting line that keeps it independent of the processes it audits, the population of plans and procedures inside its scope, and the criteria for recording a divergence from documented process as a finding.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the implement-a-process element of the outcome's PM-14 (full) mapping. Independence depends on the reporting line, so an ISSM auditing plans the ISSM wrote is a self-review. Name each plan and procedure in scope along with its owning position, rather than describing a category. State in advance which evidence decides whether a skipped step is a finding or an outdated document.

#### CO-3.1.2: Audit Schedule/Cadence and Execution

**Description:** Lay out the audit schedule against the ConMon's approved cadence and the risk the program's remediation priorities attach to each process, then execute each engagement by comparing the documented process against the records it should have produced, the system state it should have left, and the accounts of the people who perform it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the developed-and-maintained and continue-to-be-executed determinations of the outcome's PM-14 (full) mapping and its review-for-consistency element. Review each plan against Risk Assessment Methodology, Risk Appetite and Tolerance Definition, and Risk-Based Remediation Prioritization. Interview the people who perform a process rather than its owners, since that is where practice diverges. Schedule by risk rather than rotating evenly, reaching first the processes whose failure would go unnoticed until an incident.

#### CO-3.1.3: Audit Findings Tracking and Remediation Verification

**Description:** Track every audit finding to a disposition and verify remediation by re-examining the process itself rather than by accepting the owner's account, opening a POA&M item for any finding that will not close inside the program's remediation window.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity builds no second plan of action. Findings go to the Plan of Action and Milestones (POA&M) or Risk Register and Tracking and display on the Compliance Posture Dashboard. Close a finding only after re-examination shows changed practice, since an updated document alone changes nothing. A kept divergence is resolved by amending the document through Policy Lifecycle Management or by a bounded deviation through Policy Exception Management, never by rewriting the standard inside the audit report.

#### CO-3.1.4: Internal Audit Charter Periodic Review and Revision

**Description:** Review the internal audit charter on the program's defined cadence and whenever the audit function's mandate or the program's organizational structure changes, updating its scope, its independence and reporting-line arrangement, and its finding criteria to match.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control claim, since the sibling activities already discharge PM-14, and PM-1 and CA-1 were declined at the outcome level. It audits the charter itself, the one document nothing else checks for currency. Revisit the independence and reporting-line arrangement first, since growth or reorganization most often erodes it. Feed revisions into the schedule and finding criteria the sibling activities use.

### CO-3.2: External Audit Coordination

**Description:** An audit notice arrives with a deadline already attached, and a program that begins organizing at that point argues its own scope from the back foot. Establish the intake path that routes an external audit request or notification to a named position for triage by requesting body, authority, scope, and deadline. Run the response through a single coordination point that assembles the requested artifacts from evidence the program already holds and reviews them for release, then carry each finding the auditor issues to a recorded closure on the auditor's books as well as the program's. Draw from the existing evidence repository and the existing registers throughout rather than standing up a parallel set for the engagement.

**NIST Control Mapping:** None

- **Declined:** No SP 800-53 Rev 5 control covers receiving and answering an audit an external body conducts on the program. CA-2(3) is the reverse direction, consuming someone else's assessment, and is held full at Control Assessment Scheduling with CA-2(1) and CA-7(1). CA-2(2) and CA-7(5) are full at Security Control Assessment, and nothing is assessed here to claim CA-2. The AU family covers audit records rather than engagements. PM-14 is Internal Audit Program's. SI-12 stays with Compliance Evidence Collection and Retention, from which this outcome draws a dated subset. SR-8 covers receiving supplier audit results and is Contract Security Requirements'. PM-6 is the Compliance Posture Dashboard's, and CA-5 and PM-4 remain the Plan of Action and Milestones (POA&M)'s. Record any AO-tailored audit-response requirement through gap identification.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** an external audit reaches whatever the requesting body's authority covers, however the evidence is hosted.
- **Air-Gapped/Isolated:** carried with the exception that isolated-enclave evidence is extracted and reviewed by hand before release.

**Affected Components:**

- **Backup/Archive Repository:** the evidence repository a response set is drawn from. CI/CD Pipeline is not carried, since nothing here arrives on a feed.
- **First-Party/Custom Application Code:** the interface through which the response is assembled, reviewed for releasability, and furnished.
- **Virtual Machine/Server, Serverless/Platform Service:** the hosting behind the repository and that interface, wherever the program runs them.

**Security Impact:** Moderate, because every artifact the response contains exists and is rated elsewhere, though an uncoordinated response carries two consequences nothing else compensates for. The first is a missed deadline or conceded scope that turns an answerable question into a finding, and the second is material leaving the program without a releasability review, which is a disclosure the program cannot retract once it has been made.

#### CO-3.2.1: External Audit Request/Notification Intake Process

**Description:** Establish the intake path by which an external audit request or notification reaches a named position, recording for each one the requesting body, the authority it audits under, the scope and period it covers, and the response deadline it carries.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Record the authority the requesting body audits under, such as a statute, a contract clause in Regulatory Compliance Mapping's register, or an agreement in System Interconnection Agreements (ISA/MOU/MOA). Negotiate any request exceeding that instrument before answering it. Route intake to a named position rather than an inbox, so one response goes out. Triage scope on arrival, since the calendar commitment is negotiable only at the start.

#### CO-3.2.2: Audit Evidence Packaging and Response Coordination

**Description:** Coordinate the response through a single point that assembles the requested artifacts from the program's evidence repository, reviews each one for classification, marking, and releasability before it leaves the program, and records what was furnished to whom on what date.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Assemble the response from Compliance Evidence Collection and Retention's repository rather than requesting fresh copies. Never skip the releasability review, since markings, proprietary content, or aggregation can change an artifact's sensitivity once it leaves the program. Keep a complete record of what was furnished, because the finding will be written against it. Plan hand extraction of isolated-enclave evidence into the response window.

#### CO-3.2.3: External Audit Findings Tracking and Closure

**Description:** Track each finding the external body issues through the program's own registers to a recorded closure, furnishing whatever evidence of closure the auditor requires and confirming the finding is retired on the auditor's record as well as the program's.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Route an external finding to a Plan of Action and Milestones (POA&M) item or a Risk Register and Tracking entry, with acceptance through the Risk Acceptance Process. Only the auditor's closure counts, since an unretired finding returns as a repeat finding. Contest a disputed finding through the requesting body's reconsideration path and record that as the disposition. Carry the source instrument on each item, as Requirement-to-Control Mapping and Gap Analysis does.

## CO-4: Privacy Compliance

Privacy Compliance is the layer at which the program settles what it is permitted to do with personal information and who answers for that determination. The technical privacy work is built and rated elsewhere. The Artificial Intelligence focus area's Privacy Requirements Definition, Training Data Privacy Controls, Inference-Time PII Handling, and Privacy-Attack Testing hold the model estate's privacy work. Likewise, the Data focus area's Data Discovery, Labeling, and Classification and Data Minimization Requirement Definition hold the classification and minimization determinations the whole program runs on. However, none of them supplies a standing privacy function with a named official behind it, or an assessment performed before a new system is built or a new collection begins. That is what this capability adds, and it is what an assessor asks for first when the boundary contains personal information.

### CO-4.1: Privacy Program Management

**Description:** A privacy obligation with no standing owner is discharged by whoever happens to notice it, which for most programs means nobody until an inquiry arrives. Establish the privacy program by chartering it, issuing the privacy policy and procedures that govern how the program collects, uses, retains, discloses, and disposes of personal information, appointing the official accountable for the program's privacy position along with the data stewards who carry it into each system, and maintaining the inventory of systems, applications, and projects that process personally identifiable information. Review the whole of it on a cadence, since a privacy position decays through changes in what the program collects rather than through anything a control assessment would flag. This outcome and its capability apply only if the program processes personally identifiable information at all, which is settled by whether the AO-approved tailoring includes the PT family and RA-8, and where none is processed these activities are tailored out rather than carried at a lower tier.

**NIST Control Mapping:**

- **PT-1 (full):** claimed in full because Security Policy Framework declined PT-1 outright and left it to this capability, and Responsible AI Policy and Principles restated that. All three clauses land here, namely the policy and procedures at the charter activity, the designated official at the roles activity, and review at the periodic review activity. PT-1 has no enhancements in SP 800-53 Rev 5. The policy is still versioned and reissued through Policy Lifecycle Management.
- **PM-18 (full):** no other outcome claims the privacy program plan, which is the privacy counterpart of PM-1. It covers program structure, resources, requirements, controls, the senior privacy official and other roles, coordination, senior approval, and periodic review. PT-1 governs the privacy policy, while PM-18 governs the plan for the program that issues and staffs it. PM-18 has no enhancements in Rev 5.
- **PM-19 (full):** claimed nowhere else, for appointing the privacy official with authority, accountability, and resources. Since no separate privacy appointment outcome exists, one activity defines, assigns, and confers the role. A formal designation letter is filed in ISSO/ISSM Appointment Letters' register without opening a second PM-2 claim. PM-19 has no enhancements in Rev 5.
- **PM-5(1) (full):** claimed by prior reservation from AI/ML Use Case Inventory, which holds PM-5 partial for AI/ML and left the inventory of systems processing personal information to this outcome. The charter activity establishes the register, PIA Trigger Criteria and Intake Process populates it, and the review activity updates it. The base PM-5 is not reopened.
- **AT-3(5) (full):** claimed by prior reservation from Security Awareness and Training Program, which holds AT-3 full. This outcome names the personnel who process personal information and the content they need, while Role-Based Specialized Training delivers it. Neither AT-2 nor the AT-3 base is reopened.
- **PM-22 (partial):** claimed for the process to correct or amend inaccurate personal information and propagate the correction to the system of record and every downstream recipient. PII Accuracy and Correction Request Handling runs that process, reading recipients from the charter's inventory. It is partial because no outcome writes the life-cycle review procedure PM-22a asks for, while the privacy official's adjudication of disputed corrections serves as the appeal path.
- **AC-3(14) (full), SI-18 (full), SI-18(4) (full):** PII Accuracy and Correction Request Handling gives individuals access to their personal information, keeps it accurate, and corrects it on request.
- **PT-7(2) (full):** the privacy policy bars processing that describes how anyone exercises their First Amendment rights, unless a statute or the individual authorizes it.
- **Declined:** None of these controls has an activity here. PM-20, PM-21, PM-26, and PM-27 cover a public privacy webpage, disclosure accounting, redress, and oversight reporting. Like PM-20, they are department-level Privacy Act obligations outside SABER scope. PM-21 also sits on the Privacy Act boundary left unclaimed under PT-6. PM-24 applies only to a matching program under PT-8, which nothing establishes. PM-23 needs a data governance body, which no outcome charters. PM-25 stays with Data Minimization Requirement Definition, the single holder of minimization under SI-12(2). PT-4, PT-6, and PT-8 describe instruments no outcome issues, and PT-5 and PT-7 are held by Privacy Impact Assessments (PIA).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a privacy obligation attaches to the program rather than to a hosting choice.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed because these enclaves hold operator, badge, imagery, and telemetry records most often missing from a privacy inventory.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** the inventory must reach wherever personal information is held, moved, presented, or derived, and the policy binds all of it.
- **AI/ML System:** the model estate sits on the same inventory and policy, though the Artificial Intelligence focus area builds and rates its technical privacy controls.
- **OT/ICS Device:** a control system's imagery, badge, and operator records go missing from an inventory not deliberately scoped to include them.

**Security Impact:** Moderate, since the Data and Artificial Intelligence focus areas build and rate the technical protections over personal information separately. What goes uncompensated is accountability and visibility rather than enforcement, namely a program with no named privacy owner and no list of what processes personal information.

#### CO-4.1.1: Privacy Program Charter and Policy Development

**Description:** Charter the privacy program and author the privacy policy and its implementing procedures, fixing how the program collects, uses, retains, discloses, and disposes of personal information, the structure and resources the program receives, the requirements it answers to, the senior official who approves it, and the obligation to maintain a standing inventory of systems processing personally identifiable information under it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PT-1 (full) policy and procedures clause, the substance of its PM-18 (full) mapping, and its PT-7(2) (full) mapping. It also establishes the register the PM-5(1) (full) claim rests on and states the instruction content AT-3(5) (full) requires. Write the procedures with the policy, saying who decides collection and against what criteria. Draft with counsel and mission owners, since the policy mainly constrains what the mission may collect. Version it through Policy Lifecycle Management, and grant departures only through Policy Exception Management.

#### CO-4.1.2: Privacy Roles and Responsibilities Definition

**Description:** Appoint the official accountable for the program's privacy position with the authority and resources to carry it, name the data steward responsible for each system that processes personal information, and identify the personnel whose work involves that processing so their required instruction can be scoped.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-19 (full) mapping, the designation clause of its PT-1 (full) mapping, the roles clause of its PM-18 (full) mapping, and the personnel determination behind AT-3(5) (full). Give the official real authority and time, since a title held alongside a full engineering workload is a privacy position on paper only. Bind a data steward position to each system on the inventory, reconciled against Role Assignment and RACI/Responsibility-Matrix Documentation. The recurring cost is staffing, and cutting it to collateral duty makes the capability nominal.

#### CO-4.1.3: PII Accuracy and Correction Request Handling

**Description:** Establish a process for an individual, or the data steward acting for them, to request access to their personally identifiable information or correction or amendment of inaccurate personally identifiable information, and propagate each approved correction to the authoritative system of record and to every downstream system or recipient the personally identifiable information inventory shows received the uncorrected value.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-22 (partial), AC-3(14) (full), SI-18 (full), and SI-18(4) (full) mappings. Read the systems to notify from the charter activity's inventory rather than rebuilding a recipient list per request. Route disputed corrections, or ones beyond the steward's authority, to the privacy official, and log every request, disposition, and notified system, declines included. A request that questions whether the program should hold the data routes to PIA Trigger Criteria and Intake Process.

#### CO-4.1.4: Privacy Program Periodic Review

**Description:** Review the charter, the privacy policy and procedures, the role and steward assignments, and the personally identifiable information inventory on the program's defined cadence and after any change in what the program collects or the authority it collects under, correcting whatever no longer matches how the program operates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review and update clauses of the outcome's PT-1 (full) and PM-18 (full) mappings and the defined-frequency update element of its PM-5(1) (full) mapping. Look for systems whose assessment predates their current processing, and route them to PIA Periodic Review/Reassessment on System Change. Unlike Internal Audit Program, this review asks whether the procedures are still right rather than whether people follow them. Send gaps such as an unfunded steward position to Risk Register and Tracking, with acceptance through the Risk Acceptance Process.

### CO-4.2: Privacy Impact Assessments (PIA)

**Description:** Personal information enters a program through a collection nobody flagged far more often than through a system somebody assessed. Define the criteria that oblige a privacy impact assessment and run it before the system is developed or procured and before the collection begins, recording the authority the processing rests on, the purposes it is limited to, what is collected and from where, how it is used, shared, retained, and disposed of, and each risk the design carries with the mitigation chosen against it. Reassess when the processing changes rather than when the calendar turns, since a new data element, a new recipient, or a new purpose invalidates an assessment while the passage of time alone does not. Completed assessments are retained through the sibling capability's Compliance Evidence Collection and Retention and travel into the authorization package as Authorization Package Compilation artifacts, with their determinations reflected in the System Security Plan (SSP) rather than restated there.

**NIST Control Mapping:**

- **RA-8 (partial):** claimed for assessments before developing or procuring IT that processes personal information, or starting a new collection, across the program's non-ML systems. Privacy Requirements Definition holds the ML slice, and ML use cases keep flowing through AI Use Case Intake and Onboarding. RA-8 has no enhancements in SP 800-53 Rev 5, so the population split lives in this rationale.
- **PT-2 (partial), PT-3 (partial):** claimed on the same population basis for PT-2a and PT-3a, which determine the authority for processing and the purposes it is limited to. PT-2b and PT-3c are enforcement, run by Data Discovery, Labeling, and Classification and Attribute-Based Data and Application Access Enforcement (ABAC). PT-3d, monitoring processing changes, is held by the reassessment activity. Privacy Requirements Definition keeps the ML slice of PT-2, PT-3, and RA-8, as Responsible AI Policy and Principles recorded.
- **PT-7 (full):** PIA Execution and Documentation identifies any specific category of personal information processed and the conditions that apply to it.
- **PT-5 (full), PT-5(2) (full):** Privacy Notice and Privacy Act Statement Provision gives notice at each point of collection, with a Privacy Act statement where records are retrieved by identifier.
- **Declined:** PT-2(1), PT-2(2), PT-3(1), and PT-3(2) cover tagging and automation, which sit on the enforcement side. PT-3b's notice is issued by Privacy Notice and Privacy Act Statement Provision. RA-3 is less specific than RA-8, and RA-3 is already split across Deployment Risk Threshold Evaluation and two other outcomes. RA-2 is Security Categorization's. SI-12(1) and SI-12(2) stay with Data Minimization Requirement Definition and Data Retention and Disposition Schedule Definition.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the trigger and assessment attach to a system or collection rather than to where it is hosted.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** retained on Privacy Requirements Definition's basis, since these enclaves' imagery, badge, and operator records are least likely to be flagged without an explicit trigger.

**Affected Components:**

- **Storage/Database, Application/API, Compute:** the surfaces that hold, present, or derive personal information. Network Infrastructure is excluded because transport is not processing.
- **Directory/Platform Core Infrastructure, Identity Lifecycle and Governance:** the directory entry and the enrollment record are where an identity platform actually holds personal information.
- **Device/Workstation:** locally held collections on user devices are a common source of unassessed collection.
- **AI/ML System:** a system can carry both populations, with the model's own determination running through Privacy Requirements Definition.
- **Industrial Controller/SCADA:** retained on Privacy Requirements Definition's basis, since control-system imagery, badge, and operator records carry identifiable information.

**Security Impact:** Moderate, because the Data focus area's classification, minimization, and retention determinations partially compensate over what is held. That leaves the narrower but material gap of processing personal information with no written finding of its authority and no record of the purposes it is bound to.

#### CO-4.2.1: PIA Trigger Criteria and Intake Process

**Description:** Define the criteria that oblige an assessment, covering the development or procurement of any system that will process personal information and the initiation of any new collection of it, and establish the intake path that routes a triggered assessment to the privacy official and registers the system on the personally identifiable information inventory.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the trigger element of the outcome's RA-8 (partial) mapping and populates the PM-5(1) (full) register Privacy Program Management holds. Write the trigger against the collection, not only the system, since unassessed collections are usually additions to systems already fielded. Wire it into Application Intake and Onboarding, AI Use Case Intake and Onboarding, and Asset Lifecycle Change Control rather than relying on self-report. Route ML use cases to Privacy Requirements Definition instead.

#### CO-4.2.2: PIA Execution and Documentation

**Description:** Conduct the assessment before the system is developed or procured and before the collection begins, documenting the authority the processing rests on, the purposes it is limited to, the personal information collected and its sources, how it is used, shared, retained, and disposed of, and the privacy risks identified with the mitigation selected against each.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PT-2 (partial), PT-3 (partial), and PT-7 (full) mappings and the substance of its RA-8 (partial) mapping. Run the assessment before fielding, since one run afterward documents a decision rather than informing it. Get the authority finding in writing from counsel, because possession is not permission. Read retention and minimization values from the Data Management Plan (DMP) and Data Minimization Requirement Definition. Accept unmitigated risks through the Risk Acceptance Process and open POA&M items for planned mitigations.

#### CO-4.2.3: PIA Periodic Review/Reassessment on System Change

**Description:** Reassess an existing assessment whenever the system takes on a new data element, source, recipient, or purpose, or a changed retention period, and work through the assessed population on the program's cadence so no assessment omits processing the system has started or describes processing it has stopped.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries PT-3d and the update dimension of the outcome's RA-8 (partial) mapping. Privacy-relevant changes rarely arrive labeled as such, so wire reassessment to the Security Impact Analysis (SIA) performed before each change. A change of purpose that no longer fits the original authority returns through PIA Trigger Criteria and Intake Process as a new determination rather than an update.

#### CO-4.2.4: Privacy Notice and Privacy Act Statement Provision

**Description:** Give individuals notice at each point where the program collects their personally identifiable information, stating the authority, the purpose, the routine uses, and whether disclosure is voluntary, and include a Privacy Act statement wherever the information is retrieved from a system of records.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PT-5 (full) and PT-5(2) (full) mappings. Draw the notice's content from the assessment's own findings, so the notice and the assessment cannot disagree. Place the statement on the form or screen where the information is entered, such as the account request, rather than in a separate document. A new point of collection found by reassessment gets its notice before it goes live.

