# Vulnerability and Patch Management Plan (VPMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Vulnerability and Patch Management Plan under the SABER (`DI-7.1`, in [03-saber-device-and-infrastructure.md](../framework/03-saber-device-and-infrastructure.md)). It is the Device and Infrastructure focus area's second governing plan-type deliverable, standing alongside the CMP rather than folded into it. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** Eight activities across three focus areas route into the VPMP. That is the right unit for tracing NIST control coverage, but the wrong unit for a document a person reads. Thus, this template groups them into **6 thematic sections** instead of three focus-area-coded capability headings. Unlike the CMP and AMP, none of the eight items are reference data, since every one is genuine policy, criteria, or procedure, so there's no appendix here. The one real consolidation involves `DI-4.8.1`, `AP-5.12.2`, and `AI-4.6.2`. They share one policy shape, namely a remediation timeframe set by remediation tier, applied to three asset classes, which are general infrastructure, fielded application dependencies, and AI/ML training dependencies. As a result, they're written as one section instead of three scattered ones. Every section still names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **The Security Policy Framework (`GV-1.1`).** The two form a disjoint-by-layer pair. `GV-1.1` issues the family-level `RA-1` and `SI-1` *policy*, while this plan operationalizes their *procedures*. These are the actual remediation timeframes, prioritization criteria, staged-rollout and rollback rules, vendor-validation and maintenance-window coordination, exception workflow, and directive-compliance tracking. Don't restate the Security Policy Framework's policy statement here. Also, don't expect this plan to stand alone, since it is the procedures half of a pairing that needs both halves to satisfy `RA-1` and `SI-1` in full.
> - **The CMP.** The two stand side by side as Device and Infrastructure's pair of governing plans rather than one folded into the other, because different audiences read them on different cadences. The CMP is the standing configuration baseline an engineer builds and audits against. This plan, on the other hand, is the remediation clock that an assessor and the operations team measure open findings against. Provisioning criteria, change-control workflows, and endpoint-protection thresholds belong to the CMP.
> - **The Security Implementation Plan.** It selects the scanning, patching, or ticketing tool that enforces this plan, and it is the record of that selection. This plan states each determination, such as what the remediation SLA is, how a discovered vulnerability is prioritized, and what the rollout rings and rollback triggers are, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Device and Infrastructure focus area outcome narratives point here for remediation-program specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
> - **Compliance verification.** As with the CMP, `DI-7`'s text explains that this plan needs no compliance-verification outcome of its own, since Patch Compliance Tracking and Reporting already measures live remediation status against what the plan documents. Therefore, don't add a Compliance Verification Cross-Reference section here on the AMP's pattern. Instead, reference `DI-4.8.6: Patch Compliance Tracking and Reporting` where relevant rather than building a parallel structure the framework deliberately left out.
>
> **This document's own NIST Control Mapping:** `RA-1 (partial)` (`DI-7.1`). The plan's prioritization criteria and risk-acceptance workflow are the risk-assessment slice of the policy-and-procedures requirement. The citation stays at the base-control level, since `RA-1` has no enhancements defined in SP 800-53 Rev 5. `SI-1 (partial)` covers the plan's remediation timeframes and flaw-correction procedures, which are the system-and-information-integrity slice of the same requirement, split from `RA-1` by subject rather than by activity. `SI-1` likewise has no enhancements, so the base control is the most specific citation available. Both pair disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same two controls. The AMP/`AC-1`, `CMP`/`CM-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and Media Protection Policy/`MP-1` pairs each hold the same split with their own family.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| VPMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Device and Infrastructure focus area ISSE, with vulnerability scanning, patch management, OT/ICS, application security, and AI/ML engineering leads]` |
| Approved By | `[the accountable authority per DI-7.1.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Device and Infrastructure, Application, and Artificial Intelligence focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, although the triggers that actually drive revision are event-driven, as Periodic Review and Revision below describes. This is a One-Time issuance (`DI-7.1.1`) that VPMP Periodic Review and Revision (`DI-7.1.3`) keeps current afterward, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this VPMP gives [program name] a single governing document, so the scanning, patching, and compliance-tracking activities that operate against its determinations have one authoritative source to be measured against. It consolidates three sets of determinations. First, Device and Infrastructure's Vulnerability and Patch Management outcome produces the remediation service levels, risk-based prioritization criteria, and staged-rollout and rollback rules. The same outcome also produces the OT/ICS vendor-validation and maintenance-window coordination, the exception and risk-acceptance workflow, and the security-directive intake and compliance-tracking procedure. Second, Application's Fielded Dependency Vulnerability Monitoring outcome produces the fielded-application dependency-patch timeframe policy. Third, Artificial Intelligence's AI Dependency Vulnerability Scanning outcome produces the AI/ML dependency-patch timeframe policy.]`

