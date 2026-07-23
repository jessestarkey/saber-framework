Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Protect

Protect covers the technical controls and security architecture that defend a program's cloud, on-premises, and cyber-physical systems and the data they hold. It is aligned with the DoW zero trust strategy, so its operating assumption is that no user, device, workload, or network location is trusted by default and that every access is verified. The pillar is organized into six domains that together span the full technical surface a zero trust architecture must defend: identity, endpoint, network, application, model, and data. Identity anchors the others by establishing who and what may act, while endpoint and network secure the platforms those actors use and the paths between them. Application and model extend the same development-to-deployment discipline to conventional software and to machine learning systems, and data is the asset the remaining domains ultimately exist to safeguard. Within the FSSDF, Protect is where preventive design decisions are made before the operate and manage pillars watch over and govern them.

## Identity

Identity establishes and verifies the digital identities of the people, workloads, and devices that operate across the program's environment, and it treats that verification as a security perimeter rather than a routine administrative function. Attackers frequently pursue identity as the shortest path to compromise, so the domain invests in proofing, credentialing, and continuous validation rather than a single authentication event. Its scope runs across five areas: the identity platform and its management, protection for human users, protection for non-person entities such as workloads and service accounts, privileged access management, and the account management planning that ties the other four together. Person-entity controls span phishing-resistant authenticators, single sign-on, and adaptive, risk-based, and continuous authentication, while non-person controls address cloud workload identities, service accounts, and the detection and protection of secrets. Privileged access management adds just-in-time elevation, emergency access, and governed third-party support paths for the accounts that carry the most risk. The domain also reaches into physical and logical access convergence and OT and legacy device identity, so that identity assurance holds consistently across cyber-physical as well as conventional systems. Account management planning closes the domain by consolidating the proofing, credentialing, lifecycle, elevation, and access-review determinations the other four areas produce into the Account Management Plan (AMP), the single authoritative document each of them defers to.

### Identity Platform and Management

Identity Platform and Management establishes the authoritative foundation every other identity control depends on: proofing and enrolling identities against an authoritative source, extending that trust to externally issued PKI credentials, and consolidating both onto a centralized, protected platform. From there it treats identity as a continuous obligation rather than a one-time provisioning event — synchronizing and deprovisioning against the authoritative source, remediating orphaned and duplicate accounts, managing and right-sizing entitlements through governed workflows, recertifying that access through periodic reviews, and converging physical and logical access. The determinations these outcomes produce feed into the domain's Account Management Plan (AMP), governed separately as its own capability alongside the determinations the other Identity capabilities contribute.

#### Identity Proofing and Enrollment

- **Description:** Identity Proofing and Enrollment establishes trustworthy identity at the moment a person or entity first enters the program, before any credential is issued or access is granted. It calibrates the required rigor of proofing to the sensitivity of what the identity will reach, verifies the subject through a sponsor or nomination and corroborating evidence, and binds the vetted identity to the program's authoritative source of record. Because trust decays as circumstances change, it also defines the conditions that force re-proofing so that assurance established at enrollment does not silently expire.
- **NIST Control Mapping:** IA-12 (full), IA-12(2) (partial), IA-12(3) (partial), IA-4 (partial), AC-2(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** Align IAL determinations with NIST SP 800-63A digital identity guidelines, which define the IAL1/IAL2/IAL3 assurance levels referenced by this outcome's activities. IA-12(2) (Identity Evidence) and IA-12(3) (Identity Evidence Validation and Verification) are cited as partial because they cover specifically the identity-evidence collection and validation steps of the Sponsor/Nomination and Identity Verification activity, while IA-12 (full) reflects the outcome's overall satisfaction of the base proofing-and-verification requirement. IA-4 is mapped as partial rather than full because it covers only the identifier-assignment portion of this outcome (Binding to Authoritative Source). AC-2(1) (Automated System Account Management) is mapped as partial because this outcome's Provisioning-on-Enrollment Automation activity automates creation and enabling of the subject's baseline account the moment enrollment completes; the broader account lifecycle — ongoing data-quality and deprovisioning hygiene, day-to-day entitlement management, and periodic recertification — is owned respectively by Account Lifecycle and Identity Data Quality, Identities and Entitlements Lifecycle, and Access Reviews. Cyber-Physical System (OT/ICS) is intentionally excluded from Deployment Type because OT and legacy device identity is addressed separately by OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection, which relies on network- and gateway-based device verification rather than this outcome's human proofing and enrollment process. A Low-impact baseline may tailor IA-12(2)/IA-12(3) out per program-specific AO tailoring under the Control Mapping Methodology; this outcome's High Security Impact rating assumes a Moderate/High baseline where they apply.

##### Identity Assurance Level Determination

- **Description:** Determine the Identity Assurance Level (IAL) required for each identity (e.g. IAL1, IAL2, or IAL3) according to the sensitivity of the resources it will be permitted to access, and document the determination criteria in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The assurance level determined here is consumed downstream by Assurance-Level-to-Resource-Sensitivity Mapping (User Identity Protection > User Authentication Controls), which maps IAL to the authenticator strength required at access time.

##### Sponsor/Nomination and Identity Verification

- **Description:** Verify each subject's claimed identity through an authorized sponsor or nomination together with corroborating evidence commensurate with the assigned assurance level.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)

##### Binding to Authoritative Source

- **Description:** Bind each vetted identity to the program's authoritative system of record so that every downstream credential and entitlement derives from a single trusted anchor.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because binding is expected to run as a system-driven, tool-enforced integration with the authoritative source rather than manual identity-record creation; if a given program implements this step manually, remove the tag and reclassify Control Type as Process. This activity establishes the initial anchor at enrollment; that anchor is kept current afterward by Authoritative Source Synchronization (Account Lifecycle and Identity Data Quality).

##### Provisioning-on-Enrollment Automation

- **Description:** Automatically create and enable a subject's baseline account and access the moment enrollment — assurance determination, verification, and binding — completes, without waiting on manual account setup.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This is the joiner-side automated counterpart to Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality): binding completing here triggers baseline account creation the same way a recorded termination there triggers automated removal. It provisions baseline access only; entitlements beyond that baseline are assigned through Identities and Entitlements Lifecycle and subsequently recertified by Access Reviews.

##### Re-Proofing Triggers

- **Description:** Define the events and time-based conditions — such as role change, elevation of access sensitivity, or credential lifecycle milestones — that trigger re-proofing of an identity, and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Rated Level 1 (Mandatory) rather than Level 2 because sustained assurance is treated as inseparable from the initial proofing decision this outcome is rated High for; downgrade to Level 2 if a specific program's AO accepts static, one-time proofing without periodic re-verification. This activity defines trigger conditions only; when a trigger fires, re-proofing is executed by re-running Identity Assurance Level Determination, Sponsor/Nomination and Identity Verification, and Binding to Authoritative Source rather than through a separate execution activity.

#### External PKI Trust and Sponsorship

- **Description:** External PKI Trust and Sponsorship extends the program's identity perimeter to people and credentials issued outside its own boundary — most commonly PIV/CAC and partner-agency certificates minted by a PKI the program does not operate. It establishes which external certificate authorities are trusted and how their credentials are validated and revocation-checked, then governs the process by which an external subject is admitted under a local sponsor, bound to a local identity record, mapped to constrained access, and reviewed and revoked as the relationship changes. The outcome exists so that trust in an externally issued credential is a deliberate, bounded decision rather than an implicit consequence of interoperability.
- **NIST Control Mapping:** IA-8 (full), IA-8(1) (partial), IA-5(2) (partial), AC-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** IA-8(1) (Acceptance of PIV Credentials from Other Agencies) is cited as partial because it covers specifically the PIV/CAC federation case named in this outcome's description, while IA-8 (full) reflects the outcome's broader satisfaction of non-organizational-user authentication across both PIV and non-PIV partner-agency credentials. IA-5(2) is mapped as partial rather than full because this outcome covers only the external-issuer side of PKI-based authentication — trust-chain construction to an external anchor and revocation checking against external OCSP/CRL infrastructure — while the internally issued PIV/CAC side of the same control is addressed by Credential Status Checking (OCSP/CRL) under Credential Management (person entities). AC-2 is partial because only the external-user slice of account management lives here, and no AC-2 enhancement maps specifically to sponsored external-user accounts; the general account lifecycle and recertification machinery is owned by Account Lifecycle and Identity Data Quality and Access Reviews. Air-Gapped/Isolated is intentionally excluded from Deployment Type because an isolated enclave has no external network relationship for federation trust to operate over, and Cyber-Physical System (OT/ICS) is excluded because this outcome governs external human users rather than device identity, which is handled by OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection.

##### External PKI Trust Chain Management

- **Description:** Establish and maintain the set of trusted external certificate authorities and cross-certification paths — such as the Federal PKI bridge or partner-agency roots — against which externally issued credentials are validated.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)

##### External Credential Validation and Revocation Checking

- **Description:** Validate externally issued credentials at authentication time by verifying the certificate path to a trusted anchor and confirming revocation status against the issuer's OCSP responder or CRL.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is the external-issuer counterpart to Credential Status Checking (OCSP/CRL) under Credential Management (person entities), which performs the equivalent revocation check for internally issued PIV/CAC; the two differ only in whose revocation infrastructure is queried.

##### External User Sponsorship and Local Identity Binding

- **Description:** Require an authorized local sponsor to vouch for each external user and bind the externally authenticated identity to a local identity record in the program's identity platform.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the external-user analog of Sponsor/Nomination and Identity Verification and Binding to Authoritative Source under Identity Proofing and Enrollment: rather than proofing the subject from scratch, it accepts the external issuer's proofing under local sponsorship and binds the result to the authoritative source of record.

##### External User Access Authorization Mapping

- **Description:** Map each sponsored external user to a constrained set of roles and entitlements appropriate to the partner relationship, applying least privilege more conservatively than for internal users.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Authorization draws on the same role and group model established by Non-Privileged Access Control rather than a separate external-only entitlement scheme; this activity governs which of those roles an external user may hold and how tightly they are scoped.

##### External User Access Review and Revocation

- **Description:** Review external users' access on a defined cadence and promptly revoke local identity bindings and entitlements when the sponsoring relationship or partner engagement ends.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** External-user reviews run through the same campaign machinery as the Access Reviews outcome but on a tighter cadence and with sponsor re-attestation, reflecting the higher risk of retaining access for subjects the program does not directly administer.

#### Centralized Identity Platform

- **Description:** Centralized Identity Platform establishes the consolidated identity system of record on which every other control in this capability depends, replacing fragmented, directory-by-directory identity stores with a single authoritative platform. It selects and adopts that platform and then defines how identities, tenants, and administrative boundaries are organized and segmented within it, so that scale, delegated administration, and blast-radius containment are designed in from the outset rather than retrofitted. Because it is the foundation the rest of the identity domain builds on, decisions made here propagate to every downstream authentication, entitlement, and lifecycle control.
- **NIST Control Mapping:** IA-2 (full), AC-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** IA-2 is mapped at the base-control level as the platform's core purpose — identifying and authenticating organizational users; the multi-factor and authenticator-strength enhancements (IA-2(1), IA-2(2), and related) are tailored downstream under User Authentication Controls rather than at platform stand-up. AC-2 is partial because this outcome provides the platform on which accounts live, not the account lifecycle itself: creation happens at Identity Proofing and Enrollment (Provisioning-on-Enrollment Automation), day-to-day entitlement management is owned by Identities and Entitlements Lifecycle, data-quality and deprovisioning mechanics by Account Lifecycle and Identity Data Quality, and periodic recertification by Access Reviews.

##### Identity Platform Adoption

- **Description:** Select and stand up the program's centralized identity platform as the authoritative system of record, consolidating existing fragmented identity stores onto it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Long-term (6+ months)
- **Supplemental Guidance:** Adoption stands up the platform; hardening and protective tooling for the platform itself is addressed separately by the Identity Platform Protection outcome that follows.

##### Identity Organization and Segmentation Strategy

- **Description:** Define how identities, tenants, organizational units, and administrative boundaries are structured within the platform to enforce least privilege, delegated administration, and blast-radius containment.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)

#### Identity Platform Protection

- **Description:** Identity Platform Protection defends the centralized identity platform itself once it has been stood up, treating the platform as a high-value asset that is now the single point every downstream identity control depends on. It deploys identity threat detection and protection tooling to watch the platform for compromise, governs which external OAuth and SaaS applications may obtain delegated access to organizational identities and data, and hardens the platform's own configuration against a recognized secure-configuration baseline. Because a compromise of the identity platform undermines every authentication, entitlement, and lifecycle control built on it, this outcome is where the platform stops being merely provisioned and becomes actively defended.
- **NIST Control Mapping:** SI-4(2) (partial), AC-3 (partial), CM-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** SI-4(2) (Automated Tools and Mechanisms for Real-Time Analysis) is cited rather than the SI-4 base control because Identity Platform Protection Tool Deployment implements exactly that — automated, real-time analysis of identity-platform activity for compromise indicators; like the base control, it is partial because this outcome covers only the identity-platform slice of the program-wide system-monitoring requirement, which is otherwise satisfied across the endpoint, network, and application domains. CM-6 remains at the base-control level and partial because Identity Platform Protection Tool Hardening applies a configuration baseline manually (Cross-Cutting Discipline: None) rather than through the automated management, application, and verification CM-6(1) requires, and because it covers only the identity-platform slice of the program-wide configuration-settings control. AC-3 is partial because only the application-consent slice of access enforcement lives here, and no AC-3 enhancement maps specifically to consent-grant governance. Air-Gapped/Isolated is included at the outcome level because Identity Platform Protection Tool Deployment and Identity Platform Protection Tool Hardening both apply within an isolated enclave; only the Application Consent Control activity does not, since it presumes federation to external internet-hosted applications that an isolated enclave has no relationship with — a program deploying this outcome into an isolated enclave would apply the tool-deployment and hardening activities only.

##### Identity Platform Protection Tool Deployment

- **Description:** Deploy identity threat detection and response tooling that monitors the identity platform for compromise indicators such as anomalous sign-ins, token theft, consent-grant abuse, and privilege-escalation attempts.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The identity risk signals this tooling produces are consumed downstream by Session Risk Scoring (Continuous Authentication) and the Adaptive, Risk-Based Access Control outcome, which turn detected identity threats into access-time enforcement decisions rather than detection alone.

##### Application Consent Control (OAuth/SaaS)

- **Description:** Govern which third-party OAuth and SaaS applications may obtain delegated access to organizational identities and data by requiring administrative consent and restricting or blocking unverified or over-permissioned applications.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity does not apply in an Air-Gapped/Isolated deployment even though the outcome as a whole is listed for that Deployment Type: it presumes the platform federates to external internet-hosted applications, and it has no effect in an enclave with no such relationships.

##### Identity Platform Protection Tool Hardening

- **Description:** Harden the identity platform's own configuration — authentication and token policies, administrative role assignments, legacy-protocol disablement, and tenant security defaults — against a recognized secure-configuration baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity delivers the platform hardening that Identity Platform Adoption (Centralized Identity Platform) explicitly defers to this outcome: adoption stands the platform up, and the hardening of its configuration is performed here.

#### Identities and Entitlements Lifecycle

- **Description:** Identities and Entitlements Lifecycle governs, on an ongoing basis, what identities are entitled to across the environment — the day-to-day management of the entitlements themselves, the workflows through which they are requested, approved, and changed over time, and the continuous right-sizing of the effective permissions those entitlements confer. It bundles permissions into governable units, routes their assignment and modification through accountable approval, and analyzes granted access to enforce least privilege as roles and needs evolve. Where the platform establishes that accounts can exist, this outcome manages what those accounts are allowed to do throughout their working life.
- **NIST Control Mapping:** AC-2 (partial), AC-2(6) (partial), AC-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-2 is mapped as partial because this outcome owns the entitlement-management and workflow slice of account management, while account creation lives with Centralized Identity Platform and the account lifecycle and data-quality mechanics live with Account Lifecycle and Identity Data Quality. AC-2(6) (Dynamic Privilege Management) is cited specifically for the Permissions Management activity's continuous, automated analysis and right-sizing of effective permissions (CIEM), distinct from the standing entitlement-catalog and workflow slice the base AC-2 citation covers. This outcome is the ongoing, day-to-day management and workflow layer for entitlements; the periodic audit and recertification of those same entitlements is a distinct layer owned by the Access Reviews outcome, which sits on top of the standing state this outcome maintains rather than duplicating it. Air-Gapped/Isolated is listed because Entitlement Management and Entitlement Lifecycle Workflows both apply fully in an isolated enclave; only Permissions Management's CIEM sub-scope does not, since an isolated enclave has no cloud infrastructure to generate cloud entitlements for — its effective-permissions analysis of on-premises accounts still applies there.

##### Entitlement Management

- **Description:** Establish and maintain the catalog of entitlements — access packages, resource roles, and group memberships — that identities can hold, bundling raw permissions into governable, assignable units.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The entitlements catalogued here are built on the role and group model defined by Non-Privileged Access Control and Privileged Access Control rather than a parallel scheme; this activity assembles those roles and groups into assignable packages, it does not redefine them.

##### Entitlement Lifecycle Workflows

- **Description:** Implement the request, approval, and change workflows through which identities acquire, modify, and relinquish entitlements over time, routing approvals to accountable resource owners.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** These workflows govern standing, longer-lived entitlement changes; time-bound elevation of privileged entitlements is handled separately by the Just in Time Access outcome's Activation Workflows rather than through this standing-access request path.

##### Permissions Management

- **Description:** Continuously analyze and right-size the effective permissions granted to identities, including cloud infrastructure entitlements (CIEM), removing unused and excessive privileges to enforce least privilege.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-2(6) and AC-6 (partial) mappings and covers the human and effective-permissions analysis layer; it complements the non-person least-privilege activities Cloud Workload Identity Permissions, Service Account Least Privilege, and Agent Tool/API Access Scoping (AI Agent Identities), which right-size the equivalent permissions for workloads, service accounts, and AI agent identities. Its AC-2(6) (partial) share is tracked jointly with Just in Time Access and OT/Legacy Scheduled Maintenance-Window Access (Privileged Access Management), which satisfy the same control's dynamic, time-bound privilege dimension through role activation and window-bound account enablement rather than continuous permission right-sizing. In an Air-Gapped/Isolated deployment, only the on-premises effective-permissions analysis applies; the CIEM sub-scope does not, since there is no cloud infrastructure to generate cloud entitlements to analyze.

#### Account Lifecycle and Identity Data Quality

- **Description:** Account Lifecycle and Identity Data Quality keeps identity records accurate and accounts correctly lifecycled after the initial enrollment that Identity Proofing and Enrollment performs, treating stale, orphaned, and duplicated identity data as a standing security exposure rather than a housekeeping concern. It continuously synchronizes accounts against the authoritative source, automatically deprovisions access when a person is terminated, and hunts down and remediates the orphaned, dormant, and duplicate accounts that accumulate as an environment ages. A posture dashboard surfaces the resulting data-quality and lifecycle signals so that drift is visible and actionable rather than latent.
- **NIST Control Mapping:** AC-2(1) (partial), AC-2(3) (partial), IA-4 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-2(1) (Automated System Account Management) is cited rather than the AC-2 base control because Authoritative Source Synchronization implements exactly that — continuous, automated synchronization of account attributes against the authoritative source; it is partial because this outcome owns only the data-quality and lifecycle-hygiene slice of account management, while account creation lives with Identity Proofing and Enrollment (Provisioning-on-Enrollment Automation), day-to-day entitlement management lives with Identities and Entitlements Lifecycle, and periodic recertification lives with Access Reviews. AC-2(3) is cited as partial because automated disabling of accounts is exercised here for two distinct triggers — termination and inactivity/orphaning — but the enhancement's full satisfaction also depends on the entitlement-and-access-monitoring machinery owned by the sibling outcomes above, which surfaces some of the inactivity and anomaly signals this activity acts on. IA-4 is mapped as partial and owns only the duplicate-identity slice — detecting and reconciling multiple identifiers that resolve to one subject; the initial identifier-assignment and binding slice of IA-4 is owned by Identity Proofing and Enrollment (Binding to Authoritative Source), so the two outcomes together satisfy the control.

##### Authoritative Source Synchronization

- **Description:** Continuously synchronize identity records and account attributes against the program's authoritative system of record so that every account reflects the current state of its subject after enrollment.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is the ongoing counterpart to Binding to Authoritative Source (Identity Proofing and Enrollment): binding establishes the initial anchor at enrollment, and this activity keeps that anchor current for the life of the account. It is also the upstream signal Deprovisioning-on-Termination Automation consumes, since a termination recorded in the authoritative source is what drives the deprovisioning action.

##### Deprovisioning-on-Termination Automation

- **Description:** Automatically disable and revoke a subject's accounts and access the moment a termination or separation is recorded in the authoritative source, without waiting on manual ticket-driven offboarding.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity handles the clean case where a termination is correctly recorded upstream; Orphaned and Dormant Account Remediation is the backstop that catches the accounts which slip past it because their separation was never recorded or their owner otherwise disappeared.

##### Orphaned and Dormant Account Remediation

- **Description:** Detect accounts with no valid owner or no recent activity and disable or remove them on a defined cadence to shrink the standing attack surface of unused credentials.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the safety net beneath Deprovisioning-on-Termination Automation: where that activity acts on a recorded termination signal, this one finds the accounts that were never cleanly deprovisioned by scanning for absent ownership and inactivity.

##### Duplicate Identity Detection and Reconciliation

- **Description:** Detect multiple accounts or identifiers that resolve to the same real-world subject and reconcile them to a single authoritative identity so that entitlements and audit trails are not fragmented across duplicates.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-4 (partial) mapping; detection is tool-driven matching, but reconciliation — deciding which records to merge and which identifier survives — is a human-adjudicated decision, which is why it is not tagged Automate.

##### Identity/Access Posture Dashboard

- **Description:** Provide a dashboard that surfaces identity and access posture metrics — entitlement sprawl, access review completion, and orphaned/dormant account counts — for the SETA ISSE and program leadership.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This dashboard aggregates signals owned by several outcomes rather than generating them: orphaned/dormant counts come from this outcome, access review completion from Access Reviews, and entitlement sprawl from Identities and Entitlements Lifecycle. It visualizes their combined posture and does not itself perform remediation.

#### Access Reviews

- **Description:** Access Reviews is the periodic recertification and audit layer that sits on top of the ongoing, day-to-day entitlement management performed by Identities and Entitlements Lifecycle, confirming on a defined cadence that the access identities currently hold is still warranted. It defines the scope and objectives of each review, assigns accountable reviewers, stands up review campaigns, captures reviewers' keep-or-revoke decisions, and drives the resulting changes to completion. It does not manage entitlements in the flow of daily work — that is the other outcome's job — but audits the standing state that work produces.
- **NIST Control Mapping:** AC-6(7) (full), AC-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-6(7) (Review of User Privileges) is mapped as full because this outcome is a direct implementation of periodic privilege recertification; AC-2 is partial because only the review sub-requirement of account management lives here, while the rest of the account lifecycle is owned by Centralized Identity Platform, Account Lifecycle and Identity Data Quality, and Identities and Entitlements Lifecycle. AC-2 has no enhancement specific to periodic review — that function is carried entirely by AC-6(7) above — so it remains cited at the base-control level rather than a forced AC-2 enhancement number. The external-user analog of this outcome, External User Access Review and Revocation (External PKI Trust and Sponsorship), reuses the same campaign machinery on a tighter cadence with sponsor re-attestation.

##### Access Review Scope and Objectives

- **Description:** Define which identities, entitlements, and resources each review campaign covers and what the review is intended to certify, documenting the scope and objectives in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)

##### Access Review Assignments

- **Description:** Assign each in-scope entitlement to the accountable reviewer — typically the resource owner or the subject's manager — best positioned to judge whether the access remains warranted.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)

##### Access Review Setup

- **Description:** Stand up each review campaign in the access review tooling, loading its scope, reviewers, cadence, and decision options so that reviewers can be presented with the access to certify.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)

##### Access Review Evaluations

- **Description:** Have assigned reviewers evaluate each entitlement in the campaign and record an explicit keep-or-revoke decision with justification for the access being certified.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)

##### Access Review Outcome Actions

- **Description:** Act on each review decision by revoking or adjusting the entitlements flagged for removal and confirming the changes were applied, closing the loop on the campaign.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Revocations decided here are executed through the same request-and-change path established by Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) rather than a separate teardown mechanism, so that a review-driven removal is applied and audited identically to any other entitlement change.

##### Automated Access Review Campaign Generation and Reminders

- **Description:** Automatically generate recurring review campaigns from defined scope and reviewer assignments and send reviewers escalating reminders until their evaluations are complete.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity automates the recurring execution of Access Review Setup and the follow-through on Access Review Assignments; campaign completion rates it drives are among the metrics surfaced by the Identity/Access Posture Dashboard (Account Lifecycle and Identity Data Quality).

#### Physical and Logical Access Convergence

