# DE: Detection

Detection turns the Protect pillar's defensive posture into active situational awareness by collecting telemetry and surfacing indicators of compromise as they emerge. The domain spans intelligent detection systems, comprehensive logging, and the SIEM platform that ties them together. First, intelligent detection systems provide the analytic layer. This includes platform-native and correlated detection, XDR, adversary emulation and detection validation, threat hunting, deception technology, user and entity behavior analytics, network and OT intrusion detection, and identity threat detection. Second, comprehensive logging establishes the underlying evidence base across infrastructure, identity, application, network, and OT or legacy sources, so that detections rest on complete and consistent data. Third, the SIEM platform centralizes that data, applies correlation and detection rules, and enforces retention and time synchronization so events can be reconstructed accurately. Together, these capabilities ensure that anomalies are seen early, attributed to the right entities, and preserved for the response actions that follow.

## DE-1: Intelligent Detection Systems

Intelligent Detection Systems is the analytic layer named in the Detection domain's opening. It covers the platforms, detection content, and analyst practice that turn collected telemetry into findings a responder can act on. Its scope spans the detection services the program's own platforms already provide, the adversary emulation that proves those detections actually fire, cross-source correlation and threat intelligence enrichment, hypothesis-driven hunting, deception, behavioral analytics over users and entities, network and OT intrusion detection, and identity threat detection. This capability owns the analysis and the content behind it. However, the evidence those analytics read belongs to Comprehensive Logging, and the platform they run on belongs to SIEM Platform.

### DE-1.1: Platform-Native Threat Detection

**Description:** Every cloud platform, operating system, and managed service the program runs on ships with a detection service its provider already operates and updates, so a program that leaves those services switched off is paying for detection it never turned on. Enable the native detection services across the program's accounts, subscriptions, and platforms, and tune their findings against the environment they are watching. Then assess what they do and do not cover against the techniques the program expects to face, close the gaps that assessment exposes, and hold the resulting alert stream to a quality analysts will still read six months in. This outcome establishes the detection floor the rest of the capability builds on, rather than the correlation and analytics layered above it.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed at the base as an independent claim scoped to the provider-native detection service layer: Platform-Native Detection Service Enablement and Tuning stands the monitoring capability up across the program's platforms, and Detection Capability Review with Addressing Detection Gaps establishes and maintains the monitoring objectives the base control's first part requires detection to be performed in accordance with. The scope is disjoint from the several SI-4 base claims the Protect pillar already holds at the secrets-exposure, endpoint, network-infrastructure, resolution, data-service, application, and ML surfaces, none of which observes what a cloud or platform provider's own detection service reports about the control plane and managed services it operates.
- **SI-4(2) (partial):** claimed for the near-real-time automated analysis those managed services perform, a slice alongside Identity Platform Threat Detection and Hardening's identity-platform slice, Third-Party Application and SaaS Access Governance's SaaS slice, and Database and Storage Threat Detection's data-service slice, split from each by the event class analyzed: this claim covers the platform control plane, workload, and managed-service events the provider's own detection engine reasons over.
- **Declined:** SI-4(1) is deliberately not claimed, the system-wide intrusion detection obligation being held by the Network and Environment domain's IDPS outcome, and SI-4(24) is left to the sibling Correlated Threat Detection and Analytics outcome, which owns the program-wide indicator lifecycle these services consume. No CA-7 claim is opened: the program's continuous monitoring strategy and its assessment cadence are the Manage pillar's Continuous Monitoring Program, and what Detection Capability Review contributes is a technical coverage assessment feeding it rather than a competing obligation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the platforms, operating systems, and managed services the program runs ship a provider-operated detection service in each of these environments, and enablement and tuning is performed per account, subscription, and platform instance wherever they sit.
- **Cyber-Physical System (OT/ICS):** omitted. Control-system equipment ships no provider-operated detection service of this kind; OT observation runs through the Network and Environment domain's passive path and is correlated by the sibling Network/OT Intrusion and Anomaly Detection outcome.

**Affected Components:**

- **Compute:** the workload estate whose runtime findings the provider's native detection services raise.
- **Database Service, Object/File Storage:** the managed data services whose provider-operated detection is enabled and tuned alongside the compute surface.
- **Directory/Platform Core Infrastructure:** the platform control plane whose activity the native detection engines reason over.

**Security Impact:** Moderate, since correlated threat detection and the SIEM still reason over the same telemetry when native detection services are switched off, though with less provider-maintained content.

#### DE-1.1.1: Platform-Native Detection Service Enablement and Tuning

**Description:** Enable the detection service each cloud platform, operating system, and managed service provides across every account, subscription, and platform instance in the program's footprint, and tune each service's severity thresholds and suppression rules to the environment it is watching.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the deploy-the-monitoring-capability dimension of the outcome's SI-4 (partial) mapping and the whole of its SI-4(2) (partial) mapping, the provider's engine being the automated mechanism performing the analysis.

Enablement is per account and per subscription rather than per organization, because the account created outside the landing zone is reliably the one the service was never turned on in, which makes coverage a property to be verified rather than assumed.

It is not tagged Automate because it is ongoing provider-operated runtime detection rather than a pipeline-integrated gate replacing a manual review step, matching how the framework treats EDR sensor deployment.

#### DE-1.1.2: Detection Capability Review

**Description:** Assess what the enabled detection services actually cover against the adversary techniques the program's threat model names, and record the covered, partially covered, and uncovered techniques as the standing statement of detection coverage.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the monitoring-objectives dimension of the outcome's SI-4 (partial) mapping, the control obliging detection to be performed in accordance with objectives an organization has actually stated rather than inherited from a vendor's defaults.

Coverage is assessed against a technique taxonomy the program commits to and keeps, because a review that changes its frame of reference each cycle produces findings that cannot be compared to the last one. A claim of coverage is worth only what the sibling Adversary Emulation and Detection Validation outcome's testing says it is, so the review records which entries are asserted from documentation and which have been demonstrated.

#### DE-1.1.3: Addressing Detection Gaps

**Description:** Assign an owner and a closure path to each uncovered technique the review identifies, choosing for each whether the gap is closed by a custom rule, an additional telemetry source, a new detection product, or a documented acceptance.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the remaining monitoring-objectives dimension of the outcome's SI-4 (partial) mapping, the objectives being met rather than merely stated only when what they exclude is deliberately dispositioned.

Most closures land as custom detection content, which is authored through the sibling Correlated Threat Detection and Analytics outcome's Custom XDR/Platform-Native Detection Rule Creation rather than built here; what this activity owns is the decision and the ownership. A gap the program accepts rather than closes is dispositioned through the Manage pillar's Plan of Action and Milestones (POA&M) capability, so that an accepted detection gap is visible in the same place as every other accepted risk.

#### DE-1.1.4: Alert Quality Optimization

**Description:** Measure the true-positive rate, duplication, and analyst disposition time of each detection service's alert stream, and suppress, merge, or re-tier the rules whose output is not worth the attention it consumes.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Alert quality is a control rather than an operational nicety, because a queue an analyst has learned to close without reading is indistinguishable from a detection that was never enabled, and that is the failure mode this activity exists to prevent.

Suppression decisions are recorded in the CMP with the reason and an expiry, since a suppression written for a one-time migration and never revisited is how a real detection quietly disappears. It is Level 1 rather than an optimization tier because the mandatory detections above depend on being read.

#### DE-1.1.5: Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard

**Description:** Build the dashboard that renders the program's detection coverage against the MITRE ATT&CK matrix, showing per technique which detections exist, which have been validated by emulation, and which remain uncovered.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The dashboard is what makes the review's output usable to someone who is not running it, which is why it is the capability's designated Visualize instance and why the validated state is rendered distinctly from the asserted one.

It reads the emulation results the sibling Adversary Emulation and Detection Validation outcome produces rather than restating them, so a technique moves from covered to validated only when something has actually executed against it.

It carries no independent control citation, presenting the coverage the outcome's other activities establish rather than adding a detection obligation of its own.

### DE-1.2: Adversary Emulation and Detection Validation

**Description:** A detection rule that has never fired against the technique it was written for is an assumption, and the program learns which of its assumptions were wrong either in an exercise it designed or in an intrusion it did not. Field a breach and attack simulation platform that executes known techniques continuously against the fielded environment, and run scoped adversary emulation campaigns that reproduce the tradecraft of the actors the program's threat model names. Additionally, coordinate the purple team sessions in which emulators and defenders work the same timeline together, and carry every detection failure the exercises expose through to a fixed detection rather than a report. Success is measured in detections that fired, not in techniques that were run, and a finding that cannot be closed within the program's remediation timeframes is carried as a POA&M item through the Manage pillar rather than left to age inside an exercise report.

**NIST Control Mapping:**

- **CA-8(2) (full):** claimed here by prior reservation: the Application domain's Penetration Testing outcome, which holds CA-8 (full) and CA-8(1) (partial), states explicitly that it does not claim CA-8(2) because a red team exercise is an adversary-emulation campaign measuring detection and response and therefore the Operate pillar's subject rather than a scheduled assessment of an application. This outcome is that subject, and its four activities map onto the enhancement completely: the emulation and purple team activities are the simulated adversary attempts the enhancement names, the exercise planning establishes the rules of engagement it requires them to run under, and the findings activity is what turns the result into a change. The two outcomes are complementary rather than overlapping, penetration testing asking whether a system can be compromised and this outcome asking whether the program would see it happening.
- **Declined:** CA-2(2) is deliberately not claimed for the simulation platform even though the enhancement's selection list names security instrumentation and automated security test cases: the CA-2 assessment apparatus belongs to the Manage pillar, split between the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and the Compliance domain's Control Assessment Scheduling and Annual Security Review, which together own the program's formal assessment obligations, and this outcome would otherwise stand up a second assessment program beside it. RA-10 is likewise not claimed, hunting being the sibling Enterprise Threat Hunting Program's, and no SI-4 claim is opened, since nothing here monitors the system: the emulation exercises the monitoring the rest of the capability performs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** emulation campaigns and simulation agents are run against the environment the program has actually fielded, wherever it operates it, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted. Executing adversary techniques against a live process network risks producing the safety consequence the detection exists to prevent; where a program requires OT-scoped validation, it is run against a representative test bench under the asset owners' rules rather than against the operating plant.

**Affected Components:**

- **Compute, Device/Workstation:** the hosts the simulation platform's agents execute their technique library on and the workstations emulated tradecraft moves through.
- **Identity Platform:** the credential theft, privilege escalation, and persistence techniques a campaign reproduces are exercised against it.
- **Network Infrastructure:** lateral movement and command-and-control techniques are executed across it to establish whether the network detections fire.
- **Application/API:** application-layer techniques are executed against the fielded services to establish whether the detections over them fire.

**Security Impact:** Moderate

#### DE-1.2.1: Breach and Attack Simulation Platform Deployment

**Description:** Deploy a breach and attack simulation platform with agents in the environments the program actually runs, and schedule it to execute its technique library continuously so each detection is exercised on a cadence rather than at an annual event.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is tagged Automate as the one exception in this outcome, on the framework's substance-based test: the platform is a tool-driven check executing at volume and on a schedule, replacing a manual validation of each detection that no team performs at this frequency, which is the same reasoning that tags Vulnerability Scanning and Passive Network Baseline Profiling. The exclusion the framework applies to penetration testing and red teaming holds for this outcome's other three activities, which are human-led exercises rather than tool-driven checks.

Technique selection is bounded by what is safe to execute against a production environment, and destructive techniques are either simulated in a non-executing mode or confined to a test environment; a platform configured without that boundary becomes the outage it was fielded to prevent.

It is Level 3 because continuous automated validation sits above the mandatory detection floor, the emulation exercises below being the minimum way a program learns whether its detections work.

#### DE-1.2.2: Adversary Emulation Exercise Planning and Execution

**Description:** Scope each emulation campaign to the tradecraft of a specific actor the program's threat model names, agree the rules of engagement and the safety stops with the system owners, and execute the campaign end to end while recording which actions produced a detection and which did not.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the core of the outcome's CA-8(2) (full) mapping, the simulated adversary attempt conducted under agreed rules of engagement. Emulating a named actor rather than a generic attacker is what makes the result actionable, because a campaign built from that actor's documented tradecraft tests the detections the program would actually need against the threat it actually faces.

The record that matters is the one kept minute by minute during execution, since reconstructing afterward which action should have alerted and did not is guesswork once the telemetry window has rolled. It is not tagged Automate for the reason the framework excludes human-led assessment work generally.

#### DE-1.2.3: Purple Team Exercise Coordination

**Description:** Run the emulation with the detection engineers in the room and the timeline shared, so a technique that fails to alert is diagnosed and the rule rewritten within the session rather than months later.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the collaborative dimension of the outcome's CA-8(2) (full) mapping and is what converts an emulation from a score into an improvement, the enhancement's value lying in what changes afterward rather than in the campaign having been conducted.

Purple team sessions are deliberately not a substitute for the unannounced campaign above, which measures the program as it actually operates rather than as it operates when it knows it is being watched; a program running only purple team sessions has optimized for a cooperative adversary. It is not tagged Automate on the same human-led basis as its sibling exercise activities.

#### DE-1.2.4: Detection Efficacy Findings and Remediation Tracking

**Description:** Convert each missed or late detection into a tracked item carrying an owner, the technique that produced it, and a remediation date, and close it only after the technique has been re-executed and the detection observed to fire.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the corrective-action dimension of the outcome's CA-8(2) (full) mapping, on the same reading the Application domain's Penetration Testing outcome applies to CA-8: the control is satisfied by what the program does with the result rather than by having run the exercise.

Closure by re-execution rather than by assertion is the whole mechanism, since a detection rule written in response to a finding is itself an untested assumption until the technique is run against it again.

Results feed the sibling Platform-Native Threat Detection outcome's coverage review and its dashboard, which is where a validated detection is distinguished from an asserted one.

### DE-1.3: Correlated Threat Detection and Analytics

**Description:** An intrusion presents itself to each single-source detector as one unremarkable event, such as a login here, a process there, or a connection somewhere else, and those events become a campaign only when read against each other and against what is known about the actor. Bring the program's security telemetry into one analytic surface, stand up the unified detection and correlation platform that reasons across it, and author the custom detection content the program's own environment and threat model require. Additionally, attach threat intelligence context to alerts as they are raised, manage the indicator lifecycle that feeds every detection platform, and deploy all of that content through a version-controlled pipeline rather than a console. This outcome owns the correlation analytics and the detection content, while the platform they execute on and its retention, integrity, and time-synchronization mechanics belong to the sibling SIEM Platform capability.

**NIST Control Mapping:**

- **SI-4(16) (partial):** claimed for Security Telemetry Centralization and Unified XDR Platform Deployment, which together correlate the information the program's monitoring tools produce across the endpoint, network, identity, cloud, data-service, and OT surfaces; this is the second slice of the enhancement, the first being the Artificial Intelligence domain's Production Abuse Monitoring, whose guidance records that the residual across a program's whole monitoring estate belongs to the Operate pillar and is not absorbed into its ML-serving-scoped claim. The claim remains partial because the platform mechanics that carry it, the data-source connections, correlation rule configuration, retention, and audit-log integrity, are the sibling SIEM Platform capability's, and because that capability holds the SI-4(12) alerting residual the same ML outcome reserved.
- **SI-4(24) (partial):** claimed for Indicator of Compromise (IOC) Feed Management as the program-wide indicator lifecycle, disjoint by scope from the Device and Infrastructure domain's Endpoint Detection, whose Custom File Indicators and Custom Network Indicators activities hold the enhancement for the custom indicators deployed to the EDR platform specifically; this claim covers the discovery, collection, aging, and distribution of indicators to every detection platform the program operates, and it is the mechanism through which the vendor feed the Network and Environment domain's DNS Advanced Protection consumes is actually managed.
- **SI-5 (partial):** claimed for Threat Intelligence Enrichment and Indicator of Compromise (IOC) Feed Management, the receipt of threat-actor, campaign, and indicator intelligence and its internal dissemination into detection content; the Device and Infrastructure domain's Vulnerability and Patch Management holds the other slice for vulnerability advisories and security directives, and its guidance states that the internal generation and dissemination of alerts and advisories are the Operate pillar's, which this claim takes up at the detection-engineering layer.
- **Declined:** SI-5(1) is not claimed, since what is broadcast here is machine-readable detection content to detection platforms rather than advisory information to personnel. PM-16 is deliberately not claimed: the strategic threat awareness program is the Manage pillar's Threat Intelligence capability, whose own heading annotates it as the strategic and program layer complementing these two operational activities and whose Indicator Hand-Off to Operate Pillar's IOC Feed Management activity names the activity here that receives its curated output. AU-6(3) is not claimed either, program-wide audit-record repository correlation being reserved for the SIEM Platform capability by both the Device and Infrastructure domain's Extended Detection and Response (XDR) activity and the Artificial Intelligence domain's Production Abuse Monitoring, and IR-4(4) is left with that same XDR activity, which holds it for cross-source correlation feeding endpoint response triggering rather than for the detection analytics this outcome performs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the correlation surface reads the telemetry the program's detection and logging sources produce wherever those sources sit, an isolated enclave running its own analytic surface over its own collection.
- **Cyber-Physical System (OT/ICS):** included because normalized OT telemetry is correlated on this surface alongside IT telemetry, an analysis performed on collected records that touches no controller.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Device/Workstation, Network Infrastructure, Application/API:** the telemetry source classes whose events are centralized, correlated, enriched, and matched against indicators on the analytic surface this outcome establishes.
- **OT/ICS Device:** the normalized process-network telemetry correlated alongside those IT sources, read as collected records rather than reached directly.

