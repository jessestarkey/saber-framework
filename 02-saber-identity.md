# ID: Identity

Identity establishes and verifies the digital identities of the people, workloads, and devices that operate across the program's environment, and it treats that verification as a security perimeter rather than a routine administrative function. Attackers frequently pursue identity as the shortest path to compromise, so the domain invests in proofing, credentialing, and continuous validation rather than a single authentication event. Its scope runs across five areas: the identity platform and its management, protection for human users, protection for non-person entities such as workloads and service accounts, privileged access management, and the account management planning that ties the other four together. Person-entity controls span phishing-resistant authenticators, single sign-on, and adaptive, risk-based, and continuous authentication, while non-person controls address cloud workload identities, service accounts, and the detection and protection of secrets. Privileged access management adds just-in-time elevation, emergency access, and governed third-party support paths for the accounts that carry the most risk. The domain also reaches into physical and logical access convergence and OT and legacy device identity, so that identity assurance holds consistently across cyber-physical as well as conventional systems. Account management planning closes the domain by consolidating the proofing, credentialing, lifecycle, elevation, and access-review determinations the other four areas produce into the Account Management Plan (AMP), the single authoritative document each of them defers to.

## ID-1: Identity Platform and Management

Identity Platform and Management establishes the authoritative foundation every other identity control depends on: proofing and enrolling identities against an authoritative source, extending that trust to externally issued PKI credentials and partner identity providers, and consolidating both onto a centralized platform that it then actively defends, hardening the platform's configuration and the directory and certificate infrastructure beneath it and governing which third-party applications may reach the identities it holds. From there it treats identity as a continuous obligation rather than a one-time provisioning event: synchronizing and deprovisioning against the authoritative source, remediating orphaned and duplicate accounts, managing and right-sizing entitlements through governed workflows, recertifying that access through periodic reviews, and converging physical and logical access. The determinations these outcomes produce feed into the domain's Account Management Plan (AMP), governed separately as its own capability alongside the determinations the other Identity capabilities contribute.

### ID-1.1: Identity Proofing and Enrollment

**Description:** Identity Proofing and Enrollment establishes trustworthy identity at the moment a person or entity first enters the program, before any credential is issued or access is granted. It calibrates the required rigor of proofing to the sensitivity of what the identity will reach, verifies the subject through a sponsor or nomination and corroborating evidence, and binds the vetted identity to the program's authoritative source of record. Because trust decays as circumstances change, it also defines the conditions that force re-proofing so that assurance established at enrollment does not silently expire.

**NIST Control Mapping:**

- **IA-12 (full):** the outcome's overall satisfaction of the base proofing-and-verification requirement, delivered jointly by Identity Assurance Level Determination, Sponsor/Nomination and Identity Verification, and Binding to Authoritative Source.
- **IA-12(1) (full):** Sponsor/Nomination and Identity Verification makes an authorized sponsor or nomination a condition of the registration process, which is the whole of that enhancement.
- **IA-12(2) (partial):** narrows to the identity-evidence collection step of Sponsor/Nomination and Identity Verification.
- **IA-12(3) (partial):** narrows to the identity-evidence validation step of the same activity.
- **IA-4 (partial):** only the identifier-assignment portion of this outcome, Binding to Authoritative Source, exercises this control.
- **IA-4(4) (full):** the framework's only citation of this enhancement. It asks for individual identifiers to uniquely identify each individual by an organization-defined status characteristic, and Contractor and Foreign National Identifier Marking delivers exactly that for the contractor, foreign national, and non-organizational statuses the enhancement's own discussion names.
- **AC-2(1) (partial):** Provisioning-on-Enrollment Automation automates creation and enabling of the subject's baseline account the moment enrollment completes, but the broader account lifecycle (ongoing data-quality and deprovisioning hygiene, entitlement management, and recertification) is owned respectively by Account Lifecycle and Identity Data Quality, Identities and Entitlements Lifecycle, and Access Reviews.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** proofing and enrollment is a human process performed against the authoritative source of record wherever the program operates, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy device identity is addressed separately by OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection, which verifies devices at the network and gateway rather than through this outcome's human proofing and enrollment process.

**Affected Components:**

- **Identity Lifecycle and Governance:** the proofing, verification, and binding record this outcome produces is itself the lifecycle and governance data the sub-value names.

**Security Impact:** High, because every credential, entitlement, and access decision downstream inherits whatever trust is established at enrollment.

#### ID-1.1.1: Identity Assurance Level Determination

**Description:** Determine the Identity Assurance Level (IAL1, IAL2, or IAL3) required for each identity population from the consequences of an identity-proofing failure for that population, per the digital identity risk assessment NIST SP 800-63 prescribes, and document the determination criteria in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The IAL determined here answers how rigorously the program must prove who a subject is, a question SP 800-63 keeps separate from how strongly that subject must authenticate afterward. Assurance-Level-to-Resource-Sensitivity Mapping (User Identity Protection > User Authentication Controls) makes the AAL selection on its own risk assessment rather than deriving it from this determination, and the two values are recorded side by side in the AMP so a population may legitimately carry, for example, IAL2 with AAL3.

#### ID-1.1.2: Sponsor/Nomination and Identity Verification

**Description:** Verify each subject's claimed identity through an authorized sponsor or nomination together with corroborating evidence commensurate with the assigned assurance level.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

#### ID-1.1.3: Binding to Authoritative Source

**Description:** Bind each vetted identity to the program's authoritative system of record so that every downstream credential and entitlement derives from a single trusted anchor.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Tagged Automate because binding is expected to run as a system-driven, tool-enforced integration with the authoritative source rather than manual identity-record creation; if a given program implements this step manually, remove the tag and reclassify Control Type as Process. This activity establishes the initial anchor at enrollment; that anchor is kept current afterward by Authoritative Source Synchronization (Account Lifecycle and Identity Data Quality).

#### ID-1.1.4: Contractor and Foreign National Identifier Marking

**Description:** Mark each individual's identifier with the status characteristics the program must be able to distinguish, contractor, foreign national, and non-organizational user among them, at the moment the identity is bound to the authoritative source, and document the status taxonomy and its marking convention in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-4(4) (full) mapping. The marking is an attribute of the identifier carried on the authoritative record Binding to Authoritative Source establishes, not a parallel directory of statuses, so it propagates through Authoritative Source Synchronization (Account Lifecycle and Identity Data Quality) with every other attribute.

Its value is realized downstream rather than here: a reviewer performing Access Review Evaluations needs to know they are certifying a contractor's access rather than an employee's, External User Access Authorization Mapping (External PKI Trust and Sponsorship) scopes external users more conservatively on exactly this basis, and releasability and export-control decisions across the program turn on foreign-national status being an attribute a system can evaluate rather than something a human recalls.

A change in status is one of the conditions Re-Proofing Triggers defines, since a marking that is correct only on the day it was applied is worse than none.

#### ID-1.1.5: Provisioning-on-Enrollment Automation

**Description:** Automatically create and enable a subject's baseline account and access the moment enrollment (assurance determination, verification, and binding) completes, without waiting on manual account setup.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** On the joiner side this mirrors Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality): binding completing here triggers baseline account creation the same way a recorded termination there triggers automated removal. It provisions baseline access only; entitlements beyond that baseline are assigned through Identities and Entitlements Lifecycle and subsequently recertified by Access Reviews.

#### ID-1.1.6: Re-Proofing Triggers

**Description:** Define the events and time-based conditions (such as role change, elevation of access sensitivity, or credential lifecycle milestones) that trigger re-proofing of an identity, and document them in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Rated Level 1 (Mandatory) rather than Level 2 because sustained assurance is treated as inseparable from the initial proofing decision this outcome is rated High for; downgrade to Level 2 if a specific program's AO accepts static, one-time proofing without periodic re-verification. This activity defines trigger conditions only; when a trigger fires, re-proofing is executed by re-running Identity Assurance Level Determination, Sponsor/Nomination and Identity Verification, and Binding to Authoritative Source rather than through a separate execution activity.

### ID-1.2: External PKI Trust and Sponsorship

**Description:** External PKI Trust and Sponsorship extends the program's identity perimeter to people and credentials issued outside its own boundary, most commonly PIV/CAC and partner-agency certificates minted by a PKI the program does not operate, and assertions minted by a mission partner's own identity provider. It establishes which external certificate authorities and partner identity providers are trusted and how their credentials and assertions are validated and revocation-checked, then governs the process by which an external subject is admitted under a local sponsor, bound to a local identity record, mapped to constrained access, and reviewed and revoked as the relationship changes. The outcome exists so that trust in an externally issued credential is a deliberate, bounded decision rather than an implicit consequence of interoperability.

**NIST Control Mapping:**

- **IA-8 (full):** the outcome's broader satisfaction of non-organizational-user authentication across both PIV and non-PIV partner-agency credentials.
- **IA-8(1) (partial):** covers specifically the PIV/CAC federation case named in this outcome's description.
- **IA-8(2) (partial):** carried by External PKI Trust Chain Management and Partner Identity Provider Federation Trust Management, the two activities where the program documents and maintains the list of external issuers whose credentials and assertions it will accept; the compliance criteria those issuers are judged against derive from the phishing-resistant authenticator policy Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) sets rather than being defined here.
- **IA-8(4) (full):** the framework's only citation of this enhancement. Partner Identity Provider Federation Trust Management fixes the identity management profiles under which the program will interoperate with mission partners, which is the whole of what the enhancement asks, applied to the non-organizational users the IA-8 family governs. SSO Protocol Configuration Hardening (Single Sign on (SSO), User Identity Protection) pins comparable protocol settings for the program's own applications and organizational users, which falls outside this population and is mapped there under SI-10 instead.
- **IA-8(5) (full):** accepting and verifying federated or PKI credentials that meet a defined policy is exactly the pairing of External PKI Trust Chain Management, which sets the acceptable anchors and cross-certification paths including the Federal PKI bridge and partner-agency roots, with External Credential Validation and Revocation Checking, which performs the acceptance and verification.
- **IA-12(6) (full):** External User Sponsorship and Local Identity Binding accepts the external issuer's proofing rather than re-proofing the subject, which is the whole of that enhancement; the assurance level at which such proofing may be accepted is the one Identity Assurance Level Determination (Identity Proofing and Enrollment) establishes.
- **IA-5(2) (partial):** this outcome handles only the external-issuer side of PKI-based authentication (trust-chain construction to an external anchor and revocation checking against external OCSP/CRL infrastructure); the internally issued PIV/CAC side is addressed by Credential Status Checking (OCSP/CRL) under Credential Management, and its non-person-entity side by Certificate-Based Credentials under Application and Service Account Identities (Non-Person Entity Identity Protection), the three claims splitting by subject population and issuing authority.
- **AC-2 (partial):** only the external-user slice of account management lives here, and no AC-2 enhancement maps specifically to sponsored external-user accounts; the general account lifecycle and recertification machinery is owned by Account Lifecycle and Identity Data Quality and Access Reviews.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** external PKI trust and partner federation are established wherever the program's identity platform operates and can reach an external anchor or partner identity provider.
- **Air-Gapped/Isolated:** accepting an externally issued CAC/PIV or partner-agency credential inside an isolated enclave requires only that the external anchor and its cross-certification path be established locally and that revocation be checked against offline-distributed CRLs or locally cached status data, the same mechanisms Credential Management relies on for internally issued credentials there. Two activities narrow rather than the whole outcome being excluded: the live-OCSP portion of External Credential Validation and Revocation Checking falls away, and Partner Identity Provider Federation Trust Management does not apply at all, a runtime federation to a partner's identity provider requiring connectivity an isolated enclave does not have. Sponsorship, local binding, authorization mapping, and review all apply unchanged.
- **Cyber-Physical System (OT/ICS):** omitted. This outcome governs external human users rather than device identity, which OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection handles.

**Affected Components:**

- **PKI/Certificate Authority:** the trust anchors, cross-certification paths, and revocation infrastructure this outcome establishes and validates external credentials against.
- **External/Federated Trust:** the partner identity provider federation relationships this outcome establishes and governs.

**Security Impact:** High

#### ID-1.2.1: External PKI Trust Chain Management

**Description:** Establish and maintain the set of trusted external certificate authorities and cross-certification paths (such as the Federal PKI bridge or partner-agency roots) against which externally issued credentials are validated.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The trust store this activity maintains is the documented, reviewable list of accepted external authenticators that carries the outcome's IA-8(2) (partial) mapping, and it is the policy half of its IA-8(5) (full) mapping, deciding which federated and PKI credentials may be presented at all before External Credential Validation and Revocation Checking verifies any of them. In an Air-Gapped/Isolated deployment the anchors and cross-certification paths are established from offline-distributed trust material rather than retrieved over an external network, so the activity applies there unchanged in substance.

#### ID-1.2.2: External Credential Validation and Revocation Checking

**Description:** Validate externally issued credentials at authentication time by verifying the certificate path to a trusted anchor and confirming revocation status against the issuer's OCSP responder or CRL.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** For internally issued PIV/CAC, Credential Status Checking (OCSP/CRL) under Credential Management performs the equivalent revocation check; this activity does the same for externally issued credentials, the two differing only in whose revocation infrastructure is queried.

Together with External PKI Trust Chain Management it carries the outcome's IA-8(5) (full) mapping, this activity performing the acceptance and verification against the anchors that activity approves.

In an Air-Gapped/Isolated deployment the live-OCSP path is unavailable, so this activity narrows to path validation against the locally established external anchor plus offline-distributed CRLs or cached revocation data, under the same fallback PIV-Denied and Degraded-Connectivity Fallback (Credential Management) defines for internally issued credentials.

#### ID-1.2.3: Partner Identity Provider Federation Trust Management

**Description:** Establish each mission-partner federation trust by exchanging and pinning the partner identity provider's metadata, scheduling signing-certificate rollover ahead of expiry, transforming the claims the partner asserts into the program's own attribute namespace, and filtering out any claim a partner is not authorized to assert about its own subjects.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-8(4) (full) mapping and contributes to its IA-8(2) (partial) one, extending the list of accepted external issuers from certificate authorities to identity providers. It is a different trust relationship from the one External PKI Trust Chain Management establishes, and the difference matters: that activity decides whose certificates the program will validate, where this one decides whose assertions about a subject the program will believe. Claims filtering and namespace transformation are the load-bearing half. A partner identity provider permitted to assert a group or role claim that the program's own authorization model honors has been handed the ability to grant access inside the program to anyone it chooses, so a partner's claims are mapped into a namespace of the program's own and every claim outside the agreed set is dropped rather than passed through. Signing-certificate rollover is scheduled rather than reactive because an expired partner signing certificate breaks the trust at the moment of use and is the most common way a working federation stops working. The access an admitted partner subject then receives is scoped by External User Access Authorization Mapping under a local sponsor, exactly as it is for a subject arriving on an external certificate.

It does not apply in an Air-Gapped/Isolated deployment, narrower than the outcome's Deployment Type union, a runtime federation to a partner's identity provider requiring connectivity an isolated enclave does not have.

#### ID-1.2.4: External User Sponsorship and Local Identity Binding

**Description:** Require an authorized local sponsor to vouch for each external user and bind the externally authenticated identity to a local identity record in the program's identity platform.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Rather than proofing the subject from scratch, this activity accepts the external issuer's proofing under local sponsorship and binds the result to the authoritative source of record, applying the pattern of Sponsor/Nomination and Identity Verification and Binding to Authoritative Source under Identity Proofing and Enrollment to externally issued identities. Accepting that externally performed proofing, at the assurance level Identity Assurance Level Determination sets for the population, is what carries the outcome's IA-12(6) (full) mapping.

#### ID-1.2.5: External User Access Authorization Mapping

**Description:** Map each sponsored external user to a constrained set of roles and entitlements appropriate to the partner relationship, applying least privilege more conservatively than for internal users.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Authorization draws on the same role and group model established by Non-Privileged Access Control rather than a separate external-only entitlement scheme; this activity governs which of those roles an external user may hold and how tightly they are scoped.

#### ID-1.2.6: External User Access Review and Revocation

**Description:** Review external users' access on a defined cadence and promptly revoke local identity bindings and entitlements when the sponsoring relationship or partner engagement ends.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** External-user reviews run through the same campaign machinery as the Access Reviews outcome but on a monthly rather than quarterly cadence and with sponsor re-attestation, reflecting the higher risk of retaining access for subjects the program does not directly administer.

### ID-1.3: Centralized Identity Platform

**Description:** Centralized Identity Platform selects and adopts the platform that becomes the domain's single consolidated identity system of record, replacing fragmented, directory-by-directory identity stores. It then defines how identities, tenants, and administrative boundaries are organized and segmented within that platform, so that scale, delegated administration, and blast-radius containment are designed in from the outset rather than retrofitted. Every downstream authentication, entitlement, and lifecycle control in this capability builds on the platform and structure this outcome establishes.

**NIST Control Mapping:**

- **IA-2 (full):** mapped at the base-control level as the platform's core purpose, identifying and authenticating organizational users.
- **AC-2 (partial):** this outcome provides the platform on which accounts live, not the account lifecycle itself: creation happens at Identity Proofing and Enrollment (Provisioning-on-Enrollment Automation), day-to-day entitlement management is owned by Identities and Entitlements Lifecycle, data-quality and deprovisioning mechanics by Account Lifecycle and Identity Data Quality, and periodic recertification by Access Reviews.
- **Declined:** IA-2(1), IA-2(2), and related multi-factor and authenticator-strength enhancements are tailored downstream under User Authentication Controls rather than claimed at platform stand-up.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the identity platform is stood up and organized as the authoritative system of record wherever the program operates, isolated enclaves included.

**Affected Components:**

- **Directory/Platform Core Infrastructure:** the platform's directory and core infrastructure is exactly what Identity Platform Adoption and Identity Organization and Segmentation Strategy stand up and structure.

**Security Impact:** High

#### ID-1.3.1: Identity Platform Adoption

**Description:** Select and stand up the program's centralized identity platform as the authoritative system of record, consolidating existing fragmented identity stores onto it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Extensive

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** Adoption stands up the platform; hardening and protective tooling for the platform itself is addressed separately by the Identity Platform Threat Detection and Hardening outcome that follows. Level of Effort is Extensive rather than High because consolidating fragmented identity stores onto a single authoritative platform is a program-wide platform adoption reaching every system that consumes identity, not a build within an existing platform's capabilities, and recurring Cost is High because the platform license or subscription is a standing line item requiring budget approval in its own right.

#### ID-1.3.2: Identity Organization and Segmentation Strategy

**Description:** Define how identities, tenants, organizational units, and administrative boundaries are structured within the platform to enforce least privilege, delegated administration, and blast-radius containment.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

### ID-1.4: Identity Platform Threat Detection and Hardening

**Description:** Identity Platform Threat Detection and Hardening defends the centralized identity platform itself once it has been stood up, treating the platform as a high-value asset that is now the single point every downstream identity control depends on. It deploys identity threat detection and protection tooling to watch the platform for compromise, and it hardens the platform's own configuration against a recognized secure-configuration baseline. Because a compromise of the identity platform undermines every authentication, entitlement, and lifecycle control built on it, this outcome is where the platform stops being merely provisioned and becomes actively defended.

**NIST Control Mapping:**

- **SI-4(2) (partial):** Identity Platform Protection Tool Deployment implements automated, real-time analysis of identity-platform activity for compromise indicators, which is why the mapping cites the enhancement rather than the SI-4 base control. It is partial, covering only the identity-platform slice; the other three slices are held by the Operate pillar's Platform-Native Threat Detection over the platform control plane and managed-service events, by the Data domain's Database and Storage Threat Detection over the data-service layer, and by the sibling Third-Party Application and SaaS Access Governance over the SaaS tenants organizational identities reach one hop beyond the platform, the four split by the event class analyzed.
- **CM-6 (partial):** cited at the base-control level because Identity Platform Protection Tool Hardening applies a configuration baseline manually (Cross-Cutting Discipline: None) rather than through the automated management, application, and verification CM-6(1) requires, and because it reaches only the identity-platform slice of the program-wide configuration-settings control; the on-premises directory, certificate authority, and hybrid synchronization infrastructure the platform sits on top of are hardened separately by Directory and Tier 0 Infrastructure Hardening under its own disjoint CM-6 (partial) claim, the two split by which system's settings are being established.
- **Declined:** AC-3(12) is not held here. The OAuth admin-consent gate that carries it belongs to Application Consent Control (OAuth/SaaS), which sits under Third-Party Application and SaaS Access Governance, so that each outcome's Deployment Type describes all of its own activities rather than carrying a carve-out for half of them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** detection tooling and configuration hardening are performed on the platform wherever it runs, an isolated enclave included, where the tooling operates on locally available sign-in and directory telemetry.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy devices take no part in the enterprise identity platform, their device identity being owned by OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection).

**Affected Components:**

- **Directory/Platform Core Infrastructure:** both the detection tooling and the hardening baseline apply directly to the platform's core infrastructure.

**Security Impact:** High

#### ID-1.4.1: Identity Platform Protection Tool Deployment

**Description:** Deploy identity threat detection and response tooling that monitors the identity platform for compromise indicators such as anomalous sign-ins, token theft, consent-grant abuse, and privilege-escalation attempts.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The identity risk signals this tooling produces are consumed downstream by Session Risk Scoring (Continuous Authentication) and the Adaptive, Risk-Based Access Control outcome, which turn detected identity threats into access-time enforcement decisions rather than detection alone.

#### ID-1.4.2: Identity Platform Protection Tool Hardening

**Description:** Harden the identity platform's own configuration (authentication and token policies, administrative role assignments, legacy-protocol disablement, and tenant security defaults) against a recognized secure-configuration baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity delivers the platform hardening that Identity Platform Adoption (Centralized Identity Platform) explicitly defers to this outcome: adoption stands the platform up, and the hardening of its configuration is performed here. Its subject is the platform's own tenant-level settings; the domain controllers, certificate authority, and synchronization servers that an on-premises or hybrid identity estate rests on are hardened by Directory and Tier 0 Infrastructure Hardening instead, so a program running both applies two baselines to two different systems rather than one baseline twice.

### ID-1.5: Directory and Tier 0 Infrastructure Hardening

**Description:** Directory and Tier 0 Infrastructure Hardening secures the infrastructure the identity platform runs on and inherits its trust from: the directory and its domain controllers, the certificate authority that mints the program's credentials, and the synchronization servers that bridge an on-premises directory to a cloud identity provider. Harden each against the program's recognized configuration baseline, constrain the delegation and trust relationships that let one directory principal act as another, and rotate the key material and service credentials whose compromise would otherwise survive remediation. Administrative Tier Model Definition (Privileged Access Workstations and Administrative Tiering) places all of this at tier 0, where compromise is recoverable only by rebuilding trust, and this outcome is where that designation becomes a hardening obligation rather than a label.

**NIST Control Mapping:**

- **CM-6 (partial):** cited at the base-control level for the directory, certificate-authority, and synchronization-server configuration settings Directory Service Configuration Hardening, Certificate Authority Infrastructure Hardening, and Hybrid Identity Synchronization Infrastructure Hardening establish and apply. It is a disjoint slice rather than a share of another claim: the sibling Identity Platform Threat Detection and Hardening holds CM-6 (partial) for the identity platform's own tenant-level settings, and the CM-6(1) claims for automated management and verification across the compute and endpoint fleet are held by Device Compliance and Secure Resource Provisioning (Device and Infrastructure), whose host-operating-system baseline these servers already inherit from Secure Compute Baselines (Baseline Configuration Standards, Device and Infrastructure). What this outcome adds on top of that inherited host baseline is the identity-role-specific settings no general compute baseline reaches, in the same way Privileged Access Workstation Deployment and Hardening specifies a restricted profile of that baseline without re-claiming a configuration-management control.
- **IA-5 (partial):** cited for Tier 0 and Local Administrator Credential Rotation, which delivers the base control's obligation to change or refresh authenticators on a defined period, and its obligation to change authenticators for group and role accounts, over the directory key material and service accounts that no other outcome reaches. It is a fourth disjoint IA-5 slice alongside Credential Management, which owns person-entity PIV/CAC authenticator management, OT/Legacy Device Identity Controls, which owns OT and legacy device authenticators, and the Operate pillar's Eradication and Threat Removal, which holds the same clause's event-triggered half for the refresh a confirmed compromise forces, where this outcome holds the scheduled-cadence half for the tier 0 key material and service accounts.
- **Declined:** CM-7(1) is not claimed for the legacy-protocol and cipher disablement in Directory Service Configuration Hardening; the Network and Environment domain's Insecure Services and Protocols holds that enhancement for the estate-wide review and retirement of nonsecure protocols on the wire, and what is added here is the requirement that the directory itself refuse them, a configuration setting on one system rather than a least-functionality program. AC-6 is considered and not claimed for the delegation constraints: unconstrained Kerberos delegation is standing privilege in substance, but the nine AC-6 partial claimants the domain already tracks right-size the permissions a principal is granted, whereas what this outcome does is fix a directory setting that decides whether delegation is possible at all, which CM-6 already describes. SC-17 is likewise not reopened for the certificate authority: the trust-anchor selection slice is held by Server and Services Authentication (Non-Person Entity Identity Protection) and the issuance-policy and revocation slices by the Data domain's Certificate Policies and Integration and Certificate Lifecycle and Revocation, while what this outcome hardens is the CA host and its enrollment configuration rather than the certificate policy those outcomes set.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a directory and a certificate authority are program-operated servers wherever they are hosted, cloud infrastructure-as-a-service included, and an isolated enclave characteristically runs its own directory and CA with no cloud identity provider to fall back on. Hybrid Identity Synchronization Infrastructure Hardening is the one activity narrower than this union, applying only where an on-premises directory is actually bridged to a cloud identity provider; the remaining three activities apply across all four.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy devices participate in none of this infrastructure.

**Affected Components:**

- **Directory/Platform Core Infrastructure:** the directory and domain controllers Directory Service Configuration Hardening hardens.
- **PKI/Certificate Authority:** the certificate authority host and its enrollment configuration Certificate Authority Infrastructure Hardening hardens.
- **Virtual Machine/Server:** the domain controllers, CA host, and hybrid synchronization servers this outcome hardens and rotates credentials for as tier 0 assets. Their backup and recovery is not owned here: Backup Coverage Strategy (Backup Automation and Coverage, Recover) determines which systems require backup and at what frequency, and a tier 0 identity estate whose loss is recoverable only by rebuilding trust belongs in the highest consequence tier that outcome defines.
- **Cryptographic Hardware/HSM:** the hardware security module protecting the issuing CA's key material under Certificate Authority Infrastructure Hardening.
- **Device/Workstation:** every host's local administrator password, randomized to a unique value under Tier 0 and Local Administrator Credential Rotation.

