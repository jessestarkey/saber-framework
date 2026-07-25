Part of the Full Stack Security Design Framework (FSSDF) outline. See `full-stack-security-design-framework-outline.md` for the issue-tracker hierarchy legend, the full pillar index, and the cross-pillar annotation convention. See `full-stack-security-design-framework-introduction-detailed.md` for framework purpose, the POMAV model, pillar domains, document conventions, and the control mapping and outcome and activity metadata methodologies.

# Manage

Manage covers the mission assurance functions that hold the security program accountable and keep it improving rather than static. Where Protect builds defenses and Operate runs them, Manage governs both, establishing who decides what an acceptable posture is and how that decision is documented and defended. The pillar is organized into three domains. Governance defines the policies, roles, third-party and AI/ML oversight, and authorization artifacts that give the program its structure. Risk analyzes threats and vulnerabilities, records and prioritizes findings, and drives remediation to a resourced conclusion. Compliance collects evidence, monitors control effectiveness, and demonstrates that requirements continue to be met over time. Together these domains translate the SETA ISSE's JSIG-derived, AO-scoped requirements into an oversight structure that the Protect and Operate pillars can be held against.

## Governance

Governance establishes the policies, organizational structures, and authorization artifacts that determine how the security program is designed and who is accountable for its decisions. It makes the technical choices in Protect and Operate traceable to a named authority rather than to implicit engineering convention. The domain spans five areas of scope. The security governance structure and policy and awareness capabilities define the policy hierarchy, roles and responsibilities, steering committee, and training that set expectations across the program. Third-party and supply chain governance extends that oversight to vendors and the software and hardware supply chain, including the supply chain risk management plan, and AI/ML governance adds a dedicated approval layer for machine learning use cases, responsible AI principles, and a governance review board. Authorization management carries the program toward an Authorization to Operate, producing the Security Architecture and Design Document, the Security Implementation Plan, the System Security Plan, categorization, traceability matrix, and Body of Evidence that an AO adjudicates. These capabilities fit together as one accountable line from policy through authorization.

