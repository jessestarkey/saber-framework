# CO: Compliance

Compliance continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to show that requirements are met on an ongoing basis. It produces the evidentiary record that the design decisions made across Protect, Operate, and the rest of Manage are implemented and working as intended. The domain covers four capabilities. First, regulatory and framework compliance maps external obligations such as CNSSI 1253, DFARS, and CMMC to controls, and it runs automated technical control monitoring alongside evidence collection and retention. Second, the continuous monitoring program maintains the ConMon plan, the formal control assessment cadence, and the annual security review that feed the authorization's posture. Third, audit management coordinates internal and external audits and tracks their findings to closure. Fourth, privacy compliance adds program-level privacy management and privacy impact assessments that complement the Artificial Intelligence domain's technical privacy controls. Ultimately, these capabilities keep the program's compliance state current between formal assessments rather than rebuilding it only when an audit arrives.

## CO-1: Regulatory and Framework Compliance

Regulatory and Framework Compliance answers the questions an external party asks, which are almost never phrased in the vocabulary of the tailored control baseline. It establishes which statutes, acquisition rules, and frameworks actually bind the program and what each one demands. It also keeps a running technical picture of whether the baselines beneath those demands still hold across the estate, and it retains the artifacts that let any of it be shown rather than asserted. The capability builds no protection of its own. Instead, it adds the ability to answer for protections built elsewhere, on someone else's schedule and in someone else's terms.

### CO-1.1: Regulatory Compliance Mapping

**Description:** An assessor asks whether a control works and a contracting officer asks whether a clause is met, and the two questions are answered out of different documents. Determine which statutes, acquisition regulations, and frameworks bind the program and on what authority each one binds it, break each into discrete requirements, and map every requirement to the outcomes that satisfy it. Record whatever nothing satisfies as an owned gap. Keep the register current as instruments are revised, since the obligations most likely to change reach the program through a contract modification rather than through anything it goes looking for.

**NIST Control Mapping:** None

- **Declined:** No SP 800-53 Rev 5 control takes conformance to an obligation outside the catalog as its subject. The AI/ML Governance capability's AI/ML Regulatory Mapping recorded exactly that reasoning when it declined every control it examined. Since the reasoning is about the catalog's own scope rather than about AI, it applies with equal force to this outcome's general obligation set. The catalog reaches external obligation only through the clause each policy-and-procedures control carries, which requires policy to be consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines. The Governance domain's Security Policy Framework holds that clause at the policy tier across the families it enumerates. However, a crosswalk from CNSSI 1253, a DFARS clause, or a CMMC practice to the outcomes that answer it is a different artifact from the policy that clause governs. PM-1 is not reopened, since its clauses already split three ways across Security Policy Framework, Security Roles and Responsibilities, and Policy and Awareness's Policy Lifecycle Management. CA-1 is not claimed either. Security Policy Framework holds that family's policy tier and records its assessment-procedure residual as awaiting the sibling Continuous Monitoring Program capability's Continuous Monitoring Plan (ConMon) and Control Assessment Scheduling, and this outcome writes no assessment procedure. CA-2 and its three enhancements are not claimed anywhere in this capability. They are reserved for Control Assessment Scheduling and Annual Security Review by the element split the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) record between them. A requirement crosswalk is not an assessment result. Zero Trust Maturity Assessment and Roadmap drew that distinction when it declined the same control for a maturity rating, and AI/ML Regulatory Mapping drew it after. SI-5 is not stretched to cover the monitoring activity below. Its subject is security alerts, advisories, and directives concerning vulnerabilities, which the Device and Infrastructure domain's Vulnerability and Patch Management and the Operate pillar's Correlated Threat Detection and Analytics hold. A revised acquisition rule is not a security advisory in that sense. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped. The framework's own gap identification step, described in the Control Mapping Methodology, is the method it applies in the opposite direction, starting from an external requirement and asking which outcome covers it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** an obligation attaches to the program rather than to a surface, and the control-system enclave and the isolated enclave are both inside the boundary a CNSSI 1253 or CMMC question is asked about.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every class is listed for the same reason the deployment types are, since the instrument binds the program as a whole rather than any one surface. A register scoped to part of the estate answers the question only for that part.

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

**Supplemental Guidance:** The basis matters as much as the instrument. A framework the program has voluntarily aligned with and a clause flowed down through its prime contract call for different responses to the same unmet requirement, which is the distinction AI/ML Regulatory Mapping's Regulatory/Framework Requirement Mapping and Gap Analysis records for its own population.

The instruments most often missed arrive by flow-down rather than by statute. Thus, the contract file and the subcontract terms that the Third-Party and Supply Chain Governance capability's Contract Security Requirements maintains are read alongside the published sources. Sector-specific obligations attach to what a program holds rather than to what it is. For example, controlled unclassified information, export-controlled technical data, and personal information each pick up a distinct set. Recording which holding triggers which instrument lets the inventory be re-derived when the holdings change rather than rebuilt.

#### CO-1.1.2: Requirement-to-Control Mapping and Gap Analysis

**Description:** Decompose each inventoried instrument into discrete testable requirements, map every requirement to the outcomes and control implementations that satisfy it, and record each requirement nothing satisfies as a gap with a named owner and a route to closure.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Decompose to the requirement rather than to a framework's top-level domain or practice family. A crosswalk drawn at that altitude is unfalsifiable, and everyone who did not draw it will read it as coverage. Map to the outcome and to the control identifier that the Authorization Management capability's Security Controls Traceability Matrix (SCTM) already carries rather than restating implementations here, which keeps one account of what is built and makes this register a view over it instead of a second description of it.

The combined register absorbs the AI-specific rows that AI/ML Regulatory Mapping's Control-to-Requirement Traceability Maintenance feeds into it, and that outcome states this arrangement from its side. Carry the source instrument on every row so the two populations stay separable inside one register.

A gap routes to the outcome that would close it rather than being carried as a compliance item nobody can build. A gap with no owning outcome at all belongs on the Risk domain's Plan of Action and Milestones (POA&M) alongside the rest of the program's committed work.

#### CO-1.1.3: Regulatory Landscape Monitoring and Update Process

**Description:** Assign a named position to watch the statutory, acquisition, and framework landscape that binds the program, and re-run the inventory and gap analysis whenever an instrument is revised, a new clause is flowed down, or the program takes on a holding or mission that brings it into scope of requirements that did not previously apply.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** An identically named activity sits under the AI/ML Governance capability's AI/ML Regulatory Mapping for the AI-specific instruments, and it states this relationship from its own side. Run the two as one watch with two subject lists rather than as independent functions, since the person who notices a new acquisition rule is usually the person who notices a new AI directive.

The trigger that produces the most missed obligations is contractual rather than published, namely a modification adding a clause the program was not previously subject to. Thus, the watch covers the contract file and not only the register and the standards bodies. Where a revision changes what an existing requirement demands rather than adding a new one, the re-run is a diff against the current register rather than a fresh decomposition. That is what keeps a quarterly cadence affordable.

### CO-1.2: Automated Technical Control Compliance Monitoring

**Description:** Every technical baseline in the program is already evaluated by something, yet no one place says whether the estate as a whole is holding. Schedule the STIG and benchmark evaluations across the endpoint, compute, storage, platform-service, application, and control-system surfaces, and pull their machine-readable results into a single compliance status view. Alert when a surface moves away from the posture it last reported, and carry each non-compliant finding through to a recorded disposition without opening a second plan of action beside the program's own.

**NIST Control Mapping:**

- **CA-7(6) (partial):** claimed for ensuring the accuracy, currency, and availability of the program's technical control monitoring results through automated mechanisms, which is the whole of what this outcome contributes. It performs no evaluation of its own and adds the scheduling, consolidation, and staleness signal no individual scanner produces. The claim is a second slice, disjoint by population from the Application domain's Compliance Evidence Collection Automation, which holds the enhancement for the evidence artifacts that domain's own capabilities emit. The two are tracked jointly.
- **Declined:** CM-6, CM-6(1), and CM-6(2) are deliberately not reopened. The catalog's configuration-settings obligations are already held at more than a dozen disjoint scopes across the Protect pillar. In the Device and Infrastructure domain, Device Compliance covers the UEM-managed device fleet, while Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring cover the server, storage, and platform-service classes. That domain's OT Baseline Configuration Drift Detection covers the non-agentable class, and the Application domain's Application Security and Development (ASD) STIG Compliance covers the application build. Each of those establishes the settings and runs the check, so this outcome consumes the machine-readable result rather than running a second checklist against the same target. CA-7 at the base is likewise not claimed. Its ongoing-assessment and ongoing-monitoring elements are already held as disjoint subject-matter slices. The holders are the Identity domain's AMP Compliance Verification, the Application domain's Unified Vulnerability Dashboard, the Artificial Intelligence domain's Model Drift Detection and Alerting, and the Recovery domain's Backup Health and Operations Monitoring. Its strategy, metrics, and monitoring-frequency elements are reserved by name for the sibling Continuous Monitoring Program capability's Continuous Monitoring Plan (ConMon). The Authorization Management capability's Ongoing Authorization declined the base for exactly the reason that applies here, namely that an outcome consuming what others produce should not carry an assessment in its mapping. That reservation is also why the scheduling activity below orders evaluations against the cadence the ConMon fixes rather than fixing a cadence of its own. Three further enhancements were examined and declined. CA-7(1) attaches to who performs the monitoring and goes with the assessor-selection element reserved for Control Assessment Scheduling and Annual Security Review, alongside CA-2 and its three enhancements. CA-7(3) is the Application domain's STIG Risk Tracking's for the application-layer finding population and the ConMon's for the continuous monitoring process as a whole. What this outcome produces is a change in state rather than a trend analysis over successive results. CA-7(5) was the closest call. Its subject is validating that policies are established and implemented controls are operating consistently, which is a determination reached about results rather than the collection and currency of them. Reaching determinations is the sibling capability's function, so a program that later builds a consistency analysis on top of this view should record the enhancement there rather than here. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, with the application-layer slice at STIG Risk Tracking. That is why the remediation tracking activity below binds findings to existing POA&M items instead of holding milestones of its own.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a STIG or benchmark evaluation runs against whatever the program operates, and an isolated enclave's results are carried into the same status view by transfer rather than exempted from it.
- **Cyber-Physical System (OT/ICS):** included on the union rule, since OT Baseline Configuration Drift Detection produces a result this view aggregates. The exception is that no automated correction follows from it, because an OT non-compliance leaves this view as an operator notification and a tracked finding, which the drift and remediation activities record from their own side.