**Security Impact:** High

#### ID-1.5.1: Directory Service Configuration Hardening

**Description:** Harden the directory and its domain controllers against the program's recognized configuration baseline by requiring LDAP signing and channel binding, refusing legacy authentication protocols and cipher suites, removing or constraining Kerberos delegation on every account that does not demonstrably require it, restoring and protecting the permissions AdminSDHolder propagates, and enabling SID filtering on every trust the directory holds.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the greater part of the outcome's CM-6 (partial) mapping. Each setting it names closes a path that defeats controls the domain establishes elsewhere rather than merely tightening a default: an account trusted for unconstrained delegation can impersonate any principal that authenticates to it, including one holding the privileged roles Privileged Access Control defines; an unsigned, unbound LDAP channel lets a relayed authentication be replayed against the directory regardless of how phishing-resistant the authenticator was at the client; and a trust without SID filtering lets a compromised partner forest inject the identifiers of the program's own privileged groups.

It is Event-Driven rather than on a fixed cadence because these settings are revisited when the directory's topology, trusts, or forest functional level change, and it is High effort because delegation and trust changes reach service accounts and applications across the estate rather than a single policy object.

It is not tagged Automate: the settings are established and applied as a hardening configuration rather than through the automated management-and-verification mechanism CM-6(1) describes, consistent with the sibling Identity Platform Protection Tool Hardening.

#### ID-1.5.2: Certificate Authority Infrastructure Hardening

**Description:** Constrain the certificate authority that issues the program's credentials by keeping its root offline, protecting issuing-CA key material in a hardware security module, restricting who may enroll and who may act as an enrollment agent, and reviewing every certificate template for the enrollment permissions and subject-name settings that would let a requester obtain a certificate naming an identity other than its own.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's CM-6 (partial) mapping and is scoped to the CA as a tier 0 host and to its enrollment configuration, not to certificate policy: the policy under which certificates are issued and the lifecycle and revocation of what it issues are owned by the Data domain's Certificate Policies and Integration and Certificate Lifecycle and Revocation, and the internal status-publication path by Credential Status Checking (OCSP/CRL) (Credential Management).

The template review is the highest-value item in its scope, because a template that lets a low-privileged requester supply its own subject name hands that requester a valid certificate for a privileged account, and every authenticator control the domain builds on internally issued PKI then works exactly as designed on a credential the attacker minted legitimately.

Protecting the issuing key in a hardware security module draws on the key-protection infrastructure the Data domain's key management owns rather than standing up a second one.

#### ID-1.5.3: Hybrid Identity Synchronization Infrastructure Hardening

**Description:** Treat the servers that synchronize an on-premises directory to a cloud identity provider, together with the connector and agent accounts they run under, as tier 0 assets by restricting administrative access to them at the same tier the directory itself holds, removing the standing directory permissions the connector does not require, and monitoring them for the credential-extraction attempts their two-sided access invites.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's CM-6 (partial) mapping and exists because the synchronization server is the one asset that holds working credentials for both sides of a hybrid identity estate, which makes it a pivot from the on-premises directory into the cloud tenant and back, and the single host whose compromise defeats the tier separation Tiered Credential Isolation Enforcement (Privileged Access Workstations and Administrative Tiering) otherwise maintains. Programs commonly leave it administered as an ordinary member server on the strength of its being infrastructure plumbing, which is precisely the assumption this activity refuses. The monitoring it calls for is consumed from the telemetry Identity Platform Protection Tool Deployment (Identity Platform Threat Detection and Hardening) already produces rather than a second collection path, so it opens no SI-4 claim of its own.

It applies only in a Hybrid deployment, narrower than the outcome's Deployment Type union, since a program with no on-premises directory bridged to a cloud identity provider has no synchronization server to harden.

#### ID-1.5.4: Tier 0 and Local Administrator Credential Rotation

**Description:** Rotate the tier 0 credentials whose compromise would otherwise survive remediation, rotating the directory's krbtgt key twice with at least one full replication interval between rotations, refreshing directory, connector, and certificate-authority service-account credentials on a defined cadence, and randomizing every host's local administrator password to a unique value retrieved from a protected store, and document the rotation cadences in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's IA-5 (partial) mapping, delivering the base control's obligation to change or refresh authenticators on a defined period for the directory key material and service accounts, and its obligation to change authenticators for group and role accounts as the connector and service accounts change hands. The krbtgt key is rotated twice because a single rotation leaves the previous key valid for the sake of in-flight tickets, so an attacker holding the extracted key retains the ability to forge tickets until the second rotation retires it, and the replication interval between the two exists so that the first rotation reaches every domain controller before the second is issued. Randomizing each host's local administrator password to a unique value removes the shared credential that makes one compromised workstation a path to every other, and it complements Tiered Credential Isolation Enforcement (Privileged Access Workstations and Administrative Tiering) by closing the lateral path that does not cross a tier boundary at all; the protected store the randomized values are retrieved from is the vault Privileged Credential Vaulting and Session Brokering (Privileged Access Management) governs where the program has stood one up, and the directory's own protected attribute otherwise. ConMon Activity records the semi-annual cadence of the krbtgt and service-account rotation, which is the reviewable event an assessor observes; the local-administrator randomization runs continuously against its own shorter cadence inside that.

It is tagged Automate because tool-enforced generation and rotation is what makes per-host uniqueness and scheduled key rotation achievable at all, replacing an administrator setting passwords by hand.

### ID-1.6: Third-Party Application and SaaS Access Governance

**Description:** Third-Party Application and SaaS Access Governance decides which applications outside the program's boundary may reach organizational identities and the data behind them, and finds the ones already reaching them without having asked. Require administrative consent before a third-party OAuth or SaaS application obtains delegated access and block the unverified and over-permissioned at that gate, then deploy a cloud access security broker to discover which sanctioned and unsanctioned SaaS tenants organizational identities actually sign in to and move data through. The identity platform's federation reach is what makes a third-party application an identity-layer exposure rather than an application-layer one, which is why both the gate and the discovery sit in this domain.

**NIST Control Mapping:**

- **AC-3(12) (partial):** cited rather than the bare AC-3 base because the OAuth admin-consent model Application Consent Control (OAuth/SaaS) governs is a direct instance of the enhancement: the application declares the delegated access it needs as part of being registered and consented to, the platform provides the enforcement mechanism that blocks unverified or over-permissioned applications from obtaining it, and any later expansion of that access requires fresh administrative approval, the enhancement's three clauses in order. It is partial because the enhancement's scope reaches software installation generally, and the endpoint half of it, allowlisting which executables and installers may run on a managed device, is held by Application Control under Execution and Device Control (Endpoint Security, Device and Infrastructure) through CM-7(5); this outcome holds only the identity-platform consent gate.
- **SI-4(2) (partial):** a fourth disjoint slice of the enhancement, scoped to the SaaS surface one hop beyond the platform. The broker's continuous, automated analysis of which applications organizational identities reach and what data moves through them is the same class of near-real-time identity-activity monitoring the sibling Identity Platform Threat Detection and Hardening performs on the platform itself, standing alongside that outcome's identity-platform slice, the Operate pillar's Platform-Native Threat Detection over the platform control plane and managed-service events, and the Data domain's Database and Storage Threat Detection over the data-service layer, the four split by the event class analyzed.
- **Declined:** CM-6 is deliberately not claimed here, that citation being scoped to configuration baselines the program applies to systems it operates; a posture finding raised against a third-party SaaS tenant is surfaced for remediation with the tenant's owner rather than a setting the program manages under its own baseline.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** both activities presume a relationship with external internet-hosted applications, which On-Premises retains, since a program running its identity platform on its own infrastructure can still federate its users to internet-hosted SaaS.
- **Air-Gapped/Isolated:** excluded. Both activities presume a relationship with external internet-hosted applications that an isolated enclave has none of.
- **Cyber-Physical System (OT/ICS):** excluded, for the same reason as across this capability: OT and legacy devices hold no identity-platform relationship through which an application could be granted delegated access.

**Affected Components:**

- **External/Federated Trust:** the third-party OAuth and SaaS applications this outcome governs reach organizational identities through exactly this kind of federated trust relationship.
- **Third-Party Runtime Service Dependency:** the SaaS tenants the CASB discovers and assesses are third-party runtime services organizational identities and data depend on.

**Security Impact:** Moderate rather than the High its sibling Identity Platform Threat Detection and Hardening carries, because the platform-compromise consequence that drives that rating belongs to the platform itself, and because consent-grant abuse, the highest-consequence failure in this outcome's own scope, already draws partial compensating detection from Identity Platform Protection Tool Deployment, which watches for it explicitly.

#### ID-1.6.1: Application Consent Control (OAuth/SaaS)

**Description:** Govern which third-party OAuth and SaaS applications may obtain delegated access to organizational identities and data by requiring administrative consent and restricting or blocking unverified or over-permissioned applications.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(12) (partial) mapping: requiring an application to declare the delegated access it needs at consent time, blocking the grant when that declaration is unverified or over-permissioned, and requiring fresh administrative approval before the granted scope expands are the enhancement's three clauses realized at the OAuth consent gate. It is the decision point at the boundary, distinct from the sibling SaaS Application Discovery and Security Posture Management (CASB), which finds what is already in use whether or not it ever passed this gate.

#### ID-1.6.2: SaaS Application Discovery and Security Posture Management (CASB)

**Description:** Deploy a cloud access security broker to discover which sanctioned and unsanctioned SaaS applications organizational identities are actually signing in to and moving data through, and to assess and drive remediation of the security posture of the SaaS tenants the program depends on.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(2) (partial) mapping: the broker's continuous, automated analysis of which applications organizational identities reach and what data moves through them is identity-activity monitoring applied one hop outward from the platform itself, disjoint from the platform-surface analysis Identity Platform Protection Tool Deployment (Identity Platform Threat Detection and Hardening) performs.

It is distinct from Application Consent Control (OAuth/SaaS), which decides what may be granted delegated access at the consent gate, where this activity finds what is already in use, sanctioned or not, and judges how securely each tenant is configured; it is likewise distinct from Shadow IT and Unsanctioned Cloud Resource Discovery (External Attack Surface Management, Network and Environment), which finds unsanctioned infrastructure from an outside-in, attacker's position, where this activity discovers SaaS usage from the identity and traffic telemetry of the program's own users.

It is tagged Automate because the broker enumerates application usage and evaluates tenant configuration continuously, replacing a manual survey of what users have signed up for, and it is Level 3 because the mandatory identity-platform protection obligations are met under Identity Platform Threat Detection and Hardening while SaaS posture management extends that protection beyond the identity platform's own boundary.

### ID-1.7: Identities and Entitlements Lifecycle

**Description:** Identities and Entitlements Lifecycle governs, on an ongoing basis, what identities are entitled to across the environment: the day-to-day management of the entitlements themselves, the workflows through which they are requested, approved, and changed over time, and the continuous right-sizing of the effective permissions those entitlements confer. It bundles permissions into governable units, routes their assignment and modification through accountable approval, and analyzes granted access to enforce least privilege as roles and needs evolve. Where the platform establishes that accounts can exist, this outcome manages what those accounts are allowed to do throughout their working life.

**NIST Control Mapping:**

- **AC-2 (partial):** this outcome owns the entitlement-management and workflow slice of account management; account creation lives with Centralized Identity Platform, and the account lifecycle and data-quality mechanics live with Account Lifecycle and Identity Data Quality.
- **AC-2(6) (partial):** cited specifically for the Permissions Management activity's continuous, automated analysis and right-sizing of effective permissions (CIEM), a scope distinct from the standing entitlement-catalog and workflow slice the base AC-2 citation covers. The ongoing, day-to-day management and workflow layer for entitlements sits here; the periodic audit and recertification of those same entitlements is a separate layer owned by the Access Reviews outcome, which builds on the standing state this outcome maintains rather than duplicating it.
- **AC-6 (partial):** Permissions Management's continuous right-sizing of effective permissions, including cloud infrastructure entitlements, delivers one of the domain's least-privilege partial claims; this outcome does not hold the control's default-deny floor, which Non-Privileged Access Control holds within this domain.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** Entitlement Management and Entitlement Lifecycle Workflows both apply fully, and Permissions Management's cloud infrastructure entitlement (CIEM) analysis right-sizes cloud permissions wherever cloud infrastructure exists.
- **Air-Gapped/Isolated:** Entitlement Management and Entitlement Lifecycle Workflows both apply fully in an isolated enclave; only Permissions Management's CIEM sub-scope falls away there, since an isolated enclave has no cloud infrastructure to generate cloud entitlements for, though its effective-permissions analysis of on-premises accounts still applies.

**Affected Components:**

- **Compute:** Permissions Management's CIEM analysis right-sizes the permissions identities hold over compute resources, not only the roles they hold in the identity platform.
- **Storage/Database:** the same CIEM analysis right-sizes permissions over storage and database resources.
- **Identity Lifecycle and Governance:** the entitlement catalog and workflow state Entitlement Management and Entitlement Lifecycle Workflows maintain.

**Security Impact:** Moderate, since entitlement creep it leaves unchecked is still bounded by the role model in Non-Privileged Access Control and caught periodically by Access Reviews.

#### ID-1.7.1: Entitlement Management

**Description:** Establish and maintain the catalog of entitlements (access packages, resource roles, and group memberships) that identities can hold, bundling raw permissions into governable, assignable units.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The entitlements catalogued here are built on the role and group model defined by Non-Privileged Access Control and Privileged Access Control rather than a parallel scheme; this activity assembles those roles and groups into assignable packages, it does not redefine them.

#### ID-1.7.2: Entitlement Lifecycle Workflows

**Description:** Implement the request, approval, and change workflows through which identities acquire, modify, and relinquish entitlements over time, routing approvals to accountable resource owners.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** These workflows govern standing, longer-lived entitlement changes; time-bound elevation of privileged entitlements is handled separately by the Just in Time Access outcome's Activation Workflows rather than through this standing-access request path.

#### ID-1.7.3: Permissions Management

**Description:** Continuously analyze and right-size the effective permissions granted to identities, including cloud infrastructure entitlements (CIEM), removing unused and excessive privileges to enforce least privilege.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Covering the human and effective-permissions analysis layer, this activity is what carries the outcome's AC-2(6) and AC-6 (partial) mappings; it complements the non-person least-privilege activities Cloud Workload Identity Permissions, Service Account Least Privilege, and Agent Tool/API Access Scoping (AI Agent Identities), which right-size the equivalent permissions for workloads, service accounts, and AI agent identities.

Those four are the Identity domain's entitlement right-sizing group rather than AC-6's full claimant set: Non-Privileged Access Control holds the control's default-deny floor inside this domain, and four further partial claimants sit outside it, the Application domain's Least-Privilege CI/Build Infrastructure Access and the Artificial Intelligence domain's Secure Experimentation Environment, Least-Privilege Training Infrastructure Access, and Secure Model Evaluation Environment, for nine corpus-wide.

The AC-2(6) (partial) share is tracked jointly with Just in Time Access and OT/Legacy Scheduled Maintenance-Window Access (Privileged Access Management), which satisfy the same control's dynamic, time-bound privilege dimension through role activation and window-bound account enablement rather than continuous permission right-sizing.

In an Air-Gapped/Isolated deployment only the on-premises effective-permissions analysis applies; the CIEM sub-scope does not, there being no cloud infrastructure to generate cloud entitlements to analyze.

### ID-1.8: Account Lifecycle and Identity Data Quality

**Description:** Account Lifecycle and Identity Data Quality keeps identity records accurate and accounts correctly lifecycled after the initial enrollment that Identity Proofing and Enrollment performs, treating stale, orphaned, and duplicated identity data as a standing security exposure rather than a housekeeping concern. It continuously synchronizes accounts against the authoritative source, automatically deprovisions access when a person is terminated, and hunts down and remediates the orphaned, dormant, and duplicate accounts that accumulate as an environment ages. A posture dashboard surfaces the resulting data-quality and lifecycle signals so that drift is visible and actionable rather than latent.

**NIST Control Mapping:**

- **AC-2(1) (partial):** Authoritative Source Synchronization performs continuous, automated synchronization of account attributes against the authoritative source, which is why the mapping cites the enhancement rather than the AC-2 base control. It stays partial, since this outcome owns only the data-quality and lifecycle-hygiene slice of account management, while account creation lives with Identity Proofing and Enrollment (Provisioning-on-Enrollment Automation), day-to-day entitlement management with Identities and Entitlements Lifecycle, and periodic recertification with Access Reviews.
- **AC-2(3) (partial):** partial by reference to the four disabling conditions the enhancement enumerates. This outcome automates two: an account no longer associated with a user or individual, reached from both directions by Deprovisioning-on-Termination Automation acting on a recorded separation and by Orphaned and Dormant Account Remediation catching the accounts whose separation was never recorded, and an inactive account, reached by that same remediation activity's dormancy scan. Both mechanisms reach the human account population only; the non-person equivalent is held as a disjoint partial by Non-Person Entity Account Recertification (Application and Service Account Identities, Non-Person Entity Identity Protection), tracked jointly with this claim and with the Operate pillar's. The expired condition belongs to Emergency Access and OT/Legacy Scheduled Maintenance-Window Access under AC-2(2), and no activity here disables an account for the fourth condition, being in violation of organizational policy: Tiering Compliance Monitoring and Violation Alerting (Privileged Access Workstations and Administrative Tiering) surfaces such a violation and drives credential rotation, but the disabling decision that follows remains a human disposition rather than an automated trigger, the specific gap holding this claim short of full.
- **IA-4 (partial):** owns only the duplicate-identity slice, detecting and reconciling multiple identifiers that resolve to one subject. The initial identifier-assignment and binding slice belongs to Identity Proofing and Enrollment (Binding to Authoritative Source), so the two outcomes together satisfy the control.
- **Declined:** AC-2(4) is deliberately not claimed here even though this outcome performs the account creation, modification, enabling, disabling, and removal actions the enhancement names. The enhancement's subject is the automatic auditing of those actions rather than the actions themselves, and audit record generation over the identity estate is the Operate pillar's, whose Identity Change Tracking activity holds AC-2(4) partial. Claiming it again here would double-count the same audit capability rather than describe a distinct one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** account synchronization, deprovisioning, and orphaned/duplicate remediation run against the authoritative source wherever the program operates, isolated enclaves included.

**Affected Components:**

- **Identity Lifecycle and Governance:** the account and identity records this outcome synchronizes, deprovisions, and remediates are exactly the lifecycle and governance data this sub-value names.

**Security Impact:** Moderate, since a departed subject's lingering account is also cut off by credential revocation in Credential Management and surfaced by Access Reviews.

#### ID-1.8.1: Authoritative Source Synchronization

**Description:** Continuously synchronize identity records and account attributes against the program's authoritative system of record so that every account reflects the current state of its subject after enrollment.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Binding to Authoritative Source (Identity Proofing and Enrollment) establishes the initial anchor at enrollment; this activity keeps that anchor current for the life of the account. It is also the upstream signal Deprovisioning-on-Termination Automation consumes, since a termination recorded in the authoritative source is what drives the deprovisioning action.

#### ID-1.8.2: Deprovisioning-on-Termination Automation

**Description:** Automatically disable and revoke a subject's accounts and access the moment a termination or separation is recorded in the authoritative source, without waiting on manual ticket-driven offboarding.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity handles the clean case where a termination is correctly recorded upstream; Orphaned and Dormant Account Remediation is the backstop that catches the accounts which slip past it because their separation was never recorded or their owner otherwise disappeared.

#### ID-1.8.3: Orphaned and Dormant Account Remediation

**Description:** Define the inactivity threshold and detection cadence at which an account is considered dormant, and document them in the AMP; detect accounts with no valid owner or no recent activity against that threshold and disable or remove them on the defined cadence to shrink the standing attack surface of unused credentials.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the safety net beneath Deprovisioning-on-Termination Automation: where that activity acts on a recorded termination signal, this one finds the accounts that were never cleanly deprovisioned by scanning for absent ownership and inactivity.

#### ID-1.8.4: Duplicate Identity Detection and Reconciliation

**Description:** Detect multiple accounts or identifiers that resolve to the same real-world subject and reconcile them to a single authoritative identity so that entitlements and audit trails are not fragmented across duplicates.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Detection is tool-driven matching, which is what carries the outcome's IA-4 (partial) mapping, but reconciliation (deciding which records to merge and which identifier survives) is a human-adjudicated decision, so this activity is not tagged Automate.

#### ID-1.8.5: Identity/Access Posture Dashboard

**Description:** Provide a dashboard that surfaces identity and access posture metrics (entitlement sprawl, access review completion, and orphaned/dormant account counts) for the PMO ISSE and program leadership.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This dashboard aggregates signals owned by several outcomes rather than generating them: orphaned/dormant counts come from this outcome, access review completion from Access Reviews, and entitlement sprawl from Identities and Entitlements Lifecycle. It visualizes their combined posture and does not itself perform remediation.

### ID-1.9: Access Reviews

**Description:** Access Reviews is the periodic recertification and audit layer that sits on top of the ongoing, day-to-day entitlement management performed by Identities and Entitlements Lifecycle, confirming on a defined cadence that the access identities currently hold is still warranted. It defines the scope and objectives of each review, assigns accountable reviewers, stands up review campaigns, captures reviewers' keep-or-revoke decisions, and drives the resulting changes to completion. It does not manage entitlements in the flow of daily work (that is the other outcome's job) but audits the standing state that work produces.

**NIST Control Mapping:**

- **AC-6(7) (full):** this outcome is a direct implementation of periodic privilege recertification.
- **AC-2 (partial):** only the review sub-requirement of account management lives here; the rest of the account lifecycle is owned by Centralized Identity Platform, Account Lifecycle and Identity Data Quality, and Identities and Entitlements Lifecycle. It stays cited at the base-control level because AC-2 has no enhancement covering periodic recertification across the whole account population, that function being carried by AC-6(7).
- **AC-2(7) (partial):** a separate, narrower claim scoped to the privileged population. The enhancement's second and fourth clauses, monitoring privileged role assignments and revoking access once a privileged assignment is no longer appropriate, are precisely what a campaign covering privileged entitlements and its Access Review Outcome Actions perform. Its first clause, establishing and administering privileged accounts under a role-based scheme, is held by Privileged Access Control (Privileged Access Management), and its third clause, monitoring changes to roles and attributes as they occur, is the Operate pillar's Identity Change Tracking rather than a periodic review. External User Access Review and Revocation (External PKI Trust and Sponsorship) applies the same campaign machinery to external users on a tighter cadence with sponsor re-attestation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** review campaigns certify whatever access identities hold wherever the program operates, isolated enclaves included.

**Affected Components:**

- **Identity Lifecycle and Governance:** the standing entitlement state this outcome audits and recertifies is the lifecycle and governance data Identities and Entitlements Lifecycle and Account Lifecycle and Identity Data Quality maintain.

**Security Impact:** Moderate, because it is the periodic recertification layer over entitlements that Identities and Entitlements Lifecycle already governs day to day.

#### ID-1.9.1: Access Review Scope and Objectives

**Description:** Define which identities, entitlements, and resources each review campaign covers and what the review is intended to certify, documenting the scope and objectives in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

#### ID-1.9.2: Access Review Assignments

**Description:** Assign each in-scope entitlement to the accountable reviewer, typically the resource owner or the subject's manager, best positioned to judge whether the access remains warranted.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

#### ID-1.9.3: Access Review Setup

**Description:** Stand up each review campaign in the access review tooling, loading its scope, reviewers, cadence, and decision options so that reviewers can be presented with the access to certify.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

#### ID-1.9.4: Access Review Evaluations

**Description:** Have assigned reviewers evaluate each entitlement in the campaign and record an explicit keep-or-revoke decision with justification for the access being certified.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

#### ID-1.9.5: Access Review Outcome Actions

**Description:** Act on each review decision by revoking or adjusting the entitlements flagged for removal and confirming the changes were applied, closing the loop on the campaign.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Revocations decided here are executed through the same request-and-change path established by Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) rather than a separate teardown mechanism, so that a review-driven removal is applied and audited identically to any other entitlement change.

#### ID-1.9.6: Automated Access Review Campaign Generation and Reminders

**Description:** Automatically generate recurring review campaigns from defined scope and reviewer assignments and send reviewers escalating reminders until their evaluations are complete.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity automates the recurring execution of Access Review Setup and the follow-through on Access Review Assignments; campaign completion rates it drives are among the metrics surfaced by the Identity/Access Posture Dashboard (Account Lifecycle and Identity Data Quality).

### ID-1.10: Physical and Logical Access Convergence

**Description:** Physical and Logical Access Convergence integrates the program's physical access control system (PACS), spanning badge readers, controllers, and credential stores, with the centralized identity platform so that a subject's physical and logical access are governed by one identity rather than two disconnected systems. It binds badge credentials to the same authoritative identity records that drive logical access, lifecycles them together, and correlates physical-presence events against logical activity to expose disagreements between the two. The outcome exists so that identity assurance holds consistently across the cyber-physical boundary rather than stopping at the logical edge.

**NIST Control Mapping:**

- **PE-3 (partial):** physical and facility security as a discipline is owned by the Program Security Officer and falls outside the SABER's scope (the introduction's Scope section); this outcome owns only the identity-platform integration slice (binding physical credentials to the authoritative identity record and correlating physical against logical activity), not the physical access control program itself. No enhancement is cited because PE-3's enhancements (escort requirements, access-control vestibules, and similar) govern physical access control operations this outcome does not own.
- **PE-2 (partial):** the same identity-platform integration slice as PE-3, and the same reasoning for staying at the base-control level; PE-2's enhancements (guards, barriers, and similar) likewise govern physical access control operations this outcome does not own.
- **AC-2 (partial):** extends the standard account lifecycle to badge and physical credentials; no AC-2 enhancement maps specifically to physical-credential lifecycling, and the general account lifecycle machinery is owned by Account Lifecycle and Identity Data Quality.

**Deployment Type:**

- **On-Premises, Hybrid, Air-Gapped/Isolated:** badge readers and PACS controllers are physical facility infrastructure integrated with whatever identity platform the program runs, an on-premises PACS bridged to a cloud-hosted platform being the Hybrid case.
- **Cloud:** excluded. Badge readers and PACS controllers are physical facility infrastructure, not a cloud-hosted surface.

**Affected Components:**

