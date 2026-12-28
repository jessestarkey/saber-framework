# Incident Response Plan (IRP) — Template

> **How to use this template.** This template is a fill-in scaffold for a program's Incident Response Plan under the SABER (`RS-4.1`, in [09-saber-response.md](../framework/09-saber-response.md)), which is the Response focus area's governing plan-type deliverable. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 20 activities route into the IRP, which is the right unit for tracing NIST control coverage but the wrong unit for a document a person reads. Instead, this template groups them into **8 thematic sections** by subject rather than by the SABER capability that produced them. Eighteen of the twenty come from the Response focus area itself. The other two, the anomaly-to-incident promotion criteria and the alert triage and disposition procedure, come from the Detection focus area, which has no governing plan of its own and hands confirmed findings to Response "under the IRP." Unlike the other plan templates, this one's appendix holds no reference data a system consults. Instead, it points to **3 platform- and asset-specific runbooks**, which are real procedure documents versioned alongside the IRP rather than restated inside it. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **The runbooks it governs.** The Cloud Platform-Native, AI/ML, and Pre-Approved Manual Containment runbooks in the appendix below are separate documents. This plan sits above them as "the platform-independent policy layer the focus area's platform-specific runbooks execute under." Write the policy determinations here, and keep the step-by-step provider console actions, model-specific containment steps, and manual isolation procedures in their own runbook documents. Version each runbook against the IRP version it executes under.
> - **The Contingency Plan (CP).** The two divide by subject, not by phase. This plan governs the program's response to an adversary, such as team structure, classification, containment, and reporting. The CP (Recovery focus area) governs restoration of the mission afterward, such as essential functions, RTOs/RPOs, and backup and alternate-site arrangements. An incident response exercise rehearses the handoff between the two rather than merging them.
> - **The Security Implementation Plan.** It selects the SOAR, ticketing, or EDR product that enforces this plan, and it is the record of that selection. This plan states each determination, such as who has authority to isolate a system, what the severity tiers are, and which containment actions require an operations approval, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Response focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `IR-1 (partial)`, `IR-8 (full)`, `IR-8(1) (full)` (`RS-4.1`). The claim on IR-8 is full rather than partial, which makes it the exception among the framework's plan-type outcomes. The AMP, KMP, DMP, VPMP, ASP, and AISP each operationalize one slice of a policy control written far more broadly than the plan itself, whereas IR-8's own subject is the incident response plan. The IRP is one of only three plan-type documents in the framework grounded this way, alongside the CMP (`CM-9`, full) and the CP (`CP-2`, full). Each of the three stays a separate document for that reason rather than through a folding choice the SABER made on its own.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| IRP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Response focus area ISSE / PMO ISSE, with the incident response team lead, the PSO for spillage-related content, and program counsel]` |
| Approved By | `[the accountable authority per RS-4.1.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Response focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though the triggers that actually drive revision are event-driven, as Periodic Review and Revision below describes. This is a One-Time issuance (`RS-4.1.1`) that Periodic Review and Revision (`RS-4.1.3`) keeps current thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph. This IRP consolidates what the Response focus area produces into a single governing document for [program name]. It covers the response team's structure, authorities, and resourcing, the AI incident escalation path, and the business impact and severity models. It also covers the AI-specific incident taxonomy, the anomaly-to-incident triage criteria handed over from Detection, and the regulatory and stakeholder reporting and external-communication procedures. Additionally, it covers the evidence retention and legal-hold terms, the automated- and OT/safety-critical-asset containment authorities, the classified data spillage notification procedure, and the response metrics and lessons-learned review framework. As a result, every outcome across the program that records a determination "in the IRP" has one referenceable source.]`

---

## 1. Team Structure, Authorities, and Resourcing

*Traces to `RS-1.2.1`, `RS-1.2.3`, `RS-1.2.4`.*

`[This section names the response team's roles and the authority each holds to direct containment, notification, or system shutdown. It also names the on-call coverage that keeps every role reachable outside business hours, along with the escalation path between roles. It names the model owner as the accountable role for any model implicated in an incident. It extends the escalation path so an AI-specific incident routes to the AI/ML Governance Review Board at the severity threshold the program's severity model sets. It also records any external reporting triggers an AI incident carries beyond the program's standing regulatory obligations. Additionally, it states the staffing level, on-call capacity, and tooling and platform budget the response capability needs to sustain that coverage and the training cadence. Finally, it records management's endorsement of that resourcing as a standing commitment rather than a one-time budget line.]`

---

## 2. Incident Classification, Severity, and Escalation Triggers

*Traces to `RS-2.4.1`, `RS-2.5.1`, `RS-2.5.2`, `DE-1.7.3`, `DE-3.1.7`.*

`[This section rates every system, service, and data store against a tiered criticality scheme, with an owner accountable for each rating. Each tier states the mission consequence and response commitment it carries. The section defines severity as a function of assessed impact, asset criticality, and confidence that a detection is a true positive, and fixes the tier boundaries that function produces. It names who may override a computed severity and requires the reason to be recorded. It enumerates the AI-specific incident types the program's fielded models can produce and maps each one to the severity tiers. These types include adversarial or jailbroken output, data poisoning, prompt injection exploitation, model theft, inference manipulation, PII leakage through model output, adversarial concept drift, agentic scope violation, approval-gate bypass, and unauthorized tool-call chaining. It also defines the triage workflow that turns a network or OT anomaly into an incident. Specifically, it names the network and control engineers who adjudicate the anomaly, the evidence collected at triage, and the criteria that promote the anomaly to an incident. For every other alert, it names the queue owner and coverage hours, the time allowed to triage at each severity, the disposition codes an analyst closes an alert with, and the criteria that promote an alert to an incident record.]`

---

## 3. Reporting, Notification, and External Communications

*Traces to `RS-1.6.1`, `RS-1.6.2`, `RS-1.6.4`, `RS-4.1.1`.*

`[This section lists every reporting obligation the program carries to its AO, its government reporting authorities, and its contracting customer. For each obligation, it gives the triggering criteria and the deadline measured from discovery, and records the workflow, approving authority, and report template that satisfies it. It states who notifies affected mission partners, product and service providers, and supply-chain organizations, and what may be disclosed to each and at what classification. It also names who is authorized to speak for the program. For a breach of personally identifiable information, it states how the program decides whether affected individuals must be notified, how it assesses the harm, and which privacy requirements apply. Finally, it defines how the response team exchanges incident-specific technical context with a designated cyber defense service provider, an ISAC, or another external correlation partner while an incident is active. That context includes indicators, scope, and technique observations, and the section sets the criteria, classification handling rules, and channel for the exchange.]`

---

## 4. Evidence Handling and Legal/Compliance Requirements

*Traces to `RS-2.3.4`.*

`[This section states how long each class of evidence must be retained, as determined with program counsel, the PSO, and the AO. It also states what triggers a legal hold on that evidence and who is authorized to release one, along with what the chain-of-custody record must capture for each item collected.]`

---

## 5. Containment Authorities

*Traces to `RS-3.1.3`, `RS-3.3.1`, `RS-3.3.2`.*

`[This section classifies every automated response action the team can take by the disruption it can cause, and states which low-impact actions may execute unattended. It routes the rest to a named approver with the incident context and a decision deadline, and records the outcome before the action runs. For safety-critical and process-control assets, it separately rates every available containment action by the physical and mission consequence of taking it against each asset class. That rating states which actions may run unattended, which require an operations approval, and which are prohibited outright. Every action the rating marks as requiring approval routes to the control room or operations authority on shift, carrying the incident context and the specific action requested. The action is held until that authority responds or the fallback applies, and the section records what happens when no authority answers within the window.]`

---

## 6. Classified Data Spillage Notification

*Traces to `RS-3.5.4`.*

`[This section states how a spill is reported to the PSO, the ISSM, the AO, and the original classification authority within the deadline each imposes, using a communication path that does not traverse the contaminated systems. It names the roles accountable for spill response and the notification path each one uses. It is written as a workflow distinct from ordinary incident reporting, since it runs on the deadlines security policy sets rather than the AO's incident-reporting expectations. It is also recorded alongside that workflow, so a responder is never left to guess which one applies.]`

---

## 7. Response Performance Metrics and Continuous Improvement

*Traces to `RS-2.5.4`, `RS-3.7.1`.*

`[This section states which metrics the program tracks and what each one measures. These are mean time to detect, mean time to respond, open incidents by severity and by age, and adherence to the acknowledgment and reporting commitments each severity tier carries. It also defines the review that follows an incident, including which severity tiers trigger one, how soon it convenes, who attends, and the blameless format it runs in. Every review must produce findings against the detection capability, the procedure, and the architecture rather than against the responders.]`

---

## 8. Cyber Defense Service Provider Coordination

*Traces to `RS-1.7.1`.*

`[Name the program's designated cyber defense service provider and the written service agreement in force with it. State how monitoring, analysis, incident handling, and reporting are divided between the provider and the program's own response team, so that neither assumes the other holds a function nobody holds. State the reporting path for incidents in each direction. Under Provider Incident Reporting and Directive Handling (`RS-1.7.3`), also state how a directive issued by the provider is received, acted on, and closed.]`

---

## Appendix: Referenced Companion Documents

> The three items below are not reference data. Each is a real procedure document and already a deliverable in its own right, and this plan sits above them as their platform-independent policy layer rather than restating them. List them here by reference, and keep each one versioned against the IRP version it executes under.

**Cloud Platform-Native Incident Response Runbooks** *(`RS-1.1.1`)*: `[a runbook for each incident type the program's cloud platforms actually produce, naming the provider console and API actions that triage, contain, collect evidence from, eradicate on, and restore the affected resource]`

**AI/ML Incident Runbooks** *(`RS-1.1.3`)*: `[a runbook for each AI-specific failure mode the program's fielded models can produce, naming the detection source that raises it and the model-specific action it triggers, such as kill-switch invocation, version rollback, serving-traffic quarantine, or credential/API-key revocation]`

**Pre-Approved Manual Containment Runbook** *(`RS-3.3.3`)*: `[the manual isolation procedure operations has already agreed to for each asset type in a process segment, giving the step sequence, the safe process state each step requires, and the fallback-to-manual-control mode the segment runs in while the isolation holds]`

---

## Approval

> Per IRP Review and Approval (`RS-4.1.2`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[response personnel and organizational elements the plan names, and stakeholders across the focus area's contributing capabilities]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per IRP Periodic Review and Revision (`RS-4.1.3`).

**Review Cadence:** Annual, as a floor, with an event-driven trigger on any change to the response team, the criticality or severity models, or the systems the plan covers.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the response team, its roles, or its resourcing
- A change to the program's reporting obligations
- A change to the criticality or severity models
- A change to the systems the plan covers
- A problem encountered during an incident, an exercise, or the plan's own execution
- A product substitution recorded in the Security Implementation Plan, for any product this document names
