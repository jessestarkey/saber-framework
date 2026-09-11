# Application Security Plan (ASP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Application Security Plan per the SABER framework (`saber-framework` repo, `AP-6.1`) — the Application domain's governing secure-development plan-type deliverable. Planning, Requirements, and Design; Development and Continuous Integration; Continuous Certification to Field; and Operations and Continuous Monitoring each hand their standards, criteria, and policy determinations to this single document rather than leaving them scattered across their own outcomes; this template's four capability sections (below) are exactly the ASP Document Outline in `SABER-ARTIFACT-INVENTORY.md`, carried over item for item. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **What this document is, and is not:**
> - **Not a compliance-verification report.** Unlike the Identity domain's AMP, this plan has no dedicated verification outcome of its own: Continuous Certification to Field's Branch Protection Compliance Report and Operations and Continuous Monitoring's Unified Vulnerability Dashboard already check live pipeline configuration and fielded application posture against what this plan documents, on an ongoing basis, domain-wide. Don't duplicate that checking function here — this document states the standard, those outcomes verify conformance to it.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the secure coding standard prohibits, which components are approved, what the release risk-scoring model weighs — not the specific scanner, gate tool, or pipeline product that enforces it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Application domain outcome narratives point here for standard specifics rather than restating them — "see ASP `AP-2.2`: Secure Coding Standards and Build Hardening for the full prohibited-function list," not a second copy of the list. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `SA-15 (partial)` (`AP-6.1`) — claimed for the control's periodic-review clause, reviewing the program's complete documented secure-development process, standards, and tools as one package on a fixed cadence, a review only possible once the individual determinations behind it are consolidated here. The contributing outcomes each hold their own disjoint SA-15 (partial) slice for their own individual determination alone; this plan's claim is disjoint by clause from all of them and carried by ASP Periodic Review and Revision (`AP-6.1.3`), not by ASP Development and Authoring (`AP-6.1.1`) or ASP Review and Approval (`AP-6.1.2`), neither of which carries an independent mapping. CM-9, PL-2, and SA-3 are explicitly declined — held instead by the Device and Infrastructure domain's CMP, the SSP, and the sibling Capability Gap Identification and Planning outcome, respectively.
>
> **A note on citation granularity.** This document's reusable unit is the *activity*, not its parent outcome — each item in the four capability sections below traces to one specific activity, cited at that granularity. Unlike the AMP, CMP, and VPMP, the ASP is a very recent addition to the framework and was barely referenced outside its own governing outcome before this template was built: every one of the 15 items below has had an explicit "document this in the ASP" clause added to its own Description in `05-saber-application.md` as part of constructing this template and the matching ASP Document Outline — see that outline in `SABER-ARTIFACT-INVENTORY.md` for the full methodology, including which items `AP-6.1` names directly, which were found by shape-matching, which were recovered from activities that already contained the needed content blended with per-project execution, and the one genuine content gap (a retention window and rollback depth nothing ever decided) closed on a later, independent re-sweep of the domain.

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

`[One paragraph: this ASP consolidates the application intake and onboarding standards, security requirements, threat modeling methodology, secure coding and component standards, dependency license and provenance criteria, adversarial code review process, runtime security baseline, deployment risk threshold model, RASP policy, and vulnerability disclosure policy produced across the Application domain's four capabilities (AP-1, AP-2, AP-4, AP-5) into a single governing document for [program name], giving intake, requirements, engineering, certification, and operations activities one referenceable source.]`

**Note on section identity:** the four capability sections below (`AP-1`, `AP-2`, `AP-4`, `AP-5`) are the ASP Document Outline's own four capability branches (`SABER-ARTIFACT-INVENTORY.md`), carried over by capability code, so each heading matches the outcome and activity headings nested beneath it — and matches the outline's own headings node for node. `AP-3` (Testing and Continuous Delivery) contributes nothing to this plan and has no section here. The other sections in this template — Purpose and Scope above, and Approval and Periodic Review and Revision below — are this template's own front and back matter, not part of the outline, and carry no code for the same reason.

---

## `AP-1`: Planning, Requirements, and Design

> Four items, grouped under the three outcomes they trace to.

### `AP-1.2`: Application Intake and Onboarding

#### `AP-1.2.1`: Intake Request Submission and Initial Project Registration

`[The single submission path through which a team proposes a new application, a major addition to an existing one, or the deployment of a self-hosted third-party or COTS product — and the required fields the intake form captures: purpose, build-vs-acquire status, named application owner and program sponsor, and expected delivery timeline.]`

#### `AP-1.2.2`: Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire

