Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Protect

Protect covers the technical controls and security architecture that defend a program's cloud, on-premises, and cyber-physical systems and the data they hold. It is aligned with the DoW zero trust strategy, so its operating assumption is that no user, device, workload, or network location is trusted by default and that every access is verified. The pillar is organized into six domains that together span the full technical surface a zero trust architecture must defend: identity, endpoint, network, application, model, and data. Identity anchors the others by establishing who and what may act, while endpoint and network secure the platforms those actors use and the paths between them. Application and model extend the same development-to-deployment discipline to conventional software and to machine learning systems, and data is the asset the remaining domains ultimately exist to safeguard. Within the FSSDF, Protect is where preventive design decisions are made before the operate and manage pillars watch over and govern them.

## Identity

Identity establishes and verifies the digital identities of the people, workloads, and devices that operate across the program's environment, and it treats that verification as a security perimeter rather than a routine administrative function. Attackers frequently pursue identity as the shortest path to compromise, so the domain invests in proofing, credentialing, and continuous validation rather than a single authentication event. Its scope runs across four areas: the identity platform and its management, protection for human users, protection for non-person entities such as workloads and service accounts, and privileged access management. Person-entity controls span phishing-resistant authenticators, single sign-on, and adaptive, risk-based, and continuous authentication, while non-person controls address cloud workload identities, service accounts, and the detection and protection of secrets. Privileged access management adds just-in-time elevation, emergency access, and governed third-party support paths for the accounts that carry the most risk. The domain also reaches into physical and logical access convergence and OT and legacy device identity, so that identity assurance holds consistently across cyber-physical as well as conventional systems.

### Identity Platform and Management

Identity Platform and Management establishes the authoritative foundation every other identity control depends on: proofing and enrolling identities against an authoritative source, extending that trust to externally issued PKI credentials, and consolidating both onto a centralized, protected platform. From there it treats identity as a continuous obligation rather than a one-time provisioning event — synchronizing and deprovisioning against the authoritative source, remediating orphaned and duplicate accounts, managing and right-sizing entitlements through governed workflows, recertifying that access through periodic reviews, and converging physical and logical access — all governed by the Account Management Plan (AMP).

#### Identity Proofing and Enrollment

