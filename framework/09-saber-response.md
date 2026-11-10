# RS: Response

Response takes the findings that Detection produces and turns them into coordinated actions that contain, investigate, and neutralize threats before they affect mission capability. The domain is organized around three phases, governed throughout by the incident response plan (IRP). First, incident preparation establishes the standing capability, including team structure and training, security contacts, and automated notification workflows. Second, incident detection, analysis, and investigation handles live incidents through automated ticket creation and enrichment, incident-scoped log analysis, evidence preservation, impact assessment, and severity-based escalation. Third, incident containment, recovery, and lessons learned executes containment and eradication through SOAR automation and isolation procedures, while reserving human approval for OT and safety-critical actions where automated response carries operational risk. A systemic lessons learned process closes each cycle by feeding improvements back into preparation, so the program's response capability matures over time. Lastly, the IRP is where the procedures each phase produces are consolidated into one authoritative document.

## RS-1: Incident Preparation

Everything the rest of this domain does at speed rests on decisions made slowly and in advance. These include who leads, what the procedure says to do on which platform, which channel the page arrives on and who must answer it, and which clock started running the moment the incident was discovered. Incident Preparation is that standing readiness layer. It spans the platform-specific handling procedures and the tooling they run through, as well as the response team and the training that makes its members useful on this program's systems rather than on incident response in the abstract. It also covers the exercises that test both before an adversary does, the contact records external providers use to reach the program, and the internal notification, external reporting, and cross-organization coordination paths a declared incident travels. Every determination made here is consolidated by the domain's final capability into the incident response plan (IRP). That is where the plan-and-policy obligations of IR-1 and IR-8 are met, so no outcome in this capability restates them.

### RS-1.1: Incident Response Development

**Description:** A responder meeting a cloud provider's console or a poisoned or jailbroken model for the first time under pressure is learning the platform and containing the intrusion at once, and will do neither well. Write handling procedures for the incident types the program's cloud platforms and AI/ML serving stack actually generate, naming for each the console, API, log, or model-serving action that carries it from triage through containment, eradication, and recovery. Wire the provider's own threat protection service and the Artificial Intelligence domain's kill-switch and rollback mechanisms into those procedures, so responders reach every response action from where they already work. This outcome produces the executable, platform-specific procedure, while the platform-independent handling policy it runs under belongs to the domain's Incident Response Plan (IRP) outcome.

**NIST Control Mapping:**

- **IR-4 (partial):** claimed at the base as a second slice of the control, split by dimension from the slice the Protect pillar's Device and Infrastructure domain already holds. That domain's Endpoint Response owns the endpoint-mechanism dimension. It also records in its own guidance that the process, orchestration, and program-wide incident lifecycle belong to the Operate pillar's Response domain, which is the obligation this outcome takes up at the procedure layer. The base control requires an incident handling capability covering preparation, detection and analysis, containment, eradication, and recovery. A procedure naming the actions each of those phases takes on the platform it will be executed against is the form that capability takes in practice, rather than an assertion that one exists. The claim is partial because the live handling, containment, and lessons-learned dimensions sit with this domain's later capabilities.
- **Declined:** none of the enhancements Endpoint Response holds, namely IR-4(1), IR-4(4), IR-4(5), and IR-4(12), is reopened here. IR-4(11) is claimed by the sibling Incident Response Team Structure and Training outcome as a distinct enhancement rather than as a second base claim. No SI-4 citation is taken for the integration activity, since enabling and tuning the provider's detection service is the Detection domain's Platform-Native Threat Detection, which holds SI-4 and SI-4(2) for exactly that. What is added here is the path from a finding that service raises to the procedure that acts on it.

**Deployment Type:**

- **Cloud, Hybrid:** the two cloud-console activities are written against a cloud service provider's own incident tooling. Console actions, API calls, and log locations differ enough between providers that a generic runbook cannot be executed, which is why those activities remain narrower in practice than the outcome as a whole.
- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** reached by AI/ML Incident Runbook Development, since a fielded model runs on-premises, in an air-gapped enclave, or on an edge or embedded device as readily as in a cloud service. The remainder of that estate responds through the mechanisms the Protect pillar's Device and Infrastructure and Network and Environment domains field, under procedures the IRP consolidates rather than through a second set of cloud-shaped runbooks.

**Affected Components:**

- **Compute:** stays at the parent level, since the cloud runbooks reach virtual machines, containers, serverless workloads, and the account and control plane around them. No network sub-value is cited, because the network isolation action a host incident would call for belongs to the Incident Containment, Recovery, and Lessons Learned capability's Automated Containment and Isolation Procedures outcome rather than to the procedures written here.
- **Object/File Storage:** the exposed storage container the cloud runbook set covers, with the surfaces cited here trimmed to the ones the runbooks actually name.
- **Artifact/Model Registry, Application and Service Account Identity, AI Agent Identity, AI/ML System:** cited on the strength of AI/ML Incident Runbook Development alone. That activity is the one that consults the model registry, acts on the fielded model and its serving stack, and calls for revocation of a model's service identity or an agent's delegated credential.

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

**Supplemental Guidance:** This activity carries the core of the outcome's IR-4 (partial) mapping, since the procedures are how a handling capability is demonstrated. Scope the set by what the environment produces rather than by an exhaustive taxonomy. For example, a compromised access key, an exposed storage container, an unauthorized compute workload, and a control-plane privilege escalation each earn a runbook, while a catalog covering every conceivable incident ages into a document nobody trusts.

Each runbook names the account, role, and permission a responder needs to execute it, because finding out mid-incident that the engineer on call cannot perform the containment step is a preparation failure rather than a response one.

#### RS-1.1.2: Cloud-Native Threat Protection Platform Integration

**Description:** Connect the cloud provider's native threat protection service into the response path by binding its findings and case objects to the program's incident record and enabling the response actions the runbooks invoke, so responders work from one place rather than from each provider's console in turn.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) mapping, supplying the tooling half of the handling capability whose procedural half the runbooks describe. The boundary against the Detection domain's Platform-Native Threat Detection is deliberate and narrow, since that outcome turns the provider's detection service on and tunes what it reports, while this one connects what it reports to the procedure that acts on it, which is why no SI-4 claim is reopened.

It is not tagged Automate, since the framework excludes generic integration and configuration work from the discipline regardless of what the connected platform then does on its own. It is Level 2 because a program whose responders open each provider console directly still satisfies the mandatory handling obligation, only more slowly and with more room for a missed step.

#### RS-1.1.3: AI/ML Incident Runbook Development

**Description:** Write a runbook for each AI-specific failure mode the program's fielded models can produce, such as data poisoning, prompt injection exploitation, model theft, adversarial concept drift, agentic scope violation, high-risk-action approval gate bypass, and unauthorized tool-call chaining, naming for each the detection source that raises it, the model-specific action it triggers, whether kill-switch invocation, version rollback, serving-traffic quarantine, revocation of the model's service identity and API keys, or revocation of an agent's delegated credential and forced session termination, and the point at which the model registry is consulted to identify every deployment the incident's scope reaches.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries a further slice of the outcome's IR-4 (partial) mapping. It covers the same platform-specific-procedure dimension its sibling Cloud Platform-Native Incident Response Runbook Development activity carries, split by platform class rather than by phase, since that activity's platform is a cloud provider's console and API, while this activity's platform is the AI/ML serving stack the Artificial Intelligence domain fields.

A model does not contain the same way a host does, because quarantining a compromised host denies an adversary a foothold, while a poisoned or jailbroken model is still answering requests correctly for every caller it has not yet failed. Thus, the containment action a runbook here calls for is ordinarily the Artificial Intelligence domain's Rollback/Kill-Switch Mechanism. It is not the network isolation action this domain's Automated Containment and Isolation Procedures outcome would invoke for a host. Each runbook names which of the two the failure mode calls for. A failure mode that calls for neither, such as an agentic action taken against an external system with irreversible effect, names the compensating action instead, namely revoking the agent's delegated credential through the Identity domain's AI Agent Identities mechanisms.

The three agentic-specific failure modes each resolve to a different mechanism rather than one shared response. Agentic scope violation is the first. Unauthorized tool-call chaining is the second, meaning an action sequence that reaches a prohibited outcome no single call in it would reach alone. Both name Agent Tool/API Access Scoping's reachable-set revocation and Agentic Session Timeout and Forced Termination's forced suspension as the immediate containment. The investigation starts from the action-by-action record the Detection domain's Agentic AI Tool-Call and Action Logging (Application/API Logging) maintains, rather than from a reconstruction pieced together after the fact. High-risk-action approval gate bypass is the third, where an agent action reached execution without the human confirmation that High-Risk Action Human Approval Gate or Provenance-Gated Escalation to Human Approval should have required. This is an integrity failure in the gate itself rather than in the agent's task, so its runbook names disabling the affected agent's task-scoped credential issuance pending a review of why the gate did not fire, which is distinct from the ordinary credential revocation the other two failure modes call for.

The model registry consultation is what the sibling Automated Context/Asset Enrichment activity performs generically for any asset. Naming it here is a reminder that, for an AI incident, the field it reads is populated by the Artificial Intelligence domain's model inventory. It is not populated by the general asset inventory Endpoint Response and Vulnerability and Patch Management maintain. As a result, an incident against a fine-tuned or self-hosted model resolves to every serving deployment of that version rather than to the one endpoint that happened to raise the alert.

### RS-1.2: Incident Response Team Structure and Training

**Description:** An incident worked by two people who each assume the other is leading produces discussion rather than decisions. Likewise, a responder taught incident response in the abstract still does not know where this program's logs live or who can approve isolating a production system. Name the response team as a standing structure with roles, decision authorities, on-call coverage, and escalation paths settled before they are needed, and train each role against the program's own systems, runbooks, and reporting deadlines. The IRP records the structure and its authorities, while this outcome owns making the determination and building the training on top of it.

**NIST Control Mapping:**

- **IR-2 (full):** the only claim of the control in the framework, whose obligation is training consistent with assigned roles and responsibilities. That training is delivered within a defined period of assuming a role, repeated on a defined cycle, and refreshed when the system changes, and Develop Team Training carries all four dimensions.
- **IR-4(11) (full):** the establishment and maintenance of an integrated incident response team. It is cited at the enhancement rather than as a second claim on the IR-4 base the sibling Incident Response Development outcome holds, because the enhancement's subject is the team itself rather than the handling of any particular incident.
- **Declined:** AT-3 is deliberately not claimed even though role-based training is nominally its subject. IR-2 is the purpose-built control for this population. The Manage pillar's Policy and Awareness capability holds the program's general role-based training obligation through its Role-Based Specialized Training activity, which the training built here feeds rather than duplicates. IR-4(6) and IR-4(7) are likewise not claimed, since both enhancements govern the insider threat dimension of incident handling, namely specific capabilities for such incidents and intra-organizational information-sharing about them. That dimension splits the same way IR-9(4) splits on the domain's Classified Data Spillage Response outcome, with the personnel, HR, and counterintelligence half sitting with the PSO rather than with the technical team structure named here. The correlation and detection work that would feed either enhancement is the Detection domain's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection outcome. Its Insider Threat Indicator Correlation and Investigation activity already states the handoff from its own side, handing a substantiated case to this domain's incident response process while routing any personnel action through the PSO's own process.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the team is named, its authorities settled, and its training written against the program's own systems, runbooks, and reporting deadlines wherever the program operates.
- **Cyber-Physical System (OT/ICS):** the operations and engineering staff who would act on a control-system incident are part of the team this outcome names. They need training written against process equipment rather than against enterprise systems, which is the training gap programs discover during their first OT exercise.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API, AI/ML System:** cited at the parent-category level because the team is structured and trained to respond across the whole of each.
- **Industrial Controller/SCADA:** cited rather than the bare OT/ICS Device category, because the control-system training this outcome adds is written against process equipment, the HMIs, and the engineering workstations and historians beside them rather than against the unpatchable legacy IT estate.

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

**Supplemental Guidance:** This activity carries the outcome's IR-4(11) (full) mapping. The enhancement is what makes it a control obligation rather than the uncited organizational scaffolding it would otherwise be.

The deployability the enhancement asks for is worth reading literally in a program whose facilities are access-controlled, since a responder who cannot be admitted to the facility holding the affected system is not deployable to it within any time period. Therefore, coverage is planned per facility and per enclave rather than as one roster.

Authority is the part most often left implicit and the part an incident tests first, since the decision to isolate a production system or to notify outside the program is made under time pressure by whoever is present, and it is defensible afterward only if it was assigned in advance.

IR-4(14) is not claimed, because a standing security operations center is an organizational construct broader than the team named here. IR-8 is left to the domain's Incident Response Plan (IRP) outcome, which records this structure as one of the plan elements that control enumerates.

#### RS-1.2.2: Develop Team Training

**Description:** Build and deliver role-specific incident response training against the program's own systems, runbooks, and reporting deadlines, require it of each responder before they take an on-call rotation, and repeat it on the program's defined cycle and whenever the response procedures materially change.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-2 (full) mapping across all four of the control's dimensions. The before-assuming-the-role condition is the one programs most often miss, since a responder added to the rotation between annual cycles otherwise waits up to a year for training the control expects within days.

Training written against the program's own runbooks, log locations, and reporting deadlines is what separates this from the general awareness curriculum, and it is also the reason the material has to be revised whenever the sibling Incident Response Development outcome revises a runbook.

IR-2(1) is not claimed here, since the simulated events it names are delivered through the sibling Incident Response Plan Testing and Exercises outcome under IR-3. IR-2(2) is not claimed either, because an automated training environment is tooling a program of this scale is unlikely to have tailored in. IR-2(3) concerns breach of personally identifiable information and belongs with the Manage pillar's Privacy Compliance capability.

#### RS-1.2.3: AI Incident Escalation Path and Model Owner Accountability

**Description:** Name the model owner as the accountable role for a model implicated in an incident, extend the response team's escalation path to route an AI-specific incident to the Manage pillar's AI/ML Governance Review Board at the severity threshold the domain's severity model sets, record the external reporting triggers an AI incident carries beyond the program's standing regulatory obligations, and document the escalation path and accountability role in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation. It elaborates, for the AI-specific population, the escalation path and decision-authority content the sibling Organize Team Structure activity already names generically under the outcome's IR-4(11) (full) mapping. It adds two things. First, it names the model owner as a role the general structure does not itself enumerate. Second, it names the AI/ML Governance Review Board as the escalation destination, which that board's own charter, held by the Manage pillar's Governance domain, does not state from the incident-response side.

