Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Operate

Operate covers the real-time defensive functions that maintain awareness of threats and restore normal operation once the Protect pillar's architecture is in place. Where Protect concerns prevention and architecture, Operate concerns the ongoing discipline of watching for failure, responding when it occurs, and returning affected systems to a known good state. The pillar is organized as an ordered sequence of three domains: Detect identifies anomalous activity and control failures as they happen, Respond executes coordinated containment and eradication actions, and Recover restores capability and continuity after an incident. This Detect, Respond, Recover progression is the FSSDF's most direct alignment with the NIST Cybersecurity Framework, mapping to three of its five core functions. Each domain feeds the next, so detection telemetry drives response decisions and response outcomes inform recovery validation. Throughout the pillar, the architecture accounts for cloud, on-premises, and OT/ICS environments alike, since defensive operations must hold across the full deployment footprint a DoW program operates.

## Detect

Detect converts the Protect pillar's defensive posture into active situational awareness by collecting telemetry and surfacing indicators of compromise as they emerge. The domain spans intelligent detection systems, comprehensive logging, and the SIEM platform that ties them together. Intelligent detection systems provide the analytic layer, including platform-native and correlated detection, XDR, user and entity behavior analytics, network and OT intrusion detection, and identity threat detection. Comprehensive logging establishes the underlying evidence base across infrastructure, identity, application, network, and OT or legacy sources so that detections rest on complete and consistent data. The SIEM platform centralizes that data, applies correlation and detection rules, and enforces retention and time synchronization so events can be reconstructed accurately. Together these capabilities ensure that anomalies are seen early, attributed to the right entities, and preserved for the response actions that follow.

