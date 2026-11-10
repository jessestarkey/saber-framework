# SABER Framework — Artifact Inventory

This is a working inventory of every concrete artifact — a named plan, record, register, report, dashboard, matrix, package, log, inventory, playbook, runbook, policy, procedure, baseline, catalog, or similar tangible deliverable — that the SABER framework's twelve domain files (`framework/02-saber-identity.md` through `framework/13-saber-compliance.md`) call for an outcome or activity to create, maintain, produce, or document.

It is **not part of the rendered SABER book**: it is not listed in `_quarto.yml`'s `chapters:` since it is author-facing content that isn't meant for the PDF/DOCX output. It exists to give a PMO ISSE (or anyone scoping a Security Implementation Plan or issue-tracker backlog from the SABER) a single flat list of what actually has to get built and maintained, without reading all ~33,000 lines of domain text.

**Method:** each of the twelve domain files was read in full and every outcome/activity was checked for a named, concrete deliverable. Purely procedural or enforcement-only activities with no named artifact (e.g., "encrypt data at rest," "rate-limit login attempts") were excluded. Governing plan-type deliverables that dozens of individual outcomes deposit determinations into (the AMP, CMP, VPMP, KMP, DMP, IRP, CP, and the authorization-package chain: SADD → Security Implementation Plan → SSP → SCTM → ATO Package) are called out once in their own section below rather than repeated at every outcome that references them; each such reference is still listed under its owning domain since it names a distinct sub-determination (e.g., "Password Security Requirements, recorded in the AMP").

---

## Consolidated Document List (SCA/AO-Facing)

This is the trimmed list: **plans, policies, charters, formal reports/assessments, letters, agreements, and the inventories/registers/catalogs that stand as records of what the program actually has** — the things an SCA or AO reads as one coherent document, whether narrative or tabular. What's excluded is specifically **dashboards** (live views, not documents), **logs and per-transaction records** (event streams, not records-of-position), and **machine-generated technical artifacts** (SBOMs, signed manifests, hashes, rule sets) — genuinely operational/telemetry outputs rather than authored documentation.

**Two different rules produced this list, and they're worth telling apart:**
1. **RMF/JSIG-named artifacts stay separate no matter what.** SADD, Security Implementation Plan, SSP, SCTM, SIA Records, ATO Package, CCSD, ISAs, Security Assessment Plan, SAR, RAR, POA&M, Risk Register, PIA, and Periodic Authorization Status Report are each a specifically named artifact an assessor or AO expects to see by that name — merging any of these would break assessor expectations, not just tidy up paperwork. The pre-existing `-1`-family-paired plans (AMP, CMP, VPMP, KMP, DMP, Media Protection Policy) and the domain plans this framework added (ASP, AISP, IRP, CP, SCRM) are already doing real consolidation work and stay as-is too — as does the Privacy Program Charter and Policy, grounded in `PT-1`/`PM-18`/`PM-19`/`PM-5(1)`/`AT-3(5)`/`PM-22` (all full), the same "control literally names a plan" pattern, discovered by auditing what had been mis-bundled into the Compliance Program Plan compendium.
2. **Everything else is the SABER's own outcome-level breakdown, not an RMF naming requirement** — dozens of charters, policies, methodologies, and reports that exist as separate outcomes because that's how the framework tracks disjoint NIST control citations, not because real-world practice requires them as separate physical documents. Four of those are bundled below into **proposed compendiums** — grouped by the audience that actually reads them, not by which control they satisfy — the same way the AMP already bundles ~15 unrelated determinations into one file. These are marked *(proposed compendium)* since they're not a literal SABER-native title; the framework's own text still describes each ingredient as its own outcome, this is a document-management choice layered on top, not a framework change.

Every inventory/register/catalog is rolled up under the plan or compendium it most logically belongs with, shown as an **Includes:** line, rather than left as a separate flat entry. A few items are genuinely orphaned, with no governing plan in their domain to roll into (e.g., Detection's Honeytoken Inventory) — those keep their own line. The full, unfiltered inventory is still below for anything this rolled up or excluded.

**A few items below are per-instance, not one-time:** Model Card, AI Threat Model, Threat Model (per application/change), and the AI/ML Model Registry's own entries are produced once per model or per application/change, not once for the whole program — everything else here is a single program-level document.

### Identity (ID)
- **Account Management Plan (AMP)**
    - *Includes:* Identity Assurance Level (IAL) Determination Criteria, Status Taxonomy and Marking Convention, Re-Proofing Trigger Conditions, Tier 0/Local Administrator Credential Rotation Cadences, Entitlement Catalog, Dormant Account Inactivity Threshold and Detection Cadence, Access Review Scope and Objectives Record, Approved Authenticator Types and Permitted Use Record, Assurance-Level-to-Resource-Sensitivity Mapping, Fallback/Step-Up Authenticator Policy, Password Security Requirements, OT/Legacy Authentication Compensating Controls Document, PIV-Denied and Degraded-Connectivity Fallback Procedures, SSO Federation Plan, Default Permissions Baseline, Non-Privileged Role Catalog / GBAC Baseline, Adaptive Risk-Based Access Policy, Session Risk Scoring Inputs/Thresholds Record, Session and Token Lifetime Policy, Service Account Provisioning Process Record, Agent Identity Registration Process, Agent Session Duration and Boundary-Approach Thresholds, Client Application Certificate Trust Configuration, Developer Workflow for Secrets, Secret Rotation Cadence Record, Constrained-Device Certificate Lifecycle Record, OT Credential Rotation Schedule, Privileged Role Catalog / GBAC Baseline, Administrative Tier Model and Tier Assignments, Time-Bound Role Eligibility and Duration Policy, Maintenance Window Schedule, Window Extension and Escalation Process Document, Emergency Access Test Cadence Record, Vendor Support Access Policy, External Certificate Authority / Cross-Certification Trust List, Logon Attempt Limits and Lockout Thresholds, Device Lock Inactivity Period, Concurrent Session Limits, Two-Person Integrity Designated Actions List

### Device and Infrastructure (DI)
- **Configuration Management Plan (CMP)** *(shared with Network and Environment and Detection — see below)*
    - *Includes:* Secure-by-Default Provisioning Baseline, Provisioning Approval Workflow, Change Approval Workflow, Change Risk Assessment Criteria and Results, Emergency Change Criteria and After-Action Review Requirement, Secure Decommissioning Procedures, Orphaned Resource Findings/Disposition Record, End-of-Life/End-of-Support Refresh Justification Record, Adopted Hardening Framework and Tailoring Record, OT/ICS Vendor Hardening Guide Adoption, Compensating Control Baseline (Non-Hardenable OT/Legacy Devices), Firmware Version and Patch-Level Baseline, BYOD Posture Determination Record, Device Compliance Policy, Compliance Remediation Actions and Enforcement Thresholds, Service Restriction Policy, Service Restriction Policy Scope and Enforcement Points, Unapproved Service Severity Thresholds and Disposition Workflow, Permitted Device Classes and Exception Process, Application Allowlist and Exception Process, Host Firewall Rule Baseline, EDR Block-Mode Policy Scope and Exclusions, Automated-Response Scope and Approval Boundaries, Device Isolation Scope and Release Criteria, IT Maintenance Procedures
- **Vulnerability and Patch Management Plan (VPMP)** *(shared with Artificial Intelligence and Application — see below)*
    - *Includes:* Patch/Vulnerability Remediation SLA Policy, Risk-Based Prioritization Criteria, Patch Staged-Rollout and Rollback Plan, OT/ICS Patch Vendor-Validation and Window Coordination Record, Exception and Risk Acceptance Workflow, IAVM/Security Directive Intake and Compliance Tracking Procedure

### Network and Environment (NE)
- **Configuration Management Plan (CMP)** *(shared with Device and Infrastructure and Detection; Network and Environment has no plan of its own — its architecture, segmentation, and access-control determinations record into this one)*
    - *Includes:* Network Resource Configuration Governance Process, Firewall Ruleset and Routing Configuration Baseline, Network Device Hardening Baseline, IPv6/Dual-Stack Disposition Record, Subnet Allocation and Segmentation Plan, Communication Requirements Mapping / Approved-Flow Baseline, Zone-and-Conduit Model, NAC Device Compliance/Posture Policy, Wireless Access Policy, Hub-and-Spoke Cloud Network Topology Design, Firewall Policies and Filtering Rules, WAF Rule Set / Policy Configuration, API Protection Policy, JIT Port/Service Eligibility and Approval Criteria, Split-Tunneling Exception Safeguards Record, Unidirectional Gateway Boundary and Direction Map, Allowed Data Flow/Protocol Definition (Diode), Inspection Point Fail-Open/Fail-Closed Disposition Record, Allowed Function Code/Command Allow-List, DPI Tuning Decision Record, Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM), IDPS Alert-to-Deny Promotion Record, IDPS Signature Tuning Decision Record, DNS Resolution Architecture Design, Secure DNS Deployment Standard, Isolated-Enclave DNS Resolution Architecture, DNS Threat-Protection Exception Record, DMARC Enforcement Progression Record, Passive-Monitoring Tuning Decision and Sensitivity Record

### Application (AP)
- **Application Security Plan (ASP)**
    - *Includes:* Intake Form Required Fields, Data Sensitivity/Exposure/Regulatory Scope Questionnaire, Non-Functional Security Requirements, Threat Modeling Methodology, Secure Coding Standard, Approved Component and Paved-Road Template Catalog, License Acceptance Policy, Component Provenance Admissibility Criteria, Adversarial Code Review Process, High-Risk Change Identification Criteria, Runtime Configuration Baseline, Release Risk Scoring Model, RASP Detection and Blocking Policy, Vulnerability Disclosure Policy, Registry Retention Window and Minimum Rollback Depth
- **Threat Model** *(per application/change)*
- **Vulnerability and Patch Management Plan (VPMP)** *(shared with Device and Infrastructure and Artificial Intelligence; see above — the application dependency-patch timeframe policy records into that same plan rather than a separate AP-domain one)*
    - *Includes:* Application Dependency Patch Timeframe Policy

### Artificial Intelligence (AI)
- **AI/ML Security Plan (AISP)**
    - *Includes:* Intake Form Required Fields, AI Risk and Data Profile Questionnaire, Privacy Requirements (Data Classification/Regulatory Scope), Differential Privacy/Anonymization Requirements, Model Architecture/Vendor Selection Criteria, AI Component Vetting Criteria and Catalog, New Component Request Process, Robustness Requirements (Threat Model/Use Case Criticality), Robustness Acceptance Criteria and Testing Scope, AI-Specific Threat Taxonomy, OT-Adjacent AI Risk Assessment Gate, AI/OT Boundary Isolation Architecture, Misconfiguration Policy Baseline, Misuse/Abuse Case Scenarios, Third-Party Model API Data Governance, Risk Scoring Model, Approved Optimization Technique Catalog, Model Disposal Policy and Vendor Coordination Requirements
- **Model Card** *(per model)*
- **AI Threat Model** *(per model)*
- **Risk Acceptance and Approval Log**
- **AI/ML Model Registry / Authoritative Model Inventory** *(per model, an entry written to it — `AI-6.7.1`/`AI-6.7.2`, a certification-gate record of every fielded model version, its lineage, and its enrichment fields, distinct from the AISP's program-wide standards and from the AI/ML Governance Charter's use-case-level `AI/ML Use Case Inventory`)*
- **Vulnerability and Patch Management Plan (VPMP)** *(shared with Device and Infrastructure and Application; see above — the AI/ML dependency-patch timeframe policy records into that same plan rather than a separate AI-domain one)*
    - *Includes:* AI/ML Dependency Patch Timeframe Policy

### Data (DA)
- **Data Management Plan (DMP)**
    - *Includes:* Attribute and Policy Schema, Provenance Verification Block/Flag Decision Criteria, Anomalous Query/Access Pattern Alert Thresholds, DLP Rule Set and Exception Process, Insider Risk Behavioral Monitoring Scope, DRM Policy Classification Mapping, De-Identification Technique-to-Classification Mapping and Utility Floor, Data Retention and Disposition Schedule, Data Minimization Requirements, Classification-to-Encryption-Policy Mapping
- **Key Management Plan (KMP)**
    - *Includes:* TLS Version/Cipher Suite Enforcement Policy, Customer-Managed-Key Adoption Decision and Requirements, Approved Cryptographic Algorithm/Protocol Baseline, CNSA 2.0 Algorithm Transition Plan, Vault Service Tier Selection, Automated Key Rotation Cadences, Key Hierarchy and BYOK Path, Key Escrow and Recovery Procedures, Certificate Profiles and Issuance Policy, Certificate Revocation Procedures, Secrets Vault Access Policy, NSA-Approved Cryptography (Type 1/CSfC) Use Record
- **Media Protection Policy and Procedures**

### Detection (DE)
- **Configuration Management Plan (CMP)** *(shared with Device and Infrastructure and Network and Environment; Detection has no plan of its own — its record-retention determinations record into this one — see above)*
    - *Includes:* Tiered Storage Boundary Determination, Long-Term/Archive Retention Period Determination, Security Alert and Detection Data Retention/Archival Policy
- **Planted Token/Honeytoken Inventory** *(orphaned — no governing plan in this domain)*
- **User Activity Monitoring Policy** *(orphaned — no governing plan in this domain)*

### Response (RS)
- **Incident Response Plan (IRP)**
    - *Includes:* Incident Response Team Structure and Authorities Record, Response Capability Resourcing and Management Support Record, AI Incident Escalation Path and Model Owner Accountability Record, Business Impact Classification Scheme, Severity Scoring Model, AI Incident Type Taxonomy and Severity Mapping, Incident Response Metrics Definition Record, Regulatory/AO Incident Reporting Workflow and Timelines Document, Report Template(s), External Stakeholder and Authority Notification Procedures, Cross-Organization Correlation and Incident Information Sharing Procedure, Evidence Retention Terms and Legal-Hold Trigger Criteria, OT/Safety-Critical Asset Containment-Action Risk Classification, Human Approval Workflow Routing and Fallback Procedure, Automated Response Action Classification and Approval Workflow, Spillage Reporting and Authority Notification Procedure, Lessons Learned Review Framework, Security Contact Records, Cyber Defense Service Provider Agreement and Responsibility Division

### Recovery (RC)
- **Contingency Plan (CP)**
    - *Includes:* Contingency Roster and Contact Information, Contingency Information Sharing and Disclosure Procedures, Recovery Objectives and Restoration Priorities (RTO/RPO), Backup Coverage Baseline, Backup Policy and Retention Standard, Backup Immutability/Retention-Lock Configuration, Backup Geographic Redundancy Configuration, Recovery Testing Strategy, Manual Operational Procedures, Fallback Trigger Criteria and Activation Authority, Alternate Processing/Work Site Agreement, Alternate Telecommunications Service Agreement, No-Return-to-Primary-Site Circumstances

### Governance (GV)
- **Security Architecture and Design Document (SADD)**
- **Security Implementation Plan**
- **System Security Plan (SSP)**
- **Categorization and Control Selection Document (CCSD)**
- **System Interconnection Agreements (ISA/MOU/MOA)**
- **Authorization to Operate (ATO) Package**
    - *Includes:* Package Accuracy Attestation
- **Security Controls Traceability Matrix (SCTM)**
    - *Includes:* Provider Authorization Records and Customer Responsibility Matrices
- **Security Impact Analysis (SIA) Records**
- **Interim Authorization to Test (IATT) Decision**
- **Reciprocity and Joint Authorization Terms**
- **Periodic Authorization Status Report**
- **Governance Program Charter** *(proposed compendium)*
    - *Includes:* Security Policy Framework (+ Policy-to-Control Mapping, Policy Taxonomy and Scope/Applicability Statements, Policy Drafting/Review/Retirement Workflow), Governance Roles and Responsibilities (+ Responsibility Matrix (RACI), ISSO/ISSM Appointment Letters and Register), Governance and Steering Committee Charter, Configuration Control Board (CCB) Charter, Policy Exception Approval Workflow, Zero Trust Maturity Assessment and Roadmap, Rules of Behavior and Acceptable Use Policy
- **Supply Chain Risk Management Plan (SCRM)**
    - *Includes:* SCRM Team and Roles, Vendor Security Questionnaire/Assessment Process, Vendor Risk Tiering Criteria, Standard Security Clause Library, Supply Chain Risk Assessment Methodology, Critical Component/Vendor Dependency Mapping Methodology, Trusted Supplier and Authorized Reseller Sourcing Requirements, Counterfeit and Tamper Detection Indicator Set, Firmware Sourcing-and-Verification Requirement, Component Disposal and Sanitization Policy, Third-Party Application Registry, CUI Protection Requirements for External Systems
