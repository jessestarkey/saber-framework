# RS: Response

Response takes the findings that Detection produces and turns them into coordinated actions that contain, investigate, and neutralize threats before they affect mission capability. The focus area is organized around three phases, governed throughout by the incident response plan (IRP). First, incident preparation establishes the standing capability, including team structure and training, security contacts, and automated notification workflows. Second, incident detection, analysis, and investigation handles live incidents through automated ticket creation and enrichment, incident-scoped log analysis, evidence preservation, impact assessment, and severity-based escalation. Third, incident containment, recovery, and lessons learned executes containment and eradication through SOAR automation and isolation procedures, while reserving human approval for OT and safety-critical actions where automated response carries operational risk. A systemic lessons learned process closes each cycle by feeding improvements back into preparation and detection, so the program's response capability matures over time. Lastly, the IRP is where the procedures each phase produces are consolidated into one authoritative document.

## RS-1: Incident Preparation

Everything the rest of this focus area does at speed rests on decisions made slowly and in advance. These include who leads, what the procedure says to do on which platform, which channel the page arrives on and who must answer it, and which clock started running the moment the incident was discovered. Incident Preparation is that standing readiness layer. It spans the platform-specific handling procedures and the tooling they run through, as well as the response team and the training that makes its members useful on this program's systems rather than on incident response in the abstract. It also covers the exercises that test both before an adversary does, the contact records external providers use to reach the program, and the internal notification, external reporting, and cross-organization coordination paths a declared incident travels. Every determination made here is consolidated by the focus area's final capability into the incident response plan (IRP). That is where the plan-and-policy obligations of IR-1 and IR-8 are met, so no outcome in this capability restates them.

### RS-1.1: Incident Response Development

**Description:** A responder meeting a cloud provider's console or a poisoned or jailbroken model for the first time under pressure is learning the platform and containing the intrusion at once, and will do neither well. Write handling procedures for the incident types the program's cloud platforms and AI/ML serving stack actually generate, naming for each the console, API, log, or model-serving action that carries it from triage through containment, eradication, and recovery. Wire the provider's own threat protection service and the Artificial Intelligence focus area's kill-switch and rollback mechanisms into those procedures, so responders reach every response action from where they already work. This outcome produces the executable, platform-specific procedure, while the platform-independent handling policy it runs under belongs to the focus area's Incident Response Plan (IRP) outcome.

**NIST Control Mapping:**

- **IR-4 (partial):** the procedure layer of the incident handling capability, split by dimension from the endpoint-mechanism slice Endpoint Response holds. It is partial because live handling, containment, and lessons learned sit with this focus area's later capabilities.
- **Declined:** IR-4(1) is split among Automated Incident Creation and Enrichment, SOAR Capabilities, and Endpoint Response, where IR-4(4), IR-4(5), and IR-4(12) also stay. IR-4(11) is claimed by the sibling Incident Response Team Structure and Training outcome. SI-4 and SI-4(2) stay with the Detection focus area's Platform-Native Threat Detection, which enables the provider's detection service.

**Deployment Type:**

- **Cloud, Hybrid:** the two cloud-console activities are written against a provider's own incident tooling, which is why they apply more narrowly than the outcome.
- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** reached by AI/ML Incident Runbook Development, since a fielded model runs on-premises, air-gapped, or on an edge device as readily as in a cloud service.

**Affected Components:**

- **Compute:** the cloud runbooks reach virtual machines, containers, serverless workloads, and the control plane around them. Network isolation belongs to Automated Containment and Isolation Procedures, so no network sub-value is cited.
- **Object/File Storage:** the exposed storage container the cloud runbook set covers.
- **Artifact/Model Registry, Application and Service Account Identity, AI Agent Identity, AI/ML System:** cited on the strength of AI/ML Incident Runbook Development alone, which consults the model registry, acts on the serving stack, and revokes model and agent credentials.

**Security Impact:** Moderate, since the containment, kill-switch, and rollback mechanisms these procedures invoke are built and rated elsewhere, and their absence slows a responder on an unfamiliar platform rather than leaving the incident uncontained.

#### RS-1.1.1: Cloud Platform-Native Incident Response Runbook Development

**Description:** Write a runbook for each incident type the program's cloud platforms actually produce, naming the provider console and API actions that triage, contain, collect evidence from, eradicate on, and restore the affected resource, and version every runbook alongside the IRP it executes under.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the core of the outcome's IR-4 (partial) mapping. Scope the set by what the environment produces, such as a compromised access key, an exposed storage container, an unauthorized compute workload, and a control-plane privilege escalation. Each runbook names the account, role, and permission a responder needs to execute it.

#### RS-1.1.2: Cloud-Native Threat Protection Platform Integration

**Description:** Connect the cloud provider's native threat protection service into the response path by binding its findings and case objects to the program's incident record and enabling the response actions the runbooks invoke, so responders work from one place rather than from each provider's console in turn.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) mapping, connecting the provider's findings to the procedure that acts on them. Enabling and tuning the detection service stays with the Detection focus area's Platform-Native Threat Detection, so no SI-4 claim is reopened. It is Level 2 because responders can still open each provider console directly, only more slowly.

#### RS-1.1.3: AI/ML Incident Runbook Development

**Description:** Write a runbook for each AI-specific failure mode the program's fielded models can produce, such as data poisoning, prompt injection exploitation, model theft, adversarial concept drift, agentic scope violation, high-risk-action approval gate bypass, and unauthorized tool-call chaining, naming for each the detection source that raises it, the model-specific action it triggers, whether kill-switch invocation, version rollback, serving-traffic quarantine, revocation of the model's service identity and API keys, or revocation of an agent's delegated credential and forced session termination, and the point at which the model registry is consulted to identify every deployment the incident's scope reaches.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries a further slice of the outcome's IR-4 (partial) mapping, split from the cloud runbooks by platform class. Containment is ordinarily the Artificial Intelligence focus area's Rollback/Kill-Switch Mechanism rather than host network isolation, while an irreversible agentic action calls for revoking the agent's delegated credential. Agentic scope violation and unauthorized tool-call chaining name Agent Tool/API Access Scoping's reachable-set revocation and Agentic Session Timeout and Forced Termination's forced suspension, with investigation starting from Agentic AI Tool-Call and Action Logging (Application/API Logging). An approval gate bypass instead disables the agent's task-scoped credential issuance pending review of why the gate did not fire.

The model registry lookup resolves an incident to every serving deployment of the affected model version, not just the endpoint that raised the alert.

### RS-1.2: Incident Response Team Structure and Training

**Description:** An incident worked by two people who each assume the other is leading produces discussion rather than decisions. Likewise, a responder taught incident response in the abstract still does not know where this program's logs live or who can approve isolating a production system. Name the response team as a standing structure with roles, decision authorities, on-call coverage, and escalation paths settled before they are needed, and train each role against the program's own systems, runbooks, and reporting deadlines. The IRP records the structure and its authorities, while this outcome owns making the determination and building the training on top of it.

**NIST Control Mapping:**

- **IR-2 (full):** the only claim of the control in the framework. Develop Team Training delivers role-based training on assignment, on a defined cycle, and when the system changes.
- **IR-4(11) (full):** the integrated response team itself, cited at the enhancement because its subject is the team rather than the handling of any one incident.
- **IR-2(1) (full):** Develop Team Training builds simulated incidents into responder training. Incident Response Plan Testing and Exercises holds the exercise program under IR-3.
- **IR-2(2) (full):** the same activity runs that training in an exercise environment built on the program's own tools.
- **IR-9(2) (partial):** Develop Team Training gives every responder spill response training, since a classified program expects spills. Spill awareness for the wider cleared population belongs in the curriculum of Security Awareness and Training Program.
- **IR-2(3) (full):** the same training covers identifying and responding to a breach of personally identifiable information, which the privacy baseline adds.
- **Declined:** AT-3 is not claimed, since IR-2 is the purpose-built control here and the Manage pillar's Role-Based Specialized Training holds general role-based training. IR-4(6) and IR-4(7) cover the insider threat dimension, which splits like IR-9(4) does, with the personnel half at the PSO and the detection half at User/Entity Behavior Analytics (UEBA) / Insider Threat Detection.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the team is named, authorized, and trained against the program's own systems wherever the program operates.
- **Cyber-Physical System (OT/ICS):** the operations and engineering staff who would act on a control-system incident join the team and need training written against process equipment.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API, AI/ML System:** cited at the parent level because the team responds across the whole of each.
- **Industrial Controller/SCADA:** cited because the control-system training is written against process equipment, HMIs, engineering workstations, and historians.

**Security Impact:** Moderate, because the IRP records the roles and authorities and the program's operations staff would still act. What is lost is the speed and decisiveness of a response that settled who leads before the incident began.

#### RS-1.2.1: Organize Team Structure

**Description:** Name the response team's roles, the authority each holds to direct containment, notification, or system shutdown, the on-call coverage that keeps every role reachable outside business hours, and the escalation path between them, and record the result in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(11) (full) mapping. Plan coverage per facility and per enclave, since a responder who cannot be admitted to a facility is not deployable to it. Assign decisions such as isolating a production system or notifying outside the program in advance. IR-4(14) is not claimed, and IR-8 is left to the focus area's Incident Response Plan (IRP) outcome.

#### RS-1.2.2: Develop Team Training

**Description:** Build and deliver role-specific incident response training against the program's own systems, runbooks, and reporting deadlines, using simulated incidents in an exercise environment, include spill and breach response, require it of each responder before they take an on-call rotation, and repeat it on the program's defined cycle and whenever the response procedures materially change.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-2, IR-2(1), IR-2(2), and IR-2(3) (full) mappings and its IR-9(2) (partial) mapping. Train responders before they join the rotation rather than at the next annual cycle, and revise the material whenever Incident Response Development revises a runbook. The simulated incidents can share the environment Incident Response Plan Testing and Exercises uses.

#### RS-1.2.3: AI Incident Escalation Path and Model Owner Accountability

