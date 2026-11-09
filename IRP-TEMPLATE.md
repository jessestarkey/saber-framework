# Incident Response Plan (IRP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Incident Response Plan per the SABER framework (`saber-framework` repo, `RS-4.1`) — the Response domain's governing plan-type deliverable. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 18 activities route into the IRP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **8 thematic sections** by subject instead of by which SABER capability produced them. Seventeen of the eighteen come from the Response domain itself; the eighteenth, the anomaly-to-incident promotion criteria, comes from the Detection domain, which has no governing plan of its own and hands confirmed findings to Response "under the IRP." Unlike the other plan templates, this one's appendix doesn't hold reference data a system consults — it points to **3 platform- and asset-specific runbooks**, real procedure documents versioned alongside the IRP rather than restated inside it. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **What this document is, and is not:**
> - **Not the runbooks it governs.** The Cloud Platform-Native, AI/ML, and Pre-Approved Manual Containment runbooks in the appendix below are separate documents this plan sits above as "the platform-independent policy layer the domain's platform-specific runbooks execute under" — write the policy determinations here, keep the step-by-step provider console actions, model-specific containment steps, and manual isolation procedures in their own runbook documents, and version each against the IRP version it executes under.
> - **Not the Contingency Plan (CP).** The two divide by subject, not by phase: this plan governs the program's response to an adversary — team structure, classification, containment, reporting; the CP (Recovery domain) governs restoration of the mission afterward — essential functions, RTOs/RPOs, backup and alternate-site arrangements. An incident response exercise rehearses the handoff between the two rather than merging them.
> - **Not the Security Implementation Plan.** This plan states the determination itself — who has authority to isolate a system, what the severity tiers are, which containment actions require an operations approval — not the specific SOAR, ticketing, or EDR product that enforces it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Response domain outcome narratives point here for specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.9.1`).
>
> **This document's own NIST Control Mapping:** `IR-1 (partial)`, `IR-8 (full)` (`RS-4.1`) — claimed full rather than partial on IR-8, the exception among the framework's plan-type outcomes: the AMP, KMP, DMP, VPMP, ASP, and AISP each operationalize one slice of a policy control written far more broadly than the plan itself, while IR-8's own subject is the incident response plan. The IRP is one of only three plan-type documents in the framework grounded this way, alongside the CMP (`CM-9`, full) and the CP (`CP-2`, heavily cited) — each of the three stays a separate document for that reason, not a folding choice SABER made on its own.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| IRP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Response domain ISSE / PMO ISSE, with the incident response team lead, the PSO for spillage-related content, and program counsel]` |
| Approved By | `[the accountable authority per RS-4.1.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Response domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`RS-4.1.1`) kept current by Periodic Review and Revision (`RS-4.1.3`) thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this IRP consolidates the response team's structure, authorities, and resourcing, the AI incident escalation path, the business impact and severity models, the AI-specific incident taxonomy, the anomaly-to-incident triage criteria handed over from Detection, the regulatory/stakeholder reporting and external-communication procedures, the evidence retention and legal-hold terms, the automated- and OT/safety-critical-asset containment authorities, the classified data spillage notification procedure, and the response metrics and lessons-learned review framework produced across the Response domain into a single governing document for [program name], giving every outcome across the program that records a determination "in the IRP" one referenceable source.]`

---

## 1. Team Structure, Authorities, and Resourcing

*Traces to `RS-1.2.1`, `RS-1.2.3`, `RS-1.2.4`.*

`[This section names the response team's roles and the authority each holds to direct containment, notification, or system shutdown, along with the on-call coverage that keeps every role reachable outside business hours and the escalation path between them. It names the model owner as the accountable role for any model implicated in an incident, extends the escalation path so an AI-specific incident routes to the AI/ML Governance Review Board at the severity threshold the program's severity model sets, and records any external reporting triggers an AI incident carries beyond the program's standing regulatory obligations. It also states the staffing level, on-call capacity, and tooling and platform budget the response capability needs to sustain that coverage and the training cadence, and records management's endorsement of that resourcing as a standing commitment rather than a one-time budget line.]`

---

## 2. Incident Classification, Severity, and Escalation Triggers

*Traces to `RS-2.4.1`, `RS-2.5.1`, `RS-2.5.2`, `DE-1.7.3`.*

`[This section rates every system, service, and data store against a tiered criticality scheme that states the mission consequence and response commitment each tier carries, with an owner accountable for each rating. It defines severity as a function of assessed impact, asset criticality, and confidence that a detection is a true positive, fixes the tier boundaries that function produces, and names who may override a computed severity and requires the reason to be recorded. It enumerates the AI-specific incident types the program's fielded models can produce, such as adversarial or jailbroken output, data poisoning, prompt injection exploitation, model theft, inference manipulation, PII leakage through model output, adversarial concept drift, agentic scope violation, approval-gate bypass, and unauthorized tool-call chaining, and maps each to the severity tiers. It also defines the triage workflow that turns a network or OT anomaly into an incident: the network and control engineers who adjudicate it, the evidence collected at triage, and the criteria that promote the anomaly to an incident.]`