- **AI/ML Governance Charter** *(proposed compendium — the Posture Report becomes this same document's own periodically-refreshed closing section rather than a separate file)*
    - *Includes:* AI/ML Use Case Inventory Intake Process (+ Risk Tiering Methodology and Criteria), AI Program Architecture and Trust Zone Mapping (+ MITRE ATLAS Threat Ranking Approach), Responsible AI Policy (+ Principle-to-Control Mapping (AI)), AI/ML Governance Review Board Charter (+ OT-Adjacent AI Prohibited Use Case Policy, its standing rejection criterion), AI/ML Regulatory/Framework Requirement Mapping (narrative determination and named gaps), Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow, AI/ML Governance Posture Report (closing section, including the unified self-hosted/third-party per-model inventory)

### Risk (RK)
- **Risk Management Program Charter** *(proposed compendium — named to avoid collision with NIST's own Risk Management Framework (RMF), the process this whole SABER framework exists to feed into)*
    - *Includes:* Risk Assessment Methodology, Risk Appetite and Tolerance Statement (+ Tolerance-to-Acceptance-Authority Tier Table), Threat Intelligence Program Charter, Threat Landscape Monitoring Methodology (+ Threat Actor/Campaign Tracking Register, Threat Landscape Assessment Reports), Enterprise Remediation Ranking Model, Business Impact Analysis (BIA) Methodology and Criticality Tiering
- **Risk Register**
    - *Includes:* Emerging Technology Watch List
- **Security Assessment Plan**
- **Security Assessment Report (SAR)**
- **Risk Assessment Report (RAR)**
- **Plan of Action and Milestones (POA&M)**

### Compliance (CO)
- **Continuous Monitoring Plan (ConMon)**
- **Compliance Program Plan** *(proposed compendium)*
    - *Includes:* Regulatory/Framework Requirement Inventory (+ Requirement-to-Control Mapping and Gap Analysis Methodology, Regulatory Landscape Monitoring Process), Control Assessment Calendar Methodology and Assessor Assignment/Independence Criteria, Annual Security Review Scope and Methodology, Internal Audit Charter and Schedule Methodology, External Audit Intake and Evidence-Packaging Coordination
- **Privacy Program Charter and Policy** *(elevated from the compendium above — grounded in `PT-1`, `PM-18`, `PM-19`, `PM-5(1)`, `AT-3(5)`, `PM-22`, all full, the same "control names a plan" pattern as the CMP/IRP/CP/SCRM, not a document-management bundle)*
    - *Includes:* Privacy Roles and Responsibilities, PII Accuracy and Correction Request Handling Process, Personally Identifiable Information (PII) System/Collection Inventory
- **Privacy Impact Assessment (PIA)**

---

## Document Tree

A plain nesting of the consolidated list above, one rule only: indentation means genuine *containment* — the indented item is a section within its parent document, whether that's a native `Includes:` relationship or an ingredient folded into one of the four proposed compendiums below. Sequential or feeds-into relationships between otherwise-standalone documents (the authorization package, the risk/assessment chain) are still listed flat, not nested — see the note above the consolidated list for why.

```
Identity (ID)
└── Account Management Plan (AMP)
    ├── Identity Assurance Level (IAL) Determination Criteria
    ├── Status Taxonomy and Marking Convention
    ├── Re-Proofing Trigger Conditions
    ├── Tier 0/Local Administrator Credential Rotation Cadences
    ├── Entitlement Catalog
    ├── Dormant Account Inactivity Threshold and Detection Cadence
    ├── Access Review Scope and Objectives Record
    ├── Approved Authenticator Types and Permitted Use Record
    ├── Assurance-Level-to-Resource-Sensitivity Mapping
    ├── Fallback/Step-Up Authenticator Policy
    ├── Password Security Requirements
    ├── OT/Legacy Authentication Compensating Controls Document
    ├── PIV-Denied and Degraded-Connectivity Fallback Procedures
    ├── SSO Federation Plan
    ├── Default Permissions Baseline
    ├── Non-Privileged Role Catalog / GBAC Baseline
    ├── Adaptive Risk-Based Access Policy
    ├── Session Risk Scoring Inputs/Thresholds Record
    ├── Session and Token Lifetime Policy
    ├── Service Account Provisioning Process Record
    ├── Agent Identity Registration Process
    ├── Client Application Certificate Trust Configuration
    ├── Developer Workflow for Secrets
    ├── Secret Rotation Cadence Record
    ├── Constrained-Device Certificate Lifecycle Record
    ├── OT Credential Rotation Schedule
    ├── Privileged Role Catalog / GBAC Baseline
    ├── Administrative Tier Model and Tier Assignments
    ├── Time-Bound Role Eligibility and Duration Policy
    ├── Maintenance Window Schedule
    ├── Window Extension and Escalation Process Document
    ├── Emergency Access Test Cadence Record
    ├── Vendor Support Access Policy
    └── External Certificate Authority / Cross-Certification Trust List

Device and Infrastructure (DI)
├── Configuration Management Plan (CMP)                       [shared with Network and Environment and Detection, see below]
│   ├── Secure-by-Default Provisioning Baseline
│   ├── Provisioning Approval Workflow
│   ├── Change Approval Workflow
│   ├── Change Risk Assessment Criteria and Results
│   ├── Emergency Change Criteria and After-Action Review Requirement
│   ├── Secure Decommissioning Procedures
│   ├── Orphaned Resource Findings/Disposition Record
│   ├── End-of-Life/End-of-Support Refresh Justification Record
│   ├── Adopted Hardening Framework and Tailoring Record
│   ├── OT/ICS Vendor Hardening Guide Adoption
│   ├── Compensating Control Baseline (Non-Hardenable OT/Legacy Devices)
│   ├── Firmware Version and Patch-Level Baseline
│   ├── BYOD Posture Determination Record
│   ├── Device Compliance Policy
│   ├── Compliance Remediation Actions and Enforcement Thresholds
│   ├── Service Restriction Policy
│   ├── Service Restriction Policy Scope and Enforcement Points
│   ├── Unapproved Service Severity Thresholds and Disposition Workflow
│   ├── Permitted Device Classes and Exception Process
│   ├── Application Allowlist and Exception Process
│   ├── Host Firewall Rule Baseline
│   ├── EDR Block-Mode Policy Scope and Exclusions
│   ├── Automated-Response Scope and Approval Boundaries
│   └── Device Isolation Scope and Release Criteria
└── Vulnerability and Patch Management Plan (VPMP)             [shared with Application and Artificial Intelligence, see below]
    ├── Patch/Vulnerability Remediation SLA Policy
    ├── Risk-Based Prioritization Criteria
    ├── Patch Staged-Rollout and Rollback Plan
    ├── OT/ICS Patch Vendor-Validation and Window Coordination Record
    ├── Exception and Risk Acceptance Workflow
    └── IAVM/Security Directive Intake and Compliance Tracking Procedure

Network and Environment (NE)
├── Configuration Management Plan (CMP)                       [shared with Device and Infrastructure and Detection]
│   ├── Network Resource Configuration Governance Process
│   ├── Firewall Ruleset and Routing Configuration Baseline
│   ├── Network Device Hardening Baseline
│   ├── IPv6/Dual-Stack Disposition Record
│   ├── Subnet Allocation and Segmentation Plan
│   ├── Communication Requirements Mapping / Approved-Flow Baseline
│   ├── Zone-and-Conduit Model
│   ├── NAC Device Compliance/Posture Policy
│   ├── Wireless Access Policy
│   ├── Hub-and-Spoke Cloud Network Topology Design
│   ├── Firewall Policies and Filtering Rules
│   ├── WAF Rule Set / Policy Configuration
│   ├── API Protection Policy
│   ├── JIT Port/Service Eligibility and Approval Criteria
│   ├── Split-Tunneling Exception Safeguards Record
│   ├── Unidirectional Gateway Boundary and Direction Map
│   ├── Allowed Data Flow/Protocol Definition (Diode)
│   ├── Inspection Point Fail-Open/Fail-Closed Disposition Record
│   ├── Allowed Function Code/Command Allow-List
│   ├── DPI Tuning Decision Record
│   ├── Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM)
│   ├── IDPS Alert-to-Deny Promotion Record
│   ├── IDPS Signature Tuning Decision Record
│   ├── DNS Resolution Architecture Design
│   ├── Secure DNS Deployment Standard
│   ├── Isolated-Enclave DNS Resolution Architecture
│   ├── DNS Threat-Protection Exception Record
│   ├── DMARC Enforcement Progression Record
│   └── Passive-Monitoring Tuning Decision and Sensitivity Record

Application (AP)
├── Application Security Plan (ASP)
│   ├── Intake Form Required Fields
│   ├── Data Sensitivity/Exposure/Regulatory Scope Questionnaire
│   ├── Non-Functional Security Requirements
│   ├── Threat Modeling Methodology
│   ├── Secure Coding Standard
│   ├── Approved Component and Paved-Road Template Catalog
│   ├── License Acceptance Policy
│   ├── Component Provenance Admissibility Criteria
│   ├── Adversarial Code Review Process
│   ├── High-Risk Change Identification Criteria
│   ├── Runtime Configuration Baseline
│   ├── Release Risk Scoring Model
│   ├── RASP Detection and Blocking Policy
│   ├── Vulnerability Disclosure Policy
│   └── Registry Retention Window and Minimum Rollback Depth
├── Threat Model                                              [standalone; per application/change]
└── Vulnerability and Patch Management Plan (VPMP)             [shared with Device and Infrastructure and Artificial Intelligence, see above]
    └── Application Dependency Patch Timeframe Policy

Artificial Intelligence (AI)
├── AI/ML Security Plan (AISP)
│   ├── Intake Form Required Fields
│   ├── AI Risk and Data Profile Questionnaire
│   ├── Privacy Requirements (Data Classification/Regulatory Scope)
│   ├── Differential Privacy/Anonymization Requirements
│   ├── Model Architecture/Vendor Selection Criteria
│   ├── AI Component Vetting Criteria and Catalog
│   ├── New Component Request Process
│   ├── Robustness Requirements (Threat Model/Use Case Criticality)
│   ├── Robustness Acceptance Criteria and Testing Scope
│   ├── AI-Specific Threat Taxonomy
│   ├── OT-Adjacent AI Risk Assessment Gate
│   ├── AI/OT Boundary Isolation Architecture
│   ├── Misconfiguration Policy Baseline
│   ├── Misuse/Abuse Case Scenarios
│   ├── Third-Party Model API Data Governance
│   ├── Risk Scoring Model
│   ├── Approved Optimization Technique Catalog
│   └── Model Disposal Policy and Vendor Coordination Requirements
├── Model Card                                                [standalone; per model]
├── AI Threat Model                                           [standalone; per model]
├── Risk Acceptance and Approval Log                          [standalone]
├── AI/ML Model Registry / Authoritative Model Inventory       [standalone; per model, an entry written to it]
└── Vulnerability and Patch Management Plan (VPMP)             [shared with Device and Infrastructure and Application, see above]
    └── AI/ML Dependency Patch Timeframe Policy

Data (DA)
├── Data Management Plan (DMP)
│   ├── Attribute and Policy Schema
│   ├── Provenance Verification Block/Flag Decision Criteria
│   ├── Anomalous Query/Access Pattern Alert Thresholds
│   ├── DLP Rule Set and Exception Process
│   ├── Insider Risk Behavioral Monitoring Scope
│   ├── DRM Policy Classification Mapping
│   ├── De-Identification Technique-to-Classification Mapping and Utility Floor
│   ├── Data Retention and Disposition Schedule
│   ├── Data Minimization Requirements
│   └── Classification-to-Encryption-Policy Mapping
├── Key Management Plan (KMP)
│   ├── TLS Version/Cipher Suite Enforcement Policy
│   ├── Customer-Managed-Key Adoption Decision and Requirements
│   ├── Approved Cryptographic Algorithm/Protocol Baseline
│   ├── CNSA 2.0 Algorithm Transition Plan
│   ├── Vault Service Tier Selection
│   ├── Automated Key Rotation Cadences
│   ├── Key Hierarchy and BYOK Path
│   ├── Key Escrow and Recovery Procedures
│   ├── Certificate Profiles and Issuance Policy
│   ├── Certificate Revocation Procedures
│   └── Secrets Vault Access Policy
└── Media Protection Policy and Procedures                    [standalone]

Detection (DE)
├── Configuration Management Plan (CMP)                       [shared with Device and Infrastructure and Network and Environment]
│   ├── Tiered Storage Boundary Determination
│   ├── Long-Term/Archive Retention Period Determination
│   └── Security Alert and Detection Data Retention/Archival Policy
├── Planted Token/Honeytoken Inventory                        [orphaned — no governing plan in this domain]
└── User Activity Monitoring Policy                            [orphaned — no governing plan in this domain]

Response (RS)
└── Incident Response Plan (IRP)
    └── Security Contact Records

Recovery (RC)
└── Contingency Plan (CP)

Governance (GV)
├── Security Architecture and Design Document (SADD)          [standalone]
├── Security Implementation Plan                               [standalone]
├── System Security Plan (SSP)                                [standalone]
├── Categorization and Control Selection Document (CCSD) [standalone]
├── System Interconnection Agreements (ISA/MOU/MOA)            [standalone]
├── Authorization to Operate (ATO) Package                     [standalone]
├── Security Controls Traceability Matrix (SCTM)               [standalone]
├── Security Impact Analysis (SIA) Records                     [standalone]
├── Interim Authorization to Test (IATT) Decision               [standalone]
├── Reciprocity and Joint Authorization Terms                  [standalone]
├── Periodic Authorization Status Report                       [standalone]
├── Governance Program Charter                                 [proposed compendium]
│   ├── Security Policy Framework
│   │   ├── Policy-to-Control Mapping
│   │   └── Policy Taxonomy and Scope/Applicability Statements
│   ├── Responsibility Matrix (RACI)
│   ├── Governance and Steering Committee Charter
│   │   ├── ISSO/ISSM Appointment Letters
│   │   └── Appointment Letter Register
│   ├── Configuration Control Board (CCB) Charter
│   ├── Zero Trust Maturity Assessment
│   ├── Zero Trust Roadmap
│   └── Rules of Behavior and Acceptable Use Policy
├── Supply Chain Risk Management Plan (SCRM)
│   ├── Vendor Assessment Findings Register
│   ├── Critical Component/Vendor Dependency Map
│   ├── Supply Chain Risk Finding Register
│   ├── Firmware Provenance Record
│   └── Software/Hardware Supply Chain Risk Assessment
└── AI/ML Governance Charter                                   [proposed compendium]
    ├── Risk Tiering Methodology and Criteria (AI)
    ├── MITRE ATLAS Program-Level Threat Ranking
    ├── Responsible AI Policy
    │   └── Principle-to-Control Mapping (AI)
    ├── AI/ML Use Case Inventory
    ├── AI/ML Governance Review Board Charter
    │   └── OT-Adjacent AI Prohibited Use Case Policy   [moved in from the AISP]
    ├── Review Board Decision/Condition Tracking Record
    ├── AI/ML Regulatory/Framework Requirement Map and Gap Analysis
    │   └── Control-to-Requirement Traceability Record (AI)
    └── AI/ML Governance Posture Report                        [this compendium's own periodically-refreshed closing section]
        └── AI/ML Vendor/Model Risk Escalation and Remediation Register

Risk (RK)
├── Risk Management Program Charter                             [proposed compendium]
│   ├── Risk Assessment Methodology
│   ├── Risk Appetite and Tolerance Statement
│   │   └── Tolerance-to-Acceptance-Authority Tier Mapping
│   ├── Threat Intelligence Program Charter
│   │   └── Threat Actor/Campaign Tracking Register
│   ├── Threat Landscape Assessment Report
│   └── Business Impact Analysis (BIA)
├── Risk Register
│   └── Emerging Technology Watch List
├── Security Assessment Plan                                   [standalone]
├── Security Assessment Report (SAR)                           [standalone]
├── Risk Assessment Report (RAR)                               [standalone]
└── Plan of Action and Milestones (POA&M)                      [standalone]

Compliance (CO)
├── Continuous Monitoring Plan (ConMon)                        [standalone]
├── Compliance Program Plan                                    [proposed compendium]
│   ├── Regulatory/Framework Requirement Inventory
│   │   ├── Requirement-to-Control Mapping and Gap Analysis Methodology
│   │   └── Regulatory Landscape Monitoring Process
│   ├── Control Assessment Calendar Methodology and Assessor Assignment/Independence Criteria
│   ├── Annual Security Review Scope and Methodology
│   ├── Internal Audit Charter and Schedule Methodology
│   └── External Audit Intake and Evidence-Packaging Coordination
├── Privacy Program Charter and Policy                         [standalone — elevated from the compendium]
│   └── Personally Identifiable Information (PII) System/Collection Inventory
└── Privacy Impact Assessment (PIA)                             [standalone]
```

**Net effect of the four compendiums:** 21 separately-tracked SABER outcomes collapse into 4 physical documents. Combined with everything else that was already consolidated (AMP, CMP, ASP, AISP, DMP, KMP, SCRM, etc.), the program-facing document count drops from roughly 55-60 to about 40 — the RMF/JSIG-named artifacts hold the line at their full count; the SABER's own internal breakdown is where the reduction comes from.

---

## AMP Document Outline

A proposed table of contents for the AMP itself, now that its `Includes:` list runs to 39 items and reads as a wall of text rather than something scannable. The tree mirrors `templates/AMP-TEMPLATE.md`'s own heading hierarchy exactly — capability, then outcome, then activity, each labeled by its framework ID and titled exactly as the framework itself titles it — so the outline traces back to `framework/02-saber-identity.md` at every level without introducing a second name for the same thing anywhere in the chain.

**Two more items since this outline was first built:** a different session added `ID-3.3.8: Agentic Session Timeout and Forced Termination` to the framework, the agent-session counterpart to `ID-2.6.5`'s human/SSO session-duration policy. Its own Description didn't route into the AMP until that gap was found and fixed here, the same pattern as the earlier corrections below. A later, independent re-sweep of the whole domain found one more: `ID-1.8.3: Orphaned and Dormant Account Remediation` disables accounts against an inactivity threshold and detection cadence that nothing anywhere actually defined — the activity itself now decides both and documents them in the AMP, the same decide-on-first-use shape used to close `DA-1.7.1`'s and `AP-5.4.1`'s circular references elsewhere in the framework. This also added a fifth outcome to the AMP's Identity Platform and Management branch, `ID-1.8: Account Lifecycle and Identity Data Quality`, which the outline had missed entirely.

**Four items removed on a stricter re-application of the inclusion test:** every item above was checked against a sharper rule than "Documentation type with a citation" — does this content get *decided once and applied to future instances*, or does it *record what already happened or what currently exists*? Four items failed that test and were pulled: `ID-3.3.3: External Tool-Provider Registration and Approval` and `ID-3.3.5: Tool-Provider Catalog Drift Detection` (neither ever had an AMP citation — both were judgment-call inclusions, and both are per-server admission/baseline records, not standards); `ID-3.7.1: Default Credential Remediation` (had a citation, but it named "the remediated devices and any that cannot be changed" — a remediation-status register, so the citation itself was removed from `framework/02-saber-identity.md`); and `ID-4.6.1: Emergency Access Account Creation` (had a citation, but it named "each account's purpose, custodians... and retrieval procedure" — a per-account roster, same fix). A fifth item, `ID-4.6.5: Emergency Account Testing and Maintenance Procedures`, kept its place but had its citation narrowed: it previously routed "the test cadence and results" into the AMP, and only the cadence belongs there — the per-test results are a record, not a standard, and `framework/02-saber-identity.md` now cites only the cadence. Three more items were flagged as genuinely debatable under this same test (`ID-1.2.1`, `ID-3.4.2`, `ID-4.5.1` — each a "maintained set/schedule" whose shape is arguable either way) and were deliberately left in place pending a decision, not resolved by default.

**A privileged-user acknowledgment was considered and correctly rejected:** DoD account-management plans commonly include a signed privileged-user responsibilities agreement distinct from the general Rules of Behavior. The framework doesn't have one, but that's by design rather than an oversight — the Governance domain's Rules of Behavior and Acceptable Use Policy (`GV-2.4`) holds `PL-4` in full with no population exemption, so privileged users already acknowledge the rules along with everyone else, and that outcome's own **Declined** section explicitly considered and rejected `PS-6` (Access Agreements, the control a dedicated privileged agreement would map to), stating the PS family is the PSO's and out of the SABER's scope. Adding a new activity here would either double-claim `PL-4` or reopen `PS-6` in territory the framework deliberately excludes, so no fix was made.

**A framework gap found and fixed along the way:** `Privileged Role Catalog / GBAC Baseline` (`ID-4.1.1`/`ID-4.1.2`/`ID-4.1.3`) had been included in this outline on consolidation judgment alone — none of those three activities' own Description fields directed their output into the AMP by name. Checking for a reason turned up none, and turned up a mirror-image gap in the process: `ID-2.4.2`/`ID-2.4.3`/`ID-2.4.4` (Platform-Defined Non-Privileged Roles, Custom Non-Privileged Roles, Non-Privileged Group Access Control (GBAC) Baseline) are the near-identical non-privileged counterpart — same `Control Type: Technical`, same three-activity catalog/custom/GBAC-baseline shape — and weren't in the outline at all. `framework/02-saber-identity.md` was corrected for both sides: all six activities now carry their own "document this in the AMP" clause, so `Privileged Role Catalog / GBAC Baseline` is no longer an ungrounded inclusion and `Non-Privileged Role Catalog / GBAC Baseline` is added below on the same, now-explicit, footing.

**This outline now mirrors `templates/AMP-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting.** The 39 items above group into 12 sections by subject — "Fallback/Step-Up Authenticator Policy" sitting in the same section as "Password Security" rather than as a separate top-level entry three outcomes away from it — with 7 activities that are reference data rather than policy prose (role catalogs, trust lists, a mapping table) pulled into an appendix. Two of those seven are dual-purpose: the governing model they embed (GBAC as the authorization model, least-privilege role scoping) gets its own section (5); the enumerated role list stays in the appendix. See `templates/AMP-TEMPLATE.md` for the full reasoning; the tree below reflects it, not the outline this note originally described.

```
Account Management Plan (AMP)
├── 1. Identity Proofing and Population Management (ID-1.1.1, ID-1.1.6)
├── 2. Authentication Policy (ID-2.1.1, ID-2.1.4, ID-2.1.5, ID-2.1.6, ID-2.1.8, ID-2.2.3)
├── 3. Credential and Secret Rotation (ID-1.5.4, ID-3.6.2, ID-3.7.4, ID-3.7.5)
├── 4. Account Lifecycle (ID-1.8.3, ID-3.2.1, ID-3.3.1, ID-2.4.1)
├── 5. Role-Based Access Control (RBAC/GBAC) Model (ID-2.4.2–ID-2.4.4, ID-4.1.1–ID-4.1.3)
├── 6. Access Review (ID-1.9.1)
├── 7. Session and Risk-Based Access (ID-2.5.2, ID-2.6.1, ID-2.6.5, ID-2.6.7, ID-2.6.8, ID-3.3.8)
├── 8. SSO and Federation (ID-2.3.1)
├── 9. Developer Secrets Workflow (ID-3.6.3)
├── 10. Privileged Access Management (ID-4.2.1, ID-4.3.2, ID-4.4.4, ID-4.5.1, ID-4.5.5)
├── 11. Emergency Access (ID-4.6.5)
├── 12. Third-Party and Vendor Access (ID-4.7.1)
└── Appendix: Reference Catalogs and Configuration Data
    ├── Status Taxonomy and Marking Convention (ID-1.1.4)
    ├── Approved External Certificate Authorities (ID-1.2.1)
    ├── Assurance-Level-to-Resource-Sensitivity Mapping (ID-2.1.2)
    ├── Entitlement Catalog (ID-1.7.1)
    ├── Non-Privileged Role Catalog / GBAC Baseline (ID-2.4.2–ID-2.4.4)
    ├── Approved Client Application Certificates (ID-3.4.2)
    └── Privileged Role Catalog / GBAC Baseline (ID-4.1.1–ID-4.1.3)
```

---

## CMP Document Outline

A proposed table of contents for the CMP itself, unique among the framework's governing plans in spanning three domains rather than one. Device and Infrastructure names it directly as the consolidation point for four of its own capabilities — Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security (`DI-6.1`'s own words) — while Network and Environment has no configuration-management plan of its own and records its architecture, segmentation, and access-control determinations into this same document instead, and Detection likewise has none of its own and records three record-retention determinations here. The tree mirrors the same domain/capability/outcome/activity hierarchy `templates/AMP-TEMPLATE.md` and the AMP Document Outline above use, one level deeper here (domain, then capability, then outcome, then activity) to carry all three of CMP's contributing domains, each node labeled by its framework ID and titled exactly as the framework itself titles it.

**Note:** building this outline required rebuilding the CMP `Includes:` lines above for both domains — verified item by item against every activity in `framework/03-saber-device-and-infrastructure.md` and `framework/04-saber-network-and-environment.md` that documents its determination "in the CMP" by name. The prior version of those two lines carried several items (Device and Infrastructure's `Asset Inventory Record`, `Enrolled-Account Register`, and `Tagging Framework`; Network and Environment's `Network Topology Design`, `Communication Requirements Map / Approved-Flow Baseline`, `Security Level Target (SL-T) Assignments`, `NAC Device Compliance/Posture Policy`, and `Diode Permitted Data Flow/Protocol List`) that do not trace to any activity's own "document this in the CMP" instruction — dropped here for the same reason.

**Framework gaps found and fixed along the way:**
- `Firewall Policies and Filtering Rules` (`NE-2.4.6`), `WAF Rule Set / Policy Configuration` (`NE-2.6.2`), and `API Protection Policy` (`NE-2.6.7`) were initially dropped on the same grounds, but the asymmetry didn't hold up — `DI-5.3.3: Host Firewalls` is the same `Control Type: Technical`, same `ConMon Activity: Continuous` classification, and it *does* route its rule baseline into the CMP by name. There was no principled reason for the network-level firewall/WAF/API rule sets to be treated differently from the host-level one, so `framework/03-saber-device-and-infrastructure.md` and `framework/04-saber-network-and-environment.md`'s own text — not just this inventory — was corrected: `NE-2.4.6`, `NE-2.6.2`, and `NE-2.6.7` now each carry their own "document this in the CMP" clause, and all three are included below on that basis.
- `NAC Device Compliance/Posture Policy` (`NE-1.7.2`) had the same defect for the same reason: `DI-4.1.3: Compliance Policy Definitions` defines the near-identical thing (UEM device compliance criteria) and explicitly routes it into the CMP, while `NE-1.7.2` defined the NAC admission population's compliance criteria and didn't. Fixed in `framework/04-saber-network-and-environment.md` the same way, and included below.
- `Adopted Hardening Framework and Tailoring Record` (`DI-3.1.2: Configuration Frameworks`) was missing entirely — the activity that decides which hardening-framework baseline (CIS Benchmarks, DISA STIGs) the program adopts is the thing `NE-1.2.1`'s network hardening baseline and `DI-2.1.1`'s secure-default provisioning both cite as their own source, yet it never routed its own decision into the CMP. Fixing this added a fourth Device and Infrastructure capability to the CMP's own contributor list — Baseline Configuration Standards — so `DI-6`'s and `DI-6.1`'s own descriptive text in `framework/03-saber-device-and-infrastructure.md` were updated alongside the activity itself to keep the framework's self-description accurate, not just this inventory.
- A later, independent re-sweep of the whole domain found six more: `DI-3.5.1: OT/ICS Vendor Hardening Guide Adoption`, `DI-3.5.2: Compensating Control Baseline Definition`, and `DI-3.5.3: Firmware Version and Patch-Level Baseline Tracking` — the sibling outcome to `DI-3.1` within the same Baseline Configuration Standards capability, same Documentation control type, same "the program's authoritative baseline" shape, but none of the three routed into the CMP until now. `NE-1.1.2: Firewall Standardization and Routing Management` (the approved firewall ruleset and routing configuration baseline, sibling to already-included `NE-1.1.3`'s governance process), `NE-1.5.1: Communication Requirements Mapping` (the approved-flow baseline the allow/deny rules derive from — an entire outcome the CMP outline had missed), and `NE-2.9.3: Allowed Data Flow/Protocol Definition` (the diode's permitted-flow definition, sibling to already-included `NE-2.9.1`) had the same defect. All six fixed in their respective domain files.

- **A third contributing domain, surfaced as an outline-construction gap rather than a framework defect:** a later audit of the Consolidated Document List's standalone bullets found `Security Alert and Detection Data Retention/Archival Policy` sitting on its own line under Detection even though its source, `DE-3.2.4`, already says "document the period, its basis, and what each retained alert must carry in the CMP" in its own Description. Checking its outcome sibling activities under `DE-3.2: Log Retention Strategy` turned up two more with the identical shape: `DE-3.2.1: Tiered Storage Routing` ("document the tier boundaries and their basis in the CMP") and `DE-3.2.2: Long-Term/Archive Retention Policy Configuration` ("record each period and its basis in the CMP"). None of the three needed a source fix — like `AI-4.6.2` in the VPMP outline above, the citation was already there; it was missed because the CMP's own citation search, when it was built, covered only `framework/03-saber-device-and-infrastructure.md` and `framework/04-saber-network-and-environment.md`, not every domain file the CMP might reach into. Detection becomes the CMP's third contributing domain on this basis, added below as a new Section 13 and reflected in `templates/CMP-TEMPLATE.md`.
- **A stale duplicate, found during the same audit, not a new gap:** `Ports, Protocols, and Services Matrix (PPSM)` was carried as its own standalone entry in the Consolidated Document List's Network and Environment section even though it was already correctly captured here — `NE-2.12.2: PPS Baseline Documentation and Approval` routes its output "in the CMP" by name, and that same output is already the appendix's ninth item below, as `Approved PPS Baseline`. The standalone bullet and the appendix entry name the same artifact, not two different ones. Removed the standalone duplicate; renamed the `Includes:` line and appendix entries to `Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM)` so the PPSM's own name stays discoverable in the one place it now lives.

**This outline now mirrors `templates/CMP-TEMPLATE.md`'s thematic structure rather than the framework's own domain/capability/outcome/activity nesting.** The 57 items above group into 14 sections by subject, spanning all three contributing domains without a domain-level split — provisioning, network architecture, and detection-data retention each sit in whichever theme they actually belong to, not under a `DI-`, `NE-`, or `DE-` heading. 9 activities that are reference data rather than policy prose (rule sets, allow-lists, a subnet table, a firmware-version-per-device-model table) are pulled into an appendix. 4 activities (`NE-2.11.4`, `NE-3.2.5`, `NE-3.8.2`, and part of `NE-3.5.1`) are flagged rather than resolved — their framework text reads as a log of individual tuning events rather than a decided standard, the same shape that got four items removed from the AMP outline, but no fix has been made here yet. See `templates/CMP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Configuration Management Plan (CMP)
├── 1. Provisioning and Secure Defaults (DI-2.1.1, DI-2.1.2)
├── 2. Change Management (DI-2.2.1, DI-2.2.2, DI-2.2.5, NE-1.1.3)
├── 3. Decommissioning and End-of-Life (DI-2.3.1, DI-2.3.2, DI-2.3.3)
├── 4. Hardening Baselines and Frameworks (DI-3.1.2, DI-3.5.1, DI-3.5.2, NE-1.2.1, NE-1.2.3)
├── 5. Device Compliance (DI-4.1.1, DI-4.1.3, DI-4.1.5)
├── 6. Service Restriction and Least Functionality (DI-4.2.1, DI-4.2.2, DI-4.3.2)
├── 7. Endpoint Security Controls (DI-5.1.2, DI-5.1.3, DI-5.4.6, DI-5.5.2, DI-5.5.4)
├── 8. Network Architecture and Segmentation (NE-1.1.2, NE-1.6.1, NE-2.4.1, NE-2.9.1)
├── 9. Network Access Control (NE-1.7.2, NE-1.8.1)
├── 10. Boundary and API Protection (NE-2.6.7, NE-2.7.2, NE-2.7.7)
├── 11. Traffic Inspection Tuning (NE-2.11.1, NE-2.11.4*, NE-3.2.4, NE-3.2.5*, NE-3.8.2*)  [*flagged, see above]
├── 12. DNS and Email Authentication Architecture (NE-3.3.1, NE-3.3.4, NE-3.4.3, NE-3.5.1*, NE-3.6.3)  [*flagged, see above]
├── 13. Detection and Alert Data Retention (DE-3.2.1, DE-3.2.2, DE-3.2.4)
├── 14. Maintenance (DI-2.4.1)
└── Appendix: Reference Data and Configuration Baselines
    ├── Firmware Version and Patch-Level Baseline (DI-3.5.3)
    ├── Host Firewall Rule Baseline (DI-5.3.3)
    ├── Subnet Allocation and Segmentation Plan (NE-1.4.3)
    ├── Communication Requirements Mapping (NE-1.5.1)
    ├── Firewall Policies and Filtering Rules (NE-2.4.6)
    ├── WAF Rule Set / Policy Configuration (NE-2.6.2)
    ├── Allowed Data Flow/Protocol Definition (Diode) (NE-2.9.3)
    ├── Allowed Function Code/Command Allow-List (NE-2.11.2)
    └── Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM) (NE-2.12.2)