### Intelligent Detection Systems
#### Platform-Native Threat Detection
##### Platform-Native Detection Service Enablement and Tuning
##### Detection Capability Review
##### Addressing Detection Gaps
##### Alert Quality Optimization
##### Detection Coverage/MITRE ATT&CK Mapping Visualization Dashboard [V]
#### Adversary Emulation and Detection Validation
##### Breach and Attack Simulation Platform Deployment
##### Adversary Emulation Exercise Planning and Execution
##### Purple Team Exercise Coordination
##### Detection Efficacy Findings and Remediation Tracking
#### Correlated Threat Detection and Analytics
##### Security Telemetry Centralization
##### Unified XDR Platform Deployment (detection/correlation layer; complements endpoint pillar XDR response capability)
##### Custom XDR/Platform-Native Detection Rule Creation
##### Threat Intelligence Enrichment
##### Indicator of Compromise (IOC) Feed Management
##### Detection-Rule-as-Code / Version-Controlled Rule Deployment Pipeline [A]
#### Enterprise Threat Hunting Program (cross-source, hypothesis-driven; complements endpoint pillar's endpoint-scoped Advanced Threat Hunting)
##### Hunt Hypothesis Development and Prioritization
##### Cross-Source Hunt Execution (SIEM-wide)
##### Hunt Finding-to-Detection-Rule Conversion
#### Deception Technology (Honeytokens, Canary Accounts, Honeypots)
##### Honeytoken and Canary Credential Deployment
##### Decoy System/Honeypot Deployment
##### Deception Trigger Alerting and Investigation Routing
#### User/Entity Behavior Analytics (UEBA) / Insider Threat Detection (enterprise behavioral layer; complements data pillar's DLP insider-risk exfiltration analytics)
##### Behavioral Baseline Profiling (users, service/workload accounts)
##### Anomalous Behavior Alerting and Risk Scoring
##### Insider Threat Indicator Correlation and Investigation
#### Network/OT Intrusion and Anomaly Detection
##### Network Intrusion Detection System (NIDS) Deployment
##### OT/ICS-Aware Anomaly Detection (protocol-aware, passive, non-disruptive)
##### Anomaly Alert Triage and Escalation Workflow
#### Identity Threat Detection
##### Comprehensive Audit Logging
##### Authentication Activities Monitoring
##### Risky Sign-In Pattern Detection
##### Compromised Account Identification
##### SIEM Platform Integration
##### Cloud Infrastructure Identity Threat Monitoring
##### Identity Security Posture Scoring
### Comprehensive Logging
#### Infrastructure and Identity Logging
##### Control-Plane Activity Log Collection Centralization
##### Consistent Logging Coverage Enforcement (infrastructure/identity sources)
##### Authentication Events Capture
##### Identity Change Tracking
##### Identity Log Retention Extension
#### Platform and Data Service Logging
##### Resource Level Data Plane Logs
##### Log Storage Operations
##### Database Activity Auditing
##### Secrets Access Monitoring (platform data-plane logging layer; complements data pillar vault-infrastructure monitoring and identity pillar consumption/rotation monitoring)
##### NoSQL Operations Tracking
##### Other Data Services Coverage
##### Kubernetes Control Plane Logging
##### Container Runtime Monitoring
##### Container Image Tracking
##### Platform Logging Automation [A]
##### Consistent Logging Coverage Enforcement (platform/data-service sources)
#### Application and Workload Logging
##### Web Application Activities Logging
##### API Gateway Operations Monitoring
##### Serverless Function Execution Tracking
##### Business Process Workflows Logging
##### VM Monitoring Agents Deployment
##### Windows Security Event Collection
##### Linux System Log Gathering
##### Endpoint Protection Monitoring
##### Structured Application Logging
##### APM Telemetry
##### Application Security Event Logging
##### Web Application Attack Monitoring
##### Layer 7 Attack Attempt Capturing
##### API Abuse Tracking
#### Network Security Logging
##### Network Flow Logs Capturing
##### Firewall Activity Monitoring
##### DNS Query Data Collection
##### Network Event Correlation
##### Network Traffic Flow Analytics
#### OT/Legacy Telemetry Ingestion and Normalization
##### OT/Legacy Protocol Telemetry Collection (passive tap/span-based, non-disruptive)
##### Telemetry Normalization to Common Schema for SIEM Ingestion
##### Legacy System Log Format/Protocol Translation (serial, proprietary historian, etc.)
### SIEM Platform
#### SIEM Capabilities
##### SIEM Platform Deployment
##### Data Source Connections
##### Detection/Correlation Rule Configuration
##### Response Action Automation [A]
##### Dashboard Monitoring [V]
##### AI-Powered Analysis Integration [A]
#### Log Retention Strategy
##### Tiered Storage Routing (hot/cold tier assignment)
##### Long-Term/Archive Retention Policy Configuration
##### External Forwarding (to downstream systems, e.g., data lake, third-party archive)
##### Security Alert and Detection Data Retention/Archival Policy
#### Audit Log Integrity Protection
##### Write-Once/Immutable Log Storage Configuration
##### Log Administrator and System Administrator Duty Separation
##### Audit Processing Failure and Silent-Source Alerting
#### Time Synchronization
##### Windows Time Sync
##### Linux Time Sync
##### Custom NTP Servers
##### Timestamp Format Validation
##### Time Drift Monitoring
## Respond

Respond takes the findings that Detect produces and turns them into coordinated actions that contain, investigate, and neutralize threats before they affect mission capability. The domain is organized around three phases — incident preparation, incident detection, analysis, and investigation, and incident containment, recovery, and lessons learned — governed throughout by the incident response plan (IRP). Preparation establishes the standing capability, including team structure and training, security contacts, and automated notification workflows. The middle phase handles live incidents through automated ticket creation and enrichment, incident-scoped log analysis, evidence preservation, impact assessment, and severity-based escalation. The final phase executes containment and eradication through SOAR automation and isolation procedures, while reserving human approval for OT and safety-critical actions where automated response carries operational risk. A systemic lessons learned process closes each cycle, feeding improvements back into preparation so the program's response capability matures over time; the IRP is where the procedures each phase produces are consolidated into one authoritative document.