### Security Governance Structure
#### Security Policy Framework
##### Policy Framework Structure Definition (policy/standard/procedure hierarchy)
##### Policy-to-Control Mapping (JSIG-tailored control family alignment)
##### Policy Taxonomy and Scope/Applicability Definition
#### Security Roles and Responsibilities
##### Role Definition for Security Functions (ISSO, ISSM, ISSE, AO, etc.)
##### Role Assignment and RACI/Responsibility-Matrix Documentation
##### Roles and Responsibilities Periodic Review
#### ISSO/ISSM Appointment Letters
##### Appointment Letter Template Development
##### Appointment Letter Issuance and Tracking
##### Appointment Letter Renewal/Update on Personnel Change
#### Security Governance and Steering Committee
##### Committee Charter and Membership Definition
##### Meeting Cadence and Decision-Authority Definition
##### Governance Decision/Action Item Tracking
##### Security Program Metrics/Posture Dashboard for Leadership Reporting [V]
#### Zero Trust Maturity Assessment and Roadmap
##### Zero Trust Maturity Self-Assessment (DoD ZT reference architecture pillars)
##### Target-Level Gap Identification and Roadmap Development
##### Roadmap Progress Tracking and Reassessment
### Policy and Awareness
#### Policy Lifecycle Management
##### Policy Drafting/Authoring Workflow
##### Policy Review and Approval Cadence
##### Policy Retirement/Supersession Process
##### Policy Publication and Version Control
##### Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable [A]
#### Policy Exception Management
##### Exception Request and Risk-Based Approval Workflow
##### Exception Tracking and Expiration Enforcement
##### Exception Trend Reporting
#### Security Awareness and Training Program
##### Baseline Security Awareness Training (annual, all personnel)
##### Role-Based Specialized Training (privileged users, developers, OT operators)
##### Training Completion Tracking and Enforcement
#### Rules of Behavior and Acceptable Use Policy
##### Rules of Behavior Drafting and Publication
##### User Acknowledgment Collection and Tracking (initial and periodic re-acknowledgment)
##### Non-Acknowledgment/Violation Escalation Workflow
### Third-Party and Supply Chain Governance
#### Vendor Security Risk Assessment (general vendor population; AI/ML vendors receive additional scrutiny under AI/ML governance)
##### Vendor Security Questionnaire/Assessment Process
##### Vendor Risk Tiering and Periodic Reassessment
##### Vendor Assessment Findings Remediation Tracking
#### Contract Security Requirements
##### Standard Security Clause Library (contract language templates)
##### Contract Security Requirement Flow-Down Verification
##### Contract Security Compliance Monitoring
#### Supply Chain Risk Assessment and Dependency Mapping
##### Software/Hardware Supply Chain Risk Assessment
##### Critical Component/Vendor Dependency Mapping
##### Supply Chain Risk Finding Remediation Tracking
#### Hardware and Firmware Provenance Verification
##### Trusted Supplier and Authorized Reseller Sourcing Requirements
##### Counterfeit and Tamper Detection at Receipt
##### Firmware Provenance and Integrity Verification
#### Supply Chain Risk Management Plan (SCRM)
##### SCRM Development and Authoring
##### SCRM Review and Approval
##### SCRM Periodic Review and Revision
### AI/ML Governance
#### AI/ML Use Case Inventory (risk tiering) (governance/approval layer; consumes machine learning domain's technical model registration and inventory)
##### AI/ML System/Use-Case Discovery and Inventory Intake Process
##### Risk Tiering Methodology and Criteria Definition
##### Inventory Periodic Review and Reassessment
#### Responsible AI Policy and Principles
##### Responsible AI Policy Development (fairness, transparency, accountability, safety)
##### Principle-to-Control Mapping (linking policy to machine learning domain technical controls)
##### Policy Publication and Awareness
#### AI/ML Governance Review Board
##### Review Board Charter and Membership Definition
##### Use-Case Review/Approval Workflow (gated by risk tier)
##### Review Board Decision Tracking and Escalation
#### AI/ML Regulatory Mapping (NIST AI RMF, DoD RAI) (AI/ML-specific layer; complements compliance pillar's general regulatory compliance mapping)
##### Regulatory/Framework Requirement Mapping and Gap Analysis
##### Control-to-Requirement Traceability Maintenance
##### Regulatory Landscape Monitoring and Update Process
#### AI/ML Vendor/Model Risk Assessment (AI/ML-specific governance/approval layer; complements third-party governance's general vendor security risk assessment and machine learning domain's technical model/API risk assessment)
##### Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow
##### Governance-Level Risk Assessment Findings Escalation and Remediation Tracking
### Authorization Management
#### Security Architecture and Design Document (SADD)
##### SADD Development and Authoring
##### SADD Review and Approval
##### SADD Periodic Review and Revision
#### Security Implementation Plan
##### Security Implementation Plan Development and Authoring
##### Security Implementation Plan Review and Approval
##### Security Implementation Plan Periodic Review and Revision
#### System Security Plan (SSP)
##### SSP Development and Authoring
##### SSP Review and Approval
##### SSP Periodic Review and Revision
##### SSP Machine-Readable Authoring/Maintenance (OSCAL doc-as-code) [A]
#### Information Categorization and Selection Checklist (ITCSC)
##### Information Type Identification and Inventory (per NIST SP 800-60/CNSSI 1253)
##### Provisional Impact Value Assignment per Information Type
##### ITCSC Periodic Update (system change-driven)
#### Security Categorization
##### System-Level CIA Impact Determination (aggregated from ITCSC provisional values)
##### Categorization Documentation and AO Concurrence
##### Categorization Periodic Reassessment
#### System Validation Letter
##### Validation Letter Drafting and Evidence Compilation
##### Validation Letter AO/DAO Submission and Tracking
##### Validation Letter Renewal on System Change
#### System Interconnection Agreements (ISA/MOU/MOA)
##### Interconnecting System Identification and Boundary Documentation
##### ISA/MOU/MOA Development and Signatory Approval
##### Interconnection Agreement Periodic Review and Renewal
#### Authorization to Operate (ATO) Process
##### ATO Package Assembly and Submission
##### AO Risk Determination and Adjudication Tracking
##### ATO Condition/POA&M Closure Tracking
#### Body of Evidence (BOE) Compilation
##### BOE Artifact Inventory and Collection
##### BOE Completeness/Quality Review
##### BOE Version Control and Submission Packaging
#### Security Controls Traceability Matrix (SCTM)
##### SCTM Development (control-to-implementation mapping)
##### SCTM Review and Validation against SSP
##### SCTM Periodic Update (control change-driven)
##### SCTM Automation via Machine-Readable Format (OSCAL) for Tool-Based Control Traceability [A]
#### Ongoing Authorization
##### Continuous Monitoring Data Feed into Authorization Posture (consumes compliance pillar's continuous monitoring program)
##### Risk-Based Reauthorization Trigger Criteria
##### Periodic Authorization Status Reporting
## Risk