- **Description:** Physical and Logical Access Convergence integrates the program's physical access control system (PACS) — badge readers, controllers, and credential stores — with the centralized identity platform so that a subject's physical and logical access are governed by one identity rather than two disconnected systems. It binds badge credentials to the same authoritative identity records that drive logical access, lifecycles them together, and correlates physical-presence events against logical activity to expose disagreements between the two. The outcome exists so that identity assurance holds consistently across the cyber-physical boundary rather than stopping at the logical edge.
- **NIST Control Mapping:** PE-3 (partial), PE-2 (partial), AC-2 (partial)
- **Deployment Type:** On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, OT/ICS device
- **Security Impact:** Moderate
- **Supplemental Guidance:** Physical and facility security as a discipline is owned by the Program Security Officer and falls outside the FSSDF's scope (Introduction §1.2); PE-3 and PE-2 are therefore mapped partial because this outcome owns only the identity-platform integration slice — binding physical credentials to the authoritative identity record and correlating physical against logical activity — not the physical access control program itself. Neither control's enhancements are cited here because PE-2 and PE-3 enhancements (escort requirements, guards, barriers, access-control vestibules, and similar) govern physical access control operations that this outcome explicitly does not own; both remain at the base-control level as the most accurate available citation. AC-2 is partial because it extends the standard account lifecycle to badge and physical credentials, and no AC-2 enhancement maps specifically to physical-credential lifecycling; the general account lifecycle machinery is owned by Account Lifecycle and Identity Data Quality. Cloud is excluded from Deployment Type because badge readers and PACS controllers are physical facility infrastructure; a program with a cloud-hosted identity platform and on-premises PACS is the Hybrid case.

##### PACS-to-Identity Platform Integration

- **Description:** Integrate the physical access control system with the centralized identity platform so that badge credentials and physical-access authorizations derive from the same authoritative identity records as logical access.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This integration builds on the platform stood up by Identity Platform Adoption (Centralized Identity Platform); it connects PACS into that authoritative platform rather than establishing a parallel physical-identity store.

##### Physical Access Provisioning and Deprovisioning

- **Description:** Provision and deprovision badge credentials and physical-access rights through the same account lifecycle that governs logical accounts, so that physical access is granted and revoked in lockstep with logical access.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because this extends the termination-driven revocation performed by Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality) to physical credentials, so that a recorded separation disables a subject's badge on the same signal that disables their logical accounts rather than through a manual badge-recovery process.

##### Physical-Logical Access Correlation

- **Description:** Correlate physical-presence events from the PACS against logical-access activity to detect anomalies where the two disagree, such as a logical session from an account whose badge shows the subject off-site.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** A physical-logical mismatch is a high-confidence indicator of a shared, stolen, or spoofed credential; the anomaly signal this activity produces is a candidate input to the Adaptive, Risk-Based Access Control outcome (User Identity Protection), which can turn it into an access-time enforcement decision rather than detection alone.

##### Physical Access Reconciliation and Audit

- **Description:** Reconcile PACS-held physical-access assignments against authoritative identity records on a defined cadence and audit for badge credentials that no longer map to a valid, currently-authorized identity.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the physical-credential analog of Orphaned and Dormant Account Remediation (Account Lifecycle and Identity Data Quality): it catches badges that outlived their subject's authorization because a separation was never propagated to the PACS, backstopping the automated provisioning-and-deprovisioning path the same way orphaned-account remediation backstops logical deprovisioning.

### User Identity Protection

User Identity Protection governs how human identities authenticate, receive baseline access, and stay continuously trustworthy for the life of a session, building on the authoritative identity Identity Platform and Management already establishes. It spans phishing-resistant credential issuance and management, single sign-on, default non-privileged access, and adaptive, risk-based, and continuous authentication that re-evaluates trust as conditions change rather than only at initial login. Where the prior capability answers who an identity is, this one answers how that identity proves itself and what happens to that trust for as long as the session lasts.

#### User Authentication Controls

- **Description:** User Authentication Controls establishes how human users prove themselves at access time, mandating phishing-resistant authenticators as the default and calibrating the required authenticator strength to each identity's assurance level and the sensitivity of the resource being reached. It defines the derived and mobile credential paths, the fallback and step-up policy, and the residual password requirements that govern the cases the primary mechanism cannot cover, and it extends compensating authentication controls to the legacy and OT systems that cannot present a phishing-resistant authenticator at all. Building on the authoritative identity and centralized platform already established, this outcome is where the program's zero-trust, verify-every-access posture becomes a concrete authenticator policy.
- **NIST Control Mapping:** IA-2(1) (full), IA-2(2) (full), IA-2(8) (partial), IA-2(12) (partial), IA-5(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Identity platform, Endpoint/Workstation, OT/ICS device
- **Security Impact:** High
- **Supplemental Guidance:** This outcome carries the multi-factor and authenticator-strength enhancements that Centralized Identity Platform (Identity Platform and Management) explicitly defers downstream: IA-2(1) and IA-2(2) are mapped full because selecting and mandating phishing-resistant authenticators for privileged and non-privileged accounts is the direct implementation of multi-factor authentication for both account classes, while the base IA-2 is satisfied by that platform. IA-2(8) (Access to Accounts — Replay Resistant) is mapped partial because the phishing-resistant authenticators mandated as the primary mechanism are inherently replay- and verifier-impersonation-resistant for the authentication exchange itself, while the residual password fallback covered by Password Security is not; session- and token-replay resistance after authentication completes is a distinct concern, governed by SC-23 (Session Authenticity) under Continuous Authentication's Session and Token Lifetime Policy rather than by this control. IA-2(12) (Acceptance of PIV Credentials) is mapped partial because this outcome governs the program's acceptance of internally issued PIV/CAC and derived PIV credentials, while their issuance is owned by Credential Management (person entities) and acceptance of other-agency PIV is owned by External PKI Trust and Sponsorship (IA-8(1)). IA-5(1) (Password-Based Authentication) is mapped partial because only the residual fallback slice of password-based authentication lives here — the Password Security activity — consistent with the zero-trust phishing-resistant-first posture that minimizes password use. Cyber-Physical System (OT/ICS) appears in Deployment Type solely on account of OT/Legacy Authentication Compensating Controls; Derived/Mobile Credentials does not apply in an Air-Gapped/Isolated deployment with no mobile-device relationship, while the remaining activities apply across the other four environments.

##### Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2)

- **Description:** Select and mandate phishing-resistant authenticators — PIV, CAC, and FIDO2/WebAuthn — as the program's primary authentication mechanism, and document the approved authenticator types and their permitted use in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the selection-and-mandate decision that carries the outcome's IA-2(1)/IA-2(2) full mappings; the physical issuance and provisioning of the selected authenticators is owned by Credential Management (person entities), and their access-time acceptance and enforcement is configured on the platform stood up by Centralized Identity Platform.

##### Assurance-Level-to-Resource-Sensitivity Mapping

- **Description:** Map each identity assurance level (IAL1/IAL2/IAL3) and resource-sensitivity tier to the authenticator assurance level and phishing-resistant authenticator strength required at access time, and document the mapping in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The identity assurance level this activity consumes is determined upstream by Identity Assurance Level Determination (Identity Platform and Management > Identity Proofing and Enrollment); this activity is the named downstream consumer that translates that IAL, per NIST SP 800-63A/63B, into the authenticator assurance level (AAL) and authenticator strength enforced when an identity reaches a resource of a given sensitivity.

##### Derived/Mobile Credentials

- **Description:** Issue and manage derived PIV credentials for mobile and other form factors that cannot accept a physical PIV/CAC card, binding each derived credential to the subject's already-proofed identity per NIST SP 800-157.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Derived credentials build on the identity already proofed and bound under Identity Proofing and Enrollment rather than re-proofing the subject; they extend phishing-resistant authentication to mobile form factors where a card reader is impractical and do not apply in an Air-Gapped/Isolated deployment with no mobile-device relationship.

##### Fallback/Step-Up Authenticator Policy

- **Description:** Define the policy governing when a weaker fallback authenticator may be used in place of the primary phishing-resistant authenticator and when a stronger step-up authenticator is required for sensitive actions, and document it in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity defines the policy only; its access-time enforcement is carried out by Step-Up Re-Authentication Triggers (Continuous Authentication) and by the fallback paths governed by Password Security and PIV-Denied and Degraded-Connectivity Fallback (Credential Management). Consistent with the DoW zero trust phishing-resistant-first posture, the policy constrains fallback to weaker authenticators only where a phishing-resistant option is genuinely unavailable.

##### Password Security

- **Description:** Establish password composition, screening against breached-password lists, and lifecycle requirements per NIST SP 800-63B for the residual cases where a password must serve as a fallback authenticator, and document them in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(1) (partial) mapping. Consistent with the Protect pillar's DoW zero trust phishing-resistant-first posture, passwords are treated as a compensating fallback authenticator for systems that cannot yet support phishing-resistant authentication, not as a primary mechanism; the requirements follow NIST SP 800-63B guidance favoring length and breached-list screening over periodic forced rotation.

##### OT/Legacy Authentication Compensating Controls

- **Description:** Define compensating authentication controls — such as gateway-mediated authentication, network-enforced access restrictions, and monitored shared-credential handling — for legacy and OT systems that cannot support phishing-resistant authenticators, and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity addresses authenticating human operators to legacy/OT systems that cannot present a phishing-resistant authenticator, and complements OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection), which handles the distinct problem of establishing the device's own identity; the compensating controls defined here lean on the network- and gateway-based mechanisms that outcome and the network pillar's IT/OT zone-and-conduit segmentation provide. This activity is the sole reason Cyber-Physical System (OT/ICS) appears in the outcome's Deployment Type.

#### Credential Management (person entities)

