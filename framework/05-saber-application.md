# AP: Application

Application ensures that software is developed, deployed, and maintained securely, extending zero trust principles into the delivery pipeline that produces a program's applications. The domain holds the software supply chain to the same verification standard as the runtime environment, so that trust in an application comes from evidence rather than assumption. Its scope follows the software lifecycle through planning, requirements, and design, development and continuous integration, testing and continuous delivery, certification to field, and operations and continuous monitoring. The early stages onboard each new project and establish its security requirements and threat models. The build and test stages then add automated controls such as static and dynamic analysis, secret and dependency scanning, software bills of materials, image signing, and build provenance attestation. Next, the certification to field stage weighs deployment risk against defined thresholds and verifies artifact integrity before release, and the operations stage sustains that assurance through inventory, registry hygiene, and consolidated vulnerability reporting. The domain's current scope is server-side software and the interfaces it exposes. Client-side, mobile, thick-client, and desktop application security, such as on-device data protection, certificate pinning, anti-tamper, and resistance to reverse engineering, falls outside it. This is because every testing outcome here assumes a reachable server-side target rather than a binary in a user's hands, so a program fielding that kind of software carries those requirements through its own tailoring until a future revision brings them in. Lastly, many of the domain's outcomes are pipeline-integrated checks and gates that carry the Automate discipline, which reflects how much this domain depends on engineering automation.

The CI/CD pipeline diagram below summarizes the domain's five capabilities as pipeline stages. It shows each capability's representative gates rather than every outcome, since the outline itself is the exhaustive listing:

```mermaid
%%| label: fig-cicd-pipeline
%%| caption: Figure 5-1: CI/CD Pipeline
flowchart TB
    subgraph AP1["Planning, Requirements, and Design (AP-1)"]
        direction TB
        INTAKE["Application Intake and Onboarding<br/>AP-1.2"]
        REQ["Security Requirements Definition<br/>AP-1.3"]
        TM["Application Threat Modeling<br/>AP-1.4"]
    end

    subgraph AP2["Development and Continuous Integration (AP-2)"]
        direction TB
        SAST["SAST<br/>AP-2.3"]
        SECRET["Secret Scanning<br/>AP-2.4"]
        DEP["Dependency Review / SBOM Generation<br/>AP-2.8, AP-2.11"]
        IMGSIGN["Image Signing<br/>AP-2.13"]
        SIGN["Signed/Verified Pipeline Definitions<br/>AP-2.23"]
        SLSA["Build Provenance and Attestation SLSA<br/>AP-2.24"]
    end

    subgraph AP3["Testing and Continuous Delivery (AP-3)"]
        direction TB
        DAST["DAST<br/>AP-3.2"]
        STIG["Application Security Development<br/>(ASD) STIG Compliance<br/>AP-3.3"]
        API["API Security Testing<br/>AP-3.4"]
        PEN["Penetration Testing<br/>AP-3.5"]
    end

    subgraph AP4["Certification to Field (AP-4)"]
        direction TB
        BUNDLE["Artifact Bundle Integrity Verification<br/>AP-4.2"]
        GATE["Deployment Risk Threshold Evaluation<br/>AP-4.5"]
        ROLL["Progressive Delivery / Rollback Governance<br/>AP-4.6"]
    end

    subgraph AP5["Operations and Continuous Monitoring (AP-5)"]
        direction TB
        VULN["Unified Vulnerability Dashboard<br/>AP-5.6"]
        SECAUDIT["Secrets Management Audit<br/>AP-5.8"]
        RASP["Runtime Application Self-Protection RASP<br/>AP-5.9"]
    end

    AP1 --> AP2 --> AP3 --> AP4 --> AP5
```

## AP-1: Planning, Requirements, and Design

Planning, Requirements, and Design covers the work that has to be finished before anyone writes a line of application code. This means knowing what application security capability the program actually has, turning the AO-tailored control set into requirements a developer can build and a tester can verify, and reasoning about how a design could be attacked while it is still cheap to change. Its four outcomes feed one another. First, the gap assessment sizes the capability and funding the program will need. Second, intake and onboarding turn a team's request into a recognized project that owes the per-project work the next two outcomes define. Third, threat modeling surfaces the design weaknesses no downstream scanner will ever find. Lastly, requirements definition binds these into a signed baseline that the later stages measure against. None of this capability is a pipeline control, since the automated gates that enforce these decisions belong to Development and Continuous Integration and the stages after it.

### AP-1.1: Capability Gap Identification and Planning

**Description:** Capability Gap Identification and Planning establishes where the program's application security capability stands today and what reaching the target state will take, measured against the Application domain's own leaf outcomes as tailored for the program and the AO-tailored control set the introduction's Control Mapping Methodology produces. Assess the tooling, processes, and skills already in place, record the distance from that target as a ranked gap register written in the same terms the rest of the domain is built in, sequence the entries into a roadmap, and secure the funding and staffing each one needs. Treat the result as the planning input the rest of the Application domain draws on rather than as an assessment of whether controls are implemented, since the formal assessment of implemented controls against the tailored baseline is the Manage pillar's compliance work. In other words, a gap recorded here is a missing capability, not an assessment finding.

**NIST Control Mapping:**

- **SA-2 (partial):** claimed partial and split by subject with Security Requirements Definition. Resourcing and Budget Planning for Gap Closure produces the resource determination and the discrete application security line item in the program's budget submission here, while the high-level security requirements determination the same control names is produced there. The two are tracked together before SA-2 can be treated as satisfied. SA-2 has no enhancements defined in SP 800-53 Rev 5, so this base-control citation is already the maximum available specificity.
- **SA-3 (partial):** claimed partial because this outcome supplies the planning and resourcing stage of the secure development lifecycle the control requires the program to define, while the Application domain's later capabilities carry the remaining stages. The base control is cited because SA-3's enhancements address preproduction environment management, live data use, and technology refresh, none of which this outcome performs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the planning work applies wherever the program develops software, ahead of and independent of where the resulting application is hosted.
- **Cyber-Physical System (OT/ICS):** included because that same planning work applies to software that runs on or manages control systems as squarely as it does to conventional software.
- **Air-Gapped/Isolated:** included on the same basis, since the constraint in that environment falls on tooling availability rather than on the planning itself.

**Affected Components:**

- **Application/API:** the application and interface estate whose security tooling, processes, and skills are assessed, recorded as gaps, sequenced, and funded here.

**Security Impact:** Moderate

#### AP-1.1.1: Current-State Security Capability Assessment

**Description:** Inventory the application security tooling, processes, and skills the program has in place today, and record the assessed state of each against the target capability the tailored Application domain defines.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Assess what is actually operating rather than what is procured or documented, since a purchased scanner nobody runs and a written process nobody follows both read as present on a paper inventory and as absent to an attacker.

#### AP-1.1.2: Gap Analysis Against Control/Requirement Baseline

**Description:** Compare the assessed current state against the AO-tailored control set and the Application domain's tailored leaf outcomes, and record each shortfall as a discrete, owned entry in the gap register.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Keeping each gap discrete and separately owned is what makes the register usable downstream. A single entry reading "application security is immature" cannot be sequenced, costed, or closed, whereas an entry naming one missing capability can be.

#### AP-1.1.3: Capability Roadmap and Prioritization

**Description:** Rank the gap register by security impact and dependency order, and sequence the entries into a dated roadmap showing when each capability is expected to be in place.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Dependency order constrains the ranking as much as impact does, because several application security capabilities are worthless out of sequence. For example, a finding-triage workflow is worthless before any scanner produces findings, and build-gate thresholds are worthless before a build pipeline exists.

Where the program has populated the metadata schema across its tailored outcomes, this roadmap is the Application domain's own input to the sequencing and phasing decisions the Security Implementation Plan makes rather than a competing artifact.

#### AP-1.1.4: Resourcing and Budget Planning for Gap Closure

**Description:** Determine the staffing, tooling, and licensing each roadmap item requires, and establish a discrete application security line item in the program's budget submission to fund it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the resource determination and budget line item dimensions of the outcome's SA-2 (partial) mapping. It is the outcome's only Level 1 activity because the control requires a discrete, identifiable security line item rather than security funding absorbed into general engineering.

Its Cost rating reflects the planning work itself, not the funding it allocates, since the cost of the capabilities being funded is carried by the activities that build them. The annual cadence follows the program's budget cycle, so the roadmap has to be current before the submission window rather than after it.

### AP-1.2: Application Intake and Onboarding

**Description:** Security requirements and threat models, along with their vendor-product counterparts, attach only to projects the program knows exist, and Application Intake and Onboarding is the front door that establishes that knowledge before any design or deployment work begins. Stand up a single intake path through which a team proposes a new application, a major addition to an existing one, or the deployment of a self-hosted third-party or COTS product. Capture the purpose, the accountable owner and sponsor, whether the team is building the software or acquiring it, and the team's own account of the data, exposure, and regulatory scope involved, then review the request into an approved, provisionally registered project. Keep the record deliberately thin, since it is the trigger that starts the per-project work of this capability rather than the authoritative inventory entry or the formal classification that later stages produce.

**NIST Control Mapping:**

- **SA-3 (partial):** claimed partial for the project-initiation stage of the secure development lifecycle. Capability Gap Identification and Planning claims the same control partial for the planning and resourcing stage and defers the remaining stages to the Application domain's later capabilities. This outcome is one of those stages, so the two partial claims are tracked jointly, alongside the domain's other contributions, before SA-3 can be treated as satisfied. The base control is cited for the same reason it is cited there, because SA-3's enhancements address preproduction environment management, live operational data use, and technology refresh, none of which this outcome performs. The claim is split across two activities by which part of the control each carries. Intake Request Submission and Initial Project Registration assigns and identifies the security roles and responsibilities the control requires be defined and filled for a specific project. Intake Review and Onboarding Approval, in turn, is the point at which the program's risk management process first engages that project.
- **Declined:** RA-2 and RA-3 are not claimed. What a team reports at intake is a self-declared, unverified expectation recorded before a design exists, which is neither a categorization issued against the program's information-type definitions nor a risk assessment in RA-3's sense. Thus, impact-level categorization of the system remains the Manage pillar's Security Categorization, formal labeling remains the Data domain's Data Discovery, Labeling, and Classification, and risk assessment at release granularity remains Deployment Risk Threshold Evaluation's. The full reasoning is recorded on Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five environments apply on the same basis as the rest of the capability, since intake is administrative work performed before any hosting decision has been made.

**Affected Components:**

- **First-Party/Custom Application Code:** the program-built applications and major additions to them that teams propose through the intake path, which the review admits into the secure development lifecycle.
- **Self-Hosted Third-Party Application (COTS):** the vendor products whose deployment enters through the same front door, recognized and routed to their own downstream security work rather than to requirements definition.

**Security Impact:** Moderate

#### AP-1.2.1: Intake Request Submission and Initial Project Registration

**Description:** Establish a single submission path for proposing a new application, a major addition to an existing one, or the deployment of a self-hosted third-party or COTS product, record as a provisional project record the application's purpose, whether the program builds it or acquires and deploys it as a vendor product, the named application owner and program sponsor accountable for its security, and the expected delivery timeline, and document the intake form's required fields in the ASP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the roles-and-responsibilities dimension of the outcome's SA-3 (partial) mapping, since naming an accountable owner and sponsor is where the security roles the control requires the program to define are filled for a specific project.

A single path is the substance of the deliverable. A program with several informal ways to start a project has, in practice, no way to know a project started. As a result, the requirements and threat-modeling obligations that follow, or their vendor-product counterparts, attach only to the teams that happened to ask. Recording whether the submission is a build or the deployment of a self-hosted third-party or COTS product lets Routing and Handoff to Downstream Security Work send each down its correct downstream path. Otherwise, every submission defaults toward requirements definition and threat modeling regardless of whether the program is writing any code at all.

The record opened here is provisional and holds only what is known before design begins, deliberately far short of the authoritative inventory entry Application Registration and Inventory Logging creates at fielding.

#### AP-1.2.2: Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire

**Description:** Have the requesting team answer a short, fixed questionnaire on the kinds of data the application will handle, the networks and user populations it will be reachable from, and any regulatory or contractual scope it falls under, attach the answers to the intake record as self-reported, unverified input, and document the questionnaire's fixed content in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** RA-2 is deliberately not claimed, since categorizing the system and its information types at the impact level is the Manage pillar's Security Categorization. What is collected here is a requesting team's expectation rather than a categorization issued against the program's information-type definitions. That is the same basis on which the Data domain's Data Discovery, Labeling, and Classification declines the control. RA-3 is deliberately not claimed either, because an unverified declaration made before a design exists is not a risk assessment in that control's sense. Assessment at release granularity is held by Deployment Risk Threshold Evaluation, and the model-side equivalent is held by the Artificial Intelligence domain. Claiming a self-reported questionnaire alongside them would blur a distinction the framework keeps clean.

Marking the answers unverified on the record keeps a convenient early guess from being read months later as an authoritative classification. This activity is Level 2 rather than Level 1 because it carries no control claim of its own, and its consumer, Application Threat Modeling's Risk-Based Threat Modeling Scoping and Triage, is itself Level 2. The mandatory floor is that a threat model exists and is reviewed at the design-review gate, which holds whatever a team reported at intake. Thus, the questionnaire improves how well that effort is aimed rather than whether it happens at all.

#### AP-1.2.3: Intake Review and Onboarding Approval

**Description:** Review each submitted request with the PMO ISSE, confirm that the ownership and reported scope are complete and plausible enough to plan against, and record an approval, rejection, or request for more information as the decision that admits the project into the secure development lifecycle.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the risk-management-integration dimension of the outcome's SA-3 (partial) mapping. It is the first point at which the program's risk management process engages a specific project rather than the development process in general.

Review turnaround is the design constraint that decides whether the front door is used. A decision returned in days is a step teams take, while one that takes weeks is an obstacle teams route around by starting work and asking afterward, which is the exact failure this outcome exists to prevent. Approval here admits a project into the lifecycle and is not an authorization decision, which remains the AO's under the authorization process the introduction's Relationship to RMF section describes.

#### AP-1.2.4: Routing and Handoff to Downstream Security Work

**Description:** On approval, have the intake tooling open linked, tracked items for the project's downstream security work and assign them to the named owner with the intake record and questionnaire answers as their input, routing a program-built application to Security Requirements Definition and Application Threat Modeling and routing a self-hosted third-party or COTS deployment instead to Governance's Vendor Security Risk Assessment, Application Threat Modeling's COTS/Third-Party Integration Boundary Threat Modeling, and Secure Application Baselines and Vulnerability and Patch Management.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no control claim of its own, since it is the mechanical consequence of the approval decision rather than an independently control-bearing action. It is Level 1 because a handoff that does not fire leaves the mandatory downstream outcomes attached to nothing. It is tagged Automate for the tool-driven creation of the linked items, which replaces a notification someone has to remember to send and an expectation that a team will open its own security work. After all, an intake form that ends in an email is indistinguishable, a month later, from no intake at all. Carrying the questionnaire answers forward with the tracked items makes them usable by Risk-Based Threat Modeling Scoping and Triage without the receiving reviewer having to go find the intake record.

The branch on the posture recorded at Intake Request Submission and Initial Project Registration exists because Security Requirements Definition assumes a team is designing or writing the software. That outcome has no control-derived requirement to trace when the "project" is instead standing up a vendor-supplied product the program did not write. For that posture, whether the vendor itself can be trusted is a question for Governance's Vendor Security Risk Assessment. The trust boundaries and data flows the program's own integration work creates around the product belong to Application Threat Modeling's COTS/Third-Party Integration Boundary Threat Modeling. How the deployed instance is configured and kept patched belongs to Baseline Configuration Standards under Secure Application Baselines and to Configuration Policy Orchestration under Vulnerability and Patch Management, both in this domain. Routing there instead of to requirements definition corrects where the work already lives rather than adding a new mechanism. Thus, this activity's only added responsibility is recognizing the posture and opening the tracked items against the right destinations.

### AP-1.3: Security Requirements Definition

**Description:** Security Requirements Definition converts the AO-tailored control set into application-level requirements a developer can implement and a tester can verify. As a result, a team building to the requirements is building to the controls without ever reading the SABER. Trace each applicable control to one or more concrete requirements, specify the non-functional security behavior the application must exhibit, check the resulting set against the threats Application Threat Modeling identifies, and baseline it under formal sign-off before design proceeds. The approved requirements baseline, rather than this framework, is what the performer's design and test artifacts are written against.

**NIST Control Mapping:**

- **SA-2 (partial):** claimed partial for the determination of high-level application security requirements, the counterpart to the resource and budget determination Capability Gap Identification and Planning holds, and the two are tracked jointly.
- **SA-4 (partial):** claimed partial for the security functional, strength-of-mechanism, and assurance requirements this outcome produces, which are the substance that acquisition language later carries. The contractual mechanics of flowing those requirements down to a performer belong to the Manage pillar's third-party and supply chain governance. The base control is cited because SA-4's enhancements govern what a developer must deliver back rather than how the requirements themselves are specified.
- **SA-8 (partial):** claimed partial for the security engineering principles applied in deriving requirements from controls, with the base control cited because each SA-8 enhancement names one specific principle and none of them describes the derivation work more precisely than the control's general intent.
- **SA-17 (partial):** claimed partial for the allocation of controls to application components that the traceability mapping performs. The developer-produced design specification and security architecture the control otherwise requires is a performer deliverable measured against this baseline rather than an artifact this outcome writes.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five environments apply because requirements definition is design-time work that precedes any hosting decision, including for software destined for control systems or air-gapped operation.

**Affected Components:**

- **First-Party/Custom Application Code:** the program-built software the requirement set is written for and whose design and test artifacts are measured against the approved baseline.
- **Human Authentication:** reached by the authentication, authorization, and session management behavior Non-Functional Security Requirements Definition specifies, written to consume the program's identity platform rather than to have each application build its own.
- **Database Service, Object/File Storage:** reached by the cryptographic behavior the same activity specifies, since a data-at-rest requirement naming algorithm, key length, key source, and data classes in scope lands on the stores the application persists to.

**Security Impact:** Moderate, since the scanning, testing, and certification gates downstream still catch much of what an unstated requirement would let through, though later and at higher cost.

#### AP-1.3.1: Control-to-Requirement Traceability Mapping

**Description:** Trace each control in the AO-tailored baseline that an application implements to one or more numbered application requirements, and maintain the mapping so that a control with no requirement standing behind it is visible.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This mapping runs in the opposite direction from the Control Mapping Methodology's outcome-level mapping, and at a finer grain. The introduction's Control Mapping Methodology maps controls to leaf outcomes for the PMO ISSE, while this activity maps controls to numbered requirements for the engineers who build the application.

It records design intent and is not the program's Security Controls Traceability Matrix, which remains the evidentiary record maintained alongside the SSP. The event-driven cadence is triggered by a change to the tailored baseline or to the application's control allocation, not by a calendar.

#### AP-1.3.2: Non-Functional Security Requirements Definition

**Description:** Specify the authentication, authorization, session management, input validation, output encoding, logging, and cryptographic behavior the application must exhibit, in terms concrete enough that a test case can be written directly from each requirement, and document the resulting requirements in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Testability is the acceptance criterion for a requirement written here. "The application shall encrypt data at rest" cannot be failed by a test, whereas a requirement naming the algorithm, the key length, the key source, and the data classes in scope can be.

Requirements in this set are written to consume the identity, cryptographic, and logging services the other Protect pillar domains provide rather than having each application build its own. For example, an authentication requirement should name integration with the program's identity platform instead of specifying a local credential store. The set is derived from OWASP ASVS at the verification level the program selects rather than authored from a blank page. The standard already enumerates the authentication, authorization, session management, input validation, output encoding, logging, and cryptographic requirement classes this activity has to cover. A locally invented list, on the other hand, is discovered to be incomplete at test time rather than at drafting time.

The logging requirements are drawn from the Operate pillar's Web Application Activities Logging, whose event set is the one an investigation actually asks for. That set covers authorization denials, privilege changes made inside the application, and the state-changing transactions themselves. Thus, the application's logging requirement points at that outcome rather than reinventing an event list per application.

#### AP-1.3.3: Requirements Validation Against Threat Model

**Description:** Check the drafted requirement set against the threats and design weaknesses Application Threat Modeling produced, and add or revise requirements wherever a modeled threat has no requirement that mitigates it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the consuming half of the dependency on Application Threat Modeling. It takes that outcome's accepted findings as input and produces requirement changes as output, without taking ownership of the models themselves.

Validation is what catches the requirements a control-derived set will never contain, since the tailored baseline describes obligations the program owes while a threat model describes what an adversary would actually attempt against this specific design. It re-runs whenever a threat model is revised, which is why the cadence is event-driven rather than tied to the requirements drafting effort.

#### AP-1.3.4: Security Requirements Sign-Off and Baseline

**Description:** Route the completed requirement set through PMO ISSE and stakeholder review, secure the accountable authority's approval, and place the approved set under version control as the baseline that subsequent design work is measured against.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Baselining matters more than the signature itself, because an unbaselined requirement set silently loses requirements under schedule pressure and leaves no record that it did. Once baselined, a change to a security requirement is a tracked change with an approver rather than an edit, which is what lets a later assessor establish that a control the design was supposed to satisfy was not quietly dropped during development.

### AP-1.4: Application Threat Modeling

**Description:** Application Threat Modeling stands up the practice of finding design weaknesses by reasoning about the architecture rather than by scanning code that has already committed to them. Select and document a modeling methodology, deploy the tooling that supports it, triage each new project's required rigor from its data classification and exposure at initiation, require a threat model as a condition of passing design review, and route every accepted finding into the development backlog as a tracked item. Grow the practice beyond the security team through trained champions embedded in development teams, so design review does not stall waiting on a security engineer. Additionally, extend the same reasoning to a self-hosted third-party or COTS deployment's integration surface, modeling the trust boundaries and data flows the program builds around a product it did not design without reasoning about the product's own internals.

**NIST Control Mapping:**

- **SA-11(2) (partial):** held here for the enhancement's threat modeling dimension, the practice this outcome stands up for conventional application software. Three outcomes hold that dimension between them and are tracked together, namely this outcome, Threat Model Staleness Check for the currency of the models, and the Artificial Intelligence domain's AI Threat Modeling for the ML threat classes. The enhancement's vulnerability analysis dimension is held separately by the two outcomes that execute what a threat model implies. These are Testing and Continuous Delivery's API Security Testing, through its Business Logic and Abuse Case Testing activity, for conventional application workflows and the Artificial Intelligence domain's Training Pipeline Misuse/Abuse Case Testing for the training pipeline. All five are tracked together before the enhancement can be treated as satisfied. The same claim extends to a second object of reasoning, carried by COTS/Third-Party Integration Boundary Threat Modeling. The enhancement's subject is threat modeling of the system being developed, so SA-11(2) reaches the assembled solution the program fields even where one of its components is a vendor product the program did not write. However, the vendor's own internal design stays out of reach and remains Governance's Vendor Security Risk Assessment's question.
- **SA-15 (partial):** claimed for the documented methodology and the standards a completed model must meet, carried by Threat Modeling Methodology Standardization and, for how rigorously that process is applied to a given project, by Risk-Based Threat Modeling Scoping and Triage.
- **SA-15(2) (partial):** claimed for the modeling tooling and the tracked path from finding to backlog item, so that an accepted finding leaves the model as an owned, dated work item rather than staying recorded inside it.
- **SA-15(8) (partial):** claimed for the requirement that teams draw on the program's prior models rather than model each system from a blank page, which is why the methodology standard carries a reuse obligation and the tooling carries a model repository.
- **Declined:** SA-15(4) is not claimed. It covered developer threat modeling in earlier revisions and is withdrawn in SP 800-53 Rev 5 with its content incorporated into SA-11(2), which is why the threat modeling claim is cited there rather than under the SA-15 family.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** trust boundary and data flow reasoning is design-time work performed wherever the program builds or fields software, before and independent of the hosting decision.
- **Cyber-Physical System (OT/ICS):** included because that reasoning applies squarely to software that runs on or manages control systems, where a design weakness carries physical consequence.
- **Air-Gapped/Isolated:** included on the union rule even though Automated/AI-Assisted Threat Model Generation is narrower in applicability than the outcome as a whole, since an air-gapped program needs an accredited offline model to run it and may have none available. The outcome's other seven activities apply here as in every other environment listed.

**Affected Components:**

- **First-Party/Custom Application Code:** the artifact whose design the outcome's other seven activities reason about, from methodology and tooling through the design-review gate to backlog conversion.
- **Self-Hosted Third-Party Application (COTS):** reached only by COTS/Third-Party Integration Boundary Threat Modeling, carried at the outcome level on the union rule rather than because the outcome as a whole reaches vendor products.

**Security Impact:** Moderate, since adversarial code review and penetration testing still reach design-level weaknesses, though only after the architecture has committed to them.

#### AP-1.4.1: Threat Modeling Methodology Standardization

**Description:** Select one threat modeling methodology such as STRIDE or PASTA, define how it is applied and what a completed model must contain, require teams to start from the program's library of prior models rather than a blank page, and document the resulting methodology in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries both the SA-15 (partial) mapping, for the documented process and the completeness standard a model must meet, and the SA-15(8) (partial) mapping, for the reuse requirement.

Which methodology is chosen matters far less than that one is chosen and applied consistently, since models built under different methods cannot be compared to each other or reviewed against a common standard. The completeness standard is the substantive half of the deliverable. Naming the trust boundaries, data flows, external entities, and assumptions a model must document keeps the design-review gate from being satisfied by a diagram with no analysis behind it.

#### AP-1.4.2: Threat Modeling Tool Selection and Deployment

**Description:** Evaluate and deploy the threat modeling tooling that supports the chosen methodology, including a model repository that stores completed models as versioned, machine-readable artifacts in source control alongside the architecture documentation they describe, and make the tooling reachable from every environment in which design work is performed.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The model repository is the part of the tooling decision with lasting consequence. It makes prior models retrievable for the reuse the methodology requires, and it lets an assessor see coverage across the application portfolio rather than one model at a time. Tool selection favors platforms that ship pre-built templates for common architecture patterns, such as web applications, APIs, and microservices. A team modeling a familiar pattern from a template starts from prior institutional knowledge rather than a blank page.

Storing completed models as versioned, structured artifacts rather than static diagrams makes them machine-readable. Threat Model Staleness Check's Architecture-Change-to-Threat-Model Diffing depends on a model of record it can diff against, and a model that exists only as an image in a document cannot serve that purpose. This is Level 2 rather than Level 1 because the mandatory obligation is that threat models exist and are reviewed at the design gate. A documented template can satisfy that obligation, while dedicated tooling makes the practice scale.

#### AP-1.4.3: Risk-Based Threat Modeling Scoping and Triage

**Description:** Assess each new application's data classification, external exposure, and regulatory scope at project initiation, and use that assessment to scale the required threat-modeling rigor and route the project to the appropriate review checkpoint.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping as the part of the documented process governing how rigorously it is applied to a given project. However, the mandatory floor set by Threat Model Creation at Design-Review Gate does not vary, since every new application and every trust-boundary-affecting change still requires a completed, reviewed model.

What triage varies is how that requirement is met. Specifically, it sizes the review checkpoint to the risk the project actually carries, choosing between a self-service session a trained champion facilitates and a security-engineering-led deep dive. As a result, a low-classification internal tool with no external exposure does not consume the same review bandwidth as a system handling the program's most sensitive data or exposed across an external boundary. The assessment runs at project initiation, ahead of the design work Threat Modeling Methodology Standardization's process governs. Its output determines which review path Threat Model Creation at Design-Review Gate routes the project through.

#### AP-1.4.4: Threat Model Creation at Design-Review Gate

**Description:** Make a completed, reviewed threat model a condition of passing the design review gate for every new application and for every change to an existing application's trust boundaries, authentication paths, or data flows.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the threat modeling half of the outcome's SA-11(2) (partial) mapping and is the one place the practice becomes non-optional. The gate is a design review conducted by people, not a pipeline check, which is why it carries no Automate discipline. The later Development and Continuous Integration capability owns the automated gates, and none of them can evaluate a design that has not been written down yet.

Scoping the trigger to trust boundary, authentication, and data flow changes rather than to every change keeps the gate proportionate, since a change that touches none of those three does not alter the model's conclusions.

#### AP-1.4.5: COTS/Third-Party Integration Boundary Threat Modeling

**Description:** Model the trust boundaries, data flows, and failure modes of the connections the program builds around a self-hosted third-party or COTS deployment routed here by Application Intake and Onboarding, covering identity federation, first-party API calls into the product, data exchanged with program-owned stores, and its network path, while treating the product's own internal design as an opaque boundary this activity does not reason about.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(2) (partial) mapping for its second object of reasoning, namely the assembled solution the program fields rather than the vendor product's own internal design. It is deliberately narrower than Threat Model Creation at Design-Review Gate, which requires a completed model as a condition of passing design review for software the program writes. A COTS deployment has no design review to condition, so intake routing triggers this activity instead. It is Level 2 rather than Level 1 because the mandatory floor for that population remains the vendor-trust and configuration-baseline obligations Vendor Security Risk Assessment and Secure Application Baselines already carry.

Findings this activity accepts are converted the same way as any other model's, through Threat-Model-Finding-to-Backlog Conversion. A finding that implicates the product's own behavior rather than the program's integration of it is a vendor-trust question referred back to Governance's Vendor Security Risk Assessment rather than one this activity can remediate directly.

This is the only activity under this outcome that reaches Self-Hosted Third-Party Application (COTS). The outcome's Affected Components is the union across its activities, and the outcome's other seven activities remain scoped to First-Party/Custom Application Code.

#### AP-1.4.6: Automated/AI-Assisted Threat Model Generation

**Description:** Generate draft threat models automatically from the program's architecture diagrams, data flow definitions, and design documents, and route each draft to a human reviewer for correction and acceptance before it is treated as the design's model.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The human acceptance step keeps this activity from undermining the gate it feeds. A generated draft is an input that saves a team the blank-page effort, never the reviewed model that Threat Model Creation at Design-Review Gate requires, and it does not satisfy SA-11(2) on its own. Generation quality is bounded by the quality of the architecture artifacts it reads, so a program whose design documentation is thin will see little benefit until that is fixed.

Applicability is narrower than the outcome's Deployment Type suggests. An air-gapped program needs an accredited model hosted inside the enclave, and where none is available this activity is deferred while the outcome's other activities proceed unaffected.

#### AP-1.4.7: Threat-Model-Finding-to-Backlog Conversion

**Description:** Convert every accepted threat model finding into a tracked backlog item carrying an owner, a severity, and a remediation target date, rather than leaving it recorded only inside the model.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the tracking dimension of the outcome's SA-15(2) (partial) mapping. It is what separates threat modeling as a practice from threat modeling as an exercise, since an unconverted finding is indistinguishable from a finding nobody had.

Findings that call for a change in what the application must do, rather than in how it is built, are also routed to Security Requirements Definition, where they are reconciled against the requirements baseline through Requirements Validation Against Threat Model.

#### AP-1.4.8: Security Champion Program for Threat Modeling

**Description:** Train and designate a security champion on each development team to facilitate threat modeling sessions and perform first-pass model review, escalating to security engineering only the cases the champion is not equipped to judge.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The Recurring cost is rated High because what recurs is the allocated champion time on every development team rather than the coordination overhead of running the program. A standing fraction of an engineer across each team is a budgeted staffing commitment the program renews every year. The program exists to make the design-review gate survivable at scale. A security engineering team small enough to be affordable cannot sit in every design review a multi-team program holds, and a gate that cannot be staffed is a gate that gets waived.

Escalation criteria are the part to get right. The champion's authority should stop at designs introducing new trust boundaries, new external interfaces, or new handling of the program's most sensitive data, which stay with security engineering. Champion designation is a defined role with allocated time rather than a title added to an existing workload. The role-based training that qualifies a champion is delivered through the Manage pillar's training program rather than duplicated here.

## AP-2: Development and Continuous Integration

Development and Continuous Integration is where the decisions of the preceding stage become conditions that every commit and every build has to satisfy. Its outcomes install the scanning, gating, signing, and attestation machinery inside the pipeline. As a result, a flaw, an embedded secret, a vulnerable dependency, or an unhardened image is caught while the artifact is still being assembled rather than after it is fielded. The capability also hardens the pipeline itself, since a build system an adversary can reach compromises every artifact it produces, no matter how carefully the source was reviewed.

### AP-2.1: IDE Security Tools

**Description:** IDE Security Tools puts static analysis in front of the developer at the moment code is written, where a flaw costs minutes to fix instead of a pipeline cycle. Select and roll out the security plugins that cover the program's supported development environments, deploy the assistant that flags vulnerable patterns inline and proposes a correction alongside each flag, and define how a developer dispositions a finding without leaving the editor. Treat what this layer catches as a reduction in what reaches the pipeline rather than as a substitute for the authoritative scan SAST performs.

**NIST Control Mapping:**

- **SA-11(1) (partial):** claimed partial and split by execution point with SAST, which owns the pipeline-integrated half. The analysis performed here shortens the developer's feedback loop, while the pipeline scan produces the reproducible, retained results the enhancement's documentation obligation depends on, and the two are tracked together before the enhancement is satisfied. Findings raised in the editor are advisory by design, because an analysis a developer can dismiss without record cannot carry an assessment obligation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** plugin selection, distribution through the managed workstation configuration, and the triage workflow that dispositions a finding are all local to the developer's environment and need no external service, so they hold wherever the program's engineers work. AI-Powered Code Security Assistant Deployment is narrower in applicability than the outcome as a whole, since an assistant backed by a vendor-hosted model has no path into an isolated enclave without an accredited in-enclave deployment, and the outcome-level Deployment Type is the union across its activities.
- **Cyber-Physical System (OT/ICS):** excluded for a reason specific to this outcome's mechanism rather than a blanket capability position. The security plugins this outcome distributes exist for the general-purpose development environments the program's supported languages and frameworks are written in. However, control logic authored in a vendor engineering workstation has no plugin ecosystem for the tooling to be selected from. Applicability across this capability is mixed rather than uniform, and the sibling outcomes cite this basis only where their own mechanism is container-, image-, or protocol-bound in the same way. The outcomes whose mechanism reads source, evaluates a repository setting, or processes an artifact regardless of what that artifact controls include Cyber-Physical System (OT/ICS) and record their own basis for it.

