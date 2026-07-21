Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar sub-domains, document conventions, and the control mapping and item metadata methodologies.

# Protect

Protect covers the technical controls and security architecture that defend a program's cloud, on-premises, and cyber-physical systems and the data they hold. It is aligned with the DoW zero trust strategy, so its operating assumption is that no user, device, workload, or network location is trusted by default and that every access is verified. The pillar is organized into six categories that together span the full technical surface a zero trust architecture must defend: identity, endpoint, network, application, model, and data. Identity anchors the others by establishing who and what may act, while endpoint and network secure the platforms those actors use and the paths between them. Application and model extend the same development-to-deployment discipline to conventional software and to machine learning systems, and data is the asset the remaining categories ultimately exist to safeguard. Within the FSSDF, Protect is where preventive design decisions are made before the operate and manage pillars watch over and govern them.

## Identity

Identity establishes and verifies the digital identities of the people, workloads, and devices that operate across the program's environment, and it treats that verification as a security perimeter rather than a routine administrative function. Attackers frequently pursue identity as the shortest path to compromise, so the category invests in proofing, credentialing, and continuous validation rather than a single authentication event. Its scope runs across four areas: the identity platform and its management, protection for human users, protection for non-person entities such as workloads and service accounts, and privileged access management. Person-entity controls span phishing-resistant authenticators, single sign-on, and adaptive, risk-based, and continuous authentication, while non-person controls address cloud workload identities, service accounts, and the detection and protection of secrets. Privileged access management adds just-in-time elevation, emergency access, and governed third-party support paths for the accounts that carry the most risk. The category also reaches into physical and logical access convergence and OT and legacy device identity, so that identity assurance holds consistently across cyber-physical as well as conventional systems.

### Identity Platform and Management
#### Identity Proofing and Enrollment
##### Identity Assurance Level Determination
##### Sponsor/Nomination and Identity Verification
##### Binding to Authoritative Source
##### Re-Proofing Triggers
#### External PKI Trust and Sponsorship
##### External PKI Trust Chain Management
##### External Credential Validation and Revocation Checking
##### External User Sponsorship and Local Identity Binding
##### External User Access Authorization Mapping
##### External User Access Review and Revocation
#### Centralized Identity Platform
##### Identity Platform Adoption
##### Identity Organization and Segmentation Strategy
#### Identity Platform Protection
##### Identity Platform Protection Tool Deployment
##### Application Consent Control (OAuth/SaaS)
##### Identity Platform Protection Tool Hardening
#### Identities and Entitlements Lifecycle
##### Entitlement Management
##### Entitlement Lifecycle Workflows
##### Permissions Management
#### Account Lifecycle and Identity Data Quality
##### Authoritative Source Synchronization
##### Deprovisioning-on-Termination Automation [A]
##### Orphaned and Dormant Account Remediation
##### Duplicate Identity Detection and Reconciliation
##### Identity/Access Posture Dashboard (entitlement sprawl, access review completion, orphaned/dormant accounts) [V]
#### Access Reviews
##### Access Review Scope and Objectives
##### Access Review Assignments
##### Access Review Setup
##### Access Review Evaluations
##### Access Review Outcome Actions
##### Automated Access Review Campaign Generation and Reminders [A]
#### Physical and Logical Access Convergence
##### PACS-to-Identity Platform Integration
##### Physical Access Provisioning and Deprovisioning
##### Physical-Logical Access Correlation
##### Physical Access Reconciliation and Audit
#### Account Management Plan (AMP)
##### AMP Development and Authoring
##### AMP Review and Approval
##### AMP Periodic Review and Revision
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