```

---

## VPMP Document Outline

A proposed table of contents for the VPMP, Device and Infrastructure's second governing plan-type deliverable (`DI-7.1`), standing alongside the CMP rather than folded into it "because the two are consumed by different readers on different cadences: the CMP is the standing configuration baseline an engineer builds and audits against, whereas the VPMP is the remediation clock an assessor and an operations team measure open findings against" (`DI-7.1`'s own words). Most of it still draws from `DI-4.8: Vulnerability and Patch Management`, but the framework's own Cross-Cutting Governing Plans table already flagged an exception, "AI/ML-specific dependency patching," and checking that exception turned up a second, real gap alongside it: neither `DI-4.8` nor anything else in the framework covered a newly-disclosed vulnerability in an already-approved, already-fielded third-party application dependency — `DI-4.8`'s own boundary text draws the line at vendor-issued updates and first-party code, leaving open-source library dependencies embedded in application code unclaimed. A new Application-domain outcome, `AP-5.12: Fielded Dependency Vulnerability Monitoring`, was added to the framework to close that gap, mirroring the shape `AI-4.6` already used for the same problem in ML training environments. The tree below keeps the same capability → outcome → activity shape the AMP and CMP outlines use, grouped by domain the same way the CMP's is, each node labeled by its framework ID and titled exactly as the framework itself titles it.

**Three different kinds of correction went into this outline, worth telling apart:**
- **A framework gap in an existing activity**, fixed at the source: `DI-7.1.1: VPMP Development and Authoring`'s own Description names "security-directive intake and compliance-tracking procedure" as one of the four things it consolidates — that's `DI-4.8.8: IAVM/Security Directive Intake and Compliance Tracking` — but `DI-4.8.8`'s own Description didn't route its output into the VPMP by name. Same pattern as the CMP gaps found earlier: the governing outcome's own text named a contributor the contributing activity didn't route to by name. Fixed in `framework/03-saber-device-and-infrastructure.md`, and `DI-4.8.8` is included below on that now-explicit basis.
- **An outline-construction gap, not a framework defect:** `AI-4.6.2` already explicitly said "document it in the VPMP" in its own Description before this outline existed — nothing in the framework needed fixing. It was missed on the first pass simply because that pass searched only `framework/03-saber-device-and-infrastructure.md`, not every domain file the VPMP might reach into. Caught and added here; no source edit was needed for this one.
- **A genuine coverage gap, closed with new framework content:** unlike the two corrections above, no existing activity anywhere already said "document this in the VPMP" for a fielded application's own open-source dependency drift — the determination didn't exist yet. `AP-5.12: Fielded Dependency Vulnerability Monitoring` (two activities: `AP-5.12.1` continuous re-scan, `AP-5.12.2` the severity-tiered patch clock) was written into `framework/05-saber-application.md` to hold it, placed under `AP-5: Operations and Continuous Monitoring` rather than `AP-2`'s build-time capability, since the concern is a fielded application's ongoing posture, not a development-time gate — the same distinction that already separates `AP-2.8` (admission-time dependency review) from this new outcome (ongoing rescan of what's already running).

**This outline now mirrors `templates/VPMP-TEMPLATE.md`'s thematic structure rather than the framework's own domain/capability/outcome/activity nesting.** The 8 items above group into 6 sections by subject, and unlike every other plan template, none of the 8 turned out to be reference data — no appendix here. The main consolidation: `DI-4.8.1`, `AP-5.12.2`, and `AI-4.6.2` are the same policy shape (a remediation timeframe set by severity) applied to three different asset classes, so they're written as one section instead of three scattered across three domain headings. See `templates/VPMP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Vulnerability and Patch Management Plan (VPMP)
├── 1. Remediation Timeframes by Asset Class (DI-4.8.1, AP-5.12.2, AI-4.6.2)
├── 2. Risk-Based Prioritization (DI-4.8.2)
├── 3. Patch Testing, Staged Rollout, and Rollback (DI-4.8.3)
├── 4. OT/ICS Vendor-Validated Remediation (DI-4.8.5)
├── 5. Exception and Risk Acceptance (DI-4.8.7)
└── 6. Security Directive Intake and Compliance Tracking (DI-4.8.8)
```

---

## ASP Document Outline

A proposed table of contents for the ASP (`AP-6.1`), the Application domain's own governing plan-type deliverable. Unlike the AMP, CMP, and VPMP, the ASP is a very recent addition to the framework and is barely referenced outside its own governing outcome: no activity anywhere in `framework/05-saber-application.md` said "document this in the ASP" before this outline's construction — the only grounding available was `AP-6.1`'s own enumeration of what it consolidates ("non-functional security requirements, threat modeling methodology, secure coding and component standards, license/provenance criteria, release risk-scoring, and runtime hardening/disclosure policy") and, from there, judgment about which other activities share that same "standard the program defines once" shape. Every one of the 15 items below has since had an explicit "document this in the ASP" clause added to its own Description in `framework/05-saber-application.md`, closing that gap the same way the AMP, CMP, and VPMP gaps were closed — the difference is that here, essentially the whole outline needed that treatment, not a handful of items within an otherwise well-cited list.

**How the 15 items were found:**
- **10 items `AP-6.1`'s own Description already names** by title: `AP-1.3.2`, `AP-1.4.1`, `AP-2.2.1`, `AP-2.2.2`, `AP-2.8.2`, `AP-2.8.3`, `AP-4.4.1`, `AP-4.5.1`, `AP-5.9.2`, `AP-5.10.1`.
- **2 items found by shape, not by citation:** `AP-2.10.1` and `AP-2.10.2` (Adversarial Code Review's process definition and high-risk-change criteria) — an outcome `AP-6.1` doesn't mention at all, but whose two Documentation-type activities are the same "methodology standard" and "objective criteria" shape as several of the 10 named items.
- **2 items recovered from activities that already contained the content, just blended with per-project execution:** `AP-1.2.1` and `AP-1.2.2` (Application Intake and Onboarding) each already specified a reusable standard — the intake form's required fields, the questionnaire's fixed content — inside an activity whose primary verb is per-project execution, the same blended shape `AP-2.8.2`'s License Acceptance Policy already has. No new framework content was needed for either; a proposal to instead invent a dedicated new activity for this was raised and correctly rejected — the content already existed, it just needed the citation.
- **1 item recovered from a genuine content gap, closed with a decide-on-first-use fix:** `AP-5.4.1` (Stale/Orphaned Image Detection and Cleanup) executed cleanup against a "retention window" and "minimum rollback depth" that `AP-5.4.2`'s compliance report also referenced, but neither activity — nor anything else in the domain — ever actually decided those parameters; a later, independent re-sweep of the whole domain caught the circularity. Fixed the same way `framework/07-saber-data.md`'s `DA-1.7.1` was: `AP-5.4.1` now decides the window and depth (the depth drawn from `AP-4.6`'s rollback recovery-path requirement) on first use for a repository with none yet on record, and documents both in the ASP.
- **The rest of the domain was checked and correctly excluded:** every remaining `Control Type: Documentation` activity across `AP-1` through `AP-5` was read and found to be a register, report, traceability mapping, or waiver-tracking record rather than a defined standard (`AP-1.1.2`/`.3`, `AP-1.2.3`, `AP-1.3.1`, `AP-2.9.1`, `AP-2.16.2`, `AP-3.3.1`, `AP-4.1.3`, `AP-4.7.2`, `AP-5.1.1`, `AP-5.2.1`, `AP-5.7.2`, among others), and `AP-3` (Testing and Continuous Delivery) contributes nothing at all. The prior version of the ASP `Includes:` line (`External Runtime Service Dependency Inventory`, `Runtime API Inventory`, `Runtime Secrets Inventory`, `Application Registration/Inventory Record`, `Architecture Risk Register`, `STIG Finding Register`) consisted entirely of exactly this kind of item — inventories and registers, not standards — and has been replaced rather than extended.

**This outline now mirrors `templates/ASP-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting.** The 15 items above group into 6 sections by subject, with 2 activities that are reference data rather than policy prose (the approved component catalog, the runtime configuration baseline) pulled into an appendix. See `templates/ASP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Application Security Plan (ASP)
├── 1. Application Intake and Onboarding (AP-1.2.1, AP-1.2.2)
├── 2. Security Requirements and Threat Modeling (AP-1.3.2, AP-1.4.1)
├── 3. Secure Coding and Dependency Standards (AP-2.2.1, AP-2.8.2, AP-2.8.3)
├── 4. Adversarial Code Review (AP-2.10.1, AP-2.10.2)
├── 5. Release Risk and Registry Hygiene (AP-4.5.1, AP-5.4.1)
├── 6. Runtime Protection and Vulnerability Disclosure (AP-5.9.2, AP-5.10.1)
└── Appendix: Reference Catalogs and Configuration Baselines
    ├── Approved Component and Paved-Road Template Catalog (AP-2.2.2)
    └── Runtime Configuration Baseline (AP-4.4.1)
```

---

## AISP Document Outline

A proposed table of contents for the AISP (`AI-10.1`), the Artificial Intelligence domain's own governing plan-type deliverable. Like the ASP, the AISP is a very recent addition to the framework and is barely referenced outside its own governing outcome — no activity anywhere in `framework/06-saber-artificial-intelligence.md` said "document this in the AISP" before this outline's construction. Every one of the 18 items below has since had an explicit "document this in the AISP" clause added to its own Description in `framework/06-saber-artificial-intelligence.md`, using the same shape-matching methodology built for the ASP.

**How the 21 items were found:**
- **9 items `AI-10.1.1`'s own Description already names**, directly or as an unambiguous pair: `AI-1.7.1` (ML-specific threat taxonomy), `AI-1.6.2` (robustness testing scope), `AI-1.4.1` and `AI-1.4.4` (approved-component criteria and its intake process), `AI-6.8.1` (approved-optimization criteria), `AI-4.11.1` (misuse/abuse scenarios), `AI-4.8.2` (training-infrastructure hardening baseline), `AI-6.5.1` (certification risk-scoring model), `AI-9.8.1` (disposal policy). An earlier pass miscounted this list at 10 by treating the disposal-policy phrase as two separate items; `AI-9.8` contributes exactly one combined activity, `AI-9.8.1`, not two.
- **4 items found by shape, not by citation:** `AI-1.3.1` (Model Architecture/Vendor Selection Criteria Definition), `AI-1.8.3` (AI/OT Boundary Isolation Architecture), `AI-8.3.1` (Third-Party Model API Data Governance), and `AI-1.8.2` (OT-Adjacent AI Risk Assessment Gate, added on the correction below) — each a "standard the program defines once" shape `AI-10.1` doesn't name, matching outcomes it also doesn't mention (`AI-1.3`, `AI-1.8`, `AI-8.3`).
- **2 items recovered from activities that already contained the content, just blended with per-instance execution:** `AI-1.1.1` and `AI-1.1.2` (AI Use Case Intake and Onboarding) — the same blended shape as the ASP's `AP-1.2.1`/`AP-1.2.2`, each already specifying a reusable standard (the intake form's required fields, the questionnaire's fixed content) inside an activity whose primary verb is per-instance execution. No new framework content was needed.
- **3 more items found by shape on a later, independent re-sweep of the whole domain:** `AI-1.2.1` (Privacy Requirement Derivation from Data Classification and Regulatory Scope) and `AI-1.2.2` (Differential Privacy/Anonymization Requirement Definition) — an entire outcome, `AI-1.2: Privacy Requirements Definition`, the first pass missed entirely — and `AI-1.6.1` (Robustness Requirement Derivation from Threat Model and Use Case Criticality), the undocumented sibling of already-included `AI-1.6.2` within the same outcome. All three are the same Documentation-type "standard the program defines once" shape as the items already found; none had a citation anywhere before this round.
- **3 items added in v1.3 with the Cyber T&E methodology:** `AI-6.5.3` (the version-over-version regression tolerance), `AI-9.9.1` (the operational re-test cadence by assurance level), and `AI-9.9.3` (the shortfall and continued-operation rules), each a program-wide rule the AISP's Section 3 now holds. The per-use-case values those rules produce live in the new AI Cyber T&E Plan and Report (`templates/AI-CYBER-TE-PLAN-AND-REPORT-TEMPLATE.md`), not in the AISP.
- **The rest of the domain was checked and correctly excluded:** every remaining `Control Type: Documentation` activity across `AI-1` through `AI-9` was read and found to be a register, report, or per-instance validation record rather than a defined standard, including `AI-3.2.2` (Reproducibility Validation) — a per-run comparison against a recorded configuration, not a reusable standard.

**A later cross-document audit, comparing the AISP against the AI/ML Governance Charter section by section, found one item misplaced and one genuine gap, both inside `AI-1.8: OT and Safety-Critical AI Governance`:**
- **`AI-1.8.1` (OT-Adjacent AI Prohibited Use Case Policy) moved out to the AI/ML Governance Charter.** Its own citation used to point here, but its content and audience are governance-shaped, not engineering-shaped: a categorical "never" boundary the AI/ML Governance Review Board enforces at intake, the same shape as a risk-appetite statement's never-carried band, not a technical standard an ML engineer implements against. Re-cited at the source and moved into the Charter's Review Board section as a standing rejection criterion; see the AI/ML Governance Charter outline below.
- **`AI-1.8.2` (OT-Adjacent AI Risk Assessment Gate) added, closing a real citation gap.** It sat undocumented between its two siblings, `AI-1.8.1` and `AI-1.8.3`, neither of which needed it to be assessor-legible on its own — but the gate's own content (a mandatory composed risk assessment before any OT-adjacent AI deploys, its cadence, its escalation path) is exactly the same decide-once shape as its siblings. Given its own citation and folded into Section 5 alongside `AI-1.8.3`.

Net effect: the item count stays at 18 (one out, one in), but Section 5 is renamed from "OT and Safety-Critical AI Governance" to "OT and Safety-Critical AI Risk Assessment and Architecture" — the word "Governance" no longer fits once the governance-shaped content has moved out.

**This outline now mirrors `templates/AISP-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting.** The 21 items above group into 8 sections by subject, with 1 activity — the approved optimization technique catalog — pulled into an appendix as reference data rather than policy prose. See `templates/AISP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
AI/ML Security Plan (AISP)
├── 1. Use Case Intake and Privacy Requirements (AI-1.1.1, AI-1.1.2, AI-1.2.1, AI-1.2.2)
├── 2. Model Selection, Component Vetting, and Third-Party API Governance (AI-1.3.1, AI-1.4.1, AI-1.4.4, AI-8.3.1)
├── 3. Robustness Requirements and Cyber T&E Methodology (AI-1.6.1, AI-1.6.2, AI-6.5.3, AI-9.9.1, AI-9.9.3)
├── 4. AI Threat Modeling and Abuse Scenarios (AI-1.7.1, AI-4.11.1)
├── 5. OT and Safety-Critical AI Risk Assessment and Architecture (AI-1.8.2, AI-1.8.3)
├── 6. Training Infrastructure Configuration (AI-4.8.2)
├── 7. Deployment Risk and Optimization Governance (AI-6.5.1)
├── 8. Model Disposal (AI-9.8.1)
└── Appendix: Reference Catalogs
    └── Approved Optimization Technique Catalog (AI-6.8.1)