**Security Impact:** High

#### DE-1.3.1: Security Telemetry Centralization

**Description:** Route the security-relevant telemetry from every detection and logging source the program operates into one analytic surface with a common schema and a common entity resolution, so that a host, an account, and an address mean the same thing to every rule that reads them.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-4(16) (partial) mapping, the correlation the enhancement requires being impossible until the sources have been made comparable to one another. Entity resolution is the work that decides whether centralization produces analysis or a bigger pile: a correlation rule joining an identity-platform event to an endpoint event fails silently when the two name the same principal differently, and that failure looks exactly like an absence of malicious activity.

It consumes what the sibling Comprehensive Logging capability collects and normalizes, including that capability's OT/Legacy Telemetry Ingestion and Normalization output, rather than establishing collection of its own.

This ingestion pipeline is maintained independently of the sibling SIEM Platform capability's Data Source Connections activity, which performs the same schema-normalization and entity-resolution work over the same source classes for a different destination: this activity feeds the correlation engine Unified XDR Platform Deployment operates, and Data Source Connections feeds the SIEM platform SIEM Platform Deployment operates, and the two are run as separate pipelines rather than one because the platforms they feed carry independent retention and audit-log-integrity obligations, held by the sibling SIEM Platform capability's Log Retention Strategy and Audit Log Integrity Protection outcomes, that this outcome's correlation surface does not itself hold.

#### DE-1.3.2: Unified XDR Platform Deployment

**Description:** Deploy the unified detection and response platform as the program's cross-source correlation engine, configuring it to assemble related detections across endpoint, identity, network, cloud, and data-service telemetry into single prioritized incidents.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(16) (partial) mapping and is deliberately the detection and correlation half of the XDR platform, the response half being the Device and Infrastructure domain's Endpoint Response capability, whose Extended Detection and Response (XDR) activity holds IR-4(4) for the correlation that triggers its endpoint response actions. The heading's annotation records that split, and this activity does not reopen IR-4(4): what is claimed here is the analytic correlation across the program's monitoring tools, and what is claimed there is the incident view those response mechanisms fire from.

It is not tagged Automate because it is an ongoing correlation layer rather than a pipeline-integrated gate, the same reading that activity applies to itself.

#### DE-1.3.3: Custom XDR/Platform-Native Detection Rule Creation

**Description:** Author the detection rules the program's own environment, mission, and threat model require and that no vendor content ships with, covering the gaps the coverage review identifies and the tradecraft the hunts and emulation exercises surface.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation: it is the authoring mechanism through which this outcome's SI-4(16) correlation content and the sibling Platform-Native Threat Detection outcome's SI-4 (partial) detection objectives are actually expressed, and claiming a control for the act of writing a rule would double-count the detections those mappings already hold.

Its inputs are the three activities elsewhere in this capability that produce detection requirements, Addressing Detection Gaps, Detection Efficacy Findings and Remediation Tracking, and Hunt Finding-to-Detection-Rule Conversion, which is why it is event-driven rather than scheduled.

Every rule written here is deployed through the version-controlled pipeline below rather than pasted into a console, so that what is running in the platform and what is in the repository do not diverge.

#### DE-1.3.4: Threat Intelligence Enrichment

**Description:** Attach the known actor, campaign, malware-family, and reputation context to each alert as it is raised, so that an analyst opens a finding with its provenance already present rather than assembling it by hand.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-5 (partial) mapping, the receipt of externally issued threat intelligence and its dissemination into the form the program's analysts consume it in, and it is tagged Automate for the lookup and attachment performed in the alerting path, which replaces the manual open-source research an analyst would otherwise do per alert.

Enrichment is scoped to context rather than verdict: a reputation score that silently closes an alert has become a detection decision made by a third party the program did not tune, which is a different control from the one this activity provides.

The strategic curation of which sources are worth subscribing to is the Manage pillar's Threat Intelligence capability, this activity consuming its output at the alerting layer.

#### DE-1.3.5: Indicator of Compromise (IOC) Feed Management

**Description:** Operate the indicator lifecycle end to end, ingesting indicators from the program's subscribed and shared sources, deduplicating and aging them against a defined confidence and expiry policy, and distributing the surviving set to every detection platform that can act on it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(24) (partial) mapping for the program-wide discovery, collection, and distribution of indicators, and part of its SI-5 (partial) mapping for the receipt of the indicator intelligence itself; it is tagged Automate for the ingestion and distribution pipeline, which replaces a manual per-platform indicator load nobody sustains at feed volume.

Expiry is the part that decides whether the feed helps: an indicator set that only grows drives a false-positive rate that eventually retires the whole mechanism, so confidence tiers and aging rules are defined and recorded in the CMP rather than left to the platform's defaults.

This is the activity the Manage pillar's Indicator Hand-Off to Operate Pillar's IOC Feed Management is written to deliver into, and it is disjoint from the Device and Infrastructure domain's Endpoint Detection custom-indicator activities, which deploy program-authored indicators to the EDR platform specifically rather than managing the program's indicator supply.

#### DE-1.3.6: Detection-Rule-as-Code / Version-Controlled Rule Deployment Pipeline

**Description:** Hold every detection rule in version control and deploy it through a pipeline that tests it against historical telemetry, requires a peer review, and promotes it to the platform automatically, so that rule changes are reviewed, attributable, and reversible.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is tagged Automate as a named automation-engineering practice and as the pipeline-integrated gate through which rule changes pass, and it carries no independent control citation, being the deployment mechanism for the detection content its sibling activities author rather than a detection obligation of its own.

What it buys is the ability to answer why a detection stopped firing, a question a console-managed rule set cannot answer at all, and the ability to restore the prior version in the time it takes to revert a commit. Backtesting a rule against retained telemetry before promotion is what keeps the pipeline from delivering false positives faster than the console did.

### DE-1.4: Enterprise Threat Hunting Program

**Description:** Hunting starts from the opposite premise to detection engineering, namely that an adversary is already present and has by definition evaded everything the program built to catch it, so it looks for what that adversary would have had to do rather than for what a rule was written to match. Establish the standing hunt capability by developing and prioritizing testable hypotheses from threat intelligence, observed tradecraft, and the program's own architecture, and then executing them across the full breadth of centralized telemetry rather than any single source. Finally, convert what the hunts find into durable detection content so the same tradecraft is caught automatically the next time. A hunt that ends in a report and not a rule has bought the program one lookback and nothing more.

**NIST Control Mapping:**

- **RA-10 (partial):** claimed as the cross-source, program-wide slice of the threat hunting obligation, and it is the second of two disjoint claims on the control: the Device and Infrastructure domain's Endpoint Detection outcome holds the first through its Advanced Threat Hunting activity, explicitly scoped there to endpoint telemetry, whose guidance records that the claim is partial because a program-wide hunt capability also spans the network, data, and identity telemetry those pillars own. This outcome is that program-wide capability, hunting across the correlated surface the sibling Correlated Threat Detection and Analytics outcome establishes rather than within any one sensor's data. RA-10 has no enhancements in SP 800-53 Rev 5, so the base citation is already the most specific mapping available, and the two claims are tracked jointly to demonstrate the control satisfied in full.
- **Declined:** the outcome opens no SI-4 claim, the query tooling it works through being instrumented by the monitoring outcomes elsewhere in this capability and in the Protect pillar, and no RA-3 claim, the program's risk assessment methodology being the Manage pillar's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** hunts are executed against the centralized telemetry collected from every environment the program operates, an isolated enclave hunting over its own retained records.
- **Cyber-Physical System (OT/ICS):** included because a hunt over normalized OT telemetry is a read of collected records and touches no controller, which is the same basis on which the correlation surface it queries includes that environment.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Device/Workstation, Network Infrastructure, Application/API:** the telemetry surfaces a hunt pivots across, the hypothesis rather than the source class deciding which of them any given hunt reads.
- **OT/ICS Device:** the normalized process-network records a hunt reads alongside those IT sources.

**Security Impact:** Moderate

#### DE-1.4.1: Hunt Hypothesis Development and Prioritization

**Description:** Write each hunt as a falsifiable statement about what an adversary would have had to do in this program's specific architecture, derive the telemetry that would confirm or refute it, and rank the backlog by the consequence of the technique and the confidence that current detections would miss it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the establish-the-capability dimension of the outcome's RA-10 (partial) mapping, since a hunt program without a hypothesis backlog is a set of ad hoc searches that cannot be prioritized, repeated, or shown to have covered anything.

A hypothesis stated so that no observation could refute it is the common failure, and the requirement that it name the telemetry that would settle it is what keeps hunts from becoming open-ended browsing.

Prioritization deliberately favors techniques the coverage review marks uncovered, so the hunt program spends its time where automated detection is known to be absent rather than duplicating it.

#### DE-1.4.2: Cross-Source Hunt Execution

**Description:** Execute each prioritized hypothesis against the full centralized telemetry surface, pivoting freely across identity, endpoint, network, cloud, data-service, and OT sources, and record the queries run and the scope covered whether or not the hunt finds anything.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the core of the outcome's RA-10 (partial) mapping, the exercised search for indicators evading existing controls, and the heading's SIEM-wide qualifier is retained to keep the boundary against the Device and Infrastructure domain's endpoint-scoped Advanced Threat Hunting explicit at a glance.

Recording the negative result matters as much as the positive one: a hunt that found nothing is evidence about a technique and a time window, and without the record the program cannot say what it has looked for.

A confirmed finding is handed to the Operate pillar's Response domain as an incident rather than worked here, this activity ending at the handoff.

#### DE-1.4.3: Hunt Finding-to-Detection-Rule Conversion

**Description:** Turn each hunt that produced a durable, repeatable signal into a detection rule authored through Custom XDR/Platform-Native Detection Rule Creation, and close the hunt only once that rule is deployed or the finding is documented as not automatable.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the disrupt dimension of the outcome's RA-10 (partial) mapping, the hunt disrupting threats persistently rather than once only when what it learned is left behind as automation.

Not every finding converts, and recording why a signal is not automatable, whether it needs context only an analyst holds or produces volume no queue could absorb, is what keeps the hunt backlog from re-hunting the same ground.

It is not tagged Automate: the conversion is an analyst's judgment about what generalizes, and the deployment of the resulting rule runs through the version-controlled pipeline that holds the Automate designation.

### DE-1.5: Deception Technology

**Description:** A decoy has no legitimate user, no business process behind it, and no reason for anyone to touch it, so any interaction with one is a finding rather than a signal to be scored against a baseline. Plant credentials, tokens, and accounts that exist only to be stolen, stand up decoy hosts and services that look like the targets an intruder would move toward next, and route every trigger straight to investigation as a high-confidence event. The value of this outcome is precision. It detects the adversary who has already defeated the program's signature and behavioral detection, and it does so without the false-positive cost every other detection in this capability pays.

**NIST Control Mapping:**

- **SC-26 (full):** maps onto this outcome part for part: the honeytoken and decoy-system activities include within the program's systems the components designed specifically to be the target of malicious attacks, and the trigger-alerting activity provides the detection and analysis of those attacks the control names. The control has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific mapping available, and it is unclaimed elsewhere in the framework, so this outcome opens it cleanly.
- **Declined:** SC-35 is deliberately not claimed, having been evaluated and found to describe a different mechanism: it obliges system components that proactively seek out network-based malicious code and malicious websites, an outbound-seeking honeyclient, whereas every component this outcome fields is a stationary inbound decoy waiting to be touched. No SI-4-family claim is opened, the trigger being generated by the decoy itself rather than by monitoring placed over traffic or hosts, and no AC-2-family claim is opened for the canary accounts, which are decoys that exist to be used illegitimately rather than accounts provisioned to a principal for a purpose the account-management controls govern.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** decoys and planted credentials are seeded wherever the program's real hosts, directories, and file shares sit, an isolated enclave included, since a decoy needs no external connectivity to report having been touched.
- **Cyber-Physical System (OT/ICS):** omitted. Fielding decoy nodes on a live process segment adds unmanaged devices to a network whose fixed and fully enumerated asset inventory is itself a control, and OT detection instead runs through the passive path the Network and Environment domain owns.

**Affected Components:**

- **Virtual Machine/Server:** Decoy System/Honeypot Deployment stands the decoy hosts and services up on this surface.
- **Directory/Platform Core Infrastructure, Application and Service Account Identity, Object/File Storage, Device/Workstation:** Honeytoken and Canary Credential Deployment plants across all four, reaching the directory, the service-account population, the file shares and documents an intruder searches, and the endpoints those artifacts are seeded on.
- **Segmentation Policy:** Decoy System/Honeypot Deployment depends on it for the isolation that keeps a compromised decoy from leading anywhere.

**Security Impact:** Low against the framework's own definition, because this outcome strengthens defense in depth with the highest signal fidelity in the capability rather than closing a gap the other detection outcomes leave uncovered. Its activities are correspondingly Level 3.

#### DE-1.5.1: Honeytoken and Canary Credential Deployment

**Description:** Plant credentials, API keys, session tokens, documents, and directory accounts that no legitimate process ever uses, in the locations an intruder searches first, and register each one so that any authentication or access attempt against it is attributable to the token that was taken.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-26 (full) mapping and is where the deception program returns the most per unit of effort, a credential planted in a script, a password vault export, or a shared drive costing almost nothing and reporting precisely the discovery step every intrusion performs.

Placement is the whole design: a token no adversary would plausibly find reports nothing, and a token an administrator might legitimately stumble into reports a false positive that erodes trust in the mechanism.

The inventory of planted tokens is held with restricted access and outside the systems they are planted in, since an intruder who finds the list learns exactly which credentials to avoid.

#### DE-1.5.2: Decoy System/Honeypot Deployment

**Description:** Stand up decoy hosts, services, shares, and cloud resources that present as the lateral-movement targets an intruder would reach for next, instrument them to record every interaction in full, and isolate them so they cannot be used as a foothold into anything real.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's SC-26 (full) mapping, including the analysis dimension, since a decoy that records the full interaction teaches the program the tradecraft in use rather than merely that someone arrived.

Isolation is the safety requirement that makes the rest acceptable: a decoy is by design a system an adversary is invited to compromise, so its network position, credentials, and outbound reachability are constrained such that succeeding on it leads nowhere.

Decoys are enrolled in the program's asset inventory and marked as such, so that the vulnerability and configuration-compliance processes do not spend their cycles reporting the weaknesses the decoy was built to present.

#### DE-1.5.3: Deception Trigger Alerting and Investigation Routing

**Description:** Route every deception trigger to the security operations queue as a high-severity, high-confidence alert carrying the decoy touched and the full interaction record, and hand confirmed triggers directly to the incident response process without intermediate triage scoring.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the detection dimension of the outcome's SC-26 (full) mapping, and the routing is deliberately unlike every other alert path in this capability: a deception trigger is not scored, correlated, or aged, because there is no benign explanation to weigh it against, and treating it like an ordinary alert discards the one property that justifies the outcome.

The handoff runs to the Operate pillar's Response domain, which owns the incident from that point under the IRP. Triggers are also fed to the correlation surface so that the intruder's other activity around the trigger time can be reconstructed, but the alert does not wait on that correlation to be raised.

### DE-1.6: User/Entity Behavior Analytics (UEBA) / Insider Threat Detection

**Description:** The hardest activity to detect is an authorized account doing authorized things at an unusual scale, hour, or scope, because no signature describes it and every individual action is permitted. Build the behavioral analytics that form the technical detection layer of the insider threat program the PSO owns, profiling what normal looks like for each person and non-person account against its own history and peer group, and alerting and scoring when behavior departs from that profile. Correlate those behavioral signals with the other indicators the insider threat function receives into an investigation the program can act on, as an enterprise layer across the whole account population and workforce rather than a view of any single data class or system. Since monitoring individuals is a policy decision before it is a tooling decision, settle the monitored population, the retention of the behavioral record, and who may view an individual's score with the PSO and program counsel before the platform is configured.

**NIST Control Mapping:**

- **PM-12 (partial):** claimed here by prior reservation: the Data domain's Data Loss Prevention (DLP) and Monitoring outcome states explicitly that it does not claim PM-12 because the program's insider threat program and its enterprise behavioral layer are this outcome, which its own Insider Risk Behavioral Analytics activity complements with a data-centric exfiltration-risk view rather than replacing. PM-12 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific mapping available. It is partial because the insider threat program itself, its governance and the personnel security, counterintelligence, and legal membership of the cross-discipline team the control requires, belongs to the PSO and program counsel, which the introduction's Scope section places outside the SABER; what this outcome contributes is the technical detection and behavioral analytics layer that program depends on, and User Activity Monitoring contributes the second technical slice; the two are tracked together.
- **AC-2(12) (partial):** claimed as the third and broadest slice of the enhancement, covering the general account population across both person and non-person accounts, and it is the slice both existing claimants deferred to the Operate pillar by name: the Identity domain's Emergency Access holds the break-glass population, whose guidance records that organization-wide account-usage monitoring across all account classes belongs to the Operate pillar's detection capabilities, and the Data domain's DLP outcome holds the classified-data-access behavior slice. The three are disjoint by monitored population and behavior rather than by technique, and none of them monitors what this outcome does, which is every account against its own and its peers' behavioral history.
- **Declined:** SI-4(12) is deliberately not claimed for the alerting activity, the enhancement's residual across a program's whole monitoring estate having been reserved for the SIEM Platform capability by the Artificial Intelligence domain's Production Abuse Monitoring, and this outcome's alerting riding that platform rather than establishing a second one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the account population profiled is the enterprise identity estate, which the program operates in each of these environments.
- **Cyber-Physical System (OT/ICS):** omitted. The account population profiled here is the enterprise identity estate; operator actions on a control system are observed through the Network and Environment domain's passive path instead.

