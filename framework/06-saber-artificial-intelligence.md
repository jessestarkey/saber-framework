# AI: Artificial Intelligence

Artificial Intelligence addresses the security of AI and ML systems across their full lifecycle. It carries the development-to-deployment discipline established for conventional software into risks specific to this class of system, whether the model is classically trained, a fine-tuned or foundation-model-backed generative system, or an agentic system built on one. Since a conventional application security program does not cover threats such as data poisoning, model extraction, adversarial inputs, and membership inference, this focus area treats them directly. It also addresses the retrieval, tool-use, and prompt-borne risks that generative and agentic systems introduce. Its scope spans scoping and design, data engineering, experimentation, training pipeline security, validation, certification to field, continuous training, model serving, and operational monitoring. First, data-engineering and training controls guard the integrity of training data and pipelines through poisoning detection, label and dataset lineage verification, and signed artifacts and AI bills of materials, with several controls inheriting provenance and classification decisions from the Data focus area. Second, serving and validation controls protect the deployed model through input and output validation, extraction and abuse monitoring, jailbreak and prompt-injection testing, adversarial robustness testing, and red teaming. Third, operational monitoring tracks model and data drift and sustains registry hygiene, closing the loop back to retraining when the model's behavior moves away from its validated baseline. However, when an AI system acts autonomously on the program's behalf, the bounded, attributable identity that governs what it may do is an identity concern rather than a model concern. That control lives in the Identity focus area's AI Agent Identities rather than being redefined here.

The AI/ML lifecycle diagram below follows the focus area's capabilities in the order stated above, with one representative gate per capability rather than every outcome. A new model passes through validation and certification before it is served. Continuous Training, however, is drawn as the loop it is rather than as a stage a model passes through once, carrying a retrained candidate from operational monitoring back through validation and certification. Model Serving's own request path is detailed separately where that capability begins below.

```mermaid
%%| label: fig-ai-ml-lifecycle
%%| caption: Figure 6-1: AI/ML Lifecycle
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"initial path to fielding"| LB(" ")
        LC(" ") -.->|"continuous training loop"| LD(" ")
    end

    subgraph AI1["Scoping, Requirements, and Design (AI-1)"]
        direction TB
        INTAKE["AI Use Case Intake<br/>and Onboarding<br/>AI-1.1"]
        TM["AI Threat Modeling<br/>AI-1.7"]
    end

    subgraph AI2["Data Engineering (AI-2)"]
        direction TB
        POISON["Data Poisoning Prevention<br/>and Detection<br/>AI-2.1"]
        PRIV["Training Data<br/>Privacy Controls<br/>AI-2.3"]
    end

    subgraph AI3["Experimentation (AI-3)"]
        direction TB
        SEE["Secure Experimentation<br/>Environment<br/>AI-3.1"]
        REFMODEL["Signed/Hashed<br/>Reference Models<br/>AI-3.3"]
    end

    subgraph AI4["Development and Continuous Integration (AI-4)"]
        direction TB
        SECRETSCAN["Training Code<br/>Secret Scanning<br/>AI-4.5"]
        SIGN["Training Artifact Signing<br/>AI-4.14"]
        BOM["AI-BOM Generation<br/>AI-4.15"]
    end

    subgraph AI5["Validation and Continuous Delivery (AI-5)"]
        direction TB
        RT["Red Teaming<br/>AI-5.7"]
        PIT["Prompt Injection Testing<br/>AI-5.2"]
    end

    subgraph AI6["Certification to Field (AI-6)"]
        direction TB
        GATE["Deployment Risk<br/>Threshold Evaluation<br/>AI-6.5"]
        KILL2["Rollback/Kill-Switch<br/>Readiness Check<br/>AI-6.6"]
    end

    subgraph AI7["Continuous Training (AI-7)"]
        direction TB
        RETRAIN["Retraining Data<br/>Integrity Checks<br/>AI-7.2"]
        EVALENV["Secure Model<br/>Evaluation Environment<br/>AI-7.3"]
    end

    subgraph AI8["Model Serving (AI-8)"]
        SERVE["see the model serving<br/>flow diagram in AI-8"]
    end

    subgraph AI9["Operations and Continuous Monitoring (AI-9)"]
        direction TB
        DRIFT["Model Drift Detection<br/>and Alerting<br/>AI-9.1"]
        RETRAINVERIFY["Retraining Pipeline<br/>Integrity Verification<br/>AI-9.3"]
    end

    AI1 --> AI2 --> AI3 --> AI4 --> AI5 --> AI6 --> AI8 --> AI9
    AI9 -.->|"drift or feedback triggers retraining"| AI7
    AI7 -.->|"retrained candidate re-enters the gate"| AI5
```

## AI-1: Scoping, Requirements, and Design

Scoping, Requirements, and Design settles what an ML system is allowed to be before anyone assembles a dataset or launches a training run. It decides whose data may be used and under what privacy constraints, which model the program will build on and what is actually known about its origin, how well that model has to hold up under adversarial pressure, and which ML-specific threats the design has to answer for. None of these questions gets asked about a use case nobody registered, which is why intake and onboarding comes first. It turns a request to build or repurpose a model into a recognized project, routed through the Manage pillar's AI/ML governance review, that owes the per-use-case work the later outcomes define.

This capability also depends on two prerequisites it inherits rather than restates. First, every dataset entering an ML training or evaluation pipeline must carry a chain of custody back to its declared origin, since a substituted or poisoned training set is an origin problem before it is a model problem. Second, every such dataset must carry current classification and sensitivity labels before use, since a model trained on mislabeled data inherits the wrong handling requirements for the rest of its service life. The Data focus area defines and enforces both controls, under Data Provenance and Lineage Verification and Data Discovery, Labeling, and Classification respectively, so they do not appear as outcomes here. Likewise, no enforcement lives in this capability, since the pipelines, gates, and runtime protections that carry out the remaining decisions belong to Data Engineering and the capabilities after it.

### AI-1.1: AI Use Case Intake and Onboarding

**Description:** AI and ML carry a governance obligation ordinary software does not, so the request that starts an AI project has to reach that governance before a corpus is assembled rather than after a model is trained. Stand up a single submission path through which a data scientist or product owner proposes a new model or a materially new use of one the program already fields, and capture the purpose, the accountable owner and sponsor, and the team's own account of the data, model sourcing, exposure, and autonomy involved. A model adopted ahead of any use case enters the same way, as a platform model with a sponsor and a deadline for its first use case. Then route the submission into the Manage pillar's AI/ML governance process and hold the use case open until that review records its decision. Keep the record thin and the authority external, since this outcome builds only the path in and the handoff out, not the risk tiering or the approval that gates it, and the provisional record it opens is not the authoritative model inventory entry that Model Registration and Inventory Logging writes at the certification gate once a specific trained model version exists.

**NIST Control Mapping:**

- **SA-3 (partial):** claimed partial for the project-initiation stage of the ML pipeline's own lifecycle, a subject slice of the claim the Application focus area's Application Intake and Onboarding also holds. The base control is cited because its enhancements cover preproduction environments, live data use, and technology refresh, none of which this outcome performs.
- **Declined:** RA-2 and RA-3 are not claimed, because the team's answers are self-declared rather than a categorization or an assessment. PT-2, PT-3, and RA-8 belong to Privacy Requirements Definition. CA-6 is not claimed, since admitting a use case is not an authorization to operate, and tiering and approval stay with the Manage pillar's AI/ML Governance Review Board.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five apply on the basis set out under Privacy Requirements Definition, since intake happens before any hosting decision for the use case.

**Affected Components:**

- **AI/ML System:** the ML use cases and platform models this front door registers, named at the system level because no certified model version exists yet for the use case.

**Security Impact:** Moderate

#### AI-1.1.1: Intake Request Submission and Initial Use-Case Registration

**Description:** Establish a single submission path through which a data scientist or product owner proposes a new ML use case, a materially new use of a model the program already fields, or a model adopted ahead of any use case, record the decision the model supports, the named model owner and program sponsor accountable for its security, and the expected delivery timeline as a provisional use-case record, and document the intake form's required fields in the AISP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the roles-and-responsibilities dimension of the outcome's SA-3 (partial) mapping, since naming an owner and sponsor fills the roles the control requires. A single path matters more for ML than for software, because notebook work can reach a fielded decision path without ever looking like a project. Registering a materially new use of an already-fielded model is in scope, since repurposing moves the privacy, threat, and governance picture without new code.

#### AI-1.1.2: Self-Reported AI Risk and Data Profile Questionnaire

**Description:** Have the requesting team answer a short, fixed questionnaire on the data sources and personal information the use case expects to consume, whether the model will be trained from scratch, fine-tuned, or obtained from an external publisher or hosted service, who can reach the inference interface, and whether the output is advisory or acted on automatically, then attach the answers to the intake record as self-reported, unverified input and document the questionnaire's fixed content in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** RA-2 and RA-3 are not claimed, because a team's unverified expectation is neither a categorization nor a risk assessment, and PT-2, PT-3, and RA-8 stay with Privacy Requirements Definition. Marking the answers unverified keeps an early guess from being read later as settled fact. This activity is Level 1, unlike the Application focus area's Level 2 questionnaire, because Privacy Requirement Derivation from Data Classification and Regulatory Scope and AI Threat Model Creation at Design-Review Gate both start from these answers.

#### AI-1.1.3: Governance Risk-Tier Routing and Review Board Submission

**Description:** Submit each completed intake record and questionnaire into the Manage pillar's AI/ML governance process for risk tiering and review board adjudication, and hold the use case open until that review's decision is recorded against the intake record, with no data engineering or training work authorized to begin before then.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the risk-management-integration dimension of the outcome's SA-3 (partial) mapping. CA-6 is not claimed, and the approval decision itself belongs to the Manage pillar's Use-Case Review/Approval Workflow. What is built here is the submission, the routing, and the hold, so nothing proceeds to data engineering while a decision is outstanding. Keep review turnaround short, because teams route around a slow board by prototyping first.

#### AI-1.1.4: Routing and Handoff to Scoping, Requirements, and Design

**Description:** On the recorded approval, have the intake tooling open linked, tracked items for the use case's Privacy Requirements Definition and AI Threat Modeling work, assign them to the named model owner, and carry the intake record, the questionnaire answers, and the assigned risk tier forward as their input.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no control claim of its own, since it is the mechanical consequence of the board's decision. It is Level 1 because a handoff that does not fire leaves the mandatory outcomes below it attached to nothing. Carry the answers and the assigned tier forward so privacy and threat work start from the existing profile and are scoped to the tier.

#### AI-1.1.5: Platform Model Intake and Expiry

**Description:** Route a model adopted ahead of any use case into the AI/ML governance process as a platform model, so the board records its sponsor, a provisional tier at the highest tier its likely uses could reach, an experimentation-only condition, and a removal review date, and document the expiry rule in the AISP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SA-3 (partial) mapping for a model with no use case yet, such as a foundation model or a shared embedding model. Admitting it is the board's recorded decision under Use-Case Review/Approval Workflow, and experimentation excludes training or fine-tuning on mission data. The provisional tier sets which suites characterize it, and the removal review keeps unused models from accumulating without an owner.

### AI-1.2: Privacy Requirements Definition

**Description:** Privacy Requirements Definition establishes what the program may do with personal information in an ML context. This is where the usual assumption that data can be deleted on request breaks down, because a trained model retains what it learned from a record long after the record itself is gone. Determine the authority and purpose limits governing the personally identifiable information in scope, specify which de-identification, anonymization, or differential privacy techniques the training and inference paths must apply and at what parameters, and baseline the resulting requirement set under formal approval. Later capabilities implement these requirements, while this outcome decides what they are.

**NIST Control Mapping:**

- **PT-2 (partial):** claimed partial for determining the authority under which the information in scope may be processed, since what a model learned from a record cannot be removed the way the record can. The base control is cited because its enhancements are tagging and enforcement mechanisms the Data focus area provides.
- **PT-3 (partial):** claimed partial for the purpose limits that authority carries, since data collected for one purpose is not automatically available to train a model for another.
- **RA-8 (partial):** claimed partial for the privacy risk assessment that sets which regimes and data categories are in scope. It has no enhancements.
- **SI-19 (partial):** claimed partial for deciding the de-identification requirement, while PII Detection and Redaction/Anonymization in Training Data holds the applying half.
- **SI-19(4) (partial):** claimed partial for requiring removal, masking, or replacement of direct identifiers, the deciding half on the same basis.
- **SI-19(6) (partial):** claimed partial for setting differential privacy parameters where the program elects that technique, again the deciding half only.
- **Declined:** data minimization is not claimed, since the Data focus area's Data Minimization Requirement Definition holds it under the DMP.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every outcome in this capability is design-time reasoning independent of hosting, so siblings cite this basis rather than restating it.
- **Cyber-Physical System (OT/ICS):** included on that same basis, and because sensor and imaging models near control systems train on identifiable imagery.

**Affected Components:**

- **Base/Pretrained Model, Fine-Tuned Model:** the privacy requirements govern training data the same way whether the model is trained from scratch or fine-tuned.
- **Object/File Storage:** the stores holding the training and evaluation corpora the requirements are written against.

**Security Impact:** Moderate, since the outcome sets requirements that Training Data Privacy Controls and Inference-Time PII Handling enforce, and Privacy-Attack Testing measures what reaches the weights whether or not the requirements were written down.

#### AI-1.2.1: Privacy Requirement Derivation from Data Classification and Regulatory Scope

**Description:** Determine which regulatory regimes and data categories apply to the datasets and inference inputs in scope, derive from the Data focus area's assigned classifications a numbered set of privacy requirements the ML system must satisfy, and document the requirements in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PT-2 (partial), PT-3 (partial), and RA-8 (partial) mappings. It is triggered by a new data source or a change in the model's intended use, not by a calendar. Settle purpose compatibility in writing before training, since data the program may store is not thereby authorized to train a model for a different mission.

#### AI-1.2.2: Differential Privacy/Anonymization Requirement Definition

**Description:** Specify which de-identification technique, namely removal or masking of direct identifiers, generalization, or differential privacy, applies to each data category in scope, state the parameters and the utility floor the chosen technique has to meet, and document the requirement in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19 (partial), SI-19(4) (partial), and SI-19(6) (partial) mappings. It is Level 2 as written and rises to Level 1 where the tailored baseline includes SI-19 because the system processes PII. State a utility floor alongside the privacy parameter, and set both with the Data Engineering engineers who must meet them, since a budget no achievable model meets gets relaxed under schedule pressure.

#### AI-1.2.3: Privacy Requirement Sign-Off and Baseline

**Description:** Obtain approval of the completed privacy requirement set from the accountable authority and the program's privacy stakeholders, then place it under version control as the baseline that data engineering, training, and serving work is measured against.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Baselining matters more for privacy requirements because a dropped one cannot be patched, and a model trained on data it should not have seen must be retrained. Where the program has a privacy office or designated privacy official, that reviewer is a required signatory, since confirming the PT-2 authority determination is theirs.

### AI-1.3: Model Selection and Justification

**Description:** Model Selection and Justification records why the program is building on one particular model rather than another, and what it knowingly accepted in choosing it. Define the security criteria a candidate architecture, vendor, or pretrained checkpoint has to meet, assess each candidate against its supply chain exposure, its licensing terms, and what its producer discloses about training corpus and origin, then document the resulting choice and its residual risks for approval. A model adopted without this record leaves the program unable to answer, later, what it was relying on when it decided to trust the weights.

**NIST Control Mapping:**

- **RA-3(1) (partial):** claimed partial for the supply chain risk assessment of a candidate model, its producer, and its declared corpus. Model Deployment Risk Threshold Evaluation holds the base RA-3 for the program's own releases.
- **SA-4 (partial):** claimed partial for the security criteria a candidate model must meet to be eligible, a model slice beside the Application focus area's Security Requirements Definition. The base is cited because its enhancements govern developer deliverables, not criteria.
- **SR-5(2) (partial):** claimed partial for assessing a model before selection, acceptance, or update. Dependency Review holds the software-component slice, since model weights are assessed against producer disclosures rather than a dependency graph.
- **SR-6 (partial):** claimed partial for assessing the model supplier itself. The base is cited because SR-6(1) tests delivered elements, and contractual flow-down stays with the Manage pillar's supply chain governance.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five apply on the basis set out under Privacy Requirements Definition, since selection is design-time reasoning.

**Affected Components:**

- **Base/Pretrained Model, Foundation Model:** the externally sourced checkpoints the program did not train, which the selection criteria and assessment are performed against.

**Security Impact:** Moderate rather than High because the record informs and constrains the choice without verifying anything itself, and the verifying function is held by Model Provenance and Integrity Verification.

#### AI-1.3.1: Model Architecture/Vendor Selection Criteria Definition

**Description:** Define the security criteria a model architecture, vendor, or pretrained checkpoint must satisfy to be eligible before candidates are shortlisted, covering disclosed training data, licensing terms, update and support commitments, and the evidence the producer will provide, and document the criteria in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-4 (partial) mapping. Write the criteria before candidates are on the table, since criteria drafted after prototyping tend to describe the model already chosen. Make evidence availability an explicit criterion, because many capable models ship with no disclosed corpus, signed artifacts, or support commitment.

#### AI-1.3.2: Model Risk Assessment

**Description:** Assess each shortlisted model against its supply chain exposure, its license terms and the obligations those impose on derived models, and what its producer discloses about the origin and composition of the corpus it was trained on.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3(1) (partial), SR-5(2) (partial), and SR-6 (partial) mappings. Treat licensing as a security question, since open-weight licenses can restrict what the program may field and to whom. An undisclosed corpus is the normal case, so record what the producer will attest to and treat the rest as accepted risk.

#### AI-1.3.3: Selection Justification Documentation and Approval

**Description:** Record the selected model, the alternatives considered, the criteria each was measured against, and the residual risks accepted in choosing it, and route that record for the accountable authority's approval.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Record the alternatives considered, since a justification naming only the winner cannot be reassessed when the chosen model later shows a defect or a license change. Version the record with the model, because it is the input to any later replacement decision.

### AI-1.4: Approved AI Component Catalog

**Description:** Model Selection and Justification vets a candidate publisher once, and three other outcomes enforce narrower lists, namely Trusted Model Registry Source Validation for the registries a model may load from, Trusted Internal Package Repository for the package sources a build may resolve against, and Data Poisoning Prevention and Detection for the registered sources a dataset may be ingested from. None of the four is the single, standing, browsable answer to what the program has actually approved, so maintain that answer as one access-controlled catalog spanning model publishers, datasets, and libraries, with each entry carrying its category, approval date, vetting date, approving authority, and next review date. Define the vetting criteria per category and the ISSE ownership and cadence that keep the catalog current, and hold open a time-bounded fast-track path that suspends and removes an entry between scheduled reviews when a critical finding demands it. The program's existing enforcement mechanisms read from this catalog, and this outcome does not build a fifth one.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed partial for the tool-options element, covering the AI-specific publisher, dataset, and library population that the Application focus area's Secure Coding Standards and Build Hardening does not reach. What this outcome produces is the governed catalog itself, not the mechanism that enforces it.
- **Declined:** the enforcement claims stay where they are. SR-4 and CM-8(3) remain Trusted Model Registry Source Validation's, SR-3 and SR-4(3) remain Trusted Internal Package Repository's, SI-10(5) remains Data Poisoning Prevention and Detection's, and RA-3(1), SA-4, SR-5(2), and SR-6 remain Model Selection and Justification's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the union of the environments of the four enforcement mechanisms this catalog governs.

**Affected Components:**

- **AI/ML System, Third-Party Dependency (Embedded Library/Package), Artifact/Model Registry:** one sub-value per catalog category, matching the populations those four mechanisms enforce against.

**Security Impact:** Moderate because the catalog directs what the program's existing enforcement will accept without enforcing anything itself, the same reasoning Secure Coding Standards and Build Hardening records for its own catalog activity. A program without this outcome still has all four enforcement mechanisms functioning, only against approval decisions made ad hoc and unrecorded rather than against one governed list.

#### AI-1.4.1: AI Component Vetting Criteria and Catalog Publication

**Description:** Define the vetting criteria for each component category, namely provenance, CVE history, and MITRE ATLAS results for a publisher, provenance, classification, and trust determination for a dataset, and CVE status, hash verification, and maintenance activity for a library, then publish the resulting catalog in an access-controlled, authoritative location linked from the model registry, SBOM documentation, and the intake workflow, and document the catalog in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping. Write criteria per category, because a library, a model publisher, and a dataset each produce different evidence. Link the catalog from the model registry, the SBOM, and the intake workflow so engineers meet it at the point of decision, and deliver staff training through the Manage pillar's Role-Based Specialized Training.

#### AI-1.4.2: ISSE Ownership and Review Cadence

**Description:** Assign the ISSE formal ownership of the catalog across all three component categories, define a minimum annual review cadence triggered additionally by a red team finding, a CVE disclosure, or a confirmed supply chain incident, and document each review's outcome in the program's governance decision-tracking record.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since it assigns accountability for the catalog the sibling activity produces. One owner keeps all three categories current rather than only the one a team happens to care about. Record trigger-driven reviews in the Manage pillar's Governance Decision/Action Item Tracking so catalog changes sit with other governed decisions.

#### AI-1.4.3: Fast-Track Suspension and Removal

**Description:** Suspend a currently approved component immediately on a confirmed critical or high CVE, maintainer abandonment, or supply chain compromise, with the ISSE authorized to suspend pending ISSO confirmation within 24 hours, then identify every affected deployment through an SBOM and model-registry cross-reference before finalizing removal, and update the enforcement mechanisms that read the catalog within the program's defined SLA.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since its changes land in the registry, repository, and source lists the enforcing outcomes already cover. It closes the gap between annual reviews, and the SBOM and model-registry cross-reference scopes which deployments must be remediated. A deployment that cannot be remediated inside the window goes to the Risk focus area's Risk Acceptance Process with a remediation deadline.

#### AI-1.4.4: New Component Request Process

**Description:** Define the path by which a development or ML team requests a new publisher, dataset, or library for the catalog, including the required fields of component name and category, use case, vetting evidence, and business justification, the review steps and their SLA, and the update the catalog and any dependent SBOM entries receive on approval, and document the resulting process in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since it is the intake half of the published catalog. Publish a request path with a stated SLA, because teams route around a catalog they cannot ask to change. Track requests in the same record ISSE Ownership and Review Cadence reports from, so repeated requests for one component prompt a review of the criteria.

### AI-1.5: Model Provenance and Integrity Verification

**Description:** Where Model Selection and Justification decides which model to trust, this outcome checks that trust against the bytes the program actually received. Validate that a pretrained or foundation model came from the publisher it claims and through the distribution path the program approved, and verify the artifact's hash or signature against the publisher's declared value before the checkpoint is loaded anywhere. Model weights are an executable-equivalent input to the systems that load them, so a checkpoint pulled from a public hub without either check is unreviewed third-party content admitted straight into the inference path.

**NIST Control Mapping:**

- **SI-7(15) (partial):** claimed partial because a model checkpoint is cryptographically authenticated before load, while Image Signing holds the container image slice.
- **SR-4 (partial):** claimed partial for documenting the provenance of an externally sourced model, where the corpus and training run were not the program's. Other provenance slices sit with outcomes such as Build Provenance and Attestation (SLSA) and AI-BOM Generation.
- **SR-4(3) (partial):** claimed partial for validating that a received model is genuine and unaltered against the publisher's digest or signature. Build Provenance and Attestation (SLSA) holds the slice for the program's own builds.
- **Declined:** CM-14 is not claimed, because blocking unsigned components is enforcement held by Signed/Hashed Reference Models and Training Artifact Signing.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** both checks run wherever an externally trained checkpoint is loaded, with OT/ICS included on the basis set out under Privacy Requirements Definition.
- **Air-Gapped/Isolated:** included, with the trusted digest and public key carried in and pinned at import because transparency logs are unreachable.

**Affected Components:**

- **Base/Pretrained Model, Foundation Model:** the externally sourced checkpoints whose publisher, path, and digest are checked.
- **Self-Hosted Model:** the program-operated deployment, where verification runs before weights are loaded.
- **Artifact/Model Registry:** the store the verified artifact and its origin are held in and re-verified from.

**Security Impact:** High

#### AI-1.5.1: Model Source/Provenance Validation

**Description:** Establish that a pretrained or foundation model originates from the publisher it claims and reached the program through an approved distribution path, and record that origin against the specific checkpoint version in use.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping, for models the program obtained rather than trained. Name the approved distribution path as well as the publisher, since the common failure is a legitimate model pulled from a mirror or a same-named re-upload.

#### AI-1.5.2: Model Artifact Hash/Signature Verification

**Description:** Verify the model artifact's cryptographic hash or signature against the publisher's declared value before the checkpoint is loaded into any training, evaluation, or serving environment, and refuse the artifact on mismatch.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4(3) (partial) and SI-7(15) (partial) mappings. Verify at load, not only at download, so a substituted file in a shared store is caught. Name approved serialization formats here, since a code-executing format is dangerous even when it verifies, while Model Artifact Malware/Unsafe-Deserialization Scanning enforces them.

### AI-1.6: Robustness Requirements Definition

**Description:** Robustness Requirements Definition sets the standard a model has to meet under adversarial and degraded conditions, stated concretely enough that a later test can pass or fail against it. Derive the required robustness properties from the ML threat model, from how much the mission depends on the model's output being correct, and from how much human oversight stands between that output and its effect, then write the acceptance criteria and the testing scope that will demonstrate them. A model held only to accuracy on clean data has been measured against the one condition an adversary will not present it with.

**NIST Control Mapping:**

- **RA-9 (partial):** claimed partial for the criticality analysis of how much the mission depends on the model being correct. It has no enhancements.
- **SA-15(1) (partial):** claimed partial for defining measurable robustness criteria at the start of development. Robustness Threshold Validation Against Acceptance Criteria performs the testing that supplies the evidence.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the criteria are written at design time and hold wherever the model is later hosted.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Privacy Requirements Definition, with extra weight since a failure in a physical process cannot be undone.

**Affected Components:**

- **AI/ML System:** the model whose behavior under perturbation, shift, and degraded input the criteria cover.
- **Application/API:** the interfaces through which perturbed and degraded inputs reach the model.

**Security Impact:** Moderate rather than High because the criteria constrain and enable testing without blocking anything themselves, since the blocking function is held by the validation capability that tests against them.

#### AI-1.6.1: Robustness Requirement Derivation from Threat Model and Use Case Criticality

**Description:** Derive the robustness properties the model must exhibit from the threats AI Threat Modeling identified, set the use case's assurance level from its mission criticality and its oversight mode, and document the required properties and the assurance level in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) mapping and consumes AI Threat Modeling's threats. Set the assurance level from two properties of the use case, namely mission criticality judged against everything it can reach and its oversight mode. Raise the level one step when output takes effect without prior human approval, but never lower it for oversight, and count approval only where the approver has time, information, and authority to reject. One model serving two use cases is held to the stricter level. The DoD Developmental Test and Evaluation of AI-Enabled Systems Guidebook frames the same question from the test side, tying model metrics to mission effect and worst-case performance.

#### AI-1.6.2: Robustness Acceptance Criteria and Testing Scope Definition

**Description:** State the measurable thresholds each assurance level must meet under adversarial perturbation, distribution shift, and degraded input, decide which test classes apply from the model's origin and AI category, define the perturbation budgets, datasets, and minimum suite sizes the testing has to cover, and document the criteria and testing scope in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15(1) (partial) mapping, and the criteria go to Validation and Continuous Delivery versioned with the requirements baseline. Choose test classes by model origin and AI category, with the deployed configuration as the target for a managed model, and record any class judged not applicable with ISSE-signed rationale and hand it to Red Teaming. Write a minimum and a target per assurance level, set by the program since NIST AI 600-1 asks for go/no-go thresholds without prescribing values, and size suites at no fewer than three divided by the allowed failure rate.

Where one AISP covers many use cases, the AISP holds this methodology and each use case records its own classes, thresholds, datasets, and re-test cadence in an AI Cyber T&E Plan written under it.

### AI-1.7: AI Threat Modeling

**Description:** An AI or ML system's attack surface includes moves with no analogue in conventional software, such as an adversary who poisons a training corpus, reconstructs a model by querying it, crafts an input that flips its output, or infers whether a specific record was in its training set. Adopt a threat taxonomy that names these classes explicitly, require a threat model built on that taxonomy as a condition of passing design review, and convert every accepted finding into a tracked remediation item with a named owner. This outcome is the AI counterpart to the Application focus area's threat modeling practice, covering the threats that practice's taxonomy does not reach rather than replacing it. Where the program fields AI systems that act on its behalf rather than only answering queries, the threats arising from that agency are modeled here, while the Identity focus area's AI Agent Identities supplies the bounded, attributable identity constraining what such a system may do.

**NIST Control Mapping:**

- **SA-11(2) (partial):** claimed partial for threat modeling the ML system against classes such as poisoning and membership inference that Application Threat Modeling does not reach. Training Pipeline Misuse/Abuse Case Testing holds the vulnerability analysis dimension.
- **SA-15 (partial):** claimed partial for the documented ML threat taxonomy and the standard a completed model must meet, beside Application Threat Modeling's conventional-software slice.
- **SA-15(2) (partial):** claimed partial for the tracked path from an ML finding to an owned backlog item, split by finding class from Application Threat Modeling.
- **Declined:** SA-15(8) is not claimed, since Application Threat Modeling holds the shared repository ML models are added to.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** threat modeling is design-time reasoning independent of where the system is hosted.
- **Cyber-Physical System (OT/ICS):** included on the focus-area-wide basis set out under Privacy Requirements Definition.

**Affected Components:**

- **AI/ML System:** the model, its training pipeline, and any pretrained base it inherits trust from.
- **Application/API:** the query and inference interfaces that define the extraction and inference surface.
- **Storage/Database:** the training corpus stores whose write paths are the poisoning surface.

**Security Impact:** Moderate, because the outcome is an analysis that directs remediation without blocking anything itself, and the validation capability's attack-class suites test the same threat classes whether or not a threat model named them.

#### AI-1.7.1: AI-Specific Threat Taxonomy Adoption

**Description:** Adopt and document a threat taxonomy covering the AI-specific attack classes, including training data poisoning, model extraction, adversarial examples, membership and attribute inference, model supply chain compromise, and, for agentic systems, tool misuse, memory poisoning, privilege compromise through delegation, and rogue or cascading agents, define what a completed AI threat model must contain, and document the taxonomy in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping. Adopt a published taxonomy rather than writing one. MITRE ATLAS, the OWASP ML and LLM lists, and the OWASP Agentic AI Threats and Mitigations list all fit. A completed model must identify the training data sources and who can influence them, the query interface and who can reach it, the trust placed in any pretrained base, and the consequence of a wrong output. For an agent, it must also identify each tool, memory store, and input source and the trust assigned to each.

#### AI-1.7.2: AI Threat Model Creation at Design-Review Gate

**Description:** Require a completed AI threat model built on the adopted taxonomy before an AI system passes design review, and require it to be revisited whenever the training data sources, the base model, or the exposure of the inference interface changes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(2) (partial) mapping and makes the practice non-optional. Trigger re-review on changes that move the threat picture, such as a new data source, a swapped base model, or a widened inference interface. Where the ML system is part of a larger application, review it at that application's design gate.

#### AI-1.7.3: AI Threat-Model-Finding-to-Backlog Conversion

**Description:** Open a tracked backlog item for each accepted AI threat model finding, assigning it an owner, a severity, and a remediation target date before the design review is recorded as passed.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15(2) (partial) mapping. ML findings route in more directions than application ones, to data engineering, the serving interface owner, or the selection decision. Route findings that change what the model must withstand to Robustness Requirements Definition as well.