Routing to the governance board rather than to the response team's own leadership is the substantive difference from the sibling activity. An AI incident routinely raises a disposition question, such as whether a model is retired, retrained, or fielded with a narrowed use case, which sits with the body holding that authority rather than with the incident commander, whose authority ends at containment and eradication.

External reporting triggers specific to an AI incident are recorded here rather than folded into the sibling capability's Regulatory/AO Incident Reporting Workflow and Timelines activity, because the AO's expectations for an AI failure mode are a determination the AI/ML Governance Review Board carries to the AO rather than a reporting deadline discovered independently.

#### RS-1.2.4: Response Capability Resourcing and Management Support

**Description:** Determine the staffing level, on-call coverage capacity, and tooling and platform budget the response capability needs to sustain the team structure's committed coverage and the training program's cadence, secure management's endorsement of that determination as a standing commitment rather than a one-time budget line, and document the resourcing determination and management support commitment in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, existing to make the determination IR-8a's resources and management support element asks the plan to state. The base IR-8 obligation is carried in full by the domain's Incident Response Plan (IRP) outcome. That outcome authors the plan and draws this activity in as one of its sources, the same way it draws in the sibling Organize Team Structure activity for the plan's structural element.

The staffing level and on-call coverage capacity are not determined independently. Instead, they are set against the roster the sibling Organize Team Structure activity's coverage commitment requires and the cadence the sibling Develop Team Training activity repeats training on. The same determination states the tooling and platform budget that the team's runbooks and detection dependencies assume is funded.

Management's endorsement is captured as a standing commitment revisited on the outcome's review cycle rather than a one-time approval, since a response capability funded once and never revisited is the gap an assessor finds when the roster the IRP describes has grown past the budget last approved for it.

### RS-1.3: Incident Response Plan Testing and Exercises

**Description:** A procedure nobody has executed is a hypothesis about what the program would do, and the exercise is where that hypothesis meets the people who would have to act on it. Run the response capability through discussion-based tabletops and through functional exercises that drive the actual tooling. Bring in the owners of the plans an incident would run alongside so the handoffs between them are rehearsed rather than assumed, and drive every finding to a tracked change in a runbook, a procedure, or the IRP. The measures successive exercises produce tell the program whether its response capability is improving or is only being rehearsed.

**NIST Control Mapping:**

- **IR-3 (full):** claimed at the base as the only claim of the control in the framework, since the two exercise activities together test the effectiveness of the response capability on the program's defined cycle using both discussion-based and functional methods.
- **IR-3(2) (full):** the coordination of that testing with the organizational elements responsible for related plans, which in this program are the Recovery domain's Contingency Planning capability and the continuity and disaster recovery owners it serves. The enhancement is claimed here rather than there because it obliges the incident response testing to be coordinated, while the contingency side of the same relationship is the CP family's to claim within that capability.
- **IR-3(3) (full):** the use of qualitative and quantitative exercise data to determine effectiveness, improve the process, and produce reproducible response measures, carried by Exercise Findings and Plan Update Tracking.
- **Declined:** IR-3(1) is deliberately not claimed because both exercises here are human-led, which is the same basis on which the framework excludes penetration testing and threat hunting from the Automate discipline. A program that later adds automated response testing would open that enhancement rather than stretch these activities into it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the tabletop and the functional exercise rehearse the response capability against whatever estate the program actually runs, with the seeded scenario executed in a representative environment of that same class.
- **Cyber-Physical System (OT/ICS):** a control-system incident is the scenario least like the others and most in need of rehearsal. However, the functional exercise reaches it only in a discussion or simulator form, an exception recorded under that activity.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** cited rather than the bare Storage/Database category, because the real tooling the functional exercise drives is the detection, orchestration, and ticketing stack rather than the program's data stores.
- **Compute, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the estate a seeded scenario is staged against and the surfaces a rehearsed triage, containment, or restoration step reaches.
- **Industrial Controller/SCADA:** cited rather than the bare OT/ICS Device category, since the control-system scenario is rehearsed against process equipment in the simulator or discussion form that activity reserves for it.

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

**Supplemental Guidance:** This activity carries part of the outcome's IR-3 (full) mapping. It is the cheapest test the program has, since it needs a room and the right people rather than a lab.

Its value sits almost entirely in the decisions the group cannot make, since a scenario everyone answers confidently has tested recall rather than the procedure, while the questions that stall the room are the ones an incident would have stalled on for real.

Include the AO's representative, the PSO, and program counsel in at least one scenario per cycle, because the disclosure, reporting, and classification decisions an incident forces are theirs, and the response team cannot rehearse them on their behalf.

Draw at least one scenario per cycle from the AI incident taxonomy that the Incident Detection, Analysis, and Investigation capability's Automated Severity Scoring and Escalation outcome maintains. Prefer a cross-domain failure over a single-cause scenario. Examples include a data poisoning finding that surfaces as concept drift, or a prompt injection that escalates into an agentic scope violation. A cross-domain case is what the AI-specific runbooks and the model owner's escalation path have not yet been tested against.

#### RS-1.3.2: Functional Incident Response Exercise Execution

**Description:** Execute a functional exercise in which responders operate the real tooling against a seeded scenario, and invite the owners of the contingency, disaster recovery, and continuity plans an incident would run alongside so the handoffs between those plans are exercised rather than assumed.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-3 (full) mapping and the whole of its IR-3(2) (full) mapping. The presence of the related-plan owners is what the coordination enhancement actually asks for, rather than a courtesy invitation.

What a functional exercise finds that a tabletop cannot is the mechanical failure, such as the account whose permissions were revoked in a cleanup, the runbook step that references a console the provider has since redesigned, and the paging integration that has been silently failing since a certificate rotated.

Seed the scenario into a representative environment rather than production, and treat a control-system segment as out of scope for live execution, and exercise it in simulator or discussion form instead. This follows the same basis on which the domain reserves automated containment of OT for a human-in-the-loop path. That exception is why the outcome's Deployment Type includes Cyber-Physical System (OT/ICS) while this activity's live execution does not reach it.

#### RS-1.3.3: Exercise Findings and Plan Update Tracking

**Description:** Record each exercise finding as an owned, dated item against the specific runbook, procedure, or IRP section it changes, drive it to closure, and derive from successive exercises the measures that show whether response performance is improving.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-3(3) (full) mapping and part of its IR-3(2) (full) mapping. The enhancement requires not only that findings be used to improve the process but that the resulting measures be accurate, consistent, and reproducible. That is why measurement is named in the Description rather than left to follow from good intentions.

A finding with no owner and no date is an observation, and a program that runs an exercise every year without closing the previous year's findings has documented the same defects annually rather than fixed them.

This is deliberately distinct from the later Systemic Lessons Learned Process, which performs the same loop over real incidents. Both feed the IRP, and keeping them separate preserves the difference between a defect the program found on its own schedule and one an adversary found first.

### RS-1.4: Security Contact Information

**Description:** When a cloud provider's own abuse or security team observes activity originating in the program's tenant, its notice goes to whatever contact the account record holds, and a default address nobody monitors turns an external warning into an unread message. Populate the security contact fields every platform and external protection provider exposes with a monitored role address and the response team's own identities. Put the whole set on a review cycle so departures and reorganizations do not quietly break the path. This is the inbound counterpart to the notification and reporting outcomes beside it, since it governs how someone outside the program reaches the response team rather than how the team reaches anyone.

**NIST Control Mapping:**

- **IR-7(2) (partial):** shared with Cyber Defense Service Provider Alignment, which holds the other slice. The enhancement obliges a direct cooperative relationship with external providers of system protection capability and the identification of the program's own response team members to those providers, which is precisely what a populated and maintained security contact record is. Whether the enhancement sits in the program's tailored set is an AO determination, and the work is worth doing either way. The contact field costs minutes to set and is the only path by which a provider that sees something the program's own detection stack cannot will ever reach it. It is partial because the sibling Cyber Defense Service Provider Alignment holds the fuller cooperative relationship with the program's designated cyber defense service provider, namely its service agreement and division of responsibilities. The two are tracked together.
- **Declined:** the IR-7 base is deliberately not claimed. An incident response support resource offering advice and assistance to users of the system is a help-desk function serving the program's own population, not the provider-facing contact record this outcome maintains. It is left available to the domain's Incident Response Plan (IRP) outcome or to a later capability that fields such a resource.

**Deployment Type:**

- **Cloud, Hybrid:** the scope of the configuration activity, whose per-account, per-subscription, and per-tenant contact fields exist only where the program consumes a provider's platform.
- **On-Premises, Air-Gapped/Isolated:** reached by the review activity alone, which governs contact records held with any external provider of protection capability, including a managed security service provider, a designated cyber defense service provider, and vendor support relationships for on-premises and isolated enclaves. Cyber-Physical System (OT/ICS) is excluded because the control-system vendor relationship is a supply chain notification path, which the sibling Incident Reporting and External Communications outcome holds under IR-6(3).

**Affected Components:**

- **Cloud Account/Subscription/Tenant Boundary:** the per-account, per-subscription, and per-tenant fields the configuration activity sets, one of the two surfaces a contact record actually sits on.
- **Serverless/Platform Service:** the provider-operated threat protection platform holding its own contact record. The review activity also maintains relationships with a managed or government cyber defense service provider and with vendor support for the on-premises and isolated estate. Those are records rather than technical surfaces, which is why that activity widens the outcome's Deployment Type without adding a component of its own.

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

**Supplemental Guidance:** This activity carries the identify-the-team-to-the-provider half of the outcome's IR-7(2) (full) mapping. Most platforms hold these fields per account or per subscription rather than inheriting them from an organization root. As a result, a newly created account carries the provider's default until someone changes it, which makes this a per-account check rather than a one-time setting.

An individual's mailbox is the failure mode worth naming outright, because it works perfectly until the individual changes roles, at which point the provider's notices continue to be delivered successfully and read by nobody.

#### RS-1.4.2: Security Contact Information Review and Update Cadence

**Description:** Review every security contact record the program maintains with an external provider on a defined cycle and on any change to response team membership, and verify by test message that each address still reaches a person.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the maintain-the-relationship half of the outcome's IR-7(2) (full) mapping, since a relationship is not maintained by having been established once.

The verification by test message is the part that finds the failure, since a contact record can be syntactically valid, present in every account, and still routed to a distribution list whose last member left the program.

Its scope is wider than its sibling's and reaches every external protection provider the program deals with. This includes managed and government cyber defense service providers and vendor support paths for on-premises and isolated enclaves. That is why the outcome's Deployment Type is broader than the cloud-only configuration activity beside it.

### RS-1.5: Automated Notification Workflows

**Description:** A detection that lands in a queue nobody is watching at two in the morning has not reached anyone. The interval between an alert being raised and the first responder reading it is also the part of response time a program buys down most cheaply. Configure the paths that carry a declared incident to the response team and its stakeholders on the channels each role is genuinely reachable through, and integrate the monitoring and event-streaming platforms so an incident record raises the notification itself rather than waiting for a person to relay it. The same paths serve as the intake route by which personnel report a suspected incident to the response team within the period the program requires.

**NIST Control Mapping:**

- **IR-6 (partial):** claimed at the base for its first clause alone, the requirement that personnel report suspected incidents to the response capability within a defined period, which the intake path this outcome fields makes possible. The second clause, reporting incident information to designated authorities, is the sibling Incident Reporting and External Communications outcome's partial claim, and the two are tracked jointly to demonstrate IR-6 in full. The period itself is an AO-facing determination recorded in the IRP rather than a channel setting chosen here.
- **IR-6(1) (full):** the only claim of the enhancement in the framework, whose obligation is that incidents be reported through automated mechanisms rather than by a person carrying word of what they saw. The paths fielded here carry both the internal notification and the transmission of the external reports the sibling Incident Reporting and External Communications outcome authors, so the enhancement is claimed once here rather than divided between them.
- **Declined:** no SI-4(12) claim is opened, since the automated alert a detection raises to organizational personnel is held by the Detection domain's SIEM Capabilities and by the Artificial Intelligence domain's Production Abuse Monitoring at their own scopes. What is added here is the routing of a declared incident to the people who must act on it rather than a second alerting engine.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a declared incident has to reach the responder on call wherever the program operates. An isolated enclave differs only in that its out-of-band alternate cannot be a commercial paging service reached over the internet.
- **Cyber-Physical System (OT/ICS):** a control-system incident notifies the control room and the operations organization over paths that are frequently not the enterprise ones. That is a routing decision to make deliberately rather than a channel class to leave out.

**Affected Components:**

- **Serverless/Platform Service:** the notification and paging service itself, which is what both activities configure or bind to.
- **Security Information and Event Management (SIEM) Platform, Message Queue/Event Stream:** cited on the strength of Monitoring Platform and Event Streaming Integration alone, since those are the sources bound to the notification service.
- **Third-Party Runtime Service Dependency:** the commercial paging provider the channel configuration activity reaches where an enclave has a route to one. No identity sub-value is cited, because the roles and rotations a channel binds to are the team structure the sibling Organize Team Structure activity defines rather than an identity-platform surface this outcome configures.

**Security Impact:** Moderate, because the detection platform still raises and queues the alert and people can relay it by hand, so what is lost is the time between a detection and the first responder reading it.

#### RS-1.5.1: Incident Notification Channel Configuration

**Description:** Configure the channels each responder role and stakeholder is reachable on, including mail, chat, SMS, and paging, bind each channel to the on-call rotation and escalation tier it serves, and set the acknowledgment and re-escalation behavior that applies when a notification goes unanswered.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's IR-6 (partial) mapping and part of its IR-6(1) (full) mapping, since the intake and delivery paths are what a reporting obligation is exercised through. A channel with no acknowledgment and no re-escalation behavior sends a notification rather than a page, and the difference is invisible during business hours and decisive outside them.

Bind each path to a role and a rotation rather than to named individuals. That way the notification follows the structure the sibling Organize Team Structure activity defines, and a personnel change does not require reconfiguring channels.

It is not tagged Automate, because the discipline reaches the integration that fires a notification without a person rather than the channel definitions that notification travels over.

#### RS-1.5.2: Monitoring Platform and Event Streaming Integration

**Description:** Integrate the monitoring, SIEM, and event-streaming platforms with the notification service so that an incident record crossing the program's declaration threshold raises the page on its own, and carry the incident identifier through the message so the responder arrives at the record rather than at a description of it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the core of the outcome's IR-6(1) (full) mapping and is the capability's designated Automate instance. It qualifies on the framework's substance-based test because it removes the human relay between a raised incident and a paged responder. That relay is the step that fails at exactly the hours it matters most.