```

---

## DMP Document Outline

A proposed table of contents for the DMP (`DA-1.9`), the Data domain's governing plan-type deliverable, covering the classification, provenance, detection, loss-prevention, and rights-management determinations `DA-1.9`'s own Description names by name — plus one crossing over from the sibling Data Encryption capability that its Description doesn't. The tree below keeps the same capability → outcome → activity shape the AMP, CMP, and VPMP outlines use.

**Three different kinds of correction went into this outline, worth telling apart:**
- **A framework gap in an existing activity, fixed at the source:** `DA-1.9`'s own Description credits `DA-1.7.1: De-Identification Technique Application for Release Datasets` with producing "the release technique and parameter decisions," but `DA-1.7.1`'s own Description only said it *applies* "the technique and parameters the DMP assigns" — a circular reference, since nothing else in the framework ever decided that mapping. Fixed in `framework/07-saber-data.md`: `DA-1.7.1` now decides the technique-to-classification mapping and utility floor the first time a classification is encountered, and applies it thereafter.
- **An outline-construction gap, not a framework defect:** `DA-2.1.1: Classification-Label-to-Encryption-Policy Mapping` already said "record the resulting mapping in the DMP" in its own Description before this outline existed, but `DA-1.9`'s own consolidating Description never names it as a contributor — it only enumerates `DA-1`'s own outcomes. Found by the exhaustive `DMP` substring search this outline's construction ran across the whole domain file rather than by `DA-1.9`'s own text; no source edit was needed for the citation itself.
- **Two items authored directly within the plan's own outcome, not contributed from elsewhere:** `DA-1.9.2: Data Retention and Disposition Schedule Definition` and `DA-1.9.3: Data Minimization Requirement Definition` are `DA-1.9`'s own child activities — the retention/disposition and minimization determinations are decided here, not consolidated in from a separate capability.

A note on citation granularity, same as the CMP's: most items cite the DMP in their own Description, but `DA-1.3.3: Provenance Verification at Consumption/Use Points` and `DA-1.5.2: Insider Risk Behavioral Analytics` only carry the citation in Supplemental Guidance.

**This outline now mirrors `templates/DMP-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting.** The 10 items above group into 5 sections by subject, with 1 activity — the DLP rule set — pulled into an appendix as reference data a DLP platform consults rather than policy prose. See `templates/DMP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Data Management Plan (DMP)
├── 1. Data Classification and Access Attributes (DA-1.2.1)
├── 2. Provenance and Anomaly Detection (DA-1.3.3, DA-1.4.2)
├── 3. Insider Risk Monitoring (DA-1.5.2)
├── 4. Rights Management and Release Review (DA-1.6.1, DA-1.7.1)
├── 5. Retention, Minimization, and Encryption Requirements (DA-1.9.2, DA-1.9.3, DA-2.1.1)
└── Appendix: Reference Data
    └── DLP Rule Set (DA-1.5.1)
```

---

## KMP Document Outline

A proposed table of contents for the KMP (`DA-3.13`), the Data domain's second governing plan-type deliverable, standing alongside the DMP rather than folded into it — the DMP governs the data itself while the KMP governs the cryptographic machinery (algorithms, keys, certificates, vaults) that protects it, and the domain's own capability intro draws that line explicitly ("Where the sibling Data Encryption capability decides what must be encrypted and who must hold the key, this capability supplies the machinery those answers depend on"). `DA-3.13.1`'s own Supplemental Guidance names four contributors explicitly and adds "among others" — an acknowledged incomplete list — so this outline's construction ran the same exhaustive `KMP` substring search across the whole domain file that the DMP outline's did.

**Two different kinds of correction went into this outline, worth telling apart:**
- **Framework gaps in existing activities, fixed at the source:** `DA-3.13`'s own Description claims the KMP consolidates "certificate and revocation policy" and "vault tier and access arrangements," but four activities that plainly produce exactly that content carried no "document this in the KMP" instruction anywhere in their text: `DA-3.5.2: Key Hierarchy and BYOK` (the "key ownership and hierarchy decisions" `DA-3.13` names), `DA-3.7.1: Certificate Management Infrastructure` (certificate profiles/issuance policy), `DA-3.9.3: Revocation Procedures`, and `DA-3.10.1: Secrets Vault Access Policy Configuration` (the "access" half of "vault tier and access arrangements," the tier half already held by `DA-3.3.2`). All four fixed in `framework/07-saber-data.md`.
- **Outline-construction gaps, not framework defects:** `DA-2.2.1: Minimum TLS Version/Cipher Suite Enforcement Policy`, `DA-2.5.1: Customer-Managed-Key Adoption Decision and Requirements Definition`, and `DA-3.2.2: CNSA 2.0 Algorithm Transition Planning` all already said "record this in the KMP" in their own Description before this outline existed — caught by the exhaustive search rather than by `DA-3.13.1`'s own "among others" list; no source edit was needed for these three.

`DA-2.5.2: Data Classification-to-Key-Ownership-Tier Mapping` was checked and correctly excluded: its own Supplemental Guidance says it is deliberately published as machine-readable data a compliance check consumes "rather than as prose in the plan alone," the same reasoning that excludes dashboards and machine-generated artifacts elsewhere in this inventory.

**This outline now mirrors `templates/KMP-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting.** The 12 items above group into 5 sections by subject. Unlike the other six plan templates, none of the 11 turned out to be reference data — every one is a genuine decision or procedure — so there's no appendix here. See `templates/KMP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Key Management Plan (KMP)
├── 1. TLS and Algorithm Baselines (DA-2.2.1, DA-3.1.2, DA-3.2.2)
├── 2. Key Ownership and Vault Infrastructure (DA-2.5.1, DA-3.1.4, DA-3.3.2)
├── 3. Key Lifecycle Management (DA-3.5.1, DA-3.5.2, DA-3.5.4)
├── 4. Certificate Management (DA-3.7.1, DA-3.9.3)
└── 5. Secrets Vault Access (DA-3.10.1)
```

---

## IRP Document Outline

A proposed table of contents for the IRP (`RS-4.1`), the Response domain's governing plan-type deliverable and one of only three plan-type documents in the framework grounded in a control whose own subject is a named plan (`IR-8`, full) rather than the generic `-1`-family policy-and-procedures pairing the AMP, KMP, DMP, VPMP, ASP, and AISP each operationalize a slice of — the CMP (`CM-9`) and CP (`CP-2`) are the other two. This outline's construction ran an exhaustive `IRP`/"in the IRP" substring search across the whole of `framework/09-saber-response.md`, plus a targeted sweep of `framework/08-saber-detection.md` on the reasoning that Detection has no governing plan of its own and several of its outcomes hand confirmed findings to the Response domain "under the IRP" without necessarily contributing content back into it — worth checking explicitly rather than assuming the domain boundary and the plan boundary line up.

**Three different kinds of correction went into this outline, worth telling apart:**
- **Framework gaps in existing activities, fixed at the source:** `RS-2.3.4: Compliance and Legal Requirements` determines the evidence retention period and legal-hold triggers that `RS-4.1`'s own Description credits the plan with consolidating ("evidence and retention terms"), but carried no "document this in the IRP" instruction anywhere in its text before this outline's construction found the gap. Fixed in `framework/09-saber-response.md`.
- **A real content gap, closed by writing new framework content:** `IR-8a` requires the plan to state the resources and management support needed to maintain and mature the incident response capability, and no activity anywhere in the Response domain covered it — not a citation omission but an absent determination, the same class of gap `AP-5.12` closed for the VPMP. A new activity, `RS-1.2.4: Response Capability Resourcing and Management Support`, was written as a sibling to `RS-1.2.1`–`RS-1.2.3` under the outcome that already owns team structure and authorities, and `RS-4.1`'s own NIST Control Mapping — which previously overclaimed that resourcing was among the IR-8a elements "drawn from determinations the domain's other capabilities reached" without naming an actual source — was corrected to cite it.
- **Outline-construction gaps, not framework defects:** `RS-1.2.1`, `RS-1.2.3`, `RS-1.6.1`, `RS-1.6.2`, `RS-1.6.4`, `RS-2.4.1`, `RS-2.5.1`, `RS-2.5.2`, `RS-2.5.4`, `RS-3.1.3`, `RS-3.3.1`, `RS-3.3.2`, `RS-3.5.4`, `RS-3.7.1`, and Detection's `DE-1.7.3` all now carry (or, for the six fixed earlier in this same pass — `RS-1.2.3`, `RS-2.5.2`, `RS-3.1.3`, `RS-3.7.1`, `RS-2.5.4`, `DE-1.7.3` — now carry after being fixed) an explicit "document/record this in the IRP" instruction; `RS-1.2.1`, `RS-1.6.1`, `RS-1.6.2`, `RS-1.6.4`, `RS-2.4.1`, `RS-2.5.1`, `RS-3.3.1`, and `RS-3.3.2` already said so before this outline existed.

`RS-1.2.2: Develop Team Training` was checked and correctly excluded: `RS-1.2`'s own outcome Description is explicit that "the structure and its authorities are recorded in the IRP; what this outcome owns is making the determination and building the training on top of it" — the training curriculum itself is a program artifact, not IRP content. `RS-3.7.2: Improvement Implementation Tracking` was likewise checked and excluded on the decide-once-vs-record test: it is the tracking log the lessons-learned *framework* (`RS-3.7.1`, included) is applied through, a record of instances rather than a procedure a plan states once.

**This outline mirrors `templates/IRP-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting**, the same choice made for the other seven plan templates. The 18 items above group into **7 thematic sections**, plus an appendix naming the three platform- and asset-specific runbooks the IRP's own Description identifies as the artifacts its platform-independent policy layer sits above rather than restates — reference documents the plan points to rather than content it states itself. See `templates/IRP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Incident Response Plan (IRP)
├── 1. Team Structure, Authorities, and Resourcing (RS-1.2.1, RS-1.2.3, RS-1.2.4)
├── 2. Incident Classification, Severity, and Escalation Triggers (RS-2.4.1, RS-2.5.1, RS-2.5.2, DE-1.7.3)
├── 3. Reporting, Notification, and External Communications (RS-1.6.1, RS-1.6.2, RS-1.6.4)
├── 4. Evidence Handling and Legal/Compliance Requirements (RS-2.3.4)
├── 5. Containment Authorities (RS-3.1.3, RS-3.3.1, RS-3.3.2)
├── 6. Classified Data Spillage Notification (RS-3.5.4)
├── 7. Response Performance Metrics and Continuous Improvement (RS-2.5.4, RS-3.7.1)
├── 8. Cyber Defense Service Provider Coordination (RS-1.7.1)
└── Appendix: Referenced Companion Documents
    ├── Cloud Platform-Native Incident Response Runbooks (RS-1.1.1)
    ├── AI/ML Incident Runbooks (RS-1.1.3)
    └── Pre-Approved Manual Containment Runbook (RS-3.3.3)
```

---

## CP Document Outline

A proposed table of contents for the CP (`RC-4.1`), the Recovery domain's governing plan-type deliverable and the third and last plan-type document in the framework grounded in a control whose own subject is a named plan (`CP-2`, full) rather than the generic `-1`-family policy-and-procedures pairing — the CMP (`CM-9`) and the IRP (`IR-8`) are the other two. This outline's construction ran an exhaustive `CP`/"record...in the CP" substring search across the whole of `framework/10-saber-recovery.md`, checked every CP-2a sub-element (a.1 through a.6) against an actual producing activity, and swept the other domain files for an unrecognized handoff the way Detection's was found for the IRP — none turned up; the domain's existing cross-references (the Risk domain's BIA, the Response domain's asset criticality register and return-to-operations validation) were already properly declared on both sides.

**Three different kinds of correction went into this outline, worth telling apart:**
- **Outline-construction gaps, not framework defects:** `RC-2.3.1: Immutability Configuration`, `RC-2.3.2: Geographic Redundancy`, `RC-3.4.1: Alternate Processing/Work Site Designation and Agreement`, `RC-3.4.2: Alternate Telecommunications Service Agreement and Redundancy`, and `RC-3.5.1: Manual Operational Procedure Documentation` were each already named by `RC-4.1`'s own Description or NIST Control Mapping as a contributor, but carried no "record this in the CP" instruction anywhere in their own text before this outline's construction found the gap. Fixed in `framework/10-saber-recovery.md`.
- **A real content gap, closed by writing new framework content:** CP-2a.3 requires the plan to name contingency roles, responsibilities, and assigned individuals with contact information, and CP-2a.6 requires it to address the sharing of contingency information consistent with applicable laws and policies — and nothing anywhere in the Recovery domain covered either, the direct structural twin of the IR-8a resourcing gap closed for the IRP. Unlike that gap, neither element fit an existing preparation-phase outcome, so both were added as new activities directly within the Contingency Planning capability itself — `RC-4.1.4: Contingency Roster and Contact Information` and `RC-4.1.5: Contingency Information Sharing and Disclosure Procedures` — on the same "no sibling outcome was positioned to set it" reservation the domain's own text already uses for the restoration sequence and the CP-7(6) no-return-to-primary-site circumstances, both likewise decided directly within this capability rather than consolidated from elsewhere.
- **A self-consistency gap in the plan's own authoring activity:** `RC-4.1.1: CP Development and Authoring`'s own Description never enumerated the CP-7(6) "no return to primary site" circumstances even though the outcome-level `RC-4.1` Description claimed the plan consolidates them, and `RC-4.1`'s NIST Control Mapping overclaimed that its (then three) activities covered CP-2a.1 through CP-2a.6 "end to end," the same overclaim pattern found and fixed for the IRP's `RS-4.1`. `RC-4.1.1`'s Description was tightened to name the clause, and the outcome's NIST Control Mapping was corrected to attribute CP-2a.3 and CP-2a.6 to the two new activities by name instead of folding them into a blanket claim.

`RC-3.3.3: DR Exercise Findings Remediation and Plan Update` was checked and correctly excluded: it is a running, event-driven findings log with owners and due dates, a record of instances rather than a one-time decision, and its own text already routes each finding's *consequences* into the actual CP-content activities (a missed objective to `RC-3.1.2`, a site deficiency to `RC-3.4`, a broken restoration step to `RC-3.2`) rather than depositing anything in the CP itself. `RC-1.6.4: Backup/DR Posture Dashboard` and the domain's other monitoring/compliance outcomes (`RC-1.6.1`–`RC-1.6.3`, `RC-1.7.1`–`RC-1.7.2`) were checked on the same test and excluded for the same reason: live views and reconciliation activities, not decide-once content.

**This outline mirrors `templates/CP-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting**, the same choice made for the other eight plan templates. The 12 in-domain items above, plus one cross-domain item (the Risk domain's `RK-3.2.2`, which supplies the essential-functions determination the way Detection's `DE-1.7.3` supplied triage content for the IRP), group into **7 thematic sections**. Unlike the IRP, none of the 13 turned out to be reference data — every one is a genuine decision, roster, or procedure — so there's no appendix here, the same finding the KMP outline reached. See `templates/CP-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Contingency Plan (CP)
├── 1. Essential Functions, Critical Assets, and Coverage Scope (RK-3.2.2, RC-1.1.1)
├── 2. Contingency Roster and Contact Information (RC-4.1.4)
├── 3. Recovery Objectives and Restoration Priorities (RC-3.1.1, RC-4.1.1)
├── 4. Backup Policy, Retention, and Geographic Protection (RC-1.5.2, RC-2.3.1, RC-2.3.2)
├── 5. Restoration Testing and Manual/Degraded-Mode Fallback (RC-3.2.1, RC-3.5.1, RC-3.5.3)
├── 6. Alternate Site and Telecommunications Arrangements (RC-3.4.1, RC-3.4.2, RC-4.1.1)
└── 7. Coordination with Related Plans and Information Sharing (RC-4.1.1, RC-4.1.5)
```

---

## Governance Program Charter Document Outline

A proposed table of contents for the Governance Program Charter — architecturally different from the other nine outlines above, worth stating plainly before the tree: this compendium is not grounded in any single NIST control the way the AMP is in AC-1 or the IRP is in IR-8. It is marked *(proposed compendium)* in the Consolidated Document List precisely because it has no SABER-native title at all; a full-file search of `framework/11-saber-governance.md` for "Governance Program Charter" and "compendium" returns zero matches. Every ingredient below keeps its own independent NIST Control Mapping (PM-1, PM-2, PM-29, PM-6, CM-3, PL-4, or none at all for the Zero Trust and Exception Management outcomes, both explicitly left unmapped in their own source text) — grouping them into one document is a pure authoring convenience for the audience that reads governance-level policy and charter material, the same document-management choice layered on top of the framework that the AI/ML Governance Charter makes for its own audience. Because nothing in the source text anticipates this compendium, there were no "record this in the Governance Program Charter" citations to find or fix, and no outcome-level text to correct for overclaiming — the entire exercise here is scope and grouping, not framework correction.

**Two kinds of scope decision went into this outline:**
- **Two missed-contributor items were added**, each flagged because leaving them out looked like an inconsistency rather than a deliberate boundary: `GV-2.1: Policy Lifecycle Management`'s three narrative activities (drafting workflow, review cadence, retirement process) are decide-once content that governs how every policy in the framework — including this compendium's own six original ingredients — gets authored and kept current, so they join `GV-1.1`'s Security Policy Framework in Section 1. `GV-2.2.1: Exception Request and Risk-Based Approval Workflow` names the approval-tier criteria for granting a policy exception; its siblings (the register, the trend report) were already correctly treated as reference data, which made leaving the workflow itself out of the bundle look like an oversight rather than a choice, so it becomes its own Section 5.
- **One item was regrouped, not added or removed:** the inventory's Consolidated Document List nests ISSO/ISSM Appointment Letters under the Governance and Steering Committee item, but `GV-1.3`'s own Description ties the letters to conferring the roles `GV-1.2`'s responsibility matrix defines, not to committee membership. This outline and `templates/GOVERNANCE-PROGRAM-CHARTER-TEMPLATE.md` group them with Roles and Responsibilities instead; the Consolidated Document List above has been updated to match.

`GV-2.3: Security Awareness and Training Program` was checked and excluded: its narrative activities are decide-once documentation, but the population they bind is "every person with access," not governance leadership, which fails the audience test the rest of this compendium is built on. `GV-3` (SCRM), `GV-4` (AI/ML Governance, routed to its own separate proposed compendium), and `GV-5` (the RMF/JSIG-named authorization-package chain) were each checked and correctly excluded on the inventory's own stated rules.

**Six of the seven source outcomes each produce a log, register, or dashboard the charter's narrative content should point at rather than embed**, the same appendix pattern the other nine templates use: the Governance Decision/Action Item Log and Security Program Metrics/Posture Dashboard from the Steering Committee, the Board Decision and Escalation Log from the CCB, the Exception Register and Trend Report from Exception Management, and the User Acknowledgment Record from Rules of Behavior. The Appointment Letter Register is the one exception kept in the narrative body rather than the appendix — it is a state-of-position register ("who currently holds a role right now"), not an event stream, the same distinction the inventory's own Consolidated Document List draws between records and logs.

```
Governance Program Charter
├── 1. Purpose, Scope, and Policy Framework (GV-1.1.1, GV-1.1.2, GV-1.1.3, GV-2.1.1, GV-2.1.2, GV-2.1.3)
├── 2. Governance Roles, Responsibilities, and Appointments (GV-1.2.1, GV-1.2.2, GV-1.2.3, GV-1.3.1, GV-1.3.2, GV-1.3.3)
├── 3. Security Governance and Steering Committee (GV-1.4.1, GV-1.4.2)
├── 4. Configuration Control Board (GV-1.5.1, GV-1.5.2)
├── 5. Policy Exception Authority (GV-2.2.1)
├── 6. Zero Trust Maturity and Roadmap (GV-1.6.1, GV-1.6.2, GV-1.6.3)
├── 7. Rules of Behavior and Acceptable Use (GV-2.4.1, GV-2.4.3)
└── Appendix: Reference Data and Live Registers
    ├── Governance Decision/Action Item Log (GV-1.4.3)
    ├── Security Program Metrics/Posture Dashboard (GV-1.4.4)
    ├── Board Decision and Escalation Log (GV-1.5.3)
    ├── Policy Exception Register and Trend Report (GV-2.2.2, GV-2.2.3)
    └── User Acknowledgment Record (GV-2.4.2)
