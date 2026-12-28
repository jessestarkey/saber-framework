# SABER Artifact Inventory

This inventory lists every concrete artifact that the SABER's twelve focus area files (`framework/02-saber-identity.md` through `framework/13-saber-compliance.md`) tell an outcome or activity to create, maintain, produce, or document. An artifact here means a tangible deliverable, such as a named plan, record, register, report, dashboard, matrix, package, log, playbook, runbook, policy, procedure, baseline, or catalog.

It is **not part of the rendered SABER book**, so `_quarto.yml` does not list it as a chapter. It is author-facing. It gives a PMO ISSE, or anyone scoping a Security Implementation Plan or issue-tracker backlog from the SABER, one flat list of what has to be built and maintained, without reading all of the focus area text.

**Method:** each focus area file was read in full, and every outcome and activity was checked for a named, concrete deliverable. Activities that only perform a procedure or enforce a setting, such as "encrypt data at rest" or "rate-limit login attempts," are excluded. Many outcomes record their determinations into one governing plan, namely the AMP, CMP, VPMP, KMP, DMP, IRP, and CP, or into the authorization package chain that runs from the SADD through the Security Implementation Plan, SSP, and SCTM to the ATO Package. Those plans get one entry in their own section below rather than a repeat at every outcome. Each determination that feeds a plan is still listed under its owning focus area, since it is a distinct item, such as "Password Security Requirements, recorded in the AMP."

---

## Consolidated Document List (SCA/AO-Facing)

This is the trimmed list. It keeps **plans, policies, charters, formal reports and assessments, letters, agreements, and the inventories, registers, and catalogs that record what the program actually has**, meaning the things an SCA or AO reads as one coherent document, whether narrative or tabular. It excludes three kinds of output that are operational or telemetry rather than authored documentation. These are **dashboards**, which are live views, **logs and per-transaction records**, which are event streams, and **machine-generated technical artifacts**, such as SBOMs, signed manifests, hashes, and rule sets.

**Two rules produced this list, and they work differently:**
1. **Artifacts named by the RMF or JSIG always stay separate.** The SADD, Security Implementation Plan, SSP, SCTM, SIA Records, ATO Package, CCSD, ISAs, Security Assessment Plan, SAR, RAR, POA&M, Risk Register, PIA, and Periodic Authorization Status Report are each an artifact an assessor or AO expects to see by that name, so merging any of them would break those expectations. The plans paired with a `-1` control (AMP, CMP, VPMP, KMP, DMP, and the Media Protection Policy) and the focus area plans the SABER adds (ASP, AISP, IRP, CP, and SCRM) already consolidate real work and also stay as they are. So does the Privacy Program Charter and Policy. It rests on `PT-1`, `PM-18`, `PM-19`, `PM-5(1)`, and `AT-3(5)`, all claimed in full, with `PM-22` in part, which is the same pattern of a control that names a plan.
2. **Everything else follows the SABER's own outcome breakdown, not an RMF naming requirement.** Dozens of charters, policies, methodologies, and reports exist as separate outcomes because that is how the framework tracks distinct NIST control citations, not because practice requires separate physical documents. Four groups of them are bundled below into **proposed compendiums**, each grouped by the audience that reads it rather than by the control it satisfies, in the same way the AMP bundles about 15 unrelated determinations into one file. They are marked *(proposed compendium)* because the title is not one the SABER uses. The framework still describes each ingredient as its own outcome, so a compendium is a document-management choice, not a framework change.

Each inventory, register, or catalog is rolled up under the plan or compendium it fits best, shown on an **Includes:** line, rather than given its own entry. A few items have no governing plan in their focus area to roll into, such as Detection's Honeytoken Inventory, so they keep their own line. The unfiltered inventory further down still lists everything this list rolls up or excludes.

**A few items below are produced per instance rather than once.** The Model Card, the AI Threat Model, the Threat Model, and the entries in the AI/ML Model Registry are produced for each model, or for each application or change. Everything else on the list is a single program-level document.

### Identity (ID)
- **Account Management Plan (AMP)**
    - *Includes:* Identity Assurance Level (IAL) Determination Criteria, Status Taxonomy and Marking Convention, Re-Proofing Trigger Conditions, Tier 0/Local Administrator Credential Rotation Cadences, Entitlement Catalog, Dormant Account Inactivity Threshold and Detection Cadence, Access Review Scope and Objectives Record, Approved Authenticator Types and Permitted Use Record, Assurance-Level-to-Resource-Sensitivity Mapping, Fallback/Step-Up Authenticator Policy, Password Security Requirements, OT/Legacy Authentication Compensating Controls Document, PIV-Denied and Degraded-Connectivity Fallback Procedures, SSO Federation Plan, Default Permissions Baseline, Non-Privileged Role Catalog / GBAC Baseline, Adaptive Risk-Based Access Policy, Session Risk Scoring Inputs/Thresholds Record, Session and Token Lifetime Policy, Service Account Provisioning Process Record, Agent Identity Registration Process, Agent Session Duration and Boundary-Approach Thresholds, Client Application Certificate Trust Configuration, Developer Workflow for Secrets, Secret Rotation Cadence Record, Constrained-Device Certificate Lifecycle Record, OT Credential Rotation Schedule, Privileged Role Catalog / GBAC Baseline, Administrative Tier Model and Tier Assignments, Time-Bound Role Eligibility and Duration Policy, Maintenance Window Schedule, Window Extension and Escalation Process Document, Emergency Access Test Cadence Record, Vendor Support Access Policy, External Certificate Authority / Cross-Certification Trust List, Logon Attempt Limits and Lockout Thresholds, Device Lock Inactivity Period, Concurrent Session Limits, Two-Person Integrity Designated Actions List, Identifier Reuse Period, Separation of Duties Conflict List, Remote Privileged Access Needs and Rationale

### Device and Infrastructure (DI)
- **Configuration Management Plan (CMP)** *(shared with Network and Environment and Detection, see below)*
    - *Includes:* Secure-by-Default Provisioning Baseline, Provisioning Approval Workflow, Change Approval Workflow, Change Risk Assessment Criteria and Results, Emergency Change Criteria and After-Action Review Requirement, Secure Decommissioning Procedures, Orphaned Resource Findings/Disposition Record, End-of-Life/End-of-Support Refresh Justification Record, Adopted Hardening Framework and Tailoring Record, OT/ICS Vendor Hardening Guide Adoption, Compensating Control Baseline (Non-Hardenable OT/Legacy Devices), Firmware Version and Patch-Level Baseline, BYOD Posture Determination Record, Device Compliance Policy, Compliance Remediation Actions and Enforcement Thresholds, Service Restriction Policy, Service Restriction Policy Scope and Enforcement Points, Unapproved Service Severity Thresholds and Disposition Workflow, Permitted Device Classes and Exception Process, Application Allowlist and Exception Process, Host Firewall Rule Baseline, EDR Block-Mode Policy Scope and Exclusions, Automated-Response Scope and Approval Boundaries, Device Isolation Scope and Release Criteria, IT Maintenance Procedures
- **Vulnerability and Patch Management Plan (VPMP)** *(shared with Artificial Intelligence and Application, see below)*
    - *Includes:* Patch/Vulnerability Remediation SLA Policy, Risk-Based Prioritization Criteria, Patch Staged-Rollout and Rollback Plan, OT/ICS Patch Vendor-Validation and Window Coordination Record, Exception and Risk Acceptance Workflow, IAVM/Security Directive Intake and Compliance Tracking Procedure

### Network and Environment (NE)
- **Configuration Management Plan (CMP)** *(shared with Device and Infrastructure and Detection. Network and Environment has no plan of its own, so its architecture, segmentation, and access control determinations record into this one.)*
    - *Includes:* Network Resource Configuration Governance Process, Firewall Ruleset and Routing Configuration Baseline, Network Device Hardening Baseline, IPv6/Dual-Stack Disposition Record, Subnet Allocation and Segmentation Plan, Communication Requirements Mapping / Approved-Flow Baseline, Zone-and-Conduit Model, NAC Device Compliance/Posture Policy, Wireless Access Policy, Hub-and-Spoke Cloud Network Topology Design, Firewall Policies and Filtering Rules, WAF Rule Set / Policy Configuration, API Protection Policy, JIT Port/Service Eligibility and Approval Criteria, Split-Tunneling Exception Safeguards Record, Unidirectional Gateway Boundary and Direction Map, Allowed Data Flow/Protocol Definition (Diode), Inspection Point Fail-Open/Fail-Closed Disposition Record, Allowed Function Code/Command Allow-List, DPI Tuning Decision Record, Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM), IDPS Alert-to-Deny Promotion Record, IDPS Signature Tuning Decision Record, DNS Resolution Architecture Design, Secure DNS Deployment Standard, Isolated-Enclave DNS Resolution Architecture, DNS Threat-Protection Exception Record, DMARC Enforcement Progression Record, Passive-Monitoring Tuning Decision and Sensitivity Record

### Application (AP)
- **Application Security Plan (ASP)**
    - *Includes:* Intake Form Required Fields, Data Sensitivity/Exposure/Regulatory Scope Questionnaire, Non-Functional Security Requirements, Threat Modeling Methodology, Secure Coding Standard, Approved Component and Paved-Road Template Catalog, License Acceptance Policy, Component Provenance Admissibility Criteria, Adversarial Code Review Process, High-Risk Change Identification Criteria, Runtime Configuration Baseline, Release Risk Scoring Model, RASP Detection and Blocking Policy, Vulnerability Disclosure Policy, Registry Retention Window and Minimum Rollback Depth
- **Threat Model** *(per application/change)*
- **Vulnerability and Patch Management Plan (VPMP)** *(shared with Device and Infrastructure and Artificial Intelligence, see above. The application dependency patch timeframe policy records into that plan rather than a separate Application plan.)*
    - *Includes:* Application Dependency Patch Timeframe Policy

### Artificial Intelligence (AI)
- **AI/ML Security Plan (AISP)**
    - *Includes:* Intake Form Required Fields, AI Risk and Data Profile Questionnaire, Privacy Requirements (Data Classification/Regulatory Scope), Differential Privacy/Anonymization Requirements, Model Architecture/Vendor Selection Criteria, AI Component Vetting Criteria and Catalog, New Component Request Process, Robustness Requirements (Threat Model/Use Case Criticality), Robustness Acceptance Criteria and Testing Scope, AI-Specific Threat Taxonomy, OT-Adjacent AI Risk Assessment Gate, AI/OT Boundary Isolation Architecture, Misconfiguration Policy Baseline, Misuse/Abuse Case Scenarios, Third-Party Model API Data Governance, Risk Scoring Model, Approved Optimization Technique Catalog, Model Disposal Policy and Vendor Coordination Requirements
- **Model Card** *(per model)*
- **AI Threat Model** *(per model)*
- **Risk Acceptance and Approval Log**
- **AI/ML Model Registry / Authoritative Model Inventory** *(one entry per model, written under `AI-6.7.1` and `AI-6.7.2` into the program's one authoritative inventory (`DI-1.1.1`). It is opened when a use case first needs the model and completed at the certification gate with lineage and enrichment fields. It differs from the AISP's program-wide standards and from the AI/ML Use Case Inventory in the AI/ML Governance Charter.)*
- **Vulnerability and Patch Management Plan (VPMP)** *(shared with Device and Infrastructure and Application, see above. The AI/ML dependency patch timeframe policy records into that plan rather than a separate Artificial Intelligence plan.)*
    - *Includes:* AI/ML Dependency Patch Timeframe Policy

### Data (DA)
- **Data Management Plan (DMP)**
    - *Includes:* Attribute and Policy Schema, Provenance Verification Block/Flag Decision Criteria, Anomalous Query/Access Pattern Alert Thresholds, DLP Rule Set and Exception Process, Insider Risk Behavioral Monitoring Scope, DRM Policy Classification Mapping, De-Identification Technique-to-Classification Mapping and Utility Floor, Data Retention and Disposition Schedule, Data Minimization Requirements, Classification-to-Encryption-Policy Mapping
- **Key Management Plan (KMP)**
    - *Includes:* TLS Version/Cipher Suite Enforcement Policy, Customer-Managed-Key Adoption Decision and Requirements, Approved Cryptographic Algorithm/Protocol Baseline, Cryptographic Inventory and PQC Mitigations, CNSA 2.0 Algorithm Transition Plan, Crypto-Agility Design Requirements, Vault Service Tier Selection, Automated Key Rotation Cadences, Key Hierarchy and BYOK Path, Key Escrow and Recovery Procedures, Key Compromise Response and Destruction Procedures, Backup Key Rotation and Escrow Arrangement, Remote-Access Credential Management Record, Image Signing Key Arrangement, Signing Key Management Record, Certificate Profiles and Issuance Policy, Certificate Revocation Procedures, Secrets Vault Access Policy, NSA-Approved Cryptography (Type 1/CSfC) Use Record
- **Media Protection Policy and Procedures**

### Detection (DE)
- **Configuration Management Plan (CMP)** *(shared with Device and Infrastructure and Network and Environment, see above. Detection has no plan of its own, so its record retention and logging configuration determinations record into this one.)*
    - *Includes:* Tiered Storage Boundary Determination, Long-Term/Archive Retention Period Determination, Security Alert and Detection Data Retention/Archival Policy, Alert Suppression and Tuning Record, IOC Confidence Tiers and Aging Rules, Behavioral Risk Scoring Thresholds, Unlogged Identity Change Classes, Identity Log Retention Period, Data Plane and Database Audit Scope, Script-Block Logging Scope, WAF Payload Capture Bound, Network Flow Log Scope, OT/Legacy Telemetry Scope, Log Administration Duty Separation, Audit Storage Full Behavior (Overwrite or Halt), Time Drift Tolerance
- **Planted Token/Honeytoken Inventory** *(no governing plan in this focus area)*
- **User Activity Monitoring Policy** *(no governing plan in this focus area)*