- **Description:** Credential Management (person entities) owns the physical lifecycle of the phishing-resistant authenticators that User Authentication Controls selects — issuing PIV, CAC, and derived credentials to identities already proofed and bound upstream, renewing and re-keying them before expiration, and revoking them the moment a subject separates, loses a card, or is compromised. It stands up the internal revocation infrastructure and performs the certificate-path and revocation-status checking that keeps every active credential trustworthy at authentication time, and it defines the fallback procedures that keep authentication possible when that infrastructure or the connectivity to it is unavailable. Where User Authentication Controls decides which authenticators the program accepts, this outcome puts those authenticators in subjects' hands and keeps their validity current for their working life.
- **NIST Control Mapping:** IA-5 (partial), IA-5(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** IA-5 is mapped as partial because this outcome owns only the person-entity PKI-credential slice of authenticator management — PIV/CAC issuance, renewal, and revocation — while password-based authenticator management (IA-5(1)) is owned by Password Security (User Authentication Controls) and non-person authenticator and secret management is owned by Non-Person Entity Identity Protection. IA-5(2) (Public Key-Based Authentication) is cited as partial because this outcome covers only the internally issued PIV/CAC side of PKI-based authentication — constructing the certificate path to the program's own trust anchor and checking revocation status against the program's own OCSP/CRL infrastructure — while the external-issuer side of the same control (trust-chain construction to an external anchor and revocation checking against external OCSP/CRL) is owned by External PKI Trust and Sponsorship (Identity Platform and Management), whose mapping already cites IA-5(2) (partial) and names this outcome as the internal counterpart; the two differ only in whose revocation infrastructure is queried. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because credential issuance is to person entities and the issuance and status-checking infrastructure is enterprise identity infrastructure, not OT device identity, which is handled by OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection. Air-Gapped/Isolated is included because internally issued PIV/CAC, offline-distributed CRLs, and locally cached revocation data all operate within an isolated enclave, and the PIV-denied and degraded-connectivity fallback case is especially relevant there.

##### PIV/CAC Credential Issuance

- **Description:** Issue and provision the PIV, CAC, and FIDO2 authenticators selected by Phishing-Resistant Authenticator Selection to identities already proofed and bound under Identity Proofing and Enrollment, without re-proofing the subject.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is the downstream consumer that Phishing-Resistant Authenticator Selection (User Authentication Controls) names as owning the physical issuance and provisioning of the authenticator types it selects; it issues credentials to identities already established by Identity Proofing and Enrollment rather than re-proofing them, consistent with how Derived/Mobile Credentials binds to the already-proofed identity. Derived and mobile form factors are issued by that separate activity; this activity covers physical PIV/CAC and FIDO2 hardware issuance.

##### Credential Revocation and Renewal

- **Description:** Revoke a subject's credentials on separation, loss, or compromise and renew or re-key them before expiration so that every active PIV/CAC remains valid and every credential no longer entitled to trust is promptly rendered untrusted.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Revocation on separation acts on the same recorded-termination signal that drives Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality), extending that signal to the subject's PKI credential; the revocation state this activity produces is what Credential Status Checking (OCSP/CRL) then publishes and queries at authentication time.

##### PIV-Denied and Degraded-Connectivity Fallback

- **Description:** Define the fallback authentication procedures that apply when PIV/CAC issuance or validation infrastructure is unavailable or connectivity to revocation services is degraded, and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is distinct from Fallback/Step-Up Authenticator Policy (User Authentication Controls): that activity defines the general policy for when a weaker authenticator may substitute for the primary one, whereas this one specifically handles the resilience case where the PIV/CAC infrastructure itself is unavailable or the connectivity needed to check revocation status is degraded — for example, falling back to the locally cached revocation data IA-5(2) permits. It is especially relevant to Air-Gapped/Isolated and intermittently connected deployments, where continuous access to online revocation services cannot be assumed.

##### Credential Status Checking (OCSP/CRL)

- **Description:** Stand up and operate the internal OCSP responder or CRL distribution point that publishes PIV/CAC revocation status, and validate internally issued PIV/CAC at authentication time by constructing the certificate path to the program's trust anchor and confirming revocation status against it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(2) (partial) mapping and is the internal-issuer counterpart to External Credential Validation and Revocation Checking (External PKI Trust and Sponsorship), which performs the equivalent revocation check for externally issued credentials; the two differ only in whose revocation infrastructure is queried. It consumes the revocation state produced by Credential Revocation and Renewal so that a credential revoked there stops authenticating on the next status check.

#### Single Sign on (SSO)

- **Description:** Single Sign on (SSO) consolidates authentication so that a subject proves themselves once against the centralized identity platform and gains federated access to the applications onboarded behind it, rather than maintaining separate credentials per application. It plans the federation approach — selecting the protocols, deciding how applications are onboarded, and scoping how far a single authenticated session is shared — and then integrates each in-scope application against the platform to realize that plan. By routing application authentication through one authoritative platform, it removes the credential sprawl and inconsistent enforcement that per-application authentication produces.
- **NIST Control Mapping:** None — see Supplemental Guidance
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** SSO does not independently satisfy a distinct NIST control. The base IA-2 requirement it extends to federated applications is already mapped full by Centralized Identity Platform (Identity Platform and Management), and the multi-factor and authenticator-strength enhancements enforced at the SSO entry point are mapped by User Authentication Controls; per the Full vs. Partial Satisfaction rule (Control Mapping Methodology §5.2.4), a control already claimed full by one outcome should not be re-cited partial by another that merely delivers or federates that same authentication rather than contributing new control satisfaction. SSO is the delivery pattern that extends already-satisfied authentication to onboarded applications, not an independent source of control coverage. Session and token lifetime and replay resistance for the SSO sessions this outcome establishes are governed by Session and Token Lifetime Policy (Continuous Authentication) rather than duplicated here. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because OT and legacy devices generally cannot participate in federated web SSO; Air-Gapped/Isolated is included because internal applications can federate to an internally hosted identity platform within an isolated enclave.

##### SSO Planning

- **Description:** Select the federation protocols (SAML/OIDC), define the application onboarding strategy, and determine the session-sharing scope for SSO, and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The planning here presumes the centralized platform stood up by Centralized Identity Platform (Identity Platform and Management) as the identity provider SSO federates against; the session-sharing scope decided here bounds how far one authenticated session reaches, while the lifetime of that session is governed downstream by Session and Token Lifetime Policy (Continuous Authentication).

##### SSO Configuration

- **Description:** Integrate each in-scope application against the centralized identity platform using the selected federation protocol so that users authenticate once and receive federated access to the onboarded applications.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity federates applications against the platform provided by Centralized Identity Platform rather than configuring per-application credentials, delivering the already-satisfied IA-2 authentication (Centralized Identity Platform) and its enhancements (User Authentication Controls) to each onboarded application rather than contributing independent control satisfaction; the authenticator strength enforced at the SSO entry point is the phishing-resistant authenticator policy defined by User Authentication Controls, so onboarding an application to SSO inherits that enforcement rather than defining its own.

#### Non-Privileged Access Control

- **Description:** Non-Privileged Access Control establishes the role and group model that governs what an ordinary, non-privileged identity is entitled to reach, defining the minimal default permissions every identity holds before any role is assigned, the platform-provided and program-defined roles that grant scoped access beyond that default, and the group-based access control baseline that ties those roles to resource access. It is the authoritative, single definition of the non-privileged half of the program's access model, built once here so that downstream outcomes assemble and assign these roles and groups rather than reinventing them. Keep every role and the default baseline scoped to least privilege, so that access is granted by deliberate role assignment rather than accumulated by default.
- **NIST Control Mapping:** AC-3(7) (partial), AC-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-3(7) (Role-Based Access Control) is cited rather than the bare AC-3 base because this outcome implements exactly a role-based access control policy — platform-defined and custom non-privileged roles and the group-based baseline that binds them to resources; it is partial because this outcome owns only the non-privileged half of that policy, while the privileged roles are owned by the sibling Privileged Access Control outcome (Privileged Access Management), and the two are tracked jointly to satisfy the control. AC-6 (Least Privilege) is partial because Default Permissions embodies the least-privilege baseline for non-privileged identities, while least privilege is also enforced across other outcomes, including Identities and Entitlements Lifecycle's permissions right-sizing. This outcome is the authoritative source of the role and group model that Entitlement Management (Identities and Entitlements Lifecycle) assembles into access packages and that External User Access Authorization Mapping (External PKI Trust and Sponsorship) draws on for external users, rather than either defining a parallel scheme. Cyber-Physical System (OT/ICS) is excluded because the non-privileged role model is enterprise identity-platform infrastructure that OT and legacy devices do not participate in; Air-Gapped/Isolated is included because roles, groups, and default permissions all apply within an isolated enclave.

##### Default Permissions

- **Description:** Define the minimal baseline set of permissions every non-privileged identity receives by default before any role is assigned, holding that baseline to least privilege, and document it in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This baseline is the least-privilege floor the outcome's AC-6 (partial) mapping rests on: an identity with no role assigned should reach only what every member of the program legitimately needs, so that all further access is an explicit, auditable role grant rather than a default.

##### Platform-Defined Non-Privileged Roles

- **Description:** Catalog and adopt the out-of-the-box non-privileged roles the identity platform ships, mapping each to the program's access needs and disabling those that grant more than a non-privileged identity should hold.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Adopting the platform's built-in roles first keeps the model close to the vendor's supported baseline; Custom Non-Privileged Roles extends it only where a genuine access need has no platform-provided equivalent.

##### Custom Non-Privileged Roles

- **Description:** Design and build program-defined non-privileged roles for the access needs the platform's built-in roles do not cover, scoping each to the minimum permissions its function requires.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Custom roles are built only where Platform-Defined Non-Privileged Roles leaves a genuine gap; each is held to least privilege so it does not become a broad catch-all role that erodes the model.

##### Non-Privileged Group Access Control (GBAC) Baseline

- **Description:** Define the group-based access control baseline that ties the platform-defined and custom non-privileged roles to resource access, establishing the standard groups, their role assignments, and the resources each group reaches.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This baseline completes the role and group model by binding roles to resources through groups; it carries the group-membership half of the outcome's AC-3(7) (partial) mapping, and the groups defined here are the same units Entitlement Management (Identities and Entitlements Lifecycle) assembles into assignable access packages rather than a separate scheme.

#### Adaptive, Risk-Based Access Control

- **Description:** Adaptive, Risk-Based Access Control owns the access-time decision layer that evaluates identity, device, location, and risk-score signals against defined policy at the moment access is requested and renders an allow, deny, or step-up-authentication decision. It stands up the policy engine that performs that evaluation and defines the risk-based policies the engine enforces, turning the identity-threat and physical-logical anomaly signals that detection produces into enforcement rather than alerts alone. Where earlier outcomes decide who an identity is and what role it holds, this outcome decides, per access attempt and in light of current risk, whether that access proceeds as-is, is denied, or must be reproven.
- **NIST Control Mapping:** AC-3(13) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** AC-3(13) (Attribute-Based Access Control) is cited rather than the bare AC-3 base because the policy engine enforces access on the combination of subject, device, location, and risk attributes evaluated at request time, which is precisely attribute-based access control; it is partial because this outcome covers the identity-layer, access-time slice of ABAC, while attribute-based enforcement at the data and application layers lives in those pillars. The risk signals this outcome consumes are produced upstream by Identity Platform Protection Tool Deployment (Identity Platform Protection), whose supplemental guidance names this outcome as a downstream consumer, and by Physical-Logical Access Correlation (Physical and Logical Access Convergence), whose physical-logical mismatch anomaly is a candidate input here; this outcome is where those signals become access-time enforcement decisions rather than detection alone. This is the policy-decision layer only — ongoing, in-session risk scoring and session-level enforcement actions such as revoking or stepping up an already-active session as risk changes mid-session are a distinct, session-lifecycle layer owned by Continuous Authentication, which sits alongside this outcome rather than overlapping it. Cyber-Physical System (OT/ICS) is excluded because the engine operates on enterprise identity access; Air-Gapped/Isolated is included because an isolated enclave can run the engine on locally available signals, where the physical-logical correlation input is especially relevant.

##### Adaptive, Risk-Based Access Tool Deployment

- **Description:** Deploy the adaptive access policy engine — a conditional-access or equivalent decision service — that evaluates identity, device, location, and risk-score signals at the moment access is requested and renders an allow, deny, or step-up-authentication decision.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The engine is the enforcement point that consumes the identity risk signals from Identity Platform Protection Tool Deployment (Identity Platform Protection) and the physical-logical anomaly signal from Physical-Logical Access Correlation (Physical and Logical Access Convergence); standing up the engine is the automated decision mechanism, while the policies it evaluates are defined by Adaptive, Risk-Based Access Policy Definition.

##### Adaptive, Risk-Based Access Policy Definition

- **Description:** Define the risk-based access policies the engine enforces — the risk thresholds, signal combinations, and resource-sensitivity conditions that map to an allow, deny, or step-up-authentication outcome — and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-3(13) (partial) mapping, defining the attribute and risk conditions the engine evaluates; the step-up decisions it specifies invoke the authenticator-strength policy set by Fallback/Step-Up Authenticator Policy (User Authentication Controls), and the ongoing session-level response to mid-session risk change is owned separately by Continuous Authentication.

#### Continuous Authentication

- **Description:** Continuous Authentication owns the session-lifecycle trust layer that keeps re-evaluating an already-authenticated identity for as long as its session lasts, rather than trusting the initial login until the session simply expires. It continuously scores each active session's risk from ongoing signals and, as that score changes mid-session, takes graduated session-level action — forcing step-up re-authentication when risk rises, revoking the session and its tokens outright when risk becomes severe, and expiring sessions and rotating tokens on a bounded lifetime regardless of risk. Keep this layer distinct from the access-time policy decision Adaptive, Risk-Based Access Control renders: that outcome decides whether a new access proceeds, while this one governs what happens to trust inside a session that is already open.
- **NIST Control Mapping:** AC-12 (full), IA-11 (full), SC-23 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** AC-12 (Session Termination) is cited at the base-control level and full because this outcome automatically terminates active sessions on both of the conditions the control anticipates — a risk-driven trigger event (Session/Token Revocation on Risk Change) and an elapsed lifetime or idle timeout (Session and Token Lifetime Policy) — and no AC-12 enhancement describes those triggers more specifically than the base. IA-11 (Re-authentication) is mapped full because Step-Up Re-Authentication Triggers, together with the lifetime-driven re-authentication Session and Token Lifetime Policy forces, is the authoritative implementation of requiring a user to re-authenticate under defined circumstances. SC-23 (Session Authenticity) is mapped partial because the short bounded lifetimes and token and refresh-token rotation set by Session and Token Lifetime Policy protect the authenticity and replay resistance of sessions and tokens after authentication completes — a distinct concern from the authenticator-exchange replay resistance IA-2(8) covers at User Authentication Controls — and partial because SC-23 also touches session mechanisms in the application and network pillars beyond identity-platform session handling. This is the session-lifecycle enforcement layer only — the access-time allow, deny, or step-up policy decision rendered when a new access is requested is owned by the sibling Adaptive, Risk-Based Access Control outcome, which sits alongside this one rather than overlapping it; this outcome acts on trust that has already been granted and is now decaying, not on the initial grant. Cyber-Physical System (OT/ICS) is excluded because session scoring and termination operate on enterprise identity-platform and federated-application sessions that OT and legacy devices do not hold; Air-Gapped/Isolated is included because sessions within an isolated enclave still carry bounded lifetimes and can be scored and terminated on locally available signals.

##### Session Risk Scoring

- **Description:** Continuously compute a per-session risk score for each already-active session from ongoing signals — including the identity threat signals produced by Identity Platform Protection Tool Deployment, device posture, and behavioral and location changes — and document the scoring inputs and thresholds in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is the ongoing-scoring engine the other three activities act on: it is the named downstream consumer of the identity risk signals from Identity Platform Protection Tool Deployment (Identity Platform Protection), reusing those same signals for in-session scoring rather than only at access time, where Adaptive, Risk-Based Access Control consumes them. It scores trust continuously for the life of a session, and its threshold crossings are what fire Step-Up Re-Authentication Triggers at moderate risk and Session/Token Revocation on Risk Change at severe risk.

##### Step-Up Re-Authentication Triggers

- **Description:** Configure the identity platform to force step-up re-authentication when a session's risk score crosses a defined mid-session threshold, requiring the subject to re-prove at the authenticator strength set by Fallback/Step-Up Authenticator Policy.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the in-session execution mechanism that Fallback/Step-Up Authenticator Policy (User Authentication Controls) names as carrying out its access-time enforcement, and it invokes the authenticator strength that policy sets when the step-up is triggered — the counterpart to the step-up decisions Adaptive, Risk-Based Access Policy Definition specifies at access time. It is the lower-severity response in this outcome: it demands re-proof of the existing session rather than killing it, whereas Session/Token Revocation on Risk Change ends the session outright once risk exceeds the point where re-proof is sufficient.

##### Session/Token Revocation on Risk Change

- **Description:** Configure the identity platform to automatically revoke an active session and invalidate its issued tokens when its risk score crosses a severity threshold beyond which step-up re-authentication is no longer sufficient, forcing a full new authentication.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the session-level counterpart to the access-time denial Adaptive, Risk-Based Access Control renders: where that outcome refuses a new access at request time, this one kills a session already in progress when Session Risk Scoring reports severe risk. It is deliberately the higher-severity response than Step-Up Re-Authentication Triggers — it terminates the session and invalidates its tokens rather than merely requiring re-proof — and it contributes to the outcome's AC-12 (full) mapping alongside the lifetime-driven termination in Session and Token Lifetime Policy.

##### Session and Token Lifetime Policy

- **Description:** Define the maximum session lifetime, idle-timeout, and token and refresh-token rotation requirements — governing both direct platform sessions and the SSO-established sessions Single Sign on (SSO) creates — and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-23 (partial) mapping and the lifetime-and-idle half of its AC-12 (full) mapping: bounded session lifetimes, idle timeouts, and token and refresh-token rotation both terminate sessions on elapsed time and protect session and token authenticity after authentication completes, distinct from the authenticator-exchange replay resistance User Authentication Controls' IA-2(8) (partial) mapping covers. The lifetimes defined here govern the SSO sessions SSO Planning and SSO Configuration (Single Sign on) establish — those outcomes bound how far a single session is shared but defer its lifetime and replay resistance here — as well as direct platform sessions, rather than either being duplicated per outcome.

### Non-Person Entity Identity Protection

Non-Person Entity Identity Protection extends the same proofing-to-continuous-trust discipline User Identity Protection applies to humans onto the workloads, service accounts, AI agents, servers, and devices that authenticate without a person present. It establishes native, credential-free identity for cloud workloads and service accounts wherever the platform supports it, falls back to managed and vaulted credentials where it cannot, governs the AI agents that act on the program's behalf as bounded, attributable identities layered on that base credential, authenticates servers and services to each other through mutual TLS, and detects and protects the secrets that non-person authentication still depends on. Where a device or system cannot support any of this — legacy or OT equipment with no native identity capability — this capability closes that gap with network- and gateway-based compensating controls instead.

#### Cloud Workload Identities

- **Description:** Cloud Workload Identities establishes native, credential-free identity for the program's cloud workloads by adopting the cloud provider's own workload identity mechanism — managed identities, IAM roles for compute, and equivalents — as the primary way a workload proves itself, rather than issuing it a secret to carry. It right-sizes the permissions those identities hold, integrates application code to authenticate through the platform mechanism instead of an embedded credential, and then actively finds and removes the static credentials that native identity renders unnecessary. Treat the native mechanism as the default for every workload the platform supports, so that a workload's identity is an attribute of the platform it runs on rather than a secret that can be stolen, leaked, or left behind in code.
- **NIST Control Mapping:** IA-9 (partial), AC-6 (partial), IA-5(7) (partial)
- **Deployment Type:** Cloud, Hybrid
- **Affected Components:** Compute, Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 (Service Identification and Authentication) is cited at the base-control level because its Rev 5 enhancements — the former IA-9(1) and IA-9(2) — were withdrawn and incorporated into the base control, leaving no enhancement that describes this outcome more precisely; it is partial because Cloud Workload Identities covers only the cloud-native workload slice of service identification and authentication, while service-account identity is owned by Application and Service Account Identities and server-to-server authentication by Server and Services Authentication, the three tracked jointly to satisfy the control. AC-6 (Least Privilege) is partial because Cloud Workload Identity Permissions right-sizes the permissions of workload identities specifically — the non-person counterpart to the human effective-permissions right-sizing Permissions Management (Identities and Entitlements Lifecycle) performs, and to the sibling Service Account Least Privilege — while least privilege is enforced across other outcomes as well. IA-5(7) (No Embedded Unencrypted Static Authenticators) is cited because Native/Local Credential Elimination directly implements the prohibition on embedding static authenticators in code and configuration; it is partial because detection and protection of secrets across the wider codebase and non-code surfaces is owned by the Secrets and Credentials Detection and Secrets and Credentials Protection outcomes, whose scanning this outcome's elimination draws on. Deployment Type is limited to Cloud and Hybrid because native workload identity is a capability of the cloud provider's platform; the fallback managed- and vaulted-credential path for workloads the platform cannot natively identify is owned by Application and Service Account Identities, and OT and legacy device identity by OT/Legacy Device Identity Controls, so On-Premises-only, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated footprints are served by those outcomes rather than here.

##### Cloud Workload Identity Selection

- **Description:** Select and adopt the cloud provider's native workload identity mechanism — such as managed identities or IAM roles for compute — as the program's primary non-person identity model for every cloud workload the platform can natively identify.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the selection-and-mandate decision the rest of the outcome builds on: Cloud Workload Identity Code Authentication Integration wires application code to the mechanism chosen here, and Native/Local Credential Elimination removes the static credentials it renders unnecessary. Workloads the platform cannot natively identify fall back to the managed- and vaulted-credential path owned by Application and Service Account Identities rather than being forced onto this mechanism.

##### Cloud Workload Identity Permissions

- **Description:** Continuously scope and right-size the permissions granted to each workload identity, removing unused and excessive entitlements so that a workload holds only the access its function requires.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6 (partial) mapping and is the workload counterpart to Permissions Management (Identities and Entitlements Lifecycle), whose guidance names it as one of the non-person least-privilege activities that right-size the equivalent permissions for workloads; it applies the same continuous, tool-driven right-sizing to workload identities that Permissions Management applies to human and effective permissions, distinct from Service Account Least Privilege, which does so for service accounts, and Agent Tool/API Access Scoping (AI Agent Identities), which does so for the tools, APIs, and data sources an AI agent identity may invoke.

##### Cloud Workload Identity Code Authentication Integration

- **Description:** Integrate application code to obtain its identity and access tokens from the native workload identity mechanism at runtime — through the platform's identity SDK or instance metadata endpoint — rather than reading an embedded or configured credential.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is what makes credential elimination possible: once code authenticates through the mechanism selected by Cloud Workload Identity Selection, the embedded credential it previously relied on becomes dead weight that Native/Local Credential Elimination can safely remove. It is the workload-code analog of Service Account Code Authentication Integration (Application and Service Account Identities), which performs the equivalent integration for the service-account fallback path.

##### Native/Local Credential Elimination

- **Description:** Find and remove the embedded, static, and locally stored credentials — API keys, connection strings, and passwords — that native workload identity has rendered unnecessary, confirming each workload authenticates solely through its platform identity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and closes the gap the other three activities open: it draws on the scanning owned by Secrets and Credentials Detection (Agentless Scanning) to locate embedded credentials, then removes them once Cloud Workload Identity Code Authentication Integration has given the workload a credential-free path. It is not tagged Automate because detection is owned by that separate scanning activity and the removal itself is engineering remediation rather than an automated enforcement gate; credentials that genuinely cannot be eliminated are moved into the vaulted path owned by Secrets and Credentials Protection rather than left embedded.

#### Application and Service Account Identities

- **Description:** Application and Service Account Identities establishes the fallback, credential-carrying identity path for the workloads and applications that cannot use the native cloud workload identity Cloud Workload Identities provides — on-premises services, workloads on platforms with no native identity mechanism, and cross-boundary integrations — by provisioning traditional service accounts under governed control instead. It creates those accounts through an owned, approved process rather than ad hoc, continuously right-sizes the permissions they hold, and authenticates them with the strongest available credential, preferring certificate-based authentication and vaulting a client secret only where certificates are not possible. Treat this as the managed alternative to native workload identity, so that a workload the platform cannot natively identify still holds a governed, least-privileged, and non-embedded credential rather than an ungoverned secret.
- **NIST Control Mapping:** IA-9 (partial), AC-6 (partial), IA-5(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 (Service Identification and Authentication) is cited at the base-control level — its Rev 5 enhancements were withdrawn into the base — and partial because this outcome owns the service-account identity slice of service identification and authentication, the fallback for workloads the platform cannot natively identify, while the cloud-native workload slice is owned by Cloud Workload Identities and server-to-server authentication by Server and Services Authentication, the three tracked jointly to satisfy the control. AC-6 (Least Privilege) is partial because Service Account Least Privilege right-sizes the permissions of service accounts specifically — the second non-person least-privilege complement Permissions Management (Identities and Entitlements Lifecycle) names alongside Cloud Workload Identity Permissions — while least privilege is enforced across other outcomes as well. IA-5(2) (Public Key-Based Authentication) is cited because Certificate-Based Credentials makes certificate-based, PKI-backed authentication the preferred authenticator for service accounts; it is partial because the residual client-secret path (Client Secret Fallback) and the vaulting and rotation of those secrets are owned by Secrets and Credentials Protection, and the underlying certificate issuance and lifecycle by the data pillar's key management. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because service accounts exist wherever workloads authenticate without native platform identity, including within isolated enclaves; Cyber-Physical System (OT/ICS) is excluded because OT and legacy device identity is owned by OT/Legacy Device Identity Controls.

##### Service Account Creation

- **Description:** Provision service accounts only through a governed request-and-approval process — each with a named owner, a defined purpose, and a lifecycle bound to that purpose — rather than ad hoc, and document the provisioning process in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the governed-provisioning decision the rest of the outcome builds on — the service-account counterpart to Cloud Workload Identity Selection (Cloud Workload Identities), which mandates the native mechanism for workloads the platform can identify; accounts created here are then right-sized by Service Account Least Privilege and credentialed by Certificate-Based Credentials or Client Secret Fallback.

##### Service Account Least Privilege

- **Description:** Continuously scope and right-size the permissions each service account holds, removing unused and excessive entitlements so that a service account retains only the access its function requires.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6 (partial) mapping and is the service-account counterpart to Permissions Management (Identities and Entitlements Lifecycle), whose guidance names it as one of the non-person least-privilege activities alongside Cloud Workload Identity Permissions and Agent Tool/API Access Scoping (AI Agent Identities); it applies the same continuous, tool-driven right-sizing to service accounts that Cloud Workload Identity Permissions applies to workload identities, Agent Tool/API Access Scoping applies to AI agent tool and API access, and Permissions Management applies to human and effective permissions.

##### Certificate-Based Credentials

- **Description:** Configure service accounts to authenticate with certificate-based credentials wherever the platform and application support them, in preference to shared client secrets, as the strongest available authenticator for this fallback path.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(2) (partial) mapping, making PKI-backed certificate authentication the preferred credential for service accounts; the certificate issuance and lifecycle it depends on are owned by the data pillar's key management, and the residual case where certificates cannot be used falls to Client Secret Fallback rather than being forced onto this path.

##### Client Secret Fallback

- **Description:** Where certificate-based authentication is not possible, issue the service account a client secret and store it in the secrets vault through NPE Credential Vault Integration (Secrets and Credentials Protection) rather than leaving it in application configuration or source.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the residual path taken only when Certificate-Based Credentials cannot be used, not a default; the secret it issues is vaulted and rotated by NPE Credential Vault Integration and Automated Secret Rotation (Secrets and Credentials Protection) rather than held in configuration, and application code reads it at runtime through Service Account Code Authentication Integration.

##### Service Account Code Authentication Integration

- **Description:** Integrate application code to obtain the service account's credential from its certificate store or the secrets vault at runtime, rather than reading an embedded or hard-coded secret from configuration or source.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is the service-account fallback analog that Cloud Workload Identity Code Authentication Integration (Cloud Workload Identities) names as its counterpart: where that integration wires code to the native platform mechanism, this one wires code to the certificate store or vaulted secret established by Certificate-Based Credentials and Client Secret Fallback, keeping the credential out of configuration and source in either case.

#### AI Agent Identities

- **Description:** AI Agent Identities governs the autonomous and semi-autonomous AI agents the program runs as first-class non-person identities, layering agent-specific controls on top of the base credential an agent must already hold — a native cloud workload identity from Cloud Workload Identities or a governed service account from Application and Service Account Identities — rather than re-establishing that base identity itself. Register each agent as its own governed identity, issue it short-lived task-scoped credentials, continuously right-size the tools and data sources it may reach, bind its actions to the principal that invoked them, and gate its high-risk actions behind human approval. Treat the agent as a bounded, attributable actor whose blast radius, reachable capabilities, and irreversible actions are all constrained by design, so that a manipulated or misbehaving agent cannot act beyond the task it was given.
- **NIST Control Mapping:** AC-6 (partial), AU-10 (partial), AC-3(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 (Service Identification and Authentication) is deliberately not claimed here: an AI agent authenticates using the base non-person identity established by Cloud Workload Identities or Application and Service Account Identities, so the service-identification-and-authentication control those outcomes track jointly with Server and Services Authentication is already satisfied before this outcome begins, and extending that three-way joint claim to a fourth outcome would double-count the same authentication rather than describe a distinct one — this outcome adds an agent-governance layer above that identity, not a new service identity. AC-6 (Least Privilege) is partial because Agent Tool/API Access Scoping right-sizes which tools, APIs, and data sources an agent identity may invoke — the tool-calling counterpart that joins Cloud Workload Identity Permissions (Cloud Workload Identities), Service Account Least Privilege (Application and Service Account Identities), and Permissions Management (Identities and Entitlements Lifecycle) as the fourth non-person and human least-privilege activity tracked jointly to satisfy the control. AU-10 (Non-Repudiation) is cited at the base-control level for Delegated Authority Attribution, which binds each agent action to the human or system principal that invoked it; the base control is the closest fit because its own definition already covers "a process acting on behalf of an individual" performing an action — precisely the agent on-behalf-of chain — while its Rev 5 enhancements narrow to concerns this activity does not own (AU-10(1) and AU-10(2) bind and validate an information producer's identity to produced data, AU-10(3) maintains chain of custody as information transfers between organizations, and AU-10(4) validates a reviewer's identity), none describing agent action attribution more precisely than the base. AC-3(2) (Dual Authorization) is partial because High-Risk Action Human Approval Gate requires a second, human approver before an agent executes a defined set of high-risk or irreversible actions, while the broader enforcement of access restrictions is satisfied across other outcomes. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because AI agents run wherever their host compute runs — including locally hosted models inside an isolated enclave, where task-scoped issuance, tool scoping, attribution, and human approval gating all still apply — and Cyber-Physical System (OT/ICS) is excluded because OT and legacy device identity is owned by OT/Legacy Device Identity Controls.

##### Agent Identity Registration

- **Description:** Provision each AI agent as its own governed non-person identity — never a person account or a shared generic service account — recording its owning team, purpose, underlying model, and the tools and data sources it is authorized to reach, and document the registration process in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the governed-provisioning decision the rest of the outcome builds on — the agent-specific counterpart to Service Account Creation (Application and Service Account Identities) and Cloud Workload Identity Selection (Cloud Workload Identities) — naming the agent as its own identity rather than disguising it as a person account or a shared generic service account. It carries no independent control citation of its own; the agent still authenticates through the base credential owned by those outcomes, and the identity registered here is then bounded by Task-Scoped Credential Issuance, Agent Tool/API Access Scoping, Delegated Authority Attribution, and High-Risk Action Human Approval Gate.

##### Task-Scoped Credential Issuance

- **Description:** Issue each agent short-lived, task- or session-scoped credentials sized to the job at hand rather than a standing broad role, so that a manipulated or misbehaving agent's blast radius is bounded to that session.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is a provisioning-and-foundation control that carries no independent outcome-level citation: it deliberately does not extend the AC-2(6) (Dynamic Privilege Management) joint tracking that Permissions Management (Identities and Entitlements Lifecycle), Just in Time Access, and OT/Legacy Scheduled Maintenance-Window Access (both Privileged Access Management) already share, since those govern time-bound elevation of a human's standing privilege rather than the per-session sizing of an agent's credential. The short-lived credential it issues is the scoped, task-bound credential that High-Risk Action Human Approval Gate then gates at the action level, and it is sized against the tool and data-source scope maintained by Agent Tool/API Access Scoping.

##### Agent Tool/API Access Scoping

- **Description:** Continuously right-size which tools, APIs, and data sources each agent identity may invoke, removing unused and excessive tool grants so that an agent can reach only the capabilities its task requires.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6 (partial) mapping and is the tool-calling analog of Cloud Workload Identity Permissions (Cloud Workload Identities) and Service Account Least Privilege (Application and Service Account Identities): where those right-size the platform permissions of workload and service-account identities and Permissions Management (Identities and Entitlements Lifecycle) does the same for human and effective permissions, this activity applies the same continuous, tool-driven right-sizing to which tools, APIs, and data sources an AI agent identity may invoke, joining those three as the fourth co-claimant of AC-6 across the non-person and human least-privilege activities.

##### Delegated Authority Attribution

- **Description:** Bind every agent action back to the human or system principal that invoked it through an on-behalf-of chain, so that each action is attributable to an accountable party rather than to the agent alone.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-10 (partial) mapping. AU-10 (Non-Repudiation) is cited at the base-control level because its definition already covers "a process acting on behalf of an individual" performing an action — exactly the agent on-behalf-of chain this activity builds — while its Rev 5 enhancements narrow to bindings this activity does not own: AU-10(1) and AU-10(2) bind and validate an information producer's identity to produced data, AU-10(3) maintains chain of custody as information moves between organizations, and AU-10(4) validates a reviewer's identity, none describing action attribution more precisely than the base. It is partial because the underlying audit-logging infrastructure that captures and retains these attribution records is owned elsewhere, while this activity owns only the binding of each agent action to its invoking principal.

##### High-Risk Action Human Approval Gate

- **Description:** Require a human-in-the-loop approval before an agent executes any action in a defined set of high-risk or irreversible operations, rather than permitting fully autonomous execution.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-3(2) (Dual Authorization) (partial) mapping and is distinct from Just in Time Access (Privileged Access Management): Just in Time Access governs identity elevation — whether a human may hold a privileged role for a bounded window — whereas this activity gates action-level execution for an agent identity that already holds its scoped, task-bound credential from Task-Scoped Credential Issuance, requiring a human approver before a defined set of high-risk or irreversible actions run. It is closer in kind to a change-approval workflow or step-up authentication than to JIT role activation, so it should not be read as redundant with the privileged-access elevation path. It is partial because it enforces dual authorization only for the enumerated high-risk agent actions, not as a blanket second-approver requirement across all access.

#### Server and Services Authentication

- **Description:** Server and Services Authentication establishes how servers and services prove their identity to one another when they communicate, so that a service accepts connections only from and initiates connections only to endpoints it can cryptographically authenticate rather than trusting any peer that can reach it on the network. It requires TLS with a valid server certificate at every service endpoint, defines which client certificates and trust anchors each service will accept, and enforces mutual TLS so both endpoints authenticate each other before exchanging data. Treat mutual authentication as the target state for service-to-service communication, so that identity — not network reachability — determines which services may talk to which.
- **NIST Control Mapping:** IA-9 (partial), SC-17 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 (Service Identification and Authentication) is cited at the base-control level — its Rev 5 enhancements were withdrawn into the base — and partial because this outcome owns the server-to-server authentication slice of service identification and authentication, where services mutually prove their identity before exchanging data, while the cloud-native workload slice is owned by Cloud Workload Identities and the service-account identity slice by Application and Service Account Identities, the three tracked jointly to satisfy the control; Mutual TLS is the fullest expression of that authentication, with TLS Authentication for Services providing the server-side half. SC-17 (Public Key Infrastructure Certificates) is cited because Client Application Certificate Trust configures each service to accept only approved trust anchors and client certificates; it is partial because the issuance, distribution, and lifecycle of those certificates are owned by the data pillar's key management, while this outcome owns only the trust-anchor selection that governs which client applications a service will authenticate. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because services authenticate to one another in every environment, including within isolated enclaves; Cyber-Physical System (OT/ICS) is excluded because OT and legacy device authentication is owned by OT/Legacy Device Identity Controls. The transmission confidentiality and integrity of the TLS channel itself is a network-pillar concern; this outcome owns the endpoint-authentication use of TLS, not the encryption of data in transit.

##### TLS Authentication for Services

- **Description:** Configure each service endpoint to present a valid server certificate and require TLS for all inbound connections, so that clients can cryptographically authenticate the service they are connecting to.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity provides the server-side half of the outcome's IA-9 (partial) authentication — a client can prove which service it reached — that Mutual TLS then extends into bidirectional authentication by adding client-side proof; the encryption of the resulting channel is a network-pillar concern rather than this outcome's.

##### Client Application Certificate Trust

- **Description:** Define and configure the set of trust anchors and client certificates each service will accept, so that only approved client applications can authenticate to it, and document the trust configuration in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-17 (partial) mapping — restricting each service to approved trust anchors — and establishes the client trust that Mutual TLS enforces; the issuance and lifecycle of the certificates themselves are owned by the data pillar's key management, so this activity owns only which client applications a service is configured to accept.

##### Mutual TLS

- **Description:** Enforce mutual TLS on service-to-service connections so that both endpoints present and validate certificates against the trust established by Client Application Certificate Trust, authenticating each other before exchanging data.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is the fullest expression of the outcome's IA-9 (partial) mapping: it builds on the server-side authentication of TLS Authentication for Services and the trust anchors defined by Client Application Certificate Trust to make both endpoints prove their identity, so that service-to-service trust rests on cryptographic identity rather than network reachability.

#### Secrets and Credentials Detection

- **Description:** Secrets and Credentials Detection finds the secrets and credentials that end up exposed despite the program's efforts to keep them out of code and configuration, across both the source surfaces developers control and the non-code surfaces where secrets leak incidentally. Scan repositories, source, and configuration for embedded secrets without requiring an agent on every system, and separately monitor chat, ticketing, logs, object storage, and container images for credentials that surface there. Treat detection as the safety net beneath prevention, so that a secret which slips past the developer workflow or the native-identity design is still found and driven to remediation rather than left standing.
- **NIST Control Mapping:** IA-5(7) (partial), SI-4 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-5(7) (No Embedded Unencrypted Static Authenticators) is cited because Agentless Scanning detects the embedded static authenticators the enhancement prohibits; it is partial because removal of those credentials is owned by Native/Local Credential Elimination (Cloud Workload Identities) and their protection by Secrets and Credentials Protection, the three tracked jointly to satisfy the enhancement, with this outcome supplying the detection Native/Local Credential Elimination's guidance names as the scanning it draws on. SI-4 (System Monitoring) is cited at the base-control level, rather than AU-13 (Monitoring for Information Disclosure), because Secrets Exposure Monitoring watches internal organizational systems — chat, ticketing, logs, object storage, and container images — for unauthorized secret exposure, not the external open-source and public information sites AU-13 addresses; no SI-4 enhancement describes secrets-exposure monitoring more specifically than the base, and it is partial because this outcome covers only the secrets-exposure slice of the program's broader system monitoring, which is otherwise satisfied across other domains. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because source, logs, and collaboration surfaces exist in every environment, including within isolated enclaves; Cyber-Physical System (OT/ICS) is excluded because OT and legacy device identity is owned by OT/Legacy Device Identity Controls. This outcome owns detection only — the vaulting, rotation, and removal that remediate a found secret are owned by Secrets and Credentials Protection and by Native/Local Credential Elimination.

##### Agentless Scanning

- **Description:** Deploy tool-driven, agentless scanning that inspects source code, repositories, and configuration for embedded secrets and credentials without requiring an installed agent on each system, flagging every exposure for remediation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and is the scanning mechanism Native/Local Credential Elimination (Cloud Workload Identities) names as the source it draws on to locate embedded credentials; its agentless, pipeline-integrated model lets it cover source and repositories broadly without an agent on every system. It is the code-and-repository counterpart to Secrets Exposure Monitoring, which covers the non-code surfaces this scan does not reach. It was carried as an `[A]` bracket tag in the outline; that tag is now dropped because this Cross-Cutting Discipline field records the Automate designation directly.

##### Secrets Exposure Monitoring (non-code surfaces)

- **Description:** Monitor the non-code surfaces where secrets leak incidentally — chat and collaboration tools, ticketing systems, logs, object storage, and container images — for exposed credentials, distinct from the source and repository surfaces Agentless Scanning covers.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and is deliberately scoped to the surfaces Agentless Scanning does not reach: a secret pasted into a chat channel, attached to a ticket, printed to a log, left in an object store, or baked into a container image is not embedded in application source, so it is caught here rather than by the code-and-repository scan. It is not tagged Automate because it operates as an ongoing detection sensor across those surfaces rather than as a pipeline-integrated engineering gate that replaces a specific manual review step.

#### Secrets and Credentials Protection

- **Description:** Secrets and Credentials Protection governs how the non-person-entity secrets that authentication still depends on are stored, delivered, rotated, and watched once native, credential-free identity is not an option. Bring those secrets under a central vault, rotate them automatically on a defined cadence, give developers a workflow that retrieves them from the vault rather than hardcoding them, and continuously monitor how they are consumed and rotated. Treat the vault as the single place an NPE secret lives, so that a credential which must exist at all is protected, short-lived, and accounted for rather than embedded, static, and forgotten.
- **NIST Control Mapping:** IA-5(6) (partial), IA-5(7) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-5(6) (Protection of Authenticators) is cited because NPE Credential Vault Integration stores non-person-entity authenticators in a protected vault, Automated Secret Rotation limits each authenticator's exposure window by refreshing it on a cadence, and Secrets Continuous Monitoring confirms that protection holds; it is partial because the vault and HSM infrastructure those activities depend on, and the monitoring of that infrastructure itself, are owned by the data pillar's key and secrets management. IA-5(7) (No Embedded Unencrypted Static Authenticators) is cited because vaulting and the developer workflow together keep secrets from being embedded unencrypted in source and configuration; it is partial because detection of embedded secrets is owned by Secrets and Credentials Detection and their removal by Native/Local Credential Elimination (Cloud Workload Identities), the outcomes tracked jointly to satisfy the enhancement, with this outcome providing the vaulted destination Native/Local Credential Elimination's guidance names for credentials that cannot be eliminated. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because vaulted NPE secrets exist wherever workloads authenticate without native identity, including within isolated enclaves; Cyber-Physical System (OT/ICS) is excluded because OT and legacy device identity is owned by OT/Legacy Device Identity Controls. This outcome owns the secrets-consumption and rotation layer; the vault-infrastructure itself is a data-pillar concern.

##### NPE Credential Vault Integration

- **Description:** Integrate non-person-entity credentials — service-account client secrets, API keys, connection strings, and machine certificates — into the secrets vault so that every NPE secret is stored in and retrieved from the vault rather than held in application configuration or source.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity contributes to the outcome's IA-5(6) and IA-5(7) (partial) mappings and is the vault integration that Client Secret Fallback (Application and Service Account Identities) names as the destination for the client secret it issues; it owns the wiring of NPE credentials into the vault, while the vault and HSM infrastructure itself is owned by the data pillar's key and secrets management rather than provisioned here. It is the plumbing that NPE consumers read through, distinct from Developer Workflow for Secrets, which governs how developers interact with that plumbing during development.

##### Automated Secret Rotation

- **Description:** Automatically rotate vaulted non-person-entity secrets on a defined cadence and on demand after suspected exposure, updating both the stored credential and its consumers without manual intervention, and document the rotation cadence in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity contributes to the outcome's IA-5(6) (partial) mapping by keeping each authenticator short-lived, and it delivers the rotation that Client Secret Fallback (Application and Service Account Identities) names alongside NPE Credential Vault Integration as what vaults and rotates the client secret it issues. It was carried as an `[A]` bracket tag in the outline; that tag is now dropped because this Cross-Cutting Discipline field records the Automate designation directly.

##### Developer Workflow for Secrets

- **Description:** Establish the developer workflow that keeps secrets out of code from the start — pre-commit scanning hooks, local secret retrieval from the vault instead of local files, and guardrails that remove any need to hardcode a secret — and document the workflow in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the human-workflow and tooling-integration layer that prevents a secret from being hardcoded in the first place, distinct from NPE Credential Vault Integration, which owns the vault plumbing itself, and from Agentless Scanning (Secrets and Credentials Detection), which is the safety net that catches whatever slips through this workflow. Its pre-commit hooks are a local guardrail for the developer rather than the authoritative pipeline scan Agentless Scanning provides, so the two reinforce each other rather than duplicate.

##### Secrets Continuous Monitoring

- **Description:** Continuously monitor how non-person entities consume and rotate vaulted secrets — verifying that rotation occurs on schedule, that secrets are retrieved from the vault as intended, and that access patterns are not anomalous — distinct from the data pillar's monitoring of the vault infrastructure itself.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity reinforces the outcome's IA-5(6) (partial) protection posture by confirming that Automated Secret Rotation actually runs on cadence and that vaulted secrets are consumed as intended, surfacing anomalous access for response. It is deliberately scoped to the secrets-consumption and rotation layer, complementing but distinct from the data pillar's vault-infrastructure monitoring — a cross-pillar outcome, not yet reached, that would monitor the health and integrity of the vault and HSM system itself rather than how non-person entities use it.

#### OT/Legacy Device Identity Controls

- **Description:** OT/Legacy Device Identity Controls establishes identity for the operational-technology and legacy devices that cannot run an identity agent, present a modern credential, or complete the human proofing and enterprise PKI processes the person- and workload-identity outcomes depend on. Remediate the vendor-default credentials these devices ship with, verify their identity through network-layer signals and their placement within the network pillar's IT/OT zone-and-conduit segmentation, and — where a device cannot authenticate on its own at all — front it with a gateway that holds and presents credentials on its behalf. For devices that can support lightweight certificates, manage a constrained certificate lifecycle suited to their limits, and tie credential rotation to scheduled maintenance windows so that securing a device never disrupts the operational process it runs.
- **NIST Control Mapping:** IA-3 (partial), IA-3(1) (partial), IA-5 (partial)
- **Deployment Type:** On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** IA-3 (Device Identification and Authentication) is the on-point control for this outcome: Network-Based Device Identity Verification identifies and authenticates OT and legacy devices through network-layer signals and their zone-and-conduit placement, and Gateway-Based Credential Proxying extends that identification to devices that cannot present any credential of their own; it is partial because the IT/OT segmentation these mechanisms rest on is owned by the network pillar, and enterprise device identification for modern, agent-capable endpoints is handled outside this OT/legacy slice. IA-3(1) (Cryptographic Bidirectional Authentication) is cited partial because cryptographic device authentication is achieved for these devices only indirectly — Gateway-Based Credential Proxying presents cryptographic credentials on a device's behalf and Constrained-Device Certificate Lifecycle Management issues the lightweight certificates capable devices can use — while the majority of OT and legacy devices substitute the non-cryptographic network signals of IA-3's base authentication instead. IA-5 (Authenticator Management) is partial because Default Credential Remediation delivers the base control's change-default-authenticators requirement for these devices and Credential Rotation via Maintenance Windows rotates those authenticators thereafter, while person-entity authenticator management is owned by Credential Management (person entities) and non-person secret management by Secrets and Credentials Protection. This outcome is the device-identity counterpart deliberately excluded from the human-facing identity outcomes: it is the named destination for the Cyber-Physical System (OT/ICS) exclusions in Identity Proofing and Enrollment, External PKI Trust and Sponsorship, and Credential Management (person entities), and the source of the network- and gateway-based mechanisms that OT/Legacy Authentication Compensating Controls (User Authentication Controls) leans on. Deployment Type spans On-Premises, Hybrid, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated — the environments where OT and legacy equipment actually runs, including isolated enclaves and gateway bridges that cross into cloud identity — but not Cloud, since the devices themselves are never cloud-hosted; this is the one Non-Person Entity Identity Protection outcome that includes Cyber-Physical System (OT/ICS) rather than excluding it to here.

##### Default Credential Remediation

- **Description:** Inventory the OT and legacy devices that ship with vendor-default or well-known credentials, replace each default credential with a unique managed one, and document the remediated devices and any that cannot be changed in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's IA-5 (partial) mapping and closes the most basic, highest-risk OT/legacy gap — the vendor-default credential a device ships with and often keeps for its entire service life. Devices whose defaults genuinely cannot be changed are fronted by Gateway-Based Credential Proxying rather than left with a known credential standing, and the unique credentials issued here are subsequently rotated by Credential Rotation via Maintenance Windows.

##### Network-Based Device Identity Verification

- **Description:** Verify the identity of OT and legacy devices that cannot present a modern credential through network-layer signals — MAC address, traffic and protocol fingerprinting, and switch-port binding — anchored to each device's assigned zone and conduit within the network pillar's IT/OT segmentation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-3 (partial) mapping and is the primary substitute for native device authentication when a device can neither run an agent nor present a credential: identity is inferred from network-layer signals and enforced by where the device sits in the network pillar's zone-and-conduit segmentation. It is the network-based mechanism that OT/Legacy Authentication Compensating Controls (User Authentication Controls) names as what its human-operator compensating controls lean on, and it complements Gateway-Based Credential Proxying, which covers devices that cannot be authenticated even by inference. It is not tagged Automate because it operates as an ongoing identity sensor across the OT network rather than as a pipeline-integrated gate that replaces a specific manual review step.

##### Gateway-Based Credential Proxying

- **Description:** Where a device cannot authenticate on its own at all, place a gateway or protocol-translation proxy in front of it that holds and presents a managed credential to the identity platform on the device's behalf, so the device is reachable only through the authenticated gateway.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-3(1) (partial) mapping and contributes to its IA-3 (partial) mapping: the gateway achieves the cryptographic, credentialed authentication the device itself cannot, presenting it to the identity platform and confining the device behind an authenticated chokepoint. It is the gateway-based mechanism named alongside network-based verification in OT/Legacy Authentication Compensating Controls, and it takes over for devices Default Credential Remediation cannot reach and Network-Based Device Identity Verification cannot authenticate even by inference.

##### Constrained-Device Certificate Lifecycle Management

- **Description:** For OT and legacy devices that can support lightweight certificates but not the full enterprise PKI lifecycle, manage a constrained certificate lifecycle — longer validity, simplified enrollment, and maintenance-window renewal adapted to their compute and operational limits — coordinating issuance with the data pillar's key management and documenting the adapted lifecycle in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity contributes to the outcome's IA-3(1) (partial) mapping for the middle tier of devices — those able to hold a lightweight certificate but unable to complete the enterprise PKI process Certificate-Based Credentials (Application and Service Account Identities) assumes. The certificate issuance and revocation infrastructure it draws on is owned by the data pillar's key management, adapted here to the operational limits of constrained hardware; it sits between the credential-less devices served by Network-Based Device Identity Verification and the no-credential-capability devices served by Gateway-Based Credential Proxying.

##### Credential Rotation via Maintenance Windows

- **Description:** Because many OT devices cannot have credentials rotated live without disrupting an operational process, schedule rotation of their remediated credentials, gateway credentials, and constrained certificates to align with planned maintenance windows rather than a continuous cadence, and document the rotation schedule in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the remainder of the outcome's IA-5 (partial) mapping and is the OT counterpart to Automated Secret Rotation (Secrets and Credentials Protection): where that activity rotates vaulted NPE secrets continuously, rotation here is deliberately window-bound and not tagged Automate because live rotation would disrupt the operational process the device runs. It coordinates with the Privileged Access Management capability's OT/Legacy Scheduled Maintenance-Window Access so that device-credential rotation and human maintenance access ride the same planned windows.

### Privileged Access Management

Privileged Access Management governs the smaller set of identities and sessions that can change a system's security posture, building on the standing identity and authentication foundation the Identity Platform and Management, User Identity Protection, and Non-Person Entity Identity Protection capabilities already establish. It spans how privileged roles are defined and grouped, how elevation is granted just-in-time rather than as standing access, how OT and legacy systems that cannot support live elevation instead bind privileged access to scheduled maintenance windows, how break-glass emergency access is provisioned and tightly monitored for the rare case normal elevation paths cannot reach, and how third-party vendor support access is approved, scoped, and audited. Where the prior identity capabilities answer who an identity is and how it authenticates, this one answers when and for how long that identity may hold elevated capability.

#### Privileged Access Control

- **Description:** Privileged Access Control establishes the role and group model that governs elevated, security-consequential access, defining the platform-provided privileged roles the identity platform ships, the custom privileged roles built for the gaps those do not cover, and the group-based access control baseline that ties those roles to the resources they administer. It is the authoritative, single definition of the privileged half of the program's access model — the mirror of Non-Privileged Access Control — built once here so that Just in Time Access activates these roles on demand rather than redefining them. Scope every privileged role to least privilege so that elevated capability is granted by a deliberate, narrowly defined role rather than by broad administrative grants.
- **NIST Control Mapping:** AC-3(7) (partial), AC-6(5) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-3(7) (Role-Based Access Control) is cited rather than the bare AC-3 base because this outcome implements exactly a role-based access control policy for elevated access — platform-defined and custom privileged roles and the group-based baseline that binds them to resources; it is partial because this outcome owns only the privileged half of that policy, while the non-privileged roles are owned by the sibling Non-Privileged Access Control outcome (User Identity Protection), and the two are tracked jointly to satisfy the control. AC-6(5) (Privileged Accounts) is cited as full because defining the privileged role set and constraining, through the GBAC baseline, which roles may hold elevated capability is precisely restricting privileged accounts to organization-defined roles; the distinct question of reducing standing privilege by granting those roles only on demand is a separate control (AC-2(6)) owned by Just in Time Access, not part of AC-6(5). Cyber-Physical System (OT/ICS) is excluded because the privileged role model is enterprise identity-platform infrastructure that OT and legacy devices do not participate in — their privileged maintenance access is handled by OT/Legacy Scheduled Maintenance-Window Access; Air-Gapped/Isolated is included because privileged roles, groups, and the GBAC baseline all apply within an isolated enclave.

##### Platform-Defined Privileged Roles

- **Description:** Catalog and adopt the out-of-the-box privileged roles the identity platform ships, mapping each to the program's administrative needs and disabling those that grant broader elevation than any role legitimately requires.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Adopting the platform's built-in privileged roles first keeps the model close to the vendor's supported baseline, mirroring how Platform-Defined Non-Privileged Roles (User Identity Protection) treats non-privileged access; Custom Privileged Roles extends it only where a genuine administrative need has no platform-provided equivalent.

##### Custom Privileged Roles

- **Description:** Design and build program-defined privileged roles for the administrative needs the platform's built-in privileged roles do not cover, scoping each to the minimum elevated permissions its function requires.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Custom privileged roles are built only where Platform-Defined Privileged Roles leaves a genuine gap; each is held to least privilege so it does not become a broad standing administrator role that undermines the AC-6(5) restriction the outcome rests on.

##### Privileged Group Access Control (GBAC) Baseline

- **Description:** Define the group-based access control baseline that ties the platform-defined and custom privileged roles to the resources they administer, establishing the standard privileged groups, their role assignments, and the resources each group reaches.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This baseline binds privileged roles to resources through groups and carries the group-membership half of the outcome's AC-3(7) (partial) mapping; together with the platform-defined and custom role definitions it constrains which roles may hold elevated capability, which is the core of the outcome's AC-6(5) (full) restriction of privileged accounts to organization-defined roles. The privileged groups defined here are the same units Just in Time Access activates on demand and that Entitlement Management (Identities and Entitlements Lifecycle) assembles into assignable access packages, rather than a separate scheme.

#### Just in Time Access

- **Description:** Just in Time Access stands up the privileged access management (PAM) tooling and the time-bound eligibility, activation, and expiration workflow that let an eligible identity elevate a privileged role on demand for a bounded window rather than holding it as standing access. It makes the privileged roles defined by Privileged Access Control something an identity activates when needed and that expires automatically afterward, so that elevated capability exists only for as long as a justified task requires it. Configure eligibility, activation, and expiration so that the default state of every privileged role is inactive and every elevation is an auditable, expiring grant.
- **NIST Control Mapping:** AC-2(6) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-2(6) (Dynamic Privilege Management) is cited because time-bound activation and automatic expiration of privileged roles are exactly the runtime, dynamic privilege changes the control describes, in contrast to static standing privileges; it is partial because OT/Legacy Scheduled Maintenance-Window Access is the counterpart that satisfies the same intent for OT and legacy systems that cannot support live, automated elevation, and Permissions Management (Identities and Entitlements Lifecycle) also carries a partial share for its continuous, automated right-sizing of effective permissions — the three are tracked jointly. This outcome activates the privileged roles defined by the sibling Privileged Access Control outcome rather than defining new ones, and it is the owner of the time-bound elevation of privileged entitlements that Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) names as handled separately from its standing-access request path. Cyber-Physical System (OT/ICS) is excluded because live JIT elevation is handled for OT by its own scheduled-maintenance-window outcome; Air-Gapped/Isolated is included because an isolated enclave can run PAM/JIT tooling locally against its own privileged role model.

##### Privileged Access Management Tool Deployment

- **Description:** Deploy the privileged access management (PAM) or privileged identity management capability — whether a dedicated PAM platform or the identity platform's built-in privileged identity management feature — that enforces time-bound eligibility, activation, and expiration of privileged roles.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity stands up the mechanism the rest of the outcome configures; whether it is a standalone PAM platform or a capability of the existing identity platform determines whether the recurring cost is a distinct license or is absorbed into the identity platform subscription. It operates on the privileged role model defined by Privileged Access Control, which must exist before eligibility and activation can be configured against it.

##### Time-Bound Role Eligibility Configuration

- **Description:** Configure, in the PAM tool, which identities are eligible to activate which privileged roles and the maximum activation duration each role permits, and document the eligibility and duration policy in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Eligibility is the static precondition that makes an identity able to activate a role but does not grant it; the maximum activation duration set here is the ceiling that Automatic Expiration enforces. The eligible-to-activate relationship established here is the privileged counterpart to standing role assignment, deliberately separated so that no privileged role is held continuously.

##### Activation Workflows

- **Description:** Configure the on-demand activation workflow — requiring justification, any required approval, and step-up authentication at activation time — through which an eligible identity elevates a privileged role for a bounded window.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the activation path Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) points to as the owner of time-bound elevation of privileged entitlements, distinct from that outcome's standing, longer-lived entitlement-change request path; together with Automatic Expiration it carries the runtime privilege-change core of the outcome's AC-2(6) (partial) mapping. The step-up authentication enforced at activation reuses the phishing-resistant authenticator policy defined by User Authentication Controls rather than defining its own.

##### Automatic Expiration

- **Description:** Configure the PAM tool to automatically deactivate an elevated privileged role at the end of its activation window without manual revocation, returning the identity to its non-elevated default state.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Automatic, tool-enforced expiration is what makes elevation genuinely time-bound rather than dependent on a user or administrator remembering to relinquish it, and it is tagged Automate because it replaces that manual deactivation step; with Activation Workflows it carries the runtime privilege-change core of the outcome's AC-2(6) (partial) mapping. It enforces the maximum activation duration set by Time-Bound Role Eligibility Configuration.

#### OT/Legacy Scheduled Maintenance-Window Access

- **Description:** OT/Legacy Scheduled Maintenance-Window Access is the compensating-control counterpart to Just in Time Access for the OT and legacy systems that cannot support live, automated privilege elevation — they have no PAM integration to activate a role on demand and no way to modify a live account without disrupting the operational process the system runs. Instead of on-demand elevation, bind privileged and maintenance access to pre-scheduled, coordinated maintenance windows: request and approve who may work in each window, enable the maintenance account only for the window's duration and disable it automatically at close, monitor and record the session, provide an approved path for legitimate overruns, and review after the fact what was done against what was authorized. Schedule these windows in coordination with the device-credential rotation that OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection) already ties to maintenance windows, so human maintenance access and device-credential rotation ride the same planned outages rather than imposing two separate disruptions.
- **NIST Control Mapping:** AC-2(6) (partial), MA-5 (partial)
- **Deployment Type:** On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Compute, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-2(6) (Dynamic Privilege Management) is cited jointly with Just in Time Access and Permissions Management (Identities and Entitlements Lifecycle), tracked together as a three-way partial: this outcome satisfies the same control intent — privilege exists only for a bounded, purposeful window rather than standing — for the OT and legacy systems that cannot support the live, automated elevation Just in Time Access provides, realizing the dynamic privilege change through scheduled, window-bound account enable/disable rather than on-demand PAM activation; all three are partial because none covers the control's full population of systems and privilege types on its own. MA-5 (Maintenance Personnel) is cited partial for the maintenance-authorization dimension this pattern adds beyond dynamic privilege management: Window-Bound Access Request and Approval establishes who is authorized to perform maintenance in a given window, and Post-Maintenance Access Review and Audit verifies that only authorized personnel acted and only within scope, while the broader maintenance-personnel program — escorting uncleared personnel, controlling maintenance tools — is not owned here, hence partial. This outcome coordinates with, but is distinct from, OT/Legacy Device Identity Controls' Credential Rotation via Maintenance Windows (Non-Person Entity Identity Protection): that activity rotates the devices' own credentials on planned windows, whereas this outcome governs the human privileged access that rides those same windows, and the two are deliberately scheduled together so a single planned outage serves both. Cloud is excluded because cloud-hosted systems support the live JIT elevation Just in Time Access owns; Deployment Type spans On-Premises, Hybrid, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated — the environments where OT and legacy equipment that cannot support live elevation actually runs, including isolated enclaves whose maintenance access is equally window-bound.

##### Maintenance Window Scheduling and Change Coordination

- **Description:** Establish the recurring schedule of maintenance windows for OT and legacy systems, coordinate each window with the change-management process and with the device-credential rotation that rides the same windows, and document the window schedule in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the scheduling foundation the rest of the outcome depends on — request/approval, account enablement, and session monitoring all attach to a defined window. It is deliberately coordinated with OT/Legacy Device Identity Controls' Credential Rotation via Maintenance Windows so that human maintenance access and device-credential rotation are planned into the same outage rather than disrupting the operational process twice.

##### Window-Bound Access Request and Approval

- **Description:** Require each person needing maintenance access to request it against a specific scheduled window, and route that request through documented approval that authorizes who may perform maintenance in that window and on which systems.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the authorization half of the outcome's MA-5 (partial) mapping — it is where who may perform maintenance in a given window is established — and is the window-bound analogue to the request-and-approval step that Activation Workflows (Just in Time Access) uses for live elevation.

##### Time-Bound Account Enablement and Automatic Disablement

- **Description:** Enable the maintenance account only at the start of its approved window and disable it automatically at the window's close, so no maintenance account remains active — and therefore usable — outside a scheduled, approved window.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the core of the outcome's AC-2(6) (partial) mapping and is the OT/legacy counterpart to Automatic Expiration (Just in Time Access): where that activity deactivates a live PAM role at the end of an on-demand window, this one enables and then automatically disables a maintenance account around a pre-scheduled window, achieving the same time-bound privilege for systems that cannot support live elevation. It is tagged Automate because the disablement is scripted or scheduled enforcement that replaces an administrator remembering to disable the account at window end.

##### Maintenance Session Monitoring and Recording

- **Description:** Monitor and record the privileged actions taken during each maintenance session — session logging or recording of commands and changes — so the activity performed within a window is observable and reviewable after the fact.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Because OT and legacy systems cannot enforce fine-grained authorization on the account during a window, session monitoring and recording is the compensating assurance that what was done stayed within the approved scope, and the session records it produces are the evidence Post-Maintenance Access Review and Audit reviews. The recording and logging here draw on the audit and remote-access logging controls (AU-3, AC-17) owned elsewhere rather than defining their own, and it is not tagged Automate because it is an ongoing observability capability over the session rather than a pipeline gate that replaces a manual review step.

##### Window Extension and Escalation Process

- **Description:** Define the re-approval path for maintenance that legitimately runs past its scheduled window — requiring an explicit extension approval or escalation rather than letting the window's access silently continue — and document the process in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity ensures the automatic disablement enforced by Time-Bound Account Enablement and Automatic Disablement is not quietly defeated by an overrun: an extension is a fresh, approved decision to hold the window open, not a default continuation. It is the window-bound counterpart to re-requesting a fresh activation under Just in Time Access when a live elevation expires mid-task.

##### Post-Maintenance Access Review and Audit

- **Description:** After each window closes, review the recorded session activity against what was requested and approved, confirm the maintenance account was disabled on schedule, and document any deviation for follow-up.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity closes the loop on the compensating pattern and contributes to both the outcome's MA-5 (partial) mapping — verifying that only authorized personnel acted and only within scope — and its AC-2(6) (partial) assurance that the account did not persist beyond its window. It consumes the session records produced by Maintenance Session Monitoring and Recording and feeds any discrepancy back into the window scheduling and approval process.

#### Emergency Access

- **Description:** Emergency Access provisions the small, tightly controlled set of break-glass accounts that deliver privileged access when the normal elevation path — Just in Time Access's PAM tooling, or the identity platform itself — is unavailable or cannot be reached, as in an identity-platform outage, a network partition, or disaster recovery. It governs how these accounts are created and their credentials sealed, how they are strongly authenticated, how their activated sessions are scope- and time-restricted rather than granted unlimited administrative reach, how every use is alerted on in real time, and how the path is periodically tested so it still works when actually needed. Keep the account population minimal and every activation an immediately reviewable, exceptional event rather than a routine elevation path.
- **NIST Control Mapping:** AC-2(2) (full), AC-2(12) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Compute
- **Security Impact:** High
- **Supplemental Guidance:** AC-2(2) (Automated Temporary and Emergency Account Management) is mapped full because this outcome is the framework's dedicated home for emergency (break-glass) account management — minimal provisioning, strong authentication, scope- and time-restricted activation with automatic deactivation, and periodic testing; the time-bound temporary-account patterns elsewhere (Just in Time Access role activation, OT/Legacy Scheduled Maintenance-Window Access window-bound accounts) realize their time-boundedness through AC-2(6) Dynamic Privilege Management rather than AC-2(2), so this enhancement is cleanly owned here and not double-claimed, notwithstanding the genuine conceptual overlap with those temporary-account patterns. AC-2(12) (Account Monitoring for Atypical Usage) is mapped partial: Emergency Account Monitoring and Alerting monitors the emergency-account population for use — which for a break-glass account is inherently atypical and immediately noteworthy — while organization-wide account-usage monitoring across all account classes is owned by the Operate pillar's detection capabilities, hence partial. The phishing-resistant multi-factor authentication these accounts require reuses the IA-2(1)/IA-2(2) authenticator-strength policy owned by User Authentication Controls (User Identity Protection) rather than re-mapping those controls here, mirroring how Just in Time Access's step-up authentication reuses the same policy. Cyber-Physical System (OT/ICS) is excluded because break-glass privileged accounts are enterprise identity infrastructure that OT and legacy devices do not participate in — their emergency maintenance access rides the window-bound path of OT/Legacy Scheduled Maintenance-Window Access; Air-Gapped/Isolated is included and is especially load-bearing, since an isolated enclave that cannot reach an external identity provider depends on a locally provisioned break-glass path, and Compute appears in Affected Components because those emergency accounts are often provisioned as local host accounts precisely because the centralized identity platform may be the component that is unavailable.

##### Emergency Access Account Creation

- **Description:** Provision the minimal set of break-glass emergency accounts, seal their credentials in an access-controlled vault under split custody, and document each account's purpose, custodians, and provisioning in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The account population is deliberately kept as small as the program can operate with, since every break-glass account is a standing high-consequence credential; the credentials are sealed in the secrets vault rather than held by any individual, drawing on the secret-management controls owned elsewhere rather than defining their own. These accounts are frequently provisioned as local host accounts on critical compute, not only in the identity platform, precisely because the centralized platform may be the component that is unavailable when they are needed.

##### Emergency Account Authentication Protections

- **Description:** Enforce phishing-resistant multi-factor authentication on every emergency account using the same authenticator-strength policy required of standing privileged accounts, selecting an authenticator that does not depend on the centralized identity platform being reachable.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity reuses the phishing-resistant authenticator and multi-factor policy that carries User Authentication Controls' IA-2(1)/IA-2(2) full mappings rather than defining or re-mapping its own, consistent with how Activation Workflows (Just in Time Access) reuses that same policy for step-up authentication. Because the break-glass path exists for the case where the identity platform itself is unavailable, the chosen authenticator must be able to verify without depending on that platform — for example an offline-capable hardware token — so that a platform outage does not also disable the emergency account's second factor.

##### Adaptive Access Restrictions

- **Description:** Constrain each activated emergency account with restricted permission scope, a time-boxed session, and tighter real-time session controls, and automatically deactivate the session at its time-box so that break-glass access grants only the elevated capability the emergency requires rather than unlimited administrative reach.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the automatic-deactivation core of the outcome's AC-2(2) (full) mapping — the activated emergency session is time-boxed and returned to its sealed state rather than remaining live — and enforces that "emergency" does not mean "unrestricted," a break-glass account being scoped and time-limited even once activated. The scope and session constraints applied here are the emergency-path counterpart to the bounded, expiring elevation that Just in Time Access enforces for the normal path.

##### Emergency Account Monitoring and Alerting

- **Description:** Generate a real-time, high-priority alert on any authentication or activation of an emergency account and route it to security operations, so that every break-glass use is surfaced immediately as an exceptional, reviewable event.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-2(12) (partial) mapping — because any use of a break-glass account is by design rare and atypical, its mere use is the atypical-usage signal the control calls for — while organization-wide account-usage monitoring across all account classes is owned by the Operate pillar's detection capabilities. It draws on the SIEM and audit-logging controls (AU-6) owned elsewhere rather than defining its own, and is not tagged Automate because it is an ongoing observability-and-alerting capability rather than a pipeline gate that replaces a discrete manual review step.

##### Emergency Account Testing and Maintenance Procedures

- **Description:** Periodically exercise each emergency account and its documented break-glass procedure to confirm the credentials still function and the path is executable, rotate the credentials after every real or test use, and document the test cadence and results in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity guards against the classic break-glass failure mode — the emergency door welded shut because nobody tested it, where credentials have silently expired or the procedure has rotted by the time it is actually needed — while deliberately keeping the testing exceptional so it does not normalize routine use of the break-glass path. Rotating the credentials after every real or test use keeps the emergency accounts that AC-2(2) governs both fresh and trustworthy, and reseals them into the vault under the secret-management controls that Emergency Access Account Creation relies on.

#### Access Process for Third-Party Support

- **Description:** Access Process for Third-Party Support governs how an external vendor's or third-party provider's support personnel are granted temporary, scoped access to troubleshoot or maintain a specific system or product they support — a network appliance vendor's TAC engineer connecting during an active support case, for example. It approves each engagement per support case, routes it through a workflow that fixes who authorizes it and the scope and duration it grants, and monitors and audit-logs the vendor's session while access is active. Grant this access as a routine, planned, case-bound and time-bound engagement rather than as standing external access, distinct from the internal on-demand elevation of Just in Time Access and the break-glass path of Emergency Access.
- **NIST Control Mapping:** PS-7 (partial), AC-17(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** PS-7 (External Personnel Security) is cited partial because this outcome owns only the access-granting, approval-routing, and monitoring slice of external-provider personnel security — establishing and enforcing the access requirements a vendor's support personnel must meet per engagement and monitoring their compliance while access is active — while the broader external-personnel security program (background-investigation and contractual personnel-security terms, transfer/termination notification obligations) is owned by the PSO under JSIG and the Manage pillar's governance content rather than any Protect-pillar outcome. AC-17(1) (Remote Access — Monitoring and Control) is cited partial because vendor support is characteristically remote and Vendor Support Access Monitoring and Audit Logging employs automated mechanisms to monitor and control that remote session, while the general remote-access policy, enforcement, and logging fabric is owned by the Network domain's remote-access controls and tracked jointly. This outcome is distinct from External PKI Trust and Sponsorship (Identity Platform and Management): that outcome admits a standing, sponsored external identity that persists for the life of a partner relationship, whereas third-party vendor support is a short-lived, case-bound engagement stood up for a specific support case and torn down when it closes — a vendor engagement may still ride the same underlying external-identity binding that capability establishes rather than defining a parallel one, but its approval and lifecycle are per-case, not standing. It is likewise distinct from Just in Time Access, which elevates an internal identity's own privileged role, and from Emergency Access, which provisions break-glass accounts for outage scenarios. Cyber-Physical System (OT/ICS) is excluded because vendor maintenance of OT and legacy equipment rides the escorted, window-bound path of OT/Legacy Scheduled Maintenance-Window Access, and Air-Gapped/Isolated is excluded because an isolated enclave has no routine external connectivity for a remote vendor session to operate over.

##### Vendor Support Access Approval

- **Description:** Require each vendor support engagement to be requested against a specific, open support case and route it to an authorized sponsor or approver who determines the vendor engineer's eligibility, the systems in scope, and the time bound of the access, and document the vendor-support access policy in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the per-engagement half of the outcome's PS-7 (partial) mapping — it is where the access requirements an external provider's support personnel must meet are applied to a specific case and an authorized local sponsor accepts accountability for the engagement. It is the case-bound counterpart to External User Sponsorship and Local Identity Binding (External PKI Trust and Sponsorship): where that activity vouches for a standing sponsored external identity, this one authorizes a single, time-bound support engagement rather than an enduring relationship.

##### Vendor Support Approval Workflows

- **Description:** Configure the approval-routing workflow that carries a vendor support request through the required reviewers and any escalation path, and that fixes the access scope and duration each level of approval is permitted to grant.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Where Vendor Support Access Approval is the authorization decision, this activity is the routing mechanism that carries the request to the parties who make it and bounds what their approval may grant, the vendor-support analogue to the request-and-approval routing that Window-Bound Access Request and Approval (OT/Legacy Scheduled Maintenance-Window Access) provides for maintenance windows. It also contributes to the outcome's PS-7 (partial) mapping by enforcing that no vendor access is granted outside the documented approval path.

##### Vendor Support Access Monitoring and Audit Logging

- **Description:** Monitor and record the vendor's session activity for the duration of the engagement and retain an audit trail of the access that was granted and the actions taken under it, so external support activity inside the environment is observable while active and reviewable afterward.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-17(1) (partial) mapping — employing automated mechanisms to monitor and control the vendor's remote session — and the monitor-provider-compliance dimension of its PS-7 (partial) mapping, closing the loop on external support access the way Maintenance Session Monitoring and Recording and Emergency Account Monitoring and Alerting do for their respective access types. It draws on the remote-access and audit-logging controls (AC-17, AU-3, AU-6) owned by the Network and Operate content rather than defining its own, and is not tagged Automate because it is an ongoing observability capability over the session rather than a pipeline gate that replaces a discrete manual review step.

### Account Management Planning

Account Management Planning consolidates the account-management determinations produced across all four of the domain's other capabilities — Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management — into a single governing document rather than leaving each capability's criteria, thresholds, and procedures scattered across separate outcomes. It exists because proofing levels, authenticator policy, session lifetimes, service-account provisioning, OT credential-rotation schedules, just-in-time elevation eligibility, and emergency-access procedures are all account-management decisions in substance, even though they are made by different capabilities; the Account Management Plan (AMP) is where they become one referenceable, AO-facing artifact. Where the preceding four capabilities each answer a different question about identity — platform, user, non-person entity, or privileged access — this capability answers where all of their governing decisions ultimately live. It spans both authoring that document and verifying the platform still matches it: the Account Management Plan (AMP) outcome produces and maintains the governing document itself, while AMP Compliance Verification periodically checks that identity-platform and PAM tool configuration have not drifted from what it documents.

#### Account Management Plan (AMP)

- **Description:** The Account Management Plan (AMP) is the governing plan-type deliverable for the Identity domain, consolidating the determinations, criteria, and procedures produced across all four of its capabilities — Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management — into a single authoritative document. It is the concrete artifact that operationalizes the program's account-management policy and procedures, giving proofing, credentialing, authentication, lifecycle, elevation, and access-review activities one referenceable source rather than leaving their governing decisions scattered across separate capabilities.
- **NIST Control Mapping:** AC-1 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** Moderate
- **Supplemental Guidance:** The AMP is the single document into which determinations from across the domain consolidate rather than a plan authored in isolation: Identity Assurance Level Determination and Re-Proofing Triggers (Identity Proofing and Enrollment) and Access Review Scope and Objectives (Access Reviews) record their criteria there from Identity Platform and Management; Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) (User Authentication Controls) and Session and Token Lifetime Policy (Continuous Authentication) do so from User Identity Protection; Service Account Creation (Application and Service Account Identities) and Credential Rotation via Maintenance Windows (OT/Legacy Device Identity Controls) do so from Non-Person Entity Identity Protection; and Time-Bound Role Eligibility Configuration (Just in Time Access) and Emergency Access Account Creation (Emergency Access) do so from Privileged Access Management. AC-1 is mapped partial because this outcome operationalizes the account-management slice of the access-control policy-and-procedures requirement; the broader AC-family policy is satisfied across other domains and the program's governance outcomes. AC-1 has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.

##### AMP Development and Authoring

- **Description:** Author the Account Management Plan, consolidating the assurance-level criteria, authenticator policy, service-account and OT credential-rotation procedures, and privileged-elevation eligibility produced across the domain's four capabilities into a single governing document.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is where the determinations produced across all four Identity capabilities are captured — including Identity Assurance Level Determination and Re-Proofing Triggers (Identity Proofing and Enrollment), Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) (User Authentication Controls), Service Account Creation (Application and Service Account Identities), and Time-Bound Role Eligibility Configuration (Just in Time Access) among others; it is authored once those determinations exist and depends on them rather than defining them from scratch. Its One-Time issuance is thereafter kept current by AMP Periodic Review and Revision.

##### AMP Review and Approval

- **Description:** Route the drafted AMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)