- **Directory/Platform Core Infrastructure:** badge credentials and physical-access authorizations are bound to the same authoritative identity records the platform holds.
- **Identity Lifecycle and Governance:** physical access is provisioned, deprovisioned, and reconciled through the same account lifecycle records as logical access.
- **OT/ICS Device:** the badge readers and PACS controllers this outcome integrates are themselves the embedded physical-access devices this sub-value names.

**Security Impact:** Low, since physical and logical access each remain independently governed without it, and convergence adds correlation and a single lifecycle on top of both.

#### ID-1.10.1: PACS-to-Identity Platform Integration

**Description:** Integrate the physical access control system with the centralized identity platform so that badge credentials and physical-access authorizations derive from the same authoritative identity records as logical access.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This integration builds on the platform stood up by Identity Platform Adoption (Centralized Identity Platform); it connects PACS into that authoritative platform rather than establishing a parallel physical-identity store.

#### ID-1.10.2: Physical Access Provisioning and Deprovisioning

**Description:** Provision and deprovision badge credentials and physical-access rights through the same account lifecycle that governs logical accounts, so that physical access is granted and revoked in lockstep with logical access.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Tagged Automate because this extends the termination-driven revocation performed by Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality) to physical credentials, so that a recorded separation disables a subject's badge on the same signal that disables their logical accounts rather than through a manual badge-recovery process.

#### ID-1.10.3: Physical-Logical Access Correlation

**Description:** Correlate physical-presence events from the PACS against logical-access activity to detect anomalies where the two disagree, such as a logical session from an account whose badge shows the subject off-site.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** A physical-logical mismatch is a high-confidence indicator of a shared, stolen, or spoofed credential; the anomaly signal this activity produces is a candidate input to the Adaptive, Risk-Based Access Control outcome (User Identity Protection), which can turn it into an access-time enforcement decision rather than detection alone.

#### ID-1.10.4: Physical Access Reconciliation and Audit

**Description:** Reconcile PACS-held physical-access assignments against authoritative identity records on a defined cadence and audit for badge credentials that no longer map to a valid, currently-authorized identity.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** For physical credentials this plays the role Orphaned and Dormant Account Remediation (Account Lifecycle and Identity Data Quality) plays for logical accounts: it catches badges that outlived their subject's authorization because a separation was never propagated to the PACS, backstopping the automated provisioning-and-deprovisioning path just as orphaned-account remediation backstops logical deprovisioning.

## ID-2: User Identity Protection

User Identity Protection governs how human identities authenticate, receive baseline access, and stay continuously trustworthy for the life of a session, building on the authoritative identity Identity Platform and Management already establishes. It spans phishing-resistant credential issuance and management, single sign-on, default non-privileged access, and adaptive, risk-based, and continuous authentication that re-evaluates trust as conditions change rather than only at initial login. Where the prior capability answers who an identity is, this one answers how that identity proves itself and what happens to that trust for as long as the session lasts.

### ID-2.1: User Authentication Controls

**Description:** User Authentication Controls establishes how human users prove themselves at access time, mandating phishing-resistant authenticators as the default and calibrating the required authenticator strength to each identity's assurance level and the sensitivity of the resource being reached. It defines the derived and mobile credential paths, the fallback and step-up policy, and the residual password requirements that govern the cases the primary mechanism cannot cover, and it extends compensating authentication controls to the legacy and OT systems that cannot present a phishing-resistant authenticator at all. Building on the authoritative identity and centralized platform already established, this outcome is where the program's zero-trust, verify-every-access posture becomes a concrete authenticator policy.

**NIST Control Mapping:**

- **AC-8 (full):** carried by System Use Notification Banner Configuration and the framework's only citation of the control. The Manage pillar's Governance domain's Rules of Behavior and Acceptable Use Policy names this outcome as AC-8's actual home, the banner being a technical notification configured on the system rather than the rules document that outcome authors and collects acknowledgment of under PL-4.
- **IA-2(1) (full):** selecting and mandating phishing-resistant authenticators for privileged accounts is the direct implementation of multi-factor authentication for that account class, one of the enhancements Centralized Identity Platform (Identity Platform and Management) explicitly defers downstream to this outcome.
- **IA-2(2) (full):** the same selection and mandate applied to non-privileged accounts, likewise deferred here rather than claimed at platform stand-up; the IA-2 base itself is satisfied by that platform.
- **IA-2(8) (partial):** the phishing-resistant authenticators mandated as the primary mechanism are inherently replay- and verifier-impersonation-resistant for the authentication exchange itself, while the residual password fallback covered by Password Security is not. Session- and token-replay resistance after authentication completes is a distinct concern, governed by SC-23 under Continuous Authentication's Session and Token Lifetime Policy and Token Binding and Proof-of-Possession rather than by this control.
- **IA-2(12) (partial):** this outcome governs the program's acceptance of internally issued PIV/CAC and derived PIV credentials, while their issuance is owned by Credential Management and acceptance of other-agency PIV is owned by External PKI Trust and Sponsorship under IA-8(1).
- **IA-5(1) (partial):** only the residual fallback slice of password-based authentication lives here, in the Password Security activity, consistent with the zero-trust phishing-resistant-first posture that minimizes password use.
- **AC-7 (full), IA-6 (full):** the framework's first citations of both controls, carried by Logon Attempt Limits and Authentication Feedback: AC-7 for limiting consecutive invalid logon attempts and the action taken when the limit is reached, IA-6 for obscuring authentication feedback so an observer learns nothing from the logon screen.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the authenticator selection, assurance-level mapping, fallback and step-up policy, and residual password requirements this outcome sets govern human authentication wherever the program's users reach its resources.
- **Air-Gapped/Isolated:** every activity applies except Derived/Mobile Credentials, which has no place in a deployment with no mobile-device relationship.
- **Cyber-Physical System (OT/ICS):** in scope solely on account of OT/Legacy Authentication Compensating Controls, which defines the compensating authentication path for legacy and OT systems that cannot present a phishing-resistant authenticator at all.

**Affected Components:**

- **Human Authentication:** the authenticator policy, assurance-level mapping, and password and fallback rules defined here are the human authentication mechanism itself.
- **Device/Workstation:** System Use Notification Banner Configuration is applied at the access points users authenticate from, and Derived/Mobile Credentials binds a credential to the user's own device form factor.
- **OT/ICS Device:** OT/Legacy Authentication Compensating Controls governs how human operators authenticate to legacy and OT devices that cannot accept a phishing-resistant authenticator.

**Security Impact:** High

#### ID-2.1.1: Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2)

**Description:** Select and mandate phishing-resistant authenticators (PIV, CAC, and FIDO2/WebAuthn) as the program's primary authentication mechanism, and document the approved authenticator types and their permitted use in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The outcome's IA-2(1)/IA-2(2) full mappings rest on this selection-and-mandate decision; the physical issuance and provisioning of the selected authenticators is owned by Credential Management, and their access-time acceptance and enforcement is configured on the platform stood up by Centralized Identity Platform.

#### ID-2.1.2: Assurance-Level-to-Resource-Sensitivity Mapping

**Description:** Determine the authenticator assurance level (AAL1/AAL2/AAL3) and phishing-resistant authenticator strength each resource-sensitivity tier requires at access time from the consequences of an authentication failure at that tier, selected on its own risk assessment rather than derived from the identity assurance level, and document the mapping in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The AAL set here is not translated from the IAL that Identity Assurance Level Determination (Identity Platform and Management > Identity Proofing and Enrollment) assigns: the NIST SP 800-63 base volume retired the single level-of-assurance ordinal specifically so that IAL, AAL, and FAL are each selected from their own risk assessment, IAL from the consequences of proofing the wrong subject and AAL from the consequences of an authenticator being defeated, with the AAL requirements themselves drawn from NIST SP 800-63B.

The two determinations are recorded together in the AMP so the pairing for each population is explicit and the program does not silently assume a matched numeral, and both sit beneath the AO-tailored, DoD/STIG-derived baseline, SP 800-63 having no controlling authority over national security systems.

Federation assurance for the sessions Single Sign on (SSO) establishes is the third, likewise independent selection, and the phishing-resistant-first posture of Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) puts the program's practical floor at AAL2 or above regardless of tier.

#### ID-2.1.3: Derived/Mobile Credentials

**Description:** Issue and manage derived PIV credentials for mobile and other form factors that cannot accept a physical PIV/CAC card, binding each derived credential to the subject's already-proofed identity per NIST SP 800-157.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Derived credentials build on the identity already proofed and bound under Identity Proofing and Enrollment rather than re-proofing the subject; they extend phishing-resistant authentication to mobile form factors where a card reader is impractical and do not apply in an Air-Gapped/Isolated deployment with no mobile-device relationship.

#### ID-2.1.4: Fallback/Step-Up Authenticator Policy

**Description:** Define the policy governing when a weaker fallback authenticator may be used in place of the primary phishing-resistant authenticator and when a stronger step-up authenticator is required for sensitive actions, and document it in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity defines the policy only; its access-time enforcement is carried out by Step-Up Re-Authentication Triggers (Continuous Authentication) and by the fallback paths governed by Password Security and PIV-Denied and Degraded-Connectivity Fallback (Credential Management). Consistent with the DoW zero trust phishing-resistant-first posture, the policy constrains fallback to weaker authenticators only where a phishing-resistant option is genuinely unavailable.

#### ID-2.1.5: Password Security

**Description:** Establish password composition, screening against breached-password lists, and lifecycle requirements per NIST SP 800-63B for the residual cases where a password must serve as a fallback authenticator, and document them in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Because password-based authentication survives only as a fallback here, this activity is where the outcome's IA-5(1) (partial) mapping lands. Consistent with the Protect pillar's DoW zero trust phishing-resistant-first posture, passwords are treated as a compensating fallback authenticator for systems that cannot yet support phishing-resistant authentication, not as a primary mechanism; the requirements follow NIST SP 800-63B guidance favoring length and breached-list screening over periodic forced rotation.

#### ID-2.1.6: OT/Legacy Authentication Compensating Controls

**Description:** Define compensating authentication controls (such as gateway-mediated authentication, network-enforced access restrictions, and monitored shared-credential handling) for legacy and OT systems that cannot support phishing-resistant authenticators, and document them in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity addresses authenticating human operators to legacy/OT systems that cannot present a phishing-resistant authenticator, and complements OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection), which handles the distinct problem of establishing the device's own identity; the compensating controls defined here lean on the network- and gateway-based mechanisms that outcome and the network and environment domain's IT/OT zone-and-conduit segmentation provide. This activity is the sole reason Cyber-Physical System (OT/ICS) appears in the outcome's Deployment Type.

#### ID-2.1.7: System Use Notification Banner Configuration

**Description:** Configure the system to display a system use notification banner stating the absence of privacy expectations, consent to monitoring, and the consequences of unauthorized use, and require explicit acknowledgment before access is granted, following the standard DoD banner language pattern rather than program-specific wording.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the outcome's AC-8 (full) mapping. The Manage pillar's Governance domain's Rules of Behavior and Acceptable Use Policy declines AC-8 by name, on the reasoning that the banner is a technical notification configured on the system rather than content of the rules document that outcome authors and tracks acknowledgment of; this activity is where that technical notification is actually implemented, independent of and prior to the rules-of-behavior acknowledgment User Acknowledgment Collection and Tracking collects.

It is event-driven because the banner text is revised only when policy or legal review changes the required language rather than on a fixed calendar, and it applies uniformly across every deployment type in the outcome's Deployment Type field, since any access point capable of authenticating a user is also capable of displaying the notification first.

#### ID-2.1.8: Logon Attempt Limits and Authentication Feedback

**Description:** Limit consecutive invalid logon attempts within a defined window and lock the account or delay further attempts when the limit is reached, and obscure authentication feedback so that entered secrets are masked and failure messages do not reveal which factor was wrong.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-7 (full) and IA-6 (full) mappings. Phishing-resistant authenticators make guessed passwords less relevant but not irrelevant: a smart card PIN is still guessable, and the card's own lockout is part of the same control. The lockout threshold is a trade between guessing resistance and an attacker locking out legitimate users deliberately, so it is set per population and documented in the AMP rather than left at a platform default, and OT and legacy devices that cannot lock out are covered by OT/Legacy Authentication Compensating Controls.

### ID-2.2: Credential Management

**Description:** Credential Management owns the physical lifecycle of the phishing-resistant authenticators that User Authentication Controls selects: issuing PIV, CAC, and derived credentials to identities already proofed and bound upstream, renewing and re-keying them before expiration, and revoking them the moment a subject separates, loses a card, or is compromised. It stands up the internal revocation infrastructure and performs the certificate-path and revocation-status checking that keeps every active credential trustworthy at authentication time, and it defines the fallback procedures that keep authentication possible when that infrastructure or the connectivity to it is unavailable. Where User Authentication Controls decides which authenticators the program accepts, this outcome puts those authenticators in subjects' hands and keeps their validity current for their working life.

**NIST Control Mapping:**

- **IA-5 (partial):** this outcome owns only the person-entity PKI-credential slice of authenticator management, being PIV/CAC issuance, renewal, and revocation; password-based authenticator management under IA-5(1) is owned by Password Security (User Authentication Controls), and non-person authenticator and secret management is owned by Non-Person Entity Identity Protection.
- **IA-5(2) (partial):** this outcome covers only the internally issued PIV/CAC side of PKI-based authentication, constructing the certificate path to the program's own trust anchor and checking revocation status against the program's own OCSP/CRL infrastructure. The external-issuer side of the same control, trust-chain construction to an external anchor and revocation checking against external OCSP/CRL, is owned by External PKI Trust and Sponsorship (Identity Platform and Management), whose mapping already cites IA-5(2) (partial) and names this outcome as the internal counterpart, the two differing only in whose revocation infrastructure is queried. A third partial claim on the same enhancement sits outside the person-entity pair with Application and Service Account Identities (Non-Person Entity Identity Protection), whose Certificate-Based Credentials activity applies PKI-backed certificate authentication to service accounts rather than to people.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** issuance, renewal, revocation, and status checking all run on the program's own enterprise identity and PKI infrastructure wherever that infrastructure is hosted.
- **Air-Gapped/Isolated:** internally issued PIV/CAC, offline-distributed CRLs, and locally cached revocation data all function inside an isolated enclave, where the PIV-denied and degraded-connectivity fallback case matters most.
- **Cyber-Physical System (OT/ICS):** omitted. Issuance is to person entities, and the supporting issuance and status-checking infrastructure is enterprise identity infrastructure rather than the OT device identity that OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection handles.

**Affected Components:**

- **Human Authentication:** the PIV, CAC, and FIDO2 authenticators issued, renewed, and revoked here are what human subjects present at access time.
- **PKI/Certificate Authority:** the program's own trust anchor, together with the internal OCSP responder or CRL distribution point that Credential Status Checking (OCSP/CRL) stands up and operates.
- **Device/Workstation:** the hardware authenticators this outcome provisions are held and presented at the user's workstation, which carries the reader and credential middleware they depend on.

**Security Impact:** High

#### ID-2.2.1: PIV/CAC Credential Issuance

**Description:** Issue and provision the PIV, CAC, and FIDO2 authenticators selected by Phishing-Resistant Authenticator Selection to identities already proofed and bound under Identity Proofing and Enrollment, without re-proofing the subject.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is the downstream consumer that Phishing-Resistant Authenticator Selection (User Authentication Controls) names as owning the physical issuance and provisioning of the authenticator types it selects; it issues credentials to identities already established by Identity Proofing and Enrollment rather than re-proofing them, consistent with how Derived/Mobile Credentials binds to the already-proofed identity. Derived and mobile form factors are issued by that separate activity; this activity covers physical PIV/CAC and FIDO2 hardware issuance.

#### ID-2.2.2: Credential Revocation and Renewal

**Description:** Revoke a subject's credentials on separation, loss, or compromise and renew or re-key them before expiration so that every active PIV/CAC remains valid and every credential no longer entitled to trust is promptly rendered untrusted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Revocation on separation acts on the same recorded-termination signal that drives Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality), extending that signal to the subject's PKI credential; the revocation state this activity produces is what Credential Status Checking (OCSP/CRL) then publishes and queries at authentication time.

#### ID-2.2.3: PIV-Denied and Degraded-Connectivity Fallback

**Description:** Define the fallback authentication procedures that apply when PIV/CAC issuance or validation infrastructure is unavailable or connectivity to revocation services is degraded, and document them in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is distinct from Fallback/Step-Up Authenticator Policy (User Authentication Controls): that activity defines the general policy for when a weaker authenticator may substitute for the primary one, whereas this one specifically handles the resilience case where the PIV/CAC infrastructure itself is unavailable or the connectivity needed to check revocation status is degraded. One such fallback is the locally cached revocation data IA-5(2) permits.

It is especially relevant to Air-Gapped/Isolated and intermittently connected deployments, where continuous access to online revocation services cannot be assumed.

#### ID-2.2.4: Credential Status Checking (OCSP/CRL)

**Description:** Stand up and operate the internal OCSP responder or CRL distribution point that publishes PIV/CAC revocation status, and validate internally issued PIV/CAC at authentication time by constructing the certificate path to the program's trust anchor and confirming revocation status against it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity operates the internal-issuer side of the outcome's IA-5(2) (partial) mapping, mirroring External Credential Validation and Revocation Checking (External PKI Trust and Sponsorship) on the internal trust anchor: where that activity checks externally issued credentials against external revocation infrastructure, this one checks internally issued PIV/CAC against the program's own. It consumes the revocation state produced by Credential Revocation and Renewal so that a credential revoked there stops authenticating on the next status check.

### ID-2.3: Single Sign on (SSO)

**Description:** Single Sign on (SSO) consolidates authentication so that a subject proves themselves once against the centralized identity platform and gains federated access to the applications onboarded behind it, rather than maintaining separate credentials per application. It plans the federation approach (selecting the protocols, deciding how applications are onboarded, and scoping how far a single authenticated session is shared) and then integrates each in-scope application against the platform to realize that plan, pinning the protocol-level settings that decide whether an assertion the platform never issued is accepted as though it had. By routing application authentication through one authoritative platform, it removes the credential sprawl and inconsistent enforcement that per-application authentication produces.

**NIST Control Mapping:**

