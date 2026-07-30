Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Operate

Operate covers the real-time defensive functions that maintain awareness of threats and restore normal operation once the Protect pillar's architecture is in place. Where Protect concerns prevention and architecture, Operate concerns the ongoing discipline of watching for failure, responding when it occurs, and returning affected systems to a known good state. The pillar is organized as an ordered sequence of three domains: Detect identifies anomalous activity and control failures as they happen, Respond executes coordinated containment and eradication actions, and Recover restores capability and continuity after an incident. This Detect, Respond, Recover progression is the FSSDF's most direct alignment with the NIST Cybersecurity Framework, mapping to three of its five core functions. Each domain feeds the next, so detection telemetry drives response decisions and response outcomes inform recovery validation. Throughout the pillar, the architecture accounts for cloud, on-premises, and OT/ICS environments alike, since defensive operations must hold across the full deployment footprint a DoW program operates.

## Detect

Detect converts the Protect pillar's defensive posture into active situational awareness by collecting telemetry and surfacing indicators of compromise as they emerge. The domain spans intelligent detection systems, comprehensive logging, and the SIEM platform that ties them together. Intelligent detection systems provide the analytic layer, including platform-native and correlated detection, XDR, user and entity behavior analytics, network and OT intrusion detection, and identity threat detection. Comprehensive logging establishes the underlying evidence base across infrastructure, identity, application, network, and OT or legacy sources so that detections rest on complete and consistent data. The SIEM platform centralizes that data, applies correlation and detection rules, and enforces retention and time synchronization so events can be reconstructed accurately. Together these capabilities ensure that anomalies are seen early, attributed to the right entities, and preserved for the response actions that follow.

### Intelligent Detection Systems

Intelligent Detection Systems is the analytic layer the Detect domain's opening names: the platforms, the detection content, and the analyst practice that convert collected telemetry into findings a responder can act on. It spans the detection services the program's own platforms already provide, the adversary emulation that proves those detections actually fire, cross-source correlation and threat intelligence enrichment, hypothesis-driven hunting, deception, behavioral analytics over users and entities, network and OT intrusion detection, and identity threat detection. What this capability owns is the analysis and the content behind it; the evidence base those analytics read is Comprehensive Logging's subject, and the platform they execute on is SIEM Platform's.

#### Platform-Native Threat Detection