**Affected Components:**

- **Identity Platform:** the authentication, directory, and entitlement activity each principal's baseline is derived from and scored against.
- **Device/Workstation:** the workstation activity contributing the timing, source, and volume signals a profile is built from.
- **Application/API, Database Service, Object/File Storage:** the application and data surfaces whose access records show a principal reaching further, faster, or later than its own history and its peer group would predict.

**Security Impact:** Moderate, because an authorized account misused at unusual scale is harder to catch without it, while user activity monitoring, DLP, and identity threat detection give partial coverage of the same insider.

#### DE-1.6.1: Behavioral Baseline Profiling

**Description:** Build and continuously maintain a behavioral profile for every person account and every service or workload account, covering its normal access scope, volume, timing, source, and peer-group comparison, over an observation window long enough to include the program's periodic work cycles.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the monitoring half of the outcome's AC-2(12) (partial) mapping and part of its PM-12 (partial) mapping, and it is tagged Automate for the profiling engine, which derives a per-principal baseline at a volume no manual characterization of the account population could reach.

Including non-person accounts is the part programs most often skip and the part that pays: a service account's behavior is far more regular than a person's, so a deviation from it is both rarer and more meaningful, and service accounts are what an intruder reaches for once a person's credential has been burned.

The observation window must span the program's own cycles, since a quarterly close or a scheduled bulk process learned as an anomaly will alert every time the program operates correctly, which is the same failure the Network and Environment domain's OT profiling activity guards against.

#### DE-1.6.2: Anomalous Behavior Alerting and Risk Scoring

**Description:** Score each principal's live behavior against its maintained profile, raise an alert when the deviation crosses the program's defined threshold, and record the thresholds, the contributing signal weights, and the escalation tiers in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the report-atypical-usage half of the outcome's AC-2(12) (partial) mapping and is tagged Automate for the scoring engine, which replaces a review of account activity nobody performs at this volume.

A cumulative score is more useful than a per-event alert for this signal class, because the pattern that matters is an accumulation of individually unremarkable deviations rather than any single one, and a score that decays returns a principal to normal standing without an analyst having to clear it.

Thresholds are set knowing that a low one produces an investigation queue over the program's own workforce, which is a cost measured in trust as well as in analyst hours.

#### DE-1.6.3: Insider Threat Indicator Correlation and Investigation

**Description:** Correlate the behavioral scores with the other indicator classes the insider threat function receives, run each correlated case through the program's defined investigation workflow with the cross-discipline participants that workflow names, and hand substantiated cases to the incident response process.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the core of the outcome's PM-12 (partial) mapping, the control's operative requirement being a cross-discipline insider threat incident handling team rather than an analytic tool, and the part of that team's work the program's technical staff perform being the correlation and case handoff described here, and it shares Level 2 with its analytic siblings because PM-12 is an organization-level control outside the system baselines, though a program whose insider threat program depends on the technical team's participation treats it as mandatory.

It consumes the Data domain's Insider Risk Behavioral Analytics output as one indicator class alongside its own behavioral scores, which is the complementary relationship that outcome's guidance describes from the other side.

What may be collected about an individual, who may see it, and what standard substantiates a case are set with the PSO and program counsel rather than by the security organization alone, and a case that becomes a security incident is handed to the Operate pillar's Response domain under the IRP while any personnel action runs through the PSO's own process.

### DE-1.7: Network/OT Intrusion and Anomaly Detection

**Description:** The traffic that never crosses a cloud-native firewall is the traffic an intrusion moves through once it is inside, so the on-premises and internal paths that firewall tier does not sit in front of need sensors of their own. Deploy the network intrusion detection sensor fleet across those paths and operate it as a detection rather than an enforcement capability. Additionally, bring the OT and legacy anomaly signal the Protect pillar already produces onto the enterprise detection surface so a process-network deviation can be read against IT-side activity, and define the workflow by which the anomalies both sources raise are triaged and escalated. Detection is the whole of the mandate here, since nothing in this outcome sits in a traffic path or acts on a device.

**NIST Control Mapping:**

- **SI-4(11) (partial):** claimed for Network Intrusion Detection System (NIDS) Deployment, the enhancement obliging analysis of outbound communications traffic at the system's external interfaces and at selected interior points to discover anomalies, which is what a tap-fed sensor fleet on the program's on-premises egress and east-west paths does. The enhancement is unclaimed elsewhere in the framework and was explicitly left open: the Network and Environment domain's OT/Legacy Passive Monitoring outcome declined it on the ground that it is written around outbound traffic at external interfaces while that outcome profiles interior process-network conversations in both directions.
- **Declined:** the rest of the SI-4 family in this space is deliberately untouched, each enhancement being held at a scope this outcome does not reach: SI-4(1) is the Network and Environment domain's IDPS outcome, whose cloud-native firewall advanced threat protection tier is the cloud counterpart to the sensor fleet here; SI-4(4) is Industrial Protocol Filtering (DPI); SI-4(7) is held at two disjoint scopes by IDPS Mode Configuration and Endpoint Detection's EDR Blocking/Enforcement Mode, and no enforcement action is taken here in any case; and SI-4(13) and SI-4(5) are held by OT/Legacy Passive Monitoring for the profiling, tuning, and operator alerting it performs on the process segments themselves. That last boundary is the one worth stating plainly, because the two look adjacent and are not: OT/Legacy Passive Monitoring collects from the taps, learns the segment's behavioral profile, tunes its models, and alerts the control room, and the OT activity in this outcome does none of those things, applying enterprise detection content to the normalized OT telemetry the sibling Comprehensive Logging capability's OT/Legacy Telemetry Ingestion and Normalization delivers so that an OT anomaly can be correlated with the IT-side activity around it. IR-4 and IR-5 are not claimed for the triage activity, incident handling and tracking being the Operate pillar's Response domain, which this outcome hands confirmed anomalies to under the IRP.

**Deployment Type:**

- **On-Premises, Hybrid, Air-Gapped/Isolated:** the sensor fleet sits on the egress and east-west paths of the program's own network fabric, which exist wherever it operates that fabric itself.
- **Cyber-Physical System (OT/ICS):** the enterprise detection content this outcome authors runs over normalized process-network telemetry, an analysis of collected records that reaches no controller.
- **Cloud:** omitted. The cloud-native firewall's advanced threat protection tier, held by the Network and Environment domain's IDPS outcome under SI-4(1), is the cloud counterpart to the sensor fleet here.

**Affected Components:**

- **Intrusion Detection/Prevention System (IDPS):** the tap and SPAN-fed sensor fleet this outcome deploys, maintains rule sets for, and operates in detection-only mode.
- **OT/ICS Device:** the process-network equipment whose normalized telemetry the OT detection content is authored against, read rather than touched.

**Security Impact:** Moderate, since internal traffic goes unwatched without sensors, but host and endpoint detection, network flow and firewall logging, and correlated analytics give partial coverage of lateral movement.

#### DE-1.7.1: Network Intrusion Detection System (NIDS) Deployment

**Description:** Deploy tap or SPAN-fed intrusion detection sensors across the program's on-premises egress points and internal east-west paths, select and maintain the signature and protocol-anomaly rule sets those sensors run, and operate them in detection-only mode with findings forwarded to the correlation surface.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(11) (partial) mapping and is scoped to the paths the cloud-native firewall's IDPS tier does not sit in, which is what keeps it disjoint from that outcome's SI-4(1) claim rather than a second deployment of the same function.

Detection-only operation is a deliberate design choice rather than a limitation: an inline device on an internal path is an availability dependency the program did not previously have, and the enforcement points the architecture already provides are the firewalls and the endpoint agents that hold the SI-4(7) claims.

Sensor placement is decided by where traffic aggregates rather than by where it would be convenient to tap, since a sensor fleet with no visibility of the east-west path reports only what the perimeter already reported. It is not tagged Automate, being ongoing runtime detection rather than a pipeline-integrated gate.

#### DE-1.7.2: OT/ICS-Aware Anomaly Detection

**Description:** Author and maintain protocol-aware OT detection content on the enterprise correlation surface over the normalized process-network telemetry the logging capability delivers, so that a control-system anomaly is read alongside the identity, endpoint, and network activity surrounding it rather than only in the control room.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, and the reason is the boundary the outcome's guidance sets out: the Network and Environment domain's OT/Legacy Passive Monitoring outcome already holds SI-4(13) and SI-4(5) for the passive collection, baseline profiling, model tuning, and operator alerting performed on the process segments, and re-claiming either here would double-count a detection that outcome already owns.

What is added is enterprise correlation of a signal that would otherwise stay inside the OT zone, which is the analysis this outcome contributes rather than a second collection or profiling mechanism. It remains strictly read-only over already-collected records and reaches no controller, tap, or process, so nothing here relaxes the non-disruptive constraint the Protect pillar's OT content establishes.

It is Level 2 because the mandatory OT detection floor is met by the passive monitoring outcome's own alerting to the control room, and what this adds is the correlated view above it.

#### DE-1.7.3: Anomaly Alert Triage and Escalation Workflow

**Description:** Define the triage workflow for network and OT anomalies, naming the network and control engineers who must help adjudicate each one, the evidence collected at triage rather than at escalation, and the criteria that promote a triaged anomaly to an incident, and document the triage workflow and promotion criteria in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The workflow's value is in naming the engineer as a participant, because the question that settles most anomalies, whether this conversation had an operational reason to occur, is one no security analyst can answer alone, and on the OT side it is one only the asset owner can answer.

Evidence is collected at triage because packet capture and session context age out of a sensor's own buffers on the sensor's schedule rather than the program's.

Escalation hands the confirmed anomaly to the Operate pillar's Response domain, which owns the response from that point under the IRP, and containment of an OT anomaly runs through that domain's human-in-the-loop path rather than any automated action taken here.

### DE-1.8: Identity Threat Detection

**Description:** Identity is where an intrusion becomes durable, because a stolen credential outlives the malware that took it and a granted entitlement outlives the session that abused it. Analyze the identity audit record, where the evidence of both is spread across authentication, directory, and cloud-entitlement records nobody reads in their native form, and monitor authentication activity for the sign-in patterns that indicate credential abuse. Additionally, identify the accounts showing compromise indications, extend that view to the cloud infrastructure entitlement layer, integrate all of it into the program's correlation surface, and express the resulting identity posture as a score the program can track over time. This outcome is the analysis and alerting layer over identity events, while the generation of those events belongs to the sibling Comprehensive Logging capability.

**NIST Control Mapping:**

- **AU-2 (partial):** claimed as the framework's first citation of that control, scoped to the identity audit record class and carried by the same first activity: Identity Audit Record Coverage Confirmation and Review determines which authentication, directory-change, entitlement-grant, consent, and privileged-operation event types the identity platform is capable of logging and confirms each is actually present, which is AU-2's event-type-selection obligation, and it reviews that determination on a defined cadence, which is the base control's own review-and-update clause in Rev 5, the obligation Rev 4 carried separately as AU-2(3). Both are distinct from the same activity's AU-6 (partial) share, which covers reviewing and analyzing what those event types record for indications of misuse rather than deciding which types belong in the record set to begin with, and from AU-12, which the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome holds for generating the records whose coverage is confirmed here. The claim is deliberately narrow, and the two adjacent obligations are left with the siblings that own them.
- **AU-6 (partial):** claimed at the base as the framework's first citation of the control, scoped to the identity audit record class: Identity Audit Record Coverage Confirmation and Review and Authentication Activities Monitoring perform the review and analysis of identity audit records for indications of inappropriate or unusual activity and report the findings, which is the base control's whole obligation applied to one record class.
- **SI-4(5) (partial):** claimed for Risky Sign-In Pattern Detection and Compromised Account Identification, alerting on system-generated indications of compromise, and it is the fourth slice of the enhancement on the split the Network and Environment domain's OT/Legacy Passive Monitoring outcome states explicitly, by the class of system generating the indication: the first is endpoint telemetry, the second the OT and legacy estate, the third the data services, and this one the identity platform. It is disjoint from the Identity domain's Identity Platform Threat Detection and Hardening, which holds SI-4(2) for deploying the identity threat protection tooling and its real-time analysis of the platform; that outcome defends the platform as an asset, and this one operates the detections it emits alongside the program's own authentication telemetry.
- **Declined:** AU-12 is not claimed even though this outcome's first activity is named for logging, because the generation of identity audit records is the sibling Comprehensive Logging capability's, whose Infrastructure and Identity Logging outcome carries Authentication Events Capture, Identity Change Tracking, and Identity Log Retention Extension for exactly that purpose; what is defined here is the analysis layer that consumes what those activities produce, and the framework's other AU-12 claimants, in the Artificial Intelligence domain, likewise scope their claims narrowly and record that the program's audit record generation capability generally is the Operate pillar's. AU-6(1), AU-6(3), AU-11, and AU-9 are similarly left to the sibling SIEM Platform capability, which owns the automated review integration, cross-repository correlation, retention, and audit-log integrity mechanics, and to which the Device and Infrastructure domain's Extended Detection and Response (XDR) activity and the Artificial Intelligence domain's Production Abuse Monitoring have both already reserved AU-6(3) by name. AC-2(12) is deliberately not claimed here, the account-population behavioral slice being held by the sibling User/Entity Behavior Analytics (UEBA) / Insider Threat Detection outcome; the distinction is that this outcome detects the compromise of a credential and that one detects the atypical behavior of an account, and a program needs both because a legitimate user behaving unusually and an intruder behaving normally are different findings.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the identity estate whose audit, authentication, and entitlement records are analyzed here exists in each of these environments, an isolated enclave running its own identity platform and its own analysis over it.
- **Cyber-Physical System (OT/ICS):** omitted. Control-system devices take no part in the enterprise identity estate, matching the exclusion the Identity domain applies to its own outcomes.

**Affected Components:**

- **Identity Platform:** the authentication, directory, risk, and detection records this outcome's analysis and alerting layer runs over.
- **Cloud Account/Subscription/Tenant Boundary:** cited on the strength of Cloud Infrastructure Identity Threat Monitoring alone, that activity being the only one reaching the cloud entitlement plane while its siblings work over the enterprise identity estate's own records.
- **Application/API:** the federated relying parties and application sign-in paths Authentication Activities Monitoring covers alongside the identity provider's own.
- **Device/Workstation:** the device and session context the risky sign-in and account-takeover detections are evaluated against.

**Security Impact:** High

#### DE-1.8.1: Identity Audit Record Coverage Confirmation and Review

**Description:** Establish the identity audit record set the program's detection depends on, confirming that the authentication, directory-change, entitlement-grant, consent, and privileged-operation event classes are all present and analyzable, and review them on a defined cadence for indications of inappropriate or unusual activity.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-6 (partial) mapping and is the review-and-analysis half of it rather than a generation claim: the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome generates, forwards, and retains these records, and this activity establishes that the event classes detection requires are among them and that they are being read.

It also carries the whole of the outcome's AU-2 (partial) mapping, the confirmation of which event types the identity platform is capable of logging and the defined-cadence review of that determination both being AU-2's obligations, both distinct from the AU-6 share this activity also carries.

The event set is what makes the record useful rather than merely voluminous, and the classes most often missing are the ones that matter most, a consent grant to an external application and a directory permission added outside the entitlement process being invisible in a log that records only successful sign-ins. Where a required event class is absent, the remedy is raised against that logging outcome rather than solved by a second collection path built here.

#### DE-1.8.2: Authentication Activities Monitoring

**Description:** Monitor the authentication event stream continuously across the program's identity providers, federated relying parties, and legacy authentication paths, so that every credential use is observable regardless of which path it took.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's AU-6 (partial) mapping. Coverage of the legacy and non-federated authentication paths is the part that decides whether the monitoring means anything, because an adversary selects the authentication protocol that is least watched, and a program monitoring only its modern identity provider has instrumented the path an intruder will not use.

It is not tagged Automate, being ongoing observability over an event stream rather than a pipeline gate replacing a discrete manual review step, the same reading the Identity domain applies to its own monitoring and alerting activities.

#### DE-1.8.3: Risky Sign-In Pattern Detection

**Description:** Detect the sign-in patterns that indicate credential abuse, including impossible travel, anonymizing infrastructure, unfamiliar device and location combinations, password spray and credential stuffing shapes, and multi-factor fatigue prompting, and tune the risk levels those detections assign to the program's own travel and access patterns.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-4(5) (partial) mapping, the sign-in risk signal being an indication of potential compromise the identity platform generates rather than a behavioral score derived from a profile, which is what keeps it distinct from the sibling UEBA outcome's analytics.

Risk levels are tuned to the program's actual operating pattern, since a workforce that routinely works from deployed locations or through a shared egress will otherwise generate a permanent volume of impossible-travel findings that trains analysts to dismiss the category.

Where a risk detection is wired to a conditional access response, the enforcement decision belongs to the Identity domain's access-policy outcomes rather than to this detection activity.

#### DE-1.8.4: Compromised Account Identification