The threshold deciding which records page is not chosen here, since it is the severity scoring the domain's Incident Detection, Analysis, and Investigation capability owns, and this activity delivers whatever that threshold declares.

A notification path that depends on the same platform an incident may have degraded is not a notification path. Thus, an out-of-band alternate is part of the build rather than an enhancement to it. This matters most in an isolated enclave, where the alternate cannot be a commercial paging service reached over the internet.

### RS-1.6: Incident Reporting and External Communications

**Description:** Reporting obligations run on clocks that start at discovery rather than at containment, so a program that works the technical problem first and reads its obligations afterward has usually already missed one. Establish the workflow carrying incident information to the AO, the government reporting authorities, and the mission stakeholders each obligation names, with the triggering criteria and the deadline attached to every destination, and define the procedures governing what is disclosed to affected parties, service providers, and organizations in the program's supply chain. Beyond that one-way reporting, coordinate active handling work with an implicated vendor and exchange incident-specific technical context with a designated cyber defense service provider or other external correlation partner while the incident is still open. Settle here, rather than during the incident, who signs a report and who may speak for the program.

**NIST Control Mapping:**

- **IR-6 (partial):** claimed for the control's second clause, the reporting of incident information to designated authorities, as the counterpart to the first-clause claim the sibling Automated Notification Workflows outcome holds. The two are tracked jointly to demonstrate IR-6 in full. The split is by audience and obligation rather than by mechanism, since the external reports authored here are transmitted over the channels that outcome fields. Under any of the authorization frameworks the SABER serves, the AO is the first of the authorities this outcome reports to. Its expectations are set during authorization rather than derived from a published regulation, which makes the enumeration a program-specific determination rather than a checklist any two programs would share.
- **IR-6(3) (full):** the provision of incident information to the provider of the affected product or service and to the other organizations involved in the supply chain, which is a notification direction nothing else in this domain covers.
- **IR-4(10) (full):** carried by the Vendor and Supply Chain Incident-Handling Coordination activity below, which coordinates the handling activities themselves with an implicated vendor or supply chain organization. These include joint investigation scoping, eradication and patch timelines, and the exchange of technical findings. This is distinct from the IR-6(3) claim above, which is one-way disclosure of incident information rather than joint work on the incident.
- **IR-4(8) (full):** carried by the Cross-Organization Correlation and Incident Information Sharing activity below, which coordinates incident information sharing with a designated cyber defense service provider, an ISAC, or another external correlation partner to achieve a cross-organization perspective during an active incident. It builds on the contact relationship this capability's own Security Contact Information outcome establishes under IR-7(2) rather than duplicating it.
- **Declined:** IR-6(2) is not claimed, since a vulnerability surfaced by an incident is dispositioned through the Protect pillar's Device and Infrastructure domain's Vulnerability and Patch Management. IR-9 is reserved for the domain's Classified Data Spillage Response outcome, which carries the reporting path specific to a spill. IR-4(15) is not claimed either, because public relations and reputation repair are a corporate communications function rather than a reporting obligation of a classified program.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the reporting, disclosure, and coordination workflows are platform-independent, so a deadline measured from discovery and a vendor or correlation-partner exchange run the same way regardless of where the affected system sits.
- **Cyber-Physical System (OT/ICS):** included on the strength of the control-system vendor and supply chain notification path this outcome holds under IR-6(3), which the sibling Security Contact Information outcome defers here rather than carrying itself.

**Affected Components:**

- **Self-Hosted Third-Party Application (COTS), Third-Party Dependency (Embedded Library/Package), Third-Party Runtime Service Dependency:** the vendor and supply chain surfaces the disclosure and coordination activities reach. These are, respectively, the vendor-supplied product the program operates, the dependency embedded in its own build, and the external service a fielded application calls.
- **Industrial Controller/SCADA:** the control-system vendor relationship the sibling Security Contact Information outcome defers here under IR-6(3). The two reporting and notification activities are platform-independent workflows and add no component of their own, which is why no general compute, storage, or identity category is cited.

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

**Supplemental Guidance:** This activity carries the outcome's IR-6 (partial) mapping. Deadlines are recorded as measured from discovery because that is how they are written, and a program that measures its own performance from containment will report late while believing it reported on time.

Name the approving authority for each report alongside the deadline, since a report that is technically complete but waiting on a signature has not been filed, and an approval chain nobody identified in advance is the ordinary reason a deadline is missed.

Reporting obligations change with the program's authorization and its contract. Thus, this enumeration is revisited on the AO's cycle rather than treated as settled once written.

#### RS-1.6.2: External Stakeholder and Authority Notification Procedures

**Description:** Define who notifies affected mission partners, product and service providers, and organizations in the program's supply chain, what may be disclosed to each at what classification, and who is authorized to speak for the program, and record the procedures in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-6(3) (full) mapping, since the supply chain notification the enhancement describes is one of the disclosure paths defined here.

What may be told to an uncleared vendor about an incident on a classified system is a classification determination before it is a communications one. It is made with the PSO and program counsel rather than by the response team under time pressure, which is the reason the procedure exists in advance at all.

The agreements that create these notification paths are the Manage pillar's Third-Party and Supply Chain Governance capability's Contract Security Requirements, which this procedure executes against rather than negotiates.

It is Level 2 because the mandatory reporting obligation is met by the sibling activity's authority-facing workflow. The stakeholder and supply chain disclosure procedures here strengthen the program's posture and its standing with the partners an incident touches.

#### RS-1.6.3: Vendor and Supply Chain Incident-Handling Coordination

**Description:** Coordinate active incident-handling activities, including joint investigation scoping, eradication and patch timelines, and the exchange of technical findings, with the implicated vendor or supply-chain organization whose product or service was the entry vector or is otherwise involved in the incident.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(10) (full) mapping. The enhancement asks for a mechanism to coordinate incident handling activities themselves with the affected product or service's provider and other supply chain organizations, not merely to notify them.

It is the coordination counterpart to the sibling External Stakeholder and Authority Notification Procedures activity's IR-6(3) claim. That activity discloses that an incident occurred and what a partner needs to know, one-way and after the fact, while this one works the incident jointly with the vendor. Specifically, it scopes a shared investigation, agrees an eradication or patch timeline, and exchanges the technical indicators each side holds.

What is coordinated here feeds directly into the eradication phase that the Incident Containment, Recovery, and Lessons Learned capability's Eradication and Threat Removal outcome executes. This applies particularly to its Exploited-Vulnerability Closure Verification activity where the fix originates with the vendor rather than the program. In other words, this outcome owns the relationship and the exchange, while that outcome owns the technical remediation the exchange makes possible.

#### RS-1.6.4: Cross-Organization Correlation and Incident Information Sharing

**Description:** Establish the criteria, classification handling rules, and channel by which the response team shares and receives incident-specific technical context, including indicators, scope, and technique observations, with the designated cyber defense service provider, an ISAC, or another external correlation partner while an incident is active, and record the procedure in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(8) (full) mapping. The enhancement asks for coordination of incident information sharing with external organizations to achieve a cross-organization perspective on incident awareness. This is distinct from the AO and regulatory reporting the outcome's other activities cover.

It builds on the contact relationship the Incident Preparation capability's Security Contact Information outcome already establishes with the CDSP under IR-7(2). That outcome maintains the channel by which a provider reaches the program, while this one defines the substance and the classification boundary of what travels over it once an incident is underway. Specifically, it confirms whether the activity observed is part of a broader campaign a peer organization is also seeing rather than an isolated event.

What may be shared with an uncleared or non-program correlation partner is a classification determination made with the PSO. This is the same discipline the sibling External Stakeholder and Authority Notification Procedures activity applies to supply chain disclosure. The two procedures are natural candidates to author together even though they serve different partners.

### RS-1.7: Cyber Defense Service Provider Alignment

**Description:** Most DoD and intelligence community systems do not defend themselves alone. A designated cyber defense service provider monitors them, receives their incident reports, and directs part of the response, so a program that learns the terms of that relationship during an incident is negotiating them at the worst possible time. Establish the program's subscription to its designated provider with a written agreement dividing responsibilities between the provider and the program's own response team, deliver the telemetry the provider needs to perform its share, and fix the path by which incidents, directives, and findings move between the two. For DoD systems this is the Cybersecurity Service Provider (CSSP) relationship DoDI 8530.01 requires, while intelligence community systems align with the equivalent service their element designates.

**NIST Control Mapping:**

- **IR-7 (full):** the only claim of the base control in the framework, for the incident response support resource the designated provider is. That provider is integral to the program's incident response capability and offers advice and assistance in handling and reporting incidents that the program's own team does not hold on its own.
- **IR-7(2) (partial):** the direct cooperative relationship with an external provider of system protection capability, alongside the security contact record the sibling Security Contact Information maintains. The agreement here is the relationship and the contact record is how the provider reaches it, and the two are tracked together.
- **IR-7(1) (partial):** the automated push and pull of the provider's advisories and assistance into the program's own incident tracking, which makes the support resource claimed under IR-7 available to responders without a person relaying it. It is partial because it serves the response team rather than the system's general user population, whose help resource is left to the domain's Incident Response Plan (IRP) outcome.
- **Declined:** IR-6 and IR-6(3) are held by the sibling Incident Reporting and External Communications, whose reporting workflow carries reports to the provider among its destinations, and IR-4(8)'s correlation across external organizations is held there too. SI-4's monitoring slices stay with the Detection domain and the boundary security stack, whose telemetry this outcome delivers rather than produces.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the provider relationship covers the whole authorization boundary, and an isolated enclave or control-system segment delivers its telemetry by whatever approved path its isolation allows rather than falling outside the agreement.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform, Network Telemetry/Monitoring Platform:** the sources whose telemetry the provider receives under the agreement.
- **Intrusion Detection/Prevention System (IDPS):** the sensors the provider may require at the program's boundary, including those in a cloud enclave's boundary security stack.
- **Serverless/Platform Service:** the incident tracking and notification service that Automated Provider Advisory and Assistance Access binds to the provider's advisory feed and ticketing interface, cited on the strength of that activity alone.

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

**Supplemental Guidance:** This activity carries the outcome's IR-7 (full) and IR-7(2) (partial) mappings. The division is the substance. It states which events the provider watches for and which the program does, who declares an incident, and whose direction prevails during one, written in terms both teams would recognize at three in the morning. The responsibilities the provider takes on are inherited controls. Thus, the agreement's division also feeds the Governance domain's Inherited Control Validation and the SCTM entries it maintains.

#### RS-1.7.2: Telemetry and Sensor Delivery to the Provider

**Description:** Deliver the logs, alerts, and sensor data the service agreement specifies to the provider continuously and in the format it requires, and alert when a feed stops or falls behind.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A provider can only defend what it can see, and the feed that silently stopped is the most common reason it cannot, so feed health is monitored as a control rather than assumed. Telemetry crossing from a classified or isolated segment to a provider outside it travels by the approved path for that boundary. That means a cross domain solution where one is required, rather than a connection opened for the purpose.

#### RS-1.7.3: Provider Incident Reporting and Directive Handling

**Description:** Report incidents to the provider through the channel and within the timelines the agreement and the program's reporting obligations set, and receive, track, and close the directives, alerts, and findings the provider issues to the program.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Reporting to the provider is one destination of the sibling Incident Reporting and External Communications workflow rather than a second workflow. This activity adds the return path. Directives from the provider, such as a mandated configuration change or a block on an indicator, arrive with deadlines of their own and are tracked to closure like any other obligation. A directive the program cannot meet is raised with the provider and the AO rather than left open.

#### RS-1.7.4: Automated Provider Advisory and Assistance Access

**Description:** Integrate the provider's advisory feed and support ticketing interface with the program's incident tracking and notification service so that provider alerts land on the matching incident record automatically and responders can open and follow an assistance request from that record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity also carries the outcome's IR-7(1) (partial) mapping. It qualifies as Automate because it removes the person who would otherwise copy a provider advisory into the incident record or relay a request for help by phone. Here, the integration covers both directions the enhancement describes, namely advisories pushed to the responders and assistance the responders pull from the provider. The sibling Provider Incident Reporting and Directive Handling activity still owns tracking each directive to closure, while this one makes sure the directive and the provider's help reach the record without delay. In an isolated enclave the feed crosses by the same approved path the telemetry uses, so the integration may be a scheduled transfer rather than a live connection.

## RS-2: Incident Detection, Analysis, and Investigation

A response becomes manageable at the moment an incident stops being a scatter of alerts and becomes one record with a name, a scope, an owner, and a clock. This capability covers the live analytical phase between that declaration and the first containment action. It raises and enriches the incident record, works the program's logs against it until the scope is known rather than assumed, and preserves what a later investigation or proceeding will need in a form that survives handling. It also weighs the affected assets against what the mission actually depends on and scores the result into the severity that decides who is woken and how quickly. The readiness that Incident Preparation built is consumed here rather than rebuilt, since its runbooks, team structure, notification channels, and reporting deadlines are all inputs to this work. However, nothing here takes a containment or eradication action, since those belong to Incident Containment, Recovery, and Lessons Learned. Likewise, nothing here re-fields the search and correlation machinery the Detection domain's SIEM Platform already owns, since this capability is that platform's consumer during an incident rather than a second instance of it.

### RS-2.1: Automated Incident Creation and Enrichment

**Description:** An incident record typed by hand is late, thin, and missing the timestamp that mattered, and the analyst who typed it spent the opening half hour of the response doing data entry. Raise the record automatically from the correlated alert that warrants it, and attach the asset, ownership, and history context a responder would otherwise assemble by hand. Bind the security platforms to the ticketing system of record so that one incident exists once rather than three times under three identifiers. Carrying that record through every state change to closure is the tracking obligation this outcome puts on an automated footing.

**NIST Control Mapping:**

