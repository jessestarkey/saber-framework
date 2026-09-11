# Account Management Plan (AMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Account Management Plan per the SABER framework (`saber-framework` repo, `ID-5.1`) — the Identity domain's governing plan-type deliverable. Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management each hand their determinations, criteria, and procedures to this single document rather than leaving them scattered across their own outcomes; this template's four capability sections (below) are exactly the AMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`, carried over item for item. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **What this document is, and is not:**
> - **Not the Security Policy Framework (`GV-1.1`).** The two are a disjoint-by-layer pair, not duplicates: `GV-1.1` issues the family-level `AC-1` *policy*; this plan operationalizes its *procedures* — the actual proofing, credentialing, authentication, lifecycle, elevation, and access-review determinations. Don't restate the Security Policy Framework's policy statement here, and don't expect this plan to stand alone without it — it's the procedures half of a pairing that needs both halves to satisfy `AC-1` in full.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which authenticator types are approved, what a rotation cadence is, which roles a tier model assigns — not the specific vendor, product, or PAM tool that enforces it. Stay as tool-agnostic here as the SADD is: AMP Compliance Verification (`ID-5.2`) reconciles this plan against "the identity platform's and PAM tool's actual configuration state" precisely because this document and that configuration are two different things, one written and one running. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Identity domain outcome narratives are written at a higher level and point here for configuration specifics rather than restating them — "see AMP `ID-4`: Privileged Access Management for the full GBAC role list," not a second copy of the role list. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `AC-1 (partial)` (`ID-5.1`) — this plan operationalizes the account-management slice of the access-control policy-and-procedures requirement, paired disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same control, the same split `CMP`/`CM-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and the Media Protection Policy/`MP-1` each hold with their own family. `AC-1` has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity. A second, related outcome — AMP Compliance Verification (`ID-5.2`) — holds `CA-7 (partial)` for periodically reconciling this plan against live identity-platform and PAM tool configuration; that outcome is cross-referenced in Compliance Verification Cross-Reference, below, rather than restated here, since it verifies this plan rather than being part of it.
>
> **A note on citation granularity.** The SADD, Security Implementation Plan, and SSP all cite at the outcome level (`ID-1.1`, not `ID-1.1.6`) because their own reusable unit — the design/implementation/status record — is the outcome. This document's reusable unit is different: each item below traces to one specific *activity*, cited at that granularity rather than its parent outcome's. Most items trace to an activity whose own Description explicitly directs its determination "into the AMP" by name — three of the items in `ID-1` below (`ID-1.1.1`, `ID-1.1.4`, `ID-1.1.6`) come from the same outcome, Identity Proofing and Enrollment, for exactly that reason. A handful of items, flagged individually where they occur, are included on the AMP Document Outline's own consolidation judgment rather than an explicit instruction in the cited activity's own text — the activity is still the most specific correct source for the item, just not one that names the AMP by name. The outline in `SABER-ARTIFACT-INVENTORY.md` still shows the full capability → outcome → activity structure if you need to trace an item back to its parent outcome; this template flattens that to capability → activity, since the outcome layer added nesting without adding information a reader needed here.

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

`[One paragraph: this AMP consolidates the identity assurance-level criteria, authenticator and session policy, service-account and non-person-entity identity procedures, non-person entity and OT credential-rotation procedures, and privileged-elevation eligibility and emergency-access procedures produced across the Identity domain's four capabilities (ID-1 through ID-4) into a single governing document for [program name], giving proofing, credentialing, authentication, lifecycle, elevation, and access-review activities one referenceable source.]`

**Note on section identity:** the four capability sections below (`ID-1` through `ID-4`) are the AMP Document Outline's own four capability branches (`SABER-ARTIFACT-INVENTORY.md`), carried over by capability code. Each activity heading beneath a capability names its own framework ID directly — this template doesn't show the outcome each activity belongs to as a separate heading, since that layer of nesting wasn't adding information a reader filling in the plan needed. The other sections in this template — Purpose and Scope above, and Compliance Verification Cross-Reference, Approval, and Periodic Review and Revision below — are this template's own front and back matter, not part of the outline, and carry no code for the same reason.

---

## `ID-1`: Identity Platform and Management

> Eight items. Each traces to a specific activity, cited at activity granularity per the note above, so a reader can pull the activity's own Description and its parent outcome's NIST Control Mapping, Deployment Type, and Affected Components fields from the SADD or the framework itself rather than this plan re-deriving them.

### `ID-1.1.1`: Identity Assurance Level Determination

`[List each identity population the program manages and the Identity Assurance Level (IAL1, IAL2, or IAL3) assigned to it, per NIST SP 800-63. For each population, state the basis for that level — specifically, the consequence of an identity-proofing failure for that population — so the assigned level is traceable to a risk determination rather than a default choice.]`

### `ID-1.1.4`: Contractor and Foreign National Identifier Marking

`[Define the set of status categories the program must be able to distinguish on an identifier — at minimum contractor, foreign national, and non-organizational user — and the marking convention used to encode each one (e.g., a naming suffix, an attribute field, or a flag in the authoritative source). State the point in the identity-binding process at which the marking is applied.]`

### `ID-1.1.6`: Re-Proofing Triggers

`[List the specific events and time-based conditions that require an identity to be re-proofed, such as a role change, an elevation to a higher access-sensitivity tier, or a credential lifecycle milestone (e.g., renewal or reissuance). Each trigger should be stated as a concrete, detectable condition, not a general category.]`

### `ID-1.2.1`: External PKI Trust Chain Management

> Included on judgment, not by an explicit AMP citation in the framework — and flagged as debatable (a maintained trust list vs. a decided standard). See the AMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`.

`[List the external certificate authorities and cross-certification paths the program trusts for validating externally issued credentials, such as the Federal PKI bridge or specific partner-agency roots. State what makes a CA or path eligible for inclusion and who approves additions or removals to the trusted set.]`

### `ID-1.5.4`: Tier 0 and Local Administrator Credential Rotation

`[State the rotation cadence for each tier 0 credential type: the krbtgt key (rotated twice, with at least one full replication interval between the two rotations), directory/connector/certificate-authority service-account credentials (on a defined recurring cadence), and local administrator passwords (randomized to a unique value per host and retrieved from a protected store). Give the actual cadence for each, not just that rotation occurs.]`

### `ID-1.7.1`: Entitlement Management

> Included on judgment, not by an explicit AMP citation in the framework.

`[Define the catalog of entitlements the program manages — access packages, resource roles, and group memberships — as governable, assignable units rather than raw permissions. State how entitlements are structured and named so they can be requested, approved, and reviewed as discrete items.]`

### `ID-1.8.3`: Orphaned and Dormant Account Remediation

`[State the inactivity threshold (e.g., number of days with no sign-in or no valid owner) beyond which an account is classified as dormant, and the cadence at which accounts are checked against that threshold. Give the specific numeric values used, not just that a threshold exists.]`

### `ID-1.9.1`: Access Review Scope and Objectives

`[For each access review campaign, define the identities, entitlements, and resources it covers and what a completed review is meant to certify (e.g., continued need for access, correctness of role assignment, removal of unused entitlements). State the scope boundaries precisely enough that reviewers know what falls inside and outside the campaign.]`

---

## `ID-2`: User Identity Protection

> Twelve items.

### `ID-2.1.1`: Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2)

`[State that PIV, CAC, and FIDO2/WebAuthn are the program's mandated, primary authentication mechanisms. Identify which authenticator type applies to which population (e.g., PIV/CAC for DoD personnel, FIDO2/WebAuthn where PIV/CAC issuance isn't available).]`

### `ID-2.1.2`: Assurance-Level-to-Resource-Sensitivity Mapping

`[For each resource-sensitivity tier, state the required Authenticator Assurance Level (AAL1, AAL2, or AAL3) and the specific phishing-resistant authenticator strength needed to access it. Base each mapping on the consequence of an authentication failure at that tier, determined independently — not derived from the identity assurance level assigned in ID-1.1.1.]`

### `ID-2.1.4`: Fallback/Step-Up Authenticator Policy

`[Define the conditions under which a weaker fallback authenticator may substitute for the primary phishing-resistant authenticator, and the conditions that require a stronger step-up authenticator before a sensitive action is permitted. State both directions of the policy as specific triggers, not general statements of intent.]`

### `ID-2.1.5`: Password Security

`[State the password composition rules, the requirement to screen candidate passwords against breached-password lists, and the lifecycle requirements (e.g., rotation, reuse limits) that apply per NIST SP 800-63B. Frame these as the requirements governing the residual cases where a password serves as a fallback authenticator, not as the primary mechanism.]`

### `ID-2.1.6`: OT/Legacy Authentication Compensating Controls

`[List the compensating controls used for legacy and OT systems that cannot support phishing-resistant authentication — such as gateway-mediated authentication, network-enforced access restrictions, and monitored shared-credential handling — and state which control applies to which class of system. Specify how each control substitutes for the missing phishing resistance.]`

### `ID-2.2.3`: PIV-Denied and Degraded-Connectivity Fallback

`[Define the fallback authentication procedure used when PIV/CAC issuance or validation infrastructure is unavailable, or when connectivity to revocation services is degraded. State the conditions that trigger the fallback and any restrictions or compensating measures (e.g., reduced access scope, additional monitoring) applied while it's in effect.]`

### `ID-2.3.1`: SSO Planning

`[State which federation protocols (SAML, OIDC, or both) the program uses, the strategy for onboarding applications into SSO (e.g., prioritization criteria, phased rollout), and the scope of session sharing across federated applications. Each of the three elements should be stated as a concrete decision, not a description of SSO in general.]`

### `ID-2.4.1`: Default Permissions

`[Define the minimal baseline set of permissions every non-privileged identity receives automatically, before any role is assigned. State the specific permissions included in that baseline and confirm they represent least privilege — i.e., the minimum needed for a new identity to function, nothing more.]`

### `ID-2.4.2`–`ID-2.4.4`: Non-Privileged Role Catalog / GBAC Baseline

`[Catalog the identity platform's built-in non-privileged roles the program uses, list any custom non-privileged roles created to cover needs the built-in roles don't address, and define the group-based access control baseline that maps both sets of roles to the resources they grant access to. State the actual roles and group-to-resource mappings, not just that a catalog exists.]`

### `ID-2.5.2`: Adaptive, Risk-Based Access Policy Definition

`[Define the risk-based access policies the adaptive access engine enforces: the specific risk thresholds, the signal combinations evaluated, and the resource-sensitivity conditions, each mapped to an outcome of allow, deny, or step-up authentication. State the actual thresholds and signal-to-outcome mappings used.]`

### `ID-2.6.1`: Session Risk Scoring

`[Define the inputs used to compute a session's continuous risk score — identity threat signals, device posture, and behavioral or location changes — and the thresholds at which a score changes the session's access outcome. State the inputs and thresholds themselves, not the resulting scores of any particular session.]`

### `ID-2.6.5`: Session and Token Lifetime Policy

`[State the maximum session lifetime, the idle-timeout value, and the token and refresh-token rotation requirements that apply to both direct platform sessions and SSO-established sessions. Give the actual time values for each, and note where the values differ between direct and SSO sessions.]`

---

## `ID-3`: Non-Person Entity Identity Protection

> Eight items.

### `ID-3.2.1`: Service Account Creation

`[Define the governed request-and-approval process used to provision service accounts, including the requirement that each account have a named owner, a defined purpose, and a lifecycle tied to that purpose. State who approves requests and what information must be captured at creation.]`

### `ID-3.3.1`: Agent Identity Registration

`[Define the process for provisioning each AI agent as its own governed non-person identity — never a person account or a shared generic service account — and the information captured at registration: owning team, purpose, underlying model, and the specific tools and data sources the agent is authorized to reach. State what triggers deregistration or review of an agent identity.]`

### `ID-3.3.8`: Agentic Session Timeout and Forced Termination

`[State the maximum session duration for each agentic deployment and the threshold at which an in-progress action sequence is considered to be approaching a prohibited-action boundary, triggering suspension and an alert to the ISSO. Give the actual duration limits and boundary-approach thresholds used, not just that limits exist.]`

### `ID-3.4.2`: Client Application Certificate Trust

> Flagged as debatable (a maintained trust list vs. a decided standard) — see the AMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`.

`[Define the trust anchors and the specific set of client certificates each service is configured to accept, so that only approved client applications can authenticate to it. State how a client certificate becomes approved and added to that set.]`

### `ID-3.6.2`: Automated Secret Rotation

`[State the rotation cadence for vaulted non-person-entity secrets, and confirm that rotation also occurs on demand after suspected exposure, with both the stored credential and its consumers updated automatically. Give the actual cadence used.]`

### `ID-3.6.3`: Developer Workflow for Secrets

`[Define the developer workflow that keeps secrets out of code: pre-commit scanning hooks that block commits containing secrets, local retrieval of secrets from the vault instead of local files, and guardrails that eliminate any need to hardcode a secret. State which tools enforce each part of the workflow.]`

### `ID-3.7.4`: Constrained-Device Certificate Lifecycle Management

`[Define the constrained certificate lifecycle used for OT and legacy devices that support lightweight certificates but not full enterprise PKI: the validity period, the simplified enrollment method, and the renewal approach tied to maintenance windows. State how issuance is coordinated with the Data domain's key management.]`

### `ID-3.7.5`: Credential Rotation via Maintenance Windows

`[State that rotation of remediated credentials, gateway credentials, and constrained certificates for OT devices is scheduled to align with planned maintenance windows rather than run on a continuous cadence, and give the actual schedule or frequency used. Note which credential types this window-based approach applies to.]`

---

## `ID-4`: Privileged Access Management

> Seven items.

### `ID-4.1.1`–`ID-4.1.3`: Privileged Role Catalog / GBAC Baseline

`[Catalog the identity platform's built-in privileged roles the program uses, list any custom privileged roles created for administrative needs the built-in roles don't cover, and define the group-based access control baseline that maps both role sets to the resources they administer. State the actual roles and group-to-resource mappings used.]`

### `ID-4.2.1`: Administrative Tier Model Definition

`[Define the program's administrative tier model, assigning every system, service, and privileged role to a tier by blast radius: tier 0 for identity and directory control planes, tier 1 for servers and enterprise applications, and tier 2 for end-user workstations and devices. List which specific systems and roles fall into each tier.]`

### `ID-4.3.2`: Time-Bound Role Eligibility Configuration

`[State which identities are eligible to activate which privileged roles in the PAM tool, and the maximum activation duration permitted for each role. Give the actual eligibility mappings and duration limits, not just that time-bound activation is configured.]`

### `ID-4.5.1`: Maintenance Window Scheduling and Change Coordination

> Flagged as debatable (a recurring cadence vs. a living calendar of actual windows) — see the AMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`.

`[Define the recurring schedule of maintenance windows for OT and legacy systems, and state how each window is coordinated with the change-management process and with the device-credential rotation that occurs during the same window. Give the actual schedule (frequency and timing), not just that windows exist.]`

### `ID-4.5.5`: Window Extension and Escalation Process

`[Define the re-approval path required when maintenance runs past its scheduled window: who must approve an extension or escalation before access continues. State that access does not silently continue past the window without this explicit approval.]`

### `ID-4.6.5`: Emergency Account Testing and Maintenance Procedures

`[State the cadence at which each emergency (break-glass) account and its documented procedure is exercised to confirm the credentials still work and the path is executable. State that credentials are rotated after every real or test use, and give the actual test frequency used.]`

### `ID-4.7.1`: Vendor Support Access Approval

`[Define the approval policy for vendor support access: that each engagement must be tied to a specific, open support case and routed to an authorized sponsor or approver, who determines the vendor engineer's eligibility, the systems in scope, and the time bound of the access. State who holds sponsor/approver authority and what criteria they apply.]`

---

## Compliance Verification Cross-Reference

> AMP Compliance Verification (`ID-5.2`, `CA-7 partial`) periodically audits identity-platform configuration, PAM tool settings, and account-management procedures against what this plan documents, surfacing drift between the written policy and what is actually implemented. It keeps the platform honest against this document; it does not belong inside this document. Don't restate its findings here — point to where they're tracked.

**AMP-to-Configuration Reconciliation record location:** `[where the variance report from ID-5.2.1 is tracked/stored]`

**Open compliance findings tracker:** `[where findings from ID-5.2.2, and their remediation or escalation status, are tracked]`

---

## Approval

> Per AMP Review and Approval (`ID-5.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the domain's four capabilities whose determinations this plan consolidates]`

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