### Incident Preparation
#### Incident Response Development
##### Cloud Platform-Native Incident Response Runbook Development
##### Cloud-Native Threat Protection Platform Integration
#### Incident Response Team Structure and Training
##### Organize Team Structure
##### Develop Team Training
#### Incident Response Plan Testing and Exercises
##### Tabletop Exercise Planning and Facilitation
##### Functional Incident Response Exercise Execution
##### Exercise Findings and Plan Update Tracking
#### Security Contact Information
##### Cloud-Native Threat Protection Platform Security Contact Configuration
##### Security Contact Information Review and Update Cadence
#### Automated Notification Workflows [A]
##### Incident Notification Channel Configuration (email/chat/SMS/paging to IR team and stakeholders)
##### Monitoring Platform and Event Streaming Integration
#### Incident Reporting and External Communications
##### Regulatory/AO Incident Reporting Workflow and Timelines
##### External Stakeholder and Authority Notification Procedures
### Incident Detection, Analysis, and Investigation
#### Automated Incident Creation and Enrichment [A]
##### Automated Incident Ticket Creation from Correlated Detection Alerts [A]
##### Automated Context/Asset Enrichment (asset owner, criticality, prior incident history) [A]
##### XDR/SIEM-to-ITSM Integration for Incident Record Creation
#### Incident-Scoped Log Analysis and Investigation
##### Alert-to-Incident Correlation and Deduplication
##### Investigative Log Query and Collection (incident-scoped)
##### SIEM-Based Investigation Workbench Usage (queries, timelines, entity graphs)
#### Evidence Preservation and Forensic Capabilities
##### Evidence Collection Automation [A]
##### Forensic Analysis Tools Integration
##### Immutable Evidence Storage
##### Compliance and Legal Requirements
#### Asset Criticality and Business Impact Assessment
##### Business Impact Classifications
##### Business Impact Scoring Integration into Incident Prioritization
#### Automated Severity Scoring and Escalation [A]
##### Severity Scoring Model Definition (impact × criticality × confidence)
##### Automated Escalation Routing and Paging (severity-tiered) [A]
##### Incident Response Metrics Dashboard (MTTD/MTTR, open incidents by severity, SLA compliance) [V]
### Incident Containment, Recovery, and Lessons Learned
#### SOAR Capabilities [A]
##### SOAR Playbook Development and Automation Configuration [A]
##### SOAR-to-SIEM/Ticketing Integration
##### Automated Response Action Approval Workflow (human-in-the-loop for high-impact actions)
#### Automated Containment and Isolation Procedures [A]
##### Network Isolation Automation [A]
##### Account and Access Control Automation [A]
#### Human-in-the-Loop Containment (OT/safety-critical)
##### OT/Safety-Critical Asset Containment-Action Risk Classification (which actions are safe to automate vs. require human approval)
##### Human Approval Workflow Routing to OT/Plant Operations Personnel
##### Pre-Approved Manual Containment Runbook (safe isolation procedures per asset type, coordinated with OT operations)
#### Eradication and Threat Removal
##### Malware/Attacker-Artifact Removal and Persistence Eradication
##### Post-Compromise Credential and Secret Reset/Rotation (references identity pillar secret rotation)
##### Exploited-Vulnerability Closure Verification (prevent reinfection)
#### Classified Data Spillage Response
##### Spillage Identification and Scope Determination
##### Spillage Containment and Access Suspension
##### Contaminated Media and System Sanitization
##### Spillage Reporting and Authority Notification
#### Recovery and Return-to-Operations Validation (incident-specific; complements recover domain's backup/DR restoration)
##### Pre-Restoration Clean-State Verification
##### Post-Incident Heightened Monitoring (reinfection watch)
#### Systemic Lessons Learned Process
##### Lessons Learned Framework
##### Improvement Implementation Tracking
### Incident Response Planning
#### Incident Response Plan (IRP)
##### IRP Development and Authoring
##### IRP Review and Approval
##### IRP Periodic Review and Revision
## Recover