**Affected Components:**

- **First-Party/Custom Application Code:** the program's own source is what the editor-resident analysis reads and what an inline finding is raised against.
- **Managed Device (Laptop/Desktop):** the developer workstation is where the plugins are distributed to and where the analysis and its triage actually execute.

**Security Impact:** Moderate

#### AP-2.1.1: IDE Plugin/Tool Selection and Rollout

**Description:** Evaluate the security plugins available for the program's supported development environments, select the set that covers the languages and frameworks actually in use, and distribute them through the managed workstation configuration developers already receive.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Distribution through managed configuration rather than developer self-installation is what makes coverage measurable, since an optional plugin installed by part of a team produces an analysis surface nobody can characterize. Language and framework coverage is the selection criterion that outweighs the rest, because a plugin blind to the program's primary language contributes nothing regardless of how it rates on other grounds.

#### AP-2.1.2: AI-Powered Code Security Assistant Deployment

**Description:** Deploy the AI-assisted code security assistant into the developer's editor so that vulnerable patterns are flagged inline as code is typed and a candidate remediation is offered with each flag.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** A suggested remediation is a draft the developer stays accountable for, and accepting one without understanding it trades an unreviewed flaw for an unreviewed fix.

Applicability is narrower than the outcome's Deployment Type suggests. An assistant backed by a vendor-hosted model cannot reach an air-gapped enclave, so a program operating there either stands up an accredited in-enclave deployment or defers this activity while the outcome's others proceed. It is Level 3 because the mandatory static analysis obligation is met in the pipeline by SAST.

#### AP-2.1.3: Developer Real-Time Finding Triage Workflow

**Description:** Define how a developer confirms, fixes, or dismisses an inline finding, and require that every dismissal be recorded with a stated reason rather than silently cleared from the editor.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Recorded dismissals are what make the ruleset improvable, because a rule dismissed by every developer who encounters it is a false-positive source that belongs in SAST's tuning baseline instead of in front of the next developer. The workflow deliberately stops at disposition and does not create a tracked remediation item, since a finding significant enough to track will surface again in the pipeline scan that does carry a gate.

### AP-2.2: Secure Coding Standards and Build Hardening

**Description:** Secure Coding Standards and Build Hardening states how the program writes and compiles software before any scanner judges the result, because a flaw a standard prevents costs less than a flaw a gate catches. Publish the coding standard governing approved languages and frameworks, the functions and interfaces developers may not call, and the required patterns for the flaw classes that recur in the program's stack, and maintain the vetted component set and project templates teams start from so the secure configuration is the default rather than a step someone remembered. Require the compiler and linker exploit-mitigation settings that make a residual memory-safety defect harder to weaponize, since this outcome produces the criteria the scanning outcomes tune against rather than a restatement of what they already report. The banned-function list is what makes the standard enforceable rather than aspirational, because it converts directly into SAST rules and into the criteria Adversarial Code Review applies, while a standard with no such list produces no evidence that anyone followed it.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed for the documented development process the control's first element requires, specifically the standards a developer must follow and the tool options and tool configurations the build is required to use. The compiler and linker settings this outcome fixes are a literal instance of those. It is a fifth subject slice of a base control the framework already divides by what is being standardized. Application Threat Modeling holds the modeling methodology and the standard a completed model must meet, and Policy-as-Code Evaluation holds the policy-authoring process. The Artificial Intelligence domain's AI Threat Modeling holds the ML threat taxonomy and its own completeness standard, and that domain's Experiment Tracking and Reproducibility holds the experimentation standard. This outcome holds how source is written and how it is compiled. A sixth slice is held by that same domain's Approved AI Component Catalog for the tool-options dimension applied to the AI-specific publisher, dataset, and library population this outcome's own catalog activity does not reach. A seventh is held by that domain's Model Optimization Governance for the set of optimization techniques the program permits applying to an already-certified model, and all seven are partial and tracked together.
- **SI-16 (partial):** claimed for the production side of memory protection and disjoint from the enforcement side, which the Device and Infrastructure domain's Host Hardening and Integrity Protection holds through Exploit Protection. That activity turns the operating system's mitigations on across the fleet, while a binary compiled without position-independent code, relocation read-only, stack protectors, or control-flow instrumentation cannot be protected by a setting the host switches on. Thus, the two are halves of one property and are tracked together. The base is cited because SI-16 has no enhancements in SP 800-53 Rev 5.
- **SI-11 (full):** carried by Error Handling and Message Disclosure, which generates error messages that give users only the information they need while revealing the detail operators need only to authorized personnel. No other outcome in the framework claims this control.
- **Declined:** SA-4(3) was examined and is deliberately not claimed. Its subject is what an acquisition contract requires of a developer, which is the Manage pillar's Contract Security Requirements clause library rather than the standard the program writes for its own engineers. A program flowing this standard down to a performer does so through that outcome. SA-8 is not reopened either, since Security Requirements Definition holds the security-engineering-principles claim. SA-15(5) is not claimed, because attack surface reduction addresses thresholds on the interfaces a system exposes rather than the language constructs a developer may use.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the standard, the template catalog, and the build settings are internal artifacts that need no external service to be effective, so they hold across every environment the program builds in, the isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included on the basis SAST records, since the subject is source and its compilation rather than a mechanism bound to a container or a web protocol. It is also the environment where the compilation half matters most, because control-system software is disproportionately written in memory-unsafe languages and linked against native code.

**Affected Components:**

- **First-Party/Custom Application Code:** the source the coding standard governs and the native binaries the hardening flags are verified against are the program's own.
- **Third-Party Dependency (Embedded Library/Package):** the vetted library set the paved-road template catalog maintains, and the vendored subprojects a hardening setting is routinely dropped by, are third-party components the outcome reaches directly.

**Security Impact:** Moderate, because SAST, DAST, and the other pipeline gates still catch most flaws a missing standard would let developers write.

#### AP-2.2.1: Secure Coding Standard Definition

**Description:** Publish the program's secure coding standard covering the approved languages and frameworks, the functions, interfaces, and language constructs developers are prohibited from calling, and the required patterns for the flaw classes the program's stack produces, revise it against what the scanning outcomes actually report, and document the standard in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the standards dimension of the outcome's SA-15 (partial) mapping. A standard assembled by adopting an industry coding guide wholesale is one nobody reads, so the substantive work is selecting the subset that applies to the program's actual languages and frameworks and stating each item concretely enough that a reviewer or a rule can decide compliance against it.

The annual review is driven by the period's findings rather than by the calendar alone, since a flaw class recurring across teams is a missing standard entry, and the standard is the only place where fixing it once fixes it everywhere. It is not tagged Automate because the deliverable is the written standard, while enforcement is held by the SAST ruleset and the review criteria downstream.

#### AP-2.2.2: Approved Component and Paved-Road Template Catalog

**Description:** Maintain the vetted library set and preconfigured project templates carrying the program's authentication, cryptography, input validation, and logging defaults already wired in, publish them as the starting point every new service is scaffolded from, and document the catalog in the ASP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the tools dimension of the outcome's SA-15 (partial) mapping, the catalog being where the program records which components and configurations its development process is standardized on. It is tagged Automate as a named automation-engineering practice, since scaffolding a service from a template replaces the manual reimplementation of the same security plumbing on every project, which is where most defaults are quietly gotten wrong.

The catalog decays faster than the standard does, which is why the cadence is quarterly. It is also why an entry that has fallen behind its upstream is worse than no entry at all, since a team that adopted it inherits a vulnerability it never chose. Cryptographic primitives are drawn from the program's approved algorithms and key management arrangements rather than selected per project, so the catalog points at those rather than restating them. It is Level 2 because the mandatory obligation is that the standard exist and be followed, which a team can satisfy without a template to start from.

#### AP-2.2.3: Compiler and Linker Hardening Flag Enforcement

**Description:** Require the exploit-mitigation compiler and linker settings on every build that produces native code, covering stack protectors, fortified source functions, full relocation read-only, position-independent executables, and the platform's control-flow integrity instrumentation, and fail the build when a produced binary does not carry them.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-16 (partial) mapping and the tool-configuration dimension of its SA-15 (partial) mapping. Verifying the produced binary rather than the build script is what makes the check real. A setting declared in a top-level configuration is routinely dropped by a vendored subproject, an optimized release path, or a toolchain upgrade, and only reading the resulting binary's headers reports that.

Where the program builds in a memory-safe language, the applicable settings are narrower but not empty. The runtime, its native extensions, and any linked system library still pass through a compiler the program controls. A target that cannot accept a setting is recorded as a deviation with its reason rather than silently dropped from the check, under the same waiver discipline Hardening Exception and Waiver Tracking applies to the container benchmark. It is tagged Automate because the verification and the resulting build failure follow without a human inspecting each artifact.

#### AP-2.2.4: Error Handling and Message Disclosure

**Description:** Add error handling rules to the secure coding standard that return generic messages to users, log the diagnostic detail operators need where only authorized personnel can read it, and verify the rules in code review and testing.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-11 (full) mapping. Stack traces, query fragments, internal hostnames, and the difference between an unknown user and a wrong password are the disclosures to design out, since each tells an attacker something about the system that the legitimate user never needed. However, the detail is not discarded. Instead, it goes to the application's logs under the Detection domain's Application/API Logging, where it serves the people investigating the error.

### AP-2.3: SAST

**Description:** SAST is the authoritative static analysis of the program's source, run inside the pipeline where its results are reproducible and its verdict can stop a build. Integrate the scanner into the CI workflow so that every commit and merge request is analyzed. Then tune the ruleset against the program's languages and frameworks until the output is credible enough to act on, and set the severity thresholds at which a build fails rather than warns. The retained results this outcome produces are the documented static code analysis the program's developer testing obligations rest on.

**NIST Control Mapping:**

- **SA-11(1) (partial):** claimed as the pipeline-integrated half of the split with IDE Security Tools. This outcome produces the reproducible, retained results the enhancement's documentation obligation depends on, and the two are tracked jointly.
- **SA-15(7) (partial):** claimed for the automated vulnerability analysis the scanner performs against each build and the outputs it delivers to the program. The exploitation-potential judgment the enhancement also names is carried in part by Rule/Ruleset Tuning and False-Positive Baseline and in part by the remediation workflows the Testing and Continuous Delivery capability owns. Tuning precedes gating for a practical reason, because a threshold enforced against an untuned ruleset teaches developers that the gate is noise, and a gate developers learn to route around has negative value. The enhancement is held here alone and is deliberately not extended to Container Scanning, Dependency Review, or DAST, even though each of them also runs an automated analysis and delivers its output to the program. Its subject is vulnerability analysis integrated into the development process, and this outcome is the one that analyzes the program's own source inside the developer's own workflow at the point a flaw is introduced. Those three, on the other hand, evaluate a built image, a declared component list, or a black-box response at a later pipeline position, where the analysis is performed on what development produced rather than integrated into producing it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the scanner is wired into whatever CI system the program operates, and the gate it enforces is a property of that pipeline rather than of where the pipeline runs.
- **Air-Gapped/Isolated:** retained on the same terms Container Scanning records, since the scanner runs inside the enclave against locally mirrored rule content. A program in that posture should document that mirror's refresh cadence alongside its thresholds, because a ruleset frozen at accreditation reports on the program's languages and frameworks as they were rather than as they are.
- **Cyber-Physical System (OT/ICS):** included because the mechanism is source-level and environment-agnostic. Where the program builds control-system software through this pipeline, that source is analyzed on the same terms as any other application source. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **First-Party/Custom Application Code:** the program's own source is the sole object of the analysis, the tuning, and the threshold the build is failed against.

**Security Impact:** Moderate, since DAST, API security testing, adversarial code review, and penetration testing still reach many of the same flaw classes from other angles.

#### AP-2.3.1: SAST Tool Integration Into CI Pipeline

**Description:** Wire the static analysis scanner into the CI workflow so that it runs automatically against every commit and merge request, publishing its findings to the pipeline result the developer already reads.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(1) and SA-15(7) (partial) mappings, since the scan the pipeline runs is what produces the documented analysis both citations rest on. Publishing findings into the pipeline result rather than a separate console is a deliberate choice. A finding a developer has to log into another tool to see is a finding that waits until someone else notices it.

#### AP-2.3.2: Rule/Ruleset Tuning and False-Positive Baseline

**Description:** Tune the scanner's ruleset to the program's languages, frameworks, and coding patterns, and record each confirmed false positive in a reviewed baseline so that it is suppressed with justification rather than ignored by habit.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A suppression baseline is a security artifact and needs the same review discipline as a waiver, because a suppression added to unblock a release and never revisited is how a real finding disappears permanently.

It is not tagged Automate because tuning a ruleset and adjudicating false positives is analytic judgment applied to the tool's output rather than a check the tool performs. The quarterly cadence keeps the baseline aligned with the codebase as frameworks and patterns change, with off-cycle revision expected whenever the scanner's rule content is updated.

#### AP-2.3.3: Build-Gate Threshold Enforcement

**Description:** Set the finding severity and count at which the pipeline fails the build rather than warning, and enforce that threshold automatically so a build carrying findings above it cannot produce a promotable artifact.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The threshold is a documented risk decision the PMO ISSE owns, not a tool default, and it should be recorded alongside the program's other gate criteria so an assessor can see what the pipeline was configured to allow through. Tightening the threshold over time is expected. A program that gates on critical findings at the outset and never lowers the bar has converted a maturing control into a fixed one.

It is tagged Automate because the gate blocks the build without a human deciding each time, which is the enforcement step tuning alone does not provide.

### AP-2.4: Secret Scanning

**Description:** Secret Scanning keeps credentials out of the program's source at four separate points, namely before a commit is created, when the push reaches the server, when the pipeline evaluates it, and retroactively across everything already committed. Deploy the scanner into the CI workflow and refuse matching pushes at the server, so that no merge carries a detected secret forward and no matched credential lands in server-side history. Sweep the full repository history to drive every historical exposure to rotation, and enforce pre-commit hooks so the most common exposures never leave the workstation. Treat a detected secret as compromised from the moment it was written, because history rewriting removes the record and not the exposure.

**NIST Control Mapping:**

- **IA-5(7) (partial):** claimed for the prevention-at-source dimension, since this outcome stops an unencrypted static authenticator from entering the codebase and removes the ones already there. It joins the group the Identity domain already tracks jointly against this enhancement. In that group, Secrets and Credentials Detection owns standing detection across code and non-code surfaces, and Secrets and Credentials Protection owns the vaulted destination. Native/Local Credential Elimination (Cloud Workload Identities) owns removing the need for the credential at all. The Artificial Intelligence domain's Training Code Secret Scanning, Training Credential Secrets Management, and Third-Party/Foundation Model API Dependency Governance own the notebook and training-code surface, the training platform's own credentials, and the keys held for external model APIs. The overlap with Agentless Scanning is deliberate and divided by function rather than by surface. That activity is a continuous safety net across repositories, while this outcome is the developer-workflow gate that refuses the commit and the build.
- **Declined:** SA-11(1) is not re-claimed here even though a secret in source is a common flaw a static analyzer detects, because the static code analysis obligation is owned by SAST and this outcome's obligation is the authenticator requirement instead.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the four enforcement points are the workstation hook, the source platform's pre-receive check, the pipeline scan, and the history sweep. All of them are local to the program's own repositories and build system, and none of them depends on an external service.
- **Cyber-Physical System (OT/ICS):** included because the mechanism reads commits and repository history and is indifferent to what the committed code eventually drives. Where the program builds control-system software through this pipeline, its repositories are swept and gated on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **First-Party/Custom Application Code:** the program's repositories and their full commit history are what is scanned, gated, and retroactively swept.
- **CI/CD Pipeline:** the merge-request scan and the build failure that follows a detection run inside the pipeline, which is where the check becomes enforceable.
- **Managed Device (Laptop/Desktop):** listed because Pre-Commit Hook Enforcement runs on the developer's own machine rather than on program infrastructure, which is also what bounds how much assurance that activity can carry.

**Security Impact:** Moderate, because CI Credential and Secrets Management keeps most credentials out of source to begin with, and the runtime secrets audit and leaked credential monitoring catch exposures that reach the field.

#### AP-2.4.1: Secret Scanning Tool Integration Into CI Pipeline

**Description:** Integrate the secret scanner into the CI workflow so that every commit and merge request is inspected for credentials, keys, tokens, and connection strings before the change can be merged.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping at the point where it is enforceable, since the pipeline can refuse the merge in a way a pre-commit hook running on a developer's own machine cannot. Detection patterns need to cover the program's own credential formats and not only the vendor-recognized ones, because an internally issued token that matches no published pattern is exactly the secret that survives a default configuration.

#### AP-2.4.2: Historical Repository Scan and Remediation

**Description:** Sweep the full commit history of every program repository for secrets committed before scanning was in place, and drive each confirmed exposure to rotation and revocation rather than to deletion from history alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Rewriting history is remediation theater on its own. A clone taken before the rewrite still holds the secret, and so does any mirror, fork, or backup. Therefore, rotation through the Identity domain's secrets machinery is the remediating action, and history cleanup is optional hygiene on top of it.

It is tagged Automate for the tool-driven sweep across the full history, which replaces a manual review no team would ever complete. The cadence is event-driven rather than one-time because the sweep has real triggers after the initial backfill. First, a newly onboarded repository, whether a vendor import, a program migration, or an acquired codebase, arrives carrying history the program has never scanned. Second, a force push or history rewrite can reintroduce commits nobody reviewed. Third, a new release of the scanner's detector patterns makes a previously clean sweep incomplete for the credential formats those patterns added.

Effort and duration are set by the remediation half rather than by the scan. Tracing each historical secret to a current owner and coordinating its rotation across a mature codebase is where the work is, while the sweep itself finishes in an afternoon.

#### AP-2.4.3: Pre-Commit Hook Enforcement

**Description:** Distribute and configure pre-commit hooks that scan staged changes on the developer's workstation and refuse the commit when a credential pattern matches, so the most common exposures never reach the server.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A pre-commit hook is a convenience control and not a boundary, because a developer can bypass it and any hook distribution mechanism depends on the workstation honoring it. That is why the mandatory obligation sits with the pipeline integration and why this activity is Level 2.

Its value is that it prevents the exposure rather than detecting it, sparing the rotation that a secret reaching the server always requires. The enforceable form of the same prevention is the sibling Server-Side Push Protection, which applies the check where the developer cannot decline it.

#### AP-2.4.4: Server-Side Push Protection

**Description:** Enable pre-receive scanning on the source platform so that a push carrying a matched credential pattern is rejected outright, returning the offending commit and path to the developer rather than accepting the objects and reporting on them afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping at the only point where prevention and enforcement coincide. The pre-commit hook prevents without enforcing, because the workstation may decline it. The pipeline scan enforces without preventing, because by the time it runs the credential is already in server-side history and the objects have been replicated to every clone and mirror the platform serves. Rejecting the push removes the rotation obligation entirely rather than merely raising it promptly, which is the whole difference between this activity and the merge-request gate.

The bypass path is the design decision that determines whether this stays a boundary. A per-push override any developer can exercise reduces it to the pre-commit hook with extra latency. Therefore, an override is restricted to named approvers, recorded with its justification, and treated as a disclosure requiring rotation unless the match is adjudicated a false positive. Detection patterns are the same set the pipeline scanner uses, maintained once rather than diverging into two rule sets that disagree about what a credential looks like. It is tagged Automate because the platform refuses the push without a human deciding each time.

### AP-2.5: Container Scanning

**Description:** Container Scanning examines each image the pipeline builds for known-vulnerable operating system packages and application libraries before the image is ever pushed or deployed. Integrate the image scanner into the build so that every layer of every image is analyzed against current vulnerability data, and set the severity thresholds at which the build fails or the push to the trusted registry is refused. This is the pre-deploy half of container vulnerability management, complementing the runtime posture that Device and Infrastructure's compliance scanning and workload protection maintain once the image is running.

**NIST Control Mapping:**

- **RA-5 (partial):** claimed for the pre-deployment container image scanning surface specifically. It is an independent slice alongside Endpoint Detection's Vulnerability Scanning, which covers live endpoints and compute hosts, and Vulnerability and Patch Management (Configuration Policy Orchestration), which owns risk-based prioritization. This outcome is the claimant that Container/Workload Runtime Protection (CWPP) names when it defers pre-deployment image vulnerability scanning to the Application domain. The base control is cited because RA-5's enhancements address update cadence, breadth and depth, privileged scanning access, and trend analysis rather than the pre-deployment scanning surface this outcome establishes.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the scan is a build step and the gate a registry admission condition, both of which the program operates wherever it builds and stores images.
- **Air-Gapped/Isolated:** retained because the scanner runs inside the enclave against locally mirrored vulnerability data, which makes feed currency the operational constraint rather than applicability, and a program in that posture should document the mirror's refresh cadence alongside its thresholds.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Container, Third-Party Dependency (Embedded Library/Package):** the image itself and the operating system packages and application libraries carried in every layer it inherits are jointly what the scan analyzes. Most of the vulnerable surface arrives from the base image the program did not write.
- **CI/CD Pipeline, Artifact/Model Registry:** the build the scanner is integrated into and the trusted registry where the gate refuses a failing image, since the registry is what downstream deployment draws from.

**Security Impact:** Moderate, since the Device and Infrastructure domain's runtime vulnerability scanning and workload protection still find known-vulnerable packages once an image is running, though only after it is fielded.

#### AP-2.5.1: Container Image Vulnerability Scanning Integration

**Description:** Integrate the container image scanner into the build so that every image and every layer it inherits is analyzed against current vulnerability data as part of producing the image, not as a separate step afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. Scanning inherited layers rather than only the application layer is what makes the result meaningful, since most of an image's vulnerable surface arrives from the base image the program did not write. That is the same surface Base Image Lineage Report tracks over time.

#### AP-2.5.2: Scan-Gate Threshold Enforcement

**Description:** Define the vulnerability severity and count at which an image is refused, and enforce that threshold automatically so a failing image neither completes its build nor reaches the trusted registry.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Blocking the push to the trusted registry matters more than failing the build, because the registry is what downstream deployment draws from and an image that never lands there cannot be deployed by mistake.

Where a vulnerability has no available fix, the acceptance is dispositioned through the Exception and Risk Acceptance Workflow under Vulnerability and Patch Management rather than through a lowered threshold. That way the gate stays a statement of the program's standard rather than of its current worst image. Accepting a vulnerability is a risk decision under RA-7 and not a configuration deviation. Thus, it does not route to the waiver record Hardening Exception and Waiver Tracking maintains for departures from the hardening benchmark.

### AP-2.6: Malware Scanning

**Description:** A poisoned dependency or a trojanized binary becomes part of a deliverable unless something looks for it, and Malware Scanning is that inspection, applied to build artifacts and fetched packages before the pipeline ships them. Integrate anti-malware scanning of build artifacts and fetched dependencies into the pipeline, and define what happens on a detection, namely the artifact is quarantined, its push to the trusted registry is refused, and the security organization is notified. This is build-time inspection of what is about to run, separate from the on-host and runtime engines Device and Infrastructure operates against what is already running.

**NIST Control Mapping:**

- **SI-3 (partial):** claimed as the build-time slice of the program's malicious code protection, joining the five runtime slices Malicious Code Protection (Endpoint Security, Device and Infrastructure) already holds across its anti-malware, ransomware, network, web, and container workload activities. The base control is cited for the same reason those activities cite it, because none of SI-3's Rev 5 enhancements describes artifact and dependency scanning more precisely than the base control's malicious-code-protection intent. What separates this outcome from those runtime slices is the object scanned. It inspects the artifact the pipeline produced and the packages it pulled in, which no on-host engine has seen yet because nothing has executed them. Detection here is treated as a supply chain event and not only as a build failure, since a malicious package that reached this build reached every other consumer of the same package.
- **SI-3(10) (partial):** claimed for the enhancement's malicious-code analysis and incident-response dimension, carried by Quarantine and Alerting Workflow. Preserving the flagged sample rather than deleting it is what makes any analysis of the code's characteristics and payload possible. Routing the alert into the Operate pillar's incident handling is where the result of that analysis is used. Both are obligations distinct from the base control's detect-and-act requirement. No other outcome in the framework claims the enhancement, and it is partial because the enhancement's analysis is performed through the incident process rather than inside the pipeline.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the scan sits in the program's own build path and the quarantine and registry refusal are actions of the pipeline and registry the program operates, whichever hosting model that is.
- **Air-Gapped/Isolated:** retained on the same terms Container Scanning records, since the engine runs inside the enclave against locally mirrored signature and detection content. That makes the mirror's refresh cadence the operational constraint rather than applicability, and a program in that posture should document the cadence alongside its quarantine criteria.
- **Cyber-Physical System (OT/ICS):** included because the mechanism inspects a build artifact and the packages a build fetched, neither of which depends on what the artifact eventually controls. Where the program builds control-system software through this pipeline, its artifacts and dependencies are scanned on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **Third-Party Dependency (Embedded Library/Package):** the packages a build fetched are half the scanned population, and the one where a poisoned upstream version arrives.
- **CI/CD Pipeline:** the scan is integrated into the build, the install-script suppression applies to the build runner, and the build that produced or consumed a flagged item is what gets failed.
- **Artifact/Model Registry:** the push of a flagged artifact to the trusted registry is refused there, which is what keeps it from being deployed by mistake.
- **Object/File Storage:** the isolated quarantine location a flagged artifact or package is moved into and preserved in for the incident process.

**Security Impact:** Moderate, because the on-host and runtime anti-malware engines the Device and Infrastructure domain owns still inspect the artifact when it executes.

#### AP-2.6.1: Artifact/Dependency Malware Scanning Integration

**Description:** Suppress dependency install-script execution on the build runner, hold newly published package versions behind a proxy-side quarantine for a defined cooldown, and behind those controls integrate anti-malware scanning of build artifacts and fetched dependencies so every artifact is scanned before publication and every dependency before it is cached for reuse.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-3 (partial) mapping. The preventive controls are the install-script suppression and the quarantine window rather than the scan. A malicious lifecycle hook executes on the build runner during resolution, so a scan that fires as the package is fetched or cached has already run after the code it was looking for. Therefore, the resolver is configured to refuse lifecycle scripts through npm ci --ignore-scripts, wheel-only pip resolution, and the equivalent setting in whichever other ecosystems the program builds in. In addition, the internal proxy holds a version published inside the cooldown window until it has aged past the interval in which most typosquatted and account-takeover packages are withdrawn.

That proxy, the cooldown interval, and its exception path are built and owned by Trusted Internal Package Repository rather than defined a second time here, and this activity consumes them as the resolution path its scanning sits behind. Signature and behavioral scanning sits on top of that as detection rather than as the mechanism that stops anything. It catches the trojanized binary and the poisoned payload that survive both preventive controls, which is also part of why Ephemeral/Isolated Build Environments treats the runner as untrusted after every job.

#### AP-2.6.2: Quarantine and Alerting Workflow

**Description:** Move any artifact or package flagged as malicious into an isolated quarantine location, fail the build that produced or consumed it and refuse its push to the trusted registry, and alert the security organization with the artifact, its source, and the build that pulled it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the response dimension of the outcome's SI-3 (partial) mapping, since SI-3 requires action on detection and not detection alone. It also carries the outcome's SI-3(10) (partial) mapping for the analysis and incident-response dimension the enhancement names. Blocking the push to the trusted registry matters as much as failing the build, because the registry is what downstream deployment draws from and an artifact that never lands there cannot be deployed by mistake. This is the same enforcement Container Scanning's Scan-Gate Threshold Enforcement applies to vulnerability findings.

Quarantine rather than deletion preserves the sample the incident response process needs to determine what else consumed the same package. The alert is routed into the Operate pillar's incident handling rather than resolved inside the pipeline, because a malicious dependency in the build system is an incident and not a failed test. It is tagged Automate for the automatic isolation and notification that follow detection without a human deciding each time. The disposition that follows is human work owned by the incident process.

### AP-2.7: Trusted Internal Package Repository

**Description:** A package manager resolves a dependency from whatever index its configuration points at, which leaves the resolver rather than the program deciding where the program's software comes from. Stand up the internal proxy every build resolves through, and scope the upstream indexes each ecosystem's proxy may draw from. Then reserve the program's own package namespaces so an internally named package can never be satisfied from a public index, and hold newly published upstream versions behind a cooldown before any build may consume them. This is the single ingress path for language-ecosystem packages, which is what makes the acceptance decisions Dependency Review reaches enforceable rather than advisory.

**NIST Control Mapping:**

- **SR-3 (partial):** claimed for the supply chain process this outcome establishes and documents, namely the controlled path through which a language-ecosystem component enters the program at all. It is a third Application domain slice of the base alongside the component acceptance policy Dependency Review holds and the supplier-manifest intake Vendor SBOM Intake holds. It stays disjoint from both because those decide whether a named component is admissible while this decides where a component may come from, and all three are tracked together.
- **SR-4(3) (partial):** claimed for the proxy's validation that a fetched package matches the publisher's declared digest or signature before it is cached and served. It is a further artifact-class slice alongside Build Provenance and Attestation (SLSA), which validates the program's own build output at the deployment gate, and the Artificial Intelligence domain's Model Provenance and Integrity Verification, which validates an acquired checkpoint. The split is by what is received and from which counterparty, and the three are tracked together.
- **Declined:** SR-11 is deliberately not claimed even though a typosquatted or namespace-confused package is counterfeit in substance. The Manage pillar's Hardware and Firmware Provenance Verification holds the control full for the physical component population. The anti-counterfeit policy, receipt inspection, and reporting path it requires belong to that outcome, while what is built here is an ingress control. The SR-11(3) gap that outcome records stays a hardware-population gap and is not closed here. CM-7(5) is not claimed either, because the Device and Infrastructure domain's Execution and Device Control owns software allowlisting, and the upstream scoping here governs where a package may be fetched from rather than what may execute on a host.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the proxy is the resolution path every build is configured through, and standing it up in front of the permitted upstream indexes is the same exercise whichever hosting model the build environments use.
- **Air-Gapped/Isolated:** the deployment type this outcome matters most in and the one that changes its character. In an isolated enclave the proxy is not a cache in front of a public index but the only route a package takes across the transfer boundary. Its contents are populated by a governed offline transfer on a defined cadence, and the cooldown is satisfied by that transfer latency rather than configured separately. The resulting package staleness belongs in the program's risk record rather than going unstated.
- **Cyber-Physical System (OT/ICS):** included on the basis Dependency Review records, since the mechanism resolves a manifest against an index regardless of what the resulting software controls.

**Affected Components:**

- **Third-Party Dependency (Embedded Library/Package):** the upstream packages whose origin, namespace, and publication age this outcome governs are exactly this population.
- **Artifact/Model Registry:** the internal proxy is itself the registry that caches, serves, and quarantines those packages, and where the namespace reservation is enforced.
- **CI/CD Pipeline:** exclusive resolution is a property of the build environment's configuration, supplied by the runner image, so the pipeline is where the ingress control is actually binding.

**Security Impact:** High

#### AP-2.7.1: Internal Package Proxy Deployment and Upstream Scoping

**Description:** Deploy the internal package proxy for every language ecosystem the program builds in, configure the build environments to resolve exclusively through it, and record the explicit list of upstream indexes each ecosystem's proxy is permitted to fetch from.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-3 (partial) and SR-4(3) (partial) mappings. Exclusive resolution is the property worth engineering for and the one most often left half-built, because a proxy that a developer can route around with a local configuration file or an environment variable is a cache rather than a control. Therefore, the build runner's ecosystem configuration is supplied by the runner image rather than by the repository, which is one more reason Ephemeral/Isolated Build Environments rebuilds it for every job.

The permitted upstream list is a documented decision rather than a tool default, since the difference between one curated index and every mirror a package manager will accept is the entire value of the proxy. Ecosystem coverage is where programs come up short. A proxy standing in front of the primary language while a second ecosystem's builds still reach the public internet leaves the ingress path open at its least-watched point. It is tagged Automate because resolution is enforced by the build environment's configuration rather than by asking developers to point at the right index.

#### AP-2.7.2: Internal Namespace Reservation and Public Fallback Prohibition

**Description:** Reserve the program's own package names and organization scopes in the internal proxy and disable public-index fallback for those namespaces, so that a failed internal resolution returns an error rather than a package a stranger published under the same name.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Dependency confusion is a resolution-order defect rather than a scanning gap, which is why no scanning outcome in this capability can close it. The resolver is offered the same package name from an internal source and a public one, and most default configurations prefer the higher version number. As a result, an attacker who learns an internal package name needs only to publish that name publicly at a higher version. Failing closed is the required behavior, because a fallback that silently succeeds is indistinguishable from a correct resolution until the malicious code has already run on the build runner.

The internal names have to be treated as sensitive in their own right, since they leak through published SBOMs, error messages, and committed lockfiles. A program that relies on the names being unguessable has a secret rather than a control. It is tagged Automate because the prohibition is enforced by the proxy's resolution behavior on every build.

#### AP-2.7.3: Newly Published Version Quarantine Window

**Description:** Hold every upstream version published inside the program's defined cooldown interval in proxy-side quarantine until it has aged past that window, and document the interval and its exception path alongside the program's other gate criteria.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity defines and operates the quarantine mechanism Malware Scanning's Artifact/Dependency Malware Scanning Integration relies on as one of its preventive controls, and the two are implemented once here rather than separately. The interval it holds versions for is the publication-to-adoption threshold Dependency Review's Component Provenance Admissibility Criteria sets. Here it is applied at the proxy to every upstream version rather than only to the components that reach a review, so the number is decided there and configured here.

The window works on the empirical observation that most typosquatted and account-takeover packages are reported and withdrawn within days of publication. Thus, the cost of the control is release latency, and the benefit is that the program is never the first consumer of a malicious version. An exception path has to exist and be recorded, because an actively exploited vulnerability whose fix was published this morning is exactly the case where waiting out the window is the wrong answer. A program with no sanctioned exception shortens the interval permanently instead.

It is Level 2 because the mandatory obligations are the controlled ingress path and the namespace protection, with the cooldown a timing control layered on top of them. It is tagged Automate because the hold is applied by the proxy on publication date without a human reviewing each version.