- **IR-5 (full):** the only claim of the control in the framework, whose obligation is to track and document incidents. The record raised here, carried from creation through every state change to closure, is the artifact that meets that obligation rather than an assertion that tracking happens. It lands in this outcome by a reservation recorded in two places. The first is the Protect pillar's Artificial Intelligence domain's Production Abuse Monitoring, whose guidance states that IR-4, IR-5, and IR-6 belong to the Operate pillar's Response domain. The second is the Detection domain's Network/OT Intrusion and Anomaly Detection outcome, which declines IR-4 and IR-5 for its triage activity on the same ground.
- **IR-5(1) (full):** likewise claimed nowhere else, the enhancement asking that incidents be tracked and incident information collected and analyzed through automated mechanisms, which the ticket-creation and enrichment automation performs end to end.
- **Declined:** no IR-4 claim is opened here, because the handling capability itself is divided among this capability's other outcomes and Incident Preparation's. No SI-4(12) claim is taken either, since the automated alert that precedes the record belongs to the Detection domain's SIEM Capabilities outcome.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** an incident is declared wherever the program operates, and the record is raised on the same footing in each.
- **Cyber-Physical System (OT/ICS):** a control-system incident is recorded in the same system as an enterprise incident so the program keeps one incident history rather than two that never reconcile.
- **Air-Gapped/Isolated:** the record is raised in whatever tracking system exists inside the boundary rather than in the enterprise one.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** the two platforms the record itself lives on, namely the detection platform that raises it and the IT service management system it is reconciled against. The enrichment activity attaches the owner, criticality, classification, and prior incident history of whatever asset the record names. However, it reads those fields from the inventories the Protect pillar maintains rather than reaching the assets themselves, so the estate an incident occurred on is cited by the outcomes that act on it rather than here.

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

**Supplemental Guidance:** This activity carries the creation half of the outcome's IR-5 (full) and IR-5(1) (full) mappings. It is tagged Automate on the framework's substance-based test, since it replaces the manual transcription step between a detection and a tracked incident.

The discovery timestamp is the field worth naming explicitly, because every external reporting deadline the sibling Incident Reporting and External Communications outcome enumerated is measured from it. A timestamp reconstructed afterward from an analyst's recollection will be wrong in the program's favor.

Not every alert warrants a record, so the declaration criteria are set deliberately rather than by pointing every rule at the ticket queue, since an over-inclusive trigger produces a backlog that trains the response team to close records without reading them.

For an OT-sourced correlated alert specifically, the declaration criteria require more than the correlated alert alone. They include confirmation from the Detection domain's Anomaly Alert Triage and Escalation Workflow that the named network or control engineer has adjudicated the anomaly. This keeps automatic ticket creation consistent with the framework's treatment of OT detections elsewhere as requiring human adjudication before they leave the Detection domain. That outcome's own guidance states the same reservation for containment, and the Detection domain's Response Action Automation states it for automated response actions on OT and safety-critical systems. A correlated alert with no OT-sourced constituent event is unaffected and opens the record on the criteria alone.

#### RS-2.1.2: Automated Context/Asset Enrichment

**Description:** Enrich each newly raised record automatically with the affected asset's owner, its criticality rating, its classification and enclave, and the incidents previously raised against it, drawing every field from the authoritative inventory rather than from whoever is on call.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the collection and analysis half of the outcome's IR-5(1) (full) mapping. The enhancement's concern is the information gathered around an incident rather than the bare fact of its existence.

Enrichment inherits the quality of its sources, so an asset absent from the Protect pillar's Device and Infrastructure domain's inventory arrives with an empty owner field and a responder who has to go and ask. That is the ordinary reason enrichment is judged unreliable when the inventory is the actual defect.

Prior incident history is the field that earns its place least obviously and pays back most, since it is what turns a series of individually unremarkable tickets against one host into a pattern somebody looks at. The criticality field it reads is produced by the sibling Asset Criticality and Business Impact Assessment outcome and is not defined here.

#### RS-2.1.3: XDR/SIEM-to-ITSM Integration for Incident Record Creation

**Description:** Integrate the XDR and SIEM platforms with the program's IT service management system so an incident exists under one identifier across all of them, and keep state, ownership, and closure synchronized in both directions rather than in one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-5 (full) mapping, since a tracking obligation is met by one authoritative record rather than by several partial ones that disagree.

A one-way integration is the common build and the common failure. The security platform creates the ticket, and the analyst then works the incident in the security platform. Meanwhile, the service management record stays open at its initial severity forever, which is the state an assessor finds.

It is deliberately not tagged Automate, since the framework excludes generic integration and configuration work from the discipline regardless of what the connected systems then do. Some enclaves have no route to the enterprise service management system. There, the record of authority is that enclave's own tracker, and reconciliation is a documented manual step rather than an assumed sync.

### RS-2.2: Incident-Scoped Log Analysis and Investigation

**Description:** Knowing that a host was compromised is not knowing what the adversary did next, and the difference usually sits in records the program already holds but has not yet asked the right question of. Work the declared incident against the centralized log estate to establish what happened, in what order, and how far it reached, using the search and correlation platform the Detection domain already fields rather than a second one stood up for investigations. Where the default logging level cannot answer the question, raise it on the affected components for the duration of the incident and return it afterward.

**NIST Control Mapping:**

- **IR-4 (partial):** a third slice of the base control, split by phase from the two already held. The Protect pillar's Device and Infrastructure domain's Endpoint Response owns the endpoint-mechanism dimension. This domain's Incident Response Development owns the platform-specific procedure dimension and records in its own guidance that the live handling dimensions belong to this capability and the one after it. This outcome takes up the base control's detection and analysis phase performed against an incident already declared, which is the analytical work a procedure directs rather than the procedure itself. The claim remains partial because containment, eradication, and recovery sit with the sibling Incident Containment, Recovery, and Lessons Learned capability, while the control's comparable-and-predictable clause sits with this capability's own Automated Severity Scoring and Escalation.
- **AU-12(3) (full):** the only claim of the enhancement in the framework, whose obligation is that authorized personnel be able to change what is logged on defined components, on selectable event criteria, within a defined time threshold. An investigation needing detail the default level does not produce is the operative case for that capability. The time threshold is what makes it useful, since a logging change that waits three days for a change board has not helped the incident that asked for it.
- **Declined:** AU-7 and AU-7(1) are deliberately not reopened, because the search, sort, filter, and report generation this outcome's investigation runs on are held full by the Detection domain's SIEM Platform capability's SIEM Capabilities outcome. What is added here is the incident-scoped use of that platform rather than a second claim on the mechanism. AU-6 is likewise untouched, since its two partial slices cover the routine review of audit records and the engine that performs it, neither of which is the same act as querying the scope of a known incident.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an incident is worked against whatever centralized log estate the program holds, and an isolated enclave conducts its investigation against the instance inside its own boundary.
- **Cyber-Physical System (OT/ICS):** process-segment telemetry is part of an incident's scope wherever the incident reached it. However, the logging-level change reaches control-system devices only where the vendor supports it, an exception recorded under that activity.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** cited rather than the bare Storage/Database category, because the query, correlation, and workbench activities work the log platform itself rather than the program's data stores.
- **Compute, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the components Investigative Log Query and Collection raises the logging level on under AU-12(3).
- **Industrial Controller/SCADA:** cited for that same activity's control-system reach, which extends only as far as the vendor's engineering path supports and does not include the unpatchable legacy estate, whose log translation is the Detection domain's.

**Security Impact:** Moderate, since the Detection domain collects and retains the logs, and what is lost without this outcome is an established scope, which leaves eradication working from a guess about how far the adversary reached.

#### RS-2.2.1: Alert-to-Incident Correlation and Deduplication

**Description:** Set the rules by which related alerts collapse into a single incident, naming the entity, time window, and detection-signature dimensions they are grouped along, and merge an alert that a second platform raised for the same activity into the existing record instead of opening another one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IR-4 (partial) mapping. An adversary campaign fragmented across forty tickets has been detected without ever being understood.

The boundary against the Detection domain's SIEM Capabilities and its Detection/Correlation Rule Configuration activity is one level of aggregation, since that activity correlates raw events into an alert, while this one correlates alerts into an incident. A program that builds only the first ends up with an incident queue whose length reflects its detection coverage rather than its adversary.

Grouping too aggressively is the opposite failure and the harder one to notice, because two genuinely separate intrusions merged under one record get one scope, one severity, and one closure. It is not tagged Automate, since the framework excludes generic rule definition and configuration work from the discipline.

#### RS-2.2.2: Investigative Log Query and Collection

**Description:** Query the centralized log platform for the entities, time windows, and record classes the incident's scope demands, preserve both the result sets and the queries that produced them with the incident record, and raise the logging level on affected components where the default cannot answer the question.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's AU-12(3) (full) mapping and part of its IR-4 (partial) mapping. Preserving the query alongside its result is the step most often skipped. It is also the one that decides whether someone who was not there can reproduce a finding six months later, since a result set with no query behind it is an assertion.

The raised logging level is returned when the incident closes rather than left in place, because the ingestion tier is billed on volume, and a permanently verbose source quietly rewrites the retention arithmetic the Detection domain's Log Retention Strategy outcome was sized against.

On control-system devices the logging level is frequently not adjustable at all, and where it is, the change is made through the vendor's engineering path with operations concurrence rather than by a responder. This is the exception behind the outcome's inclusion of Cyber-Physical System (OT/ICS).

#### RS-2.2.3: SIEM-Based Investigation Workbench Usage

**Description:** Establish the working surface responders investigate from, supplying saved query sets for the incident types the program actually sees, event timelines assembled across sources onto one clock, and entity relationship views showing what a compromised account or host reached.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) mapping. It depends entirely on the time synchronization the Detection domain's Time Synchronization outcome enforces. A timeline assembled from sources whose clocks disagree by more than the interval between the adversary's steps will order those steps wrongly and read as a different intrusion.

Saved query sets let a responder who is not the program's strongest analyst work a common incident type competently at three in the morning, which is when most of them are worked.

It is deliberately not tagged Visualize despite the timeline and graph views, since the discipline covers dashboards and reports that surface status, health, or posture in consumable form, while a workbench is an analytic working surface. This capability's Visualize instance is the Incident Response Metrics Dashboard.

### RS-2.3: Evidence Preservation and Forensic Capabilities

**Description:** A finding an analyst is confident in but cannot show the derivation of has limited value at an inquiry and none at a proceeding, and the artifacts that would have shown it are usually the first casualties of the eradication step. Capture the volatile and non-volatile evidence an incident calls for before the systems holding it are remediated, and hold it where nobody, including the administrator of the store, can alter it. Field the tools that examine collected images and artifacts offline, and maintain the custody record and retention obligations that keep any of it usable later.

**NIST Control Mapping:**

- **IR-4(12) (partial):** a second slice of the enhancement, disjoint by setting from the slice the Protect pillar's Device and Infrastructure domain's Endpoint Response holds through its Live Response activity. That activity owns the interactive remote-shell session examining malicious code and residual artifacts on the live device, and it states in its own guidance that the forensic-process and chain-of-custody territory belongs to this domain. What is claimed here is the other half of that enhancement's subject, namely the offline examination of images, memory captures, and artifacts after they have been taken off the system. That examination is performed on a workstation the adversary never touched and against a copy that can be examined again, which the live session neither provides nor attempts.
- **AU-10 (partial):** a second slice at the base, disjoint by subject from the one the Identity domain's AI Agent Identities outcome already holds, which claims the base for binding an agent's action to the principal that invoked it. The actions this slice makes irrefutable instead are the collection, access, transfer, and release of an evidence item, so that nobody who handled it can afterward deny having done so. It is cited at the base because AU-10's enhancements bind producer and reviewer identities in an information review and release context rather than an evidence custody one. None of them describes this scope more precisely than the base already does. The Artificial Intelligence domain's Dataset Lineage and Version Control outcome is a different subject under the same control family rather than a third base-level co-claimant. It cites only AU-10(1) and AU-10(2), the enhancements binding a producing pipeline run's identity to a dataset snapshot and validating that binding. Its own guidance already records that split from the Identity domain's base claim, so it never shared the base citation to begin with.
- **Declined:** AU-9, AU-9(2), and AU-11 are deliberately not reopened even though the evidence store is immutable and retained. Those are held by the Detection domain's Audit Log Integrity Protection and Log Retention Strategy outcomes over the program's audit record estate. An evidence repository, however, is a separate store holding disk images, memory captures, and collected artifacts on a legal-hold clock rather than an audit-retention one. SI-12 is not claimed either, since its slices sit with the Protect pillar's Data domain and consolidate into that domain's Data Management Plan (DMP).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** evidence is captured, held, and examined wherever the incident occurred. An isolated enclave runs its own repository and analysis environment inside the boundary because neither the captures nor the toolchain can leave it.
- **Cyber-Physical System (OT/ICS):** a control-system incident leaves evidence in controller memory, engineering workstation projects, and historian records. However, collection from a running process device is a human-led and operations-coordinated act rather than an automated one, an exception recorded under the collection activity.

**Affected Components:**

- **Compute, Device/Workstation:** what the collection activity images, together with the platform-side audit and configuration state it exports. That state comes from the cloud account and control plane already inside Compute rather than from a network device or the identity platform, which is why no network, identity, or application sub-value is cited.
- **Backup/Archive Repository:** the retention-locked repository each capture is written to.
- **Industrial Controller/SCADA:** the controller memory, engineering workstation projects, and historian records a control-system incident leaves behind, with that sub-value resting on the collection activity's OT path alone.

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

**Supplemental Guidance:** This activity is tagged Automate because it replaces a manual collection sequence. That sequence has to run correctly under time pressure and in volatility order, before a containment action the same responders are being pressed to take.

The window it protects is narrow and closes at that containment action, since isolating a host preserves the disk and frequently loses the memory. A program that discovers the ordering problem during its first real intrusion has already lost the evidence.

On endpoints the on-device mechanism is the Protect pillar's Device and Infrastructure domain's Live Response session, which anticipates this use by name. In cloud environments the equivalent is a volume snapshot plus an API export of the control-plane and configuration state rather than a disk image. On a running control-system device, collection is manual, vendor-supported, and taken only with operations concurrence, which is the OT exception the outcome records.

#### RS-2.3.2: Forensic Analysis Tools Integration

**Description:** Field and integrate the forensic toolchain that examines collected images, memory captures, and artifacts offline, and bind its findings back to the incident record so the analysis and the incident it belongs to do not live in separate systems.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(12) (partial) mapping. The enhancement's analysis of malicious code and residual artifacts is performed here against a working copy rather than against the original or against a production host.

The examination environment is isolated by construction, since detonating recovered malware to learn what it does is a legitimate forensic step, though a catastrophic one to perform on a network the adversary can still reach.

In a classified program the analysis environment has to sit inside the boundary at the classification of the highest evidence it may hold. That is the driver behind the one-time cost rating. A commercial forensic lab service is not an option, so the toolchain has to be procured, accredited, and staffed inside the enclave.

It is not tagged Automate, because the integration is generic and the examination itself is analyst-led. The framework applies the same exclusion to threat hunting and penetration testing.

#### RS-2.3.3: Immutable Evidence Storage