**Description:** Name the model owner as the accountable role for a model implicated in an incident, extend the response team's escalation path to route an AI-specific incident to the Manage pillar's AI/ML Governance Review Board at the severity threshold the focus area's severity model sets, record the external reporting triggers an AI incident carries beyond the program's standing regulatory obligations, and document the escalation path and accountability role in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, elaborating the escalation content Organize Team Structure names under the outcome's IR-4(11) (full) mapping. It names the model owner role and routes escalation to the AI/ML Governance Review Board, since retiring, retraining, or narrowing a model is that board's decision rather than the incident commander's. Record AI-specific external reporting triggers here, since the board carries the AO's expectations for AI failure modes.

#### RS-1.2.4: Response Capability Resourcing and Management Support

**Description:** Determine the staffing level, on-call coverage capacity, and tooling and platform budget the response capability needs to sustain the team structure's committed coverage and the training program's cadence, secure management's endorsement of that determination as a standing commitment rather than a one-time budget line, and document the resourcing determination and management support commitment in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, supplying the resources and management support element IR-8a asks the plan to state. The focus area's Incident Response Plan (IRP) outcome holds IR-8 and draws this activity in. Set staffing and on-call capacity against the roster Organize Team Structure requires and the cadence Develop Team Training sets, and state the tooling budget the runbooks assume. Capture management's endorsement as a standing commitment revisited on the outcome's review cycle.

### RS-1.3: Incident Response Plan Testing and Exercises

**Description:** A procedure nobody has executed is a hypothesis about what the program would do, and the exercise is where that hypothesis meets the people who would have to act on it. Run the response capability through discussion-based tabletops and through functional exercises that drive the actual tooling. Bring in the owners of the plans an incident would run alongside so the handoffs between them are rehearsed rather than assumed, and drive every finding to a tracked change in a runbook, a procedure, or the IRP. The measures successive exercises produce tell the program whether its response capability is improving or is only being rehearsed.

**NIST Control Mapping:**

- **IR-3 (full):** the only claim of the control in the framework, since the two exercise activities test the response capability on the program's cycle with discussion-based and functional methods.
- **IR-3(2) (full):** coordinating that testing with the Recovery focus area's Contingency Planning capability and the continuity owners it serves. The contingency side of that relationship stays with the CP family.
- **IR-3(3) (full):** Exercise Findings and Plan Update Tracking uses exercise data to measure effectiveness and improve the process.
- **Declined:** IR-3(1) is not claimed because both exercises are human-led. A program that adds automated response testing would open it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the exercises rehearse against whatever estate the program runs, with the seeded scenario in a representative environment of the same class.
- **Cyber-Physical System (OT/ICS):** a control-system incident most needs rehearsal, though the functional exercise reaches it only in discussion or simulator form.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** cited because the functional exercise drives the detection, orchestration, and ticketing stack rather than the program's data stores.
- **Compute, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the estate a seeded scenario is staged against and the surfaces a rehearsed step reaches.
- **Industrial Controller/SCADA:** cited because the control-system scenario is rehearsed against process equipment in simulator or discussion form.

**Security Impact:** Moderate, since exercises expose defects in a response capability built elsewhere without adding any capability themselves, and their absence leaves those defects to be found during a real incident.

#### RS-1.3.1: Tabletop Exercise Planning and Facilitation

**Description:** Assemble scenario packets from the incident types the program's threat model and detection coverage make most likely, facilitate the discussion-based exercise with the responders and decision-makers who would actually be in the room, and capture as a finding every decision the group could not reach.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IR-3 (full) mapping. Focus on the decisions the group cannot make, since those are the ones a real incident would stall on. Include the AO's representative, the PSO, and program counsel in at least one scenario per cycle. Draw at least one scenario per cycle from the AI incident taxonomy that Automated Severity Scoring and Escalation maintains, preferring a cross-domain failure such as a prompt injection that escalates into an agentic scope violation.

#### RS-1.3.2: Functional Incident Response Exercise Execution

**Description:** Execute a functional exercise in which responders operate the real tooling against a seeded scenario, and invite the owners of the contingency, disaster recovery, and continuity plans an incident would run alongside so the handoffs between those plans are exercised rather than assumed.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-3 (full) mapping and the core of its IR-3(2) (full) mapping, which requires the related-plan owners to take part. A functional exercise finds mechanical failures a tabletop cannot, such as revoked permissions, a redesigned console, or a silently failing paging integration. Seed the scenario into a representative environment rather than production. Exercise a control-system segment in simulator or discussion form only, which is why this activity's live execution does not reach Cyber-Physical System (OT/ICS).

#### RS-1.3.3: Exercise Findings and Plan Update Tracking

**Description:** Record each exercise finding as an owned, dated item against the specific runbook, procedure, or IRP section it changes, drive it to closure, and derive from successive exercises the measures that show whether response performance is improving.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-3(3) (full) mapping and part of its IR-3(2) (full) mapping. Give each finding an owner and a date, and keep the resulting measures accurate, consistent, and reproducible. It stays distinct from the Systemic Lessons Learned Process, which runs the same loop over real incidents, though both feed the IRP.

### RS-1.4: Security Contact Information

**Description:** When a cloud provider's own abuse or security team observes activity originating in the program's tenant, its notice goes to whatever contact the account record holds, and a default address nobody monitors turns an external warning into an unread message. Populate the security contact fields every platform and external protection provider exposes with a monitored role address and the response team's own identities. Put the whole set on a review cycle so departures and reorganizations do not quietly break the path. This is the inbound counterpart to the notification and reporting outcomes beside it, since it governs how someone outside the program reaches the response team rather than how the team reaches anyone.

**NIST Control Mapping:**

- **IR-7(2) (partial):** a populated and maintained security contact record identifies the team to external protection providers. It is partial because the sibling Cyber Defense Service Provider Alignment holds the fuller service agreement and division of responsibilities.
- **Declined:** the IR-7 base is not claimed, since a user help-desk resource differs from the provider-facing contact record kept here. Automated Notification Workflows and Cyber Defense Service Provider Alignment hold it.

**Deployment Type:**

- **Cloud, Hybrid:** the per-account, per-subscription, and per-tenant contact fields exist only where the program consumes a provider's platform.
- **On-Premises, Air-Gapped/Isolated:** reached by the review activity alone, which covers every external protection provider. Cyber-Physical System (OT/ICS) is excluded because its vendor path is held under IR-6(3) by Incident Reporting and External Communications.

**Affected Components:**

- **Cloud Account/Subscription/Tenant Boundary:** the contact fields the configuration activity sets per account, subscription, and tenant.
- **Serverless/Platform Service:** the provider-operated threat protection platform holding its own contact record. The review activity's other relationships are records rather than technical surfaces.

**Security Impact:** Low, since this path carries only the warnings an outside provider happens to send, and the program's own detection and its cyber defense service provider provide meaningful coverage of the same activity.

#### RS-1.4.1: Cloud-Native Threat Protection Platform Security Contact Configuration

**Description:** Set the security and abuse contact fields in every account, subscription, project, and tenant inside the boundary, and in the threat protection platform itself, to a monitored role address and distribution list the response team actually reads rather than to any individual's mailbox.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the identify-the-team-to-the-provider half of the outcome's IR-7(2) (partial) mapping. Most platforms hold these fields per account, so check every new account rather than setting the value once. Route notices to a monitored distribution list rather than an individual's mailbox.

#### RS-1.4.2: Security Contact Information Review and Update Cadence

**Description:** Review every security contact record the program maintains with an external provider on a defined cycle and on any change to response team membership, and verify by test message that each address still reaches a person.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the maintain-the-relationship half of the outcome's IR-7(2) (partial) mapping. Verify each record with a test message, since a valid record can still route to an empty distribution list. Its scope reaches every external protection provider, including vendors for on-premises and isolated enclaves, which is why the outcome's Deployment Type is broader than the configuration activity.

### RS-1.5: Automated Notification Workflows

**Description:** A detection that lands in a queue nobody is watching at two in the morning has not reached anyone. The interval between an alert being raised and the first responder reading it is also the part of response time a program buys down most cheaply. Configure the paths that carry a declared incident to the response team and its stakeholders on the channels each role is genuinely reachable through, and integrate the monitoring and event-streaming platforms so an incident record raises the notification itself rather than waiting for a person to relay it. The same paths serve as the intake route by which personnel report a suspected incident to the response team within the period the program requires.

**NIST Control Mapping:**

- **IR-6 (partial):** the first clause, personnel reporting suspected incidents within a defined period, through the intake path fielded here. The sibling Incident Reporting and External Communications outcome holds the second clause, and the IRP records the period.
- **IR-7 (partial):** the published user contact gives users advice and assistance on handling and reporting a suspected incident. Cyber Defense Service Provider Alignment holds the provider-side resource.
- **IR-6(1) (full):** the only claim of the enhancement in the framework. These paths carry both internal notification and transmission of the external reports, so it is claimed once here.
- **Declined:** SI-4(12) stays with the Detection focus area's SIEM Capabilities and the Artificial Intelligence focus area's Production Abuse Monitoring. This outcome routes declared incidents rather than adding a second alerting engine.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a declared incident must reach the responder on call everywhere, though an isolated enclave's out-of-band alternate cannot be an internet paging service.
- **Cyber-Physical System (OT/ICS):** a control-system incident notifies the control room over paths that are often not the enterprise ones.

**Affected Components:**

- **Serverless/Platform Service:** the notification and paging service both activities configure or bind to.
- **Security Information and Event Management (SIEM) Platform, Message Queue/Event Stream:** cited on the strength of Monitoring Platform and Event Streaming Integration alone, which binds these sources.
- **Third-Party Runtime Service Dependency:** the commercial paging provider, where an enclave can reach one. No identity sub-value is cited, since rotations come from Organize Team Structure.

**Security Impact:** Moderate, because the detection platform still raises and queues the alert and people can relay it by hand, so what is lost is the time between a detection and the first responder reading it.

#### RS-1.5.1: Incident Notification Channel Configuration