```

---

## SCRM Document Outline

A proposed table of contents for the SCRM (`GV-3.5`), the Governance domain's Third-Party and Supply Chain Governance capability's governing plan-type deliverable, and a fourth document in the framework grounded in a control whose own subject is a named plan (`SR-2`, full) rather than the generic `-1`-family policy-and-procedures pairing — the CMP (`CM-9`), the IRP (`IR-8`), and the CP (`CP-2`) are the other three. `SR-2` has one enhancement, `SR-2(1)` (full, the SCRM team), also claimed here.

This outline's construction found something the CP and IRP outlines did not: `GV-3.5`'s own Description claims the plan "consolidates rather than originates, each contributing outcome depositing into it from its own side," language nearly identical to `RC-4.1`'s and `RS-4.1`'s — but an exhaustive `SCRM`/"record...in the SCRM" substring search across the whole of the capability's other four outcomes (`GV-3.1`–`GV-3.4`, 14 activities) returned **zero matches** before this pass. Every single content-producing activity needed the citation added; this is the outline-construction-gap pattern applied to essentially a whole capability at once rather than to one or two activities.

**Three kinds of correction went into this outline:**
- **A capability-wide citation gap, fixed at the source:** `GV-3.1.1`, `GV-3.1.2`, `GV-3.2.1`, `GV-3.3.1`, `GV-3.3.2`, `GV-3.4.1`, `GV-3.4.2`, and `GV-3.4.4` each produce content `GV-3.5`'s own Description names by name (vendor assessment questions and tiering criteria, contract clause standards, the risk assessment method and dependency picture, sourcing/inspection/firmware verification requirements) but carried no citation back to the SCRM anywhere in their own text. All eight fixed in `framework/11-saber-governance.md`.
- **A real scope omission, closed by tightening the governing outcome's own Description:** `GV-3.5`'s Description named "sourcing, inspection, and firmware verification requirements" but never disposal, even though the capability's own opening paragraph describes `GV-3.4` as covering the component's life "from sourcing through disposal," and `GV-3.4.5: Component Disposal and Sanitization Verification` is exactly the kind of decide-once narrative policy the rest of the bundle is made of. `GV-3.5`'s Description and `GV-3.5.1`'s Description were both extended to name it, and `GV-3.4.5` itself was given the same citation fix as the eight above.
- **A genuine misattribution, corrected in the inventory rather than the source:** the per-device firmware version/source/verification-result record `GV-3.4.4` produces is written, by that activity's own Supplemental Guidance, into "the same device inventory the Device and Infrastructure domain's Secure OT/Legacy Device Baselines tracks... rather than a second inventory maintained by this capability." The prior inventory's SCRM `Includes:` line nonetheless listed "Firmware Provenance Record" as SCRM content. That line has been corrected: the SCRM narrative draws the sourcing-and-verification *requirement* `GV-3.4.4` now cites, not the per-device record, which stays attributed to Device and Infrastructure.

`GV-3.1.3: Vendor Assessment Findings Remediation Tracking` and `GV-3.3.3: Supply Chain Risk Finding Remediation Tracking` were checked and correctly excluded from the narrative body on the decide-once-vs-record test — both are continuous tracking registers with an owner/date/status shape, not one-time decisions — and pulled into the appendix as pointers instead. `GV-3.3.1`'s own completed risk-assessment report was split the same way `RC-1.5.2`'s policy tiers and the KMP's algorithm baseline were: the narrative body carries the assessment *methodology and scoring scale* `GV-3.3.1` now cites into the SCRM, while the periodic assessment report itself — already labeled "(report)" in the framework's own flat inventory — is an appendix pointer, not template content.

**A later audit, triggered by asking where third-party software and hardware inventories live at all, found a genuine content gap rather than an outline-construction one: nothing in the framework registered a self-hosted third-party or vendor-hosted application as a discrete, owned, findable entity.** The Application domain's own `Application Registration and Inventory Logging` scopes itself, by its own `Affected Components` field, to "First-Party/Custom Application Code" alone; Device and Infrastructure's `Asset Inventory and Discovery` registers the compute a COTS product runs on, not the product itself; Vendor SBOM Intake tracks a product's internal composition, not the fact that it's deployed with an owner. `CM-8`'s component-inventory obligation had no holder for this population. Closed by writing `GV-3.1.4: Third-Party Application Registration in Authoritative Inventory` as a fourth activity under `GV-3.1`, triggered by (not duplicating) the vendor assessment and tiering `GV-3.1.1`/`GV-3.1.2` already perform, linking to rather than restating the vendor risk tier, the composition record, and the contractual terms. `GV-3.1`'s own outcome-level NIST Control Mapping and Affected Components were both extended to carry the new `CM-8` (partial) slice. The AI/ML Governance Charter closed the identical gap for vendor-hosted models in the same pass — see that outline below.

**This outline mirrors `templates/SCRM-TEMPLATE.md`'s thematic structure rather than the framework's own capability → outcome → activity nesting**, the same choice made for the other nine templates. The 10 in-domain content items group into **6 thematic sections**, plus an appendix for the clause library's full text, the dependency map itself, the three registers/reports that stay outside the narrative body, and the new third-party application registry. `GV-3.5.1`'s plan-authoring/consolidation clause and marking requirement, `GV-3.5.2`'s review and distribution, and `GV-3.5.3`'s periodic revision are handled the way `RC-4.1.1`–`.3` and `RS-4.1.1`–`.3` are for the CP and IRP: referenced from Document Control, Approval, and Periodic Review and Revision rather than as numbered thematic sections, since they are the plan-production mechanism rather than content it originates — except the SCRM team itself, a genuine narrative determination `GV-3.5.1` makes, which gets its own section below. See `templates/SCRM-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Supply Chain Risk Management Plan (SCRM)
├── 1. SCRM Team and Roles (GV-3.5.1)
├── 2. Vendor Assessment and Risk Tiering (GV-3.1.1, GV-3.1.2)
├── 3. Contract Security Requirements (GV-3.2.1, GV-3.2.4)
├── 4. Supply Chain Risk Assessment and Dependency Mapping (GV-3.3.1, GV-3.3.2)
├── 5. Sourcing, Inspection, and Firmware Provenance (GV-3.4.1, GV-3.4.2, GV-3.4.4)
├── 6. Component Disposal and Sanitization (GV-3.4.5)
└── Appendix: Reference Data and Live Registers
    ├── Standard Security Clause Library, full text (GV-3.2.1)
    ├── Critical Component/Vendor Dependency Map (GV-3.3.2)
    ├── Vendor Assessment Findings Register (GV-3.1.3)
    ├── Supply Chain Risk Finding Register (GV-3.3.3)
    ├── Software/Hardware Supply Chain Risk Assessment, completed report (GV-3.3.1)
    ├── Third-Party Application Registry (GV-3.1.4)
    └── Note: the per-device Firmware Provenance Record (GV-3.4.4) is Device and Infrastructure's, not SCRM's — see the misattribution finding above
```

---

## AI/ML Governance Charter Document Outline

A proposed table of contents for the AI/ML Governance Charter — architecturally in the same category as the Governance Program Charter, not the CMP/IRP/CP/SCRM family: no outcome under `GV-4: AI/ML Governance` claims a control whose own subject is a named plan or charter document the way `GV-3.5` claims `SR-2` for the SCRM. Checked directly: `GV-4.3` (Responsible AI Policy) and `GV-4.5` (Regulatory Mapping) both carry **no NIST Control Mapping at all**, explicitly declined at length in their own source text; `GV-4.1`, `GV-4.2`, `GV-4.4`, and `GV-4.6` each carry only partial claims on controls whose subject is an inventory, an assessment, or a review process, not a plan. A full-text search of `framework/11-saber-governance.md` for "AI/ML Governance Charter" and "compendium" returns zero matches, the same result the Governance Program Charter's own outline recorded. Every ingredient below keeps its own independent citation; the compendium itself is a document-management grouping for the audience that reads AI/ML governance material, not a framework requirement.

**Three kinds of correction went into this outline:**
- **Two missed contributors, already named elsewhere in this inventory but dropped from the bundle:** `GV-4.4.1: Review Board Charter and Membership Definition` and `GV-4.2.1: AI Program Architecture and Trust Zone Mapping` were both already listed as their own distinct items in this inventory's Full Inventory GV-4 checklist, but the compendium's own `Includes:` line named neither — an inconsistency rather than a deliberate boundary, the same class of gap found for the Governance Program Charter's `GV-2.1`/`GV-2.2.1`.
- **A deeper inventory gap, not just a bundling gap:** `GV-4.6.1: Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow` was missing from this inventory's Full Inventory GV-4 checklist entirely, not merely from the compendium — the direct structural analog of the SCRM's included Vendor Risk Tiering Criteria (`GV-3.1.2`). Added to both the checklist and the compendium.
- **A misattribution, corrected in the inventory rather than the source:** `GV-4.5.2: Control-to-Requirement Traceability Maintenance`'s own Supplemental Guidance states the record it produces "lives with the program's existing traceability tooling rather than in a document maintained by this capability" — reconciled against the OSCAL/SSP authoring path and the SCTM, not a document `GV-4` itself holds. The prior inventory nonetheless listed "Control-to-Requirement Traceability Record (AI)" as embedded Charter content. Corrected to a pointer note, the same treatment the SCRM outline gave the Firmware Provenance Record.

**Four items were split between narrative methodology and a populated or completed output, the same pattern the SCRM applied to its own risk-assessment report:** `GV-4.1`'s Use Case Inventory (the intake/discovery *process* is narrative; the populated list of use cases is an appendix pointer), `GV-4.2.2`'s MITRE ATLAS ranking (the *approach* — assess against the adopted taxonomy, rank by likelihood and impact, roll per-model findings into the aggregate — is narrative; the completed periodic ranking, already labeled `(report)` in this inventory's own flat checklist, is an appendix pointer), and `GV-4.5.1`'s regulatory mapping (the determination of which frameworks bind the program and the named, owned gaps stay narrative; the granular row-level crosswalk joins the Compliance domain's own Regulatory Compliance Mapping register rather than restating it here). `GV-4.4.3: Review Board Decision Tracking and Escalation` and `GV-4.6.2: Governance-Level Risk Assessment Findings Escalation and Remediation Tracking` were checked and correctly excluded to the appendix outright on the decide-once-vs-record test — both are continuous tracking logs, the direct structural twins of the Governance Program Charter's excluded `GV-1.4.3` and the SCRM's excluded `GV-3.1.3`/`GV-3.3.3`.

`GV-4.4.4: AI/ML Governance Posture Report` was checked and confirmed correctly embedded rather than excluded: unlike `GV-1.4.4`'s dashboard (Technical, Visualize, Continuous — excluded from the Governance Program Charter), `GV-4.4.4`'s own Supplemental Guidance states explicitly that "what is delivered is a periodic reported determination rather than a queried view" and that it is "a maintained markdown record in the program's security repository rather than a live system." This inventory's prior design — the Posture Report as the Charter's own periodically-refreshed closing section rather than a separate file — is well-supported by the source text and is kept as-is.

**A later cross-document audit — comparing this Charter against the AISP section by section, on the user's own observation that the AISP is "more MLSecOps" and this Charter is "more programmatic governance" — found one activity misplaced the other direction: `AI-1.8.1: OT-Adjacent AI Prohibited Use Case Policy` moved IN from the AISP.** Its own Description used to cite the AISP, but its content and audience are governance-shaped: it defines a categorical "never" list the AI/ML Governance Review Board enforces at intake ("for governance board approval... route every use case matching the list to rejection under the AI/ML Governance Review Board's existing decision workflow") — the same shape as a risk-appetite statement's never-carried band, not a technical standard an ML engineer implements. Re-cited at the source and folded into Section 4 as a new clause, the Review Board's standing rejection criteria. This is the mirror image of the AISP's own `AI-1.8.2` fix: that activity's content (a technical risk-assessment gate) stayed in engineering ground; this one didn't. `AI-1.8.3` (the boundary isolation architecture) was checked against the same test and confirmed correctly staying in the AISP — a diagram and an ISSO/OT-security-lead sign-off is engineering work, not a governance charter narrative.

**A second finding from the same audit refined rather than reversed the Model Registry exclusion: the registry (`AI-6.7`) splits field by field rather than activity by activity, and the split runs narrower than "AI-6.7.1 stays out, AI-6.7.2 comes in."** Three fields stay purely technical no matter which activity they sit on — `AI-6.7.1`'s artifact digest, training run and dataset versions, and serving configuration — read by "the drift monitor," "the incident responder," and "the retirement decision," the operational audience the first pass correctly excluded. But `AI-6.7.1` also carries the registry identifier and the approved deployment environments, and on reflection both are identifying/governance-relevant facts, not plumbing: a per-model list with no identifier is unusable, and knowing where a model is deployed (a classified enclave, OT-adjacent, cloud) is exactly the kind of fact system-boundary review turns on. A further round found `AI-6.7.2` (Model Inventory Record Enrichment) itself was incomplete: it names owner, criticality, and classification, but never vendor, even though vendor-level vetting already exists upstream (`AI-1.4.1`/`AI-1.4.4`'s Approved AI Component Catalog) with nothing linking a registered model back to it. `AI-6.7.2`'s Description was extended with a fourth field, vendor, resolved to the Approved AI Component Catalog entry the model's architecture or checkpoint was vetted against, the same resolve-not-restate pattern its other three fields already use. `GV-4.4.4`'s own Description was extended to draw in this six-field set (identifier, vendor, environments, owner, criticality, classification) as a fifth rollup source into the Posture Report, plus a sixth, cross-referencing each model's organizational risk tier from the Charter's own `GV-4.6.1` (Section 6) rather than a new source — the same "extract, don't duplicate" mechanism `GV-4.4.4` already applies to its other four sources. The registry's three purely technical fields stay excluded throughout; an AO who needs them reads the registry directly.

**A third finding closed the mirror-image gap for models: vendor-hosted and supplier-delivered models had no registry entry at all, only a risk tier.** `AI-6.7`'s own `Affected Components` field scopes the self-hosted model registry to "Self-Hosted Model" alone; `GV-4.6.1` tiers "each AI/ML supplier and adopted model" at an organizational risk level but is `Control Type: Process`, `Periodic (Annual)` — a periodic decision, not a standing record with an identity. `GV-4.1` (Use Case Inventory) confirmed the gap from its own side: its Section 1 addendum already states plainly that "a vendor-hosted API call... is a use case with no model registry entry at all." `CM-8` had no holder for this population, the same shape as the SCRM's third-party application gap found in the same audit. Closed by writing `GV-4.6.3: Third-Party Model Registration in Authoritative Inventory` as a third activity under `GV-4.6`, triggered by (not duplicating) the tiering `GV-4.6.1` already performs, linking to rather than restating the risk tier and the data governance terms `AI-8.3.1` fixes. `GV-4.6`'s own outcome-level NIST Control Mapping was extended to carry the new `CM-8` (partial) slice. Rather than an appendix pointer, `GV-4.6.3` folds into the same Section 7 Posture Report rollup `AI-6.7` already feeds, giving the AO one unified per-model view spanning both self-hosted and vendor-hosted models rather than two separate summaries.

**This outline mirrors `templates/AI-ML-GOVERNANCE-CHARTER-TEMPLATE.md`'s thematic structure** the same way the Governance Program Charter and SCRM outlines mirror their own templates. The content groups into **7 thematic sections** — six ordinary sections plus the Posture Report as a distinct closing section — with an appendix for the two excluded registers, the two split-off outputs, and three pointer notes. Section 1 also clarifies, on the same cross-document audit, that a use case inventory entry can correspond to zero, one, or several AI/ML Model Registry entries. See `templates/AI-ML-GOVERNANCE-CHARTER-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
AI/ML Governance Charter
├── 1. AI/ML Use Case Inventory and Risk Tiering (GV-4.1.1, GV-4.1.2, GV-4.1.3)
├── 2. Program-Level AI Threat Assessment (GV-4.2.1, GV-4.2.2)
├── 3. Responsible AI Policy and Principles (GV-4.3.1, GV-4.3.2)
├── 4. AI/ML Governance Review Board (GV-4.4.1, GV-4.4.2, AI-1.8.1)
├── 5. AI/ML Regulatory and Framework Mapping (GV-4.5.1)
├── 6. AI/ML Vendor/Model Risk Tiering (GV-4.6.1)
├── 7. AI/ML Governance Posture Report — closing section (GV-4.4.4, AI-6.7.1, AI-6.7.2, GV-4.6.3)
└── Appendix: Reference Data and Live Registers
    ├── Review Board Decision/Condition Tracking Record (GV-4.4.3)
    ├── AI/ML Vendor/Model Risk Escalation and Remediation Register (GV-4.6.2)
    ├── MITRE ATLAS Program-Level Threat Ranking, completed output (GV-4.2.2)
    ├── AI/ML Use Case Inventory, populated register (GV-4.1.1, GV-4.1.3)
    ├── Note: the Control-to-Requirement Traceability Record (GV-4.5.2) lives in the program's OSCAL/SSP tooling, reconciled against the SCTM — not this capability's document
    ├── Note: GV-4.5.1's row-level crosswalk joins the Compliance domain's Regulatory Compliance Mapping register rather than a second one kept here
    └── Note: neither model registry's purely technical fields stay in this document — the self-hosted registry's digest/training-run/serving-config have no vendor-hosted equivalent; both registries' identifying and governance-facing fields (registry ID, vendor, environment/endpoint, owner, criticality, classification — AI-6.7.1/AI-6.7.2/GV-4.6.3) plus each model's risk tier (read from Section 6) are summarized together, per model, in Section 7
```

---

## Risk Management Program Charter Document Outline

A proposed table of contents for what this inventory renamed from **"Risk Management Framework"** to the **Risk Management Program Charter**, owned by the Risk (RK) domain and marked a *(proposed compendium)*. The rename came first, before any of this outline's research: "Risk Management Framework" collides directly with NIST's own well-known Risk Management Framework (RMF) — the seven-step Categorize/Select/Implement/Assess/Authorize/Monitor process this entire SABER framework exists to feed into — and a SABER-native document sharing that name would confuse the two at exactly the moment an assessor or AO needs them kept apart. "Risk Management Program Charter" follows the naming shape the Governance Program Charter and Compliance Program Plan already use.

Architecturally, this compendium sits in the same category as the Governance Program Charter and the AI/ML Governance Charter, not the CMP/IRP/CP/SCRM family: no outcome under `RK-1`, `RK-2`, or `RK-3` is itself named as a plan and claims a control whose own literal subject is that named plan, the way `GV-3.5` claims `SR-2 (full)` for the SCRM. Every control citation touching this compendium's content is marked partial and split across multiple sibling outcomes, often across domains (`PM-9` split between `RK-1.1` and `RK-1.2`; `PM-16` split between `RK-2.1` and `RK-2.3`; `PM-11` split three ways between `RK-3.2` and two AI/ML Governance outcomes; `PM-4` split between `RK-1.8` and `RK-3.1`). A full-text search of `framework/12-saber-risk.md` for "Risk Management Framework," "Risk Management Program Charter," and "compendium" returns zero matches, the same result both prior ungrounded compendiums recorded.

**The five RMF/JSIG-named artifacts this domain also owns stay separate no matter what, and none of them belongs in this compendium:** the Risk Register (`RK-1.3`), the Security Assessment Plan (`RK-1.5`), the Security Assessment Report/SAR (`RK-1.6`), the Risk Assessment Report/RAR (`RK-1.7`), and the Plan of Action and Milestones/POA&M (`RK-1.8`) are each a specifically named package artifact an assessor expects to see by that name — confirmed still correctly excluded, with no RK source text redirecting any of their content into this charter.

**Four kinds of correction went into this outline:**
- **A missed contributor, already listed elsewhere in this inventory but dropped from the bundle:** `RK-3.1.1: Enterprise Remediation Ranking Model` was already present in this inventory's own Full Inventory RK-3 checklist but never made it into the compendium's `Includes:` line. It is a decide-once narrative model definition that consumes the already-included Risk Assessment Methodology, Risk Appetite and Tolerance Definition, and BIA by name — an odd sibling to have left out. Added as its own section.
- **A discretionary candidate, considered and left out:** `RK-2.3.1: Threat Intelligence Program Charter and Source/Feed Strategy`'s sibling within Indicator Sharing and Enrichment is charter/membership-shaped in the abstract, but `RK-2.3.2`'s own text states the governing policy for the related curation and vetting work "belong[s] to the Operate pillar's Indicator of Compromise (IOC) Feed Management under the policy recorded in the CMP" — a signal the domain's own design already routes this outcome's policy content elsewhere. Left out of the bundle.
- **A mis-nesting, corrected in the inventory:** the prior `Includes:` line nested "Threat Actor/Campaign Tracking Register" under "Threat Intelligence Program Charter" (`RK-2.1`), but the register is actually `RK-2.2.1: Strategic Threat Actor/Campaign Tracking`, which belongs to the separate outcome `RK-2.2: Threat Landscape Monitoring`. Corrected, and a new section (`Threat Landscape Monitoring and Reporting`) was added to hold `RK-2.2`'s own methodology content, which the prior bundle had never named at all — only its downstream report (`RK-2.2.3`) was listed, and only as a whole outcome rather than one activity of it.
- **Four narrative-vs-reference-data splits, the same pattern used for the SCRM and the AI/ML Governance Charter:** the Tolerance-to-Acceptance-Authority ladder's *rationale* (`RK-1.2.2`) stays narrative, its tier-by-role table moves to the appendix; the Threat Landscape Monitoring's tracking *criteria* (`RK-2.2.1`) and reporting *cadence/recipients* (`RK-2.2.3`) stay narrative, the continuously-maintained register and the completed quarterly reports move to the appendix; the BIA's *methodology and tiering* (`RK-3.2.1`, `RK-3.2.3`) stays narrative, the per-process execution results (`RK-3.2.2`) point to the shared Response-domain asset register `RK-3.2.1`'s own Supplemental Guidance already names, rather than being duplicated here.

**This outline mirrors `templates/RISK-MANAGEMENT-PROGRAM-CHARTER-TEMPLATE.md`'s thematic structure**, the same choice made for the Governance Program Charter and the AI/ML Governance Charter. The content groups into **6 thematic sections** with an appendix for the tier table, the tracking register, the completed reports, and the BIA execution pointer. See `templates/RISK-MANAGEMENT-PROGRAM-CHARTER-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Risk Management Program Charter
├── 1. Risk Assessment Methodology (RK-1.1.1, RK-1.1.2, RK-1.1.3)
├── 2. Risk Appetite, Tolerance, and Acceptance-Authority Tiering (RK-1.2.1, RK-1.2.2, RK-1.2.3)
├── 3. Threat Intelligence Program Charter (RK-2.1.1, RK-2.1.2, RK-2.1.3)
├── 4. Threat Landscape Monitoring and Reporting (RK-2.2.1, RK-2.2.2, RK-2.2.3)
├── 5. Enterprise Remediation Ranking Model (RK-3.1.1, RK-3.1.2, RK-3.1.3)
├── 6. Business Impact Analysis Methodology and Criticality Tiering (RK-3.2.1, RK-3.2.3)
└── Appendix: Reference Data and Live Registers
    ├── Tolerance-to-Acceptance-Authority Tier Table (RK-1.2.2)
    ├── Threat Actor/Campaign Tracking Register (RK-2.2.1)
    ├── Threat Landscape Assessment Reports, completed instances (RK-2.2.3)
    └── Note: BIA per-process execution results (RK-3.2.2) live in the shared asset register the Response domain's Business Impact Classifications reads, not duplicated here
