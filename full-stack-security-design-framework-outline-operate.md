Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Operate

Operate covers the real-time defensive functions that maintain awareness of threats and restore normal operation once the Protect pillar's architecture is in place. Where Protect concerns prevention and architecture, Operate concerns the ongoing discipline of watching for failure, responding when it occurs, and returning affected systems to a known good state. The pillar is organized as an ordered sequence of three domains: Detection identifies anomalous activity and control failures as they happen, Response executes coordinated containment and eradication actions, and Recovery restores capability and continuity after an incident. This Detection, Response, Recovery progression is the FSSDF's most direct alignment with the NIST Cybersecurity Framework's own Detect, Respond, Recover core functions, three of the five it defines. Each domain feeds the next, so detection telemetry drives response decisions and response outcomes inform recovery validation. Throughout the pillar, the architecture accounts for cloud, on-premises, and OT/ICS environments alike, since defensive operations must hold across the full deployment footprint a DoW program operates.

## DE Detection

Detect converts the Protect pillar's defensive posture into active situational awareness by collecting telemetry and surfacing indicators of compromise as they emerge. The domain spans intelligent detection systems, comprehensive logging, and the SIEM platform that ties them together. Intelligent detection systems provide the analytic layer, including platform-native and correlated detection, XDR, adversary emulation and detection validation, enterprise threat hunting, deception technology, user and entity behavior analytics, network and OT intrusion detection, and identity threat detection. Comprehensive logging establishes the underlying evidence base across infrastructure, identity, application, network, and OT or legacy sources so that detections rest on complete and consistent data. The SIEM platform centralizes that data, applies correlation and detection rules, and enforces retention and time synchronization so events can be reconstructed accurately. Together these capabilities ensure that anomalies are seen early, attributed to the right entities, and preserved for the response actions that follow.

### DE-1 Intelligent Detection Systems

Intelligent Detection Systems is the analytic layer the Detection domain's opening names: the platforms, the detection content, and the analyst practice that convert collected telemetry into findings a responder can act on. It spans the detection services the program's own platforms already provide, the adversary emulation that proves those detections actually fire, cross-source correlation and threat intelligence enrichment, hypothesis-driven hunting, deception, behavioral analytics over users and entities, network and OT intrusion detection, and identity threat detection. What this capability owns is the analysis and the content behind it; the evidence base those analytics read is Comprehensive Logging's subject, and the platform they execute on is SIEM Platform's.

#### DE-1.1 Platform-Native Threat Detection

- **Description:** Every cloud platform, operating system, and managed service the program runs on ships with a detection service its provider already operates and updates, and a program that leaves those services switched off is paying for detection it never turned on. Enable the native detection services across the program's accounts, subscriptions, and platforms, tune their findings against the environment they are watching, assess what they do and do not cover against the techniques the program expects to face, close the gaps that assessment exposes, and hold the resulting alert stream to a quality analysts will still read six months in. This outcome establishes the detection floor the rest of the capability builds on rather than the correlation and analytics layered above it.
- **NIST Control Mapping:**
  - **SI-4 (partial):** claimed at the base as an independent claim scoped to the provider-native detection service layer: Platform-Native Detection Service Enablement and Tuning stands the monitoring capability up across the program's platforms, and Detection Capability Review with Addressing Detection Gaps establishes and maintains the monitoring objectives the base control's first part requires detection to be performed in accordance with. The scope is disjoint from the several SI-4 base claims the Protect pillar already holds at the secrets-exposure, endpoint, network-infrastructure, resolution, data-service, application, and ML surfaces, none of which observes what a cloud or platform provider's own detection service reports about the control plane and managed services it operates.
  - **SI-4(2) (partial):** claimed for the near-real-time automated analysis those managed services perform, a slice alongside Identity Platform Threat Detection and Hardening's identity-platform slice, Third-Party Application and SaaS Access Governance's SaaS slice, and Database and Storage Threat Detection's data-service slice, split from each by the event class analyzed: this claim covers the platform control plane, workload, and managed-service events the provider's own detection engine reasons over.
  - **Declined:** SI-4(1) is deliberately not claimed, the system-wide intrusion detection obligation being held by the Network and Environment domain's IDPS outcome, and SI-4(24) is left to the sibling Correlated Threat Detection and Analytics outcome, which owns the program-wide indicator lifecycle these services consume. No CA-7 claim is opened: the program's continuous monitoring strategy and its assessment cadence are the Manage pillar's Continuous Monitoring Program, and what Detection Capability Review contributes is a technical coverage assessment feeding it rather than a competing obligation.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the platforms, operating systems, and managed services the program runs ship a provider-operated detection service in each of these environments, and enablement and tuning is performed per account, subscription, and platform instance wherever they sit.
  - **Cyber-Physical System (OT/ICS):** omitted. Control-system equipment ships no provider-operated detection service of this kind; OT observation runs through the Network and Environment domain's passive path and is correlated by the sibling Network/OT Intrusion and Anomaly Detection outcome.
- **Affected Components:**
  - **Compute:** the workload estate whose runtime findings the provider's native detection services raise.
  - **Database Service, Object/File Storage:** the managed data services whose provider-operated detection is enabled and tuned alongside the compute surface.
  - **Directory/Platform Core Infrastructure:** the platform control plane whose activity the native detection engines reason over.
- **Security Impact:** High

##### DE-1.1.1 Platform-Native Detection Service Enablement and Tuning

- **Description:** Enable the detection service each cloud platform, operating system, and managed service provides across every account, subscription, and platform instance in the program's footprint, and tune each service's severity thresholds and suppression rules to the environment it is watching.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the deploy-the-monitoring-capability dimension of the outcome's SI-4 (partial) mapping and the whole of its SI-4(2) (partial) mapping, the provider's engine being the automated mechanism performing the analysis.

  Enablement is per account and per subscription rather than per organization, because the account created outside the landing zone is reliably the one the service was never turned on in, which makes coverage a property to be verified rather than assumed.

  It is not tagged Automate because it is ongoing provider-operated runtime detection rather than a pipeline-integrated gate replacing a manual review step, matching how the framework treats EDR sensor deployment.

##### DE-1.1.2 Detection Capability Review

- **Description:** Assess what the enabled detection services actually cover against the adversary techniques the program's threat model names, and record the covered, partially covered, and uncovered techniques as the standing statement of detection coverage.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the monitoring-objectives dimension of the outcome's SI-4 (partial) mapping, the control obliging detection to be performed in accordance with objectives an organization has actually stated rather than inherited from a vendor's defaults.

  Coverage is assessed against a technique taxonomy the program commits to and keeps, because a review that changes its frame of reference each cycle produces findings that cannot be compared to the last one. A claim of coverage is worth only what the sibling Adversary Emulation and Detection Validation outcome's testing says it is, so the review records which entries are asserted from documentation and which have been demonstrated.

##### DE-1.1.3 Addressing Detection Gaps

- **Description:** Assign an owner and a closure path to each uncovered technique the review identifies, choosing for each whether the gap is closed by a custom rule, an additional telemetry source, a new detection product, or a documented acceptance.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remaining monitoring-objectives dimension of the outcome's SI-4 (partial) mapping, the objectives being met rather than merely stated only when what they exclude is deliberately dispositioned.

  Most closures land as custom detection content, which is authored through the sibling Correlated Threat Detection and Analytics outcome's Custom XDR/Platform-Native Detection Rule Creation rather than built here; what this activity owns is the decision and the ownership. A gap the program accepts rather than closes is dispositioned through the Manage pillar's Plan of Action and Milestones (POA&M) capability, so that an accepted detection gap is visible in the same place as every other accepted risk.

##### DE-1.1.4 Alert Quality Optimization

- **Description:** Measure the true-positive rate, duplication, and analyst disposition time of each detection service's alert stream, and suppress, merge, or re-tier the rules whose output is not worth the attention it consumes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Alert quality is a control rather than an operational nicety, because a queue an analyst has learned to close without reading is indistinguishable from a detection that was never enabled, and that is the failure mode this activity exists to prevent.

  Suppression decisions are recorded in the CMP with the reason and an expiry, since a suppression written for a one-time migration and never revisited is how a real detection quietly disappears. It is Level 1 rather than an optimization tier because the mandatory detections above depend on being read.

##### DE-1.1.5 Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard

- **Description:** Build the dashboard that renders the program's detection coverage against the MITRE ATT&CK matrix, showing per technique which detections exist, which have been validated by emulation, and which remain uncovered.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The dashboard is what makes the review's output usable to someone who is not running it, which is why it is the capability's designated Visualize instance and why the validated state is rendered distinctly from the asserted one.

  It reads the emulation results the sibling Adversary Emulation and Detection Validation outcome produces rather than restating them, so a technique moves from covered to validated only when something has actually executed against it.

  It carries no independent control citation, presenting the coverage the outcome's other activities establish rather than adding a detection obligation of its own.

#### DE-1.2 Adversary Emulation and Detection Validation

- **Description:** A detection rule that has never fired against the technique it was written for is an assumption, and the program finds out which of its assumptions were wrong either in an exercise it designed or in an intrusion it did not. Field a breach and attack simulation platform that executes known techniques continuously against the fielded environment, run scoped adversary emulation campaigns that reproduce the tradecraft of the actors the program's threat model names, coordinate the purple team sessions in which emulators and defenders work the same timeline together, and carry every detection failure the exercises expose through to a fixed detection rather than a report. Success here is measured in detections that fired, not in techniques that were run, and a finding that cannot be closed within the program's remediation timeframes is carried as a POA&M item through the Manage pillar rather than left to age inside an exercise report.
- **NIST Control Mapping:**
  - **CA-8(2) (full):** claimed here by prior reservation: the Application domain's Penetration Testing outcome, which holds CA-8 (full) and CA-8(1) (partial), states explicitly that it does not claim CA-8(2) because a red team exercise is an adversary-emulation campaign measuring detection and response and therefore the Operate pillar's subject rather than a scheduled assessment of an application. This outcome is that subject, and its four activities map onto the enhancement completely: the emulation and purple team activities are the simulated adversary attempts the enhancement names, the exercise planning establishes the rules of engagement it requires them to run under, and the findings activity is what turns the result into a change. The two outcomes are complementary rather than overlapping, penetration testing asking whether a system can be compromised and this outcome asking whether the program would see it happening.
  - **Declined:** CA-2(2) is deliberately not claimed for the simulation platform even though the enhancement's selection list names security instrumentation and automated security test cases: the CA-2 assessment apparatus belongs to the Manage pillar, split between the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and the Compliance domain's Control Assessment Scheduling and Annual Security Review, which together own the program's formal assessment obligations, and this outcome would otherwise stand up a second assessment program beside it. RA-10 is likewise not claimed, hunting being the sibling Enterprise Threat Hunting Program's, and no SI-4 claim is opened, since nothing here monitors the system: the emulation exercises the monitoring the rest of the capability performs.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** emulation campaigns and simulation agents are run against the environment the program has actually fielded, wherever it operates it, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted. Executing adversary techniques against a live process network risks producing the safety consequence the detection exists to prevent; where a program requires OT-scoped validation, it is run against a representative test bench under the asset owners' rules rather than against the operating plant.
- **Affected Components:**
  - **Compute, Endpoint/Workstation:** the hosts the simulation platform's agents execute their technique library on and the workstations emulated tradecraft moves through.
  - **Identity Platform:** the credential theft, privilege escalation, and persistence techniques a campaign reproduces are exercised against it.
  - **Network Infrastructure:** lateral movement and command-and-control techniques are executed across it to establish whether the network detections fire.
  - **Application/API:** application-layer techniques are executed against the fielded services to establish whether the detections over them fire.
- **Security Impact:** Moderate

##### DE-1.2.1 Breach and Attack Simulation Platform Deployment

- **Description:** Deploy a breach and attack simulation platform with agents in the environments the program actually runs, and schedule it to execute its technique library continuously so each detection is exercised on a cadence rather than at an annual event.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is tagged Automate as the one exception in this outcome, on the framework's substance-based test: the platform is a tool-driven check executing at volume and on a schedule, replacing a manual validation of each detection that no team performs at this frequency, which is the same reasoning that tags Vulnerability Scanning and Passive Network Baseline Profiling. The exclusion the framework applies to penetration testing and red teaming holds for this outcome's other three activities, which are human-led exercises rather than tool-driven checks.

  Technique selection is bounded by what is safe to execute against a production environment, and destructive techniques are either simulated in a non-executing mode or confined to a test environment; a platform configured without that boundary becomes the outage it was fielded to prevent.

  It is Level 3 because continuous automated validation sits above the mandatory detection floor, the emulation exercises below being the minimum way a program learns whether its detections work.

##### DE-1.2.2 Adversary Emulation Exercise Planning and Execution

- **Description:** Scope each emulation campaign to the tradecraft of a specific actor the program's threat model names, agree the rules of engagement and the safety stops with the system owners, and execute the campaign end to end while recording which actions produced a detection and which did not.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's CA-8(2) (full) mapping, the simulated adversary attempt conducted under agreed rules of engagement. Emulating a named actor rather than a generic attacker is what makes the result actionable, because a campaign built from that actor's documented tradecraft tests the detections the program would actually need against the threat it actually faces.

  The record that matters is the one kept minute by minute during execution, since reconstructing afterward which action should have alerted and did not is guesswork once the telemetry window has rolled. It is not tagged Automate for the reason the framework excludes human-led assessment work generally.

##### DE-1.2.3 Purple Team Exercise Coordination

- **Description:** Run the emulation with the detection engineers in the room and the timeline shared, so a technique that fails to alert is diagnosed and the rule rewritten within the session rather than months later.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the collaborative dimension of the outcome's CA-8(2) (full) mapping and is what converts an emulation from a score into an improvement, the enhancement's value lying in what changes afterward rather than in the campaign having been conducted.

  Purple team sessions are deliberately not a substitute for the unannounced campaign above, which measures the program as it actually operates rather than as it operates when it knows it is being watched; a program running only purple team sessions has optimized for a cooperative adversary. It is not tagged Automate on the same human-led basis as its sibling exercise activities.

##### DE-1.2.4 Detection Efficacy Findings and Remediation Tracking

- **Description:** Convert each missed or late detection into a tracked item carrying an owner, the technique that produced it, and a remediation date, and close it only after the technique has been re-executed and the detection observed to fire.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the corrective-action dimension of the outcome's CA-8(2) (full) mapping, on the same reading the Application domain's Penetration Testing outcome applies to CA-8: the control is satisfied by what the program does with the result rather than by having run the exercise.

  Closure by re-execution rather than by assertion is the whole mechanism, since a detection rule written in response to a finding is itself an untested assumption until the technique is run against it again.

  Results feed the sibling Platform-Native Threat Detection outcome's coverage review and its dashboard, which is where a validated detection is distinguished from an asserted one.

#### DE-1.3 Correlated Threat Detection and Analytics

- **Description:** An intrusion presents itself to each single-source detector as one unremarkable event, a login here, a process there, a connection somewhere else, and it is only when those events are read against each other and against what is known about the actor that they become a campaign. Bring the program's security telemetry into one analytic surface, stand up the unified detection and correlation platform that reasons across it, author the custom detection content the program's own environment and threat model require, attach threat intelligence context to alerts as they are raised, manage the indicator lifecycle that feeds every detection platform, and deploy all of that content through a version-controlled pipeline rather than a console. This outcome owns the correlation analytics and the detection content; the platform they execute on and its retention, integrity, and time-synchronization mechanics belong to the sibling SIEM Platform capability.
- **NIST Control Mapping:**
  - **SI-4(16) (partial):** claimed for Security Telemetry Centralization and Unified XDR Platform Deployment, which together correlate the information the program's monitoring tools produce across the endpoint, network, identity, cloud, data-service, and OT surfaces; this is the second slice of the enhancement, the first being the Artificial Intelligence domain's Production Abuse Monitoring, whose guidance records that the residual across a program's whole monitoring estate belongs to the Operate pillar and is not absorbed into its ML-serving-scoped claim. The claim remains partial because the platform mechanics that carry it, the data-source connections, correlation rule configuration, retention, and audit-log integrity, are the sibling SIEM Platform capability's, and because that capability holds the SI-4(12) alerting residual the same ML outcome reserved.
  - **SI-4(24) (partial):** claimed for Indicator of Compromise (IOC) Feed Management as the program-wide indicator lifecycle, disjoint by scope from the Device and Infrastructure domain's Endpoint Detection, whose Custom File Indicators and Custom Network Indicators activities hold the enhancement for the custom indicators deployed to the EDR platform specifically; this claim covers the discovery, collection, aging, and distribution of indicators to every detection platform the program operates, and it is the mechanism through which the vendor feed the Network and Environment domain's DNS Advanced Protection consumes is actually managed.
  - **SI-5 (partial):** claimed for Threat Intelligence Enrichment and Indicator of Compromise (IOC) Feed Management, the receipt of threat-actor, campaign, and indicator intelligence and its internal dissemination into detection content; the Device and Infrastructure domain's Vulnerability and Patch Management holds the other slice for vulnerability advisories and security directives, and its guidance states that the internal generation and dissemination of alerts and advisories are the Operate pillar's, which this claim takes up at the detection-engineering layer.
  - **Declined:** SI-5(1) is not claimed, since what is broadcast here is machine-readable detection content to detection platforms rather than advisory information to personnel. PM-16 is deliberately not claimed: the strategic threat awareness program is the Manage pillar's Threat Intelligence capability, whose own heading annotates it as the strategic and program layer complementing these two operational activities and whose Indicator Hand-Off to Operate Pillar's IOC Feed Management activity names the activity here that receives its curated output. AU-6(3) is not claimed either, program-wide audit-record repository correlation being reserved for the SIEM Platform capability by both the Device and Infrastructure domain's Extended Detection and Response (XDR) activity and the ML domain's Production Abuse Monitoring, and IR-4(4) is left with that same XDR activity, which holds it for cross-source correlation feeding endpoint response triggering rather than for the detection analytics this outcome performs.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the correlation surface reads the telemetry the program's detection and logging sources produce wherever those sources sit, an isolated enclave running its own analytic surface over its own collection.
  - **Cyber-Physical System (OT/ICS):** included because normalized OT telemetry is correlated on this surface alongside IT telemetry, an analysis performed on collected records that touches no controller.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Endpoint/Workstation, Network Infrastructure, Application/API:** the telemetry source classes whose events are centralized, correlated, enriched, and matched against indicators on the analytic surface this outcome establishes.
  - **OT/ICS Device:** the normalized process-network telemetry correlated alongside those IT sources, read as collected records rather than reached directly.
- **Security Impact:** High

##### DE-1.3.1 Security Telemetry Centralization

- **Description:** Route the security-relevant telemetry from every detection and logging source the program operates into one analytic surface with a common schema and a common entity resolution, so that a host, an account, and an address mean the same thing to every rule that reads them.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-4(16) (partial) mapping, the correlation the enhancement requires being impossible until the sources have been made comparable to one another. Entity resolution is the work that decides whether centralization produces analysis or a bigger pile: a correlation rule joining an identity-platform event to an endpoint event fails silently when the two name the same principal differently, and that failure looks exactly like an absence of malicious activity.

  It consumes what the sibling Comprehensive Logging capability collects and normalizes, including that capability's OT/Legacy Telemetry Ingestion and Normalization output, rather than establishing collection of its own.

  This ingestion pipeline is maintained independently of the sibling SIEM Platform capability's Data Source Connections activity, which performs the same schema-normalization and entity-resolution work over the same source classes for a different destination: this activity feeds the correlation engine Unified XDR Platform Deployment operates, and Data Source Connections feeds the SIEM platform SIEM Platform Deployment operates, and the two are run as separate pipelines rather than one because the platforms they feed carry independent retention and audit-log-integrity obligations, held by the sibling SIEM Platform capability's Log Retention Strategy and Audit Log Integrity Protection outcomes, that this outcome's correlation surface does not itself hold.

##### DE-1.3.2 Unified XDR Platform Deployment

- **Description:** Deploy the unified detection and response platform as the program's cross-source correlation engine, configuring it to assemble related detections across endpoint, identity, network, cloud, and data-service telemetry into single prioritized incidents.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(16) (partial) mapping and is deliberately the detection and correlation half of the XDR platform, the response half being the Device and Infrastructure domain's Endpoint Response capability, whose Extended Detection and Response (XDR) activity holds IR-4(4) for the correlation that triggers its endpoint response actions. The heading's annotation records that split, and this activity does not reopen IR-4(4): what is claimed here is the analytic correlation across the program's monitoring tools, and what is claimed there is the incident view those response mechanisms fire from.

  It is not tagged Automate because it is an ongoing correlation layer rather than a pipeline-integrated gate, the same reading that activity applies to itself.

##### DE-1.3.3 Custom XDR/Platform-Native Detection Rule Creation

- **Description:** Author the detection rules the program's own environment, mission, and threat model require and that no vendor content ships with, covering the gaps the coverage review identifies and the tradecraft the hunts and emulation exercises surface.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation: it is the authoring mechanism through which this outcome's SI-4(16) correlation content and the sibling Platform-Native Threat Detection outcome's SI-4 (partial) detection objectives are actually expressed, and claiming a control for the act of writing a rule would double-count the detections those mappings already hold.

  Its inputs are the three activities elsewhere in this capability that produce detection requirements, Addressing Detection Gaps, Detection Efficacy Findings and Remediation Tracking, and Hunt Finding-to-Detection-Rule Conversion, which is why it is event-driven rather than scheduled.

  Every rule written here is deployed through the version-controlled pipeline below rather than pasted into a console, so that what is running in the platform and what is in the repository do not diverge.

##### DE-1.3.4 Threat Intelligence Enrichment

- **Description:** Attach the known actor, campaign, malware-family, and reputation context to each alert as it is raised, so that an analyst opens a finding with its provenance already present rather than assembling it by hand.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-5 (partial) mapping, the receipt of externally issued threat intelligence and its dissemination into the form the program's analysts consume it in, and it is tagged Automate for the lookup and attachment performed in the alerting path, which replaces the manual open-source research an analyst would otherwise do per alert.

  Enrichment is scoped to context rather than verdict: a reputation score that silently closes an alert has become a detection decision made by a third party the program did not tune, which is a different control from the one this activity provides.

  The strategic curation of which sources are worth subscribing to is the Manage pillar's Threat Intelligence capability, this activity consuming its output at the alerting layer.

##### DE-1.3.5 Indicator of Compromise (IOC) Feed Management

- **Description:** Operate the indicator lifecycle end to end, ingesting indicators from the program's subscribed and shared sources, deduplicating and aging them against a defined confidence and expiry policy, and distributing the surviving set to every detection platform that can act on it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(24) (partial) mapping for the program-wide discovery, collection, and distribution of indicators, and part of its SI-5 (partial) mapping for the receipt of the indicator intelligence itself; it is tagged Automate for the ingestion and distribution pipeline, which replaces a manual per-platform indicator load nobody sustains at feed volume.

  Expiry is the part that decides whether the feed helps: an indicator set that only grows drives a false-positive rate that eventually retires the whole mechanism, so confidence tiers and aging rules are defined and recorded in the CMP rather than left to the platform's defaults.

  This is the activity the Manage pillar's Indicator Hand-Off to Operate Pillar's IOC Feed Management is written to deliver into, and it is disjoint from the Device and Infrastructure domain's Endpoint Detection custom-indicator activities, which deploy program-authored indicators to the EDR platform specifically rather than managing the program's indicator supply.

##### DE-1.3.6 Detection-Rule-as-Code / Version-Controlled Rule Deployment Pipeline

- **Description:** Hold every detection rule in version control and deploy it through a pipeline that tests it against historical telemetry, requires a peer review, and promotes it to the platform automatically, so that rule changes are reviewed, attributable, and reversible.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is tagged Automate as a named automation-engineering practice and as the pipeline-integrated gate through which rule changes pass, and it carries no independent control citation, being the deployment mechanism for the detection content its sibling activities author rather than a detection obligation of its own.

  What it buys is the ability to answer why a detection stopped firing, a question a console-managed rule set cannot answer at all, and the ability to restore the prior version in the time it takes to revert a commit. Backtesting a rule against retained telemetry before promotion is what keeps the pipeline from delivering false positives faster than the console did.

#### DE-1.4 Enterprise Threat Hunting Program

- **Description:** Hunting begins from the opposite premise to detection engineering, that an adversary is already present and has by definition evaded everything the program built to catch it, and it looks for what that adversary would have had to do rather than for what a rule was written to match. Establish the standing hunt capability: develop and prioritize testable hypotheses from threat intelligence, observed tradecraft, and the program's own architecture, execute them across the full breadth of centralized telemetry rather than any single source, and convert what the hunts find into durable detection content so the same tradecraft is caught automatically the next time. A hunt that ends in a report and not a rule has bought the program one lookback and nothing more.
- **NIST Control Mapping:**
  - **RA-10 (partial):** claimed as the cross-source, program-wide slice of the threat hunting obligation, and it is the second of two disjoint claims on the control: the Device and Infrastructure domain's Endpoint Detection outcome holds the first through its Advanced Threat Hunting activity, explicitly scoped there to endpoint telemetry, whose guidance records that the claim is partial because a program-wide hunt capability also spans the network, data, and identity telemetry those pillars own. This outcome is that program-wide capability, hunting across the correlated surface the sibling Correlated Threat Detection and Analytics outcome establishes rather than within any one sensor's data. RA-10 has no enhancements in SP 800-53 Rev 5, so the base citation is already the most specific mapping available, and the two claims are tracked jointly to demonstrate the control satisfied in full.
  - **Declined:** the outcome opens no SI-4 claim, the query tooling it works through being instrumented by the monitoring outcomes elsewhere in this capability and in the Protect pillar, and no RA-3 claim, the program's risk assessment methodology being the Manage pillar's.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** hunts are executed against the centralized telemetry collected from every environment the program operates, an isolated enclave hunting over its own retained records.
  - **Cyber-Physical System (OT/ICS):** included because a hunt over normalized OT telemetry is a read of collected records and touches no controller, which is the same basis on which the correlation surface it queries includes that environment.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Endpoint/Workstation, Network Infrastructure, Application/API:** the telemetry surfaces a hunt pivots across, the hypothesis rather than the source class deciding which of them any given hunt reads.
  - **OT/ICS Device:** the normalized process-network records a hunt reads alongside those IT sources.
- **Security Impact:** Moderate

##### DE-1.4.1 Hunt Hypothesis Development and Prioritization

- **Description:** Write each hunt as a falsifiable statement about what an adversary would have had to do in this program's specific architecture, derive the telemetry that would confirm or refute it, and rank the backlog by the consequence of the technique and the confidence that current detections would miss it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the establish-the-capability dimension of the outcome's RA-10 (partial) mapping, since a hunt program without a hypothesis backlog is a set of ad hoc searches that cannot be prioritized, repeated, or shown to have covered anything.

  A hypothesis stated so that no observation could refute it is the common failure, and the requirement that it name the telemetry that would settle it is what keeps hunts from becoming open-ended browsing.

  Prioritization deliberately favors techniques the coverage review marks uncovered, so the hunt program spends its time where automated detection is known to be absent rather than duplicating it.

##### DE-1.4.2 Cross-Source Hunt Execution

- **Description:** Execute each prioritized hypothesis against the full centralized telemetry surface, pivoting freely across identity, endpoint, network, cloud, data-service, and OT sources, and record the queries run and the scope covered whether or not the hunt finds anything.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's RA-10 (partial) mapping, the exercised search for indicators evading existing controls, and the heading's SIEM-wide qualifier is retained to keep the boundary against the Device and Infrastructure domain's endpoint-scoped Advanced Threat Hunting explicit at a glance.

  Recording the negative result matters as much as the positive one: a hunt that found nothing is evidence about a technique and a time window, and without the record the program cannot say what it has looked for.

  A confirmed finding is handed to the Operate pillar's Response domain as an incident rather than worked here, this activity ending at the handoff.

##### DE-1.4.3 Hunt Finding-to-Detection-Rule Conversion

- **Description:** Turn each hunt that produced a durable, repeatable signal into a detection rule authored through Custom XDR/Platform-Native Detection Rule Creation, and close the hunt only once that rule is deployed or the finding is documented as not automatable.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the disrupt dimension of the outcome's RA-10 (partial) mapping, the hunt disrupting threats persistently rather than once only when what it learned is left behind as automation.

  Not every finding converts, and recording why a signal is not automatable, whether it needs context only an analyst holds or produces volume no queue could absorb, is what keeps the hunt backlog from re-hunting the same ground.

  It is not tagged Automate: the conversion is an analyst's judgment about what generalizes, and the deployment of the resulting rule runs through the version-controlled pipeline that holds the Automate designation.

#### DE-1.5 Deception Technology

- **Description:** A decoy has no legitimate user, no business process behind it, and no reason for anyone to touch it, which makes any interaction with one a finding rather than a signal to be scored against a baseline. Plant credentials, tokens, and accounts that exist only to be stolen, stand up decoy hosts and services that look like the targets an intruder would move toward next, and route every trigger straight to investigation as a high-confidence event. The value of this outcome is precision: it detects the adversary who has already defeated the program's signature and behavioral detection, and it does so without the false-positive cost every other detection in this capability pays.
- **NIST Control Mapping:**
  - **SC-26 (full):** maps onto this outcome part for part: the honeytoken and decoy-system activities include within the program's systems the components designed specifically to be the target of malicious attacks, and the trigger-alerting activity provides the detection and analysis of those attacks the control names. The control has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific mapping available, and it is unclaimed elsewhere in the framework, so this outcome opens it cleanly.
  - **Declined:** SC-35 is deliberately not claimed, having been evaluated and found to describe a different mechanism: it obliges system components that proactively seek out network-based malicious code and malicious websites, an outbound-seeking honeyclient, whereas every component this outcome fields is a stationary inbound decoy waiting to be touched. No SI-4-family claim is opened, the trigger being generated by the decoy itself rather than by monitoring placed over traffic or hosts, and no AC-2-family claim is opened for the canary accounts, which are decoys that exist to be used illegitimately rather than accounts provisioned to a principal for a purpose the account-management controls govern.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** decoys and planted credentials are seeded wherever the program's real hosts, directories, and file shares sit, an isolated enclave included, since a decoy needs no external connectivity to report having been touched.
  - **Cyber-Physical System (OT/ICS):** omitted. Fielding decoy nodes on a live process segment adds unmanaged devices to a network whose fixed and fully enumerated asset inventory is itself a control, and OT detection instead runs through the passive path the Network and Environment domain owns.
- **Affected Components:**
  - **Virtual Machine/Server:** Decoy System/Honeypot Deployment stands the decoy hosts and services up on this surface.
  - **Directory/Platform Core Infrastructure, Application and Service Account Identity, Object/File Storage, Endpoint/Workstation:** Honeytoken and Canary Credential Deployment plants across all four, reaching the directory, the service-account population, the file shares and documents an intruder searches, and the endpoints those artifacts are seeded on.
  - **Segmentation Policy:** Decoy System/Honeypot Deployment depends on it for the isolation that keeps a compromised decoy from leading anywhere.
- **Security Impact:** Low against the framework's own definition, this outcome strengthening defense in depth with the highest signal fidelity in the capability rather than closing a gap the other detection outcomes leave uncovered; its activities are correspondingly Level 3.

##### DE-1.5.1 Honeytoken and Canary Credential Deployment

- **Description:** Plant credentials, API keys, session tokens, documents, and directory accounts that no legitimate process ever uses, in the locations an intruder searches first, and register each one so that any authentication or access attempt against it is attributable to the token that was taken.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SC-26 (full) mapping and is where the deception program returns the most per unit of effort, a credential planted in a script, a password vault export, or a shared drive costing almost nothing and reporting precisely the discovery step every intrusion performs.

  Placement is the whole design: a token no adversary would plausibly find reports nothing, and a token an administrator might legitimately stumble into reports a false positive that erodes trust in the mechanism.

  The inventory of planted tokens is held with restricted access and outside the systems they are planted in, since an intruder who finds the list learns exactly which credentials to avoid.

##### DE-1.5.2 Decoy System/Honeypot Deployment

- **Description:** Stand up decoy hosts, services, shares, and cloud resources that present as the lateral-movement targets an intruder would reach for next, instrument them to record every interaction in full, and isolate them so they cannot be used as a foothold into anything real.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's SC-26 (full) mapping, including the analysis dimension, since a decoy that records the full interaction teaches the program the tradecraft in use rather than merely that someone arrived.

  Isolation is the safety requirement that makes the rest acceptable: a decoy is by design a system an adversary is invited to compromise, so its network position, credentials, and outbound reachability are constrained such that succeeding on it leads nowhere.

  Decoys are enrolled in the program's asset inventory and marked as such, so that the vulnerability and configuration-compliance processes do not spend their cycles reporting the weaknesses the decoy was built to present.

##### DE-1.5.3 Deception Trigger Alerting and Investigation Routing

- **Description:** Route every deception trigger to the security operations queue as a high-severity, high-confidence alert carrying the decoy touched and the full interaction record, and hand confirmed triggers directly to the incident response process without intermediate triage scoring.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the detection dimension of the outcome's SC-26 (full) mapping, and the routing is deliberately unlike every other alert path in this capability: a deception trigger is not scored, correlated, or aged, because there is no benign explanation to weigh it against, and treating it like an ordinary alert discards the one property that justifies the outcome.

  The handoff runs to the Operate pillar's Response domain, which owns the incident from that point under the IRP. Triggers are also fed to the correlation surface so that the intruder's other activity around the trigger time can be reconstructed, but the alert does not wait on that correlation to be raised.

#### DE-1.6 User/Entity Behavior Analytics (UEBA) / Insider Threat Detection

- **Description:** The hardest activity to detect is an authorized account doing authorized things at an unusual scale, hour, or scope, because no signature describes it and every individual action is permitted. Establish the program's insider threat capability and the behavioral analytics that serve it: profile what normal looks like for each person and each non-person account against its own history and its peer group, alert and score when behavior departs from that profile, and correlate those behavioral signals with the other indicators the insider threat function receives into an investigation the program can act on. This is the enterprise behavioral layer across the whole account population and workforce, not a view of any single data class or system, and because monitoring individuals is a policy decision before it is a tooling decision, settle the monitored population, the retention of the behavioral record, and who may view an individual's score with the PSO and program counsel before the platform is configured.
- **NIST Control Mapping:**
  - **PM-12 (full):** claimed here by prior reservation: the Data domain's Data Loss Prevention (DLP) and Monitoring outcome states explicitly that it does not claim PM-12 because the program's insider threat program and its enterprise behavioral layer are this outcome, which its own Insider Risk Behavioral Analytics activity complements with a data-centric exfiltration-risk view rather than replacing. PM-12 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific mapping available, and no other outcome in the framework claims any slice of it, which is why it is claimed full rather than partial; the personnel security, counterintelligence, and legal membership of the cross-discipline team the control requires is furnished by the PSO under JSIG and program counsel rather than designed here, which the Control Mapping Methodology's gap identification step treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual needing a second claimant.
  - **AC-2(12) (partial):** claimed as the third and broadest slice of the enhancement, covering the general account population across both person and non-person accounts, and it is the slice both existing claimants deferred to the Operate pillar by name: the Identity domain's Emergency Access holds the break-glass population, whose guidance records that organization-wide account-usage monitoring across all account classes belongs to the Operate pillar's detection capabilities, and the Data domain's DLP outcome holds the classified-data-access behavior slice. The three are disjoint by monitored population and behavior rather than by technique, and none of them monitors what this outcome does, which is every account against its own and its peers' behavioral history.
  - **Declined:** SI-4(12) is deliberately not claimed for the alerting activity, the enhancement's residual across a program's whole monitoring estate having been reserved for the SIEM Platform capability by the ML domain's Production Abuse Monitoring, and this outcome's alerting riding that platform rather than establishing a second one.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the account population profiled is the enterprise identity estate, which the program operates in each of these environments.
  - **Cyber-Physical System (OT/ICS):** omitted. The account population profiled here is the enterprise identity estate; operator actions on a control system are observed through the Network and Environment domain's passive path instead.
- **Affected Components:**
  - **Identity Platform:** the authentication, directory, and entitlement activity each principal's baseline is derived from and scored against.
  - **Endpoint/Workstation:** the workstation activity contributing the timing, source, and volume signals a profile is built from.
  - **Application/API, Database Service, Object/File Storage:** the application and data surfaces whose access records show a principal reaching further, faster, or later than its own history and its peer group would predict.
- **Security Impact:** High

##### DE-1.6.1 Behavioral Baseline Profiling

- **Description:** Build and continuously maintain a behavioral profile for every person account and every service or workload account, covering its normal access scope, volume, timing, source, and peer-group comparison, over an observation window long enough to include the program's periodic work cycles.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the monitoring half of the outcome's AC-2(12) (partial) mapping and part of its PM-12 (full) mapping, and it is tagged Automate for the profiling engine, which derives a per-principal baseline at a volume no manual characterization of the account population could reach.

  Including non-person accounts is the part programs most often skip and the part that pays: a service account's behavior is far more regular than a person's, so a deviation from it is both rarer and more meaningful, and service accounts are what an intruder reaches for once a person's credential has been burned.

  The observation window must span the program's own cycles, since a quarterly close or a scheduled bulk process learned as an anomaly will alert every time the program operates correctly, which is the same failure the Network and Environment domain's OT profiling activity guards against.

##### DE-1.6.2 Anomalous Behavior Alerting and Risk Scoring

- **Description:** Score each principal's live behavior against its maintained profile, raise an alert when the deviation crosses the program's defined threshold, and record the thresholds, the contributing signal weights, and the escalation tiers in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the report-atypical-usage half of the outcome's AC-2(12) (partial) mapping and is tagged Automate for the scoring engine, which replaces a review of account activity nobody performs at this volume.

  A cumulative score is more useful than a per-event alert for this signal class, because the pattern that matters is an accumulation of individually unremarkable deviations rather than any single one, and a score that decays returns a principal to normal standing without an analyst having to clear it.

  Thresholds are set knowing that a low one produces an investigation queue over the program's own workforce, which is a cost measured in trust as well as in analyst hours.

##### DE-1.6.3 Insider Threat Indicator Correlation and Investigation

- **Description:** Correlate the behavioral scores with the other indicator classes the insider threat function receives, run each correlated case through the program's defined investigation workflow with the cross-discipline participants that workflow names, and hand substantiated cases to the incident response process.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's PM-12 (full) mapping, the control's operative requirement being a cross-discipline insider threat incident handling team rather than an analytic tool, and it is Level 1 while its analytic siblings are Level 2 for exactly that reason.

  It consumes the Data domain's Insider Risk Behavioral Analytics output as one indicator class alongside its own behavioral scores, which is the complementary relationship that outcome's guidance describes from the other side.

  What may be collected about an individual, who may see it, and what standard substantiates a case are set with the PSO and program counsel rather than by the security organization alone, and a case that becomes a security incident is handed to the Operate pillar's Response domain under the IRP while any personnel action runs through the PSO's own process.

#### DE-1.7 Network/OT Intrusion and Anomaly Detection

- **Description:** The traffic that never crosses a cloud-native firewall is the traffic an intrusion moves through once it is inside, and on the on-premises and internal paths that firewall tier does not sit in front of the program needs sensors of its own. Deploy the network intrusion detection sensor fleet across those paths and operate it as a detection rather than an enforcement capability, bring the OT and legacy anomaly signal the Protect pillar already produces onto the enterprise detection surface so a process-network deviation can be read against IT-side activity, and define the workflow by which the anomalies both sources raise are triaged and escalated. Detection is the whole of the mandate here: nothing in this outcome sits in a traffic path or acts on a device.
- **NIST Control Mapping:**
  - **SI-4(11) (partial):** claimed for Network Intrusion Detection System (NIDS) Deployment, the enhancement obliging analysis of outbound communications traffic at the system's external interfaces and at selected interior points to discover anomalies, which is what a tap-fed sensor fleet on the program's on-premises egress and east-west paths does. The enhancement is unclaimed elsewhere in the framework and was explicitly left open: the Network and Environment domain's OT/Legacy Passive Monitoring outcome declined it on the ground that it is written around outbound traffic at external interfaces while that outcome profiles interior process-network conversations in both directions.
  - **Declined:** the rest of the SI-4 family in this space is deliberately untouched, each enhancement being held at a scope this outcome does not reach: SI-4(1) is the Network and Environment domain's IDPS outcome, whose cloud-native firewall advanced threat protection tier is the cloud counterpart to the sensor fleet here; SI-4(4) is Industrial Protocol Filtering (DPI); SI-4(7) is held at two disjoint scopes by IDPS Mode Configuration and Endpoint Detection's EDR Blocking/Enforcement Mode, and no enforcement action is taken here in any case; and SI-4(13) and SI-4(5) are held by OT/Legacy Passive Monitoring for the profiling, tuning, and operator alerting it performs on the process segments themselves. That last boundary is the one worth stating plainly, because the two look adjacent and are not: OT/Legacy Passive Monitoring collects from the taps, learns the segment's behavioral profile, tunes its models, and alerts the control room, and the OT activity in this outcome does none of those things, applying enterprise detection content to the normalized OT telemetry the sibling Comprehensive Logging capability's OT/Legacy Telemetry Ingestion and Normalization delivers so that an OT anomaly can be correlated with the IT-side activity around it. IR-4 and IR-5 are not claimed for the triage activity, incident handling and tracking being the Operate pillar's Response domain, which this outcome hands confirmed anomalies to under the IRP.
- **Deployment Type:**
  - **On-Premises, Hybrid, Air-Gapped/Isolated:** the sensor fleet sits on the egress and east-west paths of the program's own network fabric, which exist wherever it operates that fabric itself.
  - **Cyber-Physical System (OT/ICS):** the enterprise detection content this outcome authors runs over normalized process-network telemetry, an analysis of collected records that reaches no controller.
  - **Cloud:** omitted. The cloud-native firewall's advanced threat protection tier, held by the Network and Environment domain's IDPS outcome under SI-4(1), is the cloud counterpart to the sensor fleet here.
- **Affected Components:**
  - **Intrusion Detection/Prevention System (IDPS):** the tap and SPAN-fed sensor fleet this outcome deploys, maintains rule sets for, and operates in detection-only mode.
  - **OT/ICS Device:** the process-network equipment whose normalized telemetry the OT detection content is authored against, read rather than touched.
- **Security Impact:** High

##### DE-1.7.1 Network Intrusion Detection System (NIDS) Deployment

- **Description:** Deploy tap or SPAN-fed intrusion detection sensors across the program's on-premises egress points and internal east-west paths, select and maintain the signature and protocol-anomaly rule sets those sensors run, and operate them in detection-only mode with findings forwarded to the correlation surface.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(11) (partial) mapping and is scoped to the paths the cloud-native firewall's IDPS tier does not sit in, which is what keeps it disjoint from that outcome's SI-4(1) claim rather than a second deployment of the same function.

  Detection-only operation is a deliberate design choice rather than a limitation: an inline device on an internal path is an availability dependency the program did not previously have, and the enforcement points the architecture already provides are the firewalls and the endpoint agents that hold the SI-4(7) claims.

  Sensor placement is decided by where traffic aggregates rather than by where it would be convenient to tap, since a sensor fleet with no visibility of the east-west path reports only what the perimeter already reported. It is not tagged Automate, being ongoing runtime detection rather than a pipeline-integrated gate.

##### DE-1.7.2 OT/ICS-Aware Anomaly Detection

- **Description:** Author and maintain protocol-aware OT detection content on the enterprise correlation surface over the normalized process-network telemetry the logging capability delivers, so that a control-system anomaly is read alongside the identity, endpoint, and network activity surrounding it rather than only in the control room.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, and the reason is the boundary the outcome's guidance sets out: the Network and Environment domain's OT/Legacy Passive Monitoring outcome already holds SI-4(13) and SI-4(5) for the passive collection, baseline profiling, model tuning, and operator alerting performed on the process segments, and re-claiming either here would double-count a detection that outcome already owns.

  What is added is enterprise correlation of a signal that would otherwise stay inside the OT zone, which is the analysis this outcome contributes rather than a second collection or profiling mechanism. It remains strictly read-only over already-collected records and reaches no controller, tap, or process, so nothing here relaxes the non-disruptive constraint the Protect pillar's OT content establishes.

  It is Level 2 because the mandatory OT detection floor is met by the passive monitoring outcome's own alerting to the control room, and what this adds is the correlated view above it.

##### DE-1.7.3 Anomaly Alert Triage and Escalation Workflow

- **Description:** Define the workflow that triages each network and OT anomaly, naming the network and control engineers who must participate in adjudicating one, the evidence collected at triage rather than at escalation, and the criteria that promote a triaged anomaly to an incident.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The workflow's value is in naming the engineer as a participant, because the question that settles most anomalies, whether this conversation had an operational reason to occur, is one no security analyst can answer alone, and on the OT side it is one only the asset owner can answer.

  Evidence is collected at triage because packet capture and session context age out of a sensor's own buffers on the sensor's schedule rather than the program's.

  Escalation hands the confirmed anomaly to the Operate pillar's Response domain, which owns the response from that point under the IRP, and containment of an OT anomaly runs through that domain's human-in-the-loop path rather than any automated action taken here.

#### DE-1.8 Identity Threat Detection

- **Description:** Identity is where an intrusion becomes durable, because a stolen credential outlives the malware that took it and a granted entitlement outlives the session that abused it, and the evidence of both is spread across authentication, directory, and cloud-entitlement records that nobody reads in their native form. Analyze the identity audit record, monitor authentication activity for the sign-in patterns that indicate credential abuse, identify the accounts showing compromise indications, extend that view to the cloud infrastructure entitlement layer, integrate the whole of it into the program's correlation surface, and express the resulting identity posture as a score the program can track over time. This outcome is the analysis and alerting layer over identity events; the generation of those events belongs to the sibling Comprehensive Logging capability.
- **NIST Control Mapping:**
  - **AU-2 (partial), AU-2(3) (partial):** claimed as the framework's first citations of that control, scoped to the identity audit record class and carried by the same first activity: Identity Audit Record Coverage Confirmation and Review determines which authentication, directory-change, entitlement-grant, consent, and privileged-operation event types the identity platform is capable of logging and confirms each is actually present, which is AU-2's event-type-selection obligation, and it reviews that determination on a defined cadence, which is AU-2(3)'s periodic-review obligation. Both are distinct from the same activity's AU-6 (partial) share, which covers reviewing and analyzing what those event types record for indications of misuse rather than deciding which types belong in the record set to begin with, and from AU-12, which the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome holds for generating the records whose coverage is confirmed here. The claim is deliberately narrow, and the two adjacent obligations are left with the siblings that own them.
  - **AU-6 (partial):** claimed at the base as the framework's first citation of the control, scoped to the identity audit record class: Identity Audit Record Coverage Confirmation and Review and Authentication Activities Monitoring perform the review and analysis of identity audit records for indications of inappropriate or unusual activity and report the findings, which is the base control's whole obligation applied to one record class.
  - **SI-4(5) (partial):** claimed for Risky Sign-In Pattern Detection and Compromised Account Identification, alerting on system-generated indications of compromise, and it is the fourth slice of the enhancement on the split the Network and Environment domain's OT/Legacy Passive Monitoring outcome states explicitly, by the class of system generating the indication: the first is endpoint telemetry, the second the OT and legacy estate, the third the data services, and this one the identity platform. It is disjoint from the Identity domain's Identity Platform Threat Detection and Hardening, which holds SI-4(2) for deploying the identity threat protection tooling and its real-time analysis of the platform; that outcome defends the platform as an asset, and this one operates the detections it emits alongside the program's own authentication telemetry.
  - **Declined:** AU-12 is not claimed even though this outcome's first activity is named for logging, because the generation of identity audit records is the sibling Comprehensive Logging capability's, whose Infrastructure and Identity Logging outcome carries Authentication Events Capture, Identity Change Tracking, and Identity Log Retention Extension for exactly that purpose; what is defined here is the analysis layer that consumes what those activities produce, and the framework's other AU-12 claimants, in the ML domain, likewise scope their claims narrowly and record that the program's audit record generation capability generally is the Operate pillar's. AU-6(1), AU-6(3), AU-11, and AU-9 are similarly left to the sibling SIEM Platform capability, which owns the automated review integration, cross-repository correlation, retention, and audit-log integrity mechanics, and to which the Device and Infrastructure domain's Extended Detection and Response (XDR) activity and the ML domain's Production Abuse Monitoring have both already reserved AU-6(3) by name. AC-2(12) is deliberately not claimed here, the account-population behavioral slice being held by the sibling User/Entity Behavior Analytics (UEBA) / Insider Threat Detection outcome; the distinction is that this outcome detects the compromise of a credential and that one detects the atypical behavior of an account, and a program needs both because a legitimate user behaving unusually and an intruder behaving normally are different findings.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the identity estate whose audit, authentication, and entitlement records are analyzed here exists in each of these environments, an isolated enclave running its own identity platform and its own analysis over it.
  - **Cyber-Physical System (OT/ICS):** omitted. Control-system devices take no part in the enterprise identity estate, matching the exclusion the Identity domain applies to its own outcomes.
- **Affected Components:**
  - **Identity Platform:** the authentication, directory, risk, and detection records this outcome's analysis and alerting layer runs over.
  - **Cloud Account/Subscription/Tenant Boundary:** cited on the strength of Cloud Infrastructure Identity Threat Monitoring alone, that activity being the only one reaching the cloud entitlement plane while its siblings work over the enterprise identity estate's own records.
  - **Application/API:** the federated relying parties and application sign-in paths Authentication Activities Monitoring covers alongside the identity provider's own.
  - **Endpoint/Workstation:** the device and session context the risky sign-in and account-takeover detections are evaluated against.
- **Security Impact:** High

##### DE-1.8.1 Identity Audit Record Coverage Confirmation and Review

- **Description:** Establish the identity audit record set the program's detection depends on, confirming that the authentication, directory-change, entitlement-grant, consent, and privileged-operation event classes are all present and analyzable, and review them on a defined cadence for indications of inappropriate or unusual activity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-6 (partial) mapping and is the review-and-analysis half of it rather than a generation claim: the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome generates, forwards, and retains these records, and this activity establishes that the event classes detection requires are among them and that they are being read.

  It also carries the whole of the outcome's AU-2 (partial) and AU-2(3) (partial) mapping, the confirmation of which event types the identity platform is capable of logging being AU-2's obligation and the defined-cadence review of that determination being AU-2(3)'s, both distinct from the AU-6 share this activity also carries.

  The event set is what makes the record useful rather than merely voluminous, and the classes most often missing are the ones that matter most, a consent grant to an external application and a directory permission added outside the entitlement process being invisible in a log that records only successful sign-ins. Where a required event class is absent, the remedy is raised against that logging outcome rather than solved by a second collection path built here.

##### DE-1.8.2 Authentication Activities Monitoring

- **Description:** Monitor the authentication event stream continuously across the program's identity providers, federated relying parties, and legacy authentication paths, so that every credential use is observable regardless of which path it took.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's AU-6 (partial) mapping. Coverage of the legacy and non-federated authentication paths is the part that decides whether the monitoring means anything, because an adversary selects the authentication protocol that is least watched, and a program monitoring only its modern identity provider has instrumented the path an intruder will not use.

  It is not tagged Automate, being ongoing observability over an event stream rather than a pipeline gate replacing a discrete manual review step, the same reading the Identity domain applies to its own monitoring and alerting activities.

##### DE-1.8.3 Risky Sign-In Pattern Detection

- **Description:** Detect the sign-in patterns that indicate credential abuse, including impossible travel, anonymizing infrastructure, unfamiliar device and location combinations, password spray and credential stuffing shapes, and multi-factor fatigue prompting, and tune the risk levels those detections assign to the program's own travel and access patterns.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-4(5) (partial) mapping, the sign-in risk signal being an indication of potential compromise the identity platform generates rather than a behavioral score derived from a profile, which is what keeps it distinct from the sibling UEBA outcome's analytics.

  Risk levels are tuned to the program's actual operating pattern, since a workforce that routinely works from deployed locations or through a shared egress will otherwise generate a permanent volume of impossible-travel findings that trains analysts to dismiss the category.

  Where a risk detection is wired to a conditional access response, the enforcement decision belongs to the Identity domain's access-policy outcomes rather than to this detection activity.

##### DE-1.8.4 Compromised Account Identification

- **Description:** Identify the accounts showing confirmed compromise indications by correlating risky sign-in signals with credential exposure in breach and dark-web sources, anomalous token and session activity, and post-authentication actions characteristic of takeover, and route each identified account for immediate credential and session response.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(5) (partial) mapping. The token and session dimension is the one most often left out and the one that matters after the password has been changed, because a stolen refresh token survives a credential reset and an adversary who has registered an additional authenticator survives both.

  The response itself, revoking sessions, resetting credentials, and removing attacker-registered authenticators, is executed through the Identity domain's account and credential management controls and coordinated by the Operate pillar's Response domain under the IRP, this activity ending at the identification and the handoff.

##### DE-1.8.5 SIEM Platform Integration

- **Description:** Connect the identity platform's audit, risk, and detection outputs to the program's correlation surface with the entity identifiers preserved, so an identity finding can be joined to the endpoint, network, and data activity of the same principal.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation: it is the identity-source connection into the correlation surface that Security Telemetry Centralization establishes and that the sibling SIEM Platform capability's Data Source Connections activity will own as a platform mechanic, and it is recorded here because the identity-specific entity resolution is what makes the connection useful rather than merely present.

  An integration that lands identity events under an identifier the endpoint and network sources do not share produces a feed that correlates with nothing, which is the failure mode this activity exists to prevent. It is not tagged Automate, being a standing data-source integration rather than a gate or check that replaces a manual review step.

##### DE-1.8.6 Cloud Infrastructure Identity Threat Monitoring

- **Description:** Extend identity threat detection to the cloud infrastructure entitlement layer, monitoring the role assumptions, cross-account and cross-tenant grants, entitlement escalations, and access-key usage that a cloud identity compromise expresses itself through rather than through an interactive sign-in.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The cloud entitlement layer is a separate detection surface rather than an extension of the enterprise directory, because a compromise there often involves no human sign-in at all: a workload identity assuming a role it has never assumed, a long-lived access key used from a new region, or an entitlement quietly widened through a policy edit produce no authentication event of the kind the sibling activities watch.

  Detection content is authored against the cloud provider's own control-plane records, which the sibling Platform-Native Threat Detection outcome's services also read, this activity adding the identity-specific analysis over them rather than a second collection.

  It does not reopen the Identity domain's Identity Platform Threat Detection and Hardening SI-4(2) claim, which covers the enterprise identity platform as a defended asset rather than the cloud entitlement plane.

##### DE-1.8.7 Identity Security Posture Scoring

- **Description:** Compute and publish a recurring identity security posture score covering multi-factor coverage, privileged account count, stale and orphaned account volume, legacy authentication use, and standing entitlement breadth, and track its movement over time rather than only its current value.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is tagged Visualize on the structured field's own definition, a metric that surfaces posture in a consumable, actionable form, notwithstanding that its heading carries no dashboard wording; it is the identity-posture counterpart to the coverage dashboard the sibling Platform-Native Threat Detection outcome publishes.

  It carries no independent control citation, presenting the state of controls the Identity domain owns rather than adding a detection obligation, and it deliberately reports rather than enforces: each component of the score is remediated through the Identity domain outcome that owns it.

  The trend is what makes the score worth computing, since an absolute posture number invites argument about its weighting while a number moving in the wrong direction invites the question that matters.

### DE-2 Comprehensive Logging

No detection is better than the record it reads, and that record either existed at the moment the event occurred or it did not. Comprehensive Logging is where those records come into being: it sets what each class of source in the program's estate emits, verifies that every instance of that class is actually emitting it, and translates the sources speaking nothing the enterprise understands into a schema that it does. The capability is organized by source class rather than by event type, spanning the infrastructure control plane and identity estate; the data services and, above them, the container and orchestration platform that schedules the workloads reaching those services; the application and API tier; the hosts and endpoints it runs on and the edge-attack-surface it runs behind; the network fabric between all of it; and the OT and legacy equipment that predates all of it; what it generates is what the sibling Intelligent Detection Systems capability's analytics run against and what the sibling SIEM Platform capability centralizes, protects, and retains.

#### DE-2.1 Infrastructure and Identity Logging

- **Description:** The control plane is where an intrusion does its most consequential work, since a change made there reaches every resource beneath it, and the identity estate is where the access to make that change was granted in the first place. Centralize the control-plane activity records from every cloud account, subscription, tenant, and management platform the program operates, capture the authentication and account-lifecycle events the identity estate produces, hold identity records long enough to cover the program's investigation window, and enforce that no account or tenant joins the estate without its logging already on. These are the two record classes a compromise is reconstructed from first, and the ones whose absence is discovered only once the reconstruction is attempted.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the first of eight subject-scoped slices this capability takes on the base control, one per source class, covering the infrastructure control plane and the identity estate. The framework's practice of splitting AU-12 by disjoint event class is already established by four claimants that each recorded the same reservation: the Application domain's Approver and Reviewer Audit Log holds the code review and approval events, the Artificial Intelligence domain's Training Job Audit Logging holds training job execution events and its Risk Acceptance and Approval Log holds risk-acceptance decision events, and the Data domain's Secure File Transfer and Management Protocols holds file-transfer events, all four stating that the program's audit record generation capability generally belongs to the Operate pillar. This slice covers an event class none of those four touches, and it is the claim the sibling Intelligent Detection Systems capability's Identity Threat Detection outcome declined AU-12 in favor of and named this outcome for by reference to its Authentication Events Capture, Identity Change Tracking, and Identity Log Retention Extension activities. Splitting one base control across twelve claimants is consistent with how the framework already handles heavily-reused bases, the SI-4 base being held at a comparable number of disjoint monitoring scopes on the same reasoning, and the whole set is tracked jointly to demonstrate AU-12 satisfied in full.
  - **AC-2(4) (partial):** claimed for Identity Change Tracking and otherwise unclaimed in the framework, the enhancement naming exactly the account creation, modification, enabling, disabling, and removal actions that activity records; it is partial because the review and alerting over those records is Identity Threat Detection's, and the two are tracked together.
  - **Declined:** AU-6 is not reopened, the sibling Intelligent Detection Systems capability's Identity Threat Detection outcome holding it for the review and analysis of identity audit records, and AU-11, AU-9, and AU-12(1) are left to the sibling SIEM Platform capability, which owns retention, audit-log integrity, and the compilation of a time-correlated system-wide audit trail across all eight source classes rather than any one of them.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** control-plane and identity records are produced wherever the program's accounts, subscriptions, tenants, and management platforms operate, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted, because control-system equipment takes no part in the enterprise identity estate and exposes no management control plane of this kind, matching the exclusion the Identity domain applies to its own outcomes; OT record generation is this capability's OT/Legacy Telemetry Ingestion and Normalization outcome.
- **Affected Components:**
  - **Human Authentication, Identity Lifecycle and Governance:** the authentication events Authentication Events Capture preserves and the account, group, role, entitlement, and consent changes Identity Change Tracking records, held for the period Identity Log Retention Extension sets.
  - **Directory/Platform Core Infrastructure, Cloud Account/Subscription/Tenant Boundary:** the identity platforms and the accounts, subscriptions, and tenants whose activity Control-Plane Activity Log Collection Centralization enables and Consistent Logging Coverage Enforcement holds in place.
  - **Object/File Storage:** the centralized destination the control-plane records are routed to, held outside the account that produced them, and the citation stops there because retention and integrity of that destination are the sibling SIEM Platform capability's rather than this outcome's.
- **Security Impact:** High

##### DE-2.1.1 Control-Plane Activity Log Collection Centralization

- **Description:** Enable the control-plane activity log on every cloud account, subscription, tenant, and on-premises management platform the program operates, and route all of them to a single destination held outside the account that produced them.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and produces the first record class an investigation reaches for, which is also why the destination has to sit outside the account it describes: a control-plane log left where it was generated is deletable by whoever took that account.

  Regional and per-tenant coverage is where this is most often incomplete, because a provider that enables the trail per region records nothing in the region an intruder chose precisely for being empty.

  Retention and immutability of the centralized destination belong to the sibling SIEM Platform capability's Log Retention Strategy and Audit Log Integrity Protection outcomes, this activity ending at delivery.

##### DE-2.1.2 Consistent Logging Coverage Enforcement (infrastructure/identity sources)

- **Description:** Evaluate every account, subscription, and identity tenant continuously against the infrastructure and identity logging configuration the program requires, and remediate or block the ones that do not meet it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the all-components dimension of the outcome's AU-12 (partial) mapping, the control obliging record generation across the system's components rather than across the ones somebody remembered to configure, and it is tagged Automate as a policy-as-code evaluation replacing a manual audit of logging settings that nobody performs at estate scale.

  Its heading parenthetical is a permanent disambiguation from the identically named activities under the sibling Data Service Logging and Container and Orchestration Platform Logging outcomes, which apply the same enforcement pattern to different source classes.

  The failure it exists to catch is the account stood up outside the landing zone, reliably both the least governed account in the estate and the most interesting one.

##### DE-2.1.3 Authentication Events Capture

- **Description:** Capture the successful, failed, and challenged authentication events from every identity provider, federated relying party, and legacy authentication path in the program's estate, preserving the principal, source, method, and outcome on each record.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is the generation half of a pair whose analysis half is the sibling Intelligent Detection Systems capability's Authentication Activities Monitoring, which consumes these records rather than collecting them.

  Failed and challenged attempts matter as much as successful ones and are the pair most often dropped for volume, since a password spray is visible only in the failures and a multi-factor fatigue attack only in the challenges.

  The legacy and non-federated paths are in scope for the reason that monitoring activity states from the other side, that an adversary selects the authentication protocol which is least watched.

##### DE-2.1.4 Identity Change Tracking

- **Description:** Capture every account creation, modification, enabling, disabling, and removal event, together with the group membership, role assignment, entitlement grant, consent, and directory configuration changes the estate produces, recording the acting principal on each.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-2(4) (partial) mapping and part of its AU-12 (partial) mapping, the enhancement naming exactly the five account actions the first half of this activity records.

  Consent grants to external applications and permissions added outside the entitlement process are the classes an identity platform most often leaves out of a default audit configuration, and they are the ones the sibling Intelligent Detection Systems capability's Identity Audit Record Coverage Confirmation and Review activity names as required present, which is the requirement this activity satisfies.

  Where the platform cannot emit a required change class at all, that limitation is recorded in the CMP rather than left as an unexplained absence from the record set.

##### DE-2.1.5 Identity Log Retention Extension

- **Description:** Determine how long identity audit records must remain queryable to cover the program's investigation window, configure retention beyond the identity platform's default period to meet it, and document the period and its basis in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** AU-11 is deliberately not claimed here, program-wide audit record retention belonging to the sibling SIEM Platform capability's Log Retention Strategy, and what this activity contributes is the identity-specific period appropriate to how long a credential compromise typically goes unnoticed, on the same pattern the Artificial Intelligence domain's Audit Log Retention and Review Workflow applies to training records.

  The default is the problem this activity exists for: several major identity platforms retain sign-in and audit records for thirty days at the licensing tier programs buy without thinking about it, a window shorter than the dwell time an investigation has to reach back through.

  Cost is recurring rather than one-time because extension is normally purchased as a licensing tier or paid for as an export destination rather than configured for free.

#### DE-2.2 Data Service Logging

- **Description:** Beneath the control plane sits the layer where data is actually read, written, and taken: the storage accounts, relational and NoSQL engines, secrets vaults, and the message, analytics, and pipeline services built around them. Turn on the data-plane audit stream each of those services offers, since on almost every one it is off by default and costs money to enable, and extend the same treatment to the log storage destination holding the records themselves. Deploy the settings as code rather than by hand, and check continuously that a service created yesterday emits what its class is required to emit.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the second of this capability's eight source-class slices, scoped to data-service events and disjoint from the four subject slices the Protect pillar already holds and from the other seven taken here, as set out under the sibling Infrastructure and Identity Logging outcome.
  - **Declined:** no SI-4-family claim is opened anywhere in this outcome. The Data domain's Database and Storage Threat Detection and Secrets Vault Protection and Monitoring outcomes analyze the records generated here, and this outcome does not reopen either.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the storage, database, secrets, messaging, and analytics services in scope are operated wherever the program runs, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted, because the managed data services in scope are not fielded on control-system equipment.
- **Affected Components:**
  - **Storage/Database:** cited at the parent level because the outcome's activities reach across most of the category, the relational and NoSQL engines, object and file stores, message queues and event streams, caches, search indexes, analytics and warehouse services, and the secrets, key, and certificate stores Secrets Access Monitoring covers, which sit under that category's Secrets Vault sub-value rather than being an identity-platform surface.
  - **Infrastructure-as-Code (IaC), CI/CD Pipeline:** the expression and delivery path Data Service Logging Automation uses so a newly created data service inherits its audit configuration at provisioning rather than acquiring it afterward.
- **Security Impact:** High

##### DE-2.2.1 Resource Level Data Plane Logs

- **Description:** Enable the data-plane audit stream on each storage account, object store, file service, and platform service the program operates, so that individual read, write, delete, and list operations are recorded rather than only the management operations performed against the resource.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and produces the record class that distinguishes an intrusion which reached a data store from one that merely reached the account holding it, a distinction no control-plane log can make.

  Recurring cost is rated High because data-plane logging is metered per operation on most providers and is commonly the largest single line item in a program's logging bill, which is exactly why it is the setting most often left off.

  The scope decision, meaning which stores warrant operation-level recording, is made against the Data domain's classification and documented in the CMP rather than settled by declining the cost everywhere.

##### DE-2.2.2 Log Storage Operations

- **Description:** Record every read, write, delete, retention-change, and export operation performed against the program's own log storage destinations, and route those records to a destination the log storage administrators do not control.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping applied to the logging system itself, on the principle that the first thing an intruder holding sufficient privilege attends to is the record of having been there.

  Routing these records away from the store they describe is what gives the property any value, since an audit trail an administrator can edit alongside the data it protects records nothing an adversary cannot remove.

  Protection of the destination once the records arrive is the sibling SIEM Platform capability's Audit Log Integrity Protection outcome, and AU-9 is not claimed here.

##### DE-2.2.3 Database Activity Auditing

- **Description:** Enable native database auditing on every relational engine the program operates, covering privileged operations, schema changes, permission grants, failed authorizations, and access to the tables holding the program's most sensitive data.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and generates the record set the Data domain's Database and Storage Threat Detection reads, which is why no SI-4-family claim is opened for it here.

  Auditing every statement against every table produces a volume no program retains and no analyst reads, so the audited object set is scoped against data classification and recorded in the CMP, with privileged and schema-changing operations audited everywhere regardless of what the tables hold.

  Failed authorization attempts are the class worth keeping in full, being small in volume and the clearest signal that a legitimate credential is reaching past what it was issued for.

##### DE-2.2.4 Secrets Access Monitoring

- **Description:** Enable the access log on every secrets, key, and certificate store the program operates, recording each secret read, write, list, rotation, and permission change with the requesting identity attached, so that retrieval of a credential is an event rather than an inference.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping as the record-generation layer beneath two analysis activities that both already hold SI-4 slices and are not reopened here: the Data domain's Secrets Vault Monitoring and Threat Detection watches the vault as a system, and the Identity domain's Secrets Continuous Monitoring watches how non-person entities consume and rotate what is in it.

  The heading's annotation is permanent and records that three-way division of labor rather than acting as a scoping note; the wording names the Data and Identity domains rather than pillars, since the framework has three pillars and both of those are domains within Protect.

  The event both consumers depend on most, an identity enumerating or reading many secrets in a short interval, exists as a signal only if list and read operations are recorded individually rather than summarized, and that is the configuration decision this activity actually makes.

##### DE-2.2.5 NoSQL Operations Tracking

- **Description:** Enable operation-level auditing on the document, key-value, graph, and wide-column stores the program operates, covering the query, index, and administrative operations those engines expose in place of the statement-level audit a relational engine provides.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is kept separate from Database Activity Auditing because the two engine classes present genuinely different auditing surfaces: a NoSQL store commonly records at the request or collection level with no statement text at all, so its event set has to be chosen from what the engine actually emits rather than mapped over from the relational model.

  The scoping decision follows the same classification-driven basis its relational sibling uses and is recorded in the same place, the CMP, so one store's coverage can be compared against another's rather than each being argued on its own terms.

##### DE-2.2.6 Other Data Services Coverage

- **Description:** Enumerate the remaining data-bearing services the program operates, including message queues, event streams, caches, search indexes, analytics and warehouse services, and data pipelines, and enable each one's audit stream on the same terms as the stores above.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and exists because the services a program forgets are the ones no checklist names: a message queue carrying the same records as the database beside it is a data store by every measure except the one the logging standard was written against.

  It is periodic rather than continuous because the work is a recurring enumeration of what the program has adopted since the last pass, with the resulting configuration then held in place by the coverage-enforcement activity below.

  A service whose provider offers no audit stream at all is recorded in the CMP with whatever compensating record exists, rather than left as an unexplained absence in the coverage report.

##### DE-2.2.7 Data Service Logging Automation

- **Description:** Express the required audit configuration for each data-service class as policy-as-code and deploy it through the program's infrastructure pipeline, so a newly created storage account, database, secrets store, or other data service inherits its audit settings at provisioning rather than acquiring them afterward.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, being the deployment mechanism through which the outcome's other activities are actually applied rather than a record-generation obligation of its own, and it is tagged Automate as a named automation-engineering practice on the framework's substance-based test.

  It is the data-service-scoped counterpart to the sibling Container and Orchestration Platform Logging outcome's Container and Orchestration Logging Automation, the two kept separate because the pipeline that provisions a storage account or a database differs enough from the one that provisions a cluster that one shared policy set would fit neither well.

  Provisioning-time inheritance changes the shape of the problem rather than the effort spent on it: the coverage enforcement below detects the data service created without logging, and this activity is what leaves it nothing to detect.

##### DE-2.2.8 Consistent Logging Coverage Enforcement (data-service sources)

- **Description:** Evaluate every storage account, database, secrets store, and other data service the program operates continuously against the audit configuration required for its class, and remediate or flag each instance that does not meet it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the all-components dimension of the outcome's AU-12 (partial) mapping and is tagged Automate for the continuous policy evaluation it performs in place of a manual review across a data-service estate that changes daily.

  Its heading parenthetical is a permanent disambiguation from the identically named activities under the sibling Infrastructure and Identity Logging and Container and Orchestration Platform Logging outcomes; all three apply the same enforcement pattern to disjoint source classes and stay separate because the required configuration, the remediation action, and the owning team all differ between them.

  What this check can establish is that the setting is present and pointed somewhere, not that records are arriving, so detection of a source that has gone quiet is the sibling SIEM Platform capability's Audit Processing Failure and Silent-Source Alerting rather than a second check built here.

#### DE-2.3 Container and Orchestration Platform Logging

- **Description:** The container platform scheduling the program's workloads runs a control plane of its own, distinct from the cloud or on-premises control plane beneath it and from the data services beside it: the cluster API server that admits and dispatches every workload, the container runtime executing it, and the image supply the workload is built from. Enable the audit stream each of those layers offers, since a cluster's default policy records almost nothing meaningful and a registry's event history is easy to treat as a build concern rather than a security record. Deploy the settings as code rather than by hand, and check continuously that a cluster or registry created yesterday emits what its class is required to emit.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the third of this capability's eight source-class slices, scoped to container and orchestration platform events and disjoint from the four subject slices the Protect pillar already holds and from the other seven taken here, as set out under the sibling Infrastructure and Identity Logging outcome.
  - **Declined:** this outcome is deliberately an audit-record-generation claim rather than a second claim on an asset class the Protect pillar already governs under other families. The Device and Infrastructure domain's Secure Compute Baselines holds CM-2 and CM-7 for container and orchestration baselines and its Malicious Code Protection outcome holds SI-3 for workload runtime protection, while the Application domain's Container Scanning holds RA-5 for image vulnerabilities and its Base Image Lineage Report and Trusted Registry ConMon Report hold SR-4 for image provenance. None of those generates a record of what was requested, started, pulled, or executed, which is what this outcome adds.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** clusters, container runtimes, and registries are operated wherever the program schedules workloads, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted, because the container and orchestration platform in scope is not fielded on control-system equipment.
- **Affected Components:**
  - **Container, Container Orchestration Control Plane:** the runtime layer Container Runtime Monitoring collects start, stop, mount, privilege, and process-execution events from, and the cluster API server above it whose audit policy and stream Kubernetes Control Plane Logging establishes.
  - **Artifact/Model Registry:** cited on the strength of Container Image Tracking alone, the registry being a distinct surface from the CI/CD pipeline that produces the images and from the clusters that run them, and the coverage-enforcement and automation activities extend to it while the two runtime activities do not.
  - **CI/CD Pipeline, Infrastructure-as-Code (IaC):** the expression and delivery path Container and Orchestration Logging Automation uses so a newly created cluster or registry inherits its audit configuration at provisioning rather than acquiring it afterward.
- **Security Impact:** High

##### DE-2.3.1 Kubernetes Control Plane Logging

- **Description:** Enable the API server audit log on every cluster the program operates under an audit policy that records authenticated requests, authorization decisions, exec and port-forward operations, secret access, and admission-controller outcomes, and ship it off the cluster.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for cluster control-plane events, the audit-record dimension the outcome's guidance separates from the configuration and vulnerability claims the Protect pillar already holds over the same asset class.

  The audit policy is the whole of the deliverable rather than the collection, since a cluster's default policy records almost nothing and a policy set to record everything produces a volume retention discards before anyone reads it.

  Exec and port-forward events are the ones to keep at full request detail, being the closest a cluster comes to handing an interactive shell to a workload.

##### DE-2.3.2 Container Runtime Monitoring

- **Description:** Collect the container runtime event stream from every node the program operates, covering container start, stop, image pull, mount, privilege, and process-execution events, and forward it with the pod, namespace, and node identity attached.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for runtime events on the container fleet and does not reopen the SI-3 (partial) claim the Device and Infrastructure domain's Container/Workload Runtime Protection (CWPP) activity holds for the sensor that detects and blocks on the workload itself; that sensor's findings are one input to this stream rather than the whole of it.

  Attaching workload identity at collection time is what makes the records usable, because a runtime event carrying only a container identifier cannot be joined to anything once the container is gone, which on an ephemeral fleet is a matter of minutes.

  It is Level 2 because the mandatory record is the cluster control-plane audit log above, and this adds the node-level view beneath it.

##### DE-2.3.3 Container Image Tracking

- **Description:** Record every image push, pull, tag, promotion, and deletion event the program's registries produce, alongside the digest actually deployed to each cluster, so the image running in production can be traced back to the build that produced it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for registry and deployment events and is strictly the record-generation dimension: the CM-8-family inventory of what the program runs, the SR-4 provenance the Application domain's Base Image Lineage Report and Trusted Registry ConMon Report hold, and that domain's registry hygiene reporting are separate obligations this activity feeds rather than restates.

  Keying records to the image digest rather than the tag is what makes them worth generating, since a mutable tag repointed between the scan and the deployment describes two different images under one name.

  It is Level 2 because the pre-deployment supply-chain controls are the mandatory floor and what this adds is the after-the-fact answer to which build is actually running.

##### DE-2.3.4 Container and Orchestration Logging Automation

- **Description:** Express the required audit configuration for the cluster control plane, container runtime, and image registry as policy-as-code and deploy it through the program's infrastructure pipeline, so a newly created cluster or registry inherits its audit settings at provisioning rather than acquiring them afterward.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, being the deployment mechanism through which the outcome's other activities are actually applied rather than a record-generation obligation of its own, and it is tagged Automate as a named automation-engineering practice on the framework's substance-based test.

  It is the container-and-orchestration-scoped counterpart to the sibling Data Service Logging outcome's Data Service Logging Automation, the two kept separate because a cluster's audit policy is expressed and admitted through the orchestration platform itself rather than through the resource-provider policy engine a data service is governed by.

  Provisioning-time inheritance changes the shape of the problem rather than the effort spent on it: the coverage enforcement below detects the cluster or registry created without logging, and this activity is what leaves it nothing to detect.

##### DE-2.3.5 Consistent Logging Coverage Enforcement (container/orchestration sources)

- **Description:** Evaluate every cluster, container runtime, and image registry the program operates continuously against the audit configuration required for its class, and remediate or flag each instance that does not meet it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the all-components dimension of the outcome's AU-12 (partial) mapping and is tagged Automate for the continuous policy evaluation it performs in place of a manual review across a fleet of clusters and registries that changes daily.

  Its heading parenthetical is a permanent disambiguation from the identically named activities under the sibling Infrastructure and Identity Logging and Data Service Logging outcomes; all three apply the same enforcement pattern to disjoint source classes and stay separate because the required configuration, the remediation action, and the owning team all differ between them.

  What this check can establish is that the setting is present and pointed somewhere, not that records are arriving, so detection of a source that has gone quiet is the sibling SIEM Platform capability's Audit Processing Failure and Silent-Source Alerting rather than a second check built here.

#### DE-2.4 Application/API Logging

- **Description:** An application knows things about a request that no layer beneath it can see: which authenticated principal the session belonged to, which authorization decision was made, and which business transaction the request completed. Instrument the program's web applications, APIs, serverless functions, and workflows to emit that knowledge as structured records, fix the schema every one of those records must conform to, and correlate the application performance telemetry those services already produce against the same request identifiers. The record format is as much of the deliverable as the record itself, because a log nothing can parse is a log nothing will read.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the fourth of this capability's eight source-class slices, scoped to application, API, serverless, and workflow events on the basis the sibling Infrastructure and Identity Logging outcome sets out.
  - **AU-3 (partial):** claimed for Structured Application Logging and the framework's first citation of the control, which two Identity domain activities anticipated: Maintenance Session Monitoring and Recording and Vendor Support Access Monitoring and Audit Logging both record that they draw on audit-logging controls including AU-3 owned by the Network and Operate content rather than defining their own, and this is that claimant. The claim is partial because record content for the provider-emitted source classes elsewhere in this capability is a property of what those services emit rather than a program design decision, verified through the coverage-enforcement activities rather than taken as a second slice.
  - **Declined:** the AU-3 base is cited rather than an enhancement because AU-3(1) describes additional detail beyond the required element set rather than the establishment of it, AU-3(2) describes centralized configuration of audit content on system components rather than an application record format, and AU-3(3) addresses limiting personally identifiable information.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the program's applications, APIs, serverless workloads, and workflow systems are instrumented wherever they are fielded, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted, because the application, API, and workflow classes instrumented here are not fielded on control-system equipment, whose telemetry runs through this capability's OT/Legacy Telemetry Ingestion and Normalization outcome instead.
- **Affected Components:**
  - **Application/API:** the application tier the remaining activities instrument directly, from the request and session records through the structured schema those records conform to.
  - **Serverless/Platform Service:** cited on the strength of Serverless Function Execution Tracking, the invocation record being the only artifact a function leaves behind.
  - **Load Balancer/Reverse Proxy/API Gateway:** cited on the strength of API Gateway Operations Monitoring alone, the gateway being an edge listener the program configures rather than application code it writes.
- **Security Impact:** High

##### DE-2.4.1 Web Application Activities Logging

- **Description:** Instrument each of the program's web applications to record its request, session, authentication, authorization, and state-changing events, preserving the acting user, source, and outcome on every record.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for application-tier events, the class no infrastructure or network record can reconstruct because only the application knows which authenticated principal a request belonged to once the load balancer has terminated the session.

  The events that have to be present are the ones an investigation asks for and a developer rarely instruments unprompted: authorization denials, privilege changes made inside the application, and the state-changing transactions themselves rather than only the requests that carried them.

##### DE-2.4.2 API Gateway Operations Monitoring

- **Description:** Enable request and response logging on every API gateway the program operates, capturing the calling principal, route, method, status, latency, and policy decision for each call traversing the gateway.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and produces the record set the Application domain's Runtime API Inventory and Governance uses to discover which routes are actually in service, which is why no claim is opened here on that outcome's own mappings.

  The calling principal is the field that decides whether the log is worth keeping, since a gateway recording only a client address describes traffic rather than callers and cannot answer which consumer of a shared API changed its behavior.

##### DE-2.4.3 Serverless Function Execution Tracking

- **Description:** Enable invocation and execution logging on every serverless function and event-driven workload the program runs, recording the invoking principal or event source, the execution identity assumed, the duration, and the completion status.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and matters out of proportion to its footprint, because a serverless workload leaves no host to examine after it finishes and the execution record is the only artifact that persists.

  The invoking event source belongs on the record alongside the identity, since a function triggered by an object landing in a storage bucket is reached by controlling the bucket rather than by authenticating to the function, and a log recording only the execution role attributes that invocation to the program itself.

##### DE-2.4.4 Business Process Workflows Logging

- **Description:** Record the business-transaction events the program's workflow, orchestration, and approval systems produce, covering the initiation, approval, modification, and completion of each transaction with the principal responsible for each step.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is what separates an intrusion that reached a system from one that used the system exactly as designed, a difference invisible in every record class beneath the business logic.

  It is the record class insider-threat and fraud investigations actually run on, feeding the sibling Intelligent Detection Systems capability's Insider Threat Indicator Correlation and Investigation rather than being analyzed here.

  It is Level 2 because the technical record set beneath it meets the mandatory detection floor, while this serves an investigative question a program may reasonably scope to its highest-consequence workflows.

##### DE-2.4.5 Structured Application Logging

- **Description:** Define the program's structured log schema, fixing the event type, timestamp, source, principal, outcome, and correlation identifier every application record must carry, and require the program's applications to emit machine-parseable records conforming to it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-3 (partial) mapping, the control obliging audit records to establish what type of event occurred, when and where it occurred, its source, its outcome, and the identities associated with it, which is precisely the element set this schema fixes for the application estate.

  The correlation identifier is the field with the most leverage and the one added last if it is not required from the start, because without it a request crossing four services produces four records that cannot be shown to describe one transaction.

  Conformance is enforced through the shared logging library the program's applications build against rather than reviewed per application, since a schema maintained by convention diverges service by service until the fields it promised are present in name only.

##### DE-2.4.6 APM Telemetry

- **Description:** Collect the application performance telemetry the program's services produce, including distributed traces, dependency calls, error rates, and latency distributions, and carry the same request identifiers on it that the security records use.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, performance telemetry not being an audit record class, and it is recorded here because the question that most often separates an attack from an outage, whether a service degraded under load or under what was being sent to it, is answerable only when both record sets share a request identifier.

  It is Level 3 as an enrichment above the audit record set the outcome's other activities establish, and its recurring cost is rated High because trace-volume pricing is how these platforms are sold and sampling is the lever a program will end up pulling.

##### DE-2.4.7 Application Security Event Logging

- **Description:** Emit an explicit security event from within each application for authentication failures, authorization denials, input-validation rejections, session anomalies, and administrative actions, distinct from the application's general request log.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is separated from Web Application Activities Logging because a security event buried in a general request log at a ratio of thousands to one is present without being findable, and detection content written against it will not survive the first schema change.

  The events named are the ones only the application can observe: an authorization denial reflects a decision nothing outside the application made, and an input-validation rejection reflects a payload the edge tier had already allowed through.

#### DE-2.5 Host and Endpoint Logging

- **Description:** The operating system beneath a workload sees things no application or network record can: the process that spawned an action, the account that ran it, and the security agent watching the host for both. Deploy log-collection and endpoint-protection agents across the program's virtual machines and compute hosts under an audit policy tuned to what host-based detection content depends on, capturing the logon, privilege-use, process-creation, and object-access events each operating system produces alongside the detections its endpoint protection agent makes. What is generated here is the host's own record of what ran on it, a vantage point no layer above the operating system can reconstruct after the fact.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the fifth of this capability's eight source-class slices, scoped to host and endpoint events on the basis the sibling Infrastructure and Identity Logging outcome sets out. This outcome is the host half of what was originally a single combined Host, Endpoint, and Edge-Attack-Surface Logging outcome, split so that the operating-system and endpoint-agent record set generated on every compute host is tracked independently of the edge-tier record set the sibling Edge-Attack-Surface Logging outcome now carries, the two changing in size and ownership on different schedules and carrying disjoint AU-12 slices as a result.
  - **Declined:** no SI-4-family claim is opened here, the Device and Infrastructure domain's Endpoint Detection holding the base for the sensors whose output is forwarded here.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** virtual machines, compute hosts, and workstations run wherever the program operates, and each carries the collection agent and audit policy this outcome sets, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted, because the host and endpoint classes instrumented here are not fielded on control-system equipment, whose telemetry runs through this capability's OT/Legacy Telemetry Ingestion and Normalization outcome instead.
- **Affected Components:**
  - **Virtual Machine/Server, Endpoint/Workstation:** the compute fleet VM Monitoring Agents Deployment enrolls and the Windows and Linux hosts whose operating-system and endpoint-protection records the remaining activities collect, the two classes sharing one agent, audit policy, and forwarding path.
- **Security Impact:** High

##### DE-2.5.1 VM Monitoring Agents Deployment

- **Description:** Deploy the log-collection agent to every virtual machine and compute host in the program's fleet through the golden image and the provisioning pipeline, and treat enrollment as a property of the host rather than as a post-provisioning task.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping as the collection substrate the two operating-system activities below depend on, and it opens no SI-4 claim: what is deployed here is a log-forwarding agent, while the detection sensor across the same fleet is the Device and Infrastructure domain's EDR Sensor Deployment.

  Building the agent into the image is the difference between a coverage figure that holds and one that decays with every host provisioned outside the standard path, which is the same reasoning that outcome applies to its own enrollment.

##### DE-2.5.2 Windows Security Event Collection

- **Description:** Collect the security, system, application, and PowerShell operational event logs from every Windows host under an audit policy that records the logon, privilege-use, process-creation, and object-access events detection content is written against.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping, and the audit policy rather than the collection is the substantive deliverable, since a default Windows configuration does not record process creation with its command line and that single field is what most host-based detection content depends on.

  Script-block logging is included on the same basis and is where the volume concentrates, so its scope is set deliberately against the hosts most likely to be targeted and recorded in the CMP rather than enabled everywhere and then quietly reduced when the bill arrives.

##### DE-2.5.3 Linux System Log Gathering

- **Description:** Collect the authentication, audit subsystem, kernel, and service logs from every Linux host under an audit rule set that records privileged command execution, authentication events, and changes to the files and configurations the host's security posture rests on.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is kept apart from its Windows counterpart because the audit subsystem, its rule syntax, and the events available differ enough that one merged activity would produce a rule set correct for neither platform.

  The rule set is the deliverable and is maintained as configuration alongside the host's hardening baseline, so a rule removed for performance is a reviewable change rather than the silent loss of an event class.

##### DE-2.5.4 Endpoint Protection Monitoring

- **Description:** Forward the detection, quarantine, policy-change, tamper, and agent-health events the program's endpoint protection and detection agents produce into the central log pipeline alongside the operating-system records from the same hosts.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and does not reopen the Device and Infrastructure domain's Endpoint Detection SI-4 (partial) claim, which covers the sensor and the detections it makes; what is added here is that those detections land where every other record class lands, so an endpoint alert can be read against the identity and network activity surrounding it.

  Agent health and tamper events are worth forwarding above the detections themselves, since an agent that has stopped reporting produces no detections at all and is otherwise indistinguishable from a quiet host.

#### DE-2.6 Edge-Attack-Surface Logging

- **Description:** The protective tier standing in front of an application sees the traffic it rejected before a request ever reached the application it was defending, and the attack classes a signature-matching rule set alone does not catch. Capture the web application firewall's evaluated requests, the application-layer attack attempts the edge tier observes beyond the WAF's own rule matches, and the abuse signals the program's API tier records. What is generated here is the edge's own record of what it turned away and what got through anyway, a vantage point no application record can provide on its own, since a rejected request never reaches the application to be logged there.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the sixth of this capability's eight source-class slices, scoped to edge-attack-surface events on the basis the sibling Infrastructure and Identity Logging outcome sets out. This outcome is the edge half of what was originally a single combined Host, Endpoint, and Edge-Attack-Surface Logging outcome, split out because the WAF, layer-7, and API-abuse record set is generated at the boundary a request crosses before it ever reaches a host, is owned operationally by whoever runs the program's edge and API tier rather than whoever runs its compute fleet, and carries an AU-12 slice disjoint from the sibling Host and Endpoint Logging outcome's host-generated records.
  - **Declined:** the three activities are the record-generation layer beneath enforcement outcomes whose claims are not reopened. The Network and Environment domain's Web Application Firewall holds SI-10 (partial) for the input validation and rejection the WAF performs and CM-7(1) (partial) for its gateway enforcement against undeclared routes, the Artificial Intelligence domain's API Abuse Protection holds SC-5 (partial) for the per-principal consumption ceiling at the serving gateway, and the Application domain's Runtime API Inventory and Governance holds SA-11(6) and the other half of that same CM-7(1) claim for the interface inventory and disposition decision behind it.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the protective tier standing in front of an application is fielded wherever that application is, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted, because the edge-tier classes instrumented here are not fielded on control-system equipment, whose telemetry runs through this capability's OT/Legacy Telemetry Ingestion and Normalization outcome instead.
- **Affected Components:**
  - **Network Infrastructure:** cited at the parent level rather than its Web Application Firewall sub-value, since Layer 7 Attack Attempt Capturing's scope extends beyond the WAF to protocol abuse, bot signatures, and request smuggling the edge tier observes by mechanisms other than the WAF's own rule matching, so no single sub-value describes the full edge-tier record set.
  - **Application/API:** the API tier whose quota rejections, enumeration patterns, and repeated authorization failures API Abuse Tracking records.
- **Security Impact:** High

##### DE-2.6.1 Web Application Attack Monitoring

- **Description:** Collect the web application firewall's request records, including the rule matched, the action taken, and enough of the request to characterize the payload, for every request the WAF evaluated rather than only for the ones it blocked.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for the WAF's event stream and sits beneath the Network and Environment domain's Web Application Firewall outcome, whose SI-10 (partial) claim covers the input validation and rejection the WAF performs and is not reopened here.

  Recording evaluated requests rather than only blocked ones is the substantive choice: a block is the end of one attempt, and the reconnaissance that preceded it is visible only in the requests that passed.

  Payload capture is bounded so the log does not become a store of the credentials and personal data attackers submit, and that bound is recorded in the CMP.

##### DE-2.6.2 Layer 7 Attack Attempt Capturing

- **Description:** Capture the application-layer attack attempts the edge tier observes beyond the WAF's own rule matches, including protocol abuse, request smuggling, bot and automation signatures, and credential-stuffing request shapes, as records carrying the source and the pattern matched.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is separated from the WAF stream above because the attack classes it records are the ones a signature-matching rule set does not fire on: a credential-stuffing run is well-formed traffic in every individual request and exists only as a shape across many of them.

  It generates records rather than acting on them, so it opens no claim on the boundary controls the Network and Environment domain holds.

  It is Level 2 because the mandatory application-layer record floor is met by the WAF and application activities, and this adds the classes those two miss.

##### DE-2.6.3 API Abuse Tracking

- **Description:** Record the abuse signals the program's API tier observes, including quota and rate-limit rejections, enumeration and scraping access patterns, anomalous parameter and object-identifier sequences, and repeated authorization failures attributable to a single caller.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is the record-generation layer beneath the two enforcement outcomes the outcome's guidance names, whose SC-5 and interface-inventory claims are not reopened.

  What is generated here is the record of the attempt, including every attempt a ceiling refused, without which an enforcement action leaves no evidence of what it stopped.

  Repeated authorization failures attributable to one caller are the highest-value pattern in the set, being the signature of object-identifier enumeration against an API whose authorization is otherwise working exactly as designed.

#### DE-2.7 Network Security Logging

- **Description:** Every intrusion has to move, and movement leaves a record on the fabric it crossed whether or not anything on either end of the connection was instrumented. Collect the flow records, firewall allow and deny events, and resolver query logs the program's network estate produces, stitch the records describing a single connection into one coherent account of it, and derive the conversation-level analytics that make a record set of this size usable. What is owned here is the production of those records, not the detection performed over them.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the seventh of this capability's eight source-class slices, scoped to network fabric events on the basis the sibling Infrastructure and Identity Logging outcome sets out, the generation-versus-consumption boundary against the Network and Environment domain being the one worth stating plainly: this outcome claims the records the program's telemetry platform carries rather than the platform itself.
  - **Declined:** SI-4 is not reopened. The Network and Environment domain's Network Telemetry and Security Posture Visualization holds SI-4 (partial) for the Centralized Network Telemetry and Analytics Platform, meaning the monitoring mechanism itself, and its guidance records that the platform is protective infrastructure the Operate pillar later consumes. That domain's Flow Logs Monitoring and Optimization activity is a downstream consumer on the same terms, its guidance stating that it consumes that platform rather than standing up a new monitoring capability and carries no independent citation, and the two analytic activities in this outcome decline citations for the same reason. SI-4 and SI-4(18) are likewise not reopened for the resolver records, both being held by that domain's DNS Advanced Protection, and SI-4(16) is not reopened for the stitching activity, the sibling Intelligent Detection Systems capability's Correlated Threat Detection and Analytics holding it for detection-purpose correlation across the program's monitoring tools.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an intrusion has to move across whatever fabric the program operates, and the flow, firewall, and resolver sources that record it exist in every one of those environments, isolated enclaves included.
  - **Cyber-Physical System (OT/ICS):** omitted, because process-network telemetry is captured passively under this capability's OT/Legacy Telemetry Ingestion and Normalization outcome rather than through the flow, firewall, and resolver record sources instrumented here.
- **Affected Components:**
  - **Routing/Switching Fabric, Network Firewall, DNS Infrastructure:** the three record sources this outcome turns on, the virtual and physical fabric Network Flow Logs Capturing collects from, the firewalls Firewall Activity Monitoring collects allow, deny, session, and rule-change events from, and the resolution paths DNS Query Data Collection covers.
  - **Load Balancer/Reverse Proxy/API Gateway:** cited on the strength of Network Event Correlation alone, that activity stitching proxy records into the connection account alongside the flow, firewall, and resolver sources its siblings generate.
  - **Network Telemetry/Monitoring Platform:** the platform these records are carried on and the conversation-level analytics Network Traffic Flow Analytics publishes from, consumed here rather than established here.
- **Security Impact:** High

##### DE-2.7.1 Network Flow Logs Capturing

- **Description:** Enable flow record collection across the program's virtual networks, subnets, network interfaces, and physical routing and switching estate, capturing source, destination, port, protocol, byte and packet counts, and disposition for every conversation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and turns on the record sources the Centralized Network Telemetry and Analytics Platform carries rather than establishing that platform, which is the boundary the outcome's guidance draws.

  Coverage of the internal east-west path is what decides the record set's value, since flow records collected only at the perimeter describe an intrusion's arrival and nothing about its movement afterward.

  Recurring cost is rated High because flow records are priced per record on most cloud providers and are, with data-plane logs, where a logging budget is actually spent, so sampling decisions are made deliberately and recorded in the CMP rather than inherited from a provider default.

##### DE-2.7.2 Firewall Activity Monitoring

- **Description:** Collect the allow, deny, session, and rule-change events from every firewall in the program's estate, cloud-native and physical alike, preserving the identity of the matched rule on each record.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping. The matched rule identifier is what turns a firewall log into an answerable record, because a denial with no rule attached tells an investigator that something was stopped and nothing about which part of the policy stopped it, and it is also the field the Network and Environment domain's rule-tightening work depends on.

  Rule-change events are collected alongside the traffic events and are the class an investigation reaches for first, a permitted connection being unremarkable until the record shows the rule permitting it was added an hour earlier.

##### DE-2.7.3 DNS Query Data Collection

- **Description:** Collect the resolver query and response logs from every DNS resolution path the program operates, covering cloud-provider resolvers, on-premises servers, and endpoint-forwarded resolution, with the querying host or workload identity attached.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and generates the record set the Network and Environment domain's DNS Advanced Protection analyzes under its own claims, neither of which is reopened here.

  Attribution to the querying workload is what makes the records usable, since resolution through a forwarder chain that rewrites the source attributes every query to the resolver and leaves the record set answerable only in aggregate.

  An encrypted resolution path bypassing the program's resolvers is recorded as a coverage gap rather than read as an absence of queries, the enforcement that closes it belonging to that same domain.

##### DE-2.7.4 Network Event Correlation

- **Description:** Stitch the flow, firewall, resolver, and proxy records describing one connection into a single record before forwarding, resolving address, port, and identity fields to a common representation so downstream analysis reads one account of the connection rather than four fragments of it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation and deliberately does not reopen the SI-4(16) (partial) claim the sibling Intelligent Detection Systems capability's Correlated Threat Detection and Analytics holds: that claim covers correlation across the program's monitoring tools for detection purposes, and what is performed here is source-side assembly of records describing the same connection before any detection logic reads them.

  Address translation is where the distinction becomes necessary rather than tidy, since a connection recorded at three points under three addresses is three unrelated events to any rule that reads it unstitched.

  It is Level 2 because the mandatory obligation is generating the underlying records, and this improves what they are worth once generated.

##### DE-2.7.5 Network Traffic Flow Analytics

- **Description:** Derive the conversation-level analytics the flow record set supports, including top talkers, protocol and volume baselines, first-seen conversations, and unexpected egress destinations, and publish them as a standing view of what the network is actually carrying.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, consuming the Centralized Network Telemetry and Analytics Platform that the Network and Environment domain's Network Telemetry and Security Posture Visualization established under its SI-4 (partial) claim rather than standing up a monitoring capability of its own, which is the basis on which that domain's Flow Logs Monitoring and Optimization declines a citation while working from the same records.

  It is tagged Visualize on the structured field's own definition, a report surfacing status in a consumable and actionable form, on the same reading the sibling Intelligent Detection Systems capability applies to its Identity Security Posture Scoring activity despite neither heading carrying dashboard wording.

  It stops deliberately at describing what is normal, the decision about what is malicious belonging to that capability's detection content rather than to this view.

#### DE-2.8 OT/Legacy Telemetry Ingestion and Normalization

- **Description:** A programmable logic controller emits no audit record, a serial console emits a character stream, and a proprietary historian emits a format its vendor never documented, so on this estate the record has to be manufactured from outside rather than requested from within. Capture the process-network protocol telemetry from taps and span ports that place nothing on the segment, translate the output legacy IT systems produce in formats the enterprise pipeline cannot read, and map both onto the common schema the correlation surface expects. Nothing in this outcome writes to, polls, or otherwise reaches a controller.
- **NIST Control Mapping:**
  - **AU-12 (partial):** the eighth and last of this capability's source-class slices, scoped to the OT and legacy telemetry-capture dimension on the basis the sibling Infrastructure and Identity Logging outcome sets out. What this outcome adds is the raw protocol capture and schema normalization that feeds both the Network and Environment domain's OT/Legacy Passive Monitoring analysis and the enterprise correlation surface above it, which is exactly the division the sibling Intelligent Detection Systems capability's Network/OT Intrusion and Anomaly Detection outcome describes from the other side. This outcome is also what two activities in that capability were written to consume by name: Security Telemetry Centralization takes this normalized output as an input to the correlation surface, and OT/ICS-Aware Anomaly Detection applies enterprise detection content to it.
  - **Declined:** the boundary against the Network and Environment domain's OT/Legacy Passive Monitoring is the one that has to be exact because the two look adjacent and are not. That outcome holds SI-4(13) (partial) and SI-4(5) (partial) for the baseline profiling, model tuning, and control-room alerting it performs on the process segments themselves, and neither is reopened here. AU-3 is deliberately not claimed either, even though normalization concerns record content, the control obliging a system to ensure its own audit records contain the required elements while a legacy protocol offers no ability to change what the source emits, so what happens here is reconstruction of those elements from outside rather than generation at the source; the AU-3 claim sits with the sibling Application/API Logging outcome, where record content is a design decision the program can actually make.
- **Deployment Type:**
  - **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT and legacy equipment runs on the on-premises, control-system, and isolated networks, matching every other OT-scoped outcome in the framework. Legacy System Log Format/Protocol Translation is narrower still than its two siblings, applying wherever a legacy IT system exists rather than requiring a process segment.
  - **Cloud, Hybrid:** omitted, on the same basis: there is no OT or legacy estate in either to capture from.
- **Affected Components:**
  - **Industrial Controller/SCADA:** the controllers, HMIs, and historians whose conversations OT/Legacy Protocol Telemetry Collection decodes off the wire.
  - **Legacy IT (Unpatchable, Non-Industrial):** the estate Legacy System Log Format/Protocol Translation reaches.
  - **OT/ICS Passive Network Monitoring:** the taps and sensors the Device and Infrastructure domain's OT/Legacy Passive Protocol-Aware Discovery placed, which collection reuses rather than introducing new devices onto a segment whose fully enumerated asset inventory is itself a control.
  - **Virtual Machine/Server:** the terminal server or scheduled-export host the translation activity depends on as an intermediary; that intermediary is the only general-purpose compute this outcome touches, and the other two activities do not reach it.
- **Security Impact:** High

##### DE-2.8.1 OT/Legacy Protocol Telemetry Collection

- **Description:** Capture process-network protocol telemetry from the passive taps and span ports already positioned on the program's OT and legacy segments, decoding the industrial protocols in use into structured records without transmitting, polling, or otherwise placing anything on the segment.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for the telemetry-capture dimension and produces the record stream both the Network and Environment domain's OT/Legacy Passive Monitoring and the enterprise correlation surface read, without reopening that outcome's own claims.

  The non-disruptive constraint its heading previously carried as a parenthetical is a design requirement rather than a preference, and the Description now states it: an active scan or a poll against a controller can itself produce the process consequence the monitoring exists to prevent, which is why collection reuses taps already placed rather than introducing a device onto the segment.

  Protocol decoding coverage is the practical limit worth stating up front, since a proprietary protocol the collector cannot decode yields a record of the conversation without its meaning, and that limitation is recorded in the CMP rather than presented as coverage.

##### DE-2.8.2 Telemetry Normalization to Common Schema for SIEM Ingestion

- **Description:** Map the decoded OT and legacy telemetry onto the program's common event schema, populating the event type, timestamp, source, asset, and outcome fields consistently so a process-network record can be joined to the identity, endpoint, and network records around it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is the specific output the sibling Intelligent Detection Systems capability names twice by reference to this outcome, in its Security Telemetry Centralization and OT/ICS-Aware Anomaly Detection activities. It is tagged Automate for the transformation pipeline, which applies at stream volume a field mapping no operator could perform per record.

  Asset identity is the field most often underivable from the telemetry alone and is resolved against the OT inventory the Device and Infrastructure domain's OT/Legacy Passive Protocol-Aware Discovery maintains rather than inferred from an address, because an address on a process segment identifies a position in the topology and not reliably the device occupying it.

##### DE-2.8.3 Legacy System Log Format/Protocol Translation

- **Description:** Translate the log output legacy IT systems produce in formats the enterprise pipeline cannot read, such as serial console streams, fixed-width mainframe records, and proprietary historian exports, into parseable records carried on the same common schema.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and stays distinct from the OT protocol collection above because the problem is a different one: an industrial protocol is captured off the wire and decoded, while a legacy IT system emits a record it considers complete in a format written before the enterprise pipeline existed, so the examples its heading previously carried as a parenthetical now sit in the Description where the distinction is visible.

  Collection frequently needs a physical intermediary, a terminal server for a serial console or a scheduled export for a historian, and that intermediary becomes part of the audit path whose own availability has to be watched or the source goes quiet without anyone noticing.

  Its applicability is narrower than the outcome's other two activities, reaching wherever a legacy IT system exists rather than requiring a process segment, and it is Level 2 because the mandatory record classes are met by the modern estate's own logging while this recovers what the systems predating it would otherwise contribute nothing to.

### DE-3 SIEM Platform

Every detection rule and every log source in this domain rests on something underneath them that is already collecting, still holding what it collected, and unaltered since it arrived. SIEM Platform is that substrate: the aggregation platform and its source connections, the retention tiers and periods the program's investigation window requires, the tamper-evidence and duty separation that make a retained record worth reading, and the time discipline without which records drawn from different systems cannot be placed in order. What it owns is platform mechanics rather than detection content, which is why the sibling Intelligent Detection Systems and Comprehensive Logging capabilities each defer retention, audit-log integrity, cross-repository correlation, and time synchronization to this capability by name instead of solving them locally.

#### DE-3.1 SIEM Capabilities

- **Description:** A program that has centralized its telemetry but connected only half of it, or connected all of it and written no rules over it, has bought storage rather than detection. Stand up the platform, connect each source class the sibling Comprehensive Logging capability generates, configure the correlation and alerting engine that reads across those sources into one time-ordered trail, automate the actions a matched rule triggers, present the result on the views the security organization actually works from, and integrate the platform's AI-assisted analysis where it reduces triage load rather than creating a second queue nobody reads. What is built here is the machinery; the detection content it executes belongs to the sibling Intelligent Detection Systems capability.
- **NIST Control Mapping:**
  - **AU-6 (partial):** the second slice of the base control, split by record class in the same way this domain splits AU-12: the sibling Intelligent Detection Systems capability's Identity Threat Detection holds the identity record class, and this outcome holds the platform-executed review, analysis, and reporting across every other class the pipeline carries, the two tracked jointly to demonstrate AU-6 in full. The claim does not reopen the detection-content boundary, since what is claimed is the review mechanism and its reporting path rather than the rules that say what unusual looks like, which the sibling capability authors.
  - **AU-6(1) (full):** carried by AI-Powered Analysis Integration together with Detection/Correlation Rule Configuration, the enhancement asking that review, analysis, and reporting be integrated through automated mechanisms rather than performed by hand over exported extracts. It is claimed here by prior reservation recorded in three places: Identity Threat Detection, which names this capability for the automated review integration; the Device and Infrastructure domain's Endpoint Response; and the Artificial Intelligence domain's Production Abuse Monitoring.
  - **AU-6(3) (full):** carried by Data Source Connections and Detection/Correlation Rule Configuration, which together correlate records held in repositories that were never designed to be read against one another. It rests on the same three reservations, Endpoint Response's Extended Detection and Response (XDR) activity declining AU-6(3) explicitly on the ground that program-wide audit-record correlation is this capability's, and Identity Threat Detection and Production Abuse Monitoring recording the same.
  - **AU-7 (full):** the framework's first citation of that control, taken for the report generation built on the query surface and for the preservation of the original record content and time ordering alongside the normalized copy, a property the sibling Audit Log Integrity Protection outcome then protects but does not itself create.
  - **AU-7(1) (full):** the ability to process, sort, and search records by field, which is the query surface an investigation is actually conducted through, and the framework's first citation of that enhancement.
  - **AU-12(1) (partial):** the compilation half of the enhancement, the assembly of a system-wide audit trail from every source class, and the claim the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome left open by name; the time-correlation-tolerance half sits with the sibling Time Synchronization outcome and the two are tracked jointly.
  - **SI-4(12) (partial):** the program-wide residual the Artificial Intelligence domain's Production Abuse Monitoring explicitly reserved for the Operate pillar's SIEM alerting when it took the ML-serving slice, disjoint from that claim by scope rather than by mechanism.
  - **Declined:** no AU-12 base claim is opened, record generation being the sibling Comprehensive Logging capability's across all twelve of its claimants, and no IR-family claim is opened either, incident handling belonging to this pillar's Response domain and the endpoint response mechanisms to the Device and Infrastructure domain's Endpoint Response.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the platform, its source connections, its correlation engine, and its views are fielded wherever the program operates, an isolated enclave taking an instance of its own because it cannot route its records outward to an enterprise one.
  - **Cyber-Physical System (OT/ICS):** the normalized OT telemetry the sibling Comprehensive Logging capability's OT/Legacy Telemetry Ingestion and Normalization outcome produces is connected, correlated, and alerted on here alongside IT telemetry, an operation performed on collected records that touches no controller.
- **Affected Components:**
  - **Compute, Security Information and Event Management (SIEM) Platform:** the platform mechanics the outcome's activities configure, together with the compute the platform's ingestion, indexing, and query tiers are sized against and run on.
  - **Identity Platform, Network Infrastructure, Application/API, Endpoint/Workstation, OT/ICS Device:** the source classes Data Source Connections attaches, each delivering its records onto the common schema for the correlation engine to read across.
  - **Third-Party API Model:** cited on the strength of AI-Powered Analysis Integration alone, the assistant being a vendor-operated model the platform reaches over an API rather than one the program serves; where the program hosts that model itself it is governed as a fielded model under the Protect pillar's Artificial Intelligence domain, and where an enclave has no route to a vendor service the sub-value does not apply at all.
- **Security Impact:** High

##### DE-3.1.1 SIEM Platform Deployment

- **Description:** Field the SIEM platform itself, sizing its ingestion, indexing, and query capacity against the daily volume the program's source classes actually produce and placing an instance wherever an enclave cannot route its records outward.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Extensive
- **Cost:** One-Time: High; Recurring: Extensive
- **Time Estimation:** Long-term (6+ months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-7 (full) and AU-7(1) (full) mappings, the platform being what provides the reduction, report generation, and field-level search capability those cite.

  Sizing is done against measured volume rather than an estimate, because the ingestion tier is licensed per unit of data on nearly every product and a program that under-sized it discovers the fact by having sources silently dropped at the point where it most needs them.

  An air-gapped or otherwise isolated enclave needs its own instance rather than a connection to the enterprise one, which makes the platform a per-boundary cost and is the single largest driver of the recurring rating here.

##### DE-3.1.2 Data Source Connections

- **Description:** Connect every source class the sibling Comprehensive Logging capability generates to the platform, and verify for each connection that records arrive parsed onto the common schema with their entity fields resolved rather than as unparsed text.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-6(3) (full) and AU-12(1) (partial) mappings, since records cannot be correlated across repositories or compiled into one trail until each repository has an active connection delivering them in a comparable form. A connector that ingests but does not parse is the failure that looks like success on a coverage report: the data is present, the volume is billed, and no rule can read it.

  Whether a connected source is still delivering is not this activity's to watch, the sibling Audit Log Integrity Protection outcome's Audit Processing Failure and Silent-Source Alerting owning that question for every connection made here.

  This activity is maintained independently of the sibling Intelligent Detection Systems capability's Security Telemetry Centralization activity, which performs the same source-to-schema and entity-resolution work over the same source classes for the XDR correlation engine's ingestion specifically; the two pipelines are kept separate because this activity's connections are what its own AU-6(3) (full) and AU-12(1) (partial) mappings apply to, and collapsing the two into one shared pipeline would make the SIEM platform's cross-repository correlation and audit-trail compilation dependent on an ingestion path this outcome does not control.

##### DE-3.1.3 Detection/Correlation Rule Configuration

- **Description:** Configure the platform's correlation engine, rule thresholds, suppression windows, and alert routing so that a matched rule raises an alert to the security organization with the records that produced it attached and the destination it is routed to already decided.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-6 (partial), AU-6(1) (full), and AU-6(3) (full) mappings and part of its SI-4(12) (partial) mapping, the engine performing the review across repositories and the routing being the automated alert to organizational personnel the enhancement names.

  The boundary against the sibling Intelligent Detection Systems capability is worth stating plainly because the two are adjacent: that capability's Correlated Threat Detection and Analytics authors the detection logic and deploys it through its own version-controlled pipeline, while what is configured here is the engine that runs it, the thresholds it evaluates against, and the path an alert takes once raised.

  It is not tagged Automate, the framework excluding generic configuration and definition activities from the discipline regardless of what the configured system then does automatically.

##### DE-3.1.4 Response Action Automation

- **Description:** Enable the response actions a matched rule may take on its own, covering enrichment, ticket creation, tagging, suppression, and notification, and bound explicitly which of them are permitted to fire before an analyst has read the alert.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(12) (partial) mapping and is tagged Automate on the framework's substance-based test, the actions replacing analyst effort that would otherwise be spent on the mechanical part of every alert.

  No IR-family citation is taken: the Device and Infrastructure domain's Endpoint Response holds IR-4(1) for the automated investigation and remediation its agent performs on a device, and the playbooks, containment procedures, and approval gates that decide when a response fires belong to this pillar's Response domain, so the actions configured here stop at enrichment, ticketing, and notification unless that domain's procedures authorize more.

  Actions touching OT or safety-critical systems are excluded from automation outright and routed to the Response domain's human-in-the-loop path, on the same basis the Network and Environment domain applies to containment of a process segment.

##### DE-3.1.5 Dashboard Monitoring

- **Description:** Build the platform views the security organization works from, covering the live alert queue and its aging, ingestion health and volume per connected source, and the summary of detection and response posture that leadership reads.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the report-generation dimension of the outcome's AU-7 (full) mapping and part of its AU-7(1) (full) mapping, a saved view over searchable fields being the form audit record reduction actually takes on a modern platform.

  It is the capability's designated Visualize instance and is distinct from the sibling Intelligent Detection Systems capability's Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard, which renders what the program is able to detect while these views render what it is detecting and whether the data behind that is arriving.

  The ingestion-health view is the one that earns its place fastest, because it makes a source class that stopped delivering visible to the same people who would otherwise read its absence as quiet.

##### DE-3.1.6 AI-Powered Analysis Integration

- **Description:** Integrate the platform's AI-assisted analysis into the triage path, scoping what it may summarize, correlate, and recommend, and requiring that every assertion it makes is traceable to the underlying records before an analyst acts on it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's AU-6(1) (full) mapping, the enhancement's concern being the integration of review and analysis through automated mechanisms, and it is tagged Automate as a named automation-engineering practice.

  A summary an analyst cannot trace back to the records it was drawn from is a second unreviewed queue rather than a reduction in one, which is why traceability is a scoping requirement here and not a preference.

  Where the assistant is a model the program hosts rather than a feature the platform vendor operates, it is governed as a fielded model under the Protect pillar's Artificial Intelligence domain rather than as a SIEM setting, and where the enclave has no route to a vendor service the activity does not apply at all, which is why it is Level 3 and why the recurring cost is rated against consumption-metered pricing.

#### DE-3.2 Log Retention Strategy

- **Description:** Records cost money every day they are held and are worth nothing on the day an investigation asks for one that was already deleted, and retention is where those two facts get reconciled deliberately rather than by whatever the platform's default was. Decide how long each record class must remain queryable, move records between hot, cold, and archive tiers as they age, forward to the downstream systems that need their own copy without letting the forwarded copy become the only one, and hold alerts and detection results on a clock of their own rather than the raw telemetry's. The periods themselves are AO-facing determinations and belong in the CMP alongside the program's other configuration decisions.
- **NIST Control Mapping:**
  - **AU-4 (full):** the allocation of storage capacity sufficient to meet the program's retention periods, which is what tiering is for, and a framework-first citation.
  - **AU-4(1) (full):** the off-load of records onto systems other than the ones audited, carried by External Forwarding and likewise a framework-first citation.
  - **AU-11 (full):** lands here by reservation from three outcomes that each declined it for the same reason: the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome and its Identity Log Retention Extension activity, which contribute an identity-specific period and name this outcome for the program-wide obligation, and the Artificial Intelligence domain's Training Job Audit Logging, which contributes a period matched to the service life of the models a run produced and records that program-wide audit retention is the Operate pillar's. Those source-specific periods are floors this outcome sets the program-wide policy above rather than competing claims, and they are the reason the claim can be full here without leaving them stranded.
  - **AU-11(1) (full):** the archive tier's retrieval capability, cited alongside the base per the framework's enhancement-preference rule because the base's obligation to retain and the enhancement's obligation to still be able to read what was retained fail independently of each other.
  - **Declined:** the capacity warning that AU-5(1) requires is not claimed here, sitting with the sibling Audit Log Integrity Protection outcome's Audit Processing Failure and Silent-Source Alerting activity alongside the rest of the audit-failure alerting.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every record class the program holds is tiered, aged, and retained under these periods wherever it operates, an isolated enclave differing only in that its forward to a downstream destination runs through the approved cross-domain path rather than a network route.
  - **Cyber-Physical System (OT/ICS):** normalized OT telemetry is retained on these same tiers under these same periods, and OT record classes frequently carry the longest of them, a process-safety investigation reaching back further than an IT intrusion investigation typically does.
- **Affected Components:**
  - **Security Information and Event Management (SIEM) Platform:** the hot tier and the tiering, aging, and forwarding configuration the outcome's activities set, along with the alert and detection records held on their own clock.
  - **Backup/Archive Repository:** the cold and archive tiers the long-term periods are enforced on and the restore-and-read path AU-11(1) is demonstrated through.
  - **Analytics/Warehouse Service:** the downstream destinations External Forwarding delivers to, such as the program's data lake, whose own retention has to be confirmed before the forward counts against any obligation.
- **Security Impact:** High

##### DE-3.2.1 Tiered Storage Routing

- **Description:** Assign each record class to a hot, cold, or archive tier according to how long it stays worth querying interactively, configure the platform to move records between tiers automatically as they age, and document the tier boundaries and their basis in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-4 (full) mapping, tiering being the mechanism by which capacity is allocated to meet a retention requirement that hot storage alone could not fund.

  The boundary that matters is the hot-to-cold one, since it is set by how far back a live investigation reaches without an analyst having to ask for a restore, and a boundary drawn purely on cost reliably lands inside that window.

  Rehydration latency and per-query cost are properties of the cold and archive tiers to be measured before the boundary is chosen, not discovered during the first incident that needs them.

##### DE-3.2.2 Long-Term/Archive Retention Policy Configuration

- **Description:** Set the retention period each record class must meet against the program's investigation window and its AO-approved and regulatory obligations, configure the archive tier to enforce that period, and record each period and its basis in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-11 (full) and AU-11(1) (full) mappings. Long-term retrievability is a format and key-availability problem at least as much as a storage one: an archive written in a schema the current platform no longer parses, or encrypted under a key rotated out of existence, has been deleted by a slower route, so a periodic restore-and-read test is what turns the enhancement's claim into something demonstrable.

  Where the program's retention obligation exceeds the platform vendor's maximum configurable period, the residual is met through the sibling External Forwarding activity's destination rather than by shortening the period to what the product supports.

##### DE-3.2.3 External Forwarding

- **Description:** Forward the record classes downstream systems require to their destinations, such as the program's data lake, a mission partner's archive, or a third-party retention service, and verify that each destination retains what it received before treating the forward as satisfying any retention obligation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-4(1) (full) mapping, the enhancement's point being that records held only on the system that produced them are within reach of whoever compromised it.

  A forwarding configuration is not a retention control until the destination's own retention has been confirmed, because a downstream analytics platform commonly keeps far less than the security pipeline does and the program discovers the difference only when both copies are gone.

  In an air-gapped or isolated enclave the forward is a reviewed transfer through the program's approved cross-domain path rather than a network route, which changes its cadence from continuous to whatever that path supports and makes the transfer itself an auditable event.

##### DE-3.2.4 Security Alert and Detection Data Retention/Archival Policy

- **Description:** Decide how long alerts, incident records, detection results, and analyst dispositions are kept independently of the raw telemetry that produced them, and document the period, its basis, and what each retained alert must carry in the CMP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity contributes the detection-data dimension of the outcome's AU-11 (full) mapping and is separated from the raw-telemetry periods above because the two are answering different questions: an alert raised eighteen months ago is frequently the reason someone wants telemetry that was aged out at twelve, which means the alert record has to be readable on its own and carry enough context to stand without the records behind it.

  Detection data is also a fraction of the volume, so a longer period costs little and is the cheapest lever the program has on its own investigative reach.

  Incident case records are retained on the terms this pillar's Response domain sets under the IRP rather than on this period, and where the two differ the longer governs.

#### DE-3.3 Audit Log Integrity Protection

- **Description:** An audit record answers a question only if nobody with a reason to lie could have changed it first, and the party best placed to change it is an administrator of the system that holds it. Lock the centralized store so records can be neither modified nor deleted before their retention period expires, separate administration of the logging platform from administration of the systems it audits, and alert when the logging function itself fails, fills, or falls silent at a source that should still be reporting. These protections are applied at the destination the program's records converge on, which is the one place an adversary or an insider can reach in order to change the record everywhere at once.
- **NIST Control Mapping:**
  - **AU-5 (full), AU-5(1) (full):** the audit-failure alerting and the storage-capacity warning, both carried by Audit Processing Failure and Silent-Source Alerting; the silent-source watch this outcome adds beyond the enhancements' literal text is what the sibling Comprehensive Logging capability's three Consistent Logging Coverage Enforcement activities deferred here by name.
  - **AU-9 (partial):** scoped to the centralized destination and to the logging tooling that manages it, and the claim the sibling Comprehensive Logging capability's Log Storage Operations activity declined and named this outcome for; the residual sits with the two Protect-pillar outcomes that protect their own source-side stores before records reach the pipeline, and the set is tracked jointly.
  - **AU-9(2) (full):** holding the repository on a system separate from the systems being audited, the framework's first citation of that enhancement and the completion of the routing those source-side activities begin.
  - **AU-9(3) (partial):** the third of four disjoint slices of the enhancement: the first two are the Application domain's Approver and Reviewer Audit Log for code review and approval records and the Artificial Intelligence domain's Training Job Audit Logging for training-run records, both of which state that program-wide audit protection and retention are the Operate pillar's subject, and the fourth is the Data domain's Data Provenance and Lineage Verification for the provenance ledger. This slice covers the cryptographic protection of the centrally held records for every other source class the sibling Comprehensive Logging capability generates, which is the general population those three narrow claims were carved out of.
  - **AU-9(4) (full):** the duty separation, the enhancement authorizing management of audit logging functionality to only a subset of privileged users.
  - **Declined:** AU-9(6) is deliberately not claimed, since read-only access to audit information addresses who may read the records while what is enforced here is who may administer the function, and a program tailoring AU-9(6) in would map it onto the same activity rather than a new one. AU-5(2) is not separately claimed either, the alerting timeframe the AO sets on the base already carrying the program's near-real-time expectation.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the immutability lock, the separated administrative role, and the audit-failure alerting are applied at the centralized destination wherever the program holds one, an isolated enclave protecting its own instance on the same terms.
  - **Cyber-Physical System (OT/ICS):** included on the strength of the silent-source watch, which covers the OT collection path and is the most consequential place it applies: a terminal server or a scheduled historian export is a single point of failure with no error channel of its own, so its silence is indistinguishable from a quiet process segment until something asks.
- **Affected Components:**
  - **Security Information and Event Management (SIEM) Platform:** the centralized store whose retention lock and cryptographic binding are configured here, and the pipeline whose failure, capacity, and per-source silence are alerted on.
  - **Privileged Access Management:** the separated logging-administrator role, the effective permissions it is verified against, and the break-glass exception whose every use alerts.
- **Security Impact:** High

##### DE-3.3.1 Write-Once/Immutable Log Storage Configuration

- **Description:** Configure the centralized log store with an immutability or retention lock that prevents modification and deletion of a record before its retention period expires, including by the account that administers the store itself, and bind stored records cryptographically so that later alteration is detectable.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-9 (partial), AU-9(2) (full), and AU-9(3) (partial) mappings. A retention lock that a sufficiently privileged account can shorten is not immutability, which is why the distinction between a governance-mode and a compliance-mode lock is the substantive configuration decision here rather than a vendor detail: only the latter binds the account that set it.

  Cryptographic binding is what remains meaningful when the platform is operated by the same organization whose systems it audits, since an integrity property that depends on the operator not tampering answers nothing about the operator.

##### DE-3.3.2 Log Administrator and System Administrator Duty Separation

- **Description:** Restrict administration of the logging platform, its retention settings, and its collection configuration to a role held only by people who hold no administrative rights on the systems being audited, and record the separated roles and the break-glass exception in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-9(4) (full) mapping. The separation has to be verified as an effective-permissions question rather than a role-assignment one, because the ordinary cloud tenant grants its global administrator implicit authority over the log workspace as well as over everything the workspace watches, and a role diagram showing two distinct groups is silent about that path.

  Break-glass access to the logging platform is retained rather than eliminated, since a program that can lock itself out of its own audit trail has traded one integrity failure for an availability one, and every use of it alerts through the sibling Audit Processing Failure and Silent-Source Alerting activity.

##### DE-3.3.3 Audit Processing Failure and Silent-Source Alerting

- **Description:** Alert the security organization when the logging pipeline fails, when its allocated storage volume approaches capacity, and when a source that reported yesterday has stopped reporting today, and decide for each case what the platform does next.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-5 (full) and AU-5(1) (full) mappings. The silent source is the harder of the two halves by a wide margin: a pipeline failure announces itself with an error, while a source that simply stopped emitting produces nothing at all, so detection has to be built as a per-source expectation of arrival with its own cadence rather than as an error to catch.

  The response that the AU-5 base's second part requires is a real decision and not a formality, since an isolated enclave whose log volume is full must choose between overwriting its oldest records and halting the function generating them, and that choice belongs in the CMP made deliberately in advance rather than by whoever is on shift.

  Every connection the sibling SIEM Capabilities outcome's Data Source Connections activity establishes becomes a source this activity is expected to watch, which is the coupling that keeps a decommissioned source from being indistinguishable from a suppressed one.

#### DE-3.4 Time Synchronization

- **Description:** Two records of one event, drawn from two systems whose clocks differ by four minutes, describe two events, and no correlation rule written over them will ever conclude otherwise. Discipline every clock in the estate against a common authoritative source, operate the program's own time service where an external one cannot be reached or accredited, hold timestamps to a single format and granularity as records are written, and watch for the drift that returns quietly whenever a host loses its synchronization path. Without this outcome the platform's time ordering exists but means nothing, and the audit trail it produces cannot support the reconstruction it was retained for.
- **NIST Control Mapping:**
  - **AU-8 (full):** cited bare, its Rev 5 enhancements having been withdrawn and incorporated elsewhere, matching the framework's rule for a control with no current enhancements; what it obliges is that timestamps are generated from internal clocks, use UTC or an explicit offset, and meet a stated granularity, which is Timestamp Format Validation's whole subject.
  - **AU-12(1) (partial):** the tolerance half of the enhancement, the compilation half sitting with the sibling SIEM Capabilities outcome, the two tracked jointly on the reasoning that an audit trail is time-correlated to within a tolerance only when a tolerance is enforced at the clocks and verified at the platform.
  - **SC-45 (full), SC-45(1) (full):** claimed across the Windows, Linux, and NTP activities together with the drift monitoring that closes the enhancement's compare-and-synchronize loop. These are the framework's first citations of that control and are where SP 800-53 Rev 5 relocated the synchronization obligation Rev 4 carried as AU-8(1) and AU-8(2), which is why the synchronization activities cite the SC-45 family while AU-8 is cited only for the obligation its base still holds.
  - **SC-45(2) (full):** the designated secondary source; where an isolated enclave cannot place its secondary in a different geographic region, that parameter is tailored by the AO to separate power and network paths within the boundary rather than treated as unmet.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every clock in the estate is disciplined against the program's designated authoritative source wherever it runs, with an isolated enclave standing up its own locally disciplined stratum servers because it has no route to an external one.
  - **Cyber-Physical System (OT/ICS):** process equipment is precisely the population whose clocks drift furthest and are corrected least often. Within this outcome the inclusion is grounded in Windows Time Sync and Linux Time Sync, applied to the OS-based hosts that sit inside an OT/ICS network, HMIs, historians, and engineering workstations, which run the same operating systems as the enterprise estate and are disciplined by the same mechanisms; the controllers those hosts supervise cannot be disciplined at all and are handled by recording the observed offset at ingest, which is the sibling Comprehensive Logging capability's OT/Legacy Telemetry Ingestion and Normalization outcome's work, rather than by treating an undisciplined timestamp as correct.
- **Affected Components:**
  - **Virtual Machine/Server, Endpoint/Workstation:** the Windows and Linux hosts and container hosts that Windows Time Sync and Linux Time Sync point at the authoritative source and that Time Drift Monitoring measures an offset for.
  - **Network Infrastructure:** the program's own stratum time servers and the network paths the time protocol traverses, a firewall change blocking that protocol being the ordinary way a host quietly loses synchronization.
  - **Directory/Platform Core Infrastructure:** the domain hierarchy's authoritative root, which holds the forest time role and is the single place the Windows estate's correctness is decided.
  - **Industrial Controller/SCADA:** the OS-based hosts inside an OT/ICS network that are disciplined here, the PLCs and controllers they supervise being reached only through the observed offset recorded at ingest elsewhere.
- **Security Impact:** High

##### DE-3.4.1 Windows Time Sync

- **Description:** Configure the Windows estate to take time from the domain hierarchy's authoritative root, and configure that root to synchronize against the program's designated authoritative source rather than against its own virtualization host.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SC-45 (full) and SC-45(1) (full) mappings. The failure specific to this platform is the virtualized domain controller that holds the forest's time role while quietly taking its own time from the hypervisor's integration service, which produces a hierarchy that is perfectly self-consistent and wrong by whatever the host is wrong by.

  Domain-joined members inherit correctly once the root is right, so the whole of the effort here is at the root and in confirming that no member has been given a manual override.

##### DE-3.4.2 Linux Time Sync

- **Description:** Point the Linux and container-host estate at the program's designated authoritative source through a single managed client, and disable or remove the competing time daemons a distribution ships enabled by default.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SC-45 (full) and SC-45(1) (full) mappings. Two synchronization clients running against different sources on the same host is the characteristic defect here, and it presents as intermittent rather than constant offset, which makes it far harder to attribute than a host that is simply wrong.

  Containers take the host kernel's clock and cannot be synchronized independently, so coverage is counted per host rather than per workload, and a cloud instance defaulting to its provider's link-local time service satisfies this activity only where the program has designated that service authoritative.

##### DE-3.4.3 Custom NTP Servers

- **Description:** Stand up the program's own stratum time servers where an external or provider-operated source cannot be reached or accredited, designate a primary and a secondary on separate power and network paths, and point the estate's clients at both.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-45(2) (full) mapping and part of its SC-45(1) (full) mapping. The isolated enclave is the case this activity exists for, since it has no route to an external time source and needs a locally disciplined reference such as a GPS-backed or oscillator-backed appliance to be authoritative at all.

  Authenticate the time protocol wherever the platform supports it, because unauthenticated synchronization is straightforward to spoof and a shifted clock defeats the audit trail's ordering and certificate validity checking at the same time.

  It is Level 2 rather than Level 1 because a program with a reachable accredited source meets the obligation through that source and needs no server of its own.

##### DE-3.4.4 Timestamp Format Validation

- **Description:** Verify that every source writes timestamps in UTC or with an explicit offset and at the granularity the program requires, and normalize at ingest the sources that do neither.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-8 (full) mapping. Local time written without an offset is the most common defect by a wide margin and the most deceptive, because it is invisible in a single-site test and produces an hour of apparently reordered events at every daylight-saving boundary and between every pair of enclaves in different zones.

  Granularity matters wherever ordering within a second decides which of two events caused the other, which is most of what a lateral-movement reconstruction turns on, and a source recording only whole seconds is worth knowing about before an investigation depends on it.

##### DE-3.4.5 Time Drift Monitoring

- **Description:** Measure each host's clock offset against the authoritative source continuously, alert when a host exceeds the tolerance the program's correlation depends on, and record that tolerance and its basis in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the compare-and-synchronize half of the outcome's SC-45(1) (full) mapping and the whole of its AU-12(1) (partial) mapping, a tolerance being a claim about the audit trail only once something measures against it. The tolerance is derived from what correlation actually needs rather than from what the synchronization protocol can achieve, and the two are rarely the same number.

  Drift returns quietly whenever a host loses its synchronization path, a firewall change blocking the time protocol being the ordinary cause, which is why this is a standing measurement rather than a verification performed once at fielding and treated as settled.

## RS Response

Respond takes the findings that Detect produces and turns them into coordinated actions that contain, investigate, and neutralize threats before they affect mission capability. The domain is organized around three phases: incident preparation, incident detection, analysis, and investigation, and incident containment, recovery, and lessons learned, governed throughout by the incident response plan (IRP). Preparation establishes the standing capability, including team structure and training, security contacts, and automated notification workflows. The middle phase handles live incidents through automated ticket creation and enrichment, incident-scoped log analysis, evidence preservation, impact assessment, and severity-based escalation. The final phase executes containment and eradication through SOAR automation and isolation procedures, while reserving human approval for OT and safety-critical actions where automated response carries operational risk. A systemic lessons learned process closes each cycle, feeding improvements back into preparation so the program's response capability matures over time; the IRP is where the procedures each phase produces are consolidated into one authoritative document.

### RS-1 Incident Preparation

Everything the rest of this domain does at speed rests on decisions made slowly and in advance: who leads, what the procedure says to do on which platform, which channel the page arrives on and who is obliged to answer it, and which clock started running the moment the incident was discovered. Incident Preparation is that standing readiness layer, spanning the platform-specific handling procedures and the tooling they execute through, the response team and the training that makes its members useful on this program's systems rather than on incident response in the abstract, the exercises that test both before an adversary does, the contact records external providers reach the program through, and the internal notification, external reporting, and cross-organization coordination paths a declared incident travels. Every determination made here is consolidated by the domain's final capability into the incident response plan (IRP), which is where the plan-and-policy obligations IR-1 and IR-8 carry are met, so no outcome in this capability restates them.

#### RS-1.1 Incident Response Development

- **Description:** A responder opening a cloud provider's console for the first time during an incident is learning the platform and containing the intrusion at once, and will do neither well, and the same is true of a responder meeting a poisoned or jailbroken model for the first time under pressure. Write the handling procedures for the incident types the program's cloud platforms and AI/ML serving stack actually generate, naming for each the console, API, log, or model-serving action that carries it from triage through containment, eradication, and recovery, and wire the provider's own threat protection service and the Artificial Intelligence domain's kill-switch and rollback mechanisms into those procedures so responders reach every response action from where they already work. What this outcome produces is the executable, platform-specific procedure; the platform-independent handling policy it runs under belongs to the domain's Incident Response Plan (IRP) outcome.
- **NIST Control Mapping:**
  - **IR-4 (partial):** claimed at the base as a second slice of the control, split by dimension from the slice the Protect pillar's Device and Infrastructure domain already holds: that domain's Endpoint Response owns the endpoint-mechanism dimension and records in its own guidance that the process, orchestration, and program-wide incident lifecycle belong to the Operate pillar's Response domain, which is the obligation this outcome takes up at the procedure layer. What the base control requires is an incident handling capability covering preparation, detection and analysis, containment, eradication, and recovery, and a procedure naming the actions each of those phases takes on the platform it will be executed against is the form that capability takes in practice rather than an assertion that one exists. The claim is partial because the live handling, containment, and lessons-learned dimensions sit with this domain's later capabilities.
  - **Declined:** none of the enhancements Endpoint Response holds, IR-4(1), IR-4(4), IR-4(5), and IR-4(12), is reopened here; IR-4(11) is claimed by the sibling Incident Response Team Structure and Training outcome as a distinct enhancement rather than as a second base claim. No SI-4 citation is taken for the integration activity, since enabling and tuning the provider's detection service is the Detection domain's Platform-Native Threat Detection, which holds SI-4 and SI-4(2) for exactly that, and what is added here is the path from a finding that service raises to the procedure that acts on it.
- **Deployment Type:**
  - **Cloud, Hybrid:** the two cloud-console activities are written against a cloud service provider's own incident tooling, whose console actions, API calls, and log locations differ enough between providers that a generic runbook cannot be executed, which is why those activities remain narrower in practice than the outcome as a whole.
  - **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** reached by AI/ML Incident Runbook Development, a fielded model running on-premises, in an air-gapped enclave, or on an edge or embedded device as readily as in a cloud service; the remainder of that estate responds through the mechanisms the Protect pillar's Device and Infrastructure and Network and Environment domains field, under procedures the IRP consolidates rather than through a second set of cloud-shaped runbooks.
- **Affected Components:**
  - **Compute:** stays at the parent level, the cloud runbooks reaching virtual machines, containers, serverless workloads, and the account and control plane around them. No network sub-value is cited, since the network isolation action a host incident would call for belongs to the Incident Containment, Recovery, and Lessons Learned capability's Automated Containment and Isolation Procedures outcome rather than to the procedures written here.
  - **Object/File Storage:** the exposed storage container the cloud runbook set covers, the surfaces cited here being trimmed to the ones the runbooks actually name.
  - **Artifact/Model Registry, Application and Service Account Identity, AI Agent Identity, AI/ML System:** cited on the strength of AI/ML Incident Runbook Development alone, that activity being the one that consults the model registry, acts on the fielded model and its serving stack, and calls for revocation of a model's service identity or an agent's delegated credential.
- **Security Impact:** High

##### RS-1.1.1 Cloud Platform-Native Incident Response Runbook Development

- **Description:** Write a runbook for each incident type the program's cloud platforms actually produce, naming in each the provider console and API actions that triage, contain, collect evidence from, eradicate on, and restore the affected resource, and version every runbook alongside the IRP it executes under.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's IR-4 (partial) mapping, the procedures being what a handling capability is demonstrated through. Scope the set by what the environment produces rather than by an exhaustive taxonomy: a compromised access key, an exposed storage container, an unauthorized compute workload, and a control-plane privilege escalation each earn a runbook, while a catalog covering every conceivable incident ages into a document nobody trusts.

  Each runbook names the account, role, and permission a responder needs to execute it, because finding out mid-incident that the engineer on call cannot perform the containment step is a preparation failure rather than a response one.

##### RS-1.1.2 Cloud-Native Threat Protection Platform Integration

- **Description:** Connect the cloud provider's native threat protection service into the response path by binding its findings and case objects to the program's incident record and enabling the response actions the runbooks invoke, so responders work from one place rather than from each provider's console in turn.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) mapping, supplying the tooling half of the handling capability whose procedural half the runbooks describe. The boundary against the Detection domain's Platform-Native Threat Detection is deliberate and narrow: that outcome turns the provider's detection service on and tunes what it reports, while this one connects what it reports to the procedure that acts on it, which is why no SI-4 claim is reopened.

  It is not tagged Automate, the framework excluding generic integration and configuration work from the discipline regardless of what the connected platform then does on its own, and it is Level 2 because a program whose responders open each provider console directly still satisfies the mandatory handling obligation, only more slowly and with more room for a missed step.

##### RS-1.1.3 AI/ML Incident Runbook Development

- **Description:** Write a runbook for each AI-specific failure mode the program's fielded models can produce, data poisoning, prompt injection exploitation, model theft, adversarial concept drift, and agentic scope violation among them, naming for each the detection source that raises it, the model-specific action it triggers, kill-switch invocation, version rollback, serving-traffic quarantine, or revocation of the model's service identity and API keys, and the point at which the model registry is consulted to identify every deployment the incident's scope reaches.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries a further slice of the outcome's IR-4 (partial) mapping, the same platform-specific-procedure dimension its sibling Cloud Platform-Native Incident Response Runbook Development activity carries, split by platform class rather than by phase: that activity's platform is a cloud provider's console and API, and this activity's platform is the AI/ML serving stack the Artificial Intelligence domain fields.

  A model does not contain the same way a host does: quarantining a compromised host denies an adversary a foothold, while a poisoned or jailbroken model is still answering requests correctly for every caller it has not yet failed, which is why the containment action a runbook here calls for is ordinarily the Artificial Intelligence domain's Rollback/Kill-Switch Mechanism rather than a network isolation action this domain's Automated Containment and Isolation Procedures outcome would invoke for a host. Each runbook names which of the two the failure mode calls for, and a failure mode that calls for neither, an agentic action taken against an external system with irreversible effect, names the compensating action instead, revoking the agent's delegated credential through the Identity domain's AI Agent Identities mechanisms.

  The model registry consultation is what the sibling Automated Context/Asset Enrichment activity performs generically for any asset; naming it here is a reminder that the field it reads for an AI incident is populated by the Artificial Intelligence domain's model inventory rather than by the general asset inventory Endpoint Response and Vulnerability and Patch Management maintain, so an incident against a fine-tuned or self-hosted model resolves to every serving deployment of that version rather than to the one endpoint that happened to raise the alert.

#### RS-1.2 Incident Response Team Structure and Training

- **Description:** An incident worked by two people who each assume the other is leading produces discussion rather than decisions, and a responder taught incident response in the abstract still does not know where this program's logs live or who can approve isolating a production system. Name the response team as a standing structure with roles, decision authorities, on-call coverage, and escalation paths settled before they are needed, and train each role against the program's own systems, runbooks, and reporting deadlines. The structure and its authorities are recorded in the IRP; what this outcome owns is making the determination and building the training on top of it.
- **NIST Control Mapping:**
  - **IR-2 (full):** the framework's first citation of the control, whose obligation is training consistent with assigned roles and responsibilities, delivered within a defined period of assuming a role, repeated on a defined cycle, and refreshed when the system changes; all four dimensions are carried by Develop Team Training.
  - **IR-4(11) (full):** the establishment and maintenance of an integrated incident response team, cited at the enhancement rather than as a second claim on the IR-4 base the sibling Incident Response Development outcome holds, because the enhancement's subject is the team itself rather than the handling of any particular incident.
  - **Declined:** AT-3 is deliberately not claimed even though role-based training is nominally its subject: IR-2 is the purpose-built control for this population, and the Manage pillar's Policy and Awareness capability holds the program's general role-based training obligation through its Role-Based Specialized Training activity, which the training built here feeds rather than duplicates. IR-4(6) and IR-4(7) are likewise not claimed: both enhancements govern the insider threat dimension of incident handling, specific capabilities for such incidents and intra-organizational information-sharing about them, and that dimension splits the same way IR-9(4) splits on the domain's Classified Data Spillage Response outcome, with the personnel, HR, and counterintelligence half sitting with the PSO under JSIG rather than with the technical team structure named here; the correlation and detection work that would feed either enhancement is the Detection domain's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection outcome, whose Insider Threat Indicator Correlation and Investigation activity already states the handoff from its own side, handing a substantiated case to this domain's incident response process while routing any personnel action through the PSO's own process.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the team is named, its authorities settled, and its training written against the program's own systems, runbooks, and reporting deadlines wherever the program operates.
  - **Cyber-Physical System (OT/ICS):** the operations and engineering staff who would act on a control-system incident are part of the team this outcome names and need training written against process equipment rather than against enterprise systems, which is the training gap programs discover during their first OT exercise.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Network Infrastructure, Endpoint/Workstation, Application/API, AI/ML System:** cited at the parent-category level because the team is structured and trained to respond across the whole of each.
  - **Industrial Controller/SCADA:** cited rather than the bare OT/ICS Device category, the control-system training this outcome adds being written against process equipment, the HMIs, and the engineering workstations and historians beside them rather than against the unpatchable legacy IT estate.
- **Security Impact:** High

##### RS-1.2.1 Organize Team Structure

- **Description:** Name the response team's roles, the authority each holds to direct containment, notification, or system shutdown, the on-call coverage that keeps every role reachable outside business hours, and the escalation path between them, and record the result in the IRP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(11) (full) mapping, and the enhancement is what makes it a control obligation rather than the uncited organizational scaffolding it would otherwise be.

  The deployability the enhancement asks for is worth reading literally in a program whose facilities are access-controlled: a responder who cannot be admitted to the facility holding the affected system is not deployable to it within any time period, so coverage is planned per facility and per enclave rather than as one roster.

  Authority is the part most often left implicit and the part an incident tests first, since the decision to isolate a production system or to notify outside the program is made under time pressure by whoever is present, and is defensible afterward only if it was assigned in advance.

  IR-4(14) is not claimed, a standing security operations center being an organizational construct broader than the team named here, and IR-8 is left to the domain's Incident Response Plan (IRP) outcome, which records this structure as one of the plan elements that control enumerates.

##### RS-1.2.2 Develop Team Training

- **Description:** Build and deliver role-specific incident response training against the program's own systems, runbooks, and reporting deadlines, require it of each responder before they take an on-call rotation, and repeat it on the program's defined cycle and whenever the response procedures materially change.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-2 (full) mapping across all four of the control's dimensions, the before-assuming-the-role condition being the one programs most often miss, since a responder added to the rotation between annual cycles otherwise waits up to a year for training the control expects within days.

  Training written against the program's own runbooks, log locations, and reporting deadlines is what separates this from the general awareness curriculum, and it is the reason the material has to be revised whenever the sibling Incident Response Development outcome revises a runbook.

  IR-2(1) is not claimed here, the simulated events it names being delivered through the sibling Incident Response Plan Testing and Exercises outcome under IR-3, and IR-2(2) is not claimed either, an automated training environment being tooling a program of this scale is unlikely to have tailored in; IR-2(3) concerns breach of personally identifiable information and belongs with the Manage pillar's Privacy Compliance capability.

##### RS-1.2.3 AI Incident Escalation Path and Model Owner Accountability

- **Description:** Name the model owner as the accountable role for a model implicated in an incident, extend the response team's escalation path to route an AI-specific incident to the Manage pillar's AI/ML Governance Review Board at the severity threshold the domain's severity model sets, and record the external reporting triggers an AI incident carries beyond the program's standing regulatory obligations.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent citation, elaborating for the AI-specific population the escalation path and decision-authority content the sibling Organize Team Structure activity already names generically under the outcome's IR-4(11) (full) mapping; what it adds is the model owner as a named role the general structure does not itself enumerate and the AI/ML Governance Review Board as the escalation destination that board's own charter, held by the Manage pillar's Governance domain, does not state from the incident-response side.

  Routing to the governance board rather than to the response team's own leadership is the substantive difference from the sibling activity: an AI incident routinely raises a disposition question, whether a model is retired, retrained, or fielded with a narrowed use case, that sits with the body holding that authority rather than with the incident commander, whose authority ends at containment and eradication.

  External reporting triggers specific to an AI incident are recorded here rather than folded into the sibling capability's Regulatory/AO Incident Reporting Workflow and Timelines activity, since the AO's expectations for an AI failure mode are a determination the AI/ML Governance Review Board carries to the AO under JSIG rather than a reporting deadline discovered independently.

#### RS-1.3 Incident Response Plan Testing and Exercises

- **Description:** A procedure nobody has executed is a hypothesis about what the program would do, and the exercise is where that hypothesis meets the people who would have to act on it. Run the response capability through discussion-based tabletops and through functional exercises that drive the actual tooling, bring in the owners of the plans an incident would run alongside so the handoffs between them are rehearsed rather than assumed, and drive every finding to a tracked change in a runbook, a procedure, or the IRP. The measures successive exercises produce are what tell the program whether its response capability is improving or is only being rehearsed.
- **NIST Control Mapping:**
  - **IR-3 (full):** claimed at the base and the framework's first citation of the control, the two exercise activities together testing the effectiveness of the response capability on the program's defined cycle using both discussion-based and functional methods.
  - **IR-3(2) (full):** the coordination of that testing with the organizational elements responsible for related plans, which in this program are the Recovery domain's Contingency Planning capability and the continuity and disaster recovery owners it serves; the enhancement is claimed here rather than there because it obliges the incident response testing to be coordinated, and the contingency side of the same relationship is the CP family's to claim when that capability is populated.
  - **IR-3(3) (full):** the use of qualitative and quantitative exercise data to determine effectiveness, improve the process, and produce reproducible response measures, carried by Exercise Findings and Plan Update Tracking.
  - **Declined:** IR-3(1) is deliberately not claimed: both exercises here are human-led, which is the same basis on which the framework excludes penetration testing and threat hunting from the Automate discipline, and a program that later adds automated response testing would open that enhancement rather than stretch these activities into it.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the tabletop and the functional exercise rehearse the response capability against whatever estate the program actually runs, the seeded scenario being executed in a representative environment of that same class.
  - **Cyber-Physical System (OT/ICS):** a control-system incident is the scenario least like the others and most in need of rehearsal, though the functional exercise reaches it only in a discussion or simulator form, an exception recorded under that activity.
- **Affected Components:**
  - **Security Information and Event Management (SIEM) Platform:** cited rather than the bare Storage/Database category, the real tooling the functional exercise drives being the detection, orchestration, and ticketing stack rather than the program's data stores.
  - **Compute, Identity Platform, Network Infrastructure, Endpoint/Workstation, Application/API:** the estate a seeded scenario is staged against and the surfaces a rehearsed triage, containment, or restoration step reaches.
  - **Industrial Controller/SCADA:** cited rather than the bare OT/ICS Device category, the control-system scenario being rehearsed against process equipment in the simulator or discussion form that activity reserves for it.
- **Security Impact:** High

##### RS-1.3.1 Tabletop Exercise Planning and Facilitation

- **Description:** Assemble scenario packets from the incident types the program's threat model and detection coverage make most likely, facilitate the discussion-based exercise with the responders and decision-makers who would actually be in the room, and capture as a finding every decision the group could not reach.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's IR-3 (full) mapping and is the cheapest test the program has, needing a room and the right people rather than a lab.

  Its value sits almost entirely in the decisions the group cannot make, since a scenario everyone answers confidently has tested recall rather than the procedure, and the questions that stall the room are the ones an incident would have stalled on for real.

  Include the AO's representative, the PSO, and program counsel in at least one scenario per cycle, because the disclosure, reporting, and classification decisions an incident forces are theirs and are not decisions the response team can rehearse on their behalf.

  Draw at least one scenario per cycle from the AI incident taxonomy the Incident Detection, Analysis, and Investigation capability's Automated Severity Scoring and Escalation outcome maintains, and prefer a cross-domain failure, a data poisoning finding that surfaces as concept drift, or a prompt injection that escalates into an agentic scope violation, over a single-cause scenario, since a cross-domain case is what the AI-specific runbooks and the model owner's escalation path have not yet been tested against.

##### RS-1.3.2 Functional Incident Response Exercise Execution

- **Description:** Execute a functional exercise in which responders operate the real tooling against a seeded scenario, and invite the owners of the contingency, disaster recovery, and continuity plans an incident would run alongside so the handoffs between those plans are exercised rather than assumed.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's IR-3 (full) mapping and the whole of its IR-3(2) (full) mapping, the presence of the related-plan owners being what the coordination enhancement actually asks for rather than a courtesy invitation.

  What a functional exercise finds that a tabletop cannot is the mechanical failure: the account whose permissions were revoked in a cleanup, the runbook step that references a console the provider has since redesigned, the paging integration that has been silently failing since a certificate rotated.

  Seed the scenario into a representative environment rather than production, and treat a control-system segment as out of scope for live execution, exercising it in simulator or discussion form instead, on the same basis the domain reserves automated containment of OT for a human-in-the-loop path; that exception is why the outcome's Deployment Type includes Cyber-Physical System (OT/ICS) while this activity's live execution does not reach it.

##### RS-1.3.3 Exercise Findings and Plan Update Tracking

- **Description:** Record each exercise finding as an owned, dated item against the specific runbook, procedure, or IRP section it changes, drive it to closure, and derive from successive exercises the measures that show whether response performance is improving.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-3(3) (full) mapping and part of its IR-3(2) (full) mapping, the enhancement requiring not only that findings be used to improve the process but that the resulting measures be accurate, consistent, and reproducible, which is why measurement is named in the Description rather than left to follow from good intentions.

  A finding with no owner and no date is an observation, and a program that runs an exercise every year without closing the previous year's findings has documented the same defects annually rather than fixed them.

  This is deliberately distinct from the later Systemic Lessons Learned Process, which performs the same loop over real incidents; both feed the IRP, and keeping them separate preserves the difference between a defect the program found on its own schedule and one an adversary found first.

#### RS-1.4 Security Contact Information

- **Description:** When a cloud provider's own abuse or security team observes activity originating in the program's tenant, its notice goes to whatever contact the account record holds, and a default address nobody monitors turns an external warning into an unread message. Populate the security contact fields every platform and external protection provider exposes with a monitored role address and the response team's own identities, and put the whole set on a review cycle so departures and reorganizations do not quietly break the path. This is the inbound counterpart to the notification and reporting outcomes beside it: it governs how someone outside the program reaches the response team rather than how the team reaches anyone.
- **NIST Control Mapping:**
  - **IR-7(2) (full):** the framework's first citation of the control family, the enhancement obliging a direct cooperative relationship with external providers of system protection capability and the identification of the program's own response team members to those providers, which is precisely what a populated and maintained security contact record is. Whether the enhancement sits in the program's tailored set is an AO determination under JSIG, and the work is worth doing either way, since the contact field costs minutes to set and is the only path by which a provider that sees something the program's own detection stack cannot will ever reach it.
  - **Declined:** the IR-7 base is deliberately not claimed: an incident response support resource offering advice and assistance to users of the system is a help-desk function serving the program's own population, not the provider-facing contact record this outcome maintains, and it is left available to the domain's Incident Response Plan (IRP) outcome or to a later capability that fields such a resource.
- **Deployment Type:**
  - **Cloud, Hybrid:** the scope of the configuration activity, whose per-account, per-subscription, and per-tenant contact fields exist only where the program consumes a provider's platform.
  - **On-Premises, Air-Gapped/Isolated:** reached by the review activity alone, which governs contact records held with any external provider of protection capability, including a managed security service provider, a designated cyber defense service provider, and vendor support relationships for on-premises and isolated enclaves. Cyber-Physical System (OT/ICS) is excluded because the control-system vendor relationship is a supply chain notification path, which the sibling Incident Reporting and External Communications outcome holds under IR-6(3).
- **Affected Components:**
  - **Cloud Account/Subscription/Tenant Boundary:** the per-account, per-subscription, and per-tenant fields the configuration activity sets, one of the two surfaces a contact record actually sits on.
  - **Serverless/Platform Service:** the provider-operated threat protection platform holding its own contact record. The relationships the review activity maintains with a managed or government cyber defense service provider and with vendor support for the on-premises and isolated estate are records rather than technical surfaces, which is why that activity widens the outcome's Deployment Type without adding a component of its own.
- **Security Impact:** Moderate

##### RS-1.4.1 Cloud-Native Threat Protection Platform Security Contact Configuration

- **Description:** Set the security and abuse contact fields in every account, subscription, project, and tenant inside the boundary, and in the threat protection platform itself, to a monitored role address and distribution list the response team actually reads rather than to any individual's mailbox.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the identify-the-team-to-the-provider half of the outcome's IR-7(2) (full) mapping. Most platforms hold these fields per account or per subscription rather than inheriting them from an organization root, so a newly created account carries the provider's default until someone changes it, which makes this a per-account check rather than a one-time setting.

  An individual's mailbox is the failure mode worth naming outright, because it works perfectly until the individual changes roles, at which point the provider's notices continue to be delivered successfully and read by nobody.

##### RS-1.4.2 Security Contact Information Review and Update Cadence

- **Description:** Review every security contact record the program maintains with an external provider on a defined cycle and on any change to response team membership, and verify by test message that each address still reaches a person.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the maintain-the-relationship half of the outcome's IR-7(2) (full) mapping, a relationship that is not maintained by having been established once.

  The verification by test message is the part that finds the failure, since a contact record can be syntactically valid, present in every account, and routed to a distribution list whose last member left the program.

  Its scope is wider than its sibling's and reaches every external protection provider the program deals with, including managed and government cyber defense service providers and vendor support paths for on-premises and isolated enclaves, which is why the outcome's Deployment Type is broader than the cloud-only configuration activity beside it.

#### RS-1.5 Automated Notification Workflows

- **Description:** A detection that lands in a queue nobody is watching at two in the morning has not reached anyone, and the interval between an alert being raised and the first responder reading it is the part of response time a program buys down most cheaply. Configure the paths that carry a declared incident to the response team and its stakeholders on the channels each role is genuinely reachable through, and integrate the monitoring and event-streaming platforms so that an incident record raises the notification itself rather than waiting for a person to relay it. The same paths serve as the intake route by which personnel report a suspected incident to the response team within the period the program requires.
- **NIST Control Mapping:**
  - **IR-6 (partial):** claimed at the base for its first clause alone, the requirement that personnel report suspected incidents to the response capability within a defined period, which the intake path this outcome fields is what makes possible; the second clause, reporting incident information to designated authorities, is the sibling Incident Reporting and External Communications outcome's partial claim, and the two are tracked jointly to demonstrate IR-6 in full. The period itself is an AO-facing determination recorded in the IRP rather than a channel setting chosen here.
  - **IR-6(1) (full):** the framework's first citation of the enhancement, whose obligation is that incidents be reported through automated mechanisms rather than by a person carrying word of what they saw; the paths fielded here carry both the internal notification and the transmission of the external reports the sibling Incident Reporting and External Communications outcome authors, so the enhancement is claimed once here rather than divided between them.
  - **Declined:** no SI-4(12) claim is opened, the automated alert a detection raises to organizational personnel being held by the Detection domain's SIEM Capabilities and by the Artificial Intelligence domain's Production Abuse Monitoring at their own scopes; what is added here is the routing of a declared incident to the people who must act on it rather than a second alerting engine.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a declared incident has to reach the responder on call wherever the program operates, an isolated enclave differing only in that its out-of-band alternate cannot be a commercial paging service reached over the internet.
  - **Cyber-Physical System (OT/ICS):** a control-system incident notifies the control room and the operations organization over paths that are frequently not the enterprise ones, a routing decision to make deliberately rather than a channel class to leave out.
- **Affected Components:**
  - **Serverless/Platform Service:** the notification and paging service itself, which is what both activities configure or bind to.
  - **Security Information and Event Management (SIEM) Platform, Message Queue/Event Stream:** cited on the strength of Monitoring Platform and Event Streaming Integration alone, those being the sources bound to the notification service.
  - **Third-Party Runtime Service Dependency:** the commercial paging provider the channel configuration activity reaches where an enclave has a route to one. No identity sub-value is cited: the roles and rotations a channel binds to are the team structure the sibling Organize Team Structure activity defines rather than an identity-platform surface this outcome configures.
- **Security Impact:** High

##### RS-1.5.1 Incident Notification Channel Configuration

- **Description:** Configure the channels each responder role and stakeholder is reachable on, including mail, chat, SMS, and paging, bind each channel to the on-call rotation and escalation tier it serves, and set the acknowledgment and re-escalation behavior that applies when a notification goes unanswered.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the whole of the outcome's IR-6 (partial) mapping and part of its IR-6(1) (full) mapping, the intake and delivery paths being what a reporting obligation is exercised through. A channel with no acknowledgment and no re-escalation behavior sends a notification rather than a page, and the difference is invisible during business hours and decisive outside them.

  Bind each path to a role and a rotation rather than to named individuals, so that the structure the sibling Organize Team Structure activity defines is what the notification follows and a personnel change does not require reconfiguring channels.

  It is not tagged Automate, the discipline reaching the integration that fires a notification without a person rather than the channel definitions that notification travels over.

##### RS-1.5.2 Monitoring Platform and Event Streaming Integration

- **Description:** Integrate the monitoring, SIEM, and event-streaming platforms with the notification service so that an incident record crossing the program's declaration threshold raises the page on its own, and carry the incident identifier through the message so the responder arrives at the record rather than at a description of it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's IR-6(1) (full) mapping and is the capability's designated Automate instance, resolving the discipline tag the outcome previously carried in its heading; it qualifies on the framework's substance-based test because it removes the human relay between a raised incident and a paged responder, which is the step that fails at exactly the hours it matters most.

  The threshold deciding which records page is not chosen here, being the severity scoring the domain's Incident Detection, Analysis, and Investigation capability owns, and this activity delivers whatever that threshold declares.

  A notification path that depends on the same platform an incident may have degraded is not a notification path, so an out-of-band alternate is part of the build rather than an enhancement to it, and this matters most in an isolated enclave where the alternate cannot be a commercial paging service reached over the internet.

#### RS-1.6 Incident Reporting and External Communications

- **Description:** Reporting obligations run on clocks that start at discovery rather than at containment, and a program that works the technical problem first and reads its obligations afterward has usually already missed one. Establish the workflow carrying incident information to the AO, to the government reporting authorities, and to the mission stakeholders each obligation names, with the triggering criteria and the deadline attached to every destination, and define the procedures governing what is disclosed to affected parties, service providers, and organizations in the program's supply chain. Beyond that one-way reporting, coordinate active handling work with an implicated vendor and exchange incident-specific technical context with a designated cyber defense service provider or other external correlation partner while the incident is still open, and settle here, rather than during the incident, who signs a report and who may speak for the program.
- **NIST Control Mapping:**
  - **IR-6 (partial):** claimed for the control's second clause, the reporting of incident information to designated authorities, and the counterpart to the first-clause claim the sibling Automated Notification Workflows outcome holds; the two are tracked jointly to demonstrate IR-6 in full, and the split is by audience and obligation rather than by mechanism, since the external reports authored here are transmitted over the channels that outcome fields. Under JSIG the AO is the first of the authorities this outcome reports to, and its expectations are set during authorization rather than derived from a published regulation, which makes the enumeration a program-specific determination rather than a checklist any two programs would share.
  - **IR-6(3) (full):** the provision of incident information to the provider of the affected product or service and to the other organizations involved in the supply chain, which is a notification direction nothing else in this domain covers.
  - **IR-4(10) (full):** carried by the Vendor and Supply Chain Incident-Handling Coordination activity below, which coordinates the handling activities themselves, joint investigation scoping, eradication and patch timelines, and the exchange of technical findings, with an implicated vendor or supply chain organization; this is distinct from the IR-6(3) claim above, which is one-way disclosure of incident information rather than joint work on the incident.
  - **IR-4(8) (full):** carried by the Cross-Organization Correlation and Incident Information Sharing activity below, which coordinates incident information sharing with a designated cyber defense service provider, an ISAC, or another external correlation partner to achieve a cross-organization perspective during an active incident, building on the contact relationship this capability's own Security Contact Information outcome establishes under IR-7(2) rather than duplicating it.
  - **Declined:** IR-6(2) is not claimed, a vulnerability surfaced by an incident being dispositioned through the Protect pillar's Device and Infrastructure domain's Vulnerability and Patch Management. IR-9 is reserved for the domain's Classified Data Spillage Response outcome, which carries the reporting path specific to a spill, and IR-4(15) is not claimed, public relations and reputation repair being a corporate communications function rather than a reporting obligation of a classified program.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the reporting, disclosure, and coordination workflows are platform-independent, a deadline measured from discovery and a vendor or correlation-partner exchange running the same way regardless of where the affected system sits.
  - **Cyber-Physical System (OT/ICS):** included on the strength of the control-system vendor and supply chain notification path this outcome holds under IR-6(3), which the sibling Security Contact Information outcome defers here rather than carrying itself.
- **Affected Components:**
  - **Self-Hosted Third-Party Application (COTS), Third-Party Dependency (Embedded Library/Package), Third-Party Runtime Service Dependency:** the vendor and supply chain surfaces the disclosure and coordination activities reach, respectively the vendor-supplied product the program operates, the dependency embedded in its own build, and the external service a fielded application calls.
  - **Industrial Controller/SCADA:** the control-system vendor relationship the sibling Security Contact Information outcome defers here under IR-6(3). The two reporting and notification activities are platform-independent workflows and add no component of their own, which is why no general compute, storage, or identity category is cited.
- **Security Impact:** High

##### RS-1.6.1 Regulatory/AO Incident Reporting Workflow and Timelines

- **Description:** Enumerate every reporting obligation the program carries to its AO, its government reporting authorities, and its contracting customer, attach to each the triggering criteria and the deadline measured from discovery, and record the workflow, the approving authority, and the report template for each in the IRP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-6 (partial) mapping. Deadlines are recorded as measured from discovery because that is how they are written, and a program that measures its own performance from containment will report late while believing it reported on time.

  Name the approving authority for each report alongside the deadline, since a report that is technically complete and waiting on a signature is not a report that was filed, and an approval chain nobody identified in advance is the ordinary reason a deadline is missed.

  Reporting obligations change with the program's authorization and its contract, so this enumeration is revisited on the AO's cycle rather than treated as settled once written.

##### RS-1.6.2 External Stakeholder and Authority Notification Procedures

- **Description:** Define who notifies affected mission partners, product and service providers, and organizations in the program's supply chain, what may be disclosed to each at what classification, and who is authorized to speak for the program, and record the procedures in the IRP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-6(3) (full) mapping, the supply chain notification the enhancement describes being one of the disclosure paths defined here.

  What may be told to an uncleared vendor about an incident on a classified system is a classification determination before it is a communications one, and it is made with the PSO and program counsel rather than by the response team under time pressure, which is the reason the procedure exists in advance at all.

  The agreements that create these notification paths are the Manage pillar's Third-Party and Supply Chain Governance capability's Contract Security Requirements, which this procedure executes against rather than negotiates.

  It is Level 2 because the mandatory reporting obligation is met by the sibling activity's authority-facing workflow, while the stakeholder and supply chain disclosure procedures strengthen the program's posture and its standing with the partners an incident touches.

##### RS-1.6.3 Vendor and Supply Chain Incident-Handling Coordination

- **Description:** Coordinate active incident-handling activities, including joint investigation scoping, eradication and patch timelines, and the exchange of technical findings, with the implicated vendor or supply-chain organization whose product or service was the entry vector or is otherwise involved in the incident.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(10) (full) mapping, the enhancement's obligation being a mechanism to coordinate incident handling activities themselves with the affected product or service's provider and other supply chain organizations, not merely to notify them.

  It is the coordination counterpart to the sibling External Stakeholder and Authority Notification Procedures activity's IR-6(3) claim: that activity discloses that an incident occurred and what a partner needs to know, one-way and after the fact, while this one works the incident jointly with the vendor, scoping a shared investigation, agreeing an eradication or patch timeline, and exchanging the technical indicators each side holds.

  What is coordinated here feeds directly into the eradication phase the Incident Containment, Recovery, and Lessons Learned capability's Eradication and Threat Removal outcome executes, particularly its Exploited-Vulnerability Closure Verification activity where the fix originates with the vendor rather than the program; this outcome owns the relationship and the exchange, that outcome owns the technical remediation the exchange makes possible.

##### RS-1.6.4 Cross-Organization Correlation and Incident Information Sharing

- **Description:** Establish the criteria, classification handling rules, and channel by which the response team shares and receives incident-specific technical context, including indicators, scope, and technique observations, with the designated cyber defense service provider, an ISAC, or another external correlation partner while an incident is active, and record the procedure in the IRP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(8) (full) mapping, the enhancement's obligation being coordination of incident information sharing with external organizations to achieve a cross-organization perspective on incident awareness, distinct from the AO and regulatory reporting the outcome's other activities cover.

  It builds on the contact relationship the Incident Preparation capability's Security Contact Information outcome already establishes with the CDSP under IR-7(2): that outcome maintains the channel by which a provider reaches the program, while this one defines the substance and the classification boundary of what travels over it once an incident is underway, confirming whether the activity observed is part of a broader campaign a peer organization is also seeing rather than an isolated event.

  What may be shared with an uncleared or non-program correlation partner is a classification determination made with the PSO, the same discipline the sibling External Stakeholder and Authority Notification Procedures activity applies to supply chain disclosure, and the two procedures are natural candidates to author together even though they serve different partners.

### RS-2 Incident Detection, Analysis, and Investigation

A response becomes tractable at the moment an incident stops being a scatter of alerts and becomes one record with a name, a scope, an owner, and a clock. This capability covers the live analytical phase between that declaration and the first containment action: raising and enriching the incident record, working the program's logs against it until the scope is genuinely known rather than assumed, preserving what a later investigation or proceeding will need in a form that survives handling, weighing the affected assets against what the mission actually depends on, and scoring the result into the severity that decides who is woken and how quickly. The readiness the preceding Incident Preparation capability built is consumed here rather than rebuilt, its runbooks, team structure, notification channels, and reporting deadlines all being inputs to the work below. Nothing in this capability takes a containment or eradication action, those belonging to the Incident Containment, Recovery, and Lessons Learned capability that follows, and nothing here re-fields the search and correlation machinery the Detection domain's SIEM Platform capability already owns, this capability being that platform's consumer during an incident rather than a second instance of it.

#### RS-2.1 Automated Incident Creation and Enrichment

- **Description:** An incident record typed by hand is late, thin, and missing the timestamp that mattered, and the analyst who typed it spent the opening half hour of the response doing data entry. Raise the record automatically from the correlated alert that warrants it, attach the asset, ownership, and history context a responder would otherwise assemble by hand, and bind the security platforms to the ticketing system of record so that one incident exists once rather than three times under three identifiers. Carrying that record through every state change to closure is the tracking obligation this outcome puts on an automated footing.
- **NIST Control Mapping:**
  - **IR-5 (full):** the framework's first citation of the control, whose obligation is to track and document incidents; the record raised here, carried from creation through every state change to closure, is the artifact that obligation is met through rather than an assertion that tracking happens. It lands in this outcome by prior reservation recorded in two places: the Protect pillar's Artificial Intelligence domain's Production Abuse Monitoring, whose guidance states that IR-4, IR-5, and IR-6 belong to the Operate pillar's Response domain, and the Detection domain's Network/OT Intrusion and Anomaly Detection outcome, which declines IR-4 and IR-5 for its triage activity on the same ground.
  - **IR-5(1) (full):** likewise a first citation, the enhancement asking that incidents be tracked and incident information collected and analyzed through automated mechanisms, which is what the ticket-creation and enrichment automation performs end to end.
  - **Declined:** no IR-4 claim is opened here, the handling capability itself being divided among this capability's other outcomes and Incident Preparation's, and no SI-4(12) claim is taken, the automated alert that precedes the record belonging to the Detection domain's SIEM Capabilities outcome.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** an incident is declared wherever the program operates, and the record is raised on the same footing in each.
  - **Cyber-Physical System (OT/ICS):** a control-system incident is recorded in the same system as an enterprise incident so the program keeps one incident history rather than two that never reconcile.
  - **Air-Gapped/Isolated:** the record is raised in whatever tracking system exists inside the boundary rather than in the enterprise one.
- **Affected Components:**
  - **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** the two platforms the record itself lives on, the detection platform that raises it and the IT service management system it is reconciled against. The enrichment activity attaches the owner, criticality, classification, and prior incident history of whatever asset the record names, but it reads those fields from the inventories the Protect pillar maintains rather than reaching the assets themselves, so the estate an incident occurred on is cited by the outcomes that act on it rather than here.
- **Security Impact:** High

##### RS-2.1.1 Automated Incident Ticket Creation from Correlated Detection Alerts

- **Description:** Configure the detection platform to open an incident record on its own whenever a correlated alert meets the program's declaration criteria, populating it with the alert, its constituent events, the entities involved, and the discovery timestamp that starts the reporting clocks.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the creation half of the outcome's IR-5 (full) and IR-5(1) (full) mappings and is tagged Automate on the framework's substance-based test, replacing the manual transcription step between a detection and a tracked incident.

  The discovery timestamp is the field worth naming explicitly, because every external reporting deadline the sibling Incident Reporting and External Communications outcome enumerated is measured from it, and a timestamp reconstructed afterward from an analyst's recollection will be wrong in the program's favor.

  Not every alert warrants a record, so the declaration criteria are set deliberately rather than by pointing every rule at the ticket queue, an over-inclusive trigger producing a backlog that trains the response team to close records without reading them.

  For an OT-sourced correlated alert specifically, the declaration criteria include confirmation from the Detection domain's Anomaly Alert Triage and Escalation Workflow that the named network or control engineer has adjudicated the anomaly, rather than firing on the correlated alert alone; this keeps automatic ticket creation consistent with the framework's treatment of OT detections elsewhere as requiring human adjudication before they leave the Detection domain, the same reservation that outcome's own guidance states for containment and that the Detection domain's Response Action Automation states for automated response actions on OT and safety-critical systems. A correlated alert with no OT-sourced constituent event is unaffected and opens the record on the criteria alone.

##### RS-2.1.2 Automated Context/Asset Enrichment

- **Description:** Enrich each newly raised record automatically with the affected asset's owner, its criticality rating, its classification and enclave, and the incidents previously raised against it, drawing every field from the authoritative inventory rather than from whoever is on call.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the collection and analysis half of the outcome's IR-5(1) (full) mapping, the enhancement's concern being the information gathered around an incident rather than the bare fact of its existence.

  Enrichment inherits the quality of its sources, so an asset absent from the Protect pillar's Device and Infrastructure domain's inventory arrives with an empty owner field and a responder who has to go and ask, which is the ordinary reason enrichment is judged unreliable when the inventory is the actual defect.

  Prior incident history is the field that earns its place least obviously and pays back most, since it is what turns a series of individually unremarkable tickets against one host into a pattern somebody looks at. The criticality field it reads is produced by the sibling Asset Criticality and Business Impact Assessment outcome and is not defined here.

##### RS-2.1.3 XDR/SIEM-to-ITSM Integration for Incident Record Creation

- **Description:** Integrate the XDR and SIEM platforms with the program's IT service management system so an incident exists under one identifier across all of them, and keep state, ownership, and closure synchronized in both directions rather than in one.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's IR-5 (full) mapping, a tracking obligation being met by one authoritative record rather than by several partial ones that disagree.

  A one-way integration is the common build and the common failure: the security platform creates the ticket, the analyst then works the incident in the security platform, and the service management record stays open at its initial severity forever, which is the state an assessor finds.

  It is deliberately not tagged Automate, the framework excluding generic integration and configuration work from the discipline regardless of what the connected systems then do. Where an enclave has no route to the enterprise service management system, the record of authority is that enclave's own tracker and reconciliation is a documented manual step rather than an assumed sync.

#### RS-2.2 Incident-Scoped Log Analysis and Investigation

- **Description:** Knowing that a host was compromised is not knowing what the adversary did next, and the difference usually sits in records the program already holds but has not yet asked the right question of. Work the declared incident against the centralized log estate to establish what happened, in what order, and how far it reached, using the search and correlation platform the Detection domain already fields rather than a second one stood up for investigations. Where the default logging level cannot answer the question, raise it on the affected components for the duration of the incident and return it afterward.
- **NIST Control Mapping:**
  - **IR-4 (partial):** a third slice of the base control, split by phase from the two already held: the Protect pillar's Device and Infrastructure domain's Endpoint Response owns the endpoint-mechanism dimension, and this domain's Incident Response Development owns the platform-specific procedure dimension and records in its own guidance that the live handling dimensions belong to this capability and the one after it. What this outcome takes up is the base control's detection and analysis phase performed against an incident already declared, which is the analytical work a procedure directs rather than the procedure itself, and the claim remains partial because containment, eradication, and recovery sit with the sibling Incident Containment, Recovery, and Lessons Learned capability while the control's comparable-and-predictable clause sits with this capability's own Automated Severity Scoring and Escalation.
  - **AU-12(3) (full):** the framework's first citation of the enhancement, whose obligation is that authorized personnel be able to change what is logged on defined components, on selectable event criteria, within a defined time threshold; an investigation needing detail the default level does not produce is the operative case for that capability, and the time threshold is what makes it useful, since a logging change that waits three days for a change board has not helped the incident that asked for it.
  - **Declined:** AU-7 and AU-7(1) are deliberately not reopened, the search, sort, filter, and report generation this outcome's investigation runs on being held full by the Detection domain's SIEM Platform capability's SIEM Capabilities outcome, and what is added here is the incident-scoped use of that platform rather than a second claim on the mechanism. AU-6 is likewise untouched, its two partial slices covering the routine review of audit records and the engine that performs it, neither of which is the same act as querying the scope of a known incident.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an incident is worked against whatever centralized log estate the program holds, and an isolated enclave conducts its investigation against the instance inside its own boundary.
  - **Cyber-Physical System (OT/ICS):** process-segment telemetry is part of an incident's scope wherever the incident reached it, though the logging-level change reaches control-system devices only where the vendor supports it, an exception recorded under that activity.
- **Affected Components:**
  - **Security Information and Event Management (SIEM) Platform:** cited rather than the bare Storage/Database category, the query, correlation, and workbench activities working the log platform itself rather than the program's data stores.
  - **Compute, Identity Platform, Network Infrastructure, Endpoint/Workstation, Application/API:** the components Investigative Log Query and Collection raises the logging level on under AU-12(3).
  - **Industrial Controller/SCADA:** cited for that same activity's control-system reach, which extends only as far as the vendor's engineering path supports and does not include the unpatchable legacy estate, whose log translation is the Detection domain's.
- **Security Impact:** High

##### RS-2.2.1 Alert-to-Incident Correlation and Deduplication

- **Description:** Set the rules by which related alerts collapse into a single incident, naming the entity, time window, and detection-signature dimensions they are grouped along, and merge an alert that a second platform raised for the same activity into the existing record instead of opening another one.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's IR-4 (partial) mapping, an adversary campaign fragmented across forty tickets having been detected without ever being understood.

  The boundary against the Detection domain's SIEM Capabilities and its Detection/Correlation Rule Configuration activity is one level of aggregation: that activity correlates raw events into an alert, while this one correlates alerts into an incident, and a program that builds only the first ends up with an incident queue whose length reflects its detection coverage rather than its adversary.

  Grouping too aggressively is the opposite failure and the harder one to notice, because two genuinely separate intrusions merged under one record get one scope, one severity, and one closure. It is not tagged Automate, the framework excluding generic rule definition and configuration work from the discipline.

##### RS-2.2.2 Investigative Log Query and Collection

- **Description:** Query the centralized log platform for the entities, time windows, and record classes the incident's scope demands, preserve both the result sets and the queries that produced them with the incident record, and raise the logging level on affected components where the default cannot answer the question.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the whole of the outcome's AU-12(3) (full) mapping and part of its IR-4 (partial) mapping. Preserving the query alongside its result is the step most often skipped and the one that decides whether a finding can be reproduced six months later by someone who was not there, a result set with no query behind it being an assertion.

  The raised logging level is returned when the incident closes rather than left in place, both because the ingestion tier is billed on volume and because a permanently verbose source quietly rewrites the retention arithmetic the Detection domain's Log Retention Strategy outcome was sized against.

  On control-system devices the logging level is frequently not adjustable at all, and where it is, the change is made through the vendor's engineering path with operations concurrence rather than by a responder, which is the exception behind the outcome's inclusion of Cyber-Physical System (OT/ICS).

##### RS-2.2.3 SIEM-Based Investigation Workbench Usage

- **Description:** Establish the working surface responders investigate from, supplying saved query sets for the incident types the program actually sees, event timelines assembled across sources onto one clock, and entity relationship views showing what a compromised account or host reached.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) mapping and depends entirely on the time synchronization the Detection domain's Time Synchronization outcome enforces, since a timeline assembled from sources whose clocks disagree by more than the interval between the adversary's steps will order those steps wrongly and read as a different intrusion.

  Saved query sets are what let a responder who is not the program's strongest analyst work a common incident type competently at three in the morning, which is when most of them are worked.

  It is deliberately not tagged Visualize despite the timeline and graph views: the discipline covers dashboards and reports that surface status, health, or posture in consumable form, while a workbench is an analytic working surface, and this capability's Visualize instance is the Incident Response Metrics Dashboard.

#### RS-2.3 Evidence Preservation and Forensic Capabilities

- **Description:** A finding an analyst is confident in but cannot show the derivation of has limited value at an inquiry and none at a proceeding, and the artifacts that would have shown it are usually the first casualties of the eradication step. Capture the volatile and non-volatile evidence an incident calls for before the systems holding it are remediated, hold it where nobody including the administrator of the store can alter it, field the tools that examine collected images and artifacts offline, and maintain the custody record and retention obligations that keep any of it usable later.
- **NIST Control Mapping:**
  - **IR-4(12) (partial):** a second slice of the enhancement, disjoint by setting from the slice the Protect pillar's Device and Infrastructure domain's Endpoint Response holds through its Live Response activity, which owns the interactive remote-shell session examining malicious code and residual artifacts on the live device and states in its own guidance that the forensic-process and chain-of-custody territory belongs to this domain. What is claimed here is the other half of that enhancement's subject: the offline examination of images, memory captures, and artifacts after they have been taken off the system, performed on a workstation the adversary never touched and against a copy that can be examined again, which the live session neither provides nor attempts.
  - **AU-10 (partial):** a second slice at the base, disjoint by subject from the one already held, the Identity domain's AI Agent Identities outcome, which claims the base for binding an agent's action to the principal that invoked it; the actions this slice makes irrefutable instead are the collection, access, transfer, and release of an evidence item, so that nobody who handled it can afterward deny having done so. It is cited at the base because AU-10's enhancements bind producer and reviewer identities in an information review and release context rather than an evidence custody one, and none of them describes this scope more precisely than the base already does. The Artificial Intelligence domain's Dataset Lineage and Version Control outcome is a different subject under the same control family rather than a third base-level co-claimant: it cites only AU-10(1) and AU-10(2), the enhancements binding a producing pipeline run's identity to a dataset snapshot and validating that binding, and its own guidance already records that split from the Identity domain's base claim, so it never shared the base citation to begin with.
  - **Declined:** AU-9, AU-9(2), and AU-11 are deliberately not reopened even though the evidence store is immutable and retained, those being held by the Detection domain's Audit Log Integrity Protection and Log Retention Strategy outcomes over the program's audit record estate, while an evidence repository is a separate store holding disk images, memory captures, and collected artifacts on a legal-hold clock rather than an audit-retention one. SI-12 is not claimed either, its slices sitting with the Protect pillar's Data domain and consolidating into that domain's Data Management Plan (DMP).
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** evidence is captured, held, and examined wherever the incident occurred, an isolated enclave running its own repository and analysis environment inside the boundary because neither the captures nor the toolchain can leave it.
  - **Cyber-Physical System (OT/ICS):** a control-system incident leaves evidence in controller memory, engineering workstation projects, and historian records, though collection from a running process device is a human-led and operations-coordinated act rather than an automated one, an exception recorded under the collection activity.
- **Affected Components:**
  - **Compute, Endpoint/Workstation:** what the collection activity images, together with the platform-side audit and configuration state it exports, which comes from the cloud account and control plane already inside Compute rather than from a network device or the identity platform, which is why no network, identity, or application sub-value is cited.
  - **Backup/Archive Repository:** the retention-locked repository each capture is written to.
  - **Industrial Controller/SCADA:** the controller memory, engineering workstation projects, and historian records a control-system incident leaves behind, that sub-value resting on the collection activity's OT path alone.
- **Security Impact:** High

##### RS-2.3.1 Evidence Collection Automation

- **Description:** Automate the capture of volatile and non-volatile evidence at incident declaration, covering memory, running process and network state, disk images, and the platform-side audit and configuration state of the affected resources, and write each capture into the evidence store with its hash before any remediation step executes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is tagged Automate because it replaces a manual collection sequence that has to run correctly under time pressure, in volatility order, before a containment action the same responders are being pressed to take.

  The window it protects is narrow and closes at that containment action: isolating a host preserves the disk and frequently loses the memory, and a program that discovers the ordering problem during its first real intrusion has already lost the evidence.

  On endpoints the on-device mechanism is the Protect pillar's Device and Infrastructure domain's Live Response session, which anticipates this use by name; in cloud environments the equivalent is a volume snapshot plus an API export of the control-plane and configuration state rather than a disk image, and on a running control-system device collection is manual, vendor-supported, and taken only with operations concurrence, which is the OT exception the outcome records.

##### RS-2.3.2 Forensic Analysis Tools Integration

- **Description:** Field and integrate the forensic toolchain that examines collected images, memory captures, and artifacts offline, and bind its findings back to the incident record so the analysis and the incident it belongs to do not live in separate systems.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(12) (partial) mapping, the enhancement's analysis of malicious code and residual artifacts being performed here against a working copy rather than against the original or against a production host.

  The examination environment is isolated by construction, since detonating recovered malware to learn what it does is a legitimate forensic step and a catastrophic one to perform on a network the adversary can still reach.

  In a classified program the analysis environment has to sit inside the boundary at the classification of the highest evidence it may hold, which is the driver behind the one-time cost rating, because a commercial forensic lab service is not an option and the toolchain has to be procured, accredited, and staffed inside the enclave.

  It is not tagged Automate, the integration being generic and the examination itself analyst-led, the same exclusion the framework applies to threat hunting and penetration testing.

##### RS-2.3.3 Immutable Evidence Storage

- **Description:** Stand up the evidence repository under a retention lock that prevents modification and deletion for the duration of the hold, restrict access to named responders under separation from the administrators of the systems the evidence came from, and record a cryptographic hash at ingest that every later verification is checked against.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity supports the outcome's AU-10 (partial) mapping by making the custody record and the items it covers tamper-evident, a custody entry being deniable if the store it lives in can be edited by the party with the motive.

  The separation requirement is the substantive one and the one most often collapsed for convenience: evidence collected from a system must not be deletable by that system's administrator, who is among the populations an insider investigation would examine.

  Hash at ingest rather than at first examination, since a hash computed after the item has sat in a mutable staging location attests to nothing that happened before it.

  This store is deliberately not the centralized audit log repository the Detection domain's Audit Log Integrity Protection outcome hardens, and in a classified program it is accredited at the classification of the highest evidence it may hold, which ordinarily rules out the enterprise object storage tier.

##### RS-2.3.4 Compliance and Legal Requirements

- **Description:** Determine with program counsel, the PSO, and the AO how long each class of evidence must be held, what triggers a legal hold and who may release one, and what the custody record must capture, and maintain that record so every collection, access, transfer, and release of an item is bound to the identity that performed it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-10 (partial) mapping, the custody record being the mechanism that makes evidence handling non-repudiable rather than merely logged, which is why the binding to an authenticated identity is stated in the Description as a requirement rather than left to the store's default access log.

  Set the default retention on the evidence repository from the longest obligation the program carries, because a hold placed after a retention policy already expired the item is not a hold and the determination is normally made weeks after the incident closed.

  Evidence taken from a classified system carries its classification with it into the store and out to any recipient, so release is a classification determination made with the PSO before it is a records one, on the same basis the sibling capability's External Stakeholder and Authority Notification Procedures activity records. The determinations reached here are consolidated into the IRP rather than kept only in this outcome.

#### RS-2.4 Asset Criticality and Business Impact Assessment

- **Description:** Identical malware on two hosts describes one incident where the host runs a development sandbox and quite another where it runs the mission's primary processing chain, and a response that treats the two alike will spend its scarcest hours in the wrong place. Establish what the program's systems, services, and data actually support, rate each accordingly, and carry that rating into the incident record so prioritization follows mission consequence rather than alert volume. Maintain the rating as a property of the asset inventory rather than assigning it during the incident, a criticality judgment made under time pressure by whoever is on call being the one least likely to be right.
- **NIST Control Mapping:**
  - **RA-9 (partial):** a slice disjoint by subject from the one the Protect pillar's Artificial Intelligence domain already holds, where Robustness Requirements Definition and Robustness Threshold Validation Against Acceptance Criteria carry the writing and verifying halves of a single ML-scoped claim, namely how much the mission depends on a given model's output being correct. What is claimed here is the general criticality analysis across the program's systems, services, and data, performed to prioritize incident response rather than to set a model's robustness bar, and it is cited at the base because RA-9 has no enhancements in SP 800-53 Rev 5.
  - **Declined:** CP-2 and CP-2(8) are deliberately not claimed even though identifying critical assets is nominally that enhancement's subject, the Recovery domain's Contingency Planning capability owning the contingency plan (CP) and the availability-driven business impact analysis behind it; the two determinations should be drawn from one shared asset register rather than two, a dependency stated here so the program does not rate the same asset twice on two scales that disagree. RA-2 is not claimed either, categorizing the system and its information types at the impact level being the Manage pillar's Security Categorization, whose determination bounds this rating rather than being replaced by it.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** criticality is a property of the asset inventory rather than of the environment an asset sits in, so every system, service, and data store the program fields is rated against the same scheme wherever it runs.
  - **Cyber-Physical System (OT/ICS):** process-segment assets are rated against that same scheme so a control-system incident is prioritized on mission consequence alongside enterprise incidents rather than against a register of its own.
- **Affected Components:**
  - **Compute, Storage/Database, Application/API:** the systems, services, and data stores the criticality scheme rates directly, each carrying a tier and a named accountable owner in the inventory.
  - **Identity Platform, Network Infrastructure:** rated on the same scheme despite supporting the mission derivatively rather than directly, which is the class the Business Impact Classifications activity names as the most consistently under-rated.
  - **OT/ICS Device:** process-segment devices carry a criticality rating for the same reason the outcome spans the OT deployment type, a control-system asset's mission consequence being what decides where a response spends its scarcest hours.
- **Security Impact:** Moderate rather than High, because the rating enables correct prioritization without detecting, preventing, or containing anything itself, its absence producing a response that is slow in the wrong place rather than one that never happens.

##### RS-2.4.1 Business Impact Classifications

- **Description:** Rate every system, service, and data store in the inventory against a tiered criticality scheme that states for each tier the mission consequence it represents and the response commitment it carries, name an owner accountable for each rating, and record the scheme in the IRP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) mapping. Keep the scheme to three or four tiers with a stated expectation of how few assets belong in the top one, since a rating exercise in which every system owner declares their own system most critical has produced a flat list under a tiered name.

  The assets most consistently under-rated are the ones whose criticality is derivative rather than intrinsic, the identity platform, DNS, PKI, and the log pipeline itself doing nothing for the mission directly while everything the mission runs on stops without them.

  Ratings drift as the program changes, which is why the review is annual and keyed to the asset inventory rather than performed once at fielding, and it is coordinated with the Recovery domain's contingency planning owner so both efforts read the same register.

##### RS-2.4.2 Business Impact Scoring Integration into Incident Prioritization

- **Description:** Expose the criticality rating as a field the incident platform reads from the asset inventory automatically, and make it an input the severity calculation consumes rather than a note in the record's body a responder is expected to notice.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the join between the rating its sibling produces, the enrichment that attaches it under Automated Context/Asset Enrichment, and the model that weighs it under Severity Scoring Model Definition, and none of the three delivers anything alone.

  A criticality scheme that lives in a spreadsheet is documentation rather than an input, and the distinction is what separates a program whose severities reflect mission consequence from one that agreed they should.

  Decide explicitly what an asset missing from the inventory scores, because defaulting an unknown asset to the lowest tier means the systems nobody tracked are also the ones nobody escalated. It is not tagged Automate, the framework excluding generic integration work from the discipline regardless of what the integrated systems then compute.

#### RS-2.5 Automated Severity Scoring and Escalation

- **Description:** Severity assigned by whoever happens to be looking produces a queue ordered by analyst temperament, and it is why two structurally identical incidents draw a phone call at midnight and a ticket read on Tuesday. Compute severity from the incident's own attributes against a model the program agreed to in advance, route and page on the tier that model produces, and measure the outcome so response performance is a number the program can watch move rather than an impression it defends. What this outcome owns is the model, the routing decision, and the measurement; the channels a page travels over are fielded by the preceding Incident Preparation capability.
- **NIST Control Mapping:**
  - **IR-4 (partial):** a fourth slice at the base, taken for the control's final clause alone, that the rigor of incident handling activities be comparable and predictable across organizational elements; a severity model fixed in advance and applied uniformly is what makes two structurally identical incidents receive the same handling whichever team received them, and no other outcome in the framework claims that clause. The three slices it is disjoint from each carry their own scope: the Protect pillar's Device and Infrastructure domain's Endpoint Response holds the endpoint-mechanism dimension, this domain's Incident Response Development holds the platform-specific procedure dimension, and the sibling Incident-Scoped Log Analysis and Investigation outcome holds the live detection and analysis phase.
  - **Declined:** SI-4(12) is deliberately not reopened for the paging activity despite the enhancement's automated-alert language, it being already accounted for in full across two tracked-jointly partial slices, the Artificial Intelligence domain's Production Abuse Monitoring and the Detection domain's SIEM Capabilities, the latter holding the program-wide alerting residual, while IR-6(1) is held by Incident Preparation's Automated Notification Workflows for the notification mechanism itself; what is added here is the determination of which tier an incident falls into and therefore which of those existing paths it takes, not a second alerting engine. IR-3(3) is likewise not extended to the metrics activity, that enhancement being held full by Incident Preparation's Incident Response Plan Testing and Exercises for exercise-derived measures, while what is measured here is live response performance.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** severity is a property of the incident rather than of the platform it occurred on, so the model, its routing, and its measures apply unchanged across every environment the program runs incidents in.
  - **Air-Gapped/Isolated:** the escalation path terminates inside the boundary and the dashboard is rendered from that enclave's own records.
- **Affected Components:**
  - **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** the platforms the severity model is applied, routed, and measured on, the detection platform and the IT service management system holding the incident record. The channels a scored record pages over are the preceding capability's components rather than this outcome's, on the same reasoning that keeps IR-6(1) there.
  - **AI/ML System:** cited on the strength of AI Incident Type Taxonomy and Severity Mapping alone, that activity being the one whose classification terms exist only for a fielded model and reach across its serving interface, prompt layer, agentic behavior, and training state.
- **Security Impact:** High

##### RS-2.5.1 Severity Scoring Model Definition

- **Description:** Define severity as an explicit function of the incident's assessed impact, the criticality of the assets it reaches, and the confidence that the detection is a true positive, fix the tier boundaries that function produces, and record the model, its thresholds, and its override path in the IRP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4 (partial) mapping, the model being the instrument through which handling rigor becomes predictable rather than personal.

  Confidence earns its place as an explicit term because without one the model has no way to distinguish a high-impact certainty from a high-impact guess, and a program that omits it either pages on every unconfirmed detection or quietly discounts severity in ways nobody can audit.

  A model with no documented override will be overridden anyway, so name who may raise or lower a computed severity and require the reason on the record, which turns an override from a silent defeat of the model into evidence for revising it.

  Bind the top tier to the reporting deadlines the sibling capability's Regulatory/AO Incident Reporting Workflow and Timelines activity enumerated, so that declaring an incident at that tier starts the correct clock rather than leaving the two determinations to be reconciled later. The criticality term is supplied by the sibling Asset Criticality and Business Impact Assessment outcome and is not defined here.

##### RS-2.5.2 AI Incident Type Taxonomy and Severity Mapping

- **Description:** Enumerate the AI-specific incident types the program's fielded models can produce, adversarial or jailbroken output, data poisoning, prompt injection exploitation, model theft, inference manipulation, PII leakage via model output, adversarial concept drift, and agentic scope violation among them, map each to the severity model's tier boundaries, and embed the taxonomy in the incident ticketing system so an AI-flagged record classifies consistently regardless of who is on shift.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries a further instance of the outcome's IR-4 (partial) comparable-and-predictable clause, the same clause the sibling Severity Scoring Model Definition activity carries, extending that activity's generic impact, criticality, and confidence function with the incident-type term an AI failure mode needs to classify consistently: a data poisoning finding and a single jailbroken response are not comparable events under the same impact scoring even when they reach assets of identical criticality, and a taxonomy naming each type explicitly is what keeps the model from being reverse-engineered per incident by whoever triages it.

  The taxonomy's entries are populated from where each failure mode is actually detected rather than defined from first principles: adversarial output and prompt injection are what the Artificial Intelligence domain's Model Serving capability's input and output filtering surfaces, data poisoning is what that domain's Data Poisoning Prevention and Detection outcome surfaces, model theft is what its Extraction Abuse Monitoring surfaces, adversarial concept drift is what its Model Drift Detection and Alerting surfaces, and agentic scope violation is what the Identity domain's AI Agent Identities outcome's authorization boundary and delegated-authority controls surface; this activity maps each source's finding to a severity tier rather than re-detecting any of them.

  It is not tagged Automate despite feeding an automated ticketing pipeline, the taxonomy itself being a classification decision rather than an enforcement or detection mechanism, the same distinction the outcome's own guidance draws around Severity Scoring Model Definition.

##### RS-2.5.3 Automated Escalation Routing and Paging

- **Description:** Wire the computed severity tier to the escalation path it selects so a scored record pages the on-call rotation, the response lead, or program leadership without a person deciding each time, and re-escalate automatically when a tier's acknowledgment window passes unanswered.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is tagged Automate on the framework's substance-based test, resolving the discipline tag the outcome heading previously carried, because it removes the human relay between a scored incident and the person obliged to answer for it.

  It delivers over the channels Incident Preparation's Incident Notification Channel Configuration activity fields and through the integration its Monitoring Platform and Event Streaming Integration activity built, which is why no IR-6(1) or SI-4(12) claim is opened here and why what is configured is the tier-to-path mapping rather than a transport.

  Test the path for every tier rather than for one, since the highest tier is exercised least often in normal operation and is the one whose silent failure costs most, and verify it again after any change to the on-call roster or the paging vendor's configuration.

##### RS-2.5.4 Incident Response Metrics Dashboard

- **Description:** Build the view the security organization and program leadership read incident performance from, covering mean time to detect and to respond, open incidents by severity and by age, and adherence to the acknowledgment and reporting commitments each tier carries.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the capability's Visualize instance, resolving the tag the heading previously carried, and it is distinct from the Detection domain's SIEM Capabilities Dashboard Monitoring activity, which renders the alert queue and ingestion health while these views render what the program did with the incidents that queue produced.

  Mean time to detect is only meaningful when the discovery timestamp was captured at record creation rather than reconstructed afterward, which is a direct dependency on this capability's Automated Incident Ticket Creation from Correlated Detection Alerts activity and the reason that field is named there.

  Age of open incidents by severity is the measure that exposes the failure the averages hide, a program with a good mean time to respond and three top-tier incidents open for a month having a staffing problem rather than a tooling one.

  These measures feed the systemic lessons learned process in the following capability and are kept separate from the exercise-derived measures Incident Response Plan Testing and Exercises produces under IR-3(3), the difference between them being whether the program found the defect or an adversary did.

### RS-3 Incident Containment, Recovery, and Lessons Learned

Analysis that never converts into an action leaves the adversary exactly where the first alert found them, and this is the phase in which a program either stops an intrusion or narrates it. The capability owns what is done to the incident once its record, its scope, and its severity exist: the orchestration layer that executes a decided response the same way every time, the automated containment that separates a compromised host or account from everything it can still reach, the human-approved path reserved for assets where an automatic action could injure someone or halt a process, the eradication that removes an adversary's footholds rather than the one artifact that was detected, the spillage procedures that treat classified information itself as the contaminant, the verification that gates a restoration, and the review loop through which a real intrusion changes the program. The incident record, scope, and severity the preceding Incident Detection, Analysis, and Investigation capability produced are consumed here rather than re-derived, and the determinations reached below are consolidated by the domain's closing Incident Response Planning capability into the IRP rather than restated in it.

#### RS-3.1 SOAR Capabilities

- **Description:** Executing a response from memory at three in the morning produces a different response each time, and the steps most often skipped are the ones nobody misses until the incident is over. Stand up the orchestration layer that runs the program's decided response as code, wire it to the detection platform it takes its triggers from and to the ticket it writes its actions back to, and put an explicit approval gate in front of every action whose blast radius exceeds what the program will let a machine decide alone. What this outcome owns is the execution engine and its authorization boundary; which containment actions exist and what they touch belong to the outcomes that follow.
- **NIST Control Mapping:**
  - **IR-4(1) (partial):** claimed as a second slice of the enhancement, disjoint by scope from the slice the Protect pillar's Device and Infrastructure domain's Endpoint Response holds through its Automated Investigation and Response activity, which is scoped there to the automation-driven triage, context-gathering, and remediation one platform's own agent performs on the device and whose guidance names the program-wide orchestration and approval-workflow content of this domain as its counterpart. What is claimed here is that counterpart: automated support for the incident-handling process across the endpoint, identity, network, cloud, and ticketing mechanisms at once, which no single vendor's agent provides and which is the layer an action reaching four platforms in sequence is executed from. The two slices are tracked jointly to demonstrate the enhancement in full.
  - **Declined:** No IR-4 base claim is opened here, this capability's base slices being taken one per phase by the outcomes that perform containment, eradication, recovery, and the lessons-learned loop, while an orchestration engine executes those phases rather than constituting one of them. IR-4(9) is deliberately not claimed even though it is unheld anywhere in the framework: the enhancement's subject is the timely deployment of new or replacement capabilities in response to an incident, an organizational agility measure, and nothing in this outcome fields one.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the orchestration layer fires against the endpoint, identity, network, cloud, and ticketing mechanisms the program operates in each of these environments, and an isolated enclave runs its own instance rather than reaching a hosted one.
  - **Cyber-Physical System (OT/ICS):** omitted. An orchestrated action against a control-system asset is not what this outcome executes, that path belonging to the sibling Human-in-the-Loop Containment outcome on the same basis Endpoint Response excludes the environment its agent cannot reach.
- **Affected Components:**
  - **Compute, Identity Platform, Network Infrastructure, Endpoint/Workstation:** the platforms a playbook acts across in sequence.
  - **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** cited on the strength of SOAR-to-SIEM/Ticketing Integration alone, the platform the orchestration layer takes its triggers from and the system of record it writes its actions back to.
- **Security Impact:** Moderate

##### RS-3.1.1 SOAR Playbook Development and Automation Configuration

- **Description:** Encode the program's decided response to each incident type as an ordered sequence of enrichment, containment, and notification actions spanning the endpoint, identity, network, and cloud platforms, and version each playbook alongside the runbook it automates.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's IR-4(1) (partial) mapping and is the capability's first Automate instance, resolving the discipline tag both this heading and the outcome heading previously carried, since a playbook replaces the manual console sequence a responder would otherwise perform under time pressure.

  Scope the set to the incident types the environment actually produces, on the same basis Incident Preparation's Cloud Platform-Native Incident Response Runbook Development activity scopes its own, and build each playbook against a runbook that already exists rather than inventing the procedure inside the automation tool, where it becomes unreadable to anyone not maintaining it.

  A playbook that has not run since the platform it calls last changed its API is a liability rather than an asset, so exercise the set on the cycle the functional exercise runs on.

  It is Level 3 because the mandatory handling obligation is met by procedures a responder executes, orchestration raising the speed and consistency of that execution rather than substituting for its existence.

##### RS-3.1.2 SOAR-to-SIEM/Ticketing Integration

- **Description:** Connect the orchestration platform to the SIEM it takes its triggers from and to the ticketing system of record it writes back to, so a playbook fires from a correlated alert and every action it took lands in the incident record as an auditable entry.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4(1) (partial) mapping by supplying the trigger the automation fires on and the record its actions are accountable to. Write-back is the half most often deferred and the one an assessor asks about, because an automated containment nobody can reconstruct afterward is indistinguishable from an outage of unknown cause.

  It is deliberately not tagged Automate, the framework excluding generic integration work from the discipline regardless of what the connected platforms then do, the same treatment the preceding capability's XDR/SIEM-to-ITSM Integration for Incident Record Creation activity receives. The record it writes to is the one that capability's Automated Incident Creation and Enrichment outcome raises, and no second record is opened here.

##### RS-3.1.3 Automated Response Action Approval Workflow

- **Description:** Classify every automated response action by the disruption it can cause, let the low-impact ones execute unattended, and route the rest to a named approver with the incident context, a decision deadline, and a recorded outcome before the action runs.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the authorization boundary the outcome's IR-4(1) (partial) mapping depends on, since an enhancement about automated support for incident handling is only tolerable where the program has decided in advance which actions a machine may take unattended.

  Set the boundary by consequence rather than by technology: quarantining a workstation and quarantining the domain controller are the same API call against different assets, so the classification is made per asset class rather than per action type.

  Give every request a deadline and a documented default, because an approval workflow with no timeout converts an automated response into a manual one that also waits for a notification to be read.

  It is not tagged Automate, the deliverable being a decision and routing policy rather than an enforcement mechanism, and the control-system instance of the same pattern is the sibling Human-in-the-Loop Containment outcome's, which routes to operations personnel rather than to the response team.

#### RS-3.2 Automated Containment and Isolation Procedures

- **Description:** An adversary who reaches a second host during the twenty minutes it took to isolate the first has been handed the environment rather than denied it, and containment is the one phase of a response where elapsed time converts directly into scope. Implement the network-layer and identity-layer containment actions the program has authorized, invoking them through the enforcement points' own APIs so that a decision to contain becomes an enforced state in seconds rather than in a change ticket. Define for each action the condition that triggers it, the evidence it must not destroy, and the path by which it is reversed once the affected asset is clean.
- **NIST Control Mapping:**
  - **IR-4 (partial):** claimed at the base as a fifth slice of the control, and every base slice this capability opens is scoped to exactly one phase of the control's own enumeration so the claims stay legible against each other; this one is the containment phase. It is disjoint from the four already held: the Protect pillar's Device and Infrastructure domain's Endpoint Response at the endpoint-mechanism dimension, this domain's Incident Response Development at the platform-specific procedure dimension, the preceding capability's Incident-Scoped Log Analysis and Investigation at the detection and analysis phase, and its Automated Severity Scoring and Escalation at the control's comparable-and-predictable clause.
  - **IR-4(2) (full):** the framework's first citation of the enhancement, whose subject is dynamic reconfiguration of system components as part of incident response and whose own discussion names access control lists, filter rules for firewalls and gateways, and intrusion prevention parameters, which is what both activities reconfigure.
  - **AC-2(3) (partial):** claimed as a second slice, split by trigger from the slice the Identity domain's Account Lifecycle and Identity Data Quality outcome holds for termination and for inactivity or orphaning, and whose guidance already records that claim as deliberately partial, and from the third slice the Identity domain's Application and Service Account Identities outcome holds for a non-person entity account that has fallen out of association with an owner or with a purpose; the trigger taken here is the enhancement's policy-violation condition applied to an account an incident has established as compromised, and the three are tracked jointly.
  - **AC-2(13) (full):** unheld elsewhere, the enhancement obliging that accounts of individuals discovered to pose a significant risk be disabled within a defined period, which is the containment action an insider-threat incident calls for and which the Detection domain's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection outcome produces the discovery for without acting on it.
  - **Declined:** IR-4(5) is deliberately not opened as a second slice: the enhancement's subject is a configurable capability to automatically disable the system when a security violation is detected, held at the endpoint-agent scope by Endpoint Response's Device Isolation, whereas what this outcome reconfigures is the set of enforcement points around a system that keeps running, which IR-4(2) describes exactly and IR-4(5) does not. AC-12 is not reopened, session termination on inactivity and on defined conditions being held full by the Identity domain's Continuous Authentication, while what is performed here is an administrative revocation of live sessions during an incident. SC-7 and its enhancements are likewise untouched, boundary protection design being the Network and Environment domain's; this outcome operates those boundaries rather than architecting them.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the network and identity enforcement points a containment action is invoked through exist in each of these environments, and an isolated enclave contains through its own instances of them.
  - **Cyber-Physical System (OT/ICS):** omitted. An automatic containment action against a process-control asset is precisely what the sibling Human-in-the-Loop Containment outcome exists to prevent.
- **Affected Components:**
  - **Segmentation Policy, Network Firewall, Network Access Control (NAC), DNS Infrastructure:** the network-layer enforcement points Network Isolation Automation reconfigures through their own APIs.
  - **Identity Lifecycle and Governance, Human Authentication, Privileged Access Management:** the identity-layer enforcement points Account and Access Control Automation disables the account, revokes the sessions, and strips the privileged role assignments through.
  - **Compute, Endpoint/Workstation:** the assets those containment actions are taken against, Compute staying at the parent level because a quarantine action reaches server-class hosts, containers, and the workloads no agent runs on alike.
  - **Application/API:** omitted. The session and refresh-token revocation the account activity performs is an identity-platform action rather than a change to an application or its interface contract.
- **Security Impact:** High

##### RS-3.2.1 Network Isolation Automation

- **Description:** Implement the network-layer containment actions the program has authorized, moving a compromised host into a quarantine segment, revoking its cloud security group membership, and pushing block rules for adversary infrastructure to the firewall, network access control, and DNS enforcement points through their own APIs.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the whole of the outcome's IR-4(2) (full) mapping and part of its IR-4 (partial) containment slice, and is tagged Automate on the framework's substance-based test, resolving the tag this heading previously carried.

  The mechanism is what separates it from the endpoint agent's own quarantine: the action is taken at the switch, the firewall, the network access control system, and the cloud security group, which is the only path that reaches an unmanaged host, an appliance, or a workload no agent runs on.

  Isolation has to preserve what the investigation still needs, so a quarantine segment that keeps the management and telemetry paths open is worth more than a port shutdown that also blinds the responder to what the host does next.

  Write the reversal path at the same time as the action, since containment rules pushed during an incident and never removed accumulate into a network nobody can explain a year later.

##### RS-3.2.2 Account and Access Control Automation

- **Description:** Disable an account that an incident has established as compromised or whose holder it has identified as a significant risk, revoke its active sessions and refresh tokens, force reauthentication, strip the privileged role assignments an adversary would otherwise retain, and define the reinstatement path each of those actions is reversed through.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-2(3) (partial) and AC-2(13) (full) mappings and the remainder of its IR-4 (partial) and IR-4(2) (full) coverage, and is tagged Automate on the same basis as its sibling, resolving the tag this heading previously carried.

  Disabling an account without revoking its live sessions and refresh tokens leaves the adversary authenticated for as long as the token lives, which is the most common gap between a containment action believed complete and one that was, and it is why revocation is named in the Description rather than assumed to follow.

  Privileged role assignments outlive the account they were granted to on several platforms, so the assignment is stripped as well as the account disabled.

  Reinstatement needs a defined path and an owner, because an account disabled during an incident and forgotten becomes a mission outage the response team is blamed for, while one reinstated informally undoes the containment.

#### RS-3.3 Human-in-the-Loop Containment

- **Description:** Isolating a controller mid-process can do more damage than the intrusion that prompted it, and no security argument survives an incident in which the response injured someone or destroyed a batch. Decide in advance, per asset class, which containment actions are safe to take at all and which of those a machine may take unattended, route everything else to the operations authority who owns the physical process, and hold a written isolation procedure that operations has already agreed to for each asset type. The slower path is the correct one for these assets rather than a concession to their limitations.
- **NIST Control Mapping:**
  - **IR-4(3) (full):** the framework's first citation of the enhancement, whose obligation is to identify defined classes of incidents and take defined actions in response to them so that mission and business functions continue, and whose own discussion names orderly system degradation, system shutdown, and fallback to manual mode among those actions. The three activities satisfy it together: the classification identifies the asset and incident classes, the routing establishes who authorizes an action for each, and the runbook is the predefined action itself. The Protect pillar's Device and Infrastructure domain's Endpoint Response records from its own side that containment of the non-agentable OT and legacy asset class runs through a human-in-the-loop, operations-coordinated path rather than through an on-device response agent, which is the obligation this outcome takes up.
  - **Declined:** No IR-4 base slice is opened here, the containment phase of the base control being held by the sibling Automated Containment and Isolation Procedures outcome while this outcome takes the enhancement that describes its scope more precisely, per the framework's preference for enhancement-level citation. No claim is opened against the safety engineering the program conducts around this equipment either, that being a systems-engineering discipline outside the FSSDF's scope in the same way the personnel and physical controls are; what is defined here is the security response's deference to it.
- **Deployment Type:**
  - **On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the safety-critical and process-control assets this outcome governs sit on program-operated infrastructure and inside isolated enclaves, which is where the classification, the routing to operations, and the pre-approved runbook all apply.
  - **Cloud:** omitted. Those assets do not sit on a provider's infrastructure, and a cloud workload whose containment would be unacceptably disruptive is gated through the sibling SOAR Capabilities outcome's approval workflow instead.
- **Affected Components:**
  - **Industrial Controller/SCADA:** the HMIs, engineering workstations, and historians the classification and runbook activities cover sit inside this sub-value by definition, and the general-purpose compute and workstation estate is contained through the sibling Automated Containment and Isolation Procedures outcome rather than through the operations-approved path defined here, which is why neither of those categories is cited.
  - **OT/ICS Zone-Conduit Segmentation (IEC 62443):** the zone and conduit boundaries a manual isolation procedure acts on when a process segment is separated and run in fallback-to-manual mode.
- **Security Impact:** High

##### RS-3.3.1 OT/Safety-Critical Asset Containment-Action Risk Classification

- **Description:** Rate every available containment action against each class of safety-critical and process-control asset by the physical and mission consequence of taking it, and record in the IRP which actions may execute unattended, which require an operations approval, and which are prohibited outright.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the identification half of the outcome's IR-4(3) (full) mapping and is performed with the engineering and operations organizations rather than by the security organization alone, since the consequence of de-energizing a segment is knowledge they hold and the response team does not.

  The prohibited category is worth stating explicitly: some actions are never safe on some assets under any incident, and recording that is more useful than an approval workflow nobody will ever approve.

  Where an asset's classification cannot be established, treat it as requiring approval by default, because the assets whose behavior nobody could describe are the ones an automatic action is most likely to break.

##### RS-3.3.2 Human Approval Workflow Routing to OT/Plant Operations Personnel

- **Description:** Route every containment action the classification marks as requiring approval to the control room or operations authority on shift, carrying the incident context and the specific action requested, and hold the action until that authority answers or the fallback the IRP records applies.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the authorization half of the outcome's IR-4(3) (full) mapping and differs from the sibling SOAR Capabilities outcome's approval workflow in who answers: that path routes to the response team's own decision authority, while this one routes to whoever holds the process at that moment, which on a rotating shift is a role rather than a person.

  The request has to arrive over a path the control room actually watches, and an approval sitting in an enterprise mail queue nobody in the plant reads is the failure this activity exists to prevent.

  Record in the IRP what happens when no authority answers inside the window, since defaulting to no action at all is a decision the program should take deliberately rather than arrive at by silence.

##### RS-3.3.3 Pre-Approved Manual Containment Runbook

- **Description:** Write, for each asset type in the process segment, the manual isolation procedure operations has already agreed to, naming the step sequence, the safe process state each step requires, and the fallback-to-manual-control mode the segment runs in while the isolation holds.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the predefined-action core of the outcome's IR-4(3) (full) mapping, the enhancement's fallback-to-manual-mode and orderly-degradation language being what these procedures describe for the program's own equipment.

  Pre-approval is the substance of it: a procedure operations agreed to during a planning cycle is executable during an incident, while one drafted during the incident becomes a negotiation held with the adversary still resident.

  Rehearse the set through the discussion or simulator form Incident Preparation's Functional Incident Response Exercise Execution activity reserves for control-system segments, since live execution against process equipment is itself the risk this outcome addresses.

  It is classified Documentation rather than Process because the deliverable is the written procedure operations has countersigned, not the act of executing it.

#### RS-3.4 Eradication and Threat Removal

- **Description:** Evicting an adversary from the host they were found on while leaving them a valid credential, an unpatched service, and a scheduled task inconveniences them rather than removes them, and their return will look like a new incident to everyone except them. Remove every foothold the incident's established scope accounts for, force the reset of every credential and secret that scope could have exposed, and close the vulnerability the intrusion entered through everywhere it exists rather than on the compromised host alone. None of it begins until the evidence the preceding capability preserves has been collected, since eradication destroys the artifacts an investigation still needs.
- **NIST Control Mapping:**
  - **IR-4 (partial):** claimed at the base as a sixth slice, scoped under this capability's per-phase convention to the eradication phase of the control's first clause and disjoint from the containment slice the sibling Automated Containment and Isolation Procedures outcome holds.
  - **IA-5 (partial):** a slice scoped to the control's event-triggered clause, the changing or refreshing of authenticators when defined events occur, the event here being a confirmed compromise rather than the expiry of a cadence; it is disjoint from the two slices the Identity domain holds, Credential Management at the PIV and CAC issuance, renewal, and revocation lifecycle and Secrets and Credentials Protection at the vaulted non-person-entity secret, and it is cited at the base because none of IA-5's Rev 5 enhancements describes an incident-triggered reset spanning every authenticator class at once.
  - **Declined:** SI-3 is deliberately not claimed even though malicious code removal is nominally its subject: the control is already divided by mechanism across the Device and Infrastructure domain's Malicious Code Protection, the Application domain's Malware Scanning, and the Artificial Intelligence domain's Model Artifact Malware/Unsafe-Deserialization Scanning, all of which are detection and removal mechanisms this outcome invokes rather than a second set it fields. SI-2 and RA-5 are likewise untouched, the disposition of a vulnerability an incident surfaced belonging to the Device and Infrastructure domain's Vulnerability and Patch Management, which is the same boundary Incident Preparation's Incident Reporting and External Communications outcome drew when it declined IR-6(2).
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** footholds are removed, credentials reset, and the entry vulnerability closed wherever the incident's established scope reached, which is a property of the compromise rather than of the hosting model.
  - **Cyber-Physical System (OT/ICS):** included because a compromised engineering workstation or controller has to be cleaned before its segment returns to service, though on process equipment the eradication is a vendor-supported reflash performed with operations concurrence rather than a remediation action a responder invokes, an exception recorded under that activity.
- **Affected Components:**
  - **Compute, Endpoint/Workstation, Application/API:** the hosts, workstations, and running services the adversary's implants, dropped artifacts, and persistence footholds are removed from and the exploited vulnerability is closed on.
  - **Artifact/Model Registry, Secrets Vault:** cited rather than the bare Storage/Database category, the storage this outcome actually reaches being the registry a rebuilt image is republished to and the vault a rotated secret is held in rather than the program's data stores at large.
  - **Identity Platform:** the identity-side persistence of malicious application registrations, consent grants, and added federation trusts is removed here, and the credential and token resets execute through it.
  - **Network Infrastructure:** the exposed service or misconfiguration an intrusion entered through is closed at the network layer as well as on the compromised host.
  - **OT/ICS Device:** kept at the parent level because the removal activity's reflash reaches the controller estate while the closure activity's compensating-control path is the ordinary disposition for the unpatchable legacy estate beside it.
- **Security Impact:** High

##### RS-3.4.1 Malware/Attacker-Artifact Removal and Persistence Eradication

- **Description:** Remove from every affected system the adversary's implants, dropped artifacts, and persistence footholds, covering scheduled tasks, services, startup entries, container images, serverless function code, and the identity-side persistence of malicious application registrations and consent grants.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's IR-4 (partial) eradication slice. Persistence is where eradication is ordinarily judged and ordinarily fails, because the mechanism found first is rarely the only one installed, and the identity-side footholds, a malicious application registration, a consented OAuth grant, an added federation trust, survive a rebuild of every host in the environment.

  Where the compromise reached the operating system's trust boundary, rebuild from a known-good image rather than clean in place, and make that a decision the program takes on stated criteria rather than one an engineer takes on confidence.

  On a control-system device the equivalent action is a vendor-supported firmware or project reflash scheduled into a maintenance window, which is the OT exception the outcome records. It is not tagged Automate, the removal being an analyst-directed action taken per incident rather than a standing enforcement mechanism, the same treatment the Protect pillar's Device Response activity receives.

##### RS-3.4.2 Post-Compromise Credential and Secret Reset/Rotation

- **Description:** Determine from the incident's established scope every credential, token, key, and secret the adversary could have reached, force the reset or rotation of each through the mechanisms the Identity domain already fields, and verify that no consumer of a rotated secret is still presenting the old one.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5 (partial) mapping and part of its IR-4 (partial) eradication slice. It executes through mechanisms that already exist, the Identity domain's Secrets and Credentials Protection for vaulted non-person-entity secrets, its Credential Management for PIV and CAC revocation and reissue, and the Data domain's Key Lifecycle Automation for cryptographic keys, so what is defined locally is the blast radius, the ordering, and the verification rather than a second rotation mechanism.

  Scope by what the adversary could have reached rather than by what they were seen using, since a credential harvested and unused is the one they return with.

  Ordering matters wherever secrets are chained, a vault credential rotated before the workloads consuming it are updated producing a self-inflicted outage in the middle of an incident, which is the ordinary reason a program defers the rotation it most needs.

##### RS-3.4.3 Exploited-Vulnerability Closure Verification

- **Description:** Identify the vulnerability, misconfiguration, or exposed service the intrusion entered through, drive its remediation to closure on every instance in the environment rather than on the compromised host alone, and verify by rescan or test before the affected systems return to service.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) eradication slice and is the step that decides whether the same intrusion happens twice. Remediating only the compromised instance is the common shortcut and leaves every identically configured host available, so closure is driven across the whole population the initial access vector exists in.

  Verification is by rescan or test rather than by a change record marked complete, because a patch deployed to a host that has not rebooted is a patch not yet in effect.

  Where no fix is available, the compensating control chosen instead is recorded against the incident and carried into the Device and Infrastructure domain's Vulnerability and Patch Management backlog rather than closed out here.

#### RS-3.5 Classified Data Spillage Response

- **Description:** Classified information landing on a system not accredited to hold it is the one incident class in which the data itself is the contaminant, and its cost grows with every replica, index, and backup taken after it arrived. Establish what spilled and everywhere it propagated, isolate the contaminated systems and suspend the access paths that reached them, sanitize or destroy what cannot be cleaned in place, and report the spill to the authorities whose deadlines govern it over a path that does not run through the contaminated systems. Treat the sequence as ordered, since a spill contained after the nightly backup has replicated it has multiplied the sanitization work rather than reduced it.
- **NIST Control Mapping:**
  - **IR-9 (full):** the framework's first citation of the control, landing here by the reservation Incident Preparation's Incident Reporting and External Communications outcome recorded when it declined the control in favor of this one. The base control's clauses are carried activity by activity: Spillage Identification and Scope Determination carries the identification of the specific information involved and of the other systems subsequently contaminated, Spillage Containment and Access Suspension carries the isolation of the contaminated system or component, Contaminated Media and System Sanitization carries the eradication of the information from it, and Spillage Reporting and Authority Notification carries both the assignment of responsibility for spill response and the alerting of personnel over a communication method not associated with the spill.
  - **IR-9(3) (full):** claimed for the procedures that keep personnel impacted by a spill able to carry out their assigned tasks while the contaminated systems are undergoing corrective action, which is the clean-replacement work the sanitization activity names.
  - **IR-9(4) (partial):** claimed for the controls applied to personnel exposed to information outside their access authorizations: the system-side half, suspending the accounts and access paths that reached the spilled information, is claimed here, while the personnel-security half, the debriefing and adjudication of the exposed individuals, is the PSO's under JSIG and falls outside the FSSDF's scope entirely rather than to another outcome.
  - **Declined:** IR-9(1) is not cited because it is withdrawn in SP 800-53 Rev 5 and incorporated into the base control, whose responsibility-assignment clause the reporting activity already carries. IR-9(2) is deliberately not claimed, no training activity existing under this outcome and the response team's own training being held full by Incident Preparation's Develop Team Training under IR-2; a program whose AO tailors IR-9(2) in should extend that curriculum rather than open a claim here. MP-6 and MP-6(1) are not opened as a third slice: both are already divided between the Device and Infrastructure domain's Resource Decommissioning Governance for logical resource teardown and the Data domain's Media Protection Policy and Procedures for physical media, and the control's own trigger set is disposal, release from organizational control, and reuse, none of which is the in-place remediation a spill calls for; where contaminated media is destroyed rather than remediated, the destruction is executed through that Data domain procedure rather than duplicated here.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a spill is a transfer error rather than a hosting one, and it is most consequential in the air-gapped enclave, where the cross-domain transfer path is the ordinary way information arrives at the wrong classification.
- **Affected Components:**
  - **Object/File Storage, Backup/Archive Repository, Search Index:** the fixed repositories and derived copies a spill propagates into, each of which the identification activity traces and the sanitization activity has to clean separately.
  - **Removable Media:** added on the strength of Contaminated Media and System Sanitization alone, portable media reached by a spill being destroyed or sanitized by a method the fixed repositories beside it do not use.
  - **Virtual Machine/Server, Managed Endpoint (Laptop/Desktop):** cited in place of the bare Compute category, the contaminated hosts being server-class systems and endpoints rather than the compute estate at large.
  - **Identity Lifecycle and Governance:** the accounts and access paths that reached the spilled information are suspended rather than deleted through it, which is what preserves the record of who was exposed.
  - **Segmentation Policy:** cited in place of the bare Network Infrastructure category, the isolation being a segmentation action rather than a change reaching the routing, wireless, or perimeter estate.
  - **Cross-Domain/Boundary Transfer:** the guard or transfer mechanism the information ordinarily arrives through, which the identification activity traces back to and the containment activity stops.
- **Security Impact:** High

##### RS-3.5.1 Spillage Identification and Scope Determination

- **Description:** Establish exactly what classified information was introduced, at what classification and under what caveats, and trace every system, mailbox, share, backup, index, and endpoint cache it reached after it arrived.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the identification clauses of the outcome's IR-9 (full) mapping and is where a spill is either bounded or underestimated.

  The locations most often missed are the derived ones: the search index holding a snippet of the document, the backup taken after arrival, the replica in a second region, the endpoint cache of the user who opened it, and the mail item forwarded before anyone noticed, each of which is a separate sanitization action later.

  Determining the information's actual classification and caveats belongs to the original classification authority rather than to the response team, and the scope work proceeds on the conservative assumption while that determination is pending.

  Discovery runs against the labeling and classification the Protect pillar's Data domain maintains, which is what makes the search tractable rather than a manual sweep of every store.

##### RS-3.5.2 Spillage Containment and Access Suspension

- **Description:** Isolate every contaminated system and component from further replication, suspend the accounts and access paths that reached the spilled information, and hold both in place until the PSO and the AO authorize release.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** This activity carries the isolation clause of the outcome's IR-9 (full) mapping and the whole of its IR-9(4) (partial) mapping.

  Isolation is stricter here than in ordinary incident containment because the objective is to stop further replication rather than to cut an adversary's connectivity, which puts the backup job, the replication target, and the synchronization client first among the things stopped and none of them within reach of a network quarantine alone.

  Suspend rather than delete: an account or mailbox removed outright destroys the record of who was exposed, which the PSO's own determination depends on.

  Release of any suspended system or account is authorized by the PSO and the AO rather than by the response team, which is why the hold is stated in the Description as running until they act.

##### RS-3.5.3 Contaminated Media and System Sanitization

- **Description:** Sanitize or destroy every contaminated system, volume, and piece of media by the method the spilled information's classification requires, verify and record each action, and stand up the clean replacements affected personnel keep working from while the corrective action runs.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the eradication clause of the outcome's IR-9 (full) mapping and the whole of its IR-9(3) (full) mapping, the clean replacements being what keeps impacted personnel working while corrective action runs and being the part programs discover they need on the second day of a spill rather than the first.

  Method follows the classification of the spilled information and the media type together, and for high-classification information on flash-backed media the answer is ordinarily destruction, for the reason the Data domain's media sanitization activity records: the device reports what it overwrote and the translation layer reallocates blocks the command never reached.

  Every action is verified and recorded, since an unwitnessed sanitization is indistinguishable from a drive that was set aside. The replacement hardware and the destruction of contaminated media are real per-event spend, which is what the one-time cost rating reflects.

##### RS-3.5.4 Spillage Reporting and Authority Notification

- **Description:** Report the spill to the PSO, the ISSM, the AO, and the original classification authority inside the deadline each imposes, using a communication path that does not traverse the contaminated systems, and record in the IRP the roles accountable for spill response and the notification path each uses.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the responsibility-assignment and alerting clauses of the outcome's IR-9 (full) mapping. The out-of-band requirement is the enhancement-grade detail sitting inside the base control and the one most often violated in practice, since the reflex is to mail the details of the spill to the security officer over the system that is holding it, which spreads the contamination and creates a second reportable event.

  Reporting a spill is a different obligation from the incident reporting Incident Preparation's Regulatory/AO Incident Reporting Workflow and Timelines activity enumerates under IR-6, running to the PSO and the original classification authority on deadlines set by security policy rather than by the AO's incident expectations, and the two workflows are recorded side by side in the IRP so no responder is left to infer which applies.

  Name the accountable roles by position rather than by person, since a spill discovered outside business hours is reported by whoever is present.

#### RS-3.6 Recovery and Return-to-Operations Validation

- **Description:** Restoring a system from an image taken after the adversary was already inside returns the intrusion to production alongside the service, on a schedule the program chose itself. Verify before any restoration begins that its source predates the earliest confirmed adversary activity and carries none of the artifacts eradication removed, then watch the recovered systems, accounts, and paths at a raised monitoring level for a defined period after they return to service. What this outcome supplies is the incident-side gate and the post-return watch; the backup, restoration, and disaster recovery machinery itself is the Recovery domain's.
- **NIST Control Mapping:**
  - **IR-4 (partial):** claimed at the base as a seventh slice, and it is the only claim in this capability scoped to two of the control's clauses at once: the recovery phase of the first clause, and the whole of the second, the coordination of incident handling activities with contingency planning activities, which is what a verification gate placed in front of the Recovery domain's restoration actually performs. It is disjoint from the containment and eradication slices its siblings hold and from the four opened before this capability.
  - **SI-4 (partial):** claimed as a clause-scoped slice rather than a surface-scoped one, taking the control's requirement that the level of system monitoring activity be adjusted when there is a change in risk; the several SI-4 base slices already held across both pillars are each scoped to a monitoring surface and none of them to the decision to raise and later lower the level, and the framework has divided a base control by clause once before in this domain, where the preceding capability's Automated Severity Scoring and Escalation took IR-4's comparable-and-predictable clause alone.
  - **Declined:** No CP-family claim is opened, CP-2, CP-10, and the rest being reserved for the Recovery domain's contingency planning capability, which owns the contingency plan (CP), the restoration procedures, and the business impact analysis behind them; the boundary is that this outcome decides whether a restoration may begin while that domain performs it. IR-3(2) is not extended here either, that enhancement being held by Incident Preparation for the coordination of response testing with related plan owners, while what is coordinated here is a live restoration rather than an exercise.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because return to service is validated wherever the incident reached, and in a control-system segment the validation is performed jointly with operations before the segment is handed back to automatic control.
- **Affected Components:**
  - **Compute, Identity Platform, Network Infrastructure, Endpoint/Workstation, Application/API:** the recovered systems, accounts, and paths the clean-state gate is applied to and the raised monitoring level is held over after return to service.
  - **Backup/Archive Repository:** the backup, image, or rebuild source whose date and contents the pre-restoration verification is performed against.
  - **Security Information and Event Management (SIEM) Platform:** added on the strength of Post-Incident Heightened Monitoring alone, the raised level and the incident-specific indicators being configured on the detection platform rather than on the recovered systems themselves.
  - **Industrial Controller/SCADA:** cited rather than the bare OT/ICS Device category, the joint validation before handback applying to the process segment's controllers, HMIs, and historians.
- **Security Impact:** High

##### RS-3.6.1 Pre-Restoration Clean-State Verification

- **Description:** Verify before any restoration begins that the backup, image, or rebuild source predates the earliest confirmed adversary activity and carries none of the artifacts the eradication step removed, and gate the Recovery domain's restoration on that verification rather than letting the two run in parallel.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the coordination clause of the outcome's IR-4 (partial) mapping and is the reason that clause is claimed at all. The verification needs a date to compare against, which is the earliest confirmed adversary activity the preceding capability's investigation established, and a restoration authorized before that date exists is a guess dressed as a decision.

  Backups taken during an undetected dwell period are contaminated by definition, so the program needs a retention depth reaching behind its plausible dwell time, a requirement this activity raises against the Recovery domain's backup coverage rather than one it can satisfy itself.

  Where no clean source exists, rebuilding from a golden image and restoring data selectively is the fallback, and settling that in advance is what keeps it from being invented during the outage.

##### RS-3.6.2 Post-Incident Heightened Monitoring

- **Description:** Raise the monitoring level on the recovered systems, accounts, and network paths for a defined period after return to service, watching specifically for the indicators this incident produced, and return the level to baseline on a decision recorded against the incident record rather than by drift.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and the recovery-phase portion of its IR-4 (partial) mapping.

  What distinguishes it from the program's standing detection coverage is specificity and duration: the indicators watched for are the ones this incident produced, promoted to alerting for a stated period rather than added to the permanent rule set, and the Detection domain's Indicator of Compromise (IOC) Feed Management outcome is where any that prove durable are carried afterward.

  Standing back down is a decision recorded against the incident record, because a heightened level nobody retired becomes the new normal and its alert volume is what eventually trains analysts to ignore the source.

  Reinfection inside this window is ordinarily a signal that eradication was incomplete rather than that a new intrusion occurred, and it reopens the original incident rather than opening a second one.

#### RS-3.7 Systemic Lessons Learned Process

- **Description:** Every real incident is a paid assessment of the program's defenses, and most of what it bought is lost in the fortnight after the record closes. Convene a structured review after the incidents the program's criteria call for, produce findings against the detection that missed it, the procedure that slowed it, and the architecture that permitted it, and drive each finding to a closed change in a runbook, a playbook, a detection rule, a control, or the IRP. Findings that are not owned, dated, and tracked are observations, and a program that produces them without closing them has documented its defects rather than removed them.
- **NIST Control Mapping:**
  - **IR-4 (partial):** claimed at the base as an eighth slice, scoped to the control's third clause alone, the incorporation of lessons learned from ongoing incident handling activities into response procedures, training, and testing together with the implementation of the resulting changes; no other outcome in the framework claims that clause, and the claim is partial only in the sense that the remainder of IR-4 sits with the seven slices around it.
  - **Declined:** IR-3(3) is not reopened here. The boundary against Incident Preparation's Incident Response Plan Testing and Exercises is one that outcome's Exercise Findings and Plan Update Tracking activity and the preceding capability's Incident Response Metrics Dashboard both already state from their own side: the exercise-derived loop runs under IR-3(3) and this one runs over real incidents, the difference between them being whether the program found the defect or an adversary did. The two loops feed the same IRP without merging, since collapsing them would hide the measure that matters most, how often the program learns something only because it was attacked. CA-5 is deliberately not claimed either, the plan of action and milestones being the vehicle for assessment findings and held partial by the Device and Infrastructure domain's STIG Risk Tracking, while a lessons-learned finding is an improvement the program elected rather than a control deficiency an assessment recorded; a finding that does turn out to be a control deficiency is entered there rather than tracked in two places.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the review convenes and its findings are driven to closure over any incident the program's criteria capture, wherever the affected systems sit, the loop being a program practice rather than an environment-specific mechanism.
- **Affected Components:**
  - **Security Information and Event Management (SIEM) Platform:** the detection and orchestration rule sets this domain already fields, which are among the surfaces a finding is closed against.
  - **Self-Hosted Third-Party Application (COTS):** the work-tracking system the improvement items are driven to closure on. A finding whose remedy is an architectural or control change is implemented by the outcome that owns that control and counted against that outcome's components, which is why no compute, network, or endpoint category is cited here.
- **Security Impact:** Moderate rather than High because the loop compounds the program's defenses over time without detecting, containing, or removing anything itself, its absence producing a program that responds to the same incident indefinitely rather than one that cannot respond at all.

##### RS-3.7.1 Lessons Learned Framework

- **Description:** Define the review that follows an incident, naming which severity tiers trigger one, how soon it convenes, who attends, and the blameless format it runs in, and require each review to produce findings against the detection, the procedure, and the architecture rather than against the responders.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the incorporation half of the outcome's IR-4 (partial) mapping. Two parameters decide whether the process runs at all: the severity threshold that triggers a review, set low enough that the program learns from more than its catastrophes, and the interval within which the review convenes, since recollection degrades quickly and a review held two months later reconstructs the incident rather than examining it.

  The blameless format is a mechanism rather than a courtesy, because the finding with the most value, the step a responder skipped because the runbook was wrong, is the one a review that assigns fault will never hear.

  Include the performer engineers who own the affected system alongside the response team, the architectural findings being theirs to act on. The severity tiers it keys to are the preceding capability's Severity Scoring Model Definition and are not redefined here.

##### RS-3.7.2 Improvement Implementation Tracking

- **Description:** Record every lessons-learned finding as an owned, dated item against the specific runbook, playbook, detection rule, control, or IRP section it changes, drive it to closure on the program's normal work-tracking path, and report closure rate and item age alongside the response measures the preceding capability publishes.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the implement-the-resulting-changes half of the outcome's IR-4 (partial) mapping, which is the half the control names explicitly and the half programs most often leave undone.

  Route the items onto the same backlog the engineering organization already works rather than onto a security-only list, since a tracker only the security organization reads is a tracker only the security organization closes.

  Reporting closure rate and age next to response performance is what lets a program with a good mean time to respond and a year of open lessons-learned items see the two numbers together. It is not tagged Visualize despite that reporting, the measures being contributed to the preceding capability's Incident Response Metrics Dashboard rather than constituting a new view of their own.

### RS-4 Incident Response Planning

Incident Response Planning is where the determinations the domain's other three capabilities reached stop being local to the outcome that produced them and become one document a responder can read. Preparation settled who leads and who must be told, detection and analysis settled how an incident is scoped, rated, and escalated, and containment settled what may be done to an affected asset and on whose approval; none of those decisions survives contact with a live incident if the only record of it is the outcome that made it. The capability holds a single outcome, the incident response plan (IRP), and spans authoring that document, approving and issuing it, and running the revision cycle that keeps it true as the capabilities feeding it change.

#### RS-4.1 Incident Response Plan (IRP)

- **Description:** The incident response plan (IRP) is the Response domain's governing plan-type deliverable, and what it consolidates is everything the domain decided in advance so that nobody has to rediscover it under time pressure: the response team's roles and decision authorities, what counts as a reportable incident and the deadline attached to each reporting obligation, the criticality and severity models that drive escalation, the evidence-handling and retention terms, the containment actions permitted on safety-critical assets and the fallback when no approval arrives, the spillage notification paths, and the measures by which the capability is judged. Author it as the platform-independent policy layer the domain's platform-specific runbooks execute under, approve and distribute it to the personnel and organizational elements it names, and revise it as the determinations feeding it change. It consolidates rather than originates, each contributing outcome naming the deferral from its own side, and it stops where the Recovery domain's contingency plan (CP) begins, a separate deliverable on the division the exercise outcome rehearses across plan owners: the IRP governs response to an adversary, the CP governs restoration of the mission. It is the artifact an assessor reads to understand how this program responds, and the reference every outcome recording a determination "in the IRP" resolves to.
- **NIST Control Mapping:**
  - **IR-1 (partial):** this outcome operationalizes the incident-response-specific procedures slice, on the reasoning the Data domain's Key Management Plan (KMP) records for SC-1 and the Identity domain's Account Management Plan (AMP) for AC-1, while the family-level policy hierarchy sits with the Manage pillar's Security Policy Framework, which is still bare. IR-1 has no enhancements in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.
  - **IR-8 (full):** claimed full rather than partial, the exception among the framework's plan-type outcomes, because the KMP and the AMP each operationalize one slice of a policy control written far more broadly than the plan itself whereas IR-8's own subject is the incident response plan, and the three activities below cover it end to end: authoring produces the plan and the elements IR-8a enumerates (roadmap, structure, organizational fit, reportable-incident definitions, metrics, resourcing, and information sharing), review and approval satisfy IR-8a.9 and the distribution obligation in IR-8b, periodic review and revision satisfy IR-8c, and IR-8d's protection of the plan from unauthorized disclosure and modification is met by holding it under the marking, version control, and access restriction the program applies to its other authorization artifacts. Those IR-8a elements are drawn from determinations the domain's other capabilities reached, Organize Team Structure, Business Impact Classifications, Severity Scoring Model Definition, Regulatory/AO Incident Reporting Workflow and Timelines, and Compliance and Legal Requirements among them, rather than made here.
  - **Declined:** IR-8 has one enhancement in Rev 5, IR-8(1), scoped to breaches involving personally identifiable information, and it is not cited because that is not what these activities produce; where the program does process such information the enhancement is a tailoring decision for the AO rather than an assumed element of this plan. IR-7 remains unclaimed at the base despite Security Contact Information's guidance leaving it available here, because the control asks for a support resource offering advice and assistance to users of the system, which a plan document describes rather than fields.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the IRP is a governing document authored, approved, and periodically revised for the program as a whole, so it is produced wherever the program's estate operates.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the plan carries content that exists only for the control-system estate and the isolated enclaves, namely the containment actions permitted on safety-critical assets from OT/Safety-Critical Asset Containment-Action Risk Classification, the fallback when no approving authority answers inside the window from Human Approval Workflow Routing to OT/Plant Operations Personnel, and the roles and out-of-band paths from Spillage Reporting and Authority Notification.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Network Infrastructure, Endpoint/Workstation, Application/API:** the plan is the platform-independent policy layer, so the team structure, criticality and severity models, evidence and retention terms, and reporting deadlines it consolidates govern response on any asset class the program fields rather than on a single one.
  - **OT/ICS Device:** the containment rules and the operations-approval path the plan carries for safety-critical assets exist for this class alone, sitting beside the IR-6 reporting workflow so no responder is left to infer which applies.
  - **AI/ML System:** the AI-specific incident types and the severity mapping applied to them, the model owner role, and the AI/ML Governance Review Board escalation destination are consolidated here alongside the rest.
- **Security Impact:** Moderate

##### RS-4.1.1 IRP Development and Authoring

- **Description:** Author the incident response plan, consolidating the team structure and authorities, handling and reporting procedures, reportable-incident definitions, criticality and severity models, evidence and retention terms, OT containment rules, and response measures produced across the domain's other three capabilities into a single governing document, and mark and store it at the classification and access restriction its content requires.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the plan-development clause of the outcome's IR-8 (full) mapping together with its protection clause, IR-8d, which is why marking, storage, and access restriction are stated in the Description rather than assumed: a document naming the program's response team, its escalation thresholds, and the containment actions it will and will not take is useful to an adversary who obtains it.

  It is authored once the determinations it consolidates exist and depends on them rather than making them itself, the elements IR-8a enumerates being drawn from Organize Team Structure, Business Impact Classifications, Severity Scoring Model Definition, and Regulatory/AO Incident Reporting Workflow and Timelines among others. Its One-Time issuance is thereafter kept current by IRP Periodic Review and Revision.

##### RS-4.1.2 IRP Review and Approval

- **Description:** Route the drafted IRP through stakeholder review, secure formal approval from the accountable authority, and distribute the approved plan to the response personnel and organizational elements it names.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries IR-8a.9 and IR-8b of the outcome's mapping, and distribution is named beside approval because it is the half more often left undone: an approved plan filed where only its author can reach it has satisfied the review requirement and none of the operational purpose behind it.

  Approval fixes both the roles who approve the plan and the frequency at which they must do so again, and that frequency is the cadence IRP Periodic Review and Revision then runs on rather than a separate schedule chosen there.

##### RS-4.1.3 IRP Periodic Review and Revision

- **Description:** Review the IRP on the cadence its approval fixed and revise it to reflect changes in the response team, the program's reporting obligations, the criticality and severity models, the systems it covers, or problems encountered during an incident, an exercise, or the plan's own execution.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries IR-8c of the outcome's mapping and supersedes the One-Time issuance produced by IRP Development and Authoring.

  The annual cadence is a floor rather than the operative trigger, because this plan is unusual in having two standing sources of change aimed at it: Exercise Findings and Plan Update Tracking and Improvement Implementation Tracking both raise items against named plan sections, and a cycle that waits for the annual review to absorb them leaves the plan wrong for up to a year on precisely the points an exercise or a real incident just proved wrong.

  A change to the response team's membership or to a reporting deadline is the other trigger worth stating, since both are consulted mid-incident by a person reading the plan rather than by a system that could be reconfigured after the fact.

## RC Recovery

Recover returns affected systems and capabilities to a known good state after an incident, minimizing mission disruption and preserving continuity of operations. The domain covers backup automation and coverage, backup data protection, recovery readiness, and contingency planning as a connected whole. Backup automation and coverage ensures that in-scope systems, including OT and legacy assets, are backed up on a defined schedule and monitored for health and completeness. Backup data protection secures those backups through access controls, encryption, immutability, and geographic redundancy so that recovery data itself cannot be corrupted or destroyed by an adversary. Recovery readiness validates that the program can actually restore within its defined RTO and RPO objectives, exercising disaster recovery and manual fallback procedures. Contingency planning consolidates the objectives, procedures, and test results the other three areas produce into the contingency plan (CP), the domain's governing document. The domain closes the Operate loop by restoring the defended baseline that the Protect pillar originally established.

### RC-1 Backup Automation and Coverage

A backup nobody scheduled, nobody verified, and nobody noticed had stopped running is the most common cause of a recovery that does not happen, and the failure is almost never in the restore technology. This capability owns the production side of that problem across three populations that behave nothing alike: the services the program's backup platform natively understands and enrolls on its own, the services it cannot enroll and which have to be captured through their own export mechanisms or through purpose-written jobs, and the OT and legacy assets whose configuration is the thing worth saving and whose backup mechanism can itself disturb a running process. Around those three it sets the scope and frequency, binds the schedule and retention standard to every resource that qualifies, and watches the arrangement for jobs that fail and for resources nothing ever covered. What becomes of a copy once it exists is not owned here: the access control, encryption, immutability, and geographic separation of backup data belong to the sibling Backup Data Protection capability, the recovery time and recovery point objectives the frequencies below are set against belong to Recovery Readiness, and the determinations this capability produces are consolidated by Contingency Planning into the contingency plan (CP) rather than restated there.

#### RC-1.1 Backup Coverage Strategy

- **Description:** Coverage drawn from what the tooling makes easy is a map of the platform rather than of the mission, and it is the map most programs are working from without having decided to. Determine which systems, data classes, and items of system and security documentation require backup and at what frequency, tier them by the consequence of losing what they hold, and record the determination as the standing reference the three execution workstreams and the policy standard are all built against. Re-derive that reference on a defined cycle and whenever the estate changes, since a coverage decision is a statement about an inventory that does not hold still.
- **NIST Control Mapping:**
  - **CP-9 (partial):** the framework's first citation of the control, claimed partial here and by five siblings as one shared base claim divided by dimension, a convention stated on first use and referred to rather than restated below. The base control obliges backups of user-level information, system-level information, and system documentation including security-related documentation, at a defined frequency consistent with the program's recovery time and recovery point objectives, and no outcome in this capability performs that obligation alone: this one fixes what is in scope and how often, Automated Backup for Supported Services, Backup Unsupported Services, and OT/Legacy Configuration and Engineering Backup execute it across three disjoint asset populations, Backup Policy Enforcement binds the resulting parameters to resources, and Backup Compliance and Coverage Monitoring verifies that the binding held. The six are tracked jointly and none is independently sufficient, which is what distinguishes this arrangement from the per-phase IR-4 convention the Response domain uses, where each phase named in the control's own enumeration is separately demonstrable and the slices are therefore disjoint claims rather than shares of one.
  - **Declined:** CP-9(3), CP-9(5), CP-9(7), and CP-9(8) are reserved for the sibling Backup Data Protection capability, which owns separate storage for critical information, transfer to an alternate storage site, dual authorization for backup deletion, and cryptographic protection of backup data; CP-9(6) is reserved separately for Recovery Readiness's Disaster Recovery Capabilities, which owns the redundant secondary system that can be activated without loss of information or disruption to operations. The criticality tiering performed here is the closest tempting fit for CP-9(3) and is deliberately not it, that enhancement addressing the storage treatment of information already backed up rather than the decision about what to back up at all. CP-9(1) is held by this capability's Backup Health and Operations Monitoring, CP-9(2) is reserved for Recovery Readiness's Backup Recovery Testing on the reasoning that outcome's guidance records, and CP-9(4) was withdrawn in SP 800-53 Rev 5 and is not available to cite. CP-1, CP-2, and the rest of the family's policy and planning controls belong to the Contingency Planning capability that owns the CP and to Recovery Readiness, on the same allocation the Response domain records for IR-1 and IR-8 and the Data domain's Cryptographic Management records for SC-1; CP-2(8) in particular is not claimed even though critical-asset identification is nominally its subject, since the Response domain's Asset Criticality and Business Impact Assessment has already declined it on the ground that the Contingency Planning capability owns the CP and the availability-driven business impact analysis behind it, and that the two determinations should be drawn from one shared asset register rather than two; the tiers used here are read from that register rather than rated a third time on a third scale.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the scoping question is asked of the whole estate before any workstream divides it.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Network Infrastructure, Endpoint/Workstation, Application/API, OT/ICS Device:** every component class is cited at the parent level on the same basis the deployment scope is, the coverage determination being made across the whole estate before any workstream takes a share of it.
  - **AI/ML System:** the trained models, checkpoints, and dataset snapshots the Artificial Intelligence domain holds are a data class with its own recovery consequence, and the Model Registry Hygiene Report that governs how long registry content is retained is not a backup of it.
- **Security Impact:** High

##### RC-1.1.1 Backup Scope/Coverage Requirements Definition

- **Description:** Determine which systems, data classes, and items of system and security documentation require backup and at what frequency, tier each against the criticality rating the program already holds, and record the result as the coverage baseline the CP consolidates.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the scoping dimension of the outcome's CP-9 (partial) mapping. System documentation is the element the control names explicitly and the one programs most reliably omit, and the omission is only discovered when a rebuilt system has to be reconfigured from memory because the diagrams, baselines, and security documentation lived on the file share that was lost with it.

  Frequency is derived from each tier's recovery point objective rather than chosen from the backup platform's default schedule menu, because a nightly job is a decision about how much work the program is willing to redo and should be made as one; where that objective is not yet fixed, this activity states the frequency it needs and Recovery Readiness confirms or revises it rather than the two settling on different numbers.

##### RC-1.1.2 Coverage Gap Analysis across Supported, Unsupported, and OT/Legacy Backup Workstreams

- **Description:** Compare the coverage baseline against what each of the three execution workstreams can actually protect, and record every asset that falls between them as a named gap with an owner and a disposition of protect, accept, or retire.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The space between the three workstreams is where assets are lost, and the loss is structural rather than careless: a service the platform will not enroll and nobody wrote a job for is absent from both workstreams' own status views and looks fine from either one. This analysis is deliberately performed at the strategy level rather than inside any workstream, since no workstream can report on what it was never asked to cover.

  It is distinct from the continuous reconciliation the sibling Backup Compliance and Coverage Monitoring outcome runs, which compares the inventory against resources holding a policy; this one asks the prior question of whether a mechanism capable of protecting the asset exists anywhere in the program.

##### RC-1.1.3 Backup Coverage Strategy Periodic Review and Update

- **Description:** Review the coverage baseline on its defined cycle and revise it whenever a system is added or retired, a criticality tier changes, or a recovery point objective is revised, and reissue it to the workstreams and the policy standard that are built against it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The annual cadence is a floor and the change triggers are what actually keep the baseline true, since a new system reaching production without a coverage decision is the ordinary failure and it does not wait for a review date. Reissuing matters as much as revising: a coverage baseline updated in place and never announced leaves the policy standard and the three workstreams building against the version they last read.

#### RC-1.2 Automated Backup for Supported Services

- **Description:** Where the backup platform already understands a service, protection should be a property the resource acquires on creation rather than a ticket somebody files afterward. Deploy the platform's backup jobs across every supported service class the coverage baseline names, schedule them at the frequencies that baseline set, and configure each job's retention and capture scope so the copy it produces is the one a recovery would actually need. What this outcome owns is the jobs and their parameters; the policy object deciding which resources receive them belongs to Backup Policy Enforcement.
- **NIST Control Mapping:**
  - **CP-9 (partial):** carries the execution dimension of the shared CP-9 (partial) claim for the platform-supported population, under the convention Backup Coverage Strategy states. Supported is a property of the backup product the program chose rather than a fixed class of technology, so the boundary against the sibling Backup Unsupported Services outcome moves whenever the platform adds coverage and is re-drawn at each coverage review rather than treated as settled.
  - **Declined:** CP-9(8) is not claimed for the encryption these jobs write under, that enhancement belonging to Backup Data Protection's encryption outcome, and the keys involved are drawn from the Data domain's KMP through that capability's Backup Encryption Key Lifecycle Management rather than decided here.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the backup platform enrolls its supported service classes wherever those services run, and the jobs and their parameters are the same in each. Cyber-Physical System (OT/ICS) is excluded because no enterprise backup platform enrolls a controller, that population being served by OT/Legacy Configuration and Engineering Backup.
  - **Air-Gapped/Isolated:** included because the platform and its jobs run wholly inside an isolated enclave against its own resources, with only the alternate-site question the sibling capability owns crossing the boundary.
- **Affected Components:**
  - **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure, Self-Hosted Model:** the supported service classes the platform's own jobs enroll and capture, each named by the coverage baseline and scheduled at the frequency its tier sets.
  - **Backup/Archive Repository:** listed because the retention and capture scope these jobs write under are properties of the store the copies land in rather than of the source resource.
  - **Infrastructure-as-Code (IaC):** listed for the job definitions Automated Backup Job Deployment and Scheduling maintains rather than for anything Backup Schedule/Retention/Scope Parameter Configuration touches.
- **Security Impact:** High

##### RC-1.2.1 Automated Backup Job Deployment and Scheduling

- **Description:** Deploy and schedule the platform's backup jobs across every supported service class as code, so that a job is reproducible, reviewable, and recreated identically when a region, subscription, or enclave is stood up.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's CP-9 (partial) mapping and is the capability's first Automate instance, resolving the discipline tag both this heading and the outcome heading previously carried. Deploying the jobs as code rather than through the console is what makes the second environment match the first, and the environment nobody remembered to configure by hand is reliably the disaster recovery region or the newly created enclave.

  Job definitions are versioned alongside the policy standard they implement, so a change to a tier's frequency propagates rather than being re-entered per environment.

##### RC-1.2.2 Backup Schedule/Retention/Scope Parameter Configuration

- **Description:** Set each job's frequency, retention period, and capture scope from the tier the coverage baseline assigned, and choose application-consistent capture wherever a crash-consistent copy would restore a database nobody can open.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Consistency is the parameter that decides whether a copy is usable and the one most often left at its default, since a crash-consistent snapshot of a running database restores an artifact that has to be repaired before it can be read, and the repair is discovered during the recovery rather than before it.

  Retention length is where the recurring cost of this capability actually lives, which is why it is set per tier from the coverage baseline rather than uniformly, and where the program's records-management schedule imposes a longer floor, that floor is read from the Data domain's DMP rather than restated here.

  Scope also means what is deliberately excluded, since capturing scratch volumes, caches, and replicas inflates every subsequent restore without adding anything recoverable.

#### RC-1.3 Backup Unsupported Services

- **Description:** Every estate holds services the backup platform cannot enroll: SaaS tenants, vendor appliances, niche databases, and systems whose vendor supports one export path and no agent. Cover them by enabling the service's own native backup or export capability where a usable one exists, and by building a purpose-written job where none does, landing the output in the same protected store the supported workstream writes to rather than in the service's own tenant. Give each of these a named owner and a signal the health monitoring can read, because these are the backups most likely to have quietly stopped.
- **NIST Control Mapping:**
  - **CP-9 (partial):** carries the execution dimension of the shared CP-9 (partial) claim for the population no backup platform enrolls, under the convention Backup Coverage Strategy states, and it is the dimension most likely to be assumed rather than verified: a program can be fully compliant across everything its backup console displays and hold no copy at all of the ticketing system, the network appliance configurations, or the SaaS tenant that runs its engineering workflow.
  - **Declined:** no IA-5(7) claim is reopened here for the credentials a custom job authenticates with, that enhancement being tracked jointly by the outcomes which detect, remove, and vault embedded authenticators; those credentials are issued and vaulted through the Identity domain's Secrets and Credentials Protection rather than embedded in the job.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** services no platform will enroll are found in every hosting model, from SaaS tenants to vendor appliances racked on site. Cyber-Physical System (OT/ICS) is excluded because the control-system population has its own workstream, whose constraint is safety rather than the absence of platform support.
  - **Air-Gapped/Isolated:** included, and an isolated enclave increases this outcome's weight, since a vendor's cloud-hosted export capability is unavailable inside the boundary and the custom path is more often the only one.
- **Affected Components:**
  - **Virtual Machine/Server, Database Service, Self-Hosted Third-Party Application (COTS):** the niche databases, vendor appliances, and self-hosted products whose vendor supports one export path and no agent, which is what places them in this workstream rather than the platform-supported one.
  - **Backup/Archive Repository:** the protected store both the native and the custom path land their output in, rather than the service's own tenant.
  - **Network Infrastructure:** cited at the bare category because appliance configuration export reaches routing, firewall, load balancer, VPN, and DNS device classes alike.
  - **Application and Service Account Identity, First-Party/Custom Application Code:** Custom Backups' surfaces rather than the whole outcome's, since a service exporting through its own native capability needs neither a purpose-written job nor a vaulted job credential of the program's own.
- **Security Impact:** High

##### RC-1.3.1 Native Backups

- **Description:** Enable and configure each unsupported service's own backup or export capability at the frequency its tier requires, and route the output into the program's protected backup store rather than leaving it in the service's own storage.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A vendor's own retained copy held inside the vendor's own tenant shares a failure domain with the thing it protects and is not a backup against tenant deletion, account compromise, or the vendor itself, which is why the routing half of this activity matters more than the enabling half. Retention offered natively is usually shorter than the program's standard and is frequently not configurable, so the export lands where the program's own retention applies.

  Where a service offers export only through an interactive administrative action, it belongs in the custom path instead, since a backup that depends on someone remembering to click is a manual procedure with a backup-shaped name.

##### RC-1.3.2 Custom Backups

- **Description:** Build, schedule, and monitor a purpose-written export job for each in-scope service with no usable native capability, drawing its credentials from the vault and emitting an explicit success or failure signal the health monitoring can consume.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Custom jobs are the least durable component in this capability and fail in the way that is hardest to notice, breaking on a vendor API version change or a rotated credential and continuing to exit cleanly while writing nothing, which is why the emitted signal reports what was actually produced rather than that the job ran. Each job carries a named owner rather than inheriting the backup team's, because the person who understands what the exported object means is the one who can tell whether it is complete.

  The output is validated for size and structure at write time, since a zero-byte export and a successful one are the same event to a scheduler.

#### RC-1.4 OT/Legacy Configuration and Engineering Backup

- **Description:** What is worth saving on a control system is rarely a filesystem: it is the controller logic, the HMI project, the engineering workstation's program files, and the firmware version each device is actually running. Capture those through vendor-supported offline and passive methods that never write to or interrogate a device carrying live process load, archive successive versions so a configuration known to have run correctly can be identified rather than merely possessed, and agree with operations in advance how and when a restoration may take place. The capture mechanism is itself a safety consideration here, which is what separates this workstream from the two beside it.
- **NIST Control Mapping:**
  - **CP-9 (partial):** carries the execution dimension of the shared CP-9 (partial) claim for the control-system population, under the convention Backup Coverage Strategy states, and the information it conducts backups of is the system-level and configuration information the base control names rather than user data, which most of these devices do not hold.
  - **CM-2(3) (partial):** claimed as a fourth slice of the enhancement, split by artifact class from the build-artifact slice the Application domain's Registry Hygiene Report holds, the model-artifact slice the Artificial Intelligence domain's Model Registry Hygiene Report holds, and the patch-rollback slice the Application domain's Vulnerability and Patch Management outcome's Patch Testing, Staged Rollout, and Rollback activity holds, and tracked with them: the enhancement's subject is how many prior versions survive to support rollback, which is precisely what an archive of controller logic and firmware versions exists to provide.
  - **Declined:** citing CM-2(3) is not a reopening of CM-2, which the Protect pillar's Device and Infrastructure domain holds at several disjoint scopes including Secure OT/Legacy Device Baselines for this same asset class, that outcome establishing what the configuration should be while this one retains what it actually was. The asset list is read from that domain's OT/Legacy Passive Protocol-Aware Discovery rather than compiled here, and the drift signal that tells the program a captured version has diverged from the baseline is OT Baseline Configuration Drift Detection's; neither is duplicated. MA-2 is not claimed for the maintenance-window coordination, scheduling a restoration around an operational process being a safety agreement rather than the controlled maintenance that control governs.
- **Deployment Type:**
  - **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the control-system and legacy estate this workstream serves sits on the plant floor or inside an isolated enclave. Cloud is excluded because control-system equipment is never cloud-hosted, on the basis Secure OT/Legacy Device Baselines and OT/Legacy Device Identity Controls both record.
  - **Hybrid:** included because the archive these captures land in ordinarily sits outside the OT segment.
- **Affected Components:**
  - **Industrial Controller/SCADA, Legacy IT (Unpatchable, Non-Industrial):** the controller logic, HMI projects, and firmware versions these assets are actually running, which is what is worth saving on a population that rarely holds a filesystem worth capturing.
  - **Managed Endpoint (Laptop/Desktop):** listed alongside Industrial Controller/SCADA because the engineering workstation the exports are taken from is a general-purpose managed machine as well as part of the control-system estate.
  - **Backup/Archive Repository, OT/ICS Zone-Conduit Segmentation (IEC 62443):** belong to the capture and archival activities, which move a captured version across the segment boundary into the enterprise archive, and not to OT Backup Restoration Coordination with Plant Operations, whose scope is the controller and the physical process it drives.
- **Security Impact:** High

##### RC-1.4.1 Engineering Workstation/PLC Configuration Backup

- **Description:** Export controller logic, HMI projects, and engineering workstation project files through the vendor's supported offline or passive method, never through an agent or poller that writes to or queries a device carrying live process load.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** An active upload or poll against a controller is how a program discovers which of its PLCs stops responding under unexpected traffic, and discovering it during a backup is no better than discovering it during a scan, so the capture is taken from the engineering workstation's own copy or performed within an agreed window rather than opportunistically.

  The workstation matters as much as the controller it programs, because the source project that compiled the running logic frequently exists in exactly one place, and a controller's uploaded binary is not equivalent to it: the symbols, comments, and structure an engineer needs to make a change are lost in the compiled form.

  The cadence is event-driven on configuration or firmware change rather than calendar-based, since these configurations are stable for long periods and every change to one is significant.

##### RC-1.4.2 OT Asset Firmware and Configuration Version Archival

- **Description:** Retain a defined number of prior firmware and configuration versions per asset, each recorded with the date and the change that produced it, so a restoration can target a version known to have run correctly rather than the most recent one captured.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-2(3) (partial) mapping. The most recent capture is the wrong default precisely when it is needed, since the change that broke the process is the change that was captured, and an archive holding one version is a copy rather than a rollback capability.

  How many versions are kept is set from how far back a fault might plausibly have been introduced rather than from what storage happens to allow, which for a slowly changing controller estate is a small number of versions spanning a long period.

  Each version records what changed and who made it, because a list of dated binaries with no narrative forces an engineer to diff compiled logic under time pressure to find the one that was good.

##### RC-1.4.3 OT Backup Restoration Coordination with Plant Operations

- **Description:** Agree with operations, in advance and in writing, which restorations may be performed only inside a scheduled maintenance window, who may authorize one outside a window, and what state the process must be placed in before a restoration begins.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Reloading a controller mid-process can do more damage than the fault being repaired, so the authority to permit it belongs with the people accountable for the physical process rather than with the team holding the archive, which is the same allocation the Response domain's Human-in-the-Loop Containment makes for containment actions and the Identity domain's Credential Rotation via Maintenance Windows makes for credential changes.

  The agreement is written once and revisited when the process, the equipment, or the operating schedule changes, and it names the emergency path explicitly, because an agreement that only describes the planned case leaves the unplanned one to be negotiated during an outage.

  This activity is the reason the outcome's control-system deployment carries an operations dependency the other two execution workstreams do not have.

#### RC-1.5 Backup Policy Enforcement

- **Description:** Enrollment performed by hand is enrollment that stops during the first busy week, and the resource created that week is the one nobody discovers was unprotected until a restore is attempted. Express the coverage baseline as a small set of backup policy objects, each carrying a defined schedule, retention period, and capture scope for one criticality tier, and bind them to in-scope resources automatically from the resource's own tags and placement so that protection attaches at creation rather than after review. A resource that qualifies for a tier and holds no policy is a defect the binding mechanism reports rather than a state that persists quietly. The tags those rules read are the ownership and classification taxonomy the Protect pillar's Device and Infrastructure domain maintains through Resource Tagging and Ownership Strategy rather than a second tagging scheme introduced here, so an untagged resource is a gap in that outcome's taxonomy before it is a gap in this one's coverage.
- **NIST Control Mapping:**
  - **CP-9 (partial):** carries the enforcement dimension of the shared CP-9 (partial) claim, under the convention Backup Coverage Strategy states, and its boundary against Automated Backup for Supported Services is deliberate and narrow: that outcome stands up and parameterizes the jobs, while this one owns the policy object those parameters are expressed in and the mechanism that decides, without a human, which resources receive it.
  - **Declined:** CM-6(1) is not claimed: the automated management, application, and verification of configuration settings is held at several scopes by the Protect pillar's Device and Infrastructure domain for security configuration baselines, and a backup schedule is a data-protection parameter attached to a resource rather than a security setting on it. SI-12 is not claimed either, the retention and disposition schedule these policies must not undercut being the Data domain's DMP, alongside the build-artifact and model-artifact slices the Application and Artificial Intelligence domains hold.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a policy object and the rules that bind it are the same mechanism wherever the program's enrollable estate runs. Cyber-Physical System (OT/ICS) is excluded because a controller presents no policy object to bind, its schedule being agreed within the OT workstream rather than assigned to it.
- **Affected Components:**
  - **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure:** the enrollable resource classes a tier's policy attaches to at creation and is re-evaluated against continuously.
  - **Backup/Archive Repository:** the store whose retention the bound policy governs, retention period being a property of the policy object rather than of the resource it protects.
  - **Cloud Account/Subscription/Tenant Boundary:** listed because the binding rules read subscription and placement as well as tags.
  - **Infrastructure-as-Code (IaC):** listed because the policy objects and their binding rules are versioned as code alongside the job definitions the sibling outcome deploys.
- **Security Impact:** High

##### RC-1.5.1 Automated Backup Policy Assignment/Binding to In-Scope Resources

- **Description:** Bind the tier-appropriate backup policy to every in-scope resource automatically from its tags, subscription, and placement, and report as an exception any resource that matches no rule rather than leaving it silently unbound.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's CP-9 (partial) mapping and resolves the discipline tag its heading previously carried, the binding replacing a manual enrollment step that scales with the estate and is skipped exactly when the estate is growing fastest. Binding by rule rather than by explicit resource list is what makes the mechanism survive growth, and the unmatched-resource report is the part that makes it trustworthy, since a rule set that silently covers ninety percent looks identical from the console to one that covers everything.

  Assignment is enforced continuously rather than at creation only, because a resource whose tags change after provisioning changes tier without anything else happening.

##### RC-1.5.2 Backup Policy Definition and Scope/Retention Standards

- **Description:** Define the program's backup policy tiers, stating for each the schedule, retention period, and capture scope it guarantees, and record the standard in the CP as the reference the binding mechanism and the compliance monitoring both evaluate against.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Keep the tier count small enough that an engineer can hold the distinctions in mind, since three policies people can tell apart produce better placement than eleven that require a lookup, and a proliferation of near-identical tiers is usually a sign that exceptions are being granted as new policies.

  The standard states what each tier guarantees rather than what a platform happens to offer, so that a service which cannot meet its tier surfaces as a gap for the coverage strategy to disposition instead of quietly redefining the tier downward.

#### RC-1.6 Backup Health and Operations Monitoring

- **Description:** Two jobs, one failing every night and one that never ran at all, look exactly the same at the moment of recovery, and both are ordinary outcomes when nothing watches. Monitor every backup across the three workstreams for completion, duration, and failure, alert a named owner when one fails or stops reporting, verify that the copies produced are readable and uncorrupted, and surface the resulting posture where the program can see it in one place. Success reported by a backup platform is a claim about the job rather than about the copy, which is why verification is a separate activity from monitoring rather than a property of it.
- **NIST Control Mapping:**
  - **CP-9(1) (full):** claimed for testing backup information to verify media reliability and information integrity, carried by Backup Integrity/Restorability Verification with the monitoring and alerting activities supplying the detection and notification path around it; the claim is full rather than partial because nothing else in the framework tests a backup copy's soundness, and this outcome does so across all three workstreams.
  - **CA-7 (partial):** claimed for the ongoing monitoring of the program's backup and recovery measures and the security status reporting the dashboard delivers, a further subject slice alongside the identity and account-management slice AMP Compliance Verification holds, the application vulnerability slice Unified Vulnerability Dashboard holds, and the fielded-model slice Model Drift Detection and Alerting holds; the program's continuous monitoring strategy and its assessment cadence remain the Manage pillar's Continuous Monitoring Program, on the allocation the Detection domain's Platform-Native Threat Detection records.
  - **Declined:** CP-9(2) is deliberately not claimed and is reserved for Recovery Readiness's Backup Recovery Testing: that enhancement places a sampled restoration of selected system functions inside contingency plan testing, and a checksum proving a copy is readable establishes nothing about whether the system it came from can be brought back, so citing it here would put a test in the mapping that this outcome does not run.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because every workstream's output is watched on the same terms, including the OT captures, which report through the engineering path rather than a backup platform console and therefore have to be fed in deliberately, an exception recorded under the health monitoring activity.
- **Affected Components:**
  - **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure, Industrial Controller/SCADA:** the protected resource classes whose jobs and captures are watched for completion, duration, and failure across all three workstreams.
  - **Backup/Archive Repository:** Backup Integrity/Restorability Verification and Backup/DR Posture Dashboard act on the stored copies and the telemetry drawn from them rather than on each protected resource class.
  - **First-Party/Custom Application Code:** listed for the success and failure signal the unsupported workstream's purpose-written jobs emit into the health monitoring rather than for any application this outcome configures.
- **Security Impact:** High

##### RC-1.6.1 Backup Health Monitoring

- **Description:** Collect job outcome, duration, and age of last successful run for every backup across the three workstreams, and treat a job that has stopped reporting as a failure rather than as an absence of news.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The missing signal is the case naive monitoring never catches, because a console that lists failures and shows none is indistinguishable from one whose collector stopped, and age of last successful run is the single field that makes both states visible.

  OT captures are the exception this outcome's deployment scope depends on: their signal is a record of the last successful export written by the engineering path rather than a job status the backup platform emits, so it is ingested deliberately, and a program that omits it is monitoring two of its three workstreams.

  Duration is worth collecting alongside outcome, since a job whose runtime has doubled is usually the first observable sign that it will soon stop completing inside its window.

##### RC-1.6.2 Alert Configuration

- **Description:** Route each failure and stale-backup condition to the owner recorded for the affected resource, with a severity taken from its criticality tier and a defined interval after which an unacknowledged alert escalates.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Immediate (less than one sprint)
- **Supplemental Guidance:** Alerting uniformly across tiers is how a program teaches its engineers to ignore backup alerts, and the usual working shape is an immediate page for the top tier against a daily digest for everything below it. The owner is resolved through the ownership taxonomy rather than a shared distribution list, since a notice delivered to everyone is acted on by no one.

  Escalation needs a stated interval and a named recipient, because the failure worth escalating is the one nobody has looked at, and that is precisely the one no further notification of the same kind will fix.

##### RC-1.6.3 Backup Integrity/Restorability Verification

- **Description:** Run the backup platform's own integrity, checksum, and catalog verification against stored copies on a defined cycle, and treat a copy that fails as an open finding against the resource it was meant to protect rather than as a job to rerun and forget.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-9(1) (full) mapping and resolves the discipline tag its heading previously carried, the verification being a tool-driven pass across the whole copy population that no manual review could ever cover. Silent corruption is the failure this exists to catch, and it is invisible to job monitoring by construction, since the job that wrote a corrupt copy completed successfully.

  What is established here is that the copy is readable, catalogued, and internally consistent, which is a narrower claim than restorability in the operational sense: whether the system can actually be brought back from it is proven by Recovery Readiness's Backup Recovery Testing under CP-9(2), and the two are kept separate because this one runs continuously against everything while that one runs occasionally against a sample.

  A monthly cycle suits a population verified continuously in part by platforms that check each copy as it is written, and where the platform does that, the cycle covers the older copies it does not revisit.

##### RC-1.6.4 Backup/DR Posture Dashboard

- **Description:** Present job success rate, age of the last good copy against each tier's recovery point objective, and outstanding coverage gaps in one view keyed to criticality tier, and scope access to the audiences that act on it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping and resolves the discipline tag its heading previously carried. The view reports rather than determines: the recovery time and recovery point objectives it measures against are Recovery Readiness's, the results proving whether they are achievable come from that capability's testing, and the coverage-gap figures come from the sibling Backup Compliance and Coverage Monitoring, so a number that moves here traces to an owner elsewhere.

  Keying the whole view to criticality tier is what makes it readable, since an aggregate success rate of ninety-eight percent conceals whether the two percent is a lab environment or the mission system.

  Access is scoped rather than open, on the reasoning the Application domain's Dashboard Access and Stakeholder Reporting recorded, a current and accurate map of what the program cannot recover being at least as useful to an adversary as to the program. It is Level 2 because the mandatory floor is that failures are detected and acted on, which the monitoring and alerting activities satisfy without any view at all.

#### RC-1.7 Backup Compliance and Coverage Monitoring

- **Description:** Protection decays gradually, one untagged resource and one locally shortened retention setting at a time, and none of those changes announces itself. Compare what is actually protected against what the coverage baseline and the policy standard require, report every resource that qualifies for a tier and holds no policy or holds one weaker than its tier demands, and drive each finding to protection, to a documented exception, or to retirement of the resource. What is measured here is conformance to the program's own standard rather than the health of any individual job. Findings feed Backup Coverage Strategy's gap analysis, and a resource that genuinely cannot be protected leaves an accepted risk recorded through the Manage pillar's risk capabilities rather than a finding carried open indefinitely.
- **NIST Control Mapping:**
  - **CP-9 (partial):** carries the verification dimension of the shared CP-9 (partial) claim, the last of the six under the convention Backup Coverage Strategy states, and it is what turns the other five from an intention into a demonstrable state. Its boundary against Backup Health and Operations Monitoring is the question each asks: that outcome asks whether the jobs that exist are running and producing sound copies, and this one asks whether the right things have jobs at all and are retained for as long as the standard says.
  - **Declined:** CM-8 and CM-8(3) are not reopened, the inventory this reconciliation runs against being maintained by the Protect pillar's Device and Infrastructure domain through Asset Inventory and Discovery and its OT/Legacy Passive Protocol-Aware Discovery sibling, and an unprotected resource is not an unauthorized component; an asset no inventory holds is invisible here and is that domain's discovery problem rather than this outcome's. CA-7 is not claimed either, the status reporting slice for this domain being held by the sibling monitoring outcome, which reports this outcome's findings alongside its own.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because conformance is asked of everything the coverage baseline named, including populations whose evidence arrives from the engineering path rather than from a backup console.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Application/API:** cited at the parent-category level, the reconciliation running against the whole of each rather than against the narrower resource classes any single workstream reaches.
  - **AI/ML System, OT/ICS Device:** the model-artifact and control-system classes are held to the same standard as the rest, their evidence arriving from the engineering path rather than from a backup console.
- **Security Impact:** High

##### RC-1.7.1 Backup Policy/Retention Compliance Monitoring

- **Description:** Evaluate each protected resource's bound policy against the schedule, retention period, and capture scope its tier requires, and report every divergence identified by the tier it failed rather than as one undifferentiated list.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Divergence almost always arrives as a local override made for a defensible reason and never reverted, usually to shorten retention during a storage squeeze or to suspend a job during a migration, so the report names the override's author and date and gives the exception process something concrete to act on. Retention shortened below the disposition schedule the Data domain's DMP sets is a records-management finding as much as a recovery one and is routed to both.

  Reporting by failed tier rather than by count keeps the output actionable, since a hundred divergences in a development tier and one in the mission tier are not the same finding and should not appear as a number that averages them.

##### RC-1.7.2 Backup Coverage Gap Identification and Remediation

- **Description:** Reconcile the asset inventory against the set of resources holding a backup policy, open an owned item for every qualifying resource with none, and close it by binding a policy, recording an approved exception, or retiring the resource.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Three dispositions and no fourth is the whole discipline of this activity, because the state it exists to prevent is an item that stays open across reconciliation cycles while everyone assumes somebody else owns it. The reconciliation inherits the inventory's blind spots and cannot exceed them, which is why an unmanaged asset is escalated to the owning discovery outcome rather than absorbed as a backup finding nobody can close.

  A monthly cadence matches the rate at which resources are created in an active environment and is short enough that a gap is found before its first restore is needed, which is the only deadline that matters.

### RC-2 Backup Data Protection

An adversary who reaches the backup platform does not have to defeat the recovery plan, only to delete what it depends on, and ransomware operators arrived at that conclusion well before most programs did. This capability governs each copy the sibling Backup Automation and Coverage capability produces, from the moment it exists until it ages out: who may administer the backup platform and what a single compromised administrator can destroy, whether a copy obtained by whoever holds the storage account or the media is readable, whether a retention lock stands between an operator and an irreversible deletion, and whether every copy of a critical system sits in the same facility as the system itself. The key material these copies are written under is drawn from the Data domain's key management plan (KMP) rather than established here, the recovery time and recovery point objectives that set the transfer timing belong to Recovery Readiness, and the arrangements settled here are consolidated by Contingency Planning into the contingency plan (CP).

#### RC-2.1 Backup Access and Operations Security

- **Description:** The administrative path into a backup platform can destroy every copy the program keeps in a single session, which makes that console a more valuable target than most of the systems it protects. Restrict backup administration to a small set of named roles held separately from the administrators of the systems being backed up, and require a second authorization before any operation that destroys a copy or shortens the retention protecting one. Treat the platform as production infrastructure in its own right rather than as an operations tool that inherits whatever rights the platform team already carries.
- **NIST Control Mapping:**
  - **AC-6(1) (partial):** a third disjoint subject slice of an enhancement the framework already holds twice, the Device and Infrastructure domain's Security Team Visibility holding it for the security organization's authorized access to asset inventory, discovery, and tagging information and the Data domain's Secrets Vault Access Controls holding it for the vault's security functions and the key management information it stores; this slice covers authorization of the backup platform's administrative functions and of the backup catalog, which enumerates every system the program judged worth recovering and is security-relevant information on its own terms, and the three are tracked together.
  - **CP-9(7) (full):** the framework's only citation of that enhancement, Destructive Backup Operation Protection being exactly the dual authorization for the deletion or destruction of backup information the enhancement describes. It is also this capability's first and governing statement of where CP-9d is carried, the protection of the confidentiality, integrity, and availability of backup information being the element of the base the sibling Backup Automation and Coverage capability's six-way claim deliberately does not reach: that claim divides the obligation to back up defined information at a defined frequency, and none of its six outcomes protects a copy after it has been written. The allocation is stated here on first use and referred to below rather than restated: confidentiality and integrity are carried at enhancement level by Backup Data Encryption's CP-9(8), availability by Backup Immutability and Redundancy's CP-9 (partial) and its two placement enhancements, and the deliberate-destruction path by this outcome's CP-9(7).
  - **Declined:** AC-3(7) is not reopened, the program's role model belonging to the Identity domain's Privileged Access Control and Non-Privileged Access Control, and what happens here is that backup platform roles are bound to that model rather than a third one being built. IA-2(1) and IA-2(2) are not remapped here either for the multi-factor requirement Destructive Backup Operation Protection places on the same operations, that authenticator-strength policy being held by the Identity domain's User Authentication Controls, the deferral Just in Time Access and Emergency Access both record for step-up authentication.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a backup platform presents an administrative plane and a catalog worth defending wherever the program operates, an isolated enclave included, where the same small set of named roles administers the copies from inside the boundary.
  - **Cyber-Physical System (OT/ICS):** omitted. A controller presents no backup administration plane; the OT captures are governed here as content of the enterprise archive they land in, which OT/Legacy Configuration and Engineering Backup records as sitting outside the OT segment.
- **Affected Components:**
  - **Backup/Archive Repository:** the platform whose administrative roles, job configuration, retention settings, and catalog are what both activities act on.
  - **Privileged Access Management:** the destructive roles are elevated into and approved through the program's privileged access machinery rather than held as standing membership on the platform itself.
  - **Virtual Machine/Server, Self-Hosted Third-Party Application (COTS):** a self-operated backup product is a program-managed server and a COTS application in its own right, which is where the installation-time local administrative account Access Control Configuration hunts for lives.
- **Security Impact:** High

##### RC-2.1.1 Access Control Configuration

- **Description:** Define the backup platform's administrative roles at the least privilege each duty needs, keep the role that manages jobs separate from the role that can delete copies or shorten retention, and bind every one of them to identities the Identity domain issues rather than to accounts local to the platform.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6(1) (partial) mapping. The separation that does the work is between the backup administrator and the administrator of the system being backed up, because an adversary holding both has no obstacle left: the account that encrypts the production database is then also the account that removes the copy of it.

  Backup platforms are unusually prone to a local administrative account created during installation and never retired, and an account that survives the identity platform's own outage is exactly the one an adversary prefers, so enumerating and removing those is part of this activity rather than an afterthought to it.

  Elevation into the destructive roles runs through the Identity domain's Just in Time Access rather than through standing membership, which is the relationship the heading annotation records.

##### RC-2.1.2 Destructive Backup Operation Protection

- **Description:** Require a second named authorizer and a re-assertion of multi-factor authentication before any operation that deletes a backup copy, shortens a retention period, disables a job, or removes an immutability lock, and record every such request with both identities whether or not it was approved.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-9(7) (full) mapping, and the dual-authorization and step-up mechanisms its heading previously carried as a parenthetical now sit in the Description. The set of protected operations is worth enumerating rather than left to the platform's default, since the action that empties a program's recovery position is rarely a deletion: it is a retention period edited down to a day, after which the copies remove themselves and nothing destructive ever appears in a log.

  The second authorizer has to be someone who could refuse, which means an approver from outside the backup team wherever the platform allows one, and a denied request is recorded as carefully as an approved one because a rejected deletion is a detection signal.

  Where the platform offers no native dual authorization, the compensating arrangement is that the destructive permission is not held standing at all and is elevated into under the Identity domain's Just in Time Access with an approver in the path.

#### RC-2.2 Backup Data Encryption

- **Description:** A backup is a complete and portable copy of a system's data with none of that system's access controls attached to it, sitting on storage that is usually far less defended than its source. Encrypt every copy in transit to the backup store and at rest within it under the algorithms and key strengths the Data domain's approved cryptographic baseline permits, and hold the keys under program control so that a copy separated from the program's key infrastructure yields nothing. What this outcome owns is the encryption of the backup copy and the lifecycle of the keys specific to it; the standards, key infrastructure, and escrow arrangements it applies are the Data domain's.
- **NIST Control Mapping:**
  - **CP-9(8) (full):** the framework's only citation of that enhancement, whose subject, implementing cryptographic mechanisms to prevent the unauthorized disclosure and modification of backup information, is precisely this outcome's; it carries the confidentiality and integrity elements of the capability-wide CP-9d allocation Backup Access and Operations Security states.
  - **Declined:** SC-28 and SC-28(1) are deliberately not reopened, the Data domain's Default Data at Rest Encryption being the framework's single holder of the SC-28 base for the storage tier and the holder of one of four tracked SC-28(1) slices; what happens here is that the backup store is brought under those existing standards rather than a second at-rest encryption regime being defined for it. SC-12 is likewise not reopened by the key lifecycle activity, that control being divided among the Data domain's Encryption Key Ownership and Control, Key Management Policies and Infrastructure, and Key Lifecycle Automation and consolidating into the KMP, whose own guidance names this capability as a consumer of the key material it governs rather than as a further claimant; this is the pattern the sibling capability's Custom Backups activity used for its vaulted credentials.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every copy is written under the Data domain's approved cryptographic baseline wherever it is produced and stored, an isolated enclave's copies included.
  - **Cyber-Physical System (OT/ICS):** omitted. Fielded controllers expose no encryption capability to configure and hold no key material the program provisions, the exclusion the Data domain records across its cryptographic outcomes, and the OT captures are encrypted as content of the enterprise archive rather than on the device.
- **Affected Components:**
  - **Backup/Archive Repository:** the store whose in-transit and at-rest encryption Encryption Configuration sets, and against whose stored copies the property is verified.
  - **Cryptographic Hardware/HSM:** Backup Encryption Key Lifecycle Management's surface, the keys protecting backup data being registered, rotated, and escrowed through the program's key management service.
  - **First-Party/Custom Application Code:** Encryption Configuration's surface, listed for the purpose-written export jobs whose output is the one most often written in the clear.
  - **Self-Hosted Model:** trained models and checkpoints the program holds itself are among the copies this outcome protects, the population Backup Coverage Strategy brought into scope, while the dataset snapshots alongside them are covered as object storage under the sibling capability's jobs.
- **Security Impact:** High

##### RC-2.2.1 Encryption Configuration

- **Description:** Enable encryption in transit to the backup store and at rest within it for every job across the three backup workstreams, selecting the algorithms and key strengths the Data domain's approved cryptographic baseline permits rather than accepting the backup platform's defaults.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the disclosure-prevention half of the outcome's CP-9(8) (full) mapping. Encryption performed by the backup platform under a key the platform manages for itself defends against a stolen disk and against very little else, which is why the customer-managed-key decision the Data domain's Encryption Key Ownership and Control already made is applied here rather than taken again.

  The unsupported workstream is where this is most often missed, since a native export or a purpose-written job frequently writes its output in the clear and relies on the destination store, leaving a copy staged on a jump host or a working share that was never covered at all.

  Verify the property against the stored copy rather than against the job definition, because a platform reporting encryption enabled may still hold older copies written before it was.

##### RC-2.2.2 Backup Encryption Key Lifecycle Management

- **Description:** Register the keys protecting backup data in the program's key management service, set their rotation cadence against the longest retention period any copy under them carries, and record the escrow and recovery arrangement for each in the KMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the key-material half of the outcome's CP-9(8) (full) mapping and opens no SC-12 claim of its own, drawing generation, rotation, distribution, and destruction from the Data domain's Key Lifecycle Automation and its escrow arrangements from that outcome's Key Escrow and Recovery Procedures, which names this activity by name as a consumer rather than a parallel escrow.

  What is specific to backups is the distance between a key's rotation cadence and the retention of the data it protects: a copy kept for seven years has to stay decryptable across every rotation of its key for those seven years, which makes key destruction the single operation most capable of quietly voiding a program's whole recovery position.

  The recovery direction deserves a test of its own, since a program whose key material is reachable only from the system it is trying to restore holds an encrypted archive rather than a backup, and that is sharpest in an air-gapped enclave where the key service and the backup store commonly sit inside the same boundary as everything they protect.

#### RC-2.3 Backup Immutability and Redundancy

- **Description:** Two properties decide whether a copy survives the event it exists for: that nothing, including a fully privileged account, can delete or alter it before its retention expires, and that it does not share a failure domain with the system it protects. Configure write-once retention on the backup store for the period each criticality tier requires, and keep a copy of each critical system in a facility or region that no single event can take out alongside the primary, transferring it within a window the recovery point objective can tolerate. Encryption without immutability still leaves an adversary the option of destroying what they cannot read.
- **NIST Control Mapping:**
  - **CP-9 (partial):** claimed for the availability element of CP-9d, a disjoint slice of the base rather than a seventh share of the six-way claim the sibling Backup Automation and Coverage capability tracks jointly: those six divide the obligation to back up defined information at a defined frequency, none of them reaches the requirement that the copy still exist when it is called for, and no enhancement in the CP-9 family describes a write-once retention lock. The wider allocation is the one Backup Access and Operations Security states for this capability.
  - **CP-9(3) (full):** the storage of backup copies in a facility not collocated with the operational system, which is the placement dimension of Geographic Redundancy.
  - **CP-9(5) (full):** the transfer of backup information to that alternate location within a period and at a rate consistent with the recovery time and recovery point objectives, the transit dimension of the same activity and disjoint from the placement CP-9(3) covers.
  - **Declined:** CP-9(7) is deliberately not claimed a second time by Immutability Configuration despite the surface parallel: that enhancement requires two authorized individuals to approve a deletion, while immutability retires the approval question by making the operation impossible, and citing dual authorization for a mechanism that authorizes nobody would misdescribe what an assessor would find, the same reasoning the Data domain's Secrets Vault Protection and Monitoring applied when it declined to force a plausible-sounding identifier onto its own Secrets Vault Deletion Protection activity. CP-6 is not claimed by either placement enhancement: establishing the alternate storage site, its agreements, and its accessibility belongs to Recovery Readiness's Alternate Site and Telecommunications Readiness, and what is claimed here is the disposition of backup copies with respect to a site that outcome establishes. CP-9(6) is deliberately not claimed anywhere in this capability, notwithstanding the sibling capability's guidance reserving it here: its subject is a redundant secondary system, not collocated with the primary, that can be activated without loss of information or disruption to operations, which is a live standby capable of resuming the mission rather than a second copy of stored data, and it belongs with Recovery Readiness's Disaster Recovery Capabilities. Claiming it against the geographic placement of copies would put a failover capability into the mapping that no activity in this capability builds.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the retention lock and the second, separately located copy are both properties the storage these environments provide can be configured to hold.
  - **Air-Gapped/Isolated:** retained, and the environment where this outcome is hardest, separation there being a second isolated facility or a rotation of offline media rather than a replication target reached over a network, an exception the redundancy activity records.
  - **Cyber-Physical System (OT/ICS):** omitted. A controller offers no retention lock and takes part in no replication, its captures being locked and replicated as content of the enterprise archive instead.
- **Affected Components:**
  - **Backup/Archive Repository:** the store the write-once retention policy is set on and the copies replicate from, the surface both activities act against.
  - **Removable Media:** Geographic Redundancy's rather than Immutability Configuration's, covering the offline rotation an air-gapped enclave substitutes for replication.
  - **Private Connectivity/Dedicated Circuit:** also Geographic Redundancy's, being the path a replicated copy travels between facilities.
  - **Cloud Account/Subscription/Tenant Boundary:** a secondary sharing one tenant and one set of administrative credentials with the primary fails the separation test whatever its physical distance.
- **Security Impact:** High

##### RC-2.3.1 Immutability Configuration

- **Description:** Lock stored copies under a write-once, read-many retention policy for the period each criticality tier requires, choosing the platform's compliance-mode lock over a governance-mode lock the account that set it can also release, and confirm that no administrative role retains a path to shorten or remove it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-9 (partial) mapping. The governance-versus-compliance distinction is the whole substance of the configuration rather than a vendor detail, on the reasoning the Detection domain's Audit Log Integrity Protection records for the audit repository: a lock a sufficiently privileged account can shorten is a policy, and the account that matters is the one the adversary already holds.

  The cost of immutability arrives later rather than at configuration time, since a locked copy cannot be removed to reclaim storage, to satisfy a records-disposition request, or to undo a mistaken write, which makes the lock period a decision to take with the Data domain's DMP open rather than set to the longest value the platform offers.

  Prove the property by attempting a deletion with a privileged account against a test scope rather than by reading the configuration back, because the setting and the effective permission disagree more often than anyone expects.

##### RC-2.3.2 Geographic Redundancy

- **Description:** Replicate a copy of each critical system's backup to a facility or region far enough from the primary that no single fire, flood, power event, or regional platform outage reaches both, and set the transfer window so the secondary copy is never staler than the recovery point objective its tier was assigned.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-9(3) (full) and CP-9(5) (full) mappings, placement satisfying the first and transfer timing the second. Separation is a question about shared failure domains rather than about distance, and a second availability zone inside one region, a second rack in one building, and a second subscription under one tenant and one set of administrative credentials each fail it for a different reason; the credential case is the one that catches programs whose physical separation is genuinely adequate.

  Egress and secondary-storage charges are where this activity's recurring cost sits, and a program that meets them unprepared usually responds by quietly narrowing what replicates, so the scope stays fixed against the coverage baseline's tiers rather than against the bill.

  Applicability is narrowest in an air-gapped enclave, where the secondary copy travels as offline media under the Data domain's Media Protection Policy and Procedures on a rotation schedule and the achievable recovery point is bounded by that rotation rather than by a transfer rate, which is the exception the outcome's Deployment Type records.

### RC-3 Recovery Readiness

A copy is not a recovery, and the distance between the two is measured in hours the mission does not have. This capability fixes the recovery time and recovery point objectives that every backup frequency, retention period, and replication window in the two capabilities before it was sized against, then spends the rest of its effort establishing that those figures are achievable rather than aspirational: restoring from real copies on a defined cycle, failing systems and sites over in a full-scale exercise, standing up the alternate site and the telecommunications a recovery would actually run from, and keeping current the manual procedures for the disruptions no failover answers. The mission consequence the objectives are derived from comes from the Manage pillar's Business Impact Analysis (BIA), and the criticality tiers used throughout are the ones the coverage baseline already assigned rather than a third rating on a third scale. What is not owned here is the plan document: the objectives, procedures, exercise results, and site arrangements this capability produces are consolidated by the sibling Contingency Planning capability into the contingency plan (CP), which holds the CP-1 and CP-2 obligations no outcome below claims.

#### RC-3.1 Recovery Objective Definition (RTO/RPO)

- **Description:** Every backup frequency and replication window the program has already set encodes an assumption about how much downtime and how much redone work the mission can absorb, and in most programs that assumption has never been written down anywhere it can be argued with. Set a recovery time objective and a recovery point objective for each system and data criticality tier, derived from mission consequence rather than from what the current tooling happens to deliver, and publish them as the figures the backup, replication, and failover designs are all measured against. Hold each figure against what recovery testing actually achieved, so that what the program publishes describes its capability rather than its preference.
- **NIST Control Mapping:**
  - **CP-2(3) (full):** the enhancement's subject is the resumption of essential mission and business functions within a defined time period of contingency plan activation, which is the recovery time objective stated in the catalog's own words; it is claimed here rather than by the Contingency Planning capability because the enhancement's substance is the time period itself, which is determined here, while the plan section recording it belongs there.
  - **CP-9 (partial):** Rev 5 offers no counterpart enhancement whose subject is the recovery point objective: that value appears only as a parameter inside CP-9a through CP-9c, CP-6(2), CP-9(5), and CP-10(4), each held by an outcome that consumes it rather than sets it. The base is therefore claimed as a further disjoint slice, alongside the six-way execution claim the sibling Backup Automation and Coverage capability's Backup Coverage Strategy states and the availability slice Backup Data Protection's Backup Immutability and Redundancy holds: those seven divide the obligation to back up defined information at a frequency consistent with the recovery time and recovery point objectives, and none of them establishes the objective that frequency is meant to be consistent with. The base is the maximum available specificity for that half rather than a failure to look for an enhancement.
  - **Declined:** CP-2(8) is deliberately not claimed even though tiering by criticality is nominally its subject, the Response domain's Asset Criticality and Business Impact Assessment having already declined it on the ground that one shared asset register should serve both determinations and having reserved it for the capability that owns the CP; the tiers used here are read from that register rather than rated again.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** an objective is owed to every tier the coverage baseline named, wherever the systems and data in that tier happen to run.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API:** the surfaces the tiered systems and data occupy, each of which carries a published recovery time and recovery point figure the backup, replication, and failover designs are measured against.
  - **AI/ML System, OT/ICS Device:** named explicitly because they are the two populations most often left without an objective, the trained models a program would otherwise have to retrain and the control systems whose tolerable downtime is a safety question rather than a service-level one.
- **Security Impact:** High

##### RC-3.1.1 RTO/RPO Determination per System/Data Criticality Tier

- **Description:** Derive a recovery time objective and a recovery point objective for each criticality tier from the mission consequence the Manage pillar's BIA established, and record both figures per tier in the CP as the reference the backup frequencies, replication windows, and failover designs are all built against.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-2(3) (full) and CP-9 (partial) mappings. Objectives are set per tier rather than per system, both because a per-system figure is unmaintainable across an estate that changes weekly and because the tier is the unit the backup policy standard and the failover design already work in.

  Deriving the figures from consequence rather than from current capability is the discipline that makes them useful, since an objective read off what the platform delivers today is a description of the status quo that no engineering decision can ever fail.

  Where the enterprise BIA has not yet reached a mission process, state the objective this activity needs together with the assumption behind it and let the BIA confirm or revise it on arrival, so the program carries one figure under review instead of two that disagree.

  A requested objective of zero on either axis is a request for a continuously replicated standby and is priced as one, because an RTO approaching zero is satisfied by architecture rather than by backups.

##### RC-3.1.2 RTO/RPO Validation against Actual Recovery Test Results

- **Description:** Compare each tier's published objective against the elapsed time and data loss the restoration tests and disaster recovery exercises actually produced, and close the difference either with a funded engineering change or with a revised objective, recording which was chosen and who approved it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the verification side of the outcome's CP-2(3) (full) mapping, and it is what keeps the published figures from becoming a statement of preference that every design document cites and no test has ever met. Two dispositions and no third is the whole of the discipline: invest until the measured result meets the objective, or lower the objective and accept the resulting exposure through the Manage pillar's risk capabilities.

  A gap that has been measured, recorded, and left unowned is worse than one nobody looked for, since it leaves the program holding a document that promises recovery in four hours beside evidence that it took nineteen.

  The measurements come from Backup Recovery Testing and Disaster Recovery Capabilities rather than being taken again here, and a revised figure propagates back to the frequencies and transfer windows the two preceding capabilities set and to the age-of-last-good-copy comparison their Backup/DR Posture Dashboard renders.

#### RC-3.2 Backup Recovery Testing

- **Description:** Job success tells the program that something was written and an integrity check tells it the something is readable, but neither establishes that an engineer holding only the written procedure can turn it back into a running system inside the tier's recovery time. Restore from real stored copies on a defined cycle against a sample drawn across all three backup workstreams, measure the elapsed time and the data actually lost, and compare both against the objective that tier carries. Count a restoration that succeeded because someone improvised around a missing procedure step as a failure of the test, since recording it as a pass is how a program arrives at an outage holding a procedure nobody can follow.
- **NIST Control Mapping:**
  - **CP-9(2) (full):** the framework's only citation of that enhancement, which the sibling Backup Automation and Coverage capability's Backup Health and Operations Monitoring reserved for this outcome by name: the enhancement places a sample of backup information in the restoration of selected system functions inside contingency plan testing, and that is this outcome element for element. The boundary against the CP-9(1) claim that outcome holds is the one it recorded from its own side, a checksum establishing that a copy is readable and this outcome establishing that a system can be brought back from it.
  - **CP-4 (partial):** claimed as one of three slices of the base divided by test scope and method, this one covering component-level restoration testing while the sibling Disaster Recovery Capabilities covers the other two, the full-scale system and site exercise and the discussion-based CP Tabletop Exercise Facilitation; the three are tracked jointly, none is independently sufficient, and the split exists because CP-9(2) places its sampled restoration inside contingency plan testing rather than beside it, so leaving CP-4 wholly with the sibling outcome would leave a contingency plan test running here that no CP-4 claim reached.
  - **Declined:** CP-4(1) and CP-4(2) are held by that sibling outcome and are not divided here. CP-10 is not claimed, the Response domain's Recovery and Return-to-Operations Validation having recorded CP-2 and CP-10 as reserved for the capability that owns the CP and its restoration procedures.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every workstream's output is tested on the same terms, a restoration being proved against the stored copy wherever that copy was written.
  - **Cyber-Physical System (OT/ICS):** listed, but the narrower case: control-system restorations are performed against spare hardware or inside a window agreed under the sibling capability's OT Backup Restoration Coordination with Plant Operations rather than against a device carrying live process load, an exception the validation activity records.
- **Affected Components:**
  - **Compute, Storage/Database, Application/API:** the surfaces a sampled restoration is performed against and measured on, the test being scoped to bringing a system back to service rather than to reading a file.
  - **Identity Platform:** reached because a restoration that cannot proceed without the identity platform is not a tested recovery path, so the prerequisite is inside the test's scope rather than assumed available.
  - **AI/ML System:** the model artifacts and serving stack are restored and timed on the same terms as any other tier, a retrainable model being the population whose restoration is least often rehearsed.
  - **OT/ICS Device:** included on the narrower terms the Deployment Type records, its restorations proved against spare hardware or inside an agreed window rather than against a device carrying live process load.
- **Security Impact:** High

##### RC-3.2.1 Recovery Testing Strategy

- **Description:** Define which systems are restore-tested, on what cadence, from which copy population, and against what success criterion, rotating the sample so that every tier and each of the three workstreams is reached across a full cycle, and record the schedule in the CP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the scoping and cadence dimension of the outcome's CP-4 (partial) mapping. Sampling design is what decides whether the test schedule means anything, because a sample chosen for convenience converges on the same well-understood database every quarter and leaves the SaaS export and the controller archive untested for years.

  The success criterion is stated in advance and in the units the objectives use, elapsed time to service and data actually lost, since a test with no stated criterion is passed by any restoration that eventually finishes.

  Scope the test to include the prerequisites rather than the copy alone: a restoration that cannot proceed without the identity platform, the key management service, or the network path that the same disruption would have taken down is not a tested recovery path, and that dependency is better discovered on a schedule than during the event.

##### RC-3.2.2 Recovery Procedure Validation

- **Description:** Execute the sampled restoration using only the written procedure, record the elapsed time and the data lost against the tier's objectives, and raise every improvised step as a defect against the procedure rather than repairing it in the moment and moving on.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-9(2) (full) mapping and the execution half of its CP-4 (partial) mapping. Who performs the restoration is part of the test rather than a staffing detail, because a procedure exercised by its own author demonstrates the author's memory, and the person available at three in the morning is rarely that author.

  Restore into an isolated environment rather than over the running system, both so a failed test damages nothing and so the recovered copy can be compared against the original before anything is trusted.

  Results are handed to RTO/RPO Validation against Actual Recovery Test Results as measurements rather than as assurances, and the control-system population is the exception the outcome's Deployment Type records, its restorations performed on spare hardware or inside an agreed maintenance window under the sibling capability's operations agreement.

#### RC-3.3 Disaster Recovery Capabilities

- **Description:** Bringing one system back from a copy and standing the mission back up somewhere else are different problems, and only the second is answered by a disaster recovery capability. Maintain a secondary instance of each mission-critical system, sited away from the primary and kept current enough to be activated without losing information or interrupting operations, and exercise that activation on a graduated cycle: a discussion-based walkthrough of the CP run cheaply and often, and a full-scale system-and-site exercise run less often at far higher cost. What each exercise produces is a list of things that do not work, and its value is realized only when each of them is driven to a tracked change in a procedure, an architecture, or the CP.
- **NIST Control Mapping:**
  - **CP-4 (partial):** claimed as a three-way split of the base divided by test scope and method: this outcome holds two of the three slices, the full-scale system-and-site method carried by Full-Scale Disaster Recovery/Failover Exercise and the discussion-based method carried by CP Tabletop Exercise Facilitation, with the sibling Backup Recovery Testing holding the third, component-level restoration slice; the three are tracked jointly on the reasoning that outcome states.
  - **CP-4(1) (full):** coordinating contingency plan testing with the organizational elements responsible for related plans, which closes a loop the Response domain opened from the other side: Incident Preparation's Incident Response Plan Testing and Exercises claimed IR-3(2) for coordinating incident response testing with the contingency and disaster recovery owners and recorded that the contingency side of the same relationship was the CP family's to claim once this capability was populated. It is claimed here rather than by Contingency Planning because CP-2(1) covers coordination during plan development while CP-4(1) covers coordination of testing, and the testing is run here.
  - **CP-4(2) (full):** testing the plan at the alternate processing site, both to familiarize contingency personnel with the facility and to evaluate its ability to support contingency operations, the site itself being established by the sibling Alternate Site and Telecommunications Readiness and exercised by this outcome.
  - **CP-9(6) (full):** claimed here on the reclaim the sibling Backup Data Protection capability's Backup Immutability and Redundancy recorded when it declined the enhancement and named this outcome: its subject is a redundant secondary system, not collocated with the primary, that can be activated without loss of information or disruption to operations, which is a standby capable of resuming the mission rather than a second copy of stored data. The enhancement's verb is maintaining, so the standing secondary sits in this outcome's Description as the capability both activities presuppose, while the exercise activity demonstrates the clause about activation without loss or disruption, which is the only element of the enhancement an assessor can observe rather than be told.
  - **Declined:** CP-4(3) and CP-4(5) are deliberately not claimed: automated contingency testing and deliberate self-inflicted disruption describe mechanisms this outcome does not build, its exercise being human-led on the same basis the Response domain declined IR-3(1), and a program that later adds automated failover verification or fault injection would open those enhancements rather than stretch this exercise to cover them. CP-4(4) was withdrawn in SP 800-53 Rev 5 and folded into CP-10, and is not available to cite. CP-10 is likewise not claimed, on the reservation recorded by Recovery and Return-to-Operations Validation.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** a secondary instance sited away from the primary, and the graduated exercise that activates it, apply to every mission-critical system wherever it runs.
  - **Cyber-Physical System (OT/ICS):** listed with the qualification the exercise activity records, a control-system segment being exercised in simulator or discussion form rather than by failing a live process over.
  - **Air-Gapped/Isolated:** the secondary is a second accredited facility rather than a second region, which makes the exercise the most expensive one the program runs and the one most often deferred.
- **Affected Components:**
  - **Compute, Storage/Database, Network Infrastructure, Application/API:** cited at the bare category because a standby capable of resuming the mission reproduces those surfaces whole.
  - **Directory/Platform Core Infrastructure:** narrower than the identity platform as a whole, what is stood up secondary being the directory and platform core rather than every identity service built on it.
  - **Industrial Controller/SCADA:** reached in simulator or discussion form by the two exercise activities rather than by a live failover.
- **Security Impact:** High

##### RC-3.3.1 Full-Scale Disaster Recovery/Failover Exercise

- **Description:** Fail the mission-critical systems over to their secondary instances at the alternate site under exercise conditions, operate the mission from there for a defined period, then fail back, recording the actual time to service and the data lost against each tier's objectives.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-4 (partial), CP-4(1) (full), and CP-4(2) (full) mappings and the demonstration clause of its CP-9(6) (full) mapping. Failback is the half most often cut for time and the half that most often fails, because the changes made at the secondary while the mission ran there have to return to the primary and nothing was designed to move in that direction.

  Running the exercise from the alternate site with the people who would actually staff it, rather than driving the failover from the primary console, is precisely what CP-4(2) asks for, and it is where the mundane obstacles surface: the badge that does not open the door, the workstation image that has no mission application on it, the license bound to a hostname that no longer exists.

  Bring the owners of the plans a real event would run alongside into the exercise, including incident response and the external service providers the failover depends on, which is the coordination CP-4(1) requires and the mirror of the invitation the Response domain's functional exercise extends in the opposite direction.

  A control-system segment is exercised in simulator or discussion form rather than by live failover, the same limit that domain places on its own functional exercise and that the sibling capability's operations agreement places on OT restorations.

##### RC-3.3.2 CP Tabletop Exercise Facilitation

- **Description:** Facilitate a discussion-based walkthrough of the CP against a realistic disruption scenario that exercises who holds authority to declare activation, the sequence in which systems and sites are restored, and the handoffs and communication paths between roles, without failing over any live system, and capture as a finding every decision the group could not reach.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries one of the outcome's two locally-held CP-4 (partial) slices, the discussion-based method, distinct from Full-Scale Disaster Recovery/Failover Exercise's full-scale system-and-site method and from the sibling Backup Recovery Testing's component-level restoration method; all three are tracked jointly on the reasoning the outcome's NIST Control Mapping CP-4 (partial) sub-bullet states. Its purpose is the graduated, cheap-to-expensive exercise pattern NIST SP 800-84 describes and that the Response domain already applies to the IRP through Incident Response Plan Testing and Exercises' Tabletop Exercise Planning and Facilitation: a discussion-based rehearsal run often and at low cost ahead of, and between cycles of, the full-scale exercise's expensive annual run.

  The scenario is worked against the CP itself rather than against any one system, testing who holds the authority to declare activation, the order in which systems and sites are brought back, and the handoffs and communication paths between the roles that would carry each step, all of which a full-scale exercise also tests but only once a year and only after the harder mechanical failures have already consumed the room's attention.

  CP-4(1) is not claimed here, Full-Scale Disaster Recovery/Failover Exercise already holding it in full for coordinating testing with the owners of related plans; inviting those owners into this activity's scenario is good practice but is not a second claim on an enhancement already fully held. A control-system segment is walked through in discussion form on the same basis the full-scale exercise reserves for it, which for this activity is not an exception but the whole of its method.

##### RC-3.3.3 DR Exercise Findings Remediation and Plan Update

- **Description:** Log every defect either exercise exposed against the procedure, architecture element, or CP section responsible for it, assign an owner and a due date to each, and close them before that exercise's next cycle rather than carrying them forward as known limitations.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review-and-corrective-action clause of the outcome's CP-4 (partial) mapping, which obliges the program not merely to test but to review the results and initiate corrective action, and an exercise report filed without owned items satisfies the first half of that obligation and none of the second.

  The Response domain runs a structurally similar loop in Exercise Findings and Plan Update Tracking, and the two are kept apart because they run over different exercises, feed different plans, and are closed by different owners; merging them would put recovery defects in front of a response team with no authority to fix them.

  Findings route by what they change rather than all into the CP: a missed objective goes to RTO/RPO Validation against Actual Recovery Test Results, a site or circuit deficiency to Alternate Site and Telecommunications Readiness, and a broken restoration step to Backup Recovery Testing's procedures. The cadence is event-driven on each exercise rather than annual, since the useful deadline is the next exercise and a finding that survives to meet itself again has become a program characteristic.

#### RC-3.4 Alternate Site and Telecommunications Readiness

- **Description:** A recovery plan naming a site nobody has contracted for, walked through, or provisioned bandwidth to is a diagram rather than a capability. Designate the alternate processing and work sites the program would operate from, put the agreements, equipment, access, and controls in place so the site can carry essential mission functions inside the tier's recovery time, and provision telecommunications to it over paths and providers that do not fail together with the primary. Verify that capacity, protection, and priority of service at the alternate are equivalent to the primary rather than nominally present, because the difference is discovered on the day it cannot be fixed.
- **NIST Control Mapping:**
  - **CP-2(2) (full):** capacity planning covering information processing, telecommunications, and environmental support during contingency operations, which sits at outcome level rather than under either activity because the question spans both.
  - **CP-6 (full):** the alternate storage site and the agreements permitting storage and retrieval of backup information, taken on the reservation the sibling Backup Data Protection capability's Backup Immutability and Redundancy recorded when it took CP-9(3) and CP-9(5) for the placement and transfer of copies and stated that establishing the site, its agreements, and its accessibility belongs here.
  - **CP-6(1) (full):** separation of the alternate storage site from the primary.
  - **CP-6(2) (full):** configuring the storage site so recovery operations can meet the recovery time and recovery point objectives; the boundary against CP-9(5) is direction of travel, that enhancement fixing how quickly copies reach the site and this one asking whether the site can serve them back inside the recovery time.
  - **CP-6(3) (full):** the accessibility analysis for the storage site and the mitigations against an area-wide disruption.
  - **CP-7 (full):** the alternate processing site, the agreements permitting transfer and resumption of essential functions within a defined period, the equipment and supplies made available there, and controls equivalent to the primary's. That equivalent-controls clause means the Protect pillar's controls apply at the alternate exactly as at the primary and are not restated here, which is the single most common gap in a real failover: a site that can run the mission under a security posture the program would never have accredited.
  - **CP-7(1) (full):** separation of the alternate processing site from the primary.
  - **CP-7(2) (full):** accessibility of the processing site under the disruptions that would make it necessary.
  - **CP-7(3) (full):** priority-of-service provisions written into the site agreements.
  - **CP-7(4) (full):** preparing the site to be used as the operational site rather than merely reserved.
  - **CP-8 (full):** the alternate telecommunications service supporting essential mission and business functions.
  - **CP-8(1) (full):** priority-of-service provisions in the telecommunications agreements.
  - **CP-8(2) (full):** elimination of single points of failure across the paths.
  - **CP-8(3) (full):** separation of the primary and alternate providers.
  - **CP-8(4) (full):** the providers' own contingency plans, claimed as the telecommunications-specific case of coordination with external providers because it is a requirement written into an agreement this outcome negotiates.
  - **CP-8(5) (full):** the periodic test of the alternate service, which is a circuit-level failover distinct from the site-level exercise the sibling Disaster Recovery Capabilities runs.
  - **Declined:** CP-7(6) is not claimed, planning for circumstances that preclude a return to the primary site being a plan element the Contingency Planning capability owns. CP-2(6) and CP-2(7) are likewise not claimed, the plan for transferring functions to the alternate sites and coordination with external providers generally being plan elements that capability owns. PE-17 is not claimed for the alternate work site, physical and facility security being the Program Security Officer's discipline and outside the FSSDF's scope on the basis the Identity domain's Physical and Logical Access Convergence records; what is owned here is the site's designation, agreements, and readiness to carry the mission rather than the physical protections applied within it.
- **Deployment Type:**
  - **Cloud:** the alternate is a second region under a separate failure and administrative domain, and a second availability zone does not satisfy CP-6(1) or CP-7(1) for the reasons the sibling capability records for its replication targets.
  - **On-Premises, Hybrid:** the environment changes what an alternate site is rather than whether one is needed, and here it is a second facility whose power, carrier footprint, and administrative boundary are not the primary's.
  - **Cyber-Physical System (OT/ICS):** the alternate is an alternate control room or a backup engineering workstation capable of operating the process.
  - **Air-Gapped/Isolated:** the alternate is a second accredited facility with no commercial carrier between them, which is what the telecommunications obligations have to be read against.
- **Affected Components:**
  - **Compute, Storage/Database, Application/API:** the surfaces the alternate has to carry for essential mission functions to run there rather than merely be planned for.
  - **Directory/Platform Core Infrastructure:** cited rather than the identity platform whole, what the site must be able to stand up being the directory and platform core the essential functions authenticate against.
  - **Network Infrastructure:** stays at the bare category because the site needs the whole connectivity stack rebuilt at it, not the alternate circuit alone.
  - **Managed Endpoint (Laptop/Desktop):** Alternate Processing/Work Site Designation and Agreement's surface, the workstation images, licenses, and access staged so the work site can be operated from rather than arranged at, and is not touched by the telecommunications activity.
  - **Industrial Controller/SCADA:** the alternate control room or backup engineering workstation a control-system program would operate the process from.
- **Security Impact:** High

##### RC-3.4.1 Alternate Processing/Work Site Designation and Agreement

- **Description:** Select and contract the alternate processing and work sites with priority-of-service provisions and a stated activation window, stage the equipment, connectivity, capacity, and access the essential functions require so that operations can begin there rather than be arranged there, and analyze what would render the site unreachable during an area-wide event.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Long-term (6+ months)
- **Supplemental Guidance:** This activity carries the outcome's CP-6, CP-6(1), CP-6(2), CP-6(3), CP-7, CP-7(1), CP-7(2), CP-7(3), and CP-7(4) mappings and the processing and environmental portion of its CP-2(2) mapping. Separation is a shared-failure-domain question rather than a mileage figure, and the domains that matter are the power grid, the flood plain, the carrier's regional footprint, the cloud provider's control plane, and the administrative credentials that reach both sites.

  How ready the site is kept is the decision the whole activity turns on, because a cold site cannot meet a short recovery time objective and pairing one with an aggressive figure is the most common internal contradiction in a contingency plan; where the two disagree, one of them is wrong and the disagreement belongs in front of the AO rather than in the plan.

  The accessibility analysis is about people as much as equipment, since the event that closes the primary facility often closes the roads to the alternate at the same time, and the mitigation is usually a staffing arrangement rather than an engineering one.

  Preparation for use extends to the things nobody inventories: workstation images carrying the mission applications, licenses not bound to primary-site hostnames, and credentials that resolve when the primary identity platform is the thing that is down.

##### RC-3.4.2 Alternate Telecommunications Service Agreement and Redundancy

- **Description:** Contract an alternate telecommunications service sized for the essential functions, confirm that its physical path, carrier, and building entry share no failure domain with the primary, require both providers to hold their own contingency plans, and fail production traffic onto the alternate on a defined cycle to prove it carries the load.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Long-term (6+ months)
- **Supplemental Guidance:** This activity carries the outcome's CP-8, CP-8(1), CP-8(2), CP-8(3), CP-8(4), and CP-8(5) mappings and the telecommunications portion of its CP-2(2) mapping. Diversity purchased is not diversity delivered, and the finding waiting in most programs is that two contracted carriers resell capacity on one fiber, or that both circuits enter the building through a single conduit, so the separation is verified against circuit path and facility records rather than against the order form and is re-verified after any provider merger or grooming change.

  Priority-of-service provisions have to exist in the contract before the event rather than be requested during it, and a program eligible for a national priority telecommunications assignment enrolls in advance, since the queue forms exactly when the service is needed.

  The failover test is what separates a redundant path from a second invoice: an alternate circuit never carrying production traffic is untested at the routing, the firewall policy, and the bandwidth at once.

  In an air-gapped enclave the obligation applies to the transport between the primary and alternate facilities rather than to a commercial carrier service, and where no such transport exists the alternate path is physical movement of media under the Data domain's Media Protection Policy and Procedures, with the achievable recovery point bounded by that courier schedule.

#### RC-3.5 Manual/Fail-Safe Operational Fallback Readiness

- **Description:** Some disruptions have no failover to invoke: the alternate site is down as well, the automation itself is the fault, or the safest state for a physical process is a person at the panel. Document how each critical mission process runs without the systems that normally carry it, train the people who would have to run it that way, and settle in advance the conditions that trigger the fallback and the role authorized to call it. Degraded operation nobody has practiced is a paragraph in a plan, and the moment it is needed is the worst available moment to find out which steps were never written down.
- **NIST Control Mapping:**
  - **CP-2(5) (full):** the continuance of essential mission and business functions with little or no loss of operational continuity, sustained until full restoration at the primary site, which is exactly what manual and degraded-mode operation exists to provide; it is claimed here rather than by the Contingency Planning capability on the same boundary Recovery Objective Definition (RTO/RPO) draws for CP-2(3), the enhancement's substance being the operating capability itself while the plan section describing it belongs with the CP.
  - **CP-3 (full):** contingency training provided to personnel consistent with their assigned roles, within a defined period of assuming the role, when system changes require it, and at a defined frequency thereafter, with the training content reviewed and updated on its own cycle.
  - **CP-3(1) (full):** the simulated events the degraded-mode drills supply.
  - **Declined:** CP-3(2) is not claimed, its subject being mechanisms drawn from operations to make a constructed training environment more realistic, and the drills here run against the operational procedures themselves; a program that stands up a control-system simulator or a mission rehearsal environment for training would open it rather than absorb it into these drills. IR-4(3) is not reopened or extended even though the Response domain's Human-in-the-Loop Containment uses closely related fallback-to-manual and orderly-degradation language under it: what that outcome governs is a security containment action taken against a specific asset class during an incident, while this outcome governs the mission continuing through any disruption, most of which are not security events at all; the two meet where an operator drops a process to manual, and the division is that the decision to isolate is that outcome's while the procedure the operator then works from is this one's. CP-13 is claimed partial by the Identity domain's Emergency Access break-glass path rather than by the operational fallback governed here, that outcome supplying the alternative means of satisfying the access-control security function when the primary identity platform is unavailable.
- **Deployment Type:**
  - **Cloud:** included because the outage of a cloud-hosted mission application is answered by a process fallback rather than by anything the program can fail over on its own.
  - **On-Premises, Hybrid, Air-Gapped/Isolated:** every critical mission process carried by a system that can be lost needs a documented, practiced way of running without it.
  - **Cyber-Physical System (OT/ICS):** the most concrete case and the one with a safety dimension, the safest state for a physical process sometimes being a person at the panel rather than any automated response.
- **Affected Components:**
  - **Compute:** stays at the bare category because a fallback is invoked by the loss of whatever carries the process, in any compute form and often without the program knowing which one failed.
  - **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the narrower application surfaces, what a manual procedure substitutes for being the mission application the work is performed in, not the pipeline, contract, or client-side code around it.
  - **Managed Endpoint (Laptop/Desktop):** the workstation the work is normally performed at, and the surface the hand-captured inputs and substitute approvals stand in for when it or what it reaches is unavailable.
  - **Industrial Controller/SCADA:** the process equipment an operator falls back to running by hand, and the population whose degraded mode is defined jointly with the operations authority.
- **Security Impact:** High

##### RC-3.5.1 Manual Operational Procedure Documentation

- **Description:** Write, for each mission-critical process, the procedure that carries it without its supporting systems, naming the inputs to be captured by hand, the approvals that substitute for automated ones, the limits of what can be done in that mode, and the reconciliation that returns the manual record to the system when it comes back.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the documentation half of the outcome's CP-2(5) (full) mapping. Reconciliation on return is the step most often omitted and the one that decides whether the outage leaves a data-integrity problem behind it, because a week of hand-recorded transactions that never rejoin the system of record is a reconstruction project rather than a recovery.

  Each procedure states how long its mode can be sustained, since staffing a manual process for one shift and for three weeks are different commitments and only the first is usually what anyone imagined.

  The procedure is authored by the people who perform the work rather than by a continuity team writing about them, and it is held in a form reachable while the systems are down: a procedure that exists only in the wiki the outage took offline does not exist. Where the process is a physical one, the degraded mode is defined jointly with the operations authority, on the same allocation the sibling capability's OT Backup Restoration Coordination with Plant Operations makes.

##### RC-3.5.2 Fail-Safe/Degraded-Mode Operational Training and Drills

- **Description:** Train every person holding a contingency role in the manual and degraded-mode procedures within a defined period of taking that role, refresh the training on the program's cycle and whenever the procedure or the underlying system changes, and run drills that exercise the procedures under simulated disruption conditions.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CP-3 (full) and CP-3(1) (full) mappings. The timing element is the part programs quietly drop: training is owed within a defined period of someone assuming the role, not at whenever the annual cycle next comes around, and a contingency role filled in March by a person trained in the following January is unfilled for ten months.

  The drill is what distinguishes this from a briefing, and its scenarios are drawn from the disruptions the program has actually seen or credibly faces rather than from the ones easiest to stage. Training content is reviewed after each drill and after any real activation, so that what is taught tracks what the procedure now says.

  In a control-system environment the drill runs under the operations authority inside an agreed window or on a simulator, the same constraint the domain applies to live containment and to OT restoration.

##### RC-3.5.3 Fallback Trigger Criteria and Activation Authority Definition

- **Description:** Fix the observable conditions that place a process into its manual or degraded mode, name the role authorized to declare the fallback and the role authorized to end it, and record both in the CP so that the decision is not improvised by whoever noticed the outage first.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the activation half of the outcome's CP-2(5) (full) mapping. Criteria are written as conditions someone can observe, an outage exceeding a stated duration or a system returning results that fail a stated sanity check, rather than as judgments about severity, because a threshold expressed as a judgment is argued about during the event it was meant to resolve.

  Naming the authority to return to normal operations matters more than naming the authority to leave it: the decision to resume automated processing on a system that has just been restored carries the risk of re-entering the fault, and it is the decision most likely to be made by default when the pressure to look recovered is highest.

  Where the trigger is a security incident, this activity states which of the Response domain's severity levels invoke a fallback rather than defining a second declaration path beside that domain's, and where the process is a physical one, the authority sits with the operations authority accountable for it, the allocation Human-in-the-Loop Containment and OT Backup Restoration Coordination with Plant Operations both record.

### RC-4 Contingency Planning

A determination nobody can find during the outage was not really made, and the three capabilities before this one have produced an estate's worth of them: what gets copied and how often, how those copies are kept beyond an adversary's reach, what recovery time and recovery point each tier is owed, which procedures were tested and what they actually achieved, where the alternate site and its circuits are, and how the mission runs by hand when nothing fails over. This capability gathers that record into the contingency plan (CP), the document an operator works from during a disruption and an assessor reads afterward, and keeps it current through approval, distribution, and a revision cycle fed by every exercise, test, and change of estate the domain generates. Almost nothing is decided here for the first time: what the capability owns is the plan itself, the coordination with related plan owners and external providers a recovery depends on, and the restoration and reconstitution sequence no single sibling outcome was positioned to set.

#### RC-4.1 Contingency Plan (CP)

- **Description:** A disruption in progress is the worst available moment to discover that the restoration order was never agreed, that the contingency contact list predates two reorganizations, or that the alternate site agreement says nothing about who declares it activated. Author the contingency plan (CP) as the Recovery domain's governing plan-type deliverable, consolidating the essential mission functions and the critical assets supporting them, the recovery objectives and restoration priorities per tier, the contingency roles and their contact information, the coverage baseline and backup policy standard, the tested restoration procedures and manual fallbacks with the conditions that trigger them, the alternate storage, processing, and telecommunications arrangements and the terms for transferring functions to them, the coordination with related plans and external service providers, and the circumstances under which the program would not return to the primary site at all. Approve it, distribute it to the contingency personnel and organizational elements it names, hold it under the marking and access restriction its content requires, and revise it as the determinations feeding it change: it is where every outcome in this domain that recorded a figure, a schedule, or a procedure in the CP has been depositing it.
- **NIST Control Mapping:**
  - **CP-1 (partial):** claimed partial on the reasoning the Data domain's Key Management Plan (KMP) records for SC-1, the Identity domain's Account Management Plan (AMP) for AC-1, and the IRP for IR-1: this outcome operationalizes the contingency-specific procedures slice while the family-level policy hierarchy sits with the Manage pillar's Security Policy Framework, and CP-1's dissemination and review clauses run alongside the CP-2 clauses in the second and third activities rather than in an activity of their own. CP-1 has no enhancements in Rev 5, so the base is already the maximum available specificity.
  - **CP-2 (full):** claimed full on the reasoning the Response domain's Incident Response Plan (IRP) recorded for IR-8, and the comparison is worth making explicitly because the two controls are not shaped alike: IR-8's subject is the plan and nothing beyond it, and its single enhancement is scoped to breaches involving personally identifiable information, so the full claim there met no competing claimant, whereas CP-2 carries seven live enhancements in SP 800-53 Rev 5, CP-2(4) having been withdrawn into CP-2(3), and three of them are already held by sibling outcomes: CP-2(2) by Alternate Site and Telecommunications Readiness for capacity planning, CP-2(3) by Recovery Objective Definition (RTO/RPO) for the resumption time period, and CP-2(5) by Manual/Fail-Safe Operational Fallback Readiness for continued operation until restoration. That division is a reason to state the base claim carefully rather than a reason to weaken it, because an enhancement adds an element to the plan rather than removing one from the base, and each of those three outcomes recorded from its own side that what it holds is the determination while the plan section carrying it belongs here. The base's own clauses are performed end to end by the three activities below: development and authoring produce the plan and the elements CP-2a.1 through CP-2a.6 enumerate, together with the coordination with incident handling activities CP-2c requires and the protection from unauthorized disclosure and modification CP-2h requires; review and approval satisfy CP-2a.7 and the distribution obligation in CP-2b; and periodic review and revision satisfy CP-2d through CP-2g, including the incorporation of lessons learned from testing, training, and real activations back into contingency testing and training. What CP-2a enumerates the plan consolidates rather than originates, each contributing outcome naming its deferral from its own side: from Backup Automation and Coverage, Backup Scope/Coverage Requirements Definition records the coverage baseline and Backup Policy Definition and Scope/Retention Standards records the tier schedule, retention period, and capture scope; from Backup Data Protection, the storage placement, immutability, and geographic separation arrangements that capability settles are consolidated here rather than restated there; and from Recovery Readiness, RTO/RPO Determination per System/Data Criticality Tier records both objectives per tier, Recovery Testing Strategy records the restore-test schedule and success criteria, Manual Operational Procedure Documentation supplies the degraded-mode procedures, Fallback Trigger Criteria and Activation Authority Definition records the conditions that invoke them and the roles that declare and end the fallback, Alternate Site and Telecommunications Readiness supplies the site, agreement, and circuit arrangements, and DR Exercise Findings Remediation and Plan Update drives exercise defects to named plan sections. CP-2c is also where the boundary against the IRP sits, the one that outcome states from its side, the IRP governing response to an adversary and the CP governing restoration of the mission: its mirror is the IR-4 slice Recovery and Return-to-Operations Validation holds for coordinating incident handling with contingency planning, that outcome deciding whether a restoration may begin and this domain performing it under the plan written here.
  - **CP-2(1) (full):** claimed for coordinating contingency plan development with the organizational elements responsible for related plans, on the boundary Disaster Recovery Capabilities drew when it took CP-4(1): coordination during plan development is claimed here and coordination of testing is claimed there, because the testing is run there.
  - **CP-2(6) (full), CP-2(7) (full):** claimed for the plan elements covering transfer of essential functions to the alternate processing and storage sites and coordination with external service providers, both reserved here by Alternate Site and Telecommunications Readiness, which negotiates the agreements those elements describe and claimed only the telecommunications-specific provider case, CP-8(4), because that one is a requirement written into an agreement it signs; CP-2(6) is distinct from the CP-2(5) claim Manual/Fail-Safe Operational Fallback Readiness holds, since CP-2(5) plans for continuity by whatever means remain available while CP-2(6) plans for the continuity obtained specifically by moving the functions to the alternate sites.
  - **CP-2(8) (full):** claimed for identifying the critical system assets supporting essential mission and business functions, and claiming it here closes the framework's longest-running deferral: the Response domain's Asset Criticality and Business Impact Assessment declined it and named the capability that owns the CP, and this domain's Backup Coverage Strategy and Recovery Objective Definition (RTO/RPO) each declined it again on the same ground, that one shared asset register should serve both the response and the availability determinations rather than two scales that disagree. What is claimed is accordingly the identification recorded in the plan, read from that register and from the Manage pillar's Business Impact Analysis (BIA), not a fourth rating of the same assets on a fourth scale.
  - **CP-7(6) (full):** claimed for planning and preparing for circumstances that preclude a return to the primary site, reserved here by Alternate Site and Telecommunications Readiness, and it is the plan element most often missing outright, a program that has planned its failover having rarely planned for never failing back.
  - **CP-10 (full):** claimed full at the base on the reservation Recovery and Return-to-Operations Validation recorded when it declined the CP family and named this capability as owning the CP and its restoration procedures, repeated from the Recovery side by Backup Recovery Testing. The control obliges the program to provide for the recovery and reconstitution of the system to a known state within a period consistent with the recovery time and recovery point objectives, and provide for is a planning verb: the mechanisms that perform the restoration are built across the domain's other three capabilities, none of which claimed the control, and what stays unperformed until this document exists is the definition of the known state, the priority and sequence in which systems return, and the reconstitution steps that carry a restored system from running back to fully operational. A partial claim would leave a share of the base sitting with outcomes that have already refused it by name, which serves an assessor worse than a full claim on the document all of them point at.
  - **Declined:** CP-10(4) is held three times in the Protect pillar, twice by the Artificial Intelligence domain for component-level restoration of a model-serving path and once by the Application domain's Application Rollback, Progressive Delivery, and Feature Flag Governance for restoration of a fielded application release, and is not reopened here. CP-10(2) and CP-10(6) stay unclaimed on the same ground that domain gave when it declined them: transaction recovery and the protection of components used for recovery and reconstitution describe implemented mechanisms rather than planning work, and this outcome implements neither. The nearest work to CP-10(6) is the sibling Backup Data Protection capability's access, encryption, and immutability outcomes, which discharge that protection for backup data through the CP-9 enhancements written specifically for it, so a program wanting the enhancement cited would open it there rather than stretch a plan-authoring outcome over it; CP-10(1), CP-10(3), and CP-10(5) were withdrawn in Rev 5 and are not available to cite.
- **Deployment Type:**
  - **Cloud, On-Premises, Hybrid:** the plan covers whatever the coverage baseline named, so it is authored, approved, and kept current wherever the program's estate operates.
  - **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the OT fallback procedures and the air-gapped alternate facility are content that exists in the plan for no other reason.
- **Affected Components:**
  - **Compute, Storage/Database, Identity Platform, Network Infrastructure, Endpoint/Workstation, Application/API:** every component class the coverage baseline named carries a recovery objective, a restoration priority, and a procedure recorded in the plan, so no asset class the program fields sits outside it.
  - **AI/ML System:** the trained models and dataset snapshots the Artificial Intelligence domain holds are a recovery population with a restoration priority of their own.
  - **OT/ICS Device:** the manual fallback procedures and the plant operations authority that runs them exist in the plan for this class alone.
- **Security Impact:** High rather than the Moderate its Respond-domain counterpart carries, on the baseline-compliance clause of the rating scale: CP-2 is drawn into every categorization tier's baseline, and no determination this domain made is assessable, or reachable during the disruption it was made for, without the document that records it.

##### RC-4.1.1 CP Development and Authoring

- **Description:** Consolidate the coverage baseline, recovery objectives and restoration priorities, critical assets and the essential functions they support, tested restoration procedures, manual fallbacks, alternate site, telecommunications, and external provider arrangements the domain's other capabilities produced, and the known-state definition and reconstitution criteria that validate a restored system before it returns to normal operations, into a single contingency plan, and mark, store, and restrict access to it at the level its content requires.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the plan-development clauses of the outcome's CP-2 (full) mapping, CP-2a.1 through CP-2a.6 together with CP-2c and CP-2h, and its CP-2(1), CP-2(6), CP-2(7), CP-2(8), CP-7(6), and CP-10 (full) mappings, plus the procedures half of its CP-1 (partial) mapping. Marking, storage, and access restriction appear in the Description rather than being assumed because CP-2h is an obligation in its own right and this is a document worth obtaining: it names where the standby sits, how long the mission can run degraded, which assets are critical, and which systems come back first.

  Coordination under CP-2(1) happens while the plan is being written rather than after it is issued, and the elements to bring in are the ones whose own plans a real event would activate alongside this one, the incident response plan owner, the organization's continuity of operations and occupant emergency plans, the alternate site operator, the plant operations authority for any control-system segment, and the external service providers CP-2(7) covers.

  The restoration priority and sequence that CP-10 turns on is the element most often left implicit, and it is a mission decision rather than an engineering one: settle the order with the mission owners in advance, since every owner believes their system is first and that argument is unwinnable while the outage is running. The One-Time issuance produced here is thereafter kept current by CP Periodic Review and Revision.

##### RC-4.1.2 CP Review and Approval

- **Description:** Circulate the drafted CP to the stakeholders who would have to execute it, secure formal approval from the accountable authority, and put a current copy in the hands of every person, organizational element, and external party the plan assumes will act on it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries CP-2a.7 and CP-2b of the outcome's mapping and the dissemination clause of its CP-1 (partial) mapping. Distribution shares the activity with approval because the two fail separately, and programs that would never skip the approval routinely stop there.

  The CP's distribution list also reaches further than most: the alternate site operator, the telecommunications provider, and the plant operations authority all hold roles in it, and each needs the portion naming them, extracted and marked appropriately rather than withheld because the whole document cannot be released to them.

  Copies have to be reachable while the systems are down, the same constraint Manual Operational Procedure Documentation records for its procedures and the one an intranet-only distribution quietly fails. Approval also fixes the review frequency CP-2d requires, and CP Periodic Review and Revision runs on that cadence rather than choosing one of its own.

##### RC-4.1.3 CP Periodic Review and Revision

- **Description:** Revisit the CP on the cadence its approval fixed, revise it for changes to the organization, the systems it covers, or the environment of operation and for problems encountered during its execution or testing, and communicate each revision to everyone holding a copy.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries CP-2d through CP-2g of the outcome's mapping and the review clause of its CP-1 (partial) mapping, and it supersedes the One-Time issuance CP Development and Authoring produced. CP-2f is the clause most often dropped, since a plan revised without telling the holders of the previous version leaves stale copies in circulation at exactly the sites and providers least able to notice that a newer one exists.

  CP-2g routes what was learned back into contingency testing and training rather than only into the plan text, so a finding that a procedure could not be followed belongs in Recovery Testing Strategy's next sample and in the scenarios Fail-Safe/Degraded-Mode Operational Training and Drills runs, not only in a revised paragraph.

  Annual review is the floor and is rarely what actually triggers a revision: DR Exercise Findings Remediation and Plan Update, RTO/RPO Validation against Actual Recovery Test Results, and the procedure defects Recovery Procedure Validation raises all aim tracked items at named plan sections, and a system that has just entered the coverage baseline carries no restoration priority until someone revises the plan to give it one.