Endpoint secures the physical and virtual compute surfaces where identity assertions are exercised and where intrusions most often begin. The category treats every managed device, image, and platform service as an asset that must be discovered, hardened, monitored, and eventually retired under control. Its scope moves through the asset lifecycle: inventory and discovery, secure provisioning and change control, baseline configuration standards, ongoing policy orchestration, and endpoint protection, detection, and response. Baseline work establishes secure compute, storage, platform-service, and OT and legacy device configurations, and the monitoring subcategories detect drift away from those baselines and drive remediation. Endpoint protection and endpoint detection and response provide the active defenses on the device itself, including behavioral anti-malware, host firewalls, EDR and XDR, and device isolation. Vulnerability and patch management, together with compensating controls for unpatchable and legacy assets, close the gap where a device cannot be brought fully to standard.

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

Network controls the flow of data across system boundaries and limits how far a compromise can spread once it occurs. The category provides the segmentation and boundary enforcement that keeps an endpoint or identity failure from moving laterally through the environment. Its scope covers three areas: network management and segmentation, network boundary security, and network visibility. Segmentation work ranges from centralized policy enforcement through macro and micro segmentation to IT and OT zone and conduit models and network access control, so that both conventional and cyber-physical segments are governed. Boundary security assembles private connectivity, firewalls, DDoS protection, web application firewalls, secure remote access, unidirectional gateways, cross domain solutions, and the ports, protocols, and services matrix into a layered perimeter. Network visibility then adds intrusion detection and prevention, trusted and private DNS services, and passive monitoring for OT segments, giving the operate pillar the telemetry it depends on.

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

Application ensures that software is developed, deployed, and maintained securely, extending zero trust principles into the delivery pipeline that produces a program's applications. The category holds the software supply chain to the same verification standard applied to the runtime environment, so that trust in an application derives from evidence rather than assumption. Its scope follows the software lifecycle: planning, requirements, and design; development and continuous integration; testing and continuous delivery; continuous certification to field; and operations and continuous monitoring. Early stages establish security requirements and threat models, while the build and test stages add automated controls such as static and dynamic analysis, secret and dependency scanning, software bills of materials, image signing, and build provenance attestation. The continuous certification to field stage evaluates deployment risk against defined thresholds and verifies artifact integrity before release, and the operations stage sustains that assurance through inventory, registry hygiene, and consolidated vulnerability reporting. Many of these leaf items are pipeline-integrated checks and gates that carry the Automate capability, reflecting the engineering discipline this category depends on.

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

Model addresses the security of machine learning systems across their full lifecycle, carrying the development-to-deployment discipline established for conventional software into risks that are specific to ML. Threats such as data poisoning, model extraction, adversarial inputs, and membership inference are not covered by a conventional application security program, so this category treats them directly. Its scope spans scoping and design, data engineering, experimentation, training pipeline security, continuous training, model serving, validation, certification to field, and operational monitoring. Data-engineering and training controls guard the integrity of training data and pipelines through poisoning detection, label and dataset lineage verification, and signed artifacts and AI bills of materials, while several controls inherit provenance and classification decisions from the data pillar rather than redefining them. Serving and validation controls protect the deployed model through input and output validation, extraction and abuse monitoring, jailbreak and prompt-injection testing, adversarial robustness testing, and red teaming. Operational monitoring then tracks model and data drift and sustains registry hygiene, closing the loop back to retraining when the model's behavior moves away from its validated baseline.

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

Data ensures that sensitive information is protected at rest, in transit, and in use, and it is the asset every other Protect category ultimately exists to defend. Because identity, endpoint, network, application, and model controls all serve in the end to prevent unauthorized access to or disclosure of information, the integrity of this category underwrites the rest of the pillar. Its scope covers three areas: data awareness and classification, data encryption, and cryptographic management. Awareness work establishes discovery, labeling, and classification, along with provenance and lineage verification, data loss prevention, data rights management, and media protection. Encryption applies classification-tied, transport, and at-rest protection and records the customer-managed-key decisions that determine who controls the keys. Cryptographic management then provides the supporting infrastructure, including FIPS-validated modules, key and certificate lifecycle automation, hardware security modules, and secrets vault access, hardening, and monitoring, all governed by a key management plan.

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