- **Description:** Identity Proofing and Enrollment establishes trustworthy identity at the moment a person or entity first enters the program, before any credential is issued or access is granted. It calibrates the required rigor of proofing to the sensitivity of what the identity will reach, verifies the subject through a sponsor or nomination and corroborating evidence, and binds the vetted identity to the program's authoritative source of record. Because trust decays as circumstances change, it also defines the conditions that force re-proofing so that assurance established at enrollment does not silently expire.
- **NIST Control Mapping:** IA-12 (full), IA-12(2) (partial), IA-12(3) (partial), IA-4 (partial), AC-2(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** Align IAL determinations with NIST SP 800-63A digital identity guidelines, which define the IAL1/IAL2/IAL3 assurance levels referenced by this outcome's activities. IA-12(2) (Identity Evidence) and IA-12(3) (Identity Evidence Validation and Verification) are cited as partial because they cover specifically the identity-evidence collection and validation steps of the Sponsor/Nomination and Identity Verification activity, while IA-12 (full) reflects the outcome's overall satisfaction of the base proofing-and-verification requirement. IA-4 is mapped as partial rather than full because it covers only the identifier-assignment portion of this outcome (Binding to Authoritative Source). AC-2(1) (Automated System Account Management) is mapped as partial because this outcome's Provisioning-on-Enrollment Automation activity automates creation and enabling of the subject's baseline account the moment enrollment completes; the broader account lifecycle — ongoing data-quality and deprovisioning hygiene, day-to-day entitlement management, and periodic recertification — is owned respectively by Account Lifecycle and Identity Data Quality, Identities and Entitlements Lifecycle, and Access Reviews. Cyber-Physical System (OT/ICS) is intentionally excluded from Deployment Type because OT and legacy device identity is addressed separately by OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection, which relies on network- and gateway-based device verification rather than this outcome's human proofing and enrollment process. A Low-impact baseline may tailor IA-12(2)/IA-12(3) out per program-specific AO tailoring under the Control Mapping Methodology; this outcome's High Security Impact rating assumes a Moderate/High baseline where they apply.

##### Identity Assurance Level Determination

- **Description:** Determine the identity assurance level required for each identity (e.g. IAL1, IAL2, or IAL3) according to the sensitivity of the resources it will be permitted to access, and document the determination criteria in the AMP.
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
- **Supplemental Guidance:** This activity carries the outcome's AC-2(6) and AC-6 (partial) mappings and covers the human and effective-permissions analysis layer; it complements the non-person least-privilege activities Cloud Workload Identity Permissions and Service Account Least Privilege, which right-size the equivalent permissions for workloads and service accounts. In an Air-Gapped/Isolated deployment, only the on-premises effective-permissions analysis applies; the CIEM sub-scope does not, since there is no cloud infrastructure to generate cloud entitlements to analyze.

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

#### Account Management Plan (AMP)

- **Description:** The Account Management Plan (AMP) is the governing plan-type deliverable for the entire Identity Platform and Management capability, consolidating the determinations, criteria, and procedures produced across its outcomes into a single authoritative document. It is the concrete artifact that operationalizes the program's account-management policy and procedures, giving proofing, credentialing, lifecycle, and access-review activities one referenceable source rather than leaving their governing decisions scattered across separate outcomes.
- **NIST Control Mapping:** AC-1 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** Moderate
- **Supplemental Guidance:** The AMP is the single document into which earlier capability determinations consolidate rather than a plan authored in isolation: Identity Assurance Level Determination and Re-Proofing Triggers (Identity Proofing and Enrollment) each record their criteria "in the AMP," and Access Review Scope and Objectives (Access Reviews) documents its scope there as well. AC-1 is mapped partial because this outcome operationalizes the account-management slice of the access-control policy-and-procedures requirement; the broader AC-family policy is satisfied across other domains and the program's governance outcomes. AC-1 has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.

##### AMP Development and Authoring

- **Description:** Author the Account Management Plan, consolidating the assurance-level criteria, re-proofing triggers, access-review scope, and account-lifecycle procedures produced across the capability's outcomes into a single governing document.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is where the criteria produced by Identity Assurance Level Determination and Re-Proofing Triggers (Identity Proofing and Enrollment) and Access Review Scope and Objectives (Access Reviews) are captured; it is authored once those determinations exist and depends on them rather than defining them from scratch. Its One-Time issuance is thereafter kept current by AMP Periodic Review and Revision.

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
- **Supplemental Guidance:** This activity supersedes the One-Time issuance produced by AMP Development and Authoring, keeping the plan current as the determinations it consolidates change over time.

### User Identity Protection
#### User Authentication Controls
##### Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2)
##### Assurance-Level-to-Resource-Sensitivity Mapping
##### Derived/Mobile Credentials
##### Fallback/Step-Up Authenticator Policy
##### Password Security
##### OT/Legacy Authentication Compensating Controls
#### Credential Management (person entities)
##### PIV/CAC Credential Issuance
##### Credential Revocation and Renewal
##### PIV-Denied and Degraded-Connectivity Fallback
##### Credential Status Checking (OCSP/CRL)
#### Single Sign on (SSO)
##### SSO Planning
##### SSO Configuration
#### Non-Privileged Access Control
##### Default Permissions
##### Platform-Defined Non-Privileged Roles
##### Custom Non-Privileged Roles
##### Non-Privileged Group Access Control (GBAC) Baseline
#### Adaptive, Risk-Based Access Control
##### Adaptive, Risk-Based Access Tool Deployment
##### Adaptive, Risk-Based Access Policy Definition
#### Continuous Authentication
##### Session Risk Scoring
##### Step-Up Re-Authentication Triggers
##### Session/Token Revocation on Risk Change
##### Session and Token Lifetime Policy
### Non-Person Entity Identity Protection
#### Cloud Workload Identities
##### Cloud Workload Identity Selection
##### Cloud Workload Identity Permissions
##### Cloud Workload Identity Code Authentication Integration
##### Native/Local Credential Elimination
#### Application and Service Account Identities
##### Service Account Creation
##### Service Account Least Privilege
##### Certificate-Based Credentials
##### Client Secret Fallback
##### Service Account Code Authentication Integration
#### Server and Services Authentication
##### TLS Authentication for Services
##### Client Application Certificate Trust
##### Mutual TLS
#### Secrets and Credentials Detection
##### Agentless Scanning [A]
##### Secrets Exposure Monitoring (non-code surfaces)
#### Secrets and Credentials Protection
##### NPE Credential Vault Integration
##### Automated Secret Rotation [A]
##### Developer Workflow for Secrets
##### Secrets Continuous Monitoring (secrets-consumption/rotation layer; complements data pillar vault-infrastructure monitoring)
#### OT/Legacy Device Identity Controls
##### Default Credential Remediation
##### Network-Based Device Identity Verification
##### Gateway-Based Credential Proxying
##### Constrained-Device Certificate Lifecycle Management
##### Credential Rotation via Maintenance Windows
### Privileged Access Management
#### Privileged Access Control
##### Platform-Defined Privileged Roles
##### Custom Privileged Roles
##### Privileged Group Access Control (GBAC) Baseline
#### Just in Time Access
##### Privileged Access Management Tool Deployment
##### Time-Bound Role Eligibility Configuration
##### Activation Workflows
##### Automatic Expiration [A]
#### OT/Legacy Scheduled Maintenance-Window Access
##### Maintenance Window Scheduling and Change Coordination
##### Window-Bound Access Request and Approval
##### Time-Bound Account Enablement and Automatic Disablement [A]
##### Maintenance Session Monitoring and Recording
##### Window Extension and Escalation Process
##### Post-Maintenance Access Review and Audit
#### Emergency Access
##### Emergency Access Account Creation
##### Emergency Account Authentication Protections
##### Adaptive Access Restrictions
##### Emergency Account Monitoring and Alerting
##### Emergency Account Testing and Maintenance Procedures
#### Access Process for Third-Party Support
##### Vendor Support Access Approval
##### Vendor Support Approval Workflows
##### Vendor Support Access Monitoring and Audit Logging
## Endpoint

Endpoint secures the physical and virtual compute surfaces where identity assertions are exercised and where intrusions most often begin. The domain treats every managed device, image, and platform service as an asset that must be discovered, hardened, monitored, and eventually retired under control. Its scope moves through the asset lifecycle: inventory and discovery, secure provisioning and change control, baseline configuration standards, ongoing policy orchestration, and endpoint protection, detection, and response. Baseline work establishes secure compute, storage, platform-service, and OT and legacy device configurations, and the monitoring capabilities detect drift away from those baselines and drive remediation. Endpoint protection and endpoint detection and response provide the active defenses on the device itself, including behavioral anti-malware, host firewalls, EDR and XDR, and device isolation. Vulnerability and patch management, together with compensating controls for unpatchable and legacy assets, close the gap where a device cannot be brought fully to standard.

### Asset Management
#### Asset Inventory and Discovery
##### Endpoint Inventory
##### Endpoint Discovery
##### Endpoint Asset Inventory Dashboard (coverage, drift, unmanaged devices) [V]
#### OT/Legacy Passive Protocol-Aware Discovery
##### Passive Sensor/Tap Deployment
##### Industrial Protocol-Aware Asset Fingerprinting
##### Passive Discovery-to-Inventory Reconciliation
##### Discovery Coverage Validation Across OT Segments/Conduits
#### Resource Tagging and Ownership Strategy
##### Resource Organization
##### Tagging Framework
##### Tagging Enforcement
#### Security Team Visibility
##### Security Organization Permissions
##### Operational Security Integration
### Asset Lifecycle
#### Secure Resource Provisioning
##### Secure-By-Default Provisioning
##### Provisioning Approval Workflows
#### Asset Lifecycle Change Control
##### Change Approval Workflow
##### Change Risk Assessment
##### Post-Change Configuration Validation
##### Emergency Change Process
#### Resource Decommissioning Governance
##### Secure Decommissioning Procedures
##### Orphaned Resource Detection
#### Configuration Management Plan (CMP)
##### CMP Development and Authoring
##### CMP Review and Approval
##### CMP Periodic Review and Revision
### Baseline Configuration Standards
#### Secure Configurations
##### Architecture Frameworks
##### Configuration Frameworks
##### Cloud Landing Zones
##### Infrastructure-as-Code (IaC) Templates
#### Secure Compute Baselines
##### Virtual Desktop Golden Image
##### Virtual Machine Golden Images
##### Container Golden Images
##### Container Orchestration Secure Baselines
#### Secure Storage Baselines
##### Cloud Storage Secure Baselines
##### Cloud Database Secure Baselines
#### Secure Platform Services and Application Baselines
##### Cloud Platform Services Secure Baselines
##### Secure Application Baselines
#### Secure OT/Legacy Device Baselines
##### OT/ICS Vendor Hardening Guide Adoption
##### Compensating Control Baseline Definition (non-agentable devices)
##### Firmware Version and Patch-Level Baseline Tracking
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