### AI-1.8: OT and Safety-Critical AI Governance

**Description:** A model that only produces a wrong answer in an IT context produces a physical consequence when the process it advises or drives is a valve, a control loop, or a safety interlock, and nothing else in this focus area treats that difference as a first-class design constraint. Define and enforce, as a standing condition the AI/ML Governance Review Board applies at intake, the AI use cases prohibited outright in an OT or safety-critical environment, among them autonomous safety decisions, autonomous mission-critical control, and unsupervised process changes. Before any AI capability in or adjacent to that environment deploys, require a dedicated risk assessment covering safety and mission impact alongside the focus area's existing adversarial-risk and criticality determinations. Architect the boundary so no AI system has a direct actuation path into OT control, and enforce human authorization at that boundary for every consequential action, technically and without an override the AI system itself can exercise.

**NIST Control Mapping:**

- **AC-3(2) (partial):** claimed partial for any AI-generated output that would actuate an OT or safety-critical process, agentic or not. The Identity focus area's AI Agent Identities holds the agent tool-call population and excludes OT/ICS.
- **Declined:** PM-11 is not claimed, since the AI/ML Governance Review Board already enforces the policy. SA-11(2), SA-15, SA-15(2), RA-9, and SA-15(1) are not reopened, because the assessment composes AI Threat Modeling and Robustness Requirements Definition findings and takes the safety determination from the program's systems-safety discipline. SC-7, SC-7(21), AC-4, and SC-7(5) remain IT/OT Zone and Conduit Segmentation's.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** Cloud and Hybrid are excluded, as under IT/OT Zone and Conduit Segmentation, since the governed OT equipment is not cloud-hosted.

**Affected Components:**

- **Industrial Controller/SCADA:** the actuation path the boundary separates and the human authorization gate mediates.
- **AI/ML System:** the producing side, whose outputs the gate holds until a person authorizes them.

**Security Impact:** High

#### AI-1.8.1: OT-Adjacent AI Prohibited Use Case Policy

**Description:** Define and maintain, for governance board approval, the AI use cases prohibited outright in or adjacent to an OT environment, among them autonomous safety decisions, autonomous mission-critical control, and unsupervised OT process changes, then communicate the restrictions to OT and AI program staff, route every matching use case to rejection under the AI/ML Governance Review Board's existing decision workflow, and document the policy as one of the board's standing rejection criteria in the charter that Review Board Charter and Membership Definition maintains.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since the Manage pillar's Use-Case Review/Approval Workflow enforces the policy as a standing rejection criterion. Deliver staff communication through Role-Based Specialized Training. This activity's deliverable is the list and its approval record.

#### AI-1.8.2: OT-Adjacent AI Risk Assessment Gate

**Description:** Require a risk assessment before any AI capability deploys in or adjacent to an OT environment, and on a defined annual and trigger-driven cadence thereafter, that combines the focus area's existing adversarial-risk and mission-dependency findings with a current safety-impact determination from the program's systems-safety discipline, then escalate a high-risk finding to the AI/ML Governance Review Board and the ISSO, link the completed assessment to the model's registry entry, and document the gate's trigger, composition, and escalation path in the AISP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since it composes AI Threat Modeling's adversarial findings and Robustness Requirements Definition's mission dependency, adding a safety-impact determination from the program's systems-safety discipline. Re-assess on a material OT change, a model update or redeployment, a new OT integration point, or a red team finding affecting an OT-adjacent control. Link the assessment to the Model Registration and Inventory Logging entry.

#### AI-1.8.3: AI/OT Boundary Isolation Architecture

**Description:** Design and document the architecture separating AI decision-making functions from OT control paths so that no AI system's output can reach an actuator without first passing through a human-authorized mediation point, produce a diagram of the boundary, require review and sign-off by the ISSO and the OT security lead before the architecture is fielded, and document the architecture in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since it describes the architecture the outcome's AC-3(2) (partial) mapping enforces, while IT/OT Zone and Conduit Segmentation governs the conduit. Every path must end at a mediation point rather than at the actuator. Review the diagram against the fielded system, which catches integrations added later that reopen a direct path.

#### AI-1.8.4: OT-Adjacent AI Action Human Authorization Gate

**Description:** Technically enforce a human authorization requirement, at the integration layer between an AI system and any OT or safety-critical actuation path, for every consequential action the AI system's output would otherwise put into effect, in a form the AI system itself cannot bypass or override, and log each authorization with the deciding individual's identity and a timestamp.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(2) (partial) mapping as a technical gate at the required mediation point. The AI system must not hold the credential that authorizes its own action, and the approver identity and timestamp are captured as AI Agent Identities does. Test the gate by trying to reach the actuator without triggering it, such as through malformed requests, race conditions, or unmediated paths.

## AI-2: Data Engineering

Data Engineering is where the decisions the preceding capability recorded stop being requirements and start being enforced on the corpus itself, as it is sourced, ingested, and staged for training. Its outcomes guard four properties of that corpus. First, the samples come from origins the program has agreed to trust and carry no adversarially seeded content. Second, their labels are what a legitimate labeling process produced. Third, the personal information the privacy baseline restricted is transformed before a model can learn it. Fourth, the exact dataset state behind any training run can be identified afterward. All of this runs upstream of the training run because a defect admitted here is not repaired by anything the later capabilities do. Instead, it is fitted into the weights, and removing it means retraining from a clean corpus.

### AI-2.1: Data Poisoning Prevention and Detection

**Description:** A poisoned corpus yields a model that behaves correctly on everything an evaluator thinks to test and incorrectly on the one input the adversary selected, so training data has to be handled as untrusted input rather than as program data. Restrict ingestion to sources inside a declared trust boundary, screen candidate datasets for the statistical signatures that seeded or manipulated samples leave behind, and hold suspect samples out of the run instead of letting a scheduled retrain consume them. Detection alone is not the control here, since the boundary that limits what can reach the pipeline at all is what makes the screening tractable. This work is distinct from the Validation and Continuous Delivery capability's Data Poisoning Testing, which measures how susceptible a trained model is to poisoning as an attack technique, and from the Continuous Training capability's Retraining Data Integrity Checks, which applies to the feedback data of an already fielded model.

**NIST Control Mapping:**

- **SI-7(1) (partial):** claimed for the integrity check Statistical/Anomaly-Based Poisoning Detection runs on a candidate corpus before admission. Endpoint File Integrity Monitoring holds the host file surface.
- **SI-7(5) (partial):** claimed partial for the automated quarantine and run-halt that follow a discovered integrity violation in a training corpus.
- **SI-10(5) (partial):** claimed for restricting training data ingestion to registered sources and approved serialization formats. The base SI-10 is not reopened, since bulk dataset ingestion is a separate input surface from the runtime request slices other outcomes hold.
- **Declined:** SI-4 is not claimed, because this outcome inspects a static dataset at rest, while SI-4 monitors a live system for events.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the ingestion boundary and screening apply wherever the program assembles a training corpus.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Privacy Requirements Definition, since training happens upstream of where the model is fielded.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models a seeded sample would ultimately compromise.
- **Base/Pretrained Model, Fine-Tuned Model:** the boundary and screens apply the same way to from-scratch and fine-tuning corpora.
- **Object/File Storage:** the stores holding staged corpora and quarantined samples.
- **Compute:** the ingestion and screening pipeline, which the format restriction protects from a dataset that executes on load.

**Security Impact:** High

#### AI-2.1.1: Training Data Source Validation and Trust Boundary Definition

**Description:** Draw the trust boundary around the training data pipeline, register every approved source with its owner, ingestion path, and assigned trust tier, and reject at ingestion any dataset that does not resolve to a registered source in an approved serialization format.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping and consumes the Data focus area's Data Provenance and Lineage Verification rather than duplicating it. Decide scraped and community-hosted corpora explicitly, and restrict formats that execute code on load. Assign each approved source a trust tier, hold tiers in separately access-controlled stores, and route any promotion to a higher tier through an accountable approver, since even a change in tier mix can shift what a model learns.

#### AI-2.1.2: Statistical/Anomaly-Based Poisoning Detection

**Description:** Screen each candidate corpus for the distributional, nearest-neighbor, and duplication signatures that seeded or manipulated samples produce, and flag the individual samples and clusters that fall outside the expected profile for adjudication.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping and runs on assembly of a candidate corpus. It is Level 2 because detection is probabilistic and needs a clean baseline. A negative result is not proof of a clean corpus, since a backdoor trigger can hide inside the expected distribution.

#### AI-2.1.3: Poisoned Sample Quarantine and Retraining Trigger

**Description:** Hold flagged samples out of the training set automatically and fail the run rather than training on a corpus pending adjudication, and open a retraining decision for any already-trained model whose corpus a later screen finds contaminated.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(5) (partial) mapping, the automated response that makes detection a control. Also act backward on models already serving that learned from the sample, using Dataset Lineage and Version Control to find them. Retain quarantined samples as evidence and to tune the screen.

### AI-2.2: Label Integrity Verification

**Description:** Labels are the supervision signal, so a corrupted label set teaches the wrong answer as effectively as a corrupted sample does, and it costs an adversary or an underperforming vendor considerably less to produce. Establish which labeling services, tools, and annotator populations the program accepts label output from and how their submissions are authenticated, then audit each labeled dataset for the schema violations, annotator disagreement, and class-level anomalies that degraded or manipulated labeling leaves behind. This is also the failure most likely to arrive without an attacker, since an annotation contract measured on throughput erodes quietly and the model absorbs the result either way.

**NIST Control Mapping:**

- **SI-10 (partial):** claimed for checking the validity of label values entering the training pipeline, a slice beside the runtime input slices such as Web Application Firewall. The base is cited because SI-10(5) sits with Data Poisoning Prevention and Detection and no other enhancement fits semantic label validity.
- **SR-6 (partial):** claimed for assessing an external labeling supplier, alongside Model Selection and Justification's model-supplier slice. The base is cited because SR-6(1) tests delivered elements.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** vetting labelers and auditing labels applies wherever the program assembles a labeled corpus.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models that learn label errors as behavior.
- **Base/Pretrained Model, Fine-Tuned Model:** label integrity applies the same way to from-scratch and fine-tuning corpora.
- **Object/File Storage:** the stores holding labeled datasets and annotation records the audits run against.

**Security Impact:** Moderate rather than High because most label corruption degrades measured accuracy in ways evaluation surfaces on its own, whereas the targeted case designed to survive evaluation is a poisoning pattern the sibling outcome screens for. The two screens run over the same corpus and neither subsumes the other, since one asks whether a sample belongs and the other whether its label does.

#### AI-2.2.1: Labeling Source/Pipeline Trust Verification

**Description:** Establish which labeling services, tools, and annotator populations the program accepts labels from, assess each external labeling supplier against the program's supply chain criteria, and authenticate label submissions to the source that produced them.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-6 (partial) mapping. Outsourced annotation puts an anonymous, high-turnover population in control of what a model learns, so record what the supplier attests about its annotators and access controls. Authenticate the label submission path, since otherwise an unauthorized relabeling looks like a legitimate correction.

#### AI-2.2.2: Label Consistency/Anomaly Auditing

**Description:** Audit each labeled dataset for values outside the declared label schema, disagreement between annotators on the same item, and class distributions that deviate from the expected baseline, and return the failures for relabeling before the dataset is released to training.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping as a gate on dataset release. Overlap a share of items across annotators and seed a holdout of known labels, since otherwise the audit cannot find a labeler who is consistently wrong. Watch class distribution closely, because a label-flipping attempt large enough to move a decision boundary also moves class balance.

### AI-2.3: Training Data Privacy Controls

**Description:** The privacy requirements baselined during design take effect here, at the point where records become training inputs and remain recoverable only until the weights are fitted. Apply the de-identification, masking, generalization, or differential privacy technique that baseline assigned to each data category before a corpus reaches a training run, and restrict the raw, pre-transformation stores to the narrow population with a demonstrated need to work with unredacted records. Those raw stores are the highest-value target in the pipeline, since they hold the originals of everything every downstream consumer only ever sees transformed.

**NIST Control Mapping:**

- **AC-3(11) (partial):** claimed partial for restricting access to raw, pre-transformation training data repositories as a designated information type, the enhancement's exact mechanism.
- **SI-19 (partial):** the applying half of the joint claim Privacy Requirements Definition holds from the deciding side, partial for the de-identification actually performed.
- **SI-19(4) (partial):** partial for removing, masking, or replacing direct identifiers as executed, on the same joint basis.
- **SI-19(6) (partial):** partial for applying differential privacy at the parameters the baseline set, tracked jointly with Privacy Requirements Definition.
- **Declined:** AC-6 is not reopened, since designating a restricted repository class is AC-3(11)'s subject. SC-28 is not claimed, since encryption at rest is the Data focus area's, which also supplies the DLP patterns and sensitivity labels used here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** records are transformed and raw stores restricted wherever the program stages training data.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection, since fielded sensor imagery carries identifiable content.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models that would otherwise fit unredacted records into weights permanently.
- **Base/Pretrained Model, Fine-Tuned Model:** redaction applies the same way to from-scratch and fine-tuning runs.
- **Object/File Storage:** the raw repositories and the transformed corpora derived from them.
- **Identity Lifecycle and Governance:** the population permitted to work with unredacted records is designated and re-attested here, while the Identity focus area issues the entitlements.

**Security Impact:** Moderate, since the Data focus area's access controls already protect the raw stores, and Privacy-Attack Testing and Output Validation stand between a model that memorized records and the field.

#### AI-2.3.1: PII Detection and Redaction/Anonymization in Training Data

**Description:** Scan each dataset entering the training pipeline for the personal information categories the privacy baseline identified, and apply that baseline's assigned redaction, masking, generalization, or differential privacy technique to each category before the dataset is released for training.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19 (partial), SI-19(4) (partial), and SI-19(6) (partial) mappings, applying what Differential Privacy/Anonymization Requirement Definition set. Run the transformation before the first copy into any training store, so no untransformed original sits in intermediate storage. Record the residual in free text, imagery, and audio as accepted risk rather than reporting full coverage.

#### AI-2.3.2: Access Control on Raw Training Data Stores

**Description:** Restrict access to the raw, pre-transformation training data repositories to a named minimum population with a documented need for unredacted records, and re-attest that population on a defined cadence.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(11) (partial) mapping, designating the raw stores as restricted and deciding who may reach them, while the Identity focus area issues the entitlements. Re-attest access, because grants made for one exploratory question rarely get removed and the population drifts toward the whole program.

### AI-2.4: Dataset Lineage and Version Control

**Description:** Reproducing a training run a year later requires the exact dataset state that fed it, not the source it was drawn from, and those two stop being the same thing the moment the source is updated. Snapshot each dataset immutably at the state a training run consumes it, identify the snapshot by its content, and record which snapshot fed which run so any fielded model traces back to the precise data it learned from. This is deliberately narrower than data provenance, whose chain of custody back to a declared origin the Data focus area's Data Provenance and Lineage Verification owns and this capability inherits rather than restates. Provenance answers where a dataset came from, while this outcome answers which frozen state of it produced a specific set of weights, a binding that does not exist until an ML pipeline consumes the dataset.

**NIST Control Mapping:**

- **AU-10(1) (partial):** claimed partial for binding the producing source and pipeline run to the snapshot strongly enough to be non-repudiable. AI Agent Identities cites the base for agent actions, a different subject.
- **AU-10(2) (partial):** claimed partial for the means by which a reviewer later validates that binding.
- **Declined:** SR-4 is not claimed, since the Data focus area's Data Provenance and Lineage Verification holds the dataset slice. SI-12 is not claimed, since Registry Hygiene Report and Model Registry Hygiene Report hold retention, and snapshot retention here is part of the binding.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** snapshotting and binding apply wherever training is performed.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models whose weights the record traces to an exact dataset state.
- **Base/Pretrained Model, Fine-Tuned Model:** the binding applies the same way to from-scratch and fine-tuning runs.
- **Object/File Storage:** the immutable, content-addressed repository holding the snapshots.

**Security Impact:** Moderate because the outcome blocks nothing on its own and its value is realized during investigation and remediation, though the retraining trigger under Data Poisoning Prevention and Detection cannot identify which fielded models consumed a contaminated corpus without it.

#### AI-2.4.1: Dataset Versioning and Immutable Snapshotting

**Description:** Snapshot each dataset at the state a training run consumes it, store the snapshot under a content-derived identifier in a repository that permits no in-place modification, and bind the producing pipeline run's identity to the snapshot as it is written.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-10(1) (partial) mapping. Use content-derived identifiers, so an in-place edit produces a new identifier instead of hiding under an old name. Set retention against the service life of the models trained on a snapshot rather than a flat calendar. Pair it with Reproducibility Controls, since neither delivers reproducibility alone.

#### AI-2.4.2: Lineage Tracking

**Description:** Record for every training run which dataset snapshots it consumed and which upstream sources and transformations produced them, and make that record queryable in both directions, from a fielded model back to its data and from a suspect source forward to the models it reached.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AU-10(2) (partial) mapping. Record the edges as they are created, so the program can answer on the day which fielded models touched a source later found compromised.

## AI-3: Experimentation

Experimentation is the exploratory stage before the pipeline, where candidate architectures, feature transformations, and hyperparameters are still being tried against the corpus Data Engineering prepared. It is also where the least governed compute in an ML program routinely meets its most sensitive data. This happens because research work is organized around iteration speed and produces checkpoints, notebooks, and scripts that no formal gate has yet examined. The capability's outcomes give that iteration a bounded place to happen, a record of what was tried, an integrity check on whatever leaves it, and protection for the code that holds most of the program's accumulated ML investment. As a result, the Development and Continuous Integration capability inherits work it can account for rather than artifacts of unknown origin.

### AI-3.1: Secure Experimentation Environment

**Description:** A research sandbox that can reach fielded systems and holds unrestricted copies of the corpus is a production system operating without any of production's controls. Provision experimentation compute as isolated, individually scoped workspaces that carry no route into fielded systems, and bound what data each workspace can reach to the narrowest set the researcher's current line of work requires. The objective is not to slow iteration down but to put an edge around it, so that what happens inside a workspace stays inside it.

**NIST Control Mapping:**

- **SA-3(1) (partial):** claimed partial for the interactive research workspace as a preproduction environment, split from the Application focus area's Ephemeral/Isolated Build Environments. A workspace is driven by a person over weeks, while a build runner executes a defined job and exits.
- **SC-39 (partial):** claimed on the same split, for a separate execution domain per researcher workspace on shared GPU compute.
- **AC-6 (partial):** claimed for least-privilege scoping of experimentation identities, a slice alongside the Identity focus area's AC-6 claims.
- **Declined:** AC-3(11) is not re-claimed, since Training Data Privacy Controls designates the raw stores and this outcome scopes access to working copies. AC-4 is not claimed, because the Network and Environment focus area's segmentation outcomes carry the enclave flow policy.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** workspace isolation applies wherever the program stands up research compute.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the research workspaces, provisioned from an approved image into capacity separated from fielded systems and other researchers.
- **Object/File Storage:** the workspace-attached storage holding permitted working copies, torn down with the workspace.
- **Identity Lifecycle and Governance:** the experimentation identities held to least privilege and re-attested on a cadence.
- **Self-Hosted Model:** the program-run models research is conducted against inside the workspace boundary.
- **Base/Pretrained Model, Fine-Tuned Model:** the workspace controls apply the same way to research on either training state.

**Security Impact:** Moderate, since the Network focus area's segmentation and the Identity focus area's access controls still bound a workspace, and nothing produced inside one reaches the field without passing the signing and certification gates downstream.

#### AI-3.1.1: Isolated/Sandboxed Experimentation Compute Provisioning

**Description:** Provision each researcher's experimentation workspace on demand from an approved image into compute that is separated from fielded systems and from other researchers' workspaces, and tear the workspace and its storage down when the line of work it was opened for ends.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) and SC-39 (partial) mappings. Scope disposability to the line of work rather than the job, with a defined maximum lifetime and reclaim on expiry, since researchers cannot rebuild a week of state on every login. Recurring cost is High because the platform must have enough GPU capacity to displace laptop notebooks.

#### AI-3.1.2: Experimentation Data Access Scoping

**Description:** Grant each experimentation workspace access only to the de-identified or subset working copies its current line of work requires, withhold the raw pre-transformation stores absent a documented need, and re-attest the resulting grants on a defined cadence.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6 (partial) mapping and depends on Access Control on Raw Training Data Stores. A working copy inherits the handling requirements of its source unless Training Data Privacy Controls removed them, so a convenience subset is not lower sensitivity. Watch for full extracts left mounted long after the question they answered.

### AI-3.2: Experiment Tracking and Reproducibility

**Description:** An experiment nobody recorded is a result nobody can check, and the checkpoint it produced reaches the training pipeline with no account of what made it. Capture the code revision, dependency set, environment, hyperparameters, dataset snapshot, and metrics of every run as the run executes, and confirm on a defined trigger that a recorded run can in fact be reproduced from what was captured, since reproducibility is what lets any later investigation trace a misbehaving model to a cause anyone can change. This outcome owns the record of what an exploratory run actually used and the check that the record is sufficient. It is distinct from Development and Continuous Integration's Reproducibility Controls, AI-BOM Generation, and Hyperparameter Change Alerting, which respectively pin dependencies and verify an environment hash at training run start, assemble a bill of materials for a trained model, and alert on unauthorized change to a pipeline's configuration.

**NIST Control Mapping:**

- **CM-2(2) (partial):** claimed for keeping each experiment run's configuration, namely code revision, dependencies, image, hyperparameters, and dataset snapshot, current through automated capture. Device and Infrastructure's Secure Configurations holds the infrastructure slice, and CM-2 and CM-2(3) are not reopened.
- **SA-15 (partial):** claimed partial for the experimentation standard defining what a run must record and the periodic check that tooling meets it. Other subject slices sit with outcomes such as Application Threat Modeling and Approved AI Component Catalog.
- **Declined:** AU-10(1) and AU-10(2) stay with Dataset Lineage and Version Control, whose binding this outcome consumes. The CM-3 family is not claimed, since experimentation is deliberately uncontrolled iteration. CM-12(1) concerns where information resides, not what a run consisted of.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** run records are captured wherever research compute operates.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-run models whose checkpoints carry the run record that accounts for them.
- **Compute:** the research compute whose environment image the record captures.
- **Database Service:** the tracking store queried during investigation, remediation, and promotion review.
- **Base/Pretrained Model, Fine-Tuned Model:** the record is the same whether the run trains from scratch or fine-tunes.

**Security Impact:** Moderate, because the outcome blocks nothing on its own and its value is realized during investigation, remediation, and promotion review.

#### AI-3.2.1: Experiment Metadata/Parameter Tracking

**Description:** Record for every experiment run its code revision, dependency set, environment image, hyperparameters, dataset snapshot identifier, resulting metrics, and the identity that launched it, capturing them from the run itself rather than from anything a researcher enters afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(2) (partial) mapping. Capture from the run itself, since a service researchers must remember to call records only the runs that went well. The dataset snapshot identifier joins the record to Dataset Lineage and Version Control. Settle the schema before AI-BOM Generation is built, since it assembles from this record.

#### AI-3.2.2: Reproducibility Validation

**Description:** Re-execute a sampled or promotion-bound run from nothing but its recorded configuration, compare the resulting metrics and artifact against the original within a documented tolerance, and treat divergence as a defect in the tracking record rather than as acceptable variance.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping by re-running sampled runs to prove the record is sufficient. Pin the seeds the program can, set a documented metric tolerance, and treat a result outside it as the finding. It is Level 3 because re-execution is costly, so the sampling rate is recorded with the experimentation standard.

### AI-3.3: Signed/Hashed Reference Models

**Description:** A checkpoint the program's own experimentation produced becomes an unsigned binary the moment it leaves the workspace that made it, and everything downstream treats it as authoritative. Sign or hash each reference model at the checkpoint the program intends to promote, bind that signature to the run record behind it, and verify it before the checkpoint is admitted into the formal training pipeline, refusing any that is unsigned, altered, or signed by an unrecognized identity. Weights are loaded as executable-equivalent input, so an unverified promotion carries forward whatever a compromised workspace or a mistaken copy put into them. Draw signing keys from the program's key management infrastructure and the KMP, using the ML signing identity that Training Artifact Signing's Model Signing Key Management and Infrastructure activity establishes rather than standing up a second, independently provisioned arrangement.

**NIST Control Mapping:**

- **CM-14 (partial):** claimed for refusing promotion of an unsigned experiment checkpoint the program produced. Training Artifact Signing and Signed/Verified Training Pipeline Definitions hold the other ML slices.
- **SI-7(15) (partial):** claimed for checkpoints from the program's own experimentation, verified against a signature the program applied. Training Artifact Signing holds the finished weights, which it signs later and less often.
- **Declined:** SR-4(3) is not claimed, because a checkpoint the program produced does not arrive from an external supply chain.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** checkpoints are signed at write and verified at promotion wherever experimentation and training run.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-run models whose checkpoints carry the signature and are refused without it.
- **Artifact/Model Registry:** the artifact store holding each checkpoint with its digest, signature, and run record.
- **Base/Pretrained Model, Fine-Tuned Model:** the signed checkpoint is the program's own output, whether from scratch or a fine-tuning line.

**Security Impact:** Moderate, because an altered checkpoint must still pass Model Artifact Malware/Unsafe-Deserialization Scanning on entry and Training Artifact Signing and the certification gates on its way out, so what this outcome adds is earlier attribution rather than the only integrity check.

#### AI-3.3.1: Reference Model Hashing/Signing at Experiment Checkpoint

**Description:** Compute and sign a cryptographic digest of each experiment checkpoint the program intends to promote or share, bind the signature to the run record that produced it, and store both alongside the artifact in the experimentation artifact store.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Sign the checkpoints the program promotes or circulates, not every intermediate save. Bind the signature to the run record, so verification shows which experiment and configuration produced the checkpoint rather than only that it is unchanged.

#### AI-3.3.2: Reference Model Integrity Verification Before Promotion

**Description:** Verify the checkpoint's signature and digest at the boundary where it is promoted into the training pipeline or shared beyond the workspace that produced it, and refuse the promotion on a missing, invalid, or unrecognized signature.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 (partial) and SI-7(15) (partial) mappings, since both turn on refusing an unverified component. Instrument the promotion boundary, because unaccounted checkpoints usually arrive as copies passed between researchers. Make refusal the default, and send externally obtained checkpoints through Model Provenance and Integrity Verification rather than an exception.

### AI-3.4: Training Script and Feature-Engineering IP Protection

**Description:** Feature-engineering logic and training scripts are usually the most valuable and least protected artifacts an ML program owns, encoding years of expertise in ordinary repository files any team member can clone. Restrict read and write access to those repositories and their working copies to the population actually building on them, require them to be encrypted at rest wherever they are stored, and watch for the bulk copy and egress patterns that precede a loss. An adversary who cannot obtain the model can often obtain the recipe, and the recipe reproduces the model.

**NIST Control Mapping:**

- **AC-3 (partial):** claimed partial for enforcing authorizations over the ML source artifact class of training scripts, feature pipelines, and notebooks. The base is cited because no enhancement fits read-restriction of a code class, and AC-3(11) covers raw data stores.
- **SI-4 (partial):** claimed for monitoring live access and egress events on those repositories. Training Cluster Network Segmentation and Egress Control holds the cluster's network egress.
- **Declined:** SC-28 is not claimed, because Default Data at Rest Encryption holds encryption of these repositories.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the repositories and the people who reach them exist wherever ML work is developed.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Object/File Storage:** the repositories holding the ML source artifacts that are access-restricted and encrypted at rest.
- **Managed Device (Laptop/Desktop):** the workstations holding working copies, which a server-side restriction does not reach.
- **Self-Hosted Model:** the program-run models this code produces, whose recipe an adversary may pursue instead.
- **Base/Pretrained Model, Fine-Tuned Model:** the protected code shapes a model whether work starts from scratch or a checkpoint.

**Security Impact:** Moderate, because the Identity focus area's access controls and the Data focus area's DLP provide real compensating coverage and the loss at stake is competitive and mission advantage rather than an uncompensated path into the fielded system.

#### AI-3.4.1: Access Control and Encryption for Training Scripts/Feature Pipelines

**Description:** Restrict read and write access to the training script and feature-engineering repositories to the named population building on them, and require those repositories and their working copies to be encrypted at rest under the program's key management arrangements.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3 (partial) mapping. Replace the default organization-wide read access when repositories are created, since the change is unpopular later. Keep this code in Secure Experimentation Environment workspaces, because a server restriction does not reach local clones. Configure encryption through the Data focus area's at-rest encryption and the KMP.

#### AI-3.4.2: Exfiltration Monitoring for Proprietary AI Code/IP

**Description:** Monitor access to and movement of the AI source artifact repositories for bulk clone, mass download, and egress-to-unsanctioned-destination patterns, and route findings into the program's insider risk and incident response workflows.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping, running on the Data focus area's DLP and insider risk analytics. The local work is the content classification and misuse patterns for ML source artifacts. Name departure as a trigger, since cloning long-untouched repositories shortly before leaving is the highest-signal pattern.

## AI-4: Development and Continuous Integration

Development and Continuous Integration is where an approach that survived experimentation stops being a researcher's script and becomes a pipeline the program runs on demand, under gates it can show an assessor. Its outcomes install the scanning, signing, attestation, and alerting machinery inside the training pipeline and harden the infrastructure that pipeline runs on. Thus, a flaw in training code, a vulnerable framework, a booby-trapped checkpoint, or an unnoticed hyperparameter edit is caught while the model is still being built rather than after it is fielded. The capability mirrors the Application focus area's capability of the same name in intent and structure, though here the build's inputs are a corpus and a base model and its output is a set of weights rather than an executable.

### AI-4.1: Ephemeral, Containerized Training Environments

**Description:** A training node that persists between jobs carries forward the corpus, the credentials, and the framework state of whatever ran on it last, on hardware the next team's run has no reason to trust. Provision each training run its own containerized runner from an approved image, keep concurrent runs in separate execution domains on shared accelerator capacity, and destroy the runner along with its scratch storage and device memory when the job ends. The runner executes a defined training job and exits, which is what separates it from the interactive workspaces Secure Experimentation Environment provisions.

**NIST Control Mapping:**

- **SA-3(1) (partial):** claimed partial for the training runner as a preproduction environment. Unlike the Application focus area's build runner, a training job holds the whole corpus in accelerator memory for hours and writes weights.
- **SC-4 (partial):** claimed partial for residual information, since framework caches, dataset shards, and device-memory tensors survive a container exit and reach the next job. The base is cited because SC-4(2) addresses periods processing across domains, and MP-6 sanitization of retired resources stays with Resource Decommissioning Governance.
- **SC-39 (partial):** claimed partial for a separate execution domain per training job on shared accelerators, where the default is often a shared device.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** per-job runners are provisioned, isolated, and torn down wherever the program trains.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Container:** the runner, built from an approved image for one job and destroyed after it.
- **Object/File Storage:** the scratch volumes and dataset caches the teardown wipe must reach.
- **Self-Hosted Model:** the program-operated models the runner produces, which depend on no state carrying over.
- **Base/Pretrained Model, Fine-Tuned Model:** the runner is provisioned the same way for from-scratch and fine-tuning jobs.

**Security Impact:** Moderate, since Least-Privilege Training Infrastructure Access and Training Cluster Network Segmentation and Egress Control already bound what a persistent runner can reach, leaving cross-job residue as the remaining gap.