**Affected Components:**

- **Compute, Database Service, Object/File Storage:** the server, storage, and platform-service classes whose Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring evaluations this view schedules and consolidates.
- **Network Infrastructure:** cited at the bare category because a device baseline reaches the routing, firewall, wireless, DNS, and remote-access estate broadly enough that naming a subset would exclude surfaces the same evaluation covers.
- **Directory/Platform Core Infrastructure:** the identity surface is cited here rather than at the bare category, since a benchmark evaluates the directory and identity provider infrastructure itself while the lifecycle, authentication, and privileged-access functions built on it are examined by process rather than by checklist.
- **Managed Device (Laptop/Desktop), Mobile Device:** the UEM-managed device fleet Device Compliance evaluates, whose results are pulled into the same status view as every other surface.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the application build the Application domain's Application Security and Development (ASD) STIG Compliance checks, together with the self-hosted COTS products evaluated against their own product benchmarks.
- **Industrial Controller/SCADA, Legacy IT (Unpatchable, Non-Industrial):** the two classes OT Baseline Configuration Drift Detection produces a result for.
- **AI/ML System:** omitted, since a model artifact has no STIG or benchmark to be evaluated against. The infrastructure serving it is covered as Compute, and the model estate's own posture monitoring belongs to Model Drift Detection and Alerting.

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

**Supplemental Guidance:** This activity carries the currency and availability dimensions of the outcome's CA-7(6) (partial) mapping. It is tagged Automate because it ingests results in the format each scanner already emits, replacing a periodic manual collection that otherwise arrives as checklists of differing vintage.

Ingest the machine-readable output rather than a report rendered from it, since the report is a view whose columns someone chose, while the raw result carries the rule identifiers a later comparison depends on. The record worth holding is the asset that has not reported inside its expected window, not only the assets that reported non-compliant. A scanner that silently stopped covering a subnet produces a clean view instead of an empty one.

#### CO-1.2.2: Compliance Drift Detection and Alerting

**Description:** Compare each incoming evaluation against the asset's last accepted state and alert the accountable owner when a rule that previously passed now fails, or when a newly covered rule fails on its first evaluation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the accuracy dimension of the outcome's CA-7(6) (partial) mapping. It is tagged Automate as a pipeline-integrated comparison that replaces reading successive checklists side by side.

Alert on the transition rather than on the standing state. Under a state-based rule, a surface carrying two hundred long-accepted deviations generates two hundred alerts a day, and nobody reads the two hundred and first, which is the one that changed. Route the alert to the owner of the asset rather than to the compliance function, because the drift is closed by whoever can change the configuration, and a queue held centrally becomes a backlog rather than a fix.

The Cyber-Physical System (OT/ICS) case ends at the alert, since OT Baseline Configuration Drift Detection notifies an operator with no automated correction following. This is the exception the outcome records.

#### CO-1.2.3: Non-Compliant Finding Remediation Tracking

**Description:** Track every non-compliant finding to a disposition of fixed, deviated, or accepted, and bind any finding that will not close inside the program's remediation window to the POA&M item that owns it rather than opening a milestone here.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Nothing built here is a second plan of action, which is the position every remediation tracker in this pillar has been given. The Risk domain's Plan of Action and Milestones (POA&M) holds the corrective action, the milestone, and the closure verification. The Application domain's STIG Risk Tracking holds the application-layer register that binds into it. Thus, what this activity adds is the equivalent binding for the surfaces that register does not cover.

A finding closed by a configuration change and one closed by an approved deviation are both closed, but they are not the same thing, so the disposition records which one applies. A deviation is granted through Policy and Awareness's Policy Exception Management rather than by the person who owns the asset.

An OT finding ordinarily disposes as a tracked deviation with a compensating control rather than as a fix, because the change window for a control-system device is a plant outage. Recording it that way keeps the view honest instead of permanently red.

### CO-1.3: Compliance Evidence Collection and Retention

**Description:** Evidence that lives only in the tool that produced it is evidence the program will regenerate under time pressure and present as though it had been held all along. Stand up the program-level repository that receives the pillars' evidence feeds, and hold each artifact for the period its record class actually owes. Check the collection for the gaps and stale artifacts an assessor would otherwise find first, then publish the resulting posture so control status, audit findings, and POA&M aging are read from one place rather than assembled per audience.

**NIST Control Mapping:**

- **SI-12 (partial):** claimed for managing and retaining the program's compliance and assessment evidence in accordance with its retention requirements. The slice is taken by prior reservation from four passages that each declined the control and named this outcome or the Manage pillar for it. Policy and Awareness's Policy Lifecycle Management declines it for its own repository and states that retention of the program's records belongs to this outcome by name. The Application domain's Registry Hygiene Report and the Artificial Intelligence domain's Model Registry Hygiene Report take the build-artifact and model-artifact slices and leave program-wide records management to the Manage pillar. The Data domain's Data Management Plan (DMP) takes the program's data holdings and records compliance-evidence retention as remaining the Manage pillar's. The population held here is distinct from all four. It covers assessment reports and their determinations, scan and evaluation results, approval and attestation records, POA&M history, and audit artifacts, none of which is mission data, a build artifact, a model artifact, or a policy document. The base is cited rather than an enhancement because SI-12's three enhancements address limiting and minimizing personal information in testing, training, and research data and the techniques used for disposal, none of which describes this population. SI-12(1) and SI-12(2) are the DMP's, with the inference-path half of SI-12(1) at the Artificial Intelligence domain's Inference-Time PII Handling, while SI-12(3) is the Data domain's Media Sanitization and Destruction Procedures'.
- **PM-6 (partial):** claimed for the dashboard activity, also by prior reservation. The Governance domain's Security Governance and Steering Committee, the Risk domain's Risk Register and Tracking, and the Governance domain's AI/ML Governance Review Board each claimed their own slice. Each also named this outcome's Compliance Posture Dashboard as the control-level feeder view whose slice settles here. The four claims are disjoint by population and tracked together, and PM-6 has no enhancements in Rev 5.
- **Declined:** AU-11 and AU-11(1) are not available and are not claimed. The Detection domain's Log Retention Strategy holds both in full over the program's audit record estate, and a full claim cannot be split. An evidence repository holding assessment artifacts on an assessment-cycle clock is also a different store from that estate. The Response domain's Evidence Preservation and Forensic Capabilities drew the same distinction for its own forensic store on a legal-hold clock. CA-7(6) is not claimed here. The Application domain's Compliance Evidence Collection Automation asked for joint tracking with this capability, and the sibling Automated Technical Control Compliance Monitoring discharges that request, since it holds the Manage pillar's slice of the enhancement. What that outcome expressly left to this one is the retention half of the evidence lifecycle, which is the SI-12 claim above. CA-2 and its enhancements are not claimed anywhere in this capability, because the assessment apparatus is reserved for the sibling Continuous Monitoring Program capability's Control Assessment Scheduling and Annual Security Review. AU-9 is not reopened for the repository's immutability, since the Detection domain's Audit Log Integrity Protection holds it for the audit record estate.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the program answers for its controls wherever it runs them, so the repository receives and retains evidence from every environment inside the boundary, an isolated enclave's artifacts included.
- **Cyber-Physical System (OT/ICS):** included because control-system evidence, such as operator drift notifications and vendor attestations, is retained here on the same terms as everything else, even though it is entered by hand rather than received on a feed. The collection activity records that exception.

**Affected Components:**

- **Backup/Archive Repository:** the evidence store itself. It is named alongside the feeds and front end below rather than the surfaces the evidence describes, since each of those surfaces is already represented by the outcome whose control that evidence answers for.
- **CI/CD Pipeline:** the feeds delivering artifacts into the repository, carried on the union rule for the collection activity alone. The exception is that control-system evidence reaches the repository by hand and through no pipeline at all, which that activity records from its own side. The validation, retention, and dashboard activities touch the repository and its front end rather than any feed.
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

**Supplemental Guidance:** An identically named activity sits under the Response domain's Evidence Preservation and Forensic Capabilities, and the two are unrelated. That one captures volatile and non-volatile artifacts off a compromised system before remediation. This one receives compliance artifacts from the pipelines that already produce them, which is what the heading's qualifier distinguishes.

Receive rather than re-collect wherever a pillar already has a feed. For example, the Application domain's Compliance Evidence Collection Automation emits a tagged, current set through its Evidence Export Pipeline. Gathering the same artifacts a second time here produces two copies with two timestamps and no way to tell which was authoritative. Artifacts captured at production time demonstrate that a control operated across the period assessed. However, a set regenerated the week before an assessment demonstrates only that the tool still runs, which is not the question that was asked.

Control-system evidence has no feed to receive and is entered by hand, the exception the outcome records.

#### CO-1.3.2: Evidence Repository Management and Retention Policy Enforcement

**Description:** Operate the evidence repository under access control, immutability, and versioning appropriate to the classifications it holds, and enforce a retention period per evidence class that meets the longest obligation the requirement register carries for it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-12 (partial) mapping. Retention is set from the longest applicable obligation rather than from the assessment cycle, since a contract clause or a records schedule routinely outlives the authorization the evidence was gathered for. The sibling Regulatory Compliance Mapping's combined register is where that obligation is read from.

Evidence that can be edited after the fact is only worth what its weakest write permission allows, so the store is append-only for artifacts and versioned for the records that legitimately change, such as a POA&M item's status history. Disposition at end of period is a deliberate action with a record rather than an expiry the platform performs silently, because to the next assessor, an artifact that quietly vanished and an artifact that was never collected are indistinguishable.

#### CO-1.3.3: Evidence Completeness/Quality Validation

**Description:** Check the collected set against the controls the assessment cycle covers, flagging every control with no artifact, every artifact past the validity window its producing cadence implies, and every artifact that does not actually show what it is tagged as showing.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A control with no artifact and a control with a stale artifact are different findings, and they are reported separately. The first is a collection gap and the second is a cadence problem. The Application domain's Evidence Freshness/Staleness Tracking draws this distinction for its own feed, and this activity applies it across all of them.

The quality half is human, which is why Control Type is Process rather than Technical. An automated check can confirm that a screenshot exists but cannot confirm that it shows the setting the control requires. Thus, a repository full of correctly tagged, substantively useless artifacts is the characteristic failure of a well-automated feed. Run the check ahead of the cycle that the sibling Continuous Monitoring Program capability's Control Assessment Scheduling sets rather than during it, since a gap the assessor finds is a finding, while the same gap found a quarter earlier is a task.

#### CO-1.3.4: Compliance Posture Dashboard