### Response (RS)
- **Incident Response Plan (IRP)**
    - *Includes:* Incident Response Team Structure and Authorities Record, Response Capability Resourcing and Management Support Record, AI Incident Escalation Path and Model Owner Accountability Record, Business Impact Classification Scheme, Severity Scoring Model, AI Incident Type Taxonomy and Severity Mapping, Incident Response Metrics Definition Record, Regulatory/AO Incident Reporting Workflow and Timelines Document, Report Template(s), External Stakeholder and Authority Notification Procedures, Cross-Organization Correlation and Incident Information Sharing Procedure, Evidence Retention Terms and Legal-Hold Trigger Criteria, OT/Safety-Critical Asset Containment-Action Risk Classification, Human Approval Workflow Routing and Fallback Procedure, Automated Response Action Classification and Approval Workflow, Spillage Reporting and Authority Notification Procedure, Lessons Learned Review Framework, Security Contact Records, Cyber Defense Service Provider Agreement and Responsibility Division, Alert Triage and Disposition Procedure, PII Breach Response Procedures

### Recovery (RC)
- **Contingency Plan (CP)**
    - *Includes:* Contingency Roster and Contact Information, Contingency Information Sharing and Disclosure Procedures, Recovery Objectives and Restoration Priorities (RTO/RPO), Backup Coverage Baseline, Backup Policy and Retention Standard, Backup Immutability/Retention-Lock Configuration, Backup Geographic Redundancy Configuration, Recovery Testing Strategy, Manual Operational Procedures, Fallback Trigger Criteria and Activation Authority, Alternate Processing/Work Site Agreement, Alternate Telecommunications Service Agreement, No-Return-to-Primary-Site Circumstances

### Governance (GV)
- **Security Architecture and Design Document (SADD)**
- **Security Implementation Plan**
- **System Security Plan (SSP)**
- **Categorization and Control Selection Document (CCSD)**
    - *Includes:* Authorization Boundary Definition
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
    - *Includes:* Security Policy Framework (+ Policy-to-Control Mapping, Policy Taxonomy and Scope/Applicability Statements, Policy Drafting/Review/Retirement Workflow), Governance Roles and Responsibilities (+ Responsibility Matrix (RACI), ISSO/ISSM Appointment Letters and Register, Cyber Workforce Role Coding and Qualification Record), Governance and Steering Committee Charter, Configuration Control Board (CCB) Charter, Policy Exception Approval Workflow, Zero Trust Maturity Assessment and Roadmap, Rules of Behavior and Acceptable Use Policy
- **Supply Chain Risk Management Plan (SCRM)**
    - *Includes:* SCRM Team and Roles, Vendor Security Questionnaire/Assessment Process, Vendor Risk Tiering Criteria, Standard Security Clause Library, Supply Chain Risk Assessment Methodology, Critical Component/Vendor Dependency Mapping Methodology, Trusted Supplier and Authorized Reseller Sourcing Requirements, Counterfeit and Tamper Detection Indicator Set, Firmware Sourcing-and-Verification Requirement, Component Disposal and Sanitization Policy, Third-Party Application Registry, CUI Protection Requirements for External Systems
