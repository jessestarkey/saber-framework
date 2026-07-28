Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Protect

Protect covers the technical controls and security architecture that defend a program's cloud, on-premises, and cyber-physical systems and the data they hold. It is aligned with the DoW zero trust strategy, so its operating assumption is that no user, device, workload, or network location is trusted by default and that every access is verified. The pillar is organized into six domains that together span the full technical surface a zero trust architecture must defend: identity, endpoint, network, application, model, and data. Identity anchors the others by establishing who and what may act, while endpoint and network secure the platforms those actors use and the paths between them. Application and model extend the same development-to-deployment discipline to conventional software and to machine learning systems, and data is the asset the remaining domains ultimately exist to safeguard. Within the FSSDF, Protect is where preventive design decisions are made before the operate and manage pillars watch over and govern them.

## Identity

Identity establishes and verifies the digital identities of the people, workloads, and devices that operate across the program's environment, and it treats that verification as a security perimeter rather than a routine administrative function. Attackers frequently pursue identity as the shortest path to compromise, so the domain invests in proofing, credentialing, and continuous validation rather than a single authentication event. Its scope runs across five areas: the identity platform and its management, protection for human users, protection for non-person entities such as workloads and service accounts, privileged access management, and the account management planning that ties the other four together. Person-entity controls span phishing-resistant authenticators, single sign-on, and adaptive, risk-based, and continuous authentication, while non-person controls address cloud workload identities, service accounts, and the detection and protection of secrets. Privileged access management adds just-in-time elevation, emergency access, and governed third-party support paths for the accounts that carry the most risk. The domain also reaches into physical and logical access convergence and OT and legacy device identity, so that identity assurance holds consistently across cyber-physical as well as conventional systems. Account management planning closes the domain by consolidating the proofing, credentialing, lifecycle, elevation, and access-review determinations the other four areas produce into the Account Management Plan (AMP), the single authoritative document each of them defers to.

### Identity Platform and Management

Identity Platform and Management establishes the authoritative foundation every other identity control depends on: proofing and enrolling identities against an authoritative source, extending that trust to externally issued PKI credentials, and consolidating both onto a centralized, protected platform. From there it treats identity as a continuous obligation rather than a one-time provisioning event: synchronizing and deprovisioning against the authoritative source, remediating orphaned and duplicate accounts, managing and right-sizing entitlements through governed workflows, recertifying that access through periodic reviews, and converging physical and logical access. The determinations these outcomes produce feed into the domain's Account Management Plan (AMP), governed separately as its own capability alongside the determinations the other Identity capabilities contribute.

#### Identity Proofing and Enrollment

- **Description:** Identity Proofing and Enrollment establishes trustworthy identity at the moment a person or entity first enters the program, before any credential is issued or access is granted. It calibrates the required rigor of proofing to the sensitivity of what the identity will reach, verifies the subject through a sponsor or nomination and corroborating evidence, and binds the vetted identity to the program's authoritative source of record. Because trust decays as circumstances change, it also defines the conditions that force re-proofing so that assurance established at enrollment does not silently expire.
- **NIST Control Mapping:** IA-12 (full), IA-12(2) (partial), IA-12(3) (partial), IA-4 (partial), AC-2(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** Align IAL determinations with NIST SP 800-63A digital identity guidelines, which define the IAL1/IAL2/IAL3 assurance levels referenced by this outcome's activities. IA-12(2) and IA-12(3) narrow to the identity-evidence collection and validation steps of the Sponsor/Nomination and Identity Verification activity, so both are partial, whereas IA-12 (full) reflects the outcome's overall satisfaction of the base proofing-and-verification requirement. Only the identifier-assignment portion of this outcome, Binding to Authoritative Source, exercises IA-4, so that control is mapped partial rather than full. AC-2(1) is likewise partial: this outcome's Provisioning-on-Enrollment Automation activity automates creation and enabling of the subject's baseline account the moment enrollment completes, but the broader account lifecycle (ongoing data-quality and deprovisioning hygiene, day-to-day entitlement management, and periodic recertification) is owned respectively by Account Lifecycle and Identity Data Quality, Identities and Entitlements Lifecycle, and Access Reviews. Deployment Type omits Cyber-Physical System (OT/ICS) because OT and legacy device identity is addressed separately by OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection, which verifies devices at the network and gateway rather than through this outcome's human proofing and enrollment process. A Low-impact baseline may tailor IA-12(2)/IA-12(3) out per program-specific AO tailoring under the Control Mapping Methodology; this outcome's High Security Impact rating assumes a Moderate/High baseline where they apply.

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

- **Description:** Automatically create and enable a subject's baseline account and access the moment enrollment (assurance determination, verification, and binding) completes, without waiting on manual account setup.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** On the joiner side this mirrors Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality): binding completing here triggers baseline account creation the same way a recorded termination there triggers automated removal. It provisions baseline access only; entitlements beyond that baseline are assigned through Identities and Entitlements Lifecycle and subsequently recertified by Access Reviews.

##### Re-Proofing Triggers

- **Description:** Define the events and time-based conditions (such as role change, elevation of access sensitivity, or credential lifecycle milestones) that trigger re-proofing of an identity, and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Rated Level 1 (Mandatory) rather than Level 2 because sustained assurance is treated as inseparable from the initial proofing decision this outcome is rated High for; downgrade to Level 2 if a specific program's AO accepts static, one-time proofing without periodic re-verification. This activity defines trigger conditions only; when a trigger fires, re-proofing is executed by re-running Identity Assurance Level Determination, Sponsor/Nomination and Identity Verification, and Binding to Authoritative Source rather than through a separate execution activity.

#### External PKI Trust and Sponsorship

- **Description:** External PKI Trust and Sponsorship extends the program's identity perimeter to people and credentials issued outside its own boundary, most commonly PIV/CAC and partner-agency certificates minted by a PKI the program does not operate. It establishes which external certificate authorities are trusted and how their credentials are validated and revocation-checked, then governs the process by which an external subject is admitted under a local sponsor, bound to a local identity record, mapped to constrained access, and reviewed and revoked as the relationship changes. The outcome exists so that trust in an externally issued credential is a deliberate, bounded decision rather than an implicit consequence of interoperability.
- **NIST Control Mapping:** IA-8 (full), IA-8(1) (partial), IA-5(2) (partial), AC-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** IA-8(1) covers specifically the PIV/CAC federation case named in this outcome's description and is therefore partial, while IA-8 (full) reflects the outcome's broader satisfaction of non-organizational-user authentication across both PIV and non-PIV partner-agency credentials. This outcome handles only the external-issuer side of PKI-based authentication (trust-chain construction to an external anchor and revocation checking against external OCSP/CRL infrastructure), so IA-5(2) is partial; the internally issued PIV/CAC side of the same control is addressed by Credential Status Checking (OCSP/CRL) under Credential Management (person entities). Only the external-user slice of account management lives here, and no AC-2 enhancement maps specifically to sponsored external-user accounts, leaving AC-2 partial and cited at the base level; the general account lifecycle and recertification machinery is owned by Account Lifecycle and Identity Data Quality and Access Reviews. Deployment Type omits Air-Gapped/Isolated, which has no external network relationship for federation trust to operate over, and Cyber-Physical System (OT/ICS), since this outcome governs external human users rather than device identity, which OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection handles.

##### External PKI Trust Chain Management

- **Description:** Establish and maintain the set of trusted external certificate authorities and cross-certification paths (such as the Federal PKI bridge or partner-agency roots) against which externally issued credentials are validated.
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
- **Supplemental Guidance:** For internally issued PIV/CAC, Credential Status Checking (OCSP/CRL) under Credential Management (person entities) performs the equivalent revocation check; this activity does the same for externally issued credentials, the two differing only in whose revocation infrastructure is queried.

##### External User Sponsorship and Local Identity Binding

- **Description:** Require an authorized local sponsor to vouch for each external user and bind the externally authenticated identity to a local identity record in the program's identity platform.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Rather than proofing the subject from scratch, this activity accepts the external issuer's proofing under local sponsorship and binds the result to the authoritative source of record, applying the pattern of Sponsor/Nomination and Identity Verification and Binding to Authoritative Source under Identity Proofing and Enrollment to externally issued identities.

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

- **Description:** Centralized Identity Platform selects and adopts the platform that becomes the domain's single consolidated identity system of record, replacing fragmented, directory-by-directory identity stores. It then defines how identities, tenants, and administrative boundaries are organized and segmented within that platform, so that scale, delegated administration, and blast-radius containment are designed in from the outset rather than retrofitted. Every downstream authentication, entitlement, and lifecycle control in this capability builds on the platform and structure this outcome establishes.
- **NIST Control Mapping:** IA-2 (full), AC-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** IA-2 is mapped at the base-control level as the platform's core purpose: identifying and authenticating organizational users. The multi-factor and authenticator-strength enhancements (IA-2(1), IA-2(2), and related) are tailored downstream under User Authentication Controls rather than at platform stand-up. AC-2 is partial because this outcome provides the platform on which accounts live, not the account lifecycle itself: creation happens at Identity Proofing and Enrollment (Provisioning-on-Enrollment Automation), day-to-day entitlement management is owned by Identities and Entitlements Lifecycle, data-quality and deprovisioning mechanics by Account Lifecycle and Identity Data Quality, and periodic recertification by Access Reviews.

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

- **Description:** Identity Platform Protection defends the centralized identity platform itself once it has been stood up, treating the platform as a high-value asset that is now the single point every downstream identity control depends on. It deploys identity threat detection and protection tooling to watch the platform for compromise, governs which external OAuth and SaaS applications may obtain delegated access to organizational identities and data, discovers and assesses the posture of the SaaS applications organizational identities actually use, and hardens the platform's own configuration against a recognized secure-configuration baseline. Because a compromise of the identity platform undermines every authentication, entitlement, and lifecycle control built on it, this outcome is where the platform stops being merely provisioned and becomes actively defended.
- **NIST Control Mapping:** SI-4(2) (partial), AC-3 (partial), CM-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** Identity Platform Protection Tool Deployment implements automated, real-time analysis of identity-platform activity for compromise indicators, which is why the mapping cites SI-4(2) rather than the SI-4 base control; like that base control it is partial, covering only the identity-platform slice of the program-wide system-monitoring requirement that is otherwise satisfied across the endpoint, network, and application domains. CM-6 remains at the base-control level and partial because Identity Platform Protection Tool Hardening applies a configuration baseline manually (Cross-Cutting Discipline: None) rather than through the automated management, application, and verification CM-6(1) requires, and because it reaches only the identity-platform slice of the program-wide configuration-settings control. Only the application-consent slice of access enforcement lives here, and no AC-3 enhancement maps specifically to consent-grant governance, so AC-3 is partial. Air-Gapped/Isolated appears at the outcome level because Identity Platform Protection Tool Deployment and Identity Platform Protection Tool Hardening both apply inside an isolated enclave; the Application Consent Control and SaaS Application Discovery and Security Posture Management (CASB) activities do not, each presuming a relationship with external internet-hosted applications that an isolated enclave has none of. A program deploying this outcome into an isolated enclave would run the tool-deployment and hardening activities only.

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

##### SaaS Application Discovery and Security Posture Management (CASB)

- **Description:** Deploy a cloud access security broker to discover which sanctioned and unsanctioned SaaS applications organizational identities are actually signing in to and moving data through, and to assess and drive remediation of the security posture of the SaaS tenants the program depends on.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity opens no independent control citation, extending the outcome's existing SI-4(2) (partial) claim onto the SaaS surface: the broker's continuous, automated analysis of which applications organizational identities reach and what data moves through them is the same identity-activity monitoring that claim already describes, applied one hop outward from the platform itself. It deliberately does not extend the outcome's CM-6 (partial) claim, which is scoped to the configuration baseline Identity Platform Protection Tool Hardening applies to the program's own platform; a posture finding raised against a third-party SaaS tenant is surfaced for remediation rather than a setting the program manages under its own baseline. It is distinct from Application Consent Control, which decides what may be granted delegated access at the consent gate, where this activity finds what is already in use, sanctioned or not, and judges how securely each tenant is configured; it is likewise distinct from Shadow IT and Unsanctioned Cloud Resource Discovery (External Attack Surface Management, Network and Environment), which finds unsanctioned infrastructure from an outside-in, attacker's position, where this activity discovers SaaS usage from the identity and traffic telemetry of the program's own users. Like Application Consent Control it does not apply in an Air-Gapped/Isolated deployment even though the outcome as a whole is listed for that Deployment Type, an isolated enclave having no SaaS relationships to discover or assess. It is tagged Automate because the broker enumerates application usage and evaluates tenant configuration continuously, replacing a manual survey of what users have signed up for, and it is Level 3 because the mandatory platform-protection obligations are met by the sibling deployment and hardening activities while SaaS posture management extends that protection beyond the identity platform's own boundary.

##### Identity Platform Protection Tool Hardening

- **Description:** Harden the identity platform's own configuration (authentication and token policies, administrative role assignments, legacy-protocol disablement, and tenant security defaults) against a recognized secure-configuration baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity delivers the platform hardening that Identity Platform Adoption (Centralized Identity Platform) explicitly defers to this outcome: adoption stands the platform up, and the hardening of its configuration is performed here.

#### Identities and Entitlements Lifecycle

- **Description:** Identities and Entitlements Lifecycle governs, on an ongoing basis, what identities are entitled to across the environment: the day-to-day management of the entitlements themselves, the workflows through which they are requested, approved, and changed over time, and the continuous right-sizing of the effective permissions those entitlements confer. It bundles permissions into governable units, routes their assignment and modification through accountable approval, and analyzes granted access to enforce least privilege as roles and needs evolve. Where the platform establishes that accounts can exist, this outcome manages what those accounts are allowed to do throughout their working life.
- **NIST Control Mapping:** AC-2 (partial), AC-2(6) (partial), AC-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** This outcome owns the entitlement-management and workflow slice of account management, so AC-2 is partial; account creation lives with Centralized Identity Platform, and the account lifecycle and data-quality mechanics live with Account Lifecycle and Identity Data Quality. AC-2(6) is cited specifically for the Permissions Management activity's continuous, automated analysis and right-sizing of effective permissions (CIEM), a scope distinct from the standing entitlement-catalog and workflow slice the base AC-2 citation covers. The ongoing, day-to-day management and workflow layer for entitlements sits here; the periodic audit and recertification of those same entitlements is a separate layer owned by the Access Reviews outcome, which builds on the standing state this outcome maintains rather than duplicating it. Entitlement Management and Entitlement Lifecycle Workflows both apply fully in an isolated enclave, so Air-Gapped/Isolated is listed; only Permissions Management's CIEM sub-scope falls away there, since an isolated enclave has no cloud infrastructure to generate cloud entitlements for. Its effective-permissions analysis of on-premises accounts still applies.

##### Entitlement Management

- **Description:** Establish and maintain the catalog of entitlements (access packages, resource roles, and group memberships) that identities can hold, bundling raw permissions into governable, assignable units.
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
- **Supplemental Guidance:** Covering the human and effective-permissions analysis layer, this activity is what carries the outcome's AC-2(6) and AC-6 (partial) mappings; it complements the non-person least-privilege activities Cloud Workload Identity Permissions, Service Account Least Privilege, and Agent Tool/API Access Scoping (AI Agent Identities), which right-size the equivalent permissions for workloads, service accounts, and AI agent identities. The AC-2(6) (partial) share is tracked jointly with Just in Time Access and OT/Legacy Scheduled Maintenance-Window Access (Privileged Access Management), which satisfy the same control's dynamic, time-bound privilege dimension through role activation and window-bound account enablement rather than continuous permission right-sizing. In an Air-Gapped/Isolated deployment only the on-premises effective-permissions analysis applies; the CIEM sub-scope does not, there being no cloud infrastructure to generate cloud entitlements to analyze.

#### Account Lifecycle and Identity Data Quality

- **Description:** Account Lifecycle and Identity Data Quality keeps identity records accurate and accounts correctly lifecycled after the initial enrollment that Identity Proofing and Enrollment performs, treating stale, orphaned, and duplicated identity data as a standing security exposure rather than a housekeeping concern. It continuously synchronizes accounts against the authoritative source, automatically deprovisions access when a person is terminated, and hunts down and remediates the orphaned, dormant, and duplicate accounts that accumulate as an environment ages. A posture dashboard surfaces the resulting data-quality and lifecycle signals so that drift is visible and actionable rather than latent.
- **NIST Control Mapping:** AC-2(1) (partial), AC-2(3) (partial), IA-4 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** Because Authoritative Source Synchronization performs continuous, automated synchronization of account attributes against the authoritative source, the mapping cites AC-2(1) rather than the AC-2 base control; it stays partial, since this outcome owns only the data-quality and lifecycle-hygiene slice of account management, while account creation lives with Identity Proofing and Enrollment (Provisioning-on-Enrollment Automation), day-to-day entitlement management with Identities and Entitlements Lifecycle, and periodic recertification with Access Reviews. AC-2(3) is partial because automated disabling of accounts runs here for two distinct triggers (termination and inactivity/orphaning), yet the enhancement's full satisfaction also depends on the entitlement-and-access-monitoring machinery owned by the sibling outcomes above, which surfaces some of the inactivity and anomaly signals this activity acts on. IA-4 is likewise partial, owning only the duplicate-identity slice: detecting and reconciling multiple identifiers that resolve to one subject. Its initial identifier-assignment and binding slice belongs to Identity Proofing and Enrollment (Binding to Authoritative Source), so the two outcomes together satisfy the control.

##### Authoritative Source Synchronization

- **Description:** Continuously synchronize identity records and account attributes against the program's authoritative system of record so that every account reflects the current state of its subject after enrollment.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Binding to Authoritative Source (Identity Proofing and Enrollment) establishes the initial anchor at enrollment; this activity keeps that anchor current for the life of the account. It is also the upstream signal Deprovisioning-on-Termination Automation consumes, since a termination recorded in the authoritative source is what drives the deprovisioning action.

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
- **Supplemental Guidance:** Detection is tool-driven matching, which is what carries the outcome's IA-4 (partial) mapping, but reconciliation (deciding which records to merge and which identifier survives) is a human-adjudicated decision, so this activity is not tagged Automate.

##### Identity/Access Posture Dashboard

- **Description:** Provide a dashboard that surfaces identity and access posture metrics (entitlement sprawl, access review completion, and orphaned/dormant account counts) for the PMO ISSE and program leadership.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This dashboard aggregates signals owned by several outcomes rather than generating them: orphaned/dormant counts come from this outcome, access review completion from Access Reviews, and entitlement sprawl from Identities and Entitlements Lifecycle. It visualizes their combined posture and does not itself perform remediation.

#### Access Reviews

- **Description:** Access Reviews is the periodic recertification and audit layer that sits on top of the ongoing, day-to-day entitlement management performed by Identities and Entitlements Lifecycle, confirming on a defined cadence that the access identities currently hold is still warranted. It defines the scope and objectives of each review, assigns accountable reviewers, stands up review campaigns, captures reviewers' keep-or-revoke decisions, and drives the resulting changes to completion. It does not manage entitlements in the flow of daily work (that is the other outcome's job) but audits the standing state that work produces.
- **NIST Control Mapping:** AC-6(7) (full), AC-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-6(7) maps as full because this outcome is a direct implementation of periodic privilege recertification. AC-2 is partial, since only the review sub-requirement of account management lives here while the rest of the account lifecycle is owned by Centralized Identity Platform, Account Lifecycle and Identity Data Quality, and Identities and Entitlements Lifecycle; it stays cited at the base-control level because AC-2 has no enhancement specific to periodic review, that function being carried entirely by AC-6(7) above, and no plausible enhancement should be forced onto it. External User Access Review and Revocation (External PKI Trust and Sponsorship) applies the same campaign machinery to external users on a tighter cadence with sponsor re-attestation.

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

- **Description:** Assign each in-scope entitlement to the accountable reviewer, typically the resource owner or the subject's manager, best positioned to judge whether the access remains warranted.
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

- **Description:** Physical and Logical Access Convergence integrates the program's physical access control system (PACS), spanning badge readers, controllers, and credential stores, with the centralized identity platform so that a subject's physical and logical access are governed by one identity rather than two disconnected systems. It binds badge credentials to the same authoritative identity records that drive logical access, lifecycles them together, and correlates physical-presence events against logical activity to expose disagreements between the two. The outcome exists so that identity assurance holds consistently across the cyber-physical boundary rather than stopping at the logical edge.
- **NIST Control Mapping:** PE-3 (partial), PE-2 (partial), AC-2 (partial)
- **Deployment Type:** On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, OT/ICS device
- **Security Impact:** Moderate
- **Supplemental Guidance:** Physical and facility security as a discipline is owned by the Program Security Officer and falls outside the FSSDF's scope (Introduction §1.2); PE-3 and PE-2 are therefore mapped partial because this outcome owns only the identity-platform integration slice (binding physical credentials to the authoritative identity record and correlating physical against logical activity), not the physical access control program itself. Neither control's enhancements are cited here because PE-2 and PE-3 enhancements (escort requirements, guards, barriers, access-control vestibules, and similar) govern physical access control operations that this outcome explicitly does not own; both remain at the base-control level as the most accurate available citation. AC-2 is partial because it extends the standard account lifecycle to badge and physical credentials, and no AC-2 enhancement maps specifically to physical-credential lifecycling; the general account lifecycle machinery is owned by Account Lifecycle and Identity Data Quality. Cloud is excluded from Deployment Type because badge readers and PACS controllers are physical facility infrastructure; a program with a cloud-hosted identity platform and on-premises PACS is the Hybrid case.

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
- **Supplemental Guidance:** For physical credentials this plays the role Orphaned and Dormant Account Remediation (Account Lifecycle and Identity Data Quality) plays for logical accounts: it catches badges that outlived their subject's authorization because a separation was never propagated to the PACS, backstopping the automated provisioning-and-deprovisioning path just as orphaned-account remediation backstops logical deprovisioning.

### User Identity Protection

User Identity Protection governs how human identities authenticate, receive baseline access, and stay continuously trustworthy for the life of a session, building on the authoritative identity Identity Platform and Management already establishes. It spans phishing-resistant credential issuance and management, single sign-on, default non-privileged access, and adaptive, risk-based, and continuous authentication that re-evaluates trust as conditions change rather than only at initial login. Where the prior capability answers who an identity is, this one answers how that identity proves itself and what happens to that trust for as long as the session lasts.

#### User Authentication Controls

- **Description:** User Authentication Controls establishes how human users prove themselves at access time, mandating phishing-resistant authenticators as the default and calibrating the required authenticator strength to each identity's assurance level and the sensitivity of the resource being reached. It defines the derived and mobile credential paths, the fallback and step-up policy, and the residual password requirements that govern the cases the primary mechanism cannot cover, and it extends compensating authentication controls to the legacy and OT systems that cannot present a phishing-resistant authenticator at all. Building on the authoritative identity and centralized platform already established, this outcome is where the program's zero-trust, verify-every-access posture becomes a concrete authenticator policy.
- **NIST Control Mapping:** IA-2(1) (full), IA-2(2) (full), IA-2(8) (partial), IA-2(12) (partial), IA-5(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Identity platform, Endpoint/Workstation, OT/ICS device
- **Security Impact:** High
- **Supplemental Guidance:** This outcome carries the multi-factor and authenticator-strength enhancements that Centralized Identity Platform (Identity Platform and Management) explicitly defers downstream: IA-2(1) and IA-2(2) are mapped full because selecting and mandating phishing-resistant authenticators for privileged and non-privileged accounts is the direct implementation of multi-factor authentication for both account classes, while the base IA-2 is satisfied by that platform. IA-2(8) is mapped partial because the phishing-resistant authenticators mandated as the primary mechanism are inherently replay- and verifier-impersonation-resistant for the authentication exchange itself, while the residual password fallback covered by Password Security is not; session- and token-replay resistance after authentication completes is a distinct concern, governed by SC-23 under Continuous Authentication's Session and Token Lifetime Policy rather than by this control. IA-2(12) is mapped partial because this outcome governs the program's acceptance of internally issued PIV/CAC and derived PIV credentials, while their issuance is owned by Credential Management (person entities) and acceptance of other-agency PIV is owned by External PKI Trust and Sponsorship (IA-8(1)). IA-5(1) is mapped partial because only the residual fallback slice of password-based authentication lives here (the Password Security activity), consistent with the zero-trust phishing-resistant-first posture that minimizes password use. Cyber-Physical System (OT/ICS) appears in Deployment Type solely on account of OT/Legacy Authentication Compensating Controls; Derived/Mobile Credentials does not apply in an Air-Gapped/Isolated deployment with no mobile-device relationship, while the remaining activities apply across the other four environments.

##### Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2)

- **Description:** Select and mandate phishing-resistant authenticators (PIV, CAC, and FIDO2/WebAuthn) as the program's primary authentication mechanism, and document the approved authenticator types and their permitted use in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The outcome's IA-2(1)/IA-2(2) full mappings rest on this selection-and-mandate decision; the physical issuance and provisioning of the selected authenticators is owned by Credential Management (person entities), and their access-time acceptance and enforcement is configured on the platform stood up by Centralized Identity Platform.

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
- **Supplemental Guidance:** Because password-based authentication survives only as a fallback here, this activity is where the outcome's IA-5(1) (partial) mapping lands. Consistent with the Protect pillar's DoW zero trust phishing-resistant-first posture, passwords are treated as a compensating fallback authenticator for systems that cannot yet support phishing-resistant authentication, not as a primary mechanism; the requirements follow NIST SP 800-63B guidance favoring length and breached-list screening over periodic forced rotation.

##### OT/Legacy Authentication Compensating Controls

- **Description:** Define compensating authentication controls (such as gateway-mediated authentication, network-enforced access restrictions, and monitored shared-credential handling) for legacy and OT systems that cannot support phishing-resistant authenticators, and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity addresses authenticating human operators to legacy/OT systems that cannot present a phishing-resistant authenticator, and complements OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection), which handles the distinct problem of establishing the device's own identity; the compensating controls defined here lean on the network- and gateway-based mechanisms that outcome and the network and environment domain's IT/OT zone-and-conduit segmentation provide. This activity is the sole reason Cyber-Physical System (OT/ICS) appears in the outcome's Deployment Type.

#### Credential Management (person entities)

- **Description:** Credential Management (person entities) owns the physical lifecycle of the phishing-resistant authenticators that User Authentication Controls selects: issuing PIV, CAC, and derived credentials to identities already proofed and bound upstream, renewing and re-keying them before expiration, and revoking them the moment a subject separates, loses a card, or is compromised. It stands up the internal revocation infrastructure and performs the certificate-path and revocation-status checking that keeps every active credential trustworthy at authentication time, and it defines the fallback procedures that keep authentication possible when that infrastructure or the connectivity to it is unavailable. Where User Authentication Controls decides which authenticators the program accepts, this outcome puts those authenticators in subjects' hands and keeps their validity current for their working life.
- **NIST Control Mapping:** IA-5 (partial), IA-5(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** IA-5 is mapped as partial because this outcome owns only the person-entity PKI-credential slice of authenticator management (PIV/CAC issuance, renewal, and revocation), while password-based authenticator management (IA-5(1)) is owned by Password Security (User Authentication Controls) and non-person authenticator and secret management is owned by Non-Person Entity Identity Protection. IA-5(2) is cited as partial because this outcome covers only the internally issued PIV/CAC side of PKI-based authentication (constructing the certificate path to the program's own trust anchor and checking revocation status against the program's own OCSP/CRL infrastructure), while the external-issuer side of the same control (trust-chain construction to an external anchor and revocation checking against external OCSP/CRL) is owned by External PKI Trust and Sponsorship (Identity Platform and Management), whose mapping already cites IA-5(2) (partial) and names this outcome as the internal counterpart; the two differ only in whose revocation infrastructure is queried. Cyber-Physical System (OT/ICS) falls outside Deployment Type: issuance is to person entities, and the supporting issuance and status-checking infrastructure is enterprise identity infrastructure rather than the OT device identity that OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection handles. Air-Gapped/Isolated stays in scope, since internally issued PIV/CAC, offline-distributed CRLs, and locally cached revocation data all function inside an isolated enclave, where the PIV-denied and degraded-connectivity fallback case matters most.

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
- **Supplemental Guidance:** This activity is distinct from Fallback/Step-Up Authenticator Policy (User Authentication Controls): that activity defines the general policy for when a weaker authenticator may substitute for the primary one, whereas this one specifically handles the resilience case where the PIV/CAC infrastructure itself is unavailable or the connectivity needed to check revocation status is degraded. One such fallback is the locally cached revocation data IA-5(2) permits. It is especially relevant to Air-Gapped/Isolated and intermittently connected deployments, where continuous access to online revocation services cannot be assumed.

##### Credential Status Checking (OCSP/CRL)

- **Description:** Stand up and operate the internal OCSP responder or CRL distribution point that publishes PIV/CAC revocation status, and validate internally issued PIV/CAC at authentication time by constructing the certificate path to the program's trust anchor and confirming revocation status against it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity operates the internal-issuer side of the outcome's IA-5(2) (partial) mapping, mirroring External Credential Validation and Revocation Checking (External PKI Trust and Sponsorship) on the internal trust anchor: where that activity checks externally issued credentials against external revocation infrastructure, this one checks internally issued PIV/CAC against the program's own. It consumes the revocation state produced by Credential Revocation and Renewal so that a credential revoked there stops authenticating on the next status check.

#### Single Sign on (SSO)

- **Description:** Single Sign on (SSO) consolidates authentication so that a subject proves themselves once against the centralized identity platform and gains federated access to the applications onboarded behind it, rather than maintaining separate credentials per application. It plans the federation approach (selecting the protocols, deciding how applications are onboarded, and scoping how far a single authenticated session is shared) and then integrates each in-scope application against the platform to realize that plan. By routing application authentication through one authoritative platform, it removes the credential sprawl and inconsistent enforcement that per-application authentication produces.
- **NIST Control Mapping:** None — see Supplemental Guidance
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** SSO does not independently satisfy a distinct NIST control. The base IA-2 requirement it extends to federated applications is already mapped full by Centralized Identity Platform (Identity Platform and Management), and the multi-factor and authenticator-strength enhancements enforced at the SSO entry point are mapped by User Authentication Controls; per the Full vs. Partial Satisfaction rule (Control Mapping Methodology §5.2.4), a control already claimed full by one outcome should not be re-cited partial by another that merely delivers or federates that same authentication rather than contributing new control satisfaction. SSO is the delivery pattern that extends already-satisfied authentication to onboarded applications, not an independent source of control coverage. Session and token lifetime and replay resistance for the SSO sessions this outcome establishes are governed by Session and Token Lifetime Policy (Continuous Authentication) rather than duplicated here. OT and legacy devices generally cannot participate in federated web SSO, so Cyber-Physical System (OT/ICS) is left out of Deployment Type; Air-Gapped/Isolated remains, because internal applications can federate to an internally hosted identity platform inside the enclave.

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
- **Supplemental Guidance:** AC-3(7) is cited rather than the bare AC-3 base because this outcome implements exactly a role-based access control policy: platform-defined and custom non-privileged roles and the group-based baseline that binds them to resources; it is partial because this outcome owns only the non-privileged half of that policy, while the privileged roles are owned by the sibling Privileged Access Control outcome (Privileged Access Management), and the two are tracked jointly to satisfy the control. AC-6 is partial because Default Permissions embodies the least-privilege baseline for non-privileged identities, while least privilege is also enforced across other outcomes, including Identities and Entitlements Lifecycle's permissions right-sizing. This outcome is the authoritative source of the role and group model that Entitlement Management (Identities and Entitlements Lifecycle) assembles into access packages and that External User Access Authorization Mapping (External PKI Trust and Sponsorship) draws on for external users, rather than either defining a parallel scheme. OT and legacy devices do not participate in the enterprise identity-platform infrastructure this role model lives on, placing Cyber-Physical System (OT/ICS) out of scope; Air-Gapped/Isolated qualifies because roles, groups, and default permissions all apply inside an isolated enclave.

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
- **Supplemental Guidance:** AC-3(13) is cited rather than the bare AC-3 base because the policy engine enforces access on the combination of subject, device, location, and risk attributes evaluated at request time, which is precisely attribute-based access control; it is partial because this outcome covers the identity-layer, access-time slice of ABAC, while attribute-based enforcement at the data and application layers is Data's Attribute-Based Data and Application Access Enforcement (ABAC) (Data Awareness and Classification). The risk signals this outcome consumes are produced upstream by Identity Platform Protection Tool Deployment (Identity Platform Protection), whose supplemental guidance names this outcome as a downstream consumer, and by Physical-Logical Access Correlation (Physical and Logical Access Convergence), whose physical-logical mismatch anomaly is a candidate input here; this outcome is where those signals become access-time enforcement decisions rather than detection alone. This is the policy-decision layer only: the ongoing, in-session risk scoring and the session-level enforcement actions that revoke or step up an already-active session as risk changes mid-session belong to Continuous Authentication, which takes over once this outcome has granted an access and governs the trust that lives in the resulting session. The engine operates on enterprise identity access, so Cyber-Physical System (OT/ICS) is excluded; Air-Gapped/Isolated is included, since an isolated enclave can still run the engine on locally available signals, and the physical-logical correlation input is especially relevant there.

##### Adaptive, Risk-Based Access Tool Deployment

- **Description:** Deploy the adaptive access policy engine (a conditional-access or equivalent decision service) that evaluates identity, device, location, and risk-score signals at the moment access is requested and renders an allow, deny, or step-up-authentication decision.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The engine is the enforcement point that consumes the identity risk signals from Identity Platform Protection Tool Deployment (Identity Platform Protection) and the physical-logical anomaly signal from Physical-Logical Access Correlation (Physical and Logical Access Convergence); standing up the engine is the automated decision mechanism, while the policies it evaluates are defined by Adaptive, Risk-Based Access Policy Definition.

##### Adaptive, Risk-Based Access Policy Definition

- **Description:** Define the risk-based access policies the engine enforces (the risk thresholds, signal combinations, and resource-sensitivity conditions that map to an allow, deny, or step-up-authentication outcome), and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** By defining the attribute and risk conditions the engine evaluates, this activity is what delivers the outcome's AC-3(13) (partial) mapping; the step-up decisions it specifies invoke the authenticator-strength policy set by Fallback/Step-Up Authenticator Policy (User Authentication Controls), and the ongoing session-level response to mid-session risk change is owned separately by Continuous Authentication.

#### Continuous Authentication

- **Description:** Continuous Authentication owns the session-lifecycle trust layer that keeps re-evaluating an already-authenticated identity for as long as its session lasts, rather than trusting the initial login until the session simply expires. It continuously scores each active session's risk from ongoing signals and, as that score changes mid-session, takes graduated session-level action: forcing step-up re-authentication when risk rises, revoking the session and its tokens outright when risk becomes severe, and expiring sessions and rotating tokens on a bounded lifetime regardless of risk. Keep this layer distinct from the access-time policy decision Adaptive, Risk-Based Access Control renders: that outcome decides whether a new access proceeds, while this one governs what happens to trust inside a session that is already open.
- **NIST Control Mapping:** AC-12 (full), IA-11 (full), SC-23 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** AC-12 is cited at the base-control level and full because this outcome automatically terminates active sessions on both of the conditions the control anticipates: a risk-driven trigger event (Session/Token Revocation on Risk Change) and an elapsed lifetime or idle timeout (Session and Token Lifetime Policy). No AC-12 enhancement describes those triggers more specifically than the base. IA-11 is mapped full because Step-Up Re-Authentication Triggers, together with the lifetime-driven re-authentication Session and Token Lifetime Policy forces, is the authoritative implementation of requiring a user to re-authenticate under defined circumstances. SC-23 is mapped partial because the short bounded lifetimes and token and refresh-token rotation set by Session and Token Lifetime Policy protect the authenticity and replay resistance of sessions and tokens after authentication completes (a distinct concern from the authenticator-exchange replay resistance IA-2(8) covers at User Authentication Controls), and partial because SC-23 also touches session mechanisms in the application and network and environment domains beyond identity-platform session handling. This is the session-lifecycle enforcement layer only: the access-time allow, deny, or step-up policy decision rendered when a new access is requested is owned by the sibling Adaptive, Risk-Based Access Control outcome; this outcome acts on trust that has already been granted and is now decaying, not on the initial grant. Session scoring and termination operate on enterprise identity-platform and federated-application sessions that OT and legacy devices do not hold, so Cyber-Physical System (OT/ICS) is excluded; Air-Gapped/Isolated is included, because sessions inside an isolated enclave still carry bounded lifetimes and can be scored and terminated on locally available signals.

##### Session Risk Scoring

- **Description:** Continuously compute a per-session risk score for each already-active session from ongoing signals (including the identity threat signals produced by Identity Platform Protection Tool Deployment, device posture, and behavioral and location changes), and document the scoring inputs and thresholds in the AMP.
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
- **Supplemental Guidance:** This activity is the in-session execution mechanism that Fallback/Step-Up Authenticator Policy (User Authentication Controls) names as carrying out its access-time enforcement, invoking the authenticator strength that policy sets whenever a step-up fires; it does at mid-session what Adaptive, Risk-Based Access Policy Definition does at access time. Within this outcome it is the lower-severity response: it demands re-proof of the existing session rather than killing it, whereas Session/Token Revocation on Risk Change ends the session outright once risk exceeds the point where re-proof is sufficient.

##### Session/Token Revocation on Risk Change

- **Description:** Configure the identity platform to automatically revoke an active session and invalidate its issued tokens when its risk score crosses a severity threshold beyond which step-up re-authentication is no longer sufficient, forcing a full new authentication.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Where Adaptive, Risk-Based Access Control refuses a new access at request time, this activity applies the same finality inside the session, killing one already in progress when Session Risk Scoring reports severe risk. It is deliberately the higher-severity response than Step-Up Re-Authentication Triggers, terminating the session and invalidating its tokens rather than merely requiring re-proof, and it contributes to the outcome's AC-12 (full) mapping alongside the lifetime-driven termination in Session and Token Lifetime Policy.

##### Session and Token Lifetime Policy

- **Description:** Define the maximum session lifetime, idle-timeout, and token and refresh-token rotation requirements that govern both direct platform sessions and the SSO-established sessions Single Sign on (SSO) creates, and document them in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Bounded session lifetimes, idle timeouts, and token and refresh-token rotation both terminate sessions on elapsed time and protect session and token authenticity after authentication completes, giving this activity the outcome's SC-23 (partial) mapping and the lifetime-and-idle half of its AC-12 (full) mapping; that post-authentication protection is distinct from the authenticator-exchange replay resistance User Authentication Controls' IA-2(8) (partial) mapping covers. The lifetimes defined here govern the SSO sessions SSO Planning and SSO Configuration (Single Sign on) establish (those outcomes bound how far a single session is shared but defer its lifetime and replay resistance here) as well as direct platform sessions, rather than either being duplicated per outcome.

### Non-Person Entity Identity Protection

Non-Person Entity Identity Protection extends the same proofing-to-continuous-trust discipline User Identity Protection applies to humans onto the workloads, service accounts, AI agents, servers, and devices that authenticate without a person present. It establishes native, credential-free identity for cloud workloads and service accounts wherever the platform supports it, falls back to managed and vaulted credentials where it cannot, governs the AI agents that act on the program's behalf as bounded, attributable identities layered on that base credential, authenticates servers and services to each other through mutual TLS, and detects and protects the secrets that non-person authentication still depends on. Where a device or system cannot support any of this (legacy or OT equipment with no native identity capability), this capability closes that gap with network- and gateway-based compensating controls instead.

#### Cloud Workload Identities

- **Description:** Cloud Workload Identities establishes native, credential-free identity for the program's cloud workloads by adopting the cloud provider's own workload identity mechanism (managed identities, IAM roles for compute, and equivalents) as the primary way a workload proves itself, rather than issuing it a secret to carry. It right-sizes the permissions those identities hold, integrates application code to authenticate through the platform mechanism instead of an embedded credential, and then actively finds and removes the static credentials that native identity renders unnecessary. Treat the native mechanism as the default for every workload the platform supports, so that a workload's identity is an attribute of the platform it runs on rather than a secret that can be stolen, leaked, or left behind in code.
- **NIST Control Mapping:** IA-9 (partial), AC-6 (partial), IA-5(7) (partial)
- **Deployment Type:** Cloud, Hybrid
- **Affected Components:** Compute, Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 is cited at the base-control level because its Rev 5 enhancements (the former IA-9(1) and IA-9(2)) were withdrawn and incorporated into the base control, leaving no enhancement that describes this outcome more precisely; it is partial because Cloud Workload Identities covers only the cloud-native workload slice of service identification and authentication, while service-account identity is owned by Application and Service Account Identities and server-to-server authentication by Server and Services Authentication, the three tracked jointly to satisfy the control. AC-6 is partial because Cloud Workload Identity Permissions right-sizes the permissions of workload identities specifically, serving as the non-person counterpart to the human effective-permissions right-sizing Permissions Management (Identities and Entitlements Lifecycle) performs and to the sibling Service Account Least Privilege, while least privilege is enforced across other outcomes as well. IA-5(7) is cited because Native/Local Credential Elimination directly implements the prohibition on embedding static authenticators in code and configuration; it is partial because detection and protection of secrets across the wider codebase and non-code surfaces is owned by the Secrets and Credentials Detection and Secrets and Credentials Protection outcomes, whose scanning this outcome's elimination draws on. Deployment Type is limited to Cloud and Hybrid because native workload identity is a capability of the cloud provider's platform; the fallback managed- and vaulted-credential path for workloads the platform cannot natively identify is owned by Application and Service Account Identities, and OT and legacy device identity by OT/Legacy Device Identity Controls, so On-Premises-only, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated footprints are served by those outcomes rather than here.

##### Cloud Workload Identity Selection

- **Description:** Select and adopt the cloud provider's native workload identity mechanism (such as managed identities or IAM roles for compute) as the program's primary non-person identity model for every cloud workload the platform can natively identify.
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
- **Supplemental Guidance:** By continuously pruning the cloud IAM entitlements a managed identity or compute role accumulates, this activity owns the workload slice of the outcome's AC-6 (partial) mapping. Permissions Management (Identities and Entitlements Lifecycle) names it as one of the non-person least-privilege activities that keep platform permissions matched to function; the three right-sizers it stands beside each cover a different identity type, with Service Account Least Privilege scoping traditional service accounts, Agent Tool/API Access Scoping (AI Agent Identities) scoping the tools, APIs, and data sources an AI agent may reach, and Permissions Management doing the same for human and effective permissions.

##### Cloud Workload Identity Code Authentication Integration

- **Description:** Integrate application code to obtain its identity and access tokens from the native workload identity mechanism at runtime (through the platform's identity SDK or instance metadata endpoint) rather than reading an embedded or configured credential.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is what makes credential elimination possible: once code authenticates through the mechanism selected by Cloud Workload Identity Selection, the embedded credential it previously relied on becomes dead weight that Native/Local Credential Elimination can safely remove. On the service-account fallback path, Service Account Code Authentication Integration (Application and Service Account Identities) does the equivalent wiring for a governed service account rather than a native workload identity.

##### Native/Local Credential Elimination

- **Description:** Find and remove the embedded, static, and locally stored credentials (API keys, connection strings, and passwords) that native workload identity has rendered unnecessary, confirming each workload authenticates solely through its platform identity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and closes the gap the other three activities open: it draws on the scanning owned by Secrets and Credentials Detection (Agentless Scanning) to locate embedded credentials, then removes them once Cloud Workload Identity Code Authentication Integration has given the workload a credential-free path. It is not tagged Automate because detection is owned by that separate scanning activity and the removal itself is engineering remediation rather than an automated enforcement gate; credentials that genuinely cannot be eliminated are moved into the vaulted path owned by Secrets and Credentials Protection rather than left embedded.

#### Application and Service Account Identities

- **Description:** Application and Service Account Identities establishes the fallback, credential-carrying identity path for the workloads and applications that cannot use the native cloud workload identity Cloud Workload Identities provides (on-premises services, workloads on platforms with no native identity mechanism, and cross-boundary integrations) by provisioning traditional service accounts under governed control instead. It creates those accounts through an owned, approved process rather than ad hoc, continuously right-sizes the permissions they hold, and authenticates them with the strongest available credential, preferring certificate-based authentication and vaulting a client secret only where certificates are not possible. Treat this as the managed alternative to native workload identity, so that a workload the platform cannot natively identify still holds a governed, least-privileged, and non-embedded credential rather than an ungoverned secret.
- **NIST Control Mapping:** IA-9 (partial), AC-6 (partial), IA-5(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 is cited at the base-control level, since its Rev 5 enhancements were withdrawn into the base, and marked partial because this outcome owns the service-account identity slice of service identification and authentication, the fallback for workloads the platform cannot natively identify, while the cloud-native workload slice is owned by Cloud Workload Identities and server-to-server authentication by Server and Services Authentication, the three tracked jointly to satisfy the control. AC-6 is partial because Service Account Least Privilege right-sizes the permissions of service accounts specifically, the second non-person least-privilege complement Permissions Management (Identities and Entitlements Lifecycle) names alongside Cloud Workload Identity Permissions, and least privilege is enforced across other outcomes as well. IA-5(2) is cited because Certificate-Based Credentials makes certificate-based, PKI-backed authentication the preferred authenticator for service accounts; it is partial because the residual client-secret path (Client Secret Fallback) and the vaulting and rotation of those secrets are owned by Secrets and Credentials Protection, and the underlying certificate issuance and lifecycle by the data pillar's key management. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because service accounts exist wherever workloads authenticate without native platform identity, isolated enclaves included; Cyber-Physical System (OT/ICS) falls to OT/Legacy Device Identity Controls, which owns OT and legacy device identity.

##### Service Account Creation

- **Description:** Provision service accounts only through a governed request-and-approval process (each with a named owner, a defined purpose, and a lifecycle bound to that purpose) rather than ad hoc, and document the provisioning process in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Everything else in this outcome rests on this governed-provisioning decision, the service-account counterpart to Cloud Workload Identity Selection (Cloud Workload Identities), which mandates the native mechanism for workloads the platform can identify; accounts created here are then right-sized by Service Account Least Privilege and credentialed by Certificate-Based Credentials or Client Secret Fallback.

##### Service Account Least Privilege

- **Description:** Continuously review and trim the entitlements each service account holds, revoking those left unused or exceeding its function so the account retains only the access it genuinely needs.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Service accounts on the fallback path accumulate entitlements the same way any principal does, so this activity keeps trimming theirs to what each account's function needs, delivering the service-account portion of the outcome's AC-6 (partial) mapping. It sits alongside Cloud Workload Identity Permissions, which trims the same kind of platform entitlements for native workload identities, and Agent Tool/API Access Scoping (AI Agent Identities), which restricts an agent's reachable tools and APIs, all three named by Permissions Management (Identities and Entitlements Lifecycle) as the non-person least-privilege activities that parallel its own right-sizing of human and effective permissions.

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
- **Supplemental Guidance:** Where Cloud Workload Identity Code Authentication Integration (Cloud Workload Identities) wires code to the native platform mechanism, this activity is its fallback-path pair: it wires code to the certificate store or vaulted secret established by Certificate-Based Credentials and Client Secret Fallback, keeping the credential out of configuration and source in either case.

#### AI Agent Identities

- **Description:** AI Agent Identities governs the autonomous and semi-autonomous AI agents the program runs as first-class non-person identities, layering agent-specific controls on top of the base credential an agent must already hold (a native cloud workload identity from Cloud Workload Identities or a governed service account from Application and Service Account Identities) rather than re-establishing that base identity itself. Register each agent as its own governed identity, issue it short-lived task-scoped credentials, continuously right-size the tools and data sources it may reach, bind its actions to the principal that invoked them, and gate its high-risk actions behind human approval. Treat the agent as a bounded, attributable actor whose blast radius, reachable capabilities, and irreversible actions are all constrained by design, so that a manipulated or misbehaving agent cannot act beyond the task it was given.
- **NIST Control Mapping:** AC-6 (partial), AU-10 (partial), AC-3(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Identity platform, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 is deliberately not claimed here: an AI agent authenticates using the base non-person identity established by Cloud Workload Identities or Application and Service Account Identities, so the service-identification-and-authentication control those outcomes track jointly with Server and Services Authentication is already satisfied before this outcome begins, and extending that three-way joint claim to a fourth outcome would double-count the same authentication rather than describe a distinct one. This outcome adds an agent-governance layer above that identity, not a new service identity. AC-6 is partial because Agent Tool/API Access Scoping right-sizes which tools, APIs, and data sources an agent identity may invoke: it is the tool-calling counterpart that joins Cloud Workload Identity Permissions (Cloud Workload Identities), Service Account Least Privilege (Application and Service Account Identities), and Permissions Management (Identities and Entitlements Lifecycle) as the fourth non-person and human least-privilege activity tracked jointly to satisfy the control. AU-10 is cited at the base-control level for Delegated Authority Attribution, which binds each agent action to the human or system principal that invoked it; the base control is the closest fit because its own definition already covers "a process acting on behalf of an individual" performing an action (precisely the agent on-behalf-of chain), whereas its Rev 5 enhancements narrow to concerns this activity does not own (AU-10(1) and AU-10(2) bind and validate an information producer's identity to produced data, AU-10(3) maintains chain of custody as information transfers between organizations, and AU-10(4) validates a reviewer's identity), none describing agent action attribution more precisely than the base. AC-3(2) is partial because High-Risk Action Human Approval Gate requires a second, human approver before an agent executes a defined set of high-risk or irreversible actions, while the broader enforcement of access restrictions is satisfied across other outcomes. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because AI agents run wherever their host compute runs, including locally hosted models inside an isolated enclave, where task-scoped issuance, tool scoping, attribution, and human approval gating all still apply; Cyber-Physical System (OT/ICS) is excluded because OT and legacy device identity is owned by OT/Legacy Device Identity Controls.

##### Agent Identity Registration

- **Description:** Provision each AI agent as its own governed non-person identity (never a person account or a shared generic service account), recording its owning team, purpose, underlying model, and the tools and data sources it is authorized to reach, and document the registration process in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Registration is the foundational governance step the rest of the outcome depends on, the agent-specific analog to Service Account Creation (Application and Service Account Identities) and Cloud Workload Identity Selection (Cloud Workload Identities): it names the agent as its own identity rather than disguising it as a person account or a shared generic service account. It carries no independent control citation of its own; the agent still authenticates through the base credential owned by those outcomes, and the identity registered here is then bounded by Task-Scoped Credential Issuance, Agent Tool/API Access Scoping, Delegated Authority Attribution, and High-Risk Action Human Approval Gate.

##### Task-Scoped Credential Issuance

- **Description:** Issue each agent short-lived, task- or session-scoped credentials sized to the job at hand rather than a standing broad role, so that a manipulated or misbehaving agent's blast radius is bounded to that session.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is a provisioning-and-foundation control that carries no independent outcome-level citation: it deliberately does not extend the AC-2(6) joint tracking that Permissions Management (Identities and Entitlements Lifecycle), Just in Time Access, and OT/Legacy Scheduled Maintenance-Window Access (both Privileged Access Management) already share, since those govern time-bound elevation of a human's standing privilege rather than the per-session sizing of an agent's credential. The short-lived credential it issues is the scoped, task-bound credential that High-Risk Action Human Approval Gate then gates at the action level, and it is sized against the tool and data-source scope maintained by Agent Tool/API Access Scoping.

##### Agent Tool/API Access Scoping

- **Description:** Continuously right-size which tools, APIs, and data sources each agent identity may invoke, removing unused and excessive tool grants so that an agent can reach only the capabilities its task requires.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** What this activity right-sizes is different in kind from its AC-6 siblings: rather than platform IAM entitlements, it governs the set of tools, APIs, and data sources an agent identity is permitted to invoke, contributing the agent-scoping quarter of the outcome's AC-6 (partial) mapping. Cloud Workload Identity Permissions (Cloud Workload Identities) and Service Account Least Privilege (Application and Service Account Identities) prune the platform permissions of workload and service-account identities, and Permissions Management (Identities and Entitlements Lifecycle) does the same for human and effective permissions; this activity joins those three as the fourth co-claimant of AC-6, applying the same continuous, tool-driven discipline to an agent's reachable capabilities.

##### Delegated Authority Attribution

- **Description:** Bind every agent action back to the human or system principal that invoked it through an on-behalf-of chain, so that each action is attributable to an accountable party rather than to the agent alone.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity owns the outcome's AU-10 (partial) mapping: AU-10 is cited at the base-control level because its definition already covers "a process acting on behalf of an individual" performing an action (exactly the agent on-behalf-of chain this activity builds), whereas its Rev 5 enhancements narrow to bindings this activity does not own: AU-10(1) and AU-10(2) bind and validate an information producer's identity to produced data, AU-10(3) maintains chain of custody as information moves between organizations, and AU-10(4) validates a reviewer's identity, none describing action attribution more precisely than the base. It is partial because the underlying audit-logging infrastructure that captures and retains these attribution records is owned elsewhere, while this activity owns only the binding of each agent action to its invoking principal.

##### High-Risk Action Human Approval Gate

- **Description:** Require a human-in-the-loop approval before an agent executes any action in a defined set of high-risk or irreversible operations, rather than permitting fully autonomous execution.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-3(2) (partial) mapping and is distinct from Just in Time Access (Privileged Access Management): Just in Time Access governs identity elevation (whether a human may hold a privileged role for a bounded window), whereas this activity gates action-level execution for an agent identity that already holds its scoped, task-bound credential from Task-Scoped Credential Issuance, requiring a human approver before a defined set of high-risk or irreversible actions run. It is closer in kind to a change-approval workflow or step-up authentication than to JIT role activation, so it should not be read as redundant with the privileged-access elevation path. It is partial because it enforces dual authorization only for the enumerated high-risk agent actions, not as a blanket second-approver requirement across all access.

#### Server and Services Authentication

- **Description:** Server and Services Authentication establishes how servers and services prove their identity to one another when they communicate, so that a service accepts connections only from and initiates connections only to endpoints it can cryptographically authenticate rather than trusting any peer that can reach it on the network. It requires TLS with a valid server certificate at every service endpoint, defines which client certificates and trust anchors each service will accept, and enforces mutual TLS so both endpoints authenticate each other before exchanging data. Treat mutual authentication as the target state for service-to-service communication, so that identity, not network reachability, determines which services may talk to which.
- **NIST Control Mapping:** IA-9 (partial), SC-17 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-9 is cited at the base-control level, its Rev 5 enhancements having been withdrawn into the base, and is partial because this outcome owns the server-to-server authentication slice of service identification and authentication, where services mutually prove their identity before exchanging data, while the cloud-native workload slice is owned by Cloud Workload Identities and the service-account identity slice by Application and Service Account Identities, the three tracked jointly to satisfy the control; Mutual TLS is the fullest expression of that authentication, with TLS Authentication for Services providing the server-side half. SC-17 is cited because Client Application Certificate Trust configures each service to accept only approved trust anchors and client certificates; it is partial because the issuance, distribution, and lifecycle of those certificates are owned by the data pillar's key management, while this outcome owns only the trust-anchor selection that governs which client applications a service will authenticate. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because services authenticate to one another in every environment, isolated enclaves included; Cyber-Physical System (OT/ICS) is served instead by OT/Legacy Device Identity Controls, which owns OT and legacy device authentication. The transmission confidentiality and integrity of the TLS channel itself is a network-pillar concern; this outcome owns the endpoint-authentication use of TLS, not the encryption of data in transit.

##### TLS Authentication for Services

- **Description:** Configure each service endpoint to present a valid server certificate and require TLS for all inbound connections, so that clients can cryptographically authenticate the service they are connecting to.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity provides the server-side half of the outcome's IA-9 (partial) authentication, letting a client prove which service it reached; Mutual TLS then extends that into bidirectional authentication by adding client-side proof, and the encryption of the resulting channel is a network-pillar concern rather than this outcome's.

##### Client Application Certificate Trust

- **Description:** Define and configure the set of trust anchors and client certificates each service will accept, so that only approved client applications can authenticate to it, and document the trust configuration in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** By restricting each service to approved trust anchors, this activity carries the outcome's SC-17 (partial) mapping and establishes the client trust that Mutual TLS enforces; the issuance and lifecycle of the certificates themselves are owned by the data pillar's key management, so this activity owns only which client applications a service is configured to accept.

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
- **Supplemental Guidance:** IA-5(7) is cited because Agentless Scanning detects the embedded static authenticators the enhancement prohibits; it is partial because removal of those credentials is owned by Native/Local Credential Elimination (Cloud Workload Identities) and their protection by Secrets and Credentials Protection, the three tracked jointly to satisfy the enhancement, with this outcome supplying the detection Native/Local Credential Elimination's guidance names as the scanning it draws on. SI-4 is cited at the base-control level, rather than AU-13, because Secrets Exposure Monitoring watches internal organizational systems (chat, ticketing, logs, object storage, and container images) for unauthorized secret exposure, not the external open-source and public information sites AU-13 addresses; no SI-4 enhancement describes secrets-exposure monitoring more specifically than the base, and it is partial because this outcome covers only the secrets-exposure slice of the program's broader system monitoring, which is otherwise satisfied across other domains. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because source, logs, and collaboration surfaces exist in every environment, isolated enclaves included; Cyber-Physical System (OT/ICS) is left to OT/Legacy Device Identity Controls, which owns OT and legacy device identity. This outcome owns detection only: the vaulting, rotation, and removal that remediate a found secret are owned by Secrets and Credentials Protection and by Native/Local Credential Elimination.

##### Agentless Scanning

- **Description:** Deploy tool-driven, agentless scanning that inspects source code, repositories, and configuration for embedded secrets and credentials without requiring an installed agent on each system, flagging every exposure for remediation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and is the scanning mechanism Native/Local Credential Elimination (Cloud Workload Identities) names as the source it draws on to locate embedded credentials; its agentless, pipeline-integrated model lets it cover source and repositories broadly without an agent on every system. It is the code-and-repository counterpart to Secrets Exposure Monitoring, which covers the non-code surfaces this scan does not reach.

##### Secrets Exposure Monitoring (non-code surfaces)

- **Description:** Monitor the non-code surfaces where secrets leak incidentally (chat and collaboration tools, ticketing systems, logs, object storage, and container images) for exposed credentials, distinct from the source and repository surfaces Agentless Scanning covers.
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
- **Supplemental Guidance:** IA-5(6) is cited because NPE Credential Vault Integration stores non-person-entity authenticators in a protected vault, Automated Secret Rotation limits each authenticator's exposure window by refreshing it on a cadence, and Secrets Continuous Monitoring confirms that protection holds; it is partial because the vault and HSM infrastructure those activities depend on, and the monitoring of that infrastructure itself, are owned by the data pillar's key and secrets management. IA-5(7) is cited because vaulting and the developer workflow together keep secrets from being embedded unencrypted in source and configuration; it is partial because detection of embedded secrets is owned by Secrets and Credentials Detection and their removal by Native/Local Credential Elimination (Cloud Workload Identities), the outcomes tracked jointly to satisfy the enhancement, with this outcome providing the vaulted destination Native/Local Credential Elimination's guidance names for credentials that cannot be eliminated. Deployment Type spans Cloud, On-Premises, Hybrid, and Air-Gapped/Isolated because vaulted NPE secrets exist wherever workloads authenticate without native identity, including within isolated enclaves; Cyber-Physical System (OT/ICS) is excluded because OT and legacy device identity is owned by OT/Legacy Device Identity Controls. This outcome owns the secrets-consumption and rotation layer; the vault-infrastructure itself is a data-pillar concern.

##### NPE Credential Vault Integration

- **Description:** Integrate non-person-entity credentials (service-account client secrets, API keys, connection strings, and machine certificates) into the secrets vault so that every NPE secret is stored in and retrieved from the vault rather than held in application configuration or source.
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
- **Supplemental Guidance:** This activity contributes to the outcome's IA-5(6) (partial) mapping by keeping each authenticator short-lived, and it delivers the rotation that Client Secret Fallback (Application and Service Account Identities) names alongside NPE Credential Vault Integration as what vaults and rotates the client secret it issues.

##### Developer Workflow for Secrets

- **Description:** Establish the developer workflow that keeps secrets out of code from the start (pre-commit scanning hooks, local secret retrieval from the vault instead of local files, and guardrails that remove any need to hardcode a secret), and document the workflow in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the human-workflow and tooling-integration layer that prevents a secret from being hardcoded in the first place, distinct from NPE Credential Vault Integration, which owns the vault plumbing itself, and from Agentless Scanning (Secrets and Credentials Detection), which is the safety net that catches whatever slips through this workflow. Its pre-commit hooks are a local guardrail for the developer rather than the authoritative pipeline scan Agentless Scanning provides, so the two reinforce each other rather than duplicate.

##### Secrets Continuous Monitoring

- **Description:** Continuously monitor how non-person entities consume and rotate vaulted secrets (verifying that rotation occurs on schedule, that secrets are retrieved from the vault as intended, and that access patterns are not anomalous), distinct from the data pillar's monitoring of the vault infrastructure itself.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity reinforces the outcome's IA-5(6) (partial) protection posture by confirming that Automated Secret Rotation actually runs on cadence and that vaulted secrets are consumed as intended, surfacing anomalous access for response. It is deliberately scoped to the secrets-consumption and rotation layer, complementing but distinct from the data pillar's vault-infrastructure monitoring: a cross-pillar outcome, not yet reached, that would monitor the health and integrity of the vault and HSM system itself rather than how non-person entities use it.

#### OT/Legacy Device Identity Controls

- **Description:** OT/Legacy Device Identity Controls establishes identity for the operational-technology and legacy devices that cannot run an identity agent, present a modern credential, or complete the human proofing and enterprise PKI processes the person- and workload-identity outcomes depend on. Remediate the vendor-default credentials these devices ship with, verify their identity through network-layer signals and their placement within the network and environment domain's IT/OT zone-and-conduit segmentation, and, where a device cannot authenticate on its own at all, front it with a gateway that holds and presents credentials on its behalf. For devices that can support lightweight certificates, manage a constrained certificate lifecycle suited to their limits, and tie credential rotation to scheduled maintenance windows so that securing a device never disrupts the operational process it runs.
- **NIST Control Mapping:** IA-3 (partial), IA-3(1) (partial), IA-5 (partial)
- **Deployment Type:** On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** IA-3 is the on-point control for this outcome: Network-Based Device Identity Verification identifies and authenticates OT and legacy devices through network-layer signals and their zone-and-conduit placement, and Gateway-Based Credential Proxying extends that identification to devices that cannot present any credential of their own; it is partial because the IT/OT segmentation these mechanisms rest on is owned by the network and environment domain, and enterprise device identification for modern, agent-capable endpoints is handled outside this OT/legacy slice. IA-3(1) is cited partial because cryptographic device authentication is achieved for these devices only indirectly, by way of Gateway-Based Credential Proxying, which presents cryptographic credentials on a device's behalf, and Constrained-Device Certificate Lifecycle Management, which issues the lightweight certificates capable devices can use, while the majority of OT and legacy devices substitute the non-cryptographic network signals of IA-3's base authentication instead. IA-5 is partial because Default Credential Remediation delivers the base control's change-default-authenticators requirement for these devices and Credential Rotation via Maintenance Windows rotates those authenticators thereafter, while person-entity authenticator management is owned by Credential Management (person entities) and non-person secret management by Secrets and Credentials Protection. This outcome is the device-identity counterpart deliberately excluded from the human-facing identity outcomes: it is the named destination for the Cyber-Physical System (OT/ICS) exclusions in Identity Proofing and Enrollment, External PKI Trust and Sponsorship, and Credential Management (person entities), and the source of the network- and gateway-based mechanisms that OT/Legacy Authentication Compensating Controls (User Authentication Controls) leans on. Deployment Type spans On-Premises, Hybrid, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated (the environments where OT and legacy equipment actually runs, including isolated enclaves and gateway bridges that cross into cloud identity) but not Cloud, since the devices themselves are never cloud-hosted; this is the one Non-Person Entity Identity Protection outcome that includes Cyber-Physical System (OT/ICS) rather than excluding it to here.

##### Default Credential Remediation

- **Description:** Inventory the OT and legacy devices that ship with vendor-default or well-known credentials, replace each default credential with a unique managed one, and document the remediated devices and any that cannot be changed in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's IA-5 (partial) mapping and closes the most basic, highest-risk OT/legacy gap: the vendor-default credential a device ships with and often keeps for its entire service life. Devices whose defaults genuinely cannot be changed are fronted by Gateway-Based Credential Proxying rather than left with a known credential standing, and the unique credentials issued here are subsequently rotated by Credential Rotation via Maintenance Windows.

##### Network-Based Device Identity Verification

- **Description:** Verify the identity of OT and legacy devices that cannot present a modern credential through network-layer signals (MAC address, traffic and protocol fingerprinting, and switch-port binding) anchored to each device's assigned zone and conduit within the network and environment domain's IT/OT segmentation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-3 (partial) mapping and is the primary substitute for native device authentication when a device can neither run an agent nor present a credential: identity is inferred from network-layer signals and enforced by where the device sits in the network and environment domain's zone-and-conduit segmentation. It is the network-based mechanism that OT/Legacy Authentication Compensating Controls (User Authentication Controls) names as what its human-operator compensating controls lean on, and it complements Gateway-Based Credential Proxying, which covers devices that cannot be authenticated even by inference. It is not tagged Automate because it operates as an ongoing identity sensor across the OT network rather than as a pipeline-integrated gate that replaces a specific manual review step.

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

- **Description:** For OT and legacy devices that can support lightweight certificates but not the full enterprise PKI lifecycle, manage a constrained certificate lifecycle (longer validity, simplified enrollment, and maintenance-window renewal adapted to their compute and operational limits), coordinating issuance with the data pillar's key management and documenting the adapted lifecycle in the AMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity contributes to the outcome's IA-3(1) (partial) mapping for the middle tier of devices: those able to hold a lightweight certificate but unable to complete the enterprise PKI process Certificate-Based Credentials (Application and Service Account Identities) assumes. The certificate issuance and revocation infrastructure it draws on is owned by the data pillar's key management, adapted here to the operational limits of constrained hardware; it sits between the credential-less devices served by Network-Based Device Identity Verification and the no-credential-capability devices served by Gateway-Based Credential Proxying.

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

Privileged Access Management governs the smaller set of identities and sessions that can change a system's security posture, building on the standing identity and authentication foundation the Identity Platform and Management, User Identity Protection, and Non-Person Entity Identity Protection capabilities already establish. It spans how privileged roles are defined and grouped, how administrative tiering and dedicated privileged workstations constrain where those roles may be exercised and which credentials may cross which boundary, how elevation is granted just-in-time rather than as standing access, how OT and legacy systems that cannot support live elevation instead bind privileged access to scheduled maintenance windows, how break-glass emergency access is provisioned and tightly monitored for the rare case normal elevation paths cannot reach, and how third-party vendor support access is approved, scoped, and audited. Where the prior identity capabilities answer who an identity is and how it authenticates, this one answers when and for how long that identity may hold elevated capability.

#### Privileged Access Control

- **Description:** Privileged Access Control establishes the role and group model that governs elevated, security-consequential access. Three pieces make up that model: the platform-provided privileged roles the identity platform ships, the custom privileged roles built to cover administrative needs those do not reach, and the group-based access control baseline that binds those roles to the resources they administer. Defined once here, this privileged role set is the authoritative source that Just in Time Access later activates on demand rather than redefining, while Non-Privileged Access Control (User Identity Protection) governs the corresponding non-elevated half of the program's access model. Scope every privileged role to least privilege, so that elevated capability comes from a deliberate, narrowly defined role rather than a broad administrative grant.
- **NIST Control Mapping:** AC-3(7) (partial), AC-6(5) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-3(7) is cited rather than the bare AC-3 base because this outcome implements precisely a role-based access control policy for elevated access: the platform-defined and custom privileged roles together with the group-based baseline that binds them to resources. The mapping is partial because those elevated roles are only half of that RBAC policy; Non-Privileged Access Control (User Identity Protection) governs the non-privileged roles, and the two outcomes are tracked jointly to satisfy the control. AC-6(5) is cited full because defining the privileged role set and constraining, through the GBAC baseline, which roles may hold elevated capability is exactly the restriction of privileged accounts to organization-defined roles that the enhancement calls for; reducing standing privilege by granting those roles only on demand is a separate matter handled under AC-2(6) by Just in Time Access, outside the scope of AC-6(5). On deployment, the privileged role model is enterprise identity-platform infrastructure, so it applies across cloud, on-premises, hybrid, and isolated enclaves alike but not on the OT and legacy devices themselves, whose privileged maintenance access instead runs through OT/Legacy Scheduled Maintenance-Window Access.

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

#### Privileged Access Workstations and Administrative Tiering

- **Description:** Privileged Access Workstations and Administrative Tiering answers where privileged work may be performed and which credentials may touch which systems, closing the exposure a correctly scoped privileged role still leaves open when an administrator signs in with it from the same workstation they read email on. Partition the estate into administrative tiers by the blast radius of what each tier controls, issue dedicated hardened workstations as the only origin from which the highest tiers may be administered, block a credential from authenticating across a tier boundary, and alert on the violations that would collapse the separation. This outcome constrains the origin and reach of the roles Privileged Access Control defines and Just in Time Access activates, so that an elevated role, however narrowly scoped or briefly held, is never exercised from a device carrying general-purpose internet and email risk.
- **NIST Control Mapping:** AC-6(2) (full), AC-6(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity Platform, Endpoint/Workstation, Compute
- **Security Impact:** High
- **Supplemental Guidance:** AC-6(2) is cited full because the tier model and the logon restrictions that enforce it are precisely the enhancement's requirement that a user holding privileged access use a non-privileged account for nonsecurity functions: an administrator's tier 0 or tier 1 credential cannot authenticate to the tier 2 workstation on which email, browsing, and general productivity happen, so those functions can only be performed with the separate non-privileged account the model requires. It is cited at the enhancement level rather than the AC-6 base because the base's general least-privilege intent is already carried across this domain by the role-scoping and permissions-analysis outcomes, and it does not reopen AC-6(5), which Privileged Access Control holds in full for restricting privileged capability to organization-defined roles: that outcome decides which roles may hold elevated capability, while this one decides from where and with which credential such a role may be used. AC-6(3) is cited partial for Privileged Access Workstation Deployment and Hardening, which authorizes network access to privileged commands only from the dedicated administrative workstations rather than from any host an administrator happens to be sitting at; the claim is partial because the enhancement's obligation to document the compelling operational need for each such access in the security plan is satisfied through the AMP and the program's SSP rather than by this outcome's technical enforcement alone. No configuration-management control is reopened for the workstation build: the PAW's hardened image is produced from the Device and Infrastructure domain's Secure Compute Baselines and defended by its Endpoint Protection agent mechanisms, which hold the CM-2, CM-6, and CM-7-family claims for the endpoint fleet, and this outcome specifies the restricted administrative profile those existing mechanisms deliver rather than building a parallel one. Tiering Compliance Monitoring and Violation Alerting carries no independent citation, being the verification that the AC-6(2) separation actually holds rather than a monitoring control of its own. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because privileged access to OT and legacy equipment runs through the escorted, window-bound path of OT/Legacy Scheduled Maintenance-Window Access rather than through a tiered administrative model those devices cannot participate in; the tier model otherwise applies wherever the identity platform reaches, isolated enclaves included.

##### Administrative Tier Model Definition

- **Description:** Define the program's administrative tier model by assigning every system, service, and privileged role to a tier according to the blast radius of what it controls (identity and directory control planes at tier 0, servers and enterprise applications at tier 1, and end-user workstations and devices at tier 2), and document the model and its tier assignments in the AMP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The tier assignment is the precondition every other activity in this outcome enforces against, and it is made over the privileged roles Privileged Access Control already defined rather than introducing a second role scheme: a role's tier records what it can reach, where its scope records what it may do. What lands an asset at tier 0 is control over the identity fabric itself, so the identity platform, its directory, the PAM tooling, and the certificate authority sit there regardless of how few administrators touch them, since compromise at that tier is recoverable only by rebuilding trust. It is a definition activity rather than an enforcement one, so it is not tagged Automate, and it is event-driven because tier assignments are revised as systems are onboarded and retired rather than on a fixed cadence.

##### Privileged Access Workstation Deployment and Hardening

- **Description:** Issue dedicated privileged access workstations built from a restricted hardened image, with email, general web browsing, and unapproved applications removed, and make them the only origin from which tier 0 and tier 1 administration is permitted.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6(3) (partial) mapping, restricting the origins from which privileged commands may be issued over the network to a known, hardened administrative device rather than any host an administrator is signed in to. Its hardened image is a restricted profile of the Secure Compute Baselines (Baseline Configuration Standards, Device and Infrastructure) the program already maintains and is defended by the same Endpoint Protection agent mechanisms as the rest of the fleet, so no configuration-management or endpoint-protection control is re-claimed here; what this activity contributes is the requirement that administration originate from such a device at all. It is Level 2 because the AC-6(2) credential separation the outcome rests on can be enforced without dedicated hardware, which is what makes that path the mandatory floor and this one the stronger measure above it, and it is High effort and One-Time High cost because separate physical or virtual workstations must be procured, imaged, and sustained for every administrator working at the upper tiers. It is not tagged Automate because it is the standing provisioning and hardening of a device rather than a pipeline-integrated gate.

##### Tiered Credential Isolation Enforcement

- **Description:** Enforce, through logon-restriction policy in the identity platform and on the systems themselves, that a credential belonging to one administrative tier cannot authenticate to a system in another, so that an administrator working across tiers holds a separate account for each and no upper-tier credential is ever exposed on a lower-tier host.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6(2) (full) mapping: denying an upper-tier credential any logon path to a lower-tier system is what forces nonsecurity functions onto the separate non-privileged account the enhancement requires, and the enforcement is bidirectional, since a lower-tier credential reaching an upper-tier system would defeat the separation just as completely. The exposure it prevents is credential theft by reuse, an administrator authenticating to a compromised tier 2 workstation leaves a tier 0 credential or its cached artifacts on a host the attacker already owns. It is a standing enforcement policy rather than a pipeline-integrated gate, so it is not tagged Automate, and it is High effort because separating accounts per tier reaches every administrator's daily workflow and every system's logon-rights configuration rather than a single policy object.

##### Tiering Compliance Monitoring and Violation Alerting

- **Description:** Monitor sign-in and authentication telemetry for logons that cross a tier boundary or that reach an upper-tier system from a device that is not a privileged access workstation, and alert on each so the exposure can be dispositioned and the affected credential rotated.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, being the verification that the outcome's AC-6(2) separation and AC-6(3) origin restriction are actually holding rather than a monitoring obligation of its own; it consumes the sign-in telemetry Identity Platform Protection Tool Deployment (Identity Platform and Management) already produces rather than standing up a second collection path, and it does not reopen that outcome's SI-4(2) claim. A violation is treated as a credential-exposure event and not merely a policy deviation, because an upper-tier credential that has touched a lower-tier host must be assumed disclosed and rotated on that basis. It is tagged Automate because correlating every logon against the tier model is enumeration no administrator performs by hand, and it is Level 2 because the mandatory obligations are met by the model definition and isolation enforcement while this monitoring assures they have not eroded.

#### Just in Time Access

- **Description:** Just in Time Access stands up the privileged access management (PAM) tooling and the time-bound eligibility, activation, and expiration workflow that let an eligible identity elevate a privileged role on demand for a bounded window rather than holding it as standing access. It makes the privileged roles defined by Privileged Access Control something an identity activates when needed and that expires automatically afterward, so that elevated capability exists only for as long as a justified task requires it. Configure eligibility, activation, and expiration so that the default state of every privileged role is inactive and every elevation is an auditable, expiring grant.
- **NIST Control Mapping:** AC-2(6) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-2(6) is cited because time-bound activation and automatic expiration of privileged roles are exactly the runtime, dynamic privilege changes the control describes, in contrast to static standing privileges; it is partial because OT/Legacy Scheduled Maintenance-Window Access is the counterpart that satisfies the same intent for OT and legacy systems that cannot support live, automated elevation, and Permissions Management (Identities and Entitlements Lifecycle) also carries a partial share for its continuous, automated right-sizing of effective permissions; all three are tracked jointly. This outcome activates the privileged roles defined by the sibling Privileged Access Control outcome rather than defining new ones, and it is the owner of the time-bound elevation of privileged entitlements that Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) names as handled separately from its standing-access request path. OT falls to its own scheduled-maintenance-window outcome for live elevation, so Cyber-Physical System (OT/ICS) is excluded; Air-Gapped/Isolated is included because an isolated enclave can run PAM/JIT tooling locally against its own privileged role model.

##### Privileged Access Management Tool Deployment

- **Description:** Deploy the privileged access management (PAM) or privileged identity management capability (whether a dedicated PAM platform or the identity platform's built-in privileged identity management feature) that enforces time-bound eligibility, activation, and expiration of privileged roles.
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

- **Description:** Configure the on-demand activation workflow (requiring justification, any required approval, and step-up authentication at activation time) through which an eligible identity elevates a privileged role for a bounded window.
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

- **Description:** OT/Legacy Scheduled Maintenance-Window Access is the compensating-control counterpart to Just in Time Access for the OT and legacy systems that cannot support live, automated privilege elevation: they have no PAM integration to activate a role on demand and no way to modify a live account without disrupting the operational process the system runs. Instead of on-demand elevation, bind privileged and maintenance access to pre-scheduled, coordinated maintenance windows: request and approve who may work in each window, enable the maintenance account only for the window's duration and disable it automatically at close, inspect the tools and diagnostic equipment the technician brings before any of it is connected, monitor and record the session, provide an approved path for legitimate overruns, and review after the fact what was done against what was authorized. Schedule these windows in coordination with the device-credential rotation that OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection) already ties to maintenance windows, so human maintenance access and device-credential rotation ride the same planned outages rather than imposing two separate disruptions.
- **NIST Control Mapping:** AC-2(6) (partial), MA-3(1) (partial), MA-3(2) (partial), MA-5 (partial)
- **Deployment Type:** On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Compute, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** AC-2(6) is cited jointly with Just in Time Access and Permissions Management (Identities and Entitlements Lifecycle) as a three-way partial. This outcome satisfies the same control intent (privilege exists only for a bounded, purposeful window rather than standing) for the OT and legacy systems that cannot support the live, automated elevation Just in Time Access provides, realizing the dynamic privilege change through scheduled, window-bound account enable/disable rather than on-demand PAM activation; the mapping splits three ways because no single outcome covers the control's full population of systems and privilege types. MA-5 is cited partial for the maintenance-authorization dimension this pattern adds beyond dynamic privilege management: Window-Bound Access Request and Approval establishes who is authorized to perform maintenance in a given window, and Post-Maintenance Access Review and Audit verifies that only authorized personnel acted and only within scope. What holds that mapping to partial is the rest of the maintenance-personnel program, principally the escorting of uncleared personnel, which the PSO owns under JSIG rather than this outcome. MA-3(1) and MA-3(2) are cited partial for Maintenance Tool and Diagnostic Equipment Inspection, split between inspecting the tool itself for unauthorized modification and checking the media and diagnostic programs it carries for malicious code; both are partial because the claim reaches the OT and legacy maintenance population governed here while physical maintenance of the program's facilities and IT hardware remains with the PSO's maintenance program. This outcome coordinates with OT/Legacy Device Identity Controls' Credential Rotation via Maintenance Windows (Non-Person Entity Identity Protection) but governs a different thing: that activity rotates the devices' own credentials on planned windows, whereas this outcome governs the human privileged access riding those same windows, and the two are deliberately scheduled together so a single planned outage serves both. Cloud is excluded because cloud-hosted systems support the live JIT elevation Just in Time Access owns. The retained Deployment Type spans On-Premises, Hybrid, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated: the environments where OT and legacy equipment that cannot support live elevation actually runs, isolated enclaves included, whose maintenance access is equally window-bound.

##### Maintenance Window Scheduling and Change Coordination

- **Description:** Establish the recurring schedule of maintenance windows for OT and legacy systems, coordinate each window with the change-management process and with the device-credential rotation that rides the same windows, and document the window schedule in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the scheduling foundation the rest of the outcome depends on: request/approval, account enablement, and session monitoring all attach to a defined window. It is deliberately coordinated with OT/Legacy Device Identity Controls' Credential Rotation via Maintenance Windows so that human maintenance access and device-credential rotation are planned into the same outage rather than disrupting the operational process twice.

##### Window-Bound Access Request and Approval

- **Description:** Require each person needing maintenance access to request it against a specific scheduled window, and route that request through documented approval that authorizes who may perform maintenance in that window and on which systems.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Establishing who may perform maintenance in a given window is where the authorization half of the outcome's MA-5 (partial) mapping is carried, and this request-and-approval step parallels the one Activation Workflows (Just in Time Access) uses for live elevation.

##### Time-Bound Account Enablement and Automatic Disablement

- **Description:** Enable the maintenance account only at the start of its approved window and disable it automatically at the window's close, so no maintenance account remains active, and therefore usable, outside a scheduled, approved window.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Enabling and then automatically disabling the maintenance account around its pre-scheduled window is what carries the core of the outcome's AC-2(6) (partial) mapping, and it does for OT and legacy systems what Automatic Expiration (Just in Time Access) does for live PAM roles: where that activity deactivates a role at the end of an on-demand window, this one reaches the same time-bound privilege for systems that cannot support live elevation. It is tagged Automate because the disablement is scripted or scheduled enforcement that replaces an administrator remembering to disable the account at window end.

##### Maintenance Session Monitoring and Recording

- **Description:** Monitor and record the privileged actions taken during each maintenance session (session logging or recording of commands and changes) so the activity performed within a window is observable and reviewable after the fact.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Because OT and legacy systems cannot enforce fine-grained authorization on the account during a window, session monitoring and recording is the compensating assurance that what was done stayed within the approved scope, and the session records it produces are the evidence Post-Maintenance Access Review and Audit reviews. The recording and logging here draw on the audit and remote-access logging controls (AU-3, AC-17) owned elsewhere rather than defining their own, and it is not tagged Automate because it is an ongoing observability capability over the session rather than a pipeline gate that replaces a manual review step.

##### Window Extension and Escalation Process

- **Description:** Define the re-approval path for maintenance that legitimately runs past its scheduled window, requiring an explicit extension approval or escalation rather than letting the window's access silently continue, and document the process in the AMP.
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
- **Supplemental Guidance:** This activity closes the loop on the compensating pattern and contributes to both the outcome's MA-5 (partial) mapping (verifying that only authorized personnel acted and only within scope) and its AC-2(6) (partial) assurance that the account did not persist beyond its window. It consumes the session records produced by Maintenance Session Monitoring and Recording and feeds any discrepancy back into the window scheduling and approval process.

##### Maintenance Tool and Diagnostic Equipment Inspection

- **Description:** Inspect every maintenance laptop, programming device, and diagnostic tool brought to an OT or legacy system for improper or unauthorized modification, and scan the media and diagnostic software it carries for malicious code, before any of it is connected to equipment inside the window.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's MA-3(1) (partial) and MA-3(2) (partial) mappings, split by what is being examined: the tool itself is inspected for improper or unauthorized modification, which is MA-3(1), and the media and diagnostic programs it carries are checked for malicious code, which is MA-3(2). Both are partial because the claim covers the OT and legacy maintenance population this outcome governs, while physical maintenance of the program's facilities and IT hardware falls to the PSO's maintenance program under JSIG, the same division the Identity domain applies to PS-7. It closes the specific gap the outcome's own guidance previously named as unowned, and it is the entry control that the compensating pattern otherwise lacks: session monitoring under Maintenance Session Monitoring and Recording observes what a technician does once connected, and Window-Bound Access Request and Approval authorizes who may connect, but neither examines what the technician brings, and a device with no anti-malware agent and no removable-media control has nothing else standing between it and an infected diagnostic laptop. It is Process rather than Technical because the inspection is performed by people at the point of entry, and it is not tagged Automate for the same reason, the malicious-code scan of the technician's media being one step of that human procedure rather than a pipeline gate. It is event-driven because an inspection is performed per arrival rather than on a fixed cadence, and its results are recorded with the window's approval package so Post-Maintenance Access Review and Audit can reconcile what was brought against what was authorized.

#### Emergency Access

- **Description:** Emergency Access provisions the small, tightly controlled set of break-glass accounts that deliver privileged access when the normal elevation path (Just in Time Access's PAM tooling, or the identity platform itself) is unavailable or cannot be reached, as in an identity-platform outage, a network partition, or disaster recovery. It governs how these accounts are created and their credentials sealed, how they are strongly authenticated, how their activated sessions are scope- and time-restricted rather than granted unlimited administrative reach, how every use is alerted on in real time, and how the path is periodically tested so it still works when actually needed. Keep the account population minimal and every activation an immediately reviewable, exceptional event rather than a routine elevation path.
- **NIST Control Mapping:** AC-2(2) (full), AC-2(12) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity platform, Compute
- **Security Impact:** High
- **Supplemental Guidance:** AC-2(2) is mapped full because this outcome is the framework's dedicated home for emergency (break-glass) account management: minimal provisioning, strong authentication, scope- and time-restricted activation with automatic deactivation, and periodic testing. The time-bound temporary-account patterns elsewhere (Just in Time Access role activation, OT/Legacy Scheduled Maintenance-Window Access window-bound accounts) realize their time-boundedness through AC-2(6) Dynamic Privilege Management rather than AC-2(2), so this enhancement is cleanly owned here and not double-claimed, notwithstanding the genuine conceptual overlap with those temporary-account patterns. AC-2(12) is mapped partial: Emergency Account Monitoring and Alerting watches the emergency-account population for use (which for a break-glass account is inherently atypical and immediately noteworthy), while organization-wide account-usage monitoring across all account classes is owned by the Operate pillar's detection capabilities, hence partial. The phishing-resistant multi-factor authentication these accounts require reuses the IA-2(1)/IA-2(2) authenticator-strength policy owned by User Authentication Controls (User Identity Protection) rather than re-mapping those controls here, as Just in Time Access's step-up authentication also does. Cyber-Physical System (OT/ICS) is excluded because break-glass privileged accounts are enterprise identity infrastructure in which OT and legacy devices take no part; their emergency maintenance access instead rides the window-bound path of OT/Legacy Scheduled Maintenance-Window Access. Air-Gapped/Isolated, by contrast, is not merely included but especially load-bearing: an isolated enclave that cannot reach an external identity provider depends on a locally provisioned break-glass path, which is also why Compute appears in Affected Components, since those emergency accounts are often provisioned as local host accounts precisely because the centralized identity platform may be the component that is unavailable.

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
- **Supplemental Guidance:** This activity reuses the phishing-resistant authenticator and multi-factor policy that carries User Authentication Controls' IA-2(1)/IA-2(2) full mappings rather than defining or re-mapping its own, consistent with how Activation Workflows (Just in Time Access) reuses that same policy for step-up authentication. Because the break-glass path exists for the case where the identity platform itself is unavailable, the chosen authenticator must be able to verify without depending on that platform (for example, an offline-capable hardware token), so that a platform outage does not also disable the emergency account's second factor.

##### Adaptive Access Restrictions

- **Description:** Constrain each activated emergency account with restricted permission scope, a time-boxed session, and tighter real-time session controls, and automatically deactivate the session at its time-box so that break-glass access grants only the elevated capability the emergency requires rather than unlimited administrative reach.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Time-boxing the activated emergency session and returning it to its sealed state rather than leaving it live is the automatic-deactivation core of the outcome's AC-2(2) (full) mapping, and it enforces that "emergency" does not mean "unrestricted," since a break-glass account stays scoped and time-limited even once activated. The scope and session constraints applied here are the emergency-path equivalent of the bounded, expiring elevation that Just in Time Access enforces for the normal path.

##### Emergency Account Monitoring and Alerting

- **Description:** Generate a real-time, high-priority alert on any authentication or activation of an emergency account and route it to security operations, so that every break-glass use is surfaced immediately as an exceptional, reviewable event.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Because any use of a break-glass account is by design rare and atypical, its mere use is the atypical-usage signal the control calls for, and that is what carries the outcome's AC-2(12) (partial) mapping; organization-wide account-usage monitoring across all account classes remains with the Operate pillar's detection capabilities. It draws on the SIEM and audit-logging controls (AU-6) owned elsewhere rather than defining its own, and is not tagged Automate because it is an ongoing observability-and-alerting capability rather than a pipeline gate that replaces a discrete manual review step.

##### Emergency Account Testing and Maintenance Procedures

- **Description:** Periodically exercise each emergency account and its documented break-glass procedure to confirm the credentials still function and the path is executable, rotate the credentials after every real or test use, and document the test cadence and results in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity guards against the classic break-glass failure mode (the emergency door welded shut because nobody tested it, its credentials silently expired or its procedure rotted by the time it is actually needed) while deliberately keeping the testing exceptional so it does not normalize routine use of the break-glass path. Rotating the credentials after every real or test use keeps the emergency accounts that AC-2(2) governs both fresh and trustworthy, and reseals them into the vault under the secret-management controls that Emergency Access Account Creation relies on.

#### Access Process for Third-Party Support

- **Description:** Access Process for Third-Party Support governs how an external vendor's or third-party provider's support personnel are granted temporary, scoped access to troubleshoot or maintain a specific system or product they support, such as a network appliance vendor's TAC engineer connecting during an active support case. It approves each engagement per support case, routes it through a workflow that fixes who authorizes it and the scope and duration it grants, and monitors and audit-logs the vendor's session while access is active. Grant this access as a routine, planned, case-bound and time-bound engagement rather than as standing external access, distinct from the internal on-demand elevation of Just in Time Access and the break-glass path of Emergency Access.
- **NIST Control Mapping:** PS-7 (partial), AC-17(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Identity platform
- **Security Impact:** High
- **Supplemental Guidance:** PS-7 is cited partial because this outcome owns only the access-granting, approval-routing, and monitoring slice of external-provider personnel security (establishing and enforcing the access requirements a vendor's support personnel must meet per engagement and monitoring their compliance while access is active), while the broader external-personnel security program (background-investigation and contractual personnel-security terms, transfer/termination notification obligations) is owned by the PSO under JSIG and the Manage pillar's governance content rather than any Protect-pillar outcome. AC-17(1) is cited partial because vendor support is characteristically remote and Vendor Support Access Monitoring and Audit Logging employs automated mechanisms to monitor and control that remote session, an independent partial claim disjoint from the general remote-access-session monitoring fabric that Virtual Desktop Monitoring and Alerting (Secure Remote Access, Network Boundary Security) owns: this outcome's claim covers only the narrower, case-bound population of vendor support sessions, and the two claims are not jointly tracked since each covers its own disjoint session population under the same enhancement. This outcome is distinct from External PKI Trust and Sponsorship (Identity Platform and Management): that outcome admits a standing, sponsored external identity that persists for the life of a partner relationship, whereas third-party vendor support is a short-lived, case-bound engagement stood up for a specific support case and torn down when it closes. A vendor engagement may still ride the same underlying external-identity binding that capability establishes rather than defining a parallel one, but its approval and lifecycle are per-case, not standing. It is likewise distinct from Just in Time Access, which elevates an internal identity's own privileged role, and from Emergency Access, which provisions break-glass accounts for outage scenarios. Cyber-Physical System (OT/ICS) is excluded because vendor maintenance of OT and legacy equipment rides the escorted, window-bound path of OT/Legacy Scheduled Maintenance-Window Access, and Air-Gapped/Isolated is excluded because an isolated enclave has no routine external connectivity for a remote vendor session to operate over.

##### Vendor Support Access Approval

- **Description:** Require each vendor support engagement to be requested against a specific, open support case and route it to an authorized sponsor or approver who determines the vendor engineer's eligibility, the systems in scope, and the time bound of the access, and document the vendor-support access policy in the AMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Applying the access requirements an external provider's support personnel must meet to a specific case, and having an authorized local sponsor accept accountability for the engagement, is the per-engagement half of the outcome's PS-7 (partial) mapping. This is the case-bound counterpart to External User Sponsorship and Local Identity Binding (External PKI Trust and Sponsorship): where that activity vouches for a standing sponsored external identity, this one authorizes a single, time-bound support engagement rather than an enduring relationship.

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
- **Supplemental Guidance:** Employing automated mechanisms to monitor and control the vendor's remote session carries the outcome's AC-17(1) (partial) mapping, and recording that session also serves the monitor-provider-compliance dimension of its PS-7 (partial) mapping; together they close the loop on external support access the way Maintenance Session Monitoring and Recording and Emergency Account Monitoring and Alerting do for their respective access types. It draws on the remote-access and audit-logging controls (AC-17, AU-3, AU-6) owned by the Network and Operate content rather than defining its own, and is not tagged Automate because it is an ongoing observability capability over the session rather than a pipeline gate that replaces a discrete manual review step.

### Account Management Planning

Account Management Planning consolidates the account-management determinations produced across all four of the domain's other capabilities (Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management) into a single governing document rather than leaving each capability's criteria, thresholds, and procedures scattered across separate outcomes. It exists because proofing levels, authenticator policy, session lifetimes, service-account provisioning, OT credential-rotation schedules, just-in-time elevation eligibility, and emergency-access procedures are all account-management decisions in substance, even though they are made by different capabilities; the Account Management Plan (AMP) is where they become one referenceable, AO-facing artifact. The preceding four capabilities each answer a different question about identity: platform, user, non-person entity, or privileged access. This capability answers where all of their governing decisions ultimately live. It spans both authoring that document and verifying the platform still matches it: the Account Management Plan (AMP) outcome produces and maintains the governing document itself, while AMP Compliance Verification periodically checks that identity-platform and PAM tool configuration have not drifted from what it documents.

#### Account Management Plan (AMP)

- **Description:** The Account Management Plan (AMP) is the governing plan-type deliverable for the Identity domain. Identity Platform and Management, User Identity Protection, Non-Person Entity Identity Protection, and Privileged Access Management each hand their determinations, criteria, and procedures to this single authoritative document rather than leaving them scattered across their own outcomes. It is the concrete artifact that operationalizes the program's account-management policy and procedures, giving proofing, credentialing, authentication, lifecycle, elevation, and access-review activities one referenceable source.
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
- **Supplemental Guidance:** This activity is where the determinations produced across all four Identity capabilities are captured, including Identity Assurance Level Determination and Re-Proofing Triggers (Identity Proofing and Enrollment), Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2) (User Authentication Controls), Service Account Creation (Application and Service Account Identities), and Time-Bound Role Eligibility Configuration (Just in Time Access) among others; it is authored once those determinations exist and depends on them rather than defining them from scratch. Its One-Time issuance is thereafter kept current by AMP Periodic Review and Revision.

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
- **Supplemental Guidance:** CA-7 is mapped partial because this outcome owns only the identity/account-management slice of the program's continuous monitoring obligation, verifying that authenticator policy, service-account provisioning, privileged-elevation eligibility, and the other AMP-documented determinations hold true in the live identity platform and PAM tool, while organization-wide continuous monitoring across all control families is owned by the Operate pillar's detection and ConMon capabilities. This outcome consumes the event-level telemetry those Operate capabilities produce (e.g., Comprehensive Audit Logging) as an input for periodic reconciliation rather than generating its own logging pipeline.

##### AMP-to-Configuration Reconciliation

- **Description:** Compare live identity-platform, PAM tool, and account-management configuration against the determinations the AMP documents (assurance-level criteria, authenticator policy, role eligibility and duration, credential-rotation cadence, and similar), and produce a variance report identifying where implementation has drifted from the written plan.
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

## Device and Infrastructure

Device and Infrastructure secures the physical, virtual, and cloud-hosted compute surfaces where identity assertions are exercised and where intrusions most often begin. The domain treats every managed device, image, and platform service as an asset that must be discovered, hardened, monitored, and eventually retired under control. Its scope moves through the asset lifecycle: inventory and discovery, secure provisioning and change control, baseline configuration standards, ongoing policy orchestration, endpoint protection, detection, and response, and the configuration management and vulnerability and patch management planning that consolidate how those provisioning, baseline, drift-monitoring, and flaw-remediation decisions get documented. Baseline work establishes secure compute, storage, platform-service, and OT and legacy device configurations, and the monitoring capabilities detect drift away from those baselines and drive remediation. Endpoint protection and endpoint detection and response provide the active defenses on the device itself, including behavioral anti-malware, host firewalls, EDR and XDR, and device isolation. Vulnerability and patch management, together with compensating controls for unpatchable and legacy assets, close the gap where a device cannot be brought fully to standard.

### Asset Management

Before any baseline, monitoring, or protective control can be applied to an asset, the program has to know the asset exists. Asset Management builds and maintains that authoritative record for everything Endpoint governs (compute, storage, platform services, and OT and legacy devices), splitting the work between active discovery for the general-purpose assets that can run an agent or tolerate scanning and passive discovery for the OT and legacy equipment that cannot. It also assigns every discovered asset an accountable owner through its resource tagging and ownership strategy, and gives the security organization the visibility into that inventory it needs to do its job. Every downstream Endpoint capability, from baseline configuration and policy orchestration to protection, detection, and response, depends on the complete, current inventory this capability produces.

#### Asset Inventory and Discovery

- **Description:** Asset Inventory and Discovery is the active half of Asset Management's inventory: an actively maintained record of the program's non-OT assets (compute, storage, and platform services), kept current through active discovery mechanisms that surface devices the record does not yet account for. It owns the general-purpose asset classes that active scanning and agents can reach directly, leaving the OT and legacy equipment those mechanisms cannot safely touch to its passive sibling, OT/Legacy Passive Protocol-Aware Discovery. Maintain the record continuously and run active discovery on an ongoing basis so that unmanaged or unauthorized devices surface for reconciliation rather than persisting as blind spots.
- **NIST Control Mapping:** CM-8 (partial), CM-8(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-8 is cited at the base rather than an enhancement for the inventory-record obligation itself, because no CM-8 enhancement describes maintaining an authoritative, current component inventory more precisely than the base control's general intent. It is partial because this outcome inventories only the general-purpose asset classes active discovery and agents can reach; the OT and legacy assets those mechanisms cannot safely reach are inventoried by the sibling OT/Legacy Passive Protocol-Aware Discovery, the two splitting CM-8 by asset class and tracking it jointly. CM-8(3) is cited for the active, automated discovery of unmanaged or unauthorized components, and is likewise partial because active scanning cannot reach OT network segments, where the same detection function is carried passively by that sibling outcome; the two are tracked jointly on CM-8(3) as well. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because OT and legacy discovery is owned entirely by that sibling outcome, while Air-Gapped/Isolated is included because active discovery and the inventory record operate within an isolated enclave against its own assets.

##### Endpoint Inventory

- **Description:** Stand up and continuously maintain the authoritative inventory record of the program's compute, storage, and platform-service assets, capturing each asset's identifying attributes and keeping the record current as assets are provisioned, changed, and retired.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This record is the authoritative inventory that carries the outcome's CM-8 (partial) obligation and that downstream Endpoint capabilities read from. Endpoint Discovery feeds it newly found assets, and Passive Discovery-to-Inventory Reconciliation (OT/Legacy Passive Protocol-Aware Discovery) reconciles OT and legacy assets into this same record rather than a separate one. It is not tagged Automate because it is the inventory record itself rather than a discovery or enforcement mechanism; the automation that keeps it current lives in Endpoint Discovery and the passive-discovery activities that feed it.

##### Endpoint Discovery

- **Description:** Deploy active discovery mechanisms (network scanning and agent-based reporting) that continuously probe the environment for compute, storage, and platform-service assets absent from the inventory and flag unmanaged or unauthorized devices for reconciliation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Active scanning and agent reporting are the automated discovery the outcome's CM-8(3) (partial) mapping rests on, hence the Automate tag; the unmanaged and unauthorized devices it surfaces flow into Endpoint Inventory. Its reliance on active probing is precisely why OT and legacy assets, which cannot safely tolerate it, are covered instead by OT/Legacy Passive Protocol-Aware Discovery.

##### Endpoint Asset Inventory Dashboard

- **Description:** Build the dashboard that surfaces inventory coverage, drift between discovered and recorded assets, and the current set of unmanaged or unauthorized devices, giving the security organization an at-a-glance view of inventory completeness.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** It is tagged Visualize as a dashboard that surfaces inventory posture in a consumable form, drawing on the assets recorded by Endpoint Inventory, the unmanaged devices flagged by Endpoint Discovery, and the OT coverage proven by Discovery Coverage Validation Across OT Segments/Conduits rather than computing any of that itself. It is Level 2 because the underlying inventory and discovery obligations are mandatory while the consolidated visualization strengthens rather than establishes ATO posture.

#### OT/Legacy Passive Protocol-Aware Discovery

- **Description:** OT/Legacy Passive Protocol-Aware Discovery covers the OT and legacy assets Asset Inventory and Discovery cannot, standing as its compensating control for equipment that cannot run an agent or safely tolerate active scanning, whose probes can disrupt or crash fragile industrial control systems. Discover these assets passively by deploying network taps and sensors that listen to industrial protocol traffic (Modbus, DNP3, EtherNet/IP, and the like) and fingerprint each device from its communication patterns rather than probing it, then reconcile that discovery data into the same inventory Asset Inventory and Discovery maintains. Validate that passive coverage spans every OT network segment and conduit so that no segment remains a discovery blind spot.
- **NIST Control Mapping:** CM-8 (partial), CM-8(3) (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** CM-8 is cited at the base and marked partial because this outcome inventories the OT and legacy asset classes that Asset Inventory and Discovery's active scanning and agents cannot safely reach, active probes being able to disrupt or crash fragile industrial control systems; the two outcomes split CM-8 by asset class and track it jointly. CM-8(3) is likewise partial: passive protocol-aware fingerprinting and the reconciliation that flags observed-but-unrecorded devices are how unmanaged or unauthorized components are detected on OT segments where active automated detection cannot run. This is the passive half of the CM-8(3) detection function that Asset Inventory and Discovery carries for reachable assets, and the two are tracked jointly. Cloud is excluded from Deployment Type because OT and legacy assets are not cloud-hosted; the passive sensors and taps live on the on-premises, cyber-physical, and air-gapped networks where those assets operate.

##### Passive Sensor/Tap Deployment

- **Description:** Deploy passive network taps and monitoring sensors at the OT network segments and conduits, positioned to observe industrial protocol traffic without injecting packets or otherwise interacting with the monitored devices.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Passivity is the entire point: the taps and sensors listen without transmitting, so discovery never introduces the traffic that could disrupt a fragile control system. This deployment is the sensing substrate that Industrial Protocol-Aware Asset Fingerprinting analyzes, and its coverage is what Discovery Coverage Validation Across OT Segments/Conduits later proves complete, with new sensors placed as OT segments and conduits are added or discovered.

##### Industrial Protocol-Aware Asset Fingerprinting

- **Description:** Configure the passive sensors to parse the industrial protocols in use (such as Modbus, DNP3, and EtherNet/IP) and fingerprint each observed device's identity, type, and firmware from its communication patterns, building an asset record without ever probing the device.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** It is tagged Automate because protocol parsing and pattern-based fingerprinting are performed by the platform, standing in for the manual, probe-based identification that would be unsafe on OT assets; the device records it produces feed Passive Discovery-to-Inventory Reconciliation. Recurring cost is Moderate because protocol-aware OT monitoring platforms typically carry an ongoing subscription distinct from their initial deployment.

##### Passive Discovery-to-Inventory Reconciliation

- **Description:** Reconcile the passively discovered and fingerprinted OT and legacy assets into the authoritative inventory Asset Inventory and Discovery maintains, matching to existing records where they exist and flagging observed-but-unrecorded devices as unmanaged.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is where the outcome's CM-8 (partial) and CM-8(3) (partial) contributions land in the shared inventory: matching fingerprinted assets to Endpoint Inventory records satisfies the OT share of the component inventory, and flagging observed-but-unrecorded devices as unmanaged is the OT-side unauthorized-component detection. Automated matching and flagging stand in for the manual cross-referencing of discovered devices against the inventory of record, hence the Automate tag.

##### Discovery Coverage Validation Across OT Segments/Conduits

- **Description:** Continuously compare the documented OT segment and conduit topology against the segments where sensors actually observe traffic, flagging any segment producing no telemetry as a coverage gap so that no OT segment becomes a discovery blind spot.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The Automate tag reflects a tool-driven check that compares the OT topology of record against observed sensor telemetry and flags unmonitored segments, replacing the manual, segment-by-segment audit that would otherwise be needed to prove coverage; the gaps it surfaces drive additional Passive Sensor/Tap Deployment. Establishing the ground-truth topology it validates against remains OT-engineering work, but the coverage comparison itself is the automated assurance this activity delivers.

#### Resource Tagging and Ownership Strategy

- **Description:** Resource Tagging and Ownership Strategy assigns every discovered asset an accountable owner and organizes the inventory through a consistent tagging taxonomy, layering accountability and classification metadata onto the same inventory Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery populate. Define how assets are grouped, establish the required-tag taxonomy (owner, environment, data classification, and system boundary), and enforce that those tags are applied and kept current as assets are provisioned and changed. This is what turns a bare component inventory into an accountable one, giving every asset a responsible owner and the classification context downstream Endpoint controls depend on.
- **NIST Control Mapping:** CM-8(4) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Endpoint/Workstation, Application/API, OT/ICS Device
- **Security Impact:** Moderate
- **Supplemental Guidance:** CM-8(4) is cited and marked full because assigning every asset an accountable owner and enforcing that the ownership tag stays applied and current is precisely the accountability information CM-8(4) requires the component inventory to carry. It is satisfied in full rather than partially because no other outcome contributes to the accountability-information obligation: the sibling discovery outcomes establish the base CM-8 inventory this metadata sits on, but the accountability enhancement is owned entirely by this outcome. Tagging Enforcement is tool-enforced natively in cloud environments (typically through tag policies applied as policy-as-code) but cannot be applied on-device to the OT and legacy assets that cannot carry such tags; for those assets the ownership and classification metadata is maintained on the inventory record reconciled by OT/Legacy Passive Protocol-Aware Discovery rather than on the device itself, which is why Cyber-Physical System (OT/ICS) remains in Deployment Type even though the enforcement mechanism differs there.

##### Resource Organization

- **Description:** Define the scheme by which discovered assets are grouped and organized (by environment, business unit, and system boundary) so that ownership and policy apply to coherent asset groupings rather than to individual assets one at a time.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity organizes the same inventory the sibling discovery outcomes populate; it supports the outcome's CM-8(4) accountability mapping by giving owners and tags a coherent grouping to attach to, but does not itself carry that obligation, which is why it is Level 2 while the Tagging Framework and Tagging Enforcement that establish and sustain the accountability information are mandatory. The organizing scheme is revisited as environments, business units, and system boundaries change.

##### Tagging Framework

- **Description:** Define the tag taxonomy applied to every asset (required tags such as owner, environment, data classification, and system boundary), establishing the accountable-owner metadata that satisfies the inventory's accountability-information requirement.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity defines the owner tag that carries the outcome's CM-8(4) accountability-information obligation, alongside the environment, data-classification, and system-boundary tags that give downstream controls their asset context; Tagging Enforcement then keeps those tags applied and current. The taxonomy is revised as classification schemes and required-tag needs evolve.

##### Tagging Enforcement

- **Description:** Deploy tool-enforced controls that verify required tags are present and current on every asset, blocking or flagging untagged resources so ownership and classification metadata does not decay as assets are provisioned and changed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The Automate tag reflects tool-driven tag validation and enforcement standing in for the manual auditing of tag presence and currency; this is what keeps the CM-8(4) accountability information the Tagging Framework defines from decaying, sustaining the outcome's full satisfaction of that enhancement over time. In cloud environments this is typically native tag policy applied as policy-as-code that blocks or flags non-compliant resources; the OT and legacy assets that cannot carry such tags are the exception, and for them ownership and classification metadata is maintained on the inventory record reconciled by OT/Legacy Passive Protocol-Aware Discovery rather than enforced on the device.

#### Security Team Visibility

- **Description:** Security Team Visibility grants the security organization the access it needs into the asset-management tooling (the inventory, discovery, and tagging systems Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery maintain) and integrates the asset data those systems hold into the broader security-operations workflow. Grant security personnel least-privilege but sufficient read and audit permissions across that tooling, and feed inventory and tagging data into SOC monitoring, vulnerability management, and incident response so asset context is available where security operations act on it. Its job is the last mile: without it, the inventory the sibling outcomes produce stays siloed in the asset-management plane instead of reaching the security organization's day-to-day operations.
- **NIST Control Mapping:** AC-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity Platform, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** AC-6(1) is cited for the Security Organization Permissions dimension, authorizing security personnel's access to the security-relevant inventory, discovery, and tagging information, and is marked partial because only that access-authorization half of the outcome maps to a discrete control. The Operational Security Integration half is an organizational and process interface that routes asset data into the Operate pillar's SOC, vulnerability-management, and incident-response workflows, which own their own controls rather than being satisfied here; no 800-53 control cleanly covers that operations-integration interface, so rather than force a plausible-sounding identifier onto scope it does not match, that dimension is left to the Operate pillar's content and only the access-authorization dimension is mapped. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because the security-visibility tooling runs in the IT and security-operations management plane rather than on OT/ICS systems, though the OT asset data reconciled by OT/Legacy Passive Protocol-Aware Discovery is among the inventory the security organization gains visibility into.

##### Security Organization Permissions

- **Description:** Grant security personnel least-privilege but sufficient read and audit access across the asset inventory, discovery, and tagging tooling, authorizing the security-relevant access the organization needs to monitor the inventory without over-provisioning administrative rights.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is where the outcome's AC-6(1) (partial) mapping lands, authorizing the security organization's access to the security-relevant inventory, discovery, and tagging information while relying on the Identity pillar's access-management and RBAC machinery to enforce the grants rather than defining its own. Least-privilege scoping keeps read and audit access sufficient for monitoring the inventory without conferring administrative control over the tooling, and access is reviewed and re-granted as security-organization roles change.

##### Operational Security Integration

- **Description:** Feed the asset inventory and tagging data into the security organization's operational workflows (SOC monitoring, vulnerability management, and incident response) so asset context is available where security operations act on it rather than siloed in the asset-management tooling.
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

- **Description:** Secure Resource Provisioning applies secure configuration settings by default at the moment a compute, storage, or platform-service resource is provisioned, so it enters the environment already hardened rather than relying on post-deployment remediation to close the gap. It pairs the automated provisioning mechanisms that bake secure defaults into every new resource with an approval gate that confirms the secure baseline before a resource is deployed, so that no asset is stood up in an insecure default state. This is the entry point of the asset lifecycle, establishing the secure starting posture on which Asset Lifecycle Change Control and every downstream Endpoint protective control then build.
- **NIST Control Mapping:** CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-6(1) is cited rather than the CM-6 base control because Secure-By-Default Provisioning applies secure configuration settings through automated provisioning mechanisms (infrastructure-as-code modules, hardened base images, and landing-zone guardrails) rather than the manual baseline application that keeps Identity Platform Protection's CM-6 (partial) citation (Identity domain) at the base level; the two are independent claims on different asset classes and different control levels, and are not tracked jointly. It is partial because this outcome carries only the provisioning-time automated *application* of secure defaults for general compute, storage, and platform-service resources, while the ongoing automated *management and verification* dimensions of CM-6(1), continuous baseline enforcement and drift detection, are carried jointly with this outcome by Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring (Endpoint Policy Orchestration), the three post-provisioning drift-monitoring outcomes that complete CM-6(1) across its manage, apply, and verify functions for the compute, storage, and platform-service asset classes. Provisioning Approval Workflows carries no independent control citation of its own; it is the approval gate that confirms the CM-6(1) secure baseline is present before deployment rather than a distinct control. Because this capability governs provisioning of compute, storage, and platform-service resources, Cyber-Physical System (OT/ICS) is excluded from Deployment Type: the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery are not provisioned through these mechanisms.

##### Secure-By-Default Provisioning

- **Description:** Configure the provisioning mechanisms (infrastructure-as-code modules, hardened base images, and landing-zone guardrails) so that every compute, storage, and platform-service resource is created with secure configuration settings applied by default, and document the required secure defaults in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is where the outcome's CM-6(1) (partial) mapping actually lands, and is tagged Automate because tool-driven provisioning templates and guardrails apply the secure baseline automatically at creation, replacing the manual post-provisioning hardening that would otherwise be required on every new resource. The secure defaults it enforces are the design decision documented in the CMP; the continuous verification that those settings do not drift after provisioning is owned by Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring (Endpoint Policy Orchestration) rather than here.

##### Provisioning Approval Workflows

- **Description:** Establish the approval workflow that reviews and authorizes a resource provisioning request (confirming the secure-by-default baseline and required tags are in place) before the resource is deployed, and document the approval process in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation; it is the human approval gate that confirms Secure-By-Default Provisioning's CM-6(1) secure baseline before a resource is deployed, in the same way Agent Identity Registration (AI Agent Identities, Identity domain) is a governed-provisioning step that relies on the controls around it rather than citing one itself. It is event-driven and Level 2 because the approval is exercised per provisioning request and strengthens the provisioning gate rather than establishing the secure baseline the mandatory Secure-By-Default Provisioning activity provides.

#### Asset Lifecycle Change Control

- **Description:** Asset Lifecycle Change Control governs every modification to a provisioned compute, storage, or platform-service asset after it enters the inventory, ensuring that no change reaches a resource without being reviewed, risk-assessed, approved, and validated against the secure baseline. It spans the standard change path (approval, impact analysis, and post-change validation) and an expedited emergency path that trades pre-approval for mandatory retrospective review, so that urgent changes are still captured by the change-control record rather than bypassing it. This is what keeps the secure posture Secure Resource Provisioning establishes from eroding one undocumented change at a time.
- **NIST Control Mapping:** CM-3 (full), CM-3(2) (full), CM-4 (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-3 is cited at the base and marked full because Change Approval Workflow and Emergency Change Process together constitute the change-control process itself: reviewing, approving or disapproving, documenting, and, for emergencies, expediting with retrospective review. No other outcome in the framework contributes to that obligation for the program's compute, storage, and platform-service assets. CM-3(2) is cited for Post-Change Configuration Validation, which tests and validates each change and confirms it did not deviate from the secure baseline before the change record is closed. CM-4 is a distinct base control, not a CM-3 enhancement, and is cited for Change Risk Assessment, which analyzes a proposed change's security impact prior to implementation; neither of CM-4's enhancements (separate test environments, verification of controls) describes a pre-change risk analysis more precisely than the base control's intent, so CM-4 is cited at the base. Cyber-Physical System (OT/ICS) is excluded from Deployment Type for the same reason as Secure Resource Provisioning: this capability governs compute, storage, and platform-service assets rather than the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery.

##### Change Approval Workflow

- **Description:** Establish the change approval workflow that routes every proposed change to a provisioned asset through review and documented approval or disapproval, coordinated through the configuration control board, before the change is implemented, and document the workflow in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is where the outcome's CM-3 (full) base obligation lands: the review, approval, and documentation process that governs changes to provisioned assets. It also consumes the impact analysis Change Risk Assessment produces as an input to the approval decision, and is event-driven because approvals are exercised per change request rather than on a fixed cadence.

##### Change Risk Assessment

- **Description:** Analyze each proposed change to determine its potential security impact (affected components, blast radius, and control implications) prior to implementation, and document the impact-analysis criteria and results in the CMP so the approval decision rests on an assessed risk.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The outcome's CM-4 (full) mapping is the impact analysis performed before a change is implemented, and this activity's output is the risk input Change Approval Workflow weighs when approving or disapproving a change. It is not tagged Automate because the impact analysis is an analytical determination rather than a tool-driven scan or gate, even where dependency-mapping tooling assists it.

##### Post-Change Configuration Validation

- **Description:** After a change is implemented, validate that it applied as intended and that the asset still conforms to its secure baseline by running post-change configuration and compliance checks, before the change record is closed, capturing the validation result in the change record.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The outcome's CM-3(2) mapping lands here. It is tagged Automate because tool-driven post-change configuration and compliance validation replaces the manual verification that a change applied correctly and did not drift the asset off its secure baseline; the baseline it validates against is the one Secure-By-Default Provisioning establishes and the Baseline Configuration Standards capability maintains.

##### Emergency Change Process

- **Description:** Define the expedited change path for urgent changes that cannot wait for the standard approval cycle, requiring documented justification at implementation and mandatory retrospective review and impact analysis afterward, and document the emergency-change criteria and after-the-fact review requirement in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This is the emergency variant of configuration change control, carrying part of the outcome's CM-3 (full) obligation. It cites the CM-3 base rather than an enhancement because SP 800-53 Rev 5 provides no CM-3 enhancement specific to expedited or after-the-fact emergency changes; the base control's change-control intent, applied with retrospective rather than prior review, is the most precise available citation. The retrospective review it requires reuses the same Change Approval Workflow and Change Risk Assessment steps applied after implementation rather than before.

#### Resource Decommissioning Governance

- **Description:** Resource Decommissioning Governance ensures that no compute, storage, or platform-service resource leaves the environment without being securely sanitized, deallocated, and stripped of every access path it held, so that neither residual data nor a lingering credential survives its retirement. It also continuously finds resources that still exist in the inventory but have outlived a valid owner, purpose, or business justification (orphaned resources), so they are reconciled back to an owner or driven into the decommissioning process rather than persisting as unaccountable, unmonitored attack surface. This is the terminal stage of the asset lifecycle, closing out the secure posture Secure Resource Provisioning establishes and Asset Lifecycle Change Control sustains so that retirement is as governed as provisioning and change.
- **NIST Control Mapping:** MP-6 (partial), MP-6(1) (partial), CM-8 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** MP-6 is cited at the base for the sanitization action itself: wiping and reclaiming a decommissioned resource so no residual data survives. MP-6(1) covers the governed procedure that reviews, approves, tracks, documents, and verifies each sanitization action. Both are marked partial because this outcome sanitizes the program's compute, storage, and platform-service resources on retirement rather than the full physical-media-disposal breadth MP-6 also spans, and because the access-reclamation dimension of decommissioning (revoking the retired resource's identities, keys, and network access so no access path survives) relies on the Identity pillar's deprovisioning controls rather than being independently controlled here. CM-8 is cited at the base and marked partial for Orphaned Resource Detection as an independent claim, distinct from the CM-8/CM-8(3) joint tracking the Asset Management discovery outcomes carry: those outcomes detect components that are unrecorded or unauthorized, present in the environment but absent from the inventory, whereas an orphaned resource is fully recorded and was authorized and has simply outlived a valid owner, purpose, or justification. Keeping the inventory accurate here means detecting and clearing these stale records rather than surfacing newly found ones. This is the same base control claimed independently by an unrelated, clearly-scoped outcome, in the manner CM-6 is claimed independently by Secure Resource Provisioning and by Identity Platform Protection; it is neither a third voice in the discovery outcomes' joint claim nor a share of the CM-8(4) accountability-tag obligation Resource Tagging and Ownership Strategy owns in full. Cyber-Physical System (OT/ICS) is excluded from Deployment Type for the same reason as the sibling Asset Lifecycle outcomes: this capability governs compute, storage, and platform-service resources rather than the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery, which are retired through vendor and physical processes rather than these mechanisms.

##### Secure Decommissioning Procedures

- **Description:** Establish the procedure that securely retires a resource (sanitizing or wiping its storage so no residual data remains, deallocating the resource, and reclaiming the identities, keys, and network access it held) and that tracks, documents, and verifies each retirement, documenting the decommissioning and sanitization requirements in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The outcome's MP-6 (partial) and MP-6(1) (partial) mappings land here: the sanitization action and the review/approve/track/document/verify governance around it. This activity is scoped to the logical teardown of compute, storage, and platform-service resources; the reclamation of the retired resource's identities, keys, and network access is executed through the Identity pillar's deprovisioning controls, which is why the MP-6 mappings are partial rather than full. It is not tagged Automate because the deliverable is the governed procedure itself rather than a tool-driven enforcement mechanism, even where crypto-erase or automated deprovisioning tooling carries out the sanitization the procedure requires, and it is event-driven because sanitization and reclamation are exercised per retirement rather than on a fixed cadence.

##### Orphaned Resource Detection

- **Description:** Deploy tool-driven detection that continuously scans the inventory for resources that still exist but have lost a valid owner, purpose, or business justification (stale, unattributed, or long-idle resources), and route each finding back to an owner for reconciliation or into the decommissioning procedure, documenting the orphaned-resource criteria and disposition in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity's tool-driven scanning of the inventory for unowned, purposeless, or long-idle resources delivers the outcome's independent CM-8 (partial) mapping, and earns the Automate tag because it replaces the manual audit that would otherwise be needed to find them; the resources it surfaces are recorded and were authorized, distinguishing this detection from the discovery outcomes' CM-8(3) hunt for unrecorded or unauthorized components. Findings are dispositioned by reconciling the resource back to an accountable owner, drawing on the ownership metadata Resource Tagging and Ownership Strategy maintains, or by driving it into Secure Decommissioning Procedures for retirement, closing the loop between detection and decommissioning. It is Level 2 because the mandatory inventory obligation is already met by Asset Management, while clearing recorded resources that have outlived their purpose strengthens accountability and reduces attack surface rather than independently gating ATO.

### Baseline Configuration Standards

Baseline Configuration Standards defines what a secure configuration actually looks like for every class of asset the program operates, translating architecture and configuration frameworks into concrete, deployable baselines (golden images, IaC templates, and cloud landing zones) that Asset Lifecycle's Secure Resource Provisioning applies at creation and that Endpoint Policy Orchestration continuously monitors for drift thereafter. It spans compute, storage, platform-service and application, and OT and legacy device baselines, adapting the same secure-by-design discipline to each asset class's constraints, so that a container golden image and an OT vendor hardening guide both express the same underlying intent even though they look nothing alike. Where Secure Resource Provisioning answers how a resource gets its secure defaults, this capability answers what those defaults are.

#### Secure Configurations

- **Description:** Secure Configurations establishes the framework and methodology layer from which every concrete secure baseline is derived: adopting the reference architecture and configuration-hardening frameworks the program's baselines are built on, defining the cloud landing zone scaffolding new resources deploy into, and building the infrastructure-as-code mechanism that encodes those decisions as repeatable, deployable infrastructure. It does not itself produce any specific asset's golden image or baseline; that work belongs to Secure Compute Baselines and its sibling outcomes, which consume the frameworks, landing zones, and IaC mechanism this outcome establishes. Adopt and document the frameworks first, then stand up the landing zones and IaC templates that carry them into every environment, so that downstream baselines express a single, consistent secure-by-design intent rather than each being invented from scratch.
- **NIST Control Mapping:** CM-2 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 is cited at the base and marked partial because this outcome owns only the baseline-configuration framework and methodology (the reference architecture, configuration-hardening frameworks, landing zones, and IaC mechanism from which baselines are built), while the concrete, per-asset-class baselines CM-2 also requires are produced by Secure Compute Baselines and the other sibling outcomes in this capability. Those siblings each claim CM-2 (partial) independently for their own asset class (compute, storage, platform services and applications, OT and legacy devices); these are independent claims scoped to clearly different work, not a single jointly-tracked obligation, in the same manner CM-6 is claimed independently by Secure Resource Provisioning and by Identity Platform Protection. Cloud Landing Zones applies only to cloud environments and is therefore narrower than the outcome-level Deployment Type, which stays broad because the reference architecture, configuration frameworks, and IaC templates also cover on-premises, hybrid, and air-gapped deployments. Cyber-Physical System (OT/ICS) is excluded because the framework layer here targets the general compute, storage, platform-service, and application asset classes; OT and legacy device baselines are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

##### Architecture Frameworks

- **Description:** Adopt and document the program's secure reference architecture: the authoritative set of architectural patterns, trust boundaries, and design standards the program's secure baselines are built to conform to.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity, together with Configuration Frameworks, establishes the framework basis that carries the outcome's CM-2 (partial) mapping; it sets the architectural intent Cloud Landing Zones and Infrastructure-as-Code (IaC) Templates then encode and that every downstream baseline conforms to. It is event-driven because the reference architecture is revised as the program's technology stack and approved patterns evolve rather than on a fixed cadence.

##### Configuration Frameworks

- **Description:** Select, tailor, and document the configuration-hardening frameworks the program's baselines derive from (such as CIS Benchmarks and DISA STIGs), establishing the authoritative source of the hardening settings each concrete baseline applies.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping alongside Architecture Frameworks, providing the hardening-standard source Secure Compute Baselines and the sibling baseline outcomes each apply to their own asset class. It is not tagged Automate because selecting and tailoring the framework is a definition activity; the automated application and scanning of these settings live downstream in Secure Resource Provisioning and Endpoint Policy Orchestration. It is event-driven because new benchmark and STIG versions are adopted as they are released rather than on a fixed calendar.

##### Cloud Landing Zones

- **Description:** Define and build the cloud landing zone architecture: the hardened account, subscription, and network scaffolding, with its policy-as-code guardrails, into which new cloud resources are deployed already inside a governed security boundary.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Tagged Automate because the landing zone's guardrails are policy-as-code that continuously constrains and enforces the security boundary new resources land in, rather than a one-time manual configuration; these are the landing-zone guardrails Secure-By-Default Provisioning applies at resource creation. This activity is cloud-only, which is why the outcome's Deployment Type is broader than this single activity: the reference architecture, configuration frameworks, and IaC templates it sits alongside also cover on-premises, hybrid, and air-gapped deployments.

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

- **Description:** Secure Compute Baselines applies the framework layer Secure Configurations establishes to the program's compute assets, producing the concrete, hardened baselines each compute form factor is built from: virtual desktop and virtual machine golden images, container golden images, and the secure baseline for the container orchestration platform. Each baseline conforms to the adopted reference architecture and configuration-hardening frameworks and strips the compute asset to only its mission-essential functionality, so that every desktop, VM, container, and cluster starts from a known-hardened state. Secure Resource Provisioning deploys these hardened baselines at creation; confirming a running asset still matches one afterward is Endpoint Policy Orchestration's job.
- **NIST Control Mapping:** CM-2 (partial), CM-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 is cited at the base and marked partial: the compute-specific slice it owns here is the golden images and orchestration baseline for the program's compute assets, scoped independently from Secure Configurations' claim on the framework and methodology and from the storage, platform services and applications, and OT and legacy device baseline outcomes, each of which claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. CM-7 is cited at the base and marked partial because hardening each compute baseline down to mission-essential services, ports, and software is exactly CM-7's least-functionality concern; it is cited at the base rather than an enhancement because building least functionality into the baseline image is the base control's intent, while CM-7's enhancements describe downstream runtime enforcement: periodic review of functions (CM-7(1)) is owned by Unapproved Service Usage Monitoring and Alerting (Endpoint Policy Orchestration), and program-execution prevention and software allowlisting (CM-7(2), CM-7(5)) by Endpoint Protection. Those siblings carry the rest of the least-functionality obligation. Storage, database, platform-service, and application baselines are deliberately out of scope here (they belong to the sibling Secure Storage Baselines and Secure Platform Services and Application Baselines outcomes), and Cyber-Physical System (OT/ICS) is excluded from Deployment Type because OT and legacy device baselines are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

##### Virtual Desktop Golden Image

- **Description:** Build and harden the golden image for the program's virtual desktop infrastructure, applying the adopted configuration-hardening framework and removing unnecessary services, software, and ports, and maintain it as the authoritative VDI baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity delivers a hardened, least-functionality baseline for the virtual desktop form factor, contributing to the outcome's CM-2 (partial) and CM-7 (partial) mappings. It is not tagged Automate because the deliverable is the baseline image definition itself, a configuration artifact; the automated application of this image at provisioning is owned by Secure-By-Default Provisioning and the automated drift scanning against it by Endpoint Policy Orchestration. It is event-driven because the image is re-baselined as framework versions, approved software, and security patches change.

##### Virtual Machine Golden Images

- **Description:** Build and harden the golden base images for the program's server and workload virtual machines (one per approved OS platform), applying the configuration-hardening framework and stripping each to only mission-essential functionality, and maintain them as the authoritative VM baselines.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** These images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the virtual-machine form factor and are the hardened base images Secure-By-Default Provisioning deploys. They are re-baselined as OS releases, framework versions, and security patches require, which is why the ConMon cadence is event-driven rather than fixed.

##### Container Golden Images

- **Description:** Build and harden the program's base container images (minimal, framework-conformant images with unnecessary packages, shells, and services removed), from which application images are layered, and maintain them as the authoritative container baselines in the trusted registry.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** These base images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the container form factor; a minimal base image stripped of unnecessary packages, shells, and services is least functionality applied at the image layer. The build-time image scanning that gates images is owned elsewhere (the Application domain's pipeline security and Endpoint Policy Orchestration's compliance scanning) rather than by this baseline-definition activity.

##### Container Orchestration Secure Baselines

- **Description:** Define the secure baseline for the container orchestration platform (the hardened control-plane and node configuration, Pod Security Standards, default network policies, and RBAC defaults for the program's clusters) and maintain it as the authoritative orchestration baseline (e.g., a hardened Kubernetes configuration).
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the orchestration platform: a hardened control-plane, node, Pod Security, network-policy, and RBAC configuration that constrains the cluster to only necessary functions. It is not tagged Automate because the deliverable is the baseline definition; the admission-controller and policy-engine enforcement that applies it at runtime is exercised through Endpoint Policy Orchestration and the Application domain rather than defined here.

#### Secure Storage Baselines

- **Description:** Secure Storage Baselines takes that same framework and defines the concrete secure baseline configurations for the program's data-repository services: cloud object and file storage and managed database services. These baselines govern the storage and database service's own configuration surface: blocking public access, enforcing private network isolation, and enabling access and audit logging, so that every bucket, share, and database instance starts from a known-hardened, non-exposed state. They deliberately do not cover encryption of the data itself, which is a complementary concern owned by the Data domain's Default Data at Rest Encryption outcome. Provisioning applies these defaults the moment a bucket, share, or database is created, and drift away from them afterward is what Endpoint Policy Orchestration watches for.
- **NIST Control Mapping:** CM-2 (partial)
- **Deployment Type:** Cloud, Hybrid
- **Affected Components:** Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 is cited at the base and marked partial. What this outcome owns is the storage- and database-specific slice of the baseline-configuration obligation: the secure default configurations for the program's cloud object storage, file storage, and managed database services. That claim is scoped independently to the storage and database asset class, separate from Secure Configurations' claim on the framework and methodology and from the compute, platform services and applications, and OT and legacy device baseline outcomes, each of which claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. This outcome's scope is the storage and database service's own configuration surface (access exposure, network isolation, and audit logging), not encryption of the data it holds; default encryption of data at rest is a complementary concern owned by the Data domain's Default Data at Rest Encryption outcome and is deliberately not duplicated here. CM-7 is not claimed because these baselines govern secure default settings and exposure rather than stripping installed functions down to a least-functionality set. Deployment Type is scoped to Cloud and Hybrid because both activities target cloud-native storage and database services; an equivalent on-premises or air-gapped storage baseline would be a separate concern outside these two cloud-service activities.

##### Cloud Storage Secure Baselines

- **Description:** Define and maintain the secure baseline configuration for the program's cloud object and file storage services (blocking public access by default, enforcing private network isolation, and enabling access and audit logging), as the authoritative storage-service baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the object- and file-storage service class. It is not tagged Automate because the deliverable is the baseline configuration definition itself; the automated application of these settings at provisioning is owned by Secure-By-Default Provisioning and the drift scanning against them by Endpoint Policy Orchestration. Encryption of the objects and files the service holds is out of scope here and is owned by the Data domain's Default Data at Rest Encryption outcome. It is event-driven because the baseline is revised as the provider's storage-service features and the adopted configuration framework change.

##### Cloud Database Secure Baselines

- **Description:** Define and maintain the secure baseline configuration for the program's managed database services (disabling public network exposure, enforcing private connectivity and firewall restrictions, and enabling native audit and diagnostic logging), as the authoritative database-service baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the managed-database service class. It enables the database service's own native audit and diagnostic logging as a secure default; aggregation and analysis of those logs are owned by the Operate pillar rather than defined here, and encryption of the stored data, including transparent data encryption, belongs to the Data domain's Default Data at Rest Encryption outcome. It is event-driven because the baseline is revised as the managed-database offering's features and the adopted configuration framework change.

#### Secure Platform Services and Application Baselines

- **Description:** Secure Platform Services and Application Baselines extends the same framework to the cloud service categories beyond compute and storage (managed platform services, PaaS offerings, and serverless functions) and to the infrastructure- and runtime-configuration surface of the applications the program hosts. These baselines harden how a platform service or an application is deployed and configured on its hosting platform: disabling unnecessary features and default public endpoints, stripping sample content and unneeded management interfaces, and enforcing secure default settings, so that each service and application starts from a known-hardened state. They are distinct from the Application domain's code-level SDLC security controls, which secure the application's code rather than its hosting configuration. Provisioning bakes these settings in at deployment time; catching a platform service or application that has since drifted off them is Endpoint Policy Orchestration's job.
- **NIST Control Mapping:** CM-2 (partial), CM-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 is cited at the base and marked partial for the platform-service- and application-configuration slice of the baseline-configuration obligation this outcome owns: the secure default configurations for managed cloud platform services and for how applications are deployed and configured on their hosting platform. That claim is independent and scoped to this asset class, distinct from Secure Configurations' claim on the framework and methodology and from the compute, storage, and OT and legacy device baseline outcomes, each of which claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. CM-7 is cited at the base and marked partial because disabling unnecessary platform-service features, default public endpoints, and default integrations, and stripping application-hosting runtimes of sample content and unneeded management interfaces, is exactly CM-7's least-functionality concern applied at the platform and application-hosting layer, making this outcome a second independent CM-7 (partial) claimant alongside Secure Compute Baselines. It is cited at the base rather than an enhancement because building least functionality into the baseline is the base control's intent, while CM-7(1)'s periodic review of enabled functions is owned by Unapproved Service Usage Monitoring and Alerting (Endpoint Policy Orchestration). This outcome is scoped to infrastructure- and runtime-configuration baselines, not application code security: SAST, dependency scanning, and the rest of the SDLC-focused controls belong to the Application domain and are deliberately not duplicated here. Cloud Platform Services Secure Baselines is cloud-only, which is why the outcome-level Deployment Type is broader than that single activity: Secure Application Baselines also applies to on-premises, hybrid, and air-gapped application deployments.

##### Cloud Platform Services Secure Baselines

- **Description:** Define and maintain the secure baseline configurations for the program's managed cloud platform services (PaaS offerings, serverless functions, and managed integration and messaging services), disabling unnecessary features and default public endpoints and enforcing least-privilege service settings and private connectivity, as the authoritative platform-service baselines.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** These baselines contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the managed-platform-service class; disabling unnecessary service features and default public endpoints is least functionality applied at the platform-service layer. This activity is cloud-only, which is why the outcome's Deployment Type is broader than this single activity. It is event-driven because the baselines are revised as the provider's platform-service features and the adopted configuration framework change.

##### Secure Application Baselines

- **Description:** Define and maintain the secure infrastructure- and runtime-configuration baseline for how applications are deployed on their hosting platform (hardened application-server, web-server, and runtime settings, disabled sample and default content, and restricted management interfaces), as the authoritative application-hosting baseline, distinct from the Application domain's code-level security controls.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the application-hosting configuration surface: a hardened runtime, disabled default content, and restricted management interfaces are least functionality applied at the hosting layer. Its scope is the application's deployment and runtime configuration, not its code: SAST, dependency and container-image scanning, and the rest of the SDLC-focused controls are owned by the Application domain and are not repeated here. Unlike the cloud-only Cloud Platform Services Secure Baselines, this activity applies across on-premises, hybrid, and air-gapped application deployments as well, which is why the outcome-level Deployment Type spans all four environments. It is event-driven because the baseline is revised as runtime versions, the adopted configuration framework, and approved application-platform settings change.

#### Secure OT/Legacy Device Baselines

- **Description:** Secure OT/Legacy Device Baselines extends the same baseline-configuration discipline the sibling outcomes bring to IT assets to the operational-technology and legacy devices that cannot be hardened through the generic CIS and STIG benchmarks those outcomes rely on and that, in many cases, cannot be configured directly at all. Adopt the device vendor's own published hardening guidance as the baseline where a device can be configured, define a baseline of compensating controls around the devices that cannot, and establish the approved firmware and patch level for each device model as a documented standard. Build and maintain these baselines so that the OT and legacy asset class starts from a known-good, vendor-appropriate posture that Endpoint Policy Orchestration can then monitor actual devices against, just as the compute, storage, platform-service, and application baselines do for reachable IT assets.
- **NIST Control Mapping:** CM-2 (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 is cited at the base and marked partial for the OT- and legacy-device slice of the baseline-configuration obligation this outcome owns: the vendor hardening baselines, compensating-control baselines, and firmware/patch-level baselines for the program's OT and legacy asset class. This is the fifth independent CM-2 (partial) claimant in this capability, scoped to that asset class and distinct from Secure Configurations' claim on the framework and methodology and from the compute, storage, and platform services and applications baseline outcomes, each of which claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. The OT-specific twist is that a non-agentable device that cannot itself be configured still receives a documented baseline under CM-2, realized as the baseline of compensating controls required around the device rather than as settings applied on it, which is the honest reading of "baseline configuration" for hardware that cannot hold one natively. Those compensating-control mechanisms themselves (network-based device identity verification, gateway-based credential proxying, and passive protocol-aware monitoring) are owned by OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection, Identity domain) and OT/Legacy Passive Protocol-Aware Discovery (Asset Management, Device and Infrastructure domain); this outcome defines what the compensating-control baseline requires and formalizes it into a documented standard, it does not re-implement those mechanisms. CM-7 is not separately claimed as it is by the compute and platform-service baseline siblings because the vendor's hardening guide is adopted wholesale as the device's baseline configuration rather than the program conducting its own least-functionality stripping, and CM-8 is not reopened for the firmware/patch baseline because that is a configuration-baseline concern rather than the component-existence concern already carried jointly by Asset Management's OT/legacy discovery outcomes and by Resource Decommissioning Governance's Orphaned Resource Detection. This is the one outcome in Baseline Configuration Standards whose Deployment Type includes Cyber-Physical System (OT/ICS), the named destination for the OT/legacy baseline exclusions the four sibling outcomes each defer here, scoped to On-Premises, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated because OT and legacy equipment runs in those environments rather than being cloud-hosted.

##### OT/ICS Vendor Hardening Guide Adoption

- **Description:** Adopt and document the OT and ICS device vendors' own published, device- and model-specific hardening guides as the authoritative secure baseline for each OT and legacy device that can be configured directly, in place of the generic CIS and STIG benchmarks the IT-asset baselines derive from.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity does for OT and legacy devices what Configuration Frameworks does for IT assets, carrying the outcome's CM-2 (partial) mapping for the OT and legacy devices that can be hardened directly; it is sourced from the device vendor rather than a generic industry benchmark because OT devices' safe configuration options are vendor- and model-specific in a way IT assets' are not, and applying a generic benchmark could disable functions the process depends on. It covers only the configurable subset of the asset class (the devices that can carry no vendor-hardenable configuration at all are handled by Compensating Control Baseline Definition instead), and it is event-driven because vendor hardening guides are adopted and revised as the vendor publishes new versions rather than on a fixed cadence.

##### Compensating Control Baseline Definition (non-agentable devices)

- **Description:** For the OT and legacy devices that cannot be hardened or configured directly at all, define and document the baseline of compensating controls required around each device (network-layer isolation, gateway-based protection, and passive monitoring) that stands in for the device-level baseline the device itself cannot support.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping for the non-agentable devices that no vendor hardening guide reaches or that are too fragile or constrained to modify: the baseline still exists, but it is expressed as the required controls around the device rather than settings on it. It draws on the compensating-control mechanisms other outcomes already implement, passive protocol-aware monitoring from OT/Legacy Passive Protocol-Aware Discovery (Asset Management) and network-based device identity verification and gateway-based credential proxying from OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection), and formalizes them into a documented standard rather than re-defining those mechanisms; its deliverable is what the compensating-control baseline requires for a given device class, which is why the control type is Documentation.

##### Firmware Version and Patch-Level Baseline Tracking

- **Description:** Establish and maintain the approved firmware version and patch level for each OT and legacy device model as a documented baseline, so that downstream drift and compliance monitoring has a known-good version standard to check actual devices against, distinct from applying the patches themselves.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's CM-2 (partial) mapping: the approved firmware and patch level is a configuration-baseline concern, which is why it maps to CM-2 rather than reopening CM-8. Component-existence inventory for the OT and legacy asset class is already carried jointly by Asset Management's discovery outcomes and by Resource Decommissioning Governance's Orphaned Resource Detection; this activity baselines the version each device should be at rather than tracking whether the device exists. It owns knowing and documenting what the correct baseline version should be; actually applying firmware and patches to reach it is a separate vulnerability- and patch-management concern owned by the Vulnerability and Patch Management outcome later in Endpoint Policy Orchestration, and checking live devices against this documented baseline is the OT Baseline Configuration Drift Detection (Passive/Read-Only) outcome's passive drift monitoring. It is event-driven because the approved baseline version is revised as vendors release new firmware and the program approves it.

### Endpoint Policy Orchestration

Endpoint Policy Orchestration is where the static baselines Baseline Configuration Standards defines, and Asset Lifecycle's Secure Resource Provisioning applies at creation, become a continuously enforced posture rather than a one-time snapshot. It manages endpoint device compliance through a unified endpoint management platform, restricts and monitors for unnecessary or unapproved services, watches every asset class's live configuration for drift away from its documented baseline, and manages the vulnerability and patch lifecycle for everything that baseline covers. Where an IT asset can be automatically remediated back to its baseline, this capability closes that loop directly; where an OT or legacy device cannot be remediated the same way, it falls back to passive, read-only drift detection with human notification; and where a device cannot be patched at all, compensating controls, largely inherited from the network and environment domain, substitute for the fix that isn't possible. This is the capability that keeps "secure by default" from decaying into "secure at creation only."

#### Endpoint Compliance

- **Description:** Endpoint Compliance manages the configuration compliance of the program's managed end-user devices (laptops, desktops, and mobile devices) through a unified endpoint management platform, turning the end-user-device baselines Baseline Configuration Standards defines and Secure Resource Provisioning applies into a continuously verified device posture. Stand up the UEM/MDM platform and enroll every managed device under it, define what a compliant device is, scan enrolled devices against that definition, and remediate the ones that fall out of compliance. This is the end-user-device arm of ongoing configuration enforcement, scoped to the managed device fleet rather than the server, cloud, and platform-service configuration that later outcomes in this capability watch for drift.
- **NIST Control Mapping:** CM-6(1) (partial), CM-6(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** CM-6(1) is cited rather than the CM-6 base control because the UEM platform automatically applies, manages, and verifies configuration settings on managed end-user devices, the automated triad CM-6(1) names, which the base control does not capture as precisely. It is marked partial because this is the Endpoint/Workstation share of a program-wide CM-6(1) obligation, an independent claim scoped to managed end-user devices via UEM, distinct from Secure Resource Provisioning's CM-6(1) (partial) claim, which covers only the provisioning-time application dimension for compute, storage, and platform-service resources (a different asset class and a narrower dimension). This outcome is deliberately not tracked jointly with the server, cloud, and platform-service configuration-drift outcomes that will later populate this capability: those will carry their own asset classes' ongoing configuration monitoring and be grouped separately, while this outcome stands alone on the UEM-managed end-user device fleet. CM-6(2) is cited at the enhancement level and marked partial for the Compliance Remediation activity's automated response to non-compliant devices; responding to a device's drifted or unauthorized configuration is precisely CM-6(2)'s scope, more so than the CM-6 base. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because these are managed end-user devices rather than OT or legacy equipment; ongoing configuration monitoring for the non-agentable OT and legacy asset class is handled by later passive drift-detection content in this capability, not through UEM enrollment.

##### Unified Endpoint Management

- **Description:** Stand up the unified endpoint management (UEM/MDM) platform and enroll the program's managed laptops, desktops, and mobile devices under it, establishing the platform that automatically applies and enforces device configuration policy across the enrolled fleet.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This platform is the management-and-application substrate the outcome's CM-6(1) (partial) mapping rests on: it continuously pushes and enforces the device configuration policy Compliance Policy Definitions specifies, standing in for manual, device-by-device configuration, which is why it is tagged Automate. Compliance state for the devices it enrolls is evaluated by Configuration Compliance Scanning and acted on by Compliance Remediation; recurring cost is Moderate because UEM/MDM platforms typically carry an ongoing per-device subscription distinct from their initial deployment.

##### Compliance Policy Definitions

- **Description:** Define the compliance policy the UEM platform evaluates each managed device against (disk encryption enabled, passcode and screen-lock complexity, minimum OS and patch level, jailbreak or root status, and required security agents present), and document those compliance criteria in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** These definitions are the device-configuration baseline the outcome's CM-6(1) (partial) mapping enforces, derived from the end-user-device baselines Baseline Configuration Standards establishes and expressed as the concrete compliance rules the UEM platform checks. It is not tagged Automate because defining the compliance criteria is a definition activity; the automated evaluation and enforcement of those criteria live in Configuration Compliance Scanning and Compliance Remediation. It is event-driven because the policy is revised as approved OS versions, patch levels, and device-security requirements change.

##### Configuration Compliance Scanning

- **Description:** Continuously evaluate every enrolled device against the defined compliance policy and flag each non-compliant device, so that drift away from the device baseline surfaces as an actionable compliance state rather than going unnoticed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the verification dimension of the outcome's CM-6(1) (partial) mapping and is tagged Automate because the UEM platform evaluates device compliance state automatically, replacing manual per-device inspection; the non-compliant devices it flags are what Compliance Remediation acts on. Its check is against the compliance policy Compliance Policy Definitions maintains rather than a baseline it derives itself.

##### Compliance Remediation

- **Description:** Remediate non-compliant devices automatically by re-pushing the required configuration, and where a device cannot be brought back into compliance, quarantine or block its access through conditional access until it is, documenting the remediation actions and enforcement thresholds in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-6(2) (partial) mapping: responding to a device's drifted or unauthorized configuration by re-enforcing policy or cutting off access is precisely CM-6(2)'s respond-to-unauthorized-changes function, cited as an enhancement because it describes the automated response more precisely than the CM-6 base. It is tagged Automate because remediation and conditional-access enforcement are driven by the UEM platform rather than manual intervention, acting on the non-compliant devices Configuration Compliance Scanning flags; the conditional-access blocking it invokes is enforced through the Identity pillar's machinery rather than redefined here. The remediation thresholds and the actions taken at each are the policy decision documented in the CMP.

#### Policy Service Restrictions

- **Description:** Policy Service Restrictions governs which network-facing and operating-system-level services, ports, and protocols are permitted to run on the program's assets, and the scope across which that restriction is enforced. Where Baseline Configuration Standards strips least functionality into each baseline image at build time, this outcome maintains the ongoing policy for what may run across the live environment, so that the permitted-service set is a governed, enforceable standard rather than an implicit property of whatever a host was last imaged from. It is the policy layer the Unapproved Service Usage Monitoring and Alerting outcome checks live assets against.
- **NIST Control Mapping:** CM-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-7 is cited at the base and marked partial because this outcome owns a distinct dimension of least functionality: the ongoing, environment-wide policy governing which services, ports, and protocols are allowed to run on live assets, and the enforcement scope for that policy. That claim is independent of the CM-7 (partial) claims Secure Compute Baselines and Secure Platform Services and Application Baselines carry in Baseline Configuration Standards, which build least functionality into each baseline image and configuration at definition time; this outcome instead maintains the runtime policy those baselines are measured against once assets are live, the same way Secure Resource Provisioning's CM-6(1) provisioning-time "apply" dimension is distinct from this capability's ongoing "manage and verify" dimension of the same control. It is cited at the base rather than an enhancement because defining the permitted-service policy and its enforcement scope is the base control's least-functionality intent; the periodic review of the live environment against this policy is CM-7(1) and is owned by the complementary Unapproved Service Usage Monitoring and Alerting outcome, while program-execution prevention and software allowlisting (CM-7(2), CM-7(5)) are owned later by Endpoint Protection. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because this policy targets the configurable IT asset classes whose services can be governed directly; the OT and legacy asset class is handled through its own vendor-hardening baselines and passive monitoring rather than a service-restriction policy applied on the device.

##### Service Restriction Policy Framework

- **Description:** Define the service restriction policy for the program (the permitted set of network-facing and operating-system-level services, ports, and protocols, and the prohibited or nonsecure ones), and document it as the authoritative least-functionality standard in the CMP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This framework is the least-functionality policy the outcome's CM-7 (partial) mapping rests on, derived from the mission-essential service sets the Baseline Configuration Standards outcomes establish and expressed as the environment-wide standard for what may run on live assets. It is not tagged Automate because defining the permitted-service policy is a definition activity; the automated review of live assets against it is owned by Unapproved Service Detection. It is event-driven because the permitted-service set is revised as approved services, protocols, and mission needs change.

##### Policy Scope and Enforcement

- **Description:** Determine which asset classes and environments the service restriction policy binds to and the enforcement points that apply it (host-based firewalls, service managers, and platform service controls), and document that scope and enforcement approach in the CMP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity completes the outcome's CM-7 (partial) mapping by fixing where the permitted-service policy applies and through which enforcement mechanisms, so the policy is a bounded, enforceable standard rather than an abstract list. It defines the enforcement scope; the continuous review of live assets against that scope is carried by Unapproved Service Usage Monitoring and Alerting, and it is event-driven because scope and enforcement points are revised as the asset footprint and available enforcement mechanisms change.

#### Unapproved Service Usage Monitoring and Alerting

- **Description:** Unapproved Service Usage Monitoring and Alerting is the review-and-detection half of least functionality: it periodically examines the live environment for unnecessary, nonsecure, or unapproved services, ports, protocols, and software still running against the Policy Service Restrictions standard, then alerts on and routes those findings for disposition. It turns the permitted-service policy from a static document into a continuously checked posture, surfacing services that were never approved, were re-enabled after imaging, or have since become nonsecure. This is the outcome that catches least-functionality drift on live assets, complementing the baseline-time hardening the Baseline Configuration Standards outcomes perform.
- **NIST Control Mapping:** CM-7(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-7(1) is cited at the enhancement level rather than the CM-7 base because reviewing the live environment to identify unnecessary and nonsecure functions, ports, protocols, software, and services is exactly what the enhancement names, more precisely than the base control's general least-functionality intent. This outcome is the concrete fulfillment of the CM-7(1) forward reference made by Secure Compute Baselines and Secure Platform Services and Application Baselines (Baseline Configuration Standards), which build least functionality into their baselines under CM-7 (base) and defer the periodic-review dimension here. It is marked partial because this outcome owns the review-identify-and-alert dimension of CM-7(1); the terminal disable-or-remove disposition of a flagged service is executed through the response routing it feeds and the capability's later vulnerability and patch content rather than closed automatically here. It maps only to CM-7(1) and deliberately does not claim CM-7(2) or CM-7(5) (program-execution prevention and software allowlisting), which are owned later by Endpoint Protection, and it checks live assets against the policy Policy Service Restrictions maintains rather than deriving its own permitted-service set. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because this review targets configurable IT assets whose running services can be enumerated directly; unapproved-activity detection for the non-agentable OT and legacy asset class is handled by passive protocol-aware monitoring elsewhere rather than through this review.

##### Unapproved Service Detection

- **Description:** Periodically scan the live environment to enumerate running services, listening ports, and installed software on the program's assets and flag any that fall outside the service restriction policy as unnecessary, nonsecure, or unapproved.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the review-and-identify dimension of the outcome's CM-7(1) (partial) mapping and is tagged Automate because tool-driven service, port, and software scanning enumerates the live environment automatically, replacing manual host-by-host inspection; the out-of-policy services it flags are what Alert and Response Workflows acts on. Its check is against the permitted-service policy Policy Service Restrictions maintains rather than a standard it derives itself.

##### Alert and Response Workflows

- **Description:** Route the out-of-policy services Unapproved Service Detection flags into automated alerts and a defined response and disposition workflow, and document the severity thresholds and disposition steps in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the alerting-and-routing dimension of the outcome's CM-7(1) (partial) mapping, moving a detected unapproved service from a flagged finding to a routed, owned disposition; the terminal disable-or-remove action is executed by the responders and remediation content the workflow feeds rather than closed within this activity. It is tagged Automate because the alerting and routing are driven by the detection tooling and alert pipeline rather than manual triage, and the severity thresholds and disposition steps are the policy decision documented in the CMP.

#### Compute Configuration Monitoring

- **Description:** Compute Configuration Monitoring continuously verifies that the program's live compute assets still match the hardened baselines they were provisioned from, catching configuration drift on running virtual desktops, virtual machines, containers, and the orchestration platform before it becomes an exposure. Scan each compute asset against its documented Secure Compute Baseline on an ongoing basis, alert when a running configuration has diverged, and surface the fleet's compliance posture through a compute-configuration dashboard. This is the compute-asset arm of ongoing configuration enforcement: where Secure Resource Provisioning applies the compute baseline at creation, this outcome confirms it has not decayed afterward.
- **NIST Control Mapping:** CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-6(1) is cited at the enhancement level rather than the CM-6 base because automatically scanning live compute assets against their documented baseline and alerting on deviation is precisely the automated management and verification the enhancement names, more precisely than the base control's general configuration-settings intent. It is marked partial because this outcome owns only the ongoing manage-and-verify dimension of CM-6(1) for the compute asset class, one member of a four-way joint claim that together completes the enhancement across its three functions (manage, apply, verify): Secure Resource Provisioning (Asset Lifecycle) carries the provisioning-time apply dimension for compute, storage, and platform-service resources, while this outcome, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring each carry the post-provisioning manage-and-verify dimension for their own asset class. Those four are tracked jointly to satisfy CM-6(1), distinct from Endpoint Compliance's separate, independently-tracked CM-6(1) claim on the UEM-managed end-user device fleet, and this outcome deliberately does not reopen the CM-2 baseline-definition obligation carried by Secure Compute Baselines (Baseline Configuration Standards) or the CM-7 least-functionality obligation carried by that capability and by Unapproved Service Usage Monitoring and Alerting. The baseline this outcome measures against is the one Secure Compute Baselines establishes: the virtual desktop, virtual machine, container, and orchestration golden images and hardened configurations for the program's compute form factors, which is why Affected Components spans the compute infrastructure rather than the physical laptops, desktops, and mobile devices Endpoint Compliance watches through UEM. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because the non-agentable OT and legacy asset class cannot be actively scanned this way; its drift detection is handled by the passive, read-only OT Baseline Configuration Drift Detection outcome later in this capability rather than here.

##### Compute Baseline Drift Detection and Alerting

- **Description:** Continuously scan the program's live virtual desktops, virtual machines, containers, and orchestration platform against their documented Secure Compute Baselines and raise an alert whenever a running asset's configuration has drifted from the baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping concretely lands for compute assets, and is tagged Automate because tool-driven configuration scanning evaluates the live fleet against its baseline automatically, replacing manual host-by-host inspection; the drift it detects is surfaced for tracking by Compute Configuration Compliance Dashboard/Reporting. Its check is against the baseline Secure Compute Baselines (Baseline Configuration Standards) maintains rather than one it derives itself.

##### Compute Configuration Compliance Dashboard/Reporting

- **Description:** Build and maintain a dashboard that surfaces the compute fleet's configuration-compliance posture (per-asset baseline conformance, open drift findings, and remediation status) as a single view for the PMO ISSE and asset owners.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is tagged Visualize because it presents the compute-configuration compliance posture as a dashboard view rather than performing the scanning itself; it reports the drift Compute Baseline Drift Detection and Alerting produces. It is Level 2 because the mandatory verify obligation is met by that detection activity, while the dashboard strengthens posture visibility and remediation tracking rather than independently gating ATO.

#### Storage Configuration Monitoring

- **Description:** Storage Configuration Monitoring keeps the program's cloud object storage, file storage, and managed database services measured against their secure baselines after provisioning, so that a bucket, share, or database instance reconfigured into a public or unlogged state is caught rather than silently exposed. Scan each storage and database service against its documented Secure Storage Baseline continuously, alert on drift away from the non-exposed, access-logged default, and report storage-configuration compliance through a dedicated dashboard. It is the storage-asset counterpart to the compute and platform-service drift monitoring in this capability, scoped to the storage and database service's own configuration surface rather than the data it holds.
- **NIST Control Mapping:** CM-6(1) (partial)
- **Deployment Type:** Cloud, Hybrid
- **Affected Components:** Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** CM-6(1) is cited at the enhancement level because continuously checking live storage and database services against their documented baseline and alerting on divergence is the automated management-and-verification the enhancement describes, which the CM-6 base does not capture as precisely. It is marked partial as the storage-and-database member of the four-way CM-6(1) joint claim that completes the enhancement's three functions (manage, apply, verify) across the asset classes: Secure Resource Provisioning (Asset Lifecycle) owns the provisioning-time apply dimension, and this outcome sits alongside Compute Configuration Monitoring and Platform Services and Application Configuration Monitoring, which carry the post-provisioning manage-and-verify dimension for the compute and platform-service asset classes respectively while this outcome carries it for storage and managed-database services. The four are tracked jointly rather than independently, separate from Endpoint Compliance's own independently-tracked CM-6(1) claim on end-user devices, and this outcome does not reopen the CM-2 baseline-definition obligation Secure Storage Baselines (Baseline Configuration Standards) carries. This outcome's scope is the storage and database service's own configuration surface (public-access exposure, network isolation, and audit logging), the same surface Secure Storage Baselines defines, not encryption of the stored data, which remains the Data domain's Default Data at Rest Encryption concern. Deployment Type is scoped to Cloud and Hybrid, mirroring Secure Storage Baselines, because both of this outcome's activities target cloud-native storage and database services; On-Premises-only and Air-Gapped/Isolated storage would be a separate concern outside these cloud-service activities, and Cyber-Physical System (OT/ICS) does not apply to this asset class.

##### Storage Baseline Drift Detection and Alerting

- **Description:** Continuously scan the program's cloud object storage, file storage, and managed database services against their documented Secure Storage Baselines and alert whenever a service has drifted toward public exposure, lost network isolation, or had audit logging disabled.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping lands for storage and database services, and is tagged Automate because cloud-native configuration scanning evaluates each service against its baseline automatically, replacing manual per-service review; the drift it flags is surfaced by Storage Configuration Compliance Dashboard/Reporting. It checks against the baseline Secure Storage Baselines (Baseline Configuration Standards) maintains rather than one it derives, and its scope is the service's configuration surface rather than the encryption of the data it holds.

##### Storage Configuration Compliance Dashboard/Reporting

- **Description:** Build and maintain a dashboard that surfaces the configuration-compliance posture of the program's storage and database services (per-service baseline conformance, public-exposure and logging findings, and remediation status) as a single view for the PMO ISSE and service owners.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is tagged Visualize because it presents storage- and database-configuration compliance as a dashboard view rather than performing the scanning; it reports the findings Storage Baseline Drift Detection and Alerting produces. It is Level 2 because the mandatory verify obligation is carried by that detection activity, while the dashboard strengthens exposure visibility and remediation tracking rather than gating ATO on its own.

#### Platform Services and Application Configuration Monitoring

- **Description:** Platform Services and Application Configuration Monitoring watches the program's managed platform services, PaaS and serverless offerings, and application-hosting configuration for drift away from the secure baselines those services were deployed with, so that a re-enabled public endpoint or a loosened platform-service setting surfaces as a finding rather than an unnoticed weakness. Scan each platform service and application-hosting configuration against its documented Secure Platform Services and Application Baseline on an ongoing basis, alert when a live configuration has drifted, and present the compliance posture through a platform and application configuration dashboard. This outcome covers the platform-service and application-hosting slice of ongoing configuration enforcement, complementing rather than duplicating the Application domain's code-level SDLC controls.
- **NIST Control Mapping:** CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute
- **Security Impact:** High
- **Supplemental Guidance:** CM-6(1) is cited at the enhancement level because automatically evaluating live platform services and application-hosting configuration against their documented baseline and alerting on drift is exactly the enhancement's automated management-and-verification, more precise than the CM-6 base. It is marked partial as the platform-service-and-application member of the four-way CM-6(1) joint claim: Secure Resource Provisioning (Asset Lifecycle) holds the provisioning-time apply dimension for compute, storage, and platform-service resources, while this outcome, Compute Configuration Monitoring, and Storage Configuration Monitoring each hold the post-provisioning manage-and-verify dimension for their own asset class, the four together completing CM-6(1) across its three functions (manage, apply, verify). Those four are jointly tracked, distinct from Endpoint Compliance's independently-tracked CM-6(1) claim on the UEM-managed end-user device fleet, and this outcome does not reopen the CM-2 baseline obligation or the CM-7 least-functionality obligation that Secure Platform Services and Application Baselines (Baseline Configuration Standards) and Unapproved Service Usage Monitoring and Alerting carry. The baseline this outcome measures against is the one Secure Platform Services and Application Baselines establishes: the secure default configurations for managed platform services, PaaS and serverless offerings, and application-hosting runtimes, and its scope is that infrastructure- and runtime-configuration surface, not application code, which the Application domain owns. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because these are configurable platform-service and application-hosting assets rather than OT or legacy equipment, whose passive drift detection is owned by OT Baseline Configuration Drift Detection later in this capability.

##### Platform/Application Baseline Drift Detection and Alerting

- **Description:** Continuously scan the program's managed platform services, PaaS and serverless offerings, and application-hosting configuration against their documented Secure Platform Services and Application Baselines and alert whenever a live configuration has drifted, such as a re-enabled public endpoint or a loosened platform-service setting.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping lands for platform services and application-hosting configuration, and is tagged Automate because configuration scanning evaluates each live service against its baseline automatically, replacing manual review; the drift it flags is surfaced by Platform/Application Configuration Compliance Dashboard/Reporting. It checks against the baseline Secure Platform Services and Application Baselines (Baseline Configuration Standards) maintains, scoped to the infrastructure- and runtime-configuration surface rather than application code.

##### Platform/Application Configuration Compliance Dashboard/Reporting

- **Description:** Build and maintain a dashboard that surfaces the configuration-compliance posture of the program's platform services and application-hosting configuration (per-service baseline conformance, open drift findings, and remediation status) as a single view for the PMO ISSE and service owners.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is tagged Visualize because it presents platform-service and application-hosting configuration compliance as a dashboard view rather than performing the scanning; it reports the drift Platform/Application Baseline Drift Detection and Alerting produces. It is Level 2 because the mandatory verify obligation is met by that detection activity, while the dashboard strengthens posture visibility and remediation tracking rather than independently gating ATO.

#### OT Baseline Configuration Drift Detection (Passive/Read-Only)

- **Description:** OT Baseline Configuration Drift Detection is the OT and legacy counterpart to the compute, storage, and platform-service drift monitoring in this capability, constrained to passive, read-only observation because non-agentable OT and legacy devices cannot be actively scanned or automatically remediated. Passively capture the live configuration state of each OT and legacy device from the network, compare it against the vendor-hardening and compensating-control baselines Secure OT/Legacy Device Baselines documents, and alert a human operator when a device has drifted, never remediating it automatically. This is the drift-detection arm for the one asset class the active, agent-based monitoring outcomes deliberately exclude, drawing on the passive network monitoring Asset Management already established rather than standing up new collection on the devices themselves.
- **NIST Control Mapping:** CM-6 (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** CM-6 is cited at the base rather than the CM-6(1) enhancement that the compute, storage, and platform-service monitoring outcomes carry, because CM-6(1) requires automated management, application, and verification of configuration settings, and the non-agentable OT and legacy asset class supports none of the automated management-and-application dimension: this outcome can only passively observe and alert, never automatically apply or remediate settings, so claiming the enhancement would overclaim a capability the devices cannot provide. This mirrors how Secure OT/Legacy Device Baselines (Baseline Configuration Standards) claims CM-2 alone rather than CM-2 plus CM-7 for the same non-agentability reason. It is marked partial and tracked as an independent claim, deliberately not joined to the four-way CM-6(1) joint claim that Compute, Storage, and Platform Services and Application Configuration Monitoring share with Secure Resource Provisioning, because that group's obligation is the automated triad this outcome cannot satisfy; the OT and legacy asset class instead receives the honest, base-level configuration verification this passive path can actually deliver. The baseline this outcome measures against is the one Secure OT/Legacy Device Baselines establishes (the vendor hardening baselines, compensating-control baselines, and firmware/patch-level baselines for the OT and legacy asset class), and the passive collection it relies on is the network monitoring OT/Legacy Passive Protocol-Aware Discovery (Asset Management) already stood up rather than new agents or scanners on the devices. This is one of two outcomes in Endpoint Policy Orchestration whose Deployment Type includes Cyber-Physical System (OT/ICS), alongside Unpatchable/Legacy Asset Compensating Controls, scoped to On-Premises, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated to match Secure OT/Legacy Device Baselines because OT and legacy equipment runs in those environments rather than being cloud-hosted, and every active drift-monitoring sibling excludes OT/ICS precisely because it defers the asset class here.

##### Passive Configuration State Capture

- **Description:** Passively capture the live configuration state of the program's OT and legacy devices from the network using the passive protocol-aware monitoring OT/Legacy Passive Protocol-Aware Discovery (Asset Management) already established, without installing agents on or actively scanning the devices.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the observe dimension of the outcome's CM-6 (partial) mapping, tagged Automate because the passive sensors capture device configuration state automatically rather than through the manual, device-by-device inspection that the fragility of OT and legacy equipment often forbids. It reuses the passive collection OT/Legacy Passive Protocol-Aware Discovery (Asset Management) stands up rather than redefining that mechanism, and it is strictly read-only: it never queries, probes, or writes to the devices, which is what keeps it safe for the non-agentable asset class.

##### Drift Alerting and Operator Notification (human-in-the-loop, no auto-remediation)

- **Description:** Compare each OT and legacy device's captured configuration state against its documented Secure OT/Legacy Device Baseline and, on detecting drift, raise an alert that notifies a human operator for disposition rather than remediating the device automatically.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the verify dimension of the outcome's CM-6 (partial) mapping and is tagged Automate for the automated comparison and alert generation that replaces manual baseline review, not for any automated response: the disambiguation qualifier is literal, drift routes to a human operator who decides the disposition, and no configuration is ever pushed back to the device. It checks captured state against the baseline Secure OT/Legacy Device Baselines (Baseline Configuration Standards) maintains rather than one it derives, and the absence of the automated management-and-application response is exactly why the outcome claims CM-6 at the base rather than CM-6(1).

#### Vulnerability and Patch Management

- **Description:** Vulnerability and Patch Management governs the program's vulnerability and patch lifecycle across the compute, storage, platform-service, endpoint, and network-infrastructure asset classes: how fast flaws must be remediated, how discovered vulnerabilities are prioritized, how remediation status is tracked, and how un-remediable flaws are formally risk-accepted. Set the remediation service-level policy, define the risk-based prioritization criteria, track and report patch-compliance status against that policy, ingest the mandatory security directives issued to the program and track compliance against their own deadlines, and run the exception workflow for vulnerabilities that cannot be remediated on the standard schedule. This outcome owns the governance and tracking of the lifecycle, consuming the findings the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security) produces rather than performing the scanning itself, and it is the flaw-remediation counterpart to the configuration-drift monitoring that precedes it in this capability. Application-code vulnerabilities are governed by the Application domain's own testing and remediation SLAs rather than by this outcome, whose scope is infrastructure and platform flaws.
- **NIST Control Mapping:** SI-2 (partial), SI-2(2) (partial), SI-2(3) (partial), SI-5 (partial), RA-5 (partial), RA-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Application/API, Endpoint/Workstation, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** This outcome maps to a cluster of flaw-remediation and risk-response controls, each activity carrying a distinct slice. SI-2 is the anchor for the program's flaw-remediation policy: the Patch/Vulnerability Remediation SLA Policy sets the organization-defined time period within which flaws must be corrected (the base control's core parameter), and SI-2(3) is cited alongside it because that same policy establishes the severity-tiered benchmarks for corrective actions SI-2(3) names, a split explained in that activity's guidance. The SI-2 base itself is a two-way joint claim: this outcome owns the identify, report, remediation-policy, and status-tracking dimensions of SI-2 (the SLA it sets, the prioritization it applies, and the compliance it tracks below), while the correct dimension, the automated mechanism that actually deploys and applies a patch or update to an endpoint, is carried by Patching and Updates (Endpoint Protection, Endpoint Security); neither satisfies SI-2's identify-report-and-correct obligation alone, so the two are tracked jointly on the base control. For the network-infrastructure asset class specifically, Patching and Updates does not reach switches, routers, and firewalls, so the correct dimension for a network device's firmware or software update runs instead through Network Centralization and Standardization's Network Resource Configuration Governance change-control gate, which this outcome does not re-claim CM-3 for; that gate is the vehicle a network-device patch is applied through, while this outcome sets the SLA it must be applied within. SI-2(2) is cited at the enhancement level for Patch Compliance Tracking and Reporting because automatically determining whether components have applicable updates installed is precisely what the enhancement describes, more so than the base. SI-5 is cited partial for IAVM/Security Directive Intake and Compliance Tracking, the channel through which externally issued vulnerability alerts and security directives are received and implemented within the time frames those directives themselves set, a compliance clock imposed from outside the program and therefore distinct from the SLAs this outcome's other activities define and measure against; the claim is partial because the internal generation and dissemination of alerts and advisories are the Operate pillar's, and SI-5(1) is left unclaimed because the intake is an analyst-performed process rather than the automated broadcast mechanism that enhancement names. RA-5 is claimed only in part, for the Risk-Based Prioritization Criteria activity that ranks discovered vulnerabilities in accordance with an organizational assessment of risk (RA-5(d)); the scanning-and-monitoring dimension of RA-5 is deliberately not claimed here because the scan itself is owned by the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security), whose results this outcome consumes as an input. RA-7, which has no enhancements in SP 800-53 Rev 5, carries the Exception and Risk Acceptance Workflow: formally accepting the risk of a vulnerability that cannot be remediated on the standard SLA is a risk response taken in accordance with organizational risk tolerance, exactly RA-7's scope. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because active, SLA-driven patch management targets the agentable IT asset classes; for the non-agentable OT and legacy asset class, drift is surfaced by OT Baseline Configuration Drift Detection (Passive/Read-Only) and un-patchable devices fall to Unpatchable/Legacy Asset Compensating Controls rather than to this outcome's standard remediation schedule.

##### Patch/Vulnerability Remediation SLA Policy

- **Description:** Define the program's remediation service-level policy (the maximum time allowed to remediate a flaw at each severity tier, measured from discovery) and document it as the authoritative remediation-timeframe standard in the vulnerability and patch management plan (VPMP).
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-2 (partial) and SI-2(3) (partial) mappings, split between them: it sets the organization-defined time period within which flaws must be corrected, which is the SI-2 base parameter, and in expressing that as severity-tiered benchmarks for corrective actions it satisfies SI-2(3), cited as the enhancement because establishing those benchmarks is more precise than the base's general remediation obligation. It is a definition activity, so it is not tagged Automate; the automated status tracking against these timeframes lives in Patch Compliance Tracking and Reporting. It is event-driven because the remediation SLAs are revised as the program's risk tolerance and threat environment change.

##### Risk-Based Prioritization Criteria

- **Description:** Define the criteria for ranking discovered vulnerabilities for remediation (severity scoring, exploitability, asset criticality, and exposure) so that scan findings are prioritized in accordance with an organizational assessment of risk, and document the criteria in the VPMP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping, specifically the prioritization dimension RA-5 requires when it calls for legitimate vulnerabilities to be remediated in accordance with an organizational assessment of risk; it ranks the findings rather than producing them. The scanning-and-monitoring dimension of RA-5 is owned by the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security), whose output feeds these criteria, which is why RA-5 is claimed only in part here. It is a definition activity rather than an automated one, and it is event-driven because the prioritization criteria are revised as scoring systems and mission-impact judgments change.

##### Patch Compliance Tracking and Reporting

- **Description:** Track and report each asset class's patch-compliance status against the remediation SLAs by consuming vulnerability scan and patch-status data, surfacing which components are within or past their remediation deadline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-2(2) (partial) mapping and is tagged Automate because it uses automated mechanisms to determine whether system components have applicable security-relevant updates installed, which is exactly what SI-2(2) names and what replaces manual, per-asset patch auditing. It consumes the findings the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security) produces and measures them against the SLAs the Patch/Vulnerability Remediation SLA Policy sets, rather than performing the scan or the patch push itself.

##### Exception and Risk Acceptance Workflow

- **Description:** Establish the workflow for formally accepting the risk of a vulnerability or missing patch that cannot be remediated within the standard SLA, capturing the justification, compensating controls, approval authority, and review date, and document it in the VPMP.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping: formally accepting the risk of an un-remediable flaw in accordance with organizational risk tolerance is a risk response, which is RA-7's scope, and RA-7 is cited at the base because it has no enhancements in SP 800-53 Rev 5. It is the disposition path for flaws whose Patch/Vulnerability Remediation SLA Policy timeframe cannot be met, and it ties into the compensating-control content of Unpatchable/Legacy Asset Compensating Controls for the assets whose accepted risk is offset by controls around them rather than by a fix. It is event-driven because a risk-acceptance decision is raised per flaw or per asset as exceptions arise rather than on a fixed cadence.

##### IAVM/Security Directive Intake and Compliance Tracking

- **Description:** Establish the channel that receives the Information Assurance Vulnerability Management alerts and security directives issued to the program (IAVA, IAVB, and IAVT notices and the equivalent tasking orders), determines which of the program's assets each applies to, and tracks remediation against the compliance date the directive itself mandates rather than the program's own remediation SLA.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-5 (partial) mapping, receiving security alerts, advisories, and directives from external organizations on an ongoing basis and implementing each directive within the time frame it establishes; it is partial because the internal generation and dissemination of the program's own alerts and advisories, and the notification of an issuing organization when compliance cannot be met, run through the Operate pillar's detection and response content rather than being performed here. SI-5(1) is not claimed: the intake is a governed process performed by people rather than the automated broadcast mechanism the enhancement describes. It is the government-directive channel specifically, and it is deliberately distinct from Patch Compliance Tracking and Reporting, which measures scan-derived findings against the SLAs the VPMP sets under SI-2(2): a directive arrives with its own externally-imposed compliance date that supersedes the program's severity-tiered timeframes, and it may mandate a configuration change or a mitigation with no corresponding scan finding at all, so it cannot be tracked as one more entry in the standard queue. Where a directive's date genuinely cannot be met, the deviation is dispositioned through Exception and Risk Acceptance Workflow and reported back to the issuing organization rather than silently absorbed. It is not tagged Automate because the applicability determination is an analyst judgment against the program's asset inventory, and it is event-driven because directives arrive on the issuing organization's schedule rather than the program's.

#### Unpatchable/Legacy Asset Compensating Controls

- **Description:** Unpatchable/Legacy Asset Compensating Controls is the terminal disposition for any asset that cannot receive a security patch at all, whether an OT or legacy device, an IT system past end-of-life, an unsupported operating-system version, or a legacy application, where the standard remediation SLA can never be met because no fix exists to apply. Wrap the asset in compensating controls that lower its exploitability in place of the patch it cannot take: constrain its network reachability through segmentation and isolation, shield its known vulnerabilities with IPS/WAF-based virtual patching, and watch it more closely than a patchable asset through enhanced monitoring. The two network-facing responses are largely inherited from the network and environment domain rather than reinvented here, while this outcome owns the risk-response decision to apply them and the heightened monitoring that compensates for the unfixable exposure.
- **NIST Control Mapping:** RA-7 (partial), SI-4 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Compute, Endpoint/Workstation, Application/API, OT/ICS Device, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** RA-7 is cited at the base, and marked partial, because this outcome carries the mitigate-in-place slice of risk response for un-remediable flaws: where a fix cannot be applied, compensating controls are the risk response taken in accordance with organizational risk tolerance that RA-7 names, and RA-7 has no enhancements in SP 800-53 Rev 5. This is a distinct slice from the RA-7 (partial) that Vulnerability and Patch Management's Exception and Risk Acceptance Workflow carries: that activity formally accepts the residual risk of an un-remediable flaw, while this outcome supplies the compensating controls that offset it, and the two close a loop, since that workflow names this outcome as where accepted risk is offset by controls around the asset rather than by a fix, and this outcome is that offset. SI-4 is claimed in part for Enhanced Monitoring for Unpatchable Assets, the heightened monitoring that watches an asset which cannot be fixed more closely than a patchable one; it is cited at the base rather than an enhancement because the compensating measure is a general elevation of monitoring attention on this asset subset rather than any one enhancement's specific mechanism, and it is partial because the program-wide monitoring apparatus lives in the Operate pillar's Detect domain, which this activity leans on rather than reproduces. The outcome deliberately claims no boundary-protection or malicious-code control of its own for its two network-facing activities: Network Segmentation and Isolation Enforcement applies the network and environment domain's segmentation controls and Virtual Patching applies the network and environment domain's WAF and IDPS controls, so SC-7 and the IPS/WAF shielding those activities rely on are owned by the network and environment domain's own outcomes and are inherited here rather than re-claimed, consistent with the cross-pillar convention. This outcome's scope is the compensating-control response for any asset that cannot be patched, OT or otherwise (an IT system past end-of-life, an unsupported operating-system version, or a legacy application, as well as a non-agentable OT or legacy device), whereas Secure OT/Legacy Device Baselines (Baseline Configuration Standards) and OT Baseline Configuration Drift Detection own baseline definition and drift detection for the OT and ICS asset class specifically, regardless of whether a given OT device is patchable; an unpatchable OT device falls under both, drawing its baseline and passive drift monitoring from those outcomes and its compensating-control response from here. Cyber-Physical System (OT/ICS) is included in this outcome's Deployment Type, making it one of only two outcomes in Endpoint Policy Orchestration to include it alongside OT Baseline Configuration Drift Detection, because unpatchable assets concentrate in exactly the OT, legacy, and air-gapped environments the active, SLA-driven remediation siblings exclude; Virtual Patching is the one activity whose applicability is narrower than that footprint, as noted in its own guidance.

##### Network Segmentation and Isolation Enforcement (applies network and environment domain segmentation controls)

- **Description:** Constrain each unpatchable asset's network reachability by placing it behind the network and environment domain's segmentation and isolation controls (dedicated zones and conduits and restrictive allow/deny rules) so that a flaw which cannot be fixed cannot be reached from outside the asset's enforced boundary.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity applies the network and environment domain's segmentation and isolation controls to the unpatchable asset rather than defining new ones, which is why the outcome claims no independent SC-7 boundary-protection citation for it: the zone, conduit, and micro-segmentation machinery it leans on is owned by the network and environment domain's own outcomes, and this activity is the act of placing an unpatchable asset behind that machinery as its primary compensating control. It is the mandatory floor of this outcome's response, since isolation applies to every unpatchable asset regardless of environment, and it is not tagged Automate because it is ongoing boundary enforcement rather than a pipeline-integrated gate that replaces a manual review step.

##### Virtual Patching (IPS/WAF-based vulnerability shielding, applies network and environment domain WAF/IDPS controls)

- **Description:** Shield the unpatchable asset's known vulnerabilities in transit by deploying the network and environment domain's IPS and WAF signatures to block or neutralize exploit traffic targeting those flaws, standing in for the code-level fix the asset cannot receive.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity applies the network and environment domain's WAF and IDPS controls to shield an unpatchable flaw at the network layer rather than defining new signature machinery, which is why the outcome claims no independent SI-3 or boundary-protection citation for it: the IPS and WAF apparatus it drives is owned by the network and environment domain's own outcomes, and this activity is the act of authoring and maintaining a virtual patch for a specific unfixable vulnerability on it. It is Level 2 rather than Level 1 because it is an additional shielding layer above the mandatory isolation floor Network Segmentation and Isolation Enforcement provides, and because its applicability is narrower than the outcome's Deployment Type: virtual patching requires a network chokepoint with an IPS or WAF in the traffic path, so it applies less to fully air-gapped assets and non-IP OT protocols where no such inspection point exists, an exception called out at the outcome level per the Deployment Type union rule. It is not tagged Automate because it is ongoing inherited network enforcement rather than a pipeline-integrated gate that replaces a manual review step.

##### Enhanced Monitoring for Unpatchable Assets

- **Description:** Subject each unpatchable asset to a heightened level of monitoring beyond the fleet baseline (tighter alert thresholds, closer traffic and behavior scrutiny, and priority triage) so that attempted exploitation of the unfixable flaw is detected quickly even though it cannot be prevented by a patch.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and is the compensating control this outcome owns outright rather than inherits: it elevates monitoring on an asset that cannot be fixed so that exploitation is caught in detection when it cannot be stopped by remediation. It is tagged Automate because the heightened watch is tool-driven detection and alerting on the asset that replaces manual observation, and it leans on the Operate pillar's Detect apparatus to do so rather than standing up a separate monitoring stack. Unlike Virtual Patching, it applies across the outcome's full Deployment Type including air-gapped and OT environments, since an asset can be watched more closely wherever it runs.

### Endpoint Security

Endpoint Security is the active defense layer that runs on the device itself: where Endpoint Policy Orchestration keeps a device's configuration matched to its baseline, this capability defends the device against compromise regardless of whether that baseline holds, and detects and responds when it doesn't. It spans three tiers. Endpoint Protection prevents and blocks known attack techniques before they succeed, through attack surface reduction, application and device control, anti-malware, host firewalls, and exploit and tamper protection. Endpoint Detection instruments the device to surface what protection alone misses, through vulnerability scanning, file integrity monitoring, EDR telemetry, and threat hunting. Endpoint Response gives the security organization the tools to act on what detection finds, directly on the affected device, without waiting for a broader incident-response process to mobilize. This capability owns the endpoint agent's own mechanisms; the Operate pillar's Respond domain owns the process and orchestration that decides when and how those mechanisms get triggered.

#### Endpoint Protection

- **Description:** Endpoint Protection is the preventive tier of endpoint defense: the Endpoint Protection Platform (EPP) agent that blocks known attack techniques on the device before they succeed, whether or not the device's configuration baseline still holds. Deploy and configure the EPP's preventive controls across the managed endpoint and compute fleet, including attack surface reduction rules, removable-media and peripheral device control, application allowlisting, controlled-folder-access ransomware protection, and host-level network and web filtering against malicious destinations. This is the block-before-compromise layer that Endpoint Detection instruments behind and Endpoint Response acts through, and it is where the runtime program-execution prevention and software allowlisting the compute and platform-service baselines defer downstream are actually enforced.
- **NIST Control Mapping:** CM-7 (partial), CM-7(2) (partial), CM-7(5) (partial), MP-7 (partial), SC-7(12) (partial), SC-41 (partial), SI-2 (partial), SI-3 (partial), SI-7 (partial), SI-16 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Endpoint/Workstation, Compute
- **Security Impact:** High
- **Supplemental Guidance:** This outcome's activities each carry a distinct control slice of the endpoint's preventive layer. CM-7(2) is carried by Attack Surface Reduction and CM-7(5) by Application Control; together these two enhancements are the concrete fulfillment of the runtime program-execution-prevention and software-allowlisting forward reference that Secure Compute Baselines (Baseline Configuration Standards) defers to Endpoint Protection, since program execution and software allowlisting are compute-host concerns that Secure Platform Services and Application Baselines' own guidance never claims to defer here. They are cited at the enhancement level, and marked partial, because each activity owns its enhancement's specific mechanism on the agentable endpoint and compute fleet rather than the whole least-functionality obligation, whose baseline-definition (CM-7 base) and periodic-review (CM-7(1)) dimensions remain with Secure Compute Baselines, Secure Platform Services and Application Baselines, and Unapproved Service Usage Monitoring and Alerting. JIT Network Port Access carries a separate CM-7 (partial) claim at the base for its own least-functionality dimension, the time-bound just-in-time opening and automatic closing of a specific host port, which is distinct from both the standing permitted-service policy that Policy Service Restrictions governs and the program-execution-prevention enhancements above, as its activity guidance explains. Device Control carries MP-7 for its removable-media restriction and SC-41 for its logical disabling of peripheral device classes and ports, each marked partial for the endpoint-enforced slice it covers, with the split explained in that activity's guidance; both are cited at the base because neither has an enhancement in SP 800-53 Rev 5 that more precisely describes endpoint device control. SI-3 is claimed in part and shared across five activities that each block a different malicious-code delivery or execution path: Behavioral Anti-Malware (the core behavioral and heuristic anti-malware engine, the primary malicious-code-protection floor), Ransomware-Protected Folders (controlled folder access against unauthorized encryption), Network Protection (host-level blocking of connections to malicious IPs and domains at the host's network entry and exit points), Web Protection (blocking of malicious and phishing URLs at the browser layer), and Container/Workload Runtime Protection (CWPP) (the same sensor-based runtime protection extended to containers and cloud workloads the endpoint agent cannot be installed on); it is cited at the base because none of SI-3's Rev 5 enhancements describe these preventive mechanisms more precisely than the base control's malicious-code-protection intent. Patching and Updates carries SI-2 at the base, marked partial, for the correct dimension of flaw remediation, the automated mechanism that deploys and applies patches and updates to endpoints; this is a two-way joint claim on the SI-2 base with Vulnerability and Patch Management (Endpoint Policy Orchestration), which owns the identify, report, remediation-policy, and status-tracking dimensions, so the two together satisfy SI-2's identify-report-and-correct obligation. Exploit Protection carries SI-16, marked partial, for the memory-corruption exploit mitigations (data execution prevention, address space layout randomization, and control-flow guard) it enforces on the agentable fleet, cited at the base because SI-16 has no enhancements in SP 800-53 Rev 5. Tamper Protection carries SI-7, marked partial, for protecting the integrity of the EPP/EDR agent itself against being disabled, uninstalled, or modified, cited at the base because none of SI-7's Rev 5 enhancements describe runtime self-protection of the security agent more precisely than the base's integrity intent. Host Firewalls carries SC-7(12), marked partial, cited deliberately at that enhancement because Rev 5 wrote SC-7(12) specifically for host-based boundary mechanisms on servers, workstations, and mobile devices; this does not collide with the network and environment domain's own SC-7 base and perimeter-focused enhancements, which remain that pillar's territory. The two network-facing reputation-blocking activities, Network Protection and Web Protection, deliberately claim no SC-7 citation: host-level reputation blocking on the endpoint itself is the endpoint's own malicious-code protection, whereas perimeter and internal boundary protection is owned by the network and environment domain's own outcomes and is not re-claimed here, consistent with the cross-pillar convention. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because these EPP agent mechanisms require an agentable endpoint or compute host; the non-agentable OT and legacy asset class is protected through the compensating controls of Unpatchable/Legacy Asset Compensating Controls rather than an on-device EPP agent.

##### Attack Surface Reduction

- **Description:** Configure the EPP's attack-surface-reduction rules to block common execution-based attack vectors (Office applications spawning child processes, obfuscated or macro-launched scripts, credential-theft attempts against LSASS, and executable content launched from email or removable media) before they run on the endpoint.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-7(2) (partial) mapping: rule-based blocking of high-risk execution vectors is program-execution prevention in accordance with rules of authorized and unauthorized behavior, cited at the enhancement level because CM-7(2) describes it more precisely than the CM-7 base. With Application Control's CM-7(5) allowlisting, it fulfills the runtime program-execution-prevention forward reference Secure Compute Baselines defers here. It is not tagged Automate because it is ongoing on-device preventive enforcement rather than a pipeline-integrated gate that replaces a manual review step, and it complements the behavioral malicious-code protection in this outcome without independently claiming SI-3.

##### Device Control

- **Description:** Restrict which removable media and peripheral device classes (USB mass storage, Bluetooth, and other portable I/O devices) may connect to and transfer data on managed endpoints, blocking or read-only-restricting unauthorized devices per policy, and document the permitted device classes and exception process in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's MP-7 (partial) and SC-41 (partial) mappings, split by mechanism: restricting the use of removable and portable storage media is MP-7's media-use concern, while logically disabling or restricting peripheral device classes and I/O ports (USB, Bluetooth, and other portable I/O) is SC-41's port-and-I/O-device-access concern. Both are cited at the base because neither control has an enhancement in SP 800-53 Rev 5 that better fits endpoint-enforced device control, and both are partial because this activity covers the logical, EPP-enforced slice rather than physical port removal or program-wide media handling. The permitted device classes and the exception process are the policy decision documented in the CMP.

##### Application Control

- **Description:** Enforce application allowlisting on managed endpoints so that only explicitly authorized executables, scripts, and installers may run under a deny-by-default, permit-by-exception policy, and document the allowlist and its exception process in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-7(5) (partial) mapping: enforcing a deny-by-default, permit-by-exception software allowlist is exactly CM-7(5)'s authorized-software, allow-by-exception method, cited at the enhancement level rather than the CM-7 base. With Attack Surface Reduction's CM-7(2) rule-based prevention, it is the other half of the runtime program-execution-prevention and software-allowlisting forward reference that Secure Compute Baselines defers to Endpoint Protection. It is marked partial because the allowlist is enforced on the agentable endpoint and compute fleet, with the non-agentable OT and legacy asset class excluded, and the allowlist contents and exception process are documented in the CMP. It is High effort because building and maintaining an accurate application allowlist is an ongoing operational commitment rather than a one-time configuration.

##### Ransomware-Protected Folders

- **Description:** Enable controlled folder access on managed endpoints so that only trusted, authorized processes may modify designated protected directories, blocking ransomware and other unauthorized processes from encrypting or altering their contents.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping: controlled folder access that permits only trusted processes to modify protected directories is a targeted malicious-code protection against ransomware, cited at the SI-3 base because none of its Rev 5 enhancements describe controlled folder access more precisely. It is Level 2 because it is an additional protective layer above the mandatory malicious-code-protection floor rather than the anti-malware engine itself, and it is not tagged Automate because it is ongoing on-device preventive enforcement rather than a pipeline gate replacing manual review.

##### Network Protection

- **Description:** Enable host-level network protection on the endpoint to block outbound connections to known-malicious IP addresses and domains using reputation and threat-intelligence sources, cutting off command-and-control callbacks and malicious downloads at the device before they complete.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping: host-level blocking of connections to known-malicious IP addresses and domains is malicious-code protection applied at the host's network entry and exit points, cutting off command-and-control and malicious-download paths on the device. It deliberately claims no SC-7 citation because this is the endpoint's own on-device blocking rather than perimeter or internal boundary control, which the network and environment domain owns and this activity does not re-claim, consistent with the cross-pillar convention. It is Level 2 as a reputation-based layer above the mandatory anti-malware floor and complementary to the network and environment domain's perimeter filtering, and is not tagged Automate because it is ongoing runtime enforcement rather than a pipeline gate.

##### Web Protection

- **Description:** Enable web protection on the endpoint to block access to known-malicious and phishing URLs and unwanted web content at the browser and network layer, preventing users from reaching sites that deliver malware or harvest credentials.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping and shares SI-3 with Network Protection as a distinct slice: where Network Protection blocks malicious IPs and domains at the connection layer, this activity blocks malicious and phishing URLs and unwanted web content at the browser layer, both preventing malicious-code delivery and credential harvesting from the web. Like Network Protection it deliberately claims no SC-7 citation, since URL filtering on the endpoint is the device's own malicious-content protection rather than the network and environment domain's boundary protection. It is Level 2 as a layer above the mandatory anti-malware floor and is not tagged Automate because it is ongoing runtime enforcement rather than a pipeline gate.

##### Exploit Protection

- **Description:** Enable the EPP's exploit-protection mitigations on managed endpoints and compute hosts (data execution prevention, address space layout randomization, and control-flow guard) to block memory-corruption exploitation techniques from succeeding against running processes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Memory-corruption exploit mitigations are this activity's slice of the outcome, carrying the SI-16 mapping: data execution prevention, address space layout randomization, and control-flow guard protect running process memory from unauthorized code execution, which is exactly SI-16's concern, and SI-16 is cited at the base because it has no enhancements in SP 800-53 Rev 5. It is marked partial because these mitigations are enforced on the agentable endpoint and compute fleet, with the non-agentable OT and legacy asset class excluded and protected instead through Unpatchable/Legacy Asset Compensating Controls. It is not tagged Automate because it is ongoing on-device preventive enforcement rather than a pipeline-integrated gate that replaces a manual review step, and it is Level 1 because memory protection is a baseline defensive floor rather than an optional hardening layer.

##### Tamper Protection

- **Description:** Enable the EPP/EDR agent's tamper-protection controls so that its processes, services, drivers, registry keys, and configuration cannot be disabled, uninstalled, or modified by malware or an unauthorized user, and restrict any change to authenticated management channels.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Protecting the integrity of the security tooling itself is this activity's contribution, carrying the SI-7 mapping: preventing the EPP/EDR agent's processes, drivers, and configuration from being disabled, uninstalled, or altered by malware or an unauthorized user protects the integrity of the software that delivers every other control in this outcome. SI-7 is cited at the base and marked partial because none of its SP 800-53 Rev 5 enhancements describe runtime self-protection of the security agent more precisely than the base's software-integrity intent, and because the claim is scoped to the EPP/EDR agent's own integrity rather than the program-wide software and firmware integrity SI-7 can span. It is not tagged Automate because it is ongoing on-device enforcement rather than a pipeline gate replacing a manual review step, and it is Level 1 because an agent that can be trivially disabled would leave the rest of this outcome's preventive controls unenforced.

##### Host Firewalls

- **Description:** Configure and enforce host-based firewall rulesets on managed endpoints, servers, and mobile devices under a default-deny inbound posture, permitting only the ports and services the service restriction policy authorizes, and document the host-firewall rule baseline in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Host-based boundary enforcement is this activity's role, carrying the SC-7(12) mapping, cited deliberately at the enhancement level rather than the SC-7 base because Rev 5 wrote SC-7(12) specifically for host-based boundary mechanisms on servers, workstations, and mobile devices, which is exactly what an endpoint host firewall is. This is why Host Firewalls cites SC-7 where the outcome's Network Protection and Web Protection activities deliberately declined it: those two perform host-level reputation blocking as malicious-code protection, whereas this activity enforces a host boundary, and the host-based enhancement does not collide with the network and environment domain's own SC-7 base and perimeter-focused enhancements, which remain that pillar's territory. It is marked partial for the host-enforced slice on the agentable fleet, is not tagged Automate because it is ongoing on-device boundary enforcement rather than a pipeline gate, and the permitted ports and services its default-deny ruleset allows are governed by the service restriction policy Policy Service Restrictions (Endpoint Policy Orchestration) maintains and documented in the CMP.

##### Behavioral Anti-Malware

- **Description:** Deploy and enable the EPP's behavioral and heuristic anti-malware engine across managed endpoints and compute hosts to detect and block known and novel malicious code at execution based on file signatures, runtime behavior, and machine-learning models.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The behavioral and heuristic detection engine is the core of the outcome's SI-3 mapping and the primary of its four SI-3 slices: where Ransomware-Protected Folders, Network Protection, and Web Protection each block one narrower malicious-code delivery or execution path, this activity is the general anti-malware engine that detects and blocks known and novel malicious code at execution across the fleet, the mandatory malicious-code-protection floor the other three layer above. SI-3 is cited at the base and marked partial because none of its SP 800-53 Rev 5 enhancements describe the engine more precisely than the base's malicious-code-protection intent and because the four SI-3 activities share the control as distinct slices. It is Level 1 as that mandatory floor, and it is not tagged Automate because it is ongoing on-device runtime protection rather than a pipeline-integrated gate that replaces a manual review step; recurring cost is Moderate because the next-generation anti-malware engine typically carries an ongoing per-endpoint subscription.

##### Patching and Updates

- **Description:** Deploy and apply security patches and updates to managed endpoints and compute hosts through an automated patch-management mechanism, correcting identified flaws within the remediation SLAs the vulnerability and patch management plan (VPMP) sets.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Deploying and applying patches is the correct dimension of flaw remediation, carrying an SI-2 mapping at the base in a two-way joint claim with Vulnerability and Patch Management (Endpoint Policy Orchestration): that outcome owns the identify, report, remediation-policy, and status-tracking dimensions of SI-2 (its SLA, prioritization criteria, and automated status tracking), while this activity owns the mechanism that actually pushes and applies the patch or update to an endpoint, so the two together satisfy SI-2's identify-report-and-correct obligation and neither satisfies it alone. It is cited at the SI-2 base rather than SI-2(5) because the deployment spans staged, tested, and approved rollout rings beyond SI-2(5)'s fully-automatic install, and it is marked partial for this correct slice. It applies patches within the remediation SLAs the Patch/Vulnerability Remediation SLA Policy (Vulnerability and Patch Management) sets and documents in the VPMP, and it is tagged Automate because a patch-management mechanism deploys and applies updates across the fleet automatically, replacing manual per-host patching.

##### JIT Network Port Access (host-port-scoped; complements network and environment domain secure remote access)

- **Description:** Implement time-bound, just-in-time opening of specific host ports and services only when an authenticated, approved request requires them, closing them automatically when the access window expires, and document the JIT eligibility and approval criteria in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Time-bound, just-in-time opening of a specific host port is this activity's least-functionality slice, carrying an independent CM-7 (partial) claim at the base: closing host ports by default and opening one only for the duration of an authenticated, approved request is a distinct dimension of least functionality from the standing permitted-service policy that Policy Service Restrictions (Endpoint Policy Orchestration) governs, similar in spirit to how Secure Resource Provisioning's CM-6(1) apply dimension differs from this capability's manage-and-verify dimension of the same control. It is cited at the CM-7 base rather than an enhancement because per-session, time-bound port access is the base control's least-functionality intent applied dynamically rather than any one enhancement's mechanism. Per the heading's annotation this activity complements the network and environment domain's secure remote access rather than reproducing it, so the claim stays scoped to the host-port dimension and does not reach into the network and environment domain's own remote-access control territory. It is Level 2 as an advanced reduction of standing exposure above the mandatory service-restriction floor, and it is tagged Automate because the just-in-time broker grants and revokes the port automatically on request and expiry rather than through manual firewall changes.

##### Container/Workload Runtime Protection (CWPP)

- **Description:** Deploy cloud workload protection platform sensors across the program's containers, container hosts, and cloud compute workloads so that malicious processes, container escapes, privilege-escalation attempts, and execution of binaries absent from the deployed image are detected and blocked on the workload itself.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping as its container and cloud-workload slice: it is the same agent-and-sensor runtime protection model the rest of this outcome applies to the endpoint and compute fleet, extended to the compute form factors a conventional EPP agent cannot be installed on, and it is cited at the SI-3 base for the same reason its siblings are, none of the control's Rev 5 enhancements describing workload runtime protection more precisely than the base's malicious-code-protection intent. It opens no CM-7-family claim for its image-immutability enforcement: blocking a binary that was not in the deployed image is the same deny-by-default allowlisting Application Control already claims under CM-7(5) (partial) for the fleet, realized here through the image as the allowlist rather than through a separately maintained one, so that claim is not reopened. It likewise claims no RA-5, the vulnerability scanning of container images being owned pre-deployment by the Application domain's Container Image Vulnerability Scanning Integration and at runtime by Endpoint Detection's Vulnerability Scanning, whose findings this sensor's runtime view complements rather than reproduces. It is not tagged Automate, matching every other preventive activity in this outcome, because it is ongoing on-workload runtime enforcement rather than a pipeline-integrated gate that replaces a manual review step, and it is Level 2 because the mandatory malicious-code-protection floor is met by Behavioral Anti-Malware on the agentable fleet while this activity extends that protection to workloads that fleet's agent never reaches.

#### Endpoint Detection

- **Description:** Endpoint Detection is the instrumentation tier of endpoint defense: the sensors, scanners, and telemetry that surface the compromise, vulnerability, and unauthorized-change conditions the preventive controls did not stop or were never meant to catch. Deploy and operate the on-device detection mechanisms across the managed endpoint and compute fleet, including vulnerability scanning, file integrity monitoring, EDR telemetry, custom indicator matching, and analyst-driven threat hunting, so that what Endpoint Protection cannot block still becomes visible. This tier does not block or contain, that is Endpoint Protection's preventive job and Endpoint Response's reactive one; it produces the findings and telemetry the security organization, Endpoint Response, and the Operate pillar's Respond domain act on.
- **NIST Control Mapping:** RA-5 (partial), RA-10 (partial), SI-4 (partial), SI-4(7) (partial), SI-4(24) (partial), SI-7(1) (partial), SI-7(9) (partial), SI-7(10) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Endpoint/Workstation, Compute
- **Security Impact:** High
- **Supplemental Guidance:** Each activity in this outcome carries a distinct detection slice. RA-5 is carried by Vulnerability Scanning for the scanning-and-monitoring mechanism that discovers vulnerabilities on endpoints and compute hosts, a two-way partial claim on the RA-5 base with Risk-Based Prioritization Criteria (Vulnerability and Patch Management, Endpoint Policy Orchestration), which owns the prioritization dimension and consumes this scan's output. RA-10, which has no enhancements in SP 800-53 Rev 5, is carried by Advanced Threat Hunting for the endpoint-scoped cyber threat hunting capability that searches for indicators of compromise evading existing controls. The SI-4 family is spread across the EDR and custom-indicator activities: the SI-4 base is a two-way claim shared by EDR Sensor Deployment, which establishes the monitoring coverage by enrolling the sensor across the fleet (SI-4's deploy-monitoring-devices-across-the-system dimension), and EDR Passive/Audit Mode, which is the observe, log, and alert operating dimension of that monitoring; SI-4(7) is carried by EDR Blocking/Enforcement Mode for the sensor's automatic kill, quarantine, or block of a detected malicious process; and SI-4(24) is shared as distinct slices by Custom File Indicators and Custom Network Indicators for the file-based and network-based custom IOCs deployed to the EDR platform. The SI-7 enhancements are split by integrity scope: SI-7(1) is carried by Endpoint File Integrity Monitoring for detecting unauthorized changes to critical system files, while SI-7(9) and SI-7(10) are carried by Boot Integrity and Device Health Attestation for the measured-boot and TPM-backed verification of boot integrity and the secure-boot protection of boot firmware respectively; all three are kept distinct from Endpoint Protection's Tamper Protection, which claims the SI-7 base for the security agent's own runtime self-protection. Unmanaged/Rogue Device Discovery deliberately carries no independent citation: its EDR-based detection of unenrolled devices is a coverage-gap signal that feeds Asset Management's existing joint CM-8(3) discovery process and the network and environment domain's NAC quarantine action rather than re-claiming either control, consistent with how other supporting activities in this file contribute without an independent mapping. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because these detection mechanisms require an agentable endpoint or compute host; the non-agentable OT and legacy asset class is covered through Unpatchable/Legacy Asset Compensating Controls and OT Baseline Configuration Drift Detection (Passive/Read-Only) rather than an on-device detection agent.

##### Vulnerability Scanning

- **Description:** Deploy and operate the authenticated vulnerability scanning mechanism that discovers and continuously monitors known vulnerabilities and security misconfigurations across managed endpoints and compute hosts, feeding its findings to Risk-Based Prioritization Criteria (Vulnerability and Patch Management, Endpoint Policy Orchestration) for ranking and remediation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping for the scanning-and-monitoring dimension specifically: it is the mechanism that produces the vulnerability findings, cited at the RA-5 base because none of the control's Rev 5 enhancements describe the general scanning mechanism more precisely than the base's monitoring-and-scanning intent. It is the fulfillment of the forward reference that Risk-Based Prioritization Criteria (Vulnerability and Patch Management, Endpoint Policy Orchestration) records in its own guidance, where that activity's RA-5 (partial) prioritization claim names this scanning activity as the owner of the scan whose output it consumes; the two together form a two-way partial split on the RA-5 base, this activity producing the findings and that activity ranking them. It is tagged Automate because the scanner runs on a schedule and continuously across the fleet, replacing manual per-host vulnerability inspection.

##### Endpoint File Integrity Monitoring (FIM)

- **Description:** Deploy file integrity monitoring on managed endpoints and compute hosts to baseline and continuously watch critical system files, directories, and registry locations, alerting when they are changed in an unauthorized or unexpected way that indicates tampering or compromise.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-7(1) mapping, cited at the enhancement level because performing an integrity check on system files and alerting on unexpected changes is exactly what SI-7(1) describes, more precisely than the SI-7 base. It is scoped to detecting unauthorized or unexpected changes as a security-monitoring function and deliberately does not re-claim the governed IT change-management process that Change Control (Asset Lifecycle) owns under CM-3: FIM surfaces changes that fall outside that authorized process rather than administering the process itself. Its SI-7(1) enhancement claim is also distinct from Endpoint Protection's Tamper Protection, which claims the SI-7 base for the EPP/EDR agent's own runtime self-protection, whereas this activity checks the integrity of the host's broader file, directory, and registry surface. It is not tagged Automate because, like the outcome's other ongoing on-device runtime monitoring, it is continuous detection rather than a pipeline-integrated gate that replaces a manual review step.

##### Advanced Threat Hunting

- **Description:** Conduct proactive, analyst-driven hunts across endpoint telemetry to search for indicators of compromise and adversary tradecraft that evade automated detection, and route confirmed findings to Endpoint Response and the incident-response process.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: High
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-10 mapping: establishing and exercising a capability that searches endpoint telemetry for indicators of compromise and disrupts threats evading existing controls is precisely RA-10's scope, cited at the base because RA-10 has no enhancements in SP 800-53 Rev 5. It is marked partial because the hunt here is scoped to endpoint telemetry, while a program-wide hunt capability also spans the network, data, and identity telemetry those pillars own. It is deliberately not tagged Automate because it is a human-led, hypothesis-driven analytical practice rather than a tool-driven scan or gate that replaces manual review, the same exclusion the framework applies to penetration testing and red teaming; the EDR tooling it draws on is instrumented by the outcome's other activities. It is Level 3 as a mature capability beyond the mandatory detection floor, and it is event-driven because hunts are launched in response to new threat intelligence, tradecraft, and hypotheses rather than on a fixed calendar.

##### Custom File Indicators

- **Description:** Define and deploy custom file-based indicators of compromise (cryptographic hashes, YARA rules, and file attributes) to the EDR platform so it detects and alerts on known-malicious files specific to the program's threat model.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SI-4(24) mapping, cited at the enhancement level rather than the SI-4 base because deploying and matching against defined IOCs is exactly what SI-4(24) describes, more precisely than the base's general system-monitoring intent. It shares SI-4(24) with Custom Network Indicators as a distinct slice, this activity carrying the file-based IOCs (hashes, YARA rules, and file attributes) and that activity carrying the network-based IOCs, mirroring how the Endpoint Protection outcome splits SI-3 across activities by mechanism. It is not tagged Automate because defining and loading indicator content is a configuration and definition activity rather than a scan or gate, even though the EDR then matches against it continuously; the base system-monitoring dimension of SI-4 is claimed by the EDR sensor and mode activities (EDR Sensor Deployment and EDR Passive/Audit Mode).

##### Custom Network Indicators

- **Description:** Define and deploy custom network-based indicators of compromise (malicious IP addresses, domains, URLs, and traffic signatures) to the EDR platform so it detects and alerts on adversary command-and-control and exfiltration infrastructure specific to the program's threat model.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the other half of the outcome's SI-4(24) mapping, the network-based IOCs, sharing the enhancement with Custom File Indicators as a distinct slice by mechanism. It is a detection-and-alert capability and is deliberately kept separate from Endpoint Protection's Network Protection, which blocks connections to malicious IPs and domains as SI-3 malicious-code protection: where that activity prevents the connection on the device, this activity surfaces and alerts on adversary infrastructure the program specifically cares about, so the two claim different controls for different jobs. Like Custom File Indicators it is not tagged Automate because loading indicator content is a definition activity rather than a scan or gate, and it does not re-claim the SC-7 boundary protection the network and environment domain owns.

##### EDR Blocking/Enforcement Mode

- **Description:** Configure the EDR sensor in blocking mode so it automatically kills, quarantines, or blocks a detected malicious process on the endpoint without waiting for analyst action, and document the block-mode policy scope and exclusions in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Automatic response to a detected threat is this activity's slice, carrying the outcome's SI-4(7) mapping: configuring the sensor to kill, quarantine, or block a malicious process the moment monitoring flags it is exactly the monitoring-driven automated response SI-4(7) describes, cited at the enhancement level rather than the SI-4 base because it is a response action rather than the observe-and-alert function. It is deliberately distinct from Endpoint Protection's preventive blocking, which stops known techniques by signature and rule before execution under SI-3, CM-7, and related controls, and from Endpoint Response's analyst-driven containment: this is the detection sensor's own automated reaction to a suspicious event it surfaced. It complements EDR Passive/Audit Mode, which carries the SI-4 base observe-and-alert dimension, and is Level 2 because automatic blocking is typically staged on after audit-mode tuning and carries operational risk that a base monitoring posture does not. It is tagged Automate because the sensor takes the containment action itself without an analyst in the loop, replacing manual per-alert response, and the block-mode scope and exclusions are the policy decision documented in the CMP.

##### EDR Passive/Audit Mode

- **Description:** Run the EDR sensor in passive audit mode to observe, log, and alert on suspicious and malicious activity without automatically blocking it, supporting sensor tuning, staged rollout, and environments where automatic blocking carries unacceptable operational risk.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The observe, log, and alert operating dimension is this activity's slice of the outcome's SI-4 base, shared with EDR Sensor Deployment: where that activity establishes the monitoring coverage by enrolling the sensor across the fleet, this activity is the base's detect-and-alert function that watches endpoint activity and raises alerts on suspicious and malicious behavior. SI-4 is cited at the base and marked partial because none of its Rev 5 enhancements describe general endpoint observe-and-alert monitoring more precisely than the base's system-monitoring intent, and because it carries only this operating-mode slice of the outcome's broader SI-4 family. It is the complementary counterpart to EDR Blocking/Enforcement Mode's SI-4(7) automated response, providing the non-blocking posture used for tuning, staged rollout, and environments where automatic blocking is too risky. It is Level 1 because continuous endpoint monitoring is the mandatory detection floor, and it is not tagged Automate because, like the outcome's other ongoing runtime monitoring, it observes and alerts rather than taking an automated enforcement action or serving as a pipeline gate.

##### EDR Sensor Deployment

- **Description:** Install and enroll the EDR sensor agent across the managed endpoint and compute fleet through automated deployment tooling so that every reachable host reports telemetry to the EDR platform, establishing the coverage the outcome's other EDR detection and response activities depend on.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Establishing monitoring coverage across the fleet is this activity's contribution to the outcome's SI-4 base, which it shares with EDR Passive/Audit Mode: SI-4's base language explicitly includes deploying monitoring devices strategically across the system, and enrolling the sensor on every reachable endpoint and compute host is exactly that deploy-monitoring-coverage dimension, while EDR Passive/Audit Mode provides the observe-and-alert operating dimension of the same base. It carries an independent citation rather than standing as an uncited prerequisite precisely because SI-4's deploy-monitoring-devices requirement is a distinct, control-bearing dimension the sensor rollout satisfies, unlike a pure governance step. SI-4 is cited at the base and marked partial for this coverage slice, and together with EDR Blocking/Enforcement Mode's SI-4(7) and the custom-indicator activities' SI-4(24) it makes up the outcome's SI-4 family. It is tagged Automate because the sensor is pushed and enrolled across the fleet through automated deployment tooling, replacing manual per-host installation, and recurring cost is Moderate because the EDR platform typically carries an ongoing per-endpoint subscription.

##### Unmanaged/Rogue Device Discovery (EDR-based layer, complements network and environment domain NAC quarantine)

- **Description:** Use the EDR platform's network-visibility data to identify devices communicating on the network that lack an enrolled EDR sensor, surfacing EDR coverage gaps as a detection signal for reconciliation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity deliberately carries no independent NIST Control Mapping of its own. Its EDR-based detection of devices that lack an enrolled sensor is a coverage-gap signal, not a component-inventory or detection control in its own right: CM-8(3) is already a joint two-way claim between Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery (Asset Management), and this activity feeds that existing discovery process rather than reopening the control to a three-way claim, mirroring how other supporting activities in this file (for example Provisioning Approval Workflows) contribute without an independent mapping. Its signal is distinct from Asset Management's active scanning and passive protocol-aware fingerprinting because it keys on EDR enrollment state rather than on the presence of the device itself, giving a second, agent-coverage-oriented view of the same unmanaged-device problem. Per the heading's annotation it complements the network and environment domain's NAC quarantine action, which it feeds but does not perform, so it claims neither Asset Management's CM-8(3) nor the network and environment domain's NAC control. It is tagged Automate because the EDR platform correlates enrollment state against observed network participants continuously, replacing manual coverage auditing, and it is Level 2 as a coverage-assurance layer above the mandatory primary discovery mechanisms.

##### Boot Integrity and Device Health Attestation (secure/measured boot, TPM)

- **Description:** Enable and verify secure boot, measured boot, and TPM-backed health attestation on managed endpoints and compute hosts so that each device's boot process integrity is validated and unattested or failing devices are surfaced for reconciliation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Boot-time integrity is this activity's slice, carrying two SP 800-53 Rev 5 enhancements split by dimension: SI-7(9) for the measured-boot and TPM-backed attestation that verifies the integrity of the device's boot process, and SI-7(10) for the secure-boot enforcement that protects boot firmware integrity by permitting only trusted, signed boot components to execute. Both are cited at the enhancement level as separate scoped entries because the activity genuinely spans both the verification/attestation and firmware-protection dimensions the heading names, rather than forcing one onto scope it does not match, and both are marked partial for the TPM-capable, agentable fleet. These are kept distinct from the outcome's SI-7(1), carried by Endpoint File Integrity Monitoring for the host's file, directory, and registry surface, and from Endpoint Protection's Tamper Protection, which claims the SI-7 base for the security agent's own runtime self-protection: each is a different SI-7 concern at a different layer. It is Level 2 because hardware-root-of-trust attestation strengthens posture above the mandatory detection floor and depends on TPM-capable hardware, and it is not tagged Automate because it is device-level boot verification and enforcement rather than a pipeline-integrated gate that replaces a manual review step.

#### Endpoint Response

- **Description:** Endpoint Response is the reactive tier of endpoint defense: the on-device mechanisms the security organization or an automated system invokes to contain and remediate a compromised endpoint directly on the device once Endpoint Detection has surfaced a threat. Operate the response actions the EDR/XDR platform exposes across the managed endpoint and compute fleet, including cross-source detection correlation, automated investigation and remediation, remote device and file remediation actions, network isolation of a compromised host, and interactive live-response forensic sessions. This capability owns the endpoint agent's own response mechanisms; the process and orchestration that decide when and how to trigger them, along with the broader incident lifecycle, belong to the Operate pillar's Respond domain.
- **NIST Control Mapping:** IR-4 (partial), IR-4(1) (partial), IR-4(4) (partial), IR-4(5) (partial), IR-4(12) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Endpoint/Workstation, Compute
- **Security Impact:** High
- **Supplemental Guidance:** This outcome's activities each carry a distinct slice of the IR-4 family, the endpoint-mechanism dimension of incident response, while the process, orchestration, and program-wide incident lifecycle those mechanisms serve remain with the Operate pillar's Respond domain. Extended Detection and Response carries IR-4(4) for correlating detections across endpoint, network, identity, and cloud telemetry into a single incident view, cited at that enhancement because unified cross-source incident correlation is exactly IR-4(4)'s concern; it deliberately does not claim the AU-6 audit-record-correlation family, which the Operate pillar's SIEM monitoring owns, consistent with the cross-pillar convention. Automated Investigation and Response carries IR-4(1) for the automation-driven triage, context-gathering, and remediation the platform performs with minimal analyst involvement. Device Response and File Response both carry the IR-4 base as distinct scoped slices split by target: Device Response owns the device-level remediation actions (killing a malicious process, deleting a malicious registry key or dropped artifact, running an approved remediation script), while File Response owns the file-level actions (quarantining, deleting, and restoring malicious files), the same distinct-slice pattern by which Endpoint Protection splits the SI-3 base and Endpoint Detection shares the SI-4 base; both are cited at the IR-4 base because neither action matches a more precise IR-4 enhancement. Device Isolation carries IR-4(5) for the configurable capability to network-quarantine a compromised host, cutting off its connectivity while preserving it and its management channel for investigation, cited at that enhancement because the on-device isolation mechanism provides exactly the automatic-disabling capability IR-4(5) names while also remaining invocable manually by an analyst. Live Response carries IR-4(12) for the interactive remote-shell session that supports real-time analyst-driven forensic examination and remediation of malicious code and residual artifacts on the live device. All five citations are marked partial because each activity owns its specific endpoint-mechanism slice of incident handling rather than the whole IR-4 obligation, whose planning, coordination, and program-wide execution dimensions the Operate pillar's Respond domain holds. That Respond domain (its Incident Containment, Recovery, and Lessons Learned capability, currently unpopulated) is the process and orchestration layer that decides when and how these mechanisms fire: its SOAR playbooks and automated containment procedures will call the isolation, device, and file response actions defined here, its human-in-the-loop containment path governs the OT and safety-critical cases these agent mechanisms do not reach, and its evidence-preservation and forensic activities will use the Live Response session as their on-device mechanism; those relationships are noted narratively rather than tracked as formal joint claims because that content does not yet exist to reference precisely. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because these EDR/XDR response mechanisms require an agentable endpoint or compute host; containment of the non-agentable OT and legacy asset class is handled through the Operate pillar's human-in-the-loop, operations-coordinated containment path rather than an on-device response agent.

##### Extended Detection and Response (XDR)

- **Description:** Deploy and operate the XDR platform so it correlates detections and telemetry across endpoint, network, identity, and cloud sources into a unified, prioritized incident view from which the endpoint response actions in this outcome are triggered.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(4) mapping: correlating detections and telemetry across endpoint, network, identity, and cloud sources into a single incident view is exactly the incident-information correlation IR-4(4) describes, cited at the enhancement level rather than the IR-4 base and marked partial for the endpoint-anchored correlation slice. It is the aggregation layer the outcome's other five response activities are triggered from, extending beyond single-source EDR without owning the response actions themselves. It deliberately claims no AU-6 citation, including AU-6(3): program-wide audit-record correlation is the Operate pillar's SIEM territory and is not re-claimed here. It is not tagged Automate because it is an ongoing correlation and aggregation layer rather than a pipeline-integrated gate or an automated-enforcement action, and it is Level 2 because cross-source XDR correlation strengthens posture above the mandatory single-source EDR detection floor.

##### Automated Investigation and Response

- **Description:** Configure the XDR/EDR platform's automated investigation capability to triage incoming alerts, gather related context and evidence, and take or recommend remediation actions with minimal analyst involvement, and document the automated-response scope and approval boundaries in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(1) mapping: automation-driven triage that gathers context and takes or recommends remediation with minimal analyst involvement is precisely the automated support for the incident-handling process IR-4(1) describes, cited at the enhancement level rather than the IR-4 base and marked partial for the endpoint slice. It draws on the correlated incident view Extended Detection and Response produces and drives the device, isolation, and file response mechanisms this outcome defines, but the program-wide orchestration that decides which automated actions are authorized in which conditions belongs to the Operate pillar's Respond domain (its SOAR and approval-workflow content); the automated-response scope and approval boundaries applied on the endpoint are the policy decision documented in the CMP. It is tagged Automate because the platform performs the investigation and remediation itself with minimal analyst involvement, replacing manual per-alert triage, and it is Level 3 as an AI- and automation-driven capability beyond the mandatory detection-and-response floor.

##### Device Response

- **Description:** Use the EDR/XDR platform to take remote remediation actions on a compromised device, including killing a malicious process, deleting a malicious registry key or dropped artifact, and running an approved remediation script, without physically accessing the host.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's IR-4 base mapping for the device-level remediation slice: killing a malicious process, deleting a malicious registry key or dropped artifact, and running an approved remediation script are the containment and eradication actions taken on the device itself, cited at the IR-4 base because none of the control's Rev 5 enhancements describe general remote device remediation more precisely. It shares the IR-4 base with File Response as a distinct slice split by target: this activity owns the device-level actions while File Response owns the file-level ones, mirroring how Endpoint Protection splits the SI-3 base by mechanism. It is deliberately distinct from Device Isolation, which network-quarantines the host under IR-4(5) rather than remediating on it, and it is Event-Driven and not tagged Automate because it is an analyst-invoked response action taken per incident rather than an always-on automated enforcement or a pipeline gate.

##### Device Isolation

- **Description:** Configure and use the EDR/XDR platform's network-isolation capability to quarantine a compromised host from the network on demand or by automated trigger, blocking its lateral communication while preserving it and its management channel for investigation, and document the isolation scope and release criteria in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(5) mapping: the configurable capability to network-quarantine a compromised host, cutting off its lateral connectivity while preserving it and its management channel for investigation, is exactly the automatic-disabling capability IR-4(5) names, cited at the enhancement level rather than the IR-4 base and marked partial for the network-isolation slice. It is distinct from Device Response, which remediates on the host under the IR-4 base rather than isolating it, and the isolation scope and release criteria are the policy decision documented in the CMP. It is tagged Automate because the mechanism can quarantine the host automatically on trigger, replacing manual network quarantine, while remaining invocable manually by an analyst; the Operate pillar's Respond domain owns the orchestration and playbooks that decide when an automatic isolation fires. It is Level 2 because on-demand and automated host isolation strengthens containment posture above the mandatory response floor.

##### File Response

- **Description:** Use the EDR/XDR platform to act on malicious files across the fleet, quarantining or deleting a confirmed-malicious file wherever it is found and restoring a file from quarantine when a detection is determined to be a false positive.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's IR-4 base mapping for the file-level response slice, sharing the IR-4 base with Device Response as a distinct slice split by target: where Device Response acts on the device (processes, registry keys, remediation scripts), this activity acts on malicious files, quarantining or deleting a confirmed-malicious file across the fleet and restoring it from quarantine on a false positive. It is cited at the IR-4 base because malicious-file quarantine and restore is a per-incident response action rather than a more precise IR-4 enhancement's mechanism. It is the reactive-eradication counterpart to Endpoint Protection's preventive malicious-code blocking and deliberately does not re-claim that outcome's SI-3 mapping: SI-3 there is the block-before-execution layer, while this is the after-detection response action, so the two claim different controls for different jobs. It is Event-Driven and not tagged Automate because it is an analyst-invoked response action taken per incident rather than an automated enforcement or a pipeline gate.

##### Live Response

- **Description:** Establish an interactive live-response session capability that gives an authorized analyst a real-time remote shell on a compromised endpoint for hands-on forensic collection, examination, and remediation, and restrict session initiation to authenticated, authorized responders.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IR-4(12) mapping: an interactive remote-shell session for real-time collection, examination, and remediation of malicious code and residual artifacts on the live device is precisely the forensic-analysis dimension IR-4(12) describes, cited at the enhancement level rather than the IR-4 base and marked partial for the on-device session slice. It is the endpoint mechanism that the Operate pillar's Respond domain evidence-preservation and forensic activities (currently unpopulated) will use for on-device evidence collection, a relationship noted narratively here without claiming that domain's forensic-process and chain-of-custody territory. It is deliberately not tagged Automate because it is a human-led, interactive analyst session rather than a tool-driven scan, gate, or automated-enforcement action, the same exclusion the framework applies to threat hunting and penetration testing, and it is Level 3 as a mature, hands-on forensic capability beyond the mandatory response floor; session initiation is restricted to authenticated, authorized responders.

### Configuration Management Planning

Configuration Management Planning consolidates the configuration-management determinations produced across the domain's other capabilities (Asset Lifecycle, Endpoint Policy Orchestration, and Endpoint Security) into a single governing document rather than leaving each capability's policies, thresholds, and procedures scattered across separate outcomes. It exists because secure-provisioning criteria, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds are all configuration-management decisions in substance, even though they are made by different capabilities; the Configuration Management Plan (CMP) is where they become one referenceable, AO-facing artifact. Unlike the Identity domain's Account Management Plan, this capability does not need its own compliance-verification outcome: Endpoint Policy Orchestration's Configuration Monitoring outcomes and Endpoint Compliance already check live configuration against what the CMP documents on an ongoing basis domain-wide, so a duplicate verification function here would only re-cover ground those outcomes already own.

#### Configuration Management Plan (CMP)

- **Description:** The Configuration Management Plan (CMP) is the governing configuration-management plan-type deliverable for the Device and Infrastructure domain. Asset Lifecycle, Endpoint Policy Orchestration, and Endpoint Security each hand their provisioning, change-control, decommissioning, policy, and response-threshold determinations to this single authoritative document rather than leaving them scattered across their own outcomes. It is the concrete artifact that operationalizes the program's configuration-management policy and procedures, giving provisioning, baseline enforcement, compliance, and endpoint protection and response activities one referenceable source.
- **NIST Control Mapping:** CM-1 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Endpoint/Workstation, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** The CMP is the single document into which determinations from across the domain consolidate rather than a plan authored in isolation: Secure-By-Default Provisioning and Provisioning Approval Workflows (Secure Resource Provisioning), and Change Approval Workflow and Emergency Change Process (Asset Lifecycle Change Control), record their criteria there from Asset Lifecycle; Compliance Policy Definitions (Endpoint Compliance) and Service Restriction Policy Framework (Policy Service Restrictions) do so from Endpoint Policy Orchestration; and Application Control and Host Firewalls (Endpoint Protection) do so from Endpoint Security. CM-1 is mapped partial because this outcome operationalizes the configuration-management slice of the policy-and-procedures requirement; the broader CM-family policy is satisfied across other domains and the program's governance outcomes. CM-1 has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.

##### CMP Development and Authoring

- **Description:** Author the Configuration Management Plan, consolidating the secure-provisioning criteria, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds produced across the domain's capabilities into a single governing document.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is where the determinations produced across Asset Lifecycle, Endpoint Policy Orchestration, and Endpoint Security are captured, including Secure-By-Default Provisioning (Secure Resource Provisioning), Change Approval Workflow (Asset Lifecycle Change Control), Compliance Policy Definitions (Endpoint Compliance), and Application Control (Endpoint Protection) among others; it is authored once those determinations exist and depends on them rather than defining them from scratch. Its One-Time issuance is thereafter kept current by CMP Periodic Review and Revision.

##### CMP Review and Approval

- **Description:** Route the drafted CMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)

##### CMP Periodic Review and Revision

- **Description:** Review the CMP on a defined cadence and revise it to reflect changes in provisioning mechanisms, baseline standards, endpoint protection tooling, or governing requirements.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity supersedes the One-Time issuance produced by CMP Development and Authoring, keeping the plan current as the determinations it consolidates across Asset Lifecycle, Endpoint Policy Orchestration, and Endpoint Security change over time.

### Vulnerability and Patch Management Planning

Where Configuration Management Planning gathers the domain's configuration-management determinations, this capability does the same for its flaw-remediation ones: the remediation service levels, prioritization criteria, directive-compliance channel, and risk-acceptance workflow that Endpoint Policy Orchestration and Endpoint Security each set while designing their own engineering work. The Vulnerability and Patch Management Plan (VPMP) is where those determinations become one referenceable, AO-facing artifact instead of policy embedded in the activities that produced it. No separate compliance-verification outcome is needed here either, since Patch Compliance Tracking and Reporting already measures live remediation status against what the plan documents.

#### Vulnerability and Patch Management Plan (VPMP)

- **Description:** The Vulnerability and Patch Management Plan (VPMP) is the Device and Infrastructure domain's second governing plan-type deliverable, standing alongside the CMP and holding the flaw-remediation half of the domain's determinations. It records the maximum time allowed to remediate a flaw at each severity tier, the criteria by which discovered vulnerabilities are ranked for remediation, and the workflow through which a flaw that cannot be fixed on that schedule is formally risk-accepted. Give the scanning, patching, and compliance-tracking activities that operate against those determinations one authoritative source to be measured against.
- **NIST Control Mapping:** RA-1 (partial), SI-1 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Endpoint/Workstation, Network Infrastructure, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** The VPMP is assembled from determinations made elsewhere rather than authored in isolation: Patch/Vulnerability Remediation SLA Policy, Risk-Based Prioritization Criteria, and Exception and Risk Acceptance Workflow (Vulnerability and Patch Management) record their timeframes, ranking criteria, and risk-acceptance path there, and Patching and Updates (Endpoint Protection, Endpoint Security) applies patches within the SLAs it holds. RA-1 and SI-1 are each cited partial and split by subject: the prioritization and risk-acceptance content is the risk-assessment slice of the policy-and-procedures requirement RA-1 covers, while the remediation timeframes and flaw-correction procedures are the system-and-information-integrity slice SI-1 covers, and both remain partial because the wider RA- and SI-family policy is satisfied across other domains and the Manage pillar's governance outcomes. Neither control has enhancements defined in SP 800-53 Rev 5, so the base-control citations are already the maximum available specificity. This plan is kept separate from the CMP rather than folded into it because the two are consumed by different readers on different cadences: the CMP is the standing configuration baseline an engineer builds and audits against, whereas the VPMP is the remediation clock an assessor and an operations team measure open findings against, and merging them would bury the second inside the first. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the same grounds as the Vulnerability and Patch Management outcome whose determinations it records, the non-agentable OT and legacy asset class being governed through Unpatchable/Legacy Asset Compensating Controls rather than a standard remediation schedule.

##### VPMP Development and Authoring

- **Description:** Author the Vulnerability and Patch Management Plan, consolidating the remediation service levels, risk-based prioritization criteria, security-directive intake and compliance-tracking procedure, and exception and risk-acceptance workflow produced across the domain's capabilities into a single governing document.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity captures determinations that already exist rather than making them, drawing on Patch/Vulnerability Remediation SLA Policy, Risk-Based Prioritization Criteria, IAVM/Security Directive Intake and Compliance Tracking, and Exception and Risk Acceptance Workflow (Vulnerability and Patch Management) and on the compensating-control dispositions Unpatchable/Legacy Asset Compensating Controls establishes for assets no patch can reach; it is authored once those determinations are settled and depends on them. Its One-Time issuance is thereafter kept current by VPMP Periodic Review and Revision.

##### VPMP Review and Approval

- **Description:** Route the drafted VPMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Approval matters more here than for a purely internal standard because the remediation timeframes the plan fixes are what an assessor measures every open finding against and what the risk-acceptance workflow grants exceptions from, so they must carry the accountable authority's signature rather than an engineering team's preference.

##### VPMP Periodic Review and Revision

- **Description:** Review the VPMP on a defined cadence and revise it to reflect changes in the program's threat environment, risk tolerance, scanning and patching tooling, or governing requirements.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity supersedes the One-Time issuance produced by VPMP Development and Authoring, keeping the plan current as the determinations it consolidates change. Accumulated exceptions are a standing input to the review: a severity tier whose SLA is routinely risk-accepted rather than met is evidence the timeframe was set against an operational reality the program does not have, and the review is where that is corrected in the plan instead of absorbed case by case.

## Network and Environment

Network and Environment controls the flow of data across system boundaries and limits how far a compromise can spread once it occurs. The domain provides the segmentation and boundary enforcement that keeps an endpoint or identity failure from moving laterally through the environment. Its scope covers three areas: network management and segmentation, network boundary security, and network visibility. Segmentation work ranges from centralized policy enforcement and the discovery and retirement of insecure legacy protocols through macro and micro segmentation to IT and OT zone and conduit models and network access control, so that both conventional and cyber-physical segments are governed. Boundary security assembles private connectivity, firewalls, DDoS protection, web application firewalls, secure remote access, unidirectional gateways, cross domain solutions, and the ports, protocols, and services matrix into a layered perimeter. Network visibility then adds intrusion detection and prevention, trusted, private, and threat-protected DNS services, and passive monitoring for OT segments, giving the operate pillar the telemetry it depends on.

### Network Management and Segmentation

Network Management and Segmentation establishes how the network is centrally governed and how it is divided so that a compromise in one segment cannot freely reach another. It spans three complementary concerns: standardizing and centrally monitoring the network infrastructure itself (policy enforcement, firewall and routing configuration, telemetry, and drift detection), discovering and retiring the cleartext and cryptographically obsolete protocols still running on that infrastructure, and segmenting the network into progressively finer-grained boundaries, from macro-level subnet design through workload-level micro-segmentation to the zone-and-conduit model IEC 62443 prescribes for IT/OT boundaries, plus the device-level admission control that decides what is allowed onto a segment in the first place. Where Device and Infrastructure's Baseline Configuration Standards and Endpoint Policy Orchestration establish and monitor secure defaults for compute, storage, and platform-service assets, this capability performs the same discipline for the network infrastructure and topology those assets sit behind.

#### Network Centralization and Standardization

- **Description:** Network Centralization and Standardization brings the program's network infrastructure (routers, switches, and firewalls, along with their own configuration) under a single, centrally governed standard, so that firewall rules, routing policy, and device configuration are defined once, applied from one control point, and continuously checked for drift rather than hand-maintained device by device. Stand up the central policy-enforcement and telemetry platforms, define the approved firewall and routing baseline, govern changes to network resource configuration, and detect and surface drift away from that baseline. This is the network-infrastructure counterpart to the baseline definition and drift monitoring Device and Infrastructure's Baseline Configuration Standards and Endpoint Policy Orchestration perform for compute, storage, and platform-service assets, compressed into one outcome rather than split across separate baseline and monitoring capabilities.
- **NIST Control Mapping:** CM-2 (partial), CM-3 (partial), CM-6(1) (partial), SI-4 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** CM-2 is claimed partial as an independent, network-infrastructure-scoped slice: Firewall Standardization and Routing Management documents the approved firewall ruleset and routing baseline network devices must conform to, and Centralized Policy Enforcement applies and maintains that baseline centrally rather than device by device, the two together establishing and maintaining the baseline configuration for the network-infrastructure asset class. This is a new, independent CM-2 claim scoped to network infrastructure, not a member of any joint-tracking group, and distinct from the several CM-2 claims Baseline Configuration Standards makes for the compute, storage, and platform-service asset classes, none of which claim network infrastructure. CM-3 is claimed partial for Network Resource Configuration Governance, which governs and approves changes to network resource configuration; it is scoped to network resources and deliberately distinct from Asset Lifecycle Change Control's CM-3 (full) claim, which the framework scopes to compute, storage, and platform-service assets, so the two occupy disjoint asset scopes rather than competing for the same obligation. CM-6(1) is claimed partial for Firewall/Routing Configuration Drift Detection and Alerting, the verify dimension, cited at the enhancement level because automatically scanning live firewall and routing configuration against the documented baseline and alerting on divergence is precisely the automated verification the enhancement names; this is an independent, network-infrastructure-scoped CM-6(1) claim, separate from the four-way compute/storage/platform-service joint claim and from Endpoint Compliance's end-user-device claim, none of which cover network infrastructure. SI-4 is claimed partial for Centralized Network Telemetry and Analytics Platform, which stands up the network-monitoring capability itself (flow logs, device logs, and traffic metadata collected and analyzed centrally); the base control is cited because this outcome establishes the monitoring capability rather than performing a specific SI-4 enhancement's detection function. That telemetry platform is protective infrastructure the Operate pillar's SIEM and Detect domain later consume; this outcome owns establishing and centralizing the network-monitoring capability, not the detection analytics and response the Operate pillar performs on top of it. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because governance of OT network segments is handled by the IT/OT Zone and Conduit Segmentation capability and the passive OT monitoring later in the Network and Environment domain rather than by this conventional-network-infrastructure outcome; Deployment Type is the union across this outcome's activities, all of which apply across the conventional cloud, on-premises, hybrid, and air-gapped network estate.

##### Centralized Policy Enforcement

- **Description:** Stand up and operate the central control point that applies firewall, routing, and segmentation policy uniformly across the network estate from a single management plane rather than through per-device configuration.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the central apply-and-maintain dimension of the outcome's CM-2 (partial) mapping for network infrastructure: it enforces the approved baseline Firewall Standardization and Routing Management defines, so the two together establish and maintain the network-infrastructure baseline configuration. It is the standing enforcement platform itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate; the automated verification of what it enforces is carried by Firewall/Routing Configuration Drift Detection and Alerting.

##### Firewall Standardization and Routing Management

- **Description:** Define and document the approved firewall ruleset and routing configuration baseline that network devices must conform to, and record it as the network-infrastructure standard the enforcement and drift-detection layers measure against.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the define-and-document dimension of the outcome's CM-2 (partial) mapping, producing the approved firewall and routing baseline that Centralized Policy Enforcement applies and Firewall/Routing Configuration Drift Detection and Alerting verifies against. It is event-driven because the standard is revised when the approved firewall or routing configuration changes rather than on a fixed cadence.

##### Centralized Network Telemetry and Analytics Platform

- **Description:** Deploy the platform that centrally collects and analyzes network telemetry (flow logs, device logs, and traffic metadata) across the network estate as the program's network-monitoring capability.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is where the outcome's SI-4 (partial) mapping lands: it establishes the centralized network-monitoring capability itself rather than any single detection function, which is why SI-4 is cited at the base. The telemetry it centralizes is protective infrastructure the Operate pillar's SIEM and Detect domain later consume; this activity owns standing up and centralizing the collection and analysis capability, not the detection analytics and response the Operate pillar performs on top of it.

##### Network Resource Configuration Governance

- **Description:** Establish the governance process that routes every change to network resource configuration through documented review and approval before it is applied, and document the process in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-3 (partial) claim, scoped to network resource configuration and distinct from Asset Lifecycle Change Control's CM-3 (full) claim on compute, storage, and platform-service assets, so the two govern disjoint asset scopes. It is event-driven because approvals are exercised per change request, and it documents its process in the CMP rather than deriving a separate network plan. It is also the change-control gate a network device's firmware or software patch is applied through, the vehicle Vulnerability and Patch Management (Endpoint Policy Orchestration) relies on for the correct dimension of its SI-2 (partial) claim on the network-infrastructure asset class; this activity does not itself track remediation SLAs or patch-compliance status, which remain that outcome's.

##### Firewall/Routing Configuration Drift Detection and Alerting

- **Description:** Continuously scan live firewall and routing configuration against the documented approved baseline and raise an alert whenever a network device's configuration has drifted from that baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping lands for network infrastructure, and is tagged Automate because tool-driven configuration scanning evaluates live firewall and routing configuration against its baseline automatically, replacing manual device-by-device inspection; the drift it detects is surfaced by Network Security Posture Dashboard. Its check is against the baseline Firewall Standardization and Routing Management maintains rather than one it derives itself, mirroring Endpoint Policy Orchestration's Compute Baseline Drift Detection and Alerting for the network-infrastructure asset class.

##### Network Security Posture Dashboard

- **Description:** Build and maintain a dashboard that surfaces the program's network security posture, including segmentation coverage, firewall rule health, and DDoS/WAF alert status, as a single view for the PMO ISSE and network owners.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is tagged Visualize because it presents network security posture as a dashboard view rather than performing the scanning itself; the firewall rule health it shows is the drift Firewall/Routing Configuration Drift Detection and Alerting produces, while the segmentation coverage it surfaces is fed by Network Macro Segmentation and Network Micro Segmentation and the DDoS/WAF alert status by Network Boundary Security's DDoS Protection and Web Application Firewall outcomes, so its claimed scope stays within what this capability presents and does not reach for those outcomes' controls. It is Level 2 because the mandatory verify obligation is met by the detection activity, while the dashboard strengthens posture visibility rather than independently gating ATO.

#### Insecure Services and Protocols

- **Description:** Insecure Services and Protocols targets the cleartext and cryptographically obsolete protocols still carrying traffic on the program's network, Telnet, FTP, SMBv1, unencrypted LDAP, SNMPv1 and v2c, and deprecated SSL and TLS versions among them, each of which hands credentials or data to anyone positioned on the path. Find where each one is still in use, retire it in favor of its secure equivalent wherever the system at either end can be moved, and where a legacy system genuinely cannot be migrated, constrain the surviving protocol with compensating controls and register it as a bounded exception. This is the retirement arm of the capability: its discovery exists to remove a weakness from the network rather than to watch for an adversary using one.
- **NIST Control Mapping:** CM-7(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute, Endpoint/Workstation, OT/ICS Device, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-7(1) is claimed partial because the enhancement obliges an organization to review the system to identify unnecessary and nonsecure functions, ports, protocols, software, and services and then to disable or remove them, and this outcome is that obligation applied to the nonsecure half at protocol scope: Insecure Protocol Discovery performs the review from the network side and Insecure Services and Protocols Disabling performs the disable-or-remove disposition. It is cited at the enhancement rather than the CM-7 base for the same reason the Device and Infrastructure claim is, the identify-and-disable-what-is-nonsecure language matching this work far more precisely than the base's general least-functionality intent. This is a second independent CM-7(1) claimant alongside Endpoint Policy Orchestration's Unapproved Service Usage Monitoring and Alerting, and the two are disjoint in both scope and dimension: that outcome enumerates running services on agentable hosts against the permitted-service policy and explicitly leaves the terminal disable-or-remove disposition to the workflows it feeds, while this outcome observes protocols on the wire, reaching network devices, appliances, and OT and legacy equipment no host agent can enumerate, and owns the retirement of the protocol itself. Neither claim reopens the other, following the independent-claim pattern this domain uses for its shared SC-7 and AC-4 bases. The CM-7 base is likewise not reopened: it is held at four disjoint scopes across Baseline Configuration Standards, Endpoint Policy Orchestration, and Endpoint Security, and Policy Service Restrictions' service restriction policy already names the prohibited and nonsecure protocol set, so this outcome enforces that policy on the network rather than re-deriving it. SI-4(22), held by Ports, Protocols, and Services Matrix (PPSM), is not reopened either, because that claim detects services reachable at a boundary that were never authorized, whereas this outcome's discovery finds protocols that are insecure whether or not they are registered: an approved, correctly-registered FTP entry is in scope here and out of scope there. SC-8 is not claimed: encrypting a surviving legacy flow is the transmission-protection obligation the Data domain's encryption and cryptographic management outcomes carry, and Compensating Controls Implementation applies those controls together with the network and environment domain's own segmentation rather than re-claiming either, the same inheritance convention Device and Infrastructure's Unpatchable/Legacy Asset Compensating Controls uses for its network-facing activities; the residual-risk record for a retained protocol runs through that capability's existing exception and risk-acceptance workflow rather than a new RA-7 claim here. Deployment Type spans the full estate because obsolete protocols surface in every environment a program runs, and Cyber-Physical System (OT/ICS) is included because OT and legacy equipment is where they concentrate most; Insecure Services and Protocols Disabling is the one activity whose applicability is narrower than that footprint, since much industrial equipment offers no secure alternative and no way to turn the insecure protocol off, which is precisely why the compensating-controls activity exists, an exception noted in that activity's own guidance per the Deployment Type union rule.

##### Insecure Protocol Discovery

- **Description:** Locate every place a cleartext or cryptographically obsolete protocol is still in use by analyzing the program's network telemetry and running targeted scans across the estate, and record each finding with its endpoints, its owning system, and the secure protocol that should replace it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the review-and-identify dimension of the outcome's CM-7(1) (partial) mapping, and it deliberately works from the network rather than from the host, so that a switch, printer, appliance, or OT device that no service-enumeration agent can reach is still caught by the protocol it speaks. It draws on the Centralized Network Telemetry and Analytics Platform that Network Centralization and Standardization established rather than standing up a new collection capability, so it adds no independent SI-4 citation, and it is tagged Automate because tool-driven telemetry analysis and scanning replace system-by-system manual inspection. Where a scan would touch OT segments it is run passively against observed traffic rather than by active probing, consistent with every OT observation path in the framework.

##### Insecure Services and Protocols Disabling

- **Description:** Turn off each discovered insecure service and protocol in the host, service, and network-device configuration once its traffic has been moved onto the secure replacement, and confirm by re-scan that the protocol no longer answers anywhere it was found.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the disable-or-remove dimension of the outcome's CM-7(1) (partial) mapping, the terminal disposition the Endpoint-scoped CM-7(1) claim explicitly defers rather than closes. Its applicability is narrower than the outcome's Deployment Type: on much OT and legacy equipment the insecure protocol is the only one the device speaks and cannot be turned off at all, and those cases pass to Compensating Controls Implementation instead of being forced. It is not tagged Automate because moving a system onto a secure replacement is engineering work coordinated with the system owner rather than a tool-driven gate, and it is event-driven because retirements proceed per finding as owners are engaged rather than on a fixed cadence.

##### Compensating Controls Implementation

- **Description:** Where a legacy system cannot be moved off an insecure protocol, constrain the surviving flow to a dedicated segment and its named peers, carry it inside an encrypted tunnel wherever the endpoints permit one, raise monitoring on it, and register the retained protocol as a bounded, approved exception in the PPSM baseline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation because every control it applies is owned elsewhere and inherited here: the segment-and-named-peer restriction is the AC-4 and SC-7(5) enforcement Network Micro Segmentation performs, the encrypted tunnel discharges the transmission-protection obligation the Data domain's encryption outcomes hold, and the heightened watch leans on the Operate pillar's detection apparatus, the same inheritance pattern Device and Infrastructure's Unpatchable/Legacy Asset Compensating Controls follows for its network-facing activities. It is what makes the Cyber-Physical System (OT/ICS) portion of the outcome's Deployment Type meaningful, since industrial equipment frequently offers no secure protocol at all, and the exception it produces is registered in the existing PPSM baseline rather than a separate list, so a retained insecure protocol remains visible to the recertification cycle that baseline already runs. It is not tagged Automate because it is standing, inherited enforcement rather than a pipeline-integrated gate that replaces manual review.

#### Network Macro Segmentation

- **Description:** Network Macro Segmentation divides the network into large, topology-level boundaries so that broad classes of systems sit behind their own managed interfaces and a compromise in one cannot move laterally into another without crossing an enforced boundary. Design the overall segmented topology, isolate high-risk workload classes into their own boundary, and document the subnet and segment allocation that realizes that design. This is the coarse-grained, architecture-level layer of segmentation that the finer Network Micro Segmentation and IT/OT Zone and Conduit Segmentation outcomes build inside.
- **NIST Control Mapping:** SC-7 (partial), SC-7(21) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute
- **Security Impact:** High
- **Supplemental Guidance:** SC-7 is claimed partial at the base because Network Topology Design and Subnet Allocation and Segmentation Plan establish the program's overall boundary architecture and the subnet or segment allocation that realizes it, which is the general boundary-protection intent the base control describes before any single enhancement's mechanism applies; this is an independent, macro-topology-scoped SC-7 claim distinct from the enhancement-level SC-7 claims the sibling Network Micro Segmentation and Network Boundary Security outcomes make. SC-7(21) is claimed partial for High-Risk Workload Isolation and is deliberately placed here rather than in Network Micro Segmentation: SC-7(21)'s discussion describes isolating system components that perform different missions or business functions by separating them into physically or logically distinct networks or subnetworks, which is precisely what isolating a high-risk workload class into its own macro boundary does, whereas micro-segmentation's component isolation is delivered through flow-rule enforcement and default-deny posture rather than mission-differentiated subnet separation, so it maps more naturally to AC-4 and SC-7(5) there instead. Placing SC-7(21) solely at the macro level keeps it a single, cleanly-owned claim rather than a joint claim split across both segmentation outcomes. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because OT segmentation is owned by the IT/OT Zone and Conduit Segmentation capability; Deployment Type is the union across this outcome's activities, all of which apply across the conventional cloud, on-premises, hybrid, and air-gapped network estate.

##### Network Topology Design

- **Description:** Design the program's overall segmented network topology, defining the macro-level boundaries and managed interfaces that separate broad system classes, and record it as the architecture the subnet allocation and downstream micro-segmentation build within.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the design dimension of the outcome's SC-7 (partial) mapping, producing the macro boundary architecture that High-Risk Workload Isolation places workloads into and Subnet Allocation and Segmentation Plan records. It is the foundation the other two activities build on, and is event-driven because the topology is revised when the network architecture changes rather than on a fixed cadence.

##### High-Risk Workload Isolation

- **Description:** Isolate high-risk workload classes, such as internet-facing services, administrative planes, and sensitive data stores, into their own macro boundary so they cannot be reached from lower-trust segments except through an enforced managed interface.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-7(21) (partial) mapping, cited at the enhancement level because separating a mission-differentiated, high-risk workload class into its own physically or logically distinct subnetwork is exactly the isolation of system components SC-7(21)'s discussion describes, more precisely than SC-7's general boundary intent. It is event-driven because isolation boundaries are applied and revised as high-risk workload classes are identified rather than on a fixed cadence.

##### Subnet Allocation and Segmentation Plan

- **Description:** Allocate the subnets and network segments that realize the topology design, and document the allocation scheme and its segment-to-boundary assignments in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the define-and-document dimension of the outcome's SC-7 (partial) mapping, recording the concrete subnet and segment allocation that realizes Network Topology Design's architecture. Despite the "Plan" in its name, its output is documented in the CMP alongside the network configuration baseline rather than deriving a new acronymed plan-type deliverable, and it is event-driven because the allocation is updated when the topology changes.

#### Network Micro Segmentation

- **Description:** Network Micro Segmentation enforces fine-grained, workload- and application-level boundaries inside the macro segments, so that each workload may communicate only with the specific peers its function requires and nothing else by default. Map the communication each workload legitimately needs, express it as allow and deny rules applied against workload security groups, and monitor the resulting flow logs to keep the ruleset tight. This is the fine-grained layer that operates within the macro boundaries Network Macro Segmentation establishes.
- **NIST Control Mapping:** AC-4 (partial), SC-7(5) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** AC-4 is claimed partial because Communication Requirements Mapping defines the approved workload-to-workload flows and Allow and Deny Rules enforce those approved authorizations at workload granularity, which is the flow-control enforcement the base control names; the base is cited rather than an enhancement because AC-4's general intent of enforcing approved information flows describes allow/deny enforcement between workloads more directly than any single AC-4 enhancement's narrower scope. SC-7(5) is claimed partial for Allow and Deny Rules because micro-segmentation's defining posture is to deny traffic between workloads by default and permit it only by explicit exception, which is exactly this enhancement's mechanism, cited at the enhancement level because the default-deny posture is more specific than SC-7's general boundary-protection intent. SC-7(21) is deliberately not claimed here: it is owned by Network Macro Segmentation's High-Risk Workload Isolation, where mission-differentiated component classes are separated into distinct subnetworks (the pattern SC-7(21)'s discussion describes), while micro-segmentation's component isolation is achieved through the AC-4 and SC-7(5) flow enforcement above rather than through a separate SC-7(21) claim, keeping SC-7(21) a single cleanly-owned claim rather than a split joint claim. Workload/Application-Based Security Grouping carries no independent control citation because it is the grouping construct the allow and deny rules are written against rather than a control obligation of its own, and Flow Logs Monitoring and Optimization consumes the Centralized Network Telemetry and Analytics Platform that Network Centralization and Standardization's SI-4 claim already established rather than standing up a new monitoring capability, so it too adds no independent citation. Cyber-Physical System (OT/ICS) is excluded from Deployment Type because OT segmentation is owned by the IT/OT Zone and Conduit Segmentation capability; Deployment Type is the union across this outcome's activities, all of which apply across the conventional cloud, on-premises, hybrid, and air-gapped network estate.

##### Communication Requirements Mapping

- **Description:** Map the workload-to-workload and application-to-application communication each system legitimately requires, and record it as the approved-flow baseline the allow and deny rules are derived from.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the define dimension of the outcome's AC-4 (partial) mapping, producing the approved-flow baseline that Allow and Deny Rules enforce. It is event-driven because the mapping is revised as applications and their communication dependencies change rather than on a fixed cadence.

##### Allow and Deny Rules

- **Description:** Express the approved communication baseline as allow and deny rules applied at workload granularity with a default-deny posture, permitting only the flows the mapping authorized and denying all others.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries both the enforcement dimension of the outcome's AC-4 (partial) mapping and its SC-7(5) (partial) claim: it enforces the approved flows Communication Requirements Mapping defines (AC-4) and does so from a deny-by-default posture that permits traffic only by explicit exception (SC-7(5)). The rules are written against the security groups Workload/Application-Based Security Grouping provides, and enforcement is continuous. It is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### Workload/Application-Based Security Grouping

- **Description:** Group workloads and applications into security groups by role, sensitivity, or application tier so the allow and deny rules can be written against stable group identities rather than individual addresses.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it is the grouping construct the Allow and Deny Rules are applied against rather than a control obligation of its own, in the same supporting role Provisioning Approval Workflows plays elsewhere in this file. It is Level 2 because the mandatory flow-enforcement obligation is met by Allow and Deny Rules while stable security grouping strengthens the manageability of that enforcement, and it is event-driven because groups are revised as workloads are added or reclassified.

##### Flow Logs Monitoring and Optimization

- **Description:** Monitor the segmentation flow logs to confirm traffic conforms to the allow and deny model and to identify unused or over-permissive rules, feeding rule tightening back into the ruleset.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it consumes the Centralized Network Telemetry and Analytics Platform that Network Centralization and Standardization's SI-4 (partial) claim already established rather than standing up a new monitoring capability; the flow analysis it performs is a segmentation-specific use of that platform whose optimization output refines the AC-4 allow and deny ruleset. It is tagged Automate because tool-driven, continuous flow-log analysis against the segmentation model replaces manual log inspection to surface unused or over-permissive rules, and it is Level 2 because the mandatory enforcement obligation is met by Allow and Deny Rules while this monitoring strengthens the tightness of that enforcement.

#### IT/OT Zone and Conduit Segmentation (IEC 62443)

- **Description:** IT/OT Zone and Conduit Segmentation applies IEC 62443's zone-and-conduit model to the program's operational-technology estate, grouping OT and legacy assets into security zones by criticality and controlling every conduit (the defined communication path between zones) so that traffic crosses a zone boundary only where it is explicitly authorized. Define the zone-and-conduit model, enforce allow-listed communication through the conduits, passively monitor zone-to-zone flows, and validate that the segmentation holds as designed. This is the OT-specific segmentation discipline that runs parallel to what Network Macro Segmentation and Network Micro Segmentation do for the IT estate, collapsing both the macro-level component isolation and the micro-level flow enforcement into the single zone-and-conduit construct IEC 62443 prescribes for cyber-physical networks.
- **NIST Control Mapping:** SC-7 (partial), SC-7(21) (partial), AC-4 (partial), SC-7(5) (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** SC-7 is claimed partial at the base for the zone-and-conduit boundary architecture Zone and Conduit Model Definition establishes, the general boundary-protection intent the base control describes before any single enhancement's mechanism applies; this is an independent, OT-zone-scoped SC-7 claim disjoint from Network Macro Segmentation's IT-topology-scoped SC-7 base claim. SC-7(21) is claimed partial because grouping OT and legacy assets into criticality-differentiated security zones is exactly the isolation of components performing different missions or functions into distinct networks that SC-7(21)'s discussion describes, applied to the OT asset class rather than the IT workload classes Network Macro Segmentation's High-Risk Workload Isolation isolates; this outcome is the second independent SC-7(21) claimant, and because it is an independent claim scoped to a cleanly distinct asset class rather than a joint claim, Network Macro Segmentation's existing SC-7(21) claim is left unchanged. AC-4 is claimed partial for Conduit Access Control and Allow-Listing, which enforces the approved zone-to-zone flows through the conduits, the second independent AC-4 claimant after Network Micro Segmentation and scoped to the OT conduit boundary rather than IT workload flows. SC-7(5) is claimed partial for that same activity because conduit allow-listing permits only explicitly authorized flows and denies all other zone-to-zone traffic by default, the second independent SC-7(5) claimant after Network Micro Segmentation's Allow and Deny Rules. This outcome is the one place in the capability that claims both the isolation control Network Macro Segmentation owns and the flow-enforcement controls Network Micro Segmentation owns, because IEC 62443's zone-and-conduit model unifies, for OT, the macro-level component isolation and the micro-level flow control the framework splits across two separate outcomes for IT. Zone-to-Zone Data Flow Monitoring carries no independent citation: its monitoring is passive, consistent with every OT observation path in the framework, and it is fed by the Network and Environment domain's own OT-specific passive monitoring outcome (OT/Legacy Passive Monitoring, Network Visibility) rather than the active Centralized Network Telemetry and Analytics Platform, so it neither reaches for that outcome's SI-4(13)/SI-4(5) claims nor reopens SI-4 here. Zone Segmentation Enforcement Validation likewise carries no independent citation, standing as the automated verification that the SC-7, SC-7(21), AC-4, and SC-7(5) boundaries the other activities establish are enforced as designed rather than a control obligation of its own. Cyber-Physical System (OT/ICS) is included in Deployment Type, unlike the three IT-focused sibling outcomes in this capability that each exclude it, because this outcome is the OT segmentation those siblings defer to; Cloud and Hybrid are excluded because OT and legacy equipment runs on the on-premises, air-gapped, and cyber-physical networks rather than being cloud-hosted, matching Secure OT/Legacy Device Baselines and OT/Legacy Passive Protocol-Aware Discovery.

##### Zone and Conduit Model Definition

- **Description:** Group the program's OT and legacy assets into criticality-based security zones, define the conduits that carry the authorized communication between those zones, and document the resulting zone-and-conduit model in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-7 (partial) base claim for the zone-and-conduit boundary architecture and its SC-7(21) (partial) claim for the criticality-based zone isolation, since assigning OT and legacy assets to criticality-differentiated zones is itself the component isolation SC-7(21) names. It is the design foundation the conduit-enforcement and validation activities build on, documented in the CMP alongside the network segmentation records rather than deriving a separate plan, and it is event-driven because the zone model is revised as the OT architecture changes rather than on a fixed cadence.

##### Conduit Access Control and Allow-Listing

- **Description:** Enforce allow-listed communication through each conduit so that only the explicitly authorized zone-to-zone flows are permitted and all other traffic between zones is denied by default.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries both the outcome's AC-4 (partial) mapping, enforcing the approved zone-to-zone flows through the conduits, and its SC-7(5) (partial) mapping, permitting those flows only by explicit exception from a deny-by-default posture, the same pairing Network Micro Segmentation's Allow and Deny Rules carries for IT workload flows but scoped here to the OT conduit boundary. It is the standing conduit-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate, and enforcement is continuous.

##### Zone-to-Zone Data Flow Monitoring

- **Description:** Passively observe the traffic traversing zone conduits to confirm it conforms to the allow-listed model and to surface anomalous or unauthorized zone-to-zone flows for operator investigation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation because its monitoring is passive and is fed by the Network and Environment domain's own OT-specific passive monitoring outcome (OT/Legacy Passive Monitoring, Network Visibility) rather than standing up a new monitoring capability or consuming the active Centralized Network Telemetry and Analytics Platform, keeping it clear of both that outcome's SI-4(13)/SI-4(5) claims and Network Centralization and Standardization's SI-4 claim. It is passive in the same read-only sense as every OT observation path in the framework, tagged Automate because the tool-driven flow analysis against the allow-listed model replaces manual inspection, and Level 2 because the mandatory enforcement obligation is met by Conduit Access Control and Allow-Listing while this monitoring strengthens the tightness of that enforcement.

##### Zone Segmentation Enforcement Validation

- **Description:** Run automated validation that traffic cannot cross zone boundaries except through the authorized conduits, testing the enforced segmentation against the documented zone-and-conduit model and flagging any boundary that does not hold as designed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it validates that the SC-7, SC-7(21), AC-4, and SC-7(5) boundaries the sibling activities establish are enforced as designed rather than establishing a control obligation of its own. It is tagged Automate because tool-driven segmentation testing exercises the zone boundaries and conduit rules automatically, replacing manual boundary probing, and it is Level 2 because the mandatory isolation and flow-enforcement obligations are met by the definition and conduit-control activities while this validation strengthens assurance that they hold.

#### Network Access Control (NAC/802.1X)

- **Description:** Network Access Control governs what is allowed to join the network in the first place, authenticating each device at the point of admission and admitting it only when it both proves its identity and meets the program's posture requirements. Deploy 802.1X port-based authentication for wired admission, define the device compliance and posture policy admission is gated on, authenticate wireless access through WPA2/3-Enterprise, quarantine devices that fail authentication or posture checking, and monitor the RF environment for the rogue access points that would offer a path around the admission layer altogether. This is the device-level admission layer of the capability, deciding which endpoints reach a segment at all, upstream of the zone, macro, and micro boundaries that then constrain where an admitted device may communicate.
- **NIST Control Mapping:** IA-3 (partial), AC-18(1) (partial), SI-4(14) (full)
- **Deployment Type:** On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** IA-3 is claimed partial for the device-admission function this outcome performs: 802.1X Port-Based Authentication Deployment provides the mechanism that uniquely identifies and authenticates a device before it establishes a network connection (the base control's core requirement), and NAC Device Compliance/Posture Policy Definition defines the compliance criteria the admission decision applies alongside that authentication, the two carrying the mechanism and policy dimensions of the same claim. The base control is cited rather than IA-3(1) because the framework does not fix the EAP method, so bidirectional cryptographic authentication is not guaranteed across every deployment; the base's identify-and-authenticate-before-connection intent describes 802.1X admission precisely without overclaiming a specific enhancement's mechanism. AC-18(1) is claimed partial for Wireless Network Authentication (WPA2/3-Enterprise), cited at the enhancement level rather than the AC-18 base because WPA2/3-Enterprise protects wireless access using both authentication and encryption, which is exactly the enhancement's mechanism rather than the base's general authorize-wireless-access intent. SI-4(14) is claimed full for Rogue Access Point Detection (Wireless IDS/RF Monitoring), the enhancement naming a wireless intrusion detection system employed to identify rogue wireless devices and detect wireless attack attempts, which is that activity outright; it is unused elsewhere in the file and is cited rather than the SI-4 base, which is already held independently at five disjoint scopes across the framework, and it is deliberately separate from the AC-18(1) claim because protecting the program's own wireless access and hunting the wireless infrastructure it never authorized are different obligations. Rogue Device Detection and Quarantine carries no independent citation: quarantining a device that fails 802.1X authentication or NAC posture checking is the enforcement consequence of the outcome's IA-3 admission decision rather than a new control, and it deliberately does not reopen the CM-8(3) two-way joint claim that Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery hold, mirroring how the Device and Infrastructure domain's Unmanaged/Rogue Device Discovery declined to join that claim as a third member and instead feeds the existing discovery process. Per its heading annotation the quarantine action complements the Device and Infrastructure domain's EDR-based discovery, which surfaces devices lacking an enrolled sensor and feeds this admission-layer enforcement, neither activity performing the other's function. Cloud is excluded from Deployment Type because 802.1X port-based admission and WPA-Enterprise wireless authentication are physical-network constructs rather than cloud access mechanisms, and Cyber-Physical System (OT/ICS) is excluded because OT network admission is owned by IT/OT Zone and Conduit Segmentation, legacy OT devices generally being unable to participate in 802.1X supplicant authentication; the union across the outcome's activities applies to the on-premises, hybrid, and air-gapped network estate.

##### 802.1X Port-Based Authentication Deployment

- **Description:** Deploy 802.1X port-based authentication across the wired network so that each device is uniquely identified and authenticated at the switch port before it is granted any network connectivity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's IA-3 (partial) mapping, performing the device identification and authentication before network connection that the base control requires; the posture criteria it gates admission against are defined by NAC Device Compliance/Posture Policy Definition. It is the standing authentication enforcement point itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### NAC Device Compliance/Posture Policy Definition

- **Description:** Define the device compliance and posture policy (the patch level, endpoint-protection state, and configuration criteria a device must satisfy) that the NAC admission decision applies alongside authentication, and document it as the admission standard the enforcement points are configured against.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the policy dimension of the outcome's IA-3 (partial) mapping, defining the compliance and posture criteria the NAC admission decision applies on top of the 802.1X authentication mechanism, the same define-and-enforce split Firewall Standardization and Routing Management and Centralized Policy Enforcement use elsewhere in this capability. The posture criteria it sets extend the admission decision beyond identity alone, and it is event-driven because the policy is revised as the compliance baseline changes rather than on a fixed cadence.

##### Wireless Network Authentication (WPA2/3-Enterprise)

- **Description:** Authenticate wireless network access through WPA2 or WPA3-Enterprise so that devices and users joining over wireless are authenticated via 802.1X/EAP and their traffic is encrypted, rather than admitted through a shared pre-shared key.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-18(1) (partial) mapping, cited at the enhancement level because WPA2/3-Enterprise protects wireless access using authentication and encryption, precisely the enhancement's mechanism, rather than the AC-18 base's general authorize-wireless-access intent. It extends the same 802.1X admission model to the wireless medium, using the enterprise mode's per-user authentication in place of a shared pre-shared key.

##### Rogue Device Detection and Quarantine (network-admission layer, complements endpoint pillar EDR-based discovery)

- **Description:** Detect devices that fail 802.1X authentication or NAC posture checking at the admission layer and automatically quarantine them into a restricted or isolated segment until they are remediated or authorized.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation: the quarantine it performs is the enforcement consequence of the outcome's IA-3 admission decision, isolating devices that fail 802.1X authentication or the NAC posture policy rather than establishing a control of its own, and it deliberately does not reopen the CM-8(3) two-way joint claim held by Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery, exactly as the Device and Infrastructure domain's Unmanaged/Rogue Device Discovery declined to as a third member. Per the heading annotation it complements that Endpoint EDR-based discovery, which surfaces devices lacking an enrolled sensor and feeds this admission-layer quarantine, the two forming the network-admission and agent-coverage views of the same unmanaged-device problem without either performing the other's function. It is tagged Automate because the NAC platform quarantines failed or non-compliant devices automatically on detection, replacing manual isolation, and it is Level 2 because the mandatory authenticate-and-deny obligation is met by 802.1X Port-Based Authentication Deployment while automated quarantine strengthens the containment of admission failures.

##### Rogue Access Point Detection (Wireless IDS/RF Monitoring)

- **Description:** Deploy wireless intrusion detection sensors and RF spectrum monitoring across the program's facilities to identify unauthorized access points attached to the wired network, ad hoc and peer-to-peer wireless networks, and evil-twin beacons impersonating the program's own SSIDs, and alert on each detection so the transmitter can be located and removed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(14) (full) mapping, the enhancement naming a wireless intrusion detection system employed to identify rogue wireless devices and detect wireless attack attempts outright; the enhancement is unused elsewhere in the file, so this is a clean claim, and it is cited rather than the SI-4 base, which is already held independently at five disjoint scopes across the framework. It does not reopen the outcome's AC-18(1) (partial) claim, held by Wireless Network Authentication (WPA2/3-Enterprise): that claim protects the program's own wireless access with authentication and encryption, where this activity looks for the wireless infrastructure the program did not authorize and cannot authenticate. Its relationship to the sibling Rogue Device Detection and Quarantine is one of medium rather than function: that activity acts at the wired admission layer on a device that presented itself to a switch port and failed, while a rogue access point is dangerous precisely because it never presents itself to that layer, opening an unauthenticated path around 802.1X entirely, and an evil twin never touches the program's network at all, harvesting credentials from clients that associate with it. It does not reopen the CM-8(3) joint claim held by Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery for the same reason its wired sibling declined it, findings being routed into that existing discovery process rather than establishing a third voice on the control. It is tagged Automate because continuous RF observation and beacon correlation is enumeration no operator performs by hand, and it is Level 2 because the mandatory admission obligations are met by the 802.1X and wireless authentication activities while this monitoring closes the path that bypasses them.

### Network Boundary Security

Network Boundary Security is the layered perimeter standing between the segments Network Management and Segmentation establishes internally and the networks a program does not control, whether that boundary faces the public internet, a connected partner enclave, or an OT/ICS environment with categorically different data-flow rules than IT. It covers cloud-native and platform-managed boundary mechanisms (private connectivity, platform service network integration, and each service's native firewall) alongside the traditional stack of network firewalls, DDoS protection, and web application firewalls, then extends into the access paths and one-way or mediated transfer mechanisms a program's most sensitive boundaries require: secure remote access, unidirectional gateways for the IT/OT boundary, cross domain solution transfer procedures, industrial protocol filtering, and the ports, protocols, and services matrix that governs what may legitimately cross any of these boundaries.

#### Private Connectivity

- **Description:** Private Connectivity keeps traffic to the program's PaaS, serverless, and other provider-managed services off the public internet by reaching each service through a private endpoint projected into the program's own address space. Deploy those private endpoints, disable each service's public network path so the endpoint becomes the only route in, and monitor the endpoints to confirm the private-only posture continues to hold. This is the cloud-native counterpart to the physical managed interfaces the dedicated network firewall and segmentation outcomes enforce for conventional traffic.
- **NIST Control Mapping:** SC-7(4) (partial)
- **Deployment Type:** Cloud, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute, Storage/Database, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SC-7(4) is claimed partial for routing provider-managed service traffic through a controlled interface instead of the public internet: Private Network Endpoint Deployment implements the managed interface that projects each external service into the program's address space, and Public Network Access Disablement enforces the traffic flow policy that makes that interface the only path by removing the public alternative. It is cited at the enhancement level because a private endpoint is precisely the managed interface for an otherwise externally-reached service that SC-7(4) names, more specific than SC-7's general boundary-protection intent. This is an independent SC-7-family claim scoped to the platform-managed, cloud-native service boundary, deliberately disjoint from Network Macro Segmentation's IT-topology-scoped SC-7 base claim and IT/OT Zone and Conduit Segmentation's OT-zone-scoped SC-7 base claim, and distinct from the SC-7(11) restriction Service Native Firewall Configurations makes for residual public access; no existing claim is reopened. Private Network Endpoint Monitoring carries no independent citation because it consumes the Centralized Network Telemetry and Analytics Platform that Network Centralization and Standardization's SI-4 claim established rather than standing up a new monitoring capability. On-Premises and Cyber-Physical System (OT/ICS) are excluded from Deployment Type because private endpoints are a cloud/PaaS construct with no pure on-premises or OT-network equivalent; Air-Gapped/Isolated is included because disconnected and sovereign cloud regions expose the same private-endpoint mechanism, and Deployment Type is the union across the outcome's activities.

##### Private Network Endpoint Deployment

- **Description:** Deploy a private endpoint for each in-scope PaaS, serverless, and provider-managed service, projecting the service into the program's private address space so it is reachable over the internal network rather than a public address.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the managed-interface dimension of the outcome's SC-7(4) (partial) mapping, projecting each external service into the program's address space as the controlled interface, while Public Network Access Disablement enforces that it is the only path. It is event-driven because endpoints are provisioned as services are onboarded rather than on a fixed cadence, and it is the standing deployment action itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### Public Network Access Disablement (private-only enforcement)

- **Description:** Disable the public network access setting on each service that has a private endpoint so that the endpoint becomes the only ingress path and the service rejects all connections arriving over its public address.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the traffic-flow-policy dimension of the outcome's SC-7(4) (partial) mapping, removing the public path so the managed interface Private Network Endpoint Deployment provides is the only route into the service. It is deliberately distinct from the residual-public-access allow-listing Service Native Firewall Configurations performs under SC-7(11): where a service can be made private-only it is disabled here, and only where public reachability must remain is it constrained to an allow-list there.

##### Private Network Endpoint Monitoring

- **Description:** Monitor the deployed private endpoints for connection health, DNS resolution correctness, and any regression that would re-expose a service to the public network, surfacing deviations for investigation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it consumes the Centralized Network Telemetry and Analytics Platform that Network Centralization and Standardization's SI-4 (partial) claim established rather than standing up a new monitoring capability; its focus is confirming that the private-only posture the other two activities set continues to hold. It is tagged Automate because tool-driven, continuous endpoint monitoring replaces manual inspection, and it is Level 2 because the mandatory private-only obligation is met by the deployment and disablement activities while this monitoring strengthens assurance that the posture is not silently regressed.

#### Platform Service Network Integration (e.g., PaaS compute/serverless services)

- **Description:** Platform Service Network Integration brings provider-managed PaaS and serverless services into the program's virtual network topology so that services which run outside the program's compute yet operate inside its trust boundary participate in the same routing, segmentation, and inspection as program-owned workloads. Inject or delegate each managed service into a designated virtual network and subnet, then configure how it communicates across that network so its traffic follows the program's approved paths rather than a default provider route. This complements Private Connectivity: private endpoints pull a service's inbound path onto the private network, while this outcome places the service's own runtime into that network.
- **NIST Control Mapping:** CA-9 (partial), SA-9(2) (partial)
- **Deployment Type:** Cloud, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute, Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** CA-9 is claimed partial for Service Virtual Network Deployments, which authorizes and documents the connection of each provider-managed service into a designated virtual network and subnet: once a managed service is injected or delegated into the program's network it is an internal connection whose interface characteristics and information flows must be authorized and recorded, which is precisely CA-9's obligation. SA-9(2) is claimed partial for Service Communication Configuration, cited at the enhancement level because configuring a managed service's network communication requires identifying the specific functions, ports, protocols, and services the externally-operated service needs, exactly the enhancement's mechanism, rather than SA-9's general provider-compliance intent, which the framework's provider-agreement traceability records separately. The two controls are disjoint: CA-9 governs admitting the service into the network, SA-9(2) governs which of its ports and protocols are then permitted. This outcome makes no SC-7-family claim: flow enforcement between these integrated services and other workloads is delivered by the already-populated Network Micro Segmentation (AC-4, SC-7(5)) once the services sit inside the network, so that claim is not reopened here. On-Premises and Cyber-Physical System (OT/ICS) are excluded from Deployment Type because virtual-network injection of managed services is a cloud/PaaS construct; Air-Gapped/Isolated is included for disconnected and sovereign cloud regions, and Deployment Type is the union across the outcome's activities.

##### Service Virtual Network Deployments

- **Description:** Inject or delegate each in-scope PaaS and serverless service into its designated virtual network and subnet, and document the resulting internal connection's interface characteristics and permitted information flows.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-9 (partial) mapping, authorizing and documenting each managed service's connection into the program's virtual network as an internal connection. It is event-driven because services are integrated as they are onboarded rather than on a fixed cadence.

##### Service Communication Configuration

- **Description:** Configure how each network-integrated service communicates, identifying and permitting only the functions, ports, protocols, and destinations the service requires and recording them alongside the service's network integration.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-9(2) (partial) mapping, identifying the functions, ports, protocols, and services each externally-operated service needs so its communication can be constrained to them. It is distinct from the workload-to-workload allow and deny enforcement Network Micro Segmentation performs, scoping only the managed service's own required communication, and it is event-driven because the configuration is revised as a service's communication dependencies change rather than on a fixed cadence.

#### Service Native Firewall Configurations

- **Description:** Service Native Firewall Configurations governs the firewall each cloud service exposes on its own resource (the storage account, database, key vault, or messaging-service firewall) as opposed to a dedicated network firewall appliance, so that a service enforces a boundary at its own edge even for traffic that never traverses the central network path. Turn on the native firewall each in-scope service offers, author the rules that decide which sources reach it, and, where a service must remain reachable over public addresses, pin that access to an explicit allow-list rather than leaving it open to the internet. This is the service-edge layer beneath the dedicated Network Firewall outcome: the network firewall governs the shared traffic path, while this outcome hardens each service's own boundary.
- **NIST Control Mapping:** SC-7 (partial), SC-7(11) (partial)
- **Deployment Type:** Cloud, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Storage/Database, Compute, Application/API, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** SC-7 is claimed partial at the base for Service Native Firewall Capability Enablement, which turns on the boundary-protection mechanism each service exposes at its own edge: this is the general boundary-protection intent the base control describes, applied to the platform-managed service boundary. It is the third independent SC-7 base claim in this domain and is deliberately disjoint in scope from the two existing claimants, Network Macro Segmentation's IT-network-topology scope and IT/OT Zone and Conduit Segmentation's OT-zone scope; because it is an independent claim scoped to a cleanly distinct boundary (the individual cloud service's native firewall rather than a network segment or OT zone), neither existing claim is reopened, following the independent-claim pattern those two outcomes use to disambiguate their shared SC-7 base. SC-7(11) is claimed partial for Service Firewall Rules and Service Public Access Allow-List Configuration, which together permit incoming traffic only from authorized sources: the rules define the authorized sources and destinations at the service edge, and the allow-list pins any residual public reachability to explicitly enumerated addresses, exactly the enhancement's restrict-incoming-to-authorized-sources mechanism and more specific than SC-7's general intent. SC-7(11) is a single, cleanly-owned claim held only by this outcome, distinct from the SC-7(4) managed-interface claim Private Connectivity makes: Private Connectivity removes public access where a service can be private-only, while this outcome constrains public access where it must remain. On-Premises and Cyber-Physical System (OT/ICS) are excluded from Deployment Type because service-native firewalls are a cloud/PaaS construct; Air-Gapped/Isolated is included for disconnected and sovereign cloud regions, and Deployment Type is the union across the outcome's activities.

##### Service Native Firewall Capability Enablement

- **Description:** Enable the native firewall capability on each in-scope cloud service so the service enforces a default-deny boundary at its own resource edge before any allow rules are added.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-7 (partial) base claim, establishing the service-edge boundary-protection mechanism that Service Firewall Rules and Service Public Access Allow-List Configuration then constrain. It is event-driven because the capability is enabled as services are onboarded rather than on a fixed cadence.

##### Service Firewall Rules

- **Description:** Author the native firewall rules for each service that define which networks, private endpoints, and trusted service identities may reach it, denying every source not explicitly permitted.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's SC-7(11) (partial) mapping, defining the authorized sources and destinations permitted through each service's native firewall from a default-deny base. It is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### Service Public Access Allow-List Configuration

- **Description:** Where a service must remain reachable over public addresses, pin that reachability to an explicit allow-list of authorized source IP ranges, remove any open-to-the-internet access, and document each retained public exception.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the residual-public-access portion of the outcome's SC-7(11) (partial) mapping, restricting any retained public reachability to explicitly enumerated authorized sources. It is the complement to Private Connectivity's Public Network Access Disablement: that activity removes public access where a service can be private-only, while this one constrains it where public reachability must remain, so the two do not overlap. It is event-driven because the allow-list is revised as authorized public sources change rather than on a fixed cadence.

#### Network Firewall

- **Description:** Network Firewall positions the program's dedicated, centrally-managed firewall on the shared cloud network path, deployed at the hub of a hub-and-spoke topology so that spoke-to-external and spoke-to-spoke traffic is forced through one inspecting boundary rather than routed directly. Build the hub-and-spoke topology and its peerings, steer all spoke traffic through the hub with custom routes, deploy the cloud-native firewall there, and author the policies, URL filtering, and TLS inspection that decide and inspect what crosses. This is the dedicated network-firewall-appliance layer the sibling Service Native Firewall Configurations defers to as the governor of the shared traffic path, distinct from each service hardening its own resource edge.
- **NIST Control Mapping:** SC-7(3) (partial), SC-7(8) (partial), SC-7(10) (partial)
- **Deployment Type:** Cloud, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SC-7(3) is claimed partial because the hub-and-spoke topology reduces the program's external and inter-spoke network connections to a single managed access point, the hub, and the firewall deployed there controls traffic at that consolidated point: Hub and Spoke Cloud Network Topology designs the consolidation, Cloud-Native Firewall Deployment places the boundary component at the access point, and Firewall Policies and Filtering Rules control the traffic crossing it. The enhancement is cited rather than the SC-7 base because limiting external connections to a managed access point is precisely SC-7(3)'s mechanism, and a fourth independent SC-7 base claim is deliberately avoided: the base is already independently held at three disjoint scopes in this domain (Network Macro Segmentation's IT topology, IT/OT Zone and Conduit Segmentation's OT zones, and Service Native Firewall Configurations' service edges), so this outcome maps to unused enhancements that match its mechanisms more precisely instead. SC-7(8) is claimed partial for HTTP/HTTPS Traffic URL Filtering, cited at the enhancement level because routing outbound web traffic through the firewall's filtering proxy at the managed interface to permit or deny by URL and site category is exactly this enhancement's mechanism. SC-7(10) is claimed partial for TLS Inspection Advanced Filtering, which decrypts outbound TLS so the firewall can inspect otherwise-opaque encrypted content for policy violations and data exfiltration, the enhancement's core purpose; SC-8 is deliberately not claimed, because this activity terminates and inspects TLS rather than protecting it in transit, and the transmission-protection obligation is carried elsewhere by the framework's cryptography controls. SC-7(3), SC-7(8), and SC-7(10) are each unused anywhere else in the file, so no existing claim is reopened. Spoke Cloud Network Peering and Custom Routing Configuration carry no independent citation: they realize the hub-and-spoke topology and force traffic through the SC-7(3) access point rather than establishing controls of their own. Firewall Policies and Filtering Rules builds on the approved firewall baseline Network Centralization and Standardization's Firewall Standardization and Routing Management defines under CM-2 and its sibling Firewall/Routing Configuration Drift Detection and Alerting verifies under CM-6(1); it does not re-claim those configuration-management controls, which govern the network-infrastructure baseline, but authors the boundary-enforcement rules that baseline permits. On-Premises and Cyber-Physical System (OT/ICS) are excluded from Deployment Type because the hub-and-spoke topology and cloud-native firewall are cloud constructs (on-premises perimeter-firewall configuration is governed by Network Centralization and Standardization's central firewall baseline, and OT boundaries by IT/OT Zone and Conduit Segmentation); Air-Gapped/Isolated is included for disconnected and sovereign cloud regions that expose the same hub-and-spoke and firewall mechanisms, and Deployment Type is the union across the outcome's activities.

##### Hub and Spoke Cloud Network Topology

- **Description:** Design a hub-and-spoke topology in which a central hub network hosts the shared firewall and security services and each workload spoke connects only through that hub, consolidating the program's external and inter-spoke connections to a single managed access point, and record the design in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the design dimension of the outcome's SC-7(3) (partial) mapping, establishing the single managed access point that Cloud-Native Firewall Deployment sits at and Firewall Policies and Filtering Rules control. It is documented in the CMP alongside the network topology records rather than deriving a separate plan, and it is event-driven because the topology is revised when the network architecture changes rather than on a fixed cadence.

##### Spoke Cloud Network Peering

- **Description:** Peer each workload spoke network to the hub so that spoke traffic transits the hub rather than reaching external or peer destinations directly, realizing the hub-and-spoke topology as concrete network peerings.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it is the topology plumbing that realizes the hub-and-spoke design Hub and Spoke Cloud Network Topology defines rather than a control obligation of its own. It is event-driven because peerings are added as spokes are onboarded rather than on a fixed cadence.

##### Custom Routing Configuration

- **Description:** Configure user-defined routes that force all spoke egress, ingress, and inter-spoke traffic through the hub firewall, leaving no path that bypasses the inspecting boundary.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it steers traffic to the SC-7(3) consolidated access point and the SC-7(8) filtering proxy rather than establishing a control of its own; without it the hub firewall could be bypassed. It is event-driven because routes are revised as spokes and destinations change rather than on a fixed cadence.

##### Cloud-Native Firewall Deployment

- **Description:** Deploy the cloud-native firewall in the hub so that a managed, scalable boundary component sits at the consolidated access point and inspects every flow the routing steers to it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-7(3) (partial) mapping, placing the boundary-protection component at the single managed access point the topology consolidates traffic to. It is the standing firewall appliance itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### Firewall Policies and Filtering Rules

- **Description:** Author the firewall's network and application rule collections that permit only the approved source, destination, port, and protocol combinations and deny all other traffic at the hub boundary.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the traffic-control dimension of the outcome's SC-7(3) (partial) mapping, expressing what may cross the consolidated access point. It builds on the approved firewall baseline Network Centralization and Standardization's Firewall Standardization and Routing Management maintains under CM-2 rather than re-claiming that configuration-management control, and it is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### HTTP/HTTPS Traffic URL Filtering

- **Description:** Route outbound HTTP and HTTPS traffic through the firewall's filtering proxy and permit or deny each request by URL and site category, blocking access to disallowed and known-malicious web destinations.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-7(8) (partial) mapping, routing egress web traffic through the firewall's filtering proxy at the managed interface so requests can be permitted or denied by URL and category. It is the standing content-filtering enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate, and it is Level 2 because the mandatory boundary-control obligation is met by Firewall Policies and Filtering Rules while URL-level egress filtering strengthens that control.

##### TLS Inspection Advanced Filtering

- **Description:** Terminate and decrypt outbound TLS at the firewall, inspect the plaintext for policy violations and data exfiltration, and re-encrypt before forwarding, so that content filtering is not blind to encrypted traffic.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-7(10) (partial) mapping, decrypting otherwise-opaque TLS so the firewall can inspect content for exfiltration and policy violations before re-encrypting and forwarding. SC-8 is not claimed here because the activity terminates and inspects TLS rather than protecting it in transit; it is the standing inspection enforcement layer rather than a pipeline scan or gate, so it is not tagged Automate, and it is Level 2 because it strengthens the mandatory boundary control that Firewall Policies and Filtering Rules provides.

#### DDoS Protection

- **Description:** DDoS Protection defends the same boundary against volumetric and application-layer denial-of-service attacks, absorbing or filtering flood traffic before it exhausts the capacity of the program's internet-facing services. Enable network-layer protection sized to absorb volumetric floods, engage application-layer protection against request-flood attacks on HTTP and HTTPS endpoints, and monitor the mitigation service so operators are alerted when an attack is detected or under way. It sits alongside Network Firewall at the perimeter, guarding availability where the firewall governs what may cross.
- **NIST Control Mapping:** SC-5 (partial), SC-5(2) (partial), SC-5(3) (partial)
- **Deployment Type:** Cloud, Hybrid
- **Affected Components:** Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SC-5 is unused anywhere else in the file, so this outcome opens a clean, independent SC-5-family claim. SC-5 is claimed partial at the base for Application Layer DDoS Protection, which protects HTTP and HTTPS endpoints against request-flood denial-of-service events, the general protect-against-or-limit-the-effects intent the base control names, without matching the capacity-and-bandwidth mechanism of a specific enhancement. SC-5(2) is claimed partial for Network Layer DDoS Protection, cited at the enhancement level because absorbing volumetric layer-3 and layer-4 floods by managing capacity, bandwidth, and redundancy is precisely this enhancement's mechanism. SC-5(3) is claimed partial for DDoS Protection Monitoring and Alerts, which employs monitoring tools to detect denial-of-service indicators and alert operators, and watches resource utilization to confirm sufficient headroom remains, exactly the enhancement's two-part detection obligation. The three activities carry the three citations one to one. This outcome is scoped to denial-of-service availability protection and is distinct from the sibling Web Application Firewall outcome, which filters application-layer exploit traffic rather than flood-based DoS; the DDoS alert status the monitoring activity produces is a fed input to Network Centralization and Standardization's Network Security Posture Dashboard, which already reserves that status as an input from this outcome. On-Premises and Cyber-Physical System (OT/ICS) are excluded from Deployment Type because the managed DDoS-mitigation services are cloud-edge constructs, and Air-Gapped/Isolated is excluded because a disconnected network presents no internet- or external-network-facing surface for a volumetric denial-of-service attack to reach; Deployment Type is the union across the outcome's activities, all of which defend an externally-reachable boundary.

##### Network Layer DDoS Protection

- **Description:** Enable network-layer (layer 3 and 4) DDoS protection on the program's public-facing address space and load balancers, sized with the capacity, bandwidth headroom, and redundancy to absorb volumetric floods without exhausting the protected services.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-5(2) (partial) mapping, managing capacity, bandwidth, and redundancy to absorb volumetric layer-3 and layer-4 floods. It is tagged Automate because the managed protection continuously detects volumetric attacks and triggers mitigation automatically, replacing manual traffic scrubbing and response rather than being a one-time configuration.

##### Application Layer DDoS Protection

- **Description:** Engage application-layer DDoS protection on the program's HTTP and HTTPS endpoints to detect and rate-limit request-flood attacks that mimic legitimate traffic and would exhaust application resources below the volumetric threshold.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-5 (partial) base mapping, protecting application endpoints against request-flood denial-of-service events that the network-layer capacity mechanism does not address. It is tagged Automate because the protection automatically detects and rate-limits anomalous request patterns, replacing manual intervention, and it is Level 2 because the mandatory volumetric-protection obligation is met by Network Layer DDoS Protection while application-layer protection strengthens that defense against lower-rate, resource-exhausting attacks.

##### DDoS Protection Monitoring and Alerts

- **Description:** Monitor the DDoS mitigation service for attack detections and protected-resource utilization, and alert operators when an attack begins so the response and availability impact can be tracked through to mitigation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-5(3) (partial) mapping, employing monitoring tools to detect denial-of-service indicators and alert operators while watching protected-resource utilization to confirm sufficient headroom remains. It is tagged Automate because tool-driven detection and alerting replaces manual observation, its alerts feed Network Centralization and Standardization's Network Security Posture Dashboard, and it is Level 2 because the mandatory protection obligation is met by the mitigation activities while this monitoring strengthens assurance and response.

#### Web Application Firewall

- **Description:** Web Application Firewall inspects the HTTP and HTTPS requests reaching the program's web-facing applications and rejects those carrying exploit payloads: SQL injection, cross-site scripting, and the rest of the OWASP Top 10 attack classes that operate at the application layer rather than the network or transport layer. Deploy the WAF service in front of each internet- and enclave-facing application endpoint, configure the managed and custom rule sets that decide which requests are malicious, set each policy to actively block rather than merely log, and attach the policy to the front-facing endpoints it protects. This is the application-layer inspection tier of the boundary, distinct from the sibling Network Firewall's network- and transport-layer filtering and DDoS Protection's availability defense.
- **NIST Control Mapping:** SI-10 (partial)
- **Deployment Type:** Cloud, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** SI-10 is claimed partial because a web application firewall checks the validity of the HTTP and HTTPS request inputs (headers, query strings, cookies, and body) reaching each protected application and rejects those matching known-malicious or malformed patterns, exactly SI-10's check-the-validity-of-information-inputs mechanism applied at the network edge rather than inside application code. SI-10 is unused anywhere else in the file, so this outcome opens a clean, independent claim; the base is cited rather than an enhancement because none of SI-10's enhancements (manual override, review and resolution of errors, predictable behavior, timing interactions) describe edge WAF filtering more precisely than the base's general input-validation intent. The outcome deliberately does not reopen the SC-7 base, which is already independently held at three disjoint scopes in this domain (Network Macro Segmentation's IT topology, IT/OT Zone and Conduit Segmentation's OT zones, and Service Native Firewall Configurations' service edges) and whose matching enhancements are taken (SC-7(5) by Network Micro Segmentation and, as its second independent claimant, IT/OT Zone and Conduit Segmentation; SC-7(8) by Network Firewall), nor does it reopen the host-level SI-3 malicious-code claim the Device and Infrastructure domain holds, since WAF payload filtering is an application-layer boundary function distinct from host anti-malware. It is the application-layer complement to the sibling Network Firewall (network- and transport-layer SC-7 enhancements) and DDoS Protection (SC-5-family availability), each defending the same perimeter at a different layer. WAF Service Selection and WAF Policy and Service Endpoint Associations carry no independent citation because they deploy and attach the mechanism that WAF Policy Configurations and Custom Rules and WAF Policy Mode then enforce. On-Premises and Cyber-Physical System (OT/ICS) are excluded from Deployment Type because the WAF services in scope are cloud-edge constructs fronting web applications; Air-Gapped/Isolated is included because disconnected and sovereign cloud regions expose the same WAF services in front of their internal and enclave-facing web applications, and Deployment Type is the union across the outcome's activities.

##### WAF Service Selection

- **Description:** Select and deploy the web application firewall service appropriate to each web-facing application's fronting resource (application gateway, load balancer, or content-delivery edge), so a policy-enforcement point exists in the request path ahead of the application.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it stands up the WAF enforcement point that WAF Policy Configurations and Custom Rules then populates with rules. It is event-driven because a WAF is deployed as each web-facing application is onboarded rather than on a fixed cadence.

##### WAF Policy Configurations and Custom Rules

- **Description:** Configure the managed rule sets (the provider's OWASP core rule set and known-exploit signatures) and author any application-specific custom rules so the WAF inspects each HTTP and HTTPS request and blocks SQL injection, cross-site scripting, and other application-layer exploit payloads.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping, defining the input-validity checks that reject malicious HTTP payloads at the edge. It is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, following the sibling Network Firewall's Firewall Policies and Filtering Rules, so it is not tagged Automate.

##### WAF Policy Mode

- **Description:** Set each WAF policy to prevention (active blocking) mode once its rules have been tuned, using detection-only mode solely as a temporary tuning stage so that in steady state malicious requests are rejected rather than merely logged.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SI-10 (partial) mapping, determining whether an input that fails validation is blocked or only recorded: prevention mode is what makes the rule set an active reject rather than a passive log. It is event-driven because a policy's mode is changed as rules move from tuning into enforcement rather than on a fixed cadence.

##### WAF Policy and Service Endpoint Associations

- **Description:** Associate each configured WAF policy with the specific front-facing service endpoints (application gateway listeners, front-door routes, or load-balancer frontends) it protects, so every web-facing entry point is bound to an enforcing policy and none is left uncovered.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it binds the SI-10 policy that WAF Policy Configurations and Custom Rules authors to the endpoints in the request path rather than establishing a control of its own; without it a configured policy would inspect no traffic. It is event-driven because associations are added as web-facing endpoints are onboarded rather than on a fixed cadence.

#### Secure Remote Access

- **Description:** Secure Remote Access establishes the mediated, monitored paths by which legitimate human operators (administrators, remote workers, and third-party support personnel) reach the internal environment from outside it, without exposing internal systems directly to the operator's own endpoint or to the public network. Provide a private access broker rather than public RDP or SSH, manage the keys and certificates that authenticate those sessions, interpose an isolated virtual desktop or a clientless browser session so the user endpoint never joins the internal network directly, and monitor and alert on the resulting sessions. This is the human-access concern of the boundary, distinct from the machine-traffic filtering the firewall, WAF, and DDoS outcomes perform.
- **NIST Control Mapping:** AC-17 (partial), AC-17(1) (partial), AC-17(2) (partial), AC-17(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Identity platform, Network Infrastructure, Endpoint, Compute
- **Security Impact:** High
- **Supplemental Guidance:** This outcome is the Network and Environment domain's owner of the general remote-access control fabric. AC-17 is claimed partial at the base for Virtual Desktop Isolation and Browser Based Access, each of which is a distinct authorized type of remote access whose usage restrictions and configuration requirements must be established, documented, and authorized before connections are allowed, exactly AC-17 base's per-type obligation. AC-17(3) is claimed partial for Private Remote Access, cited at the enhancement level because routing all remote access through a private broker instead of publicly exposed RDP or SSH is precisely the managed-access-control-point mechanism, more specific than the base's general intent. AC-17(2) is claimed partial for Remote Access Key Management, which manages the keys and certificates that establish the encrypted remote-access sessions, while the key lifecycle itself (generation, rotation, revocation) is governed by the Key Management Plan (KMP) rather than restated here. AC-17(1) is claimed partial for Virtual Desktop Monitoring and Alerting, employing automated mechanisms to monitor and control remote-access sessions: this is the general remote-access-session monitoring fabric, an independent partial claim disjoint in scope from the Identity domain's Access Process for Third-Party Support, whose Vendor Support Access Monitoring and Audit Logging activity cites AC-17(1) partial only for the narrower, case-bound population of vendor support sessions; the two claims cover disjoint session populations under the same enhancement and neither reopens the other. OT/Legacy Scheduled Maintenance-Window Access (Privileged Access Management) draws on AC-17 as background for its own session-recording activity but does not itself cite AC-17 in its NIST Control Mapping, so it is not a co-claimant here. AC-17(4) is deliberately not claimed here because privileged remote actions are governed by the Identity domain's Privileged Access Management rather than this network-path outcome. Air-Gapped/Isolated is excluded from Deployment Type because an isolated enclave has no routine external connectivity for a remote session to traverse, and Cyber-Physical System (OT/ICS) is excluded because remote maintenance of OT and legacy equipment rides the escorted, window-bound path of the Identity domain's OT/Legacy Scheduled Maintenance-Window Access; On-Premises is included because virtual-desktop and private-broker access apply to on-premises target systems, and Deployment Type is the union across the outcome's activities.

##### Private Remote Access

- **Description:** Stand up a private remote-access broker (a bastion or private-link-fronted jump service) as the single managed access control point for administrative and remote-worker access, and remove any publicly exposed RDP or SSH so no internal system is reachable directly from the internet.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-17(3) (partial) mapping, funneling remote access through a managed access control point instead of publicly exposed listeners. It is the standing broker itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### Remote Access Key Management

- **Description:** Manage the SSH keys, client certificates, and other credentials that authenticate remote-access sessions, enrolling them into the program's secret store and binding their generation, rotation, and revocation to the Key Management Plan (KMP).
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-17(2) (partial) mapping, ensuring the keys and certificates that protect remote-session confidentiality and integrity are managed rather than static or shared. The governing lifecycle policy (algorithms, rotation intervals, revocation triggers) is documented in the KMP rather than duplicated here, and it is event-driven because keys and certificates are enrolled and revoked as operators and access paths change rather than on a fixed cadence.

##### Virtual Desktop Isolation

- **Description:** Provision a virtual desktop infrastructure (VDI) tier that remote operators connect into, so the internal network is reached only from the managed virtual desktop and never directly from the operator's own, potentially untrusted, endpoint, and document its usage restrictions and connection requirements as an authorized remote-access type.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AC-17 (partial) base mapping, establishing the isolated virtual desktop as a documented, authorized type of remote access whose configuration keeps the user endpoint off the internal network. It is event-driven because the VDI tier and its access requirements are revised as the remote-workforce footprint changes rather than on a fixed cadence.

##### Browser Based Access

- **Description:** Offer a clientless, browser-based access option for lower-assurance or unmanaged-endpoint scenarios where a full VDI or installed client is not warranted, and document its permitted scope and connection requirements as a separate authorized remote-access type.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries part of the outcome's AC-17 (partial) base mapping as a second documented, authorized remote-access type, distinct from Virtual Desktop Isolation in that access is mediated entirely through the browser with no installed client. It is Level 2 because the mandatory isolated-access obligation is met by Virtual Desktop Isolation while clientless browser access strengthens coverage for scenarios a full virtual desktop does not fit, and it is event-driven for the same onboarding-driven reason.

##### Virtual Desktop Monitoring and Alerting

- **Description:** Monitor the remote-access and virtual-desktop sessions for connection activity, anomalous behavior, and policy violations, and alert operators so active remote sessions are observable while under way and reviewable afterward.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-17(1) (partial) mapping, employing automated mechanisms to monitor and control remote-access sessions, and it is the general remote-session monitoring fabric that the Identity domain's per-case vendor-session monitoring defers to. It is tagged Automate because tool-driven session monitoring and alerting replaces manual observation, and it is Level 2 because the mandatory access-mediation obligations are met by the private-broker and isolation activities while this monitoring strengthens assurance over the sessions.

#### Unidirectional Gateways (IT/OT boundary)

- **Description:** Unidirectional Gateways enforce strictly one-way data movement across the IT/OT boundary using hardware data diodes whose physics permit transmission in a single direction and make return traffic impossible, a stronger guarantee than a firewall rule that could be misconfigured or bypassed. Identify where each diode must sit on the boundary, deploy the diode hardware, define the specific data and protocols permitted to cross in the sanctioned direction, and monitor the gateway's own health and integrity. This is the OT-boundary transfer mechanism used where telemetry must leave a control environment but nothing may flow back into it, complementing the zone-and-conduit boundaries IT/OT Zone and Conduit Segmentation draws inside the OT estate.
- **NIST Control Mapping:** AC-4(21) (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** AC-4(21) is claimed partial because a hardware data diode accomplishes a required separation of information flows by physical means, permitting transmission in one direction and making the reverse flow electrically impossible, exactly the enhancement's separate-information-flows mechanism: Data Diode/Gateway Hardware Deployment provides the physical separation itself, and Allowed Data Flow/Protocol Definition specifies the required separations by information type that the diode enforces, the two carrying the mechanism and definition dimensions of the single claim. The enhancement is cited rather than the AC-4 base because physical one-way separation is precisely AC-4(21)'s mechanism, more specific than the base's general flow-enforcement intent; this is a clean, previously-unused AC-4(21) claim that deliberately does not reopen the AC-4 base already held independently by Network Micro Segmentation (IT workload flows) and IT/OT Zone and Conduit Segmentation (OT conduit flows), keeping the diode's physical-separation guarantee distinct from those rule-based flow controls. Gateway Placement and Boundary Identification carries no independent citation because it is the boundary-design foundation the hardware deployment then physically enforces rather than a control of its own, and Gateway Health and Integrity Monitoring carries none because its observation is passive and consistent with the framework's other OT observation paths, confirming the diode continues to operate as designed rather than standing up a new monitoring control. Cyber-Physical System (OT/ICS), On-Premises, and Air-Gapped/Isolated are the Deployment Type because data diodes are physical OT-boundary hardware; Cloud and Hybrid are excluded because there is no cloud-hosted equivalent of a one-way hardware diode, matching IT/OT Zone and Conduit Segmentation's OT-scoped footprint, and Deployment Type is the union across the outcome's activities.

##### Gateway Placement and Boundary Identification

- **Description:** Identify each point on the IT/OT boundary where telemetry must leave a control environment while no return path may exist, specify the placement of a unidirectional gateway at each such point, and document the boundary and its required data direction in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation because it is the boundary-design foundation that Data Diode/Gateway Hardware Deployment then physically enforces, and it is documented in the CMP alongside the OT zone-and-conduit records rather than deriving a separate plan. It is event-driven because boundary placements are revised as the OT architecture changes rather than on a fixed cadence.

##### Data Diode/Gateway Hardware Deployment

- **Description:** Deploy the data diode or unidirectional gateway hardware at each identified boundary point so that data is transmitted in the single sanctioned direction and return traffic is physically impossible rather than merely rule-restricted.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the physical-separation dimension of the outcome's AC-4(21) (partial) mapping, providing the hardware that separates information flows by physical means so the reverse direction is electrically impossible. It is the standing diode hardware itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate, and it is event-driven because diodes are installed as boundary points are identified rather than on a fixed cadence.

##### Allowed Data Flow/Protocol Definition (one-way permitted traffic)

- **Description:** Define the specific data types, files, and protocols permitted to traverse the gateway in the sanctioned direction, deny everything else, and record the permitted one-way flows as the required information-type separations the diode enforces.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the definition dimension of the outcome's AC-4(21) (partial) mapping, specifying the required separations by information type that the deployed diode physically enforces. It is event-driven because the permitted one-way flows are revised as the telemetry a control environment must export changes rather than on a fixed cadence.

##### Gateway Health and Integrity Monitoring

- **Description:** Monitor each unidirectional gateway's operational health and hardware integrity from the receiving side, and alert operators if a diode fails, degrades, or shows any indication that its one-way guarantee is compromised.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation because its observation is passive and confirms that the AC-4(21) physical-separation guarantee the other activities establish continues to hold rather than standing up a new control, consistent with the framework's other OT observation paths. It is tagged Automate because tool-driven, continuous health and integrity monitoring replaces manual inspection, and it is Level 2 because the mandatory one-way-enforcement obligation is met by the deployment and flow-definition activities while this monitoring strengthens assurance that the diode has not silently failed.

#### Cross Domain Solution (CDS) Transfer Procedures

- **Description:** Cross Domain Solution (CDS) Transfer Procedures mediate the movement of data between security domains of differing classification or sensitivity level through accredited cross domain products and a human-governed workflow, so that no data crosses a domain boundary without authorization, inspection, and an audit record. Route each transfer through a request-and-approval gate, inspect and filter the content against the domain's transfer policy before it is released, log the filtering actions and their results for review, and reaccredit the CDS itself on a recurring cycle. This is the multi-level, differing-classification counterpart to the single-direction Unidirectional Gateways mechanism: where a diode enforces direction by physics at the IT/OT boundary, a CDS enforces domain-crossing policy on data whose sensitivity, not just its direction, is the boundary.
- **NIST Control Mapping:** SC-46 (partial), AC-4(8) (partial), AC-4(26) (partial)
- **Deployment Type:** On-Premises, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SC-46 is claimed partial for CDS Transfer Request and Approval Workflow, which operates the accredited cross domain product as the policy enforcement mechanism between the connecting security domains, gating every transfer on an authorization decision before data crosses the boundary, exactly SC-46's implement-a-policy-enforcement-mechanism-between-security-domains intent. SC-46 has no enhancements in SP 800-53 Rev 5, so the base is cited, and it is unused anywhere else in the file, opening a clean independent claim. AC-4(8) is claimed partial for Content Inspection/Filtering Prior to Transfer, cited at the enhancement level because inspecting and filtering transfer content against defined policy filters, and blocking or quarantining it on a filter failure, is precisely this enhancement's mechanism rather than the general flow-enforcement intent of the AC-4 base. AC-4(26) is claimed partial for Transfer Audit Logging and Review, which records and audits the content-filtering actions and their results for information transferred between security domains, exactly the enhancement's obligation. These two AC-4-family enhancement claims, together with the SC-46 base above, are each previously unused and deliberately do not reopen the AC-4 base already held independently by Network Micro Segmentation (IT workload flows) and IT/OT Zone and Conduit Segmentation (OT conduit flows), nor the sibling Unidirectional Gateways' AC-4(21) physical-separation claim: a CDS enforces policy on data of differing sensitivity, distinct from the diode's direction-by-physics guarantee. CDS Accreditation and Periodic Reassessment carries no independent citation because accreditation and reaccreditation are the authorization and assessment of the SC-46 mechanism the other activities operate, and the framework records ATO and authorization evidence in the separately-maintained JSIG traceability artifact rather than as a design-intent control mapping here. On-Premises and Air-Gapped/Isolated are the Deployment Type because accredited cross domain solutions bridge classified and multi-level enclaves that run on the on-premises and disconnected estate; Cloud and Hybrid are excluded because the in-scope CDS products are on-premises and isolated-enclave constructs, Cyber-Physical System (OT/ICS) is excluded because the IT/OT boundary is served by Unidirectional Gateways rather than a differing-classification CDS, and Deployment Type is the union across the outcome's activities.

##### CDS Transfer Request and Approval Workflow

- **Description:** Route every cross-domain transfer through a request-and-approval workflow in which a human authority validates the requester, the data, and the destination domain against the transfer policy and authorizes the transfer before the CDS releases it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-46 (partial) mapping, operating the accredited CDS as the cross-domain policy enforcement mechanism whose authorization gate every transfer must pass before crossing the boundary. It is not tagged Automate because the cross-domain release decision fundamentally requires human review and approval of the data leaving or entering a classified domain, consistent with how the framework treats other human-led work, and it is Process rather than Technical because it is the human governance workflow wrapping the technical CDS product.

##### Content Inspection/Filtering Prior to Transfer

- **Description:** Inspect and filter each transfer's content against the domain's transfer policy (format checks, dirty-word and pattern filters, and structure validation) before release, and block, strip, or quarantine any content that fails a filter.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-4(8) (partial) mapping, enforcing flow control through defined security policy filters and blocking or quarantining content that fails a filter before it crosses the domain boundary. It is not tagged Automate because the filters supplement rather than replace the human content review the cross-domain release requires: automated filtering narrows what a reviewer must examine but does not stand in for the human inspection of data moving between classified domains.

##### Transfer Audit Logging and Review

- **Description:** Record every transfer's filtering actions, results, and disposition in a tamper-evident audit log, and review those logs on a defined cadence to detect policy violations, filter failures, and attempted unauthorized transfers.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-4(26) (partial) mapping, recording and auditing the content-filtering actions and their results for information transferred between security domains. The automated capture of filtering actions produces the audit record while the periodic human review of that record detects violations and filter failures; it is not tagged Automate because the review that gives the record its value is human, and the logging itself is inherent record generation rather than a gate replacing manual review.

##### CDS Accreditation and Periodic Reassessment

- **Description:** Accredit the cross domain solution product against the governing cross-domain and connection-approval requirements before it enters operation, and reassess and reaccredit it on the mandated recurring cycle to confirm the CDS remains authorized and effective.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Long-term (6+ months)
- **Supplemental Guidance:** This activity carries no independent control citation because accreditation and reaccreditation are the authorization and assessment of the SC-46 mechanism the sibling activities operate, and the framework records authorization and ATO evidence in the separately-maintained JSIG traceability artifact rather than as a design-intent control mapping here. It is Process rather than Technical because it is the recurring assessment and authorization workflow governing the CDS, and Periodic (Annual) reflects the recurring reassessment cadence within the CDS's authorization period.

#### Industrial Protocol Filtering (DPI)

- **Description:** Industrial Protocol Filtering (DPI) reaches past the addresses and ports of an OT flow into the industrial protocol payload itself, so that traffic a conduit already permits is judged on the specific command it carries rather than on where it came from. Deploy inspection that parses the protocols the environment actually runs (Modbus, DNP3, EtherNet/IP, and OPC-UA among them), allow-list the function codes each source is sanctioned to issue, block and alert on every command outside that list, and tune the rules so operators are not buried in false positives. This is the command-layer control operating inside the conduits IT/OT Zone and Conduit Segmentation authorizes, a different guarantee than the one-way physics of Unidirectional Gateways.
- **NIST Control Mapping:** SC-7(17) (partial), SI-4(4) (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** SC-7(17) is claimed partial because the enhancement's discussion names deep packet inspection firewalls as the component class that verifies adherence to protocol formats and specifications at the application layer, catching what devices operating at the network and transport layers cannot see, which is exactly what protocol-aware inspection of industrial traffic does: Protocol-Aware DPI Deployment provides the parsing engine, Allowed Function Code/Command Allow-Listing expresses the sanctioned specification each conversation must adhere to, and Unauthorized Command Blocking and Alerting enforces it. The enhancement is cited rather than the SC-7 base, which is already held independently at three disjoint scopes in this domain (Network Macro Segmentation's IT topology, IT/OT Zone and Conduit Segmentation's OT zones, and Service Native Firewall Configurations' service edges) and is deliberately not reopened, following the same discipline the sibling Network Firewall applies; SC-7(17) is unused elsewhere in the file. SI-4(4) is claimed partial for the detection dimension: the function-code allow-list is the criteria for unauthorized activity that the enhancement's first part obliges an organization to determine, DPI Rule Tuning and False-Positive Management refines those criteria as legitimate process behavior is learned, and Unauthorized Command Blocking and Alerting monitors traffic against them and alerts when a command falls outside. This claim does not reopen the SI-4 base or the SI-4(2), SI-4(7), and SI-4(24) enhancements held elsewhere in the framework, none of which address inbound and outbound communications traffic criteria. The outcome deliberately claims nothing in the AC-4 family: the AC-4 base is held independently by Network Micro Segmentation and IT/OT Zone and Conduit Segmentation for the flow decisions that admit traffic to a conduit in the first place, and AC-4(8), AC-4(21), and AC-4(26) are held by the sibling Cross Domain Solution (CDS) Transfer Procedures and Unidirectional Gateways outcomes, whereas this outcome judges the command carried inside a flow those controls have already permitted. It is also distinct from OT/Legacy Passive Protocol-Aware Discovery (Asset Management), which parses the same industrial protocols to fingerprint devices into the inventory without ever acting on the traffic, where this outcome sits inline and blocks. Cyber-Physical System (OT/ICS), On-Premises, and Air-Gapped/Isolated are the Deployment Type because industrial protocol traffic exists only on the OT and legacy estate, matching the footprint of IT/OT Zone and Conduit Segmentation and Unidirectional Gateways; Cloud and Hybrid are excluded, and Deployment Type is the union across the outcome's activities.

##### Protocol-Aware DPI Deployment

- **Description:** Deploy inline deep packet inspection at each IT/OT conduit and boundary point carrying industrial traffic, loaded with parsers for the specific protocols in use so that every flow can be decoded and evaluated at the application layer rather than by address and port alone.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SC-7(17) (partial) mapping, standing up the application-layer inspection component the enhancement's discussion describes, which the allow-listing and blocking activities then give content to. Because inline inspection sits in the path of a live physical process, the fail-open or fail-closed disposition of each inspection point is decided with the process owner and recorded in the CMP alongside the zone-and-conduit records. It is the standing inspection component itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate, and it is event-driven because inspection points are added as conduits and protocols come into scope rather than on a fixed cadence.

##### Allowed Function Code/Command Allow-Listing

- **Description:** Enumerate, per protocol and per source, the function codes and commands each communicating party is sanctioned to issue (supervisory polling reads without the write, program-download, and device-mode codes, for example), permit only those, and record the resulting allow-list in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the specification dimension of the outcome's SC-7(17) (partial) mapping, defining the protocol specification the inspection engine holds each conversation to, and it supplies the criteria half of the SI-4(4) (partial) mapping that the blocking and alerting activity then monitors against. The sanctioned command set is derived with the control and process engineers who know which commands are operationally required, and it is documented in the CMP rather than deriving a separate plan, following the sibling OT boundary outcomes. It is event-driven because the allow-list is revised as control logic, devices, and operational procedures change rather than on a fixed cadence.

##### Unauthorized Command Blocking and Alerting

- **Description:** Configure the inspection to drop any industrial protocol command falling outside the allow-list and to alert both the security operations team and the control-room operators, so an unsanctioned write, program download, or device-mode change is stopped at the conduit and surfaced while it is happening.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-7(17) (partial) mapping and the monitoring-and-alert dimension of its SI-4(4) (partial) mapping, rejecting commands that violate the sanctioned specification and reporting the attempt. It is tagged Automate because the block-and-alert decision is made by the inspection engine at line rate against the allow-list, replacing any prospect of human review of individual protocol commands. Alerts are routed to control-room operators as well as security operations because an attempted unsanctioned command carries a physical-process consequence that a security analyst alone cannot assess.

##### DPI Rule Tuning and False-Positive Management

- **Description:** Review the blocks and alerts the inspection produces against observed legitimate process behavior, refine the rules to eliminate false positives without widening the sanctioned command scope, and record each tuning decision in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the criteria-refinement dimension of the outcome's SI-4(4) (partial) mapping, keeping the definition of unauthorized activity accurate as the process baseline is learned. A false positive in an OT environment can halt a physical process, so new and revised rules are observed in detection-only mode before they are set to block, and persistent noise is treated as a defect to be fixed rather than tolerated, since operators who learn to work around the inspection defeat it. It is not tagged Automate because the tuning judgment belongs to engineers who understand the process, and it is Level 2 because the mandatory allow-listing and blocking obligations are met by the sibling activities while tuning sustains their effectiveness.

#### Ports, Protocols, and Services Matrix (PPSM)

- **Description:** Ports, Protocols, and Services Matrix (PPSM) is the register of record for every port, protocol, and service permitted to cross a program boundary, holding each entry to its DoD Category Assurance List (CAL) assurance category and to a documented, approved justification. Register each boundary-crossing PPS and align it to its CAL category, publish the approved baseline, validate automatically that the firewalls, gateways, and service-edge policies actually deployed agree with that baseline, and recertify the matrix on a recurring cycle. This is the governing layer above the enforcement mechanisms the rest of the capability builds: those mechanisms decide traffic case by case, while the matrix decides what was ever permitted to be reachable at all.
- **NIST Control Mapping:** CM-7(3) (partial), SI-4(22) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Application/API, Compute, OT/ICS Device
- **Security Impact:** High
- **Supplemental Guidance:** CM-7(3) is claimed partial because the enhancement requires compliance with defined registration requirements for functions, ports, protocols, and services, and its discussion describes registration as the process by which an organization manages, tracks, and provides oversight of them: the DoD PPSM process, with its CAL categories and per-boundary registration, is that registration requirement made concrete, so PPSM Registration and CAL Alignment, PPS Baseline Documentation and Approval, and PPSM Periodic Review and Recertification carry the registration, approval, and oversight dimensions of the single claim. The enhancement is cited rather than the CM-7 base, which is held at four disjoint scopes across the Device and Infrastructure domain (Secure Compute Baselines, Secure Platform Services and Application Baselines, Policy Service Restrictions, and Endpoint Protection) for which services may run on a live asset, whereas this outcome governs what may cross a boundary rather than what may run on a host. It is likewise cited rather than CM-7(1), which is independently held by Endpoint Policy Orchestration's Unapproved Service Usage Monitoring and Alerting for the periodic review of services running on live assets and, at a second, disjoint boundary-scoped claim, by the sibling Network Management and Segmentation capability's Insecure Services and Protocols for the wire-side discovery of nonsecure protocols; the recertification activity here is the oversight dimension of the registration process, not a third CM-7(1) claim, so neither of those is reopened. SI-4(22) is claimed partial for Boundary Enforcement Validation Against PPSM, which detects services reachable at a boundary that the registration and approval process never authorized and alerts on them, exactly the enhancement's detect-and-alert mechanism; SI-4(22) is unused elsewhere in the file, and it is disjoint from the SI-4(4) traffic-criteria claim the sibling Industrial Protocol Filtering (DPI) outcome makes. This outcome records the ports, protocols, and services that the capability's enforcement outcomes implement (Network Firewall's rule collections, Service Native Firewall Configurations' service rules, Unidirectional Gateways' permitted one-way flows, and Industrial Protocol Filtering's sanctioned commands) without re-claiming their boundary-protection controls; it likewise does not reopen CM-2, held by Network Centralization and Standardization for the network-infrastructure baseline, or SA-9(2), held by Platform Service Network Integration for a provider-managed service's own required ports and protocols. Deployment Type spans the full estate because every boundary a program operates has ports, protocols, and services crossing it; Cyber-Physical System (OT/ICS) is included because the industrial protocols permitted across the IT/OT conduits are registered entries like any others, though the registration covers the boundary-crossing protocol rather than the services running on an individual OT device, and Deployment Type is the union across the outcome's activities.

##### PPSM Registration and CAL (category assurance list) Alignment

- **Description:** Register every port, protocol, and service that crosses a program boundary, record each entry's CAL assurance category together with the mitigation or configuration that category requires, and remediate or retire any entry the CAL restricts or prohibits in the program's usage context.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the registration dimension of the outcome's CM-7(3) (partial) mapping, establishing the tracked, per-boundary record of each port, protocol, and service and the assurance category governing it. It is Process rather than Technical because registration is a governance workflow performed against the enterprise PPSM authority, and it is event-driven because entries are registered and amended as boundary crossings are introduced, changed, or retired rather than on a fixed cadence.

##### PPS Baseline Documentation and Approval

- **Description:** Publish the approved PPS baseline listing each registered port, protocol, and service with its boundary, its mission justification, and its approving authority, route it through the program's approval chain, and maintain it in the CMP as the authoritative statement of what may cross.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the approved-baseline dimension of the outcome's CM-7(3) (partial) mapping, turning the registered entries into a single authorized document that the validation and recertification activities measure against. It is documented in the CMP rather than deriving a separate plan, and it does not restate the CM-2 network-infrastructure baseline Network Centralization and Standardization maintains: that baseline governs how devices are configured, while this one governs which ports, protocols, and services those devices may expose across a boundary. It is event-driven because the baseline is reissued as registrations change rather than on a fixed cadence.

##### Boundary Enforcement Validation Against PPSM

- **Description:** Compare the rules actually deployed on the program's firewalls, gateways, and service-edge policies against the approved PPS baseline on a continuous automated cycle, and alert on any port, protocol, or service found reachable at a boundary that the matrix does not authorize.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(22) (partial) mapping, detecting services present at a boundary that the registration and approval process never authorized and alerting on them. It is tagged Automate because tool-driven comparison of live enforcement against the approved baseline replaces rule-by-rule manual review across every boundary device. It is complementary to Network Centralization and Standardization's Firewall/Routing Configuration Drift Detection and Alerting rather than a duplicate of it: that activity compares device configurations against the approved firewall baseline under CM-6(1), while this one compares what is actually reachable against the registered PPS entries, so an unregistered but correctly-configured service is still caught.

##### PPSM Periodic Review and Recertification

- **Description:** Revalidate every PPSM entry on the mandated cycle with its owning system or mission stakeholder, confirming the port, protocol, or service remains required, still satisfies its CAL category's mitigation, and still carries current approval, and remove the entries no longer justified.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the oversight dimension of the outcome's CM-7(3) (partial) mapping, keeping the registration current rather than letting the matrix accumulate entries that no longer reflect the mission. It is not a third CM-7(1) claim: the periodic review of services running on live assets is owned by Endpoint Policy Orchestration's Unapproved Service Usage Monitoring and Alerting, and the wire-side discovery of nonsecure protocols by Network Management and Segmentation's Insecure Services and Protocols, while this review covers the boundary-crossing register instead. It is not tagged Automate because recertification turns on a stakeholder confirming the entry is still mission-required, a judgment the automated validation activity cannot supply, and Periodic (Annual) reflects the baseline recertification cadence, which the AO may shorten for higher-risk boundaries.

### Network Visibility

Network Visibility supplies the telemetry and detection layer that watches what the rest of the Network and Environment domain permits, rather than deciding what crosses a boundary in the first place. It spans intrusion detection and prevention tuned to the traffic Network Boundary Security's firewalls already inspect, resolution-layer visibility and protection across the trusted, private, and threat-protected DNS tiers, the outside-in view of the program's own internet-facing exposure that no internal sensor can produce, and passive, non-interfering anomaly detection for the OT and legacy segments a network tap can observe but never touch. Where Network Management and Segmentation governs the topology and Network Boundary Security governs the perimeter, this capability is the sensing layer that feeds the Operate pillar's detection and response work with what is actually happening on the wire.

#### IDPS

- **Description:** IDPS is the advanced threat protection tier of the cloud-native firewall the boundary capability already placed at the hub, so traffic is matched against intrusion signatures rather than judged only by address, port, URL, and category. Activate that licensed tier on the firewalls already deployed, select the signature rule sets the program's exposure actually warrants, decide for each rule set whether a match is alerted or dropped, and tune the signatures against observed traffic so operators can trust what the engine reports. This is a capability tier riding the firewall platform Network Firewall stood up rather than a separate appliance inserted into the path.
- **NIST Control Mapping:** SI-4(1) (partial), SI-4(7) (partial)
- **Deployment Type:** Cloud, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SI-4(1) is claimed partial because the enhancement obliges an organization to connect and configure individual intrusion detection tools into a system-wide intrusion detection system: Cloud-Native Firewall Advanced Threat Protection (IDPS-Tier) Deployment activates the detection engine on each hub firewall and connects its findings into the Centralized Network Telemetry and Analytics Platform so the program holds one correlated detection view rather than per-firewall islands, IDPS Signature Rules Selection configures the detection content that engine holds traffic to, and Signature Fine-Tuning keeps that configuration accurate. The enhancement is cited rather than the SI-4 base because SI-4(1) names the network intrusion detection system specifically, and because the base is already held independently at four disjoint scopes in the framework (Secrets and Credentials Detection, Unpatchable/Legacy Asset Compensating Controls, Endpoint Detection, and this domain's own Network Centralization and Standardization), none of which is an intrusion detection system; SI-4(1) is unused elsewhere in the file, so this outcome opens a clean claim. SI-4(7) is claimed partial for IDPS Mode Configuration, since placing a rule set in deny mode makes the engine drop the matching session and report it without waiting for an analyst, exactly the notify-and-take-the-least-disruptive-action-to-terminate mechanism the enhancement describes. That makes this outcome the second independent SI-4(7) claimant alongside Endpoint Detection's EDR Blocking/Enforcement Mode, at a cleanly disjoint scope: that claim terminates a malicious process on a host, this one terminates a malicious session at the network boundary, and neither reopens the other. SI-4(13) is deliberately not claimed here even though Signature Fine-Tuning reduces false positives, because the enhancement's profile-development mechanism belongs to the sibling OT/Legacy Passive Monitoring outcome in this same capability, whose baseline profiling is that mechanism outright; it is left for that outcome rather than consumed here for signature tuning. The outcome makes no SC-7-family claim: the tier rides the same firewall Network Firewall already positioned at the SC-7(3) consolidated access point, and the SC-7 base is held independently at three disjoint scopes in this domain, so nothing is reopened for what is an inspection function layered on an existing boundary. It likewise does not touch SI-3, which the Device and Infrastructure domain holds for host malicious-code protection, since signature matching on network flows is a boundary function rather than on-host anti-malware. This outcome owns the IPS signature apparatus that Device and Infrastructure's Unpatchable/Legacy Asset Compensating Controls inherits and drives for a specific unfixable flaw through its Virtual Patching activity, per the cross-pillar inheritance convention. On-Premises and Cyber-Physical System (OT/ICS) are excluded from Deployment Type because the advanced threat protection tier is a licensed capability of the cloud-native firewall, with inline OT inspection owned by Industrial Protocol Filtering (DPI) and OT observation by OT/Legacy Passive Monitoring; Air-Gapped/Isolated is included because disconnected and sovereign cloud regions expose the same firewall tier, and Deployment Type is the union across the outcome's activities.

##### Cloud-Native Firewall Advanced Threat Protection (IDPS-Tier) Deployment

- **Description:** License and activate the cloud-native firewall's advanced threat protection tier on each hub firewall so the existing boundary gains a signature-based intrusion detection and prevention engine, and connect its detections into the program's central network telemetry platform.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SI-4(1) (partial) mapping, standing up the detection engine and linking its findings into one correlated, system-wide view rather than leaving each firewall to detect in isolation. Because the tier is a licensed add-on to firewalls the program already runs, its cost is recurring license and inspected-throughput charges rather than new hardware, and enabling deep inspection on an existing boundary warrants a throughput review before it is switched on. It is the standing inspection engine itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### IDPS Signature Rules Selection

- **Description:** Select the signature rule sets the engine evaluates traffic against, scoping them to the operating systems, application protocols, and threat classes the program actually exposes, and record the enabled set as the detection content the boundary is held to.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the configuration dimension of the outcome's SI-4(1) (partial) mapping, determining what the system-wide detection capability is actually looking for. Enabling every available rule set is not the goal: signatures for platforms and protocols the program does not run produce the alert volume Signature Fine-Tuning then has to unwind, so selection is scoped to the deployed technology stack and revisited as it changes. It is event-driven because the enabled set is revised as exposure and vendor rule content change rather than on a fixed cadence, and the vendor's own signature updates flow into the engine continuously without a selection decision.

##### IDPS Mode Configuration

- **Description:** Decide per rule set whether a signature match is alerted or dropped, promoting rule sets into deny mode once their alert behavior is understood, so that in steady state a matching session is blocked and reported rather than only recorded.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(7) (partial) mapping, since the deny disposition is what makes a signature match an automated termination of a suspicious session rather than a log entry awaiting triage. It is tagged Automate for the same reason Endpoint Detection's EDR Blocking/Enforcement Mode is, the drop-and-report decision being made by the engine at line rate in place of analyst review, which distinguishes it from the sibling capability's WAF Policy Mode, where switching a standing input-validation rule set into enforcement carries no automated-response claim. Rule sets that are noisy on first deployment stay in alert until Signature Fine-Tuning has settled them, so the promotion path from alert to deny, and any rule set deliberately left in alert, is recorded in the CMP.

##### Signature Fine-Tuning

- **Description:** Work through the engine's alert output on a recurring cycle, suppressing or narrowing the signatures that fire on known-good application behavior without surrendering coverage of the underlying threat class, and record each tuning decision in the CMP.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the keep-it-accurate dimension of the outcome's SI-4(1) (partial) mapping, since a detection capability that floods operators with false positives stops functioning as one in practice. Suppression is scoped as narrowly as the platform allows, to the specific source, destination, or application that generates the benign match rather than to the signature globally, so that tuning does not quietly turn coverage off. It is not tagged Automate because deciding whether a match reflects legitimate application behavior is an engineering judgment the platform cannot make, and it is Level 2 because the mandatory detection and enforcement obligations are met by the deployment, selection, and mode activities while tuning sustains their usefulness.

#### Trusted DNS Service

- **Description:** Trusted DNS Service puts the program's general-purpose name resolution on a managed resolver whose policy the program owns, rather than leaving each host to consult whatever recursive server its network happens to offer. Choose and stand up that service, author the rules deciding which domains it will answer for, host and sign the domains the program is authoritative for, and set the deployment standard covering signature validation and encrypted resolver transport. This is the outward-facing resolution tier of the capability, paired with the internal-name resolution its Private DNS Service sibling provides.
- **NIST Control Mapping:** SC-20 (partial), SC-21 (partial), SC-22 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Network Infrastructure, Compute, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** The SC-20, SC-21, and SC-22 controls are unused anywhere else in the file, and because they are the three Rev 5 controls written specifically for name and address resolution, this outcome and its Private DNS Service sibling open a clean set of claims across them. SC-22 is claimed partial for Managed DNS Service Selection, which provisions the resolution service redundantly and separates the externally-reachable authoritative role from the internal recursive role so that publicly answerable servers carry no internal-only records, the fault tolerance and internal and external role separation the control names; SC-22 has no enhancements in Rev 5, so the base is cited. SC-20 is claimed partial for Managed DNS Hosted Domains, which returns authoritative data for the program's own domains together with the origin authentication and integrity verification artifacts zone signing produces, and publishes the delegation-signer records that indicate a child zone's security status and let a resolver verify the chain of trust down the hierarchy, the control's two parts respectively. The base is cited because SC-20's only live Rev 5 enhancement, SC-20(2), extends the obligation to internal queries, which is the sibling Private DNS Service's scope rather than this outcome's, and SC-20(1) was withdrawn into the base. SC-21 is claimed partial for Secure DNS Deployment Guidelines, which has the resolver request and verify origin authentication and integrity on the responses it accepts from authoritative sources, precisely the control's requirement; the base is cited because SC-21(1) was withdrawn and incorporated into it, leaving no live enhancement to cite instead. Managed DNS Firewall Rules carries no independent citation: the threat-intelligence-driven blocking of known-malicious domains and the monitoring of what the resolver catches are owned by the sibling DNS Advanced Protection outcome in this same capability, and filtering egress destinations by URL and site category at the boundary is Network Firewall's SC-7(8) claim, so this activity expresses the resolution policy those mechanisms sit around rather than opening a control of its own. The outcome makes no SI-4-family claim, leaving query telemetry and malicious-activity detection to DNS Advanced Protection, to the sibling IDPS outcome's SI-4(1) system-wide detection view, and to the Operate pillar's DNS query collection. SC-8 is not claimed for the encrypted resolver transport the deployment standard requires, the transmission-protection obligation being the Data domain's, and cleartext resolution still running where that standard has not reached is found by Network Management and Segmentation's Insecure Services and Protocols outcome's discovery rather than here. Air-Gapped/Isolated is excluded from Deployment Type because an isolated enclave can reach neither the public DNS hierarchy nor an internet-reachable managed resolver, its resolution being served instead by Private DNS Service's Custom DNS for Restricted Resolution; Cyber-Physical System (OT/ICS) is excluded because OT and legacy segments resolve locally inside the zones IT/OT Zone and Conduit Segmentation governs rather than through the program's general-purpose outbound resolver, and Deployment Type is the union across the outcome's activities.

##### Managed DNS Service Selection

- **Description:** Select the managed DNS service the program's resolution will run on, provision it redundantly across availability zones or regions, separate the externally-reachable authoritative role from the internal recursive-resolution role so that publicly answerable servers hold no internal-only records, and record the resulting resolution architecture in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-22 (partial) mapping in both of its parts: redundant provisioning removes the single point of failure the control's fault-tolerance requirement targets, and splitting the authoritative role from the recursive role is the internal and external role separation it names, realized concretely by keeping internal-only records out of the publicly answerable zones and in the sibling Private DNS Service's private zones instead. The architecture is documented in the CMP alongside the network topology records rather than deriving a separate plan, and it is event-driven because the resolution design is revised when the estate's DNS footprint changes rather than on a fixed cadence.

##### Managed DNS Firewall Rules

- **Description:** Author the DNS firewall rule set that decides which domains the resolver will answer for, permitting the destinations the mission requires, denying the domain categories and named destinations program policy prohibits, and logging every allow and deny decision for review.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries no independent control citation: the threat-intelligence-fed blocking of known-malicious domains and the monitoring of what the resolver catches belong to the sibling DNS Advanced Protection outcome, and destination filtering by URL and site category at the egress boundary is Network Firewall's SC-7(8) claim, so the rule set here states the program's resolution policy without opening a control of its own. SC-7(5) is not reopened either, because a recursive resolver answers from a global hierarchy by default and is constrained by policy lists rather than standing on the deny-by-default boundary posture that enhancement describes. It is the standing rule-enforcement layer at the resolution point rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

##### Managed DNS Hosted Domains

- **Description:** Host the domains the program owns as authoritative zones on the managed service, sign each zone so its responses carry data origin authentication and integrity verification artifacts, and publish the delegation-signer records that let a resolver verify the chain of trust from the parent domain into any child zone.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-20 (partial) mapping across both parts of the control: signing each hosted zone supplies the origin authentication and integrity verification artifacts returned alongside the authoritative answer, and publishing delegation-signer records indicates the security status of child zones and enables chain-of-trust verification within the hierarchy. The zone-signing key material is governed by the Key Management Plan (KMP) rather than restated here, and it is event-driven because zones and their delegations are added, re-signed, and rolled as the program's domain footprint changes rather than on a fixed cadence.

##### Secure DNS Deployment Guidelines

- **Description:** Enable signature validation on the program's recursive resolvers so every response accepted from an authoritative source is origin-authenticated and integrity-verified, require encrypted resolver transport on the paths that support it, prohibit hosts from bypassing the approved resolver, and record the resulting secure-DNS deployment standard in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-21 (partial) mapping, the control's obligation being to request and perform data origin authentication and integrity verification on responses received from authoritative sources, which is what validation on the recursive resolver does; the base is cited because SC-21(1) was withdrawn and incorporated into it in Rev 5. The encrypted transport the standard requires is not claimed under SC-8, that obligation belonging to the Data domain's encryption outcomes, and the bypass prohibition is what keeps the SC-20 and SC-22 posture the sibling activities set from being sidestepped by a host pointed at an unapproved resolver. It is event-driven because the standard is revised as resolver capability and transport support change rather than on a fixed cadence.

#### Private DNS Service

- **Description:** Private DNS Service answers the names that exist only inside the program's own networks, so an internal hostname or a platform service fronted by a private endpoint resolves to a private address and never to a public one. Stand up the private zones holding those records and link them to the networks allowed to resolve them, integrate the private-endpoint zones so a service reached through Private Connectivity resolves to its endpoint rather than to the provider's public address, and build the custom resolver configuration that isolated enclaves depend on where no public or cloud-managed resolver can be reached. Where Trusted DNS Service faces outward, this outcome holds the inward-facing half of the same role separation.
- **NIST Control Mapping:** SC-20(2) (partial), SC-22 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Network Infrastructure, Compute, Storage/Database, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SC-20(2) is claimed partial because the enhancement extends the authoritative-source obligation to internal name and address resolution queries, and this outcome is the program's internal authoritative source: Managed Private DNS for Private Resolution holds the internal-only records in zones bound to the networks permitted to resolve them, and Managed Private DNS for Private Endpoints holds the provider-specific zones that resolve a private-endpoint-fronted service to its private address. The claim is partial in one respect an AO should see plainly: managed private zone services commonly offer no signing capability, so the integrity-artifact dimension is satisfied where the platform supports it and otherwise rests on a private zone being resolvable only from inside the program's own networks, leaving no off-network position from which a response could be spoofed; where a program's categorization will not accept that, the residual gap is recorded through the framework's existing exception and risk-acceptance workflow. The SC-20 base is not reopened, being held by the sibling Trusted DNS Service for the external queries against the domains the program publishes, and the base and the enhancement cover disjoint query populations by their own wording. SC-22 is claimed partial for Custom DNS for Restricted Resolution, the second independent claimant of that control alongside Trusted DNS Service's Managed DNS Service Selection and cleanly disjoint from it in scope: that claim architects the connected estate's managed resolver service, while this one architects resolution for an enclave with no upstream at all, where redundancy has to be built from local resolvers and the internal role is the only role present. Because this is an independent claim scoped to a distinct environment rather than a joint claim, the sibling's SC-22 claim is left unchanged, following the independent-claim pattern this domain uses for its shared SC-7 and AC-4 bases. Managed Private DNS for Private Endpoints does not reopen Private Connectivity's SC-7(4) claim: that outcome projects each service into the program's address space and removes its public path, while this activity is what makes a client actually take that interface, an inherited dependency rather than a second claim on the same control. The outcome makes no SI-4-family claim, resolution telemetry and malicious-activity detection belonging to DNS Advanced Protection and the sibling IDPS outcome. Air-Gapped/Isolated and On-Premises are in Deployment Type on the strength of Custom DNS for Restricted Resolution alone, the two managed-private activities being cloud and hybrid constructs with no disconnected or purely on-premises equivalent, an exception noted in each of their own guidance per the Deployment Type union rule; Cyber-Physical System (OT/ICS) is excluded because OT and legacy segments resolve within the zone boundaries IT/OT Zone and Conduit Segmentation governs, using the local, statically-configured resolution their device baselines establish rather than this outcome's managed and custom resolver constructs.

##### Managed Private DNS for Private Resolution

- **Description:** Provision the managed private DNS zones that hold the program's internal-only records and link each zone to the virtual networks permitted to resolve it, so internal names are answered from inside the program's own networks and are never published to the public hierarchy.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the internal-zone dimension of the outcome's SC-20(2) (partial) mapping, standing up the authoritative source for the program's internal name and address resolution queries and scoping each zone to the networks entitled to it. Its applicability is narrower than the outcome's Deployment Type: managed private zones are a cloud and hybrid construct, and an enclave with no cloud platform beneath it is served by Custom DNS for Restricted Resolution instead. It is event-driven because zones and network links are created as internal namespaces and networks are onboarded rather than on a fixed cadence.

##### Managed Private DNS for Private Endpoints

- **Description:** Wire each private endpoint into its provider-specific private DNS zone and bind that zone to the resolving networks, so a platform service fronted by a private endpoint resolves to the endpoint's private address rather than to the service's public one.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the private-endpoint dimension of the outcome's SC-20(2) (partial) mapping and completes, without reopening, Private Connectivity's SC-7(4) claim: that outcome provides the managed interface and removes the public path, while resolution is what actually sends a client to the endpoint instead of to an address it can no longer use, and the DNS resolution correctness Private Network Endpoint Monitoring watches for is the posture set here. Like its sibling zone activity, its applicability is narrower than the outcome's Deployment Type, private endpoints and their zones being cloud and hybrid constructs, and it is event-driven because zones are wired as endpoints are provisioned rather than on a fixed cadence.

##### Custom DNS for Restricted Resolution

- **Description:** Build the custom resolver configuration for enclaves that can reach no public or cloud-managed resolver, standing up redundant local resolvers with internal root hints and conditional forwarders, denying any upstream path off the enclave, and documenting the resulting resolution architecture in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-22 (partial) mapping as the second independent claimant of that control, scoped to an enclave with no reachable upstream: redundant local resolvers supply the fault tolerance the control requires, and internal root hints with no off-enclave path make the internal role the only role the architecture has, which is the same role separation Trusted DNS Service's Managed DNS Service Selection reaches from the opposite direction. It is what makes the Air-Gapped/Isolated and On-Premises entries in the outcome's Deployment Type meaningful, neither managed private zone activity applying there, and the architecture is documented in the CMP alongside the network topology records rather than deriving a separate plan. It is event-driven because the resolver configuration is revised as the enclave's internal namespace changes rather than on a fixed cadence.

#### DNS Advanced Protection

- **Description:** DNS Advanced Protection treats resolution as a security decision rather than a lookup, refusing to answer for domains a threat-intelligence feed already knows to be hostile and reading the query stream itself as evidence of compromise. Subscribe the program's resolvers to a managed threat-protection feed that blocks known-malicious, newly-registered, and algorithmically-generated domains, analyze query telemetry for the tunneling, beaconing, and exfiltration patterns that abuse DNS as a covert channel, and reconcile the program's own records against the resources they point at so a stale entry cannot be reclaimed by someone else. This is the threat-detection tier riding on the resolution infrastructure Trusted DNS Service and Private DNS Service stood up, the layer both of those outcomes deferred their SI-4-family scope to.
- **NIST Control Mapping:** SI-4 (partial), SI-4(18) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Network Infrastructure, Compute, Endpoint/Workstation, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SI-4 is claimed partial at the base as an independent claim scoped to the resolution layer: Managed DNS Threat Protection deploys the detection-and-blocking mechanism at the resolver so that queries are matched against indicators of potential attack as they are asked, and Dangling DNS Records Detection watches the program's own zones for the attack surface an incomplete decommissioning leaves behind. The base is cited because no enhancement describes threat-intelligence-driven refusal at a name resolver, and this becomes the fifth independent SI-4 base claim in the framework, at a scope disjoint from the four the sibling IDPS outcome enumerates (Secrets and Credentials Detection, Unpatchable/Legacy Asset Compensating Controls, Endpoint Detection, and this domain's Network Centralization and Standardization), none of which observes name resolution. SI-4(18) is claimed partial for Malicious DNS Activity Monitoring, cited at the enhancement level because the enhancement obliges analysis of traffic at interior points within the system to detect covert exfiltration of information, and a resolver watching for tunneling, beaconing, and data smuggled inside query names is that interior point analyzing that covert channel; SI-4(18) is unused elsewhere in the file. It does not reopen Network Firewall's SC-7(10) claim, which decrypts outbound TLS at the boundary to inspect otherwise-opaque content: a DNS covert channel carries its payload in the query name itself and never forms the session that claim inspects, so the two cover different exfiltration paths. SC-20, SC-21, SC-22, and SC-20(2) are deliberately untouched, being held by Trusted DNS Service and Private DNS Service for the integrity and architecture of resolution itself, whereas this outcome judges what is being resolved and by whom; both of those outcomes state that they make no SI-4-family claim precisely so this one can, and the monitoring here spans the public and private tiers alike, since a stale record and an abused query stream occur in an internal zone as readily as an authoritative one. SI-4(7) is not claimed for the blocking action: a threat-protection feed refuses a curated list of destinations preventively rather than terminating an event it has itself detected as suspicious, and the enhancement is already held at two disjoint scopes by IDPS Mode Configuration and Endpoint Detection's EDR Blocking/Enforcement Mode. SI-4(24) is likewise not claimed, this outcome consuming a vendor's indicator feed rather than discovering, collecting, and distributing indicators, which is Endpoint Detection's obligation, and SI-4(1) is left with the sibling IDPS outcome, whose system-wide detection view these DNS detections are connected into rather than duplicated beside. Dangling DNS Records Detection opens no CM-8 claim of its own: a record pointing at a released resource is the residue of an incomplete decommissioning, and the obligation to clear it belongs to Device and Infrastructure's Resource Decommissioning Governance CM-8 (partial) claim, which this activity feeds in the same way Orphaned Resource Detection feeds Secure Decommissioning Procedures. Air-Gapped/Isolated is excluded from Deployment Type because an enclave's resolvers answer only internal names with no upstream path, leaving nothing for a threat-intelligence feed to reach or block and no external destination a covert channel could carry data to; Cyber-Physical System (OT/ICS) is excluded because OT and legacy segments resolve locally inside the zones IT/OT Zone and Conduit Segmentation governs, matching the exclusions both sibling DNS outcomes make, and Deployment Type is the union across the outcome's activities.

##### Managed DNS Threat Protection

- **Description:** Subscribe the program's resolvers to a managed DNS threat-protection feed and configure it to refuse resolution for the domains that feed classifies as known-malicious, newly-registered, or algorithmically generated, returning a sinkhole response rather than a silent failure so every blocked attempt stays attributable to the host that made it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SI-4 (partial) mapping, putting a detection decision in front of every query the program asks. It is tagged Automate, unlike the sibling Trusted DNS Service's Managed DNS Firewall Rules, because the feed adds and retires malicious domains continuously without a human curating the list, replacing the manual blocklist maintenance that hand-authored resolution policy would otherwise require; the hand-authored policy remains that activity's, and this one layers threat intelligence over it. Sinkholing rather than returning a bare failure is what makes a blocked attempt investigable, since the querying host, the domain, and the time are all preserved. Newly-registered-domain blocking is the category most likely to catch legitimate business destinations, so the exception path for releasing one, and every exception granted, is recorded in the CMP alongside the resolution policy.

##### Malicious DNS Activity Monitoring

- **Description:** Analyze the resolvers' query telemetry for the behavioral signatures of DNS abuse (high-entropy or oversized labels, unusual record types, excessive subdomain cardinality beneath a single parent, and fixed-interval query rhythms) and raise an alert into the program's central network telemetry platform on each detection of tunneling, beaconing, or exfiltration.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(18) (partial) mapping, the resolver being the interior point the enhancement asks an organization to analyze and DNS tunneling being the covert exfiltration channel it names; it is the query-telemetry and malicious-activity detection that both Trusted DNS Service and Private DNS Service declined in favor of this outcome. It is tagged Automate because behavioral analysis of a query stream at production volume is tool-driven by necessity, no manual log review reaching it. Detections are delivered into the Centralized Network Telemetry and Analytics Platform that Network Centralization and Standardization established, joining the correlated view the sibling IDPS outcome's SI-4(1) claim maintains, and their triage and response belong to the Operate pillar rather than being performed here. A detection that fires on legitimate high-cardinality behavior, content delivery and telemetry services being the usual sources, is suppressed to the specific parent domain rather than to the technique.

##### Dangling DNS Records Detection

- **Description:** Reconcile every record in the program's authoritative and private zones against the resource it resolves to on a continuous cycle, and flag each alias, CNAME, or address record whose target has been deprovisioned or released so the record is retired before someone else can claim that target and answer for the program's name.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the attack-surface dimension of the outcome's SI-4 (partial) mapping and opens no inventory control of its own: a record left pointing at a released storage account, load balancer, or platform endpoint is the residue of an incomplete decommissioning, so findings are routed into Device and Infrastructure's Resource Decommissioning Governance for disposition under the CM-8 (partial) claim that outcome already holds, exactly as Orphaned Resource Detection routes its own findings into Secure Decommissioning Procedures. What makes the exposure serious is that the released target is usually re-claimable by anyone: whoever next allocates that name in the provider's namespace inherits the program's subdomain and can serve content, receive credentials, or obtain a certificate under it. It is tagged Automate because reconciling a zone's records against live resource state is enumeration no operator performs by hand, and it is Level 2 because the mandatory detection obligations are met by the threat-protection and monitoring activities while this reconciliation removes an exposure rather than independently gating ATO.

#### External Attack Surface Management

- **Description:** External Attack Surface Management looks at the program from the outside, enumerating what an attacker starting with nothing but a domain name and an address range can already see, which is routinely more than the internal inventory records. Discover the internet-facing assets and exposed services attributable to the program, find the shadow IT and unsanctioned cloud resources standing outside its provisioning process, watch the external sources where the program's credentials and secrets surface after a leak, and drive every finding to an owner and a corrective action. This is the only outcome in the capability that observes the program from a position it does not control, which is what lets it reach the exposures the inward-facing telemetry of its siblings is structurally unable to see.
- **NIST Control Mapping:** RA-5(4) (full), AU-13 (partial), AU-13(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid
- **Affected Components:** Compute, Network Infrastructure, Application/API, Storage/Database, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** RA-5(4) is claimed full and maps onto this outcome part for part: Internet-Facing Asset and Exposure Discovery and Shadow IT and Unsanctioned Cloud Resource Discovery determine what information about the system is discoverable from outside it, and Exposure Finding Remediation Tracking drives the corrective actions the enhancement's second half requires. The enhancement is unused elsewhere in the file and is cited rather than the RA-5 base, which is already held as a two-way partial by Vulnerability Scanning (Endpoint Detection) and Risk-Based Prioritization Criteria (Vulnerability and Patch Management) for the authenticated, inside-out scanning of known assets; this outcome's discovery is the opposite posture, unauthenticated and outside-in, and finds assets those scans never had a target for. AU-13 and AU-13(1) are claimed partial for Leaked Credential and Exposed Secret Monitoring, and this is the claim the Identity domain's Secrets and Credentials Detection anticipated when it scoped its own SI-4 citation to internal organizational systems specifically because AU-13 addresses the external open-source and public information sites it does not watch; the base carries the monitoring of those sites and AU-13(1) the automated mechanisms that determine whether the program's information has been disclosed there, and both are partial because credentials and secrets are one class of the organizational information AU-13 spans rather than all of it. This outcome routes rather than re-claims wherever its findings land in someone else's territory: an internet-facing asset absent from the inventory is fed into the CM-8(3) discovery process Asset Management holds jointly, a resource still reachable after it should have been retired goes to Resource Decommissioning Governance's CM-8 (partial) claim, and a name resolving to a released target belongs to the sibling Dangling DNS Records Detection, which already feeds that same claim. This is the same deference those activities practice toward each other, and it is what keeps an outside-in view that necessarily rediscovers everything from adding a second voice to every inventory control in the framework. Security Impact is High because an asset the program does not know is internet-facing receives none of its other controls by definition: it is outside the patching schedule, the baseline, the monitoring, and the boundary, so the compensating coverage that would ordinarily soften a discovery gap is precisely what it lacks. Air-Gapped/Isolated is excluded from Deployment Type because an isolated enclave presents no external attack surface to observe and has no external sources its credentials could surface in, and Cyber-Physical System (OT/ICS) is excluded because OT and legacy segments reach the outside only through the boundaries Network Boundary Security governs, which are themselves in scope here as the program's internet-facing surface.

##### Internet-Facing Asset and Exposure Discovery

- **Description:** Continuously enumerate, from outside the program's own networks, the domains, subdomains, address ranges, certificates, and exposed services attributable to the program, and reconcile that outside-in view against the authoritative inventory so that anything present externally but unrecorded internally is investigated.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the discoverable-information half of the outcome's RA-5(4) (full) mapping, determining what the system exposes to an observer who holds no credentials and no inventory. Attribution is the hard part rather than the scanning: an asset registered under a program domain, presenting a certificate naming one, or sitting in an address block the program was allocated is the program's whether or not anyone recorded it, and the reconciliation against the authoritative inventory is what turns a list of hosts into a list of unaccounted-for exposures. Findings that resolve to an unrecorded component are fed into the CM-8(3) discovery process Asset Inventory and Discovery (Asset Management) holds jointly, and findings that resolve to a resource which should already have been retired go to Resource Decommissioning Governance, in the same way Dangling DNS Records Detection routes its own; no inventory control is re-claimed here. It is tagged Automate because outside-in enumeration at internet scale is tool-driven by necessity, and it is Level 2 because the mandatory inventory obligation is met by Asset Management while this view corrects it from a position that inventory cannot occupy.

##### Shadow IT and Unsanctioned Cloud Resource Discovery

- **Description:** Identify the cloud subscriptions, tenants, storage buckets, and internet-facing services that were stood up outside the program's approved provisioning path, and bring each either under the program's inventory and governance or into decommissioning.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity contributes to the discoverable-information half of the outcome's RA-5(4) (full) mapping and is scoped to infrastructure specifically, which is what separates it from SaaS Application Discovery and Security Posture Management (CASB) in the Identity domain's Identity Platform Protection: that activity discovers which applications the program's own identities sign in to, working inward from identity and traffic telemetry, while this one finds compute and storage the program is paying for or is attributable for that no provisioning workflow ever touched, working inward from the outside. The two are complementary views of the same shadow-IT problem, and a resource found here is expected to appear in neither the inventory nor the identity telemetry, which is precisely why an external vantage point is needed to see it. Disposition is not this activity's to perform: a resource brought under governance enters through Secure Resource Provisioning and Resource Tagging and Ownership Strategy (Asset Lifecycle), and one that should not exist goes to Secure Decommissioning Procedures, so neither CM-8 claim in that domain is reopened. It is tagged Automate because the discovery runs continuously against provider and internet-wide data rather than through a periodic manual audit, and it is Level 2 for the same reason as its sibling discovery activity.

##### Leaked Credential and Exposed Secret Monitoring (external sources)

- **Description:** Monitor the external sources where organizational credentials and secrets surface after a leak (paste sites, breach and combolist dumps, public code repositories, and criminal marketplaces) for material attributable to the program, and drive every confirmed exposure into immediate revocation and rotation.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-13 (partial) and AU-13(1) (partial) mappings, the base for monitoring the open-source and public information sites where unauthorized disclosure shows up and the enhancement for the automated mechanisms that determine whether the program's information is among what has been disclosed. The heading's qualifier is a permanent scope boundary against the Identity domain's Secrets Exposure Monitoring (non-code surfaces), which watches the program's own chat, ticketing, logs, object storage, and container images under its SI-4 claim: that outcome's guidance cites AU-13 by name as the control it is not claiming precisely because its surfaces are internal, and this activity is the external counterpart it was pointing at. Remediation is executed elsewhere rather than here, a leaked person-entity credential running through the Identity domain's account and authenticator controls and a leaked secret through Secrets and Credentials Protection, so no IA-5-family claim is opened. It is tagged Automate because attribution against continuously refreshed external corpora is not work an analyst can perform by hand, and its Recurring cost is Moderate because the capability is characteristically bought as a subscription to those corpora rather than built.

##### Exposure Finding Remediation Tracking

- **Description:** Track every exposure this outcome surfaces from discovery through closure by assigning it an owner, a corrective action, and a due date drawn from the remediation service levels the VPMP sets, and escalate the findings that pass it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the corrective-action half of the outcome's RA-5(4) (full) mapping, the enhancement being satisfied only when what is found to be discoverable is actually acted on rather than merely catalogued. It measures against the timeframes the Vulnerability and Patch Management Plan (VPMP) already establishes rather than setting its own, so no SI-2-family claim is reopened, and an exposure that cannot be closed within them is dispositioned through Exception and Risk Acceptance Workflow (Vulnerability and Patch Management) under the RA-7 (partial) claim that activity holds. It is Process rather than Technical because the work is ownership assignment and escalation over findings the sibling activities produce, and it is not tagged Automate for that reason even where the tracking is recorded in the same issue tracker the Implementation Plan uses.

#### OT/Legacy Passive Monitoring (anomaly detection)

- **Description:** OT/Legacy Passive Monitoring turns the repetitiveness of industrial traffic into a detection: because a process network's conversations are fixed, periodic, and few, a profile of what normal looks like is achievable there in a way it never is on an IT network, and departure from that profile is meaningful on its own. Profile each OT and legacy segment from the taps already listening to it, tune the platform's rules and models so deviation from that profile registers as an anomaly, alert a human operator when one occurs without ever acting on the traffic or the device, and re-profile after an authorized change so the new normal becomes the baseline. This is the sensing arm the capability reserves for the one asset class that can be observed but never touched, feeding the zone-conduit flow observation IT/OT Zone and Conduit Segmentation defers here.
- **NIST Control Mapping:** SI-4(13) (partial), SI-4(5) (partial)
- **Deployment Type:** On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** OT/ICS Device, Network Infrastructure, Endpoint/Workstation
- **Security Impact:** High
- **Supplemental Guidance:** SI-4(13) is claimed partial and maps onto this outcome part for part, which is why the sibling IDPS outcome explicitly declined it for signature tuning and reserved it here: Passive Network Baseline Profiling analyzes the segments' communications traffic and event patterns and develops the profiles representing common patterns that the enhancement's first two parts require, Anomaly Detection Rule/Model Tuning uses those profiles to tune the monitoring devices, which is its third part outright, and Baseline Re-Profiling After Authorized Change keeps the profile true to the process it represents. The enhancement is unused elsewhere in the file, so this is a clean claim. SI-4(5) is claimed partial for Anomaly Alerting and Operator Notification, and is the precise enhancement for this path rather than a convenient one: it obliges the system to alert defined personnel on indications of potential compromise and stops there, imposing no response obligation, whereas SI-4(7) would require an automated action to terminate the event. That action is what an OT network cannot accept, since dropping a session or isolating a controller on a live process can itself produce the safety consequence the monitoring exists to prevent, so the heading's human-in-the-loop qualifier is a design constraint rather than a caveat; SI-4(7) is held at two disjoint scopes by IDPS Mode Configuration and Endpoint Detection's EDR Blocking/Enforcement Mode and is not reopened. SI-4(5) is likewise unused elsewhere in the file. The SI-4 base is deliberately not reopened, being held independently at five disjoint scopes across the framework, and this outcome maps instead to enhancements that name its mechanisms exactly, the same discipline Network Firewall applies to SC-7. SI-4(11) is not claimed because it is written around outbound traffic at external interfaces, while this outcome profiles interior process-network conversations in both directions inside the OT zones. SI-4(4), held by the sibling capability's Industrial Protocol Filtering (DPI), is disjoint in both mechanism and posture: that claim determines an explicit sanctioned function-code allow-list and enforces it inline at a conduit, while this outcome learns a behavioral profile from a tap and never enters the traffic path. Nor does this outcome reopen the CM-6 (partial) claim Endpoint Policy Orchestration's OT Baseline Configuration Drift Detection (Passive/Read-Only) holds, which compares a device's captured configuration state against its hardening baseline where this outcome profiles how devices talk to one another, or the CM-8 and CM-8(3) claims OT/Legacy Passive Protocol-Aware Discovery (Asset Management) holds, whose taps and sensors serve as the collection substrate here rather than being rebuilt or extended into an inventory function. AU-6 is not claimed either, the alert here being generated by the monitoring mechanism at the moment of detection rather than produced by a review of audit records. This outcome is what IT/OT Zone and Conduit Segmentation's Zone-to-Zone Data Flow Monitoring was written to be fed by: the profiling and anomaly analysis performed here is what surfaces an anomalous or unauthorized zone-to-zone flow to that activity, which is why that activity correctly carries no citation of its own. On-Premises, Cyber-Physical System (OT/ICS), and Air-Gapped/Isolated are the Deployment Type because OT and legacy equipment runs on those networks rather than being cloud-hosted, matching every other OT-scoped outcome in the framework; Cloud and Hybrid are excluded, and Deployment Type is the union across the outcome's activities, all four of which apply wherever an OT or legacy segment exists.

##### Passive Network Baseline Profiling

- **Description:** Observe each OT and legacy segment from the passive taps already listening to it across a full operational cycle, and develop a profile of the traffic and event patterns that segment normally exhibits, covering its conversing pairs, protocols and function codes, message rates, and periodicity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the analyze-and-develop dimensions of the outcome's SI-4(13) (partial) mapping, producing the profile of common traffic and event patterns the enhancement requires before any tuning against it is possible. The observation window has to span a full operational cycle, including shift changes, batch or campaign transitions, and scheduled maintenance, because a legitimate pattern that occurs only quarterly will otherwise be learned as an anomaly and alert every time the plant runs correctly. It reuses the taps and sensors OT/Legacy Passive Protocol-Aware Discovery (Asset Management) deployed rather than placing new collection on the segments, and it is strictly read-only: nothing is queried, probed, or written, which is what makes profiling safe on equipment that active scanning can crash. It is tagged Automate because the platform derives the profile from observed traffic at volume, replacing a manual characterization of the process network that no engineer could sustain.

##### Anomaly Detection Rule/Model Tuning

- **Description:** Tune the passive monitoring platform's detection rules and statistical models against the developed profile so that departure from the learned normal is what registers as an anomaly, and record each tuning decision and its sensitivity setting in the CMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the third part of the outcome's SI-4(13) (partial) mapping literally, the enhancement's obligation to use the traffic and event profiles in tuning the monitoring devices. It sits at Level 1 rather than the Level 2 the framework gives its other tuning activities, IDPS Signature Fine-Tuning and Industrial Protocol Filtering's DPI Rule Tuning and False-Positive Management, because those refine a detection that already functions on vendor content, whereas a profile that has not been tuned into the platform produces no detection at all; it is what makes the baseline operative. Sensitivity is set with the control engineers who know which deviations carry process meaning, since an anomaly console that cries wolf is one operators learn to dismiss, and that dismissal is indistinguishable from having no detection. It is not tagged Automate because the judgment of what deviation matters on a given process cannot be made by the platform, and it is event-driven because tuning follows a profile revision rather than a fixed cadence.

##### Anomaly Alerting and Operator Notification (human-in-the-loop, no auto-remediation)

- **Description:** Alert the control-room operators and the security operations team whenever observed traffic departs from the profiled baseline, carrying the deviating conversation and its process context in the alert, and take no automated action against the traffic, the device, or the process.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-4(5) (partial) mapping, alerting defined personnel on system-generated indications of potential compromise, an obligation that ends at the notification and asks for no response, which is why it is the right enhancement for a path that must not act. The disambiguation qualifier in the heading is literal, in the same sense as the sibling OT Baseline Configuration Drift Detection's Drift Alerting and Operator Notification: the anomaly routes to a person who decides the disposition, and no session is dropped, no port is shut, and no device is isolated. Alerts reach control-room operators as well as security operations because judging whether a deviation reflects an intrusion or an unrecorded process adjustment requires knowledge of the process that a security analyst alone does not hold. It is tagged Automate for the comparison and alert generation that replaces manual review of the traffic, never for a response, the same distinction the endpoint-side OT drift alerting draws.

##### Baseline Re-Profiling After Authorized Change

- **Description:** Re-develop the affected segment's profile after each authorized change to the process, control logic, or device population, triggered by the approved change record itself, so that the new normal becomes the baseline instead of a standing source of false anomalies.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the re-development dimension of the outcome's SI-4(13) (partial) mapping, keeping the profile representative of the process it describes as that process legitimately changes. The trigger matters as much as the work: re-profiling runs from an approved change record produced by the CMP-governed change process, never from alert noise alone, because a profile rebuilt to quiet an unexplained anomaly would silently absorb an intrusion into the definition of normal. It is a defined step of an authorized change rather than a periodic exercise, which is why it is event-driven, and it is Level 2 because the mandatory profiling, tuning, and alerting obligations are met by the sibling activities while re-profiling sustains their accuracy over the life of the plant.

## Application

Application ensures that software is developed, deployed, and maintained securely, extending zero trust principles into the delivery pipeline that produces a program's applications. The domain holds the software supply chain to the same verification standard applied to the runtime environment, so that trust in an application derives from evidence rather than assumption. Its scope follows the software lifecycle: planning, requirements, and design; development and continuous integration; testing and continuous delivery; continuous certification to field; and operations and continuous monitoring. Early stages establish security requirements and threat models, while the build and test stages add automated controls such as static and dynamic analysis, secret and dependency scanning, software bills of materials, image signing, and build provenance attestation. The continuous certification to field stage evaluates deployment risk against defined thresholds and verifies artifact integrity before release, and the operations stage sustains that assurance through inventory, registry hygiene, and consolidated vulnerability reporting. Many of these leaf outcomes are pipeline-integrated checks and gates that carry the Automate discipline, reflecting the engineering discipline this domain depends on.

### Planning, Requirements, and Design

Planning, Requirements, and Design covers the work that has to be finished before a line of application code is written: knowing what application security capability the program actually has, turning the AO-tailored control set into requirements a developer can build and a tester can verify, and reasoning about how a design could be attacked while it is still cheap to change. Its three outcomes feed one another, with the gap assessment sizing the capability and funding the program will need, threat modeling surfacing the design weaknesses no downstream scanner will ever find, and requirements definition binding both into a signed baseline the later lifecycle stages measure against. Nothing in this capability is a pipeline control: the automated gates that enforce these decisions belong to Development and Continuous Integration and the stages that follow it.

#### Capability Gap Identification and Planning

- **Description:** Capability Gap Identification and Planning establishes where the program's application security capability stands today and what reaching the target state will take. Assess the tooling, processes, and skills already in place, record the distance from that target as a ranked gap register, sequence the entries into a roadmap, and secure the funding and staffing each one needs. Treat the result as the planning input the rest of the Application domain draws on, not as an assessment of whether controls are implemented.
- **NIST Control Mapping:** PM-11 (partial), SA-2 (partial), SA-3 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** The target this outcome measures against is the Application domain's own leaf outcomes as tailored for the program, read together with the AO-tailored control set the Control Mapping Methodology (Section 5 of the introduction) produces, so that the gap register is expressed in the same terms the rest of the domain is built in. SA-2 is claimed partial and split by subject with Security Requirements Definition: the resource determination and the discrete application security line item in the program's budget submission are produced here by Resourcing and Budget Planning for Gap Closure, while the high-level security requirements determination the same control names is produced there, and the two are tracked together before SA-2 can be treated as satisfied. SA-3 is claimed partial because this outcome supplies the planning and resourcing stage of the secure development lifecycle the control requires the program to define, with the remaining stages carried by the Application domain's later capabilities; the base control is cited because SA-3's enhancements address preproduction environment management, live data use, and technology refresh, none of which this outcome performs. PM-11 is claimed partial for the determination of what protection the program's software development process actually needs, which is what the current-state assessment and gap analysis together produce. Neither PM-11 nor SA-2 has enhancements defined in SP 800-53 Rev 5, so those base-control citations are already the maximum available specificity. This outcome is a capability assessment and not a control assessment: the formal assessment of implemented controls against the tailored baseline is the Manage pillar's compliance work, and a gap recorded here is a missing capability rather than an assessment finding. Cyber-Physical System (OT/ICS) is included because the planning work applies wherever the program develops software, including software that runs on or manages control systems, and Air-Gapped/Isolated is included on the same basis, the constraint in those environments falling on tooling availability rather than on the planning itself.

##### Current-State Security Capability Assessment

- **Description:** Inventory the application security tooling, processes, and skills the program has in place today, and record the assessed state of each against the target capability the tailored Application domain defines.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Assess what is actually operating rather than what is procured or documented, since a purchased scanner nobody runs and a written process nobody follows both read as present on a paper inventory and as absent to an attacker.

##### Gap Analysis Against Control/Requirement Baseline

- **Description:** Compare the assessed current state against the AO-tailored control set and the Application domain's tailored leaf outcomes, and record each shortfall as a discrete, owned entry in the gap register.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Keeping each gap discrete and separately owned is what makes the register usable downstream: a single entry reading "application security is immature" cannot be sequenced, costed, or closed, whereas an entry naming one missing capability can be. This is the activity that carries the PM-11 dimension of the outcome's mapping, since determining what protection the development process needs is what the comparison produces.

##### Capability Roadmap and Prioritization

- **Description:** Rank the gap register by security impact and dependency order, and sequence the entries into a dated roadmap showing when each capability is expected to be in place.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Dependency order constrains the ranking as much as impact does, because several application security capabilities are worthless out of sequence: finding-triage workflow before any scanner produces findings, or build-gate thresholds before a build pipeline exists. Where the program has populated the metadata schema across its tailored outcomes, this roadmap is the Application domain's contribution to the program-level Implementation Schedule described in Section 6.4 of the introduction rather than a competing artifact.

##### Resourcing and Budget Planning for Gap Closure

- **Description:** Determine the staffing, tooling, and licensing each roadmap item requires, and establish a discrete application security line item in the program's budget submission to fund it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the resource determination and budget line item dimensions of the outcome's SA-2 (partial) mapping, and it is the outcome's only Level 1 activity because the control requires a discrete, identifiable security line item rather than security funding absorbed into general engineering. Its Cost rating reflects the planning work itself, not the funding it allocates: the cost of the capabilities being funded is carried by the activities that build them. The annual cadence follows the program's budget cycle, so the roadmap has to be current before the submission window rather than after it.

#### Security Requirements Definition

- **Description:** Security Requirements Definition converts the AO-tailored control set into application-level requirements a developer can implement and a tester can verify, so that a team building to the requirements is building to the controls without ever reading the FSSDF. Trace each applicable control to one or more concrete requirements, specify the non-functional security behavior the application must exhibit, check the resulting set against the threats App Threat Modeling identifies, and baseline it under formal sign-off before design proceeds. The approved requirements baseline, rather than this framework, is what the performer's design and test artifacts are written against.
- **NIST Control Mapping:** SA-2 (partial), SA-4 (partial), SA-8 (partial), SA-17 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Application/API, Identity Platform, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** This outcome is the leaf-level mechanism that makes the outcome-level NIST Control Mapping usable by people who never read the FSSDF: a developer building to a numbered requirement is, by construction, building to the control that requirement was derived from. Threat model content is consumed here, not owned here. App Threat Modeling produces the models and owns their quality, this outcome owns only the requirement changes that follow from them, and sign-off of the requirements baseline stays here rather than being re-claimed by the modeling practice. SA-2 is claimed partial for the determination of high-level application security requirements, the counterpart to the resource and budget determination Capability Gap Identification and Planning holds, and the two are tracked jointly. SA-4 is claimed partial for the security functional, strength-of-mechanism, and assurance requirements this outcome produces, which are the substance that acquisition language later carries; the contractual mechanics of flowing those requirements down to a performer belong to the Manage pillar's third-party and supply chain governance, and the base control is cited because SA-4's enhancements govern what a developer must deliver back rather than how the requirements themselves are specified. SA-8 is claimed partial for the security engineering principles applied in deriving requirements from controls, with the base control cited because each SA-8 enhancement names one specific principle and none of them describes the derivation work more precisely than the control's general intent. SA-17 is claimed partial for the allocation of controls to application components that the traceability mapping performs, the developer-produced design specification and security architecture the control otherwise requires being a performer deliverable measured against this baseline rather than an artifact this outcome writes. Deployment Type spans all five environments because requirements definition is design-time work that precedes any hosting decision, including for software destined for control systems or air-gapped operation.

##### Control-to-Requirement Traceability Mapping

- **Description:** Trace each control in the AO-tailored baseline that an application implements to one or more numbered application requirements, and maintain the mapping so that a control with no requirement standing behind it is visible.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This mapping runs in the opposite direction from the Control Mapping Methodology's outcome-level mapping and at a finer grain: Section 5 maps controls to leaf outcomes for the PMO ISSE, while this activity maps controls to numbered requirements for the engineers who build the application. It records design intent and is not the program's Security Controls Traceability Matrix, which remains the evidentiary record maintained alongside the SSP. The event-driven cadence is triggered by a change to the tailored baseline or to the application's control allocation, not by a calendar.

##### Non-Functional Security Requirements Definition

- **Description:** Specify the authentication, authorization, session management, input validation, output encoding, logging, and cryptographic behavior the application must exhibit, in terms concrete enough that a test case can be written directly from each requirement.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Testability is the acceptance criterion for a requirement written here. "The application shall encrypt data at rest" cannot be failed by a test, whereas a requirement naming the algorithm, the key length, the key source, and the data classes in scope can be. Requirements in this set are written to consume the identity, cryptographic, and logging services the other Protect pillar domains provide rather than to have each application build its own, so an authentication requirement should name integration with the program's identity platform instead of specifying a local credential store.

##### Requirements Validation Against Threat Model

- **Description:** Check the drafted requirement set against the threats and design weaknesses App Threat Modeling produced, and add or revise requirements wherever a modeled threat has no requirement that mitigates it.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity is the consuming half of the dependency on App Threat Modeling: it takes that outcome's accepted findings as input and produces requirement changes as output, without taking ownership of the models themselves. Validation is what catches the requirements a control-derived set will never contain, since the tailored baseline describes obligations the program owes while a threat model describes what an adversary would actually attempt against this specific design. It re-runs whenever a threat model is revised, which is why the cadence is event-driven rather than tied to the requirements drafting effort.

##### Security Requirements Sign-Off and Baseline

- **Description:** Route the completed requirement set through PMO ISSE and stakeholder review, secure the accountable authority's approval, and place the approved set under version control as the baseline that subsequent design work is measured against.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Baselining matters more than the signature itself, because an unbaselined requirement set silently loses requirements under schedule pressure and leaves no record that it did. Once baselined, a change to a security requirement is a tracked change with an approver rather than an edit, which is what lets a later assessor establish that a control the design was supposed to satisfy was not quietly dropped during development.

#### Application Threat Modeling

- **Description:** Application Threat Modeling stands up the practice through which design weaknesses are found by reasoning about the architecture rather than by scanning code that has already committed to them. Select and document a modeling methodology, deploy the tooling that supports it, require a threat model as a condition of passing design review, and route every accepted finding into the development backlog as a tracked item. Grow the practice beyond the security team through trained champions embedded in development teams, so that design review does not stall waiting on a security engineer.
- **NIST Control Mapping:** SA-11(2) (partial), SA-15 (partial), SA-15(2) (partial), SA-15(8) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SA-11(2) is claimed partial and split by subject: the threat modeling half of the enhancement is satisfied here, and the vulnerability analysis half is carried by the Application domain's later testing capability, so both are tracked together before the enhancement can be treated as fully satisfied. SA-15(4) covered developer threat modeling in earlier revisions and is withdrawn in SP 800-53 Rev 5 with its content incorporated into SA-11(2), which is why the threat modeling claim is cited there rather than under the SA-15 family. What remains of SA-15 is cited separately by dimension: SA-15 partial for the documented methodology and the standards a completed model must meet, SA-15(2) partial for the modeling tooling and the tracked path from finding to backlog item, and SA-15(8) partial for the requirement that teams draw on the program's prior models rather than model each system from a blank page. Findings leave this outcome in two directions, as tracked backlog items owned by the development team and as inputs to Security Requirements Definition, which owns any resulting requirement change and the sign-off of the requirements baseline. Automated/AI-Assisted Threat Model Generation is narrower in applicability than the outcome as a whole, since an air-gapped program needs an accredited offline model to run it and may have none available; the outcome-level Deployment Type is the union across its activities, and the other five apply in every environment listed. Cyber-Physical System (OT/ICS) is included because trust boundary and data flow reasoning applies squarely to software that runs on or manages control systems, where a design weakness carries physical consequence.

##### Threat Modeling Methodology Standardization

- **Description:** Select one threat modeling methodology such as STRIDE or PASTA, document how it is applied and what a completed model must contain, and require teams to draw on the program's library of prior models rather than starting from a blank page.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries both the SA-15 (partial) mapping, for the documented process and the completeness standard a model must meet, and the SA-15(8) (partial) mapping, for the reuse requirement. Which methodology is chosen matters far less than that one is chosen and applied consistently, since models built under different methods cannot be compared to each other or reviewed against a common standard. The completeness standard is the substantive half of the deliverable: naming the trust boundaries, data flows, external entities, and assumptions a model must document is what keeps the design-review gate from being satisfied by a diagram with no analysis behind it.

##### Threat Modeling Tool Selection and Deployment

- **Description:** Evaluate and deploy the threat modeling tooling that supports the chosen methodology, including its model repository, and make it reachable from every environment in which design work is performed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The model repository is the part of the tooling decision with lasting consequence, because it is what makes prior models retrievable for the reuse the methodology requires and what lets an assessor see coverage across the application portfolio rather than one model at a time. This is Level 2 rather than Level 1 because the mandatory obligation is that threat models exist and are reviewed at the design gate, which a documented template can satisfy, while dedicated tooling makes the practice scale.

##### Threat Model Creation at Design-Review Gate

- **Description:** Make a completed, reviewed threat model a condition of passing the design review gate for every new application and for every change to an existing application's trust boundaries, authentication paths, or data flows.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the threat modeling half of the outcome's SA-11(2) (partial) mapping and is the one place the practice becomes non-optional. The gate is a design review conducted by people, not a pipeline check, which is why it carries no Automate discipline: the later Development and Continuous Integration capability owns the automated gates, and none of them can evaluate a design that has not been written down yet. Scoping the trigger to trust boundary, authentication, and data flow changes rather than to every change keeps the gate proportionate, since a change that touches none of those three does not alter the model's conclusions.

##### Automated/AI-Assisted Threat Model Generation

- **Description:** Generate draft threat models automatically from the program's architecture diagrams, data flow definitions, and design documents, and route each draft to a human reviewer for correction and acceptance before it is treated as the design's model.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The human acceptance step is what keeps this activity from undermining the gate it feeds: a generated draft is an input that saves a team the blank-page effort, never the reviewed model that Threat Model Creation at Design-Review Gate requires, and it does not satisfy SA-11(2) on its own. Generation quality is bounded by the quality of the architecture artifacts it reads, so a program whose design documentation is thin will see little benefit until that is fixed. Applicability is narrower than the outcome's Deployment Type suggests: an air-gapped program needs an accredited model hosted inside the enclave, and where none is available this activity is deferred while the outcome's other activities proceed unaffected.

##### Threat-Model-Finding-to-Backlog Conversion

- **Description:** Convert every accepted threat model finding into a tracked backlog item carrying an owner, a severity, and a remediation target date, rather than leaving it recorded only inside the model.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the tracking dimension of the outcome's SA-15(2) (partial) mapping and is what separates threat modeling as a practice from threat modeling as an exercise, since an unconverted finding is indistinguishable from a finding nobody had. Findings that call for a change in what the application must do, rather than in how it is built, are also routed to Security Requirements Definition, where they are reconciled against the requirements baseline through Requirements Validation Against Threat Model.

##### Security Champion Program for Threat Modeling

- **Description:** Train and designate a security champion on each development team to facilitate threat modeling sessions and perform first-pass model review, escalating to security engineering only the cases the champion is not equipped to judge.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The program exists to make the design-review gate survivable at scale, since a security engineering team small enough to be affordable cannot sit in every design review a multi-team program holds, and a gate that cannot be staffed is a gate that gets waived. Escalation criteria are the part to get right: the champion's authority should stop at designs introducing new trust boundaries, new external interfaces, or new handling of the program's most sensitive data, which stay with security engineering. Champion designation is a defined role with allocated time rather than a title added to an existing workload, and the role-based training that qualifies a champion is delivered through the Manage pillar's training program rather than duplicated here.

### Development and Continuous Integration

Development and Continuous Integration is where the design decisions of the preceding stage become conditions that every commit and every build has to satisfy. Its outcomes install the scanning, gating, signing, and attestation machinery inside the pipeline so that a flaw, an embedded secret, a vulnerable dependency, or an unhardened image is caught while the artifact is still being assembled rather than after it is fielded. The capability also hardens the pipeline itself, on the reasoning that a build system an adversary can reach compromises every artifact it produces no matter how carefully the source was reviewed.

#### IDE Security Tools

- **Description:** IDE Security Tools puts static analysis in front of the developer at the moment code is written, where a flaw costs minutes to fix instead of a pipeline cycle. Select and roll out the security plugins that cover the program's supported development environments, deploy the assistant that flags vulnerable patterns inline and proposes a correction alongside each flag, and define how a developer dispositions a finding without leaving the editor. Treat what this layer catches as a reduction in what reaches the pipeline rather than as a substitute for the authoritative scan SAST performs.
- **NIST Control Mapping:** SA-11(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Endpoint/Workstation
- **Security Impact:** Moderate
- **Supplemental Guidance:** SA-11(1) is claimed partial and split by execution point with SAST, which owns the pipeline-integrated half: the analysis performed here shortens the developer's feedback loop, while the reproducible, retained results the enhancement's documentation obligation depends on are produced by the pipeline scan, and the two are tracked together before the enhancement is satisfied. Findings raised in the editor are advisory by design, because an analysis a developer can dismiss without record cannot carry an assessment obligation. AI-Powered Code Security Assistant Deployment is narrower in applicability than the outcome as a whole, since an assistant backed by a vendor-hosted model has no path into an isolated enclave without an accredited in-enclave deployment, and the outcome-level Deployment Type is the union across its activities. Cyber-Physical System (OT/ICS) is excluded from Deployment Type here and throughout this capability: control-system firmware and control logic are not typically delivered through a conventional CI pipeline, so the tooling this capability specifies has no delivery path to instrument, and where a program does build control-system software through this pipeline it is treated as ordinary application source rather than as a separate deployment type.

##### IDE Plugin/Tool Selection and Rollout

- **Description:** Evaluate the security plugins available for the program's supported development environments, select the set that covers the languages and frameworks actually in use, and distribute them through the managed workstation configuration developers already receive.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Distribution through managed configuration rather than developer self-installation is what makes coverage measurable, since an optional plugin installed by part of a team produces an analysis surface nobody can characterize. Language and framework coverage is the selection criterion that outweighs the rest, because a plugin blind to the program's primary language contributes nothing regardless of how it rates on other grounds.

##### AI-Powered Code Security Assistant Deployment

- **Description:** Deploy the AI-assisted code security assistant into the developer's editor so that vulnerable patterns are flagged inline as code is typed and a candidate remediation is offered with each flag.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** A suggested remediation is a draft the developer stays accountable for, and accepting one without understanding it trades an unreviewed flaw for an unreviewed fix. Applicability is narrower than the outcome's Deployment Type suggests: an assistant backed by a vendor-hosted model cannot reach an air-gapped enclave, so a program operating there either stands up an accredited in-enclave deployment or defers this activity while the outcome's others proceed. It is Level 3 because the mandatory static analysis obligation is met in the pipeline by SAST.

##### Developer Real-Time Finding Triage Workflow

- **Description:** Define how a developer confirms, fixes, or dismisses an inline finding, and require that every dismissal be recorded with a stated reason rather than silently cleared from the editor.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Recorded dismissals are what make the ruleset improvable, because a rule dismissed by every developer who encounters it is a false-positive source that belongs in SAST's tuning baseline instead of in front of the next developer. The workflow deliberately stops at disposition and does not create a tracked remediation item, since a finding significant enough to track will surface again in the pipeline scan that does carry a gate.

#### SAST

- **Description:** SAST is the authoritative static analysis of the program's source, run inside the pipeline where its results are reproducible and its verdict can stop a build. Integrate the scanner into the CI workflow so that every commit and merge request is analyzed, tune the ruleset against the program's languages and frameworks until the output is credible enough to act on, and set the severity thresholds at which a build fails rather than warns. The retained results this outcome produces are the documented static code analysis the program's developer testing obligations rest on.
- **NIST Control Mapping:** SA-11(1) (partial), SA-15(7) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SA-11(1) is claimed partial as the pipeline-integrated half of the split with IDE Security Tools: this outcome produces the reproducible, retained results the enhancement's documentation obligation depends on, and the two are tracked jointly. SA-15(7) is claimed partial for the automated vulnerability analysis the scanner performs against each build and the outputs it delivers to the program, with the exploitation-potential judgment the enhancement also names carried in part by Rule/Ruleset Tuning and False-Positive Baseline and in part by the remediation workflows the Testing and Continuous Delivery capability owns. Tuning precedes gating for a practical reason: a threshold enforced against an untuned ruleset teaches developers that the gate is noise, and a gate developers learn to route around has negative value. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### SAST Tool Integration Into CI Pipeline

- **Description:** Wire the static analysis scanner into the CI workflow so that it runs automatically against every commit and merge request, publishing its findings to the pipeline result the developer already reads.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-11(1) and SA-15(7) (partial) mappings, since the scan the pipeline runs is what produces the documented analysis both citations rest on. Publishing findings into the pipeline result rather than a separate console is a deliberate choice: a finding a developer has to log into another tool to see is a finding that waits until someone else notices it.

##### Rule/Ruleset Tuning and False-Positive Baseline

- **Description:** Tune the scanner's ruleset to the program's languages, frameworks, and coding patterns, and record each confirmed false positive in a reviewed baseline so that it is suppressed with justification rather than ignored by habit.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A suppression baseline is a security artifact and needs the same review discipline as a waiver, because a suppression added to unblock a release and never revisited is how a real finding disappears permanently. It is not tagged Automate because tuning a ruleset and adjudicating false positives is analytic judgment applied to the tool's output rather than a check the tool performs. The quarterly cadence keeps the baseline aligned with the codebase as frameworks and patterns change, with off-cycle revision expected whenever the scanner's rule content is updated.

##### Build-Gate Threshold Enforcement

- **Description:** Set the finding severity and count at which the pipeline fails the build rather than warning, and enforce that threshold automatically so a build carrying findings above it cannot produce a promotable artifact.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The threshold is a documented risk decision the PMO ISSE owns, not a tool default, and it should be recorded alongside the program's other gate criteria so an assessor can see what the pipeline was configured to allow through. Tightening the threshold over time is expected: a program that gates on critical findings at the outset and never lowers the bar has converted a maturing control into a fixed one. It is tagged Automate because the gate blocks the build without a human deciding each time, which is the enforcement step tuning alone does not provide.

#### Secret Scanning

- **Description:** Secret Scanning keeps credentials out of the program's source at three separate points: before a commit is created, when the pipeline evaluates it, and retroactively across everything already committed. Deploy the scanner into the CI workflow so that no merge carries a detected secret forward, sweep the full repository history and drive every historical exposure to rotation, and enforce pre-commit hooks so that the most common exposures never reach the server at all. Treat a detected secret as compromised from the moment it was written, because history rewriting removes the record and not the exposure.
- **NIST Control Mapping:** IA-5(7) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** IA-5(7) is claimed partial for the prevention-at-source dimension: this outcome stops an unencrypted static authenticator from entering the codebase and removes the ones already there, joining the group the Identity domain already tracks jointly against this enhancement, where Secrets and Credentials Detection owns standing detection across code and non-code surfaces, Secrets and Credentials Protection owns the vaulted destination, and Native/Local Credential Elimination (Cloud Workload Identities) owns removing the need for the credential at all. The overlap with Agentless Scanning is deliberate and divided by function rather than by surface: that activity is a continuous safety net across repositories, while this outcome is the developer-workflow gate that refuses the commit and the build. SA-11(1) is not re-claimed here even though a secret in source is a common flaw a static analyzer detects, because the static code analysis obligation is owned by SAST and this outcome's obligation is the authenticator requirement instead. Rotation of a discovered secret is executed through the Identity domain's vault and rotation machinery rather than reimplemented here. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Secret Scanning Tool Integration Into CI Pipeline

- **Description:** Integrate the secret scanner into the CI workflow so that every commit and merge request is inspected for credentials, keys, tokens, and connection strings before the change can be merged.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping at the point where it is enforceable, since the pipeline can refuse the merge in a way a pre-commit hook running on a developer's own machine cannot. Detection patterns need to cover the program's own credential formats and not only the vendor-recognized ones, because an internally issued token that matches no published pattern is exactly the secret that survives a default configuration.

##### Historical Repository Scan and Remediation

- **Description:** Sweep the full commit history of every program repository for secrets committed before scanning was in place, and drive each confirmed exposure to rotation and revocation rather than to deletion from history alone.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Rewriting history is remediation theater on its own: a clone taken before the rewrite still holds the secret, and so does any mirror, fork, or backup, which is why rotation through the Identity domain's secrets machinery is the remediating action and history cleanup is optional hygiene on top of it. It is tagged Automate for the tool-driven sweep across the full history, which replaces a manual review no team would ever complete, and it is one-time because the backfill runs once per repository with the CI integration covering everything committed afterward.

##### Pre-Commit Hook Enforcement

- **Description:** Distribute and enforce pre-commit hooks that scan staged changes on the developer's workstation and refuse the commit when a credential pattern matches, so the most common exposures never reach the server.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A pre-commit hook is a convenience control and not a boundary, because a developer can bypass it and any hook distribution mechanism depends on the workstation honoring it, which is why the mandatory obligation sits with the pipeline integration and this activity is Level 2. Its value is that it prevents the exposure rather than detecting it, sparing the rotation that a secret reaching the server always requires.

#### Container Scanning (pre-deploy; complements endpoint pillar configuration compliance scanning)

- **Description:** Container Scanning examines each image the pipeline builds for known-vulnerable operating system packages and application libraries before the image is ever pushed or deployed. Integrate the image scanner into the build so that every layer of every image is analyzed against current vulnerability data, and set the severity thresholds at which the build fails or the push to the trusted registry is refused. This is the pre-deploy half of container vulnerability management, complementing the runtime posture that Device and Infrastructure's compliance scanning and workload protection maintain once the image is running.
- **NIST Control Mapping:** RA-5 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** RA-5 is claimed partial for the pre-deployment container image scanning surface specifically, an independent slice alongside Endpoint Detection's Vulnerability Scanning, which covers live endpoints and compute hosts, and Vulnerability and Patch Management (Endpoint Policy Orchestration), which owns risk-based prioritization; this outcome is the claimant that Container/Workload Runtime Protection (CWPP) names when it defers pre-deployment image vulnerability scanning to the Application domain. The base control is cited because RA-5's enhancements address update cadence, breadth and depth, privileged scanning access, and trend analysis rather than the pre-deployment scanning surface this outcome establishes. Air-Gapped/Isolated is retained because the scanner runs inside the enclave against locally mirrored vulnerability data, which makes feed currency the operational constraint rather than applicability, and a program in that posture should document the mirror's refresh cadence alongside its thresholds. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Container Image Vulnerability Scanning Integration

- **Description:** Integrate the container image scanner into the build so that every image and every layer it inherits is analyzed against current vulnerability data as part of producing the image, not as a separate step afterward.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. Scanning inherited layers rather than only the application layer is what makes the result meaningful, since most of an image's vulnerable surface arrives from the base image the program did not write, which is the same surface Base Image Lineage Report tracks over time.

##### Scan-Gate Threshold Enforcement

- **Description:** Define the vulnerability severity and count at which an image is refused, and enforce that threshold automatically so a failing image neither completes its build nor reaches the trusted registry.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Blocking the push to the trusted registry matters more than failing the build, because the registry is what downstream deployment draws from and an image that never lands there cannot be deployed by mistake. Where a vulnerability has no available fix, the exception belongs in the waiver record that Hardening Exception and Waiver Tracking maintains rather than in a lowered threshold, so that the gate stays a statement of the program's standard rather than of its current worst image.

#### Malware Scanning

- **Description:** Malware Scanning inspects the artifacts and third-party packages the pipeline is about to ship for malicious code, catching a poisoned dependency or a trojanized binary before it becomes part of a deliverable. Integrate anti-malware scanning of build artifacts and fetched dependencies into the pipeline, and define what happens when something is found: the artifact quarantined, its push to the trusted registry refused, and the security organization notified. This is build-time inspection of what is about to run, separate from the on-host and runtime engines Device and Infrastructure operates against what is already running.
- **NIST Control Mapping:** SI-3 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SI-3 is claimed partial as the build-time slice of the program's malicious code protection, joining the five runtime slices Endpoint Protection already holds across its anti-malware, ransomware, network, web, and container workload activities; the base control is cited for the same reason those activities cite it, none of SI-3's Rev 5 enhancements describing artifact and dependency scanning more precisely than the base control's malicious-code-protection intent. The distinction from those runtime slices is the object scanned: this outcome inspects the artifact the pipeline produced and the packages it pulled in, which no on-host engine has seen yet because nothing has executed them. Detection here is treated as a supply chain event and not only as a build failure, since a malicious package that reached this build reached every other consumer of the same package. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Artifact/Dependency Malware Scanning Integration

- **Description:** Integrate anti-malware scanning into the pipeline so that every build artifact and every externally fetched dependency is scanned before the artifact is published or the dependency is cached for reuse.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-3 (partial) mapping. Scanning the dependency at fetch rather than only the finished artifact matters because a malicious install script executes during the build itself, on the build runner, long before there is an artifact to inspect, which is part of why Ephemeral/Isolated Build Environments treats the runner as untrusted after every job.

##### Quarantine and Alerting Workflow

- **Description:** Move any artifact or package flagged as malicious into an isolated quarantine location, fail the build that produced or consumed it and refuse its push to the trusted registry, and alert the security organization with the artifact, its source, and the build that pulled it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the response dimension of the outcome's SI-3 (partial) mapping, since SI-3 requires action on detection and not detection alone. Blocking the push to the trusted registry matters as much as failing the build, because the registry is what downstream deployment draws from and an artifact that never lands there cannot be deployed by mistake, the same enforcement Container Scanning's Scan-Gate Threshold Enforcement applies to vulnerability findings. Quarantine rather than deletion preserves the sample the incident response process needs to determine what else consumed the same package, and the alert is routed into the Operate pillar's incident handling rather than resolved inside the pipeline, because a malicious dependency in the build system is an incident and not a failed test. It is tagged Automate for the automatic isolation and notification that follow detection without a human deciding each time; the disposition that follows is human work owned by the incident process.

#### Dependency Review

- **Description:** Dependency Review evaluates each third-party component at the moment a developer proposes adding or upgrading it, when substituting a different version still costs nothing. Run automated review against every pull request that changes a dependency manifest, surfacing known-vulnerable versions, and enforce the program's policy on which licenses and which component provenance are acceptable. The decision this outcome makes is whether a component is allowed in at all, distinct from the composition record SBOM Generation and Enrichment produces once it is.
- **NIST Control Mapping:** RA-5 (partial), SR-3 (partial), SR-5(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SR-5(2) is the closest fit in the catalog and is claimed partial because assessing a component before it is selected, accepted, or updated is exactly what a pull-request-level dependency review performs, scoped here to software components rather than to the full range of systems and services the enhancement covers. SR-3 is claimed partial for the acceptance policy and process this outcome enforces on incoming components, one of several supply chain slices in this capability alongside Vendor SBOM Intake's supplier-manifest process. RA-5 is claimed partial for the identification of known-vulnerable dependency versions at review time, a distinct surface from the container image scanning Container Scanning (pre-deploy; complements endpoint pillar configuration compliance scanning) performs and from the live-host scanning Endpoint Detection performs. Provenance policy here is a gate condition and not a provenance record: what a component's declared origin has to satisfy is decided in this outcome, while documenting the provenance of what was actually built is owned by SBOM Generation and Enrichment and Build Provenance and Attestation (SLSA). Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Automated Dependency Review Integration

- **Description:** Integrate automated dependency review into the pull request workflow so that any change to a dependency manifest is analyzed and its findings posted to the review before a human approves the merge.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-5 and SR-5(2) (partial) mappings, performing the pre-acceptance assessment at the one moment the reviewer is already looking at the change. Reviewing the transitive graph rather than only the directly declared dependency is what gives the check its value, since the component a developer adds is rarely the one that carries the vulnerability.

##### License and Provenance Policy Enforcement

- **Description:** Define which software licenses the program accepts and what origin, publisher, and repository evidence a component must carry to be admissible, and document the policy the review gate evaluates each dependency against.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-3 (partial) mapping, establishing the acceptance criteria the automated review then applies. It is not tagged Automate because the deliverable is the policy decision itself, following the same separation the framework draws elsewhere between defining compliance criteria and the tool-driven evaluation of them; enforcement runs through the sibling integration activity. License policy is a legal and mission-suitability judgment made with program counsel rather than a security determination the PMO ISSE makes alone, which is why the cadence follows an annual review rather than a technical trigger.

#### Adversarial Code Review

- **Description:** Adversarial Code Review applies human judgment to the changes no scanner will reason about correctly, reading high-risk code the way an attacker would rather than checking it against a rule set. Define the review process and who performs it, establish objective criteria for which changes qualify as high-risk enough to require it, and track every finding through to a verified fix. The review itself is the manual counterpart to the automated analysis the rest of this capability performs, and it exists because authorization logic, cryptographic use, and trust boundary handling fail in ways that pattern matching does not detect.
- **NIST Control Mapping:** SA-11(4) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SA-11(4) is claimed full because this outcome supplies every element the enhancement requires: a documented manual code review process, the specified techniques the reviewers apply, and the defined body of code subject to review, which High-Risk Change Identification Criteria establishes. No other outcome in the framework contributes to the manual code review obligation, so the claim is not split. The three human activities are deliberately not tagged Automate, consistent with the framework's exclusion of human-led adversarial work such as penetration testing and red teaming from that discipline, and the enhancement's manual review obligation rests on those three alone: AI-Assisted Adversarial Analysis Generation is tagged Automate and carries no independent control citation, because an analysis a model produced is not a manual review however good it is. No tooling substitution should be read into the outcome, since tools may assemble the diff, the context, and even a first pass at the reasoning, but the judgment is the deliverable. Scoping is what makes the practice affordable, since a program that adversarially reviews everything reviews nothing carefully. AI-Assisted Adversarial Analysis Generation is narrower in applicability than the outcome as a whole, since submitting program source to a model requires an accredited in-enclave deployment in an isolated environment and may be constrained by the program's data handling rules in any environment; the outcome-level Deployment Type is the union across its activities, and the other three apply everywhere it lists. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Adversarial/Red-Team Code Review Process Definition

- **Description:** Document how an adversarial code review is conducted, who is qualified to perform it, what the reviewer is expected to attempt against the change, and what a completed review must record.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the documented-process dimension of the outcome's SA-11(4) (full) mapping. Reviewer independence from the change's author is the structural requirement worth stating explicitly, because a developer reviewing an adversarial case against their own design tests the same assumptions that produced it. The record a review produces should state what was attempted and found sound as well as what failed, since a review that documents only findings cannot later demonstrate coverage.

##### High-Risk Change Identification Criteria

- **Description:** Establish objective, checkable criteria for which changes require adversarial review, naming the code paths, data classes, and design surfaces that qualify, and document them alongside the review process.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity defines the specified code the outcome's SA-11(4) (full) mapping applies to, and its quality determines whether the practice is a control or a formality. Authentication and authorization logic, cryptographic operations, deserialization and parsing of untrusted input, changes that cross a trust boundary the threat model names, and anything touching the program's most sensitive data classes are the durable qualifying categories; the criteria should be checkable from the change itself rather than requiring a judgment call about whether the reviewer has time. Criteria are revisited annually and whenever a threat model revision introduces a new trust boundary.

##### AI-Assisted Adversarial Analysis Generation

- **Description:** Run an AI agent across each change that meets the high-risk criteria to produce a written adversarial analysis of the complete change set, and deliver that analysis to the human reviewer as preparatory input rather than as the review itself.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries no independent control citation, since the outcome's SA-11(4) (full) claim rests on the three human activities and a generated analysis strengthens the review's quality without being a manual review. It differs from AI-Powered Code Security Assistant Deployment (IDE Security Tools) in scope and timing rather than in technology: that assistant reacts to a single edit as it is typed, while this agent reasons across a complete change set with the threat model and the surrounding architecture as context, which is the analysis a per-edit assistant is structurally unable to produce. The failure mode to design against is a reviewer who reads the generated analysis and signs, so the review record should capture what the reviewer attempted independently, and a review whose findings are entirely the agent's has not been performed. Its value is coverage more than depth: because the marginal cost per change is near zero, the program can extend adversarial attention to changes falling below the human review threshold without lengthening the reviewer queue, which is the same staffing argument Security Champion Program for Threat Modeling rests on. Applicability is narrower than the outcome's Deployment Type suggests, since submitting program source to a model requires an accredited in-enclave deployment in an air-gapped environment and may be limited by the program's data handling rules regardless of environment; where neither condition can be met the activity is deferred while the outcome's other three proceed unaffected. It is Level 3 because the mandatory manual review obligation is fully met without it.

##### Findings Tracking and Remediation

- **Description:** Convert every accepted adversarial review finding into a tracked item with an owner, a severity, and a target date, and verify the fix by re-review rather than closing the item on the developer's assertion.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the flaw-tracking dimension of the outcome's SA-11(4) (full) mapping and mirrors the conversion discipline Threat-Model-Finding-to-Backlog Conversion applies in the Planning, Requirements, and Design capability, for the same reason: a finding that lives only in a review document is indistinguishable from a finding nobody had. Re-review closure is what distinguishes this from ordinary defect tracking, because an adversarial finding is usually a reasoning error and a plausible-looking fix can leave the underlying assumption intact.

#### SBOM Generation and Enrichment

- **Description:** SBOM Generation and Enrichment produces the authoritative record of what the program's own software is actually made of, emitted by the build that assembled it rather than reconstructed afterward. Generate a machine-readable bill of materials for every build in a standard format, correlate its component list against vulnerability and license data so the record answers questions rather than merely listing names, and store and distribute it so downstream consumers and assessors can retrieve the SBOM for any given artifact. An SBOM generated anywhere other than the build that produced the artifact is an assertion about the software rather than a record of it.
- **NIST Control Mapping:** SR-4 (partial), SR-4(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SR-4 is claimed partial for documenting and maintaining the provenance of the software the program builds, one of three provenance slices in this capability alongside Base Image Lineage Report, which covers the inherited container base layers, and Build Provenance and Attestation (SLSA), which covers how the artifact was produced; the three are tracked together against the control. SR-4(1) is claimed partial for the unique identification of each component the bill of materials names, which is what allows a component in one artifact to be recognized as the same component in another. Vulnerability correlation performed during enrichment carries no independent RA-5 claim, since it queries the same vulnerability data the scanning outcomes already claim rather than establishing a scanning mechanism of its own. This is the produced side of the bill of materials pairing; the consumed side, covering software the program acquires rather than builds, is Vendor SBOM Intake. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Automated SBOM Generation in Build Pipeline

- **Description:** Emit a machine-readable bill of materials in a standard format as an output of every build, capturing the resolved component set and versions the build actually used rather than the ones the manifest declared.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-4 and SR-4(1) (partial) mappings. Resolved versions matter more than declared ones because a manifest that permits a version range describes a set of possible builds, while the SBOM has to describe the one that shipped. Format choice should follow whatever the program's consumers and the Government customer can ingest, since an SBOM in a format nobody downstream parses satisfies the letter of the requirement and none of its purpose.

##### SBOM Enrichment

- **Description:** Correlate each generated bill of materials against vulnerability and license data sources so that the record carries the known exposures and license obligations of its components rather than component names alone.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Enrichment is what converts the bill of materials from a compliance deliverable into an operational one, because the question a program actually asks of an SBOM is whether a newly published vulnerability affects anything it has fielded, and that question needs correlation rather than a component list. Re-correlating stored SBOMs as new vulnerability data is published is the part that carries lasting value, since a component judged clean at build time does not stay clean. It is Level 2 because the mandatory obligation is that an accurate bill of materials exists, which generation alone satisfies.

##### SBOM Storage and Distribution

- **Description:** Store every generated bill of materials in a retrievable repository keyed to the artifact it describes, and establish how it is distributed to the Government customer, downstream consumers, and assessors on request.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Keying the SBOM to the artifact digest rather than to a version string is what keeps the pairing reliable, since two builds of the same version can differ and the SBOM has to follow the bytes that were fielded. Retention needs to outlast the artifact's deployment, because the question an SBOM answers most often arrives after the software has been in the field for some time. It is not tagged Automate because the deliverable is the repository and distribution path itself rather than a check or gate that replaces manual review.

#### Vendor SBOM Intake

- **Description:** Vendor SBOM Intake handles the composition records for software the program integrates but does not build, where the supplier is the only party who knows what is inside. Establish the process by which a supplier bill of materials is requested, received, validated for format and completeness, and recorded against the product it describes, then correlate its declared components against vulnerability data so that a third-party product's exposure is visible on the same terms as the program's own. A vendor SBOM accepted without validation records the supplier's claim and nothing more.
- **NIST Control Mapping:** SR-3 (partial), SR-4(4) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** SR-4(4) is claimed partial because validating the internal composition of an acquired product against its supplier's declaration is precisely the pedigree analysis the enhancement describes, applied to the software the program integrates rather than to the software it writes. SR-3 is claimed partial for the intake process itself, the defined supply chain procedure by which composition data is obtained from and validated against a supplier, a distinct slice from the component acceptance policy Dependency Review holds under the same control. The vulnerability correlation this outcome performs carries no independent RA-5 claim, consistent with the treatment of enrichment under SBOM Generation and Enrichment, since it consumes vulnerability data rather than establishing a scanning mechanism. Contractual authority to require an SBOM from a supplier is established through the Manage pillar's third-party and supply chain governance rather than negotiated here; this outcome assumes that requirement exists and operates the intake behind it. Security Impact is Moderate rather than High because the record informs risk decisions about acquired software without itself preventing anything, and the program's compensating position is that acquired components still pass the same scanning gates as anything else it deploys. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Vendor SBOM Ingestion and Validation Process

- **Description:** Define and operate the process that receives a supplier bill of materials, validates its format and completeness against the program's acceptance criteria, and records it against the specific product version it describes.
- **Control Type:** Process
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-3 and SR-4(4) (partial) mappings. Completeness validation is the substantive check: an SBOM listing a supplier's top-level components without their transitive dependencies conceals exactly the layer where third-party risk usually sits, and it should be rejected rather than filed. It is tagged Automate for the tool-driven format and completeness validation that replaces manual inspection of a document format no reviewer can meaningfully read by eye, and it is event-driven because intake runs on delivery of a product or product update.

##### Vendor SBOM Vulnerability Correlation

- **Description:** Correlate the components a validated vendor bill of materials declares against vulnerability data, and route each material exposure to the program's risk process rather than treating it as a supplier-side concern.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** A vulnerability in an integrated product is the program's operational risk regardless of who has to write the patch, which is why correlation output goes to the program's risk process and produces a supplier action rather than stopping at the supplier's door. Correlation is re-run against stored vendor SBOMs as new vulnerability data is published, on the same reasoning that makes re-correlation the durable half of the program's own SBOM enrichment. It is tagged Automate for the tool-driven correlation across component lists no analyst could maintain manually.

#### Image Signing

- **Description:** Image Signing binds each container image the pipeline produces to a cryptographic signature, so that what runs in the environment can be proven to be what the program's own build system created. Stand up the signing keys and infrastructure, sign every image automatically as a build step rather than as a manual release action, and refuse to admit an unsigned or invalidly signed image at deployment. Signing without verification is a record nobody checks, which is why the enforcement half belongs to this outcome and not to a later stage.
- **NIST Control Mapping:** CM-14 (partial), SI-7(15) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** CM-14 is claimed partial for container images specifically, preventing the deployment of an image that has not been signed with a key the program recognizes; the remaining CM-14 scope for this capability, covering pipeline definitions, is held by Signed/Verified Pipeline Definitions, and the two are tracked together. SI-7(15) is claimed partial because the deploy-time check authenticates a software component cryptographically before it is installed, which is the enhancement's mechanism, scoped to the container form factor; it is deliberately kept distinct from the SI-7 base claim Endpoint Protection's Tamper Protection holds for agent self-protection and from the SI-7(1), SI-7(9), and SI-7(10) claims Endpoint Detection holds for file and boot integrity. The signing keys themselves are issued and protected through the Data domain's key management and the KMP rather than provisioned independently here, following the same deferral the Identity domain applies to certificate issuance. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Signing Key Management and Infrastructure

- **Description:** Establish the signing identity, key protection, and transparency or attestation storage the image signing scheme depends on, drawing the keys and their protection from the program's key management infrastructure and documenting the arrangement in the KMP.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** A signing key reachable by the same automation that builds the image reduces the signature to a statement that the build system ran, which is why the key needs protection independent of the pipeline that uses it and short-lived or workload-bound signing identities are preferred over a long-lived key held in CI configuration. Key revocation and rotation planning belongs here and not after an incident, because a compromised signing key invalidates the trust in every artifact signed with it and the program needs a rebuilt-and-resigned path defined in advance.

##### Automated Image Signing in Build Pipeline

- **Description:** Sign every image as an automatic step of the build that produced it, recording the signature and its attestation alongside the image in the trusted registry.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Signing inside the build rather than at a release step is what makes the signature meaningful, because a signature applied later attests to whatever was handed to the signer instead of to what the build produced.

##### Signature Verification Enforcement at Deploy

- **Description:** Configure the deployment path to verify each image's signature against the program's recognized keys and to refuse any image whose signature is absent, invalid, or signed by an unrecognized identity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-14 and SI-7(15) (partial) mappings, since both citations turn on refusing an unverified component rather than on producing the signature. Enforcement is exercised through the same admission and policy engine Policy-as-Code Evaluation deploys, so the verification rule is expressed and version controlled like every other admission policy rather than configured as a one-off.

#### Base Image Lineage Report

- **Description:** Base Image Lineage Report keeps a standing record of which base images the program's containers were built from and how far each has fallen behind its upstream. Capture the base image identity and digest at build time for every image produced, and report the resulting lineage so that an aging, end-of-life, or unpatched base can be found across the portfolio and its consumers alerted before the drift becomes a fielded exposure. Most of a container's vulnerable surface is inherited rather than written, which is what makes lineage worth tracking separately from the image's own scan results.
- **NIST Control Mapping:** SR-4 (partial), SR-4(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** SR-4 is claimed partial for the provenance of the inherited container layers, the slice tracked jointly with SBOM Generation and Enrichment, which covers the components the program assembles, and Build Provenance and Attestation (SLSA), which covers how the build itself was performed. SR-4(2) is claimed partial because recording each base image's unique digest and following it through successive derived images is the tracking and tracing the enhancement describes, applied to the container layer chain. SI-2 is deliberately not claimed for the staleness alerting: the framework scopes the flaw remediation obligation to the two-way claim Endpoint Protection's Patching and Updates and Vulnerability and Patch Management (Endpoint Policy Orchestration) hold, and this outcome supplies a signal into that process rather than a third slice of it. Security Impact is Moderate because the lineage record informs and accelerates remediation without blocking anything itself, and the blocking function is held by Container Scanning (pre-deploy; complements endpoint pillar configuration compliance scanning). Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Base Image Provenance Tracking

- **Description:** Record the identity, digest, and source registry of every base image each build inherits from, and store that lineage against the produced image so the chain can be resolved later without rebuilding.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-4 and SR-4(2) (partial) mappings. Recording the digest rather than the tag is the whole of the control's value, because a mutable tag resolves to different content over time and a lineage record built on tags cannot answer which base a fielded image actually contains. The authoritative base images this tracking resolves back to are the ones Container Golden Images maintains in Device and Infrastructure's Baseline Configuration Standards, so a lineage entry pointing outside that set is itself a finding. It is tagged Automate for the pipeline-integrated capture that replaces any expectation of developers recording it by hand.

##### Lineage Reporting and Staleness Alerting

- **Description:** Report base image lineage across the program's image portfolio and alert the owning teams when a base image has been superseded, has passed its end-of-life date, or has exceeded the program's defined age threshold.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The age threshold at which a base image is called stale is a documented program decision rather than a tool default, and it should be recorded with the program's other pipeline gate criteria so an assessor can see what the program considers current. Alerting the consuming teams rather than only the platform team is what makes the report actionable, since the rebuild that resolves staleness happens in each consuming application's pipeline. It is tagged Automate for the tool-driven evaluation and notification rather than Visualize, because the deliverable is a generated lineage record and an alert rather than a dashboard view.

#### IaC Scanning

- **Description:** IaC Scanning evaluates infrastructure-as-code templates for insecure settings while the infrastructure is still a text file, before a misconfiguration becomes a provisioned resource with data in it. Integrate the template scanner into the CI workflow so that every change to infrastructure code is checked, and tune the policy rules and misconfiguration baseline so the findings reflect the program's own approved configuration rather than a generic default. What this outcome checks is the declared intent; the runtime state of the resources that intent produces is watched by Device and Infrastructure's baselines and drift detection.
- **NIST Control Mapping:** CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-6(1) is claimed partial for the automated verification of configuration settings performed before those settings are applied, an independent pre-deployment slice distinct from the four-way compute, storage, and platform-service joint claim in Baseline Configuration Standards, from Endpoint Compliance's end-user-device claim, and from Network Centralization and Standardization's network-infrastructure claim, all of which verify configuration on resources that already exist. The settings this scan measures against are the ones those baseline outcomes define, so the rules encode the program's approved baseline rather than restating it: a divergence between the two is a defect in this outcome, not a competing standard. CM-3(2) is deliberately not claimed, since the framework scopes that enhancement to Asset Lifecycle Change Control's full claim over change testing and validation for provisioned assets, and this outcome checks a proposed template rather than validating an implemented change. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### IaC Scanning Tool Integration Into CI Pipeline

- **Description:** Integrate the infrastructure-as-code scanner into the CI workflow so that every change to a template is evaluated against the policy rule set before the change can be merged or applied.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. Scanning the rendered plan in addition to the source template is what catches the misconfiguration that only appears once variables, modules, and defaults resolve, which is where template scanning most often produces a false sense of coverage.

##### Policy Rule Tuning and Misconfiguration Baseline

- **Description:** Tune the scanner's policy rules to the program's approved baseline configurations, and record each accepted deviation in a reviewed misconfiguration baseline so that a suppression carries a justification and an owner.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Tuning here means aligning the rules to the baselines Baseline Configuration Standards already publishes rather than inventing a second, pipeline-local definition of a secure configuration, since two authorities on the same setting guarantee that one of them is wrong. It is not tagged Automate because rule tuning and deviation adjudication are judgment applied to the tool's output, following the same separation the framework draws between defining compliance criteria and evaluating them. The quarterly cadence keeps rules current as cloud provider services and the baselines themselves change.

#### Container Hardening Verification

- **Description:** Container Hardening Verification checks each image and its declared runtime configuration against the program's hardening benchmark before the image is allowed to ship. Integrate benchmark checks into the pipeline so that privileged execution, root users, writable filesystems, missing resource limits, and the rest of the benchmark's criteria are evaluated on every build, and maintain the record of any deviation the program has formally accepted. The benchmark this outcome verifies against is the orchestration and image baseline Device and Infrastructure defines, which owns the cluster's running configuration while this outcome owns the pre-ship check.
- **NIST Control Mapping:** CM-6 (partial), CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** The claim is split across the two citations rather than resting on the enhancement alone: CM-6(1) is claimed partial for the automated verification of configuration settings the benchmark check performs, and CM-6 is claimed partial for the base control's requirement that deviations from established configuration settings be identified, documented, and approved, which Hardening Exception and Waiver Tracking supplies. This is an independent pre-deployment slice of both, distinct from the container baseline definitions Container Golden Images and Container Orchestration Secure Baselines hold under CM-2 and CM-7 and from the runtime compliance verification Endpoint Policy Orchestration performs. The benchmark itself is adopted rather than authored here: the program selects a recognized container and orchestration benchmark and reconciles it with the baselines Device and Infrastructure publishes, and this outcome verifies conformance to the result. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### CIS/Benchmark Hardening Check Integration

- **Description:** Integrate the container and orchestration benchmark checks into the pipeline so that every image and its declared runtime configuration are evaluated against the adopted benchmark as part of the build.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. Checking the declared runtime configuration alongside the image is what gives the verification reach, since privilege escalation, host mounts, and capability grants are properties of how the container is asked to run rather than of what is inside it.

##### Hardening Exception and Waiver Tracking

- **Description:** Record every accepted deviation from the hardening benchmark with its justification, approving authority, compensating control, and expiration, and re-review each waiver when it expires rather than letting it stand indefinitely.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) mapping, supplying the identification, documentation, and approval of deviations the base control requires. An expiration date is what separates a waiver from a silent baseline change, because a deviation accepted once and never revisited becomes the program's real configuration standard without anyone deciding that it should. The same waiver record is the right home for a vulnerability the program has accepted because no fix exists, so that Scan-Gate Threshold Enforcement's thresholds continue to describe the program's standard rather than being relaxed to accommodate one image.

#### Network Policy Verification

- **Description:** Network Policy Verification confirms that the network policy shipping with a workload actually denies by default and matches what was approved, checked before the workload is admitted rather than discovered from flow logs afterward. Validate that every workload's declared policy denies unmatched traffic and permits only the flows the approved communication baseline authorizes, and detect where a proposed policy has drifted from that baseline while the change is still a reviewable diff. Enforcement of these policies at runtime stays with Network and Environment's micro segmentation; this outcome is the pre-deploy check that the policy being enforced is the right one.
- **NIST Control Mapping:** AC-4 (partial), SC-7(5) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Network Infrastructure, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** AC-4 and SC-7(5) are each claimed partial as a third independent, pre-deployment slice, following the pattern the framework already established when IT/OT Zone and Conduit Segmentation took an independent claim on both controls alongside Network Micro Segmentation: the earlier claimants enforce approved flows and deny-by-default at runtime for the IT and OT estates respectively, while this outcome verifies before admission that the policy about to be enforced carries that posture and matches the authorized flows. The approved-flow baseline this verification measures against is the one Communication Requirements Mapping produces, so this outcome consumes that definition rather than maintaining a second one, and a workload whose declared policy is not derivable from that baseline is a finding here. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools, and OT conduit policy remains the province of IT/OT Zone and Conduit Segmentation regardless.

##### Default-Deny Network Policy Validation

- **Description:** Validate that every workload ships with a network policy that denies unmatched ingress and egress by default and permits only the flows the approved communication baseline authorizes, failing the pipeline when no policy is present at all.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-4 and SC-7(5) (partial) mappings at the pre-deployment point. Treating a missing policy as a failure rather than as nothing to check is the case worth being explicit about, because most orchestration platforms default to permitting all traffic when no policy is attached, so silence is the most permissive configuration available.

##### Policy Drift Detection Pre-Deploy

- **Description:** Compare each proposed network policy against the approved communication baseline and surface every added, broadened, or removed rule in the change review so that a widened flow is an explicit decision rather than an unnoticed edit.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Presenting the diff to a reviewer rather than blocking on it is the deliberate design, since a legitimate new flow and an over-permissive one look identical to a rule engine and differ only in whether the communication baseline was updated to authorize it. Where the diff shows a flow the baseline does not cover, the correction is to update the baseline through Communication Requirements Mapping, not to approve the policy and leave the two out of agreement. It is Level 2 because the mandatory obligation is met by the default-deny validation, while drift detection keeps the deployed policy set converging on the approved model over time.

#### Pre-Merge Sensitive Repo File Change Detection

- **Description:** Pre-Merge Sensitive Repo File Change Detection watches the small set of files whose modification changes what the pipeline itself enforces, rather than what the application does. Define the paths that qualify as sensitive, including pipeline definitions, infrastructure code, admission policy, dependency manifests, and security configuration, detect any pull request that touches them, and route those changes for security review before the merge completes. A change that quietly weakens a gate is worth more to an adversary than a vulnerability in the application the gate protects.
- **NIST Control Mapping:** CM-3(1) (partial), CM-3(4) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute
- **Security Impact:** High
- **Supplemental Guidance:** CM-3(1) is claimed partial for the automated mechanism that documents a proposed change to a security-relevant configuration item, notifies the approval authority, and holds the change until the review is complete, scoped to the repository surface rather than to the full change control process; the change control process itself for provisioned assets remains Asset Lifecycle Change Control's CM-3 (full) claim, which this outcome supplies a repository-level detection path into rather than competing with. CM-3(4) is claimed partial because routing sensitive-path changes to security personnel for review before merge places a security representative in the change decision, which is the enhancement's intent applied to the code review gate instead of a convened change control board. The sensitive path list is the deliverable that determines whether the outcome works, and it is deliberately kept short: a list broad enough to catch most merges retrains reviewers to approve without reading. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Sensitive File/Path Change Detection Rules

- **Description:** Define the repository paths whose modification requires security review, and configure the pull request checks that detect and flag any change touching them before the merge is permitted.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the detection dimension of the outcome's CM-3(1) (partial) mapping. Protecting the detection rules themselves as a sensitive path closes the obvious circumvention, since a change that removes a path from the list is otherwise the one change nobody is notified about. It is tagged Automate because the path matching runs on every pull request without a person deciding which changes to examine.

##### Alert Routing and Review Workflow

- **Description:** Route each flagged change to the designated security reviewer, require that reviewer's explicit approval before the merge can complete, and record the disposition with the pull request.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-3(4) (partial) mapping and the approval-blocking dimension of CM-3(1). A notification without a blocking approval requirement is a log entry, so the review has to be a required check on the merge rather than a message the reviewer may read later. Where the volume of flagged changes makes a dedicated security reviewer impractical, the security champion role established in the Planning, Requirements, and Design capability is the intended first-line reviewer, with escalation reserved for changes that relax a gate rather than adjust one.

#### Policy-as-Code Evaluation

- **Description:** Policy-as-Code Evaluation gives the program one engine where deployment and admission rules are expressed as code, evaluated automatically, and changed only through review. Deploy the admission and policy engine into the pipeline and the deployment path, author the program's rules as version-controlled policy alongside the code they govern, and define how a violation blocks and how an exception is granted and expires. This is the shared enforcement layer several other outcomes in this capability express their specific rules through rather than a separate set of checks.
- **NIST Control Mapping:** CM-3(1) (partial), SA-15 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** CM-3(1) is claimed partial for the automated prohibition of a change that has not satisfied the program's policy, together with the exception path that records what was permitted and by whom; the claim is scoped to the deployment and admission decision and shares the enhancement with Pre-Merge Sensitive Repo File Change Detection, which holds the repository-side slice. SA-15 is claimed partial for the base control's requirement that the development process identify its tools and document, manage, and ensure the integrity of changes to their configuration, which version-controlled policy rules satisfy directly; this is a distinct slice from the methodology and completeness standard Application Threat Modeling holds under the same base control. Signature verification, network policy validation, and hardening checks are enforced through this engine rather than duplicating it, which is why those outcomes describe rules and this one describes the machinery. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Admission/Policy-as-Code Engine Deployment

- **Description:** Deploy the policy engine into the pipeline and into the cluster admission path so that a single evaluation point decides whether a build artifact or a workload is permitted to proceed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** The engine's own availability becomes a program dependency once admission depends on it, so the fail-closed or fail-open behavior when the engine is unreachable is a decision the PMO ISSE makes deliberately and documents rather than inheriting from a default. Placing the engine at admission as well as in the pipeline matters because a workload can reach a cluster by paths the pipeline does not own, and an evaluation point only the pipeline enforces is one an operator can walk around.

##### Policy Rule Authoring and Version Control

- **Description:** Author the program's admission and deployment rules as policy code held in version control, reviewed through the same pull request process as application code, and tested against known-good and known-bad inputs before release.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping, since version-controlled, reviewed policy is what documents the tool's configuration and ensures the integrity of changes to it. It is tagged Automate as an instance of the named policy-as-code engineering practice rather than for any scan it performs. Testing a rule against inputs it should reject as well as inputs it should permit is the step most often skipped, and a rule that permits everything is indistinguishable from a rule that is working until something bad is presented to it. Policy rule files belong on the sensitive path list Pre-Merge Sensitive Repo File Change Detection maintains.

##### Policy Violation Blocking and Exception Workflow

- **Description:** Configure the engine to block anything that violates policy, and define the exception path by which a documented, time-limited, approved waiver permits a specific violation without weakening the rule for everyone else.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-3(1) (partial) mapping, both the prohibition and the recorded approval path the enhancement describes. An exception is scoped to a named artifact or workload and carries an expiration, because the alternative a team under schedule pressure will otherwise reach for is a permanent relaxation of the rule itself, which converts one accepted risk into a standing one. It is tagged Automate for the blocking enforcement the engine performs; the adjudication of an exception request is human work performed within that recorded path.

#### Threat Model Staleness Check

- **Description:** Threat Model Staleness Check detects when an application's architecture has moved away from the threat model that was reviewed at its design gate. Compare architecture-affecting changes against the model of record, and alert the owning team and trigger a re-review when the divergence crosses the program's threshold or the model has simply aged past it. A threat model is only as good as its currency, and an unrevised model quietly becomes a record of an architecture the program no longer runs.
- **NIST Control Mapping:** SA-11(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** SA-11(2) is already split by subject between Application Threat Modeling, which owns the threat modeling half, and the Testing and Continuous Delivery capability, which owns the vulnerability analysis half. This outcome takes a third, narrower slice, claimed partial for keeping the model current as the system evolves, which is what makes the enhancement's modeling obligation continuous rather than satisfied once at design review; all three are tracked together. Everything downstream of the trigger belongs to Application Threat Modeling: the re-review itself is performed under that outcome's methodology and gate, and any resulting requirement change is reconciled by Security Requirements Definition. CM-4 is deliberately not claimed even though the diffing resembles a change impact analysis, because the framework scopes that control to Asset Lifecycle Change Control's full claim over pre-change security impact analysis for provisioned assets, and this outcome analyzes an application design rather than a change to a deployed resource. Security Impact is Moderate because the outcome sustains a control rather than enforcing one, with the mandatory design-gate obligation held by Application Threat Modeling. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Architecture-Change-to-Threat-Model Diffing

- **Description:** Compare each change touching the application's trust boundaries, authentication paths, external interfaces, or data flows against the threat model of record, and record where the implemented architecture and the modeled one no longer agree.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Detection quality depends on the model repository Threat Modeling Tool Selection and Deployment established, because a diff needs a machine-readable model of record to compare against and a threat model kept as a diagram in a document cannot be one. The change categories checked here are deliberately the same three the design-review gate scopes on, so that the same class of change triggers a first model and a revised one. It is tagged Automate for the tool-driven comparison that replaces an expectation that developers will notice their change invalidated a model.

##### Staleness Alerting and Re-Review Trigger

- **Description:** Alert the owning team and open a re-review item whenever the diff exceeds the program's divergence threshold or the model has gone unreviewed longer than the program's defined interval.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The age-based trigger exists to catch what the diff cannot, since an architecture can be overtaken by a changed threat picture without a single line of its own code moving. Both the divergence threshold and the maximum model age are documented program decisions recorded with the threat modeling methodology rather than tool defaults. It is tagged Automate for the automatic evaluation and item creation; the re-review it opens is human work performed under Application Threat Modeling.

#### Ephemeral/Isolated Build Environments

- **Description:** Ephemeral/Isolated Build Environments makes every build run in a fresh, disposable environment that no previous build has touched and no subsequent build inherits. Provision containerized runners on demand for each job, enforce isolation between concurrently running builds, and destroy the environment and its filesystem when the job completes. A long-lived shared build host accumulates credentials, caches, and whatever the last compromised dependency left behind, and it turns one poisoned build into a foothold across every project that runs there afterward.
- **NIST Control Mapping:** SA-3(1) (partial), SC-39 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SA-3(1) is claimed partial because the build environment is the preproduction environment the enhancement requires be protected commensurate with risk, and this outcome supplies the isolation and disposability half of that protection while Least-Privilege CI/Build Infrastructure Access and CI Credential and Secrets Management supply the access and credential halves; the three are tracked together against the enhancement. SC-39 is claimed partial because maintaining a separate execution domain for each build job is process isolation applied to the build system, a first and independent claim on this control cited at the base since neither the hardware separation nor the per-thread enhancement describes container-level job isolation. SC-7(21) is deliberately not claimed: the framework's two existing claimants isolate components at the network layer, in Network Macro Segmentation and IT/OT Zone and Conduit Segmentation, while this outcome isolates concurrently executing processes on shared compute, a different mechanism that SC-39 names precisely. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Ephemeral, Containerized Build Runner Provisioning

- **Description:** Provision a fresh containerized runner from a known image for each build job, and configure the CI system so that no job ever executes on a runner a previous job has used.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) mapping. The runner image is itself a program artifact subject to this capability's scanning and hardening gates, since a runner built from an unscanned image reintroduces at the infrastructure layer exactly what the pipeline refuses at the application layer. Persistent build caches are the usual exception teams request for speed, and where one is granted it should be content-addressed and read-only to the job rather than a writable directory the next build inherits.

##### Build Environment Isolation and Teardown Enforcement

- **Description:** Enforce that concurrent build jobs cannot reach each other's processes, filesystems, or networks, and that each environment and its storage are destroyed when the job ends whether it succeeded or failed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SC-39 (partial) mapping. Teardown on failure is the case that needs stating, because a failed job is the one an engineer wants to keep alive for debugging and is also the one most likely to have failed because something hostile ran in it. Where debugging access to a failed environment is genuinely required, it belongs behind the same privileged access path the Identity domain governs, with the environment destroyed on a timer regardless. It is tagged Automate for the enforced isolation and unconditional teardown the platform performs rather than a human remembering to clean up.

#### Least-Privilege CI/Build Infrastructure Access

- **Description:** Least-Privilege CI/Build Infrastructure Access constrains what the build system itself can reach, on the premise that a CI service account is one of the most powerful identities a program operates and is rarely treated that way. Scope every CI service account to the specific repositories, registries, and deployment targets its pipelines actually require, and review both those grants and the human administrative access to build infrastructure on a defined cadence. A pipeline that can deploy anywhere is a single credential away from being an adversary that can deploy anywhere.
- **NIST Control Mapping:** AC-6 (partial), CM-5 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity Platform, Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** AC-6 is claimed partial for the least-privilege scoping of the non-person identities the build system authenticates as, an independent slice alongside the several AC-6 base claims the Identity domain already holds for human and workload access; the base control is cited because the enhancements that would otherwise apply address security-function authorization, non-privileged accounts, and privilege review rather than the scoping of a service identity to its pipeline's targets. CM-5 is claimed partial as a first use, for the logical access restrictions on who and what may change the system through the build path, which is exactly the change-access boundary the control names and which the build system holds more of than any individual engineer. AC-6(7) is deliberately not re-claimed for the review activity: the framework scopes the privilege review obligation to Access Reviews' AC-6(7) (full) claim in the Identity domain, and the reviews this outcome performs are executed as campaigns within that machinery rather than as a competing claim. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### CI Service Account Least-Privilege Scoping

- **Description:** Scope each CI service account to the specific repositories, registries, artifact stores, and deployment targets its pipelines require, replacing shared organization-wide build identities with per-pipeline or per-project identities.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-6 and CM-5 (partial) mappings. The single organization-wide build identity is the pattern worth naming as the thing being replaced, because it is both the default in most CI platforms and the reason a compromise of any one project's pipeline reaches every other project's targets. Write access to a production deployment target is the grant that deserves the most scrutiny, and where a pipeline needs it, the short-lived credential model CI Credential and Secrets Management establishes is what should carry it. It is not tagged Automate because the deliverable is the scoping decision and its configuration rather than a check or gate that replaces manual review.

##### Build Infrastructure Access Review

- **Description:** Review the human administrative access to the CI platform, build runners, and artifact registries alongside the standing service account grants, and remove every entitlement the reviewer cannot justify against a current need.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Semi-Annual)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This review is run as a campaign inside the Identity domain's Access Reviews machinery rather than as a separate process, which is why it opens no independent AC-6(7) claim and why its scope definition, assignment, and outcome actions follow that capability's activities. Administrative access to the CI platform is privileged access in the fullest sense, since it can alter what every gate in this capability enforces, and it should be held through the privileged access path the Identity domain governs rather than as a standing role. The semi-annual cadence reflects the volatility of build infrastructure access relative to the annual application review cycle.

#### Signed/Verified Pipeline Definitions

- **Description:** Signed/Verified Pipeline Definitions protects the pipeline configuration itself, so that the sequence of steps a build executes cannot be altered without detection. Sign pipeline-as-code definitions and verify those signatures before the CI system executes them, and detect any modification to a pipeline definition that did not arrive through the reviewed, signed path. Every gate in this capability is expressed as steps in a pipeline definition, which makes that file the shortest route to disabling all of them at once.
- **NIST Control Mapping:** CM-14 (partial), SA-10 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-14 is claimed partial for the pipeline definition surface, preventing the CI system from executing a definition that has not been signed with a recognized key; this is the second of the capability's two CM-14 slices, tracked together with Image Signing, which holds the container image slice. SA-10 is claimed partial as a first use, for the developer configuration management the control requires: the pipeline definition is a configuration item whose changes have to be controlled for integrity and limited to approved changes, and signing plus verification is how that integrity is established for a file the build system reads on every run. Detection of an out-of-band modification complements Pre-Merge Sensitive Repo File Change Detection rather than duplicating it, since that outcome governs the reviewed path into the definition while this one covers changes that never used it. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Pipeline-as-Code Signing and Verification

- **Description:** Sign each pipeline definition when it is approved, and configure the CI system to verify the signature against a recognized key before executing the definition, refusing to run an unsigned or invalidly signed pipeline.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-14 and SA-10 (partial) mappings. It draws on the signing identity and key protection Signing Key Management and Infrastructure established rather than standing up a second signing arrangement, and the same warning applies with more force here: a key the CI system itself can use to sign a pipeline definition defeats the purpose of verifying one. It is Level 2 because the mandatory obligation for controlling pipeline changes is met by the reviewed merge path and the sensitive-path review gate, while signing raises the assurance that what executes is what was reviewed.

##### Unauthorized Pipeline Modification Detection

- **Description:** Compare the pipeline definitions the CI system is actually configured to run against the approved, version-controlled definitions, and alert on any divergence that did not arrive through the reviewed merge path.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the change-integrity dimension of the outcome's SA-10 (partial) mapping. The divergence that matters most is a pipeline edited through the CI platform's own console or API rather than through the repository, because that path bypasses code review entirely and leaves no pull request for anyone to have flagged. Alerts route into the Operate pillar's incident handling rather than to the pipeline owner alone, since an unexplained pipeline change is a build system integrity event and not a configuration drift item.

#### Build Provenance and Attestation (SLSA)

- **Description:** Build Provenance and Attestation (SLSA) makes each artifact carry a signed statement of how it was produced: which source revision, which builder, which pipeline definition, and which inputs went into it. Generate that attestation as an output of the build itself, and verify it at the deployment gate so an artifact whose provenance is missing, unverifiable, or inconsistent with the expected builder is refused. Provenance is what turns the rest of this capability's controls into a claim that can be checked at deploy time rather than a set of steps someone asserts were run.
- **NIST Control Mapping:** SR-4 (partial), SR-4(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Compute, Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SR-4 is claimed partial for documenting and maintaining the provenance of how the artifact was produced, the third of the capability's three provenance slices alongside SBOM Generation and Enrichment, which covers what the artifact contains, and Base Image Lineage Report, which covers what it was built on top of; the three are tracked together. SR-4(3) is claimed partial because verifying an attestation at the deployment gate is precisely the validation that a component is genuine and has not been altered, performed against the build's own signed statement rather than against a supplier's assurance. The SLSA reference in the heading names the model the attestation format and its level definitions follow; the program selects the level it is building toward rather than inheriting one, and that decision is recorded with the pipeline's other gate criteria. This outcome and Image Signing answer different questions and neither substitutes for the other: a signature establishes who produced the artifact, while an attestation establishes how. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Build Provenance Attestation Generation

- **Description:** Emit a signed provenance attestation as an output of every build, recording the source revision, the builder identity, the pipeline definition, and the inputs the build consumed.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. The attestation has to be generated by the build platform rather than by a step inside the build, because a step the build itself controls can assert whatever the build was told to assert, which is the distinction that separates a meaningful provenance level from a self-reported one. Its trustworthiness rests on the isolation Ephemeral/Isolated Build Environments provides, since an attestation produced on a runner a previous job could have tampered with describes a build nobody can vouch for.

##### Provenance Verification at Deploy Gate

- **Description:** Verify each artifact's provenance attestation at the deployment gate against the expected builder, source repository, and pipeline definition, and refuse any artifact whose attestation is absent, unverifiable, or inconsistent with those expectations.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-4(3) (partial) mapping and is the point at which generated provenance becomes a control rather than metadata. Verification runs through the same admission engine Policy-as-Code Evaluation deploys, alongside the signature check Image Signing enforces, so an artifact has to satisfy both identity and production-history conditions before it is admitted. Expectations are expressed as policy against the specific source repository and builder rather than as a general requirement that some attestation exist, since an attestation from an unexpected builder is exactly what a compromised pipeline would produce.

#### CI Credential and Secrets Management

- **Description:** CI Credential and Secrets Management removes standing, long-lived credentials from the build system and replaces them with short-lived ones retrieved at the moment a job needs them. Issue ephemeral, workload-bound credentials to each pipeline run, and integrate the pipeline with the program's secrets vault so that no credential is written into pipeline configuration, environment variables held in the CI platform, or the repository. A static token in a CI configuration is a credential with no expiry, held by a system that logs verbosely and is read by everyone who can see the build.
- **NIST Control Mapping:** IA-5(6) (partial), IA-5(7) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Identity Platform, Compute, Application/API
- **Security Impact:** High
- **Supplemental Guidance:** IA-5(6) is claimed partial for the protection of the build system's authenticators through vaulted storage and a lifetime short enough that a leaked credential expires before it is useful, an independent CI-scoped slice alongside the claim Secrets and Credentials Protection holds for non-person-entity secrets generally. IA-5(7) is claimed partial for keeping unencrypted static authenticators out of pipeline configuration, joining the group already tracked jointly against that enhancement, where Secret Scanning holds the source-repository prevention slice and the Identity domain holds detection, protection, and elimination. The vault, the workload identity federation, and the rotation machinery this outcome consumes are owned by the Identity and Data domains rather than provisioned here; what this outcome owns is the pipeline's use of them. Together with Ephemeral/Isolated Build Environments and Least-Privilege CI/Build Infrastructure Access, it supplies the credential dimension of the joint SA-3(1) preproduction environment protection those outcomes track. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under IDE Security Tools.

##### Short-Lived/Ephemeral CI Credential Issuance

- **Description:** Issue each pipeline run a short-lived, workload-bound credential obtained through federation with the program's identity platform, so that the credential expires with the job rather than persisting as a stored secret.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(6) (partial) mapping and is what the least-privilege scoping in Least-Privilege CI/Build Infrastructure Access actually issues at runtime, so the two are designed together: a tightly scoped identity backed by a permanent token still leaves the token, and a short-lived token attached to an over-scoped identity still reaches everything. Federation with the identity platform is preferred over vault-issued tokens where the target supports it, because it removes the bootstrap secret entirely rather than reducing it to one.

##### CI Secrets Vault Integration

- **Description:** Integrate the pipeline with the program's secrets vault so that every secret a job needs is retrieved at run time and none is written into pipeline definitions, CI platform variables, or the repository.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and connects to the vault NPE Credential Vault Integration established rather than standing up a CI-specific store. The CI platform's own secret variable feature is the alternative worth rejecting explicitly: it is better than a plaintext file and still leaves a long-lived secret held by the build system, visible to anyone who can edit a pipeline to print it. Masking secrets in build logs is a necessary complement and not a substitute, since a masked value that a job base64-encodes before printing is no longer masked. It is not tagged Automate because the deliverable is the integration path itself rather than a scan or gate replacing manual review.

### Testing and Continuous Delivery

Testing and Continuous Delivery begins where the build ends, with a finished artifact and somewhere to run it, on the reasoning that analysis of source can only report what code appears to do while an exercised, running instance shows what it actually does. Its outcomes stand up the dynamic, protocol-level, and adversarial testing the program performs against a deployed or deployment-like target, and they audit the configuration and credential posture the artifact carries into the environment it will run in. Everything here happens after a promotable artifact exists and before it is fielded, which is what separates this capability from the build-time scanning of Development and Continuous Integration and from the release decision Continuous Certification to Field makes on the result.

#### DAST

- **Description:** DAST attacks the running application from the outside, exercising it over HTTP the way an anonymous and then an authenticated client would rather than reading the source that produced it. Integrate the dynamic scanner into the CD pipeline so that every candidate build is scanned against a deployed instance, configure it to reach the post-login functionality where most of the application's real attack surface lives, and set the severity thresholds and remediation clock its findings are worked against. This is the deployed-artifact counterpart to the build-time analysis SAST performs: the two reach different classes of flaw, and neither substitutes for the other.
- **NIST Control Mapping:** SA-11(8) (partial), RA-5 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SA-11(8) is claimed partial for the run-time verification of application behavior the scanner performs against a deployed instance, split by technique with Fuzz Testing, which carries the malformed-input half of the same enhancement, and the two are tracked together. RA-5 is claimed partial for the deployed-application scanning surface, an independent slice alongside the pre-deployment image scanning Container Scanning (pre-deploy; complements endpoint pillar configuration compliance scanning) holds, the live host scanning Endpoint Detection holds, the component-review slice Dependency Review holds, and the prioritization dimension Vulnerability and Patch Management holds; the base control is cited for the same reason those slices cite it, since RA-5's enhancements address update cadence, breadth and depth, privileged scanning access, and trend analysis rather than the scanning surface a scan establishes. A DAST result is only as good as the target it ran against, so the scanned instance should be the artifact the pipeline is about to promote, deployed to an environment configured the way the fielded one is, rather than a developer instance carrying debug settings and seeded data the real system will not have. Cyber-Physical System (OT/ICS) is excluded from Deployment Type here and throughout this capability: the testing and audit mechanisms specified across these outcomes target applications and the interfaces they expose over conventional protocols, and control-system firmware and control logic reach the field through a delivery path none of this tooling has anything to instrument, so where a program does build control-system software through this pipeline it is tested as ordinary application code rather than as a separate deployment type.

##### DAST Tool Integration Into CD Pipeline

- **Description:** Wire the dynamic scanner into the CD pipeline so that each candidate build is deployed to a scan target and exercised automatically before it can be promoted toward production.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-11(8) and RA-5 (partial) mappings, since the scan run against a deployed instance is what both citations rest on. Scan duration is the constraint that decides whether the integration survives contact with the pipeline, because a full crawl and attack of a large application does not fit inside a normal deployment window; the workable pattern is a bounded scan on every build and a full scan on a scheduled cadence, rather than a choice between an unusable pipeline and no scan at all.

##### Authenticated Scan Configuration

- **Description:** Configure the scanner with credentials, session handling, and coverage for each of the application's user roles so that the functionality behind the authentication boundary is exercised rather than only the pages an anonymous client can reach.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** An unauthenticated scan of an application whose function sits almost entirely behind a login returns a clean result about the small part of it an attacker was never going to bother with. Session handling is where this configuration fails silently: a scanner that loses its session partway through a crawl keeps reporting results, and the lost coverage is invisible unless the program verifies that authenticated views were actually reached. Scan accounts are non-person entities issued through the Identity domain's credential machinery and scoped to the test environment, since a scanner holding a production credential is an attack path of its own. It is not tagged Automate because the deliverable is the scanner's configuration rather than a scan or gate that displaces manual review, and the cadence is event-driven because the configuration is revised when the application's authentication flows or roles change.

##### Finding Triage and Remediation SLA

- **Description:** Set the severity-tiered timeframes a confirmed dynamic finding must be corrected within, triage each result to separate real findings from scanner noise, and track every confirmed finding to closure against that clock.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The timeframes set here are the application-testing instance of the schedule the Vulnerability and Patch Management Plan (VPMP) already establishes rather than a competing clock, so the program adopts those tiers and documents only the deviations its release cadence requires. Triage is not a maturity step the program grows into: dynamic scanners report reflected content, error-page differences, and version banners that are not vulnerabilities, and a queue nobody trusts gets worked at the speed of a queue nobody trusts. A confirmed finding that cannot be corrected within its tier is dispositioned through the Exception and Risk Acceptance Workflow (Vulnerability and Patch Management) rather than left to age.

#### Secrets Management Audit

- **Description:** Secrets Management Audit answers a question source scanning cannot: which credentials a deployed workload actually holds, where each one came from, and whether anything is still calling it. Enumerate the secrets present in every deployed environment, reconcile that inventory against what the program's vault issued, and audit usage so that an orphaned or idle credential is retired rather than left live. Drive each finding to rotation and revocation, treating any secret found outside the vault as compromised from the moment it was placed there.
- **NIST Control Mapping:** IA-5(7) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** IA-5(7) is claimed partial for the deployed-runtime dimension: this outcome finds unencrypted static authenticators embedded in the environment an application actually runs in, its image layers, environment variables, mounted configuration, orchestration secret objects, and scheduled job definitions, none of which the source-level gate sees once the artifact has left the repository. It joins the group already tracked jointly against this enhancement, where Secret Scanning owns the developer-workflow gate over source, CI Credential and Secrets Management owns the pipeline's own credentials, and the Identity domain's Secrets and Credentials Detection, Secrets and Credentials Protection, and Native/Local Credential Elimination own standing detection, the vaulted destination, and removing the need for a credential at all. Rotation and revocation execute through the Identity domain's vault and rotation machinery rather than being reimplemented here, which is why no IA-5 base claim is opened. The correctly vaulted but unused credential is the finding programs most often skip: it is an authenticator with a live blast radius and nobody watching it, and retiring it costs nothing. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under DAST.

##### Runtime Secrets Inventory and Usage Audit

- **Description:** Enumerate every secret present in each deployed environment, reconcile the result against what the vault issued, and correlate each entry with vault access records so that unvaulted, orphaned, and idle credentials all become visible in one inventory.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping. Reconciliation against the vault is what turns a list into a finding, because a credential the vault has no record of issuing is by definition one nobody can rotate on request and one whose owner is unknown. The surfaces worth enumerating are the ones deployment adds rather than the ones the repository already carried, which is what keeps this distinct from the source-level sweep Secret Scanning performs. It is tagged Automate because the enumeration and reconciliation run continuously across every deployed environment, replacing an audit no team performs by hand at that frequency.

##### Audit Finding Remediation and Rotation

- **Description:** Close each audit finding by rotating and revoking the exposed credential through the program's vault, moving the consuming workload onto a vault-issued reference, and retiring the credentials the usage audit shows nothing is calling.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Deleting the exposed copy is not remediation, since the credential's value was disclosed the moment it was written somewhere unvaulted and every clone, image layer, backup, and log of that environment still holds it; rotation is the remediating action and cleanup is hygiene on top of it, the same position Historical Repository Scan and Remediation takes toward rewritten commit history. The rotation itself runs through the Identity domain's vault machinery, so what this activity owns is the disposition and the verification that the consuming workload still functions once the credential changes, which is the step programs skip and then learn about during a release. Retiring an idle credential needs that same verification, because "nothing is calling it" is a statement about the observation window rather than about the credential.

#### Application Security Development (ASD) STIG Compliance

- **Description:** Application Security Development (ASD) STIG Compliance holds the program's application to DISA's application-layer security requirements and demonstrates conformance before the artifact is fielded. Map each applicable STIG requirement to the concrete application control, setting, or design element that satisfies it, evaluate the checklist automatically against every candidate build, and correct the findings the CD gate refuses to promote past. The mapping is what makes the checklist assessable, since a requirement with no named implementation behind it is an open finding no matter how the application behaves.
- **NIST Control Mapping:** CM-6 (partial), CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** The claim is split across the two citations the same way Container Hardening Verification splits its own: CM-6(1) is claimed partial for the automated verification of configuration settings the checklist evaluation performs, and CM-6 is claimed partial for the base control's requirement that the settings be established and that deviations be identified, documented, and approved, which the checklist mapping and the gate's exception path supply. This is the application-layer slice of both, distinct in subject from the operating system, compute, and platform-service baselines Baseline Configuration Standards holds, from the end-user-device verification Endpoint Compliance performs, from the container and orchestration benchmark Container Hardening Verification checks, and from the declared infrastructure IaC Scanning evaluates; the ASD STIG governs how the application itself is built and configured, which none of those reach. Scope ends at deployment: the standing register of open STIG findings, their POA&M linkage, and their risk trend belong to STIG Risk Tracking in Operations and Continuous Monitoring, and the aggregation of these results with the program's other technical scan output belongs to the Manage pillar's automated technical control compliance monitoring, so this outcome feeds both rather than maintaining a second register. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under DAST.

##### ASD STIG Checklist Mapping to Application Controls

- **Description:** Map every applicable ASD STIG requirement to the specific application control, configuration setting, or design element that satisfies it, and record each requirement the application cannot meet with its justification and compensating control.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the settings-establishment and deviation-documentation dimensions of the outcome's CM-6 (partial) mapping. Mapping to a named implementation rather than to an assertion of compliance is what lets the checklist survive assessment, because "the application validates input" is not evidence while a reference to the numbered requirement Control-to-Requirement Traceability Mapping already maintains is; the mapping should reconcile against that requirement set rather than standing up a parallel one. Requirements that do not apply are dispositioned here with a written rationale rather than left blank, since an unanswered item and a justified not-applicable one look identical in a scan result and entirely different to an assessor. The cadence is event-driven because a new STIG release or a change to the application's architecture is what triggers a remapping, not a calendar.

##### Automated STIG Compliance Scanning

- **Description:** Evaluate the ASD STIG checklist automatically against every candidate build and its deployed configuration, emitting a machine-readable result that the pipeline gate and the program's compliance reporting both consume.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. The machine-readable format matters as much as the evaluation, because the same output has to serve the gate, the finding register Operations and Continuous Monitoring keeps, and the Manage pillar's technical compliance aggregation, and a result that exists only as a rendered report is retyped into each of them with a transcription error at every hop. Manual-review items do not disappear because the evaluation is automated: they are dispositioned through the checklist mapping, and a program that counts them as passing because the tool could not evaluate them has automated a false result rather than a control.

##### STIG Finding Remediation Within CD Gate

- **Description:** Set the finding severity at which the CD pipeline refuses to promote the artifact, and correct or formally exempt every finding at or above that line before deployment proceeds.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Halting the promotion matters more than recording the failure, because deployment is the last point at which an open finding is cheaper to fix than to carry: an artifact that reaches production takes its findings into the ATO package and into the register STIG Risk Tracking maintains, where the same defect becomes a POA&M item with a milestone instead of a build that gets corrected. The threshold is a documented risk decision the PMO ISSE owns rather than a tool default, and it belongs alongside the program's other gate criteria so an assessor can see what the pipeline was configured to allow through. An accepted deviation is recorded with its justification, approving authority, compensating control, and expiration under the same waiver discipline Hardening Exception and Waiver Tracking applies, rather than accommodated by lowering the threshold. It is tagged Automate because the gate refuses the promotion without a human deciding each time.

#### API Security Testing

- **Description:** An API exposes the program's data and operations directly, without the user interface that shapes how everyone else reaches them, and API Security Testing exercises that surface on its own terms. Drive test cases from the application's published schema so that every declared operation, parameter, and response is attacked as an authorized client, as an unauthorized one, and as one sending input the contract does not permit. Cover the three failure modes this surface produces most reliably: authorization enforced at the endpoint but not at the object, throttling that never engages, and input that reaches a query, a command, or a parser unvalidated.
- **NIST Control Mapping:** SA-11(6) (partial), SI-10 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** SA-11(6) is claimed partial for the review of exposed interfaces that schema-driven testing performs, enumerating every declared operation and the authorization each one is supposed to enforce; it is partial rather than full because the enhancement also reaches interfaces the schema never declares, and runtime discovery of those belongs to Runtime API Inventory and Governance in Operations and Continuous Monitoring, which this outcome supplies a pre-deployment view to rather than duplicating. SI-10 is claimed partial for the pre-deployment verification that the application's own input validation rejects malformed and injected input, an independent slice from the runtime edge filtering Web Application Firewall applies to the same request classes: the two are the test and the enforcement of one property rather than two claims on the same work, and the base control is cited for the same reason that outcome cites it, none of SI-10's enhancements describing pre-deployment verification more precisely than the base's check-the-validity-of-inputs intent. Authorization abuse testing opens no AC-3 or AC-6 claim, since it verifies enforcement the Identity domain's outcomes establish rather than establishing any of it, and a broken-object-authorization result is an application defect routed to the application's own remediation rather than an identity control failure. Rate limiting testing likewise verifies rather than re-claims the SC-5-family availability protections Network and Environment holds. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under DAST.

##### API Schema/Contract Security Testing

- **Description:** Generate and execute security test cases directly from the application's OpenAPI or Swagger definition so that every declared operation, parameter, and response is exercised, and flag each divergence between the deployed API's actual behavior and the contract it publishes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-11(6) (partial) mapping. Divergence from the contract is the finding worth chasing rather than a documentation defect, because an endpoint that accepts a parameter the schema does not declare, returns a field it does not document, or answers without appearing in the schema at all is an interface nobody reviewed, and the contract is the only artifact that makes its absence noticeable. Generating cases from the definition is also what keeps coverage current, since an API that gains an operation without gaining a test is the ordinary way test coverage decays.

##### Authentication/Authorization Abuse Testing

- **Description:** Attempt each API operation as an unauthenticated client, as an authenticated client holding lower privilege, and as one requesting another user's or tenant's objects, and record every request the API serves that it should have refused.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Object-level authorization is the failure this activity exists to find and the one tooling is worst at, because a scanner can establish that an endpoint requires a token while only a case built with knowledge of which identity owns which object can establish that the endpoint hands that object to the wrong holder of a valid one. The cases are therefore designed from the application's authorization model and refreshed when that model changes, which is why the cadence is event-driven, and it is not tagged Automate because the cases are human-designed even where a harness executes them. Results are application defects worked under the same clock Finding Triage and Remediation SLA sets for dynamic findings.

##### Rate Limiting and Injection Testing

- **Description:** Send request volumes above the API's declared limits and payloads carrying SQL, command, template, and deserialization injection patterns into every parameter the schema exposes, and record where throttling fails to engage or a payload reaches an interpreter.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping and tests the application's own validation rather than the edge filter in front of it, which is why the payloads are sent to the application directly and not through the Web Application Firewall: a payload the WAF absorbs says nothing about whether the application would have executed it, and the WAF is a compensating layer rather than the control under test. Rate limiting is tested for engagement and for behavior on engagement, since a limiter that returns a distinguishable error, discloses its threshold, or counts per connection instead of per identity is only partly a limiter. Volume testing runs against a test environment on a schedule the program controls, because an uncoordinated throughput test against a shared environment is indistinguishable from the denial of service it is checking for.

#### Penetration Testing

- **Description:** Penetration Testing puts a skilled human adversary against the fielded system under agreed rules of engagement, to reach the chained, business-logic, and assumption-level weaknesses no scanner is built to reason about. Define the target set, rules, and cadence for each engagement, carry every finding through remediation with an owner and a date, and confirm closure by retest instead of by the developer's assertion that the issue is fixed. A test whose findings are recorded and never retested has measured the system once and improved it not at all.
- **NIST Control Mapping:** CA-8 (full), CA-8(1) (partial), SA-11(5) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** CA-8 is claimed full and maps onto this outcome part for part: Penetration Test Scoping and Scheduling establishes the frequency and the systems tested, and the tracking and retest activities carry the corrective action the control's results are only useful through. The control is unclaimed elsewhere in the framework, so this outcome opens it cleanly rather than taking a slice. CA-8(1) is claimed partial for the requirement that the testing agent be independent of the organizations that built and operate the system, which the scoping activity establishes; the contractual mechanics of engaging an external assessor run through the Manage pillar's third-party and supply chain governance rather than being negotiated here. CA-8(2) is deliberately not claimed, since a red team exercise is an adversary-emulation campaign measuring detection and response, which is the Operate pillar's subject rather than a scheduled assessment of an application, and CA-8(3) covers facility testing the PSO owns under JSIG. SA-11(5) is claimed partial for the developer penetration testing dimension, this outcome covering the testing the program commissions against the system it fields while the equivalent obligation on a performer for the software it delivers is flowed down contractually through the Manage pillar. Findings enter the program's plan of action through the Manage pillar's Plan of Action and Milestones (POA&M) capability rather than a register kept here, and a finding that cannot be remediated is dispositioned through the Exception and Risk Acceptance Workflow (Vulnerability and Patch Management). This is distinct from the researcher-reported findings Vulnerability Disclosure Program handles, which arrive unscheduled and from outside the program, whereas these are commissioned against a scope the program itself defined. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under DAST; a program whose assessment scope reaches control-system segments tests them under the rules of engagement their asset owners set, this outcome's target being the application and the interfaces it exposes.

##### Penetration Test Scoping and Scheduling

- **Description:** Define the target set, rules of engagement, permitted techniques, and testing frequency for each engagement, and schedule tests so that a major release or architecture change is followed by one rather than covered by an expired result.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: High; Recurring: High
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the frequency and target dimensions of the outcome's CA-8 (full) mapping and the independence requirement of its CA-8(1) (partial) mapping. The rules of engagement decide whether the result is worth what it costs: a scope that excludes production, forbids the credential theft a real adversary would attempt, and rules out the third-party integrations the application depends on has measured a system the program does not operate. The annual cadence is a floor rather than the plan, since a release that changes the authentication model or exposes a new external interface has already invalidated the last test's conclusions about that surface. It is not tagged Automate for the reason the framework excludes human-led assessment work generally, the deliverable being a scoped engagement rather than a tool-driven check.

##### Findings Remediation Tracking and Validation

- **Description:** Convert every accepted penetration test finding into a tracked item carrying an owner, a severity, and a remediation date, and validate each proposed fix against the technique that produced the finding rather than against its written description.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the corrective-action dimension of the outcome's CA-8 (full) mapping, the control being satisfied by what the program does with the result rather than by having commissioned the test. A finding that cannot be closed within the program's remediation timeframes becomes a POA&M item through the Manage pillar rather than aging inside a test report, and the tracked item is where those two records are joined. A penetration test finding usually names one exploited instance of a pattern, so the tracking should record whether the program fixed the instance or the pattern, because fixing only the instance leaves the next engagement to find the same weakness at a different endpoint.

##### Retest/Closure Verification

- **Description:** Have the tester re-execute the original attack path against the remediated system, and close the finding only on a documented failed exploitation attempt.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Retest by the original tester is worth its coordination cost because the person who found the path knows which of its preconditions the fix had to remove, and a fix that blocks the exact request sent during the test while leaving the underlying weakness reachable by a variant is the usual result when closure rests on code review alone. The failed attempt is the evidence: a closure record stating that a finding was remediated, without stating what was retried and what happened, is an assertion rather than a verification. Where a finding is closed by compensating control instead of by fix, the retest establishes what that control actually blocks, which is the input the risk acceptance decision needs.

#### Fuzz Testing

- **Description:** Fuzz Testing drives malformed, mutated, and unexpected input into the application's parsers, deserializers, and interfaces until something crashes, hangs, or corrupts state, reaching failure modes that cases written from the specification never produce. Stand up coverage-guided fuzzing against the targets that consume untrusted structured input, seed it with a corpus representative of real traffic, and run it continuously rather than as a one-time campaign. Treat every crash as a defect with a reproducer attached, and assess exploitability before the defect is prioritized.
- **NIST Control Mapping:** SA-11(8) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** SA-11(8) is claimed partial as the malformed-input half of the enhancement, whose SP 800-53 Rev 5 discussion names fuzz testing directly as a dynamic analysis technique; DAST carries the other half by exercising the running application over its normal protocol surface, and the two are tracked together. Security Impact is Moderate rather than High because the flaw classes fuzzing reaches best, memory corruption and parser state confusion, are partly compensated by the memory-safe runtimes much of a modern application is written in and by the validation API Security Testing verifies; a program whose software parses untrusted binary formats, implements its own protocol, or links native code should treat this outcome as High and its activities as mandatory rather than optimal. Target selection determines the return more than tool choice does, since a fuzzer aimed at code that never receives untrusted input consumes machine time and finds nothing, while the same effort against a file parser, a deserializer, or a protocol decoder is the highest-yield testing the program can automate. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under DAST.

##### Fuzz Testing Tool Integration

- **Description:** Deploy coverage-guided fuzzing against the application's parsers, deserializers, and API entry points, build a harness and seed corpus for each selected target, and run the campaign continuously against the current build rather than as a scheduled pass.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-11(8) (partial) mapping. Harness quality rather than fuzzer choice decides whether a campaign finds anything: a harness that reaches its target only through a validating wrapper is fuzzing the wrapper, and a corpus of hand-written examples explores a fraction of the input space a corpus drawn from real traffic reaches immediately. Coverage instrumentation is what makes a run converge instead of wander, which is why the fuzzed build is compiled with it and is never the artifact that ships. Continuous operation matters because yield is a function of machine time, and a campaign cut short by a pipeline timeout has sampled the shallow input space and concluded nothing from it.

##### Crash/Finding Triage and Remediation Workflow

- **Description:** Deduplicate each crash to the underlying defect, attach a minimized reproducer, assess exploitability, and route the result into the development backlog with a severity and an owner.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Deduplication is what keeps a fuzzing program alive, because a single defect reached by a thousand mutated inputs arrives as a thousand crashes and a queue in that condition is abandoned inside a week. Exploitability assessment separates an availability-only crash from a memory-corruption path worth treating as critical, and it stays human judgment even where the tooling offers a verdict. The minimized reproducer is the deliverable a developer actually needs, since a crash reported without one is a defect the team cannot confirm it has fixed, which is the same closure problem Retest/Closure Verification solves for penetration test findings.

### Continuous Certification to Field (CCTF)

Continuous Certification to Field is where the program decides whether a particular build is fit to field, which makes it the only capability in this domain whose deliverable is a decision rather than a finding. Its outcomes establish the conditions that decision rests on (a protected source, approvals that were real and separated, a deployable bundle identical to what the build produced, and a known runtime configuration) and then weigh the findings Development and Continuous Integration and Testing and Continuous Delivery already produced against a threshold the program set in advance. Certification is continuous because that judgment is made again for every candidate release rather than granted once and inherited by everything shipped afterward.

#### Branch Protection Policy Report

- **Description:** Branch Protection Policy Report establishes that every repository feeding the pipeline is configured so no change reaches a protected branch without review and passing checks, and that it has stayed configured that way. Scan the program's repositories against the required protection settings, drive each non-conforming repository back into conformance through a defined workflow, and report standing conformance across the portfolio. A gate any repository owner can switch off from a settings page is not a gate the program can claim in an authorization package.
- **NIST Control Mapping:** CM-5 (partial), CM-5(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CM-5 is claimed partial for the logical access restrictions governing who and what may change the program's source, a second independent slice of the base control alongside the build-infrastructure boundary Least-Privilege CI/Build Infrastructure Access holds: that outcome restricts what the build system can reach, and this one restricts what can enter the branch the build system builds from. CM-5(1) is claimed partial for the automated enforcement of those restrictions by the source platform itself and for the enforcement record the scanning and reporting activities keep current, scoped to the source repository rather than to every system where change access is enforced. CM-3(1) is deliberately not claimed here: the automated documentation, notification, and hold-until-reviewed dimension at the repository surface is already held by Pre-Merge Sensitive Repo File Change Detection, and this outcome supplies the enforcement configuration that makes that hold unavoidable rather than a second claim on it. Cyber-Physical System (OT/ICS) is excluded from Deployment Type here and throughout this capability: these outcomes govern the source repositories, approval records, and release gate of the same application delivery path Development and Continuous Integration and Testing and Continuous Delivery run through, and control-system firmware and control logic reach the field by a path none of that machinery touches, so control-system software a program does build through this pipeline is certified as ordinary application code rather than as a separate deployment type.

##### Branch Protection Rule Enforcement Scanning

- **Description:** Enumerate every repository directly from the source platform and evaluate each against the program's required branch protection settings, emitting a machine-readable finding for every rule that is missing, weakened, or exempts administrators.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-5(1) (partial) mapping. Whether administrators and repository owners are themselves subject to the rules decides whether any of the other settings matter, because a protection that exempts the people most likely to be asked to bypass it under release pressure is documentation rather than enforcement. Enumeration comes from the platform rather than from a maintained list of repositories, since a scan covering only the repositories it was told about reports a clean portfolio while the repository created last week merges unreviewed.

##### Non-Compliant Repository Remediation Workflow

- **Description:** Route each non-conforming repository to its owner with the specific settings to restore, apply the required configuration centrally wherever the platform supports organization-level policy, and hold any repository that cannot conform under a recorded, expiring exception.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the deviation-handling dimension of the outcome's CM-5 (partial) mapping. Central application of the settings is preferable to a request sent to the owner wherever the platform offers organization-level policy, because a finding whose closure depends on a human is reopened at the same repository every scan cycle. A repository that genuinely cannot carry the standard configuration, such as a vendor mirror or a read-only import, is dispositioned as an exception with an owner and an expiration under the same waiver discipline Hardening Exception and Waiver Tracking applies, rather than removed from the scan's scope, which is how an exception becomes permanent and invisible at the same time.

##### Branch Protection Compliance Reporting

- **Description:** Publish the portfolio's branch protection conformance as a standing report showing which repositories conform, which do not, which are operating under exception, and how long each open deviation has been outstanding.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Deviation age is the field that makes the report useful, because a portfolio at ninety percent conformance every month is either steadily correcting different repositories or permanently failing the same ones, and a point-in-time percentage cannot tell an assessor which. The report is the evidence artifact an assessor asks for when the control question is whether change restrictions were enforced over the assessment period rather than on the day of the review, which is why it is retained rather than regenerated on request.

#### Artifact Bundle Integrity Verification

- **Description:** The artifact that gets deployed and the artifact that was built and tested are the same thing only if something checks, and Artifact Bundle Integrity Verification is that check applied to the whole deployable bundle rather than to any single member of it. Record the cryptographic digest of every bundle member at the moment the build produces it, covering container images, deployment manifests, charts, configuration, database migrations, and the attestations that travel with them, re-verify the full set at the deployment boundary, and refuse the deployment when any member fails to match or arrives unaccounted for. The window between a passed test and a started deployment is the one place in the delivery path where an artifact changes hands without being re-examined.
- **NIST Control Mapping:** SI-7(6) (partial), CM-14 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SI-7(6) is claimed partial for the cryptographic detection of unauthorized change to the software and configuration a release consists of, evaluated across the composed bundle between the build that produced it and the deployment that consumes it; it is deliberately a different enhancement from the SI-7 base claim Endpoint Protection holds for agent self-protection and the SI-7(1), SI-7(9), and SI-7(10) claims Endpoint Detection holds for file and boot integrity, whose subject is a live host rather than a release in transit. CM-14 is claimed partial for the bundle members outside the container image, the manifests, charts, configuration, and migration scripts installed alongside it that no upstream signature covers; the image itself is held by Image Signing and the pipeline definition by Signed/Verified Pipeline Definitions, and the three slices are tracked together. This outcome does not re-verify what those outcomes already verify: the image signature check and the attestation check Provenance Verification at Deploy Gate performs run through the admission engine as their own conditions, and what is added here is the completeness and consistency of the set, since an artifact that individually passes every check and was never part of the tested release is the failure no per-component check can see. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under Branch Protection Policy Report.

##### Build-to-Deploy Artifact Hash/Signature Verification

- **Description:** Record the digest and signature of every bundle member at build time in a signed release manifest, and re-compute and re-verify each member against that manifest at the deployment boundary.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-7(6) and CM-14 (partial) mappings. The release manifest is the control rather than the hashing, because a digest re-computed at deploy and compared against a value the deployment process itself supplied proves only that the file was read twice; the manifest has to be produced by the build, signed, and stored where the deployment path cannot rewrite it. Air-gapped delivery makes this the highest-value check in the capability, since the bundle crosses a transfer boundary and physical media between the two points and the manifest is the only evidence that what arrived is what left.

##### Artifact Bundle Tamper Detection and Blocking

- **Description:** Halt the deployment on any digest mismatch, missing member, or unexpected addition, and raise the failure as a security event routed into the program's incident response process rather than as a pipeline error.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** A bundle integrity failure is not a build defect and should not be dispositioned as one. The benign explanations (a rebuilt artifact, a hand-patched manifest, an out-of-band configuration edit) are themselves control failures worth knowing about, and the malicious explanation is an adversary holding write access to the release path. Treating a mismatch as flaky and retrying is precisely the response this activity exists to prevent, which is why the block is unconditional and the disposition runs through incident response rather than through the release gate's own override workflow.

#### Approver and Reviewer Audit Log

- **Description:** Approver and Reviewer Audit Log preserves who approved each change that reached the field, what they approved, and whether they were entitled to approve it at all. Capture every review, approval, dismissal, and override event from the source platform into a store that platform's own administrators cannot rewrite, and validate on each merge that the approving identity is not the authoring one. An approval record held only in the system that produced it is evidence for exactly as long as nobody with administrative access has a reason to change it.
- **NIST Control Mapping:** AC-5 (partial), AU-12 (partial), AU-9(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Identity Platform, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** AC-5 is claimed partial for the one separation this outcome enforces, that the identity approving a change is not the identity that authored it; identifying and documenting the full set of duties requiring separation across the program's roles is a governance obligation outside this capability, and the administrative role separations the Identity domain establishes are claimed there under least privilege rather than here. AU-12 is claimed partial for generating audit records covering code review and approval events, a narrow event class rather than a claim on the program's audit record generation capability generally, which the Operate pillar owns. AU-9(3) is claimed partial for the cryptographic protection of those records once generated, since the threat this outcome addresses is modification by someone holding administrative rights in the platform that produced them, which access control alone does not answer. Security Impact is Moderate rather than High because the preventive enforcement of the review requirement is held by Branch Protection Policy Report, and what is added here is the durable record and the approver check on top of that existing compensating coverage. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under Branch Protection Policy Report.

##### Approval/Review Event Capture and Immutable Logging

- **Description:** Export every review submission, approval, dismissal, and protection-override event from the source platform to an append-only store outside that platform's administrative control, binding each record cryptographically so later modification is detectable.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-12 and AU-9(3) (partial) mappings. Override and dismissal events matter more to an assessment than approvals do, because a merge that proceeded after an administrator dismissed a required review is the event the record exists to make findable, and it is the one a summary of approvals will never show. The destination is the program's own log pipeline rather than a second bespoke store, so retention, protection, and search are inherited from the Operate pillar's aggregation rather than reimplemented for this event class.

##### Separation-of-Duties Validation

- **Description:** Verify on every merge to a protected branch that no approving identity also authored a commit in the change, and refuse the merge where the two resolve to the same person or the same non-person identity.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-5 (partial) mapping. The comparison has to resolve to the person rather than to the account, since an engineer holding a second identity, a bot account acting on their behalf, or a machine identity they control all satisfy an account-level check while satisfying none of the control's intent, which is why it runs against the identities the Identity domain's account records already reconcile to a single person. A program small enough that some changes have no eligible second approver documents that condition and its compensating review arrangement rather than disabling the check, because the exception is a staffing fact the AO should see rather than a configuration setting.

#### Runtime Security Baseline

- **Description:** Runtime Security Baseline names the security-relevant settings a release is required to actually run with, then holds the assembled release to them before it ships rather than after it is live. Define the baseline as a versioned artifact covering workload identity, privilege and filesystem posture, resource limits, exposed interfaces, transport settings, telemetry, and the diagnostic features that must be off in a fielded environment, and evaluate every candidate release against it at the certification gate. The upstream checks each hold one component to its own standard, and none of them looks at the release as the single running thing it becomes.
- **NIST Control Mapping:** CM-2 (partial), CM-6(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute
- **Security Impact:** Moderate
- **Supplemental Guidance:** CM-2 is claimed partial for the baseline configuration of a deployed application release, an asset class none of the existing CM-2 (partial) claimants reaches: Secure Configurations holds the framework and methodology, and the compute, storage, platform-service, and OT and legacy device baselines each hold their own class, the nearest of them, Secure Platform Services and Application Baselines, defining how an application is configured on its hosting platform once per platform rather than what a specific release must run with. CM-6(1) is claimed partial for the automated conformance evaluation of the composed release against that baseline, an independent slice alongside the per-component automated verifications ASD STIG Compliance, Container Hardening Verification, IaC Scanning, and the Endpoint domain's configuration monitoring perform: those evaluate an image, a template, or a running host against its own standard, while this evaluates the release as assembled, where a conforming image deployed with an overriding manifest is the ordinary way compliant components become a non-compliant deployment. CM-6 is deliberately not claimed at the base, since the deviation identification, documentation, and approval dimension for application configuration is already held by ASD STIG Compliance and Container Hardening Verification, and deviations found here are dispositioned through the same Hardening Exception and Waiver Tracking record rather than a second one. Security Impact is Moderate because those per-component checks already cover most of the same settings individually, leaving this outcome to close the composition gap between them. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under Branch Protection Policy Report.

##### Runtime Configuration Baseline Definition

- **Description:** Define and version the security-relevant runtime settings every release must satisfy, covering workload identity, privilege and filesystem posture, resource limits, exposed interfaces, transport configuration, logging, and disabled diagnostic features, and publish the result where the conformance check reads it.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The baseline is worth writing only at the level a check can evaluate, so each entry states a setting and its required value rather than an intent such as running with least privilege, which no gate can act on and no assessor can dispute. It is derived from the standards the program has already adopted, the hosting platform's application baseline, the container benchmark, and the applicable ASD STIG requirements, and adds only the settings specific to this application that none of those name, since duplicating the ones they do name creates two records that drift apart. The cadence is event-driven because a baseline changes when the application's architecture, hosting platform, or adopted standard changes rather than on a calendar.

##### Pre-Deployment Baseline Conformance Check

- **Description:** Evaluate each candidate release as composed for deployment against the runtime baseline, and fail the certification gate on any deviation the program has not formally accepted.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. The evaluation runs against the rendered deployment, after templating, overlays, and environment-specific values have been applied, because the settings that weaken a release are usually introduced by the environment overlay rather than by the artifact the overlay decorates. Rules are expressed through the engine Policy-as-Code Evaluation deploys rather than as a separate checker, which is what keeps the same baseline enforceable at admission as well as at the gate.

#### Deployment Risk Threshold Evaluation

- **Description:** Deployment Risk Threshold Evaluation is the point where everything the pipeline learned about a build becomes one score and one answer. Aggregate the structured findings the build-time and deploy-time capabilities produced, spanning container, malware, IaC, secret, and dependency results, SAST and DAST output, STIG and API testing results, and open penetration test findings, into a composite risk score for the candidate release, gate promotion on a threshold the program set and documented in advance, and route any release above the line through a recorded acceptance decision rather than a quiet override. Scoring here is a one-time computation about one release, not a standing view of program risk.
- **NIST Control Mapping:** RA-3 (partial), RA-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute
- **Security Impact:** High
- **Supplemental Guidance:** RA-3 is claimed partial for the system-level risk assessment this outcome performs on each candidate release and updates whenever the release changes, which is the base control's assess, document, and update-on-significant-change obligation applied at release granularity; the base is cited because RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than the assessment itself. RA-7 is claimed partial for responding to assessment and scanning findings in accordance with the program's risk tolerance, the release-level slice alongside the remediation prioritization Vulnerability and Patch Management holds and the compensating-control disposition Unpatchable/Legacy Asset Compensating Controls holds. The separation between this outcome and Unified Vulnerability Dashboard in Operations and Continuous Monitoring is deliberate and worth preserving in implementation: both aggregate findings from the same scanning and testing tools, but this one produces a score bound to a specific candidate release and consumed once by the gate deciding whether to field it, while Vulnerability Data Aggregation Across Scanning Tools maintains the continuing, post-deployment view of what is open across the fielded portfolio. Building the gate on top of that dashboard's data model is sensible, and treating the dashboard as the gate is not, because a view that changes as findings arrive cannot serve as the record of what was known at the moment a release was certified. CA-6 is deliberately not claimed: the go/no-go decision here is an engineering gate operating inside an authorization the AO has already granted, and treating a per-build promotion as the authorization act would misstate who authorized what. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under Branch Protection Policy Report.

##### Risk Scoring Model Definition

- **Description:** Define how the structured output of each upstream scanning and testing outcome is normalized, weighted, and combined into a single release risk score, and document the model, its weights, and its inputs alongside the program's other gate criteria.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) mapping. Normalization is the real work, because severity means different things to a dependency scanner, a STIG evaluation, and a penetration tester, and a model that sums raw severities across tools produces a number that moves with which tool ran rather than with how risky the release is. The weights encode program judgment, favoring exploitability and reachability over raw count and findings on externally reachable paths over internal ones, and they should be set with the AO's expectations in view, since the threshold derived from them is what the program will be held to. A tool that cannot emit machine-readable results cannot participate in the score at all, which is a constraint on tool selection upstream rather than a limitation to work around here.

##### Automated Go/No-Go Gate Enforcement

- **Description:** Enforce the promotion decision automatically by comparing each release's computed score and its individually disqualifying findings against the documented threshold, and stop the deployment when either is exceeded.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. A composite score alone is not a sufficient gate condition, since a release can stay under an aggregate threshold while carrying a finding no program would knowingly field, so the gate also holds a short list of individually disqualifying conditions (an unremediated critical on an externally reachable path, an unsigned artifact, a failed integrity check) that block regardless of score. The decision, its inputs, and the score at the moment of promotion are recorded with the release, because the certification claim is about what was known then and the same query run a month later will not reproduce it.

##### Risk Acceptance and Exception Workflow for Threshold Overrides

- **Description:** Route every request to field a release above the threshold through a recorded decision carrying the accepting authority, the specific findings accepted, the compensating controls, and an expiration, and hold promotion until that record exists.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the risk-tolerance dimension of the outcome's RA-7 (partial) mapping. A sanctioned override path is what keeps the threshold honest, because a gate with no exception is lowered instead, and a lowered threshold is a permanent decision made to solve a temporary problem. Acceptances expire and are re-decided rather than inherited by the next release, and one that persists past its expiration becomes a POA&M item through the Manage pillar rather than a standing allowance in the gate's configuration. The accepting authority is the PMO ISSE or above per the program's delegation, and it is never the engineer whose release is blocked.

#### Application Registration and Inventory Logging

- **Description:** An application the program cannot name, locate, or attribute to an owner is one nobody will patch, assess, or decommission, and Application Registration and Inventory Logging closes that gap at the moment of fielding. Register each application in the program's authoritative inventory as a condition of its deployment, keep the record current as versions and environments change, and enrich it with the ownership, criticality, and data classification downstream security processes read. Registration belongs at the certification gate because that is the last moment the information is known with certainty and the first moment anyone else needs it.
- **NIST Control Mapping:** CM-8 (partial), CM-8(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** CM-8 is claimed partial for the application as an inventoried component in its own right, a subject distinct from the compute, storage, and platform-service assets Asset Inventory and Discovery holds, the OT and legacy equipment OT/Legacy Passive Protocol-Aware Discovery holds, and the removal side Resource Decommissioning Governance holds: an application spans several of those assets and is none of them, and a host inventory that lists the servers without naming what runs on them cannot answer which system a finding affects. CM-8(1) is claimed partial for updating that inventory as part of the deployment itself rather than on a discovery cycle, which is what makes the record current by construction. CM-8(4) is deliberately not claimed even though this outcome records ownership, because the accountability enhancement is held full by Resource Tagging and Ownership Strategy; the application record carries the owner and classification values that taxonomy already defines and reconciles to them rather than establishing a competing set. Deployment Inventory Report in Operations and Continuous Monitoring consumes this record as its expected state, so an application registered here with the wrong version or environment is what that outcome reports as drift. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under Branch Protection Policy Report.

##### Application Registration in Authoritative Inventory

- **Description:** Create or update the application's record in the program's authoritative inventory as a required step of the deployment, capturing its identity, version, environment, exposed endpoints, and the source repository and build that produced it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-8(1) (partial) mapping. Registration performed by the deployment rather than requested from the team is the whole point, since an inventory maintained by asking is accurate for the applications whose teams answer and silent about the rest, and the deployment already holds every value the record needs. Linking the record back to the source repository and the build that produced it is what makes the inventory usable during an incident, because the question asked under time pressure is which running things contain a given component, and only that link answers it.

##### Inventory Record Enrichment

- **Description:** Populate each application record with its accountable owner, mission criticality, and the classification of the data it processes, drawing those values from the taxonomies the program already maintains rather than defining new ones.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The values are drawn from the classification the Data domain assigns and the owner taxonomy Resource Tagging and Ownership Strategy defines, so the application record points at those rather than restating them, which keeps a reclassification from having to be made in two places. Criticality is the field programs guess at and then rely on, since it drives incident prioritization and recovery sequencing, so it is set from the mission dependency the program has already documented rather than from the owning team's estimate of its own importance. The cadence is event-driven because ownership, criticality, and classification change on reassignment, mission change, or a change in what data the application handles rather than on a schedule.

### Operations and Continuous Monitoring

Operations and Continuous Monitoring turns the Application domain's attention from the release being assembled to the software already fielded, where the questions are what is running, what is still open against it, and whether the assumptions the build and certification gates made about it still hold. Every capability before this one answers its question once, at a fixed point in the delivery path, and those answers begin decaying the moment the artifact ships. This capability maintains the standing registers, inventories, reports, and evidence feeds that keep them current, and routes what they surface into the Manage pillar's risk, POA&M, and compliance processes rather than resolving it here.

#### Architecture Risk Tracking

- **Description:** A design weakness the program knowingly accepted stays accepted only for as long as someone can still name it, and Architecture Risk Tracking is what keeps that memory in a form the AO can read a year later. Maintain a standing register of the architecture-level risks the program's threat models identified and then accepted, partially mitigated, or deferred, carry each entry forward across releases with its current disposition and accountable owner, and report how that population moves so a risk quietly aging past its review date becomes visible before something else surfaces it. The register tracks what the design process already produced rather than re-deriving it.
- **NIST Control Mapping:** RA-7 (partial), CA-7(4) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** RA-7 is claimed partial for the response and disposition tracking applied to architecture and design-level findings, a slice distinct in both subject and time horizon from the remediation prioritization Vulnerability and Patch Management holds, the release-level disposition Deployment Risk Threshold Evaluation holds, and the compensating-control disposition Unpatchable/Legacy Asset Compensating Controls holds: those three respond to findings about an implemented thing, while these are properties of the design that survive every release built on it. CA-7(4) is claimed partial for the risk monitoring dimension of continuous monitoring, the effectiveness and change monitoring of accepted design risk over time, and it is unclaimed elsewhere in the framework; it is partial rather than full because the compliance monitoring the enhancement also names is carried by the technical compliance outcomes in this capability and by the Manage pillar's compliance capabilities. SA-11(2), SA-15, SA-15(2), and SA-15(8) are deliberately not reopened: Application Threat Modeling holds them for the practice that produces these risks, and this outcome consumes its output rather than performing any modeling of its own, which is also why an entry here points at the model that identified it instead of restating its analysis. RA-3 is likewise not reclaimed, the release-level assessment belonging to Deployment Risk Threshold Evaluation and the program-level risk register to the Manage pillar's risk capabilities, which this register feeds as the application-architecture contribution to it. Cyber-Physical System (OT/ICS) is included in Deployment Type, unlike most of this capability, on the same basis Application Threat Modeling includes it: trust boundary and data flow risk applies squarely to software that runs on or manages control systems, and a risk accepted about that software needs tracking wherever it was accepted.

##### Architecture Risk Register Maintenance

- **Description:** Record every accepted, partially mitigated, or deferred architecture risk the program's threat models produce as a register entry carrying its affected component, current disposition, compensating controls, accountable owner, and review date, and keep those entries current as later releases change the design they describe.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. Every entry gets a review date and an owner or it is not an entry, because an architecture risk with neither is indistinguishable from a note somebody wrote once, and the population of unowned, undated items is what a register accumulates when nothing forces the question. Entries reference the threat model finding that produced them rather than restating the analysis, so a re-modeled component updates one record instead of leaving two accounts of the same weakness to diverge. The cadence is event-driven because the trigger is a threat model, a design change, or a review date coming due rather than a calendar.

##### Risk Trend Reporting and Escalation

- **Description:** Report the register's movement on a fixed cadence, showing what opened, what closed, and what has aged past its review date, and escalate any risk that crosses the program's documented tolerance to the PMO ISSE and the AO.
- **Control Type:** Process
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-7(4) (partial) mapping. Movement is the reportable quantity rather than count: a register holding the same twelve risks for two years and one that closed nine and opened nine look identical as a total and describe opposite programs. Escalation needs a defined trigger written down in advance, since a risk that only escalates when someone feels strongly about it escalates according to who is in the room. The quarterly cadence suits a population that changes on design decisions rather than on scan results, and an escalation-worthy item does not wait for it.

#### STIG Risk Tracking

- **Description:** An ASD STIG evaluation describes the build that was scanned, and the findings it left open become the program's standing compliance debt the moment that build is fielded. Maintain the register of open STIG findings against the deployed application, bind each one to the POA&M item that carries its remediation milestone, and report how the population moves so a finding drifting past its milestone is escalated rather than inherited by the next release. This is the post-deployment counterpart to the pre-deployment gate check ASD STIG Compliance performs, which decides one release and keeps no register.
- **NIST Control Mapping:** CA-5 (partial), CA-7(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API
- **Security Impact:** High
- **Supplemental Guidance:** CA-5 is cited at the base because it carries no active enhancement in SP 800-53 Rev 5, CA-5(1) having been withdrawn with its content incorporated into PM-4, and it is claimed partial because this outcome owns the application-layer STIG finding register and its linkage into the plan of action, while the program-level POA&M process, milestone monitoring, and closure verification belong to the Manage pillar's Plan of Action and Milestones (POA&M) capability; the two are tracked jointly. CA-7(3) is claimed partial for the trend analysis over successive evaluation results that tells the program whether its application-layer control implementations and the cadence at which it checks them need to change, scoped to the STIG finding population rather than to the program's continuous monitoring process as a whole. CM-6 and CM-6(1) are deliberately not reopened: ASD STIG Compliance holds both for establishing the settings and evaluating conformance, and this outcome runs no second checklist evaluation, populating its register from the machine-readable result that outcome already emits. Findings tracked here also feed Unified Vulnerability Dashboard, which performs the automated cross-tool comparison of successive scan results under RA-5(6); what is added here is the POA&M binding and the reporting of that population against the program's tolerance rather than a second comparison engine. Cyber-Physical System (OT/ICS) is excluded from Deployment Type here and for the registry, deployment, dashboard, API, and evidence outcomes that follow, on the same basis Testing and Continuous Delivery and Continuous Certification to Field set out: these outcomes monitor the applications, registries, gateways, and release records of the delivery path those capabilities run, and control-system firmware and control logic reach the field by a path none of that machinery touches, so control-system software a program does build through this pipeline is monitored as ordinary application code rather than as a separate deployment type.

##### STIG Finding Register and Ongoing ConMon POA&M Linkage (Post-Deployment)

- **Description:** Maintain the register of every open ASD STIG finding on the fielded application, carrying its severity, the release it was found in, its accepted deviation record where one exists, and the identifier of the POA&M item that owns its remediation.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-5 (partial) mapping. The linkage is the substance of the activity rather than the register: a finding that appears in the scan result and nowhere in the plan of action is the failure this exists to make impossible, and it is the ordinary result of two systems maintained by two people. Populate the register from the machine-readable evaluation output rather than by transcription, since a hand-kept register is accurate on the day it is built and diverges from the next scan onward. A finding closed by a code change and a finding closed by an accepted deviation are both closed and are not the same thing, so the register records which, because an assessor asked how many findings were fixed is asking about the first.

##### STIG Risk Trend Reporting and Escalation

- **Description:** Report on a fixed cadence how the open STIG finding population changed since the last period, and escalate to the PMO ISSE and the ISSM any finding that passes its POA&M milestone or any severity band that accumulates above the program's documented tolerance.
- **Control Type:** Process
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-7(3) (partial) mapping, the reported trend being useful precisely because it answers whether the program's application-layer implementations and its checking cadence are keeping up rather than only how many items are open. Age is the field that carries the signal, since a stable count of open findings conceals whether the same items are being carried indefinitely or a steady flow is being worked and replaced. Escalation goes to the ISSM as well as the PMO ISSE because a milestone slip on an ATO condition is a change in the program's authorization posture, not an engineering scheduling matter.

#### Trusted Registry ConMon Report

- **Description:** Every push gate in this domain rests on an assumption nothing downstream verifies, that the environment pulls what it runs from the registry those gates protect. Verify continuously that deployed workloads resolve to the program's trusted registry and alert when an image arrives from anywhere else, because an operator deploying a manually pulled image bypasses container scanning, malware scanning, and signature verification in one step without failing any of them. What this report answers is where an artifact came from, not what is wrong with it.
- **NIST Control Mapping:** SR-4 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SR-4 is claimed partial for the monitoring verb the base control names alongside documenting and maintaining provenance, applied to the deployed artifact at runtime; it is a fourth slice alongside Base Image Lineage Report, which captures the inherited base layers, SBOM Generation and Enrichment, which covers the components the program assembles, and Build Provenance and Attestation (SLSA), which covers how the build was performed, and it is distinct from all three in that those record provenance when the artifact is produced while this one checks that the thing actually running still has the provenance recorded for it. SR-4(2) is not reopened, the tracking and tracing of the base image chain being held by Base Image Lineage Report. CM-14 is deliberately not claimed: the signed-component obligation is already split across three slices held by Image Signing, Signed/Verified Pipeline Definitions, and Artifact Bundle Integrity Verification, and an image from an untrusted registry that happens to carry a valid signature is still the finding this outcome exists to raise, which is a source question rather than a signature question. CM-7(5) is not claimed either, software allowlisting being owned by Endpoint Protection, nor is CM-8(3), which Deployment Inventory Report holds for the deployed-component axis. Air-Gapped/Isolated is retained because the trusted registry in that posture is a mirror inside the enclave and the same verification applies, with the added failure mode of an image hand-carried across the transfer boundary and loaded directly onto a host, which is exactly the bypass this outcome is positioned to catch. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under STIG Risk Tracking.

##### Trusted Registry Source Validation

- **Description:** Resolve the registry source of every running workload's image against the program's list of approved registries on an ongoing basis, and record each result against the deployment it describes.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. Resolution has to be by registry host and image digest rather than by tag, since a tag is a mutable pointer that can be made to read like a trusted-registry reference while resolving to content the trusted registry never held. Where the platform supports an admission controller that enforces the registry allowlist, enforce there and treat this report as the assurance that the enforcement is switched on and covers every namespace, because a preventive control nobody verifies is indistinguishable from one that was disabled for a migration and never restored. Mirrored and proxy registries need an explicit decision recorded in the approved list, as a pull-through cache is a trusted registry only if the program says which upstreams it may cache from.

##### Non-Trusted Registry Usage Detection and Alerting

- **Description:** Alert the security organization whenever a workload resolves to a registry outside the approved list, identifying the image, the namespace or host running it, and the identity that deployed it.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The deploying identity is the field that determines what happens next, because the same alert means a broken pipeline configuration when it names a build service account and something else entirely when it names a person with cluster access. The alert routes into the Operate pillar's incident handling rather than into a build queue: an untrusted image running in a fielded environment has already bypassed every build-time control the program relies on, and treating it as a pipeline defect defers the only question worth asking, which is what else that path was used for. Suppressing repeat alerts for a known-benign source is a request to add that source to the approved list, decided and recorded there rather than in the alerting rule.

#### Registry Hygiene Report

- **Description:** Registries accumulate, since every build leaves an image behind and the ones nothing references any longer are still perfectly deployable. Detect stale and orphaned images against the program's retention rules, remove what has passed its window, and report standing conformance to those rules so the registry's contents remain a bounded and explainable set. Retention has a floor as well as a ceiling, because the prior versions a rollback depends on are precisely the ones an age-based cleanup takes first.
- **NIST Control Mapping:** CM-2(3) (partial), SI-12 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Storage/Database, Application/API, Compute
- **Security Impact:** Low
- **Supplemental Guidance:** CM-2(3) is claimed partial for retaining a defined number of prior deployable versions to support rollback, the container-registry analogue of the enhancement's baseline-configuration-file subject, and it is partial because the versioned baseline and template artifacts themselves are retained in the source platform under the change-control outcomes of Development and Continuous Integration rather than in the registry. Citing the enhancement is deliberately not a reopening of CM-2, which is held at several disjoint scopes across Device and Infrastructure and by Runtime Security Baseline for the application release: the enhancement's subject is how many prior versions survive, which none of those claims addresses. SI-12 is claimed partial for managing and retaining the registry's stored content in accordance with the program's retention requirements and removing what has passed them; the control is unclaimed elsewhere in the framework and this outcome takes only the build-artifact slice, program-wide records management remaining the Manage pillar's. SI-12(3) is deliberately not cited: the disposal enhancement's techniques address sanitization to the point that recovery is infeasible, which is the Data domain's media and data disposal subject, whereas cleanup here is ordinary lifecycle deletion of build artifacts, and MP-6 is not claimed for the same reason. Security Impact is Low because an image left in the registry is not thereby deployable into a fielded environment, the deployment gates and admission checks standing between the two, but it is not negligible either, since an orphaned image can carry embedded credentials and unpatched libraries indefinitely and no scanner reports on what nothing references. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under STIG Risk Tracking.

##### Stale/Orphaned Image Detection and Cleanup

- **Description:** Identify images that no running deployment or tagged release references and that fall outside the retention window, and delete them on a scheduled basis once no rollback target depends on them.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the disposal half of the outcome's SI-12 (partial) mapping. The check is reference-based first and age-based second, because deleting by age alone is how a program discovers during an incident that the version it needs to roll back to is gone. Reachability is computed from the observed deployment state Deployment Inventory Report collects rather than from what the pipeline believes it deployed, since an image still running somewhere the pipeline has forgotten about is the one case where the two answers differ and the only case that matters. An image and the signature, SBOM, and attestations that reference it are removed together, as an attestation whose subject no longer exists is a dangling record that will eventually be read as evidence of something.

##### Registry Retention Policy Compliance Reporting

- **Description:** Report registry contents against the program's documented retention rules, showing which repositories exceed their window, which have fallen below the minimum rollback depth, and what was removed in the period.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-2(3) (partial) mapping, the rollback-depth column being the part of the report the enhancement is actually about. The retention rules are a documented program decision recorded alongside the other release and gate criteria rather than a setting discovered by reading the registry's configuration, since a rule that exists only as a tool setting cannot be assessed against and gets changed to make a cleanup job finish. Reporting what was removed matters as much as reporting what remains, because a deletion of something still referenced is the failure mode of this capability and it is silent unless the report names it.

#### Deployment Inventory Report

- **Description:** Knowing what the program authorized for deployment is a different question from knowing what is deployed, and only the second one can be put to a running environment. Collect the application versions actually running in each environment directly from the platforms running them, compare that observed state against the record the certification gate created, and raise every difference as drift. A version nobody authorized, an environment nobody expected, and a release still serving traffic months after its successor shipped are all invisible in the authorized record and obvious in the observed one.
- **NIST Control Mapping:** CM-8(2) (partial), CM-8(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute
- **Security Impact:** Moderate
- **Supplemental Guidance:** CM-8(2) is claimed partial for the automated maintenance of inventory currency and accuracy from observed runtime state, a dimension none of the existing CM-8 claimants holds: Application Registration and Inventory Logging records under CM-8(1) what the deployment declared it was installing, and Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery hold the base-control obligation for the device and platform estate, so what is added here is the environment's own account of which application release it is running. It is partial because that account covers the application-deployment axis rather than the full component inventory the enhancement contemplates. CM-8(3) is claimed partial as a third independent slice of automated unauthorized-component detection, split by subject rather than by mechanism from the active discovery Asset Inventory and Discovery performs and the passive protocol-aware fingerprinting its OT sibling performs: an unauthorized application version running on a fully inventoried, fully managed, fully compliant host is invisible to both of those and is precisely what drift detection here surfaces. CM-8 base and CM-8(1) are deliberately not reopened, and CM-8(4) is held full by Resource Tagging and Ownership Strategy, so the ownership attribution on a drift finding is resolved through that taxonomy. CM-2 and CM-6(1) are likewise not reclaimed: Runtime Security Baseline evaluates a candidate release against the baseline before it ships, which is a settings-conformance question about a specific release, while this outcome asks which release is present at all, and a release that passed that check remains drift if it is running where it was never authorized to run. CA-7 is not claimed here, the application status reporting slice of the base control being held by Unified Vulnerability Dashboard. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under STIG Risk Tracking.

##### Deployed Version/Environment Inventory Collection

- **Description:** Collect the running application version, image digest, environment, and host or namespace from each deployment platform continuously, and write the result into the program's authoritative inventory as observed state held alongside the authorized record.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-8(2) (partial) mapping. Observed and authorized state are stored as separate fields on the same inventory record rather than one overwriting the other, because an inventory that accepts whatever the environment reports as the truth has stopped being able to detect drift and has become a mirror of it. Collection reads the platform's own API rather than the pipeline's record of what it deployed, since the pipeline can only report what it believes it did and every interesting divergence is a case where that belief is wrong. In an air-gapped enclave the collection runs inside the boundary and its output crosses out with the program's other reporting, which makes collection frequency the constraint rather than reachability.

##### Inventory Drift Detection

- **Description:** Compare observed deployment state against the authorized record on every collection cycle, and raise each unmatched version, unexpected environment, and missing deployment as a drift finding routed for disposition.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CM-8(3) (partial) mapping. Three drift classes deserve different handling and are worth separating in the finding: a version running that was never authorized, an authorized version running somewhere it was not authorized to run, and an authorized deployment that has silently disappeared. The first is a potential incident and routes to incident handling, the second is a configuration failure that routes to the owning team, and the third is an availability question the program may already know about. The disposition that must never be available is closing a drift finding by updating the authorized record to match what was found, which converts a drift detector into an inventory refresher and produces a permanently clean report.

#### Unified Vulnerability Dashboard

- **Description:** Each scanning and testing outcome in this domain reports truthfully about one narrow surface, and none of them describes the application, which is why an engineer asked what is currently open against a fielded system has to visit eight consoles to answer. Aggregate the findings those outcomes produce into one continuously updated store, correlate them so that one weakness reported by three tools is one item and an exposure path that exists only across tools becomes visible, and present the result as a prioritized view the program's stakeholders read instead of the individual tools. What this outcome holds is the standing posture of the fielded portfolio rather than a certification decision about any single release.
- **NIST Control Mapping:** RA-5(6) (full), RA-5(10) (full), CA-7 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Compute, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** RA-5(6) is claimed full for the automated comparison of the results of successive scans, which this outcome centralizes for the whole domain, and RA-5(10) is claimed full for correlating the output of the program's scanning tools to determine the presence of multi-vulnerability and multi-hop exposure, which is the substance of the aggregation activity rather than a byproduct of it. Both enhancements are unclaimed elsewhere in the framework, so this outcome opens them cleanly: the several RA-5 base claimants, Container Scanning, DAST, Dependency Review, Endpoint Detection, and Vulnerability and Patch Management, each cite the base explicitly on the grounds that RA-5's enhancements address cadence, breadth and depth, privileged access, and trend analysis rather than the scanning surface they establish, and RA-5(4) is held full by External Attack Surface Management and is not reopened. No RA-5 base claim is taken here, because this outcome performs no scanning of its own and claiming the base would double-count surfaces its inputs already hold. CA-7 is claimed partial for the security status reporting element of the base control, scoped to the application portfolio's vulnerability posture, an independent slice alongside the identity and account-management slice AMP Compliance Verification holds, with program-wide continuous monitoring across all control families remaining the Operate pillar's. The separation from Deployment Risk Threshold Evaluation is stated from that outcome's side and holds from this one: both read the same tool output, but that outcome computes a score bound to one candidate release and consumed once by the gate deciding whether to field it, while this one maintains the continuing view of what is open across everything already fielded, and a view that changes as findings arrive cannot serve as the record of what was known at the moment a release was certified. STIG results reach this view through the register STIG Risk Tracking maintains, and this outcome determines nothing about a finding that its sources did not already determine. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under STIG Risk Tracking.

##### Vulnerability Data Aggregation Across Scanning Tools

- **Description:** Ingest the machine-readable output of every scanning and testing outcome in the domain into a common finding schema, deduplicate the findings that describe the same weakness in the same component, and correlate across sources so that exposure paths no single tool reports become visible.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-5(6) and RA-5(10) mappings. Normalization is where the build succeeds or fails, and the hard part is component identity: without a common identifier such as a package URL, a CPE, or an image digest, the same vulnerable library reported by the dependency scanner, the image scanner, and the SBOM tooling stays three findings, and a count that triples when a tool is added measures tool coverage rather than risk. Scan results are stored per run and appended rather than overwritten, because the trend comparison the outcome claims requires the prior run to still exist. A tool that cannot emit machine-readable output cannot participate at all, the same constraint the release gate's scoring model imposes upstream, which makes it a tool-selection requirement rather than a problem to be solved here. It is Automate rather than Visualize because this is the ingestion and correlation pipeline underneath the views its sibling activities present, and it produces no view of its own.

##### Unified Risk Scoring and Prioritization View

- **Description:** Present the aggregated findings as a ranked view driven by exploitability, reachability, asset criticality, and remediation-clock status, so that the order the list is worked in reflects program risk rather than raw severity counts.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The weighting reuses the model Risk Scoring Model Definition documents for the release gate rather than introducing a second one, because a program with two risk scores that disagree has neither, and the difference between the two uses is what the score is computed over and when, not how a finding is weighed. Ranking has to be actionable to be worth building, which means the top of the list resolves to a component, an owner, and a fix rather than to a severity band; a view whose first screen is a set of counts sends every reader back to the tool that produced them. Criticality is read from the application records Application Registration and Inventory Logging maintains rather than estimated here.

##### Dashboard Access and Stakeholder Reporting

- **Description:** Give the PMO ISSE, ISSM, development teams, and the AO scoped access to the cut of the view each one needs, and issue a recurring posture report generated from the same data so the program's written status statements and its dashboard cannot disagree.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Visualize
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Monthly)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping, the reporting element of the base control being what turns an available view into a delivered status. Audiences need genuinely different cuts, a development team wanting its own components with fixes attached and the AO wanting the portfolio's aging and trend, and serving both from one screen produces a screen neither reads. Access is scoped rather than open, because a complete, current, ranked list of what is exploitable in a fielded system is a targeting document, and the same aggregation that makes it useful to the program makes it useful to anyone else who reaches it. The recurring report is generated from the store rather than assembled by hand, so the figures briefed and the figures displayed have one source.

#### Runtime API Inventory and Governance

- **Description:** Schema-driven testing can only attack the interfaces a schema declares, so the endpoints that matter most are often the ones no contract mentions: the debug route left enabled, the internal service quietly reachable from outside, the version-one API nobody retired. Discover the APIs actually answering requests in the running environment, reconcile them against the declared contract, and enrich every surviving entry with the owner, data classification, and authentication method that determine how it must be governed. Then hold the environment to that inventory at the gateway, so an interface that is not in it does not remain reachable.
- **NIST Control Mapping:** SA-11(6) (partial), CM-7(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Network Infrastructure
- **Security Impact:** High
- **Supplemental Guidance:** SA-11(6) is claimed partial as the completion of the forward reference API Security Testing makes: that outcome reviews the exposed interfaces a schema declares before deployment and defers the undeclared ones here, and the two are tracked jointly before the enhancement can be treated as satisfied. CM-7(1) is claimed partial as a third independent claimant of the review-and-disposition function, disjoint in surface from both existing ones: Unapproved Service Usage Monitoring and Alerting enumerates running services on agentable hosts against the permitted-service policy, and Insecure Services and Protocols observes protocols on the wire, while an undeclared HTTP route inside an authorized application, served by an authorized process over an approved protocol, is invisible to both and is exactly what this outcome identifies; the retire-or-govern disposition is owned here, following the independent-claim pattern those two outcomes established. AC-3 and AC-6 are deliberately not claimed for the gateway enforcement, since the gateway enforces authorization the Identity domain establishes rather than establishing any of it, the same position API Security Testing takes, and the SC-5 family is not reopened for rate limiting. CM-8(4) is not claimed for the ownership field, the accountability enhancement being held full by Resource Tagging and Ownership Strategy, which the API record reconciles to rather than duplicating. AC-4 and its enhancements are not claimed either: the Network domain's data-flow claims govern flows between security domains, whereas this outcome's subject is which interfaces exist, who owns them, and whether they were ever declared. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under STIG Risk Tracking.

##### Shadow/Undocumented API Discovery

- **Description:** Discover the API endpoints actually serving traffic by observing gateway, service-mesh, and load-balancer telemetry, and flag every route no published schema declares as an undocumented interface requiring disposition.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries both of the outcome's mappings. Discovery works by observation rather than interrogation, because an endpoint that answers only its own callers, is reachable only from inside the mesh, or responds only to an undocumented header will never appear in a crawl and will appear in traffic the first time it is used. Superseded API versions are the most common finding and the easiest to wave through, and they are also where the weakest authorization logic in the application usually lives, since the reason the version was replaced is frequently the reason it should not still be answering. A route seen once and never again is still a finding, as an endpoint used annually is exposed continuously.

##### API Inventory Enrichment

- **Description:** Record for each inventoried API its accountable owner, the classification of the data it carries, and the authentication and authorization method it enforces, drawing those values from the taxonomies the program already maintains rather than defining new ones.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** These three fields are recorded because each answers a different question asked under time pressure: who to call, what was exposed, and whether it was exposed to anyone at all. Classification comes from the Data domain's assignment and ownership from the taxonomy Resource Tagging and Ownership Strategy defines, so the API record points at those rather than restating them. An API whose authentication method is recorded as unknown is not an API with no authentication, it is an API nobody has looked at, and the two are worth distinguishing in the record because the second is a task and the first is a finding. The cadence is event-driven because these values change when ownership moves, when the data handled changes, or when the authentication method is altered, none of which follows a calendar.

##### API Gateway Runtime Policy Enforcement

- **Description:** Enforce at the gateway that every reachable route is an inventoried one, applying the authentication, authorization, and rate-limiting policy its inventory record specifies and refusing traffic to routes with no record.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** Default-deny at the gateway is what converts the inventory from a report into a control, since without it the discovery activity produces a list that grows faster than anyone retires from it. Roll out in observe-then-enforce order, running the policy in report mode long enough to find the legitimate routes the inventory is missing, because a default-deny switched on against an incomplete inventory takes production down and teaches the program to leave it off. Policies are expressed through the same engine Policy-as-Code Evaluation deploys rather than as gateway-specific configuration, which keeps one statement of the rule rather than one per gateway. It is Level 2 because the mandatory obligation is that undeclared interfaces be found and dispositioned, which discovery and enrichment satisfy, while enforcement is what makes their recurrence structurally difficult; an application reached without a gateway in front of it satisfies the outcome through discovery and disposition alone and records that architectural fact rather than leaving the activity open.

#### Vulnerability Disclosure Program

- **Description:** Someone outside the program will eventually find a weakness in something the program fields, and the only variable is whether they have a way to report it. Publish a disclosure policy stating what the program authorizes a researcher to test, what it commits to in return, and where a report goes, then triage what arrives against a defined clock and coordinate publication with the reporter. A finding that arrives through an unclear or unanswered channel does not disappear, it goes somewhere else.
- **NIST Control Mapping:** RA-5(11) (full)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS)
- **Affected Components:** Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** RA-5(11) is claimed full because the enhancement's obligation, establishing a public reporting channel for vulnerabilities in the organization's systems and components, maps onto this outcome part for part, and it is unclaimed elsewhere in the framework, so this outcome opens it cleanly. RA-7 is deliberately not claimed: a validated report is dispositioned through the remediation prioritization Vulnerability and Patch Management holds and the risk-acceptance path Deployment Risk Threshold Evaluation holds, and this outcome supplies the finding rather than a third slice of the response. This is distinct from Penetration Testing, which holds CA-8 for testing the program commissions against a scope it defined and scheduled, whereas reports here arrive unscheduled from parties under no engagement, which is what makes the intake channel and the response clock the substance of the control. IR-6 is not claimed for the intake channel either, since an externally reported weakness is a finding until validation shows it was exploited, at which point handling transfers to the Operate pillar's incident process rather than remaining here. Applicability is worth deciding explicitly during tailoring: a program whose entire footprint is isolated from public networks offers a researcher nothing to discover or test, and the AO is likely to tailor RA-5(11) out on that basis, which is why Air-Gapped/Isolated is excluded from Deployment Type and is the one exclusion in this capability resting on external reachability rather than on the delivery path. Cyber-Physical System (OT/ICS) is included, unlike the rest of this capability, because a researcher's report is not bounded by the delivery path the program's own tooling instruments: a finding concerning fielded control-system software arrives through the same channel and is triaged through the same workflow as any other.

##### Vulnerability Disclosure Policy Publication and Researcher Intake Channel

- **Description:** Publish a disclosure policy naming the systems in scope, the testing a researcher is authorized to perform, the program's response commitments, and a monitored intake channel, and operate that channel so a report reaches a named recipient rather than an unread mailbox.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-5(11) (full) mapping. The safe-harbor statement determines whether the channel is ever used, because a researcher weighing whether to report a finding to a Government program is weighing legal exposure, and a channel published without that assurance collects very little. Where researchers look is where the policy has to be, which in practice means a security.txt file at the well-known path and the program's public site rather than a page reachable only from an internal portal. Scope and authorization language is settled with counsel and the PSO before publication, since stating what testing is authorized against a Government system is not a determination the PMO ISSE makes alone. The channel is continuous because it is operated rather than issued, and the policy itself is revised when the program's external footprint changes.

##### Reported Finding Triage and Disposition Workflow

- **Description:** Validate each received report against the fielded system within a defined acknowledgment and triage window, rate it using the program's existing severity scheme, and route confirmed findings into the same remediation and POA&M path an internally discovered finding takes.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The clock is the commitment the program is judged on, and a published five-day acknowledgment answered in six weeks has produced a finding about the program rather than closed one about the system. Duplicate, out-of-scope, and non-reproducible reports receive a written disposition too, because the reporter cannot tell the difference between a report that was assessed and rejected and one that was never read, and only one of those outcomes keeps the channel working. Confirmed findings enter the existing remediation register rather than a parallel one, so a researcher-reported issue and a scanner-reported issue compete for the same capacity on the same terms instead of being worked on urgency of embarrassment.

##### Researcher Acknowledgment and Coordinated Disclosure Timeline

- **Description:** Agree a disclosure date with the reporter at triage, keep them informed as remediation proceeds, and credit them at publication unless they decline.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The timeline is negotiated rather than imposed, since the reporter is under no obligation to wait and the only leverage the program has is the credibility of its own progress reporting. A classified or otherwise restricted program will be unable to confirm details publicly, which is a reason to agree early what can and cannot be said rather than to go quiet, because silence is what converts a coordinated disclosure into an uncoordinated one. Credit costs the program nothing and is most of what a researcher is working for, and a program that withholds it will find its next finding published before it is reported.

#### Compliance Evidence Collection Automation

- **Description:** The artifacts an assessor asks for already exist across this domain as scan results, gate decisions, approval records, attestations, and conformance reports, scattered across the tools that produced them and accurate only as of the day each was generated. Collect those artifacts automatically as they are produced, tag each to the control or controls it supports, and track how current each one is so an expired artifact surfaces before an assessor finds it. This is the Application domain's feed into the Manage pillar's program-level evidence repository rather than a second repository standing beside it.
- **NIST Control Mapping:** CA-7(6) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Air-Gapped/Isolated
- **Affected Components:** Application/API, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** CA-7(6) is claimed partial for ensuring the accuracy, currency, and availability of monitoring results through automated mechanisms, scoped to the evidence the Application domain's capabilities produce; the Manage pillar's Compliance Evidence Collection and Retention capability aggregates this and the other pillars' feeds into the program-level repository and owns retention, and the two are tracked jointly. The control tagging performed here records which control an artifact was produced in support of, in the same design-intent sense the NIST Control Mapping field carries throughout the outline (Section 5.4); it does not make the artifact compliance evidence on its own, and the implementation statements, assessment results, and control status that constitute the evidentiary record remain in the separately maintained JSIG traceability artifact and the SSP this pipeline feeds. CA-5 and PM-4 are not claimed, the plan of action being the Manage pillar's process with the application-layer STIG slice held by STIG Risk Tracking, and CA-7(1) is not claimed because collecting an artifact automatically is not an independent assessment of it. SI-12 is not claimed here either: the retention half of the evidence lifecycle belongs to the Manage pillar's repository, and the SI-12 slice this capability does hold is the registry housekeeping under Registry Hygiene Report. Cyber-Physical System (OT/ICS) is excluded from Deployment Type on the capability-wide basis set out under STIG Risk Tracking.

##### Automated Evidence Artifact Collection and Control Tagging

- **Description:** Collect each evidence artifact the domain's capabilities emit at the moment it is produced, store it with the release, environment, and timestamp it describes, and tag it to the control or controls that artifact supports.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: High; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's CA-7(6) (partial) mapping. Collecting at production time is the whole distinction between this and an evidence drill: an artifact regenerated the week before an assessment demonstrates that the tool still runs, not that the control operated across the period being assessed, and the second is what was asked. Tags are derived from the NIST Control Mapping values the outline's outcomes already carry rather than assigned by hand per artifact, which keeps one statement of what supports what and makes a mapping change propagate instead of being re-entered. Artifacts are stored immutably with their generating context, since an evidence record that can be edited after the fact is worth exactly what its weakest write permission allows.

##### Evidence Freshness/Staleness Tracking

- **Description:** Assign each evidence type a validity window derived from the cadence of the activity that produces it, and flag every artifact and every control whose most recent artifact has passed that window.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the currency dimension of the outcome's CA-7(6) (partial) mapping. The signal worth acting on is at the control rather than at the artifact, because a control whose most recent evidence is nine months old is indistinguishable, from outside, from a control that stopped operating nine months ago, and that is the finding the program wants to reach before an assessor does. Validity windows are read from each producing activity's own ConMon Activity value rather than set independently, so a quarterly review produces evidence that expires quarterly and nobody has to maintain a second schedule. A control with no artifact at all is a distinct and more serious state than one with a stale artifact, and the tracking reports the two separately.

##### Evidence Export Pipeline (feeds separately-maintained RMF traceability artifact)

- **Description:** Export the tagged, current evidence set in a structured format the program's traceability artifact and its assessors consume directly, on a defined cadence and on demand ahead of an assessment.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The export exists because the FSSDF is not the traceability artifact and is not becoming one: this pipeline hands design-intent mappings and the artifacts behind them to the record that carries implementation statements and control status, and the boundary is what keeps the outline architectural. OSCAL is where the format decision earns its keep, since a structured control-oriented export is consumable by the traceability artifact, the SSP tooling, and an assessor's own tools without a transcription step at each hop. The flow is one-way: a correction belongs in the system that produced the artifact and re-exports from there, because an evidence set edited downstream and an evidence set exported upstream will disagree, and the disagreement will be found during an assessment.

## Machine Learning

Machine Learning addresses the security of machine learning systems across their full lifecycle, carrying the development-to-deployment discipline established for conventional software into risks that are specific to ML. Threats such as data poisoning, model extraction, adversarial inputs, and membership inference are not covered by a conventional application security program, so this domain treats them directly. Its scope spans scoping and design, data engineering, experimentation, training pipeline security, continuous training, model serving, validation, certification to field, and operational monitoring. Data-engineering and training controls guard the integrity of training data and pipelines through poisoning detection, label and dataset lineage verification, and signed artifacts and AI bills of materials, while several controls inherit provenance and classification decisions from the data pillar rather than redefining them. Serving and validation controls protect the deployed model through input and output validation, extraction and abuse monitoring, jailbreak and prompt-injection testing, adversarial robustness testing, and red teaming. Operational monitoring then tracks model and data drift and sustains registry hygiene, closing the loop back to retraining when the model's behavior moves away from its validated baseline. Where an AI system acts autonomously on the program's behalf rather than only answering a request, the bounded, attributable identity that governs what it may do is an identity concern rather than a model concern, and lives in the Identity domain's AI Agent Identities (complements machine learning domain's serving and validation controls) rather than being redefined here.

### Scoping, Requirements, and Design

Scoping, Requirements, and Design settles what an ML system is allowed to be before a dataset is assembled or a training run is launched: whose data may be used and under what privacy constraints, which model the program will build on and what is actually known about where it came from, how well that model has to hold up under adversarial pressure, and which ML-specific threats the design has to answer for. Two prerequisites this capability depends on are inherited rather than restated here: every dataset entering an ML training or evaluation pipeline must carry a chain of custody back to its declared origin, and every such dataset must carry classification and sensitivity labels that are present and current before use, since a substituted or poisoned training set is an origin problem before it is a model problem and a model trained on mislabeled data inherits the wrong handling requirements for the rest of its service life. Both controls are defined and enforced in the Data domain, respectively under Data Provenance and Lineage Verification and Data Discovery, Labeling, and Classification, and are not restated as outcomes of their own here. No enforcement lives here: the pipelines, gates, and runtime protections that carry the remaining decisions out belong to Data Engineering and the capabilities that follow it.

#### Privacy Requirements Definition

- **Description:** Privacy Requirements Definition establishes what the program is permitted to do with personal information in an ML context, where the usual assumption that data can be deleted on request breaks down because a trained model retains what it learned from a record long after the record itself is gone. Determine the authority and purpose limits governing the personally identifiable information in scope, specify which de-identification, anonymization, or differential privacy techniques the training and inference paths must apply and at what parameters, and baseline the resulting requirement set under formal approval. Later capabilities implement these requirements; this outcome decides what they are.
- **NIST Control Mapping:** PT-2 (partial), PT-3 (partial), RA-8 (partial), SI-19 (partial), SI-19(4) (partial), SI-19(6) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** This is the first outcome in the framework to claim the PT family, and it is claimed here rather than in the Data domain because the privacy question an ML system raises is not the one conventional data handling answers: a record can be removed from a store, and what a model learned from it cannot. PT-2 is claimed partial for the determination of the authority under which the information in scope may be processed at all, and PT-3 partial for the purpose limits that determination carries, since data lawfully collected for one purpose is not automatically available to train a model serving another. Both cite the base control because the enhancements under each address data tagging and automated enforcement, mechanisms the Data domain's classification and ABAC outcomes provide rather than work this requirements outcome performs. RA-8 is claimed partial for the privacy risk assessment that establishes which regulatory regimes and data categories are in scope, and it has no enhancements in SP 800-53 Rev 5, so the base citation is already the maximum available specificity. SI-19 is claimed partial for the de-identification requirement this outcome sets, SI-19(4) partial for the removal, masking, or replacement of direct identifiers, and SI-19(6) partial for the differential privacy parameters where the program elects that technique; all three cover the deciding half of the control, the applying half being carried by the Data Engineering capability's PII Detection and Redaction/Anonymization in Training Data, and the two are tracked together. Data minimization is deliberately not claimed here: it is held by the Data domain's Data Minimization Requirement Definition under the DMP, and this outcome consumes that decision rather than issuing a competing one. Cyber-Physical System (OT/ICS) is included in Deployment Type on the domain-wide basis that ML models are routinely fielded to sensor, imaging, and autonomy stacks on or adjacent to control systems, where a computer vision model's training corpus carries identifiable imagery as readily as an enterprise dataset does; every outcome in this capability is design-time reasoning that precedes and does not depend on the hosting decision, which is why all five environments are listed throughout, and the siblings below cite this basis rather than restating it.

##### Privacy Requirement Derivation from Data Classification and Regulatory Scope

- **Description:** Determine which regulatory regimes and data categories apply to the datasets and inference inputs in scope, and derive from the Data domain's assigned classifications a numbered set of privacy requirements the ML system must satisfy.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's PT-2 (partial), PT-3 (partial), and RA-8 (partial) mappings, and its cadence is triggered by a new data source entering scope or a change in the model's intended use rather than by a calendar. Purpose compatibility is the question most often skipped: a dataset the program already holds and is already authorized to store is not thereby authorized to train a model serving a different mission, and settling that in writing costs far less before the training run than after it.

##### Differential Privacy/Anonymization Requirement Definition

- **Description:** Specify which de-identification technique applies to each data category in scope, whether removal or masking of direct identifiers, generalization, or differential privacy, and state the parameters and the utility floor the chosen technique has to meet.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-19 (partial), SI-19(4) (partial), and SI-19(6) (partial) mappings. It is Level 2 as written and rises to Level 1 for any program whose tailored baseline includes SI-19 because the system processes personally identifiable information, since the technique decision is then a precondition for training rather than an improvement on it. Stating a utility floor alongside the privacy parameter is what keeps the requirement enforceable: a privacy budget set without regard to the accuracy the mission needs gets relaxed under schedule pressure, and a budget no achievable model can meet is indistinguishable from no budget at all. The technique named here is applied by the Data Engineering capability, so a parameter written without consulting the engineers who have to hit it is a requirement in name only.

##### Privacy Requirement Sign-Off and Baseline

- **Description:** Obtain approval of the completed privacy requirement set from the accountable authority and the program's privacy stakeholders, then place it under version control as the baseline that data engineering, training, and serving work is measured against.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** Baselining carries more weight for privacy requirements than for most requirement classes, because a dropped one does not produce a defect that can be patched: a model trained on data it should never have seen has to be retrained from a clean corpus, and the cost of that discovery scales with how long the model has been in service. Where the program has a privacy office or a designated privacy official, that reviewer is a required signatory rather than an optional one, since confirming the PT-2 authority determination is theirs to do.

#### Model Selection and Justification

- **Description:** Model Selection and Justification records why the program is building on one particular model rather than another, and what it knowingly accepted in choosing it. Define the security criteria a candidate architecture, vendor, or pretrained checkpoint has to meet, assess each candidate against its supply chain exposure, its licensing terms, and what its producer discloses about training corpus and origin, then document the resulting choice and its residual risks for approval. A model adopted without this record leaves the program unable to answer, later, what it was relying on when it decided to trust the weights.
- **NIST Control Mapping:** RA-3(1) (partial), SA-4 (partial), SR-5(2) (partial), SR-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact
- **Security Impact:** Moderate
- **Supplemental Guidance:** RA-3(1) is claimed partial for the supply chain risk assessment performed on a candidate model, its producer, and its declared training corpus, a distinct claim from the base RA-3 mapping Deployment Risk Threshold Evaluation holds, which scores a candidate release of the program's own software rather than an externally sourced component. SR-5(2) is claimed partial for assessing a model prior to selection, acceptance, or update, the same enhancement Dependency Review claims for software components in a manifest, split here by artifact class: a set of foundation model weights is not resolvable from a package index, exposes no dependency graph a scanner can walk, and is assessed against its producer's disclosures rather than its contents, so the two assessments share the enhancement and share nothing operationally, and both are tracked before it can be treated as satisfied. SR-6 is claimed partial for the assessment of the model supplier itself, distinct from the assessment of the artifact, with the base control cited because SR-6(1) addresses testing and analysis of delivered elements rather than review of the supplier. SA-4 is claimed partial for the security functional and assurance criteria a candidate model must satisfy to be eligible, a separate slice from the Application domain's Security Requirements Definition claim under the same control, which produces those criteria for software the program specifies and has built rather than for a model it adopts; the base control is cited on the reasoning that outcome already records, its enhancements governing what a developer must deliver back rather than how criteria are specified. Contractual flow-down of any of these criteria to a vendor belongs to the Manage pillar's third-party and supply chain governance rather than to this outcome. Security Impact is Moderate rather than High because the record informs and constrains the choice without verifying anything itself, and the verifying function is held by Model Provenance and Integrity Verification. Cyber-Physical System (OT/ICS) is included on the domain-wide basis set out under Privacy Requirements Definition.

##### Model Architecture/Vendor Selection Criteria Definition

- **Description:** Define, before candidates are shortlisted, the security criteria a model architecture, vendor, or pretrained checkpoint must satisfy to be eligible, covering disclosed training data, licensing terms, update and support commitments, and the evidence the producer is willing to provide.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-4 (partial) mapping. Writing the criteria before candidates are on the table is the whole point, since criteria drafted after a team has already prototyped against a particular model reliably describe that model. Evidence availability deserves to be an explicit criterion rather than an assumed one, because a great many capable models ship with no disclosed corpus, no signed artifacts, and no support commitment, and a program that discovers this after selecting one has already given up its leverage.

##### Model Risk Assessment

- **Description:** Assess each shortlisted model against its supply chain exposure, its license terms and the obligations those impose on derived models, and what its producer discloses about the origin and composition of the corpus it was trained on.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-3(1) (partial), SR-5(2) (partial), and SR-6 (partial) mappings. Licensing is a security question here and not only a legal one, because several widely used open-weight licenses impose use restrictions and derived-model obligations that constrain what the program may field and to whom, and discovering that after fine-tuning is expensive. An undisclosed training corpus is the normal case rather than the exception for foundation models, so the assessment records what the producer will and will not attest to and treats the unattested portion as accepted risk, rather than stalling on evidence that is not going to arrive.

##### Selection Justification Documentation and Approval

- **Description:** Record the selected model, the alternatives considered, the criteria each was measured against, and the residual risks accepted in choosing it, and route that record for the accountable authority's approval.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** The alternatives considered are the part of the record that retains value over time: a justification naming only the winner cannot be reassessed when the chosen model is later found to carry a defect or its license changes, whereas one naming the runners-up and why they lost tells the program where to go next. This record is also the input to any later decision to replace the model, which is why it is versioned alongside the model rather than filed once at selection and forgotten.

#### Model Provenance and Integrity Verification

- **Description:** Where Model Selection and Justification decides which model to trust, this outcome checks that trust against the bytes the program actually received. Validate that a pretrained or foundation model came from the publisher it claims and through the distribution path the program approved, and verify the artifact's hash or signature against the publisher's declared value before the checkpoint is loaded anywhere. Model weights are an executable-equivalent input to the systems that load them, so a checkpoint pulled from a public hub without either check is unreviewed third-party content admitted straight into the inference path.
- **NIST Control Mapping:** SI-7(15) (partial), SR-4 (partial), SR-4(3) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SR-4 is claimed partial for documenting and maintaining the provenance of an externally sourced model artifact, a fourth provenance slice alongside the three the Application domain's Development and Continuous Integration capability holds: SBOM Generation and Enrichment for what an artifact contains, Base Image Lineage Report for what it was built on, and Build Provenance and Attestation (SLSA) for how it was produced. The slice is distinct because a model's provenance question concerns a corpus and a training run the program did not perform and usually cannot inspect, not a build it controls, and all four are tracked together against the control. SR-4(3) is claimed partial for validating that the received artifact is genuine and unaltered, the same enhancement Build Provenance and Attestation (SLSA) claims for the program's own builds, split here by artifact class: the check runs against a publisher's declared digest or detached signature rather than against a builder identity the program's own pipeline asserted. SI-7(15) is claimed partial because a model checkpoint is cryptographically authenticated before it is loaded, which is the enhancement's mechanism, split by artifact class from the container image claim Image Signing holds. CM-14 is deliberately not claimed: preventing the installation of an unsigned component is enforcement this design-stage outcome specifies but does not perform, and the enforcing claims belong to the Experimentation capability's Signed/Hashed Reference Models and the Development and Continuous Integration capability's Training Artifact Signing, for models the program itself produces. Air-Gapped/Isolated is listed because both checks apply inside an enclave, with the caveat that a publisher's transparency log or revocation endpoint is unreachable there, so the trusted digest and public key have to be carried in and pinned as part of the artifact's approved import rather than resolved at verification time. Cyber-Physical System (OT/ICS) is included on the domain-wide basis set out under Privacy Requirements Definition.

##### Model Source/Provenance Validation (pretrained/foundation model origin)

- **Description:** Establish that a pretrained or foundation model originates from the publisher it claims and reached the program through an approved distribution path, and record that origin against the specific checkpoint version in use.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. The heading's qualifier is doing real work: this is provenance for models the program obtained rather than trained, and the lineage of models the program produces itself is tracked by the Experimentation and Development and Continuous Integration capabilities. Naming the approved distribution path matters as much as naming the publisher, because the common failure is not a forged model but a legitimate one pulled from a mirror, a community re-upload, or a fine-tune of the original that carries the same name.

##### Model Artifact Hash/Signature Verification

- **Description:** Verify the model artifact's cryptographic hash or signature against the publisher's declared value before the checkpoint is loaded into any training, evaluation, or serving environment, and refuse the artifact on mismatch.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-4(3) (partial) and SI-7(15) (partial) mappings, and it is tagged Automate because the check runs as an enforced step in the artifact intake and load path rather than as a comparison someone performs by hand at download time. Verifying at load rather than only at first download is what closes the interval in which a substituted file in a shared artifact store would go unnoticed. Serialization format is a related exposure the hash does not address, since a checkpoint in a format that executes code on load is dangerous even when it verifies correctly; the program's approved formats are named alongside the verification requirement here, and the scanning that enforces them is held by the Development and Continuous Integration capability's Model Artifact Malware/Unsafe-Deserialization Scanning.

#### Robustness Requirements Definition

- **Description:** Robustness Requirements Definition sets the standard a model has to meet under adversarial and degraded conditions, stated concretely enough that a later test can pass or fail against it. Derive the required robustness properties from the ML threat model and from how much the mission depends on the model's output being correct, then write the acceptance criteria and the testing scope that will demonstrate them. A model held only to accuracy on clean data has been measured against the one condition an adversary will not present it with.
- **NIST Control Mapping:** RA-9 (partial), SA-15(1) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Application/API
- **Security Impact:** Moderate
- **Supplemental Guidance:** RA-9 is claimed partial for the criticality analysis that establishes how much the mission depends on a given model's output being correct, which is what sets the robustness bar; it has no enhancements in SP 800-53 Rev 5, so the base citation is already the maximum available specificity. SA-15(1) is claimed partial because defining measurable quality metrics at the start of development and requiring evidence they are met is exactly what a robustness acceptance criterion is, applied to adversarial and degraded-input performance rather than to defect density. This outcome writes the criteria and defines what testing must cover, while the testing itself is performed by the Validation and Continuous Delivery capability, whose Robustness Threshold Validation Against Acceptance Criteria consumes this baseline directly; the two are tracked together before either control is treated as satisfied. Robustness is deliberately kept separate from accuracy, because a model can meet every clean-data performance target the program set and still fail on inputs perturbed in ways a human would not notice, and only a criterion written against perturbed inputs will surface that before fielding. Security Impact is Moderate rather than High because the criteria constrain and enable testing without blocking anything themselves, the blocking function being held by the validation capability that tests against them. Cyber-Physical System (OT/ICS) is included on the domain-wide basis set out under Privacy Requirements Definition, and it carries more weight here than elsewhere in this capability, since a robustness failure in a model driving a physical process has consequences a retraining cycle cannot undo.

##### Robustness Requirement Derivation from Threat Model and Use Case Criticality

- **Description:** Derive the robustness properties the model must exhibit from the threats ML Threat Modeling identified and from an assessment of how much the mission depends on that model's output being correct.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) mapping and is the consuming half of a dependency on ML Threat Modeling, which owns the threats themselves and their quality. Criticality is the variable that keeps the requirement proportionate: a model ranking search results and a model classifying a target do not warrant the same robustness investment, and deriving both from one blanket standard either overbuilds the first or underbuilds the second.

##### Robustness Acceptance Criteria and Testing Scope Definition

- **Description:** State the measurable thresholds the model must meet under adversarial perturbation, distribution shift, and degraded input, and define the attack classes, perturbation budgets, and datasets the robustness testing has to cover.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-15(1) (partial) mapping. Naming the attack classes and perturbation budgets in advance is what makes a later test result interpretable, since robustness measured against an unbounded or unspecified attacker is a number with no meaning, and a model can be made to look robust by testing it only against the attacks it happens to resist. The criteria are handed to the Validation and Continuous Delivery capability as its testing scope rather than re-derived there, which is why they are versioned with the requirements baseline.

#### ML Threat Modeling

- **Description:** An ML system's attack surface includes moves with no analogue in conventional software: an adversary who poisons a training corpus, reconstructs a model by querying it, crafts an input that flips its output, or infers whether a specific record was in its training set. Adopt a threat taxonomy that names these classes explicitly, require a threat model built on that taxonomy as a condition of passing design review, and convert every accepted finding into a tracked remediation item with a named owner. This outcome is the ML counterpart to the Application domain's threat modeling practice, scoped to the threats that practice's taxonomy does not reach rather than replacing it.
- **NIST Control Mapping:** SA-11(2) (partial), SA-15 (partial), SA-15(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Application/API, Storage/Database
- **Security Impact:** High
- **Supplemental Guidance:** SA-11(2) is claimed partial for the threat modeling of the ML system, a third slice of the enhancement alongside the two the Application domain holds: Application Threat Modeling covers the threat modeling half for conventional software, the Application domain's testing capability covers the vulnerability analysis half, and this outcome covers threat classes neither reaches, since no application threat model built on STRIDE or PASTA produces a data poisoning or membership inference finding. SA-15 is claimed partial for the documented ML threat taxonomy and the standard a completed ML threat model must meet, split by subject from the conventional-software process definition Application Threat Modeling holds and from the policy-authoring process Policy-as-Code Evaluation holds under the same control. SA-15(2) is claimed partial for the tracked path from an ML threat model finding to an owned backlog item, split by finding class from that enhancement's claim under Application Threat Modeling; all three splits are tracked together before the respective controls can be treated as satisfied. SA-15(8) is deliberately not claimed here: reuse of prior threat and vulnerability information is one practice the program runs across both taxonomies, Application Threat Modeling holds it, and ML models are added to that same repository rather than to a separate one. Findings leave this outcome in two directions, as tracked remediation items owned by the ML engineering team and as inputs to Robustness Requirements Definition, which owns any resulting change to what the model must withstand. Where the program fields AI systems that act on its behalf rather than only answering queries, the threats arising from that agency are modeled here, while the bounded, attributable identity constraining what such a system may do is the Identity domain's AI Agent Identities. Cyber-Physical System (OT/ICS) is included on the domain-wide basis set out under Privacy Requirements Definition.

##### ML-Specific Threat Taxonomy Adoption

- **Description:** Adopt and document a threat taxonomy covering the ML-specific attack classes, including training data poisoning, model extraction, adversarial examples, membership and attribute inference, and model supply chain compromise, and define what a completed ML threat model must contain.
- **Control Type:** Documentation
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** One-Time
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping. Adopting a published taxonomy such as MITRE ATLAS or the OWASP machine learning and large language model risk lists is preferable to authoring one, because a program-written taxonomy tends to enumerate the threats its authors already know and the value of the exercise lies in the ones they do not. What a completed model must contain carries more weight than which taxonomy is named: an ML threat model has to identify the training data sources and who can influence them, the query interface and who can reach it, the trust placed in any pretrained base, and the consequence of a wrong output, or the design review has nothing to evaluate against.

##### Threat Model Creation at Design-Review Gate

- **Description:** Require a completed ML threat model built on the adopted taxonomy before an ML system passes design review, and require it to be revisited whenever the training data sources, the base model, or the exposure of the inference interface changes.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-11(2) (partial) mapping and is the point at which the practice becomes non-optional. Each re-review trigger is chosen because it moves the threat picture rather than only the model's performance: a new data source moves the poisoning surface, a swapped base model moves the supply chain surface, and a widened inference interface moves the extraction and inference surface. Where an ML system is a component of a larger application, this model is reviewed at that application's design gate rather than at a separate one, so a team is not asked to attend two design reviews for one design.

##### Threat-Model-Finding-to-Backlog Conversion

- **Description:** Open a tracked backlog item for each accepted ML threat model finding, assigning it an owner, a severity, and a remediation target date before the design review is recorded as passed.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Low
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SA-15(2) (partial) mapping. ML findings route to owners in more directions than their application counterparts do, which is the practical difference from the equivalent activity in the Application domain: a poisoning finding lands on the data engineering work, an extraction finding on whoever controls the serving interface, and a base model trust finding on the selection decision, so an unassigned finding here usually means the owner has not been worked out rather than that the finding is low severity. Findings that change what the model must withstand, rather than how it is built, are also routed to Robustness Requirements Definition.

### Data Engineering

Data Engineering is where the decisions the preceding capability recorded stop being requirements and start being enforced, applied to the corpus itself as it is sourced, ingested, and staged for training. Its outcomes guard four properties of that corpus: that the samples come from origins the program has agreed to trust and carry no adversarially seeded content, that the labels attached to them are what a legitimate labeling process produced, that the personal information the privacy baseline restricted is transformed before a model can learn it, and that the exact dataset state behind any given training run can be identified afterward. All of it runs upstream of the training run, because a defect admitted at this stage is not repaired by anything the training, validation, or serving capabilities do later: it is fitted into the weights, and removing it means retraining from a clean corpus.

#### Data Poisoning Prevention and Detection

- **Description:** A poisoned corpus yields a model that behaves correctly on everything an evaluator thinks to test and incorrectly on the one input the adversary selected, so training data has to be handled as untrusted input rather than as program data. Restrict ingestion to sources inside a declared trust boundary, screen candidate datasets for the statistical signatures that seeded or manipulated samples leave behind, and hold suspect samples out of the run instead of letting a scheduled retrain consume them. Detection alone is not the control here: the boundary that limits what can reach the pipeline at all is what makes the screening tractable.
- **NIST Control Mapping:** SI-7(1) (partial), SI-7(5) (partial), SI-10(5) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Storage/Database, Compute
- **Security Impact:** High
- **Supplemental Guidance:** SI-10(5) is claimed partial for restricting training data ingestion to registered sources and approved serialization formats, and it is the first SI-10 enhancement claimed anywhere in the framework. It deliberately does not reopen the SI-10 base, which is already held at two runtime scopes, Web Application Firewall for edge request filtering and API Security Testing for pre-deployment verification of an application's own validation: training data ingestion is a third and entirely separate input surface, arriving as bulk datasets on a pipeline schedule rather than as requests on a socket, and the enhancement's trusted-source-and-approved-format mechanism describes it more precisely than the base's general intent. SI-7(1) is claimed partial for the integrity check performed on a candidate corpus before it is admitted to a run, split by subject from the Device and Infrastructure domain's Endpoint File Integrity Monitoring, which carries the same enhancement for a host's file, directory, and registry surface; the two share the enhancement and share nothing operationally, and both are tracked together. SI-7(5) is claimed partial for the automated quarantine and run-halt that follow a discovered integrity violation, an enhancement unclaimed elsewhere in the framework. SI-4 is deliberately not claimed despite the family's superficial fit: every SI-4 slice in this file monitors a live system for events and indicators as they occur, whereas this outcome inspects a static dataset at rest before it is used, and stretching the family to cover corpus screening would blur a distinction the Operate pillar depends on. This outcome is also distinct from the Validation and Continuous Delivery capability's Data Poisoning Testing, which measures how susceptible a trained model is to poisoning as an attack technique, and from the Continuous Training capability's Retraining Data Integrity Checks, which applies to the feedback data of an already fielded model. Cyber-Physical System (OT/ICS) is included on the domain-wide basis set out under Privacy Requirements Definition, which extends cleanly to this capability because training happens upstream of and independently of where the resulting model is fielded.

##### Training Data Source Validation and Trust Boundary Definition

- **Description:** Draw the trust boundary around the training data pipeline, register every approved source with its owner and ingestion path, and reject at ingestion any dataset that does not resolve to a registered source in an approved serialization format.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping and is tagged Automate because the source check runs as an enforced condition in the ingestion path rather than as a review someone performs on a dataset request. It consumes rather than duplicates the Data domain's Data Provenance and Lineage Verification: that outcome establishes where a dataset came from, and this one decides which origins the ML pipeline will accept and enforces the decision. Scraped and community-hosted corpora are the case worth deciding explicitly rather than by default, since a dataset anyone can contribute to is a source with no owner to hold accountable. Format restriction belongs here alongside source restriction because a dataset serialized in a format that executes code on load is a compromise of the pipeline itself before it is ever a poisoning question.

##### Statistical/Anomaly-Based Poisoning Detection

- **Description:** Screen each candidate corpus for the distributional, nearest-neighbor, and duplication signatures that seeded or manipulated samples produce, and flag the individual samples and clusters that fall outside the expected profile for adjudication.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping, and its cadence is driven by the assembly of a candidate corpus rather than by a calendar. It is Level 2 rather than Level 1 because the detection is probabilistic and a clean baseline is needed before any deviation means anything, whereas the source restriction its sibling performs is deterministic and is the mandatory floor. A negative result is not evidence of a clean corpus: a well-constructed backdoor trigger can occupy a fraction of a percent of the samples and sit comfortably inside the expected distribution, which is why this screen is a second layer behind the trust boundary rather than a substitute for one.

##### Poisoned Sample Quarantine and Retraining Trigger

- **Description:** Hold flagged samples out of the training set automatically and fail the run rather than training on a corpus pending adjudication, and open a retraining decision for any already-trained model whose corpus a later screen finds contaminated.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-7(5) (partial) mapping, the automated-response dimension that separates a detection capability from a control. The backward-looking half is the one programs omit: excluding a sample from the next run does nothing about the model already serving traffic that learned from it, and answering which models those are depends on Dataset Lineage and Version Control's record of which snapshot fed which run. Quarantined samples are retained rather than deleted, since a suspected poisoning attempt is evidence and its pattern is what tunes the screen that missed the rest of it.

#### Label Integrity Verification

- **Description:** Labels are the supervision signal, so a corrupted label set teaches the wrong answer as effectively as a corrupted sample does, and it costs an adversary or an underperforming vendor considerably less to produce. Establish which labeling services, tools, and annotator populations the program accepts label output from and how their submissions are authenticated, then audit each labeled dataset for the schema violations, annotator disagreement, and class-level anomalies that degraded or manipulated labeling leaves behind. This is also the failure most likely to arrive without an attacker, since an annotation contract measured on throughput erodes quietly and the model absorbs the result either way.
- **NIST Control Mapping:** SI-10 (partial), SR-6 (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** SI-10 is claimed partial for checking the validity of the label values entering the training pipeline, a third slice of the base control alongside Web Application Firewall's edge request filtering and API Security Testing's pre-deployment verification, all three tracked together. The base is cited rather than an enhancement because SI-10(5) is held by the sibling outcome Data Poisoning Prevention and Detection for the source-and-format dimension of the same ingestion path, and none of the remaining enhancements, which address manual override, error resolution, predictable behavior, timing interactions, and injection prevention, describe semantic label validity more precisely than the base's check-the-validity-of-information-inputs intent. SR-6 is claimed partial for the assessment of an external labeling supplier, a second slice alongside the model-supplier assessment Model Selection and Justification holds, with the base cited for the reason that outcome already recorded, SR-6(1) addressing testing and analysis of delivered elements rather than review of the supplier. Security Impact is Moderate rather than High because most label corruption degrades measured accuracy in ways evaluation surfaces on its own, whereas the targeted case designed to survive evaluation is a poisoning pattern the sibling outcome screens for; the two screens run over the same corpus and neither subsumes the other, since one asks whether a sample belongs and the other whether its label does. Cyber-Physical System (OT/ICS) is included on the basis set out under Data Poisoning Prevention and Detection.

##### Labeling Source/Pipeline Trust Verification

- **Description:** Establish which labeling services, tools, and annotator populations the program accepts labels from, assess each external labeling supplier against the program's supply chain criteria, and authenticate label submissions to the source that produced them.
- **Control Type:** Process
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Annual)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SR-6 (partial) mapping. Outsourced and crowdsourced annotation is the normal case for anything at corpus scale, which puts an anonymous, high-turnover population in direct control of what a model is taught, and the assessment records what the supplier will attest to about its annotators and its own access controls rather than assuming an answer. Authenticating the submission path matters as much as vetting the supplier, because without it a relabeling performed by an unauthorized party is indistinguishable from a legitimate correction, and label edits arrive continuously in a way the original delivery does not.

##### Label Consistency/Anomaly Auditing

- **Description:** Audit each labeled dataset for values outside the declared label schema, disagreement between annotators on the same item, and class distributions that deviate from the expected baseline, and return the failures for relabeling before the dataset is released to training.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Periodic (Event-Driven)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping and is tagged Automate because the audit runs as a gate on dataset release rather than as a sampling review an engineer performs by hand. Overlapping a portion of items across annotators, and seeding a holdout of items whose correct label is already known, are what make disagreement and degradation measurable at all; an audit run only against the delivered labels can find schema violations but cannot find a labeler who is consistently and confidently wrong. Class distribution deviation is the cheapest of the three signals and the one most likely to catch a label-flipping attempt, since flipping enough labels to move a model's decision boundary also moves the class balance it was expected to have.

#### Training Data Privacy Controls

- **Description:** The privacy requirements baselined during design take effect here, at the point where records become training inputs and remain recoverable only until the weights are fitted. Apply the de-identification, masking, generalization, or differential privacy technique that baseline assigned to each data category before a corpus reaches a training run, and restrict the raw, pre-transformation stores to the narrow population with a demonstrated need to work with unredacted records. Those raw stores are the highest-value target in the pipeline, since they hold the originals of everything every downstream consumer only ever sees transformed.
- **NIST Control Mapping:** AC-3(11) (partial), SI-19 (partial), SI-19(4) (partial), SI-19(6) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Storage/Database, Identity Platform
- **Security Impact:** High
- **Supplemental Guidance:** The three SI-19 citations are the applying half of the joint claim Privacy Requirements Definition opened from the deciding side: that outcome determines which technique and which parameters apply to each data category, and this one executes them against the corpus. SI-19 is partial for the de-identification actually performed, SI-19(4) partial for the removal, masking, or replacement of direct identifiers as executed, and SI-19(6) partial for the differential privacy mechanism applied at the parameters the baseline set; neither outcome is independently sufficient for any of the three, and both are tracked together before any of them can be treated as satisfied. AC-3(11) is claimed partial for restricting access to the repositories holding raw, pre-transformation training data as a designated information type, which is the enhancement's exact mechanism, and it is the first AC-3(11) claim in the framework, distinct from AC-3(2) held by AI Agent Identities, AC-3(7) held by the privileged and non-privileged access control outcomes, and AC-3(13) held by Adaptive, Risk-Based Access Control. AC-6 is deliberately not reopened: the framework's least-privilege joint claim governs which entitlements a principal holds in general, whereas the claim here is the designation of a specific repository class as restricted, which is what the enhancement addresses. SC-28 is likewise not claimed, encryption of these stores at rest being the Data domain's, and the detection patterns and sensitivity labels this outcome's scanning consumes come from that domain's DLP and classification tooling rather than from a second stack fielded here, which is what the heading annotation on the first activity records. Cyber-Physical System (OT/ICS) is included on the basis set out under Data Poisoning Prevention and Detection, and it is not a marginal case: imagery and telemetry captured from a fielded sensor carry identifiable content as readily as an enterprise dataset does.

##### PII Detection and Redaction/Anonymization in Training Data (complements data pillar DLP/classification)

- **Description:** Scan each dataset entering the training pipeline for the personal information categories the privacy baseline identified, and apply that baseline's assigned redaction, masking, generalization, or differential privacy technique to each category before the dataset is released for training.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's SI-19 (partial), SI-19(4) (partial), and SI-19(6) (partial) mappings and closes the applying half of the joint claim with Privacy Requirements Definition's Differential Privacy/Anonymization Requirement Definition, which selected the technique and set the parameters this activity has to hit. The transformation runs before the first copy into any training store rather than on the way out of one, because a redaction applied downstream leaves the untransformed original sitting in whatever intermediate storage the pipeline used to get there. Free text, imagery, and audio are where detection degrades: pattern matching finds a structured identifier reliably and finds an identifying description or a face in the background of a training image far less so, so the residual is recorded as accepted risk against the baseline rather than reported as full coverage.

##### Access Control on Raw Training Data Stores

- **Description:** Restrict access to the raw, pre-transformation training data repositories to a named minimum population with a documented need for unredacted records, and re-attest that population on a defined cadence.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** None
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Periodic (Quarterly)
- **Level of Effort:** Moderate
- **Cost:** One-Time: Low; Recurring: Low
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AC-3(11) (partial) mapping. The entitlements themselves are issued and revoked through the Identity domain's lifecycle outcomes rather than through a mechanism built here; what this activity owns is designating the raw stores as a restricted information type and deciding who may be near them. Broad exploratory access for the data science team is the failure this addresses, since access granted for a legitimate feature-engineering question rarely gets removed when that question is answered, and the population with standing access to unredacted records drifts upward until it is indistinguishable from the whole program. It is not tagged Automate because standing access enforcement is configuration of the access control plane rather than a pipeline-integrated gate that replaces a manual review.

#### Dataset Lineage and Version Control

- **Description:** Reproducing a training run a year later requires the exact dataset state that fed it, not the source it was drawn from, and those two stop being the same thing the moment the source is updated. Snapshot each dataset immutably at the state a training run consumes it, identify the snapshot by its content, and record which snapshot fed which run so any fielded model traces back to the precise data it learned from. This is deliberately narrower than data provenance: provenance answers where a dataset came from, and this outcome answers which frozen state of it produced a specific set of weights.
- **NIST Control Mapping:** AU-10(1) (partial), AU-10(2) (partial)
- **Deployment Type:** Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated
- **Affected Components:** ML Model/Artifact, Storage/Database
- **Security Impact:** Moderate
- **Supplemental Guidance:** This outcome is not a second claim on general data provenance. The chain of custody from a dataset back to its declared origin is owned and enforced by the Data domain's Data Provenance and Lineage Verification, which this capability inherits rather than restates, as the preceding capability's opening paragraph records; what is defined locally here is the training-run binding, which no data-domain control produces because it does not exist until an ML pipeline consumes a dataset. AU-10(1) is claimed partial for binding the identity of the producing source and pipeline run to the snapshot at a strength sufficient to make the association non-repudiable, and AU-10(2) partial for the means by which an authorized reviewer later determines and validates that binding. Both enhancements are available precisely because the Identity domain's AI Agent Identities cites AU-10 at the base level for agent action attribution and records that its enhancements narrow to binding an information producer's identity to produced data, which is not that outcome's subject and is exactly this one's; the two are different subjects under one family rather than a shared slice. SR-4 is deliberately not claimed: the framework's four provenance slices all concern supply chain artifacts entering or produced by a build, and a fifth slice for datasets would restate the inherited Data domain dependency instead of describing the reproducibility concern this outcome actually owns. SI-12 is likewise not claimed, the build-artifact retention slice being held by Registry Hygiene Report and program-wide records management belonging to the Manage pillar; snapshot retention here is an implementation detail of the binding rather than a separate claim. Security Impact is Moderate because the outcome blocks nothing on its own and its value is realized during investigation and remediation, though the retraining trigger under Data Poisoning Prevention and Detection cannot identify which fielded models consumed a contaminated corpus without it. Cyber-Physical System (OT/ICS) is included on the basis set out under Data Poisoning Prevention and Detection.

##### Dataset Versioning and Immutable Snapshotting

- **Description:** Snapshot each dataset at the state a training run consumes it, store the snapshot under a content-derived identifier in a repository that permits no in-place modification, and bind the producing pipeline run's identity to the snapshot as it is written.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 1 (Mandatory, required for ATO)
- **ConMon Activity:** Continuous
- **Level of Effort:** Moderate
- **Cost:** One-Time: Moderate; Recurring: Moderate
- **Time Estimation:** Short-term (1–3 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-10(1) (partial) mapping. A content-derived identifier is what makes the version claim checkable rather than asserted: a dataset edited in place under a name someone assigned it still answers to that name, while the same edit under content addressing produces a different identifier and announces itself. Storage cost is the real reason programs skip snapshotting, so the retention window is set against the service life of the models trained on a snapshot rather than a flat calendar, which keeps the copies that could still be needed and expires the ones that cannot. It complements the Development and Continuous Integration capability's Reproducibility Controls, which pin the code, dependencies, and environment of a run, and neither delivers reproducibility without the other.

##### Lineage Tracking (source-to-training-run traceability)

- **Description:** Record for every training run which dataset snapshots it consumed and which upstream sources and transformations produced them, and make that record queryable in both directions, from a fielded model back to its data and from a suspect source forward to the models it reached.
- **Control Type:** Technical
- **Cross-Cutting Discipline:** Automate
- **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
- **ConMon Activity:** Continuous
- **Level of Effort:** High
- **Cost:** One-Time: Moderate; Recurring: Low
- **Time Estimation:** Medium-term (3–6 months)
- **Supplemental Guidance:** This activity carries the outcome's AU-10(2) (partial) mapping. The heading's qualifier is a permanent disambiguation rather than a scope hint: it distinguishes this record, which runs from a source through a snapshot to a specific training run, from the Data domain's data lineage, and dropping it would invite exactly the confusion the outcome exists to avoid. The forward query is the one that earns the build: any program can eventually reconstruct what a single model was trained on, but answering which of forty fielded models touched a source that turned out to be compromised, on the day that is asked, is only possible if the edges were recorded as they were created. It is not tagged Visualize, since the deliverable is a queryable record consumed by investigation and retraining decisions rather than a dashboard.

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
#### Retrieval-Augmented Generation (RAG) and Vector Store Security
##### Retrieval Corpus Access Control and Source Trust Boundary Definition
##### Retrieval Corpus Poisoning Detection
##### Source-Document-to-Embedding Access Control Preservation
##### Embedding Inversion Resistance Testing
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
#### Attribute-Based Data and Application Access Enforcement (ABAC)
##### Attribute and Policy Schema Definition
##### Policy Decision Point/Policy Engine Deployment
##### Policy Enforcement Point Integration at Data and Application Access Paths
##### Classification-to-Attribute Mapping and Policy Testing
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
##### Data Retention and Disposition Schedule Definition (per data/classification type)
##### Data Minimization Requirement Definition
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
#### Post-Quantum Cryptography Readiness
##### Cryptographic Inventory for PQC Migration
##### CNSA 2.0 Algorithm Transition Planning
##### Crypto-Agility Design Requirements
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