**Description:** Build a view that shows each control's current status alongside the age of its supporting evidence, open audit findings by source and severity, and POA&M items aging against their milestone dates, refreshing it from the repository and the registers rather than assembling it ahead of each review.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-6 (partial) mapping. It is the activity that the reservations recorded by the Governance domain's Security Governance and Steering Committee and the Risk domain's Risk Register and Tracking were written for.

It feeds rather than duplicates Security Program Metrics/Posture Dashboard for Leadership Reporting, which aggregates this control-level view with the Risk domain's Enterprise Risk Posture Dashboard on the aggregation reasoning that activity records. POA&M aging appears in both by design, here against the control it answers and there as a program total.

The panel that changes behavior is control status read against evidence age rather than a count of open findings. A control reported satisfied on evidence eleven months old is the row an assessor opens first. Audit findings are read from the Audit Management capability's Internal Audit Program and External Audit Coordination rather than re-tracked here.

## CO-2: Continuous Monitoring Program

Continuous Monitoring Program settles how long a control determination stays true and what the program does when it stops being true. It fixes what is watched, how often, and who may reach a determination about it, and it then runs the recurring assessment cycle and the annual review that keep the authorization's factual basis current between formal events. Where the sibling capability watches technical baselines continuously and by machine, this one governs the human assessment process those results feed. The plan it produces is also the document every other monitoring outcome in the framework sets its cadence against rather than choosing one of its own. Unlike the other diagrams in this document set, the continuous monitoring cycle diagram below is drawn as a closed loop rather than a line with a dashed feedback edge, since there is no first or last stage here, only a cadence that keeps running:

```mermaid
%%| label: fig-conmon-cycle
%%| caption: Figure 13-1: Continuous Monitoring Cycle
flowchart TB
    PLAN["Continuous Monitoring<br/>Plan (ConMon)<br/>CO-2.1"] --> SCHED["Control Assessment<br/>Scheduling<br/>CO-2.2"]
    SCHED --> ASSESS(["Recurring control<br/>assessments run"])
    ASSESS --> REVIEW["Annual Security Review<br/>CO-2.3"]
    REVIEW --> PLAN
```

### CO-2.1: Continuous Monitoring Plan (ConMon)

**Description:** A monitoring program with no written strategy is a set of tools each reporting on its own schedule to nobody in particular. Author the plan that names the metrics the program will monitor, fixes how often each is monitored and how often each control's effectiveness is assessed, states who receives the resulting security status and how often, and documents the procedures the assessment and monitoring functions run under. Secure the authorizing official's approval of it. Then revise it against the empirical record of what the monitoring actually produced, tightening a cadence where findings cluster and relaxing one where successive clean results say it can be relaxed.

**NIST Control Mapping:**

- **CA-1 (partial):** claimed for the procedures dimension of the assessment, authorization, and monitoring family. This is the residual the Governance domain's Security Policy Framework recorded when it took that family's policy tier and named this outcome and the sibling Control Assessment Scheduling as awaiting it. The sibling Regulatory Compliance Mapping restated that reservation when it declined the control. The residual settles here alone rather than splitting across the two, following the plan-type consolidation pattern the framework already applies where a governing plan-type deliverable carries its family's procedures dimension. That pattern pairs AC-1 with the Identity domain's Account Management Plan (AMP), CM-1 with the Configuration Management Plan (CMP), SC-1 with the Key Management Plan (KMP), IR-1 with the Incident Response Plan (IRP), and CP-1 with the Contingency Plan (CP). The assessment cadence Control Assessment Scheduling runs is a procedure documented in this plan rather than a second procedures document, which is why no separate CA-1 claim is opened there. What remains genuinely outstanding is the family's authorization-procedures dimension, which the Authorization Management capability's Authorization to Operate (ATO) Process and Ongoing Authorization perform without claiming the control. It is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes rather than treated as satisfied here. CA-1's review-and-update clause is not reopened, since Policy and Awareness's Policy Lifecycle Management discharges it in support of Security Policy Framework's claims, and neither is its designate-an-official clause, which is Security Roles and Responsibilities'.
- **CA-7 (partial):** claimed for the elements this outcome actually performs, namely developing the system-level continuous monitoring strategy, establishing the metrics to be monitored, and establishing the frequencies for monitoring and for assessment of control effectiveness. That slice is taken by prior reservation from three passages that each declined the control and named this outcome for it by name. Those passages are the Authorization Management capability's Ongoing Authorization, the Governance domain's Security Governance and Steering Committee, and the Recovery domain's Backup Health and Operations Monitoring. The control's ongoing-assessment and ongoing-monitoring elements are held elsewhere as disjoint subject-matter slices and are not reopened. The Identity domain's AMP Compliance Verification holds the identity and account-management surface, and the Application domain's Unified Vulnerability Dashboard holds the application portfolio's vulnerability posture. The Artificial Intelligence domain's Model Drift Detection and Alerting holds the fielded model estate, and Backup Health and Operations Monitoring holds the backup and recovery measures. All five claims are partial, disjoint by element or by subject matter, and tracked together. A program should read this outcome as the one that tells the other four how often to run rather than as a sixth monitor.
- **CA-7(3) (partial):** claimed for the trend analysis over the program's continuous monitoring results as a whole, which determines whether the monitoring frequencies, the metrics, and the types of monitoring activity themselves need to change on the evidence of what they have produced. The claim is disjoint by population from the Application domain's STIG Risk Tracking, which holds the enhancement for the application-layer STIG finding population and explicitly carved this residual out in doing so. The two are tracked jointly. The sibling Automated Technical Control Compliance Monitoring declined the enhancement on the ground that a change in state is not a trend analysis, and it pointed here for the process-level half.
- **PM-31 (partial):** claimed as the organization-level twin of CA-7 for the same three elements plus the program-level security status reporting clause. This claim is also by prior reservation, since Security Governance and Steering Committee and Ongoing Authorization each declined it and recorded that its reporting clause is discharged against this plan's own cadence. PM-31's ongoing-monitoring, correlation-and-analysis, and response-action clauses are performed by the outcomes this plan directs rather than by the plan itself, and each of those carries its own control claim for the function it runs. That is why the claim stays partial rather than asserting execution this outcome does not perform. PM-31 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CA-7(4) is the Application domain's Architecture Risk Tracking's, and CA-7(6) is split between that domain's Compliance Evidence Collection Automation and the sibling Automated Technical Control Compliance Monitoring, so neither is reopened. CA-7(1) attaches to who performs the monitoring and is the sibling Control Assessment Scheduling's, while CA-7(5) attaches to the determination reached about results and is the sibling Annual Security Review's. Both are recorded there rather than here, since the plan establishes the frequency and the metric and neither employs an assessor nor reaches a finding. CA-2 is not claimed at this outcome. The assessment plan and the assessment report are the Risk domain's Security Assessment Plan and Security Assessment Report (SAR), and the assessor-selection and assess-the-controls elements are the two sibling outcomes below. CA-6 is not reopened, since Ongoing Authorization and Authorization to Operate (ATO) Process hold it between them, and CA-6(1) and CA-6(2) were declined there on grounds that apply here as well. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the plan fixes the monitoring cadence for the whole authorization boundary, and the enterprise IT estate is where the bulk of the metrics and assessment frequencies it names are realized.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed for the same boundary-wide reason, because a strategy that names only the enterprise IT estate leaves the control-system enclave and the isolated enclave monitored at whatever frequency each happens to choose.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** every component class is listed because the cadence this plan fixes governs monitoring across the whole boundary rather than a chosen subset of it.
- **AI/ML System, OT/ICS Device:** named explicitly for the same reason, since the model estate and the control-system estate are the two that a plan written around conventional IT would otherwise leave to set their own frequencies.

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

**Supplemental Guidance:** This activity carries the strategy, metric, and frequency elements of the outcome's CA-7 (partial) and PM-31 (partial) mappings and the whole of its CA-1 (partial) claim.

Choose a metric because a decision changes when it moves. At assessment time, a plan naming forty metrics nobody acts on is indistinguishable from one naming four that drive the cadence. Tier the assessment frequencies by how fast a control's implementation actually decays rather than spreading the tailored set evenly across a calendar, because an access control reviewed annually and a firewall ruleset reviewed annually do not carry the same risk between reviews. Write the frequencies so a dependent outcome can order against them without interpretation. Both the sibling Automated Technical Control Compliance Monitoring's scheduling activity and the sibling Control Assessment Scheduling's calendar are built from what is fixed here.

#### CO-2.1.2: ConMon Review and Approval

**Description:** Circulate the plan to the ISSM and the system owner for review and obtain the authorizing official's approval of it, recording the approved monitoring and assessment frequencies as the cadence every dependent outcome schedules against.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Approval is what makes a frequency binding rather than aspirational. The Risk domain's Security Assessment Plan Review and Approval buys the same thing for the assessment plan's scope.

The conversation worth having before approval is the one about a cadence the program cannot resource. An AO who agrees in advance to a quarterly check on a control family the program wanted monthly has made a decision. However, a monthly cadence quietly performed twice a year is a finding waiting for someone to compare the plan against the record. Approval also fixes the cadence the sibling revision activity runs on rather than leaving that cadence to be chosen there, which is the arrangement every plan-type deliverable in this framework uses.

#### CO-2.1.3: ConMon Periodic Review and Revision

**Description:** Revise the plan on the cadence its approval fixed and whenever the accumulated monitoring record shows that a frequency, metric, or type of monitoring activity is producing findings nobody acts on or missing findings the program discovers by other means, then re-approve the revised cadence.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7(3) (partial) mapping. Here, the trend analysis runs over the program's continuous monitoring results as a whole rather than over the application-layer finding population for which the Application domain's STIG Risk Tracking holds the enhancement.

Revise downward as readily as upward. A control family with four consecutive clean cycles is evidence that the frequency can be relaxed, and a plan that only ever adds cadence becomes one the program stops keeping. The most useful input is the finding the program learned about from somewhere other than its own monitoring, such as an audit, an incident, or a vendor notification. That is direct empirical evidence that a metric or an activity type is missing rather than that a frequency is wrong.

### CO-2.2: Control Assessment Scheduling

**Description:** Assessing every control every year is a schedule no program keeps, and assessing whichever controls are convenient is not a schedule at all. Lay out the calendar that places each control family into a frequency tier the ConMon's approved cadence allows, and name the assessor or assessment team for each cycle along with the independence that cycle requires. Track completion so a slipped cycle surfaces before an authorization decision depends on it. Where an external organization has already assessed a control to requirements the program accepts, leverage that result instead of scheduling a duplicate assessment.

