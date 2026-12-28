# Account Management Plan (AMP) — Template

> **How to use this template.** This is a fill-in scaffold for a program's Account Management Plan, the Identity focus area's governing plan-type deliverable under the SABER (`ID-5.1`, in [02-saber-identity.md](../framework/02-saber-identity.md)). Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** The framework tracks its content by *activity*, and 46 activities route into the AMP. That is the right unit for tracing NIST control coverage, but it is the wrong unit for a document a person reads. A real Account Management Plan does not put "Fallback/Step-Up Authenticator Policy," "Password Security," and "PIV-Denied and Degraded-Connectivity Fallback" in three separate sections. Instead, each is one paragraph inside a single Authentication Policy section. Thus, this template groups 41 of them into **12 thematic sections** by subject rather than by the SABER outcome that produced them. It also moves **7 activities that are reference data, not policy prose** into their own appendix. These are catalogs, trust lists, and mapping tables that a system consults rather than policy a person reads, so keeping them out of the body stops the plan from becoming a spreadsheet transcription. Two of the seven, namely the role catalogs, serve two purposes. First, the *governing model* they embed, group-based access control scoped to least privilege, is real policy and gets its own section (5). Second, the *enumerated role list* they also produce stays in the appendix as data. Every section and appendix entry still names the SABER activity IDs it traces to, so nothing loses its grounding in the framework.
>
> **How this document relates to others:**
> - **The Security Policy Framework (`GV-1.1`).** The two are a disjoint-by-layer pair. `GV-1.1` issues the family-level `AC-1` *policy*, while this plan operationalizes its *procedures*, namely the actual proofing, credentialing, authentication, lifecycle, elevation, and access-review determinations. Don't restate the Security Policy Framework's policy statement here. Equally, don't expect this plan to stand alone, since it is the procedures half of a pairing that needs both halves to satisfy `AC-1` in full.
> - **The Security Implementation Plan.** It selects the vendor, product, or PAM tool that enforces this plan, and it is the record of that selection. This plan states each determination, such as which authenticator types are approved, what a rotation cadence is, and which roles a tier model assigns, and names the selected product that carries it out, so its procedures can be followed as written. AMP Compliance Verification (`ID-5.2`) reconciles this plan against "the identity platform's and PAM tool's actual configuration state" precisely because the written plan and the running configuration are two different things.
> - **The SSP.** Its Identity focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `AC-1 (partial)` (`ID-5.1`). This plan operationalizes the account-management slice of the access-control policy-and-procedures requirement. It pairs disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same control. That is the same split `CMP`/`CM-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and the Media Protection Policy/`MP-1` each hold with their own family. `AC-1` has no control enhancements in SP 800-53 Rev 5, so the base-control citation is already the most specific one available. A second, related outcome, AMP Compliance Verification (`ID-5.2`), holds `CA-7 (partial)` for periodically reconciling this plan against live identity-platform and PAM tool configuration. Since that outcome verifies this plan rather than being part of it, Compliance Verification Cross-Reference, below, points to it instead of restating it here.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| AMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Identity focus area ISSE / PMO ISSE, with identity platform and PAM tool engineering leads]` |
| Approved By | `[the accountable authority per ID-5.1.2, named under Approval, below]` |
| Source SADD Version | `[the SADD version whose Identity focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though event-driven triggers are what actually drive revision, as Periodic Review and Revision, below, sets out. This is a One-Time issuance (`ID-5.1.1`) that Periodic Review and Revision (`ID-5.1.3`) keeps current, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this AMP consolidates the Identity focus area's identity assurance-level criteria, authenticator and session policy, and service-account and non-person-entity identity procedures into a single governing document for [program name]. It also brings in the non-person entity and OT credential-rotation procedures and the privileged-elevation eligibility and emergency-access procedures. As a result, proofing, credentialing, authentication, lifecycle, elevation, and access-review activities share one referenceable source.]`

---

## 1. Identity Proofing and Population Management

*Traces to `ID-1.1.1`, `ID-1.1.3`, `ID-1.1.6`.*

`[List each identity population the program manages and the Identity Assurance Level (IAL1, IAL2, or IAL3) assigned to it under NIST SP 800-63. For each, state the consequence of an identity-proofing failure that justifies the assigned level. Then list the events and time-based conditions that require an identity to be re-proofed, such as a role change, an elevation to a higher access-sensitivity tier, or a credential lifecycle milestone. State each as a concrete, detectable condition rather than a general category. Finally, state how long a retired identifier is held before it may be assigned to a different subject.]`

---

## 2. Authentication Policy