**Description:** Stand up the evidence repository under a retention lock that prevents modification and deletion for the duration of the hold, restrict access to named responders under separation from the administrators of the systems the evidence came from, and record a cryptographic hash at ingest that every later verification is checked against.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity supports the outcome's AU-10 (partial) mapping by making the custody record and the items it covers tamper-evident. A custody entry is deniable if the party with the motive can edit the store it lives in.

The separation requirement is the substantive one and the one most often collapsed for convenience, since evidence collected from a system must not be deletable by that system's administrator, who is among the populations an insider investigation would examine.

Hash at ingest rather than at first examination, since a hash computed after the item has sat in a mutable staging location attests to nothing that happened before it.

This store is deliberately not the centralized audit log repository the Detection domain's Audit Log Integrity Protection outcome hardens. In a classified program it is accredited at the classification of the highest evidence it may hold, which ordinarily rules out the enterprise object storage tier.

#### RS-2.3.4: Compliance and Legal Requirements

**Description:** Determine with program counsel, the PSO, and the AO how long each class of evidence must be held, what triggers a legal hold and who may release one, and what the custody record must capture, maintain that record so every collection, access, transfer, and release of an item is bound to the identity that performed it, and document the retention terms and legal-hold triggers in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-10 (partial) mapping, since the custody record is the mechanism that makes evidence handling non-repudiable rather than merely logged. That is why the Description states the binding to an authenticated identity as a requirement rather than leaving it to the store's default access log.

Set the default retention on the evidence repository from the longest obligation the program carries, because a hold placed after a retention policy already expired the item is not a hold, and the determination is normally made weeks after the incident closed.

Evidence taken from a classified system carries its classification with it into the store and out to any recipient. Thus, release is a classification determination made with the PSO before it is a records one, on the same basis the sibling capability's External Stakeholder and Authority Notification Procedures activity records. The determinations reached here are consolidated into the IRP rather than kept only in this outcome.

### RS-2.4: Asset Criticality and Business Impact Assessment

**Description:** Identical malware on two hosts describes one incident where the host runs a development sandbox and quite another where it runs the mission's primary processing chain, and a response that treats the two alike will spend its scarcest hours in the wrong place. Establish what the program's systems, services, and data actually support, rate each accordingly, and carry that rating into the incident record so prioritization follows mission consequence rather than alert volume. Maintain the rating as a property of the asset inventory rather than assigning it during the incident, since a criticality judgment made under time pressure by whoever is on call is the one least likely to be right.

**NIST Control Mapping:**

- **RA-9 (partial):** a slice disjoint by subject from the one the Protect pillar's Artificial Intelligence domain already holds. There, Robustness Requirements Definition and Robustness Threshold Validation Against Acceptance Criteria carry the writing and verifying halves of a single ML-scoped claim, namely how much the mission depends on a given model's output being correct. What is claimed here is the general criticality analysis across the program's systems, services, and data, performed to prioritize incident response rather than to set a model's robustness bar. It is cited at the base because RA-9 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CP-2 and CP-2(8) are deliberately not claimed even though identifying critical assets is nominally that enhancement's subject, because the Recovery domain's Contingency Planning capability owns the contingency plan (CP) and the availability-driven business impact analysis behind it. The two determinations should be drawn from one shared asset register rather than two. That dependency is stated here so the program does not rate the same asset twice on two scales that disagree. RA-2 is not claimed either, since categorizing the system and its information types at the impact level is the Manage pillar's Security Categorization, whose determination bounds this rating rather than being replaced by it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** criticality is a property of the asset inventory rather than of the environment an asset sits in, so every system, service, and data store the program fields is rated against the same scheme wherever it runs.
- **Cyber-Physical System (OT/ICS):** process-segment assets are rated against that same scheme so a control-system incident is prioritized on mission consequence alongside enterprise incidents rather than against a register of its own.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the systems, services, and data stores the criticality scheme rates directly, each carrying a tier and a named accountable owner in the inventory.
- **Identity Platform, Network Infrastructure:** rated on the same scheme despite supporting the mission derivatively rather than directly, which is the class the Business Impact Classifications activity names as the most consistently under-rated.
- **OT/ICS Device:** process-segment devices carry a criticality rating for the same reason the outcome spans the OT deployment type. A control-system asset's mission consequence is what decides where a response spends its scarcest hours.

**Security Impact:** Moderate rather than High, because the rating enables correct prioritization without detecting, preventing, or containing anything itself. Its absence produces a response that is slow in the wrong place rather than one that never happens.

#### RS-2.4.1: Business Impact Classifications

**Description:** Rate every system, service, and data store in the inventory against a tiered criticality scheme that states for each tier the mission consequence it represents and the response commitment it carries, name an owner accountable for each rating, and record the scheme in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) mapping. Keep the scheme to three or four tiers with a stated expectation of how few assets belong in the top one, since a rating exercise in which every system owner declares their own system most critical has produced a flat list under a tiered name.

The assets most consistently under-rated are the ones whose criticality is derivative rather than intrinsic, since the identity platform, DNS, PKI, and the log pipeline itself do nothing for the mission directly, while everything the mission runs on stops without them.

Ratings drift as the program changes, which is why the review is annual and keyed to the asset inventory rather than performed once at fielding. It is coordinated with the Recovery domain's contingency planning owner so both efforts read the same register.

#### RS-2.4.2: Business Impact Scoring Integration into Incident Prioritization

**Description:** Expose the criticality rating as a field the incident platform reads from the asset inventory automatically, and make it an input the severity calculation consumes rather than a note in the record's body a responder is expected to notice.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the join between three things, and none of them delivers anything alone. They are the rating its sibling produces, the enrichment that attaches it under Automated Context/Asset Enrichment, and the model that weighs it under Severity Scoring Model Definition.

A criticality scheme that lives in a spreadsheet is documentation rather than an input, and that distinction separates a program whose severities reflect mission consequence from one that merely agreed they should.

Decide explicitly what an asset missing from the inventory scores, because defaulting an unknown asset to the lowest tier means the systems nobody tracked are also the ones nobody escalated. It is not tagged Automate, since the framework excludes generic integration work from the discipline regardless of what the integrated systems then compute.

### RS-2.5: Automated Severity Scoring and Escalation

**Description:** Severity assigned by whoever happens to be looking produces a queue ordered by analyst temperament, which is why two structurally identical incidents draw a phone call at midnight and a ticket read on Tuesday. Compute severity from the incident's own attributes against a model the program agreed to in advance, route and page on the tier that model produces, and measure the outcome so response performance is a number the program can watch move rather than an impression it defends. This outcome owns the model, the routing decision, and the measurement, while the channels a page travels over are fielded by the preceding Incident Preparation capability.

**NIST Control Mapping:**

- **IR-4 (partial):** a fourth slice at the base, taken for the control's final clause alone, namely that the rigor of incident handling activities be comparable and predictable across organizational elements. A severity model fixed in advance and applied uniformly is what makes two structurally identical incidents receive the same handling whichever team received them, and no other outcome in the framework claims that clause. Each of the three slices it is disjoint from carries its own scope. The Protect pillar's Device and Infrastructure domain's Endpoint Response holds the endpoint-mechanism dimension, this domain's Incident Response Development holds the platform-specific procedure dimension, and the sibling Incident-Scoped Log Analysis and Investigation outcome holds the live detection and analysis phase.
- **Declined:** SI-4(12) is deliberately not reopened for the paging activity despite the enhancement's automated-alert language. It is already accounted for in full across two tracked-jointly partial slices, the Artificial Intelligence domain's Production Abuse Monitoring and the Detection domain's SIEM Capabilities, with the latter holding the program-wide alerting residual. IR-6(1) is held by Incident Preparation's Automated Notification Workflows for the notification mechanism itself. What is added here is the determination of which tier an incident falls into and therefore which of those existing paths it takes, not a second alerting engine. IR-3(3) is likewise not extended to the metrics activity, because that enhancement is held full by Incident Preparation's Incident Response Plan Testing and Exercises for exercise-derived measures, while what is measured here is live response performance.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** severity is a property of the incident rather than of the platform it occurred on, so the model, its routing, and its measures apply unchanged across every environment the program runs incidents in.
- **Air-Gapped/Isolated:** the escalation path terminates inside the boundary and the dashboard is rendered from that enclave's own records.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** the platforms the severity model is applied, routed, and measured on, namely the detection platform and the IT service management system holding the incident record. The channels a scored record pages over are the preceding capability's components rather than this outcome's, on the same reasoning that keeps IR-6(1) there.
- **AI/ML System:** cited on the strength of AI Incident Type Taxonomy and Severity Mapping alone. That activity is the one whose classification terms exist only for a fielded model and reach across its serving interface, prompt layer, agentic behavior, and training state.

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

**Supplemental Guidance:** This activity carries the outcome's IR-4 (partial) mapping, since the model is the instrument through which handling rigor becomes predictable rather than personal.

Confidence earns its place as an explicit term because without it the model cannot distinguish a high-impact certainty from a high-impact guess, and a program that omits it either pages on every unconfirmed detection or quietly discounts severity in ways nobody can audit.

A model with no documented override will be overridden anyway, so name who may raise or lower a computed severity and require the reason on the record. That turns an override from a silent defeat of the model into evidence for revising it.

Bind the top tier to the reporting deadlines the sibling capability's Regulatory/AO Incident Reporting Workflow and Timelines activity enumerated. That way, declaring an incident at that tier starts the correct clock rather than leaving the two determinations to be reconciled later. The criticality term is supplied by the sibling Asset Criticality and Business Impact Assessment outcome and is not defined here.

#### RS-2.5.2: AI Incident Type Taxonomy and Severity Mapping

**Description:** Enumerate the AI-specific incident types the program's fielded models can produce, such as adversarial or jailbroken output, data poisoning, prompt injection exploitation, model theft, inference manipulation, PII leakage via model output, adversarial concept drift, agentic scope violation, high-risk-action approval gate bypass, and unauthorized tool-call chaining, then map each to the severity model's tier boundaries, embed the taxonomy in the incident ticketing system so an AI-flagged record classifies consistently regardless of who is on shift, and document the taxonomy and severity mapping in the IRP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries a further instance of the outcome's IR-4 (partial) comparable-and-predictable clause, the same clause the sibling Severity Scoring Model Definition activity carries. It extends that activity's generic impact, criticality, and confidence function with the incident-type term an AI failure mode needs to classify consistently. A data poisoning finding and a single jailbroken response are not comparable events under the same impact scoring, even when they reach assets of identical criticality. A taxonomy naming each type explicitly keeps the model from being reverse-engineered per incident by whoever triages it.

The taxonomy's entries are populated from where each failure mode is actually detected rather than defined from first principles. Adversarial output and prompt injection are what the Artificial Intelligence domain's Model Serving capability's input and output filtering surfaces. Data poisoning is what that domain's Data Poisoning Prevention and Detection outcome surfaces. Model theft is what its Extraction Abuse Monitoring surfaces, and adversarial concept drift is what its Model Drift Detection and Alerting surfaces. Agentic scope violation is what the Identity domain's AI Agent Identities outcome's authorization boundary and delegated-authority controls surface. High-risk-action approval gate bypass is what Model Serving's Agentic Tool-Call/Action Output Validation and the Identity domain's High-Risk Action Human Approval Gate surface jointly. Unauthorized tool-call chaining is what the Detection domain's Agentic AI Tool-Call and Action Logging (Application/API Logging) surfaces from the action-by-action record. This activity maps each source's finding to a severity tier rather than re-detecting any of them.

It is not tagged Automate despite feeding an automated ticketing pipeline, because the taxonomy itself is a classification decision rather than an enforcement or detection mechanism. The outcome's own guidance draws the same distinction around Severity Scoring Model Definition.

#### RS-2.5.3: Automated Escalation Routing and Paging

**Description:** Wire the computed severity tier to the escalation path it selects so a scored record pages the on-call rotation, the response lead, or program leadership without a person deciding each time, and re-escalate automatically when a tier's acknowledgment window passes unanswered.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Automate on the framework's substance-based test, because it removes the human relay between a scored incident and the person obliged to answer for it.

It delivers over the channels Incident Preparation's Incident Notification Channel Configuration activity fields, and through the integration its Monitoring Platform and Event Streaming Integration activity built. That is why no IR-6(1) or SI-4(12) claim is opened here, and why what is configured is the tier-to-path mapping rather than a transport.

Test the path for every tier rather than for one, since the highest tier is exercised least often in normal operation and is the one whose silent failure costs most. Verify it again after any change to the on-call roster or the paging vendor's configuration.

#### RS-2.5.4: Incident Response Metrics Dashboard

**Description:** Build the view the security organization and program leadership read incident performance from, covering mean time to detect and to respond, open incidents by severity and by age, and adherence to the acknowledgment and reporting commitments each tier carries, and document which metrics are tracked and what each one measures in the IRP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the capability's Visualize instance. It is distinct from the Detection domain's SIEM Capabilities Dashboard Monitoring activity, which renders the alert queue and ingestion health, while these views render what the program did with the incidents that queue produced.

Mean time to detect is only meaningful when the discovery timestamp was captured at record creation rather than reconstructed afterward, which is a direct dependency on this capability's Automated Incident Ticket Creation from Correlated Detection Alerts activity and the reason that field is named there.

Age of open incidents by severity is the measure that exposes the failure the averages hide, since a program with a good mean time to respond and three top-tier incidents open for a month has a staffing problem rather than a tooling one.

These measures feed the systemic lessons learned process in the following capability. They are kept separate from the exercise-derived measures Incident Response Plan Testing and Exercises produces under IR-3(3), since the difference between them is whether the program found the defect or an adversary did.

## RS-3: Incident Containment, Recovery, and Lessons Learned

Analysis that never becomes action leaves the adversary exactly where the first alert found them. This is the phase in which a program either stops an intrusion or merely narrates it. The capability owns what is done to the incident once its record, scope, and severity exist. This includes the orchestration layer that executes a decided response the same way every time, the automated containment that separates a compromised host or account from everything it can still reach, and the human-approved path reserved for assets where an automatic action could injure someone or halt a process. It also includes the eradication that removes an adversary's footholds rather than only the one artifact that was detected, the spillage procedures that treat classified information itself as the contaminant, the verification that gates a restoration, and the review loop through which a real intrusion changes the program. The record, scope, and severity that Incident Detection, Analysis, and Investigation produced are consumed here rather than re-derived. Lastly, the determinations reached below are consolidated by the domain's closing Incident Response Planning capability into the IRP.

### RS-3.1: SOAR Capabilities