**NIST Control Mapping:**

- **CA-2 (partial):** claimed for the element requiring selection of the assessor or assessment team, which the Risk domain's Security Assessment Plan reserved for this outcome by name and its sibling Security Assessment Report (SAR) restated. The control is split four ways, and all four claims are partial, disjoint by element, and tracked together. Security Assessment Plan holds plan development and AO approval of the plan, while Security Assessment Report (SAR) holds report production and results provision. This outcome holds assessor selection, and the sibling Annual Security Review holds the assessment of the controls themselves. A program should read them as one obligation met in four places and should not treat CA-2 as satisfied until all four are built. Five earlier passages declined CA-2 and pointed at this outcome and Annual Security Review, and each declination is honored rather than displaced, since none of them assesses anything. They are the Governance domain's Zero Trust Maturity Assessment and Roadmap, the AI/ML Governance capability's AI/ML Regulatory Mapping, the Authorization Management capability's Authorization Package Compilation, the sibling Regulatory Compliance Mapping, and the Operate pillar's Adversary Emulation and Detection Validation.
- **CA-2(1) (full):** employing independent assessors or assessment teams to conduct control assessments. It is claimed in full rather than partial because nothing else in the framework employs an assessor. It attaches to the assessor-selection element rather than to the plan or the report, which is the division Security Assessment Plan recorded.
- **CA-2(3) (full):** leveraging the results of assessments performed by an external organization when those results meet the program's stated acceptance requirements. It is claimed in full on the same basis, since nothing else in the framework decides whether an external result substitutes for an assessment of the program's own.
- **CA-7(1) (full):** employing independent assessors or assessment teams to monitor the controls on an ongoing basis, taken by prior reservation from the sibling Automated Technical Control Compliance Monitoring. That outcome declined the enhancement and recorded that it attaches to who performs the monitoring and goes with the assessor-selection element reserved for this outcome. The assignment activity below names assessors for every cycle in the calendar, including the annual review's, which is why the enhancement is not split with Annual Security Review.
- **Declined:** CA-2(2) is left to Annual Security Review, since its subject is which forms of assessment are included as part of a control assessment, a methodology decision that outcome's scope activity makes. The Artificial Intelligence domain's Red Teaming and the Operate pillar's Adversary Emulation and Detection Validation each declined the enhancement for the Manage pillar's assessment apparatus, and both declinations resolve there rather than here. CA-7 at the base is not reopened. Its strategy, metric, and frequency elements are the sibling Continuous Monitoring Plan (ConMon)'s. This outcome realizes the frequencies that plan fixed as dated cycles rather than establishing a second cadence, on the same basis Automated Technical Control Compliance Monitoring's scheduling activity records for its own ordering. CA-1 is likewise not opened. The reservation Security Policy Framework wrote naming this outcome alongside the ConMon is discharged at the ConMon under the plan-type consolidation pattern that outcome records. The calendar is a procedure documented in that plan rather than a separate one. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the calendar covers the whole tailored control set, which is implemented across the program's enterprise estate wherever it operates.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed because a schedule that omits the control-system or isolated enclave produces a completion report the AO reads as covering them.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** every component class is listed because the tailored control set the calendar schedules spans the whole boundary rather than a subset of it.
- **AI/ML System, OT/ICS Device:** named explicitly because controls implemented on the model estate and the control-system estate are the ones a conventionally scoped assessment calendar is most likely to leave unscheduled.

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

**Supplemental Guidance:** Draw the control list from the Authorization Management capability's Security Controls Traceability Matrix (SCTM) rather than restating the tailored set here. The Risk domain's Security Assessment Plan Development and Authoring records the same reason for its own list. A calendar built from a second copy eventually schedules a control the AO retailored out and skips one the AO added.

Tier by how quickly a control's implementation decays and by what its failure costs rather than distributing families evenly. A tier structure that places everything on an annual cycle has restated the ConMon's frequency instead of producing a schedule.

Each scheduled cycle runs against the Security Assessment Plan, whose revision activity already records that this outcome sets which controls a given cycle covers. Thus, what is produced here is the sequence and the dates rather than the procedures.

#### CO-2.2.2: Assessor Assignment and Coordination

**Description:** Name the assessor or assessment team for each scheduled cycle, determine the independence that cycle requires, and coordinate access, scheduling, and any external organization's assessment results the program will leverage instead of assessing a control itself.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-2 (partial), CA-2(1) (full), CA-2(3) (full), and CA-7(1) (full) mappings in full. Independence is a property of the reporting line rather than of the employer. An assessor who reports to the system owner whose controls they are assessing is not independent however the contract is written. Stating that test in the assignment record prevents the question from being reopened during the assessment.

Settle the acceptance requirements for leveraged external results in advance. Name what a cloud provider's authorization package or a shared-service provider's assessment must contain and how recent it must be, because a decision to inherit a control assessment made under schedule pressure is the one that later has to be defended. The enhancement applies to the inherited and common controls the SCTM records.

Where an independent assessor is engaged, the assessment plan is authored with them rather than handed to them, which the Risk domain's Security Assessment Plan Development and Authoring records from its side.

#### CO-2.2.3: Assessment Completion Tracking and Reporting

**Description:** Track each scheduled cycle from assignment through to a delivered determination, and report cycles completed, slipped, and not started against the calendar so a control that has gone unassessed past its tier's interval is visible as a finding rather than as a blank.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The row worth surfacing is the control whose last determination has aged past its tier's interval. On any view that carries a determination without the date it was reached, that control reads exactly like one assessed last week and found satisfied.

It surfaces through the sibling Compliance Evidence Collection and Retention's Compliance Posture Dashboard rather than through a tracker of its own, since that dashboard's control status against evidence age panel is built for this comparison. The determinations themselves are documented and delivered through the Risk domain's Security Assessment Report (SAR). What is reported here is whether the cycle ran. That is a different question, and it is the one an AO asks first when a package arrives thin.

### CO-2.3: Annual Security Review

**Description:** Once a year the program owes an answer to whether its controls are implemented correctly, operating as intended, and producing the intended outcome across the whole boundary, rather than only in the parts that happened to get looked at. Define the scope and methodology for the cycle, execute it, and document a determination and its supporting evidence for every control in scope, validating that policies are established and that implemented controls operate consistently across the estate rather than only where the review looked hardest. Route what it finds into the register and the plan of action the program already keeps. Keep the cycle distinct from the Audit Management capability's Internal Audit Program, which examines whether the program follows its own processes while this outcome determines whether the tailored controls are effective, since merging the two yields one exercise that answers neither question completely.

**NIST Control Mapping:**

- **CA-2 (partial):** claimed for the element requiring the controls in the system and its environment of operation to be assessed at an organization-defined frequency to determine the extent to which they are implemented correctly, operating as intended, and producing the desired outcome, which this outcome performs annually. The claim is disjoint by element from the three others the control is split across. The Risk domain's Security Assessment Plan holds plan development and approval, its Security Assessment Report (SAR) holds report production and results provision, and the sibling Control Assessment Scheduling holds assessor selection. The full reasoning for the split, and how it reconciles against the passages that reserved CA-2 for this capability by name, is recorded once under Security Assessment Plan and again under Control Assessment Scheduling and is not repeated here. The Risk domain asked this capability to record one arrangement from its side. The findings this cycle produces are reported through Security Assessment Report (SAR) rather than through a second report format, which keeps one account of what the program's assessors determined.
- **CA-2(2) (full):** including specialized forms of assessment as part of the control assessment at a defined frequency, where the enhancement's selection list names vulnerability scanning, malicious user testing, insider threat assessment, and automated security test cases among other things. Two prior passages declined it and pointed at the Manage pillar's assessment apparatus. These were the Artificial Intelligence domain's Red Teaming for malicious user testing and the Operate pillar's Adversary Emulation and Detection Validation for security instrumentation and automated security test cases. Both resolve here, because the exercises those outcomes run are techniques the annual cycle draws on, and what the enhancement asks is which of them the program includes in a control assessment and how often. That is the scope and methodology activity's decision.
- **CA-7(5) (full):** employing actions to validate that policies are established and that implemented controls are operating in a consistent manner, taken by prior reservation from the sibling Automated Technical Control Compliance Monitoring. That outcome declined the enhancement on the ground that reaching a determination about results is this capability's function, and it recorded that a program building a consistency analysis should record the enhancement here. The claim is full rather than partial for two reasons. First, the technical compliance view that outcome maintains is an input the determination is read from rather than a second slice of the enhancement. Second, nothing else in the framework asks whether the same control is implemented consistently across enclaves.
- **Declined:** CA-7 at the base and its other enhancements are not reopened. The strategy, metric, and frequency elements are the sibling Continuous Monitoring Plan (ConMon)'s, and CA-7(1) is the sibling Control Assessment Scheduling's. CA-7(3) is split between the ConMon and the Application domain's STIG Risk Tracking, CA-7(4) is that domain's Architecture Risk Tracking's, and CA-7(6) is split between its Compliance Evidence Collection Automation and the sibling Automated Technical Control Compliance Monitoring. CA-6 is not reopened, since the Authorization Management capability's Authorization to Operate (ATO) Process and Ongoing Authorization hold it between them, with CA-6(1) and CA-6(2) declined there. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, which is why the integration activity below opens items there rather than carrying milestones of its own.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the review's determination is about the authorization boundary as a whole, and the enterprise estate is where most of the controls in scope are implemented.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed because a cycle that silently omits the control-system enclave or the isolated enclave produces a determination the AO will read as covering them.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** every component class is listed because the annual determination is reached about the whole boundary rather than about the parts that happened to get looked at.
- **AI/ML System, OT/ICS Device:** named explicitly because the model estate and the control-system estate are the surfaces a whole-boundary cycle is most likely to omit silently, and the omission is invisible in the resulting determination.

**Security Impact:** Moderate, because automated compliance monitoring and scheduled assessments partially compensate. Without this review, however, drift across the whole boundary goes unexamined until it has already broken a control.

#### CO-2.3.1: Annual Review Scope and Methodology Definition

**Description:** Fix which controls the annual cycle covers, which examine, interview, and test methods determine effectiveness for each, and which specialized forms of assessment the cycle includes, such as vulnerability scanning, malicious user testing, and insider threat assessment.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the selection half of the outcome's CA-2(2) (full) mapping and defines the actions its CA-7(5) (full) mapping employs.

