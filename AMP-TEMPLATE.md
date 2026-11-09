# Account Management Plan (AMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Account Management Plan per the SABER framework (`saber-framework` repo, `ID-5.1`) — the Identity domain's governing plan-type deliverable. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** The framework tracks its content by *activity* — 39 of them route into the AMP — because that's the right unit for tracing NIST control coverage. It's the wrong unit for a document a person reads: a real Account Management Plan doesn't have a section called "Fallback/Step-Up Authenticator Policy" sitting next to a separate section called "Password Security" sitting next to another called "PIV-Denied and Degraded-Connectivity Fallback" — those are one paragraph each inside a single Authentication Policy section. This template groups the 39 activities into **12 thematic sections** by what they're actually about, not by which SABER outcome produced them. It also pulls out **7 activities that are reference data, not policy prose** — catalogs, trust lists, and mapping tables that a system consults rather than a person reads as policy — into their own appendix, so the plan's body stays narrative rather than turning into a spreadsheet transcription. Two of those seven (the role catalogs) are dual-purpose: the *governing model* they embed — that the program uses group-based access control, scoped to least privilege — is real policy and gets its own section (5); the *enumerated role list* they also produce stays in the appendix as data. Every section and appendix entry still names the SABER activity IDs it traces to, so nothing loses its grounding in the framework — it's just organized for the reader instead of for the outline.
>
> **What this document is, and is not:**
> - **Not the Security Policy Framework (`GV-1.1`).** The two are a disjoint-by-layer pair, not duplicates: `GV-1.1` issues the family-level `AC-1` *policy*; this plan operationalizes its *procedures* — the actual proofing, credentialing, authentication, lifecycle, elevation, and access-review determinations. Don't restate the Security Policy Framework's policy statement here, and don't expect this plan to stand alone without it — it's the procedures half of a pairing that needs both halves to satisfy `AC-1` in full.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which authenticator types are approved, what a rotation cadence is, which roles a tier model assigns — not the specific vendor, product, or PAM tool that enforces it. Stay as tool-agnostic here as the SADD is: AMP Compliance Verification (`ID-5.2`) reconciles this plan against "the identity platform's and PAM tool's actual configuration state" precisely because this document and that configuration are two different things, one written and one running. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Identity domain outcome narratives are written at a higher level and point here for specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.9.1`).
>
> **This document's own NIST Control Mapping:** `AC-1 (partial)` (`ID-5.1`) — this plan operationalizes the account-management slice of the access-control policy-and-procedures requirement, paired disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same control, the same split `CMP`/`CM-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and the Media Protection Policy/`MP-1` each hold with their own family. `AC-1` has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity. A second, related outcome — AMP Compliance Verification (`ID-5.2`) — holds `CA-7 (partial)` for periodically reconciling this plan against live identity-platform and PAM tool configuration; that outcome is cross-referenced in Compliance Verification Cross-Reference, below, rather than restated here, since it verifies this plan rather than being part of it.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| AMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Identity domain ISSE / PMO ISSE, with identity platform and PAM tool engineering leads]` |
| Approved By | `[the accountable authority per ID-5.1.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Identity domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`ID-5.1.1`) kept current by Periodic Review and Revision (`ID-5.1.3`) thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this AMP consolidates the identity assurance-level criteria, authenticator and session policy, service-account and non-person-entity identity procedures, non-person entity and OT credential-rotation procedures, and privileged-elevation eligibility and emergency-access procedures produced across the Identity domain into a single governing document for [program name], giving proofing, credentialing, authentication, lifecycle, elevation, and access-review activities one referenceable source.]`

---

## 1. Identity Proofing and Population Management

*Traces to `ID-1.1.1`, `ID-1.1.6`.*

`[List each identity population the program manages and the Identity Assurance Level (IAL1, IAL2, or IAL3) assigned to it, per NIST SP 800-63, stating for each the consequence of an identity-proofing failure that justifies the assigned level. List the specific events and time-based conditions that require an identity to be re-proofed — a role change, an elevation to a higher access-sensitivity tier, or a credential lifecycle milestone — stated as concrete, detectable conditions rather than general categories.]`

---

## 2. Authentication Policy

*Traces to `ID-2.1.1`, `ID-2.1.4`, `ID-2.1.5`, `ID-2.1.6`, `ID-2.1.8`, `ID-2.2.3`.*

`[State that PIV, CAC, and FIDO2/WebAuthn are the program's mandated, primary authentication mechanisms, and which type applies to which population. Define when a weaker fallback authenticator may substitute for the primary one and when a stronger step-up authenticator is required for sensitive actions. State the password composition rules, breached-password screening, and lifecycle requirements per NIST SP 800-63B that apply to the residual cases where a password serves as a fallback authenticator. For legacy and OT systems that cannot support phishing-resistant authentication, list the compensating controls used and which applies to which class of system. State the fallback procedure used when PIV/CAC issuance or validation infrastructure is unavailable or revocation-service connectivity is degraded. State the consecutive invalid-logon limit, the window it is counted over, and the lockout or delay applied when it is reached, per population, and confirm that authentication feedback masks entered secrets and that failure messages do not reveal which factor was wrong.]`

---

## 3. Credential and Secret Rotation

*Traces to `ID-1.5.4`, `ID-3.6.2`, `ID-3.7.4`, `ID-3.7.5`.*

`[State the rotation cadence for tier 0 credentials (the krbtgt key, directory/connector/certificate-authority service-account credentials, local administrator passwords) and for vaulted non-person-entity secrets, including the on-demand rotation trigger after suspected exposure. For OT and legacy devices, define the constrained certificate lifecycle — validity period, enrollment method, maintenance-window renewal — and state that rotation of remediated credentials, gateway credentials, and constrained certificates is scheduled to align with planned maintenance windows rather than run on a continuous cadence.]`

---

## 4. Account Lifecycle

*Traces to `ID-1.8.3`, `ID-3.2.1`, `ID-3.3.1`, `ID-2.4.1`.*

`[State the inactivity threshold and detection cadence at which an account is considered dormant. Define the governed request-and-approval process for provisioning service accounts and the process for registering each AI agent as its own governed non-person identity, including what's captured at registration and who approves requests. Define the minimal baseline set of permissions every non-privileged identity receives automatically before any role is assigned, and confirm it represents least privilege.]`

---

## 5. Role-Based Access Control (RBAC/GBAC) Model

*Traces to `ID-2.4.2`–`ID-2.4.4`, `ID-4.1.1`–`ID-4.1.3` — the policy dimension embedded in these activities; the enumerated role list they also produce is in the Appendix, below.*

`[State that the program's authorization model is group-based access control (GBAC): permissions are assigned to groups, and an identity gains access by group membership rather than by a direct, one-off permission grant. State the least-privilege scoping principle applied when building both non-privileged and privileged roles — every role, whether shipped by the platform or built custom, is scoped to the minimum permissions its function requires — and the rule that any platform-shipped role granting broader access than its tier warrants is disabled rather than adopted as-is. The specific roles, groups, and resource mappings this model produces are maintained as the Role Catalog / GBAC Baseline in the Appendix rather than restated here.]`

---

## 6. Access Review

*Traces to `ID-1.9.1`.*

`[For each access review campaign, define the identities, entitlements, and resources it covers and what a completed review is meant to certify — continued need for access, correctness of role assignment, removal of unused entitlements.]`

---

## 7. Session and Risk-Based Access

*Traces to `ID-2.5.2`, `ID-2.6.1`, `ID-2.6.5`, `ID-2.6.7`, `ID-2.6.8`, `ID-3.3.8`.*

`[Define the risk-based access policies the adaptive access engine enforces — the risk thresholds, signal combinations, and resource-sensitivity conditions mapped to an allow, deny, or step-up outcome. Define the inputs and thresholds behind the continuous per-session risk score. State the maximum session lifetime, idle-timeout, and token/refresh-token rotation requirements for both direct platform sessions and SSO-established sessions. For agentic sessions specifically, state the maximum duration and the threshold at which an in-progress action sequence approaching a prohibited-action boundary triggers suspension and an ISSO alert. State the inactivity period after which a device locks, and the maximum number of concurrent sessions each account may hold, with the tighter limit that applies to privileged accounts.]`

---

## 8. SSO and Federation

*Traces to `ID-2.3.1`.*

`[State which federation protocols (SAML, OIDC, or both) the program uses, the strategy for onboarding applications into SSO, and the scope of session sharing across federated applications.]`

---

## 9. Developer Secrets Workflow

*Traces to `ID-3.6.3`.*

`[Define the developer workflow that keeps secrets out of code from the start — pre-commit scanning hooks, local retrieval of secrets from the vault instead of local files, and guardrails that eliminate any need to hardcode a secret.]`

---

## 10. Privileged Access Management

*Traces to `ID-4.2.1`, `ID-4.3.2`, `ID-4.4.4`, `ID-4.5.1`, `ID-4.5.5`.*

`[Define the program's administrative tier model, assigning every system, service, and privileged role to a tier by blast radius — tier 0 for identity and directory control planes, tier 1 for servers and enterprise applications, tier 2 for end-user workstations and devices. State which identities are eligible to activate which privileged roles and the maximum activation duration permitted for each. Define the recurring maintenance-window schedule for OT and legacy systems, how each window is coordinated with change management and the device-credential rotation riding the same window, and the re-approval path required when maintenance runs past its scheduled window. List the privileged actions the program's authorizing authority requires two authorized individuals to perform, such as security configuration changes, deletion or alteration of audit records, and cryptographic key operations, and state whether the second individual approves or must be concurrently present.]`

---

## 11. Emergency Access

*Traces to `ID-4.6.5`.*

`[State the cadence at which each emergency (break-glass) account and its documented procedure is exercised to confirm the credentials still work and the path is executable, and confirm credentials are rotated after every real or test use.]`

---

## 12. Third-Party and Vendor Access

*Traces to `ID-4.7.1`.*

`[Define the approval policy for vendor support access: each engagement tied to a specific, open support case and routed to an authorized sponsor or approver, who determines the vendor engineer's eligibility, the systems in scope, and the time bound of the access.]`

---

## Appendix: Reference Catalogs and Configuration Data

> The seven items below are reusable, program-wide determinations the same way the twelve sections above are — but they're tables and lists a system consults, not policy a person reads, so they don't belong in the plan's narrative body. Maintain each as living data (an identity-platform export, a spreadsheet, a configuration file) and reference it from here rather than transcribing it into prose.

**Status Taxonomy and Marking Convention** *(`ID-1.1.4`)* — `[the status categories the program distinguishes on an identifier — contractor, foreign national, non-organizational user — and the marking convention used to encode each one]`

**Approved External Certificate Authorities** *(`ID-1.2.1`)* — `[the external certificate authorities and cross-certification paths the program trusts for validating externally issued credentials]`

**Assurance-Level-to-Resource-Sensitivity Mapping** *(`ID-2.1.2`)* — `[the table mapping each resource-sensitivity tier to its required Authenticator Assurance Level and authenticator strength]`

**Entitlement Catalog** *(`ID-1.7.1`)* — `[the catalog of entitlements — access packages, resource roles, group memberships — that identities can hold]`

**Non-Privileged Role Catalog / GBAC Baseline** *(`ID-2.4.2`–`ID-2.4.4`; governing model in Section 5)* — `[the platform-provided and custom non-privileged roles the program uses, and the group-based access control baseline mapping them to resources]`

**Approved Client Application Certificates** *(`ID-3.4.2`)* — `[the trust anchors and specific client certificates each service is configured to accept]`

**Privileged Role Catalog / GBAC Baseline** *(`ID-4.1.1`–`ID-4.1.3`; governing model in Section 5)* — `[the platform-provided and custom privileged roles the program uses, and the group-based access control baseline mapping them to the resources they administer]`

---

## Compliance Verification Cross-Reference

> AMP Compliance Verification (`ID-5.2`, `CA-7 partial`) periodically audits identity-platform configuration, PAM tool settings, and account-management procedures against what this plan documents, surfacing drift between the written policy and what is actually implemented. It keeps the platform honest against this document; it does not belong inside this document. Don't restate its findings here — point to where they're tracked.

**AMP-to-Configuration Reconciliation record location:** `[where the variance report from ID-5.2.1 is tracked/stored]`

**Open compliance findings tracker:** `[where findings from ID-5.2.2, and their remediation or escalation status, are tracked]`

---

## Approval

> Per AMP Review and Approval (`ID-5.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the Identity domain whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per AMP Periodic Review and Revision (`ID-5.1.3`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the identity platform
- A change to account-management procedures
- A change to a governing requirement
- A material finding from AMP Compliance Verification (`ID-5.2`) that the reconciliation process (Compliance Verification Cross-Reference, above) cannot close without a plan update
