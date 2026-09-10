# Vulnerability and Patch Management Plan (VPMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Vulnerability and Patch Management Plan per the SABER framework (`saber-framework` repo, `DI-7.1`) — the Device and Infrastructure domain's second governing plan-type deliverable, standing alongside the CMP rather than folded into it. Most of it still draws from `DI-4.8: Vulnerability and Patch Management`, but two other domains each contribute their own dependency-patch determination the same way Network and Environment activities route into the CMP: the Artificial Intelligence domain's `AI-4.6.2: Dependency Update/Patch Policy Enforcement` (a known-vulnerable ML dependency pinned in a training environment), and the Application domain's `AP-5.12.2: Dependency Patch Timeframe Policy` (a newly-disclosed vulnerability in an already-fielded application's own open-source dependency — a genuine framework gap this outline's construction found and closed by writing a new outcome, `AP-5.12: Fielded Dependency Vulnerability Monitoring`, into `05-saber-application.md`). So this template spans three domains like the CMP spans two: three capability sections (`DI-4`, `AP-5`, `AI-4`), no domain-level heading between them (matching the CMP template's convention — the `DI-`/`AP-`/`AI-` code prefix already carries that information). These sections are exactly the VPMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`, carried over item for item. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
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
>
> **A note on citation granularity.** Like the AMP and the CMP, this document's reusable unit is the activity, cited at that granularity rather than its parent outcome's. Unlike the CMP, all eight items below trace to an activity whose own Description — not Supplemental Guidance — explicitly directs its determination "into the VPMP" by name. Three different corrections went into reaching that state, worth telling apart: `DI-4.8.8` didn't say so until a framework gap was found and fixed — `DI-7.1.1`'s own text named "security-directive intake and compliance-tracking procedure" as a contributor, but `DI-4.8.8` itself never routed to the VPMP by name until now. `AI-4.6.2` already said so in its own Description; it was simply missing from the first pass of this outline because that pass searched only the Device and Infrastructure domain file. `AP-5.12.2` didn't exist at all until a genuine coverage gap was found — no activity anywhere covered a newly-disclosed vulnerability in an already-fielded application's own open-source dependency, so a new outcome was written into the framework to close it. See the VPMP Document Outline's own note on all three corrections in `SABER-ARTIFACT-INVENTORY.md`.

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

**Note on section identity:** the three capability sections below (`DI-4`, `AP-5`, and `AI-4`) are the VPMP Document Outline's own capability branches (`SABER-ARTIFACT-INVENTORY.md`), carried over by capability code so each heading matches the outcome and activity headings nested beneath it. The outline itself nests these three under a Device and Infrastructure / Application / Artificial Intelligence domain split; this template omits that extra heading level the same way `CMP-TEMPLATE.md` does, and lets the `DI-`/`AP-`/`AI-` prefix carry the same information. The other sections in this template — Purpose and Scope above, and Approval and Periodic Review and Revision below — are this template's own front and back matter, not part of the outline, and carry no code for the same reason.

---

## `DI-4`: Configuration Policy Orchestration

> Six items, all under the one outcome they trace to.

### `DI-4.8`: Vulnerability and Patch Management

#### `DI-4.8.1`: Patch/Vulnerability Remediation SLA Policy

`[The program's remediation service-level policy — the maximum time allowed to remediate a flaw at each severity tier, measured from discovery — as the authoritative remediation-timeframe standard.]`

#### `DI-4.8.2`: Risk-Based Prioritization Criteria

`[The criteria for ranking discovered vulnerabilities for remediation: CVSS base scores adjusted by temporal and environmental metrics for severity, CISA Known Exploited Vulnerabilities catalog membership and EPSS scores for exploitability, the asset's mission-impact criticality tag for criticality, and its network reachability for exposure — so scan findings are prioritized against an organizational assessment of risk.]`

#### `DI-4.8.3`: Patch Testing, Staged Rollout, and Rollback

`[The pilot and canary population a patch is released to first, the rollout rings it advances through as it proves stable, the backout procedure, and the prior known-good image or configuration version each ring can be restored from.]`

#### `DI-4.8.5`: OT/ICS Vendor-Validated Patch Remediation

`[The requirement that firmware and software updates to OT and ICS devices be applied only after the ICS product vendor has validated the update for that specific device model and configuration, the coordination of the application into a scheduled maintenance window, and the re-validation of device and process operation required before the window closes.]`

#### `DI-4.8.7`: Exception and Risk Acceptance Workflow

`[The workflow for formally accepting the risk of a vulnerability or missing patch that cannot be remediated within the standard SLA — the justification, compensating controls, approval authority, and review date it captures.]`

#### `DI-4.8.8`: IAVM/Security Directive Intake and Compliance Tracking

`[The channel that receives Information Assurance Vulnerability Management alerts and security directives issued to the program (IAVA, IAVB, and IAVT notices and equivalent tasking orders), determines which of the program's assets each applies to, and tracks remediation against the compliance date each directive itself mandates rather than the program's own remediation SLA.]`

---

## `AP-5`: Operations and Continuous Monitoring

> One item.

### `AP-5.12`: Fielded Dependency Vulnerability Monitoring

#### `AP-5.12.2`: Dependency Patch Timeframe Policy

`[The maximum time, set by severity, a newly-disclosed vulnerable dependency version may remain in a fielded application before it is remediated — the clock measured against findings Continuous Dependency Vulnerability Rescanning (AP-5.12.1) surfaces.]`

---

## `AI-4`: Development and Continuous Integration

> One item.

### `AI-4.6`: AI Dependency Vulnerability Scanning

#### `AI-4.6.2`: Dependency Update/Patch Policy Enforcement

`[The maximum time, set by severity, a known-vulnerable ML framework or library version may remain pinned in a training environment — the clock enforced against the pins the program's reproducibility controls maintain.]`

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
