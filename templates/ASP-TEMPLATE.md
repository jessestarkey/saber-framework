# Application Security Plan (ASP) — Template

> **How to use this template.** This is a fill-in scaffold for a program's Application Security Plan, the Application focus area's governing secure-development plan-type deliverable under the SABER (`AP-6.1`, in [05-saber-application.md](../framework/05-saber-application.md)). Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 15 activities route into the ASP. Activities are the right unit for tracing NIST control coverage, but the wrong unit for a document a person reads. Thus, this template groups them into **6 thematic sections** by subject rather than by the SABER capability that produced them. It also moves **2 activities that are reference data, not policy prose** into their own appendix, namely the approved-component catalog and the runtime configuration baseline, which is the same split `AMP-TEMPLATE.md` and `CMP-TEMPLATE.md` use. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **Compliance verification.** Unlike the Identity focus area's AMP, this plan has no dedicated verification outcome of its own. Instead, Certification to Field's Branch Protection Compliance Report and Operations and Continuous Monitoring's Unified Vulnerability Dashboard already check conformance on an ongoing, focus-area-wide basis. They compare live pipeline configuration and fielded application posture against what this plan documents. Don't duplicate that checking function here, since this document states the standard and those outcomes verify conformance to it.
> - **The Security Implementation Plan.** It selects the scanner, gate tool, or pipeline product that enforces this plan, and it is the record of that selection. This plan states each determination, such as what the secure coding standard prohibits, which components are approved, and what the release risk-scoring model weighs, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Application focus area outcome narratives point here for standard specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `SA-15 (partial)` (`AP-6.1`), claimed for the control's periodic-review clause. That clause calls for reviewing the program's complete documented secure-development process, standards, and tools as one package on a fixed cadence. Such a review is only possible once the individual determinations behind it are consolidated here. Each contributing outcome holds its own disjoint SA-15 (partial) slice for its individual determination alone. This plan's claim is disjoint by clause from all of them, and ASP Periodic Review and Revision (`AP-6.1.3`) carries it. CM-9, PL-2, and SA-3 are explicitly declined, since the Device and Infrastructure focus area's CMP, the SSP, and the sibling Capability Gap Identification and Planning outcome hold them, respectively.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| ASP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Application focus area ISSE / PMO ISSE, with engineering and platform leads]` |
| Approved By | `[the accountable authority per AP-6.1.2, named under Approval, below]` |
| Source SADD Version | `[the SADD version whose Application focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though event-driven triggers are what actually drive revision, as Periodic Review and Revision, below, sets out. This is a One-Time issuance (`AP-6.1.1`) that Periodic Review and Revision (`AP-6.1.3`) keeps current, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this ASP consolidates the Application focus area's determinations into a single governing document for [program name]. These cover application intake and onboarding standards, security requirements, threat modeling methodology, secure coding and component standards, and dependency license and provenance criteria. They also cover the adversarial code review process, runtime security baseline, deployment risk threshold model, RASP policy, and vulnerability disclosure policy. As a result, intake, requirements, engineering, certification, and operations activities share one referenceable source.]`

---

## 1. Application Intake and Onboarding

*Traces to `AP-1.2.1`, `AP-1.2.2`.*

`[This section names the single intake path through which a team submits a new application, a major addition, a self-hosted third-party/COTS product, or an add-on to a product already in use, for review. It lists the fields the intake form requires, namely the application's purpose, whether it is built in-house or acquired, the named application owner and program sponsor, and the expected delivery timeline. It also sets the fixed questions every requesting team answers at intake to self-report data sensitivity and exposure. These cover the categories of data the application is expected to handle, the networks and user populations that can reach it, and any regulatory or contractual scope it falls under (e.g., CUI, ITAR, PII).]`

---

## 2. Security Requirements and Threat Modeling

*Traces to `AP-1.3.2`, `AP-1.4.1`.*

`[This section states the concrete, testable security behavior the application must exhibit for authentication, authorization, session management, input validation, output encoding, logging, and cryptography. Each requirement is specific enough that a tester can write a pass/fail test case directly from it. The section also names the single threat modeling methodology the program uses (e.g., STRIDE, PASTA) and describes how it is applied to the application under review. It specifies what a completed threat model must contain, namely assets, entry points, trust boundaries, enumerated threats, and mitigations. Finally, it requires reviewers to consult the program's library of prior models for the same or similar architectures rather than modeling from a blank page.]`

---

## 3. Secure Coding and Dependency Standards

*Traces to `AP-2.2.1`, `AP-2.8.2`, `AP-2.8.3`.*

`[This section defines the program's secure coding standard. It covers the approved languages and frameworks, the specific functions, interfaces, and constructs that are prohibited, and the required patterns for flaw classes the program's own scanning results show recurring in its stack. The standard is revised as new scan data comes in. The section states the software license policy, namely which licenses are accepted outright, which are refused, and which require case-by-case legal or program review. That policy is the exact criterion the dependency review gate checks every component against. It also sets the provenance admissibility criteria a third-party or open-source component must meet before acceptance, covering origin, publisher identity, and repository and commit history evidence. These criteria are expressed as thresholds the gate can evaluate automatically, along with an exception path for a component that fails a threshold but is still needed.]`

---

## 4. Adversarial Code Review

*Traces to `AP-2.10.1`, `AP-2.10.2`.*

`[This section describes how an adversarial code review is run. It defines who is qualified to perform one, namely a reviewer independent from the change's author with defined security review experience. It sets out what the reviewer actively attempts against the change, such as bypassing the control it implements, chaining it with other weaknesses, and exploiting logic the automated scanners cannot reach. A completed review record captures findings, attempted attack paths, and disposition. The section also gives the objective, checkable criteria that decide which changes require this review. These are the code paths (authentication, authorization, cryptography, payment/PII handling), data classes, and design surfaces (new trust boundaries, new external interfaces) that trigger the requirement.]`

---

## 5. Release Risk and Registry Hygiene

*Traces to `AP-4.5.1`, `AP-5.4.1`.*

`[This section defines the release risk scoring model. It explains how the structured output of each upstream scanning and testing step (SAST, DAST, SCA, container scan, secrets scan) is normalized onto a common scale. It gives the weight assigned to each input and how the weighted inputs combine into a single release risk score with accept and block thresholds. For any repository that does not yet have them on record, it also sets the image retention window and the minimum rollback depth, carried over from the rollback/progressive-delivery recovery-path requirement. Finally, it states that images outside the window are deleted on the defined schedule when no running deployment, tagged release, or rollback target references them.]`

---

## 6. Runtime Protection and Vulnerability Disclosure

*Traces to `AP-5.9.2`, `AP-5.10.1`.*

`[This section states the RASP policy by detection class. It names which classes the agent blocks outright, which it logs and reports without interrupting the request, and which are suppressed as known-noisy. It also records any per-application deviation from the program default and its justification. The section then gives the published vulnerability disclosure policy, covering the systems explicitly in scope, the testing techniques a researcher may perform, and the program's response-time commitments for acknowledgment, triage, and remediation. It also names the monitored intake channel that routes incoming reports to a specific named recipient or role.]`

---

## Appendix: Reference Catalogs and Configuration Baselines

> The three items below are reusable, program-wide determinations, just like the six sections above. However, they are curated lists and a technical settings table that reviewers and pipelines consult rather than policy a person reads, so they do not belong in the plan's narrative body. Maintain each as living data and reference it from here rather than transcribing it into prose.

**Security Requirements and Abuse Case Library** *(`AP-1.3.2`)*: `[the program's reusable security requirements and the abuse cases each one answers, held as living data in the threat model repository, so each application's requirements are drawn from the library rather than written from scratch. Section 2 states how the library is applied.]`

**Approved Component and Paved-Road Template Catalog** *(`AP-2.2.2`)*: `[the vetted library set and preconfigured project templates, with authentication, cryptography, input validation, and logging defaults already wired in, published as the starting point every new service is scaffolded from]`

**Runtime Configuration Baseline** *(`AP-4.4.1`)*: `[the versioned security-relevant runtime settings every release must satisfy: workload identity, privilege/filesystem posture, resource limits, exposed interfaces, transport configuration, HTTP security response headers and cookie attributes (CSP, HSTS, X-Content-Type-Options, frame-ancestors, Secure/HttpOnly/SameSite), CORS allowed-origin policy, logging, disabled diagnostic features]`

---

## Approval

> Per ASP Review and Approval (`AP-6.1.2`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[stakeholders across the focus area's contributing capabilities whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per ASP Periodic Review and Revision (`AP-6.1.3`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the program's secure coding standard or approved component catalog
- A change to the application threat landscape
- A change to a governing requirement
- A material finding from Certification to Field's Branch Protection Compliance Report or Operations and Continuous Monitoring's Unified Vulnerability Dashboard showing this plan no longer matches actual pipeline or fielded posture
- A product substitution recorded in the Security Implementation Plan, for any product this document names
