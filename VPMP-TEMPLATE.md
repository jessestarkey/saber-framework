# Vulnerability and Patch Management Plan (VPMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Vulnerability and Patch Management Plan per the SABER framework (`saber-framework` repo, `DI-7.1`) — the Device and Infrastructure domain's second governing plan-type deliverable, standing alongside the CMP rather than folded into it. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** Eight activities across three domains route into the VPMP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **6 thematic sections** instead of three domain-coded capability headings. Unlike the CMP and AMP, none of the eight items are reference data — every one is genuine policy, criteria, or procedure, so there's no appendix here. The one real consolidation: `DI-4.8.1`, `AP-5.12.2`, and `AI-4.6.2` are the same policy shape — a remediation timeframe set by severity — applied to three different asset classes (general infrastructure, fielded application dependencies, AI/ML training dependencies), so they're written as one section instead of three scattered ones. Every section still names the SABER activity IDs it traces to.
>
> **What this document is, and is not:**
> - **Not the Security Policy Framework (`GV-1.1`).** A disjoint-by-layer pair, not duplicates: `GV-1.1` issues the family-level `RA-1` and `SI-1` *policy*; this plan operationalizes their *procedures* — the actual remediation timeframes, prioritization criteria, staged-rollout and rollback rules, vendor-validation and maintenance-window coordination, exception workflow, and directive-compliance tracking. Don't restate the Security Policy Framework's policy statement here, and don't expect this plan to stand alone without it — it's the procedures half of a pairing that needs both halves to satisfy `RA-1` and `SI-1` in full.
> - **Not the CMP.** The two stand side by side as Device and Infrastructure's pair of governing plans rather than one folded into the other, because they're read by different audiences on different cadences: the CMP is the standing configuration baseline an engineer builds and audits against, while this plan is the remediation clock an assessor and operations team measure open findings against. Provisioning criteria, change-control workflows, and endpoint-protection thresholds belong to the CMP, not here.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the remediation SLA is, how a discovered vulnerability is prioritized, what the rollout rings and rollback triggers are — not the specific scanning, patching, or ticketing tool that enforces it. Stay as tool-agnostic here as the AMP and CMP are; tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Device and Infrastructure domain outcome narratives are written at a higher level and point here for remediation-program specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
> - **No dedicated compliance-verification section, unlike the AMP.** `DI-7`'s own text is explicit about why: "No separate compliance-verification outcome is needed here either, since Patch Compliance Tracking and Reporting already measures live remediation status against what the plan documents." Don't add a Compliance Verification Cross-Reference section here on the AMP's pattern — reference `DI-4.8.6: Patch Compliance Tracking and Reporting` where relevant instead of building a parallel structure the framework deliberately didn't.
>
> **This document's own NIST Control Mapping:** `RA-1 (partial)` (`DI-7.1`) — the plan's prioritization criteria and risk-acceptance workflow are the risk-assessment slice of the policy-and-procedures requirement, cited at the base-control level since `RA-1` has no enhancements defined in SP 800-53 Rev 5. `SI-1 (partial)` — the plan's remediation timeframes and flaw-correction procedures are the system-and-information-integrity slice of the same policy-and-procedures requirement, split from `RA-1` by subject rather than by activity; `SI-1` likewise has no enhancements, making the base control the most specific citation available. Both are paired disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same two controls, the same split the AMP/`AC-1`, `CMP`/`CM-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and the Media Protection Policy/`MP-1` each hold with their own family.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| VPMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Device and Infrastructure domain ISSE, with vulnerability scanning, patch management, OT/ICS, application security, and AI/ML engineering leads]` |
| Approved By | `[the accountable authority per DI-7.1.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Device and Infrastructure, Application, and Artificial Intelligence domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`DI-7.1.1`) kept current by VPMP Periodic Review and Revision (`DI-7.1.3`) thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this VPMP consolidates the remediation service levels, risk-based prioritization criteria, staged-rollout and rollback rules, OT/ICS vendor-validation and maintenance-window coordination, exception and risk-acceptance workflow, and security-directive intake and compliance-tracking procedure produced by Device and Infrastructure's Vulnerability and Patch Management outcome, the fielded-application dependency-patch timeframe policy produced by Application's Fielded Dependency Vulnerability Monitoring outcome, and the AI/ML dependency-patch timeframe policy produced by Artificial Intelligence's AI Dependency Vulnerability Scanning outcome, into a single governing document for [program name], giving the scanning, patching, and compliance-tracking activities that operate against those determinations one authoritative source to be measured against.]`

---

## 1. Remediation Timeframes by Asset Class

*Traces to `DI-4.8.1`, `AP-5.12.2`, `AI-4.6.2`.*

`[Define the program's remediation timeframe policy as one severity-tiered clock applied across three different places it has to run: for general IT and infrastructure findings, the maximum time allowed to remediate a flaw at each severity tier measured from the moment it's discovered; for fielded application dependencies, the maximum time a newly-disclosed vulnerable dependency version may remain in a shipped application, set by the same severity tiers; and for AI/ML training dependencies, the maximum time a known-vulnerable ML framework or library version may stay pinned in a training environment, again scaled by severity. State the actual time values for each severity tier in each of the three contexts.]`

---

## 2. Risk-Based Prioritization

*Traces to `DI-4.8.2`.*

`[State the criteria used to rank discovered vulnerabilities for remediation order: CVSS base scores adjusted by temporal and environmental metrics to reflect actual severity, CISA KEV catalog membership and EPSS scores to reflect real-world exploitability, the affected asset's mission-impact criticality tag to reflect criticality, and network reachability to reflect exposure. Describe how these four factors combine into the final priority ranking used to sequence remediation work.]`

---

## 3. Patch Testing, Staged Rollout, and Rollback

*Traces to `DI-4.8.3`.*

`[Describe the pilot or canary population a patch is released to first, the sequence of rollout rings it advances through as it proves stable there, the backout procedure used if a problem surfaces at any ring, and the prior known-good image or configuration version each ring can be restored to.]`

---

## 4. OT/ICS Vendor-Validated Remediation

*Traces to `DI-4.8.5`.*

`[State the requirement that any firmware or software update to an OT/ICS device be applied only after the ICS product vendor has validated that update for the specific device model and configuration in use, describe how the update is coordinated into a scheduled maintenance window, and state the re-validation of device and process operation required before that window is closed out.]`

---

## 5. Exception and Risk Acceptance

*Traces to `DI-4.8.7`.*

`[Describe the workflow used to formally accept the risk of a vulnerability or missing patch that can't be remediated within the standard SLA: the justification required, the compensating controls put in place in the meantime, the authority that must approve the acceptance, and the review date set for revisiting it.]`

---

## 6. Security Directive Intake and Compliance Tracking

*Traces to `DI-4.8.8`.*

`[Describe the channel that receives IAVM alerts and security directives issued to the program — IAVA, IAVB, and IAVT notices along with equivalent tasking orders — how it determines which assets each one applies to, and how remediation is tracked against the compliance date the directive itself mandates rather than against the program's own standard remediation SLA.]`

---

## Approval

> Per VPMP Review and Approval (`DI-7.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across vulnerability scanning, patch management, OT/ICS, application security, and AI/ML engineering whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per VPMP Periodic Review and Revision (`DI-7.1.3`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the program's threat environment
- A change to the program's risk tolerance
- A change to scanning and patching tooling
- A change to a governing requirement
- A severity tier whose SLA is routinely risk-accepted rather than met — evidence the timeframe was set against an operational reality the program does not have, corrected here rather than absorbed case by case through Exception and Risk Acceptance Workflow