**Description:** Identify the accounts showing confirmed compromise indications by correlating risky sign-in signals with credential exposure in breach and dark-web sources, anomalous token and session activity, and post-authentication actions characteristic of takeover, and route each identified account for immediate credential and session response.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(5) (partial) mapping. The token and session dimension is the one most often left out and the one that matters after the password has been changed, because a stolen refresh token survives a credential reset and an adversary who has registered an additional authenticator survives both.

The response itself, revoking sessions, resetting credentials, and removing attacker-registered authenticators, is executed through the Identity domain's account and credential management controls and coordinated by the Operate pillar's Response domain under the IRP, this activity ending at the identification and the handoff.

#### DE-1.8.5: SIEM Platform Integration

**Description:** Connect the identity platform's audit, risk, and detection outputs to the program's correlation surface with the entity identifiers preserved, so an identity finding can be joined to the endpoint, network, and data activity of the same principal.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation: it is the identity-source connection into the correlation surface that Security Telemetry Centralization establishes and that the sibling SIEM Platform capability's Data Source Connections activity will own as a platform mechanic, and it is recorded here because the identity-specific entity resolution is what makes the connection useful rather than merely present.

An integration that lands identity events under an identifier the endpoint and network sources do not share produces a feed that correlates with nothing, which is the failure mode this activity exists to prevent. It is not tagged Automate, being a standing data-source integration rather than a gate or check that replaces a manual review step.

#### DE-1.8.6: Cloud Infrastructure Identity Threat Monitoring

**Description:** Extend identity threat detection to the cloud infrastructure entitlement layer, monitoring the role assumptions, cross-account and cross-tenant grants, entitlement escalations, and access-key usage, since a cloud identity compromise shows itself there rather than through an interactive sign-in.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The cloud entitlement layer is a separate detection surface rather than an extension of the enterprise directory, because a compromise there often involves no human sign-in at all: a workload identity assuming a role it has never assumed, a long-lived access key used from a new region, or an entitlement quietly widened through a policy edit produce no authentication event of the kind the sibling activities watch.

Detection content is authored against the cloud provider's own control-plane records, which the sibling Platform-Native Threat Detection outcome's services also read, this activity adding the identity-specific analysis over them rather than a second collection.

It does not reopen the Identity domain's Identity Platform Threat Detection and Hardening SI-4(2) claim, which covers the enterprise identity platform as a defended asset rather than the cloud entitlement plane.

#### DE-1.8.7: Identity Security Posture Scoring

**Description:** Compute and publish a recurring identity security posture score covering multi-factor coverage, privileged account count, stale and orphaned account volume, legacy authentication use, and standing entitlement breadth, and track its movement over time rather than only its current value.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Visualize on the structured field's own definition, a metric that surfaces posture in a consumable, actionable form, notwithstanding that its heading carries no dashboard wording; it is the identity-posture counterpart to the coverage dashboard the sibling Platform-Native Threat Detection outcome publishes.

It carries no independent control citation, presenting the state of controls the Identity domain owns rather than adding a detection obligation, and it deliberately reports rather than enforces: each component of the score is remediated through the Identity domain outcome that owns it.

The trend is what makes the score worth computing, since an absolute posture number invites argument about its weighting while a number moving in the wrong direction invites the question that matters.

### DE-1.9: User Activity Monitoring

**Description:** Classified systems are monitored at the level of what each user actually does on them, because an insider is authorized for everything they touch until the moment they move it somewhere it does not belong. Deploy user activity monitoring on every endpoint of the program's classified systems, capturing from system start the keystroke, screen, file, and removable-media activity the monitoring policy defines. Define the triggers that bring captured activity to review and who may review it, and refer what review substantiates to the insider threat program the PSO owns. For national security systems this is the user activity monitoring CNSSD 504 requires, and it is distinct from the sibling User/Entity Behavior Analytics (UEBA) / Insider Threat Detection, which scores behavior across the account population rather than capturing what a user did.

**NIST Control Mapping:**

- **AU-14 (partial):** providing and implementing the capability to record and review the content of user sessions, for the general user population on classified endpoints, alongside the privileged-session slice Privileged Credential Vaulting and Session Brokering holds; the two are disjoint by session population and tracked together.
- **AU-14(1) (full):** initiating session audits automatically at system start-up, which user activity monitoring does by design so that no session begins unobserved; no other outcome claims the enhancement.
- **PM-12 (partial):** a second technical contribution to the insider threat program the PSO owns, alongside User/Entity Behavior Analytics (UEBA) / Insider Threat Detection; the program itself, its governance, and its cross-discipline team remain outside the SABER for the reason that outcome records.
- **Declined:** AC-2(12) is held by User/Entity Behavior Analytics (UEBA) / Insider Threat Detection for atypical account usage, and this outcome captures activity rather than scoring it. AC-8's notice and consent banner is held in full by the Identity domain, and the monitoring notice users receive is that banner's content rather than a second claim.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** user activity monitoring follows the classified endpoint wherever it runs, and an isolated enclave holds its captured activity locally for review.
- **Cyber-Physical System (OT/ICS):** excluded. Controllers expose no user session to capture, and operator workstations that do are endpoints covered under the other values.

**Affected Components:**

- **Managed Device (Laptop/Desktop), Virtual Desktop Infrastructure (VDI), Privileged Access Workstation (PAW):** the classified endpoints the monitoring agent runs on and whose sessions it captures.
- **Security Information and Event Management (SIEM) Platform:** where captured activity is correlated with the program's other telemetry, unless policy requires it to be held in a separate repository with narrower access.

**Security Impact:** High, since an insider is authorized for everything they touch on a classified system, and without it the insider who moves information off the system does so with no record anyone can review.

#### DE-1.9.1: User Activity Monitoring Deployment on Classified Endpoints

**Description:** Deploy the user activity monitoring agent on every classified endpoint so that capture begins at system start-up, protect the agent and its captured data from tampering by the users it monitors, and alert when an endpoint stops reporting.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AU-14 (partial) and AU-14(1) (full) mappings. An endpoint that silently stops reporting is the coverage gap to design against, since a user who can disable the agent has disabled the control, so loss of reporting is itself an alert routed like any other.

#### DE-1.9.2: Monitoring Policy, Trigger, and Reviewer Definition

**Description:** Define with the PSO and program counsel what activity is captured, the triggers that bring captured activity to review, who may review it, and how long it is retained, and document the result as the program's user activity monitoring policy.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Monitoring individuals is a policy decision before it is a tooling decision, which is why the PSO and counsel set it rather than the engineers deploying the agent. Triggers are what keep the volume reviewable: keyword and classification-marking matches, removable media use, printing, and activity outside a user's normal pattern bring a session to review, while the rest is retained and searched only when an investigation needs it. Restricting who may review captured activity matters as much as capturing it, since the reviewers themselves see the most sensitive record the program holds.

#### DE-1.9.3: Review, Triage, and Insider Threat Program Referral

**Description:** Review the activity each trigger surfaces against the monitoring policy, dispose of benign matches with a recorded reason, and refer substantiated concerns to the insider threat program the PSO owns rather than investigating them within the security operations team.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-12 (partial) contribution. Referral rather than investigation is the boundary: the security operations team establishes what happened on the system, and what it means about a person is the insider threat program's question, answered by people with the personnel security and legal authority to answer it. A referral that is also a security incident, an actual spillage or exfiltration, runs through the Response domain at the same time rather than waiting on the referral's outcome.

## DE-2: Comprehensive Logging

No detection is better than the record it reads, and that record either existed when the event occurred or it did not. Comprehensive Logging is where those records come into being. It sets what each class of source in the program's estate emits, verifies that every instance of that class is actually emitting it, and translates sources the enterprise cannot read into a schema it can. The capability is organized by source class rather than by event type. It spans the infrastructure control plane and identity estate, the data services and the container and orchestration platform above them, the application and API tier, the hosts and endpoints it runs on, the edge attack surface it runs behind, the network fabric between all of it, and the OT and legacy equipment that predates all of it. What it generates is what the sibling Intelligent Detection Systems capability's analytics run against, and what the sibling SIEM Platform capability centralizes, protects, and retains.

### DE-2.1: Infrastructure and Identity Logging

**Description:** The control plane is where an intrusion does its most consequential work, since a change made there reaches every resource beneath it, and the identity estate is where the access to make that change was granted in the first place. Centralize the control-plane activity records from every cloud account, subscription, tenant, and management platform the program operates, and capture the authentication and account-lifecycle events the identity estate produces. Hold identity records long enough to cover the program's investigation window, and enforce that no account or tenant joins the estate without its logging already on. These are the two record classes a compromise is reconstructed from first, and their absence is discovered only once the reconstruction is attempted.

**NIST Control Mapping:**

- **AU-12 (partial):** the first of eight subject-scoped slices this capability takes on the base control, one per source class, covering the infrastructure control plane and the identity estate. The framework's practice of splitting AU-12 by disjoint event class is already established by four claimants that each recorded the same reservation: the Application domain's Approver and Reviewer Audit Log holds the code review and approval events, the Artificial Intelligence domain's Training Job Audit Logging holds training job execution events and its Risk Acceptance and Approval Log holds risk-acceptance decision events, and the Data domain's Secure File Transfer and Management Protocols holds file-transfer events, all four stating that the program's audit record generation capability generally belongs to the Operate pillar. This slice covers an event class none of those four touches, and it is the claim the sibling Intelligent Detection Systems capability's Identity Threat Detection outcome declined AU-12 in favor of and named this outcome for by reference to its Authentication Events Capture, Identity Change Tracking, and Identity Log Retention Extension activities. Splitting one base control across twelve claimants is consistent with how the framework already handles heavily-reused bases, the SI-4 base being held at a comparable number of disjoint monitoring scopes on the same reasoning, and the whole set is tracked jointly to demonstrate AU-12 satisfied in full.
- **AC-2(4) (partial):** claimed for Identity Change Tracking and otherwise unclaimed in the framework, the enhancement naming exactly the account creation, modification, enabling, disabling, and removal actions that activity records; it is partial because the review and alerting over those records is Identity Threat Detection's, and the two are tracked together.
- **AU-1 (partial):** the procedures half of the audit and accountability policy and procedures requirement, carried by Audit and Accountability Procedures for the whole Comprehensive Logging capability; the policy tier is held by the Governance domain's Security Policy Framework, and the two are tracked together.
- **Declined:** AU-6 is not reopened, the sibling Intelligent Detection Systems capability's Identity Threat Detection outcome holding it for the review and analysis of identity audit records, and AU-11, AU-9, and AU-12(1) are left to the sibling SIEM Platform capability, which owns retention, audit-log integrity, and the compilation of a time-correlated system-wide audit trail across all eight source classes rather than any one of them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** control-plane and identity records are produced wherever the program's accounts, subscriptions, tenants, and management platforms operate, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because control-system equipment takes no part in the enterprise identity estate and exposes no management control plane of this kind, matching the exclusion the Identity domain applies to its own outcomes; OT record generation is this capability's OT/Legacy Telemetry Ingestion and Normalization outcome.

**Affected Components:**

- **Human Authentication, Identity Lifecycle and Governance:** the authentication events Authentication Events Capture preserves and the account, group, role, entitlement, and consent changes Identity Change Tracking records, held for the period Identity Log Retention Extension sets.
- **Directory/Platform Core Infrastructure, Cloud Account/Subscription/Tenant Boundary:** the identity platforms and the accounts, subscriptions, and tenants whose activity Control-Plane Activity Log Collection Centralization enables and Consistent Logging Coverage Enforcement holds in place.
- **Object/File Storage:** the centralized destination the control-plane records are routed to, held outside the account that produced them, and the citation stops there because retention and integrity of that destination are the sibling SIEM Platform capability's rather than this outcome's.

**Security Impact:** High

#### DE-2.1.1: Control-Plane Activity Log Collection Centralization

**Description:** Enable the control-plane activity log on every cloud account, subscription, tenant, and on-premises management platform the program operates, and route all of them to a single destination held outside the account that produced them.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and produces the first record class an investigation reaches for, which is also why the destination has to sit outside the account it describes: a control-plane log left where it was generated is deletable by whoever took that account.

Regional and per-tenant coverage is where this is most often incomplete, because a provider that enables the trail per region records nothing in the region an intruder chose precisely for being empty.

Retention and immutability of the centralized destination belong to the sibling SIEM Platform capability's Log Retention Strategy and Audit Log Integrity Protection outcomes, this activity ending at delivery.

#### DE-2.1.2: Consistent Logging Coverage Enforcement (infrastructure/identity sources)

**Description:** Evaluate every account, subscription, and identity tenant continuously against the infrastructure and identity logging configuration the program requires, and remediate or block the ones that do not meet it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the all-components dimension of the outcome's AU-12 (partial) mapping, the control obliging record generation across the system's components rather than across the ones somebody remembered to configure, and it is tagged Automate as a policy-as-code evaluation replacing a manual audit of logging settings that nobody performs at estate scale.

Its heading parenthetical is a permanent disambiguation from the identically named activities under the sibling Data Service Logging and Container and Orchestration Platform Logging outcomes, which apply the same enforcement pattern to different source classes.

The failure it exists to catch is the account stood up outside the landing zone, reliably both the least governed account in the estate and the most interesting one.

#### DE-2.1.3: Authentication Events Capture

**Description:** Capture the successful, failed, and challenged authentication events from every identity provider, federated relying party, and legacy authentication path in the program's estate, preserving the principal, source, method, and outcome on each record.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is the generation half of a pair whose analysis half is the sibling Intelligent Detection Systems capability's Authentication Activities Monitoring, which consumes these records rather than collecting them.

Failed and challenged attempts matter as much as successful ones and are the pair most often dropped for volume, since a password spray is visible only in the failures and a multi-factor fatigue attack only in the challenges.

The legacy and non-federated paths are in scope for the reason that monitoring activity states from the other side, that an adversary selects the authentication protocol which is least watched.

#### DE-2.1.4: Identity Change Tracking

**Description:** Capture every account creation, modification, enabling, disabling, and removal event, together with the group membership, role assignment, entitlement grant, consent, and directory configuration changes the estate produces, recording the acting principal on each.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-2(4) (partial) mapping and part of its AU-12 (partial) mapping, the enhancement naming exactly the five account actions the first half of this activity records.

Consent grants to external applications and permissions added outside the entitlement process are the classes an identity platform most often leaves out of a default audit configuration, and they are the ones the sibling Intelligent Detection Systems capability's Identity Audit Record Coverage Confirmation and Review activity names as required present, which is the requirement this activity satisfies.

Where the platform cannot emit a required change class at all, that limitation is recorded in the CMP rather than left as an unexplained absence from the record set.

#### DE-2.1.5: Identity Log Retention Extension

**Description:** Determine how long identity audit records must remain queryable to cover the program's investigation window, configure retention beyond the identity platform's default period to meet it, and document the period and its basis in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** AU-11 is deliberately not claimed here, program-wide audit record retention belonging to the sibling SIEM Platform capability's Log Retention Strategy, and what this activity contributes is the identity-specific period appropriate to how long a credential compromise typically goes unnoticed, on the same pattern the Artificial Intelligence domain's Audit Log Retention and Review Workflow applies to training records.

The default is the problem this activity exists for: several major identity platforms retain sign-in and audit records for thirty days at the licensing tier programs buy without thinking about it, a window shorter than the dwell time an investigation has to reach back through.

Cost is recurring rather than one-time because extension is normally purchased as a licensing tier or paid for as an export destination rather than configured for free.

#### DE-2.1.6: Audit and Accountability Procedures

**Description:** Document the procedures that implement the program's audit and accountability policy across every logging outcome, covering event selection, collection, retention, protection, review, and the response to logging failures, and review them annually.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-1 (partial) mapping for the procedures half. It sits on this outcome as the capability's first but covers all of Comprehensive Logging, so the per-source decisions the sibling logging outcomes make are recorded in one procedure set rather than eight.

### DE-2.2: Data Service Logging

**Description:** Beneath the control plane sits the layer where data is actually read, written, and taken, namely the storage accounts, relational and NoSQL engines, and secrets vaults, along with the message, analytics, and pipeline services built around them. Turn on the data-plane audit stream each of those services offers, since on almost every one it is off by default and costs money to enable, and extend the same treatment to the log storage destination holding the records themselves. Deploy the settings as code rather than by hand, and check continuously that a service created yesterday emits what its class is required to emit.

**NIST Control Mapping:**

- **AU-12 (partial):** the second of this capability's eight source-class slices, scoped to data-service events and disjoint from the four subject slices the Protect pillar already holds and from the other seven taken here, as set out under the sibling Infrastructure and Identity Logging outcome.
- **Declined:** no SI-4-family claim is opened anywhere in this outcome. The Data domain's Database and Storage Threat Detection and Secrets Vault Protection and Monitoring outcomes analyze the records generated here, and this outcome does not reopen either.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the storage, database, secrets, messaging, and analytics services in scope are operated wherever the program runs, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because the managed data services in scope are not fielded on control-system equipment.

**Affected Components:**

- **Storage/Database:** cited at the parent level because the outcome's activities reach across most of the category, the relational and NoSQL engines, object and file stores, message queues and event streams, caches, search indexes, analytics and warehouse services, and the secrets, key, and certificate stores Secrets Access Monitoring covers, which sit under that category's Secrets Vault sub-value rather than being an identity-platform surface.
- **Infrastructure-as-Code (IaC), CI/CD Pipeline:** the expression and delivery path Data Service Logging Automation uses so a newly created data service inherits its audit configuration at provisioning rather than acquiring it afterward.

**Security Impact:** High

#### DE-2.2.1: Resource Level Data Plane Logs