**Description:** Configure the channels each responder role and stakeholder is reachable on, including mail, chat, SMS, and paging, bind each channel to the on-call rotation and escalation tier it serves, set the acknowledgment and re-escalation behavior that applies when a notification goes unanswered, and publish the contact through which any user reports a suspected incident and gets advice on handling it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's IR-6 (partial) and IR-7 (partial) mappings and part of its IR-6(1) (full) mapping. Build acknowledgment and re-escalation into each channel, since without them it sends a notification rather than a page. Bind each path to a role and rotation rather than to named individuals.

#### RS-1.5.2: Monitoring Platform and Event Streaming Integration

**Description:** Integrate the monitoring, SIEM, and event-streaming platforms with the notification service so that an incident record crossing the program's declaration threshold raises the page on its own, and carry the incident identifier through the message so the responder arrives at the record rather than at a description of it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the core of the outcome's IR-6(1) (full) mapping and is the capability's Automate instance, removing the human relay between a raised incident and a paged responder. The paging threshold comes from the severity scoring the Incident Detection, Analysis, and Investigation capability owns. Build an out-of-band alternate path, which in an isolated enclave cannot be a commercial internet paging service.

### RS-1.6: Incident Reporting and External Communications

**Description:** Reporting obligations run on clocks that start at discovery rather than at containment, so a program that works the technical problem first and reads its obligations afterward has usually already missed one. Establish the workflow carrying incident information to the AO, the government reporting authorities, and the mission stakeholders each obligation names, with the triggering criteria and the deadline attached to every destination, and define the procedures governing what is disclosed to affected parties, service providers, and organizations in the program's supply chain. Beyond that one-way reporting, coordinate active handling work with an implicated vendor and exchange incident-specific technical context with a designated cyber defense service provider or other external correlation partner while the incident is still open. Settle here, rather than during the incident, who signs a report and who may speak for the program.

**NIST Control Mapping:**

- **IR-6 (partial):** the second clause, reporting to designated authorities, paired with the first-clause claim Automated Notification Workflows holds. The AO is the first authority, with expectations set during authorization rather than by published regulation.
- **IR-6(3) (full):** notifying the affected product's provider and other supply chain organizations, a direction nothing else in this focus area covers.
- **IR-4(10) (full):** Vendor and Supply Chain Incident-Handling Coordination coordinates joint investigation, eradication, and patch timelines with an implicated vendor. IR-6(3) covers one-way disclosure instead.
- **IR-4(8) (full):** Cross-Organization Correlation and Incident Information Sharing shares incident information with a cyber defense service provider or ISAC during an active incident. It builds on the IR-7(2) contact relationship from Security Contact Information.
- **Declined:** IR-6(2) is not claimed, since vulnerability reporting runs through Vulnerability and Patch Management without a separate incident-linked report. IR-9 stays with Classified Data Spillage Response. IR-4(15) covers public relations, which is not a reporting obligation of a classified program.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the reporting and coordination workflows are platform-independent, so they run the same way wherever the affected system sits.
- **Cyber-Physical System (OT/ICS):** included for the control-system vendor notification path held here under IR-6(3).

**Affected Components:**

- **Self-Hosted Third-Party Application (COTS), Third-Party Dependency (Embedded Library/Package), Third-Party Runtime Service Dependency:** the vendor-supplied product, embedded dependency, and external service the disclosure and coordination activities reach.
- **Industrial Controller/SCADA:** the control-system vendor relationship held here under IR-6(3). The reporting workflows are platform-independent, so no general compute, storage, or identity category is cited.

**Security Impact:** Moderate, since a missed reporting deadline or an uncoordinated disclosure has real consequences for the program but leaves no path into the system that the containment and eradication outcomes do not still close.

#### RS-1.6.1: Regulatory/AO Incident Reporting Workflow and Timelines

**Description:** Enumerate every reporting obligation the program carries to its AO, its government reporting authorities, and its contracting customer, attach to each the triggering criteria and the deadline measured from discovery, and record the workflow, the approving authority, and the report template for each in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-6 (partial) mapping. Record each deadline as measured from discovery, since a program measuring from containment will report late. Name the approving authority for each report alongside its deadline. Revisit the enumeration on the AO's cycle, since obligations change with the authorization and the contract.

#### RS-1.6.2: External Stakeholder and Authority Notification Procedures

**Description:** Define who notifies affected mission partners, product and service providers, and organizations in the program's supply chain, what may be disclosed to each at what classification, and who is authorized to speak for the program, and record the procedures in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-6(3) (full) mapping. What an uncleared vendor may be told about an incident on a classified system is decided in advance with the PSO and program counsel. The procedure executes against the Contract Security Requirements of the Third-Party and Supply Chain Governance capability.

#### RS-1.6.3: Vendor and Supply Chain Incident-Handling Coordination

**Description:** Coordinate active incident-handling activities, including joint investigation scoping, eradication and patch timelines, and the exchange of technical findings, with the implicated vendor or supply-chain organization whose product or service was the entry vector or is otherwise involved in the incident.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(10) (full) mapping, which asks for joint handling with the provider rather than notification alone. It scopes a shared investigation, agrees an eradication or patch timeline, and exchanges indicators, unlike the one-way IR-6(3) disclosure of External Stakeholder and Authority Notification Procedures. Its results feed Exploited-Vulnerability Closure Verification where the fix comes from the vendor.

#### RS-1.6.4: Cross-Organization Correlation and Incident Information Sharing

**Description:** Establish the criteria, classification handling rules, and channel by which the response team shares and receives incident-specific technical context, including indicators, scope, and technique observations, with the designated cyber defense service provider, an ISAC, or another external correlation partner while an incident is active, and record the procedure in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(8) (full) mapping, sharing incident information externally to learn whether the activity is part of a broader campaign. It builds on the IR-7(2) contact relationship of Security Contact Information and defines what travels over it. What may be shared with an uncleared partner is decided with the PSO, so author it alongside External Stakeholder and Authority Notification Procedures.

### RS-1.7: Cyber Defense Service Provider Alignment

**Description:** Most DoD and intelligence community systems do not defend themselves alone. A designated cyber defense service provider monitors them, receives their incident reports, and directs part of the response, so a program that learns the terms of that relationship during an incident is negotiating them at the worst possible time. Establish the program's subscription to its designated provider with a written agreement dividing responsibilities between the provider and the program's own response team, deliver the telemetry the provider needs to perform its share, and fix the path by which incidents, directives, and findings move between the two. For DoD systems this is the Cybersecurity Service Provider (CSSP) relationship DoDI 8530.01 requires, while intelligence community systems align with the equivalent service their element designates.

**NIST Control Mapping:**

- **IR-7 (partial):** the designated provider is the support resource offering advice and assistance the program's own team lacks. Automated Notification Workflows holds the user-facing help resource.
- **IR-7(2) (partial):** the direct cooperative relationship with the provider. The sibling Security Contact Information holds the contact record, and the two are tracked jointly.
- **IR-7(1) (partial):** the automated push and pull of provider advisories and assistance into incident tracking. It is partial because it serves the response team, while the general user help resource is held by Automated Notification Workflows.
- **SI-5(1) (partial):** Automated Provider Advisory and Assistance Access distributes the provider's security alerts and advisories through automated mechanisms. It is partial because the broadcast reaches the response team rather than the whole organization.
- **Declined:** IR-6, IR-6(3), and IR-4(8) are held by Incident Reporting and External Communications. SI-4 stays with the Detection focus area and the boundary security stack, whose telemetry this outcome delivers.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the agreement covers the whole boundary, and an isolated or control-system segment delivers telemetry by whatever approved path its isolation allows.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform, Network Telemetry/Monitoring Platform:** the sources whose telemetry the provider receives under the agreement.
- **Intrusion Detection/Prevention System (IDPS):** the sensors the provider may require at the program's boundary, including a cloud enclave's.
- **Serverless/Platform Service:** the incident tracking service Automated Provider Advisory and Assistance Access binds to the provider's feed, cited on that activity alone.

**Security Impact:** High, since the designated provider supplies external monitoring, threat intelligence, and directed response that the program's own team is not built to duplicate. A system with no provider, or with an alignment whose division of responsibilities was never written down, is defended on the assumption of coverage it does not have.

#### RS-1.7.1: Provider Service Agreement and Responsibility Division

**Description:** Execute a written service agreement with the program's designated cyber defense service provider that divides monitoring, analysis, incident handling, and reporting responsibilities between the provider and the program's own response team, and record the division in the Incident Response Plan (IRP).

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-7 (partial) and IR-7(2) (partial) mappings. State which events each side watches, who declares an incident, and whose direction prevails during one. The provider's responsibilities are inherited controls, so feed them to the Governance focus area's Inherited Control Validation and its SCTM entries.

#### RS-1.7.2: Telemetry and Sensor Delivery to the Provider

**Description:** Deliver the logs, alerts, and sensor data the service agreement specifies to the provider continuously and in the format it requires, and alert when a feed stops or falls behind.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Monitor feed health as a control, since a silently stopped feed is the most common reason a provider cannot see an attack. Telemetry leaving a classified or isolated segment travels by its approved path, such as a cross domain solution where one is required.

#### RS-1.7.3: Provider Incident Reporting and Directive Handling

**Description:** Report incidents to the provider through the channel and within the timelines the agreement and the program's reporting obligations set, and receive, track, and close the directives, alerts, and findings the provider issues to the program.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Reporting to the provider is one destination of the Incident Reporting and External Communications workflow, and this activity adds the return path. Track provider directives, such as a mandated configuration change or an indicator block, to closure against their deadlines. Raise a directive the program cannot meet with the provider and the AO.

#### RS-1.7.4: Automated Provider Advisory and Assistance Access

**Description:** Integrate the provider's advisory feed and support ticketing interface with the program's incident tracking and notification service so that provider alerts land on the matching incident record automatically and responders can open and follow an assistance request from that record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-7(1) (partial) and SI-5(1) (partial) mappings. It qualifies as Automate because it removes the person who would copy advisories into the incident record or phone for help, covering both push and pull. In an isolated enclave the feed may be a scheduled transfer over the telemetry's approved path.

## RS-2: Incident Detection, Analysis, and Investigation