##### AMP Periodic Review and Revision

- **Description:** Review the AMP on a defined cadence and revise it to reflect changes in the identity platform, account-management procedures, or governing requirements.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity supersedes the One-Time issuance produced by AMP Development and Authoring, keeping the plan current as the determinations it consolidates across the domain's four capabilities change over time.

#### AMP Compliance Verification

- **Description:** AMP Compliance Verification periodically audits identity-platform configuration, PAM tool settings, and account-management procedures across all four of the domain's capabilities against what the AMP documents, surfacing drift between the written policy and what is actually implemented. Where AMP Development and Authoring and AMP Periodic Review and Revision keep the plan document itself current, this outcome keeps the platform honest against that document rather than assuming written policy and live configuration stay in sync on their own.
- **NIST Control Mapping:** CA-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** Moderate
- **Supplemental Guidance:** CA-7 (Continuous Monitoring) is mapped partial because this outcome owns only the identity/account-management slice of the program's continuous monitoring obligation — verifying that authenticator policy, service-account provisioning, privileged-elevation eligibility, and the other AMP-documented determinations hold true in the live identity platform and PAM tool — while organization-wide continuous monitoring across all control families is owned by the Operate pillar's detection and ConMon capabilities. This outcome consumes the event-level telemetry those Operate capabilities produce (e.g., Comprehensive Audit Logging) as an input for periodic reconciliation rather than generating its own logging pipeline.