Risk analyzes threats and vulnerabilities, processes findings from across the program, and converts them into prioritized, resourced remediation work. It gives the program a defensible basis for deciding which exposures to accept, which to mitigate, and in what order. The domain is organized into three areas. Risk assessment and treatment establishes the methodology, appetite and tolerance, risk register, and the assessment and reporting artifacts, including the security assessment plan, security assessment report, risk assessment report, and plan of action and milestones. Threat intelligence adds a strategic, program-level view of the threat landscape that complements the operational intelligence work in the Operate pillar's detect function. Enterprise risk prioritization then ranks remediation across teams and grounds business impact analysis so that limited effort is directed at the highest-consequence exposures first. The capabilities move from measuring risk, to understanding the threats that drive it, to sequencing the work that reduces it.

### Risk Assessment and Treatment
#### Risk Assessment Methodology
##### Risk Assessment Methodology Definition (qualitative/quantitative scoring model)
##### Methodology Application Guidance and Training
##### Methodology Periodic Review and Update
#### Risk Appetite and Tolerance Definition
##### Risk Appetite/Tolerance Statement Development (per mission/data criticality)
##### Tolerance-to-Acceptance-Authority Tier Alignment
##### Periodic Review and Revision
#### Risk Register and Tracking
##### Risk Register Structure and Intake Process
##### Risk Owner Assignment and Status Tracking
##### Risk Register Periodic Review and Reporting
##### Risk Register Automation/Integration with POA&M and SCTM (single source of truth) [A]
##### Enterprise Risk Posture Dashboard (risk register status, POA&M aging, appetite/tolerance threshold breaches) [V]
#### Risk Acceptance Process (residual-risk acceptance decision; complements governance's policy exception management)
##### Risk Acceptance Request and Approval Workflow (authority-tiered by risk level)
##### Risk Acceptance Documentation and Expiration Tracking
##### Risk Acceptance Periodic Re-Review
#### Security Assessment Plan
##### Security Assessment Plan Development and Authoring
##### Security Assessment Plan Review and Approval
##### Security Assessment Plan Periodic Review and Revision
#### Security Assessment Report (SAR)
##### SAR Development and Authoring (assessor findings documentation)
##### SAR Review and Validation
##### SAR Delivery to AO/Stakeholders
#### Risk Assessment Report (RAR)
##### RAR Development and Authoring (risk-focused synthesis of SAR findings)
##### RAR Review and Validation
##### RAR Delivery to AO/Stakeholders
#### Plan of Action and Milestones (POA&M)
##### POA&M Item Creation and Tracking (findings-to-remediation-plan mapping)
##### POA&M Milestone Monitoring and Status Reporting
##### POA&M Closure Verification and Evidence Collection
#### Emerging Technology Risk Assessment
##### Emerging Technology Horizon Scanning
##### Technology Adoption Risk Assessment Process
##### Emerging Tech Risk Findings Integration into Risk Register
### Threat Intelligence (strategic/program layer; complements detect pillar's operational threat intelligence enrichment and IOC feed management)
#### Threat Intelligence Program
##### Threat Intelligence Program Charter and Source/Feed Strategy
##### Threat Intelligence Analyst Function/Roles Definition
##### Program Maturity Assessment and Periodic Review
#### Threat Landscape Monitoring
##### Strategic Threat Actor/Campaign Tracking (Sector/Mission-Relevant)
##### Emerging TTP (tactics, techniques, procedures) Monitoring
##### Threat Landscape Reporting to Leadership/Risk Function
#### Indicator Sharing and Enrichment (external/inter-org sharing and strategic curation; complements detect pillar's operational IOC feed management and alert enrichment)
##### Inter-Org/ISAC Indicator Sharing Participation
##### Strategic Indicator Curation and Quality Vetting
##### Indicator Hand-Off to Detect Pillar's IOC Feed Management
### Enterprise Risk Prioritization
#### Risk-Based Remediation Prioritization
##### Enterprise Remediation Ranking Model (consumes risk assessment methodology scores and risk appetite/tolerance thresholds)
##### Cross-Team Remediation Prioritization Workflow
##### Prioritization Periodic Recalibration
#### Business Impact Analysis (BIA) (enterprise-wide/strategic BIA; feeds recover pillar's RTO/RPO determination and complements respond pillar's incident-scoped business impact assessment)
##### BIA Methodology Definition and Criticality Tiering
##### BIA Execution per System/Mission-Critical Process
##### BIA Periodic Review and Update (system/mission change-driven)
## Compliance