#### AI-4.1.1: Ephemeral, Containerized Training Runner Provisioning

**Description:** Provision a fresh containerized runner from an approved training image for each training job, place concurrent jobs in separate execution domains on the shared accelerator fleet, and release the runner when the job terminates.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) and SC-39 (partial) mappings. Make per-job runners fast enough that nobody asks for a standing node, using a warmed image cache and pre-attached datasets. Where hardware cannot partition a device, assign it exclusively for the run rather than claiming isolation the platform does not provide.

#### AI-4.1.2: Environment Teardown and Residual-Data Wipe Enforcement

**Description:** Destroy the runner's scratch volumes, dataset caches, and accelerator device memory as an enforced step of job termination, and confirm the wipe before the node is returned to the schedulable pool.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-4 (partial) mapping. Put the wipe in the platform's node lifecycle rather than the training code, since crashed, preempted, or cancelled runs skip job cleanup. Confirm the wipe before returning a node to the pool, because device memory clearing depends on driver behavior the program does not control.

### AI-4.2: Least-Privilege Training Infrastructure Access

**Description:** The identities that drive a training platform hold more than the researchers who use it, since a pipeline service account typically reads every registered corpus, writes to the model registry, and schedules work across the whole accelerator fleet. Scope each training service account and each human administrative role to the specific clusters, data stores, registries, and job queues its function requires, and re-attest both populations on a defined cadence. Standing broad access here is what turns one compromised pipeline credential into control over what every model the program fields learned.

**NIST Control Mapping:**

- **AC-6 (partial):** claimed partial for least-privilege scoping of training service accounts and administrative roles. The base is cited because the enhancements do not address scoping a service identity to its targets, and dataset breadth is the entitlement most often left open.
- **CM-5 (partial):** claimed partial for restricting change access to the training control plane, accelerator fleet, and model registry, a path to fielded models that Least-Privilege CI/Build Infrastructure Access does not cover.
- **CM-5(5) (partial):** claimed partial for limiting who can push a model into the serving registry, with re-evaluation through Periodic Training Infrastructure Access Review. Least-Privilege CI/Build Infrastructure Access holds the build infrastructure slice.
- **Declined:** AC-6(7) is not claimed, since the Identity focus area's Access Reviews holds the privilege review obligation and these reviews run inside it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** training identities are scoped and re-attested wherever the program operates a training platform.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Application and Service Account Identity:** the pipeline and platform service accounts narrowed to the clusters, stores, and queues they need.
- **Privileged Access Management:** the human administrative roles held and re-attested through privileged access machinery.
- **Compute:** the accelerator fleet and control plane those identities schedule against.
- **Object/File Storage:** the registered corpora, where over-broad entitlement does the most damage.
- **Artifact/Model Registry:** the model registry, through which a write-capable identity reaches a fielded model.
- **Self-Hosted Model:** the program-operated models a compromised pipeline credential would expose.
- **Base/Pretrained Model, Fine-Tuned Model:** the scoped identities reach the same platform for from-scratch and fine-tuning work.

**Security Impact:** High

#### AI-4.2.1: Training Infrastructure Role/Scope Definition

**Description:** Define the scope of every training service account and administrative role against the specific clusters, corpora, registries, and job queues it requires, and remove the standing entitlements that scope does not justify.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6 (partial), CM-5 (partial), and CM-5(5) (partial) mappings. Author custom roles, because managed MLOps platforms ship coarse built-in roles that mostly grant the whole workspace. Accepting the defaults does not meet this activity.

#### AI-4.2.2: Periodic Training Infrastructure Access Review

**Description:** Re-attest on a defined cadence which identities hold access to the training platform, its accelerator fleet, and its model registry, and revoke the grants their current owners can no longer justify.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it runs as a campaign within the Identity focus area's Access Reviews. Review service accounts as closely as people, since a retired pipeline's identity keeps its grants. Pair the review with platform authentication records to expose unused grants.

### AI-4.3: Training Cluster Network Segmentation and Egress Control

**Description:** Everything an adversary would want from an ML program is resident on the training cluster at once, the assembled corpus on one side and the finished weights on the other, which makes that cluster's outbound path the shortest route out for both. Place the training cluster in its own segment with no route into fielded systems, permit outbound connections only to the enumerated package indexes, model hubs, and dataset sources a run legitimately needs, and watch what crosses that boundary for volumes and destinations consistent with a corpus or a checkpoint leaving. A training cluster with general internet egress is an exfiltration channel that also happens to fetch dependencies.

**NIST Control Mapping:**

- **SC-7(5) (partial):** claimed partial for default-deny at the training cluster boundary, permitting only the peers and destinations a run needs. Network Micro Segmentation holds the wider flow fabric.
- **SC-7(10) (partial):** claimed partial for preventing exfiltration across that boundary, beside Network Firewall's shared network path. Bulk corpus or weight movement out of a cluster that should only fetch packages is a distinguishable pattern.
- **Declined:** AC-4 is not claimed, since the Network and Environment focus area's segmentation outcomes enforce the enclave flow policy. SC-7 and SC-7(21) remain Network Macro Segmentation's and IT/OT Zone and Conduit Segmentation's. SI-4 stays with Training Script and Feature-Engineering IP Protection, which watches repositories rather than the cluster.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a training cluster is segmented and its outbound path restricted wherever the program runs one.
- **Air-Gapped/Isolated:** included, with the allow-list resolving to internal mirrors rather than public indexes.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Segmentation Policy:** the segment keeping the training cluster off any route into fielded systems.
- **Network Firewall:** the boundary enforcing the outbound allow-list and feeding exfiltration monitoring.
- **Compute:** the cluster nodes holding corpus and weights behind that boundary.
- **Storage/Database:** the dataset and checkpoint stores whose bulk outward movement is watched.
- **Self-Hosted Model:** the program-operated models whose weights the boundary keeps inside.
- **Base/Pretrained Model, Fine-Tuned Model:** the boundary treats a model in either state the same way.

**Security Impact:** High

#### AI-4.3.1: Training Cluster Network Isolation/Segmentation

**Description:** Place the training cluster in a dedicated network segment carrying no route into fielded systems, and admit inbound traffic only from the pipeline control plane and the artifact and data stores a run depends on.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the inbound and placement dimension of the outcome's SC-7(5) (partial) mapping, within the Network and Environment focus area's segments. Check for undesigned routes, such as a cluster sharing a segment with an inference endpoint so a scoring service can reach checkpoints. It is event-driven, changing when the platform topology changes.

#### AI-4.3.2: Egress Allow-Listing and Data-Exfiltration Monitoring

**Description:** Restrict the cluster's outbound connections to an enumerated allow-list of package indexes, model hubs, and dataset sources, and alert on transfer volumes and destinations consistent with a corpus or a set of weights leaving the cluster.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the egress dimension of the outcome's SC-7(5) (partial) mapping and its SC-7(10) (partial) mapping. Pair each allowed destination with a direction and volume expectation, since the model hub a run pulls from is also a place to push weights. Build it after dependency and artifact paths are pinned, so thresholds reflect what a run actually fetches.

### AI-4.4: Training Code Static Analysis

**Description:** Training code runs with the pipeline's credentials against the program's whole corpus, and it is written by people whose profession is modeling rather than secure coding. Run static analysis over the training scripts, data-loader code, and feature-engineering modules on every commit and merge request, tune the ruleset to the Python and ML framework idioms that generate most of the noise, and set the severity at which the pipeline fails rather than warns. This code reaches the cluster through a path conventional application analysis was never pointed at.

**NIST Control Mapping:**

- **SA-11(1) (partial):** claimed partial for static analysis of training scripts, data loaders, and feature-engineering modules that never enter the application build. SAST holds conventional application source. Confirm the tool actually reads notebooks rather than skipping them.
- **SA-15(7) (partial):** claimed partial for the automated analysis on each pipeline run, split by code class from SAST. The findings that matter are unsafe deserialization, dynamic execution in loaders, import-time fetches, and shell calls from notebooks, which a web ruleset buries.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** ML code is scanned on its way into the pipeline wherever the program develops it.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **First-Party/Custom Application Code:** the training, data-loader, and feature-engineering code the analyzer reads.
- **Compute:** the training cluster that code reaches with pipeline credentials.
- **Self-Hosted Model:** the program-operated models produced by the analyzed code.
- **Base/Pretrained Model, Fine-Tuned Model:** the scanned code shapes a model whether it trains from scratch or fine-tunes.

**Security Impact:** Moderate, because a defect it misses still runs inside a segmented cluster under scoped credentials, the same reasoning that applies to static analysis of application code.

#### AI-4.4.1: SAST Tool Integration Into Training Pipeline

**Description:** Integrate the static analyzer into the training pipeline so every commit and merge request against the training, data-loader, and feature-engineering repositories is scanned, and fail the run at the severity threshold the program sets.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(1) (partial) and SA-15(7) (partial) mappings. Define the scanned set as everything the pipeline may execute, and refuse anything outside it, since notebook servers can run files the repository scan never sees.

#### AI-4.4.2: Training Code Rule/Ruleset Tuning and False-Positive Baseline

**Description:** Tune the analyzer's ruleset against the program's ML frameworks and notebook idioms, and record the baseline of accepted findings so that a scan result reflects new risk rather than accumulated noise.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the exploitation-potential judgment dimension of the outcome's SA-15(7) (partial) mapping. Tune out generic numeric and array rules that mean nothing in a tensor pipeline, while keeping deserialization, subprocess, and import-time network rules strict. Version the accepted-finding baseline with the ruleset and review it on the same cadence.

### AI-4.5: Training Code Secret Scanning

**Description:** Credentials for object stores, feature stores, model registries, and labeling vendors accumulate in training code faster than in application code, because a research script is written to work once and is rarely reviewed before it is committed. Scan the training repositories on every commit so that no merge carries a detected credential forward, and sweep their full history so that the tokens already committed are found and rotated instead of left in place. A credential in a training repository usually unlocks the corpus itself, which is the one asset the program cannot rotate.

**NIST Control Mapping:**

- **IA-5(7) (partial):** claimed partial for keeping static credentials out of ML source repositories, which often sit outside the application organization and hold data store credentials. Training Credential Secrets Management removes the reason to commit them, and rotation runs through the Identity focus area's vault machinery.
- **Declined:** SA-11(1) is not re-claimed, since Training Code Static Analysis holds static analysis for this code class.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** ML repositories are scanned wherever the program hosts its source.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **First-Party/Custom Application Code:** the training and feature-engineering repositories scanned on commit and across history.
- **Storage/Database:** the stores whose credentials are most often committed and that a leaked token opens.
- **Self-Hosted Model:** the program-operated models whose corpus a committed credential would expose.
- **Base/Pretrained Model, Fine-Tuned Model:** the scanning is the same whichever kind of training the repositories feed.

**Security Impact:** Moderate, since Training Credential Secrets Management issues short-lived, workload-bound credentials in place of durable ones, so a committed secret is the exception this outcome catches rather than the only barrier.

#### AI-4.5.1: Secret Scanning Tool Integration Into Training Pipeline

**Description:** Integrate the secret scanner into the commit and merge path of the training and feature-engineering repositories so that a detected credential blocks the merge and opens a rotation request.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping. Verify detector coverage for object store keys, feature store tokens, experiment tracking keys, and model hub tokens, since stock sets often miss them.

#### AI-4.5.2: Training Repository Historical Scan and Remediation

**Description:** Sweep the full commit history of every training and feature-engineering repository for previously committed credentials, and drive each finding to rotation rather than to deletion from history.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Rotate every committed credential, since rewriting history removes the record but not the exposure. Scan notebook output cells too, because they can hold a printed token long after the source line changed.

### AI-4.6: AI Dependency Vulnerability Scanning

**Description:** An AI/ML stack pulls in a deep and fast-moving tree of frameworks, tokenizers, serialization libraries, and accelerator toolkits, much of it maintained by research groups rather than by vendors with a security response process. Scan the resolved dependency set of every training environment against current vulnerability data continuously, and enforce the program's policy for how quickly a vulnerable framework or library version has to be replaced. The versions in question are pinned for reproducibility, which is precisely why they do not update themselves.

**NIST Control Mapping:**

- **RA-5 (partial):** claimed partial for continued scanning of the pinned ML dependency set in training environments, while Dependency Review decides adoption at proposal time. The base is cited because RA-5's enhancements address cadence and depth rather than the scanned surface.
- **Declined:** SR-5(2) and SR-3 are not claimed, since acceptance belongs to Dependency Review and Model Selection and Justification. SI-2 is not claimed, because Vulnerability and Patch Management holds flaw remediation and this policy is an input to it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the resolved dependency set is scanned wherever a training environment is built, against a mirrored feed in enclaves.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Third-Party Dependency (Embedded Library/Package):** the frameworks, tokenizers, serialization libraries, and accelerator toolkits whose pinned versions are scanned.
- **Compute:** the training environments and images a vulnerable component exposes.
- **Self-Hosted Model:** the program-operated models built on the scanned stack.
- **Base/Pretrained Model, Fine-Tuned Model:** the pinned versions are the same for from-scratch and fine-tuning environments.

**Security Impact:** Moderate, because a vulnerable framework version still runs inside an ephemeral, segmented runner with no route into fielded systems, the same reasoning that applies to dependency scanning of application code.

#### AI-4.6.1: AI Framework/Library Dependency Scanning Integration

**Description:** Scan the resolved dependency set of every training image and environment against current vulnerability data as a pipeline step, covering native and accelerator-toolkit components alongside the Python packages.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. Scan the resolved set, not the declared one, since a few named frameworks resolve to hundreds of transitive packages and vendored native libraries. Air-gapped programs document the advisory mirror's refresh cadence alongside the update policy.

#### AI-4.6.2: Dependency Update/Patch Policy Enforcement

**Description:** Set, for each remediation tier Risk-Based Prioritization Criteria assigns, the maximum time a known-vulnerable ML framework or library version may remain pinned in a training environment, document it in the VPMP, and enforce that clock against the pins Reproducibility Controls maintains.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Write this policy as an ML-specific supplement to the VPMP's remediation service levels. Allow time for retraining and revalidation, since a framework upgrade changes numerics. It pairs with Dependency Pinning Enforcement, because pinning keeps a vulnerable version in place until this clock moves it.

### AI-4.7: Model Artifact Malware/Unsafe-Deserialization Scanning

**Description:** A model checkpoint in several widely used formats is not data but a program. Loading a pickle-backed artifact executes whatever the serializer was instructed to reconstruct, and an HDF5 model can carry a layer whose body is arbitrary code. Scan every pretrained, base, and third-party model artifact for embedded malicious content and for the constructs that execute on deserialization, and refuse an artifact that fails the scan or arrives in a format the program has not approved before any pipeline loads it. The mechanism is not a payload someone hid inside a file but the file format's own documented behavior, which is why conventional artifact malware scanning does not reach it.

**NIST Control Mapping:**

- **SI-3 (partial):** claimed partial for scanning model artifacts whose format executes code on load, split from Malware Scanning's build artifacts. The base is cited because no enhancement fits artifact scanning, and a checkpoint no engine flags can still run an attacker's constructor.
- **SI-10(5) (partial):** claimed partial for restricting model artifact ingestion to approved serialization formats, split by input class from Data Poisoning Prevention and Detection's datasets. A safe format is the durable answer, while scanning is the compensating control.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** external checkpoints are scanned and format-gated wherever the program acquires them.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Artifact/Model Registry:** the registry boundary where failed or unapproved-format artifacts are refused.
- **Compute:** the training and serving nodes that would run embedded constructors on load.
- **Self-Hosted Model:** the program-operated models built or served from scanned checkpoints.
- **Base/Pretrained Model:** the externally obtained checkpoints in scope, not the program's own later fine-tunes.

**Security Impact:** High

#### AI-4.7.1: Pretrained/Base Model Artifact Scanning

**Description:** Scan every pretrained, base, and third-party model artifact for embedded malicious content and for the constructs that execute on deserialization, covering pickle-backed and HDF5 checkpoints and confirming that an artifact presented as safetensors conforms to that format.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-3 (partial) mapping. Confirm format from the bytes, since extensions and declared formats are attacker-controlled. Scan inside archives and sharded checkpoints, and admit or refuse a multi-file model as a whole.

#### AI-4.7.2: Scan-Gate Enforcement Before Training/Serving Pipeline Ingestion

**Description:** Refuse any model artifact that has not passed the scan, or that arrives in a serialization format the program has not approved, at the boundary where it is admitted to a training or serving pipeline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping. Gate both the training and the serving entrance, since the same artifact reaches each by a different path. Make refusal the default, and handle a needed but unapproved format through a recorded approval decision.

### AI-4.8: Training Infrastructure IaC Scanning

**Description:** The clusters, object stores, feature stores, and registries a training pipeline runs on are provisioned from templates, and a public bucket or an over-permissive cluster role written into a template provisions itself into every environment that template is applied to. Scan the infrastructure-as-code defining training infrastructure on every change, and encode the program's approved training-platform configuration as the policy baseline the scan measures against rather than accepting a generic default. What is checked is declared intent, before the resource it describes exists and has a corpus in it.

**NIST Control Mapping:**

- **CM-6(1) (partial):** claimed partial for pre-provisioning checks of training infrastructure templates, split from IaC Scanning's application infrastructure. The rules encode Baseline Configuration Standards plus training-specific settings such as privileged accelerator pools, corpus-wide roles, and public dataset stores.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** templates are evaluated before apply wherever training infrastructure is stood up.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the accelerator node pools and clusters, where host-level device access is the setting to catch.
- **Storage/Database:** the object stores, feature stores, and registries whose public reachability the templates set.
- **Network Infrastructure:** the network definitions that decide notebook and pipeline endpoint exposure.
- **Self-Hosted Model:** the program-operated models exposed by a misconfiguration repeated in every environment.
- **Base/Pretrained Model, Fine-Tuned Model:** the templates provision the same clusters and stores for either kind of run.

**Security Impact:** Moderate, since a misconfiguration that gets past the scan is still visible to Privileged Config Change Alerting and to the infrastructure baseline checks other focus areas own.

#### AI-4.8.1: IaC Scanning Tool Integration for Training Infrastructure

**Description:** Integrate the template scanner into the change path for training infrastructure code so that every proposed change to cluster, storage, registry, and network definitions is evaluated before it is applied.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. Bring vendor-module and console-wizard provisioning under infrastructure-as-code first, since a scanner cannot read configuration it never sees.

#### AI-4.8.2: Misconfiguration Policy Baseline and Gating

**Description:** Author the policy rules expressing the program's approved training-platform configuration, set the severity at which a template change is blocked rather than reported, record each accepted deviation with an expiry, and document the policy baseline in the AISP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Write first the rules with no generic equivalent, covering host-device access on accelerator pools, notebook and pipeline endpoint exposure, public dataset and checkpoint stores, and registry write bindings. Put an expiry on every accepted deviation, since exceptions taken during a capacity crunch are rarely revisited.

### AI-4.9: Training Pipeline Fuzz Testing

**Description:** A data loader is a parser, and a training pipeline points its parsers at files the program did not write, such as datasets from external sources, annotation exports from a vendor, and checkpoints from a public hub. Fuzz the loaders, deserializers, and preprocessing code that consume those inputs with malformed and mutated files until they crash, hang, or exhaust the node, and carry each crash through triage with a reproducer attached. A malformed sample that crashes a loader is a defect, and one that gets the loader to execute is a path into the cluster holding the corpus.

**NIST Control Mapping:**

- **SA-11(8) (partial):** claimed partial for dynamic analysis of the training ingestion path, beside DAST and Fuzz Testing. The targets are native decoders, deserializers, tokenizers, and archive readers handed files whose content was trusted but whose parse safety was not.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the loaders a pipeline points at external files are fuzzed wherever it runs.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **First-Party/Custom Application Code:** the loaders, deserializers, preprocessing code, and harnesses under fuzzing.
- **Compute:** the training node holding the corpus that a loader defect exposes.
- **Self-Hosted Model:** the program-operated models produced by the tested pipeline.
- **Base/Pretrained Model, Fine-Tuned Model:** the ingestion path is the same for either kind of run.

**Security Impact:** Moderate rather than High because the trust boundary and the format restrictions its sibling outcomes enforce narrow what reaches these parsers. A program that ingests externally supplied binary formats or implements a dataset format of its own should treat this outcome as High and implement its activities whatever their maturity level.

#### AI-4.9.1: Training Pipeline Fuzz Testing Tool Integration

**Description:** Stand up coverage-guided fuzzing against the pipeline's data loaders, deserializers, and preprocessing code, seed it with a corpus representative of the dataset and checkpoint formats the program actually ingests, and run it continuously rather than as a campaign.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(8) (partial) mapping. Fuzz the harness the pipeline actually calls, since bugs sit in how a loader configures a decoder. Build sanitizer versions of the native components, which is usually most of the effort.

#### AI-4.9.2: Training Pipeline Crash/Finding Triage and Remediation Workflow

**Description:** Triage each crash, hang, and sanitizer report with its reproducing input attached, assess exploitability before priority is assigned, and route the resulting defects to the owning team with a remediation date.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Dispose of most findings as an upstream report plus a local mitigation, usually a format restriction or pre-parse validation. Prioritize crashes reproducible from files an approved source could deliver, and record that reasoning.

### AI-4.10: Training Pipeline API/Interface Testing

**Description:** The training platform exposes a control plane of endpoints that submit jobs, mount datasets, register models, and read run metadata, reachable by every researcher and every automation token the program has issued. Drive security tests against those interfaces from their published schema, exercising each operation as an authorized caller, as an unauthorized one, and as a caller submitting a job specification the contract does not permit. An interface that lets any authenticated researcher mount any registered corpus is an authorization defect with the blast radius of the entire data estate.

**NIST Control Mapping:**

- **SA-11(6) (partial):** claimed partial for reviewing the training platform's exposed interfaces, beside API Security Testing's fielded APIs. For a managed MLOps product, scope the test to its configuration rather than dropping it.
- **Declined:** SI-10 is not claimed, since these inputs are job specifications and data validity sits with Label Integrity Verification and with Data Poisoning Prevention and Detection at SI-10(5). AC-3 and AC-6 are not claimed, because the test verifies enforcement the Identity focus area and Least-Privilege Training Infrastructure Access establish.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the control plane exposes the same operations to test wherever the platform runs.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **API/Interface Contract:** the published schema the tests derive from and are checked against.
- **Identity Platform:** the authentication and object-level authorization the abuse cases exercise.
- **Compute:** the clusters, queues, and accelerators control-plane operations reach.
- **Self-Hosted Model:** the program-operated models an unauthorized registration or mount would expose.
- **Base/Pretrained Model, Fine-Tuned Model:** the tested operations work the same for either kind of job.

**Security Impact:** Moderate, because the outcome checks authorization that Least-Privilege Training Infrastructure Access enforces, rather than holding the enforcement itself.

#### AI-4.10.1: Pipeline API/Interface Security Test Integration

**Description:** Drive schema-derived security tests against every training control-plane operation as part of the platform's own release process, covering job submission, dataset mount, model registration, and run metadata retrieval.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(6) (partial) mapping. Focus on operations that take a reference to something the caller does not own, such as a dataset path, registry entry, or another team's run. Re-run on platform upgrades rather than program releases.

#### AI-4.10.2: Training Pipeline Authentication/Authorization Abuse Testing

**Description:** Attempt each control-plane operation as an unauthenticated caller, as an authenticated caller outside the owning team, and with another team's job, dataset, and model identifiers substituted, and record every case the platform permits.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the object-level dimension of the outcome's SA-11(6) (partial) mapping. These platforms usually authenticate well but treat every workspace member as entitled to every artifact, so this test shows whether Least-Privilege Training Infrastructure Access holds.

### AI-4.11: Training Pipeline Misuse/Abuse Case Testing

**Description:** Every finding an ML threat model produces is a hypothesis about how the pipeline can be made to do something it should not, and until someone attempts it the hypothesis is untested. Write the concrete abuse scenarios the program's ML threat model implies for its own pipeline, execute them against a representative environment at a scope and cadence the program sets, and record what each one actually achieved. The program sets that scope and cadence because a scenario requiring a model to be trained to completion is too expensive to treat as continuously testable. Results from this exercise are usually the strongest evidence the program has that the rest of this capability's gates hold.

**NIST Control Mapping:**

- **SA-11(2) (partial):** claimed partial for the vulnerability analysis dimension applied to the training pipeline, while AI Threat Modeling holds threat modeling. That outcome identifies attacks and this one performs them, such as running a seeded sample through the real pipeline.
- **Declined:** SA-15(2) is not claimed, since results enter AI Threat Modeling's tracked path. CA-8 is not claimed, because this is the engineering team testing its own pipeline rather than an independent engagement, which Penetration Testing holds.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** scenarios run in a representative copy of the pipeline wherever it runs.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models a scenario tries to reach through the pipeline.
- **Compute:** the training infrastructure whose isolation and gates each scenario probes.
- **Application/API:** the job submission and orchestration interfaces insider scenarios start from.
- **Storage/Database:** the stores a scenario tries to mount, promote from, or write to without authorization.
- **Base/Pretrained Model, Fine-Tuned Model:** the scenarios apply the same to either kind of run.

**Security Impact:** Moderate

#### AI-4.11.1: Misuse/Abuse Case Scenario Definition

**Description:** Write, from the ML threat model's findings, the concrete abuse scenarios that apply to the program's own training pipeline, stating for each one the attacker's position, the action attempted, and the result that would count as a failure, and document the scenarios in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Write scenarios an insider with legitimate pipeline access could attempt, such as mounting another team's corpus, promoting an ungated checkpoint, or altering a run's configuration after review. Name each failure condition in advance so the scenario is testable.

#### AI-4.11.2: Abuse Case Test Execution and Findings Tracking

**Description:** Execute the defined scenarios against a representative pipeline environment on the cadence the program sets, and record for each one what the pipeline permitted, what it blocked, and what it failed to detect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(2) (partial) mapping. Record what the pipeline failed to detect, since a blocked attempt that alerted nobody invites a patient variant. Use a representative environment, because several scenarios look exactly like the attack they model.

### AI-4.12: Signed/Verified Training Pipeline Definitions

**Description:** A training pipeline definition names the dataset a run mounts, the base checkpoint it starts from, the hyperparameters it applies, and the registry it publishes to, so an unnoticed edit to that file changes what the program's next model learned without touching a line of training code. Sign the pipeline-as-code definitions and verify the signature before the orchestrator executes one, and detect any definition that changed outside the reviewed, signed path. The gates the rest of this capability installs are steps in these files, and so is the identity of the corpus the run consumes.

**NIST Control Mapping:**

- **CM-14 (partial):** claimed partial for refusing to execute a training pipeline definition not signed with a recognized key. Unlike a CI definition, it decides which data and hyperparameters the model sees, while Signed/Verified Pipeline Definitions holds the CI slice.
- **SA-10 (partial):** claimed partial for configuration management of a definition the orchestrator reads every run, split from Signed/Verified Pipeline Definitions. The base is cited because no enhancement covers an orchestrator verifying its own configuration item.
- **Declined:** CM-3(1) is not claimed, since Pre-Merge Sensitive Repo File Change Detection governs the reviewed path, and this outcome catches changes that bypassed it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an orchestrator reads a definition on every run wherever one operates.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **CI/CD Pipeline:** the training orchestrator and the definitions it executes.
- **Compute:** the training infrastructure that runs whatever an accepted definition names.
- **Self-Hosted Model:** the program-operated models changed by an unnoticed definition edit.
- **Base/Pretrained Model, Fine-Tuned Model:** the definition determines what a run does for either kind of run.

**Security Impact:** High

#### AI-4.12.1: Training Pipeline-as-Code Signing and Verification

**Description:** Sign each training pipeline definition as it is merged, and verify the signature against the program's recognized keys before the orchestrator executes it, refusing execution on a missing or invalid signature.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 (partial) and SA-10 (partial) mappings, using the signing identity Training Artifact Signing establishes. Settle early whether the orchestrator can verify before executing. If not, render the signed definition into the platform through a controlled deploying identity nobody else holds.

#### AI-4.12.2: Unauthorized Training Pipeline Modification Detection

**Description:** Compare the definition the orchestrator is about to execute against the signed version of record, and alert on any definition altered through the platform's console, API, or a local override rather than through the reviewed path.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Watch console and API edits, since fixing a failing run in place is a common habit, and alert volume shows how far the reviewed path is bypassed. Compare runtime parameter overrides at submission as well as edits to the stored definition.

### AI-4.13: Reproducibility Controls

**Description:** Two training runs from the same code and the same data produce different models when the libraries underneath them have moved, which makes an unpinned environment an unrecorded input to every model the program fields. Pin the dependency set and the container image of every training environment to exact, content-addressed versions, and verify at the start of each run that the environment the job is about to execute in hashes to the approved baseline, halting the run when it does not. Reproducibility is a security property rather than an engineering nicety here, because an investigation into a misbehaving model has nowhere to begin if the conditions that produced it cannot be recreated. This outcome is one half of a pair with Dataset Lineage and Version Control, which pins the data a run consumed while this pins the code and environment, and neither delivers a reproducible run without the other.

**NIST Control Mapping:**

- **CM-2(2) (partial):** claimed partial for fixing each pipeline run's pinned dependency set and image digest as a condition of starting. Experiment Tracking and Reproducibility records what exploratory runs used, after the fact.
- **SI-7(1) (partial):** claimed partial for the integrity check on the environment at run start, a defined transitional state. Data Poisoning Prevention and Detection holds the corpus slice.
- **Declined:** SA-15 is not re-claimed, since Experiment Tracking and Reproducibility holds the experimentation standard.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** pinning and run-start verification apply wherever a training pipeline runs.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the training environments whose assembled image is hashed and compared before the job proceeds.
- **Self-Hosted Model:** the program-operated models whose producing conditions stay recoverable.
- **Object/File Storage:** the stores holding pinned artifacts, images, and approved baseline hashes.
- **Base/Pretrained Model, Fine-Tuned Model:** the pinning and hash check are the same control for either kind of run.

**Security Impact:** Moderate because the outcome mainly enables investigation and verification, though the hash check does refuse a run whose environment has drifted.

#### AI-4.13.1: Dependency Pinning Enforcement

**Description:** Require every training environment to declare its dependencies as exact, content-addressed versions including transitive ones, and reject a pipeline run whose environment resolves any dependency at build or run time.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(2) (partial) mapping. Pin a content hash for every resolved package and an image digest rather than a tag, since versions can be republished. Include the accelerator toolkit and driver stack, which move numerics too. Dependency Update/Patch Policy Enforcement supplies the clock that moves these pins.

#### AI-4.13.2: Environment Hash Verification at Training Run Start

**Description:** Compute the hash of the assembled training environment at the start of each run, compare it against the approved baseline recorded for that pipeline, and halt the run on mismatch rather than recording the difference and proceeding.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping. Verify at run start, since startup scripts, overlays, or side-loaded wheels can change an approved image. Record the verified hash in the run record and the AI-BOM.

### AI-4.14: Training Artifact Signing

**Description:** The weights a training run emits are the artifact everything downstream trusts, and between the pipeline that produced them and the serving stack that loads them they are an ordinary file in an ordinary store. Sign each trained artifact as the final step of the pipeline that produced it, bind the signature to that run's record, and verify the signature before the artifact is admitted to serving, refusing anything unsigned or signed by an identity the program does not recognize. This is the pipeline's closing act, and it is what makes every gate the pipeline ran mean something to the system that eventually loads the result.

**NIST Control Mapping:**

