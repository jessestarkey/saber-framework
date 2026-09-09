# SABER Framework — Artifact Inventory

This is a working inventory of every concrete artifact — a named plan, record, register, report, dashboard, matrix, package, log, inventory, playbook, runbook, policy, procedure, baseline, catalog, or similar tangible deliverable — that the SABER framework's twelve domain files (`02-saber-identity.md` through `13-saber-compliance.md`) call for an outcome or activity to create, maintain, produce, or document.

It is **not part of the rendered SABER book**: it is not listed in `_quarto.yml`'s `chapters:`, the same convention `CONVENTIONS.md` follows for author-facing content that isn't meant for the PDF/DOCX output. It exists to give a PMO ISSE (or anyone scoping a Security Implementation Plan or issue-tracker backlog from the SABER) a single flat list of what actually has to get built and maintained, without reading all ~33,000 lines of domain text.

**Method:** each of the twelve domain files was read in full and every outcome/activity was checked for a named, concrete deliverable. Purely procedural or enforcement-only activities with no named artifact (e.g., "encrypt data at rest," "rate-limit login attempts") were excluded. Governing plan-type deliverables that dozens of individual outcomes deposit determinations into (the AMP, CMP, VPMP, KMP, DMP, IRP, CP, and the authorization-package chain: SADD → Security Implementation Plan → SSP → SCTM → BOE → ATO Package) are called out once in their own section below rather than repeated at every outcome that references them; each such reference is still listed under its owning domain since it names a distinct sub-determination (e.g., "Password Security Requirements, recorded in the AMP").

---

## Consolidated Document List (SCA/AO-Facing)

This is the trimmed list: **plans, policies, charters, formal reports/assessments, letters, agreements, and the inventories/registers/catalogs that stand as records of what the program actually has** — the things an SCA or AO reads as one coherent document, whether narrative or tabular. What's excluded is specifically **dashboards** (live views, not documents), **logs and per-transaction records** (event streams, not records-of-position), and **machine-generated technical artifacts** (SBOMs, signed manifests, hashes, rule sets) — genuinely operational/telemetry outputs rather than authored documentation.

**Two different rules produced this list, and they're worth telling apart:**
1. **RMF/JSIG-named artifacts stay separate no matter what.** SADD, Security Implementation Plan, SSP, SCTM, BOE, ATO Package, ITCSC, System Validation Letter, ISAs, Security Assessment Plan, SAR, RAR, POA&M, Risk Register, PIA, and Periodic Authorization Status Report are each a specifically named artifact an assessor or AO expects to see by that name — merging any of these would break assessor expectations, not just tidy up paperwork. The pre-existing `-1`-family-paired plans (AMP, CMP, VPMP, KMP, DMP, Media Protection Policy) and the domain plans this framework added (ASP, AISP) are already doing real consolidation work and stay as-is too.
2. **Everything else is the SABER's own outcome-level breakdown, not an RMF naming requirement** — dozens of charters, policies, methodologies, and reports that exist as separate outcomes because that's how the framework tracks disjoint NIST control citations, not because real-world practice requires them as separate physical documents. Four of those are bundled below into **proposed compendiums** — grouped by the audience that actually reads them, not by which control they satisfy — the same way the AMP already bundles ~15 unrelated determinations into one file. These are marked *(proposed compendium)* since they're not a literal SABER-native title; the framework's own text still describes each ingredient as its own outcome, this is a document-management choice layered on top, not a framework change.