The standing procedures come from the Risk domain's Security Assessment Plan rather than being written fresh here. What this activity settles is which of that plan's procedures the annual cycle runs and which specialized forms it adds. Any procedure defect the cycle exposes is fed back through that plan's revision activity instead of held as a parallel methodology.

Scope the cycle across the whole boundary, and state the omissions explicitly where a surface genuinely cannot be assessed in the window. An unstated omission reads as coverage in the resulting determination. Choose the specialized forms against what the program's threat picture actually says rather than including all of them, since a review that commits to insider threat assessment and malicious user testing in the same window as the full control set will drop something without deciding to.

#### CO-2.3.2: Annual Review Execution and Findings Documentation

**Description:** Execute the cycle against the defined scope, recording for every control in scope a determination of whether it is implemented correctly, operating as intended, and producing the intended outcome, along with the evidence examined and the specific weakness behind any determination other than satisfied.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the assess-the-controls element of the outcome's CA-2 (partial) mapping, the execution half of its CA-2(2) (full) mapping, and the performing half of its CA-7(5) (full) mapping. The actions themselves were defined in the sibling scope activity.

The consistency determination is the finding only a whole-boundary cycle produces, such as one control implemented three different ways in three enclaves with each implementation locally satisfied. It is reached by comparing implementations across the estate rather than by assessing each in isolation. Record a determination for every control the scope placed in the cycle, including the satisfied ones. The Risk domain's SAR Development and Authoring records the reasoning, namely that a record listing only failures cannot demonstrate coverage.

The Recurring cost is rated High because the assessment labor itself is ordinarily the program's largest recurring compliance expenditure, whether bought as a services engagement or staffed internally. The contracting and coordination overhead around it sits with the sibling capability's Assessor Assignment and Coordination.

#### CO-2.3.3: Annual Review Findings Integration into Risk Register/POA&M

**Description:** Open a POA&M item for every weakness the cycle recorded that the program intends to remediate and a risk register entry for every one it intends to carry, linking each back to the determination it came from rather than restating it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Nothing here is a second plan of action or a second register, which is the position every finding-integration activity in this pillar has been given. The Risk domain's Plan of Action and Milestones (POA&M) holds the corrective action and the milestone, and the Risk domain's Risk Register and Tracking holds the carried exposure. Both already name this outcome as a finding source from their own side.

This activity exists to prevent a weakness with neither an item nor an acceptance. POA&M Item Creation and Tracking describes this mapping as running in both directions, and it is the one an assessor reconstructs first from a prior cycle's findings. An exposure the program decides to carry rather than remediate is accepted through the authority tiers of the Risk domain's Risk Acceptance Process rather than by the review team. That way it inherits an expiration date instead of becoming permanent by inattention.

## CO-3: Audit Management

Audit Management is how the program handles being examined, whether it arranged the examination itself or an outside body did. It has two halves. The first runs the program's own periodic check on whether the processes it has written down are the processes people actually follow, which is a question no control assessment asks directly and no process owner reliably asks about their own work. The second receives an outside body's audit, assembles what that body asks for from evidence the program already holds, and carries what it finds through to closure. Neither half keeps its own population of findings. Instead, both feed the registers and the plan of action the rest of the pillar already maintains, so an audit finding competes for remediation attention on the same terms as every other exposure.

### CO-3.1: Internal Audit Program

**Description:** A plan approved two years ago and never opened since is indistinguishable at rest from one the program runs to the letter. Charter an internal audit function independent enough to examine whether the program's plans, procedures, and governance activities are executed as written. Run it on a scope and cadence that reach every process the program owes rather than only those with a convenient trail to follow, and record each divergence between documented process and observed practice as a finding. Verify remediation by re-examining the process rather than by accepting the owner's account that it has changed.

**NIST Control Mapping:**

- **PM-14 (full):** no other outcome in the framework claims the control. The control's subject is a process for ensuring that the organization's plans for security and privacy testing, training, and monitoring are developed, maintained, and continue to be executed, together with a review of those plans for consistency with the organizational risk management strategy and organization-wide priorities for risk response. That ensuring is the whole of what the control asks for, and it is exactly what an audit function does. The plans themselves are authored elsewhere and carry their own citations. The sibling Continuous Monitoring Plan (ConMon) holds CA-7's strategy, metric, and frequency elements, and Policy and Awareness's Security Awareness and Training Program holds AT-2, AT-3, and AT-4. The Response domain's Incident Response Plan Testing and Exercises holds IR-3, and the Recovery domain's Backup Recovery Testing and Disaster Recovery Capabilities split CP-4 between them. A claim on the process that checks they are still being run reopens none of these. The claim is full rather than partial for two reasons. First, nothing else in the framework performs an oversight function over the plan population as a whole, since each plan owner reviews only their own document on their own cadence. Second, the review element resolves here as well. The risk management strategy the plans are read against belongs to the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition. The organization-wide risk response priorities belong to its Risk-Based Remediation Prioritization, and this outcome reviews against both rather than setting them. This is the same arrangement the Risk domain's Plan of Action and Milestones (POA&M) records for PM-4's identically worded review clause. PM-14 has no enhancements in SP 800-53 Rev 5. The outcome's own scope is wider than the control's, since the audit reaches the Identity domain's Account Management Plan (AMP), the Device and Infrastructure domain's Configuration Management Plan (CMP), and the governance procedures the Manage pillar establishes rather than only the testing, training, and monitoring population. That surplus carries no additional citation.
- **Declined:** the boundary the sibling Annual Security Review drew from its side is honored rather than blurred. That outcome determines whether the tailored controls are implemented correctly, operating as intended, and producing the intended outcome, while this one determines whether the program does what its own documents say it does. The two questions fail independently. A control can be effective while the procedure governing it is followed by one team and improvised by two others. Likewise, a procedure can be followed exactly while the control it prescribes does not work, so a program that merges the exercises answers neither completely. CA-2 is accordingly not claimed here, since its four-way split across the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and the siblings Control Assessment Scheduling and Annual Security Review is recorded there. Neither are its enhancements, with CA-2(1) and CA-2(3) held full at Control Assessment Scheduling and CA-2(2) full at Annual Security Review. CA-7 and its enhancements are fully placed across the sibling capability, the Application domain's STIG Risk Tracking and Architecture Risk Tracking, and the sibling Automated Technical Control Compliance Monitoring, and are not reopened. In any case, an internal audit is not continuous monitoring in the control's sense, because its subject is the program's conduct rather than the controls' state. The AU family is deliberately not reached for. Its subject is the system audit record, namely its generation, review, analysis, reporting, retention, and protection, which is a different sense of the word from an organizational audit engagement. That family is already held across the Operate pillar by Correlated Threat Detection and Analytics, Identity Threat Detection, SIEM Capabilities, Log Retention Strategy, and Audit Log Integrity Protection among others. An audit engagement reads those records as evidence rather than producing or governing them, so a citation here would claim their production a second time. CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, which is why the findings activity below opens items there instead of holding milestones of its own. PM-1 and CA-1 are likewise untouched, since the policy tier is Security Governance Structure's Security Policy Framework's and its currency is Policy and Awareness's Policy Lifecycle Management's. A finding that a policy is out of date routes to those owners rather than being fixed inside an audit report.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** process adherence is a property of the people and procedures covering the whole boundary rather than of any one hosting model, so the audit population follows the program wherever it runs.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the enclaves an audit most reliably skips are the ones whose evidence is hardest to reach, the control-system enclave and the isolated enclave, which is precisely where undocumented local practice accumulates.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** the plans, procedures, and governance activities the audit examines govern the whole of the program's estate, so no component class sits outside the population the audit scope has to reach.
- **AI/ML System, OT/ICS Device:** named explicitly rather than left to a general clause, since these are the surfaces whose procedures are most often improvised locally and least often examined.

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

**Supplemental Guidance:** This activity carries the implement-a-process element of the outcome's PM-14 (full) mapping. Independence is a property of the reporting line rather than of the auditor's employer, which is the same test the sibling capability's Assessor Assignment and Coordination states for assessors. The test bites harder here because the processes most worth auditing are the security organization's own. For example, an ISSM auditing the plans the ISSM wrote has performed a self-review under another name.

Enumerate the in-scope population by naming the plans and procedures rather than by describing a category. A scope written as all program processes audits whichever ones the auditor can get records for. Record which position owns each plan or procedure so a finding has somewhere to go.

State the finding criteria in advance. The argument worth avoiding mid-engagement is whether a documented step nobody performs is a finding or an outdated document. The answer is that it is one of the two, and the charter should say which evidence settles it.

#### CO-3.1.2: Audit Schedule/Cadence and Execution

**Description:** Lay out the audit schedule against the ConMon's approved cadence and the risk the program's remediation priorities attach to each process, then execute each engagement by comparing the documented process against the records it should have produced, the system state it should have left, and the accounts of the people who perform it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the developed-and-maintained and continue-to-be-executed determinations of the outcome's PM-14 (full) mapping and its review-for-consistency element. The review reads each plan in scope against the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition and against Risk-Based Remediation Prioritization's ordering. It does not read them against the auditor's own sense of what matters.

The record is what makes an audit an audit. A process that leaves no artifact behind cannot be shown to have run, and a finding that it produces none is more useful than an interview in which everyone agrees it does. Interview the people who perform the process rather than the ones who own it, since the divergence being looked for is almost always between what the owner believes happens and what the performer has quietly found workable.

Schedule against risk instead of rotating evenly, because a program that audits everything once every three years audits nothing usefully. The processes worth reaching first are the ones whose failure would go unnoticed until an incident.

#### CO-3.1.3: Audit Findings Tracking and Remediation Verification

**Description:** Track every audit finding to a disposition and verify remediation by re-examining the process itself rather than by accepting the owner's account, opening a POA&M item for any finding that will not close inside the program's remediation window.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Nothing built here is a second plan of action, which is the position every finding-tracking activity in this pillar has been given. The Risk domain's Plan of Action and Milestones (POA&M) holds the corrective action and the milestone. Its Risk Register and Tracking holds an exposure the program decides to carry rather than close. The findings surface for reading through the sibling Compliance Evidence Collection and Retention's Compliance Posture Dashboard, which already reads audit findings from this outcome rather than re-tracking them.

Verification by re-examination is the whole value of the activity. A process finding is closed by people changing what they do, and an owner who has updated the document has changed the description rather than the practice. A divergence the program decides to keep is resolved in one of two ways, namely by amending the document through Policy and Awareness's Policy Lifecycle Management or by granting a bounded deviation through its Policy Exception Management. The residual that deviation leaves is accepted through the Risk domain's Risk Acceptance Process so that it inherits an expiration date rather than becoming permanent by inattention.