**Description:** Enable the data-plane audit stream on each storage account, object store, file service, and platform service the program operates, so that individual read, write, delete, and list operations are recorded rather than only the management operations performed against the resource.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and produces the record class that distinguishes an intrusion which reached a data store from one that merely reached the account holding it, a distinction no control-plane log can make.

Recurring cost is rated High because data-plane logging is metered per operation on most providers and is commonly the largest single line item in a program's logging bill, which is exactly why it is the setting most often left off.

The scope decision, meaning which stores warrant operation-level recording, is made against the Data domain's classification and documented in the CMP rather than settled by declining the cost everywhere.

#### DE-2.2.2: Log Storage Operations

**Description:** Record every read, write, delete, retention-change, and export operation performed against the program's own log storage destinations, and route those records to a destination the log storage administrators do not control.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping applied to the logging system itself, on the principle that the first thing an intruder holding sufficient privilege attends to is the record of having been there.

Routing these records away from the store they describe is what gives the property any value, since an audit trail an administrator can edit alongside the data it protects records nothing an adversary cannot remove.

Protection of the destination once the records arrive is the sibling SIEM Platform capability's Audit Log Integrity Protection outcome, and AU-9 is not claimed here.

#### DE-2.2.3: Database Activity Auditing

**Description:** Enable native database auditing on every relational engine the program operates, covering privileged operations, schema changes, permission grants, failed authorizations, and access to the tables holding the program's most sensitive data.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and generates the record set the Data domain's Database and Storage Threat Detection reads, which is why no SI-4-family claim is opened for it here.

Auditing every statement against every table produces a volume no program retains and no analyst reads, so the audited object set is scoped against data classification and recorded in the CMP, with privileged and schema-changing operations audited everywhere regardless of what the tables hold.

Failed authorization attempts are the class worth keeping in full, being small in volume and the clearest signal that a legitimate credential is reaching past what it was issued for.

#### DE-2.2.4: Secrets Access Monitoring

**Description:** Enable the access log on every secrets, key, and certificate store the program operates, recording each secret read, write, list, rotation, and permission change with the requesting identity attached, so that retrieval of a credential is an event rather than an inference.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping as the record-generation layer beneath two analysis activities that both already hold SI-4 slices and are not reopened here: the Data domain's Secrets Vault Monitoring and Threat Detection watches the vault as a system, and the Identity domain's Secrets Continuous Monitoring watches how non-person entities consume and rotate what is in it.

The heading's annotation is permanent and records that three-way division of labor rather than acting as a scoping note; the wording names the Data and Identity domains rather than pillars, since the framework has three pillars and both of those are domains within Protect.

The event both consumers depend on most, an identity enumerating or reading many secrets in a short interval, exists as a signal only if list and read operations are recorded individually rather than summarized, and that is the configuration decision this activity actually makes.

#### DE-2.2.5: NoSQL Operations Tracking

**Description:** Enable operation-level auditing on the document, key-value, graph, and wide-column stores the program operates, covering the query, index, and administrative operations those engines expose in place of the statement-level audit a relational engine provides.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is kept separate from Database Activity Auditing because the two engine classes present genuinely different auditing surfaces: a NoSQL store commonly records at the request or collection level with no statement text at all, so its event set has to be chosen from what the engine actually emits rather than mapped over from the relational model.

The scoping decision follows the same classification-driven basis its relational sibling uses and is recorded in the same place, the CMP, so one store's coverage can be compared against another's rather than each being argued on its own terms.

#### DE-2.2.6: Other Data Services Coverage

**Description:** Enumerate the remaining data-bearing services the program operates, including message queues, event streams, caches, search indexes, analytics and warehouse services, and data pipelines, and enable each one's audit stream on the same terms as the stores above.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and exists because the services a program forgets are the ones no checklist names: a message queue carrying the same records as the database beside it is a data store by every measure except the one the logging standard was written against.

It is periodic rather than continuous because the work is a recurring enumeration of what the program has adopted since the last pass, with the resulting configuration then held in place by the coverage-enforcement activity below.

A service whose provider offers no audit stream at all is recorded in the CMP with whatever compensating record exists, rather than left as an unexplained absence in the coverage report.

#### DE-2.2.7: Data Service Logging Automation

**Description:** Express the required audit configuration for each data-service class as policy-as-code and deploy it through the program's infrastructure pipeline, so a newly created storage account, database, secrets store, or other data service inherits its audit settings at provisioning rather than acquiring them afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, being the deployment mechanism through which the outcome's other activities are actually applied rather than a record-generation obligation of its own, and it is tagged Automate as a named automation-engineering practice on the framework's substance-based test.

It is the data-service-scoped counterpart to the sibling Container and Orchestration Platform Logging outcome's Container and Orchestration Logging Automation, the two kept separate because the pipeline that provisions a storage account or a database differs enough from the one that provisions a cluster that one shared policy set would fit neither well.

Provisioning-time inheritance changes the shape of the problem rather than the effort spent on it: the coverage enforcement below detects the data service created without logging, and this activity is what leaves it nothing to detect.

#### DE-2.2.8: Consistent Logging Coverage Enforcement (data-service sources)

**Description:** Evaluate every storage account, database, secrets store, and other data service the program operates continuously against the audit configuration required for its class, and remediate or flag each instance that does not meet it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the all-components dimension of the outcome's AU-12 (partial) mapping and is tagged Automate for the continuous policy evaluation it performs in place of a manual review across a data-service estate that changes daily.

Its heading parenthetical is a permanent disambiguation from the identically named activities under the sibling Infrastructure and Identity Logging and Container and Orchestration Platform Logging outcomes; all three apply the same enforcement pattern to disjoint source classes and stay separate because the required configuration, the remediation action, and the owning team all differ between them.

What this check can establish is that the setting is present and pointed somewhere, not that records are arriving, so detection of a source that has gone quiet is the sibling SIEM Platform capability's Audit Processing Failure and Silent-Source Alerting rather than a second check built here.

### DE-2.3: Container and Orchestration Platform Logging

**Description:** The container platform scheduling the program's workloads runs a control plane of its own, distinct from the cloud or on-premises control plane beneath it and from the data services beside it. That control plane consists of the cluster API server that admits and dispatches every workload, the container runtime executing it, and the image supply the workload is built from. Enable the audit stream each of those layers offers, since a cluster's default policy records almost nothing meaningful and a registry's event history is easy to treat as a build concern rather than a security record. Deploy the settings as code rather than by hand, and check continuously that a cluster or registry created yesterday emits what its class is required to emit.

**NIST Control Mapping:**

- **AU-12 (partial):** the third of this capability's eight source-class slices, scoped to container and orchestration platform events and disjoint from the four subject slices the Protect pillar already holds and from the other seven taken here, as set out under the sibling Infrastructure and Identity Logging outcome.
- **Declined:** this outcome is deliberately an audit-record-generation claim rather than a second claim on an asset class the Protect pillar already governs under other families. The Device and Infrastructure domain's Secure Compute Baselines holds CM-2 and CM-7 for container and orchestration baselines and its Malicious Code Protection outcome holds SI-3 for workload runtime protection, while the Application domain's Container Scanning holds RA-5 for image vulnerabilities and its Base Image Lineage Report and Trusted Registry ConMon Report hold SR-4 for image provenance. None of those generates a record of what was requested, started, pulled, or executed, which is what this outcome adds.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** clusters, container runtimes, and registries are operated wherever the program schedules workloads, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because the container and orchestration platform in scope is not fielded on control-system equipment.

**Affected Components:**

- **Container, Container Orchestration Control Plane:** the runtime layer Container Runtime Monitoring collects start, stop, mount, privilege, and process-execution events from, and the cluster API server above it whose audit policy and stream Kubernetes Control Plane Logging establishes.
- **Artifact/Model Registry:** cited on the strength of Container Image Tracking alone, the registry being a distinct surface from the CI/CD pipeline that produces the images and from the clusters that run them, and the coverage-enforcement and automation activities extend to it while the two runtime activities do not.
- **CI/CD Pipeline, Infrastructure-as-Code (IaC):** the expression and delivery path Container and Orchestration Logging Automation uses so a newly created cluster or registry inherits its audit configuration at provisioning rather than acquiring it afterward.

**Security Impact:** Moderate, because cluster API and runtime activity goes unrecorded without it, while host logging beneath the nodes and control-plane logging around the cluster partially reconstruct that activity.

#### DE-2.3.1: Kubernetes Control Plane Logging

**Description:** Enable the API server audit log on every cluster the program operates under an audit policy that records authenticated requests, authorization decisions, exec and port-forward operations, secret access, and admission-controller outcomes, and ship it off the cluster.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for cluster control-plane events, the audit-record dimension the outcome's guidance separates from the configuration and vulnerability claims the Protect pillar already holds over the same asset class.

The audit policy is the whole of the deliverable rather than the collection, since a cluster's default policy records almost nothing and a policy set to record everything produces a volume retention discards before anyone reads it.

Exec and port-forward events are the ones to keep at full request detail, being the closest a cluster comes to handing an interactive shell to a workload.

#### DE-2.3.2: Container Runtime Monitoring

**Description:** Collect the container runtime event stream from every node the program operates, covering container start, stop, image pull, mount, privilege, and process-execution events, and forward it with the pod, namespace, and node identity attached.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for runtime events on the container fleet and does not reopen the SI-3 (partial) claim the Device and Infrastructure domain's Container/Workload Runtime Protection (CWPP) activity holds for the sensor that detects and blocks on the workload itself; that sensor's findings are one input to this stream rather than the whole of it.

Attaching workload identity at collection time is what makes the records usable, because a runtime event carrying only a container identifier cannot be joined to anything once the container is gone, which on an ephemeral fleet is a matter of minutes.

It is Level 2 because the mandatory record is the cluster control-plane audit log above, and this adds the node-level view beneath it.

#### DE-2.3.3: Container Image Tracking

**Description:** Record every image push, pull, tag, promotion, and deletion event the program's registries produce, alongside the digest actually deployed to each cluster, so the image running in production can be traced back to the build that produced it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for registry and deployment events and is strictly the record-generation dimension: the CM-8-family inventory of what the program runs, the SR-4 provenance the Application domain's Base Image Lineage Report and Trusted Registry ConMon Report hold, and that domain's registry hygiene reporting are separate obligations this activity feeds rather than restates.

Keying records to the image digest rather than the tag is what makes them worth generating, since a mutable tag repointed between the scan and the deployment describes two different images under one name.

It is Level 2 because the pre-deployment supply-chain controls are the mandatory floor and what this adds is the after-the-fact answer to which build is actually running.

#### DE-2.3.4: Container and Orchestration Logging Automation

**Description:** Express the required audit configuration for the cluster control plane, container runtime, and image registry as policy-as-code and deploy it through the program's infrastructure pipeline, so a newly created cluster or registry inherits its audit settings at provisioning rather than acquiring them afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, being the deployment mechanism through which the outcome's other activities are actually applied rather than a record-generation obligation of its own, and it is tagged Automate as a named automation-engineering practice on the framework's substance-based test.

It is the container-and-orchestration-scoped counterpart to the sibling Data Service Logging outcome's Data Service Logging Automation, the two kept separate because a cluster's audit policy is expressed and admitted through the orchestration platform itself rather than through the resource-provider policy engine a data service is governed by.

Provisioning-time inheritance changes the shape of the problem rather than the effort spent on it: the coverage enforcement below detects the cluster or registry created without logging, and this activity is what leaves it nothing to detect.

#### DE-2.3.5: Consistent Logging Coverage Enforcement (container/orchestration sources)

**Description:** Evaluate every cluster, container runtime, and image registry the program operates continuously against the audit configuration required for its class, and remediate or flag each instance that does not meet it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the all-components dimension of the outcome's AU-12 (partial) mapping and is tagged Automate for the continuous policy evaluation it performs in place of a manual review across a fleet of clusters and registries that changes daily.

Its heading parenthetical is a permanent disambiguation from the identically named activities under the sibling Infrastructure and Identity Logging and Data Service Logging outcomes; all three apply the same enforcement pattern to disjoint source classes and stay separate because the required configuration, the remediation action, and the owning team all differ between them.

What this check can establish is that the setting is present and pointed somewhere, not that records are arriving, so detection of a source that has gone quiet is the sibling SIEM Platform capability's Audit Processing Failure and Silent-Source Alerting rather than a second check built here.

### DE-2.4: Application/API Logging

**Description:** An application knows things about a request that no layer beneath it can see, such as which authenticated principal the session belonged to, which authorization decision was made, and which business transaction the request completed. Instrument the program's web applications, APIs, serverless functions, workflows, and agentic tool-calling loops to emit that knowledge as structured records, and fix the schema every one of those records must conform to. Additionally, correlate the application performance telemetry those services already produce against the same request identifiers. The record format is as much of the deliverable as the record itself, because a log nothing can parse is a log nothing will read.

**NIST Control Mapping:**

- **AU-12 (partial):** the fourth of this capability's eight source-class slices, scoped to application, API, serverless, workflow, and agentic tool-call and action execution events on the basis the sibling Infrastructure and Identity Logging outcome sets out.
- **AU-3 (partial):** claimed for Structured Application Logging and the framework's first citation of the control, which two Identity domain activities anticipated: Maintenance Session Monitoring and Recording and Vendor Support Access Monitoring and Audit Logging both record that they draw on audit-logging controls including AU-3 owned by the Network and Operate content rather than defining their own, and this is that claimant. The claim is partial because record content for the provider-emitted source classes elsewhere in this capability is a property of what those services emit rather than a program design decision, verified through the coverage-enforcement activities rather than taken as a second slice.
- **Declined:** the AU-3 base is cited rather than an enhancement because AU-3(1) describes additional detail beyond the required element set rather than the establishment of it, AU-3(2) was withdrawn in SP 800-53 Rev 5 and is not available to cite, and AU-3(3) addresses limiting personally identifiable information.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the program's applications, APIs, serverless workloads, and workflow systems are instrumented wherever they are fielded, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because the application, API, and workflow classes instrumented here are not fielded on control-system equipment, whose telemetry runs through this capability's OT/Legacy Telemetry Ingestion and Normalization outcome instead.

**Affected Components:**

- **Application/API:** the application tier the remaining activities instrument directly, from the request and session records through the structured schema those records conform to.
- **Serverless/Platform Service:** cited on the strength of Serverless Function Execution Tracking, the invocation record being the only artifact a function leaves behind.
- **Load Balancer/Reverse Proxy/API Gateway:** cited on the strength of API Gateway Operations Monitoring alone, the gateway being an edge listener the program configures rather than application code it writes.
- **AI/ML System:** cited on the strength of Agentic AI Tool-Call and Action Logging alone, the AI Agent sub-value being the tool-calling loop instrumented for its own record class rather than the application code that hosts it.

**Security Impact:** Moderate, since the application's own record of principal, authorization decision, and transaction is lost, but identity, data-service, edge, and host records still reconstruct much of a request.

#### DE-2.4.1: Web Application Activities Logging

**Description:** Instrument each of the program's web applications to record its request, session, authentication, authorization, and state-changing events, preserving the acting user, source, and outcome on every record.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for application-tier events, the class no infrastructure or network record can reconstruct because only the application knows which authenticated principal a request belonged to once the load balancer has terminated the session.

The events that have to be present are the ones an investigation asks for and a developer rarely instruments unprompted: authorization denials, privilege changes made inside the application, and the state-changing transactions themselves rather than only the requests that carried them.

#### DE-2.4.2: API Gateway Operations Monitoring

**Description:** Enable request and response logging on every API gateway the program operates, capturing the calling principal, route, method, status, latency, and policy decision for each call traversing the gateway.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and produces the record set the Application domain's Runtime API Inventory and Governance uses to discover which routes are actually in service, which is why no claim is opened here on that outcome's own mappings.

The calling principal is the field that decides whether the log is worth keeping, since a gateway recording only a client address describes traffic rather than callers and cannot answer which consumer of a shared API changed its behavior.

#### DE-2.4.3: Serverless Function Execution Tracking

**Description:** Enable invocation and execution logging on every serverless function and event-driven workload the program runs, recording the invoking principal or event source, the execution identity assumed, the duration, and the completion status.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and matters out of proportion to its footprint, because a serverless workload leaves no host to examine after it finishes and the execution record is the only artifact that persists.

The invoking event source belongs on the record alongside the identity, since a function triggered by an object landing in a storage bucket is reached by controlling the bucket rather than by authenticating to the function, and a log recording only the execution role attributes that invocation to the program itself.

#### DE-2.4.4: Business Process Workflows Logging

**Description:** Record the business-transaction events the program's workflow, orchestration, and approval systems produce, covering the initiation, approval, modification, and completion of each transaction with the principal responsible for each step.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is what separates an intrusion that reached a system from one that used the system exactly as designed, a difference invisible in every record class beneath the business logic.

It is the record class insider-threat and fraud investigations actually run on, feeding the sibling Intelligent Detection Systems capability's Insider Threat Indicator Correlation and Investigation rather than being analyzed here.

It is Level 2 because the technical record set beneath it meets the mandatory detection floor, while this serves an investigative question a program may reasonably scope to its highest-consequence workflows.

#### DE-2.4.5: Structured Application Logging

**Description:** Define the program's structured log schema, fixing the event type, timestamp, source, principal, outcome, and correlation identifier every application record must carry, and require the program's applications to emit machine-parseable records conforming to it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AU-3 (partial) mapping, the control obliging audit records to establish what type of event occurred, when and where it occurred, its source, its outcome, and the identities associated with it, which is precisely the element set this schema fixes for the application estate.