### AP-2.8: Dependency Review

**Description:** Dependency Review evaluates each third-party component at the moment a developer proposes adding or upgrading it, when substituting a different version still costs nothing. Run automated review against every pull request that changes a dependency manifest to surface known-vulnerable versions. Additionally, enforce against each change the two acceptance policies this outcome maintains, namely the licenses the program will accept, settled with program counsel, and the origin evidence a component must carry, set by the PMO ISSE. The decision here is whether a component is allowed in at all, which is distinct from the composition record SBOM Generation and Enrichment produces once it is.

**NIST Control Mapping:**

- **RA-5 (partial):** claimed for the identification of known-vulnerable dependency versions at review time, a distinct surface from the container image scanning Container Scanning performs and from the live-host scanning Endpoint Detection performs.
- **SR-3 (partial):** claimed for the acceptance policy and process this outcome enforces on incoming components. It is one of three supply chain slices in this capability alongside Vendor SBOM Intake's supplier-manifest process and Trusted Internal Package Repository's controlled ingress path, and all three are tracked together. Two of this outcome's activities carry that claim jointly rather than one, namely License Acceptance Policy Definition and Component Provenance Admissibility Criteria. They hold the two halves of a single acceptance policy under different owners and different review cadences. What the program may lawfully use is a determination made with program counsel and reviewed annually. On the other hand, what a component's origin must demonstrate is a security threshold the PMO ISSE sets and revisits as the attestation and health-scoring signals behind it change. The split is internal to this outcome and does not reallocate any claim, so an assessor reads the two activities together as the acceptance criteria Automated Dependency Review Integration evaluates every manifest change against.
- **SR-5(2) (partial):** the closest fit in the catalog. It is claimed because assessing a component before it is selected, accepted, or updated is exactly what a pull-request-level dependency review performs. However, it is scoped here to software components rather than to the full range of systems and services the enhancement covers.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the review is a check attached to the pull request workflow and the two acceptance policies are program documents, neither of which turns on where the source platform is hosted.
- **Air-Gapped/Isolated:** retained on the same terms Container Scanning records, since the review runs inside the enclave against a mirrored advisory database and a mirrored package index. A program in that posture should document the mirror's refresh cadence alongside its acceptance policy. Otherwise, a component cleared against advisory data that stopped updating months ago has been cleared against a question nobody asked recently.
- **Cyber-Physical System (OT/ICS):** included because the mechanism evaluates a dependency manifest and the transitive graph behind it, which is the same object whatever the resulting software controls. Where the program builds control-system software through this pipeline, its manifests are reviewed on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **Third-Party Dependency (Embedded Library/Package):** the declared and transitive components a manifest change introduces are the only population this outcome judges, since its decision is whether such a component is admitted at all.

**Security Impact:** Moderate, since the Trusted Internal Package Repository already controls where components come from and Fielded Dependency Vulnerability Monitoring catches vulnerable versions after merge.

#### AP-2.8.1: Automated Dependency Review Integration

**Description:** Integrate automated dependency review into the pull request workflow so that any change to a dependency manifest is analyzed and its findings posted to the review before a human approves the merge.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 and SR-5(2) (partial) mappings, performing the pre-acceptance assessment at the one moment the reviewer is already looking at the change. Reviewing the transitive graph rather than only the directly declared dependency is what gives the check its value, since the component a developer adds is rarely the one that carries the vulnerability.

#### AP-2.8.2: License Acceptance Policy Definition

**Description:** Settle with program counsel which software licenses the program accepts outright, which it refuses, and which require a case-by-case determination, record the resulting list as the license criterion the review gate evaluates every dependency against, and document the policy in the ASP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SR-3 (partial) mapping jointly with the sibling Component Provenance Admissibility Criteria, and the two together form the acceptance policy the automated review then applies. The split between them is a split of owners rather than of subject matter. License acceptance is a legal and mission-suitability judgment made with program counsel, whereas what a component's origin must demonstrate is a security determination the PMO ISSE reaches. Folding both into one decision hands each to whichever party happened to write it. The annual cadence follows the counsel review rather than any technical trigger, since a license set changes when the program's distribution posture or contract terms change and not when a dependency does.

The categories worth naming explicitly are the ones a reviewer will otherwise decide alone under release pressure. These include strong copyleft in a distributed artifact, licenses whose terms depend on whether the software is conveyed or merely operated, and dual-licensed components whose permissive option carries conditions. They also include components published with no license statement at all, which is the refusal case most often mistaken for a permissive one. It is not tagged Automate because the deliverable is the policy decision itself, following the same separation the framework draws elsewhere between defining compliance criteria and the tool-driven evaluation of them. Enforcement runs through Automated Dependency Review Integration.

#### AP-2.8.3: Component Provenance Admissibility Criteria

**Description:** Define the origin, publisher, and repository evidence a third-party component must carry before it may be accepted, express each criterion as a threshold the review gate can evaluate rather than a judgment call, record the criteria and their exception path with the program's other gate conditions, and document them in the ASP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the other part of the outcome's SR-3 (partial) mapping, jointly with the sibling License Acceptance Policy Definition, and it is the half the PMO ISSE owns. Criteria are stated as thresholds so the gate can decide without a reviewer arbitrating each case, and the set worth fixing is small and defensible. First, the component needs a signed release or a build provenance attestation resolvable to the declared publisher. Second, it has to meet a minimum open-source health score, such as an OpenSSF Scorecard floor or an equivalent maintenance signal the program can compute. Third, it needs a minimum number of maintainers, so a package with a bus factor of one is recognized as the single-account takeover target it is. Fourth, it needs a minimum repository age and release history, so a project created weeks ago is not admitted on its README alone. Fifth, a minimum interval has to pass between a version's publication and the program's adoption of it.

Each threshold needs a recorded number and a recorded exception path, because a criterion with neither is a preference. The exception is what keeps an urgently needed fix from being blocked by the same rule that keeps a freshly published typosquat out. The publication-to-adoption interval is the criterion most easily confused with an existing mechanism, and it is deliberately distinct from it. Trusted Internal Package Repository's Newly Published Version Quarantine Window holds every upstream version at the proxy for the cooldown regardless of what any policy says about the component. The interval recorded here, on the other hand, is the admissibility rule that window happens to enforce one dimension of. That is why the number is set once and the proxy is configured to it, rather than the two being maintained separately.

The criteria govern what a component's declared origin must satisfy and not what the program's own build produced, since the provenance record for that is owned by SBOM Generation and Enrichment and Build Provenance and Attestation (SLSA). The cadence is semi-annual rather than annual because the signals these thresholds rest on move faster than a license set does. Those signals include scorecard tooling, attestation formats, and ecosystem publishing practice. It is not tagged Automate because the deliverable is the criteria themselves, with their per-dependency evaluation running through Automated Dependency Review Integration.

### AP-2.9: External Runtime Service and Client-Side Code Governance

**Description:** Build-time component review governs what the program compiles in and says nothing about the third parties an application reaches once it is running. Record every external service the fielded application depends on at request time, covering the commercial APIs, identity providers, payment, geolocation, and analytics endpoints it calls, along with what the application sends each one and where that provider may process and store it. Then govern the externally hosted code the application causes a browser to execute on its behalf by pinning each included script to a verified digest and refusing execution when the served bytes change, since a dependency the program never compiled can still change under it without a build. This does not reopen the domain's exclusion of client-side, mobile, and thick-client application security, because it governs only the reference the program's own server emits, the integrity attribute attached to it, and the source policy that server declares, while on-device protection of local data, certificate pinning, anti-tamper, and reverse-engineering resistance stay outside the domain.

**NIST Control Mapping:**

- **SA-9 (partial):** claimed for the oversight of external system services the application consumes at runtime. This is one of five populations the framework divides the base control between. The Manage pillar's Contract Security Requirements holds the clause content and the compliance monitoring applied to the general provider population. The Artificial Intelligence domain's Third-Party/Foundation Model API Dependency Governance holds the same monitoring for a foundation-model API vendor. The Identity domain's AI Agent Identities holds it for the external tool-providing servers an AI agent's tool-calling loop reaches, and the Governance domain's Inherited Control Validation holds it for the providers whose controls the authorization inherits. This outcome holds the conventional external services an application calls in its request path, and the five are disjoint by population and are tracked together.
- **SA-9(5) (partial):** claimed for restricting where each provider may process and store what the application transmits, the second holder of the enhancement alongside that Artificial Intelligence domain outcome, split by the same population boundary. Contractual flow-down of any residency, retention, or notification term is the Manage pillar's, as it is for every other supplier obligation in this framework.
- **SI-7 (partial):** claimed for the integrity verification of externally hosted client-side code and the refusal that follows a mismatch. It is a second slice of the base alongside the agent self-protection the Device and Infrastructure domain's Host Hardening and Integrity Protection holds through Tamper Protection, and the two are tracked together.
- **Declined:** SI-7(1) is deliberately not claimed even though a digest comparison is an integrity check. The framework's SI-7(1) group is built on checks the program performs at a defined transitional state against an object it holds, such as its host file surfaces, corpora, training environments, and pipeline configurations. Subresource integrity, on the other hand, is an assertion the program's server publishes and a browser it does not operate enforces at fetch time against bytes the program never stores. Thus, citing the enhancement would describe a mechanism this outcome does not implement.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the outcome governs commercial APIs an application calls in its request path and externally hosted code its pages reference, both of which presuppose a route out to a provider or a content delivery network that these environments have.
- **Air-Gapped/Isolated:** excluded because an isolated enclave has no route to a commercial API or a public content delivery network, and an application there that appears to depend on one has a boundary problem rather than a governance gap.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Third-Party Runtime Service Dependency:** the commercial APIs, identity providers, payment, geolocation, and analytics endpoints the fielded application calls at request time are what the inventory records and the residency terms bind.
- **Client-Side/Browser-Executed Code:** the externally hosted scripts the application causes a browser to run on its behalf are what the digest pin and the declared source policy govern.

**Security Impact:** Moderate, since boundary egress controls and data loss prevention still bound what an application can send to an ungoverned third party.

#### AP-2.9.1: External Runtime Service Dependency Inventory and Governance

**Description:** Record each external service the application calls at runtime with its owner, the purpose of the call, the data classes sent to it, the credential it authenticates with, and the residency, retention, and incident-notification terms the provider is held to, and require an entry to exist before a new external dependency reaches a fielded release.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-9 (partial) and SA-9(5) (partial) mappings. The data classes transmitted are the field that turns the record into something the program can act on, because an analytics or error-reporting integration typically sends far more than the team that added it believes. A stack trace, a request URL, or a session payload carrying program content leaves the boundary under a dependency nobody classified. Recording the call's purpose alongside it is what makes retirement possible, since an external dependency added for a feature that was later removed keeps its credential and its egress path indefinitely.

The entry is reconciled against the network egress the Network and Environment domain permits, so a service in this inventory with no corresponding allowed destination, or an allowed destination with no entry here, is a finding in one direction or the other. It is not tagged Automate because the deliverable is the recorded governance decision, with the credential handling and the egress enforcement owned elsewhere.

#### AP-2.9.2: Client-Side Script Integrity and Third-Party Tag Control

**Description:** Pin every externally hosted script the application includes to a verified digest through subresource integrity, restrict the sources a browser may load executable content from through the content security policy the runtime baseline requires, and refuse to serve a release that references an externally hosted script carrying neither.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7 (partial) mapping. The attack it exists for is a supply chain compromise the program has no other visibility into. An externally hosted script is fetched by each user's browser directly from a third party. As a result, a modification there executes with the application's own origin and privileges, is never seen by any scanner the program runs, and appears in no build, no image, and no bill of materials.

Self-hosting the script is strictly stronger than pinning it, because it moves the dependency into the artifact the program builds, scans, and signs. Pinning is the fallback where the provider's model makes self-hosting impractical. A pinned digest also fixes the version, which means an unmaintained pin becomes a stale dependency, so the pin is refreshed under the same review a dependency upgrade receives rather than left to age. A tag whose provider will not publish stable versioned URLs is a governance decision to accept or refuse rather than a technical constraint to work around.

It is Level 2 because a program whose application serves no externally hosted client-side code satisfies the outcome through the inventory alone and records that architectural fact. It is tagged Automate because the release check and the browser-side refusal both execute without a reviewer inspecting each page.

### AP-2.10: Adversarial Code Review

**Description:** Adversarial Code Review applies human judgment to the changes no scanner will reason about correctly, reading high-risk code the way an attacker would rather than checking it against a rule set. Define the review process and who performs it, establish objective criteria for which changes qualify as high-risk enough to require it, and track every finding through to a verified fix. The review itself is the manual counterpart to the automated analysis the rest of this capability performs, and it exists because authorization logic, cryptographic use, and trust boundary handling fail in ways that pattern matching does not detect.

**NIST Control Mapping:**

- **SA-11(4) (full):** claimed full because this outcome supplies every element the enhancement requires, namely a documented manual code review process, the specified techniques the reviewers apply, and the defined body of code subject to review. High-Risk Change Identification Criteria establishes that body of code, and scoping is what makes the practice affordable, since a program that adversarially reviews everything reviews nothing carefully. No other outcome in the framework contributes to the manual code review obligation, so the claim is not split. The three human activities are deliberately not tagged Automate, consistent with the framework's exclusion of human-led adversarial work such as penetration testing and red teaming from that discipline. Thus, the enhancement's manual review obligation rests on those three alone. AI-Assisted Adversarial Analysis Generation is tagged Automate and carries no independent control citation, because an analysis a model produced is not a manual review however good it is. No tooling substitution should be read into the outcome. Tools may assemble the diff, the context, and even a first pass at the reasoning, but the judgment is the deliverable.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the process definition, the qualifying criteria, and the findings tracking are program-internal work with no external dependency, so they hold in every environment the program writes code in. AI-Assisted Adversarial Analysis Generation is narrower in applicability than the outcome as a whole. Submitting program source to a model requires an accredited in-enclave deployment in an isolated environment and may be constrained by the program's data handling rules in any environment. The outcome-level Deployment Type is the union across its activities, and the other three apply everywhere it lists.
- **Cyber-Physical System (OT/ICS):** included because the mechanism is a human reading a change set, which is available wherever the change is written. Where the program builds control-system software through this pipeline, its high-risk changes qualify for review on the same criteria as any other, and a design weakness there carries physical consequence rather than only data consequence. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **First-Party/Custom Application Code:** the change sets a reviewer reads adversarially, and the authorization, cryptographic, and trust-boundary logic inside them, are the program's own source.

**Security Impact:** Moderate, since penetration testing still reaches authorization logic and trust boundary handling in the fielded system, though not change by change.

#### AP-2.10.1: Adversarial/Red-Team Code Review Process Definition

**Description:** Define how an adversarial code review is conducted, who is qualified to perform it, what the reviewer is expected to attempt against the change, and what a completed review must record, and document the resulting process in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the documented-process dimension of the outcome's SA-11(4) (full) mapping. Reviewer independence from the change's author is the structural requirement worth stating explicitly, because a developer reviewing an adversarial case against their own design tests the same assumptions that produced it.

The record a review produces should state what was attempted and found sound as well as what failed, since a review that documents only findings cannot later demonstrate coverage.

#### AP-2.10.2: High-Risk Change Identification Criteria

**Description:** Establish objective, checkable criteria for which changes require adversarial review, naming the code paths, data classes, and design surfaces that qualify, and document them alongside the review process in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity defines the specified code the outcome's SA-11(4) (full) mapping applies to, and its quality determines whether the practice is a control or a formality.

The durable qualifying categories are authentication and authorization logic, cryptographic operations, deserialization and parsing of untrusted input, changes that cross a trust boundary the threat model names, and anything touching the program's most sensitive data classes. The criteria should be checkable from the change itself rather than requiring a judgment call about whether the reviewer has time. Criteria are revisited annually and whenever a threat model revision introduces a new trust boundary.

#### AP-2.10.3: AI-Assisted Adversarial Analysis Generation

**Description:** Run an AI agent across each change that meets the high-risk criteria to produce a written adversarial analysis of the complete change set, and deliver that analysis to the human reviewer as preparatory input rather than as the review itself.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since the outcome's SA-11(4) (full) claim rests on the three human activities and a generated analysis strengthens the review's quality without being a manual review. It differs from AI-Powered Code Security Assistant Deployment under IDE Security Tools in scope and timing rather than in technology. That assistant reacts to a single edit as it is typed, while this agent reasons across a complete change set with the threat model and the surrounding architecture as context. That is the analysis a per-edit assistant is structurally unable to produce.

The failure mode to design against is a reviewer who reads the generated analysis and signs. Therefore, the review record should capture what the reviewer attempted independently, and a review whose findings are entirely the agent's has not been performed. Its value is coverage more than depth. Because the marginal cost per change is near zero, the program can extend adversarial attention to changes falling below the human review threshold without lengthening the reviewer queue, which is the same staffing argument Security Champion Program for Threat Modeling rests on.

Applicability is narrower than the outcome's Deployment Type suggests. Submitting program source to a model requires an accredited in-enclave deployment in an air-gapped environment, and it may be limited by the program's data handling rules regardless of environment. Where neither condition can be met, the activity is deferred while the outcome's other three proceed unaffected. It is Level 3 because the mandatory manual review obligation is fully met without it.

#### AP-2.10.4: Findings Tracking and Remediation

**Description:** Convert every accepted adversarial review finding into a tracked item with an owner, a severity, and a target date, and verify the fix by re-review rather than closing the item on the developer's assertion.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the flaw-tracking dimension of the outcome's SA-11(4) (full) mapping. It mirrors the conversion discipline Threat-Model-Finding-to-Backlog Conversion applies in the Planning, Requirements, and Design capability for the same reason, namely that a finding that lives only in a review document is indistinguishable from a finding nobody had.

Re-review closure is what distinguishes this from ordinary defect tracking, because an adversarial finding is usually a reasoning error and a plausible-looking fix can leave the underlying assumption intact.

### AP-2.11: SBOM Generation and Enrichment

**Description:** SBOM Generation and Enrichment produces the authoritative record of what the program's own software is actually made of, emitted by the build that assembled it rather than reconstructed afterward. Generate a machine-readable bill of materials for every build in a standard format, correlate its component list against vulnerability and license data so the record answers questions rather than merely listing names, and store and distribute it so downstream consumers and assessors can retrieve the SBOM for any given artifact. An SBOM generated anywhere other than the build that produced the artifact is an assertion about the software rather than a record of it. This is the produced side of the bill of materials pairing, while Vendor SBOM Intake owns the consumed side, namely software the program acquires rather than builds.

**NIST Control Mapping:**

- **SR-4 (partial):** claimed for documenting and maintaining the provenance of the software the program builds. It is one of three provenance slices in this capability alongside Base Image Lineage Report, which covers the inherited container base layers, and Build Provenance and Attestation (SLSA), which covers how the artifact was produced. The three are tracked together against the control.
- **SR-4(1) (partial):** claimed for the unique identification of each component the bill of materials names, which is what allows a component in one artifact to be recognized as the same component in another.
- **Declined:** the vulnerability correlation performed during enrichment carries no independent RA-5 claim, since it queries the same vulnerability data the scanning outcomes already claim rather than establishing a scanning mechanism of its own. The exploitability statements produced alongside it interpret that same data and do not reopen the control either.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** generation is an output of the program's own build and storage is a repository the program operates, so both hold wherever the pipeline runs. In an isolated enclave, enrichment correlates against the mirrored vulnerability data already held there.
- **Cyber-Physical System (OT/ICS):** included because the bill of materials is emitted from the build's own resolved component set, which exists whatever the resulting software runs on. Where the program builds control-system software through this pipeline, that build emits and stores an SBOM on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **CI/CD Pipeline:** the build is where the bill of materials is emitted from, capturing the component set the build actually resolved rather than the one a manifest declared.
- **Database Service:** the retrievable store where the generated records are keyed to their artifact digests, re-correlated, and distributed to consumers and assessors.

**Security Impact:** Moderate, because the record informs vulnerability response without itself blocking anything, and the scanning gates enforce against the same components whether or not it exists.

#### AP-2.11.1: Automated SBOM Generation in Build Pipeline

**Description:** Emit a machine-readable bill of materials in a standard format as an output of every build, capturing the resolved component set and versions the build actually used rather than the ones the manifest declared.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 and SR-4(1) (partial) mappings. Resolved versions matter more than declared ones because a manifest that permits a version range describes a set of possible builds, while the SBOM has to describe the one that shipped.

Format choice should follow whatever the program's consumers and the Government customer can ingest, since an SBOM in a format nobody downstream parses satisfies the letter of the requirement and none of its purpose.

#### AP-2.11.2: SBOM Enrichment

**Description:** Correlate each generated bill of materials against vulnerability and license data sources so that the record carries the known exposures and license obligations of its components rather than component names alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Enrichment is what converts the bill of materials from a compliance deliverable into an operational one. The question a program actually asks of an SBOM is whether a newly published vulnerability affects anything it has fielded, and that question needs correlation rather than a component list.

Re-correlating stored SBOMs as new vulnerability data is published is the part that carries lasting value, since a component judged clean at build time does not stay clean. It is Level 2 because the mandatory obligation is that an accurate bill of materials exists, which generation alone satisfies.

#### AP-2.11.3: Vulnerability Exploitability eXchange (VEX) Statement Production

**Description:** Record the program's exploitability determination for each vulnerability the enrichment correlation matches against a component the program ships, and publish the result as a machine-readable exploitability statement keyed to the same artifact digest the bill of materials describes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control claim beyond the outcome's, on the reasoning the sibling enrichment records. It interprets vulnerability data rather than establishing a scanning mechanism, so RA-5 is not reopened here either. What it exists for is keeping re-correlation usable. An enriched bill of materials re-queried against each day's new advisories produces a finding volume set by the program's component count rather than by its actual exposure. With no durable record of which matches were assessed as not exploitable, the same determination is made again every cycle until the team stops reading the output.

A statement says which status applies to a specific vulnerability in a specific product version and, where the status is not affected, gives the justification. The justification is that the vulnerable component is not present in the built artifact, the affected code path is not reachable from any entry point, it is not executed in the shipped configuration, or a control the program can name already mitigates it. Format follows what the program's consumers and the Government customer can ingest, on the same reasoning that governs the bill of materials format itself, with CSAF and the CycloneDX profile both carrying the required semantics.

A not-affected justification rests on a configuration and a call graph a later release can change, so each statement is bound to an artifact digest and re-decided rather than inherited by the next build. It is not tagged Automate because the determination is a reachability and configuration judgment, with only its emission and distribution riding the machinery the sibling activities already build.

#### AP-2.11.4: SBOM Storage and Distribution

**Description:** Store every generated bill of materials in a retrievable repository keyed to the artifact it describes, and establish how it is distributed to the Government customer, downstream consumers, and assessors on request.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Keying the SBOM to the artifact digest rather than to a version string is what keeps the pairing reliable, since two builds of the same version can differ and the SBOM has to follow the bytes that were fielded.

Retention needs to outlast the artifact's deployment, because the question an SBOM answers most often arrives after the software has been in the field for some time. It is not tagged Automate because the deliverable is the repository and distribution path itself rather than a check or gate that replaces manual review.

### AP-2.12: Vendor SBOM Intake

**Description:** Vendor SBOM Intake handles the composition records for software the program integrates but does not build, where the supplier is the only party who knows what is inside. Establish the process by which a supplier bill of materials is requested, received, validated for format and completeness, and recorded against the product it describes. Then correlate its declared components against vulnerability data so that a third-party product's exposure is visible on the same terms as the program's own. A vendor SBOM accepted without validation records the supplier's claim and nothing more.

**NIST Control Mapping:**

- **SR-3 (partial):** claimed for the intake process itself, namely the defined supply chain procedure by which composition data is obtained from and validated against a supplier. It is a distinct slice from the component acceptance policy Dependency Review holds and from the controlled ingress path Trusted Internal Package Repository holds under the same control. Contractual authority to require an SBOM from a supplier is established through the Manage pillar's third-party and supply chain governance rather than negotiated here. This outcome assumes that requirement exists and operates the intake behind it.
- **SR-4(4) (partial):** claimed because validating the internal composition of an acquired product against its supplier's declaration is precisely the pedigree analysis the enhancement describes, applied to the software the program integrates rather than to the software it writes.
- **Declined:** the vulnerability correlation this outcome performs carries no independent RA-5 claim, consistent with the treatment of enrichment under SBOM Generation and Enrichment, since it consumes vulnerability data rather than establishing a scanning mechanism.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** intake is a document-handling process the program runs against its suppliers and stores internally, so it holds wherever acquired software is fielded. An isolated enclave receives the manifest through the same governed transfer that delivers the product.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Self-Hosted Third-Party Application (COTS):** the acquired products whose composition the program cannot observe for itself are the population this intake exists to characterize.
- **Database Service:** the store validated vendor manifests and their accepted exploitability statements are recorded in, keyed to product version, and re-correlated from as new vulnerability data is published.

**Security Impact:** Moderate rather than High, because the record informs risk decisions about acquired software without itself preventing anything. The program's compensating position is that acquired components still pass the same scanning gates as anything else it deploys.

#### AP-2.12.1: Vendor SBOM Ingestion and Validation Process

**Description:** Define and operate the process that receives a supplier bill of materials, validates its format and completeness against the program's acceptance criteria, and records it against the specific product version it describes.

**Control Type:** Process

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SR-3 and SR-4(4) (partial) mappings. Completeness validation is the substantive check. An SBOM listing a supplier's top-level components without their transitive dependencies conceals exactly the layer where third-party risk usually sits, and it should be rejected rather than filed.

It is tagged Automate for the tool-driven format and completeness validation, which replaces manual inspection of a document format no reviewer can meaningfully read by eye. It is event-driven because intake runs on delivery of a product or product update.

#### AP-2.12.2: Vendor SBOM Vulnerability Correlation

**Description:** Correlate the components a validated vendor bill of materials declares against vulnerability data, and route each material exposure to the program's risk process rather than treating it as a supplier-side concern.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** A vulnerability in an integrated product is the program's operational risk regardless of who has to write the patch, which is why correlation output goes to the program's risk process and produces a supplier action rather than stopping at the supplier's door.

Correlation is re-run against stored vendor SBOMs as new vulnerability data is published, on the same reasoning that makes re-correlation the durable half of the program's own SBOM enrichment. It is tagged Automate for the tool-driven correlation across component lists no analyst could maintain manually.

#### AP-2.12.3: Vendor VEX Statement Intake and Application

**Description:** Request each supplier's exploitability statements alongside its bill of materials, validate that every statement resolves to a product version the program actually fields, and apply the accepted statuses to the correlation output so that a supplier-assessed non-exploitable finding is suppressed with an attributed justification rather than silently dropped.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SR-3 (partial) mapping. It extends the defined intake process from the composition record to the supplier's exploitability assertions about it, which arrive on their own cadence and are revised as the supplier learns more. A supplier statement is an assertion and not evidence, which is why it is attributed rather than absorbed. The program remains accountable for the risk decision. A suppressed finding carrying the supplier's name, justification, and statement date can be revisited when the supplier turns out to be wrong, whereas one merged into the correlation output as a clean result cannot.

Statements that do not resolve to a fielded version are the common failure and the reason validation precedes application. A status published against a release the program does not run suppresses nothing, and a status published against a version range means nothing until the program's own version is pinned inside it. Where a supplier publishes no statements at all, the program's position is the correlation output unmodified. That is the correct default, and it is worth stating so that silence is not read as agreement.

It is tagged Automate because the ingestion, validation, and application to the correlation output run as tooling over machine-readable statements no analyst could reconcile by hand.

### AP-2.13: Image Signing

**Description:** Image Signing binds each container image the pipeline produces to a cryptographic signature, so that what runs in the environment can be proven to be what the program's own build system created. Stand up the signing keys and infrastructure, sign every image automatically as a build step rather than as a manual release action, and refuse to admit an unsigned or invalidly signed image at deployment. Signing without verification is a record nobody checks, which is why the enforcement half belongs to this outcome and not to a later stage.

**NIST Control Mapping:**

- **CM-14 (partial):** claimed for container images specifically, since it prevents the deployment of an image that has not been signed with a key the program recognizes. Signed/Verified Pipeline Definitions holds the remaining CM-14 scope for this capability, covering pipeline definitions, and the two are tracked together.
- **SI-7(15) (partial):** the deploy-time check authenticates a software component cryptographically before it is installed, which is the enhancement's mechanism, scoped to the container form factor. It is deliberately kept distinct from the SI-7 base claim Host Hardening and Integrity Protection's Tamper Protection holds for agent self-protection, and from the SI-7(1), SI-7(9), and SI-7(10) claims Endpoint Detection holds for file and boot integrity.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the signing infrastructure, the in-build signing step, and the deploy-time verification gate apply wherever the program builds and runs container images. In each of them, the signing keys are drawn from the Data domain's key management and the KMP rather than provisioned independently.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Container:** the images this outcome signs at build time and refuses to admit at deploy time when the signature is absent, invalid, or from an unrecognized identity.
- **CI/CD Pipeline:** the build system that applies the signature as an automatic build step rather than as a manual release action.
- **Artifact/Model Registry:** the trusted registry that holds the signature and its attestation alongside the image the deployment path later verifies.

**Security Impact:** High

#### AP-2.13.1: Signing Key Management and Infrastructure

**Description:** Establish the signing identity, key protection, and transparency or attestation storage the image signing scheme depends on, drawing the keys and their protection from the program's key management infrastructure and documenting the arrangement in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** A signing key reachable by the same automation that builds the image reduces the signature to a statement that the build system ran. Therefore, the key needs protection independent of the pipeline that uses it, and short-lived or workload-bound signing identities are preferred over a long-lived key held in CI configuration. Key revocation and rotation planning belongs here and not after an incident, because a compromised signing key invalidates the trust in every artifact signed with it and the program needs a rebuilt-and-resigned path defined in advance.

Keyless, transparency-log-based signing of the Sigstore kind is the arrangement that most often fails this decision late. It depends on a reachable OIDC issuer for the short-lived certificate, which is Fulcio in that implementation, and on a public transparency log, which is Rekor in that implementation. A disconnected enclave has neither unless the program deploys both inside the boundary. Thus, an air-gapped posture chooses in advance between that in-enclave deployment and a fallback to traditional key-based signing with local key custody, and records which it chose in the KMP.

#### AP-2.13.2: Automated Image Signing in Build Pipeline

**Description:** Sign every image as an automatic step of the build that produced it, recording the signature and its attestation alongside the image in the trusted registry.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Signing inside the build rather than at a release step is what makes the signature meaningful, because a signature applied later attests to whatever was handed to the signer instead of to what the build produced.

#### AP-2.13.3: Signature Verification Enforcement at Deploy

**Description:** Configure the deployment path to verify each image's signature against the program's recognized keys and to refuse any image whose signature is absent, invalid, or signed by an unrecognized identity.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 and SI-7(15) (partial) mappings, since both citations turn on refusing an unverified component rather than on producing the signature. Enforcement is exercised through the same admission and policy engine Policy-as-Code Evaluation deploys, so the verification rule is expressed and version controlled like every other admission policy rather than configured as a one-off.

### AP-2.14: Base Image Lineage Report

**Description:** Base Image Lineage Report keeps a standing record of which base images the program's containers were built from and how far each has fallen behind its upstream. Capture the base image identity and digest at build time for every image produced, and report the resulting lineage so that an aging, end-of-life, or unpatched base can be found across the portfolio and its consumers alerted before the drift becomes a fielded exposure. Most of a container's vulnerable surface is inherited rather than written, which is what makes lineage worth tracking separately from the image's own scan results.

**NIST Control Mapping:**

- **SR-4 (partial):** claimed for the provenance of the inherited container layers. This slice is tracked jointly with SBOM Generation and Enrichment, which covers the components the program assembles, and Build Provenance and Attestation (SLSA), which covers how the build itself was performed.
- **SR-4(2) (partial):** recording each base image's unique digest and following it through successive derived images is the tracking and tracing the enhancement describes, applied to the container layer chain.
- **Declined:** SI-2 is deliberately not claimed for the staleness alerting. The framework scopes the flaw remediation obligation to the joint claim Vulnerability and Patch Management (Configuration Policy Orchestration) holds across its patch-deployment, policy, and testing activities, and this outcome supplies a signal into that process rather than a third slice of it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** base image capture and lineage reporting apply wherever the program builds containers, a disconnected enclave included, since the inherited layers age there the same way.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Container:** the produced images whose base identity and digest are captured at build time and whose lineage is reported across the portfolio.
- **Third-Party Dependency (Embedded Library/Package):** the inherited layers and their embedded packages, which are most of a container's vulnerable surface and the reason lineage is tracked apart from the image's own scan results.
- **CI/CD Pipeline:** the build that resolves and records the base image the produced image derives from.
- **Artifact/Model Registry:** the source registry each base image is pulled from and the store the lineage is recorded against.
- **Database Service:** the backing store that holds the lineage record so the chain can be resolved later without rebuilding.

**Security Impact:** Moderate, because the lineage record informs and accelerates remediation without blocking anything itself, since Container Scanning holds the blocking function.

#### AP-2.14.1: Base Image Provenance Tracking

**Description:** Record the identity, digest, and source registry of every base image each build inherits from, and store that lineage against the produced image so the chain can be resolved later without rebuilding.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 and SR-4(2) (partial) mappings. Recording the digest rather than the tag is the whole of the control's value, because a mutable tag resolves to different content over time and a lineage record built on tags cannot answer which base a fielded image actually contains.

The authoritative base images this tracking resolves back to are the ones Container Golden Images maintains in Device and Infrastructure's Baseline Configuration Standards, so a lineage entry pointing outside that set is itself a finding. It is tagged Automate for the pipeline-integrated capture that replaces any expectation of developers recording it by hand.

#### AP-2.14.2: Lineage Reporting and Staleness Alerting

**Description:** Report base image lineage across the program's image portfolio and alert the owning teams when a base image has been superseded, has passed its end-of-life date, or has exceeded the program's defined age threshold.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The age threshold at which a base image is called stale is a documented program decision rather than a tool default, and it should be recorded with the program's other pipeline gate criteria so an assessor can see what the program considers current.