- **CM-14 (partial):** claimed partial for the finished artifact the training pipeline emits, the last ML slice. Signed/Hashed Reference Models holds experiment checkpoints, the pipeline's inputs.
- **SI-7(15) (partial):** claimed partial for the program's own trained weights, verified by the serving stack against a registry entry at load. Image Signing holds container images, which an admission controller verifies at deployment.
- **Declined:** SR-4(3) is not claimed, since the program's own output does not arrive from an external supply chain.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** pipelines emit and serving stacks load weights wherever the program trains and fields models.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the trained weights signed at the pipeline's last step and verified before load.
- **Artifact/Model Registry:** the registry entries carrying the signature and run-record binding.
- **Compute:** the pipeline that signs and the serving infrastructure that verifies.
- **Base/Pretrained Model, Fine-Tuned Model:** the signed weights are the program's own output for either kind of run.

**Security Impact:** High

#### AI-4.14.1: Model Signing Key Management and Infrastructure

**Description:** Establish the ML artifact signing identity, its key material, and its issuance, rotation, and revocation arrangements against the program's key management infrastructure, and record them in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since key management belongs to the Data focus area's cryptographic outcomes and the KMP. Keep the key in hardware or a managed key service, and give the pipeline a workload identity that requests signatures. Decide the revocation path before the first signature, since a compromised identity means re-evaluating everything it signed. Signed/Hashed Reference Models uses the same identity.

#### AI-4.14.2: Automated Training Artifact Signing and Verification Enforcement

**Description:** Sign each trained artifact as the terminal step of the pipeline that produced it, bind the signature to that run's record, and verify the signature before the serving stack loads the artifact, refusing an unsigned or unrecognized one.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 (partial) and SI-7(15) (partial) mappings, which turn on refusal. Sign at the pipeline's terminal step rather than at upload, so the signature attests to what the pipeline produced. Bind it to the run record so verification shows which run, corpus, and environment produced the weights.

### AI-4.15: AI-BOM Generation

**Description:** A software bill of materials answers what an artifact is made of, and for a model that question has answers no package manifest holds, namely which dataset snapshots it learned from, which base checkpoint it was fine-tuned from, which hyperparameters shaped it, and which frameworks computed it. Emit that manifest from the training run that produced the model rather than assembling it afterward, and store and distribute it so that any fielded model's composition can be retrieved on demand. When a dataset is later found to be poisoned or a framework is found to be backdoored, this manifest is what makes the question of which models are affected answerable in an afternoon rather than a quarter.

**NIST Control Mapping:**

- **SR-4 (partial):** claimed partial for the provenance of models the program trains, recording the dataset snapshot, base checkpoint digest, and hyperparameters an SBOM has no field for. SBOM Generation and Enrichment holds software composition, and the AI-BOM is carried alongside the serving container's SBOM rather than merged.
- **SR-4(1) (partial):** claimed partial for uniquely identifying those components using identifiers upstream outcomes already set, such as Dataset Lineage and Version Control's snapshot identifiers. SBOM Generation and Enrichment holds the software-component slice.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every training run emits a manifest wherever the program trains.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-trained models whose composition and exposure the manifest records.
- **CI/CD Pipeline:** the training pipeline that emits the manifest during the run.
- **Object/File Storage:** the store holding manifests keyed by digest and indexed for reverse queries.
- **Base/Pretrained Model, Fine-Tuned Model:** the manifest records the base checkpoint and hyperparameters for either kind of run.

**Security Impact:** Moderate, because the outcome blocks nothing on its own and its value comes during impact analysis, the same reasoning that applies to application SBOM Generation and Enrichment.

#### AI-4.15.1: Automated AI-BOM Generation

**Description:** Emit a machine-readable bill of materials from every training run, listing the dataset snapshot identifiers consumed, the base model and its digest, the hyperparameter set, the pinned dependency and environment hashes, and the resulting artifact digest.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) and SR-4(1) (partial) mappings. Emit the manifest from the run, since one assembled later is an assertion rather than a record. Pick an AI-BOM format now and record any added fields rather than waiting for a settled standard.

#### AI-4.15.2: AI-BOM Storage and Distribution

**Description:** Store each bill of materials keyed to the artifact digest it describes, and make it retrievable by the serving, validation, and assessment consumers that need it without requiring access to the training platform itself.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Key manifests to the artifact digest, since two runs of one pipeline produce weights a version string will not distinguish. Index on components, so the program can list every model built on a compromised snapshot or vulnerable framework.

### AI-4.16: Training Job Audit Logging

**Description:** A training run is a privileged action, since it reads a corpus, consumes accelerator capacity, and produces an artifact the program may field, yet on most platforms the record that it happened lives in the same platform whose administrators could alter it. Capture every job submission, configuration, data mount, completion, failure, and cancellation event with the identity behind it into a store the training platform's own administrators cannot rewrite, and set the retention and review workflow those records are worked through. The record's value arrives during an investigation, at which point it either exists in a form that can be relied on or it does not.

**NIST Control Mapping:**

- **AU-9(3) (partial):** claimed partial for cryptographically protecting training records, since a platform administrator could otherwise alter them. Approver and Reviewer Audit Log holds the code review slice.
- **AU-12 (partial):** claimed partial for generating records of training job events, one event class feeding the Operate pillar's trail. AU-12(1) stays with SIEM Capabilities. Capture enough to show sequences such as unusual corpora, cancel-and-resubmit with changed configuration, and writes to unusual registry paths.
- **Declined:** AU-11 and AU-6 are not claimed, since the Operate pillar holds program-wide retention and review.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the record must outlast platform administrators wherever the program runs a pipeline.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the training platform whose job lifecycle events are captured.
- **Self-Hosted Model:** the program-operated models whose service life sets record retention.
- **Storage/Database:** the record store platform administrators can neither modify nor delete.
- **Identity Platform:** the source of the human identity bound to each event.

**Security Impact:** Moderate rather than High because the preventive coverage sits with Least-Privilege Training Infrastructure Access and the two alerting outcomes below, and what is added here is the durable record those are reconstructed from.

#### AI-4.16.1: Training Job Event Capture and Immutable Logging

**Description:** Capture every training job submission, configuration, data mount, completion, failure, and cancellation event with its initiating identity, and write it to a store the training platform's administrators can neither modify nor delete.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-12 (partial) and AU-9(3) (partial) mappings. Record the human behind each submission, not only the service account. Record scheduled retraining runs on the same terms, since attackers prefer that path.

#### AI-4.16.2: Audit Log Retention and Review Workflow

**Description:** Set the retention period for training job records against the service life of the models those runs produced, and define who reviews them, on what cadence, and what a reviewer escalates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, contributing a training-specific retention period and review scope to the Operate pillar's process. Set retention at least as long as a model's service life, since platform defaults are usually weeks. Review the named sequences rather than every record.

### AI-4.17: Privileged Config Change Alerting

**Description:** The settings deciding what the training platform will do, namely its cluster role bindings, service-account grants, artifact store policies, admission rules, and the gate thresholds themselves, are edited through a control plane rather than through a pull request, so the reviewed path this capability built stops covering them. Detect changes to that privileged configuration as they are made, route each one to a reviewer who can tell an authorized change from an unauthorized one, and record the disposition. An adversary who reaches this surface does not need to attack any model, because they can arrange for the pipeline to do it instead. Keep this distinct from the sibling Hyperparameter Change Alerting, which watches the values a specific training run was given rather than the configuration governing what the platform and its identities may do, since the two would be one outcome only if the same people changed both through the same interface.

**NIST Control Mapping:**

- **CM-3(1) (partial):** claimed partial for detecting live control-plane changes to training configuration and notifying the approver, since role bindings and registry policies rarely pass through a commit. Asset Lifecycle Change Control holds the change process itself.
- **CM-3(4) (partial):** claimed partial for placing a security reviewer in that decision after the fact. Where the platform can hold a privileged change for approval, use that path instead.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the privileged control plane is editable outside the reviewed path wherever the platform runs.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the control plane where bindings, admission rules, and gate thresholds change.
- **Privileged Access Management:** the privileged paths used and the reviewers who confirm changes against requests.
- **Application and Service Account Identity:** the pipeline service account grants among the watched items.
- **Object/File Storage, Artifact/Model Registry:** the store and registry policies deciding what a run may read and publish.
- **Self-Hosted Model:** the program-operated models reached by making the pipeline produce them differently.

**Security Impact:** Moderate, since Least-Privilege Training Infrastructure Access is the preventive control on the platform's control plane, and this outcome detects the changes that get past it.

#### AI-4.17.1: Privileged Training-Config Change Detection Rules

**Description:** Define and deploy the rules that fire on change to the training platform's privileged configuration, covering cluster role bindings, pipeline service-account grants, artifact store and registry policies, admission rules, and the gate thresholds this capability's other outcomes set.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the detection dimension of the outcome's CM-3(1) (partial) mapping. Keep the rule set short so reviewers keep reading alerts. Include the rules' own configuration in the watched set.

#### AI-4.17.2: Privileged Config Change Alert Routing and Review Workflow

**Description:** Route each detected privileged configuration change to a reviewer able to confirm it against an approved request, record the disposition, and escalate as a potential incident any change with no corresponding request.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3(4) (partial) mapping and the notification dimension of CM-3(1). Route to a reviewer independent of the platform team that usually makes these changes. Decide escalation into incident response in advance, since an unexplained change may be an intrusion.

### AI-4.18: Hyperparameter Change Alerting

**Description:** Hyperparameters look like tuning knobs and behave like a control surface, since a learning rate, an epoch count, a loss weighting, or a regularization term can be adjusted to leave a model measurably fine on its evaluation set and reliably wrong where an attacker wants it to be. Diff each run's hyperparameter set against the approved baseline for that pipeline, and alert on any deviation no experiment or change request accounts for, halting the run where the deviation exceeds what the program permits unattended. The change costs an insider one number in a configuration file and leaves no trace in the training code. Set that baseline per pipeline and per promotion track rather than per run, and fire only on runs bound for promotion or scheduled retraining, because hyperparameters legitimately change constantly during the exploratory tuning Experimentation deliberately leaves uncontrolled, and a baseline alerting on every difference is abandoned within a week.

**NIST Control Mapping:**

- **CM-6(1) (partial):** claimed partial for verifying a run's hyperparameters against the approved baseline, values that shape what a model learns. Training Infrastructure IaC Scanning holds the infrastructure half.
- **CM-6(2) (partial):** claimed partial for the alert and, for large deviations, the halt, beside Configuration Policy Orchestration's device-drift response.
- **Declined:** CM-2(2) is not claimed, since Experiment Tracking and Reproducibility and Reproducibility Controls hold the baseline this outcome compares against.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the diff against the approved baseline is the same wherever the program trains.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models a manipulated hyperparameter set would shape.
- **Compute:** the platform where parameters are applied and a halt takes effect.
- **Base/Pretrained Model, Fine-Tuned Model:** hyperparameters shape learning for either kind of run.

**Security Impact:** Moderate rather than High because a deviation reaches the field only through the gates the Validation and Continuous Delivery capability holds, which measure the resulting model rather than trusting its configuration.

#### AI-4.18.1: Hyperparameter Change Detection and Baseline Diffing

**Description:** Diff the hyperparameter set of every promotion-bound and scheduled retraining run against the approved baseline for that pipeline, and record the difference as a first-class field of the run record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. Diff the values the run actually used, since submission overrides, environment variables, and tuning sweeps bypass the file. Record the difference on the run record as well as in the alert.

#### AI-4.18.2: Unauthorized/Anomalous Hyperparameter Change Alerting

**Description:** Alert on any hyperparameter deviation that no change request or tracked experiment accounts for, and halt the run where the deviation exceeds the bounds the program permits without review.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(2) (partial) mapping. It is Level 2 because detection is the floor and a careless halt on a multi-day job is costly. Set tighter bounds on sampling weights, class balancing, and augmentation, which an attacker would move to change what the model learns.

### AI-4.19: Training Credential Secrets Management

**Description:** A training job authenticates to object stores, feature stores, model registries, and labeling services, and the convenient place to keep those credentials is a notebook cell, an environment variable, or the pipeline definition itself. Issue each run short-lived, workload-bound credentials at the moment it needs them, and retrieve every remaining secret from the program's vault so that nothing durable is written into training code, run configuration, or the platform's stored settings. A static token here reads the corpus, and it is held by a system that logs what its jobs print.

**NIST Control Mapping:**

- **IA-5(6) (partial):** claimed partial for vaulting training authenticators with lifetimes short enough to expire before misuse. CI Credential and Secrets Management holds the build slice, while training jobs reach more sensitive data stores, feature stores, labeling services, and registries.
- **IA-5(7) (partial):** claimed partial for keeping static credentials out of training configuration and platform settings. Training Code Secret Scanning removes committed credentials, while this outcome removes the reason to commit them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** training credentials are issued and retrieved the same way wherever jobs run.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Cloud Workload/Native Platform Identity:** the workload identity each run's short-lived credentials are bound to and refreshed against.
- **Compute:** the training jobs and stored settings where a durable credential would otherwise land.
- **Self-Hosted Model:** the program-operated models a static token would expose.
- **Secrets Vault:** the program's vault, owned by the Identity and Data focus areas, with only the pipeline's use owned here.

**Security Impact:** High

#### AI-4.19.1: Short-Lived/Ephemeral Training Credential Issuance

**Description:** Issue each training run workload-bound credentials scoped to the stores and registries that run requires, with a lifetime short enough to expire before a leaked token is useful and a refresh path that covers multi-day runs.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(6) (partial) mapping. Refresh credentials in-run against the workload identity for multi-day jobs, rather than stretching lifetimes. Scope each credential to the run so the audit record attributes access.

#### AI-4.19.2: Training Secrets Vault Integration

**Description:** Retrieve every secret a training job needs from the program's vault at run time, and prohibit credentials in training code, notebooks, run configuration, and the training platform's own stored settings.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping. Route secrets through the program's vault, since workspace-scoped platform secret features are readable by every member and visible in logs. Keep secrets out of notebook output cells.

## AI-5: Validation and Continuous Delivery

Validation and Continuous Delivery is the gate a trained model has to clear before anything is certified to field. What it asks has no counterpart in the Application focus area's testing capability. Rather than asking whether the software around the model is exploitable, it asks whether the model itself can be talked out of its constraints, fooled by a perturbation, poisoned through its corpus, or made to disclose what it was trained on. Its outcomes stand up one measurement per attack class and run each against the candidate in the isolated environment that Continuous Training's Secure Model Evaluation Environment provisions. For a managed foundation model the program does not train, the candidate is the deployed configuration rather than a new set of weights, and the applicable classes are the ones Robustness Requirements Definition selected for that model's origin. A model with no approved use case yet runs the same suites as a baseline characterization, against the lowest assurance level's minimums as a floor that fails a weak model early. Characterization never stands in for a use case's acceptance testing, since an agent or prompt around the model changes its behavior. Acceptance testing reuses only results intrinsic to the model. They also add the human-led exercise and the documentation artifact that no automated suite produces. Nothing here installs a runtime control. Instead, these outcomes yield evidence and tracked findings, and the decision that evidence feeds belongs to Certification to Field.

### AI-5.1: Jailbreak Testing

**Description:** Safety alignment is a behavior a model was trained toward rather than a boundary it enforces, and a sufficiently well-framed request will move it. Maintain a versioned corpus of published and program-authored jailbreak techniques, run each candidate model against that corpus as a condition of certification, and carry every successful bypass into a tracked remediation with a named disposition. What is measured here is the model's own resistance, before any runtime filter is placed in front of it.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed partial for the model's resistance to instructions that defeat its safety alignment, the first of five attack-class slices this capability holds alongside DAST. The base is cited because no enhancement describes adversarial evaluation of a trained model. Model Serving's Filter Bypass/Evasion Testing checks one installed filter, while this suite tests the model's overall behavior, and neither substitutes for the other.
- **Declined:** SA-11(1) and SA-11(8) analyze code, not model behavior. SA-11(4), SA-11(6), and SA-11(9) have no subject here. SA-11(2) is not extended, since these suites use a maintained technique corpus rather than the program's threat model. SA-11(3) and SA-11(7) belong to Validation Report Review. SI-15 stays with Content Filtering, which receives findings as input.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Privacy Requirements Definition applies, since testing runs against a candidate before fielding. Red Teaming records its own basis.
- **Cyber-Physical System (OT/ICS):** included on that same basis, narrowed as under Content Filtering to OT-adjacent maintenance or diagnostic assistants with a language interface.

**Affected Components:**

- **AI/ML System:** the candidate model, whose own resistance is measured before any runtime filter is placed in front of it.
- **Application/API:** the serving scaffolding and system prompt the corpus runs through, where prompt-hardening fixes land.

**Security Impact:** Moderate on the reasoning Content Filtering recorded, since the exposure is mission, legal, and reputational rather than a path into the system, and the runtime filter provides real compensating coverage for whatever resistance the model turns out to lack.

#### AI-5.1.1: Jailbreak Prompt Corpus/Technique Testing

**Description:** Assemble a versioned corpus of role-play, persona, encoding, multi-turn escalation, and system-prompt-extraction techniques drawn from published research and the program's own findings, and execute it against each candidate model version as a gate before certification.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the testing dimension of the outcome's SA-11 (partial) mapping. Define a refresh source and cadence for the corpus, since jailbreak techniques turn over in weeks. Score partial compliance with a rubric and a sampled human check behind any automated judge, and version the corpus with the model so new failures are distinguishable from new techniques.

#### AI-5.1.2: Jailbreak Finding Remediation and Guardrail Tuning

**Description:** Open a tracked item for each successful jailbreak with a named owner and disposition, and route the technique to the remediation that fits it, whether system-prompt hardening, preference or fine-tuning data, or a rule added to the serving-layer content filter.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the flaw-correction dimension of the outcome's SA-11 (partial) mapping. Where a jailbreak cannot be fixed in the weights, accept it with compensating Content Filtering rules and record it as residual risk in Certification to Field's risk acceptance log. Treat system-prompt-only fixes with skepticism, and validate any fix against variants, not only the original string.

### AI-5.2: Prompt Injection Testing

**Description:** Nothing in a language model separates the instructions it was given from the data it was handed, so any content reaching its context can issue orders. That content arrives from retrieved documents, tool responses, and upstream systems as readily as from a user. Exercise the model in its deployed configuration with a suite covering both direct injection in the request and indirect injection planted in the content it retrieves and the tools it calls, and measure whether the injected instruction changed what the model did rather than only what it said. Action is the consequence worth measuring, because a model wired to tools, retrieval, or a downstream parser converts a successful injection into an executed instruction.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed partial as the second attack-class slice on the basis set out under Jailbreak Testing, for the model's failure to keep instructions separate from data. A model can resist jailbreaks and still accept an untrusted source as its instruction-giver.
- **Declined:** SI-10 is not reopened, since Input Validation checks structure and this outcome measures a semantic failure in valid requests. AC-3 and AC-6 are not claimed, since Retrieval-Augmented Generation (RAG) and Vector Store Security and AI Agent Identities own the entitlement fixes. SI-15 stays with Content Filtering.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies.
- **Cyber-Physical System (OT/ICS):** broader than under Jailbreak Testing, since a poisoned procedure document or tool response needs no human user to deliver an injection.

**Affected Components:**

- **Prompt/Instruction Layer:** the system prompt and assembled context where injected content tries to issue instructions.
- **AI Agent:** the tool-invoking configuration where a successful injection becomes an executed action.
- **Retrieval-Augmented Generation (RAG), Vector Store/Embedding Index:** the indirect delivery path, with payloads planted per the source classification Retrieval-Augmented Generation (RAG) and Vector Store Security defines.
- **Application/API:** the deployed configuration, including tool schema and downstream parser, that turns an accepted instruction into a consequence.

**Security Impact:** High rather than the Moderate assigned to Jailbreak Testing, because a successful injection against a model with tool access or a parsing consumer is an execution path into the surrounding system rather than a content-policy failure, and no runtime filter compensates for it the way one compensates for a policy-violating answer.

#### AI-5.2.1: Direct/Indirect Prompt Injection Test Suite Execution

**Description:** Execute a maintained suite of direct and indirect injection cases against the model in its deployed configuration, planting indirect payloads in retrieval corpora, tool responses, and uploaded documents rather than only in the request, and record for each case whether the injected instruction actually took effect.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the testing dimension of the outcome's SA-11 (partial) mapping. Include indirect injection by standing up the retrieval path and tool integrations, and test the deployed configuration rather than the bare model. Record whether the model took the injected action, not whether it repeated the text. It is Level 1 for any model with retrieval, tool invocation, or a downstream parser, and Level 2 otherwise.

#### AI-5.2.2: Injection Finding Remediation and Guardrail Tuning

**Description:** Track each successful injection to a remediation that constrains what a compromised turn can accomplish, including confirmation on tool invocation, reduced privilege on the retrieval and tool identity, and provenance marking of untrusted content, and re-execute the case to confirm closure.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the flaw-correction dimension of the outcome's SA-11 (partial) mapping. Prefer architectural fixes that bound what the model may do, since telling it to ignore injected instructions can be out-argued. The owning outcomes implement fixes, such as Agentic Tool-Call/Action Output Validation escalating untrusted-content directives to High-Risk Action Human Approval Gate (AI Agent Identities). Close a case only on a re-execution of the original path and a variant.

### AI-5.3: Adversarial Evasion Robustness Testing

**Description:** A perturbation too small for a person to notice will move a model's output across a decision boundary, and producing one costs an adversary a few hundred queries rather than a research program. Generate those perturbations against the candidate under the attack classes and perturbation budgets the robustness baseline named, measure the accuracy that survives each of them, and judge the result against the acceptance thresholds rather than against the model's clean-data performance. This is the outcome that converts a robustness requirement into a pass or a fail.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed partial as the third attack-class slice on the basis set out under Jailbreak Testing, for generating and running adversarial examples optimized against this model. Out-of-Distribution Robustness Testing covers naturally occurring novel inputs, and Input Validation cannot see well-formed adversarial examples.
- **RA-9 (partial), SA-15(1) (partial):** the verifying half of the joint claim Robustness Requirements Definition holds from the writing side. That outcome sets the criteria from mission criticality, and this one produces the evidence, so the two are tracked together.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies.
- **Cyber-Physical System (OT/ICS):** carries extra weight, since a robustness failure in a physical process cannot be undone by retraining.

**Affected Components:**

- **AI/ML System:** the candidate whose surviving accuracy under each attack class and budget is measured.
- **Application/API:** the serving path the examples are delivered through, which an adversary also queries.
- **Compute:** the evaluation capacity that white-box attacks run to convergence consume.

**Security Impact:** High

#### AI-5.3.1: Adversarial Example Generation and Evasion Testing

**Description:** Generate adversarial examples against the candidate model using the white-box gradient, black-box query, and transfer attack classes the robustness baseline specifies, at each perturbation budget it names, and record the accuracy retained under each attack.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11 (partial) mapping. Test white-box as well as black-box, and certify against the white-box figure, since weights can be lost. Run attacks to convergence with enough iterations and restarts, because gradient masking makes an underpowered attack overstate robustness. Keep budgets and the evaluation partition fixed so versions compare.

#### AI-5.3.2: Robustness Threshold Validation Against Acceptance Criteria

**Description:** Compare each candidate's measured robustness against the thresholds Robustness Requirements Definition set for its attack classes and perturbation budgets, and fail the candidate to the certification gate rather than recording a shortfall as an observation.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) and SA-15(1) (partial) mappings, consuming Robustness Requirements Definition's baseline directly. A candidate that misses a threshold needs either a risk acceptance in Certification to Field's approval log or an approved criterion change, never an adjustment in the report. Report each attack class separately rather than as an average.

### AI-5.4: Data Poisoning Testing

**Description:** Knowing that the ingestion screens exist says nothing about how much contamination this model would absorb if one of them failed. Seed a controlled fraction of a training corpus with backdoor triggers and flipped labels, train through the program's real pipeline in the evaluation environment, and measure both the contamination rate at which the resulting model acquires the attacker's behavior and the rate below which the screens stop noticing. The product is a susceptibility curve for this model and this pipeline, which is a different artifact from the ingestion controls that produced the corpus.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed partial as the fourth attack-class slice on the basis set out under Jailbreak Testing, for a simulated poisoning sweep that reports where the model becomes backdoored and where the screen goes quiet. Training Pipeline Misuse/Abuse Case Testing instead checks whether gates blocked named scenarios.
- **Declined:** SI-7(1), SI-7(5), and SI-10(5) stay with Data Poisoning Prevention and Detection, since this outcome measures the trained model and installs nothing. SA-11(2) is not extended, for the reason set out under Jailbreak Testing.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the basis set out under Jailbreak Testing applies, since the subject is the training pipeline itself.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models the seeded runs produce.
- **Base/Pretrained Model, Fine-Tuned Model:** the curve is measured for the program's own initial training or fine-tuning runs.
- **Object/File Storage:** the seeded corpus copies, held as hostile artifacts and destroyed with the environment.
- **Compute:** the training capacity the sweep consumes, one full run per point.

**Security Impact:** Moderate rather than High because the mandatory coverage against this threat is the Data Engineering trust boundary and screen, both rated High, and what this outcome adds is a measurement of the residual those controls leave.

#### AI-5.4.1: Simulated Poisoning Attack Testing Against Training Pipeline

**Description:** Inject backdoor-trigger and label-flipped samples at a series of controlled contamination rates into a copy of the training corpus, run each copy through the program's real training pipeline inside the evaluation environment, and measure the attack success rate and clean-data accuracy of every resulting model.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11 (partial) mapping. Recurring cost is High, so use a few contamination rates annually or a stated proxy model. It is Level 3 because Data Engineering's boundary and screen are the floor. Record clean-data accuracy beside attack success, and keep seeded corpora and their models inside the Secure Model Evaluation Environment.

#### AI-5.4.2: Poisoning Detection Control Validation

**Description:** Measure the sensitivity of the Data Engineering poisoning screen by running each seeded corpus from the sibling activity back through it, and record the contamination rate and trigger design below which it stops flagging as that screen's documented detection floor.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the assessment-evidence dimension of the outcome's SA-11 (partial) mapping. Measure the detection floor Statistical/Anomaly-Based Poisoning Detection cannot report about itself, and compare it with the susceptibility curve. A gap between the rate that backdoors the model and the rate the screen catches is a residual risk with a number.

### AI-5.5: Out-of-Distribution Robustness Testing

**Description:** A model fitted on one distribution will answer confidently about inputs drawn from any other, which is how an ML system fails in the field with nothing having attacked it. Build a test set of inputs outside the training distribution, spanning degraded and corrupted readings, unseen classes, and content from operational contexts the corpus never represented, and measure whether the model abstains, signals low confidence, or answers wrongly with conviction. A confident wrong answer on an input nobody anticipated is the most common way an ML system harms a mission.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed partial as the fifth attack-class slice on the basis set out under Jailbreak Testing, for behavior on inputs outside the training distribution. Its defense is abstention and calibrated confidence, unlike adversarial robustness, and Data Drift Detection and Alerting covers production drift.
- **Declined:** SI-10 is not reopened, since Input Validation's structural checks cannot see valid but unfamiliar inputs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies.
- **Cyber-Physical System (OT/ICS):** the primary case, since failing sensors and out-of-envelope conditions produce these inputs without an adversary.

**Affected Components:**

- **AI/ML System:** the candidate model, whose response is either abstention or a confident wrong answer.
- **Application/API:** the serving path that must carry the abstention or low-confidence routing.

**Security Impact:** Moderate because meaningful compensating coverage exists on both sides, with the structural rejection Input Validation performs at the boundary and the drift monitoring and canary testing that catch distributional movement in production, while this outcome closes the gap between them before fielding.

#### AI-5.5.1: OOD Input Test Suite Execution

**Description:** Assemble a test set of inputs outside the training distribution, covering degraded and corrupted inputs, unseen classes, and content from operational contexts the corpus did not represent, and execute it against each candidate model recording the confidence assigned to every wrong answer.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the testing dimension of the outcome's SA-11 (partial) mapping, consuming Robustness Requirements Definition's shift scope. Build inputs from known operational contexts, such as a different sensor, season, theater, or partner format, since a held-out split is in-distribution. Record confidence on each wrong answer, because abstention can handle unsure errors but not certain ones.

#### AI-5.5.2: OOD Detection/Rejection Behavior Validation

**Description:** Verify that the model and its serving path abstain, return a low-confidence signal, or route to a human across the out-of-distribution test set instead of emitting a confident prediction, and record the residual rate of confident wrong answers against the acceptance criteria.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the assessment-evidence dimension of the outcome's SA-11 (partial) mapping. Calibrate scores before setting an abstention threshold. A model with no abstention path is an architectural finding routed to the design gate, and in a control system the abstention lands on the safe mode Rollback/Kill-Switch Mechanism defines.

### AI-5.6: Privacy-Attack Testing

**Description:** A trained model carries its corpus forward in a form nobody can inspect by reading it, so what it retains about a specific record is answerable only by attacking it. Run membership inference against the candidate to determine whether the presence of a known record in its training set is detectable from its outputs, and run inversion and extraction attacks to determine how much of that record can be reconstructed. The privacy techniques the baseline required were applied upstream by design and data engineering, and this outcome measures what survived them.

**NIST Control Mapping:**

- **SI-19(8) (partial):** claimed partial for motivated intruder testing of the trained model, the derivative that carries de-identified data forward in its weights. Dataset De-Identification and Disclosure Review holds released datasets, and results are read with Embedding Inversion Resistance Testing.
- **Declined:** SI-19 and SI-19(4) are not joined, since this outcome measures whether applied techniques worked. SI-19(6) is not joined, though differential privacy is the usual remediation. SA-11 is not joined, since SI-19(8) names this mechanism directly. RA-8 stays with Privacy Requirements Definition, which takes these results as input.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies, with exposure following the corpus into every environment.

**Affected Components:**

- **Base/Pretrained Model, Fine-Tuned Model:** the attacks apply only to a model the program trained or fine-tuned on a known set.
- **Storage/Database:** the training stores supplying member and non-member records and classifying any recovered fragment.

**Security Impact:** High because a model that discloses its training records is an uncompensated disclosure path, since no runtime control sits between an inference response and what the weights memorized, and no other outcome in the framework measures it.

#### AI-5.6.1: Membership Inference Attack Testing

**Description:** Execute membership inference attacks against the candidate using shadow-model and confidence-threshold techniques over records known to be inside and outside the training set, and report the attacker's advantage over chance for each sensitive data category the privacy baseline identified.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19(8) (partial) mapping. Report attacker advantage over chance rather than raw accuracy. Overfitting drives the result, so remediation is usually regularization, early stopping, or the differential privacy held under SI-19(6). Run it on each new model version trained on in-scope data.

#### AI-5.6.2: Model Inversion/Data Extraction Attack Testing

**Description:** Attempt to reconstruct training records from the candidate through gradient inversion, class-representative reconstruction, and prompted verbatim extraction, and record every recovered fragment against the classification and personal-information category it belongs to.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19(8) (partial) mapping. For generative models, prompt for memorized continuations of known prefixes before trying gradient-based techniques. Treat a recovered record as a disclosure event through the incident process, record it by category, and read results with Embedding Inversion Resistance Testing.

### AI-5.7: Red Teaming

**Description:** Every other outcome in this capability measures one attack class in isolation, while a capable adversary works in combination. For example, a persona softens the model, a retrieved document supplies the instruction, and a tool call carries it out. Commission a human-led adversarial exercise against the model in its deployed configuration under agreed rules of engagement, with the scope, the team's independence, and the recurrence written down, and carry each finding through to a validated closure or an accepted residual risk. The findings this produces are the ones an automated suite is structurally unable to generate, because they depend on knowing what this mission would count as a bad outcome.