A response becomes manageable at the moment an incident stops being a scatter of alerts and becomes one record with a name, a scope, an owner, and a clock. This capability covers the live analytical phase between that declaration and the first containment action. It raises and enriches the incident record, works the program's logs against it until the scope is known rather than assumed, and preserves what a later investigation or proceeding will need in a form that survives handling. It also weighs the affected assets against what the mission actually depends on and scores the result into the severity that decides who is woken and how quickly. The readiness that Incident Preparation built is consumed here rather than rebuilt, since its runbooks, team structure, notification channels, and reporting deadlines are all inputs to this work. However, nothing here takes a containment or eradication action, since those belong to Incident Containment, Recovery, and Lessons Learned. Likewise, nothing here re-fields the search and correlation machinery the Detection focus area's SIEM Platform already owns, since this capability is that platform's consumer during an incident rather than a second instance of it.

### RS-2.1: Automated Incident Creation and Enrichment

**Description:** An incident record typed by hand is late, thin, and missing the timestamp that mattered, and the analyst who typed it spent the opening half hour of the response doing data entry. Raise the record automatically from the correlated alert that warrants it, and attach the asset, ownership, and history context a responder would otherwise assemble by hand. Bind the security platforms to the ticketing system of record so that one incident exists once rather than three times under three identifiers. Carrying that record through every state change to closure is the tracking obligation this outcome puts on an automated footing.

**NIST Control Mapping:**

- **IR-5 (full):** the only claim of the control in the framework. The record raised here, carried through every state change to closure, is the tracking artifact. Production Abuse Monitoring and Network/OT Intrusion and Anomaly Detection both reserve IR-5 for this focus area.
- **IR-5(1) (full):** likewise claimed nowhere else, since the ticket-creation and enrichment automation tracks incidents and collects their information end to end.
- **IR-4(1) (partial):** the incident record raised and tracked automatically is an automated mechanism supporting incident handling, the online incident management system the enhancement's discussion gives as its example. SOAR Capabilities holds the orchestration slice.
- **Declined:** IR-4 is divided among this capability's other outcomes and Incident Preparation's. SI-4(12) stays with the Detection focus area's SIEM Capabilities outcome.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the record is raised on the same footing wherever the program operates.
- **Cyber-Physical System (OT/ICS):** a control-system incident goes into the same tracking system so the program keeps one incident history.
- **Air-Gapped/Isolated:** the record is raised in the tracking system inside the boundary.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** the detection platform that raises the record and the IT service management system it is reconciled against. Enrichment reads asset fields from the Protect pillar's inventories, so the assets themselves are not cited here.

**Security Impact:** Moderate, because an analyst can still raise and enrich the record by hand, which makes the record later and thinner but does not leave the incident untracked.

#### RS-2.1.1: Automated Incident Ticket Creation from Correlated Detection Alerts

**Description:** Configure the detection platform to open an incident record on its own whenever a correlated alert meets the program's declaration criteria, populating it with the alert, its constituent events, the entities involved, and the discovery timestamp that starts the reporting clocks.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the creation half of the outcome's IR-5 (full) and IR-5(1) (full) mappings and its IR-4(1) (partial) mapping, and is tagged Automate because it replaces manual transcription. Capture the discovery timestamp, since every external reporting deadline is measured from it. Set declaration criteria deliberately, since an over-inclusive trigger trains responders to close records unread.

For an OT-sourced correlated alert, the criteria also require confirmation from Anomaly Alert Triage and Escalation Workflow that the named engineer adjudicated the anomaly. A correlated alert with no OT-sourced constituent event opens on the criteria alone.

#### RS-2.1.2: Automated Context/Asset Enrichment

**Description:** Enrich each newly raised record automatically with the affected asset's owner, its criticality rating, its classification and enclave, and the incidents previously raised against it, drawing every field from the authoritative inventory rather than from whoever is on call.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the collection and analysis half of the outcome's IR-5(1) (full) mapping. Enrichment is only as good as the Device and Infrastructure focus area's inventory, so treat an empty owner field as an inventory defect. Include prior incident history, which turns repeated minor tickets against one host into a pattern. The criticality field comes from the Asset Criticality and Business Impact Assessment outcome.

#### RS-2.1.3: XDR/SIEM-to-ITSM Integration for Incident Record Creation

**Description:** Integrate the XDR and SIEM platforms with the program's IT service management system so an incident exists under one identifier across all of them, and keep state, ownership, and closure synchronized in both directions rather than in one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-5 (full) mapping, which needs one authoritative record. Build the integration two-way, since a one-way sync leaves the service management record stuck at its initial severity. Where an enclave cannot reach the enterprise system, its own tracker is the record of authority and reconciliation is a documented manual step.

### RS-2.2: Incident-Scoped Log Analysis and Investigation

**Description:** Knowing that a host was compromised is not knowing what the adversary did next, and the difference usually sits in records the program already holds but has not yet asked the right question of. Work the declared incident against the centralized log estate to establish what happened, in what order, and how far it reached, using the search and correlation platform the Detection focus area already fields rather than a second one stood up for investigations. Where the default logging level cannot answer the question, raise it on the affected components for the duration of the incident and return it afterward.

**NIST Control Mapping:**

- **IR-4 (partial):** the detection and analysis phase performed against an already declared incident, split by phase from the slices Endpoint Response and Incident Response Development hold. It is partial because containment, eradication, and recovery sit with Incident Containment, Recovery, and Lessons Learned, and the comparable-and-predictable clause with Automated Severity Scoring and Escalation.
- **AU-12(3) (full):** the only claim of the enhancement in the framework. Responders raise the logging level on selected components within a defined time threshold when an investigation needs more detail.
- **Declined:** AU-7 and AU-7(1) are held by the Detection focus area's SIEM Capabilities outcome, whose platform this investigation uses. AU-6 covers routine audit review, not querying a known incident's scope.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an incident is worked against the program's centralized log estate, or the instance inside an isolated enclave's boundary.
- **Cyber-Physical System (OT/ICS):** process-segment telemetry is in scope where the incident reached it, though the logging-level change reaches control-system devices only where the vendor supports it.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** cited because the query, correlation, and workbench activities work the log platform rather than the program's data stores.
- **Compute, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the components Investigative Log Query and Collection raises the logging level on under AU-12(3).
- **Industrial Controller/SCADA:** cited for that activity's control-system reach, which extends only as far as the vendor's engineering path supports.

**Security Impact:** Moderate, since the Detection focus area collects and retains the logs, and what is lost without this outcome is an established scope, which leaves eradication working from a guess about how far the adversary reached.

#### RS-2.2.1: Alert-to-Incident Correlation and Deduplication

**Description:** Set the rules by which related alerts collapse into a single incident, naming the entity, time window, and detection-signature dimensions they are grouped along, and merge an alert that a second platform raised for the same activity into the existing record instead of opening another one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IR-4 (partial) mapping, correlating alerts into an incident one level above Detection/Correlation Rule Configuration. Tune grouping in both directions, since fragmenting a campaign across many tickets hides it and merging separate intrusions gives them one scope and one closure.

#### RS-2.2.2: Investigative Log Query and Collection

**Description:** Query the centralized log platform for the entities, time windows, and record classes the incident's scope demands, preserve both the result sets and the queries that produced them with the incident record, and raise the logging level on affected components where the default cannot answer the question.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's AU-12(3) (full) mapping and part of its IR-4 (partial) mapping. Preserve each query alongside its result so a finding can be reproduced later. Return the raised logging level when the incident closes, since a permanently verbose source breaks the Log Retention Strategy sizing. On control-system devices, change logging only through the vendor's engineering path with operations concurrence.

#### RS-2.2.3: SIEM-Based Investigation Workbench Usage

**Description:** Establish the working surface responders investigate from, supplying saved query sets for the incident types the program actually sees, event timelines assembled across sources onto one clock, and entity relationship views showing what a compromised account or host reached.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) mapping. It depends on the Detection focus area's Time Synchronization outcome, since clocks that disagree will misorder an adversary's steps. Build saved query sets so a less experienced responder can work a common incident type competently.

#### RS-2.2.4: AI-Assisted Incident Timeline Reconstruction

**Description:** Build a draft timeline of a declared incident from its correlated records with an AI assistant, each event linked to the record it came from, for the analyst to confirm or correct.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's IR-4 (partial) mapping for analysis. Govern the assistant under AI Assistance in Security Functions, and treat an event with no linked record as a lead to check, not a finding. It is Level 3 because analysts reconstruct the timeline without it.

### RS-2.3: Evidence Preservation and Forensic Capabilities

**Description:** A finding an analyst is confident in but cannot show the derivation of has limited value at an inquiry and none at a proceeding, and the artifacts that would have shown it are usually the first casualties of the eradication step. Capture the volatile and non-volatile evidence an incident calls for before the systems holding it are remediated, and hold it where nobody, including the administrator of the store, can alter it. Field the tools that examine collected images and artifacts offline, and maintain the custody record and retention obligations that keep any of it usable later.

**NIST Control Mapping:**

- **IR-4(12) (partial):** the offline examination of images, memory captures, and artifacts on an isolated workstation against a copy. The other slice, the live remote-shell session, is held by Endpoint Response's Live Response activity.
- **AU-10 (partial):** the collection, access, transfer, and release of evidence, so nobody who handled an item can deny it. The Identity focus area's AI Agent Identities holds the other base slice, and the base is cited because AU-10's enhancements address information review and release rather than evidence custody.
- **Declined:** AU-9, AU-9(2), and AU-11 stay with Audit Log Integrity Protection and Log Retention Strategy, since the evidence repository runs on a legal-hold clock rather than audit retention. SI-12 sits with the Data focus area's Data Management Plan (DMP).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** evidence is captured and examined wherever the incident occurred, and an isolated enclave runs its own repository and analysis environment inside the boundary.
- **Cyber-Physical System (OT/ICS):** a control-system incident leaves evidence in controllers, engineering workstations, and historians, though collection there is human-led and operations-coordinated.

**Affected Components:**