The failure mode to design against is closing a finding by quietly rewriting the standard to match current practice. That is why an amendment runs through the policy owner and not through the audit report.

#### CO-3.1.4: Internal Audit Charter Periodic Review and Revision

**Description:** Review the internal audit charter on the program's defined cadence and whenever the audit function's mandate or the program's organizational structure changes, updating its scope, its independence and reporting-line arrangement, and its finding criteria to match.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control claim of its own. PM-14 has no enhancements in SP 800-53 Rev 5. Its whole clause set, namely the process being developed, maintained, continuing to be executed, and reviewed for consistency with the risk management strategy, is already discharged above by the sibling Internal Audit Charter and Scope Definition and Audit Schedule/Cadence and Execution activities. Neither PM-1 nor CA-1 is available to carry a review-and-update claim here either. Both were declined at the outcome level, since the charter is not the kind of document either control's policy tier reaches.

Instead, this activity closes a reflexivity gap that the outcome's own Description names. A plan approved once and never reopened is indistinguishable at rest from one the program runs to the letter. Without this activity, that would be true of the charter governing the audit function itself. The charter is the one document in this capability that audits every other process, and nothing else audits it against its own currency.

Revisit the independence and reporting-line arrangement first. A program that grows or reorganizes around the audit function is the one most likely to quietly compromise the arrangement Internal Audit Charter and Scope Definition established without anyone deciding to. Feed a revision into the schedule and finding-criteria content those sibling activities consume, rather than letting the updated charter stand as an isolated document nobody re-reads.

### CO-3.2: External Audit Coordination

**Description:** An audit notice arrives with a deadline already attached, and a program that begins organizing at that point argues its own scope from the back foot. Establish the intake path that routes an external audit request or notification to a named position for triage by requesting body, authority, scope, and deadline. Run the response through a single coordination point that assembles the requested artifacts from evidence the program already holds and reviews them for release, then carry each finding the auditor issues to a recorded closure on the auditor's books as well as the program's. Draw from the existing evidence repository and the existing registers throughout rather than standing up a parallel set for the engagement.

**NIST Control Mapping:** None

- **Declined:** no SP 800-53 Rev 5 control takes as its subject the receipt of, and response to, an audit that an external body conducts upon the program. The catalog's assessment apparatus describes assessments the organization arranges of its own systems and results it chooses to consume, and an engagement the program does not commission, cannot scope, and answers on someone else's schedule is the mirror image of that. CA-2(3) was the closest call and is declined twice over. Its subject is leveraging the results of an assessment performed by an external organization in place of assessing a control oneself. That runs in the opposite direction from this outcome, because the program there is the consumer of somebody else's assessment rather than its subject. It is also claimed full at the sibling Control Assessment Scheduling, whose Assessor Assignment and Coordination settles the acceptance requirements a leveraged result must meet, so a full claim is not available to be split in any case. CA-2(1) and CA-7(1) are held full at that same outcome and CA-2(2) and CA-7(5) full at the sibling Annual Security Review, and none of them is reopened. CA-2 at the base is split four ways across the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and those two siblings, and no element of it describes this outcome regardless, since nothing is assessed here. The AU family is not reached for, on the same reasoning the sibling Internal Audit Program records. An audit record is not an audit engagement, and the family is held across the Operate pillar by Correlated Threat Detection and Analytics, SIEM Capabilities, Log Retention Strategy, and Audit Log Integrity Protection among others. PM-14 is the sibling Internal Audit Program's, since its subject is the program's oversight of its own plans, and an external body's engagement is not a plan the program executes. SI-12 is not reopened for the response set. The sibling Compliance Evidence Collection and Retention operates the program's evidence repository and its retention rules, and this outcome draws a dated subset from it for a specific request. That is the same draw-rather-than-duplicate relationship the Authorization Management capability's Authorization Package Compilation records for the authorization package. The boundary against that outcome is audience and instrument rather than activity. Authorization Package Compilation assembles the package for the AO under the program's authorization process. This outcome instead answers a body outside that process, such as an inspector general, a service audit agency, a customer's assessment team, or a certification body, whose request arrives with no predefined package structure and often no prior relationship. SR-8 is not reached for either. The Third-Party and Supply Chain Governance capability's Contract Security Requirements holds it full for agreements with supply chain entities covering notification of compromises and of assessment or audit results, which is the program receiving audit results from a supplier. The same boundary separates this outcome from the right-to-audit clause that capability's Standard Security Clause Library maintains and from the assessments its Vendor Security Risk Assessment performs. Those are audits the program conducts, while this outcome covers audits the program undergoes. PM-6 is the sibling capability's Compliance Posture Dashboard's, and CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s, which is why the findings activity below binds to items there. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Authorization Package Compilation and the sibling Regulatory Compliance Mapping each recorded. The framework's own gap identification step, described in the Control Mapping Methodology, is where a program whose AO has tailored in an audit-response requirement from outside the catalog should record it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** an external audit reaches whatever the requesting body's authority covers, without regard to how the evidence answering it happens to be hosted.
- **Air-Gapped/Isolated:** carried with the exception that evidence held in the isolated enclave has to be extracted and reviewed by hand before it can leave, which the packaging activity records.

**Affected Components:**

- **Backup/Archive Repository:** the evidence repository a response set is drawn from rather than duplicated for. What this outcome touches is the evidence and its release path rather than the surfaces the audit asks about, each of which is already represented by the outcome whose evidence answers the question. CI/CD Pipeline is accordingly not carried, unlike in the sibling Compliance Evidence Collection and Retention, because no activity here receives anything on a feed.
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

**Supplemental Guidance:** Recording the authority is what makes the rest of the response answerable. The scope a requesting body is entitled to reach is settled by the instrument it audits under. That instrument may be a statute, a contract clause the sibling Regulatory Compliance Mapping's register already carries, or an interconnection agreement held by the Authorization Management capability's System Interconnection Agreements (ISA/MOU/MOA). A request exceeding that instrument is negotiated before it is answered rather than after.

Route intake to a named position rather than to an inbox, because an audit notice that arrives at a program manager, a contracts officer, and an ISSM simultaneously produces three partial responses and no record of which one the auditor received. Triage on arrival is worth the small effort it costs. An engagement scoped to a single control family and one scoped to the whole boundary need different amounts of the program's calendar, and that difference is negotiable only at the beginning.

#### CO-3.2.2: Audit Evidence Packaging and Response Coordination

**Description:** Coordinate the response through a single point that assembles the requested artifacts from the program's evidence repository, reviews each one for classification, marking, and releasability before it leaves the program, and records what was furnished to whom on what date.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Assemble from the sibling Compliance Evidence Collection and Retention's repository rather than asking each artifact's author for a fresh copy. The Authorization Management capability's Authorization Package Artifact Inventory and Collection records the same reasoning for its own package. A set gathered a second time produces two versions with two dates and no way to say which one the auditor was shown.

The releasability review is the step that cannot be skipped under deadline pressure. An artifact correct for internal use may carry markings, third-party proprietary content, or aggregation sensitivity that changes what it is once it leaves the program. Additionally, an aggregate response is routinely more sensitive than any single document inside it. Keep the furnished record complete enough to reproduce the response later. The auditor's finding will be written against what they received, and a program holding only its current artifacts cannot reconstruct that.

Evidence held in the isolated enclave is extracted and reviewed by hand rather than pulled from the repository over a connection that does not exist. This is the exception the outcome records, and the extraction has to be planned into the response window rather than discovered inside it.

#### CO-3.2.3: External Audit Findings Tracking and Closure

**Description:** Track each finding the external body issues through the program's own registers to a recorded closure, furnishing whatever evidence of closure the auditor requires and confirming the finding is retired on the auditor's record as well as the program's.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** An external finding enters the same machinery as every other finding. It becomes an item on the Risk domain's Plan of Action and Milestones (POA&M) where the program intends to remediate, and an entry on its Risk Register and Tracking where it intends to carry the exposure. Acceptance runs through the Risk domain's Risk Acceptance Process rather than being decided by whoever coordinated the response.

The closure that counts is the auditor's, which is the difference between this activity and its internal counterpart. A finding the program considers fixed but the auditor has not retired stays open on the record the next engagement starts from. It then reappears there as a repeat finding, which most external bodies weight far more heavily than the original. Answer a finding the program disputes through the requesting body's own reconsideration path, and record the dispute as the disposition, since a finding neither closed nor contested defaults to accepted.

Carry the source instrument on each item so the population stays separable inside the shared registers. The sibling capability's Requirement-to-Control Mapping and Gap Analysis uses the same arrangement for the same reason.

## CO-4: Privacy Compliance

Privacy Compliance is the layer at which the program settles what it is permitted to do with personal information and who answers for that determination. The technical privacy work is built and rated elsewhere. The Artificial Intelligence domain's Privacy Requirements Definition, Training Data Privacy Controls, Inference-Time PII Handling, and Privacy-Attack Testing hold the model estate's privacy work. Likewise, the Data domain's Data Discovery, Labeling, and Classification and Data Minimization Requirement Definition hold the classification and minimization determinations the whole program runs on. However, none of them supplies a standing privacy function with a named official behind it, or an assessment performed before a new system is built or a new collection begins. That is what this capability adds, and it is what an assessor asks for first when the boundary contains personal information.

### CO-4.1: Privacy Program Management

**Description:** A privacy obligation with no standing owner is discharged by whoever happens to notice it, which for most programs means nobody until an inquiry arrives. Establish the privacy program by chartering it, issuing the privacy policy and procedures that govern how the program collects, uses, retains, discloses, and disposes of personal information, appointing the official accountable for the program's privacy position along with the data stewards who carry it into each system, and maintaining the inventory of systems, applications, and projects that process personally identifiable information. Review the whole of it on a cadence, since a privacy position decays through changes in what the program collects rather than through anything a control assessment would flag. This outcome and its capability apply only if the program processes personally identifiable information at all, which is settled by whether the AO-approved tailoring includes the PT family and RA-8, and where none is processed these activities are tailored out rather than carried at a lower tier.

**NIST Control Mapping:**