Alerting the consuming teams rather than only the platform team is what makes the report actionable, since the rebuild that resolves staleness happens in each consuming application's pipeline. It is tagged Automate for the tool-driven evaluation and notification rather than Visualize, because the deliverable is a generated lineage record and an alert rather than a dashboard view.

### AP-2.15: IaC Scanning

**Description:** IaC Scanning evaluates infrastructure-as-code templates for insecure settings while the infrastructure is still a text file, before a misconfiguration becomes a provisioned resource with data in it. Integrate the template scanner into the CI workflow so that every change to infrastructure code is checked, and tune the policy rules and misconfiguration baseline so the findings reflect the program's own approved configuration rather than a generic default. What this outcome checks is the declared intent, while Device and Infrastructure's baselines and drift detection watch the runtime state of the resources that intent produces.

**NIST Control Mapping:**

- **CM-6(1) (partial):** claimed for the automated verification of configuration settings performed before those settings are applied. It is an independent pre-deployment slice distinct from the four-way compute, storage, and platform-service joint claim in Baseline Configuration Standards, from Device Compliance's end-user-device claim, and from Network Centralization and Standardization's network-infrastructure claim. All of those verify configuration on resources that already exist. The settings this scan measures against are the ones those baseline outcomes define, so the rules encode the program's approved baseline rather than restating it. In other words, a divergence between the two is a defect in this outcome, not a competing standard.
- **Declined:** CM-3(2) is deliberately not claimed, since the framework scopes that enhancement to Asset Lifecycle Change Control's full claim over change testing and validation for provisioned assets. This outcome, on the other hand, checks a proposed template rather than validating an implemented change.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** template scanning and rule tuning act on infrastructure code before anything is provisioned, so they apply wherever the program declares its infrastructure as code.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Infrastructure-as-Code (IaC):** the templates and their rendered plans this outcome evaluates while the infrastructure is still a text file.
- **Compute, Storage/Database, Network Infrastructure:** the resource classes those templates provision, whose declared settings the scan measures against the program's approved baselines before a misconfiguration becomes a running resource with data in it.

**Security Impact:** Moderate, since the Device and Infrastructure domain's runtime configuration compliance scanning still catches a misconfiguration once it is provisioned.

#### AP-2.15.1: IaC Scanning Tool Integration Into CI Pipeline

**Description:** Integrate the infrastructure-as-code scanner into the CI workflow so that every change to a template is evaluated against the policy rule set before the change can be merged or applied.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. Scanning the rendered plan in addition to the source template is what catches the misconfiguration that only appears once variables, modules, and defaults resolve, which is where template scanning most often produces a false sense of coverage.

#### AP-2.15.2: Policy Rule Tuning and Misconfiguration Baseline

**Description:** Tune the scanner's policy rules to the program's approved baseline configurations, and record each accepted deviation in a reviewed misconfiguration baseline so that a suppression carries a justification and an owner.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Tuning here means aligning the rules to the baselines Baseline Configuration Standards already publishes rather than inventing a second, pipeline-local definition of a secure configuration, since two authorities on the same setting guarantee that one of them is wrong.

It is not tagged Automate because rule tuning and deviation adjudication are judgment applied to the tool's output, following the same separation the framework draws between defining compliance criteria and evaluating them. The quarterly cadence keeps rules current as cloud provider services and the baselines themselves change.

### AP-2.16: Container Hardening Verification

**Description:** Container Hardening Verification checks each image and its declared runtime configuration against the program's hardening benchmark before the image is allowed to ship. Integrate benchmark checks into the pipeline so that privileged execution, root users, writable filesystems, missing resource limits, and the rest of the benchmark's criteria are evaluated on every build, and maintain the record of any deviation the program has formally accepted. The benchmark this outcome verifies against is the orchestration and image baseline Device and Infrastructure defines, which owns the cluster's running configuration while this outcome owns the pre-ship check. The benchmark itself is adopted rather than authored here, so select a recognized container and orchestration benchmark, reconcile it with the baselines Device and Infrastructure publishes, and verify conformance to the result.

**NIST Control Mapping:**

- **CM-6 (partial):** the claim is split across the two citations rather than resting on the enhancement alone. The base is cited for its requirement that deviations from established configuration settings be identified, documented, and approved, which Hardening Exception and Waiver Tracking supplies.
- **CM-6(1) (partial):** claimed for the automated verification of configuration settings the benchmark check performs. Both citations are an independent pre-deployment slice, distinct from the container baseline definitions Secure Compute Baselines holds under CM-2 and CM-7 through its Container Golden Images and Container Orchestration Secure Baselines activities and from the runtime compliance verification Configuration Policy Orchestration performs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the benchmark check runs in the pipeline and the waiver record is a program document, so both apply wherever the program builds container images.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Container:** the images and their declared runtime configuration that are measured against the adopted benchmark before the image is allowed to ship.
- **CI/CD Pipeline:** the build the benchmark checks are integrated into, which is where a failing image is stopped.

**Security Impact:** Moderate, since the Device and Infrastructure domain's orchestration baseline and the Runtime Security Baseline check at certification still hold the workload to the same benchmark.

#### AP-2.16.1: CIS/Benchmark Hardening Check Integration

**Description:** Integrate the container and orchestration benchmark checks into the pipeline so that every image and its declared runtime configuration are evaluated against the adopted benchmark as part of the build.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. Checking the declared runtime configuration alongside the image is what gives the verification reach, since privilege escalation, host mounts, and capability grants are properties of how the container is asked to run rather than of what is inside it.

#### AP-2.16.2: Hardening Exception and Waiver Tracking

**Description:** Record every accepted deviation from the hardening benchmark with its justification, approving authority, compensating control, and expiration, and re-review each waiver when it expires rather than letting it stand indefinitely.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) mapping, supplying the identification, documentation, and approval of deviations the base control requires. An expiration date is what separates a waiver from a silent baseline change, because a deviation accepted once and never revisited becomes the program's real configuration standard without anyone deciding that it should.

The record's scope is configuration-benchmark deviations and nothing else, and stating that boundary here keeps it from eroding. A vulnerability the program accepts because no fix exists is a risk response under RA-7 rather than a departure from a configuration setting. Thus, it is dispositioned through the Exception and Risk Acceptance Workflow under Vulnerability and Patch Management, which is where Scan-Gate Threshold Enforcement, DAST's Finding Triage and Remediation SLA, and every other finding acceptance in this domain route. Two registers each holding half of the program's accepted risk is the failure the split prevents, since neither one can then answer what the program has agreed to live with.

### AP-2.17: Network Policy Verification

**Description:** Network Policy Verification confirms that the network policy shipping with a workload actually denies by default and matches what was approved, checked before the workload is admitted rather than discovered from flow logs afterward. Validate that every workload's declared policy denies unmatched traffic and permits only the flows the approved communication baseline authorizes, and detect where a proposed policy has drifted from that baseline while the change is still a reviewable diff. Enforcement of these policies at runtime stays with Network and Environment's micro segmentation, while this outcome is the pre-deploy check that the policy being enforced is the right one.

**NIST Control Mapping:**

- **AC-4 (partial), SC-7(5) (partial):** each claimed as a third independent, pre-deployment slice, following the pattern the framework already established when IT/OT Zone and Conduit Segmentation took an independent claim on both controls alongside Network Micro Segmentation. The earlier claimants enforce approved flows and deny-by-default at runtime for the IT and OT estates respectively, while this outcome verifies before admission that the policy about to be enforced carries that posture and matches the authorized flows. The approved-flow baseline the verification measures against is the one Communication Requirements Mapping produces, so this outcome consumes that definition rather than maintaining a second one. A workload whose declared policy is not derivable from that baseline is a finding here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the policy validation and the pre-deploy diff act on declared policy in the pipeline, so they apply wherever the program admits workloads onto an orchestrated network.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools, and OT conduit policy remains the province of IT/OT Zone and Conduit Segmentation regardless.

**Affected Components:**

- **Segmentation Policy:** the declared network policy itself, checked for a default-deny posture and compared against the approved communication baseline before admission.
- **Container:** the workloads those policies ship with, which are refused admission when no policy is attached at all.
- **Infrastructure-as-Code (IaC):** the version-controlled policy definitions the drift comparison reads, which is what makes a widened flow a reviewable diff rather than a runtime discovery.

**Security Impact:** Low, because Network Micro Segmentation enforces the approved communication baseline at runtime regardless of what a workload's declared policy says.

#### AP-2.17.1: Default-Deny Network Policy Validation

**Description:** Validate that every workload ships with a network policy that denies unmatched ingress and egress by default and permits only the flows the approved communication baseline authorizes, failing the pipeline when no policy is present at all.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4 and SC-7(5) (partial) mappings at the pre-deployment point. Treating a missing policy as a failure rather than as nothing to check is the case worth being explicit about, because most orchestration platforms default to permitting all traffic when no policy is attached, so silence is the most permissive configuration available.

#### AP-2.17.2: Policy Drift Detection Pre-Deploy

**Description:** Compare each proposed network policy against the approved communication baseline and surface every added, broadened, or removed rule in the change review so that a widened flow is an explicit decision rather than an unnoticed edit.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Presenting the diff to a reviewer rather than blocking on it is the deliberate design, since a legitimate new flow and an over-permissive one look identical to a rule engine and differ only in whether the communication baseline was updated to authorize it. Where the diff shows a flow the baseline does not cover, the correction is to update the baseline through Communication Requirements Mapping, not to approve the policy and leave the two out of agreement.

It is Level 2 because the mandatory obligation is met by the default-deny validation, while drift detection keeps the deployed policy set converging on the approved model over time.

### AP-2.18: Pre-Merge Sensitive Repo File Change Detection

**Description:** Pre-Merge Sensitive Repo File Change Detection watches the small set of files whose modification changes what the pipeline itself enforces, rather than what the application does. Define the paths that qualify as sensitive, including pipeline definitions, infrastructure code, admission policy, dependency manifests, and security configuration, detect any pull request that touches them, and route those changes for security review before the merge completes. A change that quietly weakens a gate is worth more to an adversary than a vulnerability in the application the gate protects. The sensitive path list is the deliverable that determines whether the outcome works, and it is deliberately kept short, since a list broad enough to catch most merges retrains reviewers to approve without reading.

**NIST Control Mapping:**

- **CM-3(1) (partial):** claimed for the automated mechanism that documents a proposed change to a security-relevant configuration item, notifies the approval authority, and holds the change until the review is complete. The claim is scoped to the repository surface rather than to the full change control process. The change control process itself for provisioned assets remains Asset Lifecycle Change Control's CM-3 (partial) claim, which this outcome supplies a repository-level detection path into rather than competing with.
- **CM-3(4) (partial):** routing sensitive-path changes to security personnel for review before merge places a security representative in the change decision, which is the enhancement's intent applied to the code review gate instead of a convened change control board.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** path detection and review routing are properties of the program's source hosting and review workflow, which exist wherever the program develops.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **CI/CD Pipeline:** the pipeline definitions and admission policy on the sensitive path list, whose modification changes what the pipeline itself enforces rather than what the application does.
- **Infrastructure-as-Code (IaC):** the infrastructure code and security configuration held in the same repositories, carried on the list for the same reason.
- **Third-Party Dependency (Embedded Library/Package):** the dependency manifests, whose edits change what the build pulls in and are therefore routed for security review alongside the rest.

**Security Impact:** Low, because branch protection already requires review of every change and signed pipeline definitions already stop unauthorized pipeline modification.

#### AP-2.18.1: Sensitive File/Path Change Detection Rules

**Description:** Define the repository paths whose modification requires security review, and configure the pull request checks that detect and flag any change touching them before the merge is permitted.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the detection dimension of the outcome's CM-3(1) (partial) mapping. Protecting the detection rules themselves as a sensitive path closes the obvious circumvention, since a change that removes a path from the list is otherwise the one change nobody is notified about. It is tagged Automate because the path matching runs on every pull request without a person deciding which changes to examine.

#### AP-2.18.2: Alert Routing and Review Workflow

**Description:** Route each flagged change to the designated security reviewer, require that reviewer's explicit approval before the merge can complete, and record the disposition with the pull request.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3(4) (partial) mapping and the approval-blocking dimension of CM-3(1). A notification without a blocking approval requirement is a log entry, so the review has to be a required check on the merge rather than a message the reviewer may read later.

Where the volume of flagged changes makes a dedicated security reviewer impractical, first-line review falls to a designated reviewer holding security context for the affected path rather than to whoever is next in the general review rotation, with escalation reserved for changes that relax a gate rather than adjust one. The champion role Security Champion Program for Threat Modeling establishes is scoped to threat modeling and does not by itself qualify someone to triage a sensitive-path change. Thus, a program intending to use its champions here defines that broader scope and the training behind it rather than assuming it.

### AP-2.19: Policy-as-Code Evaluation

**Description:** Policy-as-Code Evaluation gives the program one engine where deployment and admission rules are expressed as code, evaluated automatically, and changed only through review. Deploy the admission and policy engine into the pipeline and the deployment path, author the program's rules as version-controlled policy alongside the code they govern, and define how a violation blocks and how an exception is granted and expires. This is the shared enforcement layer through which several other outcomes in this capability express their specific rules, such as signature verification, network policy validation, and hardening checks. That is why those outcomes describe rules while this one describes the machinery.

**NIST Control Mapping:**

- **CM-3(1) (partial):** claimed for the automated prohibition of a change that has not satisfied the program's policy, together with the exception path that records what was permitted and by whom. The claim is scoped to the deployment and admission decision, and it shares the enhancement with Pre-Merge Sensitive Repo File Change Detection, which holds the repository-side slice.
- **SA-15 (partial):** claimed for the base control's requirement that the development process identify its tools and document, manage, and ensure the integrity of changes to their configuration, which version-controlled policy rules satisfy directly. This is a distinct slice from the methodology and completeness standard Application Threat Modeling holds under the same base control, and from the coding standard and build tool configurations Secure Coding Standards and Build Hardening holds under it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the engine, its version-controlled rules, and its exception path are program-side machinery that stands up wherever the program builds and deploys.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Container Orchestration Control Plane:** the cluster admission path the engine is placed in, so that a workload reaching the cluster by a route the pipeline does not own is still evaluated.
- **CI/CD Pipeline:** the build-time evaluation point where a violating artifact is blocked, and the review path the policy rules themselves are changed through.
- **Segmentation Policy:** among the rule sets expressed and enforced through this engine rather than through machinery of their own.

**Security Impact:** High

#### AP-2.19.1: Admission/Policy-as-Code Engine Deployment

**Description:** Deploy the policy engine into the pipeline and into the cluster admission path so that a single evaluation point decides whether a build artifact or a workload is permitted to proceed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The engine's own availability becomes a program dependency once admission depends on it, so the fail-closed or fail-open behavior when the engine is unreachable is a decision the PMO ISSE makes deliberately and documents rather than inheriting from a default.

Placing the engine at admission as well as in the pipeline matters because a workload can reach a cluster by paths the pipeline does not own, and an evaluation point only the pipeline enforces is one an operator can walk around.

#### AP-2.19.2: Policy Rule Authoring and Version Control

**Description:** Author the program's admission and deployment rules as policy code held in version control, reviewed through the same pull request process as application code, and tested against known-good and known-bad inputs before release.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping, since version-controlled, reviewed policy is what documents the tool's configuration and ensures the integrity of changes to it. It is tagged Automate as an instance of the named policy-as-code engineering practice rather than for any scan it performs.

Testing a rule against inputs it should reject as well as inputs it should permit is the step most often skipped, and a rule that permits everything is indistinguishable from a rule that is working until something bad is presented to it. Policy rule files belong on the sensitive path list Pre-Merge Sensitive Repo File Change Detection maintains.

#### AP-2.19.3: Policy Violation Blocking and Exception Workflow

**Description:** Configure the engine to block anything that violates policy, and define the exception path by which a documented, time-limited, approved waiver permits a specific violation without weakening the rule for everyone else.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3(1) (partial) mapping, both the prohibition and the recorded approval path the enhancement describes.

An exception is scoped to a named artifact or workload and carries an expiration, because the alternative a team under schedule pressure will otherwise reach for is a permanent relaxation of the rule itself, which converts one accepted risk into a standing one. It is tagged Automate for the blocking enforcement the engine performs, while the adjudication of an exception request is human work performed within that recorded path.

### AP-2.20: Threat Model Staleness Check

**Description:** Threat Model Staleness Check detects when an application's architecture has moved away from the threat model that was reviewed at its design gate. Compare architecture-affecting changes against the model of record, and alert the owning team and trigger a re-review when the divergence crosses the program's threshold or the model has simply aged past it. A threat model is only as good as its currency, and an unrevised model quietly becomes a record of an architecture the program no longer runs. Everything downstream of the trigger belongs to Application Threat Modeling, which performs the re-review under its own methodology and gate, while Security Requirements Definition reconciles any resulting requirement change.

**NIST Control Mapping:**

- **SA-11(2) (partial):** the enhancement is split across the framework by dimension. Application Threat Modeling owns the threat modeling practice for conventional application software. The vulnerability analysis dimension is held by the outcomes that execute what a model implies, namely API Security Testing through its Business Logic and Abuse Case Testing activity and the Artificial Intelligence domain's Training Pipeline Misuse/Abuse Case Testing. This outcome takes a narrower slice of the threat modeling dimension, claimed for keeping the model current as the system evolves, which is what makes the modeling obligation continuous rather than satisfied once at design review. Three outcomes hold that dimension and are tracked together, namely this outcome and Application Threat Modeling alongside the Artificial Intelligence domain's AI Threat Modeling. All five holders of the enhancement are tracked together before it can be treated as satisfied.
- **Declined:** CM-4 is deliberately not claimed even though the diffing resembles a change impact analysis. The framework scopes that control to the pre-change security impact analysis Asset Lifecycle Change Control performs for provisioned assets and the Authorization Management capability's Security Impact Analysis (SIA) performs for the authorized system. This outcome, on the other hand, analyzes an application design rather than a change to a deployed resource or system.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the diff runs against the program's own model repository and its own source, so it applies wherever the program develops the application.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **First-Party/Custom Application Code:** the trust boundaries, authentication paths, external interfaces, and data flows of the program's own applications, which are what the model of record describes and what the diff watches for divergence.

**Security Impact:** Moderate, because the outcome sustains a control rather than enforcing one, and Application Threat Modeling holds the mandatory design-gate obligation.

#### AP-2.20.1: Architecture-Change-to-Threat-Model Diffing

**Description:** Compare each change touching the application's trust boundaries, authentication paths, external interfaces, or data flows against the threat model of record, and record where the implemented architecture and the modeled one no longer agree.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Detection quality depends on the model repository Threat Modeling Tool Selection and Deployment established, because a diff needs a machine-readable model of record to compare against and a threat model kept as a diagram in a document cannot be one.

The change categories checked here are deliberately the same three the design-review gate scopes on, so that the same class of change triggers a first model and a revised one. It is tagged Automate for the tool-driven comparison that replaces an expectation that developers will notice their change invalidated a model.

#### AP-2.20.2: Staleness Alerting and Re-Review Trigger

**Description:** Alert the owning team and open a re-review item whenever the diff exceeds the program's divergence threshold or the model has gone unreviewed longer than the program's defined interval.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The age-based trigger exists to catch what the diff cannot, since an architecture can be overtaken by a changed threat picture without a single line of its own code moving. Both the divergence threshold and the maximum model age are documented program decisions recorded with the threat modeling methodology rather than tool defaults.

It is tagged Automate for the automatic evaluation and item creation, while the re-review it opens is human work performed under Application Threat Modeling.

### AP-2.21: Ephemeral/Isolated Build Environments

**Description:** Ephemeral/Isolated Build Environments makes every build run in a fresh, disposable environment that no previous build has touched and no subsequent build inherits. Provision containerized runners on demand for each job, enforce isolation between concurrently running builds, and destroy the environment and its filesystem when the job completes. A long-lived shared build host accumulates credentials, caches, and whatever the last compromised dependency left behind, and it turns one poisoned build into a foothold across every project that runs there afterward.

**NIST Control Mapping:**

- **CM-2(6) (partial):** the known image Ephemeral, Containerized Build Runner Provisioning provisions each job from is the build environment's own baseline configuration, which is defined, versioned, and maintained separately from the baselines the operational environment runs. That is precisely the development and test environment obligation the enhancement names. No other outcome in the framework claims the enhancement, and it is partial because the test environments a program stands up downstream of the build are provisioned by other outcomes rather than here.
- **SA-3(1) (partial):** the build environment is the preproduction environment the enhancement requires be protected commensurate with risk. This outcome supplies the isolation and disposability dimension of that protection, while Least-Privilege CI/Build Infrastructure Access supplies the access dimension and CI Credential and Secrets Management the credential dimension. Across the framework the enhancement is split four ways by environment class. This outcome holds the conventional software build runner. The Artificial Intelligence domain holds the other three, namely Secure Experimentation Environment for the interactive research workspace, Ephemeral, Containerized Training Environments for the automated training runner, and Secure Model Evaluation Environment for the post-training evaluation environment. All four are tracked together.
- **SC-39 (partial):** maintaining a separate execution domain for each build job is process isolation applied to the build system. It is cited at the base since neither the hardware separation nor the per-thread enhancement describes container-level job isolation. It is one of five environment-isolation claims on the control alongside those same three Artificial Intelligence domain outcomes and a fourth, Agentic Tool-Call/Action Output Validation's Sandboxed Tool-Call Execution Environment. These apply the identical reasoning to researcher workspaces, training jobs, evaluation jobs, and individually dispatched tool calls. The tool-call case is disjoint from the SA-3(1) four-way split above, since a tool-call sandbox at serving time is not a preproduction environment.
- **Declined:** SC-7(21) is deliberately not claimed. The framework's two existing claimants, Network Macro Segmentation and IT/OT Zone and Conduit Segmentation, isolate components at the network layer, while this outcome isolates concurrently executing processes on shared compute, which is a different mechanism that SC-39 names precisely.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** on-demand runner provisioning, job isolation, and teardown are properties of how the program operates its build fleet, which it does wherever it builds.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Container:** the disposable runner instances provisioned from a known image for each job and destroyed with their storage when the job ends.
- **CI/CD Pipeline:** the build system whose scheduling is configured so that no job executes on a runner a previous job has used and no two concurrent jobs can reach each other.

**Security Impact:** Moderate, since least-privilege CI access, short-lived CI credentials, and build provenance verification still limit what a persistent foothold on a shared builder can reach or ship.

#### AP-2.21.1: Ephemeral, Containerized Build Runner Provisioning

**Description:** Provision a fresh containerized runner from a known image for each build job, and configure the CI system so that no job ever executes on a runner a previous job has used.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) mapping. The runner image is itself a program artifact subject to this capability's scanning and hardening gates, since a runner built from an unscanned image reintroduces at the infrastructure layer exactly what the pipeline refuses at the application layer.

Persistent build caches are the usual exception teams request for speed, and where one is granted it should be content-addressed and read-only to the job rather than a writable directory the next build inherits.

#### AP-2.21.2: Build Environment Isolation and Teardown Enforcement

**Description:** Enforce that concurrent build jobs cannot reach each other's processes, filesystems, or networks, and that each environment and its storage are destroyed when the job ends whether it succeeded or failed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-39 (partial) mapping. Teardown on failure is the case that needs stating, because a failed job is the one an engineer wants to keep alive for debugging and is also the one most likely to have failed because something hostile ran in it.

Where debugging access to a failed environment is genuinely required, it belongs behind the same privileged access path the Identity domain governs, with the environment destroyed on a timer regardless. It is tagged Automate for the enforced isolation and unconditional teardown the platform performs rather than a human remembering to clean up.

### AP-2.22: Least-Privilege CI/Build Infrastructure Access

**Description:** Least-Privilege CI/Build Infrastructure Access constrains what the build system itself can reach, on the premise that a CI service account is one of the most powerful identities a program operates and is rarely treated that way. Scope every CI service account to the specific repositories, registries, and deployment targets its pipelines actually require, and review both those grants and the human administrative access to build infrastructure on a defined cadence. A pipeline that can deploy anywhere is a single credential away from being an adversary that can deploy anywhere.

**NIST Control Mapping:**

- **AC-6 (partial):** claimed for the least-privilege scoping of the non-person identities the build system authenticates as. It is an independent slice alongside the several AC-6 base claims the Identity domain already holds for human and workload access. The base control is cited because the enhancements that would otherwise apply address security-function authorization, non-privileged accounts, and privilege review rather than the scoping of a service identity to its pipeline's targets.
- **CM-5 (partial):** claimed for the logical access restrictions on who and what may change the system through the build path. That is exactly the change-access boundary the control names, and the build system holds more of it than any individual engineer. It is one of four slices of that base control. The others are the source branch surface the Certification to Field capability's Branch Protection Policy Report holds and the training platform control plane the Artificial Intelligence domain's Least-Privilege Training Infrastructure Access holds. The fourth is the runtime switch that capability's Application Rollback, Progressive Delivery, and Feature Flag Governance holds, and all four are tracked together.
- **CM-5(5) (partial):** claimed for the narrower obligation the enhancement names, namely limiting the privileges to change components on the operational path to production and re-evaluating those privileges on a defined cycle. The CM-5 base claim covers the general change-access boundary, while CM-5(5) covers the deployment-target privilege limitation CI Service Account Least-Privilege Scoping applies and the recurring re-evaluation Build Infrastructure Access Review performs.
- **SA-3(1) (partial):** claimed for the access dimension of protecting the build environment as a preproduction environment, following the split with Ephemeral/Isolated Build Environments and CI Credential and Secrets Management that outcome sets out.
- **Declined:** AC-6(7) is deliberately not re-claimed for the review activity. The framework scopes the privilege review obligation to Access Reviews' AC-6(7) (full) claim in the Identity domain, and the reviews this outcome performs are executed as campaigns within that machinery rather than as a competing claim.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the build system authenticates as a service identity and carries standing administrative access wherever it runs, so both the scoping and the recurring review apply in every environment the program builds in.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Application and Service Account Identity:** the CI service accounts whose grants are scoped per pipeline or per project in place of a shared organization-wide build identity.
- **CI/CD Pipeline:** the build platform whose pipelines hold those identities and whose human administrative access is reviewed alongside them.
- **Compute:** the build runners administrative access reaches, which can alter what every gate in this capability enforces.
- **Artifact/Model Registry:** the registries and artifact stores the service accounts are scoped against and whose administrative entitlements the review covers.

**Security Impact:** High

#### AP-2.22.1: CI Service Account Least-Privilege Scoping

**Description:** Scope each CI service account to the specific repositories, registries, artifact stores, and deployment targets its pipelines require, replacing shared organization-wide build identities with per-pipeline or per-project identities.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6 and CM-5 (partial) mappings. The single organization-wide build identity is the pattern worth naming as the thing being replaced, because it is both the default in most CI platforms and the reason a compromise of any one project's pipeline reaches every other project's targets.

Write access to a production deployment target is the grant that deserves the most scrutiny, and where a pipeline needs it, the short-lived credential model CI Credential and Secrets Management establishes is what should carry it. It is not tagged Automate because the deliverable is the scoping decision and its configuration rather than a check or gate that replaces manual review.

#### AP-2.22.2: Build Infrastructure Access Review

**Description:** Review the human administrative access to the CI platform, build runners, and artifact registries alongside the standing service account grants, and remove every entitlement the reviewer cannot justify against a current need.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This review is run as a campaign inside the Identity domain's Access Reviews machinery rather than as a separate process, which is why it opens no independent AC-6(7) claim and why its scope definition, assignment, and outcome actions follow that capability's activities.

Administrative access to the CI platform is privileged access in the fullest sense, since it can alter what every gate in this capability enforces, and it should be held through the privileged access path the Identity domain governs rather than as a standing role. The semi-annual cadence reflects the volatility of build infrastructure access relative to the annual application review cycle.

### AP-2.23: Signed/Verified Pipeline Definitions

**Description:** Signed/Verified Pipeline Definitions protects the pipeline configuration itself, so that the sequence of steps a build executes cannot be altered without detection. Sign pipeline-as-code definitions and verify those signatures before the CI system executes them, and detect any modification to a pipeline definition that did not arrive through the reviewed, signed path. Every gate in this capability is expressed as steps in a pipeline definition, which makes that file the shortest route to disabling all of them at once.

**NIST Control Mapping:**

- **CM-14 (partial):** claimed for the pipeline definition surface, since it prevents the CI system from executing a definition that has not been signed with a recognized key. This is the second of the capability's two CM-14 slices, tracked together with Image Signing, which holds the container image slice.
- **SA-10 (partial):** claimed for the developer configuration management the control requires. The pipeline definition is a configuration item whose changes have to be controlled for integrity and limited to approved changes. Signing plus verification is how that integrity is established for a file the build system reads on every run. The base control is cited because SA-10's enhancements address integrity verification of delivered software and firmware, hardware integrity, trusted generation and distribution, and mapping to a version-control system. None of those describes a build system verifying its own configuration item before executing it. The Artificial Intelligence domain's Signed/Verified Training Pipeline Definitions claims SA-10 partial on the same split for the training orchestrator's definitions, and the two are tracked together. The detection of an out-of-band modification this claim rests on complements Pre-Merge Sensitive Repo File Change Detection rather than duplicating it, since that outcome governs the reviewed path into the definition while this one covers changes that never used it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** signing, verification, and out-of-band modification detection act on a definition file the CI system reads, so they apply wherever the program operates a pipeline.
- **Cyber-Physical System (OT/ICS):** included because the subject is a pipeline definition file and a signature over it, neither of which depends on what the pipeline builds. Where the program builds control-system software through this pipeline, the definitions that build it are signed and verified on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **CI/CD Pipeline:** the pipeline definitions themselves, which express every gate in this capability as steps and are therefore the shortest route to disabling all of them at once.

**Security Impact:** Moderate, since branch protection and sensitive file change detection still route pipeline definition changes through review before they merge.

#### AP-2.23.1: Pipeline-as-Code Signing and Verification

**Description:** Sign each pipeline definition when it is approved, and configure the CI system to verify the signature against a recognized key before executing the definition, refusing to run an unsigned or invalidly signed pipeline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 and SA-10 (partial) mappings. It draws on the signing identity and key protection Signing Key Management and Infrastructure established rather than standing up a second signing arrangement. The same warning applies with more force here, since a key the CI system itself can use to sign a pipeline definition defeats the purpose of verifying one.

It is Level 2 because the mandatory obligation for controlling pipeline changes is met by the reviewed merge path and the sensitive-path review gate, while signing raises the assurance that what executes is what was reviewed.

#### AP-2.23.2: Unauthorized Pipeline Modification Detection

**Description:** Compare the pipeline definitions the CI system is actually configured to run against the approved, version-controlled definitions, and alert on any divergence that did not arrive through the reviewed merge path.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the change-integrity dimension of the outcome's SA-10 (partial) mapping. The divergence that matters most is a pipeline edited through the CI platform's own console or API rather than through the repository, because that path bypasses code review entirely and leaves no pull request for anyone to have flagged.

Alerts route into the Operate pillar's incident handling rather than to the pipeline owner alone, since an unexplained pipeline change is a build system integrity event and not a configuration drift item.

### AP-2.24: Build Provenance and Attestation (SLSA)

**Description:** Build Provenance and Attestation (SLSA) attaches to each artifact a signed statement of how it was produced, namely which source revision, which builder, which pipeline definition, and which inputs went into it. Generate that attestation as an output of the build itself, and verify it at the deployment gate so an artifact whose provenance is missing, unverifiable, or inconsistent with the expected builder is refused. Provenance turns the rest of this capability's controls into a claim that can be checked at deploy time, and neither it nor Image Signing substitutes for the other, since a signature establishes who produced the artifact while an attestation establishes how. The SLSA reference in the heading names the model the attestation format and its level definitions follow, and since the framework targets SLSA v1.0, whose Build track defines Build L1 through L3, select which of those levels the program is building toward rather than inheriting one and record that decision with the pipeline's other gate criteria.

**NIST Control Mapping:**

- **SR-4 (partial):** claimed for documenting and maintaining the provenance of how the artifact was produced. It is the third of the capability's three provenance slices alongside SBOM Generation and Enrichment, which covers what the artifact contains, and Base Image Lineage Report, which covers what it was built on top of. The three are tracked together.
- **SR-4(3) (partial):** verifying an attestation at the deployment gate is precisely the validation that a component is genuine and has not been altered, performed against the build's own signed statement rather than against a supplier's assurance. The enhancement's received framing reads as acquisition language on its face. However, the claim holds here because the deployment environment does receive the artifact it is verifying, from the program's own build system rather than from a supplier. That is the same relation the enhancement describes with a different counterparty on the sending side. The enhancement is split by artifact class and counterparty across four holders tracked together. These are this outcome for the program's own build output, the Artificial Intelligence domain's Model Provenance and Integrity Verification for an acquired checkpoint, and Trusted Internal Package Repository for a language-ecosystem package fetched from a public index. The fourth is the Data domain's Data Provenance and Lineage Verification for an ingested record validated at the point it is consumed.
- **Declined:** SR-4(4) is not claimed here. Its pedigree language is deliberately not stretched the way the received framing of SR-4(3) is, and it stays with Vendor SBOM Intake, where the software really was acquired.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** attestation generation is an output of the build platform and verification is a condition at the deployment gate, both of which the program operates wherever it builds and fields software.
- **Cyber-Physical System (OT/ICS):** included because the attestation records how a build ran and is generated by the build platform regardless of what the build produced. Where the program builds control-system software through this pipeline, that build emits and that gate verifies provenance on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **CI/CD Pipeline:** the build platform that emits the signed statement of source revision, builder, pipeline definition, and inputs, and the deployment gate that refuses an artifact whose attestation does not match what was expected.
- **Artifact/Model Registry:** the store in which the attestation travels with the artifact, so the provenance can be verified at admission rather than reconstructed.

**Security Impact:** Moderate, since image signing and artifact bundle integrity verification still prove an artifact came from the program's build, leaving provenance to prove how it was built.

#### AP-2.24.1: Build Provenance Attestation Generation