**Description:** Executing a response from memory at three in the morning produces a different response each time, and the steps most often skipped are the ones nobody misses until the incident is over. Stand up the orchestration layer that runs the program's decided response as code, and wire it to the detection platform it takes its triggers from and to the ticket it writes its actions back to. Put an explicit approval gate in front of every action whose blast radius exceeds what the program will let a machine decide alone. This outcome owns the execution engine and its authorization boundary, while which containment actions exist and what they touch belong to the outcomes that follow.

**NIST Control Mapping:**

- **IR-4(1) (partial):** claimed as a second slice of the enhancement, disjoint by scope from the slice the Protect pillar's Device and Infrastructure domain's Endpoint Response holds through its Automated Investigation and Response activity. That activity is scoped to the automation-driven triage, context-gathering, and remediation one platform's own agent performs on the device, and its guidance names the program-wide orchestration and approval-workflow content of this domain as its counterpart. What is claimed here is that counterpart, namely automated support for the incident-handling process across the endpoint, identity, network, cloud, and ticketing mechanisms at once. No single vendor's agent provides that, and it is the layer an action reaching four platforms in sequence is executed from. The two slices are tracked jointly to demonstrate the enhancement in full.
- **Declined:** No IR-4 base claim is opened here. This capability's base slices are taken one per phase by the outcomes that perform containment, eradication, recovery, and the lessons-learned loop, while an orchestration engine executes those phases rather than constituting one of them. IR-4(9) is deliberately not claimed even though it is unheld anywhere in the framework. The enhancement's subject is the timely deployment of new or replacement capabilities in response to an incident, an organizational agility measure, and nothing in this outcome fields one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the orchestration layer fires against the endpoint, identity, network, cloud, and ticketing mechanisms the program operates in each of these environments, and an isolated enclave runs its own instance rather than reaching a hosted one.
- **Cyber-Physical System (OT/ICS):** omitted. An orchestrated action against a control-system asset is not what this outcome executes, since that path belongs to the sibling Human-in-the-Loop Containment outcome on the same basis Endpoint Response excludes the environment its agent cannot reach.

**Affected Components:**

- **Compute, Identity Platform, Network Infrastructure, Device/Workstation:** the platforms a playbook acts across in sequence.
- **Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS):** cited on the strength of SOAR-to-SIEM/Ticketing Integration alone. These are the platform the orchestration layer takes its triggers from and the system of record it writes its actions back to.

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

**Supplemental Guidance:** This activity carries the core of the outcome's IR-4(1) (partial) mapping and is the capability's first Automate instance. A playbook replaces the manual console sequence a responder would otherwise perform under time pressure.

Scope the set to the incident types the environment actually produces, on the same basis Incident Preparation's Cloud Platform-Native Incident Response Runbook Development activity scopes its own. Build each playbook against a runbook that already exists rather than inventing the procedure inside the automation tool, where it becomes unreadable to anyone not maintaining it.

A playbook that has not run since the platform it calls last changed its API is a liability rather than an asset, so exercise the set on the cycle the functional exercise runs on.

It is Level 3 because the mandatory handling obligation is met by procedures a responder executes. Orchestration raises the speed and consistency of that execution rather than substituting for its existence.

#### RS-3.1.2: SOAR-to-SIEM/Ticketing Integration

**Description:** Connect the orchestration platform to the SIEM it takes its triggers from and to the ticketing system of record it writes back to, so a playbook fires from a correlated alert and every action it took lands in the incident record as an auditable entry.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4(1) (partial) mapping by supplying the trigger the automation fires on and the record its actions are accountable to. Write-back is the half most often deferred and the one an assessor asks about, because an automated containment nobody can reconstruct afterward is indistinguishable from an outage of unknown cause.

It is deliberately not tagged Automate, since the framework excludes generic integration work from the discipline regardless of what the connected platforms then do. The preceding capability's XDR/SIEM-to-ITSM Integration for Incident Record Creation activity receives the same treatment. The record it writes to is the one that capability's Automated Incident Creation and Enrichment outcome raises, and no second record is opened here.

#### RS-3.1.3: Automated Response Action Approval Workflow

**Description:** Classify every automated response action by the disruption it can cause, let the low-impact ones execute unattended, route the rest to a named approver with the incident context, a decision deadline, and a recorded outcome before the action runs, and document the classification and approval workflow in the IRP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the authorization boundary the outcome's IR-4(1) (partial) mapping depends on. An enhancement about automated support for incident handling is only tolerable where the program has decided in advance which actions a machine may take unattended.

Set the boundary by consequence rather than by technology, since quarantining a workstation and quarantining the domain controller are the same API call against different assets, so the classification is made per asset class rather than per action type.

Give every request a deadline and a documented default, because an approval workflow with no timeout converts an automated response into a manual one that also waits for a notification to be read.

It is not tagged Automate, because the deliverable is a decision and routing policy rather than an enforcement mechanism. The control-system instance of the same pattern belongs to the sibling Human-in-the-Loop Containment outcome, which routes to operations personnel rather than to the response team.

### RS-3.2: Automated Containment and Isolation Procedures

**Description:** An adversary who reaches a second host during the twenty minutes it took to isolate the first has been handed the environment rather than denied it, since containment is the one phase of a response where elapsed time converts directly into scope. Implement the network-layer and identity-layer containment actions the program has authorized, invoking them through the enforcement points' own APIs so that a decision to contain becomes an enforced state in seconds rather than in a change ticket. Define for each action the condition that triggers it, the evidence it must not destroy, and the path by which it is reversed once the affected asset is clean.

**NIST Control Mapping:**

- **IR-4 (partial):** claimed at the base as a fifth slice of the control. Every base slice this capability opens is scoped to exactly one phase of the control's own enumeration so the claims stay legible against each other, and this one is the containment phase. It is disjoint from the four already held. The Protect pillar's Device and Infrastructure domain's Endpoint Response holds the endpoint-mechanism dimension, and this domain's Incident Response Development holds the platform-specific procedure dimension. The preceding capability's Incident-Scoped Log Analysis and Investigation holds the detection and analysis phase, and its Automated Severity Scoring and Escalation holds the control's comparable-and-predictable clause.
- **IR-4(2) (full):** the only claim of the enhancement in the framework, whose subject is dynamic reconfiguration of system components as part of incident response. Its own discussion names access control lists, filter rules for firewalls and gateways, and intrusion prevention parameters, which is what both activities reconfigure.
- **AC-2(3) (partial):** claimed as a second slice, split by trigger from the slice the Identity domain's Account Lifecycle and Identity Data Quality outcome holds for termination and for inactivity or orphaning, whose guidance already records that claim as deliberately partial. It is also split from the third slice, which the Identity domain's Application and Service Account Identities outcome holds for a non-person entity account that has fallen out of association with an owner or with a purpose. The trigger taken here is the enhancement's policy-violation condition applied to an account an incident has established as compromised, and the three are tracked jointly.
- **AC-2(13) (full):** unheld elsewhere, the enhancement obliging that accounts of individuals discovered to pose a significant risk be disabled within a defined period. That is the containment action an insider-threat incident calls for, and the Detection domain's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection outcome produces the discovery for it without acting on it.
- **Declined:** IR-4(5) is deliberately not opened as a second slice. The enhancement's subject is a configurable capability to automatically disable the system when a security violation is detected, held at the endpoint-agent scope by Endpoint Response's Device Isolation. What this outcome reconfigures instead is the set of enforcement points around a system that keeps running, which IR-4(2) describes exactly and IR-4(5) does not. AC-12 is not reopened, since session termination on inactivity and on defined conditions is held full by the Identity domain's Continuous Authentication, while what is performed here is an administrative revocation of live sessions during an incident. SC-7 and its enhancements are likewise untouched, because boundary protection design is the Network and Environment domain's, and this outcome operates those boundaries rather than architecting them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the network and identity enforcement points a containment action is invoked through exist in each of these environments, and an isolated enclave contains through its own instances of them.
- **Cyber-Physical System (OT/ICS):** omitted. An automatic containment action against a process-control asset is precisely what the sibling Human-in-the-Loop Containment outcome exists to prevent.

**Affected Components:**

- **Segmentation Policy, Network Firewall, Network Access Control (NAC), DNS Infrastructure:** the network-layer enforcement points Network Isolation Automation reconfigures through their own APIs.
- **Identity Lifecycle and Governance, Human Authentication, Privileged Access Management:** the identity-layer enforcement points Account and Access Control Automation disables the account, revokes the sessions, and strips the privileged role assignments through.
- **Compute, Device/Workstation:** the assets those containment actions are taken against. Compute stays at the parent level because a quarantine action reaches server-class hosts, containers, and the workloads no agent runs on alike.
- **Application/API:** omitted. The session and refresh-token revocation the account activity performs is an identity-platform action rather than a change to an application or its interface contract.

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

**Supplemental Guidance:** This activity carries the whole of the outcome's IR-4(2) (full) mapping and part of its IR-4 (partial) containment slice. It is tagged Automate on the framework's substance-based test.

The mechanism is what separates it from the endpoint agent's own quarantine, since the action is taken at the switch, the firewall, the network access control system, and the cloud security group, which is the only path that reaches an unmanaged host, an appliance, or a workload no agent runs on.

Isolation has to preserve what the investigation still needs. Thus, a quarantine segment that keeps the management and telemetry paths open is worth more than a port shutdown that also blinds the responder to what the host does next.

Write the reversal path at the same time as the action, since containment rules pushed during an incident and never removed accumulate into a network nobody can explain a year later.

#### RS-3.2.2: Account and Access Control Automation

**Description:** Disable an account that an incident has established as compromised or whose holder it has identified as a significant risk, revoke its active sessions and refresh tokens, force reauthentication, strip the privileged role assignments an adversary would otherwise retain, and define the reinstatement path each of those actions is reversed through.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-2(3) (partial) and AC-2(13) (full) mappings and the remainder of its IR-4 (partial) and IR-4(2) (full) coverage. It is tagged Automate on the same basis as its sibling.

Disabling an account without revoking its live sessions and refresh tokens leaves the adversary authenticated for as long as the token lives, which is the most common gap between a containment action believed complete and one that was. It is why the Description names revocation rather than assuming it follows.

Privileged role assignments outlive the account they were granted to on several platforms. Thus, the assignment is stripped as well as the account disabled.

Reinstatement needs a defined path and an owner, because an account disabled during an incident and forgotten becomes a mission outage the response team is blamed for, while one reinstated informally undoes the containment.

### RS-3.3: Human-in-the-Loop Containment

**Description:** Isolating a controller mid-process can do more damage than the intrusion that prompted it, and no security argument survives an incident in which the response injured someone or destroyed a batch. Decide in advance, per asset class, which containment actions are safe to take at all and which of those a machine may take unattended, and route everything else to the operations authority who owns the physical process. Hold a written isolation procedure for each asset type that operations has already agreed to. For these assets the slower path is the correct one rather than a concession to their limitations.

**NIST Control Mapping:**

- **IR-4(3) (full):** the only claim of the enhancement in the framework, whose obligation is to identify defined classes of incidents and take defined actions in response to them so that mission and business functions continue. Its own discussion names orderly system degradation, system shutdown, and fallback to manual mode among those actions. The three activities satisfy it together, since the classification identifies the asset and incident classes, the routing establishes who authorizes an action for each, and the runbook is the predefined action itself. The Protect pillar's Device and Infrastructure domain's Endpoint Response records from its own side that containment of the non-agentable OT and legacy asset class runs through a human-in-the-loop, operations-coordinated path rather than through an on-device response agent. That is the obligation this outcome takes up.
- **Declined:** No IR-4 base slice is opened here. The containment phase of the base control is held by the sibling Automated Containment and Isolation Procedures outcome, while this outcome takes the enhancement that describes its scope more precisely, per the framework's preference for enhancement-level citation. No claim is opened against the safety engineering the program conducts around this equipment either, since that is a systems-engineering discipline outside the SABER's scope in the same way the personnel and physical controls are. What is defined here is the security response's deference to it.

**Deployment Type:**

- **On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the safety-critical and process-control assets this outcome governs sit on program-operated infrastructure and inside isolated enclaves, which is where the classification, the routing to operations, and the pre-approved runbook all apply.
- **Cloud:** omitted. Those assets do not sit on a provider's infrastructure, and a cloud workload whose containment would be unacceptably disruptive is gated through the sibling SOAR Capabilities outcome's approval workflow instead.

**Affected Components:**

- **Industrial Controller/SCADA:** the HMIs, engineering workstations, and historians the classification and runbook activities cover sit inside this sub-value by definition. The general-purpose compute and workstation estate is contained through the sibling Automated Containment and Isolation Procedures outcome rather than through the operations-approved path defined here, which is why neither of those categories is cited.
- **OT/ICS Zone-Conduit Segmentation (IEC 62443):** the zone and conduit boundaries a manual isolation procedure acts on when a process segment is separated and run in fallback-to-manual mode.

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

**Supplemental Guidance:** This activity carries the identification half of the outcome's IR-4(3) (full) mapping. It is performed with the engineering and operations organizations rather than by the security organization alone, since they hold the knowledge of what de-energizing a segment does and the response team does not.

The prohibited category is worth stating explicitly, since some actions are never safe on some assets under any incident, and recording that is more useful than an approval workflow nobody will ever approve.

Where an asset's classification cannot be established, treat it as requiring approval by default. The assets whose behavior nobody could describe are the ones an automatic action is most likely to break.

#### RS-3.3.2: Human Approval Workflow Routing to OT/Plant Operations Personnel

**Description:** Route every containment action the classification marks as requiring approval to the control room or operations authority on shift, carrying the incident context and the specific action requested, and hold the action until that authority answers or the fallback the IRP records applies.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the authorization half of the outcome's IR-4(3) (full) mapping. It differs from the sibling SOAR Capabilities outcome's approval workflow in who answers. That path routes to the response team's own decision authority, while this one routes to whoever holds the process at that moment, which on a rotating shift is a role rather than a person.

The request has to arrive over a path the control room actually watches, and an approval sitting in an enterprise mail queue nobody in the plant reads is the failure this activity exists to prevent.

Record in the IRP what happens when no authority answers inside the window, since defaulting to no action at all is a decision the program should take deliberately rather than arrive at by silence.

#### RS-3.3.3: Pre-Approved Manual Containment Runbook

**Description:** Write, for each asset type in the process segment, the manual isolation procedure operations has already agreed to, naming the step sequence, the safe process state each step requires, and the fallback-to-manual-control mode the segment runs in while the isolation holds.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the predefined-action core of the outcome's IR-4(3) (full) mapping. The enhancement's fallback-to-manual-mode and orderly-degradation language is what these procedures describe for the program's own equipment.