---

## 3. Reporting, Notification, and External Communications

*Traces to `RS-1.6.1`, `RS-1.6.2`, `RS-1.6.4`.*

`[This section lists every reporting obligation the program carries to its AO, its government reporting authorities, and its contracting customer, with the triggering criteria and deadline measured from discovery for each, and records the workflow, approving authority, and report template that satisfies it. It states who notifies affected mission partners, product and service providers, and supply-chain organizations, what may be disclosed to each and at what classification, and who is authorized to speak for the program. It also defines the criteria, classification handling rules, and channel by which the response team exchanges incident-specific technical context, such as indicators, scope, and technique observations, with a designated cyber defense service provider, an ISAC, or another external correlation partner while an incident is active.]`

---

## 4. Evidence Handling and Legal/Compliance Requirements

*Traces to `RS-2.3.4`.*

`[This section states, as determined with program counsel, the PSO, and the AO, how long each class of evidence must be retained, what triggers a legal hold on that evidence and who is authorized to release one, and what the chain-of-custody record must capture for each item collected.]`

---

## 5. Containment Authorities

*Traces to `RS-3.1.3`, `RS-3.3.1`, `RS-3.3.2`.*

`[This section classifies every automated response action the team can take by the disruption it can cause, states which low-impact actions may execute unattended, and routes the rest to a named approver along with the incident context, a decision deadline, and a recorded outcome before the action runs. For safety-critical and process-control assets, it separately rates every available containment action by the physical and mission consequence of taking it against each asset class, stating which actions may run unattended, which require an operations approval, and which are prohibited outright. It then routes every action the rating marks as requiring approval to the control room or operations authority on shift, carrying the incident context and the specific action requested, holds the action until that authority responds or the fallback applies, and records what happens when no authority answers within the window.]`

---

## 6. Classified Data Spillage Notification

*Traces to `RS-3.5.4`.*

`[This section states how a spill is reported to the PSO, the ISSM, the AO, and the original classification authority within the deadline each imposes, using a communication path that does not traverse the contaminated systems. It names the roles accountable for spill response and the notification path each one uses. It is written as a distinct workflow from ordinary incident reporting, running on the deadlines security policy sets rather than the AO's incident-reporting expectations, and is recorded alongside that workflow so a responder is never left to guess which one applies.]`

---

## 7. Response Performance Metrics and Continuous Improvement

*Traces to `RS-2.5.4`, `RS-3.7.1`.*

`[This section states which metrics the program tracks and what each one measures: mean time to detect, mean time to respond, open incidents by severity and by age, and adherence to the acknowledgment and reporting commitments each severity tier carries. It also defines the review that follows an incident: which severity tiers trigger one, how soon it convenes, who attends, and the blameless format it runs in, and requires every review to produce findings against the detection capability, the procedure, and the architecture rather than against the responders.]`

---

## 8. Cyber Defense Service Provider Coordination

*Traces to `RS-1.7.1`.*

`[Name the program's designated cyber defense service provider and the written service agreement in force with it. State how monitoring, analysis, incident handling, and reporting are divided between the provider and the program's own response team, so that neither assumes the other holds a function nobody holds. State the reporting path for incidents in each direction and how a directive issued by the provider is received, acted on, and closed, under Provider Incident Reporting and Directive Handling (`RS-1.7.3`).]`

---

## Appendix: Referenced Companion Documents

> The three items below are not reference data — they're real procedure documents, each already a deliverable in its own right, that this plan sits above as its platform-independent policy layer rather than restates. List them here by reference and keep each versioned against the IRP version it executes under.

**Cloud Platform-Native Incident Response Runbooks** *(`RS-1.1.1`)* — `[a runbook for each incident type the program's cloud platforms actually produce, naming the provider console and API actions that triage, contain, collect evidence from, eradicate on, and restore the affected resource]`

**AI/ML Incident Runbooks** *(`RS-1.1.3`)* — `[a runbook for each AI-specific failure mode the program's fielded models can produce, naming the detection source that raises it and the model-specific action it triggers, such as kill-switch invocation, version rollback, serving-traffic quarantine, or credential/API-key revocation]`

**Pre-Approved Manual Containment Runbook** *(`RS-3.3.3`)* — `[the manual isolation procedure operations has already agreed to for each asset type in a process segment, giving the step sequence, the safe process state each step requires, and the fallback-to-manual-control mode the segment runs in while the isolation holds]`

---

## Approval

> Per IRP Review and Approval (`RS-4.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[response personnel and organizational elements the plan names, and stakeholders across the domain's contributing capabilities]`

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