*Traces to `ID-2.1.1`, `ID-2.1.4`, `ID-2.1.5`, `ID-2.1.6`, `ID-2.1.8`, `ID-2.2.3`.*

`[State that PIV, CAC, and FIDO2/WebAuthn are the program's mandated primary authentication mechanisms, and which type applies to which population. Define when a weaker fallback authenticator may substitute for the primary one, and when sensitive actions require a stronger step-up authenticator. Where a password serves as a fallback authenticator, state the composition rules, breached-password screening, and lifecycle requirements that apply under NIST SP 800-63B. For legacy and OT systems that cannot support phishing-resistant authentication, list the compensating controls and which class of system each applies to. State the fallback procedure for when PIV/CAC issuance or validation infrastructure is unavailable, or revocation-service connectivity is degraded. Per population, state the consecutive invalid-logon limit, the window it is counted over, and the lockout or delay applied once it is reached. Finally, confirm that authentication feedback masks entered secrets and that failure messages do not reveal which factor was wrong.]`

---

## 3. Credential and Secret Rotation

*Traces to `ID-1.5.4`, `ID-3.6.2`, `ID-3.7.4`, `ID-3.7.5`.*

`[State the rotation cadence for tier 0 credentials, namely the krbtgt key, local administrator passwords, and the service-account credentials of directory, connector, and certificate-authority services. State it as well for vaulted non-person-entity secrets, including the on-demand rotation trigger after suspected exposure. For OT and legacy devices, define the constrained certificate lifecycle, covering validity period, enrollment method, and maintenance-window renewal. Also state that rotation of remediated credentials, gateway credentials, and constrained certificates aligns with planned maintenance windows rather than running on a continuous cadence.]`

---

## 4. Account Lifecycle

*Traces to `ID-1.8.3`, `ID-3.2.1`, `ID-3.3.1`, `ID-2.4.1`.*

`[State the inactivity threshold and detection cadence at which an account is considered dormant. Define the governed request-and-approval process for provisioning service accounts, and name the non-person entity inventory that service accounts, workload identities, and agent identities are recorded in. Define as well the process for registering each AI agent as its own governed non-person identity, including what is captured at registration and who approves requests. Define the minimal baseline set of permissions every non-privileged identity receives automatically before any role is assigned, and confirm it represents least privilege.]`

---

## 5. Role-Based Access Control (RBAC/GBAC) Model

*Traces to `ID-2.4.2`–`ID-2.4.4` and `ID-4.1.1`–`ID-4.1.3`, for the policy dimension embedded in these activities, and to `ID-4.1.4`. The enumerated role list the first six also produce is in the Appendix, below.*

`[State that the program's authorization model is group-based access control (GBAC). Permissions are assigned to groups, and an identity gains access through group membership rather than a direct, one-off permission grant. State the least-privilege principle applied when building both non-privileged and privileged roles, namely that every role, whether platform-shipped or custom, is scoped to the minimum permissions its function requires. Also state the rule that any platform-shipped role granting broader access than its tier warrants is disabled rather than adopted as-is. List the duties no one identity may combine, such as account administration and audit review, and the role combinations that are therefore mutually exclusive. The specific roles, groups, and resource mappings this model produces are kept as the Role Catalog / GBAC Baseline in the Appendix rather than restated here.]`

---

## 6. Access Review

*Traces to `ID-1.9.1`.*

`[For each access review campaign, define the identities, entitlements, and resources it covers. Also define what a completed review certifies, namely continued need for access, correct role assignment, and removal of unused entitlements.]`

---

## 7. Session and Risk-Based Access

*Traces to `ID-2.5.2`, `ID-2.6.1`, `ID-2.6.5`, `ID-2.6.7`, `ID-2.6.8`, `ID-3.3.8`.*

`[Define the risk-based access policies the adaptive access engine enforces, mapping risk thresholds, signal combinations, and resource-sensitivity conditions to an allow, deny, or step-up outcome. Define the inputs and thresholds behind the continuous per-session risk score. State the maximum session lifetime, idle-timeout, and token and refresh-token rotation requirements for both direct platform sessions and SSO-established sessions. For agentic sessions, state the maximum duration and the threshold at which an action sequence nearing a prohibited-action boundary triggers suspension and an ISSO alert. Finally, state the inactivity period after which a device locks and the maximum number of concurrent sessions each account may hold, along with the tighter limit for privileged accounts.]`

---

## 8. SSO and Federation

*Traces to `ID-2.3.1`.*

`[State which federation protocols the program uses (SAML, OIDC, or both), the strategy for onboarding applications into SSO, and the scope of session sharing across federated applications.]`

---

## 9. Developer Secrets Workflow