Pre-approval is the substance of it, since a procedure operations agreed to during a planning cycle is executable during an incident, while one drafted during the incident becomes a negotiation held with the adversary still resident.

Rehearse the set through the discussion or simulator form that Incident Preparation's Functional Incident Response Exercise Execution activity reserves for control-system segments. Live execution against process equipment is itself the risk this outcome addresses.

It is classified Documentation rather than Process because the deliverable is the written procedure operations has countersigned, not the act of executing it.

### RS-3.4: Eradication and Threat Removal

**Description:** Evicting an adversary from the host they were found on while leaving them a valid credential, an unpatched service, and a scheduled task inconveniences them rather than removes them, and their return will look like a new incident to everyone except them. Remove every foothold the incident's established scope accounts for, force the reset of every credential and secret that scope could have exposed, and close the vulnerability the intrusion entered through everywhere it exists rather than on the compromised host alone. None of it begins until the evidence the preceding capability preserves has been collected, since eradication destroys the artifacts an investigation still needs.

**NIST Control Mapping:**

- **IR-4 (partial):** claimed at the base as a sixth slice. Under this capability's per-phase convention it is scoped to the eradication phase of the control's first clause, and it is disjoint from the containment slice the sibling Automated Containment and Isolation Procedures outcome holds.
- **IA-5 (partial):** a slice scoped to the control's event-triggered clause, the changing or refreshing of authenticators when defined events occur, where the event is a confirmed compromise rather than the expiry of a cadence. It is disjoint from the two slices the Identity domain holds, namely Credential Management at the PIV and CAC issuance, renewal, and revocation lifecycle and Secrets and Credentials Protection at the vaulted non-person-entity secret. It is cited at the base because none of IA-5's Rev 5 enhancements describes an incident-triggered reset spanning every authenticator class at once.
- **Declined:** SI-3 is deliberately not claimed even though malicious code removal is nominally its subject. The control is already divided by mechanism across the Device and Infrastructure domain's Malicious Code Protection, the Application domain's Malware Scanning, and the Artificial Intelligence domain's Model Artifact Malware/Unsafe-Deserialization Scanning. All of these are detection and removal mechanisms this outcome invokes rather than a second set it fields. SI-2 and RA-5 are likewise untouched, since the disposition of a vulnerability an incident surfaced belongs to the Device and Infrastructure domain's Vulnerability and Patch Management. That is the same boundary Incident Preparation's Incident Reporting and External Communications outcome drew when it declined IR-6(2).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** footholds are removed, credentials reset, and the entry vulnerability closed wherever the incident's established scope reached, which is a property of the compromise rather than of the hosting model.
- **Cyber-Physical System (OT/ICS):** included because a compromised engineering workstation or controller has to be cleaned before its segment returns to service. On process equipment, however, the eradication is a vendor-supported reflash performed with operations concurrence rather than a remediation action a responder invokes, an exception recorded under that activity.

**Affected Components:**

- **Compute, Device/Workstation, Application/API:** the hosts, workstations, and running services the adversary's implants, dropped artifacts, and persistence footholds are removed from and the exploited vulnerability is closed on.
- **Artifact/Model Registry, Secrets Vault:** cited rather than the bare Storage/Database category. The storage this outcome actually reaches is the registry a rebuilt image is republished to and the vault a rotated secret is held in, rather than the program's data stores at large.
- **Identity Platform:** the identity-side persistence of malicious application registrations, consent grants, and added federation trusts is removed here, and the credential and token resets execute through it.
- **Network Infrastructure:** the exposed service or misconfiguration an intrusion entered through is closed at the network layer as well as on the compromised host.
- **OT/ICS Device:** kept at the parent level because the removal activity's reflash reaches the controller estate while the closure activity's compensating-control path is the ordinary disposition for the unpatchable legacy estate beside it.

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

**Supplemental Guidance:** This activity carries the core of the outcome's IR-4 (partial) eradication slice. Persistence is where eradication is ordinarily judged and ordinarily fails, because the mechanism found first is rarely the only one installed. The identity-side footholds survive a rebuild of every host in the environment. Examples include a malicious application registration, a consented OAuth grant, and an added federation trust.

Where the compromise reached the operating system's trust boundary, rebuild from a known-good image rather than clean in place, and make that a decision the program takes on stated criteria rather than one an engineer takes on confidence.

On a control-system device the equivalent action is a vendor-supported firmware or project reflash scheduled into a maintenance window, which is the OT exception the outcome records. It is not tagged Automate, because the removal is an analyst-directed action taken per incident rather than a standing enforcement mechanism. The Protect pillar's Device Response activity receives the same treatment.

#### RS-3.4.2: Post-Compromise Credential and Secret Reset/Rotation

**Description:** Determine from the incident's established scope every credential, token, key, and secret the adversary could have reached, force the reset or rotation of each through the mechanisms the Identity domain already fields, and verify that no consumer of a rotated secret is still presenting the old one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5 (partial) mapping and part of its IR-4 (partial) eradication slice. It executes through mechanisms that already exist. These are the Identity domain's Secrets and Credentials Protection for vaulted non-person-entity secrets, its Credential Management for PIV and CAC revocation and reissue, and the Data domain's Key Lifecycle Automation for cryptographic keys. Thus, what is defined locally is the blast radius, the ordering, and the verification rather than a second rotation mechanism.

Scope by what the adversary could have reached rather than by what they were seen using, since a credential harvested and unused is the one they return with.

Ordering matters wherever secrets are chained, since a vault credential rotated before the workloads consuming it are updated produces a self-inflicted outage in the middle of an incident. That is the ordinary reason a program defers the rotation it most needs.

#### RS-3.4.3: Exploited-Vulnerability Closure Verification

**Description:** Identify the vulnerability, misconfiguration, or exposed service the intrusion entered through, drive its remediation to closure on every instance in the environment rather than on the compromised host alone, and verify by rescan or test before the affected systems return to service.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IR-4 (partial) eradication slice and is the step that decides whether the same intrusion happens twice. Remediating only the compromised instance is the common shortcut and leaves every identically configured host available. Therefore, closure is driven across the whole population the initial access vector exists in.

Verification is by rescan or test rather than by a change record marked complete, because a patch deployed to a host that has not rebooted is a patch not yet in effect.

Where no fix is available, the compensating control chosen instead is recorded against the incident. It is carried into the Device and Infrastructure domain's Vulnerability and Patch Management backlog rather than closed out here.

### RS-3.5: Classified Data Spillage Response

**Description:** Classified information landing on a system not accredited to hold it is the one incident class in which the data itself is the contaminant, and its cost grows with every replica, index, and backup taken after it arrived. Establish what spilled and everywhere it propagated, isolate the contaminated systems, suspend the access paths that reached them, and sanitize or destroy what cannot be cleaned in place. Report the spill to the authorities whose deadlines govern it over a path that does not run through the contaminated systems. Treat the sequence as ordered, since a spill contained after the nightly backup has replicated it has multiplied the sanitization work rather than reduced it.

**NIST Control Mapping:**

- **IR-9 (full):** the only claim of the control in the framework, landing here by the reservation Incident Preparation's Incident Reporting and External Communications outcome recorded when it declined the control in favor of this one. The base control's clauses are carried activity by activity. Spillage Identification and Scope Determination carries the identification of the specific information involved and of the other systems subsequently contaminated, and Spillage Containment and Access Suspension carries the isolation of the contaminated system or component. Contaminated Media and System Sanitization carries the eradication of the information from it. Finally, Spillage Reporting and Authority Notification carries both the assignment of responsibility for spill response and the alerting of personnel over a communication method not associated with the spill.
- **IR-9(3) (full):** claimed for the procedures that keep personnel impacted by a spill able to carry out their assigned tasks while the contaminated systems are undergoing corrective action, which is the clean-replacement work the sanitization activity names.
- **IR-9(4) (partial):** claimed for the controls applied to personnel exposed to information outside their access authorizations. The system-side half, suspending the accounts and access paths that reached the spilled information, is claimed here. The personnel-security half, the debriefing and adjudication of the exposed individuals, is the PSO's and falls outside the SABER's scope entirely rather than to another outcome.
- **Declined:** IR-9(1) is not cited because it is withdrawn in SP 800-53 Rev 5 and incorporated into the base control, whose responsibility-assignment clause the reporting activity already carries. IR-9(2) is deliberately not claimed, since no training activity exists under this outcome and the response team's own training is held full by Incident Preparation's Develop Team Training under IR-2. A program whose AO tailors IR-9(2) in should extend that curriculum rather than open a claim here. MP-6 and MP-6(1) are not opened as a third slice. Both are already divided between the Device and Infrastructure domain's Resource Decommissioning Governance for logical resource teardown and the Data domain's Media Protection Policy and Procedures for physical media. The control's own trigger set is disposal, release from organizational control, and reuse, none of which is the in-place remediation a spill calls for. Where contaminated media is destroyed rather than remediated, the destruction is executed through that Data domain procedure rather than duplicated here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a spill is a transfer error rather than a hosting one. It is most consequential in the air-gapped enclave, where the cross-domain transfer path is the ordinary way information arrives at the wrong classification.

**Affected Components:**

- **Object/File Storage, Backup/Archive Repository, Search Index:** the fixed repositories and derived copies a spill propagates into, each of which the identification activity traces and the sanitization activity has to clean separately.
- **Removable Media:** added on the strength of Contaminated Media and System Sanitization alone, since portable media reached by a spill is destroyed or sanitized by a method the fixed repositories beside it do not use.
- **Virtual Machine/Server, Managed Device (Laptop/Desktop):** cited in place of the bare Compute category, because the contaminated hosts are server-class systems and endpoints rather than the compute estate at large.
- **Identity Lifecycle and Governance:** the accounts and access paths that reached the spilled information are suspended rather than deleted through it, which is what preserves the record of who was exposed.
- **Segmentation Policy:** cited in place of the bare Network Infrastructure category, since the isolation is a segmentation action rather than a change reaching the routing, wireless, or perimeter estate.
- **Cross-Domain/Boundary Transfer:** the guard or transfer mechanism the information ordinarily arrives through, which the identification activity traces back to and the containment activity stops.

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

**Supplemental Guidance:** This activity carries the identification clauses of the outcome's IR-9 (full) mapping and is where a spill is either bounded or underestimated.

The locations most often missed are the derived ones, which include the search index holding a snippet of the document, the backup taken after arrival, the replica in a second region, the endpoint cache of the user who opened it, and the mail item forwarded before anyone noticed. Each of these is a separate sanitization action later.

Determining the information's actual classification and caveats belongs to the original classification authority rather than to the response team, and the scope work proceeds on the conservative assumption while that determination is pending.

Discovery runs against the labeling and classification the Protect pillar's Data domain maintains, which is what makes the search tractable rather than a manual sweep of every store.

#### RS-3.5.2: Spillage Containment and Access Suspension

**Description:** Isolate every contaminated system and component from further replication, suspend the accounts and access paths that reached the spilled information, and hold both in place until the PSO and the AO authorize release.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the isolation clause of the outcome's IR-9 (full) mapping and the whole of its IR-9(4) (partial) mapping.

Isolation is stricter here than in ordinary incident containment because the objective is to stop further replication rather than to cut an adversary's connectivity. That puts the backup job, the replication target, and the synchronization client first among the things stopped. None of them is within reach of a network quarantine alone.

Suspend rather than delete, because an account or mailbox removed outright destroys the record of who was exposed, which the PSO's own determination depends on.

Release of any suspended system or account is authorized by the PSO and the AO rather than by the response team. That is why the Description states the hold as running until they act.

#### RS-3.5.3: Contaminated Media and System Sanitization

**Description:** Sanitize or destroy every contaminated system, volume, and piece of media by the method the spilled information's classification requires, verify and record each action, and stand up the clean replacements affected personnel keep working from while the corrective action runs.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the eradication clause of the outcome's IR-9 (full) mapping and the whole of its IR-9(3) (full) mapping. The clean replacements are what keep impacted personnel working while corrective action runs. They are also the part programs discover they need on the second day of a spill rather than the first.

Method follows the classification of the spilled information and the media type together, and for high-classification information on flash-backed media the answer is ordinarily destruction, for the reason the Data domain's media sanitization activity records. Specifically, the device reports what it overwrote, while the translation layer reallocates blocks the command never reached.

Every action is verified and recorded, since an unwitnessed sanitization is indistinguishable from a drive that was set aside. The replacement hardware and the destruction of contaminated media are real per-event spend, which is what the one-time cost rating reflects.

#### RS-3.5.4: Spillage Reporting and Authority Notification

**Description:** Report the spill to the PSO, the ISSM, the AO, and the original classification authority inside the deadline each imposes, using a communication path that does not traverse the contaminated systems, and record in the IRP the roles accountable for spill response and the notification path each uses.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the responsibility-assignment and alerting clauses of the outcome's IR-9 (full) mapping. The out-of-band requirement is the enhancement-grade detail sitting inside the base control and the one most often violated in practice. The reflex is to mail the details of the spill to the security officer over the system that is holding it, which spreads the contamination and creates a second reportable event.

Reporting a spill is a different obligation from the incident reporting that Incident Preparation's Regulatory/AO Incident Reporting Workflow and Timelines activity enumerates under IR-6. It runs to the PSO and the original classification authority, on deadlines set by security policy rather than by the AO's incident expectations. The two workflows are recorded side by side in the IRP so no responder is left to infer which applies.

Name the accountable roles by position rather than by person, since a spill discovered outside business hours is reported by whoever is present.

### RS-3.6: Recovery and Return-to-Operations Validation

**Description:** Restoring a system from an image taken after the adversary was already inside returns the intrusion to production alongside the service, on a schedule the program chose itself. Before any restoration begins, verify that its source predates the earliest confirmed adversary activity and carries none of the artifacts eradication removed, then watch the recovered systems, accounts, and paths at a raised monitoring level for a defined period after they return to service. This outcome supplies the incident-side gate and the post-return watch, while the backup, restoration, and disaster recovery machinery itself belongs to the Recovery domain.

**NIST Control Mapping:**