- **Compute, Device/Workstation:** what the collection activity images, plus the cloud control-plane and configuration state it exports.
- **Backup/Archive Repository:** the retention-locked repository each capture is written to.
- **Industrial Controller/SCADA:** the controller memory, engineering workstation projects, and historian records, cited on the collection activity's OT path alone.

**Security Impact:** Moderate, because its absence costs the program the ability to show how an incident happened at an inquiry or proceeding, without leaving the adversary any foothold that containment and eradication do not still remove.

#### RS-2.3.1: Evidence Collection Automation

**Description:** Automate the capture of volatile and non-volatile evidence at incident declaration, covering memory, running process and network state, disk images, and the platform-side audit and configuration state of the affected resources, and write each capture into the evidence store with its hash before any remediation step executes.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is tagged Automate because it replaces a manual collection sequence that must run in volatility order before containment, which often loses memory. On endpoints it uses the Device and Infrastructure focus area's Live Response session, and in the cloud a volume snapshot plus a control-plane export. On a running control-system device, collection is manual, vendor-supported, and taken only with operations concurrence.

#### RS-2.3.2: Forensic Analysis Tools Integration

**Description:** Field and integrate the forensic toolchain that examines collected images, memory captures, and artifacts offline, and bind its findings back to the incident record so the analysis and the incident it belongs to do not live in separate systems.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(12) (partial) mapping, analyzing malicious code and residual artifacts against a working copy. Isolate the examination environment by construction, since detonating recovered malware is a legitimate step. In a classified program the toolchain must be procured, accredited, and staffed inside the boundary, which drives the one-time cost.

#### RS-2.3.3: Immutable Evidence Storage

**Description:** Stand up the evidence repository under a retention lock that prevents modification and deletion for the duration of the hold, restrict access to named responders under separation from the administrators of the systems the evidence came from, and record a cryptographic hash at ingest that every later verification is checked against.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity supports the outcome's AU-10 (partial) mapping by making custody records and evidence tamper-evident. Keep evidence undeletable by the source system's administrator, and hash each item at ingest. Keep this store separate from the audit log repository and accredit it at the highest classification of evidence it may hold.

#### RS-2.3.4: Compliance and Legal Requirements

**Description:** Determine with program counsel, the PSO, and the AO how long each class of evidence must be held, what triggers a legal hold and who may release one, and what the custody record must capture, maintain that record so every collection, access, transfer, and release of an item is bound to the identity that performed it, and document the retention terms and legal-hold triggers in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-10 (partial) mapping, binding each custody entry to an authenticated identity. Set default repository retention from the program's longest obligation, since holds are often placed weeks after closure. Release of classified evidence is a classification determination made with the PSO, and the determinations are consolidated into the IRP.

### RS-2.4: Asset Criticality and Business Impact Assessment

**Description:** Identical malware on two hosts describes one incident where the host runs a development sandbox and quite another where it runs the mission's primary processing chain, and a response that treats the two alike will spend its scarcest hours in the wrong place. Establish what the program's systems, services, and data actually support, rate each accordingly, and carry that rating into the incident record so prioritization follows mission consequence rather than alert volume. Maintain the rating as a property of the asset inventory rather than assigning it during the incident, since a criticality judgment made under time pressure by whoever is on call is the one least likely to be right.

**NIST Control Mapping:**

- **RA-9 (partial):** the general criticality analysis across systems, services, and data to prioritize incident response. The Artificial Intelligence focus area's robustness outcomes hold the other, ML-scoped slice. RA-9 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CP-2 and CP-2(8) belong to the Recovery focus area's Contingency Planning capability and its contingency plan (CP), though both ratings should draw from one shared asset register. RA-2 stays with the Manage pillar's Security Categorization, which bounds this rating.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** criticality is a property of the inventory, so every asset is rated against the same scheme wherever it runs.
- **Cyber-Physical System (OT/ICS):** process-segment assets use the same scheme so control-system incidents are prioritized on mission consequence alongside enterprise ones.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the systems, services, and data stores the scheme rates directly, each with a tier and a named owner.
- **Identity Platform, Network Infrastructure:** rated on the same scheme even though they support the mission indirectly, which makes them the most under-rated class.
- **OT/ICS Device:** process-segment devices carry a rating because mission consequence decides where a response spends its scarcest hours.

**Security Impact:** Moderate rather than High, because the rating enables correct prioritization without detecting, preventing, or containing anything itself. Its absence produces a response that is slow in the wrong place rather than one that never happens.

#### RS-2.4.1: Business Impact Classifications

**Description:** Rate every system, service, and data store in the inventory against a mission criticality scheme that counts what a wrong or compromised output would affect as well as an outage, states for each level the mission consequence it represents and the response commitment it carries, name an owner accountable for each rating, and record the scheme in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) mapping. Keep the scheme to three or four levels and state how few assets belong in the top one. Watch for under-rating of assets that matter indirectly, such as the identity platform, DNS, PKI, and the log pipeline. Review annually against the asset inventory, coordinated with the Recovery focus area's contingency planning owner so both read the same register.

#### RS-2.4.2: Business Impact Scoring Integration into Incident Prioritization

**Description:** Expose the criticality rating as a field the incident platform reads from the asset inventory automatically, and make it an input the severity calculation consumes rather than a note in the record's body a responder is expected to notice.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity joins the sibling's rating, Automated Context/Asset Enrichment, and Severity Scoring Model Definition so criticality actually drives severity. Decide explicitly what an asset missing from the inventory scores, since defaulting it to the lowest tier means untracked systems are never escalated.

### RS-2.5: Automated Severity Scoring and Escalation

**Description:** Severity assigned by whoever happens to be looking produces a queue ordered by analyst temperament, which is why two structurally identical incidents draw a phone call at midnight and a ticket read on Tuesday. Compute severity from the incident's own attributes against a model the program agreed to in advance, route and page on the tier that model produces, and measure the outcome so response performance is a number the program can watch move rather than an impression it defends. This outcome owns the model, the routing decision, and the measurement, while the channels a page travels over are fielded by the preceding Incident Preparation capability.

**NIST Control Mapping:**

- **IR-4 (partial):** the control's final clause, that handling rigor be comparable and predictable across organizational elements, through a severity model applied uniformly. The other partial slices are held by Endpoint Response, Incident Response Development, and Incident-Scoped Log Analysis and Investigation.
- **Declined:** SI-4(12) is already held by Production Abuse Monitoring and the Detection focus area's SIEM Capabilities. IR-6(1) stays with Automated Notification Workflows, which this outcome routes over. IR-3(3) stays with Incident Response Plan Testing and Exercises, since exercise measures differ from live response performance.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** severity is a property of the incident, so the model, routing, and measures apply unchanged across these environments.
- **Air-Gapped/Isolated:** the escalation path ends inside the boundary and the dashboard renders from the enclave's own records.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** the detection platform and IT service management system the model is applied, routed, and measured on. The paging channels belong to the preceding capability.
- **AI/ML System:** cited on the strength of AI Incident Type Taxonomy and Severity Mapping alone, whose classification terms exist only for a fielded model.

**Security Impact:** Low, since analyst triage informed by the asset criticality ratings still orders the queue, and what this outcome adds is consistency and measurement over a decision that is made either way.

#### RS-2.5.1: Severity Scoring Model Definition

**Description:** Define severity as an explicit function of the incident's assessed impact, the criticality of the assets it reaches, and the confidence that the detection is a true positive, fix the tier boundaries that function produces, and record the model, its thresholds, and its override path in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4 (partial) mapping. Include confidence as an explicit term so the model separates a high-impact certainty from a high-impact guess. Name who may override a computed severity and require the reason on the record. Bind the top tier to the deadlines in Regulatory/AO Incident Reporting Workflow and Timelines, and take the criticality term from Asset Criticality and Business Impact Assessment.

#### RS-2.5.2: AI Incident Type Taxonomy and Severity Mapping

**Description:** Enumerate the AI-specific incident types the program's fielded models can produce, such as adversarial or jailbroken output, data poisoning, prompt injection exploitation, model theft, inference manipulation, PII leakage via model output, adversarial concept drift, agentic scope violation, high-risk-action approval gate bypass, and unauthorized tool-call chaining, then map each to the severity model's tier boundaries, embed the taxonomy in the incident ticketing system so an AI-flagged record classifies consistently regardless of who is on shift, and document the taxonomy and severity mapping in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries a further instance of the outcome's IR-4 (partial) comparable-and-predictable clause, adding the incident-type term AI failure modes need. Populate each entry from the outcome that actually detects it, such as Data Poisoning Prevention and Detection, Extraction Abuse Monitoring, Model Drift Detection and Alerting, and Agentic AI Tool-Call and Action Logging (Application/API Logging). This activity maps each finding to a severity tier rather than re-detecting it.

#### RS-2.5.3: Automated Escalation Routing and Paging

**Description:** Wire the computed severity tier to the escalation path it selects so a scored record pages the on-call rotation, the response lead, or program leadership without a person deciding each time, and re-escalate automatically when a tier's acknowledgment window passes unanswered.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Automate because it removes the human relay between a scored incident and the responder. It delivers over the channels Incident Notification Channel Configuration fields, so no IR-6(1) or SI-4(12) claim is opened. Test the path for every tier, and verify it again after any change to the on-call roster or paging vendor.

#### RS-2.5.4: Incident Response Metrics Dashboard

**Description:** Build the view the security organization and program leadership read incident performance from, covering mean time to detect and to respond, open incidents by severity and by age, and adherence to the acknowledgment and reporting commitments each tier carries, and document which metrics are tracked and what each one measures in the IRP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the capability's Visualize instance, rendering what the program did with incidents rather than the alert queue. Mean time to detect depends on the discovery timestamp captured by Automated Incident Ticket Creation from Correlated Detection Alerts. Show age of open incidents by severity, which exposes what averages hide. These measures feed the systemic lessons learned process and stay separate from the IR-3(3) exercise measures.

## RS-3: Incident Containment, Recovery, and Lessons Learned