- **IA-2(10) (full):** the enhancement asks for exactly one thing, a single sign-on capability provided across an organization-defined set of accounts and services, and this outcome delivers both halves of it: SSO Planning defines that set by selecting the federation protocols and fixing the application onboarding strategy and session-sharing scope, and SSO Configuration integrates each in-scope application against the platform so a subject authenticates once and reaches all of them. No other outcome in the corpus claims the enhancement, so nothing here is shared or double-counted.
- **SI-10 (partial):** carried by SSO Protocol Configuration Hardening, covering the validity checking performed on an assertion or token as an information input: verifying its signature against a pinned algorithm and key, checking its audience, recipient, in-response-to, nonce, and validity window against the request that produced it, and rejecting the structural manipulations, signature wrapping and algorithm confusion among them, that make a message parse one way for the signature verifier and another for the consumer. It is partial because SI-10 is held across the corpus by several disjoint claimants each scoped to the input class it validates, the Network and Environment domain's Web Application Firewall and the Application domain's API Security Testing among them, while this outcome's pair of claims is scoped to the federation assertions and protocol messages that establish an SSO session, an input class no other outcome inspects.
- **SI-10(5) (partial):** carried by the same activity and split from the SI-10 claim by which half of that activity's scope it describes, this one covering the complementary restriction of those inputs to trusted sources and approved formats: an allowlist of exact redirect URIs, an allowlist of the issuers whose assertions will be considered at all, and a fixed protocol profile outside which a message is refused before it is parsed. It is partial on the same footing as the SI-10 claim above.
- **Declined:** IA-2 and the multi-factor and authenticator-strength enhancements enforced at the SSO entry point are not reopened here. The base is already mapped full by Centralized Identity Platform (Identity Platform and Management) and those enhancements are mapped by User Authentication Controls, and per the Full vs. Partial Satisfaction rule (the introduction's Control Mapping Methodology) a control already claimed full by one outcome should not be re-cited partial by another that merely delivers or federates that same authentication, which is exactly what this outcome does with IA-2 itself. IA-2(10) is a distinct obligation about the existence of the single sign-on capability, not a restatement of that authentication.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** federation is established between the centralized identity platform and the applications onboarded behind it wherever both are hosted.
- **Air-Gapped/Isolated:** internal applications can federate to an internally hosted identity platform inside the enclave, so the outcome applies there unchanged.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy devices generally cannot participate in federated web SSO.

**Affected Components:**

- **Directory/Platform Core Infrastructure:** the centralized identity platform acting as identity provider is where the federation protocols are selected and where their hardened protocol settings are pinned.
- **Human Authentication:** the subject proves themselves once, and that single authentication is what this outcome carries across every onboarded application.
- **Application/API:** each in-scope application is integrated as a relying party by SSO Configuration and carries its own half of the protocol hardening.

**Security Impact:** Moderate

#### ID-2.3.1: SSO Planning

**Description:** Select the federation protocols (SAML/OIDC), define the application onboarding strategy, and determine the session-sharing scope for SSO, and document them in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The planning here presumes the centralized platform stood up by Centralized Identity Platform (Identity Platform and Management) as the identity provider SSO federates against; the session-sharing scope decided here bounds how far one authenticated session reaches, while the lifetime of that session is governed downstream by Session and Token Lifetime Policy (Continuous Authentication). The onboarding strategy fixed here is what defines the set of accounts and services IA-2(10) leaves to the organization, making this activity the scoping half of the outcome's IA-2(10) (full) mapping and SSO Configuration the delivery half.

#### ID-2.3.2: SSO Configuration

**Description:** Integrate each in-scope application against the centralized identity platform using the selected federation protocol so that users authenticate once and receive federated access to the onboarded applications.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity federates applications against the platform provided by Centralized Identity Platform rather than configuring per-application credentials, delivering the already-satisfied IA-2 authentication (Centralized Identity Platform) and its enhancements (User Authentication Controls) to each onboarded application rather than re-satisfying them. What it does contribute, together with SSO Planning, is the outcome's IA-2(10) (full) mapping: the integration performed here is what makes the single sign-on capability real for a given application rather than merely scoped.

The authenticator strength enforced at the SSO entry point is the phishing-resistant authenticator policy defined by User Authentication Controls, so onboarding an application to SSO inherits that enforcement rather than defining its own.

What it configures is the federation relationship; the protocol-level settings that decide which assertions that relationship will accept are hardened by SSO Protocol Configuration Hardening.

#### ID-2.3.3: SSO Protocol Configuration Hardening

**Description:** Harden the federation protocol configuration on the identity platform and on each onboarded application by pinning the signature algorithms and keys an assertion must verify against, validating its audience, recipient, in-response-to, nonce, and validity window on every consumption, allowlisting exact redirect URIs and accepted issuers, requiring proof key for code exchange on every authorization-code flow, and refusing unsolicited identity-provider-initiated assertions.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries both of the outcome's SI-10 (partial) and SI-10(5) (partial) mappings, the first for the validity checks it performs on an assertion or token once received, the second for the trusted-source and approved-format restrictions it applies before one is considered at all. Its subject is the least visible failure mode in this outcome: SSO Planning and SSO Configuration can each be executed correctly and still leave a federation in which an assertion the identity platform never issued is honored as though it had been, which turns one compromised application, or one attacker-registered client, into authentication as any user of any application behind the same platform. The settings are not interchangeable and none of them substitutes for another. Verifying a signature without pinning the algorithm and key leaves an assertion that declares no algorithm, or a token that declares a symmetric one, verifiable against material the attacker supplies; checking the signature but not the audience and recipient lets an assertion legitimately issued for one application be presented at another; and checking both but not the in-response-to and nonce correlation lets a captured assertion be replayed at the application it was issued for. Signature-wrapping resistance is a property of the consuming library rather than a setting, so a library that cannot be shown to resist it is what needs replacing. Transport protection of the channel these messages traverse is a network-pillar concern and is not claimed here, and IA-2(10) is not reopened, the existence of the single sign-on capability being what SSO Planning and SSO Configuration already deliver.

It is Level 1 where its two siblings are Level 2 because it is conditionally mandatory: a program that stands this outcome up at all cannot leave the federation unhardened, the exposure being a path to full-tenant compromise rather than a merely weaker posture.

### ID-2.4: Non-Privileged Access Control

**Description:** Non-Privileged Access Control establishes the role and group model that governs what an ordinary, non-privileged identity is entitled to reach, defining the minimal default permissions every identity holds before any role is assigned, the platform-provided and program-defined roles that grant scoped access beyond that default, and the group-based access control baseline that ties those roles to resource access. It is the authoritative, single definition of the non-privileged half of the program's access model, built once here so that downstream outcomes assemble and assign these roles and groups rather than reinventing them: Entitlement Management (Identities and Entitlements Lifecycle) assembles them into access packages and External User Access Authorization Mapping (External PKI Trust and Sponsorship) draws on them for external users, neither defining a parallel scheme. Keep every role and the default baseline scoped to least privilege, so that access is granted by deliberate role assignment rather than accumulated by default.

**NIST Control Mapping:**

- **AC-3(7) (partial):** cited rather than the bare AC-3 base because this outcome implements exactly a role-based access control policy, being the platform-defined and custom non-privileged roles and the group-based baseline that binds them to resources. It is partial because this outcome owns only the non-privileged half of that policy, the privileged roles being owned by the sibling Privileged Access Control outcome (Privileged Access Management), and the two are tracked jointly to satisfy the control.
- **AC-6 (partial):** Default Permissions embodies the least-privilege baseline for non-privileged identities, while least privilege is also enforced across other outcomes, including Identities and Entitlements Lifecycle's permissions right-sizing.
- **AC-14 (full):** the framework's first citation of the control, carried by Unauthenticated Action Inventory, which identifies the actions permitted without identification or authentication and documents the justification for each.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the role catalog, default permission baseline, and group model are defined on the enterprise identity platform wherever that platform is hosted.
- **Air-Gapped/Isolated:** roles, groups, and default permissions all apply inside an isolated enclave unchanged.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy devices do not participate in the enterprise identity-platform infrastructure this role model lives on.

**Affected Components:**

- **Identity Lifecycle and Governance:** the default permission baseline, role catalog, and group model this outcome defines are the governance artifacts every downstream entitlement assignment and access recertification is evaluated against.

**Security Impact:** High

#### ID-2.4.1: Default Permissions

**Description:** Define the minimal baseline set of permissions every non-privileged identity receives by default before any role is assigned, holding that baseline to least privilege, and document it in the AMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline is the least-privilege floor the outcome's AC-6 (partial) mapping rests on: an identity with no role assigned should reach only what every member of the program legitimately needs, so that all further access is an explicit, auditable role grant rather than a default. Control Type is Documentation because the deliverable is the determination itself, recorded in the AMP for an assessor to read, in the same shape as Administrative Tier Model Definition (Privileged Access Workstations and Administrative Tiering); applying the resulting baseline is configuration performed on the platform Centralized Identity Platform stood up, not a separate technical control of this activity's.

#### ID-2.4.2: Platform-Defined Non-Privileged Roles

**Description:** Catalog and adopt the out-of-the-box non-privileged roles the identity platform ships, mapping each to the program's access needs and disabling those that grant more than a non-privileged identity should hold, and document the resulting catalog in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Adopting the platform's built-in roles first keeps the model close to the vendor's supported baseline; Custom Non-Privileged Roles extends it only where a genuine access need has no platform-provided equivalent.

#### ID-2.4.3: Custom Non-Privileged Roles

**Description:** Design and build program-defined non-privileged roles for the access needs the platform's built-in roles do not cover, scoping each to the minimum permissions its function requires, and document the resulting catalog in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Custom roles are built only where Platform-Defined Non-Privileged Roles leaves a genuine gap; each is held to least privilege so it does not become a broad catch-all role that erodes the model.

#### ID-2.4.4: Non-Privileged Group Access Control (GBAC) Baseline

**Description:** Define the group-based access control baseline that ties the platform-defined and custom non-privileged roles to resource access, establishing the standard groups, their role assignments, and the resources each group reaches, and document the resulting baseline in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This baseline completes the role and group model by binding roles to resources through groups; it carries the group-membership half of the outcome's AC-3(7) (partial) mapping, and the groups defined here are the same units Entitlement Management (Identities and Entitlements Lifecycle) assembles into assignable access packages rather than a separate scheme.

#### ID-2.4.5: Unauthenticated Action Inventory

**Description:** Identify every action a user can perform on the system without identifying or authenticating, document the justification for each, and remove any that lacks one.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-14 (full) mapping. In most classified programs the honest inventory is close to empty: the logon banner and the logon screen itself, and perhaps an emergency function the mission requires before authentication. Writing that down is the control, and what it catches is the endpoint someone exposed for a health check or a status page without anyone deciding it should be reachable anonymously.

### ID-2.5: Adaptive, Risk-Based Access Control

**Description:** Adaptive, Risk-Based Access Control owns the access-time decision layer that evaluates identity, device, location, and risk-score signals against defined policy at the moment access is requested and renders an allow, deny, or step-up-authentication decision. It stands up the policy engine that performs that evaluation and defines the risk-based policies the engine enforces, turning the identity-threat and physical-logical anomaly signals that detection produces into enforcement rather than alerts alone. Where earlier outcomes decide who an identity is and what role it holds, this outcome decides, per access attempt and in light of current risk, whether that access proceeds as-is, is denied, or must be reproven.

**NIST Control Mapping:**

- **AC-3(13) (partial):** cited rather than the bare AC-3 base because the policy engine enforces access on the combination of subject, device, location, and risk attributes evaluated at request time, which is precisely attribute-based access control. It is partial because this outcome covers the identity-layer, access-time slice of ABAC, while attribute-based enforcement at the data and application layers is the Data domain's Attribute-Based Data and Application Access Enforcement (ABAC) (Data Awareness and Classification).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the policy engine evaluates enterprise identity access wherever that access is brokered.
- **Air-Gapped/Isolated:** an isolated enclave can still run the engine on locally available signals, and the physical-logical correlation input is especially relevant there.
- **Cyber-Physical System (OT/ICS):** omitted. The engine operates on enterprise identity access rather than on OT device access.

**Affected Components:**

- **Human Authentication:** the allow, deny, or step-up decision is rendered against a human identity at the moment it requests access, and the step-up branch sends that identity back to re-prove itself.
- **Application/API:** the engine's decision is enforced in front of the applications and APIs the identity is attempting to reach.

**Security Impact:** Moderate, since phishing-resistant authentication and the static role model still gate every access when the adaptive policy layer is missing.

#### ID-2.5.1: Adaptive, Risk-Based Access Tool Deployment

**Description:** Deploy the adaptive access policy engine (a conditional-access or equivalent decision service) that evaluates identity, device, location, and risk-score signals at the moment access is requested and renders an allow, deny, or step-up-authentication decision.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The engine is the enforcement point that consumes the identity risk signals from Identity Platform Protection Tool Deployment (Identity Platform Threat Detection and Hardening) and the physical-logical anomaly signal from Physical-Logical Access Correlation (Physical and Logical Access Convergence); standing up the engine is the automated decision mechanism, while the policies it evaluates are defined by Adaptive, Risk-Based Access Policy Definition.

#### ID-2.5.2: Adaptive, Risk-Based Access Policy Definition

**Description:** Define the risk-based access policies the engine enforces (the risk thresholds, signal combinations, and resource-sensitivity conditions that map to an allow, deny, or step-up-authentication outcome), and document them in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** By defining the attribute and risk conditions the engine evaluates, this activity is what delivers the outcome's AC-3(13) (partial) mapping; the step-up decisions it specifies invoke the authenticator-strength policy set by Fallback/Step-Up Authenticator Policy (User Authentication Controls), and the ongoing session-level response to mid-session risk change is owned separately by Continuous Authentication.

### ID-2.6: Continuous Authentication

**Description:** Continuous Authentication owns the session-lifecycle trust layer that keeps re-evaluating an already-authenticated identity for as long as its session lasts, rather than trusting the initial login until the session simply expires. It continuously scores each active session's risk from ongoing signals and, as that score changes mid-session, takes graduated session-level action: forcing step-up re-authentication when risk rises, revoking the session and its tokens outright when risk becomes severe, expiring sessions and rotating tokens on a bounded lifetime regardless of risk, binding each issued token to the client that holds it so a stolen one is useless anywhere else, and propagating every one of those decisions to the applications holding an already-issued token in near-real time rather than at its next expiry. Keep this layer distinct from the access-time policy decision Adaptive, Risk-Based Access Control renders: that outcome decides whether a new access proceeds, while this one governs what happens to trust inside a session that is already open.

**NIST Control Mapping:**

- **AC-12 (partial):** cited at the base-control level because this outcome automatically terminates active sessions on both of the conditions the control anticipates, a risk-driven trigger event (Session/Token Revocation on Risk Change) and an elapsed lifetime or idle timeout (Session and Token Lifetime Policy), and no AC-12 enhancement describes those triggers more specifically than the base does. Continuous Access Evaluation carries that termination through to the resource rather than leaving it at the identity platform, since an access token already issued to an application is honored until it expires unless the application is told otherwise, so it contributes to the same claim rather than opening one of its own. The claim is corrected from full to partial to record a second, disjoint population this outcome's mechanisms do not reach: an AI agent's task-scoped credential from Task-Scoped Credential Issuance (AI Agent Identities) is minted and expires outside the identity platform's session-risk-scoring and SSO machinery entirely, and that population's own duration limit, termination, and re-authorization path is held by that outcome's Agentic Session Timeout and Forced Termination, the two claims tracked jointly before the control is treated as satisfied across the domain.
- **IA-11 (full):** Step-Up Re-Authentication Triggers, together with the lifetime-driven re-authentication Session and Token Lifetime Policy forces, is the authoritative implementation of requiring a user to re-authenticate under defined circumstances.
- **SC-23 (partial):** carried by two activities, the short bounded lifetimes and token and refresh-token rotation set by Session and Token Lifetime Policy, which limit how long a captured session artifact stays useful, and Token Binding and Proof-of-Possession, which makes that artifact unusable away from the client it was issued to at all. The control's own subject is protection of session authenticity against adversary-in-the-middle interception and session hijacking, which is precisely the post-authentication token-theft technique the second of those addresses, and all of it remains distinct from the authenticator-exchange replay resistance IA-2(8) covers at User Authentication Controls. The claim stays partial because SC-23 also touches session mechanisms in the application and network and environment domains beyond identity-platform session handling.
- **IA-10 (full):** the framework's first citation of the control, carried by Step-Up Re-Authentication Triggers, which requires a subject to re-prove at a stronger authenticator under the risk circumstances the session scoring defines, the enhancement-free base control's whole obligation.
- **AC-11 (full), AC-11(1) (full):** the framework's first citations of the control, carried by Device Lock: locking the device after a defined period of inactivity or on the user's request, retaining the lock until the user re-authenticates, and concealing what was on the display while locked.
- **AC-10 (full):** the framework's first citation of the control, carried by Concurrent Session Limits, which limits the number of concurrent sessions per account and account type.
- **Declined:** none of SC-23's enhancements describes this outcome's scope more precisely than the base does, so none is claimed: SC-23(1) covers invalidation of session identifiers at logout, SC-23(3) session-identifier uniqueness and randomness, and SC-23(5) the certificate authorities permitted to verify session establishment.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** session scoring, step-up, revocation, and lifetime enforcement apply to the enterprise identity-platform and federated-application sessions wherever those sessions are established.
- **Air-Gapped/Isolated:** sessions inside an isolated enclave still carry bounded lifetimes and can be scored and terminated on locally available signals.
- **Cyber-Physical System (OT/ICS):** omitted. Session scoring and termination operate on enterprise identity-platform and federated-application sessions that OT and legacy devices do not hold.

**Affected Components:**

- **Human Authentication:** the sessions this outcome scores, steps up, and revokes are the ones a human subject's authentication produced, and a step-up trigger sends that subject back through the authenticator policy to re-prove.
- **Application/API:** Continuous Access Evaluation propagates revocation to the onboarded applications already holding an issued token, and Token Binding and Proof-of-Possession is enforced per application and client.

**Security Impact:** Moderate, because initial phishing-resistant authentication and bounded session lifetimes still limit what a hijacked session can reach.

#### ID-2.6.1: Session Risk Scoring

**Description:** Continuously compute a per-session risk score for each already-active session from ongoing signals (including the identity threat signals produced by Identity Platform Protection Tool Deployment, device posture, and behavioral and location changes), and document the scoring inputs and thresholds in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is the ongoing-scoring engine the other three activities act on: it is the named downstream consumer of the identity risk signals from Identity Platform Protection Tool Deployment (Identity Platform Threat Detection and Hardening), reusing those same signals for in-session scoring rather than only at access time, where Adaptive, Risk-Based Access Control consumes them. It scores trust continuously for the life of a session, and its threshold crossings are what fire Step-Up Re-Authentication Triggers at moderate risk and Session/Token Revocation on Risk Change at severe risk.

#### ID-2.6.2: Step-Up Re-Authentication Triggers

**Description:** Configure the identity platform to force step-up re-authentication when a session's risk score crosses a defined mid-session threshold, requiring the subject to re-prove at the authenticator strength set by Fallback/Step-Up Authenticator Policy.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the in-session execution mechanism that Fallback/Step-Up Authenticator Policy (User Authentication Controls) names as carrying out its access-time enforcement, invoking the authenticator strength that policy sets whenever a step-up fires; it does at mid-session what Adaptive, Risk-Based Access Policy Definition does at access time. Within this outcome it is the lower-severity response: it demands re-proof of the existing session rather than killing it, whereas Session/Token Revocation on Risk Change ends the session outright once risk exceeds the point where re-proof is sufficient.

#### ID-2.6.3: Session/Token Revocation on Risk Change

**Description:** Configure the identity platform to automatically revoke an active session and invalidate its issued tokens when its risk score crosses a severity threshold beyond which step-up re-authentication is no longer sufficient, forcing a full new authentication.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Where Adaptive, Risk-Based Access Control refuses a new access at request time, this activity applies the same finality inside the session, killing one already in progress when Session Risk Scoring reports severe risk.

It is deliberately the higher-severity response than Step-Up Re-Authentication Triggers, terminating the session and invalidating its tokens rather than merely requiring re-proof, and it contributes to the outcome's AC-12 (full) mapping alongside the lifetime-driven termination in Session and Token Lifetime Policy.

What it invalidates is the session at the identity platform; Continuous Access Evaluation is what makes that invalidation take effect at the applications already holding a token from it.

#### ID-2.6.4: Continuous Access Evaluation

**Description:** Establish the critical-event and session-revocation signalling path between the identity platform and its onboarded applications so that an application re-evaluates an already-issued access token against current risk, device, and account state within seconds of a change, rather than honoring that token until its next expiry.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity closes the gap between a revocation decision and its effect. Session/Token Revocation on Risk Change invalidates the session at the identity platform, but an access token already issued to an application is a self-contained artifact that application will keep accepting until it expires, so without this signalling path a disabled account, a revoked session, or a device that has just fallen out of compliance goes on working at the resource for the remainder of the token's lifetime.

Standing the path up is also what lets Session and Token Lifetime Policy set token lifetimes on the risk the program actually accepts rather than on how long it is willing to wait for a revocation to reach the resource.

It contributes to the outcome's AC-12 (full) mapping by carrying termination through to the resource rather than opening a claim of its own, and it is tagged Automate because the re-evaluation is an always-on machine-to-machine exchange that replaces an operator hunting down and terminating individual application sessions by hand after every revocation.

Coverage is bounded by which applications support the signalling protocol; those that do not fall back to the shortest lifetime Session and Token Lifetime Policy will bear.

#### ID-2.6.5: Session and Token Lifetime Policy

**Description:** Define the maximum session lifetime, idle-timeout, and token and refresh-token rotation requirements that govern both direct platform sessions and the SSO-established sessions Single Sign on (SSO) creates, and document them in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Bounded session lifetimes, idle timeouts, and token and refresh-token rotation both terminate sessions on elapsed time and protect session and token authenticity after authentication completes, giving this activity the outcome's SC-23 (partial) mapping and the lifetime-and-idle half of its AC-12 (full) mapping; that post-authentication protection is distinct from the authenticator-exchange replay resistance User Authentication Controls' IA-2(8) (partial) mapping covers.

The lifetimes defined here govern the SSO sessions SSO Planning and SSO Configuration (Single Sign on) establish (those outcomes bound how far a single session is shared but defer its lifetime and replay resistance here) as well as direct platform sessions, rather than either being duplicated per outcome.

The lifetimes set here are also the compensating position wherever Token Binding and Proof-of-Possession cannot be applied, since an unbound token's exposure window is the only remaining variable.

#### ID-2.6.6: Token Binding and Proof-of-Possession

**Description:** Issue session and refresh tokens as proof-of-possession artifacts cryptographically bound to a key the client holds, whether by a client-held key demonstrated at each use, a mutual-TLS-bound certificate, or a device-bound refresh token, so that a token captured in transit or lifted off a compromised host cannot be replayed from anywhere else.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-23 (partial) mapping alongside Session and Token Lifetime Policy, and it answers the technique that most reliably defeats phishing-resistant authentication in practice. Rather than attacking the authentication exchange, which Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) (User Authentication Controls) already hardens against phishing and verifier impersonation, an adversary-in-the-middle proxy or an infostealer on the endpoint takes the session artifact that exchange produced and presents it as a bearer credential from its own host, where nothing about it identifies the holder. Binding defeats that by making possession of the token insufficient without possession of the key it was bound to, and it is enforcement at the session layer rather than the authentication layer, which is why it sits here and not with the IA-2(8) replay-resistance claim User Authentication Controls holds for the exchange itself.

It is Level 2 and High effort because binding depends on client, application, and platform support a program cannot uniformly assume: where an application cannot present a bound token, the compensating position is the shortest lifetime Session and Token Lifetime Policy will bear together with the near-real-time revocation Continuous Access Evaluation propagates, and the population of unbound applications is tracked as residual risk rather than treated as covered.

It is Event-Driven because binding is configured per application as each is onboarded or its client updated, not on a fixed cadence, and it is not tagged Automate, being a standing enforcement property of token issuance rather than a gate that displaces a manual review step.

#### ID-2.6.7: Device Lock

**Description:** Lock each device after the period of inactivity the AMP defines and on the user's request, conceal the display's contents while it is locked, and require the user to re-authenticate before the lock is released.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-11 (full) and AC-11(1) (full) mappings. Device lock is not session termination: the session survives the lock and resumes on re-authentication, which is what distinguishes it from the session termination this outcome already governs under AC-12. The inactivity period is set by the authorization framework's requirement rather than by user preference, and enforced through the device configuration baselines so a user cannot lengthen it.

#### ID-2.6.8: Concurrent Session Limits

**Description:** Limit the number of concurrent sessions each account may hold to the limits the AMP sets, with a tighter limit for privileged accounts, and alert when an account exceeds it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-10 (full) mapping. It is Level 2 because AC-10 is drawn into the High baseline only; where the program's baseline is High, the activity is mandatory. A second concurrent session for an account whose owner is already logged in elsewhere is one of the simplest indicators of a shared or stolen credential, which is why the alert matters as much as the limit.

## ID-3: Non-Person Entity Identity Protection

Non-Person Entity Identity Protection extends the same proofing-to-continuous-trust discipline User Identity Protection applies to humans onto the workloads, service accounts, AI agents, servers, and devices that authenticate without a person present. It establishes native, credential-free identity for cloud workloads and service accounts wherever the platform supports it, falls back to managed and vaulted credentials where it cannot, governs the AI agents that act on the program's behalf as bounded, attributable identities layered on that base credential, authenticates servers and services to each other through mutual TLS, and detects and protects the secrets that non-person authentication still depends on. Where a device or system cannot support any of this (legacy or OT equipment with no native identity capability), this capability closes that gap with network- and gateway-based compensating controls instead.

### ID-3.1: Cloud Workload Identities

**Description:** Cloud Workload Identities establishes native, credential-free identity for the program's cloud workloads by adopting the cloud provider's own workload identity mechanism (managed identities, IAM roles for compute, and equivalents) as the primary way a workload proves itself, rather than issuing it a secret to carry. It right-sizes the permissions those identities hold, integrates application code to authenticate through the platform mechanism instead of an embedded credential, and then actively finds and removes the static credentials that native identity renders unnecessary. Treat the native mechanism as the default for every workload the platform supports, so that a workload's identity is an attribute of the platform it runs on rather than a secret that can be stolen, leaked, or left behind in code.

**NIST Control Mapping:**

- **IA-9 (partial):** cited at the base-control level because its Rev 5 enhancements (the former IA-9(1) and IA-9(2)) were withdrawn and incorporated into the base control, leaving no enhancement that describes this outcome more precisely. It is partial because Cloud Workload Identities covers only the cloud-native workload slice of service identification and authentication, while service-account identity is owned by Application and Service Account Identities and server-to-server authentication by Server and Services Authentication, the three tracked jointly to satisfy the control.
- **AC-6 (partial):** Cloud Workload Identity Permissions right-sizes the permissions of workload identities specifically, serving as the non-person counterpart to the human effective-permissions right-sizing Permissions Management (Identities and Entitlements Lifecycle) performs and to the sibling Service Account Least Privilege, while least privilege is enforced across other outcomes as well.
- **IA-5(7) (partial):** Native/Local Credential Elimination directly implements the prohibition on embedding static authenticators in code and configuration. It is partial because detection and protection of secrets across the wider codebase and non-code surfaces is owned by the Secrets and Credentials Detection and Secrets and Credentials Protection outcomes, whose scanning this outcome's elimination draws on. Those three are the Identity domain's disjoint slice of the enhancement rather than its full claimant set: six further partial claimants hold IA-5(7) at their own surfaces, the Application domain's Secret Scanning, CI Credential and Secrets Management, and Secrets Management Audit, and the Artificial Intelligence domain's Training Code Secret Scanning, Training Credential Secrets Management, and Third-Party/Foundation Model API Dependency Governance, for nine corpus-wide.

**Deployment Type:**

- **Cloud, Hybrid:** native workload identity is a capability of the cloud provider's platform, so the outcome applies wherever the program runs cloud workloads, including the cloud half of a hybrid footprint.
- **On-Premises, Air-Gapped/Isolated, Cyber-Physical System (OT/ICS):** omitted. The fallback managed- and vaulted-credential path for workloads the platform cannot natively identify is owned by Application and Service Account Identities, and OT and legacy device identity by OT/Legacy Device Identity Controls, so those footprints are served by those outcomes rather than here.

**Affected Components:**

- **Compute:** the cloud workloads that hold a native platform identity and whose entitlements Cloud Workload Identity Permissions continuously right-sizes.
- **Cloud Workload/Native Platform Identity:** the managed identities and compute IAM roles Cloud Workload Identity Selection adopts as the program's primary non-person identity model are exactly this component.
- **Application/API:** the application code Cloud Workload Identity Code Authentication Integration rewires to obtain tokens from the platform mechanism, and from which Native/Local Credential Elimination strips the embedded credentials that rewiring renders unnecessary.

**Security Impact:** Moderate, since workloads without native identity fall back to governed service accounts whose secrets are vaulted and rotated.

#### ID-3.1.1: Cloud Workload Identity Selection

**Description:** Select and adopt the cloud provider's native workload identity mechanism (such as managed identities or IAM roles for compute) as the program's primary non-person identity model for every cloud workload the platform can natively identify.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is the selection-and-mandate decision the rest of the outcome builds on: Cloud Workload Identity Code Authentication Integration wires application code to the mechanism chosen here, and Native/Local Credential Elimination removes the static credentials it renders unnecessary. Workloads the platform cannot natively identify fall back to the managed- and vaulted-credential path owned by Application and Service Account Identities rather than being forced onto this mechanism.

#### ID-3.1.2: Cloud Workload Identity Permissions

**Description:** Continuously scope and right-size the permissions granted to each workload identity, removing unused and excessive entitlements so that a workload holds only the access its function requires.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** By continuously pruning the cloud IAM entitlements a managed identity or compute role accumulates, this activity owns the workload slice of the outcome's AC-6 (partial) mapping.

Permissions Management (Identities and Entitlements Lifecycle) names it as one of the non-person least-privilege activities that keep platform permissions matched to function; the three right-sizers it stands beside each cover a different identity type, with Service Account Least Privilege scoping traditional service accounts, Agent Tool/API Access Scoping (AI Agent Identities) scoping the tools, APIs, and data sources an AI agent may reach, and Permissions Management doing the same for human and effective permissions.

That group is the Identity domain's entitlement right-sizing slice and not the control's full claimant set: Non-Privileged Access Control holds AC-6's default-deny floor within the domain, and four further partial claimants hold the control outside it, the Application domain's Least-Privilege CI/Build Infrastructure Access and the Artificial Intelligence domain's Secure Experimentation Environment, Least-Privilege Training Infrastructure Access, and Secure Model Evaluation Environment, for nine corpus-wide.

#### ID-3.1.3: Cloud Workload Identity Code Authentication Integration