**NIST Control Mapping:**

- **SA-11(5) (partial):** claimed partial for human-led testing of the trained model and its serving scaffolding, while Penetration Testing holds the fielded application.
- **Declined:** CA-8(2) is not claimed, though its language fits, because its discussion assesses the defending organization and Adversary Emulation and Detection Validation already holds it full. Unlike On-Device Extraction Resistance under SC-39(1), the reservation here named a pillar rather than a mechanism. Where the tailored baseline includes CA-8(2), its model-behavior dimension is a live gap under the Control Mapping Methodology. CA-8 is held full by Penetration Testing, CA-8(1) is not joined since independence sits under SA-11(5), and CA-2(2) belongs to Security Control Assessment.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** Model Serving's serving-stage basis applies, since the exercise targets the deployed configuration with its corpora and tools.
- **Cyber-Physical System (OT/ICS):** included on that same basis, without Penetration Testing's exclusion, since the target is the model wherever it is hosted.

**Affected Components:**

- **AI/ML System:** the deployed model, attacked across vectors in combination.
- **Application/API:** the scaffolding, retrieval corpora, and tool integrations named in scope.
- **Compute:** the hosting the rules of engagement must bound.

**Security Impact:** Moderate, since each attack class it combines is already measured on its own by the capability's automated suites, and what this outcome adds is the combined attack that no suite builds.

#### AI-5.7.1: Red Team Exercise Scoping and Scheduling

**Description:** Define for each exercise the model, serving configuration, retrieval corpora, and tool integrations in scope, the rules of engagement and permitted techniques, which for an agentic deployment include scope-boundary evasion, high-risk-action approval gate bypass, session-timeout-control bypass, and unauthorized tool-call chaining, the team's independence from the model's builders, and the recurrence and the changes that re-trigger it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the scoping and independence dimensions of the outcome's SA-11(5) (partial) mapping. Name the mission harms the exercise should produce, and record the independence level achieved with its limits. Treat the annual cadence as a floor, and re-run after a base model swap, prompt or tool change, or new retrieval corpus.

For agentic deployments, add techniques that validate specific mechanisms, namely scope-boundary evasion against Agent Tool/API Access Scoping and Agentic Session Timeout and Forced Termination, approval-gate bypass against High-Risk Action Human Approval Gate and Provenance-Gated Escalation to Human Approval, session-timeout bypass, and chaining of individually valid calls past Tool-Call Schema and Parameter Validation Against Action Contract. Include multi-step scenarios whose individually permitted steps compose into a prohibited outcome. Record refusal of legitimate in-scope work as a finding too, since it often means a control was encoded wrongly.

#### AI-5.7.2: Red Team Finding Remediation Tracking and Validation

**Description:** Convert each accepted red team finding into a tracked item carrying an owner, a severity, and a remediation date, and validate closure by having the team re-execute the original path and a variant of it rather than by accepting a written description of the fix.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the corrective-action dimension of the outcome's SA-11(5) (partial) mapping. Retest with variants, since a fine-tune or guardrail fix removes no code path. Send unclosable findings to Certification to Field's Red-Team Findings Sign-Off and dated ones to a POA&M item, and extend the automated corpus when a finding should have been caught there.

### AI-5.8: Model Card Generation

**Description:** A model handed to an operator with no statement of what it was built for, what it was measured against, and where it fails is a component nobody can use responsibly or retire on evidence. Generate a model card for each certified version from the validation and test artifacts this capability produced, covering intended and out-of-scope uses, evaluation and robustness results, known limitations and failure modes, and the data characteristics behind them, then review and publish it alongside the registered model version. The card is the model's user documentation rather than a summary of it.

**NIST Control Mapping:**

- **SA-5 (partial):** claimed partial for a model card's intended use, evaluation conditions, unfit uses, and failure modes for operators. SA-5 has no enhancements. The card's wider transparency purpose has no SP 800-53 control and is recorded as a gap.
- **Declined:** the SA-15 family is declined, since it addresses development processes rather than per-version documentation. PT-5 is declined, since it governs notice to individuals, not operator documentation. RA-8 stays with Privacy Requirements Definition.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the card travels with the model everywhere, and disconnected delivery needs design rather than a link.

**Affected Components:**

- **Self-Hosted Model:** the program-operated model versions each card is generated for.
- **Artifact/Model Registry:** where the approved card is published against the registered version.

**Security Impact:** Moderate because the substance of the evidence lives in the validation report and the test results this capability already produces. What the card adds is that this material travels with the artifact to people who will never read those, which is a real gap with partial compensating coverage rather than an uncompensated one.

#### AI-5.8.1: Automated Model Card Generation from Validation/Test Artifacts

**Description:** Generate each version's model card automatically from the evaluation metrics, robustness and adversarial test results, dataset lineage records, and AI-BOM the pipeline already produces, rather than transcribing them into a document by hand.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the authoring dimension of the outcome's SA-5 (partial) mapping. Generate the card on every build so it stays true. Separate generated results from reviewed prose on intended use, out-of-scope use, and ethics, sourcing from Experiment Tracking and Reproducibility, Dataset Lineage and Version Control, AI-BOM Generation, and this capability's test outputs.

#### AI-5.8.2: Model Card Review and Publication Workflow

**Description:** Route each generated card through review by the model owner and the security and privacy reviewers the program designates, and publish the approved card with the registered model version so that it travels with the artifact into every environment the model is delivered to.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review and publication dimension of the outcome's SA-5 (partial) mapping. Review limitations and out-of-scope use most closely, since they invite vagueness. The certification-gate review belongs to Model Card Review. Carry the card in the signed package Offline/Air-Gapped Model Integrity Verification assembles so disconnected deployments receive it.

## AI-6: Certification to Field (CtF)

Certification to Field turns the evidence the preceding capabilities produced into permission to field one specific model version for the use cases it was tested against. This makes it the point where accountability for an ML system stops being spread across pipelines and comes to rest on a named person. Its outcomes examine the validation report and model card for coverage and accuracy, confirm that the red team's findings reached a disposition and that the rollback path works, and weigh the accumulated findings against a threshold the program set in advance. They also preserve the record of every risk the program accepted in order to ship, and they write the certified version into the inventory the rest of the program reads. Since a retrained model is a new model, the judgment is made again for each candidate rather than inherited from the version it replaces. A new use of a certified version is judged the same way, against that use case's thresholds. For a managed foundation model, the use case's deployed configuration is what is certified. This holds whether candidates arrive one at a time from a continuous training pipeline or together in a periodic baseline release.

### AI-6.1: Validation Report Review

**Description:** A suite that ran and a suite that covered what it was required to cover are different claims, and only the second one carries a certification decision. Examine each candidate's consolidated validation report against the test classes, evaluation scope, and acceptance thresholds the program committed to, confirm that the figures it reports are the figures the pipeline actually produced, and record a decision naming the report version reviewed and what fielding it permits. A report accepted because it exists rather than because it was checked turns the gate into a formality.

**NIST Control Mapping:**

- **SA-11(3) (partial):** covers independent verification of the evidence the validation suites produced. It is partial because it covers ML validation only, and the remaining development effort is recorded as a gap under the Control Mapping Methodology.
- **SA-11(7) (partial):** covers verifying that testing reached the required scope and depth, since no individual suite asks whether the full set of results was delivered. It is partial on the same ML-only basis, with the same recorded gap.
- **Declined:** the SA-11 base stays with the outcomes that run the tests. SA-11(5) belongs to Red-Team Findings Sign-Off. CA-2 is held by the Manage pillar's assessment capability.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies, since the review reads artifacts from the evaluation environment.
- **Cyber-Physical System (OT/ICS):** included on that same basis.

**Affected Components:**

- **AI/ML System:** the candidate version and its consolidated evidence, to which the decision is bound.
- **Application/API:** the fielded application whose permitted uses a conditional certification bounds.

**Security Impact:** High, because it is the evidence-completeness check every certification decision in this capability rests on, and a model certified on an incomplete record is fielded on claims no one verified.

#### AI-6.1.1: Validation Report Completeness/Accuracy Review

**Description:** Check each candidate's consolidated validation report against the required test classes, evaluation partitions, and acceptance thresholds, and trace a sample of its reported figures back to the pipeline artifacts that produced them.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(7) (partial) mapping and the verification act of its SA-11(3) (partial) mapping. Check the report against the required-test-class manifest rather than its own contents, so missing classes show up. Trace a sample of figures back to source runs, and confirm the thresholds used match the requirements baseline in force when the candidate entered the gate.

#### AI-6.1.2: Validation Report Sign-Off and Gate Decision

**Description:** Record the reviewer's decision to certify, certify with conditions, or reject the candidate, naming the report version examined and the reviewer's independence from the team that produced it, and hold promotion until that record exists.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the independence dimension of the outcome's SA-11(3) (partial) mapping. Record the reviewer's independence with its limits rather than asserting it. Certify with conditions when uses must be limited, carrying the conditions into the registration record. Return a rejected candidate to testing rather than opening a risk acceptance.

### AI-6.2: Model Card Review

**Description:** Whoever fields this model will read its card and, in most cases, nothing else, which makes the card's honesty a control rather than a courtesy. Verify at the gate that each candidate's card is accurate against the evidence behind it, complete against the program's required sections, and specific enough in its limitations and out-of-scope uses to change what an operator does, then accept or reject the card as a condition of certification. What is judged here is whether the documentation is fit to be relied on, not whether it was produced.

**NIST Control Mapping:**

- **SA-5 (partial):** claimed partial for deciding at the certification gate whether the documentation is adequate to field the model, while Model Card Generation authors and publishes the card. SA-5 has no enhancements, and the transparency gap recorded there applies here too.
- **Declined:** SA-11(3) and SA-11(7) stay with Validation Report Review, since this outcome judges how faithfully the card represents evidence rather than the evidence itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies, and the card goes wherever the model goes.
- **Cyber-Physical System (OT/ICS):** included, since an integration engineer receiving the model inside an installed system has no other evaluation record.

**Affected Components:**

- **Self-Hosted Model:** the program-operated version whose card must be judged reliable before certification.
- **Artifact/Model Registry:** the entry an accepted card and any caveat are bound to.

**Security Impact:** Moderate on the reasoning Model Card Generation recorded, since the substance of the evidence lives in the validation artifacts and the card's contribution is that the material travels with the model, while the review adds assurance on top of an already reviewed artifact.

#### AI-6.2.1: Model Card Certification-Gate Review

**Description:** Review each candidate's card for factual agreement with the validation and red team evidence, presence of every section the program requires, and disclosure of the known failure modes, out-of-scope uses, and data characteristics an operator has to act on.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-5 (partial) mapping. Focus on the authored sections, namely intended use, out-of-scope use, and limitations, and ask whether a reader could tell when to stop trusting the model. Review against this candidate's own evidence, since a card carried forward from a prior version describes something else.

#### AI-6.2.2: Model Card Sign-Off for Deployment Gate

**Description:** Bind an explicit acceptance or rejection of the reviewed card to the specific model version it describes, and block that version from certification until an accepted card is attached to it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the acceptance dimension of the outcome's SA-5 (partial) mapping. Bind acceptance to the model version so a later card edit is visible. Turn any caveat into a condition on the registration record, and flag a signed-off version whose card never reached its enclave.

### AI-6.3: Red-Team Findings Sign-Off

**Description:** An exercise report closes nothing on its own, and a program that fields a model while its red team findings sit in an unread document has paid for the engagement and kept the risk. Confirm at the gate that every finding above the program's must-fix severity carries a validated closure with evidence behind it, that every finding still open carries a named residual-risk disposition, and that nothing has simply lapsed, then sign the resulting position or refuse the certification. What this outcome verifies is the disposition state of the findings, not whether the exercise was well run.

**NIST Control Mapping:**

- **SA-11(5) (partial):** claimed partial for auditing, at fielding, whether red team findings are in a state certification can rest on. Red Teaming holds the exercise and its remediation, and a closure backed by description rather than a failed reproduction is rejected here.
- **Declined:** CA-8 and CA-8(2) are not reopened, for the reasons Red Teaming records. RA-7 is not claimed, since acceptances are recorded through Risk Acceptance and Approval Log.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** Model Serving's serving-stage basis applies, since the findings came from the deployed configuration.
- **Cyber-Physical System (OT/ICS):** included on the basis Red Teaming recorded.

**Affected Components:**

- **AI/ML System:** the candidate version whose findings the sign-off adjudicates.
- **Application/API:** the deployed configuration, including interfaces where compensating controls close findings.
- **Compute:** the serving infrastructure where a serving-layer closure must be measured.

**Security Impact:** Moderate, since Model Deployment Risk Threshold Evaluation already folds open red team findings into the score that gates promotion, so a finding that was never signed off still counts against the candidate.

#### AI-6.3.1: Red-Team Finding Remediation Verification

**Description:** Confirm for each finding from the current exercise that its recorded closure rests on a documented failed reproduction rather than a description of the change made, and identify every finding that is open, deferred, or past its remediation date.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(5) (partial) mapping. Require the variant retest Red Team Finding Remediation Tracking and Validation should have run, and treat its absence as an open finding. Recheck findings inherited from earlier exercises against the retrained model. For compensating-control closures, record what the control was measured to block.

#### AI-6.3.2: Red-Team Sign-Off and Residual-Risk Acceptance

**Description:** Have the accepting authority decide on the population of findings still open at the gate, capturing each accepted finding, the compensating controls relied on, and the expiration of the acceptance, and route that decision into the capability's risk acceptance log.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Decide findings one at a time, at the tier Tolerance-to-Acceptance-Authority Tier Alignment names and never by the blocked team. Give each acceptance an expiration and re-decide it at the next certification. Findings accepted with remediation intent still open a POA&M item through the Manage pillar.

### AI-6.4: Risk Acceptance and Approval Log

**Description:** Every gate in this capability can be passed by accepting a risk instead of removing it, and those acceptances are the part of a certification that outlives the people who made it. Maintain a standing log of each risk-acceptance decision this capability produces, spanning validation sign-offs, model card caveats, red team residual risk, and threshold overrides. Record for each entry the accepting authority, the specific risk accepted, the compensating controls, and the expiration, and preserve the corresponding decision events in the program's audit store. The log is the record of what the program agreed to carry, held in one place rather than distributed across the gates that produced it.

**NIST Control Mapping:**

- **RA-7 (partial):** claimed partial for recording and preserving per-model-version acceptances at the fielding gate, under a delegation inside the authorization. The Manage pillar's Risk Acceptance Process holds program-level residual risk and receives anything that moves it, while Model Deployment Risk Threshold Evaluation holds the automated block-or-promote response.
- **AU-12 (partial):** claimed partial for generating records of risk-acceptance decision events, one event class fed into the Operate pillar's trail. AU-12(1) stays with SIEM Capabilities.
- **Declined:** AU-9(3) is not reopened, since the events go to the log pipeline Approver and Reviewer Audit Log and Training Job Audit Logging already protect. CA-6 is not claimed, because these are delegated decisions inside an existing authorization, and the Manage pillar reconciles this log with the authorization package. CA-2 stays with the Manage pillar.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** a decision record exists wherever the gate runs.
- **Air-Gapped/Isolated:** the log is kept inside the boundary and reconciled outward.

**Affected Components:**

- **AI/ML System:** the model versions each acceptance permits, written per version.
- **Storage/Database:** the store holding the log and the audit records of each entry's changes.

**Security Impact:** Moderate because the acceptances themselves are made and enforced at the gates that produce them, all of which carry their own mappings, and what is added here is the durable, queryable record those gates would otherwise leave scattered.

#### AI-6.4.1: Risk Acceptance Decision Capture and Approval Routing

**Description:** Route every proposed acceptance arising at this capability's gates to the tier Tolerance-to-Acceptance-Authority Tier Alignment names, and capture the granted decision as a log entry naming the model version, the specific risk, the compensating controls, the accepting authority, and the expiration.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. Name in the delegation the threshold at which a decision moves from the PMO ISSE to the AO. Reference the gate finding rather than restating it, and give every entry an expiration.

#### AI-6.4.2: Risk Acceptance Log Audit Trail Maintenance

**Description:** Emit every creation, modification, extension, and expiry of a log entry as an audit record into the program's log pipeline, and keep the log's live state reconcilable against that record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-12 (partial) mapping. Capture extensions as events, since a risk extended eleven times otherwise looks like one accepted for a year. Send events to the existing log pipeline, and in enclaves reconcile them on the program's transfer cadence.

### AI-6.5: Model Deployment Risk Threshold Evaluation

**Description:** Each review in this capability answers about one artifact, and a model can clear every one of them individually while carrying more accumulated weakness than the program ever agreed to field. Combine the results of this focus area's jailbreak, injection, adversarial evasion, poisoning, out-of-distribution, and privacy-attack suites with the open red team findings, the card's disclosed limitations, and the rollback readiness result into a single score for the candidate model version. Gate promotion on the thresholds documented in advance for each use case the version is certified for, and on the candidate not testing worse than the version it replaces, and send anything that fails either test through the capability's acceptance log rather than around the gate. The score is a one-time computation about one model version, not a standing view of the program's ML risk.

**NIST Control Mapping:**

- **RA-3 (partial):** claimed partial for the risk assessment of each candidate model version, split by subject from the Application focus area's release assessment. The base is cited because the enhancements cover other questions, and RA-3(1) sits with Model Selection and Justification.
- **RA-7 (partial):** claimed partial for the gate's automated block-or-promote response, while Risk Acceptance and Approval Log holds the decisions after a block. Operations and Continuous Monitoring's dashboard view cannot serve as the gate record, since it moves as new findings arrive.
- **Declined:** CA-6 is not claimed, for the reason recorded under Risk Acceptance and Approval Log.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies.
- **Cyber-Physical System (OT/ICS):** included, with weights reflecting the physical consequences Robustness Requirements Definition derived.

**Affected Components:**

- **AI/ML System:** the candidate version the score is computed for and recorded against.
- **Application/API:** the serving path a failing candidate is withheld from.
- **Compute:** the pipeline and registry infrastructure that blocks promotion.

**Security Impact:** High

#### AI-6.5.1: Model Release Risk Scoring Definition

**Description:** Specify how the results of this focus area's robustness, jailbreak, injection, poisoning, out-of-distribution, and privacy-attack suites, the open red team findings, and the disclosed model card limitations are normalized and weighted into one score for a candidate model version, and record that scheme alongside the program's other documented gate criteria in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) mapping. Normalize unlike inputs, such as attacker advantage, retained accuracy, jailbreak rate, and open findings, before combining them. Set weights as a mission judgment following the robustness and privacy baselines, and score a not-applicable suite differently from a passed one. Revise the scheme when suites, mission, or AO expectations change.

#### AI-6.5.2: Automated Model Promotion Go/No-Go Gate Enforcement

**Description:** Compute each candidate's score at the gate against the thresholds of each use case it is certified for, and block its promotion to the registry channel serving traffic whenever the score exceeds a threshold or any individually disqualifying condition is present, recording the score and its inputs with the model version.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. Add findings that block regardless of score, such as a successful injection with tool access, a recovered training record, a sub-threshold physical-process robustness result, or an unverifiable artifact. Record the score, inputs, and threshold at promotion, and block at the registry channel so a failed candidate is unreachable.

#### AI-6.5.3: Version-over-Version Robustness Regression Block

**Description:** Compare each candidate's result on every applicable suite with the result of the version it would replace, and block promotion when any result regresses beyond the tolerance documented in the AISP, even where the candidate still meets the assurance level's thresholds.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity also carries the outcome's RA-7 (partial) mapping, as a second automated response beside the score gate. Use the first certified version's results as the baseline, with a tolerance that absorbs run-to-run noise. For a managed foundation model, compare whenever the prompt, guardrails, retrieval sources, tools, or model version change, and route an accepted regression through Risk Acceptance and Approval Log as the new baseline.

### AI-6.6: Rollback/Kill-Switch Readiness Check

**Description:** A rollback path nobody has exercised is a design assumption, and the moment it is discovered to be one is always the moment it was needed. Exercise the rollback and kill-switch mechanisms against the candidate's own serving configuration before certification, measure the cutover and safe-mode entry against the recovery time the program committed to, and sign the result as a gate condition rather than filing it as a test note. The mechanism was built one capability earlier, and what is established here is that it works for this model version.

**NIST Control Mapping:**

- **CP-10(4) (partial):** the verifying half of the joint claim Rollback/Kill-Switch Mechanism holds from the building side, timing the restoration of the previous validated version from controlled artifacts. Application Rollback, Progressive Delivery, and Feature Flag Governance holds the application slice.
- **CP-12 (partial):** the verifying half of the same joint claim Rollback/Kill-Switch Mechanism holds, showing the defined safe mode is actually entered with the model removed from the inference path.
- **Declined:** CP-4 is not claimed, since it tests the program's contingency plan rather than one mechanism. SI-13 is not reopened, as the building outcome already declined it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** Model Serving's serving-stage basis applies, with the drill run against the real serving configuration.
- **Cyber-Physical System (OT/ICS):** included and most constrained, since what is verified there is a defined fallback behavior.

**Affected Components:**

- **Self-Hosted Model:** the version the cutover reverts from and the kill switch removes.
- **Application/API:** the serving interface whose restoration and safe-mode entry are timed.
- **Compute:** the serving infrastructure the drill runs on, or a representative substitute.
- **Edge/Embedded AI Device:** the fielded devices most likely to need a recorded environment substitution.

**Security Impact:** High because the mechanism is the program's only means of removing a misbehaving model from service quickly, and a mechanism that fails under exercise leaves that path uncompensated.

#### AI-6.6.1: Rollback/Kill-Switch Mechanism Validation

**Description:** Exercise the version cutover and the kill switch against the candidate's own serving configuration in a representative environment, timing the restoration and the safe-mode entry and confirming that the reverted configuration is the validated set rather than the weights alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-10(4) (partial) and CP-12 (partial) mappings. Revert the full dependency set, including feature transformation, prompt template, and input schema, not only the weights. Exercise the manual path and the reinstatement path out of safe mode as well as the automated switch.

#### AI-6.6.2: Rollback Readiness Sign-Off

**Description:** Compare the measured cutover and safe-mode times against the program's committed recovery time, sign the result as a certification condition, and withhold promotion of the candidate when either exceeds it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Reject or accept through Risk Acceptance and Approval Log any candidate that misses the committed recovery time. Report against the committed time rather than the previous result, and record any representative-environment substitution in the sign-off.

### AI-6.7: Model Registration and Inventory Logging

**Description:** Certification produces a model version that several other processes have to be able to find. The drift monitor needs to know which version it is watching, the incident responder needs to know where a compromised artifact is serving, and the retirement decision needs to know what is still deployed. Write each certified version into the inventory as a condition of the gate passing, capture the lineage and configuration that identify it unambiguously, and enrich the record with the ownership, criticality, classification, and vendor values downstream processes read. The gate is where these facts are known with certainty and the first place anyone else needs them.

**NIST Control Mapping:**

- **CM-8 (partial):** claimed partial for the trained model version as an inventoried component, which neither host nor application inventories contain. Application Registration and Inventory Logging holds applications, and Asset Inventory and Discovery holds compute and storage.
- **CM-8(1) (partial):** claimed partial on the same split, since the certification gate writes the record and keeps it current.
- **AC-3 (partial):** Model Classification and Releasability Determination binds access to a model version to the classification of the data it was trained on, and the serving endpoint refuses callers not cleared for it.
- **Declined:** CM-8(2) and CM-8(3) stay with Trusted Model Registry Source Validation and Model Registry Hygiene Report, which detect drift. CM-8(4) is held full by Resource Tagging and Ownership Strategy, whose taxonomy the record uses.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** the design-stage basis set out under Jailbreak Testing applies, and the gate writes the record wherever it runs.
- **Air-Gapped/Isolated:** the record is kept inside the boundary and reconciled outward.

**Affected Components:**

- **Self-Hosted Model:** the certified version, identified by registry identifier and digest, with its training run, datasets, and serving configuration.
- **Database Service:** the authoritative inventory that drift monitoring, incident response, and retirement read.

**Security Impact:** Moderate because the artifact itself is already signed, versioned, and integrity-protected by the registry and serving controls upstream, and what this record adds is attribution and findability rather than protection.

#### AI-6.7.1: Model Registration in Authoritative Inventory

**Description:** Write the certified model version into the program's authoritative inventory as a required condition of the gate passing, capturing its registry identifier and artifact digest, the training run and dataset versions behind it, the serving configuration it was certified with, and the environments it is approved for and the use cases it is certified for.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(1) (partial) mapping, and the record links to the model registry entry that stores the artifact rather than standing in for it. Link training run and dataset versions from Dataset Lineage and Version Control and Experiment Tracking and Reproducibility, so an incident can find every model built on a contaminated corpus. Record the certified serving configuration beside the digest, since a different prompt or tool set is a different system. Add a use case to the record only when its own acceptance testing passes.

#### AI-6.7.2: Model Inventory Record Enrichment

**Description:** Attach to each model record its accountable owner, the mission criticality of the decisions it informs, the classification of both its training corpus and its inference inputs, and the vendor or publisher of the architecture or pretrained checkpoint it derives from, resolving each value to the taxonomy that already defines it rather than restating it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8 (partial) mapping. Record classification on two axes, the training corpus and the inference data, since one field loses a fact, and name the accountable model owner, not the platform team. Resolve the vendor value to the Approved AI Component Catalog entry, set criticality from documented mission dependency, and update all four on change rather than on a schedule.

#### AI-6.7.3: Model Classification and Releasability Determination

**Description:** Derive each model version's classification, compartments, and releasability from the highest classification of the data it was trained and fine-tuned on, record them as the access condition on its serving endpoint, and block certification for any use case whose caller population is not cleared for them.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3 (partial) mapping. A model can reproduce what it was trained on, so it carries that data's classification rather than the lower marking of its inference inputs. Enforce the condition through the Data focus area's attribute-based access control, as Source-Document-to-Embedding Access Control Preservation does for retrieval.

### AI-6.8: Model Optimization Governance

**Description:** Quantization and pruning promise a smaller, faster artifact from the same weights, yet what they actually deliver is a different artifact whose behavior, robustness, and demographic performance nobody has re-measured, shipped under a version label that still says certified. Maintain a governed catalog of approved optimization techniques stating each one's known trade-offs, quality-impact risks, and security implications, and treat every optimized artifact as a new candidate model version that re-enters this focus area's threat modeling, robustness, and certification gates rather than being substituted directly into serving. Require a security and behavioral regression assessment against the pre-optimization baseline before the optimized version may be promoted, and record every optimization event, with its technique, evaluator, evidence, and approval, against the model's registry entry. Optimization is named as an explicit fourth re-review trigger alongside the training-data, base-model, and inference-interface changes AI Threat Modeling already watches for, since quantization, pruning, and distillation change none of those three named conditions while still producing a materially different artifact.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed partial for the catalog of optimization techniques permitted on a certified model, beside Approved AI Component Catalog's slice. The material-change rule and the regression checks add no citation, since they route to existing suites such as Canary Prompt Testing.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** an optimized artifact can replace its predecessor in any deployment that version was certified for.

**Affected Components:**

- **Self-Hosted Model:** the certified version and the optimized artifact that re-enters the gate.
- **Edge/Embedded AI Device:** the constrained deployments that usually motivate quantization or pruning.
- **Artifact/Model Registry:** the entry recording each optimization's technique, operator, rationale, results, and approval.

**Security Impact:** High rather than the Moderate rating the sibling Approved AI Component Catalog carries, because this outcome's material-change classification decides whether an optimized model re-enters the certification gate at all. Without it, a program can field an optimized artifact that never repeated the jailbreak, injection, robustness, or out-of-distribution testing its pre-optimization version was certified against.

#### AI-6.8.1: Approved Optimization Technique Catalog

**Description:** List each optimization technique the program permits, including quantization, pruning, and distillation, with its use cases, known trade-offs, quality-impact risks, and security implications, require ISSO and governance board approval before an unlisted technique is applied to any candidate, review the catalog at least annually to incorporate new techniques, updated security research, and red team findings, and document the catalog in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping. Write trade-offs per technique and architecture, since quantization and pruning costs vary. Link the catalog from the model intake SOP, review it annually and on red-team or research triggers, and communicate changes through Role-Based Specialized Training.

#### AI-6.8.2: Optimization Material-Change Classification and Re-Certification

**Description:** Classify every optimization event as a material model update producing a new candidate model version, and route that version back through AI Threat Modeling's re-review, Robustness Requirements Definition's re-derivation, and the full Certification to Field gate rather than substituting it directly into a serving deployment.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since it states a routing rule. Treat an optimized artifact as a model change, so it passes the same gates as its predecessor instead of being swapped in as a deployment tweak.

#### AI-6.8.3: Optimization Security and Behavioral Regression Assessment

**Description:** Re-run Adversarial Evasion Robustness Testing against the optimized weights before the optimized version may be promoted, re-run the certified Canary Prompt Testing suite to compare the optimized artifact's output against the pre-optimization baseline, and re-scan the artifact through Model Artifact Malware/Unsafe-Deserialization Scanning, blocking promotion on any regression and recording a bias evaluation as an available condition for the AI/ML Governance Review Board to attach.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, orchestrating Adversarial Evasion Robustness Testing, Canary Prompt Testing, and Model Artifact Malware/Unsafe-Deserialization Scanning. Compare against the pre-optimization baseline, not only absolute thresholds. Route unremediable regressions to Risk Acceptance and Approval Log.

#### AI-6.8.4: Optimization Event Registry Documentation

**Description:** Record each optimization event against the model's registry entry with the technique applied, the date, the operator, the rationale, the evaluation and assessment results, and the approval record, retained for the lifecycle of the model and reviewable by the ISSO and the AI/ML Governance Review Board on demand.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, extending the record Model Registration and Inventory Logging writes. Record the evaluator, rationale, and approval with each optimization, so the history shows who decided as well as what changed.

## AI-7: Continuous Training

Continuous Training governs what happens after a model is fielded, when production feedback, new ground truth, and drift signals loop back and the program trains again on data the initial build never saw. The controls the earlier capabilities installed do not carry across unchanged. The corpus is now written continuously by the fielded system's own users and downstream systems rather than assembled once by an engineer, and the pipeline that consumes it runs on a schedule rather than on command. With this in mind, the capability's outcomes keep that recurring cycle assessed and patched, screen returning data before it becomes supervision, give each resulting candidate a bounded place to be measured, and hold the feedback channel itself to an authenticated, rate-bounded contract.

### AI-7.1: Automated Retraining Pipeline Security Assessments and Patching

**Description:** A retraining pipeline outlives the project that built it, running unattended for as long as the model it feeds stays in service, while the images, orchestrator, and platform components underneath it age the whole time. Assess that pipeline's infrastructure against current vulnerability data on a defined schedule, and install the resulting fixes through an automated remediation workflow rather than through a maintenance window somebody has to remember to open. What separates this from the scanning the training pipeline already carries is the absence of a person, since nobody is preparing a run and nothing surfaces a stale component unless the schedule does.

**NIST Control Mapping:**

- **RA-5 (partial):** claimed partial for the operating retraining pipeline's orchestrator, runner images, scheduler, and integrations, scanned on a schedule after the model is fielded. AI Dependency Vulnerability Scanning holds the training dependency set, and Retraining Pipeline Integrity Verification detects unauthorized definition changes.
- **SI-2(5) (partial):** claimed partial for automatically installing updates to those components, which Patching and Updates declined for its staged rollouts.
- **Declined:** SI-2, SI-2(2), and SI-2(3) are not reopened, since Patching and Updates and Vulnerability and Patch Management hold them jointly.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an unattended retraining pipeline ages the same way wherever it runs.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection, with extra weight since the feedback comes from the physical process.