Analysis that never becomes action leaves the adversary exactly where the first alert found them. This is the phase in which a program either stops an intrusion or merely narrates it. The capability owns what is done to the incident once its record, scope, and severity exist. This includes the orchestration layer that executes a decided response the same way every time, the automated containment that separates a compromised host or account from everything it can still reach, and the human-approved path reserved for assets where an automatic action could injure someone or halt a process. It also includes the eradication that removes an adversary's footholds rather than only the one artifact that was detected, the spillage procedures that treat classified information itself as the contaminant, the verification that gates a restoration, and the review loop through which a real intrusion changes the program. The record, scope, and severity that Incident Detection, Analysis, and Investigation produced are consumed here rather than re-derived. Lastly, the determinations reached below are consolidated by the focus area's closing Incident Response Planning capability into the IRP.

### RS-3.1: SOAR Capabilities

**Description:** Executing a response from memory at three in the morning produces a different response each time, and the steps most often skipped are the ones nobody misses until the incident is over. Stand up the orchestration layer that runs the program's decided response as code, and wire it to the detection platform it takes its triggers from and to the ticket it writes its actions back to. Put an explicit approval gate in front of every action whose blast radius exceeds what the program will let a machine decide alone. This outcome owns the execution engine and its authorization boundary, while which containment actions exist and what they touch belong to the outcomes that follow.

**NIST Control Mapping:**

- **IR-4(1) (partial):** program-wide orchestration across the endpoint, identity, network, cloud, and ticketing mechanisms at once. Automated Incident Creation and Enrichment holds the incident management slice, and Endpoint Response's Automated Investigation and Response the single-agent slice.
- **Declined:** no IR-4 base claim is opened, since orchestration executes the phases that other outcomes claim. IR-4(9) covers deploying new capabilities in response to an incident, which nothing here fields.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the orchestration layer acts on the mechanisms in each environment, and an isolated enclave runs its own instance.
- **Cyber-Physical System (OT/ICS):** omitted, since orchestrated action against a control-system asset belongs to the sibling Human-in-the-Loop Containment outcome.

**Affected Components:**

- **Compute, Identity Platform, Network Infrastructure, Device/Workstation:** the platforms a playbook acts across in sequence.
- **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** cited on the strength of SOAR-to-SIEM/Ticketing Integration alone, as the trigger source and the system of record.

**Security Impact:** Moderate

#### RS-3.1.1: SOAR Playbook Development and Automation Configuration

**Description:** Encode the program's decided response to each incident type as an ordered sequence of enrichment, containment, and notification actions spanning the endpoint, identity, network, and cloud platforms, and version each playbook alongside the runbook it automates.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the core of the outcome's IR-4(1) (partial) mapping and is the capability's first Automate instance. Build each playbook against an existing runbook, scoped to incident types the environment actually produces. Exercise the set on the functional exercise cycle so API changes do not break it silently. It is Level 3 because responders executing procedures already meet the mandatory handling obligation.

#### RS-3.1.2: SOAR-to-SIEM/Ticketing Integration

**Description:** Connect the orchestration platform to the SIEM it takes its triggers from and to the ticketing system of record it writes back to, so a playbook fires from a correlated alert and every action it took lands in the incident record as an auditable entry.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4(1) (partial) mapping by supplying the automation's trigger and its record. Do not defer write-back, since an automated containment nobody can reconstruct looks like an outage of unknown cause. Write to the record Automated Incident Creation and Enrichment raises rather than opening a second one.

#### RS-3.1.3: Automated Response Action Approval Workflow

**Description:** Classify every automated response action by the disruption it can cause, let the low-impact ones execute unattended, route the rest to a named approver with the incident context, a decision deadline, and a recorded outcome before the action runs, and document the classification and approval workflow in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity sets the authorization boundary the outcome's IR-4(1) (partial) mapping depends on, deciding in advance which actions a machine may take unattended. Classify by asset class and consequence rather than by action type. Give every request a deadline and a documented default. Control-system approvals belong to the sibling Human-in-the-Loop Containment outcome.

### RS-3.2: Automated Containment and Isolation Procedures

**Description:** An adversary who reaches a second host during the twenty minutes it took to isolate the first has been handed the environment rather than denied it, since containment is the one phase of a response where elapsed time converts directly into scope. Implement the network-layer and identity-layer containment actions the program has authorized, invoking them through the enforcement points' own APIs so that a decision to contain becomes an enforced state in seconds rather than in a change ticket. Define for each action the condition that triggers it, the evidence it must not destroy, and the path by which it is reversed once the affected asset is clean.

**NIST Control Mapping:**

- **IR-4 (partial):** the containment phase, under this capability's convention of one phase per base slice. The other slices are held by Endpoint Response, Incident Response Development, Incident-Scoped Log Analysis and Investigation, and Automated Severity Scoring and Escalation.
- **IR-4(2) (full):** the only claim of the enhancement in the framework. Both activities dynamically reconfigure access control lists, firewall and gateway filters, and intrusion prevention parameters.
- **AC-2(3) (partial):** the policy-violation trigger applied to an account an incident has shown is compromised. Account Lifecycle and Identity Data Quality and Application and Service Account Identities hold the other triggers, and the three are tracked jointly.
- **AC-2(13) (full):** unheld elsewhere, disabling the accounts of individuals found to pose significant risk within a defined period. User/Entity Behavior Analytics (UEBA) / Insider Threat Detection supplies the discovery.
- **Declined:** IR-4(5) automatically disables the system itself and stays with Endpoint Response's Device Isolation, while reconfiguring enforcement points around a running system is IR-4(2). AC-12 stays with Continuous Authentication, since this outcome revokes sessions administratively. SC-7 and its enhancements belong to the Network and Environment focus area, whose boundaries this outcome operates.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the network and identity enforcement points exist in each environment, and an isolated enclave contains through its own instances.
- **Cyber-Physical System (OT/ICS):** omitted, since automatic containment of process-control assets is what Human-in-the-Loop Containment exists to prevent.

**Affected Components:**

- **Segmentation Policy, Network Firewall, Network Access Control (NAC), DNS Infrastructure:** the network enforcement points Network Isolation Automation reconfigures through their APIs.
- **Identity Lifecycle and Governance, Human Authentication, Privileged Access Management:** the identity enforcement points Account and Access Control Automation acts through to disable accounts, revoke sessions, and strip privileged roles.
- **Compute, Device/Workstation:** the assets containment acts on. Compute stays at the parent level because quarantine reaches servers, containers, and agentless workloads alike.
- **Application/API:** omitted, since session and token revocation is an identity-platform action rather than an application change.

**Security Impact:** High

#### RS-3.2.1: Network Isolation Automation

**Description:** Implement the network-layer containment actions the program has authorized, namely moving a compromised host into a quarantine segment, revoking its cloud security group membership, and pushing block rules for adversary infrastructure to the firewall, network access control, and DNS enforcement points through their own APIs.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's IR-4(2) (full) mapping and part of its IR-4 (partial) containment slice, and is tagged Automate. Act at the switch, firewall, network access control system, and cloud security group, which reaches hosts no agent runs on. Keep management and telemetry paths open in the quarantine segment. Write the reversal path alongside each action.

#### RS-3.2.2: Account and Access Control Automation

**Description:** Disable an account that an incident has established as compromised or whose holder it has identified as a significant risk, revoke its active sessions and refresh tokens, force reauthentication, strip the privileged role assignments an adversary would otherwise retain, and define the reinstatement path each of those actions is reversed through.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-2(3) (partial) and AC-2(13) (full) mappings and the remainder of its IR-4 (partial) and IR-4(2) (full) coverage, and is tagged Automate. Revoke live sessions and refresh tokens along with disabling the account, and strip privileged role assignments too. Define a reinstatement path with an owner.

### RS-3.3: Human-in-the-Loop Containment

**Description:** Isolating a controller mid-process can do more damage than the intrusion that prompted it, and no security argument survives an incident in which the response injured someone or destroyed a batch. Decide in advance, per asset class, which containment actions are safe to take at all and which of those a machine may take unattended, and route everything else to the operations authority who owns the physical process. Hold a written isolation procedure for each asset type that operations has already agreed to. For these assets the slower path is the correct one rather than a concession to their limitations.

**NIST Control Mapping:**

- **IR-4(3) (full):** the only claim of the enhancement in the framework. The classification identifies incident classes, the routing sets who authorizes each action, and the runbook supplies the predefined action, such as fallback to manual mode. Endpoint Response defers containment of non-agentable OT and legacy assets to this path.
- **Declined:** no IR-4 base slice is opened, since Automated Containment and Isolation Procedures holds the containment phase and IR-4(3) fits this scope more precisely. Safety engineering is a systems-engineering discipline outside the SABER's scope.

**Deployment Type:**

- **On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the safety-critical and process-control assets sit on program-operated infrastructure and in isolated enclaves.
- **Cloud:** omitted, since those assets are not on provider infrastructure. A disruptive cloud containment goes through the SOAR Capabilities approval workflow instead.

**Affected Components:**

- **Industrial Controller/SCADA:** the HMIs, engineering workstations, and historians the activities cover. General-purpose compute and workstations are contained through Automated Containment and Isolation Procedures, so neither is cited.
- **OT/ICS Zone-Conduit Segmentation (IEC 62443):** the zone and conduit boundaries a manual isolation procedure acts on in fallback-to-manual mode.

**Security Impact:** High

#### RS-3.3.1: OT/Safety-Critical Asset Containment-Action Risk Classification

**Description:** Rate every available containment action against each class of safety-critical and process-control asset by the physical and mission consequence of taking it, and record in the IRP which actions may execute unattended, which require an operations approval, and which are prohibited outright.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the identification half of the outcome's IR-4(3) (full) mapping. Perform it with the engineering and operations organizations, who know what de-energizing a segment does. State the prohibited category explicitly, and treat any asset whose classification cannot be established as requiring approval by default.

#### RS-3.3.2: Human Approval Workflow Routing to OT/Plant Operations Personnel

