# Account Management Plan (AMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Account Management Plan per the SABER framework (`saber-framework` repo, `ID-5.1`) — the Identity domain's governing plan-type deliverable. Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management each hand their determinations, criteria, and procedures to this single document rather than leaving them scattered across their own outcomes; this template's four capability sections (below) are exactly the AMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`, carried over item for item. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **What this document is, and is not:**
> - **Not the Security Policy Framework (`GV-1.1`).** The two are a disjoint-by-layer pair, not duplicates: `GV-1.1` issues the family-level `AC-1` *policy*; this plan operationalizes its *procedures* — the actual proofing, credentialing, authentication, lifecycle, elevation, and access-review determinations. Don't restate the Security Policy Framework's policy statement here, and don't expect this plan to stand alone without it — it's the procedures half of a pairing that needs both halves to satisfy `AC-1` in full.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which authenticator types are approved, what a rotation cadence is, which roles a tier model assigns — not the specific vendor, product, or PAM tool that enforces it. Stay as tool-agnostic here as the SADD is: AMP Compliance Verification (`ID-5.2`) reconciles this plan against "the identity platform's and PAM tool's actual configuration state" precisely because this document and that configuration are two different things, one written and one running. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Identity domain outcome narratives are written at a higher level and point here for configuration specifics rather than restating them — "see AMP Section 5: Privileged Access Management for the full GBAC role list," not a second copy of the role list. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `AC-1 (partial)` (`ID-5.1`) — this plan operationalizes the account-management slice of the access-control policy-and-procedures requirement, paired disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same control, the same split `CMP`/`CM-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and the Media Protection Policy/`MP-1` each hold with their own family. `AC-1` has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity. A second, related outcome — AMP Compliance Verification (`ID-5.2`) — holds `CA-7 (partial)` for periodically reconciling this plan against live identity-platform and PAM tool configuration; that outcome is cross-referenced in Section 6 rather than restated here, since it verifies this plan rather than being part of it.
>
> **A note on citation granularity.** The SADD, Security Implementation Plan, and SSP all cite at the outcome level (`ID-1.1`, not `ID-1.1.6`) because their own reusable unit — the design/implementation/status record — is the outcome. This document's reusable unit is different: each item in Sections 2 through 5 traces to one specific *activity*, cited at that granularity rather than its parent outcome's. Most items trace to an activity whose own Description explicitly directs its determination "into the AMP" by name — `ID-1.1: Identity Proofing and Enrollment` alone contributes three such items below (`ID-1.1.1`, `ID-1.1.4`, `ID-1.1.6`). A handful of items, flagged individually where they occur, are included on the AMP Document Outline's own consolidation judgment rather than an explicit instruction in the cited activity's own text — the activity is still the most specific correct source for the item, just not one that names the AMP by name.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| AMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Identity domain ISSE / PMO ISSE, with identity platform and PAM tool engineering leads]` |
| Approved By | `[the accountable authority per ID-5.1.2 — see Section 7]` |
| Source SADD Version | `[the SADD version whose Identity domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Section 8. This is a One-Time issuance (`ID-5.1.1`) kept current by Periodic Review and Revision (`ID-5.1.3`) thereafter, not a document rewritten from scratch each cycle.

---

## 1. Purpose and Scope

`[One paragraph: this AMP consolidates the identity assurance-level criteria, authenticator and session policy, service-account and non-person-entity identity procedures, non-person entity and OT credential-rotation procedures, and privileged-elevation eligibility and emergency-access procedures produced across the Identity domain's four capabilities (ID-1 through ID-4) into a single governing document for [program name], giving proofing, credentialing, authentication, lifecycle, elevation, and access-review activities one referenceable source.]`

**Note on section numbering:** Sections 2 through 5 below are the AMP Document Outline's own Section 1 through Section 4 (`SABER-ARTIFACT-INVENTORY.md`), renumbered here only to leave room for this template's front matter — the outline's own capability-based grouping and item order are otherwise unchanged.

---

## 2. Identity Platform and Management `[ID-1]`

> Seven items, grouped under the five outcomes they trace to. Each traces to a specific activity, cited at activity granularity per the note above, so a reader can pull the activity's own Description and its parent outcome's NIST Control Mapping, Deployment Type, and Affected Components fields from the SADD or the framework itself rather than this plan re-deriving them.

### `ID-1.1`: Identity Proofing and Enrollment

#### Identity Assurance Level (IAL) Determination Criteria — `[ID-1.1.1: Identity Assurance Level Determination]`

`[The IAL (IAL1/IAL2/IAL3) required for each identity population, derived from the consequence of an identity-proofing failure for that population, per the digital identity risk assessment NIST SP 800-63 prescribes.]`

#### Status Taxonomy and Marking Convention — `[ID-1.1.4: Contractor and Foreign National Identifier Marking]`

`[The status characteristics the program must distinguish — contractor, foreign national, non-organizational user among them — and the marking convention applied at the moment an identity is bound to the authoritative source.]`

#### Re-Proofing Trigger Conditions — `[ID-1.1.6: Re-Proofing Triggers]`

`[The events and time-based conditions — role change, elevation of access sensitivity, credential lifecycle milestones — that trigger re-proofing of an identity.]`

### `ID-1.2`: External PKI Trust and Sponsorship

#### External Certificate Authority / Cross-Certification Trust List — `[ID-1.2.1: External PKI Trust Chain Management]`

> `ID-1.2.1`'s own Description does not direct this list into the AMP by name — included on the outline's consolidation judgment, per the note above. It's also the narrower of two related activities: validating a credential against this list and checking its revocation status is `ID-1.2.2: External Credential Validation and Revocation Checking`'s separate scope, not this one's — kept out of the guidance below for that reason.

`[The external certificate authorities and cross-certification paths the program accepts — including the Federal PKI bridge and partner-agency roots.]`

### `ID-1.5`: Directory and Tier 0 Infrastructure Hardening

#### Tier 0/Local Administrator Credential Rotation Cadences — `[ID-1.5.4: Tier 0 and Local Administrator Credential Rotation]`

`[The rotation cadence for tier 0 credentials: the directory's krbtgt key (rotated twice, at least one full replication interval apart), directory/connector/certificate-authority service-account credentials, and every host's local administrator password (randomized to a unique value retrieved from a protected store).]`

### `ID-1.7`: Identities and Entitlements Lifecycle

#### Entitlement Catalog — `[ID-1.7.1: Entitlement Management]`

> `ID-1.7.1`'s own Description does not direct this catalog into the AMP by name — included on the outline's consolidation judgment, per the note above.

`[The catalog of entitlements — access packages, resource roles, and group memberships — that identities can hold, bundling raw permissions into governable, assignable units.]`

### `ID-1.9`: Access Reviews

#### Access Review Scope and Objectives Record — `[ID-1.9.1: Access Review Scope and Objectives]`

`[Which identities, entitlements, and resources each access review campaign covers, and what the review is intended to certify.]`

---

## 3. User Identity Protection `[ID-2]`

> Eleven items, grouped under the six outcomes they trace to.

### `ID-2.1`: User Authentication Controls

#### Approved Authenticator Types and Permitted Use Record — `[ID-2.1.1: Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2)]`

`[The phishing-resistant authenticator types (PIV, CAC, FIDO2/WebAuthn) selected and mandated as the program's primary authentication mechanism, and their permitted use.]`

#### AAL-to-Resource-Sensitivity Mapping — `[ID-2.1.2: Assurance-Level-to-Resource-Sensitivity Mapping]`

`[The authenticator assurance level (AAL1/AAL2/AAL3) and phishing-resistant authenticator strength each resource-sensitivity tier requires at access time, determined from the consequence of an authentication failure at that tier — its own risk assessment, not derived from the IAL. Record this pairing together with the IAL determination above so the mapping for each population is explicit, both sitting beneath the AO-tailored, DoD/STIG-derived baseline rather than SP 800-63 alone.]`

#### Fallback/Step-Up Authenticator Policy — `[ID-2.1.4: Fallback/Step-Up Authenticator Policy]`

`[The policy governing when a weaker fallback authenticator may substitute for the primary phishing-resistant authenticator, and when a stronger step-up authenticator is required for sensitive actions.]`

#### Password Security Requirements — `[ID-2.1.5: Password Security]`

`[Password composition, breached-password-list screening, and lifecycle requirements per NIST SP 800-63B, for the residual cases where a password must serve as a fallback authenticator.]`

#### OT/Legacy Authentication Compensating Controls Document — `[ID-2.1.6: OT/Legacy Authentication Compensating Controls]`

`[Compensating authentication controls — gateway-mediated authentication, network-enforced access restrictions, monitored shared-credential handling — for legacy and OT systems that cannot support phishing-resistant authenticators.]`

### `ID-2.2`: Credential Management

#### PIV-Denied and Degraded-Connectivity Fallback Procedures — `[ID-2.2.3: PIV-Denied and Degraded-Connectivity Fallback]`

`[Fallback authentication procedures for when PIV/CAC issuance or validation infrastructure is unavailable, or connectivity to revocation services is degraded.]`

### `ID-2.3`: Single Sign on (SSO)

#### SSO Federation Plan — `[ID-2.3.1: SSO Planning]`

`[The federation protocol(s) selected (SAML/OIDC), the application onboarding strategy, and the session-sharing scope for single sign-on.]`

### `ID-2.4`: Non-Privileged Access Control

#### Default Permissions Baseline — `[ID-2.4.1: Default Permissions]`

`[The minimal baseline set of permissions every non-privileged identity receives by default before any role is assigned, held to least privilege.]`

### `ID-2.5`: Adaptive, Risk-Based Access Control

#### Adaptive Risk-Based Access Policy — `[ID-2.5.2: Adaptive, Risk-Based Access Policy Definition]`

`[The risk-based access policies the adaptive access engine enforces — the risk thresholds, signal combinations, and resource-sensitivity conditions that map to an allow, deny, or step-up-authentication outcome.]`

### `ID-2.6`: Continuous Authentication

#### Session Risk Scoring Inputs/Thresholds Record — `[ID-2.6.1: Session Risk Scoring]`

`[The inputs (identity threat signals, device posture, behavioral and location changes) and thresholds behind the per-session risk score continuously computed for already-active sessions.]`

#### Session and Token Lifetime Policy — `[ID-2.6.5: Session and Token Lifetime Policy]`

`[The maximum session lifetime, idle-timeout, and token/refresh-token rotation requirements governing both direct platform sessions and SSO-established sessions.]`

---

## 4. Non-Person Entity Identity Protection `[ID-3]`

> Ten items, grouped under the five outcomes they trace to.

### `ID-3.2`: Application and Service Account Identities

#### Service Account Provisioning Process Record — `[ID-3.2.1: Service Account Creation]`

`[The governed request-and-approval process through which service accounts are provisioned — each with a named owner, a defined purpose, and a lifecycle bound to that purpose, never ad hoc.]`

### `ID-3.3`: AI Agent Identities

#### Agent Identity Registration Process — `[ID-3.3.1: Agent Identity Registration]`

`[The process by which each AI agent is provisioned as its own governed non-person identity — never a person account or shared generic service account — recording its owning team, purpose, underlying model, and the tools and data sources it is authorized to reach.]`

#### External Tool-Provider Registry — `[ID-3.3.3: External Tool-Provider Registration and Approval]`

> `ID-3.3.3`'s own Description does not direct this registry into the AMP by name — included on the outline's consolidation judgment, per the note above.

`[The registry of external, dynamically-discovered tool-providing servers vetted and admitted into an agent's reachable set.]`

#### Tool-Provider Catalog Baseline — `[ID-3.3.5: Tool-Provider Catalog Drift Detection]`

> `ID-3.3.5`'s own Description does not direct this baseline into the AMP by name — included on the outline's consolidation judgment, per the note above.

`[The hash/signed baseline of an admitted tool-provider server's declared tool catalog, names, descriptions, and parameter schemas, recorded at approval time and compared against what the server presents on each connection.]`

### `ID-3.4`: Server and Services Authentication

#### Client Application Certificate Trust Configuration — `[ID-3.4.2: Client Application Certificate Trust]`

`[The trust anchors and client certificates each service is configured to accept, so that only approved client applications can authenticate to it.]`

### `ID-3.6`: Secrets and Credentials Protection

#### Developer Workflow for Secrets — `[ID-3.6.3: Developer Workflow for Secrets]`

`[The developer workflow that keeps secrets out of code from the start — pre-commit scanning hooks, local secret retrieval from the vault instead of local files, and guardrails removing any need to hardcode a secret.]`

#### Secret Rotation Cadence Record — `[ID-3.6.2: Automated Secret Rotation]`

`[The defined cadence for automatic rotation of vaulted non-person-entity secrets, and the on-demand rotation trigger after suspected exposure.]`

### `ID-3.7`: OT/Legacy Device Identity Controls

#### Remediated OT/Legacy Devices and Exceptions Record — `[ID-3.7.1: Default Credential Remediation]`

`[The inventory of OT and legacy devices that shipped with vendor-default or well-known credentials, which have been remediated to a unique managed credential, and any that cannot be changed and why.]`

#### Constrained-Device Certificate Lifecycle Record — `[ID-3.7.4: Constrained-Device Certificate Lifecycle Management]`

`[The adapted certificate lifecycle — longer validity, simplified enrollment, maintenance-window renewal — for OT and legacy devices that can support lightweight certificates but not the full enterprise PKI lifecycle, coordinated with the Data domain's key management.]`

#### OT Credential Rotation Schedule — `[ID-3.7.5: Credential Rotation via Maintenance Windows]`

`[The schedule aligning rotation of remediated OT credentials, gateway credentials, and constrained certificates with planned maintenance windows rather than a continuous cadence.]`

---

## 5. Privileged Access Management `[ID-4]`

> Eight items, grouped under the six outcomes they trace to.

### `ID-4.1`: Privileged Access Control

#### Privileged Role Catalog / GBAC Baseline — `[ID-4.1.1: Platform-Defined Privileged Roles; ID-4.1.2: Custom Privileged Roles; ID-4.1.3: Privileged Group Access Control (GBAC) Baseline]`

> None of these three activities' own Description fields direct their output into the AMP by name — this item, like the four others flagged elsewhere in this template (Sections 2 and 4), is included on the outline's consolidation judgment rather than an explicit "document this in the AMP" instruction. Flagged here rather than silently treated as equally sourced.

`[The platform-provided privileged roles the identity platform ships (ID-4.1.1), the custom privileged roles built to cover administrative needs those don't reach (ID-4.1.2), and the group-based access control baseline binding those roles to the resources they administer (ID-4.1.3) — the authoritative role set Just in Time Access later activates rather than redefines.]`

### `ID-4.2`: Privileged Access Workstations and Administrative Tiering

#### Administrative Tier Model and Tier Assignments — `[ID-4.2.1: Administrative Tier Model Definition]`

`[The program's administrative tier model, assigning every system, service, and privileged role to a tier by the blast radius of what it controls — identity/directory control planes at tier 0, servers and enterprise applications at tier 1, end-user workstations and devices at tier 2.]`

### `ID-4.3`: Just in Time Access

#### Time-Bound Role Eligibility and Duration Policy — `[ID-4.3.2: Time-Bound Role Eligibility Configuration]`

`[Which identities are eligible to activate which privileged roles in the PAM tool, and the maximum activation duration each role permits.]`

### `ID-4.5`: OT/Legacy Scheduled Maintenance-Window Access

#### Maintenance Window Schedule — `[ID-4.5.1: Maintenance Window Scheduling and Change Coordination]`

`[The recurring schedule of maintenance windows for OT and legacy systems, coordinated with the change-management process and with the device-credential rotation that rides the same windows.]`

#### Window Extension and Escalation Process Document — `[ID-4.5.5: Window Extension and Escalation Process]`

`[The re-approval path for maintenance that legitimately runs past its scheduled window — an explicit extension approval or escalation, not a silent continuation of access.]`

### `ID-4.6`: Emergency Access

#### Emergency Account Custody and Retrieval Procedures — `[ID-4.6.1: Emergency Access Account Creation]`

`[The minimal set of break-glass emergency accounts, each with its purpose, custodians, sealed split-knowledge/out-of-band custody arrangement, and retrieval procedure — a path that does not depend on the primary identity platform.]`

#### Emergency Access Test Cadence and Results Record — `[ID-4.6.5: Emergency Account Testing and Maintenance Procedures]`

`[The cadence on which each emergency account and its break-glass procedure is exercised to confirm the credentials function and the path is executable, and the results of each test — including the mandatory credential rotation after every real or test use.]`

### `ID-4.7`: Access Process for Third-Party Support

#### Vendor Support Access Policy — `[ID-4.7.1: Vendor Support Access Approval]`

`[The requirement that each vendor support engagement be requested against a specific, open support case and routed to an authorized sponsor or approver, who determines the vendor engineer's eligibility, the systems in scope, and the time bound of the access.]`

---

## 6. Compliance Verification Cross-Reference

> AMP Compliance Verification (`ID-5.2`, `CA-7 partial`) periodically audits identity-platform configuration, PAM tool settings, and account-management procedures against what this plan documents, surfacing drift between the written policy and what is actually implemented. It keeps the platform honest against this document; it does not belong inside this document. Don't restate its findings here — point to where they're tracked.

**AMP-to-Configuration Reconciliation record location:** `[where the variance report from ID-5.2.1 is tracked/stored]`

**Open compliance findings tracker:** `[where findings from ID-5.2.2, and their remediation or escalation status, are tracked]`

---

## 7. Approval

> Per AMP Review and Approval (`ID-5.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the domain's four capabilities whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## 8. Periodic Review and Revision

> Per AMP Periodic Review and Revision (`ID-5.1.3`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the identity platform
- A change to account-management procedures
- A change to a governing requirement
- A material finding from AMP Compliance Verification (`ID-5.2`) that the reconciliation process (Section 6) cannot close without a plan update