---

## 1. Remediation Timeframes by Asset Class

*Traces to `DI-4.8.1`, `AP-5.12.2`, `AI-4.6.2`.*

`[Define the program's remediation timeframe policy as one tiered clock applied in three different places, using the remediation tiers Section 2 assigns. For general IT and infrastructure findings, set the maximum time allowed to remediate a flaw in each tier, measured from discovery or the flaw's addition to the CISA KEV catalog, whichever comes first. For fielded application dependencies, set the maximum time a newly-disclosed vulnerable dependency version may remain in a shipped application, using the same tiers. For AI/ML training dependencies, set the maximum time a known-vulnerable ML framework or library version may stay pinned in a training environment, again by tier. State the actual time values for each tier in each of the three contexts.]`

`[State when a deadline is recomputed. Removing an asset's public exposure lengthens it, and a new KEV listing shortens it. Name the [selected scanning or ticketing product] that recomputes it.]`

`[For a known exploited flaw that gives total control of the asset, state the forensic triage required alongside the fix: what evidence is collected before patching, what is checked for signs of prior compromise, and who decides whether to escalate. Hand any sign of compromise to the IRP's investigation procedure (RS-2.2).]`

---

## 2. Risk-Based Prioritization

*Traces to `DI-4.8.2`.*

`[State the decision criteria that place each discovered vulnerability in a remediation tier. Four yes-or-no inputs drive the tier, following CISA BOD 26-04: whether the asset is publicly exposed, read from its exposure tag, whether the flaw is in the CISA KEV catalog, whether an adversary can automate its exploitation, and whether exploitation gives total rather than partial control. Name the source of the automation and impact values, such as CISA Vulnrichment, and the in-enclave mirror an isolated enclave reads them from.]`

| Publicly exposed | In KEV | Automatable | Total control | Remediation tier |
|---|---|---|---|---|
| `[Yes or No]` | `[Yes or No]` | `[Yes or No]` | `[Yes or No]` | `[tier name, including whether forensic triage applies]` |

`[Complete one row for each of the sixteen combinations. Then state how the asset's mission-impact criticality tag moves an asset up a tier, since the directive weighs no mission impact. Last, state how CVSS and EPSS order findings within a tier.]`

---

## 3. Patch Testing, Staged Rollout, and Rollback

*Traces to `DI-4.8.3`.*

`[Describe the pilot or canary population a patch is released to first, and the sequence of rollout rings it advances through as it proves stable there. Also describe the backout procedure used if a problem surfaces at any ring, and the prior known-good image or configuration version each ring can be restored to.]`

---

## 4. OT/ICS Vendor-Validated Remediation

*Traces to `DI-4.8.5`.*

`[State that any firmware or software update to an OT/ICS device may be applied only after the ICS product vendor has validated it for the specific device model and configuration in use. Describe how the update is coordinated into a scheduled maintenance window, and state the re-validation of device and process operation required before that window is closed out.]`

---

## 5. Exception and Risk Acceptance

*Traces to `DI-4.8.7`.*

`[Describe the workflow used to formally accept the risk of a vulnerability or missing patch that can't be remediated within the standard SLA. Cover the justification required, the compensating controls put in place in the meantime, the authority that must approve the acceptance, and the review date set for revisiting it.]`

---

## 6. Security Directive Intake and Compliance Tracking

*Traces to `DI-4.8.8`.*

`[Describe the channel that receives IAVM alerts and security directives issued to the program, such as IAVA, IAVB, and IAVT notices and equivalent tasking orders. Explain how the channel determines which assets each one applies to, and how remediation is tracked against the compliance date the directive itself mandates rather than against the program's own standard remediation SLA.]`

---

## Approval

> Per VPMP Review and Approval (`DI-7.1.2`).

**Approved By:** `[name and role of the accountable authority]`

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
- A remediation tier whose SLA is routinely risk-accepted rather than met, which shows the timeframe was set against an operational reality the program does not have. Correct it here rather than absorbing it case by case through Exception and Risk Acceptance Workflow
- A product substitution recorded in the Security Implementation Plan, for any product this document names