The correlation identifier is the field with the most leverage and the one added last if it is not required from the start, because without it a request crossing four services produces four records that cannot be shown to describe one transaction.

Conformance is enforced through the shared logging library the program's applications build against rather than reviewed per application, since a schema maintained by convention diverges service by service until the fields it promised are present in name only.

#### DE-2.4.6: APM Telemetry

**Description:** Collect the application performance telemetry the program's services produce, including distributed traces, dependency calls, error rates, and latency distributions, and carry the same request identifiers on it that the security records use.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, performance telemetry not being an audit record class, and it is recorded here because the question that most often separates an attack from an outage, whether a service degraded under load or under what was being sent to it, is answerable only when both record sets share a request identifier.

It is Level 3 as an enrichment above the audit record set the outcome's other activities establish, and its recurring cost is rated High because trace-volume pricing is how these platforms are sold and sampling is the lever a program will end up pulling.

#### DE-2.4.7: Application Security Event Logging

**Description:** Emit an explicit security event from within each application for authentication failures, authorization denials, input-validation rejections, session anomalies, and administrative actions, distinct from the application's general request log.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is separated from Web Application Activities Logging because a security event buried in a general request log at a ratio of thousands to one is present without being findable, and detection content written against it will not survive the first schema change.

The events named are the ones only the application can observe: an authorization denial reflects a decision nothing outside the application made, and an input-validation rejection reflects a payload the edge tier had already allowed through.

#### DE-2.4.8: Agentic AI Tool-Call and Action Logging

**Description:** Instrument each agentic tool-calling loop to emit a structured record of every tool call and action it takes, carrying the timestamp, tool called, parameters, result, agent session identifier, and, where applicable, the session termination reason.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping, the same allocation Web Application Activities Logging and Application Security Event Logging carry for their own event classes, and generates a record whether the call was dispatched, blocked, or escalated rather than a sampled transcript review. It is separated from Application Security Event Logging on the reasoning that activity already recorded for its own split from the general request log: an agentic action buried in a general application log at a ratio of thousands to one is present without being findable, and the schema an agent's tool call needs, action identifier, parameters, and result, is not the schema an authentication failure or an authorization denial needs.

What is captured here is what the Artificial Intelligence domain's Agentic Tool-Call/Action Output Validation decides at the point of dispatch: a call Tool-Call Schema and Parameter Validation Against Action Contract blocks, one Provenance-Gated Escalation to Human Approval escalates, and one that clears both and runs inside Sandboxed Tool-Call Execution Environment are each written here as they occur, so a call whose parameters were rewritten mid-session, a session that issued the same high-risk action twice after a first denial, and a sequence of ordinarily low-risk calls that in combination reach a prohibited outcome are each visible in the action-by-action record rather than reconstructed after the fact. The principal each record attributes an action to is the one the Identity domain's Delegated Authority Attribution resolves; this activity writes that resolved principal into the record rather than re-deriving attribution of its own.

This record set is what the Response domain's AI/ML Incident Runbook Development activity reads to investigate an agentic scope violation or an unauthorized tool-call chain and what the Artificial Intelligence domain's Red Team Finding Remediation Tracking and Validation reads to confirm a finding actually closed, so an investigator or a red team reconstructing an agentic incident reads one record rather than reconciling several.

### DE-2.5: Host and Endpoint Logging

**Description:** The operating system beneath a workload sees things no application or network record can, namely the process that spawned an action, the account that ran it, and the security agent watching the host for both. Deploy log-collection and endpoint-protection agents across the program's virtual machines and compute hosts under an audit policy tuned to what host-based detection content depends on. Capture the logon, privilege-use, process-creation, and object-access events each operating system produces, alongside the detections its endpoint protection agent makes. The result is the host's own record of what ran on it, which no layer above the operating system can reconstruct after the fact.

**NIST Control Mapping:**

- **AU-12 (partial):** the fifth of this capability's eight source-class slices, scoped to host and endpoint events on the basis the sibling Infrastructure and Identity Logging outcome sets out. This outcome is the host half of what was originally a single combined Host, Endpoint, and Edge-Attack-Surface Logging outcome, split so that the operating-system and endpoint-agent record set generated on every compute host is tracked independently of the edge-tier record set the sibling Edge-Attack-Surface Logging outcome now carries, the two changing in size and ownership on different schedules and carrying disjoint AU-12 slices as a result.
- **Declined:** no SI-4-family claim is opened here, the Device and Infrastructure domain's Endpoint Detection holding the base for the sensors whose output is forwarded here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** virtual machines, compute hosts, and workstations run wherever the program operates, and each carries the collection agent and audit policy this outcome sets, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because the host and endpoint classes instrumented here are not fielded on control-system equipment, whose telemetry runs through this capability's OT/Legacy Telemetry Ingestion and Normalization outcome instead.

**Affected Components:**

- **Virtual Machine/Server, Device/Workstation:** the compute fleet VM Monitoring Agents Deployment enrolls and the Windows and Linux hosts whose operating-system and endpoint-protection records the remaining activities collect, the two classes sharing one agent, audit policy, and forwarding path.

**Security Impact:** High

#### DE-2.5.1: VM Monitoring Agents Deployment

**Description:** Deploy the log-collection agent to every virtual machine and compute host in the program's fleet through the golden image and the provisioning pipeline, and treat enrollment as a property of the host rather than as a post-provisioning task.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping as the collection substrate the two operating-system activities below depend on, and it opens no SI-4 claim: what is deployed here is a log-forwarding agent, while the detection sensor across the same fleet is the Device and Infrastructure domain's EDR Sensor Deployment.

Building the agent into the image is the difference between a coverage figure that holds and one that decays with every host provisioned outside the standard path, which is the same reasoning that outcome applies to its own enrollment.

#### DE-2.5.2: Windows Security Event Collection

**Description:** Collect the security, system, application, and PowerShell operational event logs from every Windows host under an audit policy that records the logon, privilege-use, process-creation, and object-access events detection content is written against.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping, and the audit policy rather than the collection is the substantive deliverable, since a default Windows configuration does not record process creation with its command line and that single field is what most host-based detection content depends on.

Script-block logging is included on the same basis and is where the volume concentrates, so its scope is set deliberately against the hosts most likely to be targeted and recorded in the CMP rather than enabled everywhere and then quietly reduced when the bill arrives.

#### DE-2.5.3: Linux System Log Gathering

**Description:** Collect the authentication, audit subsystem, kernel, and service logs from every Linux host under an audit rule set that records privileged command execution, authentication events, and changes to the files and configurations the host's security posture rests on.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is kept apart from its Windows counterpart because the audit subsystem, its rule syntax, and the events available differ enough that one merged activity would produce a rule set correct for neither platform.

The rule set is the deliverable and is maintained as configuration alongside the host's hardening baseline, so a rule removed for performance is a reviewable change rather than the silent loss of an event class.

#### DE-2.5.4: Endpoint Protection Monitoring

**Description:** Forward the detection, quarantine, policy-change, tamper, and agent-health events the program's endpoint protection and detection agents produce into the central log pipeline alongside the operating-system records from the same hosts.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and does not reopen the Device and Infrastructure domain's Endpoint Detection SI-4 (partial) claim, which covers the sensor and the detections it makes; what is added here is that those detections land where every other record class lands, so an endpoint alert can be read against the identity and network activity surrounding it.

Agent health and tamper events are worth forwarding above the detections themselves, since an agent that has stopped reporting produces no detections at all and is otherwise indistinguishable from a quiet host.

### DE-2.6: Edge-Attack-Surface Logging

**Description:** The protective tier standing in front of an application sees the traffic it rejected before a request ever reached the application it was defending, and the attack classes a signature-matching rule set alone does not catch. Capture the web application firewall's evaluated requests, the application-layer attack attempts the edge tier observes beyond the WAF's own rule matches, and the abuse signals the program's API tier records. The result is the edge's own record of what it turned away and what got through anyway. No application record can provide that view on its own, since a rejected request never reaches the application to be logged there.

**NIST Control Mapping:**

- **AU-12 (partial):** the sixth of this capability's eight source-class slices, scoped to edge-attack-surface events on the basis the sibling Infrastructure and Identity Logging outcome sets out. This outcome is the edge half of what was originally a single combined Host, Endpoint, and Edge-Attack-Surface Logging outcome, split out because the WAF, layer-7, and API-abuse record set is generated at the boundary a request crosses before it ever reaches a host, is owned operationally by whoever runs the program's edge and API tier rather than whoever runs its compute fleet, and carries an AU-12 slice disjoint from the sibling Host and Endpoint Logging outcome's host-generated records.
- **Declined:** the three activities are the record-generation layer beneath enforcement outcomes whose claims are not reopened. The Network and Environment domain's Web Application Firewall holds SI-10 (partial) for the input validation and rejection the WAF performs and CM-7(1) (partial) for its gateway enforcement against undeclared routes, the Artificial Intelligence domain's API Abuse Protection holds SC-5 (partial) for the per-principal consumption ceiling at the serving gateway, and the Application domain's Runtime API Inventory and Governance holds SA-11(6) and the other half of that same CM-7(1) claim for the interface inventory and disposition decision behind it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the protective tier standing in front of an application is fielded wherever that application is, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because the edge-tier classes instrumented here are not fielded on control-system equipment, whose telemetry runs through this capability's OT/Legacy Telemetry Ingestion and Normalization outcome instead.

**Affected Components:**

- **Network Infrastructure:** cited at the parent level rather than its Web Application Firewall sub-value, since Layer 7 Attack Attempt Capturing's scope extends beyond the WAF to protocol abuse, bot signatures, and request smuggling the edge tier observes by mechanisms other than the WAF's own rule matching, so no single sub-value describes the full edge-tier record set.
- **Application/API:** the API tier whose quota rejections, enumeration patterns, and repeated authorization failures API Abuse Tracking records.

**Security Impact:** Moderate, because rejected attack traffic and edge-observed abuse go unrecorded without it, while application, network, and API records still capture what reached the services behind the edge.

#### DE-2.6.1: Web Application Attack Monitoring

**Description:** Collect the web application firewall's request records, including the rule matched, the action taken, and enough of the request to characterize the payload, for every request the WAF evaluated rather than only for the ones it blocked.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for the WAF's event stream and sits beneath the Network and Environment domain's Web Application Firewall outcome, whose SI-10 (partial) claim covers the input validation and rejection the WAF performs and is not reopened here.

Recording evaluated requests rather than only blocked ones is the substantive choice: a block is the end of one attempt, and the reconnaissance that preceded it is visible only in the requests that passed.

Payload capture is bounded so the log does not become a store of the credentials and personal data attackers submit, and that bound is recorded in the CMP.

#### DE-2.6.2: Layer 7 Attack Attempt Capturing

**Description:** Capture the application-layer attack attempts the edge tier observes beyond the WAF's own rule matches, including protocol abuse, request smuggling, bot and automation signatures, and credential-stuffing request shapes, as records carrying the source and the pattern matched.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is separated from the WAF stream above because the attack classes it records are the ones a signature-matching rule set does not fire on: a credential-stuffing run is well-formed traffic in every individual request and exists only as a shape across many of them.

It generates records rather than acting on them, so it opens no claim on the boundary controls the Network and Environment domain holds.

It is Level 2 because the mandatory application-layer record floor is met by the WAF and application activities, and this adds the classes those two miss.

#### DE-2.6.3: API Abuse Tracking

**Description:** Record the abuse signals the program's API tier observes, including quota and rate-limit rejections, enumeration and scraping access patterns, anomalous parameter and object-identifier sequences, and repeated authorization failures attributable to a single caller.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is the record-generation layer beneath the two enforcement outcomes the outcome's guidance names, whose SC-5 and interface-inventory claims are not reopened.

What is generated here is the record of the attempt, including every attempt a ceiling refused, without which an enforcement action leaves no evidence of what it stopped.

Repeated authorization failures attributable to one caller are the highest-value pattern in the set, being the signature of object-identifier enumeration against an API whose authorization is otherwise working exactly as designed.

### DE-2.7: Network Security Logging

**Description:** Every intrusion has to move, and movement leaves a record on the fabric it crossed whether or not anything on either end of the connection was instrumented. Collect the flow records, firewall allow and deny events, and resolver query logs the program's network estate produces, stitch the records describing a single connection into one coherent account of it, and derive the conversation-level analytics that make a record set of this size usable. This outcome owns the production of those records, not the detection performed over them.

**NIST Control Mapping:**

- **AU-12 (partial):** the seventh of this capability's eight source-class slices, scoped to network fabric events on the basis the sibling Infrastructure and Identity Logging outcome sets out, the generation-versus-consumption boundary against the Network and Environment domain being the one worth stating plainly: this outcome claims the records the program's telemetry platform carries rather than the platform itself.
- **Declined:** SI-4 is not reopened. The Network and Environment domain's Network Telemetry and Security Posture Visualization holds SI-4 (partial) for the Centralized Network Telemetry and Analytics Platform, meaning the monitoring mechanism itself, and its guidance records that the platform is protective infrastructure the Operate pillar later consumes. That domain's Flow Logs Monitoring and Optimization activity is a downstream consumer on the same terms, its guidance stating that it consumes that platform rather than standing up a new monitoring capability and carries no independent citation, and the two analytic activities in this outcome decline citations for the same reason. SI-4 and SI-4(18) are likewise not reopened for the resolver records, both being held by that domain's DNS Advanced Protection, and SI-4(16) is not reopened for the stitching activity, the sibling Intelligent Detection Systems capability's Correlated Threat Detection and Analytics holding it for detection-purpose correlation across the program's monitoring tools.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an intrusion has to move across whatever fabric the program operates, and the flow, firewall, and resolver sources that record it exist in every one of those environments, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because process-network telemetry is captured passively under this capability's OT/Legacy Telemetry Ingestion and Normalization outcome rather than through the flow, firewall, and resolver record sources instrumented here.

**Affected Components:**

- **Routing/Switching Fabric, Network Firewall, DNS Infrastructure:** the three record sources this outcome turns on, the virtual and physical fabric Network Flow Logs Capturing collects from, the firewalls Firewall Activity Monitoring collects allow, deny, session, and rule-change events from, and the resolution paths DNS Query Data Collection covers.
- **Load Balancer/Reverse Proxy/API Gateway:** cited on the strength of Network Event Correlation alone, that activity stitching proxy records into the connection account alongside the flow, firewall, and resolver sources its siblings generate.
- **Network Telemetry/Monitoring Platform:** the platform these records are carried on and the conversation-level analytics Network Traffic Flow Analytics publishes from, consumed here rather than established here.

**Security Impact:** Moderate, since movement across the fabric goes unrecorded without it, but host and endpoint logging and network intrusion detection still give partial coverage of lateral movement and command-and-control traffic.

#### DE-2.7.1: Network Flow Logs Capturing

**Description:** Enable flow record collection across the program's virtual networks, subnets, network interfaces, and physical routing and switching estate, capturing source, destination, port, protocol, byte and packet counts, and disposition for every conversation.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and turns on the record sources the Centralized Network Telemetry and Analytics Platform carries rather than establishing that platform, which is the boundary the outcome's guidance draws.

Coverage of the internal east-west path is what decides the record set's value, since flow records collected only at the perimeter describe an intrusion's arrival and nothing about its movement afterward.

Recurring cost is rated High because flow records are priced per record on most cloud providers and are, with data-plane logs, where a logging budget is actually spent, so sampling decisions are made deliberately and recorded in the CMP rather than inherited from a provider default.

#### DE-2.7.2: Firewall Activity Monitoring

**Description:** Collect the allow, deny, session, and rule-change events from every firewall in the program's estate, cloud-native and physical alike, preserving the identity of the matched rule on each record.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping. The matched rule identifier is what turns a firewall log into an answerable record, because a denial with no rule attached tells an investigator that something was stopped and nothing about which part of the policy stopped it, and it is also the field the Network and Environment domain's rule-tightening work depends on.

Rule-change events are collected alongside the traffic events and are the class an investigation reaches for first, a permitted connection being unremarkable until the record shows the rule permitting it was added an hour earlier.

#### DE-2.7.3: DNS Query Data Collection

**Description:** Collect the resolver query and response logs from every DNS resolution path the program operates, covering cloud-provider resolvers, on-premises servers, and endpoint-forwarded resolution, with the querying host or workload identity attached.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and generates the record set the Network and Environment domain's DNS Advanced Protection analyzes under its own claims, neither of which is reopened here.

Attribution to the querying workload is what makes the records usable, since resolution through a forwarder chain that rewrites the source attributes every query to the resolver and leaves the record set answerable only in aggregate.

An encrypted resolution path bypassing the program's resolvers is recorded as a coverage gap rather than read as an absence of queries, the enforcement that closes it belonging to that same domain.

#### DE-2.7.4: Network Event Correlation

**Description:** Stitch the flow, firewall, resolver, and proxy records describing one connection into a single record before forwarding, resolving address, port, and identity fields to a common representation so downstream analysis reads one account of the connection rather than four fragments of it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation and deliberately does not reopen the SI-4(16) (partial) claim the sibling Intelligent Detection Systems capability's Correlated Threat Detection and Analytics holds: that claim covers correlation across the program's monitoring tools for detection purposes, and what is performed here is source-side assembly of records describing the same connection before any detection logic reads them.

Address translation is where the distinction becomes necessary rather than tidy, since a connection recorded at three points under three addresses is three unrelated events to any rule that reads it unstitched.