**Description:** Emit a signed provenance attestation as an output of every build, recording the source revision, the builder identity, the pipeline definition, and the inputs the build consumed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. The attestation has to be generated by the build platform rather than by a step inside the build, because a step the build itself controls can assert whatever the build was told to assert, which is the distinction that separates a meaningful provenance level from a self-reported one.

Its trustworthiness rests on the isolation Ephemeral/Isolated Build Environments provides, since an attestation produced on a runner a previous job could have tampered with describes a build nobody can vouch for.

#### AP-2.24.2: Provenance Verification at Deploy Gate

**Description:** Verify each artifact's provenance attestation at the deployment gate against the expected builder, source repository, and pipeline definition, and refuse any artifact whose attestation is absent, unverifiable, or inconsistent with those expectations.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4(3) (partial) mapping and is the point at which generated provenance becomes a control rather than metadata. Verification runs through the same admission engine Policy-as-Code Evaluation deploys, alongside the signature check Image Signing enforces, so an artifact has to satisfy both identity and production-history conditions before it is admitted.

Expectations are expressed as policy against the specific source repository and builder rather than as a general requirement that some attestation exist, since an attestation from an unexpected builder is exactly what a compromised pipeline would produce.

### AP-2.25: CI Credential and Secrets Management

**Description:** CI Credential and Secrets Management removes standing, long-lived credentials from the build system and replaces them with short-lived ones retrieved at the moment a job needs them. Issue ephemeral, workload-bound credentials to each pipeline run, and integrate the pipeline with the program's secrets vault so that no credential is written into pipeline configuration, environment variables held in the CI platform, or the repository. A static token in a CI configuration is a credential with no expiry, held by a system that logs verbosely and is read by everyone who can see the build. The vault, the workload identity federation, and the rotation machinery this outcome consumes are owned by the Identity and Data domains rather than provisioned here, while this outcome owns the pipeline's use of them.

**NIST Control Mapping:**

- **IA-5(6) (partial):** claimed for the protection of the build system's authenticators through vaulted storage and a lifetime short enough that a leaked credential expires before it is useful. It is an independent CI-scoped slice alongside the claim Secrets and Credentials Protection holds for non-person-entity secrets generally.
- **IA-5(7) (partial):** claimed for keeping unencrypted static authenticators out of pipeline configuration. It joins the group already tracked jointly against that enhancement, where Secret Scanning holds the source-repository prevention slice and the Identity domain holds detection, protection, and elimination.
- **SA-3(1) (partial):** claimed for the credential-handling dimension of protecting the build environment as a preproduction environment. This is the third dimension alongside the isolation and disposability dimension Ephemeral/Isolated Build Environments holds and the access dimension Least-Privilege CI/Build Infrastructure Access holds, on the split that first outcome sets out.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every pipeline authenticates to something wherever it runs, so both the short-lived credential issuance and the vault integration apply across the program's build footprint.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under IDE Security Tools.

**Affected Components:**

- **Cloud Workload/Native Platform Identity:** the workload-bound identity each pipeline run federates as, which is what replaces the stored token.
- **CI/CD Pipeline:** the build system whose definitions, platform variables, and repository are the places a credential must no longer be written into.

**Security Impact:** Moderate, because secret scanning catches credentials written into configuration, and least-privilege scoping bounds what any CI credential can reach.

#### AP-2.25.1: Short-Lived/Ephemeral CI Credential Issuance

**Description:** Issue each pipeline run a short-lived, workload-bound credential obtained through federation with the program's identity platform, so that the credential expires with the job rather than persisting as a stored secret.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(6) (partial) mapping and is what the least-privilege scoping in Least-Privilege CI/Build Infrastructure Access actually issues at runtime. Thus, the two are designed together, because a tightly scoped identity backed by a permanent token still leaves the token, and a short-lived token attached to an over-scoped identity still reaches everything.

Federation with the identity platform is preferred over vault-issued tokens where the target supports it, because it removes the bootstrap secret entirely rather than reducing it to one.

#### AP-2.25.2: CI Secrets Vault Integration

**Description:** Integrate the pipeline with the program's secrets vault so that every secret a job needs is retrieved at run time and none is written into pipeline definitions, CI platform variables, or the repository.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping and connects to the vault NPE Credential Vault Integration established rather than standing up a CI-specific store. The CI platform's own secret variable feature is the alternative worth rejecting explicitly, since it is better than a plaintext file but still leaves a long-lived secret held by the build system, visible to anyone who can edit a pipeline to print it.

Masking secrets in build logs is a necessary complement and not a substitute, since a masked value that a job base64-encodes before printing is no longer masked. It is not tagged Automate because the deliverable is the integration path itself rather than a scan or gate replacing manual review.

## AP-3: Testing and Continuous Delivery

Testing and Continuous Delivery begins where the build ends, with a finished artifact and somewhere to run it. Source analysis can only report what code appears to do, while a running instance shows what it actually does. The capability's outcomes stand up the dynamic, protocol-level, and adversarial testing the program performs against a deployed or deployment-like target. They also govern what data those test environments may hold, and they settle whether the artifact meets the application-layer security checklist it is scored against before promotion. Everything here happens after a promotable artifact exists and before it is fielded. This is what separates the capability from the build-time scanning of Development and Continuous Integration and from the release decision Certification to Field makes on the result.

### AP-3.1: Test Data Management and Preproduction Data Controls

**Description:** The quickest way to make a test environment realistic is also the quickest way to put operational data somewhere carrying none of production's protections, and the pressure to do it comes from the testing this capability itself requires. Produce the datasets lower environments run on by masking, tokenizing, or synthesizing the fields the program has classified as sensitive. Additionally, require a recorded approval, a bounded retention period, and a disposal step before any live or operational data is permitted into a preproduction environment at all. An environment that was never authorized to hold operational data does not become authorized because a test needed it.

**NIST Control Mapping:**

- **SA-3(2) (partial):** the only claim of the enhancement in the framework, which this outcome performs element for element, namely approving, documenting, and controlling the use of live data in preproduction environments. It is partial because the enhancement reaches every preproduction environment the program operates, while this outcome covers the application testing environments this capability's outcomes run against. The infrastructure staging environment the Device and Infrastructure domain's Pre-Implementation Change Testing and Validation maintains and the Artificial Intelligence domain's evaluation environments are the remaining populations. That residual is recorded under the Control Mapping Methodology's gap identification step rather than treated as covered here. Two of this capability's own outcomes are the reason the obligation is live rather than theoretical. Fuzz Testing's harness is most effective on a corpus drawn from real traffic, and DAST's Authenticated Scan Configuration depends on seeded data and scan accounts. Both routes end in operational content sitting in an environment with weaker controls unless this outcome intervenes first.
- **Declined:** SA-15(9) addressed the use of live data in earlier revisions and is withdrawn in SP 800-53 Rev 5, with its content incorporated into SA-3(2), which is why the claim is cited there rather than under the SA-15 family. SA-3(1) is not reopened, because Least-Privilege CI/Build Infrastructure Access holds protecting the preproduction environment itself under the split it records with Ephemeral/Isolated Build Environments and CI Credential and Secrets Management. This outcome's subject is what data may be placed in such an environment rather than how the environment is defended. PM-25, SI-12(2), and SA-15(12) are all deliberately not claimed even though each addresses minimizing personal information in test and development data. The Data domain's Data Management Plan (DMP) holds the minimization determination through Data Minimization Requirement Definition and is stated there to be the framework's single holder of it. Thus, this outcome implements that determination for application testing environments rather than issuing a competing one. What counts as sensitive and therefore requires masking is not decided here either. Instead, it is read from the Data domain's Data Discovery, Labeling, and Classification, so a reclassification propagates into the masking rules rather than having to be made twice.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the masking pipeline and the approval workflow both apply wherever the program stands up a preproduction environment for the testing this capability's other outcomes run.
- **Cyber-Physical System (OT/ICS):** included because the mechanism is a governance decision plus a transformation applied to whatever is loaded into a test environment, which is indifferent to what the software under test controls. A control-system test bed populated with real process history is precisely the case the enhancement was written for.
- **Air-Gapped/Isolated:** included, and this is where the pressure is greatest. An isolated enclave frequently holds the only copy of the operational data and offers no lower-classification environment to move a masked extract into, which makes the approval path the operative control rather than the masking.

**Affected Components:**

- **Database Service:** the test databases the masked, tokenized, and synthesized datasets are loaded into, and the place operational content lands whenever a live-data authorization is granted.
- **First-Party/Custom Application Code:** the application under test, whose schema and joins the generated datasets have to preserve referential integrity against to stay usable.
- **Compute:** the preproduction environment's hosts, whose access model, encryption, logging, and network exposure are what an approval is actually conditioned on.

**Security Impact:** High

#### AP-3.1.1: Masked and Synthetic Test Data Generation

**Description:** Generate the datasets lower environments run on by masking, tokenizing, or synthesizing every field the program's data classification marks as sensitive, preserving referential integrity and value distribution so the result remains usable for testing without carrying the original content.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the control dimension of the outcome's SA-3(2) (partial) mapping, since the reliable way to control live data in a preproduction environment is to remove the need for it. Referential integrity across tables and services is what decides whether the masked set gets used or quietly abandoned. A dataset that breaks the application's own joins sends the team straight back to a production copy, and the failure is silent since nobody records why they stopped using it.

Masking has to be irreversible in practice as well as in intent. A format-preserving transform applied to a small or low-entropy field, such as a postal code, a date of birth, or a status flag, is re-identifiable by anyone holding the same reference data, so those fields are generated rather than transformed. Where a defect can only be reproduced against production data, the correct path is the sibling approval workflow rather than an exception to masking. The pipeline that produces the masked set runs on a schedule so the data does not drift so far from the production schema that it stops exercising current code. It is tagged Automate because the generation runs as a pipeline over the source data rather than as an extract someone prepares by hand.

#### AP-3.1.2: Live Data Use Approval and Preproduction Handling Workflow

**Description:** Require a recorded approval before any live or operational data enters a preproduction environment, capturing the approving authority, the data classes involved, the environment and the controls it actually enforces, the authorized retention period, and the disposal step that ends the authorization.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the approve-and-document dimension of the outcome's SA-3(2) (partial) mapping. The expiration is the field that makes the record a control rather than a formality, because live data placed in a test environment for a single reproduction is otherwise still there years later. By then it has been replicated into every snapshot, backup, and refreshed clone of that environment, and no one ever decided it should be.

Approval is conditioned on the receiving environment rather than on the request. In other words, the environment's access model, encryption, logging, and network exposure are stated in the record and are what the approver is actually approving, and where they fall short of the source system's, the answer is a masked extract instead. Disposal is verified rather than asserted, following the position Audit Finding Remediation and Rotation takes toward exposed credentials, since the copies that matter are the derived ones the requester did not make. A refusal is a legitimate outcome and should be recorded as such, because a workflow that has never declined a request is a logging mechanism rather than an approval.

### AP-3.2: DAST

**Description:** DAST attacks the running application from the outside, exercising it over HTTP the way an anonymous and then an authenticated client would rather than reading the source that produced it. Integrate the dynamic scanner into the CD pipeline so that every candidate build is scanned against a deployed instance, configure it to reach the post-login functionality where most of the application's real attack surface lives, and set the severity thresholds and remediation clock its findings are worked against. This is the deployed-artifact counterpart to the build-time analysis SAST performs, and since the two reach different classes of flaw, neither substitutes for the other. A result is only as good as the target it ran against, so scan the artifact the pipeline is about to promote in an environment configured the way the fielded one is, rather than a developer instance carrying debug settings and seeded data the real system will not have.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed at the base for what the control requires beyond any single technique, namely a plan for the testing and evaluation performed, a defined depth and coverage for it, and the correction of the flaws it finds. That dimension is discharged across this capability rather than by one outcome. It runs through Finding Triage and Remediation SLA here, Findings Remediation Tracking and Validation and Retest/Closure Verification under Penetration Testing, and Crash/Finding Triage and Remediation Workflow under Fuzz Testing. The claim is anchored on this outcome because it is the capability's standing every-build test and the one whose remediation clock the others adopt. It is a further subject slice of the base alongside the five attack-class slices the Artificial Intelligence domain's Validation and Continuous Delivery capability holds, and all of them are tracked together. It is partial for two reasons. First, the enhancements naming specific techniques are claimed separately by the outcomes that perform them. Second, SA-11(3) and SA-11(7), independent verification of the evidence and verification that the testing scope was complete, have no claimant in this capability, a residual the Artificial Intelligence domain's Validation Report Review already records from its own side.
- **SA-11(8) (partial):** the run-time verification of application behavior the scanner performs against a deployed instance. It is one of three members of the enhancement's technique-and-subject split alongside Fuzz Testing, which drives malformed input into an application's own parsers, and the Artificial Intelligence domain's Training Pipeline Fuzz Testing, which takes the training pipeline's ingestion path. All three are tracked together.
- **SA-11(9) (partial):** carried by Interactive Application Security Testing (IAST) Instrumentation, and no other outcome in the framework claims the enhancement. That activity performs the enhancement's own named subject, which is interactive analysis of the running application by tooling operating inside the process, identifying flaws and documenting what it found. It is partial because the domain's scope is server-side software and because the instrumentation depends on a language runtime the tooling supports. Thus, applications on unsupported runtimes are recorded as a residual under the Control Mapping Methodology's gap identification step rather than treated as covered.
- **RA-5 (partial):** the deployed-application scanning surface. It is an independent slice alongside the pre-deployment image scanning Container Scanning holds, the live host scanning Endpoint Detection holds, and the component-review slice Dependency Review holds. Further slices are the ML dependency surface the Artificial Intelligence domain's AI Dependency Vulnerability Scanning holds, the operating retraining pipeline that domain's Automated Retraining Pipeline Security Assessments and Patching holds, and the prioritization dimension Vulnerability and Patch Management holds. The base control is cited for the same reason those slices cite it, since RA-5's enhancements address update cadence, breadth and depth, privileged scanning access, and trend analysis rather than the scanning surface a scan establishes.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the scan runs from the pipeline against an instance the program deploys itself, so it needs no reachability beyond the environment the candidate build is promoted through, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** excluded for a reason specific to this outcome's mechanism rather than a blanket capability position. The scanner drives HTTP against a deployed instance and needs a web or API surface to crawl and attack, which control logic executing on a controller does not present. Applicability across this capability is mixed rather than uniform, and the sibling outcomes cite this basis only where their own mechanism is similarly bound to a container image or a web protocol. The outcomes whose mechanism is a scoped human engagement or a harness driving input into the program's own parsers include Cyber-Physical System (OT/ICS) and record their own basis for it.

**Affected Components:**

- **First-Party/Custom Application Code:** the deployed application the scanner crawls and attacks over HTTP, and where every confirmed finding is corrected.

**Security Impact:** Moderate, since SAST, API security testing, and penetration testing still cover much of the same attack surface from the source and from a human adversary.

#### AP-3.2.1: DAST Tool Integration Into CD Pipeline

**Description:** Wire the dynamic scanner into the CD pipeline so that each candidate build is deployed to a scan target and exercised automatically before it can be promoted toward production.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(8) and RA-5 (partial) mappings, since the scan run against a deployed instance is what both citations rest on.

Scan duration is the constraint that decides whether the integration survives contact with the pipeline, because a full crawl and attack of a large application does not fit inside a normal deployment window. The workable pattern is a bounded scan on every build and a full scan on a scheduled cadence, rather than a choice between an unusable pipeline and no scan at all.

#### AP-3.2.2: Interactive Application Security Testing (IAST) Instrumentation

**Description:** Instrument the deployed scan target with an interactive analysis agent so the dynamic scan's traffic is observed from inside the running process, reporting the code path, data flow, and query each request actually reached rather than only the response it produced.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(9) (partial) mapping, the enhancement SP 800-53 Rev 5 writes specifically for interactive application security testing. It also carries part of the outcome's SA-11(8) (partial) mapping, since the analysis runs against instrumented code executing under real input rather than against responses observed from outside, which is the dynamic code analysis the earlier enhancement names. It answers the standing objection to each of its two neighbors from opposite directions. A static finding asserts that untrusted input can reach a dangerous sink, and instrumentation observes whether it did. A black-box scan is bounded by what the crawler reached, while instrumentation reports which paths the same traffic exercised and which it never touched, a coverage measurement neither tool produces alone. SA-11(1) is not reopened, since static analysis is SAST's claim and the instrumentation here observes execution rather than reading source.

The agent belongs in the test environment's build and never in the artifact promoted for release, which is the same separation Fuzz Testing Tool Integration draws for its coverage-instrumented build. It is worth stating because an agent left in a fielded release is both a performance cost and an in-process attack surface the certification gate never evaluated. It is distinct in purpose from Operations and Continuous Monitoring's Runtime Application Self-Protection (RASP), where similar instrumentation is deployed to the fielded application to refuse requests rather than to a test target to produce findings.

Runtime support is the practical constraint on adoption, since the agent depends on a language runtime the vendor instruments, and a program whose stack is unsupported records that fact rather than leaving the activity open. It is Level 3 because the mandatory dynamic testing obligation is met by the outcome's pipeline-integrated scan, and it rises to Level 1 wherever the tailored baseline includes SA-11(9), since the instrumentation is then the control rather than an improvement on it. It is tagged Automate because the agent reports continuously alongside that scan without a separate review step.

#### AP-3.2.3: Authenticated Scan Configuration

**Description:** Configure the scanner with credentials, session handling, and coverage for each of the application's user roles so that the functionality behind the authentication boundary is exercised rather than only the pages an anonymous client can reach.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** An unauthenticated scan of an application whose function sits almost entirely behind a login returns a clean result about the small part of it an attacker was never going to bother with. Session handling is where this configuration fails silently, because a scanner that loses its session partway through a crawl keeps reporting results, and the lost coverage is invisible unless the program verifies that authenticated views were actually reached.

Scan accounts are non-person entities issued through the Identity domain's credential machinery and scoped to the test environment, since a scanner holding a production credential is an attack path of its own. It is not tagged Automate because the deliverable is the scanner's configuration rather than a scan or gate that displaces manual review, and the cadence is event-driven because the configuration is revised when the application's authentication flows or roles change.

#### AP-3.2.4: Finding Triage and Remediation SLA

**Description:** Set the severity-tiered timeframes a confirmed dynamic finding must be corrected within, triage each result to separate real findings from scanner noise, and track every confirmed finding to closure against that clock.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The timeframes set here are the application-testing instance of the schedule the Vulnerability and Patch Management Plan (VPMP) already establishes rather than a competing clock, so the program adopts those tiers and documents only the deviations its release cadence requires.

Triage is not a maturity step the program grows into. Dynamic scanners report reflected content, error-page differences, and version banners that are not vulnerabilities, and a queue nobody trusts gets worked at the speed of a queue nobody trusts. A confirmed finding that cannot be corrected within its tier is dispositioned through the Exception and Risk Acceptance Workflow under Vulnerability and Patch Management rather than left to age.

### AP-3.3: Application Security and Development (ASD) STIG Compliance

**Description:** Application Security and Development (ASD) STIG Compliance holds the program's application to DISA's application-layer security requirements and demonstrates conformance before the artifact is fielded. Map each applicable STIG requirement to the concrete application control, setting, or design element that satisfies it, evaluate the checklist automatically against every candidate build, and correct the findings the CD gate refuses to promote past. The mapping is what makes the checklist assessable, since a requirement with no named implementation behind it is an open finding no matter how the application behaves.

**NIST Control Mapping:**

- **CM-6 (partial):** the base control's requirement that the settings be established and that deviations be identified, documented, and approved, which the checklist mapping and the gate's exception path supply. This is the application-layer slice. It is distinct in subject from the operating system, compute, and platform-service baselines Baseline Configuration Standards holds and from the end-user-device verification Device Compliance performs. It is also distinct from the container and orchestration benchmark Container Hardening Verification checks and from the declared infrastructure IaC Scanning evaluates. The ASD STIG governs how the application itself is built and configured, which none of those reach.
- **CM-6(1) (partial):** the automated verification of configuration settings the checklist evaluation performs, which is the application-layer slice of the enhancement just as the citation above is of the base. The claim is split across the two citations the same way Container Hardening Verification splits its own.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the checklist is mapped, evaluated, and gated against the program's own build and its deployed configuration wherever that build runs, requiring no reachability outside the pipeline.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under DAST.

**Affected Components:**

- **First-Party/Custom Application Code:** the application whose controls, settings, and design elements each STIG requirement is mapped to and scored against.

**Security Impact:** Moderate, since most of the checklist's technical requirements are also enforced by the scanning, hardening, and runtime baseline gates elsewhere in this domain.

#### AP-3.3.1: ASD STIG Checklist Mapping to Application Controls

**Description:** Map every applicable ASD STIG requirement to the specific application control, configuration setting, or design element that satisfies it, and record each requirement the application cannot meet with its justification and compensating control.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the settings-establishment and deviation-documentation dimensions of the outcome's CM-6 (partial) mapping. Mapping to a named implementation rather than to an assertion of compliance is what lets the checklist survive assessment, because "the application validates input" is not evidence while a reference to the numbered requirement Control-to-Requirement Traceability Mapping already maintains is. Thus, the mapping should reconcile against that requirement set rather than standing up a parallel one.

Requirements that do not apply are dispositioned here with a written rationale rather than left blank, since an unanswered item and a justified not-applicable one look identical in a scan result and entirely different to an assessor. The cadence is event-driven because a new STIG release or a change to the application's architecture is what triggers a remapping, not a calendar.

#### AP-3.3.2: Automated STIG Compliance Scanning

**Description:** Evaluate the automatable subset of the ASD STIG checklist against every candidate build and its deployed configuration, emitting a machine-readable result that carries an explicit not-evaluated status for the manual-review items and that the pipeline gate and the program's compliance reporting both consume.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. The Level of Effort is High because DISA publishes no SCAP content for the ASD STIG, so there is no benchmark to hand a compliance scanner. Instead, each automatable requirement becomes a check the program writes against its own stack and maintains across STIG releases, which is a build rather than a configuration.

The machine-readable format matters as much as the evaluation, because the same output has to serve the gate, the finding register Operations and Continuous Monitoring keeps, and the Manage pillar's technical compliance aggregation. A result that exists only as a rendered report is retyped into each of them with a transcription error at every hop. Manual-review items do not disappear because the evaluation is automated, since they are dispositioned through the checklist mapping. A program that counts them as passing because the tool could not evaluate them has automated a false result rather than a control.

#### AP-3.3.3: STIG Finding Remediation Within CD Gate

**Description:** Set the finding severity at which the CD pipeline refuses to promote the artifact, and correct or formally exempt every finding at or above that line before deployment proceeds.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Halting the promotion matters more than recording the failure, because deployment is the last point at which an open finding is cheaper to fix than to carry. An artifact that reaches production takes its findings into the ATO package and into the register STIG Risk Tracking maintains, where the same defect becomes a POA&M item with a milestone instead of a build that gets corrected. The threshold is a documented risk decision the PMO ISSE owns rather than a tool default, and it belongs alongside the program's other gate criteria so an assessor can see what the pipeline was configured to allow through.

An accepted deviation is recorded with its justification, approving authority, compensating control, and expiration in the deviation record ASD STIG Checklist Mapping to Application Controls maintains, rather than accommodated by lowering the threshold. This follows the same waiver discipline Hardening Exception and Waiver Tracking applies to the container benchmark. A STIG finding is a departure from a configuration benchmark, which is what keeps it on that path. On the other hand, a vulnerability or test finding the program decides to field with is a risk acceptance instead, and it routes to the Exception and Risk Acceptance Workflow under Vulnerability and Patch Management like every other finding acceptance in this domain. It is tagged Automate because the gate refuses the promotion without a human deciding each time.

### AP-3.4: API Security Testing

**Description:** An API exposes the program's data and operations directly, without the user interface that shapes how everyone else reaches them, and API Security Testing exercises that surface on its own terms. Drive test cases from the application's published schema so that every declared operation, parameter, and response is attacked as an authorized client, as an unauthorized one, and as one sending input the contract does not permit. Cover the four failure modes this surface produces most reliably, namely authorization enforced at the endpoint but not at the object, throttling that never engages, input that reaches a query, a command, or a parser unvalidated, and a workflow whose steps can be reordered, replayed, or skipped without any single request being malformed.

**NIST Control Mapping:**

- **SA-11(2) (partial):** the enhancement's vulnerability analysis dimension, carried by Business Logic and Abuse Case Testing, which takes the threat models Application Threat Modeling produces and executes the abuse cases they imply against the running application. No other conventional application outcome in the framework claims that dimension, and the outcomes holding the enhancement's threat modeling dimension each point to it from their own side. It is held here because the enhancement obliges the program to perform the analysis and then conduct the testing and evaluation that analysis calls for, which modeling alone does not discharge. It is one of two subject slices of that dimension, alongside the Artificial Intelligence domain's Training Pipeline Misuse/Abuse Case Testing, which executes what an ML threat model implies against the training pipeline, and the two are tracked together.
- **SA-11(6) (partial):** the review of exposed interfaces that schema-driven testing performs, which enumerates every declared operation and the authorization each one is supposed to enforce. It is partial rather than full because the enhancement also reaches interfaces the schema never declares. Runtime discovery of those belongs to Runtime API Inventory and Governance in Operations and Continuous Monitoring, which this outcome supplies a pre-deployment view to rather than duplicating.
- **SI-10 (partial):** the pre-deployment verification that the application's own input validation rejects malformed and injected input. It is an independent slice from the runtime edge filtering Web Application Firewall applies to the same request classes, since the two are the test and the enforcement of one property rather than two claims on the same work. The base carries the malformed-input and contract-violation cases the schema-driven and abuse-testing activities drive, which no SI-10 enhancement describes more precisely than the base's check-the-validity-of-inputs intent.
- **SI-10(6) (partial):** the injection subset specifically, since establishing that a SQL, command, template, or deserialization payload does not reach an interpreter is the enhancement's prevent-untrusted-data-injections obligation verified in the application rather than asserted about it. The base and the enhancement are split here by what each covers rather than on the basis Web Application Firewall records for its own claim. That outcome retains the base for general edge filtering while claiming SI-10(5) and SI-10(6) alongside it for the approved-format API policy and the injection rule sets it configures.
- **Declined:** authorization abuse testing opens no AC-3 or AC-6 claim, since it verifies enforcement the Identity domain's outcomes establish rather than establishing any of it. A broken-object-authorization result is an application defect routed to the application's own remediation rather than an identity control failure. Rate limiting testing likewise verifies rather than re-claims the SC-5-family availability protections Network and Environment holds.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the schema-driven harness and the human-designed abuse cases are both executed against an instance the program deploys itself, so the testing applies wherever it fields an API, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under DAST.

**Affected Components:**

- **API/Interface Contract:** the published schema every test case is generated from and the deployed API surface each case is driven against, including the divergences between the two the testing exists to surface.

**Security Impact:** Moderate, since DAST, the WAF's API schema validation, and penetration testing still exercise much of the API surface.

#### AP-3.4.1: API Schema/Contract Security Testing

**Description:** Generate and execute security test cases directly from the application's OpenAPI or Swagger definition so that every declared operation, parameter, and response is exercised, and flag each divergence between the deployed API's actual behavior and the contract it publishes.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(6) (partial) mapping. Divergence from the contract is the finding worth chasing rather than a documentation defect. An endpoint that accepts a parameter the schema does not declare, returns a field it does not document, or answers without appearing in the schema at all is an interface nobody reviewed, and the contract is the only artifact that makes its absence noticeable. Generating cases from the definition is also what keeps coverage current, since an API that gains an operation without gaining a test is the ordinary way test coverage decays.

Scope is not limited to OpenAPI even though the tooling assumes it, and a program fielding a GraphQL endpoint or a gRPC service owes test classes an OpenAPI-driven generator will never emit. GraphQL needs checks on whether introspection is exposed in the fielded configuration, and whether query depth, complexity, and alias batching are bounded so that one request cannot cost the server a denial of service. It also needs checks on whether authorization is enforced at the field rather than only at the entry resolver, and whether batched mutations can be composed into an operation the API would refuse if it were sent alone. gRPC needs a check on whether server reflection is exposed. It has no schema-driven scanner coverage at all until the proto descriptor is supplied to the tooling, which is what turns its methods from opaque HTTP/2 paths into an enumerable operation set the way an OpenAPI document already does.

#### AP-3.4.2: Authentication/Authorization Abuse Testing

**Description:** Attempt each API operation as an unauthenticated client, as an authenticated client holding lower privilege, and as one requesting another user's or tenant's objects, and record every request the API serves that it should have refused.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Object-level authorization is the failure this activity exists to find and the one tooling is worst at, because a scanner can establish that an endpoint requires a token while only a case built with knowledge of which identity owns which object can establish that the endpoint hands that object to the wrong holder of a valid one.

The cases are therefore designed from the application's authorization model and refreshed when that model changes, which is why the cadence is event-driven, and it is not tagged Automate because the cases are human-designed even where a harness executes them. Results are application defects worked under the same clock Finding Triage and Remediation SLA sets for dynamic findings.

#### AP-3.4.3: Rate Limiting and Injection Testing

**Description:** Send request volumes above the API's declared limits and payloads carrying SQL, command, template, and deserialization injection patterns into every parameter the schema exposes, and record where throttling fails to engage or a payload reaches an interpreter.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 and SI-10(6) (partial) mappings and tests the application's own validation rather than the edge filter in front of it. That is why the payloads are sent to the application directly and not through the Web Application Firewall, since a payload the WAF absorbs says nothing about whether the application would have executed it, and the WAF is a compensating layer rather than the control under test.

Rate limiting is tested for engagement and for behavior on engagement, since a limiter that returns a distinguishable error, discloses its threshold, or counts per connection instead of per identity is only partly a limiter. Volume testing runs against a test environment on a schedule the program controls, because an uncoordinated throughput test against a shared environment is indistinguishable from the denial of service it is checking for.

#### AP-3.4.4: Business Logic and Abuse Case Testing

**Description:** Derive test cases from the threat models Application Threat Modeling produces and execute them against the running application, exercising step reordering and skipping, concurrent and replayed submission of a multi-step approval, and manipulation of the quantity, price, and state values the workflow assumes only it can set.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(2) (partial) mapping for the enhancement's vulnerability analysis dimension, which no other outcome in the framework holds for conventional application software, and it is the only point in this capability where a threat model produces a test rather than a backlog item. The flaws it reaches share the property that puts them beyond every other tool here, namely that each individual request is well-formed, correctly authenticated, and authorized for the identity sending it. As a result, a pattern-driven scanner, a schema-driven harness, and a fuzzer sending malformed input all find nothing, because what is defective is the sequence, the timing, or an assumption the code never states.

The recurring cases generalize across applications and are worth naming for that reason. They include a step skipped by requesting the one after it directly, and a state transition performed twice concurrently so a balance, quota, or approval is consumed once and counted twice. They also include an approval replayed after the condition it approved has changed, and a client-supplied value the server recomputes nowhere.

Its relationship to Penetration Testing is coverage rather than duplication. An annual engagement samples this class opportunistically inside a fixed budget, while these cases are designed once from the program's own models and re-run whenever the workflow changes, which is why the cadence is event-driven rather than annual. It is not tagged Automate for the reason the framework excludes human-led analysis generally, since the design of each case is the work even where a harness replays it. It is Level 2 because the enhancement it carries lies outside the Moderate reference baseline, though a program whose baseline includes that enhancement treats the activity as mandatory, since no sibling activity discharges the testing obligation.

### AP-3.5: Penetration Testing

**Description:** Penetration Testing puts a skilled human adversary against the fielded system under agreed rules of engagement, to reach the chained, business-logic, and assumption-level weaknesses no scanner is built to reason about. Define the target set, rules, and cadence for each engagement, carry every finding through remediation with an owner and a date, and confirm closure by retest instead of by the developer's assertion that the issue is fixed. A test whose findings are recorded and never retested has measured the system once and improved it not at all. These engagements are commissioned against a scope the program itself defined, which distinguishes them from the researcher-reported findings Vulnerability Disclosure Program handles, since those arrive unscheduled and from outside the program.

**NIST Control Mapping:**

- **CA-8 (full):** maps onto this outcome part for part. Penetration Test Scoping and Scheduling establishes the frequency and the systems tested, while the tracking and retest activities carry the corrective action through which the control's results become useful. No other outcome in the framework claims the control, so this outcome holds it whole rather than taking a slice. Findings enter the program's plan of action through the Manage pillar's Plan of Action and Milestones (POA&M) outcome rather than a register kept here. A finding that cannot be remediated is dispositioned through the Exception and Risk Acceptance Workflow (Vulnerability and Patch Management).
- **CA-8(1) (partial):** the requirement that the testing agent be independent of the organizations that built and operate the system, which the scoping activity establishes. The contractual mechanics of engaging an external assessor run through the Manage pillar's third-party and supply chain governance rather than being negotiated here.
- **SA-11(5) (partial):** the developer penetration testing dimension. This outcome covers the testing the program commissions against the system it fields, while the equivalent obligation on a performer for the software it delivers is flowed down contractually through the Manage pillar. It is one of three subject slices of the enhancement. The other two are the Artificial Intelligence domain's Red Teaming, which holds the exercise against the model and its serving scaffolding, and its Red-Team Findings Sign-Off, which holds the disposition of what that exercise produced. All three are tracked together.
- **Declined:** CA-8(2) is deliberately not claimed, since a red team exercise is an adversary-emulation campaign measuring detection and response, which is the Operate pillar's subject rather than a scheduled assessment of an application. CA-8(3) is not claimed because it covers facility testing the PSO owns.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a scoped human engagement against the fielded system applies wherever the program fields it, an isolated enclave included, where the tester works from inside the enclave under the same rules of engagement.
- **Cyber-Physical System (OT/ICS):** included because the mechanism is a scoped human engagement rather than a tool bound to a protocol. Where the program builds control-system software through this pipeline, that software is a legitimate target and is tested under rules of engagement its asset owners agree to. The physical consequence of a live test is exactly what those rules exist to bound. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **Application/API:** the fielded application and its interfaces the engagement is scoped against and the attack paths are driven through.
- **Compute:** the hosts a tester reaches once the application yields, since the pivot and escalation paths are exactly the chained weaknesses a scanner is not built to reason about.
- **Identity Platform:** the authentication and authorization machinery against which the credential-theft techniques the rules of engagement permit or forbid are exercised.