- **IR-4 (partial):** claimed at the base as a seventh slice, and it is the only claim in this capability scoped to two of the control's clauses at once. These are the recovery phase of the first clause and the whole of the second, namely the coordination of incident handling activities with contingency planning activities. That coordination is what a verification gate placed in front of the Recovery domain's restoration actually performs. It is disjoint from the containment and eradication slices its siblings hold and from the four opened before this capability.
- **SI-4 (partial):** claimed as a clause-scoped slice rather than a surface-scoped one, taking the control's requirement that the level of system monitoring activity be adjusted when there is a change in risk. The several SI-4 base slices already held across both pillars are each scoped to a monitoring surface, and none of them covers the decision to raise and later lower the level. The framework has divided a base control by clause once before in this domain, where the preceding capability's Automated Severity Scoring and Escalation took IR-4's comparable-and-predictable clause alone.
- **Declined:** No CP-family claim is opened, because CP-2, CP-10, and the rest are reserved for the Recovery domain's contingency planning capability, which owns the contingency plan (CP), the restoration procedures, and the business impact analysis behind them. The boundary is that this outcome decides whether a restoration may begin while that domain performs it. IR-3(2) is not extended here either, since that enhancement is held by Incident Preparation for the coordination of response testing with related plan owners, while what is coordinated here is a live restoration rather than an exercise.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because return to service is validated wherever the incident reached. In a control-system segment, the validation is performed jointly with operations before the segment is handed back to automatic control.

**Affected Components:**

- **Compute, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the recovered systems, accounts, and paths the clean-state gate is applied to and the raised monitoring level is held over after return to service.
- **Backup/Archive Repository:** the backup, image, or rebuild source whose date and contents the pre-restoration verification is performed against.
- **Security Information and Event Management (SIEM) Platform:** added on the strength of Post-Incident Heightened Monitoring alone, since the raised level and the incident-specific indicators are configured on the detection platform rather than on the recovered systems themselves.
- **Industrial Controller/SCADA:** cited rather than the bare OT/ICS Device category, since the joint validation before handback applies to the process segment's controllers, HMIs, and historians.

**Security Impact:** Moderate, because eradication and the Detection domain's ongoing monitoring partially compensate, though restoring from a compromised source without this gate can put the intrusion back into production.

#### RS-3.6.1: Pre-Restoration Clean-State Verification

**Description:** Verify before any restoration begins that the backup, image, or rebuild source predates the earliest confirmed adversary activity and carries none of the artifacts the eradication step removed, and gate the Recovery domain's restoration on that verification rather than letting the two run in parallel.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the coordination clause of the outcome's IR-4 (partial) mapping and is the reason that clause is claimed at all. The verification needs a date to compare against, namely the earliest confirmed adversary activity the preceding capability's investigation established. A restoration authorized before that date exists is a guess dressed as a decision.

Backups taken during an undetected dwell period are contaminated by definition, so the program needs a retention depth reaching behind its plausible dwell time. This activity raises that requirement against the Recovery domain's backup coverage rather than satisfying it itself.

Where no clean source exists, the fallback is rebuilding from a golden image and restoring data selectively, and settling that in advance is what keeps it from being invented during the outage.

#### RS-3.6.2: Post-Incident Heightened Monitoring

**Description:** Raise the monitoring level on the recovered systems, accounts, and network paths for a defined period after return to service, watching specifically for the indicators this incident produced, and return the level to baseline on a decision recorded against the incident record rather than by drift.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and the recovery-phase portion of its IR-4 (partial) mapping.

What distinguishes it from the program's standing detection coverage is specificity and duration. The indicators watched for are the ones this incident produced, promoted to alerting for a stated period rather than added to the permanent rule set. Any that prove durable are carried afterward by the Detection domain's Indicator of Compromise (IOC) Feed Management outcome.

Standing back down is a decision recorded against the incident record, because a heightened level nobody retired becomes the new normal, and its alert volume is what eventually trains analysts to ignore the source.

Reinfection inside this window ordinarily signals that eradication was incomplete rather than that a new intrusion occurred. Thus, it reopens the original incident rather than opening a second one.

### RS-3.7: Systemic Lessons Learned Process

**Description:** Every real incident is a paid assessment of the program's defenses, and most of what it bought is lost in the fortnight after the record closes. Convene a structured review after the incidents the program's criteria call for, produce findings against the detection that missed it, the procedure that slowed it, and the architecture that permitted it, and drive each finding to a closed change in a runbook, a playbook, a detection rule, a control, or the IRP. Findings that are not owned, dated, and tracked are observations, and a program that produces them without closing them has documented its defects rather than removed them.

**NIST Control Mapping:**

- **IR-4 (partial):** claimed at the base as an eighth slice, scoped to the control's third clause alone. That clause covers the incorporation of lessons learned from ongoing incident handling activities into response procedures, training, and testing, together with the implementation of the resulting changes. No other outcome in the framework claims that clause, and the claim is partial only in the sense that the remainder of IR-4 sits with the seven slices around it.
- **Declined:** IR-3(3) is not reopened here. The boundary against Incident Preparation's Incident Response Plan Testing and Exercises is one that outcome's Exercise Findings and Plan Update Tracking activity and the preceding capability's Incident Response Metrics Dashboard both already state from their own side. The exercise-derived loop runs under IR-3(3) and this one runs over real incidents, and the difference between them is whether the program found the defect or an adversary did. The two loops feed the same IRP without merging, since collapsing them would hide the measure that matters most, namely how often the program learns something only because it was attacked. CA-5 is deliberately not claimed either. The plan of action and milestones is the vehicle for assessment findings and is held partial by the Device and Infrastructure domain's STIG Risk Tracking, while a lessons-learned finding is an improvement the program elected rather than a control deficiency an assessment recorded. A finding that does turn out to be a control deficiency is entered there rather than tracked in two places.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the review convenes and its findings are driven to closure over any incident the program's criteria capture, wherever the affected systems sit, because the loop is a program practice rather than an environment-specific mechanism.

**Affected Components:**

- **Security Information and Event Management (SIEM) Platform:** the detection and orchestration rule sets this domain already fields, which are among the surfaces a finding is closed against.
- **Self-Hosted Third-Party Application (COTS):** the work-tracking system the improvement items are driven to closure on. A finding whose remedy is an architectural or control change is implemented by the outcome that owns that control and counted against that outcome's components, which is why no compute, network, or endpoint category is cited here.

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

**Supplemental Guidance:** This activity carries the incorporation half of the outcome's IR-4 (partial) mapping. Two parameters decide whether the process runs at all. First, the severity threshold that triggers a review is set low enough that the program learns from more than its catastrophes. Second, the review convenes within a set interval, since recollection degrades quickly and a review held two months later reconstructs the incident rather than examining it.

The blameless format is a mechanism rather than a courtesy, because the finding with the most value is the step a responder skipped because the runbook was wrong, and a review that assigns fault will never hear it.

Include the performer engineers who own the affected system alongside the response team, since the architectural findings are theirs to act on. The severity tiers it keys to are the preceding capability's Severity Scoring Model Definition and are not redefined here.

#### RS-3.7.2: Improvement Implementation Tracking

**Description:** Record every lessons-learned finding as an owned, dated item against the specific runbook, playbook, detection rule, control, or IRP section it changes, drive it to closure on the program's normal work-tracking path, and report closure rate and item age alongside the response measures the preceding capability publishes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the implement-the-resulting-changes half of the outcome's IR-4 (partial) mapping. That is the half the control names explicitly and the half programs most often leave undone.

Route the items onto the same backlog the engineering organization already works rather than onto a security-only list, since a tracker only the security organization reads is a tracker only the security organization closes.

Reporting closure rate and age next to response performance lets a program see two numbers together, namely a good mean time to respond and a year of open lessons-learned items. It is not tagged Visualize despite that reporting, because the measures are contributed to the preceding capability's Incident Response Metrics Dashboard rather than forming a new view of their own.

## RS-4: Incident Response Planning

Incident Response Planning is where the determinations the domain's other three capabilities reached stop being local to the outcome that produced them and become one document a responder can read. Preparation settled who leads and who must be told, detection and analysis settled how an incident is scoped, rated, and escalated, and containment settled what may be done to an affected asset and on whose approval. However, none of those decisions survives contact with a live incident if the only record of it is the outcome that made it. The capability holds a single outcome, the incident response plan (IRP), and it spans authoring that document, approving and issuing it, and running the revision cycle that keeps it accurate as the capabilities feeding it change.

### RS-4.1: Incident Response Plan (IRP)

**Description:** The incident response plan (IRP) is the Response domain's governing plan-type deliverable, and it consolidates everything the domain decided in advance so that nobody has to rediscover it under time pressure, namely the response team's roles and decision authorities, what counts as a reportable incident and the deadline attached to each reporting obligation, the criticality and severity models that drive escalation, the evidence-handling and retention terms, the containment actions permitted on safety-critical assets and the fallback when no approval arrives, the spillage notification paths, and the measures by which the capability is judged. Author it as the platform-independent policy layer the domain's platform-specific runbooks execute under, approve and distribute it to the personnel and organizational elements it names, and revise it as the determinations feeding it change. It consolidates rather than originates, with each contributing outcome naming the deferral from its own side, and it stops where the Recovery domain's contingency plan (CP), a separate deliverable, begins, since the IRP governs response to an adversary while the CP governs restoration of the mission, a division the exercise outcome rehearses across plan owners. It is the artifact an assessor reads to understand how this program responds, and the reference every outcome recording a determination "in the IRP" resolves to.

**NIST Control Mapping:**

- **IR-1 (partial):** this outcome operationalizes the incident-response-specific procedures slice, on the same reasoning the Data domain's Key Management Plan (KMP) records for SC-1 and the Identity domain's Account Management Plan (AMP) records for AC-1. The family-level policy hierarchy sits with the Manage pillar's Security Policy Framework. IR-1 has no enhancements in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.
- **IR-8 (full):** claimed full rather than partial, the exception among the framework's plan-type outcomes. The KMP and the AMP each operationalize one slice of a policy control written far more broadly than the plan itself. IR-8's own subject, by contrast, is the incident response plan, and the three activities below cover it end to end. Authoring produces the plan and the elements IR-8a enumerates, namely the roadmap, structure, organizational fit, reportable-incident definitions, metrics, resourcing, and information sharing. Review and approval satisfy IR-8a.9 and the distribution obligation in IR-8b, and periodic review and revision satisfy IR-8c. IR-8d's protection of the plan from unauthorized disclosure and modification is met by holding it under the marking, version control, and access restriction the program applies to its other authorization artifacts. Those IR-8a elements are drawn from determinations the domain's other capabilities reached rather than made here. Organize Team Structure and Response Capability Resourcing and Management Support supply the structure, organizational fit, and resourcing elements. Business Impact Classifications and Severity Scoring Model Definition supply the severity model, Regulatory/AO Incident Reporting Workflow and Timelines supplies the reportable-incident definitions, and Compliance and Legal Requirements is among the rest.
- **Declined:** IR-8 has one enhancement in Rev 5, IR-8(1), scoped to breaches involving personally identifiable information. It is not cited because that is not what these activities produce, and where the program does process such information the enhancement is a tailoring decision for the AO rather than an assumed element of this plan. This outcome does not claim the IR-7 base either, although Security Contact Information's guidance left it available here, since Cyber Defense Service Provider Alignment holds it in full. The control asks for a support resource offering advice and assistance to users of the system, which a plan document describes rather than fields.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the IRP is a governing document authored, approved, and periodically revised for the program as a whole, so it is produced wherever the program's estate operates.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the plan carries content that exists only for the control-system estate and the isolated enclaves. It holds the containment actions permitted on safety-critical assets from OT/Safety-Critical Asset Containment-Action Risk Classification and the fallback when no approving authority answers inside the window from Human Approval Workflow Routing to OT/Plant Operations Personnel. It also holds the roles and out-of-band paths from Spillage Reporting and Authority Notification.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** the plan is the platform-independent policy layer, so the team structure, criticality and severity models, evidence and retention terms, and reporting deadlines it consolidates govern response on any asset class the program fields rather than on a single one.
- **OT/ICS Device:** the containment rules and the operations-approval path the plan carries for safety-critical assets exist for this class alone. They sit beside the IR-6 reporting workflow so no responder is left to infer which applies.
- **AI/ML System:** the AI-specific incident types and the severity mapping applied to them, the model owner role, and the AI/ML Governance Review Board escalation destination are consolidated here alongside the rest.

**Security Impact:** Moderate

#### RS-4.1.1: IRP Development and Authoring

**Description:** Author the incident response plan, consolidating the team structure and authorities, handling and reporting procedures, reportable-incident definitions, criticality and severity models, evidence and retention terms, OT containment rules, and response measures produced across the domain's other three capabilities into a single governing document, and mark and store it at the classification and access restriction its content requires.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the plan-development clause of the outcome's IR-8 (full) mapping together with its protection clause, IR-8d. That is why the Description states marking, storage, and access restriction rather than assuming them. A document naming the program's response team, its escalation thresholds, and the containment actions it will and will not take is useful to an adversary who obtains it.

It is authored once the determinations it consolidates exist, and it depends on them rather than making them itself. The elements IR-8a enumerates are drawn from Organize Team Structure, Business Impact Classifications, Severity Scoring Model Definition, and Regulatory/AO Incident Reporting Workflow and Timelines, among others. Its One-Time issuance is thereafter kept current by IRP Periodic Review and Revision.

#### RS-4.1.2: IRP Review and Approval

**Description:** Route the drafted IRP through stakeholder review, secure formal approval from the accountable authority, and distribute the approved plan to the response personnel and organizational elements it names.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries IR-8a.9 and IR-8b of the outcome's mapping. Distribution is named beside approval because it is the half more often left undone, since an approved plan filed where only its author can reach it has satisfied the review requirement and none of the operational purpose behind it.

Approval fixes both the roles who approve the plan and the frequency at which they must do so again. That frequency is the cadence IRP Periodic Review and Revision then runs on, rather than a separate schedule chosen there.

#### RS-4.1.3: IRP Periodic Review and Revision

**Description:** Review the IRP on the cadence its approval fixed and revise it to reflect changes in the response team, the program's reporting obligations, the criticality and severity models, the systems it covers, or problems encountered during an incident, an exercise, or the plan's own execution.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries IR-8c of the outcome's mapping and supersedes the One-Time issuance produced by IRP Development and Authoring.

The annual cadence is a floor rather than the operative trigger, because this plan is unusual in having two standing sources of change aimed at it. Exercise Findings and Plan Update Tracking and Improvement Implementation Tracking both raise items against named plan sections. A cycle that waits for the annual review to absorb them leaves the plan wrong for up to a year, on precisely the points an exercise or a real incident just proved wrong.

A change to the response team's membership or to a reporting deadline is the other trigger worth stating, since both are consulted mid-incident by a person reading the plan rather than by a system that could be reconfigured after the fact.