- **AI/ML Governance Charter** *(proposed compendium. The Posture Report is this document's closing section, refreshed periodically, rather than a separate file.)*
    - *Includes:* AI/ML Use Case Inventory Intake Process (+ Risk Tiering Methodology and Criteria), AI Program Architecture and Trust Zone Mapping (+ MITRE ATLAS Threat Ranking Approach), Responsible AI Policy (+ Principle-to-Control Mapping (AI)), AI/ML Governance Review Board Charter (+ OT-Adjacent AI Prohibited Use Case Policy, its standing rejection criterion), AI/ML Regulatory/Framework Requirement Mapping (narrative determination and named gaps), Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow, AI/ML Governance Posture Report (closing section, including the unified self-hosted/third-party per-model inventory)

### Risk (RK)
- **Risk Management Program Charter** *(proposed compendium, named to avoid confusion with NIST's Risk Management Framework, the process the SABER feeds)*
    - *Includes:* Risk Assessment Methodology, Risk Appetite and Tolerance Statement (+ Tolerance-to-Acceptance-Authority Tier Table), Threat Intelligence Program Charter, Threat Landscape Monitoring Methodology (+ Threat Actor/Campaign Tracking Register, Threat Landscape Assessment Reports), Enterprise Remediation Ranking Model, Business Impact Analysis (BIA) Methodology and Impact Ratings
- **Risk Register**
    - *Includes:* Emerging Technology Watch List
- **Security Assessment Plan**
- **Security Assessment Report (SAR)**
- **Risk Assessment Report (RAR)**
- **Plan of Action and Milestones (POA&M)**

### Compliance (CO)
- **Continuous Monitoring Plan (ConMon)**
- **Compliance Program Plan** *(proposed compendium)*
    - *Includes:* Regulatory/Framework Requirement Inventory (+ Requirement-to-Control Mapping and Gap Analysis Methodology, Regulatory Landscape Monitoring Process), Control Assessment Calendar Methodology and Assessor Assignment/Independence Criteria, Security Control Assessment Scope and Methodology, Internal Audit Charter and Schedule Methodology, External Audit Intake and Evidence-Packaging Coordination
- **Privacy Program Charter and Policy** *(split out of the compendium above. It rests on `PT-1`, `PM-18`, `PM-19`, `PM-5(1)`, and `AT-3(5)`, all claimed in full, with `PM-22` in part, the same pattern of a control that names a plan as the CMP, IRP, CP, and SCRM, so it is not a document-management bundle.)*
    - *Includes:* Privacy Roles and Responsibilities, PII Accuracy and Correction Request Handling Process, Personally Identifiable Information (PII) System/Collection Inventory
- **Privacy Impact Assessment (PIA)**

---

## Document Tree

This tree nests the consolidated list above under one rule. Indentation means *containment*, so an indented item is a section within its parent document, whether through an `Includes:` line or as an ingredient folded into one of the four proposed compendiums. Documents that stand alone but feed one another in sequence, such as the authorization package and the risk and assessment chain, stay flat rather than nested, for the reason given above the consolidated list.

```
Identity (ID)
└── Account Management Plan (AMP)
    ├── Identity Assurance Level (IAL) Determination Criteria
    ├── Status Taxonomy and Marking Convention
    ├── Re-Proofing Trigger Conditions
    ├── Identifier Reuse Period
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
    ├── Separation of Duties Conflict List
    ├── Administrative Tier Model and Tier Assignments
    ├── Remote Privileged Access Needs and Rationale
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
├── Threat Model                                              [standalone, per application/change]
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
├── Model Card                                                [standalone, per model]
├── AI Threat Model                                           [standalone, per model]
├── Risk Acceptance and Approval Log                          [standalone]
├── AI/ML Model Registry / Authoritative Model Inventory       [standalone, per model, an entry written to it]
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
│   ├── Cryptographic Inventory and PQC Mitigations
│   ├── CNSA 2.0 Algorithm Transition Plan
│   ├── Crypto-Agility Design Requirements
│   ├── Vault Service Tier Selection
│   ├── Automated Key Rotation Cadences
│   ├── Key Hierarchy and BYOK Path
│   ├── Key Escrow and Recovery Procedures
│   ├── Key Compromise Response and Destruction Procedures
│   ├── Backup Key Rotation and Escrow Arrangement
│   ├── Remote-Access Credential Management Record
│   ├── Image Signing Key Arrangement
│   ├── Signing Key Management Record
│   ├── Certificate Profiles and Issuance Policy
│   ├── Certificate Revocation Procedures
│   └── Secrets Vault Access Policy
└── Media Protection Policy and Procedures                    [standalone]

Detection (DE)
├── Configuration Management Plan (CMP)                       [shared with Device and Infrastructure and Network and Environment]
│   ├── Tiered Storage Boundary Determination
│   ├── Long-Term/Archive Retention Period Determination
│   ├── Security Alert and Detection Data Retention/Archival Policy
│   ├── Alert Suppression and Tuning Record
│   ├── IOC Confidence Tiers and Aging Rules
│   ├── Behavioral Risk Scoring Thresholds
│   ├── Unlogged Identity Change Classes
│   ├── Identity Log Retention Period
│   ├── Data Plane and Database Audit Scope
│   ├── Script-Block Logging Scope
│   ├── WAF Payload Capture Bound
│   ├── Network Flow Log Scope
│   ├── OT/Legacy Telemetry Scope
│   ├── Log Administration Duty Separation
│   ├── Audit Storage Full Behavior (Overwrite or Halt)
│   └── Time Drift Tolerance
├── Planted Token/Honeytoken Inventory                        [no governing plan in this focus area]
└── User Activity Monitoring Policy                            [no governing plan in this focus area]

Response (RS)
└── Incident Response Plan (IRP)
    ├── Alert Triage and Disposition Procedure
    ├── PII Breach Response Procedures
    └── Security Contact Records

Recovery (RC)
└── Contingency Plan (CP)

Governance (GV)
├── Security Architecture and Design Document (SADD)          [standalone]
├── Security Implementation Plan                               [standalone]
├── System Security Plan (SSP)                                [standalone]
├── Categorization and Control Selection Document (CCSD)       [standalone]
│   └── Authorization Boundary Definition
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
│   ├── Cyber Workforce Role Coding and Qualification Record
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
    │   └── OT-Adjacent AI Prohibited Use Case Policy   [standing rejection criterion]
    ├── Review Board Decision/Condition Tracking Record
    ├── AI/ML Regulatory/Framework Requirement Map and Gap Analysis
    │   └── Control-to-Requirement Traceability Record (AI)
    ├── AI Assistance in Security Functions Rule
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
│   ├── Security Control Assessment Scope and Methodology
│   ├── Internal Audit Charter and Schedule Methodology
│   └── External Audit Intake and Evidence-Packaging Coordination
├── Privacy Program Charter and Policy                         [standalone, split out of the compendium]
│   └── Personally Identifiable Information (PII) System/Collection Inventory
└── Privacy Impact Assessment (PIA)                             [standalone]
```

**Net effect of the four compendiums:** 21 separately tracked SABER outcomes collapse into 4 physical documents. With the consolidation the AMP, CMP, ASP, AISP, DMP, KMP, and SCRM already do, the program's document count drops from roughly 55 to 60 down to about 40. The artifacts named by the RMF or JSIG keep their full count, so the whole reduction comes from the SABER's own internal breakdown.

---

## AMP Document Outline

This is a proposed table of contents for the AMP, since its `Includes:` list runs to 42 items and does not scan well as a single line. The outline matches the heading hierarchy of `templates/AMP-TEMPLATE.md`, and it labels each item by its framework ID and framework title, so every entry traces back to `framework/02-saber-identity.md` without a second name for the same thing.

**Excluded items.** The AMP holds content that is decided once and applied to future instances, not records of what happened or what exists. On that test it excludes `ID-3.3.3: External Tool-Provider Registration and Approval` and `ID-3.3.5: Tool-Provider Catalog Drift Detection`, which are per-server admission and baseline records, `ID-3.7.1: Default Credential Remediation`, which is a remediation status register, and `ID-4.6.1: Emergency Access Account Creation`, which is a per-account roster. `ID-4.6.5: Emergency Account Testing and Maintenance Procedures` routes only its test cadence into the AMP, since per-test results are a record. Three items remain open questions under the same test, namely `ID-1.2.1`, `ID-3.4.2`, and `ID-4.5.1`. Each is a maintained set or schedule that could fall on either side, and each stays in place until someone decides it.

**A separate privileged-user acknowledgment is deliberately absent.** DoD account management plans often include a signed privileged-user agreement distinct from the general Rules of Behavior. The SABER has none by design. Rules of Behavior and Acceptable Use Policy (`GV-2.4`) holds `PL-4` in full with no population exemption, so privileged users acknowledge the rules along with everyone else. That outcome also declines `PS-6`, the control a dedicated privileged agreement would map to, because the PS family belongs to the PSO and falls outside the SABER. Adding an activity here would either claim `PL-4` twice or reopen `PS-6`, so the AMP leaves it out.

**The outline follows `templates/AMP-TEMPLATE.md`'s thematic structure rather than the framework's capability, outcome, and activity nesting.** The 41 items fall into 12 sections by subject. For example, Fallback/Step-Up Authenticator Policy sits in the same section as Password Security rather than as a separate entry three outcomes away. Seven activities that are reference data rather than policy prose, such as role catalogs, trust lists, and a mapping table, move to an appendix. Two of those seven serve both purposes, so the model they embed, GBAC as the authorization model and least-privilege role scoping, gets its own section (5), while the role list itself stays in the appendix. `templates/AMP-TEMPLATE.md` gives the full reasoning.

```
Account Management Plan (AMP)
├── 1. Identity Proofing and Population Management (ID-1.1.1, ID-1.1.3, ID-1.1.6)
├── 2. Authentication Policy (ID-2.1.1, ID-2.1.4, ID-2.1.5, ID-2.1.6, ID-2.1.8, ID-2.2.3)
├── 3. Credential and Secret Rotation (ID-1.5.4, ID-3.6.2, ID-3.7.4, ID-3.7.5)
├── 4. Account Lifecycle (ID-1.8.3, ID-3.2.1, ID-3.3.1, ID-2.4.1)
├── 5. Role-Based Access Control (RBAC/GBAC) Model (ID-2.4.2–ID-2.4.4, ID-4.1.1–ID-4.1.4)
├── 6. Access Review (ID-1.9.1)
├── 7. Session and Risk-Based Access (ID-2.5.2, ID-2.6.1, ID-2.6.5, ID-2.6.7, ID-2.6.8, ID-3.3.8)
├── 8. SSO and Federation (ID-2.3.1)
├── 9. Developer Secrets Workflow (ID-3.6.3)
├── 10. Privileged Access Management (ID-4.2.1, ID-4.3.2, ID-4.4.3, ID-4.4.4, ID-4.5.1, ID-4.5.5)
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

This is a proposed table of contents for the CMP, the only governing plan that spans three focus areas. Device and Infrastructure names it as the consolidation point for four of its capabilities, namely Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security (`DI-6.1`). Network and Environment and Detection have no configuration management plan of their own. So Network and Environment records its architecture, segmentation, and access control determinations here, and Detection records its record retention, logging scope, detection tuning, and logging-platform integrity determinations here.

**Inclusion rule:** an item is included only when its activity's Description or Supplemental Guidance says to document its determination in the CMP. Device and Infrastructure's Asset Inventory Record, Enrolled-Account Register, and Tagging Framework, and Network and Environment's Network Topology Design and Security Level Target (SL-T) Assignments, carry no such instruction and are excluded.

The appendix lists the approved PPS baseline from `NE-2.12.2: PPS Baseline Documentation and Approval` as `Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM)`, so the PPSM's own name stays findable.

**The outline follows `templates/CMP-TEMPLATE.md`'s thematic structure rather than the framework's nesting.** The 74 items fall into 15 sections by subject with no split by focus area, so provisioning, network architecture, and detection data retention each sit in the theme they belong to. Nine activities that are reference data rather than policy prose, such as rule sets, allow-lists, a subnet table, and a firmware version table, move to an appendix. Four activities remain open questions, namely `NE-2.11.4`, `NE-3.2.5`, `NE-3.8.2`, and part of `NE-3.5.1`, since their framework text reads as a log of tuning events rather than a decided standard. `templates/CMP-TEMPLATE.md` gives the full reasoning.

```
Configuration Management Plan (CMP)
├── 1. Provisioning and Secure Defaults (DI-2.1.1, DI-2.1.2)
├── 2. Change Management (DI-2.2.1, DI-2.2.2, DI-2.2.5, NE-1.1.3)
├── 3. Decommissioning and End-of-Life (DI-2.3.1, DI-2.3.2, DI-2.3.3)
├── 4. Hardening Baselines and Frameworks (DI-3.1.2, DI-3.5.1, DI-3.5.2, NE-1.2.1, NE-1.2.3)
├── 5. Device Compliance (DI-4.1.1, DI-4.1.3, DI-4.1.5)
├── 6. Service Restriction and Least Functionality (DI-4.2.1, DI-4.2.2, DI-4.3.2)
├── 7. Endpoint Security Controls (DI-5.1.2, DI-5.1.3, DI-5.1.5, DI-5.4.6, DI-5.5.2, DI-5.5.4)
├── 8. Network Architecture and Segmentation (NE-1.1.2, NE-1.6.1, NE-2.4.1, NE-2.9.1)
├── 9. Network Access Control (NE-1.7.2, NE-1.8.1)
├── 10. Boundary and API Protection (NE-2.6.7, NE-2.7.2, NE-2.7.7)
├── 11. Traffic Inspection Tuning (NE-2.11.1, NE-2.11.4*, NE-3.2.4, NE-3.2.5*, NE-3.8.2*)  [*flagged, see above]
├── 12. DNS and Email Authentication Architecture (NE-3.3.1, NE-3.3.4, NE-3.4.3, NE-3.5.1*, NE-3.6.3)  [*flagged, see above]
├── 13. Detection and Alert Data Retention (DE-3.2.1, DE-3.2.2, DE-3.2.4)
├── 14. Logging and Detection Configuration (DE-1.1.4, DE-1.3.5, DE-1.6.2, DE-2.1.4, DE-2.1.5, DE-2.2.1, DE-2.2.3, DE-2.2.5, DE-2.2.6, DE-2.5.2, DE-2.6.1, DE-2.7.1, DE-2.8.1, DE-3.3.2, DE-3.3.3, DE-3.4.5)
├── 15. Maintenance (DI-2.4.1)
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

This is a proposed table of contents for the VPMP (`DI-7.1`), Device and Infrastructure's second governing plan. It stays separate from the CMP because the two serve different readers on different cadences. The CMP is the standing configuration baseline an engineer builds and audits against, while the VPMP is the remediation clock an assessor and an operations team measure open findings against. Most of it draws from `DI-4.8: Vulnerability and Patch Management`, which covers vendor-issued updates and first-party code. It also covers two asset classes outside that outcome, namely AI/ML dependencies (`AI-4.6.2`) and the open-source dependencies of fielded applications (`AP-5.12: Fielded Dependency Vulnerability Monitoring`).

**The outline follows `templates/VPMP-TEMPLATE.md`'s thematic structure.** The 8 items fall into 6 sections by subject. None is reference data, so there is no appendix. `DI-4.8.1`, `AP-5.12.2`, and `AI-4.6.2` set the same kind of policy, a remediation timeframe by remediation tier, for three asset classes, so they share one section.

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

This is a proposed table of contents for the ASP (`AP-6.1`), the Application focus area's governing plan. Each of its 15 items carries an explicit instruction to document its output in the ASP.

**Where the 15 items come from:**
- **10 items `AP-6.1` names directly:** `AP-1.3.2`, `AP-1.4.1`, `AP-2.2.1`, `AP-2.2.2`, `AP-2.8.2`, `AP-2.8.3`, `AP-4.4.1`, `AP-4.5.1`, `AP-5.9.2`, `AP-5.10.1`.
- **2 items that match by shape:** `AP-2.10.1` and `AP-2.10.2`, the Adversarial Code Review process definition and high-risk change criteria. `AP-6.1` does not mention their outcome, but both are the same kind of methodology standard and objective criteria as several named items.
- **2 items drawn from activities that mix a standard with per-project work:** `AP-1.2.1` and `AP-1.2.2` (Application Intake and Onboarding) each define a reusable standard, namely the intake form's required fields and the questionnaire's fixed content, inside an activity performed per project. `AP-2.8.2`'s License Acceptance Policy has the same blend.
- **1 item decided on first use:** `AP-5.4.1` (Stale/Orphaned Image Detection and Cleanup) decides the registry retention window and minimum rollback depth for a repository that has none on record, drawing the depth from `AP-4.6`'s rollback requirement, and documents both in the ASP. `DA-1.7.1` uses the same approach.
- **Excluded:** every other Documentation activity in `AP-1` through `AP-5` is a register, report, traceability mapping, or waiver record rather than a standard, such as `AP-1.1.2`, `AP-1.1.3`, `AP-1.2.3`, `AP-1.3.1`, `AP-2.9.1`, `AP-2.16.2`, `AP-3.3.1`, `AP-4.1.3`, `AP-4.7.2`, `AP-5.1.1`, `AP-5.2.1`, and `AP-5.7.2`. `AP-3` (Testing and Continuous Delivery) contributes nothing. Inventories and registers such as the Runtime API Inventory, Runtime Secrets Inventory, and STIG Finding Register stay out for the same reason.

**The outline follows `templates/ASP-TEMPLATE.md`'s thematic structure.** The 15 items fall into 6 sections by subject, and 2 activities that are reference data, the approved component catalog and the runtime configuration baseline, move to an appendix.

```
Application Security Plan (ASP)
├── 1. Application Intake and Onboarding (AP-1.2.1, AP-1.2.2)
├── 2. Security Requirements and Threat Modeling (AP-1.3.2, AP-1.4.1)
├── 3. Secure Coding and Dependency Standards (AP-2.2.1, AP-2.8.2, AP-2.8.3)
├── 4. Adversarial Code Review (AP-2.10.1, AP-2.10.2)
├── 5. Release Risk and Registry Hygiene (AP-4.5.1, AP-5.4.1)
├── 6. Runtime Protection and Vulnerability Disclosure (AP-5.9.2, AP-5.10.1)
└── Appendix: Reference Catalogs and Configuration Baselines
    ├── Security Requirements and Abuse Case Library (AP-1.3.2)
    ├── Approved Component and Paved-Road Template Catalog (AP-2.2.2)
    └── Runtime Configuration Baseline (AP-4.4.1)
```

---

## AISP Document Outline

This is a proposed table of contents for the AISP (`AI-10.1`), the Artificial Intelligence focus area's governing plan. Each of its 24 items carries an explicit instruction to document its output in the AISP.

**Where the 24 items come from:**
- **9 items `AI-10.1.1` names directly or as a clear pair:** `AI-1.7.1` (ML-specific threat taxonomy), `AI-1.6.2` (robustness testing scope), `AI-1.4.1` and `AI-1.4.4` (approved component criteria and intake process), `AI-6.8.1` (approved optimization criteria), `AI-4.11.1` (misuse and abuse scenarios), `AI-4.8.2` (training infrastructure hardening baseline), `AI-6.5.1` (certification risk scoring model), and `AI-9.8.1` (disposal policy).
- **4 items that match by shape:** `AI-1.3.1` (Model Architecture/Vendor Selection Criteria Definition), `AI-1.8.2` (OT-Adjacent AI Risk Assessment Gate), `AI-1.8.3` (AI/OT Boundary Isolation Architecture), and `AI-8.3.1` (Third-Party Model API Data Governance). Each is a standard the program defines once, though `AI-10.1` does not name it.
- **3 items drawn from activities that mix a standard with per-instance work:** `AI-1.1.1`, `AI-1.1.2`, and `AI-1.1.5` (AI Use Case Intake and Onboarding), the same blend as the ASP's `AP-1.2.1` and `AP-1.2.2`.
- **3 privacy and robustness requirement items:** `AI-1.2.1` (Privacy Requirement Derivation from Data Classification and Regulatory Scope), `AI-1.2.2` (Differential Privacy/Anonymization Requirement Definition), and `AI-1.6.1` (Robustness Requirement Derivation from Threat Model and Use Case Criticality), each a standard the program defines once.
- **3 Cyber T&E items:** `AI-6.5.3` (the version-over-version regression tolerance), `AI-9.9.1` (the operational re-test cadence by assurance level), and `AI-9.9.3` (the shortfall and continued-operation rules), each a program-wide rule held in the AISP's Section 3. The per-use-case values those rules produce belong in the AI Cyber T&E Plan and Report (`templates/AI-CYBER-TE-PLAN-AND-REPORT-TEMPLATE.md`), not the AISP.
- **1 federated training item:** `AI-7.4.1` (Feedback Submitter Identity/Provenance Authentication), which records whether the program trains federatedly and how it guards aggregation.
- **1 agent memory item:** `AI-8.15.1` (Agent Memory Scope and Retention Definition), whose scopes and retention periods are a program-wide rule for each agentic deployment.
- **Excluded:** every other Documentation activity in `AI-1` through `AI-9` is a register, report, or per-instance validation record rather than a standard. For example, `AI-3.2.2` (Reproducibility Validation) compares one run against a recorded configuration.

**`AI-1.8.1` (OT-Adjacent AI Prohibited Use Case Policy) belongs to the AI/ML Governance Charter, not the AISP.** It is a categorical boundary the AI/ML Governance Review Board enforces at intake, much like the never-carried band of a risk appetite statement, rather than a technical standard an ML engineer builds against. Its sibling `AI-1.8.2`, a technical risk assessment gate, stays here in Section 5, which is titled OT and Safety-Critical AI Risk Assessment and Architecture for that reason.

**The outline follows `templates/AISP-TEMPLATE.md`'s thematic structure.** The 24 items fall into 9 sections by subject, and 1 activity, the approved optimization technique catalog, moves to an appendix as reference data.

```
AI/ML Security Plan (AISP)
├── 1. Use Case Intake and Privacy Requirements (AI-1.1.1, AI-1.1.2, AI-1.1.5, AI-1.2.1, AI-1.2.2)
├── 2. Model Selection, Component Vetting, and Third-Party API Governance (AI-1.3.1, AI-1.4.1, AI-1.4.4, AI-8.3.1)
├── 3. Robustness Requirements and Cyber T&E Methodology (AI-1.6.1, AI-1.6.2, AI-6.5.3, AI-9.9.1, AI-9.9.3)
├── 4. AI Threat Modeling and Abuse Scenarios (AI-1.7.1, AI-4.11.1)
├── 5. OT and Safety-Critical AI Risk Assessment and Architecture (AI-1.8.2, AI-1.8.3)
├── 6. Training Infrastructure Configuration (AI-4.8.2, AI-7.4.1)
├── 7. Deployment Risk and Optimization Governance (AI-6.5.1)
├── 8. Model Disposal (AI-9.8.1)
├── 9. Agent Memory Scopes and Retention (AI-8.15.1)
└── Appendix: Reference Catalogs
    └── Approved Optimization Technique Catalog (AI-6.8.1)
```

---

## DMP Document Outline

This is a proposed table of contents for the DMP (`DA-1.9`), the Data focus area's governing plan. It covers the classification, provenance, detection, loss prevention, and rights management determinations `DA-1.9` names, plus one item from the sibling Data Encryption capability.

**Three notes on its sources:**
- **`DA-1.7.1: De-Identification Technique Application for Release Datasets`** decides the technique-to-classification mapping and utility floor the first time it meets a classification, and applies that mapping afterward.
- **`DA-2.1.1: Classification-Label-to-Encryption-Policy Mapping`** records its mapping in the DMP, though `DA-1.9`'s Description lists only `DA-1`'s outcomes as contributors.
- **`DA-1.9.2: Data Retention and Disposition Schedule Definition` and `DA-1.9.3: Data Minimization Requirement Definition`** are `DA-1.9`'s own activities, so those determinations are made in the plan itself rather than brought in from another capability.

`DA-1.3.3: Provenance Verification at Consumption/Use Points` and `DA-1.5.2: Insider Risk Behavioral Analytics` cite the DMP only in their Supplemental Guidance. Every other item cites it in its Description.

**The outline follows `templates/DMP-TEMPLATE.md`'s thematic structure.** The 10 items fall into 5 sections by subject, and 1 activity, the DLP rule set, moves to an appendix as reference data a DLP platform reads.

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

This is a proposed table of contents for the KMP (`DA-3.13`), the Data focus area's second governing plan. It stays separate from the DMP because the DMP governs the data, while the KMP governs the algorithms, keys, certificates, and vaults that protect it. `DA-3.13.1` names four contributors "among others," so the outline draws on every activity, in any focus area, that records into the KMP.

**Sources beyond `DA-3.13.1`'s list:** `DA-2.2.1: Minimum TLS Version/Cipher Suite Enforcement Policy`, `DA-2.5.1: Customer-Managed-Key Adoption Decision and Requirements Definition`, `DA-3.2.1: Cryptographic Inventory for PQC Migration`, `DA-3.2.2: CNSA 2.0 Algorithm Transition Planning`, and `DA-3.2.3: Crypto-Agility Design Requirements` each record their output in the KMP. `DA-3.5.2`, `DA-3.7.1`, `DA-3.9.3`, and `DA-3.10.1` supply the key hierarchy, certificate policy, revocation, and vault access content `DA-3.13` names. `DA-3.5.5` adds compromise response and destruction, and from outside the focus area, `RC-2.2.2` supplies backup key handling and `NE-2.7.3`, `AP-2.13.1`, and `AI-4.14.1` supply remote-access and signing keys.

`DA-2.5.2: Data Classification-to-Key-Ownership-Tier Mapping` is excluded. Its Supplemental Guidance publishes it as machine-readable data a compliance check consumes rather than as prose in the plan, the same reason this inventory excludes dashboards and machine-generated artifacts.

**The outline follows `templates/KMP-TEMPLATE.md`'s thematic structure.** The 19 items fall into 6 sections by subject. Each is a decision or procedure rather than reference data, so there is no appendix.

```
Key Management Plan (KMP)
├── 1. TLS and Algorithm Baselines (DA-2.2.1, DA-3.1.2, DA-3.2.1, DA-3.2.2, DA-3.2.3)
├── 2. Key Ownership and Vault Infrastructure (DA-2.5.1, DA-3.1.4, DA-3.3.2)
├── 3. Key Lifecycle Management (DA-3.5.1, DA-3.5.2, DA-3.5.4, DA-3.5.5, RC-2.2.2)
├── 4. Certificate Management (DA-3.7.1, DA-3.9.3)
├── 5. Secrets Vault Access (DA-3.10.1)
└── 6. Signing and Remote-Access Keys (NE-2.7.3, AP-2.13.1, AI-4.14.1)
```

---

## IRP Document Outline

This is a proposed table of contents for the IRP (`RS-4.1`), the Response focus area's governing plan. It is grounded in a control whose subject is a named plan, `IR-8` (full), rather than in a `-1` policy and procedures control. The outline draws on every activity in `framework/09-saber-response.md` that cites the IRP, plus Detection, which has no plan of its own.

**Its sources:**
- **Response activities that document their output in the IRP,** namely `RS-1.2.1`, `RS-1.2.3`, `RS-1.6.1`, `RS-1.6.2`, `RS-1.6.4`, `RS-2.3.4`, `RS-2.4.1`, `RS-2.5.1`, `RS-2.5.2`, `RS-2.5.4`, `RS-3.1.3`, `RS-3.3.1`, `RS-3.3.2`, `RS-3.5.4`, `RS-3.7.1`, and `RS-4.1.1`, which adds the breach procedures `IR-8(1)` requires.
- **`RS-1.2.4: Response Capability Resourcing and Management Support`,** which states the resources and management support `IR-8a` requires the plan to name.
- **`RS-1.7.1: Provider Service Agreement and Responsibility Division`,** which records the division of responsibility with the cyber defense service provider in the IRP.
- **Detection's `DE-1.7.3` and `DE-3.1.7`,** which contribute anomaly triage and alert triage content.

`RS-1.2.2: Develop Team Training` is excluded because `RS-1.2` records the team structure in the IRP but treats the training curriculum as a separate program artifact. `RS-3.7.2: Improvement Implementation Tracking` is excluded because it is the tracking log the lessons-learned framework (`RS-3.7.1`) runs through, a record of instances rather than a procedure the plan states once.

**The outline follows `templates/IRP-TEMPLATE.md`'s thematic structure.** The 20 items fall into 8 sections, plus an appendix naming the three platform- and asset-specific runbooks that sit beneath the IRP's platform-independent policy. The plan points to those runbooks rather than restating them.

```
Incident Response Plan (IRP)
├── 1. Team Structure, Authorities, and Resourcing (RS-1.2.1, RS-1.2.3, RS-1.2.4)
├── 2. Incident Classification, Severity, and Escalation Triggers (RS-2.4.1, RS-2.5.1, RS-2.5.2, DE-1.7.3, DE-3.1.7)
├── 3. Reporting, Notification, and External Communications (RS-1.6.1, RS-1.6.2, RS-1.6.4, RS-4.1.1)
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

This is a proposed table of contents for the CP (`RC-4.1`), the Recovery focus area's governing plan, grounded in `CP-2` (full). The outline draws on every Recovery activity that records its output in the CP, and each `CP-2a` element, a.1 through a.6, traces to an activity that produces it. No other focus area hands content into the CP beyond the cross-references both sides already declare, namely the Risk focus area's BIA and the Response focus area's asset criticality register and return-to-operations validation.

**Its sources:**
- **Recovery activities that record into the CP,** including `RC-2.3.1: Immutability Configuration`, `RC-2.3.2: Geographic Redundancy`, `RC-3.4.1: Alternate Processing/Work Site Designation and Agreement`, `RC-3.4.2: Alternate Telecommunications Service Agreement and Redundancy`, and `RC-3.5.1: Manual Operational Procedure Documentation`.
- **Two activities decided within the Contingency Planning capability itself,** `RC-4.1.4: Contingency Roster and Contact Information` for `CP-2a.3` and `RC-4.1.5: Contingency Information Sharing and Disclosure Procedures` for `CP-2a.6`, since no other outcome was positioned to set them. The restoration sequence and the `CP-7(6)` no-return-to-primary-site circumstances are decided here for the same reason.

`RC-3.3.3: DR Exercise Findings Remediation and Plan Update` is excluded because it is an event-driven findings log. It routes each finding's consequences to the activities that hold CP content, such as a missed objective to `RC-3.1.2`, a site deficiency to `RC-3.4`, and a broken restoration step to `RC-3.2`. `RC-1.6.4: Backup/DR Posture Dashboard` and the other monitoring and compliance activities (`RC-1.6.1` through `RC-1.6.3`, `RC-1.7.1`, and `RC-1.7.2`) are excluded as live views and reconciliation work rather than content decided once.

**The outline follows `templates/CP-TEMPLATE.md`'s thematic structure.** The 13 Recovery items, plus the Risk focus area's `RK-3.2.2`, which supplies the essential functions determination, fall into 7 sections. Each is a decision, roster, or procedure, so there is no appendix.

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

This is a proposed table of contents for the Governance Program Charter. Unlike the plans above, it rests on no single NIST control, and the SABER never names it, which is why it is marked *(proposed compendium)*. Each ingredient keeps its own NIST Control Mapping, whether PM-1, PM-2, PM-13, PM-29, PM-6, CM-3, or PL-4, or none for the Zero Trust and Exception Management outcomes, which their source text leaves unmapped. Grouping them into one document is an authoring convenience for the audience that reads governance policy and charters, in the same way the AI/ML Governance Charter serves its own audience.

**Scope decisions:**
- **`GV-2.1: Policy Lifecycle Management`** joins Section 1 beside `GV-1.1`'s Security Policy Framework, since its drafting workflow, review cadence, and retirement process govern how every policy is written and kept current. **`GV-2.2.1: Exception Request and Risk-Based Approval Workflow`** becomes Section 5, since it sets the approval tiers for granting a policy exception, while its register and trend report go to the appendix.
- **ISSO/ISSM Appointment Letters** sit with Roles and Responsibilities, not the Steering Committee, because `GV-1.3` ties them to conferring the roles `GV-1.2`'s responsibility matrix defines.

`GV-2.3: Security Awareness and Training Program` is excluded because it binds every person with access rather than governance leadership, so it fails the audience test. `GV-3` (SCRM), `GV-4` (AI/ML Governance, which has its own compendium), and `GV-5` (the authorization package chain) are excluded under the inventory's own rules.

**The appendix points to the logs, registers, and dashboards that six of the seven source outcomes produce.** These are the Governance Decision/Action Item Log and Security Program Metrics/Posture Dashboard from the Steering Committee, the Board Decision and Escalation Log from the CCB, the Exception Register and Trend Report from Exception Management, and the User Acknowledgment Record from Rules of Behavior. The Appointment Letter Register stays in the body because it records who holds each role now, which is a record of position rather than an event stream.

```
Governance Program Charter
├── 1. Purpose, Scope, and Policy Framework (GV-1.1.1, GV-1.1.2, GV-1.1.3, GV-2.1.1, GV-2.1.2, GV-2.1.3)
├── 2. Governance Roles, Responsibilities, and Appointments (GV-1.2.1, GV-1.2.2, GV-1.2.3, GV-1.2.4, GV-1.3.1, GV-1.3.2, GV-1.3.3)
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

This is a proposed table of contents for the SCRM (`GV-3.5`), the governing plan of the Third-Party and Supply Chain Governance capability. It is grounded in `SR-2` (full), a control whose subject is a named plan, along with `SR-2(1)` (full) for the SCRM team. That puts it in the same group as the CMP (`CM-9`), IRP (`IR-8`), and CP (`CP-2`).

`GV-3.5` consolidates rather than originates, so each contributing activity in `GV-3.1` through `GV-3.4` records its own content in the SCRM.

**Its sources:**
- **`GV-3.1.1`, `GV-3.1.2`, `GV-3.2.1`, `GV-3.3.1`, `GV-3.3.2`, `GV-3.4.1`, `GV-3.4.2`, and `GV-3.4.4`** supply the vendor assessment questions and tiering criteria, contract clause standards, the risk assessment method and dependency picture, and the sourcing, inspection, and firmware verification requirements `GV-3.5` names.
- **`GV-3.4.5: Component Disposal and Sanitization Verification`** supplies the disposal policy, since `GV-3.4` covers a component's life from sourcing through disposal.
- **The firmware sourcing and verification requirement** comes from `GV-3.4.4`. The per-device firmware record that activity produces lives in the Device and Infrastructure focus area's device inventory, not in the SCRM.

`GV-3.1.3: Vendor Assessment Findings Remediation Tracking` and `GV-3.3.3: Supply Chain Risk Finding Remediation Tracking` are continuous tracking registers, so they appear in the appendix as pointers rather than in the body. `GV-3.3.1` splits the same way. Its assessment methodology and scoring scale sit in the body, while the periodic assessment report is an appendix pointer.

**`GV-3.1.4: Third-Party Application Registration in Authoritative Inventory`** registers each self-hosted third-party or vendor-hosted application as an owned, findable entity, and carries a `CM-8` (partial) slice. No other outcome covers that population. The Application focus area's registration covers only first-party code, Asset Inventory and Discovery registers the compute a product runs on, and Vendor SBOM Intake tracks a product's composition. `GV-3.1.4` follows the vendor assessment and tiering in `GV-3.1.1` and `GV-3.1.2`, and it links to the vendor risk tier, composition record, and contract terms rather than restating them. The AI/ML Governance Charter covers vendor-hosted models the same way. All four registration activities write to the one authoritative inventory `DI-1.1.1` defines, so first-party and third-party records share owner, criticality, classification, origin, and lifecycle fields.

**The outline follows `templates/SCRM-TEMPLATE.md`'s thematic structure.** The 10 content items fall into 6 sections, plus an appendix for the clause library's full text, the dependency map, the three registers and reports kept out of the body, and the third-party application registry. `GV-3.5.1` through `GV-3.5.3`, which author, approve, and revise the plan, appear under Document Control, Approval, and Periodic Review and Revision rather than as numbered sections, the way the CP and IRP handle theirs. The SCRM team, which `GV-3.5.1` decides, is the exception and gets its own section.

```
Supply Chain Risk Management Plan (SCRM)
├── 1. SCRM Team and Roles (GV-3.5.1)
├── 2. Vendor Assessment and Risk Tiering (GV-3.1.1, GV-3.1.2)
├── 3. Contract Security Requirements (GV-3.2.1, GV-3.2.4, DA-3.2.3)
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
    └── Note: the per-device Firmware Provenance Record (GV-3.4.4) belongs to Device and Infrastructure's device inventory, not the SCRM
```

---

## AI/ML Governance Charter Document Outline

This is a proposed table of contents for the AI/ML Governance Charter. Like the Governance Program Charter, it rests on no control whose subject is a named plan. `GV-4.3` (Responsible AI Policy), `GV-4.5` (Regulatory Mapping), and `GV-4.7` (AI Assistance) carry no NIST Control Mapping at all, and `GV-4.1`, `GV-4.2`, `GV-4.4`, and `GV-4.6` carry only partial claims on controls about inventories, assessments, or reviews. Each ingredient keeps its own citation, so the compendium is a grouping for the audience that reads AI/ML governance material, not a framework requirement.

**Notes on its contents:**
- **`GV-4.4.1: Review Board Charter and Membership Definition` and `GV-4.2.1: AI Program Architecture and Trust Zone Mapping`** each have a place in the Charter.
- **`GV-4.6.1: Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow`** is the counterpart of the SCRM's Vendor Risk Tiering Criteria (`GV-3.1.2`).
- **`GV-4.5.2: Control-to-Requirement Traceability Maintenance`** gets a pointer rather than content, because its record lives with the program's traceability tooling and the SCTM, not in a document `GV-4` holds.

**Several outcomes split between a method in the body and an output in the appendix.** `GV-4.1`'s intake and discovery process is narrative, while the populated use case list is an appendix pointer. `GV-4.2.2`'s MITRE ATLAS ranking approach is narrative, while the completed periodic ranking is an appendix pointer. `GV-4.5.1`'s determination of which frameworks bind the program, with its named gaps, is narrative, while the row-level crosswalk joins the Compliance focus area's Regulatory Compliance Mapping register. `GV-4.4.3: Review Board Decision Tracking and Escalation` and `GV-4.6.2: Governance-Level Risk Assessment Findings Escalation and Remediation Tracking` are continuous tracking logs and go to the appendix.

`GV-4.4.4: AI/ML Governance Posture Report` stays embedded as the Charter's closing section. Its Supplemental Guidance describes it as a periodic reported determination kept as a markdown record, not a live view, which sets it apart from `GV-1.4.4`'s dashboard.

**`AI-1.8.1: OT-Adjacent AI Prohibited Use Case Policy` sits in Section 4 as the Review Board's standing rejection criteria.** It defines a categorical list of use cases the Review Board rejects at intake, which is governance content rather than an engineering standard. The AISP keeps `AI-1.8.2`, a technical risk assessment gate, and `AI-1.8.3`, the boundary isolation architecture.

**The Posture Report draws six fields from the model registry (`AI-6.7`), not the whole record.** These are the identifier, vendor, approved deployment environments, owner, criticality, and classification. `AI-6.7.2` resolves the vendor to the Approved AI Component Catalog entry the model was vetted against (`AI-1.4.1`, `AI-1.4.4`). The Posture Report also cross-references each model's organizational risk tier from `GV-4.6.1` (Section 6). The registry's technical fields, namely the artifact digest, training run and dataset versions, and serving configuration, stay out, and an AO who needs them reads the registry directly.

**`GV-4.6.3: Third-Party Model Registration in Authoritative Inventory`** registers vendor-hosted and supplier-delivered models, which the self-hosted registry does not cover, and carries a `CM-8` (partial) slice. It follows the tiering in `GV-4.6.1` and links to the risk tier and the data governance terms `AI-8.3.1` sets rather than restating them. It feeds the same Section 8 Posture Report rollup as `AI-6.7`, so the AO sees one per-model view across self-hosted and vendor-hosted models.

**`GV-4.7: AI Assistance in Security Functions` gets its own section.** Its four activities set the scope, decision rule, data boundary, and accuracy thresholds for the AI the program uses in its own security work. The assistants themselves are registered in the Section 1 use case inventory, and their measured accuracy is reported in the Posture Report.

**The outline follows `templates/AI-ML-GOVERNANCE-CHARTER-TEMPLATE.md`'s thematic structure.** The content falls into 8 sections, seven ordinary ones and the Posture Report as the closing one, plus an appendix for the two excluded registers, the two split-off outputs, and three pointer notes. Section 1 notes that one use case inventory entry can match zero, one, or several model registry entries.

```
AI/ML Governance Charter
├── 1. AI/ML Use Case Inventory and Risk Tiering (GV-4.1.1, GV-4.1.2, GV-4.1.3, GV-4.1.4)
├── 2. Program-Level AI Threat Assessment (GV-4.2.1, GV-4.2.2)
├── 3. Responsible AI Policy and Principles (GV-4.3.1, GV-4.3.2)
├── 4. AI/ML Governance Review Board (GV-4.4.1, GV-4.4.2, AI-1.8.1)
├── 5. AI/ML Regulatory and Framework Mapping (GV-4.5.1)
├── 6. AI/ML Vendor/Model Risk Tiering (GV-4.6.1)
├── 7. AI Assistance in Security Functions (GV-4.7.1, GV-4.7.2, GV-4.7.3, GV-4.7.4)
├── 8. AI/ML Governance Posture Report, closing section (GV-4.4.4, AI-6.7.1, AI-6.7.2, GV-4.6.3)
└── Appendix: Reference Data and Live Registers
    ├── Review Board Decision/Condition Tracking Record (GV-4.4.3)
    ├── AI/ML Vendor/Model Risk Escalation and Remediation Register (GV-4.6.2)
    ├── MITRE ATLAS Program-Level Threat Ranking, completed output (GV-4.2.2)
    ├── AI/ML Use Case Inventory, populated register (GV-4.1.1, GV-4.1.3)
    ├── Note: the Control-to-Requirement Traceability Record (GV-4.5.2) lives in the program's OSCAL/SSP tooling, reconciled against the SCTM, not in this capability's document
    ├── Note: GV-4.5.1's row-level crosswalk joins the Compliance focus area's Regulatory Compliance Mapping register rather than a second one kept here
    └── Note: neither registry's technical fields appear here. Section 8 summarizes each model's identifying fields (registry ID, vendor, environment or endpoint, owner, criticality, classification from AI-6.7.1, AI-6.7.2, GV-4.6.3) and its risk tier from Section 6
```

---

## Risk Management Program Charter Document Outline

This is a proposed table of contents for the Risk Management Program Charter, a proposed compendium owned by the Risk focus area. Its name avoids "Risk Management Framework," which would collide with NIST's RMF, the process the SABER feeds, and it follows the naming of the Governance Program Charter and Compliance Program Plan.

Like the other two charters, it rests on no control whose subject is a named plan. Every control touching its content is claimed as partial and split across sibling outcomes, often across focus areas. For example, `PM-9` is split between `RK-1.1` and `RK-1.2`, `PM-16` between `RK-2.1` and `RK-2.3`, `PM-11` among `RK-3.2` and two AI/ML Governance outcomes, and `PM-4` between `RK-1.8` and `RK-3.1`.

**The five artifacts the RMF or JSIG names in this focus area stay separate:** the Risk Register (`RK-1.3`), Security Assessment Plan (`RK-1.5`), SAR (`RK-1.6`), RAR (`RK-1.7`), and POA&M (`RK-1.8`).

**Notes on its contents:**
- **`RK-3.1.1: Enterprise Remediation Ranking Model`** has its own section. It is a model defined once that draws on the vulnerability remediation tiers, the Risk Assessment Methodology, the Risk Appetite and Tolerance Definition, and the BIA.
- **`RK-2.3.1: Inter-Org/ISAC Indicator Sharing Participation`** is left out. Its membership terms look like charter content, but `RK-2.3.2` routes the governing policy for indicator curation and vetting to the Operate pillar's Indicator of Compromise (IOC) Feed Management, recorded in the CMP.
- **Threat Landscape Monitoring and Reporting** is its own section for `RK-2.2: Threat Landscape Monitoring`. The Threat Actor/Campaign Tracking Register belongs to `RK-2.2.1`, not to the Threat Intelligence Program Charter (`RK-2.1`).
- **Four outcomes split between method and output.** The rationale for the tolerance-to-acceptance-authority ladder (`RK-1.2.2`) stays in the body, and its tier table goes to the appendix. The tracking criteria (`RK-2.2.1`) and reporting cadence and recipients (`RK-2.2.3`) stay in the body, and the register and completed quarterly reports go to the appendix. The BIA methodology and tiering (`RK-3.2.1`, `RK-3.2.3`) stay in the body, and the per-process results (`RK-3.2.2`) point to the Response focus area's asset register rather than being copied here.

**The outline follows `templates/RISK-MANAGEMENT-PROGRAM-CHARTER-TEMPLATE.md`'s thematic structure.** The content falls into 6 sections, plus an appendix for the tier table, the tracking register, the completed reports, and the BIA results pointer.

```
Risk Management Program Charter
├── 1. Risk Assessment Methodology (RK-1.1.1, RK-1.1.2, RK-1.1.3)
├── 2. Risk Appetite, Tolerance, and Acceptance-Authority Tiering (RK-1.2.1, RK-1.2.2, RK-1.2.3)
├── 3. Threat Intelligence Program Charter (RK-2.1.1, RK-2.1.2, RK-2.1.3)
├── 4. Threat Landscape Monitoring and Reporting (RK-2.2.1, RK-2.2.2, RK-2.2.3)
├── 5. Enterprise Remediation Ranking Model (RK-3.1.1, RK-3.1.2, RK-3.1.3)
├── 6. Business Impact Analysis Methodology and Impact Ratings (RK-3.2.1, RK-3.2.3)
└── Appendix: Reference Data and Live Registers
    ├── Tolerance-to-Acceptance-Authority Tier Table (RK-1.2.2)
    ├── Threat Actor/Campaign Tracking Register (RK-2.2.1)
    ├── Threat Landscape Assessment Reports, completed instances (RK-2.2.3)
    └── Note: BIA per-process execution results (RK-3.2.2) live in the shared asset register the Response focus area's Business Impact Classifications reads, not duplicated here
```

---

## Privacy Program Charter and Policy Document Outline

This is a proposed table of contents for the Privacy Program Charter and Policy (`CO-4.1`), the governing plan of the Privacy Compliance capability. Like the CMP, IRP, CP, and SCRM, it is grounded in controls whose subject is a named plan. `CO-4.1` claims nine controls in full, namely `PT-1` for privacy policy and procedures, `PM-18` for the privacy program plan, `PM-19` for the privacy official's appointment, `PM-5(1)` for the PII system and collection inventory, `AT-3(5)` for privacy training content, `AC-3(14)`, `SI-18`, and `SI-18(4)` for individual access and correction, and `PT-7(2)` for the First Amendment restriction, and `PM-22` in part for the correction and amendment process.

Those six full claims are why it stands as its own document rather than as part of the Compliance Program Plan compendium.

**Two features set it apart from the other plans grounded in a named-plan control:**
- **It has no Review and Approval activity of its own.** `CO-4.1` has four activities, namely Charter/Policy Development (`CO-4.1.1`), Roles and Responsibilities (`CO-4.1.2`), PII Accuracy and Correction Handling (`CO-4.1.3`), and Periodic Review (`CO-4.1.4`). Approval runs through the Governance focus area's Policy Review and Approval Cadence (`GV-2.1.2`), as for every other program policy, and the template's Approval section reflects that.
- **It establishes the PII System/Collection Inventory but does not populate it.** `CO-4.1.1` creates the register, and `CO-4.2.1` (PIA Trigger Criteria and Intake Process) populates it, since any system that trips the PIA trigger processes personal information. `CO-4.1.4` updates it on cadence.

**The outline follows `templates/PRIVACY-PROGRAM-CHARTER-AND-POLICY-TEMPLATE.md`'s thematic structure.** The 3 narrative activities fall into 3 sections. The PII inventory appears as a callout in Section 1, the activity that establishes it, rather than as a one-item appendix.

```
Privacy Program Charter and Policy
├── 1. Privacy Policy and Program Charter (CO-4.1.1)
│   └── Note: the Personally Identifiable Information (PII) System/Collection Inventory this activity establishes (populated by the PIA capability's CO-4.2.1, updated by CO-4.1.4) is a continuously maintained register, noted here rather than in an appendix
├── 2. Privacy Roles and Responsibilities (CO-4.1.2)
└── 3. PII Accuracy and Correction Request Handling (CO-4.1.3)
```

---

## Compliance Program Plan Document Outline

This is a proposed table of contents for the Compliance Program Plan, a proposed compendium in the same group as the three charters. No outcome under `CO-1`, `CO-2`, or `CO-3` claims a control whose subject is a named plan. `CO-1.1` (Regulatory Compliance Mapping) carries no NIST Control Mapping, and `CO-2.2` (Control Assessment Scheduling), `CO-2.3` (Security Control Assessment), and `CO-3.1` and `CO-3.2` (Audit Management) carry only partial claims. `CA-2`, for example, is split four ways among the Risk focus area's Security Assessment Plan and SAR and two Compliance outcomes.

**The Continuous Monitoring Plan (`CO-2.1`) and the Privacy Impact Assessment (`CO-4.2`) stay outside it.** The ConMon plan rests on `CA-1`, the same `-1` pattern as the AMP and CMP, and the PIA is one of the RMF- and JSIG-named artifacts that always stay separate.

**Its sections cover:**
- **`CO-2.2` (Control Assessment Scheduling) and `CO-2.3` (Security Control Assessment).** `CO-2.2.1` tiers the assessment calendar by how quickly a control decays and what its failure costs, `CO-2.2.2` sets assessor independence and the criteria for accepting external results, and `CO-2.3.1` defines each assessment's scope and method.
- **`CO-3.2` (External Audit Coordination).** `CO-3.2.1` sets the intake and triage process, and `CO-3.2.2` sets the single coordination point and releasability review. Their output records go to the appendix.
- **`CO-1.1` (Regulatory Compliance Mapping),** including `CO-1.1.3` (Regulatory Landscape Monitoring and Update Process) alongside `CO-1.1.1` and `CO-1.1.2`.

**`CO-1.3.2` (Evidence Repository Management and Retention Policy Enforcement) is left out.** Its one policy line, a retention period per evidence class, sits inside a Technical activity that is mostly implementation detail, which is too little to carry a section.

**Every section's live registers, dated schedules, and completed reports go to the appendix.** These are `CO-1.1.2`'s Requirement-to-Control Mapping/Gap Analysis Register, `CO-2.2.1`'s Control Assessment Calendar, `CO-2.2.3`'s Assessment Completion Tracking, `CO-2.3.2`'s Security Control Assessment Determination Record, `CO-3.1.2`'s Audit Schedule, `CO-3.1.3`'s Audit Findings Tracking, `CO-3.2.1`'s External Audit Intake Record, `CO-3.2.2`'s External Audit Response Package, and `CO-3.2.3`'s External Audit Findings Tracking. Assessment Completion Tracking and Audit Findings Tracking surface through the Compliance Posture Dashboard rather than trackers of their own. `CO-2.3.3`, which routes assessment findings into the Risk Register and POA&M, holds no register and appears in Section 3 as a routing clause. `CO-3.1.4`, the internal audit charter's periodic review, appears in Section 4 as its revision cadence.

**The outline follows `templates/COMPLIANCE-PROGRAM-PLAN-TEMPLATE.md`'s thematic structure.** The content falls into 5 sections, plus an appendix for the nine registers, schedules, and reports named above.

```
Compliance Program Plan
├── 1. Regulatory and Framework Requirement Mapping (CO-1.1.1, CO-1.1.2, CO-1.1.3)
├── 2. Control Assessment Scheduling and Assessor Coordination (CO-2.2.1, CO-2.2.2)
├── 3. Security Control Assessment Scope and Methodology (CO-2.3.1, CO-2.3.3)
├── 4. Internal Audit Program (CO-3.1.1, CO-3.1.2, CO-3.1.4)
├── 5. External Audit Coordination (CO-3.2.1, CO-3.2.2)
└── Appendix: Reference Data and Live Registers
    ├── Requirement-to-Control Mapping / Gap Analysis Register, populated (CO-1.1.2)
    ├── Control Assessment Calendar/Cadence, dated schedule (CO-2.2.1)
    ├── Assessment Completion Tracking (CO-2.2.3), surfaces via Compliance Posture Dashboard
    ├── Security Control Assessment Determination Record (CO-2.3.2)
    ├── Audit Schedule/Cadence, dated schedule (CO-3.1.2)
    ├── Audit Findings Tracking (CO-3.1.3), surfaces via Compliance Posture Dashboard
    ├── External Audit Intake Record (CO-3.2.1)
    ├── External Audit Response Package, furnished evidence set (CO-3.2.2)
    ├── External Audit Findings Tracking (CO-3.2.3)
    ├── Note: the Continuous Monitoring Plan (ConMon, CO-2.1) is a fully separate standalone plan, not part of this compendium
    ├── Note: the Privacy Impact Assessment (PIA, CO-4.2) is RMF/JSIG-named and fully separate
    └── Note: Privacy Program Charter and Policy (CO-4.1) is its own standalone plan, see that outline above
```

---

## ConMon Document Outline

This is a proposed table of contents for the Continuous Monitoring Plan (`CO-2.1`), the Compliance focus area's governing plan. It rests on `CA-1` (partial), the same `-1` pattern as the AMP and CMP, along with `CA-7`, `CA-7(3)`, and `PM-31`, all partial. `CO-2.1.1` names the four things the plan states, namely metrics, frequencies, status reporting, and procedures, and each becomes a section. `CO-2.1.3` supplies the trend analysis section, and its dated record goes to the appendix. `GV-5.7.1` adds the authorization submission procedure to Section 4.

**The outline follows `templates/CONMON-TEMPLATE.md`'s thematic structure.** Its metric and frequency tables list rows by focus area, so each row traces to the outcome that produces it.

```
Continuous Monitoring Plan (ConMon)
├── 1. Monitoring Strategy and Metrics (CO-2.1.1)
├── 2. Monitoring and Assessment Frequencies (CO-2.1.1)
├── 3. Security Status Reporting (CO-2.1.1)
├── 4. Monitoring and Assessment Procedures (CO-2.1.1, GV-5.7.1)
├── 5. Trend Analysis and Cadence Adjustment (CO-2.1.3)
└── Appendix: Live Records
    └── Monitoring Trend Analysis Record (CO-2.1.3)
```

---

## Security Assessment Plan Document Outline

This is a proposed table of contents for the Security Assessment Plan (`RK-1.5`), one of the RMF-named artifacts that always stay separate. It carries `CA-2` (partial) for developing the plan and having the AO approve it before fieldwork. One is written for each assessment cycle.

**Unlike the governing plan outlines, it follows the SABER outline.** The assessor works through the boundary one focus area at a time, and each finding must land on the outcome that owns the fix. So Sections 5 to 7 follow the three POMAV pillars and their twelve focus areas, and Section 8 covers the Automate and Visualize disciplines. The SCTM stays the only copy of the control list, and each SCTM row's outcome places it in a focus area section.

```
Security Assessment Plan
├── 1. Assessment Basis and Boundary (RK-1.5.1)
├── 2. Assessment Team, Roles, and Independence (RK-1.5.1)
├── 3. Assessment Environment and Rules of Engagement (RK-1.5.1)
├── 4. Assessment Methods and Determination Standard (RK-1.5.1)
├── 5. Protect Pillar Assessment Scope
│   ├── 5.1 Identity (ID-1 to ID-5)
│   ├── 5.2 Device and Infrastructure (DI-1 to DI-7)
│   ├── 5.3 Network and Environment (NE-1 to NE-3)
│   ├── 5.4 Application (AP-1 to AP-6)
│   ├── 5.5 Artificial Intelligence (AI-1 to AI-10)
│   └── 5.6 Data (DA-1 to DA-3)
├── 6. Operate Pillar Assessment Scope
│   ├── 6.1 Detection (DE-1 to DE-3)
│   ├── 6.2 Response (RS-1 to RS-4)
│   └── 6.3 Recovery (RC-1 to RC-4)
├── 7. Manage Pillar Assessment Scope
│   ├── 7.1 Governance (GV-1 to GV-5)
│   ├── 7.2 Risk (RK-1 to RK-3)
│   └── 7.3 Compliance (CO-1 to CO-4)
├── 8. Cross-Cutting Disciplines
│   ├── 8.1 Automate
│   └── 8.2 Visualize
├── 9. Schedule and Deliverables (RK-1.5.1)
└── Appendix: Assessment Data
    ├── Control-to-Procedure Assignment Matrix, drawn from the SCTM (RK-1.5.1)
    ├── Local Assessment Procedures, for tailored and overlay controls (RK-1.5.1)
    ├── Sample Sets (RK-1.5.1)
    └── Evidence Request List (RK-1.5.1)
```

---

## Full Inventory (Unfiltered)

This section lists everything the consolidated list above rolls up or excludes, including every dashboard, registry, log, and technical artifact, organized by focus area with no filtering.

### Identity (ID)
Account Management Plan (AMP) · AMP-to-Configuration Variance Report · Identity Assurance Level (IAL) Determination Criteria · Status Taxonomy and Marking Convention · Re-Proofing Trigger Conditions · Proofing, Verification, and Binding Record · External Certificate Authority / Cross-Certification Trust List · Tier 0/Local Administrator Credential Rotation Cadences · Entitlement Catalog · Identity/Access Posture Dashboard · Access Review Scope and Objectives Record · Access Review Campaign Records · Approved Authenticator Types and Permitted Use Record · Assurance-Level-to-Resource-Sensitivity Mapping · Fallback/Step-Up Authenticator Policy · Password Security Requirements · OT/Legacy Authentication Compensating Controls Document · System Use Notification Banner · PIV-Denied and Degraded-Connectivity Fallback Procedures · SSO Federation Plan · Default Permissions Baseline · Adaptive, Risk-Based Access Policy · Session Risk Scoring Inputs/Thresholds Record · Session and Token Lifetime Policy · Service Account Provisioning Process Record · Agent Identity Registration Process · External Tool-Provider Registry · Tool-Provider Catalog Baseline · Client Application Certificate Trust Configuration · Developer Workflow for Secrets · Secret Rotation Cadence Record · Remediated OT/Legacy Devices and Exceptions Record · Constrained-Device Certificate Lifecycle Record · OT Credential Rotation Schedule · Privileged Role Catalog / GBAC Baseline · Administrative Tier Model and Tier Assignments · Time-Bound Role Eligibility and Duration Policy · Emergency Account Custody and Retrieval Procedures · Privileged Session Recording · Maintenance Window Schedule · Window Extension and Escalation Process Document · Maintenance Session Recording · Post-Maintenance Access Review Record · Emergency Access Test Cadence and Results Record · Vendor Support Access Policy · Unauthenticated Action Inventory · Two-Person Integrity Designated Actions List · Address Confirmation Record · NSS PKI Hardware Token Records · Identifier Reuse Period · Separation of Duties Conflict List · Remote Privileged Access Needs and Rationale

### Device and Infrastructure (DI)
Configuration Management Plan (CMP) · Vulnerability and Patch Management Plan (VPMP) · Asset Inventory Record · Asset Inventory Dashboard · Enrolled-Account Register · Tagging Framework · Change Record · Secure Decommissioning Procedures · Orphaned Resource Findings/Disposition Record · End-of-Life/End-of-Support Refresh Justification Record · Architecture Frameworks · Configuration Frameworks · Infrastructure-as-Code (IaC) Templates · Virtual Desktop Golden Image · Virtual Machine Golden Images · Container Golden Images · Container Orchestration Secure Baseline · BMC Hardening Baseline · Cloud Storage Secure Baseline · Cloud Database Secure Baseline · On-Premises Storage Secure Baseline · On-Premises Database Secure Baseline · Cloud Platform Services Secure Baseline · Secure Application Baseline · OT/ICS Vendor Hardening Guide · Compensating Control Baseline (OT/Legacy) · Firmware Version and Patch-Level Baseline · BYOD Posture Determination Record · Device Compliance Policy · Service Restriction Policy · Compute Configuration Compliance Dashboard · Storage Configuration Compliance Dashboard · Platform/Application Configuration Compliance Dashboard · Exception and Risk Acceptance Record · Application Allowlist · Custom File Indicators (IOC set) · Custom Network Indicators (IOC set) · IT Maintenance Procedures · Maintenance Records · Approved Maintenance Tool List · Support Agreements and Spares Record · Software License and Usage Record · High-Risk Travel Device Configuration and Return Inspection Record

### Network and Environment (NE)
Firewall and Routing Configuration Baseline · Network Device Hardening Baseline · Network Topology Design · Subnet Allocation and Segmentation Plan · Communication Requirements Map / Approved-Flow Baseline · Micro-Segmentation Allow/Deny Ruleset · Zone-and-Conduit Model · Security Level Target (SL-T) Assignments · NAC Device Compliance/Posture Policy · Wireless Access Policy · Hub-and-Spoke Cloud Network Topology Design · Firewall Policies and Filtering Rules · WAF Rule Set / Policy Configuration · API Protection Policy · Unidirectional Gateway Boundary and Direction Map · Diode Permitted Data Flow/Protocol List · Transfer Audit Log (Cross Domain Solution) · Allowed Function Code/Command Allow-List · Ports, Protocols, and Services Matrix (PPSM) · Approved PPS Baseline · Network Security Posture Dashboard · DNS Firewall Rule Set · Secure DNS Deployment Standard/Guidelines · OT/Legacy Segment Traffic Baseline Profile · GNSS/PNT Signal Profile · Cross-Domain Media Transfer Log · Access Point Registration and Connection Approval · Remote-Access Credential Management Record

### Application (AP)
Application Security Plan (ASP) · Capability Gap Register · Capability Roadmap · Provisional Project/Intake Record · Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire · Control-to-Requirement Traceability Mapping · Non-Functional Security Requirements Specification · Security Requirements Baseline · Threat Modeling Methodology Standard · Threat Model Repository · Threat Model · Secure Coding Standard · Approved Component and Paved-Road Template Catalog · SAST False-Positive Suppression Baseline · License Acceptance Policy · Component Provenance Admissibility Criteria · External Runtime Service Dependency Inventory · Adversarial/Red-Team Code Review Process Document · High-Risk Change Identification Criteria · SBOM (Software Bill of Materials) · VEX (Vulnerability Exploitability eXchange) Statement · Vendor SBOM · Vendor VEX Statement · Image Signature and Attestation · Base Image Lineage Report · IaC Misconfiguration Baseline · Hardening Exception and Waiver Record · Sensitive Path List · Policy-as-Code Rule Set · Build Provenance Attestation (SLSA) · Live Data Use Approval Record · ASD STIG Checklist Mapping · Branch Protection Compliance Report · Signed Release Manifest · Approver and Reviewer Audit Log · Runtime Security/Configuration Baseline · Risk Scoring Model Definition · Risk Acceptance/Exception Record (Threshold Override) · Feature Flag Change Record · Application Registration/Inventory Record · Architecture Risk Register · STIG Finding Register · Trusted Registry ConMon Report · Registry Hygiene Report · Deployment Inventory Report · Unified Vulnerability Dashboard · Runtime API Inventory · Runtime Secrets Inventory · RASP Detection and Blocking Policy · Vulnerability Disclosure Policy · Compliance Evidence Export Package (OSCAL) · Image Signing Key Arrangement

### Artificial Intelligence (AI)
AI/ML Security Plan (AISP) · AI Cyber T&E Plan and Report (per use case) · Operational Adversarial Re-Test Addenda · Model Assessment Evidence Annex · Provisional Use-Case Record · Self-Reported AI Risk and Data Profile Questionnaire · Privacy Requirement Set · Differential Privacy/Anonymization Requirement Specification · Model Architecture/Vendor Selection Criteria · Model Risk Assessment · Selection Justification Documentation · Approved AI Component Catalog · New Component Request Process · Model Source/Provenance Record · Robustness Acceptance Criteria and Testing Scope · AI-Specific Threat Taxonomy · AI Threat Model · Threat-Model-Finding Backlog Items · OT-Adjacent AI Prohibited Use Case Policy · OT-Adjacent AI Risk Assessment · AI/OT Boundary Isolation Architecture · Human Authorization Gate Log · Approved Training Data Source Registry · Poisoned Sample Quarantine Record · Approved Labeling Source/Pipeline Registry · Dataset Snapshot · Dataset Lineage Record · Experiment/Run Record · Signed/Hashed Reference Model Checkpoint · Signed Training Pipeline Definitions · Ruleset Tuning / Accepted-Finding Baseline · Training Infrastructure Misconfiguration Policy Baseline · Misuse/Abuse Case Scenario Document · Signing Key Management Record · Signed Training Artifacts · AI-BOM (AI Bill of Materials) · Training Job Audit Log · Dependency Update/Patch Policy · Registered Feedback Submitter List · Third-Party Model API Data Governance Record · Retrieval Corpus Access Control and Source Trust Boundary Definition · System Prompt Inventory · System Prompt Change Records · Content/Harm Policy Category Definitions · Model Watermark Release Register · Signed Offline Model Package · Jailbreak Prompt Corpus · Prompt Injection Test Suite · Poisoning Susceptibility Curve / Detection-Floor Record · Out-of-Distribution (OOD) Test Set · Red Team Exercise Scope and Rules of Engagement · Red Team Finding Tracked Items · Model Card · Consolidated Validation Report · Validation Report Sign-Off / Gate Decision Record · Model Card Sign-Off Record · Red-Team Findings Sign-Off / Residual-Risk Record · Risk Acceptance and Approval Log · Rollback Readiness Sign-Off Record · AI/ML Model Registry / Authoritative Model Inventory Entry · Model Inventory Record Enrichment · Approved Optimization Technique Catalog · Optimization Event Registry Record · Model Health/Performance Dashboard · Canary Prompt Suite · Registry Retention Policy Compliance Report · Model Disposal Policy · Per-Model Disposal Asset Inventory · Model Decommissioning Completion Record

### Data (DA)
Data Management Plan (DMP) · Key Management Plan (KMP) · Classification Labels / Classification Inventory · Attribute and Policy Schema · Data Source/Origin Register · Provenance Ledger / Provenance Metadata Record · DLP Policy/Rule Set · Data Security Posture Dashboard · DRM Policy Classification Mapping · Media Protection Policy and Procedures · Media Marking and Labeling Procedures · Removable Media Handling and Transport Controls · Media Sanitization and Destruction Procedures · Media Downgrading Procedures · Data Retention and Disposition Schedule · Classification-Label-to-Encryption-Policy Mapping · Minimum TLS Version/Cipher Suite Policy · TLS Certificates · File Transfer Audit Log · Customer-Managed-Key Adoption Decision/Requirements · Data Classification-to-Key-Ownership-Tier Mapping · FIPS 140-Validated Module Inventory · Approved Cryptographic Algorithm/Protocol Baseline · Cryptographic Inventory for PQC Migration · CNSA 2.0 Algorithm Transition Plan · Crypto-Agility Design Requirements · Vault Service Tier Selection · Key Escrow and Recovery Procedures · Key Access Monitoring Log · Certificate Profiles and Issuance Policy · Certificate Inventory and Dashboard · Revocation Procedures · NSA-Approved Cryptography (Type 1/CSfC) Use Record · Key Compromise Response and Destruction Procedures

### Detection (DE)
Detection Coverage Assessment · Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard · Custom XDR/Platform-Native Detection Rule Set · Detection-Rule-as-Code Repository · Indicator of Compromise (IOC) Feed · Hunt Hypothesis Backlog · Hunt Execution Record · Planted Token/Honeytoken Inventory · Behavioral Baseline Profile (UEBA) · Identity Security Posture Score · Anomaly Alert Triage and Escalation Workflow · Structured Application Log Schema · SIEM Operational Dashboards · Security Alert and Detection Data Retention/Archival Policy · User Activity Monitoring Policy · User Activity Monitoring Review and Referral Records · Alert Suppression and Tuning Record · IOC Confidence Tiers and Aging Rules · Behavioral Risk Scoring Thresholds · Unlogged Identity Change Classes · Identity Log Retention Period · Data Plane and Database Audit Scope · Script-Block Logging Scope · WAF Payload Capture Bound · Network Flow Log Scope · OT/Legacy Telemetry Scope · Log Administration Duty Separation · Audit Storage Full Behavior (Overwrite or Halt) · Time Drift Tolerance · Alert Triage and Disposition Procedure

### Response (RS)
Incident Response Plan (IRP) · Cloud Platform-Native Incident Response Runbooks · AI/ML Incident Runbooks · Incident Response Team Structure Record · Response Capability Resourcing and Management Support Record · Role-Specific Incident Response Training Curriculum · AI Incident Escalation Path / Model Owner Accountability Record · Tabletop Exercise Scenario Packets · Exercise Findings and Plan Update Tracking Log · Security Contact Records · Regulatory/AO Incident Reporting Workflow and Timelines Document · Report Template(s) · External Stakeholder and Authority Notification Procedures · Cross-Organization Correlation and Incident Information Sharing Procedure · Incident Record/Ticket · Preserved Investigative Queries and Result Sets · Event Timeline / Entity Relationship Views · Evidence Store / Immutable Evidence Repository · Evidence Custody Record (Chain of Custody) · Evidence Retention Terms and Legal-Hold Trigger Criteria · Forensic Analysis Findings · Business Impact Classification Scheme · Severity Scoring Model · AI Incident Type Taxonomy and Severity Mapping · Incident Response Metrics Dashboard · Incident Response Metrics Definition Record · SOAR Playbooks · OT/Safety-Critical Asset Containment-Action Risk Classification · Human Approval Workflow Routing and Fallback Procedure · Pre-Approved Manual Containment Runbook · Automated Response Action Classification and Approval Workflow · Spillage Reporting and Authority Notification Procedure · Sanitization Verification Record · Lessons-Learned Improvement Tracking Log · Lessons Learned Review Framework · Cyber Defense Service Provider Agreement and Responsibility Division · Provider Advisory and Assistance Integration · PII Breach Response Procedures

### Recovery (RC)
Contingency Plan (CP) · Contingency Roster and Contact Information · Contingency Information Sharing and Disclosure Procedures · Backup Coverage Baseline · Backup Coverage Gap Analysis · OT Asset Firmware and Configuration Version Archive · OT Backup Restoration Coordination Agreement · Backup Policy Definition/Scope-Retention Standard · Backup Immutability/Retention-Lock Configuration · Backup Geographic Redundancy Configuration · Backup/DR Posture Dashboard · Backup Policy/Retention Compliance Report · Destructive Backup Operation Request Record · RTO/RPO Determination per Recovery Tier · Recovery Testing Strategy · DR Exercise Findings Log · Alternate Processing/Work Site Agreement · Alternate Telecommunications Service Agreement · Manual Operational Procedure Documentation · Fallback Trigger Criteria and Activation Authority Document · Restoration and Return-to-Service Record · Backup Key Rotation and Escrow Arrangement

### Governance (GV)
Security Architecture and Design Document (SADD) · Security Implementation Plan · System Security Plan (SSP) · Categorization and Control Selection Document (CCSD) · System Interconnection Agreements (ISA/MOU/MOA) · Authorization to Operate (ATO) Package · Security Controls Traceability Matrix (SCTM) · Security Impact Analysis (SIA) Records · Risk-Based Reauthorization Trigger Criteria · Periodic Authorization Status Report · Security Policy Framework · Policy-to-Control Mapping · Policy Taxonomy and Scope/Applicability Statements · Responsibility Matrix (RACI) · ISSO/ISSM Appointment Letters · Appointment Letter Register · Governance and Steering Committee Charter · Governance Decision/Action Item Log · Security Program Metrics/Posture Dashboard · Configuration Control Board (CCB) Charter · Board Decision and Escalation Log · Zero Trust Maturity Assessment · Zero Trust Roadmap · Policy Repository · Policy-as-Code · Policy Exception Register · Exception Trend Report · Training Completion Records · Rules of Behavior and Acceptable Use Policy · User Acknowledgment Record · Supply Chain Risk Management Plan (SCRM) · SCRM Team and Roles · Vendor Security Questionnaire/Assessment Process · Vendor Risk Tiering Criteria · Vendor Assessment Findings Register · Standard Security Clause Library · Supply Chain Risk Assessment Methodology · Software/Hardware Supply Chain Risk Assessment · Critical Component/Vendor Dependency Mapping Methodology · Critical Component/Vendor Dependency Map · Supply Chain Risk Finding Register · Trusted Supplier and Authorized Reseller Sourcing Requirements · Counterfeit and Tamper Detection Indicator Set · Firmware Sourcing-and-Verification Requirement · Firmware Provenance Record · Component Disposal and Sanitization Policy · Component Disposal and Sanitization Verification · Third-Party Application Registry · AI/ML Use Case Inventory · Risk Tiering Methodology and Criteria · AI Program Architecture and Trust Zone Map · MITRE ATLAS Program-Level Threat Ranking · Responsible AI Policy · Principle-to-Control Mapping (AI) · AI/ML Governance Review Board Charter · Review Board Decision/Condition Tracking Record · AI/ML Governance Posture Report · AI/ML Regulatory/Framework Requirement Map and Gap Analysis · Control-to-Requirement Traceability Record (AI) · Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow · Third-Party Model Registry · AI/ML Vendor/Model Risk Escalation and Remediation Register · Interim Authorization to Test (IATT) Decision · Package Accuracy Attestation · Provider Authorization Records and Customer Responsibility Matrices · Reciprocity and Joint Authorization Terms · CUI Protection Requirements for External Systems · Authorization Boundary Definition · Cyber Workforce Role Coding and Qualification Record

### Risk (RK)
Risk Assessment Methodology · Risk Appetite and Tolerance Statement · Tolerance-to-Acceptance-Authority Tier Table · Risk Register · Enterprise Risk Posture Dashboard · Security Assessment Plan · Security Assessment Report (SAR) · Risk Assessment Report (RAR) · Plan of Action and Milestones (POA&M) · Emerging Technology Watch List · Threat Intelligence Program Charter · Threat Landscape Monitoring Methodology · Threat Actor/Campaign Tracking Register · Threat Landscape Assessment Report · Enterprise Remediation Ranking Model · Business Impact Analysis (BIA)

### Compliance (CO)
Regulatory/Framework Requirement Inventory · Regulatory Landscape Monitoring Process · Requirement-to-Control Mapping and Gap Analysis Methodology · Requirement-to-Control Mapping / Gap Analysis Register · Compliance Status Store · Program Evidence Repository · Compliance Posture Dashboard · Continuous Monitoring Plan (ConMon) · Control Assessment Calendar Methodology and Assessor Assignment/Independence Criteria · Control Assessment Calendar/Cadence · Assessment Completion Tracking · Security Control Assessment Scope and Methodology Definition · Security Control Assessment Determination Record · Internal Audit Charter and Schedule Methodology · Audit Schedule/Cadence · Audit Findings Tracking · External Audit Intake and Evidence-Packaging Coordination · External Audit Intake Record · External Audit Response Package · External Audit Findings Tracking · Privacy Program Charter and Policy · Privacy Roles and Data Steward Assignments · PII Accuracy and Correction Request Handling Process · Personally Identifiable Information (PII) System/Collection Inventory · PII Accuracy and Correction Request Records · PIA Trigger Criteria and Intake Process · Privacy Impact Assessment (PIA)

---

## Detailed Reference

The sections below explain each artifact, namely what it contains, which capability or outcome produces it, and how it relates to the governing plans. Use the checklist above for a quick scope pass, and use this section to learn what a given artifact actually is.

## Cross-Cutting Governing Plans and Packages

Nearly every other entry in this inventory feeds into these artifacts. Most are plan-type deliverables, which the framework names with a trailing acronym, such as `account management plan (amp)`. The rest form the authorization package chain that Governance's GV-5 capability assembles from every other pillar's outputs.

| Artifact | Owning Focus Area | What it consolidates |
|---|---|---|
| **Account Management Plan (AMP)** | Identity (ID-5) | Assurance-level criteria, authenticator and session policy, service-account and OT credential rotation, privileged-elevation eligibility, and emergency-access procedures, covering nearly every ID-1 through ID-4 determination |
| **AI/ML Security Plan (AISP)** | Artificial Intelligence (AI-10) | ML-specific threat taxonomy, robustness testing scope and Cyber T&E methodology, approved-component and approved-optimization criteria, misuse and abuse scenarios, training-infrastructure hardening baseline, certification risk-scoring model, and disposal policy. These are the standards-type determinations from AI-1 through AI-9, and the plan is the AI counterpart to Application's ASP |
| **Application Security Plan (ASP)** | Application (AP-6) | Non-functional security requirements, threat modeling methodology, secure coding and component standards, license and provenance criteria, release risk-scoring, and runtime hardening and disclosure policy. These are the standards-type determinations from AP-1 through AP-5 |
| **Configuration Management Plan (CMP)** | Device and Infrastructure (DI-6), shared with Network and Environment and Detection | Provisioning, change control, decommissioning, compliance, service-restriction, and endpoint-protection determinations across DI-1 through DI-5. Network and Environment and Detection have no configuration management plan of their own, so it also records Network and Environment's baselines, designs, and access control policy, and Detection's record-tiering, archive-retention, and alert-retention determinations |
| **Vulnerability and Patch Management Plan (VPMP)** | Device and Infrastructure (DI-7) | Remediation SLAs, prioritization criteria, staged-rollout/rollback rules, exception workflow for vulnerability and patch management program-wide, including AI/ML-specific dependency patching and fielded-application dependency patching |
| **Key Management Plan (KMP)** | Data (DA-3) | Algorithm baselines, key ownership and hierarchy, rotation cadences, escrow and recovery, certificate and revocation policy, and vault tier and access arrangements. It also records the TLS, remote-access, DNS-signing, and TT&C key material across Network and Environment |
| **Data Management Plan (DMP)** | Data (DA-1) | Classification scheme/inventory, attribute/ABAC schema, DLP rules, rights-management mapping, retention/disposition schedule |
| **Incident Response Plan (IRP)** | Response (RS-4) | Team structure and authorities, resourcing and management support, reportable-incident definitions and deadlines, severity model, evidence-handling and retention terms, OT and safety-critical containment rules, automated-response approval workflow, spillage notification paths, response metrics, and lessons-learned review framework. Detection has no governing plan of its own, so it also records Detection's anomaly alert triage and escalation workflow |
| **Contingency Plan (CP)** | Recovery (RC-4) | Essential functions, critical assets, contingency roster and contact information, RTO/RPO and restoration priorities, coverage baseline, backup policy and protection, tested restoration procedures, manual fallbacks, alternate site/telecom arrangements, coordination and information-sharing procedures |
| **Continuous Monitoring Plan (ConMon)** | Compliance (CO-2) | Metrics, monitoring and assessment frequencies, security-status reporting cadence and recipients, and assessment procedures, approved by the AO |
| **Supply Chain Risk Management Plan (SCRM)** | Governance (GV-3) | SCRM team and roles, vendor assessment criteria and risk tiering, contract clause standards, supply chain risk assessment methodology, critical-dependency mapping, sourcing/inspection/firmware-verification/disposal requirements |
| **Security Architecture and Design Document (SADD)** | Governance (GV-5) | The RMF "Step 2.5" design artifact and the SABER's own primary output, grouping tailored controls into subsystems and architecture decisions |
| **Security Implementation Plan** | Governance (GV-5) | The tool/product/service chosen to implement each SADD outcome, environment tailoring, accountable team, rollout sequence |
| **System Security Plan (SSP)** | Governance (GV-5) | System boundary/context, role holders, information types, categorization, baseline/overlays, per-control implementation statements |
| **Security Controls Traceability Matrix (SCTM)** | Governance (GV-5) | Every tailored control/enhancement mapped to its implementation, provider, inheritance status, and evidence |
| **Security Impact Analysis (SIA) Records** | Governance (GV-5) | Per-change determination of security and privacy impact on the authorized system, its significance against the reauthorization criteria, and post-change verification of affected controls |
| **Authorization to Operate (ATO) Package** | Governance (GV-5) | Versioned compilation of every artifact the AO requires (SSP, categorization, assessment and risk reports, POA&M, interconnection agreements), assembled by Authorization Package Compilation, and called the Body of Evidence (BOE) under JSIG |
| **Security Assessment Plan** | Risk (RK-1) | Controls and enhancements to be assessed, assessment procedures, and environment, team, and role assignments, approved by the AO |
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
- **Account Management Plan (AMP)**: see cross-cutting table above
- **AMP-to-Configuration Variance Report**: comparison of live identity-platform/PAM configuration against AMP-documented determinations

**ID-1: Identity Platform and Management**
- Identifier Reuse Period (in AMP)
- Identity Assurance Level (IAL) Determination Criteria (in AMP)
- Status Taxonomy and Marking Convention (in AMP): contractor/foreign-national/non-organizational-user markings
- Re-Proofing Trigger Conditions (in AMP)
- Proofing, Verification, and Binding Record
- External Certificate Authority / Cross-Certification Trust List
- Tier 0/Local Administrator Credential Rotation Cadences (in AMP)
- Entitlement Catalog
- Identity/Access Posture Dashboard: entitlement sprawl, access-review completion, orphaned/dormant account counts
- Access Review Scope and Objectives Record (in AMP)
- Access Review Campaign Records: reviewer keep-or-revoke decisions with justification

**ID-2: User Identity Protection**
- Approved Authenticator Types and Permitted Use Record (in AMP)
- Assurance-Level-to-Resource-Sensitivity Mapping (in AMP)
- Fallback/Step-Up Authenticator Policy (in AMP)
- Password Security Requirements (in AMP): composition, breached-password screening, lifecycle per NIST SP 800-63B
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
- Agent Identity Registration Record (in AMP): per-agent owning team, purpose, model, authorized tools/data
- External Tool-Provider Registry
- Tool-Provider Catalog Baseline (hash/signed)
- Client Application Certificate Trust Configuration (in AMP)
- Developer Workflow for Secrets (in AMP)
- Secret Rotation Cadence Record (in AMP)
- Remediated OT/Legacy Devices and Exceptions Record (in AMP)
- Constrained-Device Certificate Lifecycle Record (in AMP)
- OT Credential Rotation Schedule (in AMP)

**ID-4: Privileged Access Management**
- Separation of Duties Conflict List (in AMP)
- Remote Privileged Access Needs and Rationale (in AMP)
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
- **Configuration Management Plan (CMP)**: see cross-cutting table above
- **Vulnerability and Patch Management Plan (VPMP)**: see cross-cutting table above

**DI-1: Asset Management**
- Asset Inventory Record
- Asset Inventory Dashboard: coverage, drift, unmanaged/unauthorized devices
- Enrolled-Account Register: governed cloud subscriptions/accounts/projects
- Tagging Framework (tag taxonomy): owner, environment, data classification, mission criticality, recovery tier, boundary, exposure, EOL/EOS dates

**DI-2: Asset Lifecycle**
- Change Record: review, approval, risk assessment, test evidence, post-change validation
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
- Device Compliance Policy: disk encryption, passcode complexity, OS/patch level, jailbreak/root status, required agents
- Service Restriction Policy: permitted/prohibited services, ports, protocols
- Compute Configuration Compliance Dashboard
- Storage Configuration Compliance Dashboard
- Platform/Application Configuration Compliance Dashboard
- Exception and Risk Acceptance Record

**DI-5: Endpoint Security**
- Application Allowlist
- Custom File Indicators (IOC set): hashes, YARA rules, file attributes
- Custom Network Indicators (IOC set): malicious IPs, domains, URLs, traffic signatures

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
- Remote-Access Credential Management Record (in KMP)
- Hub-and-Spoke Cloud Network Topology Design
- Firewall Policies and Filtering Rules
- WAF Rule Set / Policy Configuration
- API Protection Policy
- Incident Response Plan reference: remote-access session disconnect authority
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

*(Network and Environment relies heavily on the CMP and KMP to record the baselines and key material above. See the cross-cutting table.)*

---

### Application (AP)

**AP-6: Application Security Planning** (governing capability)
- **Application Security Plan (ASP)** (AP-6.1): see cross-cutting table above. It consolidates the standards-type determinations below (Non-Functional Security Requirements Definition, Threat Modeling Methodology Standard, Secure Coding Standard, Approved Component and Paved-Road Template Catalog, License Acceptance Policy, Component Provenance Admissibility Criteria, Runtime Configuration Baseline, Risk Scoring Model Definition, RASP Detection and Blocking Policy, Vulnerability Disclosure Policy) into one governing, AO-facing document, the role the AMP plays for Identity and the CMP and VPMP play for Device and Infrastructure. The Sensitive Path List (AP-2.18.1) stays out, though it sounds like a standard. Its control type is Technical, and it is a pull-request detection mechanism rather than a policy document, the same reason AI-10 excludes AI-8.9's content filtering.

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
- Image Signing Key Arrangement (in KMP)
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
- Architecture Risk Trend Report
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
- **AI/ML Security Plan (AISP)** (AI-10.1): see cross-cutting table above. It consolidates the standards-type determinations below (Approved AI Component Catalog, AI-Specific Threat Taxonomy, Robustness Acceptance Criteria and Testing Scope, OT-Adjacent AI Risk Assessment Gate, Misconfiguration Policy Baseline, Misuse/Abuse Case Scenario Definition, Model Release Risk Scoring Definition, Approved Optimization Technique Catalog, Model Disposal Policy) into one governing, AO-facing document, the AI counterpart to Application's ASP. It differs from the AI/ML Governance Posture Report (GV-4.4.4), since the AISP documents secure-development *standards* while the posture report describes governance-process *state*, such as use-case tiers and review board backlog. The two share no source content. The OT-adjacent AI *prohibited-use-case policy* is a governance boundary, so it lives in the AI/ML Governance Charter instead.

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
- **Model Card**: intended/out-of-scope uses, evaluation and robustness results, known limitations, data characteristics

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
- **Data Management Plan (DMP)**: see cross-cutting table above
- **Key Management Plan (KMP)**: see cross-cutting table above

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
- Key Compromise Response and Destruction Procedures (in KMP)
- FIPS 140-Validated Module Inventory
- Approved Cryptographic Algorithm/Protocol Baseline (in KMP)
- Cryptographic Inventory for PQC Migration (in KMP)
- CNSA 2.0 Algorithm Transition Plan (in KMP)
- Crypto-Agility Design Requirements (in KMP)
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
- Alert Suppression and Tuning Record (in CMP)
- IOC Confidence Tiers and Aging Rules (in CMP)
- Behavioral Risk Scoring Thresholds (in CMP)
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
- Unlogged Identity Change Classes (in CMP)
- Identity Log Retention Period (in CMP)
- Data Plane and Database Audit Scope (in CMP)
- Script-Block Logging Scope (in CMP)
- WAF Payload Capture Bound (in CMP)
- Network Flow Log Scope (in CMP)
- OT/Legacy Telemetry Scope (in CMP)
- Structured Application Log Schema

**DE-3: SIEM Platform**
- Log Administration Duty Separation (in CMP)
- Audit Storage Full Behavior (Overwrite or Halt) (in CMP)
- Time Drift Tolerance (in CMP)
- Alert Triage and Disposition Procedure (in IRP)
- SIEM Operational Dashboards
- Tiered Storage Boundary Determination (in CMP)
- Long-Term/Archive Retention Period Determination (in CMP)
- Security Alert and Detection Data Retention/Archival Policy (in CMP)

---

### Response (RS)

**RS-4: Incident Response Planning** (governing capability)
- **Incident Response Plan (IRP)**: see cross-cutting table above
- PII Breach Response Procedures (in IRP)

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
- **Contingency Plan (CP)**: see cross-cutting table above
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
- Backup Key Rotation and Escrow Arrangement (in KMP)
- Backup Immutability/Retention-Lock Configuration (in CP)
- Backup Geographic Redundancy Configuration (in CP)
- Destructive Backup Operation Request Record

**RC-3: Recovery Readiness**
- RTO/RPO Determination per Recovery Tier (in CP)
- Recovery Testing Strategy (in CP)
- DR Exercise Findings Log
- Alternate Processing/Work Site Agreement (in CP)
- Alternate Telecommunications Service Agreement (in CP)
- Manual Operational Procedure Documentation (in CP)
- Fallback Trigger Criteria and Activation Authority Document (in CP)
- Restoration and Return-to-Service Record

---

## Manage Pillar

### Governance (GV)

**GV-5: Authorization Management** (governing capability for the authorization package chain)
- **Security Architecture and Design Document (SADD)**
- **Security Implementation Plan**
- **System Security Plan (SSP)**
- Categorization and Control Selection Document (CCSD)
- Authorization Boundary Definition (in CCSD)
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
- Cyber Workforce Role Coding and Qualification Record (in Governance Program Charter)
- Security Policy Framework (tiered policy/standard/procedure hierarchy)
- Policy-to-Control Mapping
- Policy Taxonomy and Scope/Applicability Statements
- Responsibility Matrix (RACI)
- ISSO/ISSM Appointment Letters
- Appointment Letter Register
- Governance and Steering Committee Charter
- Governance Decision/Action Item Log
- Security Program Metrics/Posture Dashboard (Leadership Reporting): aggregates the risk register, POA&M, compliance status, and the Governance focus area's own AI/ML Governance Posture Report, alongside the Operate pillar's detection/response feeds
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
- **Supply Chain Risk Management Plan (SCRM)**: see cross-cutting table above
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
- Firmware Provenance Record *(recorded in Device and Infrastructure's device inventory, not the SCRM)*
- Component Disposal and Sanitization Policy (in SCRM)
- Component Disposal and Sanitization Verification (record)
- Third-Party Application Registry (in SCRM appendix)

**GV-4: AI/ML Governance**
- AI/ML Use Case Inventory *(in AI/ML Governance Charter, with the intake methodology in the body and the populated register in the appendix)*
- Risk Tiering Methodology and Criteria (document) *(in AI/ML Governance Charter)*
- AI Program Architecture and Trust Zone Map *(in AI/ML Governance Charter)*
- MITRE ATLAS Program-Level Threat Ranking (report) *(in AI/ML Governance Charter, with the ranking approach in the body and the completed output in the appendix)*
- Responsible AI Policy *(in AI/ML Governance Charter)*
- Principle-to-Control Mapping (AI) *(in AI/ML Governance Charter)*
- AI/ML Governance Review Board Charter *(in AI/ML Governance Charter)*
- Review Board Decision/Condition Tracking Record *(in AI/ML Governance Charter appendix)*
- **AI/ML Governance Posture Report** (GV-4.4.4): a maintained markdown record in the program's security repository, exported to PDF on a committed cadence and delivered to the AO. It rolls up the AI/ML Use Case Inventory's tier counts, the Review Board's decision backlog and condition-closure status, open AI/ML vendor and model risk assessment findings, open AI/ML regulatory mapping gaps, and one per-model inventory spanning self-hosted and vendor-hosted models. It feeds GV-1.4.4's Security Program Metrics/Posture Dashboard as its AI/ML slice, alongside the Risk focus area's Enterprise Risk Posture Dashboard and the Compliance focus area's Compliance Posture Dashboard. *(It is the AI/ML Governance Charter's closing section, refreshed periodically.)*
- AI/ML Regulatory/Framework Requirement Map and Gap Analysis *(in AI/ML Governance Charter, holding only the narrative determination and named gaps, while the row-level crosswalk joins Compliance's Regulatory Compliance Mapping register)*
- Control-to-Requirement Traceability Record (AI) *(in AI/ML Governance Charter appendix as a pointer note only: the record itself lives in the program's OSCAL/SSP tooling, reconciled against the SCTM)*
- Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow *(in AI/ML Governance Charter)*
- Third-Party Model Registry *(in the AI/ML Governance Charter's Posture Report, GV-4.6.3, covering the CM-8 slice for vendor-hosted and supplier-delivered models)*
- AI/ML Vendor/Model Risk Escalation and Remediation Register *(in AI/ML Governance Charter appendix)*

---

### Risk (RK)

**RK-1: Risk Assessment and Treatment** (governing capability)
- Risk Assessment Methodology *(in Risk Management Program Charter)*
- Risk Appetite and Tolerance Statement *(in Risk Management Program Charter)*
- Tolerance-to-Acceptance-Authority Tier Table *(in Risk Management Program Charter appendix: rationale narrative stays in the body)*
- **Risk Register**: see cross-cutting table above
- Enterprise Risk Posture Dashboard
- **Security Assessment Plan**: see cross-cutting table above
- **Security Assessment Report (SAR)**: see cross-cutting table above
- **Risk Assessment Report (RAR)**: see cross-cutting table above
- **Plan of Action and Milestones (POA&M)**: see cross-cutting table above
- Emerging Technology Watch List

**RK-2: Threat Intelligence**
- Threat Intelligence Program Charter *(in Risk Management Program Charter)*
- Threat Landscape Monitoring Methodology *(in Risk Management Program Charter, the watch and reporting approach, distinct from the register and completed reports below)*
- Threat Actor/Campaign Tracking Register *(in Risk Management Program Charter appendix, under Threat Landscape Monitoring, its owning outcome, not the Threat Intelligence Program Charter)*
- Threat Landscape Assessment Report *(in Risk Management Program Charter appendix as completed reports, while the reporting methodology and cadence stay in the body)*

**RK-3: Enterprise Risk Prioritization**
- Enterprise Remediation Ranking Model *(in Risk Management Program Charter)*
- Business Impact Analysis (BIA) *(in Risk Management Program Charter, where the methodology and tiering stay in the body and the per-process results point to the shared Response focus area asset register)*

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
- **Continuous Monitoring Plan (ConMon)**: see cross-cutting table above
- Control Assessment Calendar Methodology and Assessor Assignment/Independence Criteria (in Compliance Program Plan)
- Control Assessment Calendar/Cadence, dated schedule (in Compliance Program Plan appendix)
- Assessment Completion Tracking (in Compliance Program Plan appendix: surfaces via Compliance Posture Dashboard)
- Security Control Assessment Scope and Methodology Definition (in Compliance Program Plan)
- Security Control Assessment Determination Record (in Compliance Program Plan appendix)

**CO-3: Audit Management**
- Internal Audit Charter and Schedule Methodology (in Compliance Program Plan)
- Audit Schedule/Cadence, dated schedule (in Compliance Program Plan appendix)
- Audit Findings Tracking (in Compliance Program Plan appendix: surfaces via Compliance Posture Dashboard)
- External Audit Intake and Evidence-Packaging Coordination (in Compliance Program Plan)
- External Audit Intake Record (in Compliance Program Plan appendix)
- External Audit Response Package, furnished evidence set (in Compliance Program Plan appendix)
- External Audit Findings Tracking (in Compliance Program Plan appendix)

**CO-4: Privacy Compliance**
- **Privacy Program Charter and Policy**: see cross-cutting table above
- Privacy Roles and Data Steward Assignments (in Privacy Program Charter and Policy)
- PII Accuracy and Correction Request Handling Process (in Privacy Program Charter and Policy)
- Personally Identifiable Information (PII) System/Collection Inventory (in Privacy Program Charter and Policy appendix)
- PII Accuracy and Correction Request Records
- PIA Trigger Criteria and Intake Process (document)
- **Privacy Impact Assessment (PIA)**: see cross-cutting table above

---

## Notes

- **Recurring artifacts.** A few artifacts recur by name across domains because they are shared. The SBOM/VEX pair appears in first-party (AP-2.11) and vendor-supplied (AP-2.12) form. The Model Registry is written by AI-6.7 and read or updated by AI-9.6 through AI-9.8. The Risk Scoring Model pattern appears in both Application (AP-4.5) and AI (AI-6.5), since each focus area scores its own release candidates.
- **What is excluded.** Continuous telemetry and log streams with no discrete maintained document, such as control-plane logs, flow logs, DNS query logs, and host logs, are collection outputs rather than artifacts. Activities that only perform a procedure or enforce a setting with no named deliverable, such as rate limiting, egress allow-listing, and encryption at rest, are excluded by the same test.
- **Scale.** This inventory spans roughly 261 distinct artifacts (excluding the 24 cross-cutting governing plans/packages counted once each), drawn from all twelve focus area files across the framework's three pillars.
- **Program-wide plans versus the SSP.** The ASP and AISP hold program-wide engineering standards, while the SSP is per-system. Folding the standards into the SSP would split one source of truth across systems, which is the problem the AMP, CMP, and DMP family exists to prevent. The AISP's SA-15 (partial) claim covers only the periodic review of the whole process as one package, which no other outcome holds, and it is disjoint by population from the ASP's equivalent claim.