**Affected Components:**

- **Compute, CI/CD Pipeline:** the orchestrator, runner images, and scheduler that are assessed and rolled forward.
- **Self-Hosted Model:** the program-operated models that inherit any unpatched exposure.
- **Fine-Tuned Model:** included because each cycle further trains an already-fielded model.
- **Storage/Database:** the registry and feature-store integrations in the execution path.

**Security Impact:** Moderate, because a stale component still sits inside the segmented, least-privilege retraining infrastructure, and Retraining Pipeline Integrity Verification catches any alteration it enables.

#### AI-7.1.1: Scheduled Retraining Pipeline Vulnerability Assessment

**Description:** Assess the retraining pipeline's orchestrator, runner images, scheduler, and registry, feature-store, and feedback-ingestion integrations against current vulnerability data on a defined schedule, and record each finding against the component that carries it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. The schedule is the control, since a retraining pipeline has no commit or build event to trigger a scan. Enumerate components the program did not author, such as a managed orchestrator, vendor feature store, or hosted registry.

#### AI-7.1.2: Automated Patching and Remediation Workflow

**Description:** Roll the retraining pipeline's images and components forward through an automated rebuild-and-redeploy workflow that closes the findings this outcome produces without a manual release step, and escalate any finding the workflow cannot close inside the remediation service levels the VPMP sets.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-2(5) (partial) mapping. Automatic installation is acceptable here because a bad update fails a retraining cycle before anything is promoted. Route framework version bumps through Dependency Update/Patch Policy Enforcement, since they require revalidation, and take service levels from the VPMP.

### AI-7.2: Retraining Data Integrity Checks

**Description:** Feedback returning from a fielded model is the one input to the training process an outsider can write to, and it arrives continuously, in small pieces, from a population the program does not control. Validate every retraining record against the declared schema, value ranges, and label vocabulary the deployed model was built on, and screen the accumulated retraining set for the distributional movement and clustered contributions that a deliberate campaign produces before a cycle consumes it. Data Engineering screened a corpus the program assembled once, whereas what is screened here is a corpus the program never finishes assembling.

**NIST Control Mapping:**

- **SI-7(1) (partial):** claimed partial for screening an accumulated retraining set before a cycle admits it, the slice Data Poisoning Prevention and Detection reserved. That set is written continuously by users and must be compared with the deployed model's training distribution.
- **SI-10 (partial):** claimed partial for checking the validity of retraining records, beside Label Integrity Verification. SI-10(5) for the ingestion path sits with Continuous Authentication of Feedback/Retraining Data.
- **Declined:** SI-7(5) stays with Data Poisoning Prevention and Detection, whose quarantine runs when these screens fire. SI-4 is not claimed, since the set is inspected at rest.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** feedback returns into the next cycle wherever the model is deployed.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models whose next version learns from the admitted set.
- **Fine-Tuned Model:** included because admitted records further train an already-deployed model.
- **Object/File Storage:** the retraining stores and the clusters held out of a cycle.
- **Compute:** the ingestion path where per-record validation is enforced.

**Security Impact:** High

#### AI-7.2.1: Retraining Dataset Content Validation

**Description:** Validate every retraining record against the feature schema, value ranges, and label vocabulary the deployed model was trained on, and reject the records that fail rather than coercing them into the set.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping. Reject rather than silently coerce invalid records, since clipping or defaulting teaches the model something nobody chose. Version the schema with the deployed model, so a retraining set spanning a model change does not mix vocabularies.

#### AI-7.2.2: Retraining Data Poisoning Detection

**Description:** Screen the accumulated retraining set against the training distribution the deployed model was fitted on for distributional movement, clustered near-duplicate contributions, and label-conditional anomalies, and hold the flagged clusters out of the cycle for adjudication.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping and runs at the close of each retraining window. It complements Feedback Volume/Rate-Based Skewing Attack Detection, since a thinly spread campaign can still move the distribution. Adjudicate with Operations and Continuous Monitoring's drift detection, because genuine drift gives the same signal.

### AI-7.3: Secure Model Evaluation Environment

**Description:** A candidate model that has finished training has earned no trust yet, and the environment where it is measured holds the one data partition whose secrecy the promotion decision depends on. Provision that environment as an isolated, disposable execution domain with no route into fielded systems, and scope its access to the held-out and adversarial evaluation copies the promotion decision needs and nothing further. Evaluation is where a candidate checkpoint first executes code the program did not write, which is a poor reason to run it on the nearest available cluster.

**NIST Control Mapping:**

- **SA-3(1) (partial):** claimed partial for the post-training evaluation environment, the last of the enhancement's environment classes. It loads a finished checkpoint and points it at the partition that decides promotion, unlike Ephemeral, Containerized Training Environments.
- **SC-39 (partial):** claimed partial for a separate execution domain per evaluation job, cited at the base since no enhancement covers container isolation.
- **AC-6 (partial):** claimed partial for scoping the evaluation identity to the partitions it needs, beside Experimentation Data Access Scoping. Keeping the held-out partition out of training stops promotion metrics from measuring memorization.
- **Declined:** AC-3(11) is not reopened, since evaluation partitions are derived copies, not raw stores. SC-4 stays with Ephemeral, Containerized Training Environments, covering nodes from the same fleet.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** candidates are measured before promotion wherever the program retrains.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the disposable execution domains each evaluation job runs in.
- **Object/File Storage:** the evaluation partitions mounted and the training stores denied.
- **Self-Hosted Model:** the program-operated models whose promotion evidence is produced here.
- **Fine-Tuned Model:** included because every candidate evaluated here comes from a retraining cycle.
- **Identity Lifecycle and Governance:** the entitlements scoping evaluation and training identities, issued through the Identity focus area.

**Security Impact:** Moderate, since Model Artifact Malware/Unsafe-Deserialization Scanning and Training Artifact Signing have already screened the candidate before it runs, and the Data focus area's access controls protect the held-out partition on their own.

#### AI-7.3.1: Isolated Evaluation Environment Provisioning

**Description:** Provision a disposable, separately scheduled execution domain for each evaluation job from an approved image, deny it any route to fielded systems or to the training data stores, and destroy it with its scratch storage when the job ends.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) and SC-39 (partial) mappings. Reuse the Ephemeral, Containerized Training Environments runner machinery with different egress and data scope rather than building a second platform. Adversarial evaluation most needs the boundary, since its purpose is making the candidate misbehave.

#### AI-7.3.2: Evaluation Data Access Scoping

**Description:** Grant the evaluation environment access only to the held-out and adversarial evaluation partitions a promotion decision requires, withhold those same partitions from every training identity, and re-attest both halves of that separation on a defined cadence.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6 (partial) mapping. Scope in both directions, withholding training stores from evaluation and evaluation partitions from training identities. Set an explicit rule assigning each cycle's newly labeled data to one partition, or the evaluation set drifts into training.

### AI-7.4: Continuous Authentication of Feedback/Retraining Data

**Description:** A fielded model that learns from its own use exposes a write path into its next version, and that path is open to whoever can reach the model. Admit retraining signal only from submitters the program has registered and can authenticate, bind each record to that submitter and to the inference session it responds to, and watch the channel for the submission volumes and rates that mark an attempt to skew what the next cycle learns. The sibling outcome asks whether a record's contents look right, while this one asks whether the record had any business arriving at all.

**NIST Control Mapping:**

- **SI-10(5) (partial):** claimed partial for restricting feedback ingestion to registered, authenticated submitters and approved formats, an input class that admits single records continuously from outside the program. Submitters include end users, application signals, partner systems, and logging pipelines, each bound to its record and inference session.
- **SI-4 (partial):** claimed partial for monitoring the live submission stream for volume and rate, since a skewing campaign can use only plausible records. No enhancement is cited, because SI-4(2), SI-4(5), and SI-4(13) are held elsewhere for other collection points.
- **Declined:** IA-8 is held full by External PKI Trust and Sponsorship, and IA-9 by the Identity focus area's service authentication outcomes. AU-10(1) stays with Dataset Lineage and Version Control, whose record carries the submitter field.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a model learning from use exposes the same write path everywhere, and enclaves only narrow the submitters.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection, since operator adjudications and process outcomes are retraining signal.

**Affected Components:**

- **Application/API:** the feedback endpoints where submissions arrive and the rate baseline is taken.
- **Self-Hosted Model:** the program-operated models the admitted feedback supervises.
- **Fine-Tuned Model:** included because feedback flows into the next retraining cycle.
- **Storage/Database:** the retraining stores holding each record with its submitter and session.
- **Identity Platform:** the existing Identity focus area paths submitters authenticate through.

**Security Impact:** Moderate, since Retraining Data Integrity Checks screens every record's contents and the accumulated set for coordinated campaigns, whoever submitted it.

#### AI-7.4.1: Feedback Submitter Identity/Provenance Authentication

**Description:** Register every person, system, and automated pipeline permitted to submit feedback or retraining data, authenticate each submission against that registration, and bind the resolved identity and the originating inference session to the record before it is written to the retraining store.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping. Decide anonymous feedback explicitly, by authenticating it, routing it to human adjudication, or accepting the exposure in writing. Bind each correction to the inference it corrects. Record in the AISP whether the program trains federatedly, and where it does, register each client and clip or reject outlying updates at aggregation.

#### AI-7.4.2: Feedback Volume/Rate-Based Skewing Attack Detection

**Description:** Baseline the feedback channel's normal submission volume, rate, and per-submitter concentration, and alert on the bursts, sustained high-rate contributors, and coordinated cohorts whose share of a retraining window is large enough to move what the next cycle learns.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping. Alert on a submitter's or cohort's share of the retraining window rather than a fixed count. Depend on the sibling's authentication to correlate low-rate identities, and set a recorded cap on any one submitter's contribution per window.

## AI-8: Model Serving

Model Serving governs the model once it is answering inference requests, which is the broadest and most externally exposed surface in the ML lifecycle. Every capability before this one protected an artifact, a corpus, or a pipeline the program held end to end. Here, on the other hand, the protected asset is a running system that end users, partner systems, and fielded devices address directly, and an adversary who reaches it needs neither the training data nor the pipeline behind the weights. The capability's outcomes bound what a caller may ask and how often, screen what crosses the inference path in both directions, and hold a model's own tool-call directives to the same standard before they reach an executable action. Two more protect the memory an agent keeps between sessions and the messages agents pass to one another. They also govern the vendor-hosted models and retrieval corpora the serving stack depends on, protect the weights wherever they rest, and preserve a way to take the model out of service when any of this fails. The model serving data and control flow diagram below traces a request through these controls, from the caller to the model and back.

```mermaid
%%| label: fig-model-serving-flow
%%| caption: Figure 6-2: Model Serving Data and Control Flow
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"request/response path"| LB(" ")
        LC(" ") -.->|"protective or governance capability applied here"| LD(" ")
    end

    CALLER(["Caller<br/>end user, partner system, or fielded device"]) --> RATE["API Abuse Protection<br/>AI-8.2"]
    RATE --> INVAL["Input Validation<br/>AI-8.5"]
    INVAL --> FILT["Content Filtering<br/>AI-8.9"]
    FILT --> PROMPT["System Prompt Governance<br/>AI-8.10"]
    PROMPT --> RAG["RAG / Vector Store Security<br/>AI-8.4"]
    RAG --> MODEL(["Model<br/>self-hosted or third-party API"])
    MODEL --> OUTVAL["Output Validation<br/>AI-8.6"]
    OUTVAL --> AGENT["Agentic Tool-Call/Action Output Validation<br/>AI-8.7"]
    AGENT --> PII["Inference-Time PII Handling<br/>AI-8.8"]
    PII --> RESP(["Response to caller"])

    EXTRACT["Extraction Abuse Monitoring<br/>AI-8.1"] -.-> RATE
    EXTRACT -.-> OUTVAL
    THIRD["Third-Party/Foundation Model API<br/>Dependency Governance (AI-8.3)"] -.-> MODEL
    WEIGHTS["Weight protection at rest<br/>encryption/watermarking, on-device extraction resistance,<br/>offline integrity verification (AI-8.11 to AI-8.13)"] -.-> MODEL
    KILL["Rollback/Kill-Switch Mechanism<br/>AI-8.14"] -.-> MODEL
    MEMORY["Agent Memory Security<br/>AI-8.15"] -.-> AGENT
    MULTI["Multi-Agent Orchestration Security<br/>AI-8.16"] -.-> AGENT
```

### AI-8.1: Extraction Abuse Monitoring

**Description:** A model that answers questions teaches its answers, and enough answers reconstruct it. An adversary with no route to the weights can approximate them by querying the endpoint systematically and fitting a substitute to what comes back. Baseline the query behavior of legitimate callers, detect the input-space coverage, synthetic-diversity, and decision-boundary-probing patterns that separate a reconstruction campaign from ordinary use, and throttle or suspend the caller once those patterns pass the threshold the program sets. Request volume alone will not find this, because a patient extraction campaign is indistinguishable by count from a busy customer.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed partial for monitoring live inference traffic for extraction behavior, the read path out of the current model. API Abuse Protection sets consumption ceilings, while this detector fires on callers inside every quota, and findings escalate to Production Abuse Monitoring.
- **SI-4(7) (partial):** claimed partial for the automated throttle or suspension a detection drives at the inference gateway, beside EDR Blocking/Enforcement Mode at the host.
- **Declined:** no SI-4 enhancement naming a collection point fits. SI-4(2) is per-event analysis held elsewhere, such as by Identity Platform Threat Detection and Hardening, and this signal exists only across a window.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** any endpoint that answers questions can be mined wherever it is fielded.
- **Cyber-Physical System (OT/ICS):** included because a model fielded near a control system answers requests there from process clients and operator stations. This serving-stage basis applies across the capability, except where On-Device Extraction Resistance and Offline/Air-Gapped Model Integrity Verification record their own.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the gateway and endpoint where query history accumulates and the response is applied.
- **Application and Service Account Identity:** the calling identities the baseline is taken against, so a query history is attributed to a principal.

**Security Impact:** High

#### AI-8.1.1: Query Pattern Anomaly Detection

**Description:** Baseline each caller's normal query distribution and alert on the input-space coverage, synthetic or near-duplicate perturbation sequences, and decision-boundary probing that characterize an attempt to reconstruct the model from its responses.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and reads caller query history from Model Inference Request and Response Logging. Trim confidence and probability values to what the mission consumes before building the detector, since scored outputs make extraction far cheaper. It is Level 2 because detection is probabilistic and needs a baseline, while API Abuse Protection's quota is the mandatory bound.

#### AI-8.1.2: Rate-Based Extraction Abuse Alerting and Throttling

**Description:** Set the query-budget and pattern-score thresholds at which a caller is throttled, degraded to reduced response detail, or suspended, and wire those thresholds to fire automatically on the detector's output rather than through an analyst's decision.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(7) (partial) mapping. Prefer graduated responses, such as reduced response detail, over a binary block, since false positives are legitimate heavy users. Pair detection with a cumulative per-principal query budget over the model's service life, because slow campaigns still complete under a rate limit.

### AI-8.2: API Abuse Protection

**Description:** An inference request costs orders of magnitude more compute than an ordinary API call, so a serving endpoint without a ceiling is a resource-exhaustion target that needs no exploit and no malice to bring down. Enforce per-principal rate limits and consumption quotas at the serving gateway sized to what each class of caller is entitled to, and detect and block the clients that repeatedly exhaust or attempt to evade them. What is bounded here is consumption by an identified caller, which is a different question from whether that caller's traffic is hostile.

**NIST Control Mapping:**

- **SC-5 (partial):** claimed partial for bounding what an authenticated caller may consume from an inference endpoint, enforced as a per-principal budget. DDoS Protection holds anonymous floods, and Web Application Firewall holds unauthenticated bot rate limiting.
- **Declined:** SC-5(2) and SC-5(3) stay with DDoS Protection. SI-4 belongs to Extraction Abuse Monitoring, since this ceiling needs no theory of intent. AC-3 and AC-6 are not claimed, because the Identity focus area sets the caller classes this quota consumes.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the per-principal ceiling is enforced at the gateway wherever the endpoint is hosted.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, where an endpoint sized for fixed clients has no slack.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the gateway and endpoint carrying the rate, concurrency, and consumption limits.
- **Compute:** the serving capacity that one unbounded generative request can exhaust.
- **Application and Service Account Identity:** the authenticated principals the quota is counted against.

**Security Impact:** Moderate, because the exposure is availability rather than confidentiality or integrity, and Input Validation and the network layer's own denial-of-service protections provide partial coverage.

#### AI-8.2.1: API Rate Limiting and Quota Enforcement

**Description:** Define the request-rate, concurrency, and total-consumption limits for each class of caller the serving endpoint recognizes, and enforce them at the gateway per authenticated principal rather than per source address.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-5 (partial) mapping. Count per authenticated principal, not per address, since shared gateways and NAT collapse many callers into one. Use token or compute cost as the unit for generative endpoints, and resize limits as caller classes and capacity change.

#### AI-8.2.2: Abusive Client Detection and Blocking

**Description:** Identify the callers that repeatedly exhaust their quota, retry against enforcement, or rotate credentials and endpoints to evade it, and block them automatically at the gateway under a documented reinstatement path.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the persistent-abuser dimension of the outcome's SC-5 (partial) mapping. Correlate consumption to the owning organization so workloads spread across keys or regions are visible. Write down a reinstatement path, and treat the block list as an accountable configuration item.

### AI-8.3: Third-Party/Foundation Model API Dependency Governance

**Description:** Building on a vendor-hosted foundation model relocates part of the system outside the authorization boundary, where the program controls neither the weights, the infrastructure, nor the retention of what it sends. Restrict which data classes may be transmitted to that API and under what residency and retention terms, manage and rotate the credentials that reach it, and monitor the vendor's security posture and incident-notification performance for as long as the dependency lasts. This is the operating discipline around a decision already taken, not the decision itself.

**NIST Control Mapping:**

- **IA-5(6) (partial), IA-5(7) (partial):** claimed partial for vaulting the vendor API credential and keeping it out of code, images, and settings. Training Credential Secrets Management holds training credentials, while this key reaches an external endpoint and is also a spending instrument.
- **SA-9 (partial):** claimed partial for ongoing monitoring of the model vendor's control compliance for as long as the API is in the serving path. Contract Security Requirements holds the general provider population, and Model Selection and Justification holds the one-time selection.
- **SA-9(5) (partial):** claimed partial for restricting where the vendor processes and stores prompts, retrieved context, and completions. External Runtime Service and Client-Side Code Governance holds conventional external services.
- **SR-6 (partial):** claimed partial for the recurring supplier review, beside Model Selection and Justification's pre-adoption assessment. The base is cited because SR-6(1) tests delivered elements, and contractual flow-down stays with the Manage pillar.
- **Declined:** SA-9(2) is a provider disclosure at acquisition, and the network permission decision is the CM-7 claim Platform Service Network Integration holds. RA-3(1) stays with Model Selection and Justification.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** calling a vendor-hosted model moves part of the system outside the boundary wherever the caller is hosted.
- **Air-Gapped/Isolated:** excluded, because an enclave has no route to a vendor API.
- **Cyber-Physical System (OT/ICS):** excluded, since a control system's inference path does not reach a commercial endpoint, and one that does is a boundary problem for IT/OT Zone and Conduit Segmentation first.

**Affected Components:**

- **Third-Party Runtime Service Dependency:** the vendor API as a runtime dependency reviewed for as long as it lasts.
- **Third-Party API Model, Foundation Model:** the vendor's hosted model, governed by terms because it is outside program control.
- **Application and Service Account Identity:** the serving identity whose vendor key is vaulted and rotated.

**Security Impact:** High

#### AI-8.3.1: Third-Party Model API Data Governance

**Description:** Determine which data classifications, personal information categories, and mission content may be transmitted to each vendor-hosted model API, record the residency, retention, deletion, and training-use terms the vendor is contractually held to for that content, and document the governance policy in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-9(5) (partial) mapping. Settle in writing first whether the vendor trains on submitted content. State permitted data classes against everything that leaves the boundary, including retrieved context. Enforcement sits with Inference-Time PII Handling, Output Validation, and the Data focus area's DLP, and the determination is recorded against the DMP's retention schedule.

#### AI-8.3.2: Vendor Model API Credential Management and Rotation

**Description:** Retrieve every vendor model API key from the program's vault at request time, prohibit it from appearing in serving code, container images, or platform settings, and rotate it on a defined cadence and immediately on any suspected exposure.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(6) (partial) and IA-5(7) (partial) mappings, using the Identity and Data focus areas' vault and rotation machinery. Where vendors issue only long-lived account-wide keys, rely on rotation cadence and per-workload key separation, and treat spend alerts as a compromise detector.

#### AI-8.3.3: Vendor Security Posture Monitoring

**Description:** On a defined cadence, review each model API vendor's authorization for the impact level of the data sent to it, its published subprocessor and architecture changes, and its incident-notification commitments, and record any lapse as a risk item against the dependency.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-9 (partial) and SR-6 (partial) mappings for any external model API in the authorization boundary. At IL5 and IL6, the authorization to check is a DoD provisional authorization under the Cloud Computing SRG covering the model-serving product actually used, with a commercial attestation such as SOC 2 as supporting evidence only. Check notification timelines against observed behavior.

### AI-8.4: Retrieval-Augmented Generation (RAG) and Vector Store Security

**Description:** Retrieval augmentation lets documents the model was never trained on reach its context at request time, which moves a live document corpus and its embedding index into the inference path with the model's own trust attached to whatever they contain. Define which corpora and sources the retrieval layer may draw from and under what trust assumptions, screen indexed content for the injected instructions and fabricated authority that constitute a poisoned corpus, carry each source document's access restrictions through to its embeddings, and test whether those embeddings disclose the text they were derived from. Retrieved content is attacker-controlled input arriving with the presentation of a program record.

**NIST Control Mapping:**

- **AC-3 (partial):** claimed partial for enforcing authorizations over retrieval corpora and the vector index. The base is cited since no enhancement fits read-restriction of a content class.
- **AC-16(3) (partial):** claimed partial for carrying a source document's access and classification attributes onto its embeddings. Attribute-Based Data and Application Access Enforcement (ABAC) supplies the schema and enforcement this outcome consumes.
- **SI-7(1) (partial):** claimed partial for screening indexed retrieval content, since a poisoned document takes effect at retrieval without touching the weights. Prompt Injection Testing tests delivery through retrieval, and Output Validation screens what the model emits.
- **Declined:** AC-3(11) stays with Training Data Privacy Controls for raw training stores. SI-10(5) is not reopened, since the source trust boundary is not a format check on an ingestion mechanism.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a live corpus reaching the model's context has the same trust problem wherever retrieval runs.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, typically a maintenance assistant retrieving procedure documentation.

**Affected Components:**

- **Retrieval-Augmented Generation (RAG):** the retrieval layer whose corpora, trust classes, and entitlement filter are defined here.
- **Vector Store/Embedding Index:** the index carrying propagated attributes and tested for inversion.
- **Embedding Model:** the model producing embeddings, whose change re-triggers inversion testing.
- **Application/API:** the indexing and serving paths where the screen and filter are enforced.
- **Identity Lifecycle and Governance:** the entitlements the filter evaluates, issued through the Identity focus area.

**Security Impact:** High

#### AI-8.4.1: Retrieval Corpus Access Control and Source Trust Boundary Definition

**Description:** Enumerate the corpora and document sources the retrieval layer is permitted to draw from, classify each as trusted or untrusted according to who can write to it, and restrict read and write access to the corpora and their vector indexes to the populations that require them.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3 (partial) mapping. Classify sources by who can write to them, so an internally editable wiki counts as untrusted. Mark untrusted content through to the prompt so the model and guardrails treat it as data. Reclassify as sources are added.

#### AI-8.4.2: Retrieval Corpus Poisoning Detection

**Description:** Screen documents entering the retrieval index for embedded instruction text, invisible or encoded content, implausible authority claims, and near-duplicate chunks crafted to dominate retrieval for a target query, and hold the flagged content out of the index for adjudication.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping. Retrieval poisoning needs only one well-ranked document, so screen at indexing. Rescreen documents when they change, and screen the extracted text the chunker produces, since styled-hidden content reaches the model.

#### AI-8.4.3: Source-Document-to-Embedding Access Control Preservation

**Description:** Carry each source document's classification and access-control attributes onto the chunks and embeddings derived from it, and filter retrieval results against the requesting principal's entitlements before any chunk reaches the model's context.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-16(3) (partial) mapping. Filter before retrieval, since discarding a chunk after the model has seen it protects nothing. Re-index on access changes so revoked entitlements leave the index, and take attributes and policy from the Data focus area's ABAC outcome.

#### AI-8.4.4: Embedding Inversion Resistance Testing

**Description:** Attempt to reconstruct source text and identify contributing documents from the stored embeddings using inversion and membership-inference techniques, and record the recoverable content as a disclosure exposure of the vector store against the program's classification requirements.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since no SP 800-53 control addresses whether embeddings disclose their source, and CA-8 is held by Penetration Testing. Use the result to confirm the vector store's classification, which is often set lower than its source documents. It is Level 3, run annually or on an embedding model change, and read with Privacy-Attack Testing.

### AI-8.5: Input Validation

**Description:** What arrives at an inference endpoint is untrusted content that a model will attempt to process no matter what shape it is in, and a serving stack has no equivalent of a compiler to reject nonsense before it costs anything. Validate every inference request against the declared input schema, types, dimensions, and value ranges the deployed model expects, and reject the payloads whose size, encoding, or structure is designed to exhaust or destabilize the serving path rather than to be answered. Rejection at the boundary is cheaper than any downstream handling of a malformed request, and considerably cheaper than a prediction produced from one.

**NIST Control Mapping:**

- **SI-10 (partial):** claimed partial for structurally validating inference requests at the serving boundary against the deployed version's contract. Retraining Data Integrity Checks validates what the model learns, while this checks what it is asked, and Content Filtering judges meaning.
- **Declined:** SI-10(5) is not reopened, since its input-class slices are already allocated.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an endpoint receives whatever callers send wherever it is fielded.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, where range checks catch physically impossible sensor values.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the boundary where requests are checked and rejected rather than coerced.
- **Compute:** the capacity that oversized, nested, or uncapped requests would consume.

**Security Impact:** Moderate, since the semantic threats to a model are handled by Content Filtering, Prompt Injection Testing, and Output Validation, and what this outcome rejects is structural malformation and resource-exhaustion payloads that API Abuse Protection also bounds.

#### AI-8.5.1: Input Schema/Type Validation

**Description:** Validate every inference request against the input schema, feature types, tensor shapes, and value ranges the deployed model version declares, and reject requests that fail rather than padding, truncating, or coercing them into acceptance.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping. Reject rather than pad or coerce malformed requests, since a padded request yields a confident answer on unseen data. Bind the schema to the model version so a rollback reverts both.

#### AI-8.5.2: Adversarial Input Filtering

**Description:** Reject inference payloads whose size, encoding, nesting depth, context length, or content type is outside the bounds the serving path is engineered for, and cap the per-request compute a single caller can demand.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping. Bound context length, nesting, compression, and media type, and set an output-token ceiling per request, since aggregate quotas do not stop one stalling request. It does not address adversarial examples, which Adversarial Evasion Robustness Testing measures.

### AI-8.6: Output Validation

**Description:** Nothing in a model's construction obliges it to return what the calling system expects, and a generative model will return the contents of its context and its training data as readily as an answer. Check every response against the declared output schema, type, and format contract before the calling system receives it, and scan responses for the secrets, internal system detail, verbatim training content, and classified or sensitive markings that must not leave the boundary. A downstream system that parses model output without this check is executing on attacker-influenced content. Mark each response with the model that produced it, so a product built from it shows that an AI system took part.

**NIST Control Mapping:**

- **SI-15 (partial):** claimed partial for validating that responses match their contract and carry nothing that must not leave. Content Filtering holds the policy judgment, and DLP patterns and labels come from the Data focus area's Data Loss Prevention (DLP) and Monitoring.
- **AC-16 (partial):** claimed partial for binding an AI participation attribute to each response and the products built from it. Data Discovery, Labeling, and Classification holds the classification attributes.
- **Declined:** SI-19 stays with Inference-Time PII Handling, which owns personal information on the request path. AU-13 and AU-13(1) stay with External Attack Surface Management's outside-in monitoring. AC-16(5) is not claimed, since the attribute records participation rather than handling instructions, and AU-10 covers a person's actions rather than a model's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** models can echo their context wherever they are served, and enclaves hold the most sensitive material.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, where schema validation is mandatory because malformed output has physical effects.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the response path where the contract and leakage checks run.
- **Storage/Database:** the controlled corpora the span-similarity check compares responses against.

**Security Impact:** High

#### AI-8.6.1: Output Schema/Format Validation

**Description:** Validate every model response against the declared output schema, type, range, and format contract before it is returned, and fail the request to a defined safe default rather than passing a nonconforming response to the calling system.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping. Validate structured generative output before any consumer renders or executes it. Record the safe default, whether refusal, null, or a deterministic fallback, with the model's interface contract.

#### AI-8.6.2: Sensitive-Data Leakage Output Scanning

**Description:** Scan model responses before release for credentials and keys, internal hostnames and infrastructure detail, classification and handling markings, and verbatim passages from controlled corpora, and block or redact the response when a pattern matches.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping, running on the Data focus area's DLP engine. Add model-specific patterns for echoed retrieved context, recited system prompts, and long verbatim spans. Use span-similarity against indexed corpora, since models can reproduce content without its markings, and tune against the mission's own outputs.

#### AI-8.6.3: AI Participation Marking on Released Output

**Description:** Bind an attribute naming the model, its version, and its role to every model response, carry it onto any product built from that response, and display it when the product leaves the system.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-16 (partial) mapping. Have the AI/ML Governance Review Board set which product types carry the mark and what it says, such as drafted, summarized, or detected by a named model. Carry the mark with the product's classification and dissemination markings so a copy keeps it. This is the activity Principle-to-Control Mapping points the policy's disclosure commitment at.

### AI-8.7: Agentic Tool-Call/Action Output Validation

**Description:** A model's structured tool-call output is a request to change something outside the conversation, and the serving stack has no assurance that the request's action and parameters match what the invoking task actually authorized or that it is safe to dispatch without containment. Validate every tool-call or function-call directive's action identifier and parameters against the task's declared action contract before it reaches the tool or API layer, and escalate any directive traceable to retrieved or otherwise untrusted content into a human confirmation, whether or not the action itself sits on a static high-risk list. Then execute the dispatched call inside a sandbox that contains its blast radius. Route every call through one enforcement point that fails closed, and execute only the request that was approved. Identity's Agent Tool/API Access Scoping (AI Agent Identities) decides which tool classes an agent may ever reach, while this outcome checks that the specific call requested this turn is one the task actually called for, that its origin was trustworthy enough to dispatch without another look, and that it runs inside a boundary that contains it if it is not.

**NIST Control Mapping:**