- **Description:** Every cloud platform, operating system, and managed service the program runs on ships with a detection service its provider already operates and updates, and a program that leaves those services switched off is paying for detection it never turned on. Enable the native detection services across the program's accounts, subscriptions, and platforms, tune their findings against the environment they are watching, assess what they do and do not cover against the techniques the program expects to face, close the gaps that assessment exposes, and hold the resulting alert stream to a quality analysts will still read six months in. This outcome establishes the detection floor the rest of the capability builds on rather than the correlation and analytics layered above it.
- **NIST Control Mapping:** SI-4 (partial), SI-4(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Identity Platform, Application/API, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** SI-4 is claimed partial at the base as an independent claim scoped to the provider-native detection service layer: Platform-Native Detection Service Enablement and Tuning stands the monitoring capability up across the program's platforms, and Detection Capability Review with Addressing Detection Gaps establishes and maintains the monitoring objectives the base control's first part requires detection to be performed in accordance with. The scope is disjoint from the several SI-4 base claims the Protect pillar already holds at the secrets-exposure, endpoint, network-infrastructure, resolution, data-service, application, and ML surfaces, none of which observes what a cloud or platform provider's own detection service reports about the control plane and managed services it operates. SI-4(2) is claimed partial for the near-real-time automated analysis those managed services perform, a third slice alongside Identity Platform Protection's identity-platform slice and Database and Storage Threat Detection's data-service slice, split from both by the event class analyzed: this claim covers the platform control plane, workload, and managed-service events the provider's own detection engine reasons over. SI-4(1) is deliberately not claimed, the system-wide intrusion detection obligation being held by the Network and Environment domain's IDPS outcome, and SI-4(24) is left to the sibling Correlated Threat Detection and Analytics outcome, which owns the program-wide indicator lifecycle these services consume. No CA-7 claim is opened: the program's continuous monitoring strategy and its assessment cadence are the Manage pillar's Continuous Monitoring Program, and what Detection Capability Review contributes is a technical coverage assessment feeding it rather than a competing obligation. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because control-system equipment ships no provider-operated detection service of this kind; OT observation runs through the Network and Environment domain's passive path and is correlated by the sibling Network/OT Intrusion and Anomaly Detection outcome.

##### Platform-Native Detection Service Enablement and Tuning

- **Description:** Enable the detection service each cloud platform, operating system, and managed service provides across every account, subscription, and platform instance in the program's footprint, and tune each service's severity thresholds and suppression rules to the environment it is watching.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the deploy-the-monitoring-capability dimension of the outcome's SI-4 (partial) mapping and the whole of its SI-4(2) (partial) mapping, the provider's engine being the automated mechanism performing the analysis. Enablement is per account and per subscription rather than per organization, because the account created outside the landing zone is reliably the one the service was never turned on in, which makes coverage a property to be verified rather than assumed. It is not tagged Automate because it is ongoing provider-operated runtime detection rather than a pipeline-integrated gate replacing a manual review step, matching how the framework treats EDR sensor deployment.

##### Detection Capability Review

- **Description:** Assess what the enabled detection services actually cover against the adversary techniques the program's threat model names, and record the covered, partially covered, and uncovered techniques as the standing statement of detection coverage.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the monitoring-objectives dimension of the outcome's SI-4 (partial) mapping, the control obliging detection to be performed in accordance with objectives an organization has actually stated rather than inherited from a vendor's defaults. Coverage is assessed against a technique taxonomy the program commits to and keeps, because a review that changes its frame of reference each cycle produces findings that cannot be compared to the last one. A claim of coverage is worth only what the sibling Adversary Emulation and Detection Validation outcome's testing says it is, so the review records which entries are asserted from documentation and which have been demonstrated.

##### Addressing Detection Gaps

- **Description:** Assign an owner and a closure path to each uncovered technique the review identifies, choosing for each whether the gap is closed by a custom rule, an additional telemetry source, a new detection product, or a documented acceptance.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remaining monitoring-objectives dimension of the outcome's SI-4 (partial) mapping, the objectives being met rather than merely stated only when what they exclude is deliberately dispositioned. Most closures land as custom detection content, which is authored through the sibling Correlated Threat Detection and Analytics outcome's Custom XDR/Platform-Native Detection Rule Creation rather than built here; what this activity owns is the decision and the ownership. A gap the program accepts rather than closes is dispositioned through the Manage pillar's Plan of Action and Milestones (POA&M) capability, so that an accepted detection gap is visible in the same place as every other accepted risk.

##### Alert Quality Optimization

- **Description:** Measure the true-positive rate, duplication, and analyst disposition time of each detection service's alert stream, and suppress, merge, or re-tier the rules whose output is not worth the attention it consumes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Alert quality is a control rather than an operational nicety, because a queue an analyst has learned to close without reading is indistinguishable from a detection that was never enabled, and that is the failure mode this activity exists to prevent. Suppression decisions are recorded in the CMP with the reason and an expiry, since a suppression written for a one-time migration and never revisited is how a real detection quietly disappears. It is Level 1 rather than an optimization tier because the mandatory detections above depend on being read.

##### Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard

- **Description:** Build the dashboard that renders the program's detection coverage against the MITRE ATT&CK matrix, showing per technique which detections exist, which have been validated by emulation, and which remain uncovered.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The dashboard is what makes the review's output usable to someone who is not running it, which is why it is the capability's designated Visualize instance and why the validated state is rendered distinctly from the asserted one. It reads the emulation results the sibling Adversary Emulation and Detection Validation outcome produces rather than restating them, so a technique moves from covered to validated only when something has actually executed against it. It carries no independent control citation, presenting the coverage the outcome's other activities establish rather than adding a detection obligation of its own.

#### Adversary Emulation and Detection Validation

- **Description:** A detection rule that has never fired against the technique it was written for is an assumption, and the program finds out which of its assumptions were wrong either in an exercise it designed or in an intrusion it did not. Field a breach and attack simulation platform that executes known techniques continuously against the fielded environment, run scoped adversary emulation campaigns that reproduce the tradecraft of the actors the program's threat model names, coordinate the purple team sessions in which emulators and defenders work the same timeline together, and carry every detection failure the exercises expose through to a fixed detection rather than a report. Success here is measured in detections that fired, not in techniques that were run.
- **NIST Control Mapping:** CA-8(2) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Endpoint/Workstation, Identity Platform, Network Infrastructure, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** CA-8(2) is claimed full and is claimed here by prior reservation: the Application domain's Penetration Testing outcome, which holds CA-8 (full) and CA-8(1) (partial), states explicitly that it does not claim CA-8(2) because a red team exercise is an adversary-emulation campaign measuring detection and response and therefore the Operate pillar's subject rather than a scheduled assessment of an application. This outcome is that subject, and its four activities map onto the enhancement completely: the emulation and purple team activities are the simulated adversary attempts the enhancement names, the exercise planning establishes the rules of engagement it requires them to run under, and the findings activity is what turns the result into a change. The two outcomes are complementary rather than overlapping, penetration testing asking whether a system can be compromised and this outcome asking whether the program would see it happening. CA-2(2) is deliberately not claimed for the simulation platform even though the enhancement's selection list names security instrumentation and automated security test cases: the CA-2 assessment apparatus belongs to the Manage pillar's Compliance domain, whose Security Assessment Plan, Security Assessment Report (SAR), and Control Assessment Scheduling outcomes own the program's formal assessment obligations, and this outcome would otherwise stand up a second assessment program beside it. RA-10 is likewise not claimed, hunting being the sibling Enterprise Threat Hunting Program's, and no SI-4 claim is opened, since nothing here monitors the system: the emulation exercises the monitoring the rest of the capability performs. Findings that cannot be closed within the program's remediation timeframes become POA&M items through the Manage pillar rather than aging inside an exercise report. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because executing adversary techniques against a live process network risks producing the safety consequence the detection exists to prevent; where a program requires OT-scoped validation, it is run against a representative test bench under the asset owners' rules rather than against the operating plant.

##### Breach and Attack Simulation Platform Deployment

- **Description:** Deploy a breach and attack simulation platform with agents in the environments the program actually runs, and schedule it to execute its technique library continuously so each detection is exercised on a cadence rather than at an annual event.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is tagged Automate as the one exception in this outcome, on the framework's substance-based test: the platform is a tool-driven check executing at volume and on a schedule, replacing a manual validation of each detection that no team performs at this frequency, which is the same reasoning that tags Vulnerability Scanning and Passive Network Baseline Profiling. The exclusion the framework applies to penetration testing and red teaming holds for this outcome's other three activities, which are human-led exercises rather than tool-driven checks. Technique selection is bounded by what is safe to execute against a production environment, and destructive techniques are either simulated in a non-executing mode or confined to a test environment; a platform configured without that boundary becomes the outage it was fielded to prevent. It is Level 3 because continuous automated validation sits above the mandatory detection floor, the emulation exercises below being the minimum way a program learns whether its detections work.

##### Adversary Emulation Exercise Planning and Execution

- **Description:** Scope each emulation campaign to the tradecraft of a specific actor the program's threat model names, agree the rules of engagement and the safety stops with the system owners, and execute the campaign end to end while recording which actions produced a detection and which did not.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's CA-8(2) (full) mapping, the simulated adversary attempt conducted under agreed rules of engagement. Emulating a named actor rather than a generic attacker is what makes the result actionable, because a campaign built from that actor's documented tradecraft tests the detections the program would actually need against the threat it actually faces. The record that matters is the one kept minute by minute during execution, since reconstructing afterward which action should have alerted and did not is guesswork once the telemetry window has rolled. It is not tagged Automate for the reason the framework excludes human-led assessment work generally.

##### Purple Team Exercise Coordination

- **Description:** Run the emulation with the detection engineers in the room and the timeline shared, so a technique that fails to alert is diagnosed and the rule rewritten within the session rather than months later.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the collaborative dimension of the outcome's CA-8(2) (full) mapping and is what converts an emulation from a score into an improvement, the enhancement's value lying in what changes afterward rather than in the campaign having been conducted. Purple team sessions are deliberately not a substitute for the unannounced campaign above, which measures the program as it actually operates rather than as it operates when it knows it is being watched; a program running only purple team sessions has optimized for a cooperative adversary. It is not tagged Automate on the same human-led basis as its sibling exercise activities.

##### Detection Efficacy Findings and Remediation Tracking

- **Description:** Convert each missed or late detection into a tracked item carrying an owner, the technique that produced it, and a remediation date, and close it only after the technique has been re-executed and the detection observed to fire.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the corrective-action dimension of the outcome's CA-8(2) (full) mapping, on the same reading the Application domain's Penetration Testing outcome applies to CA-8: the control is satisfied by what the program does with the result rather than by having run the exercise. Closure by re-execution rather than by assertion is the whole mechanism, since a detection rule written in response to a finding is itself an untested assumption until the technique is run against it again. Results feed the sibling Platform-Native Threat Detection outcome's coverage review and its dashboard, which is where a validated detection is distinguished from an asserted one.

#### Correlated Threat Detection and Analytics

- **Description:** An intrusion presents itself to each single-source detector as one unremarkable event, a login here, a process there, a connection somewhere else, and it is only when those events are read against each other and against what is known about the actor that they become a campaign. Bring the program's security telemetry into one analytic surface, stand up the unified detection and correlation platform that reasons across it, author the custom detection content the program's own environment and threat model require, attach threat intelligence context to alerts as they are raised, manage the indicator lifecycle that feeds every detection platform, and deploy all of that content through a version-controlled pipeline rather than a console. This outcome owns the correlation analytics and the detection content; the platform they execute on and its retention, integrity, and time-synchronization mechanics belong to the sibling SIEM Platform capability.
- **NIST Control Mapping:** SI-4(16) (partial), SI-4(24) (partial), SI-5 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Identity Platform, Endpoint/Workstation, Network Infrastructure, Application/API, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** SI-4(16) is claimed partial for Security Telemetry Centralization and Unified XDR Platform Deployment, which together correlate the information the program's monitoring tools produce across the endpoint, network, identity, cloud, data-service, and OT surfaces; this is the second slice of the enhancement, the first being the Machine Learning domain's Production Abuse Monitoring, whose guidance records that the residual across a program's whole monitoring estate belongs to the Operate pillar and is not absorbed into its ML-serving-scoped claim. The claim remains partial because the platform mechanics that carry it, the data-source connections, correlation rule configuration, retention, and audit-log integrity, are the sibling SIEM Platform capability's when it is populated, and because that capability holds the SI-4(12) alerting residual the same ML outcome reserved. SI-4(24) is claimed partial for Indicator of Compromise (IOC) Feed Management as the program-wide indicator lifecycle, disjoint by scope from the Device and Infrastructure domain's Endpoint Detection, whose Custom File Indicators and Custom Network Indicators activities hold the enhancement for the custom indicators deployed to the EDR platform specifically; this claim covers the discovery, collection, aging, and distribution of indicators to every detection platform the program operates, and it is the mechanism through which the vendor feed the Network and Environment domain's DNS Advanced Protection consumes is actually managed. SI-5 is claimed partial for Threat Intelligence Enrichment and Indicator of Compromise (IOC) Feed Management, the receipt of threat-actor, campaign, and indicator intelligence and its internal dissemination into detection content; the Device and Infrastructure domain's Vulnerability and Patch Management holds the other slice for vulnerability advisories and security directives, and its guidance states that the internal generation and dissemination of alerts and advisories are the Operate pillar's, which this claim takes up at the detection-engineering layer. SI-5(1) is not claimed, since what is broadcast here is machine-readable detection content to detection platforms rather than advisory information to personnel. PM-16 is deliberately not claimed: the strategic threat awareness program is the Manage pillar's Threat Intelligence capability, still bare, whose own heading annotates it as the strategic and program layer complementing these two operational activities and whose Indicator Hand-Off to Detect Pillar's IOC Feed Management activity names the activity here that receives its curated output. AU-6(3) is not claimed either, program-wide audit-record repository correlation being reserved for the SIEM Platform capability by both the Device and Infrastructure domain's Extended Detection and Response (XDR) activity and the ML domain's Production Abuse Monitoring, and IR-4(4) is left with that same XDR activity, which holds it for cross-source correlation feeding endpoint response triggering rather than for the detection analytics this outcome performs. Cyber-Physical System (OT/ICS) is included in Deployment Type because normalized OT telemetry is correlated on this surface alongside IT telemetry, an analysis performed on collected records that touches no controller.

##### Security Telemetry Centralization

- **Description:** Route the security-relevant telemetry from every detection and logging source the program operates into one analytic surface with a common schema and a common entity resolution, so that a host, an account, and an address mean the same thing to every rule that reads them.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-4(16) (partial) mapping, the correlation the enhancement requires being impossible until the sources have been made comparable to one another. Entity resolution is the work that decides whether centralization produces analysis or a bigger pile: a correlation rule joining an identity-platform event to an endpoint event fails silently when the two name the same principal differently, and that failure looks exactly like an absence of malicious activity. It consumes what the sibling Comprehensive Logging capability collects and normalizes, including that capability's OT/Legacy Telemetry Ingestion and Normalization output, rather than establishing collection of its own.

##### Unified XDR Platform Deployment (detection/correlation layer; complements the Device and Infrastructure domain's Extended Detection and Response (XDR) response capability)

- **Description:** Deploy the unified detection and response platform as the program's cross-source correlation engine, configuring it to assemble related detections across endpoint, identity, network, cloud, and data-service telemetry into single prioritized incidents.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(16) (partial) mapping and is deliberately the detection and correlation half of the XDR platform, the response half being the Device and Infrastructure domain's Endpoint Response capability, whose Extended Detection and Response (XDR) activity holds IR-4(4) for the correlation that triggers its endpoint response actions. The heading's annotation records that split, and this activity does not reopen IR-4(4): what is claimed here is the analytic correlation across the program's monitoring tools, and what is claimed there is the incident view those response mechanisms fire from. It is not tagged Automate because it is an ongoing correlation layer rather than a pipeline-integrated gate, the same reading that activity applies to itself.

##### Custom XDR/Platform-Native Detection Rule Creation

- **Description:** Author the detection rules the program's own environment, mission, and threat model require and that no vendor content ships with, covering the gaps the coverage review identifies and the tradecraft the hunts and emulation exercises surface.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation: it is the authoring mechanism through which this outcome's SI-4(16) correlation content and the sibling Platform-Native Threat Detection outcome's SI-4 (partial) detection objectives are actually expressed, and claiming a control for the act of writing a rule would double-count the detections those mappings already hold. Its inputs are the three activities elsewhere in this capability that produce detection requirements, Addressing Detection Gaps, Detection Efficacy Findings and Remediation Tracking, and Hunt Finding-to-Detection-Rule Conversion, which is why it is event-driven rather than scheduled. Every rule written here is deployed through the version-controlled pipeline below rather than pasted into a console, so that what is running in the platform and what is in the repository do not diverge.

##### Threat Intelligence Enrichment

- **Description:** Attach the known actor, campaign, malware-family, and reputation context to each alert as it is raised, so that an analyst opens a finding with its provenance already present rather than assembling it by hand.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-5 (partial) mapping, the receipt of externally issued threat intelligence and its dissemination into the form the program's analysts consume it in, and it is tagged Automate for the lookup and attachment performed in the alerting path, which replaces the manual open-source research an analyst would otherwise do per alert. Enrichment is scoped to context rather than verdict: a reputation score that silently closes an alert has become a detection decision made by a third party the program did not tune, which is a different control from the one this activity provides. The strategic curation of which sources are worth subscribing to is the Manage pillar's Threat Intelligence capability, this activity consuming its output at the alerting layer.

##### Indicator of Compromise (IOC) Feed Management

- **Description:** Operate the indicator lifecycle end to end, ingesting indicators from the program's subscribed and shared sources, deduplicating and aging them against a defined confidence and expiry policy, and distributing the surviving set to every detection platform that can act on it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(24) (partial) mapping for the program-wide discovery, collection, and distribution of indicators, and part of its SI-5 (partial) mapping for the receipt of the indicator intelligence itself; it is tagged Automate for the ingestion and distribution pipeline, which replaces a manual per-platform indicator load nobody sustains at feed volume. Expiry is the part that decides whether the feed helps: an indicator set that only grows drives a false-positive rate that eventually retires the whole mechanism, so confidence tiers and aging rules are defined and recorded in the CMP rather than left to the platform's defaults. This is the activity the Manage pillar's Indicator Hand-Off to Detect Pillar's IOC Feed Management is written to deliver into, and it is disjoint from the Device and Infrastructure domain's Endpoint Detection custom-indicator activities, which deploy program-authored indicators to the EDR platform specifically rather than managing the program's indicator supply.

##### Detection-Rule-as-Code / Version-Controlled Rule Deployment Pipeline

- **Description:** Hold every detection rule in version control and deploy it through a pipeline that tests it against historical telemetry, requires a peer review, and promotes it to the platform automatically, so that rule changes are reviewed, attributable, and reversible.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is tagged Automate as a named automation-engineering practice and as the pipeline-integrated gate through which rule changes pass, and it carries no independent control citation, being the deployment mechanism for the detection content its sibling activities author rather than a detection obligation of its own. What it buys is the ability to answer why a detection stopped firing, a question a console-managed rule set cannot answer at all, and the ability to restore the prior version in the time it takes to revert a commit. Backtesting a rule against retained telemetry before promotion is what keeps the pipeline from delivering false positives faster than the console did.

#### Enterprise Threat Hunting Program (cross-source, hypothesis-driven; complements the Device and Infrastructure domain's endpoint-scoped Advanced Threat Hunting)
- **Description:** Hunting begins from the opposite premise to detection engineering, that an adversary is already present and has by definition evaded everything the program built to catch it, and it looks for what that adversary would have had to do rather than for what a rule was written to match. Establish the standing hunt capability: develop and prioritize testable hypotheses from threat intelligence, observed tradecraft, and the program's own architecture, execute them across the full breadth of centralized telemetry rather than any single source, and convert what the hunts find into durable detection content so the same tradecraft is caught automatically the next time. A hunt that ends in a report and not a rule has bought the program one lookback and nothing more.
- **NIST Control Mapping:** RA-10 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Identity Platform, Endpoint/Workstation, Network Infrastructure, Application/API, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** RA-10 is claimed partial as the cross-source, program-wide slice of the threat hunting obligation, and it is the second of two disjoint claims on the control: the Device and Infrastructure domain's Endpoint Detection outcome holds the first through its Advanced Threat Hunting activity, explicitly scoped there to endpoint telemetry, whose guidance records that the claim is partial because a program-wide hunt capability also spans the network, data, and identity telemetry those pillars own. This outcome is that program-wide capability, hunting across the correlated surface the sibling Correlated Threat Detection and Analytics outcome establishes rather than within any one sensor's data. RA-10 has no enhancements in SP 800-53 Rev 5, so the base citation is already the most specific mapping available, and the two claims are tracked jointly to demonstrate the control satisfied in full. None of this outcome's activities is tagged Automate: hypothesis-driven hunting is human-led analytical practice rather than a tool-driven scan or gate that replaces manual review, which is the same exclusion Advanced Threat Hunting states for itself and the framework applies to penetration testing and red teaming. The outcome opens no SI-4 claim, the query tooling it works through being instrumented by the monitoring outcomes elsewhere in this capability and in the Protect pillar, and no RA-3 claim, the program's risk assessment methodology being the Manage pillar's. Cyber-Physical System (OT/ICS) is included in Deployment Type because a hunt over normalized OT telemetry is a read of collected records and touches no controller, which is the same basis on which the correlation surface it queries includes that environment.

##### Hunt Hypothesis Development and Prioritization

- **Description:** Write each hunt as a falsifiable statement about what an adversary would have had to do in this program's specific architecture, derive the telemetry that would confirm or refute it, and rank the backlog by the consequence of the technique and the confidence that current detections would miss it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the establish-the-capability dimension of the outcome's RA-10 (partial) mapping, since a hunt program without a hypothesis backlog is a set of ad hoc searches that cannot be prioritized, repeated, or shown to have covered anything. A hypothesis stated so that no observation could refute it is the common failure, and the requirement that it name the telemetry that would settle it is what keeps hunts from becoming open-ended browsing. Prioritization deliberately favors techniques the coverage review marks uncovered, so the hunt program spends its time where automated detection is known to be absent rather than duplicating it.

##### Cross-Source Hunt Execution (SIEM-wide)

- **Description:** Execute each prioritized hypothesis against the full centralized telemetry surface, pivoting freely across identity, endpoint, network, cloud, data-service, and OT sources, and record the queries run and the scope covered whether or not the hunt finds anything.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's RA-10 (partial) mapping, the exercised search for indicators evading existing controls, and the heading's SIEM-wide qualifier is retained to keep the boundary against the Device and Infrastructure domain's endpoint-scoped Advanced Threat Hunting explicit at a glance. Recording the negative result matters as much as the positive one: a hunt that found nothing is evidence about a technique and a time window, and without the record the program cannot say what it has looked for. A confirmed finding is handed to the Operate pillar's Respond domain as an incident rather than worked here, this activity ending at the handoff.

##### Hunt Finding-to-Detection-Rule Conversion

- **Description:** Turn each hunt that produced a durable, repeatable signal into a detection rule authored through Custom XDR/Platform-Native Detection Rule Creation, and close the hunt only once that rule is deployed or the finding is documented as not automatable.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the disrupt dimension of the outcome's RA-10 (partial) mapping, the hunt disrupting threats persistently rather than once only when what it learned is left behind as automation. Not every finding converts, and recording why a signal is not automatable, whether it needs context only an analyst holds or produces volume no queue could absorb, is what keeps the hunt backlog from re-hunting the same ground. It is not tagged Automate: the conversion is an analyst's judgment about what generalizes, and the deployment of the resulting rule runs through the version-controlled pipeline that holds the Automate designation.

#### Deception Technology

- **Description:** A decoy has no legitimate user, no business process behind it, and no reason for anyone to touch it, which makes any interaction with one a finding rather than a signal to be scored against a baseline. Plant credentials, tokens, and accounts that exist only to be stolen, stand up decoy hosts and services that look like the targets an intruder would move toward next, and route every trigger straight to investigation as a high-confidence event. The value of this outcome is precision: it detects the adversary who has already defeated the program's signature and behavioral detection, and it does so without the false-positive cost every other detection in this capability pays.
- **NIST Control Mapping:** SC-26 (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Identity Platform, Storage/Database, Endpoint/Workstation, Network Infrastructure
- **Security Impact:** Low
- **Supplemental Guidance:** SC-26 is claimed full and maps onto this outcome part for part: the honeytoken and decoy-system activities include within the program's systems the components designed specifically to be the target of malicious attacks, and the trigger-alerting activity provides the detection and analysis of those attacks the control names. The control has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific mapping available, and it is unclaimed elsewhere in the framework, so this outcome opens it cleanly. SC-35 is deliberately not claimed, having been evaluated and found to describe a different mechanism: it obliges system components that proactively seek out network-based malicious code and malicious websites, an outbound-seeking honeyclient, whereas every component this outcome fields is a stationary inbound decoy waiting to be touched. No SI-4-family claim is opened, the trigger being generated by the decoy itself rather than by monitoring placed over traffic or hosts, and no AC-2-family claim is opened for the canary accounts, which are decoys that exist to be used illegitimately rather than accounts provisioned to a principal for a purpose the account-management controls govern. Security Impact is Low against the framework's own definition, this outcome strengthening defense in depth with the highest signal fidelity in the capability rather than closing a gap the other detection outcomes leave uncovered; its activities are correspondingly Level 3. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because fielding decoy nodes on a live process segment adds unmanaged devices to a network whose fixed and fully enumerated asset inventory is itself a control, and OT detection instead runs through the passive path the Network and Environment domain owns.

##### Honeytoken and Canary Credential Deployment

- **Description:** Plant credentials, API keys, session tokens, documents, and directory accounts that no legitimate process ever uses, in the locations an intruder searches first, and register each one so that any authentication or access attempt against it is attributable to the token that was taken.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SC-26 (full) mapping and is where the deception program returns the most per unit of effort, a credential planted in a script, a password vault export, or a shared drive costing almost nothing and reporting precisely the discovery step every intrusion performs. Placement is the whole design: a token no adversary would plausibly find reports nothing, and a token an administrator might legitimately stumble into reports a false positive that erodes trust in the mechanism. The inventory of planted tokens is held with restricted access and outside the systems they are planted in, since an intruder who finds the list learns exactly which credentials to avoid.

##### Decoy System/Honeypot Deployment

- **Description:** Stand up decoy hosts, services, shares, and cloud resources that present as the lateral-movement targets an intruder would reach for next, instrument them to record every interaction in full, and isolate them so they cannot be used as a foothold into anything real.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's SC-26 (full) mapping, including the analysis dimension, since a decoy that records the full interaction teaches the program the tradecraft in use rather than merely that someone arrived. Isolation is the safety requirement that makes the rest acceptable: a decoy is by design a system an adversary is invited to compromise, so its network position, credentials, and outbound reachability are constrained such that succeeding on it leads nowhere. Decoys are enrolled in the program's asset inventory and marked as such, so that the vulnerability and configuration-compliance processes do not spend their cycles reporting the weaknesses the decoy was built to present.

##### Deception Trigger Alerting and Investigation Routing

- **Description:** Route every deception trigger to the security operations queue as a high-severity, high-confidence alert carrying the decoy touched and the full interaction record, and hand confirmed triggers directly to the incident response process without intermediate triage scoring.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the detection dimension of the outcome's SC-26 (full) mapping, and the routing is deliberately unlike every other alert path in this capability: a deception trigger is not scored, correlated, or aged, because there is no benign explanation to weigh it against, and treating it like an ordinary alert discards the one property that justifies the outcome. The handoff runs to the Operate pillar's Respond domain, which owns the incident from that point under the IRP. Triggers are also fed to the correlation surface so that the intruder's other activity around the trigger time can be reconstructed, but the alert does not wait on that correlation to be raised.

#### User/Entity Behavior Analytics (UEBA) / Insider Threat Detection (enterprise behavioral layer; complements the Data domain's DLP insider-risk exfiltration analytics)

- **Description:** The hardest activity to detect is an authorized account doing authorized things at an unusual scale, hour, or scope, because no signature describes it and every individual action is permitted. Establish the program's insider threat capability and the behavioral analytics that serve it: profile what normal looks like for each person and each non-person account against its own history and its peer group, alert and score when behavior departs from that profile, and correlate those behavioral signals with the other indicators the insider threat function receives into an investigation the program can act on. This is the enterprise behavioral layer across the whole account population and workforce, not a view of any single data class or system.
- **NIST Control Mapping:** PM-12 (full), AC-2(12) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity Platform, Endpoint/Workstation, Application/API, Storage/Database, Compute
- **Security Impact:** High
- **Supplemental Guidance:** PM-12 is claimed full and is claimed here by prior reservation: the Data domain's Data Loss Prevention (DLP) and Monitoring outcome states explicitly that it does not claim PM-12 because the program's insider threat program and its enterprise behavioral layer are this outcome, which its own Insider Risk Behavioral Analytics activity complements with a data-centric exfiltration-risk view rather than replacing. PM-12 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific mapping available, and no other outcome in the framework claims any slice of it, which is why it is claimed full rather than partial; the personnel security, counterintelligence, and legal membership of the cross-discipline team the control requires is furnished by the PSO under JSIG and program counsel rather than designed here, which the Control Mapping Methodology's gap identification step treats as addressed outside the FSSDF's scope rather than as an unsatisfied residual needing a second claimant. AC-2(12) is claimed partial as the third and broadest slice of the enhancement, covering the general account population across both person and non-person accounts, and it is the slice both existing claimants deferred to the Operate pillar by name: the Identity domain's Emergency Access holds the break-glass population, whose guidance records that organization-wide account-usage monitoring across all account classes belongs to the Operate pillar's detection capabilities, and the Data domain's DLP outcome holds the classified-data-access behavior slice. The three are disjoint by monitored population and behavior rather than by technique, and none of them monitors what this outcome does, which is every account against its own and its peers' behavioral history. SI-4(12) is deliberately not claimed for the alerting activity, the enhancement's residual across a program's whole monitoring estate having been reserved for the SIEM Platform capability by the ML domain's Production Abuse Monitoring, and this outcome's alerting riding that platform rather than establishing a second one. Monitoring individuals is a policy decision before it is a tooling decision, so the monitored population, the retention of the behavioral record, and who may view an individual's score are settled with the PSO and program counsel before the platform is configured. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because the account population profiled here is the enterprise identity estate; operator actions on a control system are observed through the Network and Environment domain's passive path instead.

##### Behavioral Baseline Profiling

- **Description:** Build and continuously maintain a behavioral profile for every person account and every service or workload account, covering its normal access scope, volume, timing, source, and peer-group comparison, over an observation window long enough to include the program's periodic work cycles.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the monitoring half of the outcome's AC-2(12) (partial) mapping and part of its PM-12 (full) mapping, and it is tagged Automate for the profiling engine, which derives a per-principal baseline at a volume no manual characterization of the account population could reach. Including non-person accounts is the part programs most often skip and the part that pays: a service account's behavior is far more regular than a person's, so a deviation from it is both rarer and more meaningful, and service accounts are what an intruder reaches for once a person's credential has been burned. The observation window must span the program's own cycles, since a quarterly close or a scheduled bulk process learned as an anomaly will alert every time the program operates correctly, which is the same failure the Network and Environment domain's OT profiling activity guards against.

##### Anomalous Behavior Alerting and Risk Scoring

- **Description:** Score each principal's live behavior against its maintained profile, raise an alert when the deviation crosses the program's defined threshold, and record the thresholds, the contributing signal weights, and the escalation tiers in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the report-atypical-usage half of the outcome's AC-2(12) (partial) mapping and is tagged Automate for the scoring engine, which replaces a review of account activity nobody performs at this volume. A cumulative score is more useful than a per-event alert for this signal class, because the pattern that matters is an accumulation of individually unremarkable deviations rather than any single one, and a score that decays returns a principal to normal standing without an analyst having to clear it. Thresholds are set knowing that a low one produces an investigation queue over the program's own workforce, which is a cost measured in trust as well as in analyst hours.

##### Insider Threat Indicator Correlation and Investigation

- **Description:** Correlate the behavioral scores with the other indicator classes the insider threat function receives, run each correlated case through the program's defined investigation workflow with the cross-discipline participants that workflow names, and hand substantiated cases to the incident response process.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's PM-12 (full) mapping, the control's operative requirement being a cross-discipline insider threat incident handling team rather than an analytic tool, and it is Level 1 while its analytic siblings are Level 2 for exactly that reason. It consumes the Data domain's Insider Risk Behavioral Analytics output as one indicator class alongside its own behavioral scores, which is the complementary relationship that outcome's guidance describes from the other side. What may be collected about an individual, who may see it, and what standard substantiates a case are set with the PSO and program counsel rather than by the security organization alone, and a case that becomes a security incident is handed to the Operate pillar's Respond domain under the IRP while any personnel action runs through the PSO's own process.
#### Network/OT Intrusion and Anomaly Detection

- **Description:** The traffic that never crosses a cloud-native firewall is the traffic an intrusion moves through once it is inside, and on the on-premises and internal paths that firewall tier does not sit in front of the program needs sensors of its own. Deploy the network intrusion detection sensor fleet across those paths and operate it as a detection rather than an enforcement capability, bring the OT and legacy anomaly signal the Protect pillar already produces onto the enterprise detection surface so a process-network deviation can be read against IT-side activity, and define the workflow by which the anomalies both sources raise are triaged and escalated. Detection is the whole of the mandate here: nothing in this outcome sits in a traffic path or acts on a device.
- **NIST Control Mapping:** SI-4(11) (partial)
- **Deployment Type:** On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute, OT/ICS Device, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** SI-4(11) is claimed partial for Network Intrusion Detection System (NIDS) Deployment, the enhancement obliging analysis of outbound communications traffic at the system's external interfaces and at selected interior points to discover anomalies, which is what a tap-fed sensor fleet on the program's on-premises egress and east-west paths does. The enhancement is unclaimed elsewhere in the framework and was explicitly left open: the Network and Environment domain's OT/Legacy Passive Monitoring outcome declined it on the ground that it is written around outbound traffic at external interfaces while that outcome profiles interior process-network conversations in both directions. The rest of the SI-4 family in this space is deliberately untouched, each enhancement being held at a scope this outcome does not reach: SI-4(1) is the Network and Environment domain's IDPS outcome, whose cloud-native firewall advanced threat protection tier is the cloud counterpart to the sensor fleet here and is why Cloud is excluded from Deployment Type; SI-4(4) is Industrial Protocol Filtering (DPI); SI-4(7) is held at two disjoint scopes by IDPS Mode Configuration and Endpoint Detection's EDR Blocking/Enforcement Mode, and no enforcement action is taken here in any case; and SI-4(13) and SI-4(5) are held by OT/Legacy Passive Monitoring for the profiling, tuning, and operator alerting it performs on the process segments themselves. That last boundary is the one worth stating plainly, because the two look adjacent and are not: OT/Legacy Passive Monitoring collects from the taps, learns the segment's behavioral profile, tunes its models, and alerts the control room, and the OT activity in this outcome does none of those things, applying enterprise detection content to the normalized OT telemetry the sibling Comprehensive Logging capability's OT/Legacy Telemetry Ingestion and Normalization delivers so that an OT anomaly can be correlated with the IT-side activity around it. IR-4 and IR-5 are not claimed for the triage activity, incident handling and tracking being the Operate pillar's Respond domain, which this outcome hands confirmed anomalies to under the IRP.

##### Network Intrusion Detection System (NIDS) Deployment

- **Description:** Deploy tap or SPAN-fed intrusion detection sensors across the program's on-premises egress points and internal east-west paths, select and maintain the signature and protocol-anomaly rule sets those sensors run, and operate them in detection-only mode with findings forwarded to the correlation surface.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(11) (partial) mapping and is scoped to the paths the cloud-native firewall's IDPS tier does not sit in, which is what keeps it disjoint from that outcome's SI-4(1) claim rather than a second deployment of the same function. Detection-only operation is a deliberate design choice rather than a limitation: an inline device on an internal path is an availability dependency the program did not previously have, and the enforcement points the architecture already provides are the firewalls and the endpoint agents that hold the SI-4(7) claims. Sensor placement is decided by where traffic aggregates rather than by where it would be convenient to tap, since a sensor fleet with no visibility of the east-west path reports only what the perimeter already reported. It is not tagged Automate, being ongoing runtime detection rather than a pipeline-integrated gate.

##### OT/ICS-Aware Anomaly Detection

- **Description:** Author and maintain protocol-aware OT detection content on the enterprise correlation surface over the normalized process-network telemetry the logging capability delivers, so that a control-system anomaly is read alongside the identity, endpoint, and network activity surrounding it rather than only in the control room.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, and the reason is the boundary the outcome's guidance sets out: the Network and Environment domain's OT/Legacy Passive Monitoring outcome already holds SI-4(13) and SI-4(5) for the passive collection, baseline profiling, model tuning, and operator alerting performed on the process segments, and re-claiming either here would double-count a detection that outcome already owns. What is added is enterprise correlation of a signal that would otherwise stay inside the OT zone, which is the analysis this outcome contributes rather than a second collection or profiling mechanism. It remains strictly read-only over already-collected records and reaches no controller, tap, or process, so nothing here relaxes the non-disruptive constraint the Protect pillar's OT content establishes. It is Level 2 because the mandatory OT detection floor is met by the passive monitoring outcome's own alerting to the control room, and what this adds is the correlated view above it.

##### Anomaly Alert Triage and Escalation Workflow

- **Description:** Define the workflow that triages each network and OT anomaly, naming the network and control engineers who must participate in adjudicating one, the evidence collected at triage rather than at escalation, and the criteria that promote a triaged anomaly to an incident.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The workflow's value is in naming the engineer as a participant, because the question that settles most anomalies, whether this conversation had an operational reason to occur, is one no security analyst can answer alone, and on the OT side it is one only the asset owner can answer. Evidence is collected at triage because packet capture and session context age out of a sensor's own buffers on the sensor's schedule rather than the program's. Escalation hands the confirmed anomaly to the Operate pillar's Respond domain, which owns the response from that point under the IRP, and containment of an OT anomaly runs through that domain's human-in-the-loop path rather than any automated action taken here.

#### Identity Threat Detection

- **Description:** Identity is where an intrusion becomes durable, because a stolen credential outlives the malware that took it and a granted entitlement outlives the session that abused it, and the evidence of both is spread across authentication, directory, and cloud-entitlement records that nobody reads in their native form. Analyze the identity audit record, monitor authentication activity for the sign-in patterns that indicate credential abuse, identify the accounts showing compromise indications, extend that view to the cloud infrastructure entitlement layer, integrate the whole of it into the program's correlation surface, and express the resulting identity posture as a score the program can track over time. This outcome is the analysis and alerting layer over identity events; the generation of those events belongs to the sibling Comprehensive Logging capability.
- **NIST Control Mapping:** AU-6 (partial), SI-4(5) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity Platform, Compute, Application/API, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** AU-6 is claimed partial at the base as the framework's first citation of the control, scoped to the identity audit record class: Comprehensive Audit Logging and Authentication Activities Monitoring perform the review and analysis of identity audit records for indications of inappropriate or unusual activity and report the findings, which is the base control's whole obligation applied to one record class. The claim is deliberately narrow, and the two adjacent obligations are left with the siblings that own them. AU-12 is not claimed even though this outcome's first activity is named for logging, because the generation of identity audit records is the sibling Comprehensive Logging capability's, whose Infrastructure and Identity Logging outcome carries Authentication Events Capture, Identity Change Tracking, and Identity Log Retention Extension for exactly that purpose; what is defined here is the analysis layer that consumes what those activities produce, and the framework's other AU-12 claimants, in the ML domain, likewise scope their claims narrowly and record that the program's audit record generation capability generally is the Operate pillar's. AU-6(1), AU-6(3), AU-11, and AU-9 are similarly left to the sibling SIEM Platform capability, which owns the automated review integration, cross-repository correlation, retention, and audit-log integrity mechanics, and to which the Device and Infrastructure domain's Extended Detection and Response (XDR) activity and the ML domain's Production Abuse Monitoring have both already reserved AU-6(3) by name. SI-4(5) is claimed partial for Risky Sign-In Pattern Detection and Compromised Account Identification, alerting on system-generated indications of compromise, and it is the third slice of the enhancement on the split the Data domain's Database and Storage Threat Detection outcome states explicitly, by the class of system generating the indication: the first is the OT and legacy estate, the second the data services, and this one the identity platform. It is disjoint from the Identity domain's Identity Platform Protection, which holds SI-4(2) for deploying the identity threat protection tooling and its real-time analysis of the platform; that outcome defends the platform as an asset, and this one operates the detections it emits alongside the program's own authentication telemetry. AC-2(12) is deliberately not claimed here, the account-population behavioral slice being held by the sibling User/Entity Behavior Analytics (UEBA) / Insider Threat Detection outcome; the distinction is that this outcome detects the compromise of a credential and that one detects the atypical behavior of an account, and a program needs both because a legitimate user behaving unusually and an intruder behaving normally are different findings. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because control-system devices take no part in the enterprise identity estate, matching the exclusion the Identity domain applies to its own outcomes.

##### Comprehensive Audit Logging

- **Description:** Establish the identity audit record set the program's detection depends on, confirming that the authentication, directory-change, entitlement-grant, consent, and privileged-operation event classes are all present and analyzable, and review them on a defined cadence for indications of inappropriate or unusual activity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AU-6 (partial) mapping and is the review-and-analysis half of it rather than a generation claim: the sibling Comprehensive Logging capability's Infrastructure and Identity Logging outcome generates, forwards, and retains these records, and this activity establishes that the event classes detection requires are among them and that they are being read. The event set is what makes the record useful rather than merely voluminous, and the classes most often missing are the ones that matter most, a consent grant to an external application and a directory permission added outside the entitlement process being invisible in a log that records only successful sign-ins. Where a required event class is absent, the remedy is raised against that logging outcome rather than solved by a second collection path built here.

##### Authentication Activities Monitoring

- **Description:** Monitor the authentication event stream continuously across the program's identity providers, federated relying parties, and legacy authentication paths, so that every credential use is observable regardless of which path it took.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's AU-6 (partial) mapping. Coverage of the legacy and non-federated authentication paths is the part that decides whether the monitoring means anything, because an adversary selects the authentication protocol that is least watched, and a program monitoring only its modern identity provider has instrumented the path an intruder will not use. It is not tagged Automate, being ongoing observability over an event stream rather than a pipeline gate replacing a discrete manual review step, the same reading the Identity domain applies to its own monitoring and alerting activities.

##### Risky Sign-In Pattern Detection

- **Description:** Detect the sign-in patterns that indicate credential abuse, including impossible travel, anonymizing infrastructure, unfamiliar device and location combinations, password spray and credential stuffing shapes, and multi-factor fatigue prompting, and tune the risk levels those detections assign to the program's own travel and access patterns.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-4(5) (partial) mapping, the sign-in risk signal being an indication of potential compromise the identity platform generates rather than a behavioral score derived from a profile, which is what keeps it distinct from the sibling UEBA outcome's analytics. Risk levels are tuned to the program's actual operating pattern, since a workforce that routinely works from deployed locations or through a shared egress will otherwise generate a permanent volume of impossible-travel findings that trains analysts to dismiss the category. Where a risk detection is wired to a conditional access response, the enforcement decision belongs to the Identity domain's access-policy outcomes rather than to this detection activity.

##### Compromised Account Identification

- **Description:** Identify the accounts showing confirmed compromise indications by correlating risky sign-in signals with credential exposure in breach and dark-web sources, anomalous token and session activity, and post-authentication actions characteristic of takeover, and route each identified account for immediate credential and session response.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's SI-4(5) (partial) mapping. The token and session dimension is the one most often left out and the one that matters after the password has been changed, because a stolen refresh token survives a credential reset and an adversary who has registered an additional authenticator survives both. The response itself, revoking sessions, resetting credentials, and removing attacker-registered authenticators, is executed through the Identity domain's account and credential management controls and coordinated by the Operate pillar's Respond domain under the IRP, this activity ending at the identification and the handoff.

##### SIEM Platform Integration

- **Description:** Connect the identity platform's audit, risk, and detection outputs to the program's correlation surface with the entity identifiers preserved, so an identity finding can be joined to the endpoint, network, and data activity of the same principal.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation: it is the identity-source connection into the correlation surface that Security Telemetry Centralization establishes and that the sibling SIEM Platform capability's Data Source Connections activity will own as a platform mechanic, and it is recorded here because the identity-specific entity resolution is what makes the connection useful rather than merely present. An integration that lands identity events under an identifier the endpoint and network sources do not share produces a feed that correlates with nothing, which is the failure mode this activity exists to prevent. It is not tagged Automate, being a standing data-source integration rather than a gate or check that replaces a manual review step.

##### Cloud Infrastructure Identity Threat Monitoring

- **Description:** Extend identity threat detection to the cloud infrastructure entitlement layer, monitoring the role assumptions, cross-account and cross-tenant grants, entitlement escalations, and access-key usage that a cloud identity compromise expresses itself through rather than through an interactive sign-in.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The cloud entitlement layer is a separate detection surface rather than an extension of the enterprise directory, because a compromise there often involves no human sign-in at all: a workload identity assuming a role it has never assumed, a long-lived access key used from a new region, or an entitlement quietly widened through a policy edit produce no authentication event of the kind the sibling activities watch. Detection content is authored against the cloud provider's own control-plane records, which the sibling Platform-Native Threat Detection outcome's services also read, this activity adding the identity-specific analysis over them rather than a second collection. It does not reopen the Identity domain's Identity Platform Protection SI-4(2) claim, which covers the enterprise identity platform as a defended asset rather than the cloud entitlement plane.

##### Identity Security Posture Scoring

- **Description:** Compute and publish a recurring identity security posture score covering multi-factor coverage, privileged account count, stale and orphaned account volume, legacy authentication use, and standing entitlement breadth, and track its movement over time rather than only its current value.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is tagged Visualize on the structured field's own definition, a metric that surfaces posture in a consumable, actionable form, notwithstanding that its heading carries no dashboard wording; it is the identity-posture counterpart to the coverage dashboard the sibling Platform-Native Threat Detection outcome publishes. It carries no independent control citation, presenting the state of controls the Identity domain owns rather than adding a detection obligation, and it deliberately reports rather than enforces: each component of the score is remediated through the Identity domain outcome that owns it. The trend is what makes the score worth computing, since an absolute posture number invites argument about its weighting while a number moving in the wrong direction invites the question that matters.
### Comprehensive Logging
#### Infrastructure and Identity Logging
##### Control-Plane Activity Log Collection Centralization
##### Consistent Logging Coverage Enforcement (infrastructure/identity sources)
##### Authentication Events Capture
##### Identity Change Tracking
##### Identity Log Retention Extension
#### Platform and Data Service Logging
##### Resource Level Data Plane Logs
##### Log Storage Operations
##### Database Activity Auditing
##### Secrets Access Monitoring (platform data-plane logging layer; complements data pillar vault-infrastructure monitoring and identity pillar consumption/rotation monitoring)
##### NoSQL Operations Tracking
##### Other Data Services Coverage
##### Kubernetes Control Plane Logging
##### Container Runtime Monitoring
##### Container Image Tracking
##### Platform Logging Automation [A]
##### Consistent Logging Coverage Enforcement (platform/data-service sources)
#### Application and Workload Logging
##### Web Application Activities Logging
##### API Gateway Operations Monitoring
##### Serverless Function Execution Tracking
##### Business Process Workflows Logging
##### VM Monitoring Agents Deployment
##### Windows Security Event Collection
##### Linux System Log Gathering
##### Endpoint Protection Monitoring
##### Structured Application Logging
##### APM Telemetry
##### Application Security Event Logging
##### Web Application Attack Monitoring
##### Layer 7 Attack Attempt Capturing
##### API Abuse Tracking
#### Network Security Logging
##### Network Flow Logs Capturing
##### Firewall Activity Monitoring
##### DNS Query Data Collection
##### Network Event Correlation
##### Network Traffic Flow Analytics
#### OT/Legacy Telemetry Ingestion and Normalization
##### OT/Legacy Protocol Telemetry Collection (passive tap/span-based, non-disruptive)
##### Telemetry Normalization to Common Schema for SIEM Ingestion
##### Legacy System Log Format/Protocol Translation (serial, proprietary historian, etc.)
### SIEM Platform
#### SIEM Capabilities
##### SIEM Platform Deployment
##### Data Source Connections
##### Detection/Correlation Rule Configuration
##### Response Action Automation [A]
##### Dashboard Monitoring [V]
##### AI-Powered Analysis Integration [A]
#### Log Retention Strategy
##### Tiered Storage Routing (hot/cold tier assignment)
##### Long-Term/Archive Retention Policy Configuration
##### External Forwarding (to downstream systems, e.g., data lake, third-party archive)
##### Security Alert and Detection Data Retention/Archival Policy
#### Audit Log Integrity Protection
##### Write-Once/Immutable Log Storage Configuration
##### Log Administrator and System Administrator Duty Separation
##### Audit Processing Failure and Silent-Source Alerting
#### Time Synchronization
##### Windows Time Sync
##### Linux Time Sync
##### Custom NTP Servers
##### Timestamp Format Validation
##### Time Drift Monitoring
## Respond

Respond takes the findings that Detect produces and turns them into coordinated actions that contain, investigate, and neutralize threats before they affect mission capability. The domain is organized around three phases — incident preparation, incident detection, analysis, and investigation, and incident containment, recovery, and lessons learned — governed throughout by the incident response plan (IRP). Preparation establishes the standing capability, including team structure and training, security contacts, and automated notification workflows. The middle phase handles live incidents through automated ticket creation and enrichment, incident-scoped log analysis, evidence preservation, impact assessment, and severity-based escalation. The final phase executes containment and eradication through SOAR automation and isolation procedures, while reserving human approval for OT and safety-critical actions where automated response carries operational risk. A systemic lessons learned process closes each cycle, feeding improvements back into preparation so the program's response capability matures over time; the IRP is where the procedures each phase produces are consolidated into one authoritative document.

### Incident Preparation
#### Incident Response Development
##### Cloud Platform-Native Incident Response Runbook Development
##### Cloud-Native Threat Protection Platform Integration
#### Incident Response Team Structure and Training
##### Organize Team Structure
##### Develop Team Training
#### Incident Response Plan Testing and Exercises
##### Tabletop Exercise Planning and Facilitation
##### Functional Incident Response Exercise Execution
##### Exercise Findings and Plan Update Tracking
#### Security Contact Information
##### Cloud-Native Threat Protection Platform Security Contact Configuration
##### Security Contact Information Review and Update Cadence
#### Automated Notification Workflows [A]
##### Incident Notification Channel Configuration (email/chat/SMS/paging to IR team and stakeholders)
##### Monitoring Platform and Event Streaming Integration
#### Incident Reporting and External Communications
##### Regulatory/AO Incident Reporting Workflow and Timelines
##### External Stakeholder and Authority Notification Procedures
### Incident Detection, Analysis, and Investigation
#### Automated Incident Creation and Enrichment [A]
##### Automated Incident Ticket Creation from Correlated Detection Alerts [A]
##### Automated Context/Asset Enrichment (asset owner, criticality, prior incident history) [A]
##### XDR/SIEM-to-ITSM Integration for Incident Record Creation
#### Incident-Scoped Log Analysis and Investigation
##### Alert-to-Incident Correlation and Deduplication
##### Investigative Log Query and Collection (incident-scoped)
##### SIEM-Based Investigation Workbench Usage (queries, timelines, entity graphs)
#### Evidence Preservation and Forensic Capabilities
##### Evidence Collection Automation [A]
##### Forensic Analysis Tools Integration
##### Immutable Evidence Storage
##### Compliance and Legal Requirements
#### Asset Criticality and Business Impact Assessment
##### Business Impact Classifications
##### Business Impact Scoring Integration into Incident Prioritization
#### Automated Severity Scoring and Escalation [A]
##### Severity Scoring Model Definition (impact × criticality × confidence)
##### Automated Escalation Routing and Paging (severity-tiered) [A]
##### Incident Response Metrics Dashboard (MTTD/MTTR, open incidents by severity, SLA compliance) [V]
### Incident Containment, Recovery, and Lessons Learned
#### SOAR Capabilities [A]
##### SOAR Playbook Development and Automation Configuration [A]
##### SOAR-to-SIEM/Ticketing Integration
##### Automated Response Action Approval Workflow (human-in-the-loop for high-impact actions)
#### Automated Containment and Isolation Procedures [A]
##### Network Isolation Automation [A]
##### Account and Access Control Automation [A]
#### Human-in-the-Loop Containment (OT/safety-critical)
##### OT/Safety-Critical Asset Containment-Action Risk Classification (which actions are safe to automate vs. require human approval)
##### Human Approval Workflow Routing to OT/Plant Operations Personnel
##### Pre-Approved Manual Containment Runbook (safe isolation procedures per asset type, coordinated with OT operations)
#### Eradication and Threat Removal
##### Malware/Attacker-Artifact Removal and Persistence Eradication
##### Post-Compromise Credential and Secret Reset/Rotation (references identity pillar secret rotation)
##### Exploited-Vulnerability Closure Verification (prevent reinfection)
#### Classified Data Spillage Response
##### Spillage Identification and Scope Determination
##### Spillage Containment and Access Suspension
##### Contaminated Media and System Sanitization
##### Spillage Reporting and Authority Notification
#### Recovery and Return-to-Operations Validation (incident-specific; complements recover domain's backup/DR restoration)
##### Pre-Restoration Clean-State Verification
##### Post-Incident Heightened Monitoring (reinfection watch)
#### Systemic Lessons Learned Process
##### Lessons Learned Framework
##### Improvement Implementation Tracking
### Incident Response Planning
#### Incident Response Plan (IRP)
##### IRP Development and Authoring
##### IRP Review and Approval
##### IRP Periodic Review and Revision
## Recover

Recover returns affected systems and capabilities to a known good state after an incident, minimizing mission disruption and preserving continuity of operations. The domain covers backup automation and coverage, backup data protection, recovery readiness, and contingency planning as a connected whole. Backup automation and coverage ensures that in-scope systems, including OT and legacy assets, are backed up on a defined schedule and monitored for health and completeness. Backup data protection secures those backups through access controls, encryption, immutability, and geographic redundancy so that recovery data itself cannot be corrupted or destroyed by an adversary. Recovery readiness validates that the program can actually restore within its defined RTO and RPO objectives, exercising disaster recovery and manual fallback procedures. Contingency planning consolidates the objectives, procedures, and test results the other three areas produce into the contingency plan (CP), the domain's governing document. The domain closes the Operate loop by restoring the defended baseline that the Protect pillar originally established.

### Backup Automation and Coverage
#### Backup Coverage Strategy
##### Backup Scope/Coverage Requirements Definition (which systems/data classes require backup, by criticality tier)
##### Coverage Gap Analysis across Supported, Unsupported, and OT/Legacy Backup Workstreams
##### Backup Coverage Strategy Periodic Review and Update
#### Automated Backup for Supported Services [A]
##### Automated Backup Job Deployment and Scheduling [A]
##### Backup Schedule/Retention/Scope Parameter Configuration
#### Backup Unsupported Services
##### Native Backups
##### Custom Backups
#### OT/Legacy Configuration and Engineering Backup
##### Engineering Workstation/PLC Configuration Backup (passive/non-disruptive export)
##### OT Asset Firmware and Configuration Version Archival
##### OT Backup Restoration Coordination with Plant Operations (scheduled maintenance windows)
#### Backup Policy Enforcement
##### Automated Backup Policy Assignment/Binding to In-Scope Resources [A]
##### Backup Policy Definition and Scope/Retention Standards
#### Backup Health and Operations Monitoring
##### Backup Health Monitoring
##### Alert Configuration
##### Backup Integrity/Restorability Verification (checksum/corruption detection) [A]
##### Backup/DR Posture Dashboard (job success rate, RTO/RPO compliance, coverage gaps) [V]
#### Backup Compliance and Coverage Monitoring
##### Backup Policy/Retention Compliance Monitoring
##### Backup Coverage Gap Identification and Remediation
### Backup Data Protection
#### Backup Access and Operations Security
##### Access Control Configuration (complements identity pillar's privileged access management for backup admin roles)
##### Destructive Backup Operation Protection (dual-auth/MFA for backup deletion/modification)
#### Backup Data Encryption
##### Encryption Configuration (applies data pillar's default data-at-rest encryption standards to backup storage)
##### Backup Encryption Key Lifecycle Management (complements data pillar's key management plan (KMP))
#### Backup Immutability and Redundancy
##### Immutability Configuration
##### Geographic Redundancy
### Recovery Readiness
#### Recovery Objective Definition (RTO/RPO)
##### RTO/RPO Determination per System/Data Criticality Tier (informed by manage pillar's business impact analysis (BIA))
##### RTO/RPO Validation against Actual Recovery Test Results
#### Backup Recovery Testing
##### Recovery Testing Strategy
##### Recovery Procedure Validation
#### Disaster Recovery Capabilities
##### Full-Scale Disaster Recovery/Failover Exercise (system/site-level)
##### DR Exercise Findings Remediation and Plan Update
#### Alternate Site and Telecommunications Readiness
##### Alternate Processing/Work Site Designation and Agreement
##### Alternate Telecommunications Service Agreement and Redundancy
#### Manual/Fail-Safe Operational Fallback Readiness
##### Manual Operational Procedure Documentation (per critical system/process)
##### Fail-Safe/Degraded-Mode Operational Training and Drills
##### Fallback Trigger Criteria and Activation Authority Definition
### Contingency Planning
#### Contingency Plan (CP)
##### CP Development and Authoring
##### CP Review and Approval
##### CP Periodic Review and Revision