**Security Impact:** Moderate, since the automated scanning and testing gates cover most individual flaw classes, leaving human testing to reach chained and assumption-level weaknesses.

#### AP-3.5.1: Penetration Test Scoping and Scheduling

**Description:** Define the target set, rules of engagement, permitted techniques, and testing frequency for each engagement, and schedule tests so that a major release or architecture change is followed by one rather than covered by an expired result.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the frequency and target dimensions of the outcome's CA-8 (full) mapping and the independence requirement of its CA-8(1) (partial) mapping. The rules of engagement decide whether the result is worth what it costs. A scope that excludes production, forbids the credential theft a real adversary would attempt, and rules out the third-party integrations the application depends on has measured a system the program does not operate.

The annual cadence is a floor rather than the plan, since a release that changes the authentication model or exposes a new external interface has already invalidated the last test's conclusions about that surface. It is not tagged Automate for the reason the framework excludes human-led assessment work generally, because the deliverable is a scoped engagement rather than a tool-driven check.

#### AP-3.5.2: Findings Remediation Tracking and Validation

**Description:** Convert every accepted penetration test finding into a tracked item carrying an owner, a severity, and a remediation date, and validate each proposed fix against the technique that produced the finding rather than against its written description.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the corrective-action dimension of the outcome's CA-8 (full) mapping, since the control is satisfied by what the program does with the result rather than by having commissioned the test. A finding that cannot be closed within the program's remediation timeframes becomes a POA&M item through the Manage pillar rather than aging inside a test report, and the tracked item is where those two records are joined.

A penetration test finding usually names one exploited instance of a pattern, so the tracking should record whether the program fixed the instance or the pattern, because fixing only the instance leaves the next engagement to find the same weakness at a different endpoint.

#### AP-3.5.3: Retest/Closure Verification

**Description:** Have the tester re-execute the original attack path against the remediated system, and close the finding only on a documented failed exploitation attempt.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Retest by the original tester is worth its coordination cost because the person who found the path knows which of its preconditions the fix had to remove, and a fix that blocks the exact request sent during the test while leaving the underlying weakness reachable by a variant is the usual result when closure rests on code review alone.

The failed attempt is the evidence, because a closure record stating that a finding was remediated, without stating what was retried and what happened, is an assertion rather than a verification. Where a finding is closed by compensating control instead of by fix, the retest establishes what that control actually blocks, which is the input the risk acceptance decision needs.

### AP-3.6: Fuzz Testing

**Description:** Fuzz Testing drives malformed, mutated, and unexpected input into the application's parsers, deserializers, and interfaces until something crashes, hangs, or corrupts state, reaching failure modes that cases written from the specification never produce. Stand up coverage-guided fuzzing against the targets that consume untrusted structured input, seed it with a corpus representative of real traffic, and run it continuously rather than as a one-time campaign. Treat every crash as a defect with a reproducer attached, and assess exploitability before the defect is prioritized.

**NIST Control Mapping:**

- **SA-11(8) (partial):** the malformed-input slice of the enhancement, whose SP 800-53 Rev 5 discussion names fuzz testing directly as a dynamic analysis technique. DAST exercises the running application over its normal protocol surface, while the Artificial Intelligence domain's Training Pipeline Fuzz Testing takes the training pipeline's ingestion path, and all three are tracked together.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the campaign runs off-target against a harness built around the program's own code, so it applies wherever that code is built and needs no reachability beyond the build environment.
- **Cyber-Physical System (OT/ICS):** included because the mechanism is a harness driving input into a parser the program wrote, which exists in source and can be fuzzed off-target regardless of what the compiled software eventually controls. Control-system software is also disproportionately the case this outcome's Security Impact calls High, because it parses binary formats, implements its own protocols, and links native code. The firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **First-Party/Custom Application Code:** the parsers, deserializers, and protocol decoders the harness drives malformed input into, and where every crash is resolved as a defect.
- **API/Interface Contract:** the API entry points selected as fuzz targets alongside those parsers, exercised with input the contract does not permit rather than with cases written from it.

**Security Impact:** Moderate rather than High, because the flaw classes fuzzing reaches best, namely memory corruption and parser state confusion, are partly compensated by the memory-safe runtimes much of a modern application is written in and by the validation API Security Testing verifies. However, a program whose software parses untrusted binary formats, implements its own protocol, or links native code should treat this outcome as High and its activities as mandatory rather than optimal.

#### AP-3.6.1: Fuzz Testing Tool Integration

**Description:** Deploy coverage-guided fuzzing against the application's parsers, deserializers, and API entry points, build a harness and seed corpus for each selected target, and run the campaign continuously against the current build rather than as a scheduled pass.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(8) (partial) mapping. Harness quality rather than fuzzer choice decides whether a campaign finds anything. A harness that reaches its target only through a validating wrapper is fuzzing the wrapper, and a corpus of hand-written examples explores a fraction of the input space a corpus drawn from real traffic reaches immediately.

Coverage instrumentation is what makes a run converge instead of wander, which is why the fuzzed build is compiled with it and is never the artifact that ships. Continuous operation matters because yield is a function of machine time, and a campaign cut short by a pipeline timeout has sampled the shallow input space and concluded nothing from it.

#### AP-3.6.2: Crash/Finding Triage and Remediation Workflow

**Description:** Deduplicate each crash to the underlying defect, attach a minimized reproducer, assess exploitability, and route the result into the development backlog with a severity and an owner.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Deduplication is what keeps a fuzzing program alive, because a single defect reached by a thousand mutated inputs arrives as a thousand crashes and a queue in that condition is abandoned inside a week. Exploitability assessment separates an availability-only crash from a memory-corruption path worth treating as critical, and it stays human judgment even where the tooling offers a verdict.

The minimized reproducer is the deliverable a developer actually needs, since a crash reported without one is a defect the team cannot confirm it has fixed, which is the same closure problem Retest/Closure Verification solves for penetration test findings.

## AP-4: Certification to Field (CtF)

Certification to Field is where the program decides whether a particular candidate release is fit to field, which makes it the only capability in this domain whose deliverable is a decision rather than a finding. Its outcomes first establish the conditions that decision rests on, namely a protected source, approvals that were real and separated, a deployable bundle identical to what the build produced, and a known runtime configuration. They then weigh the findings that Development and Continuous Integration and Testing and Continuous Delivery already produced against a threshold the program set in advance. The capability also holds the release paths around that decision. These include the reversal a bad release is withdrawn through, the progressive exposure that limits what a bad release reaches before anyone notices, and the runtime switches that can change fielded behavior without a release at all. It closes by registering what was certified in the program's authoritative inventory as a condition of fielding it.

Several of these conditions converge on one enforcement point rather than standing as separate gates. Specifically, Signature Verification Enforcement at Deploy, Provenance Verification at Deploy Gate, Build-to-Deploy Artifact Hash/Signature Verification, Pre-Deployment Baseline Conformance Check, and the admission-controller allowlist that Trusted Registry Source Validation relies on all execute as conditions of the same deployment-admission decision. Most of them are expressed as rules in the engine Policy-as-Code Evaluation deploys. In other words, the outcomes that define them read as separate deliverables, while what an artifact actually meets at deployment is a single decision it either satisfies or does not. That judgment is made again for every candidate release rather than granted once and inherited by everything shipped afterward. It also applies the same way whether the candidate is a single pipeline build or a periodic baseline release that bundles many builds, since the program chooses its release cadence and the certification decision follows each release at that cadence.

### AP-4.1: Branch Protection Policy Report

**Description:** Branch Protection Policy Report establishes that every repository feeding the pipeline is configured so no change reaches a protected branch without review and passing checks, and that it has stayed configured that way. Scan the program's repositories against the required protection settings, drive each non-conforming repository back into conformance through a defined workflow, and report standing conformance across the portfolio. A gate any repository owner can switch off from a settings page is not a gate the program can claim in an authorization package.

**NIST Control Mapping:**

- **CM-5 (partial):** the logical access restrictions governing who and what may change the program's source. This is one of four independent slices of the base control. The others are the build-infrastructure boundary Least-Privilege CI/Build Infrastructure Access holds, the training platform control plane the Artificial Intelligence domain's Least-Privilege Training Infrastructure Access holds, and the runtime switch Application Rollback, Progressive Delivery, and Feature Flag Governance holds. The first restricts what the build system can reach, and this one restricts what can enter the branch the build system builds from. The third restricts what can change a fielded model without passing through either, while the fourth restricts what can change fielded application behavior without passing through any of them. All four are tracked together.
- **CM-5(1) (partial):** the automated enforcement of those restrictions by the source platform itself and the enforcement record the scanning and reporting activities keep current, scoped to the source repository rather than to every system where change access is enforced. The enhancement's other holder is that same feature flag outcome, which carries it for the flag platform's own enforcement and change record, and the two are tracked together.
- **Declined:** CM-3(1) is deliberately not claimed here, because Pre-Merge Sensitive Repo File Change Detection already holds the automated documentation, notification, and hold-until-reviewed dimension at the repository surface. This outcome supplies the enforcement configuration that makes that hold unavoidable rather than a second claim on it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the scan reads each repository's protection settings from the source platform the program already operates and needs no reachability beyond it, an isolated enclave's self-hosted source platform included.
- **Cyber-Physical System (OT/ICS):** included because the mechanism reads a repository's own protection settings from the source platform and is indifferent to what the repository's contents drive. Where the program builds control-system software through this pipeline, the repositories holding it are enumerated and held to the same required settings as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **CI/CD Pipeline:** the source platform and the repositories feeding it, whose protection settings are what the scan evaluates, what the remediation workflow restores, and what the standing report accounts for.

**Security Impact:** High

#### AP-4.1.1: Branch Protection Rule Enforcement Scanning

**Description:** Enumerate every repository directly from the source platform and evaluate each against the program's required branch protection settings, emitting a machine-readable finding for every rule that is missing, weakened, or exempts administrators.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-5(1) (partial) mapping. Whether administrators and repository owners are themselves subject to the rules decides whether any of the other settings matter, because a protection that exempts the people most likely to be asked to bypass it under release pressure is documentation rather than enforcement.

Enumeration comes from the platform rather than from a maintained list of repositories, since a scan covering only the repositories it was told about reports a clean portfolio while the repository created last week merges unreviewed.

#### AP-4.1.2: Non-Compliant Repository Remediation Workflow

**Description:** Route each non-conforming repository to its owner with the specific settings to restore, apply the required configuration centrally wherever the platform supports organization-level policy, and hold any repository that cannot conform under a recorded, expiring exception.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the deviation-handling dimension of the outcome's CM-5 (partial) mapping. Central application of the settings is preferable to a request sent to the owner wherever the platform offers organization-level policy, because a finding whose closure depends on a human is reopened at the same repository every scan cycle.

A repository that genuinely cannot carry the standard configuration, such as a vendor mirror or a read-only import, is dispositioned as an exception with an owner and an expiration under the same waiver discipline Hardening Exception and Waiver Tracking applies, rather than removed from the scan's scope, which is how an exception becomes permanent and invisible at the same time.

#### AP-4.1.3: Branch Protection Compliance Reporting

**Description:** Publish the portfolio's branch protection conformance as a standing report showing which repositories conform, which do not, which are operating under exception, and how long each open deviation has been outstanding.

**Control Type:** Documentation

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Deviation age is the field that makes the report useful, because a portfolio at ninety percent conformance every month is either steadily correcting different repositories or permanently failing the same ones, and a point-in-time percentage cannot tell an assessor which.

The report is the evidence artifact an assessor asks for when the control question is whether change restrictions were enforced over the assessment period rather than on the day of the review, which is why it is retained rather than regenerated on request.

### AP-4.2: Artifact Bundle Integrity Verification

**Description:** The artifact that gets deployed and the artifact that was built and tested are the same thing only if something checks, and Artifact Bundle Integrity Verification is that check applied to the whole deployable bundle rather than to any single member of it. Record the cryptographic digest of every bundle member at the moment the build produces it, covering container images, deployment manifests, charts, configuration, database migrations, and the attestations that travel with them, then re-verify the full set at the deployment boundary and refuse the deployment when any member fails to match or arrives unaccounted for. Nothing here re-runs a check another outcome already owns, since the image signature check Image Signing holds and the attestation check Provenance Verification at Deploy Gate performs execute through the admission engine as their own conditions, while this outcome adds the completeness and consistency of the set. That matters because an artifact that individually passes every check and was never part of the tested release is the failure no per-component check can see, and the window between a passed test and a started deployment is the one place in the delivery path where an artifact changes hands without being re-examined.

**NIST Control Mapping:**

- **SI-7(6) (partial):** the cryptographic detection of unauthorized change to the software and configuration a release consists of, evaluated across the composed bundle between the build that produced it and the deployment that consumes it. It is deliberately a different enhancement from the SI-7 base claim Host Hardening and Integrity Protection holds for agent self-protection and the SI-7(1), SI-7(9), and SI-7(10) claims Endpoint Detection holds for file and boot integrity. The subject of those claims is a live host rather than a release in transit. The Artificial Intelligence domain's Offline/Air-Gapped Model Integrity Verification is the second slice of the same enhancement, applying it to a model package that crossed an enclave boundary, and the two are tracked together.
- **CM-14 (partial):** the bundle members outside the container image, namely the manifests, charts, configuration, and migration scripts installed alongside it that no upstream signature covers. It is one of six members of the framework's CM-14 group. Image Signing holds container images, and this domain's Signed/Verified Pipeline Definitions holds CI pipeline definitions. The Artificial Intelligence domain holds the remaining three, namely Signed/Hashed Reference Models for experiment checkpoints, Training Artifact Signing for trained artifacts, and its own Signed/Verified Training Pipeline Definitions for training pipeline definitions. All six are tracked together.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the comparison runs between the build that produced the bundle and the deployment that consumes it, both inside the program's own delivery path. An isolated enclave is where the check carries the most weight, because the bundle crosses a transfer boundary and physical media between those two points.
- **Cyber-Physical System (OT/ICS):** included because the mechanism compares digests across the members of a release bundle, which is an operation on bytes that does not depend on what those bytes control. Where the program builds control-system software through this pipeline, the bundle carrying it is manifested and re-verified on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **CI/CD Pipeline:** the build that records each member's digest into the signed release manifest and the deployment path that re-verifies the set and halts on a mismatch.
- **Artifact/Model Registry:** where the bundle's members and the manifest and attestations travelling with them are held between those two points.
- **Container:** the images that make up the largest share of a bundle's members and whose digests the manifest pins.

**Security Impact:** Moderate, since image signing already verifies the container images, leaving this outcome to extend that check to manifests, configuration, and the rest of the bundle.

#### AP-4.2.1: Build-to-Deploy Artifact Hash/Signature Verification

**Description:** Record the digest and signature of every bundle member at build time in a signed release manifest, and re-compute and re-verify each member against that manifest at the deployment boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(6) and CM-14 (partial) mappings. The release manifest is the control rather than the hashing, because a digest re-computed at deploy and compared against a value the deployment process itself supplied proves only that the file was read twice. Therefore, the manifest has to be produced by the build, signed, and stored where the deployment path cannot rewrite it.

Air-gapped delivery makes this the highest-value check in the capability, since the bundle crosses a transfer boundary and physical media between the two points and the manifest is the only evidence that what arrived is what left. It is also where the check is easiest to render meaningless, because the integrity manifest usually crosses on the same media as the bundle it describes, and anyone who could alter one could alter the other. Thus, the verification says something only if the verifying key or trust anchor reached the receiving enclave by an independent path established in advance rather than travelling alongside what it authenticates.

#### AP-4.2.2: Artifact Bundle Tamper Detection and Blocking

**Description:** Halt the deployment on any digest mismatch, missing member, or unexpected addition, and raise the failure as a security event routed into the program's incident response process rather than as a pipeline error.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A bundle integrity failure is not a build defect and should not be dispositioned as one. The benign explanations, such as a rebuilt artifact, a hand-patched manifest, or an out-of-band configuration edit, are themselves control failures worth knowing about, and the malicious explanation is an adversary holding write access to the release path.

Treating a mismatch as flaky and retrying is precisely the response this activity exists to prevent, which is why the block is unconditional and the disposition runs through incident response rather than through the release gate's own override workflow.

### AP-4.3: Approver and Reviewer Audit Log

**Description:** Approver and Reviewer Audit Log preserves who approved each change that reached the field, what they approved, and whether they were entitled to approve it at all. Capture every review, approval, dismissal, and override event from the source platform into a store that platform's own administrators cannot rewrite, and validate on each merge that the approving identity is not the authoring one. An approval record held only in the system that produced it is evidence for exactly as long as nobody with administrative access has a reason to change it.

**NIST Control Mapping:**

- **AC-5 (partial):** the one separation this outcome enforces, namely that the identity approving a change is not the identity that authored it. Identifying and documenting the full set of duties requiring separation across the program's roles is a governance obligation outside this capability. The administrative role separations the Identity domain establishes are claimed there under least privilege rather than here. The Data domain's Key Access Separation of Duties is a further slice of the same control, since it separates the identity that authorizes a cryptographic key operation from the identity that performs it and from the identity that audits it. The claims are tracked together.
- **CM-5(4) (partial):** claimed alongside AC-5 and split cleanly from it by function. AC-5 carries the determination that authoring a change and approving it are duties one identity may not hold at once, while CM-5(4) carries the enforcement of that determination at the change point. The two-person rule a protected branch applies before a merge is accepted is exactly the dual authorization the enhancement names for changes to the system. No other outcome in the framework claims the enhancement, and it is partial because the enhancement reaches every implementation of a system change while what is enforced here is the merge to a protected source branch.
- **AU-12 (partial):** generating audit records covering code review and approval events. This is a narrow event class rather than a claim on the program's audit record generation capability generally, which the Operate pillar owns. It is also split by subject from the training job execution events the Artificial Intelligence domain's Training Job Audit Logging covers.
- **AU-9(3) (partial):** the cryptographic protection of those records once generated, since the threat this outcome addresses is modification by someone holding administrative rights in the platform that produced them, which access control alone does not answer. That same Training Job Audit Logging outcome holds the second slice of the enhancement against the identical threat for training run records.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the export runs from the source platform the program operates into a store it also operates, so the capture and the approver check work wherever that pair sits, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included because the mechanism captures approval records from the source platform and compares two identities against each other, neither of which depends on what the approved change controls. Where the program builds control-system software through this pipeline, its merges produce the same records and face the same approver check. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **CI/CD Pipeline:** the source platform whose review, approval, dismissal, and override events are captured and whose protected-branch merge is where the approver check refuses.
- **Identity Lifecycle and Governance:** the account records the approving and authoring identities are resolved through, since the comparison has to reach the person rather than the account to mean anything.
- **Security Information and Event Management (SIEM) Platform:** the program's own log pipeline, which the records are exported to so retention, protection, and search are inherited rather than reimplemented for this event class.

**Security Impact:** Moderate rather than High, because Branch Protection Policy Report holds the preventive enforcement of the review requirement, and this outcome adds the durable record and the approver check on top of that existing compensating coverage.

#### AP-4.3.1: Approval/Review Event Capture and Immutable Logging

**Description:** Export every review submission, approval, dismissal, and protection-override event from the source platform to an append-only store outside that platform's administrative control, binding each record cryptographically so later modification is detectable.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-12 and AU-9(3) (partial) mappings. Override and dismissal events matter more to an assessment than approvals do, because a merge that proceeded after an administrator dismissed a required review is the event the record exists to make findable, and it is the one a summary of approvals will never show.

The destination is the program's own log pipeline rather than a second bespoke store, so retention, protection, and search are inherited from the Operate pillar's aggregation rather than reimplemented for this event class.

#### AP-4.3.2: Separation-of-Duties Validation

**Description:** Verify on every merge to a protected branch that no approving identity also authored a commit in the change, and refuse the merge where the two resolve to the same person or the same non-person identity.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-5 and CM-5(4) (partial) mappings. The comparison has to resolve to the person rather than to the account, since an engineer holding a second identity, a bot account acting on their behalf, or a machine identity they control all satisfy an account-level check while satisfying none of the control's intent. That is why it runs against the identities the Identity domain's account records already reconcile to a single person.

That resolution is also why the Level of Effort is Moderate rather than Low. Commit authorship is a self-asserted string and is frequently a bot or a noreply address, so turning it into a person is an integration with another system's account records rather than a setting enabled on a protected branch. A program small enough that some changes have no eligible second approver documents that condition and its compensating review arrangement rather than disabling the check, because the exception is a staffing fact the AO should see rather than a configuration setting.

### AP-4.4: Runtime Security Baseline

**Description:** Runtime Security Baseline names the security-relevant settings a release is required to actually run with, then holds the assembled release to them before it ships rather than after it is live. Define the baseline as a versioned artifact covering workload identity, privilege and filesystem posture, resource limits, exposed interfaces, transport settings, telemetry, and the diagnostic features that must be off in a fielded environment, and evaluate every candidate release against it at the certification gate. The upstream checks each hold one component to its own standard, and none of them looks at the release as the single running thing it becomes.

**NIST Control Mapping:**

- **CM-2 (partial):** the baseline configuration of a deployed application release, which is an asset class none of the existing CM-2 (partial) claimants reaches. Secure Configurations holds the framework and methodology, while the compute, storage, platform-service, and OT and legacy device baselines each hold their own class, as does the Network and Environment domain's Network Centralization and Standardization for the network-infrastructure class. The nearest of them, Secure Platform Services and Application Baselines, defines how an application is configured on its hosting platform once per platform rather than what a specific release must run with.
- **CM-6(1) (partial):** the automated conformance evaluation of the composed release against that baseline. It is an independent slice alongside the per-component automated verifications ASD STIG Compliance, Container Hardening Verification, IaC Scanning, and the Device and Infrastructure domain's configuration monitoring perform. Those evaluate an image, a template, or a running host against its own standard, while this evaluates the release as assembled, where a conforming image deployed with an overriding manifest is the ordinary way compliant components become a non-compliant deployment.
- **Declined:** CM-6 is deliberately not claimed at the base, since ASD STIG Compliance and Container Hardening Verification already hold the deviation identification, documentation, and approval dimension for application configuration. Deviations found here are dispositioned through the same Hardening Exception and Waiver Tracking record rather than a second one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the baseline is a versioned artifact the program writes and the check runs against the program's own rendered deployment, so both apply wherever a release is composed and certified, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** excluded on a basis specific to this outcome's subject. The baseline it defines and checks is the settings surface of a containerized or hosted application release, such as workload identity, filesystem posture, resource limits, and transport and header configuration. None of these describes control logic executing on a controller, whose baseline is held by Device and Infrastructure's Secure OT/Legacy Device Baselines and whose drift is watched by OT Baseline Configuration Drift Detection.

**Affected Components:**

- **First-Party/Custom Application Code:** the application whose exposed interfaces, transport settings, response headers, telemetry, and diagnostic features the baseline names required values for.
- **Container:** the workload identity, privilege and filesystem posture, and resource limits the release runs under once composed for deployment.

**Security Impact:** Moderate, because those per-component checks already cover most of the same settings individually, leaving this outcome to close the composition gap between them.

#### AP-4.4.1: Runtime Configuration Baseline Definition

**Description:** Define and version the security-relevant runtime settings every release must satisfy, covering workload identity, privilege and filesystem posture, resource limits, exposed interfaces, transport configuration, logging, disabled diagnostic features, the cross-origin resource sharing allowed-origin policy, and the HTTP security response headers and cookie attributes the application must emit, namely content security policy, HTTP Strict Transport Security, X-Content-Type-Options, frame-ancestors, and the Secure, HttpOnly, and SameSite cookie flags, then publish the result where the conformance check reads it and document the baseline in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The baseline is worth writing only at the level a check can evaluate, so each entry states a setting and its required value rather than an intent such as running with least privilege, which no gate can act on and no assessor can dispute.

It is derived from the standards the program has already adopted, namely the hosting platform's application baseline, the container benchmark, and the applicable ASD STIG requirements. It adds only the settings specific to this application that none of those name, since duplicating the ones they do name creates two records that drift apart. The cadence is event-driven because a baseline changes when the application's architecture, hosting platform, or adopted standard changes rather than on a calendar.

#### AP-4.4.2: Pre-Deployment Baseline Conformance Check

**Description:** Evaluate each candidate release as composed for deployment against the runtime baseline, and fail the certification gate on any deviation the program has not formally accepted.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. The evaluation runs against the rendered deployment, after templating, overlays, and environment-specific values have been applied, because the settings that weaken a release are usually introduced by the environment overlay rather than by the artifact the overlay decorates.

Rules are expressed through the engine Policy-as-Code Evaluation deploys rather than as a separate checker, which is what keeps the same baseline enforceable at admission as well as at the gate.

### AP-4.5: Deployment Risk Threshold Evaluation

**Description:** Deployment Risk Threshold Evaluation is the point where everything the pipeline learned about a build becomes one score and one answer. Aggregate the structured findings the build-time and deploy-time capabilities produced into a composite risk score for the candidate release, spanning container, malware, IaC, secret, and dependency results, SAST, DAST, and fuzz testing output, STIG and API testing results, container hardening, network policy, runtime baseline, and branch protection conformance results, and open penetration test findings. Gate promotion on a threshold the program set and documented in advance, and route any release above the line through a recorded acceptance decision rather than a quiet override. Scoring here is a one-time computation about one release rather than a standing view of program risk, so the gate may sensibly sit on the data model Operations and Continuous Monitoring's Vulnerability Data Aggregation Across Scanning Tools maintains but never on that dashboard itself, because a view that changes as findings arrive cannot serve as the record of what was known when a release was certified.

**NIST Control Mapping:**

- **RA-3 (partial):** the system-level risk assessment this outcome performs on each candidate release and updates whenever the release changes, which is the base control's assess, document, and update-on-significant-change obligation applied at release granularity. The base is cited because RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than the assessment itself.
- **RA-7 (partial):** responding to assessment and scanning findings in accordance with the program's risk tolerance. This is the release-level slice alongside the remediation prioritization Vulnerability and Patch Management holds, the compensating-control disposition Unpatchable/Legacy Asset Compensating Controls holds, and the design-level disposition its sibling Architecture Risk Tracking holds. The Manage pillar's Risk Acceptance Process carries the full enumeration of the framework's RA-7 slices.
- **Declined:** CA-6 is deliberately not claimed, because the go/no-go decision here is an engineering gate operating inside an authorization the AO has already granted. Treating a per-build promotion as the authorization act would misstate who authorized what.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the score is computed from findings the program's own pipeline already produced and compared against a threshold the program itself set, so nothing in the evaluation reaches outside the environment the candidate release is promoted through.
- **Cyber-Physical System (OT/ICS):** excluded on a basis specific to this outcome's inputs. The score is computed from the structured output of the container, image, protocol, and deployed-instance checks this domain runs, and most of those record their own exclusion. Thus, a control-system build passing through this pipeline would be scored on a materially incomplete input set. The decision to field control-system software is taken by its asset owners under the change and maintenance governance IT/OT Zone and Conduit Segmentation and Secure OT/Legacy Device Baselines describe.

**Affected Components:**

- **Application/API:** the candidate release the score is bound to and whose promotion the gate either allows or stops.
- **Compute:** the environment the promotion would deliver that release into, which is what a blocked or accepted decision governs access to.

**Security Impact:** High, because it is the one gate with authority to stop a release whose individually passing results add up to more risk than the program agreed to field, and the only place an exception is routed to a named acceptance authority rather than around the pipeline.

#### AP-4.5.1: Risk Scoring Model Definition

**Description:** Define how the structured output of each upstream scanning and testing outcome is normalized, weighted, and combined into a single release risk score, and document the model, its weights, and its inputs alongside the program's other gate criteria in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) mapping. Normalization is the real work, because severity means different things to a dependency scanner, a STIG evaluation, and a penetration tester, and a model that sums raw severities across tools produces a number that moves with which tool ran rather than with how risky the release is.

The weights encode program judgment, favoring exploitability and reachability over raw count and findings on externally reachable paths over internal ones, and they should be set with the AO's expectations in view, since the threshold derived from them is what the program will be held to. A tool that cannot emit machine-readable results cannot participate in the score at all, which is a constraint on tool selection upstream rather than a limitation to work around here.

#### AP-4.5.2: Automated Go/No-Go Gate Enforcement

**Description:** Enforce the promotion decision automatically by comparing each release's computed score and its individually disqualifying findings against the documented threshold, and stop the deployment when either is exceeded.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. A composite score alone is not a sufficient gate condition, since a release can stay under an aggregate threshold while carrying a finding no program would knowingly field. Thus, the gate also holds a short list of individually disqualifying conditions that block regardless of score, such as an unremediated critical on an externally reachable path, an unsigned artifact, or a failed integrity check.

The decision, its inputs, and the score at the moment of promotion are recorded with the release, because the certification claim is about what was known then and the same query run a month later will not reproduce it.

#### AP-4.5.3: Risk Acceptance and Exception Workflow for Threshold Overrides

**Description:** Route every request to field a release above the threshold through a recorded decision carrying the accepting authority, the specific findings accepted, the compensating controls, and an expiration, and hold promotion until that record exists.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the risk-tolerance dimension of the outcome's RA-7 (partial) mapping. A sanctioned override path is what keeps the threshold honest, because a gate with no exception is lowered instead, and a lowered threshold is a permanent decision made to solve a temporary problem.

Acceptances expire and are re-decided rather than inherited by the next release, and one that persists past its expiration becomes a POA&M item through the Manage pillar rather than a standing allowance in the gate's configuration. The accepting authority is the PMO ISSE or above per the program's delegation, and it is never the engineer whose release is blocked.

### AP-4.6: Application Rollback, Progressive Delivery, and Feature Flag Governance

**Description:** Certifying a release records what the program believed at the moment it shipped, and every gate in this capability quietly assumes something can be done when that belief turns out to be wrong. Provide a rollback path to a release that passed the same gates the current one did, expose each new release progressively so a security signal aborts the rollout before it reaches the whole environment. Finally, bring the runtime switches that alter security-relevant behavior under the review and access control this domain already requires of code. A feature flag flipped in production changes what the application does with no merge, no build, no scan, no signature, no attestation, and no gate.

**NIST Control Mapping:**

- **CP-10(4) (partial):** restoring a fielded application to a known, operational state within a defined time period from configuration-controlled and integrity-protected information. That is the enhancement's language applied to a prior release held signed and attested in the trusted registry. It is a third holder alongside the Artificial Intelligence domain's Rollback/Kill-Switch Mechanism, which builds the equivalent for a model serving path, and that domain's Rollback/Kill-Switch Readiness Check, which exercises it, and the three are tracked together.
- **CM-5 (partial):** the logical access restrictions on the runtime switch as a change path into the system. This is a fourth slice of a base control the framework already divides by change surface. The other three are the source branch Branch Protection Policy Report holds, the build infrastructure Least-Privilege CI/Build Infrastructure Access holds, and the training platform control plane the Artificial Intelligence domain's Least-Privilege Training Infrastructure Access holds. All four are tracked together, and this one exists because the flag is the only one of those surfaces that reaches production without traversing any of the others.
- **CM-5(1) (partial):** the flag platform's automated enforcement of those restrictions and the audit record it generates on every change, split by system from the source-platform scope Branch Protection Policy Report records for the same enhancement.
- **Declined:** the CP-10 base is not cited, on the reasoning the Artificial Intelligence domain recorded from its own side. Recovery and reconstitution of the system as a whole after a disruption is a contingency-planning obligation the Operate pillar's recovery domain carries, and what happens here is one bounded component-level restoration inside it. CP-12 is not claimed either, since an application rolled back to a prior release is running a certified configuration rather than entering a restricted mode of operation. CM-3 and CM-3(2) are deliberately not reopened, because the Device and Infrastructure domain's Asset Lifecycle Change Control holds both full, and a flag change routed to review under this outcome enters that change process rather than a parallel one. SI-2 is not claimed, because the test-before-install and staged-ring obligations for flaw remediation belong to Vulnerability and Patch Management's Patch Testing, Staged Rollout, and Rollback. That is the established pattern this outcome follows for application releases rather than a claim it shares. The two differ in subject because that one advances a patch across a device fleet while this one advances a release through its own deployment stages. CM-2(3) is not reopened for the retained prior versions a rollback draws on, since Registry Hygiene Report holds the rollback-depth question and records this capability's dependence on it from its own side.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the rollback path, the staged exposure, and the flag platform's restrictions are all mechanisms the program operates over its own deployment path wherever that path runs.
- **Air-Gapped/Isolated:** retained because all three mechanisms operate inside the enclave against artifacts already held there and need no external service.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under Deployment Risk Threshold Evaluation. The decision to change what a controller runs belongs to its asset owners under the change and maintenance governance Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation describe.

**Affected Components:**

- **First-Party/Custom Application Code:** the application whose fielded behavior a flag alters without a merge, a build, a scan, or a gate, and whose release the staged exposure advances or aborts.
- **Container:** the images a designated prior release is restored from, since the rollback is conditioned on their signature, attestation, and certification record still being present.
- **Database Service:** the schema migrations that decide how far back the rollback path actually reaches, since a migration that cannot be reversed bounds the set of releases the environment can be returned to.

**Security Impact:** Moderate, because the certification gates still decide what ships, and this outcome limits the impact and duration of a release that later proves unsafe.

#### AP-4.6.1: Verified Rollback Path to a Previously Certified Release

**Description:** Provide a single operator action that returns a fielded environment to a designated prior release within the program's stated recovery time, and condition that action on the target still carrying the signature, attestation, and certification record the deployment gate would require of it today.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-10(4) (partial) mapping and is tagged Automate because the reversal executes on one instruction rather than through a sequence of manual steps. A program that discovers during an incident that reverting means rerunning a deployment pipeline has a deployment process rather than a rollback capability, which is the same distinction the Artificial Intelligence domain's Model Version Rollback Capability draws for a model.

The rollback unit is the deployment as a set rather than the container image alone, since a reverted image paired with the current configuration, schema migration, or environment overlay produces a composition nobody certified. A database migration that cannot be reversed is the constraint that decides how far back the path actually reaches. Verifying the target against the current gate rather than against the gate it originally passed keeps the path honest, because a release certified nine months ago carries findings the program's present threshold would refuse. Knowingly fielding it is a risk acceptance recorded through Risk Acceptance and Exception Workflow for Threshold Overrides rather than an unremarked side effect of an emergency.