```

---

## Privacy Program Charter and Policy Document Outline

A proposed table of contents for the Privacy Program Charter and Policy (`CO-4.1`), the Compliance domain's Privacy Compliance capability's governing plan-type deliverable — and, as of this outline, a fifth document in the framework grounded in a control whose own subject is a named plan, alongside the CMP (`CM-9`), the IRP (`IR-8`), the CP (`CP-2`), and the SCRM (`SR-2`). `CO-4.1` claims **six full controls**, more and stronger than any of the other four: `PT-1` (the entire privacy policy-and-procedures family, not a partial residual — the same full claim `AC-1`/AMP and `SC-1`/KMP would carry if either family's policy tier were undefined elsewhere), `PM-18` (whose own NIST title is literally "Privacy Program Plan" — the privacy counterpart of `PM-1` clause for clause), `PM-19` (the privacy official's appointment), `PM-5(1)` (the PII system/collection inventory), `AT-3(5)` (privacy-specific training content), and `PM-22` (the correction/amendment process).

**This document was discovered mid-audit, not built from scratch.** It was originally bundled as one of three ingredients in the "Compliance Program Plan" proposed compendium's `Includes:` line — but the inventory's own cross-cutting table already listed "Privacy Program Charter and Policy" as its own peer row alongside AMP/CMP/ConMon/KMP, an internal inconsistency the compendium's `Includes:` line never caught up to. Reading `CO-4.1`'s own NIST Control Mapping directly confirmed the cross-cutting table was right and the compendium's `Includes:` line was wrong: six full claims, the strongest grounding of any plan-type document in the framework, is not "SABER's own document-management choice" the way the four proposed compendiums are — it is exactly the pattern that keeps CMP/IRP/CP/SCRM as mandatory separate documents. Elevated here to its own standalone outline; removed from the Compliance Program Plan's `Includes:` line and rule-1 list of separately-staying artifacts.

**Two things worth naming about its shape, both different from the other four control-named plans:**
- **No dedicated "Review and Approval" activity.** `CO-4.1` has only four activities — Charter/Policy Development (`CO-4.1.1`), Roles and Responsibilities (`CO-4.1.2`), PII Accuracy and Correction Handling (`CO-4.1.3`), and Periodic Review (`CO-4.1.4`) — where AMP/KMP/DMP/VPMP/SCRM each also have a distinct "X Review and Approval" sibling. `CO-4.1.1`'s own Supplemental Guidance explains why: "it is versioned, approved, and republished through Policy Lifecycle Management like every other program policy" — approval is externalized to the Governance domain's `GV-2.1.2` (Policy Review and Approval Cadence), not held inside this outcome. The template's own Approval section reflects that rather than inventing an activity that doesn't exist.
- **The PII System/Collection Inventory is a register the charter *establishes* but does not itself populate.** `CO-4.1.1` creates it; the sibling `CO-4.2.1` (PIA Trigger Criteria and Intake Process, in the RMF/JSIG-named PIA capability) populates it, "since a system tripping the PIA trigger is by definition one that processes personal information"; `CO-4.1.4` updates it on cadence. It is appendix content here regardless of which activity touches it, on the same register-vs-narrative test applied throughout — but the cross-reference to `CO-4.2.1` as the actual population mechanism is worth keeping visible rather than implying this plan's own charter activity does the populating.

**This outline mirrors `templates/PRIVACY-PROGRAM-CHARTER-AND-POLICY-TEMPLATE.md`'s thematic structure.** The 3 narrative activities group into **3 thematic sections**. Given the pushback that a 3-activity document is thin enough to question as its own template at all, the PII inventory register was reconsidered too: rather than a fourth, near-empty `## Appendix` heading holding one item, it's noted as a callout inside Section 1 (the activity that establishes it) instead — the same content, without the ceremony of a heading a one-item appendix doesn't earn. See `templates/PRIVACY-PROGRAM-CHARTER-AND-POLICY-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Privacy Program Charter and Policy
├── 1. Privacy Policy and Program Charter (CO-4.1.1)
│   └── Note: the Personally Identifiable Information (PII) System/Collection Inventory this activity establishes (populated by the PIA capability's CO-4.2.1, updated by CO-4.1.4) is a continuously-maintained register, not narrative content — no separate appendix section for it
├── 2. Privacy Roles and Responsibilities (CO-4.1.2)
└── 3. PII Accuracy and Correction Request Handling (CO-4.1.3)
```

---

## Compliance Program Plan Document Outline

A proposed table of contents for what remains of the Compliance Program Plan after `CO-4.1` (Privacy Program Charter and Policy) was found to be mis-bundled and elevated to its own standalone plan — see that outline above. Architecturally, what's left sits in the same category as the Governance Program Charter, the AI/ML Governance Charter, and the Risk Management Program Charter: no outcome under `CO-1`, `CO-2`, or `CO-3` claims a control whose own subject is a named plan. `CO-1.1` (Regulatory Compliance Mapping) carries **no NIST Control Mapping at all**, explicitly declined at length; `CO-2.2` (Control Assessment Scheduling), `CO-2.3` (Annual Security Review), and `CO-3.1`/`CO-3.2` (Audit Management) each carry only partial claims split disjointly across as many as four sibling outcomes (`CA-2`'s four-way split among the Risk domain's Security Assessment Plan/SAR and these two siblings is the widest disjoint split found anywhere in the framework to date). A full-text search of `framework/13-saber-compliance.md` for "Compliance Program Plan" and "compendium" returns zero matches, the same result the other three ungrounded compendiums recorded.

**The Continuous Monitoring Plan (`CO-2.1`, `ConMon`) and the Privacy Impact Assessment (`CO-4.2`, `PIA`) were both checked and confirmed correctly excluded** — `ConMon` is independently grounded via `CA-1` on the same `-1`-family pattern as `AC-1`/AMP and `CM-1`/CMP; `PIA` is named explicitly in the inventory's own rule-1 list of RMF/JSIG artifacts that stay separate no matter what. Neither was ever part of this compendium's `Includes:` line, and neither needed to move.

**Three missed contributors, none previously represented anywhere in the inventory's governing-plan structure, close the gap between what this compendium claimed to cover and what its own outcomes actually decide:**
- **`CO-2.2` (Control Assessment Scheduling) and `CO-2.3` (Annual Security Review)** had no narrative home at all — only their live outputs (a dated calendar, a determination record) were tracked, as bare Full Inventory bullets with no governing-plan attribution. `CO-2.2.1`'s calendar-tiering methodology ("tier by how quickly a control's implementation decays and by what its failure costs") and `CO-2.2.2`'s assessor-independence and external-result-acceptance criteria are genuine decide-once narrative; `CO-2.3.1`'s review scope/methodology definition is the same shape. Added as new sections.
- **`CO-3.2` (External Audit Coordination) had zero narrative representation anywhere** — the inventory tracked only its output records (External Audit Intake Record, External Audit Response Package) as orphaned standalone bullets, never the intake-triage process or the evidence-packaging/releasability-review policy that produce them. `CO-3.2.1`'s intake-and-triage process and `CO-3.2.2`'s single-coordination-point/releasability-review policy are genuine decide-once narrative. Added as a new section; the two output records move from standalone top-level bullets into this compendium's appendix.
- **`CO-1.1.3` (Regulatory Landscape Monitoring and Update Process)** was already `CO-1.1`'s own third activity but was never named in the `Includes:` line alongside `CO-1.1.1`/`CO-1.1.2` — a completeness gap, not a scope one. Added.

**A discretionary candidate was considered and left out:** `CO-1.3.2` (Evidence Repository Management and Retention Policy Enforcement) carries one policy line (a retention period per evidence class) inside an otherwise `Control Type: Technical` activity dominated by implementation detail (append-only store, versioning). Left out as too weak to carry a section on its own.

**Every section this compendium holds throws off at least one live register, dated schedule, or completed report, and all of them move to the appendix** — the same split applied to the SCRM's risk assessment, the Risk Management Program Charter's BIA and Threat Landscape Monitoring, and the AI/ML Governance Charter's MITRE ATLAS ranking: `CO-1.1.2`'s populated Requirement-to-Control Mapping/Gap Analysis Register, `CO-2.2.1`'s dated Control Assessment Calendar, `CO-2.2.3`'s Assessment Completion Tracking (which "surfaces through the sibling Compliance Evidence Collection and Retention's Compliance Posture Dashboard... rather than through a tracker of its own"), `CO-2.3.2`'s Annual Security Review Determination Record, `CO-3.1.2`'s dated Audit Schedule, `CO-3.1.3`'s Audit Findings Tracking (same dashboard-surfaced pattern), `CO-3.2.1`'s External Audit Intake Record, `CO-3.2.2`'s External Audit Response Package, and `CO-3.2.3`'s External Audit Findings Tracking. `CO-2.3.3` (Annual Review Findings Integration into Risk Register/POA&M) was checked and confirmed to hold no register of its own at all — "nothing here is a second plan of action or a second register" — so it is folded into Section 3's narrative as a routing clause rather than given its own appendix line. `CO-3.1.4` (Internal Audit Charter Periodic Review) is likewise folded into Section 4 as its own revision-cadence clause rather than a separate section, the same way `RC-4.1.1`–`.3`-style plan-production activities are handled elsewhere, since it carries no independent citation and exists only to keep the charter itself current.

**This outline mirrors `templates/COMPLIANCE-PROGRAM-PLAN-TEMPLATE.md`'s thematic structure.** The content groups into **5 thematic sections** with an appendix for the nine registers/schedules/reports named above. See `templates/COMPLIANCE-PROGRAM-PLAN-TEMPLATE.md` for the full reasoning; the tree below reflects it.

```
Compliance Program Plan
├── 1. Regulatory and Framework Requirement Mapping (CO-1.1.1, CO-1.1.2, CO-1.1.3)
├── 2. Control Assessment Scheduling and Assessor Coordination (CO-2.2.1, CO-2.2.2)
├── 3. Annual Security Review Scope and Methodology (CO-2.3.1, CO-2.3.3)
├── 4. Internal Audit Program (CO-3.1.1, CO-3.1.2, CO-3.1.4)
├── 5. External Audit Coordination (CO-3.2.1, CO-3.2.2)
└── Appendix: Reference Data and Live Registers
    ├── Requirement-to-Control Mapping / Gap Analysis Register, populated (CO-1.1.2)
    ├── Control Assessment Calendar/Cadence, dated schedule (CO-2.2.1)
    ├── Assessment Completion Tracking (CO-2.2.3) — surfaces via Compliance Posture Dashboard
    ├── Annual Security Review Determination Record (CO-2.3.2)
    ├── Audit Schedule/Cadence, dated schedule (CO-3.1.2)
    ├── Audit Findings Tracking (CO-3.1.3) — surfaces via Compliance Posture Dashboard
    ├── External Audit Intake Record (CO-3.2.1)
    ├── External Audit Response Package, furnished evidence set (CO-3.2.2)
    ├── External Audit Findings Tracking (CO-3.2.3)
    ├── Note: the Continuous Monitoring Plan (ConMon, CO-2.1) is a fully separate standalone plan, not part of this compendium
    ├── Note: the Privacy Impact Assessment (PIA, CO-4.2) is RMF/JSIG-named and fully separate
    └── Note: Privacy Program Charter and Policy (CO-4.1) is now its own standalone plan — see that outline above
```

---

## Full Inventory (Unfiltered)

Everything the consolidated list above rolled up or excluded, in the same detail as before — every dashboard, registry, log, and technical artifact, organized by domain with no filtering.

### Identity (ID)
Account Management Plan (AMP) · AMP-to-Configuration Variance Report · Identity Assurance Level (IAL) Determination Criteria · Status Taxonomy and Marking Convention · Re-Proofing Trigger Conditions · Proofing, Verification, and Binding Record · External Certificate Authority / Cross-Certification Trust List · Tier 0/Local Administrator Credential Rotation Cadences · Entitlement Catalog · Identity/Access Posture Dashboard · Access Review Scope and Objectives Record · Access Review Campaign Records · Approved Authenticator Types and Permitted Use Record · Assurance-Level-to-Resource-Sensitivity Mapping · Fallback/Step-Up Authenticator Policy · Password Security Requirements · OT/Legacy Authentication Compensating Controls Document · System Use Notification Banner · PIV-Denied and Degraded-Connectivity Fallback Procedures · SSO Federation Plan · Default Permissions Baseline · Adaptive, Risk-Based Access Policy · Session Risk Scoring Inputs/Thresholds Record · Session and Token Lifetime Policy · Service Account Provisioning Process Record · Agent Identity Registration Process · External Tool-Provider Registry · Tool-Provider Catalog Baseline · Client Application Certificate Trust Configuration · Developer Workflow for Secrets · Secret Rotation Cadence Record · Remediated OT/Legacy Devices and Exceptions Record · Constrained-Device Certificate Lifecycle Record · OT Credential Rotation Schedule · Privileged Role Catalog / GBAC Baseline · Administrative Tier Model and Tier Assignments · Time-Bound Role Eligibility and Duration Policy · Emergency Account Custody and Retrieval Procedures · Privileged Session Recording · Maintenance Window Schedule · Window Extension and Escalation Process Document · Maintenance Session Recording · Post-Maintenance Access Review Record · Emergency Access Test Cadence and Results Record · Vendor Support Access Policy · Unauthenticated Action Inventory · Two-Person Integrity Designated Actions List · Address Confirmation Record · NSS PKI Hardware Token Records

### Device and Infrastructure (DI)
Configuration Management Plan (CMP) · Vulnerability and Patch Management Plan (VPMP) · Asset Inventory Record · Asset Inventory Dashboard · Enrolled-Account Register · Tagging Framework · Change Record · Secure Decommissioning Procedures · Orphaned Resource Findings/Disposition Record · End-of-Life/End-of-Support Refresh Justification Record · Architecture Frameworks · Configuration Frameworks · Infrastructure-as-Code (IaC) Templates · Virtual Desktop Golden Image · Virtual Machine Golden Images · Container Golden Images · Container Orchestration Secure Baseline · BMC Hardening Baseline · Cloud Storage Secure Baseline · Cloud Database Secure Baseline · On-Premises Storage Secure Baseline · On-Premises Database Secure Baseline · Cloud Platform Services Secure Baseline · Secure Application Baseline · OT/ICS Vendor Hardening Guide · Compensating Control Baseline (OT/Legacy) · Firmware Version and Patch-Level Baseline · BYOD Posture Determination Record · Device Compliance Policy · Service Restriction Policy · Compute Configuration Compliance Dashboard · Storage Configuration Compliance Dashboard · Platform/Application Configuration Compliance Dashboard · Exception and Risk Acceptance Record · Application Allowlist · Custom File Indicators (IOC set) · Custom Network Indicators (IOC set) · IT Maintenance Procedures · Maintenance Records · Approved Maintenance Tool List · Support Agreements and Spares Record · Software License and Usage Record · High-Risk Travel Device Configuration and Return Inspection Record

### Network and Environment (NE)
Firewall and Routing Configuration Baseline · Network Device Hardening Baseline · Network Topology Design · Subnet Allocation and Segmentation Plan · Communication Requirements Map / Approved-Flow Baseline · Micro-Segmentation Allow/Deny Ruleset · Zone-and-Conduit Model · Security Level Target (SL-T) Assignments · NAC Device Compliance/Posture Policy · Wireless Access Policy · Hub-and-Spoke Cloud Network Topology Design · Firewall Policies and Filtering Rules · WAF Rule Set / Policy Configuration · API Protection Policy · Unidirectional Gateway Boundary and Direction Map · Diode Permitted Data Flow/Protocol List · Transfer Audit Log (Cross Domain Solution) · Allowed Function Code/Command Allow-List · Ports, Protocols, and Services Matrix (PPSM) · Approved PPS Baseline · Network Security Posture Dashboard · DNS Firewall Rule Set · Secure DNS Deployment Standard/Guidelines · OT/Legacy Segment Traffic Baseline Profile · GNSS/PNT Signal Profile · Cross-Domain Media Transfer Log · Access Point Registration and Connection Approval

### Application (AP)
Application Security Plan (ASP) · Capability Gap Register · Capability Roadmap · Provisional Project/Intake Record · Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire · Control-to-Requirement Traceability Mapping · Non-Functional Security Requirements Specification · Security Requirements Baseline · Threat Modeling Methodology Standard · Threat Model Repository · Threat Model · Secure Coding Standard · Approved Component and Paved-Road Template Catalog · SAST False-Positive Suppression Baseline · License Acceptance Policy · Component Provenance Admissibility Criteria · External Runtime Service Dependency Inventory · Adversarial/Red-Team Code Review Process Document · High-Risk Change Identification Criteria · SBOM (Software Bill of Materials) · VEX (Vulnerability Exploitability eXchange) Statement · Vendor SBOM · Vendor VEX Statement · Image Signature and Attestation · Base Image Lineage Report · IaC Misconfiguration Baseline · Hardening Exception and Waiver Record · Sensitive Path List · Policy-as-Code Rule Set · Build Provenance Attestation (SLSA) · Live Data Use Approval Record · ASD STIG Checklist Mapping · Branch Protection Compliance Report · Signed Release Manifest · Approver and Reviewer Audit Log · Runtime Security/Configuration Baseline · Risk Scoring Model Definition · Risk Acceptance/Exception Record (Threshold Override) · Feature Flag Change Record · Application Registration/Inventory Record · Architecture Risk Register · STIG Finding Register · Trusted Registry ConMon Report · Registry Hygiene Report · Deployment Inventory Report · Unified Vulnerability Dashboard · Runtime API Inventory · Runtime Secrets Inventory · RASP Detection and Blocking Policy · Vulnerability Disclosure Policy · Compliance Evidence Export Package (OSCAL)

### Artificial Intelligence (AI)
AI/ML Security Plan (AISP) · AI Cyber T&E Plan and Report (per use case) · Operational Adversarial Re-Test Addenda · Model Assessment Evidence Annex · Provisional Use-Case Record · Self-Reported AI Risk and Data Profile Questionnaire · Privacy Requirement Set · Differential Privacy/Anonymization Requirement Specification · Model Architecture/Vendor Selection Criteria · Model Risk Assessment · Selection Justification Documentation · Approved AI Component Catalog · New Component Request Process · Model Source/Provenance Record · Robustness Acceptance Criteria and Testing Scope · AI-Specific Threat Taxonomy · AI Threat Model · Threat-Model-Finding Backlog Items · OT-Adjacent AI Prohibited Use Case Policy · OT-Adjacent AI Risk Assessment · AI/OT Boundary Isolation Architecture · Human Authorization Gate Log · Approved Training Data Source Registry · Poisoned Sample Quarantine Record · Approved Labeling Source/Pipeline Registry · Dataset Snapshot · Dataset Lineage Record · Experiment/Run Record · Signed/Hashed Reference Model Checkpoint · Signed Training Pipeline Definitions · Ruleset Tuning / Accepted-Finding Baseline · Training Infrastructure Misconfiguration Policy Baseline · Misuse/Abuse Case Scenario Document · Signing Key Management Record · Signed Training Artifacts · AI-BOM (AI Bill of Materials) · Training Job Audit Log · Dependency Update/Patch Policy · Registered Feedback Submitter List · Third-Party Model API Data Governance Record · Retrieval Corpus Access Control and Source Trust Boundary Definition · System Prompt Inventory · System Prompt Change Records · Content/Harm Policy Category Definitions · Model Watermark Release Register · Signed Offline Model Package · Jailbreak Prompt Corpus · Prompt Injection Test Suite · Poisoning Susceptibility Curve / Detection-Floor Record · Out-of-Distribution (OOD) Test Set · Red Team Exercise Scope and Rules of Engagement · Red Team Finding Tracked Items · Model Card · Consolidated Validation Report · Validation Report Sign-Off / Gate Decision Record · Model Card Sign-Off Record · Red-Team Findings Sign-Off / Residual-Risk Record · Risk Acceptance and Approval Log · Rollback Readiness Sign-Off Record · AI/ML Model Registry / Authoritative Model Inventory Entry · Model Inventory Record Enrichment · Approved Optimization Technique Catalog · Optimization Event Registry Record · Model Health/Performance Dashboard · Canary Prompt Suite · Registry Retention Policy Compliance Report · Model Disposal Policy · Per-Model Disposal Asset Inventory · Model Decommissioning Completion Record

### Data (DA)
Data Management Plan (DMP) · Key Management Plan (KMP) · Classification Labels / Classification Inventory · Attribute and Policy Schema · Data Source/Origin Register · Provenance Ledger / Provenance Metadata Record · DLP Policy/Rule Set · Data Security Posture Dashboard · DRM Policy Classification Mapping · Media Protection Policy and Procedures · Media Marking and Labeling Procedures · Removable Media Handling and Transport Controls · Media Sanitization and Destruction Procedures · Media Downgrading Procedures · Data Retention and Disposition Schedule · Classification-Label-to-Encryption-Policy Mapping · Minimum TLS Version/Cipher Suite Policy · TLS Certificates · File Transfer Audit Log · Customer-Managed-Key Adoption Decision/Requirements · Data Classification-to-Key-Ownership-Tier Mapping · FIPS 140-Validated Module Inventory · Approved Cryptographic Algorithm/Protocol Baseline · Cryptographic Inventory for PQC Migration · CNSA 2.0 Algorithm Transition Plan · Crypto-Agility Design Requirements · Vault Service Tier Selection · Key Escrow and Recovery Procedures · Key Access Monitoring Log · Certificate Profiles and Issuance Policy · Certificate Inventory and Dashboard · Revocation Procedures · NSA-Approved Cryptography (Type 1/CSfC) Use Record

### Detection (DE)
Detection Coverage Assessment · Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard · Custom XDR/Platform-Native Detection Rule Set · Detection-Rule-as-Code Repository · Indicator of Compromise (IOC) Feed · Hunt Hypothesis Backlog · Hunt Execution Record · Planted Token/Honeytoken Inventory · Behavioral Baseline Profile (UEBA) · Identity Security Posture Score · Anomaly Alert Triage and Escalation Workflow · Structured Application Log Schema · SIEM Operational Dashboards · Security Alert and Detection Data Retention/Archival Policy · User Activity Monitoring Policy · User Activity Monitoring Review and Referral Records

### Response (RS)
Incident Response Plan (IRP) · Cloud Platform-Native Incident Response Runbooks · AI/ML Incident Runbooks · Incident Response Team Structure Record · Response Capability Resourcing and Management Support Record · Role-Specific Incident Response Training Curriculum · AI Incident Escalation Path / Model Owner Accountability Record · Tabletop Exercise Scenario Packets · Exercise Findings and Plan Update Tracking Log · Security Contact Records · Regulatory/AO Incident Reporting Workflow and Timelines Document · Report Template(s) · External Stakeholder and Authority Notification Procedures · Cross-Organization Correlation and Incident Information Sharing Procedure · Incident Record/Ticket · Preserved Investigative Queries and Result Sets · Event Timeline / Entity Relationship Views · Evidence Store / Immutable Evidence Repository · Evidence Custody Record (Chain of Custody) · Evidence Retention Terms and Legal-Hold Trigger Criteria · Forensic Analysis Findings · Business Impact Classification Scheme · Severity Scoring Model · AI Incident Type Taxonomy and Severity Mapping · Incident Response Metrics Dashboard · Incident Response Metrics Definition Record · SOAR Playbooks · OT/Safety-Critical Asset Containment-Action Risk Classification · Human Approval Workflow Routing and Fallback Procedure · Pre-Approved Manual Containment Runbook · Automated Response Action Classification and Approval Workflow · Spillage Reporting and Authority Notification Procedure · Sanitization Verification Record · Lessons-Learned Improvement Tracking Log · Lessons Learned Review Framework · Cyber Defense Service Provider Agreement and Responsibility Division · Provider Advisory and Assistance Integration

### Recovery (RC)
Contingency Plan (CP) · Contingency Roster and Contact Information · Contingency Information Sharing and Disclosure Procedures · Backup Coverage Baseline · Backup Coverage Gap Analysis · OT Asset Firmware and Configuration Version Archive · OT Backup Restoration Coordination Agreement · Backup Policy Definition/Scope-Retention Standard · Backup Immutability/Retention-Lock Configuration · Backup Geographic Redundancy Configuration · Backup/DR Posture Dashboard · Backup Policy/Retention Compliance Report · Destructive Backup Operation Request Record · RTO/RPO Determination per Criticality Tier · Recovery Testing Strategy · DR Exercise Findings Log · Alternate Processing/Work Site Agreement · Alternate Telecommunications Service Agreement · Manual Operational Procedure Documentation · Fallback Trigger Criteria and Activation Authority Document

### Governance (GV)
Security Architecture and Design Document (SADD) · Security Implementation Plan · System Security Plan (SSP) · Categorization and Control Selection Document (CCSD) · System Interconnection Agreements (ISA/MOU/MOA) · Authorization to Operate (ATO) Package · Security Controls Traceability Matrix (SCTM) · Security Impact Analysis (SIA) Records · Risk-Based Reauthorization Trigger Criteria · Periodic Authorization Status Report · Security Policy Framework · Policy-to-Control Mapping · Policy Taxonomy and Scope/Applicability Statements · Responsibility Matrix (RACI) · ISSO/ISSM Appointment Letters · Appointment Letter Register · Governance and Steering Committee Charter · Governance Decision/Action Item Log · Security Program Metrics/Posture Dashboard · Configuration Control Board (CCB) Charter · Board Decision and Escalation Log · Zero Trust Maturity Assessment · Zero Trust Roadmap · Policy Repository · Policy-as-Code · Policy Exception Register · Exception Trend Report · Training Completion Records · Rules of Behavior and Acceptable Use Policy · User Acknowledgment Record · Supply Chain Risk Management Plan (SCRM) · SCRM Team and Roles · Vendor Security Questionnaire/Assessment Process · Vendor Risk Tiering Criteria · Vendor Assessment Findings Register · Standard Security Clause Library · Supply Chain Risk Assessment Methodology · Software/Hardware Supply Chain Risk Assessment · Critical Component/Vendor Dependency Mapping Methodology · Critical Component/Vendor Dependency Map · Supply Chain Risk Finding Register · Trusted Supplier and Authorized Reseller Sourcing Requirements · Counterfeit and Tamper Detection Indicator Set · Firmware Sourcing-and-Verification Requirement · Firmware Provenance Record · Component Disposal and Sanitization Policy · Component Disposal and Sanitization Verification · Third-Party Application Registry · AI/ML Use Case Inventory · Risk Tiering Methodology and Criteria · AI Program Architecture and Trust Zone Map · MITRE ATLAS Program-Level Threat Ranking · Responsible AI Policy · Principle-to-Control Mapping (AI) · AI/ML Governance Review Board Charter · Review Board Decision/Condition Tracking Record · AI/ML Governance Posture Report · AI/ML Regulatory/Framework Requirement Map and Gap Analysis · Control-to-Requirement Traceability Record (AI) · Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow · Third-Party Model Registry · AI/ML Vendor/Model Risk Escalation and Remediation Register · Interim Authorization to Test (IATT) Decision · Package Accuracy Attestation · Provider Authorization Records and Customer Responsibility Matrices · Reciprocity and Joint Authorization Terms · CUI Protection Requirements for External Systems

### Risk (RK)
Risk Assessment Methodology · Risk Appetite and Tolerance Statement · Tolerance-to-Acceptance-Authority Tier Table · Risk Register · Enterprise Risk Posture Dashboard · Security Assessment Plan · Security Assessment Report (SAR) · Risk Assessment Report (RAR) · Plan of Action and Milestones (POA&M) · Emerging Technology Watch List · Threat Intelligence Program Charter · Threat Landscape Monitoring Methodology · Threat Actor/Campaign Tracking Register · Threat Landscape Assessment Report · Enterprise Remediation Ranking Model · Business Impact Analysis (BIA)

### Compliance (CO)
Regulatory/Framework Requirement Inventory · Regulatory Landscape Monitoring Process · Requirement-to-Control Mapping and Gap Analysis Methodology · Requirement-to-Control Mapping / Gap Analysis Register · Compliance Status Store · Program Evidence Repository · Compliance Posture Dashboard · Continuous Monitoring Plan (ConMon) · Control Assessment Calendar Methodology and Assessor Assignment/Independence Criteria · Control Assessment Calendar/Cadence · Assessment Completion Tracking · Annual Security Review Scope and Methodology Definition · Annual Security Review Determination Record · Internal Audit Charter and Schedule Methodology · Audit Schedule/Cadence · Audit Findings Tracking · External Audit Intake and Evidence-Packaging Coordination · External Audit Intake Record · External Audit Response Package · External Audit Findings Tracking · Privacy Program Charter and Policy · Privacy Roles and Data Steward Assignments · PII Accuracy and Correction Request Handling Process · Personally Identifiable Information (PII) System/Collection Inventory · PII Accuracy and Correction Request Records · PIA Trigger Criteria and Intake Process · Privacy Impact Assessment (PIA)

---

## Detailed Reference

The sections below give each artifact's context — what it contains, which capability/outcome produces it, and how it relates to governing plans. Use the checklist above for a quick scope pass; use this when you need to know what a given artifact actually is.

## Cross-Cutting Governing Plans and Packages

These are the artifacts nearly every other entry in this inventory ultimately feeds into. Most are the plan-type deliverables the framework's own naming convention marks with a trailing acronym (`account management plan (amp)`, etc.); a few are the authorization-package chain that Governance's GV-5 capability assembles from every other pillar's outputs.

| Artifact | Owning Domain | What it consolidates |
|---|---|---|
| **Account Management Plan (AMP)** | Identity (ID-5) | Assurance-level criteria, authenticator/session policy, service-account and OT credential rotation, privileged-elevation eligibility, emergency-access procedures — nearly every ID-1 through ID-4 determination |
| **AI/ML Security Plan (AISP)** | Artificial Intelligence (AI-10) | ML-specific threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse/abuse scenarios, training-infrastructure hardening baseline, certification risk-scoring model, and disposal policy — the AI-1 through AI-9 standards-type determinations that previously had no consolidating plan, the AI/ML-domain counterpart to Application's ASP |
| **Application Security Plan (ASP)** | Application (AP-6) | Non-functional security requirements, threat modeling methodology, secure coding and component standards, license/provenance criteria, release risk-scoring, and runtime hardening/disclosure policy — the AP-1 through AP-5 standards-type determinations that previously had no consolidating plan the way Identity, Device/Infrastructure, and Data each do |
| **Configuration Management Plan (CMP)** | Device and Infrastructure (DI-6), shared with Network and Environment and Detection | Provisioning, change control, decommissioning, compliance, service-restriction, and endpoint-protection determinations across DI-1 through DI-5; also the recording destination for Network and Environment's own baselines, designs, and access-control policy, and for Detection's record-tiering, archive-retention, and alert-retention determinations (neither NE nor Detection has a configuration-management plan of its own) |
| **Vulnerability and Patch Management Plan (VPMP)** | Device and Infrastructure (DI-7) | Remediation SLAs, prioritization criteria, staged-rollout/rollback rules, exception workflow for vulnerability and patch management program-wide, including AI/ML-specific dependency patching and fielded-application dependency patching |
| **Key Management Plan (KMP)** | Data (DA-3) | Algorithm baselines, key ownership/hierarchy, rotation cadences, escrow/recovery, certificate/revocation policy, vault tier and access arrangements; also the recording destination for TLS, remote-access, DNS-signing, and TT&C key material across Network and Environment |
| **Data Management Plan (DMP)** | Data (DA-1) | Classification scheme/inventory, attribute/ABAC schema, DLP rules, rights-management mapping, retention/disposition schedule |
| **Incident Response Plan (IRP)** | Response (RS-4) | Team structure/authorities, resourcing and management support, reportable-incident definitions and deadlines, severity model, evidence-handling and retention terms, OT/safety-critical containment rules, automated-response approval workflow, spillage notification paths, response metrics definitions, lessons-learned review framework; also the recording destination for Detection's anomaly alert triage and escalation workflow, since Detection has no governing plan of its own |
| **Contingency Plan (CP)** | Recovery (RC-4) | Essential functions, critical assets, contingency roster and contact information, RTO/RPO and restoration priorities, coverage baseline, backup policy and protection, tested restoration procedures, manual fallbacks, alternate site/telecom arrangements, coordination and information-sharing procedures |
| **Continuous Monitoring Plan (ConMon)** | Compliance (CO-2) | Metrics, monitoring/assessment frequencies, security-status reporting cadence and recipients, assessment procedures; AO-approved |
| **Supply Chain Risk Management Plan (SCRM)** | Governance (GV-3) | SCRM team and roles, vendor assessment criteria and risk tiering, contract clause standards, supply chain risk assessment methodology, critical-dependency mapping, sourcing/inspection/firmware-verification/disposal requirements |
| **Security Architecture and Design Document (SADD)** | Governance (GV-5) | RMF "Step 2.5" design artifact — the SABER's own primary output, grouping tailored controls into subsystems and architecture decisions |
| **Security Implementation Plan** | Governance (GV-5) | The tool/product/service chosen to implement each SADD outcome, environment tailoring, accountable team, rollout sequence |
| **System Security Plan (SSP)** | Governance (GV-5) | System boundary/context, role holders, information types, categorization, baseline/overlays, per-control implementation statements |
| **Security Controls Traceability Matrix (SCTM)** | Governance (GV-5) | Every tailored control/enhancement mapped to its implementation, provider, inheritance status, and evidence |
| **Security Impact Analysis (SIA) Records** | Governance (GV-5) | Per-change determination of security and privacy impact on the authorized system, its significance against the reauthorization criteria, and post-change verification of affected controls |
| **Authorization to Operate (ATO) Package** | Governance (GV-5) | Versioned compilation of every artifact the AO requires (SSP, categorization, assessment/risk reports, POA&M, interconnection agreements), assembled by Authorization Package Compilation; the Body of Evidence (BOE) under JSIG |
| **Security Assessment Plan** | Risk (RK-1) | Controls/enhancements to be assessed, assessment procedures, environment/team/role assignments; requires AO approval |
| **Security Assessment Report (SAR)** | Risk (RK-1) | Per-control determination reached, evidence examined, weaknesses behind any non-satisfied determination |
| **Risk Assessment Report (RAR)** | Risk (RK-1) | Synthesizes SAR findings, risk register entries, and threat picture into the risk basis for the authorization decision |
| **Plan of Action and Milestones (POA&M)** | Risk (RK-1) | Every weakness the program intends to remediate, with corrective action, resources, milestones, dates, owner |
| **Risk Register** | Risk (RK-1) | Single register receiving identified risks from every source, integrated with the POA&M and SCTM |
| **Privacy Program Charter and Policy** | Compliance (CO-4) | Privacy policy and procedures (collection/use/retention/disclosure/disposal rules), privacy roles and data stewards, the PII system/collection inventory, and the PII accuracy/correction request process |
| **Privacy Impact Assessment (PIA)** | Compliance (CO-4) | Per system/collection: authority, purposes, data collected/sources, use/share/retain/dispose, risks and mitigations |

---

## Protect Pillar

### Identity (ID)

**ID-5: Account Management Planning** (governing capability)
- **Account Management Plan (AMP)** — see cross-cutting table above
- **AMP-to-Configuration Variance Report** — comparison of live identity-platform/PAM configuration against AMP-documented determinations

**ID-1: Identity Platform and Management**
- Identity Assurance Level (IAL) Determination Criteria (in AMP)
- Status Taxonomy and Marking Convention (in AMP) — contractor/foreign-national/non-organizational-user markings
- Re-Proofing Trigger Conditions (in AMP)
- Proofing, Verification, and Binding Record
- External Certificate Authority / Cross-Certification Trust List
- Tier 0/Local Administrator Credential Rotation Cadences (in AMP)
- Entitlement Catalog
- Identity/Access Posture Dashboard — entitlement sprawl, access-review completion, orphaned/dormant account counts
- Access Review Scope and Objectives Record (in AMP)
- Access Review Campaign Records — reviewer keep-or-revoke decisions with justification

**ID-2: User Identity Protection**
- Approved Authenticator Types and Permitted Use Record (in AMP)
- Assurance-Level-to-Resource-Sensitivity Mapping (in AMP)
- Fallback/Step-Up Authenticator Policy (in AMP)
- Password Security Requirements (in AMP) — composition, breached-password screening, lifecycle per NIST SP 800-63B
- OT/Legacy Authentication Compensating Controls Document (in AMP)
- System Use Notification Banner
- PIV-Denied and Degraded-Connectivity Fallback Procedures (in AMP)
- SSO Federation Plan (in AMP)
- Default Permissions Baseline (in AMP)
- Adaptive, Risk-Based Access Policy (in AMP)
- Session Risk Scoring Inputs/Thresholds Record (in AMP)
- Session and Token Lifetime Policy (in AMP)

**ID-3: Non-Person Entity Identity Protection**
- Service Account Provisioning Process Record (in AMP)
- Agent Identity Registration Record (in AMP) — per-agent owning team, purpose, model, authorized tools/data
- External Tool-Provider Registry
- Tool-Provider Catalog Baseline (hash/signed)
- Client Application Certificate Trust Configuration (in AMP)
- Developer Workflow for Secrets (in AMP)
- Secret Rotation Cadence Record (in AMP)
- Remediated OT/Legacy Devices and Exceptions Record (in AMP)
- Constrained-Device Certificate Lifecycle Record (in AMP)
- OT Credential Rotation Schedule (in AMP)

**ID-4: Privileged Access Management**
- Privileged Role Catalog / GBAC Baseline
- Administrative Tier Model and Tier Assignments (in AMP)
- Time-Bound Role Eligibility and Duration Policy (in AMP)
- Privileged Session Recording
- Maintenance Window Schedule (in AMP)
- Window Extension and Escalation Process Document (in AMP)
- Maintenance Session Recording
- Post-Maintenance Access Review Record
- Emergency Access Test Cadence and Results Record (in AMP)
- Vendor Support Access Policy (in AMP)

---

### Device and Infrastructure (DI)

**DI-6 / DI-7: Configuration and Vulnerability Management Planning** (governing capabilities)
- **Configuration Management Plan (CMP)** — see cross-cutting table above
- **Vulnerability and Patch Management Plan (VPMP)** — see cross-cutting table above

**DI-1: Asset Management**
- Asset Inventory Record
- Asset Inventory Dashboard — coverage, drift, unmanaged/unauthorized devices
- Enrolled-Account Register — governed cloud subscriptions/accounts/projects
- Tagging Framework (tag taxonomy) — owner, environment, data classification, mission-impact criticality, boundary, EOL/EOS dates

**DI-2: Asset Lifecycle**
- Change Record — review, approval, risk assessment, test evidence, post-change validation
- Secure Decommissioning Procedures
- Orphaned Resource Findings/Disposition Record
- End-of-Life/End-of-Support Refresh Justification Record

**DI-3: Baseline Configuration Standards**
- Architecture Frameworks (reference architecture document)
- Configuration Frameworks (hardening framework adoption doc, e.g. CIS Benchmarks, DISA STIGs)
- Infrastructure-as-Code (IaC) Templates
- Virtual Desktop Golden Image
- Virtual Machine Golden Images
- Container Golden Images
- Container Orchestration Secure Baseline
- BMC (Baseboard Management Controller) Hardening Baseline
- Cloud Storage Secure Baseline
- Cloud Database Secure Baseline
- On-Premises Storage Secure Baseline
- On-Premises Database Secure Baseline
- Cloud Platform Services Secure Baseline
- Secure Application Baseline
- OT/ICS Vendor Hardening Guide (adopted baseline)
- Compensating Control Baseline (OT/Legacy)
- Firmware Version and Patch-Level Baseline

**DI-4: Configuration Policy Orchestration**
- BYOD Posture Determination Record
- Device Compliance Policy — disk encryption, passcode complexity, OS/patch level, jailbreak/root status, required agents
- Service Restriction Policy — permitted/prohibited services, ports, protocols
- Compute Configuration Compliance Dashboard
- Storage Configuration Compliance Dashboard
- Platform/Application Configuration Compliance Dashboard
- Exception and Risk Acceptance Record

**DI-5: Endpoint Security**
- Application Allowlist
- Custom File Indicators (IOC set) — hashes, YARA rules, file attributes
- Custom Network Indicators (IOC set) — malicious IPs, domains, URLs, traffic signatures

---

### Network and Environment (NE)

**NE-1: Network Management and Segmentation**
- Firewall and Routing Configuration Baseline
- Network Device Hardening Baseline (per device class)
- Network Topology Design
- Subnet Allocation and Segmentation Plan
- Communication Requirements Map / Approved-Flow Baseline
- Micro-Segmentation Allow/Deny Ruleset
- Zone-and-Conduit Model (IT/OT)
- Security Level Target (SL-T) Assignments (IEC 62443-3-2)
- NAC Device Compliance/Posture Policy
- Wireless Access Policy

**NE-2: Network Boundary Security**
- Hub-and-Spoke Cloud Network Topology Design
- Firewall Policies and Filtering Rules
- WAF Rule Set / Policy Configuration
- API Protection Policy
- Incident Response Plan reference — remote-access session disconnect authority
- Unidirectional Gateway Boundary and Direction Map
- Diode Permitted Data Flow/Protocol List
- Transfer Audit Log (Cross Domain Solution)
- Allowed Function Code/Command Allow-List
- Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM) (in CMP)

**NE-3: Network Visibility**
- Network Security Posture Dashboard
- DNS Firewall Rule Set
- Secure DNS Deployment Standard/Guidelines
- OT/Legacy Segment Traffic Baseline Profile
- GNSS/PNT Signal Profile

*(Network and Environment relies heavily on the CMP and KMP as recording destinations for the baselines and key material above; see cross-cutting table.)*

---

### Application (AP)

**AP-6: Application Security Planning** (governing capability)
- **Application Security Plan (ASP)** (AP-6.1) — see cross-cutting table above. Consolidates the standards-type determinations below (Non-Functional Security Requirements Definition, Threat Modeling Methodology Standard, Secure Coding Standard, Approved Component and Paved-Road Template Catalog, License Acceptance Policy, Component Provenance Admissibility Criteria, Runtime Configuration Baseline, Risk Scoring Model Definition, RASP Detection and Blocking Policy, Vulnerability Disclosure Policy) into a single governing, AO-facing document, the same role the AMP plays for Identity and the CMP/VPMP play for Device and Infrastructure. Sensitive Path List (AP-2.18.1) is deliberately not consolidated here despite being AP-2's own standards-shaped-sounding artifact: it's `Control Type: Technical`, a pull-request detection mechanism rather than a policy document, the same reason AI-10 excludes AI-8.9's content filtering.

**AP-1: Planning, Requirements, and Design**
- Capability Gap Register
- Capability Roadmap
- Provisional Project/Intake Record
- Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire
- Control-to-Requirement Traceability Mapping
- Non-Functional Security Requirements Specification (ASVS-derived)
- Security Requirements Baseline
- Threat Modeling Methodology Standard (e.g. STRIDE/PASTA)
- Threat Model Repository
- Threat Model (per application/change)

**AP-2: Development and Continuous Integration**
- Secure Coding Standard
- Approved Component and Paved-Road Template Catalog
- SAST False-Positive Suppression Baseline
- License Acceptance Policy
- Component Provenance Admissibility Criteria
- External Runtime Service Dependency Inventory
- Adversarial/Red-Team Code Review Process Document
- High-Risk Change Identification Criteria
- SBOM (Software Bill of Materials)
- VEX (Vulnerability Exploitability eXchange) Statement
- Vendor SBOM
- Vendor VEX Statement
- Image Signature and Attestation
- Base Image Lineage Report
- IaC Misconfiguration Baseline
- Hardening Exception and Waiver Record
- Sensitive Path List
- Policy-as-Code Rule Set
- Build Provenance Attestation (SLSA)

**AP-3: Testing and Continuous Delivery**
- Live Data Use Approval Record
- ASD STIG Checklist Mapping

**AP-4: Certification to Field**
- Branch Protection Compliance Report
- Signed Release Manifest
- Approver and Reviewer Audit Log
- Runtime Security/Configuration Baseline
- Risk Scoring Model Definition
- Risk Acceptance/Exception Record (Threshold Override)
- Feature Flag Change Record
- Application Registration/Inventory Record

**AP-5: Operations and Continuous Monitoring**
- Architecture Risk Register
- STIG Finding Register
- Trusted Registry ConMon Report
- Registry Hygiene Report
- Deployment Inventory Report
- Unified Vulnerability Dashboard
- Runtime API Inventory
- Runtime Secrets Inventory
- RASP Detection and Blocking Policy
- Vulnerability Disclosure Policy
- Compliance Evidence Export Package (OSCAL)

---

### Artificial Intelligence (AI)

**AI-10: AI/ML Security Planning** (governing capability)
- **AI/ML Security Plan (AISP)** (AI-10.1) — see cross-cutting table above. Consolidates the standards-type determinations below (Approved AI Component Catalog, AI-Specific Threat Taxonomy, Robustness Acceptance Criteria and Testing Scope, OT-Adjacent AI Risk Assessment Gate, Misconfiguration Policy Baseline, Misuse/Abuse Case Scenario Definition, Model Release Risk Scoring Definition, Approved Optimization Technique Catalog, Model Disposal Policy) into a single governing, AO-facing document, the AI/ML-domain counterpart to Application's ASP. Distinct from the Governance domain's AI/ML Governance Posture Report (GV-4.4.4): the AISP documents secure-development *standards*, the posture report reports governance-process *state* (use-case tiers, review board backlog); the two share no source content. The OT-adjacent AI *prohibited-use-case policy* is a governance boundary and lives in the AI/ML Governance Charter instead — see that entry above.

**AI-1: Scoping, Requirements, and Design**
- Provisional Use-Case Record
- Self-Reported AI Risk and Data Profile Questionnaire
- Privacy Requirement Set (baseline)
- Differential Privacy/Anonymization Requirement Specification
- Model Architecture/Vendor Selection Criteria
- Model Risk Assessment
- Selection Justification Documentation
- Approved AI Component Catalog
- New Component Request Process (record/form)
- Model Source/Provenance Record
- Robustness Acceptance Criteria and Testing Scope
- AI-Specific Threat Taxonomy
- AI Threat Model
- Threat-Model-Finding Backlog Items
- OT-Adjacent AI Prohibited Use Case Policy
- OT-Adjacent AI Risk Assessment
- AI/OT Boundary Isolation Architecture (diagram/document)
- Human Authorization Gate Log

**AI-2: Data Engineering**
- Approved Training Data Source Registry
- Poisoned Sample Quarantine Record
- Approved Labeling Source/Pipeline Registry
- Dataset Snapshot (immutable, content-addressed)
- Dataset Lineage Record

**AI-3: Experimentation**
- Experiment/Run Record
- Signed/Hashed Reference Model Checkpoint

**AI-4: Development and Continuous Integration**
- Signed Training Pipeline Definitions (pipeline-as-code)
- Ruleset Tuning / Accepted-Finding Baseline
- Training Infrastructure Misconfiguration Policy Baseline
- Misuse/Abuse Case Scenario Document
- Signing Key Management Record (in KMP)
- Signed Training Artifacts (trained weights)
- AI-BOM (AI Bill of Materials)
- Training Job Audit Log
- Dependency Update/Patch Policy (in VPMP)

**AI-5: Validation and Continuous Delivery**
- Jailbreak Prompt Corpus
- Prompt Injection Test Suite
- Poisoning Susceptibility Curve / Detection-Floor Record
- Out-of-Distribution (OOD) Test Set
- Red Team Exercise Scope and Rules of Engagement (document)
- Red Team Finding Tracked Items
- **Model Card** — intended/out-of-scope uses, evaluation and robustness results, known limitations, data characteristics

**AI-6: Certification to Field**
- Consolidated Validation Report
- Validation Report Sign-Off / Gate Decision Record
- Model Card Sign-Off Record
- Red-Team Findings Sign-Off / Residual-Risk Record
- **Risk Acceptance and Approval Log**
- Model Release Risk Scoring Definition (documented gate criteria)
- Rollback Readiness Sign-Off Record
- AI/ML Model Registry / Authoritative Model Inventory Entry
- Model Inventory Record Enrichment (owner/criticality/classification fields)
- Approved Optimization Technique Catalog
- Optimization Event Registry Record

**AI-7: Continuous Training**
- Registered Feedback Submitter List

**AI-8: Model Serving**
- Third-Party Model API Data Governance Record
- Retrieval Corpus Access Control and Source Trust Boundary Definition
- System Prompt Inventory
- System Prompt Change Records
- Content/Harm Policy Category Definitions
- Model Watermark Release Register
- Signed Offline Model Package

**AI-9: Operations and Continuous Monitoring**
- Model Health/Performance Dashboard
- Canary Prompt Suite
- Registry Retention Policy Compliance Report
- Model Disposal Policy
- Per-Model Disposal Asset Inventory
- Model Decommissioning Completion Record

---

### Data (DA)

**DA-1 (governance) / DA-3 (crypto): Data Management and Key Management Planning** (governing capabilities)
- **Data Management Plan (DMP)** — see cross-cutting table above
- **Key Management Plan (KMP)** — see cross-cutting table above

**DA-1: Data Awareness and Classification**
- Classification Labels / Classification Inventory
- Attribute and Policy Schema (ABAC, in DMP)
- Data Source/Origin Register
- Provenance Ledger / Provenance Metadata Record
- DLP Policy/Rule Set (in DMP)
- Data Security Posture Dashboard
- DRM Policy Classification Mapping (in DMP)
- Media Protection Policy and Procedures
- Media Marking and Labeling Procedures
- Removable Media Handling and Transport Controls (procedure)
- Media Sanitization and Destruction Procedures
- Media Downgrading Procedures
- Data Retention and Disposition Schedule (in DMP)

**DA-2: Data Encryption**
- Classification-Label-to-Encryption-Policy Mapping (in DMP)
- Minimum TLS Version/Cipher Suite Policy (in KMP)
- TLS Certificates (data-service)
- File Transfer Audit Log
- Customer-Managed-Key Adoption Decision/Requirements (in KMP)
- Data Classification-to-Key-Ownership-Tier Mapping

**DA-3: Cryptographic Management**
- FIPS 140-Validated Module Inventory
- Approved Cryptographic Algorithm/Protocol Baseline (in KMP)
- Cryptographic Inventory for PQC Migration
- CNSA 2.0 Algorithm Transition Plan (in KMP)
- Crypto-Agility Design Requirements
- Vault Service Tier Selection (record, in KMP)
- Key Escrow and Recovery Procedures (in KMP)
- Key Hierarchy and BYOK Path (in KMP)
- Key Access Monitoring Log
- Certificate Profiles and Issuance Policy (in KMP)
- Certificate Inventory and Dashboard
- Revocation Procedures (in KMP)
- Secrets Vault Access Policy (in KMP)

---

## Operate Pillar

### Detection (DE)

**DE-1: Intelligent Detection Systems**
- Detection Coverage Assessment
- Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard
- Custom XDR/Platform-Native Detection Rule Set
- Detection-Rule-as-Code Repository
- Indicator of Compromise (IOC) Feed
- Hunt Hypothesis Backlog
- Hunt Execution Record
- Planted Token/Honeytoken Inventory
- Behavioral Baseline Profile (UEBA)
- Identity Security Posture Score
- Anomaly Alert Triage and Escalation Workflow (in IRP)

**DE-2: Comprehensive Logging**
- Structured Application Log Schema

**DE-3: SIEM Platform**
- SIEM Operational Dashboards
- Tiered Storage Boundary Determination (in CMP)
- Long-Term/Archive Retention Period Determination (in CMP)
- Security Alert and Detection Data Retention/Archival Policy (in CMP)

---

### Response (RS)

**RS-4: Incident Response Planning** (governing capability)
- **Incident Response Plan (IRP)** — see cross-cutting table above

**RS-1: Incident Preparation**
- Cloud Platform-Native Incident Response Runbooks
- AI/ML Incident Runbooks
- Incident Response Team Structure Record (in IRP)
- Response Capability Resourcing and Management Support Record (in IRP)
- Role-Specific Incident Response Training Curriculum
- AI Incident Escalation Path / Model Owner Accountability Record (in IRP)
- Tabletop Exercise Scenario Packets
- Exercise Findings and Plan Update Tracking Log
- Security Contact Records
- Regulatory/AO Incident Reporting Workflow and Timelines Document (in IRP)
- Report Template(s) (in IRP)
- External Stakeholder and Authority Notification Procedures (in IRP)
- Cross-Organization Correlation and Incident Information Sharing Procedure (in IRP)

**RS-2: Incident Detection, Analysis, and Investigation**
- Incident Record/Ticket
- Preserved Investigative Queries and Result Sets
- Event Timeline / Entity Relationship Views
- Evidence Store / Immutable Evidence Repository
- Evidence Custody Record (Chain of Custody)
- Evidence Retention Terms and Legal-Hold Trigger Criteria (in IRP)
- Forensic Analysis Findings
- Business Impact Classification Scheme (in IRP)
- Severity Scoring Model (in IRP)
- AI Incident Type Taxonomy and Severity Mapping (in IRP)
- Incident Response Metrics Dashboard (MTTD/MTTR)
- Incident Response Metrics Definition Record (in IRP)

**RS-3: Incident Containment, Recovery, and Lessons Learned**
- SOAR Playbooks
- OT/Safety-Critical Asset Containment-Action Risk Classification (in IRP)
- Human Approval Workflow Routing and Fallback Procedure (in IRP)
- Pre-Approved Manual Containment Runbook
- Automated Response Action Classification and Approval Workflow (in IRP)
- Spillage Reporting and Authority Notification Procedure (in IRP)
- Sanitization Verification Record
- Lessons-Learned Improvement Tracking Log
- Lessons Learned Review Framework (in IRP)

---

### Recovery (RC)

**RC-4: Contingency Planning** (governing capability)
- **Contingency Plan (CP)** — see cross-cutting table above
- Contingency Roster and Contact Information (in CP)
- Contingency Information Sharing and Disclosure Procedures (in CP)

**RC-1: Backup Automation and Coverage**
- Backup Coverage Baseline (in CP)
- Backup Coverage Gap Analysis
- OT Asset Firmware and Configuration Version Archive
- OT Backup Restoration Coordination Agreement
- Backup Policy Definition/Scope-Retention Standard (in CP)
- Backup/DR Posture Dashboard
- Backup Policy/Retention Compliance Report

**RC-2: Backup Data Protection**
- Backup Immutability/Retention-Lock Configuration (in CP)
- Backup Geographic Redundancy Configuration (in CP)
- Destructive Backup Operation Request Record

**RC-3: Recovery Readiness**
- RTO/RPO Determination per Criticality Tier (in CP)
- Recovery Testing Strategy (in CP)
- DR Exercise Findings Log
- Alternate Processing/Work Site Agreement (in CP)
- Alternate Telecommunications Service Agreement (in CP)
- Manual Operational Procedure Documentation (in CP)
- Fallback Trigger Criteria and Activation Authority Document (in CP)

---

## Manage Pillar

### Governance (GV)

**GV-5: Authorization Management** (governing capability — the authorization-package chain)
- **Security Architecture and Design Document (SADD)**
- **Security Implementation Plan**
- **System Security Plan (SSP)**
- Categorization and Control Selection Document (CCSD)
- System Interconnection Agreements (ISA/MOU/MOA)
- **Authorization to Operate (ATO) Package**
- **Security Controls Traceability Matrix (SCTM)**
- **Security Impact Analysis (SIA) Records**
- Risk-Based Reauthorization Trigger Criteria
- Periodic Authorization Status Report
- Interim Authorization to Test (IATT) Decision
- Package Accuracy Attestation
- Provider Authorization Records and Customer Responsibility Matrices
- Reciprocity and Joint Authorization Terms

**GV-1: Security Governance Structure**
- Security Policy Framework (tiered policy/standard/procedure hierarchy)
- Policy-to-Control Mapping
- Policy Taxonomy and Scope/Applicability Statements
- Responsibility Matrix (RACI)
- ISSO/ISSM Appointment Letters
- Appointment Letter Register
- Governance and Steering Committee Charter
- Governance Decision/Action Item Log
- Security Program Metrics/Posture Dashboard (Leadership Reporting) — aggregates the risk register, POA&M, compliance status, and the Governance domain's own AI/ML Governance Posture Report, alongside the Operate pillar's detection/response feeds
- Configuration Control Board (CCB) Charter
- Board Decision and Escalation Log
- Zero Trust Maturity Assessment (report)
- Zero Trust Roadmap

**GV-2: Policy and Awareness**
- Policy Repository (version-controlled)
- Policy-as-Code (machine-enforceable policy)
- Policy Exception Register
- Exception Trend Report
- Training Completion Records
- Rules of Behavior and Acceptable Use Policy
- User Acknowledgment Record

**GV-3: Third-Party and Supply Chain Governance**
- **Supply Chain Risk Management Plan (SCRM)** — see cross-cutting table above
- SCRM Team and Roles (in SCRM)
- Vendor Security Questionnaire/Assessment Process (in SCRM)
- Vendor Risk Tiering Criteria (in SCRM)
- Vendor Assessment Findings Register
- Standard Security Clause Library (in SCRM)
- Supply Chain Risk Assessment Methodology (in SCRM)
- Software/Hardware Supply Chain Risk Assessment (report)
- Critical Component/Vendor Dependency Mapping Methodology (in SCRM)
- Critical Component/Vendor Dependency Map
- Supply Chain Risk Finding Register
- Trusted Supplier and Authorized Reseller Sourcing Requirements (in SCRM)
- Counterfeit and Tamper Detection Indicator Set (in SCRM)
- Firmware Sourcing-and-Verification Requirement (in SCRM)
- Firmware Provenance Record *(recorded in Device and Infrastructure's device inventory, not SCRM — see the SCRM outline's misattribution finding)*
- Component Disposal and Sanitization Policy (in SCRM)
- Component Disposal and Sanitization Verification (record)
- Third-Party Application Registry (in SCRM appendix)

**GV-4: AI/ML Governance**
- AI/ML Use Case Inventory *(in AI/ML Governance Charter — intake methodology narrative; populated register to appendix)*
- Risk Tiering Methodology and Criteria (document) *(in AI/ML Governance Charter)*
- AI Program Architecture and Trust Zone Map *(in AI/ML Governance Charter)*
- MITRE ATLAS Program-Level Threat Ranking (report) *(in AI/ML Governance Charter — ranking approach narrative; completed output to appendix)*
- Responsible AI Policy *(in AI/ML Governance Charter)*
- Principle-to-Control Mapping (AI) *(in AI/ML Governance Charter)*
- AI/ML Governance Review Board Charter *(in AI/ML Governance Charter)*
- Review Board Decision/Condition Tracking Record *(in AI/ML Governance Charter appendix)*
- **AI/ML Governance Posture Report** (GV-4.4.4) — a maintained markdown record in the program's security repository, exported to PDF on a committed cadence and delivered to the AO; rolls up the AI/ML Use Case Inventory's tier counts, the Review Board's decision backlog and condition-closure status, open AI/ML Vendor/Model Risk Assessment findings, open AI/ML Regulatory Mapping gaps, and a unified per-model inventory spanning both self-hosted and vendor-hosted models into a single program-level AI/ML governance view. Feeds GV-1.4.4's Security Program Metrics/Posture Dashboard as its AI/ML slice, alongside the Risk domain's Enterprise Risk Posture Dashboard and the Compliance domain's Compliance Posture Dashboard. *(This same document's own periodically-refreshed closing section — see the AI/ML Governance Charter outline.)*
- AI/ML Regulatory/Framework Requirement Map and Gap Analysis *(in AI/ML Governance Charter — narrative determination and named gaps only; row-level crosswalk joins Compliance's Regulatory Compliance Mapping register)*
- Control-to-Requirement Traceability Record (AI) *(in AI/ML Governance Charter appendix as a pointer note only — the record itself lives in the program's OSCAL/SSP tooling, reconciled against the SCTM)*
- Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow *(in AI/ML Governance Charter — new inventory item, previously missing entirely)*
- Third-Party Model Registry *(in AI/ML Governance Charter Posture Report — new activity, GV-4.6.3, closing the CM-8 gap for vendor-hosted/supplier-delivered models)*
- AI/ML Vendor/Model Risk Escalation and Remediation Register *(in AI/ML Governance Charter appendix)*

---

### Risk (RK)

**RK-1: Risk Assessment and Treatment** (governing capability)
- Risk Assessment Methodology *(in Risk Management Program Charter)*
- Risk Appetite and Tolerance Statement *(in Risk Management Program Charter)*
- Tolerance-to-Acceptance-Authority Tier Table *(in Risk Management Program Charter appendix — rationale narrative stays in the body)*
- **Risk Register** — see cross-cutting table above
- Enterprise Risk Posture Dashboard
- **Security Assessment Plan** — see cross-cutting table above
- **Security Assessment Report (SAR)** — see cross-cutting table above
- **Risk Assessment Report (RAR)** — see cross-cutting table above
- **Plan of Action and Milestones (POA&M)** — see cross-cutting table above
- Emerging Technology Watch List

**RK-2: Threat Intelligence**
- Threat Intelligence Program Charter *(in Risk Management Program Charter)*
- Threat Landscape Monitoring Methodology *(in Risk Management Program Charter — new item; watch/reporting approach, distinct from the register and completed reports below)*
- Threat Actor/Campaign Tracking Register *(in Risk Management Program Charter appendix — re-parented here under Threat Landscape Monitoring, its actual owning outcome, not the Threat Intelligence Program Charter)*
- Threat Landscape Assessment Report *(in Risk Management Program Charter appendix — completed reports; reporting methodology and cadence stay in the body)*

**RK-3: Enterprise Risk Prioritization**
- Enterprise Remediation Ranking Model *(in Risk Management Program Charter)*
- Business Impact Analysis (BIA) *(in Risk Management Program Charter — methodology and tiering stay in the body; per-process execution results point to the shared Response-domain asset register)*

---

### Compliance (CO)

**CO-1: Regulatory and Framework Compliance**
- Regulatory/Framework Requirement Inventory (in Compliance Program Plan)
- Regulatory Landscape Monitoring Process (in Compliance Program Plan)
- Requirement-to-Control Mapping and Gap Analysis Methodology (in Compliance Program Plan)
- Requirement-to-Control Mapping / Gap Analysis Register (in Compliance Program Plan appendix)
- Compliance Status Store
- Program Evidence Repository
- Compliance Posture Dashboard

**CO-2: Continuous Monitoring Program** (governing capability)
- **Continuous Monitoring Plan (ConMon)** — see cross-cutting table above
- Control Assessment Calendar Methodology and Assessor Assignment/Independence Criteria (in Compliance Program Plan)
- Control Assessment Calendar/Cadence, dated schedule (in Compliance Program Plan appendix)
- Assessment Completion Tracking (in Compliance Program Plan appendix — surfaces via Compliance Posture Dashboard)
- Annual Security Review Scope and Methodology Definition (in Compliance Program Plan)
- Annual Security Review Determination Record (in Compliance Program Plan appendix)

**CO-3: Audit Management**
- Internal Audit Charter and Schedule Methodology (in Compliance Program Plan)
- Audit Schedule/Cadence, dated schedule (in Compliance Program Plan appendix)
- Audit Findings Tracking (in Compliance Program Plan appendix — surfaces via Compliance Posture Dashboard)
- External Audit Intake and Evidence-Packaging Coordination (in Compliance Program Plan)
- External Audit Intake Record (in Compliance Program Plan appendix)
- External Audit Response Package, furnished evidence set (in Compliance Program Plan appendix)
- External Audit Findings Tracking (in Compliance Program Plan appendix)

**CO-4: Privacy Compliance**
- **Privacy Program Charter and Policy** — see cross-cutting table above
- Privacy Roles and Data Steward Assignments (in Privacy Program Charter and Policy)
- PII Accuracy and Correction Request Handling Process (in Privacy Program Charter and Policy)
- Personally Identifiable Information (PII) System/Collection Inventory (in Privacy Program Charter and Policy appendix)
- PII Accuracy and Correction Request Records
- PIA Trigger Criteria and Intake Process (document)
- **Privacy Impact Assessment (PIA)** — see cross-cutting table above

---

## Notes

- **Recurring artifacts.** A handful of artifacts recur by name across multiple domains because they are genuinely shared: the SBOM/VEX pair appears in both first-party (Application, AP-2.11) and vendor-supplied (Application, AP-2.12) form; the Model Registry is written by AI-6.7 and read/updated by AI-9.6 through AI-9.8; the Risk Scoring Model pattern appears independently in both Application (AP-4.5) and AI (AI-6.5) since each domain scores its own release candidates.
- **What was excluded.** Continuous telemetry/log streams with no discrete maintained document (control-plane logs, flow logs, DNS query logs, host logs) were excluded as collection outputs rather than artifacts. Purely procedural or enforcement-only activities with no named deliverable (e.g., rate-limiting enforcement, egress allow-listing, encryption-at-rest enforcement) were excluded per the same test.
- **Scale.** This inventory spans roughly 261 distinct artifacts (excluding the 24 cross-cutting governing plans/packages counted once each), drawn from all twelve domain files across the framework's three pillars.
- **Added since initial compilation.** One new distinct artifact and two new governing plans were added to the framework itself after the initial inventory pass, each closing a gap found by comparing sibling domains against each other:
    - The **AI/ML Governance Posture Report** (GV-4.4.4, in `framework/11-saber-governance.md`) closes a gap where the Risk and Compliance domains each had a program-level posture-rollup artifact feeding the leadership dashboard, but AI/ML Governance had only granular, per-use-case/per-decision registers with nothing aggregating them. It is a living markdown record maintained in the program's security repository, exported to PDF on a committed cadence for delivery to the AO.
    - The **Application Security Plan (ASP)** (AP-6, a new capability in `framework/05-saber-application.md`) closes a gap where Identity (AMP), Device and Infrastructure (CMP/VPMP), and Data (DMP/KMP) each had a consolidating plan-type deliverable for their domain's scattered standards and policy determinations, but Application had none — its 10 standards-type artifacts (secure coding standard, approved component catalog, threat modeling methodology, etc.) had no single AO-facing document consolidating them before this addition; they were already individually counted in this inventory, so consolidating them under ASP does not itself add to the distinct-artifact count above, only to the governing-plans count. Rolling them into the System Security Plan was considered and rejected: the SSP is per-system, while these are program-wide engineering standards, and folding them in would fragment a single source of truth the same way the AMP/CMP/DMP family exists to prevent.
    - The **AI/ML Security Plan (AISP)** (AI-10, a new capability in `framework/06-saber-artificial-intelligence.md`) closes the same kind of gap for the Artificial Intelligence domain, consolidating 9 of its own scattered standards-type determinations (ML threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse/abuse scenarios, disposal policy, etc.) the same way ASP does for Application's 10; AI had no consolidating plan of its own, only narrow ties into the VPMP (patch clock) and KMP (signing keys). Its SA-15 (partial) claim was checked against the domain's existing, heavily-distributed SA-15 citations before being narrowed to the one clause (periodic review of the complete process as one package) nothing else already held, disjoint by population from the ASP's equivalent claim.