**Description:** Integrate application code to obtain its identity and access tokens from the native workload identity mechanism at runtime (through the platform's identity SDK or instance metadata endpoint) rather than reading an embedded or configured credential.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is what makes credential elimination possible: once code authenticates through the mechanism selected by Cloud Workload Identity Selection, the embedded credential it previously relied on becomes dead weight that Native/Local Credential Elimination can safely remove.

On the service-account fallback path, Service Account Code Authentication Integration (Application and Service Account Identities) does the equivalent wiring for a governed service account rather than a native workload identity.

Where the instance metadata endpoint is the retrieval path, harden it as part of this integration rather than treating it as a trusted local service: require the session-token mode (IMDSv2 or the provider's equivalent), set the response hop limit to 1 so a containerized or proxied process cannot reach it indirectly, and disable the legacy unauthenticated endpoint entirely once workloads have migrated. Server-side request forgery against instance metadata is the standard way credentials are stolen from exactly this pattern, and an unhardened endpoint hands an attacker the very credential this outcome exists to keep out of their reach.

#### ID-3.1.4: Native/Local Credential Elimination

**Description:** Find and remove the embedded, static, and locally stored credentials (API keys, connection strings, and passwords) that native workload identity has rendered unnecessary, confirming each workload authenticates solely through its platform identity.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and closes the gap the other three activities open: it draws on the scanning owned by Secrets and Credentials Detection (Agentless Scanning) to locate embedded credentials, then removes them once Cloud Workload Identity Code Authentication Integration has given the workload a credential-free path. It is not tagged Automate because detection is owned by that separate scanning activity and the removal itself is engineering remediation rather than an automated enforcement gate; credentials that genuinely cannot be eliminated are moved into the vaulted path owned by Secrets and Credentials Protection rather than left embedded.

### ID-3.2: Application and Service Account Identities

**Description:** Application and Service Account Identities establishes the fallback, credential-carrying identity path for the workloads and applications that cannot use the native cloud workload identity Cloud Workload Identities provides (on-premises services, workloads on platforms with no native identity mechanism, and cross-boundary integrations) by provisioning traditional service accounts under governed control instead. It creates those accounts through an owned, approved process rather than ad hoc, continuously right-sizes the permissions they hold, and authenticates them with the strongest available credential, preferring certificate-based authentication and vaulting a client secret only where certificates are not possible. Treat this as the managed alternative to native workload identity, so that a workload the platform cannot natively identify still holds a governed, least-privileged, and non-embedded credential rather than an ungoverned secret.

**NIST Control Mapping:**

- **IA-9 (partial):** cited at the base-control level, since its Rev 5 enhancements were withdrawn into the base, and marked partial because this outcome owns the service-account identity slice of service identification and authentication, the fallback for workloads the platform cannot natively identify, while the cloud-native workload slice is owned by Cloud Workload Identities and server-to-server authentication by Server and Services Authentication, the three tracked jointly to satisfy the control.
- **AC-6 (partial):** Service Account Least Privilege right-sizes the permissions of service accounts specifically, the second non-person least-privilege complement Permissions Management (Identities and Entitlements Lifecycle) names alongside Cloud Workload Identity Permissions, and least privilege is enforced across other outcomes as well.
- **IA-5(2) (partial):** Certificate-Based Credentials makes certificate-based, PKI-backed authentication the preferred authenticator for service accounts. It is partial because the residual client-secret path (Client Secret Fallback) and the vaulting and rotation of those secrets are owned by Secrets and Credentials Protection, and the underlying certificate issuance and lifecycle by the Data domain's key management; the enhancement's two person-entity slices are held by External PKI Trust and Sponsorship for externally issued PIV/CAC and partner-agency credentials and by Credential Management for internally issued PIV/CAC, so the three claims split by whose certificates are validated and for which subject population.
- **AC-2(3) (partial):** cited for Non-Person Entity Account Recertification, which disables the non-person identities that have fallen out of association with an owner or with a purpose, two of the four disabling conditions the enhancement enumerates. It is a disjoint slice rather than a share of the claim Account Lifecycle and Identity Data Quality (Identity Platform and Management) holds on the same enhancement: that outcome reaches its two conditions through a recorded termination and an inactivity scan, and neither mechanism works on a non-person entity, whose owner's departure produces no signal the identity platform sees and whose constant automated activity means it never registers as dormant however long its purpose has been over. It is a third slice of the enhancement rather than a second, the Operate pillar's Automated Containment and Isolation Procedures holding the policy-violation condition for an account an incident has established as compromised, and all three are tracked jointly.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** service accounts exist wherever workloads authenticate without native platform identity, isolated enclaves included, where the governed provisioning, right-sizing, and certificate or vaulted-secret credentialing all apply unchanged.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy device identity falls to OT/Legacy Device Identity Controls, which establishes identity for devices that cannot hold a governed service account at all.

**Affected Components:**

- **Compute:** the on-premises services, unsupported-platform workloads, and cross-boundary integrations that run under a governed service account rather than a native platform identity.
- **Application and Service Account Identity:** the accounts themselves, provisioned by Service Account Creation, trimmed by Service Account Least Privilege, credentialed by Certificate-Based Credentials or Client Secret Fallback, and re-attested by Non-Person Entity Account Recertification.
- **Application/API:** the application code Service Account Code Authentication Integration wires to read its credential from the certificate store or the secrets vault at runtime rather than from configuration or source.

**Security Impact:** Moderate, since vaulting and rotation in Secrets and Credentials Protection and recertification in Access Reviews partly contain an ungoverned service account.

#### ID-3.2.1: Service Account Creation

**Description:** Provision service accounts only through a governed request-and-approval process (each with a named owner, a defined purpose, and a lifecycle bound to that purpose) rather than ad hoc, and document the provisioning process in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Everything else in this outcome rests on this governed-provisioning decision, the service-account counterpart to Cloud Workload Identity Selection (Cloud Workload Identities), which mandates the native mechanism for workloads the platform can identify; accounts created here are then right-sized by Service Account Least Privilege and credentialed by Certificate-Based Credentials or Client Secret Fallback.

#### ID-3.2.2: Service Account Least Privilege

**Description:** Continuously review and trim the entitlements each service account holds, revoking those left unused or exceeding its function so the account retains only the access it genuinely needs.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Service accounts on the fallback path accumulate entitlements the same way any principal does, so this activity keeps trimming theirs to what each account's function needs, delivering the service-account portion of the outcome's AC-6 (partial) mapping.

It sits alongside Cloud Workload Identity Permissions, which trims the same kind of platform entitlements for native workload identities, and Agent Tool/API Access Scoping (AI Agent Identities), which restricts an agent's reachable tools and APIs, all three named by Permissions Management (Identities and Entitlements Lifecycle) as the non-person least-privilege activities that parallel its own right-sizing of human and effective permissions.

Those four activities carry the Identity domain's entitlement right-sizing slice of AC-6 rather than the whole control: Non-Privileged Access Control holds its default-deny floor within the domain, and the Application domain's Least-Privilege CI/Build Infrastructure Access and the Artificial Intelligence domain's Secure Experimentation Environment, Least-Privilege Training Infrastructure Access, and Secure Model Evaluation Environment hold it at their own surfaces, for nine partial claimants corpus-wide.

#### ID-3.2.3: Certificate-Based Credentials

**Description:** Configure service accounts to authenticate with certificate-based credentials wherever the platform and application support them, in preference to shared client secrets, as the strongest available authenticator for this fallback path.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(2) (partial) mapping, making PKI-backed certificate authentication the preferred credential for service accounts; the certificate issuance and lifecycle it depends on are owned by the Data domain's key management, and the residual case where certificates cannot be used falls to Client Secret Fallback rather than being forced onto this path.

#### ID-3.2.4: Client Secret Fallback

**Description:** Where certificate-based authentication is not possible, issue the service account a client secret and store it in the secrets vault through NPE Credential Vault Integration (Secrets and Credentials Protection) rather than leaving it in application configuration or source.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is the residual path taken only when Certificate-Based Credentials cannot be used, not a default; the secret it issues is vaulted and rotated by NPE Credential Vault Integration and Automated Secret Rotation (Secrets and Credentials Protection) rather than held in configuration, and application code reads it at runtime through Service Account Code Authentication Integration.

#### ID-3.2.5: Service Account Code Authentication Integration

**Description:** Integrate application code to obtain the service account's credential from its certificate store or the secrets vault at runtime, rather than reading an embedded or hard-coded secret from configuration or source.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Where Cloud Workload Identity Code Authentication Integration (Cloud Workload Identities) wires code to the native platform mechanism, this activity is its fallback-path pair: it wires code to the certificate store or vaulted secret established by Certificate-Based Credentials and Client Secret Fallback, keeping the credential out of configuration and source in either case.

#### ID-3.2.6: Non-Person Entity Account Recertification

**Description:** Re-attest every service account, workload identity, and agent identity on a defined cadence against a named, currently employed owner and a still-valid business purpose, and disable those failing either test rather than waiting for them to fall dormant.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-2(3) (partial) mapping and exists because the two mechanisms that catch a stale human account both fail on a non-person one. Deprovisioning-on-Termination Automation acts on a recorded separation, and no separation is ever recorded for a service account whose owner left the program; Orphaned and Dormant Account Remediation scans for inactivity, and a service account is by nature never inactive, its automated caller continuing to authenticate on schedule long after anyone remembers what it is for. Access Reviews likewise reaches human entitlements attested by a manager, and no manager attests a workload identity. The ownership record this activity tests is the one Service Account Creation established at provisioning, the one Agent Identity Registration (AI Agent Identities) records for an agent, and for a cloud workload identity the resource ownership Resource Tagging and Ownership Strategy (Asset Management, Device and Infrastructure) carries; the recertification scope deliberately reaches all three non-person populations rather than only this outcome's, since a single review of every non-person identity is what makes the gap closeable at all.

It is distinct from Service Account Least Privilege, which trims what an account holds while assuming it should still exist, where this one asks whether it should.

It is not tagged Automate: enumerating the population and its last-used and ownership data is tooling, but the attestation that a purpose is still valid is a judgment an owner makes.

### ID-3.3: AI Agent Identities

**Description:** AI Agent Identities governs the autonomous and semi-autonomous AI agents the program runs as first-class non-person identities, layering agent-specific controls on top of the base credential an agent must already hold (a native cloud workload identity from Cloud Workload Identities or a governed service account from Application and Service Account Identities) rather than re-establishing that base identity itself. Register each agent as its own governed identity, issue it short-lived task-scoped credentials, continuously right-size the tools and data sources it may reach, admit only vetted external tool-providing servers into that reachable set and monitor each one for drift after approval, bind its actions to the principal that invoked them, bound each session to a maximum duration with forced termination and human re-authorization to resume, and gate its high-risk actions behind human approval. Treat the agent as a bounded, attributable actor whose blast radius, reachable capabilities, and irreversible actions are all constrained by design, so that a manipulated or misbehaving agent cannot act beyond the task it was given.

**NIST Control Mapping:**

- **AC-6 (partial):** Agent Tool/API Access Scoping right-sizes which tools, APIs, and data sources an agent identity may invoke: it is the tool-calling counterpart that joins Cloud Workload Identity Permissions (Cloud Workload Identities), Service Account Least Privilege (Application and Service Account Identities), and Permissions Management (Identities and Entitlements Lifecycle) as the fourth of the Identity domain's non-person and human least-privilege activities, whose joint tracking covers this domain's entitlement right-sizing slice rather than the whole control, which Non-Privileged Access Control also holds partial inside the domain and four outcomes hold partial in the Application and Artificial Intelligence domains, as Agent Tool/API Access Scoping's own guidance records.
- **AU-10 (partial):** cited at the base-control level for Delegated Authority Attribution, which binds each agent action to the human or system principal that invoked it. The base control is the closest fit because its own definition already covers "a process acting on behalf of an individual" performing an action (precisely the agent on-behalf-of chain), whereas its Rev 5 enhancements narrow to concerns this activity does not own (AU-10(1) and AU-10(2) bind and validate an information producer's identity to produced data, AU-10(3) maintains chain of custody as information transfers between organizations, and AU-10(4) validates a reviewer's identity), none describing agent action attribution more precisely than the base.
- **AC-3(2) (partial):** High-Risk Action Human Approval Gate requires a second, human approver before an agent executes a defined set of high-risk or irreversible actions, while the broader enforcement of access restrictions is satisfied across other outcomes.
- **AC-12 (partial):** Agentic Session Timeout and Forced Termination bounds every agent session to a maximum duration and forces termination, re-authorization, or suspension on the conditions the base control anticipates, a second, disjoint population from the Identity domain's Continuous Authentication, which holds the control for the human, SSO-mediated session it terminates on inactivity, elapsed lifetime, or a risk-driven trigger; an agent's task-scoped credential is minted and expires outside that platform's session machinery entirely, so the population this activity terminates is not one Continuous Authentication's mechanisms ever see. Continuous Authentication's own mapping is corrected from full to partial to record the split, and the two claims are tracked jointly before the control is treated as satisfied across the domain.
- **SA-9 (partial):** claimed for the admission of external tool-providing servers into an agent's reachable set and for the ongoing monitoring of an admitted server's declared tool catalog, one of five populations the framework divides the control between: the Manage pillar's Contract Security Requirements holds the clause content and compliance monitoring for the general provider population, the Application domain's External Runtime Service and Client-Side Code Governance holds the same monitoring for the conventional external services an application calls in its request path, and the Artificial Intelligence domain's Third-Party/Foundation Model API Dependency Governance holds it for a foundation-model API vendor, and the Governance domain's Inherited Control Validation holds it for the providers whose controls the authorization inherits; this outcome's population is the external, dynamically-discovered tool-providing server an agent's tool-calling loop reaches, whose catalog of callable actions and their descriptions is asserted by the server itself at connection time rather than fixed by the client code that calls it, which is what makes an unvetted or since-altered server a distinct risk from a conventional API dependency rather than an instance of one. All five are disjoint by population and tracked together. What SA-9 adds here is the boundary decision of which servers may ever contribute a tool to the reachable set and the standing confirmation that a server already admitted has not changed since it was.
- **Declined:** IA-9 is deliberately not claimed. An AI agent authenticates using the base non-person identity established by Cloud Workload Identities or Application and Service Account Identities, so the service-identification-and-authentication control those outcomes track jointly with Server and Services Authentication is already satisfied before this outcome begins, and extending that three-way joint claim to a fourth outcome would double-count the same authentication rather than describe a distinct one; this outcome adds an agent-governance layer above that identity, not a new service identity. AC-6 is likewise not reopened for what an agent may draw from an admitted server's catalog, that scoping remaining Agent Tool/API Access Scoping's, and neither SI-15 nor AC-4 is claimed for the specific call dispatched once a server is reached, both being held by the sibling Agentic Tool-Call/Action Output Validation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** AI agents run wherever their host compute runs, including locally hosted models inside an isolated enclave, where task-scoped issuance, tool scoping, server vetting, attribution, and human approval gating all still apply.
- **Cyber-Physical System (OT/ICS):** excluded. The human-approval gate for an AI-generated action reaching an OT or safety-critical actuation path is a second, disjoint AC-3(2) population the Artificial Intelligence domain's OT and Safety-Critical AI Governance holds, reaching any AI system's output rather than only an agent identity's own tool-calling actions.

**Affected Components:**

- **Compute:** the host infrastructure an agent and its tool-calling loop run on, whose base credential the agent inherits from Cloud Workload Identities or Application and Service Account Identities.
- **AI Agent Identity:** the governed agent identity itself, established by Agent Identity Registration and then bounded by task-scoped issuance, tool scoping, attribution, and the high-risk action gate.
- **Application/API:** the tools, APIs, and data sources an agent invokes, whose reachable set Agent Tool/API Access Scoping continuously right-sizes.
- **Third-Party Runtime Service Dependency:** the external tool-providing servers an agent connects to, admitted by External Tool-Provider Registration and Approval and watched for catalog change by Tool-Provider Catalog Drift Detection.

**Security Impact:** Moderate, since an agent without these controls still acts only through the least-privilege base identity it holds from Cloud Workload Identities or Application and Service Account Identities.

#### ID-3.3.1: Agent Identity Registration

**Description:** Provision each AI agent as its own governed non-person identity (never a person account or a shared generic service account), recording its owning team, purpose, underlying model, and the tools and data sources it is authorized to reach, and document the registration process in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Registration is the foundational governance step the rest of the outcome depends on, the agent-specific analog to Service Account Creation (Application and Service Account Identities) and Cloud Workload Identity Selection (Cloud Workload Identities): it names the agent as its own identity rather than disguising it as a person account or a shared generic service account.

It carries no independent control citation of its own; the agent still authenticates through the base credential owned by those outcomes, and the identity registered here is then bounded by Task-Scoped Credential Issuance, External Tool-Provider Registration and Approval, Agent Tool/API Access Scoping, Tool-Provider Catalog Drift Detection, Delegated Authority Attribution, Agentic Session Timeout and Forced Termination, and High-Risk Action Human Approval Gate.

The governance approval recorded here is also the re-approval path Agent Tool/API Access Scoping's guidance names for a material change to what is registered, a new tool, a new data source, or the removal of a prohibited action, rather than a second approval workflow defined separately. Where the underlying model is a specific trained version the Artificial Intelligence domain fields, this registration and that domain's Model Registration and Inventory Logging are two distinct records rather than duplicates of one another, the agent identity governed here and the model version it runs on being different subjects, and a program tracing an agent's full lineage reads both.

#### ID-3.3.2: Task-Scoped Credential Issuance

**Description:** Issue each agent short-lived, task- or session-scoped credentials sized to the job at hand rather than a standing broad role, so that a manipulated or misbehaving agent's blast radius is bounded to that session.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is a provisioning-and-foundation control that carries no independent outcome-level citation: it deliberately does not extend the AC-2(6) joint tracking that Permissions Management (Identities and Entitlements Lifecycle), Just in Time Access, and OT/Legacy Scheduled Maintenance-Window Access (both Privileged Access Management) already share, since those govern time-bound elevation of a human's standing privilege rather than the per-session sizing of an agent's credential. The short-lived credential it issues is the scoped, task-bound credential that High-Risk Action Human Approval Gate then gates at the action level, and it is sized against the tool and data-source scope maintained by Agent Tool/API Access Scoping.

ConMon Activity is Continuous because issuance runs as an always-on runtime path that mints and expires a credential per task, in the same sense as Automatic Expiration (Just in Time Access) and Application Consent Control (Identity Platform Protection), rather than a configuration revisited when some event triggers it.

#### ID-3.3.3: External Tool-Provider Registration and Approval

**Description:** Register each external tool-providing server an agent may connect to as its own reviewed entry, recording its operator, the tool catalog and data access it declares, and the residency and trust terms it is held to, and block an agent from adding a server's tools to its reachable set until that entry is approved.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-9 (partial) mapping for the admission element and is tagged Automate because the block is an enforced condition on which servers may contribute a tool at all, evaluated before Agent Tool/API Access Scoping ever right-sizes what is drawn from an admitted server's catalog.

It is closer in kind to Application Consent Control (OAuth/SaaS) than to Dependency Review: both a delegated-access OAuth grant and a tool-providing server are third parties an autonomous actor reaches without a human reading the transaction, and both are gated on the same principle, that the party asking for reach is reviewed before, not after, an agent or a user identity can act through it.

The distinguishing risk this activity is built for is that a tool-providing server declares its own catalog of callable actions and their descriptions at connection time, and an agent's tool-selection behavior is steered by reading that declaration as part of its own context, so an unreviewed server is not merely an unverified dependency, it is an unreviewed input to the agent's own reasoning. It is Level 1 because the outcome's other reachability controls, Agent Tool/API Access Scoping among them, presuppose a server has already cleared this gate and have nothing to right-size a tool grant against otherwise.

#### ID-3.3.4: Agent Tool/API Access Scoping

**Description:** Continuously right-size which tools, APIs, and data sources each agent identity may invoke, removing unused and excessive tool grants so that an agent can reach only the capabilities its task requires.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** What this activity right-sizes is different in kind from its AC-6 siblings: rather than platform IAM entitlements, it governs the set of tools, APIs, and data sources an agent identity is permitted to invoke, contributing the agent-scoping quarter of the outcome's AC-6 (partial) mapping.

Cloud Workload Identity Permissions (Cloud Workload Identities) and Service Account Least Privilege (Application and Service Account Identities) prune the platform permissions of workload and service-account identities, and Permissions Management (Identities and Entitlements Lifecycle) does the same for human and effective permissions; this activity joins those three as the fourth of the Identity domain's entitlement right-sizing activities, applying the same continuous, tool-driven discipline to an agent's reachable capabilities. Those four are not AC-6's full claimant set: Non-Privileged Access Control holds the control's default-deny floor within this domain, and four further partial claimants hold it outside, the Application domain's Least-Privilege CI/Build Infrastructure Access and the Artificial Intelligence domain's Secure Experimentation Environment, Least-Privilege Training Infrastructure Access, and Secure Model Evaluation Environment, for nine corpus-wide.

This activity governs what an agent may draw from a server already admitted by External Tool-Provider Registration and Approval; whether the server itself may be reached at all is that activity's question, not this one's.

Right-sizing runs in one direction, removing what an agent no longer needs; the opposite direction, an agent's scope growing to include a new tool, a new data source, or the removal of a prohibited action, is a materially different event this activity does not gate. A material change of that kind routes back through the governance approval Agent Identity Registration recorded at initial registration rather than taking effect the moment this activity's right-sizing pass would otherwise admit it.

#### ID-3.3.5: Tool-Provider Catalog Drift Detection

**Description:** Record a hash or signed baseline of each admitted server's declared tool catalog, names, descriptions, and parameter schemas at approval time, compare it against what the server presents on each connection, and hold any changed entry out of the agent's reachable set until it clears re-review.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-9 (partial) mapping for the ongoing-monitoring element, the same element Third-Party/Foundation Model API Dependency Governance's Vendor Security Posture Monitoring holds for a foundation-model API vendor, applied here to a tool catalog rather than a compliance attestation.

A server that passed review at admission is not guaranteed to still be the server an agent is calling months later: its operator can change what a tool does, widen the data a parameter accepts, or rewrite a description to carry an embedded instruction, none of which requires a new connection or trips any credential-based control, since the server-level trust decision External Tool-Provider Registration and Approval made is never revisited by anything else in this outcome.

Comparison runs against the declaration itself rather than against observed call behavior, which is Agentic Tool-Call/Action Output Validation's concern; what this activity catches is the catalog changing under an agent that has not yet made a call against the new entry.

#### ID-3.3.6: Delegated Authority Attribution

**Description:** Bind every agent action back to the human or system principal that invoked it through an on-behalf-of chain, so that each action is attributable to an accountable party rather than to the agent alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity owns the outcome's AU-10 (partial) mapping: AU-10 is cited at the base-control level because its definition already covers "a process acting on behalf of an individual" performing an action (exactly the agent on-behalf-of chain this activity builds), whereas its Rev 5 enhancements narrow to bindings this activity does not own: AU-10(1) and AU-10(2) bind and validate an information producer's identity to produced data, AU-10(3) maintains chain of custody as information moves between organizations, and AU-10(4) validates a reviewer's identity, none describing action attribution more precisely than the base.

It is partial because the underlying audit-logging infrastructure that captures and retains these attribution records is owned elsewhere, specifically by the Detection domain's Application/API Logging and its Agentic AI Tool-Call and Action Logging activity, which writes the principal this activity resolves into the structured record of what the agent actually did; this activity owns only the binding of each agent action to its invoking principal.

#### ID-3.3.7: High-Risk Action Human Approval Gate

**Description:** Require a human-in-the-loop approval before an agent executes any action in a defined set of high-risk or irreversible operations, rather than permitting fully autonomous execution.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(2) (partial) mapping and is distinct from Just in Time Access (Privileged Access Management): Just in Time Access governs identity elevation (whether a human may hold a privileged role for a bounded window), whereas this activity gates action-level execution for an agent identity that already holds its scoped, task-bound credential from Task-Scoped Credential Issuance, requiring a human approver before a defined set of high-risk or irreversible actions run.

It is closer in kind to a change-approval workflow or step-up authentication than to JIT role activation, so it should not be read as redundant with the privileged-access elevation path. It is partial because it enforces dual authorization only for the enumerated high-risk agent actions, not as a blanket second-approver requirement across all access.

#### ID-3.3.8: Agentic Session Timeout and Forced Termination

**Description:** Define a maximum session duration per agentic deployment, automatically terminate any session that exceeds it, suspend a session and alert the ISSO if its action sequence approaches a prohibited action boundary before the duration limit is reached, require human re-authorization, logged with the authorizing individual and timestamp, before a suspended or timed-out session resumes, and document the duration limits and boundary-approach thresholds in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-12 (partial) mapping and is the time-bound complement to Task-Scoped Credential Issuance rather than a restatement of it: that activity sizes what a session's credential can reach, and this one bounds how long the session holding that credential may run before it is terminated regardless of what it has or has not yet done. A short-lived credential that a session simply re-mints on expiry is not a bounded session, it is an unbounded one wearing a rotation schedule, which is the gap this activity closes.

The scope-boundary-approach condition is what separates this activity from an ordinary idle or maximum-lifetime timeout: an agent's action sequence can approach a prohibited action named in Agent Identity Registration's scope record well before the session's duration limit is reached, and a session left running to its timeout in that state has already spent the time between the approach and the timeout unsupervised. Suspension on that condition routes to the same human decision point High-Risk Action Human Approval Gate uses for an enumerated high-risk action, so a program does not build a second approval mechanism to resume what the first one would otherwise gate outright.

It is tagged Automate because duration tracking, termination, and the scope-boundary-approach comparison are enforced runtime conditions rather than a review of a sampled session log, the same allocation Task-Scoped Credential Issuance's own runtime path uses. Threshold calibration, how long a session may run and how close an approach to a boundary must come before suspending, is reviewed annually and adjusted from red team findings and operational experience, on the same cadence Red Team Exercise Scoping and Scheduling (Artificial Intelligence domain) uses for its own recurrence.

### ID-3.4: Server and Services Authentication

**Description:** Server and Services Authentication establishes how servers and services prove their identity to one another when they communicate, so that a service accepts connections only from and initiates connections only to endpoints it can cryptographically authenticate rather than trusting any peer that can reach it on the network. It requires TLS with a valid server certificate at every service endpoint, defines which client certificates and trust anchors each service will accept, and enforces mutual TLS so both endpoints authenticate each other before exchanging data. Treat mutual authentication as the target state for service-to-service communication, so that identity, not network reachability, determines which services may talk to which.

**NIST Control Mapping:**

- **IA-9 (partial):** cited at the base-control level, its Rev 5 enhancements having been withdrawn into the base, and partial because this outcome owns the server-to-server authentication slice of service identification and authentication, where services mutually prove their identity before exchanging data, while the cloud-native workload slice is owned by Cloud Workload Identities and the service-account identity slice by Application and Service Account Identities, the three tracked jointly to satisfy the control. Mutual TLS is the fullest expression of that authentication, with TLS Authentication for Services providing the server-side half.
- **SC-17 (partial):** Client Application Certificate Trust configures each service to accept only approved trust anchors and client certificates. It is partial because the issuance, distribution, and lifecycle of those certificates are owned by the Data domain's key management, specifically Certificate Policies and Integration for the issuance and certificate-authority integration slice and Certificate Lifecycle and Revocation for the revocation and status-publication slice, while this outcome owns only the trust-anchor selection that governs which client applications a service will authenticate; the three slices are tracked together and none is independently sufficient.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** services authenticate to one another in every environment, isolated enclaves included, where server certificates, trust anchors, and mutual TLS are all configured against locally operated PKI.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy device authentication is served instead by OT/Legacy Device Identity Controls, whose devices cannot present the certificates this outcome's endpoints exchange.

**Affected Components:**

- **Compute:** the servers hosting the service endpoints that present a certificate and validate their peer's before exchanging data.
- **Network Infrastructure:** the service-to-service connection paths on which mutual authentication replaces network reachability as the basis for trust.
- **Application/API:** the service endpoints themselves, configured by TLS Authentication for Services and Client Application Certificate Trust and enforced bidirectionally by Mutual TLS.

**Security Impact:** High

#### ID-3.4.1: TLS Authentication for Services

**Description:** Configure each service endpoint to present a valid server certificate and require TLS for all inbound connections, so that clients can cryptographically authenticate the service they are connecting to.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity provides the server-side half of the outcome's IA-9 (partial) authentication, letting a client prove which service it reached; Mutual TLS then extends that into bidirectional authentication by adding client-side proof, and the encryption of the resulting channel is a network-pillar concern rather than this outcome's.

#### ID-3.4.2: Client Application Certificate Trust

**Description:** Define and configure the set of trust anchors and client certificates each service will accept, so that only approved client applications can authenticate to it, and document the trust configuration in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** By restricting each service to approved trust anchors, this activity carries the outcome's SC-17 (partial) mapping and establishes the client trust that Mutual TLS enforces; the issuance and lifecycle of the certificates themselves are owned by the Data domain's key management, through Certificate Policies and Integration and Certificate Lifecycle and Revocation, so this activity owns only which client applications a service is configured to accept.

#### ID-3.4.3: Mutual TLS

**Description:** Enforce mutual TLS on service-to-service connections so that both endpoints present and validate certificates against the trust established by Client Application Certificate Trust, authenticating each other before exchanging data.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is the fullest expression of the outcome's IA-9 (partial) mapping: it builds on the server-side authentication of TLS Authentication for Services and the trust anchors defined by Client Application Certificate Trust to make both endpoints prove their identity, so that service-to-service trust rests on cryptographic identity rather than network reachability.

### ID-3.5: Secrets and Credentials Detection

**Description:** Secrets and Credentials Detection finds the secrets and credentials that end up exposed despite the program's efforts to keep them out of code and configuration, across both the source surfaces developers control and the non-code surfaces where secrets leak incidentally. Scan repositories, source, and configuration for embedded secrets without requiring an agent on every system, and separately monitor chat, ticketing, logs, object storage, and container images for credentials that surface there. Treat detection as the safety net beneath prevention, so that a secret which slips past the developer workflow or the native-identity design is still found and driven to remediation rather than left standing.

**NIST Control Mapping:**

- **IA-5(7) (partial):** Agentless Scanning detects the embedded static authenticators the enhancement prohibits. It is partial because removal of those credentials is owned by Native/Local Credential Elimination (Cloud Workload Identities) and their protection by Secrets and Credentials Protection, the three tracked jointly as the Identity domain's disjoint slice of the enhancement, with this outcome supplying the detection Native/Local Credential Elimination's guidance names as the scanning it draws on. That slice is not the whole of IA-5(7): six further partial claimants hold it at their own surfaces, the Application domain's Secret Scanning, CI Credential and Secrets Management, and Secrets Management Audit, and the Artificial Intelligence domain's Training Code Secret Scanning, Training Credential Secrets Management, and Third-Party/Foundation Model API Dependency Governance, for nine corpus-wide.
- **SI-4 (partial):** cited at the base-control level because no SI-4 enhancement describes secrets-exposure monitoring more specifically than the base does, and partial because this outcome covers only the secrets-exposure slice of the program's broader system monitoring, which is otherwise satisfied across other domains.
- **Declined:** AU-13 is considered and not claimed. Secrets Exposure Monitoring watches internal organizational systems (chat, ticketing, logs, object storage, and container images) for unauthorized secret exposure, not the external open-source and public information sites AU-13 addresses, which is why the monitoring maps to SI-4 instead.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** source, logs, and collaboration surfaces exist in every environment, isolated enclaves included, where both the agentless repository scan and the non-code surface monitoring run against locally held systems.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy device identity is left to OT/Legacy Device Identity Controls, whose devices hold no source, repository, or collaboration surface for a secret to leak into.

**Affected Components:**

- **Compute:** the systems Agentless Scanning inspects without an installed agent, and the hosts whose logs Secrets Exposure Monitoring watches for exposed credentials.
- **Object/File Storage:** one of the non-code surfaces Secrets Exposure Monitoring covers, where a credential left in an object store would otherwise stand undetected.
- **Artifact/Model Registry:** the container images Secrets Exposure Monitoring inspects for credentials baked in at build time.
- **Application/API:** the source code, repositories, and application configuration Agentless Scanning inspects for embedded secrets.

**Security Impact:** Moderate, because it is the detective backstop to the vaulting, rotation, and native identity that keep secrets out of code in the first place.

#### ID-3.5.1: Agentless Scanning

**Description:** Deploy tool-driven, agentless scanning that inspects source code, repositories, and configuration for embedded secrets and credentials without requiring an installed agent on each system, flagging every exposure for remediation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and is the scanning mechanism Native/Local Credential Elimination (Cloud Workload Identities) names as the source it draws on to locate embedded credentials; its agentless, pipeline-integrated model lets it cover source and repositories broadly without an agent on every system. It is the code-and-repository counterpart to Secrets Exposure Monitoring, which covers the non-code surfaces this scan does not reach.

#### ID-3.5.2: Secrets Exposure Monitoring

**Description:** Monitor the non-code surfaces where secrets leak incidentally (chat and collaboration tools, ticketing systems, logs, object storage, and container images) for exposed credentials, distinct from the source and repository surfaces Agentless Scanning covers.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and is deliberately scoped to the surfaces Agentless Scanning does not reach: a secret pasted into a chat channel, attached to a ticket, printed to a log, left in an object store, or baked into a container image is not embedded in application source, so it is caught here rather than by the code-and-repository scan. No Automate tag applies: this is a sensor watching surfaces nobody was reviewing by hand in the first place, so it adds detection coverage rather than displacing a manual step from an engineering pipeline, which is the test the tag turns on.

### ID-3.6: Secrets and Credentials Protection

**Description:** Secrets and Credentials Protection governs how the non-person-entity secrets that authentication still depends on are stored, delivered, rotated, and watched once native, credential-free identity is not an option. Bring those secrets under a central vault, rotate them automatically on a defined cadence, give developers a workflow that retrieves them from the vault rather than hardcoding them, and continuously monitor how they are consumed and rotated. Treat the vault as the single place an NPE secret lives, so that a credential which must exist at all is protected, short-lived, and accounted for rather than embedded, static, and forgotten.

**NIST Control Mapping:**

- **IA-5(6) (partial):** NPE Credential Vault Integration stores non-person-entity authenticators in a protected vault, Automated Secret Rotation limits each authenticator's exposure window by refreshing it on a cadence, and Secrets Continuous Monitoring confirms that protection holds. It is partial because the enhancement's other slices are held outside this domain by the Application domain's CI Credential and Secrets Management, covering the build system's own authenticators, and the Artificial Intelligence domain's Training Credential Secrets Management and Third-Party/Foundation Model API Dependency Governance, covering training-pipeline and external model API credentials, while the vault and HSM infrastructure these activities depend on, and the monitoring of that infrastructure itself, are owned by the Data domain's key and secrets management.
- **IA-5(7) (partial):** vaulting and the developer workflow together keep secrets from being embedded unencrypted in source and configuration. It is partial because detection of embedded secrets is owned by Secrets and Credentials Detection and their removal by Native/Local Credential Elimination (Cloud Workload Identities), the three tracked jointly as the Identity domain's disjoint slice of the enhancement, with this outcome providing the vaulted destination Native/Local Credential Elimination's guidance names for credentials that cannot be eliminated. Six further partial claimants hold IA-5(7) outside this domain, the Application domain's Secret Scanning, CI Credential and Secrets Management, and Secrets Management Audit, and the Artificial Intelligence domain's Training Code Secret Scanning, Training Credential Secrets Management, and Third-Party/Foundation Model API Dependency Governance, for nine corpus-wide.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** vaulted NPE secrets exist wherever workloads authenticate without native identity, isolated enclaves included, where vault integration, scheduled rotation, the developer workflow, and consumption monitoring all apply unchanged.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy device identity is owned by OT/Legacy Device Identity Controls, whose device credentials are rotated on maintenance windows rather than held and refreshed through this outcome's vault.

**Affected Components:**

- **Compute:** the workloads and hosts that retrieve a vaulted secret at runtime and whose consumption patterns Secrets Continuous Monitoring watches.
- **Application and Service Account Identity:** the service-account client secrets, API keys, connection strings, and machine certificates NPE Credential Vault Integration brings under the vault and Automated Secret Rotation refreshes.
- **Application/API:** the application code and developer workflow that read secrets from the vault rather than from configuration or source, established by Developer Workflow for Secrets.

**Security Impact:** Moderate, since native workload identity removes most secrets outright and Secrets and Credentials Detection catches the ones that leak.

#### ID-3.6.1: NPE Credential Vault Integration

**Description:** Integrate non-person-entity credentials (service-account client secrets, API keys, connection strings, and machine certificates) into the secrets vault so that every NPE secret is stored in and retrieved from the vault rather than held in application configuration or source.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's IA-5(6) and IA-5(7) (partial) mappings and is the vault integration that Client Secret Fallback (Application and Service Account Identities) names as the destination for the client secret it issues; it owns the wiring of NPE credentials into the vault, while the vault and HSM infrastructure itself is owned by the Data domain's key and secrets management rather than provisioned here. It is the plumbing that NPE consumers read through, distinct from Developer Workflow for Secrets, which governs how developers interact with that plumbing during development.

#### ID-3.6.2: Automated Secret Rotation

**Description:** Automatically rotate vaulted non-person-entity secrets on a defined cadence and on demand after suspected exposure, updating both the stored credential and its consumers without manual intervention, and document the rotation cadence in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's IA-5(6) (partial) mapping by keeping each authenticator short-lived, and it delivers the rotation that Client Secret Fallback (Application and Service Account Identities) names alongside NPE Credential Vault Integration as what vaults and rotates the client secret it issues.

#### ID-3.6.3: Developer Workflow for Secrets

**Description:** Establish the developer workflow that keeps secrets out of code from the start (pre-commit scanning hooks, local secret retrieval from the vault instead of local files, and guardrails that remove any need to hardcode a secret), and document the workflow in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the human-workflow and tooling-integration layer that prevents a secret from being hardcoded in the first place, distinct from NPE Credential Vault Integration, which owns the vault plumbing itself, and from Agentless Scanning (Secrets and Credentials Detection), which is the safety net that catches whatever slips through this workflow. Its pre-commit hooks are a local guardrail for the developer rather than the authoritative pipeline scan Agentless Scanning provides, so the two reinforce each other rather than duplicate.

Control Type is Process because what this activity delivers is a documented working practice developers follow, the hooks and vault-retrieval helpers being the tooling that supports that practice rather than an enforced setting; the enforcing scan is Agentless Scanning's, and the vault plumbing is NPE Credential Vault Integration's, both correctly Technical.

#### ID-3.6.4: Secrets Continuous Monitoring

**Description:** Continuously monitor how non-person entities consume and rotate vaulted secrets (verifying that rotation occurs on schedule, that secrets are retrieved from the vault as intended, and that access patterns are not anomalous), distinct from the Data domain's monitoring of the vault infrastructure itself.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity reinforces the outcome's IA-5(6) (partial) protection posture by confirming that Automated Secret Rotation actually runs on cadence and that vaulted secrets are consumed as intended, surfacing anomalous access for response. It is deliberately scoped to the secrets-consumption and rotation layer, complementing but distinct from the Data domain's Secrets Vault Protection and Monitoring, which watches the health and integrity of the vault and HSM system itself rather than how non-person entities use it, and whose Secrets Vault Monitoring and Threat Detection activity names this activity as the other side of that boundary.

### ID-3.7: OT/Legacy Device Identity Controls

**Description:** OT/Legacy Device Identity Controls establishes identity for the operational-technology and legacy devices that cannot run an identity agent, present a modern credential, or complete the human proofing and enterprise PKI processes the person- and workload-identity outcomes depend on. Remediate the vendor-default credentials these devices ship with, verify their identity through network-layer signals and their placement within the network and environment domain's IT/OT zone-and-conduit segmentation, and, where a device cannot authenticate on its own at all, front it with a gateway that holds and presents credentials on its behalf. For devices that can support lightweight certificates, manage a constrained certificate lifecycle suited to their limits, and tie credential rotation to scheduled maintenance windows so that securing a device never disrupts the operational process it runs.

**NIST Control Mapping:**

- **IA-3 (partial):** the on-point control for this outcome: Network-Based Device Identity Verification identifies and authenticates OT and legacy devices through network-layer signals and their zone-and-conduit placement, and Gateway-Based Credential Proxying extends that identification to devices that cannot present any credential of their own. It is partial because the IT/OT segmentation these mechanisms rest on is owned by the network and environment domain, and enterprise device identification for modern, agent-capable endpoints is owned by Network Access Control (NAC/802.1X) (Network Management and Segmentation, Network and Environment), which holds IA-3 partial for authenticating a device at the point of network admission; the two claims split by device population and are tracked jointly.
- **IA-3(1) (partial):** cryptographic device authentication is achieved for these devices only indirectly, by way of Gateway-Based Credential Proxying, which presents cryptographic credentials on a device's behalf, and Constrained-Device Certificate Lifecycle Management, which issues the lightweight certificates capable devices can use, while the majority of OT and legacy devices substitute the non-cryptographic network signals of IA-3's base authentication instead.
- **IA-5 (partial):** Default Credential Remediation delivers the base control's change-default-authenticators requirement for these devices and Credential Rotation via Maintenance Windows rotates those authenticators thereafter, while person-entity authenticator management is owned by Credential Management and non-person secret management by Secrets and Credentials Protection.

**Deployment Type:**

- **On-Premises, Hybrid, Air-Gapped/Isolated:** these are the environments where OT and legacy equipment actually runs, isolated enclaves and the gateway bridges that cross into cloud identity included.
- **Cyber-Physical System (OT/ICS):** included, and this is the one Non-Person Entity Identity Protection outcome that includes it rather than excluding it to here. This outcome is the device-identity counterpart deliberately excluded from the human-facing identity outcomes, and the named destination for the Cyber-Physical System (OT/ICS) exclusions in Identity Proofing and Enrollment, External PKI Trust and Sponsorship, and Credential Management.
- **Cloud:** omitted, since the devices themselves are never cloud-hosted.

**Affected Components:**

- **OT/ICS Device:** the operational-technology and legacy equipment whose vendor-default credentials Default Credential Remediation replaces and whose constrained certificates Constrained-Device Certificate Lifecycle Management manages.
- **Network Infrastructure:** the switch ports, zones, and conduits Network-Based Device Identity Verification anchors device identity to, and the gateways and protocol-translation proxies Gateway-Based Credential Proxying places in front of unauthenticable devices.
- **OT/Legacy Device Identity:** the device identity this outcome establishes by network signal, proxied credential, or lightweight certificate, and rotates on maintenance windows thereafter.

**Security Impact:** Moderate, since OT and legacy devices sit behind segmentation and window-bound maintenance access that partly contain a device still carrying vendor-default credentials.

#### ID-3.7.1: Default Credential Remediation

**Description:** Inventory the OT and legacy devices that ship with vendor-default or well-known credentials, replace each default credential with a unique managed one, and record the remediated devices and any that cannot be changed.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IA-5 (partial) mapping and closes the most basic, highest-risk OT/legacy gap: the vendor-default credential a device ships with and often keeps for its entire service life. Devices whose defaults genuinely cannot be changed are fronted by Gateway-Based Credential Proxying rather than left with a known credential standing, and the unique credentials issued here are subsequently rotated by Credential Rotation via Maintenance Windows.

#### ID-3.7.2: Network-Based Device Identity Verification

**Description:** Verify the identity of OT and legacy devices that cannot present a modern credential through network-layer signals (MAC address, traffic and protocol fingerprinting, and switch-port binding) anchored to each device's assigned zone and conduit within the network and environment domain's IT/OT segmentation.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-3 (partial) mapping and is the primary substitute for native device authentication when a device can neither run an agent nor present a credential: identity is inferred from network-layer signals and enforced by where the device sits in the network and environment domain's zone-and-conduit segmentation. It is the network-based mechanism that OT/Legacy Authentication Compensating Controls (User Authentication Controls) names as what its human-operator compensating controls lean on, and it complements Gateway-Based Credential Proxying, which covers devices that cannot be authenticated even by inference.

It is not tagged Automate because it operates as an ongoing identity sensor across the OT network rather than as a pipeline-integrated gate that replaces a specific manual review step.

#### ID-3.7.3: Gateway-Based Credential Proxying

**Description:** Where a device cannot authenticate on its own at all, place a gateway or protocol-translation proxy in front of it that holds and presents a managed credential to the identity platform on the device's behalf, so the device is reachable only through the authenticated gateway.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-3(1) (partial) mapping and contributes to its IA-3 (partial) mapping: the gateway achieves the cryptographic, credentialed authentication the device itself cannot, presenting it to the identity platform and confining the device behind an authenticated chokepoint. It is the gateway-based mechanism named alongside network-based verification in OT/Legacy Authentication Compensating Controls, and it takes over for devices Default Credential Remediation cannot reach and Network-Based Device Identity Verification cannot authenticate even by inference.

#### ID-3.7.4: Constrained-Device Certificate Lifecycle Management

**Description:** For OT and legacy devices that can support lightweight certificates but not the full enterprise PKI lifecycle, manage a constrained certificate lifecycle (longer validity, simplified enrollment, and maintenance-window renewal adapted to their compute and operational limits), coordinating issuance with the Data domain's key management and documenting the adapted lifecycle in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's IA-3(1) (partial) mapping for the middle tier of devices: those able to hold a lightweight certificate but unable to complete the enterprise PKI process Certificate-Based Credentials (Application and Service Account Identities) assumes. The certificate issuance and revocation infrastructure it draws on is owned by the Data domain's key management, adapted here to the operational limits of constrained hardware; it sits between the credential-less devices served by Network-Based Device Identity Verification and the no-credential-capability devices served by Gateway-Based Credential Proxying.

#### ID-3.7.5: Credential Rotation via Maintenance Windows

**Description:** Because many OT devices cannot have credentials rotated live without disrupting an operational process, schedule rotation of their remediated credentials, gateway credentials, and constrained certificates to align with planned maintenance windows rather than a continuous cadence, and document the rotation schedule in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the remainder of the outcome's IA-5 (partial) mapping and is the OT counterpart to Automated Secret Rotation (Secrets and Credentials Protection): where that activity rotates vaulted NPE secrets continuously, rotation here is deliberately window-bound and not tagged Automate because live rotation would disrupt the operational process the device runs. It coordinates with the Privileged Access Management capability's OT/Legacy Scheduled Maintenance-Window Access so that device-credential rotation and human maintenance access ride the same planned windows.

## ID-4: Privileged Access Management

Privileged Access Management governs the smaller set of identities and sessions that can change a system's security posture, building on the standing identity and authentication foundation the Identity Platform and Management, User Identity Protection, and Non-Person Entity Identity Protection capabilities already establish. It spans how privileged roles are defined and grouped, how administrative tiering and dedicated privileged workstations constrain where those roles may be exercised and which credentials may cross which boundary, how elevation is granted just-in-time rather than as standing access, how the shared administrative credentials that cannot be role-activated at all are instead vaulted, brokered, and recorded, how OT and legacy systems that cannot support live elevation instead bind privileged access to scheduled maintenance windows, how break-glass emergency access is provisioned and tightly monitored for the rare case normal elevation paths cannot reach, and how third-party vendor support access is approved, scoped, and audited. Where the prior identity capabilities answer who an identity is and how it authenticates, this one answers when and for how long that identity may hold elevated capability. The diagram below traces the standard elevation path, from role definition through to automatic expiration, with the OT/legacy, emergency, and third-party populations that don't fit that path shown as alternate routes into the same monitored active state.

```mermaid
%%| label: fig-pam-elevation
%%| caption: Figure 2-1: Privileged Access Elevation Flow
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"standard elevation path"| LB(" ")
        LC(" ") -.->|"alternate path for a specific population"| LD(" ")
    end

    ROLE["Privileged Access Control<br/>role definition and grouping<br/>ID-4.1"] --> REQUEST["Just in Time Access<br/>elevation request<br/>ID-4.3"]
    REQUEST --> PAW["Privileged Access Workstations<br/>and Administrative Tiering<br/>ID-4.2"]
    PAW --> VAULT["Privileged Credential Vaulting<br/>and Session Brokering<br/>ID-4.4"]
    VAULT --> ACTIVE(["Time-boxed active session<br/>monitored and recorded"])
    ACTIVE --> EXPIRE(["Automatic expiration<br/>back to standing state"])

    OT["OT/Legacy Scheduled<br/>Maintenance-Window Access<br/>ID-4.5"] -.-> ACTIVE
    EMERG["Emergency Access<br/>break-glass<br/>ID-4.6"] -.-> ACTIVE
    THIRD["Access Process for<br/>Third-Party Support<br/>ID-4.7"] -.-> ACTIVE
```

### ID-4.1: Privileged Access Control

**Description:** Privileged Access Control establishes the role and group model that governs elevated, security-consequential access. Three pieces make up that model: the platform-provided privileged roles the identity platform ships, the custom privileged roles built to cover administrative needs those do not reach, and the group-based access control baseline that binds those roles to the resources they administer. Defined once here, this privileged role set is the authoritative source that Just in Time Access later activates on demand rather than redefining, while Non-Privileged Access Control (User Identity Protection) governs the corresponding non-elevated half of the program's access model. Scope every privileged role to least privilege, so that elevated capability comes from a deliberate, narrowly defined role rather than a broad administrative grant.

**NIST Control Mapping:**

- **AC-3(7) (partial):** cited rather than the bare AC-3 base because this outcome implements precisely a role-based access control policy for elevated access: the platform-defined and custom privileged roles together with the group-based baseline that binds them to resources. It is partial because those elevated roles are only half of that RBAC policy, Non-Privileged Access Control (User Identity Protection) governing the non-privileged roles, and the two outcomes are tracked jointly to satisfy the control.
- **AC-6(5) (full):** defining the privileged role set and constraining, through the GBAC baseline, which roles may hold elevated capability is exactly the restriction of privileged accounts to organization-defined roles that the enhancement calls for. Reducing standing privilege by granting those roles only on demand is a separate matter handled under AC-2(6) by Just in Time Access, outside the scope of this enhancement.
- **AC-2(7) (partial):** cited for the enhancement's first clause, establishing and administering privileged user accounts in accordance with a role-based access scheme, which is exactly what the platform-defined and custom privileged roles and the group-based baseline constitute. The remaining clauses are held elsewhere and tracked jointly with this outcome, with Access Reviews owning the monitoring of privileged role assignments and the revocation of assignments no longer appropriate, and the Operate pillar's Identity Change Tracking owning the as-they-occur monitoring of changes to roles and attributes.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the privileged role model is enterprise identity-platform infrastructure, so it applies wherever that platform is operated, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** excluded. The role model does not reach the OT and legacy devices themselves, whose privileged maintenance access instead runs through OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Privileged Access Management:** the platform-defined roles, custom roles, and group-based baseline this outcome establishes are themselves the program's privileged access model, and the authoritative role set Just in Time Access later activates rather than redefines.

**Security Impact:** High

#### ID-4.1.1: Platform-Defined Privileged Roles

**Description:** Catalog and adopt the out-of-the-box privileged roles the identity platform ships, mapping each to the program's administrative needs and disabling those that grant broader elevation than any role legitimately requires, and document the resulting catalog in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Adopting the platform's built-in privileged roles first keeps the model close to the vendor's supported baseline, mirroring how Platform-Defined Non-Privileged Roles (User Identity Protection) treats non-privileged access; Custom Privileged Roles extends it only where a genuine administrative need has no platform-provided equivalent.

#### ID-4.1.2: Custom Privileged Roles

**Description:** Design and build program-defined privileged roles for the administrative needs the platform's built-in privileged roles do not cover, scoping each to the minimum elevated permissions its function requires, and document the resulting catalog in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Custom privileged roles are built only where Platform-Defined Privileged Roles leaves a genuine gap; each is held to least privilege so it does not become a broad standing administrator role that undermines the AC-6(5) restriction the outcome rests on.

#### ID-4.1.3: Privileged Group Access Control (GBAC) Baseline

**Description:** Define the group-based access control baseline that ties the platform-defined and custom privileged roles to the resources they administer, establishing the standard privileged groups, their role assignments, and the resources each group reaches, and document the resulting baseline in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This baseline binds privileged roles to resources through groups and carries the group-membership half of the outcome's AC-3(7) (partial) mapping; together with the platform-defined and custom role definitions it constrains which roles may hold elevated capability, which is the core of the outcome's AC-6(5) (full) restriction of privileged accounts to organization-defined roles. The privileged groups defined here are the same units Just in Time Access activates on demand and that Entitlement Management (Identities and Entitlements Lifecycle) assembles into assignable access packages, rather than a separate scheme.

### ID-4.2: Privileged Access Workstations and Administrative Tiering

**Description:** Privileged Access Workstations and Administrative Tiering answers where privileged work may be performed and which credentials may touch which systems, closing the exposure a correctly scoped privileged role still leaves open when an administrator signs in with it from the same workstation they read email on. Partition the estate into administrative tiers by the blast radius of what each tier controls, issue dedicated hardened workstations as the only origin from which the highest tiers may be administered, block a credential from authenticating across a tier boundary, and alert on the violations that would collapse the separation. This outcome constrains the origin and reach of the roles Privileged Access Control defines and Just in Time Access activates, so that an elevated role, however narrowly scoped or briefly held, is never exercised from a device carrying general-purpose internet and email risk.

**NIST Control Mapping:**

- **AC-6(2) (full):** the tier model and the logon restrictions that enforce it are precisely the enhancement's requirement that a user holding privileged access use a non-privileged account for nonsecurity functions: an administrator's tier 0 or tier 1 credential cannot authenticate to the tier 2 workstation on which email, browsing, and general productivity happen, so those functions can only be performed with the separate non-privileged account the model requires. It is cited at the enhancement level rather than the AC-6 base because the base's general least-privilege intent is already carried across this domain by the role-scoping and permissions-analysis outcomes.
- **AC-6(3) (partial):** cited for Privileged Access Workstation Deployment and Hardening, which authorizes network access to privileged commands only from the dedicated administrative workstations rather than from any host an administrator happens to be sitting at. The claim is partial because the enhancement's obligation to document the compelling operational need for each such access in the security plan is satisfied through the AMP and the program's SSP rather than by this outcome's technical enforcement alone.
- **SC-2 (partial):** separating user functionality from system management functionality, carried by Administrative Tier Model Definition and Privileged Access Workstation Deployment and Hardening, which confine management functions to dedicated workstations and tiers rather than the devices used for ordinary work. It is partial alongside the separate management path the Network and Environment domain's Authorized Cloud Access Point Integration provides for cloud enclaves, the two tracked together.
- **Declined:** AC-6(5) is not reopened. Privileged Access Control holds it in full for restricting privileged capability to organization-defined roles, deciding which roles may hold elevated capability, where this outcome decides from where and with which credential such a role may be used. No configuration-management control is reopened for the workstation build either: the PAW's hardened image is produced from the Device and Infrastructure domain's Secure Compute Baselines and defended by its Endpoint Security capability's preventive agent mechanisms, which hold the CM-2, CM-6, and CM-7-family claims for the endpoint fleet, and this outcome specifies the restricted administrative profile those existing mechanisms deliver rather than building a parallel one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the tier model applies wherever the identity platform reaches, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** excluded. Privileged access to OT and legacy equipment runs through the escorted, window-bound path of OT/Legacy Scheduled Maintenance-Window Access rather than through a tiered administrative model those devices cannot participate in.

**Affected Components:**

- **Privileged Access Management:** the tier assignments and credential-isolation policy that decide where the privileged roles Privileged Access Control defines may be exercised and which credential may reach which system.
- **Privileged Access Workstation (PAW):** the dedicated hardened administrative workstations Privileged Access Workstation Deployment and Hardening issues as the only permitted origin for tier 0 and tier 1 administration.
- **Compute:** every system assigned a tier, since Tiered Credential Isolation Enforcement sets logon-rights configuration on the systems themselves rather than only in the identity platform.

**Security Impact:** High

#### ID-4.2.1: Administrative Tier Model Definition

**Description:** Define the program's administrative tier model by assigning every system, service, and privileged role to a tier according to the blast radius of what it controls (identity and directory control planes at tier 0, servers and enterprise applications at tier 1, and end-user workstations and devices at tier 2), and document the model and its tier assignments in the AMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The tier assignment is the precondition every other activity in this outcome enforces against, and it is made over the privileged roles Privileged Access Control already defined rather than introducing a second role scheme: a role's tier records what it can reach, where its scope records what it may do.

What lands an asset at tier 0 is control over the identity fabric itself, so the identity platform, its directory, the PAM tooling, and the certificate authority sit there regardless of how few administrators touch them, since compromise at that tier is recoverable only by rebuilding trust.

Backup and recovery of that tier 0 infrastructure is not defined here: Backup Coverage Strategy (Backup Automation and Coverage, Recover) determines which systems require backup and at what frequency, and the tier assignment made here is the input that places the identity fabric in that outcome's highest consequence tier.

It is a definition activity rather than an enforcement one, so it is not tagged Automate, and it is event-driven because tier assignments are revised as systems are onboarded and retired rather than on a fixed cadence.

#### ID-4.2.2: Privileged Access Workstation Deployment and Hardening

**Description:** Issue dedicated privileged access workstations built from a restricted hardened image, with email, general web browsing, and unapproved applications removed, and make them the only origin from which tier 0 and tier 1 administration is permitted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6(3) (partial) mapping, restricting the origins from which privileged commands may be issued over the network to a known, hardened administrative device rather than any host an administrator is signed in to. Its hardened image is a restricted profile of the Secure Compute Baselines (Baseline Configuration Standards, Device and Infrastructure) the program already maintains and is defended by the same Endpoint Security agent mechanisms as the rest of the fleet, so no configuration-management or endpoint-protection control is re-claimed here; what this activity contributes is the requirement that administration originate from such a device at all.

It is Level 2 because the AC-6(2) credential separation the outcome rests on can be enforced without dedicated hardware, which is what makes that path the mandatory floor and this one the stronger measure above it, and it is High effort and One-Time High cost because separate physical or virtual workstations must be procured, imaged, and sustained for every administrator working at the upper tiers.

It is not tagged Automate because it is the standing provisioning and hardening of a device rather than a pipeline-integrated gate.

#### ID-4.2.3: Tiered Credential Isolation Enforcement

**Description:** Enforce, through logon-restriction policy in the identity platform and on the systems themselves, that a credential belonging to one administrative tier cannot authenticate to a system in another, so that an administrator working across tiers holds a separate account for each and no upper-tier credential is ever exposed on a lower-tier host.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6(2) (full) mapping: denying an upper-tier credential any logon path to a lower-tier system is what forces nonsecurity functions onto the separate non-privileged account the enhancement requires, and the enforcement is bidirectional, since a lower-tier credential reaching an upper-tier system would defeat the separation just as completely.

The exposure it prevents is credential theft by reuse, an administrator authenticating to a compromised tier 2 workstation leaves a tier 0 credential or its cached artifacts on a host the attacker already owns.

It is a standing enforcement policy rather than a pipeline-integrated gate, so it is not tagged Automate, and it is High effort because separating accounts per tier reaches every administrator's daily workflow and every system's logon-rights configuration rather than a single policy object.

#### ID-4.2.4: Tiering Compliance Monitoring and Violation Alerting

**Description:** Monitor sign-in and authentication telemetry for logons that cross a tier boundary or that reach an upper-tier system from a device that is not a privileged access workstation, and alert on each so the exposure can be dispositioned and the affected credential rotated.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, being the verification that the outcome's AC-6(2) separation and AC-6(3) origin restriction are actually holding rather than a monitoring obligation of its own; it consumes the sign-in telemetry Identity Platform Protection Tool Deployment (Identity Platform and Management) already produces rather than standing up a second collection path, and it does not reopen that outcome's SI-4(2) claim.

AC-2(7) is not opened for it either: that enhancement's monitoring clauses name privileged role and attribute assignments and changes made to them, which Access Reviews and the Operate pillar's Identity Change Tracking hold, whereas this activity monitors where an already-assigned credential is used, a different subject entirely. A violation is treated as a credential-exposure event and not merely a policy deviation, because an upper-tier credential that has touched a lower-tier host must be assumed disclosed and rotated on that basis.

It is not tagged Automate because correlating logons against the tier model runs as an ongoing detection sensor over sign-in telemetry rather than as a pipeline-integrated gate that replaces a discrete manual review step, and it is Level 2 because the mandatory obligations are met by the model definition and isolation enforcement while this monitoring assures they have not eroded.

### ID-4.3: Just in Time Access

**Description:** Just in Time Access stands up the privileged access management (PAM) tooling and the time-bound eligibility, activation, and expiration workflow that let an eligible identity elevate a privileged role on demand for a bounded window rather than holding it as standing access. It makes the privileged roles defined by Privileged Access Control something an identity activates when needed and that expires automatically afterward, so that elevated capability exists only for as long as a justified task requires it. Configure eligibility, activation, and expiration so that the default state of every privileged role is inactive and every elevation is an auditable, expiring grant.

**NIST Control Mapping:**

- **AC-2(6) (partial):** time-bound activation and automatic expiration of privileged roles are exactly the runtime, dynamic privilege changes the control describes, in contrast to static standing privileges. It is partial because OT/Legacy Scheduled Maintenance-Window Access is the counterpart that satisfies the same intent for OT and legacy systems that cannot support live, automated elevation, and Permissions Management (Identities and Entitlements Lifecycle) also carries a partial share for its continuous, automated right-sizing of effective permissions; all three are tracked jointly.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** PAM and JIT tooling runs against the privileged role model wherever the identity platform holding that model is operated.
- **Air-Gapped/Isolated:** included, because an isolated enclave can run PAM/JIT tooling locally against its own privileged role model.
- **Cyber-Physical System (OT/ICS):** excluded. OT falls to its own scheduled-maintenance-window outcome for live elevation.

**Affected Components:**

- **Privileged Access Management:** the PAM or privileged identity management tooling this outcome deploys, and the eligibility, activation, and expiration configuration held in it, are the privileged access management capability itself.

**Security Impact:** Moderate, since standing privilege that is still scoped by Privileged Access Control and confined to tiered workstations narrows, but does not close, the exposure just-in-time elevation removes.

#### ID-4.3.1: Privileged Access Management Tool Deployment

**Description:** Deploy the privileged access management (PAM) or privileged identity management capability (whether a dedicated PAM platform or the identity platform's built-in privileged identity management feature) that enforces time-bound eligibility, activation, and expiration of privileged roles.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity stands up the mechanism the rest of the outcome configures; whether it is a standalone PAM platform or a capability of the existing identity platform determines whether the recurring cost is a distinct license or is absorbed into the identity platform subscription.

Recurring Cost is therefore recorded as a range rather than a single tier: Moderate where the capability is a feature of the platform Identity Platform Adoption (Centralized Identity Platform) already licenses, and High where a dedicated PAM platform must be procured as its own budget line.

It operates on the privileged role model defined by Privileged Access Control, which must exist before eligibility and activation can be configured against it.

#### ID-4.3.2: Time-Bound Role Eligibility Configuration

**Description:** Configure, in the PAM tool, which identities are eligible to activate which privileged roles and the maximum activation duration each role permits, and document the eligibility and duration policy in the AMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Eligibility is the static precondition that makes an identity able to activate a role but does not grant it; the maximum activation duration set here is the ceiling that Automatic Expiration enforces. The eligible-to-activate relationship established here is the privileged counterpart to standing role assignment, deliberately separated so that no privileged role is held continuously.

#### ID-4.3.3: Activation Workflows

**Description:** Configure the on-demand activation workflow (requiring justification, any required approval, and step-up authentication at activation time) through which an eligible identity elevates a privileged role for a bounded window.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is the activation path Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) points to as the owner of time-bound elevation of privileged entitlements, distinct from that outcome's standing, longer-lived entitlement-change request path; together with Automatic Expiration it carries the runtime privilege-change core of the outcome's AC-2(6) (partial) mapping. The step-up authentication enforced at activation reuses the phishing-resistant authenticator policy defined by User Authentication Controls rather than defining its own.

#### ID-4.3.4: Automatic Expiration

**Description:** Configure the PAM tool to automatically deactivate an elevated privileged role at the end of its activation window without manual revocation, returning the identity to its non-elevated default state.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Automatic, tool-enforced expiration is what makes elevation genuinely time-bound rather than dependent on a user or administrator remembering to relinquish it, and it is tagged Automate because it replaces that manual deactivation step; with Activation Workflows it carries the runtime privilege-change core of the outcome's AC-2(6) (partial) mapping. It enforces the maximum activation duration set by Time-Bound Role Eligibility Configuration.

### ID-4.4: Privileged Credential Vaulting and Session Brokering

**Description:** Privileged Credential Vaulting and Session Brokering covers the privileged accounts that cannot be reduced to a role an identity activates on demand: the built-in administrative accounts on network and security appliances, database engines, hypervisors, out-of-band management controllers, and standalone hosts, which exist independently of the identity platform and are shared by whoever needs them. Hold every such credential in the privileged access management vault and release it only on a justified, approved, time-bound checkout that rotates it on return, broker each session through the tooling so the credential is injected into the connection rather than handed to the administrator, and record the session for review. Where Just in Time Access makes a standing account's privilege temporary, this outcome makes a permanent shared credential individually attributable and never disclosed to the person using it.

**NIST Control Mapping:**

- **IA-5(6) (partial):** vaulting these credentials, injecting them into a session rather than disclosing them, and rotating them on return is protection of authenticators commensurate with what their use reaches, which for an appliance or hypervisor administrative account is the whole system beneath it. It is the person-entity privileged slice of an enhancement whose other slices are held by subject population elsewhere: Secrets and Credentials Protection (Non-Person Entity Identity Protection) for non-person-entity secrets, the Application domain's CI Credential and Secrets Management for the build system's own authenticators, and the Artificial Intelligence domain's Training Credential Secrets Management and Third-Party/Foundation Model API Dependency Governance for training-pipeline and external model API credentials.
- **AC-2(9) (partial):** the vault's conditions on release are the organization-defined conditions under which a shared or group account may be used at all. It is partial for reasons of population rather than mechanism: two further shared-credential populations in this domain satisfy the same intent through their own compensating designs without being co-claimants, the break-glass accounts Emergency Access provisions being held under split-knowledge, two-person custody with every use alerted on, and the shared operator credentials OT/Legacy Authentication Compensating Controls (User Authentication Controls) permits for legacy and OT equipment being handled under the monitored, gateway-mediated conditions that outcome documents. A program whose AO tailoring includes this enhancement should confirm that those two populations are covered to its satisfaction, since this outcome's claim does not reach them.
- **IA-2(5) (partial):** requiring the administrator to authenticate individually to the broker with their own phishing-resistant credential before the shared credential is injected is precisely the individual-before-group authentication the enhancement requires. It is partial on the same population basis as AC-2(9), the break-glass and OT/legacy shared-credential populations being covered by their own compensating designs rather than by this claim.
- **AC-3(2) (partial):** dual authorization for the designated privileged actions Two-Person Integrity for Designated Privileged Actions gates at the broker, a further slice alongside AI Agent Identities, OT and Safety-Critical AI Governance, and Agentic Tool-Call/Action Output Validation, which hold it for agent and safety-critical actions; the slices are disjoint by actor and tracked together.
- **AU-14 (partial):** the framework's first citation of the control. Privileged Session Recording and Monitoring provides and implements the capability to record and log the content of a privileged session, which is the base control's obligation. It is partial because it reaches the internal privileged-administrator session population this outcome brokers, while the two other recorded session populations in this domain, the OT maintenance sessions Maintenance Session Monitoring and Recording captures and the vendor engagements Vendor Support Access Monitoring and Audit Logging captures, draw on the audit-logging controls the Operate pillar's Host and Endpoint Logging holds rather than citing this control. The general user population on classified endpoints is held by the Detection domain's User Activity Monitoring, and the two are tracked together. Clause b, developing and using session auditing in consultation with legal counsel, is satisfied through the AMP and the program's governance content rather than by a technical activity here.
- **AU-14(3) (partial):** cited alongside the base control per the preference for the more precise enhancement, for the capability an authorized reviewer has to watch a privileged session in progress and end it. It is partial on the same session-population basis as AU-14.
- **Declined:** AC-6(3) is not claimed here; it is held partial by Privileged Access Workstation Deployment and Hardening (Privileged Access Workstations and Administrative Tiering) for restricting the origin device from which privileged commands may be issued, and the broker mediates a session that has already left an authorized origin rather than deciding which origins are authorized. AC-17(3) is held partial by Private Remote Access (Secure Remote Access, Network and Environment) for routing remote access through a managed access control point, and this broker sits inside the boundary on an internal administrative path rather than on the remote-access path that outcome owns. AC-2(6) is likewise not reopened: what a checkout releases is a credential for a fixed period, not a privilege change applied to a standing account, which is the distinction that keeps Just in Time Access, OT/Legacy Scheduled Maintenance-Window Access, and Permissions Management the three claimants of that enhancement.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** appliances, hypervisors, databases, and standalone hosts carry built-in administrative accounts wherever they run, and an isolated enclave is where they are most likely to be the only administrative path available.
- **Cyber-Physical System (OT/ICS):** excluded. Privileged access to OT and legacy equipment rides the escorted, window-bound path of OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Privileged Access Management:** the vault, its checkout workflow, the session broker, and the session recorder this outcome operates.
- **Virtual Machine/Server:** the hypervisor, out-of-band management controller, and standalone host administrative accounts brought under the vault, including the local administrator accounts it holds.
- **Network Infrastructure:** the built-in administrative accounts on network and security appliances, which exist independently of the identity platform and have no role to activate.
- **Database Service:** the database engine superuser accounts held in the vault and released only on an approved, time-bound checkout.

**Security Impact:** High

#### ID-4.4.1: Privileged Credential Vaulting and Checkout

**Description:** Bring every privileged account that cannot be role-activated under the privileged access management vault (appliance and network-device administrative accounts, database engine superuser accounts, hypervisor and out-of-band management accounts, and standalone local administrator accounts) and release each credential only on a justified, approved, time-bound checkout that rotates it automatically on return.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(6) (partial) mapping and its AC-2(9) (partial) mapping, the vault's release conditions being the conditions under which a shared administrative account may be used at all. Rotation on return is the part that makes the rest meaningful: a credential checked out, used, and left unchanged is still a shared standing secret in the hands of everyone who has ever held it, and only rotating it at check-in confines a given credential value to one attributable checkout. The accounts it covers are the ones Time-Bound Role Eligibility Configuration (Just in Time Access) cannot reach, because they are not roles in the identity platform and there is nothing to activate; the vault it uses is the same tooling Privileged Access Management Tool Deployment stands up rather than a second platform, and the local administrator accounts it holds are the ones Tier 0 and Local Administrator Credential Rotation (Directory and Tier 0 Infrastructure Hardening) randomizes.

It is not tagged Automate: the checkout is a governed release of a credential to a person, and the rotation that follows it is a property of that release rather than a gate standing in for a manual review.

#### ID-4.4.2: Privileged Session Brokering

**Description:** Route every privileged session to a vaulted account through the privileged access management broker, so the credential is injected into the connection by the broker and never reaches the administrator's workstation, clipboard, or terminal history.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-2(5) (partial) mapping and completes its IA-5(6) (partial) one. The administrator authenticates to the broker as themselves, with the phishing-resistant authenticator User Authentication Controls mandates, and the broker then presents the shared credential to the target, which is exactly the individual authentication before shared-account access the enhancement asks for and is what makes a shared account attributable without abandoning it. Brokering also keeps the credential out of the places credential theft actually harvests it from, since a value the administrator never sees cannot be pasted, cached in a client profile, or scraped from process memory on their workstation. It complements rather than replaces Privileged Access Workstation Deployment and Hardening and Tiered Credential Isolation Enforcement (Privileged Access Workstations and Administrative Tiering): those decide which device an administrator may work from and which credentials may cross a tier boundary, while this decides that the target credential is never on the administrator's device at all.

It is Level 2 because the mandatory obligation is met by vaulting and checkout, which already removes the standing shared secret, and brokering is the stronger measure that additionally removes disclosure.

#### ID-4.4.3: Privileged Session Recording and Monitoring

**Description:** Record each brokered privileged session, capturing the commands and keystrokes issued and the screen content displayed, retain the recordings under the program's audit retention requirements, and give authorized reviewers the ability to watch a session in progress and terminate it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AU-14 (partial) mapping for the record-and-log capability and its AU-14(3) (partial) mapping for the real-time viewing and intervention capability. It is what closes the accountability gap a shared account leaves even after vaulting and brokering: the checkout says who held the credential, and the recording says what they did with it, which for an appliance or hypervisor account with no meaningful internal authorization model is the only fine-grained record available. Retention and tamper-resistance of the recordings are not built here, drawing instead on Log Retention Strategy and Audit Log Integrity Protection (SIEM Platform, Detect) as the Operate pillar owns them. It is the privileged-administrator counterpart to Maintenance Session Monitoring and Recording (OT/Legacy Scheduled Maintenance-Window Access) and Vendor Support Access Monitoring and Audit Logging (Access Process for Third-Party Support), the three covering disjoint session populations with the same compensating logic.

No Automate tag applies, for the reason those two activities record: a session recorder captures what happened for a person to read afterward, which is the opposite of a gate deciding in that person's place.

#### ID-4.4.4: Two-Person Integrity for Designated Privileged Actions

**Description:** Designate in the AMP the privileged actions the program's authorizing authority requires two authorized individuals to perform, such as security configuration changes, deletion or alteration of audit records, and cryptographic key operations, and enforce a second individual's approval or concurrent presence at the broker before each executes.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(2) (partial) mapping. It is Level 2 because the requirement is environment-specific rather than universal: special access programs and some top secret environments require two-person integrity for designated actions, and where the authorizing authority does, the activity is mandatory for that program.

The list of designated actions comes from the authority rather than from this framework, and it should be short enough to enforce: two-person control applied to routine administration gets bypassed, while applied to the handful of actions that could hide an intrusion or destroy evidence it holds. The second individual authenticates separately and cannot be the requester under another account, which the broker enforces rather than trusts.

### ID-4.5: OT/Legacy Scheduled Maintenance-Window Access

**Description:** OT/Legacy Scheduled Maintenance-Window Access is the compensating-control counterpart to Just in Time Access for the OT and legacy systems that cannot support live, automated privilege elevation: they have no PAM integration to activate a role on demand and no way to modify a live account without disrupting the operational process the system runs. Instead of on-demand elevation, bind privileged and maintenance access to pre-scheduled, coordinated maintenance windows: request and approve who may work in each window, enable the maintenance account only for the window's duration and disable it automatically at close, inspect the tools and diagnostic equipment the technician brings before any of it is connected, monitor and record the session, provide an approved path for legitimate overruns, and review after the fact what was done against what was authorized. Schedule these windows in coordination with the device-credential rotation that OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection) already ties to maintenance windows, so human maintenance access and device-credential rotation ride the same planned outages rather than imposing two separate disruptions.

**NIST Control Mapping:**

- **AC-2(2) (partial):** a distinct claim rather than a restatement of AC-2(6). The maintenance account this outcome governs is a temporary account in the enhancement's own terms, enabled for a window and automatically disabled at its close by Time-Bound Account Enablement and Automatic Disablement, which is the automatic removal or disabling of a temporary account after a defined period the enhancement requires. It is partial because the enhancement's other populations are held elsewhere: break-glass accounts by Emergency Access, and vendor support engagement accounts by Access Process for Third-Party Support, whose Vendor Engagement Automatic Deactivation disables an engagement at the bound its approval fixed; the three are tracked jointly. Just in Time Access is deliberately not a co-claimant, since what it activates and expires is a role held by a standing account rather than a temporary account of its own, which is squarely AC-2(6) and not this enhancement.
- **AC-2(6) (partial):** cited jointly with Just in Time Access and Permissions Management (Identities and Entitlements Lifecycle) as a three-way partial. This outcome satisfies the same control intent (privilege exists only for a bounded, purposeful window rather than standing) for the OT and legacy systems that cannot support the live, automated elevation Just in Time Access provides, realizing the dynamic privilege change through scheduled, window-bound account enable/disable rather than on-demand PAM activation. The mapping splits three ways because no single outcome covers the control's full population of systems and privilege types.
- **MA-2 (partial):** cited for the controlled-maintenance discipline this pattern imposes on the OT and legacy population: Maintenance Window Scheduling and Change Coordination schedules and documents maintenance in coordination with change management, Window-Bound Access Request and Approval approves it, Maintenance Session Monitoring and Recording monitors it while it runs, and Post-Maintenance Access Review and Audit reviews the resulting records and verifies that the access control the window depended on, the account's disablement, is functioning after the fact. It is held partial because the enhancement-free base control also governs the off-site dimension, explicit approval to remove equipment from the facility and sanitization of its media beforehand, which the Device and Infrastructure domain's Controlled Maintenance and Support governs for IT assets and the PSO's facility program governs for OT equipment, and because post-maintenance verification here reaches the access controls this outcome owns rather than every potentially impacted control on the device.
- **MA-3(1) (partial):** cited for the half of Maintenance Tool and Diagnostic Equipment Inspection that examines the maintenance tool itself for improper or unauthorized modification. It is partial because the claim reaches the OT and legacy maintenance population governed here, while the IT estate's tools are inspected under the Device and Infrastructure domain's Controlled Maintenance and Support; the two are tracked together.
- **MA-3(2) (partial):** cited for the other half of the same activity, checking the media and diagnostic programs a technician carries for malicious code before any of it is connected. It is partial on the same population division as MA-3(1).
- **MA-5 (partial):** cited for the maintenance-authorization dimension this pattern adds beyond dynamic privilege management: Window-Bound Access Request and Approval establishes who is authorized to perform maintenance in a given window, and Post-Maintenance Access Review and Audit verifies that only authorized personnel acted and only within scope. What holds the mapping to partial is the rest of the maintenance-personnel program, principally the escorting of uncleared personnel, which the PSO owns rather than this outcome.

**Deployment Type:**

- **On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the environments where OT and legacy equipment that cannot support live elevation actually runs, isolated enclaves included, whose maintenance access is equally window-bound.
- **Cloud:** excluded, because cloud-hosted systems support the live JIT elevation Just in Time Access owns.

**Affected Components:**

- **OT/ICS Device:** the operational-technology equipment maintained inside each window, whose inability to support live elevation is what makes the window-bound pattern necessary at all.
- **Virtual Machine/Server:** the legacy servers and engineering workstations that equally cannot support on-demand elevation and whose privileged maintenance access is bound to the same windows.
- **OT/Legacy Device Identity:** the maintenance accounts held on those devices, enabled and disabled around each window and scheduled alongside the device-credential rotation that Credential Rotation via Maintenance Windows (OT/Legacy Device Identity Controls, Non-Person Entity Identity Protection) ties to the same outages.
- **Privileged Access Management:** the request, approval, enablement, session-monitoring, and post-window review workflow this outcome runs is the OT and legacy counterpart to the program's live privileged access path.

**Security Impact:** Moderate, since OT segmentation and vaulted, brokered privileged sessions partly contain maintenance access that is not bound to a window.

#### ID-4.5.1: Maintenance Window Scheduling and Change Coordination

**Description:** Establish the recurring schedule of maintenance windows for OT and legacy systems, coordinate each window with the change-management process and with the device-credential rotation that rides the same windows, and document the window schedule in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the scheduling foundation the rest of the outcome depends on: request/approval, account enablement, and session monitoring all attach to a defined window, and scheduling and documenting maintenance against the change-management process is the first half of the outcome's MA-2 (partial) mapping, whose records-and-verification half Post-Maintenance Access Review and Audit closes. It is deliberately coordinated with OT/Legacy Device Identity Controls' Credential Rotation via Maintenance Windows so that human maintenance access and device-credential rotation are planned into the same outage rather than disrupting the operational process twice.

#### ID-4.5.2: Window-Bound Access Request and Approval

**Description:** Require each person needing maintenance access to request it against a specific scheduled window, and route that request through documented approval that authorizes who may perform maintenance in that window and on which systems.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Establishing who may perform maintenance in a given window is where the authorization half of the outcome's MA-5 (partial) mapping is carried, and this request-and-approval step parallels the one Activation Workflows (Just in Time Access) uses for live elevation.

#### ID-4.5.3: Time-Bound Account Enablement and Automatic Disablement

**Description:** Enable the maintenance account only at the start of its approved window and disable it automatically at the window's close, so no maintenance account remains active, and therefore usable, outside a scheduled, approved window.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Enabling and then automatically disabling the maintenance account around its pre-scheduled window is what carries the core of the outcome's AC-2(6) (partial) mapping and the whole of its AC-2(2) (partial) mapping, the account being a temporary one automatically disabled after a defined period, and it does for OT and legacy systems what Automatic Expiration (Just in Time Access) does for live PAM roles: where that activity deactivates a role at the end of an on-demand window, this one reaches the same time-bound privilege for systems that cannot support live elevation.

It is tagged Automate because the disablement is scripted or scheduled enforcement that replaces an administrator remembering to disable the account at window end.

ConMon Activity is Continuous for the same reason it is on Automatic Expiration: the windows themselves are event-driven, set by Maintenance Window Scheduling and Change Coordination, but the enablement and disablement enforcement runs always-on against them, and an account that stayed enabled because the enforcement was only checked periodically is precisely the exposure this activity exists to prevent.

#### ID-4.5.4: Maintenance Session Monitoring and Recording

**Description:** Monitor and record the privileged actions taken during each maintenance session (session logging or recording of commands and changes) so the activity performed within a window is observable and reviewable after the fact.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Because OT and legacy systems cannot enforce fine-grained authorization on the account during a window, session monitoring and recording is the compensating assurance that what was done stayed within the approved scope, and the session records it produces are the evidence Post-Maintenance Access Review and Audit reviews.

The recording and logging here draw on the audit and remote-access logging controls (AU-3, AC-17) owned elsewhere rather than defining their own.

The Automate tag is withheld because a session recorder captures what happened for a person to read afterward, which is the opposite of the pipeline gate that decides and enforces in place of that person.

#### ID-4.5.5: Window Extension and Escalation Process

**Description:** Define the re-approval path for maintenance that legitimately runs past its scheduled window, requiring an explicit extension approval or escalation rather than letting the window's access silently continue, and document the process in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity ensures the automatic disablement enforced by Time-Bound Account Enablement and Automatic Disablement is not quietly defeated by an overrun: an extension is a fresh, approved decision to hold the window open, not a default continuation. It is the window-bound counterpart to re-requesting a fresh activation under Just in Time Access when a live elevation expires mid-task.

#### ID-4.5.6: Post-Maintenance Access Review and Audit

**Description:** After each window closes, review the recorded session activity against what was requested and approved, confirm the maintenance account was disabled on schedule, and document any deviation for follow-up.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity closes the loop on the compensating pattern and contributes to the outcome's MA-5 (partial) mapping (verifying that only authorized personnel acted and only within scope), its AC-2(6) and AC-2(2) (partial) assurance that the account did not persist beyond its window, and the records-and-verification half of its MA-2 (partial) mapping, reviewing the maintenance record against what was authorized and confirming that the access control the window rested on is still functioning once the work is done. It consumes the session records produced by Maintenance Session Monitoring and Recording and feeds any discrepancy back into the window scheduling and approval process.

#### ID-4.5.7: Maintenance Tool and Diagnostic Equipment Inspection

**Description:** Inspect every maintenance laptop, programming device, and diagnostic tool brought to an OT or legacy system for improper or unauthorized modification, and scan the media and diagnostic software it carries for malicious code, before any of it is connected to equipment inside the window.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-3(1) (partial) and MA-3(2) (partial) mappings, split by what is being examined: the tool itself is inspected for improper or unauthorized modification, which is MA-3(1), and the media and diagnostic programs it carries are checked for malicious code, which is MA-3(2). Both are partial because the claim covers the OT and legacy maintenance population this outcome governs, while the IT estate's tools are inspected under the Device and Infrastructure domain's Controlled Maintenance and Support. It closes the specific gap the outcome's own guidance previously named as unowned, and it is the entry control that the compensating pattern otherwise lacks: session monitoring under Maintenance Session Monitoring and Recording observes what a technician does once connected, and Window-Bound Access Request and Approval authorizes who may connect, but neither examines what the technician brings, and a device with no anti-malware agent and no removable-media control has nothing else standing between it and an infected diagnostic laptop.

It is Process rather than Technical because the inspection is performed by people at the point of entry, and it is not tagged Automate for the same reason, the malicious-code scan of the technician's media being one step of that human procedure rather than a pipeline gate. It is event-driven because an inspection is performed per arrival rather than on a fixed cadence, and its results are recorded with the window's approval package so Post-Maintenance Access Review and Audit can reconcile what was brought against what was authorized.

### ID-4.6: Emergency Access

**Description:** Emergency Access provisions the small, tightly controlled set of break-glass accounts that deliver privileged access when the normal elevation path (Just in Time Access's PAM tooling, or the identity platform itself) is unavailable or cannot be reached, as in an identity-platform outage, a network partition, or disaster recovery. It governs how these accounts are created and their credentials sealed, how they are strongly authenticated, how their activated sessions are scope- and time-restricted rather than granted unlimited administrative reach, how every use is alerted on in real time, and how the path is periodically tested so it still works when actually needed. Keep the account population minimal and every activation an immediately reviewable, exceptional event rather than a routine elevation path.

**NIST Control Mapping:**

- **AC-2(2) (partial):** the enhancement names two account populations, temporary and emergency, and this outcome owns only the emergency one: minimal provisioning, strong authentication that does not depend on the identity platform, scope- and time-restricted activation with automatic deactivation at the time-box, and periodic testing. The temporary half is held jointly by two other outcomes: OT/Legacy Scheduled Maintenance-Window Access, whose maintenance account is enabled for a scheduled window and automatically disabled at its close, and Access Process for Third-Party Support, whose Vendor Engagement Automatic Deactivation disables a vendor engagement's access at the bound its approval fixed. Both are the same automatic disabling of a temporary account after a defined period rather than a different control, and the three claims are tracked together. Just in Time Access remains outside this claim, because what it activates and expires is a privileged role held by a standing account rather than a temporary account of its own, which is AC-2(6) territory: the distinction is between an account that exists only for a bounded period and a permanent account whose privileges do.
- **AC-2(12) (partial):** Emergency Account Monitoring and Alerting watches the emergency-account population for use, which for a break-glass account is inherently atypical and immediately noteworthy. The enhancement's other two slices are held by the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection, which profiles the general account population against its own and its peers' behavioral history, and by the Data domain's Data Loss Prevention (DLP) and Monitoring, which scores atypical access to the program's classified data holdings; the three are disjoint by monitored population and behavior rather than by technique, hence partial.
- **CP-13 (partial):** break-glass privileged access is the alternative security mechanism that satisfies the access-control security function when the primary identity-platform path is unavailable, which is the same unavailability this outcome's Description already conditions on. It is partial because the enhancement covers alternative means for whatever security function the primary platform might supply, and this outcome supplies only the access-control instance of it rather than every function that platform performs.
- **Declined:** IA-2(1) and IA-2(2) are not re-mapped here. The phishing-resistant multi-factor authentication these accounts require reuses the authenticator-strength policy owned by User Authentication Controls (User Identity Protection), as Just in Time Access's step-up authentication also does, rather than standing up a separate claim.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** break-glass accounts are enterprise identity infrastructure that must remain reachable wherever the normal elevation path this outcome backstops is operated.
- **Air-Gapped/Isolated:** not merely included but especially load-bearing, since an isolated enclave that cannot reach an external identity provider depends on a locally provisioned break-glass path.
- **Cyber-Physical System (OT/ICS):** excluded, because break-glass privileged accounts are enterprise identity infrastructure in which OT and legacy devices take no part; their emergency maintenance access instead rides the window-bound path of OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Privileged Access Management:** the break-glass account population, the sealed out-of-band custody its credentials are held under, and the scope- and time-boxing applied to each activation.
- **Virtual Machine/Server:** emergency accounts are often provisioned as local host accounts on critical compute precisely because the centralized identity platform may be the component that is unavailable.

**Security Impact:** Moderate, because its absence chiefly costs a recovery path during a platform outage, which contingency and recovery planning partly cover.

#### ID-4.6.1: Emergency Access Account Creation

**Description:** Provision the minimal set of break-glass emergency accounts and seal their credentials under split-knowledge, out-of-band custody whose retrieval path does not depend on the primary identity platform (a hardware token or printed credential held in a safe under two-person control, or a vault instance authenticating against an independent local path), and record each account's purpose, custodians, sealed-custody arrangement, and retrieval procedure.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The account population is deliberately kept as small as the program can operate with, since every break-glass account is a standing high-consequence credential, and no credential is held by any individual: split knowledge means no single custodian can retrieve and use one alone.

The custody arrangement is where this activity most easily goes wrong. Sealing these credentials in the program's ordinary secrets vault is a circular dependency if that vault authenticates its operators against the primary identity platform, because the credential that exists for an identity-platform outage would then be locked behind the very platform that is down, and the break-glass path would fail in exactly the scenario it was built for. The sealing mechanism must therefore be reachable independently of that platform, whether physically (a sealed envelope or hardware token in a safe or GSA-approved container under two-person control) or logically (a vault instance with a local, independently authenticated emergency retrieval path). These accounts are for the same reason frequently provisioned as local host accounts on critical compute rather than only in the identity platform.

Whichever mechanism is chosen, it depends on the secret-management and physical-custody controls owned elsewhere rather than defining its own, and the credentials are resealed into it after every use by Emergency Account Testing and Maintenance Procedures.

#### ID-4.6.2: Emergency Account Authentication Protections

**Description:** Enforce phishing-resistant multi-factor authentication on every emergency account using the same authenticator-strength policy required of standing privileged accounts, selecting an authenticator that does not depend on the centralized identity platform being reachable.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity reuses the phishing-resistant authenticator and multi-factor policy that carries User Authentication Controls' IA-2(1)/IA-2(2) full mappings rather than defining or re-mapping its own, consistent with how Activation Workflows (Just in Time Access) reuses that same policy for step-up authentication. Because the break-glass path exists for the case where the identity platform itself is unavailable, the chosen authenticator must be able to verify without depending on that platform (for example, an offline-capable hardware token), so that a platform outage does not also disable the emergency account's second factor.

#### ID-4.6.3: Emergency Session Scope and Time-Boxing

**Description:** Constrain each activated emergency account with a restricted permission scope and a time-boxed session that deactivates automatically at its bound, and exclude these accounts from conditional-access and adaptive policy evaluation so that break-glass access grants only the capability the emergency requires while remaining usable when the policy engine itself is down.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Time-boxing the activated emergency session and returning it to its sealed state rather than leaving it live is the automatic-deactivation core of the outcome's AC-2(2) (partial) mapping, and it enforces that "emergency" does not mean "unrestricted," since a break-glass account stays scoped and time-limited even once activated.

The exclusion from adaptive policy is deliberate and is the one place this outcome runs against the domain's general posture. Every other identity in the program is evaluated at access time by Adaptive, Risk-Based Access Control (User Identity Protection), but that engine is a component of the identity platform whose unavailability is one of the conditions the break-glass path exists to survive, and a break-glass account subjected to it would be blocked by the outage, the policy misconfiguration, or the missing device signal that caused the emergency in the first place. Subjecting these accounts to a stricter conditional-access policy rather than exempting them inverts the control: it makes the account most likely to fail precisely when it is most needed, which is why every major identity provider's own break-glass guidance directs that emergency accounts be excluded from conditional-access policy evaluation.

What compensates for the exemption is the rest of this outcome, and it is not thin: the population is minimal and its credentials are held under out-of-band sealed custody (Emergency Access Account Creation), authentication is phishing-resistant and verifiable without the platform (Emergency Account Authentication Protections), scope and duration are bounded here, every use raises an immediate high-priority alert (Emergency Account Monitoring and Alerting), and credentials are rotated and the path re-exercised after every use (Emergency Account Testing and Maintenance Procedures).

The scope and session constraints applied here are the emergency-path equivalent of the bounded, expiring elevation that Just in Time Access enforces for the normal path, differing in that they are enforced on the account and session themselves rather than by a policy engine that must be reachable to render a decision.

#### ID-4.6.4: Emergency Account Monitoring and Alerting

**Description:** Generate a real-time, high-priority alert on any authentication or activation of an emergency account and route it to security operations, so that every break-glass use is surfaced immediately as an exceptional, reviewable event.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Because any use of a break-glass account is by design rare and atypical, its mere use is the atypical-usage signal the control calls for, and that is what carries the outcome's AC-2(12) (partial) mapping; organization-wide account-usage monitoring across all account classes remains with the Operate pillar's detection capabilities.

It draws on the SIEM and audit-logging controls (AU-6) owned elsewhere rather than defining its own.

The Automate tag is withheld because what this activity delivers is a standing alert rule watching a small account population, which raises work for a human responder rather than eliminating a review step from a pipeline.

#### ID-4.6.5: Emergency Account Testing and Maintenance Procedures

**Description:** Periodically exercise each emergency account and its documented break-glass procedure to confirm the credentials still function and the path is executable, rotate the credentials after every real or test use, document the test cadence in the AMP, and record the results of each test.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity guards against the classic break-glass failure mode (the emergency door welded shut because nobody tested it, its credentials silently expired or its procedure rotted by the time it is actually needed) while deliberately keeping the testing exceptional so it does not normalize routine use of the break-glass path. Rotating the credentials after every real or test use keeps the emergency accounts that AC-2(2) governs both fresh and trustworthy, and reseals them into the out-of-band, split-knowledge custody arrangement Emergency Access Account Creation establishes, under the same independent retrieval path that keeps the sealed credential reachable during an identity-platform outage.

### ID-4.7: Access Process for Third-Party Support

**Description:** Access Process for Third-Party Support governs how an external vendor's or third-party provider's support personnel are granted temporary, scoped access to troubleshoot or maintain a specific system or product they support, such as a network appliance vendor's TAC engineer connecting during an active support case. It approves each engagement per support case, routes it through a workflow that fixes who authorizes it and the scope and duration it grants, monitors and audit-logs the vendor's session while access is active, and deactivates that access automatically when the approved bound elapses or the case closes. Grant this access as a routine, planned, case-bound and time-bound engagement rather than as standing external access, distinct from the internal on-demand elevation of Just in Time Access and the break-glass path of Emergency Access. A vendor engagement may ride the same underlying external-identity binding that External PKI Trust and Sponsorship (Identity Platform and Management) establishes rather than defining a parallel one, but its approval and lifecycle are per-case rather than standing.

**NIST Control Mapping:**

- **MA-4 (partial):** the on-point control for this outcome, whose own worked example, a network appliance vendor's TAC engineer connecting during an active support case, is nonlocal maintenance in the control's exact sense: maintenance performed by an external party over a network connection rather than at the equipment. Vendor Support Access Approval and Vendor Support Approval Workflows deliver the control's approval obligation, Vendor Support Access Monitoring and Audit Logging delivers its monitoring obligation and maintains the records it requires, and the case-bound scope and duration those approvals fix are the documented policy under which the session is allowed at all. It is held partial for the one obligation the outcome's activities do not reach, the strong authentication established at session setup, which is the phishing-resistant authenticator policy User Authentication Controls owns applied to the vendor's external identity binding rather than a mechanism stood up here. The control's remaining obligation, terminating the session and its connections once the maintenance is complete, is carried by Vendor Engagement Automatic Deactivation.
- **MA-4(1) (partial):** cited alongside the base control per the preference for enhancement-level citation, because logging the nonlocal maintenance session and reviewing those records for anomalous behavior is precisely what Vendor Support Access Monitoring and Audit Logging does. It stays partial because the review is performed against the retained audit trail by the Operate pillar's detection capabilities rather than by a mechanism this outcome stands up.
- **AC-2(2) (partial):** a vendor engagement's access is a temporary account in the enhancement's own terms, and Vendor Engagement Automatic Deactivation performs the automatic disabling at the bound the approval fixed, which is the specific action the enhancement asks for. It is partial because the enhancement's population is wider than the vendor one, and it is tracked jointly with the two outcomes already holding it: Emergency Access for break-glass accounts, whose activated sessions deactivate at their time-box, and OT/Legacy Scheduled Maintenance-Window Access for maintenance accounts, enabled for a scheduled window and disabled automatically at its close.
- **PS-7 (partial):** this outcome owns only the access-granting, approval-routing, and monitoring slice of external-provider personnel security, establishing and enforcing the access requirements a vendor's support personnel must meet per engagement and monitoring their compliance while access is active. The broader external-personnel security program (background-investigation and contractual personnel-security terms, transfer/termination notification obligations) is owned by the PSO rather than by any SABER outcome, which is why the Governance domain's Contract Security Requirements declines the control.
- **AC-17(1) (partial):** vendor support is characteristically remote, and Vendor Support Access Monitoring and Audit Logging employs automated mechanisms to monitor and control that remote session. It is an independent partial claim disjoint from the general remote-access-session monitoring fabric that Virtual Desktop Monitoring and Alerting (Secure Remote Access, Network Boundary Security) owns: this outcome's claim covers only the narrower, case-bound population of vendor support sessions, and the two claims are not jointly tracked since each covers its own disjoint session population under the same enhancement.
- **Declined:** AC-6(6) was considered and is deliberately not claimed. The enhancement is an outright prohibition on privileged access by non-organizational users, and this outcome is the mechanism by which such access is granted, not the mechanism by which it is refused. A program that grants vendor support access at all is operating under an AO tailoring of that prohibition, and citing the control here would misrepresent a documented, bounded exception as satisfaction of a prohibition the program does not enforce. What the outcome does contribute in that space is the compensating design the tailoring rests on: per-case authorization, fixed scope and duration, and a recorded session.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** vendor support engagements are approved, scoped, monitored, and automatically deactivated wherever the supported system or product runs.
- **Air-Gapped/Isolated:** in scope at the outcome level. Vendor support inside a closed facility is ordinarily performed on site rather than remotely, and the per-case approval, sponsorship, scope-and-duration fixing, and approval-routing activities apply there exactly as they do anywhere else, since none of them depends on external connectivity. Only Vendor Support Access Monitoring and Audit Logging narrows in that environment, the remote-session monitoring it otherwise performs giving way to escorted on-site observation of the engineer's work with the resulting record kept by the same audit trail; excluding the whole outcome on the strength of that one activity would hide the approval controls from a program whose vendor support is entirely on site.
- **Cyber-Physical System (OT/ICS):** excluded, because vendor maintenance of OT and legacy equipment rides the escorted, window-bound path of OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Privileged Access Management:** the per-case approval decision, the routing workflow that fixes scope and duration, the session monitoring and audit trail, and the automatic deactivation at the approved bound together constitute the external-support path of the program's privileged access management, distinct from the internal vault and just-in-time paths its siblings own.

**Security Impact:** Moderate, since vendor engineers without a dedicated process still have to reach systems through the vaulted, brokered, and recorded privileged access paths.

#### ID-4.7.1: Vendor Support Access Approval

**Description:** Require each vendor support engagement to be requested against a specific, open support case and route it to an authorized sponsor or approver who determines the vendor engineer's eligibility, the systems in scope, and the time bound of the access, and document the vendor-support access policy in the AMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Applying the access requirements an external provider's support personnel must meet to a specific case, and having an authorized local sponsor accept accountability for the engagement, is the per-engagement half of the outcome's PS-7 (partial) mapping, and approving the engagement against a specific case and time bound is where the approval obligation of its MA-4 (partial) mapping is carried. This is the case-bound counterpart to External User Sponsorship and Local Identity Binding (External PKI Trust and Sponsorship): where that activity vouches for a standing sponsored external identity, this one authorizes a single, time-bound support engagement rather than an enduring relationship.

#### ID-4.7.2: Vendor Support Approval Workflows

**Description:** Configure the approval-routing workflow that carries a vendor support request through the required reviewers and any escalation path, and that fixes the access scope and duration each level of approval is permitted to grant.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Where Vendor Support Access Approval is the authorization decision, this activity is the routing mechanism that carries the request to the parties who make it and bounds what their approval may grant, the vendor-support analogue to the request-and-approval routing that Window-Bound Access Request and Approval (OT/Legacy Scheduled Maintenance-Window Access) provides for maintenance windows. It also contributes to the outcome's PS-7 (partial) mapping by enforcing that no vendor access is granted outside the documented approval path, and to its MA-4 (partial) mapping by making that path the only one through which a nonlocal maintenance session may be established.

#### ID-4.7.3: Vendor Support Access Monitoring and Audit Logging

**Description:** Monitor and record the vendor's session activity for the duration of the engagement and retain an audit trail of the access that was granted and the actions taken under it, so external support activity inside the environment is observable while active and reviewable afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Employing automated mechanisms to monitor and control the vendor's remote session carries the outcome's AC-17(1) (partial) mapping; logging that session and retaining it for review against anomalous behavior carries its MA-4(1) (partial) mapping and the monitoring-and-records obligations of its MA-4 (partial) mapping; and recording it also serves the monitor-provider-compliance dimension of its PS-7 (partial) mapping. Together these close the loop on external support access the way Maintenance Session Monitoring and Recording and Emergency Account Monitoring and Alerting do for their respective access types. It draws on the remote-access and audit-logging controls (AC-17, AU-3, AU-6) owned by the Network and Operate content rather than defining its own. This is the one activity in the outcome whose form changes in an Air-Gapped/Isolated deployment: with no remote session to instrument, the vendor works on site under escort and the observation is human, with the escort's record of what was accessed and changed retained in the same audit trail the remote case produces.

No Automate tag applies, since session observation is a continuous watch over work in progress and produces evidence for later review rather than removing a review from a pipeline.

#### ID-4.7.4: Vendor Engagement Automatic Deactivation

**Description:** Disable each vendor engagement's access automatically when the time bound its approval fixed elapses or the support case that justified it closes, without waiting on a sponsor or administrator to remember to revoke it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-2(2) (partial) mapping and closes the termination obligation of its MA-4 (partial) mapping. Vendor Support Access Approval and Vendor Support Approval Workflows fix a duration for every engagement, but a duration nobody enforces is a bound in a ticket rather than a control, and the failure it leaves behind is the worst kind this outcome can produce: an external party's working access to a program system, outliving the case that justified it, with nothing in the environment aware it should no longer exist. It is the vendor counterpart to Time-Bound Account Enablement and Automatic Disablement (OT/Legacy Scheduled Maintenance-Window Access) and to the automatic deactivation in Emergency Session Scope and Time-Boxing (Emergency Access), the three sharing the enhancement across their own account populations.

It is tagged Automate because scripted or tool-enforced deactivation is what replaces the sponsor remembering to revoke, and its ConMon Activity is Continuous for the reason those two record: the engagements themselves are event-driven, but the enforcement that ends them runs always-on against their bounds, and an engagement that stayed live because the enforcement was only checked periodically is exactly the exposure this activity exists to prevent.

## ID-5: Account Management Planning

Account Management Planning consolidates the account-management determinations produced across all four of the domain's other capabilities (Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management) into a single governing document rather than leaving each capability's criteria, thresholds, and procedures scattered across separate outcomes. It exists because proofing levels, authenticator policy, session lifetimes, service-account provisioning, OT credential-rotation schedules, just-in-time elevation eligibility, and emergency-access procedures are all account-management decisions in substance, even though they are made by different capabilities; the Account Management Plan (AMP) is where they become one referenceable, AO-facing artifact. The preceding four capabilities each answer a different question about identity: platform, user, non-person entity, or privileged access. This capability answers where all of their governing decisions ultimately live. It spans both authoring that document and verifying the platform still matches it: the Account Management Plan (AMP) outcome produces and maintains the governing document itself, while AMP Compliance Verification periodically checks that identity-platform and PAM tool configuration have not drifted from what it documents.

### ID-5.1: Account Management Plan (AMP)

**Description:** The Account Management Plan (AMP) is the governing plan-type deliverable for the Identity domain. Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management each hand their determinations, criteria, and procedures to this single authoritative document rather than leaving them scattered across their own outcomes: Identity Assurance Level Determination, Re-Proofing Triggers, and Access Review Scope and Objectives from the first; Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) and Session and Token Lifetime Policy from the second; Service Account Creation and Credential Rotation via Maintenance Windows from the third; and Time-Bound Role Eligibility Configuration and Emergency Access Account Creation from the fourth. It is the concrete artifact that operationalizes the program's account-management policy and procedures, giving proofing, credentialing, authentication, lifecycle, elevation, and access-review activities one referenceable source.

**NIST Control Mapping:**

- **AC-1 (partial):** this outcome operationalizes the account-management slice of the access-control policy-and-procedures requirement, while the broader AC-family policy is satisfied across other domains and the program's governance outcomes. AC-1 has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.
- **IA-1 (partial):** the procedures half of the identification and authentication policy and procedures requirement, which the AMP holds through the authenticator, assurance-level, and session-lifetime procedures it compiles; the policy tier is held by the Governance domain's Security Policy Framework, and the two are tracked together.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the AMP is a governing document authored, approved, and periodically revised for the program as a whole, so it is produced wherever the program's identity estate operates, an isolated enclave included.

**Affected Components:**

- **Identity Platform:** the determinations the plan consolidates govern the platform end to end, spanning proofing and enrollment, credentialing and authentication, account and entitlement lifecycle, privileged elevation, and access review rather than any single sub-value beneath the category.

**Security Impact:** Moderate

#### ID-5.1.1: AMP Development and Authoring

**Description:** Author the Account Management Plan, consolidating the assurance-level criteria, authenticator policy, service-account and OT credential-rotation procedures, and privileged-elevation eligibility produced across the domain's four capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the determinations produced across all four Identity capabilities are captured, including Identity Assurance Level Determination and Re-Proofing Triggers (Identity Proofing and Enrollment), Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) (User Authentication Controls), Service Account Creation (Application and Service Account Identities), and Time-Bound Role Eligibility Configuration (Just in Time Access) among others; it is authored once those determinations exist and depends on them rather than defining them from scratch. Its One-Time issuance is thereafter kept current by AMP Periodic Review and Revision.

#### ID-5.1.2: AMP Review and Approval

**Description:** Route the drafted AMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

#### ID-5.1.3: AMP Periodic Review and Revision

**Description:** Review the AMP on a defined cadence and revise it to reflect changes in the identity platform, account-management procedures, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity supersedes the One-Time issuance produced by AMP Development and Authoring, keeping the plan current as the determinations it consolidates across the domain's four capabilities change over time.

### ID-5.2: AMP Compliance Verification

**Description:** AMP Compliance Verification periodically audits identity-platform configuration, PAM tool settings, and account-management procedures across all four of the domain's capabilities against what the AMP documents, surfacing drift between the written policy and what is actually implemented. Where AMP Development and Authoring and AMP Periodic Review and Revision keep the plan document itself current, this outcome keeps the platform honest against that document rather than assuming written policy and live configuration stay in sync on their own.

**NIST Control Mapping:**

- **CA-7 (partial):** this outcome owns only the identity/account-management slice of the program's continuous monitoring obligation, verifying that authenticator policy, service-account provisioning, privileged-elevation eligibility, and the other AMP-documented determinations hold true in the live identity platform and PAM tool, while organization-wide continuous monitoring across all control families is owned by the Operate pillar's detection and ConMon capabilities. It consumes the event-level telemetry those Operate capabilities produce (for example Identity Audit Record Coverage Confirmation and Review) as an input for periodic reconciliation rather than generating its own logging pipeline.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** reconciliation compares the AMP against live identity-platform and PAM tool configuration, which exists wherever the platform is deployed, an isolated enclave included, and the resulting findings are tracked and escalated on the same footing in each.

**Affected Components:**

- **Identity Platform:** the configuration audited and the findings remediated span the platform's full account-management surface, from the identity provider's own settings through the PAM tool's elevation and emergency-access configuration.

**Security Impact:** Moderate

#### ID-5.2.1: AMP-to-Configuration Reconciliation

**Description:** Compare live identity-platform, PAM tool, and account-management configuration against the determinations the AMP documents (assurance-level criteria, authenticator policy, role eligibility and duration, credential-rotation cadence, and similar), and produce a variance report identifying where implementation has drifted from the written plan.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Tagged Automate because this replaces a manual, document-by-document comparison with a tool-driven reconciliation between the AMP's documented determinations and the identity platform's and PAM tool's actual configuration state, run on a repeatable cadence rather than only when someone thinks to check.

#### ID-5.2.2: AMP Compliance Finding Remediation and Escalation

**Description:** Track each variance AMP-to-Configuration Reconciliation identifies through to remediation, and escalate findings that remain unresolved past a defined threshold to the accountable authority for risk acceptance or corrective action.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is the closing half of the reconciliation loop AMP-to-Configuration Reconciliation opens: a variance that is identified but never tracked to resolution is no more useful than not checking at all, so this activity owns the finding's lifecycle from detection through remediation or documented risk acceptance. It is event-driven rather than continuous because it has exactly one trigger, a variance raised by that quarterly reconciliation, and nothing for it to act on between runs.