It is Level 2 because the mandatory obligation is generating the underlying records, and this improves what they are worth once generated.

#### DE-2.7.5: Network Traffic Flow Analytics

**Description:** Derive the conversation-level analytics the flow record set supports, including top talkers, protocol and volume baselines, first-seen conversations, and unexpected egress destinations, and publish them as a standing view of what the network is actually carrying.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, consuming the Centralized Network Telemetry and Analytics Platform that the Network and Environment domain's Network Telemetry and Security Posture Visualization established under its SI-4 (partial) claim rather than standing up a monitoring capability of its own, which is the basis on which that domain's Flow Logs Monitoring and Optimization declines a citation while working from the same records.

It is tagged Visualize on the structured field's own definition, a report surfacing status in a consumable and actionable form, on the same reading the sibling Intelligent Detection Systems capability applies to its Identity Security Posture Scoring activity despite neither heading carrying dashboard wording.

It stops deliberately at describing what is normal, the decision about what is malicious belonging to that capability's detection content rather than to this view.

### DE-2.8: OT/Legacy Telemetry Ingestion and Normalization

**Description:** A programmable logic controller emits no audit record, a serial console emits a character stream, and a proprietary historian emits a format its vendor never documented. On this estate, therefore, the record has to be manufactured from outside rather than requested from within. Capture the process-network protocol telemetry from taps and span ports that place nothing on the segment, translate the output legacy IT systems produce in formats the enterprise pipeline cannot read, and map both onto the common schema the correlation surface expects. Nothing in this outcome writes to, polls, or otherwise reaches a controller.

**NIST Control Mapping:**

- **AU-12 (partial):** the eighth and last of this capability's source-class slices, scoped to the OT and legacy telemetry-capture dimension on the basis the sibling Infrastructure and Identity Logging outcome sets out. What this outcome adds is the raw protocol capture and schema normalization that feeds both the Network and Environment domain's OT/Legacy Passive Monitoring analysis and the enterprise correlation surface above it, which is exactly the division the sibling Intelligent Detection Systems capability's Network/OT Intrusion and Anomaly Detection outcome describes from the other side. This outcome is also what two activities in that capability were written to consume by name: Security Telemetry Centralization takes this normalized output as an input to the correlation surface, and OT/ICS-Aware Anomaly Detection applies enterprise detection content to it.
- **Declined:** the boundary against the Network and Environment domain's OT/Legacy Passive Monitoring is the one that has to be exact because the two look adjacent and are not. That outcome holds SI-4(13) (partial) and SI-4(5) (partial) for the baseline profiling, model tuning, and control-room alerting it performs on the process segments themselves, and neither is reopened here. AU-3 is deliberately not claimed either, even though normalization concerns record content, the control obliging a system to ensure its own audit records contain the required elements while a legacy protocol offers no ability to change what the source emits, so what happens here is reconstruction of those elements from outside rather than generation at the source; the AU-3 claim sits with the sibling Application/API Logging outcome, where record content is a design decision the program can actually make.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT and legacy equipment runs on the on-premises, control-system, and isolated networks, matching every other OT-scoped outcome in the framework. Legacy System Log Format/Protocol Translation is narrower still than its two siblings, applying wherever a legacy IT system exists rather than requiring a process segment.
- **Cloud, Hybrid:** omitted, on the same basis: there is no OT or legacy estate in either to capture from.

**Affected Components:**

- **Industrial Controller/SCADA:** the controllers, HMIs, and historians whose conversations OT/Legacy Protocol Telemetry Collection decodes off the wire.
- **Legacy IT (Unpatchable, Non-Industrial):** the estate Legacy System Log Format/Protocol Translation reaches.
- **OT/ICS Passive Network Monitoring:** the taps and sensors the Device and Infrastructure domain's OT/Legacy Passive Protocol-Aware Discovery placed, which collection reuses rather than introducing new devices onto a segment whose fully enumerated asset inventory is itself a control.
- **Virtual Machine/Server:** the terminal server or scheduled-export host the translation activity depends on as an intermediary; that intermediary is the only general-purpose compute this outcome touches, and the other two activities do not reach it.

**Security Impact:** Moderate, because the gap is limited to the OT and legacy estate, where passive network anomaly detection and the surrounding IT-side records give partial coverage.

#### DE-2.8.1: OT/Legacy Protocol Telemetry Collection

**Description:** Capture process-network protocol telemetry from the passive taps and span ports already positioned on the program's OT and legacy segments, decoding the industrial protocols in use into structured records without transmitting, polling, or otherwise placing anything on the segment.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping for the telemetry-capture dimension and produces the record stream both the Network and Environment domain's OT/Legacy Passive Monitoring and the enterprise correlation surface read, without reopening that outcome's own claims.

The non-disruptive constraint its heading previously carried as a parenthetical is a design requirement rather than a preference, and the Description now states it: an active scan or a poll against a controller can itself produce the process consequence the monitoring exists to prevent, which is why collection reuses taps already placed rather than introducing a device onto the segment.

Protocol decoding coverage is the practical limit worth stating up front, since a proprietary protocol the collector cannot decode yields a record of the conversation without its meaning, and that limitation is recorded in the CMP rather than presented as coverage.

#### DE-2.8.2: Telemetry Normalization to Common Schema for SIEM Ingestion

**Description:** Map the decoded OT and legacy telemetry onto the program's common event schema, populating the event type, timestamp, source, asset, and outcome fields consistently so a process-network record can be joined to the identity, endpoint, and network records around it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and is the specific output the sibling Intelligent Detection Systems capability names twice by reference to this outcome, in its Security Telemetry Centralization and OT/ICS-Aware Anomaly Detection activities. It is tagged Automate for the transformation pipeline, which applies at stream volume a field mapping no operator could perform per record.

Asset identity is the field most often underivable from the telemetry alone and is resolved against the OT inventory the Device and Infrastructure domain's OT/Legacy Passive Protocol-Aware Discovery maintains rather than inferred from an address, because an address on a process segment identifies a position in the topology and not reliably the device occupying it.

#### DE-2.8.3: Legacy System Log Format/Protocol Translation

**Description:** Translate the log output legacy IT systems produce in formats the enterprise pipeline cannot read, such as serial console streams, fixed-width mainframe records, and proprietary historian exports, into parseable records carried on the same common schema.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-12 (partial) mapping and stays distinct from the OT protocol collection above because the problem is a different one: an industrial protocol is captured off the wire and decoded, while a legacy IT system emits a record it considers complete in a format written before the enterprise pipeline existed, so the examples its heading previously carried as a parenthetical now sit in the Description where the distinction is visible.

Collection frequently needs a physical intermediary, a terminal server for a serial console or a scheduled export for a historian, and that intermediary becomes part of the audit path whose own availability has to be watched or the source goes quiet without anyone noticing.

Its applicability is narrower than the outcome's other two activities, reaching wherever a legacy IT system exists rather than requiring a process segment, and it is Level 2 because the mandatory record classes are met by the modern estate's own logging while this recovers what the systems predating it would otherwise contribute nothing to.

## DE-3: SIEM Platform

Every detection rule and log source in this domain rests on a platform that is already collecting, still holding what it collected, and unaltered since that data arrived. SIEM Platform is that foundation. It covers the aggregation platform and its source connections, the retention tiers and periods the program's investigation window requires, and the tamper-evidence and duty separation that make a retained record worth reading. It also covers the time discipline without which records from different systems cannot be placed in order. This capability owns platform mechanics rather than detection content. For this reason, the sibling Intelligent Detection Systems and Comprehensive Logging capabilities each defer retention, audit-log integrity, cross-repository correlation, and time synchronization to it by name instead of solving them locally.

### DE-3.1: SIEM Capabilities

**Description:** A program that has centralized its telemetry but connected only half of it, or connected all of it and written no rules over it, has bought storage rather than detection. Stand up the platform, connect each source class the sibling Comprehensive Logging capability generates, and configure the correlation and alerting engine that reads across those sources into one time-ordered trail. Additionally, automate the actions a matched rule triggers, present the result on the views the security organization actually works from, and integrate the platform's AI-assisted analysis where it reduces triage load rather than creating a second queue nobody reads. This outcome builds the machinery, while the detection content it executes belongs to the sibling Intelligent Detection Systems capability.

**NIST Control Mapping:**

- **AU-6 (partial):** the second slice of the base control, split by record class in the same way this domain splits AU-12: the sibling Intelligent Detection Systems capability's Identity Threat Detection holds the identity record class, and this outcome holds the platform-executed review, analysis, and reporting across every other class the pipeline carries, the two tracked jointly to demonstrate AU-6 in full. The claim does not reopen the detection-content boundary, since what is claimed is the review mechanism and its reporting path rather than the rules that say what unusual looks like, which the sibling capability authors.
- **AU-6(1) (full):** carried by AI-Powered Analysis Integration together with Detection/Correlation Rule Configuration, the enhancement asking that review, analysis, and reporting be integrated through automated mechanisms rather than performed by hand over exported extracts. It is claimed here by prior reservation recorded in three places: Identity Threat Detection, which names this capability for the automated review integration; the Device and Infrastructure domain's Endpoint Response; and the Artificial Intelligence domain's Production Abuse Monitoring.
- **AU-6(3) (full):** carried by Data Source Connections and Detection/Correlation Rule Configuration, which together correlate records held in repositories that were never designed to be read against one another. It rests on the same three reservations, Endpoint Response's Extended Detection and Response (XDR) activity declining AU-6(3) explicitly on the ground that program-wide audit-record correlation is this capability's, and Identity Threat Detection and Production Abuse Monitoring recording the same.
- **AU-7 (full):** the framework's first citation of that control, taken for the report generation built on the query surface and for the preservation of the original record content and time ordering alongside the normalized copy, a property the sibling Audit Log Integrity Protection outcome then protects but does not itself create.
- **AU-7(1) (full):** the ability to process, sort, and search records by field, which is the query surface an investigation is actually conducted through, and the framework's first citation of that enhancement.
- **AU-12(1) (partial):** the compilation half of the enhancement, the assembly of a system-wide audit trail from every source class, and the claim the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome left open by name; the time-correlation-tolerance half sits with the sibling Time Synchronization outcome and the two are tracked jointly.
- **SI-4(12) (partial):** the program-wide residual the Artificial Intelligence domain's Production Abuse Monitoring explicitly reserved for the Operate pillar's SIEM alerting when it took the ML-serving slice, disjoint from that claim by scope rather than by mechanism.
- **Declined:** no AU-12 base claim is opened, record generation being the sibling Comprehensive Logging capability's across all twelve of its claimants, and no IR-family claim is opened either, incident handling belonging to this pillar's Response domain and the endpoint response mechanisms to the Device and Infrastructure domain's Endpoint Response.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the platform, its source connections, its correlation engine, and its views are fielded wherever the program operates, an isolated enclave taking an instance of its own because it cannot route its records outward to an enterprise one.
- **Cyber-Physical System (OT/ICS):** the normalized OT telemetry the sibling Comprehensive Logging capability's OT/Legacy Telemetry Ingestion and Normalization outcome produces is connected, correlated, and alerted on here alongside IT telemetry, an operation performed on collected records that touches no controller.

**Affected Components:**

- **Compute, Security Information and Event Management (SIEM) Platform:** the platform mechanics the outcome's activities configure, together with the compute the platform's ingestion, indexing, and query tiers are sized against and run on.
- **Identity Platform, Network Infrastructure, Application/API, Device/Workstation, OT/ICS Device:** the source classes Data Source Connections attaches, each delivering its records onto the common schema for the correlation engine to read across.
- **Third-Party API Model:** cited on the strength of AI-Powered Analysis Integration alone, the assistant being a vendor-operated model the platform reaches over an API rather than one the program serves; where the program hosts that model itself it is governed as a fielded model under the Protect pillar's Artificial Intelligence domain, and where an enclave has no route to a vendor service the sub-value does not apply at all.

**Security Impact:** High

#### DE-3.1.1: SIEM Platform Deployment

**Description:** Field the SIEM platform itself, sizing its ingestion, indexing, and query capacity against the daily volume the program's source classes actually produce and placing an instance wherever an enclave cannot route its records outward.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Extensive

**Cost:** One-Time: High; Recurring: Extensive

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-7 (full) and AU-7(1) (full) mappings, the platform being what provides the reduction, report generation, and field-level search capability those cite.

Sizing is done against measured volume rather than an estimate, because the ingestion tier is licensed per unit of data on nearly every product and a program that under-sized it discovers the fact by having sources silently dropped at the point where it most needs them.

An air-gapped or otherwise isolated enclave needs its own instance rather than a connection to the enterprise one, which makes the platform a per-boundary cost and is the single largest driver of the recurring rating here.

#### DE-3.1.2: Data Source Connections

**Description:** Connect every source class the sibling Comprehensive Logging capability generates to the platform, and verify for each connection that records arrive parsed onto the common schema with their entity fields resolved rather than as unparsed text.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-6(3) (full) and AU-12(1) (partial) mappings, since records cannot be correlated across repositories or compiled into one trail until each repository has an active connection delivering them in a comparable form. A connector that ingests but does not parse is the failure that looks like success on a coverage report: the data is present, the volume is billed, and no rule can read it.

Whether a connected source is still delivering is not this activity's to watch, the sibling Audit Log Integrity Protection outcome's Audit Processing Failure and Silent-Source Alerting owning that question for every connection made here.

This activity is maintained independently of the sibling Intelligent Detection Systems capability's Security Telemetry Centralization activity, which performs the same source-to-schema and entity-resolution work over the same source classes for the XDR correlation engine's ingestion specifically; the two pipelines are kept separate because this activity's connections are what its own AU-6(3) (full) and AU-12(1) (partial) mappings apply to, and collapsing the two into one shared pipeline would make the SIEM platform's cross-repository correlation and audit-trail compilation dependent on an ingestion path this outcome does not control.

#### DE-3.1.3: Detection/Correlation Rule Configuration

**Description:** Configure the platform's correlation engine, rule thresholds, suppression windows, and alert routing so that a matched rule raises an alert to the security organization with the records that produced it attached and the destination it is routed to already decided.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AU-6 (partial), AU-6(1) (full), and AU-6(3) (full) mappings and part of its SI-4(12) (partial) mapping, the engine performing the review across repositories and the routing being the automated alert to organizational personnel the enhancement names.

The boundary against the sibling Intelligent Detection Systems capability is worth stating plainly because the two are adjacent: that capability's Correlated Threat Detection and Analytics authors the detection logic and deploys it through its own version-controlled pipeline, while what is configured here is the engine that runs it, the thresholds it evaluates against, and the path an alert takes once raised.

It is not tagged Automate, the framework excluding generic configuration and definition activities from the discipline regardless of what the configured system then does automatically.

#### DE-3.1.4: Response Action Automation

**Description:** Enable the response actions a matched rule may take on its own, covering enrichment, ticket creation, tagging, suppression, and notification, and explicitly bound which of them may fire before an analyst has read the alert.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(12) (partial) mapping and is tagged Automate on the framework's substance-based test, the actions replacing analyst effort that would otherwise be spent on the mechanical part of every alert.

No IR-family citation is taken: the Device and Infrastructure domain's Endpoint Response holds IR-4(1) for the automated investigation and remediation its agent performs on a device, and the playbooks, containment procedures, and approval gates that decide when a response fires belong to this pillar's Response domain, so the actions configured here stop at enrichment, ticketing, and notification unless that domain's procedures authorize more.

Actions touching OT or safety-critical systems are excluded from automation outright and routed to the Response domain's human-in-the-loop path, on the same basis the Network and Environment domain applies to containment of a process segment.

#### DE-3.1.5: Dashboard Monitoring

**Description:** Build the platform views the security organization works from, covering the live alert queue and its aging, ingestion health and volume per connected source, and the summary of detection and response posture that leadership reads.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the report-generation dimension of the outcome's AU-7 (full) mapping and part of its AU-7(1) (full) mapping, a saved view over searchable fields being the form audit record reduction actually takes on a modern platform.

It is the capability's designated Visualize instance and is distinct from the sibling Intelligent Detection Systems capability's Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard, which renders what the program is able to detect while these views render what it is detecting and whether the data behind that is arriving.

The ingestion-health view is the one that earns its place fastest, because it makes a source class that stopped delivering visible to the same people who would otherwise read its absence as quiet.

#### DE-3.1.6: AI-Powered Analysis Integration

**Description:** Integrate the platform's AI-assisted analysis into the triage path, scoping what it may summarize, correlate, and recommend, and require every assertion it makes to be traceable to the underlying records before an analyst acts on it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the core of the outcome's AU-6(1) (full) mapping, the enhancement's concern being the integration of review and analysis through automated mechanisms, and it is tagged Automate as a named automation-engineering practice.

A summary an analyst cannot trace back to the records it was drawn from is a second unreviewed queue rather than a reduction in one, which is why traceability is a scoping requirement here and not a preference.

Where the assistant is a model the program hosts rather than a feature the platform vendor operates, it is governed as a fielded model under the Protect pillar's Artificial Intelligence domain rather than as a SIEM setting, and where the enclave has no route to a vendor service the activity does not apply at all, which is why it is Level 3 and why the recurring cost is rated against consumption-metered pricing.

### DE-3.2: Log Retention Strategy