**Description:** Route every containment action the classification marks as requiring approval to the control room or operations authority on shift, carrying the incident context and the specific action requested, and hold the action until that authority answers or the fallback the IRP records applies.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the authorization half of the outcome's IR-4(3) (full) mapping. It routes to whoever holds the process at that moment, a shift role, rather than to the response team's own authority. Deliver requests over a path the control room actually watches. Record in the IRP what happens when no authority answers inside the window.

#### RS-3.3.3: Pre-Approved Manual Containment Runbook

**Description:** Write, for each asset type in the process segment, the manual isolation procedure operations has already agreed to, naming the step sequence, the safe process state each step requires, and the fallback-to-manual-control mode the segment runs in while the isolation holds.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the predefined-action core of the outcome's IR-4(3) (full) mapping, describing fallback-to-manual and orderly degradation for the program's own equipment. Get operations to pre-approve each procedure during planning, not during the incident. Rehearse the set only in the discussion or simulator form Functional Incident Response Exercise Execution reserves for control-system segments. It is Documentation because the deliverable is the countersigned procedure.

### RS-3.4: Eradication and Threat Removal

**Description:** Evicting an adversary from the host they were found on while leaving them a valid credential, an unpatched service, and a scheduled task inconveniences them rather than removes them, and their return will look like a new incident to everyone except them. Remove every foothold the incident's established scope accounts for, force the reset of every credential and secret that scope could have exposed, and close the vulnerability the intrusion entered through everywhere it exists rather than on the compromised host alone. None of it begins until the evidence the preceding capability preserves has been collected, since eradication destroys the artifacts an investigation still needs.

**NIST Control Mapping:**

- **IR-4 (partial):** the eradication phase under this capability's per-phase convention, disjoint from the containment slice Automated Containment and Isolation Procedures holds.
- **IA-5 (partial):** the event-triggered clause, resetting authenticators after a confirmed compromise. Credential Management and Secrets and Credentials Protection hold the other slices, and the base is cited because no enhancement covers a reset across every authenticator class.
- **Declined:** SI-3 is held by the Device and Infrastructure, Application, and Artificial Intelligence focus areas' scanning mechanisms, which this outcome invokes. SI-2 and RA-5 stay with Vulnerability and Patch Management, the same boundary behind declining IR-6(2).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** eradication follows the incident's established scope wherever it reached.
- **Cyber-Physical System (OT/ICS):** a compromised engineering workstation or controller must be cleaned before its segment returns, though process equipment needs a vendor-supported reflash with operations concurrence.

**Affected Components:**

- **Compute, Device/Workstation, Application/API:** the hosts, workstations, and services footholds are removed from and the exploited vulnerability is closed on.
- **Artifact/Model Registry, Secrets Vault:** cited because the outcome reaches only the registry a rebuilt image is republished to and the vault holding rotated secrets.
- **Identity Platform:** malicious application registrations, consent grants, and federation trusts are removed here, and credential and token resets run through it.
- **Network Infrastructure:** the exposed service or misconfiguration an intrusion entered through is closed at the network layer too.
- **OT/ICS Device:** kept at the parent level because reflash reaches controllers while compensating controls cover the unpatchable legacy estate.

**Security Impact:** High

#### RS-3.4.1: Malware/Attacker-Artifact Removal and Persistence Eradication

**Description:** Remove from every affected system the adversary's implants, dropped artifacts, and persistence footholds, covering scheduled tasks, services, startup entries, container images, serverless function code, and the identity-side persistence of malicious application registrations and consent grants.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the core of the outcome's IR-4 (partial) eradication slice. Hunt for every persistence mechanism, including identity-side footholds such as a malicious application registration, a consented OAuth grant, or an added federation trust. Rebuild from a known-good image on stated criteria where the compromise reached the operating system's trust boundary. On a control-system device, the equivalent is a vendor-supported reflash in a maintenance window.

#### RS-3.4.2: Post-Compromise Credential and Secret Reset/Rotation

**Description:** Determine from the incident's established scope every credential, token, key, and secret the adversary could have reached, force the reset or rotation of each through the mechanisms the Identity focus area already fields, and verify that no consumer of a rotated secret is still presenting the old one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5 (partial) mapping and part of its IR-4 (partial) eradication slice. It executes through Secrets and Credentials Protection, Credential Management, and Key Lifecycle Automation, defining only the blast radius, ordering, and verification. Scope by what the adversary could have reached rather than what they were seen using. Order rotation of chained secrets so consumers are updated before the vault credential changes.

#### RS-3.4.3: Exploited-Vulnerability Closure Verification

**Description:** Identify the vulnerability, misconfiguration, or exposed service the intrusion entered through, drive its remediation to closure on every instance in the environment rather than on the compromised host alone, and verify by rescan or test before the affected systems return to service.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) eradication slice. Drive closure across every host the initial access vector exists on, not just the compromised one. Verify by rescan or test rather than by a completed change record. Where no fix exists, record the compensating control against the incident and carry it into the Vulnerability and Patch Management backlog.

### RS-3.5: Classified Data Spillage Response

**Description:** Classified information landing on a system not accredited to hold it is the one incident class in which the data itself is the contaminant, and its cost grows with every replica, index, and backup taken after it arrived. Establish what spilled and everywhere it propagated, isolate the contaminated systems, suspend the access paths that reached them, and sanitize or destroy what cannot be cleaned in place. Report the spill to the authorities whose deadlines govern it over a path that does not run through the contaminated systems. Treat the sequence as ordered, since a spill contained after the nightly backup has replicated it has multiplied the sanitization work rather than reduced it.

**NIST Control Mapping:**

- **IR-9 (full):** the only claim of the control in the framework, reserved here by Incident Reporting and External Communications. The four activities carry its clauses in turn: identification, isolation, eradication, and responsibility assignment with out-of-band alerting.
- **IR-9(3) (full):** keeping personnel impacted by a spill working while contaminated systems are corrected, through the clean replacements the sanitization activity names.
- **IR-9(4) (partial):** the system-side half, suspending the accounts and access paths that reached the spilled information. The personnel-security half, debriefing and adjudication, is held by the PSO outside the SABER's scope.
- **Declined:** IR-9(1) is withdrawn in Rev 5 and folded into the base. IR-9(2) responder training is held by Incident Response Team Structure and Training. MP-6 and MP-6(1) stay with Resource Decommissioning Governance and Media Protection Policy and Procedures, which execute any destruction of contaminated media.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** a spill is a transfer error rather than a hosting one, and it is most consequential in an air-gapped enclave's cross-domain path.

**Affected Components:**

- **Object/File Storage, Backup/Archive Repository, Search Index:** the repositories and derived copies a spill spreads into, each traced and cleaned separately.
- **Removable Media:** added on the strength of Contaminated Media and System Sanitization alone, since portable media needs its own sanitization method.
- **Virtual Machine/Server, Managed Device (Laptop/Desktop):** cited because the contaminated hosts are servers and endpoints rather than the whole compute estate.
- **Identity Lifecycle and Governance:** the accounts and access paths that reached the spill are suspended rather than deleted, preserving the record of who was exposed.
- **Segmentation Policy:** cited because isolation is a segmentation action rather than a routing, wireless, or perimeter change.
- **Cross-Domain/Boundary Transfer:** the guard or transfer mechanism the information usually arrives through, traced by identification and stopped by containment.

**Security Impact:** High

#### RS-3.5.1: Spillage Identification and Scope Determination

**Description:** Establish exactly what classified information was introduced, at what classification and under what caveats, and trace every system, mailbox, share, backup, index, and endpoint cache it reached after it arrived.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the identification clauses of the outcome's IR-9 (full) mapping. Trace derived copies, such as search index snippets, later backups, replicas, endpoint caches, and forwarded mail, since each needs its own sanitization. The original classification authority determines the actual classification, and scoping proceeds on the conservative assumption meanwhile. Search using the Data focus area's labeling and classification.

#### RS-3.5.2: Spillage Containment and Access Suspension

**Description:** Isolate every contaminated system and component from further replication, suspend the accounts and access paths that reached the spilled information, and hold both in place until the PSO and the AO authorize release.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the isolation clause of the outcome's IR-9 (full) mapping and the whole of its IR-9(4) (partial) mapping. Stop replication first, including backup jobs, replication targets, and synchronization clients. Suspend rather than delete accounts and mailboxes, preserving the exposure record the PSO needs. Only the PSO and the AO release a suspended system or account.

#### RS-3.5.3: Contaminated Media and System Sanitization

**Description:** Sanitize or destroy every contaminated system, volume, and piece of media by the method the spilled information's classification requires, verify and record each action, and stand up the clean replacements affected personnel keep working from while the corrective action runs.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the eradication clause of the outcome's IR-9 (full) mapping and the whole of its IR-9(3) (full) mapping through clean replacement hardware. Choose the method from the classification and media type together, and expect destruction for high-classification information on flash-backed media. Verify and record every action. Replacement hardware and media destruction drive the one-time cost.

#### RS-3.5.4: Spillage Reporting and Authority Notification

**Description:** Report the spill to the PSO, the ISSM, the AO, and the original classification authority inside the deadline each imposes, using a communication path that does not traverse the contaminated systems, and record in the IRP the roles accountable for spill response and the notification path each uses.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the responsibility-assignment and alerting clauses of the outcome's IR-9 (full) mapping. Report over an out-of-band path, never over the system holding the spill. Spill reporting runs to the PSO and the original classification authority, separate from the IR-6 workflow, and the IRP records both side by side. Name the accountable roles by position.

### RS-3.6: Recovery and Return-to-Operations Validation

**Description:** Restoring a system from an image taken after the adversary was already inside returns the intrusion to production alongside the service, on a schedule the program chose itself. Before any restoration begins, verify that its source predates the earliest confirmed adversary activity and carries none of the artifacts eradication removed, then watch the recovered systems, accounts, and paths at a raised monitoring level for a defined period after they return to service. This outcome supplies the incident-side gate and the post-return watch, while the backup, restoration, and disaster recovery machinery itself belongs to the Recovery focus area.

**NIST Control Mapping:**