`[The fixed content of the short questionnaire every requesting team answers at intake, covering the kinds of data the application is expected to handle, the networks and user populations it will be reachable from, and any regulatory or contractual scope it falls under.]`

### `AP-1.3`: Security Requirements Definition

#### `AP-1.3.2`: Non-Functional Security Requirements Definition

`[The authentication, authorization, session management, input validation, output encoding, logging, and cryptographic behavior the application must exhibit, specified concretely enough that a test case can be written directly from each requirement.]`

### `AP-1.4`: Application Threat Modeling

#### `AP-1.4.1`: Threat Modeling Methodology Standardization

`[The one threat modeling methodology selected (e.g., STRIDE, PASTA), how it is applied, what a completed model must contain, and the requirement that teams draw on the program's library of prior models rather than starting from a blank page.]`

---

## `AP-2`: Development and Continuous Integration

> Six items, grouped under the three outcomes they trace to.

### `AP-2.2`: Secure Coding Standards and Build Hardening

#### `AP-2.2.1`: Secure Coding Standard Definition

`[The program's secure coding standard: approved languages and frameworks, prohibited functions/interfaces/language constructs, and the required patterns for the flaw classes the program's stack produces — revised against what scanning outcomes actually report.]`

#### `AP-2.2.2`: Approved Component and Paved-Road Template Catalog

`[The vetted library set and preconfigured project templates — authentication, cryptography, input validation, and logging defaults already wired in — published as the starting point every new service is scaffolded from.]`

### `AP-2.8`: Dependency Review

#### `AP-2.8.2`: License Acceptance Policy Definition

`[Which software licenses the program accepts outright, which it refuses, and which require a case-by-case determination — the license criterion the review gate evaluates every dependency against.]`

#### `AP-2.8.3`: Component Provenance Admissibility Criteria

`[The origin, publisher, and repository evidence a third-party component must carry before acceptance, expressed as thresholds the review gate can evaluate, plus the exception path.]`

### `AP-2.10`: Adversarial Code Review

#### `AP-2.10.1`: Adversarial/Red-Team Code Review Process Definition

`[How an adversarial code review is conducted, who is qualified to perform it, what the reviewer is expected to attempt against the change, and what a completed review must record.]`

#### `AP-2.10.2`: High-Risk Change Identification Criteria

`[The objective, checkable criteria for which changes require adversarial review — the code paths, data classes, and design surfaces that qualify.]`

---

## `AP-4`: Continuous Certification to Field (CCTF)

> Two items, grouped under the two outcomes they trace to.

### `AP-4.4`: Runtime Security Baseline

#### `AP-4.4.1`: Runtime Configuration Baseline Definition

`[The versioned security-relevant runtime settings every release must satisfy: workload identity, privilege and filesystem posture, resource limits, exposed interfaces, transport configuration, HTTP security response headers and cookie attributes (CSP, HSTS, X-Content-Type-Options, frame-ancestors, Secure/HttpOnly/SameSite), CORS allowed-origin policy, logging, and disabled diagnostic features.]`

### `AP-4.5`: Deployment Risk Threshold Evaluation

#### `AP-4.5.1`: Risk Scoring Model Definition

`[How the structured output of each upstream scanning and testing outcome is normalized, weighted, and combined into a single release risk score — the model, its weights, and its inputs.]`

---

## `AP-5`: Operations and Continuous Monitoring

> Three items, grouped under the three outcomes they trace to.

### `AP-5.4`: Registry Hygiene Report

#### `AP-5.4.1`: Stale/Orphaned Image Detection and Cleanup

`[For a repository with no retention window yet on record: the retention window and the minimum rollback depth, the latter drawn from Application Rollback, Progressive Delivery, and Feature Flag Governance's (AP-4.6) recovery-path requirement. Images that fall outside the window and that no running deployment, tagged release, or rollback target references are then deleted on a scheduled basis.]`

### `AP-5.9`: Runtime Application Self-Protection (RASP)

#### `AP-5.9.2`: RASP Detection and Blocking Policy Definition

`[Which detection classes the RASP agent refuses outright, which it reports without interrupting the request, and which are suppressed — the policy and each per-application deviation from it.]`

### `AP-5.10`: Vulnerability Disclosure Program

#### `AP-5.10.1`: Vulnerability Disclosure Policy Publication and Researcher Intake Channel

`[The disclosure policy: systems in scope, testing a researcher is authorized to perform, the program's response commitments, and the monitored intake channel routing reports to a named recipient rather than an unread mailbox.]`

---

## Approval

> Per ASP Review and Approval (`AP-6.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the domain's four contributing capabilities whose determinations this plan consolidates]`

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