- **PT-1 (full):** claimed here by a prior reservation that was made twice and made unusually. Security Governance Structure's Security Policy Framework holds the policy tier of fifteen other families and defers each family's procedures to a named plan-type deliverable. PT-1 is the single family it declined outright. It recorded that the control is left to this capability's Privacy Program Charter and Policy Development "whose subject is the privacy policy itself rather than the hierarchy it sits in." The Governance domain's Responsible AI Policy and Principles restated the same reservation by name when explaining why a responsible AI policy does not compete with the general privacy policy. Because no policy tier is held elsewhere, the claim is full rather than partial, and all three of the control's clauses land inside this outcome. The policy and its implementing procedures sit at the charter activity, the official designated to manage their development, documentation, and dissemination at the roles activity, and the review and update of both at the periodic review activity. PT-1 has no enhancements in SP 800-53 Rev 5, as is true of every policy-and-procedures control. The privacy policy nonetheless takes a place in the document structure Security Policy Framework defines, and it is approved, versioned, and reissued through Policy and Awareness's Policy Lifecycle Management rather than through a workflow of its own. That arrangement is what that outcome's declination left open rather than what it foreclosed.
- **PM-18 (full):** no other outcome in the framework claims the control. Its subject is the privacy program plan, and it is the privacy counterpart of PM-1 clause for clause. It covers the structure of the program and the resources committed to it, along with an overview of the requirements it answers to and of the privacy controls in place or planned against them. It also covers the role of the senior privacy official together with the identification and assignment of other privacy roles, and management commitment and coordination among organizational entities. Finally, it requires approval by a senior official accountable for the privacy risk being incurred, and periodic review and update. The boundary against PT-1 is subject rather than activity, and it is the same one Security Policy Framework draws between PM-1 and the family policy tier it issues. PT-1's subject is the policy that binds what people may do with personal information, while PM-18's is the plan describing the program that issues, resources, and staffs it. PM-18 has no enhancements in Rev 5.
- **PM-19 (full):** likewise claimed nowhere else, for the appointment of the official with the authority, accountability, and resources to run the privacy program. Its operative verb is appoint, which is the verb Security Governance Structure's ISSO/ISSM Appointment Letters identified in PM-2 and split away from Security Roles and Responsibilities on. That split is not repeated here, however, because the framework carries no separate privacy appointment outcome, so definition, assignment, and conferral all fall to one activity. Where the program issues the privacy official's designation as a formal letter, it is filed and tracked in that outcome's register rather than in a second register maintained here. That supports its record without opening a second claim on PM-2. PM-19 has no enhancements in Rev 5.
- **PM-5(1) (full):** claimed by prior reservation. The AI/ML Governance capability's AI/ML Use Case Inventory holds PM-5 partial for the AI/ML portion of the system inventory, treats the program's full system inventory beyond that slice as a deliberate scope decision rather than an open gap, and states that the enhancement's subject, an inventory of the systems, applications, and projects that process personally identifiable information, belongs to this outcome. The register is established by the charter activity, populated through the sibling Privacy Impact Assessments (PIA)'s PIA Trigger Criteria and Intake Process, since a system tripping the PIA trigger is by definition one that processes personal information, and updated at the defined frequency by the review activity. The base PM-5 is not reopened.
- **AT-3(5) (full):** also claimed by prior reservation. Policy and Awareness's Security Awareness and Training Program holds AT-3 full and records that AT-3(5) is left here. This outcome determines the personnel who process personally identifiable information and the content their instruction requires, while the instruction itself is delivered as curriculum under that capability's Role-Based Specialized Training rather than as a parallel training program. This is the arrangement Third-Party and Supply Chain Governance's Hardware and Firmware Provenance Verification records for SR-11(1) and cites this outcome as the pattern for. Neither AT-2 nor the AT-3 base is reopened.
- **PM-22 (full):** claimed for the control's subject, which is a process for an individual, or the data steward holding a record on their behalf, to have inaccurate personally identifiable information corrected or amended. The control also requires the mechanism that carries an approved correction into the authoritative system of record and every downstream system or recipient that received the uncorrected value. Both clauses are one activity's work rather than two. The sibling PII Accuracy and Correction Request Handling runs the request-and-adjudication path the first clause requires and the propagation the second requires. It reads the recipients to notify from the register the charter activity establishes rather than reconstructing them at request time. The claim is full because PM-22 has no enhancements in SP 800-53 Rev 5 and no other outcome in the framework performs either clause. The Data domain's classification and minimization determinations bound what is collected and retained, but they do not correct a value once it is found wrong. The claim is disjoint from PM-19's designation of the privacy official and from the charter's inventory, both of which the correction activity consumes rather than duplicates. The official adjudicates a correction the data steward disputes, and the inventory tells the activity which systems hold the record, but neither of those activities runs the correction itself.
- **Declined:** seven further privacy controls in the PM family were examined and none is claimed, because this outcome has no activity performing them and the framework's discipline is to record a residual rather than absorb it. PM-20's subject is a public-facing central resource webpage through which the public reaches the privacy program. That obligation runs to the department rather than to a program operating inside a closed authorization boundary, and a closed boundary has no means of discharging it. PM-21, PM-26, and PM-27 cover an accounting of disclosures, complaint intake and redress, and privacy reporting to oversight bodies respectively. Each is a department- or agency-level Privacy Act obligation that runs beyond a single program's closed accreditation boundary in the same way PM-20's does. Each is therefore declared outside SABER scope rather than carried as an open gap. PM-21's accounting of disclosures in particular sits on the same Privacy Act System of Records boundary this outcome leaves unclaimed under PT-6. PM-24 applies only where the program conducts a computer matching program under PT-8, which nothing in the framework establishes. PM-23 is not claimed because no data governance body is chartered anywhere in the framework, since the Data domain's Data Management Plan (DMP) consolidates those determinations into a document rather than into a standing body. PM-25 is left to the Data domain's Data Minimization Requirement Definition, which holds SI-12(2) for minimizing personal information in test, training, and research data and is stated there to be the framework's single holder of the minimization determination. A second claim on the same subject from a different family would put two owners on one decision. The rest of the PT family is likewise unclaimed, because PT-4's consent, PT-5's privacy notice, PT-6's system of records notice, PT-7's specific categories, and PT-8's matching requirements each describe an instrument no outcome in the framework issues. PT-5 in particular was already examined and declined by the Artificial Intelligence domain's Model Card Generation, and the position taken there holds here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a privacy obligation attaches to the program rather than to a hosting choice, so the charter, the policy, the appointments, and the inventory are the same work in every enterprise environment the program runs in.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** listed specifically because these hold the records most reliably absent from a privacy inventory, the operator and badge data an isolated enclave keeps locally and the imagery and telemetry a control system accumulates.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** every enterprise component class is listed because the inventory the charter activity maintains has to reach wherever personal information is held, moved, presented, or derived, and the policy binds all of it equally.
- **AI/ML System:** the model estate sits on the same inventory and under the same policy, even though the technical privacy controls over training data and inference are built and separately rated by the Artificial Intelligence domain.
- **OT/ICS Device:** the imagery, badge, and operator records a control system accumulates are the holdings nobody thinks of as records, which is exactly why they go missing from a privacy inventory that is not deliberately scoped to include them.

**Security Impact:** Moderate, since the Data and Artificial Intelligence domains build and rate the technical protections over personal information separately. What goes uncompensated is accountability and visibility rather than enforcement, namely a program with no named privacy owner and no list of what processes personal information.

#### CO-4.1.1: Privacy Program Charter and Policy Development

**Description:** Charter the privacy program and author the privacy policy and its implementing procedures, fixing how the program collects, uses, retains, discloses, and disposes of personal information, the structure and resources the program receives, the requirements it answers to, the senior official who approves it, and the obligation to maintain a standing inventory of systems processing personally identifiable information under it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PT-1 (full) policy and procedures clause and the substance of its PM-18 (full) mapping. It also establishes the register the PM-5(1) (full) claim rests on, and it states the instruction content that AT-3(5) (full) requires of the personnel the next activity names.

Write the procedures alongside the policy rather than after it. A privacy policy stating that collection must be authorized and minimized, with nothing saying who decides and against what, is the document most reliably cited in a finding and least reliably followed. Draft with counsel and the mission owners rather than inside the security organization, since almost every clause constrains what the mission may collect rather than how a system is engineered, and the mission will route around a privacy policy it reads as advisory.

The document sits outside the family hierarchy that Security Policy Framework issues, which is why that outcome declined PT-1 entirely. However, it is versioned, approved, and republished through Policy Lifecycle Management like every other program policy. A bounded departure from it is granted through Policy Exception Management rather than by informal agreement.

#### CO-4.1.2: Privacy Roles and Responsibilities Definition

**Description:** Appoint the official accountable for the program's privacy position with the authority and resources to carry it, name the data steward responsible for each system that processes personal information, and identify the personnel whose work involves that processing so their required instruction can be scoped.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-19 (full) mapping, the designation clause of its PT-1 (full) mapping, the roles clause of its PM-18 (full) mapping, and the personnel determination behind AT-3(5) (full). Authority and resources are the operative words in PM-19, and they are the ones an appointment most often lacks. An official who cannot question a mission owner's collection, or who holds the title alongside a full engineering workload, produces a privacy position on paper and none in practice.

Data stewards are where the program layer actually reaches the system layer. Binding one to each system on the personally identifiable information inventory makes an assessment answerable by somebody other than the privacy official. Bind to positions rather than to individuals, and reconcile against Security Governance Structure's Role Assignment and RACI/Responsibility-Matrix Documentation rather than keeping a second matrix, on the reasoning that outcome records. Where the designation is issued as a formal letter, it is filed in ISSO/ISSM Appointment Letters' register.

The recurring cost figure is the staffing commitment rather than tooling. It is the line most often deleted in favor of collateral duty, and that decision makes the rest of this capability nominal.

#### CO-4.1.3: PII Accuracy and Correction Request Handling

**Description:** Establish a process for an individual, or the data steward acting for them, to request correction or amendment of inaccurate personally identifiable information, and propagate each approved correction to the authoritative system of record and to every downstream system or recipient the personally identifiable information inventory shows received the uncorrected value.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-22 (full) mapping. Read the systems to notify from the personally identifiable information inventory that the charter activity establishes rather than reconstructing a recipient list at request time, since the inventory is already the record of everywhere a given data element is known to live.

Route a correction the data steward disputes, or one that touches a system outside the steward's own authority to change, to the privacy official named under Privacy Roles and Responsibilities Definition for adjudication. This follows the same designated-authority reasoning that outcome applies to every other privacy determination it does not resolve at the system level. Log the request, the disposition, and the systems notified even where the request is declined. A correction process with no record of its own declines is indistinguishable from one that grants every request without review.

This activity does not reopen the sibling Privacy Impact Assessments (PIA) outcome's determinations of authority, purpose, or retention. Correcting a value the program is authorized to hold is a different act from assessing whether the program should hold it at all. Thus, a correction request that surfaces a question about the latter is routed to that outcome's PIA Trigger Criteria and Intake Process instead of resolved here.