##### AMP-to-Configuration Reconciliation

- **Description:** Compare live identity-platform, PAM tool, and account-management configuration against the determinations the AMP documents — assurance-level criteria, authenticator policy, role eligibility and duration, credential-rotation cadence, and similar — and produce a variance report identifying where implementation has drifted from the written plan.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because this replaces a manual, document-by-document comparison with a tool-driven reconciliation between the AMP's documented determinations and the identity platform's and PAM tool's actual configuration state, run on a repeatable cadence rather than only when someone thinks to check.

##### AMP Compliance Finding Remediation and Escalation

- **Description:** Track each variance AMP-to-Configuration Reconciliation identifies through to remediation, and escalate findings that remain unresolved past a defined threshold to the accountable authority for risk acceptance or corrective action.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the closing half of the reconciliation loop AMP-to-Configuration Reconciliation opens: a variance that is identified but never tracked to resolution is no more useful than not checking at all, so this activity owns the finding's lifecycle from detection through remediation or documented risk acceptance.

## Endpoint

Endpoint secures the physical, virtual, and cloud-hosted compute surfaces where identity assertions are exercised and where intrusions most often begin. The domain treats every managed device, image, and platform service as an asset that must be discovered, hardened, monitored, and eventually retired under control. Its scope moves through the asset lifecycle: inventory and discovery, secure provisioning and change control, baseline configuration standards, ongoing policy orchestration, endpoint protection, detection, and response, and the configuration management planning that consolidates how those provisioning, baseline, and drift-monitoring decisions get documented. Baseline work establishes secure compute, storage, platform-service, and OT and legacy device configurations, and the monitoring capabilities detect drift away from those baselines and drive remediation. Endpoint protection and endpoint detection and response provide the active defenses on the device itself, including behavioral anti-malware, host firewalls, EDR and XDR, and device isolation. Vulnerability and patch management, together with compensating controls for unpatchable and legacy assets, close the gap where a device cannot be brought fully to standard.

### Asset Management

Asset Management establishes the authoritative inventory of every endpoint asset the program operates — compute, storage, platform services, and OT and legacy devices — before any baseline, monitoring, or protective control can be applied to it. It spans active and passive discovery, the latter serving the OT and legacy equipment that cannot run an agent or safely tolerate active scanning, the resource tagging and ownership strategy that assigns every discovered asset an accountable owner, and the visibility the security organization needs into that inventory to do its job. Every downstream Endpoint capability — baseline configuration, policy orchestration, protection, detection, and response — depends on the complete, current inventory this capability produces.

#### Asset Inventory and Discovery