The retention depth that makes a target available at all is set by Registry Hygiene Report, and a stated recovery time nothing ever exercises is an intention, which is the argument the Artificial Intelligence domain's readiness check makes for drilling it.

#### AP-4.6.2: Progressive Delivery and Automated Abort on Security Signal

**Description:** Expose each new release to a bounded population first and advance it through defined stages only while the promotion criteria hold, aborting the rollout automatically back to the prior release when an authentication failure rate, authorization denial pattern, runtime protection event, or error signature the program has designated crosses its threshold.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Security signals have to be named in the promotion criteria explicitly, because a progressive rollout configured only on latency and error rate advances a release that is authorizing requests it should be refusing, which produces no errors and no latency and looks exactly like a healthy stage.

The stages are worth designing rather than accepting as a platform default, on the reasoning Patch Testing, Staged Rollout, and Rollback records for its rings. A first stage drawn from whoever is least likely to complain is the least representative population available, and a stage too small to produce a statistically meaningful signal advances on no evidence at all. The abort has to reach the same place the sibling rollback path reaches, so the two share one mechanism rather than the rollout tooling holding a private reversal that skips the target verification.

It is Level 2 because the mandatory obligation is that a reversal exists and is exercisable, which the sibling activity satisfies, while progressive exposure bounds the damage before anyone has to use it. It is tagged Automate because the abort fires on the signal without waiting for an operator to interpret a dashboard.

#### AP-4.6.3: Security-Relevant Feature Flag Change Control

**Description:** Classify which flags alter security-relevant behavior, restrict who may change those flags in a fielded environment, require the same review and approval a code change to that behavior would receive, and record every change with its actor, prior value, new value, and justification.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-5 (partial) and CM-5(1) (partial) mappings. The classification is the part that has to be done deliberately, since a flag's name rarely reveals what it gates and the security-relevant set is broader than teams expect. Anything switching an authorization check, an input validation path, a cryptographic mode, an audit or logging emission, a rate limit, or a debug and diagnostic surface belongs in it. The surest way to build the list is from the same threat models and the same runtime baseline settings the program has already written down.

Flags are also a configuration surface that accumulates, so a stale flag left permanently enabled is an untested code path fielded by default, and an expiry review that retires it is what keeps the classified set small enough to govern. The change record matters as much as the restriction, because the question asked after an incident is what the application was doing at a given moment, and a flag platform whose current state is visible but whose history is not cannot answer it. Thus, the record is retained on the same terms as the approval evidence Approver and Reviewer Audit Log keeps rather than at the flag platform's default.

A program that fields no runtime flag mechanism satisfies this activity by recording that architectural fact rather than leaving it open. It is tagged Automate because the platform enforces the restriction and writes the record on every change without a reviewer inspecting each one.

### AP-4.7: Application Registration and Inventory Logging

**Description:** An application the program cannot name, locate, or attribute to an owner is one nobody will patch, assess, or decommission, and Application Registration and Inventory Logging closes that gap at the moment of fielding. Register each application in the program's authoritative inventory as a condition of its deployment, keep the record current as versions and environments change, and enrich it with the ownership, criticality, and data classification downstream security processes read. Registration belongs at the certification gate because that is the last moment the information is known with certainty and the first moment anyone else needs it. The record written here is also the expected state Deployment Inventory Report in Operations and Continuous Monitoring reads, so an application registered with the wrong version or environment is what that outcome reports as drift.

**NIST Control Mapping:**

- **CM-8 (partial):** the application as an inventoried component in its own right. This subject is distinct from the compute, storage, and platform-service assets Asset Inventory and Discovery holds, the OT and legacy equipment OT/Legacy Passive Protocol-Aware Discovery holds, and the removal side Resource Decommissioning Governance holds. An application spans several of those assets and is none of them, and a host inventory that lists the servers without naming what runs on them cannot answer which system a finding affects.
- **CM-8(1) (partial):** updating that inventory as part of the deployment itself rather than on a discovery cycle, which is what makes the record current by construction.
- **Declined:** CM-8(4) is deliberately not claimed even though this outcome records ownership, because Resource Tagging and Ownership Strategy holds the accountability enhancement full. The application record carries the owner and classification values that taxonomy already defines and reconciles to them rather than establishing a competing set.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the deployment writes the record into the program's own authoritative inventory from values it already holds, so registration works wherever that inventory and that deployment path sit, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included because the record is written by the deployment from values it already holds, which is a bookkeeping act indifferent to what the deployed software controls. Where the program builds and fields control-system software through this pipeline, that software is registered and enriched on the same terms as any other, and the resulting record is what an incident asks against. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, are inventoried through Device and Infrastructure's OT/Legacy Passive Protocol-Aware Discovery and remain with Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **First-Party/Custom Application Code:** the application being fielded, whose identity, version, environment, exposed endpoints, and originating repository and build are what the record captures.
- **Database Service:** the authoritative inventory in which the record is created or updated, and from which downstream security processes read ownership, criticality, and classification.

**Security Impact:** Moderate

#### AP-4.7.1: Application Registration in Authoritative Inventory

**Description:** Create or update the application's record in the program's authoritative inventory as a required step of the deployment, capturing its identity, version, environment, exposed endpoints, and the source repository and build that produced it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(1) (partial) mapping. Registration performed by the deployment rather than requested from the team is the whole point, since an inventory maintained by asking is accurate for the applications whose teams answer and silent about the rest, and the deployment already holds every value the record needs.

Linking the record back to the source repository and the build that produced it is what makes the inventory usable during an incident, because the question asked under time pressure is which running things contain a given component, and only that link answers it.

#### AP-4.7.2: Inventory Record Enrichment

**Description:** Populate each application record with its accountable owner, mission criticality, and the classification of the data it processes, drawing those values from the taxonomies the program already maintains rather than defining new ones.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The values are drawn from the classification the Data domain assigns and the owner taxonomy Resource Tagging and Ownership Strategy defines, so the application record points at those rather than restating them, which keeps a reclassification from having to be made in two places.

Criticality is the field programs guess at and then rely on, since it drives incident prioritization and recovery sequencing, so it is set from the mission dependency the program has already documented rather than from the owning team's estimate of its own importance. The cadence is event-driven because ownership, criticality, and classification change on reassignment, mission change, or a change in what data the application handles rather than on a schedule.

## AP-5: Operations and Continuous Monitoring

Operations and Continuous Monitoring turns the Application domain's attention from the release being assembled to the software already fielded. Here, the questions are what is running, what is still open against it, and whether the assumptions the build and certification gates made about it still hold. Every capability before this one answers its question once, at a fixed point in the delivery path, and those answers begin to decay the moment the artifact ships. This capability keeps them current. It maintains the standing registers, inventories, reports, and evidence feeds, audits the credentials a fielded deployment carries against the record of what was issued, and operates the one channel through which a finding arrives from outside the program entirely. It also holds the only protective mechanism this domain places inside the running application itself. What these outcomes surface is routed into the Manage pillar's risk, POA&M, and compliance processes rather than resolved here.

### AP-5.1: Architecture Risk Tracking

**Description:** A design weakness the program knowingly accepted stays accepted only for as long as someone can still name it, and Architecture Risk Tracking is what keeps that memory in a form the AO can read a year later. Maintain a standing register of the architecture-level risks the program's threat models identified and then accepted, partially mitigated, or deferred, and carry each entry forward across releases with its current disposition and accountable owner. Then report how that population moves so a risk quietly aging past its review date becomes visible before something else surfaces it. The register tracks what the design process already produced rather than re-deriving it.

**NIST Control Mapping:**

- **RA-7 (partial):** the response and disposition tracking applied to architecture and design-level findings. This slice is distinct in both subject and time horizon from the remediation prioritization Vulnerability and Patch Management holds, the release-level disposition Deployment Risk Threshold Evaluation holds, and the compensating-control disposition Unpatchable/Legacy Asset Compensating Controls holds. Those three respond to findings about an implemented thing, while these are properties of the design that survive every release built on it. The wider RA-7 group adds the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation and Risk Acceptance and Approval Log, which hold the model-gate response and the per-model-version acceptance record. It also adds the Manage pillar's AI/ML Vendor/Model Risk Assessment and Risk Acceptance Process, which hold the AI/ML supplier residual and the program's residual-risk acceptance decision. All are tracked together, and Risk Acceptance Process carries the full enumeration.
- **CA-7(4) (partial):** the risk monitoring dimension of continuous monitoring, namely the effectiveness and change monitoring of accepted design risk over time, and no other outcome in the framework claims it. It is partial rather than full because the compliance monitoring the enhancement also names is carried by the technical compliance outcomes in this capability and by the Manage pillar's compliance capabilities.
- **Declined:** SA-11(2), SA-15, SA-15(2), and SA-15(8) are deliberately not reopened. Application Threat Modeling holds them for the practice that produces these risks. This outcome consumes its output rather than performing any modeling of its own, which is also why an entry here points at the model that identified it instead of restating its analysis. RA-3 is likewise not reclaimed, because the release-level assessment belongs to Deployment Risk Threshold Evaluation and the program-level risk register to the Manage pillar's risk capabilities, which this register feeds as the application-architecture contribution to it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the register records design decisions the program made about its own software and carries them forward across its own releases, which needs no reachability beyond wherever that software is fielded, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included, unlike most of this capability, on the same basis Application Threat Modeling includes it. Trust boundary and data flow risk applies squarely to software that runs on or manages control systems, and a risk accepted about that software needs tracking wherever it was accepted.

**Affected Components:**

- **First-Party/Custom Application Code:** the application whose design the tracked risks are properties of, and what each register entry names as the component its accepted weakness sits in.

**Security Impact:** Moderate

#### AP-5.1.1: Architecture Risk Register Maintenance

**Description:** Record every accepted, partially mitigated, or deferred architecture risk the program's threat models produce as a register entry carrying its affected component, current disposition, compensating controls, accountable owner, and review date, and keep those entries current as later releases change the design they describe.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. Every entry gets a review date and an owner or it is not an entry, because an architecture risk with neither is indistinguishable from a note somebody wrote once, and the population of unowned, undated items is what a register accumulates when nothing forces the question.

Entries reference the threat model finding that produced them rather than restating the analysis, so a re-modeled component updates one record instead of leaving two accounts of the same weakness to diverge. The cadence is event-driven because the trigger is a threat model, a design change, or a review date coming due rather than a calendar.

#### AP-5.1.2: Risk Trend Reporting and Escalation

**Description:** Report the register's movement on a fixed cadence, showing what opened, what closed, and what has aged past its review date, and escalate any risk that crosses the program's documented tolerance to the PMO ISSE and the AO.

**Control Type:** Process

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7(4) (partial) mapping. Movement is the reportable quantity rather than count, because a register holding the same twelve risks for two years and one that closed nine and opened nine look identical as a total and describe opposite programs.

Escalation needs a defined trigger written down in advance, since a risk that only escalates when someone feels strongly about it escalates according to who is in the room. The quarterly cadence suits a population that changes on design decisions rather than on scan results, and an escalation-worthy item does not wait for it.

### AP-5.2: STIG Risk Tracking

**Description:** An ASD STIG evaluation describes the build that was scanned, and the findings it left open become the program's standing compliance debt the moment that build is fielded. Maintain the register of open STIG findings against the deployed application, bind each one to the POA&M item that carries its remediation milestone, and report how the population moves so a finding drifting past its milestone is escalated rather than inherited by the next release. This is the post-deployment counterpart to the pre-deployment gate check ASD STIG Compliance performs, which decides one release and keeps no register.

**NIST Control Mapping:**

- **CA-5 (partial):** cited at the base because it carries no active enhancement in SP 800-53 Rev 5, since CA-5(1) was withdrawn with its content incorporated into PM-4. It is claimed partial because this outcome owns the application-layer STIG finding register and its linkage into the plan of action. The program-level POA&M process, milestone monitoring, and closure verification belong to the Manage pillar's Plan of Action and Milestones (POA&M) outcome. The two are tracked jointly.
- **CA-7(3) (partial):** the trend analysis over successive evaluation results that tells the program whether its application-layer control implementations and the cadence at which it checks them need to change. It is scoped to the STIG finding population rather than to the program's continuous monitoring process as a whole. Findings tracked here also feed Unified Vulnerability Dashboard, which performs the automated cross-tool comparison of successive scan results under RA-5(6). What is added here is the POA&M binding and the reporting of that population against the program's tolerance rather than a second comparison engine.
- **Declined:** CM-6 and CM-6(1) are deliberately not reopened, because ASD STIG Compliance holds both for establishing the settings and evaluating conformance. This outcome runs no second checklist evaluation and instead populates its register from the machine-readable result that outcome already emits.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the register is kept against the program's own deployed application and its own evaluation output, so it applies wherever that application is fielded, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** excluded for a reason specific to this outcome's source rather than a blanket capability position. The register is populated from the ASD STIG evaluation, which is a web-application-layer checklist evaluated against a deployed application instance, and there is no such evaluation of control logic executing on a controller to keep a register of. Applicability across this capability is mixed rather than uniform, and the sibling outcomes cite this basis only where their own mechanism is bound to a container registry, a deployment platform, or a web gateway in the same way. Architecture Risk Tracking, Vulnerability Disclosure Program, and Compliance Evidence Collection Automation include Cyber-Physical System (OT/ICS) and record their own basis for it.

**Affected Components:**

- **First-Party/Custom Application Code:** the fielded application each open STIG finding is scored against and whose correction closes the register entry.

**Security Impact:** Moderate, since the tracking record does not itself remediate anything, and the POA&M process still carries each open finding to a milestone.

#### AP-5.2.1: STIG Finding Register and Ongoing ConMon POA&M Linkage

**Description:** Maintain the register of every open ASD STIG finding on the fielded application, carrying its severity, the release it was found in, its accepted deviation record where one exists, and the identifier of the POA&M item that owns its remediation.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-5 (partial) mapping. The linkage is the substance of the activity rather than the register. A finding that appears in the scan result and nowhere in the plan of action is the failure this exists to make impossible, and it is the ordinary result of two systems maintained by two people.

Populate the register from the machine-readable evaluation output rather than by transcription, since a hand-kept register is accurate on the day it is built and diverges from the next scan onward. A finding closed by a code change and a finding closed by an accepted deviation are both closed and are not the same thing, so the register records which, because an assessor asked how many findings were fixed is asking about the first.

#### AP-5.2.2: STIG Risk Trend Reporting and Escalation

**Description:** Report on a fixed cadence how the open STIG finding population changed since the last period, and escalate to the PMO ISSE and the ISSM any finding that passes its POA&M milestone or any severity band that accumulates above the program's documented tolerance.

**Control Type:** Process

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7(3) (partial) mapping. The reported trend is useful precisely because it answers whether the program's application-layer implementations and its checking cadence are keeping up, rather than only how many items are open. Age is the field that carries the signal, since a stable count of open findings conceals whether the same items are being carried indefinitely or a steady flow is being worked and replaced.

Escalation goes to the ISSM as well as the PMO ISSE because a milestone slip on an ATO condition is a change in the program's authorization posture, not an engineering scheduling matter.

### AP-5.3: Trusted Registry ConMon Report

**Description:** Every push gate in this domain rests on an assumption nothing downstream verifies, that the environment pulls what it runs from the registry those gates protect. Verify continuously that deployed workloads resolve to the program's trusted registry and alert when an image arrives from anywhere else, because an operator deploying a manually pulled image bypasses container scanning, malware scanning, and signature verification in one step without failing any of them. What this report answers is where an artifact came from, not what is wrong with it.

**NIST Control Mapping:**

- **SR-4 (partial):** the monitoring verb the base control names alongside documenting and maintaining provenance, applied to the deployed artifact at runtime. It is a fourth slice within the Application domain's provenance group. The other three are Base Image Lineage Report, which captures the inherited base layers, SBOM Generation and Enrichment, which covers the components the program assembles, and Build Provenance and Attestation (SLSA), which covers how the build was performed. It is distinct from all three because those record provenance when the artifact is produced, while this one checks that the thing actually running still has the provenance recorded for it.
- **Declined:** SR-4(2) is not reopened, since Base Image Lineage Report holds the tracking and tracing of the base image chain. CM-14 is deliberately not claimed, because the signed-component obligation is already split six ways. Image Signing, Signed/Verified Pipeline Definitions, and Artifact Bundle Integrity Verification hold it in this domain, while Signed/Hashed Reference Models, Training Artifact Signing, and the Artificial Intelligence domain's own Signed/Verified Training Pipeline Definitions hold it in that domain. Moreover, an image from an untrusted registry that happens to carry a valid signature is still the finding this outcome exists to raise, which makes this a source question rather than a signature question. CM-7(5) is not claimed either, because Execution and Device Control owns software allowlisting, and neither is CM-8(3), which Deployment Inventory Report holds for the deployed-component axis.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the resolution check runs against the program's own deployment platforms and its own approved registry list wherever workloads are scheduled.
- **Air-Gapped/Isolated:** retained because the trusted registry in that posture is a mirror inside the enclave and the same verification applies. That posture adds the failure mode of an image hand-carried across the transfer boundary and loaded directly onto a host, which is exactly the bypass this outcome is positioned to catch.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under STIG Risk Tracking.

**Affected Components:**

- **Artifact/Model Registry:** the trusted registry every running image is expected to resolve to and the approved-source list the check is made against.
- **Container:** the deployed workload whose image source is resolved, and where an image arriving from anywhere else is what the report raises.

**Security Impact:** Moderate, since signature verification at deploy already refuses an image the program's own build did not sign, leaving this report to catch whatever gets past that check.

#### AP-5.3.1: Trusted Registry Source Validation

**Description:** Resolve the registry source of every running workload's image against the program's list of approved registries on an ongoing basis, and record each result against the deployment it describes.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. Resolution has to be by registry host and image digest rather than by tag, since a tag is a mutable pointer that can be made to read like a trusted-registry reference while resolving to content the trusted registry never held.

Where the platform supports an admission controller that enforces the registry allowlist, enforce there and treat this report as the assurance that the enforcement is switched on and covers every namespace, because a preventive control nobody verifies is indistinguishable from one that was disabled for a migration and never restored. Mirrored and proxy registries need an explicit decision recorded in the approved list, as a pull-through cache is a trusted registry only if the program says which upstreams it may cache from.

#### AP-5.3.2: Non-Trusted Registry Usage Detection and Alerting

**Description:** Alert the security organization whenever a workload resolves to a registry outside the approved list, identifying the image, the namespace or host running it, and the identity that deployed it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The deploying identity is the field that determines what happens next, because the same alert means a broken pipeline configuration when it names a build service account and something else entirely when it names a person with cluster access.

The alert routes into the Operate pillar's incident handling rather than into a build queue. An untrusted image running in a fielded environment has already bypassed every build-time control the program relies on, and treating it as a pipeline defect defers the only question worth asking, which is what else that path was used for. Suppressing repeat alerts for a known-benign source is a request to add that source to the approved list, decided and recorded there rather than in the alerting rule.

### AP-5.4: Registry Hygiene Report

**Description:** Registries accumulate, since every build leaves an image behind and the ones nothing references any longer are still perfectly deployable. Detect stale and orphaned images against the program's retention rules, remove what has passed its window, and report standing conformance to those rules so the registry's contents remain a bounded and explainable set. Retention has a floor as well as a ceiling, because the prior versions a rollback depends on are precisely the ones an age-based cleanup takes first.

**NIST Control Mapping:**

- **CM-2(3) (partial):** retaining a defined number of prior deployable versions to support rollback, which is the container-registry analogue of the enhancement's baseline-configuration-file subject. Certification to Field's Application Rollback, Progressive Delivery, and Feature Flag Governance builds the rollback those versions exist for, and the minimum depth reported here is set by what that outcome's recovery path requires rather than chosen independently. It is partial because the versioned baseline and template artifacts themselves are retained in the source platform under the change-control outcomes of Development and Continuous Integration rather than in the registry.
- **SI-12 (partial):** managing and retaining the registry's stored content in accordance with the program's retention requirements and removing what has passed them. This outcome takes only the build-artifact slice, while the Artificial Intelligence domain's Model Registry Hygiene Report takes the equivalent slice for model artifacts, and program-wide records management remains the Manage pillar's.
- **Declined:** citing CM-2(3) is deliberately not a reopening of CM-2, which is held at several disjoint scopes across Device and Infrastructure and by Runtime Security Baseline for the application release. The enhancement's subject is how many prior versions survive, which none of those claims addresses. SI-12(3) is likewise not cited, because the disposal enhancement's techniques address sanitization to the point that recovery is infeasible, which is the Data domain's media and data disposal subject. Cleanup here, on the other hand, is ordinary lifecycle deletion of build artifacts, and MP-6 is not claimed for the same reason.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** retention rules are applied to a registry the program operates itself, an in-enclave mirror included, so the cleanup and the conformance report need no reachability beyond it.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under STIG Risk Tracking.

**Affected Components:**

- **Artifact/Model Registry:** the store whose contents are measured against the retention rules and from which expired images are removed.
- **Container:** the images themselves, whose rollback depth and reachability decide which of them may be deleted.

**Security Impact:** Low, because the deployment gates and admission checks stand between an image left in the registry and a fielded environment. However, it is not negligible, since an orphaned image can carry embedded credentials and unpatched libraries indefinitely and no scanner reports on what nothing references.

#### AP-5.4.1: Stale/Orphaned Image Detection and Cleanup

**Description:** For a repository with no retention window yet on record, decide the window and the minimum rollback depth, drawing the depth from Application Rollback, Progressive Delivery, and Feature Flag Governance's recovery-path requirement, document both in the ASP, and on a scheduled basis delete the images that no running deployment or tagged release references, that fall outside the window on record, and that no rollback target depends on.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the disposal half of the outcome's SI-12 (partial) mapping. The check is reference-based first and age-based second, because deleting by age alone is how a program discovers during an incident that the version it needs to roll back to is gone.

Reachability is computed from the observed deployment state Deployment Inventory Report collects rather than from what the pipeline believes it deployed, since an image still running somewhere the pipeline has forgotten about is the one case where the two answers differ and the only case that matters. An image and the signature, SBOM, and attestations that reference it are removed together, as an attestation whose subject no longer exists is a dangling record that will eventually be read as evidence of something.

#### AP-5.4.2: Registry Retention Policy Compliance Reporting

**Description:** Report registry contents against the program's documented retention rules, showing which repositories exceed their window, which have fallen below the minimum rollback depth, and what was removed in the period.

**Control Type:** Documentation

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(3) (partial) mapping, the rollback-depth column being the part of the report the enhancement is actually about. The retention rules are a documented program decision recorded alongside the other release and gate criteria rather than a setting discovered by reading the registry's configuration, since a rule that exists only as a tool setting cannot be assessed against and gets changed to make a cleanup job finish.

Reporting what was removed matters as much as reporting what remains, because a deletion of something still referenced is the failure mode of this capability and it is silent unless the report names it.

### AP-5.5: Deployment Inventory Report

**Description:** Knowing what the program authorized for deployment is a different question from knowing what is deployed, and only the second one can be put to a running environment. Collect the application versions actually running in each environment directly from the platforms running them, compare that observed state against the record the certification gate created, and raise every difference as drift. A version nobody authorized, an environment nobody expected, and a release still serving traffic months after its successor shipped are all invisible in the authorized record and obvious in the observed one.

**NIST Control Mapping:**

- **CM-8(2) (partial):** the automated maintenance of inventory currency and accuracy from observed runtime state on the application-deployment axis specifically. This subject is split from the claim Asset Inventory and Discovery already holds under the same enhancement, through its Asset Discovery activity, for the device and platform estate. Application Registration and Inventory Logging records under CM-8(1) what the deployment declared it was installing, and Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery hold the base-control obligation for the device and platform estate. Thus, what is added here is the environment's own account of which application release it is running. It is partial because that account covers the application-deployment axis rather than the full component inventory the enhancement contemplates, and the Artificial Intelligence domain's Model Registry Hygiene Report holds the equivalent enhancement slice for model artifacts.
- **CM-8(3) (partial):** one of four independent slices of automated unauthorized-component detection. It is split by subject rather than by mechanism from the active discovery Asset Inventory and Discovery performs, the passive protocol-aware fingerprinting its OT sibling performs, and the registry-source validation the Artificial Intelligence domain's Trusted Model Registry Source Validation performs. An unauthorized application version running on a fully inventoried, fully managed, fully compliant host is invisible to all of those, and it is precisely what drift detection here surfaces.
- **Declined:** CM-8 base and CM-8(1) are deliberately not reopened, and Resource Tagging and Ownership Strategy holds CM-8(4) full, so the ownership attribution on a drift finding is resolved through that taxonomy. CM-2 and CM-6(1) are likewise not reclaimed. Runtime Security Baseline evaluates a candidate release against the baseline before it ships, which is a settings-conformance question about a specific release, while this outcome asks which release is present at all. A release that passed that check remains drift if it is running where it was never authorized to run. CA-7 is not claimed here, since Unified Vulnerability Dashboard holds the application status reporting slice of the base control.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** collection reads the deployment platforms the program itself operates. In an isolated enclave it runs inside the boundary and its output crosses out with the program's other reporting, which makes collection frequency the constraint rather than reachability.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under STIG Risk Tracking.

**Affected Components:**

- **First-Party/Custom Application Code:** the application whose running release, image digest, and environment are the observed state compared against the authorized record.
- **Compute:** the hosts and namespaces the deployments occupy, which is what makes an unexpected environment or a silently vanished deployment visible as drift.

**Security Impact:** Moderate

#### AP-5.5.1: Deployed Version/Environment Inventory Collection

**Description:** Collect the running application version, image digest, environment, and host or namespace from each deployment platform continuously, and write the result into the program's authoritative inventory as observed state held alongside the authorized record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(2) (partial) mapping. Observed and authorized state are stored as separate fields on the same inventory record rather than one overwriting the other, because an inventory that accepts whatever the environment reports as the truth has stopped being able to detect drift and has become a mirror of it.

Collection reads the platform's own API rather than the pipeline's record of what it deployed, since the pipeline can only report what it believes it did and every interesting divergence is a case where that belief is wrong. In an air-gapped enclave the collection runs inside the boundary and its output crosses out with the program's other reporting, which makes collection frequency the constraint rather than reachability.

#### AP-5.5.2: Inventory Drift Detection

**Description:** Compare observed deployment state against the authorized record on every collection cycle, and raise each unmatched version, unexpected environment, and missing deployment as a drift finding routed for disposition.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(3) (partial) mapping. Three drift classes deserve different handling and are worth separating in the finding. These are a version running that was never authorized, an authorized version running somewhere it was not authorized to run, and an authorized deployment that has silently disappeared. The first is a potential incident and routes to incident handling, the second is a configuration failure that routes to the owning team, and the third is an availability question the program may already know about.

The disposition that must never be available is closing a drift finding by updating the authorized record to match what was found, which converts a drift detector into an inventory refresher and produces a permanently clean report.

### AP-5.6: Unified Vulnerability Dashboard

**Description:** Each scanning and testing outcome in this domain reports truthfully about one narrow surface, and none of them describes the application, which is why an engineer asked what is currently open against a fielded system has to visit eight consoles to answer. Aggregate the findings those outcomes produce into one continuously updated store, correlate them so that one weakness reported by three tools is one item and an exposure path that exists only across tools becomes visible. Present the result as a prioritized view the program's stakeholders read instead of the individual tools. What this outcome holds is the standing posture of the fielded portfolio rather than a certification decision about any single release.

**NIST Control Mapping:**

- **RA-5(6) (full):** the automated comparison of the results of successive scans, which this outcome centralizes for the whole domain. STIG results reach this view through the register STIG Risk Tracking maintains, and this outcome determines nothing about a finding that its sources did not already determine.
- **RA-5(10) (full):** correlating the output of the program's scanning tools to determine the presence of multi-vulnerability and multi-hop exposure, which is the substance of the aggregation activity rather than a byproduct of it. No other outcome in the framework claims either enhancement. The several RA-5 base claimants, namely Container Scanning, DAST, Dependency Review, Fielded Dependency Vulnerability Monitoring, Endpoint Detection, Vulnerability and Patch Management, and the Artificial Intelligence domain's AI Dependency Vulnerability Scanning and Automated Retraining Pipeline Security Assessments and Patching, each cite the base explicitly. They do so on the grounds that RA-5's enhancements address cadence, breadth and depth, privileged access, and trend analysis rather than the scanning surface they establish.
- **CA-7 (partial):** the security status reporting element of the base control, scoped to the application portfolio's vulnerability posture. It is an independent slice alongside the identity and account-management slice AMP Compliance Verification holds and the fielded-model behavior slice the Artificial Intelligence domain's Model Drift Detection and Alerting holds. The Manage pillar's Continuous Monitoring Plan (ConMon) holds the strategy, metrics, and assessment-frequency elements, while program-wide continuous monitoring across all control families remains the Operate pillar's. The separation from Deployment Risk Threshold Evaluation is stated from that outcome's side and holds from this one. Both read the same tool output, but that outcome computes a score bound to one candidate release and consumed once by the gate deciding whether to field it. This one, on the other hand, maintains the continuing view of what is open across everything already fielded. A view that changes as findings arrive cannot serve as the record of what was known at the moment a release was certified.
- **Declined:** RA-5(4) is held full by External Attack Surface Management and is not reopened. No RA-5 base claim is taken here either, because this outcome performs no scanning of its own, and claiming the base would double-count surfaces its inputs already hold.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the aggregation consumes output the program's own tools already produce inside its own environments. In an isolated enclave, the store and the views run in the enclave alongside the tools feeding them.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under STIG Risk Tracking.

**Affected Components:**

- **Application/API:** the fielded application portfolio whose standing open-finding population the view describes.
- **Compute:** the hosts the findings are attached to, which is what turns a library-level result into an exposure with a location and an owner.
- **Database Service:** the aggregated finding store itself, which appends every run rather than overwriting it so the successive-scan comparison has a prior run to read.

**Security Impact:** Moderate

#### AP-5.6.1: Vulnerability Data Aggregation Across Scanning Tools

**Description:** Ingest the machine-readable output of every scanning and testing outcome in the domain into a common finding schema, normalized through SARIF for scan and test tool output and through the CycloneDX and VEX documents the dependency-scanning activities already produce, then deduplicate the findings that describe the same weakness in the same component and correlate across sources so exposure paths no single tool reports become visible.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Extensive

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's RA-5(6) and RA-5(10) mappings. Normalization is where the build succeeds or fails, and the hard part is component identity. Without a common identifier such as a package URL, a CPE, or an image digest, the same vulnerable library reported by the dependency scanner, the image scanner, and the SBOM tooling stays three findings. A count that triples when a tool is added measures tool coverage rather than risk. Scan results are stored per run and appended rather than overwritten, because the trend comparison the outcome claims requires the prior run to still exist.

A tool that cannot emit machine-readable output cannot participate at all, which is the same constraint the release gate's scoring model imposes upstream and makes it a tool-selection requirement rather than a problem to be solved here. The expected format for that output is SARIF, the OASIS interchange standard already supported by most SAST, DAST, IaC, and secrets-scanning tools. Thus, onboarding a new tool is ordinarily a matter of enabling its existing SARIF output rather than building a bespoke translator. A tool with no SARIF support is onboarded by mapping its native output onto SARIF's result object rather than by extending this outcome's schema to match the tool. The dependency dimension is not re-specified here, since it already arrives normalized as the CycloneDX bill of materials SBOM Generation and Enrichment produces and the VEX statements Vulnerability Exploitability eXchange (VEX) Statement Production issues. This activity ingests those documents directly rather than asking the dependency scanners to also emit SARIF.

The component-identity resolution and the cross-source correlation built on top of it are what put this beyond a typical Moderate-term, High-effort integration. Every producing tool has to be onboarded to a common schema, and every component identifier has to be reconciled across ecosystems that name the same library differently. In addition, the correlation logic has to be validated against known-duplicate cases before anyone will trust a count, which makes this a multi-team build against a moving set of sources rather than a connector. It is Automate rather than Visualize because this is the ingestion and correlation pipeline underneath the views its sibling activities present, and it produces no view of its own.

#### AP-5.6.2: Unified Risk Scoring and Prioritization View

**Description:** Present the aggregated findings as a ranked view driven by exploitability, reachability, asset criticality, and remediation-clock status, so that the order the list is worked in reflects program risk rather than raw severity counts.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The weighting reuses the model Risk Scoring Model Definition documents for the release gate rather than introducing a second one, because a program with two risk scores that disagree has neither, and the difference between the two uses is what the score is computed over and when, not how a finding is weighed.

Ranking has to be actionable to be worth building, which means the top of the list resolves to a component, an owner, and a fix rather than to a severity band. A view whose first screen is a set of counts sends every reader back to the tool that produced them. Criticality is read from the application records Application Registration and Inventory Logging maintains rather than estimated here.

Two of the four ranking inputs are weaker than the view will make them look, and the limitation is worth recording rather than discovering. Exploitability ranking depends on externally published feeds, such as CISA KEV and EPSS, which are network-published and reach an isolated enclave only through an in-enclave mirror whose refresh cadence the program has to document, since a stale mirror silently ranks a newly weaponized vulnerability as ordinary. Reachability depends on call-graph or runtime instrumentation this domain does not currently establish anywhere. Until it does, reachability is an analyst judgment recorded against a finding rather than a computed property, and the view should present it as such rather than implying a precision it does not have.

#### AP-5.6.3: Dashboard Access and Stakeholder Reporting

**Description:** Give the PMO ISSE, ISSM, development teams, and the AO scoped access to the cut of the view each one needs, and issue a recurring posture report generated from the same data so the program's written status statements and its dashboard cannot disagree.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping, since the reporting element of the base control is what turns an available view into a delivered status. Audiences need genuinely different cuts. A development team wants its own components with fixes attached while the AO wants the portfolio's aging and trend, and serving both from one screen produces a screen neither reads.