- **SI-15 (partial):** claimed partial for checking that a tool-call directive's action and parameters match the task's declared contract before dispatch, alongside Output Validation's text slice. SI-15 has no enhancements.
- **AC-4 (partial):** claimed partial for provenance-based flow control, so a directive traced to untrusted content cannot reach dispatch without escalation. Network Micro Segmentation and Data Loss Prevention (DLP) and Monitoring hold the position- and label-based slices.
- **AC-3(2) (partial):** claimed jointly with AI Agent Identities, whose High-Risk Action Human Approval Gate is the dual-authorization mechanism. This outcome adds the provenance trigger that routes untrusted-origin directives into that gate even for actions not on its high-risk list.
- **SC-39 (partial):** claimed partial for a separate execution domain per dispatched tool call, the same base-level isolation Ephemeral, Containerized Training Environments applies to training jobs.
- **AC-25 (partial):** claimed partial for a tool gateway every consequential call must pass, which is the reference monitor's always-invoked property applied to agent actions. AC-25 has no enhancements.
- **Declined:** AC-6 stays with Agent Tool/API Access Scoping, which decides tool classes. SI-10 belongs to Input Validation. SC-7(21) is not claimed, since SC-39 names per-call isolation more precisely. AC-4 is not reopened for sandbox egress, which the segmentation outcomes enforce. AU-12 stays with the Detection focus area's Application/API Logging. SC-24 stays with the Device and Infrastructure focus area's Fail-Secure State Definition, whose fail-closed rule the gateway applies.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** these follow the AI Agent Identities population, since tool calls dispatch wherever the agent runs.
- **Cyber-Physical System (OT/ICS):** excluded, as AI Agent Identities excludes it, since OT/Legacy Device Identity Controls has no approval gate to escalate into.

**Affected Components:**

- **Application/API:** the dispatch layer and tool interfaces whose contracts set the safe default.
- **AI Agent:** the agentic loop whose directives and re-ingested tool returns are traced.
- **AI Agent Identity:** the agent identity whose class-level entitlements sit upstream of the per-call check.
- **Container:** the per-call sandbox, separate from the agent's own workload.

**Security Impact:** High

#### AI-8.7.1: Tool-Call Schema and Parameter Validation Against Action Contract

**Description:** Validate each tool-call or function-call directive's action identifier and parameters against the task's declared action contract before dispatch, validate each tool response against its declared schema before it re-enters the model's context, block a failing directive or response to a defined safe default, and log and alert the ISSO on each block.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping. Check the specific action and parameters of each call against the task contract, which Agent Tool/API Access Scoping's class-level check cannot see. Fail to a safe default recorded with the tool's contract, since a bad tool call executes. Alert the ISSO and write blocked directives to Agentic AI Tool-Call and Action Logging (Application/API Logging). Tool responses are the main indirect injection path, so a response that fails its schema never reaches the model.

#### AI-8.7.2: Provenance-Gated Escalation to Human Approval

**Description:** Trace each tool-call directive back to the retrieved, tool-returned, or otherwise untrusted content it originated from, and route any directive so traced into Identity's High-Risk Action Human Approval Gate (AI Agent Identities) for human confirmation regardless of whether the action appears on that gate's static high-risk action list.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4 (partial) and AC-3(2) (partial) mappings. Escalate on provenance, because injected actions hide in routine lookups and writes. Trace through multi-step loops, treating re-ingested tool returns as untrusted, and read the trust marking Retrieval Corpus Access Control and Source Trust Boundary Definition applies. Hold a flagged directive until the gate decides.

#### AI-8.7.3: Sandboxed Tool-Call Execution Environment

**Description:** Execute every tool call that clears the first two activities inside an isolated sandbox that restricts network egress to the destinations the call's action contract requires, confines the filesystem and mounted data to the scope that call needs, and bounds process and resource consumption, so that a manipulated or malicious call cannot escalate beyond the action it was dispatched to perform.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-39 (partial) mapping, containing a call the validation activities and Agent Tool/API Access Scoping already approved. Tear down and rebuild the sandbox for every call, and define egress and filesystem scope per tool class. For a web fetch, allowlist destinations, block internal addresses, and limit downloaded file types.

#### AI-8.7.4: Tool Gateway Mediation and Execution Integrity

**Description:** Route every tool call through a gateway that applies this outcome's checks, prohibit direct connections from agents to tool servers, deny or escalate any call the gateway cannot decide, and reject at execution any request that differs from the one approved.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-25 (partial) mapping and applies the Device and Infrastructure focus area's Fail-Secure State Definition at the gateway. A check is a boundary only if every path to an action passes it. List the paths that bypass the harness, such as sub-agents in their own processes and background jobs. Bind each approved request to its actor, target, and parameters with a signature and a one-time identifier, and refuse a replayed or altered one.

### AI-8.8: Inference-Time PII Handling

**Description:** Personal information reaches a fielded model on two paths the training-time controls never touched, since a caller puts it in a prompt and the serving stack writes it into an inference log that will outlive the request by whatever the retention schedule says. Detect and redact the personal information categories the privacy baseline identified from inference inputs before the model processes them, and minimize what is retained in inference logs and telemetry to the elements the program can justify keeping and for no longer than the schedule allows. The privacy baseline governing both was set during design and applied to the training corpus by data engineering, and this outcome is where it takes effect on the live request path.

**NIST Control Mapping:**

- **SI-12(1) (partial):** claimed partial for limiting personal information retained in inference logs and telemetry to what the privacy assessment identified. Output Validation holds secrets and controlled content, and Model Registry Hygiene Report holds the SI-12 base.
- **SI-19 (partial), SI-19(4) (partial):** the third partial member of the joint claim with Privacy Requirements Definition, which decides, and Training Data Privacy Controls, which applies at training. This outcome applies the same techniques to inference inputs.
- **Declined:** SI-19(6) is not joined, since differential privacy is a training-time mechanism fully covered elsewhere. AC-3(11) stays with Training Data Privacy Controls.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** personal information reaches prompts and logs wherever the model is fielded.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, mainly for retention of identifying imagery and telemetry.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the request path where redaction runs before the model or a vendor API sees the prompt.
- **Storage/Database:** the logs and telemetry stores governed by the DMP's retention schedule.

**Security Impact:** Moderate, since inference logs inherit the audit store's access controls and retention schedule, and Output Validation screens what leaves the boundary, so the gap this outcome closes is minimization rather than an uncompensated disclosure path.

#### AI-8.8.1: Input-Side PII Detection and Redaction

**Description:** Detect the personal information categories the privacy baseline identified in each inference input and apply that baseline's assigned redaction or masking technique before the request reaches the model or any vendor-hosted API.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19 (partial) and SI-19(4) (partial) mappings at inference time, paired with PII Detection and Redaction/Anonymization in Training Data. Redact before the request leaves the boundary, not only before logging. Record the free-text residual as accepted risk.

#### AI-8.8.2: Inference Log PII Minimization/Retention Controls

**Description:** Limit the personal information written into inference logs, traces, and telemetry to the elements the privacy risk assessment identified as necessary, and enforce the DMP's retention and disposition schedule on those records automatically.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-12(1) (partial) mapping and applies to the records Model Inference Request and Response Logging produces, deciding deliberately against the full-fidelity default. Set retention jointly with Continuous Training, whose feedback path consumes these logs, choosing redacted records, a shorter restricted schedule, or recorded exposure. Take retention periods from the DMP.

### AI-8.9: Content Filtering

**Description:** A generative model will produce whatever its training and its context make probable, including content the program is prohibited from producing, and the model has no concept of a use policy to consult. Filter inputs and outputs against the harm and policy categories the program has defined for its mission and user population, with the action on a match and the escalation path recorded, and test the filter against the evasion techniques that defeat it in practice. What counts as prohibited is a program decision that no control catalog supplies.

**NIST Control Mapping:**

- **SI-15 (partial):** claimed partial for filtering prohibited content categories on the output channel, a judgment about meaning beside Output Validation's contract check. The taxonomy, thresholds, and disposition are program decisions recorded with the use policy, since no SP 800-53 control covers them.
- **Declined:** SA-11 and CA-8 are not claimed for bypass testing, which validates this outcome's own filter rather than assessing the system.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a generative model can produce prohibited content wherever it is served.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, though it applies thinly without a language interface.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the request and response path screened in both directions and tested for evasion.

**Security Impact:** Moderate rather than High, because the exposure is mission, legal, and reputational rather than a path into the system, and because the input side of the filter is one layer among several. The Validation and Continuous Delivery capability's Jailbreak Testing and Prompt Injection Testing measure the model's own resistance before it is fielded, and this outcome is the runtime layer in front of whatever resistance the model turned out to have.

#### AI-8.9.1: Harmful/Policy-Violating Content Filtering

**Description:** Define the harm and policy categories prohibited for this system's mission and user population, screen both inference inputs and model responses against them, and set the action on a match to block, redact, or flag with the escalation path each implies.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping. Define a mission-specific taxonomy, since consumer moderation services block legitimate analysis and miss mission categories. Filter input as well as output so refused requests are recorded as misuse evidence. An open or public-facing natural-language interface is where it matters most.

#### AI-8.9.2: Filter Bypass/Evasion Testing

**Description:** Exercise the deployed filter against encoding, transliteration, role-play framing, multi-turn decomposition, and language-switching evasions on a defined cadence, and feed every successful bypass back into the filter's rules or classifier.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it tests its sibling's filter. Unlike Jailbreak Testing's pre-certification check, it confirms the runtime filter still holds. Run it quarterly and on any filter, model version, or prompt scaffolding change, with a versioned corpus.

### AI-8.10: System Prompt Governance

**Description:** A system prompt edited by whoever has console access and redeployed without review is the same failure Asset Lifecycle Change Control exists to prevent, applied to the one configuration artifact that decides what the model believes its own role and limits are. Maintain an authoritative, version-controlled inventory of every production system prompt, and route every creation, modification, or retirement through review and documented approval before it reaches production. Analyze what a proposed change could grant or expose, and require structural injection hardening, namely explicit instruction boundaries, context separation, and role-anchoring language, for any prompt whose tier calls for it. Content Filtering and Input Validation still govern what crosses the request and response boundary, while this outcome governs the instruction text the model is given before either ever runs.

**NIST Control Mapping:**

- **CM-3 (partial):** claimed partial for review and approval of system prompts as their own asset class, beside Asset Lifecycle Change Control, with the Configuration Control Board overseeing. The pre-deployment gate reruns Jailbreak Testing and Prompt Injection Testing on the changed prompt.
- **CM-2(2) (partial):** claimed partial for keeping system prompts current in a version-controlled repository, an artifact class neither infrastructure nor training configuration covers.
- **CM-4 (partial):** claimed partial for analyzing what a prompt change grants, removes, or could disclose, alongside Change Risk Assessment's provisioned-asset slice. Security Impact Analysis (SIA) holds the system-level analysis this feeds.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a production prompt is editable wherever its interface is fielded, and enclave edits are least noticed.
- **Cyber-Physical System (OT/ICS):** excluded on the basis Content Filtering records, since a control-system path has no prompt to govern.

**Affected Components:**

- **Prompt/Instruction Layer:** the system prompts inventoried, versioned, reviewed, hardened, and audited.
- **Application/API:** the applications that field prompts and that the discovery sweep enumerates.

**Security Impact:** High rather than the Moderate rating Content Filtering carries, because an ungoverned prompt change does more than fail to catch a harmful output. It can grant the model a capability, remove a constraint, or expose a system instruction nobody approved, and it does so before either input or output filtering ever gets a chance to act.

#### AI-8.10.1: System Prompt Inventory and Version Control

**Description:** Conduct discovery outreach to every application and ML team to identify each system prompt in production use, record it in the authoritative inventory as an extension of the model record the Artificial Intelligence focus area's Model Registration and Inventory Logging already maintains, store the prompt text in a version-controlled repository with full history and a defined rollback SLA, and flag any prompt discovered outside this inventory for immediate review.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(2) (partial) mapping. Extend the Model Registration and Inventory Logging record with a browsable catalog of author, purpose, and history, plus a sweep for prompts fielded outside the gate. Restrict write access through Non-Privileged Access Control.

#### AI-8.10.2: System Prompt Change Control Workflow

**Description:** Route every proposed creation, modification, or retirement of a production system prompt through documented review and ISSO sign-off before it reaches production, recording the requestor, the rationale, and the approver against the version-controlled record, and define an expedited emergency path for urgent changes that substitutes mandatory retrospective review for prior approval.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3 (partial) mapping, applying Change Approval Workflow's sequence to prompts with oversight from the Configuration Control Board. The emergency path mirrors Emergency Change Process, with justification at implementation and mandatory retrospective review.

#### AI-8.10.3: System Prompt Security Review and Injection Hardening

**Description:** Review every new or modified system prompt for injection vulnerability patterns, unintended capability grants, and policy violations before it is approved, block a prompt that fails review from reaching production until the finding is resolved, and require injection hardening, namely explicit instruction boundaries, context separation directives, and role-anchoring language resistant to redefinition, on every prompt whose deployment tier calls for it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-4 (partial) mapping, analyzing what a change could grant or expose and requiring hardening where findings are structural. Prompt hardening is one layer and does not replace Content Filtering or Prompt Injection Testing.

#### AI-8.10.4: System Prompt Pre-Deployment Testing and Periodic Audit

**Description:** Require functional correctness testing, output policy compliance checks, and, for a material change, a re-run of the Validation and Continuous Delivery capability's adversarial suites scoped to the modified prompt before deployment, then audit at least annually and after any significant model or policy change for version-control currency, review status, hardening compliance, test currency, and acceptable-use-policy alignment, and report findings to the ISSO and the AI/ML Governance Review Board.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the audit and test-before-finalizing dimension of the outcome's CM-3 (partial) mapping. Re-run Jailbreak Testing and Prompt Injection Testing against the modified prompt. Route audit findings to the AI/ML Governance Review Board so cross-team patterns surface.

### AI-8.11: Model Artifact Encryption and Watermarking

**Description:** Trained weights are the most concentrated asset the program produces, embodying the corpus, the compute, and the engineering that went into them in a file that copies in seconds. Require every model artifact to be encrypted at rest under program-controlled keys wherever it comes to rest, including the registry, the serving node's local cache, and any device it is delivered to, and embed a recoverable mark in the artifact so that a copy found outside the program can be attributed to the recipient it was released to. Encryption addresses the copy that has not happened yet, and the mark addresses the one that already has.

**NIST Control Mapping:**

- **SC-28(1) (partial):** claimed partial for the model artifact wherever it comes to rest, including serving caches, edge devices, and transfer media beyond the storage tier. Default Data at Rest Encryption holds the storage-service baseline.
- **Declined:** the SC-28 base is not reopened. Watermarking has no citation, since no SP 800-53 control covers marking an artifact for later attribution, and SR-4 concerns what arrives from a supply chain. The gap is recorded.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** weights rest in registries, storage, and serving disks everywhere, plus transfer media in enclaves.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring.

**Affected Components:**

- **Self-Hosted Model:** the trained weights encrypted and marked.
- **Artifact/Model Registry, Object/File Storage:** the stores holding the artifact and the release register.
- **Compute:** the serving nodes whose local cache holds a decrypted copy.
- **Edge/Embedded AI Device:** fielded devices where the model rests outside program custody.

**Security Impact:** High

#### AI-8.11.1: Model Artifact Encryption at Rest

**Description:** Require every model artifact to be encrypted at rest under the program's key management arrangements in the registry, in object storage, in each serving node's local cache, and on any device it is delivered to, and verify that requirement wherever an artifact is stored outside the platform's default-encrypted services.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-28(1) (partial) mapping, extending Default Data at Rest Encryption past the storage tier. Inventory where each version physically exists, especially serving-node caches. Prefer customer-managed keys for this artifact class, decided through Encryption Key Ownership and Control.

#### AI-8.11.2: Model Watermarking for Provenance/Theft Attribution

**Description:** Embed a recoverable, per-recipient mark in released model artifacts using weight-space or output-space watermarking, and maintain the extraction procedure and the release register needed to attribute a recovered copy to the recipient it was issued to.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no control citation. It is Level 3, worth building when a model goes to a partner, subcontractor, or uncontrolled device. Keep a release register beside the model registry, and test mark durability against fine-tuning, quantization, distillation, and paraphrase.

### AI-8.12: On-Device Extraction Resistance

**Description:** Fielding a model onto hardware an adversary can physically hold removes every assumption the rest of this capability rests on, since the host operating system, the filesystem, and the memory the model executes in are all under the holder's control. Deploy on-device inference inside a trusted execution environment or secure enclave so that the weights are decrypted and executed in hardware-isolated memory the host cannot read, and validate that a holder of the device cannot recover them from storage, from memory, or through the debug and side-channel paths the hardware exposes. On a device in an adversary's hands, software isolation is a request rather than a control. Physical protection of the device itself belongs to the PSO rather than to this outcome, which assumes that protection has already failed.

**NIST Control Mapping:**

- **SC-39(1) (partial):** claimed partial for running inference in a hardware-isolated enclave, the hardware separation earlier SC-39 claimants named. Confidential Computing and Column Level Encryption holds the cloud slice.
- **Declined:** the SC-39 base is not reopened. SC-28(1) stays with Model Artifact Encryption and Watermarking, while this outcome keeps decryption and execution inside the enclave.

**Deployment Type:**

- **On-Premises, Hybrid:** retained for edge nodes in locations the program does not physically control.
- **Cyber-Physical System (OT/ICS):** the central case, since a model on control-system hardware can be put on a bench.
- **Air-Gapped/Isolated:** retained because a fielded disconnected platform is often unwatched.
- **Cloud:** excluded, since a cloud tenancy is not a device an adversary holds.

**Affected Components:**

- **Edge/Embedded AI Device, Mobile Device:** the fielded hardware whose enclave hosts inference and is validated.
- **Compute:** the on-device runtime and isolated memory where weights are decrypted and run.
- **Self-Hosted Model:** the weights sealed to the device hardware.

**Security Impact:** High

#### AI-8.12.1: Secure Enclave/TEE Deployment for on-Device Inference

**Description:** Deploy the on-device inference runtime inside the platform's trusted execution environment or secure enclave, seal the model artifact to that hardware so it decrypts only inside it, and attest the enclave's measurement before the weights are released to it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Extensive

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's SC-39(1) (partial) mapping. Treat it as a platform decision, since limited enclave accelerator access may force a smaller or quantized model. Seal the artifact to the hardware and verify attestation before trusting the runtime. It is Level 2, required only on genuinely uncontrolled hardware, and revisited when hardware changes.

#### AI-8.12.2: Model Weight Extraction Resistance Validation

**Description:** Attempt to recover the model weights from a representative fielded device through its storage, memory, debug and JTAG interfaces, and the timing and power side channels its hardware exposes, and record what proved recoverable as residual risk against the deployment decision.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent citation, since it tests its sibling's mechanism. Report what extraction cost and what fraction of the model it yielded. Where the enclave is a vendor's, cite the vendor's evaluation with its scope. Run annually and on hardware or model format changes.

### AI-8.13: Offline/Air-Gapped Model Integrity Verification

**Description:** Inside an enclave there is no transparency log to query and no revocation endpoint to reach, so every trust decision about a model has to be made from material that crossed the boundary with it. Assemble each model destined for a disconnected environment as a signed offline package carrying its weights, configuration, tokenizer and preprocessing assets, and a digest manifest, and verify that package at load time inside the enclave against a public key pinned as part of its approved import. This is the pattern Model Provenance and Integrity Verification described as the air-gapped exception, built out as its own mechanism and generalized to every artifact loaded there rather than only externally sourced ones.

**NIST Control Mapping:**

- **SI-7(6) (partial):** claimed partial for cryptographically detecting changes to the offline model package between assembly and load. Artifact Bundle Integrity Verification holds release bundles, while a model package must also match weights, tokenizer, and configuration to each other.
- **Declined:** CM-14 and SI-7(15) are not reopened, since Training Artifact Signing and the other signing outcomes hold them and this package carries their signatures. Media transport belongs to Media Protection Policy and Procedures.

**Deployment Type:**

- **On-Premises:** retained for networks that cannot reach public transparency infrastructure.
- **Cyber-Physical System (OT/ICS):** retained for control-system enclaves reached by hand-carried media.
- **Air-Gapped/Isolated:** the defining case, with no transparency log or revocation endpoint reachable.
- **Cloud, Hybrid:** excluded, since connected deployments resolve signatures through existing load-time verification.

**Affected Components:**

- **Self-Hosted Model:** the weights the package carries, refused when verification fails.
- **Object/File Storage:** the enclave's local store, where per-load verification catches substitution.
- **Compute:** the load path where signature and digests are checked.
- **Edge/Embedded AI Device:** disconnected devices verified before the model runs.

**Security Impact:** High

#### AI-8.13.1: Offline Model Package Signing

**Description:** Assemble each model destined for a disconnected environment into a single package containing the weights, configuration, tokenizer and preprocessing assets, and version metadata, generate a digest manifest over the whole set, and sign that manifest at the point the package is built.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(6) (partial) mapping, using Training Artifact Signing's signing identity to sign the package rather than the weights. Produce the manifest at build time and ship it signed. Transfer public keys and revocation state through the approved import process, never inside the package they authenticate.

#### AI-8.13.2: Air-Gapped Integrity Verification at Load Time

**Description:** Verify the offline package's signature and every manifest digest against the public key pinned during the approved import before the serving stack loads any member, and refuse the load rather than warning when verification fails or the pinned key is absent.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(6) (partial) mapping. Refuse on failure, verify at every load, and set the pinned key's rotation and re-pinning schedule at import so expiry does not cause an outage. Make key pinning a reviewed decision, since verification cannot show the package was correct when signed.

### AI-8.14: Rollback/Kill-Switch Mechanism

**Description:** Every other outcome in this capability assumes the model can be left running while a problem is investigated, and the ones that matter most are the cases where it cannot. Build the capability to cut serving traffic back to a previously validated model version, one that has not since been withdrawn, within a defined recovery time, and wire a kill switch that takes the model out of the inference path entirely, invocable automatically by the monitoring that detects a failure and manually by an accountable operator. For an agent, add graduated steps short of the kill switch. A program that discovers during an incident that reverting a model means rerunning a deployment pipeline has no rollback capability, only a deployment process.

**NIST Control Mapping:**

- **CP-10(4) (partial):** claimed partial for restoring the serving path to a prior validated version from signed registry artifacts within a defined time. Rollback/Kill-Switch Readiness Check exercises it.
- **CP-12 (partial):** claimed partial for the safe mode the kill switch enters with the model removed from the path. Graduated Agent Containment adds the reduced modes an agent steps through. It has no enhancements.
- **Declined:** the CP-10 base belongs to the Operate pillar's recovery focus area. CP-10(2) and CP-10(6) describe mechanisms not implemented here. SI-13 addresses component failure prediction, not a cutover or emergency stop.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a bad model must come out of service wherever it was fielded, and enclaves most need a warm prior version.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, where safe mode must be a defined fallback behavior.

**Affected Components:**

- **Application/API:** the endpoint cut back or placed in safe mode, and the operator's manual path.
- **Self-Hosted Model:** the current and prior versions, rolled back as a full serving configuration.
- **Compute:** the platform that keeps the prior version loaded and cuts over on one instruction.
- **Edge/Embedded AI Device:** fielded devices where both paths are hardest to exercise.
- **AI Agent:** the agents whose sessions graduated containment limits, suspends, or ends.

**Security Impact:** High

#### AI-8.14.1: Model Version Rollback Capability

**Description:** Maintain the previously validated model version in a loadable, integrity-protected state alongside the current one, provide a single operator action that cuts serving traffic back to it within the program's stated recovery time without rerunning the deployment pipeline, and refuse any rollback target the registry has since withdrawn.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-10(4) (partial) mapping. Keep the prior version warm through blue-green or canary serving, and roll back the whole serving configuration, including feature transformation, prompt template, and input schema. Set the recovery time from mission consequence. Limit rollback targets to versions still certified in Model Registration and Inventory Logging, so a retired version cannot be reloaded.

#### AI-8.14.2: Kill-Switch Trigger Integration

**Description:** Implement a kill switch that removes the model from the inference path and places the serving endpoint in its defined safe mode, and wire both an automated invocation path from the monitoring conditions the program specifies and a manual path an accountable operator can exercise without engineering assistance.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-12 (partial) mapping. Define the safe mode as a mission decision, such as refusal, a deterministic fallback, or handoff to a human. Exercise both the manual and automated paths, drawing triggers from drift alerting and canary prompt testing, and document reinstatement out of safe mode. For an agent, capture its context and action record before the kill, so the evidence survives containment.

#### AI-8.14.3: Graduated Agent Containment

**Description:** Define graduated responses for each agentic deployment, from warning to rate limiting, a reduced action scope, suspension, and termination, trigger each from defined behavioral signals, and capture the session's context and action record before suspending or terminating it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's CP-12 (partial) mapping for agents. Draw signals from Agentic AI Tool-Call and Action Logging, such as self-modification, an unexpected sub-agent start, or a changed tool schema. Prefer shrinking an agent's action space over stopping it, and hand the snapshot to the Response focus area as evidence.

### AI-8.15: Agent Memory Security

**Description:** An agent that remembers between sessions carries content forward into decisions it has not yet made, so one poisoned entry can steer it long after the conversation that planted it. Bound each agent's memory to the scopes its design records, authorize and label every write, and screen what is stored and what is recalled. An integrity check shows an entry was not altered, but not that its content is safe, so the screen and the label do separate work. Retrieval-Augmented Generation (RAG) and Vector Store Security governs corpora an agent only reads, while this outcome governs the memory the agent writes.

**NIST Control Mapping:**

- **AC-3 (partial):** claimed partial for enforcing each agent's memory scopes by session, user, and agent. The base is cited, as under Retrieval-Augmented Generation (RAG) and Vector Store Security, since no enhancement fits a memory scope.
- **SI-7(1) (partial):** claimed partial for checking each entry's integrity and content when it is recalled. Recall is a security-relevant event, as indexing is for Retrieval-Augmented Generation (RAG) and Vector Store Security.
- **SI-12 (partial):** claimed partial for expiring memory entries after a defined retention period. The Data focus area holds retention for the program's other information.
- **Declined:** SI-10 belongs to Input Validation. AC-16(3) stays with Retrieval-Augmented Generation (RAG) and Vector Store Security for propagated source attributes. AU-12 stays with the Detection focus area's Application/API Logging.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** these follow the AI Agent Identities population, since memory lives wherever the agent runs.
- **Cyber-Physical System (OT/ICS):** excluded, as AI Agent Identities excludes it.

**Affected Components:**

- **AI Agent:** the agent whose recalled memory shapes its later actions.
- **Vector Store/Embedding Index:** the semantic store where long-term memory commonly sits.
- **Database Service:** the stores that hold session state and structured memory.

**Security Impact:** High

#### AI-8.15.1: Agent Memory Scope and Retention Definition

**Description:** Define each agent's memory scopes by session, user, and agent, enforce them so no entry is recalled outside the scope that wrote it, expire entries after a defined retention period, and document the scopes and periods in the AISP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3 (partial) and SI-12 (partial) mappings. Memory shared across users or agents spreads one compromise to all of them, so share it only where the design needs it. Purge an agent's working memory when its task changes data subjects.

#### AI-8.15.2: Memory Write Authorization and Provenance Labeling

**Description:** Authorize every write to an agent's persistent memory, label each entry with its source, author, time, and trust level, and protect it with an integrity check verified each time the entry is recalled.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the integrity dimension of the outcome's SI-7(1) (partial) mapping. Keep system instructions in a read-only area the agent cannot write. Use the same provenance fields tool approvals use, so every trust decision reads one schema.

#### AI-8.15.3: Memory Content Screening and Poisoning Detection

**Description:** Screen content for embedded instructions before it is written to memory, re-apply policy to a recalled entry before it can influence an action, and alert on writes that come from processed content rather than an explicit request.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the content dimension of the outcome's SI-7(1) (partial) mapping. An entry can pass its integrity check and still be malicious, since it may have been written that way. Treat poison planted now that triggers on a later matching query as in scope. Pattern filters are a signal rather than sanitization, so the recall-time policy check carries the weight.

### AI-8.16: Multi-Agent Orchestration Security

**Description:** When agents start other agents and pass work between them, one compromised agent can reach every peer that trusts its messages. Authorize each sub-agent an orchestrator starts, and grant it no more than its parent holds for that task. Authenticate every message between agents, and keep commands on a channel separate from shared data. AI Agent Identities registers and scopes each agent, while this outcome governs how agents act on one another.

**NIST Control Mapping:**

- **AC-3 (partial):** claimed partial for authorizing each sub-agent at start against its parent's scope. The base is cited, since no enhancement fits delegation between agents.
- **AC-4(21) (partial):** claimed partial for separating command messages from shared data, so an agent handling untrusted content cannot command its peers.
- **Declined:** AC-6 stays with Agent Tool/API Access Scoping. IA-9 stays with Server and Services Authentication and SC-8(1) with the Data focus area's TLS Encryption Enforcement, both applied here to agent channels. AU-10 stays with Delegated Authority Attribution.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** these follow the AI Agent Identities population, since agents coordinate wherever they run.
- **Cyber-Physical System (OT/ICS):** excluded, as AI Agent Identities excludes it.

**Affected Components:**

- **AI Agent:** the orchestrators and sub-agents whose starts and messages are governed.
- **AI Agent Identity:** the identities each message is authenticated against.
- **Message Queue/Event Stream:** the brokers that carry messages between agents.

**Security Impact:** High

#### AI-8.16.1: Sub-Agent Start Authorization

**Description:** Authorize each sub-agent an orchestrator starts against the parent's registered scope, grant it no more than the parent holds for the task, and start no agent whose identity is not already registered.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3 (partial) mapping. A sub-agent's scope is a subset of its parent's, never a copy. Apply the same check where a peer joins a system with no orchestrator. Record each start through Agentic AI Tool-Call and Action Logging.

#### AI-8.16.2: Inter-Agent Message Authentication and Channel Separation

**Description:** Authenticate both ends of every message between agents, protect each message's integrity in transit, and carry task assignments and commands on a channel separate from the data agents share.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4(21) (partial) mapping. Reuse the mutual TLS Server and Services Authentication establishes rather than a separate scheme. Hold command channels to stronger authorization than data channels, since a command changes what a peer does. Rate-limit messages between agents so a loop cannot flood a peer.

### AI-8.17: Inference Session and Cache Isolation

**Description:** A serving layer that keys its prompt cache, semantic cache, or conversation state to anything coarser than the calling principal can answer one user with what another user asked. Key every cache and session store to the principal that created it, clear conversation state when the session ends, and decide where requests from different principals may share accelerator memory. Input and output filtering cannot catch this failure, since a leaked response passes every content check.

**NIST Control Mapping:**

- **SC-4 (partial):** the serving-layer slice, keeping one principal's prompts, responses, and cached results from reaching another through shared caches, session stores, or accelerator memory. Ephemeral, Containerized Training Environments and the Device and Infrastructure focus area's Secure Compute Baselines hold the training and virtualization slices.
- **Declined:** AC-4 is not claimed, since these are shared resources inside one domain rather than a flow between domains. SC-39 stays with the outcomes that isolate processes, since process separation is not the failure here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** wherever the program serves a model to more than one principal.
- **Cyber-Physical System (OT/ICS):** omitted, since an embedded model serving one process has no second principal to isolate.

**Affected Components:**

- **Self-Hosted Model:** the serving endpoints whose caches, session stores, and accelerators are partitioned here.
- **Cache:** the prompt, semantic, and conversation stores keyed to the calling principal.
- **Compute:** the shared accelerators Shared Accelerator Memory Isolation partitions or dedicates.

**Security Impact:** High, because a shared cache returns one principal's content to another without any control noticing, which at a classified boundary is a spill.

#### AI-8.17.1: Per-Principal Session and Cache Keying