Recover returns affected systems and capabilities to a known good state after an incident, minimizing mission disruption and preserving continuity of operations. The domain covers backup automation and coverage, backup data protection, recovery readiness, and contingency planning as a connected whole. Backup automation and coverage ensures that in-scope systems, including OT and legacy assets, are backed up on a defined schedule and monitored for health and completeness. Backup data protection secures those backups through access controls, encryption, immutability, and geographic redundancy so that recovery data itself cannot be corrupted or destroyed by an adversary. Recovery readiness validates that the program can actually restore within its defined RTO and RPO objectives, exercising disaster recovery and manual fallback procedures. Contingency planning consolidates the objectives, procedures, and test results the other three areas produce into the contingency plan (CP), the domain's governing document. The domain closes the Operate loop by restoring the defended baseline that the Protect pillar originally established.

### Backup Automation and Coverage
#### Backup Coverage Strategy
##### Backup Scope/Coverage Requirements Definition (which systems/data classes require backup, by criticality tier)
##### Coverage Gap Analysis across Supported, Unsupported, and OT/Legacy Backup Workstreams
##### Backup Coverage Strategy Periodic Review and Update
#### Automated Backup for Supported Services [A]
##### Automated Backup Job Deployment and Scheduling [A]
##### Backup Schedule/Retention/Scope Parameter Configuration
#### Backup Unsupported Services
##### Native Backups
##### Custom Backups
#### OT/Legacy Configuration and Engineering Backup
##### Engineering Workstation/PLC Configuration Backup (passive/non-disruptive export)
##### OT Asset Firmware and Configuration Version Archival
##### OT Backup Restoration Coordination with Plant Operations (scheduled maintenance windows)
#### Backup Policy Enforcement
##### Automated Backup Policy Assignment/Binding to In-Scope Resources [A]
##### Backup Policy Definition and Scope/Retention Standards
#### Backup Health and Operations Monitoring
##### Backup Health Monitoring
##### Alert Configuration
##### Backup Integrity/Restorability Verification (checksum/corruption detection) [A]
##### Backup/DR Posture Dashboard (job success rate, RTO/RPO compliance, coverage gaps) [V]
#### Backup Compliance and Coverage Monitoring
##### Backup Policy/Retention Compliance Monitoring
##### Backup Coverage Gap Identification and Remediation
### Backup Data Protection
#### Backup Access and Operations Security
##### Access Control Configuration (complements identity pillar's privileged access management for backup admin roles)
##### Destructive Backup Operation Protection (dual-auth/MFA for backup deletion/modification)
#### Backup Data Encryption
##### Encryption Configuration (applies data pillar's default data-at-rest encryption standards to backup storage)
##### Backup Encryption Key Lifecycle Management (complements data pillar's key management plan (KMP))
#### Backup Immutability and Redundancy
##### Immutability Configuration
##### Geographic Redundancy
### Recovery Readiness
#### Recovery Objective Definition (RTO/RPO)
##### RTO/RPO Determination per System/Data Criticality Tier (informed by manage pillar's business impact analysis (BIA))
##### RTO/RPO Validation against Actual Recovery Test Results
#### Backup Recovery Testing
##### Recovery Testing Strategy
##### Recovery Procedure Validation
#### Disaster Recovery Capabilities
##### Full-Scale Disaster Recovery/Failover Exercise (system/site-level)
##### DR Exercise Findings Remediation and Plan Update
#### Alternate Site and Telecommunications Readiness
##### Alternate Processing/Work Site Designation and Agreement
##### Alternate Telecommunications Service Agreement and Redundancy
#### Manual/Fail-Safe Operational Fallback Readiness
##### Manual Operational Procedure Documentation (per critical system/process)
##### Fail-Safe/Degraded-Mode Operational Training and Drills
##### Fallback Trigger Criteria and Activation Authority Definition
### Contingency Planning
#### Contingency Plan (CP)
##### CP Development and Authoring
##### CP Review and Approval
##### CP Periodic Review and Revision