Every inventory/register/catalog is rolled up under the plan or compendium it most logically belongs with, shown as an **Includes:** line, rather than left as a separate flat entry. A few items are genuinely orphaned, with no governing plan in their domain to roll into (e.g., Detection's Honeytoken Inventory) — those keep their own line. The full, unfiltered inventory is still below for anything this rolled up or excluded.

**A few items below are per-instance, not one-time:** Model Card, AI Threat Model, and Threat Model (per application/change) are produced once per model or per application/change, not once for the whole program — everything else here is a single program-level document.

### Identity (ID)
- **Account Management Plan (AMP)**
    - *Includes:* Identity Assurance Level (IAL) Determination Criteria, Status Taxonomy and Marking Convention, Re-Proofing Trigger Conditions, Tier 0/Local Administrator Credential Rotation Cadences, Entitlement Catalog, Access Review Scope and Objectives Record, Approved Authenticator Types and Permitted Use Record, AAL-to-Resource-Sensitivity Mapping, Fallback/Step-Up Authenticator Policy, Password Security Requirements, OT/Legacy Authentication Compensating Controls Document, PIV-Denied and Degraded-Connectivity Fallback Procedures, SSO Federation Plan, Default Permissions Baseline, Adaptive Risk-Based Access Policy, Session Risk Scoring Inputs/Thresholds Record, Session and Token Lifetime Policy, Service Account Provisioning Process Record, Agent Identity Registration Process, External Tool-Provider Registry, Tool-Provider Catalog Baseline, Client Application Certificate Trust Configuration, Developer Workflow for Secrets, Secret Rotation Cadence Record, Remediated OT/Legacy Devices and Exceptions Record, Constrained-Device Certificate Lifecycle Record, OT Credential Rotation Schedule, Privileged Role Catalog / GBAC Baseline, Administrative Tier Model and Tier Assignments, Time-Bound Role Eligibility and Duration Policy, Emergency Account Custody and Retrieval Procedures, Maintenance Window Schedule, Window Extension and Escalation Process Document, Emergency Access Test Cadence and Results Record, Vendor Support Access Policy, External Certificate Authority / Cross-Certification Trust List

### Device and Infrastructure (DI)
- **Configuration Management Plan (CMP)** *(shared with Network and Environment — see below)*
    - *Includes:* Asset Inventory Record, Enrolled-Account Register, Tagging Framework
- **Vulnerability and Patch Management Plan (VPMP)**

### Network and Environment (NE)
- **Configuration Management Plan (CMP)** *(shared with Device and Infrastructure; Network and Environment has no plan of its own — its architecture, segmentation, and access-control determinations record into this one)*
    - *Includes:* Firewall and Routing Configuration Baseline, Network Device Hardening Baseline, Network Topology Design, Subnet Allocation and Segmentation Plan, Communication Requirements Map / Approved-Flow Baseline, Zone-and-Conduit Model, Security Level Target (SL-T) Assignments, NAC Device Compliance/Posture Policy, Wireless Access Policy, Hub-and-Spoke Cloud Network Topology Design, Firewall Policy/Rule Set, API Protection Policy, Unidirectional Gateway Boundary and Direction Map, Diode Permitted Data Flow/Protocol List, Approved PPS Baseline, Secure DNS Deployment Standard/Guidelines
- **Ports, Protocols, and Services Matrix (PPSM)**

### Application (AP)
- **Application Security Plan (ASP)**
    - *Includes:* External Runtime Service Dependency Inventory, Runtime API Inventory, Runtime Secrets Inventory, Application Registration/Inventory Record, Architecture Risk Register, STIG Finding Register
- **Threat Model** *(per application/change)*

### Artificial Intelligence (AI)
- **AI/ML Security Plan (AISP)**
    - *Includes:* Approved Training Data Source Registry, Approved Labeling Source/Pipeline Registry, AI/ML Model Registry / Authoritative Model Inventory Entry
- **Model Card** *(per model)*
- **AI Threat Model** *(per model)*
- **Risk Acceptance and Approval Log**

### Data (DA)
- **Data Management Plan (DMP)**
    - *Includes:* Classification Labels / Classification Inventory, Data Source/Origin Register
- **Key Management Plan (KMP)**
    - *Includes:* FIPS 140-Validated Module Inventory, Certificate Inventory
- **Media Protection Policy and Procedures**

### Detection (DE)
- **Security Alert and Detection Data Retention/Archival Policy**
- **Planted Token/Honeytoken Inventory** *(orphaned — no governing plan in this domain)*

### Response (RS)
- **Incident Response Plan (IRP)**
    - *Includes:* Security Contact Records

### Recovery (RC)
- **Contingency Plan (CP)**

### Governance (GV)
- **Security Architecture and Design Document (SADD)**
- **Security Implementation Plan**
- **System Security Plan (SSP)**
- **Information Categorization and Selection Checklist (ITCSC)**
- **System Validation Letter**
- **System Interconnection Agreements (ISA/MOU/MOA)**
- **Authorization to Operate (ATO) Package**
- **Body of Evidence (BOE)**
- **Security Controls Traceability Matrix (SCTM)**
- **Periodic Authorization Status Report**
- **Governance Program Charter** *(proposed compendium)*
    - *Includes:* Security Policy Framework (+ Policy-to-Control Mapping, Policy Taxonomy and Scope/Applicability Statements), Responsibility Matrix (RACI), Governance and Steering Committee Charter (+ ISSO/ISSM Appointment Letters, Appointment Letter Register), Configuration Control Board (CCB) Charter, Zero Trust Maturity Assessment, Zero Trust Roadmap, Rules of Behavior and Acceptable Use Policy
- **Supply Chain Risk Management Plan (SCRM)**
    - *Includes:* Vendor Assessment Findings Register, Critical Component/Vendor Dependency Map, Supply Chain Risk Finding Register, Firmware Provenance Record, Software/Hardware Supply Chain Risk Assessment
- **AI/ML Governance Charter** *(proposed compendium — the Posture Report becomes this same document's own periodically-refreshed closing section rather than a separate file)*
    - *Includes:* Risk Tiering Methodology and Criteria (AI), MITRE ATLAS Program-Level Threat Ranking, Responsible AI Policy (+ Principle-to-Control Mapping (AI)), AI/ML Use Case Inventory, Review Board Decision/Condition Tracking Record, AI/ML Regulatory/Framework Requirement Map and Gap Analysis (+ Control-to-Requirement Traceability Record (AI)), AI/ML Governance Posture Report (+ AI/ML Vendor/Model Risk Escalation and Remediation Register)

### Risk (RK)
- **Risk Management Framework** *(proposed compendium)*
    - *Includes:* Risk Assessment Methodology, Risk Appetite and Tolerance Statement (+ Tolerance-to-Acceptance-Authority Tier Mapping), Threat Intelligence Program Charter (+ Threat Actor/Campaign Tracking Register), Threat Landscape Assessment Report, Business Impact Analysis (BIA)
- **Risk Register**
    - *Includes:* Emerging Technology Watch List
- **Security Assessment Plan**
- **Security Assessment Report (SAR)**
- **Risk Assessment Report (RAR)**
- **Plan of Action and Milestones (POA&M)**

### Compliance (CO)
- **Continuous Monitoring Plan (ConMon)**
- **Compliance Program Plan** *(proposed compendium)*
    - *Includes:* Regulatory/Framework Requirement Inventory (+ Requirement-to-Control Mapping / Gap Analysis Register), Internal Audit Charter, Privacy Program Charter and Policy (+ Personally Identifiable Information (PII) System/Collection Inventory)
- **External Audit Response Package**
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
    ├── Access Review Scope and Objectives Record
    ├── Approved Authenticator Types and Permitted Use Record
    ├── AAL-to-Resource-Sensitivity Mapping
    ├── Fallback/Step-Up Authenticator Policy
    ├── Password Security Requirements
    ├── OT/Legacy Authentication Compensating Controls Document
    ├── PIV-Denied and Degraded-Connectivity Fallback Procedures
    ├── SSO Federation Plan
    ├── Default Permissions Baseline
    ├── Adaptive Risk-Based Access Policy
    ├── Session Risk Scoring Inputs/Thresholds Record
    ├── Session and Token Lifetime Policy
    ├── Service Account Provisioning Process Record
    ├── Agent Identity Registration Process
    ├── External Tool-Provider Registry
    ├── Tool-Provider Catalog Baseline
    ├── Client Application Certificate Trust Configuration
    ├── Developer Workflow for Secrets
    ├── Secret Rotation Cadence Record
    ├── Remediated OT/Legacy Devices and Exceptions Record
    ├── Constrained-Device Certificate Lifecycle Record
    ├── OT Credential Rotation Schedule
    ├── Privileged Role Catalog / GBAC Baseline
    ├── Administrative Tier Model and Tier Assignments
    ├── Time-Bound Role Eligibility and Duration Policy
    ├── Emergency Account Custody and Retrieval Procedures
    ├── Maintenance Window Schedule
    ├── Window Extension and Escalation Process Document
    ├── Emergency Access Test Cadence and Results Record
    ├── Vendor Support Access Policy
    └── External Certificate Authority / Cross-Certification Trust List

Device and Infrastructure (DI)
├── Configuration Management Plan (CMP)                       [shared with Network and Environment, see below]
│   ├── Asset Inventory Record
│   ├── Enrolled-Account Register
│   └── Tagging Framework
└── Vulnerability and Patch Management Plan (VPMP)

Network and Environment (NE)
├── Configuration Management Plan (CMP)                       [shared with Device and Infrastructure]
│   ├── Firewall and Routing Configuration Baseline
│   ├── Network Device Hardening Baseline
│   ├── Network Topology Design
│   ├── Subnet Allocation and Segmentation Plan
│   ├── Communication Requirements Map / Approved-Flow Baseline
│   ├── Zone-and-Conduit Model
│   ├── Security Level Target (SL-T) Assignments
│   ├── NAC Device Compliance/Posture Policy
│   ├── Wireless Access Policy
│   ├── Hub-and-Spoke Cloud Network Topology Design
│   ├── Firewall Policy/Rule Set
│   ├── API Protection Policy
│   ├── Unidirectional Gateway Boundary and Direction Map
│   ├── Diode Permitted Data Flow/Protocol List
│   ├── Approved PPS Baseline
│   └── Secure DNS Deployment Standard/Guidelines
└── Ports, Protocols, and Services Matrix (PPSM)

Application (AP)
├── Application Security Plan (ASP)
│   ├── External Runtime Service Dependency Inventory
│   ├── Runtime API Inventory
│   ├── Runtime Secrets Inventory
│   ├── Application Registration/Inventory Record
│   ├── Architecture Risk Register
│   └── STIG Finding Register
└── Threat Model                                              [standalone; per application/change]

Artificial Intelligence (AI)
├── AI/ML Security Plan (AISP)
│   ├── Approved Training Data Source Registry
│   ├── Approved Labeling Source/Pipeline Registry
│   └── AI/ML Model Registry / Authoritative Model Inventory Entry
├── Model Card                                                [standalone; per model]
├── AI Threat Model                                           [standalone; per model]
└── Risk Acceptance and Approval Log                          [standalone]

Data (DA)
├── Data Management Plan (DMP)
│   ├── Classification Labels / Classification Inventory
│   └── Data Source/Origin Register
├── Key Management Plan (KMP)
│   ├── FIPS 140-Validated Module Inventory
│   └── Certificate Inventory
└── Media Protection Policy and Procedures                    [standalone]

Detection (DE)
├── Security Alert and Detection Data Retention/Archival Policy
└── Planted Token/Honeytoken Inventory                        [orphaned — no governing plan in this domain]

Response (RS)
└── Incident Response Plan (IRP)
    └── Security Contact Records

Recovery (RC)
└── Contingency Plan (CP)

Governance (GV)
├── Security Architecture and Design Document (SADD)          [standalone]
├── Security Implementation Plan                               [standalone]
├── System Security Plan (SSP)                                [standalone]
├── Information Categorization and Selection Checklist (ITCSC) [standalone]
├── System Validation Letter                                   [standalone]
├── System Interconnection Agreements (ISA/MOU/MOA)            [standalone]
├── Authorization to Operate (ATO) Package                     [standalone]
├── Body of Evidence (BOE)                                     [standalone]
├── Security Controls Traceability Matrix (SCTM)               [standalone]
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
    ├── Review Board Decision/Condition Tracking Record
    ├── AI/ML Regulatory/Framework Requirement Map and Gap Analysis
    │   └── Control-to-Requirement Traceability Record (AI)
    └── AI/ML Governance Posture Report                        [this compendium's own periodically-refreshed closing section]
        └── AI/ML Vendor/Model Risk Escalation and Remediation Register

Risk (RK)
├── Risk Management Framework                                  [proposed compendium]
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
│   │   └── Requirement-to-Control Mapping / Gap Analysis Register
│   ├── Internal Audit Charter
│   └── Privacy Program Charter and Policy
│       └── Personally Identifiable Information (PII) System/Collection Inventory
├── External Audit Response Package                            [standalone]
└── Privacy Impact Assessment (PIA)                             [standalone]
```

**Net effect of the four compendiums:** 21 separately-tracked SABER outcomes collapse into 4 physical documents. Combined with everything else that was already consolidated (AMP, CMP, ASP, AISP, DMP, KMP, SCRM, etc.), the program-facing document count drops from roughly 55-60 to about 40 — the RMF/JSIG-named artifacts hold the line at their full count; the SABER's own internal breakdown is where the reduction comes from.

---

## AMP Document Outline

A proposed table of contents for the AMP itself, now that its `Includes:` list runs to 36 items and reads as a wall of text rather than something scannable. The four sections below aren't invented — they're the AMP's own four contributing capabilities (`ID-1` through `ID-4`) with document-appropriate section titles instead of raw IDs, so the outline traces back to the framework without forcing an arbitrary new taxonomy on top of it.

```
Account Management Plan (AMP)
├── Section 1: Identity Lifecycle and Access Governance          [ID-1]
│   ├── Identity Assurance Level (IAL) Determination Criteria
│   ├── Status Taxonomy and Marking Convention
│   ├── Re-Proofing Trigger Conditions
│   ├── External Certificate Authority / Cross-Certification Trust List
│   ├── Tier 0/Local Administrator Credential Rotation Cadences
│   ├── Entitlement Catalog
│   └── Access Review Scope and Objectives Record
├── Section 2: Human Authentication and Session Management       [ID-2]
│   ├── Approved Authenticator Types and Permitted Use Record
│   ├── AAL-to-Resource-Sensitivity Mapping
│   ├── Fallback/Step-Up Authenticator Policy
│   ├── Password Security Requirements
│   ├── OT/Legacy Authentication Compensating Controls Document
│   ├── PIV-Denied and Degraded-Connectivity Fallback Procedures
│   ├── SSO Federation Plan
│   ├── Default Permissions Baseline
│   ├── Adaptive Risk-Based Access Policy
│   ├── Session Risk Scoring Inputs/Thresholds Record
│   └── Session and Token Lifetime Policy
├── Section 3: Non-Person Entity and Service Account Management  [ID-3]
│   ├── Service Account Provisioning Process Record
│   ├── Agent Identity Registration Process
│   ├── External Tool-Provider Registry
│   ├── Tool-Provider Catalog Baseline
│   ├── Client Application Certificate Trust Configuration
│   ├── Developer Workflow for Secrets
│   ├── Secret Rotation Cadence Record
│   ├── Remediated OT/Legacy Devices and Exceptions Record
│   ├── Constrained-Device Certificate Lifecycle Record
│   └── OT Credential Rotation Schedule
└── Section 4: Privileged Access Management                      [ID-4]
    ├── Privileged Role Catalog / GBAC Baseline
    ├── Administrative Tier Model and Tier Assignments
    ├── Time-Bound Role Eligibility and Duration Policy
    ├── Maintenance Window Schedule
    ├── Window Extension and Escalation Process Document
    ├── Emergency Account Custody and Retrieval Procedures
    ├── Emergency Access Test Cadence and Results Record
    └── Vendor Support Access Policy
```

---

## Full Inventory (Unfiltered)

Everything the consolidated list above rolled up or excluded, in the same detail as before — every dashboard, registry, log, and technical artifact, organized by domain with no filtering.

### Identity (ID)
Account Management Plan (AMP) · AMP-to-Configuration Variance Report · Identity Assurance Level (IAL) Determination Criteria · Status Taxonomy and Marking Convention · Re-Proofing Trigger Conditions · Proofing, Verification, and Binding Record · External Certificate Authority / Cross-Certification Trust List · Tier 0/Local Administrator Credential Rotation Cadences · Entitlement Catalog · Identity/Access Posture Dashboard · Access Review Scope and Objectives Record · Access Review Campaign Records · Approved Authenticator Types and Permitted Use Record · AAL-to-Resource-Sensitivity Mapping · Fallback/Step-Up Authenticator Policy · Password Security Requirements · OT/Legacy Authentication Compensating Controls Document · System Use Notification Banner · PIV-Denied and Degraded-Connectivity Fallback Procedures · SSO Federation Plan · Default Permissions Baseline · Adaptive, Risk-Based Access Policy · Session Risk Scoring Inputs/Thresholds Record · Session and Token Lifetime Policy · Service Account Provisioning Process Record · Agent Identity Registration Process · External Tool-Provider Registry · Tool-Provider Catalog Baseline · Client Application Certificate Trust Configuration · Developer Workflow for Secrets · Secret Rotation Cadence Record · Remediated OT/Legacy Devices and Exceptions Record · Constrained-Device Certificate Lifecycle Record · OT Credential Rotation Schedule · Privileged Role Catalog / GBAC Baseline · Administrative Tier Model and Tier Assignments · Time-Bound Role Eligibility and Duration Policy · Emergency Account Custody and Retrieval Procedures · Privileged Session Recording · Maintenance Window Schedule · Window Extension and Escalation Process Document · Maintenance Session Recording · Post-Maintenance Access Review Record · Emergency Access Test Cadence and Results Record · Vendor Support Access Policy

### Device and Infrastructure (DI)
Configuration Management Plan (CMP) · Vulnerability and Patch Management Plan (VPMP) · Asset Inventory Record · Asset Inventory Dashboard · Enrolled-Account Register · Tagging Framework · Change Record · Secure Decommissioning Procedures · Orphaned Resource Findings/Disposition Record · End-of-Life/End-of-Support Refresh Justification Record · Architecture Frameworks · Configuration Frameworks · Infrastructure-as-Code (IaC) Templates · Virtual Desktop Golden Image · Virtual Machine Golden Images · Container Golden Images · Container Orchestration Secure Baseline · BMC Hardening Baseline · Cloud Storage Secure Baseline · Cloud Database Secure Baseline · On-Premises Storage Secure Baseline · On-Premises Database Secure Baseline · Cloud Platform Services Secure Baseline · Secure Application Baseline · OT/ICS Vendor Hardening Guide · Compensating Control Baseline (OT/Legacy) · Firmware Version and Patch-Level Baseline · BYOD Posture Determination Record · Device Compliance Policy · Service Restriction Policy · Compute Configuration Compliance Dashboard · Storage Configuration Compliance Dashboard · Platform/Application Configuration Compliance Dashboard · Exception and Risk Acceptance Record · Application Allowlist · Custom File Indicators (IOC set) · Custom Network Indicators (IOC set)

### Network and Environment (NE)
Firewall and Routing Configuration Baseline · Network Device Hardening Baseline · Network Topology Design · Subnet Allocation and Segmentation Plan · Communication Requirements Map / Approved-Flow Baseline · Micro-Segmentation Allow/Deny Ruleset · Zone-and-Conduit Model · Security Level Target (SL-T) Assignments · NAC Device Compliance/Posture Policy · Wireless Access Policy · Hub-and-Spoke Cloud Network Topology Design · Firewall Policy/Rule Set · WAF Rule Set / Policy Configuration · API Protection Policy · Unidirectional Gateway Boundary and Direction Map · Diode Permitted Data Flow/Protocol List · Transfer Audit Log (Cross Domain Solution) · Industrial Protocol Function Code/Command Allow-List · Ports, Protocols, and Services Matrix (PPSM) · Approved PPS Baseline · Network Security Posture Dashboard · DNS Firewall Rule Set · Secure DNS Deployment Standard/Guidelines · OT/Legacy Segment Traffic Baseline Profile · GNSS/PNT Signal Profile

### Application (AP)
Application Security Plan (ASP) · Capability Gap Register · Capability Roadmap · Provisional Project/Intake Record · Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire · Control-to-Requirement Traceability Mapping · Non-Functional Security Requirements Specification · Security Requirements Baseline · Threat Modeling Methodology Standard · Threat Model Repository · Threat Model · Secure Coding Standard · Approved Component and Paved-Road Template Catalog · SAST False-Positive Suppression Baseline · License Acceptance Policy · Component Provenance Admissibility Criteria · External Runtime Service Dependency Inventory · Adversarial/Red-Team Code Review Process Document · High-Risk Change Identification Criteria · SBOM (Software Bill of Materials) · VEX (Vulnerability Exploitability eXchange) Statement · Vendor SBOM · Vendor VEX Statement · Image Signature and Attestation · Base Image Lineage Report · IaC Misconfiguration Baseline · Hardening Exception and Waiver Record · Sensitive Path List · Policy-as-Code Rule Set · Build Provenance Attestation (SLSA) · Live Data Use Approval Record · ASD STIG Checklist Mapping · Branch Protection Compliance Report · Signed Release Manifest · Approver and Reviewer Audit Log · Runtime Security/Configuration Baseline · Risk Scoring Model Definition · Risk Acceptance/Exception Record (Threshold Override) · Feature Flag Change Record · Application Registration/Inventory Record · Architecture Risk Register · STIG Finding Register · Trusted Registry ConMon Report · Registry Hygiene Report · Deployment Inventory Report · Unified Vulnerability Dashboard · Runtime API Inventory · Runtime Secrets Inventory · RASP Detection and Blocking Policy · Vulnerability Disclosure Policy · Compliance Evidence Export Package (OSCAL)

### Artificial Intelligence (AI)
AI/ML Security Plan (AISP) · Provisional Use-Case Record · Self-Reported AI Risk and Data Profile Questionnaire · Privacy Requirement Set · Differential Privacy/Anonymization Requirement Specification · Model Architecture/Vendor Selection Criteria · Model Risk Assessment · Selection Justification Documentation · Approved AI Component Catalog · New Component Request Process · Model Source/Provenance Record · Robustness Acceptance Criteria and Testing Scope · AI-Specific Threat Taxonomy · AI Threat Model · Threat-Model-Finding Backlog Items · OT-Adjacent AI Prohibited Use Case Policy · OT-Adjacent AI Risk Assessment · AI/OT Boundary Isolation Architecture · Human Authorization Gate Log · Approved Training Data Source Registry · Poisoned Sample Quarantine Record · Approved Labeling Source/Pipeline Registry · Dataset Snapshot · Dataset Lineage Record · Experiment/Run Record · Signed/Hashed Reference Model Checkpoint · Signed Training Pipeline Definitions · Ruleset Tuning / Accepted-Finding Baseline · Training Infrastructure Misconfiguration Policy Baseline · Misuse/Abuse Case Scenario Document · Signing Key Management Record · Signed Training Artifacts · AI-BOM (AI Bill of Materials) · Training Job Audit Log · Dependency Update/Patch Policy · Registered Feedback Submitter List · Third-Party Model API Data Governance Record · Retrieval Corpus Access Control and Source Trust Boundary Definition · System Prompt Inventory · System Prompt Change Records · Content/Harm Policy Category Definitions · Model Watermark Release Register · Signed Offline Model Package · Jailbreak Prompt Corpus · Prompt Injection Test Suite · Poisoning Susceptibility Curve / Detection-Floor Record · Out-of-Distribution (OOD) Test Set · Red Team Exercise Scope and Rules of Engagement · Red Team Finding Tracked Items · Model Card · Consolidated Validation Report · Validation Report Sign-Off / Gate Decision Record · Model Card Sign-Off Record · Red-Team Findings Sign-Off / Residual-Risk Record · Risk Acceptance and Approval Log · Rollback Readiness Sign-Off Record · AI/ML Model Registry / Authoritative Model Inventory Entry · Inventory Record Enrichment · Approved Optimization Technique Catalog · Optimization Event Registry Record · Model Health/Performance Dashboard · Canary Prompt Suite · Registry Retention Policy Compliance Report · Model Disposal Policy · Per-Model Disposal Asset Inventory · Model Decommissioning Completion Record

### Data (DA)
Data Management Plan (DMP) · Key Management Plan (KMP) · Classification Labels / Classification Inventory · Attribute and Policy Schema · Data Source/Origin Register · Provenance Ledger / Provenance Metadata Record · DLP Policy/Rule Set · Data Security Posture Dashboard · DRM Policy Classification Mapping · Media Protection Policy and Procedures · Media Marking and Labeling Procedures · Removable Media Handling and Transport Controls · Media Sanitization and Destruction Procedures · Media Downgrading Procedures · Data Retention and Disposition Schedule · Classification-Label-to-Encryption-Policy Mapping · Minimum TLS Version/Cipher Suite Policy · TLS Certificates · File Transfer Audit Log · Customer-Managed-Key Adoption Decision/Requirements · Data Classification-to-Key-Ownership-Tier Mapping · FIPS 140-Validated Module Inventory · Approved Cryptographic Algorithm/Protocol Baseline · Cryptographic Inventory for PQC Migration · CNSA 2.0 Algorithm Transition Plan · Crypto-Agility Design Requirements · Vault Service Tier Selection · Key Escrow and Recovery Procedures · Key Access Monitoring Log · Certificate Profiles and Issuance Policy · Certificate Inventory and Dashboard · Revocation Procedures

### Detection (DE)
Detection Coverage Assessment · Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard · Custom XDR/Platform-Native Detection Rule Set · Detection-Rule-as-Code Repository · Indicator of Compromise (IOC) Feed · Hunt Hypothesis Backlog · Hunt Execution Record · Planted Token/Honeytoken Inventory · Behavioral Baseline Profile (UEBA) · Identity Security Posture Score · Structured Application Log Schema · SIEM Operational Dashboards · Security Alert and Detection Data Retention/Archival Policy

### Response (RS)
Incident Response Plan (IRP) · Cloud Platform-Native Incident Response Runbooks · AI/ML Incident Runbooks · Incident Response Team Structure Record · Role-Specific Incident Response Training Curriculum · AI Incident Escalation Path / Model Owner Accountability Record · Tabletop Exercise Scenario Packets · Exercise Findings and Plan Update Tracking Log · Security Contact Records · Regulatory/AO Incident Reporting Workflow and Timelines Document · Report Template(s) · External Stakeholder and Authority Notification Procedures · Cross-Organization Correlation and Incident Information Sharing Procedure · Incident Record/Ticket · Preserved Investigative Queries and Result Sets · Event Timeline / Entity Relationship Views · Evidence Store / Immutable Evidence Repository · Evidence Custody Record (Chain of Custody) · Forensic Analysis Findings · Business Impact Classification Scheme · Severity Scoring Model · AI Incident Type Taxonomy and Severity Mapping · Incident Response Metrics Dashboard · SOAR Playbooks · OT/Safety-Critical Asset Containment-Action Risk Classification · Pre-Approved Manual Containment Runbook · Spillage Reporting and Authority Notification Procedure · Sanitization Verification Record · Lessons-Learned Improvement Tracking Log

### Recovery (RC)
Contingency Plan (CP) · Backup Coverage Baseline · Backup Coverage Gap Analysis · OT Asset Firmware and Configuration Version Archive · OT Backup Restoration Coordination Agreement · Backup Policy Definition/Scope-Retention Standard · Backup/DR Posture Dashboard · Backup Policy/Retention Compliance Report · Destructive Backup Operation Request Record · Recovery Testing Strategy · DR Exercise Findings Log · Alternate Processing/Work Site Agreement · Alternate Telecommunications Service Agreement · Manual Operational Procedure Documentation · Fallback Trigger Criteria and Activation Authority Document

### Governance (GV)
Security Architecture and Design Document (SADD) · Security Implementation Plan · System Security Plan (SSP) · Information Categorization and Selection Checklist (ITCSC) · System Validation Letter · System Interconnection Agreements (ISA/MOU/MOA) · Authorization to Operate (ATO) Package · Body of Evidence (BOE) · Security Controls Traceability Matrix (SCTM) · Risk-Based Reauthorization Trigger Criteria · Periodic Authorization Status Report · Security Policy Framework · Policy-to-Control Mapping · Policy Taxonomy and Scope/Applicability Statements · Responsibility Matrix (RACI) · ISSO/ISSM Appointment Letters · Appointment Letter Register · Governance and Steering Committee Charter · Governance Decision/Action Item Log · Security Program Metrics/Posture Dashboard · Configuration Control Board (CCB) Charter · Board Decision and Escalation Log · Zero Trust Maturity Assessment · Zero Trust Roadmap · Policy Repository · Policy-as-Code · Policy Exception Register · Exception Trend Report · Training Completion Records · Rules of Behavior and Acceptable Use Policy · User Acknowledgment Record · Supply Chain Risk Management Plan (SCRM) · Vendor Security Questionnaire/Assessment · Vendor Assessment Findings Register · Standard Security Clause Library · Software/Hardware Supply Chain Risk Assessment · Critical Component/Vendor Dependency Map · Supply Chain Risk Finding Register · Trusted Supplier and Authorized Reseller Sourcing Requirements · Firmware Provenance Record · Component Disposal and Sanitization Verification · AI/ML Use Case Inventory · Risk Tiering Methodology and Criteria · AI Program Architecture and Trust Zone Map · MITRE ATLAS Program-Level Threat Ranking · Responsible AI Policy · Principle-to-Control Mapping (AI) · AI/ML Governance Review Board Charter · Review Board Decision/Condition Tracking Record · AI/ML Governance Posture Report · AI/ML Regulatory/Framework Requirement Map and Gap Analysis · Control-to-Requirement Traceability Record (AI) · AI/ML Vendor/Model Risk Escalation and Remediation Register

### Risk (RK)
Risk Assessment Methodology · Risk Appetite and Tolerance Statement · Tolerance-to-Acceptance-Authority Tier Mapping · Risk Register · Enterprise Risk Posture Dashboard · Security Assessment Plan · Security Assessment Report (SAR) · Risk Assessment Report (RAR) · Plan of Action and Milestones (POA&M) · Emerging Technology Watch List · Threat Intelligence Program Charter · Threat Actor/Campaign Tracking Register · Threat Landscape Assessment Report · Enterprise Remediation Ranking Model · Business Impact Analysis (BIA)

### Compliance (CO)
Regulatory/Framework Requirement Inventory · Requirement-to-Control Mapping / Gap Analysis Register · Compliance Status Store · Program Evidence Repository · Compliance Posture Dashboard · Continuous Monitoring Plan (ConMon) · Control Assessment Calendar/Cadence · Annual Security Review Scope and Methodology Definition · Annual Security Review Determination Record · Internal Audit Charter · Audit Schedule/Cadence · External Audit Intake Record · External Audit Response Package · Privacy Program Charter and Policy · Personally Identifiable Information (PII) System/Collection Inventory · Privacy Roles and Data Steward Assignments · PII Accuracy and Correction Request Records · PIA Trigger Criteria and Intake Process · Privacy Impact Assessment (PIA)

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
| **Configuration Management Plan (CMP)** | Device and Infrastructure (DI-6), shared with Network and Environment | Provisioning, change control, decommissioning, compliance, service-restriction, and endpoint-protection determinations across DI-1 through DI-5; also the recording destination for Network and Environment's own baselines, designs, and access-control policy (NE has no configuration-management plan of its own) |
| **Vulnerability and Patch Management Plan (VPMP)** | Device and Infrastructure (DI-7) | Remediation SLAs, prioritization criteria, staged-rollout/rollback rules, exception workflow for vulnerability and patch management program-wide, including AI/ML-specific dependency patching |
| **Key Management Plan (KMP)** | Data (DA-3) | Algorithm baselines, key ownership/hierarchy, rotation cadences, escrow/recovery, certificate/revocation policy, vault tier and access arrangements; also the recording destination for TLS, remote-access, DNS-signing, and TT&C key material across Network and Environment |
| **Data Management Plan (DMP)** | Data (DA-1) | Classification scheme/inventory, attribute/ABAC schema, DLP rules, rights-management mapping, retention/disposition schedule |
| **Incident Response Plan (IRP)** | Response (RS-4) | Team structure/authorities, reportable-incident definitions and deadlines, severity model, evidence-handling terms, OT/safety-critical containment rules, spillage notification paths |
| **Contingency Plan (CP)** | Recovery (RC-4) | Essential functions, critical assets, RTO/RPO and restoration priorities, coverage baseline, tested restoration procedures, manual fallbacks, alternate site/telecom arrangements |
| **Continuous Monitoring Plan (ConMon)** | Compliance (CO-2) | Metrics, monitoring/assessment frequencies, security-status reporting cadence and recipients, assessment procedures; AO-approved |
| **Supply Chain Risk Management Plan (SCRM)** | Governance (GV-3) | Vendor assessment criteria, contract clause standards, critical-dependency mapping, sourcing/inspection/firmware requirements |
| **Security Architecture and Design Document (SADD)** | Governance (GV-5) | RMF "Step 2.5" design artifact — the SABER's own primary output, grouping tailored controls into subsystems and architecture decisions |
| **Security Implementation Plan** | Governance (GV-5) | The tool/product/service chosen to implement each SADD outcome, environment tailoring, accountable team, rollout sequence |
| **System Security Plan (SSP)** | Governance (GV-5) | System boundary/context, role holders, information types, categorization, baseline/overlays, per-control implementation statements |
| **Security Controls Traceability Matrix (SCTM)** | Governance (GV-5) | Every tailored control/enhancement mapped to its implementation, provider, inheritance status, and evidence |
| **Body of Evidence (BOE)** | Governance (GV-5) | Versioned compilation of every artifact an authorization package must contain, collected from each owning outcome |
| **Authorization to Operate (ATO) Package** | Governance (GV-5) | Assembled from the SSP, categorization, BOE, assessment/risk reports, POA&M, and interconnection agreements |
| **Security Assessment Plan** | Risk (RK-1) | Controls/enhancements to be assessed, assessment procedures, environment/team/role assignments; requires AO approval |
| **Security Assessment Report (SAR)** | Risk (RK-1) | Per-control determination reached, evidence examined, weaknesses behind any non-satisfied determination |
| **Risk Assessment Report (RAR)** | Risk (RK-1) | Synthesizes SAR findings, risk register entries, and threat picture into the risk basis for the authorization decision |
| **Plan of Action and Milestones (POA&M)** | Risk (RK-1) | Every weakness the program intends to remediate, with corrective action, resources, milestones, dates, owner |
| **Risk Register** | Risk (RK-1) | Single register receiving identified risks from every source, integrated with the POA&M and SCTM |
| **Privacy Program Charter and Policy** | Compliance (CO-4) | Privacy policy and procedures: collection/use/retention/disclosure/disposal rules |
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
- AAL-to-Resource-Sensitivity Mapping (in AMP)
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
- Firewall Policy/Rule Set
- WAF Rule Set / Policy Configuration
- API Protection Policy
- Incident Response Plan reference — remote-access session disconnect authority
- Unidirectional Gateway Boundary and Direction Map
- Diode Permitted Data Flow/Protocol List
- Transfer Audit Log (Cross Domain Solution)
- Industrial Protocol Function Code/Command Allow-List
- Ports, Protocols, and Services Matrix (PPSM)
- Approved PPS Baseline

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
- **Application Security Plan (ASP)** (AP-6.1) — see cross-cutting table above. Consolidates the standards-type determinations below (Non-Functional Security Requirements Definition, Threat Modeling Methodology Standard, Secure Coding Standard, Approved Component and Paved-Road Template Catalog, License Acceptance Policy, Component Provenance Admissibility Criteria, Runtime Configuration Baseline, Risk Scoring Model Definition, RASP Detection and Blocking Policy, Vulnerability Disclosure Policy) into a single governing, AO-facing document, the same role the AMP plays for Identity and the CMP/VPMP play for Device and Infrastructure. Sensitive Path List (AP-2.18.1) is deliberately not consolidated here despite being AP-2's own standards-shaped-sounding artifact: it's `Control Type: Technical`, a pull-request detection mechanism rather than a policy document, the same reason AI-10 excludes AI-6.9's content filtering.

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

**AP-4: Continuous Certification to Field**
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
- **AI/ML Security Plan (AISP)** (AI-10.1) — see cross-cutting table above. Consolidates the standards-type determinations below (Approved AI Component Catalog, AI-Specific Threat Taxonomy, Robustness Acceptance Criteria and Testing Scope, OT-Adjacent AI Prohibited Use Case Policy, Misconfiguration Policy Baseline, Misuse/Abuse Case Scenario Definition, Risk Scoring Model Definition, Approved Optimization Technique Catalog, Model Disposal Policy) into a single governing, AO-facing document, the AI/ML-domain counterpart to Application's ASP. Distinct from the Governance domain's AI/ML Governance Posture Report (GV-4.4.4): the AISP documents secure-development *standards*, the posture report reports governance-process *state* (use-case tiers, review board backlog); the two share no source content.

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

**AI-5: Continuous Training**
- Registered Feedback Submitter List

**AI-6: Model Serving**
- Third-Party Model API Data Governance Record
- Retrieval Corpus Access Control and Source Trust Boundary Definition
- System Prompt Inventory
- System Prompt Change Records
- Content/Harm Policy Category Definitions
- Model Watermark Release Register
- Signed Offline Model Package

**AI-7: Validation and Continuous Delivery**
- Jailbreak Prompt Corpus
- Prompt Injection Test Suite
- Poisoning Susceptibility Curve / Detection-Floor Record
- Out-of-Distribution (OOD) Test Set
- Red Team Exercise Scope and Rules of Engagement (document)
- Red Team Finding Tracked Items
- **Model Card** — intended/out-of-scope uses, evaluation and robustness results, known limitations, data characteristics

**AI-8: Continuous Certification to Field**
- Consolidated Validation Report
- Validation Report Sign-Off / Gate Decision Record
- Model Card Sign-Off Record
- Red-Team Findings Sign-Off / Residual-Risk Record
- **Risk Acceptance and Approval Log**
- Risk Scoring Model Definition (documented gate criteria)
- Rollback Readiness Sign-Off Record
- AI/ML Model Registry / Authoritative Model Inventory Entry
- Inventory Record Enrichment (owner/criticality/classification fields)
- Approved Optimization Technique Catalog
- Optimization Event Registry Record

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
- Key Access Monitoring Log
- Certificate Profiles and Issuance Policy
- Certificate Inventory and Dashboard
- Revocation Procedures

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

**DE-2: Comprehensive Logging**
- Structured Application Log Schema

**DE-3: SIEM Platform**
- SIEM Operational Dashboards
- Security Alert and Detection Data Retention/Archival Policy

---

### Response (RS)

**RS-4: Incident Response Planning** (governing capability)
- **Incident Response Plan (IRP)** — see cross-cutting table above

**RS-1: Incident Preparation**
- Cloud Platform-Native Incident Response Runbooks
- AI/ML Incident Runbooks
- Incident Response Team Structure Record (in IRP)
- Role-Specific Incident Response Training Curriculum
- AI Incident Escalation Path / Model Owner Accountability Record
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
- Forensic Analysis Findings
- Business Impact Classification Scheme (in IRP)
- Severity Scoring Model (in IRP)
- AI Incident Type Taxonomy and Severity Mapping
- Incident Response Metrics Dashboard (MTTD/MTTR)

**RS-3: Incident Containment, Recovery, and Lessons Learned**
- SOAR Playbooks
- OT/Safety-Critical Asset Containment-Action Risk Classification (in IRP)
- Pre-Approved Manual Containment Runbook
- Spillage Reporting and Authority Notification Procedure (in IRP)
- Sanitization Verification Record
- Lessons-Learned Improvement Tracking Log

---

### Recovery (RC)

**RC-4: Contingency Planning** (governing capability)
- **Contingency Plan (CP)** — see cross-cutting table above

**RC-1: Backup Automation and Coverage**
- Backup Coverage Baseline
- Backup Coverage Gap Analysis
- OT Asset Firmware and Configuration Version Archive
- OT Backup Restoration Coordination Agreement
- Backup Policy Definition/Scope-Retention Standard (in CP)
- Backup/DR Posture Dashboard
- Backup Policy/Retention Compliance Report

**RC-2: Backup Data Protection**
- Destructive Backup Operation Request Record

**RC-3: Recovery Readiness**
- Recovery Testing Strategy (in CP)
- DR Exercise Findings Log
- Alternate Processing/Work Site Agreement
- Alternate Telecommunications Service Agreement
- Manual Operational Procedure Documentation
- Fallback Trigger Criteria and Activation Authority Document (in CP)

---

## Manage Pillar

### Governance (GV)

**GV-5: Authorization Management** (governing capability — the authorization-package chain)
- **Security Architecture and Design Document (SADD)**
- **Security Implementation Plan**
- **System Security Plan (SSP)**
- Information Categorization and Selection Checklist (ITCSC)
- System Validation Letter
- System Interconnection Agreements (ISA/MOU/MOA)
- **Authorization to Operate (ATO) Package**
- **Body of Evidence (BOE)**
- **Security Controls Traceability Matrix (SCTM)**
- Risk-Based Reauthorization Trigger Criteria
- Periodic Authorization Status Report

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
- Vendor Security Questionnaire/Assessment (instrument)
- Vendor Assessment Findings Register
- Standard Security Clause Library
- Software/Hardware Supply Chain Risk Assessment (report)
- Critical Component/Vendor Dependency Map
- Supply Chain Risk Finding Register
- Trusted Supplier and Authorized Reseller Sourcing Requirements
- Firmware Provenance Record
- Component Disposal and Sanitization Verification (record)

**GV-4: AI/ML Governance**
- AI/ML Use Case Inventory
- Risk Tiering Methodology and Criteria (document)
- AI Program Architecture and Trust Zone Map
- MITRE ATLAS Program-Level Threat Ranking (report)
- Responsible AI Policy
- Principle-to-Control Mapping (AI)
- AI/ML Governance Review Board Charter
- Review Board Decision/Condition Tracking Record
- **AI/ML Governance Posture Report** (GV-4.4.4) — a maintained markdown record in the program's security repository, exported to PDF on a committed cadence and delivered to the AO; rolls up the AI/ML Use Case Inventory's tier counts, the Review Board's decision backlog and condition-closure status, open AI/ML Vendor/Model Risk Assessment findings, and open AI/ML Regulatory Mapping gaps into a single program-level AI/ML governance view. Feeds GV-1.4.4's Security Program Metrics/Posture Dashboard as its AI/ML slice, alongside the Risk domain's Enterprise Risk Posture Dashboard and the Compliance domain's Compliance Posture Dashboard.
- AI/ML Regulatory/Framework Requirement Map and Gap Analysis
- Control-to-Requirement Traceability Record (AI)
- AI/ML Vendor/Model Risk Escalation and Remediation Register

---

### Risk (RK)

**RK-1: Risk Assessment and Treatment** (governing capability)
- Risk Assessment Methodology
- Risk Appetite and Tolerance Statement
- Tolerance-to-Acceptance-Authority Tier Mapping
- **Risk Register** — see cross-cutting table above
- Enterprise Risk Posture Dashboard
- **Security Assessment Plan** — see cross-cutting table above
- **Security Assessment Report (SAR)** — see cross-cutting table above
- **Risk Assessment Report (RAR)** — see cross-cutting table above
- **Plan of Action and Milestones (POA&M)** — see cross-cutting table above
- Emerging Technology Watch List

**RK-2: Threat Intelligence**
- Threat Intelligence Program Charter
- Threat Actor/Campaign Tracking Register
- Threat Landscape Assessment Report

**RK-3: Enterprise Risk Prioritization**
- Enterprise Remediation Ranking Model
- Business Impact Analysis (BIA)

---

### Compliance (CO)

**CO-1: Regulatory and Framework Compliance**
- Regulatory/Framework Requirement Inventory
- Requirement-to-Control Mapping / Gap Analysis Register
- Compliance Status Store
- Program Evidence Repository
- Compliance Posture Dashboard

**CO-2: Continuous Monitoring Program** (governing capability)
- **Continuous Monitoring Plan (ConMon)** — see cross-cutting table above
- Control Assessment Calendar/Cadence
- Annual Security Review Scope and Methodology Definition (document)
- Annual Security Review Determination Record

**CO-3: Audit Management**
- Internal Audit Charter
- Audit Schedule/Cadence (record)
- External Audit Intake Record
- External Audit Response Package (furnished evidence set)

**CO-4: Privacy Compliance**
- **Privacy Program Charter and Policy** — see cross-cutting table above
- Personally Identifiable Information (PII) System/Collection Inventory
- Privacy Roles and Data Steward Assignments
- PII Accuracy and Correction Request Records
- PIA Trigger Criteria and Intake Process (document)
- **Privacy Impact Assessment (PIA)** — see cross-cutting table above

---

## Notes

- **Recurring artifacts.** A handful of artifacts recur by name across multiple domains because they are genuinely shared: the SBOM/VEX pair appears in both first-party (Application, AP-2.11) and vendor-supplied (Application, AP-2.12) form; the Model Registry is written by AI-8.7 and read/updated by AI-9.6 through AI-9.8; the Risk Scoring Model pattern appears independently in both Application (AP-4.5) and AI (AI-8.5) since each domain scores its own release candidates.
- **What was excluded.** Continuous telemetry/log streams with no discrete maintained document (control-plane logs, flow logs, DNS query logs, host logs) were excluded as collection outputs rather than artifacts. Purely procedural or enforcement-only activities with no named deliverable (e.g., rate-limiting enforcement, egress allow-listing, encryption-at-rest enforcement) were excluded per the same test.
- **Scale.** This inventory spans roughly 261 distinct artifacts (excluding the 24 cross-cutting governing plans/packages counted once each), drawn from all twelve domain files across the framework's three pillars.
- **Added since initial compilation.** One new distinct artifact and two new governing plans were added to the framework itself after the initial inventory pass, each closing a gap found by comparing sibling domains against each other:
    - The **AI/ML Governance Posture Report** (GV-4.4.4, in `11-saber-governance.md`) closes a gap where the Risk and Compliance domains each had a program-level posture-rollup artifact feeding the leadership dashboard, but AI/ML Governance had only granular, per-use-case/per-decision registers with nothing aggregating them. It is a living markdown record maintained in the program's security repository, exported to PDF on a committed cadence for delivery to the AO.
    - The **Application Security Plan (ASP)** (AP-6, a new capability in `05-saber-application.md`) closes a gap where Identity (AMP), Device and Infrastructure (CMP/VPMP), and Data (DMP/KMP) each had a consolidating plan-type deliverable for their domain's scattered standards and policy determinations, but Application had none — its 10 standards-type artifacts (secure coding standard, approved component catalog, threat modeling methodology, etc.) had no single AO-facing document consolidating them before this addition; they were already individually counted in this inventory, so consolidating them under ASP does not itself add to the distinct-artifact count above, only to the governing-plans count. Rolling them into the System Security Plan was considered and rejected: the SSP is per-system, while these are program-wide engineering standards, and folding them in would fragment a single source of truth the same way the AMP/CMP/DMP family exists to prevent.
    - The **AI/ML Security Plan (AISP)** (AI-10, a new capability in `06-saber-artificial-intelligence.md`) closes the same kind of gap for the Artificial Intelligence domain, consolidating 9 of its own scattered standards-type determinations (ML threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse/abuse scenarios, disposal policy, etc.) the same way ASP does for Application's 10; AI had no consolidating plan of its own, only narrow ties into the VPMP (patch clock) and KMP (signing keys). Its SA-15 (partial) claim was checked against the domain's existing, heavily-distributed SA-15 citations before being narrowed to the one clause (periodic review of the complete process as one package) nothing else already held, disjoint by population from the ASP's equivalent claim.

---

*Source repository: `security-framework` (SABER Framework). Compiled from `01-saber-intro.md` and the twelve domain files `02-saber-identity.md` through `13-saber-compliance.md`.*