Access is scoped rather than open, because a complete, current, ranked list of what is exploitable in a fielded system is a targeting document, and the same aggregation that makes it useful to the program makes it useful to anyone else who reaches it. The recurring report is generated from the store rather than assembled by hand, so the figures briefed and the figures displayed have one source.

### AP-5.7: Runtime API Inventory and Governance

**Description:** Schema-driven testing can only attack the interfaces a schema declares, so the endpoints that matter most are often the ones no contract mentions, such as the debug route left enabled, the internal service quietly reachable from outside, or the version-one API nobody retired. Discover the APIs actually answering requests in the running environment, reconcile them against the declared contract, and enrich every surviving entry with the owner, data classification, and authentication method that determine how it must be governed. Reach a retire-or-govern determination on each undeclared interface the reconciliation surfaces and hand the resulting inventory to the Network and Environment domain's Web Application Firewall, whose gateway enforcement is what keeps an interface nobody declared from remaining reachable.

**NIST Control Mapping:**

- **SA-11(6) (partial):** the completion of the forward reference API Security Testing makes, since that outcome reviews the exposed interfaces a schema declares before deployment and defers the undeclared ones here. It is one of three slices of the enhancement, alongside that outcome and the Artificial Intelligence domain's Training Pipeline API/Interface Testing, which holds the training platform's control-plane interfaces. All three are tracked together before the enhancement can be treated as satisfied.
- **CM-7(1) (partial):** the identify-and-decide dimension alone, namely the review that finds an unnecessary interface and the determination of what becomes of it. It covers a surface disjoint from the two the enhancement's other independent claimants cover. The Device and Infrastructure domain's Unapproved Service Usage Monitoring and Alerting enumerates running services on agentable hosts against the permitted-service policy, and the Network and Environment domain's Insecure Services and Protocols observes protocols on the wire. However, an undeclared HTTP route inside an authorized application, served by an authorized process over an approved protocol, is invisible to both and is exactly what this outcome identifies. The determination reached here is carried out elsewhere, by the enhancement's fourth claimant. The Network and Environment domain's Web Application Firewall holds CM-7(1) (partial) for the enforcement dimension through its API Gateway Runtime Policy Enforcement activity, which refuses traffic to any route this inventory does not list. Those two claims are one obligation on one surface split by function rather than a further surface split, so an assessor reads them as a pair, and the enhancement's four claimants are carried as a single group.
- **Declined:** AC-3 and AC-6 are deliberately not claimed for the authentication and authorization method an inventory record carries, since the record names the mechanism the Identity domain establishes rather than establishing any of it. This is the same position API Security Testing takes. The SC-5 family is not reopened for rate limiting, because this outcome enumerates interfaces rather than bounding what may be sent to them. CM-8(4) is not claimed for the ownership field, since Resource Tagging and Ownership Strategy holds the accountability enhancement full and the API record reconciles to it rather than duplicating it. AC-4 and its enhancements are not claimed either. The Network and Environment domain's data-flow claims govern flows between security domains, whereas this outcome's subject is which interfaces exist, who owns them, and whether they were ever declared.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** discovery reads gateway, service-mesh, and load-balancer telemetry the program's own environment produces, so an undeclared route is as discoverable inside an isolated enclave as anywhere else.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under STIG Risk Tracking.

**Affected Components:**

- **API/Interface Contract:** the declared schema the discovered routes are reconciled against, and the enriched inventory record that survives the reconciliation.
- **Load Balancer/Reverse Proxy/API Gateway:** the telemetry source discovery observes, and the enforcement point to which the finished inventory is handed.

**Security Impact:** Moderate, since the WAF, external attack surface management, and penetration testing still reach many undeclared endpoints that answer requests.

#### AP-5.7.1: Shadow/Undocumented API Discovery

**Description:** Discover the API endpoints actually serving traffic by observing gateway, service-mesh, and load-balancer telemetry, and flag every route no published schema declares as an undocumented interface requiring disposition.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries both of the outcome's mappings. Discovery works by observation rather than interrogation, because an endpoint that answers only its own callers, is reachable only from inside the mesh, or responds only to an undocumented header will never appear in a crawl and will appear in traffic the first time it is used. Superseded API versions are the most common finding and the easiest to wave through, and they are also where the weakest authorization logic in the application usually lives, since the reason the version was replaced is frequently the reason it should not still be answering. A route seen once and never again is still a finding, as an endpoint used annually is exposed continuously.

Route-level observation is the mechanism's limit for two interface styles a program may field, and the gap is silent rather than obvious. A GraphQL endpoint presents to a gateway or a service mesh as a single route, so route-level discovery reports one endpoint and none of the operation surface behind it. A gRPC service presents as HTTP/2 paths the observer cannot reconcile against anything without the proto descriptor. The correction in both cases is operation-level parsing rather than a second discovery mechanism. Specifically, the program reads the GraphQL operation name from the request body and resolves the gRPC method from the :path pseudo-header against the program's proto registry, so the inventory holds operations rather than one entry standing in for hundreds.

#### AP-5.7.2: API Inventory Enrichment

**Description:** Record for each inventoried API its accountable owner, the classification of the data it carries, and the authentication and authorization method it enforces, drawing those values from the taxonomies the program already maintains rather than defining new ones.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** These three fields are recorded because each answers a different question asked under time pressure, namely who to call, what was exposed, and whether it was exposed to anyone at all. Classification comes from the Data domain's assignment and ownership from the taxonomy Resource Tagging and Ownership Strategy defines, so the API record points at those rather than restating them.

An API whose authentication method is recorded as unknown is not an API with no authentication but an API nobody has looked at. The two are worth distinguishing in the record because the second is a task and the first is a finding. The cadence is event-driven because these values change when ownership moves, when the data handled changes, or when the authentication method is altered, none of which follows a calendar.

### AP-5.8: Secrets Management Audit

**Description:** Secrets Management Audit answers a question source scanning cannot, namely which credentials a deployed workload actually holds, where each one came from, and whether anything is still calling it. Enumerate the secrets present in every deployed environment, reconcile that inventory against what the program's vault issued, and audit usage so that an orphaned or idle credential is retired rather than left live. Drive each finding to rotation and revocation, treating any secret found outside the vault as compromised from the moment it was placed there.

**NIST Control Mapping:**

- **IA-5(7) (partial):** the deployed-runtime dimension. This outcome finds unencrypted static authenticators embedded in the environment an application actually runs in, such as its image layers, environment variables, mounted configuration, orchestration secret objects, and scheduled job definitions. The source-level gate sees none of these once the artifact has left the repository. It joins the group already tracked jointly against this enhancement. In that group, Secret Scanning owns the developer-workflow gate over source, and CI Credential and Secrets Management owns the pipeline's own credentials. The Identity domain's Secrets and Credentials Detection, Secrets and Credentials Protection, and Native/Local Credential Elimination own standing detection, the vaulted destination, and removing the need for a credential at all. The Artificial Intelligence domain's Training Code Secret Scanning, Training Credential Secrets Management, and Third-Party/Foundation Model API Dependency Governance own the notebook and training-code surface, the training platform's own credentials, and the keys held for external model APIs.
- **Declined:** no IA-5 base claim is opened, because rotation and revocation execute through the Identity domain's vault and rotation machinery rather than being reimplemented here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** enumeration and vault reconciliation run against deployed environments the program operates itself, an isolated enclave included, where the vault and the workloads sit inside the same boundary.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under DAST.

**Affected Components:**

- **First-Party/Custom Application Code:** the deployed workload whose image layers, environment variables, mounted configuration, and job definitions are swept, and which is moved onto a vault-issued reference once a finding is closed.
- **Compute:** the hosts and orchestration platforms holding the secret objects and scheduled job definitions the enumeration reaches.
- **Application and Service Account Identity:** the non-person credentials the inventory is reconciled against vault issuance records for, and the population from which an orphaned or idle finding is retired.

**Security Impact:** Moderate, because the vault, CI credential management, and secret scanning already keep most credentials controlled, leaving this audit to find what escaped them at runtime.

#### AP-5.8.1: Runtime Secrets Inventory and Usage Audit

**Description:** Enumerate every secret present in each deployed environment, reconcile the result against what the vault issued, and correlate each entry with vault access records so that unvaulted, orphaned, and idle credentials all become visible in one inventory.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping. Reconciliation against the vault is what turns a list into a finding, because a credential the vault has no record of issuing is by definition one nobody can rotate on request and one whose owner is unknown.

The surfaces worth enumerating are the ones deployment adds rather than the ones the repository already carried, which is what keeps this distinct from the source-level sweep Secret Scanning performs. It is tagged Automate because the enumeration and reconciliation run continuously across every deployed environment, replacing an audit no team performs by hand at that frequency.

#### AP-5.8.2: Audit Finding Remediation and Rotation

**Description:** Close each audit finding by rotating and revoking the exposed credential through the program's vault, moving the consuming workload onto a vault-issued reference, and retiring the credentials the usage audit shows nothing is calling.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Deleting the exposed copy is not remediation, since the credential's value was disclosed the moment it was written somewhere unvaulted and every clone, image layer, backup, and log of that environment still holds it. Rotation is the remediating action and cleanup is hygiene on top of it, which is the same position Historical Repository Scan and Remediation takes toward rewritten commit history.

The rotation itself runs through the Identity domain's vault machinery, so what this activity owns is the disposition and the verification that the consuming workload still functions once the credential changes, which is the step programs skip and then learn about during a release. Retiring an idle credential needs that same verification, because "nothing is calling it" is a statement about the observation window rather than about the credential.

### AP-5.9: Runtime Application Self-Protection (RASP)

**Description:** A fielded request is inspected at the network edge by a filter that reads bytes without knowing what the application will do with them, and on the host by an agent that watches processes without knowing which application call produced them, and by nothing at all inside the code making the decision. Instrument the fielded application so the interpreter, deserialization, file, and outbound-call operations a request actually triggers are evaluated in their calling context, and define which detections are reported and which are refused outright. What in-process instrumentation contributes is the certainty the two outer layers never have, since a suspicious payload is only a probe until the process is about to act on it. Performance is the adoption constraint and belongs in the decision rather than being discovered afterward, because instrumentation on every request through a hot path is a capacity question before it is a security one.

**NIST Control Mapping:**

- **SI-7(17) (partial):** the only claim of the enhancement in the framework, which requires implementing controls for application self-protection at runtime, and that is what in-process instrumentation carrying an enforcement policy is. It is partial rather than full because the domain's scope statement places client-side, mobile, thick-client, and desktop software outside it. A program fielding software of those kinds carries the enhancement for that population through its own tailoring, with the residual recorded under the Control Mapping Methodology's gap identification step. The three-layer relationship is worth stating because a program that has any one layer is routinely told it has the others. The Network and Environment domain's Web Application Firewall filters at the edge on the request as it appears on the wire. Meanwhile, the Device and Infrastructure domain's Container/Workload Runtime Protection (CWPP) and endpoint detection watch process, file, and network behavior on the host. Neither can observe that a particular string arrived as a request parameter and is about to be concatenated into a query, which is the single observation separating an attack from a benign input containing the same characters.
- **Declined:** SI-4 is deliberately not claimed, because the framework's SI-4 slices rest on monitoring network traffic and host telemetry for indications of attack. What this outcome adds is enforcement inside the process rather than a further monitoring surface, and its detections are routed into the same Operate pillar incident handling those slices feed. SI-10 and its enhancements are not reopened either, since input validation is the application's own obligation, verified by API Security Testing and compensated for at the edge by Web Application Firewall. The instrumentation here, on the other hand, observes what an unvalidated input reaches rather than validating it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the agent runs inside the program's own application process and enforces from a policy the program writes, so it needs no external service and applies wherever the application is fielded, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** excluded on the basis set out under STIG Risk Tracking.

**Affected Components:**

- **First-Party/Custom Application Code:** the fielded application the agent is loaded into, whose interpreter, deserialization, file, and outbound-call operations are what the policy evaluates.
- **Compute:** the runtimes and hosts the instrumented instances execute on, where coverage is verified and where the agent's own performance cost is carried.

**Security Impact:** Moderate, because the edge and host layers give real if partial compensating coverage for most of the same attack classes. It rises for a program whose application deserializes untrusted objects, renders templates from user-supplied content, or builds interpreted queries from request data, which is precisely where those layers are weakest.

#### AP-5.9.1: RASP Agent Deployment and Application Instrumentation

**Description:** Deploy the runtime self-protection agent into each fielded application's runtime, verify continuously that it is loaded and reporting for every deployed instance, and treat an instance running without it as a coverage gap rather than a tolerated exception.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(17) (partial) mapping, and it rises to Level 1 wherever the tailored baseline includes the enhancement, since the instrumentation is then the control rather than an improvement on it. Coverage verification is the half that decays, because an agent injected through a runtime environment variable or a base image layer is silently absent from any workload deployed a different way, and the resulting gap looks identical to an application nobody attacked. Therefore, the deployment record is reconciled against the running inventory Deployment Inventory Report collects rather than against what the pipeline believes it deployed.

Instrumentation is bound to the runtime and not to the program's intent, so an application on an unsupported language runtime records that fact and relies on the edge and host layers rather than leaving the activity open indefinitely. The agent runs inside the application's own trust boundary with the ability to halt a request, which makes it a component whose supply chain, update path, and failure mode belong under the same scrutiny as any other dependency, and its fail-open or fail-closed behavior is an availability decision the program makes deliberately rather than inherits. It is tagged Automate because the evaluation and the enforcement run on every request without a person examining any of them.

#### AP-5.9.2: RASP Detection and Blocking Policy Definition

**Description:** Define which detection classes the agent refuses outright, which it reports without interrupting the request, and which are suppressed, and record the policy and each per-application deviation with the program's other runtime baseline decisions in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Deploying in report-only mode first and promoting detection classes to blocking as each proves itself is the only sequence that survives production. This follows the same observe-then-enforce reasoning the Network and Environment domain's Web Application Firewall records under its API Gateway Runtime Policy Enforcement activity. An agent switched straight to blocking against an application nobody profiled refuses legitimate requests, and the resulting outage teaches the program to leave it off. The classes worth blocking first are the ones where a detection is close to unambiguous, such as a deserialization of an unexpected type, a query whose structure was altered by parameter content, or a file path resolving outside its intended root. Classes that depend on threshold or reputation belong in reporting.

A blocked request is a security event and not only a rejected one, so the policy states where the event is routed as well as what it does to the request, and a blocking decision made in the agent but recorded nowhere is a control with no evidence behind it. The policy is a documented risk decision the PMO ISSE owns and belongs with the program's other gate and baseline criteria, so an assessor can see what the fielded application was configured to refuse. It rises to Level 1 with its sibling wherever the tailored baseline includes SI-7(17).

### AP-5.10: Vulnerability Disclosure Program

**Description:** Someone outside the program will eventually find a weakness in something the program fields, and the only variable is whether they have a way to report it. Publish a disclosure policy stating what the program authorizes a researcher to test, what it commits to in return, and where a report goes, then triage what arrives against a defined clock and coordinate publication with the reporter. A finding that arrives through an unclear or unanswered channel does not disappear but instead goes somewhere else.

**NIST Control Mapping:**

- **RA-5(11) (full):** the enhancement's obligation, establishing a public reporting channel for vulnerabilities in the organization's systems and components, maps onto this outcome part for part, and no other outcome in the framework claims it. This is distinct from Penetration Testing, which holds CA-8 for testing the program commissions against a scope it defined and scheduled. Reports here, on the other hand, arrive unscheduled from parties under no engagement, which is what makes the intake channel and the response clock the substance of the control. A funded bug bounty is a separate program decision from the disclosure intake this outcome establishes and is not assumed by it. A program that later wants one settles the scope it will pay against, the payout schedule, the platform administering it, and the OPSEC exposure of publishing a target list to a paid researcher population. The disclosure policy decides none of these. The sequence matters in one direction only, since the channel works without a bounty while a bounty without a working channel has nowhere to deliver.
- **Declined:** RA-7 is deliberately not claimed, because a validated report is dispositioned through the remediation prioritization Vulnerability and Patch Management holds and the risk-acceptance path Deployment Risk Threshold Evaluation holds. This outcome supplies the finding rather than a third slice of the response. IR-6 is not claimed for the intake channel either, since an externally reported weakness is a finding until validation shows it was exploited, at which point handling transfers to the Operate pillar's incident process rather than remaining here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a published policy and a monitored intake channel are what any externally reachable footprint owes a researcher who finds something in it.
- **Cyber-Physical System (OT/ICS):** included, unlike the rest of this capability, because a researcher's report is not bounded by the delivery path the program's own tooling instruments. A finding concerning fielded control-system software arrives through the same channel and is triaged through the same workflow as any other.
- **Air-Gapped/Isolated:** excluded, and applicability is worth deciding explicitly during tailoring. A program whose entire footprint is isolated from public networks offers a researcher nothing to discover or test, and the AO is likely to tailor RA-5(11) out on that basis. This is the one exclusion in this capability resting on external reachability rather than on the delivery path.

**Affected Components:**

- **Application/API:** the externally reachable surface a researcher tests and reports against, and the system each received report is validated against before it enters remediation.

**Security Impact:** Moderate

#### AP-5.10.1: Vulnerability Disclosure Policy Publication and Researcher Intake Channel

**Description:** Publish a disclosure policy naming the systems in scope, the testing a researcher is authorized to perform, the program's response commitments, and a monitored intake channel, operate that channel so a report reaches a named recipient rather than an unread mailbox, and document the policy in the ASP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5(11) (full) mapping. The safe-harbor statement determines whether the channel is ever used, because a researcher weighing whether to report a finding to a Government program is weighing legal exposure, and a channel published without that assurance collects very little. Where researchers look is where the policy has to be, which in practice means a security.txt file at the well-known path and the program's public site rather than a page reachable only from an internal portal.

Scope and authorization language is settled with counsel and the PSO before publication, since stating what testing is authorized against a Government system is not a determination the PMO ISSE makes alone. The channel is continuous because it is operated rather than issued, and the policy itself is revised when the program's external footprint changes.

#### AP-5.10.2: Reported Finding Triage and Disposition Workflow

**Description:** Validate each received report against the fielded system within a defined acknowledgment and triage window, rate it using the program's existing severity scheme, and route confirmed findings into the same remediation and POA&M path an internally discovered finding takes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The clock is the commitment the program is judged on, and a published five-day acknowledgment answered in six weeks has produced a finding about the program rather than closed one about the system. Duplicate, out-of-scope, and non-reproducible reports receive a written disposition too, because the reporter cannot tell the difference between a report that was assessed and rejected and one that was never read, and only one of those outcomes keeps the channel working.

Confirmed findings enter the existing remediation register rather than a parallel one, so a researcher-reported issue and a scanner-reported issue compete for the same capacity on the same terms instead of being worked on urgency of embarrassment.

#### AP-5.10.3: Researcher Acknowledgment and Coordinated Disclosure Timeline

**Description:** Agree a disclosure date with the reporter at triage, keep them informed as remediation proceeds, and credit them at publication unless they decline.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The timeline is negotiated rather than imposed, since the reporter is under no obligation to wait and the only leverage the program has is the credibility of its own progress reporting. A classified or otherwise restricted program will be unable to confirm details publicly, which is a reason to agree early what can and cannot be said rather than to go quiet, because silence is what converts a coordinated disclosure into an uncoordinated one.

Credit costs the program nothing and is most of what a researcher is working for, and a program that withholds it will find its next finding published before it is reported.

### AP-5.11: Compliance Evidence Collection Automation

**Description:** The artifacts an assessor asks for already exist across this domain as scan results, gate decisions, approval records, attestations, and conformance reports, scattered across the tools that produced them and accurate only as of the day each was generated. Collect those artifacts automatically as they are produced, tag each to the control or controls it supports, and track how current each one is so an expired artifact surfaces before an assessor finds it. This is the Application domain's feed into the Manage pillar's program-level evidence repository rather than a second repository standing beside it.

**NIST Control Mapping:**

- **CA-7(6) (partial):** ensuring the accuracy, currency, and availability of monitoring results through automated mechanisms, scoped to the evidence the Application domain's capabilities produce. The Manage pillar's Compliance Evidence Collection and Retention outcome aggregates this and the other pillars' feeds into the program-level repository and owns retention, and the two are tracked jointly. The control tagging performed here records which control an artifact was produced in support of, in the same design-intent sense the NIST Control Mapping field carries throughout the outline, as the introduction's Design Intent vs. Compliance Evidence section describes. It does not make the artifact compliance evidence on its own. The implementation statements, assessment results, and control status that constitute the evidentiary record remain in the separately maintained requirements traceability artifact and the SSP this pipeline feeds.
- **Declined:** CA-5 and PM-4 are not claimed, since the plan of action is the Manage pillar's process and STIG Risk Tracking holds the application-layer STIG slice. CA-7(1) is not claimed because collecting an artifact automatically is not an independent assessment of it. SI-12 is not claimed here either, because the retention half of the evidence lifecycle belongs to the Manage pillar's repository, and the SI-12 slice this capability does hold is the registry housekeeping under Registry Hygiene Report.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** collection, tagging, and freshness tracking read artifacts the domain's own capabilities emit wherever the program runs its delivery path.
- **Cyber-Physical System (OT/ICS):** included because the mechanism reads artifacts the domain's capabilities already emit and tags them to the controls they support, which is indifferent to what the software those artifacts describe controls. Where the program builds control-system software through this pipeline, the scan results, gate decisions, and approval records it produces are collected and tagged on the same terms as any other. However, the firmware-specific delivery paths, such as PLC logic loaded through a vendor engineering workstation, remain with Device and Infrastructure's Secure OT/Legacy Device Baselines and IT/OT Zone and Conduit Segmentation.
- **Air-Gapped/Isolated:** included, with the export crossing the transfer boundary on the same controlled media path the program's other air-gapped exports use. That makes export cadence and the reconciliation of what was carried out the operational constraint rather than reachability, and a program in that posture should document both alongside its assessment schedule.

**Affected Components:**

- **Application/API:** the producing tools and gates the collection pipeline reads from, and the export interface the traceability artifact and the program's assessors consume.
- **Storage/Database:** the immutable artifact store holding each collected item with its generating context, which is what the currency and availability the enhancement names are measured against.

**Security Impact:** Moderate

#### AP-5.11.1: Automated Evidence Artifact Collection and Control Tagging

**Description:** Collect each evidence artifact the domain's capabilities emit at the moment it is produced, store it with the release, environment, and timestamp it describes, and tag it to the control or controls that artifact supports.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7(6) (partial) mapping. Collecting at production time is the whole distinction between this and an evidence drill. An artifact regenerated the week before an assessment demonstrates that the tool still runs, not that the control operated across the period being assessed, and the second is what was asked.

Tags are derived from the NIST Control Mapping values the outline's outcomes already carry rather than assigned by hand per artifact, which keeps one statement of what supports what and makes a mapping change propagate instead of being re-entered. Artifacts are stored immutably with their generating context, since an evidence record that can be edited after the fact is worth exactly what its weakest write permission allows.

#### AP-5.11.2: Evidence Freshness/Staleness Tracking

**Description:** Assign each evidence type a validity window derived from the cadence of the activity that produces it, and flag every artifact and every control whose most recent artifact has passed that window.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the currency dimension of the outcome's CA-7(6) (partial) mapping. The signal worth acting on is at the control rather than at the artifact, because a control whose most recent evidence is nine months old is indistinguishable, from outside, from a control that stopped operating nine months ago, and that is the finding the program wants to reach before an assessor does.

Validity windows are read from each producing activity's own ConMon Activity value rather than set independently, so a quarterly review produces evidence that expires quarterly and nobody has to maintain a second schedule. A control with no artifact at all is a distinct and more serious state than one with a stale artifact, and the tracking reports the two separately.

#### AP-5.11.3: Evidence Export Pipeline

**Description:** Export the tagged, current evidence set in a structured format the program's traceability artifact and its assessors consume directly, on a defined cadence and on demand ahead of an assessment.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The export exists because the SABER is not the traceability artifact and is not becoming one. Instead, this pipeline hands design-intent mappings and the artifacts behind them to the record that carries implementation statements and control status, and the boundary is what keeps the outline architectural. OSCAL is where the format decision earns its keep, since a structured control-oriented export is consumable by the traceability artifact, the SSP tooling, and an assessor's own tools without a transcription step at each hop.

The flow is one-way, so a correction belongs in the system that produced the artifact and re-exports from there. An evidence set edited downstream and an evidence set exported upstream will disagree, and the disagreement will be found during an assessment.

### AP-5.12: Fielded Dependency Vulnerability Monitoring

**Description:** Fielded Dependency Vulnerability Monitoring closes the gap between the two events Dependency Review and Vulnerability and Patch Management each cover, since a dependency judged clean at merge time does not stay clean. A third-party library whose code the program did not write is neither the vendor-issued update Vulnerability and Patch Management remediates nor the first-party code SAST and DAST scan. Re-scan the resolved dependency set of every fielded application against current vulnerability data on a recurring cadence, independent of any pull request or release event, so a CVE disclosed against a version already approved and already running is caught the same day the advisory publishes rather than at the next dependency bump a developer happens to make. Set, by severity, the maximum time a newly-disclosed vulnerable dependency may remain in a fielded application before it is remediated, and document that clock in the VPMP alongside the rest of the program's remediation schedule.

**NIST Control Mapping:**

- **SI-2 (partial):** fills the population Vulnerability and Patch Management's own boundary leaves silent. That outcome's own text draws its line at two populations. The first is code the program itself writes, handed to the Application domain's SAST/DAST remediation SLAs, and the second is a vendor-issued update for infrastructure, platform, or a self-hosted third-party or COTS product's own code. A third-party open-source library embedded in first-party code is neither. The claim is partial because Dependency Patch Timeframe Policy sets the clock and Continuous Dependency Vulnerability Rescanning performs the ongoing identification. Meanwhile, the deployment mechanism and the program-wide compliance tracking and exception workflow remain with Vulnerability and Patch Management's own activities for the populations it already owns.
- **RA-5 (partial):** the fielded, already-approved dependency scanning surface. It is a further slice alongside Dependency Review's admission-time scanning, Container Scanning's pre-deploy image scanning, and the Artificial Intelligence domain's AI Dependency Vulnerability Scanning, each disjoint by population and lifecycle stage. They are tracked together on the base control, which is cited for the same reason the others cite it. Specifically, RA-5's enhancements address update cadence, breadth and depth, privileged scanning access, and trend analysis rather than the scanning surface a scan establishes.
- **Declined:** SR-3 and SR-5(2) are not reopened, since Dependency Review's own admission-time acceptance policy holds both. This outcome re-scans a population already admitted under that policy rather than re-deciding whether it should have been.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the rescan runs against the program's fielded application inventory wherever it operates.
- **Air-Gapped/Isolated:** retained on the same terms as Dependency Review and Container Scanning, since the scanner runs inside the enclave against a mirrored advisory feed. That makes the mirror's refresh cadence the operational constraint rather than applicability.
- **Cyber-Physical System (OT/ICS):** included on the same basis Dependency Review records. The mechanism re-scans a dependency manifest and the transitive graph behind it, which is the same object regardless of what the resulting software controls. Thus, where the program fields control-system software through this pipeline, its dependencies are monitored on the same terms as any other.

**Affected Components:**

- **Third-Party Dependency (Embedded Library/Package):** the fielded, already-approved population this outcome re-scans, which is the same population Dependency Review admits and Base Image Lineage Report tracks at the base-image layer.
- **Application/API:** the fielded application the monitored dependencies are embedded in.

**Security Impact:** High

#### AP-5.12.1: Continuous Dependency Vulnerability Rescanning

**Description:** Re-scan the resolved dependency set of every fielded application against current vulnerability data on a recurring cadence, independent of any pull request or release event, and route each newly-disclosed finding to Dependency Patch Timeframe Policy's clock.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. The resolved set is the one to scan rather than the declared one, for the same reason the Artificial Intelligence domain's AI Dependency Vulnerability Scanning scans the resolved set of a training environment. A manifest names a handful of direct dependencies and resolves to a much larger transitive graph, most of which a developer never directly chose. Findings feed the Unified Vulnerability Dashboard's aggregation alongside every other scanning outcome in the domain. They route to Dependency Patch Timeframe Policy for a remediation clock rather than to Dependency Review, which governs admission of a new or changed dependency rather than remediation of one already running.

#### AP-5.12.2: Dependency Patch Timeframe Policy

**Description:** Set by severity the maximum time a newly-disclosed vulnerable dependency version may remain in a fielded application before it is remediated, and document the resulting timeframes in the VPMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-2 (partial) mapping, setting the organization-defined time period Continuous Dependency Vulnerability Rescanning's findings are measured against. It is the fielded-application-dependency counterpart to Patch/Vulnerability Remediation SLA Policy under Device and Infrastructure's Vulnerability and Patch Management and to the Artificial Intelligence domain's own Dependency Update/Patch Policy Enforcement, each setting the same kind of severity-tiered clock for the population its own domain owns.

## AP-6: Application Security Planning

Application Security Planning consolidates the secure-development determinations produced across the domain's other capabilities, namely Planning, Requirements, and Design, Development and Continuous Integration, Certification to Field, and Operations and Continuous Monitoring, into a single governing document. Without it, each capability's standards, criteria, and policy would stay scattered across separate outcomes. Non-functional security requirements, threat modeling methodology, secure coding and component standards, release risk-scoring, and runtime hardening and disclosure policy are all secure-development decisions in substance, even though different capabilities make them across the delivery lifecycle. The Application Security Plan (ASP) is where they become one referenceable, AO-facing artifact. However, unlike the Identity domain's Account Management Plan, this capability does not need its own compliance-verification outcome. Certification to Field's Branch Protection Compliance Report and Operations and Continuous Monitoring's Unified Vulnerability Dashboard already check live pipeline configuration and fielded application posture against the ASP across the domain, so a separate verification function here would only repeat their work.

### AP-6.1: Application Security Plan (ASP)

**Description:** The Application Security Plan (ASP) is the governing secure-development plan-type deliverable for the Application domain. Planning, Requirements, and Design, Development and Continuous Integration, Certification to Field, and Operations and Continuous Monitoring each hand their standards, criteria, and policy determinations to this single authoritative document rather than leaving them scattered across their own outcomes. Specifically, it gathers Non-Functional Security Requirements Definition and Threat Modeling Methodology Standardization from the first, Secure Coding Standard Definition, Approved Component and Paved-Road Template Catalog, License Acceptance Policy Definition, and Component Provenance Admissibility Criteria from the second, Runtime Configuration Baseline Definition and Risk Scoring Model Definition from the third, and RASP Detection and Blocking Policy Definition and Vulnerability Disclosure Policy Publication and Researcher Intake Channel from the fourth. It is the concrete artifact that operationalizes the program's secure software development process, giving the requirements, engineering, certification, and operations activities built around it one referenceable source.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed for the control's periodic-review clause, which requires that the documented development process, standards, and tools be reviewed on a defined frequency to determine whether they still satisfy the program's security requirements. This is a genuinely open dimension. Threat Modeling Methodology Standardization, Secure Coding Standard Definition, Approved Component and Paved-Road Template Catalog, and the other outcomes contributing to this plan each already hold their own SA-15 (partial) for the process, standards, and tools dimensions of their own individual determination. However, none of them reviews the complete documented process as one package on a fixed cadence, which only becomes possible once those determinations are consolidated into a single document here. The claim is disjoint by clause from all of them and tracked jointly. SA-15's other clauses are not reopened, and ASP Development and Authoring and ASP Review and Approval carry no independent mapping of their own.
- **Declined:** CM-9 is not claimed, because its subject is a configuration management plan, which the Device and Infrastructure domain's Configuration Management Plan (CMP) holds in full. The application-layer service-restriction and execution-control decisions nearest to it are already inside that plan's scope rather than this one's. PL-2 is not claimed, since its subject is the System Security Plan, held by the Governance domain's System Security Plan (SSP) outcome, and this plan documents the program's development process rather than any one system's control implementation. SA-3 is not reopened here. The sibling Capability Gap Identification and Planning holds its planning-and-resourcing stage partial, and this domain's later capabilities carry the remaining lifecycle stages individually rather than this plan, which compiles their standards rather than performing the lifecycle stages itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the ASP is a governing document authored, approved, and periodically revised for the program as a whole, so it is produced wherever the program develops software, ahead of and independent of where the resulting application is hosted.

**Affected Components:**

- **Application/API:** the application and interface estate whose secure-development standards, criteria, and policy the plan consolidates.

**Security Impact:** Moderate

#### AP-6.1.1: ASP Development and Authoring

**Description:** Author the Application Security Plan, consolidating the non-functional security requirements, threat modeling methodology, secure coding and component standards, license and provenance criteria, release risk-scoring model, and runtime hardening and disclosure policy produced across the domain's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the determinations produced across Planning, Requirements, and Design, Development and Continuous Integration, Certification to Field, and Operations and Continuous Monitoring are captured. These include Non-Functional Security Requirements Definition, Secure Coding Standard Definition, Approved Component and Paved-Road Template Catalog, and Risk Scoring Model Definition, among others. It is authored once those determinations exist and depends on them rather than defining them from scratch. It carries no independent NIST Control Mapping claim of its own, since the outcome's SA-15 (partial) periodic-review claim rests on ASP Periodic Review and Revision instead. Its One-Time issuance is thereafter kept current by ASP Periodic Review and Revision.

#### AP-6.1.2: ASP Review and Approval

**Description:** Route the drafted ASP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent NIST Control Mapping claim beyond the outcome's. Approval matters here for the same reason it does for the sibling Device and Infrastructure domain's Configuration Management Plan. An approved ASP describes the program's coding standards, approved components, and release risk thresholds in one place, and is therefore a document whose distribution and modification rights are worth fixing deliberately at approval rather than left implicit.

#### AP-6.1.3: ASP Periodic Review and Revision

**Description:** Review the ASP on a defined cadence and revise it to reflect changes in the program's secure coding standards, approved component catalog, threat landscape, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) periodic-review claim. Reviewing the complete documented development process, standards, and tools as one package on a fixed cadence is what consolidating them into a single plan makes possible, and no individual originating outcome performs that review on its own determination alone. It supersedes the One-Time issuance produced by ASP Development and Authoring, keeping the plan current as the determinations it consolidates across the domain's capabilities change over time.