**Description:** Records cost money every day they are held and are worth nothing on the day an investigation asks for one already deleted, and retention is where the program reconciles those two facts deliberately rather than by whatever the platform's default was. Decide how long each record class must remain queryable, and move records between hot, cold, and archive tiers as they age. Additionally, forward to the downstream systems that need their own copy without letting the forwarded copy become the only one, and hold alerts and detection results on a clock of their own rather than the raw telemetry's. The periods themselves are AO-facing determinations and belong in the CMP alongside the program's other configuration decisions.

**NIST Control Mapping:**

- **AU-4 (full):** the allocation of storage capacity sufficient to meet the program's retention periods, which is what tiering is for, and a framework-first citation.
- **AU-4(1) (full):** the off-load of records onto systems other than the ones audited, carried by External Forwarding and likewise a framework-first citation.
- **AU-11 (full):** lands here by reservation from three outcomes that each declined it for the same reason: the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome and its Identity Log Retention Extension activity, which contribute an identity-specific period and name this outcome for the program-wide obligation, and the Artificial Intelligence domain's Training Job Audit Logging, which contributes a period matched to the service life of the models a run produced and records that program-wide audit retention is the Operate pillar's. Those source-specific periods are floors this outcome sets the program-wide policy above rather than competing claims, and they are the reason the claim can be full here without leaving them stranded.
- **AU-11(1) (full):** the archive tier's retrieval capability, cited alongside the base per the framework's enhancement-preference rule because the base's obligation to retain and the enhancement's obligation to still be able to read what was retained fail independently of each other.
- **Declined:** the capacity warning that AU-5(1) requires is not claimed here, sitting with the sibling Audit Log Integrity Protection outcome's Audit Processing Failure and Silent-Source Alerting activity alongside the rest of the audit-failure alerting.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every record class the program holds is tiered, aged, and retained under these periods wherever it operates, an isolated enclave differing only in that its forward to a downstream destination runs through the approved cross-domain path rather than a network route.
- **Cyber-Physical System (OT/ICS):** normalized OT telemetry is retained on these same tiers under these same periods, and OT record classes frequently carry the longest of them, a process-safety investigation reaching back further than an IT intrusion investigation typically does.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** the hot tier and the tiering, aging, and forwarding configuration the outcome's activities set, along with the alert and detection records held on their own clock.
- **Backup/Archive Repository:** the cold and archive tiers the long-term periods are enforced on and the restore-and-read path AU-11(1) is demonstrated through.
- **Analytics/Warehouse Service:** the downstream destinations External Forwarding delivers to, such as the program's data lake, whose own retention has to be confirmed before the forward counts against any obligation.

**Security Impact:** Moderate, since records deleted before an investigation needs them cannot be recovered, but platform default retention and external forwarding still keep a partial window of history.

#### DE-3.2.1: Tiered Storage Routing

**Description:** Assign each record class to a hot, cold, or archive tier according to how long it stays worth querying interactively, configure the platform to move records between tiers automatically as they age, and document the tier boundaries and their basis in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-4 (full) mapping, tiering being the mechanism by which capacity is allocated to meet a retention requirement that hot storage alone could not fund.

The boundary that matters is the hot-to-cold one, since it is set by how far back a live investigation reaches without an analyst having to ask for a restore, and a boundary drawn purely on cost reliably lands inside that window.

Rehydration latency and per-query cost are properties of the cold and archive tiers to be measured before the boundary is chosen, not discovered during the first incident that needs them.

#### DE-3.2.2: Long-Term/Archive Retention Policy Configuration

**Description:** Set the retention period each record class must meet against the program's investigation window and its AO-approved and regulatory obligations, configure the archive tier to enforce that period, and record each period and its basis in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-11 (full) and AU-11(1) (full) mappings. Long-term retrievability is a format and key-availability problem at least as much as a storage one: an archive written in a schema the current platform no longer parses, or encrypted under a key rotated out of existence, has been deleted by a slower route, so a periodic restore-and-read test is what turns the enhancement's claim into something demonstrable.

Where the program's retention obligation exceeds the platform vendor's maximum configurable period, the residual is met through the sibling External Forwarding activity's destination rather than by shortening the period to what the product supports.

#### DE-3.2.3: External Forwarding

**Description:** Forward the record classes downstream systems require to their destinations, such as the program's data lake, a mission partner's archive, or a third-party retention service, and verify that each destination retains what it received before treating the forward as satisfying any retention obligation.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-4(1) (full) mapping, the enhancement's point being that records held only on the system that produced them are within reach of whoever compromised it.

A forwarding configuration is not a retention control until the destination's own retention has been confirmed, because a downstream analytics platform commonly keeps far less than the security pipeline does and the program discovers the difference only when both copies are gone.

In an air-gapped or isolated enclave the forward is a reviewed transfer through the program's approved cross-domain path rather than a network route, which changes its cadence from continuous to whatever that path supports and makes the transfer itself an auditable event.

#### DE-3.2.4: Security Alert and Detection Data Retention/Archival Policy

**Description:** Decide how long alerts, incident records, detection results, and analyst dispositions are kept independently of the raw telemetry that produced them, and document the period, its basis, and what each retained alert must carry in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes the detection-data dimension of the outcome's AU-11 (full) mapping and is separated from the raw-telemetry periods above because the two are answering different questions: an alert raised eighteen months ago is frequently the reason someone wants telemetry that was aged out at twelve, which means the alert record has to be readable on its own and carry enough context to stand without the records behind it.

Detection data is also a fraction of the volume, so a longer period costs little and is the cheapest lever the program has on its own investigative reach.

Incident case records are retained on the terms this pillar's Response domain sets under the IRP rather than on this period, and where the two differ the longer governs.

### DE-3.3: Audit Log Integrity Protection

**Description:** An audit record answers a question only if nobody with a reason to lie could have changed it first, and the party best placed to change it is an administrator of the system that holds it. Lock the centralized store so records can be neither modified nor deleted before their retention period expires, and separate administration of the logging platform from administration of the systems it audits. Additionally, alert when the logging function itself fails, fills, or falls silent at a source that should still be reporting. These protections apply at the destination the program's records converge on, because that is the one place an adversary or an insider can reach to change the record everywhere at once.

**NIST Control Mapping:**

- **AU-5 (full), AU-5(1) (full):** the audit-failure alerting and the storage-capacity warning, both carried by Audit Processing Failure and Silent-Source Alerting; the silent-source watch this outcome adds beyond the enhancements' literal text is what the sibling Comprehensive Logging capability's three Consistent Logging Coverage Enforcement activities deferred here by name.
- **AU-9 (partial):** scoped to the centralized destination and to the logging tooling that manages it, and the claim the sibling Comprehensive Logging capability's Log Storage Operations activity declined and named this outcome for; the residual sits with the two Protect-pillar outcomes that protect their own source-side stores before records reach the pipeline, and the set is tracked jointly.
- **AU-9(2) (full):** holding the repository on a system separate from the systems being audited, the framework's first citation of that enhancement and the completion of the routing those source-side activities begin.
- **AU-9(3) (partial):** the third of four disjoint slices of the enhancement: the first two are the Application domain's Approver and Reviewer Audit Log for code review and approval records and the Artificial Intelligence domain's Training Job Audit Logging for training-run records, both of which state that program-wide audit protection and retention are the Operate pillar's subject, and the fourth is the Data domain's Data Provenance and Lineage Verification for the provenance ledger. This slice covers the cryptographic protection of the centrally held records for every other source class the sibling Comprehensive Logging capability generates, which is the general population those three narrow claims were carved out of.
- **AU-9(4) (full):** the duty separation, the enhancement authorizing management of audit logging functionality to only a subset of privileged users.
- **Declined:** AU-9(6) is deliberately not claimed, since read-only access to audit information addresses who may read the records while what is enforced here is who may administer the function, and a program tailoring AU-9(6) in would map it onto the same activity rather than a new one. AU-5(2) is not separately claimed either, the alerting timeframe the AO sets on the base already carrying the program's near-real-time expectation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the immutability lock, the separated administrative role, and the audit-failure alerting are applied at the centralized destination wherever the program holds one, an isolated enclave protecting its own instance on the same terms.
- **Cyber-Physical System (OT/ICS):** included on the strength of the silent-source watch, which covers the OT collection path and is the most consequential place it applies: a terminal server or a scheduled historian export is a single point of failure with no error channel of its own, so its silence is indistinguishable from a quiet process segment until something asks.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** the centralized store whose retention lock and cryptographic binding are configured here, and the pipeline whose failure, capacity, and per-source silence are alerted on.
- **Privileged Access Management:** the separated logging-administrator role, the effective permissions it is verified against, and the break-glass exception whose every use alerts.

**Security Impact:** High

#### DE-3.3.1: Write-Once/Immutable Log Storage Configuration

**Description:** Configure the centralized log store with an immutability or retention lock that prevents modification and deletion of a record before its retention period expires, including by the account that administers the store itself, and bind stored records cryptographically so that later alteration is detectable.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-9 (partial), AU-9(2) (full), and AU-9(3) (partial) mappings. A retention lock that a sufficiently privileged account can shorten is not immutability, which is why the distinction between a governance-mode and a compliance-mode lock is the substantive configuration decision here rather than a vendor detail: only the latter binds the account that set it.

Cryptographic binding is what remains meaningful when the platform is operated by the same organization whose systems it audits, since an integrity property that depends on the operator not tampering answers nothing about the operator.

#### DE-3.3.2: Log Administrator and System Administrator Duty Separation

**Description:** Restrict administration of the logging platform, its retention settings, and its collection configuration to a role held only by people who hold no administrative rights on the systems being audited, and record the separated roles and the break-glass exception in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-9(4) (full) mapping. The separation has to be verified as an effective-permissions question rather than a role-assignment one, because the ordinary cloud tenant grants its global administrator implicit authority over the log workspace as well as over everything the workspace watches, and a role diagram showing two distinct groups is silent about that path.

Break-glass access to the logging platform is retained rather than eliminated, since a program that can lock itself out of its own audit trail has traded one integrity failure for an availability one, and every use of it alerts through the sibling Audit Processing Failure and Silent-Source Alerting activity.

#### DE-3.3.3: Audit Processing Failure and Silent-Source Alerting

**Description:** Alert the security organization when the logging pipeline fails, when its allocated storage volume approaches capacity, and when a source that reported yesterday has stopped reporting today, and decide for each case what the platform does next.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-5 (full) and AU-5(1) (full) mappings. The silent source is the harder of the two halves by a wide margin: a pipeline failure announces itself with an error, while a source that simply stopped emitting produces nothing at all, so detection has to be built as a per-source expectation of arrival with its own cadence rather than as an error to catch.

The response that the AU-5 base's second part requires is a real decision and not a formality, since an isolated enclave whose log volume is full must choose between overwriting its oldest records and halting the function generating them, and that choice belongs in the CMP made deliberately in advance rather than by whoever is on shift.

Every connection the sibling SIEM Capabilities outcome's Data Source Connections activity establishes becomes a source this activity is expected to watch, which is the coupling that keeps a decommissioned source from being indistinguishable from a suppressed one.

### DE-3.4: Time Synchronization

**Description:** Two records of one event, drawn from two systems whose clocks differ by four minutes, describe two events, and no correlation rule written over them will ever conclude otherwise. Discipline every clock in the estate against a common authoritative source, and operate the program's own time service where an external one cannot be reached or accredited. Additionally, hold timestamps to a single format and granularity as records are written, and watch for the drift that returns quietly whenever a host loses its synchronization path. Without this outcome the platform's time ordering exists but means nothing, and the audit trail it produces cannot support the reconstruction it was retained for.

**NIST Control Mapping:**

- **AU-8 (full):** cited bare, its Rev 5 enhancements having been withdrawn and incorporated elsewhere, matching the framework's rule for a control with no current enhancements; what it obliges is that timestamps are generated from internal clocks, use UTC or an explicit offset, and meet a stated granularity, which is Timestamp Format Validation's whole subject.
- **AU-12(1) (partial):** the tolerance half of the enhancement, the compilation half sitting with the sibling SIEM Capabilities outcome, the two tracked jointly on the reasoning that an audit trail is time-correlated to within a tolerance only when a tolerance is enforced at the clocks and verified at the platform.
- **SC-45 (full), SC-45(1) (full):** claimed across the Windows, Linux, and NTP activities together with the drift monitoring that closes the enhancement's compare-and-synchronize loop. These are the framework's first citations of that control and are where SP 800-53 Rev 5 relocated the synchronization obligation Rev 4 carried as AU-8(1) and AU-8(2), which is why the synchronization activities cite the SC-45 family while AU-8 is cited only for the obligation its base still holds.
- **SC-45(2) (full):** the designated secondary source; where an isolated enclave cannot place its secondary in a different geographic region, that parameter is tailored by the AO to separate power and network paths within the boundary rather than treated as unmet.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every clock in the estate is disciplined against the program's designated authoritative source wherever it runs, with an isolated enclave standing up its own locally disciplined stratum servers because it has no route to an external one.
- **Cyber-Physical System (OT/ICS):** process equipment is precisely the population whose clocks drift furthest and are corrected least often. Within this outcome the inclusion is grounded in Windows Time Sync and Linux Time Sync, applied to the OS-based hosts that sit inside an OT/ICS network, HMIs, historians, and engineering workstations, which run the same operating systems as the enterprise estate and are disciplined by the same mechanisms; the controllers those hosts supervise cannot be disciplined at all and are handled by recording the observed offset at ingest, which is the sibling Comprehensive Logging capability's OT/Legacy Telemetry Ingestion and Normalization outcome's work, rather than by treating an undisciplined timestamp as correct.

**Affected Components:**

- **Virtual Machine/Server, Device/Workstation:** the Windows and Linux hosts and container hosts that Windows Time Sync and Linux Time Sync point at the authoritative source and that Time Drift Monitoring measures an offset for.
- **Network Infrastructure:** the program's own stratum time servers and the network paths the time protocol traverses, a firewall change blocking that protocol being the ordinary way a host quietly loses synchronization.
- **Directory/Platform Core Infrastructure:** the domain hierarchy's authoritative root, which holds the forest time role and is the single place the Windows estate's correctness is decided.
- **Industrial Controller/SCADA:** the OS-based hosts inside an OT/ICS network that are disciplined here, the PLCs and controllers they supervise being reached only through the observed offset recorded at ingest elsewhere.

**Security Impact:** High

#### DE-3.4.1: Windows Time Sync

**Description:** Configure the Windows estate to take time from the domain hierarchy's authoritative root, and configure that root to synchronize against the program's designated authoritative source rather than against its own virtualization host.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-45 (full) and SC-45(1) (full) mappings. The failure specific to this platform is the virtualized domain controller that holds the forest's time role while quietly taking its own time from the hypervisor's integration service, which produces a hierarchy that is perfectly self-consistent and wrong by whatever the host is wrong by.

Domain-joined members inherit correctly once the root is right, so the whole of the effort here is at the root and in confirming that no member has been given a manual override.

#### DE-3.4.2: Linux Time Sync

**Description:** Point the Linux and container-host estate at the program's designated authoritative source through a single managed client, and disable or remove the competing time daemons a distribution ships enabled by default.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-45 (full) and SC-45(1) (full) mappings. Two synchronization clients running against different sources on the same host is the characteristic defect here, and it presents as intermittent rather than constant offset, which makes it far harder to attribute than a host that is simply wrong.

Containers take the host kernel's clock and cannot be synchronized independently, so coverage is counted per host rather than per workload, and a cloud instance defaulting to its provider's link-local time service satisfies this activity only where the program has designated that service authoritative.

#### DE-3.4.3: Custom NTP Servers

**Description:** Stand up the program's own stratum time servers where an external or provider-operated source cannot be reached or accredited, designate a primary and a secondary on separate power and network paths, and point the estate's clients at both.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-45(2) (full) mapping and part of its SC-45(1) (full) mapping. The isolated enclave is the case this activity exists for, since it has no route to an external time source and needs a locally disciplined reference such as a GPS-backed or oscillator-backed appliance to be authoritative at all.

Authenticate the time protocol wherever the platform supports it, because unauthenticated synchronization is straightforward to spoof and a shifted clock defeats the audit trail's ordering and certificate validity checking at the same time.

It is Level 2 rather than Level 1 because a program with a reachable accredited source meets the obligation through that source and needs no server of its own.

#### DE-3.4.4: Timestamp Format Validation

**Description:** Verify that every source writes timestamps in UTC or with an explicit offset and at the granularity the program requires, and normalize at ingest the sources that do neither.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-8 (full) mapping. Local time written without an offset is the most common defect by a wide margin and the most deceptive, because it is invisible in a single-site test and produces an hour of apparently reordered events at every daylight-saving boundary and between every pair of enclaves in different zones.

Granularity matters wherever ordering within a second decides which of two events caused the other, which is most of what a lateral-movement reconstruction turns on, and a source recording only whole seconds is worth knowing about before an investigation depends on it.

#### DE-3.4.5: Time Drift Monitoring

**Description:** Measure each host's clock offset against the authoritative source continuously, alert when a host exceeds the tolerance the program's correlation depends on, and record that tolerance and its basis in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the compare-and-synchronize half of the outcome's SC-45(1) (full) mapping and the whole of its AU-12(1) (partial) mapping, a tolerance being a claim about the audit trail only once something measures against it. The tolerance is derived from what correlation actually needs rather than from what the synchronization protocol can achieve, and the two are rarely the same number.

Drift returns quietly whenever a host loses its synchronization path, a firewall change blocking the time protocol being the ordinary cause, which is why this is a standing measurement rather than a verification performed once at fielding and treated as settled.