- **IR-4 (partial):** the recovery phase of the first clause and the whole of the second, coordinating incident handling with contingency planning through a verification gate before restoration. The other partial slices are held by its siblings and the earlier capabilities.
- **SI-4 (partial):** the clause requiring monitoring levels to change with risk, which no surface-scoped SI-4 slice covers. The other slices are held across both pillars by monitoring surface.
- **Declined:** CP-2, CP-10, and the rest of the CP family stay with the Recovery focus area, whose System Restoration and Reconstitution performs restoration once this outcome approves it. IR-3(2) stays with Incident Preparation, since it covers exercise coordination.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** return to service is validated wherever the incident reached, and a control-system segment is validated jointly with operations before handback.

**Affected Components:**

- **Compute, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the recovered systems, accounts, and paths the clean-state gate and raised monitoring apply to.
- **Backup/Archive Repository:** the backup, image, or rebuild source the pre-restoration verification checks.
- **Security Information and Event Management (SIEM) Platform:** added on the strength of Post-Incident Heightened Monitoring alone, which configures the raised level on the detection platform.
- **Industrial Controller/SCADA:** cited because the joint validation before handback covers the segment's controllers, HMIs, and historians.

**Security Impact:** Moderate, because eradication and the Detection focus area's ongoing monitoring partially compensate, though restoring from a compromised source without this gate can put the intrusion back into production.

#### RS-3.6.1: Pre-Restoration Clean-State Verification

**Description:** Verify before any restoration begins that the backup, image, or rebuild source predates the earliest confirmed adversary activity and carries none of the artifacts the eradication step removed, and gate the Recovery focus area's System Restoration and Reconstitution on that verification rather than letting the two run in parallel.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the coordination clause of the outcome's IR-4 (partial) mapping. Compare restoration sources against the earliest confirmed adversary activity date. Raise a backup retention depth beyond plausible dwell time against the Recovery focus area's backup coverage. Where no clean source exists, settle in advance on rebuilding from a golden image with selective data restoration.

#### RS-3.6.2: Post-Incident Heightened Monitoring

**Description:** Raise the monitoring level on the recovered systems, accounts, and network paths for a defined period after return to service, watching specifically for the indicators this incident produced, and return the level to baseline on a decision recorded against the incident record rather than by drift.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and the recovery-phase portion of its IR-4 (partial) mapping. Promote this incident's indicators to alerting for a stated period, handing durable ones to Indicator of Compromise (IOC) Feed Management. Record the decision to stand down against the incident record. Reinfection inside the window reopens the original incident.

### RS-3.7: Systemic Lessons Learned Process

**Description:** Every real incident is a paid assessment of the program's defenses, and most of what it bought is lost in the fortnight after the record closes. Convene a structured review after the incidents the program's criteria call for, produce findings against the detection that missed it, the procedure that slowed it, and the architecture that permitted it, and drive each finding to a closed change in a runbook, a playbook, a detection rule, a control, or the IRP. Findings that are not owned, dated, and tracked are observations, and a program that produces them without closing them has documented its defects rather than removed them.

**NIST Control Mapping:**

- **IR-4 (partial):** the third clause, incorporating lessons learned into procedures, training, and testing and implementing the changes. The rest of IR-4 sits with the seven other slices.
- **Declined:** IR-3(3) stays with Incident Response Plan Testing and Exercises, since this loop runs over real incidents and both feed the IRP separately. CA-5 stays partial with STIG Risk Tracking, and a finding that proves to be a control deficiency is entered there.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the review runs over any incident the criteria capture, wherever the affected systems sit.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** the detection and orchestration rule sets a finding may be closed against.
- **Self-Hosted Third-Party Application (COTS):** the work-tracking system improvement items close on. Architectural fixes count against the outcome that owns the control, so no compute, network, or endpoint category is cited.

**Security Impact:** Moderate rather than High, because the loop compounds the program's defenses over time without detecting, containing, or removing anything itself. Its absence produces a program that responds to the same incident indefinitely rather than one that cannot respond at all.

#### RS-3.7.1: Lessons Learned Framework

**Description:** Define the review that follows an incident, naming which severity tiers trigger one, how soon it convenes, who attends, and the blameless format it runs in, require each review to produce findings against the detection, the procedure, and the architecture rather than against the responders, and document the review framework in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the incorporation half of the outcome's IR-4 (partial) mapping. Set the review threshold low enough to learn from more than catastrophes, and convene within a set interval. Use a blameless format so responders report runbook defects. Include the performer engineers who own the affected system, keyed to the tiers in Severity Scoring Model Definition.

#### RS-3.7.2: Improvement Implementation Tracking

**Description:** Record every lessons-learned finding as an owned, dated item against the specific runbook, playbook, detection rule, control, or IRP section it changes, drive it to closure on the program's normal work-tracking path, and report closure rate and item age alongside the response measures the preceding capability publishes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the implement-the-resulting-changes half of the outcome's IR-4 (partial) mapping. Route items onto the engineering organization's own backlog rather than a security-only list. Report closure rate and age into the Incident Response Metrics Dashboard alongside response performance.

#### RS-3.7.3: Cross-Incident Pattern Analysis

**Description:** Compare closed incident records and exercise reports with an AI assistant to find root causes that recur across them, and bring each recurring cause to the lessons-learned review as a candidate finding.

**Control Type:** Process

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's IR-4 (partial) mapping for lessons learned. Govern the assistant under AI Assistance in Security Functions, and cite the incidents behind each pattern so reviewers can check it. It is Level 3 because a pattern needs more incidents than most programs see in their first year.

## RS-4: Incident Response Planning

Incident Response Planning is where the determinations the focus area's other three capabilities reached stop being local to the outcome that produced them and become one document a responder can read. Preparation settled who leads and who must be told, detection and analysis settled how an incident is scoped, rated, and escalated, and containment settled what may be done to an affected asset and on whose approval. However, none of those decisions survives contact with a live incident if the only record of it is the outcome that made it. The capability holds a single outcome, the incident response plan (IRP), and it spans authoring that document, approving and issuing it, and running the revision cycle that keeps it accurate as the capabilities feeding it change.

### RS-4.1: Incident Response Plan (IRP)

**Description:** The incident response plan (IRP) is the Response focus area's governing plan-type deliverable, and it consolidates everything the focus area decided in advance so that nobody has to rediscover it under time pressure, namely the response team's roles and decision authorities, what counts as a reportable incident and the deadline attached to each reporting obligation, the criticality and severity models that drive escalation, the evidence-handling and retention terms, the containment actions permitted on safety-critical assets and the fallback when no approval arrives, the spillage notification paths, and the measures by which the capability is judged. Author it as the platform-independent policy layer the focus area's platform-specific runbooks execute under, approve and distribute it to the personnel and organizational elements it names, and revise it as the determinations feeding it change. It consolidates rather than originates, with each contributing outcome naming the deferral from its own side, and it stops where the Recovery focus area's contingency plan (CP), a separate deliverable, begins, since the IRP governs response to an adversary while the CP governs restoration of the mission, a division the exercise outcome rehearses across plan owners. It is the artifact an assessor reads to understand how this program responds, and the reference every outcome recording a determination "in the IRP" resolves to.

**NIST Control Mapping:**

- **IR-1 (partial):** the incident-response-specific procedures slice. The Manage pillar's Security Policy Framework holds the family-level policy, and IR-1 has no enhancements in SP 800-53 Rev 5.
- **IR-8 (full):** claimed full because IR-8's subject is the plan itself, and the three activities cover IR-8a through IR-8e. The plan elements are drawn from determinations the focus area's other capabilities reached, such as Organize Team Structure and Severity Scoring Model Definition.
- **IR-8(1) (full):** the plan's breach procedures decide whether affected individuals must be notified, assess the harm, and identify the privacy requirements that apply. The privacy baseline selects the enhancement for any system that processes personally identifiable information.
- **Declined:** The IR-7 base is held by Automated Notification Workflows and Cyber Defense Service Provider Alignment.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the IRP governs the program as a whole wherever its estate operates.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the plan carries OT containment rules, the no-answer fallback for operations approval, and spill reporting roles and paths that exist only for these environments.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the plan is the platform-independent policy layer, so it governs response on every asset class.
- **OT/ICS Device:** the safety-critical containment rules and operations-approval path exist for this class alone.
- **AI/ML System:** the AI incident types and severity mapping, the model owner role, and the AI/ML Governance Review Board escalation path are consolidated here.

**Security Impact:** Moderate

#### RS-4.1.1: IRP Development and Authoring

**Description:** Author the incident response plan, consolidating the team structure and authorities, handling and reporting procedures, reportable-incident definitions, criticality and severity models, evidence and retention terms, OT containment rules, breach procedures for personally identifiable information, and response measures produced across the focus area's other three capabilities into a single governing document, and mark and store it at the classification and access restriction its content requires.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the plan-development clause of the outcome's IR-8 (full) mapping together with its protection clause, IR-8e, the IR-8(1) (full) mapping for breach procedures, and the procedures clause of its IR-1 (partial) mapping. Mark, store, and restrict the plan, since it would help an adversary who obtained it. Author it after the determinations it consolidates exist. IRP Periodic Review and Revision keeps it current afterward.

#### RS-4.1.2: IRP Review and Approval

**Description:** Route the drafted IRP through stakeholder review, secure formal approval from the accountable authority, and distribute the approved plan to the response personnel and organizational elements it names.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries IR-8a.9 and IR-8b of the outcome's mapping. Distribute the approved plan to the people who must use it. Approval fixes the approving roles and the frequency IRP Periodic Review and Revision runs on.

#### RS-4.1.3: IRP Periodic Review and Revision

**Description:** Review the IRP on the cadence its approval fixed, revise it for changes in the response team, reporting obligations, criticality and severity models, covered systems, or problems an incident or exercise exposed, and send each revision to everyone holding a copy.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries IR-8c and IR-8d of the outcome's mapping and supersedes the One-Time issuance produced by IRP Development and Authoring. Treat the annual cadence as a floor, and absorb items from Exercise Findings and Plan Update Tracking and Improvement Implementation Tracking as they arrive. A change to team membership or a reporting deadline also triggers revision.