*Traces to `ID-3.6.3`.*

`[Define the developer workflow that keeps secrets out of code from the start. It covers pre-commit scanning hooks, local retrieval of secrets from the vault instead of local files, and guardrails that remove any need to hardcode a secret.]`

---

## 10. Privileged Access Management

*Traces to `ID-4.2.1`, `ID-4.3.2`, `ID-4.4.3`, `ID-4.4.4`, `ID-4.5.1`, `ID-4.5.5`.*

`[Define the program's administrative tier model, which assigns every system, service, and privileged role to a tier by blast radius. Tier 0 covers identity and directory control planes, tier 1 covers servers and enterprise applications, and tier 2 covers end-user workstations and devices. State which identities are eligible to activate which privileged roles, and the maximum activation duration for each. Define the recurring maintenance-window schedule for OT and legacy systems. Explain how each window is coordinated with change management and with the device-credential rotation riding the same window, and the re-approval path required when maintenance runs past its window. List the privileged actions the program's authorizing authority requires two authorized individuals to perform, such as security configuration changes, deletion or alteration of audit records, and cryptographic key operations. For each, state whether the second individual approves or must be present at the same time. State each need for privileged commands and access to security-relevant information over remote access, with its rationale.]`

---

## 11. Emergency Access

*Traces to `ID-4.6.5`.*

`[State the cadence at which each emergency (break-glass) account and its documented procedure is exercised, to confirm the credentials still work and the path is executable. Confirm that credentials are rotated after every real or test use. If any emergency account uses a console-only password under the exception Emergency Account Authentication Protections (`ID-4.6.2`) allows, name it, state why its second factor cannot survive the failure it recovers, list its compensating controls, and cite the AO's acceptance.]`

---

## 12. Third-Party and Vendor Access

*Traces to `ID-4.7.1`.*

`[Define the approval policy for vendor support access. Each engagement is tied to a specific, open support case and routed to an authorized sponsor or approver, who decides the vendor engineer's eligibility, the systems in scope, and the time bound of the access.]`

---

## Appendix: Reference Catalogs and Configuration Data

> The seven items below are reusable, program-wide determinations, just like the twelve sections above. However, they are tables and lists a system consults rather than policy a person reads, so they do not belong in the plan's narrative body. Maintain each as living data, such as an identity-platform export, a spreadsheet, or a configuration file, and reference it from here rather than transcribing it into prose.

**Status Taxonomy and Marking Convention** *(`ID-1.1.4`)*: `[the status categories the program distinguishes on an identifier, namely contractor, foreign national, and non-organizational user, and the marking convention that encodes each one]`

**Approved External Certificate Authorities** *(`ID-1.2.1`)*: `[the external certificate authorities and cross-certification paths the program trusts to validate externally issued credentials]`

**Assurance-Level-to-Resource-Sensitivity Mapping** *(`ID-2.1.2`)*: `[the table mapping each resource-sensitivity tier to its required Authenticator Assurance Level and authenticator strength]`

**Entitlement Catalog** *(`ID-1.7.1`)*: `[the catalog of entitlements identities can hold, such as access packages, resource roles, and group memberships]`

**Non-Privileged Role Catalog / GBAC Baseline** *(`ID-2.4.2`–`ID-2.4.4`, governing model in Section 5)*: `[the platform-provided and custom non-privileged roles the program uses, and the group-based access control baseline that maps them to resources]`

**Approved Client Application Certificates** *(`ID-3.4.2`)*: `[the trust anchors and specific client certificates each service is configured to accept]`

**Privileged Role Catalog / GBAC Baseline** *(`ID-4.1.1`–`ID-4.1.3`, governing model in Section 5)*: `[the platform-provided and custom privileged roles the program uses, and the group-based access control baseline that maps them to the resources they administer]`

---

## Compliance Verification Cross-Reference

> AMP Compliance Verification (`ID-5.2`, `CA-7 partial`) periodically audits identity-platform configuration, PAM tool settings, and account-management procedures against what this plan documents. It surfaces drift between the written policy and what is actually implemented. In other words, it keeps the platform honest against this document, but it does not belong inside it. Don't restate its findings here, but point to where they are tracked.

**AMP-to-Configuration Reconciliation record location:** `[where the variance report from ID-5.2.1 is tracked or stored]`

**Open compliance findings tracker:** `[where findings from ID-5.2.2, and their remediation or escalation status, are tracked]`

---

## Approval

> Per AMP Review and Approval (`ID-5.1.2`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[stakeholders across the Identity focus area whose determinations this plan consolidates]`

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
- A product substitution recorded in the Security Implementation Plan, for any product this document names