- **Description:** Asset Inventory and Discovery establishes the authoritative, general-purpose inventory of every non-OT endpoint asset the program operates — compute, storage, and platform services — pairing an actively maintained inventory record with active discovery mechanisms that surface devices the record does not yet account for. It is the single, current source of truth on which every downstream Endpoint capability — baseline configuration, policy orchestration, protection, detection, and response — depends, and it owns the general-purpose asset classes that active scanning and agents can reach directly. Maintain the record continuously and run active discovery on an ongoing basis so that unmanaged or unauthorized devices surface for reconciliation rather than persisting as blind spots.
- **NIST Control Mapping:** CM-8 (partial), CM-8(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-8 (System Component Inventory) is cited at the base rather than an enhancement for the inventory-record obligation itself, because no CM-8 enhancement describes maintaining an authoritative, current component inventory more precisely than the base control's general intent; it is partial because this outcome inventories only the general-purpose asset classes active discovery and agents can reach, while the OT and legacy assets those mechanisms cannot safely reach are inventoried by the sibling OT/Legacy Passive Protocol-Aware Discovery — the two split CM-8 by asset class and are tracked jointly to satisfy it. CM-8(3) (Automated Unauthorized Component Detection) is cited for the active, automated discovery of unmanaged or unauthorized components, and is likewise partial because active scanning cannot reach OT network segments, where the same detection function is carried passively by OT/Legacy Passive Protocol-Aware Discovery — the two are tracked jointly on CM-8(3) as well. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because OT and legacy discovery is owned entirely by that sibling outcome; Air-Gapped/Isolated is included because active discovery and the inventory record operate within an isolated enclave against its own assets.

##### Endpoint Inventory

- **Description:** Stand up and continuously maintain the authoritative inventory record of the program's compute, storage, and platform-service assets, capturing each asset's identifying attributes and keeping the record current as assets are provisioned, changed, and retired.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This record is the authoritative inventory that carries the outcome's CM-8 (partial) obligation and that every downstream Endpoint capability reads from; Endpoint Discovery feeds it newly found assets and Passive Discovery-to-Inventory Reconciliation (OT/Legacy Passive Protocol-Aware Discovery) reconciles OT and legacy assets into this same record rather than a separate one. It is not tagged Automate because it is the inventory record itself rather than a discovery or enforcement mechanism — the automation that keeps it current lives in Endpoint Discovery and the passive-discovery activities that feed it.

##### Endpoint Discovery

- **Description:** Deploy active discovery mechanisms — network scanning and agent-based reporting — that continuously probe the environment for compute, storage, and platform-service assets absent from the inventory and flag unmanaged or unauthorized devices for reconciliation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-8(3) (partial) mapping and is tagged Automate because tool-driven scanning and agent reporting replace the manual effort of finding assets by hand; the unmanaged and unauthorized devices it surfaces flow into Endpoint Inventory. Its reliance on active probing is precisely why OT and legacy assets, which cannot safely tolerate it, are covered instead by OT/Legacy Passive Protocol-Aware Discovery.

##### Endpoint Asset Inventory Dashboard

- **Description:** Build the dashboard that surfaces inventory coverage, drift between discovered and recorded assets, and the current set of unmanaged or unauthorized devices, giving the security organization an at-a-glance view of inventory completeness.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Visualize because it is a dashboard that surfaces inventory posture in a consumable form; it draws on the assets recorded by Endpoint Inventory, the unmanaged devices flagged by Endpoint Discovery, and the OT coverage proven by Discovery Coverage Validation Across OT Segments/Conduits rather than computing any of that itself. It is Level 2 because the underlying inventory and discovery obligations are mandatory while the consolidated visualization strengthens rather than establishes ATO posture.

#### OT/Legacy Passive Protocol-Aware Discovery

- **Description:** OT/Legacy Passive Protocol-Aware Discovery is the compensating-control counterpart to Asset Inventory and Discovery for the OT and legacy assets that cannot run an agent or safely tolerate active scanning, whose probes can disrupt or crash fragile industrial control systems. Discover these assets passively by deploying network taps and sensors that listen to industrial protocol traffic — Modbus, DNP3, EtherNet/IP, and the like — and fingerprint each device from its communication patterns rather than probing it, then reconcile that discovery data into the same inventory Asset Inventory and Discovery maintains. Validate that passive coverage spans every OT network segment and conduit so that no segment remains a discovery blind spot.
- **NIST Control Mapping:** CM-8 (partial), CM-8(3) (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** CM-8 (System Component Inventory) is cited at the base and marked partial because this outcome inventories the OT and legacy asset classes that Asset Inventory and Discovery's active scanning and agents cannot safely reach — active probes can disrupt or crash fragile industrial control systems — the two outcomes splitting CM-8 by asset class and tracked jointly to satisfy it. CM-8(3) (Automated Unauthorized Component Detection) is cited and marked partial because passive protocol-aware fingerprinting and the reconciliation that flags observed-but-unrecorded devices are how unmanaged or unauthorized components are detected on OT segments where active automated detection cannot run — this is the passive half of the CM-8(3) detection function that Asset Inventory and Discovery carries for reachable assets, and the two are tracked jointly. Cloud is excluded from Deployment Type because OT and legacy assets are not cloud-hosted; the passive sensors and taps live on the on-premises, cyber-physical, and air-gapped networks where those assets operate.

##### Passive Sensor/Tap Deployment

- **Description:** Deploy passive network taps and monitoring sensors at the OT network segments and conduits, positioned to observe industrial protocol traffic without injecting packets or otherwise interacting with the monitored devices.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Passivity is the entire point: the taps and sensors listen without transmitting, so discovery never introduces the traffic that could disrupt a fragile control system. This deployment is the sensing substrate that Industrial Protocol-Aware Asset Fingerprinting analyzes, and its coverage is what Discovery Coverage Validation Across OT Segments/Conduits later proves is complete; it is event-driven because new sensors are placed as OT segments and conduits are added or discovered.

##### Industrial Protocol-Aware Asset Fingerprinting

- **Description:** Configure the passive sensors to parse the industrial protocols in use — such as Modbus, DNP3, and EtherNet/IP — and fingerprint each observed device's identity, type, and firmware from its communication patterns, building an asset record without ever probing the device.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because automated protocol parsing and pattern-based fingerprinting replace the manual, probe-based identification that would be unsafe on OT assets; the device records it produces feed Passive Discovery-to-Inventory Reconciliation. Recurring cost is Moderate because protocol-aware OT monitoring platforms typically carry an ongoing subscription distinct from their initial deployment.

##### Passive Discovery-to-Inventory Reconciliation

- **Description:** Reconcile the passively discovered and fingerprinted OT and legacy assets into the authoritative inventory Asset Inventory and Discovery maintains, matching to existing records where they exist and flagging observed-but-unrecorded devices as unmanaged.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is where the outcome's CM-8 (partial) and CM-8(3) (partial) contributions land in the shared inventory: matching fingerprinted assets to Endpoint Inventory records satisfies the OT share of the component inventory, and flagging observed-but-unrecorded devices as unmanaged is the OT-side unauthorized-component detection. It is tagged Automate because automated matching and flagging replace manual cross-referencing of discovered devices against the inventory of record.

##### Discovery Coverage Validation Across OT Segments/Conduits

- **Description:** Continuously compare the documented OT segment and conduit topology against the segments where sensors actually observe traffic, flagging any segment producing no telemetry as a coverage gap so that no OT segment becomes a discovery blind spot.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** It is tagged Automate because it is a tool-driven check that compares the OT topology of record against observed sensor telemetry and flags unmonitored segments, replacing the manual, segment-by-segment audit that would otherwise be needed to prove coverage; the gaps it surfaces drive additional Passive Sensor/Tap Deployment. Establishing the ground-truth topology it validates against remains OT-engineering work, but the coverage comparison itself is the automated assurance this activity delivers.

#### Resource Tagging and Ownership Strategy

- **Description:** Resource Tagging and Ownership Strategy assigns every discovered asset an accountable owner and organizes the inventory through a consistent tagging taxonomy, layering accountability and classification metadata onto the same inventory Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery populate. Define how assets are grouped, establish the required-tag taxonomy — owner, environment, data classification, and system boundary — and enforce that those tags are applied and kept current as assets are provisioned and changed. This is what turns a bare component inventory into an accountable one, giving every asset a responsible owner and the classification context downstream Endpoint controls depend on.
- **NIST Control Mapping:** CM-8(4) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Endpoint/Workstation, Application/API, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** CM-8(4) (Accountability Information) is cited and marked full because assigning every asset an accountable owner and enforcing that the ownership tag stays applied and current is precisely the accountability information CM-8(4) requires the component inventory to carry; the enhancement is satisfied here in full rather than partially because no other outcome contributes to the accountability-information obligation — the sibling discovery outcomes establish the base CM-8 inventory this metadata sits on, but the accountability enhancement is owned entirely by this outcome. Tagging Enforcement is tool-enforced natively in cloud environments (typically through tag policies applied as policy-as-code) but cannot be applied on-device to the OT and legacy assets that cannot carry such tags; for those assets the ownership and classification metadata is maintained on the inventory record reconciled by OT/Legacy Passive Protocol-Aware Discovery rather than on the device itself, which is why Cyber-Physical System (OT/ICS) remains in Deployment Type even though the enforcement mechanism differs there.

##### Resource Organization

- **Description:** Define the scheme by which discovered assets are grouped and organized — by environment, business unit, and system boundary — so that ownership and policy apply to coherent asset groupings rather than to individual assets one at a time.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity organizes the same inventory the sibling discovery outcomes populate; it supports the outcome's CM-8(4) accountability mapping by giving owners and tags a coherent grouping to attach to, but does not itself carry that obligation, which is why it is Level 2 while the Tagging Framework and Tagging Enforcement that establish and sustain the accountability information are mandatory. It is event-driven because the organizing scheme is revisited as environments, business units, and system boundaries change rather than on a fixed cadence.

##### Tagging Framework

- **Description:** Define the tag taxonomy applied to every asset — required tags such as owner, environment, data classification, and system boundary — establishing the accountable-owner metadata that satisfies the inventory's accountability-information requirement.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity defines the owner tag that carries the outcome's CM-8(4) accountability-information obligation, alongside the environment, data-classification, and system-boundary tags that give downstream controls their asset context; Tagging Enforcement is what then keeps those tags applied and current. It is event-driven because the taxonomy is revised as classification schemes and required-tag needs evolve rather than on a fixed calendar.

##### Tagging Enforcement

- **Description:** Deploy tool-enforced controls that verify required tags are present and current on every asset — blocking or flagging untagged resources — so ownership and classification metadata does not decay as assets are provisioned and changed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because tool-driven tag validation and enforcement replace the manual auditing of tag presence and currency; this is what keeps the CM-8(4) accountability information the Tagging Framework defines from decaying, sustaining the outcome's full satisfaction of that enhancement over time. In cloud environments this is typically native tag policy applied as policy-as-code that blocks or flags non-compliant resources; the OT and legacy assets that cannot carry such tags are the exception, and for them ownership and classification metadata is maintained on the inventory record reconciled by OT/Legacy Passive Protocol-Aware Discovery rather than enforced on the device.

#### Security Team Visibility

- **Description:** Security Team Visibility grants the security organization the access it needs into the asset management tooling — the inventory, discovery, and tagging systems Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery maintain — and integrates the asset data those systems hold into the broader security-operations workflow. Grant security personnel least-privilege but sufficient read and audit permissions across that tooling, and feed inventory and tagging data into SOC monitoring, vulnerability management, and incident response so asset context is available where security operations act on it. Without this visibility the authoritative inventory the sibling outcomes produce stays siloed in the asset-management plane rather than informing the security organization's day-to-day operations.
- **NIST Control Mapping:** AC-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity Platform, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** AC-6(1) (Authorize Access to Security Functions) is cited for the Security Organization Permissions dimension — authorizing security personnel's access to the security-relevant inventory, discovery, and tagging information — and is marked partial because only that access-authorization half of the outcome maps to a discrete control. The Operational Security Integration half is an organizational and process interface that routes asset data into the Operate pillar's SOC, vulnerability-management, and incident-response workflows, which own their own controls rather than being satisfied here; no 800-53 control cleanly covers that operations-integration interface, so rather than force a plausible-sounding identifier onto scope it does not match, that dimension is left to the Operate pillar's content and only the access-authorization dimension is mapped. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because the security-visibility tooling runs in the IT and security-operations management plane rather than on OT/ICS systems, though the OT asset data reconciled by OT/Legacy Passive Protocol-Aware Discovery is among the inventory the security organization gains visibility into.

##### Security Organization Permissions

- **Description:** Grant security personnel least-privilege but sufficient read and audit access across the asset inventory, discovery, and tagging tooling, authorizing the security-relevant access the organization needs to monitor the inventory without over-provisioning administrative rights.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6(1) (partial) mapping — authorizing the security organization's access to the security-relevant inventory, discovery, and tagging information — while relying on the Identity pillar's access-management and RBAC machinery to enforce the grants rather than defining its own. Least-privilege scoping keeps read and audit access sufficient for monitoring the inventory without conferring administrative control over the tooling, and access is reviewed and re-granted as security-organization roles change.

##### Operational Security Integration

- **Description:** Feed the asset inventory and tagging data into the security organization's operational workflows — SOC monitoring, vulnerability management, and incident response — so asset context is available where security operations act on it rather than siloed in the asset-management tooling.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is the organizational and process interface between Asset Management and the Operate pillar; it does not define its own control but ensures the inventory and tagging data this capability produces reaches the SOC monitoring, vulnerability-management, and incident-response workflows that own their controls in the Operate pillar. It is the integration half of the outcome that AC-6(1) does not reach, which is why the outcome's AC-6(1) mapping is marked partial, and it is Level 2 because the integration strengthens security operations rather than being independently required for ATO the way the access authorization is.

### Asset Lifecycle

Asset Lifecycle governs an asset from the moment it is provisioned through every subsequent change until it is decommissioned, applying secure-by-default provisioning, change approval and risk assessment, and decommissioning governance to the inventory Asset Management already established. It closes the gap between discovering what exists and controlling how it changes, so that no compute, storage, or platform-service resource is provisioned, modified, or retired outside a documented, approved process. The provisioning, change-control, and decommissioning determinations this capability produces feed into the domain's Configuration Management Plan (CMP), governed separately as its own capability.

#### Secure Resource Provisioning

- **Description:** Secure Resource Provisioning ensures that every compute, storage, and platform-service resource enters the environment already in a hardened state, applying secure configuration settings by default at the moment of provisioning rather than relying on post-deployment remediation to close the gap. It pairs the automated provisioning mechanisms that bake secure defaults into every new resource with an approval gate that confirms the secure baseline before a resource is deployed, so that no asset is stood up in an insecure default state. This is the entry point of the asset lifecycle, establishing the secure starting posture on which Asset Lifecycle Change Control and every downstream Endpoint protective control then build.
- **NIST Control Mapping:** CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-6(1) (Automated Management, Application, and Verification of Configuration Settings) is cited rather than the CM-6 base control because Secure-By-Default Provisioning applies secure configuration settings through automated provisioning mechanisms — infrastructure-as-code modules, hardened base images, and landing-zone guardrails — rather than the manual baseline application that keeps Identity Platform Protection's CM-6 (partial) citation (Identity domain) at the base level; the two are independent claims on different asset classes and different control levels, and are not tracked jointly. It is partial because this outcome carries only the provisioning-time automated *application* of secure defaults for general compute, storage, and platform-service resources, while the ongoing automated *management and verification* dimensions of CM-6(1) — continuous baseline enforcement and drift detection — are carried by the domain's Baseline Configuration Standards capability. Provisioning Approval Workflows carries no independent control citation of its own; it is the approval gate that confirms the CM-6(1) secure baseline is present before deployment rather than a distinct control. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because this capability governs provisioning of compute, storage, and platform-service resources, not the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery, which are not provisioned through these mechanisms.

##### Secure-By-Default Provisioning

- **Description:** Configure the provisioning mechanisms — infrastructure-as-code modules, hardened base images, and landing-zone guardrails — so that every compute, storage, and platform-service resource is created with secure configuration settings applied by default, and document the required secure defaults in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping and is tagged Automate because tool-driven provisioning templates and guardrails apply the secure baseline automatically at creation, replacing the manual post-provisioning hardening that would otherwise be required on every new resource. The secure defaults it enforces are the design decision documented in the CMP; the continuous verification that those settings do not drift after provisioning is owned by the Baseline Configuration Standards capability rather than here.

##### Provisioning Approval Workflows

- **Description:** Establish the approval workflow that reviews and authorizes a resource provisioning request — confirming the secure-by-default baseline and required tags are in place — before the resource is deployed, and document the approval process in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation; it is the human approval gate that confirms Secure-By-Default Provisioning's CM-6(1) secure baseline before a resource is deployed, in the same way Agent Identity Registration (AI Agent Identities, Identity domain) is a governed-provisioning step that relies on the controls around it rather than citing one itself. It is event-driven and Level 2 because the approval is exercised per provisioning request and strengthens the provisioning gate rather than establishing the secure baseline the mandatory Secure-By-Default Provisioning activity provides.

#### Asset Lifecycle Change Control

- **Description:** Asset Lifecycle Change Control governs every modification to a provisioned compute, storage, or platform-service asset after it enters the inventory, ensuring that no change reaches a resource without being reviewed, risk-assessed, approved, and validated against the secure baseline. It spans the standard change path — approval, impact analysis, and post-change validation — and an expedited emergency path that trades pre-approval for mandatory retrospective review, so that urgent changes are still captured by the change-control record rather than bypassing it. This is what keeps the secure posture Secure Resource Provisioning establishes from eroding one undocumented change at a time.
- **NIST Control Mapping:** CM-3 (full), CM-3(2) (full), CM-4 (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-3 (Configuration Change Control) is cited at the base and marked full because Change Approval Workflow and Emergency Change Process together constitute the change-control process itself — reviewing, approving or disapproving, documenting, and, for emergencies, expediting with retrospective review — and no other outcome in the framework contributes to that obligation for the program's compute, storage, and platform-service assets. CM-3(2) (Testing, Validation, and Documentation of Changes) is cited for Post-Change Configuration Validation, which tests and validates each change and confirms it did not deviate from the secure baseline before the change record is closed. CM-4 (Impact Analyses) is a distinct base control, not a CM-3 enhancement, and is cited for Change Risk Assessment, which analyzes a proposed change's security impact prior to implementation; neither of CM-4's enhancements (separate test environments, verification of controls) describes a pre-change risk analysis more precisely than the base control's intent, so CM-4 is cited at the base. Cyber-Physical System (OT/ICS) is excluded from Deployment Type for the same reason as Secure Resource Provisioning — this capability governs compute, storage, and platform-service assets rather than the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery.

##### Change Approval Workflow

- **Description:** Establish the change approval workflow that routes every proposed change to a provisioned asset through review and documented approval or disapproval — coordinated through the configuration control board — before the change is implemented, and document the workflow in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-3 (full) base obligation — the review, approval, and documentation process that governs changes to provisioned assets — and consumes the impact analysis Change Risk Assessment produces as an input to the approval decision. It is event-driven because approvals are exercised per change request rather than on a fixed cadence.

##### Change Risk Assessment

- **Description:** Analyze each proposed change to determine its potential security impact — affected components, blast radius, and control implications — prior to implementation, and document the impact-analysis criteria and results in the CMP so the approval decision rests on an assessed risk.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-4 (full) mapping — the impact analysis performed before a change is implemented — and its output is the risk input the Change Approval Workflow weighs when approving or disapproving a change. It is not tagged Automate because the impact analysis is an analytical determination rather than a tool-driven scan or gate, even where dependency-mapping tooling assists it.

##### Post-Change Configuration Validation

- **Description:** After a change is implemented, validate that it applied as intended and that the asset still conforms to its secure baseline — running post-change configuration and compliance checks — before the change record is closed, capturing the validation result in the change record.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-3(2) mapping and is tagged Automate because tool-driven post-change configuration and compliance validation replaces the manual verification that a change applied correctly and did not drift the asset off its secure baseline; the baseline it validates against is the one Secure-By-Default Provisioning establishes and the Baseline Configuration Standards capability maintains.

##### Emergency Change Process

- **Description:** Define the expedited change path for urgent changes that cannot wait for the standard approval cycle, requiring documented justification at implementation and mandatory retrospective review and impact analysis afterward, and document the emergency-change criteria and after-the-fact review requirement in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's CM-3 (full) obligation — the emergency variant of configuration change control — and is cited to the CM-3 base rather than an enhancement because SP 800-53 Rev 5 provides no CM-3 enhancement specific to expedited or after-the-fact emergency changes; the base control's change-control intent, applied with retrospective rather than prior review, is the most precise available citation. The retrospective review it requires reuses the same Change Approval Workflow and Change Risk Assessment steps applied after implementation rather than before.

#### Resource Decommissioning Governance

- **Description:** Resource Decommissioning Governance ensures that no compute, storage, or platform-service resource leaves the environment without being securely sanitized, deallocated, and stripped of every access path it held, so that neither residual data nor a lingering credential survives its retirement. It also continuously finds resources that still exist in the inventory but have outlived a valid owner, purpose, or business justification — orphaned resources — so they are reconciled back to an owner or driven into the decommissioning process rather than persisting as unaccountable, unmonitored attack surface. This is the terminal stage of the asset lifecycle, closing out the secure posture Secure Resource Provisioning establishes and Asset Lifecycle Change Control sustains so that retirement is as governed as provisioning and change.
- **NIST Control Mapping:** MP-6 (partial), MP-6(1) (partial), CM-8 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** MP-6 (Media Sanitization) is cited at the base for the sanitization action itself — wiping and reclaiming a decommissioned resource so no residual data survives — and MP-6(1) (Review, Approve, Track, Document, and Verify) for the governed procedure that reviews, approves, tracks, documents, and verifies each sanitization action; both are marked partial because this outcome sanitizes the program's compute, storage, and platform-service resources on retirement rather than the full physical-media-disposal breadth MP-6 also spans, and because the access-reclamation dimension of decommissioning — revoking the retired resource's identities, keys, and network access so no access path survives — relies on the Identity pillar's deprovisioning controls rather than being independently controlled here. CM-8 (System Component Inventory) is cited at the base and marked partial for Orphaned Resource Detection as an independent claim, distinct from the CM-8/CM-8(3) joint tracking the Asset Management discovery outcomes carry: those outcomes detect components that are unrecorded or unauthorized — present in the environment but absent from the inventory — whereas an orphaned resource is fully recorded and was authorized and has simply outlived a valid owner, purpose, or justification, so keeping the inventory accurate here means detecting and clearing these stale records rather than surfacing newly found ones. This is the same base control claimed independently by an unrelated, clearly-scoped outcome, in the manner CM-6 is claimed independently by Secure Resource Provisioning and by Identity Platform Protection; it is neither a third voice in the discovery outcomes' joint claim nor a share of the CM-8(4) accountability-tag obligation Resource Tagging and Ownership Strategy owns in full. Cyber-Physical System (OT/ICS) is excluded from Deployment Type for the same reason as the sibling Asset Lifecycle outcomes — this capability governs compute, storage, and platform-service resources rather than the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery, which are retired through vendor and physical processes rather than these mechanisms.

##### Secure Decommissioning Procedures

- **Description:** Establish the procedure that securely retires a resource — sanitizing or wiping its storage so no residual data remains, deallocating the resource, and reclaiming the identities, keys, and network access it held — and that tracks, documents, and verifies each retirement, documenting the decommissioning and sanitization requirements in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's MP-6 (partial) and MP-6(1) (partial) mappings — the sanitization action and the review/approve/track/document/verify governance around it — and is scoped to the logical teardown of compute, storage, and platform-service resources; the reclamation of the retired resource's identities, keys, and network access is executed through the Identity pillar's deprovisioning controls, which is why the MP-6 mappings are partial rather than full. It is not tagged Automate because the deliverable is the governed procedure itself rather than a tool-driven enforcement mechanism, even where crypto-erase or automated deprovisioning tooling carries out the sanitization the procedure requires, and it is event-driven because sanitization and reclamation are exercised per retirement rather than on a fixed cadence.

##### Orphaned Resource Detection

- **Description:** Deploy tool-driven detection that continuously scans the inventory for resources that still exist but have lost a valid owner, purpose, or business justification — stale, unattributed, or long-idle resources — and route each finding back to an owner for reconciliation or into the decommissioning procedure, documenting the orphaned-resource criteria and disposition in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's independent CM-8 (partial) mapping and is tagged Automate because tool-driven scanning of the inventory for unowned, purposeless, or long-idle resources replaces the manual audit that would otherwise be needed to find them; the resources it surfaces are recorded and were authorized, distinguishing this detection from the discovery outcomes' CM-8(3) hunt for unrecorded or unauthorized components. Findings are dispositioned by reconciling the resource back to an accountable owner — drawing on the ownership metadata Resource Tagging and Ownership Strategy maintains — or by driving it into Secure Decommissioning Procedures for retirement, closing the loop between detection and decommissioning. It is Level 2 because the mandatory inventory obligation is already met by Asset Management, while clearing recorded resources that have outlived their purpose strengthens accountability and reduces attack surface rather than independently gating ATO.

### Baseline Configuration Standards

Baseline Configuration Standards defines what a secure configuration actually looks like for every class of asset the program operates, translating architecture and configuration frameworks into concrete, deployable baselines — golden images, IaC templates, and cloud landing zones — that Asset Lifecycle's Secure Resource Provisioning applies at creation and that Endpoint Policy Orchestration continuously monitors for drift thereafter. It spans compute, storage, platform-service and application, and OT and legacy device baselines, adapting the same secure-by-design discipline to each asset class's constraints, so that a container golden image and an OT vendor hardening guide both express the same underlying intent even though they look nothing alike. Where Secure Resource Provisioning answers how a resource gets its secure defaults, this capability answers what those defaults are.

#### Secure Configurations

- **Description:** Secure Configurations establishes the framework and methodology layer from which every concrete secure baseline is derived — adopting the reference architecture and configuration-hardening frameworks the program's baselines are built on, defining the cloud landing zone scaffolding new resources deploy into, and building the infrastructure-as-code mechanism that encodes those decisions as repeatable, deployable infrastructure. It does not itself produce any specific asset's golden image or baseline; that work belongs to Secure Compute Baselines and its sibling outcomes, which consume the frameworks, landing zones, and IaC mechanism this outcome establishes. Adopt and document the frameworks first, then stand up the landing zones and IaC templates that carry them into every environment, so that downstream baselines express a single, consistent secure-by-design intent rather than each being invented from scratch.
- **NIST Control Mapping:** CM-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 (Baseline Configuration) is cited at the base and marked partial because this outcome owns only the baseline-configuration framework and methodology — the reference architecture, configuration-hardening frameworks, landing zones, and IaC mechanism from which baselines are built — while the concrete, per-asset-class baselines CM-2 also requires are produced by Secure Compute Baselines and the other sibling outcomes in this capability. Those siblings each claim CM-2 (partial) independently for their own asset class (compute, storage, platform services and applications, OT and legacy devices); these are independent claims scoped to clearly different work, not a single jointly-tracked obligation, in the same manner CM-6 is claimed independently by Secure Resource Provisioning and by Identity Platform Protection. Cloud Landing Zones applies only to cloud environments and is therefore narrower than the outcome-level Deployment Type, which stays broad because the reference architecture, configuration frameworks, and IaC templates also cover on-premises, hybrid, and air-gapped deployments. Cyber-Physical System (OT/ICS) is excluded because the framework layer here targets the general compute, storage, platform-service, and application asset classes; OT and legacy device baselines are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

##### Architecture Frameworks

- **Description:** Adopt and document the program's secure reference architecture — the authoritative set of architectural patterns, trust boundaries, and design standards the program's secure baselines are built to conform to.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity, together with Configuration Frameworks, establishes the framework basis that carries the outcome's CM-2 (partial) mapping; it sets the architectural intent Cloud Landing Zones and Infrastructure-as-Code (IaC) Templates then encode and that every downstream baseline conforms to. It is event-driven because the reference architecture is revised as the program's technology stack and approved patterns evolve rather than on a fixed cadence.

##### Configuration Frameworks

- **Description:** Select, tailor, and document the configuration-hardening frameworks the program's baselines derive from — such as CIS Benchmarks and DISA STIGs — establishing the authoritative source of the hardening settings each concrete baseline applies.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping alongside Architecture Frameworks, providing the hardening-standard source Secure Compute Baselines and the sibling baseline outcomes each apply to their own asset class. It is not tagged Automate because selecting and tailoring the framework is a definition activity; the automated application and scanning of these settings live downstream in Secure Resource Provisioning and Endpoint Policy Orchestration. It is event-driven because new benchmark and STIG versions are adopted as they are released rather than on a fixed calendar.

##### Cloud Landing Zones

- **Description:** Define and build the cloud landing zone architecture — the hardened account, subscription, and network scaffolding, with its policy-as-code guardrails, into which new cloud resources are deployed already inside a governed security boundary.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because the landing zone's guardrails are policy-as-code that continuously constrains and enforces the security boundary new resources land in, rather than a one-time manual configuration; these are the landing-zone guardrails Secure-By-Default Provisioning applies at resource creation. This activity is cloud-only, which is why the outcome's Deployment Type is broader than this single activity — the reference architecture, configuration frameworks, and IaC templates it sits alongside also cover on-premises, hybrid, and air-gapped deployments.

##### Infrastructure-as-Code (IaC) Templates

- **Description:** Build the infrastructure-as-code template mechanism that encodes the adopted reference architecture, configuration frameworks, and landing zone decisions as version-controlled, repeatable, deployable infrastructure definitions.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because infrastructure-as-code is a named automation-engineering practice that replaces manual, click-through infrastructure builds with repeatable, version-controlled definitions. These are the IaC modules Secure-By-Default Provisioning consumes to bake secure defaults into every new resource at creation; this activity builds the mechanism, while the concrete golden images and baselines that ride on it are produced by Secure Compute Baselines and its sibling outcomes.

#### Secure Compute Baselines

- **Description:** Secure Compute Baselines applies the framework layer Secure Configurations establishes to the program's compute assets, producing the concrete, hardened baselines each compute form factor is built from — virtual desktop and virtual machine golden images, container golden images, and the secure baseline for the container orchestration platform. Each baseline conforms to the adopted reference architecture and configuration-hardening frameworks and strips the compute asset to only its mission-essential functionality, so that every desktop, VM, container, and cluster starts from a known-hardened state. Build and maintain these baselines so that Secure Resource Provisioning has a hardened artifact to deploy and Endpoint Policy Orchestration has a known-good standard to monitor drift against.
- **NIST Control Mapping:** CM-2 (partial), CM-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 (Baseline Configuration) is cited at the base and marked partial because this outcome owns the compute-specific application of the baseline-configuration obligation — the golden images and orchestration baseline for the program's compute assets — an independent claim scoped to compute, distinct from Secure Configurations' claim on the framework and methodology and from the storage, platform-service, application, and OT baseline outcomes that each claim CM-2 (partial) independently for their own asset class; these are independent, separately-scoped claims rather than a single jointly-tracked obligation. CM-7 (Least Functionality) is cited at the base and marked partial because hardening each compute baseline down to mission-essential services, ports, and software is exactly CM-7's least-functionality concern; it is cited at the base rather than an enhancement because building least functionality into the baseline image is the base control's intent, while CM-7's enhancements describe downstream runtime enforcement — periodic review of functions (CM-7(1)) is owned by Endpoint Policy Orchestration's drift monitoring, and program-execution prevention and software allowlisting (CM-7(2), CM-7(5)) by Endpoint Protection — so those siblings carry the rest of the least-functionality obligation. Storage, database, platform-service, and application baselines are deliberately out of scope here — they belong to the sibling Secure Storage Baselines and Secure Platform Services and Application Baselines outcomes — and Cyber-Physical System (OT/ICS) is excluded from Deployment Type because OT and legacy device baselines are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

##### Virtual Desktop Golden Image

- **Description:** Build and harden the golden image for the program's virtual desktop infrastructure, applying the adopted configuration-hardening framework and removing unnecessary services, software, and ports, and maintain it as the authoritative VDI baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings — a hardened, least-functionality baseline for the virtual desktop form factor. It is not tagged Automate because the deliverable is the baseline image definition itself, a configuration artifact; the automated application of this image at provisioning is owned by Secure-By-Default Provisioning and the automated drift scanning against it by Endpoint Policy Orchestration. It is event-driven because the image is re-baselined as framework versions, approved software, and security patches change.

##### Virtual Machine Golden Images

- **Description:** Build and harden the golden base images for the program's server and workload virtual machines — one per approved OS platform — applying the configuration-hardening framework and stripping each to only mission-essential functionality, and maintain them as the authoritative VM baselines.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** These images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the virtual-machine form factor and are the hardened base images Secure-By-Default Provisioning deploys. They are re-baselined as OS releases, framework versions, and security patches require, which is why the ConMon cadence is event-driven rather than fixed.

##### Container Golden Images

- **Description:** Build and harden the program's base container images — minimal, framework-conformant images with unnecessary packages, shells, and services removed — from which application images are layered, and maintain them as the authoritative container baselines in the trusted registry.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** These base images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the container form factor; a minimal base image stripped of unnecessary packages, shells, and services is least functionality applied at the image layer. The build-time image scanning that gates images is owned elsewhere — the Application domain's pipeline security and Endpoint Policy Orchestration's compliance scanning — rather than by this baseline-definition activity.

##### Container Orchestration Secure Baselines

- **Description:** Define the secure baseline for the container orchestration platform — the hardened control-plane and node configuration, Pod Security Standards, default network policies, and RBAC defaults for the program's clusters — and maintain it as the authoritative orchestration baseline (e.g., a hardened Kubernetes configuration).
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the orchestration platform — a hardened control-plane, node, Pod Security, network-policy, and RBAC configuration that constrains the cluster to only necessary functions. It is not tagged Automate because the deliverable is the baseline definition; the admission-controller and policy-engine enforcement that applies it at runtime is exercised through Endpoint Policy Orchestration and the Application domain rather than defined here.

#### Secure Storage Baselines

- **Description:** Secure Storage Baselines applies the framework layer Secure Configurations establishes to the program's data-repository services, producing the concrete secure baseline configurations for cloud object and file storage and for managed database services. These baselines govern the storage and database service's own configuration surface — blocking public access, enforcing private network isolation, and enabling access and audit logging — so that every bucket, share, and database instance starts from a known-hardened, non-exposed state; they deliberately do not cover encryption of the data itself, which is a complementary concern owned by the Data domain's Default Data at Rest Encryption outcome. Build and maintain these baselines so that Secure Resource Provisioning has hardened storage and database defaults to deploy and Endpoint Policy Orchestration has a known-good standard to monitor drift against.
- **NIST Control Mapping:** CM-2 (partial)
- **Deployment Type:** Cloud, Hybrid
- **Affected Components:** Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 (Baseline Configuration) is cited at the base and marked partial because this outcome owns the storage- and database-specific application of the baseline-configuration obligation — the secure default configurations for the program's cloud object storage, file storage, and managed database services — an independent claim scoped to the storage and database asset class, distinct from Secure Configurations' claim on the framework and methodology and from the compute, platform-service, application, and OT baseline outcomes that each claim CM-2 (partial) independently for their own asset class; these are independent, separately-scoped claims rather than a single jointly-tracked obligation. This outcome's scope is the storage and database service's own configuration surface — access exposure, network isolation, and audit logging — not encryption of the data it holds; default encryption of data at rest is a complementary concern owned by the Data domain's Default Data at Rest Encryption outcome and is deliberately not duplicated here. CM-7 is not claimed because these baselines govern secure default settings and exposure rather than stripping installed functions down to a least-functionality set. Deployment Type is scoped to Cloud and Hybrid because both activities target cloud-native storage and database services; an equivalent on-premises or air-gapped storage baseline would be a separate concern outside these two cloud-service activities.

##### Cloud Storage Secure Baselines

- **Description:** Define and maintain the secure baseline configuration for the program's cloud object and file storage services — blocking public access by default, enforcing private network isolation, and enabling access and audit logging — as the authoritative storage-service baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the object- and file-storage service class. It is not tagged Automate because the deliverable is the baseline configuration definition itself; the automated application of these settings at provisioning is owned by Secure-By-Default Provisioning and the drift scanning against them by Endpoint Policy Orchestration. Encryption of the objects and files the service holds is out of scope here and is owned by the Data domain's Default Data at Rest Encryption outcome. It is event-driven because the baseline is revised as the provider's storage-service features and the adopted configuration framework change.

##### Cloud Database Secure Baselines

- **Description:** Define and maintain the secure baseline configuration for the program's managed database services — disabling public network exposure, enforcing private connectivity and firewall restrictions, and enabling native audit and diagnostic logging — as the authoritative database-service baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the managed-database service class. It enables the database service's own native audit and diagnostic logging as a secure default; aggregation and analysis of those logs are owned by the Operate pillar rather than defined here, and encryption of the stored data, including transparent data encryption, belongs to the Data domain's Default Data at Rest Encryption outcome. It is event-driven because the baseline is revised as the managed-database offering's features and the adopted configuration framework change.

#### Secure Platform Services and Application Baselines

- **Description:** Secure Platform Services and Application Baselines applies the framework layer Secure Configurations establishes to the cloud service categories beyond compute and storage — managed platform services, PaaS offerings, and serverless functions — and to the infrastructure- and runtime-configuration surface of the applications the program hosts. These baselines harden how a platform service or an application is deployed and configured on its hosting platform — disabling unnecessary features and default public endpoints, stripping sample content and unneeded management interfaces, and enforcing secure default settings — so that each service and application starts from a known-hardened state; they are distinct from the Application domain's code-level SDLC security controls, which secure the application's code rather than its hosting configuration. Build and maintain these baselines so that Secure Resource Provisioning has hardened platform-service and application-hosting defaults to deploy and Endpoint Policy Orchestration has a known-good standard to monitor drift against.
- **NIST Control Mapping:** CM-2 (partial), CM-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 (Baseline Configuration) is cited at the base and marked partial because this outcome owns the platform-service- and application-configuration application of the baseline-configuration obligation — the secure default configurations for managed cloud platform services and for how applications are deployed and configured on their hosting platform — an independent claim scoped to this asset class, distinct from Secure Configurations' claim on the framework and methodology and from the compute, storage, database, and OT baseline outcomes that each claim CM-2 (partial) independently for their own asset class; these are independent, separately-scoped claims rather than a single jointly-tracked obligation. CM-7 (Least Functionality) is cited at the base and marked partial because disabling unnecessary platform-service features, default public endpoints, and default integrations, and stripping application-hosting runtimes of sample content and unneeded management interfaces, is exactly CM-7's least-functionality concern applied at the platform and application-hosting layer — a third independent CM-7 (partial) claimant alongside Secure Compute Baselines; it is cited at the base rather than an enhancement because building least functionality into the baseline is the base control's intent, while CM-7(1)'s periodic review of enabled functions is owned by Endpoint Policy Orchestration's drift monitoring. This outcome is scoped to infrastructure- and runtime-configuration baselines, not application code security — SAST, dependency scanning, and the rest of the SDLC-focused controls belong to the Application domain and are deliberately not duplicated here. Cloud Platform Services Secure Baselines is cloud-only, which is why the outcome-level Deployment Type is broader than that single activity — Secure Application Baselines also applies to on-premises, hybrid, and air-gapped application deployments.

##### Cloud Platform Services Secure Baselines

- **Description:** Define and maintain the secure baseline configurations for the program's managed cloud platform services — PaaS offerings, serverless functions, and managed integration and messaging services — disabling unnecessary features and default public endpoints and enforcing least-privilege service settings and private connectivity, as the authoritative platform-service baselines.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** These baselines contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the managed-platform-service class; disabling unnecessary service features and default public endpoints is least functionality applied at the platform-service layer. This activity is cloud-only, which is why the outcome's Deployment Type is broader than this single activity. It is event-driven because the baselines are revised as the provider's platform-service features and the adopted configuration framework change.

##### Secure Application Baselines

- **Description:** Define and maintain the secure infrastructure- and runtime-configuration baseline for how applications are deployed on their hosting platform — hardened application-server, web-server, and runtime settings, disabled sample and default content, and restricted management interfaces — as the authoritative application-hosting baseline, distinct from the Application domain's code-level security controls.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the application-hosting configuration surface — a hardened runtime, disabled default content, and restricted management interfaces are least functionality applied at the hosting layer. Its scope is the application's deployment and runtime configuration, not its code: SAST, dependency and container-image scanning, and the rest of the SDLC-focused controls are owned by the Application domain and are not repeated here. Unlike the cloud-only Cloud Platform Services Secure Baselines, this activity applies across on-premises, hybrid, and air-gapped application deployments as well, which is why the outcome-level Deployment Type spans all four environments. It is event-driven because the baseline is revised as runtime versions, the adopted configuration framework, and approved application-platform settings change.

#### Secure OT/Legacy Device Baselines

- **Description:** Secure OT/Legacy Device Baselines extends the same baseline-configuration discipline the sibling outcomes bring to IT assets to the operational-technology and legacy devices that cannot be hardened through the generic CIS and STIG benchmarks those outcomes rely on and that, in many cases, cannot be configured directly at all. Adopt the device vendor's own published hardening guidance as the baseline where a device can be configured, define a baseline of compensating controls around the devices that cannot, and establish the approved firmware and patch level for each device model as a documented standard. Build and maintain these baselines so that the OT and legacy asset class starts from a known-good, vendor-appropriate posture that Endpoint Policy Orchestration can then monitor actual devices against, just as the compute, storage, platform-service, and application baselines do for reachable IT assets.
- **NIST Control Mapping:** CM-2 (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 (Baseline Configuration) is cited at the base and marked partial because this outcome owns the OT- and legacy-device application of the baseline-configuration obligation — the vendor hardening baselines, compensating-control baselines, and firmware/patch-level baselines for the program's OT and legacy asset class — an independent claim scoped to that asset class and the fifth independent CM-2 (partial) claimant in this capability, distinct from Secure Configurations' claim on the framework and methodology and from the compute, storage, database, platform-service, and application baseline outcomes that each claim CM-2 (partial) independently for their own asset class; these are independent, separately-scoped claims rather than a single jointly-tracked obligation. The OT-specific twist is that a non-agentable device that cannot itself be configured still receives a documented baseline under CM-2 — realized as the baseline of compensating controls required around the device rather than as settings applied on it — which is the honest reading of "baseline configuration" for hardware that cannot hold one natively. Those compensating-control mechanisms themselves — network-based device identity verification, gateway-based credential proxying, and passive protocol-aware monitoring — are owned by OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection, Identity domain) and OT/Legacy Passive Protocol-Aware Discovery (Asset Management, Endpoint domain); this outcome defines what the compensating-control baseline requires and formalizes it into a documented standard, it does not re-implement those mechanisms. CM-7 is not separately claimed as it is by the compute and platform-service baseline siblings because the vendor's hardening guide is adopted wholesale as the device's baseline configuration rather than the program conducting its own least-functionality stripping, and CM-8 is not reopened for the firmware/patch baseline because that is a configuration-baseline concern rather than the component-existence concern already carried jointly by Asset Management's OT/legacy discovery outcomes and by Resource Decommissioning Governance's Orphaned Resource Detection. This is the one outcome in Baseline Configuration Standards whose Deployment Type includes Cyber-Physical System (OT/ICS) — the named destination for the OT/legacy baseline exclusions the four sibling outcomes each defer here — scoped to On-Premises, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated because OT and legacy equipment runs in those environments rather than being cloud-hosted.

##### OT/ICS Vendor Hardening Guide Adoption

- **Description:** Adopt and document the OT and ICS device vendors' own published, device- and model-specific hardening guides as the authoritative secure baseline for each OT and legacy device that can be configured directly, in place of the generic CIS and STIG benchmarks the IT-asset baselines derive from.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the OT-world counterpart to Configuration Frameworks and carries the outcome's CM-2 (partial) mapping for the OT and legacy devices that can be hardened directly; it is sourced from the device vendor rather than a generic industry benchmark because OT devices' safe configuration options are vendor- and model-specific in a way IT assets' are not, and applying a generic benchmark could disable functions the process depends on. It covers only the configurable subset of the asset class — the devices that can carry no vendor-hardenable configuration at all are handled by Compensating Control Baseline Definition instead — and it is event-driven because vendor hardening guides are adopted and revised as the vendor publishes new versions rather than on a fixed cadence.

##### Compensating Control Baseline Definition (non-agentable devices)

- **Description:** For the OT and legacy devices that cannot be hardened or configured directly at all, define and document the baseline of compensating controls required around each device — network-layer isolation, gateway-based protection, and passive monitoring — that stands in for the device-level baseline the device itself cannot support.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping for the non-agentable devices that no vendor hardening guide reaches or that are too fragile or constrained to modify: the baseline still exists, but it is expressed as the required controls around the device rather than settings on it. It draws on and formalizes into a documented standard the compensating-control mechanisms that other outcomes already implement — passive protocol-aware monitoring from OT/Legacy Passive Protocol-Aware Discovery (Asset Management) and network-based device identity verification and gateway-based credential proxying from OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection) — rather than re-defining those mechanisms; its deliverable is what the compensating-control baseline requires for a given device class, which is why the control type is Documentation.

##### Firmware Version and Patch-Level Baseline Tracking

- **Description:** Establish and maintain the approved firmware version and patch level for each OT and legacy device model as a documented baseline, so that downstream drift and compliance monitoring has a known-good version standard to check actual devices against, distinct from applying the patches themselves.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's CM-2 (partial) mapping: the approved firmware and patch level is a configuration-baseline concern, which is why it maps to CM-2 rather than reopening CM-8 — component-existence inventory for the OT and legacy asset class is already carried jointly by Asset Management's discovery outcomes and by Resource Decommissioning Governance's Orphaned Resource Detection, and this activity baselines the version each device should be at rather than tracking whether the device exists. It owns knowing and documenting what the correct baseline version should be; actually applying firmware and patches to reach it is a separate vulnerability- and patch-management concern owned by a later Endpoint Policy Orchestration outcome, and checking live devices against this documented baseline is that capability's drift and compliance monitoring. It is event-driven because the approved baseline version is revised as vendors release new firmware and the program approves it.

### Endpoint Policy Orchestration
#### Endpoint Compliance
##### Unified Endpoint Management
##### Compliance Policy Definitions
##### Configuration Compliance Scanning [A]
##### Compliance Remediation
#### Policy Service Restrictions
##### Service Restriction Policy Framework
##### Policy Scope and Enforcement
#### Unapproved Service Usage Monitoring and Alerting
##### Unapproved Service Detection
##### Alert and Response Workflows
#### Compute Configuration Monitoring
##### Compute Baseline Drift Detection and Alerting [A]
##### Compute Configuration Compliance Dashboard/Reporting [V]
#### Storage Configuration Monitoring
##### Storage Baseline Drift Detection and Alerting [A]
##### Storage Configuration Compliance Dashboard/Reporting [V]
#### Platform Services and Application Configuration Monitoring
##### Platform/Application Baseline Drift Detection and Alerting [A]
##### Platform/Application Configuration Compliance Dashboard/Reporting [V]
#### OT Baseline Configuration Drift Detection (Passive/Read-Only)
##### Passive Configuration State Capture
##### Drift Alerting and Operator Notification (human-in-the-loop, no auto-remediation)
#### Vulnerability and Patch Management
##### Patch/Vulnerability Remediation SLA Policy
##### Risk-Based Prioritization Criteria
##### Patch Compliance Tracking and Reporting
##### Exception and Risk Acceptance Workflow
#### Unpatchable/Legacy Asset Compensating Controls
##### Network Segmentation and Isolation Enforcement (applies network pillar segmentation controls)
##### Virtual Patching (IPS/WAF-based vulnerability shielding, applies network pillar WAF/IDPS controls)
##### Enhanced Monitoring for Unpatchable Assets
### Endpoint Security
#### Endpoint Protection
##### Attack Surface Reduction
##### Device Control
##### Application Control
##### Ransomware-Protected Folders
##### Network Protection
##### Web Protection
##### Exploit Protection
##### Tamper Protection
##### Host Firewalls
##### Behavioral Anti-Malware
##### Patching and Updates
##### JIT Network Port Access (host-port-scoped; complements network pillar secure remote access)
#### Endpoint Detection
##### Vulnerability Scanning [A]
##### Endpoint File Integrity Monitoring (FIM)
##### Advanced Threat Hunting
##### Custom File Indicators
##### Custom Network Indicators
##### EDR Blocking/Enforcement Mode
##### EDR Passive/Audit Mode
##### EDR Sensor Deployment
##### Unmanaged/Rogue Device Discovery (EDR-based layer, complements network pillar NAC quarantine)
##### Boot Integrity and Device Health Attestation (secure/measured boot, TPM)
#### Endpoint Response
##### Extended Detection and Response (XDR)
##### Automated Investigation and Response [A]
##### Device Response
##### Device Isolation
##### File Response
##### Live Response
### Configuration Management Planning
#### Configuration Management Plan (CMP)
##### CMP Development and Authoring
##### CMP Review and Approval
##### CMP Periodic Review and Revision
## Network

Network controls the flow of data across system boundaries and limits how far a compromise can spread once it occurs. The domain provides the segmentation and boundary enforcement that keeps an endpoint or identity failure from moving laterally through the environment. Its scope covers three areas: network management and segmentation, network boundary security, and network visibility. Segmentation work ranges from centralized policy enforcement through macro and micro segmentation to IT and OT zone and conduit models and network access control, so that both conventional and cyber-physical segments are governed. Boundary security assembles private connectivity, firewalls, DDoS protection, web application firewalls, secure remote access, unidirectional gateways, cross domain solutions, and the ports, protocols, and services matrix into a layered perimeter. Network visibility then adds intrusion detection and prevention, trusted and private DNS services, and passive monitoring for OT segments, giving the operate pillar the telemetry it depends on.

### Network Management and Segmentation
#### Network Centralization and Standardization
##### Centralized Policy Enforcement
##### Firewall Standardization and Routing Management
##### Centralized Network Telemetry and Analytics Platform
##### Network Resource Configuration Governance
##### Firewall/Routing Configuration Drift Detection and Alerting [A]
##### Network Security Posture Dashboard (segmentation coverage, firewall rule health, DDoS/WAF alerts) [V]
#### Network Macro Segmentation
##### Network Topology Design
##### High-Risk Workload Isolation
##### Subnet Allocation and Segmentation Plan
#### Network Micro Segmentation
##### Communication Requirements Mapping
##### Allow and Deny Rules
##### Workload/Application-Based Security Grouping
##### Flow Logs Monitoring and Optimization
#### IT/OT Zone and Conduit Segmentation (IEC 62443)
##### Zone and Conduit Model Definition (asset criticality-based zone boundaries)
##### Conduit Access Control and Allow-Listing
##### Zone-to-Zone Data Flow Monitoring
##### Zone Segmentation Enforcement Validation [A]
#### Network Access Control (NAC/802.1X)
##### 802.1X Port-Based Authentication Deployment
##### NAC Device Compliance/Posture Policy Definition
##### Wireless Network Authentication (WPA2/3-Enterprise)
##### Rogue Device Detection and Quarantine (network-admission layer, complements endpoint pillar EDR-based discovery)
### Network Boundary Security
#### Private Connectivity
##### Private Network Endpoint Deployment
##### Public Network Access Disablement (private-only enforcement)
##### Private Network Endpoint Monitoring
#### Platform Service Network Integration (e.g., PaaS compute/serverless services)
##### Service Virtual Network Deployments
##### Service Communication Configuration
#### Service Native Firewall Configurations
##### Service Native Firewall Capability Enablement
##### Service Firewall Rules
##### Service Public Access Allow-List Configuration
#### Network Firewall
##### Hub and Spoke Cloud Network Topology
##### Spoke Cloud Network Peering
##### Custom Routing Configuration
##### Cloud-Native Firewall Deployment
##### Firewall Policies and Filtering Rules
##### HTTP/HTTPS Traffic URL Filtering
##### TLS Inspection Advanced Filtering
#### DDoS Protection
##### Network Layer DDoS Protection
##### Application Layer DDoS Protection
##### DDoS Protection Monitoring and Alerts
#### Web Application Firewall
##### WAF Service Selection
##### WAF Policy Configurations and Custom Rules
##### WAF Policy Mode
##### WAF Policy and Service Endpoint Associations
#### Secure Remote Access
##### Private Remote Access
##### Remote Access Key Management
##### Virtual Desktop Isolation
##### Browser Based Access
##### Virtual Desktop Monitoring and Alerting
#### Unidirectional Gateways (IT/OT boundary)
##### Gateway Placement and Boundary Identification
##### Data Diode/Gateway Hardware Deployment
##### Allowed Data Flow/Protocol Definition (one-way permitted traffic)
##### Gateway Health and Integrity Monitoring
#### Cross Domain Solution (CDS) Transfer Procedures
##### CDS Transfer Request and Approval Workflow
##### Content Inspection/Filtering Prior to Transfer
##### Transfer Audit Logging and Review
##### CDS Accreditation and Periodic Reassessment
#### Industrial Protocol Filtering (DPI)
##### Protocol-Aware DPI Deployment
##### Allowed Function Code/Command Allow-Listing
##### Unauthorized Command Blocking and Alerting [A]
##### DPI Rule Tuning and False-Positive Management
#### Ports, Protocols, and Services Matrix (PPSM)
##### PPSM Registration and CAL (category assurance list) Alignment
##### Pps Baseline Documentation and Approval
##### Boundary Enforcement Validation Against PPSM [A]
##### PPSM Periodic Review and Recertification
### Network Visibility
#### IDPS
##### Cloud-Native Firewall Advanced Threat Protection (IDPS-Tier) Deployment
##### IDPS Signature Rules Selection
##### IDPS Mode Configuration
##### Signature Fine-Tuning
#### Insecure Services and Protocols
##### Insecure Protocol Discovery
##### Insecure Services and Protocols Disabling
##### Compensating Controls Implementation
#### Trusted DNS Service
##### Managed DNS Service Selection
##### Managed DNS Firewall Rules
##### Managed DNS Hosted Domains
##### Secure DNS Deployment Guidelines
#### Private DNS Service
##### Managed Private DNS for Private Resolution
##### Managed Private DNS for Private Endpoints
##### Custom DNS for Restricted Resolution
#### DNS Advanced Protection
##### Managed DNS Threat Protection
##### Malicious DNS Activity Monitoring
##### Dangling DNS Records Detection
#### OT/Legacy Passive Monitoring (anomaly detection)
##### Passive Network Baseline Profiling
##### Anomaly Detection Rule/Model Tuning
##### Anomaly Alerting and Operator Notification (human-in-the-loop, no auto-remediation)
##### Baseline Re-Profiling After Authorized Change
## Application

Application ensures that software is developed, deployed, and maintained securely, extending zero trust principles into the delivery pipeline that produces a program's applications. The domain holds the software supply chain to the same verification standard applied to the runtime environment, so that trust in an application derives from evidence rather than assumption. Its scope follows the software lifecycle: planning, requirements, and design; development and continuous integration; testing and continuous delivery; continuous certification to field; and operations and continuous monitoring. Early stages establish security requirements and threat models, while the build and test stages add automated controls such as static and dynamic analysis, secret and dependency scanning, software bills of materials, image signing, and build provenance attestation. The continuous certification to field stage evaluates deployment risk against defined thresholds and verifies artifact integrity before release, and the operations stage sustains that assurance through inventory, registry hygiene, and consolidated vulnerability reporting. Many of these leaf outcomes are pipeline-integrated checks and gates that carry the Automate discipline, reflecting the engineering discipline this domain depends on.

### Planning, Requirements, and Design
#### Capability Gap Identification and Planning
##### Current-State Security Capability Assessment
##### Gap Analysis Against Control/Requirement Baseline
##### Capability Roadmap and Prioritization
##### Resourcing and Budget Planning for Gap Closure
#### Security Requirements Definition
##### Control-to-Requirement Traceability Mapping
##### Non-Functional Security Requirements Definition (authN/authZ, logging, encryption, etc.)
##### Requirements Validation Against Threat Model
##### Security Requirements Sign-Off and Baseline
#### App Threat Modeling
##### Threat Modeling Methodology Standardization (STRIDE/PASTA/etc.)
##### Threat Modeling Tool Selection and Deployment
##### Threat Model Creation at Design-Review Gate
##### Automated/AI-Assisted Threat Model Generation (from architecture/design artifacts) [A]
##### Threat-Model-Finding-to-Backlog Conversion (tracked remediation items)
##### Security Champion Program for Threat Modeling
### Development and Continuous Integration
#### IDE Security Tools (code security assistant)
##### IDE Plugin/Tool Selection and Rollout
##### AI-Powered Code Security Assistant Deployment (real-time inline vulnerability detection and remediation suggestions) [A]
##### Developer Real-Time Finding Triage Workflow
#### SAST
##### SAST Tool Integration Into CI Pipeline [A]
##### Rule/Ruleset Tuning and False-Positive Baseline
##### Build-Gate Threshold Enforcement
#### Secret Scanning
##### Secret Scanning Tool Integration Into CI Pipeline [A]
##### Historical Repository Scan and Remediation
##### Pre-Commit Hook Enforcement
#### Container Scanning (pre-deploy; complements endpoint pillar configuration compliance scanning)
##### Container Image Vulnerability Scanning Integration [A]
##### Scan-Gate Threshold Enforcement (build/push blocking) [A]
#### Malware Scanning
##### Artifact/Dependency Malware Scanning Integration [A]
##### Quarantine and Alerting Workflow
#### Dependency Review
##### Automated Dependency Review Integration (PR-Level) [A]
##### License and Provenance Policy Enforcement
#### Adversarial Code Review
##### Adversarial/Red-Team Code Review Process Definition
##### High-Risk Change Identification Criteria
##### Findings Tracking and Remediation
#### SBOM Generation and Enrichment
##### Automated SBOM Generation in Build Pipeline [A]
##### SBOM Enrichment (vulnerability/license data correlation)
##### SBOM Storage and Distribution
#### Vendor SBOM Intake
##### Vendor SBOM Ingestion and Validation Process [A]
##### Vendor SBOM Vulnerability Correlation
#### Image Signing
##### Signing Key Management and Infrastructure
##### Automated Image Signing in Build Pipeline [A]
##### Signature Verification Enforcement at Deploy [A]
#### Base Image Lineage Report
##### Base Image Provenance Tracking
##### Lineage Reporting and Staleness Alerting
#### IaC Scanning (pre-deploy; complements endpoint pillar baseline configuration standards)
##### IaC Scanning Tool Integration Into CI Pipeline [A]
##### Policy Rule Tuning and Misconfiguration Baseline
#### Container Hardening Verification (pre-deploy; complements endpoint pillar container orchestration secure baselines)
##### CIS/Benchmark Hardening Check Integration [A]
##### Hardening Exception and Waiver Tracking
#### Network Policy Verification (pre-deploy; complements network pillar micro segmentation allow/deny rules)
##### Default-Deny Network Policy Validation [A]
##### Policy Drift Detection Pre-Deploy [A]
#### Pre-Merge Sensitive Repo File Change Detection
##### Sensitive File/Path Change Detection Rules (pre-merge, repo-scoped) [A]
##### Alert Routing and Review Workflow
#### Policy-as-Code Evaluation [A]
##### Admission/Policy-as-Code Engine Deployment [A]
##### Policy Rule Authoring and Version Control
##### Policy Violation Blocking and Exception Workflow
#### Threat Model Staleness Check
##### Architecture-Change-to-Threat-Model Diffing [A]
##### Staleness Alerting and Re-Review Trigger [A]
#### Ephemeral/Isolated Build Environments
##### Ephemeral, Containerized Build Runner Provisioning [A]
##### Build Environment Isolation and Teardown Enforcement
#### Least-Privilege CI/Build Infrastructure Access
##### CI Service Account Least-Privilege Scoping
##### Build Infrastructure Access Review
#### Signed/Verified Pipeline Definitions
##### Pipeline-as-Code Signing and Verification [A]
##### Unauthorized Pipeline Modification Detection
#### Build Provenance and Attestation (SLSA)
##### Build Provenance Attestation Generation [A]
##### Provenance Verification at Deploy Gate
#### CI Credential and Secrets Management
##### Short-Lived/Ephemeral CI Credential Issuance [A]
##### CI Secrets Vault Integration (no hardcoded secrets in pipeline config)
### Testing and Continuous Delivery
#### DAST
##### DAST Tool Integration Into CD Pipeline [A]
##### Authenticated Scan Configuration (logged-in application states)
##### Finding Triage and Remediation SLA
#### Secrets Management Audit
##### Runtime Secrets Inventory and Usage Audit
##### Audit Finding Remediation and Rotation
#### Application Security Development (ASD) STIG Compliance
##### ASD STIG Checklist Mapping to Application Controls
##### Automated STIG Compliance Scanning [A]
##### STIG Finding Remediation Within CD Gate (Pre-Deployment)
#### API Security Testing
##### API Schema/Contract Security Testing (OpenAPI/Swagger-Based) [A]
##### Authentication/Authorization Abuse Testing
##### Rate Limiting and Injection Testing
#### Penetration Testing
##### Penetration Test Scoping and Scheduling
##### Findings Remediation Tracking and Validation
##### Retest/Closure Verification
#### Fuzz Testing
##### Fuzz Testing Tool Integration (coverage-guided, API/parser targets) [A]
##### Crash/Finding Triage and Remediation Workflow
### Continuous Certification to Field (CCTF)
#### Branch Protection Policy Report
##### Branch Protection Rule Enforcement Scanning [A]
##### Non-Compliant Repository Remediation Workflow
##### Branch Protection Compliance Reporting
#### Artifact Bundle Integrity Verification
##### Build-to-Deploy Artifact Hash/Signature Verification [A]
##### Artifact Bundle Tamper Detection and Blocking
#### Approver and Reviewer Audit Log
##### Approval/Review Event Capture and Immutable Logging [A]
##### Separation-of-Duties Validation (approver ≠ author)
#### Runtime Security Baseline
##### Runtime Configuration Baseline Definition
##### Pre-Deployment Baseline Conformance Check [A]
#### Deployment Risk Threshold Evaluation
##### Risk Scoring Model Definition (aggregate findings-to-score)
##### Automated Go/No-Go Gate Enforcement [A]
##### Risk Acceptance and Exception Workflow for Threshold Overrides
#### App Registration and Inventory Logging
##### Application Registration in Authoritative Inventory
##### Inventory Record Enrichment (ownership, criticality, data classification)
### Operations and Continuous Monitoring
#### Architecture Risk Tracking
##### Architecture Risk Register Maintenance
##### Risk Trend Reporting and Escalation
#### STIG Risk Tracking
##### STIG Finding Register and Ongoing ConMon POA&M Linkage (Post-Deployment)
##### STIG Risk Trend Reporting and Escalation
#### Trusted Registry ConMon Report
##### Trusted Registry Source Validation
##### Non-Trusted Registry Usage Detection and Alerting
#### Registry Hygiene Report
##### Stale/Orphaned Image Detection and Cleanup
##### Registry Retention Policy Compliance Reporting
#### Deployment Inventory Report
##### Deployed Version/Environment Inventory Collection
##### Inventory Drift Detection (expected vs. actual deployment state)
#### Unified Vulnerability Dashboard [V]
##### Vulnerability Data Aggregation Across Scanning Tools
##### Unified Risk Scoring and Prioritization View [V]
##### Dashboard Access and Stakeholder Reporting [V]
#### Compliance Evidence Collection Automation [A]
##### Automated Evidence Artifact Collection and Control Tagging [A]
##### Evidence Freshness/Staleness Tracking
##### Evidence Export Pipeline (feeds separately-maintained RMF traceability artifact)
## Model

Model addresses the security of machine learning systems across their full lifecycle, carrying the development-to-deployment discipline established for conventional software into risks that are specific to ML. Threats such as data poisoning, model extraction, adversarial inputs, and membership inference are not covered by a conventional application security program, so this domain treats them directly. Its scope spans scoping and design, data engineering, experimentation, training pipeline security, continuous training, model serving, validation, certification to field, and operational monitoring. Data-engineering and training controls guard the integrity of training data and pipelines through poisoning detection, label and dataset lineage verification, and signed artifacts and AI bills of materials, while several controls inherit provenance and classification decisions from the data pillar rather than redefining them. Serving and validation controls protect the deployed model through input and output validation, extraction and abuse monitoring, jailbreak and prompt-injection testing, adversarial robustness testing, and red teaming. Operational monitoring then tracks model and data drift and sustains registry hygiene, closing the loop back to retraining when the model's behavior moves away from its validated baseline.

### Scoping, Requirements, and Design
#### Data Provenance Verification (inherited from data pillar)
#### Privacy Requirements Definition
##### Privacy Requirement Derivation from Data Classification and Regulatory Scope
##### Differential Privacy/Anonymization Requirement Definition
##### Privacy Requirement Sign-Off and Baseline
#### Data Classification Verification (inherited from data pillar)
#### Model Selection and Justification
##### Model Architecture/Vendor Selection Criteria Definition
##### Model Risk Assessment (supply chain, license, foundation-model provenance)
##### Selection Justification Documentation and Approval
#### Model Provenance and Integrity Verification
##### Model Source/Provenance Validation (pretrained/foundation model origin)
##### Model Artifact Hash/Signature Verification
#### Robustness Requirements Definition
##### Robustness Requirement Derivation from Threat Model and Use Case Criticality
##### Robustness Acceptance Criteria and Testing Scope Definition
#### ML Threat Modeling
##### ML-Specific Threat Taxonomy Adoption (data poisoning, model extraction, adversarial examples, membership inference)
##### Threat Model Creation at Design-Review Gate
##### Threat-Model-Finding-to-Backlog Conversion (tracked remediation items)
### Data Engineering
#### Data Poisoning Prevention and Detection
##### Training Data Source Validation and Trust Boundary Definition
##### Statistical/Anomaly-Based Poisoning Detection
##### Poisoned Sample Quarantine and Retraining Trigger
#### Label Integrity Verification
##### Labeling Source/Pipeline Trust Verification
##### Label Consistency/Anomaly Auditing
#### Training Data Privacy Controls
##### PII Detection and Redaction/Anonymization in Training Data (complements data pillar DLP/classification)
##### Access Control on Raw Training Data Stores
#### Dataset Lineage and Version Control
##### Dataset Versioning and Immutable Snapshotting
##### Lineage Tracking (source-to-training-run traceability)
### Experimentation
#### Secure Experimentation Environment
##### Isolated/Sandboxed Experimentation Compute Provisioning
##### Experimentation Data Access Scoping (least-privilege, non-production data controls)
#### Experiment Tracking and Reproducibility
##### Experiment Metadata/Parameter Tracking
##### Reproducibility Validation (re-run consistency checks)
#### Signed/Hashed Reference Models
##### Reference Model Hashing/Signing at Experiment Checkpoint
##### Reference Model Integrity Verification Before Promotion
#### Training Script and Feature-Engineering IP Protection
##### Access Control and Encryption for Training Scripts/Feature Pipelines
##### Exfiltration Monitoring for Proprietary ML Code/IP
### Development and Continuous Integration
#### Ephemeral, Containerized Training Environments
##### Ephemeral, Containerized Training Runner Provisioning [A]
##### Environment Teardown and Residual-Data Wipe Enforcement
#### Least-Privilege Training Infrastructure Access
##### Training Infrastructure Role/Scope Definition (least privilege)
##### Periodic Training Infrastructure Access Review
#### Training Cluster Network Segmentation and Egress Control
##### Training Cluster Network Isolation/Segmentation
##### Egress Allow-Listing and Data-Exfiltration Monitoring
#### Training Code Static Analysis
##### SAST Tool Integration Into Training Pipeline [A]
##### Rule/Ruleset Tuning and False-Positive Baseline
#### Training Code Secret Scanning
##### Secret Scanning Tool Integration Into Training Pipeline [A]
##### Historical Repository Scan and Remediation
#### ML Dependency Vulnerability Scanning
##### ML Framework/Library Dependency Scanning Integration [A]
##### Dependency Update/Patch Policy Enforcement
#### Model Artifact Malware/Unsafe-Deserialization Scanning
##### Pretrained/Base Model Artifact Scanning (pickle/h5/safetensors unsafe deserialization detection) [A]
##### Scan-Gate Enforcement Before Training/Serving Pipeline Ingestion [A]
#### Training Infrastructure IaC Scanning
##### IaC Scanning Tool Integration for Training Infrastructure [A]
##### Misconfiguration Policy Baseline and Gating
#### Training Pipeline Fuzz Testing
##### Fuzz Testing Tool Integration (data-loader/parser targets) [A]
##### Crash/Finding Triage and Remediation Workflow
#### Training Pipeline API/Interface Testing
##### Pipeline API/Interface Security Test Integration [A]
##### Authentication/Authorization Abuse Testing
#### Training Pipeline Misuse/Abuse Case Testing
##### Misuse/Abuse Case Scenario Definition (Pipeline-Specific)
##### Abuse Case Test Execution and Findings Tracking
#### Signed/Verified Pipeline Definitions
##### Pipeline-as-Code Signing and Verification [A]
##### Unauthorized Pipeline Modification Detection
#### Reproducibility Controls (pinned dependencies, environment hashing)
##### Dependency Pinning Enforcement
##### Environment Hash Verification at Training Run Start
#### Training Artifact Signing
##### Signing Key Management and Infrastructure
##### Automated Training Artifact Signing and Verification Enforcement [A]
#### AI-BOM Generation
##### Automated AI-BOM Generation (training data references, hyperparameters, base-model lineage, dependencies) [A]
##### AI-BOM Storage and Distribution
#### Training Job Audit Logging
##### Training Job Event Capture and Immutable Logging [A]
##### Audit Log Retention and Review Workflow
#### Privileged Config Change Alerting
##### Privileged Training-Config Change Detection Rules [A]
##### Alert Routing and Review Workflow
#### Hyperparameter Change Alerting
##### Hyperparameter Change Detection and Baseline Diffing [A]
##### Unauthorized/Anomalous Hyperparameter Change Alerting
#### Training Credential Secrets Management
##### Short-Lived/Ephemeral Training Credential Issuance [A]
##### Training Secrets Vault Integration (no hardcoded secrets)
### Continuous Training
#### Automated Retraining Pipeline Security Assessments and Patching [A]
##### Scheduled Retraining Pipeline Vulnerability Assessment
##### Automated Patching and Remediation Workflow [A]
#### Retraining Data Integrity Checks
##### Retraining Dataset Content Validation (schema/statistical consistency checks)
##### Retraining Data Poisoning Detection (Statistical/Anomaly-Based)
#### Secure Model Evaluation Environment
##### Isolated Evaluation Environment Provisioning
##### Evaluation Data Access Scoping
#### Continuous Authentication of Feedback/Retraining Data
##### Feedback Submitter Identity/Provenance Authentication
##### Feedback Volume/Rate-Based Skewing Attack Detection
### Model Serving
#### Extraction Abuse Monitoring (serving-layer, model-stealing-specific; complements API abuse protection's general rate limiting)
##### Query Pattern Anomaly Detection (model-stealing/extraction attempts)
##### Rate-Based Extraction Abuse Alerting and Throttling
#### API Abuse Protection (serving-gateway layer, general-purpose; complements extraction abuse monitoring's model-stealing-specific detection)
##### API Rate Limiting and Quota Enforcement
##### Abusive Client Detection and Blocking
#### Third-Party/Foundation Model API Dependency Governance
##### Third-Party Model API Data Governance (sensitive data transmission restrictions, data residency/retention terms)
##### Vendor Model API Credential Management and Rotation
##### Vendor Security Posture Monitoring (SOC 2/attestation review, incident notification requirements)
#### Input Validation
##### Input Schema/Type Validation
##### Adversarial Input Filtering (out-of-bounds/malformed payloads)
#### Output Validation
##### Output Schema/Format Validation
##### Sensitive-Data Leakage Output Scanning
#### Inference-Time PII Handling
##### Input-Side PII Detection and Redaction (Pre-Inference)
##### Inference Log PII Minimization/Retention Controls
#### Content Filtering
##### Harmful/Policy-Violating Content Filtering (Moderation)
##### Filter Bypass/Evasion Testing
#### Model Artifact Encryption and Watermarking
##### Model Artifact Encryption at Rest (complements data pillar default data at rest encryption)
##### Model Watermarking for Provenance/Theft Attribution
#### On-Device Extraction Resistance (secure enclave/TEE)
##### Secure Enclave/TEE Deployment for on-Device Inference
##### Model Weight Extraction Resistance Validation
#### Offline/Air-Gapped Model Integrity Verification
##### Offline Model Package Signing
##### Air-Gapped Integrity Verification at Load Time
#### Rollback/Kill-Switch Mechanism
##### Model Version Rollback Capability (blue-green/canary serving cutover)
##### Kill-Switch Trigger Integration (automated and manual invocation paths)
### Validation and Continuous Delivery
#### Jailbreak Testing
##### Jailbreak Prompt Corpus/Technique Testing [A]
##### Jailbreak Finding Remediation and Guardrail Tuning
#### Prompt Injection Testing
##### Direct/Indirect Prompt Injection Test Suite Execution [A]
##### Injection Finding Remediation and Guardrail Tuning
#### Adversarial Evasion Robustness Testing
##### Adversarial Example Generation and Evasion Testing [A]
##### Robustness Threshold Validation Against Acceptance Criteria
#### Data Poisoning Testing
##### Simulated Poisoning Attack Testing Against Training Pipeline [A]
##### Poisoning Detection Control Validation
#### Out-of-Distribution Robustness Testing
##### OOD Input Test Suite Execution [A]
##### OOD Detection/Rejection Behavior Validation
#### Privacy-Attack Testing
##### Membership Inference Attack Testing [A]
##### Model Inversion/Data Extraction Attack Testing [A]
#### Red Teaming
##### Red Team Exercise Scoping and Scheduling
##### Red Team Finding Remediation Tracking and Validation
#### Model Card Generation
##### Automated Model Card Generation from Validation/Test Artifacts [A]
##### Model Card Review and Publication Workflow
### Continuous Certification to Field (CCTF)
#### Validation Report Review
##### Validation Report Completeness/Accuracy Review
##### Validation Report Sign-Off and Gate Decision
#### Model Card Review
##### Model Card Certification-Gate Review (accuracy, completeness, required disclosures)
##### Model Card Sign-Off for Deployment Gate
#### Red-Team Findings Sign-Off
##### Red-Team Finding Remediation Verification
##### Red-Team Sign-Off and Residual-Risk Acceptance
#### Risk Acceptance and Approval Log
##### Risk Acceptance Decision Capture and Approval Routing
##### Risk Acceptance Log Audit Trail Maintenance
#### Deployment Risk Threshold Evaluation
##### Risk Scoring Model Definition (aggregate findings-to-score)
##### Automated Go/No-Go Gate Enforcement [A]
#### Rollback/Kill-Switch Readiness Check
##### Rollback/Kill-Switch Mechanism Validation [A]
##### Rollback Readiness Sign-Off (pre-deployment gate)
#### Model Registration and Inventory Logging
##### Model Registration in Authoritative Inventory
##### Inventory Record Enrichment (ownership, criticality, data classification)
### Operations and Continuous Monitoring
#### Model Drift Detection and Alerting [A]
##### Model Performance/Output Drift Monitoring
##### Drift Threshold Alerting and Retraining Trigger
##### Model Health/Performance Dashboard (drift trends, retraining triggers, registry status) [V]
#### Data Drift Detection and Alerting [A]
##### Input Data Distribution Drift Monitoring
##### Drift Threshold Alerting and Investigation Workflow
#### Retraining Pipeline Integrity Verification
##### Retraining Pipeline Configuration Integrity Check
##### Unauthorized Retraining Pipeline Change Detection
#### Production Abuse Monitoring (SOC-side layer; aggregates/escalates findings from serving-layer abuse controls)
##### Production Query/Usage Pattern Abuse Monitoring
##### Abuse Finding Escalation and Response Workflow
#### Canary Prompt Testing
##### Canary Prompt Suite Execution Against Production Model
##### Canary Test Failure Alerting and Rollback Trigger
#### Trusted Model Registry Source Validation
##### Model Registry Source Validation (models pulled only from approved registry)
##### Non-Trusted Model Source Usage Detection and Alerting
#### Model Registry Hygiene Report
##### Stale/Orphaned Model Version Detection and Cleanup
##### Registry Retention Policy Compliance Reporting
## Data

Data ensures that sensitive information is protected at rest, in transit, and in use, and it is the asset every other Protect domain ultimately exists to defend. Because identity, endpoint, network, application, and model controls all serve in the end to prevent unauthorized access to or disclosure of information, the integrity of this domain underwrites the rest of the pillar. Its scope covers three areas: data awareness and classification, data encryption, and cryptographic management. Awareness work establishes discovery, labeling, and classification, along with provenance and lineage verification, data loss prevention, data rights management, and media protection. Encryption applies classification-tied, transport, and at-rest protection and records the customer-managed-key decisions that determine who controls the keys. Cryptographic management then provides the supporting infrastructure, including FIPS-validated modules, key and certificate lifecycle automation, hardware security modules, and secrets vault access, hardening, and monitoring, all governed by a key management plan.

### Data Awareness and Classification
#### Data Discovery, Labeling, and Classification
##### Data Discovery and Classification
##### Database Classification and Integration
#### Data Provenance and Lineage Verification
##### Data Source/Origin Tracking (chain of custody for ingested data)
##### Provenance Metadata Capture and Immutable Logging
##### Provenance Verification at Consumption/Use Points
#### Database and Storage Threat Detection
##### Threat Detection Tool Deployment for Data Services
##### Anomalous Query/Access Pattern Alerting
##### Threat Finding Investigation Workflow
#### Data Loss Prevention (DLP) and Monitoring
##### DLP Policy/Rule Definition (exfiltration pattern detection)
##### Insider Risk Behavioral Analytics (anomalous access/exfiltration risk scoring) (data-centric exfiltration-risk layer; complements detect pillar's enterprise UEBA/insider-threat detection)
##### Monitoring and Response Configuration
##### Data Security Posture Dashboard (classification coverage, DLP incidents, encryption compliance) [V]
#### Data Rights Management (DRM)
##### DRM Policy Classification Mapping (which data classes require DRM protection)
##### Persistent Access Control/Encryption Binding (protection travels with the file)
##### DRM Revocation and Expiration Enforcement
#### Media Protection Policy and Procedures
##### Media Marking and Labeling Procedures
##### Removable Media Handling and Transport Controls
##### Media Sanitization and Destruction Procedures
#### Data Management Plan (DMP)
##### DMP Development and Authoring
##### DMP Review and Approval
##### DMP Periodic Review and Revision
### Data Encryption
#### Classification-Tied Document/Field-Level Encryption
##### Classification-Label-to-Encryption-Policy Mapping (automatic encryption keyed to assigned classification, no persistent rights/revocation)
##### Document/Field-Level Encryption Enforcement at Creation/Ingestion
##### Encryption Compliance Scanning (documents match required classification-tier encryption) [A]
#### TLS Encryption Enforcement
##### Minimum TLS Version/Cipher Suite Enforcement Policy
##### TLS Certificate Deployment Across Data Services
##### Non-TLS Connection Detection and Blocking [A]
#### Secure File Transfer and Management Protocols
##### SFTP/FTPS/HTTPS Enforcement (plaintext FTP/Telnet/TFTP disabling)
##### SSH/RDP Hardening for Remote Management Access
##### File Transfer Audit Logging
#### Default Data at Rest Encryption
##### Encryption for VMs and Storage
##### Confidential Computing and Column Level Encryption
##### Encryption Compliance Monitoring and Enforcement [A]
#### Encryption Key Ownership and Control (customer-managed-key adoption decision; complements cryptographic management's key infrastructure)
##### Customer-Managed-Key Adoption Decision and Requirements Definition (which workloads/data classes require CMK vs. platform-managed keys)
##### Data Classification-to-Key-Ownership-Tier Mapping (mandatory CMK vs. platform-managed by classification tier)
### Cryptographic Management
#### FIPS 140 / Approved Cryptographic Module Baseline
##### FIPS 140-Validated Module Selection and Inventory
##### Approved Cryptographic Algorithm/Protocol Baseline Enforcement (data at rest, in transit, key management)
##### Non-Compliant Cryptographic Usage Detection and Remediation [A]
#### Key Management Policies and Infrastructure
##### Centralized Key Management Infrastructure
##### Vault Service Tier Selection
#### HSM and Hardware Root-of-Trust Management
##### HSM Deployment and Provisioning
##### Hardware Root-of-Trust Key Generation and Attestation
##### HSM Access Control and Audit Logging
#### Key Lifecycle Automation [A]
##### Automated Key Rotation [A]
##### Key Hierarchy and BYOK
##### CMK Provisioning and Configuration
##### Key Escrow and Recovery Procedures
#### Key Access Separation of Duties
##### Separation of Duties Enforcement
##### Key Access Monitoring
#### Certificate Policies and Integration
##### Certificate Management Infrastructure
##### Certificate Authorities Integration
#### Automated Certificate Renewal [A]
##### Automated Renewal Configuration [A]
##### Automatic Certificate Binding [A]
#### Certificate Lifecycle and Revocation
##### Certificate Monitoring and Alerting
##### Certificate Inventory and Dashboard Maintenance [V]
##### Revocation Procedures
#### Secrets Vault Access Controls
##### Secrets Vault Access Policy Configuration
##### Secrets Vault Workload Identity and JIT Access
#### Secrets Vault Network Security Hardening
##### Secrets Vault Private Endpoint and Firewall
##### Public Network Access Disablement (private-only enforcement)
#### Secrets Vault Protection and Monitoring
##### Secrets Vault Deletion Protection (recovery window, anti-purge safeguard)
##### Secrets Vault Monitoring and Threat Detection (vault-infrastructure layer; complements identity pillar secrets consumption/rotation monitoring)
#### Key Management Plan (KMP)
##### KMP Development and Authoring
##### KMP Review and Approval
##### KMP Periodic Review and Revision
