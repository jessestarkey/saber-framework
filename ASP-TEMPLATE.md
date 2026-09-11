# Application Security Plan (ASP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Application Security Plan per the SABER framework (`saber-framework` repo, `AP-6.1`) — the Application domain's governing secure-development plan-type deliverable. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 15 activities route into the ASP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **6 thematic sections** by subject instead of by which SABER capability produced them. It also pulls **2 activities that are reference data, not policy prose** — the approved-component catalog and the runtime configuration baseline — into their own appendix, the same split `AMP-TEMPLATE.md` and `CMP-TEMPLATE.md` use. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **What this document is, and is not:**
> - **Not a compliance-verification report.** Unlike the Identity domain's AMP, this plan has no dedicated verification outcome of its own: Continuous Certification to Field's Branch Protection Compliance Report and Operations and Continuous Monitoring's Unified Vulnerability Dashboard already check live pipeline configuration and fielded application posture against what this plan documents, on an ongoing basis, domain-wide. Don't duplicate that checking function here — this document states the standard, those outcomes verify conformance to it.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the secure coding standard prohibits, which components are approved, what the release risk-scoring model weighs — not the specific scanner, gate tool, or pipeline product that enforces it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Application domain outcome narratives point here for standard specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `SA-15 (partial)` (`AP-6.1`) — claimed for the control's periodic-review clause, reviewing the program's complete documented secure-development process, standards, and tools as one package on a fixed cadence, a review only possible once the individual determinations behind it are consolidated here. The contributing outcomes each hold their own disjoint SA-15 (partial) slice for their own individual determination alone; this plan's claim is disjoint by clause from all of them and carried by ASP Periodic Review and Revision (`AP-6.1.3`). CM-9, PL-2, and SA-3 are explicitly declined — held instead by the Device and Infrastructure domain's CMP, the SSP, and the sibling Capability Gap Identification and Planning outcome, respectively.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| ASP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Application domain ISSE / PMO ISSE, with engineering and platform leads]` |
| Approved By | `[the accountable authority per AP-6.1.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Application domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`AP-6.1.1`) kept current by Periodic Review and Revision (`AP-6.1.3`) thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this ASP consolidates the application intake and onboarding standards, security requirements, threat modeling methodology, secure coding and component standards, dependency license and provenance criteria, adversarial code review process, runtime security baseline, deployment risk threshold model, RASP policy, and vulnerability disclosure policy produced across the Application domain into a single governing document for [program name], giving intake, requirements, engineering, certification, and operations activities one referenceable source.]`

---

## 1. Application Intake and Onboarding

*Traces to `AP-1.2.1`, `AP-1.2.2`.*

`[This section names the single intake path through which a team submits a new application, a major addition to an existing one, or a self-hosted third-party/COTS product for review, and lists the fields the intake form requires: the application's purpose, whether it is being built in-house or acquired, the named application owner and program sponsor, and the expected delivery timeline. It also specifies the fixed set of questions every requesting team must answer at intake to self-report data sensitivity and exposure — the categories of data the application is expected to handle, the networks and user populations that can reach it, and any regulatory or contractual scope (e.g., CUI, ITAR, PII) the application falls under.]`

---

## 2. Security Requirements and Threat Modeling

*Traces to `AP-1.3.2`, `AP-1.4.1`.*

`[This section states the concrete, testable security behavior the application must exhibit for authentication, authorization, session management, input validation, output encoding, logging, and cryptography — each requirement specific enough that a tester can write a pass/fail test case directly from it. It also names the single threat modeling methodology the program uses (e.g., STRIDE, PASTA), describes how it is applied to the application under review, specifies what a completed threat model must contain (assets, entry points, trust boundaries, enumerated threats, mitigations), and requires reviewers to consult the program's library of prior models for the same or similar architectures rather than modeling from a blank page.]`

---

## 3. Secure Coding and Dependency Standards

*Traces to `AP-2.2.1`, `AP-2.8.2`, `AP-2.8.3`.*

`[This section defines the program's secure coding standard: the approved languages and frameworks, the specific functions, interfaces, and constructs that are prohibited, and the required patterns for the flaw classes the program's own scanning results show recurring in its stack, with the standard revised as new scan data comes in. It states the software license policy — which licenses are accepted outright, which are refused, and which require case-by-case legal or program review — as the exact criterion the dependency review gate checks every component against. It also sets the provenance admissibility criteria a third-party or open-source component must meet before acceptance — origin, publisher identity, and repository/commit history evidence, expressed as thresholds the gate can evaluate automatically — along with the exception path for a component that fails a threshold but is still needed.]`

---

## 4. Adversarial Code Review

*Traces to `AP-2.10.1`, `AP-2.10.2`.*

`[This section describes how an adversarial code review is run — who is qualified to perform it (independent from the change's author, with defined security review experience), what the reviewer is expected to actively attempt against the change (bypassing the control it implements, chaining it with other weaknesses, exploiting logic the automated scanners cannot reach), and what a completed review record must capture: findings, attempted attack paths, and disposition. It also gives the objective, checkable criteria that determine which changes require this review — the code paths (authentication, authorization, cryptography, payment/PII handling), data classes, and design surfaces (new trust boundaries, new external interfaces) that trigger the requirement.]`

---

## 5. Release Risk and Registry Hygiene

*Traces to `AP-4.5.1`, `AP-5.4.1`.*

`[This section defines the release risk scoring model: how the structured output of each upstream scanning and testing step (SAST, DAST, SCA, container scan, secrets scan) is normalized onto a common scale, the weight assigned to each input, and how those weighted inputs combine into a single release risk score with its accept/block thresholds. It also sets, for any repository that does not yet have one on record, the image retention window and the minimum rollback depth (carried over from the rollback/progressive-delivery recovery-path requirement), and states that images falling outside the window with no running deployment, tagged release, or rollback target referencing them are deleted on the defined schedule.]`

---

## 6. Runtime Protection and Vulnerability Disclosure

*Traces to `AP-5.9.2`, `AP-5.10.1`.*

`[This section states the RASP policy by detection class: which classes the agent blocks outright, which it logs and reports without interrupting the request, and which are suppressed as known-noisy, along with any per-application deviation from the program default and its justification. It also gives the published vulnerability disclosure policy — the systems explicitly in scope, the testing techniques a researcher is authorized to perform, the program's response-time commitments (acknowledgment, triage, remediation), and the monitored intake channel that routes incoming reports to a specific named recipient or role.]`

---

## Appendix: Reference Catalogs and Configuration Baselines

> The two items below are reusable, program-wide determinations the same way the six sections above are — but they're a curated list and a technical settings table a pipeline consults, not policy a person reads, so they don't belong in the plan's narrative body. Maintain each as living data and reference it from here rather than transcribing it into prose.

**Approved Component and Paved-Road Template Catalog** *(`AP-2.2.2`)* — `[the vetted library set and preconfigured project templates — authentication, cryptography, input validation, and logging defaults already wired in — published as the starting point every new service is scaffolded from]`

**Runtime Configuration Baseline** *(`AP-4.4.1`)* — `[the versioned security-relevant runtime settings every release must satisfy: workload identity, privilege/filesystem posture, resource limits, exposed interfaces, transport configuration, HTTP security response headers and cookie attributes (CSP, HSTS, X-Content-Type-Options, frame-ancestors, Secure/HttpOnly/SameSite), CORS allowed-origin policy, logging, disabled diagnostic features]`

---

## Approval

> Per ASP Review and Approval (`AP-6.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the domain's contributing capabilities whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per ASP Periodic Review and Revision (`AP-6.1.3`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the program's secure coding standard or approved component catalog
- A change to the application threat landscape
- A change to a governing requirement
- A material finding from Continuous Certification to Field's Branch Protection Compliance Report or Operations and Continuous Monitoring's Unified Vulnerability Dashboard that indicates this plan no longer matches actual pipeline or fielded posture