Compliance continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to demonstrate that requirements are met on an ongoing basis. It produces the evidentiary record that shows the design decisions made across Protect, Operate, and the rest of Manage are implemented and operating as intended. The domain covers four areas of scope. Regulatory and framework compliance maps external obligations such as FISMA, DFARS, and CMMC to controls and runs automated technical control monitoring alongside evidence collection and retention. The continuous monitoring program maintains the ConMon plan, the formal control assessment cadence, and the annual security review that feed authorization posture. Audit management coordinates internal and external audits and tracks their findings to closure, and privacy compliance adds program-level privacy management and privacy impact assessments that complement the machine learning domain's technical privacy controls. These capabilities keep the program's compliance state current between formal assessments rather than reconstructing it only when an audit arrives.

### Regulatory and Framework Compliance
#### Regulatory Compliance Mapping
##### Regulatory/Framework Requirement Inventory (FISMA, DFARS, CMMC, sector-specific)
##### Requirement-to-Control Mapping and Gap Analysis
##### Regulatory Landscape Monitoring and Update Process
#### Automated Technical Control Compliance Monitoring (STIG/benchmark scan-based; complements continuous monitoring program's formal RMF assessment cadence; aggregates technical scan results from endpoint pillar configuration compliance scanning and application pillar ASD STIG compliance) [A]
##### Technical Control Compliance Status Aggregation and Scheduling [A]
##### Compliance Drift Detection and Alerting [A]
##### Non-Compliant Finding Remediation Tracking
#### Compliance Evidence Collection and Retention (program-level evidence repository/retention; aggregates pillar-level evidence automation feeds, e.g., application pillar's compliance evidence collection automation)
##### Evidence Collection Automation (per control/assessment cycle) [A]
##### Evidence Repository Management and Retention Policy Enforcement
##### Evidence Completeness/Quality Validation
##### Compliance Posture Dashboard (control status, audit findings, POA&M aging) [V]
### Continuous Monitoring Program
#### Continuous Monitoring Plan (ConMon)
##### ConMon Development and Authoring
##### ConMon Review and Approval
##### ConMon Periodic Review and Revision
#### Control Assessment Scheduling (formal RMF ConMon assessment cadence; complements regulatory compliance's automated technical control monitoring)
##### Control Assessment Calendar/Cadence Definition (per control family/frequency tier)
##### Assessor Assignment and Coordination
##### Assessment Completion Tracking and Reporting
#### Annual Security Review (RMF/ConMon-mandated control assessment; complements audit management's independent internal audit function)
##### Annual Review Scope and Methodology Definition
##### Annual Review Execution and Findings Documentation
##### Annual Review Findings Integration into Risk Register/POA&M
### Audit Management
#### Internal Audit Program
##### Internal Audit Charter and Scope Definition
##### Audit Schedule/Cadence and Execution
##### Audit Findings Tracking and Remediation Verification
#### External Audit Coordination
##### External Audit Request/Notification Intake Process
##### Audit Evidence Packaging and Response Coordination
##### External Audit Findings Tracking and Closure
### Privacy Compliance (governance/program layer; complements machine learning domain's technical privacy controls, e.g. PII handling, differential privacy, privacy-attack testing)
#### Privacy Program Management
##### Privacy Program Charter and Policy Development
##### Privacy Roles and Responsibilities Definition (privacy officer, data stewards)
##### Privacy Program Periodic Review
#### Privacy Impact Assessments (PIA)
##### PIA Trigger Criteria and Intake Process (new systems/data collection)
##### PIA Execution and Documentation
##### PIA Periodic Review/Reassessment on System Change