#### CO-4.1.4: Privacy Program Periodic Review

**Description:** Review the charter, the privacy policy and procedures, the role and steward assignments, and the personally identifiable information inventory on the program's defined cadence and after any change in what the program collects or the authority it collects under, correcting whatever no longer matches how the program operates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the review and update clauses of the outcome's PT-1 (full) and PM-18 (full) mappings and the defined-frequency update element of its PM-5(1) (full) mapping.

The finding worth designing the review around is a system on the inventory whose assessment is older than the processing it now performs. That finding routes to the sibling PIA Periodic Review/Reassessment on System Change rather than being corrected inside this review. The boundary against the sibling capability's Internal Audit Program is the one that outcome states from its side. An audit asks whether the privacy procedures written here are the procedures people follow, while this review asks whether they are still the right ones, and the two fail independently.

A gap the review cannot close by reassignment, most often an unfunded steward position, goes to the Risk domain's Risk Register and Tracking rather than being left open in the inventory, and an exposure the program elects to carry is accepted through its Risk Acceptance Process so that it inherits an expiration date.

### CO-4.2: Privacy Impact Assessments (PIA)

**Description:** Personal information enters a program through a collection nobody flagged far more often than through a system somebody assessed. Define the criteria that oblige a privacy impact assessment and run it before the system is developed or procured and before the collection begins, recording the authority the processing rests on, the purposes it is limited to, what is collected and from where, how it is used, shared, retained, and disposed of, and each risk the design carries with the mitigation chosen against it. Reassess when the processing changes rather than when the calendar turns, since a new data element, a new recipient, or a new purpose invalidates an assessment while the passage of time alone does not. Completed assessments are retained through the sibling capability's Compliance Evidence Collection and Retention and travel into the authorization package as Authorization Package Compilation artifacts, with their determinations reflected in the System Security Plan (SSP) rather than restated there.

**NIST Control Mapping:**

- **RA-8 (partial):** claimed for the population the control's own text describes and this capability is named for. That is an assessment conducted before information technology processing personally identifiable information is developed or procured, and before a new collection of such information is initiated, across the program's non-ML systems and collections. This claim and the two PT claims below are second, disjoint-by-population slices of controls the Artificial Intelligence domain's Privacy Requirements Definition holds partial. That outcome is named in each because the disjunction only holds if the two are read together. Privacy Requirements Definition holds the first slice, scoped by its own terms to what the program is permitted to do with personal information in an ML context. The Artificial Intelligence domain's Privacy-Attack Testing declined to reopen the control and named that outcome as holding it for the privacy impact assessment. That reservation is honored rather than displaced, since an ML use case's assessment continues to run through the design-time path that domain's AI Use Case Intake and Onboarding feeds rather than through the intake built here. RA-8 has no enhancements in SP 800-53 Rev 5, which Privacy Requirements Definition records. The base is therefore the maximum available specificity, and the population split has to be carried in this rationale rather than in the identifier.
- **PT-2 (partial), PT-3 (partial):** claimed on the same population basis, for determining and documenting the authority under which the general population's personal information may be processed and the purposes that processing is limited to. Both are literal privacy impact assessment content rather than a separate exercise. It is worth stating precisely which clauses are and are not taken. PT-2a and PT-3a are held here. PT-2b and PT-3c, restricting processing to what is authorized and to purposes compatible with those identified, are enforcement rather than determination. They run through the Data domain's Data Discovery, Labeling, and Classification and Attribute-Based Data and Application Access Enforcement (ABAC). Privacy Requirements Definition gave the same reasoning for citing both controls at the base rather than at their data-tagging and automation enhancements. PT-3d, monitoring changes in the processing of personally identifiable information and ensuring those changes conform to the requirements set for them, is held by the reassessment activity below. It is the element that makes this claim more than a restatement of the ML one. The Governance domain's Responsible AI Policy and Principles recorded that PT-2, PT-3, and RA-8 are left to Privacy Requirements Definition, and that statement is not displaced either. It was made to explain why an AI ethics policy does not compete with a privacy determination, at a point when this capability was undefined. What is taken here is only what that outcome's three partial claims left open.
- **Declined:** PT-2(1), PT-2(2), PT-3(1), and PT-3(2) are not claimed, since their data-tagging and automation subjects sit on the enforcement side of the boundary the PT claims draw. PT-3b, describing the purposes in public privacy notices, is not claimed either. It is PT-5's subject, which the Artificial Intelligence domain's Model Card Generation examined and declined. Since no outcome in the framework issues a privacy notice, it is recorded as a gap under the Control Mapping Methodology's gap identification step. RA-3 is deliberately not reached for, even though a privacy impact assessment is a risk assessment in form. RA-8 names the privacy assessment directly and is the more specific citation. RA-3 is also already divided three ways by granularity across the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation and the Governance domain's AI/ML Use Case Inventory. RA-2 is the Authorization Management capability's Security Categorization, whose information-type determinations bound this assessment rather than being produced by it. SI-12(1) and SI-12(2) are not reopened, because the Data domain's Data Minimization Requirement Definition holds the minimization decision and its Data Retention and Disposition Schedule Definition holds the retention schedule. An assessment records against both rather than issuing competing values.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the trigger, the assessment, and the reassessment attach to a system or a collection rather than to where it is hosted, so the same path runs across every enterprise environment the program fields into.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** retained on the basis Privacy Requirements Definition recorded for the same environments. A control system's or an isolated enclave's imagery, badge, and operator records carry identifiable information as readily as an enterprise dataset and are the collections least likely to be flagged for assessment without an explicit trigger.

**Affected Components:**

- **Storage/Database, Application/API, Compute:** the surfaces the assessment reaches are those that hold, present, or derive personal information, which is where a collection is actually instantiated. Network Infrastructure is excluded for the converse reason, transport not being processing in the sense the assessment reaches.
- **Directory/Platform Core Infrastructure, Identity Lifecycle and Governance:** the identity surface is cited at these sub-values rather than at the bare category. The directory entry and the proofing and enrollment record are where an identity platform actually holds personal information, while the authentication, workload-identity, and certificate functions built on it hold none of their own.
- **Device/Workstation:** locally held collections on user devices are processing in the sense the assessment reaches, and are a common source of the unassessed collection the trigger criteria exist to catch.
- **AI/ML System:** cited because a system can carry both populations, an assessment reaching the non-ML processing around a model whose own privacy determination runs through Privacy Requirements Definition.
- **Industrial Controller/SCADA:** the control-system surface is cited at this sub-value. It is retained at all on the basis Privacy Requirements Definition recorded for the same environment, since a control system's imagery, badge, and operator records carry identifiable information as readily as an enterprise dataset.

**Security Impact:** Moderate, because the Data domain's classification, minimization, and retention determinations partially compensate over what is held. That leaves the narrower but material gap of processing personal information with no written finding of its authority and no record of the purposes it is bound to.

#### CO-4.2.1: PIA Trigger Criteria and Intake Process

**Description:** Define the criteria that oblige an assessment, covering the development or procurement of any system that will process personal information and the initiation of any new collection of it, and establish the intake path that routes a triggered assessment to the privacy official and registers the system on the personally identifiable information inventory.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the trigger element of the outcome's RA-8 (partial) mapping. It is also what populates the register that the sibling Privacy Program Management holds under PM-5(1) (full).

Write the trigger against the collection and not only against the system. The collection that goes unassessed is almost always one added to a system already fielded and already assessed, such as a new field on a form, a new feed from a partner, or a new log recording who did what. Wire the trigger into paths teams already travel rather than relying on self-report, since the Application domain's Application Intake and Onboarding and the Artificial Intelligence domain's AI Use Case Intake and Onboarding both already collect a declared data profile. Additionally, the Device and Infrastructure domain's Asset Lifecycle Change Control performs a pre-change impact analysis that surfaces exactly this kind of change.

A use case arriving from the ML path routes to Privacy Requirements Definition instead, which is the population boundary the outcome records. An intake that quietly absorbs it produces two assessments of one system that will disagree within a year.

#### CO-4.2.2: PIA Execution and Documentation

**Description:** Conduct the assessment before the system is developed or procured and before the collection begins, documenting the authority the processing rests on, the purposes it is limited to, the personal information collected and its sources, how it is used, shared, retained, and disposed of, and the privacy risks identified with the mitigation selected against each.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PT-2 (partial) and PT-3 (partial) mappings and the substance of its RA-8 (partial) mapping. Running the assessment before fielding is the whole of the control's value, since an assessment run after fielding documents a decision rather than informing one. Every mitigation it identifies then arrives as a change request competing against a delivery schedule it will lose to. Get the authority finding in writing from counsel rather than inferring it from the fact that the program already holds the data, because possession is the weakest evidence of permission, and that inference is the one an inquiry tests first.

Retention periods and minimization limits are read from the Data domain's Data Management Plan (DMP) and Data Minimization Requirement Definition rather than decided here. A system needing a value neither supplies is a finding against those outcomes instead of a local exception.

A risk the assessment identifies and the program elects not to mitigate is accepted through the Risk domain's Risk Acceptance Process so that it inherits an expiration date. A risk the program intends to mitigate opens an item on its Plan of Action and Milestones (POA&M) rather than remaining a paragraph in an assessment nobody reopens.

#### CO-4.2.3: PIA Periodic Review/Reassessment on System Change

**Description:** Reassess an existing assessment whenever the system takes on a new data element, source, recipient, or purpose, or a changed retention period, and work through the assessed population on the program's cadence so no assessment omits processing the system has started or describes processing it has stopped.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries PT-3d, which is the monitoring of changes in the processing of personally identifiable information. It also carries the update dimension of the outcome's RA-8 (partial) mapping.

The change that invalidates an assessment rarely announces itself as a privacy change. A new recipient is agreed as a data-sharing decision, a longer retention is taken as a storage decision, and a new field is added as a product decision. None of these reaches the privacy official by any route the program has not deliberately built. The most reliable single source of those triggers is the Authorization Management capability's Security Impact Analysis (SIA), performed before a change is implemented, which is the connection the Authorization Management capability's SSP Periodic Review and Revision makes for the same reason. A program that wires the two keeps its assessments current without anyone auditing them for currency.

A change of purpose that no longer fits the original authority is not an update, and treating it as one is the failure this activity exists to prevent. Instead, it returns through the sibling PIA Trigger Criteria and Intake Process as a new determination rather than being amended into an assessment whose finding no longer supports it.