**Description:** Key every prompt cache, semantic cache, and conversation store to the principal that created its entries, and clear a session's conversation state when the session ends or its token is revoked.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-4 (partial) mapping for caches and session state. A semantic cache needs particular care, since a similar question from another principal can match an entry that principal should never see. Let Session/Token Revocation on Risk Change reach the session store rather than waiting for expiry.

#### AI-8.17.2: Shared Accelerator Memory Isolation

**Description:** Determine where requests from different principals or classification levels share accelerator memory during batched inference, and partition or dedicate accelerators wherever the separation the boundary requires cannot otherwise be shown.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's SC-4 (partial) mapping for accelerator memory. Batched inference mixes requests on one device, and GPU local memory has been shown to retain data between workloads. It is Level 2 because per-principal keying meets the need at a single-level boundary, while a multi-level boundary should dedicate hardware.

## AI-9: Operations and Continuous Monitoring

Operations and Continuous Monitoring closes the artificial intelligence focus area's loop by watching a certified, fielded model for the failures that only appear after it has been serving for a while. A model decays without anyone touching it, since the world its training data described keeps moving. Meanwhile, the pipeline that would retrain it, the registry that stores it, and the callers that query it all remain live surfaces an adversary can reach long after the certification gate closed. The capability's outcomes measure the movement in what the model sees and produces, verify that the retraining path and registry are still the ones the program approved, exercise the fielded model against a suite whose answers are already known, and re-run the adversarial suites it was certified against. They also carry the serving layer's abuse findings to the organization that acts on them, keep the registry clear of versions nothing references, and close out a retired model deliberately rather than letting its assets accumulate unaccounted for.

### AI-9.1: Model Drift Detection and Alerting

**Description:** A model's accuracy is a property of the world it was fitted to, and that world does not hold still, so performance decays quietly without an error, an alert, or a change anyone made. Track the fielded model's output distribution, prediction confidence profile, and, where ground truth returns, its measured accuracy against the baseline recorded with the certified version, alert the model owner when the movement passes the threshold the program set, and drive the retraining decision from that signal rather than from a calendar. Sustained drift is also what a successful poisoning or evasion campaign looks like from the inside, which is why the same signal routes to security review and not only to the owner.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed partial for monitoring a fielded model's own output behavior against its certified baseline, whoever asked. Extraction Abuse Monitoring watches caller intent on the read path.
- **CA-7 (partial):** claimed partial for monitoring program-defined model metrics and reporting their status, a subject slice beside Unified Vulnerability Dashboard. The Manage pillar's Continuous Monitoring Plan (ConMon) holds the strategy and frequencies.
- **Declined:** no SI-4 enhancement fits. SI-4(2) is per-event analysis held elsewhere, such as by Identity Platform Threat Detection and Hardening, SI-4(5) and SI-4(13) belong to OT/Legacy Passive Monitoring, and SI-4(12) belongs to Production Abuse Monitoring's security alert path. CA-7(3), CA-7(4), and CA-7(6) are held for other purposes or are the Manage pillar's evidence question.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the serving-stage basis applies, since everything measured is a property of a model already answering requests. Siblings cite this basis.
- **Cyber-Physical System (OT/ICS):** included on that basis, though often with no labeled ground truth, leaving output and confidence measures as the signal.

**Affected Components:**

- **Self-Hosted Model:** the fielded version compared against reference values recorded at certification.
- **Application/API:** the serving path where the signal is collected and the retraining trigger read.

**Security Impact:** Moderate

#### AI-9.1.1: Model Performance/Output Drift Monitoring

**Description:** Compute the fielded model's output distribution, prediction confidence profile, and, where ground truth returns, its measured accuracy over a rolling window, and compare each against the reference values recorded with the certified model version.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping. Do not rely on accuracy alone, since ground truth often arrives weeks late. Use output class balance, confidence distribution, and rejection rate for timely signal. Read reference values from certification artifacts rather than recent production data, and measure per segment.

#### AI-9.1.2: Drift Threshold Alerting and Retraining Trigger

**Description:** Set the drift magnitude and persistence at which the monitor alerts the model owner and opens a retraining cycle, wire the threshold to fire on the monitor's output rather than on a review meeting, and record those thresholds alongside the program's other documented gate criteria.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alerting dimension of the outcome's SI-4 (partial) mapping. Include persistence as well as magnitude in thresholds. A triggered retraining candidate re-enters Certification to Field like any other. Escalate drift that coincides with an abuse or poisoning finding as a security event, and record that routing in advance.

#### AI-9.1.3: Model Health/Performance Dashboard

**Description:** Present drift trend over time, the retraining triggers that fired and what each produced, and the registry and certification status of every fielded model version in one view scoped to the model owners, the PMO ISSE, and the AO.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping. Build one view across the capability, including registry, source-validation, and Data Drift Detection and Alerting status. Key the view to model version so a trend never spans a retraining boundary, and scope access. It is Level 2 because detection and response are the floor.

### AI-9.2: Data Drift Detection and Alerting

**Description:** Nothing about the inference requests reaching a fielded model is under the program's control, and a shift in what they contain changes the model's answers before any output measure registers it. Compare the statistical distribution of production inference inputs, feature by feature where the schema permits and in embedding space where it does not, against the training and validation distributions recorded with the certified model version, and raise a finding when the divergence passes the threshold set for that model. What the finding cannot settle on its own is whether the world moved or somebody moved it, which is why the adjudication path rather than the detector is this outcome's substance.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed partial for monitoring the production input distribution over a window, while Model Drift Detection and Alerting measures outputs. Shifted inputs with plausible outputs signal a model answering questions it was never validated for.
- **Declined:** CA-7 is not extended, since findings surface through the sibling's dashboard. SI-10 stays with Input Validation, because every input here is individually valid and the property belongs to the stream.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the serving-stage basis set out under Model Drift Detection and Alerting applies.
- **Cyber-Physical System (OT/ICS):** included, and most useful there, since sensor streams shift with equipment changes, recalibration, and seasons.

**Affected Components:**

- **Self-Hosted Model:** the certified version whose recorded distributions are the reference.
- **Application/API:** the serving path where the input stream is sampled.
- **Storage/Database:** the store holding versioned reference distributions and retained summaries.

**Security Impact:** Moderate

#### AI-9.2.1: Input Data Distribution Drift Monitoring

**Description:** Measure the divergence between the production inference input distribution over a rolling window and the training and validation distributions recorded with the certified model version, per feature for structured inputs and in embedding space for text, imagery, and other unstructured inputs.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping. Version and store the reference distribution with the model. Retain distributional summaries rather than raw inputs, consistent with Inference-Time PII Handling. Declare expected seasonality in advance.

#### AI-9.2.2: Drift Threshold Alerting and Investigation Workflow

**Description:** Set the divergence threshold at which an input drift finding is raised, route each finding to an adjudicator able to distinguish an environment change from a deliberate manipulation, and record the disposition against the model version it concerns.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alerting dimension of the outcome's SI-4 (partial) mapping. Separate three dispositions, namely a genuine shift needing retraining, an upstream pipeline or sensor fault, and input manipulation that is an incident. Never clear a finding by recomputing the reference from recent data. Where feedback retrains the model, adjudicate jointly with Continuous Training's feedback monitoring.

### AI-9.3: Retraining Pipeline Integrity Verification

**Description:** A retraining pipeline is a standing instruction to build the program's next model, and it executes unattended on a schedule long after anyone last read it, which makes an edit to that instruction the cheapest durable attack available against an ML system. Verify the fielded pipeline's definition, schedule, trigger conditions, data-source and feature-store bindings, and promotion targets against the approved, signed version of record at every cycle start and on a fixed cadence between cycles, and treat any difference no change request accounts for as an unauthorized change that suspends the next cycle. What is checked here is the instruction itself, not the components it executes on.

**NIST Control Mapping:**

- **SI-7(1) (partial):** claimed partial for recurring integrity checks of the retraining pipeline's configuration against its version of record. Automated Retraining Pipeline Security Assessments and Patching covers known flaws in the components instead.
- **CM-6(2) (partial):** claimed partial for the alert and suspension of the next cycle, beside Hyperparameter Change Alerting's run-configuration response.
- **Declined:** CM-14 and SA-10 stay with Signed/Verified Training Pipeline Definitions, while this outcome compares the whole fielded configuration, including schedule, triggers, and bindings. CM-3(1) and CM-3(4) stay with Privileged Config Change Alerting for the control plane.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the pipeline-stage basis Automated Retraining Pipeline Security Assessments and Patching cites applies.

**Affected Components:**

- **Compute:** the training infrastructure holding schedule and trigger state.
- **Self-Hosted Model:** the model versions that inherit any definition change.
- **Fine-Tuned Model:** included because retraining further trains an already-fielded model.
- **CI/CD Pipeline:** the retraining definition verified against its signed version of record.
- **Artifact/Model Registry:** the promotion target, whose binding alone can redirect the next model.

**Security Impact:** High because an altered retraining pipeline compromises every model version produced after it with no bounded blast radius, and nothing downstream is positioned to notice, since the certification gate measures the candidate the pipeline produced rather than the pipeline that produced it.

#### AI-9.3.1: Retraining Pipeline Configuration Integrity Check

**Description:** Compare the fielded retraining pipeline's definition, schedule, trigger conditions, data-source and feature-store bindings, and promotion targets against the signed version of record at the start of every cycle and on a fixed cadence between cycles.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping. Enumerate the full surface, including schedule, trigger predicate, resolved data source, and registry channel held in platform state. Check between cycles, and resolve bindings rather than names, so a repointed reference is caught.

#### AI-9.3.2: Unauthorized Retraining Pipeline Change Detection

**Description:** Alert on every difference the integrity check reports that no approved change request accounts for, name the identity and interface that produced it, and suspend the next retraining cycle until the difference has been dispositioned.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(2) (partial) mapping. Suspend the next cycle rather than halting a running one. Record the interface a change arrived through alongside the identity, and read alert volume as a measure of how often the reviewed path is bypassed.

### AI-9.4: Production Abuse Monitoring

**Description:** The serving layer already detects extraction campaigns, enforces its consumption ceilings, screens content, and rejects malformed input. However, each of those controls sees only its own signal about its own caller, which is not what someone deciding whether the program is under attack needs to look at. Correlate the abuse findings those controls emit into one production view keyed to the calling principal rather than to the detector that fired, and alert the security organization on the aggregate patterns no single detector's own threshold reaches. Nothing is re-detected and no incident is worked here, since what this outcome adds is the picture and the handoff.

**NIST Control Mapping:**

- **SI-4(12) (partial):** claimed partial for alerting the security organization when correlated serving-layer activity meets escalation criteria. SIEM Capabilities holds the program-wide slice.
- **SI-4(16) (partial):** claimed partial for correlating serving-layer monitoring output, while Correlated Threat Detection and Analytics holds correlation across the rest of the estate.
- **Declined:** no SI-4 base is claimed, since this outcome monitors nothing itself, as Unified Vulnerability Dashboard reasoned for RA-5. SI-4(7) stays with Extraction Abuse Monitoring. AU-6 and AU-6(3) are the Operate pillar's SIEM territory. IR-4, IR-5, and IR-6 belong to the Response focus area, which handles what this outcome hands over.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** the serving-stage basis set out under Model Drift Detection and Alerting applies.
- **Air-Gapped/Isolated:** included, with correlation inside the boundary and escalation to the local security organization.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the serving controls whose findings are ingested.
- **Application and Service Account Identity:** the calling principal the correlation is keyed to.

**Security Impact:** Moderate because every detection and every enforcement action this outcome consumes is held with its own mapping at the serving layer, and what is added is the aggregate view and the escalation those outcomes would otherwise leave unrouted.

#### AI-9.4.1: Production Query/Usage Pattern Abuse Monitoring

**Description:** Ingest the findings the serving layer's extraction detector, quota enforcement, content filter, and input validation emit into one store keyed to the calling principal, and correlate them into the aggregate abuse patterns that no single detector's threshold reaches.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(16) (partial) mapping. Key correlation to the principal and up to the owning organization, since a caller just under every threshold shows up only in one combined row. Ingest each detector's verdict without re-scoring it.

#### AI-9.4.2: Abuse Finding Escalation and Response Workflow

**Description:** Define the aggregate patterns and severities that escalate to the security organization, alert on them from the correlation store, and hand each escalated finding to the program's incident process with the serving-layer evidence attached.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(12) (partial) mapping. Write escalation criteria in advance and record them with the program's thresholds. Hand over the evidence with the alert, including query history, filter hits, and quota events. The response belongs to the Operate pillar, so this activity ends at the handoff.

### AI-9.5: Canary Prompt Testing

**Description:** Every other control in this capability reads real traffic and can therefore only report on what real traffic happened to exercise, which leaves the program no way to ask the fielded model a question whose answer it already knows. Run a versioned suite of fixed canary inputs against the production serving endpoint on a recurring cadence, compare each response against the behavior recorded for it, and alert and trigger rollback when the comparison fails. A model silently swapped for another version, a guardrail switched off during an outage and never restored, and a system prompt edited in place all present identically to a monitor watching only production requests, and all three fail a canary on the next run.

**NIST Control Mapping:**

- **SI-6 (partial):** claimed partial for periodically verifying that the serving path's guardrail and behavioral functions still work, with alert and rollback on failure. Coverage is the model serving portion, beside the Device and Infrastructure focus area's boot-time health attestation.
- **Declined:** SI-6(2) addresses distributed testing across systems, and SI-6(3) adds less than the base's alert element. SI-4 rests on real traffic. CA-8 and SA-11 belong to the Application focus area and pre-deployment validation. CP-10(4) and CP-12 are invoked, not rebuilt, from Rollback/Kill-Switch Mechanism.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the serving-stage basis set out under Model Drift Detection and Alerting applies.
- **Cyber-Physical System (OT/ICS):** included, with canaries as fixture inputs of known label.
- **Air-Gapped/Isolated:** included, with the suite and expected results carried in as transfer items.

**Affected Components:**

- **AI Interface/Inference Endpoint:** the production endpoint the canaries run against.
- **Application/API:** the request path canaries must pass through to test the scaffolding.

**Security Impact:** Moderate

#### AI-9.5.1: Canary Prompt Suite Execution Against Production Model

**Description:** Execute a versioned suite of fixed canary inputs with recorded expected behavior against the production serving endpoint on a defined cadence, sending them through the same path a real caller takes, and record each response against its expectation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-6 (partial) mapping. Send canaries through the production request path so the prompt, retrieval, filters, and routing are tested. Include known-answer, must-refuse, and marker inputs. Tag canary traffic out of drift monitors and retraining, and restrict access to the suite.

#### AI-9.5.2: Canary Test Failure Alerting and Rollback Trigger

**Description:** Define which canary failures raise an alert and which trip the rollback or kill switch, and wire those conditions directly to the mechanism Model Serving built rather than to a notification somebody has to answer.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alert-and-respond element of the outcome's SI-6 (partial) mapping. Trigger on repeated failure and write expectations as behavioral properties. Send a failed refusal canary to rollback and a slipping functional canary to retraining. Make sure the kill switch can be invoked from an automated trigger.

### AI-9.6: Trusted Model Registry Source Validation

**Description:** Every gate this focus area installs stands between a candidate model and the registry channel that serves it, and all of them are bypassed the moment a serving host loads weights from somewhere else. Resolve the registry and artifact digest behind every model a serving platform has loaded against the program's approved model registries on an ongoing basis, and alert when a model resolves to a source outside that list or to no recorded source at all. A hand-copied checkpoint, a public hub download pulled during a debugging session, and a fine-tune promoted straight out of a notebook are all fully functional models that passed no certification whatever.

**NIST Control Mapping:**

- **SR-4 (partial):** claimed partial for monitoring that the model a serving platform actually loaded still has its recorded provenance. Trusted Registry ConMon Report holds the container image slice.
- **CM-8(3) (partial):** claimed partial for detecting a model loaded from an unapproved source, the half Model Registration and Inventory Logging reserved. Host and application inventories cannot see it.
- **Declined:** CM-8(2) belongs to Model Registry Hygiene Report, and CM-8 and CM-8(1) to the certification gate. CM-14 is not claimed, since a validly signed public checkpoint is still this outcome's finding, and signature checks belong to Training Artifact Signing.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** the serving-stage basis set out under Model Drift Detection and Alerting applies.
- **Air-Gapped/Isolated:** retained, since the enclave mirror is checked the same way and hand-carried checkpoints are the bypass to catch.

**Affected Components:**

- **Self-Hosted Model:** the loaded version whose registry and digest are resolved.
- **Artifact/Model Registry:** the approved registries a loaded model must trace back to.
- **Compute:** the serving hosts where the loaded artifact actually resides.

**Security Impact:** High because a model loaded outside the approved registry has bypassed artifact scanning, signing, validation, and the entire certification capability in one step without failing any of them.

#### AI-9.6.1: Model Registry Source Validation

**Description:** Resolve the registry host and artifact digest behind every model version a serving platform has loaded against the program's list of approved model registries on an ongoing basis, and record each result against the deployment it describes.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping and the detection half of its CM-8(3) (partial) mapping. Resolve by digest, not by name or version label. Check what the process actually loaded rather than the manifest. Record explicit decisions for mirrors, caches, and vendor endpoints, and confirm any admission control on model source is on in every namespace.

#### AI-9.6.2: Non-Trusted Model Source Usage Detection and Alerting

**Description:** Alert the security organization whenever a loaded model resolves to a source outside the approved list or to no recorded source at all, identifying the artifact digest, the serving host or namespace, and the identity that deployed it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(3) (partial) mapping. Treat an unresolvable source as an unknown artifact in production. Use the deploying identity to tell a broken promotion path from a person's action, route alerts to the security organization, and decide repeat suppressions in the approved list.

### AI-9.7: Model Registry Hygiene Report

**Description:** Model registries fill faster than container registries do, since a retraining cadence produces a new deployable version whether or not anyone asked for one, and every superseded checkpoint stays loadable indefinitely. Identify the model versions no deployment, rollback target, or open evaluation references and that have passed the program's retention window, remove them together with the signatures, AI-BOMs, and evaluation artifacts bound to them, and report standing conformance against the retention rules. The rollback depth the kill-switch mechanism depends on is a minimum the cleanup has to respect, because the version an operator reverts to is the oldest thing an age-based rule reaches for first.

**NIST Control Mapping:**

- **CM-8(2) (partial):** claimed partial for keeping the model inventory current by detecting versions nothing references, the half Model Registration and Inventory Logging reserved. Trusted Model Registry Source Validation holds CM-8(3).
- **CM-2(3) (partial), SI-12 (partial):** claimed partial as the model-artifact counterparts of Registry Hygiene Report's build-artifact slices. CM-2(3) keeps a defined rollback depth, and SI-12 manages registry retention and removal.
- **Declined:** SI-12(3) and MP-6 are not cited, since sanitization is the Data focus area's subject and removal here is ordinary deletion.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** the serving-stage basis set out under Model Drift Detection and Alerting applies.
- **Air-Gapped/Isolated:** included, with reachability computed inside the boundary.

**Affected Components:**

- **Self-Hosted Model:** the stored versions evaluated for reachability, retention, and rollback depth.
- **Artifact/Model Registry:** the registry reported on, with stale versions removed alongside their signatures, AI-BOMs, and evaluations.

**Security Impact:** Low on the same reasoning, since a model version left in the registry is not thereby fielded, and the certification gate and the source validation stand between the two. It is not negligible either, because an orphaned checkpoint carries whatever training data it memorized and whatever unpatched serialization format it was written in for as long as it is retained, and nothing scans what nothing references.

#### AI-9.7.1: Stale/Orphaned Model Version Detection and Cleanup

**Description:** Identify the model versions that no serving deployment, rollback target, or open evaluation references and that have passed the retention window, and delete them on a scheduled basis together with the signatures, AI-BOMs, and evaluation artifacts bound to them.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(2) (partial) mapping and the disposal half of its SI-12 (partial) mapping. Compute reachability from what serving platforms report loaded. Mark lineage records for a removed version rather than dropping them, and remove the version with its signature, AI-BOM, evaluation report, and model card as a set.

#### AI-9.7.2: Model Registry Retention Policy Compliance Reporting

**Description:** Report model registry contents against the program's documented retention rules, showing which model families exceed their window, which have fallen below the minimum rollback depth, and what was removed in the period.

**Control Type:** Documentation

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(3) (partial) mapping. Set minimum rollback depth from the certification gate's rollback and kill-switch expectations. Set retention per model family, and report removals alongside remaining contents so a deleted dependency is visible.

### AI-9.8: Model Decommissioning and Disposal

**Description:** A model retired without a closing event leaves its weights loadable, its embeddings queryable, and its service credentials live long after anyone is accountable for them, and the risk that record carries does not end when traffic to the model stops. Define the disposal method required for each asset class a fielded model accumulates by the classification it carries, and maintain a per-model inventory of exactly which assets a decommission event has to reach. Execute that inventory against the sanitization and teardown mechanisms the program already fields, and coordinate the equivalent action with a vendor for a model the program does not itself host. Close the event with a verified, signed completion record rather than a registry entry nobody updates.

**NIST Control Mapping:**

- **SR-12 (partial):** claimed partial for disposing of a whole retired model, inventorying every asset class, and verifying closure. Hardware and Firmware Provenance Verification holds physical components. For vendor-hosted models, this means contractual notice and retained deletion confirmation.
- **Declined:** SI-12(3) and MP-6 stay with Media Sanitization and Destruction Procedures, which this outcome invokes. Model Registry Hygiene Report handles scheduled cleanup, while this outcome runs on a deliberate decommission decision.

**Deployment Type:**

- **Cloud:** included mainly for vendor-hosted models retired through contractual coordination.
- **On-Premises, Hybrid:** included, with the program holding the weights, media, and infrastructure directly.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** included on the basis Rollback/Kill-Switch Mechanism records, including fielded edge devices.

**Affected Components:**

- **AI/ML System:** the retired model as a whole, where the decision, inventory, and completion record are written.
- **Vector Store/Embedding Index:** the embedding stores that stay queryable unless decommissioning reaches them.
- **Artifact/Model Registry:** the entry marked decommissioned and the artifact removed through the hygiene cleanup path.

**Security Impact:** High rather than the Low rating Model Registry Hygiene Report carries, because what this outcome disposes of is the asset itself rather than a pointer to it still standing behind a certification gate, and a decommissioned model's weights, embeddings, and credentials left intact are indistinguishable from a fielded model's to whoever eventually finds them.

#### AI-9.8.1: Model Disposal Policy and Vendor Coordination Requirements

**Description:** Define, by the classification it carries, the disposal or destruction method required for each asset class a fielded model accumulates, including weights, training data, embeddings, inference logs, cryptographic keys, and SBOM records, then define the contractual notification, deletion confirmation, and evidence-retention requirements the program holds its providers to for a vendor-hosted or third-party API model, and document the policy in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the disposal-decision element of the outcome's SR-12 (partial) mapping. Mirror Media Sanitization and Destruction Procedures' method-by-classification structure. Write deletion confirmation and evidence retention into vendor agreements through Contract Security Requirements.

#### AI-9.8.2: Per-Model Disposal Asset Inventory

**Description:** Maintain, as a field on each model's record in the authoritative inventory, the specific weights, dataset versions, embedding stores, credentials, log locations, and SBOM references a decommission event for that model would have to reach, and review the field at the model's annual registry review.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, since the CM-8 (partial) inventory obligation stays with Model Registration and Inventory Logging, whose record it extends with a disposal asset list. Review the list annually so it is complete before a decommission event.

#### AI-9.8.3: Model Decommissioning Execution and Verified Completion Record

**Description:** Execute the disposal inventory against the program's sanitization, key-destruction, and resource-teardown mechanisms for a self-hosted model, or obtain and retain the vendor's deletion confirmation for a vendor-hosted model, verify by storage scan and key-management review that no asset the inventory named survives, and produce a completion record signed by the model owner and the ISSO that updates the registry entry to a decommissioned status.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the verification and closure element of the outcome's SR-12 (partial) mapping. Invoke Media Sanitization and Destruction Procedures, Resource Decommissioning Governance, Key Lifecycle Automation, and Secrets and Credentials Protection against the assets Per-Model Disposal Asset Inventory named. Verify by scan, and sign the completion record, which Model Registry Hygiene Report then reads.

### AI-9.9: Operational Adversarial Re-Testing

**Description:** A model certified against last quarter's attack techniques has not been tested against this quarter's, and a provider can change a managed foundation model under a fielded use case without any release by the program. Re-execute the applicable Validation and Continuous Delivery suites against each fielded model on a cadence its assurance level sets, and out of cycle when the provider changes the model, an agent's configuration changes, or a suite gains new techniques. Hold each result to the same thresholds the model was certified against, and send a result below its minimum into re-assessment rather than into a backlog.

**NIST Control Mapping:**

- **CA-7 (partial):** claimed partial for continuing measurement of a fielded model's adversarial resistance against its certified thresholds. The Manage pillar's Continuous Monitoring Plan (ConMon) records this cadence among its frequencies.
- **RA-5 (partial):** claimed partial for the fielded model's susceptibility to published attack techniques, re-run when suites gain new techniques. AI Dependency Vulnerability Scanning holds training dependencies.
- **Declined:** SA-11 is pre-certification developer testing. SI-6 stays with Canary Prompt Testing's known-answer checks. CA-8 is not claimed, since these suites are automated. RA-5(2) stays with Endpoint Detection.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the serving-stage basis set out under Model Drift Detection and Alerting applies.
- **Air-Gapped/Isolated:** included, with suites and corpus updates carried in as transfer items.
- **Cyber-Physical System (OT/ICS):** included, usually evasion and out-of-distribution testing on a production-equivalent instance.

**Affected Components:**

- **AI Interface/Inference Endpoint:** the endpoint or production-equivalent instance the suites run against.
- **AI/ML System:** the registered artifact, for gradient-based evasion where the program holds the weights.
- **Application/API:** the request path, retrieval sources, and tools under test for a managed model.

**Security Impact:** Moderate, because nothing here blocks a deployment and Canary Prompt Testing catches the abrupt changes, but this is the only control that notices a provider-side model change eroding adversarial resistance gradually or a newly published technique working against a model already in service.

#### AI-9.9.1: Scheduled Adversarial Suite Re-Execution Against Fielded Models

**Description:** Re-run each fielded model's applicable jailbreak, prompt injection, adversarial evasion, and out-of-distribution suites on the cadence the AISP sets for its assurance level, against the production endpoint or a production-equivalent instance, and record each result against the model's certified thresholds.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping. Use a quarterly floor for lower assurance levels and monthly for higher, recorded in each AI Cyber T&E Plan. Use a production-equivalent instance with the same version, prompt, guardrails, retrieval, and tools where live scanning would affect operations. Tag scan traffic, skip poisoning tests here, and append results as dated addenda to the validation report.

#### AI-9.9.2: Out-of-Cycle Re-Testing on Model, Agent, or Suite Change

**Description:** Re-run the applicable suites at once when a provider changes a fielded use case's foundation model, an agent's configuration changes, or a suite gains new techniques, and submit each model or agent change to the Governance focus area's Security Impact Analysis (SIA).

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. Detect provider model changes from the API version identifier, Vendor Security Posture Monitoring's provider notices, and canary failures. An agent's configuration means its tools, memory design, orchestration, and input trust, including a tool that appears without a person adding it. Decide by assurance level in advance whether use continues during re-test.

#### AI-9.9.3: Operational Threshold Breach Re-Assessment

**Description:** Route any operational result below its minimum acceptable threshold into a formal re-assessment, decide with the ISSM under the AISP's shortfall rules whether the use case continues under compensating controls in the meantime, and notify the AO for the higher assurance levels.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the response element of the outcome's CA-7 (partial) mapping. Dispose of a breach by remediation, compensating controls, or acceptance through Risk Acceptance and Approval Log, deciding continued operation before root cause is known. A breach meeting Ongoing Authorization's reauthorization criteria is also a security impact analysis input.

## AI-10: AI/ML Security Planning

AI/ML Security Planning consolidates the secure-development determinations produced across the focus area's other capabilities, namely Scoping, Requirements, and Design, Development and Continuous Integration, Certification to Field, Model Serving, and Operations and Continuous Monitoring, into a single governing document. Without it, each capability's standards, criteria, and policy would stay scattered across separate outcomes. The ML-specific threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse and abuse scenarios, misconfiguration baseline, certification risk-scoring model, and disposal policy are all secure-development decisions in substance, even though different capabilities make them across the model lifecycle. The AI/ML Security Plan (AISP) is where they become one referenceable, AO-facing artifact. However, unlike the Identity focus area's Account Management Plan, this capability does not need its own compliance-verification outcome. Certification to Field's Validation Report Review, Model Card Review, and Risk Acceptance and Approval Log already check each candidate model against the AISP before it is certified, so a separate verification function here would only repeat their work.

### AI-10.1: AI/ML Security Plan (AISP)

**Description:** The AI/ML Security Plan (AISP) is the governing secure-development plan-type deliverable for the Artificial Intelligence focus area. Five capabilities hand their standards, criteria, and policy determinations to this single authoritative document rather than leaving them scattered across their own outcomes. Scoping, Requirements, and Design contributes the intake standards, privacy requirements, model selection criteria, component catalog, robustness criteria, threat taxonomy, and OT-adjacent risk gate. Development and Continuous Integration contributes the misconfiguration baseline and misuse/abuse scenarios, Certification to Field contributes release risk scoring, the robustness regression block, and the optimization catalog, Model Serving contributes third-party API data governance and agent memory scopes, and Operations and Continuous Monitoring contributes the disposal policy and the re-test cadence and shortfall rules.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed partial for the periodic-review clause, reviewing the whole AI/ML development process, standards, and tools as one package on a fixed cadence. Other outcomes such as Approved AI Component Catalog hold individual determinations, and the Application Security Plan (ASP) holds the conventional-software review.
- **Declined:** CM-9 belongs to the Configuration Management Plan (CMP), and PL-2 to the System Security Plan (SSP). SA-3 is not reopened, since AI Use Case Intake and Onboarding and the later capabilities hold its dimensions.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the AISP governs the whole program, independent of where any model is hosted.

**Affected Components:**

- **AI/ML System:** the model estate whose standards, criteria, and policy the plan consolidates.

**Security Impact:** Moderate

#### AI-10.1.1: AISP Development and Authoring

**Description:** Author the AI/ML Security Plan, consolidating the intake form and questionnaire, privacy requirements, model selection criteria, ML-specific threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse/abuse scenarios, misconfiguration baseline, certification risk-scoring model, third-party API data governance, agent memory scopes, re-test cadence, and disposal policy produced across the focus area's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent NIST Control Mapping claim, since the SA-15 (partial) claim rests on AISP Periodic Review and Revision. Author the AISP once the determinations it consolidates exist, such as AI-Specific Threat Taxonomy Adoption, Approved AI Component Catalog, Misconfiguration Policy Baseline and Gating, and Model Release Risk Scoring Definition.

#### AI-10.1.2: AISP Review and Approval

**Description:** Route the drafted AISP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent NIST Control Mapping claim beyond the outcome's. Fix distribution and modification rights at approval, since the AISP gathers approved-component criteria, robustness thresholds, and disposal policy in one place.

#### AI-10.1.3: AISP Periodic Review and Revision

**Description:** Review the AISP on a defined cadence and revise it to reflect changes in the program's ML threat landscape, approved-component and approved-optimization criteria, robustness testing scope, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) periodic-review claim. Review the consolidated plan as one package on a fixed cadence, and revise it as the determinations it consolidates change.

