# Security Architecture and Design Document (SADD) — [Program Name]

> Produced per the SABER framework (`security-framework` repo), which defines the SADD as RMF's missing "Step 2.5: Design" — the artifact a PMO ISSE produces by applying the SABER's pillar/domain/capability/outcome hierarchy against the program's AO-scoped, JSIG-tailored requirement set. This instance fills in the `SADD-TEMPLATE.md` scaffold for an example program with a High/Moderate/Moderate categorization, a High-tier privacy overlay, and a cloud-only deployment footprint.
>
> **What this document is, and is not:**
> - **Not the JSIG requirements traceability artifact.** This records design intent — which outcome is meant to satisfy which control — not implementation narratives, assessment results, or continuous monitoring status. Those live in the separately maintained traceability artifact and, downstream, the SSP.
> - **Not the Security Implementation Plan.** No specific tools, vendors, or products are named here. Tool/product selection and rollout sequencing happen downstream, in the Security Implementation Plan.
> - **Not the SSP.** This states what the program will build; the SSP records what it built.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[Program Name]` |
| SADD Version | 0.1 |
| Date | 2026-09-15 |
| Prepared By | `[PMO ISSE name/role]` |
| Approved By | `[approving authority per the program's policy hierarchy]` |
| Classification / Handling | `[marking]` |
| Security Categorization | High / Moderate / Moderate (HMM) — see Section 2; controls are selected per-value under CNSSI 1253, not a collapsed single baseline |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | 2026-09-15 | `[name]` | Initial draft, scoped to a High/Moderate/Moderate categorization with a High-tier privacy overlay, cloud-only deployment |

> Append a new row for every revision significant enough to warrant one; never edit or renumber a prior row. A SADD is a living document — revise it whenever the AO retailors the requirement set, an overlay is applied, the categorization changes, or the fielded architecture diverges from what this document describes.

---

## 1. Purpose and Scope

This SADD translates the AO-tailored, JSIG-scoped requirement set for `[Program Name]` into an implementable security architecture, applying the SABER framework's POMAV model (Protect, Operate, Manage, Automate, Visualize). It sits between RMF Step 2 (Select — the tailored requirement set) and RMF Step 3 (Implement — the Security Implementation Plan), and its own boundary ends where implementation begins: no specific tool, cloud service, or product is named anywhere in Section 5.

The program is categorized High/Moderate/Moderate under FIPS 199 / CNSSI 1253, carries a High-tier Privacy Overlay, and is fielded entirely on cloud infrastructure — no on-premises, hybrid, cyber-physical (OT/ICS), or air-gapped/isolated footprint. Section 2 and Section 3 detail the categorization and scoping basis this design is built against; Section 5 works through every SABER leaf outcome the program's stated deployment and component footprint places in scope.

**Boundary case-outs.** Personnel and physical security (facility access, environmental controls, background investigation and clearance management, and the insider threat program) are explicitly outside this SADD's scope, per the SABER's own boundary — those control families belong to the Program Security Officer (PSO) under JSIG, a role distinct from the ISSM/ISSE scope this document covers. Cryptographic hardware/HSM, removable media, wireless/RF infrastructure, all OT/ICS-specific components (industrial protocol filtering, OT/ICS zone-conduit segmentation, OT/ICS passive monitoring, OT/legacy device identity, and OT/ICS devices generally), general-purpose managed/mobile end-user devices (as opposed to VDI and PAW), and base/fine-tuned model training concerns are also out of scope for this program, per its stated Affected Components footprint (Section 3).

---

## 2. System Categorization and Tailoring Basis

| Element | Value |
|---|---|
| FIPS 199 / CNSSI 1253 Impact Level — Confidentiality | High |
| FIPS 199 / CNSSI 1253 Impact Level — Integrity | Moderate |
| FIPS 199 / CNSSI 1253 Impact Level — Availability | Moderate |
| Control Baseline Basis | High/Moderate/Moderate (HMM), applied per-value rather than collapsed to a single high-water-mark baseline (see note below) |
| AO / SCA Tailoring Basis | `[cite the tailoring decision record / memo this SADD is built against]` |

The High/Moderate/Moderate (HMM) rating reflects a program where unauthorized disclosure carries the most severe consequence of the triad while unauthorized modification or loss of availability, though still significant, is comparatively less severe. Unlike FIPS 199's own high-water-mark rule for general-purpose federal information systems, CNSSI 1253 does **not** collapse HMM to a single overall "High" baseline applied uniformly to every control. Instead, CNSSI 1253 Appendix D assigns each NIST SP 800-53 control and enhancement to the specific Confidentiality, Integrity, and/or Availability value(s) it protects against, so a confidentiality-oriented control (e.g., SC-28, protection of information at rest) is selected at this program's High value, while an integrity- or availability-oriented control (e.g., CP-9, system backup; SI-7, software/information integrity) is selected at this program's Moderate value. The AO/SCA tailoring identified below, and the specific control/enhancement citations carried through Section 5's outcome blocks and rolled up in Section 7's Control Mapping Coverage Summary, reflect that per-value assignment — not a flattened High baseline. Where a leaf outcome in Section 5 cites a control whose CNSSI 1253 value-assignment sits at Moderate rather than High, that is expected and correct under HMM, not an inconsistency to reconcile away.

**Applicable overlays.**

| Overlay | Applies? | Notes |
|---|---|---|
| SAP-Specific Overlay(s) | No | |
| Classified Information Overlay | No | |
| Privacy Overlay (Low / Moderate / High) | Yes — High | Based on the sensitivity of PII the program processes, not the system's own C/I/A categorization; drives privacy-specific control enhancements layered onto the per-value HMM control selection described in Section 2, not onto a single collapsed baseline. The only overlay applicable to this program. |
| Intelligence Community (IC) Overlay | No | |
| Space Platform Overlay | No | |
| Cloud Computing Overlay | No | |
| Cross Domain Solution (CDS) Overlay | No | |

> **Adjacent compliance regimes, not CNSSI overlays.** Accessibility (Section 508 / the Rehabilitation Act) is a real, often-mandatory requirement for a fielded system, but it is not selected through CNSSI 1253's overlay mechanism the way the overlays above are. Track it (and anything similarly adjacent — environmental, safety, export control) separately: `[note applicable adjacent regimes and who owns them here, or reference where the program tracks them]`

---

## 3. Architecture Overview

`[Program Name]` is fielded entirely on commercial or Government cloud infrastructure, with no on-premises, hybrid, cyber-physical, or air-gapped component. Its security architecture spans the full cloud compute, storage, network, identity, and application/API surface, extends into AI/ML systems built on third-party and self-hosted foundation models (with no in-house base-model training or fine-tuning), and includes virtual desktop infrastructure and privileged access workstations as its human endpoint surface rather than general-purpose managed or mobile devices. `[Add a pointer to an architecture diagram here if one exists; detail belongs in Section 5, this is the orientation a reader gets before descending into it.]`

**Deployment footprint for this program:**
- [x] Cloud
- [ ] On-Premises
- [ ] Hybrid
- [ ] Cyber-Physical System (OT/ICS)
- [ ] Air-Gapped/Isolated

**Affected Components footprint for this program.** Checked sub-values are in scope; a parent category checked with some sub-values unchecked means the program fields that category narrowly, per the exclusions noted:

- [x] **Compute**
    - [x] Virtual Machine/Server
    - [x] Container
    - [x] Container Orchestration Control Plane
    - [x] Serverless/Platform Service
    - [ ] Cryptographic Hardware/HSM
    - [x] Cloud Account/Subscription/Tenant Boundary
- [x] **Storage/Database**
    - [x] Database Service
    - [x] Object/File Storage
    - [x] Artifact/Model Registry
    - [ ] Removable Media
    - [x] Message Queue/Event Stream
    - [x] Cache
    - [x] Search Index
    - [x] Analytics/Warehouse Service
    - [x] Vector Store/Embedding Index
    - [x] Security Information and Event Management (SIEM) Platform
    - [x] Secrets Vault
    - [x] Backup/Archive Repository
- [x] **Network Infrastructure**
    - [x] Routing/Switching Fabric
    - [ ] Wireless/RF Infrastructure
    - [x] Segmentation Policy
    - [x] Network Firewall
    - [x] Load Balancer/Reverse Proxy/API Gateway
    - [x] Web Application Firewall
    - [x] DDoS Protection
    - [x] Intrusion Detection/Prevention System (IDPS)
    - [x] Service-Native/Resource-Level Firewall
    - [x] DNS Infrastructure
    - [x] Remote Access/VPN Gateway
    - [x] Network Access Control (NAC)
    - [x] Private Connectivity/Dedicated Circuit
    - [x] Managed Service Network Integration
    - [x] Cross-Domain/Boundary Transfer
    - [ ] Industrial Protocol Filtering (OT DPI)
    - [ ] OT/ICS Zone-Conduit Segmentation (IEC 62443)
    - [ ] OT/ICS Passive Network Monitoring
    - [x] Network Telemetry/Monitoring Platform
- [x] **Identity Platform**
    - [x] Directory/Platform Core Infrastructure
    - [x] Identity Lifecycle and Governance
    - [x] Human Authentication
    - [x] Cloud Workload/Native Platform Identity
    - [x] Application and Service Account Identity
    - [x] AI Agent Identity
    - [ ] OT/Legacy Device Identity
    - [x] Privileged Access Management
    - [x] PKI/Certificate Authority
    - [x] External/Federated Trust
- [x] **Device/Workstation**
    - [ ] Managed Device (Laptop/Desktop)
    - [ ] Mobile Device
    - [x] Virtual Desktop Infrastructure (VDI)
    - [x] Privileged Access Workstation (PAW)
- [x] **Application/API**
    - [x] First-Party/Custom Application Code
    - [x] Third-Party Dependency (Embedded Library/Package)
    - [x] Self-Hosted Third-Party Application (COTS)
    - [x] API/Interface Contract
    - [x] Client-Side/Browser-Executed Code
    - [x] Third-Party Runtime Service Dependency
    - [x] Infrastructure-as-Code (IaC)
    - [x] CI/CD Pipeline
- [x] **AI/ML System**
    - [x] Third-Party API Model
    - [x] Self-Hosted Model
    - [ ] Base/Pretrained Model
    - [ ] Fine-Tuned Model
    - [x] Foundation Model
    - [x] Embedding Model
    - [x] Retrieval-Augmented Generation (RAG)
    - [x] AI Agent
    - [x] Prompt/Instruction Layer
    - [x] AI Interface/Inference Endpoint
- [ ] **OT/ICS Device**
    - [ ] Industrial Controller/SCADA
    - [ ] Legacy IT (Unpatchable, Non-Industrial)
    - [ ] Edge/Embedded AI Device

**POMAV summary:**

| Element | Role in this program |
|---|---|
| **Protect** (Zero Trust Protections) | All six domains are in scope: Identity (minus OT/legacy device identity), Device and Infrastructure (minus cryptographic hardware/HSM and general-purpose managed/mobile devices — VDI and PAW only), Network and Environment (minus wireless/RF and all OT-specific network controls), Application (fully in scope), Artificial Intelligence (fully in scope for third-party/self-hosted foundation models, RAG, and agents — minus base-model and fine-tuning-specific outcomes), and Data (fully in scope, minus removable media). |
| **Operate** (Defensive Cyber Operations) | Detection, Response, Recovery are all in scope for the program's cloud footprint; outcomes scoped only to OT/ICS or wireless-specific monitoring are excluded. |
| **Manage** (Mission Assurance Management) | Governance, Risk, Compliance are all in scope; personnel/physical-specific content is excluded as PSO-owned. |
| **Automate** (cross-cutting) | Rolled up per domain in Section 5's outcome blocks and summarized in Section 8 once the Security Implementation Plan tags individual activities. |
| **Visualize** (cross-cutting) | Rolled up per domain in Section 5's outcome blocks and summarized in Section 8 once the Security Implementation Plan tags individual activities. |

---

## 4. Reusable Outcome Block (pattern used throughout Section 5)

Every SABER leaf outcome selected into this program's architecture uses this pattern. Fields mirror the SABER's own Outcome-Level Metadata Methodology; Activity-level fields (Control Type, Cross-Cutting Discipline, Maturity Model, ConMon Activity, Level of Effort, Cost, Time Estimation) are deliberately not populated here — those belong in the Security Implementation Plan once tool/sequencing decisions are made.

###### `[Outcome ID, e.g. ID-1.1]`: `[Outcome Title]`

**Design Intent:** `[What this outcome requires, in this program's terms.]`

**NIST Control Mapping:**
- `[Control ID (full/partial)]` — `[why full or partial, and if partial, what other outcome(s) carry the rest]`

**Deployment Type:** `[Cloud, with any nuance the source text gives for that case]`

**Affected Components:** `[the in-scope Affected Components this outcome touches]`

**External Dependencies:** `[systems, services, or common-control providers this outcome's design assumes]`

**Security Impact:** `[Low / Moderate / High]`

---

## 5. Pillar, Domain, and Capability Design

### Protect (Zero Trust Protections)

#### ID: Identity

##### ID-1: Identity Platform and Management

###### ID-1.1: Identity Proofing and Enrollment

**Design Intent:** The program establishes trustworthy identity at the moment a person or entity first enters the environment, before any credential is issued or access is granted. Proofing rigor is calibrated to the sensitivity of what the identity will reach, subjects are verified through sponsorship/nomination and corroborating evidence, and the vetted identity is bound to the program's authoritative source of record. Conditions that force re-proofing are defined so that assurance established at enrollment does not silently expire.

**NIST Control Mapping:**
- **IA-12 (full):** overall satisfaction of the base proofing-and-verification requirement, delivered jointly by assurance-level determination, sponsorship/verification, and binding to the authoritative source.
- **IA-12(1) (full):** an authorized sponsor or nomination is made a condition of registration.
- **IA-12(2) (partial):** narrows to the identity-evidence collection step of sponsorship/verification.
- **IA-12(3) (partial):** narrows to the identity-evidence validation step of the same activity.
- **IA-4 (partial):** the identifier-assignment portion of binding to the authoritative source.
- **IA-4(4) (full):** contractor, foreign national, and non-organizational status marking uniquely identifies individuals by organization-defined status characteristic.
- **AC-2(1) (partial):** automated creation and enabling of the baseline account the moment enrollment completes.

**Deployment Type:** Cloud. Proofing and enrollment is a human process performed against the program's cloud-hosted authoritative source of record.

**Affected Components:** Identity Lifecycle and Governance.

**External Dependencies:** None identified in source text.

**Security Impact:** High. This rating assumes a Moderate/High baseline; a Low-impact baseline may tailor IA-12(2)/IA-12(3) out per program-specific AO tailoring under the Control Mapping Methodology.

**Activities:**

- **ID-1.1.1: Identity Assurance Level Determination**
    - **Description:** Determine the Identity Assurance Level (IAL1, IAL2, or IAL3) required for each identity population from the consequences of a proofing failure for that population, per the NIST SP 800-63 digital identity risk assessment, and document the determination criteria in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The IAL determined here is recorded in the AMP alongside the independently-selected AAL from Assurance-Level-to-Resource-Sensitivity Mapping (User Authentication Controls), since a population may legitimately carry, for example, IAL2 with AAL3.

- **ID-1.1.2: Sponsor/Nomination and Identity Verification**
    - **Description:** Verify each subject's claimed identity through an authorized sponsor or nomination together with corroborating evidence commensurate with the assigned assurance level.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)

- **ID-1.1.3: Binding to Authoritative Source**
    - **Description:** Bind each vetted identity to the program's authoritative system of record so that every downstream credential and entitlement derives from a single trusted anchor.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Establishes the initial anchor at enrollment; that anchor is kept current afterward by Authoritative Source Synchronization (Account Lifecycle and Identity Data Quality).

- **ID-1.1.4: Contractor and Foreign National Identifier Marking**
    - **Description:** Mark each individual's identifier with the status characteristics the program must distinguish (contractor, foreign national, non-organizational user) at the moment the identity is bound to the authoritative source, and document the status taxonomy and marking convention in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The marking propagates through Authoritative Source Synchronization (Account Lifecycle and Identity Data Quality) with every other attribute; a change in status is one of the conditions Re-Proofing Triggers defines.

- **ID-1.1.5: Provisioning-on-Enrollment Automation**
    - **Description:** Automatically create and enable a subject's baseline account and access the moment enrollment (assurance determination, verification, and binding) completes, without waiting on manual account setup.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Mirrors Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality) on the joiner side; provisions baseline access only, with entitlements beyond that assigned through Identities and Entitlements Lifecycle and recertified by Access Reviews.

- **ID-1.1.6: Re-Proofing Triggers**
    - **Description:** Define the events and time-based conditions (role change, elevation of access sensitivity, credential lifecycle milestones) that trigger re-proofing of an identity, and document them in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** When a trigger fires, re-proofing is executed by re-running Identity Assurance Level Determination, Sponsor/Nomination and Identity Verification, and Binding to Authoritative Source rather than through a separate execution activity.

###### ID-1.2: External PKI Trust and Sponsorship

**Design Intent:** The program extends its identity perimeter to people and credentials issued outside its boundary, most commonly PIV/CAC and partner-agency certificates and assertions from a mission partner's own identity provider. It establishes which external certificate authorities and partner identity providers are trusted and how their credentials and assertions are validated and revocation-checked, then governs admission of an external subject under a local sponsor, binding to a local identity record, mapping to constrained access, and review/revocation as the relationship changes.

**NIST Control Mapping:**
- **IA-8 (full):** non-organizational-user authentication across both PIV and non-PIV partner-agency credentials.
- **IA-8(1) (partial):** the PIV/CAC federation case.
- **IA-8(2) (partial):** the documented, maintained list of accepted external issuers and identity providers.
- **IA-8(4) (full):** fixing identity management profiles for interoperation with mission partners.
- **IA-8(5) (full):** accepting and verifying federated or PKI credentials against a defined policy.
- **IA-12(6) (full):** accepting an external issuer's proofing rather than re-proofing the subject.
- **IA-5(2) (partial):** the external-issuer side of PKI-based authentication (trust-chain construction and revocation checking against external anchors/OCSP/CRL).
- **AC-2 (partial):** the external-user slice of account management.

**Deployment Type:** Cloud. External PKI trust and partner federation are established wherever the program's cloud-hosted identity platform operates and can reach an external anchor or partner identity provider.

**Affected Components:** PKI/Certificate Authority; External/Federated Trust.

**External Dependencies:** External certificate authorities and cross-certification paths (e.g., the Federal PKI bridge and partner-agency roots); partner mission identity providers and their federation metadata/signing certificates; external OCSP/CRL revocation infrastructure operated by external issuers.

**Security Impact:** High

**Activities:**

- **ID-1.2.1: External PKI Trust Chain Management**
    - **Description:** Establish and maintain the set of trusted external certificate authorities and cross-certification paths (such as the Federal PKI bridge or partner-agency roots) against which externally issued credentials are validated.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** This is the policy gate External Credential Validation and Revocation Checking verifies against; it decides which federated and PKI credentials may be presented at all before that activity verifies any of them.

- **ID-1.2.2: External Credential Validation and Revocation Checking**
    - **Description:** Validate externally issued credentials at authentication time by verifying the certificate path to a trusted anchor and confirming revocation status against the issuer's OCSP responder or CRL.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Performs acceptance and verification against the anchors External PKI Trust Chain Management approves; the internal-issuer equivalent is Credential Status Checking (OCSP/CRL) under Credential Management.

- **ID-1.2.3: Partner Identity Provider Federation Trust Management**
    - **Description:** Establish each mission-partner federation trust by exchanging and pinning the partner identity provider's metadata, scheduling signing-certificate rollover ahead of expiry, transforming the partner's claims into the program's own attribute namespace, and filtering out any claim a partner is not authorized to assert.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The access an admitted partner subject then receives is scoped by External User Access Authorization Mapping under a local sponsor, exactly as for a subject arriving on an external certificate.

- **ID-1.2.4: External User Sponsorship and Local Identity Binding**
    - **Description:** Require an authorized local sponsor to vouch for each external user and bind the externally authenticated identity to a local identity record in the program's identity platform.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Applies the pattern of Sponsor/Nomination and Identity Verification and Binding to Authoritative Source (Identity Proofing and Enrollment) to externally issued identities, at the assurance level Identity Assurance Level Determination sets for the population.

- **ID-1.2.5: External User Access Authorization Mapping**
    - **Description:** Map each sponsored external user to a constrained set of roles and entitlements appropriate to the partner relationship, applying least privilege more conservatively than for internal users.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Draws on the same role and group model established by Non-Privileged Access Control rather than a separate external-only entitlement scheme.

- **ID-1.2.6: External User Access Review and Revocation**
    - **Description:** Review external users' access on a defined cadence and promptly revoke local identity bindings and entitlements when the sponsoring relationship or partner engagement ends.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Monthly)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Runs through the same campaign machinery as Access Reviews but on a monthly rather than quarterly cadence and with sponsor re-attestation.

###### ID-1.3: Centralized Identity Platform

**Design Intent:** The program selects and adopts a single consolidated identity system of record, replacing fragmented directory-by-directory identity stores, and defines how identities, tenants, and administrative boundaries are organized and segmented within it so scale, delegated administration, and blast-radius containment are designed in from the outset.

**NIST Control Mapping:**
- **IA-2 (full):** the platform's core purpose of identifying and authenticating organizational users.
- **AC-2 (partial):** the platform on which accounts live, not the account lifecycle itself.

**Deployment Type:** Cloud. The identity platform is stood up and organized as the authoritative cloud-hosted system of record.

**Affected Components:** Directory/Platform Core Infrastructure.

**External Dependencies:** Commercial cloud identity platform vendor providing the SaaS system of record.

**Security Impact:** High

**Activities:**

- **ID-1.3.1: Identity Platform Adoption**
    - **Description:** Select and stand up the program's centralized cloud identity platform as the authoritative system of record, consolidating existing fragmented identity stores onto it.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** One-Time
    - **Level of Effort:** Extensive
    - **Cost:** One-Time: High; Recurring: High
    - **Time Estimation:** Long-term (6+ months)
    - **Supplemental Guidance:** Hardening and protective tooling for the platform itself is addressed separately by Identity Platform Threat Detection and Hardening.

- **ID-1.3.2: Identity Organization and Segmentation Strategy**
    - **Description:** Define how identities, tenants, organizational units, and administrative boundaries are structured within the platform to enforce least privilege, delegated administration, and blast-radius containment.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)

###### ID-1.4: Identity Platform Threat Detection and Hardening

**Design Intent:** Once stood up, the identity platform is defended as a high-value asset that every downstream identity control depends on: identity threat detection and protection tooling watches the platform for compromise, and the platform's own configuration is hardened against a recognized secure-configuration baseline.

**NIST Control Mapping:**
- **SI-4(2) (partial):** automated, real-time analysis of identity-platform activity for compromise indicators.
- **CM-6 (partial):** configuration baseline applied manually to the identity-platform slice of program-wide configuration settings.

**Deployment Type:** Cloud. Detection tooling and configuration hardening are performed on the cloud-hosted platform using its sign-in and directory telemetry.

**Affected Components:** Directory/Platform Core Infrastructure.

**External Dependencies:** Identity threat detection and response (ITDR) tooling vendor.

**Security Impact:** High

**Activities:**

- **ID-1.4.1: Identity Platform Protection Tool Deployment**
    - **Description:** Deploy identity threat detection and response tooling that monitors the identity platform for compromise indicators such as anomalous sign-ins, token theft, consent-grant abuse, and privilege-escalation attempts.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The identity risk signals produced here are consumed downstream by Session Risk Scoring (Continuous Authentication) and Adaptive, Risk-Based Access Control, which turn detected identity threats into access-time enforcement decisions.

- **ID-1.4.2: Identity Platform Protection Tool Hardening**
    - **Description:** Harden the identity platform's own configuration (authentication and token policies, administrative role assignments, legacy-protocol disablement, and tenant security defaults) against a recognized secure-configuration baseline.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Delivers the platform hardening that Identity Platform Adoption (Centralized Identity Platform) explicitly defers to this outcome; its subject is the platform's own tenant-level settings.

###### ID-1.5: Directory and Tier 0 Infrastructure Hardening

**Design Intent:** The program secures the infrastructure the identity platform runs on and inherits its trust from: the directory and its domain controllers and the certificate authority that mints the program's credentials, each hardened against the recognized configuration baseline, with delegation and trust relationships constrained and key material and service credentials rotated on a defined cadence. This designation follows from Administrative Tier Model Definition placing this infrastructure at tier 0, where compromise is recoverable only by rebuilding trust.

**NIST Control Mapping:**
- **CM-6 (partial):** the directory and certificate-authority configuration settings this outcome establishes and applies.
- **IA-5 (partial):** changing/refreshing authenticators on a defined period for the directory key material and service accounts, and for group and role accounts as they change hands.

**Deployment Type:** Cloud. A directory and a certificate authority are program-operated servers hosted on cloud infrastructure-as-a-service.

**Affected Components:** Directory/Platform Core Infrastructure; PKI/Certificate Authority; Virtual Machine/Server (the domain controllers and CA host hardened and credential-rotated as tier 0 assets).

**External Dependencies:** Cloud IaaS provider hosting the directory and certificate authority servers.

**Security Impact:** High

**Activities:**

- **ID-1.5.1: Directory Service Configuration Hardening**
    - **Description:** Harden the directory and its domain controllers against the program's recognized configuration baseline by requiring LDAP signing and channel binding, refusing legacy authentication protocols and cipher suites, removing or constraining Kerberos delegation on every account that does not demonstrably require it, restoring and protecting the permissions AdminSDHolder propagates, and enabling SID filtering on every trust the directory holds.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Each setting closes a path that would otherwise defeat controls established elsewhere in the domain (e.g., unconstrained delegation allowing impersonation of a privileged principal).

- **ID-1.5.2: Certificate Authority Infrastructure Hardening**
    - **Description:** Constrain the certificate authority that issues the program's credentials by keeping its root offline, protecting issuing-CA key material in a hardware security module, restricting who may enroll and who may act as an enrollment agent, and reviewing every certificate template for enrollment permissions and subject-name settings that would let a requester obtain a certificate naming an identity other than its own.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Scoped to the CA as a tier 0 host and its enrollment configuration; certificate policy, lifecycle, and revocation are owned by the Data domain's key management, and the internal status-publication path by Credential Status Checking (OCSP/CRL).

- **ID-1.5.4: Tier 0 and Local Administrator Credential Rotation**
    - **Description:** Rotate the tier 0 credentials whose compromise would otherwise survive remediation: rotating the directory's krbtgt key twice with at least one full replication interval between rotations, refreshing directory, connector, and certificate-authority service-account credentials on a defined cadence, and randomizing local administrator passwords on program-operated hosts to unique values retrieved from a protected store, and document the rotation cadences in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Semi-Annual)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The krbtgt key is rotated twice because a single rotation leaves the previous key valid for in-flight tickets; the protected store the randomized values are retrieved from is the vault Privileged Credential Vaulting and Session Brokering governs, and this activity complements Tiered Credential Isolation Enforcement (Privileged Access Workstations and Administrative Tiering) by closing the lateral path that does not cross a tier boundary at all.

###### ID-1.6: Third-Party Application and SaaS Access Governance

**Design Intent:** The program decides which applications outside its boundary may reach organizational identities and the data behind them, and finds the ones already reaching them without having asked: administrative consent is required before a third-party OAuth or SaaS application obtains delegated access, and a cloud access security broker discovers which sanctioned and unsanctioned SaaS tenants organizational identities actually sign in to and move data through.

**NIST Control Mapping:**
- **AC-3(12) (partial):** the OAuth admin-consent model as a direct instance of the enhancement's declare/enforce/re-approve pattern.
- **SI-4(2) (partial):** the broker's continuous, automated analysis of application usage and data movement one hop beyond the platform.

**Deployment Type:** Cloud. Both activities presume a relationship with external internet-hosted applications reached through the program's cloud identity platform.

**Affected Components:** External/Federated Trust; Third-Party Runtime Service Dependency.

**External Dependencies:** Third-party OAuth/SaaS application vendors; the CASB tooling vendor; the SaaS tenants discovered and assessed.

**Security Impact:** Moderate rather than the High its sibling Identity Platform Threat Detection and Hardening carries, because the platform-compromise consequence that drives that rating belongs to the platform itself, and consent-grant abuse already draws partial compensating detection from Identity Platform Protection Tool Deployment.

**Activities:**

- **ID-1.6.1: Application Consent Control (OAuth/SaaS)**
    - **Description:** Govern which third-party OAuth and SaaS applications may obtain delegated access to organizational identities and data by requiring administrative consent and restricting or blocking unverified or over-permissioned applications.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The decision point at the boundary, distinct from the sibling SaaS Application Discovery and Security Posture Management (CASB), which finds what is already in use whether or not it ever passed this gate.

- **ID-1.6.2: SaaS Application Discovery and Security Posture Management (CASB)**
    - **Description:** Deploy a cloud access security broker to discover which sanctioned and unsanctioned SaaS applications organizational identities are actually signing in to and moving data through, and to assess and drive remediation of the security posture of the SaaS tenants the program depends on.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: High
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Distinct from Application Consent Control, which decides what may be granted access at the consent gate, where this activity finds what is already in use and judges tenant security configuration.

###### ID-1.7: Identities and Entitlements Lifecycle

**Design Intent:** The program governs, on an ongoing basis, what identities are entitled to across the environment: the day-to-day management of entitlements, the workflows through which they are requested, approved, and changed over time, and the continuous right-sizing of effective permissions, including cloud infrastructure entitlements (CIEM), to enforce least privilege as roles and needs evolve.

**NIST Control Mapping:**
- **AC-2 (partial):** the entitlement-management and workflow slice of account management.
- **AC-2(6) (partial):** Permissions Management's continuous, automated right-sizing of effective permissions (CIEM).
- **AC-6 (partial):** continuous right-sizing of effective permissions, including cloud infrastructure entitlements.

**Deployment Type:** Cloud. Entitlement Management and Entitlement Lifecycle Workflows apply fully, and Permissions Management's CIEM analysis right-sizes cloud infrastructure entitlements across the program's cloud footprint.

**Affected Components:** Compute; Storage/Database; Identity Lifecycle and Governance.

**External Dependencies:** CIEM/entitlement-management tooling vendor.

**Security Impact:** High

**Activities:**

- **ID-1.7.1: Entitlement Management**
    - **Description:** Establish and maintain the catalog of entitlements (access packages, resource roles, and group memberships) that identities can hold, bundling raw permissions into governable, assignable units.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Built on the role and group model defined by Non-Privileged Access Control and Privileged Access Control rather than a parallel scheme.

- **ID-1.7.2: Entitlement Lifecycle Workflows**
    - **Description:** Implement the request, approval, and change workflows through which identities acquire, modify, and relinquish entitlements over time, routing approvals to accountable resource owners.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Governs standing, longer-lived entitlement changes; time-bound elevation of privileged entitlements is handled separately by Just in Time Access's Activation Workflows.

- **ID-1.7.3: Permissions Management**
    - **Description:** Continuously analyze and right-size the effective permissions granted to identities, including cloud infrastructure entitlements (CIEM), removing unused and excessive privileges to enforce least privilege.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Complements the non-person least-privilege activities Cloud Workload Identity Permissions, Service Account Least Privilege, and Agent Tool/API Access Scoping (AI Agent Identities), which right-size the equivalent permissions for workloads, service accounts, and AI agent identities; the AC-2(6) share is tracked jointly with Just in Time Access.

###### ID-1.8: Account Lifecycle and Identity Data Quality

**Design Intent:** The program keeps identity records accurate and accounts correctly lifecycled after initial enrollment, treating stale, orphaned, and duplicated identity data as a standing security exposure: accounts are continuously synchronized against the authoritative source, access is automatically deprovisioned on termination, and orphaned, dormant, and duplicate accounts are hunted down and remediated. A posture dashboard surfaces the resulting data-quality and lifecycle signals.

**NIST Control Mapping:**
- **AC-2(1) (partial):** continuous, automated synchronization of account attributes against the authoritative source.
- **AC-2(3) (partial):** disabling accounts no longer associated with a user and inactive accounts.
- **IA-4 (partial):** detecting and reconciling multiple identifiers that resolve to one subject.

**Deployment Type:** Cloud. Account synchronization, deprovisioning, and orphaned/duplicate remediation run against the cloud-hosted authoritative source.

**Affected Components:** Identity Lifecycle and Governance.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-1.8.1: Authoritative Source Synchronization**
    - **Description:** Continuously synchronize identity records and account attributes against the program's authoritative system of record so that every account reflects the current state of its subject after enrollment.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Keeps current the anchor Binding to Authoritative Source (Identity Proofing and Enrollment) establishes at enrollment, and is the upstream signal Deprovisioning-on-Termination Automation consumes.

- **ID-1.8.2: Deprovisioning-on-Termination Automation**
    - **Description:** Automatically disable and revoke a subject's accounts and access the moment a termination or separation is recorded in the authoritative source, without waiting on manual ticket-driven offboarding.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Handles the clean case where termination is correctly recorded upstream; Orphaned and Dormant Account Remediation is the backstop for accounts whose separation was never recorded.

- **ID-1.8.3: Orphaned and Dormant Account Remediation**
    - **Description:** Define the inactivity threshold and detection cadence at which an account is considered dormant, and document them in the AMP; detect accounts with no valid owner or no recent activity against that threshold and disable or remove them on the defined cadence to shrink the standing attack surface of unused credentials.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Monthly)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The safety net beneath Deprovisioning-on-Termination Automation, finding accounts never cleanly deprovisioned.

- **ID-1.8.4: Duplicate Identity Detection and Reconciliation**
    - **Description:** Detect multiple accounts or identifiers that resolve to the same real-world subject and reconcile them to a single authoritative identity so that entitlements and audit trails are not fragmented across duplicates.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Quarterly)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Detection is tool-driven, but reconciliation (deciding which records merge and which identifier survives) is a human-adjudicated decision.

- **ID-1.8.5: Identity/Access Posture Dashboard**
    - **Description:** Provide a dashboard that surfaces identity and access posture metrics (entitlement sprawl, access review completion, and orphaned/dormant account counts) for the PMO ISSE and program leadership.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Visualize
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Aggregates signals owned by several outcomes: orphaned/dormant counts from this outcome, access review completion from Access Reviews, and entitlement sprawl from Identities and Entitlements Lifecycle.

###### ID-1.9: Access Reviews

**Design Intent:** The program periodically recertifies and audits the standing access identities currently hold, confirming on a defined cadence that access is still warranted, on top of the ongoing, day-to-day entitlement management Identities and Entitlements Lifecycle performs. It defines review scope and objectives, assigns accountable reviewers, stands up campaigns, captures keep-or-revoke decisions, and drives resulting changes to completion.

**NIST Control Mapping:**
- **AC-6(7) (full):** periodic privilege recertification.
- **AC-2 (partial):** the review sub-requirement of account management.
- **AC-2(7) (partial):** monitoring privileged role assignments and revoking access no longer appropriate.

**Deployment Type:** Cloud. Review campaigns certify whatever access identities hold across the cloud-hosted environment.

**Affected Components:** Identity Lifecycle and Governance.

**External Dependencies:** Access review/governance tooling vendor.

**Security Impact:** High

**Activities:**

- **ID-1.9.1: Access Review Scope and Objectives**
    - **Description:** Define which identities, entitlements, and resources each review campaign covers and what the review is intended to certify, documenting the scope and objectives in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Annual)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)

- **ID-1.9.2: Access Review Assignments**
    - **Description:** Assign each in-scope entitlement to the accountable reviewer, typically the resource owner or the subject's manager, best positioned to judge whether the access remains warranted.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)

- **ID-1.9.3: Access Review Setup**
    - **Description:** Stand up each review campaign in the access review tooling, loading its scope, reviewers, cadence, and decision options so that reviewers can be presented with the access to certify.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)

- **ID-1.9.4: Access Review Evaluations**
    - **Description:** Have assigned reviewers evaluate each entitlement in the campaign and record an explicit keep-or-revoke decision with justification for the access being certified.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Quarterly)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)

- **ID-1.9.5: Access Review Outcome Actions**
    - **Description:** Act on each review decision by revoking or adjusting the entitlements flagged for removal and confirming the changes were applied, closing the loop on the campaign.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Quarterly)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Revocations are executed through the same request-and-change path established by Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) rather than a separate teardown mechanism.

- **ID-1.9.6: Automated Access Review Campaign Generation and Reminders**
    - **Description:** Automatically generate recurring review campaigns from defined scope and reviewer assignments and send reviewers escalating reminders until their evaluations are complete.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Quarterly)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Automates the recurring execution of Access Review Setup and follow-through on Access Review Assignments; campaign completion rates feed the Identity/Access Posture Dashboard (Account Lifecycle and Identity Data Quality).

##### ID-2: User Identity Protection

###### ID-2.1: User Authentication Controls

**Design Intent:** The program establishes how human users prove themselves at access time, mandating phishing-resistant authenticators as the default and calibrating required authenticator strength to each identity's assurance level and the sensitivity of the resource being reached. It defines derived and mobile credential paths, fallback and step-up policy, and residual password requirements for cases the primary mechanism cannot cover.

**NIST Control Mapping:**
- **AC-8 (full):** the system use notification banner.
- **IA-2(1) (full):** mandating phishing-resistant authenticators for privileged accounts.
- **IA-2(2) (full):** the same mandate applied to non-privileged accounts.
- **IA-2(8) (partial):** phishing-resistant authenticators are inherently replay- and verifier-impersonation-resistant for the authentication exchange itself.
- **IA-2(12) (partial):** acceptance of internally issued PIV/CAC and derived PIV credentials.
- **IA-5(1) (partial):** the residual password fallback.

**Deployment Type:** Cloud. Authenticator selection, assurance-level mapping, fallback/step-up policy, and residual password requirements govern human authentication wherever the program's users reach its cloud-hosted resources.

**Affected Components:** Human Authentication.

**External Dependencies:** PIV/CAC/FIDO2 phishing-resistant authenticator hardware supply chain.

**Security Impact:** High

**Activities:**

- **ID-2.1.1: Phishing-Resistant Authenticator Selection (PIV/CAC/FIDO2)**
    - **Description:** Select and mandate phishing-resistant authenticators (PIV, CAC, and FIDO2/WebAuthn) as the program's primary authentication mechanism, and document the approved authenticator types and their permitted use in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Physical issuance and provisioning of the selected authenticators is owned by Credential Management; access-time acceptance is configured on the platform stood up by Centralized Identity Platform.

- **ID-2.1.2: Assurance-Level-to-Resource-Sensitivity Mapping**
    - **Description:** Determine the authenticator assurance level (AAL1/AAL2/AAL3) and phishing-resistant authenticator strength each resource-sensitivity tier requires at access time from the consequences of an authentication failure at that tier, selected on its own risk assessment rather than derived from the identity assurance level, and document the mapping in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The AAL set here is not translated from the IAL Identity Assurance Level Determination (Identity Proofing and Enrollment) assigns; the two are recorded together in the AMP so the pairing per population is explicit, and the phishing-resistant-first posture puts the practical floor at AAL2 or above regardless of tier.

- **ID-2.1.3: Derived/Mobile Credentials**
    - **Description:** Issue and manage derived PIV credentials for mobile and other form factors that cannot accept a physical PIV/CAC card, binding each derived credential to the subject's already-proofed identity per NIST SP 800-157.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Builds on the identity already proofed and bound under Identity Proofing and Enrollment rather than re-proofing the subject.

- **ID-2.1.4: Fallback/Step-Up Authenticator Policy**
    - **Description:** Define the policy governing when a weaker fallback authenticator may be used in place of the primary phishing-resistant authenticator and when a stronger step-up authenticator is required for sensitive actions, and document it in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Defines policy only; access-time enforcement is carried out by Step-Up Re-Authentication Triggers (Continuous Authentication) and by the fallback paths governed by Password Security and PIV-Denied and Degraded-Connectivity Fallback (Credential Management).

- **ID-2.1.5: Password Security**
    - **Description:** Establish password composition, screening against breached-password lists, and lifecycle requirements per NIST SP 800-63B for the residual cases where a password must serve as a fallback authenticator, and document them in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Passwords are treated as a compensating fallback authenticator, not a primary mechanism, following NIST SP 800-63B guidance favoring length and breached-list screening over periodic forced rotation.

- **ID-2.1.6: System Use Notification Banner Configuration**
    - **Description:** Configure the system to display a system use notification banner stating the absence of privacy expectations, consent to monitoring, and the consequences of unauthorized use, and require explicit acknowledgment before access is granted, following the standard DoD banner language pattern rather than program-specific wording.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Immediate
    - **Supplemental Guidance:** Applied at every cloud access point capable of authenticating a user, independent of and prior to the rules-of-behavior acknowledgment collected under the program's Governance content.

###### ID-2.2: Credential Management

**Design Intent:** The program owns the physical lifecycle of the phishing-resistant authenticators User Authentication Controls selects: issuing PIV, CAC, and derived credentials to identities already proofed and bound upstream, renewing and re-keying them before expiration, and revoking them the moment a subject separates, loses a card, or is compromised. It stands up internal revocation infrastructure and certificate-path/revocation-status checking, and defines fallback procedures for when that infrastructure or connectivity is unavailable.

**NIST Control Mapping:**
- **IA-5 (partial):** the person-entity PKI-credential slice of authenticator management (PIV/CAC issuance, renewal, revocation).
- **IA-5(2) (partial):** the internally issued PIV/CAC side of PKI-based authentication.

**Deployment Type:** Cloud. Issuance, renewal, revocation, and status checking run on the program's cloud-hosted enterprise identity and PKI infrastructure.

**Affected Components:** Human Authentication; PKI/Certificate Authority.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-2.2.1: PIV/CAC Credential Issuance**
    - **Description:** Issue and provision the PIV, CAC, and FIDO2 authenticators selected by Phishing-Resistant Authenticator Selection to identities already proofed and bound under Identity Proofing and Enrollment, without re-proofing the subject.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Issues credentials to identities already established by Identity Proofing and Enrollment; derived and mobile form factors are issued by the separate Derived/Mobile Credentials activity.

- **ID-2.2.2: Credential Revocation and Renewal**
    - **Description:** Revoke a subject's credentials on separation, loss, or compromise and renew or re-key them before expiration so that every active PIV/CAC remains valid and every credential no longer entitled to trust is promptly rendered untrusted.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Revocation on separation acts on the same recorded-termination signal that drives Deprovisioning-on-Termination Automation (Account Lifecycle and Identity Data Quality); the revocation state produced is what Credential Status Checking (OCSP/CRL) then publishes and queries.

- **ID-2.2.3: PIV-Denied and Degraded-Connectivity Fallback**
    - **Description:** Define the fallback authentication procedures that apply when PIV/CAC issuance or validation infrastructure is unavailable or connectivity to revocation services is degraded, and document them in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Distinct from Fallback/Step-Up Authenticator Policy (User Authentication Controls), which defines the general fallback-authenticator policy; this activity handles the resilience case where PIV/CAC infrastructure itself is unavailable or revocation-status connectivity is degraded.

- **ID-2.2.4: Credential Status Checking (OCSP/CRL)**
    - **Description:** Stand up and operate the internal OCSP responder or CRL distribution point that publishes PIV/CAC revocation status, and validate internally issued PIV/CAC at authentication time by constructing the certificate path to the program's trust anchor and confirming revocation status against it.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Mirrors External Credential Validation and Revocation Checking (External PKI Trust and Sponsorship) on the internal trust anchor, and consumes the revocation state produced by Credential Revocation and Renewal.

###### ID-2.3: Single Sign on (SSO)

**Design Intent:** The program consolidates authentication so a subject proves themselves once against the centralized identity platform and gains federated access to onboarded applications, rather than maintaining separate per-application credentials. It plans the federation approach and protocols, onboards applications against the platform, and pins protocol-level settings so an assertion the platform never issued is never accepted.

**NIST Control Mapping:**
- **IA-2(10) (full):** a single sign-on capability across an organization-defined set of accounts and services.
- **SI-10 (partial):** validity checking on assertions/tokens (signature, audience, recipient, in-response-to, nonce, validity window).
- **SI-10(5) (partial):** restricting those inputs to trusted sources and approved formats (redirect URI and issuer allowlists, fixed protocol profile).

**Deployment Type:** Cloud. Federation is established between the cloud-hosted centralized identity platform and the applications onboarded behind it.

**Affected Components:** Directory/Platform Core Infrastructure; Human Authentication; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

**Activities:**

- **ID-2.3.1: SSO Planning**
    - **Description:** Select the federation protocols (SAML/OIDC), define the application onboarding strategy, and determine the session-sharing scope for SSO, and document them in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Presumes the platform stood up by Centralized Identity Platform as the identity provider; session lifetime itself is governed downstream by Session and Token Lifetime Policy (Continuous Authentication).

- **ID-2.3.2: SSO Configuration**
    - **Description:** Integrate each in-scope application against the centralized identity platform using the selected federation protocol so that users authenticate once and receive federated access to the onboarded applications.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Federates applications against the platform rather than configuring per-application credentials; the protocol-level settings deciding which assertions are accepted are hardened separately by SSO Protocol Configuration Hardening.

- **ID-2.3.3: SSO Protocol Configuration Hardening**
    - **Description:** Harden the federation protocol configuration on the identity platform and on each onboarded application by pinning the signature algorithms and keys an assertion must verify against, validating its audience, recipient, in-response-to, nonce, and validity window on every consumption, allowlisting exact redirect URIs and accepted issuers, requiring proof key for code exchange on every authorization-code flow, and refusing unsolicited identity-provider-initiated assertions.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Addresses the least visible failure mode in the outcome: SSO Planning and SSO Configuration can be executed correctly and still leave a federation in which an unissued assertion is honored, turning one compromised application into authentication as any user of any application behind the platform.

###### ID-2.4: Non-Privileged Access Control

**Design Intent:** The program establishes the role and group model governing what an ordinary, non-privileged identity is entitled to reach: the minimal default permissions every identity holds before any role is assigned, platform-provided and program-defined roles, and the group-based access control baseline tying roles to resource access. This is the single authoritative definition of the non-privileged half of the access model; downstream outcomes assemble and assign these roles and groups rather than reinventing them.

**NIST Control Mapping:**
- **AC-3(7) (partial):** the platform-defined and custom non-privileged roles and the group-based baseline binding them to resources.
- **AC-6 (partial):** the least-privilege default-permissions baseline.

**Deployment Type:** Cloud. The role catalog, default permission baseline, and group model are defined on the cloud-hosted enterprise identity platform.

**Affected Components:** Identity Lifecycle and Governance.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-2.4.1: Default Permissions**
    - **Description:** Define the minimal baseline set of permissions every non-privileged identity receives by default before any role is assigned, holding that baseline to least privilege, and document it in the AMP.
    - **Control Type:** Documentation
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The deliverable is the determination itself, recorded in the AMP; applying the resulting baseline is configuration performed on the platform Centralized Identity Platform stood up.

- **ID-2.4.2: Platform-Defined Non-Privileged Roles**
    - **Description:** Catalog and adopt the out-of-the-box non-privileged roles the identity platform ships, mapping each to the program's access needs and disabling those that grant more than a non-privileged identity should hold, and document the resulting catalog in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Custom Non-Privileged Roles extends the model only where a genuine access need has no platform-provided equivalent.

- **ID-2.4.3: Custom Non-Privileged Roles**
    - **Description:** Design and build program-defined non-privileged roles for the access needs the platform's built-in roles do not cover, scoping each to the minimum permissions its function requires, and document the resulting catalog in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Built only where Platform-Defined Non-Privileged Roles leaves a genuine gap, held to least privilege so it does not erode the model.

- **ID-2.4.4: Non-Privileged Group Access Control (GBAC) Baseline**
    - **Description:** Define the group-based access control baseline that ties the platform-defined and custom non-privileged roles to resource access, establishing the standard groups, their role assignments, and the resources each group reaches, and document the resulting baseline in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The groups defined here are the same units Entitlement Management (Identities and Entitlements Lifecycle) assembles into assignable access packages rather than a separate scheme.

###### ID-2.5: Adaptive, Risk-Based Access Control

**Design Intent:** The program owns the access-time decision layer that evaluates identity, device, location, and risk-score signals against defined policy at the moment access is requested and renders an allow, deny, or step-up-authentication decision, turning identity-threat and anomaly signals into enforcement rather than alerts alone.

**NIST Control Mapping:**
- **AC-3(13) (partial):** enforcing access on the combination of subject, device, location, and risk attributes evaluated at request time (attribute-based access control).

**Deployment Type:** Cloud. The policy engine evaluates enterprise identity access wherever that access is brokered in the cloud environment.

**Affected Components:** Human Authentication; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-2.5.1: Adaptive, Risk-Based Access Tool Deployment**
    - **Description:** Deploy the adaptive access policy engine (a conditional-access or equivalent decision service) that evaluates identity, device, location, and risk-score signals at the moment access is requested and renders an allow, deny, or step-up-authentication decision.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Consumes the identity risk signals from Identity Platform Protection Tool Deployment (Identity Platform Threat Detection and Hardening); the policies it evaluates are defined by Adaptive, Risk-Based Access Policy Definition.

- **ID-2.5.2: Adaptive, Risk-Based Access Policy Definition**
    - **Description:** Define the risk-based access policies the engine enforces (the risk thresholds, signal combinations, and resource-sensitivity conditions that map to an allow, deny, or step-up-authentication outcome), and document them in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Step-up decisions invoke the authenticator-strength policy set by Fallback/Step-Up Authenticator Policy (User Authentication Controls); mid-session risk response is owned separately by Continuous Authentication.

###### ID-2.6: Continuous Authentication

**Design Intent:** The program keeps re-evaluating an already-authenticated identity for as long as its session lasts, rather than trusting the initial login until expiry: it continuously scores session risk, forces step-up re-authentication or outright session/token revocation as risk changes, expires sessions and rotates tokens on a bounded lifetime, binds tokens to the client that holds them, and propagates revocation to applications holding an already-issued token in near-real time.

**NIST Control Mapping:**
- **AC-12 (partial):** automatic termination of active sessions on a risk-driven trigger or elapsed lifetime/idle timeout.
- **IA-11 (full):** requiring re-authentication under defined circumstances (step-up and lifetime-driven).
- **SC-23 (partial):** short bounded lifetimes/rotation and token binding protecting session artifacts against theft and replay.

**Deployment Type:** Cloud. Session scoring, step-up, revocation, and lifetime enforcement apply to the cloud-hosted identity-platform and federated-application sessions.

**Affected Components:** Human Authentication; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-2.6.1: Session Risk Scoring**
    - **Description:** Continuously compute a per-session risk score for each already-active session from ongoing signals (including the identity threat signals produced by Identity Platform Protection Tool Deployment, device posture, and behavioral and location changes), and document the scoring inputs and thresholds in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Reuses the identity risk signals from Identity Platform Protection Tool Deployment for in-session scoring; its threshold crossings fire Step-Up Re-Authentication Triggers at moderate risk and Session/Token Revocation on Risk Change at severe risk.

- **ID-2.6.2: Step-Up Re-Authentication Triggers**
    - **Description:** Configure the identity platform to force step-up re-authentication when a session's risk score crosses a defined mid-session threshold, requiring the subject to re-prove at the authenticator strength set by Fallback/Step-Up Authenticator Policy.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The lower-severity in-session response; Session/Token Revocation on Risk Change ends the session outright once risk exceeds the point where re-proof is sufficient.

- **ID-2.6.3: Session/Token Revocation on Risk Change**
    - **Description:** Configure the identity platform to automatically revoke an active session and invalidate its issued tokens when its risk score crosses a severity threshold beyond which step-up re-authentication is no longer sufficient, forcing a full new authentication.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The higher-severity response than Step-Up Re-Authentication Triggers; what it invalidates is the session at the identity platform, while Continuous Access Evaluation makes that invalidation take effect at the applications already holding a token from it.

- **ID-2.6.4: Continuous Access Evaluation**
    - **Description:** Establish the critical-event and session-revocation signalling path between the identity platform and its onboarded applications so that an application re-evaluates an already-issued access token against current risk, device, and account state within seconds of a change, rather than honoring that token until its next expiry.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Closes the gap between a revocation decision and its effect at applications; coverage is bounded by which applications support the signalling protocol, with non-supporting applications falling back to the shortest lifetime Session and Token Lifetime Policy will bear.

- **ID-2.6.5: Session and Token Lifetime Policy**
    - **Description:** Define the maximum session lifetime, idle-timeout, and token and refresh-token rotation requirements that govern both direct platform sessions and the SSO-established sessions Single Sign on (SSO) creates, and document them in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Governs the SSO sessions SSO Planning and SSO Configuration (Single Sign on) establish as well as direct platform sessions; also the compensating position wherever Token Binding and Proof-of-Possession cannot be applied.

- **ID-2.6.6: Token Binding and Proof-of-Possession**
    - **Description:** Issue session and refresh tokens as proof-of-possession artifacts cryptographically bound to a key the client holds, whether by a client-held key demonstrated at each use, a mutual-TLS-bound certificate, or a device-bound refresh token, so that a token captured in transit or lifted off a compromised host cannot be replayed from anywhere else.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Depends on client, application, and platform support the program cannot uniformly assume; where an application cannot present a bound token, the compensating position is the shortest lifetime Session and Token Lifetime Policy will bear together with the near-real-time revocation Continuous Access Evaluation propagates.

##### ID-3: Non-Person Entity Identity Protection

###### ID-3.1: Cloud Workload Identities

**Design Intent:** The program establishes native, credential-free identity for its cloud workloads by adopting the cloud provider's own workload identity mechanism (managed identities, IAM roles for compute, and equivalents) as the primary way a workload proves itself, rather than issuing it a secret to carry. It right-sizes the permissions those identities hold, integrates application code to authenticate through the platform mechanism, and finds and removes the static credentials native identity renders unnecessary.

**NIST Control Mapping:**
- **IA-9 (partial):** the cloud-native workload slice of service identification and authentication.
- **AC-6 (partial):** continuous right-sizing of workload identity permissions.
- **IA-5(7) (partial):** eliminating static authenticators embedded in code and configuration.

**Deployment Type:** Cloud. Native workload identity is a capability of the cloud provider's platform and applies wherever the program runs cloud workloads.

**Affected Components:** Compute; Cloud Workload/Native Platform Identity; Application/API.

**External Dependencies:** Cloud service provider's native workload identity mechanism (managed identities/IAM roles for compute).

**Security Impact:** High

**Activities:**

- **ID-3.1.1: Cloud Workload Identity Selection**
    - **Description:** Select and adopt the cloud provider's native workload identity mechanism (such as managed identities or IAM roles for compute) as the program's primary non-person identity model for every cloud workload the platform can natively identify.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Cloud Workload Identity Code Authentication Integration wires application code to the mechanism chosen here, and Native/Local Credential Elimination removes the static credentials it renders unnecessary; workloads the platform cannot natively identify fall back to the managed/vaulted-credential path owned by Application and Service Account Identities.

- **ID-3.1.2: Cloud Workload Identity Permissions**
    - **Description:** Continuously scope and right-size the permissions granted to each workload identity, removing unused and excessive entitlements so that a workload holds only the access its function requires.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** One of the Identity domain's four non-person/human least-privilege activities named by Permissions Management (Identities and Entitlements Lifecycle), alongside Service Account Least Privilege and Agent Tool/API Access Scoping (AI Agent Identities).

- **ID-3.1.3: Cloud Workload Identity Code Authentication Integration**
    - **Description:** Integrate application code to obtain its identity and access tokens from the native workload identity mechanism at runtime (through the platform's identity SDK or instance metadata endpoint) rather than reading an embedded or configured credential.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Makes credential elimination possible: once code authenticates through the mechanism Cloud Workload Identity Selection chose, the embedded credential it previously relied on becomes dead weight Native/Local Credential Elimination can safely remove. Where the instance metadata endpoint is the retrieval path, require session-token mode (IMDSv2 or equivalent), set the response hop limit to 1, and disable the legacy unauthenticated endpoint once migrated.

- **ID-3.1.4: Native/Local Credential Elimination**
    - **Description:** Find and remove the embedded, static, and locally stored credentials (API keys, connection strings, and passwords) that native workload identity has rendered unnecessary, confirming each workload authenticates solely through its platform identity.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Draws on the scanning owned by Secrets and Credentials Detection (Agentless Scanning) to locate embedded credentials, then removes them once Cloud Workload Identity Code Authentication Integration has given the workload a credential-free path; credentials that genuinely cannot be eliminated are moved into the vaulted path owned by Secrets and Credentials Protection.

###### ID-3.2: Application and Service Account Identities

**Design Intent:** The program establishes the fallback, credential-carrying identity path for workloads and applications that cannot use native cloud workload identity, provisioning traditional service accounts under governed control instead. It creates those accounts through an owned, approved process, continuously right-sizes the permissions they hold, and authenticates them with the strongest available credential, preferring certificate-based authentication and vaulting a client secret only where certificates are not possible.

**NIST Control Mapping:**
- **IA-9 (partial):** the service-account identity slice of service identification and authentication.
- **AC-6 (partial):** continuous right-sizing of service account permissions.
- **IA-5(2) (partial):** preferring certificate-based, PKI-backed authentication for service accounts.
- **AC-2(3) (partial):** disabling non-person identities that have fallen out of association with an owner or a valid purpose.

**Deployment Type:** Cloud. Service accounts exist wherever cloud workloads authenticate without native platform identity, where governed provisioning, right-sizing, and certificate or vaulted-secret credentialing apply.

**Affected Components:** Compute; Application and Service Account Identity; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-3.2.1: Service Account Creation**
    - **Description:** Provision service accounts only through a governed request-and-approval process (each with a named owner, a defined purpose, and a lifecycle bound to that purpose) rather than ad hoc, and document the provisioning process in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The service-account counterpart to Cloud Workload Identity Selection; accounts created here are right-sized by Service Account Least Privilege and credentialed by Certificate-Based Credentials or Client Secret Fallback.

- **ID-3.2.2: Service Account Least Privilege**
    - **Description:** Continuously review and trim the entitlements each service account holds, revoking those left unused or exceeding its function so the account retains only the access it genuinely needs.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Sits alongside Cloud Workload Identity Permissions and Agent Tool/API Access Scoping (AI Agent Identities) as the Identity domain's non-person least-privilege activities named by Permissions Management (Identities and Entitlements Lifecycle).

- **ID-3.2.3: Certificate-Based Credentials**
    - **Description:** Configure service accounts to authenticate with certificate-based credentials wherever the platform and application support them, in preference to shared client secrets, as the strongest available authenticator for this fallback path.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Certificate issuance and lifecycle are owned by the Data domain's key management; the residual case where certificates cannot be used falls to Client Secret Fallback.

- **ID-3.2.4: Client Secret Fallback**
    - **Description:** Where certificate-based authentication is not possible, issue the service account a client secret and store it in the secrets vault through NPE Credential Vault Integration (Secrets and Credentials Protection) rather than leaving it in application configuration or source.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** A residual path taken only when Certificate-Based Credentials cannot be used; the secret is vaulted and rotated by NPE Credential Vault Integration and Automated Secret Rotation (Secrets and Credentials Protection).

- **ID-3.2.5: Service Account Code Authentication Integration**
    - **Description:** Integrate application code to obtain the service account's credential from its certificate store or the secrets vault at runtime, rather than reading an embedded or hard-coded secret from configuration or source.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The fallback-path pair to Cloud Workload Identity Code Authentication Integration (Cloud Workload Identities), wiring code to the certificate store or vaulted secret established by Certificate-Based Credentials and Client Secret Fallback.

- **ID-3.2.6: Non-Person Entity Account Recertification**
    - **Description:** Re-attest every service account, workload identity, and agent identity on a defined cadence against a named, currently employed owner and a still-valid business purpose, and disable those failing either test rather than waiting for them to fall dormant.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Semi-Annual)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Exists because Deprovisioning-on-Termination Automation and Orphaned and Dormant Account Remediation both fail on non-person accounts; the ownership record tested here is the one Service Account Creation established at provisioning, or that Agent Identity Registration (AI Agent Identities) records for an agent.

###### ID-3.3: AI Agent Identities

**Design Intent:** The program governs the autonomous and semi-autonomous AI agents it runs as first-class non-person identities, layering agent-specific controls on top of the base credential an agent must already hold (a native cloud workload identity or a governed service account) rather than re-establishing that base identity. Each agent is registered as its own governed identity, issued short-lived task-scoped credentials, continuously right-sized in the tools and data sources it may reach, admitted only to vetted external tool-providing servers monitored for drift, bound to the principal that invoked it, bounded to a maximum session duration with forced termination, and gated behind human approval for high-risk actions.

**NIST Control Mapping:**
- **AC-6 (partial):** right-sizing which tools, APIs, and data sources an agent identity may invoke.
- **AU-10 (partial):** binding each agent action to the human or system principal that invoked it.
- **AC-3(2) (partial):** requiring human approval before high-risk or irreversible agent actions.
- **AC-12 (partial):** bounding every agent session to a maximum duration with forced termination.
- **SA-9 (partial):** admission of external tool-providing servers and ongoing monitoring of an admitted server's declared tool catalog.

**Deployment Type:** Cloud. AI agents run on the program's cloud-hosted compute, where task-scoped issuance, tool scoping, server vetting, attribution, and human approval gating all apply.

**Affected Components:** Compute; AI Agent Identity; Application/API; Third-Party Runtime Service Dependency.

**External Dependencies:** External, third-party tool-providing servers (e.g., MCP servers) an agent's tool-calling loop connects to.

**Security Impact:** High

**Activities:**

- **ID-3.3.1: Agent Identity Registration**
    - **Description:** Provision each AI agent as its own governed non-person identity (never a person account or a shared generic service account), recording its owning team, purpose, underlying model, and the tools and data sources it is authorized to reach, and document the registration process in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The agent still authenticates through the base credential owned by Cloud Workload Identities or Application and Service Account Identities; the identity registered here is then bounded by Task-Scoped Credential Issuance, External Tool-Provider Registration and Approval, Agent Tool/API Access Scoping, Tool-Provider Catalog Drift Detection, Delegated Authority Attribution, Agentic Session Timeout and Forced Termination, and High-Risk Action Human Approval Gate. The governance approval recorded here is also the re-approval path for a material change to what is registered.

- **ID-3.3.2: Task-Scoped Credential Issuance**
    - **Description:** Issue each agent short-lived, task- or session-scoped credentials sized to the job at hand rather than a standing broad role, so that a manipulated or misbehaving agent's blast radius is bounded to that session.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The short-lived credential issued here is the scoped, task-bound credential High-Risk Action Human Approval Gate then gates at the action level, sized against the tool/data-source scope Agent Tool/API Access Scoping maintains.

- **ID-3.3.3: External Tool-Provider Registration and Approval**
    - **Description:** Register each external tool-providing server an agent may connect to as its own reviewed entry, recording its operator, the tool catalog and data access it declares, and the residency and trust terms it is held to, and block an agent from adding a server's tools to its reachable set until that entry is approved.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** A gate evaluated before Agent Tool/API Access Scoping ever right-sizes what is drawn from an admitted server's catalog; the outcome's other reachability controls presuppose a server has already cleared this gate.

- **ID-3.3.4: Agent Tool/API Access Scoping**
    - **Description:** Continuously right-size which tools, APIs, and data sources each agent identity may invoke, removing unused and excessive tool grants so that an agent can reach only the capabilities its task requires.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Joins Cloud Workload Identity Permissions, Service Account Least Privilege, and Permissions Management as the domain's four entitlement right-sizing activities. Right-sizing runs only in the removal direction; a material expansion of scope (a new tool, a new data source) routes back through the governance approval Agent Identity Registration recorded at initial registration.

- **ID-3.3.5: Tool-Provider Catalog Drift Detection**
    - **Description:** Record a hash or signed baseline of each admitted server's declared tool catalog, names, descriptions, and parameter schemas at approval time, compare it against what the server presents on each connection, and hold any changed entry out of the agent's reachable set until it clears re-review.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** A server that passed review at admission is not guaranteed to still be the server an agent is calling months later; comparison runs against the declaration itself, distinct from Agentic Tool-Call/Action Output Validation's observed-behavior comparison.

- **ID-3.3.6: Delegated Authority Attribution**
    - **Description:** Bind every agent action back to the human or system principal that invoked it through an on-behalf-of chain, so that each action is attributable to an accountable party rather than to the agent alone.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The underlying audit-logging infrastructure that captures and retains these attribution records is owned by the Detection domain's Application/API Logging (Agentic AI Tool-Call and Action Logging), which writes the principal this activity resolves into the structured record of what the agent did.

- **ID-3.3.7: High-Risk Action Human Approval Gate**
    - **Description:** Require a human-in-the-loop approval before an agent executes any action in a defined set of high-risk or irreversible operations, rather than permitting fully autonomous execution.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Distinct from Just in Time Access (Privileged Access Management), which governs identity elevation; this activity gates action-level execution for an agent identity that already holds its scoped, task-bound credential from Task-Scoped Credential Issuance.

- **ID-3.3.8: Agentic Session Timeout and Forced Termination**
    - **Description:** Define a maximum session duration per agentic deployment, automatically terminate any session that exceeds it, suspend a session and alert the ISSO if its action sequence approaches a prohibited action boundary before the duration limit is reached, require human re-authorization, logged with the authorizing individual and timestamp, before a suspended or timed-out session resumes, and document the duration limits and boundary-approach thresholds in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The time-bound complement to Task-Scoped Credential Issuance: that activity sizes what a session's credential can reach, this one bounds how long the session may run. Suspension on scope-boundary-approach routes to the same human decision point High-Risk Action Human Approval Gate uses.

###### ID-3.4: Server and Services Authentication

**Design Intent:** The program establishes how servers and services prove their identity to one another when they communicate, so a service accepts connections only from and initiates connections only to endpoints it can cryptographically authenticate rather than trusting any peer that can reach it on the network. TLS with a valid server certificate is required at every service endpoint, accepted client certificates and trust anchors are defined, and mutual TLS is enforced so both endpoints authenticate each other.

**NIST Control Mapping:**
- **IA-9 (partial):** the server-to-server authentication slice of service identification and authentication.
- **SC-17 (partial):** configuring each service to accept only approved trust anchors and client certificates.

**Deployment Type:** Cloud. Services authenticate to one another across the cloud environment, with server certificates, trust anchors, and mutual TLS configured against program-operated PKI.

**Affected Components:** Compute; Network Infrastructure; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-3.4.1: TLS Authentication for Services**
    - **Description:** Configure each service endpoint to present a valid server certificate and require TLS for all inbound connections, so that clients can cryptographically authenticate the service they are connecting to.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Provides the server-side half of authentication; Mutual TLS extends it into bidirectional authentication by adding client-side proof.

- **ID-3.4.2: Client Application Certificate Trust**
    - **Description:** Define and configure the set of trust anchors and client certificates each service will accept, so that only approved client applications can authenticate to it, and document the trust configuration in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Establishes the client trust Mutual TLS enforces; certificate issuance and lifecycle are owned by the Data domain's key management.

- **ID-3.4.3: Mutual TLS**
    - **Description:** Enforce mutual TLS on service-to-service connections so that both endpoints present and validate certificates against the trust established by Client Application Certificate Trust, authenticating each other before exchanging data.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Builds on the server-side authentication of TLS Authentication for Services and the trust anchors Client Application Certificate Trust defines.

###### ID-3.5: Secrets and Credentials Detection

**Design Intent:** The program finds the secrets and credentials that end up exposed despite efforts to keep them out of code and configuration, across both source surfaces developers control and non-code surfaces where secrets leak incidentally: agentless scanning inspects repositories, source, and configuration, while separate monitoring covers chat, ticketing, logs, object storage, and container images.

**NIST Control Mapping:**
- **IA-5(7) (partial):** detecting the embedded static authenticators the enhancement prohibits.
- **SI-4 (partial):** the secrets-exposure slice of system monitoring.

**Deployment Type:** Cloud. Source, logs, and collaboration surfaces exist across the cloud environment, where both agentless repository scanning and non-code surface monitoring run against cloud-hosted systems.

**Affected Components:** Compute; Object/File Storage; Artifact/Model Registry; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-3.5.1: Agentless Scanning**
    - **Description:** Deploy tool-driven, agentless scanning that inspects source code, repositories, and configuration for embedded secrets and credentials without requiring an installed agent on each system, flagging every exposure for remediation.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The scanning mechanism Native/Local Credential Elimination (Cloud Workload Identities) names as the source it draws on to locate embedded credentials; covers source and repositories where Secrets Exposure Monitoring covers non-code surfaces.

- **ID-3.5.2: Secrets Exposure Monitoring**
    - **Description:** Monitor the non-code surfaces where secrets leak incidentally (chat and collaboration tools, ticketing systems, logs, object storage, and container images) for exposed credentials, distinct from the source and repository surfaces Agentless Scanning covers.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Moderate
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Deliberately scoped to the surfaces Agentless Scanning does not reach.

###### ID-3.6: Secrets and Credentials Protection

**Design Intent:** The program governs how non-person-entity secrets that authentication still depends on are stored, delivered, rotated, and watched once native, credential-free identity is not an option: secrets are brought under a central vault, rotated automatically on a defined cadence, retrieved by developers through a governed workflow rather than hardcoded, and continuously monitored for consumption and rotation.

**NIST Control Mapping:**
- **IA-5(6) (partial):** storing non-person-entity authenticators in a protected vault and refreshing them on a cadence.
- **IA-5(7) (partial):** vaulting and the developer workflow keeping secrets from being embedded unencrypted in source and configuration.

**Deployment Type:** Cloud. Vaulted NPE secrets exist wherever cloud workloads authenticate without native identity, where vault integration, scheduled rotation, the developer workflow, and consumption monitoring all apply.

**Affected Components:** Compute; Application and Service Account Identity; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-3.6.1: NPE Credential Vault Integration**
    - **Description:** Integrate non-person-entity credentials (service-account client secrets, API keys, connection strings, and machine certificates) into the secrets vault so that every NPE secret is stored in and retrieved from the vault rather than held in application configuration or source.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The destination Client Secret Fallback (Application and Service Account Identities) names for the client secret it issues; the vault and HSM infrastructure itself is owned by the Data domain's key and secrets management.

- **ID-3.6.2: Automated Secret Rotation**
    - **Description:** Automatically rotate vaulted non-person-entity secrets on a defined cadence and on demand after suspected exposure, updating both the stored credential and its consumers without manual intervention, and document the rotation cadence in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Delivers the rotation Client Secret Fallback (Application and Service Account Identities) names alongside NPE Credential Vault Integration.

- **ID-3.6.3: Developer Workflow for Secrets**
    - **Description:** Establish the developer workflow that keeps secrets out of code from the start (pre-commit scanning hooks, local secret retrieval from the vault instead of local files, and guardrails that remove any need to hardcode a secret), and document the workflow in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Distinct from NPE Credential Vault Integration (the vault plumbing) and Agentless Scanning (Secrets and Credentials Detection), the safety net that catches whatever slips through this workflow.

- **ID-3.6.4: Secrets Continuous Monitoring**
    - **Description:** Continuously monitor how non-person entities consume and rotate vaulted secrets (verifying that rotation occurs on schedule, that secrets are retrieved from the vault as intended, and that access patterns are not anomalous), distinct from the Data domain's monitoring of the vault infrastructure itself.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Confirms Automated Secret Rotation actually runs on cadence and that vaulted secrets are consumed as intended; complements but is distinct from the Data domain's Secrets Vault Protection and Monitoring.

##### ID-4: Privileged Access Management

###### ID-4.1: Privileged Access Control

**Design Intent:** The program establishes the role and group model governing elevated, security-consequential access: the platform-provided privileged roles the identity platform ships, custom privileged roles built to cover administrative needs those do not reach, and the group-based access control baseline binding those roles to the resources they administer. This privileged role set is the authoritative source Just in Time Access later activates on demand rather than redefining.

**NIST Control Mapping:**
- **AC-3(7) (partial):** the platform-defined and custom privileged roles and the group-based baseline binding them to resources.
- **AC-6(5) (full):** restricting privileged accounts to organization-defined roles.
- **AC-2(7) (partial):** establishing and administering privileged accounts under a role-based access scheme.

**Deployment Type:** Cloud. The privileged role model is cloud identity-platform infrastructure and applies wherever that platform is operated.

**Affected Components:** Privileged Access Management.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-4.1.1: Platform-Defined Privileged Roles**
    - **Description:** Catalog and adopt the out-of-the-box privileged roles the identity platform ships, mapping each to the program's administrative needs and disabling those that grant broader elevation than any role legitimately requires, and document the resulting catalog in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Custom Privileged Roles extends the model only where a genuine administrative need has no platform-provided equivalent.

- **ID-4.1.2: Custom Privileged Roles**
    - **Description:** Design and build program-defined privileged roles for the administrative needs the platform's built-in privileged roles do not cover, scoping each to the minimum elevated permissions its function requires, and document the resulting catalog in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Built only where Platform-Defined Privileged Roles leaves a genuine gap, held to least privilege.

- **ID-4.1.3: Privileged Group Access Control (GBAC) Baseline**
    - **Description:** Define the group-based access control baseline that ties the platform-defined and custom privileged roles to the resources they administer, establishing the standard privileged groups, their role assignments, and the resources each group reaches, and document the resulting baseline in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The privileged groups defined here are the same units Just in Time Access activates on demand and Entitlement Management (Identities and Entitlements Lifecycle) assembles into assignable access packages.

###### ID-4.2: Privileged Access Workstations and Administrative Tiering

**Design Intent:** The program answers where privileged work may be performed and which credentials may touch which systems: the estate is partitioned into administrative tiers by blast radius, dedicated hardened workstations are issued as the only origin from which the highest tiers may be administered, a credential from one tier is blocked from authenticating across a tier boundary, and violations that would collapse the separation are alerted on.

**NIST Control Mapping:**
- **AC-6(2) (full):** requiring a non-privileged account for nonsecurity functions when a user holds privileged access.
- **AC-6(3) (partial):** authorizing network access to privileged commands only from dedicated administrative workstations.

**Deployment Type:** Cloud. The tier model applies wherever the cloud-hosted identity platform reaches.

**Affected Components:** Privileged Access Management; Privileged Access Workstation (PAW); Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-4.2.1: Administrative Tier Model Definition**
    - **Description:** Define the program's administrative tier model by assigning every system, service, and privileged role to a tier according to the blast radius of what it controls (identity and directory control planes at tier 0, servers and enterprise applications at tier 1, and end-user workstations and devices at tier 2), and document the model and its tier assignments in the AMP.
    - **Control Type:** Documentation
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The precondition every other activity in this outcome enforces against, made over the roles Privileged Access Control already defines; the tier assignment made here is the input that places the identity fabric in the highest consequence backup tier under Backup Coverage Strategy (Recover).

- **ID-4.2.2: Privileged Access Workstation Deployment and Hardening**
    - **Description:** Issue dedicated privileged access workstations built from a restricted hardened image, with email, general web browsing, and unapproved applications removed, and make them the only origin from which tier 0 and tier 1 administration is permitted.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** High
    - **Cost:** One-Time: High; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The hardened image is a restricted profile of the program's existing Secure Compute Baselines, defended by the same Endpoint Security agent mechanisms as the rest of the fleet; the stronger measure above the mandatory credential-separation floor Tiered Credential Isolation Enforcement provides.

- **ID-4.2.3: Tiered Credential Isolation Enforcement**
    - **Description:** Enforce, through logon-restriction policy in the identity platform and on the systems themselves, that a credential belonging to one administrative tier cannot authenticate to a system in another, so that an administrator working across tiers holds a separate account for each and no upper-tier credential is ever exposed on a lower-tier host.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Enforcement is bidirectional; a lower-tier credential reaching an upper-tier system would defeat the separation just as completely as the reverse.

- **ID-4.2.4: Tiering Compliance Monitoring and Violation Alerting**
    - **Description:** Monitor sign-in and authentication telemetry for logons that cross a tier boundary or that reach an upper-tier system from a device that is not a privileged access workstation, and alert on each so the exposure can be dispositioned and the affected credential rotated.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Consumes the sign-in telemetry Identity Platform Protection Tool Deployment (Identity Platform and Management) already produces rather than standing up a second collection path; a violation is treated as a credential-exposure event requiring rotation, not merely a policy deviation.

###### ID-4.3: Just in Time Access

**Design Intent:** The program stands up the privileged access management (PAM) tooling and the time-bound eligibility, activation, and expiration workflow that let an eligible identity elevate a privileged role on demand for a bounded window rather than holding it as standing access, so the default state of every privileged role is inactive and every elevation is an auditable, expiring grant.

**NIST Control Mapping:**
- **AC-2(6) (partial):** time-bound activation and automatic expiration of privileged roles as dynamic, runtime privilege changes.

**Deployment Type:** Cloud. PAM and JIT tooling runs against the privileged role model on the cloud-hosted identity platform.

**Affected Components:** Privileged Access Management.

**External Dependencies:** Dedicated PAM platform vendor, where the program procures one separate from the identity platform.

**Security Impact:** High

**Activities:**

- **ID-4.3.1: Privileged Access Management Tool Deployment**
    - **Description:** Deploy the privileged access management (PAM) or privileged identity management capability (whether a dedicated PAM platform or the identity platform's built-in privileged identity management feature) that enforces time-bound eligibility, activation, and expiration of privileged roles.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Moderate to High
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Operates on the privileged role model defined by Privileged Access Control, which must exist before eligibility and activation can be configured against it; recurring cost is Moderate where the capability is a feature of the already-licensed identity platform, High where a dedicated PAM platform is procured separately.

- **ID-4.3.2: Time-Bound Role Eligibility Configuration**
    - **Description:** Configure, in the PAM tool, which identities are eligible to activate which privileged roles and the maximum activation duration each role permits, and document the eligibility and duration policy in the AMP.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The maximum activation duration set here is the ceiling Automatic Expiration enforces.

- **ID-4.3.3: Activation Workflows**
    - **Description:** Configure the on-demand activation workflow (requiring justification, any required approval, and step-up authentication at activation time) through which an eligible identity elevates a privileged role for a bounded window.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The activation path Entitlement Lifecycle Workflows (Identities and Entitlements Lifecycle) points to as the owner of time-bound privileged elevation, distinct from that outcome's standing entitlement-change request path; step-up authentication reuses the policy defined by User Authentication Controls.

- **ID-4.3.4: Automatic Expiration**
    - **Description:** Configure the PAM tool to automatically deactivate an elevated privileged role at the end of its activation window without manual revocation, returning the identity to its non-elevated default state.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Enforces the maximum activation duration set by Time-Bound Role Eligibility Configuration.

###### ID-4.4: Privileged Credential Vaulting and Session Brokering

**Design Intent:** The program covers the privileged accounts that cannot be reduced to a role an identity activates on demand: built-in administrative accounts on network and security appliances, database engines, hypervisors, out-of-band management controllers, and standalone hosts. Every such credential is held in the PAM vault and released only on a justified, approved, time-bound checkout that rotates it on return; sessions are brokered so the credential is injected into the connection rather than handed to the administrator, and every session is recorded for review.

**NIST Control Mapping:**
- **IA-5(6) (partial):** vaulting these credentials, injecting them into a session rather than disclosing them, and rotating them on return.
- **AC-2(9) (partial):** the vault's conditions on release as the organization-defined conditions under which a shared or group account may be used.
- **IA-2(5) (partial):** the administrator authenticating individually to the broker before the shared credential is injected.
- **AU-14 (partial):** recording and logging the content of a privileged session.
- **AU-14(3) (partial):** the capability for an authorized reviewer to watch a privileged session in progress and end it.

**Deployment Type:** Cloud. Appliances, hypervisors, databases, and standalone hosts carry built-in administrative accounts across the cloud-hosted environment.

**Affected Components:** Privileged Access Management; Virtual Machine/Server; Network Infrastructure; Database Service.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-4.4.1: Privileged Credential Vaulting and Checkout**
    - **Description:** Bring every privileged account that cannot be role-activated under the privileged access management vault (appliance and network-device administrative accounts, database engine superuser accounts, hypervisor and out-of-band management accounts, and standalone local administrator accounts) and release each credential only on a justified, approved, time-bound checkout that rotates it automatically on return.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Covers the accounts Time-Bound Role Eligibility Configuration (Just in Time Access) cannot reach, since they are not roles in the identity platform; uses the same PAM tooling Privileged Access Management Tool Deployment stands up, and covers the local administrator accounts Tier 0 and Local Administrator Credential Rotation (Directory and Tier 0 Infrastructure Hardening) randomizes.

- **ID-4.4.2: Privileged Session Brokering**
    - **Description:** Route every privileged session to a vaulted account through the privileged access management broker, so the credential is injected into the connection by the broker and never reaches the administrator's workstation, clipboard, or terminal history.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** High
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** The administrator authenticates to the broker as themselves with the phishing-resistant authenticator User Authentication Controls mandates; complements rather than replaces Privileged Access Workstation Deployment and Hardening and Tiered Credential Isolation Enforcement (Privileged Access Workstations and Administrative Tiering).

- **ID-4.4.3: Privileged Session Recording and Monitoring**
    - **Description:** Record each brokered privileged session, capturing the commands and keystrokes issued and the screen content displayed, retain the recordings under the program's audit retention requirements, and give authorized reviewers the ability to watch a session in progress and terminate it.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Moderate
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Closes the accountability gap a shared account leaves even after vaulting and brokering: the checkout says who held the credential, the recording says what they did with it. Retention and tamper-resistance draw on Log Retention Strategy and Audit Log Integrity Protection (SIEM Platform, Detect).

###### ID-4.6: Emergency Access

**Design Intent:** The program provisions a small, tightly controlled set of break-glass accounts that deliver privileged access when the normal elevation path (Just in Time Access's PAM tooling, or the identity platform itself) is unavailable or cannot be reached, as in an identity-platform outage or network partition. It governs how these accounts are created and their credentials sealed, how they are strongly authenticated, how activated sessions are scope- and time-restricted, how every use is alerted on in real time, and how the path is periodically tested.

**NIST Control Mapping:**
- **AC-2(2) (partial):** minimal provisioning, strong authentication independent of the identity platform, scope- and time-restricted activation with automatic deactivation, and periodic testing of the emergency-account population.
- **AC-2(12) (partial):** watching the emergency-account population for use.
- **CP-13 (partial):** break-glass privileged access as the alternative security mechanism satisfying the access-control security function when the primary identity-platform path is unavailable.

**Deployment Type:** Cloud. Break-glass accounts are cloud identity infrastructure that must remain reachable wherever the normal elevation path this outcome backstops is operated.

**Affected Components:** Privileged Access Management; Virtual Machine/Server.

**External Dependencies:** None identified in source text.

**Security Impact:** High

**Activities:**

- **ID-4.6.1: Emergency Access Account Creation**
    - **Description:** Provision the minimal set of break-glass emergency accounts and seal their credentials under split-knowledge, out-of-band custody whose retrieval path does not depend on the primary identity platform (a hardware token or printed credential held in a safe under two-person control, or a vault instance authenticating against an independent local path), and record each account's purpose, custodians, sealed-custody arrangement, and retrieval procedure.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The custody mechanism must be reachable independently of the primary identity platform to avoid a circular dependency; credentials are resealed after every use by Emergency Account Testing and Maintenance Procedures.

- **ID-4.6.2: Emergency Account Authentication Protections**
    - **Description:** Enforce phishing-resistant multi-factor authentication on every emergency account using the same authenticator-strength policy required of standing privileged accounts, selecting an authenticator that does not depend on the centralized identity platform being reachable.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Reuses the phishing-resistant authenticator and multi-factor policy that carries User Authentication Controls' mappings, consistent with how Activation Workflows (Just in Time Access) reuses that same policy for step-up authentication.

- **ID-4.6.3: Emergency Session Scope and Time-Boxing**
    - **Description:** Constrain each activated emergency account with a restricted permission scope and a time-boxed session that deactivates automatically at its bound, and exclude these accounts from conditional-access and adaptive policy evaluation so that break-glass access grants only the capability the emergency requires while remaining usable when the policy engine itself is down.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The exemption from Adaptive, Risk-Based Access Control is deliberate: subjecting break-glass accounts to the policy engine whose unavailability is one of the conditions this path exists to survive would invert the control.

- **ID-4.6.4: Emergency Account Monitoring and Alerting**
    - **Description:** Generate a real-time, high-priority alert on any authentication or activation of an emergency account and route it to security operations, so that every break-glass use is surfaced immediately as an exceptional, reviewable event.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Draws on SIEM and audit-logging controls owned elsewhere rather than defining its own.

- **ID-4.6.5: Emergency Account Testing and Maintenance Procedures**
    - **Description:** Periodically exercise each emergency account and its documented break-glass procedure to confirm the credentials still function and the path is executable, rotate the credentials after every real or test use, document the test cadence in the AMP, and record the results of each test.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Semi-Annual)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Guards against the classic break-glass failure mode where credentials silently expire or the procedure rots before it is actually needed; reseals credentials into the custody arrangement Emergency Access Account Creation establishes.

###### ID-4.7: Access Process for Third-Party Support

**Design Intent:** The program governs how an external vendor's or third-party provider's support personnel are granted temporary, scoped access to troubleshoot or maintain a specific system or product they support, such as a network appliance vendor's engineer connecting during an active support case. Each engagement is approved per support case, routed through a workflow that fixes who authorizes it and the scope and duration it grants, monitored and audit-logged while active, and deactivated automatically when the approved bound elapses or the case closes.

**NIST Control Mapping:**
- **MA-4 (partial):** approval, monitoring, and case-bound scope/duration for nonlocal maintenance by an external party.
- **MA-4(1) (partial):** logging the nonlocal maintenance session and reviewing those records for anomalous behavior.
- **AC-2(2) (partial):** automatic disabling of a vendor engagement's temporary access at the bound its approval fixed.
- **PS-7 (partial):** the access-granting, approval-routing, and monitoring slice of external-provider personnel security.
- **AC-17(1) (partial):** automated mechanisms to monitor and control the vendor's remote session.

**Deployment Type:** Cloud. Vendor support engagements are approved, scoped, monitored, and automatically deactivated wherever the supported cloud-hosted system or product runs.

**Affected Components:** Privileged Access Management.

**External Dependencies:** External vendor/OEM support organizations whose personnel perform nonlocal maintenance under an active support case.

**Security Impact:** High

**Activities:**

- **ID-4.7.1: Vendor Support Access Approval**
    - **Description:** Require each vendor support engagement to be requested against a specific, open support case and route it to an authorized sponsor or approver who determines the vendor engineer's eligibility, the systems in scope, and the time bound of the access, and document the vendor-support access policy in the AMP.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The case-bound counterpart to External User Sponsorship and Local Identity Binding (External PKI Trust and Sponsorship), authorizing a single, time-bound engagement rather than an enduring relationship.

- **ID-4.7.2: Vendor Support Approval Workflows**
    - **Description:** Configure the approval-routing workflow that carries a vendor support request through the required reviewers and any escalation path, and that fixes the access scope and duration each level of approval is permitted to grant.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The routing mechanism that carries the request Vendor Support Access Approval authorizes and bounds what that approval may grant.

- **ID-4.7.3: Vendor Support Access Monitoring and Audit Logging**
    - **Description:** Monitor and record the vendor's session activity for the duration of the engagement and retain an audit trail of the access that was granted and the actions taken under it, so external support activity inside the environment is observable while active and reviewable afterward.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Draws on the remote-access and audit-logging controls owned by the Network and Operate content rather than defining its own.

- **ID-4.7.4: Vendor Engagement Automatic Deactivation**
    - **Description:** Disable each vendor engagement's access automatically when the time bound its approval fixed elapses or the support case that justified it closes, without waiting on a sponsor or administrator to remember to revoke it.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Continuous
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** A duration nobody enforces is a bound in a ticket rather than a control; Vendor Support Access Approval and Vendor Support Approval Workflows fix the duration this activity enforces.

##### ID-5: Account Management Planning

###### ID-5.1: Account Management Plan (AMP)

**Design Intent:** The program consolidates the account-management determinations, criteria, and procedures produced across the domain's four other capabilities into a single, authoritative, AO-facing document: assurance-level criteria, authenticator policy, service-account and credential-rotation procedures, and privileged-elevation eligibility all live in the AMP rather than scattered across their own outcomes.

**NIST Control Mapping:**
- **AC-1 (partial):** the account-management slice of the access-control policy-and-procedures requirement.

**Deployment Type:** Cloud. The AMP is a governing document authored, approved, and periodically revised for the program's cloud-hosted identity estate.

**Affected Components:** Identity Platform.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

**Activities:**

- **ID-5.1.1: AMP Development and Authoring**
    - **Description:** Author the Account Management Plan, consolidating the assurance-level criteria, authenticator policy, service-account and credential-rotation procedures, and privileged-elevation eligibility produced across the domain's four capabilities into a single governing document.
    - **Control Type:** Documentation
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** One-Time
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Authored once the determinations it consolidates exist (including Identity Assurance Level Determination and Re-Proofing Triggers, Phishing-Resistant Authenticator Selection, Service Account Creation, and Time-Bound Role Eligibility Configuration) and depends on them rather than defining them from scratch; its one-time issuance is thereafter kept current by AMP Periodic Review and Revision.

- **ID-5.1.2: AMP Review and Approval**
    - **Description:** Route the drafted AMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)

- **ID-5.1.3: AMP Periodic Review and Revision**
    - **Description:** Review the AMP on a defined cadence and revise it to reflect changes in the identity platform, account-management procedures, or governing requirements.
    - **Control Type:** Documentation
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 1 (Mandatory, required for ATO)
    - **ConMon Activity:** Periodic (Annual)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** Supersedes the one-time issuance produced by AMP Development and Authoring, keeping the plan current as the determinations it consolidates change over time.

###### ID-5.2: AMP Compliance Verification

**Design Intent:** The program periodically audits identity-platform configuration, PAM tool settings, and account-management procedures across all four of the domain's other capabilities against what the AMP documents, surfacing drift between written policy and what is actually implemented.

**NIST Control Mapping:**
- **CA-7 (partial):** the identity/account-management slice of the program's continuous monitoring obligation.

**Deployment Type:** Cloud. Reconciliation compares the AMP against live cloud-hosted identity-platform and PAM tool configuration.

**Affected Components:** Identity Platform.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

**Activities:**

- **ID-5.2.1: AMP-to-Configuration Reconciliation**
    - **Description:** Compare live identity-platform, PAM tool, and account-management configuration against the determinations the AMP documents (assurance-level criteria, authenticator policy, role eligibility and duration, credential-rotation cadence, and similar), and produce a variance report identifying where implementation has drifted from the written plan.
    - **Control Type:** Technical
    - **Cross-Cutting Discipline:** Automate
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Quarterly)
    - **Level of Effort:** Moderate
    - **Cost:** One-Time: Moderate; Recurring: Low
    - **Time Estimation:** Medium-term (3–6 months)
    - **Supplemental Guidance:** Replaces a manual, document-by-document comparison with a tool-driven reconciliation run on a repeatable cadence.

- **ID-5.2.2: AMP Compliance Finding Remediation and Escalation**
    - **Description:** Track each variance AMP-to-Configuration Reconciliation identifies through to remediation, and escalate findings that remain unresolved past a defined threshold to the accountable authority for risk acceptance or corrective action.
    - **Control Type:** Process
    - **Cross-Cutting Discipline:** None
    - **Maturity Model:** Level 2 (Recommended, strengthens ATO posture)
    - **ConMon Activity:** Periodic (Event-Driven)
    - **Level of Effort:** Low
    - **Cost:** One-Time: Low; Recurring: Low
    - **Time Estimation:** Short-term (1–3 months)
    - **Supplemental Guidance:** The closing half of the reconciliation loop AMP-to-Configuration Reconciliation opens; event-driven because its sole trigger is a variance raised by that quarterly reconciliation.

#### DI: Device and Infrastructure

##### DI-1: Asset Management

###### DI-1.1: Asset Inventory and Discovery

**Design Intent:** The program will maintain a continuously current, authoritative inventory of its non-OT assets (compute, storage, and platform services), populated and kept accurate through active discovery mechanisms — network scanning, agent reporting, and the cloud provider's own resource-inventory, resource-graph, and resource-creation event interfaces — so that unmanaged or unauthorized assets and ungoverned cloud accounts surface for reconciliation rather than persisting as blind spots. Because this program is cloud-only, discovery relies on provider-native inventory and event APIs rather than network probing of on-premises hosts.

**NIST Control Mapping:**
- CM-8 (partial) — authoritative component-inventory obligation for the compute, storage, and platform-service asset classes reachable by active discovery and agents.
- CM-8(1) (partial) — the inventory record is updated as assets are provisioned, changed, and retired rather than reconstructed after the fact.
- CM-8(2) (partial) — continuous scanning and agent/API reporting keep the inventory current, complete, and accurate.
- CM-8(3) (partial) — automated discovery of unmanaged or unauthorized components, including cloud accounts/subscriptions never enrolled under the governed landing zone.

**Deployment Type:** Cloud (active discovery reaches cloud-hosted resources and managed platform services through the provider's own inventory and event interfaces; network scanning and agent reporting supplement this for any addressable hosts the program operates in-cloud).

**Affected Components:** Compute (including ephemeral container and serverless resources); Storage/Database; Application/API (managed platform services reached via provider resource-inventory, resource-graph, and resource-creation event APIs).

**External Dependencies:** Cloud provider's native resource-inventory, resource-graph, and resource-creation-event APIs, or a third-party Cloud Security Posture Management (CSPM) platform, as the mechanism active discovery depends on.

**Security Impact:** High

###### DI-1.3: Resource Tagging and Ownership Strategy

**Design Intent:** Every asset the program discovers will be assigned an accountable owner and organized under a consistent, required-tag taxonomy (owner, environment, data classification, mission-impact criticality, system boundary, and vendor end-of-life/end-of-support dates), with tool-enforced controls verifying that required tags stay present and current as assets are provisioned and changed. In the program's cloud environment this is realized through native tag policy applied as policy-as-code.

**NIST Control Mapping:**
- CM-8(4) (full) — accountable-owner information is assigned to every asset and its currency is enforced; this outcome carries the accountability-information obligation in full.

**Deployment Type:** Cloud (the required-tag taxonomy and its enforcement apply to the program's cloud estate, with tags enforced natively through cloud tag policies applied as policy-as-code).

**Affected Components:** Compute; Storage/Database; Network Infrastructure; Application/API — the general-purpose estate whose resources carry the required tags natively and against which tool-driven tag validation runs.

**External Dependencies:** Cloud provider's native tag-policy / policy-as-code enforcement engine.

**Security Impact:** Moderate

###### DI-1.4: Security Team Visibility

**Design Intent:** The security organization will hold least-privilege but sufficient read and audit access into the program's asset inventory, discovery, and tagging tooling, and the asset and tagging data that tooling holds will be fed into SOC monitoring, vulnerability management, and incident-response workflows so asset context is available where security operations act on it rather than siloed in the asset-management plane.

**NIST Control Mapping:**
- AC-6(1) (partial) — authorizes security personnel's access to security-relevant inventory, discovery, and tagging information; partial because only the access-authorization half of the outcome maps to a discrete control (the operational-integration half is an organizational/process interface owned by the Operate pillar).

**Deployment Type:** Cloud (security personnel need authorized read and audit access into the cloud-hosted asset-management tooling, and that tooling's data must reach security operations).

**Affected Components:** Identity Lifecycle and Governance (access grants scoped and re-reviewed on the identity plane); Application/API (the inventory, discovery, and tagging systems, and the interfaces feeding SOC monitoring, vulnerability management, and incident response).

**External Dependencies:** Identity pillar's access-management/RBAC machinery, which enforces the security organization's access grants; Operate pillar's SOC monitoring, vulnerability-management, and incident-response workflows, which consume the fed inventory and tagging data.

**Security Impact:** Moderate

##### DI-2: Asset Lifecycle

###### DI-2.1: Secure Resource Provisioning

**Design Intent:** Every compute, storage, or platform-service resource will enter the environment already hardened: automated provisioning mechanisms (infrastructure-as-code modules, hardened base images, and landing-zone guardrails) bake secure configuration settings into every new resource by default, and an approval gate confirms the secure baseline and required tags before deployment. This establishes the secure starting posture that change control and every downstream protective control build on.

**NIST Control Mapping:**
- CM-6(1) (partial) — automated provisioning mechanisms apply secure configuration defaults at creation; carries only the provisioning-time apply dimension, with ongoing manage/verify carried jointly by the drift-monitoring outcomes in Configuration Policy Orchestration.

**Deployment Type:** Cloud (resources are stood up through provisioning templates, hardened images, and landing-zone guardrails; the pre-deployment approval gate is a local process requiring no external connectivity).

**Affected Components:** Compute; Storage/Database; Network Infrastructure; Infrastructure-as-Code (IaC) — the templates and modules in which the secure defaults are encoded.

**External Dependencies:** Cloud provider's native landing-zone account/subscription/network scaffolding and policy-as-code guardrails, which the provisioning mechanism deploys into.

**Security Impact:** High

###### DI-2.2: Asset Lifecycle Change Control

**Design Intent:** Every modification to a provisioned compute, storage, or platform-service asset will be reviewed, risk-assessed, approved, tested pre-implementation, and validated post-implementation against the secure baseline, with a documented emergency path that trades pre-approval for mandatory retrospective review so urgent changes remain captured by the change record rather than bypassing it.

**NIST Control Mapping:**
- CM-3 (partial) — review, approval, disapproval, documentation, and expedited/retrospective-review clauses of change control for the program's compute, storage, and platform-service assets.
- CM-3(2) (full) — approved changes are tested and validated in a representative non-production environment and documented before the implementation is finalized.
- CM-4 (partial) — proposed changes are analyzed for security impact (affected components, blast radius, control implications) prior to implementation.
- CM-4(1) (partial) — the impact analysis is empirically validated in a separate test environment before implementation.

**Deployment Type:** Cloud (approval, impact analysis, pre-implementation testing, post-change validation, and the emergency path govern modifications to cloud-hosted assets; the change record is maintained locally and requires no external connectivity).

**Affected Components:** Compute; Storage/Database; Application/API (platform-service and application configuration changes follow the same change path).

**External Dependencies:** Manage pillar's Configuration Control Board, which receives escalations and holds standing oversight of the change-control process.

**Security Impact:** High

###### DI-2.3: Resource Decommissioning Governance

**Design Intent:** No compute, storage, or platform-service resource will leave the environment without secure sanitization, deallocation, and reclamation of every identity, key, and network access path it held; the program will also continuously find resources that remain in inventory but have outlived a valid owner, purpose, or business justification, reconciling them to an owner or driving them into decommissioning, and will forecast approaching vendor end-of-life/end-of-support dates far enough ahead to fund and schedule a refresh, upgrade, or documented continued-use justification.

**NIST Control Mapping:**
- MP-6 (partial) — sanitization/wiping of a decommissioned resource so no residual data survives; partial because access reclamation relies on the Identity pillar's deprovisioning controls.
- MP-6(1) (partial) — the governed procedure that reviews, approves, tracks, documents, and verifies each sanitization action.
- CM-8 (partial) — independent claim for detecting recorded-but-orphaned resources that have outlived their owner, purpose, or justification (distinct from the unrecorded/unauthorized-component discovery claim in Asset Management).
- SA-22 (partial) — forecasting, disposition decision, and continued-use justification record for assets approaching vendor end-of-life/end-of-support.

**Deployment Type:** Cloud (sanitization and deallocation on retirement, orphaned-resource detection against the inventory, and end-of-support forecasting all apply to the program's cloud-hosted resources).

**Affected Components:** Compute; Storage/Database; Network Infrastructure; Application/API.

**External Dependencies:** Identity pillar's deprovisioning controls, which reclaim the retired resource's identities, keys, and network access.

**Security Impact:** High

##### DI-3: Baseline Configuration Standards

###### DI-3.1: Secure Configurations

**Design Intent:** The program will adopt and document its reference architecture and configuration-hardening frameworks, build the cloud landing zone scaffolding (hardened accounts, subscriptions, network structure, and policy-as-code guardrails) that new resources deploy into, and maintain a version-controlled infrastructure-as-code mechanism that encodes those decisions as repeatable, deployable infrastructure — establishing the single derivation point every concrete compute, storage, and platform-service baseline is built from.

**NIST Control Mapping:**
- CM-2 (partial) — owns the baseline-configuration framework and methodology (reference architecture, hardening frameworks, landing zones, IaC mechanism) from which asset-class baselines are derived.
- CM-2(2) (partial) — the version-controlled IaC repository automatically maintains the baseline's currency, completeness, accuracy, and ready availability.

**Deployment Type:** Cloud (the reference architecture, configuration frameworks, and IaC templates are the derivation point for the program's cloud baselines; Cloud Landing Zones is a cloud-native mechanism built specifically for this environment).

**Affected Components:** Compute; Storage/Database; Network Infrastructure (the hardened account, subscription, and network scaffolding new resources deploy into); Infrastructure-as-Code (IaC).

**External Dependencies:** Cloud provider's native account, subscription, and network primitives that the landing-zone scaffolding is built on.

**Security Impact:** High

###### DI-3.2: Secure Compute Baselines

**Design Intent:** The program will produce and maintain hardened, framework-conformant golden images and baselines for every compute form factor it operates — virtual machine/server images, container base images, and the container orchestration control plane's hardened configuration (control-plane and node settings, Pod Security Standards, default network policies, and RBAC defaults) — each stripped to mission-essential functionality so every workload starts from a known-hardened state.

**NIST Control Mapping:**
- CM-2 (partial) — the compute-specific slice of baseline-configuration ownership: golden images and orchestration baseline for the program's compute assets.
- CM-7 (partial) — least-functionality: each baseline is hardened down to mission-essential services, ports, and software.

**Deployment Type:** Cloud (the golden-image and orchestration baselines apply uniformly to the program's cloud compute estate; Baseboard Management Controller hardening does not apply, since the cloud provider owns the physical hardware and exposes no management controller to the tenant).

**Affected Components:** Virtual Machine/Server (hardened base images for server and workload virtual machines); Container (minimal, framework-conformant base images); Container Orchestration Control Plane (hardened control-plane/node configuration, Pod Security Standards, default network policies, RBAC defaults); Application/API (application images layered onto the base container images).

**External Dependencies:** Application domain's Image Signing outcome (Automated Image Signing in Build Pipeline and Signature Verification Enforcement at Deploy), which binds and verifies signatures on container images built from these baselines; Application domain's Policy-as-Code Evaluation outcome, whose admission-controller engine enforces the orchestration baseline at runtime.

**Security Impact:** High

###### DI-3.3: Secure Storage Baselines

**Design Intent:** The program will define and maintain secure default configurations for its cloud object/file storage and managed database services, constraining who may reach, read, or export a repository, keeping it off any network it has no reason to be reachable from, and enabling access and audit logging, so every bucket, share, and database instance starts from a known-hardened, non-exposed state. Encryption of the data these repositories hold is a complementary concern owned elsewhere.

**NIST Control Mapping:**
- CM-2 (partial) — the storage- and database-specific slice of the baseline-configuration obligation for the program's cloud object storage, file storage, and managed database services.

**Deployment Type:** Cloud (the cloud-native storage and database baselines govern the program's object stores, file storage, and managed database services).

**Affected Components:** Database Service (secure default configuration of managed database engines); Object/File Storage (access exposure, network isolation, and audit logging of object stores).

**External Dependencies:** Data domain's Default Data at Rest Encryption outcome, which owns encryption of the data these repositories hold (this baseline governs the repository's configuration surface only, not its encryption).

**Security Impact:** High

###### DI-3.4: Secure Platform Services and Application Baselines

**Design Intent:** The program will define and maintain secure baseline configurations for its managed cloud platform services (PaaS, serverless, and integration/messaging services) and for how applications — whether program-built or self-hosted third-party/COTS products — are deployed and configured on their hosting platform, disabling unnecessary features, default public endpoints, and sample content, and enforcing least-privilege service settings and private connectivity.

**NIST Control Mapping:**
- CM-2 (partial) — the platform-service- and application-configuration slice of the baseline-configuration obligation.
- CM-7 (partial) — least-functionality applied at the platform-service and application-hosting layer (disabled unnecessary features, default endpoints, sample content, and unneeded management interfaces).

**Deployment Type:** Cloud (Cloud Platform Services Secure Baselines is cloud-native, covering managed PaaS, serverless, and integration/messaging services; Secure Application Baselines governs the hosting-platform configuration of the program's cloud-deployed applications, whether program-built or self-hosted third-party/COTS).

**Affected Components:** Serverless/Platform Service; First-Party/Custom Application Code (deployment/runtime configuration, not code); Self-Hosted Third-Party Application (COTS), governed on identical hosting-platform terms.

**External Dependencies:** Application domain's code-level SDLC security controls (SAST, dependency and container-image scanning), which this baseline explicitly complements rather than duplicates.

**Security Impact:** High

##### DI-4: Configuration Policy Orchestration

###### DI-4.2: Policy Service Restrictions

**Design Intent:** The program will define and maintain a governed, environment-wide policy specifying which network-facing and operating-system-level services, ports, and protocols may run on program assets, and fix the enforcement scope and mechanisms (host-based firewalls, service managers, platform service controls) that apply it, so the permitted-service set is an enforceable standard rather than an implicit property of whatever image an asset was last built from.

**NIST Control Mapping:**
- CM-7 (partial) — the ongoing, environment-wide least-functionality policy governing which services, ports, and protocols may run on live assets, and its enforcement scope; distinct from the baseline-time least-functionality dimension owned in Baseline Configuration Standards.

**Deployment Type:** Cloud (the permitted-service policy and its enforcement scope bind the program's cloud compute and application assets through host-based and platform-native enforcement points that do not depend on external connectivity).

**Affected Components:** Compute (servers, virtual machines, and container hosts); Application/API (application and platform-service listeners reached through platform service controls).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### DI-4.3: Unapproved Service Usage Monitoring and Alerting

**Design Intent:** The program will periodically review the live environment for unnecessary, nonsecure, or unapproved services, ports, protocols, and software still running against the permitted-service policy, and route findings into automated alerting and a defined disposition workflow, turning the permitted-service policy from a static document into a continuously checked posture.

**NIST Control Mapping:**
- CM-7(1) (partial) — periodic review of the live environment to identify unnecessary and nonsecure functions, ports, protocols, software, and services still running; owns the review-identify-and-alert dimension, with terminal disable/remove disposition executed downstream.

**Deployment Type:** Cloud (the review enumerates running services, listening ports, and installed software on the program's cloud-hosted assets, run directly against the assets rather than through an external service).

**Affected Components:** Compute (servers, virtual machines, and container hosts); Application/API (application and platform-service listeners).

**External Dependencies:** None identified in source text (the review runs against the permitted-service policy Policy Service Restrictions maintains internally).

**Security Impact:** High

###### DI-4.4: Compute Configuration Monitoring

**Design Intent:** The program will continuously scan its live virtual machines, containers, and orchestration platform against their documented Secure Compute Baselines, alert when a running configuration has drifted, and surface the fleet's compliance posture on a compute-configuration dashboard, confirming that the hardened posture applied at provisioning has not decayed.

**NIST Control Mapping:**
- CM-6(1) (partial) — automated scanning of live compute assets against their documented baseline and alerting on deviation; one member of a joint claim (with Storage and Platform Services/Application Configuration Monitoring, and Secure Resource Provisioning) completing the manage/apply/verify dimensions of the enhancement.

**Deployment Type:** Cloud (compute assets are scanned against their documented baseline directly, with no dependency on external connectivity for the evaluation itself).

**Affected Components:** Virtual Machine/Server; Container; Container Orchestration Control Plane; Application/API (workloads hosted on the scanned compute assets).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### DI-4.5: Storage Configuration Monitoring

**Design Intent:** The program will continuously evaluate its cloud object storage, file storage, and managed database services against their documented Secure Storage Baselines and alert on any divergence toward public exposure, loss of network isolation, or disabled audit logging, tracking the resulting compliance posture on a dedicated dashboard.

**NIST Control Mapping:**
- CM-6(1) (partial) — automated management and verification of live storage/database service configuration against baseline; the storage-and-database member of the four-way joint CM-6(1) claim across compute, storage, and platform-service asset classes.

**Deployment Type:** Cloud (both monitored activities target the program's cloud-native object/file storage and managed database services).

**Affected Components:** Database Service; Object/File Storage — scoped to each service's own configuration surface (exposure, network isolation, audit logging), not the encryption of the data it holds.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### DI-4.6: Platform Services and Application Configuration Monitoring

**Design Intent:** The program will continuously evaluate its managed platform services, PaaS/serverless offerings, and application-hosting configuration against their documented Secure Platform Services and Application Baselines, alerting the moment a live configuration drifts (such as a re-enabled public endpoint or a loosened platform-service setting), and surface findings on a platform/application configuration dashboard.

**NIST Control Mapping:**
- CM-6(1) (partial) — automated evaluation of live platform-service and application-hosting configuration against baseline and alerting on drift; the platform-service-and-application member of the four-way joint CM-6(1) claim.

**Deployment Type:** Cloud (managed platform services and application-hosting configuration are evaluated against baseline directly, with the scan run against the service's own configuration).

**Affected Components:** Serverless/Platform Service; First-Party/Custom Application Code; Self-Hosted Third-Party Application (COTS) — scoped to hosting-runtime and infrastructure-configuration, not application code.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### DI-4.8: Vulnerability and Patch Management

**Design Intent:** The program will govern its vulnerability and patch lifecycle for compute, storage, platform-service, network-infrastructure, and self-hosted third-party/COTS application assets: setting a remediation service-level policy by severity tier, defining risk-based prioritization criteria (CVSS with temporal/environmental adjustment, CISA KEV membership, EPSS score, asset criticality, and network reachability), staging patches through pilot rings with a documented rollback path, deploying and applying updates through an automated patch-management mechanism, tracking compliance status against policy, ingesting mandatory security directives (IAVA/IAVB/IAVT) and tracking their own compliance deadlines, and running a formal exception/risk-acceptance workflow for flaws that cannot be remediated on schedule.

**NIST Control Mapping:**
- SI-2 (partial) — the program's flaw-remediation policy, SLA, prioritization, testing-before-install, deployment mechanism, and status tracking (a jointly-tracked, multi-activity claim on the base).
- SI-2(2) (partial) — automated determination of whether components have applicable security updates installed.
- SI-2(3) (partial) — severity-tiered benchmarks for corrective actions.
- SI-5 (partial) — intake and compliance tracking of externally issued vulnerability alerts and security directives against their own mandated deadlines.
- RA-5 (partial) — risk-based ranking of discovered vulnerabilities in accordance with an organizational risk assessment (the prioritization dimension; scanning is owned by Endpoint Detection).
- RA-7 (partial) — formal risk acceptance of a vulnerability or missing patch that cannot be remediated within the standard SLA.
- CM-2(3) (partial) — retention of prior known-good images/configuration versions that make a patch rollback executable.

**Deployment Type:** Cloud (the remediation SLA, prioritization criteria, staged rollout, automated patch deployment, and compliance tracking apply across the program's cloud-hosted, agentable IT estate).

**Affected Components:** Compute; Storage/Database; Self-Hosted Third-Party Application (COTS) — vendor security patches for self-hosted COTS products are remediated through this same SLA, prioritization, staged-rollout, and tracking lifecycle; Network Infrastructure (remediation SLA applies even though the automated push mechanism does not reach network devices directly).

**External Dependencies:** CISA Known Exploited Vulnerabilities (KEV) catalog and EPSS exploit-prediction scoring, both consumed as exploitability inputs to the prioritization criteria.

**Security Impact:** High

###### DI-4.9: Unpatchable/Legacy Asset Compensating Controls

**Design Intent:** For any IT asset that cannot receive a security patch at all — an end-of-life system, an unsupported operating-system version, or a legacy application — the program will apply compensating controls in place of the fix it cannot take: constrain its network reachability through segmentation and isolation, shield its known vulnerabilities in transit through IPS/WAF-based virtual patching, and subject it to heightened monitoring beyond the fleet baseline.

**NIST Control Mapping:**
- RA-7 (partial) — the mitigate-in-place risk response of applying compensating controls where a fix cannot be applied, distinct from the Exception and Risk Acceptance Workflow's formal risk-acceptance slice.
- SI-4 (partial) — heightened monitoring attention on the unpatchable asset subset beyond the fleet baseline.

**Deployment Type:** Cloud (an asset can become unpatchable in the program's cloud environment through end-of-life hardware images, an unsupported operating-system version, or a legacy application, and the isolation, shielding, and heightened-monitoring responses apply there).

**Affected Components:** Compute; Application/API; Segmentation Policy (the zone/micro-segmentation machinery an unpatchable asset is placed behind); Web Application Firewall; Intrusion Detection/Prevention System (IDPS) (the inherited inspection apparatus virtual patching is authored on).

**External Dependencies:** Network and Environment domain's segmentation, WAF, and IDPS controls, which this outcome applies rather than defines; Operate pillar's Detection apparatus, which the heightened-monitoring activity leans on rather than reproduces.

**Security Impact:** High

##### DI-5: Endpoint Security

###### DI-5.1: Execution and Device Control

**Design Intent:** The program will configure its endpoint protection platform's attack-surface-reduction rules and a deny-by-default application allowlist so only authorized executables, scripts, and installers run on its compute hosts, and will restrict which removable media and peripheral device classes may connect and move data, enforcing at runtime the program-execution prevention and software allowlisting that the compute baselines defer to this control.

**NIST Control Mapping:**
- CM-7(2) (partial) — rule-based blocking of high-risk execution vectors (program-execution prevention in accordance with rules of authorized/unauthorized behavior).
- CM-7(5) (partial) — deny-by-default, permit-by-exception software allowlisting.
- MP-7 (partial) — logical, EPP-enforced restriction on removable/portable storage media use.
- SC-41 (partial) — logical disabling/restriction of peripheral device classes and I/O ports (USB, Bluetooth, and other portable I/O).

**Deployment Type:** Cloud (the EPP's execution and peripheral controls are configured and enforced on the managed compute fleet; the allowlist, rule set, and device-control policy are evaluated locally on the host and depend on no external service).

**Affected Components:** Virtual Machine/Server (the compute hosts carrying the EPP agent enforcing execution and device control).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### DI-5.2: Malicious Code Protection

**Design Intent:** The program will deploy the endpoint protection platform's behavioral and heuristic anti-malware engine as the mandatory floor across its compute fleet, layering path-specific protections above it: controlled folder access against unauthorized encryption, host-level blocking of malicious network destinations and web content, and sensor-based runtime protection on containers and cloud workloads a conventional agent cannot be installed on.

**NIST Control Mapping:**
- SI-3 (partial) — malicious-code protection, claimed as distinct slices across the behavioral engine, controlled-folder access, host-level network/web blocking, and container/workload runtime protection.

**Deployment Type:** Cloud (the anti-malware engine and its layered protections are deployed across the program's cloud compute and workload fleet).

**Affected Components:** Virtual Machine/Server; Container (containers, container hosts, and cloud compute workloads reached by runtime-protection sensors specifically because a conventional agent cannot be installed on them).

**External Dependencies:** EPP/EDR vendor's cloud-delivered reputation, threat-intelligence, and machine-learning verdict services, and its definition-set update feed.

**Security Impact:** High

###### DI-5.3: Host Hardening and Integrity Protection

**Design Intent:** The program will enable memory-corruption exploit mitigations (DEP, ASLR, control-flow guard) and tamper-protection controls for its endpoint protection agent across the compute fleet, and enforce a default-deny inbound host-firewall ruleset, so that the preventive tier remains enforceable and an adversary already executing code on a host cannot trivially disable the agent that protects it.

**NIST Control Mapping:**
- SC-7(12) (partial) — host-based default-deny inbound firewall ruleset.
- SI-7 (partial) — tamper protection of the EPP/EDR agent's own integrity against being disabled, uninstalled, or modified.
- SI-16 (partial) — memory-corruption exploit mitigations enforced on the compute fleet.

**Deployment Type:** Cloud (exploit mitigations, agent tamper protection, and the host-firewall ruleset are enforced across the program's cloud compute fleet, each configured locally on the host).

**Affected Components:** Virtual Machine/Server (the compute fleet on which exploit mitigations, agent tamper protection, and the host-firewall ruleset all operate).

**External Dependencies:** Application domain's Compiler and Linker Hardening Flag Enforcement outcome, whose build-time settings determine whether a program-built binary can actually benefit from these runtime exploit mitigations.

**Security Impact:** High

###### DI-5.4: Endpoint Detection

**Design Intent:** The program will deploy and operate on-device detection mechanisms across its compute fleet — authenticated vulnerability scanning, file integrity monitoring, EDR sensor telemetry with custom file- and network-based indicator matching, boot-integrity/device-health attestation, and analyst-driven threat hunting — to surface compromises, vulnerabilities, and unauthorized changes that preventive controls did not stop.

**NIST Control Mapping:**
- RA-5 (partial) — authenticated scanning that discovers vulnerabilities and misconfigurations on compute hosts.
- RA-5(2) (partial) — continuously current scanner plugin/signature feed.
- RA-5(5) (partial) — privileged/authenticated access the scanner holds on scanned components.
- RA-10 (partial) — analyst-driven threat hunting for indicators of compromise evading existing controls.
- SI-4 (partial) — EDR sensor deployment (monitoring-coverage dimension) and passive/audit-mode operation (observe-and-alert dimension).
- SI-4(2) (partial) — automated near-real-time analysis of endpoint process, file, and behavioral telemetry.
- SI-4(5) (partial) — alerting defined personnel on an indication of compromise.
- SI-4(7) (partial) — automatic kill/quarantine/block of a detected malicious process.
- SI-4(24) (partial) — custom file- and network-based indicator-of-compromise matching.
- SI-7(1) (partial) — file integrity monitoring of critical system files, directories, and registry locations.
- SI-7(9) (partial) — measured-boot/TPM-backed boot-integrity attestation.
- SI-7(10) (partial) — secure-boot protection of boot firmware.

**Deployment Type:** Cloud (the scanners, sensors, and integrity monitors are deployed across the program's cloud compute fleet).

**Affected Components:** Virtual Machine/Server (the compute-host fleet instrumented by the vulnerability scanner, file integrity monitor, EDR sensor, custom indicators, and boot attestation).

**External Dependencies:** Vulnerability scanner vendor's continuously-updated plugin/signature feed; EDR/XDR platform vendor's management and analysis plane (typically vendor-hosted).

**Security Impact:** High

###### DI-5.5: Endpoint Response

**Design Intent:** The program will operate the response actions its EDR/XDR platform exposes across the compute fleet — cross-source detection correlation, automated investigation and remediation, remote device and file remediation, network isolation of a compromised host, and interactive live-response forensic sessions — giving the security organization the means to contain and remediate a compromised endpoint directly, while the broader incident-response process and orchestration remain owned elsewhere.

**NIST Control Mapping:**
- IR-4 (partial) — device-level and file-level remediation actions (killing a malicious process, deleting a malicious artifact, running an approved remediation script; quarantining, deleting, or restoring malicious files).
- IR-4(1) (partial) — automation-driven triage, context-gathering, and remediation performed by the platform with minimal analyst involvement.
- IR-4(4) (partial) — cross-source correlation of endpoint, network, identity, and cloud telemetry into a unified incident view.
- IR-4(5) (partial) — configurable capability to network-quarantine a compromised host while preserving its management channel.
- IR-4(12) (partial) — interactive remote-shell live-response session for real-time forensic examination and remediation on the live device.

**Deployment Type:** Cloud (the EDR/XDR platform's response actions are invoked against the program's cloud compute fleet).

**Affected Components:** Virtual Machine/Server (the compute fleet the correlation, automated investigation, device/file remediation, isolation, and live-response session all act on).

**External Dependencies:** Operate pillar's Response domain, which owns the orchestration, SOAR playbooks, and approval workflows that decide when and how these endpoint mechanisms are triggered; Operate pillar's Evidence Preservation and Forensic Capabilities outcome, which owns offline forensic examination of evidence this capability's live-response session collects.

**Security Impact:** High

##### DI-6: Configuration Management Planning

###### DI-6.1: Configuration Management Plan (CMP)

**Design Intent:** The program will consolidate the configuration-management determinations produced across Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security — secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds — into a single, AO-facing, formally approved Configuration Management Plan, reviewed and revised on a defined cadence.

**NIST Control Mapping:**
- CM-1 (partial) — the configuration-management slice of the program's policy-and-procedures requirement.
- CM-9 (full) — the program's configuration management plan: roles/responsibilities, configuration-item identification and management across the lifecycle, formal approval, and protection from unauthorized disclosure/modification.

**Deployment Type:** Cloud (the CMP is authored, approved, and periodically revised for the program's cloud estate as a whole).

**Affected Components:** Compute; Storage/Database; Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

##### DI-7: Vulnerability and Patch Management Planning

###### DI-7.1: Vulnerability and Patch Management Plan (VPMP)

**Design Intent:** The program will consolidate its flaw-remediation determinations — remediation service levels by severity tier, risk-based prioritization criteria, security-directive intake and compliance-tracking procedure, and the exception/risk-acceptance workflow — into a single, AO-facing Vulnerability and Patch Management Plan, giving scanning, patching, and compliance-tracking activities one authoritative source to measure against.

**NIST Control Mapping:**
- RA-1 (partial) — the risk-assessment slice of the policy-and-procedures requirement (prioritization criteria and risk-acceptance workflow).
- SI-1 (partial) — the system-and-information-integrity slice of the same policy-and-procedures requirement (remediation timeframes and flaw-correction procedures).

**Deployment Type:** Cloud (the VPMP is authored, approved, and periodically revised for the program's cloud estate as a whole).

**Affected Components:** Compute; Storage/Database; Network Infrastructure; Application/API.

**External Dependencies:** Application domain's Fielded Dependency Vulnerability Monitoring and Artificial Intelligence domain's AI Dependency Vulnerability Scanning, which each route their own dependency-patch timeframe policy into this plan rather than maintaining a separate one.

**Security Impact:** Moderate

#### NE: Network and Environment

##### NE-1: Network Management and Segmentation

###### NE-1.1: Network Centralization and Standardization

**Design Intent:** The program brings all network infrastructure (routers, switches, firewalls) under a single, centrally governed configuration standard so that firewall rules and routing policy are defined once, enforced from one control point, and continuously checked for drift rather than hand-maintained device by device. This includes standing up a central policy-enforcement platform, documenting the approved firewall and routing baseline, routing every network configuration change through documented review, and detecting and alerting on any drift from that baseline.

**NIST Control Mapping:**
- CM-2 (partial) — Firewall Standardization and Routing Management documents the approved firewall/routing baseline; Centralized Policy Enforcement applies and maintains it centrally for the network-infrastructure asset class.
- CM-3 (partial) — Network Resource Configuration Governance routes every change to network resource configuration through documented review and approval.
- CM-6(1) (partial) — Firewall/Routing Configuration Drift Detection and Alerting automatically scans live firewall/routing configuration against the baseline and alerts on divergence.

**Deployment Type:** Cloud — every activity here (central enforcement platform, approved baseline, change-governance process, and drift detection) has a cloud equivalent to its physical-network counterpart, applying across the conventional network estate.

**Affected Components:** Routing/Switching Fabric; Network Firewall.

**External Dependencies:** Manage pillar's Configuration Control Board (change coordination and standing oversight for network resource configuration changes).

**Security Impact:** High

###### NE-1.2: Network Infrastructure Device Hardening

**Design Intent:** The program hardens the routers, switches, and load balancers that carry its firewall and routing policy at the device-configuration level, deriving a per-device-class hardening baseline from the benchmark and STIG content the program has already adopted, applying it to the management plane and device protocol behavior, and recording an explicit disposition for IPv6/dual-stack operation so no address family runs unmanaged.

**NIST Control Mapping:**
- CM-6 (partial) — Network Device Hardening Baseline Definition establishes the per-device-class settings standard; Device Management Plane Hardening and IPv6 and Dual-Stack Disposition implement it for the network-device asset class.

**Deployment Type:** Cloud — applies wherever the program operates its own network devices, cloud virtual appliances included.

**Affected Components:** Routing/Switching Fabric; Load Balancer/Reverse Proxy/API Gateway.

**External Dependencies:** Device and Infrastructure's Configuration Frameworks outcome (source of the adopted hardening benchmark/STIG content); the program's central authentication service (Identity Platform) that administrative authentication on the management plane is bound to.

**Security Impact:** High

###### NE-1.3: Insecure Services and Protocols

**Design Intent:** The program locates and retires the cleartext and cryptographically obsolete protocols (Telnet, FTP, SMBv1, unencrypted LDAP, SNMPv1/v2c, deprecated SSL/TLS) still carrying traffic anywhere in its cloud estate, migrating each to its secure equivalent wherever the endpoints permit, and constraining any that cannot be migrated with compensating controls and a bounded, registered exception.

**NIST Control Mapping:**
- CM-7(1) (partial) — Insecure Protocol Discovery reviews the network for nonsecure, cleartext protocols still in use; Insecure Services and Protocols Disabling performs the disable-or-remove disposition once traffic has moved to the secure replacement.

**Deployment Type:** Cloud — obsolete protocols surface in every environment the program runs, so discovery, retirement, and compensating controls all apply in the cloud estate as elsewhere.

**Affected Components:** Network Infrastructure; Compute; Application/API.

**External Dependencies:** Network Visibility's Centralized Network Telemetry and Analytics Platform (NE-3.1), which Insecure Protocol Discovery draws on rather than standing up its own collection capability; Data domain's encryption/cryptographic management outcomes and Network Micro Segmentation's (NE-1.5) segment-and-peer enforcement, both inherited by Compensating Controls Implementation for protocols that cannot be retired.

**Security Impact:** High

###### NE-1.4: Network Macro Segmentation

**Design Intent:** The program divides its network into large, topology-level macro boundaries so broad classes of systems sit behind their own managed interface and a compromise in one cannot move laterally into another without crossing an enforced boundary: it designs the overall segmented topology, isolates high-risk workload classes (internet-facing services, administrative planes, sensitive data stores) into their own boundary, and documents the subnet and segment allocation that realizes that design.

**NIST Control Mapping:**
- SC-7 (partial) — Network Topology Design and Subnet Allocation and Segmentation Plan establish the program's overall macro boundary architecture and the subnet/segment allocation realizing it.
- SC-7(13) (partial) — Out-of-Band Management Network Isolation isolates management and support tooling onto a physically separate subnetwork reached only through a managed interface.
- SC-7(21) (partial) — High-Risk Workload Isolation separates mission-differentiated, high-risk workload classes into their own macro boundary.

**Deployment Type:** Cloud — every activity (topology design, subnet allocation, high-risk workload isolation, and management-network separation) has a cloud equivalent as well as a physical one; in a cloud deployment the management-network isolation equivalent is a dedicated management virtual network holding the administrative jump and tooling tier with no peering to workload spokes.

**Affected Components:** Segmentation Policy; Compute.

**External Dependencies:** Operate pillar's defensive-analysis and forensics infrastructure, which where hosted locally by the program lands on the same isolated management network this outcome builds.

**Security Impact:** High

###### NE-1.5: Network Micro Segmentation

**Design Intent:** The program enforces fine-grained, workload- and application-level communication boundaries inside its macro segments so each workload may communicate only with the specific peers its function requires: it maps each workload's legitimate communication needs, expresses them as default-deny allow/deny rules applied against workload security groups, and monitors the resulting flow logs to keep the ruleset tight.

**NIST Control Mapping:**
- AC-4 (partial) — Communication Requirements Mapping defines the approved workload-to-workload flows; Allow and Deny Rules enforce those authorizations at workload granularity.
- SC-7(5) (partial) — Allow and Deny Rules implement a default-deny posture between workloads, permitting traffic only by explicit exception.

**Deployment Type:** Cloud — flow mapping, rule enforcement, security grouping, flow-log monitoring, rule drift detection, and enforcement testing all apply wherever the program's workloads run in the cloud estate.

**Affected Components:** Compute; Segmentation Policy; Application/API.

**External Dependencies:** Network Visibility's Centralized Network Telemetry and Analytics Platform (NE-3.1), which Flow Logs Monitoring and Optimization consumes rather than standing up a new monitoring capability.

**Security Impact:** High

##### NE-2: Network Boundary Security

###### NE-2.1: Private Connectivity

**Design Intent:** The program keeps its traffic off the public internet for the provider-managed services it consumes and for the circuits joining its cloud environment to on-premises and partner environments: it deploys private endpoints, disables each service's public network path so the private endpoint is the only route in, monitors those endpoints to confirm the private-only posture continues to hold, and protects the routing control plane the connecting circuits run on.

**NIST Control Mapping:**
- SC-7(4) (partial) — Private Network Endpoint Deployment implements the managed interface that projects each external service into the program's address space, and Public Network Access Disablement removes the public alternative so the private endpoint is the only path; Dedicated Private Circuit Connectivity and Routing Protocol and Control Plane Protection extend the same claim to the dedicated circuit and the BGP/RPKI-based route origin authorization and filtering its control plane depends on.

**Deployment Type:** Cloud — the private-endpoint activities are a cloud construct, projecting a provider-managed service into the program's own address space wherever the program consumes one; the circuit and routing activities join the cloud environment to on-premises and partner environments.

**Affected Components:** Private Connectivity/Dedicated Circuit; Routing/Switching Fabric; Serverless/Platform Service; Storage/Database.

**External Dependencies:** Cloud/platform provider's native private-endpoint mechanism and BGP/RPKI route-origin authorization infrastructure; Network Visibility's Centralized Network Telemetry and Analytics Platform (NE-3.1) for private endpoint monitoring.

**Security Impact:** High

###### NE-2.2: Platform Service Network Integration

**Design Intent:** The program integrates its provider-managed PaaS and serverless services into its own virtual network topology so they participate in the same routing, segmentation, and inspection as program-owned workloads: it injects or delegates each managed service into a designated virtual network and subnet, then configures its communication so traffic follows the program's approved paths rather than a default provider route.

**NIST Control Mapping:**
- CA-9 (partial) — Service Virtual Network Deployments authorizes and documents the connection of each provider-managed service into a designated virtual network and subnet; Internal Connection Review and Termination terminates each connection when its defined conditions are met and reviews the continued need for it on a defined frequency.
- CM-7 (partial) — Service Communication Configuration restricts each network-integrated service to the functions, ports, protocols, and destinations it actually requires; Load Balancer and Edge Listener Configuration makes the same decision at the request-path edge.

**Deployment Type:** Cloud — virtual-network injection and delegation of provider-managed services is a cloud and PaaS construct.

**Affected Components:** Managed Service Network Integration; Serverless/Platform Service; Storage/Database; Load Balancer/Reverse Proxy/API Gateway.

**External Dependencies:** Cloud platform provider's native virtual-network injection/delegation mechanism for PaaS and serverless services.

**Security Impact:** High

###### NE-2.3: Service Native Firewall Configurations

**Design Intent:** The program governs the firewall each cloud service exposes on its own resource (storage, database, key vault, and messaging-service firewalls) so a service enforces a boundary at its own edge even for traffic that never traverses the central network path: it turns on the native firewall each in-scope service offers, authors the rules deciding which sources reach it, and pins any required public access to an explicit allow-list.

**NIST Control Mapping:**
- SC-7 (partial) — Service Native Firewall Capability Enablement turns on the boundary-protection mechanism each cloud service exposes at its own edge.
- SC-7(11) (partial) — Service Firewall Rules and Service Public Access Allow-List Configuration together permit incoming traffic only from authorized sources.

**Deployment Type:** Cloud — a firewall the service itself exposes on its own resource is a cloud and platform-managed construct.

**Affected Components:** Service-Native/Resource-Level Firewall; Database Service; Object/File Storage; Secrets Vault; Message Queue/Event Stream; Serverless/Platform Service.

**External Dependencies:** Cloud platform provider's native per-resource (service-level) firewall capability.

**Security Impact:** High

###### NE-2.4: Network Firewall

**Design Intent:** The program positions a dedicated, centrally-managed firewall on the shared cloud traffic path, at the hub of a hub-and-spoke topology, so traffic between a workload and anything outside it is forced through one inspecting boundary: it builds the hub-and-spoke topology and its peerings, steers spoke traffic through the hub with custom routes, deploys the cloud-native firewall there, and authors the policies, URL filtering, and TLS inspection that decide and inspect what crosses.

**NIST Control Mapping:**
- SC-7(3) (partial) — Hub and Spoke Cloud Network Topology, Cloud-Native Firewall Deployment, and Firewall Policies and Filtering Rules consolidate external and inter-spoke connections through a single managed access point (the hub) and control traffic there.
- SC-7(8) (partial) — HTTP/HTTPS Traffic URL Filtering routes outbound web traffic through the firewall's filtering proxy to permit or deny by URL and site category.
- SC-7(10) (partial) — TLS Inspection Advanced Filtering decrypts outbound TLS so the firewall can inspect otherwise-opaque encrypted content for policy violations and exfiltration.

**Deployment Type:** Cloud — the hub-and-spoke topology, its peerings and user-defined routes, and the cloud-native firewall standing at the hub are provider-network constructs built wherever the program runs workloads in a provider network.

**Affected Components:** Network Firewall; Routing/Switching Fabric.

**External Dependencies:** Cloud platform provider's native hub firewall service; the approved firewall/routing baseline maintained under Network Centralization and Standardization (NE-1.1) and verified by its drift-detection activity.

**Security Impact:** High

###### NE-2.5: DDoS Protection

**Design Intent:** The program defends its cloud boundary against volumetric and application-layer denial-of-service attacks: it enables network-layer protection sized to absorb volumetric floods, engages application-layer protection against request-flood attacks on HTTP and HTTPS endpoints, monitors for denial-of-service activity arriving at the boundary or arising inside the environment, and bounds what the program's own hosts and segments can emit so the environment cannot become the source of a flood.

**NIST Control Mapping:**
- SC-5 (partial) — Application Layer DDoS Protection protects HTTP and HTTPS endpoints against request-flood denial-of-service events.
- SC-5(1) (partial) — Outbound and Internal Flood Containment restricts the program's own hosts and segments from launching or participating in a flood.
- SC-5(2) (partial) — Network Layer DDoS Protection absorbs volumetric layer-3 and layer-4 floods by managing capacity, bandwidth, and redundancy.
- SC-5(3) (partial) — DDoS Protection Monitoring and Alerts detects denial-of-service indicators in both directions and watches for sufficient headroom, alerting operators.

**Deployment Type:** Cloud — the volumetric and application-layer mitigation services, the monitoring that watches them, and the egress and storm containment all apply wherever the program's public-facing and internal services run in a provider network.

**Affected Components:** DDoS Protection; Application/API.

**External Dependencies:** Cloud platform provider's native DDoS mitigation (scrubbing) service.

**Security Impact:** High

###### NE-2.6: Web Application Firewall

**Design Intent:** The program inspects the HTTP and HTTPS requests reaching its web-facing applications and rejects those carrying exploit payloads (SQL injection, cross-site scripting, and the rest of the OWASP Top 10): it deploys the WAF service in front of each internet- and enclave-facing application endpoint, configures managed and custom rule sets, sets policies to actively block, throttles automated abusive clients, holds each exposed API to its declared schema, and refuses traffic to any route the program's runtime interface inventory does not list.

**NIST Control Mapping:**
- SI-10 (partial) — the WAF checks the validity of HTTP/HTTPS request inputs (headers, query strings, cookies, body) reaching each protected application and rejects known-malicious or malformed patterns.
- SI-10(5) (partial) — API Protection Policy and Schema Validation holds requests to the operations, parameters, types, and value ranges the interface's specification declares, and rejects requests from outside the registered client population.
- SI-10(6) (partial) — WAF Policy Configurations and Custom Rules prevent untrusted-data injection (SQL injection, cross-site scripting, command injection) via the managed and custom rule sets.
- SC-5 (partial) — Bot Management and Request Rate Limiting bounds the automated, unauthenticated client that abuses an application by rate and repetition without exploiting it.
- CM-7(1) (partial) — API Gateway Runtime Policy Enforcement declines to route a request to any interface absent from the program's runtime interface inventory.

**Deployment Type:** Cloud — the four provider-service activities deploy, configure, mode, and attach a policy riding on a cloud front door, application gateway, or load balancer.

**Affected Components:** Web Application Firewall; Load Balancer/Reverse Proxy/API Gateway; First-Party/Custom Application Code; Self-Hosted Third-Party Application (COTS); API/Interface Contract.

**External Dependencies:** Cloud platform provider's front door/application gateway/load balancer edge service; Application domain's Runtime API Inventory and Governance outcome, which identifies undeclared routes and reaches the retire-or-govern determination that API Gateway Runtime Policy Enforcement carries out.

**Security Impact:** High

###### NE-2.7: Secure Remote Access

**Design Intent:** The program establishes mediated, monitored paths for legitimate human operators (administrators, remote workers, third-party support) to reach the internal cloud environment from outside it without exposing internal systems directly: a private access broker replaces public RDP/SSH, keys and certificates authenticating those sessions are managed, an isolated virtual desktop or clientless browser session keeps the user endpoint off the internal network, sessions are monitored and alerted on, and a target host's port is opened only for the window an approved request requires.

**NIST Control Mapping:**
- AC-17 (partial) — Virtual Desktop Isolation and Browser Based Access each establish, document, and authorize a distinct type of remote access before connections are allowed.
- AC-17(1) (partial) — Virtual Desktop Monitoring and Alerting employs automated mechanisms to monitor and control remote-access sessions.
- AC-17(2) (partial) — Remote Access Key Management manages the keys and certificates that establish encrypted remote-access sessions.
- AC-17(3) (partial) — Private Remote Access routes all remote access through a private broker instead of publicly exposed RDP or SSH.
- AC-17(9) (full) — Remote Session Disconnect Capability provides the ability to disconnect or disable remote access within a defined time period.
- SC-7(7) (full) — Split Tunneling Prevention prohibits split tunneling for remote devices unless securely provisioned under defined safeguards.
- CM-7 (partial) — JIT Network Port Access opens a specific host port only for a bounded, approved window and closes it automatically.

**Deployment Type:** Cloud — the private broker, its session keys and certificates, the virtual-desktop and browser access types, the session monitoring, the split-tunnel prohibition, and the disconnect capability all mediate externally-originated operator sessions into the program's provider-hosted environments.

**Affected Components:** Remote Access/VPN Gateway; Virtual Desktop Infrastructure (VDI); Virtual Machine/Server; Identity Platform.

**External Dependencies:** Key Management Plan (KMP), which governs the generation, rotation, and revocation of the keys and certificates Remote Access Key Management enrolls.

**Security Impact:** High

###### NE-2.12: Ports, Protocols, and Services Matrix (PPSM)

**Design Intent:** The program maintains the register of record for every port, protocol, and service permitted to cross its cloud boundary, holding each entry to its DoD Category Assurance List (CAL) category and a documented, approved justification: it registers each boundary-crossing port/protocol/service, publishes the approved baseline, automatically validates that deployed firewalls, gateways, and service-edge policies agree with that baseline, and recertifies the matrix on a recurring cycle.

**NIST Control Mapping:**
- CM-7(3) (partial) — PPSM Registration and CAL Alignment, PPS Baseline Documentation and Approval, and PPSM Periodic Review and Recertification together carry the registration, approval, and recurring-oversight dimensions of the DoD PPSM registration requirement.
- SI-4(22) (partial) — Boundary Enforcement Validation Against PPSM detects and alerts on services reachable at a boundary that the registration and approval process never authorized.

**Deployment Type:** Cloud — every boundary the program operates in the cloud has ports, protocols, and services crossing it, so registration, baseline approval, enforcement validation, and recertification all apply.

**Affected Components:** Network Infrastructure; Application/API; Compute.

**External Dependencies:** DoD Category Assurance List (CAL), maintained by the national DoD PPSM authority, as the assurance-category standard each registered entry is aligned to; the approved network baseline maintained by Network Centralization and Standardization (NE-1.1).

**Security Impact:** High

##### NE-3: Network Visibility

###### NE-3.1: Network Telemetry and Security Posture Visualization

**Design Intent:** The program stands up the central collection backbone its network sensors report into and the single view from which the resulting picture is read: flow logs, device logs, and traffic metadata are gathered and analyzed centrally rather than sitting in per-device consoles, and segmentation coverage, firewall rule health, and DDoS and WAF alert status are presented together on a posture dashboard.

**NIST Control Mapping:**
- SI-4 (partial) — Centralized Network Telemetry and Analytics Platform stands up the network-monitoring capability itself (flow logs, device logs, and traffic metadata collected and analyzed centrally).

**Deployment Type:** Cloud — the central collection and analytics platform and the posture view built over it have a cloud equivalent to their physical-network counterpart.

**Affected Components:** Network Telemetry/Monitoring Platform.

**External Dependencies:** None identified in source text beyond the domain's own enforcement outcomes that feed its dashboard (Firewall/Routing Configuration Drift Detection and Alerting, Network Macro Segmentation, Network Micro Segmentation, DDoS Protection, and Web Application Firewall alert output).

**Security Impact:** High

###### NE-3.2: IDPS

**Design Intent:** The program holds cloud network traffic against intrusion signatures rather than judging it only by address, port, URL, and category: it activates the licensed advanced threat protection tier on the firewalls already deployed at the hub, selects the signature rule sets the program's exposure warrants, decides for each rule set whether a match is alerted or dropped, and tunes signatures against observed traffic.

**NIST Control Mapping:**
- SI-4(1) (partial) — Cloud-Native Firewall Advanced Threat Protection Deployment activates the detection engine on each hub firewall and connects its findings into the central telemetry platform; IDPS Signature Rules Selection configures the detection content and Signature Fine-Tuning keeps it accurate.
- SI-4(7) (partial) — IDPS Mode Configuration places a rule set in deny mode so the engine drops the matching session and reports it without waiting for an analyst.

**Deployment Type:** Cloud — the licensed advanced threat protection tier rides the provider's hub firewall wherever the program runs cloud infrastructure, with rule selection, mode, and tuning applying to whichever engine is deployed.

**Affected Components:** Intrusion Detection/Prevention System (IDPS); Network Firewall.

**External Dependencies:** Network Visibility's Centralized Network Telemetry and Analytics Platform (NE-3.1), into which detection findings are connected for a single correlated view; cloud provider's licensed advanced threat protection tier riding the hub firewall established under Network Firewall (NE-2.4).

**Security Impact:** High

###### NE-3.3: Trusted DNS Service

**Design Intent:** The program puts its general-purpose name resolution on a managed resolver whose policy it owns rather than leaving each host to consult whatever recursive server its network happens to offer: it chooses and stands up the service, authors rules deciding which domains it will answer for, hosts and signs the domains it is authoritative for, and sets a deployment standard covering signature validation and encrypted resolver transport.

**NIST Control Mapping:**
- SC-20 (partial) — Managed DNS Hosted Domains returns authoritative, signed data for the program's own domains and publishes delegation-signer records enabling chain-of-trust verification.
- SC-21 (partial) — Secure DNS Deployment Guidelines has the resolver request and verify origin authentication and integrity on the responses it accepts.
- SC-22 (partial) — Managed DNS Service Selection provisions the resolution service redundantly and separates the externally-reachable authoritative role from the internal recursive role.

**Deployment Type:** Cloud — the managed resolver, its rule set, the program's authoritative zones, and the secure-deployment standard apply wherever general-purpose resolution can reach the public hierarchy and an internet-reachable managed service.

**Affected Components:** DNS Infrastructure; Compute; Application/API.

**External Dependencies:** Managed DNS service provider (cloud-native or commercial DNS resolver/hosting service).

**Security Impact:** High

###### NE-3.4: Private DNS Service

**Design Intent:** The program answers the names that exist only inside its own cloud networks so an internal hostname or a private-endpoint-fronted service resolves to a private address and never a public one: it stands up private zones linked to the networks permitted to resolve them, and integrates private-endpoint zones so a service reached through Private Connectivity resolves to its private endpoint rather than the provider's public address.

**NIST Control Mapping:**
- SC-20(2) (partial) — Managed Private DNS for Private Resolution holds internal-only records in zones bound to the networks permitted to resolve them; Managed Private DNS for Private Endpoints resolves a private-endpoint-fronted service to its private address.
- SC-22 (partial) — Custom DNS for Restricted Resolution architects redundant local resolution for an enclave with no upstream resolver.

**Deployment Type:** Cloud — the managed private zones and the private-endpoint zones are cloud constructs, existing only where a cloud platform supplies them.

**Affected Components:** DNS Infrastructure; Compute; Storage/Database; Application/API.

**External Dependencies:** Cloud platform provider's private DNS zone service.

**Security Impact:** High

###### NE-3.5: DNS Advanced Protection

**Design Intent:** The program treats resolution as a security decision rather than a lookup: it subscribes its resolvers to a managed threat-protection feed that blocks known-malicious, newly-registered, and algorithmically-generated domains, analyzes query telemetry for the tunneling, beaconing, and exfiltration patterns that abuse DNS as a covert channel, and reconciles its own DNS records against the resources they point at so a stale entry cannot be reclaimed by someone else.

**NIST Control Mapping:**
- SI-4 (partial) — Managed DNS Threat Protection deploys the detection-and-blocking mechanism at the resolver; Dangling DNS Records Detection watches the program's own zones for records pointing at released resources.
- SI-4(18) (partial) — Malicious DNS Activity Monitoring analyzes traffic at the resolver for the tunneling, beaconing, and covert exfiltration patterns hidden in query names.

**Deployment Type:** Cloud — threat-intelligence-driven refusal, query-stream analysis, and zone reconciliation all apply wherever the program's resolvers carry an upstream path and answer for records pointing at live resources.

**Affected Components:** DNS Infrastructure; Compute; Application/API.

**External Dependencies:** Third-party DNS threat-intelligence feed vendor supplying the managed threat-protection indicator feed.

**Security Impact:** High

###### NE-3.6: Native Email Messaging Service

**Design Intent:** Where the program operates its own mail transfer agent and mailbox store in-boundary rather than inheriting enterprise email, it deploys and hardens that mail platform, enforces transport encryption and internal sender authentication (DKIM/SPF/DMARC), and filters the spam, phishing, and attachment-borne threats that fall to the program itself to catch once it operates the mail service.

**NIST Control Mapping:**
- SI-8 (partial) — Internal Sender Authentication (DKIM/SPF/DMARC) and Anti-Spam and Anti-Phishing Filtering together provide the sender-trust and content/reputation halves of the program's spam-protection function.
- SI-3 (partial) — Attachment and Content Malware Scanning inspects attachment content at the mail transfer point before a message is delivered to a host.

**Deployment Type:** Cloud — all five activities apply wherever the program stands up its own mail platform, cloud-hosted included.

**Affected Components:** Self-Hosted Third-Party Application (COTS); Virtual Desktop Infrastructure (VDI).

**External Dependencies:** Identity domain's Single Sign-On (SSO) outcome, which the mail platform's SMTP authentication inherits rather than reopens.

**Security Impact:** Moderate rather than the High its sibling DNS outcomes carry, because host-based Malicious Code Protection still catches attachment-borne malware on execution, the Data domain's DLP still watches the egress path, and Identity's authentication controls still bound the blast radius of a phished credential.

###### NE-3.7: External Attack Surface Management

**Design Intent:** The program looks at itself from the outside: it discovers internet-facing assets and exposed services attributable to it, finds shadow IT and unsanctioned cloud resources standing outside its provisioning process, watches external sources for leaked program credentials and secrets, and drives every finding to an owner and a corrective action.

**NIST Control Mapping:**
- RA-5(4) (full) — Internet-Facing Asset and Exposure Discovery and Shadow IT and Unsanctioned Cloud Resource Discovery determine what information about the system is discoverable from outside it; Exposure Finding Remediation Tracking drives the corrective actions.
- AU-13 (partial) — Leaked Credential and Exposed Secret Monitoring monitors external open-source and public information sites for disclosure of program information.
- AU-13(1) (partial) — the same activity's automated mechanisms determine whether the program's information has been disclosed on those external sites.

**Deployment Type:** Cloud — an outside-in view reaches whatever the program exposes from a provider's platform.

**Affected Components:** Compute; Storage/Database; Application/API; Network Infrastructure; Identity Platform.

**External Dependencies:** External open-source intelligence, breach/paste, and public-code-repository sources monitored for leaked program credentials and exposed secrets.

**Security Impact:** High, because an asset the program does not know is internet-facing receives none of its other controls by definition: it is outside the patching schedule, the baseline, the monitoring, and the boundary.

#### AP: Application

##### AP-1: Planning, Requirements, and Design

###### AP-1.1: Capability Gap Identification and Planning

**Design Intent:** The program inventories its current application security tooling, processes, and skills against the Application domain's tailored leaf outcomes and the AO-tailored control set, records the resulting gaps in a ranked, owned register, sequences them into a funded roadmap, and secures a discrete budget line for closing them. This is planning input for the program rather than a compliance assessment, which remains the Manage pillar's function.

**NIST Control Mapping:**
- **SA-2 (partial):** resource and budget determination, tracked jointly with Security Requirements Definition's high-level requirements determination.
- **SA-3 (partial):** planning and resourcing stage of the secure development lifecycle, with later stages carried by this domain's later capabilities.

**Deployment Type:** Cloud — the planning work applies wherever the program develops software, ahead of and independent of where the resulting application is hosted.

**Affected Components:** Application/API — the application and interface estate whose security tooling, processes, and skills are assessed, recorded as gaps, sequenced, and funded.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AP-1.2: Application Intake and Onboarding

**Design Intent:** The program stands up a single intake path through which a team proposes a new application, a major addition to an existing one, or the deployment of a self-hosted third-party/COTS product, capturing purpose, accountable owner, build-vs-acquire posture, and the team's self-reported data/exposure/regulatory scope, and reviews each request into an approved, provisionally registered project before design or deployment work begins.

**NIST Control Mapping:**
- **SA-3 (partial):** project-initiation stage of the secure development lifecycle, carried jointly across role assignment at submission and risk-management engagement at review, tracked with the planning-stage claim above.

**Deployment Type:** Cloud — intake is administrative work performed ahead of any hosting decision.

**Affected Components:** Application/API (First-Party/Custom Application Code; Self-Hosted Third-Party Application (COTS)) — program-built applications and vendor products entering through the same front door.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AP-1.3: Security Requirements Definition

**Design Intent:** The program converts its AO-tailored control set into concrete, testable application-level requirements: it traces each applicable control to numbered requirements, specifies non-functional security behavior (authentication, authorization, session management, input validation, output encoding, logging, cryptography), validates the resulting set against the threat model, and baselines it under formal sign-off before design proceeds.

**NIST Control Mapping:**
- **SA-2 (partial):** determination of high-level application security requirements, tracked jointly with Capability Gap Identification and Planning.
- **SA-4 (partial):** security functional, strength-of-mechanism, and assurance requirements produced here.
- **SA-8 (partial):** security engineering principles applied in deriving requirements from controls.
- **SA-17 (partial):** allocation of controls to application components performed by the traceability mapping.

**Deployment Type:** Cloud — requirements definition is design-time work that precedes any hosting decision.

**Affected Components:** Application/API (First-Party/Custom Application Code); Identity Platform (Human Authentication); Storage/Database (Database Service, Object/File Storage).

**External Dependencies:** The program's identity platform for authentication/authorization/session-management requirements, and the program's approved cryptographic algorithms and key management arrangements for cryptographic requirements, rather than application-specific implementations of either.

**Security Impact:** High

###### AP-1.4: Application Threat Modeling

**Design Intent:** The program stands up a standardized threat modeling practice: it selects and documents a methodology, deploys supporting tooling with a versioned model repository, triages each new project's required rigor from data classification and exposure, requires a completed model as a condition of design review, converts every accepted finding into a tracked backlog item, grows the practice through embedded champions, and extends the same reasoning to the trust boundaries a self-hosted third-party/COTS integration creates.

**NIST Control Mapping:**
- **SA-11(2) (partial):** threat modeling dimension for conventional application software and for COTS integration boundaries.
- **SA-15 (partial):** documented methodology and the completeness standard a model must meet.
- **SA-15(2) (partial):** modeling tooling and the tracked path from finding to backlog item.
- **SA-15(8) (partial):** requirement that teams draw on the program's prior models rather than starting from a blank page.

**Deployment Type:** Cloud — trust boundary and data flow reasoning is design-time work performed wherever the program builds or fields software.

**Affected Components:** Application/API (First-Party/Custom Application Code; Self-Hosted Third-Party Application (COTS), reached only through the COTS/Third-Party Integration Boundary Threat Modeling activity).

**External Dependencies:** None identified in source text.

**Security Impact:** High

##### AP-2: Development and Continuous Integration

###### AP-2.1: IDE Security Tools

**Design Intent:** The program puts static analysis in front of developers at the moment code is written: it selects and rolls out IDE security plugins covering supported languages and frameworks, deploys an AI-assisted assistant that flags vulnerable patterns inline with a candidate remediation, and defines how a developer dispositions a finding without leaving the editor. What this layer catches reduces what reaches the pipeline; it is not a substitute for the authoritative SAST scan.

**NIST Control Mapping:**
- **SA-11(1) (partial):** shortens the developer's feedback loop; split with SAST, which holds the pipeline-integrated, reproducible/retained-results half.

**Deployment Type:** Cloud — plugin selection, distribution, and the triage workflow are local to the developer's environment and need no external service; the AI-powered assistant activity is narrower where backed by a vendor-hosted model.

**Affected Components:** Application/API (First-Party/Custom Application Code) — the program's own source is what editor-resident analysis reads. (Narrowed from source: the developer-workstation distribution surface, cited in source as Managed Device (Laptop/Desktop), is excluded from this program's scope.)

**External Dependencies:** A vendor-hosted AI code-security assistant model, where the AI-Powered Code Security Assistant Deployment activity is used.

**Security Impact:** Moderate

###### AP-2.2: Secure Coding Standards and Build Hardening

**Design Intent:** The program publishes a secure coding standard (approved languages/frameworks, banned functions and interfaces, required patterns for recurring flaw classes), maintains a vetted component and paved-road template catalog so a secure configuration is the default rather than a remembered step, and requires compiler/linker exploit-mitigation settings on every native-code build, failing the build when a produced binary does not carry them.

**NIST Control Mapping:**
- **SA-15 (partial):** documented development-process standards and the tool options/configurations the build is required to use.
- **SI-16 (partial):** production-side memory protection, paired with the Device and Infrastructure domain's host-level exploit-protection enforcement.

**Deployment Type:** Cloud — the standard, template catalog, and build settings are internal artifacts that need no external service.

**Affected Components:** Application/API (First-Party/Custom Application Code; Third-Party Dependency (Embedded Library/Package)).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.3: SAST

**Design Intent:** The program runs authoritative static analysis inside the CI pipeline against every commit and merge request, tunes the ruleset to its languages and frameworks until findings are credible, and sets severity thresholds at which a build fails rather than warns, producing the reproducible, retained results the program's developer-testing obligations rest on.

**NIST Control Mapping:**
- **SA-11(1) (partial):** pipeline-integrated, reproducible/retained-results half of the split with IDE Security Tools.
- **SA-15(7) (partial):** automated vulnerability analysis performed against each build and delivered to the program; tuning precedes gating so the threshold is enforced against a credible ruleset.

**Deployment Type:** Cloud — the scanner is wired into whatever CI system the program operates, and the gate it enforces is a property of that pipeline.

**Affected Components:** Application/API (First-Party/Custom Application Code).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.4: Secret Scanning

**Design Intent:** The program keeps credentials out of source at four points — a pre-commit hook, server-side push protection, a pipeline scan, and a full historical repository sweep — and treats any detected secret as compromised from the moment it was written, driving every exposure to rotation and revocation rather than relying on history rewriting.

**NIST Control Mapping:**
- **IA-5(7) (partial):** prevention-at-source of an unencrypted static authenticator entering the codebase, tracked jointly with the Identity domain's detection, protection, and elimination activities.

**Deployment Type:** Cloud — the four enforcement points (workstation hook, pre-receive check, pipeline scan, history sweep) are local to the program's own repositories and build system.

**Affected Components:** Application/API (First-Party/Custom Application Code; CI/CD Pipeline). (Narrowed from source: the developer-workstation surface cited for Pre-Commit Hook Enforcement, as Managed Device (Laptop/Desktop), is excluded from this program's scope; the enforceable server-side and pipeline controls remain in scope.)

**External Dependencies:** The Identity domain's secrets vault and credential rotation machinery, through which every confirmed exposure is remediated.

**Security Impact:** High

###### AP-2.5: Container Scanning

**Design Intent:** The program integrates an image scanner into the build so every layer of every image is analyzed against current vulnerability data, and sets severity thresholds at which the build fails or the push to the trusted registry is refused — the pre-deploy half of the program's container vulnerability management.

**NIST Control Mapping:**
- **RA-5 (partial):** pre-deployment container image scanning surface, independent of live-host scanning and prioritization slices held elsewhere.

**Deployment Type:** Cloud — the scan is a build step and the gate a registry admission condition, both of which the program operates wherever it builds and stores images.

**Affected Components:** Compute (Container); Application/API (Third-Party Dependency (Embedded Library/Package); CI/CD Pipeline; Artifact/Model Registry).

**External Dependencies:** A current third-party vulnerability advisory data feed the scan is run against.

**Security Impact:** High

###### AP-2.6: Malware Scanning

**Design Intent:** The program suppresses dependency install-script execution on the build runner, holds newly published package versions behind a proxy-side cooldown, and integrates anti-malware scanning of build artifacts and fetched dependencies behind those controls, quarantining any flagged item, refusing its push to the trusted registry, and notifying the security organization as a supply-chain event rather than a build failure.

**NIST Control Mapping:**
- **SI-3 (partial):** build-time slice of malicious code protection, joining the runtime slices held elsewhere.
- **SI-3(10) (partial):** malicious-code analysis and incident-response dimension, carried by the quarantine and alerting workflow.

**Deployment Type:** Cloud — the scan sits in the program's own build path, and quarantine and registry refusal are actions of the pipeline and registry the program operates.

**Affected Components:** Application/API (Third-Party Dependency (Embedded Library/Package); CI/CD Pipeline; Artifact/Model Registry); Storage/Database (Object/File Storage — the isolated quarantine location).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.7: Trusted Internal Package Repository

**Design Intent:** The program stands up an internal package proxy that every build resolves through, scopes each ecosystem's proxy to an explicit, documented list of permitted upstream indexes, reserves the program's own package namespaces against public-index fallback, and holds newly published upstream versions in a cooldown quarantine before any build may consume them.

**NIST Control Mapping:**
- **SR-3 (partial):** controlled ingress path for language-ecosystem components, tracked with Dependency Review's acceptance policy and Vendor SBOM Intake's supplier-manifest process.
- **SR-4(3) (partial):** validation that a fetched package matches the publisher's declared digest or signature before it is cached and served.

**Deployment Type:** Cloud — the proxy is the resolution path every build is configured through.

**Affected Components:** Application/API (Third-Party Dependency (Embedded Library/Package); Artifact/Model Registry; CI/CD Pipeline).

**External Dependencies:** The permitted upstream public package indexes each ecosystem's proxy is scoped to fetch from.

**Security Impact:** High

###### AP-2.8: Dependency Review

**Design Intent:** The program runs automated review against every pull request that changes a dependency manifest, surfacing known-vulnerable versions and enforcing two acceptance policies — a license policy settled with program counsel and an origin/provenance admissibility threshold set by the PMO ISSE — deciding whether a component is allowed in at all, distinct from the composition record SBOM Generation and Enrichment produces once it is.

**NIST Control Mapping:**
- **RA-5 (partial):** identification of known-vulnerable dependency versions at review time.
- **SR-3 (partial):** acceptance policy and process, carried jointly by the license-policy and provenance-criteria activities.
- **SR-5(2) (partial):** assessing a component before it is selected, accepted, or updated.

**Deployment Type:** Cloud — the review is a check attached to the pull request workflow, and the two acceptance policies are program documents.

**Affected Components:** Application/API (Third-Party Dependency (Embedded Library/Package)).

**External Dependencies:** Program counsel, who settles the license acceptance policy; a current open-source component health/provenance signal (e.g., an OpenSSF Scorecard-equivalent) the admissibility thresholds are computed from.

**Security Impact:** High

###### AP-2.9: External Runtime Service and Client-Side Code Governance

**Design Intent:** The program records every external service a fielded application depends on at request time (commercial APIs, identity providers, payment, geolocation, and analytics endpoints) with what is sent and where it may be processed and stored, and governs externally hosted client-side code by pinning each included script to a verified digest and refusing execution when the served bytes change.

**NIST Control Mapping:**
- **SA-9 (partial):** oversight of external system services the application consumes at runtime.
- **SA-9(5) (partial):** restricting where each provider may process and store what the application transmits.
- **SI-7 (partial):** integrity verification of externally hosted client-side code and the refusal that follows a mismatch.

**Deployment Type:** Cloud — the outcome governs commercial APIs an application calls in its request path and externally hosted code its pages reference, both presupposing a route out to a provider or content delivery network that this environment has.

**Affected Components:** Application/API (Third-Party Runtime Service Dependency; Client-Side/Browser-Executed Code).

**External Dependencies:** Commercial third-party APIs, identity providers, payment/geolocation/analytics vendors, and the content delivery networks serving externally hosted scripts.

**Security Impact:** High

###### AP-2.10: Adversarial Code Review

**Design Intent:** The program defines a manual adversarial code review process and who performs it, sets objective criteria for which changes qualify as high-risk enough to require it (authentication/authorization logic, cryptographic use, deserialization of untrusted input, trust-boundary changes, sensitive-data handling), optionally generates AI-assisted preparatory analysis for the human reviewer, and tracks every finding through to a verified fix by re-review.

**NIST Control Mapping:**
- **SA-11(4) (full):** documented manual code review process, the specified techniques reviewers apply, and the defined body of code subject to review.

**Deployment Type:** Cloud — the process definition, qualifying criteria, and findings tracking are program-internal work with no external dependency; the AI-assisted analysis activity is narrower where it requires an accredited deployment or is constrained by the program's data-handling rules.

**Affected Components:** Application/API (First-Party/Custom Application Code).

**External Dependencies:** An AI/LLM service for the AI-Assisted Adversarial Analysis Generation activity, subject to the program's data-handling rules.

**Security Impact:** High

###### AP-2.11: SBOM Generation and Enrichment

**Design Intent:** The program emits a machine-readable bill of materials as an output of every build, capturing the resolved component set the build actually used, correlates it against vulnerability and license data, produces machine-readable exploitability (VEX) statements, and stores and distributes the record so downstream consumers and assessors can retrieve the SBOM for any given artifact — the produced side of the bill-of-materials pairing.

**NIST Control Mapping:**
- **SR-4 (partial):** documenting and maintaining the provenance of the software the program builds, tracked with Base Image Lineage Report and Build Provenance and Attestation.
- **SR-4(1) (partial):** unique identification of each component the bill of materials names.

**Deployment Type:** Cloud — generation is an output of the program's own build, and storage is a repository the program operates.

**Affected Components:** Application/API (CI/CD Pipeline); Storage/Database (Database Service).

**External Dependencies:** Current vulnerability and license data sources used for enrichment and correlation.

**Security Impact:** High

###### AP-2.12: Vendor SBOM Intake

**Design Intent:** The program establishes the process by which a supplier bill of materials is requested, received, validated for format and completeness, and recorded against the product it describes, then correlates its declared components against vulnerability data and intakes supplier exploitability (VEX) statements — the consumed side of the bill-of-materials pairing, for software the program integrates but does not build.

**NIST Control Mapping:**
- **SR-3 (partial):** the intake process by which composition data is obtained from and validated against a supplier.
- **SR-4(4) (partial):** pedigree analysis validating an acquired product's internal composition against its supplier's declaration.

**Deployment Type:** Cloud — intake is a document-handling process the program runs against its suppliers and stores internally.

**Affected Components:** Application/API (Self-Hosted Third-Party Application (COTS)); Storage/Database (Database Service).

**External Dependencies:** Third-party suppliers, who deliver the vendor SBOM and any accompanying VEX statements; contractual authority to require these is established through the Manage pillar's supplier governance.

**Security Impact:** Moderate — the record informs risk decisions about acquired software without itself preventing anything, and acquired components still pass the same scanning gates as anything else the program deploys.

###### AP-2.13: Image Signing

**Design Intent:** The program signs every container image automatically as a build step using keys drawn from its key management infrastructure, and refuses to admit an unsigned or invalidly signed image at deployment, so signing and enforcement close the loop together rather than leaving signing as a record nobody checks.

**NIST Control Mapping:**
- **CM-14 (partial):** container image signing and verification, tracked jointly with Signed/Verified Pipeline Definitions' pipeline-definition slice.
- **SI-7(15) (partial):** cryptographic authentication of a software component before installation, scoped to the container form factor.

**Deployment Type:** Cloud — the signing infrastructure, in-build signing step, and deploy-time verification gate apply wherever the program builds and runs container images.

**Affected Components:** Compute (Container); Application/API (CI/CD Pipeline; Artifact/Model Registry).

**External Dependencies:** The program's key management infrastructure/KMP for signing key protection; optionally a public transparency-log/OIDC issuer service (Sigstore-style keyless signing) or an equivalent the program stands up itself.

**Security Impact:** High

###### AP-2.14: Base Image Lineage Report

**Design Intent:** The program captures each produced image's base image identity and digest at build time and reports the resulting lineage across the portfolio, alerting consuming teams when a base image has been superseded, has reached end-of-life, or has exceeded the program's defined age threshold.

**NIST Control Mapping:**
- **SR-4 (partial):** provenance of inherited container layers, tracked with SBOM Generation and Enrichment and Build Provenance and Attestation.
- **SR-4(2) (partial):** recording each base image's unique digest and tracking it through successive derived images.

**Deployment Type:** Cloud — base image capture and lineage reporting apply wherever the program builds containers.

**Affected Components:** Compute (Container); Application/API (Third-Party Dependency (Embedded Library/Package); CI/CD Pipeline; Artifact/Model Registry); Storage/Database (Database Service).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — the lineage record informs and accelerates remediation without blocking anything itself; the blocking function is held by Container Scanning.

###### AP-2.15: IaC Scanning

**Design Intent:** The program integrates an infrastructure-as-code scanner into CI so every template change is evaluated against a policy rule set before merge, tuning the rules to the program's own approved configuration baselines rather than a generic default, and checking declared intent while the infrastructure is still a text file, before a misconfiguration becomes a provisioned resource.

**NIST Control Mapping:**
- **CM-6(1) (partial):** automated verification of configuration settings performed before those settings are applied, a pre-deployment slice distinct from post-provisioning baseline verification.

**Deployment Type:** Cloud — template scanning and rule tuning act on infrastructure code before anything is provisioned.

**Affected Components:** Application/API (Infrastructure-as-Code (IaC)); Compute; Storage/Database; Network Infrastructure — the resource classes those templates provision.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.16: Container Hardening Verification

**Design Intent:** The program adopts a recognized container and orchestration hardening benchmark reconciled with its platform baselines, integrates benchmark checks into the pipeline so privileged execution, root users, writable filesystems, and missing resource limits are evaluated on every build, and maintains a formal, expiring waiver record for any accepted deviation.

**NIST Control Mapping:**
- **CM-6 (partial):** identification, documentation, and approval of configuration deviations, supplied by the waiver record.
- **CM-6(1) (partial):** automated verification of configuration settings the benchmark check performs.

**Deployment Type:** Cloud — the benchmark check runs in the pipeline and the waiver record is a program document.

**Affected Components:** Compute (Container); Application/API (CI/CD Pipeline).

**External Dependencies:** An adopted industry container/orchestration hardening benchmark (e.g., CIS) the program's checks are reconciled against.

**Security Impact:** High

###### AP-2.17: Network Policy Verification

**Design Intent:** The program validates that every workload's declared network policy denies unmatched traffic by default and permits only the flows the approved communication baseline authorizes, failing the pipeline when no policy is present at all, and surfaces drift between a proposed policy and that baseline as a reviewable diff before deployment.

**NIST Control Mapping:**
- **AC-4 (partial):** pre-deployment verification that the policy about to be enforced matches the authorized flows.
- **SC-7(5) (partial):** pre-deployment verification that the policy about to be enforced carries a deny-by-default posture.

**Deployment Type:** Cloud — the policy validation and pre-deploy diff act on declared policy in the pipeline.

**Affected Components:** Network Infrastructure (Segmentation Policy); Compute (Container); Application/API (Infrastructure-as-Code (IaC)).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.18: Pre-Merge Sensitive Repo File Change Detection

**Design Intent:** The program defines a short, deliberate list of sensitive repository paths (pipeline definitions, infrastructure code, admission policy, dependency manifests, security configuration), detects any pull request touching them, and routes those changes for mandatory security review before the merge completes, on the reasoning that a change quietly weakening a gate is worth more to an adversary than a vulnerability the gate protects against.

**NIST Control Mapping:**
- **CM-3(1) (partial):** automated documentation, notification, and hold-until-reviewed mechanism for a proposed change to a security-relevant configuration item, scoped to the repository surface.
- **CM-3(4) (partial):** placing a security representative in the change decision through mandatory review before merge.

**Deployment Type:** Cloud — path detection and review routing are properties of the program's source hosting and review workflow.

**Affected Components:** Application/API (CI/CD Pipeline; Infrastructure-as-Code (IaC); Third-Party Dependency (Embedded Library/Package)).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.19: Policy-as-Code Evaluation

**Design Intent:** The program deploys a single admission and policy engine into both the pipeline and the cluster admission path, authors its deployment and admission rules as version-controlled policy code reviewed like application code, and defines how a violation blocks and how a time-limited exception is granted — the shared enforcement layer several sibling outcomes (signature verification, network policy validation, hardening checks) express their specific rules through.

**NIST Control Mapping:**
- **CM-3(1) (partial):** automated prohibition of a change that has not satisfied policy, together with the recorded exception path, scoped to the deployment and admission decision.
- **SA-15 (partial):** documented, version-controlled tool configuration and integrity of changes to it.

**Deployment Type:** Cloud — the engine, its version-controlled rules, and its exception path are program-side machinery that stands up wherever the program builds and deploys.

**Affected Components:** Compute (Container Orchestration Control Plane); Application/API (CI/CD Pipeline); Network Infrastructure (Segmentation Policy).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.20: Threat Model Staleness Check

**Design Intent:** The program compares architecture-affecting changes (trust boundaries, authentication paths, external interfaces, data flows) against the threat model of record, and alerts the owning team and triggers a re-review under Application Threat Modeling when the divergence crosses a defined threshold or the model has simply aged past it, keeping the modeling obligation continuous rather than satisfied once at design review.

**NIST Control Mapping:**
- **SA-11(2) (partial):** keeping the threat model current as the system evolves, a narrower slice of the modeling dimension tracked with Application Threat Modeling.

**Deployment Type:** Cloud — the diff runs against the program's own model repository and its own source.

**Affected Components:** Application/API (First-Party/Custom Application Code).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — the outcome sustains a control rather than enforcing one; the mandatory design-gate obligation is held by Application Threat Modeling.

###### AP-2.21: Ephemeral/Isolated Build Environments

**Design Intent:** The program provisions a fresh, containerized build runner from a known image for every job, enforces isolation between concurrently running builds, and destroys the environment and its filesystem when the job completes, so a compromised build never becomes a standing foothold across every project that shares the build fleet.

**NIST Control Mapping:**
- **CM-2(6) (partial):** development/test environment baseline configuration, defined, versioned, and maintained separately from operational baselines.
- **SA-3(1) (partial):** isolation and disposability dimension of protecting the build environment as a preproduction environment.
- **SC-39 (partial):** maintaining a separate execution domain for each build job.

**Deployment Type:** Cloud — on-demand runner provisioning, job isolation, and teardown are properties of how the program operates its build fleet.

**Affected Components:** Compute (Container); Application/API (CI/CD Pipeline).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.22: Least-Privilege CI/Build Infrastructure Access

**Design Intent:** The program scopes every CI service account to the specific repositories, registries, and deployment targets its pipelines actually require, replacing shared organization-wide build identities with per-pipeline or per-project identities, and reviews both those grants and human administrative access to build infrastructure on a defined cadence as a campaign inside the program's broader access-review machinery.

**NIST Control Mapping:**
- **AC-6 (partial):** least-privilege scoping of the non-person identities the build system authenticates as.
- **CM-5 (partial):** logical access restrictions on who and what may change the system through the build path.
- **CM-5(5) (partial):** limiting privileges to change components on the operational path to production and re-evaluating those privileges on a defined cycle.
- **SA-3(1) (partial):** access dimension of protecting the build environment as a preproduction environment.

**Deployment Type:** Cloud — the build system authenticates as a service identity and carries standing administrative access wherever it runs.

**Affected Components:** Identity Platform (Application and Service Account Identity); Application/API (CI/CD Pipeline; Artifact/Model Registry); Compute.

**External Dependencies:** The Identity domain's Access Reviews machinery, within which the administrative-access review is run as a campaign.

**Security Impact:** High

###### AP-2.23: Signed/Verified Pipeline Definitions

**Design Intent:** The program signs each pipeline-as-code definition when it is approved and verifies that signature before the CI system executes it, and detects any modification to a pipeline definition that did not arrive through the reviewed, signed path — protecting the file that is the shortest route to disabling every gate in this capability at once.

**NIST Control Mapping:**
- **CM-14 (partial):** pipeline-definition signing and verification, tracked jointly with Image Signing's container-image slice.
- **SA-10 (partial):** developer configuration management integrity for a build-system configuration item the build reads on every run.

**Deployment Type:** Cloud — signing, verification, and out-of-band modification detection act on a definition file the CI system reads.

**Affected Components:** Application/API (CI/CD Pipeline).

**External Dependencies:** The program's key management infrastructure for the signing identity, shared with Image Signing.

**Security Impact:** High

###### AP-2.24: Build Provenance and Attestation (SLSA)

**Design Intent:** The program attaches a signed provenance attestation to each artifact recording the source revision, builder identity, pipeline definition, and inputs, generated as an output of the build itself, and verifies that attestation at the deployment gate, refusing an artifact whose provenance is missing, unverifiable, or inconsistent with the expected builder. The program targets SLSA v1.0's Build track and records its chosen level (L1–L3) with its other gate criteria.

**NIST Control Mapping:**
- **SR-4 (partial):** documenting and maintaining the provenance of how the artifact was produced, tracked with SBOM Generation and Enrichment and Base Image Lineage Report.
- **SR-4(3) (partial):** validating that a component is genuine and has not been altered, against the build's own signed statement.

**Deployment Type:** Cloud — attestation generation is an output of the build platform, and verification is a condition at the deployment gate.

**Affected Components:** Application/API (CI/CD Pipeline; Artifact/Model Registry).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-2.25: CI Credential and Secrets Management

**Design Intent:** The program issues each pipeline run a short-lived, workload-bound credential obtained through federation with its identity platform, and integrates the pipeline with its secrets vault so no credential is ever written into pipeline configuration, CI platform variables, or the repository.

**NIST Control Mapping:**
- **IA-5(6) (partial):** protection of the build system's authenticators through vaulted storage and a lifetime short enough that a leaked credential expires before it is useful.
- **IA-5(7) (partial):** keeping unencrypted static authenticators out of pipeline configuration.
- **SA-3(1) (partial):** credential-handling dimension of protecting the build environment as a preproduction environment.

**Deployment Type:** Cloud — every pipeline authenticates to something wherever it runs, so both short-lived credential issuance and vault integration apply across the program's build footprint.

**Affected Components:** Identity Platform (Cloud Workload/Native Platform Identity); Application/API (CI/CD Pipeline).

**External Dependencies:** The program's identity platform, for workload federation, and its secrets vault, both owned by the Identity and Data domains.

**Security Impact:** High

##### AP-3: Testing and Continuous Delivery

###### AP-3.1: Test Data Management and Preproduction Data Controls

**Design Intent:** The program produces the datasets its lower environments run on by masking, tokenizing, or synthesizing every field its data classification marks as sensitive, and requires a recorded approval, a bounded retention period, and a disposal step before any live or operational data is permitted into a preproduction environment at all.

**NIST Control Mapping:**
- **SA-3(2) (partial):** approving, documenting, and controlling the use of live data in the application testing environments this capability's outcomes run against.

**Deployment Type:** Cloud — the masking pipeline and the approval workflow both apply wherever the program stands up a preproduction environment for this capability's testing.

**Affected Components:** Storage/Database (Database Service); Application/API (First-Party/Custom Application Code); Compute.

**External Dependencies:** The Data domain's Data Discovery, Labeling, and Classification (defines which fields require masking) and its Data Minimization Requirement Definition (defines the minimization determination this outcome implements for application testing environments).

**Security Impact:** High

###### AP-3.2: DAST

**Design Intent:** The program integrates a dynamic scanner into the CD pipeline so every candidate build is scanned against a deployed instance as both an anonymous and an authenticated client, reaching the post-login functionality where most real attack surface lives, and sets the severity thresholds and remediation clock its findings are worked against.

**NIST Control Mapping:**
- **SA-11 (partial):** testing/evaluation plan, defined depth and coverage, and flaw correction, discharged jointly across this capability and anchored on this outcome as the capability's standing every-build test.
- **SA-11(8) (partial):** run-time verification of application behavior performed against a deployed instance.
- **SA-11(9) (partial):** interactive analysis of the running application by in-process instrumentation (IAST).
- **RA-5 (partial):** deployed-application scanning surface.

**Deployment Type:** Cloud — the scan runs from the pipeline against an instance the program deploys itself, needing no reachability beyond the environment the candidate build is promoted through.

**Affected Components:** Application/API (First-Party/Custom Application Code).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-3.3: Application Security Development (ASD) STIG Compliance

**Design Intent:** The program maps every applicable ASD STIG requirement to a concrete application control, setting, or design element, evaluates the automatable subset of the checklist against every candidate build, and refuses to promote past any finding at or above a defined severity unless it is corrected or carries a formal, documented, expiring exception.

**NIST Control Mapping:**
- **CM-6 (partial):** establishing application-layer settings and identifying, documenting, and approving deviations from them.
- **CM-6(1) (partial):** automated verification of configuration settings that the checklist evaluation performs.

**Deployment Type:** Cloud — the checklist is mapped, evaluated, and gated against the program's own build and deployed configuration wherever that build runs.

**Affected Components:** Application/API (First-Party/Custom Application Code).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-3.4: API Security Testing

**Design Intent:** The program drives security test cases directly from the application's published schema so every declared operation, parameter, and response is attacked as an authorized client, an unauthorized one, and one sending disallowed input, covering broken object-level authorization, throttling that fails to engage, unvalidated input reaching a query or parser, and workflow steps that can be reordered, replayed, or skipped.

**NIST Control Mapping:**
- **SA-11(2) (partial):** vulnerability-analysis dimension executed through business-logic and abuse-case testing against the running application.
- **SA-11(6) (partial):** review of the exposed interfaces the application's schema declares.
- **SI-10 (partial):** pre-deployment verification that the application's own input validation rejects malformed and contract-violating input.
- **SI-10(6) (partial):** injection-specific verification, establishing that SQL, command, template, or deserialization payloads do not reach an interpreter.

**Deployment Type:** Cloud — the schema-driven harness and human-designed abuse cases are both executed against an instance the program deploys itself.

**Affected Components:** Application/API (API/Interface Contract).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-3.5: Penetration Testing

**Design Intent:** The program commissions a skilled, independent human adversary against the fielded system under agreed rules of engagement to reach the chained, business-logic, and assumption-level weaknesses no scanner reasons about, carries every finding through remediation with an owner and a date, and confirms closure only by retest rather than a developer's assertion.

**NIST Control Mapping:**
- **CA-8 (full):** scoping and scheduling establish the frequency and systems tested; tracking and retest carry the corrective action the control's results are only useful through.
- **CA-8(1) (partial):** independence of the testing agent from the organizations that built and operate the system.
- **SA-11(5) (partial):** developer penetration-testing dimension, for testing the program commissions against the system it fields.

**Deployment Type:** Cloud — a scoped human engagement against the fielded system applies wherever the program fields it.

**Affected Components:** Application/API; Compute; Identity Platform.

**External Dependencies:** An independent external penetration-testing assessor, engaged through the Manage pillar's third-party and supply chain governance.

**Security Impact:** High

###### AP-3.6: Fuzz Testing

**Design Intent:** The program drives malformed, mutated, and unexpected input into its parsers, deserializers, and interfaces through coverage-guided fuzzing, seeded with a corpus representative of real traffic and run continuously rather than as a one-time campaign, treating every crash as a defect with an attached reproducer and an exploitability assessment.

**NIST Control Mapping:**
- **SA-11(8) (partial):** malformed-input dynamic-analysis slice, tracked alongside DAST's protocol-surface testing.

**Deployment Type:** Cloud — the campaign runs off-target against a harness built around the program's own code, needing no reachability beyond the build environment.

**Affected Components:** Application/API (First-Party/Custom Application Code; API/Interface Contract).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — memory corruption and parser state-confusion flaw classes are partly compensated by memory-safe runtimes and by API Security Testing's validation; rises to High for a program that parses untrusted binary formats, implements its own protocol, or links native code.

##### AP-4: Continuous Certification to Field

###### AP-4.1: Branch Protection Policy Report

**Design Intent:** The program scans every repository feeding its pipeline against required branch-protection settings (review required, checks must pass, no administrator exemption), drives non-conforming repositories back into conformance through a defined remediation workflow, and reports standing conformance across the portfolio.

**NIST Control Mapping:**
- **CM-5 (partial):** logical access restrictions governing who and what may change the program's source, one of four independent slices of the base control split by change surface.
- **CM-5(1) (partial):** automated enforcement of those restrictions by the source platform, and the enforcement record kept current by scanning and reporting.

**Deployment Type:** Cloud — the scan reads each repository's protection settings from the source platform the program already operates.

**Affected Components:** Application/API (CI/CD Pipeline).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-4.2: Artifact Bundle Integrity Verification

**Design Intent:** The program records the cryptographic digest of every deployable-bundle member (container images, deployment manifests, charts, configuration, database migrations, and their attestations) at build time in a signed release manifest, re-verifies the full set at the deployment boundary, and refuses deployment when any member fails to match or arrives unaccounted for — catching an artifact that individually passes every per-component check but was never part of the tested release.

**NIST Control Mapping:**
- **SI-7(6) (partial):** cryptographic detection of unauthorized change to the software and configuration a release consists of, evaluated across the composed bundle between build and deployment.
- **CM-14 (partial):** bundle members outside the container image (manifests, charts, configuration, migration scripts) that no upstream signature covers.

**Deployment Type:** Cloud — the comparison runs between the build that produced the bundle and the deployment that consumes it, both inside the program's own delivery path.

**Affected Components:** Application/API (CI/CD Pipeline; Artifact/Model Registry); Compute (Container).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-4.3: Approver and Reviewer Audit Log

**Design Intent:** The program captures every review, approval, dismissal, and override event from the source platform into an append-only store its own administrators cannot rewrite, and validates on every merge that the approving identity is not the authoring one.

**NIST Control Mapping:**
- **AC-5 (partial):** the separation between the identity approving a change and the identity that authored it.
- **CM-5(4) (partial):** enforcement of that separation at the merge point, the two-person rule a protected branch applies.
- **AU-12 (partial):** audit record generation covering code review and approval events.
- **AU-9(3) (partial):** cryptographic protection of those records once generated, against modification by someone holding administrative rights on the producing platform.

**Deployment Type:** Cloud — the export runs from the source platform the program operates into a store it also operates.

**Affected Components:** Application/API (CI/CD Pipeline); Identity Platform (Identity Lifecycle and Governance); Storage/Database (Security Information and Event Management (SIEM) Platform).

**External Dependencies:** The program's identity account records, to resolve approving and authoring identities to a person, and its central log/SIEM pipeline, from which retention, protection, and search are inherited.

**Security Impact:** Moderate — preventive enforcement of the review requirement is held by Branch Protection Policy Report; this outcome adds the durable record and the approver check on top of it.

###### AP-4.4: Runtime Security Baseline

**Design Intent:** The program defines a versioned baseline of security-relevant runtime settings a release must satisfy (workload identity, privilege/filesystem posture, resource limits, exposed interfaces, transport configuration, HTTP security response headers and cookie attributes, CORS policy, telemetry, and disabled diagnostic features), and evaluates every candidate release, as composed for deployment, against it at the certification gate.

**NIST Control Mapping:**
- **CM-2 (partial):** baseline configuration of a deployed application release, an asset class distinct from compute, storage, and platform-service baselines.
- **CM-6(1) (partial):** automated conformance evaluation of the composed release against that baseline.

**Deployment Type:** Cloud — the baseline is a versioned artifact the program writes, and the check runs against the program's own rendered deployment.

**Affected Components:** Application/API (First-Party/Custom Application Code); Compute (Container).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — per-component checks already cover most of the same settings individually; this outcome closes the composition gap between them.

###### AP-4.5: Deployment Risk Threshold Evaluation

**Design Intent:** The program aggregates the structured findings from every upstream build-time and deploy-time check (container, malware, IaC, secret, and dependency results; SAST, DAST, and fuzz output; STIG and API testing results; container hardening, network policy, runtime baseline, and branch protection conformance; open penetration-test findings) into one composite risk score for the candidate release, gates promotion on a pre-documented threshold, and routes any release above the line through a recorded acceptance decision rather than a quiet override.

**NIST Control Mapping:**
- **RA-3 (partial):** system-level risk assessment performed on each candidate release and updated whenever the release changes.
- **RA-7 (partial):** responding to assessment and scanning findings per the program's risk tolerance, at release granularity.

**Deployment Type:** Cloud — the score is computed from findings the program's own pipeline already produced and compared against a threshold the program itself set.

**Affected Components:** Application/API; Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-4.6: Application Rollback, Progressive Delivery, and Feature Flag Governance

**Design Intent:** The program provides a single-action rollback to a previously certified release conditioned on the target still carrying its signature, attestation, and certification record, exposes each new release progressively so a designated security signal aborts the rollout automatically, and brings security-relevant runtime feature flags under the same review, access control, and change-recording discipline the program requires of code.

**NIST Control Mapping:**
- **CP-10(4) (partial):** restoring a fielded application to a known, operational state within a defined time period from configuration-controlled, integrity-protected information.
- **CM-5 (partial):** logical access restrictions on the runtime feature-flag switch as a change path into the system.
- **CM-5(1) (partial):** the flag platform's automated enforcement of those restrictions and the audit record it generates on every change.

**Deployment Type:** Cloud — the rollback path, the staged exposure, and the flag platform's restrictions are mechanisms the program operates over its own deployment path.

**Affected Components:** Application/API (First-Party/Custom Application Code); Compute (Container); Storage/Database (Database Service).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-4.7: Application Registration and Inventory Logging

**Design Intent:** The program registers each application in its authoritative inventory as a condition of deployment, capturing identity, version, environment, exposed endpoints, and the source repository and build that produced it, keeps the record current as versions and environments change, and enriches it with ownership, criticality, and data classification that downstream security processes read.

**NIST Control Mapping:**
- **CM-8 (partial):** the application as an inventoried component in its own right, distinct from the compute, storage, and platform-service asset inventory.
- **CM-8(1) (partial):** updating the inventory as part of the deployment itself rather than on a discovery cycle.

**Deployment Type:** Cloud — the deployment writes the record into the program's own authoritative inventory from values it already holds.

**Affected Components:** Application/API (First-Party/Custom Application Code); Storage/Database (Database Service).

**External Dependencies:** The Data domain's data classification and Resource Tagging and Ownership Strategy's owner taxonomy, from which the record's enrichment fields are drawn.

**Security Impact:** Moderate

##### AP-5: Operations and Continuous Monitoring

###### AP-5.1: Architecture Risk Tracking

**Design Intent:** The program maintains a standing register of architecture-level risks its threat models identified and then accepted, partially mitigated, or deferred, carries each entry forward across releases with its current disposition and accountable owner, and reports how that population moves so a risk aging past its review date becomes visible before something else surfaces it.

**NIST Control Mapping:**
- **RA-7 (partial):** response and disposition tracking applied to architecture and design-level findings, distinct from the release-level and compensating-control disposition slices held elsewhere.
- **CA-7(4) (partial):** risk-monitoring dimension of continuous monitoring, tracking the effectiveness and change of accepted design risk over time.

**Deployment Type:** Cloud — the register records design decisions the program made about its own software and carries them forward across its own releases.

**Affected Components:** Application/API (First-Party/Custom Application Code).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AP-5.2: STIG Risk Tracking

**Design Intent:** The program maintains a register of every open ASD STIG finding against the deployed application, binds each to the POA&M item that carries its remediation milestone, and reports how that population moves so a finding drifting past its milestone is escalated rather than inherited by the next release — the post-deployment counterpart to the pre-deployment ASD STIG Compliance gate.

**NIST Control Mapping:**
- **CA-5 (partial):** the application-layer STIG finding register and its linkage into the plan of action.
- **CA-7(3) (partial):** trend analysis over successive evaluation results, scoped to the STIG finding population.

**Deployment Type:** Cloud — the register is kept against the program's own deployed application and its own evaluation output.

**Affected Components:** Application/API (First-Party/Custom Application Code).

**External Dependencies:** The Manage pillar's Plan of Action and Milestones (POA&M) process, which carries the program-level milestone monitoring and closure verification each register entry is bound to.

**Security Impact:** High

###### AP-5.3: Trusted Registry ConMon Report

**Design Intent:** The program continuously verifies that deployed workloads resolve, by digest, to its trusted registry, and alerts when an image arrives from anywhere else — catching the case where a manually pulled image bypasses container scanning, malware scanning, and signature verification in a single step.

**NIST Control Mapping:**
- **SR-4 (partial):** the monitoring verb applied to the deployed artifact at runtime, a fourth slice within the domain's provenance group.

**Deployment Type:** Cloud — the resolution check runs against the program's own deployment platforms and its own approved registry list wherever workloads are scheduled.

**Affected Components:** Application/API (Artifact/Model Registry); Compute (Container).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-5.4: Registry Hygiene Report

**Design Intent:** The program detects stale and orphaned images against documented retention rules, with a floor set by the minimum rollback depth its rollback capability requires, removes what has passed its window once no rollback target depends on it, and reports standing conformance so the registry's contents remain a bounded, explainable set.

**NIST Control Mapping:**
- **CM-2(3) (partial):** retaining a defined number of prior deployable versions to support rollback.
- **SI-12 (partial):** managing, retaining, and removing the registry's stored content per the program's retention requirements, for the build-artifact slice.

**Deployment Type:** Cloud — retention rules are applied to a registry the program operates itself.

**Affected Components:** Application/API (Artifact/Model Registry); Compute (Container).

**External Dependencies:** None identified in source text (the minimum rollback depth this outcome reports against is set by Application Rollback, Progressive Delivery, and Feature Flag Governance).

**Security Impact:** Low — an image left in the registry is not thereby deployable into a fielded environment, though an orphaned image can carry embedded credentials and unpatched libraries indefinitely.

###### AP-5.5: Deployment Inventory Report

**Design Intent:** The program collects the application versions actually running in each environment directly from the platforms running them, compares that observed state against the record the certification gate created, and raises every difference — an unauthorized version, an unexpected environment, a silently vanished deployment — as drift routed for disposition.

**NIST Control Mapping:**
- **CM-8(2) (partial):** automated maintenance of inventory currency and accuracy from observed runtime state, on the application-deployment axis.
- **CM-8(3) (partial):** automated unauthorized-component detection, one of four independent slices split by subject.

**Deployment Type:** Cloud — collection reads the deployment platforms the program itself operates.

**Affected Components:** Application/API (First-Party/Custom Application Code); Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AP-5.6: Unified Vulnerability Dashboard

**Design Intent:** The program aggregates the findings every scanning and testing outcome in the domain produces into one continuously updated, correlated store, normalized through SARIF, CycloneDX, and VEX, presents a ranked prioritization view driven by exploitability, reachability, asset criticality, and remediation-clock status, and gives scoped stakeholder access alongside a recurring posture report generated from the same data.

**NIST Control Mapping:**
- **RA-5(6) (full):** automated comparison of the results of successive scans, centralized here for the whole domain.
- **RA-5(10) (full):** correlating the output of the program's scanning tools to determine multi-vulnerability and multi-hop exposure.
- **CA-7 (partial):** security status reporting, scoped to the application portfolio's vulnerability posture.

**Deployment Type:** Cloud — the aggregation consumes output the program's own tools already produce inside its own environments.

**Affected Components:** Application/API; Compute; Storage/Database (Database Service — the aggregated finding store).

**External Dependencies:** Externally published exploitability feeds (e.g., CISA KEV, EPSS) that the exploitability-ranking input depends on.

**Security Impact:** Moderate

###### AP-5.7: Runtime API Inventory and Governance

**Design Intent:** The program discovers the APIs actually answering requests by observing gateway, service-mesh, and load-balancer telemetry, reconciles them against the declared contract, enriches every surviving entry with owner, data classification, and authentication method, reaches a retire-or-govern determination on each undeclared interface, and hands the resulting inventory to the program's API gateway enforcement.

**NIST Control Mapping:**
- **SA-11(6) (partial):** completes the review of exposed interfaces for the undeclared population API Security Testing's schema-driven review does not reach.
- **CM-7(1) (partial):** the identify-and-decide dimension for an unnecessary or undeclared interface, paired with the gateway-side enforcement that carries out the determination.

**Deployment Type:** Cloud — discovery reads gateway, service-mesh, and load-balancer telemetry the program's own environment produces.

**Affected Components:** Application/API (API/Interface Contract); Network Infrastructure (Load Balancer/Reverse Proxy/API Gateway).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AP-5.8: Secrets Management Audit

**Design Intent:** The program enumerates the secrets present in every deployed environment (image layers, environment variables, mounted configuration, orchestration secret objects, scheduled job definitions), reconciles that inventory against what its vault issued, audits usage to find orphaned or idle credentials, and drives every finding to rotation and revocation, treating any secret found outside the vault as compromised from the moment it was placed there.

**NIST Control Mapping:**
- **IA-5(7) (partial):** the deployed-runtime dimension of finding unencrypted static authenticators embedded in the environment an application actually runs in.

**Deployment Type:** Cloud — enumeration and vault reconciliation run against deployed environments the program operates itself.

**Affected Components:** Application/API (First-Party/Custom Application Code); Compute; Identity Platform (Application and Service Account Identity).

**External Dependencies:** The Identity domain's secrets vault and rotation machinery, through which remediation is executed.

**Security Impact:** High

###### AP-5.9: Runtime Application Self-Protection (RASP)

**Design Intent:** The program instruments each fielded application so its interpreter, deserialization, file, and outbound-call operations are evaluated in their calling context as a request actually triggers them, and defines which detections are reported and which are refused outright, adding the in-process certainty neither edge filtering nor host-level monitoring can provide.

**NIST Control Mapping:**
- **SI-7(17) (partial):** implementation of controls for application self-protection at runtime.

**Deployment Type:** Cloud — the agent runs inside the program's own application process and enforces from a policy the program writes, needing no external service.

**Affected Components:** Application/API (First-Party/Custom Application Code); Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — the edge and host layers give real if partial compensating coverage for most of the same attack classes; it rises for a program whose application deserializes untrusted objects, renders templates from user-supplied content, or builds interpreted queries from request data.

###### AP-5.10: Vulnerability Disclosure Program

**Design Intent:** The program publishes a disclosure policy stating what a researcher is authorized to test, what the program commits to in return, and where a report goes, operates a monitored intake channel so a report reaches a named recipient, triages what arrives against a defined clock, and coordinates publication and credit with the reporter.

**NIST Control Mapping:**
- **RA-5(11) (full):** establishing a public reporting channel for vulnerabilities in the organization's systems and components.

**Deployment Type:** Cloud — a published policy and a monitored intake channel are what any externally reachable footprint owes a researcher who finds something in it.

**Affected Components:** Application/API.

**External Dependencies:** None identified in source text (a funded bug bounty, if the program later chooses one, is a separate decision layered on top of this intake channel rather than assumed by it).

**Security Impact:** Moderate

###### AP-5.11: Compliance Evidence Collection Automation

**Design Intent:** The program collects the evidence artifacts its capabilities already produce (scan results, gate decisions, approval records, attestations, conformance reports) automatically as they are generated, tags each to the control(s) it supports, and tracks how current each one is so an expired artifact surfaces before an assessor finds it — the Application domain's feed into the program-level evidence repository rather than a second repository beside it.

**NIST Control Mapping:**
- **CA-7(6) (partial):** ensuring the accuracy, currency, and availability of monitoring results through automated mechanisms, scoped to the evidence the Application domain's capabilities produce.

**Deployment Type:** Cloud — collection, tagging, and freshness tracking read artifacts the domain's own capabilities emit wherever the program runs its delivery path.

**Affected Components:** Application/API; Storage/Database.

**External Dependencies:** The Manage pillar's Compliance Evidence Collection and Retention outcome, which aggregates this feed into the program-level repository and owns retention, and the OSCAL-consuming traceability artifact and SSP tooling the export pipeline feeds.

**Security Impact:** Moderate

###### AP-5.12: Fielded Dependency Vulnerability Monitoring

**Design Intent:** The program re-scans the resolved dependency set of every fielded application against current vulnerability data on a recurring cadence, independent of any pull request or release event, and sets a severity-tiered maximum remediation time for a newly disclosed vulnerable dependency already running in a fielded application, closing the gap between admission-time review and vendor-issued patching.

**NIST Control Mapping:**
- **SI-2 (partial):** fills the third-party open-source dependency population Vulnerability and Patch Management's own boundary leaves silent.
- **RA-5 (partial):** the fielded, already-approved dependency scanning surface.

**Deployment Type:** Cloud — the rescan runs against the program's fielded application inventory wherever it operates.

**Affected Components:** Application/API (Third-Party Dependency (Embedded Library/Package)).

**External Dependencies:** A current third-party vulnerability advisory data feed the rescan is run against.

**Security Impact:** High

##### AP-6: Application Security Planning

###### AP-6.1: Application Security Plan (ASP)

**Design Intent:** The program consolidates the secure-development standards, criteria, and policy determinations produced across its other capabilities — non-functional security requirements, threat modeling methodology, secure coding and component standards, license and provenance criteria, the release risk-scoring model, the runtime hardening baseline, and the disclosure policy — into one authoritative, AO-facing Application Security Plan, authored once and reviewed on a fixed annual cadence.

**NIST Control Mapping:**
- **SA-15 (partial):** periodic review of the complete documented development process, standards, and tools as one consolidated package, a review no individual originating outcome performs on its own determination alone.

**Deployment Type:** Cloud — the ASP is a governing document authored, approved, and periodically revised for the program as a whole, produced wherever the program develops software.

**Affected Components:** Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

#### AI: Artificial Intelligence

##### AI-1: Scoping, Requirements, and Design

###### AI-1.1: AI Use Case Intake and Onboarding

**Design Intent:** The program will stand up a single submission path through which a data scientist or product owner proposes a new AI/ML use case, or a materially new use of a model the program already fields, capturing purpose, accountable owner/sponsor, and a self-reported data/model/exposure/autonomy profile, and will route every submission into the Manage pillar's AI/ML governance review, holding the use case open until that review records a decision. The intake record is a thin, engineering-facing front door rather than the risk-tiering or approval authority itself.

**NIST Control Mapping:**
- SA-3 (partial) — covers the project-initiation stage of the ML pipeline's own development lifecycle; roles/responsibilities are filled at intake and the risk-management engagement occurs at governance routing.

**Deployment Type:** Cloud (intake is administrative work performed before any hosting decision is made, so it applies uniformly regardless of the program's cloud-only footprint).

**Affected Components:** AI/ML System (the use cases registered, tiered, and routed at intake).

**External Dependencies:** Manage pillar's AI/ML Governance Review Board and AI/ML Use Case Inventory (risk tiering) — the intake path hands off to this external (to the AI domain) governance process for tiering and approval authority.

**Security Impact:** Moderate

###### AI-1.2: Privacy Requirements Definition

**Design Intent:** The program will determine the authority and purpose limits governing personal information in scope for its AI/ML systems, specify which de-identification, anonymization, or differential-privacy techniques apply and at what parameters, and baseline the resulting requirement set under formal approval before data engineering or serving controls implement it.

**NIST Control Mapping:**
- PT-2 (partial) — determination of the authority under which in-scope information may be processed at all.
- PT-3 (partial) — the purpose limits that authority determination carries.
- RA-8 (partial) — the privacy risk assessment establishing which regulatory regimes and data categories are in scope.
- SI-19 (partial) — the deciding half of the de-identification requirement (applied downstream against program data stores).
- SI-19(4) (partial) — the deciding half of removal/masking/replacement of direct identifiers.
- SI-19(6) (partial) — the deciding half of differential-privacy parameters where elected.

**Deployment Type:** Cloud (design-time reasoning that precedes and does not depend on the hosting decision).

**Affected Components:** Object/File Storage (the stores holding the corpora the de-identification, masking, and differential-privacy requirements are written against). Narrowed from source: the outcome's own text also tags Base/Pretrained Model and Fine-Tuned Model as governed identically by these privacy requirements; that portion is out of scope since this program neither trains nor fine-tunes models.

**External Dependencies:** Data domain's Data Minimization Requirement Definition (DMP) — this outcome consumes that minimization decision rather than issuing a competing one.

**Security Impact:** High

###### AI-1.3: Model Selection and Justification

**Design Intent:** The program will define security criteria a candidate foundation model or vendor must meet, assess each candidate against its supply chain exposure, licensing terms, and disclosed training-corpus provenance, and document the resulting selection and its accepted residual risks for approval before building on that model.

**NIST Control Mapping:**
- RA-3(1) (partial) — supply chain risk assessment performed on a candidate model, its producer, and its declared training corpus.
- SA-4 (partial) — the security functional and assurance criteria a candidate model must satisfy to be eligible.
- SR-5(2) (partial) — assessing a model prior to selection, acceptance, or update.
- SR-6 (partial) — assessment of the model supplier itself, distinct from assessment of the artifact.

**Deployment Type:** Cloud (design-time reasoning performed ahead of and independent of where the model is later hosted).

**Affected Components:** Foundation Model. Narrowed from source: the outcome's own text also cites Base/Pretrained Model as an externally sourced checkpoint class; that sub-value is out of scope, leaving the foundation-model selection and vetting substance intact.

**External Dependencies:** Foundation model publisher/vendor (the subject of the supply chain, licensing, and provenance-disclosure assessment); Manage pillar's third-party and supply chain governance for contractual flow-down of selection criteria.

**Security Impact:** Moderate (the record informs and constrains selection without independently verifying anything; verification is Model Provenance and Integrity Verification's).

###### AI-1.4: Approved AI Component Catalog

**Design Intent:** The program will maintain one access-controlled, standing catalog spanning approved model publishers, datasets, and libraries, each entry carrying category, approval date, vetting date, approving authority, and next review date, with defined per-category vetting criteria, ISSE ownership and review cadence, and a time-bounded fast-track path to suspend or remove an entry between scheduled reviews on a critical finding.

**NIST Control Mapping:**
- SA-15 (partial) — the AI-specific publisher, dataset, and library population standardized as one governed catalog with one owner, one set of vetting criteria per category, and one review cadence.

**Deployment Type:** Cloud (matches the union of the enforcement mechanisms this catalog directs).

**Affected Components:** AI/ML System, Third-Party Dependency (Embedded Library/Package), Artifact/Model Registry.

**External Dependencies:** None identified in source text beyond the model publishers, dataset sources, and library maintainers the catalog vets (which are themselves the subject of Model Selection and Justification's and Data domain's separate assessments).

**Security Impact:** Moderate (the catalog directs existing enforcement without enforcing anything itself).

###### AI-1.5: Model Provenance and Integrity Verification

**Design Intent:** The program will validate that a self-hosted foundation model came from the publisher it claims and through an approved distribution path, and will verify the artifact's hash or signature against the publisher's declared value before the checkpoint is loaded into any environment, refusing unverified or mismatched artifacts.

**NIST Control Mapping:**
- SI-7(15) (partial) — cryptographic authentication of a model checkpoint before it is loaded.
- SR-4 (partial) — documenting and maintaining the provenance of an externally sourced model artifact.
- SR-4(3) (partial) — validating that the received artifact is genuine and unaltered against a publisher's declared digest or signature.

**Deployment Type:** Cloud (both checks run wherever a checkpoint the program did not train is loaded).

**Affected Components:** Foundation Model (the externally sourced checkpoint class this program self-hosts), Self-Hosted Model (the program-operated deployment of such a checkpoint), Artifact/Model Registry. Narrowed from source: the outcome's own text also tags Base/Pretrained Model, which is out of scope.

**External Dependencies:** Foundation model publisher's distribution channel, transparency log, and declared digest/signature — the program's verification is performed against externally controlled publisher infrastructure.

**Security Impact:** High

###### AI-1.6: Robustness Requirements Definition

**Design Intent:** The program will derive required robustness properties from the ML threat model and mission dependency on correct output, and will write measurable acceptance criteria and testing scope for adversarial and degraded-condition performance before a model is fielded.

**NIST Control Mapping:**
- RA-9 (partial) — criticality analysis establishing how much the mission depends on a given model's output being correct.
- SA-15(1) (partial) — defining measurable quality metrics for adversarial and degraded-input performance and requiring evidence they are met.

**Deployment Type:** Cloud (criteria are written at design time and hold wherever the model is later trained, evaluated, and served).

**Affected Components:** AI/ML System, Application/API (the interfaces through which perturbed and degraded inputs reach the model).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate (criteria constrain and enable testing without blocking anything themselves; blocking is Validation and Continuous Delivery's).

###### AI-1.7: AI Threat Modeling

**Design Intent:** The program will adopt an AI-specific threat taxonomy (training data poisoning, model extraction, adversarial examples, membership/attribute inference, model supply chain compromise), require a completed AI threat model as a condition of design review, and convert every accepted finding into a tracked, owned remediation item.

**NIST Control Mapping:**
- SA-11(2) (partial) — threat modeling of the ML system for threat classes conventional application threat modeling does not reach.
- SA-15 (partial) — the documented ML threat taxonomy and the standard a completed ML threat model must meet.
- SA-15(2) (partial) — the tracked path from an ML threat model finding to an owned backlog item.

**Deployment Type:** Cloud (design-time reasoning performed against the system's data sources, interfaces, and trust assumptions).

**Affected Components:** AI/ML System, Application/API (query and inference interfaces), Storage/Database (training/data corpus stores whose write paths are the poisoning surface).

**External Dependencies:** None identified in source text beyond adoption of a published external taxonomy (e.g., MITRE ATLAS or OWASP ML/LLM risk lists).

**Security Impact:** High

##### AI-2: Data Engineering

###### AI-2.1: Data Poisoning Prevention and Detection

**Design Intent:** The program will restrict training/evaluation data ingestion to sources inside a declared trust boundary, screen candidate datasets for statistical signatures of seeded or manipulated samples, and hold suspect samples out of a run rather than letting a scheduled retrain consume them.

**NIST Control Mapping:**
- SI-7(1) (partial) — integrity check performed on a candidate corpus before it is admitted to a run.
- SI-7(5) (partial) — automated quarantine and run-halt following a discovered integrity violation.
- SI-10(5) (partial) — restricting ingestion to registered sources and approved serialization formats.

**Deployment Type:** Cloud (the ingestion trust boundary and screening apply wherever the program assembles a training corpus).

**Affected Components:** Self-Hosted Model, Object/File Storage, Compute. Narrowed from source: the outcome's own text also applies these controls identically to a from-scratch training run and a fine-tuning run (Base/Pretrained Model, Fine-Tuned Model); that portion is out of scope, though the ingestion trust boundary and screening substance still applies to any data the program stages for retrieval, evaluation, or continuous-training use.

**External Dependencies:** None identified in source text; sources are program-registered.

**Security Impact:** High

###### AI-2.2: Label Integrity Verification

**Design Intent:** The program will establish which labeling services, tools, and annotator populations it accepts label output from, authenticate label submissions to their source, and audit each labeled dataset for schema violations, annotator disagreement, and class-level anomalies before release to training.

**NIST Control Mapping:**
- SI-10 (partial) — checking the validity of label values entering the pipeline.
- SR-6 (partial) — assessment of an external labeling supplier.

**Deployment Type:** Cloud (vetting the labeling source and auditing what it returns applies wherever a labeled corpus is assembled).

**Affected Components:** Self-Hosted Model, Object/File Storage. Narrowed from source: label integrity applies identically to a corpus assembled for from-scratch training or fine-tuning (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Third-party or crowdsourced labeling service/vendor whose supply chain posture and annotator population are assessed and whose submissions are authenticated.

**Security Impact:** Moderate

###### AI-2.3: Training Data Privacy Controls

**Design Intent:** The program will apply the de-identification, masking, generalization, or differential-privacy technique the privacy baseline assigned to each data category before a corpus reaches a training or evaluation run, and restrict raw, pre-transformation stores to a narrow population with a demonstrated need for unredacted records.

**NIST Control Mapping:**
- AC-3(11) (partial) — restricting access to repositories holding raw, pre-transformation data as a designated information type.
- SI-19 (partial) — the applying half of de-identification executed against the corpus.
- SI-19(4) (partial) — the applying half of removal/masking/replacement of direct identifiers.
- SI-19(6) (partial) — the applying half of differential-privacy mechanisms at the parameters the baseline set.

**Deployment Type:** Cloud (records are transformed and raw stores restricted wherever the program stages data).

**Affected Components:** Self-Hosted Model, Object/File Storage, Identity Lifecycle and Governance (the population permitted to work with unredacted records). Narrowed from source: the outcome's own text also applies the redaction/anonymization execution identically regardless of from-scratch training vs. fine-tuning (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Data domain's DLP/classification tooling and Default Data at Rest Encryption (the detection patterns, sensitivity labels, and at-rest encryption this outcome consumes rather than duplicates).

**Security Impact:** High

###### AI-2.4: Dataset Lineage and Version Control

**Design Intent:** The program will snapshot each dataset immutably at the state a training or evaluation run consumes it, identify the snapshot by content, and record which snapshot fed which run so any fielded model traces back to the precise data it learned from.

**NIST Control Mapping:**
- AU-10(1) (partial) — binding the identity of the producing source and pipeline run to the snapshot at a non-repudiable strength.
- AU-10(2) (partial) — the means by which an authorized reviewer later determines and validates that binding.

**Deployment Type:** Cloud (snapshotting and binding a dataset to the run that consumed it applies wherever training/evaluation is performed).

**Affected Components:** Self-Hosted Model, Object/File Storage. Narrowed from source: the snapshot-to-run binding also applies identically whether a run trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

##### AI-3: Experimentation

###### AI-3.1: Secure Experimentation Environment

**Design Intent:** The program will provision experimentation compute as isolated, individually scoped workspaces carrying no route into fielded systems, bounding what data each workspace can reach to the narrowest set a researcher's current line of work requires.

**NIST Control Mapping:**
- SA-3(1) (partial) — the interactive research workspace as a preproduction environment protected commensurate with risk.
- SC-39 (partial) — maintaining a separate execution domain per researcher workspace on shared research compute.
- AC-6 (partial) — least-privilege scoping of experimentation identities themselves.

**Deployment Type:** Cloud (workspace isolation and data scoping apply wherever the program stands up research compute).

**Affected Components:** Compute (research workspaces), Object/File Storage (workspace-attached storage), Identity Lifecycle and Governance (experimentation identities), Self-Hosted Model (models research is conducted against). Narrowed from source: the environment hosts research against a model in any training state (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-3.2: Experiment Tracking and Reproducibility

**Design Intent:** The program will capture the code revision, dependency set, environment, hyperparameters, dataset snapshot, and metrics of every experimentation run as it executes, and confirm on a defined trigger that a recorded run can be reproduced.

**NIST Control Mapping:**
- CM-2(2) (partial) — maintaining the run's baseline configuration current, complete, and available through automated mechanisms.
- SA-15 (partial) — the documented experimentation standard defining what a run must record, and periodic determination that tooling satisfies it.

**Deployment Type:** Cloud (run records are captured from the run itself wherever the program's research compute operates).

**Affected Components:** Self-Hosted Model, Compute, Database Service (the tracking store). Narrowed from source: captured dataset snapshot and hyperparameter fields are recorded identically regardless of from-scratch training vs. fine-tuning (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-3.3: Signed/Hashed Reference Models

**Design Intent:** The program will sign or hash each experiment checkpoint it intends to promote, bind the signature to the run record behind it, and verify it before the checkpoint is admitted into the formal training pipeline, refusing unsigned, altered, or unrecognized artifacts.

**NIST Control Mapping:**
- CM-14 (partial) — preventing the promotion of an unsigned experiment checkpoint into the pipeline.
- SI-7(15) (partial) — cryptographic authentication of a checkpoint the program's own experimentation produced, applying the signature it applied itself.

**Deployment Type:** Cloud (checkpoints are signed at the write path and verified at the promotion boundary wherever the program's experimentation and training pipelines run).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry. Narrowed from source: the checkpoint being signed is the program's own output regardless of whether the work started from scratch or continued a fine-tuning line (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Program's key management infrastructure/KMP (the ML signing identity is drawn from it rather than provisioned independently).

**Security Impact:** High

###### AI-3.4: Training Script and Feature-Engineering IP Protection

**Design Intent:** The program will restrict read and write access to training-script and feature-engineering repositories to the population actually building on them, require encryption at rest, and watch for bulk-copy and egress patterns that precede a loss of this intellectual property.

**NIST Control Mapping:**
- AC-3 (partial) — enforcing approved authorizations over the ML source artifact class.
- SI-4 (partial) — monitoring live access and egress events on those repositories.

**Deployment Type:** Cloud (the repositories and the people who can reach them exist wherever the program develops its ML work).

**Affected Components:** Object/File Storage (the repositories), Self-Hosted Model (the models this code produces). Narrowed from source: the outcome also names Managed Device (Laptop/Desktop) for working copies and Base/Pretrained Model, Fine-Tuned Model for the models this code shapes; both are out of scope.

**External Dependencies:** Data domain's Default Data at Rest Encryption and DLP/insider-risk analytics (the encryption mechanism and behavioral analytics this outcome relies on rather than fielding a second stack).

**Security Impact:** Moderate

##### AI-4: Development and Continuous Integration

###### AI-4.1: Ephemeral, Containerized Training Environments

**Design Intent:** The program will provision each training run its own containerized runner from an approved image, keep concurrent runs in separate execution domains on shared accelerator capacity, and destroy the runner and its scratch storage and device memory when the job ends.

**NIST Control Mapping:**
- SA-3(1) (partial) — the training runner as a preproduction environment protected commensurate with risk.
- SC-4 (partial) — clearing residual information (framework caches, memory-mapped shards, resident tensors) between jobs on shared accelerator capacity.
- SC-39 (partial) — maintaining a separate execution domain per training job on shared accelerator capacity.

**Deployment Type:** Cloud (per-job runners are provisioned, isolated, and torn down wherever the program executes training jobs).

**Affected Components:** Container, Object/File Storage, Self-Hosted Model. Narrowed from source: the runner is provisioned identically whether the job trains a model from scratch or fine-tunes one (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-4.2: Least-Privilege Training Infrastructure Access

**Design Intent:** The program will scope each training service account and administrative role to the specific clusters, data stores, registries, and job queues its function requires, and re-attest both populations on a defined cadence.

**NIST Control Mapping:**
- AC-6 (partial) — least-privilege scoping of training service accounts and administrative roles.
- CM-5 (partial) — logical-access restriction over the training platform's control plane, accelerator fleet, and model registry.
- CM-5(5) (partial) — limiting privileges to change the components on the path that reaches production, with periodic re-evaluation via Access Reviews.

**Deployment Type:** Cloud (training service accounts and administrative roles are scoped and re-attested wherever the program operates a training platform).

**Affected Components:** Application and Service Account Identity, Privileged Access Management, Compute, Object/File Storage, Artifact/Model Registry, Self-Hosted Model. Narrowed from source: scoped identities reach training platforms regardless of from-scratch training vs. fine-tuning (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Identity domain's Access Reviews (the periodic re-attestation is executed as a campaign inside that machinery).

**Security Impact:** High

###### AI-4.3: Training Cluster Network Segmentation and Egress Control

**Design Intent:** The program will place the training cluster in its own network segment with no route into fielded systems, permit outbound connections only to enumerated package indexes, model hubs, and dataset sources a run legitimately needs, and monitor what crosses that boundary for exfiltration-consistent volumes and destinations.

**NIST Control Mapping:**
- SC-7(5) (partial) — default-deny posture of the training cluster's boundary.
- SC-7(10) (partial) — prevention of exfiltration across that boundary.

**Deployment Type:** Cloud (a training cluster is placed in its own segment and its outbound path restricted wherever the program runs one).

**Affected Components:** Segmentation Policy, Network Firewall, Compute, Storage/Database, Self-Hosted Model. Narrowed from source: the cluster holds a model in either training state indistinguishably from the network's perspective (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Package indexes, model hubs, and dataset sources on the outbound allow-list (external endpoints a run legitimately fetches from).

**Security Impact:** High

###### AI-4.4: Training Code Static Analysis

**Design Intent:** The program will run static analysis over training scripts, data-loader code, and feature-engineering modules on every commit and merge request, with a ruleset tuned to Python/ML framework idioms, and fail the pipeline at a set severity threshold.

**NIST Control Mapping:**
- SA-11(1) (partial) — static analysis of the ML source class (training scripts, data loaders, feature-engineering modules, and notebooks).
- SA-15(7) (partial) — automated vulnerability analysis the scanner performs on each pipeline run.

**Deployment Type:** Cloud (training, data-loader, and feature-engineering code is scanned on the way into the pipeline wherever the program develops it).

**Affected Components:** First-Party/Custom Application Code, Compute, Self-Hosted Model. Narrowed from source: scanned code shapes a model regardless of whether the pipeline trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-4.5: Training Code Secret Scanning

**Design Intent:** The program will scan training and feature-engineering repositories on every commit so no merge carries a detected credential forward, and sweep full commit history so previously committed tokens are found and rotated.

**NIST Control Mapping:**
- IA-5(7) (partial) — keeping unencrypted static authenticators out of the ML source class.

**Deployment Type:** Cloud (training and feature-engineering repositories accumulate credentials and are scanned wherever the program hosts its source).

**Affected Components:** First-Party/Custom Application Code, Storage/Database (object stores, feature stores, registries whose credentials are most often committed), Self-Hosted Model. Narrowed from source: scanned repositories feed a pipeline that trains from scratch or fine-tunes indistinguishably (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Identity domain's vault and rotation machinery (a discovered credential is rotated through that mechanism rather than one built here).

**Security Impact:** High

###### AI-4.6: AI Dependency Vulnerability Scanning

**Design Intent:** The program will scan the resolved dependency set of every training environment against current vulnerability data continuously, and enforce a policy for how quickly a vulnerable framework or library version pinned for reproducibility must be replaced.

**NIST Control Mapping:**
- RA-5 (partial) — the ML dependency surface as an independent scanning slice.

**Deployment Type:** Cloud (the resolved dependency set of a training environment is scanned wherever that environment is built).

**Affected Components:** Third-Party Dependency (Embedded Library/Package), Compute, Self-Hosted Model. Narrowed from source: the pinned framework/library versions scanned are the same regardless of from-scratch training vs. fine-tuning (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** External vulnerability advisory feed the scanner runs against.

**Security Impact:** High

###### AI-4.7: Model Artifact Malware/Unsafe-Deserialization Scanning

**Design Intent:** The program will scan every self-hosted, externally sourced model artifact for embedded malicious content and for constructs that execute on deserialization, and refuse an artifact that fails the scan or arrives in an unapproved serialization format before any pipeline loads it.

**NIST Control Mapping:**
- SI-3 (partial) — build-time malicious code protection for model artifacts, distinct from a payload-scanning mechanism since the exposure is the format's own documented code-execution behavior.
- SI-10(5) (partial) — restricting model artifact ingestion to approved serialization formats.

**Deployment Type:** Cloud (externally obtained checkpoints are scanned and format-gated before ingestion wherever the program acquires them).

**Affected Components:** Artifact/Model Registry, Compute, Self-Hosted Model (the program-operated models built or served from checkpoints under scan). Narrowed from source: the outcome's own scope explicitly cites "pretrained, base, and third-party" checkpoints obtained externally (Base/Pretrained Model), which as a labeled sub-value is out of scope; the substance retained here is scanning of self-hosted model artifacts obtained from external/third-party sources before they enter this program's training or serving pipeline.

**External Dependencies:** Third-party/open-weight model publisher or hub the artifact is obtained from.

**Security Impact:** High

###### AI-4.8: Training Infrastructure IaC Scanning

**Design Intent:** The program will scan infrastructure-as-code defining training infrastructure on every change, encoding the program's approved training-platform configuration as the policy baseline the scan measures against.

**NIST Control Mapping:**
- CM-6(1) (partial) — automated pre-provisioning verification of training infrastructure configuration.

**Deployment Type:** Cloud (training infrastructure is provisioned from templates that can be evaluated before they are applied wherever the program stands that infrastructure up).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Self-Hosted Model. Narrowed from source: the infrastructure templates provision the same clusters and stores regardless of whether hosted runs train from scratch or fine-tune (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text (managed/vendor-provisioned training platform modules, where used, are noted in source as a scoping constraint rather than a named dependency).

**Security Impact:** High

###### AI-4.9: Training Pipeline Fuzz Testing

**Design Intent:** The program will fuzz the loaders, deserializers, and preprocessing code that consume externally authored dataset, annotation, and checkpoint files with malformed and mutated inputs, carrying each crash through triage with a reproducer attached.

**NIST Control Mapping:**
- SA-11(8) (partial) — dynamic analysis of the training pipeline's ingestion path.

**Deployment Type:** Cloud (loaders and deserializers pointed at externally authored files are fuzzed wherever the program operates the pipeline).

**Affected Components:** First-Party/Custom Application Code, Compute, Self-Hosted Model. Narrowed from source: the fuzzed ingestion path is exercised identically whether the pipeline trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate (narrows to High for a program that ingests externally supplied binary formats or implements a dataset format of its own).

###### AI-4.10: Training Pipeline API/Interface Testing

**Design Intent:** The program will drive security tests against the training control plane's job-submission, dataset-mount, model-registration, and run-metadata interfaces from their published schema, exercising authorized, unauthorized, and out-of-contract calls.

**NIST Control Mapping:**
- SA-11(6) (partial) — review of the training platform's exposed interfaces.

**Deployment Type:** Cloud (the training control plane exposes the same operations to test wherever the platform runs).

**Affected Components:** API/Interface Contract, Identity Platform, Compute, Self-Hosted Model. Narrowed from source: control-plane operations tested here are exercised identically regardless of whether a submitted job trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Where the platform is a commercial or managed MLOps product, the vendor's implementation determines what is testable versus configuration-only.

**Security Impact:** High

###### AI-4.11: Training Pipeline Misuse/Abuse Case Testing

**Design Intent:** The program will write concrete abuse scenarios its ML threat model implies for its own training pipeline, execute them against a representative environment on a set scope and cadence, and record what each one actually achieved.

**NIST Control Mapping:**
- SA-11(2) (partial) — testing and evaluation informed by threat modeling and vulnerability analysis, applied to the ML training pipeline.

**Deployment Type:** Cloud (scenarios are written against the program's own pipeline and executed in a representative copy of it wherever that pipeline runs).

**Affected Components:** Self-Hosted Model, Compute, Application/API, Storage/Database. Narrowed from source: abuse scenarios apply the same whether the run under test trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-4.12: Signed/Verified Pipeline Definitions

**Design Intent:** The program will sign training pipeline-as-code definitions as they are merged, verify the signature before the orchestrator executes one, and detect any definition changed outside the reviewed, signed path.

**NIST Control Mapping:**
- CM-14 (partial) — preventing the orchestrator from executing a definition not signed with a recognized key.
- SA-10 (partial) — developer configuration management over a configuration item the orchestrator reads on every run.

**Deployment Type:** Cloud (an orchestrator reads a pipeline definition on every run wherever the program operates one).

**Affected Components:** CI/CD Pipeline, Compute, Self-Hosted Model. Narrowed from source: the definition determines what a run does regardless of whether it trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Program's key management infrastructure/KMP (draws on the same ML signing identity Training Artifact Signing establishes).

**Security Impact:** High

###### AI-4.13: Reproducibility Controls

**Design Intent:** The program will pin the dependency set and container image of every training environment to exact, content-addressed versions, and verify at run start that the environment hashes to the approved baseline, halting the run on mismatch.

**NIST Control Mapping:**
- CM-2(2) (partial) — maintaining the training run's baseline configuration through automated mechanisms.
- SI-7(1) (partial) — integrity check performed on the environment at run start.

**Deployment Type:** Cloud (pinning and run-start verification apply wherever the program executes a training pipeline).

**Affected Components:** Compute, Self-Hosted Model, Object/File Storage. Narrowed from source: the pinned dependency set and environment hash are the same control whether the gated run trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-4.14: Training Artifact Signing

**Design Intent:** The program will sign each trained artifact as the final pipeline step, bind the signature to that run's record, and verify the signature before the artifact is admitted to serving, refusing unsigned or unrecognized artifacts.

**NIST Control Mapping:**
- CM-14 (partial) — the final ML slice preventing promotion of an unsigned trained artifact into serving.
- SI-7(15) (partial) — cryptographic authentication of the finished weights the training pipeline emits, verified at admission to serving.

**Deployment Type:** Cloud (a pipeline emits weights and a serving stack loads them wherever the program trains and fields models).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry, Compute. Narrowed from source: the finished weights signed here are the program's own pipeline output whether that pipeline trained from scratch or fine-tuned (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** Program's key management infrastructure/KMP.

**Security Impact:** High

###### AI-4.15: AI-BOM Generation

**Design Intent:** The program will emit a machine-readable bill of materials from every training run, listing dataset snapshot identifiers, base model and digest, hyperparameters, pinned dependency/environment hashes, and the resulting artifact digest, storing and distributing it so any fielded model's composition can be retrieved on demand.

**NIST Control Mapping:**
- SR-4 (partial) — documenting and maintaining the provenance of the models the program trains.
- SR-4(1) (partial) — unique identification of those components.

**Deployment Type:** Cloud (every training run emits a manifest and every fielded model needs one retrievable wherever the program trains).

**Affected Components:** Self-Hosted Model, CI/CD Pipeline, Object/File Storage. Narrowed from source: the manifest records base checkpoint and hyperparameters regardless of whether the run trained from scratch or fine-tuned (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-4.16: Training Job Audit Logging

**Design Intent:** The program will capture every training job submission, configuration, data mount, completion, failure, and cancellation event with the initiating identity into a store the training platform's own administrators cannot rewrite, with a defined retention and review workflow.

**NIST Control Mapping:**
- AU-9(3) (partial) — cryptographic protection of training job records once generated.
- AU-12 (partial) — generating audit records over training job execution events.

**Deployment Type:** Cloud (training jobs are submitted and executed wherever the program operates a pipeline, and the record has to outlast the platform's administrators in every case).

**Affected Components:** Compute, Self-Hosted Model, Storage/Database, Identity Platform.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-4.17: Privileged Config Change Alerting

**Design Intent:** The program will detect changes to the training platform's privileged configuration (cluster role bindings, service-account grants, artifact store and registry policies, admission rules, gate thresholds) as they are made, route each to a reviewer, and record the disposition.

**NIST Control Mapping:**
- CM-3(1) (partial) — automated mechanism documenting a change to security-relevant training-platform configuration and notifying the approval authority.
- CM-3(4) (partial) — placing a security reviewer in that decision after the fact.

**Deployment Type:** Cloud (a training platform has a privileged control plane wherever it runs, editable outside the reviewed path in every case).

**Affected Components:** Compute, Privileged Access Management, Application and Service Account Identity, Object/File Storage, Artifact/Model Registry, Self-Hosted Model.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-4.18: Hyperparameter Change Alerting

**Design Intent:** The program will diff each promotion-bound or scheduled retraining run's hyperparameter set against the approved baseline for that pipeline, alert on any deviation no experiment or change request accounts for, and halt the run where the deviation exceeds what the program permits unattended.

**NIST Control Mapping:**
- CM-6(1) (partial) — automated verification of a run's hyperparameter settings against the approved baseline.
- CM-6(2) (partial) — response to an unauthorized deviation (alert and, where warranted, halt).

**Deployment Type:** Cloud (a run's parameters are submitted, overridden, and applied wherever the program trains).

**Affected Components:** Self-Hosted Model, Compute. Narrowed from source: a hyperparameter set shapes what a model learns whether the run trains from scratch or fine-tunes (Base/Pretrained Model, Fine-Tuned Model), which is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-4.19: Training Credential Secrets Management

**Design Intent:** The program will issue each training run short-lived, workload-bound credentials scoped to the stores and registries it requires, and retrieve every remaining secret from the program's vault so nothing durable is written into training code, run configuration, or platform settings.

**NIST Control Mapping:**
- IA-5(6) (partial) — protection of the training system's authenticators through vaulted storage and a short lifetime.
- IA-5(7) (partial) — keeping unencrypted static authenticators out of training run configuration and platform settings.

**Deployment Type:** Cloud (a training job authenticates to stores, registries, and services wherever the program runs one).

**Affected Components:** Cloud Workload/Native Platform Identity, Compute, Self-Hosted Model, Secrets Vault.

**External Dependencies:** None identified in source text (the vault, workload identity federation, and rotation machinery are owned by the Identity/Data domains).

**Security Impact:** High

##### AI-5: Continuous Training

###### AI-5.1: Automated Retraining Pipeline Security Assessments and Patching

**Design Intent:** The program will assess the retraining pipeline's orchestrator, runner images, scheduler, and registry/feature-store/feedback-ingestion integrations against current vulnerability data on a defined schedule, and roll fixes forward through an automated rebuild-and-redeploy workflow rather than a maintenance window.

**NIST Control Mapping:**
- RA-5 (partial) — the operating retraining pipeline as a further scanning surface, assessed on a fixed schedule independent of any commit or build event.
- SI-2(5) (partial) — automatic installation of updates to retraining pipeline components.

**Deployment Type:** Cloud (an unattended retraining pipeline ages the same way wherever the program runs one).

**Affected Components:** Compute, CI/CD Pipeline, Self-Hosted Model, Storage/Database (registry and feature-store integrations). Narrowed from source: the outcome tags Fine-Tuned Model because the pipeline retrains an already-fielded model; that specific sub-value is out of scope, though the retraining pipeline's own infrastructure-patching substance is unaffected.

**External Dependencies:** None identified in source text (managed orchestrator, vendor feature store, or hosted registry components, where used, sit in the execution path per source text).

**Security Impact:** High

###### AI-5.2: Retraining Data Integrity Checks

**Design Intent:** The program will validate every retraining record against the schema, value ranges, and label vocabulary the deployed model was built on, and screen the accumulated retraining set for distributional movement and clustered contributions before a cycle consumes it.

**NIST Control Mapping:**
- SI-7(1) (partial) — integrity check performed on an accumulated retraining set before a cycle admits it.
- SI-10 (partial) — checking the validity of the retraining records themselves.

**Deployment Type:** Cloud (a fielded model returns feedback into its next cycle wherever it is deployed).

**Affected Components:** Self-Hosted Model, Object/File Storage, Compute. Narrowed from source: the outcome tags Fine-Tuned Model since the records supervise a retraining cycle that further trains an already-deployed model; that sub-value is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-5.3: Secure Model Evaluation Environment

**Design Intent:** The program will provision an isolated, disposable execution domain for measuring a retrained candidate against held-out and adversarial evaluation data before promotion, with no route into fielded systems and scoped access to only the partitions the promotion decision needs.

**NIST Control Mapping:**
- SA-3(1) (partial) — the post-training evaluation environment as a preproduction environment protected commensurate with risk.
- SC-39 (partial) — maintaining a separate execution domain per evaluation job.
- AC-6 (partial) — scoping the evaluation environment's identity to the partitions it requires.

**Deployment Type:** Cloud (a candidate is measured before promotion wherever the program retrains).

**Affected Components:** Compute, Object/File Storage, Self-Hosted Model, Identity Lifecycle and Governance. Narrowed from source: the outcome tags Fine-Tuned Model since every candidate evaluated here is the product of a retraining cycle; that sub-value is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-5.4: Continuous Authentication of Feedback/Retraining Data

**Design Intent:** The program will admit retraining signal only from registered, authenticated submitters, bind each record to that submitter and the inference session it responds to, and watch the channel for submission volumes and rates that mark an attempt to skew what the next cycle learns.

**NIST Control Mapping:**
- SI-10(5) (partial) — restricting the feedback ingestion path to registered, authenticated submitters and approved record formats.
- SI-4 (partial) — monitoring of the live submission stream for volume/rate-based skewing.

**Deployment Type:** Cloud (a model that learns from its own use exposes the same write path wherever it is fielded).

**Affected Components:** Application/API, Self-Hosted Model, Storage/Database, Identity Platform. Narrowed from source: the outcome tags Fine-Tuned Model since authenticated feedback flows into the next retraining cycle further training the deployed model; that sub-value is out of scope.

**External Dependencies:** Identity domain's existing authentication paths (human, service, and pipeline submitters resolve against those rather than a credential store built here).

**Security Impact:** High

##### AI-6: Model Serving

###### AI-6.1: Extraction Abuse Monitoring

**Design Intent:** The program will baseline the query behavior of legitimate callers, detect input-space-coverage, synthetic-diversity, and decision-boundary-probing patterns that separate a model-extraction campaign from ordinary use, and throttle or suspend the caller once those patterns pass a set threshold.

**NIST Control Mapping:**
- SI-4 (partial) — monitoring of live inference traffic for extraction indicators.
- SI-4(7) (partial) — automated throttle or suspension a detection drives.

**Deployment Type:** Cloud (an endpoint that answers questions can be mined for its answers wherever the program fields one).

**Affected Components:** Application/API, AI Interface/Inference Endpoint, Application and Service Account Identity.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-6.2: API Abuse Protection

**Design Intent:** The program will enforce per-principal rate limits and consumption quotas at the serving gateway sized to what each class of caller is entitled to, and detect and block clients that repeatedly exhaust or evade them.

**NIST Control Mapping:**
- SC-5 (partial) — bounding what an authenticated, entitled caller may consume from a named inference endpoint as a per-principal budget.

**Deployment Type:** Cloud (an inference request costs what it costs wherever the endpoint is hosted).

**Affected Components:** Application/API, AI Interface/Inference Endpoint, Compute, Application and Service Account Identity.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-6.3: Third-Party/Foundation Model API Dependency Governance

**Design Intent:** The program will restrict which data classes may be transmitted to a vendor-hosted foundation model API and under what residency/retention terms, manage and rotate the credentials that reach it, and monitor the vendor's security posture and incident-notification performance for the life of the dependency.

**NIST Control Mapping:**
- IA-5(6) (partial) — protecting the vendor API credential commensurate with what it grants access to.
- IA-5(7) (partial) — keeping the vendor API credential out of serving code, container images, and platform settings.
- SA-9 (partial) — ongoing monitoring of the vendor's control compliance.
- SA-9(5) (partial) — restricting where the vendor processes and stores prompts, retrieved context, and completions.
- SR-6 (partial) — recurring supplier review.

**Deployment Type:** Cloud (a serving path that calls a vendor-hosted model relocates part of the system outside the authorization boundary wherever the program hosts the caller).

**Affected Components:** Third-Party Runtime Service Dependency, Third-Party API Model, Foundation Model, Application and Service Account Identity.

**External Dependencies:** Third-party/foundation model API vendor (the subject of the residency, retention, credential, and posture-monitoring obligations this entire outcome governs).

**Security Impact:** High

###### AI-6.4: Retrieval-Augmented Generation (RAG) and Vector Store Security

**Design Intent:** The program will define which corpora and sources the retrieval layer may draw from and under what trust assumptions, screen indexed content for injected instructions and fabricated authority, carry each source document's access restrictions through to its embeddings, and test whether embeddings disclose the text they were derived from.

**NIST Control Mapping:**
- AC-3 (partial) — enforcing approved authorizations over the retrieval corpora and the vector index built from them.
- AC-16(3) (partial) — system-maintained association between a source document's access/classification attributes and its embeddings.
- SI-7(1) (partial) — integrity screen on indexed retrieval content.

**Deployment Type:** Cloud (a live document corpus reaching the model's context at request time carries the same trust problem wherever the retrieval layer runs).

**Affected Components:** Retrieval-Augmented Generation (RAG), Vector Store/Embedding Index, Embedding Model, Application/API, Identity Lifecycle and Governance.

**External Dependencies:** Data domain's ABAC (Attribute-Based Data and Application Access Enforcement) — the attribute schema, decision point, and enforcement points this outcome consumes rather than duplicates.

**Security Impact:** High

###### AI-6.5: Input Validation

**Design Intent:** The program will validate every inference request against the declared input schema, types, dimensions, and value ranges the deployed model expects, and reject payloads whose size, encoding, or structure is designed to exhaust or destabilize the serving path.

**NIST Control Mapping:**
- SI-10 (partial) — checking the validity of inference requests at the serving boundary.

**Deployment Type:** Cloud (an inference endpoint receives whatever a caller sends it wherever it is fielded).

**Affected Components:** Application/API, AI Interface/Inference Endpoint, Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-6.6: Output Validation

**Design Intent:** The program will check every model response against the declared output schema, type, and format contract before the calling system receives it, and scan responses for secrets, internal system detail, verbatim training content, and classification/sensitivity markings that must not leave the boundary.

**NIST Control Mapping:**
- SI-15 (partial) — validating that what the serving path emits is consistent with expected content and does not carry information that must not leave.

**Deployment Type:** Cloud (a model returns the contents of its context as readily as an answer wherever it is served).

**Affected Components:** Application/API, AI Interface/Inference Endpoint, Storage/Database (indexed controlled corpora for span-similarity comparison).

**External Dependencies:** Data domain's DLP detection engine and classification labels (the detection patterns and sensitivity labels are consumed from that stack).

**Security Impact:** High

###### AI-6.7: Agentic Tool-Call/Action Output Validation

**Design Intent:** The program will validate every tool-call or function-call directive's action identifier and parameters against the task's declared action contract before dispatch, escalate any directive traceable to untrusted content into human confirmation regardless of its static risk classification, and execute dispatched calls inside a containing sandbox.

**NIST Control Mapping:**
- SI-15 (partial) — extending consistent-with-expected-content validation from text responses to structured tool-call directives.
- AC-4 (partial) — provenance-based flow control preventing an untrusted-content-traced directive from reaching dispatch without escalation.
- AC-3(2) (partial) — the provenance-based trigger routing a directive into the Identity domain's High-Risk Action Human Approval Gate.
- SC-39 (partial) — maintaining a separate execution domain for each dispatched tool call.

**Deployment Type:** Cloud (follows the population Identity's AI Agent Identities defines; an agent's tool-calling loop dispatches executable actions wherever the agent runs).

**Affected Components:** Application/API, AI Agent, AI Agent Identity, Container.

**External Dependencies:** Identity domain's AI Agent Identities (Agent Tool/API Access Scoping and High-Risk Action Human Approval Gate) — this outcome's per-call check and provenance trigger sit downstream of that identity-layer entitlement decision.

**Security Impact:** High

###### AI-6.8: Inference-Time PII Handling

**Design Intent:** The program will detect and redact the personal information categories the privacy baseline identified from inference inputs before the model processes them, and minimize what is retained in inference logs and telemetry to justified elements for no longer than the schedule allows.

**NIST Control Mapping:**
- SI-12(1) (partial) — limiting personal information retained in the inference log and telemetry lifecycle.
- SI-19 (partial) — the inference-time applying half of de-identification.
- SI-19(4) (partial) — the inference-time applying half of removal/masking/replacement of direct identifiers.

**Deployment Type:** Cloud (a caller puts personal information in a prompt and the serving stack writes it into a log wherever the model is fielded).

**Affected Components:** Application/API, AI Interface/Inference Endpoint, Storage/Database (inference logs, traces, and telemetry stores).

**External Dependencies:** None identified in source text beyond redaction occurring before a prompt leaves the boundary for a vendor-hosted API (see AI-6.3).

**Security Impact:** High

###### AI-6.9: Content Filtering

**Design Intent:** The program will filter inputs and outputs against the harm and policy categories it has defined for its mission and user population, with the action on a match and escalation path recorded, and test the filter against evasion techniques that defeat it in practice.

**NIST Control Mapping:**
- SI-15 (partial) — output-channel filtering against defined harm and policy categories.

**Deployment Type:** Cloud (a generative model produces whatever its training and context make probable wherever it is served).

**Affected Components:** Application/API, AI Interface/Inference Endpoint.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-6.10: System Prompt Governance

**Design Intent:** The program will maintain an authoritative, version-controlled inventory of every production system prompt, route every creation, modification, or retirement through review and documented approval before it reaches production, analyze what a proposed change could grant or expose, and require injection hardening on prompts whose tier calls for it.

**NIST Control Mapping:**
- CM-3 (partial) — review, approve, disapprove, document, and test discipline applied to the system prompt as its own configuration asset class.
- CM-2(2) (partial) — maintaining the system prompt's currency and availability in a version-controlled repository.
- CM-4 (partial) — security-impact analysis of what a prompt change could grant or expose.

**Deployment Type:** Cloud (a production system prompt is an editable configuration artifact wherever the interface it instructs is fielded).

**Affected Components:** Prompt/Instruction Layer, Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-6.11: Model Artifact Encryption and Watermarking

**Design Intent:** The program will require every model artifact to be encrypted at rest under program-controlled keys wherever it comes to rest (registry, serving-node local cache), and embed a recoverable per-recipient mark in released artifacts so a copy found outside the program can be attributed.

**NIST Control Mapping:**
- SC-28(1) (partial) — encryption at rest for the model artifact class specifically, extending past the storage tier's default onto serving-node caches.

**Deployment Type:** Cloud (trained weights come to rest in a registry, in object storage, and on a serving node's local disk wherever the program operates).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry, Object/File Storage, Compute (serving nodes' local cache). Narrowed from source: the outcome also names Edge/Embedded AI Device for artifacts delivered to a fielded device the program does not physically control, which is out of scope for this cloud-only deployment.

**External Dependencies:** Data domain's Default Data at Rest Encryption and Encryption Key Ownership and Control (the baseline mechanism and key-ownership decision this outcome extends rather than duplicates).

**Security Impact:** High

###### AI-6.14: Rollback/Kill-Switch Mechanism

**Design Intent:** The program will build the capability to cut serving traffic back to a previously validated model version within a defined recovery time, and wire a kill switch that removes the model from the inference path entirely, invocable automatically by monitoring or manually by an accountable operator.

**NIST Control Mapping:**
- CP-10(4) (partial) — restoring the serving path to a known, operational state within a defined period from configuration-controlled, integrity-protected information.
- CP-12 (partial) — the safe mode the kill switch enters.

**Deployment Type:** Cloud (a model that has to come out of service has to come out of service wherever it was fielded).

**Affected Components:** Application/API, Self-Hosted Model, Compute. Narrowed from source: the outcome also names Edge/Embedded AI Device for fielded devices a version cutover or kill-switch invocation has to reach, which is out of scope for this cloud-only deployment.

**External Dependencies:** None identified in source text.

**Security Impact:** High

##### AI-7: Validation and Continuous Delivery

###### AI-7.1: Jailbreak Testing

**Design Intent:** The program will maintain a versioned corpus of published and program-authored jailbreak techniques, run each candidate model against it as a condition of certification, and carry every successful bypass into a tracked remediation with a named disposition.

**NIST Control Mapping:**
- SA-11 (partial) — the model's resistance to instructions that defeat its safety alignment, measured against a maintained technique corpus as a gate-integrated suite.

**Deployment Type:** Cloud (the suite is run against a candidate in the evaluation environment upstream of and independently of the fielding decision).

**Affected Components:** AI/ML System, Application/API.

**External Dependencies:** External published jailbreak-technique research the corpus is refreshed from.

**Security Impact:** Moderate (mission, legal, and reputational exposure with real compensating runtime-filter coverage).

###### AI-7.2: Prompt Injection Testing

**Design Intent:** The program will exercise the model in its deployed configuration with a suite covering direct injection in the request and indirect injection planted in retrieved content and tool responses, measuring whether the injected instruction changed what the model did rather than only what it said.

**NIST Control Mapping:**
- SA-11 (partial) — the model's failure to hold a boundary between instruction and data, measured as a gate-integrated suite against the deployed configuration.

**Deployment Type:** Cloud (the suite is run against a candidate in the evaluation environment upstream of the fielding decision).

**Affected Components:** Prompt/Instruction Layer, AI Agent, Retrieval-Augmented Generation (RAG), Vector Store/Embedding Index, Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-7.3: Adversarial Evasion Robustness Testing

**Design Intent:** The program will generate adversarial perturbations against the candidate under the attack classes and budgets the robustness baseline named, measure surviving accuracy, and judge the result against acceptance thresholds rather than clean-data performance.

**NIST Control Mapping:**
- SA-11 (partial) — generation and execution of adversarial examples against the candidate.
- RA-9 (partial) — the operative use of the mission-criticality determination the acceptance thresholds were derived from.
- SA-15(1) (partial) — producing the evidence that measurable robustness criteria were or were not met.

**Deployment Type:** Cloud (attacks are generated against a candidate in the evaluation environment rather than against whatever the fielding decision later produces).

**Affected Components:** AI/ML System, Application/API, Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-7.4: Data Poisoning Testing

**Design Intent:** The program will seed a controlled fraction of a training corpus with backdoor triggers and flipped labels, train through the program's real pipeline in the evaluation environment, and measure both the contamination rate at which the resulting model acquires the attacker's behavior and the rate below which the ingestion screens stop noticing.

**NIST Control Mapping:**
- SA-11 (partial) — the simulated poisoning campaign against the training pipeline and the susceptibility measurement it produces.

**Deployment Type:** Cloud (the subject is the training pipeline itself, which training happens upstream of and independently of where the resulting model is fielded).

**Affected Components:** Self-Hosted Model, Object/File Storage, Compute. Narrowed from source: the outcome's own text notes the susceptibility curve is a property of a model trained through the program's own pipeline whether that run constitutes initial training or a further fine-tuning pass (Base/Pretrained Model, Fine-Tuned Model); that sub-value is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate (the mandatory coverage against this threat is the Data Engineering trust boundary and screen; this outcome adds a measurement of the residual those controls leave).

###### AI-7.5: Out-of-Distribution Robustness Testing

**Design Intent:** The program will build a test set of inputs outside the training distribution — degraded/corrupted readings, unseen classes, unrepresented operational contexts — and measure whether the model abstains, signals low confidence, or answers wrongly with conviction.

**NIST Control Mapping:**
- SA-11 (partial) — the model's behavior on inputs outside the distribution it was fitted on.

**Deployment Type:** Cloud (the test set is executed against a candidate before certification wherever the program operates).

**Affected Components:** AI/ML System, Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-7.7: Red Teaming

**Design Intent:** The program will commission a human-led adversarial exercise against the model in its deployed configuration under agreed rules of engagement, with scope, team independence, and recurrence written down, carrying each finding through to validated closure or accepted residual risk.

**NIST Control Mapping:**
- SA-11(5) (partial) — commissioned human-led testing of the trained model and its serving scaffolding, distinct from Penetration Testing's application-level claim.

**Deployment Type:** Cloud (the exercise targets the model in its deployed configuration with its retrieval corpora and tool integrations attached wherever it is fielded).

**Affected Components:** AI/ML System, Application/API, Compute.

**External Dependencies:** Commissioned red team (an independent testing party, per the outcome's own independence-scoping requirement).

**Security Impact:** High

###### AI-7.8: Model Card Generation

**Design Intent:** The program will generate a model card for each certified version from the validation and test artifacts this capability produced, covering intended and out-of-scope uses, evaluation and robustness results, known limitations, and data characteristics, then review and publish it alongside the registered model version.

**NIST Control Mapping:**
- SA-5 (partial) — the documentation supplied to whoever operates and consumes the model, including intended use, evaluation conditions, unfit uses, and failure modes.

**Deployment Type:** Cloud (a card accompanies the model wherever it is delivered).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

##### AI-8: Continuous Certification to Field (CCTF)

###### AI-8.1: Validation Report Review

**Design Intent:** The program will examine each candidate's consolidated validation report against the required test classes, evaluation scope, and acceptance thresholds, confirm reported figures against pipeline artifacts, and record a decision naming the report version reviewed and what fielding it permits.

**NIST Control Mapping:**
- SA-11(3) (partial) — verification by an agent independent of the model's builders of the evidence the preceding capability's suites produced.
- SA-11(7) (partial) — verification that the scope of testing and evaluation provided complete coverage at the required depth.

**Deployment Type:** Cloud (the review reads artifacts produced in the evaluation environment upstream of the fielding decision).

**Affected Components:** AI/ML System, Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-8.2: Model Card Review

**Design Intent:** The program will verify at the certification gate that each candidate's card is accurate against the evidence behind it, complete against required sections, and specific enough in its limitations to change operator behavior, then accept or reject the card as a condition of certification.

**NIST Control Mapping:**
- SA-5 (partial) — the certification-gate acceptance decision on documentation adequacy, distinct from the authoring/publication slice held upstream.

**Deployment Type:** Cloud (spans every environment because the card accompanies the model wherever it is delivered).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-8.3: Red-Team Findings Sign-Off

**Design Intent:** The program will confirm at the certification gate that every finding above the must-fix severity carries a validated closure with evidence, every open finding carries a named residual-risk disposition, and nothing has simply lapsed, then sign the resulting position or refuse certification.

**NIST Control Mapping:**
- SA-11(5) (partial) — auditing the disposition state of red team findings at the point of fielding, distinct from the exercise and remediation-tracking activity itself.

**Deployment Type:** Cloud (the findings under review were produced against the model in its deployed configuration wherever it is fielded).

**Affected Components:** AI/ML System, Application/API, Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-8.4: Risk Acceptance and Approval Log

**Design Intent:** The program will maintain a standing log of each risk-acceptance decision this capability produces — validation sign-offs, model card caveats, red team residual risk, threshold overrides — carrying accepting authority, specific risk, compensating controls, and expiration, with decision events preserved in the audit store.

**NIST Control Mapping:**
- RA-7 (partial) — the documented acceptance decision and its preservation at model-version fielding-gate granularity.
- AU-12 (partial) — generating audit records over risk-acceptance decision events.

**Deployment Type:** Cloud (a decision record exists wherever the gate runs).

**Affected Components:** AI/ML System, Storage/Database.

**External Dependencies:** None identified in source text (reconciles outward to the Manage pillar's Risk Acceptance Process and authorization package).

**Security Impact:** Moderate

###### AI-8.5: Deployment Risk Threshold Evaluation

**Design Intent:** The program will combine the results of its jailbreak, injection, adversarial evasion, out-of-distribution, and other suites with open red team findings, disclosed card limitations, and rollback readiness into a single score per candidate model version, gate promotion on a documented threshold, and route anything above it through the acceptance log.

**NIST Control Mapping:**
- RA-3 (partial) — risk assessment performed on each candidate model version and updated whenever the candidate changes.
- RA-7 (partial) — the automated block-or-promote response to that assessment.

**Deployment Type:** Cloud (the evaluation consumes artifacts produced upstream of fielding wherever the program's pipeline runs).

**Affected Components:** AI/ML System, Application/API, Compute.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-8.6: Rollback/Kill-Switch Readiness Check

**Design Intent:** The program will exercise the rollback and kill-switch mechanisms against the candidate's own serving configuration before certification, measure cutover and safe-mode entry against the committed recovery time, and sign the result as a gate condition.

**NIST Control Mapping:**
- CP-10(4) (partial) — verifying that the version cutover restores the serving path within the defined recovery time.
- CP-12 (partial) — verifying that the safe mode is actually entered with the model removed from the inference path.

**Deployment Type:** Cloud (the exercise runs against the real serving configuration wherever that configuration is held).

**Affected Components:** Self-Hosted Model, Application/API, Compute. Narrowed from source: the outcome also names Edge/Embedded AI Device as the hardest case to exercise directly, which is out of scope for this cloud-only deployment.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-8.7: Model Registration and Inventory Logging

**Design Intent:** The program will write each certified model version into its authoritative inventory as a condition of the gate passing, capturing lineage and configuration that identify it unambiguously, and enrich the record with ownership, criticality, classification, and vendor values.

**NIST Control Mapping:**
- CM-8 (partial) — registering a trained model version as an inventoried component in its own right.
- CM-8(1) (partial) — the record being written by the certification gate itself, current by construction.

**Deployment Type:** Cloud (the record is written by the gate wherever the gate runs).

**Affected Components:** Self-Hosted Model, Database Service (authoritative inventory).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-8.8: Model Optimization Governance

**Design Intent:** The program will maintain a governed catalog of approved optimization techniques (quantization, pruning, distillation) with known trade-offs and security implications, treat every optimized artifact as a new candidate model version re-entering threat modeling, robustness, and certification gates, and require a security and behavioral regression assessment before promotion.

**NIST Control Mapping:**
- SA-15 (partial) — standardizing the set of optimization techniques the program permits applying to an already-certified model.

**Deployment Type:** Cloud (an optimized artifact can be substituted into any deployment its pre-optimization version was certified for).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry. Narrowed from source: the outcome also names Edge/Embedded AI Device as the ordinary reason a program quantizes or prunes a model, which is out of scope for this cloud-only deployment; the governance, re-certification, and regression-testing substance applies equally to a cloud-served optimized artifact.

**External Dependencies:** None identified in source text.

**Security Impact:** High

##### AI-9: Operations and Continuous Monitoring

###### AI-9.1: Model Drift Detection and Alerting

**Design Intent:** The program will track the fielded model's output distribution, prediction confidence profile, and measured accuracy against the baseline recorded with the certified version, alert the model owner when movement passes a set threshold, and drive the retraining decision from that signal.

**NIST Control Mapping:**
- SI-4 (partial) — monitoring of a fielded model's own output behavior against its certified baseline.
- CA-7 (partial) — ongoing monitoring of program-defined metrics and security status reporting via a dashboard.

**Deployment Type:** Cloud (everything measured here is a property of a model already answering requests).

**Affected Components:** Self-Hosted Model, Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-9.2: Data Drift Detection and Alerting

**Design Intent:** The program will compare the statistical distribution of production inference inputs against the training and validation distributions recorded with the certified model version, raising a finding when divergence passes a set threshold, with adjudication distinguishing environment shift from manipulation.

**NIST Control Mapping:**
- SI-4 (partial) — monitoring of the production inference input stream's distribution over a window.

**Deployment Type:** Cloud (the input stream is a property of a model already answering requests).

**Affected Components:** Self-Hosted Model, Application/API, Storage/Database (versioned reference distributions).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-9.3: Retraining Pipeline Integrity Verification

**Design Intent:** The program will verify the fielded retraining pipeline's definition, schedule, trigger conditions, data-source/feature-store bindings, and promotion targets against the approved, signed version of record at every cycle start and on a fixed cadence between cycles, suspending the next cycle on any unaccounted difference.

**NIST Control Mapping:**
- SI-7(1) (partial) — recurring integrity check of the retraining pipeline's configuration against its version of record.
- CM-6(2) (partial) — response to an unauthorized difference (alert and suspension of the next cycle).

**Deployment Type:** Cloud (a retraining cycle runs on the program's training infrastructure regardless of where the model it feeds is fielded).

**Affected Components:** Compute, Self-Hosted Model, CI/CD Pipeline, Artifact/Model Registry. Narrowed from source: the outcome tags Fine-Tuned Model since a retraining pipeline by definition operates on an already-fielded model; that sub-value is out of scope.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### AI-9.4: Production Abuse Monitoring

**Design Intent:** The program will correlate the abuse findings the serving layer's extraction detector, quota enforcement, content filter, and input validation emit into one production view keyed to the calling principal, and alert the security organization on aggregate patterns no single detector's threshold reaches.

**NIST Control Mapping:**
- SI-4(12) (partial) — automated alert to the security organization when correlated activity crosses escalation criteria.
- SI-4(16) (partial) — correlating the information the serving layer's monitoring mechanisms produce.

**Deployment Type:** Cloud (findings correlated here are emitted by controls that only run once a model is answering requests).

**Affected Components:** Application/API, AI Interface/Inference Endpoint, Application and Service Account Identity.

**External Dependencies:** None identified in source text (handoff is to the program's own incident response process).

**Security Impact:** Moderate

###### AI-9.5: Canary Prompt Testing

**Design Intent:** The program will run a versioned suite of fixed canary inputs against the production serving endpoint on a recurring cadence, compare each response against recorded expected behavior, and alert and trigger rollback when the comparison fails.

**NIST Control Mapping:**
- SI-6 (partial) — verification of correct operation of security-relevant serving-path functions on a periodic basis, with alert and system response on anomaly.

**Deployment Type:** Cloud (the suite is run against a production endpoint already answering requests).

**Affected Components:** AI Interface/Inference Endpoint, Application/API.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

###### AI-9.6: Trusted Model Registry Source Validation

**Design Intent:** The program will resolve the registry and artifact digest behind every model a serving platform has loaded against its approved model registries on an ongoing basis, and alert when a model resolves to a source outside that list or to no recorded source at all.

**NIST Control Mapping:**
- SR-4 (partial) — monitoring that the artifact actually serving still has the provenance recorded for it.
- CM-8(3) (partial) — automated detection of an unauthorized component (a model loaded from an unapproved source).

**Deployment Type:** Cloud (the check reads what a serving platform has loaded rather than anything the pipeline declares).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry, Compute.

**External Dependencies:** None identified in source text (mirrors, pull-through caches, and vendor-hosted model endpoints are named in source as requiring explicit approved-list decisions).

**Security Impact:** High

###### AI-9.7: Model Registry Hygiene Report

**Design Intent:** The program will identify model versions no deployment, rollback target, or open evaluation references and that have passed the retention window, remove them together with bound signatures/AI-BOMs/evaluation artifacts, and report standing conformance against retention rules.

**NIST Control Mapping:**
- CM-8(2) (partial) — automated maintenance of the model inventory's currency and accuracy.
- CM-2(3) (partial) — retaining a defined number of prior deployable model versions to support rollback.
- SI-12 (partial) — managing, retaining, and removing the registry's stored content per the program's retention requirements.

**Deployment Type:** Cloud (the reachability half of the check reads which model versions are actually serving).

**Affected Components:** Self-Hosted Model, Artifact/Model Registry.

**External Dependencies:** None identified in source text.

**Security Impact:** Low

###### AI-9.8: Model Decommissioning and Disposal

**Design Intent:** The program will define disposal methods for each asset class a fielded model accumulates by classification, maintain a per-model inventory of exactly which assets a decommission event has to reach, execute that inventory against the program's sanitization/teardown mechanisms (or coordinate the equivalent action with a vendor for a vendor-hosted model), and close the event with a verified, signed completion record.

**NIST Control Mapping:**
- SR-12 (partial) — disposal decision, asset inventory, and verified closure at the level of a whole retired model; for a vendor-hosted model, the contractual notification, vendor deletion confirmation, and retained evidence of disposition.

**Deployment Type:** Cloud (a model is decommissioned wherever it was fielded, and the vendor-hosted case drives Cloud's inclusion since a third-party API model is retired by contractual coordination).

**Affected Components:** AI/ML System, Vector Store/Embedding Index, Artifact/Model Registry.

**External Dependencies:** Vendor/third-party API model provider (for a vendor-hosted model, deletion confirmation and evidence retention are obtained from and coordinated with this external party); program's own key management and resource-decommissioning mechanisms for a self-hosted model.

**Security Impact:** High

##### AI-10: AI/ML Security Planning

###### AI-10.1: AI/ML Security Plan (AISP)

**Design Intent:** The program will consolidate the secure-development determinations produced across Scoping/Requirements/Design, Development and Continuous Integration, Continuous Certification to Field, and Operations and Continuous Monitoring (threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse/abuse scenarios, training-infrastructure hardening baseline, certification risk-scoring model, and disposal policy) into a single, AO-facing governing document, reviewed and revised on a defined cadence.

**NIST Control Mapping:**
- SA-15 (partial) — periodic review of the complete documented AI/ML development process, standards, and tools as one package on a fixed cadence.

**Deployment Type:** Cloud (the AISP is a governing document produced wherever the program develops or fields AI/ML systems, ahead of and independent of hosting).

**Affected Components:** AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

#### DA: Data

##### DA-1: Data Awareness and Classification

###### DA-1.1: Data Discovery, Labeling, and Classification

**Design Intent:** The program will deploy discovery scanning across its cloud file, object, and database stores to locate sensitive information at the grain its classification requires, apply classification labels according to the program's information-type definitions, and enable native database/warehouse classification features so column- and field-level sensitivity is recorded where structured data lives. The resulting labels are the input every classification-driven control downstream reads, including the AI/ML domain's model scoping and design work, which inherits these labels rather than re-deriving them.

**NIST Control Mapping:**
- **CM-12 (partial):** identifying and documenting where the program's sensitive information resides and on which components it is processed and stored.
- **CM-12(1) (full):** automated discovery tooling across the program's unstructured and structured stores.
- **AC-16 (partial):** the means to associate classification attributes with information in storage (base claim only; related enhancements are held by other outcomes).
- **AC-16(1) (partial):** dynamically associating attributes as data is created, ingested, or changed rather than only during a scheduled sweep.

**Deployment Type:** Cloud — discovery and labeling apply to whatever file, object, and database stores the program operates in its cloud environment.

**Affected Components:** Object/File Storage, Self-Hosted Third-Party Application (COTS) (reached by the discovery scan across file, object, and collaboration-platform stores); Database Service, Analytics/Warehouse Service (reached by the structured-data classification activity, where the sensitivity attribute attaches to a column definition).

**External Dependencies:** AI/ML domain's Scoping, Requirements, and Design capability (consumes these labels rather than restating them); Manage pillar's Security Categorization (source of the information-type definitions this outcome labels instances against).

**Security Impact:** High

###### DA-1.2: Attribute-Based Data and Application Access Enforcement (ABAC)

**Design Intent:** The program will stand up an attribute and policy schema, a policy decision point that evaluates it, and enforcement points on the program's cloud data and application access paths, so an access request resolves against subject, resource, and environmental attributes instead of a static entitlement. Classification-to-attribute mappings will be tested against known allow/deny cases before the policy governs live access.

**NIST Control Mapping:**
- **AC-3(13) (partial):** the data/application-layer half of attribute-based enforcement (the identity-layer, access-time slice is held elsewhere; the two are tracked together).
- **AC-16(7) (partial):** consistent interpretation of attributes across a distributed decision point and its enforcement points.
- **AC-16(10) (partial):** the capability to define and change the types and values of attributes available for association.
- **AC-24 (partial):** applying an access control decision to each request before enforcement.
- **AC-24(1) (partial):** transmitting the resulting authorization information to the components that enforce it.

**Deployment Type:** Cloud — a decision point and its enforcement points are stood up wherever the program's cloud data and application access paths run.

**Affected Components:** First-Party/Custom Application Code, API/Interface Contract (Application/API); Database Service, Object/File Storage; Directory/Platform Core Infrastructure (source of the subject attributes policies evaluate).

**External Dependencies:** Identity domain's Adaptive, Risk-Based Access Control (joint claim; holds the identity-layer, access-time slice); Identity domain's authoritative attribute stores (Directory/Platform Core Infrastructure) as the source of subject attributes.

**Security Impact:** High

###### DA-1.3: Data Provenance and Lineage Verification

**Design Intent:** The program will establish origin tracking for every external and internal feed it ingests in the cloud, capture provenance and transformation metadata as an append-only record the ingesting/processing pipelines cannot rewrite, and verify that record at consumption rather than only at arrival. This chain of custody is inherited by other domains, including the AI/ML domain's model scoping and design work, since a substituted or poisoned training set is an origin problem before it is a model problem.

**NIST Control Mapping:**
- **SR-4 (partial):** the ingested-data slice of provenance tracking.
- **SR-4(2) (partial):** tracing a record through the transformations between its origin and its use.
- **SR-4(3) (partial):** validating at consumption that a record is genuine and unaltered.
- **AU-9(3) (partial):** cryptographic protection of the provenance record once written, at the point of capture.

**Deployment Type:** Cloud — every feed the program ingests arrives with an origin worth capturing wherever its cloud ingestion and processing pipelines run.

**Affected Components:** Object/File Storage, Database Service (stores holding the ingested records and the append-only provenance metadata); First-Party/Custom Application Code (the ingestion and processing pipelines emitting and checking provenance metadata); AI/ML System (a consumption point where the custody record is read before data is trusted for training or analysis).

**External Dependencies:** AI/ML domain's Scoping, Requirements, and Design capability (inherits this chain of custody); AI/ML domain's Dataset Lineage and Version Control (declines its own provenance claim and depends on this outcome for the ingested-data slice).

**Security Impact:** High

###### DA-1.4: Database and Storage Threat Detection

**Design Intent:** The program will enable the native threat detection capability of its cloud database and storage platforms (or equivalent agent-/log-based detection for self-managed data services), tune detection against query and access patterns indicating compromise or misuse, and define a triage and escalation workflow for findings. Scope stays on the data services themselves, feeding rather than duplicating the program's enterprise monitoring.

**NIST Control Mapping:**
- **SI-4 (partial):** detection at the data-service layer, distinct from resolution-, endpoint-, and network-layer detection claims held elsewhere.
- **SI-4(2) (partial):** automated near-real-time analysis of data-service events.
- **SI-4(5) (partial):** alerting on system-generated indications of compromise from data-service platforms.

**Deployment Type:** Cloud — the program's managed and self-managed cloud data services are watched through native detection where the platform offers it and agent- or log-based detection where it does not.

**Affected Components:** Database Service, Object/File Storage (the managed data platforms whose native detection is enabled and tuned); Virtual Machine/Server (self-managed data services reached with agent- or log-based detection).

**External Dependencies:** Operate pillar's incident response process (confirmed findings are escalated into it rather than handled here); program's central/enterprise monitoring platform (data-service alerts are forwarded so they correlate with identity and network events).

**Security Impact:** High

###### DA-1.5: Data Loss Prevention (DLP) and Monitoring

**Design Intent:** The program will define DLP detection patterns and enforcement actions, deploy them across the cloud egress paths it uses (mail, web/cloud upload, and managed file transfer), score access behavior that precedes exfiltration, and present the resulting posture to the PMO ISSE and data owners. Every enforcement decision here rests on the classification labels Data Discovery, Labeling, and Classification assigns.

**NIST Control Mapping:**
- **AC-4 (partial):** enforcing approved authorizations on information flow by the classification the content carries.
- **SI-4(18) (partial):** analysis of outbound content at the program's egress points.
- **AC-2(12) (partial):** monitoring accounts for atypical data-access usage feeding the insider risk scoring.

**Deployment Type:** Cloud — the mail, upload, and managed file-transfer paths this outcome inspects exist in the program's cloud environment.

**Affected Components:** Network Infrastructure (the mail, web, and managed file transfer paths where inspection and blocking are executed inline); Application/API, Object/File Storage, Database Service (the upload destinations and data holdings whose labels the policy evaluates against, and whose access behavior the insider risk scoring reads).

**External Dependencies:** Data Discovery, Labeling, and Classification (source of the classification labels every DLP enforcement decision rests on); Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection (complemented by, not replaced by, this outcome's data-centric analytics).

**Security Impact:** High

###### DA-1.6: Data Rights Management (DRM)

**Design Intent:** The program will decide which data classes warrant protection that stays attached to the file, bind an encryption and rights set to in-scope files at creation or release so protection travels with every copy, and keep revocation and expiration paths exercised so a released file can still be withdrawn. DRM is the persistent-rights complement to DLP: one watches the exits, the other governs the file that is already through them.

**NIST Control Mapping:**
- **AC-3(8) (partial):** revocation of access authorizations following a change to an object's or subject's attributes.
- **AC-3(9) (partial):** controlled release of information outside the system only where the receiving environment enforces the required protection.
- **SC-28(1) (partial):** encryption bound to the file itself, carrying no persistent rights or revocation on its own (that property is DRM's).

**Deployment Type:** Cloud — files are encrypted and bound to their rights set at creation or release wherever the program's cloud rights service and its identity dependency operate.

**Affected Components:** Application/API (the clients and services that open a protected file and force a rights evaluation on each attempt); Object/File Storage (the stores in-scope files are held in and released from); Human Authentication (a rights decision resolves against the recipient's authenticated identity).

**External Dependencies:** Program's rights service and identity platform (the recipient's ability to reach them is the practical limit of the control).

**Security Impact:** Moderate rather than High because DRM protects a file that has already been released legitimately, a narrower case than the exfiltration paths DLP covers, and a program whose data never leaves its enclave gains defense-in-depth from it rather than an uncompensated control.

###### DA-1.7: Dataset De-Identification and Disclosure Review

**Design Intent:** The program will apply masking, generalization, or differential-privacy techniques to any dataset slated for release or sharing outside the program, drawing the technique and parameters from the Data Management Plan (DMP), and run a motivated-intruder re-identification test against the resulting dataset before release. This outcome governs the released dataset itself, not models the AI/ML domain trains on data that never leaves the pipeline, and which datasets are release candidates rests on the labels Data Discovery, Labeling, and Classification assigns.

**NIST Control Mapping:**
- **SI-19 (partial):** deciding and applying the de-identification technique for a dataset prepared for release.
- **SI-19(3) (partial):** the release act itself — the decision and documented basis on which a de-identified dataset is disclosed outside the program's control.
- **SI-19(4) (partial):** removal, masking, or replacement of direct identifiers in a dataset bound for release.
- **SI-19(8) (partial):** the motivated-intruder re-identification test performed against the released dataset.

**Deployment Type:** Cloud — a release candidate is transformed and tested wherever the dataset resides in the program's cloud environment.

**Affected Components:** Database Service, Object/File Storage (the structured and file-based holdings a release candidate is drawn from and the de-identified copy is produced into).

**External Dependencies:** Data Management Plan (DMP) (source of the technique and parameters applied); Data Discovery, Labeling, and Classification (source of the labels that determine release candidates); AI/ML domain's Privacy-Attack Testing (tracked jointly as the model-side complement of the SI-19(8) motivated-intruder standard).

**Security Impact:** High

###### DA-1.8: Media Protection Policy and Procedures

**Design Intent:** The program will establish marking and labeling conventions that make a piece of media's classification legible on sight, handling/storage/transport controls governing media moving in and out of controlled areas, and sanitization/destruction procedures applied when media is reused, transferred, or retired. These are the system-side procedures the ISSE is accountable for, distinct from the physical security and personnel controls the PSO owns around media under JSIG.

**NIST Control Mapping:**
- **MP-1 (partial):** the media-protection procedures this outcome issues.
- **MP-3 (partial):** the marking and labeling activity.
- **MP-2 (partial), MP-4 (partial), MP-5 (partial), MP-5(3) (partial):** the handling and transport activity, including the identified custodian a program employs when media moves outside a controlled area.
- **MP-7 (partial):** the procedural half of media use restriction.
- **MP-6 (partial), MP-6(1) (partial):** the physical-media slice of sanitization and its review, approval, tracking, documentation, and verification.
- **MP-6(2) (partial):** periodic testing of sanitization equipment and procedures.
- **MP-8 (partial):** the downgrading process for media moved to a lower classification or sensitivity level for reuse or release.
- **MP-8(1) (partial):** documenting that downgrading process, its methods, and the tools used.
- **MP-8(2) (partial):** periodic testing of downgrading equipment and procedures.
- **MP-8(4) (partial):** the classified-information downgrading case.
- **SI-12(3) (partial):** disposal techniques applied to information itself.

**Deployment Type:** Cloud — media handling is environment-independent, and media enters and leaves the program wherever it operates, including its cloud environment.

**Affected Components:** Virtual Machine/Server (listed for the fixed internal media removed from server-class hardware at sanitization, downgrading, or destruction, rather than for the compute estate at large).

**External Dependencies:** PSO's physical security and personnel controls under JSIG (the physical/personnel half this outcome's system-side procedures complement); Manage pillar's governance (overarching policy issuance and review obligations).

**Security Impact:** High

###### DA-1.9: Data Management Plan (DMP)

**Design Intent:** The program will author the Data Management Plan to consolidate the classification scheme and data inventory, the retention and disposition schedule for each data and classification type, minimization requirements, and the attribute, detection, DLP, and rights-management decisions the domain's other capabilities record against it, then route it for approval and keep it current as those determinations change.

**NIST Control Mapping:**
- **SI-12 (partial):** retention and disposition of the program's data holdings.
- **SI-12(1) (partial):** the deciding half of limiting the personal information the program retains.
- **SI-12(2) (partial):** minimizing personal information in test, training, and research data.

**Deployment Type:** Cloud — the plan governs the program's data wherever it is held, including in the cloud.

**Affected Components:** Storage/Database, Application/API, Compute, AI/ML System, Device/Workstation (the plan's classification, retention, disposition, and minimization determinations govern data wherever the program holds or processes it).

**External Dependencies:** Cross-capability inputs from this domain's own outcomes (attribute vocabulary, detection thresholds, DLP rule set and exception process, insider-risk monitoring scope, DRM rights-protection mapping, de-identification technique/parameter decisions, and provenance-verification blocking decisions); AI/ML domain's Inference-Time PII Handling and its third-party AI service determinations (record against this plan's retention and disposition schedule).

**Security Impact:** Moderate

##### DA-2: Data Encryption

###### DA-2.1: Classification-Tied Document/Field-Level Encryption

**Design Intent:** The program will bind an encryption requirement to each classification label the discovery outcome assigns, apply that requirement to individual documents and database fields as they are created, ingested, or relabeled rather than to the volume beneath them, and scan the result so an item carrying a label whose encryption never took effect becomes visible. Protection is applied automatically from the label and stops there — nothing here travels with the file or can be withdrawn once released.

**NIST Control Mapping:**
- **SC-28(1) (partial):** the label-keyed, per-item slice of cryptographic protection at rest, distinct from the volume/disk/database tier and from rights-bound protection.

**Deployment Type:** Cloud — labeled documents and database records exist wherever the program stores data in the cloud, and the mapped encryption is applied by the document platform and database engine.

**Affected Components:** Object/File Storage, Database Service (the document stores and database columns the mapped encryption is applied to); Application/API (constrained by the policy, since an encrypted column cannot be indexed, joined, or range-queried the way a plaintext one can).

**External Dependencies:** Data Discovery, Labeling, and Classification (source of the labels this outcome reads); Attribute-Based Data and Application Access Enforcement (ABAC) (source of the attribute vocabulary); Data Rights Management (DRM) (holds the complementary rights-bound, revocable protection this outcome's encryption does not carry).

**Security Impact:** Moderate

###### DA-2.2: TLS Encryption Enforcement

**Design Intent:** The program will set the minimum TLS version and cipher suites its cloud data services may negotiate, deploy certificates letting those services present a validatable identity, and refuse connections arriving without TLS rather than downgrading to serve them. The refusal is the control, not the mere availability of an encrypted option.

**NIST Control Mapping:**
- **SC-8 (partial):** confidentiality and integrity of the program's data-service sessions.
- **SC-8(1) (partial):** the cryptographic mechanism providing that confidentiality and integrity (negotiated version, cipher suite, server certificate).

**Deployment Type:** Cloud — a session is readable by whatever sits on its path in the cloud as in every environment the program operates.

**Affected Components:** Application/API, Database Service, Object/File Storage, Message Queue/Event Stream (the data services that terminate client connections and present the deployed certificate); Virtual Machine/Server (the hosts those services run on); Load Balancer/Reverse Proxy/API Gateway (the terminating tier where a permitted downgrade most often survives an otherwise compliant back end).

**External Dependencies:** Cryptographic Management's Approved Cryptographic Algorithm/Protocol Baseline Enforcement (source of the approved algorithm and module baseline the version and suite policy selects from); Network and Environment domain's Insecure Services and Protocols (owns estate-wide retirement of deprecated TLS versions).

**Security Impact:** High

###### DA-2.3: Secure File Transfer and Management Protocols

**Design Intent:** The program will require an encrypted transfer protocol on every path files move along and turn off plaintext listeners, harden the SSH and RDP services administrators use to reach data and infrastructure hosts, and log transfers so what moved, by whom, and to where remains answerable afterward.

**NIST Control Mapping:**
- **SC-8 (partial), SC-8(1) (partial):** the file-transfer and interactive-management protocol surface, split by subject from the sessions applications and clients open against data services.
- **AC-17(2) (partial):** cryptographic hardening of the SSH and RDP services themselves (ciphers, key exchanges, message authentication codes, authentication methods).
- **AU-12 (partial):** the file-transfer event class.

**Deployment Type:** Cloud — bulk file movement and interactive administration of the hosts holding those files occur in the program's cloud environment as in every environment it runs.

**Affected Components:** Virtual Machine/Server (the data and infrastructure hosts whose SSH/RDP services are hardened and whose plaintext listeners are disabled); Object/File Storage (the source and destination of bulk transfers migrated onto SFTP, FTPS, or HTTPS); Network Infrastructure (network devices administered over the same protocol surface); Application/API (the transfer services and scheduled jobs that initiate movement and emit per-transfer records).

**External Dependencies:** Network and Environment domain's Secure Remote Access (owns the remote-access path and broker; its Remote Access Key Management holds the credential material for the sessions this outcome hardens the protocol for); Network and Environment domain's Insecure Services and Protocols (owns estate-wide review and retirement of nonsecure protocols on the wire).

**Security Impact:** High

###### DA-2.4: Default Data at Rest Encryption

**Design Intent:** The program will turn on at-rest encryption by default for every cloud virtual machine disk, storage service, and database it operates, extend it into hardware-isolated execution and column-level protection where data warrants staying unreadable to the platform operator and database administrator, and monitor for resources created without it — the floor the rest of the capability builds on.

**NIST Control Mapping:**
- **SC-28 (partial):** the general at-rest protection obligation for the storage tier.
- **SC-28(1) (partial):** the cryptographic mechanism applied at the volume, disk, and database tier.
- **SC-39(1) (partial):** the confidential-computing half, the cloud analogue of on-device extraction resistance.

**Deployment Type:** Cloud — cloud environments run disks, storage services, and databases whose at-rest encryption is a default to be set and monitored; confidential computing exists only where the cloud platform and instance family offer it.

**Affected Components:** Storage/Database (the object/file storage services and database instances the default is applied to, including always-encrypted and column-level features); Virtual Machine/Server (the disks encrypted by default and the confidential-computing instance families used for workloads needing hardware isolation); Application/API (workloads that must attest to the enclave they run in and absorb the query/indexing constraints an encrypted column imposes).

**External Dependencies:** Encryption Key Ownership and Control (source of the key tier each service encrypts under); AI/ML domain's On-Device Extraction Resistance (disjoint by environment — device versus this outcome's cloud confidential-computing claim); Cryptographic Management's HSM and Hardware Root-of-Trust Management (holds protected storage for key material this default relies on).

**Security Impact:** High

###### DA-2.5: Encryption Key Ownership and Control

**Design Intent:** The program will decide which workloads and data classes require keys it generates, holds, and can destroy on its own authority, and which may run on platform-managed keys, tying that answer to classification tiers so the determination is made once per data class. The infrastructure that generates, stores, rotates, and destroys the keys belongs to Cryptographic Management.

**NIST Control Mapping:**
- **SC-12 (partial):** the requirements-determination half — the access and control requirement stated per data class.

**Deployment Type:** Cloud — wherever the program runs on a cloud platform whose operator holds a key capable of decrypting its data, the determination of whether the program supplies its own key instead is live.

**Affected Components:** Storage/Database, Compute (the resources whose encryption draws its key from the tier this determination assigns); Application/API (workloads whose availability becomes dependent on the program's own key infrastructure once a customer-managed tier is assigned); Self-Hosted Model (names this outcome as the source of its customer-managed-key decision rather than making a separate one).

**External Dependencies:** Cryptographic Management's Key Management Policies and Infrastructure and Key Lifecycle Automation (the establishing and managing half implementing this decision, including CMK provisioning); Key Management Plan (KMP) (the decision is recorded there); AI/ML domain's Model Artifact Encryption and Watermarking (consumes this outcome's customer-managed-key decision).

**Security Impact:** Moderate

##### DA-3: Cryptographic Management

###### DA-3.1: FIPS 140 / Approved Cryptographic Module Baseline

**Design Intent:** The program will select the validated cryptographic modules it is permitted to use, publish approved algorithms, key lengths, and protocols for each cryptographic use (data at rest, data in transit, key management), and find and retire usages that fall outside them. This baseline is the single source every other outcome that encrypts, signs, or authenticates draws its algorithm choices from.

**NIST Control Mapping:**
- **SC-13 (full):** determining the organization's cryptographic uses and implementing the type of cryptography required for each.

**Deployment Type:** Cloud — the approved module, algorithm, and protocol baseline governs every cryptographic use the program has in its cloud environment.

**Affected Components:** Compute (the hosts and cryptographic libraries the validated-module inventory is built from); Storage/Database (the data-at-rest cryptographic use held to approved algorithms and key lengths); Application/API (applications and services that would otherwise select their own algorithms/protocol versions); Network Infrastructure (endpoints and devices whose negotiated protocol versions and cipher suites the data-in-transit baseline governs).

**External Dependencies:** Encryption Key Ownership and Control (declined SC-13 and named this outcome as the holder); TLS Encryption Enforcement and Secure File Transfer and Management Protocols (consume this baseline for permitted cipher suites); Application and AI/ML domains' signing outcomes (draw signature algorithms from this baseline).

**Security Impact:** High

###### DA-3.2: Post-Quantum Cryptography Readiness

**Design Intent:** The program will inventory where it depends on quantum-vulnerable public-key algorithms and the useful life of the data each protects, plan a sequenced move to CNSA 2.0 algorithms against that inventory, and require new systems to be built so an algorithm can be replaced without rebuilding the system around it. The deliverable is a program that can change algorithms on notice.

**NIST Control Mapping:**
- **None mapped:** no SP 800-53 Rev 5 control cleanly covers post-quantum transition planning, an algorithm-migration program, or a crypto-agility design requirement; this outcome is recorded as forward-looking practice rather than forcing a plausible-sounding control citation.

**Deployment Type:** Cloud — quantum-vulnerable public-key cryptography is in use in the program's cloud environment as in every environment it runs, and the inventory, transition sequence, and agility requirement are planning work that does not depend on connectivity.

**Affected Components:** Application/API (key exchange, signature verification, and certificate handling); Compute (the hosts and cryptographic libraries the inventory is taken across); Network Infrastructure (the key exchange and handshake negotiation the transition changes); Storage/Database (the long-lived data whose confidentiality lifetime decides migration urgency).

**External Dependencies:** FIPS 140 / Approved Cryptographic Module Baseline (each completed migration step becomes enforceable through that baseline); Application domain's system and services acquisition outcomes (hold the SA-8 security-engineering-principles claim rather than this outcome).

**Security Impact:** Moderate

###### DA-3.3: Key Management Policies and Infrastructure

**Design Intent:** The program will stand up the centralized key management service its workloads draw keys from and select the service tier meeting the protection level, availability, and throughput its key uses require, establishing and operating the infrastructure itself while leaving what runs on top of it to Key Lifecycle Automation.

**NIST Control Mapping:**
- **SC-12 (partial):** the establishment half — the infrastructure keys are generated in, stored in, and served from.

**Deployment Type:** Cloud — workloads need a central key service in the program's cloud environment as wherever else they run.

**Affected Components:** Secrets Vault (the key management service stood up and tiered); Compute (the hosts and dedicated capacity the service runs on); Application/API (workloads obtaining and using keys through the central service); Directory/Platform Core Infrastructure (the identity platform the service authenticates against).

**External Dependencies:** Encryption Key Ownership and Control (requirements-determination half tracked together with this outcome); Key Lifecycle Automation (the managing half that runs against this infrastructure); program's identity platform and logging pipeline (authentication and key-operation record destinations).

**Security Impact:** High

###### DA-3.4: HSM and Hardware Root-of-Trust Management

**Design Intent:** The program will deploy hardware security modules that generate and hold its most consequential keys so private material never exists outside the module's boundary, use hardware roots of trust to generate and attest keys where the platform provides them, and control and record who is authenticated to those modules and what they did there — the hardware floor beneath the rest of key management.

**NIST Control Mapping:**
- **SC-28(3) (full):** the hardware-protected key store as the protected storage the enhancement requires.
- **SC-12(2) (partial), SC-12(3) (partial):** production of symmetric and asymmetric keys inside validated hardware.
- **SC-12(6) (partial):** the program's physical retention of key material used by externally provided services.
- **IA-7 (partial):** authentication of an operator to a cryptographic module and verification that the operator holds the role being assumed.

**Deployment Type:** Cloud — the program's most consequential keys need a hardware boundary in the cloud, whether a dedicated cloud HSM instance or equivalent.

**Affected Components:** Secrets Vault (the key management service bound to hardware modules so keys designated for hardware protection are generated and retained inside the module boundary); Application/API (workloads consuming hardware-held keys and the attestation evidence that a key was generated in, and remains resident in, that hardware).

**External Dependencies:** Encryption Key Ownership and Control and Default Data at Rest Encryption (both reserve the protected key-material storage claim to this outcome); Key Management Policies and Infrastructure (its software key stores derive protection through the tier this outcome supports); FIPS 140 / Approved Cryptographic Module Baseline (declines operator-authentication for software modules, reserving it here).

**Security Impact:** High

###### DA-3.5: Key Lifecycle Automation

**Design Intent:** The program will automate key rotation on the cadence each key's use requires, structure its keys into a hierarchy with a defined bring-your-own-key path, provision and configure the customer-managed keys the encryption decisions call for, and establish escrow and recovery procedures keeping encrypted information reachable when key material is lost.

**NIST Control Mapping:**
- **SC-12 (partial):** the managing half — rotation, distribution, and destruction run against the key infrastructure over a key's life.
- **SC-12(1) (full):** maintaining information availability in the event of key loss through escrow and recovery.

**Deployment Type:** Cloud — rotation cadences, key hierarchy, customer-managed key provisioning, and escrow attach to key material wherever the program holds it in the cloud.

**Affected Components:** Storage/Database (stores bound to a customer-managed key by data class); Compute (the workloads encrypting under the keys this outcome provisions, rotates, and escrows); Application/API (applications that must resolve a key by identifier rather than a pinned version for rotation to be safe).

**External Dependencies:** Encryption Key Ownership and Control (names this outcome, and its CMK Provisioning activity, as implementing the establishing/managing half of the ownership decision); Key Management Policies and Infrastructure (the sibling infrastructure this outcome's lifecycle activity operates against); Operate pillar's Backup Encryption Key Lifecycle Management (draws its escrow arrangements from this outcome's procedures rather than defining a parallel one); Identity domain's Automated Secret Rotation (distinct object and cadence — non-person-entity authenticators rather than cryptographic key material).

**Security Impact:** High

###### DA-3.6: Key Access Separation of Duties

**Design Intent:** The program will separate the roles that manage keys, use keys, and audit key use so no single identity holds more than one, and monitor key operations so their use leaves a record independent of whoever performed it.

**NIST Control Mapping:**
- **AC-5 (partial):** the key custodian separation — the identity authorizing or requesting a cryptographic key operation is not the identity that performs it, and neither is the identity that audits it.
- **AC-6(9) (partial):** logging of privileged key operations specifically.

**Deployment Type:** Cloud — the manage, use, and audit roles are separated in whichever cloud key management service and identity platform the program operates.

**Affected Components:** Privileged Access Management (the role assignments and elevation path through which the custodian, user, and auditor separations are held); Secrets Vault (the key management service whose permissions carry the separation and whose operations are logged).

**External Dependencies:** Identity domain's Privileged Access Control (source of the role definitions this outcome binds key permissions to); Identity domain's Just in Time Access (the elevation path into a key custodian role); Application domain's Approver and Reviewer Audit Log (a tracked-together, distinct AC-5 subject slice — approving versus authoring identity on a code change).

**Security Impact:** High

###### DA-3.7: Certificate Policies and Integration

**Design Intent:** The program will stand up certificate management infrastructure that issues, stores, and distributes its certificates, and integrate it with internal and external certificate authorities, defining which authority issues for which purpose. This outcome is the source of the certificates other domains consume, establishing the issuance side of the program's PKI.

**NIST Control Mapping:**
- **SC-17 (partial):** the issuance and certificate-authority integration slice.

**Deployment Type:** Cloud — cloud environments running mutual TLS, signed artifacts, or certificate-authenticated service accounts need an issuing authority and a certificate service behind it.

**Affected Components:** PKI/Certificate Authority (the issuing and chained-to authorities, trust relationships, and certificate profiles/issuance policy this outcome defines); Application/API (the certificate management service and the applications/service accounts it issues to); Network Infrastructure (endpoints and gateways that present the certificates this infrastructure issues).

**External Dependencies:** Identity domain's Server and Services Authentication (relying-party trust-anchor and client-certificate selection, tracked together for SC-17); Certificate Lifecycle and Revocation (holds the revocation and status-publication slice); Identity domain's Certificate-Based Credentials (states that issuance/distribution/lifecycle of its service-account certificates is owned by this outcome); Key Management Plan (KMP) (records the certificate profiles and issuance policy).

**Security Impact:** High

###### DA-3.8: Automated Certificate Renewal

**Design Intent:** The program will automate renewal of its certificates ahead of expiry and the rebinding of the renewed certificate into the services presenting it, so neither step depends on an operator noticing a date — the mechanism making short validity periods operationally survivable.

**NIST Control Mapping:**
- **None mapped:** SC-17 is already claimed by Certificate Policies and Integration (issuance) and Certificate Lifecycle and Revocation (revocation); this outcome carries out those outcomes' decisions rather than contributing new control satisfaction, so it is not independently re-cited.

**Deployment Type:** Cloud — certificates expire on the same schedule in the program's cloud environment as in every environment.

**Affected Components:** Application/API (the services whose certificates are renewed and must present the renewed copy rather than an expired one in memory); Virtual Machine/Server (the hosts carrying the renewal agent and certificate stores); Load Balancer/Reverse Proxy/API Gateway (the terminating tier where a renewed certificate most often fails to be rebound).

**External Dependencies:** Certificate Policies and Integration (issuance policy/profiles set the validity periods this outcome renews against); Certificate Lifecycle and Revocation (monitors the residual population — certificates the program does not issue and appliances accepting no renewal agent — this outcome cannot reach); TLS Encryption Enforcement (names this outcome as owner of the renewal and binding machinery for the certificates it installs).

**Security Impact:** Moderate

###### DA-3.9: Certificate Lifecycle and Revocation

**Design Intent:** The program will monitor its certificate estate for approaching expiry, unexpected issuance, and configuration that will fail validation, maintain an inventory and view of that estate, and operate procedures that revoke a certificate and publish its status where relying parties will check. Revocation is the half of the lifecycle that only matters after something has gone wrong, so it is built before it is needed.

**NIST Control Mapping:**
- **SC-17 (partial):** the revocation and status-publication slice.

**Deployment Type:** Cloud — the certificate estate is watched and revocation status published wherever the program issues and presents certificates in the cloud.

**Affected Components:** Application/API (services whose presented certificates are watched for expiry, weak/non-compliant profiles, and chain or hostname faults); Virtual Machine/Server (hosts carrying self-signed, vendor-supplied, and directly obtained certificates the issuing service has no record of); Network Infrastructure (endpoints scanned for what they actually present); PKI/Certificate Authority (the authorities that perform revocation and the CRL/OCSP responders that publish status).

**External Dependencies:** Certificate Policies and Integration (issuance and CA-integration slice, tracked together for SC-17); Identity domain's Credential Status Checking (OCSP/CRL) and External Credential Validation and Revocation Checking (query the status infrastructure this outcome publishes); Key Management Plan (KMP) (documents the revocation procedures); Operate pillar's incident response (revocation coordinated as a containment action).

**Security Impact:** High

###### DA-3.10: Secrets Vault Access Controls

**Design Intent:** The program will configure the vault's access policy so each principal reaches only the secrets and key operations its function requires, and give workloads a path to the vault based on platform-native identity and time-bounded elevation rather than a standing credential stored somewhere first.

**NIST Control Mapping:**
- **AC-6(1) (partial):** authorization of access to the vault's security functions and to the cryptographic key management information it holds.

**Deployment Type:** Cloud — the vault concentrates the credentials and key material that reach everything else in the program's cloud environment, and its access policy is the authorization decision that has to be right.

**Affected Components:** Cloud Workload/Native Platform Identity (the platform-native identity a workload presents to the vault); Privileged Access Management (the time-bounded elevation through which human access to vault secrets and key operations is obtained); Application/API (workloads whose reach into the vault is scoped to the specific secrets, keys, and operations their function requires); Secrets Vault (the service whose access policy, layout, and permission granularity this outcome configures).

**External Dependencies:** Identity domain's Cloud Workload Identities (establishes the platform-native workload identity the vault accepts); Identity domain's Just in Time Access (the time-bounded elevation a human uses); Identity domain's Non-Privileged Access Control and Privileged Access Control (the role model this outcome binds vault resources to rather than defining a third one).

**Security Impact:** High

###### DA-3.11: Secrets Vault Network Security Hardening

**Design Intent:** The program will place the vault behind a private endpoint and restrict its firewall to the networks and services with a reason to reach it, then disable the public path entirely so the private route is the only route rather than the preferred one — network isolation as defense in depth beneath the access policy, not a substitute for it.

**NIST Control Mapping:**
- **SC-7(21) (partial):** isolating the program's key and secrets infrastructure as a defined system component.

**Deployment Type:** Cloud — the vault is placed behind a private endpoint and its firewall restricted to the networks and services with a reason to reach it wherever the service is hosted in the cloud, with the public path then disabled entirely.

**Affected Components:** Private Connectivity/Dedicated Circuit (the private endpoint and its private name resolution, the only route to the vault once public access is disabled); Application/API (the vault's own service and management endpoints, and the workloads/pipelines admitted by exception); Identity Platform (the platform services the vault is integrated with, whose trusted-services exemptions deserve individual scrutiny).

**External Dependencies:** Network and Environment domain's Network Topology Design and Subnet Allocation and Segmentation Plan (tracked together for SC-7(21) — mission-differentiated macro-boundary isolation versus this outcome's single-service isolation); Identity domain's emergency access arrangements (the administrative/break-glass path recorded alongside the KMP).

**Security Impact:** High

###### DA-3.12: Secrets Vault Protection and Monitoring

**Design Intent:** The program will enable a recovery window and purge protection making deletion of the vault or its contents reversible for a defined period and resistant to any single identity acting alone, and monitor the vault service itself for access patterns, configuration changes, and threat signals indicating it is under attack. What is watched here is the vault infrastructure, not the behavior of the non-person entities consuming secrets from it.

**NIST Control Mapping:**
- **SI-4 (partial):** monitoring of the vault and key management infrastructure itself (deletion protection carries no independent control claim per source text — no SP 800-53 Rev 5 control describes an anti-purge/recovery-window property of the store itself).

**Deployment Type:** Cloud — the vault can be deleted as completely as it can be compromised in the cloud, so the recovery window, purge protection, and service monitoring apply to every cloud instance the program operates.

**Affected Components:** Secrets Vault (the service whose deletion protection is enabled and whose retrieval patterns, policy changes, and purge attempts are watched); Application/API (the vault's own service endpoints and provider threat-detection signals); Identity Platform (authentication records that make anomalous enumeration or retrieval attributable to an identity).

**External Dependencies:** Identity domain's Secrets and Credentials Protection capability (complementary scope split — its Secrets Continuous Monitoring covers non-person-entity secret consumption/rotation, this outcome covers the vault infrastructure itself); Operate pillar's security operations workflow (alerts are routed there for correlation).

**Security Impact:** High

###### DA-3.13: Key Management Plan (KMP)

**Design Intent:** The program will author the Key Management Plan to consolidate approved algorithm baselines and exception paths, key ownership and hierarchy decisions, rotation cadences, escrow and recovery procedures, certificate and revocation policy, and vault tier and access arrangements into one authoritative document, then route it for approval and keep it current.

**NIST Control Mapping:**
- **SC-1 (partial):** operationalizing the cryptographic and key-management slice of the system and communications protection policy-and-procedures requirement.

**Deployment Type:** Cloud — the plan governs the program's cryptography in the cloud as in every environment it operates.

**Affected Components:** Storage/Database, Compute, Application/API (the surfaces the plan's determinations govern — where data is encrypted at rest, where keys are held and used, and where applications draw algorithms, keys, and certificates from).

**External Dependencies:** Network and Environment domain's Remote Access Key Management and Trusted DNS Service (resolve "the KMP" reference for remote-access keys and zone-signing key material); Application and AI/ML domains' artifact-signing key arrangements (recorded against this plan); Operate pillar's Backup Encryption Key Lifecycle Management (draws its arrangements from this plan rather than a parallel one).

**Security Impact:** Moderate

### Operate (Defensive Cyber Operations)

#### DE: Detection

##### DE-1: Intelligent Detection Systems

###### DE-1.1: Platform-Native Threat Detection

**Design Intent:** Every cloud platform, operating system, and managed service in the program's footprint ships a provider-operated detection service, and the program commits to switching every one of them on rather than paying for detection capability it never activates. The program enables and tunes these native services per account, subscription, and platform instance; assesses what they do and do not cover against the techniques the program's threat model names; closes the resulting gaps; and holds the alert stream to a quality analysts will keep reading. This establishes the program's detection floor beneath the correlation and analytics layered above it.

**NIST Control Mapping:**
- SI-4 (partial) — claimed for standing up and tuning provider-native monitoring across the program's cloud accounts, subscriptions, and platform instances, disjoint from other SI-4 claims held at different surfaces.
- SI-4(2) (partial) — claimed for the near-real-time automated analysis the cloud/platform providers' own detection engines perform over control-plane, workload, and managed-service events.

**Deployment Type:** Cloud — the cloud platforms, managed services, and provider-native detection engines the program's accounts and subscriptions run on each ship a provider-operated detection service; enablement and tuning is performed per account, subscription, and platform instance across the program's cloud footprint.

**Affected Components:** Compute (workload estate); Database Service, Object/File Storage; Directory/Platform Core Infrastructure (platform control plane).

**External Dependencies:** Cloud and platform providers' native detection services (the provider-operated detection engines the program enables and tunes rather than builds).

**Security Impact:** High

###### DE-1.2: Adversary Emulation and Detection Validation

**Design Intent:** An untested detection rule is an assumption, so the program fields a breach and attack simulation platform that continuously executes known techniques against the fielded cloud environment, runs scoped adversary emulation campaigns reproducing the tradecraft of actors the program's threat model names, coordinates purple team sessions where emulators and defenders work the same timeline together, and carries every detection failure through to a fixed rule rather than a report. Success is measured in detections that fired, not techniques that were run.

**NIST Control Mapping:**
- CA-8(2) (full) — claimed as the program's adversary-emulation/red-team exercise obligation, complementary to the application-layer penetration-testing claim held elsewhere, which asks whether a system can be compromised while this outcome asks whether the program would see it happening.

**Deployment Type:** Cloud — emulation campaigns and simulation-platform agents are run against the environment the program has actually fielded in the cloud.

**Affected Components:** Compute (hosts the simulation platform's agents execute against); Identity Platform (credential theft, privilege escalation, and persistence techniques exercised against it); Network Infrastructure (lateral movement and command-and-control techniques executed across it); Application/API (application-layer techniques executed against fielded services).

**External Dependencies:** A breach and attack simulation (BAS) platform vendor whose agents and technique library the program deploys and schedules.

**Security Impact:** Moderate

###### DE-1.3: Correlated Threat Detection and Analytics

**Design Intent:** A single-source detector sees an intrusion as one unremarkable event; only reading events against each other and against known actor tradecraft turns them into a recognized campaign. The program brings its cloud security telemetry into one analytic surface, stands up a unified detection and correlation (XDR) platform, authors custom detection content its own environment and threat model require, attaches threat intelligence context to alerts as raised, manages the indicator lifecycle feeding every detection platform, and deploys all of that content through a version-controlled pipeline rather than a console.

**NIST Control Mapping:**
- SI-4(16) (partial) — claimed for centralizing telemetry and deploying the unified XDR correlation engine that reasons across endpoint, network, identity, cloud, and data-service surfaces.
- SI-4(24) (partial) — claimed for the program-wide indicator-of-compromise lifecycle: discovery, collection, aging, and distribution to every detection platform.
- SI-5 (partial) — claimed for receiving threat-actor, campaign, and indicator intelligence and disseminating it internally into detection content.

**Deployment Type:** Cloud — the correlation surface reads the telemetry the program's cloud-hosted detection and logging sources produce.

**Affected Components:** Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API (the telemetry source classes centralized, correlated, enriched, and matched against indicators on the analytic surface).

**External Dependencies:** A unified XDR/correlation platform vendor; external threat intelligence feed providers supplying the actor, campaign, and indicator context this outcome ingests and disseminates.

**Security Impact:** High

###### DE-1.4: Enterprise Threat Hunting Program

**Design Intent:** Hunting starts from the premise that an adversary is already present and has by definition evaded what the program built to catch it. The program establishes a standing hunt capability that develops and prioritizes testable hypotheses from threat intelligence, observed tradecraft, and the program's own architecture; executes them across the full breadth of centralized cloud telemetry rather than any single source; and converts findings into durable detection content so the same tradecraft is caught automatically thereafter.

**NIST Control Mapping:**
- RA-10 (partial) — claimed as the cross-source, program-wide hunting slice, complementary to an endpoint-scoped hunting claim held elsewhere; the two are tracked jointly to demonstrate the control satisfied in full.

**Deployment Type:** Cloud — hunts are executed against the centralized telemetry collected from the program's cloud environment.

**Affected Components:** Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API (the telemetry surfaces a hunt pivots across, per hypothesis).

**External Dependencies:** External threat intelligence sources that inform hunt hypothesis development.

**Security Impact:** Moderate

###### DE-1.5: Deception Technology

**Design Intent:** A decoy has no legitimate user and no business process behind it, so any interaction with one is a finding rather than a signal to be scored against a baseline. The program plants credentials, tokens, and accounts that exist only to be stolen; stands up decoy hosts and services that look like the targets an intruder would move toward next; and routes every trigger straight to investigation as a high-confidence event, trading detection volume for the highest signal fidelity in the capability.

**NIST Control Mapping:**
- SC-26 (full) — claimed part for part: the honeytoken and decoy-system activities field components designed specifically to be attacked, and the trigger-alerting activity provides the detection and analysis the control names.

**Deployment Type:** Cloud — decoys and planted credentials are seeded wherever the program's cloud-hosted hosts, directories, and file shares sit.

**Affected Components:** Virtual Machine/Server (decoy hosts and services); Directory/Platform Core Infrastructure, Application and Service Account Identity, Object/File Storage (honeytoken and canary credential placement); Segmentation Policy (the isolation a compromised decoy depends on).

**External Dependencies:** A deception technology platform (honeytoken and honeypot management tooling); vendor not specified in source text.

**Security Impact:** Low against the framework's own definition, this outcome strengthening defense in depth with the highest signal fidelity in the capability rather than closing a gap the other detection outcomes leave uncovered; its activities are correspondingly Level 3.

###### DE-1.6: User/Entity Behavior Analytics (UEBA) / Insider Threat Detection

**Design Intent:** The hardest activity to detect is an authorized account doing authorized things at an unusual scale, hour, or scope, since no signature describes it and every individual action is permitted. The program establishes its insider threat capability and enterprise behavioral analytics: profiling normal behavior for every person and non-person account against its own history and peer group, alerting and scoring on departure from that profile, and correlating behavioral signals with other insider threat indicators into an actionable investigation — with the monitored population, retention, and viewing access settled with the PSO and program counsel before the platform is configured.

**NIST Control Mapping:**
- PM-12 (full) — claimed as the program's insider threat program and its enterprise behavioral layer.
- AC-2(12) (partial) — claimed as the broadest account-usage-monitoring slice, covering the general person and non-person account population against its own and peer-group behavioral history.

**Deployment Type:** Cloud — the account population profiled is the enterprise identity estate the program operates in its cloud environment.

**Affected Components:** Identity Platform (authentication, directory, and entitlement baseline); Application/API, Database Service, Object/File Storage (access surfaces a principal's activity is scored against).

**External Dependencies:** A UEBA/behavioral-analytics platform vendor providing the profiling and anomaly-scoring engine.

**Security Impact:** High

###### DE-1.8: Identity Threat Detection

**Design Intent:** Identity is where an intrusion becomes durable, since a stolen credential outlives the malware that took it. The program analyzes the identity audit record, monitors authentication activity for credential-abuse patterns, identifies accounts showing compromise indications, extends that view to the cloud infrastructure entitlement layer, integrates all of it into the program's correlation surface, and expresses the resulting identity posture as a trackable score. This outcome is the analysis and alerting layer over identity events generated elsewhere.

**NIST Control Mapping:**
- AU-2 (partial) — claimed for determining which identity audit event types (authentication, directory-change, entitlement-grant, consent, privileged-operation) the identity platform is capable of logging.
- AU-2(3) (partial) — claimed for the defined-cadence review of that event-type determination.
- AU-6 (partial) — claimed for reviewing and analyzing identity audit records for indications of inappropriate or unusual activity.
- SI-4(5) (partial) — claimed for alerting on system-generated indications of compromise from risky sign-in pattern detection and compromised account identification.

**Deployment Type:** Cloud — the identity estate whose audit, authentication, and entitlement records are analyzed here runs in the program's cloud environment.

**Affected Components:** Identity Platform (authentication, directory, risk, and detection records); Cloud Account/Subscription/Tenant Boundary (cloud entitlement plane monitoring); Application/API (federated relying parties and application sign-in paths).

**External Dependencies:** The identity platform's native risk-detection/threat-detection service supplying the sign-in risk and compromise indicators this outcome analyzes and alerts on.

**Security Impact:** High

##### DE-2: Comprehensive Logging

###### DE-2.1: Infrastructure and Identity Logging

**Design Intent:** The control plane is where an intrusion does its most consequential work, and the identity estate is where access to make that change was granted. The program centralizes control-plane activity records from every cloud account, subscription, tenant, and management platform; captures the authentication and account-lifecycle events the identity estate produces; retains identity records long enough to cover the program's investigation window; and enforces that no account or tenant joins the estate without its logging already on.

**NIST Control Mapping:**
- AU-12 (partial) — claimed for generating control-plane and identity audit records across the program's cloud accounts, subscriptions, and tenants (one of eight disjoint source-class slices this domain takes on the base control).
- AC-2(4) (partial) — claimed for capturing account creation, modification, enabling, disabling, and removal events.

**Deployment Type:** Cloud — control-plane and identity records are produced across the program's cloud accounts, subscriptions, tenants, and management platforms.

**Affected Components:** Human Authentication, Identity Lifecycle and Governance (authentication and account/entitlement change records); Directory/Platform Core Infrastructure, Cloud Account/Subscription/Tenant Boundary (platforms and accounts whose activity is centralized); Object/File Storage (centralized destination the records are routed to).

**External Dependencies:** Cloud providers' native control-plane/activity logging services that generate the records this outcome centralizes.

**Security Impact:** High

###### DE-2.2: Data Service Logging

**Design Intent:** Beneath the control plane sits the layer where data is actually read, written, and taken. The program turns on the data-plane audit stream each storage, database, secrets-vault, messaging, and analytics service offers — off by default and metered on almost every provider — extends the same treatment to the log storage destination itself, deploys the settings as code, and continuously checks that a service created yesterday emits what its class is required to emit.

**NIST Control Mapping:**
- AU-12 (partial) — claimed for generating data-plane audit records across the program's storage, database, secrets, messaging, and analytics services (a disjoint source-class slice of the base control).

**Deployment Type:** Cloud — the storage, database, secrets, messaging, and analytics services in scope are cloud-operated.

**Affected Components:** Storage/Database (relational and NoSQL engines, object/file stores, message queues, caches, search indexes, analytics/warehouse services, secrets vault); Infrastructure-as-Code (IaC), CI/CD Pipeline (the provisioning path audit configuration is delivered through).

**External Dependencies:** Cloud providers' native data-plane audit logging services, which are off by default and separately metered.

**Security Impact:** High

###### DE-2.3: Container and Orchestration Platform Logging

**Design Intent:** The container platform scheduling the program's workloads runs its own control plane, distinct from the cloud control plane beneath it. The program enables the audit stream from the cluster API server, the container runtime, and the image registry — none of which record anything meaningful under their default policies — deploys the settings as code, and continuously checks that a cluster or registry created yesterday emits what its class requires.

**NIST Control Mapping:**
- AU-12 (partial) — claimed for generating cluster control-plane, container runtime, and image-registry audit records (a disjoint source-class slice of the base control).

**Deployment Type:** Cloud — clusters, container runtimes, and registries are operated in the program's cloud environment.

**Affected Components:** Container, Container Orchestration Control Plane (runtime and cluster API server audit streams); Artifact/Model Registry (image push/pull/tag/promotion/deletion events); CI/CD Pipeline, Infrastructure-as-Code (IaC) (provisioning-time inheritance path).

**External Dependencies:** The container orchestration platform's native audit-logging feature and the container registry vendor's event/audit stream.

**Security Impact:** High

###### DE-2.4: Application/API Logging

**Design Intent:** An application knows things about a request that no layer beneath it can see: the authenticated principal, the authorization decision, and the business transaction completed. The program instruments its web applications, APIs, serverless functions, workflows, and agentic tool-calling loops to emit that knowledge as structured records, fixes the schema every record must conform to, and correlates application performance telemetry against the same request identifiers the security records use.

**NIST Control Mapping:**
- AU-12 (partial) — claimed for generating application, API, serverless, workflow, and agentic tool-call/action execution records (a disjoint source-class slice of the base control).
- AU-3 (partial) — claimed for fixing the structured content (event type, timestamp, source, principal, outcome, correlation identifier) every application record must carry.

**Deployment Type:** Cloud — the program's applications, APIs, serverless workloads, and workflow systems are instrumented as fielded in the cloud.

**Affected Components:** Application/API (request, session, and structured-schema records); Serverless/Platform Service (invocation records); Load Balancer/Reverse Proxy/API Gateway (gateway request/response records); AI/ML System (the AI Agent tool-calling loop instrumented for agentic action records).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### DE-2.5: Host and Endpoint Logging

**Design Intent:** The operating system beneath a workload sees things no application or network record can: the process that spawned an action, the account that ran it, and the security agent watching the host. The program deploys log-collection and endpoint-protection agents across its cloud virtual machines and compute hosts under an audit policy tuned to what host-based detection content depends on, capturing logon, privilege-use, process-creation, and object-access events alongside the detections the endpoint protection agent makes.

**NIST Control Mapping:**
- AU-12 (partial) — claimed for generating operating-system and endpoint-protection records from the program's compute/VM fleet (a disjoint source-class slice of the base control).

**Deployment Type:** Cloud — virtual machines and compute hosts run in the program's cloud environment, each carrying the collection agent and audit policy this outcome sets.

**Affected Components:** Virtual Machine/Server (the compute fleet enrolled for log collection and endpoint-protection forwarding).

**External Dependencies:** The program's endpoint protection/EDR agent vendor, whose detection and agent-health events are forwarded into this logging pipeline.

**Security Impact:** High

###### DE-2.6: Edge-Attack-Surface Logging

**Design Intent:** The protective tier standing in front of an application sees the traffic it rejected before a request ever reached the application it was defending. The program captures the web application firewall's evaluated requests, the application-layer attack attempts the edge tier observes beyond the WAF's own rule matches, and the abuse signals the program's API tier records — the edge's own account of what it turned away and what got through anyway.

**NIST Control Mapping:**
- AU-12 (partial) — claimed for generating WAF, layer-7 attack-attempt, and API-abuse records at the edge tier (a disjoint source-class slice of the base control).

**Deployment Type:** Cloud — the protective tier standing in front of an application is fielded wherever that cloud-hosted application is.

**Affected Components:** Network Infrastructure (WAF and broader edge-tier protocol-abuse, bot, and request-smuggling records); Application/API (API-tier quota rejections, enumeration patterns, and repeated authorization failures).

**External Dependencies:** A web application firewall (WAF) vendor or cloud provider WAF service, and the program's API gateway platform, whose evaluated-request and abuse-signal streams this outcome captures.

**Security Impact:** High

###### DE-2.7: Network Security Logging

**Design Intent:** Every intrusion has to move, and movement leaves a record on the fabric it crossed. The program collects flow records, firewall allow/deny events, and resolver query logs from its network estate, stitches records describing a single connection into one coherent account, and derives the conversation-level analytics that make a record set of this size usable. This outcome owns record production, not the detection performed over it.

**NIST Control Mapping:**
- AU-12 (partial) — claimed for generating flow, firewall, and resolver records describing network movement (a disjoint source-class slice of the base control).

**Deployment Type:** Cloud — the flow, firewall, and resolver sources that record network movement exist across the program's cloud network fabric.

**Affected Components:** Routing/Switching Fabric, Network Firewall, DNS Infrastructure (the three record sources this outcome turns on); Load Balancer/Reverse Proxy/API Gateway (proxy records stitched into the connection account); Network Telemetry/Monitoring Platform (the platform these records are carried on).

**External Dependencies:** Cloud provider or network vendor native flow-log, firewall-log, and DNS resolver logging services that generate the records this outcome collects and stitches.

**Security Impact:** High

##### DE-3: SIEM Platform

###### DE-3.1: SIEM Capabilities

**Design Intent:** A program that has centralized its telemetry but connected only half of it, or connected it all and written no rules, has bought storage rather than detection. The program stands up the SIEM platform, connects each source class Comprehensive Logging generates, configures the correlation and alerting engine that reads across those sources into one time-ordered trail, automates the bounded set of actions a matched rule may take, presents results on the views the security organization works from, and integrates AI-assisted analysis where it reduces triage load rather than creating a second unread queue.

**NIST Control Mapping:**
- AU-6 (partial) — claimed for the platform-executed review, analysis, and reporting across every non-identity record class the pipeline carries.
- AU-6(1) (full) — claimed for integrating that review, analysis, and reporting through automated mechanisms (the correlation engine and AI-assisted analysis).
- AU-6(3) (full) — claimed for correlating records held in repositories never designed to be read against one another.
- AU-7 (full) — claimed for report generation and preserving original record content and time ordering alongside the normalized copy.
- AU-7(1) (full) — claimed for the field-level process/sort/search query surface investigations are actually conducted through.
- AU-12(1) (partial) — claimed for the compilation half: assembling a system-wide audit trail from every connected source class.
- SI-4(12) (partial) — claimed for the program-wide bounded automated-response actions (enrichment, ticketing, tagging, suppression, notification) a matched rule may trigger.

**Deployment Type:** Cloud — the platform, its source connections, its correlation engine, and its views are fielded in the program's cloud environment.

**Affected Components:** Compute, Security Information and Event Management (SIEM) Platform (platform mechanics and the compute it runs on); Identity Platform, Network Infrastructure, Application/API (source classes connected); Third-Party API Model (the vendor-operated model the platform's AI-assisted analysis reaches over an API).

**External Dependencies:** A SIEM/correlation platform vendor providing the ingestion, indexing, and query tiers; a third-party AI assistant/model API (SaaS LLM vendor) for AI-powered analysis integration.

**Security Impact:** High

###### DE-3.2: Log Retention Strategy

**Design Intent:** Records cost money every day they are held and are worth nothing on the day an investigation asks for one already deleted. The program decides how long each record class must remain queryable, moves records between hot, cold, and archive tiers as they age, forwards to downstream systems that need their own copy without letting the forwarded copy become the only one, and holds alerts and detection results on a retention clock of their own rather than the raw telemetry's — with the periods themselves documented as AO-facing determinations in the CMP.

**NIST Control Mapping:**
- AU-4 (full) — claimed for allocating tiered storage capacity sufficient to meet the program's retention periods.
- AU-4(1) (full) — claimed for off-loading records onto systems other than the ones audited via external forwarding.
- AU-11 (full) — claimed as the program-wide retention-period obligation, set above the source-specific retention floors established elsewhere.
- AU-11(1) (full) — claimed for the archive tier's demonstrated retrieval capability.

**Deployment Type:** Cloud — every record class the program holds is tiered, aged, and retained under these periods in its cloud environment.

**Affected Components:** Security Information and Event Management (SIEM) Platform (hot tier, tiering/aging/forwarding configuration); Backup/Archive Repository (cold and archive tiers); Analytics/Warehouse Service (downstream forwarding destinations).

**External Dependencies:** Downstream retention destinations such as a data lake, mission-partner archive, or third-party retention service that the program forwards records to and whose own retention must be independently confirmed.

**Security Impact:** High

###### DE-3.3: Audit Log Integrity Protection

**Design Intent:** An audit record answers a question only if nobody with a reason to lie could have changed it first, and the party best placed to change it is an administrator of the system that holds it. The program locks the centralized store so records can be neither modified nor deleted before their retention period expires, separates administration of the logging platform from administration of the systems it audits, and alerts when the logging function itself fails, fills, or falls silent at a source that should still be reporting.

**NIST Control Mapping:**
- AU-5 (full) — claimed for alerting the security organization on audit-processing failure.
- AU-5(1) (full) — claimed for alerting on approaching storage-capacity limits.
- AU-9 (partial) — claimed for protecting the centralized destination and its logging tooling from unauthorized access.
- AU-9(2) (full) — claimed for holding the repository on a system separate from the systems being audited.
- AU-9(3) (partial) — claimed for cryptographically protecting the centrally held records for the general source-class population.
- AU-9(4) (full) — claimed for restricting logging-function administration to a separated subset of privileged users.

**Deployment Type:** Cloud — the immutability lock, the separated administrative role, and the audit-failure alerting are applied at the centralized destination in the program's cloud environment.

**Affected Components:** Security Information and Event Management (SIEM) Platform (centralized store, retention lock, cryptographic binding, pipeline failure/capacity/silence alerting); Privileged Access Management (the separated logging-administrator role and its break-glass exception).

**External Dependencies:** The SIEM/log-storage platform's native immutability (WORM/compliance-mode retention lock) feature that this outcome configures.

**Security Impact:** High

###### DE-3.4: Time Synchronization

**Design Intent:** Two records of one event, drawn from systems whose clocks differ by minutes, describe two events, and no correlation rule will ever conclude otherwise. The program disciplines every clock in the cloud estate against a common authoritative source, holds timestamps to a single format and granularity as records are written, and watches for the drift that returns quietly whenever a host loses its synchronization path — without which the platform's time ordering exists but cannot support the reconstruction it was retained for.

**NIST Control Mapping:**
- AU-8 (full) — claimed for generating timestamps from internal clocks in UTC or an explicit offset at a stated granularity.
- AU-12(1) (partial) — claimed for the tolerance half: enforcing and verifying the time-correlation tolerance the audit trail depends on.
- SC-45 (full) — claimed for disciplining every clock in the estate against a common authoritative source.
- SC-45(1) (full) — claimed for the compare-and-synchronize mechanism across the Windows, Linux, and NTP activities.
- SC-45(2) (full) — claimed for the designated secondary authoritative time source.

**Deployment Type:** Cloud — every clock in the program's cloud estate is disciplined against its designated authoritative source.

**Affected Components:** Virtual Machine/Server (Windows and Linux hosts and container hosts synchronized and measured for drift); Network Infrastructure (the program's own stratum time servers and the network paths the time protocol traverses); Directory/Platform Core Infrastructure (the domain hierarchy's authoritative root holding the forest time role).

**External Dependencies:** An external authoritative time source (a GPS/oscillator-backed stratum service, public NTP source, or cloud provider time service) the program synchronizes against, or operates its own equivalent where none is reachable or accredited.

**Security Impact:** High

#### RS: Response

##### RS-1: Incident Preparation

###### RS-1.1: Incident Response Development

**Design Intent:** Write and maintain platform-specific handling procedures for the incident types the program's cloud platforms and AI/ML serving stack actually produce, naming the console, API, log, or model-serving action that carries each incident type from triage through containment, eradication, and recovery. Wire the cloud provider's native threat protection service and the Artificial Intelligence domain's kill-switch and rollback mechanisms into these procedures so responders can reach every response action from the tools they already work in. The platform-independent handling policy these procedures execute under is consolidated separately in the program's Incident Response Plan (IRP).

**NIST Control Mapping:**
- **IR-4 (partial):** a slice of the base control covering the platform-specific procedure dimension of incident handling (naming, per incident type, the console/API/log/model-serving action carrying it from triage through recovery); the endpoint-mechanism, live-handling, and comparable-and-predictable dimensions are held by other outcomes.

**Deployment Type:** Cloud — the cloud-console runbooks are written against a cloud service provider's own incident tooling, whose console actions, API calls, and log locations differ enough between providers that a generic runbook cannot be executed against them.

**Affected Components:** Compute (parent level — cloud virtual machines, containers, serverless workloads, and the account/control-plane boundary around them); Object/File Storage (the exposed storage container the cloud runbooks cover); Artifact/Model Registry, Application and Service Account Identity, AI Agent Identity, AI/ML System (the model registry consulted, the fielded model and its serving stack acted on, and the service identity or delegated credential revoked by the AI/ML runbook set).

**External Dependencies:** Cloud service provider's native threat protection service (its findings and case objects are wired into the response path); the Artificial Intelligence domain's kill-switch/rollback (Rollback/Kill-Switch) mechanism, invoked by the AI/ML runbooks in place of network isolation.

**Security Impact:** High

###### RS-1.2: Incident Response Team Structure and Training

**Design Intent:** Establish the incident response team as a standing structure with defined roles, decision authorities, on-call coverage, and escalation paths settled before they are needed, and train each role against the program's own systems, runbooks, and reporting deadlines rather than against incident response in the abstract. The structure and its authorities are recorded in the IRP; this outcome owns the determination and the training built on top of it.

**NIST Control Mapping:**
- **IR-2 (full):** training consistent with assigned roles and responsibilities, delivered within a defined period of assuming a role, repeated on a defined cycle, and refreshed when the system changes — all four dimensions carried by the team's training program.
- **IR-4(11) (full):** the establishment and maintenance of an integrated incident response team, cited at the enhancement because its subject is the team itself rather than the handling of any particular incident.

**Deployment Type:** Cloud — the team is named, its authorities settled, and its training is written against the program's own cloud systems, runbooks, and reporting deadlines.

**Affected Components:** Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API, AI/ML System — cited at the parent-category level because the team is structured and trained to respond across the whole of each.

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### RS-1.3: Incident Response Plan Testing and Exercises

**Design Intent:** Run the response capability through discussion-based tabletops and functional exercises that drive the program's actual tooling, bring in the owners of the plans an incident would run alongside so the handoffs between them are rehearsed rather than assumed, and drive every finding to a tracked change in a runbook, a procedure, or the IRP. The measures successive exercises produce tell the program whether its response capability is improving or is only being rehearsed.

**NIST Control Mapping:**
- **IR-3 (full):** testing the effectiveness of the response capability on the program's defined cycle using both discussion-based and functional methods.
- **IR-3(2) (full):** coordination of that testing with the organizational elements responsible for related plans (the Recovery domain's Contingency Planning capability and the continuity/disaster recovery owners it serves).
- **IR-3(3) (full):** use of qualitative and quantitative exercise data to determine effectiveness, improve the process, and produce reproducible response measures.

**Deployment Type:** Cloud — the tabletop and functional exercises rehearse the response capability against the program's cloud estate, with the seeded scenario executed in a representative environment of that same class.

**Affected Components:** Security Information and Event Management (SIEM) Platform (cited rather than the bare Storage/Database category, since the functional exercise drives the detection, orchestration, and ticketing stack); Compute, Identity Platform, Network Infrastructure, Application/API (the estate a seeded scenario is staged against and the surfaces a rehearsed triage, containment, or restoration step reaches).

**External Dependencies:** Recovery domain's Contingency Planning capability and continuity/disaster recovery plan owners — exercise testing is coordinated with them under IR-3(2) so cross-plan handoffs are rehearsed.

**Security Impact:** High

###### RS-1.4: Security Contact Information

**Design Intent:** Populate the security and abuse contact fields the program's cloud accounts, subscriptions, and tenants expose, along with the threat protection platform's own contact record, with a monitored role address and the response team's own identities, and place the set on a review cycle so departures and reorganizations do not quietly break the path by which an external party reaches the response team. This is the inbound counterpart to the domain's notification and reporting outcomes.

**NIST Control Mapping:**
- **IR-7(2) (full):** a direct cooperative relationship with external providers of system protection capability, and identification of the program's own response team members to those providers — met by a populated and maintained security contact record.

**Deployment Type:** Cloud — the per-account, per-subscription, and per-tenant contact fields this outcome maintains exist only where the program consumes a provider's platform.

**Affected Components:** Cloud Account/Subscription/Tenant Boundary (the per-account, per-subscription, and per-tenant fields the configuration activity sets); Serverless/Platform Service (the provider-operated threat protection platform holding its own contact record).

**External Dependencies:** Cloud service provider's abuse/security contact channel and its native threat protection platform's own contact record.

**Security Impact:** Moderate

###### RS-1.5: Automated Notification Workflows

**Design Intent:** Configure the paths that carry a declared incident to the response team and its stakeholders on the channels each role is genuinely reachable through, and integrate the monitoring and event-streaming platforms so an incident record raises its own notification rather than waiting for a person to relay it. The same paths serve as the intake route by which personnel report a suspected incident within the period the program requires.

**NIST Control Mapping:**
- **IR-6 (partial):** the control's first clause — personnel reporting suspected incidents to the response capability within a defined period — met by the intake path this outcome fields.
- **IR-6(1) (full):** incidents reported through automated mechanisms rather than by a person relaying what they saw, carrying both internal notification and transmission of the external reports the sibling reporting outcome authors.

**Deployment Type:** Cloud — a declared incident has to reach the responder on call reliably wherever the program's cloud estate operates.

**Affected Components:** Serverless/Platform Service (the notification and paging service itself); Security Information and Event Management (SIEM) Platform, Message Queue/Event Stream (the sources bound to the notification service).

**External Dependencies:** Commercial paging/notification service provider — the channel configuration activity reaches this provider to deliver on-call alerting.

**Security Impact:** High

###### RS-1.6: Incident Reporting and External Communications

**Design Intent:** Establish the workflow carrying incident information to the AO, to government reporting authorities, and to mission stakeholders, with triggering criteria and a deadline attached to every destination, and define the procedures governing what is disclosed to affected parties, service providers, and organizations in the program's supply chain. Beyond that one-way reporting, coordinate active handling work with an implicated vendor and exchange incident-specific technical context with a designated cyber defense service provider or other external correlation partner while an incident is open, and settle in advance who signs a report and who may speak for the program.

**NIST Control Mapping:**
- **IR-6 (partial):** the control's second clause — reporting incident information to designated authorities — tracked jointly with the sibling notification outcome's first-clause claim to demonstrate IR-6 in full.
- **IR-6(3) (full):** provision of incident information to the provider of the affected product or service and to other organizations in the supply chain.
- **IR-4(10) (full):** coordination of incident-handling activities themselves — joint investigation scoping, eradication and patch timelines, and exchange of technical findings — with an implicated vendor or supply-chain organization.
- **IR-4(8) (full):** coordination of incident information sharing with a designated cyber defense service provider, an ISAC, or another external correlation partner to achieve a cross-organization perspective during an active incident.

**Deployment Type:** Cloud — the reporting, disclosure, and coordination workflows are platform-independent; a deadline measured from discovery and a vendor or correlation-partner exchange run the same way regardless of where the affected cloud system sits.

**Affected Components:** Self-Hosted Third-Party Application (COTS), Third-Party Dependency (Embedded Library/Package), Third-Party Runtime Service Dependency — the vendor and supply-chain surfaces the disclosure and coordination activities reach: the vendor-supplied product the program operates, the dependency embedded in its own build, and the external service a fielded application calls.

**External Dependencies:** Implicated vendor or supply-chain organization (joint incident-handling coordination under IR-4(10)); designated cyber defense service provider (CDSP), ISAC, or other external correlation partner (incident information sharing under IR-4(8)); the AO, government reporting authorities, and mission/supply-chain stakeholders (recipients of regulatory reporting and disclosure).

**Security Impact:** High

##### RS-2: Incident Detection, Analysis, and Investigation

###### RS-2.1: Automated Incident Creation and Enrichment

**Design Intent:** Raise the incident record automatically from the correlated alert that warrants it, attach the asset, ownership, and history context a responder would otherwise assemble by hand, and bind the security platforms to the ticketing system of record so one incident exists once rather than under multiple identifiers. Carrying that record through every state change to closure puts the program's incident-tracking obligation on an automated footing.

**NIST Control Mapping:**
- **IR-5 (full):** track and document incidents — met by the record raised here and carried from creation through every state change to closure.
- **IR-5(1) (full):** incidents tracked and incident information collected and analyzed through automated mechanisms, performed end to end by the ticket-creation and enrichment automation.

**Deployment Type:** Cloud — an incident is declared and its record raised on the same footing across the program's cloud estate.

**Affected Components:** Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS) — the detection platform that raises the record and the IT service management system it is reconciled against.

**External Dependencies:** IT service management (ITSM) / ticketing system of record — the security platforms are bound to it so an incident exists under one identifier.

**Security Impact:** High

###### RS-2.2: Incident-Scoped Log Analysis and Investigation

**Design Intent:** Work each declared incident against the centralized log estate to establish what happened, in what order, and how far it reached, using the search and correlation platform the Detection domain already fields rather than standing up a second one for investigations. Where the default logging level cannot answer the investigative question, raise it on the affected components for the duration of the incident and return it to baseline afterward.

**NIST Control Mapping:**
- **IR-4 (partial):** a slice of the base control covering the detection-and-analysis phase performed against an incident already declared.
- **AU-12(3) (full):** authorized personnel able to change what is logged on defined components, on selectable event criteria, within a defined time threshold — the operative case being an investigation that needs detail the default logging level does not produce.

**Deployment Type:** Cloud — an incident is worked against whatever centralized log estate the program's cloud environment holds.

**Affected Components:** Security Information and Event Management (SIEM) Platform (cited rather than the bare Storage/Database category, since the query, correlation, and workbench activities work the log platform itself); Compute, Identity Platform, Network Infrastructure, Application/API (the components the logging level is raised on under AU-12(3)).

**External Dependencies:** Detection domain's SIEM / log search and correlation platform — reused for incident-scoped investigation rather than duplicated.

**Security Impact:** High

###### RS-2.3: Evidence Preservation and Forensic Capabilities

**Design Intent:** Capture the volatile and non-volatile evidence an incident calls for before the systems holding it are remediated, hold it in a store nobody — including the store's own administrators — can alter, field the tooling that examines collected images and artifacts offline, and maintain the custody record and retention obligations that keep the evidence usable later.

**NIST Control Mapping:**
- **IR-4(12) (partial):** a slice of the enhancement covering the offline examination of images, memory captures, and artifacts after they have been taken off the system, on a workstation the adversary never touched and against a copy that can be examined again.
- **AU-10 (partial):** a base-level slice making the collection, access, transfer, and release of an evidence item irrefutable, so nobody who handled it can afterward deny having done so.

**Deployment Type:** Cloud — evidence is captured, held, and examined against the program's cloud-hosted systems and their platform-side audit and configuration state.

**Affected Components:** Compute (what the collection activity images, together with the platform-side audit and configuration state it exports from the cloud account and control plane); Backup/Archive Repository (the retention-locked repository each capture is written to).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### RS-2.4: Asset Criticality and Business Impact Assessment

**Design Intent:** Establish what the program's systems, services, and data actually support, rate each accordingly against a tiered criticality scheme, and carry that rating into the incident record so prioritization follows mission consequence rather than alert volume. Maintain the rating as a property of the asset inventory rather than assigning it during the incident, since a criticality judgment made under time pressure by whoever is on call is the least likely to be right.

**NIST Control Mapping:**
- **RA-9 (partial):** the general criticality analysis across the program's systems, services, and data, performed to prioritize incident response, cited at the base because RA-9 has no enhancements in SP 800-53 Rev 5.

**Deployment Type:** Cloud — criticality is a property of the asset inventory rather than of the environment an asset sits in, so every system, service, and data store the program fields in its cloud environment is rated against the same scheme.

**Affected Components:** Compute, Storage/Database, Application/API (the systems, services, and data stores the criticality scheme rates directly); Identity Platform, Network Infrastructure (rated on the same scheme despite supporting the mission derivatively rather than directly).

**External Dependencies:** Recovery domain's Contingency Planning capability — the criticality rating and that capability's business impact analysis are drawn from one shared asset register rather than two, so the program does not rate the same asset twice on scales that disagree.

**Security Impact:** Moderate rather than High, because the rating enables correct prioritization without detecting, preventing, or containing anything itself, its absence producing a response that is slow in the wrong place rather than one that never happens.

###### RS-2.5: Automated Severity Scoring and Escalation

**Design Intent:** Compute severity from the incident's own attributes against a model the program agreed to in advance, route and page on the tier that model produces, and measure the outcome so response performance is a number the program can watch move rather than an impression it defends. This outcome owns the model, the routing decision, and the measurement; the notification channels a page travels over are fielded by Incident Preparation.

**NIST Control Mapping:**
- **IR-4 (partial):** a slice taken for the control's final clause alone — that the rigor of incident handling activities be comparable and predictable across organizational elements — met by a severity model fixed in advance and applied uniformly.

**Deployment Type:** Cloud — severity is a property of the incident rather than of the platform it occurred on, so the model, its routing, and its measures apply unchanged across the program's cloud environment.

**Affected Components:** Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS) (the platforms the severity model is applied, routed, and measured on); AI/ML System (cited on the strength of the AI incident taxonomy and severity mapping, whose classification terms reach a fielded model's serving interface, prompt layer, agentic behavior, and training state).

**External Dependencies:** SIEM/detection platform and IT service management (ticketing) system of record — the severity model is applied, routed, and measured on these existing platforms.

**Security Impact:** High

##### RS-3: Incident Containment, Recovery, and Lessons Learned

###### RS-3.1: SOAR Capabilities

**Design Intent:** Stand up the orchestration layer that runs the program's decided response as code, wire it to the detection platform it takes its triggers from and to the ticket it writes its actions back to, and put an explicit approval gate in front of every action whose blast radius exceeds what the program will let a machine decide alone. This outcome owns the execution engine and its authorization boundary; which containment actions exist and what they touch belong to the outcomes that follow.

**NIST Control Mapping:**
- **IR-4(1) (partial):** a slice of the enhancement covering automated support for the incident-handling process across the endpoint, identity, network, cloud, and ticketing mechanisms at once — the program-wide orchestration and approval-workflow layer no single vendor's agent provides.

**Deployment Type:** Cloud — the orchestration layer fires against the endpoint, identity, network, cloud, and ticketing mechanisms the program operates in its cloud environment.

**Affected Components:** Compute, Identity Platform, Network Infrastructure (the platforms a playbook acts across in sequence); Security Information and Event Management (SIEM) Platform, Self-Hosted Third-Party Application (COTS) (the platform the orchestration layer takes its triggers from and the system of record it writes its actions back to).

**External Dependencies:** SIEM/detection platform (trigger source) and IT service management / ticketing system of record (action write-back), via SOAR-to-SIEM/Ticketing Integration.

**Security Impact:** Moderate

###### RS-3.2: Automated Containment and Isolation Procedures

**Design Intent:** Implement the network-layer and identity-layer containment actions the program has authorized, invoking them through the enforcement points' own APIs so that a decision to contain becomes an enforced state in seconds rather than in a change ticket. Define for each action the condition that triggers it, the evidence it must not destroy, and the path by which it is reversed once the affected asset is clean.

**NIST Control Mapping:**
- **IR-4 (partial):** a slice of the base control scoped to the containment phase.
- **IR-4(2) (full):** dynamic reconfiguration of system components as part of incident response — access control lists, filter rules for firewalls and gateways, and intrusion prevention parameters.
- **AC-2(3) (partial):** a slice applying the enhancement's policy-violation disable trigger to an account an incident has established as compromised.
- **AC-2(13) (full):** disabling accounts of individuals discovered to pose a significant risk within a defined period.

**Deployment Type:** Cloud — the network and identity enforcement points a containment action is invoked through exist in the program's cloud environment.

**Affected Components:** Segmentation Policy, Network Firewall, Network Access Control (NAC), DNS Infrastructure (the network-layer enforcement points reconfigured through their own APIs); Identity Lifecycle and Governance, Human Authentication, Privileged Access Management (the identity-layer enforcement points used to disable the account, revoke sessions, and strip privileged role assignments); Compute (the assets the containment actions are taken against, at the parent level).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### RS-3.4: Eradication and Threat Removal

**Design Intent:** Remove every foothold the incident's established scope accounts for, force the reset of every credential and secret that scope could have exposed, and close the vulnerability the intrusion entered through everywhere it exists rather than on the compromised host alone. None of this begins until the preceding evidence-preservation capability has completed its collection, since eradication destroys the artifacts an investigation still needs.

**NIST Control Mapping:**
- **IR-4 (partial):** a slice of the base control scoped to the eradication phase of the control's first clause.
- **IA-5 (partial):** a slice scoped to the control's event-triggered clause — changing or refreshing authenticators when a confirmed compromise occurs, rather than on an expiry cadence.

**Deployment Type:** Cloud — footholds are removed, credentials reset, and the entry vulnerability closed wherever the incident's established scope reached in the program's cloud environment, a property of the compromise rather than of the hosting model.

**Affected Components:** Compute, Application/API (the hosts and running services the adversary's implants, dropped artifacts, and persistence footholds are removed from, and the exploited vulnerability is closed on); Artifact/Model Registry, Secrets Vault (the registry a rebuilt image is republished to and the vault a rotated secret is held in); Identity Platform (identity-side persistence of malicious application registrations, consent grants, and federation trusts is removed here, and credential/token resets execute through it); Network Infrastructure (the exposed service or misconfiguration an intrusion entered through is closed at the network layer as well as on the compromised host).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### RS-3.5: Classified Data Spillage Response

**Design Intent:** Treat classified information landing on a system not accredited to hold it as the contaminant it is: establish what spilled and everywhere it propagated, isolate the contaminated systems and suspend the access paths that reached them, sanitize or destroy what cannot be cleaned in place, and report the spill to the authorities whose deadlines govern it over a path that does not run through the contaminated systems. Treat the sequence as ordered, since a spill contained after replication has multiplied the sanitization work rather than reduced it.

**NIST Control Mapping:**
- **IR-9 (full):** identification of the specific information involved and of systems subsequently contaminated; isolation of the contaminated system or component; eradication of the information from it; and both the assignment of responsibility for spill response and the alerting of personnel over a communication method not associated with the spill.
- **IR-9(3) (full):** procedures keeping personnel impacted by a spill able to carry out their assigned tasks while the contaminated systems undergo corrective action.
- **IR-9(4) (partial):** the system-side half of controls applied to personnel exposed to information outside their access authorizations — suspending the accounts and access paths that reached the spilled information (the personnel-security half sits with the PSO under JSIG, outside SABER's scope).

**Deployment Type:** Cloud — a spill is a transfer error rather than a hosting one, so the program's cloud-hosted systems, storage, and cross-domain transfer paths are in scope on the same basis as any other environment.

**Affected Components:** Object/File Storage, Backup/Archive Repository, Search Index (the fixed repositories and derived copies a spill propagates into, each traced by the identification activity and cleaned separately); Virtual Machine/Server (cited in place of the bare Compute category, the contaminated hosts being server-class systems); Identity Lifecycle and Governance (the accounts and access paths that reached the spilled information are suspended rather than deleted through it); Segmentation Policy (cited in place of the bare Network Infrastructure category, the isolation being a segmentation action); Cross-Domain/Boundary Transfer (the guard or transfer mechanism the information ordinarily arrives through, traced back to and stopped).

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### RS-3.6: Recovery and Return-to-Operations Validation

**Design Intent:** Verify before any restoration begins that its source predates the earliest confirmed adversary activity and carries none of the artifacts eradication removed, then watch the recovered systems, accounts, and paths at a raised monitoring level for a defined period after they return to service. This outcome supplies the incident-side gate and the post-return watch; the backup, restoration, and disaster recovery machinery itself belongs to the Recovery domain.

**NIST Control Mapping:**
- **IR-4 (partial):** a slice scoped to two of the control's clauses at once — the recovery phase of the first clause, and the whole of the second clause, coordination of incident handling activities with contingency planning activities.
- **SI-4 (partial):** a clause-scoped slice taking the control's requirement that the level of system monitoring activity be adjusted when there is a change in risk (raised, then later lowered, after an incident).

**Deployment Type:** Cloud — return to service is validated wherever the incident reached in the program's cloud environment.

**Affected Components:** Compute, Identity Platform, Network Infrastructure, Application/API (the recovered systems, accounts, and paths the clean-state gate is applied to and the raised monitoring level is held over); Backup/Archive Repository (the backup, image, or rebuild source the pre-restoration verification is performed against); Security Information and Event Management (SIEM) Platform (the raised monitoring level and incident-specific indicators are configured on the detection platform).

**External Dependencies:** Recovery domain's backup, restoration, and disaster recovery machinery — this outcome gates the restoration but does not perform it, and depends on that domain's backup coverage reaching behind the program's plausible dwell time.

**Security Impact:** High

###### RS-3.7: Systemic Lessons Learned Process

**Design Intent:** Convene a structured review after the incidents the program's criteria call for, produce findings against the detection that missed it, the procedure that slowed it, and the architecture that permitted it, and drive each finding to a closed change in a runbook, a playbook, a detection rule, a control, or the IRP. Findings that are not owned, dated, and tracked are observations rather than fixed defects.

**NIST Control Mapping:**
- **IR-4 (partial):** a slice scoped to the control's third clause alone — incorporating lessons learned from ongoing incident-handling activities into response procedures, training, and testing, together with implementing the resulting changes.

**Deployment Type:** Cloud — the review convenes and its findings are driven to closure over any incident the program's criteria capture in its cloud environment, the loop being a program practice rather than an environment-specific mechanism.

**Affected Components:** Security Information and Event Management (SIEM) Platform (the detection and orchestration rule sets among the surfaces a finding is closed against); Self-Hosted Third-Party Application (COTS) (the work-tracking system the improvement items are driven to closure on).

**External Dependencies:** IT service management / work-tracking system — lessons-learned findings are driven to closure on this system.

**Security Impact:** Moderate rather than High because the loop compounds the program's defenses over time without detecting, containing, or removing anything itself, its absence producing a program that responds to the same incident indefinitely rather than one that cannot respond at all.

##### RS-4: Incident Response Planning

###### RS-4.1: Incident Response Plan (IRP)

**Design Intent:** Author the incident response plan (IRP) as the domain's governing, platform-independent policy layer, consolidating the response team's roles and decision authorities, reportable-incident definitions and deadlines, criticality and severity models, evidence-handling and retention terms, safety-critical containment permissions and fallbacks, spillage notification paths, and response measures that the domain's other capabilities produced. Approve and distribute the plan to the personnel and organizational elements it names, and revise it as the determinations feeding it change. It consolidates rather than originates, and stops where the Recovery domain's contingency plan (CP) begins.

**NIST Control Mapping:**
- **IR-1 (partial):** operationalizes the incident-response-specific procedures slice of the policy control, the family-level policy hierarchy sitting with the Manage pillar's Security Policy Framework.
- **IR-8 (full):** the incident response plan covered end to end — authoring the plan and its IR-8a elements (roadmap, structure, organizational fit, reportable-incident definitions, metrics, resourcing, information sharing), review/approval/distribution (IR-8a.9, IR-8b), periodic review and revision (IR-8c), and protection from unauthorized disclosure and modification (IR-8d).

**Deployment Type:** Cloud — the IRP is a governing document authored, approved, and periodically revised for the program as a whole, produced for the program's cloud estate; it also carries the roles and out-of-band reporting paths for classified data spillage response, since that response outcome applies to the cloud-hosted estate as well.

**Affected Components:** Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API (the plan is the platform-independent policy layer, so the team structure, criticality and severity models, evidence and retention terms, and reporting deadlines it consolidates govern response on any asset class the program fields); AI/ML System (the AI-specific incident types and severity mapping, the model owner role, and the AI/ML Governance Review Board escalation destination are consolidated here alongside the rest).

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate

#### RC: Recovery

##### RC-1: Backup Automation and Coverage

###### RC-1.1: Backup Coverage Strategy

**Design Intent:** Establish a standing, cloud-estate-wide determination of which systems, data classes, and items of system and security documentation require backup and at what frequency, tiered by the mission consequence of losing what they hold, and record it as the single reference the program's backup execution workstreams and policy standard are built against. Re-derive the baseline on a defined cycle and whenever the estate changes, since a coverage decision is a statement about an inventory that does not hold still.

**NIST Control Mapping:**
- **CP-9 (partial):** fixes what is in scope for backup and at what frequency; one of several shared slices of the base CP-9 obligation (to back up user-level information, system-level information, and system documentation at a defined frequency) tracked jointly across this capability's outcomes, none of which is independently sufficient.

**Deployment Type:** Cloud (the scoping determination is made across the whole estate before any execution workstream takes a share of it; in this program that estate is entirely cloud-hosted)

**Affected Components:** Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API (cited at the parent level, the coverage determination spanning the whole estate before any workstream divides it); AI/ML System (trained models, checkpoints, and dataset snapshots as a data class with its own recovery consequence)

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### RC-1.2: Automated Backup for Supported Services

**Design Intent:** For every cloud service class the program's backup platform natively understands, make protection a property the resource acquires at creation rather than a ticket filed afterward: deploy the platform's backup jobs across each supported service class the coverage baseline names, schedule them at the baseline's assigned frequencies, and configure each job's retention and capture scope so the resulting copy is one a recovery could actually use. The policy object deciding which resources receive these jobs belongs separately to Backup Policy Enforcement.

**NIST Control Mapping:**
- **CP-9 (partial):** carries the execution dimension of the shared CP-9 (partial) claim for the platform-supported service population; the boundary against unsupported services is a property of the backup product chosen and moves as platform coverage expands.

**Deployment Type:** Cloud (the backup platform enrolls its supported service classes wherever they run, with jobs and parameters consistent across the estate)

**Affected Components:** Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure, Self-Hosted Model (the supported service classes the platform's jobs enroll and capture); Backup/Archive Repository (the store the retention and capture-scope parameters are written under); Application/API (the job definitions maintained as code)

**External Dependencies:** Data domain's Key Management Plan (KMP) / Key Lifecycle Automation — supplies the encryption keys backup jobs write under (key lifecycle itself is owned by Backup Data Encryption, not this outcome).

**Security Impact:** High

###### RC-1.3: Backup Unsupported Services

**Design Intent:** Cover the cloud-hosted SaaS tenants, vendor appliances, and niche services the backup platform cannot enroll by enabling each service's own native export capability where a usable one exists, or by building a purpose-written job where none does, and land the output in the program's protected backup store rather than in the service's own tenant. Give each of these a named owner and a signal the health monitoring can read, since these are the backups most likely to have quietly stopped.

**NIST Control Mapping:**
- **CP-9 (partial):** carries the execution dimension of the shared claim for the population no backup platform enrolls; the dimension most likely to be assumed rather than verified, since a program can be fully compliant across everything its console shows and hold no copy of the SaaS tenant running its workflow.

**Deployment Type:** Cloud (services no platform will enroll are found across the cloud hosting model, from SaaS tenants to cloud-hosted vendor appliances)

**Affected Components:** Virtual Machine/Server, Database Service, Application/API (the niche databases and self-hosted products whose vendor supports one export path and no agent); Backup/Archive Repository (the protected store both the native and custom paths land output in); Network Infrastructure (cited at the bare category, appliance configuration export reaching multiple device classes); Identity Platform, Application/API (Application and Service Account Identity and First-Party/Custom Application Code — the purpose-written job's surfaces)

**External Dependencies:** Identity domain's Secrets and Credentials Protection (Secrets Vault) — issues and vaults the credentials a custom export job authenticates with. SaaS/vendor native export or backup capability — the external vendor-provided mechanism this outcome enables and routes output from.

**Security Impact:** High

###### RC-1.5: Backup Policy Enforcement

**Design Intent:** Express the coverage baseline as a small set of backup policy objects, each carrying a defined schedule, retention period, and capture scope for one criticality tier, and bind them to in-scope cloud resources automatically from the resource's own tags and placement so protection attaches at creation rather than after manual review. Treat a resource that qualifies for a tier and holds no policy as a defect the binding mechanism reports rather than a state that persists quietly.

**NIST Control Mapping:**
- **CP-9 (partial):** carries the enforcement dimension of the shared claim; its boundary against Automated Backup for Supported Services is deliberate — that outcome stands up and parameterizes jobs, this one owns the policy object and the mechanism that decides, without a human, which resources receive it.

**Deployment Type:** Cloud (a policy object and the rules that bind it are the same mechanism wherever the program's enrollable estate runs)

**Affected Components:** Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure (the enrollable resource classes a tier's policy attaches to at creation and is re-evaluated against continuously); Backup/Archive Repository (the store whose retention the bound policy governs); Compute (Cloud Account/Subscription/Tenant Boundary — the binding rules read subscription and placement as well as tags); Application/API (the policy objects and binding rules versioned as code)

**External Dependencies:** Device and Infrastructure domain's Resource Tagging and Ownership Strategy — supplies the ownership and classification taxonomy the binding rules read; an untagged resource is a gap in that outcome's taxonomy before it is a gap here.

**Security Impact:** High

###### RC-1.6: Backup Health and Operations Monitoring

**Design Intent:** Monitor every backup across the program's cloud backup workstreams for completion, duration, and failure; alert a named owner when a job fails or stops reporting; independently verify that the copies produced are readable and uncorrupted; and surface the resulting posture in one place. Treat a platform's reported success as a claim about the job rather than about the copy, keeping verification a separate activity from monitoring rather than a property of it.

**NIST Control Mapping:**
- **CP-9(1) (full):** testing backup information to verify media reliability and information integrity, carried across all backup workstreams; claimed full because nothing else in the framework tests a backup copy's soundness.
- **CA-7 (partial):** the ongoing monitoring of the program's backup and recovery measures and the security status reporting the posture dashboard delivers, one subject slice of the framework's shared CA-7 claim.

**Deployment Type:** Cloud (every workstream's output relevant to this program's cloud estate is watched on the same terms for completion, duration, and failure)

**Affected Components:** Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure (the protected resource classes whose jobs and captures are watched); Backup/Archive Repository (the stored copies and telemetry integrity verification and the posture dashboard act on); Application/API (the success/failure signal purpose-written jobs emit into health monitoring)

**External Dependencies:** None identified in source text.

**Security Impact:** High

###### RC-1.7: Backup Compliance and Coverage Monitoring

**Design Intent:** Continuously reconcile what is actually protected in the cloud estate against what the coverage baseline and policy standard require, reporting every resource that qualifies for a tier and holds no policy, or holds one weaker than its tier demands, and driving each finding to protection, a documented exception, or retirement of the resource. What is measured is conformance to the program's own standard rather than the health of any individual job, and a resource that genuinely cannot be protected is routed to an accepted risk rather than carried open indefinitely.

**NIST Control Mapping:**
- **CP-9 (partial):** carries the verification dimension of the shared claim, turning the program's other backup determinations from an intention into a demonstrable state; asks whether the right things have jobs at all and are retained as long as the standard requires.

**Deployment Type:** Cloud (conformance is asked of everything the coverage baseline named that falls within this program's cloud estate)

**Affected Components:** Compute, Storage/Database, Identity Platform, Application/API (cited at the parent-category level, the reconciliation running against the whole of each); AI/ML System (the model-artifact class held to the same standard as the rest, its evidence arriving from the engineering path rather than a backup console)

**External Dependencies:** Device and Infrastructure domain's Asset Inventory and Discovery — supplies the inventory this reconciliation runs against; an asset that inventory does not hold is invisible to this outcome and is that domain's discovery problem rather than a backup finding.

**Security Impact:** High

##### RC-2: Backup Data Protection

###### RC-2.1: Backup Access and Operations Security

**Design Intent:** Restrict administration of the cloud backup platform to a small set of named roles held separately from the administrators of the systems being backed up, and require a second authorization before any operation that destroys a copy or shortens the retention protecting one. Treat the backup platform as production infrastructure in its own right, since its administrative path can destroy every copy the program keeps in a single session.

**NIST Control Mapping:**
- **AC-6(1) (partial):** authorization of the backup platform's administrative functions and of the backup catalog (which enumerates every system the program judged worth recovering), a further disjoint subject slice of the framework's shared AC-6(1) claim.
- **CP-9(7) (full):** dual authorization for the deletion or destruction of backup information; the framework's only citation of this enhancement, and this capability's governing statement of where the availability/integrity protection of backup information (CP-9d) is carried with respect to deliberate destruction.

**Deployment Type:** Cloud (a backup platform presents an administrative plane and a catalog worth defending wherever the program operates)

**Affected Components:** Backup/Archive Repository (the platform whose administrative roles, job configuration, retention settings, and catalog both activities act on); Identity Platform (Privileged Access Management — the destructive roles are elevated into and approved through the program's privileged access machinery); Compute, Application/API (Virtual Machine/Server, Self-Hosted Third-Party Application (COTS) — a self-operated backup product is itself a program-managed server and COTS application)

**External Dependencies:** Identity domain's Privileged Access Management (Just in Time Access) — provides the elevation path into destructive backup roles rather than standing membership.

**Security Impact:** High

###### RC-2.2: Backup Data Encryption

**Design Intent:** Encrypt every backup copy in transit to the backup store and at rest within it, under the algorithms and key strengths the Data domain's approved cryptographic baseline permits, and hold the keys under program control so a copy separated from the program's key infrastructure yields nothing. This outcome owns the encryption of the backup copy and the lifecycle of the keys specific to it; the underlying cryptographic standards, key infrastructure, and escrow arrangements remain the Data domain's.

**NIST Control Mapping:**
- **CP-9(8) (full):** implementing cryptographic mechanisms to prevent unauthorized disclosure and modification of backup information; the framework's only citation of this enhancement, carrying the confidentiality and integrity elements of the capability-wide CP-9d allocation.

**Deployment Type:** Cloud (every copy is written under the Data domain's approved cryptographic baseline wherever it is produced and stored)

**Affected Components:** Backup/Archive Repository (the store whose in-transit and at-rest encryption is set and verified); Application/API (First-Party/Custom Application Code — the purpose-written export jobs whose output is most often written in the clear); AI/ML System (Self-Hosted Model — trained models and checkpoints the program holds itself, among the copies this outcome protects)

**External Dependencies:** Data domain's Key Management Plan (KMP) — Encryption Key Ownership and Control, Key Management Policies and Infrastructure, and Key Lifecycle Automation supply generation, rotation, distribution, destruction, and escrow for the keys protecting backup data; this outcome is a named consumer of that key material rather than a parallel key infrastructure.

**Security Impact:** High

###### RC-2.3: Backup Immutability and Redundancy

**Design Intent:** Configure write-once, read-many retention locks on cloud backup storage for the period each criticality tier requires, so that no account — including a fully privileged one — can delete or alter a copy before its retention expires, and maintain a second copy of each critical system's backup in a region or account that shares no failure domain with the primary, transferred within a window the recovery point objective can tolerate. Encryption without immutability still leaves an adversary the option of destroying what they cannot read.

**NIST Control Mapping:**
- **CP-9 (partial):** the availability element of CP-9d — that the copy still exists when called for — a disjoint slice of the base from the shared execution claim, since no enhancement in the CP-9 family describes a write-once retention lock.
- **CP-9(3) (full):** storage of backup copies in a facility or region not collocated with the operational system, the placement dimension of geographic redundancy.
- **CP-9(5) (full):** transfer of backup information to the alternate location within a period and at a rate consistent with the recovery time and recovery point objectives, the transit dimension distinct from placement.

**Deployment Type:** Cloud (the retention lock and the second, separately located copy are both properties the storage cloud environments provide can be configured to hold)

**Affected Components:** Backup/Archive Repository (the store the write-once retention policy is set on and the copies replicate from); Network Infrastructure (Private Connectivity/Dedicated Circuit — the path a replicated copy travels between facilities/regions); Compute (Cloud Account/Subscription/Tenant Boundary — a secondary sharing one tenant and one set of administrative credentials with the primary fails the separation test regardless of physical distance)

**External Dependencies:** Cloud provider secondary-region/availability domain — hosts the geographically separated backup copy this outcome replicates to and locks under retention.

**Security Impact:** High

##### RC-3: Recovery Readiness

###### RC-3.1: Recovery Objective Definition (RTO/RPO)

**Design Intent:** Set a recovery time objective and a recovery point objective for each system and data criticality tier in the program's cloud estate, derived from mission consequence rather than from what current tooling happens to deliver, and publish them as the figures the backup, replication, and failover designs are all measured against. Hold each figure against what recovery testing actually achieves, so the program's published objectives describe its capability rather than its preference.

**NIST Control Mapping:**
- **CP-2(3) (full):** the resumption of essential mission and business functions within a defined time period of contingency plan activation — the recovery time objective stated in the catalog's own words.
- **CP-9 (partial):** claimed as the recovery point objective, a further disjoint slice of the base since Rev 5 offers no dedicated RPO enhancement; the value otherwise appears only as a parameter consumed by other CP-9 enhancements.

**Deployment Type:** Cloud (an objective is owed to every tier the coverage baseline named, wherever the systems and data in that tier run in the program's cloud estate)

**Affected Components:** Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API (the surfaces the tiered systems and data occupy, each carrying a published RTO/RPO figure); AI/ML System (named explicitly as a population often left without an objective — the trained models a program would otherwise have to retrain)

**External Dependencies:** Manage pillar's Business Impact Analysis (BIA) — supplies the mission-consequence data these objectives are derived from.

**Security Impact:** High

###### RC-3.2: Backup Recovery Testing

**Design Intent:** Restore from real stored copies on a defined cycle against a sample drawn across the program's cloud backup workstreams, measure the elapsed time and the data actually lost, and compare both against the tier's published objective, scoping the test to include prerequisites such as the identity platform rather than assuming them available. Count a restoration that succeeded only because someone improvised around a missing procedure step as a test failure, since recording it as a pass conceals a procedure nobody can actually follow.

**NIST Control Mapping:**
- **CP-9(2) (full):** a sample of backup information placed in the restoration of selected system functions inside contingency plan testing; the framework's only citation of this enhancement.
- **CP-4 (partial):** component-level restoration testing, one of three disjoint test-scope/method slices of the base tracked jointly with the sibling Disaster Recovery Capabilities outcome; none is independently sufficient.

**Deployment Type:** Cloud (every cloud workstream's output is tested on the same terms, a restoration being proved against the stored copy wherever it was written)

**Affected Components:** Compute, Storage/Database, Application/API (the surfaces a sampled restoration is performed against and measured on); Identity Platform (reached because a restoration that cannot proceed without the identity platform is not a tested recovery path); AI/ML System (the model artifacts and serving stack restored and timed on the same terms as any other tier)

**External Dependencies:** Identity Platform and Data domain key management service — verified as restoration prerequisites within the test's scope rather than assumed available during a recovery.

**Security Impact:** High

###### RC-3.3: Disaster Recovery Capabilities

**Design Intent:** Maintain a secondary instance of each mission-critical cloud system, sited away from the primary and kept current enough to be activated without losing information or interrupting operations, and exercise that activation on a graduated cycle: a discussion-based walkthrough of the CP run cheaply and often, and a full-scale system-and-site exercise run less often at far higher cost. Drive every item either exercise exposes to a tracked change in a procedure, an architecture element, or the CP.

**NIST Control Mapping:**
- **CP-4 (partial):** the full-scale system-and-site method and the discussion-based method, two of three disjoint test-scope/method slices of the base tracked jointly with the sibling Backup Recovery Testing outcome.
- **CP-4(1) (full):** coordinating contingency plan testing with the organizational elements responsible for related plans.
- **CP-4(2) (full):** testing the plan at the alternate processing site, both to familiarize personnel with the facility and to evaluate its ability to support contingency operations.
- **CP-9(6) (full):** maintaining a redundant secondary system, not collocated with the primary, that can be activated without loss of information or disruption to operations.

**Deployment Type:** Cloud (a secondary instance sited away from the primary, and the graduated exercise that activates it, apply to every mission-critical system running in the cloud estate)

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Application/API (cited at the bare category, a standby capable of resuming the mission reproducing those surfaces whole); Identity Platform (Directory/Platform Core Infrastructure — narrower than the identity platform as a whole, what is stood up secondary being the directory and platform core)

**External Dependencies:** External service providers supporting failover operations — coordinated with during full-scale exercises per CP-4(1).

**Security Impact:** High

###### RC-3.4: Alternate Site and Telecommunications Readiness

**Design Intent:** Designate a secondary cloud region under a separate failure and administrative domain as the program's alternate processing site, put the agreements, equipment, access, and controls in place so the site can carry essential mission functions inside the tier's recovery time, and provision telecommunications to it over paths and providers that do not fail together with the primary. Verify that capacity, protection, and priority of service at the alternate are genuinely equivalent to the primary rather than nominally present, and note that a second availability zone within the same region does not satisfy the separation this outcome requires.

**NIST Control Mapping:**
- **CP-2(2) (full):** capacity planning covering information processing, telecommunications, and environmental support during contingency operations.
- **CP-6 (full):** the alternate storage site and the agreements permitting storage and retrieval of backup information.
- **CP-6(1) (full):** separation of the alternate storage site from the primary.
- **CP-6(2) (full):** configuring the storage site so recovery operations can meet the recovery time and recovery point objectives.
- **CP-6(3) (full):** the accessibility analysis for the storage site and the mitigations against an area-wide disruption.
- **CP-7 (full):** the alternate processing site, the agreements permitting transfer and resumption of essential functions, the equipment and supplies available there, and controls equivalent to the primary's.
- **CP-7(1) (full):** separation of the alternate processing site from the primary.
- **CP-7(2) (full):** accessibility of the processing site under the disruptions that would make it necessary.
- **CP-7(3) (full):** priority-of-service provisions written into the site agreements.
- **CP-7(4) (full):** preparing the site to be used as the operational site rather than merely reserved.
- **CP-8 (full):** the alternate telecommunications service supporting essential mission and business functions.
- **CP-8(1) (full):** priority-of-service provisions in the telecommunications agreements.
- **CP-8(2) (full):** elimination of single points of failure across the paths.
- **CP-8(3) (full):** separation of the primary and alternate providers.
- **CP-8(4) (full):** the providers' own contingency plans, written into the agreement negotiated here.
- **CP-8(5) (full):** the periodic test of the alternate telecommunications service, distinct from the site-level exercise the sibling Disaster Recovery Capabilities outcome runs.

**Deployment Type:** Cloud (the alternate is a second region under a separate failure and administrative domain; a second availability zone does not satisfy CP-6(1) or CP-7(1) for the same reasons the sibling capability records for its replication targets)

**Affected Components:** Compute, Storage/Database, Application/API (the surfaces the alternate has to carry for essential mission functions to run there rather than merely be planned for); Identity Platform (Directory/Platform Core Infrastructure — the directory and platform core the essential functions authenticate against); Network Infrastructure (the whole connectivity stack rebuilt at the alternate site, not the alternate circuit alone)

**External Dependencies:** Cloud provider secondary region (separate failure and administrative domain) — hosts the alternate processing site. Alternate telecommunications service provider(s) — contracted circuit(s) diverse in physical path, carrier, and building entry from the primary.

**Security Impact:** High

###### RC-3.5: Manual/Fail-Safe Operational Fallback Readiness

**Design Intent:** For each critical mission process carried by a cloud-hosted application, document how the process runs without that application, train the people who would have to run it that way, and settle in advance the observable conditions that trigger the fallback and the role authorized to declare and end it. An outage of a cloud-hosted mission application is answered here by a practiced process fallback rather than by anything the program can fail over on its own; degraded operation nobody has practiced is a paragraph in a plan.

**NIST Control Mapping:**
- **CP-2(5) (full):** the continuance of essential mission and business functions with little or no loss of operational continuity, sustained until full restoration at the primary.
- **CP-3 (full):** contingency training provided to personnel consistent with their assigned roles, within a defined period of assuming the role and at a defined recurring frequency thereafter.
- **CP-3(1) (full):** the simulated events the degraded-mode drills supply.

**Deployment Type:** Cloud (the outage of a cloud-hosted mission application is answered by a process fallback rather than by anything the program can fail over on its own)

**Affected Components:** Compute (stays at the bare category because a fallback is invoked by the loss of whatever carries the process, in any compute form); Application/API (First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS) — the mission application a manual procedure substitutes for)

**External Dependencies:** Cloud-hosted mission application/service (the program's own cloud-hosted service) — its outage is the trigger condition this outcome's fallback procedures respond to.

**Security Impact:** High

##### RC-4: Contingency Planning

###### RC-4.1: Contingency Plan (CP)

**Design Intent:** Consolidate the cloud estate's coverage baseline, recovery objectives and restoration priorities, critical assets and the essential functions they support, tested restoration procedures and manual fallbacks with their trigger conditions, alternate-region and telecommunications arrangements, coordination with related plans and external providers, information-sharing terms for a disruption, and the circumstances under which the program would not return to the primary region, into a single contingency plan (CP). Approve it, distribute it to the personnel and organizational elements it names, hold it under the marking and access restriction its content requires, and revise it as the determinations feeding it change.

**NIST Control Mapping:**
- **CP-1 (partial):** the contingency-specific procedures slice of the policy/procedure family; CP-1's dissemination and review clauses run alongside the CP-2 clauses this outcome also carries.
- **CP-2 (full):** the CP end to end — development and authoring, the contingency roster, the information-sharing determination, review/approval/distribution, and periodic review/revision — consolidating the determinations the domain's other outcomes produced rather than originating them.
- **CP-2(1) (full):** coordinating contingency plan development with the organizational elements responsible for related plans.
- **CP-2(6) (full):** the plan element covering transfer of essential functions to the alternate processing sites.
- **CP-2(7) (full):** the plan element covering coordination with external service providers.
- **CP-2(8) (full):** identifying the critical system assets supporting essential mission and business functions, read from the program's shared asset register rather than rated a further time.
- **CP-7(6) (full):** planning and preparing for circumstances that preclude a return to the primary site.
- **CP-10 (full):** providing for the recovery and reconstitution of the system to a known state within a period consistent with the recovery time and recovery point objectives — the known-state definition, restoration priority and sequence, and reconstitution steps.

**Deployment Type:** Cloud (the plan covers whatever the coverage baseline named, so it is authored, approved, and kept current for the program's cloud estate)

**Affected Components:** Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API (every component class the coverage baseline named carries a recovery objective, a restoration priority, and a procedure recorded in the plan); AI/ML System (the trained models and dataset snapshots held as a recovery population with a restoration priority of their own)

**External Dependencies:** Manage pillar's Business Impact Analysis (BIA) — supplies the critical-asset identification and mission-consequence basis for CP-2(8) and the plan's restoration priorities. Manage pillar's Security Policy Framework — holds the family-level contingency policy hierarchy this outcome's CP-1 (partial) claim operationalizes. Response domain's Incident Response Plan (IRP) — the coordination boundary between incident handling and the restoration this plan governs. Alternate site operator and telecommunications provider (external parties) — each holds the portion of the CP naming them, extracted and marked appropriately for distribution.

**Security Impact:** High rather than the Moderate its Respond-domain counterpart carries, on the baseline-compliance clause of the rating scale: CP-2 is drawn into every categorization tier's baseline, and no determination this domain made is assessable, or reachable during the disruption it was made for, without this document.

### Manage (Mission Assurance Management)

#### GV: Governance

Scope basis: JSIG/CNSSI 1253 HMM, with controls selected per-value under CNSSI 1253 rather than a collapsed single baseline; Cloud-only deployment; components per the Program Scope Profile. Governance outcomes are broadly applicable by design; only GV-3.4 (Hardware and Firmware Provenance Verification) is excluded outright, its own Deployment Type explicitly excluding Cloud. All other GV-1 through GV-5 outcomes remain in scope, narrowed to the in-scope component/deployment subset below. No purely personnel/physical-security outcome was found in this domain file; where an outcome interfaces with the PSO boundary (e.g., appointment-letter conferral, rules-of-behavior sanctions, FOCI mitigation), that interface is noted but the PSO's own personnel/physical function is not folded into this SADD's tables.

##### GV-1: Security Governance Structure

###### GV-1.1: Security Policy Framework

**Design Intent:** Establish the program's tiered policy/standard/procedure hierarchy, map each document to the JSIG-tailored control families it satisfies, and fix the taxonomy and scope/applicability statements that determine which policy binds which system, enclave, and population. This hierarchy is the document tree every plan-type deliverable in Protect and Operate hangs beneath; the policies it produces become evidence only through the JSIG traceability artifact and the SSP.

**NIST Control Mapping:**
- PM-1 (partial) — program-wide policy hierarchy and control-family mapping; role/coordination and periodic-review clauses are split to sibling outcomes.
- AC-1 (partial) — policy tier paired with the Identity domain's Account Management Plan (AMP), which holds the procedures.
- CM-1 (partial) — policy tier paired with the Device and Infrastructure domain's Configuration Management Plan (CMP).
- RA-1 (partial), SI-1 (partial) — policy tier paired with the Vulnerability and Patch Management Plan (VPMP).
- SC-1 (partial) — policy tier paired with the Data domain's Key Management Plan (KMP).
- MP-1 (partial) — policy tier paired with the Data domain's Media Protection Policy and Procedures.
- IR-1 (partial) — policy tier paired with the Response domain's Incident Response Plan (IRP).
- CP-1 (partial) — policy tier paired with the Recovery domain's Contingency Plan (CP).
- AT-1 (partial), AU-1 (partial), CA-1 (partial), IA-1 (partial), PL-1 (partial), SA-1 (partial), SR-1 (partial) — policy tier claimed alone; each has no procedures counterpart yet and is tracked as a recorded framework gap.

**Deployment Type:** Cloud (one of the five environments this policy hierarchy is written to reach; the source draws no cloud-specific carve-out — the framework's stated concern is that a hierarchy written only around the enterprise IT estate leaves other enclaves ungoverned, which does not apply once non-cloud environments are out of scope).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (Virtual Desktop Infrastructure (VDI), Privileged Access Workstation (PAW) only), Application/API, AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** High on the baseline-compliance clause of the rating scale; every policy-and-procedures control cited here is drawn into every categorization tier's baseline.

###### GV-1.2: Security Roles and Responsibilities

**Design Intent:** Name the security functions the program requires, including the ISSO, ISSM, ISSE, and AO roles JSIG uses; state each role's accountabilities and independent decision authority; and bind every function to a named position through a responsibility matrix that separates who performs work from who approves it. Review the matrix on a cadence, since role structures decay through reorganization faster than any other governance artifact.

**NIST Control Mapping:**
- PM-1 (partial) — identification and assignment of roles, responsibilities, and coordination among organizational entities (the slice the Security Policy Framework claim left here).
- PM-2 (partial) — the definitional/assignment half of the appointment obligation: that a role exists, its accountability, and the position holding it; conferral itself is the sibling Appointment Letters' claim.

**Deployment Type:** Cloud (accountability is assigned across whatever the program operates; the source's concern about the control-system estate sitting outside the security organization does not apply once OT/ICS is out of scope).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** High, because an unassigned control has no implementer, and PM-2 applies at every categorization tier.

###### GV-1.3: ISSO/ISSM Appointment Letters

**Design Intent:** Issue signed appointment letters naming the individual, role, covered systems/boundary, conferred authority, and effective date, and maintain a register of every letter in force. Reissue and terminate letters on personnel change so the register and the responsibility matrix never disagree about who currently holds a role; letters in force feed the Body of Evidence (BOE) Compilation.

**NIST Control Mapping:**
- PM-2 (partial) — the conferral-and-currency slice of the appointment obligation, disjoint from Security Roles and Responsibilities' definitional slice; where an organization-level senior official is appointed above the program, that letter is filed in this register rather than reissued.

**Deployment Type:** Cloud (every appointment letter names the boundary it covers; the program's cloud footprint has an ISSO or ISSM accountable for it).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — the accountability itself is established by the sibling outcome and visible in the responsibility matrix; this outcome's contribution is currency and provability of the record. Its activities are nonetheless Level 1, since a package without current appointment letters will not be accepted.

###### GV-1.4: Security Governance and Steering Committee

**Design Intent:** Charter a governance and steering committee with named membership, stated decision authority, and a standing meeting cadence to adjudicate cross-team decisions no single engineering element can settle. Hold it to a tracked record of every decision and action item, and give leadership a posture view current enough to decide against real numbers — this is the program's risk executive function in practice.

**NIST Control Mapping:**
- PM-29 (partial) — establishing a risk executive function with an organization-wide view and consistent risk management; the Senior Accountable Official for Risk Management appointment made above the program is recorded in the charter rather than performed here.
- PM-6 (partial) — leadership-facing measures of performance via the posture dashboard, scoped to the program-level rollup rather than the underlying registers.

**Deployment Type:** Cloud (the committee's remit is the program as a whole rather than any one surface).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) — reserved decision authority the committee cannot itself exercise, and the recipient of matters escalated beyond the committee's authority.

**Security Impact:** Moderate — the committee changes how quickly and defensibly decisions are made rather than closing a technical exposure; a program without one still has the AO and the ISSM as decision authorities.

###### GV-1.5: Configuration Control Board

**Design Intent:** Charter a configuration control board, distinct from the asset-level review work it oversees, to coordinate the change-review processes already performed elsewhere — compute/storage/application changes, network resource configuration, and system-prompt governance — under one standing body with named membership, decision authority, and a tracked record of coordinated changes and escalations.

**NIST Control Mapping:**
- CM-3 (partial) — the coordination clause of configuration change control: a configuration change control element (board) that convenes at a defined frequency, disjoint from the review/approve/document/test clauses held by the asset-scoped outcomes it coordinates.

**Deployment Type:** Cloud (the board's environments match the union of the asset-scoped processes it coordinates; the source's own scope already excludes the OT/ICS estate for this outcome).

**Affected Components:** Compute, Storage/Database, Application/API (cited at the parent level, matching the asset-scoped change-control processes coordinated); Routing/Switching Fabric, Network Firewall (the network-centralization surface those processes reach); Prompt/Instruction Layer (the AI sub-value routed here via system-prompt governance).

**External Dependencies:** Authorizing Official (AO) — recipient of changes escalated above the board's authority threshold.

**Security Impact:** Moderate, on the same basis as the Steering Committee — the board changes how defensibly a change decision is made rather than closing a technical exposure on its own.

###### GV-1.6: Zero Trust Maturity Assessment and Roadmap

**Design Intent:** Assess the program's current maturity against each pillar of the DoW zero trust reference architecture, identify the gap to the required target level, and sequence closure work into a roadmap with owners, dependencies, and dates. Reassess on a cadence so the roadmap reflects delivered capability rather than a once-projected aspiration.

**NIST Control Mapping:**
- None (no control claimed) — no SP 800-53 Rev 5 control describes maturity self-assessment against an external reference architecture or a roadmap toward a target maturity level; the gaps this outcome surfaces become work items in Protect/Operate outcomes that do carry citations.

**Deployment Type:** Cloud (the reference architecture's pillars assume the identity, device, network, application, and data posture the program's cloud estate presents).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API (AI/ML System and OT/ICS Device are excluded in the source text itself, the pillars assuming a posture neither the model-serving path nor a fielded controller presents).

**External Dependencies:** DoW Zero Trust Strategy / Reference Architecture — the external target model the program's maturity is measured against.

**Security Impact:** Moderate.

##### GV-2: Policy and Awareness

###### GV-2.1: Policy Lifecycle Management

**Design Intent:** Run the workflow that carries a security policy from draft through review, approval, publication, and retirement; hold every document to a review cadence and event-driven revision triggers; publish through a version-controlled, reachable repository; and encode the checkable subset of policy as machine-enforceable rules.

**NIST Control Mapping:**
- PM-1 (partial) — periodic review, update, and protection of the program's security policy (the slice Security Policy Framework left here).

**Deployment Type:** Cloud (drafting, review, retirement, and publication run identically wherever the program operates).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** High on the baseline-compliance clause of the rating scale; PM-1 is drawn into every categorization tier's baseline, and a policy tier nobody has revised undermines every family-level claim resting on it.

###### GV-2.2: Policy Exception Management

**Design Intent:** Open a route by which a system owner requests a bounded, time-limited deviation from a specific policy requirement; assess each request for the risk it creates and route approval to an authority proportionate to that risk; record every granted exception with scope, compensating measures, and expiration; and enforce expirations and report on the population as a signal of where policy and operational reality disagree.

**NIST Control Mapping:**
- None (no control claimed) — no SP 800-53 Rev 5 control takes exception/waiver management as its subject; a deviation that reaches expiration unmet becomes a POA&M item rather than a renewed exception. The register's value to the control mapping is indirect: it is the fastest way to find controls whose SSP implementation statements no longer describe what is deployed.

**Deployment Type:** Cloud (a deviation can be requested against any requirement in the tailored set, so intake, approval ladder, and register are open to every system owner regardless of hosting).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — the outcome closes no technical exposure of its own, but without it deviations still happen and simply become invisible.

###### GV-2.3: Security Awareness and Training Program

**Design Intent:** Give every person with access a general literacy curriculum at onboarding and annually thereafter, covering social engineering, insider-threat indicators, and anomalous activity recognition and reporting. Add role-based curricula for higher-consequence populations, and reconcile completion against the access roster so the obligation is enforceable rather than merely offered.

**NIST Control Mapping:**
- AT-2 (full) — the general literacy training obligation.
- AT-2(1) (full) — simulated social-engineering exercise, run as part of literacy training.
- AT-2(2) (full) — recognizing and reporting insider threat indicators, a content dimension of the baseline curriculum.
- AT-2(3) (full) — recognizing and reporting social engineering and social mining.
- AT-2(4) (full) — recognizing and reporting suspicious communications and anomalous system behavior.
- AT-3 (full) — general role-based training obligation, claimed here by prior reservation from Response domain team-training outcomes.
- AT-4 (full) — documentation, monitoring, and retention of individual training activity.

**Deployment Type:** Cloud (the general literacy obligation attaches to every person with access wherever the program operates, and role-based curricula are written per estate).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** High on the baseline-compliance clause of the rating scale; AT-2, AT-3, and AT-4 are each drawn into every categorization tier's baseline.

###### GV-2.4: Rules of Behavior and Acceptable Use Policy

**Design Intent:** Author rules of behavior and acceptable-use provisions covering information/system usage, restrictions on external sites and social media, and prohibition on reusing organization-issued identifiers elsewhere. Collect a documented acknowledgment before access is authorized, re-collect on cycle and on revision, and give non-acknowledgment and violation a defined escalation path.

**NIST Control Mapping:**
- PL-4 (full) — establishing/providing the rules, collecting and re-collecting acknowledgment, and reviewing/updating them.
- PL-4(1) (full) — the acceptable-use provisions: restrictions on social media, external sites, public posting, and reuse of organization-provided identifiers/authenticators.

**Deployment Type:** Cloud (one rules set binds every person with access to anything the program operates; acknowledgment gates provisioning identically wherever the accessed systems are hosted).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Program Security Officer (PSO) — any personnel action or sanction arising from a violation runs through the PSO's own process under JSIG rather than this outcome's escalation workflow.

**Security Impact:** High on the baseline-compliance clause of the rating scale; PL-4 is drawn into every categorization tier's baseline, and an unacknowledged rule set is what an adverse action against a user founders on.

##### GV-3: Third-Party and Supply Chain Governance

###### GV-3.1: Vendor Security Risk Assessment

**Design Intent:** Assess each vendor in the program's general supplier population against a defined security questionnaire; tier the population so assessment depth and reassessment frequency follow the consequence of a vendor's compromise rather than contract value; and drive findings to a tracked disposition so a supplier decision is reviewable later.

**NIST Control Mapping:**
- PM-30(1) (partial) — prioritization and assessment of suppliers of critical or mission-essential products/services.
- SR-6 (partial) — the general-supplier-population assessment and its recurring review, disjoint from three AI-specific SR-6 claimants elsewhere in the framework.
- CM-8 (partial) — inventory of the self-hosted third-party and vendor-hosted application population not reached by the program's first-party application registry.

**Deployment Type:** Cloud (the supplier population supplies the whole estate the program operates in this deployment).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System; Self-Hosted Third-Party Application (COTS) — cited specifically for the application-registration activity's CM-8 slice.

**External Dependencies:** Suppliers/Vendors (general population) — subject of the questionnaire, assessment evidence, and tiering. DCSA — issuer of FOCI mitigation instruments (Special Security Agreement, Board Resolution, Voting Trust, Proxy Agreement) recorded here as a risk-tiering input.

**Security Impact:** Moderate rather than High — the assessment informs and constrains a supplier decision without preventing anything itself; the compensating position is that anything a vendor delivers still passes the program's technical acceptance gates.

###### GV-3.2: Contract Security Requirements

**Design Intent:** Maintain the library of standard security clauses the program's acquisitions draw from; verify that each executed contract and subcontract actually carries the clauses its scope requires; and monitor supplier performance against those obligations for the life of the agreement — the single instrument through which any requirement in this framework reaches a party outside the program's authority.

**NIST Control Mapping:**
- SA-1 (partial) — acquisition-family procedures counterpart to the Security Policy Framework's policy tier.
- SA-4 (partial) — the contractual instrument carrying documentation requirements, security/privacy/supply-chain responsibility allocation, and acceptance criteria into an acquisition.
- SA-9 (partial) — external system service provider compliance with program security requirements, provider-oversight/user-role definition, and general compliance monitoring.
- SR-3(3) (full) — verifying sub-tier flow-down of contract clauses into subcontracts.
- SR-5 (partial) — the contract-tools element of acquisition strategies against supply chain risk.
- SR-8 (full) — agreements/procedures with suppliers for notification of supply chain compromises and audit results.

**Deployment Type:** Cloud (an acquisition can be for anything the program operates in this deployment; the clause library, flow-down check, and compliance monitoring attach to the agreement rather than any one asset class).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Suppliers/Vendors and their subcontractors — counterparties to the clause library, flow-down verification, and compliance monitoring.

**Security Impact:** High on the baseline-compliance clause of the rating scale; SA-4 is drawn into every categorization tier's baseline, and a control the program cannot enforce against a supplier by any other means is enforceable only through this outcome or not at all.

###### GV-3.3: Supply Chain Risk Assessment and Dependency Mapping

**Design Intent:** Run the standing, organizational supply chain risk assessment across acquired software and hardware; map the components, services, and vendors mission-essential functions depend on so single-source and concentration exposure is visible before it is load-bearing; and drive findings to a tracked disposition, distinct from the per-component checks the build pipeline performs on manifest change.

**NIST Control Mapping:**
- PM-30(1) (partial) — identification of suppliers of critical or mission-essential technologies, products, and services.
- RA-3(1) (partial) — the general supply chain risk assessment across acquired software/hardware and its update on significant change.
- SR-3 (partial) — the standing process to identify and address supply chain weaknesses and document the selected supply chain processes and controls.

**Deployment Type:** Cloud (the assessment covers whatever the program acquires within this deployment).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Suppliers/Vendors (including multi-tier/upstream manufacturers) — subject of the dependency and concentration mapping.

**Security Impact:** Moderate — the assessment produces visibility and prioritization rather than an enforcement mechanism; enforcement lives in the sibling contract and provenance outcomes.

###### GV-3.5: Supply Chain Risk Management Plan (SCRM)

**Design Intent:** Author the SCRM as the capability's governing deliverable, consolidating vendor assessment criteria, contract clause and flow-down standards, the supply chain risk assessment method and dependency picture, and sourcing/inspection/disposal requirements, together with the team that leads the work. Approve, distribute, protect, and revise it as the determinations feeding it change — a program that made every determination and recorded none of them has, from the AO's position, made none of them.

**NIST Control Mapping:**
- PM-30 (partial) — the program-level supply chain risk management strategy (appetite, mitigation approach, and owning roles).
- SR-1 (partial) — supply-chain-family procedures counterpart to the Security Policy Framework's policy tier.
- SR-2 (full) — developing, reviewing/updating, and protecting the SCRM.
- SR-2(1) (full) — constituting the supply chain risk management team.

**Deployment Type:** Cloud (the plan governs acquisition for whatever estate the program fields within this deployment).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Suppliers/Vendors — subject of the consolidated plan's sourcing, contractual, and disposition requirements.

**Security Impact:** High on the baseline-compliance clause of the rating scale; SR-2 and SR-2(1) are both drawn into every categorization tier's baseline, and every determination this capability made is reachable only through this document.

*Note: GV-3.4 (Hardware and Firmware Provenance Verification) is excluded from this SADD. Its Deployment Type explicitly excludes Cloud — "a cloud-hosted system's underlying hardware is the provider's and is neither procured, received, nor inspected by the program" — and its own guidance directs that provider hardware supply chain risk is reached instead through GV-3.1 (Vendor Security Risk Assessment), which remains in scope above.*

##### GV-4: AI/ML Governance

###### GV-4.1: AI/ML Use Case Inventory

**Design Intent:** Maintain the authoritative inventory of AI/ML use cases the program operates or has proposed, fed by engineering intake and by active discovery of work already underway, and assign each entry a risk tier from documented criteria covering mission consequence, data sensitivity/authority, human oversight, and autonomy. Reassess the inventory and its tiers on a cadence, since a use case's tier moves with purpose, data, or autonomy rather than with code.

**NIST Control Mapping:**
- PM-5 (partial) — the AI/ML slice of the organization-wide system inventory, with defined-frequency update.
- PM-11 (partial) — determination of information protection needs arising from AI/ML-enabled mission processes (the tier criteria).
- RA-3 (partial) — the mission/business-process-level risk assessment tier for a use case, performed before a model is selected or a system exists to score.

**Deployment Type:** Cloud (a use case reaching a fielded decision path in the program's cloud estate owes the same inventory entry and tier as any other environment).

**Affected Components:** AI/ML System (parent level, spanning every hosting, training-state, retrieval, and interface form); First-Party/Custom Application Code (the program's own application a use case is built into); Self-Hosted Third-Party Application (COTS) (rests on the discovery activity alone, hunting for vendor-enabled AI inside an already-owned product).

**External Dependencies:** Cloud AI service providers and vendors whose products embed AI features — the source population the discovery activity searches (procurement records, cloud AI service usage, vendor-enabled features) for AI/ML use never submitted through engineering intake.

**Security Impact:** Moderate — the inventory and its tiers direct where the AI/ML domain's controls are applied without enforcing anything themselves; PM-5 and PM-11 are not allocated to any SP 800-53 baseline, while RA-3 is contributed to here rather than fully satisfied.

###### GV-4.2: Program-Level AI Threat Assessment

**Design Intent:** Assess the program's AI estate as a whole, as one architecture with one set of trust zones and external interfaces, against the taxonomy the AI/ML domain's threat modeling has adopted. Map system boundaries, data flows, trust zones, and external interfaces drawn from the SADD; rank findings by likelihood and impact; and revise whenever a new data domain, deployment path, or external interface materially changes the architecture. Route the result to the ISSO and the AI/ML Governance Review Board, into the AO's evidence package, and to the outcomes it informs.

**NIST Control Mapping:**
- RA-3 (partial) — the organization-tier AI risk assessment: an aggregate, architecture-wide view no per-model or per-use-case assessment produces by construction.

**Deployment Type:** Cloud (matches the sibling AI/ML Use Case Inventory's footprint, assessing the same AI population at a different tier).

**Affected Components:** AI/ML System, First-Party/Custom Application Code (the sibling inventory's components less the COTS discovery-only population, since this outcome maps the architecture the SADD describes rather than performing discovery).

**External Dependencies:** MITRE ATLAS threat taxonomy — the external, adopted taxonomy the program-level threat ranking is assessed against.

**Security Impact:** Moderate — this assessment directs where threat modeling, red teaming, and risk tolerance work concentrate without detecting, containing, or removing anything itself.

###### GV-4.3: Responsible AI Policy and Principles

**Design Intent:** Author the responsible AI policy stating the program's commitments on fairness and unwanted bias, transparency about AI participation in decisions, accountability for model output, and safety/human oversight, expressed specifically enough that a reviewer can test a design against it. Trace each commitment to the technical control that enforces it, then publish through the program's existing policy machinery to the populations whose decisions it constrains.

**NIST Control Mapping:**
- None (no control claimed) — no SP 800-53 Rev 5 control takes responsible AI principles as its subject; the framework has no AI control family for the policy tier to attach to. The principle-to-control mapping activity is what converts each commitment into named AI/ML domain outcomes that do carry citations, and a principle left with nothing behind it is a recorded gap.

**Deployment Type:** Cloud (a principle written only around the enterprise-hosted model estate would leave other estates ungoverned, which the source's applicability concern addresses; that concern does not bear once other environments are out of scope).

**Affected Components:** AI/ML System (parent level, binding the whole model estate); First-Party/Custom Application Code (the program's own application a disclosure or human-oversight commitment is designed into).

**External Dependencies:** Departmental (DoW) Responsible AI directive — where the program is bound by such a directive, this policy is an obligation the program already carries rather than a discretionary improvement, which the source records as raising the outcome's maturity requirement.

**Security Impact:** Moderate — the outcome closes no exposure of its own; it prevents ad hoc, unrecorded fairness/transparency/oversight decisions being made case by case.

###### GV-4.4: AI/ML Governance Review Board

**Design Intent:** Charter the board that adjudicates AI/ML use cases, with membership from mission, security, legal, privacy, and data science, stated decision authority, and a committed turnaround fast enough that teams submit rather than route around it. Decide each use case against the responsible AI policy and its assigned tier — approve, approve with named conditions, or reject — and track every decision and condition to verified closure.

**NIST Control Mapping:**
- PM-11 (partial) — reviewing and revising mission/business processes until an achievable set of protection needs is obtained (conditioned approvals: a human-review step inserted, a data source withdrawn, autonomy capped).
- PM-6 (partial) — the AI/ML Governance Posture Report as the AI/ML-estate feeder view into leadership reporting.

**Deployment Type:** Cloud (the board adjudicates whatever the program proposes within this deployment).

**Affected Components:** AI/ML System (parent level); First-Party/Custom Application Code (the application a conditioned approval's human-review step or autonomy cap is built into).

**External Dependencies:** Authorizing Official (AO) — recipient of decisions the board recommends rather than makes itself, and of residual risk the board cannot accept at its own table.

**Security Impact:** Moderate — the board changes which use cases exist and on what terms rather than closing a technical exposure; a program without one still has the AI/ML domain's intake and certification gates.

###### GV-4.5: AI/ML Regulatory Mapping (NIST AI RMF, DoD RAI)

**Design Intent:** Identify which AI-specific frameworks, directives, and departmental policies bind the program, decompose each into discrete requirements, and map every requirement to the outcomes and controls that satisfy it, recording what is left over as an owned gap. Keep the traceability current in both directions and re-run the analysis when an instrument is revised or a new one reaches the program — the fastest-moving obligation set the program carries.

**NIST Control Mapping:**
- None (no control claimed) — no SP 800-53 Rev 5 control takes conformance to an external framework as its subject; requirement rows produced here join the Compliance domain's combined Regulatory Compliance Mapping register rather than a second one kept here.

**Deployment Type:** Cloud (an AI obligation attaches to what a model does rather than to where it runs).

**Affected Components:** AI/ML System (parent level); First-Party/Custom Application Code (the program's own application a disclosure or human-oversight requirement lands in).

**External Dependencies:** NIST AI Risk Management Framework (AI RMF) and DoD/DoW Responsible AI (RAI) directives and other AI-specific instruments — the external obligation set this crosswalk is maintained against.

**Security Impact:** Low — the substantive obligations this crosswalk identifies are implemented by outcomes elsewhere that carry their own ratings; what is added here is the ability to answer an external question rather than a change in posture.

###### GV-4.6: AI/ML Vendor/Model Risk Assessment

**Design Intent:** Take the findings the AI/ML domain's model-selection, label-integrity, and foundation-model-API assessments produce, together with the general vendor security baseline, and place each AI/ML supplier and adopted model in an organizational risk tier measured against the program's tolerance. Decide for every open finding whether the program requires a supplier fix, builds a compensating control, carries the residual, or stops using the supplier or model, and track that decision to a recorded disposition.

**NIST Control Mapping:**
- RA-7 (partial) — responding to the technical assessments' findings in accordance with the program's risk tolerance, a slice disjoint from the framework's other risk-response outcomes.
- CM-8 (partial) — inventory of the vendor-hosted and supplier-delivered model population not reached by the self-hosted model registry.

**Deployment Type:** Cloud (the program's mainstream hosting footprint, where a vendor-hosted model endpoint and a supplier-delivered model run by the program are both routine and both raise findings needing disposition).

**Affected Components:** Third-Party API Model, Self-Hosted Model, Foundation Model (the three acquired-model populations a supplier finding attaches to); Third-Party Runtime Service Dependency (the vendor-hosted model endpoint a fielded application calls at request time).

**External Dependencies:** AI/ML suppliers, model producers, and foundation-model API vendors — subject of the risk tiering, disposition decisions, and registration.

**Security Impact:** Moderate — the decisions made here direct and bound a supplier relationship without verifying anything themselves; verification is held by the four upstream assessments, and any carried residual is recorded and expired in the Risk domain.

##### GV-5: Authorization Management

###### GV-5.1: Security Architecture and Design Document (SADD)

**Design Intent:** Apply the framework against the AO-scoped requirement set to produce the SADD — the missing design step between control selection and implementation — grouping tailored controls into coherent subsystems, settling the architecture across the program's environments, and building in the automation and posture-visualization disciplines no single control family owns. Approve it, and revise it whenever the requirement set is retailored or the fielded estate diverges from what it describes, since every other artifact in this capability derives from it.

**NIST Control Mapping:**
- PL-8 (full) — developing an architecture describing the confidentiality/integrity/availability approach, its enterprise-architecture integration, and its external dependencies; reviewing/updating it on a defined frequency; and propagating architecture changes into the implementation plan and SSP.
- PL-8(1) (full) — allocating controls to architectural layers so they operate in a coordinated, mutually reinforcing manner.
- PM-7 (partial) — conformance with an organization-wide enterprise architecture where one exists above the program.

**Deployment Type:** Cloud (the SADD spans the whole authorization boundary by construction; one written only against a subset would leave part of the boundary designed by nobody).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) — retailoring or overlay decisions that trigger a SADD revision.

**Security Impact:** High — PL-8 is drawn into the Moderate and High baselines, and a program without a SADD ends up with controls implemented reactively and component by component with no one having reasoned about how they interact.

###### GV-5.2: Security Implementation Plan

**Design Intent:** Work the SADD through with performer engineers, choosing the actual tools, cloud services, or products that realize each outcome, tailoring each choice to its landing environment, and sequencing rollout against funding, dependency, and schedule constraints. Approve the result and keep it current as products are substituted and sequencing slips — this, not the SADD, is the plan whose outcomes become issue-tracker stories.

**NIST Control Mapping:**
- None (no control claimed) — no SP 800-53 Rev 5 control takes product selection and rollout sequencing as its subject; the SSP holds the realized record (PL-2) and the SADD holds the design (PL-8), leaving this plan's own subject unmapped.

**Deployment Type:** Cloud (the plan sequences the whole SADD within this deployment).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Selected commercial tool, cloud-service, and product vendors — subject of the product-selection decisions this plan records.

**Security Impact:** Moderate — the plan chooses and orders rather than defines or enforces; a program without one still builds to the SADD, just in whatever order each team reaches its own work.

###### GV-5.3: System Security Plan (SSP)

**Design Intent:** Author the plan defining the system's components and operational context, naming security-role holders, identifying information types processed/stored/transmitted, carrying the categorization and its rationale, naming the baseline and overlays in force, and describing how every control in the tailored set is implemented or planned. Obtain AO (or designated representative) approval before it governs, distribute it, protect it, and update it whenever a statement in it becomes untrue.

**NIST Control Mapping:**
- PL-2 (full) — developing the plan's contents, securing AO approval and distribution, reviewing/updating on a defined frequency and on system/environment/assessment-finding change, and protecting it from unauthorized disclosure/modification.
- PL-1 (partial) — planning-family procedures counterpart to the Security Policy Framework's policy tier.
- PL-7 (partial) — concept-of-operations content (mission use, operational environment, key role holders) carried as a section within the plan.

**Deployment Type:** Cloud (the SSP covers the whole authorization boundary within this deployment).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) or designated representative — approval required before the plan governs.

**Security Impact:** High on the baseline-compliance clause of the rating scale; PL-2 and PL-1 are both drawn into every categorization tier's baseline, and this is the single document an assessor reads to learn what the program claims to have done.

###### GV-5.4: Information Categorization and Selection Checklist (ITCSC)

**Design Intent:** Enumerate every information type the system processes, stores, and transmits, working from the NIST SP 800-60 catalog and the CNSSI 1253 values for national security systems, and record a provisional confidentiality/integrity/availability impact value with rationale for each type. Refresh the checklist when the system takes on a new data source, mission, or user population, since a type that entered unrecorded is a type the categorization above it never saw.

**NIST Control Mapping:**
- RA-2 (partial) — the information half of categorization: enumerating information types and assigning their provisional impact values, disjoint by lifecycle stage from the system-level categorization.

**Deployment Type:** Cloud (information types attach to the system rather than to a hosting choice).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** NIST SP 800-60 information-type catalog and CNSSI 1253 national security system values — the external catalogs the checklist is built from.

**Security Impact:** High on the baseline-compliance clause of the rating scale; RA-2 is drawn into every categorization tier's baseline, and every control selection the program makes is computed from what this checklist contains.

###### GV-5.5: Security Categorization

**Design Intent:** Determine the system-level confidentiality, integrity, and availability impact levels from the ITCSC's provisional values, applying the program's aggregation rule and documenting any departure from a straight high-water mark. Record the result and rationale in the SSP, obtain AO review and concurrence, and reassess when a change to the system's information, mission, or exposure would move a level.

**NIST Control Mapping:**
- RA-2 (partial) — the system half of categorization, plus documenting the result and rationale in the SSP and verifying AO review/approval.
- PL-10 (partial) — baseline selection driven directly by the categorization determined here.

**Deployment Type:** Cloud (a categorization is issued against the system as a whole).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) or designated representative — review and concurrence on the categorization before it is used to select the control baseline.

**Security Impact:** High on the baseline-compliance clause of the rating scale; RA-2 and PL-10 are both drawn into every categorization tier's baseline, and a categorization set wrong propagates into every control the program does and does not implement.

###### GV-5.6: System Validation Letter

**Design Intent:** Draft the letter in which the program's security authority attests, against named evidence, that the system was implemented per its approved design and documented control implementations, and that its Body of Evidence is complete and accurate. Submit it to the AO/DAO on the program's established path, track it to a recorded response, and reissue it when a system change invalidates the attestation.

**NIST Control Mapping:**
- None (no control claimed) — the validation letter is a JSIG-side instrument rather than a catalog control subject; every fact it asserts is evidenced elsewhere under its own citation.

**Deployment Type:** Cloud (the letter attests to the whole authorization boundary; one silently attesting only to a subset is the failure it exists to prevent).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) or Designated Authorizing Official (DAO) — recipient and adjudicator of the submitted letter.

**Security Impact:** Moderate — the letter closes no exposure of its own, but it is the point at which a named individual becomes accountable for the accuracy of the package; a program without it distributes that accountability to nobody.

###### GV-5.7: System Interconnection Agreements (ISA/MOU/MOA)

**Design Intent:** Identify every external system the program exchanges information with; document each connection's interface characteristics, security/privacy requirements and controls on either side, party responsibilities, and the impact level of what crosses; put every exchange under a signed instrument; and review/renew agreements on a fixed cadence so no exchange runs under unexamined terms.

**NIST Control Mapping:**
- CA-3 (full) — approving/managing exchanges through agreements, documenting interface characteristics and responsibilities, and reviewing/updating agreements at a defined frequency.
- CA-3(7) (partial) — identifying transitive downstream exchanges reachable through the documented connections.

**Deployment Type:** Cloud (an exchange with an external system is documented and put under signed instrument wherever the program's connected estate runs, per the source's Cloud/On-Premises/Hybrid line).

**Affected Components:** Remote Access/VPN Gateway (vendor support tunnels and third-party entry points); Private Connectivity/Dedicated Circuit (routine system-to-system exchange paths); Cross-Domain/Boundary Transfer (accredited transfer mechanisms); Object/File Storage (file-drop connections); External/Federated Trust (cross-organizational identity relationships); API/Interface Contract (the declared interface an agreement's terms are written against).

**External Dependencies:** External connected systems' owning organizations — signatories to interconnection agreements and counterparties for interface terms, responsibilities, and notification obligations.

**Security Impact:** High on the baseline-compliance clause of the rating scale; CA-3 is drawn into every categorization tier's baseline, and an undocumented exchange is an uncontrolled path into and out of the boundary that no internal control compensates for.

###### GV-5.8: Authorization to Operate (ATO) Process

**Design Intent:** Assemble the authorization package from the artifacts this capability and the Risk and Compliance domains produce, submit it on the program's established path, and drive it through the AO's risk determination to a recorded decision. Track every condition and POA&M item the decision rests on to verified closure, so what the program is permitted to do and on what terms stays legible.

**NIST Control Mapping:**
- CA-6 (partial) — assigning the authorizing official, accepting inherited common controls, and authorizing the system before it commences operations (the first four elements of the control; the update-frequency element belongs to Ongoing Authorization).
- PM-10 (partial) — managing the system's security/privacy state through the authorization process and integrating it into organization-wide risk management.

**Deployment Type:** Cloud (an authorization is granted over the whole boundary at once).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) — adjudicator of the package and source of the risk determination.

**Security Impact:** High on the baseline-compliance clause of the rating scale; CA-6 is drawn into every categorization tier's baseline, and this is the outcome without which no other outcome in the framework is permitted to operate.

###### GV-5.9: Body of Evidence (BOE) Compilation

**Design Intent:** Inventory the artifacts the authorization package must contain, collect each from the outcome that owns it, and check the set for completeness, currency, and internal consistency before packaging. Version the result as a single reviewable submission so what was sent, when, and against which revision of each artifact stays recoverable afterward — drawing a dated subset from the Compliance domain's continuing evidence repository rather than duplicating it.

**NIST Control Mapping:**
- None (no control claimed) — this outcome collects and packages rather than assesses or authors; every artifact in the package carries its own citation from the outcome that produced it, and claiming a control here would count those contents a second time.

**Deployment Type:** Cloud (the package covers the whole boundary within this deployment).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) — defines the package requirements the compiled BOE must satisfy.

**Security Impact:** Moderate — no exposure is closed here and every fact in the package is evidenced elsewhere, but an incomplete or internally inconsistent package is the most common reason an authorization decision is delayed.

###### GV-5.10: Security Controls Traceability Matrix (SCTM)

**Design Intent:** Build a matrix carrying every control in the tailored set to the implementation that satisfies it, the component or outcome providing it, its inheritance status, and its supporting evidence, so a reviewer can traverse the set row by row. Validate it against the SSP so the two never disagree, and update it whenever the tailored set or an implementation changes.

**NIST Control Mapping:**
- None (no control claimed) — PL-2's control-implementation-description clause is held by the SSP; this outcome's contribution, reconciling the framework's design-level mapping against the SSP's implementation record, has no Rev 5 control taking that reconciliation as its subject.

**Deployment Type:** Cloud (the matrix spans the tailored set entire within this deployment).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate — it makes the program's control coverage checkable without implementing or verifying anything itself; the compensating position is the SSP, which carries the same information more slowly.

###### GV-5.11: Ongoing Authorization

**Design Intent:** Feed the program's continuous monitoring output into a maintained view of authorization posture; agree in advance with the AO which changes and findings require action versus mere notification; and report status on a committed cadence, updating the authorization so the decision reflects the system as it now runs rather than the package submitted once.

**NIST Control Mapping:**
- CA-6 (partial) — updating authorizations at an organization-defined frequency, the fifth element of the control disjoint from the ATO Process's first four.

**Deployment Type:** Cloud (the authorization covers the whole boundary within this deployment; a posture view narrower than the authorization cannot answer whether it still holds).

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation (VDI, PAW only), Application/API, AI/ML System.

**External Dependencies:** Authorizing Official (AO) — agrees reauthorization trigger criteria in advance and is the recipient of periodic authorization status reporting.

**Security Impact:** High on the baseline-compliance clause of the rating scale; CA-6 is drawn into every categorization tier's baseline, and the condition this outcome exists to prevent is a system operating for years under a decision taken against a package that stopped describing it.

#### RK: Risk

##### RK-1: Risk Assessment and Treatment

###### RK-1.1: Risk Assessment Methodology

**Design Intent:** The program will define and publish a single risk-scoring methodology (qualitative, quantitative, or hybrid) that fixes the likelihood and impact scales, the rule that combines them into a rating, and the evidence a scorer must hold before assigning one. The methodology will be issued with worked application guidance, taught to the roles that score risk, and recalibrated on a fixed cadence so that a finding scores the same way regardless of which team or part of the estate raised it.

**NIST Control Mapping:**
- **PM-9 (partial):** covers the risk management strategy's "method" component — the scoring model, its application guidance, and its recalibration — disjoint from the "tolerance" component held by the sibling Risk Appetite and Tolerance Definition outcome.

**Deployment Type:** Cloud — the source states no cloud-specific carve-out; the methodology is intended as one comparability scale applied across the whole estate, cloud included, so findings raised anywhere can compete for the same remediation budget.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** None identified in source text.

**Security Impact:** High on the foundational clause of the rating scale rather than the baseline-compliance clause (PM controls are not baseline-allocated in Rev 5): every scored decision, threshold, prioritization, and acceptance the program takes is expressed in units this outcome defines.

###### RK-1.2: Risk Appetite and Tolerance Definition

**Design Intent:** The program will state its risk appetite and tolerance as banded thresholds tied to mission criticality and data sensitivity rather than as a single organization-wide number, bind each band to the authority entitled to accept a risk that reaches it, distribute the result to the people who apply it, and revise the bands whenever mission, categorization, or the acceptance record shows they no longer describe what the program is actually carrying.

**NIST Control Mapping:**
- **PM-28 (partial):** covers organizational risk tolerance, the priorities and trade-offs considered in managing risk, and the distribution, review, and update of risk framing results.
- **PM-9 (partial):** covers the "tolerance" component of the risk management strategy, disjoint from the "method" component held by the sibling Risk Assessment Methodology.

**Deployment Type:** Cloud — tolerance is set per mission and data criticality rather than per environment, so a cloud-hosted holding is banded the same way as any other, against whichever tier its mission and data sensitivity place it in.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** None identified in source text.

**Security Impact:** High. RA-7 is drawn into the Low, Moderate, and High baselines and is claimed in eight places across the framework, each discharged against thresholds this outcome sets.

###### RK-1.3: Risk Register and Tracking

**Design Intent:** The program will operate a single risk register that receives identified risks from every source in the program, carries each with an owner, a score on the program's methodology, a treatment decision, and a status, and is reviewed and reported on a fixed cadence. The register will integrate with the POA&M and the SCTM as linked records rather than synchronized copies, and will give leadership a single view of the whole population.

**NIST Control Mapping:**
- **RA-3 (partial):** covers integrating organization- and mission/business-process-level risk assessment results with system-level risk assessments — what a single register receiving findings from every tier and source performs.
- **PM-6 (partial):** covers the register population's own measures of performance (the dashboard activity), disjoint from the leadership-level aggregation held elsewhere.

**Deployment Type:** Cloud — the register's value is that it holds everything in the estate, cloud-hosted holdings included, rather than tracking a subset in a separate spreadsheet.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** SCTM (Security Controls Traceability Matrix), owned by the Authorization Management capability — integration target so a risk, its remediation plan, and the control it bears on are linked records; automation/dashboard tooling implied by the register's integration and visualization activities.

**Security Impact:** Moderate rather than High: every risk in the register is identified, treated, and enforced by outcomes carrying their own ratings, and what this outcome adds is that they are visible and rankable in one place.

###### RK-1.4: Risk Acceptance Process

**Design Intent:** The program will provide a formal route by which a residual risk is proposed for acceptance, assessed against the program's tolerance bands, and granted by the entitled authority, with every granted acceptance recorded with its scope, compensating measures, accepting authority, and expiration date, and re-decided on a fixed cadence rather than left to stand indefinitely.

**NIST Control Mapping:**
- **RA-7 (partial):** covers the program's general acceptance instrument — register entries and findings not already dispositioned at a more specific gate (e.g., patch/vulnerability prioritization, model release gates, vendor residual risk).

**Deployment Type:** Cloud — a residual can arise against any finding anywhere in the estate, cloud included, and is routed through this process whenever no more specific gate already disposes of it.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** Upstream acceptance requests routed in from the AI/ML Governance Review Board; Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking (Third-Party and Supply Chain Governance capability); the Authorization Management capability's ATO Condition/POA&M Closure Tracking and Interconnection Agreement Periodic Review and Renewal; and Policy Exception Management's escalation path.

**Security Impact:** Moderate: the underlying findings are proposed and enforced by outcomes carrying their own ratings, and what this outcome adds is that acceptance is decided by the entitled authority, bounded in time, and visible in one place.

###### RK-1.5: Security Assessment Plan

**Design Intent:** The program will author a security assessment plan naming the controls and enhancements to be assessed, the procedures that will determine effectiveness for each, and the environment, team, and role assignments the assessment will run under, and will secure the authorizing official's approval of that plan before any assessment activity begins, revising it whenever the tailored control set, the system, or the assessment scope changes.

**NIST Control Mapping:**
- **CA-2 (partial):** covers developing the control assessment plan and securing AO (or designated representative) review and approval of it before the assessment is conducted.

**Deployment Type:** Cloud — the plan scopes assessment of the whole authorization boundary, cloud-hosted components included, so a plan silently omitting them produces a report the AO will read as covering them anyway.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** SCTM (Authorization Management capability) as the authoritative source for the tailored control list; an external assessment procedure catalog for examine/interview/test procedures; assessor assignment and cycle scheduling via the Compliance domain's Control Assessment Scheduling.

**Security Impact:** High on the baseline-compliance clause: CA-2 is drawn into the Low, Moderate, and High baselines, and an assessment conducted without an AO-approved plan is one whose scope and adequacy the AO has no basis to accept.

###### RK-1.6: Security Assessment Report (SAR)

**Design Intent:** The program will produce a SAR documenting, for each assessed control and enhancement, the determination reached, the evidence examined, and the specific weakness behind any determination other than satisfied, validate it for coverage and accuracy against the plan it was run under, and deliver it to the authorizing official and dependent stakeholders.

**NIST Control Mapping:**
- **CA-2 (partial):** covers producing the control assessment report and providing its results to organization-defined individuals or roles.

**Deployment Type:** Cloud — the report covers whatever the approved plan scoped, which is the whole boundary including cloud-hosted components.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** Assessor assignment and scheduling via the Compliance domain's Control Assessment Scheduling; an independent security control assessor (potentially third-party) performing the assessment underlying the report.

**Security Impact:** High on the baseline-compliance clause: CA-2 is drawn into every baseline, and the SAR is the one artifact in the package that is not the program's own account of itself.

###### RK-1.7: Risk Assessment Report (RAR)

**Design Intent:** The program will synthesize the SAR's findings, the register's open entries, and its threat picture into a Risk Assessment Report stating, for each material risk, the threat and vulnerability behind it, its likelihood and impact under the program's methodology, and the residual remaining after in-place controls, review it against its sources, deliver it to the AO as the risk basis the authorization decision rests on, and update it when a significant change invalidates what it described.

**NIST Control Mapping:**
- **RA-3 (partial):** covers documenting risk assessment results, reviewing them at a defined frequency, disseminating them, and updating them when significant changes occur.

**Deployment Type:** Cloud — the report states the risk to the authorization boundary as a whole, cloud-hosted components included; omitting them would misstate the residual the AO is asked to accept.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** None identified in source text (threat context is drawn from this domain's own Threat Landscape Monitoring outcome, an intra-domain input rather than an external one).

**Security Impact:** High on the baseline-compliance clause: RA-3 is drawn into every baseline, and the RAR is the artifact on which the authorization's central question — whether the residual risk is acceptable — is actually argued.

###### RK-1.8: Plan of Action and Milestones (POA&M)

**Design Intent:** The program will maintain a POA&M that opens a dated, resourced, and owned item for every weakness it intends to remediate, monitor milestones as they come due rather than at the end, verify closure against evidence rather than an owner's assertion, and report the plan's state on the cadence the program's reporting requirements set.

**NIST Control Mapping:**
- **CA-5 (partial):** covers the program-level POA&M process, milestone monitoring, and closure verification.
- **PM-4 (partial):** covers the process ensuring plans of action are developed, maintained, documented, and reported, and reviewed for consistency with the risk management strategy and organization-wide risk-response priorities.

**Deployment Type:** Cloud — a weakness can arise anywhere in the boundary, cloud included, and an item is opened wherever it is found.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** The Compliance domain's Compliance Evidence Collection and Retention as the repository for closure evidence; the Authorization Management capability's SSP Periodic Review and Revision route for updating implementation statements after a correction.

**Security Impact:** High on the baseline-compliance clause: CA-5 is drawn into every baseline; the POA&M is the artifact an AO conditions an authorization on.

###### RK-1.9: Emerging Technology Risk Assessment

**Design Intent:** The program will maintain forward-looking visibility into technologies plausibly reaching its estate, assess what risk each would introduce and which of them the tailored control set could not cover before an adoption decision is forced, and enter the findings into the risk register as owned entries so pre-adoption exposures stay visible alongside everything else the program carries.

**NIST Control Mapping:**
- **None (unmapped):** deliberately left unmapped — no SP 800-53 Rev 5 control takes assessment of a not-yet-adopted technology as its subject. The outcome's contribution to the control mapping is indirect: exposures it identifies become register entries treated under outcomes that do carry citations (e.g., risk register, remediation).

**Deployment Type:** Cloud — a candidate technology is assessed for wherever it would be fielded, including a cloud target environment.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** Standards bodies, vendor roadmaps, and research publications as horizon-scanning inputs; the AI/ML Governance capability's AI/ML Use Case Inventory and AI/ML Vendor/Model Risk Assessment for AI/ML-specific candidate technologies.

**Security Impact:** Low: what this outcome adds is lead time rather than a change in posture, since every exposure it identifies is treated by an outcome carrying its own rating.

##### RK-2: Threat Intelligence

###### RK-2.1: Threat Intelligence Program

**Design Intent:** The program will charter a threat intelligence function stating the intelligence requirements it actually has, the sources and feeds selected to answer each of them, and the analyst role accountable for turning what arrives into actionable output, and will assess the function against a stated maturity model on a fixed cadence.

**NIST Control Mapping:**
- **PM-16 (partial):** covers the "program" half of the threat-awareness-program control — the requirements, sources, analyst function, and maturity review — disjoint from the "cross-organization information-sharing" half held by the sibling Indicator Sharing and Enrichment outcome.

**Deployment Type:** Cloud — intelligence requirements are written against the whole estate, including cloud-hosted holdings.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** Commercial, government, open-source, and community threat intelligence feeds/subscriptions selected to answer the program's stated intelligence requirements.

**Security Impact:** Moderate: the PM family is not baseline-allocated in Rev 5, and this outcome produces direction for work performed elsewhere rather than a mechanism that itself prevents, detects, or contains anything.

###### RK-2.2: Threat Landscape Monitoring

**Design Intent:** The program will keep a standing watch on the actors and campaigns that plausibly target this mission and sector, the tactics, techniques, and procedures those actors currently use, and what each means for the controls the program has actually built, and will report the result to leadership and the risk function as a decision input rather than a summary of the news.

**NIST Control Mapping:**
- **RA-3(3) (full):** covers determining the current cyber threat environment on an ongoing basis using organization-defined means (the sources selected under the sibling Threat Intelligence Program charter).
- **PM-15 (partial):** covers maintaining currency with recommended security practices, techniques, and technologies through institutionalized contact with groups and associations (the emerging tradecraft watch).

**Deployment Type:** Cloud — tradecraft is watched against the whole estate, cloud-hosted components included, and mapped against the controls actually built there.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** External threat reporting sources and a common technique taxonomy (e.g., an ATT&CK-style framework) implied by the outcome's technique-mapping activity.

**Security Impact:** Moderate: RA-3(3) is not drawn into the Low, Moderate, or High baselines and PM-15 sits in a family that is not baseline-allocated; this outcome produces the input other outcomes score, detect, and remediate against.

###### RK-2.3: Indicator Sharing and Enrichment

**Design Intent:** The program will join the sharing organizations and ISACs relevant to its mission and sector, contribute back what its own detections and incidents produce under agreed handling rules, vet inbound indicators for provenance, confidence, and relevance before any become detection content, and hand the surviving set to the Operate pillar in machine-readable form.

**NIST Control Mapping:**
- **PM-16 (partial):** covers the cross-organization information-sharing half of the threat-awareness-program control, disjoint from the "program" half held by the sibling Threat Intelligence Program.
- **PM-16(1) (full):** covers the automated mechanisms that maximize the effectiveness of sharing threat intelligence — the structured-format exchange and the machine-readable hand-off.
- **PM-15 (partial):** covers sharing current security information (threats, vulnerabilities, incidents) through institutionalized contact with selected groups and associations.

**Deployment Type:** Cloud — indicator sharing and the hand-off to detection tooling run continuously via automated, machine-readable exchange (the periodic, manual transfer-path exception described in the source for air-gapped enclaves does not apply to Cloud).

**Affected Components:** Self-Hosted Third-Party Application (COTS) — the platform the structured-format exchange runs on and the vetted set is curated against; Security Information and Event Management (SIEM) Platform — the detection platform the hand-off activity delivers the vetted set into.

**External Dependencies:** Membership in sharing organizations, ISACs, and government sharing programs; a STIX/TAXII (or equivalent) structured exchange platform; the Operate pillar's Indicator of Compromise (IOC) Feed Management as the receiving ingestion pipeline whose format requirements this outcome's hand-off must match.

**Security Impact:** Moderate: sharing improves the quality and reach of detections that are built, tuned, and enforced by outcomes carrying their own ratings; a program without it detects on its own observations alone rather than failing to detect at all.

##### RK-3: Enterprise Risk Prioritization

###### RK-3.1: Risk-Based Remediation Prioritization

**Design Intent:** The program will build and operate a remediation ranking model that orders work across the program using the finding's methodology score, the tolerance band it falls in, the mission criticality the BIA established, and the effort required, and will run the cross-team forum that applies that order against real capacity, recalibrating the model when the order it produces stops matching what the program actually does.

**NIST Control Mapping:**
- **PM-4 (partial):** covers the organization-wide priorities for risk response that the ranking model, its cross-team workflow, and its recalibration make answerable against something written down.

**Deployment Type:** Cloud — remediation competes for the same engineers and maintenance windows across the whole estate, so a ranking scoped to one hosting model (excluding cloud) would order only part of the queue the program actually works; cloud findings are ranked in the same model as on-premises and hybrid ones.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** Risk Assessment Methodology (RK-1.1) scoring units and Risk Appetite and Tolerance Definition (RK-1.2) bands, as cross-capability inputs consumed by the ranking model; Business Impact Analysis (RK-3.2) mission-criticality ratings.

**Security Impact:** Moderate: PM-4 is not baseline-allocated in Rev 5, and the outcome changes the order in which exposures are closed rather than whether they are closed, though a program without it closes the cheap ones first by default.

###### RK-3.2: Business Impact Analysis (BIA)

**Design Intent:** The program will conduct a business impact analysis that defines the consequence categories, time horizons, and criticality tiers it scores against, then work every system and mission-critical process through it with its mission owner to establish what the mission loses per unit of downtime and redone work and which dependencies that loss propagates through, re-running it whenever the mission or its supporting systems change materially.

**NIST Control Mapping:**
- **PM-11 (partial):** covers defining the organizational mission and business processes with consideration for information security and privacy protection needs — what the BIA performs when it enumerates mission-essential processes, their supporting systems and dependencies, and the consequence of their loss.

**Deployment Type:** Cloud — a mission process runs across whatever supports it, so the analysis follows the process through the cloud hosting model beneath it rather than stopping at an environment boundary.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System

**External Dependencies:** A shared asset/criticality register maintained jointly with the Response domain's Asset Criticality and Business Impact Assessment, on the framework's stated position that one register serves both determinations.

**Security Impact:** Moderate: PM-11 is not baseline-allocated in Rev 5; this outcome supplies the mission-consequence input that recovery objectives, incident prioritization, and the sibling ranking model each act on under their own ratings rather than enforcing anything itself.

#### CO: Compliance

##### CO-1: Regulatory and Framework Compliance

###### CO-1.1: Regulatory Compliance Mapping

**Design Intent:** The program determines which statutes, acquisition regulations (e.g., DFARS), and frameworks (e.g., CNSSI 1253, CMMC) bind it and on what authority, decomposes each into discrete requirements, and maps every requirement to the outcome(s) that satisfy it — recording anything unsatisfied as an owned gap. The register is kept current as instruments are revised, since new obligations most often arrive through a contract modification rather than through an outward search.

**NIST Control Mapping:**
- None — no SP 800-53 Rev 5 control takes conformance to an obligation outside the catalog as its own subject; the catalog reaches external obligation only through the policy-consistency clause each policy-and-procedures control carries, which is held at the policy tier elsewhere. This outcome is deliberately left unmapped rather than have a plausible-sounding control identifier forced onto scope it does not match.

**Deployment Type:** Cloud — an obligation attaches to the program as a whole rather than to any specific surface; the boundary a CNSSI 1253 or CMMC question is asked about includes the program's cloud-hosted components on the same terms as everything else.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System — every in-scope component class is listed because an instrument binding the program applies as a whole rather than to any one surface, so a register scoped to part of the estate would answer the question only for that part.

**External Dependencies:** None identified in source text.

**Security Impact:** Moderate, above the Low that AI/ML Regulatory Mapping rated itself: the substantive protections these requirements call for are implemented by outcomes elsewhere that carry their own ratings, but an unmet obligation in this population carries a consequence its AI-specific sibling does not yet carry, a contract clause the program cannot demonstrate compliance with being enforceable against the program directly.

###### CO-1.2: Automated Technical Control Compliance Monitoring

**Design Intent:** Every technical baseline in the program is already evaluated by something, and no single place says whether the cloud estate as a whole is holding. Schedule the STIG and benchmark evaluations across the in-scope compute, storage, platform-service, identity, and application surfaces, pull their machine-readable results into a single compliance status view, and alert when a surface moves away from the posture it last reported. Carry each non-compliant finding through to a recorded disposition without opening a second plan of action beside the program's own.

**NIST Control Mapping:**
- **CA-7(6) (partial):** claimed for ensuring the accuracy, currency, and availability of the program's technical control monitoring results through automated mechanisms; this outcome performs no evaluation of its own, only the scheduling, consolidation, and staleness signal no individual scanner produces. The claim is a second slice, disjoint by population from the Application domain's Compliance Evidence Collection Automation, and the two are tracked jointly.

**Deployment Type:** Cloud — a STIG or benchmark evaluation runs against whatever the program operates, cloud-hosted assets included.

**Affected Components:** Compute, Database Service, Object/File Storage — the server, storage, and platform-service classes whose configuration-monitoring evaluations this view schedules and consolidates. Network Infrastructure — cited at the bare category because a device baseline reaches the routing, firewall, DNS, and remote-access estate broadly enough that naming a subset would exclude covered surfaces. Directory/Platform Core Infrastructure — the identity surface a benchmark evaluates directly. First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS) — the application build and self-hosted COTS products evaluated against their own product benchmarks.

**External Dependencies:** Upstream STIG/benchmark scanning and configuration-monitoring capabilities (compute, storage, and platform-service configuration monitoring; identity/directory benchmark evaluation; application STIG compliance scanning) — this outcome ingests and consolidates their machine-readable results rather than performing evaluations itself. The Continuous Monitoring Plan (ConMon) (CO-2.1) — this outcome's evaluation scheduling orders against the cadence the ConMon fixes rather than setting a cadence of its own.

**Security Impact:** Moderate rather than High: the technical checks themselves are implemented and rated at their source outcomes and each alerts locally, so what is uncompensated without this outcome is the program's ability to see that a surface has stopped reporting at all, which is the one failure a per-scanner view is structurally unable to show.

###### CO-1.3: Compliance Evidence Collection and Retention

**Design Intent:** Evidence that lives only in the tool that produced it is evidence the program will regenerate under time pressure and present as though it had been held all along. Stand up the program-level repository that receives the pillars' evidence feeds, hold each artifact for the period its record class actually owes, and check the collection for the gaps and stale artifacts an assessor would otherwise find first. Publish the resulting posture so control status, audit findings, and POA&M aging are read from one place rather than assembled per audience.

**NIST Control Mapping:**
- **SI-12 (partial):** claimed for managing and retaining the program's compliance and assessment evidence — assessment reports and determinations, scan and evaluation results, approval and attestation records, POA&M history, and audit artifacts — in accordance with retention requirements. The population is distinct from mission data, build artifacts, model artifacts, and policy documents, each retained elsewhere.
- **PM-6 (partial):** claimed for the Compliance Posture Dashboard activity, the control-level feeder view that governance, risk, and AI/ML governance dashboards elsewhere each named as the slice settling here.

**Deployment Type:** Cloud — the program answers for its controls wherever it runs them, so the repository receives and retains evidence from the program's cloud environment on the same terms as every other environment inside the boundary.

**Affected Components:** Backup/Archive Repository — the evidence store itself. CI/CD Pipeline — the feeds delivering artifacts into the repository. First-Party/Custom Application Code — the compliance posture dashboard and repository front end. Virtual Machine/Server, Serverless/Platform Service — the hosting behind the repository and front end.

**External Dependencies:** Evidence-producing feeds from across the program's pillars (per Description, "the pillars' evidence feeds") that populate this repository as artifacts are produced. Downstream consumers of the resulting Compliance Posture Dashboard (Security Governance and Steering Committee, Risk Register and Tracking, AI/ML Governance Review Board) that draw their own control-status view from this outcome's dashboard slice (PM-6 partial).

**Security Impact:** Moderate: the controls this evidence describes are implemented and rated elsewhere, and what is lost without this outcome is the ability to demonstrate that they operated across the period assessed, which turns a satisfied control into an undetermined one at exactly the moment the determination matters.

##### CO-2: Continuous Monitoring Program

###### CO-2.1: Continuous Monitoring Plan (ConMon)

**Design Intent:** A monitoring program with no written strategy is a set of tools each reporting on its own schedule to nobody in particular. Author the plan that names the metrics the program will monitor, fixes the frequency at which each is monitored and at which each control's effectiveness is assessed, states who receives the resulting security status and how often, and documents the procedures the assessment and monitoring functions run under. Secure the authorizing official's approval of it, then revise it against the empirical record of what the monitoring actually produced — tightening a cadence where findings cluster and relaxing one where successive clean results say it can be relaxed.

**NIST Control Mapping:**
- **CA-1 (partial):** claimed for the procedures dimension of the assessment, authorization, and monitoring family, consolidated at this plan-type deliverable on the same pattern the framework applies elsewhere (AMP, CMP, KMP, IRP, CP each carrying their own family's procedures dimension).
- **CA-7 (partial):** claimed for the elements this outcome actually performs — developing the system-level continuous monitoring strategy, establishing the metrics to be monitored, and establishing the frequencies for monitoring and for assessment of control effectiveness. Ongoing-assessment and ongoing-monitoring elements are held elsewhere as disjoint subject-matter slices.
- **CA-7(3) (partial):** claimed for the trend analysis over the program's continuous monitoring results as a whole, determining whether monitoring frequencies, metrics, and activity types need to change on the evidence of what they have produced; disjoint from the application-layer STIG finding trend analysis held elsewhere.
- **PM-31 (partial):** claimed as the organization-level twin of CA-7 for the same three elements plus the program-level security status reporting clause, discharged against this plan's own cadence.

**Deployment Type:** Cloud — the plan fixes the monitoring cadence for the whole authorization boundary, and the enterprise IT estate, including its cloud-hosted components, is where the bulk of the metrics and assessment frequencies it names are realized.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API — every in-scope component class is listed because the cadence this plan fixes governs monitoring across the whole boundary rather than a chosen subset. AI/ML System — named explicitly, the model estate otherwise being one a plan written around conventional IT would leave to set its own frequency.

**External Dependencies:** Authorizing Official (AO) — approval is required to make the plan's monitoring and assessment frequencies binding rather than aspirational. Downstream monitoring and assessment outcomes across the program — the plan is revised against the empirical record of findings they produce.

**Security Impact:** High on the baseline-compliance clause of the rating scale, CA-7 being drawn into every categorization tier's baseline; a program without this plan has no defensible answer to how often it checks itself, which is the question every other monitoring outcome's cadence is derived from.

###### CO-2.2: Control Assessment Scheduling

**Design Intent:** Assessing every control every year is a schedule no program keeps, and assessing whichever controls are convenient is not a schedule at all. Lay out the calendar that places each control family into a frequency tier the ConMon's approved cadence allows, name the assessor or assessment team for each cycle and settle the independence that cycle requires, and track completion so a slipped cycle surfaces before an authorization decision depends on it. Where an external organization has already assessed a control to requirements the program accepts, leverage that result instead of scheduling a duplicate assessment.

**NIST Control Mapping:**
- **CA-2 (partial):** claimed for the element requiring selection of the assessor or assessment team, one of four disjoint elements the control is split across (plan development/approval, report production, assessor selection, and assessment of the controls themselves), all tracked together.
- **CA-2(1) (full):** employing independent assessors or assessment teams to conduct control assessments, claimed in full because nothing else in the framework employs an assessor.
- **CA-2(3) (full):** leveraging the results of assessments performed by an external organization when those results meet the program's stated acceptance requirements, claimed in full on the same basis.
- **CA-7(1) (full):** employing independent assessors or assessment teams to monitor the controls on an ongoing basis, attaching to the assessor-selection element this outcome performs for every cycle in the calendar, including the annual review.

**Deployment Type:** Cloud — the calendar covers the whole tailored control set as implemented across the program's enterprise estate, cloud included.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API — every in-scope component class is listed because the tailored control set the calendar schedules spans the whole boundary. AI/ML System — named explicitly because controls implemented on the model estate are among those a conventionally scoped assessment calendar is most likely to leave unscheduled.

**External Dependencies:** Independent assessor or assessment team — engaged to conduct control assessments and ongoing monitoring assessment under a defined independence test. External organization's assessment results — leveraged in place of a duplicate assessment where the program's stated acceptance requirements are met.

**Security Impact:** High on the baseline-compliance clause, CA-2 being drawn into the Low, Moderate, and High baselines; a control the program never got around to assessing is indistinguishable in the authorization package from one assessed and found satisfied.

###### CO-2.3: Annual Security Review

**Design Intent:** Once a year the program owes an answer to whether its controls are implemented correctly, operating as intended, and producing the intended outcome, and it owes that answer about the whole boundary rather than about the parts that happened to get looked at. Define the scope and methodology the cycle will run under, execute it and document a determination and its supporting evidence for every control in scope, and validate that policies are established and that implemented controls are operating consistently across the estate. Route findings into the register and plan of action the program already keeps. Keep the cycle distinct from the Internal Audit Program, which examines whether the program follows its own processes rather than whether the tailored controls are effective.

**NIST Control Mapping:**
- **CA-2 (partial):** claimed for assessing the controls in the system and its environment of operation at an organization-defined frequency to determine the extent to which they are implemented correctly, operating as intended, and producing the desired outcome, performed annually; disjoint by element from the plan development/approval, report production, and assessor-selection elements held elsewhere.
- **CA-2(2) (full):** including specialized forms of assessment as part of the control assessment at a defined frequency (among them vulnerability scanning, malicious user testing, insider threat assessment, and automated security test cases) — the scope and methodology activity decides which of these techniques the program includes and how often.
- **CA-7(5) (full):** employing actions to validate that policies are established and that implemented controls are operating in a consistent manner, claimed in full because nothing else in the framework asks whether the same control is implemented consistently across enclaves.

**Deployment Type:** Cloud — the review's determination is about the authorization boundary as a whole, and the enterprise estate, cloud-hosted components included, is where most of the controls in scope are implemented.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API — every in-scope component class is listed because the annual determination is reached about the whole boundary rather than about the parts that happened to get looked at. AI/ML System — named explicitly as a surface a whole-boundary cycle is most likely to omit silently.

**External Dependencies:** Security Assessment Report (SAR) (Risk domain) — the instrument through which this cycle's findings are reported rather than through a second report format. Specialized assessment techniques and exercises (e.g., red teaming, adversary emulation) — drawn on as inputs when the scope and methodology activity elects to include them under CA-2(2).

**Security Impact:** High on the baseline-compliance clause, CA-2 being drawn into every categorization tier's baseline; the annual determination is the evidence on which an authorization's continued validity is argued.

##### CO-3: Audit Management

###### CO-3.1: Internal Audit Program

**Design Intent:** A plan approved once and never reopened is indistinguishable at rest from one the program runs to the letter. Charter an internal audit function with enough independence to examine whether the program's plans, procedures, and governance activities are executed as written, run it on a scope and cadence reaching every process the program owes rather than only those with a convenient trail to follow, and record each divergence between documented process and observed practice as a finding. Verify remediation by re-examining the process rather than by accepting the owner's account that it has changed.

**NIST Control Mapping:**
- **PM-14 (full):** claimed for the process ensuring that the organization's plans for security and privacy testing, training, and monitoring are developed, maintained, and continue to be executed, together with review of those plans for consistency with the risk management strategy and organization-wide risk-response priorities. Full because nothing else in the framework performs this oversight function over the plan population as a whole; the plans themselves carry their own separate citations and are not reopened.

**Deployment Type:** Cloud — process adherence is a property of the people and procedures covering the whole boundary rather than of any one hosting model, so the audit population follows the program into its cloud environment on the same terms as elsewhere.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API — the plans, procedures, and governance activities the audit examines govern the whole of the program's estate. AI/ML System — named explicitly as a surface whose procedures are most often improvised locally and least often examined.

**External Dependencies:** Risk Assessment Methodology, Risk Appetite and Tolerance Definition, and Risk-Based Remediation Prioritization (Risk domain) — the reference standards this audit's review element reads the in-scope plans against for consistency, rather than a standard the audit sets itself.

**Security Impact:** Moderate, because the PM family is not baseline-allocated in SP 800-53 Rev 5 and every process this outcome examines is built, rated, and separately assessed elsewhere, so what goes uncompensated without it is the drift between the documented program and the operating one, which the annual control assessment surfaces only where that drift has already broken a control.

###### CO-3.2: External Audit Coordination

**Design Intent:** An audit notice arrives with a deadline already attached, and a program that begins organizing at that point argues its own scope from the back foot. Establish the intake path by which an external audit request or notification reaches a named position and is triaged for its requesting body, authority, scope, and deadline; run the response through a single coordination point that assembles the requested artifacts from evidence the program already holds and reviews them for release; and carry each finding the auditor issues through to a recorded closure on the auditor's books as well as the program's. Draw from the existing evidence repository and the existing registers throughout rather than standing up a parallel set for the engagement.

**NIST Control Mapping:**
- None — no SP 800-53 Rev 5 control takes as its subject the receipt of, and response to, an audit an external body conducts upon the program; the catalog's assessment apparatus describes assessments the organization arranges of its own systems, which runs in the opposite direction from this outcome. This outcome is deliberately left unmapped rather than have a plausible-sounding control identifier forced onto scope it does not match.

**Deployment Type:** Cloud — an external audit reaches whatever the requesting body's authority covers, without regard to how the evidence answering it happens to be hosted, cloud included.

**Affected Components:** Backup/Archive Repository — the evidence repository a response set is drawn from rather than duplicated for. First-Party/Custom Application Code — the interface through which the response is assembled, reviewed for releasability, and furnished. Virtual Machine/Server, Serverless/Platform Service — the hosting behind the repository and that interface.

**External Dependencies:** Compliance Evidence Collection and Retention's evidence repository (CO-1.3) — this outcome draws a dated subset from it for a specific request rather than duplicating it. The external requesting body (e.g., inspector general, service audit agency, customer assessment team, certification body) — its authority, scope, and deadline drive the response.

**Security Impact:** Moderate, because every artifact the response contains exists and is rated elsewhere, but an uncoordinated response carries two consequences nothing else compensates for: a deadline missed or a scope conceded that turns an answerable question into a finding, and material leaving the program without a releasability review, which is a disclosure the program cannot retract once it has been made.

##### CO-4: Privacy Compliance

###### CO-4.1: Privacy Program Management

**Design Intent:** A privacy obligation with no standing owner is discharged by whoever happens to notice it, which for most programs means nobody until an inquiry arrives. Establish the privacy program: charter it and issue the privacy policy and procedures governing how the program collects, uses, retains, discloses, and disposes of personal information; appoint the official accountable for that position along with the data stewards who carry it into each system; and maintain the inventory of systems, applications, and projects that process personally identifiable information. Review the whole of it on a cadence, since a privacy position decays through changes in what the program collects rather than through anything a control assessment would flag. This capability is conditioned on the program processing personally identifiable information at all; where none is processed, its activities are tailored out rather than carried at a lower tier.

**NIST Control Mapping:**
- **PT-1 (full):** claimed for the privacy policy and its implementing procedures, the designated official, and the review and update of both — full because no policy tier for this family is held elsewhere in the framework.
- **PM-18 (full):** claimed for the privacy program plan: its structure and resources, the requirements it answers to, the privacy controls in place or planned, the senior privacy official's role and other privacy roles, management commitment, senior-official approval, and periodic review.
- **PM-19 (full):** claimed for appointment of the official with the authority, accountability, and resources to run the privacy program.
- **PM-5(1) (full):** claimed for the inventory of systems, applications, and projects that process personally identifiable information, covering the program's full inventory beyond the AI/ML-specific slice held elsewhere.
- **AT-3(5) (full):** claimed for determining which personnel process personally identifiable information and what content their instruction requires; the instruction itself is delivered as curriculum elsewhere.
- **PM-22 (full):** claimed for the process by which an individual or their data steward can have inaccurate personally identifiable information corrected, and for propagating an approved correction into the authoritative record and every downstream system or recipient that received the uncorrected value.

**Deployment Type:** Cloud — a privacy obligation attaches to the program rather than to a hosting choice, so the charter, the policy, the appointments, and the inventory are the same work in the program's cloud environment as in every other.

**Affected Components:** Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API — every enterprise component class is listed because the inventory has to reach wherever personal information is held, moved, presented, or derived, and the policy binds all of it equally. AI/ML System — the model estate sits on the same inventory and under the same policy, even though its technical privacy controls are built and separately rated by the Artificial Intelligence domain.

**External Dependencies:** AI/ML Governance capability's AI/ML Use Case Inventory — holds the AI/ML-specific slice of the system inventory that this outcome's PII inventory (PM-5(1)) complements. Policy and Awareness's Security Awareness and Training Program — delivers the PII-handling instruction content this outcome scopes under AT-3(5). This capability's own Privacy Impact Assessments (PIA) outcome (CO-4.2) — its intake process populates the PII inventory this outcome maintains.

**Security Impact:** Moderate. The PM and PT families are not allocated to the Low, Moderate, or High baselines in SP 800-53 Rev 5, and the technical protections over personal information are built and separately rated by the Data and Artificial Intelligence domains, so what goes uncompensated without this outcome is accountability and visibility rather than enforcement, a program with no named privacy owner and no list of what processes personal information.

###### CO-4.2: Privacy Impact Assessments (PIA)

**Design Intent:** Personal information enters a program through an unflagged collection far more often than through a system somebody assessed. Define the criteria that oblige a privacy impact assessment, run it before the system is developed or procured and before the collection begins, and record in it the authority the processing rests on, the purposes it is limited to, what is collected and from where, how it is used, shared, retained, and disposed of, and the risks the design carries with the mitigation chosen against each. Reassess when the processing changes rather than when the calendar turns, since what invalidates an assessment is a new data element, a new recipient, or a new purpose rather than the passage of time. Completed assessments are retained through Compliance Evidence Collection and Retention and travel into the authorization package as Body of Evidence (BOE) Compilation artifacts, with their determinations reflected in the System Security Plan (SSP) rather than restated there.

**NIST Control Mapping:**
- **RA-8 (partial):** claimed for assessments conducted before information technology processing personally identifiable information is developed or procured, and before a new collection of such information is initiated, across the program's non-ML systems and collections — a disjoint-by-population slice from the AI/ML-scoped assessment held elsewhere.
- **PT-2 (partial):** claimed for determining and documenting the authority under which the general population's personal information may be processed; enforcement of that authority is held elsewhere.
- **PT-3 (partial):** claimed for determining and documenting the purposes that processing is limited to, and for monitoring changes in the processing of personally identifiable information to ensure continued conformance with those purposes.

**Deployment Type:** Cloud — the trigger, the assessment, and the reassessment attach to a system or a collection rather than to where it is hosted, so the same path runs in cloud as across every other environment the program fields into.

**Affected Components:** Storage/Database, Application/API, Compute — the surfaces that hold, present, or derive personal information, where a collection is actually instantiated. Directory/Platform Core Infrastructure, Identity Lifecycle and Governance — the directory entry and the proofing and enrollment record, where an identity platform actually holds personal information. Device/Workstation — locally held collections on user devices, a common source of the unassessed collection the trigger criteria exist to catch. AI/ML System — cited because a system can carry both populations, this outcome reaching the non-ML processing around a model whose own privacy determination runs through Privacy Requirements Definition.

**External Dependencies:** Compliance Evidence Collection and Retention (CO-1.3) — retains completed privacy impact assessments. Body of Evidence (BOE) Compilation (Authorization Management capability) — carries completed assessments into the authorization package. System Security Plan (SSP) (Authorization Management capability) — reflects assessment determinations rather than restating them. Data domain's Data Discovery, Labeling, and Classification and Attribute-Based Data and Application Access Enforcement (ABAC) — enforce the authorized-use and purpose-limitation determinations this outcome documents. Artificial Intelligence domain's Privacy Requirements Definition and AI Use Case Intake and Onboarding — the parallel design-time path for ML-scoped personally identifiable information processing, a disjoint population this outcome must stay coordinated with.

**Security Impact:** Moderate. RA-8 and the PT family are not allocated to the Low, Moderate, or High baselines in Rev 5, and the Data domain's classification, minimization, and retention determinations provide real compensating coverage over what is held, so what is uncompensated without this outcome is narrower and still material: a program processing personal information with no written finding of the authority it does so under and no record of the purposes it is bound to.

---

## 6. External System and Service Dependencies

PL-8 requires the SADD to state its assumptions about and dependencies on external systems and services. This table rolls up every "External Dependencies" field from Section 5's outcome blocks into one traversable list.

#### ID: Identity

Owning Outcome(s) below refers to outcomes, not activities, since dependencies and control mappings are still tracked at the outcome level per the Control Mapping Methodology.

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| External certificate authorities and cross-certification paths (Federal PKI bridge, partner-agency roots) | ID-1.2 | Trust-chain validation of externally issued credentials | Federal PKI / partner-agency CAs |
| Partner mission identity providers and their federation metadata/signing certificates | ID-1.2 | Federation trust for accepting partner-asserted claims | Mission partner organizations |
| External OCSP/CRL revocation infrastructure operated by external issuers | ID-1.2 | Revocation-status checking of externally issued credentials | External credential issuers |
| Commercial cloud identity platform vendor | ID-1.3 | Hosts the authoritative identity system of record (SaaS availability/SLA) | Identity platform vendor |
| Identity threat detection/response (ITDR) tooling vendor | ID-1.4 | Detects compromise indicators on the identity platform | ITDR tooling vendor |
| Cloud IaaS provider hosting directory and certificate authority servers | ID-1.5 | Hosting infrastructure for tier 0 directory/CA assets | Cloud service provider |
| Third-party OAuth/SaaS application vendors | ID-1.6 | Applications requesting delegated access to organizational identities | Third-party application vendors |
| CASB tooling vendor | ID-1.6 | Discovers and assesses SaaS tenant usage and posture | CASB vendor |
| SaaS tenants discovered and assessed | ID-1.6 | Security posture remediation depends on tenant owner cooperation | SaaS tenant providers |
| CIEM/entitlement-management tooling vendor | ID-1.7 | Continuous right-sizing of effective and cloud entitlements | CIEM tooling vendor |
| Access review/governance tooling vendor | ID-1.9 | Hosts and drives recertification campaigns | Access governance tooling vendor |
| PIV/CAC/FIDO2 phishing-resistant authenticator hardware supply chain | ID-2.1 | Supplies the authenticator hardware mandated as primary mechanism | Authenticator hardware vendors |
| Cloud service provider's native workload identity mechanism (managed identities/IAM roles) | ID-3.1 | Primary non-person identity model for cloud workloads | Cloud service provider |
| External, third-party tool-providing servers (e.g., MCP servers) | ID-3.3 | Supply the tool catalogs AI agents invoke | External tool-provider operators |
| Dedicated PAM platform vendor (where procured separately from the identity platform) | ID-4.3 | Enforces time-bound eligibility, activation, and expiration of privileged roles | PAM platform vendor |
| External vendor/OEM support organizations | ID-4.7 | Provide personnel performing nonlocal maintenance under an active support case | Vendor/OEM support organizations |

#### DI: Device and Infrastructure

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Cloud provider's native resource-inventory, resource-graph, and resource-creation-event APIs (or a third-party CSPM platform) | DI-1.1 | Discovery mechanism for cloud-hosted resources and unmanaged/unauthorized components | Cloud Service Provider / CSPM vendor |
| Cloud provider's native tag-policy / policy-as-code enforcement engine | DI-1.3 | Enforces required-tag presence and currency on cloud resources | Cloud Service Provider |
| Identity pillar's access-management/RBAC machinery | DI-1.4 | Enforces the security organization's read/audit access grants into asset-management tooling | Identity domain (program-internal, cross-pillar) |
| Operate pillar's SOC monitoring, vulnerability-management, and incident-response workflows | DI-1.4 | Consumes fed asset inventory and tagging data for operational use | Operate pillar (program-internal, cross-pillar) |
| Cloud provider's native landing-zone account/subscription/network scaffolding and policy-as-code guardrails | DI-2.1, DI-3.1 | Provisioning mechanism deploys new resources into this scaffolding | Cloud Service Provider |
| Manage pillar's Configuration Control Board | DI-2.2 | Receives change escalations and holds standing coordination/oversight of change control | Manage pillar (program-internal, cross-pillar) |
| Identity pillar's deprovisioning controls | DI-2.3 | Reclaims identities, keys, and network access held by a decommissioned resource | Identity domain (program-internal, cross-pillar) |
| Application domain's Image Signing outcome (build-pipeline signing / deploy-time signature verification) | DI-3.2 | Establishes provenance/trust for container images built from the program's golden images | Application domain (program-internal, cross-pillar) |
| Application domain's Policy-as-Code Evaluation outcome (admission-controller engine) | DI-3.2 | Enforces the container orchestration secure baseline at admission time | Application domain (program-internal, cross-pillar) |
| Data domain's Default Data at Rest Encryption outcome | DI-3.3 | Owns encryption of data held in storage/database repositories this baseline configures | Data domain (program-internal, cross-pillar) |
| Application domain's code-level SDLC security controls (SAST/DAST, dependency and container-image scanning) | DI-3.4 | Complementary code-level security controls distinct from this outcome's hosting-configuration baseline | Application domain (program-internal, cross-pillar) |
| CISA Known Exploited Vulnerabilities (KEV) catalog and EPSS exploit-prediction scoring | DI-4.8 | External exploitability inputs to vulnerability risk-based prioritization | CISA / FIRST (external, government/industry service) |
| Network and Environment domain's segmentation, WAF, and IDPS controls | DI-4.9 | Inherited mechanisms applied (not re-implemented) to isolate and shield unpatchable assets | Network and Environment domain (program-internal, cross-pillar) |
| Operate pillar's Detection apparatus | DI-4.9 | Underlies the heightened-monitoring compensating control for unpatchable assets | Operate pillar (program-internal, cross-pillar) |
| EPP/EDR vendor's cloud-delivered reputation, threat-intelligence, and ML-verdict services (definition/feed updates) | DI-5.2 | Powers behavioral anti-malware, network protection, and web protection verdicts | EPP/EDR vendor (external, third-party) |
| Application domain's Compiler and Linker Hardening Flag Enforcement outcome | DI-5.3 | Build-time settings determine whether program-built binaries can benefit from runtime exploit mitigations | Application domain (program-internal, cross-pillar) |
| Vulnerability scanner vendor's continuously-updated plugin/signature feed | DI-5.4 | Keeps the authenticated vulnerability scanner's checked-vulnerability list current | Scanner vendor (external, third-party) |
| EDR/XDR platform vendor's management and analysis plane | DI-5.4, DI-5.5 | Hosts sensor telemetry correlation, automated investigation, and response-action orchestration | EDR/XDR vendor (external, third-party) |
| Operate pillar's Response domain (SOAR orchestration, incident lifecycle, approval workflows) | DI-5.5 | Decides when and how endpoint response mechanisms are triggered | Operate pillar (program-internal, cross-pillar) |
| Operate pillar's Evidence Preservation and Forensic Capabilities outcome | DI-5.5 | Owns offline forensic examination and chain-of-custody for evidence collected via live response | Operate pillar (program-internal, cross-pillar) |
| Application domain's Fielded Dependency Vulnerability Monitoring and AI domain's AI Dependency Vulnerability Scanning | DI-7.1 | Route their own dependency-patch timeframe policy into this plan rather than maintaining a separate one | Application domain / Artificial Intelligence domain (program-internal, cross-pillar) |

#### NE: Network and Environment

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Manage pillar's Configuration Control Board | NE-1.1 | Change coordination and standing oversight for network resource configuration changes | Manage pillar |
| Device and Infrastructure's Configuration Frameworks | NE-1.2 | Source of the adopted hardening benchmark/STIG content extended to network devices | Device and Infrastructure domain |
| Program's central authentication service (Identity Platform) | NE-1.2 | Administrative authentication is bound to this service on the device management plane | Identity domain |
| Network Visibility's Centralized Network Telemetry and Analytics Platform (NE-3.1) | NE-1.3, NE-1.5, NE-2.1, NE-3.2 | Shared telemetry substrate consumed for protocol discovery, flow-log monitoring, endpoint monitoring, and correlated intrusion detection rather than each outcome standing up its own collection | Network and Environment (NE-3.1) |
| Data domain's encryption/cryptographic management outcomes | NE-1.3 | Transmission protection for the encrypted tunnel carrying a retained insecure protocol | Data domain |
| Network Micro Segmentation (NE-1.5) | NE-1.3 | Segment-and-named-peer flow restriction inherited by Compensating Controls Implementation | Network and Environment (NE-1.5) |
| Operate pillar's defensive-analysis and forensics infrastructure | NE-1.4 | Hosted on the isolated out-of-band management network this outcome builds, where the program sites it locally | Operate pillar |
| Cloud/platform provider's native private-endpoint and BGP/RPKI route-origin authorization mechanisms | NE-2.1 | Underlying provider mechanism realizing private connectivity and control-plane protection | Cloud Service Provider |
| Cloud platform provider's native virtual-network injection/delegation mechanism | NE-2.2 | Underlying provider mechanism for integrating PaaS/serverless services into the program's network | Cloud Service Provider |
| Cloud platform provider's native per-resource firewall capability | NE-2.3 | Underlying provider mechanism for service-native/resource-level firewalls | Cloud Service Provider |
| Cloud platform provider's native hub firewall service (incl. licensed advanced threat protection tier) | NE-2.4, NE-3.2 | Underlying provider firewall and IDPS capability the outcomes configure rather than build | Cloud Service Provider |
| Approved firewall/routing baseline (Network Centralization and Standardization, NE-1.1) | NE-2.4, NE-2.12 | Baseline that firewall policy authoring and PPSM registration build on and validate against | Network and Environment (NE-1.1) |
| Cloud platform provider's native DDoS mitigation (scrubbing) service | NE-2.5 | Underlying provider mechanism for network-layer DDoS absorption | Cloud Service Provider |
| Cloud platform provider's front door/application gateway/load balancer edge service | NE-2.6 | Underlying provider mechanism the WAF policy rides on | Cloud Service Provider |
| Application domain's Runtime API Inventory and Governance | NE-2.6 | Identifies undeclared interface routes and reaches the retire-or-govern determination that API Gateway Runtime Policy Enforcement carries out | Application domain |
| Key Management Plan (KMP) | NE-2.7 | Governs generation, rotation, and revocation of remote-access keys and certificates | Data domain / Cryptographic Management capability |
| DoD Category Assurance List (CAL) | NE-2.12 | External assurance-category standard every registered port/protocol/service entry is aligned to | DoD PPSM authority (external) |
| Managed DNS service provider | NE-3.3 | Hosts the managed resolver and authoritative zone service | Cloud Service Provider / external DNS vendor |
| Cloud platform provider's private DNS zone service | NE-3.4 | Underlying provider mechanism for private and private-endpoint DNS zones | Cloud Service Provider |
| Third-party DNS threat-intelligence feed vendor | NE-3.5 | Supplies the managed threat-protection indicator feed | External vendor |
| Identity domain's Single Sign-On (SSO) | NE-3.6 | SMTP authentication on the native mail platform inherits this service | Identity domain |
| External OSINT, breach/paste, and public-code-repository sources | NE-3.7 | Monitored for leaked program credentials and exposed secrets | External sources |

#### AP: Application

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Program's identity platform (authentication, authorization, session management; workload identity federation) | AP-1.3, AP-2.25 | Non-functional security requirements and CI credential issuance are written to consume the program's identity platform rather than build application- or pipeline-local equivalents | Identity domain |
| Program's secrets vault and credential rotation/revocation machinery | AP-2.4, AP-2.25, AP-5.8 | Confirmed source, pipeline, and runtime secret exposures are remediated by rotation through the vault rather than by deletion alone | Identity domain |
| Program's key management infrastructure / Key Management Plan (KMP) | AP-1.3, AP-2.13, AP-2.23 | Supplies and protects the cryptographic keys used for non-functional cryptographic requirements and for image/pipeline-definition signing | Data domain |
| Public transparency-log/OIDC issuer service (Sigstore-style keyless signing) or an in-enclave equivalent | AP-2.13 | Optional mechanism for the image-signing scheme's keyless signing arrangement | Sigstore ecosystem / program-operated equivalent |
| Third-party vulnerability advisory data feeds | AP-2.5, AP-2.11, AP-5.12 | Current vulnerability data the container scan, SBOM enrichment/correlation, and fielded-dependency rescan are run against | External advisory sources |
| Open-source component health/provenance signal (e.g., an OpenSSF Scorecard-equivalent) | AP-2.8 | Basis for the component provenance admissibility thresholds the dependency-review gate evaluates against | Third-party (OpenSSF or equivalent) |
| Program counsel | AP-2.8 | Settles which software licenses the program accepts, refuses, or requires case-by-case review | Program / Manage pillar |
| Permitted upstream public package indexes | AP-2.7 | Source ecosystem indexes the internal package proxy is explicitly scoped to fetch from | External package ecosystems |
| Externally published exploitability feeds (e.g., CISA KEV, EPSS) | AP-5.6 | Exploitability-ranking input for the unified vulnerability dashboard's prioritization view | CISA / FIRST |
| AI/LLM service | AP-2.1, AP-2.10 | Powers the inline AI-assisted code-security assistant and the AI-assisted adversarial analysis generation activity | Third-party AI vendor (or an accredited in-enclave equivalent) |
| Commercial external runtime services (APIs, identity providers, payment, geolocation, analytics vendors) and content delivery networks | AP-2.9 | External services and CDNs the fielded application calls or references at runtime | Third-party vendors |
| Third-party suppliers | AP-2.12 | Deliver vendor SBOMs and accompanying VEX statements for acquired/COTS products | External suppliers |
| Identity domain's Access Reviews machinery | AP-2.22 | Runs the build-infrastructure administrative access review as a campaign within existing access-review tooling | Identity domain |
| Independent external penetration-testing assessor | AP-3.5 | Provides the independent human-adversary engagement CA-8(1) requires | External assessor, engaged via Manage pillar supplier governance |
| Data domain's Data Discovery, Labeling, and Classification and Data Minimization Requirement Definition | AP-3.1 | Defines which fields require masking/synthesis and the minimization determination this outcome implements | Data domain |
| Data domain's data classification and Resource Tagging and Ownership Strategy (owner taxonomy) | AP-4.7, AP-5.7 | Source of the owner, criticality, and classification values enriching application and API inventory records | Data domain / Governance |
| Program's identity account records and central log/SIEM pipeline | AP-4.3 | Resolves approving/authoring identities to a person; inherits retention, protection, and search for the audit record | Identity domain / Operate pillar |
| Manage pillar's Plan of Action and Milestones (POA&M) process | AP-5.2 | Carries the program-level milestone monitoring and closure verification each STIG register entry is bound to | Manage pillar |
| Manage pillar's Compliance Evidence Collection and Retention outcome; OSCAL-consuming traceability artifact and SSP tooling | AP-5.11 | Aggregates the domain's evidence feed into the program-level repository and consumes the OSCAL export | Manage pillar / Governance |
| Adopted industry container/orchestration hardening benchmark (e.g., CIS) | AP-2.16 | External benchmark the program's own container hardening checks are reconciled against | Third-party standards body |

#### AI: Artificial Intelligence

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Manage pillar's AI/ML Governance Review Board / AI/ML Use Case Inventory (risk tiering) | AI-1.1 | Intake hands off use-case tiering and approval authority to this governance process | Program (Manage pillar) |
| Data domain's Data Minimization Requirement Definition (DMP) | AI-1.2 | Privacy requirements consume the data minimization decision rather than issuing a competing one | Program (Data domain) |
| Manage pillar's third-party and supply chain governance | AI-1.3 | Contractual flow-down of model selection/vendor criteria | Program (Manage pillar) |
| Foundation model publisher/vendor | AI-1.3, AI-1.5, AI-6.3 | Subject of supply chain, licensing, provenance-disclosure assessment; source of the checkpoint validated against a declared distribution path, digest, and signature; vendor of a hosted API the serving path calls | External vendor |
| Foundation model publisher's distribution channel, transparency log, and declared digest/signature | AI-1.5 | Verification target for provenance and integrity checks | External vendor |
| Program's key management infrastructure / KMP | AI-3.3, AI-4.12, AI-4.14 | Source of the ML artifact/pipeline signing identity and key material | Program (Data/Identity domains) |
| Identity domain's Access Reviews | AI-4.2 | Periodic re-attestation of training infrastructure access executed as a campaign inside this machinery | Program (Identity domain) |
| External vulnerability advisory feed | AI-4.6, AI-5.1 (implicitly, via RA-5 scanning pattern) | Source of current vulnerability data the dependency and pipeline scanners run against | External data provider |
| Third-party/open-weight model publisher or hub | AI-4.7 | Source of self-hosted model artifacts scanned before ingestion | External vendor |
| Package indexes, model hubs, and dataset sources | AI-4.3 | Outbound allow-listed destinations a training run legitimately fetches from | External providers |
| Third-party or crowdsourced labeling service/vendor | AI-2.2 | Subject of supply chain assessment and authenticated label submission | External vendor |
| Data domain's DLP/classification tooling, ABAC, and Default Data at Rest Encryption | AI-2.1 (indirect), AI-2.3, AI-3.4, AI-6.4, AI-6.6, AI-6.11 | Detection patterns, sensitivity labels, attribute/policy engine, and encryption mechanism consumed rather than duplicated | Program (Data domain) |
| Identity domain's vault, rotation machinery, and existing authentication paths | AI-4.5, AI-4.19, AI-5.4, AI-6.3 | Credential vaulting/rotation and submitter/human/service authentication relied on rather than rebuilt | Program (Identity domain) |
| Third-party/foundation model API vendor | AI-6.3 | Subject of data residency/retention terms, credential issuance, and security posture monitoring for the life of the dependency | External vendor |
| Identity domain's AI Agent Identities (Agent Tool/API Access Scoping, High-Risk Action Human Approval Gate) | AI-6.7, AI-7.2 (remediation routing) | Identity-layer entitlement scoping and human-approval gate this outcome's per-call check and provenance trigger sit downstream of | Program (Identity domain) |
| External published jailbreak/prompt-injection technique research | AI-7.1 | Source material the maintained test corpus is refreshed from | External research community |
| Commissioned red team | AI-7.7 | Independent human-led adversarial testing party | External or independent internal party |
| Vendor/third-party API model provider | AI-9.8 | Deletion confirmation and evidence retention for decommissioning a vendor-hosted model | External vendor |
| Managed/commercial MLOps platform vendor | AI-4.8, AI-4.10 (where platform is vendor-supplied) | Determines what training-platform configuration and interfaces are testable/scannable vs. configuration-only | External vendor |

#### DA: Data

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| AI/ML domain's Scoping, Requirements, and Design capability | DA-1.1, DA-1.3 | Consumes classification labels and the provenance/chain-of-custody record as inputs rather than restating them | AI/ML domain |
| Manage pillar's Security Categorization | DA-1.1 | Source of the information-type definitions this outcome labels instances against | Manage pillar |
| Identity domain's Adaptive, Risk-Based Access Control | DA-1.2 | Joint claim holding the identity-layer, access-time slice of attribute-based enforcement | Identity domain |
| Identity domain's Directory/Platform Core Infrastructure (authoritative attribute stores) | DA-1.2 | Source of the subject attributes ABAC policies evaluate | Identity domain |
| AI/ML domain's Dataset Lineage and Version Control | DA-1.3 | Declines its own provenance claim and depends on this outcome for the ingested-data slice | AI/ML domain |
| Operate pillar's incident response process | DA-1.4, DA-3.9 | Receives escalated/confirmed data-service findings and revocation containment actions | Operate pillar |
| Program's central/enterprise monitoring platform | DA-1.4 | Receives forwarded data-service alerts for correlation with identity and network events | Operate pillar / program SOC |
| Data Discovery, Labeling, and Classification (DA-1.1) | DA-1.5, DA-1.7, DA-2.1 | Source of the classification labels every downstream enforcement, release, and encryption decision rests on | Data domain (this program) |
| Operate pillar's UEBA / Insider Threat Detection | DA-1.5 | Complementary enterprise behavioral layer, not replaced by this outcome's data-centric scoring | Operate pillar |
| Program's rights service and identity platform | DA-1.6 | Recipient's ability to reach these is the practical limit of DRM enforcement | Identity domain / program rights service |
| Data Management Plan (DMP) (DA-1.9) | DA-1.7 | Source of the de-identification technique and parameter decisions applied | Data domain (this program) |
| AI/ML domain's Privacy-Attack Testing | DA-1.7 | Tracked jointly as the model-side complement of the SI-19(8) motivated-intruder standard | AI/ML domain |
| PSO's physical security and personnel controls (JSIG) | DA-1.8 | Governs the physical/personnel half of media protection this outcome's system-side procedures complement | PSO |
| Manage pillar's governance | DA-1.8 | Overarching media-protection policy issuance and review obligations | Manage pillar |
| Cross-capability DA-1 activity inputs (attribute schema, detection thresholds, DLP rules, insider-risk scope, DRM mapping, de-identification parameters, provenance-verification blocking decisions) | DA-1.9 | Determinations produced elsewhere in the domain and consolidated into the DMP | Data domain (this program) |
| AI/ML domain's Inference-Time PII Handling | DA-1.9 | Records its retention/disposition and third-party AI service determinations against this plan | AI/ML domain |
| Attribute-Based Data and Application Access Enforcement (ABAC) (DA-1.2) | DA-2.1 | Source of the attribute vocabulary the classification-to-encryption mapping is evaluated against | Data domain (this program) |
| Data Rights Management (DRM) (DA-1.6) | DA-2.1 | Holds the complementary rights-bound, revocable protection this outcome's label-keyed encryption does not carry | Data domain (this program) |
| Cryptographic Management's Approved Cryptographic Algorithm/Protocol Baseline Enforcement (DA-3.1) | DA-2.2, DA-2.3, DA-3.8 | Source of the approved algorithm/module baseline TLS and SSH/RDP policy selects from; TLS Encryption Enforcement names DA-3.8 as owner of its renewal/binding machinery | Data domain (this program) |
| Network and Environment domain's Insecure Services and Protocols | DA-2.2, DA-2.3 | Owns estate-wide retirement of deprecated TLS versions and nonsecure protocol listeners | Network and Environment domain |
| Network and Environment domain's Secure Remote Access / Remote Access Key Management | DA-2.3 | Owns the remote-access path/broker and the keys/certificates establishing the sessions this outcome hardens the protocol for | Network and Environment domain |
| Encryption Key Ownership and Control (DA-2.5) | DA-2.4, DA-3.1, DA-3.3, DA-3.4, DA-3.5 | Source of the key-ownership-tier determination these outcomes implement, enforce against, or were named by | Data domain (this program) |
| AI/ML domain's On-Device Extraction Resistance | DA-2.4 | Disjoint-by-environment claim (device versus this outcome's cloud confidential-computing case) of SC-39(1) | AI/ML domain |
| Cryptographic Management's HSM and Hardware Root-of-Trust Management (DA-3.4) | DA-2.4 | Holds protected key-material storage (SC-28(3)) this outcome's default at-rest encryption relies on | Data domain (this program) |
| Key Management Policies and Infrastructure (DA-3.3) | DA-2.5, DA-3.4, DA-3.5 | Establishing infrastructure these outcomes' key material runs on or derives protection from | Data domain (this program) |
| Key Lifecycle Automation (DA-3.5) | DA-2.5, DA-3.3 | Managing half (rotation, provisioning) implementing the key-ownership decision | Data domain (this program) |
| Key Management Plan (KMP) (DA-3.13) | DA-2.5, DA-3.7, DA-3.9 | Governing document the ownership decision, certificate profiles, and revocation procedures are recorded in | Data domain (this program) |
| AI/ML domain's Model Artifact Encryption and Watermarking | DA-2.5 | Names this outcome as the source of its own customer-managed-key decision | AI/ML domain |
| Application and AI/ML domains' signing outcomes | DA-3.1, DA-3.13 | Draw signature algorithms and artifact-signing key arrangements from this baseline/plan | Application domain / AI/ML domain |
| Application domain's system and services acquisition outcomes | DA-3.2 | Hold the SA-8 security-engineering-principles claim rather than this outcome | Application domain |
| FIPS 140 / Approved Cryptographic Module Baseline (DA-3.1) | DA-3.2, DA-3.4 | Source baseline PQC migration steps become enforceable through; declines operator authentication for software modules, reserving it to DA-3.4 | Data domain (this program) |
| Default Data at Rest Encryption (DA-2.4) | DA-3.4 | Declines the protected-key-storage claim, reserving it to this outcome | Data domain (this program) |
| Operate pillar's Backup Encryption Key Lifecycle Management | DA-3.5, DA-3.13 | Draws escrow arrangements and key arrangements from these outcomes rather than defining a parallel one | Operate pillar |
| Identity domain's Automated Secret Rotation (Secrets and Credentials Protection) | DA-3.5 | Distinct object and cadence — non-person-entity authenticators versus cryptographic key material | Identity domain |
| Identity domain's Privileged Access Control | DA-3.6, DA-3.10 | Source of the role definitions this outcome binds key and vault permissions to | Identity domain |
| Identity domain's Just in Time Access | DA-3.6, DA-3.10 | Elevation path into the key custodian role and for human vault access | Identity domain |
| Application domain's Approver and Reviewer Audit Log | DA-3.6 | Tracked-together, distinct AC-5 subject slice (approving versus authoring identity on a code change) | Application domain |
| Identity domain's Server and Services Authentication | DA-3.7 | Relying-party trust-anchor and client-certificate selection, tracked together for SC-17 | Identity domain |
| Certificate Lifecycle and Revocation (DA-3.9) | DA-3.7, DA-3.8 | Holds the revocation/status-publication slice; monitors the residual renewal population DA-3.8 cannot reach | Data domain (this program) |
| Identity domain's Certificate-Based Credentials | DA-3.7 | States that issuance, distribution, and lifecycle of its service-account certificates is owned by this outcome | Identity domain |
| Certificate Policies and Integration (DA-3.7) | DA-3.8, DA-3.9 | Issuance policy/profiles set the validity periods renewal operates against; tracked together for SC-17 | Data domain (this program) |
| Identity domain's Credential Status Checking (OCSP/CRL) and External Credential Validation and Revocation Checking | DA-3.9 | Query the revocation-status infrastructure this outcome publishes | Identity domain |
| Identity domain's Cloud Workload Identities | DA-3.10 | Establishes the platform-native workload identity the vault accepts | Identity domain |
| Identity domain's Non-Privileged Access Control and Privileged Access Control | DA-3.10 | Role model this outcome binds vault resources to rather than defining a third one | Identity domain |
| Network and Environment domain's Network Topology Design and Subnet Allocation and Segmentation Plan | DA-3.11 | Tracked together for SC-7(21) — macro-boundary isolation versus this outcome's single-service isolation | Network and Environment domain |
| Identity domain's emergency access arrangements | DA-3.11 | Administrative/break-glass path recorded alongside the KMP for vault network hardening | Identity domain |
| Identity domain's Secrets and Credentials Protection (Secrets Continuous Monitoring) | DA-3.12 | Complementary scope split — non-person-entity secret consumption/rotation versus vault infrastructure monitored here | Identity domain |
| Operate pillar's security operations workflow | DA-3.12 | Receives routed vault threat-detection alerts for correlation | Operate pillar |
| Network and Environment domain's Remote Access Key Management | DA-3.13 | Resolves the "the KMP" reference for remote-access key material | Network and Environment domain |
| Network and Environment domain's Trusted DNS Service | DA-3.13 | Zone-signing key material depends on the KMP | Network and Environment domain |

#### DE: Detection

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Cloud/platform providers' native detection services | DE-1.1 | Provider-operated detection engines the program enables, tunes, and relies on for baseline analysis | Cloud/platform providers |
| Breach and attack simulation (BAS) platform | DE-1.2 | Vendor platform and technique library the program deploys and schedules to validate detections | BAS platform vendor |
| Unified XDR/correlation platform | DE-1.3 | Vendor platform providing the cross-source correlation engine | XDR platform vendor |
| External threat intelligence feed providers | DE-1.3, DE-1.4 | Actor, campaign, and indicator intelligence ingested, disseminated into detection content, and used to prioritize hunt hypotheses | Threat intelligence vendors/ISACs/community feeds |
| Deception technology platform | DE-1.5 | Honeytoken and honeypot management tooling (vendor not specified in source text) | Deception technology vendor |
| UEBA/behavioral analytics platform | DE-1.6 | Profiling and anomaly-scoring engine for the enterprise behavioral layer | UEBA platform vendor |
| Identity platform's native risk-detection/threat-detection service | DE-1.8 | Sign-in risk and compromise indicators this outcome analyzes and alerts on | Identity platform vendor |
| Cloud providers' native control-plane/activity logging services | DE-2.1 | Generates the control-plane and identity records this outcome centralizes | Cloud providers |
| Cloud providers' native data-plane audit logging services | DE-2.2 | Generates the metered data-plane audit stream this outcome enables and centralizes | Cloud providers |
| Container orchestration platform audit-logging feature and container registry event/audit stream | DE-2.3 | Generates cluster control-plane, runtime, and registry records | Orchestration platform / registry vendors |
| Endpoint protection/EDR agent vendor | DE-2.5 | Detection, quarantine, policy-change, tamper, and agent-health events forwarded into the logging pipeline | EDR/endpoint protection vendor |
| Web application firewall (WAF) vendor / cloud provider WAF service | DE-2.6 | Evaluated-request records this outcome collects | WAF vendor / cloud provider |
| API gateway platform | DE-2.6 | Abuse-signal and quota/rate-limit records the program's API tier produces | API gateway vendor |
| Cloud provider / network vendor native flow-log, firewall-log, and DNS resolver logging services | DE-2.7 | Generates the flow, firewall, and resolver records this outcome collects and stitches | Cloud/network vendors |
| SIEM platform vendor | DE-3.1, DE-3.3 | Ingestion, indexing, query tiers, correlation engine, and native immutable/WORM storage feature | SIEM platform vendor |
| Third-party AI assistant/model API | DE-3.1 | Vendor-operated model the platform reaches over an API for AI-assisted analysis | SaaS LLM/AI vendor |
| Downstream retention destinations (data lake, mission-partner archive, third-party retention service) | DE-3.2 | External forwarding targets whose own retention must be independently confirmed | Destination-owning third party or partner |
| External authoritative time source | DE-3.4 | GPS/oscillator-backed stratum, public NTP, or cloud provider time service the program's clocks discipline against | External time source provider / cloud provider |

#### RS: Response

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Cloud service provider's native threat protection service/platform | RS-1.1, RS-1.4 | Provides threat detection findings/case objects wired into response actions (RS-1.1); exposes its own security/abuse contact record that must be populated with a monitored address (RS-1.4) | Cloud Service Provider (CSP) |
| Artificial Intelligence domain's kill-switch/rollback mechanism | RS-1.1 | Containment/eradication action invoked by AI/ML incident runbooks (model rollback, serving-traffic quarantine) in place of network isolation | Program – Artificial Intelligence domain (internal) |
| Recovery domain's Contingency Planning capability | RS-1.3, RS-2.4, RS-3.6 | Exercise testing coordinated with contingency/continuity/DR plan owners (RS-1.3); criticality ratings drawn from one shared asset register with the business impact analysis (RS-2.4); restoration gated by this domain but performed by that domain's backup/restoration/DR machinery (RS-3.6) | Program – Recovery domain (internal) |
| Commercial paging/notification service provider | RS-1.5 | On-call alerting/paging channel reached by the notification workflow | Third-party paging/notification vendor |
| Implicated vendor or supply-chain organization | RS-1.6 | Joint incident-handling coordination: investigation scoping, eradication/patch timelines, technical-finding exchange | External vendor / supply-chain organization |
| Designated cyber defense service provider (CDSP) / ISAC / external correlation partner | RS-1.6 | Cross-organization incident information sharing (indicators, scope, technique observations) while an incident is active | External CDSP / ISAC / correlation partner |
| AO, government reporting authorities, and mission/supply-chain stakeholders | RS-1.6 | Recipients of regulatory/AO incident reporting and of disclosure to affected parties, service providers, and supply-chain organizations | AO / government reporting authorities / mission partners |
| IT service management (ITSM) / ticketing system of record | RS-2.1, RS-2.5, RS-3.1, RS-3.7 | System of record the incident record is bound to, synchronized with, and (for lessons-learned) driven to closure in | Program (COTS ITSM vendor) |
| Detection domain's SIEM / log search and correlation platform | RS-2.2, RS-2.5, RS-3.1 | Investigation search/correlation platform reused rather than duplicated (RS-2.2); severity model applied against and orchestration triggers sourced from this platform (RS-2.5, RS-3.1) | Program – Detection domain (internal; may be a COTS SIEM product) |

#### RC: Recovery

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Data domain's Key Management Plan (KMP) / Key Lifecycle Automation | RC-1.2, RC-2.2 | Supplies generation, rotation, distribution, destruction, and escrow of the encryption keys backup copies and jobs are written under | Data domain |
| Identity domain's Secrets and Credentials Protection (Secrets Vault) | RC-1.3 | Issues and vaults the credentials purpose-written custom backup jobs authenticate with | Identity domain |
| SaaS/vendor native export or backup capability | RC-1.3 | External vendor-provided export/backup mechanism enabled and routed into the program's protected store | External SaaS/vendor providers |
| Device and Infrastructure domain's Resource Tagging and Ownership Strategy | RC-1.5 | Supplies the ownership and classification tag taxonomy the automated policy-binding rules read | Protect pillar / Device and Infrastructure domain |
| Device and Infrastructure domain's Asset Inventory and Discovery | RC-1.7 | Supplies the asset inventory the coverage/compliance reconciliation runs against | Protect pillar / Device and Infrastructure domain |
| Identity domain's Privileged Access Management (Just in Time Access) | RC-2.1 | Provides the elevation path into destructive backup administrative roles rather than standing membership | Identity domain |
| Cloud provider secondary-region/availability domain | RC-2.3, RC-3.4 | Hosts the geographically separated backup copy and the alternate processing site under a separate failure/administrative domain | Cloud Service Provider |
| Manage pillar's Business Impact Analysis (BIA) | RC-3.1, RC-4.1 | Supplies the mission-consequence data used to derive RTO/RPO figures and to identify critical assets (CP-2(8)) | Manage pillar |
| Identity Platform and Data domain key management service | RC-3.2 | Verified as an in-scope restoration prerequisite during recovery testing rather than assumed available | Identity domain / Data domain |
| External service providers supporting failover operations | RC-3.3 | Coordinated with during full-scale disaster recovery exercises per CP-4(1) | External service providers |
| Alternate telecommunications service provider(s) | RC-3.4 | Contracted circuit(s) diverse in physical path, carrier, and building entry from the primary | External telecommunications carrier |
| Cloud-hosted mission application/service | RC-3.5 | Its outage is the trigger condition the manual/degraded-mode fallback procedures respond to | Cloud Service Provider |
| Response domain's Incident Response Plan (IRP) | RC-4.1 | Coordination boundary between incident handling and the contingency restoration this plan governs | Response domain |
| Manage pillar's Security Policy Framework | RC-4.1 | Holds the family-level contingency policy hierarchy the CP's CP-1 (partial) claim operationalizes | Manage pillar |
| Alternate site operator and telecommunications provider (external parties) | RC-4.1 | Hold the portions of the CP naming them, extracted and distributed for their roles in an activation | External parties (alternate site operator, telecom provider) |

#### GV: Governance

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Authorizing Official (AO) / Designated Authorizing Official (DAO) | GV-1.4, GV-1.5, GV-4.4, GV-5.1, GV-5.3, GV-5.5, GV-5.6, GV-5.8, GV-5.9, GV-5.11 | Approval, concurrence, decision authority, escalation recipient, retailoring/reauthorization trigger agreement, and package/status adjudication | AO/DAO (JSIG accrediting authority) |
| Program Security Officer (PSO) | GV-2.4 | Personnel action/sanction process for rule-of-behavior violations, outside SABER scope | PSO |
| Suppliers/Vendors (general population, including subcontractors and upstream manufacturers) | GV-3.1, GV-3.2, GV-3.3, GV-3.5 | Subject of security questionnaires, contract clauses and flow-down, dependency/concentration mapping, and SCRM sourcing/inspection/disposal requirements | Vendor/Supplier |
| DCSA (Defense Counterintelligence and Security Agency) | GV-3.1 | Issuer of FOCI mitigation instruments (SSA, Board Resolution, Voting Trust, Proxy Agreement) recorded as a risk-tiering input | DCSA |
| Cloud AI service providers / vendors embedding AI features in products | GV-4.1 | Source population for discovery of AI/ML use not submitted through engineering intake | Vendor/CSP |
| MITRE ATLAS threat taxonomy | GV-4.2 | External taxonomy the program-level AI threat ranking is assessed against | MITRE |
| Departmental (DoW) Responsible AI directive | GV-4.3 | External policy instrument that can elevate this outcome's maturity requirement from recommended to mandatory | DoW |
| NIST AI RMF and DoD/DoW RAI directives / AI-specific instruments | GV-4.5 | External obligation set the regulatory crosswalk is maintained against | NIST/DoD |
| AI/ML suppliers, model producers, and foundation-model API vendors | GV-4.6 | Subject of organizational risk tiering, finding disposition, and registration | Vendor/Model Producer |
| Selected commercial tool, cloud-service, and product vendors | GV-5.2 | Subject of the product/tool selection decisions the implementation plan records | Vendor |
| NIST SP 800-60 information-type catalog and CNSSI 1253 | GV-5.4 | External catalogs the ITCSC's information types and values are drawn from | NIST/CNSS |
| External connected systems' owning organizations | GV-5.7 | Signatories and counterparties to interconnection agreements, interface terms, and notification obligations | External Partner Organization |

#### RK: Risk

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| SCTM (Security Controls Traceability Matrix) | RK-1.3, RK-1.5 | Integration target / authoritative source for the tailored control list | Authorization Management capability |
| AI/ML Governance Review Board | RK-1.4 | Upstream routing of residual AI/ML risk-acceptance requests | AI/ML Governance capability |
| Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking | RK-1.4 | Upstream routing of vendor/supply-chain residual risk requiring acceptance | Third-Party and Supply Chain Governance capability |
| ATO Condition/POA&M Closure Tracking and Interconnection Agreement Periodic Review and Renewal | RK-1.4 | Upstream routing of residual authorization-condition risk requiring acceptance | Authorization Management capability |
| Policy Exception Management | RK-1.4 | Escalation of exception requests whose residual exceeds tolerance | Governance domain (sibling capability) |
| External assessment procedure catalog | RK-1.5 | Source of examine/interview/test procedures for plan authoring | External (e.g., NIST SP 800-53A) |
| Control Assessment Scheduling | RK-1.5, RK-1.6 | Assessor selection and cycle scheduling feeding the plan and report | Compliance domain |
| Independent security control assessor | RK-1.6 | Performs the assessment underlying the SAR | Third-party / external assessor |
| Compliance Evidence Collection and Retention | RK-1.8 | Repository for POA&M closure evidence | Compliance domain |
| SSP Periodic Review and Revision | RK-1.8 | Route for updating implementation statements after a correction | Authorization Management capability |
| Standards bodies, vendor roadmaps, and research publications | RK-1.9 | Horizon-scanning inputs for the technology watch list | External |
| AI/ML Use Case Inventory and AI/ML Vendor/Model Risk Assessment | RK-1.9 | Assessment of AI/ML-specific candidate technologies | AI/ML Governance capability |
| Commercial, government, open-source, and community threat intelligence feeds/subscriptions | RK-2.1 | Sources answering the program's stated intelligence requirements | External / third-party |
| External threat reporting sources and common technique taxonomy | RK-2.2 | Inputs to tradecraft/TTP tracking and mapping | External (e.g., ATT&CK-style taxonomy) |
| Sharing organizations, ISACs, and government sharing programs | RK-2.3 | Membership enabling bidirectional indicator exchange | External / third-party |
| STIX/TAXII (or equivalent) structured exchange platform | RK-2.3 | Transport/format for indicator sharing and hand-off | External standard / tooling |
| Indicator of Compromise (IOC) Feed Management | RK-2.3 | Receiving ingestion pipeline whose format requirements the hand-off must match | Operate pillar |
| Risk Assessment Methodology and Risk Appetite and Tolerance Definition | RK-3.1 | Scoring units and tolerance bands consumed by the ranking model | RK-1 (cross-capability, this domain) |
| Business Impact Analysis | RK-3.1 | Mission-criticality ratings consumed by the ranking model | RK-3.2 (cross-capability, this domain) |
| Asset Criticality and Business Impact Assessment (shared asset register) | RK-3.2 | Joint asset/criticality register shared between the two determinations | Response domain |

#### CO: Compliance

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| Upstream STIG/benchmark scanning and configuration-monitoring capabilities (compute, storage, platform-service, identity, and application) | CO-1.2 | Produce the machine-readable evaluation results this outcome ingests, schedules, and consolidates rather than duplicating | Protect pillar (Device and Infrastructure domain) / Application domain |
| Continuous Monitoring Plan (ConMon) | CO-1.2 | Fixes the cadence this outcome's evaluation scheduling orders against | CO-2.1 (Compliance domain) |
| Pillar-level evidence-producing feeds | CO-1.3 | Populate the program-level evidence repository as artifacts are produced | Various pillars (Protect, Operate, Manage) |
| Downstream governance/risk dashboards (Security Governance and Steering Committee, Risk Register and Tracking, AI/ML Governance Review Board) | CO-1.3 | Draw their own control-status view from this outcome's Compliance Posture Dashboard rather than tracking it separately | Governance domain / Risk domain / AI/ML Governance capability |
| Authorizing Official (AO) | CO-2.1 | Approval required to make the plan's monitoring and assessment frequencies binding | Program Authorizing Official |
| Downstream monitoring and assessment outcomes' results | CO-2.1 | Provide the empirical record the plan's cadence is revised against | Various (Compliance domain and other domains) |
| Independent assessor or assessment team | CO-2.2 | Conducts control assessments and ongoing monitoring assessment under a defined independence test | Engaged assessment organization |
| External organization's assessment results | CO-2.2 | Leveraged in place of a duplicate assessment where the program's stated acceptance requirements are met | External organization (e.g., cloud/shared-service provider) |
| Security Assessment Report (SAR) | CO-2.3 | Instrument through which this cycle's findings are reported rather than a second report format | Risk domain |
| Specialized assessment techniques/exercises (red teaming, adversary emulation) | CO-2.3 | Techniques the annual cycle draws on when its methodology elects to include them | AI/ML Governance capability (Red Teaming) / Operate pillar (Adversary Emulation and Detection Validation) |
| Risk Assessment Methodology, Risk Appetite and Tolerance Definition, Risk-Based Remediation Prioritization | CO-3.1 | Reference standards the audit's plan review reads in-scope plans against for consistency | Risk domain |
| Compliance Evidence Collection and Retention (evidence repository) | CO-3.2, CO-4.2 | Source of dated evidence subsets for audit responses; retention store for completed privacy impact assessments | CO-1.3 (Compliance domain) |
| External requesting body (inspector general, service audit agency, customer assessment team, certification body) | CO-3.2 | Drives the authority, scope, and deadline of the audit response | External party outside the program |
| AI/ML Governance capability's AI/ML Use Case Inventory | CO-4.1 | Holds the AI/ML-specific slice of the system inventory this outcome's PII inventory complements | Governance domain (AI/ML Governance capability) |
| Policy and Awareness's Security Awareness and Training Program | CO-4.1 | Delivers the PII-handling instruction content this outcome scopes | Policy and Awareness capability |
| Privacy Impact Assessments (PIA) intake process | CO-4.1 | Populates the PII inventory this outcome maintains | CO-4.2 (Compliance domain) |
| Body of Evidence (BOE) Compilation | CO-4.2 | Carries completed privacy impact assessments into the authorization package | Authorization Management capability |
| System Security Plan (SSP) | CO-4.2 | Reflects privacy impact assessment determinations rather than restating them | Authorization Management capability |
| Data domain's Data Discovery, Labeling, and Classification and Attribute-Based Data and Application Access Enforcement (ABAC) | CO-4.2 | Enforce the authorized-use and purpose-limitation determinations this outcome documents | Data domain |
| Artificial Intelligence domain's Privacy Requirements Definition and AI Use Case Intake and Onboarding | CO-4.2 | Parallel design-time path for ML-scoped PII processing, a disjoint but coordinated population | Artificial Intelligence domain |

---

## 7. Control Mapping Coverage Summary

One row per control or enhancement cited by an in-scope outcome in Section 5, regardless of how many outcomes it takes to satisfy it. This is the traversable index into Section 5 — build the program's Security Controls Traceability Matrix from this table once the SADD is approved, rather than re-deriving the mapping a second time.

**Note on completeness:** this table is compiled bottom-up from the outcomes this SADD selected into scope; it is not yet cross-walked top-down against the program's actual AO-tailored control list (which was not available when this instance was populated — see Section 2's `[cite the tailoring decision record]` placeholder). Once that tailored list is in hand, reconcile it against this table to find any tailored control with no corresponding row, and carry that finding into Section 9's Gap Register.

| Control ID | Full / Partial | Owning Outcome(s) | Pillar / Domain |
|---|---|---|---|
| AC-1 | Partial | ID-5.1 | Protect / Identity |
| AC-2 | Partial | ID-1.2, ID-1.3, ID-1.7, ID-1.9 | Protect / Identity |
| AC-2(1) | Partial | ID-1.1, ID-1.8 | Protect / Identity |
| AC-2(2) | Partial | ID-4.6, ID-4.7 | Protect / Identity |
| AC-2(3) | Partial | ID-1.8, ID-3.2 | Protect / Identity |
| AC-2(6) | Partial | ID-1.7, ID-4.3 | Protect / Identity |
| AC-2(7) | Partial | ID-1.9, ID-4.1 | Protect / Identity |
| AC-2(9) | Partial | ID-4.4 | Protect / Identity |
| AC-2(12) | Partial | ID-4.6 | Protect / Identity |
| AC-3(2) | Partial | ID-3.3 | Protect / Identity |
| AC-3(7) | Partial | ID-2.4, ID-4.1 | Protect / Identity |
| AC-3(12) | Partial | ID-1.6 | Protect / Identity |
| AC-3(13) | Partial | ID-2.5 | Protect / Identity |
| AC-6 | Partial | ID-1.7, ID-2.4, ID-3.1, ID-3.2, ID-3.3 | Protect / Identity |
| AC-6(2) | Full | ID-4.2 | Protect / Identity |
| AC-6(3) | Partial | ID-4.2 | Protect / Identity |
| AC-6(5) | Full | ID-4.1 | Protect / Identity |
| AC-6(7) | Full | ID-1.9 | Protect / Identity |
| AC-8 | Full | ID-2.1 | Protect / Identity |
| AC-12 | Partial | ID-2.6, ID-3.3 | Protect / Identity |
| AC-17(1) | Partial | ID-4.7 | Protect / Identity |
| AU-10 | Partial | ID-3.3 | Protect / Identity |
| AU-14 | Partial | ID-4.4 | Protect / Identity |
| AU-14(3) | Partial | ID-4.4 | Protect / Identity |
| CA-7 | Partial | ID-5.2 | Protect / Identity |
| CM-6 | Partial | ID-1.4, ID-1.5 | Protect / Identity |
| CP-13 | Partial | ID-4.6 | Protect / Identity |
| IA-2 | Full | ID-1.3 | Protect / Identity |
| IA-2(1) | Full | ID-2.1 | Protect / Identity |
| IA-2(2) | Full | ID-2.1 | Protect / Identity |
| IA-2(5) | Partial | ID-4.4 | Protect / Identity |
| IA-2(8) | Partial | ID-2.1 | Protect / Identity |
| IA-2(10) | Full | ID-2.3 | Protect / Identity |
| IA-2(12) | Partial | ID-2.1 | Protect / Identity |
| IA-4 | Partial | ID-1.1, ID-1.8 | Protect / Identity |
| IA-4(4) | Full | ID-1.1 | Protect / Identity |
| IA-5 | Partial | ID-1.5, ID-2.2 | Protect / Identity |
| IA-5(1) | Partial | ID-2.1 | Protect / Identity |
| IA-5(2) | Partial | ID-1.2, ID-2.2, ID-3.2 | Protect / Identity |
| IA-5(6) | Partial | ID-3.6, ID-4.4 | Protect / Identity |
| IA-5(7) | Partial | ID-3.1, ID-3.5, ID-3.6 | Protect / Identity |
| IA-8 | Full | ID-1.2 | Protect / Identity |
| IA-8(1) | Partial | ID-1.2 | Protect / Identity |
| IA-8(2) | Partial | ID-1.2 | Protect / Identity |
| IA-8(4) | Full | ID-1.2 | Protect / Identity |
| IA-8(5) | Full | ID-1.2 | Protect / Identity |
| IA-9 | Partial | ID-3.1, ID-3.2, ID-3.4 | Protect / Identity |
| IA-11 | Full | ID-2.6 | Protect / Identity |
| IA-12 | Full | ID-1.1 | Protect / Identity |
| IA-12(1) | Full | ID-1.1 | Protect / Identity |
| IA-12(2) | Partial | ID-1.1 | Protect / Identity |
| IA-12(3) | Partial | ID-1.1 | Protect / Identity |
| IA-12(6) | Full | ID-1.2 | Protect / Identity |
| MA-4 | Partial | ID-4.7 | Protect / Identity |
| MA-4(1) | Partial | ID-4.7 | Protect / Identity |
| PS-7 | Partial | ID-4.7 | Protect / Identity |
| SA-9 | Partial | ID-3.3 | Protect / Identity |
| SC-17 | Partial | ID-3.4 | Protect / Identity |
| SC-23 | Partial | ID-2.6 | Protect / Identity |
| SI-4 | Partial | ID-3.5 | Protect / Identity |
| SI-4(2) | Partial | ID-1.4, ID-1.6 | Protect / Identity |
| SI-10 | Partial | ID-2.3 | Protect / Identity |
| SI-10(5) | Partial | ID-2.3 | Protect / Identity |
| CM-8 | Partial | DI-1.1, DI-2.3 | Protect / Device and Infrastructure |
| CM-8(1) | Partial | DI-1.1 | Protect / Device and Infrastructure |
| CM-8(2) | Partial | DI-1.1 | Protect / Device and Infrastructure |
| CM-8(3) | Partial | DI-1.1 | Protect / Device and Infrastructure |
| CM-8(4) | Full | DI-1.3 | Protect / Device and Infrastructure |
| AC-6(1) | Partial | DI-1.4 | Protect / Device and Infrastructure |
| CM-6(1) | Partial | DI-2.1, DI-4.4, DI-4.5, DI-4.6 | Protect / Device and Infrastructure |
| CM-3 | Partial | DI-2.2 | Protect / Device and Infrastructure |
| CM-3(2) | Full | DI-2.2 | Protect / Device and Infrastructure |
| CM-4 | Partial | DI-2.2 | Protect / Device and Infrastructure |
| CM-4(1) | Partial | DI-2.2 | Protect / Device and Infrastructure |
| MP-6 | Partial | DI-2.3 | Protect / Device and Infrastructure |
| MP-6(1) | Partial | DI-2.3 | Protect / Device and Infrastructure |
| SA-22 | Partial | DI-2.3 | Protect / Device and Infrastructure |
| CM-2 | Partial | DI-3.1, DI-3.2, DI-3.3, DI-3.4 | Protect / Device and Infrastructure |
| CM-2(2) | Partial | DI-3.1 | Protect / Device and Infrastructure |
| CM-7 | Partial | DI-3.2, DI-3.4, DI-4.2 | Protect / Device and Infrastructure |
| CM-7(1) | Partial | DI-4.3 | Protect / Device and Infrastructure |
| CM-2(3) | Partial | DI-4.8 | Protect / Device and Infrastructure |
| SI-2 | Partial | DI-4.8 | Protect / Device and Infrastructure |
| SI-2(2) | Partial | DI-4.8 | Protect / Device and Infrastructure |
| SI-2(3) | Partial | DI-4.8 | Protect / Device and Infrastructure |
| SI-5 | Partial | DI-4.8 | Protect / Device and Infrastructure |
| RA-5 | Partial | DI-4.8, DI-5.4 | Protect / Device and Infrastructure |
| RA-5(2) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| RA-5(5) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| RA-7 | Partial | DI-4.8, DI-4.9 | Protect / Device and Infrastructure |
| SI-4 | Partial | DI-4.9, DI-5.4 | Protect / Device and Infrastructure |
| RA-10 | Partial | DI-5.4 | Protect / Device and Infrastructure |
| SI-4(2) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| SI-4(5) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| SI-4(7) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| SI-4(24) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| SI-7(1) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| SI-7(9) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| SI-7(10) | Partial | DI-5.4 | Protect / Device and Infrastructure |
| CM-7(2) | Partial | DI-5.1 | Protect / Device and Infrastructure |
| CM-7(5) | Partial | DI-5.1 | Protect / Device and Infrastructure |
| MP-7 | Partial | DI-5.1 | Protect / Device and Infrastructure |
| SC-41 | Partial | DI-5.1 | Protect / Device and Infrastructure |
| SI-3 | Partial | DI-5.2 | Protect / Device and Infrastructure |
| SC-7(12) | Partial | DI-5.3 | Protect / Device and Infrastructure |
| SI-7 | Partial | DI-5.3 | Protect / Device and Infrastructure |
| SI-16 | Partial | DI-5.3 | Protect / Device and Infrastructure |
| IR-4 | Partial | DI-5.5 | Protect / Device and Infrastructure |
| IR-4(1) | Partial | DI-5.5 | Protect / Device and Infrastructure |
| IR-4(4) | Partial | DI-5.5 | Protect / Device and Infrastructure |
| IR-4(5) | Partial | DI-5.5 | Protect / Device and Infrastructure |
| IR-4(12) | Partial | DI-5.5 | Protect / Device and Infrastructure |
| CM-1 | Partial | DI-6.1 | Protect / Device and Infrastructure |
| CM-9 | Full | DI-6.1 | Protect / Device and Infrastructure |
| RA-1 | Partial | DI-7.1 | Protect / Device and Infrastructure |
| SI-1 | Partial | DI-7.1 | Protect / Device and Infrastructure |
| CM-2 | Partial | NE-1.1 | Protect / Network and Environment |
| CM-3 | Partial | NE-1.1 | Protect / Network and Environment |
| CM-6(1) | Partial | NE-1.1 | Protect / Network and Environment |
| CM-6 | Partial | NE-1.2 | Protect / Network and Environment |
| CM-7(1) | Partial | NE-1.3, NE-2.6 | Protect / Network and Environment |
| SC-7 | Partial | NE-1.4, NE-2.3 | Protect / Network and Environment |
| SC-7(13) | Partial | NE-1.4 | Protect / Network and Environment |
| SC-7(21) | Partial | NE-1.4 | Protect / Network and Environment |
| AC-4 | Partial | NE-1.5 | Protect / Network and Environment |
| SC-7(5) | Partial | NE-1.5 | Protect / Network and Environment |
| SC-7(4) | Partial | NE-2.1 | Protect / Network and Environment |
| CA-9 | Partial | NE-2.2 | Protect / Network and Environment |
| CM-7 | Partial | NE-2.2, NE-2.7 | Protect / Network and Environment |
| SC-7(11) | Partial | NE-2.3 | Protect / Network and Environment |
| SC-7(3) | Partial | NE-2.4 | Protect / Network and Environment |
| SC-7(8) | Partial | NE-2.4 | Protect / Network and Environment |
| SC-7(10) | Partial | NE-2.4 | Protect / Network and Environment |
| SC-5 | Partial | NE-2.5, NE-2.6 | Protect / Network and Environment |
| SC-5(1) | Partial | NE-2.5 | Protect / Network and Environment |
| SC-5(2) | Partial | NE-2.5 | Protect / Network and Environment |
| SC-5(3) | Partial | NE-2.5 | Protect / Network and Environment |
| SI-10 | Partial | NE-2.6 | Protect / Network and Environment |
| SI-10(5) | Partial | NE-2.6 | Protect / Network and Environment |
| SI-10(6) | Partial | NE-2.6 | Protect / Network and Environment |
| AC-17 | Partial | NE-2.7 | Protect / Network and Environment |
| AC-17(1) | Partial | NE-2.7 | Protect / Network and Environment |
| AC-17(2) | Partial | NE-2.7 | Protect / Network and Environment |
| AC-17(3) | Partial | NE-2.7 | Protect / Network and Environment |
| AC-17(9) | Full | NE-2.7 | Protect / Network and Environment |
| SC-7(7) | Full | NE-2.7 | Protect / Network and Environment |
| CM-7(3) | Partial | NE-2.12 | Protect / Network and Environment |
| SI-4(22) | Partial | NE-2.12 | Protect / Network and Environment |
| SI-4 | Partial | NE-3.1, NE-3.5 | Protect / Network and Environment |
| SI-4(1) | Partial | NE-3.2 | Protect / Network and Environment |
| SI-4(7) | Partial | NE-3.2 | Protect / Network and Environment |
| SC-20 | Partial | NE-3.3 | Protect / Network and Environment |
| SC-21 | Partial | NE-3.3 | Protect / Network and Environment |
| SC-22 | Partial | NE-3.3, NE-3.4 | Protect / Network and Environment |
| SC-20(2) | Partial | NE-3.4 | Protect / Network and Environment |
| SI-4(18) | Partial | NE-3.5 | Protect / Network and Environment |
| SI-8 | Partial | NE-3.6 | Protect / Network and Environment |
| SI-3 | Partial | NE-3.6 | Protect / Network and Environment |
| RA-5(4) | Full | NE-3.7 | Protect / Network and Environment |
| AU-13 | Partial | NE-3.7 | Protect / Network and Environment |
| AU-13(1) | Partial | NE-3.7 | Protect / Network and Environment |
| SA-2 | Partial | AP-1.1, AP-1.3 | Protect / Application |
| SA-3 | Partial | AP-1.1, AP-1.2 | Protect / Application |
| SA-4 | Partial | AP-1.3 | Protect / Application |
| SA-8 | Partial | AP-1.3 | Protect / Application |
| SA-17 | Partial | AP-1.3 | Protect / Application |
| SA-11(2) | Partial | AP-1.4, AP-2.20, AP-3.4 | Protect / Application |
| SA-15 | Partial | AP-1.4, AP-2.2, AP-2.19, AP-6.1 | Protect / Application |
| SA-15(2) | Partial | AP-1.4 | Protect / Application |
| SA-15(8) | Partial | AP-1.4 | Protect / Application |
| SA-11(1) | Partial | AP-2.1, AP-2.3 | Protect / Application |
| SI-16 | Partial | AP-2.2 | Protect / Application |
| SA-15(7) | Partial | AP-2.3 | Protect / Application |
| IA-5(7) | Partial | AP-2.4, AP-2.25, AP-5.8 | Protect / Application |
| RA-5 | Partial | AP-2.5, AP-2.8, AP-3.2, AP-5.12 | Protect / Application |
| SI-3 | Partial | AP-2.6 | Protect / Application |
| SI-3(10) | Partial | AP-2.6 | Protect / Application |
| SR-3 | Partial | AP-2.7, AP-2.8, AP-2.12 | Protect / Application |
| SR-4(3) | Partial | AP-2.7, AP-2.24 | Protect / Application |
| SR-5(2) | Partial | AP-2.8 | Protect / Application |
| SA-9 | Partial | AP-2.9 | Protect / Application |
| SA-9(5) | Partial | AP-2.9 | Protect / Application |
| SI-7 | Partial | AP-2.9 | Protect / Application |
| SA-11(4) | Full | AP-2.10 | Protect / Application |
| SR-4 | Partial | AP-2.11, AP-2.14, AP-2.24, AP-5.3 | Protect / Application |
| SR-4(1) | Partial | AP-2.11 | Protect / Application |
| SR-4(4) | Partial | AP-2.12 | Protect / Application |
| CM-14 | Partial | AP-2.13, AP-2.23, AP-4.2 | Protect / Application |
| SI-7(15) | Partial | AP-2.13 | Protect / Application |
| SR-4(2) | Partial | AP-2.14 | Protect / Application |
| CM-6(1) | Partial | AP-2.15, AP-2.16, AP-3.3, AP-4.4 | Protect / Application |
| CM-6 | Partial | AP-2.16, AP-3.3 | Protect / Application |
| AC-4 | Partial | AP-2.17 | Protect / Application |
| SC-7(5) | Partial | AP-2.17 | Protect / Application |
| CM-3(1) | Partial | AP-2.18, AP-2.19 | Protect / Application |
| CM-3(4) | Partial | AP-2.18 | Protect / Application |
| SA-10 | Partial | AP-2.23 | Protect / Application |
| IA-5(6) | Partial | AP-2.25 | Protect / Application |
| SA-3(1) | Partial | AP-2.21, AP-2.22, AP-2.25 | Protect / Application |
| CM-2(6) | Partial | AP-2.21 | Protect / Application |
| SC-39 | Partial | AP-2.21 | Protect / Application |
| AC-6 | Partial | AP-2.22 | Protect / Application |
| CM-5 | Partial | AP-2.22, AP-4.1, AP-4.6 | Protect / Application |
| CM-5(5) | Partial | AP-2.22 | Protect / Application |
| CM-5(1) | Partial | AP-4.1, AP-4.6 | Protect / Application |
| SA-3(2) | Partial | AP-3.1 | Protect / Application |
| SA-11 | Partial | AP-3.2 | Protect / Application |
| SA-11(8) | Partial | AP-3.2, AP-3.6 | Protect / Application |
| SA-11(9) | Partial | AP-3.2 | Protect / Application |
| SA-11(6) | Partial | AP-3.4, AP-5.7 | Protect / Application |
| SI-10 | Partial | AP-3.4 | Protect / Application |
| SI-10(6) | Partial | AP-3.4 | Protect / Application |
| CA-8 | Full | AP-3.5 | Protect / Application |
| CA-8(1) | Partial | AP-3.5 | Protect / Application |
| SA-11(5) | Partial | AP-3.5 | Protect / Application |
| SI-7(6) | Partial | AP-4.2 | Protect / Application |
| AC-5 | Partial | AP-4.3 | Protect / Application |
| CM-5(4) | Partial | AP-4.3 | Protect / Application |
| AU-12 | Partial | AP-4.3 | Protect / Application |
| AU-9(3) | Partial | AP-4.3 | Protect / Application |
| CM-2 | Partial | AP-4.4 | Protect / Application |
| RA-3 | Partial | AP-4.5 | Protect / Application |
| RA-7 | Partial | AP-4.5, AP-5.1 | Protect / Application |
| CP-10(4) | Partial | AP-4.6 | Protect / Application |
| CM-8 | Partial | AP-4.7 | Protect / Application |
| CM-8(1) | Partial | AP-4.7 | Protect / Application |
| CA-7(4) | Partial | AP-5.1 | Protect / Application |
| CA-5 | Partial | AP-5.2 | Protect / Application |
| CA-7(3) | Partial | AP-5.2 | Protect / Application |
| CM-2(3) | Partial | AP-5.4 | Protect / Application |
| SI-12 | Partial | AP-5.4 | Protect / Application |
| CM-8(2) | Partial | AP-5.5 | Protect / Application |
| CM-8(3) | Partial | AP-5.5 | Protect / Application |
| RA-5(6) | Full | AP-5.6 | Protect / Application |
| RA-5(10) | Full | AP-5.6 | Protect / Application |
| CA-7 | Partial | AP-5.6 | Protect / Application |
| CM-7(1) | Partial | AP-5.7 | Protect / Application |
| SI-7(17) | Partial | AP-5.9 | Protect / Application |
| RA-5(11) | Full | AP-5.10 | Protect / Application |
| CA-7(6) | Partial | AP-5.11 | Protect / Application |
| SI-2 | Partial | AP-5.12 | Protect / Application |
| SA-3 | Partial | AI-1.1 | Protect / Artificial Intelligence |
| PT-2 | Partial | AI-1.2 | Protect / Artificial Intelligence |
| PT-3 | Partial | AI-1.2 | Protect / Artificial Intelligence |
| RA-8 | Partial | AI-1.2 | Protect / Artificial Intelligence |
| SI-19 | Partial | AI-1.2, AI-2.3, AI-6.8 | Protect / Artificial Intelligence |
| SI-19(4) | Partial | AI-1.2, AI-2.3, AI-6.8 | Protect / Artificial Intelligence |
| SI-19(6) | Partial | AI-1.2 | Protect / Artificial Intelligence |
| RA-3(1) | Partial | AI-1.3 | Protect / Artificial Intelligence |
| SA-4 | Partial | AI-1.3 | Protect / Artificial Intelligence |
| SR-5(2) | Partial | AI-1.3 | Protect / Artificial Intelligence |
| SR-6 | Partial | AI-1.3, AI-2.2, AI-6.3 | Protect / Artificial Intelligence |
| SA-15 | Partial | AI-1.4, AI-1.7, AI-3.2, AI-8.8, AI-10.1 | Protect / Artificial Intelligence |
| SI-7(15) | Partial | AI-1.5, AI-3.3, AI-4.14 | Protect / Artificial Intelligence |
| SR-4 | Partial | AI-1.5, AI-4.15, AI-9.6 | Protect / Artificial Intelligence |
| SR-4(3) | Partial | AI-1.5 | Protect / Artificial Intelligence |
| RA-9 | Partial | AI-1.6, AI-7.3 | Protect / Artificial Intelligence |
| SA-15(1) | Partial | AI-1.6, AI-7.3 | Protect / Artificial Intelligence |
| SA-11(2) | Partial | AI-1.7, AI-4.11 | Protect / Artificial Intelligence |
| SA-15(2) | Partial | AI-1.7 | Protect / Artificial Intelligence |
| SI-7(1) | Partial | AI-2.1, AI-4.13, AI-5.2, AI-6.4, AI-9.3 | Protect / Artificial Intelligence |
| SI-7(5) | Partial | AI-2.1 | Protect / Artificial Intelligence |
| SI-10(5) | Partial | AI-2.1, AI-4.7, AI-5.4 | Protect / Artificial Intelligence |
| SI-10 | Partial | AI-2.2, AI-5.2, AI-6.5 | Protect / Artificial Intelligence |
| AC-3(11) | Partial | AI-2.3 | Protect / Artificial Intelligence |
| AU-10(1) | Partial | AI-2.4 | Protect / Artificial Intelligence |
| AU-10(2) | Partial | AI-2.4 | Protect / Artificial Intelligence |
| SA-3(1) | Partial | AI-3.1, AI-4.1, AI-5.3 | Protect / Artificial Intelligence |
| SC-39 | Partial | AI-3.1, AI-4.1, AI-5.3, AI-6.7 | Protect / Artificial Intelligence |
| AC-6 | Partial | AI-3.1, AI-4.2, AI-5.3 | Protect / Artificial Intelligence |
| CM-2(2) | Partial | AI-3.2, AI-4.13, AI-6.10 | Protect / Artificial Intelligence |
| CM-14 | Partial | AI-3.3, AI-4.12, AI-4.14 | Protect / Artificial Intelligence |
| AC-3 | Partial | AI-3.4, AI-6.4 | Protect / Artificial Intelligence |
| SI-4 | Partial | AI-3.4, AI-5.4, AI-6.1, AI-9.1, AI-9.2 | Protect / Artificial Intelligence |
| SC-4 | Partial | AI-4.1 | Protect / Artificial Intelligence |
| CM-5 | Partial | AI-4.2 | Protect / Artificial Intelligence |
| CM-5(5) | Partial | AI-4.2 | Protect / Artificial Intelligence |
| SC-7(5) | Partial | AI-4.3 | Protect / Artificial Intelligence |
| SC-7(10) | Partial | AI-4.3 | Protect / Artificial Intelligence |
| SA-11(1) | Partial | AI-4.4 | Protect / Artificial Intelligence |
| SA-15(7) | Partial | AI-4.4 | Protect / Artificial Intelligence |
| IA-5(7) | Partial | AI-4.5, AI-4.19, AI-6.3 | Protect / Artificial Intelligence |
| RA-5 | Partial | AI-4.6, AI-5.1 | Protect / Artificial Intelligence |
| SI-3 | Partial | AI-4.7 | Protect / Artificial Intelligence |
| CM-6(1) | Partial | AI-4.8, AI-4.18 | Protect / Artificial Intelligence |
| SA-11(8) | Partial | AI-4.9 | Protect / Artificial Intelligence |
| SA-11(6) | Partial | AI-4.10 | Protect / Artificial Intelligence |
| SA-10 | Partial | AI-4.12 | Protect / Artificial Intelligence |
| AU-9(3) | Partial | AI-4.16 | Protect / Artificial Intelligence |
| AU-12 | Partial | AI-4.16, AI-8.4 | Protect / Artificial Intelligence |
| CM-3(1) | Partial | AI-4.17 | Protect / Artificial Intelligence |
| CM-3(4) | Partial | AI-4.17 | Protect / Artificial Intelligence |
| CM-6(2) | Partial | AI-4.18, AI-9.3 | Protect / Artificial Intelligence |
| IA-5(6) | Partial | AI-4.19, AI-6.3 | Protect / Artificial Intelligence |
| SI-2(5) | Partial | AI-5.1 | Protect / Artificial Intelligence |
| SA-9 | Partial | AI-6.3 | Protect / Artificial Intelligence |
| SA-9(5) | Partial | AI-6.3 | Protect / Artificial Intelligence |
| AC-16(3) | Partial | AI-6.4 | Protect / Artificial Intelligence |
| SI-15 | Partial | AI-6.6, AI-6.7, AI-6.9 | Protect / Artificial Intelligence |
| AC-4 | Partial | AI-6.7 | Protect / Artificial Intelligence |
| AC-3(2) | Partial | AI-6.7 | Protect / Artificial Intelligence |
| SI-12(1) | Partial | AI-6.8 | Protect / Artificial Intelligence |
| CM-3 | Partial | AI-6.10 | Protect / Artificial Intelligence |
| CM-4 | Partial | AI-6.10 | Protect / Artificial Intelligence |
| SC-28(1) | Partial | AI-6.11 | Protect / Artificial Intelligence |
| CP-10(4) | Partial | AI-6.14, AI-8.6 | Protect / Artificial Intelligence |
| CP-12 | Partial | AI-6.14, AI-8.6 | Protect / Artificial Intelligence |
| SA-11 | Partial | AI-7.1, AI-7.2, AI-7.3, AI-7.4, AI-7.5 | Protect / Artificial Intelligence |
| SA-11(3) | Partial | AI-8.1 | Protect / Artificial Intelligence |
| SA-11(7) | Partial | AI-8.1 | Protect / Artificial Intelligence |
| SA-5 | Partial | AI-7.8, AI-8.2 | Protect / Artificial Intelligence |
| SA-11(5) | Partial | AI-7.7, AI-8.3 | Protect / Artificial Intelligence |
| RA-7 | Partial | AI-8.4, AI-8.5 | Protect / Artificial Intelligence |
| RA-3 | Partial | AI-8.5 | Protect / Artificial Intelligence |
| CM-8 | Partial | AI-8.7 | Protect / Artificial Intelligence |
| CM-8(1) | Partial | AI-8.7 | Protect / Artificial Intelligence |
| CA-7 | Partial | AI-9.1 | Protect / Artificial Intelligence |
| SI-4(12) | Partial | AI-9.4 | Protect / Artificial Intelligence |
| SI-4(16) | Partial | AI-9.4 | Protect / Artificial Intelligence |
| SI-6 | Partial | AI-9.5 | Protect / Artificial Intelligence |
| CM-8(3) | Partial | AI-9.6 | Protect / Artificial Intelligence |
| CM-8(2) | Partial | AI-9.7 | Protect / Artificial Intelligence |
| CM-2(3) | Partial | AI-9.7 | Protect / Artificial Intelligence |
| SI-12 | Partial | AI-9.7 | Protect / Artificial Intelligence |
| SR-12 | Partial | AI-9.8 | Protect / Artificial Intelligence |
| CM-12 | Partial | DA-1.1 | Protect / Data |
| CM-12(1) | Full | DA-1.1 | Protect / Data |
| AC-16 | Partial | DA-1.1 | Protect / Data |
| AC-16(1) | Partial | DA-1.1 | Protect / Data |
| AC-3(13) | Partial | DA-1.2 | Protect / Data |
| AC-16(7) | Partial | DA-1.2 | Protect / Data |
| AC-16(10) | Partial | DA-1.2 | Protect / Data |
| AC-24 | Partial | DA-1.2 | Protect / Data |
| AC-24(1) | Partial | DA-1.2 | Protect / Data |
| SR-4 | Partial | DA-1.3 | Protect / Data |
| SR-4(2) | Partial | DA-1.3 | Protect / Data |
| SR-4(3) | Partial | DA-1.3 | Protect / Data |
| AU-9(3) | Partial | DA-1.3 | Protect / Data |
| SI-4 | Partial | DA-1.4, DA-3.12 | Protect / Data |
| SI-4(2) | Partial | DA-1.4 | Protect / Data |
| SI-4(5) | Partial | DA-1.4 | Protect / Data |
| AC-4 | Partial | DA-1.5 | Protect / Data |
| SI-4(18) | Partial | DA-1.5 | Protect / Data |
| AC-2(12) | Partial | DA-1.5 | Protect / Data |
| AC-3(8) | Partial | DA-1.6 | Protect / Data |
| AC-3(9) | Partial | DA-1.6 | Protect / Data |
| SC-28(1) | Partial | DA-1.6, DA-2.1, DA-2.4 | Protect / Data |
| SI-19 | Partial | DA-1.7 | Protect / Data |
| SI-19(3) | Partial | DA-1.7 | Protect / Data |
| SI-19(4) | Partial | DA-1.7 | Protect / Data |
| SI-19(8) | Partial | DA-1.7 | Protect / Data |
| MP-1 | Partial | DA-1.8 | Protect / Data |
| MP-3 | Partial | DA-1.8 | Protect / Data |
| MP-2 | Partial | DA-1.8 | Protect / Data |
| MP-4 | Partial | DA-1.8 | Protect / Data |
| MP-5 | Partial | DA-1.8 | Protect / Data |
| MP-5(3) | Partial | DA-1.8 | Protect / Data |
| MP-7 | Partial | DA-1.8 | Protect / Data |
| MP-6 | Partial | DA-1.8 | Protect / Data |
| MP-6(1) | Partial | DA-1.8 | Protect / Data |
| MP-6(2) | Partial | DA-1.8 | Protect / Data |
| MP-8 | Partial | DA-1.8 | Protect / Data |
| MP-8(1) | Partial | DA-1.8 | Protect / Data |
| MP-8(2) | Partial | DA-1.8 | Protect / Data |
| MP-8(4) | Partial | DA-1.8 | Protect / Data |
| SI-12(3) | Partial | DA-1.8 | Protect / Data |
| SI-12 | Partial | DA-1.9 | Protect / Data |
| SI-12(1) | Partial | DA-1.9 | Protect / Data |
| SI-12(2) | Partial | DA-1.9 | Protect / Data |
| SC-8 | Partial | DA-2.2, DA-2.3 | Protect / Data |
| SC-8(1) | Partial | DA-2.2, DA-2.3 | Protect / Data |
| AC-17(2) | Partial | DA-2.3 | Protect / Data |
| AU-12 | Partial | DA-2.3 | Protect / Data |
| SC-28 | Partial | DA-2.4 | Protect / Data |
| SC-39(1) | Partial | DA-2.4 | Protect / Data |
| SC-12 | Partial | DA-2.5, DA-3.3, DA-3.5 | Protect / Data |
| SC-13 | Full | DA-3.1 | Protect / Data |
| SC-28(3) | Full | DA-3.4 | Protect / Data |
| SC-12(2) | Partial | DA-3.4 | Protect / Data |
| SC-12(3) | Partial | DA-3.4 | Protect / Data |
| SC-12(6) | Partial | DA-3.4 | Protect / Data |
| IA-7 | Partial | DA-3.4 | Protect / Data |
| SC-12(1) | Full | DA-3.5 | Protect / Data |
| AC-5 | Partial | DA-3.6 | Protect / Data |
| AC-6(9) | Partial | DA-3.6 | Protect / Data |
| SC-17 | Partial | DA-3.7, DA-3.9 | Protect / Data |
| AC-6(1) | Partial | DA-3.10 | Protect / Data |
| SC-7(21) | Partial | DA-3.11 | Protect / Data |
| SC-1 | Partial | DA-3.13 | Protect / Data |
| SI-4 | Partial | DE-1.1 | Operate / Detection |
| SI-4(2) | Partial | DE-1.1 | Operate / Detection |
| CA-8(2) | Full | DE-1.2 | Operate / Detection |
| SI-4(16) | Partial | DE-1.3 | Operate / Detection |
| SI-4(24) | Partial | DE-1.3 | Operate / Detection |
| SI-5 | Partial | DE-1.3 | Operate / Detection |
| RA-10 | Partial | DE-1.4 | Operate / Detection |
| SC-26 | Full | DE-1.5 | Operate / Detection |
| PM-12 | Full | DE-1.6 | Operate / Detection |
| AC-2(12) | Partial | DE-1.6 | Operate / Detection |
| AU-2 | Partial | DE-1.8 | Operate / Detection |
| AU-2(3) | Partial | DE-1.8 | Operate / Detection |
| AU-6 | Partial | DE-1.8, DE-3.1 | Operate / Detection |
| SI-4(5) | Partial | DE-1.8 | Operate / Detection |
| AU-12 | Partial | DE-2.1, DE-2.2, DE-2.3, DE-2.4, DE-2.5, DE-2.6, DE-2.7 | Operate / Detection |
| AC-2(4) | Partial | DE-2.1 | Operate / Detection |
| AU-3 | Partial | DE-2.4 | Operate / Detection |
| AU-6(1) | Full | DE-3.1 | Operate / Detection |
| AU-6(3) | Full | DE-3.1 | Operate / Detection |
| AU-7 | Full | DE-3.1 | Operate / Detection |
| AU-7(1) | Full | DE-3.1 | Operate / Detection |
| AU-12(1) | Partial | DE-3.1, DE-3.4 | Operate / Detection |
| SI-4(12) | Partial | DE-3.1 | Operate / Detection |
| AU-4 | Full | DE-3.2 | Operate / Detection |
| AU-4(1) | Full | DE-3.2 | Operate / Detection |
| AU-11 | Full | DE-3.2 | Operate / Detection |
| AU-11(1) | Full | DE-3.2 | Operate / Detection |
| AU-5 | Full | DE-3.3 | Operate / Detection |
| AU-5(1) | Full | DE-3.3 | Operate / Detection |
| AU-9 | Partial | DE-3.3 | Operate / Detection |
| AU-9(2) | Full | DE-3.3 | Operate / Detection |
| AU-9(3) | Partial | DE-3.3 | Operate / Detection |
| AU-9(4) | Full | DE-3.3 | Operate / Detection |
| AU-8 | Full | DE-3.4 | Operate / Detection |
| SC-45 | Full | DE-3.4 | Operate / Detection |
| SC-45(1) | Full | DE-3.4 | Operate / Detection |
| SC-45(2) | Full | DE-3.4 | Operate / Detection |
| IR-1 | Partial | RS-4.1 | Operate / Response |
| IR-2 | Full | RS-1.2 | Operate / Response |
| IR-3 | Full | RS-1.3 | Operate / Response |
| IR-3(2) | Full | RS-1.3 | Operate / Response |
| IR-3(3) | Full | RS-1.3 | Operate / Response |
| IR-4 | Partial | RS-1.1, RS-2.2, RS-2.5, RS-3.2, RS-3.4, RS-3.6, RS-3.7 | Operate / Response |
| IR-4(1) | Partial | RS-3.1 | Operate / Response |
| IR-4(2) | Full | RS-3.2 | Operate / Response |
| IR-4(8) | Full | RS-1.6 | Operate / Response |
| IR-4(10) | Full | RS-1.6 | Operate / Response |
| IR-4(11) | Full | RS-1.2 | Operate / Response |
| IR-4(12) | Partial | RS-2.3 | Operate / Response |
| IR-5 | Full | RS-2.1 | Operate / Response |
| IR-5(1) | Full | RS-2.1 | Operate / Response |
| IR-6 | Partial | RS-1.5, RS-1.6 | Operate / Response |
| IR-6(1) | Full | RS-1.5 | Operate / Response |
| IR-6(3) | Full | RS-1.6 | Operate / Response |
| IR-7(2) | Full | RS-1.4 | Operate / Response |
| IR-8 | Full | RS-4.1 | Operate / Response |
| IR-9 | Full | RS-3.5 | Operate / Response |
| IR-9(3) | Full | RS-3.5 | Operate / Response |
| IR-9(4) | Partial | RS-3.5 | Operate / Response |
| AU-10 | Partial | RS-2.3 | Operate / Response |
| AU-12(3) | Full | RS-2.2 | Operate / Response |
| AC-2(3) | Partial | RS-3.2 | Operate / Response |
| AC-2(13) | Full | RS-3.2 | Operate / Response |
| IA-5 | Partial | RS-3.4 | Operate / Response |
| RA-9 | Partial | RS-2.4 | Operate / Response |
| SI-4 | Partial | RS-3.6 | Operate / Response |
| CP-1 | Partial | RC-4.1 | Operate / Recovery |
| CP-2 | Full | RC-4.1 | Operate / Recovery |
| CP-2(1) | Full | RC-4.1 | Operate / Recovery |
| CP-2(2) | Full | RC-3.4 | Operate / Recovery |
| CP-2(3) | Full | RC-3.1 | Operate / Recovery |
| CP-2(5) | Full | RC-3.5 | Operate / Recovery |
| CP-2(6) | Full | RC-4.1 | Operate / Recovery |
| CP-2(7) | Full | RC-4.1 | Operate / Recovery |
| CP-2(8) | Full | RC-4.1 | Operate / Recovery |
| CP-3 | Full | RC-3.5 | Operate / Recovery |
| CP-3(1) | Full | RC-3.5 | Operate / Recovery |
| CP-4 | Partial | RC-3.2, RC-3.3 | Operate / Recovery |
| CP-4(1) | Full | RC-3.3 | Operate / Recovery |
| CP-4(2) | Full | RC-3.3 | Operate / Recovery |
| CP-6 | Full | RC-3.4 | Operate / Recovery |
| CP-6(1) | Full | RC-3.4 | Operate / Recovery |
| CP-6(2) | Full | RC-3.4 | Operate / Recovery |
| CP-6(3) | Full | RC-3.4 | Operate / Recovery |
| CP-7 | Full | RC-3.4 | Operate / Recovery |
| CP-7(1) | Full | RC-3.4 | Operate / Recovery |
| CP-7(2) | Full | RC-3.4 | Operate / Recovery |
| CP-7(3) | Full | RC-3.4 | Operate / Recovery |
| CP-7(4) | Full | RC-3.4 | Operate / Recovery |
| CP-7(6) | Full | RC-4.1 | Operate / Recovery |
| CP-8 | Full | RC-3.4 | Operate / Recovery |
| CP-8(1) | Full | RC-3.4 | Operate / Recovery |
| CP-8(2) | Full | RC-3.4 | Operate / Recovery |
| CP-8(3) | Full | RC-3.4 | Operate / Recovery |
| CP-8(4) | Full | RC-3.4 | Operate / Recovery |
| CP-8(5) | Full | RC-3.4 | Operate / Recovery |
| CP-9 | Partial | RC-1.1, RC-1.2, RC-1.3, RC-1.5, RC-1.7, RC-2.3, RC-3.1 | Operate / Recovery |
| CP-9(1) | Full | RC-1.6 | Operate / Recovery |
| CP-9(2) | Full | RC-3.2 | Operate / Recovery |
| CP-9(3) | Full | RC-2.3 | Operate / Recovery |
| CP-9(5) | Full | RC-2.3 | Operate / Recovery |
| CP-9(6) | Full | RC-3.3 | Operate / Recovery |
| CP-9(7) | Full | RC-2.1 | Operate / Recovery |
| CP-9(8) | Full | RC-2.2 | Operate / Recovery |
| CP-10 | Full | RC-4.1 | Operate / Recovery |
| AC-6(1) | Partial | RC-2.1 | Operate / Recovery |
| CA-7 | Partial | RC-1.6 | Operate / Recovery |
| PM-1 | Partial | GV-1.1, GV-1.2, GV-2.1 | Manage / Governance |
| AC-1 | Partial | GV-1.1 | Manage / Governance |
| CM-1 | Partial | GV-1.1 | Manage / Governance |
| RA-1 | Partial | GV-1.1 | Manage / Governance |
| SI-1 | Partial | GV-1.1 | Manage / Governance |
| SC-1 | Partial | GV-1.1 | Manage / Governance |
| MP-1 | Partial | GV-1.1 | Manage / Governance |
| IR-1 | Partial | GV-1.1 | Manage / Governance |
| CP-1 | Partial | GV-1.1 | Manage / Governance |
| AT-1 | Partial | GV-1.1 | Manage / Governance |
| AU-1 | Partial | GV-1.1 | Manage / Governance |
| CA-1 | Partial | GV-1.1 | Manage / Governance |
| IA-1 | Partial | GV-1.1 | Manage / Governance |
| PL-1 | Partial | GV-1.1, GV-5.3 | Manage / Governance |
| SA-1 | Partial | GV-1.1, GV-3.2 | Manage / Governance |
| SR-1 | Partial | GV-1.1, GV-3.5 | Manage / Governance |
| PM-2 | Partial | GV-1.2, GV-1.3 | Manage / Governance |
| PM-29 | Partial | GV-1.4 | Manage / Governance |
| PM-6 | Partial | GV-1.4, GV-4.4 | Manage / Governance |
| CM-3 | Partial | GV-1.5 | Manage / Governance |
| AT-2 | Full | GV-2.3 | Manage / Governance |
| AT-2(1) | Full | GV-2.3 | Manage / Governance |
| AT-2(2) | Full | GV-2.3 | Manage / Governance |
| AT-2(3) | Full | GV-2.3 | Manage / Governance |
| AT-2(4) | Full | GV-2.3 | Manage / Governance |
| AT-3 | Full | GV-2.3 | Manage / Governance |
| AT-4 | Full | GV-2.3 | Manage / Governance |
| PL-4 | Full | GV-2.4 | Manage / Governance |
| PL-4(1) | Full | GV-2.4 | Manage / Governance |
| PM-30(1) | Partial | GV-3.1, GV-3.3 | Manage / Governance |
| SR-6 | Partial | GV-3.1 | Manage / Governance |
| CM-8 | Partial | GV-3.1, GV-4.6 | Manage / Governance |
| SA-4 | Partial | GV-3.2 | Manage / Governance |
| SA-9 | Partial | GV-3.2 | Manage / Governance |
| SR-3(3) | Full | GV-3.2 | Manage / Governance |
| SR-5 | Partial | GV-3.2 | Manage / Governance |
| SR-8 | Full | GV-3.2 | Manage / Governance |
| RA-3(1) | Partial | GV-3.3 | Manage / Governance |
| SR-3 | Partial | GV-3.3 | Manage / Governance |
| PM-30 | Partial | GV-3.5 | Manage / Governance |
| SR-2 | Full | GV-3.5 | Manage / Governance |
| SR-2(1) | Full | GV-3.5 | Manage / Governance |
| PM-5 | Partial | GV-4.1 | Manage / Governance |
| PM-11 | Partial | GV-4.1, GV-4.4 | Manage / Governance |
| RA-3 | Partial | GV-4.1, GV-4.2 | Manage / Governance |
| RA-7 | Partial | GV-4.6 | Manage / Governance |
| PL-8 | Full | GV-5.1 | Manage / Governance |
| PL-8(1) | Full | GV-5.1 | Manage / Governance |
| PM-7 | Partial | GV-5.1 | Manage / Governance |
| PL-2 | Full | GV-5.3 | Manage / Governance |
| PL-7 | Partial | GV-5.3 | Manage / Governance |
| RA-2 | Partial | GV-5.4, GV-5.5 | Manage / Governance |
| PL-10 | Partial | GV-5.5 | Manage / Governance |
| CA-3 | Full | GV-5.7 | Manage / Governance |
| CA-3(7) | Partial | GV-5.7 | Manage / Governance |
| CA-6 | Partial | GV-5.8, GV-5.11 | Manage / Governance |
| PM-10 | Partial | GV-5.8 | Manage / Governance |
| PM-9 | Partial | RK-1.1, RK-1.2 | Manage / Risk |
| PM-28 | Partial | RK-1.2 | Manage / Risk |
| RA-3 | Partial | RK-1.3, RK-1.7 | Manage / Risk |
| PM-6 | Partial | RK-1.3 | Manage / Risk |
| RA-7 | Partial | RK-1.4 | Manage / Risk |
| CA-2 | Partial | RK-1.5, RK-1.6 | Manage / Risk |
| CA-5 | Partial | RK-1.8 | Manage / Risk |
| PM-4 | Partial | RK-1.8, RK-3.1 | Manage / Risk |
| PM-16 | Partial | RK-2.1, RK-2.3 | Manage / Risk |
| RA-3(3) | Full | RK-2.2 | Manage / Risk |
| PM-15 | Partial | RK-2.2, RK-2.3 | Manage / Risk |
| PM-16(1) | Full | RK-2.3 | Manage / Risk |
| PM-11 | Partial | RK-3.2 | Manage / Risk |
| CA-7(6) | Partial | CO-1.2 | Manage / Compliance |
| SI-12 | Partial | CO-1.3 | Manage / Compliance |
| PM-6 | Partial | CO-1.3 | Manage / Compliance |
| CA-1 | Partial | CO-2.1 | Manage / Compliance |
| CA-7 | Partial | CO-2.1 | Manage / Compliance |
| CA-7(3) | Partial | CO-2.1 | Manage / Compliance |
| PM-31 | Partial | CO-2.1 | Manage / Compliance |
| CA-2 | Partial | CO-2.2, CO-2.3 | Manage / Compliance |
| CA-2(1) | Full | CO-2.2 | Manage / Compliance |
| CA-2(3) | Full | CO-2.2 | Manage / Compliance |
| CA-7(1) | Full | CO-2.2 | Manage / Compliance |
| CA-2(2) | Full | CO-2.3 | Manage / Compliance |
| CA-7(5) | Full | CO-2.3 | Manage / Compliance |
| PM-14 | Full | CO-3.1 | Manage / Compliance |
| PT-1 | Full | CO-4.1 | Manage / Compliance |
| PM-18 | Full | CO-4.1 | Manage / Compliance |
| PM-19 | Full | CO-4.1 | Manage / Compliance |
| PM-5(1) | Full | CO-4.1 | Manage / Compliance |
| AT-3(5) | Full | CO-4.1 | Manage / Compliance |
| PM-22 | Full | CO-4.1 | Manage / Compliance |
| RA-8 | Partial | CO-4.2 | Manage / Compliance |
| PT-2 | Partial | CO-4.2 | Manage / Compliance |
| PT-3 | Partial | CO-4.2 | Manage / Compliance |

---

## 8. Cross-Cutting Discipline Rollup (Automate / Visualize)

Per the Control Mapping Methodology, Automate and Visualize are tagged on individual activities rather than structured as their own pillar, so this section stays qualitative at the SADD level; the authoritative tagging happens at the activity level once the Security Implementation Plan populates full outcome/activity metadata.

**Automate:** Section 5's Identity, Device and Infrastructure, Network and Environment, Application, and Artificial Intelligence domains each include outcomes whose downstream activities (not themselves detailed in this SADD) are expected to be pipeline-integrated or tool-enforced — for example, provisioning/deprovisioning automation, CI/CD security gates, IaC scanning, and automated account lifecycle synchronization. A definitive list of `Cross-Cutting Discipline: Automate`-tagged activities is produced when the Security Implementation Plan carries this SADD's outcomes into activity-level detail.

**Visualize:** Detection's SIEM/telemetry outcomes, Identity's posture dashboards, and Compliance's continuous monitoring outcomes are the architecture's primary posture-visualization surfaces. As with Automate, the definitive activity-level rollup is a Security Implementation Plan artifact, not this SADD's.

---

## 9. Gap Register

Per the Control Mapping Methodology's Gap Identification step: a tailored control with no corresponding outcome anywhere in this design is a framework gap, resolved either by adding a new outcome or by noting the control as addressed outside this SADD's scope entirely.

| Control ID | Gap Description | Resolution | Status |
|---|---|---|---|
| PS family (Personnel Security) | No SABER outcome in this design addresses personnel security controls. | Addressed outside SABER scope — owned by the Program Security Officer (PSO) under JSIG, per the SABER's own stated boundary (`01-saber-intro.md`, Scope section). | Closed |
| PE family (Physical and Environmental Protection) | No SABER outcome in this design addresses physical/environmental controls. | Addressed outside SABER scope — owned by the PSO under JSIG. | Closed |
| `[control ID]` | `[why no outcome currently satisfies it — populate once the actual AO-tailored control list is cross-walked against Section 7]` | `[new outcome added / addressed outside SABER scope, and why]` | Open |

---

## 10. Approval and Periodic Review

**Approved By:** `[name, role, date]`

**Review Cadence:** `[fixed at approval — the cadence this document is held to going forward, revised only through the triggers below]`

**Revision Triggers:** AO retailoring of the requirement set, an overlay applied, a categorization change, or the fielded architecture diverging from what this document describes.
