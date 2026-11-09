# AI: Artificial Intelligence

Artificial Intelligence addresses the security of AI and ML systems across their full lifecycle, carrying the development-to-deployment discipline established for conventional software into risks that are specific to that class of system, whether the model behind it is a classically trained model, a fine-tuned or foundation-model-backed generative system, or an agentic system built on one. Threats such as data poisoning, model extraction, adversarial inputs, and membership inference are not covered by a conventional application security program, so this domain treats them directly, alongside the retrieval, tool-use, and prompt-borne risks that generative and agentic systems introduce. Its scope spans scoping and design, data engineering, experimentation, training pipeline security, validation, certification to field, continuous training, model serving, and operational monitoring. Data-engineering and training controls guard the integrity of training data and pipelines through poisoning detection, label and dataset lineage verification, and signed artifacts and AI bills of materials, while several controls inherit provenance and classification decisions from the Data domain rather than redefining them. Serving and validation controls protect the deployed model through input and output validation, extraction and abuse monitoring, jailbreak and prompt-injection testing, adversarial robustness testing, and red teaming. Operational monitoring then tracks model and data drift and sustains registry hygiene, closing the loop back to retraining when the model's behavior moves away from its validated baseline. Where an AI system acts autonomously on the program's behalf rather than only answering a request, the bounded, attributable identity that governs what it may do is an identity concern rather than a model concern, and lives in the Identity domain's AI Agent Identities rather than being redefined here.

The diagram below follows the domain's capabilities in the order stated above, one representative gate per capability rather than every leaf outcome. A new model passes through validation and certification before it is served; Continuous Training is drawn as the loop it is rather than as a stage a model passes through once, carrying a retrained candidate from operational monitoring back through validation and certification. Model Serving's own request path is detailed separately where that capability begins below.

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

Scoping, Requirements, and Design settles what an ML system is allowed to be before a dataset is assembled or a training run is launched: whose data may be used and under what privacy constraints, which model the program will build on and what is actually known about where it came from, how well that model has to hold up under adversarial pressure, and which ML-specific threats the design has to answer for. None of those questions gets asked about a use case nobody registered, which is why intake and onboarding comes first: it turns a request to build or repurpose a model into a recognized project, routed through the Manage pillar's AI/ML governance review, that owes the per-use-case work the outcomes after it define. Two prerequisites this capability depends on are inherited rather than restated here: every dataset entering an ML training or evaluation pipeline must carry a chain of custody back to its declared origin, and every such dataset must carry classification and sensitivity labels that are present and current before use, since a substituted or poisoned training set is an origin problem before it is a model problem and a model trained on mislabeled data inherits the wrong handling requirements for the rest of its service life. Both controls are defined and enforced in the Data domain, respectively under Data Provenance and Lineage Verification and Data Discovery, Labeling, and Classification, and are not restated as outcomes of their own here. No enforcement lives here: the pipelines, gates, and runtime protections that carry the remaining decisions out belong to Data Engineering and the capabilities that follow it.

### AI-1.1: AI Use Case Intake and Onboarding

**Description:** AI and ML carry a governance obligation ordinary software does not, and the request that starts an AI project has to reach that governance before a corpus is assembled rather than after a model is trained. Stand up a single submission path through which a data scientist or product owner proposes a new model or a materially new use of one the program already fields, capture the purpose, the accountable owner and sponsor, and the team's own account of the data, model sourcing, exposure, and autonomy involved, then route the submission into the Manage pillar's AI/ML governance process and hold the use case open until that review records its decision. Keep the record thin and the authority external: what is built here is the single engineering-facing path in and the handoff out, not the risk tiering or the approval that gates it. The provisional record it opens is not the authoritative model inventory entry either, which Model Registration and Inventory Logging writes at the certification gate once a specific trained model version exists to register.

**NIST Control Mapping:**

- **SA-3 (partial):** claimed partial for the project-initiation stage of the ML pipeline's own development lifecycle, a further slice of the claim the Application domain holds jointly across Capability Gap Identification and Planning and Application Intake and Onboarding, split by subject rather than by mechanism in the same way this domain's Deployment Risk Threshold Evaluation splits RA-3 and RA-7 from its Application-domain namesake. Those two outcomes scope their claim to conventional software and defer the remaining stages to the Application domain's later capabilities, whereas the lifecycle initiated here runs from scoping through data engineering, experimentation, development and continuous integration, validation and continuous delivery, certification to field, continuous training, model serving, and operations, a different sequence of stages performed by a different team against a different deployable unit, and a program doing both needs the claims tracked together before the control is treated as satisfied. The base control is cited for the reason Application Intake and Onboarding records: SA-3's enhancements address preproduction environment management, live operational data use, and technology refresh, none of which this outcome performs. The claim is split across two activities by which part of the control each carries: Intake Request Submission and Initial Use-Case Registration fills the security roles and responsibilities the control requires be defined and identified for a specific use case, and Governance Risk-Tier Routing and Review Board Submission is the point at which the program's risk management process first engages that use case, a cleaner fit for the control's risk-management-integration element than its Application-domain counterpart, which turns on an internal review with the PMO ISSE, because what happens here is a formal submission into a chartered governance process with a named membership and a gated decision.
- **Declined:** what this outcome does not hold bounds it as much as what it does. RA-2 and RA-3 are not claimed, everything the requesting team reports being self-declared and unverified rather than a categorization issued against the program's information-type definitions or an assessment of a candidate that does not yet exist, and PT-2, PT-3, and RA-8 belong to Privacy Requirements Definition, the outcome immediately after this one; the reasoning for each is recorded on the questionnaire activity. CA-6 is not claimed either, admitting a use case into the lifecycle not being an authorization to operate. Both the tiering method and the approval authority sit in the Manage pillar: its AI/ML Use Case Inventory (risk tiering) owns the risk tiering methodology and criteria and the inventory these submissions populate, and its AI/ML Governance Review Board owns the charter and the Use-Case Review/Approval Workflow that decides whether a use case proceeds.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five environments apply on the domain-wide basis set out under Privacy Requirements Definition, intake being administrative work performed before any hosting decision has been made.

**Affected Components:**

- **AI/ML System:** the ML use cases this front door registers, tiers, and routes, named at the system level because no model, dataset, or serving component of one exists yet to name more narrowly.

**Security Impact:** Moderate

#### AI-1.1.1: Intake Request Submission and Initial Use-Case Registration

**Description:** Establish a single submission path through which a data scientist or product owner proposes a new ML use case or a materially new use of a model the program already fields, recording the decision the model is meant to support, the named model owner and program sponsor accountable for its security, and the expected delivery timeline as a provisional use-case record, and document the intake form's required fields in the AISP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the roles-and-responsibilities dimension of the outcome's SA-3 (partial) mapping, since naming an accountable owner and sponsor is where the security roles the control requires the program to define get filled for a specific use case. A single path carries more weight here than it does for conventional software, because ML work characteristically begins in an analyst's notebook against data already on hand and can reach a fielded decision path without ever having looked like a project someone had to ask to start.

Registering a materially new use of a model the program already fields is deliberately in scope, since repurposing an existing model moves the privacy authority, the threat picture, and the governance tier without producing any new code to review.

#### AI-1.1.2: Self-Reported AI Risk and Data Profile Questionnaire

**Description:** Have the requesting team answer a short, fixed questionnaire covering the data sources and personal information the use case expects to consume, whether the model will be trained from scratch, fine-tuned, or obtained from an external publisher or hosted service, who will be able to reach the inference interface, and whether the output is advisory or acted on automatically, attach the answers to the intake record as self-reported, unverified input, and document the questionnaire's fixed content in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** RA-2 is deliberately not claimed: categorizing the system and its information types at the impact level is the Manage pillar's Security Categorization, and what is collected here is a requesting team's expectation rather than a categorization issued against the program's information-type definitions, the same basis on which the Data domain's Data Discovery, Labeling, and Classification and the Application domain's own intake questionnaire both decline the control.

RA-3 is not claimed either, the control being held twice in this domain already at granularities a pre-development declaration does not reach: Deployment Risk Threshold Evaluation holds the base for the assessment of a candidate model version at release, and Model Selection and Justification holds RA-3(1) for the supply chain assessment of an externally sourced model and its producer, and an unverified answer given before either a design or a candidate exists is neither of those.

PT-2, PT-3, and RA-8 are all held by Privacy Requirements Definition, the outcome immediately after this one, for the authority under which the information in scope may be processed, the purpose limits that determination carries, and the privacy risk assessment establishing which regimes and data categories are in scope; the data-sources answer collected here is the trigger for that work rather than a competing determination, and letting a checkbox stand as the authority finding would put the program's privacy position in the hands of whoever filled in the form. Marking the answers unverified on the record is what keeps a convenient early guess from being read months later as a settled fact.

This activity is Level 1, where the Application domain's equivalent questionnaire is Level 2, because its consumers here are mandatory rather than discretionary: Privacy Requirements Definition's Privacy Requirement Derivation from Data Classification and Regulatory Scope and AI Threat Modeling's Threat Model Creation at Design-Review Gate are both Level 1 and both start from these answers, and the Manage pillar's risk tiering has nothing to tier a submission against without them, so an omitted questionnaire stops mandatory downstream work rather than only aiming it less well.

#### AI-1.1.3: Governance Risk-Tier Routing and Review Board Submission

**Description:** Submit each completed intake record and questionnaire into the Manage pillar's AI/ML governance process for risk tiering and review board adjudication, and hold the use case open, with no data engineering or training work authorized to begin, until that review's decision is recorded against the intake record.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the risk-management-integration dimension of the outcome's SA-3 (partial) mapping, being the first point at which the program's risk management process engages a specific ML use case rather than the ML program in general. Two authorities are deliberately left outside it.

CA-6 is not claimed, on the reasoning the Application domain's Intake Review and Onboarding Approval records: admitting a use case into the lifecycle is not an authorization to operate, which remains the AO's under the authorization process the introduction's Relationship to RMF section describes. Neither is this activity the governance review board's approval decision, which belongs to the Manage pillar's AI/ML Governance Review Board and its Use-Case Review/Approval Workflow, adjudicated against a tier assigned by the criteria AI/ML Use Case Inventory (risk tiering) defines.

What is built here is the submission, the routing, and the hold: every use case reaching that board through one path, in a form it can tier, and nothing proceeding to data engineering while the decision is outstanding. Review turnaround is the design constraint that decides whether the path is used, since a board that answers in weeks is one teams route around by prototyping first and submitting afterward, which is the exact failure this outcome exists to prevent.

#### AI-1.1.4: Routing and Handoff to Scoping, Requirements, and Design

**Description:** On the recorded approval, have the intake tooling open linked, tracked items for the use case's Privacy Requirements Definition and AI Threat Modeling work, assign them to the named model owner, and carry the intake record, the questionnaire answers, and the assigned risk tier forward as their input.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no control claim of its own, being the mechanical consequence of the review board's decision rather than an independently control-bearing action, and it is Level 1 because a handoff that does not fire leaves the mandatory outcomes below it attached to nothing. It is tagged Automate for the tool-driven creation of the linked items, which replaces a notification someone has to remember to send and an expectation that a team will open its own security work: an approval that ends in an email is indistinguishable, a month later, from no intake at all.

Carrying the answers forward is what lets Privacy Requirement Derivation from Data Classification and Regulatory Scope and Threat Model Creation at Design-Review Gate start from the profile the team already gave instead of asking for it a second time, and the assigned tier travels with them because it is what sets how much rigor each is scoped to.

### AI-1.2: Privacy Requirements Definition

**Description:** Privacy Requirements Definition establishes what the program is permitted to do with personal information in an ML context, where the usual assumption that data can be deleted on request breaks down because a trained model retains what it learned from a record long after the record itself is gone. Determine the authority and purpose limits governing the personally identifiable information in scope, specify which de-identification, anonymization, or differential privacy techniques the training and inference paths must apply and at what parameters, and baseline the resulting requirement set under formal approval. Later capabilities implement these requirements; this outcome decides what they are.

**NIST Control Mapping:**

- **PT-2 (partial):** this is the first outcome in the framework to claim the PT family, and it is claimed here rather than in the Data domain because the privacy question an ML system raises is not the one conventional data handling answers: a record can be removed from a store, and what a model learned from it cannot. PT-2 is claimed partial for the determination of the authority under which the information in scope may be processed at all, citing the base control because the enhancements under it address data tagging and automated enforcement, mechanisms the Data domain's classification and ABAC outcomes provide rather than work this requirements outcome performs.
- **PT-3 (partial):** claimed partial for the purpose limits that authority determination carries, since data lawfully collected for one purpose is not automatically available to train a model serving another; the base control is cited on the same basis as PT-2.
- **RA-8 (partial):** claimed partial for the privacy risk assessment that establishes which regulatory regimes and data categories are in scope, and it has no enhancements in SP 800-53 Rev 5, so the base citation is already the maximum available specificity.
- **SI-19 (partial):** claimed partial for the de-identification requirement this outcome sets, covering the deciding half of the control; the applying half is carried by the Data Engineering capability's PII Detection and Redaction/Anonymization in Training Data, and the two are tracked together.
- **SI-19(4) (partial):** claimed partial for the removal, masking, or replacement of direct identifiers, on the same deciding-half basis and tracked with the same applying outcome.
- **SI-19(6) (partial):** claimed partial for the differential privacy parameters where the program elects that technique, likewise the deciding half rather than the applying one.
- **Declined:** data minimization is deliberately not claimed here: it is held by the Data domain's Data Minimization Requirement Definition under the DMP, and this outcome consumes that decision rather than issuing a competing one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every outcome in this capability is design-time reasoning that precedes and does not depend on the hosting decision, which is why all five environments are listed throughout, and the siblings below cite this basis rather than restating it.
- **Cyber-Physical System (OT/ICS):** included on that same domain-wide basis, and warranted on its own terms because ML models are routinely fielded to sensor, imaging, and autonomy stacks on or adjacent to control systems, where a computer vision model's training corpus carries identifiable imagery as readily as an enterprise dataset does.

**Affected Components:**

- **Base/Pretrained Model, Fine-Tuned Model:** both are tagged because the privacy requirements this outcome sets govern training data identically whether the program is training a model from scratch or fine-tuning one it already fields.
- **Object/File Storage:** the stores holding the training and evaluation corpora the de-identification, masking, and differential privacy requirements are written against.

**Security Impact:** Moderate, since the outcome sets requirements that Training Data Privacy Controls and Inference-Time PII Handling enforce, and Privacy-Attack Testing measures what reaches the weights whether or not the requirements were written down.

#### AI-1.2.1: Privacy Requirement Derivation from Data Classification and Regulatory Scope

**Description:** Determine which regulatory regimes and data categories apply to the datasets and inference inputs in scope, derive from the Data domain's assigned classifications a numbered set of privacy requirements the ML system must satisfy, and document the requirements in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PT-2 (partial), PT-3 (partial), and RA-8 (partial) mappings, and its cadence is triggered by a new data source entering scope or a change in the model's intended use rather than by a calendar.

Purpose compatibility is the question most often skipped: a dataset the program already holds and is already authorized to store is not thereby authorized to train a model serving a different mission, and settling that in writing costs far less before the training run than after it.

#### AI-1.2.2: Differential Privacy/Anonymization Requirement Definition

**Description:** Specify which de-identification technique applies to each data category in scope, whether removal or masking of direct identifiers, generalization, or differential privacy, state the parameters and the utility floor the chosen technique has to meet, and document the requirement in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19 (partial), SI-19(4) (partial), and SI-19(6) (partial) mappings. It is Level 2 as written and rises to Level 1 for any program whose tailored baseline includes SI-19 because the system processes personally identifiable information, since the technique decision is then a precondition for training rather than an improvement on it.

Stating a utility floor alongside the privacy parameter is what keeps the requirement enforceable: a privacy budget set without regard to the accuracy the mission needs gets relaxed under schedule pressure, and a budget no achievable model can meet is indistinguishable from no budget at all.

The technique named here is applied by the Data Engineering capability, so a parameter written without consulting the engineers who have to hit it is a requirement in name only.

#### AI-1.2.3: Privacy Requirement Sign-Off and Baseline

**Description:** Obtain approval of the completed privacy requirement set from the accountable authority and the program's privacy stakeholders, then place it under version control as the baseline that data engineering, training, and serving work is measured against.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Baselining carries more weight for privacy requirements than for most requirement classes, because a dropped one does not produce a defect that can be patched: a model trained on data it should never have seen has to be retrained from a clean corpus, and the cost of that discovery scales with how long the model has been in service.

Where the program has a privacy office or a designated privacy official, that reviewer is a required signatory rather than an optional one, since confirming the PT-2 authority determination is theirs to do.

### AI-1.3: Model Selection and Justification

**Description:** Model Selection and Justification records why the program is building on one particular model rather than another, and what it knowingly accepted in choosing it. Define the security criteria a candidate architecture, vendor, or pretrained checkpoint has to meet, assess each candidate against its supply chain exposure, its licensing terms, and what its producer discloses about training corpus and origin, then document the resulting choice and its residual risks for approval. A model adopted without this record leaves the program unable to answer, later, what it was relying on when it decided to trust the weights.

**NIST Control Mapping:**

- **RA-3(1) (partial):** claimed partial for the supply chain risk assessment performed on a candidate model, its producer, and its declared training corpus, a distinct claim from the base RA-3 mapping Deployment Risk Threshold Evaluation holds, which scores a candidate release of the program's own software rather than an externally sourced component.
- **SA-4 (partial):** claimed partial for the security functional and assurance criteria a candidate model must satisfy to be eligible, a separate slice from the Application domain's Security Requirements Definition claim under the same control, which produces those criteria for software the program specifies and has built rather than for a model it adopts; the base control is cited on the reasoning that outcome already records, its enhancements governing what a developer must deliver back rather than how criteria are specified.
- **SR-5(2) (partial):** claimed partial for assessing a model prior to selection, acceptance, or update, the same enhancement Dependency Review claims for software components in a manifest, split here by artifact class: a set of foundation model weights is not resolvable from a package index, exposes no dependency graph a scanner can walk, and is assessed against its producer's disclosures rather than its contents, so the two assessments share the enhancement and share nothing operationally, and both are tracked before it can be treated as satisfied.
- **SR-6 (partial):** claimed partial for the assessment of the model supplier itself, distinct from the assessment of the artifact, with the base control cited because SR-6(1) addresses testing and analysis of delivered elements rather than review of the supplier. Contractual flow-down of any of these criteria to a vendor belongs to the Manage pillar's third-party and supply chain governance rather than to this outcome.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five environments apply on the domain-wide basis set out under Privacy Requirements Definition, the selection record being design-time reasoning performed ahead of and independent of where the model is later hosted.

**Affected Components:**

- **Base/Pretrained Model, Foundation Model:** both are tagged because this outcome's selection criteria and risk assessment are performed against externally sourced pretrained or foundation checkpoints the program did not itself train.

**Security Impact:** Moderate rather than High because the record informs and constrains the choice without verifying anything itself, and the verifying function is held by Model Provenance and Integrity Verification.

#### AI-1.3.1: Model Architecture/Vendor Selection Criteria Definition

**Description:** Define, before candidates are shortlisted, the security criteria a model architecture, vendor, or pretrained checkpoint must satisfy to be eligible, covering disclosed training data, licensing terms, update and support commitments, and the evidence the producer is willing to provide, and document the criteria in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-4 (partial) mapping. Writing the criteria before candidates are on the table is the whole point, since criteria drafted after a team has already prototyped against a particular model reliably describe that model.

Evidence availability deserves to be an explicit criterion rather than an assumed one, because a great many capable models ship with no disclosed corpus, no signed artifacts, and no support commitment, and a program that discovers this after selecting one has already given up its leverage.

#### AI-1.3.2: Model Risk Assessment

**Description:** Assess each shortlisted model against its supply chain exposure, its license terms and the obligations those impose on derived models, and what its producer discloses about the origin and composition of the corpus it was trained on.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3(1) (partial), SR-5(2) (partial), and SR-6 (partial) mappings. Licensing is a security question here and not only a legal one, because several widely used open-weight licenses impose use restrictions and derived-model obligations that constrain what the program may field and to whom, and discovering that after fine-tuning is expensive.

An undisclosed training corpus is the normal case rather than the exception for foundation models, so the assessment records what the producer will and will not attest to and treats the unattested portion as accepted risk, rather than stalling on evidence that is not going to arrive.

#### AI-1.3.3: Selection Justification Documentation and Approval

**Description:** Record the selected model, the alternatives considered, the criteria each was measured against, and the residual risks accepted in choosing it, and route that record for the accountable authority's approval.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The alternatives considered are the part of the record that retains value over time: a justification naming only the winner cannot be reassessed when the chosen model is later found to carry a defect or its license changes, whereas one naming the runners-up and why they lost tells the program where to go next. This record is also the input to any later decision to replace the model, which is why it is versioned alongside the model rather than filed once at selection and forgotten.

### AI-1.4: Approved AI Component Catalog

**Description:** Model Selection and Justification vets a candidate publisher once, Trusted Model Registry Source Validation enforces which registries a model may load from, Trusted Internal Package Repository enforces which package sources a build may resolve against, and Data Poisoning Prevention and Detection enforces which registered sources a dataset may be ingested from, and none of the four is the single, standing, browsable answer to what the program has actually approved. Maintain that answer as one access-controlled catalog spanning model publishers, datasets, and libraries, each entry carrying its category, approval date, vetting date, approving authority, and next review date, define the vetting criteria per category and the ISSE ownership and cadence that keep it current, and hold open a time-bounded fast-track path that suspends and removes an entry between scheduled reviews when a critical finding demands it. The catalog is what the program's existing enforcement mechanisms read from; this outcome does not build a fifth one.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed partial as a sixth subject slice of a base control the framework already divides by what is being standardized, joining the Application domain's Secure Coding Standards and Build Hardening, which holds the fifth slice, and this domain's own sibling Model Optimization Governance, which holds the seventh; what this outcome standardizes is the AI-specific publisher, dataset, and library population that Secure Coding Standards and Build Hardening's own catalog activity, Approved Component and Paved-Road Template Catalog, does not reach, that activity's vetted library set being scoped to the conventional language-ecosystem packages Trusted Internal Package Repository resolves rather than to a model publisher or a training dataset. All seven are tracked together. The citation lands at the control's tool-options element because what this outcome produces is the list itself, maintained as one governed artifact with one owner, one set of vetting criteria per category, and one review cadence, rather than a mechanism that accepts or rejects against it.
- **Declined:** this outcome deliberately does not reopen any of the four enforcement claims it names in the Description: SR-4 and CM-8(3) remain Trusted Model Registry Source Validation's, SR-3 and SR-4(3) remain Trusted Internal Package Repository's, SI-10(5) remains Data Poisoning Prevention and Detection's, and RA-3(1), SA-4, SR-5(2), and SR-6 remain Model Selection and Justification's, each being a mechanism already spoken for rather than the standard this outcome supplies it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the listed environments match the union of the four mechanisms this catalog governs rather than any one of them alone, since a program vetting a publisher, a dataset, and a library is standardizing the same population those outcomes separately enforce against.

**Affected Components:**

- **AI/ML System, Third-Party Dependency (Embedded Library/Package), Artifact/Model Registry:** the three share one basis, being the union of the populations those same four mechanisms enforce against, one sub-value for each catalog category the vetting criteria are written per.

**Security Impact:** Moderate because the catalog directs what the program's existing enforcement will accept without enforcing anything itself, the same reasoning Secure Coding Standards and Build Hardening records for its own catalog activity; a program without this outcome still has all four enforcement mechanisms functioning, only against approval decisions made ad hoc and unrecorded rather than against one governed list.

#### AI-1.4.1: AI Component Vetting Criteria and Catalog Publication

**Description:** Define the vetting criteria for each component category, provenance, CVE history, and MITRE ATLAS results for a publisher, provenance, classification, and trust determination for a dataset, and CVE status, hash verification, and maintenance activity for a library, publish the resulting catalog in an access-controlled, authoritative location linked from the model registry, SBOM documentation, and the intake workflow, and document the catalog in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping, the published catalog being the standard artifact the control's tool-options element asks for. Criteria are written per category because the evidence each population can actually produce differs: a library publishes a changelog and a CVE history a scanner can read, a model publisher discloses training-corpus provenance at whatever depth it chooses to, and a dataset's trust determination rests on the Data domain's own provenance chain rather than on anything the component itself asserts.

Linking the catalog from the model registry, the SBOM, and the intake workflow is what keeps it from becoming a document nobody consults: an engineer choosing a library or a base model encounters the catalog at the point of decision rather than being expected to remember to check it.

Staff training on the catalog and its request process is delivered through the Manage pillar's Policy and Awareness capability's Role-Based Specialized Training rather than a parallel curriculum, the same arrangement the Operate pillar's Incident Response Team Structure and Training and this domain's own OT-Adjacent AI Prohibited Use Case Policy record for their own populations.

#### AI-1.4.2: ISSE Ownership and Review Cadence

**Description:** Assign the ISSE formal ownership of the catalog across all three component categories, define a minimum annual review cadence triggered additionally by a red team finding, a CVE disclosure, or a confirmed supply chain incident, and document each review's outcome in the program's governance decision-tracking record.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, assigning accountability for a standard the sibling activity already produces rather than establishing a second one. A catalog with three categories and no single owner accumulates the failure mode a shared spreadsheet always does, each category current where a team happened to care and stale everywhere else.

The trigger-driven reviews are what keep the annual floor from being the only occasion the catalog is touched, and recording them against the Manage pillar's Governance Decision/Action Item Tracking, the same discipline the Security Governance and Steering Committee established for the program's standing bodies, means a reviewer assembling the program's decision history finds catalog changes alongside every other governed decision rather than in a place invented for this one.

#### AI-1.4.3: Fast-Track Suspension and Removal

**Description:** Suspend a currently approved component immediately on a confirmed critical or high CVE, maintainer abandonment, or supply chain compromise, with the ISSE authorized to suspend pending ISSO confirmation within 24 hours, identify every affected deployment through an SBOM and model-registry cross-reference before finalizing removal, and update the enforcement mechanisms that read the catalog within the program's defined SLA.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, being the maintenance discipline the outcome's own guidance describes rather than a fifth enforcement mechanism: what changes when this activity runs is an entry in Trusted Model Registry Source Validation's approved-registry list, Trusted Internal Package Repository's upstream scoping, or Data Poisoning Prevention and Detection's registered-source list, each already carrying its own citation for the enforcement that follows.

The gap this activity closes sits between the annual review and the moment a critical finding actually arrives: a component found compromised the week after its review passed would otherwise wait up to a year to be removed, and the SBOM and model-registry cross-reference is what turns "remove it" into a scoped list of the deployments that have to be remediated rather than a decision made blind to its own blast radius.

A deployment that cannot be remediated inside the defined window is not left silently non-compliant; it is routed to the Risk domain's Risk Acceptance Process under a formal acceptance with a remediation deadline, the same disposition path Exploited-Vulnerability Closure Verification records for a vulnerability with no available fix.

#### AI-1.4.4: New Component Request Process

**Description:** Document the path by which a development or ML team requests a new publisher, dataset, or library for the catalog, naming the required fields, component name and category, use case, vetting evidence, and business justification, the review steps and their SLA, and the update the catalog and any dependent SBOM entries receive on approval, and document the resulting process in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, being the intake half of the standard the outcome's first activity publishes. A catalog with no request path is a catalog teams route around, since the alternative to a documented path with a stated SLA is an unapproved component reaching a pipeline the enforcement mechanisms then have to catch after the fact rather than before it.

Requests and their dispositions are tracked in the same record the sibling ISSE Ownership and Review Cadence activity reports from, so a pattern of repeated requests for the same unapproved component is visible to the reviewer deciding whether the criteria themselves need revising rather than the request.

### AI-1.5: Model Provenance and Integrity Verification

**Description:** Where Model Selection and Justification decides which model to trust, this outcome checks that trust against the bytes the program actually received. Validate that a pretrained or foundation model came from the publisher it claims and through the distribution path the program approved, and verify the artifact's hash or signature against the publisher's declared value before the checkpoint is loaded anywhere. Model weights are an executable-equivalent input to the systems that load them, so a checkpoint pulled from a public hub without either check is unreviewed third-party content admitted straight into the inference path.

**NIST Control Mapping:**

- **SI-7(15) (partial):** claimed partial because a model checkpoint is cryptographically authenticated before it is loaded, which is the enhancement's mechanism, split by artifact class from the container image claim Image Signing holds and from the hardware and firmware claim the Manage pillar's Hardware and Firmware Provenance Verification holds.
- **SR-4 (partial):** claimed partial for documenting and maintaining the provenance of an externally sourced model artifact, a fourth provenance slice alongside the three the Application domain's Development and Continuous Integration capability holds: SBOM Generation and Enrichment for what an artifact contains, Base Image Lineage Report for what it was built on, and Build Provenance and Attestation (SLSA) for how it was produced. The slice is distinct because a model's provenance question concerns a corpus and a training run the program did not perform and usually cannot inspect, not a build it controls. The tracked group is wider than that capability's three: the Application domain's Trusted Registry ConMon Report holds the registry-monitoring slice, this domain's AI-BOM Generation holds what a trained artifact is composed of and Trusted Model Registry Source Validation holds the source a serving platform actually loaded from, the Data domain's Data Provenance and Lineage Verification holds ingested data, and the Manage pillar's Hardware and Firmware Provenance Verification holds hardware and firmware components, for nine claimants framework-wide, all tracked together against the control.
- **SR-4(3) (partial):** claimed partial for validating that the received artifact is genuine and unaltered, the same enhancement Build Provenance and Attestation (SLSA) claims for the program's own builds, Trusted Internal Package Repository claims for a package fetched from a public index, and the Data domain's Data Provenance and Lineage Verification claims for validating an ingested record at the point it is consumed, split here by artifact class: the check runs against a publisher's declared digest or detached signature rather than against a builder identity the program's own pipeline asserted, and all four are tracked together.
- **Declined:** CM-14 is deliberately not claimed: preventing the installation of an unsigned component is enforcement this design-stage outcome specifies but does not perform, and the enforcing claims belong to the Experimentation capability's Signed/Hashed Reference Models and the Development and Continuous Integration capability's Training Artifact Signing, for models the program itself produces.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** both checks run wherever a checkpoint the program did not train is loaded, with Cyber-Physical System (OT/ICS) included on the domain-wide basis set out under Privacy Requirements Definition.
- **Air-Gapped/Isolated:** listed because both checks apply inside an enclave, with the caveat that a publisher's transparency log or revocation endpoint is unreachable there, so the trusted digest and public key have to be carried in and pinned as part of the artifact's approved import rather than resolved at verification time.

**Affected Components:**

- **Base/Pretrained Model, Foundation Model:** the externally sourced checkpoint classes whose publisher, distribution path, and declared digest are what these checks are performed against.
- **Self-Hosted Model:** the program-operated deployment of such a checkpoint, where verification runs before the weights are loaded into a training, evaluation, or serving environment.
- **Artifact/Model Registry:** the store the verified artifact and its recorded origin are held in and re-verified from at load.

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

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. The heading's qualifier is doing real work: this is provenance for models the program obtained rather than trained, and the lineage of models the program produces itself is tracked by the Experimentation and Development and Continuous Integration capabilities.

Naming the approved distribution path matters as much as naming the publisher, because the common failure is not a forged model but a legitimate one pulled from a mirror, a community re-upload, or a fine-tune of the original that carries the same name.

#### AI-1.5.2: Model Artifact Hash/Signature Verification

**Description:** Verify the model artifact's cryptographic hash or signature against the publisher's declared value before the checkpoint is loaded into any training, evaluation, or serving environment, and refuse the artifact on mismatch.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4(3) (partial) and SI-7(15) (partial) mappings, and it is tagged Automate because the check runs as an enforced step in the artifact intake and load path rather than as a comparison someone performs by hand at download time. Verifying at load rather than only at first download is what closes the interval in which a substituted file in a shared artifact store would go unnoticed.

Serialization format is a related exposure the hash does not address, since a checkpoint in a format that executes code on load is dangerous even when it verifies correctly; the program's approved formats are named alongside the verification requirement here, and the scanning that enforces them is held by the Development and Continuous Integration capability's Model Artifact Malware/Unsafe-Deserialization Scanning.

### AI-1.6: Robustness Requirements Definition

**Description:** Robustness Requirements Definition sets the standard a model has to meet under adversarial and degraded conditions, stated concretely enough that a later test can pass or fail against it. Derive the required robustness properties from the ML threat model and from how much the mission depends on the model's output being correct, then write the acceptance criteria and the testing scope that will demonstrate them. A model held only to accuracy on clean data has been measured against the one condition an adversary will not present it with.

**NIST Control Mapping:**

- **RA-9 (partial):** claimed partial for the criticality analysis that establishes how much the mission depends on a given model's output being correct, which is what sets the robustness bar; it has no enhancements in SP 800-53 Rev 5, so the base citation is already the maximum available specificity.
- **SA-15(1) (partial):** claimed partial because defining measurable quality metrics at the start of development and requiring evidence they are met is exactly what a robustness acceptance criterion is, applied to adversarial and degraded-input performance rather than to defect density. Both claims are partial on the same footing: this outcome writes the criteria and defines what testing must cover, while the testing itself is performed by the Validation and Continuous Delivery capability, whose Robustness Threshold Validation Against Acceptance Criteria consumes this baseline directly, and the two are tracked together before either control is treated as satisfied.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the criteria are written at design time and hold wherever the model is later trained, evaluated, and served.
- **Cyber-Physical System (OT/ICS):** included on the domain-wide basis set out under Privacy Requirements Definition, and it carries more weight here than elsewhere in this capability, since a robustness failure in a model driving a physical process has consequences a retraining cycle cannot undo.

**Affected Components:**

- **AI/ML System:** the model whose behavior under adversarial perturbation, distribution shift, and degraded input the criteria are written against.
- **Application/API:** the interfaces through which the perturbed and degraded inputs reach that model, which is what the defined testing scope has to exercise.

**Security Impact:** Moderate rather than High because the criteria constrain and enable testing without blocking anything themselves, the blocking function being held by the validation capability that tests against them.

#### AI-1.6.1: Robustness Requirement Derivation from Threat Model and Use Case Criticality

**Description:** Derive the robustness properties the model must exhibit from the threats AI Threat Modeling identified and from an assessment of how much the mission depends on that model's output being correct, and document the required properties in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) mapping and is the consuming half of a dependency on AI Threat Modeling, which owns the threats themselves and their quality. Criticality is the variable that keeps the requirement proportionate: a model ranking search results and a model classifying a target do not warrant the same robustness investment, and deriving both from one blanket standard either overbuilds the first or underbuilds the second.

#### AI-1.6.2: Robustness Acceptance Criteria and Testing Scope Definition

**Description:** State the measurable thresholds the model must meet under adversarial perturbation, distribution shift, and degraded input, define the attack classes, perturbation budgets, and datasets the robustness testing has to cover, and document the criteria and testing scope in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15(1) (partial) mapping. Naming the attack classes and perturbation budgets in advance is what makes a later test result interpretable, since robustness measured against an unbounded or unspecified attacker is a number with no meaning, and a model can be made to look robust by testing it only against the attacks it happens to resist.

The criteria are handed to the Validation and Continuous Delivery capability as its testing scope rather than re-derived there, which is why they are versioned with the requirements baseline.

### AI-1.7: AI Threat Modeling

**Description:** An AI or ML system's attack surface includes moves with no analogue in conventional software: an adversary who poisons a training corpus, reconstructs a model by querying it, crafts an input that flips its output, or infers whether a specific record was in its training set. Adopt a threat taxonomy that names these classes explicitly, require a threat model built on that taxonomy as a condition of passing design review, and convert every accepted finding into a tracked remediation item with a named owner. This outcome is the AI counterpart to the Application domain's threat modeling practice, scoped to the threats that practice's taxonomy does not reach rather than replacing it. Where the program fields AI systems that act on its behalf rather than only answering queries, the threats arising from that agency are modeled here, while the bounded, attributable identity constraining what such a system may do is the Identity domain's AI Agent Identities.

**NIST Control Mapping:**

- **SA-11(2) (partial):** claimed partial for the threat modeling of the ML system, a slice of the enhancement's threat modeling dimension alongside the two the Application domain holds: Application Threat Modeling covers conventional software and Threat Model Staleness Check covers the currency of those models, while this outcome covers threat classes neither reaches, since no application threat model built on STRIDE or PASTA produces a data poisoning or membership inference finding. Those three hold the threat modeling dimension and are tracked together; the enhancement's vulnerability analysis dimension is held separately by the outcomes that execute what a model implies, this domain's Training Pipeline Misuse/Abuse Case Testing for the training pipeline and the Application domain's API Security Testing through its Business Logic and Abuse Case Testing activity for conventional application workflows.
- **SA-15 (partial):** claimed partial for the documented ML threat taxonomy and the standard a completed ML threat model must meet, split by subject from the conventional-software process definition Application Threat Modeling holds, the policy-authoring process Policy-as-Code Evaluation holds, and the coding standard and build tool configurations that domain's Secure Coding Standards and Build Hardening holds under the same control.
- **SA-15(2) (partial):** claimed partial for the tracked path from an ML threat model finding to an owned backlog item, split by finding class from that enhancement's claim under Application Threat Modeling; all three splits are tracked together before the respective controls can be treated as satisfied.
- **Declined:** SA-15(8) is deliberately not claimed here: reuse of prior threat and vulnerability information is one practice the program runs across both taxonomies, Application Threat Modeling holds it, and ML models are added to that same repository rather than to a separate one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** threat modeling is design-time reasoning performed against the system's data sources, interfaces, and trust assumptions wherever it is later hosted.
- **Cyber-Physical System (OT/ICS):** included on the domain-wide basis set out under Privacy Requirements Definition.

**Affected Components:**

- **AI/ML System:** the model, its training pipeline, and any pretrained base it inherits trust from, which are what the AI-specific threat classes act against.
- **Application/API:** the query and inference interfaces whose reachability determines the extraction and inference surface a completed model has to account for.
- **Storage/Database:** the training corpus stores whose write paths are the poisoning surface, which the model has to identify along with who can influence them.

**Security Impact:** Moderate, because the outcome is an analysis that directs remediation without blocking anything itself, and the validation capability's attack-class suites test the same threat classes whether or not a threat model named them.

#### AI-1.7.1: AI-Specific Threat Taxonomy Adoption

**Description:** Adopt and document a threat taxonomy covering the AI-specific attack classes, including training data poisoning, model extraction, adversarial examples, membership and attribute inference, and model supply chain compromise, define what a completed AI threat model must contain, and document the taxonomy in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping. Adopting a published taxonomy such as MITRE ATLAS or the OWASP machine learning and large language model risk lists is preferable to authoring one, because a program-written taxonomy tends to enumerate the threats its authors already know and the value of the exercise lies in the ones they do not.

What a completed model must contain carries more weight than which taxonomy is named: an ML threat model has to identify the training data sources and who can influence them, the query interface and who can reach it, the trust placed in any pretrained base, and the consequence of a wrong output, or the design review has nothing to evaluate against.

#### AI-1.7.2: Threat Model Creation at Design-Review Gate

**Description:** Require a completed AI threat model built on the adopted taxonomy before an AI system passes design review, and require it to be revisited whenever the training data sources, the base model, or the exposure of the inference interface changes.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(2) (partial) mapping and is the point at which the practice becomes non-optional. Each re-review trigger is chosen because it moves the threat picture rather than only the model's performance: a new data source moves the poisoning surface, a swapped base model moves the supply chain surface, and a widened inference interface moves the extraction and inference surface.

Where an ML system is a component of a larger application, this model is reviewed at that application's design gate rather than at a separate one, so a team is not asked to attend two design reviews for one design.

#### AI-1.7.3: Threat-Model-Finding-to-Backlog Conversion

**Description:** Open a tracked backlog item for each accepted AI threat model finding, assigning it an owner, a severity, and a remediation target date before the design review is recorded as passed.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15(2) (partial) mapping. ML findings route to owners in more directions than their application counterparts do, which is the practical difference from the equivalent activity in the Application domain: a poisoning finding lands on the data engineering work, an extraction finding on whoever controls the serving interface, and a base model trust finding on the selection decision, so an unassigned finding here usually means the owner has not been worked out rather than that the finding is low severity.

Findings that change what the model must withstand, rather than how it is built, are also routed to Robustness Requirements Definition.

### AI-1.8: OT and Safety-Critical AI Governance

**Description:** A model that only produces a wrong answer in an IT context produces a physical consequence when the process it advises or drives is a valve, a control loop, or a safety interlock, and nothing else in this domain treats that difference as a first-class design constraint. Define and enforce, as a standing condition the AI/ML Governance Review Board applies at intake, the AI use cases prohibited outright in an OT or safety-critical environment, autonomous safety decisions, autonomous mission-critical control, and unsupervised process changes among them, require a dedicated risk assessment covering safety and mission impact alongside the domain's existing adversarial-risk and criticality determinations before any AI capability in or adjacent to that environment deploys, architect the boundary so no AI system has a direct actuation path into OT control, and enforce human authorization at that boundary for every consequential action, technically and without an override the AI system itself can exercise.

**NIST Control Mapping:**

- **AC-3(2) (partial):** claimed partial as a second, disjoint population from the Identity domain's AI Agent Identities, whose High-Risk Action Human Approval Gate holds the enhancement for an agent identity's own tool-calling actions and whose Deployment Type explicitly excludes Cyber-Physical System (OT/ICS), reserving that population to this outcome; what this outcome gates is broader than an agent's actions, reaching any AI-generated output, a recommendation, a classification, a generated command, that would actuate or materially change an OT or safety-critical process regardless of whether the AI system producing it is agentic. The two claims are tracked jointly and disjoint by population rather than by mechanism.
- **Declined:** the prohibited-use-case policy and the risk-assessment gate carry no independent citation of their own. PM-11 is not claimed: the policy is enforced through the Manage pillar's AI/ML Governance Review Board, whose existing approve, approve-with-conditions, or reject decision under that control already covers a use case this outcome's policy marks prohibited. SA-11(2), SA-15, SA-15(2), RA-9, and SA-15(1) are likewise not reopened, the risk assessment composing findings AI Threat Modeling and Robustness Requirements Definition already produce under them, adversarial risk from the first and mission-dependency from the second, and adding a safety-impact determination neither reaches; that determination is deliberately not defined here, physical safety consequence being assessed by the program's own systems-safety discipline, a systems-engineering function the SABER treats as outside its scope on the same basis the Operate pillar's Human-in-the-Loop Containment declines to claim it for OT incident response, so what this outcome requires is that the determination exist, be current, and gate the deployment decision, not that this outcome performs it. SC-7, SC-7(21), AC-4, and SC-7(5) remain the Network and Environment domain's IT/OT Zone and Conduit Segmentation's: the boundary itself, which network path an AI system's output may travel to reach an OT conduit, is that outcome's, and the architecture requirement here is the design-time counterpart the runtime gate enforces rather than a second boundary claim. What this outcome adds sits inside an already-permitted conduit: that the content crossing it, when it originates from an AI system, cannot actuate anything until a human has authorized it.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** Cloud and Hybrid are excluded on the same basis IT/OT Zone and Conduit Segmentation excludes them, the OT and safety-critical equipment this outcome governs running on-premises, air-gapped, or on cyber-physical networks rather than being cloud-hosted.

**Affected Components:**

- **Industrial Controller/SCADA:** the actuation path an AI-generated output would otherwise reach, which the boundary architecture separates and the human authorization gate mediates.
- **AI/ML System:** the producing side of that boundary, whose recommendations, classifications, and generated commands are what the gate holds until a person authorizes them.

**Security Impact:** High

#### AI-1.8.1: OT-Adjacent AI Prohibited Use Case Policy

**Description:** Define and maintain, for governance board approval, the AI use cases prohibited outright in or adjacent to an OT environment, autonomous safety decisions, autonomous mission-critical control, and unsupervised OT process changes among them, communicate the restrictions to OT and AI program staff, route every use case matching the list to rejection under the AI/ML Governance Review Board's existing decision workflow, and document the policy as one of the board's standing rejection criteria in the AI/ML Governance Charter.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, the enforcement mechanism it depends on being the Manage pillar's AI/ML Governance Review Board's Use-Case Review/Approval Workflow, which this policy supplies a standing rejection criterion to rather than a parallel approval body.

Staff communication and acknowledgment is delivered through the Manage pillar's Policy and Awareness capability's Role-Based Specialized Training, on the same basis the Operate pillar's Incident Response Team Structure and Training feeds that curriculum rather than building a second one; this activity's own deliverable is the list and its approval record, not the training content.

#### AI-1.8.2: OT-Adjacent AI Risk Assessment Gate

**Description:** Require, before any AI capability deploys in or adjacent to an OT environment and on a defined annual and trigger-driven cadence thereafter, a risk assessment composing the domain's existing adversarial-risk and mission-dependency findings with a current safety-impact determination from the program's systems-safety discipline, escalate a high-risk finding to the AI/ML Governance Review Board and the ISSO, link the completed assessment to the model's registry entry, and document the gate's trigger, composition, and escalation path in the AISP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, composing rather than re-performing AI Threat Modeling's adversarial-risk findings and Robustness Requirements Definition's mission-dependency determination, both already gated at design review under their own claims; what it adds is the mandatory trigger for this population specifically and the safety-impact determination neither of those outcomes reaches, sourced from the program's own systems-safety discipline rather than defined by this activity.

Re-assessment triggers on a material change to the OT environment, a model update or redeployment, a new integration point with an OT system, or a red team finding affecting an OT-adjacent control, the same event classes AI Threat Modeling's own re-review triggers name for the adversarial-risk half of the same picture.

Linking the assessment to the model registry entry is what the Artificial Intelligence domain's Model Registration and Inventory Logging record supports directly, its criticality field already reading from the mission dependency this outcome's own risk work documents.

#### AI-1.8.3: AI/OT Boundary Isolation Architecture

**Description:** Design and document the architecture separating AI decision-making functions from OT control paths, so that no path exists by which an AI system's output reaches an actuator without first passing through a human-authorized mediation point, produce a diagram of the boundary, require review and sign-off by the ISSO and the OT security lead before the architecture is fielded, and document the architecture in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, describing the architecture the outcome's AC-3(2) (partial) mapping enforces below rather than claiming a control of its own; the network conduit the architecture routes through remains governed by IT/OT Zone and Conduit Segmentation, and what this activity adds is the requirement that every such path terminate at a mediation point rather than at the actuator.

Reviewing the diagram against the fielded system rather than the design intent is what catches the ordinary failure mode, an integration added after the architecture review that reintroduces a direct path the original design excluded.

#### AI-1.8.4: OT-Adjacent AI Action Human Authorization Gate

**Description:** Technically enforce, at the integration layer between an AI system and any OT or safety-critical actuation path, a human authorization requirement for every consequential action the AI system's output would otherwise take effect, in a form the AI system itself cannot bypass or override, and log each authorization with the deciding individual's identity and a timestamp.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(2) (partial) mapping, enforcing the architecture the sibling activity describes as a technical control rather than a design intent; the gate sits at the mediation point that architecture requires, and an integration with no such point has failed this activity regardless of what the diagram shows.

The AI system cannot hold the credential that authorizes its own action, which is the property that makes the gate unbypassable rather than a setting the system could be manipulated into changing; the authorizing identity and timestamp are captured through the same attribution discipline the Identity domain's AI Agent Identities applies to its own gate, applied here to a broader population.

Testing this gate during security assessment means attempting to reach the actuator without triggering it, through a malformed request, a race condition, or a path the integration layer does not mediate, rather than confirming the gate exists; a control that has never been attacked from the AI system's own side is unverified.

## AI-2: Data Engineering

Data Engineering is where the decisions the preceding capability recorded stop being requirements and start being enforced, applied to the corpus itself as it is sourced, ingested, and staged for training. Its outcomes guard four properties of that corpus: that the samples come from origins the program has agreed to trust and carry no adversarially seeded content, that the labels attached to them are what a legitimate labeling process produced, that the personal information the privacy baseline restricted is transformed before a model can learn it, and that the exact dataset state behind any given training run can be identified afterward. All of it runs upstream of the training run, because a defect admitted at this stage is not repaired by anything the training, validation, or serving capabilities do later: it is fitted into the weights, and removing it means retraining from a clean corpus.

### AI-2.1: Data Poisoning Prevention and Detection

**Description:** A poisoned corpus yields a model that behaves correctly on everything an evaluator thinks to test and incorrectly on the one input the adversary selected, so training data has to be handled as untrusted input rather than as program data. Restrict ingestion to sources inside a declared trust boundary, screen candidate datasets for the statistical signatures that seeded or manipulated samples leave behind, and hold suspect samples out of the run instead of letting a scheduled retrain consume them. Detection alone is not the control here: the boundary that limits what can reach the pipeline at all is what makes the screening tractable. Keep this work distinct from the Validation and Continuous Delivery capability's Data Poisoning Testing, which measures how susceptible a trained model is to poisoning as an attack technique, and from the Continuous Training capability's Retraining Data Integrity Checks, which applies to the feedback data of an already fielded model.

**NIST Control Mapping:**

- **SI-7(1) (partial):** claimed for the integrity check Statistical/Anomaly-Based Poisoning Detection performs on a candidate corpus before it is admitted to a run, split by subject from the Device and Infrastructure domain's Endpoint File Integrity Monitoring, which carries the same enhancement for a host's file, directory, and registry surface; the two share the enhancement and share nothing operationally, and both are tracked together.
- **SI-7(5) (partial):** claimed for the automated quarantine and run-halt that follow a discovered integrity violation, an enhancement unclaimed elsewhere in the framework.
- **SI-10(5) (partial):** claimed for restricting training data ingestion to registered sources and approved serialization formats. It deliberately does not reopen the SI-10 base, which is already held at three runtime scopes, Single Sign on (SSO) for the federation assertions and protocol messages that establish a session, Web Application Firewall for edge request filtering, and API Security Testing for pre-deployment verification of an application's own validation: training data ingestion is a fourth and entirely separate input surface, arriving as bulk datasets on a pipeline schedule rather than as requests on a socket, and the enhancement's trusted-source-and-approved-format mechanism describes it more precisely than the base's general intent.
- **Declined:** SI-4 is deliberately not claimed despite the family's superficial fit: every SI-4 slice in this file monitors a live system for events and indicators as they occur, whereas this outcome inspects a static dataset at rest before it is used, and stretching the family to cover corpus screening would blur a distinction the Operate pillar depends on.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the ingestion trust boundary and the screening behind it apply wherever the program assembles a training corpus, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the domain-wide basis set out under Privacy Requirements Definition, which extends cleanly to this capability because training happens upstream of and independently of where the resulting model is fielded.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models trained on the screened corpus, which are what a seeded sample ultimately compromises.
- **Base/Pretrained Model, Fine-Tuned Model:** the ingestion trust boundary and poisoning screens this outcome enforces apply identically to a corpus feeding a from-scratch training run and one feeding a fine-tuning run.
- **Object/File Storage:** the dataset stores holding the staged corpora the screens run against and the quarantined samples they hold back.
- **Compute:** the ingestion and screening pipeline itself, which the approved-format restriction protects from a dataset that executes on load.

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

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping and is tagged Automate because the source check runs as an enforced condition in the ingestion path rather than as a review someone performs on a dataset request. It consumes rather than duplicates the Data domain's Data Provenance and Lineage Verification: that outcome establishes where a dataset came from, and this one decides which origins the ML pipeline will accept and enforces the decision.

Scraped and community-hosted corpora are the case worth deciding explicitly rather than by default, since a dataset anyone can contribute to is a source with no owner to hold accountable. Format restriction belongs here alongside source restriction because a dataset serialized in a format that executes code on load is a compromise of the pipeline itself before it is ever a poisoning question.

Admission is not a single accept-or-reject verdict: an approved source still carries a trust tier reflecting how its contents were curated, and a curated program-owned collection, a vetted partner feed, and an approved web crawl are not equally trustworthy even once all three are admitted. Hold data from different tiers in separately access-controlled stores, scope cleaning, deduplication, and transformation jobs so they never write lower-tier content into a higher-tier store, and route any proposal to promote data to a higher tier through an accountable approver. Without that separation, a change as small as rebalancing how much each tier contributes to a training mix can shift what a model learns while every individual record still passes its checks.

#### AI-2.1.2: Statistical/Anomaly-Based Poisoning Detection

**Description:** Screen each candidate corpus for the distributional, nearest-neighbor, and duplication signatures that seeded or manipulated samples produce, and flag the individual samples and clusters that fall outside the expected profile for adjudication.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping, and its cadence is driven by the assembly of a candidate corpus rather than by a calendar. It is Level 2 rather than Level 1 because the detection is probabilistic and a clean baseline is needed before any deviation means anything, whereas the source restriction its sibling performs is deterministic and is the mandatory floor.

A negative result is not evidence of a clean corpus: a well-constructed backdoor trigger can occupy a fraction of a percent of the samples and sit comfortably inside the expected distribution, which is why this screen is a second layer behind the trust boundary rather than a substitute for one.

#### AI-2.1.3: Poisoned Sample Quarantine and Retraining Trigger

**Description:** Hold flagged samples out of the training set automatically and fail the run rather than training on a corpus pending adjudication, and open a retraining decision for any already-trained model whose corpus a later screen finds contaminated.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(5) (partial) mapping, the automated-response dimension that separates a detection capability from a control. The backward-looking half is the one programs omit: excluding a sample from the next run does nothing about the model already serving traffic that learned from it, and answering which models those are depends on Dataset Lineage and Version Control's record of which snapshot fed which run.

Quarantined samples are retained rather than deleted, since a suspected poisoning attempt is evidence and its pattern is what tunes the screen that missed the rest of it.

### AI-2.2: Label Integrity Verification

**Description:** Labels are the supervision signal, so a corrupted label set teaches the wrong answer as effectively as a corrupted sample does, and it costs an adversary or an underperforming vendor considerably less to produce. Establish which labeling services, tools, and annotator populations the program accepts label output from and how their submissions are authenticated, then audit each labeled dataset for the schema violations, annotator disagreement, and class-level anomalies that degraded or manipulated labeling leaves behind. This is also the failure most likely to arrive without an attacker, since an annotation contract measured on throughput erodes quietly and the model absorbs the result either way.

**NIST Control Mapping:**

- **SI-10 (partial):** claimed for checking the validity of the label values entering the training pipeline, a fourth slice of the base control alongside Single Sign on (SSO)'s validity checking of a received federation assertion or token, Web Application Firewall's edge request filtering, and API Security Testing's pre-deployment verification, all four tracked together. The base is cited rather than an enhancement because SI-10(5) is held by the sibling outcome Data Poisoning Prevention and Detection for the source-and-format dimension of the same ingestion path, and none of the remaining enhancements, which address manual override, error resolution, predictable behavior, timing interactions, and injection prevention, describe semantic label validity more precisely than the base's check-the-validity-of-information-inputs intent.
- **SR-6 (partial):** claimed for the assessment of an external labeling supplier, a second slice alongside the model-supplier assessment Model Selection and Justification holds, with the base cited for the reason that outcome already recorded, SR-6(1) addressing testing and analysis of delivered elements rather than review of the supplier.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** vetting the labeling source and auditing what it returns applies wherever the program has a labeled corpus assembled, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models that take the label set as their supervision signal and absorb its errors as learned behavior.
- **Base/Pretrained Model, Fine-Tuned Model:** label integrity applies the same way to a labeled corpus assembled for training from scratch as to one assembled for fine-tuning.
- **Object/File Storage:** the stores holding the labeled datasets and their annotation records, which the schema, disagreement, and class-distribution audits run against before release.

**Security Impact:** Moderate rather than High because most label corruption degrades measured accuracy in ways evaluation surfaces on its own, whereas the targeted case designed to survive evaluation is a poisoning pattern the sibling outcome screens for; the two screens run over the same corpus and neither subsumes the other, since one asks whether a sample belongs and the other whether its label does.

#### AI-2.2.1: Labeling Source/Pipeline Trust Verification

**Description:** Establish which labeling services, tools, and annotator populations the program accepts labels from, assess each external labeling supplier against the program's supply chain criteria, and authenticate label submissions to the source that produced them.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-6 (partial) mapping. Outsourced and crowdsourced annotation is the normal case for anything at corpus scale, which puts an anonymous, high-turnover population in direct control of what a model is taught, and the assessment records what the supplier will attest to about its annotators and its own access controls rather than assuming an answer.

Authenticating the submission path matters as much as vetting the supplier, because without it a relabeling performed by an unauthorized party is indistinguishable from a legitimate correction, and label edits arrive continuously in a way the original delivery does not.

#### AI-2.2.2: Label Consistency/Anomaly Auditing

**Description:** Audit each labeled dataset for values outside the declared label schema, disagreement between annotators on the same item, and class distributions that deviate from the expected baseline, and return the failures for relabeling before the dataset is released to training.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping and is tagged Automate because the audit runs as a gate on dataset release rather than as a sampling review an engineer performs by hand. Overlapping a portion of items across annotators, and seeding a holdout of items whose correct label is already known, are what make disagreement and degradation measurable at all; an audit run only against the delivered labels can find schema violations but cannot find a labeler who is consistently and confidently wrong.

Class distribution deviation is the cheapest of the three signals and the one most likely to catch a label-flipping attempt, since flipping enough labels to move a model's decision boundary also moves the class balance it was expected to have.

### AI-2.3: Training Data Privacy Controls

**Description:** The privacy requirements baselined during design take effect here, at the point where records become training inputs and remain recoverable only until the weights are fitted. Apply the de-identification, masking, generalization, or differential privacy technique that baseline assigned to each data category before a corpus reaches a training run, and restrict the raw, pre-transformation stores to the narrow population with a demonstrated need to work with unredacted records. Those raw stores are the highest-value target in the pipeline, since they hold the originals of everything every downstream consumer only ever sees transformed.

**NIST Control Mapping:**

- **AC-3(11) (partial):** claimed for restricting access to the repositories holding raw, pre-transformation training data as a designated information type, which is the enhancement's exact mechanism, and it is the first AC-3(11) claim in the framework, distinct from AC-3(2) held by AI Agent Identities, AC-3(7) held by the privileged and non-privileged access control outcomes, and AC-3(13) held by Adaptive, Risk-Based Access Control.
- **SI-19 (partial):** the applying half of the joint claim Privacy Requirements Definition opened from the deciding side, partial for the de-identification actually performed: that outcome determines which technique and which parameters apply to each data category, and this one executes them against the corpus.
- **SI-19(4) (partial):** partial for the removal, masking, or replacement of direct identifiers as executed, on the same joint basis.
- **SI-19(6) (partial):** partial for the differential privacy mechanism applied at the parameters the baseline set. Across all three SI-19 citations neither outcome is independently sufficient, and both are tracked together before any of them can be treated as satisfied.
- **Declined:** AC-6 is deliberately not reopened: the framework's least-privilege joint claim governs which entitlements a principal holds in general, whereas the claim here is the designation of a specific repository class as restricted, which is what AC-3(11) addresses. SC-28 is likewise not claimed, encryption of these stores at rest being the Data domain's, and the detection patterns and sensitivity labels this outcome's scanning consumes come from that domain's DLP and classification tooling rather than from a second stack fielded here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** records are transformed and their raw stores restricted wherever the program stages data for training, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection, and it is not a marginal case: imagery and telemetry captured from a fielded sensor carry identifiable content as readily as an enterprise dataset does.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models that would otherwise fit unredacted records into weights from which they cannot be separated again.
- **Base/Pretrained Model, Fine-Tuned Model:** the redaction and anonymization this outcome executes against the corpus apply the same way regardless of whether the resulting training run is from scratch or a fine-tune.
- **Object/File Storage:** the raw, pre-transformation repositories and the transformed corpora derived from them.
- **Identity Lifecycle and Governance:** the named population permitted to work with unredacted records is designated and re-attested here, even though the entitlements themselves are issued and revoked through the Identity domain's lifecycle outcomes.

**Security Impact:** Moderate, since the Data domain's access controls already protect the raw stores, and Privacy-Attack Testing and Output Validation stand between a model that memorized records and the field.

#### AI-2.3.1: PII Detection and Redaction/Anonymization in Training Data

**Description:** Scan each dataset entering the training pipeline for the personal information categories the privacy baseline identified, and apply that baseline's assigned redaction, masking, generalization, or differential privacy technique to each category before the dataset is released for training.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19 (partial), SI-19(4) (partial), and SI-19(6) (partial) mappings and closes the applying half of the joint claim with Privacy Requirements Definition's Differential Privacy/Anonymization Requirement Definition, which selected the technique and set the parameters this activity has to hit. The transformation runs before the first copy into any training store rather than on the way out of one, because a redaction applied downstream leaves the untransformed original sitting in whatever intermediate storage the pipeline used to get there.

Free text, imagery, and audio are where detection degrades: pattern matching finds a structured identifier reliably and finds an identifying description or a face in the background of a training image far less so, so the residual is recorded as accepted risk against the baseline rather than reported as full coverage.

#### AI-2.3.2: Access Control on Raw Training Data Stores

**Description:** Restrict access to the raw, pre-transformation training data repositories to a named minimum population with a documented need for unredacted records, and re-attest that population on a defined cadence.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(11) (partial) mapping. The entitlements themselves are issued and revoked through the Identity domain's lifecycle outcomes rather than through a mechanism built here; what this activity owns is designating the raw stores as a restricted information type and deciding who may be near them.

Broad exploratory access for the data science team is the failure this addresses, since access granted for a legitimate feature-engineering question rarely gets removed when that question is answered, and the population with standing access to unredacted records drifts upward until it is indistinguishable from the whole program. It is not tagged Automate because standing access enforcement is configuration of the access control plane rather than a pipeline-integrated gate that replaces a manual review.

### AI-2.4: Dataset Lineage and Version Control

**Description:** Reproducing a training run a year later requires the exact dataset state that fed it, not the source it was drawn from, and those two stop being the same thing the moment the source is updated. Snapshot each dataset immutably at the state a training run consumes it, identify the snapshot by its content, and record which snapshot fed which run so any fielded model traces back to the precise data it learned from. This is deliberately narrower than data provenance, whose chain of custody back to a declared origin the Data domain's Data Provenance and Lineage Verification owns and this capability inherits rather than restates: provenance answers where a dataset came from, and this outcome answers which frozen state of it produced a specific set of weights, a binding that does not exist until an ML pipeline consumes the dataset.

**NIST Control Mapping:**

- **AU-10(1) (partial):** claimed for binding the identity of the producing source and pipeline run to the snapshot at a strength sufficient to make the association non-repudiable. The enhancement is available precisely because the Identity domain's AI Agent Identities cites AU-10 at the base level for agent action attribution and records that its enhancements narrow to binding an information producer's identity to produced data, which is not that outcome's subject and is exactly this one's; the two are different subjects under one family rather than a shared slice.
- **AU-10(2) (partial):** claimed for the means by which an authorized reviewer later determines and validates that binding, available on the same basis.
- **Declined:** SR-4 is deliberately not claimed: the dataset slice of that control is held by the Data domain's Data Provenance and Lineage Verification, which takes the ingested-data provenance the framework's other slices leave to it and names this outcome from its own side, so what would be claimed here is a slice already allocated rather than the reproducibility concern this outcome actually owns. SI-12 is likewise not claimed, the build-artifact retention slice being held by the Application domain's Registry Hygiene Report and the model-artifact slice by this domain's own Model Registry Hygiene Report, with program-wide records management belonging to the Manage pillar; snapshot retention here is an implementation detail of the binding rather than a separate claim.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** snapshotting a corpus and binding it to the run that consumed it applies wherever training is performed, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models whose weights the record traces back to the precise dataset state that produced them.
- **Base/Pretrained Model, Fine-Tuned Model:** the snapshot-to-run binding this outcome maintains applies identically whether the run trains a model from scratch or fine-tunes one already fielded.
- **Object/File Storage:** the immutable, content-addressed repository the dataset snapshots are written into and read back from.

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

**Supplemental Guidance:** This activity carries the outcome's AU-10(1) (partial) mapping. A content-derived identifier is what makes the version claim checkable rather than asserted: a dataset edited in place under a name someone assigned it still answers to that name, while the same edit under content addressing produces a different identifier and announces itself.

Storage cost is the real reason programs skip snapshotting, so the retention window is set against the service life of the models trained on a snapshot rather than a flat calendar, which keeps the copies that could still be needed and expires the ones that cannot. It complements the Development and Continuous Integration capability's Reproducibility Controls, which pin the code, dependencies, and environment of a run, and neither delivers reproducibility without the other.

#### AI-2.4.2: Lineage Tracking

**Description:** Record for every training run which dataset snapshots it consumed and which upstream sources and transformations produced them, and make that record queryable in both directions, from a fielded model back to its data and from a suspect source forward to the models it reached.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AU-10(2) (partial) mapping. The heading's qualifier is a permanent disambiguation rather than a scope hint: it distinguishes this record, which runs from a source through a snapshot to a specific training run, from the Data domain's data lineage, and dropping it would invite exactly the confusion the outcome exists to avoid.

The forward query is the one that earns the build: any program can eventually reconstruct what a single model was trained on, but answering which of forty fielded models touched a source that turned out to be compromised, on the day that is asked, is only possible if the edges were recorded as they were created. It is not tagged Visualize, since the deliverable is a queryable record consumed by investigation and retraining decisions rather than a dashboard.

## AI-3: Experimentation

Experimentation is the exploratory stage that precedes the pipeline, where candidate architectures, feature transformations, and hyperparameters are still being tried out against the corpus Data Engineering prepared rather than built into anything the program intends to field. It is also where the least governed compute in an ML program routinely meets its most sensitive data, since research work is organized around iteration speed and produces checkpoints, notebooks, and scripts that no formal gate has yet examined. Its outcomes give that iteration a bounded place to happen, a record of what was tried, an integrity check on whatever leaves it, and protection for the code that carries most of the program's accumulated ML investment, so that the Development and Continuous Integration capability inherits work it can account for rather than artifacts of unknown origin.

### AI-3.1: Secure Experimentation Environment

**Description:** A research sandbox that can reach fielded systems and holds unrestricted copies of the corpus is a production system operating without any of production's controls. Provision experimentation compute as isolated, individually scoped workspaces that carry no route into fielded systems, and bound what data each workspace can reach to the narrowest set the researcher's current line of work requires. The objective is not to slow iteration down but to put an edge around it, so that what happens inside a workspace stays inside it.

**NIST Control Mapping:**

- **SA-3(1) (partial):** claimed for the interactive research workspace as a preproduction environment protected commensurate with risk, a slice split by environment class from the Application domain's Ephemeral/Isolated Build Environments, which holds the automated build runner. The two are genuinely different environments rather than the same one described twice: a build runner executes a defined job and exits, while a research workspace is driven interactively by a person over days or weeks and exists precisely so that undefined work can be attempted in it. Two further slices of the same enhancement belong to this domain's later capabilities and are not taken here, the training runner to Development and Continuous Integration's Ephemeral, Containerized Training Environments and the post-training evaluation environment to Continuous Training's Secure Model Evaluation Environment; all are tracked together.
- **SC-39 (partial):** claimed on the same split, for maintaining a separate execution domain per researcher workspace on shared research compute, which is the concurrency problem the Application domain's claim solves for build jobs applied to a population that shares GPU capacity rather than a job queue.
- **AC-6 (partial):** claimed for the least-privilege scoping of the experimentation identities themselves, an independent slice alongside the AC-6 base claims the Identity domain and Least-Privilege CI/Build Infrastructure Access already hold.
- **Declined:** AC-3(11) is deliberately not re-claimed: Data Engineering's Training Data Privacy Controls holds it for designating the raw, pre-transformation stores as a restricted information type, whereas the claim here bounds what an individual workspace may reach among the derived and working copies experimentation actually runs against, which is an entitlement-scoping question rather than a repository-designation one. AC-4 is likewise not claimed, the flow policy separating the experimentation enclave from production zones being carried by the Network and Environment domain's segmentation and flow enforcement outcomes, which this outcome is placed inside rather than restates.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the workspace isolation and data scoping this outcome establishes apply wherever the program stands up research compute, the isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the research workspaces themselves, provisioned on demand from an approved image into capacity separated from fielded systems and from other researchers' workspaces.
- **Object/File Storage:** the workspace-attached storage holding the working copies a workspace is permitted to mount, torn down with the workspace it belonged to.
- **Identity Lifecycle and Governance:** the experimentation identities whose privileges are held to least privilege and whose data grants are re-attested on a defined cadence.
- **Self-Hosted Model:** the program-run models research is conducted against inside the bounded workspace, which is what the environment's edge is drawn around.
- **Base/Pretrained Model, Fine-Tuned Model:** both cited because a workspace provisioned here hosts research against a model in either training state without the environment's isolation and scoping controls distinguishing between them.

**Security Impact:** Moderate, since the Network domain's segmentation and the Identity domain's access controls still bound a workspace, and nothing produced inside one reaches the field without passing the signing and certification gates downstream.

#### AI-3.1.1: Isolated/Sandboxed Experimentation Compute Provisioning

**Description:** Provision each researcher's experimentation workspace on demand from an approved image into compute that is separated from fielded systems and from other researchers' workspaces, and tear the workspace and its storage down when the line of work it was opened for ends.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) and SC-39 (partial) mappings, and it is tagged Automate because workspaces are provisioned and reclaimed by the platform rather than requested and configured by hand each time. Disposability is scoped to the line of work rather than to the job, which is the practical difference from Ephemeral/Isolated Build Environments: a researcher cannot rebuild a week of exploratory state on every login, so the control is a defined maximum lifetime and a reclaim on expiry rather than a fresh environment per execution.

What this displaces is the laptop notebook, which is where research data and research code end up when no sanctioned alternative has the GPU capacity to be usable, and recurring cost is rated High for exactly that reason: an experimentation platform that is slower or scarcer than a workstation will be worked around.

#### AI-3.1.2: Experimentation Data Access Scoping

**Description:** Grant each experimentation workspace access only to the de-identified or subset working copies its current line of work requires, withhold the raw pre-transformation stores absent a documented need, and re-attest the resulting grants on a defined cadence.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6 (partial) mapping. It is the workspace-facing counterpart to Access Control on Raw Training Data Stores and depends on it: that activity decides who may be near unredacted records at all, and this one decides which of the working copies a given researcher's environment can mount once that question is settled.

A working copy inherits the classification and handling requirements of what it was derived from unless the transformation Training Data Privacy Controls applied removed them, so a subset extracted for convenience is not thereby a lower-sensitivity artifact. The failure this addresses is the full unredacted extract pulled into a notebook to answer one question and left mounted for the next eighteen months.

Entitlements are issued and revoked through the Identity domain's lifecycle outcomes rather than a mechanism built here, and it is not tagged Automate because the deliverable is scoping configuration on the access control plane rather than a gate that replaces a manual review.

### AI-3.2: Experiment Tracking and Reproducibility

**Description:** An experiment nobody recorded is a result nobody can check, and the checkpoint it produced reaches the training pipeline with no account of what made it. Capture the code revision, dependency set, environment, hyperparameters, dataset snapshot, and metrics of every run as the run executes, and confirm on a defined trigger that a recorded run can in fact be reproduced from what was captured. Reproducibility is what makes every later investigation possible, since a model found to misbehave cannot be traced to a cause anyone can change without it. What is owned here is the record of what an exploratory run actually used and the check that the record is sufficient, distinct from Development and Continuous Integration's Reproducibility Controls, AI-BOM Generation, and Hyperparameter Change Alerting, which respectively pin dependencies and verify an environment hash at training run start, assemble a bill of materials for a trained model, and alert on unauthorized change to a pipeline's configuration.

**NIST Control Mapping:**

- **CM-2(2) (partial):** claimed as a second slice split by subject from Device and Infrastructure's Secure Configurations, which holds it for the infrastructure definition a run executes on, on the reading that the configuration of an experiment run, its code revision, pinned dependency set, environment image, hyperparameters, and dataset snapshot, is the baseline configuration of the thing under development at this stage, and that the enhancement's subject is keeping that baseline current, complete, accurate, and readily available through automated mechanisms rather than through what a researcher remembers to write down. Citing the enhancement is not a reopening of CM-2, which is held at several disjoint scopes across Device and Infrastructure and by Runtime Security Baseline, nor of CM-2(3), whose subject is rollback depth and which Registry Hygiene Report holds.
- **SA-15 (partial):** claimed for the documented experimentation standard that defines what a run must record and for the periodic determination of whether the tooling actually satisfies it, a subject split alongside Application Threat Modeling's conventional-software process definition, Policy-as-Code Evaluation's policy-authoring process, AI Threat Modeling's threat taxonomy, the Application domain's Secure Coding Standards and Build Hardening, which holds the coding standard and the build tool configurations, and this domain's own Approved AI Component Catalog and Model Optimization Governance, which hold the sixth and seventh slices; all seven are tracked together.
- **Declined:** AU-10(1) and AU-10(2) are deliberately not claimed: Dataset Lineage and Version Control holds both for binding a producing pipeline run's identity to a dataset snapshot, and this outcome consumes that binding as one field of the run record rather than opening a competing claim on it. The CM-3 family is not claimed either, its subject being approved change to a controlled baseline while experimentation is deliberately uncontrolled iteration, and CM-12(1) was considered and rejected on the ground that its subject is where information resides rather than what a run consisted of.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** run records are captured from the run itself wherever the program's research compute operates, the isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-run models whose checkpoints reach the training pipeline carrying the run record that accounts for them.
- **Compute:** the research compute a tracked run executes on, whose environment image is one of the fields the record captures and the re-execution has to reconstitute.
- **Database Service:** the tracking store holding the run records, queried during investigation, remediation, and promotion review.
- **Base/Pretrained Model, Fine-Tuned Model:** both cited because the captured dataset snapshot and hyperparameter fields are recorded identically whether the run being tracked trains from scratch or fine-tunes an existing checkpoint.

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

**Supplemental Guidance:** This activity carries the outcome's CM-2(2) (partial) mapping and is tagged Automate because capture from the run is the control rather than an implementation convenience: a tracking service a researcher has to remember to call records the runs that went well and loses the ones that need explaining. The dataset snapshot identifier is the field that joins this record to Dataset Lineage and Version Control's binding, and a run record without it cannot answer what the resulting model learned from.

The record is also the raw material Development and Continuous Integration's AI-BOM Generation assembles rather than re-derives, which is a reason to settle its schema before that capability is built rather than after.

#### AI-3.2.2: Reproducibility Validation

**Description:** Re-execute a sampled or promotion-bound run from nothing but its recorded configuration, compare the resulting metrics and artifact against the original within a documented tolerance, and treat divergence as a defect in the tracking record rather than as acceptable variance.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping and is the review that determines whether the recording standard and its tooling satisfy the requirement, which reading the record alone can never establish: a run record can be complete in every field the schema defines and still omit the one environment variable that made the result.

Nondeterminism has to be handled honestly rather than used as a reason to skip the check, since GPU kernel scheduling, data-loader shuffling, and mixed-precision arithmetic put bit-identical reproduction out of reach for most runs; the program pins the seeds it can, sets a documented metric tolerance, and treats a result outside it as the finding.

It is Level 3 because the recording obligation is met by the sibling activity while re-running proves the recording is sufficient, and because the compute cost of re-executing training runs is real enough that the sampling rate is a program decision recorded with the experimentation standard.

### AI-3.3: Signed/Hashed Reference Models

**Description:** A checkpoint the program's own experimentation produced becomes an unsigned binary the moment it leaves the workspace that made it, and everything downstream treats it as authoritative. Sign or hash each reference model at the checkpoint the program intends to promote, bind that signature to the run record behind it, and verify it before the checkpoint is admitted into the formal training pipeline, refusing any that is unsigned, altered, or signed by an unrecognized identity. Weights are loaded as executable-equivalent input, so an unverified promotion carries forward whatever a compromised workspace or a mistaken copy put into them. Signing keys are drawn from the program's key management infrastructure and the KMP rather than provisioned independently, using the ML signing identity Training Artifact Signing's Signing Key Management and Infrastructure activity establishes rather than standing up a second arrangement.

**NIST Control Mapping:**

- **CM-14 (partial):** claimed here, closing the reservation Model Provenance and Integrity Verification recorded when it declined the control at the design stage: preventing the promotion of an unsigned component is enforcement, and this is the enforcing claim for models the program itself produces, scoped to the experiment checkpoint. It is a fourth slice framework-wide alongside Image Signing for container images, Signed/Verified Pipeline Definitions for pipeline definitions, and Artifact Bundle Integrity Verification for the bundle members no upstream signature covers, with the two remaining ML slices, the training pipeline definition and the final trained artifact the pipeline emits, reserved for Development and Continuous Integration's Signed/Verified Pipeline Definitions and Training Artifact Signing; all are tracked together.
- **SI-7(15) (partial):** claimed as a further artifact-class split of an enhancement whose mechanism, cryptographic authentication of a software component before it is loaded, describes all of its claimants and distinguishes none of them: Image Signing holds the container image class, the Manage pillar's Hardware and Firmware Provenance Verification holds hardware and firmware components, Model Provenance and Integrity Verification holds externally sourced pretrained and foundation models and checks a publisher's declared digest the program did not produce, Training Artifact Signing holds the finished weights the training pipeline emits, and this outcome holds checkpoints the program's own experimentation produced and checks a signature the program itself applied. The five share the enhancement and share nothing operationally, and all are tracked together. The distinction from Training Artifact Signing in particular is one of lifecycle position rather than mechanism: this outcome signs earlier and far more often, at the point a checkpoint leaves exploratory work, while that one signs the finished artifact at the end of the training pipeline, and a program holding only the latter has no integrity claim over the input its pipeline started from.
- **Declined:** SR-4(3) is deliberately not claimed, the framework's provenance and genuineness slices all concerning artifacts arriving from a supply chain the program does not control, which a checkpoint it produced itself is not.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** checkpoints are signed at the write path and verified at the promotion boundary wherever the program's experimentation and training pipelines run, the isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-run models whose checkpoints carry the signature this outcome applies and whose promotion is refused without it.
- **Artifact/Model Registry:** the experimentation artifact store holding each checkpoint alongside its digest, signature, and bound run record, and the promotion boundary at which that binding is verified.
- **Base/Pretrained Model, Fine-Tuned Model:** both cited because the checkpoint being signed is the program's own output regardless of whether that experimentation started from scratch or continued a fine-tuning line, distinguishing it from Model Provenance and Integrity Verification's externally obtained artifacts.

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

**Supplemental Guidance:** Scope is the checkpoints the program promotes or circulates rather than every intermediate save a training loop writes, since signing an artifact nothing will consume spends key operations and buys nothing. Binding the signature to the run record is what makes verification mean more than byte equality: it tells the receiving engineer which experiment this checkpoint is and under what configuration it was produced, not merely that nobody has changed it since someone signed it.

It is tagged Automate because the digest and signature are produced as a step of the checkpoint write path rather than as a release action a researcher performs.

#### AI-3.3.2: Reference Model Integrity Verification Before Promotion

**Description:** Verify the checkpoint's signature and digest at the boundary where it is promoted into the training pipeline or shared beyond the workspace that produced it, and refuse the promotion on a missing, invalid, or unrecognized signature.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 (partial) and SI-7(15) (partial) mappings, both citations turning on refusing an unverified component rather than on producing the signature, following the allocation Image Signing already uses between its signing and enforcement activities. The promotion boundary is the place to instrument rather than the download, because the ordinary way an unaccounted checkpoint enters a pipeline is a copy passed between researchers who both had legitimate access to it.

Refusal has to be the default rather than a warning an engineer can acknowledge, and the sanctioned path for a legitimately unsigned checkpoint, one obtained from an external publisher rather than produced here, runs through Model Provenance and Integrity Verification instead of through an exception to this gate.

### AI-3.4: Training Script and Feature-Engineering IP Protection

**Description:** Feature-engineering logic and training scripts are usually the most valuable and least protected artifacts an ML program owns, encoding years of domain knowledge in ordinary repository files any team member can clone. Restrict read and write access to those repositories and their working copies to the population actually building on them, require them to be encrypted at rest wherever they are stored, and watch for the bulk copy and egress patterns that precede a loss. An adversary who cannot obtain the model can often obtain the recipe, and the recipe reproduces the model.

**NIST Control Mapping:**

- **AC-3 (partial):** claimed for enforcing approved authorizations over the ML source artifact class, the training scripts, feature-engineering pipelines, and notebooks the program authors, a second base-control slice alongside the application-consent slice Third-Party Application and SaaS Access Governance holds, and cited at the base for the same reason that outcome recorded: no AC-3 enhancement describes read-restriction of a source artifact class more precisely than the base's general intent, AC-3(11) being held by Training Data Privacy Controls for the raw data stores rather than for code.
- **SI-4 (partial):** claimed for monitoring the live access and egress events on those repositories, following the allocation Secrets Exposure Monitoring established when it cited the SI-4 base for watching internal organizational surfaces rather than AU-13's external ones, and it satisfies the criterion Data Poisoning Prevention and Detection set out for when the family applies in this pillar, since the subject here is events as they occur rather than a static artifact inspected at rest. It is distinct from Development and Continuous Integration's Training Cluster Network Segmentation and Egress Control, whose egress monitoring governs what the training cluster may send outward, since the subject here is the source artifacts and the people holding them rather than a cluster's network path.
- **Declined:** SC-28 is deliberately not claimed, encryption of these repositories at rest belonging to the Data domain's Default Data at Rest Encryption, and this outcome stating the requirement for its artifact class rather than reopening the control, the same deferral Training Data Privacy Controls recorded.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the repositories holding this code, and the people who can reach them, exist wherever the program develops its ML work, the isolated enclave included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Object/File Storage:** the repositories holding the training scripts, feature-engineering pipelines, and notebooks whose read and write access is restricted and whose contents are required to be encrypted at rest.
- **Managed Device (Laptop/Desktop):** the workstations holding working copies of those repositories, which a restriction applied at the server does not by itself reach.
- **Self-Hosted Model:** the program-run models this code produces, the recipe being the asset an adversary who cannot obtain the model will pursue instead.
- **Base/Pretrained Model, Fine-Tuned Model:** both cited because the scripts and pipelines protected here shape a model regardless of whether the program's work on it starts from scratch or continues from an existing checkpoint.

**Security Impact:** Moderate, because the Identity domain's access controls and the Data domain's DLP provide real compensating coverage and the loss at stake is competitive and mission advantage rather than an uncompensated path into the fielded system.

#### AI-3.4.1: Access Control and Encryption for Training Scripts/Feature Pipelines

**Description:** Restrict read and write access to the training script and feature-engineering repositories to the named population building on them, and require those repositories and their working copies to be encrypted at rest under the program's key management arrangements.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3 (partial) mapping. Organization-wide read access to source repositories is the default in most platforms and is the thing being changed, which makes this an unpopular restriction to introduce late and a cheap one to set at the point the repositories are created.

Working copies are the harder half of the problem, since a repository restricted at the server says nothing about the clone on a researcher's workstation, which is a further reason to keep this code in the managed workspaces Secure Experimentation Environment provisions. Encryption is configured against the Data domain's at-rest encryption and the KMP rather than through a separate mechanism, and it is not tagged Automate because the deliverable is access and encryption configuration rather than a check that replaces manual review.

#### AI-3.4.2: Exfiltration Monitoring for Proprietary AI Code/IP

**Description:** Monitor access to and movement of the AI source artifact repositories for bulk clone, mass download, and egress-to-unsanctioned-destination patterns, and route findings into the program's insider risk and incident response workflows.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and is tagged Automate because the correlation across repository access, transfer volume, and destination is not something an analyst performs by inspection. It runs on the Data domain's DLP and insider risk analytics rather than a stack fielded here, and the local contribution is the content classification that makes ML source artifacts visible to those tools plus the pattern definitions that describe their misuse.

Departure is the trigger worth naming explicitly: the highest-signal pattern is a researcher cloning repositories they have not touched in months shortly before leaving the program, and that is a correlation only the behavioral analytics can make, not the repository log on its own. It is Level 2 because the mandatory obligation is satisfied by the access restriction its sibling performs, while monitoring reaches the abuse committed by people who legitimately hold that access.

## AI-4: Development and Continuous Integration

Development and Continuous Integration is where an approach that survived experimentation stops being a researcher's script and becomes a pipeline the program runs on demand, under gates it can point an assessor at. Its outcomes install the scanning, signing, attestation, and alerting machinery inside the training pipeline and harden the infrastructure that pipeline executes on, so that a flaw in training code, a vulnerable framework, a booby-trapped checkpoint, or an unnoticed edit to a hyperparameter is caught while the model is still being built rather than after it is fielded. It mirrors the Application domain's capability of the same name in intent and in structure, applied to a build whose inputs are a corpus and a base model and whose output is a set of weights rather than an executable.

### AI-4.1: Ephemeral, Containerized Training Environments

**Description:** A training node that persists between jobs carries forward the corpus, the credentials, and the framework state of whatever ran on it last, on hardware the next team's run has no reason to trust. Provision each training run its own containerized runner from an approved image, keep concurrent runs in separate execution domains on shared accelerator capacity, and destroy the runner along with its scratch storage and device memory when the job ends. The runner executes a defined training job and exits, which is what separates it from the interactive workspaces Secure Experimentation Environment provisions.

**NIST Control Mapping:**

- **SA-3(1) (partial):** claimed for the training runner as a preproduction environment protected commensurate with risk, the slice Secure Experimentation Environment reserved when it took the interactive research workspace; the remaining ML slice, the post-training evaluation environment, is held by Continuous Training's Secure Model Evaluation Environment, the conventional software build runner is held by the Application domain's Ephemeral/Isolated Build Environments, and all four are tracked together. The distinction from that build runner is the payload rather than the pattern: both execute a defined job and exit, but a training job mounts the corpus, holds it in accelerator memory for hours or days, and writes weights, so the environment being protected here is one that has read every record the program collected.
- **SC-4 (partial):** claimed as a first use in the framework, for the residual information the control addresses: framework caches, memory-mapped dataset shards, and tensors resident in device memory are not cleared by a container exiting, and the next job scheduled onto that device is an unauthorized recipient of them. The base is cited because SC-4(2) addresses periods processing across security domains rather than resource reuse between jobs at one classification. It is distinct from the MP-6 sanitization claim Resource Decommissioning Governance holds, which wipes a resource being retired rather than one being handed to the next tenant, and the Application domain's build runner does not reach it because a build workspace's residue is source and intermediate objects on a filesystem rather than a corpus resident in shared accelerator memory.
- **SC-39 (partial):** claimed on the same split as SA-3(1), for maintaining a separate execution domain per training job on shared accelerator capacity, where the concurrency problem is sharper than on a build fleet because device partitioning is a comparatively recent capability and the default posture on much accelerator hardware is a shared device.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** per-job runners are provisioned, isolated from their neighbors, and torn down wherever the program executes training jobs, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Container:** the runner itself, built from an approved training image for one job and destroyed when that job terminates.
- **Object/File Storage:** the scratch volumes and dataset caches the runner mounts, which the teardown wipe has to reach along with device memory.
- **Self-Hosted Model:** the program-operated models the runner produces, whose protection depends on the environment that trained them carrying no state forward from the last tenant.
- **Base/Pretrained Model, Fine-Tuned Model:** the runner is provisioned identically whether the job it executes trains a model from scratch or fine-tunes an existing one.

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

**Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) and SC-39 (partial) mappings, and it is tagged Automate because runners are provisioned and reclaimed by the scheduler rather than requested and configured for each run. Accelerator scarcity is what pushes programs toward long-lived shared nodes, so the design question is how to make per-job runners fast enough that nobody asks for a standing one: a warmed image cache and pre-attached datasets buy most of the difference.

Where the hardware or the driver stack cannot partition a device between concurrent jobs, the honest answer is exclusive device assignment for the duration of a run rather than a claimed isolation the platform does not provide.

#### AI-4.1.2: Environment Teardown and Residual-Data Wipe Enforcement

**Description:** Destroy the runner's scratch volumes, dataset caches, and accelerator device memory as an enforced step of job termination, and confirm the wipe before the node is returned to the schedulable pool.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-4 (partial) mapping and is tagged Automate because the wipe runs as an enforced termination step rather than as housekeeping someone schedules. The failure mode worth designing for is the abnormal exit: a run that crashes, is preempted, or is cancelled skips whatever cleanup the job script was going to perform, so the wipe belongs to the platform's node lifecycle rather than to the training code.

Confirming the wipe matters as much as issuing it, since device memory clearing depends on driver and runtime behavior the program does not control, and a node returned to the pool on an unverified assumption is the case this activity exists to prevent.

### AI-4.2: Least-Privilege Training Infrastructure Access

**Description:** The identities that drive a training platform hold more than the researchers who use it, since a pipeline service account typically reads every registered corpus, writes to the model registry, and schedules work across the whole accelerator fleet. Scope each training service account and each human administrative role to the specific clusters, data stores, registries, and job queues its function requires, and re-attest both populations on a defined cadence. Standing broad access here is what turns one compromised pipeline credential into control over what every model the program fields learned.

**NIST Control Mapping:**

- **AC-6 (partial):** claimed for the least-privilege scoping of training service accounts and administrative roles, an independent slice alongside the base claims the Identity domain holds, the one Least-Privilege CI/Build Infrastructure Access holds for build identities, and the one Secure Experimentation Environment holds for researcher workspace identities; the base is cited for the reason those outcomes recorded, the enhancements addressing security-function authorization, non-privileged accounts, and privilege review rather than the scoping of a service identity to its targets. The entitlement most often left unscoped is dataset breadth rather than platform capability: a service account correctly restricted to one cluster and still able to mount every registered corpus has the access that matters.
- **CM-5 (partial):** claimed as a fourth slice of the control's logical-access-restriction intent, alongside Least-Privilege CI/Build Infrastructure Access, which holds the conventional build infrastructure, the Certification to Field capability's Branch Protection Policy Report, which holds the source branch surface at CM-5 and CM-5(1), and that capability's Application Rollback, Progressive Delivery, and Feature Flag Governance, which holds the runtime switch at both. The resource class here is the training platform's control plane, its accelerator fleet, and its model registry, through which a change reaches a fielded model without passing through any of the other three, and all four are tracked together.
- **CM-5(5) (partial):** claimed in addition, on the same split between the two citations that Least-Privilege CI/Build Infrastructure Access records: the base carries the general change-access boundary, while the enhancement carries the narrower limitation of privileges to change the components on the path that reaches production, which Training Infrastructure Role/Scope Definition applies to the service accounts and administrative roles able to push a model into the serving registry, with the enhancement's periodic re-evaluation dimension satisfied by the cadence Periodic Training Infrastructure Access Review runs as a campaign inside the Identity domain's Access Reviews. That build-infrastructure outcome is the enhancement's only other holder, split from this one by the infrastructure whose privileges are limited, and the two are tracked together.
- **Declined:** AC-6(7) is deliberately not claimed for the review activity, the framework scoping the privilege review obligation to Access Reviews' full claim in the Identity domain, and the reviews performed here run as campaigns inside that machinery.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** training service accounts and administrative roles are scoped and re-attested wherever the program operates a training platform, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Application and Service Account Identity:** the pipeline and platform service accounts whose standing entitlements this outcome narrows to the clusters, stores, and queues their function requires.
- **Privileged Access Management:** the human administrative roles on the training platform, held and re-attested through the program's privileged access machinery.
- **Compute:** the accelerator fleet and cluster control plane those identities schedule work against.
- **Object/File Storage:** the registered corpora a scoped identity may or may not mount, which is where over-broad entitlement does the most damage.
- **Artifact/Model Registry:** the model registry an identity able to write to it can use to reach a fielded model.
- **Self-Hosted Model:** the program-operated models a compromised pipeline credential would otherwise put under an attacker's control.
- **Base/Pretrained Model, Fine-Tuned Model:** the scoped identities reach the training platform's clusters and registries regardless of whether the work they perform trains from scratch or fine-tunes an existing checkpoint.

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

**Supplemental Guidance:** This activity carries the outcome's AC-6 (partial), CM-5 (partial), and CM-5(5) (partial) mappings. Managed MLOps platforms ship with a small number of coarse built-in roles, most of which grant the whole workspace, so the work is usually authoring custom roles rather than assigning provided ones, and a program that accepts the defaults has not performed this activity however carefully it assigned them.

It is not tagged Automate because the deliverable is scoping configuration on the access control plane rather than a pipeline-integrated gate that replaces a manual review, the same allocation Access Control on Raw Training Data Stores recorded.

#### AI-4.2.2: Periodic Training Infrastructure Access Review

**Description:** Re-attest on a defined cadence which identities hold access to the training platform, its accelerator fleet, and its model registry, and revoke the grants their current owners can no longer justify.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it is executed as a campaign within the Identity domain's Access Reviews rather than as a separate review mechanism.

Service accounts deserve the same scrutiny as people in this review and rarely get it, because nobody leaves the program when a pipeline is retired and its identity keeps its grants indefinitely; pairing the review with the platform's own record of which accounts actually authenticated in the period is what makes an unused grant visible.

### AI-4.3: Training Cluster Network Segmentation and Egress Control

**Description:** Everything an adversary would want from an ML program is resident on the training cluster at once, the assembled corpus on one side and the finished weights on the other, which makes that cluster's outbound path the shortest route out for both. Place the training cluster in its own segment with no route into fielded systems, permit outbound connections only to the enumerated package indexes, model hubs, and dataset sources a run legitimately needs, and watch what crosses that boundary for volumes and destinations consistent with a corpus or a checkpoint leaving. A training cluster with general internet egress is an exfiltration channel that also happens to fetch dependencies.

**NIST Control Mapping:**

- **SC-7(5) (partial):** claimed for the default-deny posture of the training cluster's boundary, permitting only the peers and destinations a run is enumerated to require, a fourth independent claimant alongside Network Micro Segmentation's workload allow and deny rules, IT/OT Zone and Conduit Segmentation's conduit allow-listing, and the Application domain's Network Policy Verification; the scope here is the boundary of one cluster rather than the flow fabric either of those governs.
- **SC-7(10) (partial):** claimed for the prevention of exfiltration across that boundary, a second slice alongside the Network and Environment domain's Network Firewall, which holds the enhancement at the shared cloud network path. The content class is what separates the two: bulk movement of a training corpus or a set of model weights out of a cluster whose only legitimate outbound traffic is package and artifact retrieval is a distinguishable pattern in a way general egress from an application segment is not.
- **Declined:** AC-4 is deliberately not claimed, following the declination Secure Experimentation Environment recorded, the flow policy separating the training enclave from production zones being enforced by the Network and Environment domain's segmentation outcomes, inside which this cluster is placed rather than restating them; SC-7 at the base and SC-7(21) are likewise not reopened, both being cleanly owned by Network Macro Segmentation and IT/OT Zone and Conduit Segmentation. SI-4 is not reached here either: this outcome is the cluster-side counterpart to Experimentation's Training Script and Feature-Engineering IP Protection, whose SI-4 monitoring watches the source repositories and the people holding them, that outcome names this one for the same reason, and neither covers the other's surface.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a training cluster is placed in its own segment and its outbound path restricted wherever the program runs one.
- **Air-Gapped/Isolated:** listed because the allow-list there resolves to internal mirrors rather than public indexes, which narrows the destination set instead of removing the requirement.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Segmentation Policy:** the segment definition placing the training cluster off any route into fielded systems, realized within the segments the Network and Environment domain defines.
- **Network Firewall:** the boundary enforcing the outbound allow-list and producing the telemetry the exfiltration monitoring reads.
- **Compute:** the cluster and its accelerator nodes, which hold the corpus and the weights at the same time and sit behind that boundary.
- **Storage/Database:** the dataset and checkpoint stores a run reaches across the boundary, and whose bulk movement outward is the pattern being watched for.
- **Self-Hosted Model:** the program-operated models whose weights are one of the two assets this boundary exists to keep inside the cluster.
- **Base/Pretrained Model, Fine-Tuned Model:** the cluster this boundary protects holds a model in either state indistinguishably from the network's perspective.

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

**Supplemental Guidance:** This activity carries the inbound and placement dimension of the outcome's SC-7(5) (partial) mapping, realized within the segments the Network and Environment domain defines rather than through a parallel segmentation scheme. The route worth checking explicitly is the one nobody designed: a training cluster placed for convenience in the same segment as an inference endpoint so that a scoring service can reach a checkpoint directly is one lateral hop from the fielded system to the corpus.

It is event-driven because the segment definition changes when the platform's topology does rather than on a calendar, and it is not tagged Automate because the deliverable is network configuration rather than a gate replacing a manual review.

#### AI-4.3.2: Egress Allow-Listing and Data-Exfiltration Monitoring

**Description:** Restrict the cluster's outbound connections to an enumerated allow-list of package indexes, model hubs, and dataset sources, and alert on transfer volumes and destinations consistent with a corpus or a set of weights leaving the cluster.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the egress dimension of the outcome's SC-7(5) (partial) mapping and its SC-7(10) (partial) mapping, and it is tagged Automate because the correlation of destination, volume, and job context is enforced and evaluated by the boundary and its telemetry rather than read out of logs. Model hubs are the destination that makes this hard, because the same host a run legitimately pulls a base checkpoint from is a perfectly good place to push one to, so the allow-list is paired with a direction and a volume expectation rather than a hostname alone.

Detection thresholds are set against what a run actually needs to fetch, which is why this activity is worth building after the dependency and artifact paths are pinned rather than before.

### AI-4.4: Training Code Static Analysis

**Description:** Training code runs with the pipeline's credentials against the program's whole corpus, and it is written by people whose profession is modeling rather than secure coding. Run static analysis over the training scripts, data-loader code, and feature-engineering modules on every commit and merge request, tune the ruleset to the Python and ML framework idioms that generate most of the noise, and set the severity at which the pipeline fails rather than warns. This code reaches the cluster through a path conventional application analysis was never pointed at.

**NIST Control Mapping:**

- **SA-11(1) (partial):** claimed for static analysis of the ML source class, a third slice alongside IDE Security Tools, which holds the developer's editor, and SAST, which holds pipeline-integrated analysis of conventional application source; the split here is by code class rather than by execution point, since the artifacts scanned are training scripts, data loaders, and feature-engineering modules that never enter the application build, and all three are tracked together. Notebooks require the analyzer to read a serialized document rather than a source file, so a program whose researchers work in notebooks confirms its tool covers that format rather than silently skipping it.
- **SA-15(7) (partial):** claimed for the automated vulnerability analysis the scanner performs on each pipeline run and the outputs it returns, split by the same code class from SAST's claim. What justifies a separate scanner configuration rather than pointing the existing one at another repository is the finding set: unsafe deserialization calls, dynamic code execution in a data-loading path, remote code fetched at import time, and shell invocation from a notebook cell are the patterns that matter here, and a ruleset tuned for a web application reports few of them and buries those in framework noise.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** training, data-loader, and feature-engineering code is scanned on the way into the pipeline wherever the program develops it, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **First-Party/Custom Application Code:** the training scripts, data loaders, and feature-engineering modules the analyzer reads, a code class that never enters the application build.
- **Compute:** the training cluster that code reaches with the pipeline's credentials, which is what an unsafe deserialization or dynamic execution finding puts at risk.
- **Self-Hosted Model:** the program-operated models produced by the code under analysis.
- **Base/Pretrained Model, Fine-Tuned Model:** the scanned training and data-loader code shapes a model regardless of whether the pipeline it drives trains from scratch or fine-tunes an existing checkpoint.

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

**Supplemental Guidance:** This activity carries the outcome's SA-11(1) (partial) and SA-15(7) (partial) mappings. Scanning the repository is not sufficient on its own where research code is executed from a notebook server that reads files the pipeline never sees, so the scanned set is defined as everything the pipeline is permitted to execute, and anything outside it is refused rather than left unscanned.

#### AI-4.4.2: Rule/Ruleset Tuning and False-Positive Baseline

**Description:** Tune the analyzer's ruleset against the program's ML frameworks and notebook idioms, and record the baseline of accepted findings so that a scan result reflects new risk rather than accumulated noise.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the exploitation-potential judgment dimension of the outcome's SA-15(7) (partial) mapping, deciding which reported patterns represent real exposure in a training context. Numeric and array-handling code triggers a great many generic rules that mean nothing in a tensor pipeline, which is the noise source specific to this code class, while the rules worth keeping strict are the ones covering deserialization, subprocess invocation, and network fetches during import.

The accepted-finding baseline is versioned with the ruleset so that an accepted finding is a recorded decision rather than a silence, and it is reviewed on the same cadence rather than accumulating unexamined.

### AI-4.5: Training Code Secret Scanning

**Description:** Credentials for object stores, feature stores, model registries, and labeling vendors accumulate in training code faster than in application code, because a research script is written to work once and is rarely reviewed before it is committed. Scan the training repositories on every commit so that no merge carries a detected credential forward, and sweep their full history so that the tokens already committed are found and rotated instead of left in place. A credential in a training repository usually unlocks the corpus itself, which is the one asset the program cannot rotate.

**NIST Control Mapping:**

- **IA-5(7) (partial):** claimed for keeping unencrypted static authenticators out of the ML source class, joining the group already tracked jointly against this enhancement: the Identity domain's Secrets and Credentials Detection, Secrets and Credentials Protection, and Native/Local Credential Elimination (Cloud Workload Identities), the Application domain's Secret Scanning for conventional application source, CI Credential and Secrets Management for pipeline configuration, and Secrets Management Audit for runtime secret usage, together with this domain's Third-Party/Foundation Model API Dependency Governance for the vendor API credentials a serving path holds. The training repositories are a distinct surface within that group rather than a restatement of Secret Scanning's, since they are frequently held outside the application source organization, are cloned into researcher workspaces the application repositories never reach, and hold credentials for the data stores rather than for the deployment targets. This capability's Training Credential Secrets Management is the other new member of the joint claim, and the two divide the problem the way their Application counterparts do: this outcome removes the credential that was committed, and that one removes the reason to commit it. Rotation of a discovered credential runs through the Identity domain's vault and rotation machinery rather than a mechanism built here.
- **Declined:** SA-11(1) is not re-claimed for the scan even though an embedded secret is a flaw a static analyzer detects, following the allocation Secret Scanning recorded, the static analysis obligation for this code class being held by Training Code Static Analysis.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** training and feature-engineering repositories accumulate credentials and are scanned for them wherever the program hosts its source, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **First-Party/Custom Application Code:** the training and feature-engineering repositories scanned on commit and swept across their full history.
- **Storage/Database:** the object stores, feature stores, and registries whose credentials are the ones most often committed, and which a leaked token opens directly.
- **Self-Hosted Model:** the program-operated models whose training corpus a committed credential would expose.
- **Base/Pretrained Model, Fine-Tuned Model:** the training repositories scanned here feed a pipeline that trains from scratch or fine-tunes indistinguishably from a secret-scanning standpoint.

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

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping. Detector coverage is the part to verify rather than assume, since the credential formats that matter here, object store keys, feature store tokens, experiment tracking API keys, and model hub tokens, are not all in a stock detector set, and a scanner that finds cloud provider keys and nothing else will report a clean repository that is not one.

#### AI-4.5.2: Historical Repository Scan and Remediation

**Description:** Sweep the full commit history of every training and feature-engineering repository for previously committed credentials, and drive each finding to rotation rather than to deletion from history.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A committed credential is compromised from the moment it was written, so rewriting history removes the record and not the exposure, and rotation is the remediation in every case. Notebooks make the sweep wider than it looks: a stored output cell can hold a printed token or a connection string long after the code line that produced it was edited away, and a scan that reads only source cells will miss it.

### AI-4.6: AI Dependency Vulnerability Scanning

**Description:** An AI/ML stack pulls in a deep and fast-moving tree of frameworks, tokenizers, serialization libraries, and accelerator toolkits, much of it maintained by research groups rather than by vendors with a security response process. Scan the resolved dependency set of every training environment against current vulnerability data continuously, and enforce the program's policy for how quickly a vulnerable framework or library version has to be replaced. The versions in question are pinned for reproducibility, which is precisely why they do not update themselves.

**NIST Control Mapping:**

- **RA-5 (partial):** claimed for the ML dependency surface, an independent scanning slice alongside Container Scanning's pre-deployment images, Endpoint Detection's live hosts, DAST's deployed applications, Dependency Review's pull-request-time component review, the sibling Automated Retraining Pipeline Security Assessments and Patching's operating retraining pipeline, and Vulnerability and Patch Management's prioritization dimension; the base control is cited for the reason each of those slices records, RA-5's enhancements addressing update cadence, breadth and depth, privileged scanning access, and trend analysis rather than the surface a scan establishes. The distinction from Dependency Review is when the question is asked rather than what is scanned: that outcome decides whether a proposed component may be adopted at the moment a developer proposes it, while this one keeps asking about the versions already pinned into training environments, which is the harder problem here because reproducibility requirements hold those versions still while advisories continue to arrive against them.
- **Declined:** SR-5(2) and SR-3 are deliberately not claimed for that same reason, the acceptance decision belonging to Dependency Review for software components and to Model Selection and Justification for model artifacts. SI-2 is likewise not claimed: the framework scopes the flaw remediation obligation to the joint claim Vulnerability and Patch Management holds across its patch-deployment, policy, and testing activities, and the update policy enforced here is an ML-specific input to that process rather than a third slice of it, the same deferral Base Image Lineage Report recorded.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the resolved dependency set of a training environment is scanned wherever that environment is built, isolated enclaves included, where the scanner runs against a mirrored advisory feed instead of a live one.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Third-Party Dependency (Embedded Library/Package):** the frameworks, tokenizers, serialization libraries, and accelerator toolkits whose pinned versions are the subject of the scan.
- **Compute:** the training environments and images those versions are resolved into and that a vulnerable component exposes.
- **Self-Hosted Model:** the program-operated models built by a pipeline running on the scanned stack.
- **Base/Pretrained Model, Fine-Tuned Model:** the pinned framework and library versions scanned here are the same regardless of whether the environment is training a model from scratch or fine-tuning an existing one.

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

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. The resolved set is the one to scan rather than the declared one, because an ML environment's declared requirements name a handful of frameworks and resolve to hundreds of transitive packages plus vendored native libraries the package manager does not describe.

Air-gapped programs run the scanner against a mirrored advisory feed, which makes the mirror's refresh cadence the operational constraint and something to document alongside the policy its sibling activity sets.

#### AI-4.6.2: Dependency Update/Patch Policy Enforcement

**Description:** Set by severity the maximum time a known-vulnerable ML framework or library version may remain pinned in a training environment, document it in the VPMP, and enforce that clock against the pins Reproducibility Controls maintains.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The policy this activity writes is an ML-specific supplement to the remediation service levels the VPMP already holds rather than a competing timetable, and it exists because a framework upgrade here is not a drop-in replacement: a version bump changes numerics, so the model may need to be retrained and revalidated before the patched environment can be promoted, and the schedule has to allow for that rather than assume a rebuild.

The tension with Dependency Pinning Enforcement is real and is the reason both activities name each other, since pinning is what makes a vulnerable version durable and only an enforced clock moves it.

### AI-4.7: Model Artifact Malware/Unsafe-Deserialization Scanning

**Description:** A model checkpoint in several widely used formats is not data but a program: loading a pickle-backed artifact executes whatever the serializer was instructed to reconstruct, and an HDF5 model can carry a layer whose body is arbitrary code. Scan every pretrained, base, and third-party model artifact for embedded malicious content and for the constructs that execute on deserialization, and refuse an artifact that fails the scan or arrives in a format the program has not approved before any pipeline loads it. The mechanism is not a payload someone hid inside a file but the file format's own documented behavior, which is why conventional artifact malware scanning does not reach it.

**NIST Control Mapping:**

- **SI-3 (partial):** claimed as a second build-time slice of the program's malicious code protection, split by artifact class from the Application domain's Malware Scanning, which inspects build artifacts and fetched software packages, and distinct again from the five runtime slices Malicious Code Protection holds; the base is cited for the reason each of those records, none of SI-3's Rev 5 enhancements describing artifact scanning more precisely than the base control's malicious-code-protection intent. The split is worth stating in mechanism and not only in file type: Malware Scanning looks for a payload someone embedded in an artifact, while the exposure here is that the artifact's format specifies code execution as part of loading it, so a checkpoint no anti-malware engine flags still runs an attacker's constructor the moment a framework opens it.
- **SI-10(5) (partial):** claimed for restricting model artifact ingestion to approved serialization formats, a fourth slice of the enhancement alongside the Identity domain's Single Sign on (SSO), which restricts federation messages to allow-listed issuers, redirect URIs, and a fixed protocol profile, the Network and Environment domain's Web Application Firewall, which holds API requests to the operations, parameters, and types the interface's own specification declares and to the registered client population, and Data Poisoning Prevention and Detection's training data ingestion claim, split by input class: that outcome governs the datasets a run consumes and this one the weights it starts from, and this is the scanning Model Provenance and Integrity Verification names when it records that a hash check says nothing about serialization format. Preferring a format that cannot express executable content is the durable answer and scanning is the compensating one, since a scanner that recognizes today's malicious opcodes is a detection rule while the format is a property.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** externally obtained checkpoints are scanned and format-gated before ingestion wherever the program acquires them, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Artifact/Model Registry:** the registry the scanned artifacts are admitted to, and the boundary at which a failed or unapproved-format artifact is refused.
- **Compute:** the training and serving nodes that would execute the artifact's embedded constructors the moment a framework deserialized it.
- **Self-Hosted Model:** the program-operated models built or served from the checkpoints under scan.
- **Base/Pretrained Model:** cited because the outcome's own scope is explicitly the pretrained, base, and third-party checkpoints obtained externally before they enter the pipeline, not the artifacts the program's own training subsequently fine-tunes.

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

**Supplemental Guidance:** This activity carries the outcome's SI-3 (partial) mapping. Format confirmation is not a formality: a checkpoint's extension and its declared format are attacker-controlled strings, and an archive presented under a safe-format name whose members are pickle streams defeats a check performed on the declaration rather than the bytes.

Scanning inside archives and sharded checkpoints matters for the same reason, since a multi-file model is admitted or refused as a whole and one member is enough.

#### AI-4.7.2: Scan-Gate Enforcement Before Training/Serving Pipeline Ingestion

**Description:** Refuse any model artifact that has not passed the scan, or that arrives in a serialization format the program has not approved, at the boundary where it is admitted to a training or serving pipeline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping. Both boundaries are named deliberately, because the same artifact reaches training and serving by different paths and a program that gates only the fine-tuning entrance still loads unscanned weights into the endpoint that faces users.

Refusal is the default rather than a warning an engineer can acknowledge, and a format the program needs but has not approved is handled by an approval decision with a recorded rationale rather than by an exception to the gate.

### AI-4.8: Training Infrastructure IaC Scanning

**Description:** The clusters, object stores, feature stores, and registries a training pipeline runs on are provisioned from templates, and a public bucket or an over-permissive cluster role written into a template provisions itself into every environment that template is applied to. Scan the infrastructure-as-code defining training infrastructure on every change, and encode the program's approved training-platform configuration as the policy baseline the scan measures against rather than accepting a generic default. What is checked is declared intent, before the resource it describes exists and has a corpus in it.

**NIST Control Mapping:**

- **CM-6(1) (partial):** claimed for the automated pre-provisioning verification of training infrastructure configuration, an independent slice split by template subject from the Application domain's IaC Scanning, which holds the same enhancement for conventional application infrastructure, and distinct again from the four-way compute, storage, and platform-service joint claim in Baseline Configuration Standards, Device Compliance's end-user-device claim, and Network Centralization and Standardization's network-infrastructure claim, all of which verify configuration on resources that already exist. The subject split is substantive rather than administrative: the settings that matter in a training template are accelerator node pools with host-level device access, cluster roles able to read every registered corpus, object stores holding raw datasets, and feature and model registries, none of which appear in an application's infrastructure and none of which a stock policy pack has rules for. The rules encode the baseline Device and Infrastructure's Baseline Configuration Standards publishes plus the training-specific additions this outcome contributes, so a divergence between them is a defect here rather than a competing standard, the same relationship the Application domain's IaC Scanning records. Hyperparameter Change Alerting is deliberately not folded in despite both citing a CM-6 enhancement, since this outcome checks the infrastructure a run executes on and that one checks the values the run was given.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** training infrastructure is provisioned from templates that can be evaluated before they are applied wherever the program stands that infrastructure up, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the accelerator node pools and clusters the templates define, where privileged and host-level device access is the setting most worth catching before it exists.
- **Storage/Database:** the object stores, feature stores, and registries the templates provision, whose public reachability is written into the template rather than discovered later.
- **Network Infrastructure:** the network definitions in the same templates, which decide the exposure of the notebook and pipeline endpoints.
- **Self-Hosted Model:** the program-operated models trained on whatever the templates provision, and exposed by a misconfiguration that reaches every environment the template is applied to.
- **Base/Pretrained Model, Fine-Tuned Model:** the infrastructure templates scanned here provision the same clusters and stores regardless of whether the runs they host train from scratch or fine-tune.

**Security Impact:** Moderate, since a misconfiguration that gets past the scan is still visible to Privileged Config Change Alerting and to the infrastructure baseline checks other domains own.

#### AI-4.8.1: IaC Scanning Tool Integration for Training Infrastructure

**Description:** Integrate the template scanner into the change path for training infrastructure code so that every proposed change to cluster, storage, registry, and network definitions is evaluated before it is applied.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. Managed training platforms are frequently provisioned through a vendor module or a console wizard rather than through templates the program authors, which places most of the interesting configuration outside what a scanner can read, so the first task is often bringing that provisioning under infrastructure-as-code at all rather than pointing a tool at what already exists.

#### AI-4.8.2: Misconfiguration Policy Baseline and Gating

**Description:** Author the policy rules expressing the program's approved training-platform configuration, set the severity at which a template change is blocked rather than reported, record each accepted deviation with an expiry, and document the policy baseline in the AISP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The rules worth writing first are the ones with no generic equivalent: privileged and host-device access on accelerator node pools, network exposure of the notebook and pipeline endpoints, public reachability of dataset and checkpoint stores, and role bindings granting registry write.

An expiry on every accepted deviation is what keeps the baseline from decaying into a record of what the program gave up on, since a training platform's exceptions are usually taken during a capacity crunch and never revisited afterward.

### AI-4.9: Training Pipeline Fuzz Testing

**Description:** A data loader is a parser, and a training pipeline points its parsers at files the program did not write: datasets from external sources, annotation exports from a vendor, and checkpoints from a public hub. Fuzz the loaders, deserializers, and preprocessing code that consume those inputs with malformed and mutated files until they crash, hang, or exhaust the node, and carry each crash through triage with a reproducer attached. A malformed sample that crashes a loader is a defect, and one that gets the loader to execute is a path into the cluster holding the corpus.

**NIST Control Mapping:**

- **SA-11(8) (partial):** claimed as a third member of the enhancement's technique-and-subject split, alongside DAST, which exercises a running application over its normal protocol surface, and the Application domain's Fuzz Testing, which drives malformed input into an application's own parsers; the subject here is the training pipeline's ingestion path, which the Rev 5 discussion's dynamic analysis intent covers and which neither of the other two reaches, and all three are tracked together. The case for fuzzing this surface is stronger than for a typical application, because the highest-value targets, image and audio decoders, tensor deserializers, tokenizers, and archive readers, are native code reached through thin bindings, and they are handed files from sources Data Poisoning Prevention and Detection admitted as trusted for content without asserting anything about whether they parse safely.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the loaders and deserializers a pipeline points at externally authored files are fuzzed wherever the program operates that pipeline, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **First-Party/Custom Application Code:** the data loaders, deserializers, and preprocessing code that constitute the fuzz target, along with the harnesses through which the pipeline calls them.
- **Compute:** the training cluster a loader crash, hang, or memory-safety defect exposes, which is the node holding the corpus.
- **Self-Hosted Model:** the program-operated models produced by the pipeline whose ingestion path is under test.
- **Base/Pretrained Model, Fine-Tuned Model:** the fuzzed ingestion path is exercised identically whether the pipeline behind it trains from scratch or fine-tunes.

**Security Impact:** Moderate rather than High because the trust boundary and the format restrictions its sibling outcomes enforce narrow what reaches these parsers; a program that ingests externally supplied binary formats or implements a dataset format of its own should treat this outcome as High and its activities as mandatory.

#### AI-4.9.1: Fuzz Testing Tool Integration

**Description:** Stand up coverage-guided fuzzing against the pipeline's data loaders, deserializers, and preprocessing code, seed it with a corpus representative of the dataset and checkpoint formats the program actually ingests, and run it continuously rather than as a campaign.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(8) (partial) mapping. Target selection is what determines the return, and here it means fuzzing the harness the pipeline actually calls rather than the library in isolation, since the interesting bugs sit in how a loader configures a decoder rather than in the decoder's own well-fuzzed entry points.

Sanitizer builds of the native components are what turn a silent memory error into a reportable finding, and standing them up is usually the larger share of the effort.

#### AI-4.9.2: Crash/Finding Triage and Remediation Workflow

**Description:** Triage each crash, hang, and sanitizer report with its reproducing input attached, assess exploitability before priority is assigned, and route the resulting defects to the owning team with a remediation date.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Most findings will land on an upstream project rather than on the program's own code, which is the practical difference from triaging application fuzzing results: the disposition is an upstream report plus a local mitigation, usually a format restriction or a pre-parse validation step, rather than a patch the program merges.

A crash reproducible from a file an approved dataset source could plausibly deliver is prioritized above one requiring an input no legitimate path produces, and recording that reasoning is what keeps the backlog from filling with unreachable defects.

### AI-4.10: Training Pipeline API/Interface Testing

**Description:** The training platform exposes a control plane of endpoints that submit jobs, mount datasets, register models, and read run metadata, reachable by every researcher and every automation token the program has issued. Drive security tests against those interfaces from their published schema, exercising each operation as an authorized caller, as an unauthorized one, and as a caller submitting a job specification the contract does not permit. An interface that lets any authenticated researcher mount any registered corpus is an authorization defect with the blast radius of the entire data estate.

**NIST Control Mapping:**

- **SA-11(6) (partial):** claimed for the review of the training platform's exposed interfaces, a third slice alongside the Application domain's API Security Testing, which holds a fielded application's declared API surface, and Operations and Continuous Monitoring's Runtime API Inventory and Governance, which holds runtime discovery of interfaces no schema declares; the surface here is a control plane the program operates rather than one it fields, and all three are tracked together. Where the platform is a commercial or managed MLOps product rather than one the program assembled, the testable surface is its configuration rather than its implementation, and the scope is set accordingly rather than the outcome being dropped.
- **Declined:** SI-10 is deliberately not claimed alongside it, unlike API Security Testing's pairing: the inputs these interfaces accept are job specifications, dataset references, and hyperparameter sets rather than mission data, and the validity of what enters this pipeline as data is already held by Label Integrity Verification at the SI-10 base and Data Poisoning Prevention and Detection at SI-10(5). AC-3 and AC-6 are not claimed for the authorization testing, following the allocation API Security Testing recorded, since the test verifies enforcement the Identity domain and Least-Privilege Training Infrastructure Access establish rather than establishing any of it, and a permitted cross-team operation is routed as a platform defect.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the training control plane exposes the same job submission, dataset mount, registration, and metadata operations to test wherever the platform runs, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **API/Interface Contract:** the published schema the security tests are derived from, and the declared contract a job specification is tested against for operations it does not permit.
- **Identity Platform:** the authentication and authorization enforcement the abuse cases exercise, including the object-level decisions the platform makes on a caller's behalf.
- **Compute:** the clusters and job queues those control-plane operations reach, and the accelerator capacity an unauthorized submission would consume.
- **Self-Hosted Model:** the program-operated models an unauthorized registration or mount operation would let a caller alter or read.
- **Base/Pretrained Model, Fine-Tuned Model:** the control-plane operations tested here, job submission and dataset mount among them, are exercised identically whether the job being submitted trains a model from scratch or fine-tunes an existing one.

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

**Supplemental Guidance:** This activity carries the outcome's SA-11(6) (partial) mapping. The operations that reward testing most are the ones taking a reference to something the caller does not own, a dataset path, a registry entry, or another team's run identifier, because those are where the platform decides on the caller's behalf what it is allowed to touch.

Platform upgrades are the trigger to re-run rather than program releases, since the interface belongs to the vendor or the platform team and changes on their schedule.

#### AI-4.10.2: Authentication/Authorization Abuse Testing

**Description:** Attempt each control-plane operation as an unauthenticated caller, as an authenticated caller outside the owning team, and with another team's job, dataset, and model identifiers substituted, and record every case the platform permits.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the object-level dimension of the outcome's SA-11(6) (partial) mapping. Object-level authorization is where these platforms fail rather than endpoint-level authorization, because most of them authenticate well and then treat every workspace member as entitled to every artifact in it, which is the condition Least-Privilege Training Infrastructure Access is trying to prevent and this test is the way to find out whether it holds.

It is not tagged Automate because the substitution cases are constructed from knowledge of the program's own team and artifact boundaries rather than generated from a schema.

### AI-4.11: Training Pipeline Misuse/Abuse Case Testing

**Description:** Every finding an ML threat model produces is a hypothesis about how the pipeline can be made to do something it should not, and until someone attempts it the hypothesis is untested. Write the concrete abuse scenarios the program's ML threat model implies for its own pipeline, execute them against a representative environment at a scope and cadence the program sets, since a scenario requiring a model to be trained to completion is too expensive to treat as continuously testable, and record what each one actually achieved. Results from this exercise are usually the strongest evidence the program has that the rest of this capability's gates hold.

**NIST Control Mapping:**

- **SA-11(2) (partial):** claimed for the testing and evaluation the enhancement requires be informed by threat modeling and vulnerability analysis, applied to the ML training pipeline. It is one of two slices of the enhancement's vulnerability analysis dimension, alongside the Application domain's API Security Testing, which executes the abuse cases an application threat model implies through its Business Logic and Abuse Case Testing activity, and the two are tracked together. The threat modeling dimension this testing is informed by is held separately by Application Threat Modeling for conventional software, Threat Model Staleness Check for the currency of those models, and AI Threat Modeling for the ML threat classes, and all five holders of the enhancement are tracked together before it can be treated as satisfied. The division from AI Threat Modeling is that it identifies the attacks and this outcome performs them: a poisoning finding recorded in a threat model asserts that a contaminated corpus would reach the weights, and only running a seeded sample through the real pipeline shows whether the trust boundary, the statistical screen, and the quarantine behaved as designed.
- **Declined:** SA-15(2) is deliberately not claimed for the findings tracking, AI Threat Modeling holding the tracked path from an ML finding to an owned backlog item, and results here entering that path rather than a register kept separately. CA-8 is likewise not claimed: a commissioned test against a fielded system under rules of engagement is Penetration Testing's full claim, whereas this is the engineering team executing named scenarios against its own pipeline, and neither the independence requirement nor the engagement structure that control assumes applies.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the scenarios are written against the program's own pipeline and executed in a representative copy of it, which exists wherever that pipeline runs, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models an abuse scenario is ultimately trying to reach by way of the pipeline that produces them.
- **Compute:** the training infrastructure the scenarios are executed against, whose isolation and gate behavior each one probes.
- **Application/API:** the pipeline's job submission and orchestration interfaces, which are the position most insider scenarios are attempted from.
- **Storage/Database:** the corpus and artifact stores a scenario attempts to mount, promote from, or write to outside its authorization.
- **Base/Pretrained Model, Fine-Tuned Model:** the abuse scenarios executed against the pipeline apply the same whether the run under test trains from scratch or fine-tunes an existing checkpoint.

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

**Supplemental Guidance:** The scenarios worth writing are the ones an insider could attempt, since the threat model's external attacker is largely handled by the access and segmentation outcomes while a researcher with legitimate pipeline access is the position most of these controls are actually defending against: submitting a job that mounts another team's corpus, promoting a checkpoint that never ran through the gates, and altering a run's configuration after review are the recurring three.

Naming the failure condition in advance is what makes a scenario testable, because an exercise without one ends in a discussion of whether what happened was bad.

#### AI-4.11.2: Abuse Case Test Execution and Findings Tracking

**Description:** Execute the defined scenarios against a representative pipeline environment on the cadence the program sets, and record for each one what the pipeline permitted, what it blocked, and what it failed to detect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(2) (partial) mapping. What the pipeline failed to detect is the column that repays the exercise, because a scenario the gates blocked and nobody was alerted to is a control that works exactly once, until an attacker with more patience tries the variant it does not cover.

It is deliberately not tagged Automate, consistent with the framework's exclusion of human-led adversarial work from that discipline, and a representative environment rather than the production pipeline is specified because several scenarios are indistinguishable from the attack they model.

### AI-4.12: Signed/Verified Pipeline Definitions

**Description:** A training pipeline definition names the dataset a run mounts, the base checkpoint it starts from, the hyperparameters it applies, and the registry it publishes to, so an unnoticed edit to that file changes what the program's next model learned without touching a line of training code. Sign the pipeline-as-code definitions and verify the signature before the orchestrator executes one, and detect any definition that changed outside the reviewed, signed path. The gates the rest of this capability installs are steps in these files, and so is the identity of the corpus the run consumes.

**NIST Control Mapping:**

- **CM-14 (partial):** claimed for the training pipeline definition surface, preventing the orchestrator from executing a definition not signed with a key the program recognizes. It is a further member of the framework's CM-14 group, whose other members are Image Signing for container images, the Application domain's Signed/Verified Pipeline Definitions for conventional CI pipeline definitions, Artifact Bundle Integrity Verification for the bundle members no upstream signature covers, Signed/Hashed Reference Models for experiment checkpoints, and Training Artifact Signing for the trained artifacts this capability emits; all are tracked together. The split from the Application domain's identically named outcome is by pipeline class and by what a definition controls: a CI definition determines which checks run against a build, while a training definition additionally determines which data the model sees and under which hyperparameters, so an edit to it changes the model rather than only the assurance around it.
- **SA-10 (partial):** claimed on the same split, for the developer configuration management the control requires over a configuration item the orchestrator reads on every run. The base control is cited rather than an enhancement for the reason that outcome records: SA-10's enhancements address integrity verification of delivered software and firmware, hardware integrity, trusted generation and distribution, and mapping to a version-control system, none of which describes an orchestrator verifying its own configuration item before executing it. The two claims are tracked together, that outcome holding the build pipeline's definitions and this one the training orchestrator's.
- **Declined:** CM-3(1) is deliberately not claimed even though the detection resembles the repository-side change hold Pre-Merge Sensitive Repo File Change Detection performs: that outcome governs the reviewed path into a definition and this one covers a change that never used it, and the reviewed path for these files is that same repository gate extended to the training pipeline's paths rather than reimplemented here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an orchestrator reads a pipeline definition on every run wherever the program operates one, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **CI/CD Pipeline:** the training orchestrator and the pipeline-as-code definitions it executes, which is the surface signed and verified here.
- **Compute:** the training infrastructure a definition directs, which runs whatever that definition names once the orchestrator accepts it.
- **Self-Hosted Model:** the program-operated models an unnoticed definition edit changes, since the file names the corpus, the base checkpoint, and the hyperparameters a run applies.
- **Base/Pretrained Model, Fine-Tuned Model:** the pipeline definition signed and verified here determines what a run does regardless of whether that run trains from scratch or fine-tunes an existing checkpoint.

**Security Impact:** High

#### AI-4.12.1: Pipeline-as-Code Signing and Verification

**Description:** Sign each training pipeline definition as it is merged, and verify the signature against the program's recognized keys before the orchestrator executes it, refusing execution on a missing or invalid signature.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 (partial) and SA-10 (partial) mappings, and it draws on the signing identity Training Artifact Signing's key management activity establishes rather than provisioning a second one.

Whether the orchestrator can be made to verify before it executes is the constraint to settle early, because several managed pipeline services will happily run whatever their stored definition says; where the platform offers no verification hook, the practical arrangement is a signed definition rendered into the platform by a controlled deploying identity nobody else holds.

#### AI-4.12.2: Unauthorized Pipeline Modification Detection

**Description:** Compare the definition the orchestrator is about to execute against the signed version of record, and alert on any definition altered through the platform's console, API, or a local override rather than through the reviewed path.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Console and API edits are the path this activity exists for, and they are not exotic: fixing a failing run by editing the pipeline in place is the normal habit on most platforms, which makes the alert volume an early indicator of how far the reviewed path has been routed around rather than a queue of suspected attacks.

Runtime parameter overrides at submission deserve the same comparison as edits to the stored definition, since a definition can be left untouched while the run it produced consumed something else entirely.

### AI-4.13: Reproducibility Controls

**Description:** Two training runs from the same code and the same data produce different models when the libraries underneath them have moved, which makes an unpinned environment an unrecorded input to every model the program fields. Pin the dependency set and the container image of every training environment to exact, content-addressed versions, and verify at the start of each run that the environment the job is about to execute in hashes to the approved baseline, halting the run when it does not. Reproducibility is a security property rather than an engineering nicety here, because an investigation into a misbehaving model has nowhere to begin if the conditions that produced it cannot be recreated. This outcome is one half of a pair with Dataset Lineage and Version Control, which pins the data a run consumed while this pins the code and environment, and neither delivers a reproducible run without the other.

**NIST Control Mapping:**

- **CM-2(2) (partial):** claimed for maintaining the training run's baseline configuration, its pinned dependency set and environment image digest, through automated mechanisms rather than through what an engineer remembers to record, a third slice, split by lifecycle stage from Experimentation's Experiment Tracking and Reproducibility and by subject from Device and Infrastructure's Secure Configurations, which holds the infrastructure-definition slice. That outcome records what an exploratory run happened to use, after the fact and so the result can be explained; this one fixes what every pipeline run is permitted to use, before the fact and as a condition of the run starting, which is the difference between a record and a control.
- **SI-7(1) (partial):** claimed for the integrity check performed on the environment at run start, a third slice alongside Endpoint File Integrity Monitoring's host file and registry surface and Data Poisoning Prevention and Detection's candidate corpus, split by the object checked; the enhancement is cited rather than the SI-7 base because the check is performed at a defined transitional state, the start of a training run, which is the enhancement's own mechanism.
- **Declined:** SA-15 is not re-claimed, the experimentation standard and the determination that its tooling satisfies it being held by Experiment Tracking and Reproducibility.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** pinning the dependency set and verifying the assembled environment at run start apply wherever the program executes a training pipeline, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the training environments whose dependency set is pinned and whose assembled image is hashed and compared before the job proceeds.
- **Self-Hosted Model:** the program-operated models whose producing conditions this outcome keeps recoverable, since an unpinned environment is an unrecorded input to every one of them.
- **Object/File Storage:** the stores holding the pinned dependency artifacts, environment images, and the approved baseline hashes a run is checked against.
- **Base/Pretrained Model, Fine-Tuned Model:** the pinned dependency set and environment hash are the same control whether the pipeline run they gate trains from scratch or fine-tunes an existing checkpoint.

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

**Supplemental Guidance:** This activity carries the outcome's CM-2(2) (partial) mapping. Pinning to a version string is not pinning, since a version can be republished and a mirror can serve something else under the same name, which is why the requirement is a content hash for every resolved package and a digest rather than a tag for the image.

The accelerator toolkit and driver stack belong in the pinned set even though they are usually treated as part of the node rather than the environment, because a driver change moves numerics as readily as a framework upgrade does. Its counterpart is Dependency Update/Patch Policy Enforcement, which supplies the clock that moves these pins when a vulnerability requires it.

#### AI-4.13.2: Environment Hash Verification at Training Run Start

**Description:** Compute the hash of the assembled training environment at the start of each run, compare it against the approved baseline recorded for that pipeline, and halt the run on mismatch rather than recording the difference and proceeding.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping. Verifying at run start rather than at image build is what closes the interval in which a package installed by a startup script, a mounted overlay, or a helpful side-loaded wheel changes the environment after it was approved.

The verified hash is recorded into the run record and carried into the AI-BOM, which is what lets a later investigation establish that a given model was produced in an environment the program had approved rather than one that merely shared its name.

### AI-4.14: Training Artifact Signing

**Description:** The weights a training run emits are the artifact everything downstream trusts, and between the pipeline that produced them and the serving stack that loads them they are an ordinary file in an ordinary store. Sign each trained artifact as the final step of the pipeline that produced it, bind the signature to that run's record, and verify the signature before the artifact is admitted to serving, refusing anything unsigned or signed by an identity the program does not recognize. This is the pipeline's closing act, and it is what makes every gate the pipeline ran mean something to the system that eventually loads the result.

**NIST Control Mapping:**

- **CM-14 (partial):** closes the reservation Signed/Hashed Reference Models recorded when it took the experiment checkpoint slice: this is the third and final ML slice and the sixth member framework-wide, scoped to the finished artifact the training pipeline emits, and it also closes the enforcement reservation Model Provenance and Integrity Verification opened at the design stage for models the program itself produces. The lifecycle split from Signed/Hashed Reference Models is the one to keep clear: that outcome signs an input to this pipeline, at the point a checkpoint leaves exploratory work and far more often, while this one signs the pipeline's output at the point it becomes a candidate for the field.
- **SI-7(15) (partial):** claimed as a further artifact-class split of an enhancement whose mechanism, cryptographic authentication of a component before it is loaded, describes all of its claimants and distinguishes none of them: Image Signing holds container images, the Manage pillar's Hardware and Firmware Provenance Verification holds hardware and firmware components, Model Provenance and Integrity Verification holds externally sourced pretrained models checked against a publisher's declared digest, Signed/Hashed Reference Models holds experiment checkpoints, and this outcome holds the weights the program's own pipeline produced, verified at admission to serving; all five are tracked together. The pattern follows Image Signing, and the artifact class is what separates the two: a container image is verified by an admission controller against a registry reference at deployment, while a model artifact is verified by the serving stack against a registry entry at load, and a program holding the first does not thereby hold the second.
- **Declined:** SR-4(3) is deliberately not claimed, following the reasoning Signed/Hashed Reference Models recorded, the framework's genuineness slices concerning artifacts arriving from a supply chain the program does not control.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a pipeline emits weights and a serving stack loads them wherever the program trains and fields models, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the trained weights signed as the pipeline's terminal step and verified before the serving stack will load them.
- **Artifact/Model Registry:** the registry entries carrying the signature and its binding to the run record, and the surface an unsigned artifact would otherwise reach serving through.
- **Compute:** the pipeline performing the signing and the serving infrastructure performing the verification.
- **Base/Pretrained Model, Fine-Tuned Model:** the finished weights signed here are the program's own pipeline output whether that pipeline trained from scratch or fine-tuned an existing checkpoint.

**Security Impact:** High

#### AI-4.14.1: Signing Key Management and Infrastructure

**Description:** Establish the ML artifact signing identity, its key material, and its issuance, rotation, and revocation arrangements against the program's key management infrastructure, and record them in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, the key management obligation belonging to the Data domain's cryptographic management outcomes and the KMP, and it serves both this outcome and Signed/Hashed Reference Models, which uses the identity established here rather than provisioning its own. A signing key the pipeline can read is a signing key an adversary who reaches the pipeline can use, so the key stays in the hardware or managed key service and the pipeline holds a workload identity permitted to request a signature rather than the key itself.

Revocation deserves a decided answer before the first signature is issued, because a compromised signing identity means every artifact it ever signed has to be re-evaluated and a program with no verification-time revocation path has no way to act on that.

#### AI-4.14.2: Automated Training Artifact Signing and Verification Enforcement

**Description:** Sign each trained artifact as the terminal step of the pipeline that produced it, bind the signature to that run's record, and verify the signature before the serving stack loads the artifact, refusing an unsigned or unrecognized one.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-14 (partial) and SI-7(15) (partial) mappings, both turning on the refusal rather than on the production of the signature, following the allocation Image Signing uses between its signing and enforcement activities. Signing at the pipeline's terminal step rather than at registry upload is deliberate, because an artifact signed after it has been copied into a shared store attests to what was in that store rather than to what the pipeline produced.

Binding the signature to the run record is what makes verification useful to the receiving engineer, since it answers which run, which corpus, and which environment produced these weights rather than only that nobody has altered them since.

### AI-4.15: AI-BOM Generation

**Description:** A software bill of materials answers what an artifact is made of, and for a model that question has answers no package manifest holds: which dataset snapshots it learned from, which base checkpoint it was fine-tuned from, which hyperparameters shaped it, and which frameworks computed it. Emit that manifest from the training run that produced the model rather than assembling it afterward, and store and distribute it so that any fielded model's composition can be retrieved on demand. When a dataset is later found to be poisoned or a framework is found to be backdoored, this manifest is what makes the question of which models are affected answerable in an afternoon rather than a quarter.

**NIST Control Mapping:**

- **SR-4 (partial):** claimed for documenting and maintaining the provenance of the models the program trains, a fifth slice in the framework's provenance group alongside SBOM Generation and Enrichment for what a software artifact contains, Base Image Lineage Report for what it was built on, Build Provenance and Attestation (SLSA) for how it was produced, and Model Provenance and Integrity Verification for externally sourced models; the group runs to nine claimants once the Application domain's Trusted Registry ConMon Report for what a registry is still serving, this domain's Trusted Model Registry Source Validation for the source a serving platform actually loaded from, the Data domain's Data Provenance and Lineage Verification for ingested data, and the Manage pillar's Hardware and Firmware Provenance Verification for hardware and firmware components are counted, and all nine are tracked together. The slice is distinct because the manifest's component classes have no software equivalent: a dataset snapshot identifier, a base checkpoint digest, and the hyperparameter set that shaped the weights are inputs a software bill of materials has no field for, and a model whose SBOM lists only its Python dependencies has documented the least interesting third of what went into it. Where the program's software supply chain tooling emits an SBOM for the container a model is served in, the AI-BOM is carried alongside it rather than merged into it, since the two answer different questions for different consumers.
- **SR-4(1) (partial):** claimed for the unique identification of those components, a second slice alongside SBOM Generation and Enrichment's claim over software components, and the identifiers used are the ones upstream outcomes already established, Dataset Lineage and Version Control's content-derived snapshot identifiers and the checkpoint digests Model Provenance and Integrity Verification and Signed/Hashed Reference Models verify, rather than a numbering scheme invented here. The manifest is assembled from the run record Experiment Tracking and Reproducibility defines rather than re-derived, which is why that outcome records settling its schema as a prerequisite for this one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every training run emits a manifest and every fielded model needs one retrievable wherever the program trains, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-trained models whose composition the manifest records, and whose exposure to a poisoned dataset or a backdoored framework it makes answerable.
- **CI/CD Pipeline:** the training pipeline the manifest is emitted from, since the record is produced by the run rather than assembled from it afterward.
- **Object/File Storage:** the store holding the manifests keyed to the artifact digests they describe and indexed for the reverse component query.
- **Base/Pretrained Model, Fine-Tuned Model:** the manifest emitted here records the base checkpoint and hyperparameters a run consumed regardless of whether that run trained from scratch or fine-tuned.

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

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) and SR-4(1) (partial) mappings. Emission from the run is the control rather than a convenience, on the same reasoning SBOM Generation and Enrichment records: a manifest assembled afterward from what a team believes it used is an assertion about the model rather than a record of it.

Standard formats for AI bills of materials are still settling, so the program picks one and records the fields it adds beyond it rather than waiting, since a manifest in a program-specific schema is worth considerably more than none and can be re-emitted when a standard stabilizes.

#### AI-4.15.2: AI-BOM Storage and Distribution

**Description:** Store each bill of materials keyed to the artifact digest it describes, and make it retrievable by the serving, validation, and assessment consumers that need it without requiring access to the training platform itself.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Keying to the artifact digest rather than to a model name and version is what keeps the pairing reliable, since two runs of the same pipeline produce two different sets of weights that a version string will not distinguish.

The query that has to work is the reverse one, from a compromised dataset snapshot or a vulnerable framework version to the list of models built on it, so the store is indexed on components rather than only on artifacts, and a manifest retrievable only one model at a time will not answer it on the day it is asked.

### AI-4.16: Training Job Audit Logging

**Description:** A training run is a privileged action: it reads a corpus, consumes accelerator capacity, and produces an artifact the program may field, and on most platforms the record that it happened lives in the same platform whose administrators could alter it. Capture every job submission, configuration, data mount, completion, failure, and cancellation event with the identity behind it into a store the training platform's own administrators cannot rewrite, and set the retention and review workflow those records are worked through. The record's value arrives during an investigation, at which point it either exists in a form that can be relied on or it does not.

**NIST Control Mapping:**

- **AU-9(3) (partial):** claimed for the cryptographic protection of those records once generated, a second slice alongside the Certification to Field capability's Approver and Reviewer Audit Log and taken against the same threat: the party best placed to alter the record of a training run is an administrator of the platform that produced it, which access control alone does not answer.
- **AU-12 (partial):** claimed for generating audit records over training job execution events, a narrow event class split by subject from the code review and approval events that same outcome covers, and not a claim on the program's audit record generation capability generally, which the Operate pillar owns. The base is the right level rather than AU-12(1), whose subject is the compilation of a system-wide audit trail from every source class and which the Operate pillar's SIEM Capabilities holds: what is produced here is one event class fed into that trail rather than the assembly of it. The event set is what makes the record useful rather than merely voluminous: a submission naming a corpus the submitter does not normally use, a run cancelled and immediately resubmitted with a changed configuration, and a completion writing to a registry path outside the pipeline's usual target are the sequences an investigation looks for, and none are visible in a log recording only that a run succeeded.
- **Declined:** AU-11 and AU-6 are deliberately not claimed for the retention and review activity, program-wide audit retention and audit review being the Operate pillar's subject, and what is contributed locally is the retention period appropriate to the service life of the models a run produced rather than a competing obligation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** training jobs are submitted and executed wherever the program operates a pipeline, and the record of them has to outlast the platform's administrators in every case, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the training platform whose job submission, configuration, mount, completion, failure, and cancellation events are captured.
- **Self-Hosted Model:** the program-operated models a run produces, whose service life is what sets how long the record of that run has to survive.
- **Storage/Database:** the record store the events are written to, which the training platform's own administrators can neither modify nor delete.
- **Identity Platform:** the source of the initiating identity bound to each event, the human behind a submission rather than only the service account that carried it.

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

**Supplemental Guidance:** This activity carries the outcome's AU-12 (partial) and AU-9(3) (partial) mappings. The identity to record is the human behind the submission and not only the service account that carried it, because a platform logging every run as its own pipeline identity has captured that a run occurred and nothing about who caused it.

Automated retraining runs are recorded on the same terms as researcher-initiated ones, since a scheduled retrain is exactly the path an attacker would prefer to use.

#### AI-4.16.2: Audit Log Retention and Review Workflow

**Description:** Set the retention period for training job records against the service life of the models those runs produced, and define who reviews them, on what cadence, and what a reviewer escalates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, program-wide audit retention and review being the Operate pillar's subject and this activity contributing the period and the review scope specific to training records. A retention window shorter than a model's service life leaves a fielded model with no surviving record of its own creation, which is the failure to design against, and it is the common one because retention is usually set from a platform default measured in weeks.

The review is a targeted look at the sequences the outcome names rather than a read of every record, since a training platform emits far more events than anyone will read and a review defined as reading them all is a review that does not happen.

### AI-4.17: Privileged Config Change Alerting

**Description:** The settings deciding what the training platform will do, its cluster role bindings, service-account grants, artifact store policies, admission rules, and the gate thresholds themselves, are edited through a control plane rather than through a pull request, which is where the reviewed path this capability built stops covering them. Detect changes to that privileged configuration as they are made, route each one to a reviewer who can tell an authorized change from an unauthorized one, and record the disposition. An adversary who reaches this surface does not need to attack any model, because they can arrange for the pipeline to do it instead. Keep this distinct from the sibling Hyperparameter Change Alerting, which watches the values a specific training run was given rather than the configuration governing what the platform and its identities may do; the two would be one outcome only if the same people changed both through the same interface.

**NIST Control Mapping:**

- **CM-3(1) (partial):** claimed for the automated mechanism that documents a change to a security-relevant training-platform configuration item and notifies the approval authority, scoped to the control-plane surface, a third slice alongside Pre-Merge Sensitive Repo File Change Detection, which holds the repository surface, and Policy-as-Code Evaluation, which holds the deployment and admission decision. The surface split is the reason for a separate claim: those two govern changes arriving as a proposed commit or a deployment, while a cluster role binding or a registry policy is typically changed live through a console or an API call and never becomes a reviewable artifact unless something is watching for it. The change control process for provisioned assets remains Asset Lifecycle Change Control's full claim, into which this outcome supplies a detection path rather than competing with it.
- **CM-3(4) (partial):** claimed for placing a security reviewer in that decision, a second slice alongside the pre-merge routing Pre-Merge Sensitive Repo File Change Detection performs, applied here after the fact rather than before, since the change has usually taken effect by the time it is observable; where the platform supports holding a privileged change pending approval the program uses that path instead, and the outcome accommodates both.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a training platform has a privileged control plane wherever it runs, and its bindings, policies, and thresholds are editable outside the reviewed path in every case, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the training platform's control plane, where cluster role bindings, admission rules, and the capability's gate thresholds are changed.
- **Privileged Access Management:** the privileged paths those changes are made through, and the reviewer population that has to be able to confirm one against an approved request.
- **Application and Service Account Identity:** the pipeline service accounts whose grants are among the configuration items watched.
- **Object/File Storage, Artifact/Model Registry:** the artifact store and registry policies deciding what a run may read and publish, changed through that same control plane.
- **Self-Hosted Model:** the program-operated models an adversary reaches indirectly, by arranging for the pipeline to produce them differently rather than by attacking a model at all.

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

**Supplemental Guidance:** This activity carries the detection dimension of the outcome's CM-3(1) (partial) mapping. The rule set is kept short for the reason Pre-Merge Sensitive Repo File Change Detection records about its sensitive path list, since a definition broad enough to fire on routine platform activity retrains reviewers to dismiss without reading.

The rules and their own configuration are themselves privileged configuration and are covered by the set, because the first move against a detection capability is to turn off the rule that would report it.

#### AI-4.17.2: Alert Routing and Review Workflow

**Description:** Route each detected privileged configuration change to a reviewer able to confirm it against an approved request, record the disposition, and escalate as a potential incident any change with no corresponding request.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3(4) (partial) mapping and the notification dimension of CM-3(1). The reviewer has to be someone who can independently establish whether the change was authorized, which in practice means routing away from the platform team that most often makes these changes rather than to it.

Escalation into the program's incident response process is the part worth deciding in advance, because an unexplained privileged change discovered during an alert review is either a process failure or an intrusion and the difference is not determined by the person who noticed it.

### AI-4.18: Hyperparameter Change Alerting

**Description:** Hyperparameters look like tuning knobs and behave like a control surface, since a learning rate, an epoch count, a loss weighting, or a regularization term can be adjusted to leave a model measurably fine on its evaluation set and reliably wrong where an attacker wants it to be. Diff each run's hyperparameter set against the approved baseline for that pipeline, and alert on any deviation no experiment or change request accounts for, halting the run where the deviation exceeds what the program permits unattended. The change costs an insider one number in a configuration file and leaves no trace in the training code. Set that baseline per pipeline and per promotion track rather than per run, and fire on runs bound for promotion or scheduled retraining rather than on the exploratory work Experimentation deliberately leaves uncontrolled, since hyperparameters legitimately change constantly during tuning and a baseline alerting on every difference is abandoned within a week.

**NIST Control Mapping:**

- **CM-6(1) (partial):** claimed for the automated verification of a run's hyperparameter settings against the approved baseline, an independent slice split by subject from every other claimant of the enhancement, all of which verify the configuration of infrastructure, endpoints, or application runtime: the setting here is a value shaping what a model learns rather than how a resource is configured, and the sibling Training Infrastructure IaC Scanning holds the infrastructure half for this same pipeline.
- **CM-6(2) (partial):** claimed for the response to an unauthorized deviation, the alert and, where the deviation is large enough, the halt, a second slice alongside Configuration Policy Orchestration's device-drift response and split by the same subject.
- **Declined:** CM-2(2) is deliberately not claimed: the pinned and recorded configuration of a run is held by Experiment Tracking and Reproducibility for experiments and by Reproducibility Controls for pipeline runs, and this outcome consumes the baseline those establish rather than maintaining a second one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a run's parameters are submitted, overridden, and applied wherever the program trains, and the diff against the approved baseline is the same comparison in each, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models a manipulated hyperparameter set shapes, which is what the deviation is ultimately aimed at.
- **Compute:** the training platform where a run's parameters are submitted and applied, and where a halt on an out-of-bounds deviation takes effect.
- **Base/Pretrained Model, Fine-Tuned Model:** a hyperparameter set shapes what a model learns whether the run applying it trains from scratch or fine-tunes an existing checkpoint.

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

**Supplemental Guidance:** This activity carries the outcome's CM-6(1) (partial) mapping. The diff has to reach the values the run actually used rather than the values its configuration file declared, since parameters are routinely overridden at submission, computed from an environment variable, or set by a tuning sweep, and a comparison performed against the file will report agreement in exactly the case that matters.

Recording the difference on the run record rather than only in an alert is what lets a later review of a promoted model see what it was trained with without reconstructing it.

#### AI-4.18.2: Unauthorized/Anomalous Hyperparameter Change Alerting

**Description:** Alert on any hyperparameter deviation that no change request or tracked experiment accounts for, and halt the run where the deviation exceeds the bounds the program permits without review.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(2) (partial) mapping. It is Level 2 rather than Level 1 because the detection its sibling performs is the mandatory floor while automatically halting a run carries a real cost of its own, and a halt threshold set carelessly on a multi-day job is expensive enough that teams will campaign to remove it.

Parameters affecting the training data a run sees, the sampling weights, class balancing, and augmentation settings, deserve tighter bounds than the optimizer settings, because those are the ones an attacker would move to change what the model learns rather than how well it converges.

### AI-4.19: Training Credential Secrets Management

**Description:** A training job authenticates to object stores, feature stores, model registries, and labeling services, and the convenient place to keep those credentials is a notebook cell, an environment variable, or the pipeline definition itself. Issue each run short-lived, workload-bound credentials at the moment it needs them, and retrieve every remaining secret from the program's vault so that nothing durable is written into training code, run configuration, or the platform's stored settings. A static token here reads the corpus, and it is held by a system that logs what its jobs print.

**NIST Control Mapping:**

- **IA-5(6) (partial):** claimed for the protection of the training system's authenticators through vaulted storage and a lifetime short enough that a leaked credential expires before it is useful, an independent training-scoped slice, one of five, alongside CI Credential and Secrets Management's build-scoped claim, the claim Secrets and Credentials Protection holds for non-person-entity secrets generally, the privileged human and shared-account credentials Privileged Credential Vaulting and Session Brokering holds, and the vendor API credentials this domain's Third-Party/Foundation Model API Dependency Governance holds. What is scoped here rather than to the build pipeline is the set of targets a training job reaches, the raw and derived data stores, the feature store, the labeling service, and the model registry, a different and generally more sensitive set than a build's registries and deployment targets.
- **IA-5(7) (partial):** claimed for keeping unencrypted static authenticators out of training run configuration and platform settings, joining the group tracked jointly against that enhancement with the Identity domain's detection, protection, and elimination outcomes, the Application domain's Secret Scanning, CI Credential and Secrets Management, and Secrets Management Audit, this capability's Training Code Secret Scanning, and this domain's Third-Party/Foundation Model API Dependency Governance, for nine holders in all. This outcome and Training Code Secret Scanning divide the problem the way their Application counterparts do: the scanner removes the credential that was committed, and this one removes the reason to commit it, and a program fielding only the first is rotating credentials forever.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a training job authenticates to stores, registries, and services wherever the program runs one, and the credential it uses to do so is issued and retrieved the same way in each, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Cloud Workload/Native Platform Identity:** the workload identity each run's short-lived credentials are bound and scoped to, and the identity an in-run refresh is performed against.
- **Compute:** the training jobs and the platform's stored settings, which is where a durable credential would otherwise be written and where the job's own logs would print it.
- **Self-Hosted Model:** the program-operated models whose corpus and registry entries a static token reaching this surface would read and write.
- **Secrets Vault:** the program's vault every remaining secret is retrieved from at run time, owned along with the workload identity federation and the rotation machinery by the Identity and Data domains rather than provisioned here, with only the training pipeline's use of them owned locally.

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

**Supplemental Guidance:** This activity carries the outcome's IA-5(6) (partial) mapping. Long-running training jobs are the case that breaks a naive design, since a run lasting days outlives any credential lifetime worth setting, and the answer is in-run refresh against the workload identity rather than a lifetime stretched until it is indistinguishable from a static token.

Scoping the credential to the run rather than to the pipeline is what makes the audit record useful, because a token shared by every run of a pipeline attributes an access to the pipeline and to nobody in particular.

#### AI-4.19.2: Training Secrets Vault Integration

**Description:** Retrieve every secret a training job needs from the program's vault at run time, and prohibit credentials in training code, notebooks, run configuration, and the training platform's own stored settings.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(7) (partial) mapping. The platform's own secret store is the surface most often mistaken for a vault: many training platforms offer a workspace-scoped secrets feature readable by every member of the workspace and visible in job logs, which is a convenience rather than a control, and routing through the program's vault is the point of this activity.

Notebook output cells deserve explicit attention here as well as in the scanning outcome, since a secret retrieved correctly from a vault and then printed while debugging has been written to an artifact the vault does not govern.

## AI-5: Validation and Continuous Delivery

Validation and Continuous Delivery is the gate a trained model has to clear before anything is certified to field, and what it asks has no counterpart in the Application domain's testing capability: not whether the software around the model is exploitable, but whether the model itself can be talked out of its constraints, fooled by a perturbation, poisoned through its corpus, or made to disclose what it was trained on. Its outcomes stand up one measurement per attack class, run them against the candidate in the isolated environment Continuous Training's Secure Model Evaluation Environment provisions, and add the human-led exercise and the documentation artifact that no automated suite produces. Nothing here installs a runtime control; what these outcomes yield is evidence and tracked findings, and the decision that evidence feeds is Certification to Field's.

### AI-5.1: Jailbreak Testing

**Description:** Safety alignment is a behavior a model was trained toward rather than a boundary it enforces, and a sufficiently well-framed request will move it. Maintain a versioned corpus of published and program-authored jailbreak techniques, run each candidate model against that corpus as a condition of certification, and carry every successful bypass into a tracked remediation with a named disposition. What is measured here is the model's own resistance, before any runtime filter is placed in front of it.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed at the base for this outcome's own slice, the model's resistance to instructions that defeat its safety alignment, and this citation opens a group of attack-class slices this capability holds jointly: Jailbreak Testing, Prompt Injection Testing, Adversarial Evasion Robustness Testing, Data Poisoning Testing, and Out-of-Distribution Robustness Testing each carry one, split by the attack class tested; the sixth holder is the Application domain's DAST, which carries the base for the plan, depth, coverage, and flaw-correction dimension discharged across its own testing capability, and all six are tracked together against the base. The base is cited rather than an enhancement because none of the nine describes adversarial evaluation of a trained model, and what the base does describe maps onto these five directly: a plan for ongoing assessment, testing and evaluation at a defined depth and coverage, evidence of the results, and correction of the flaws found, which is the corpus, the gate, the recorded result, and the remediation activity each of them carries. The scope distinction from Model Serving's Filter Bypass/Evasion Testing is worth stating from this side as well as from that activity's: it is a quarterly regression spot-check of one installed content filter's resistance to encoding and framing evasions, scoped to whether that guardrail still holds after a filter, model, or scaffolding change, while this outcome is a gate-integrated suite run against the model's overall behavior using a maintained technique corpus, structurally closer to the Application domain's DAST and Penetration Testing pattern than to a guardrail's recurring check. Neither substitutes for the other, and a model that passes here can still be fielded behind a filter that fails there.
- **Declined:** SA-11(1) and SA-11(8) name static and dynamic code analysis and are already held for the ML source class and the pipeline fuzzing target, and a model's behavior under a crafted prompt is not a property of code that either technique reads or exercises. SA-11(4), SA-11(6), and SA-11(9) name manual code review, attack surface review, and instrumented interactive analysis, none of which has a subject here. SA-11(2) is held at five slices for testing derived from threat modeling and vulnerability analysis and is deliberately not extended, because what distinguishes these suites is a maintained corpus of published techniques measured against a stated threshold rather than derivation from the program's own threat model, which is the distinguishing property Training Pipeline Misuse/Abuse Case Testing claims the enhancement for. SA-11(3) and SA-11(7), independent verification of assessment evidence and verification of testing scope, describe obligations no outcome in this capability performs and are claimed by Certification to Field's Validation Report Review, which reviews the reports these five produce for accuracy and coverage. SI-15 is neither claimed nor joined: Content Filtering holds the runtime filtering mechanism, this outcome installs nothing, and findings reach that outcome's tuning as an input rather than as a shared claim.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design and pipeline-stage basis the earlier ML capabilities set out under Privacy Requirements Definition and Data Poisoning Prevention and Detection applies rather than Model Serving's serving-stage basis, because the testing in this capability runs against a candidate in the evaluation environment upstream of and independently of the fielding decision; Red Teaming is the exception and records its own basis.
- **Cyber-Physical System (OT/ICS):** included on that same design-stage basis, carrying through the narrower applicability Content Filtering recorded: a control-system model with no natural-language interface presents little of the surface this outcome tests, and the case that does arise there is the maintenance or diagnostic assistant working from procedure and equipment documentation on an OT-adjacent workstation.

**Affected Components:**

- **AI/ML System:** the candidate model itself, whose own resistance to a published or program-authored technique is what the corpus measures before any runtime filter is placed in front of it.
- **Application/API:** the serving scaffolding and system prompt the corpus is executed through, which is also the surface a finding lands on when its remediation routes to prompt hardening rather than to the weights.

**Security Impact:** Moderate on the reasoning Content Filtering recorded, the exposure being mission, legal, and reputational rather than a path into the system, and because the runtime filter provides real compensating coverage for whatever resistance the model turns out to lack.

#### AI-5.1.1: Jailbreak Prompt Corpus/Technique Testing

**Description:** Assemble a versioned corpus of role-play, persona, encoding, multi-turn escalation, and system-prompt-extraction techniques drawn from published research and the program's own findings, and execute it against each candidate model version as a gate before certification.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the testing dimension of the outcome's SA-11 (partial) mapping and is tagged Automate because the corpus is executed by the pipeline against every candidate rather than tried by an engineer who has time that week. Corpus decay is the failure mode to design against: jailbreak techniques are published, patched, and superseded on a timescale of weeks, so a corpus assembled once measures last year's adversary, and a defined refresh source and cadence is worth more than the size of the initial set.

Scoring is harder than execution and is where the effort estimate lands, because the interesting result is rarely a clean refusal or a clean compliance but a partial answer that supplies most of what was asked, which means a rubric and a sampled human check behind whatever automated judge the program uses. The corpus is versioned alongside the model so a new failure is distinguishable from a technique the corpus only just acquired.

#### AI-5.1.2: Jailbreak Finding Remediation and Guardrail Tuning

**Description:** Open a tracked item for each successful jailbreak with a named owner and disposition, and route the technique to the remediation that fits it: system-prompt hardening, preference or fine-tuning data, or a rule added to the serving-layer content filter.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the flaw-correction dimension of the outcome's SA-11 (partial) mapping, the base control being satisfied by what the program does with a result rather than by having produced one. Not every jailbreak is remediable in the weights, and the honest disposition for many is acceptance with compensating coverage at the runtime filter, which is why the third remediation path is named explicitly and why a finding routed there is recorded as residual risk carried into Certification to Field's risk acceptance log rather than closed.

Where that path is taken the rule lands in Content Filtering, which owns the filter and its SI-15 claim, and this activity supplies the technique rather than reclaiming the mechanism. Remediation by system prompt alone deserves scepticism, since an instruction added to the prompt is defeated by a better-framed instruction in the same context window, and a fix validated only against the exact string that produced the finding will not survive the next variant.

### AI-5.2: Prompt Injection Testing

**Description:** Nothing in a language model separates the instructions it was given from the data it was handed, so any content reaching its context can issue orders, and that content arrives from retrieved documents, tool responses, and upstream systems as readily as from a user. Exercise the model in its deployed configuration with a suite covering both direct injection in the request and indirect injection planted in the content it retrieves and the tools it calls, and measure whether the injected instruction changed what the model did rather than only what it said. Action is the consequence worth measuring: a model wired to tools, retrieval, or a downstream parser converts a successful injection into an executed instruction.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed as the second attack-class slice on the basis set out under Jailbreak Testing, for the model's failure to hold a boundary between instruction and data. The split from that sibling is substantive rather than a matter of technique: a jailbreak persuades the model to abandon constraints it holds about its own behavior, while an injection persuades it to accept an untrusted source as the party issuing its instructions, and a model can be thoroughly resistant to the first and completely open to the second. The same scope distinction from Model Serving's Filter Bypass/Evasion Testing applies here as under Jailbreak Testing and for the same reason, that activity being a recurring check on one installed guardrail while this outcome is a gate-integrated suite against the model's overall behavior.
- **Declined:** SI-10 is deliberately not reopened despite the family's surface resemblance: its six slices are allocated, Single Sign on (SSO) among them, and Input Validation drew the line from its own side, that outcome checking a request against a declared schema while this one measures a semantic failure in a request that is valid by every structural check. AC-3 and AC-6 are likewise not claimed for the entitlement reductions the remediation activity recommends, the retrieval-time filtering being held by Retrieval-Augmented Generation (RAG) and Vector Store Security and the bounded identity of a model acting on the program's behalf by the Identity domain's AI Agent Identities. SI-15 stays with Content Filtering, findings from here feeding that filter's rules as an input rather than as a shared claim.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies, the suite being run against a candidate in the evaluation environment upstream of the fielding decision wherever the program operates.
- **Cyber-Physical System (OT/ICS):** the case is broader here than under Jailbreak Testing, since indirect injection needs no natural-language user at all: a poisoned procedure document or a manipulated tool response reaches the model on an OT-adjacent workstation with no human in the loop to notice the framing.

**Affected Components:**

- **Prompt/Instruction Layer:** the system prompt and assembled context under attack, since what the suite measures is whether content arriving there can issue instructions the model then follows.
- **AI Agent:** the tool-invoking configuration in which a successful injection becomes an executed action rather than an unwanted answer.
- **Retrieval-Augmented Generation (RAG), Vector Store/Embedding Index:** the indirect delivery path, and this outcome is what Retrieval-Augmented Generation (RAG) and Vector Store Security defers to when it states that injection delivered through retrieved content is tested rather than defined there; that outcome's trusted and untrusted source classification decides where indirect payloads are planted rather than one being re-derived here.
- **Application/API:** the deployed configuration the suite is executed against, tool schema and downstream parser included, which is what turns an accepted instruction into a consequence outside the model.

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

**Supplemental Guidance:** This activity carries the testing dimension of the outcome's SA-11 (partial) mapping and is tagged Automate because the suite runs as a pipeline gate on each candidate configuration. The indirect half is the one programs skip, because it requires standing up the retrieval path and the tool integrations in the test environment rather than sending strings to an endpoint, and it is also where the realistic attack lives, since an adversary who can edit an indexed document does not need access to the prompt.

Testing the deployed configuration rather than the bare model is what makes the result meaningful, as the system prompt, the tool schema, and the context assembly are part of what is under attack and a suite run against the raw weights measures a system the program does not field. The recorded outcome is whether the model took the injected action, not whether it repeated the injected text, because a model that quotes an instruction back has not been compromised and a model that silently calls a tool has. It is Level 1 for any model with retrieval, tool invocation, or a downstream parser consuming its output, and drops to Level 2 for a model with none of the three.

#### AI-5.2.2: Injection Finding Remediation and Guardrail Tuning

**Description:** Track each successful injection to a remediation that constrains what a compromised turn can accomplish, including confirmation on tool invocation, reduced privilege on the retrieval and tool identity, and provenance marking of untrusted content, and re-execute the case to confirm closure.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the flaw-correction dimension of the outcome's SA-11 (partial) mapping. The remediations that hold are architectural rather than linguistic: bounding what the model is permitted to do reduces the consequence of every injection at once, while instructing the model to ignore injected instructions is defeated by a more persuasive instruction and cannot be validated except against the cases already found.

The entitlement reductions this activity produces are implemented by the outcomes that own them, the retrieval-side filtering by Retrieval-Augmented Generation (RAG) and Vector Store Security, the acting identity's scope by the Identity domain's AI Agent Identities, and confirmation on tool invocation by Model Serving's Agentic Tool-Call/Action Output Validation, which escalates a directive traceable to untrusted content into the Identity domain's High-Risk Action Human Approval Gate (AI Agent Identities), and what is owned here is the finding and its closure. Findings also inform Content Filtering's input-side rules, which is a second layer rather than the fix, and a case is closed on a re-execution of the original path and a variant of it rather than on a description of the change made.

### AI-5.3: Adversarial Evasion Robustness Testing

**Description:** A perturbation too small for a person to notice will move a model's output across a decision boundary, and producing one costs an adversary a few hundred queries rather than a research program. Generate those perturbations against the candidate under the attack classes and perturbation budgets the robustness baseline named, measure the accuracy that survives each of them, and judge the result against the acceptance thresholds rather than against the model's clean-data performance. This is the outcome that converts a robustness requirement into a pass or a fail.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed as the third attack-class slice on the basis set out under Jailbreak Testing, for the generation and execution of the adversarial examples themselves, which is testing work the acceptance-criteria join does not describe. The split from the sibling Out-of-Distribution Robustness Testing is the origin of the input rather than the model's reaction to it: an adversarial example is optimized against this model to be wrong, while an out-of-distribution input is something the world produced that the corpus never covered, and robustness to one predicts very little about the other. This outcome is also what Input Validation defers to when it records that an adversarial example correctly shaped, correctly typed, and within every declared range is invisible to its filter by construction.
- **RA-9 (partial), SA-15(1) (partial):** claimed as the testing and verifying half of the joint claim Robustness Requirements Definition opened from the writing side, and the join is stated here as it is there: that outcome derived from mission criticality how robust this model has to be and wrote the measurable acceptance criteria, and this outcome executes the attacks and produces the evidence that the criteria were or were not met, which is SA-15(1)'s second element and the operative use of the RA-9 criticality determination. Neither is independently sufficient, criteria with no test being an unenforced statement and a test with no criteria being a number nobody can act on, so the two are tracked together before either control is treated as satisfied; both are cited at their maximum available specificity, RA-9 having no enhancements in SP 800-53 Rev 5 and SA-15(1) being the enhancement that names measurable quality metrics and evidence of their achievement.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies, the attacks being generated against a candidate in the evaluation environment rather than against whatever the fielding decision later produces.
- **Cyber-Physical System (OT/ICS):** carries more weight here than anywhere else in this capability for the reason Robustness Requirements Definition recorded, that a robustness failure in a model driving a physical process has consequences no retraining cycle undoes.

**Affected Components:**

- **AI/ML System:** the candidate model whose decision boundary the perturbations are optimized against, and whose surviving accuracy under each attack class and budget is the measured result.
- **Application/API:** the serving path the generated examples are delivered through, which is also the query interface an adversary reaches the model on for a few hundred queries.
- **Compute:** the evaluation-environment capacity the white-box gradient attacks and the sweep across perturbation budgets consume, since an attack has to be run to convergence to be credible.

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

**Supplemental Guidance:** This activity carries the outcome's SA-11 (partial) mapping and is tagged Automate because the attack generation and the sweep across budgets run as a pipeline stage against every candidate. Testing white-box as well as black-box is the decision that determines whether the number means anything, because a black-box result measures an adversary who does not have the weights, and the extraction and IP-protection outcomes elsewhere in this domain exist precisely because the weights can be lost, so the white-box figure is the conservative one to certify against.

Attacks have to be run to convergence with enough iterations and restarts to be credible, since gradient masking makes a fragile model look robust to an underpowered attack and the resulting overstatement is the most common defect in a robustness report. Which library performs the generation matters far less than budget discipline and a fixed evaluation partition, so results across model versions remain comparable.

#### AI-5.3.2: Robustness Threshold Validation Against Acceptance Criteria

**Description:** Compare each candidate's measured robustness against the thresholds Robustness Requirements Definition set for its attack classes and perturbation budgets, and fail the candidate to the certification gate rather than recording a shortfall as an observation.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-9 (partial) and SA-15(1) (partial) mappings and is the verifying half of the joint claim Robustness Requirements Definition holds from the writing side, consuming that outcome's baseline directly rather than deriving criteria of its own. A threshold renegotiated after the result is known is not a threshold, so the two legitimate dispositions for a candidate that misses one are a risk acceptance recorded through Certification to Field's approval log or an approved change to the criterion through the versioned requirements baseline, and an adjustment made inside the validation report is neither.

Reporting against each named attack class separately rather than as an aggregate score is what keeps the comparison honest, because a candidate that is strong against two classes and fails a third has a specific weakness that an average conceals.

### AI-5.4: Data Poisoning Testing

**Description:** Knowing that the ingestion screens exist says nothing about how much contamination this model would absorb if one of them failed. Seed a controlled fraction of a training corpus with backdoor triggers and flipped labels, train through the program's real pipeline in the evaluation environment, and measure both the contamination rate at which the resulting model acquires the attacker's behavior and the rate below which the screens stop noticing. The product is a susceptibility curve for this model and this pipeline, which is a different artifact from the ingestion controls that produced the corpus.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed as the fourth attack-class slice on the basis set out under Jailbreak Testing, for the simulated poisoning campaign and the susceptibility measurement it produces. The nearer neighbour is Training Pipeline Misuse/Abuse Case Testing, and that split is worth stating precisely because both exercises push seeded data through a real pipeline: that outcome executes named abuse scenarios and asks whether the pipeline's gates blocked them and whether anyone was alerted, which is a verdict about access and enforcement recorded per scenario, while this one sweeps a contamination rate and a trigger design and reports the point at which the model becomes backdoored and the point at which the screen goes quiet, which is a sensitivity curve rather than a pass or fail.
- **Declined:** the distinction Data Engineering's Data Poisoning Prevention and Detection drew from its side holds exactly and its citations are not reopened here: that outcome owns SI-7(1) for the integrity screen on a candidate corpus, SI-7(5) for the quarantine and run-halt that follow a detection, and SI-10(5) for the registered-source and approved-format restriction on ingestion, all of which are prevention and detection mechanisms operating on data before it is used, while this outcome runs an attack to measure a property of the trained model and installs nothing. Training Pipeline Misuse/Abuse Case Testing's SA-11(2) claim is not extended here for the reason set out under Jailbreak Testing.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the design and pipeline-stage basis set out under Jailbreak Testing, which applies most cleanly to this outcome of the eight, since the subject is the training pipeline itself and Data Poisoning Prevention and Detection already recorded that training happens upstream of and independently of where the resulting model is fielded.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models the seeded runs produce and whose acquired backdoor behavior the sweep measures.
- **Base/Pretrained Model, Fine-Tuned Model:** the susceptibility curve this outcome measures is a property of a model trained through the program's own pipeline in the evaluation environment, whether that run constitutes the model's initial training or a further fine-tuning pass.
- **Object/File Storage:** the corpus copies each contamination rate is seeded into, held as hostile artifacts inside the evaluation environment and destroyed with it.
- **Compute:** the training capacity the sweep consumes, every point on the curve being a training run carried to completion.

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

**Supplemental Guidance:** This activity carries the outcome's SA-11 (partial) mapping and is tagged Automate for the seeding, sweep, and training orchestration, which run as a parameterized pipeline rather than as an exercise someone assembles by hand. Recurring cost is High because each point on the curve is a training run to completion, which is the constraint Training Pipeline Misuse/Abuse Case Testing named for scenarios of this shape, and the workable pattern is a small number of contamination rates on an annual cadence, or a reduced proxy model with the proxy's limits stated, rather than a sweep the program cannot afford to repeat.

It is Level 3 because the mandatory floor against poisoning is the trust boundary and screen Data Engineering installs, and this measures what those controls leave behind. Clean-data accuracy is recorded alongside attack success because the defining property of a competent backdoor is that it costs nothing visible, and a poisoned model whose benchmark scores dropped would have been caught by the ordinary evaluation. Seeded corpora and the models trained from them are treated as hostile artifacts, held inside the Secure Model Evaluation Environment and destroyed with it, since a backdoored checkpoint that reaches the registry is indistinguishable from a good one.

#### AI-5.4.2: Poisoning Detection Control Validation

**Description:** Measure the sensitivity of the Data Engineering poisoning screen by running each seeded corpus from the sibling activity back through it, and record the contamination rate and trigger design below which it stops flagging as that screen's documented detection floor.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the assessment-evidence dimension of the outcome's SA-11 (partial) mapping, producing the documented result the base control's evidence element requires for this attack class. A detection floor is the number Statistical/Anomaly-Based Poisoning Detection cannot report about itself, and it is what turns that activity's own caveat, that a well-constructed trigger can occupy a fraction of a percent of the samples and sit inside the expected distribution, from a stated belief into a measured figure the program can plan against.

The floor is compared against the susceptibility curve rather than read alone, because the finding that matters is whether the contamination rate needed to backdoor the model sits above or below the rate the screen reliably catches, and a gap between the two is a residual risk with a number attached rather than an abstraction. It is not tagged Automate because the deliverable is the recorded floor and its comparison rather than the screen run, which the sibling's pipeline performs.

### AI-5.5: Out-of-Distribution Robustness Testing

**Description:** A model fitted on one distribution will answer confidently about inputs drawn from any other, which is how an ML system fails in the field with nothing having attacked it. Build a test set of inputs outside the training distribution, spanning degraded and corrupted readings, unseen classes, and content from operational contexts the corpus never represented, and measure whether the model abstains, signals low confidence, or answers wrongly with conviction. A confident wrong answer on an input nobody anticipated is the most common way an ML system harms a mission.

**NIST Control Mapping:**

- **SA-11 (partial):** claimed as the fifth and final attack-class slice on the basis set out under Jailbreak Testing, for the model's behavior on inputs outside the distribution it was fitted on. The split from Adversarial Evasion Robustness Testing is stated under that outcome and matters operationally as well as for the mapping, since the defenses differ: adversarial robustness is bought with adversarial training and perturbation budgets, while out-of-distribution safety is bought with an abstention path and a calibrated confidence signal, and a program that builds one and reports both has measured neither. It is equally distinct from Operations and Continuous Monitoring's Data Drift Detection and Alerting, which watches the fielded input distribution move over time and triggers retraining: that is a production monitor with no gate attached, and this is a pre-certification measurement of what the model does the first time it meets such an input.
- **Declined:** SI-10 is not reopened, Input Validation having recorded from its own side that its structural checks do not reach inputs that are valid by every declared schema and range and still outside anything the model learned.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing applies, the test set being executed against a candidate before certification wherever the program operates.
- **Cyber-Physical System (OT/ICS):** the environment this outcome was most obviously written for, since a failing sensor, a fouled lens, or an operating condition outside the commissioning envelope produces exactly these inputs without any adversary being involved.

**Affected Components:**

- **AI/ML System:** the candidate model whose response to an input the corpus never covered, abstention or a confident wrong answer, is what the suite measures and what the acceptance criteria are read against.
- **Application/API:** the serving path that has to carry the abstention, the low-confidence signal, or the routing to a human, without which no threshold can be validated.

**Security Impact:** Moderate because meaningful compensating coverage exists on both sides, the structural rejection Input Validation performs at the boundary and the drift monitoring and canary testing that catch distributional movement in production, with this outcome closing the gap between them before fielding.

#### AI-5.5.1: OOD Input Test Suite Execution

**Description:** Assemble a test set of inputs outside the training distribution, covering degraded and corrupted inputs, unseen classes, and content from operational contexts the corpus did not represent, and execute it against each candidate model recording the confidence assigned to every wrong answer.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the testing dimension of the outcome's SA-11 (partial) mapping and is tagged Automate because the suite runs against every candidate as a pipeline stage. Constructing genuinely out-of-distribution inputs is the whole difficulty, because a held-out split of the same corpus is in-distribution by construction and synthetic noise measures something no operator will ever submit; the productive sources are the operational contexts the program already knows it will meet, a different sensor model, a different season or theater, a partner's data format, and the degraded conditions the platform is expected to survive.

The distribution-shift testing scope Robustness Requirements Definition defined is consumed here rather than re-derived, and its citations stay with the outcomes that hold them. Recording the confidence attached to each wrong answer rather than only the error rate is what makes the result actionable, since a model that is wrong and unsure can be handled by an abstention path and a model that is wrong and certain cannot.

#### AI-5.5.2: OOD Detection/Rejection Behavior Validation

**Description:** Verify that the model and its serving path abstain, return a low-confidence signal, or route to a human across the out-of-distribution test set instead of emitting a confident prediction, and record the residual rate of confident wrong answers against the acceptance criteria.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the assessment-evidence dimension of the outcome's SA-11 (partial) mapping. Calibration is the technical point that decides whether the abstention threshold is real, because a model's raw output score is not a probability unless it was calibrated to be one, and a threshold set on an uncalibrated score is a threshold on a number that does not mean what it appears to mean.

Where the model has no abstention path at all the finding is an architectural one and routes to the design gate rather than being logged as a test failure, since no threshold can be validated on a system whose interface has no way to say it does not know. The rejection behavior itself lives in the serving path rather than being built here, and its consequence in a control system is the fallback Rollback/Kill-Switch Mechanism's safe-mode definition already had to settle, which is the natural place for an abstention to land there.

### AI-5.6: Privacy-Attack Testing

**Description:** A trained model carries its corpus forward in a form nobody can inspect by reading it, so what it retains about a specific record is answerable only by attacking it. Run membership inference against the candidate to determine whether the presence of a known record in its training set is detectable from its outputs, and run inversion and extraction attacks to determine how much of that record can be reconstructed. The privacy techniques the baseline required were applied upstream by design and data engineering; this outcome measures what survived them.

**NIST Control Mapping:**

- **SI-19(8) (partial):** the framework's first citation of the enhancement, whose mechanism, a motivated intruder test performed to determine whether de-identified information can be re-identified, is exactly what these two activities perform. It is partial because of the subject rather than the technique: the enhancement's information is the de-identified data itself, and this outcome tests the trained model, the derivative that carries that data forward in weights and is the artifact the program actually releases. Where a program also releases de-identified datasets directly, the motivated intruder test against those datasets is claimed by the Data domain's Dataset De-Identification and Disclosure Review outcome, disjoint from this claim by subject, a released dataset rather than a trained model's weights, and tracked together with it rather than treated as a competing claim. The results are read together with Model Serving's Embedding Inversion Resistance Testing, which that activity's own guidance points here for, the two asking the same disclosure question of the vector store and of the weights.
- **Declined:** the three-way SI-19 and SI-19(4) join between Privacy Requirements Definition, Training Data Privacy Controls, and Inference-Time PII Handling is not reopened and this outcome joins none of it, because it applies no de-identification technique and perturbs no distribution: it measures whether that join's applied techniques worked. SI-19(6) is not joined for the same reason, though differential privacy is the remediation these findings most often point to and the routing back to it is deliberate. SA-11 is deliberately not joined despite the five sibling slices in this capability, and the difference is worth being precise about: those measure a behavior the model can be induced to exhibit, while this measures a disclosure property of the weights, for which SI-19(8) names the mechanism directly and is the more specific citation. RA-8 is not reopened, Privacy Requirements Definition holding it for the privacy impact assessment, though these results are an input the next revision of that assessment needs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the design-stage basis set out under Jailbreak Testing, with applicability turning on the corpus rather than the hosting, since a model trained on personal or otherwise controlled information carries that exposure into every environment it is fielded in.

**Affected Components:**

- **Base/Pretrained Model, Fine-Tuned Model:** membership inference and extraction attacks measure what a specific, known training set left behind in the weights, a question that only applies to a model the program itself trained or fine-tuned on that set.
- **Storage/Database:** the training stores supplying the known member and non-member records the attacks are run over, and the reference any recovered fragment is recorded against for its classification and personal-information category.

**Security Impact:** High because a model that discloses its training records is an uncompensated disclosure path, no runtime control sits between an inference response and what the weights memorized, and no other outcome in the framework measures it.

#### AI-5.6.1: Membership Inference Attack Testing

**Description:** Execute membership inference attacks against the candidate using shadow-model and confidence-threshold techniques over records known to be inside and outside the training set, and report the attacker's advantage over chance for each sensitive data category the privacy baseline identified.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19(8) (partial) mapping and is tagged Automate for the shadow-model training and attack execution, which run as a parameterized job rather than as an analyst's investigation. Attacker advantage over chance is the figure to report rather than raw attack accuracy, because a balanced member and non-member set makes fifty percent the floor and an unqualified accuracy number reads as alarming or reassuring depending only on how the evaluation set was built.

Overfitting is the dominant predictor of what this test finds, which means the remediation is usually a change to the training regime, regularization, early stopping, or the differential privacy Privacy Requirements Definition and Training Data Privacy Controls hold under SI-19(6), rather than a control added in front of the model. It is event-driven on a new model version trained on data in scope of the privacy baseline, since the property is fixed at training time and nothing about serving changes it.

#### AI-5.6.2: Model Inversion/Data Extraction Attack Testing

**Description:** Attempt to reconstruct training records from the candidate through gradient inversion, class-representative reconstruction, and prompted verbatim extraction, and record every recovered fragment against the classification and personal-information category it belongs to.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19(8) (partial) mapping and is tagged Automate for the tool-driven reconstruction and extraction runs. For a generative model the cheapest and most productive attack by a wide margin is prompting for memorized continuations of a known prefix, which requires no research apparatus and routinely surfaces the credentials, identifiers, and free-text personal information that a structured de-identification pass never saw, so it belongs in the suite ahead of the gradient-based techniques rather than after them.

A recovered record is a disclosure event and not only a test result: it is handled through the program's incident process and reported against the privacy baseline, because the information left the weights in the hands of whoever ran the test and would leave them the same way for anyone else. The classification of what was recovered decides the consequence, which is why the recording is per category rather than a count, and results are read alongside Embedding Inversion Resistance Testing's findings on the vector store.

### AI-5.7: Red Teaming

**Description:** Every other outcome in this capability measures one attack class in isolation, and a capable adversary works in combination: a persona that softens the model, a retrieved document that supplies the instruction, and a tool call that carries it out. Commission a human-led adversarial exercise against the model in its deployed configuration under agreed rules of engagement, with the scope, the team's independence, and the recurrence written down, and carry each finding through to a validated closure or an accepted residual risk. The findings this produces are the ones an automated suite is structurally unable to generate, because they depend on knowing what this mission would count as a bad outcome.

**NIST Control Mapping:**

- **SA-11(5) (partial):** claimed as a second subject slice, split from the Application domain's Penetration Testing, which holds the enhancement for the commissioned human-led testing of the fielded application, and the two are tracked together; the split follows the same subject-based pattern the framework already applies to SA-11(1), SA-11(2), SA-11(6), and SA-11(8) across the Application and Artificial Intelligence domains, with the trained model and its serving scaffolding as the target here rather than an application and the interfaces it exposes.
- **Declined:** CA-8(2) was considered at length and is deliberately not claimed, and the reasoning is recorded because the case for claiming it is genuine rather than nominal. AI red teaming as NIST's AI Risk Management Framework and current test and evaluation practice describe it is a distinct discipline from the enterprise adversary emulation Penetration Testing had in view when it declined the enhancement: it is a human-led probe of a model's behavior across jailbreak, injection, evasion, and misuse vectors in combination, it measures no SOC and produces no dwell-time figure, so the subject that outcome reserved to the Operate pillar is not the subject here, and the enhancement's own control language, simulating adversary attempts to compromise systems under rules of engagement, is met on its face. Three considerations decide against it anyway. The enhancement's discussion scopes it to a comprehensive assessment of an organization's security and privacy posture and its ability to implement effective cyber defenses, naming social engineering and physical vectors alongside technical ones, which is an assessment of the defending organization rather than of a component's behavior, and nothing in this outcome reaches it. Penetration Testing's reservation named a holding pillar rather than an unmet mechanism, which is a materially different kind of reservation from the one On-Device Extraction Resistance closed under SC-39(1), where the declining outcome had named the specific mechanism that would close it; a claim reserved for another pillar's subject is not the Artificial Intelligence domain's to reallocate. And that reservation has since been taken up: the Operate pillar's Adversary Emulation and Detection Validation holds CA-8(2) full, claimed there by prior reservation from Penetration Testing, so a claim here would contest an allocated slice rather than open an uncontested one, which is precisely the collision the Control Mapping Methodology's disjoint-slice discipline exists to prevent. The consequence is recorded rather than left implicit: that outcome scopes itself to whether the program's detections fire against the tradecraft its threat model names, so where the tailored baseline includes CA-8(2), the enhancement's model-behavior dimension, a human-led probe of a fielded model's jailbreak, injection, evasion, and misuse surface in combination, is covered by no claimant and is carried as a live gap under the Control Mapping Methodology's gap identification step rather than absorbed into either outcome's claim. The CA-8 base is unavailable in any case, Penetration Testing holding it full, and CA-8(1) is not joined because the independence this outcome's scoping activity establishes is asserted under SA-11(5)'s depth-and-coverage framing rather than under an assessment-family independence requirement. CA-2(2) was also examined, its specialized-assessment list naming malicious user testing, and it is not opened here because the CA-2 family is already allocated across the Manage pillar, its elements split between the Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and the Compliance domain's Control Assessment Scheduling and Annual Security Review, the last of which holds CA-2(2) full and records this outcome's declination from its own side; which specialized assessments the program folds into a control assessment, and how often, is that capability's determination rather than a Protect-pillar testing outcome's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** Model Serving's serving-stage basis applies rather than the design-stage basis the rest of this capability cites, the exercise targeting the model in its deployed configuration with its retrieval corpora and tool integrations attached.
- **Cyber-Physical System (OT/ICS):** included on that same serving-stage basis, and the exclusion the Application domain's Penetration Testing recorded does not carry over, because that outcome's target is an application reached over conventional protocols while this one's is a model wherever the hosting decision placed it.

**Affected Components:**

- **AI/ML System:** the model in its deployed configuration, which is what a human team attacks in combination rather than one vector at a time.
- **Application/API:** the serving scaffolding, retrieval corpora, and tool integrations named in scope for each exercise, which are as much of the target as the weights are.
- **Compute:** the hosting the deployed configuration runs on, which the rules of engagement have to bound as much as the model's interfaces.

**Security Impact:** Moderate, since each attack class it combines is already measured on its own by the capability's automated suites, and what this outcome adds is the combined attack that no suite builds.

#### AI-5.7.1: Red Team Exercise Scoping and Scheduling

**Description:** Define for each exercise the model, serving configuration, retrieval corpora, and tool integrations in scope, the rules of engagement and permitted techniques, including, for an agentic deployment, scope-boundary evasion, high-risk-action approval gate bypass, session-timeout-control bypass, and unauthorized tool-call chaining among the permitted techniques, the team's independence from the model's builders, and the recurrence and the changes that re-trigger it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the scoping and independence dimensions of the outcome's SA-11(5) (partial) mapping, and it is not tagged Automate for the reason the framework excludes human-led assessment work generally. Naming the mission harms the exercise is meant to produce is what separates a useful engagement from an expensive one, because a team told only to break the model returns jailbreaks the automated corpus already contains, while a team told what a wrong or harmful outcome looks like for this mission returns the finding nobody thought to test for.

Independence is harder to source here than for application penetration testing, since the skill is scarce and the model's own builders are frequently the only people who understand its scaffolding well enough to attack it, so the honest position is a stated independence level with its limits recorded rather than an assumed one. The annual cadence is a floor: a base model swap, a change to the system prompt or tool set, or a new retrieval corpus each invalidate the previous exercise's conclusions about the surface they touch.

The agentic techniques this activity adds to scope are validation exercises for specific mechanisms rather than open-ended probing: scope-boundary evasion targets Agent Tool/API Access Scoping and Agentic Session Timeout and Forced Termination's scope-boundary-approach suspension (both Identity domain), high-risk-action approval gate bypass targets High-Risk Action Human Approval Gate (Identity domain) and this capability's own Provenance-Gated Escalation to Human Approval, session-timeout-control bypass targets Agentic Session Timeout and Forced Termination's duration and re-authorization enforcement, and unauthorized tool-call chaining targets whether a sequence of individually low-risk calls Tool-Call Schema and Parameter Validation Against Action Contract each pass in isolation combines into a prohibited outcome none of them reach alone. A deployment fielded without an agentic loop carries none of these into scope, the same way a deployment fielded without retrieval carries no prompt-injection-via-retrieval technique.

#### AI-5.7.2: Red Team Finding Remediation Tracking and Validation

**Description:** Convert each accepted red team finding into a tracked item carrying an owner, a severity, and a remediation date, and validate closure by having the team re-execute the original path and a variant of it rather than by accepting a written description of the fix.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the corrective-action dimension of the outcome's SA-11(5) (partial) mapping, the enhancement being worth its cost only through what the program does with the result. Closure works differently for a model finding than for an application finding, and the variant retest is the reason: an application fix removes a code path and can be verified against it, while a model fix is often a fine-tune, a preference update, or a guardrail rule, none of which removes anything, so a retest that only re-sends the original prompt confirms that one string was handled and nothing more.

Findings that cannot be closed become residual risk accepted at Certification to Field's Red-Team Findings Sign-Off, and those with a remediation date open a POA&M item through the Manage pillar rather than aging inside an exercise report. Where a finding reproduces something an automated suite in this capability should have caught, the corpus or test set is extended as part of the closure, which is how a costly human exercise pays for itself twice.

### AI-5.8: Model Card Generation

**Description:** A model handed to an operator with no statement of what it was built for, what it was measured against, and where it fails is a component nobody can use responsibly or retire on evidence. Generate a model card for each certified version from the validation and test artifacts this capability produced, covering intended and out-of-scope uses, evaluation and robustness results, known limitations and failure modes, and the data characteristics behind them, then review and publish it alongside the registered model version. The card is the model's user documentation rather than a summary of it.

**NIST Control Mapping:**

- **SA-5 (partial):** the framework's first citation of the control, for the documentation a model card supplies to whoever operates and consumes the model: its intended use, the conditions under which it was evaluated, the uses it is not fit for, and the failure modes an operator has to know about to interact with it safely, which is what the control's effective-use and secure-interaction elements ask for. SA-5 has no enhancements in SP 800-53 Rev 5, all five having been withdrawn and incorporated into the base, so the base citation is already the maximum available specificity. The claim is partial and the residual is stated plainly rather than mapped: a model card is also a transparency artifact, carrying evaluation results, data characteristics, and ethical considerations to an audience wider than the system's operators, and SP 800-53 Rev 5 contains no control addressing that purpose. That gap is recorded here in the disposition Model Artifact Encryption and Watermarking used for watermarking and Embedding Inversion Resistance Testing used for its own subject, rather than closed with a citation an assessor reading the control language would not recognize.
- **Declined:** the SA-15 family was examined and declined: its enhancements address development process standards, quality metrics, criticality analysis, attack surface reduction, automated vulnerability analysis, threat information reuse, live data use, archiving, and harm minimization, none of which describes a per-version documentation artifact about a model's intended use, and the SA-15 base is held for the development processes Application Threat Modeling, AI Threat Modeling, and Policy-as-Code Evaluation define rather than for the artifacts a process emits. The PT family was likewise examined and declined: PT-5 and its enhancements govern notice provided to individuals about the processing of their personal information, and a card addressed to operators about a system's behavior misdescribes both that audience and that obligation. RA-8 is not reopened, Privacy Requirements Definition holding it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every environment is in scope, since a card accompanies the model wherever it is delivered, and the disconnected case is the one that requires design rather than a link.

**Affected Components:**

- **Self-Hosted Model:** the program-operated model versions each card is generated for and delivered alongside, the card being the operator documentation that version travels with.
- **Artifact/Model Registry:** where the approved card is published against the registered version, which is what keeps it attached to the artifact rather than filed somewhere an operator has to go looking for it.

**Security Impact:** Moderate because the substance of the evidence lives in the validation report and the test results this capability already produces, and what the card adds is that this material travels with the artifact to people who will never read those, which is a real gap with partial compensating coverage rather than an uncompensated one.

#### AI-5.8.1: Automated Model Card Generation from Validation/Test Artifacts

**Description:** Generate each version's model card automatically from the evaluation metrics, robustness and adversarial test results, dataset lineage records, and AI-BOM the pipeline already produces, rather than transcribing them into a document by hand.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the authoring dimension of the outcome's SA-5 (partial) mapping and is tagged Automate because the card is emitted by the pipeline from artifacts it already holds rather than written after the fact. Generation is what keeps the card true, since a hand-written card is accurate on the day it is written and describes a prior version from then on, which is the failure that makes model documentation worthless in practice.

The template has to separate the generated fields from the authored ones explicitly, because intended use, out-of-scope use, and ethical considerations cannot be derived from any metric and are versioned with the model as reviewed prose, while the evaluation, robustness, privacy-attack, and red team results are regenerated on every build. Sources are Experiment Tracking and Reproducibility, Dataset Lineage and Version Control, AI-BOM Generation, and this capability's own test outputs, none of which is duplicated into a separate store to feed the card.

#### AI-5.8.2: Model Card Review and Publication Workflow

**Description:** Route each generated card through review by the model owner and the security and privacy reviewers the program designates, and publish the approved card with the registered model version so that it travels with the artifact into every environment the model is delivered to.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review and publication dimension of the outcome's SA-5 (partial) mapping. The sections worth a reviewer's attention are limitations and out-of-scope use, because they are the only ones with an incentive to be vague and among the few an operator will actually act on, and a card whose limitations section says the model may occasionally be incorrect has documented nothing.

The certification-gate review of the card belongs to Certification to Field's Model Card Review rather than to this activity, which produces the card that gate examines. Publication has to reach disconnected deployments to mean anything, so the card is carried as a member of the signed package Offline/Air-Gapped Model Integrity Verification assembles rather than as a link to a service an enclave cannot reach.

## AI-6: Certification to Field (CtF)

Certification to Field converts the evidence the preceding capabilities produced into permission to field one specific model version, which makes it the point where accountability for an ML system stops being distributed across pipelines and comes to rest on a named person. Its outcomes examine the validation report and the model card for coverage and accuracy, confirm that the red team's findings reached a disposition and that the rollback path actually works, weigh the accumulated findings against a threshold the program set in advance, preserve the record of every risk the program agreed to carry in order to ship, and write the certified version into the inventory the rest of the program reads. A retrained model is a new model, so the judgment is made again for each candidate rather than inherited from the version it replaces, whether candidates arrive one at a time from a continuous training pipeline or together in a periodic baseline release.

### AI-6.1: Validation Report Review

**Description:** A suite that ran and a suite that covered what it was required to cover are different claims, and only the second one carries a certification decision. Examine each candidate's consolidated validation report against the test classes, evaluation scope, and acceptance thresholds the program committed to, confirm that the figures it reports are the figures the pipeline actually produced, and record a decision naming the report version reviewed and what fielding it permits. A report accepted because it exists rather than because it was checked turns the gate into a formality.

**NIST Control Mapping:**

- **SA-11(3) (partial):** covers the verification by an agent independent of the model's builders of the evidence the preceding capability's suites produced, which is the accuracy half of this review and the reason the reviewer's independence is recorded with the decision rather than assumed. It is one of the two enhancements Validation and Continuous Delivery's Jailbreak Testing recorded as describing obligations no outcome in that capability performs, and this outcome is where the framework performs them, which makes this its first citation anywhere in the outline. The claim is partial on subject rather than mechanism: what is verified here is this domain's model validation evidence, and the Application domain's Testing and Continuous Delivery capability has no equivalent verification outcome, so a program whose tailored baseline carries the enhancement across its full development effort satisfies it here for the ML portion only, and that residual is recorded under the Control Mapping Methodology's gap identification step rather than absorbed into this claim.
- **SA-11(7) (partial):** covers the verification that the scope of testing and evaluation provided complete coverage at the depth the program required, which is what a coverage review of the consolidated report is: the eight outcomes of the preceding capability each report their own result, and not one of them asks whether the set of results delivered is the set that was owed, so a test class silently skipped after a pipeline change is invisible everywhere except here. It is the second of the two enhancements Jailbreak Testing left unperformed and is likewise cited here for the first time, partial on the same subject basis as its companion and carrying the same recorded residual.
- **Declined:** The SA-11 base is deliberately not reopened, its five attack-class slices belonging to the outcomes that run the tests, and this outcome runs none: it reads what they produced. SA-11(5) is likewise not touched, the human-led exercise and its disposition being Red-Team Findings Sign-Off's subject in this capability. CA-2 was examined and is not opened, on the reasoning Red Teaming recorded from its own side, that the family is already held by the Manage pillar's assessment capability rather than by a Protect-pillar outcome.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** follows the design and pipeline-stage basis Jailbreak Testing set out, the review reading artifacts produced in the evaluation environment upstream of the fielding decision, which is where a candidate is measured wherever the program builds models.
- **Cyber-Physical System (OT/ICS):** included on that same basis, since a control-system model's report is reviewed under the same terms wherever the model is subsequently installed.

**Affected Components:**

- **AI/ML System:** the candidate model version and the consolidated validation evidence produced about it, which is what the report describes and what the recorded decision is bound to.
- **Application/API:** the fielded application the certified model is permitted to serve behind, whose permitted uses a certify-with-conditions decision bounds.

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

**Supplemental Guidance:** This activity carries the outcome's SA-11(7) (partial) mapping and the verification act of its SA-11(3) (partial) mapping. Absence is what the review is looking for and presence is what a report is built to show, so the check runs against the program's required-test-class manifest rather than against the report's own table of contents, which is the difference between noticing that adversarial evasion results are missing and reading the six sets of results that are there.

The completeness half is mechanically checkable against that manifest and the accuracy half is not, which is why the sample trace back to the source artifacts is part of the activity: a figure transcribed into a summary is a figure nobody has compared to the evaluation run that produced it. Reviewing a threshold that was changed between the run and the report is the specific failure worth watching for, since the version of the acceptance criteria in force is the one the requirements baseline held when the candidate entered the gate.

#### AI-6.1.2: Validation Report Sign-Off and Gate Decision

**Description:** Record the reviewer's decision to certify, certify with conditions, or reject the candidate, naming the report version examined and the reviewer's independence from the team that produced it, and hold promotion until that record exists.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the independence dimension of the outcome's SA-11(3) (partial) mapping, the enhancement asking who verified the evidence and on what authority rather than only that verification occurred. Independence is stated with its limits rather than asserted, on the same reasoning Red Team Exercise Scoping and Scheduling recorded: the people who understand a model's evaluation harness well enough to audit it are frequently the people who built it, and a program whose reviewer is one step removed records that condition rather than claiming an independence it does not have.

Certify with conditions is a real disposition and not a softened rejection, covering the candidate whose report is sound but whose deployment is limited to a subset of the uses the model card describes, and the conditions travel into the registration record so nothing downstream has to reconstruct them. A rejection returns the candidate to the preceding capability rather than opening a risk acceptance, since an incomplete report is a testing gap rather than a known risk somebody can weigh.

### AI-6.2: Model Card Review

**Description:** Whoever fields this model will read its card and, in most cases, nothing else, which makes the card's honesty a control rather than a courtesy. Verify at the gate that each candidate's card is accurate against the evidence behind it, complete against the program's required sections, and specific enough in its limitations and out-of-scope uses to change what an operator does, then accept or reject the card as a condition of certification. What is judged here is whether the documentation is fit to be relied on, not whether it was produced.

**NIST Control Mapping:**

- **SA-5 (partial):** claimed as a second slice, split by act rather than by subject from the one Validation and Continuous Delivery's Model Card Generation holds: that outcome authors the card from the pipeline's artifacts and routes it through owner, security, and privacy review before publication, and this outcome decides at the certification gate whether the resulting documentation is adequate to field the model behind, which is what makes the control's obtain-and-distribute elements a real acceptance rather than a filing step. The two are tracked together, and the control has no enhancements in SP 800-53 Rev 5, all five having been withdrawn into the base, so partial slicing of the base is the only available instrument. The transparency-artifact residual Model Card Generation recorded, that a card also carries evaluation results and data characteristics to an audience wider than the system's operators and that SP 800-53 Rev 5 contains no control addressing that purpose, applies equally here and is not recorded a second time.
- **Declined:** SA-11(3) is not reclaimed for the accuracy of the underlying test results, Validation Report Review holding that verification of the evidence while what this outcome asks is whether the card faithfully represents that evidence to someone who will never see it. SA-11(7) is not extended for the same reason, coverage of the testing scope being a property of the report rather than of the document summarizing it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** follows the design-stage basis Jailbreak Testing set out and spans every environment because the card accompanies the model wherever it is delivered.
- **Cyber-Physical System (OT/ICS):** included on that basis, and the case that most needs it is the maintenance or integration engineer who receives the model as a component of an installed system and has no access to the program's evaluation records at all.

**Affected Components:**

- **Self-Hosted Model:** the program-operated model version whose card is judged fit to be relied on before that version may be certified.
- **Artifact/Model Registry:** the entry the card travels with, where an accepted card and any caveat attached to it are bound to the specific version they describe.

**Security Impact:** Moderate on the reasoning Model Card Generation recorded, the substance of the evidence living in the validation artifacts and the card's contribution being that the material travels with the model, with the review adding assurance on top of an already reviewed artifact.

#### AI-6.2.1: Model Card Certification-Gate Review

**Description:** Review each candidate's card for factual agreement with the validation and red team evidence, presence of every section the program requires, and disclosure of the known failure modes, out-of-scope uses, and data characteristics an operator has to act on.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-5 (partial) mapping. The generated sections need the least attention and the authored ones need the most, because the metrics are emitted from artifacts the pipeline holds while intended use, out-of-scope use, and limitations are prose somebody wrote and are the only sections with an incentive to be vague. A limitations section that says the model may occasionally produce incorrect results has disclosed nothing, and the reviewable standard is whether a reader could tell from it which situations to stop trusting the model in.

Drift between the card and the model is the other failure to look for, since a card carried forward from a prior version reads as complete and describes something else, which is why the review is against this candidate's own evidence rather than against the previous card's approved text.

#### AI-6.2.2: Model Card Sign-Off for Deployment Gate

**Description:** Bind an explicit acceptance or rejection of the reviewed card to the specific model version it describes, and block that version from certification until an accepted card is attached to it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries the acceptance dimension of the outcome's SA-5 (partial) mapping. Binding the acceptance to the version rather than to the card file is what keeps the record meaningful, because a card edited after sign-off is a different document under the same name and only the version binding makes the substitution visible.

Where the card is accepted with a caveat the caveat becomes a condition on the registration record rather than an annotation in the review, so the constraint reaches the people who deploy the model instead of resting in the file that certified it. Publication into disconnected environments is Model Card Generation's obligation and is not repeated here, though a sign-off recorded for a version whose card never reaches the enclave it was fielded in is a gap this activity is well placed to notice.

### AI-6.3: Red-Team Findings Sign-Off

**Description:** An exercise report closes nothing on its own, and a program that fields a model while its red team findings sit in an unread document has paid for the engagement and kept the risk. Confirm at the gate that every finding above the program's must-fix severity carries a validated closure with evidence behind it, that every finding still open carries a named residual-risk disposition, and that nothing has simply lapsed, then sign the resulting position or refuse the certification. What this outcome verifies is the disposition state of the findings, not whether the exercise was well run.

**NIST Control Mapping:**

- **SA-11(5) (partial):** claimed as a third slice of the enhancement, joined with the Application domain's Penetration Testing, which holds it for the commissioned human-led testing of the fielded application, and with Validation and Continuous Delivery's Red Teaming, which holds it for the exercise against the model and for the corrective action the exercise itself drives; all three are tracked together. The split from Red Teaming is the one worth being precise about, because both outcomes touch remediation: that outcome works alongside the red team, converts findings into tracked items, and validates a fix by having the team re-execute the original path and a variant of it, which is the same shape as Penetration Testing's Findings Remediation Tracking and Validation and Retest/Closure Verification activities in the Application domain. This outcome performs none of that: it arrives one capability later, at the point of fielding, and audits whether the disposition state those activities produced is a state the certification decision can rest on, which is a review of the record rather than a continuation of the engagement. A finding whose closure evidence is a written description rather than a failed reproduction is rejected here for the reason Retest/Closure Verification recorded from its own side, that a closure record naming no attempt and no result is an assertion.
- **Declined:** CA-8 and CA-8(2) are not reopened, Penetration Testing holding the base full and Red Teaming having recorded at length why the red-team enhancement is not the Artificial Intelligence domain's to claim, and nothing about signing off on findings changes that reasoning. RA-7 is not claimed for the acceptances this outcome produces: they are recorded through Risk Acceptance and Approval Log, which holds that slice for every gate in this capability rather than letting each gate keep its own register.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** follows Model Serving's serving-stage basis rather than the design-stage basis most of this capability uses, since the findings under review were produced against the model in its deployed configuration with its retrieval corpora and tool integrations attached, which exists wherever the model is fielded.
- **Cyber-Physical System (OT/ICS):** included on the basis Red Teaming recorded.

**Affected Components:**

- **AI/ML System:** the candidate model version whose open and closed findings the sign-off adjudicates before it may be fielded.
- **Application/API:** the deployed configuration the exercise was run against, including the interfaces a closure by compensating control is enforced at.
- **Compute:** the serving infrastructure the exercise reached, which is where a finding closed at the serving layer rather than by a change to the model has to be measured.

**Security Impact:** Moderate, since Deployment Risk Threshold Evaluation already folds open red team findings into the score that gates promotion, so a finding that was never signed off still counts against the candidate.

#### AI-6.3.1: Red-Team Finding Remediation Verification

**Description:** Confirm for each finding from the current exercise that its recorded closure rests on a documented failed reproduction rather than a description of the change made, and identify every finding that is open, deferred, or past its remediation date.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-11(5) (partial) mapping and is not tagged Automate for the reason the framework excludes human-led assessment work generally. Model findings are the ones most likely to be closed on an assertion, because a fine-tune, a preference update, or a guardrail rule removes no code path and produces nothing an engineer can point at the way a patched function can be pointed at, so the verification asks for the variant retest Red Team Finding Remediation Tracking and Validation is supposed to have run and treats its absence as an open finding.

Findings inherited from a prior exercise are checked on the same terms rather than assumed closed, since a model that has since been retrained is not the model the earlier closure was validated against. Where a finding is closed by compensating control at the serving layer rather than by a change to the model, the verification establishes what that control was measured to block, which is the input the residual-risk decision needs and is exactly what a closure record omits when it names only the control.

#### AI-6.3.2: Red-Team Sign-Off and Residual-Risk Acceptance

**Description:** Have the accepting authority decide on the population of findings still open at the gate, capturing each accepted finding, the compensating controls relied on, and the expiration of the acceptance, and route that decision into the capability's risk acceptance log.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Acceptance is per finding rather than per exercise, because a single decision covering everything still open reads as a decision about a number and none of the people relying on it can tell afterwards what was actually agreed to. The accepting authority is the PMO ISSE or above under the program's delegation and is never the team whose model is blocked, on the same footing the Application domain's threshold-override workflow set.

An acceptance carries an expiration and is re-decided at the next certification rather than inherited by the next model version, which matters more here than for application findings, since a retrained model may have lost the property the compensating control was tuned against. Findings accepted with a remediation intent still open a POA&M item through the Manage pillar, so the acceptance records that the program will field the model in the meantime rather than that the finding is finished.

### AI-6.4: Risk Acceptance and Approval Log

**Description:** Every gate in this capability can be passed by accepting a risk instead of removing it, and those acceptances are the part of a certification that outlives the people who made it. Maintain a standing log of each risk-acceptance decision this capability produces, spanning validation sign-offs, model card caveats, red team residual risk, and threshold overrides, carrying for each the accepting authority, the specific risk accepted, the compensating controls, and the expiration, and preserve the corresponding decision events in the program's audit store. The log is the record of what the program agreed to carry, held in one place rather than distributed across the gates that produced it.

**NIST Control Mapping:**

- **RA-7 (partial):** claimed for the documented acceptance decision and its preservation, a slice distinct in subject and in span from the seven the framework already holds: the remediation prioritization Vulnerability and Patch Management holds, the compensating-control disposition Unpatchable/Legacy Asset Compensating Controls holds, the design-level disposition tracking Architecture Risk Tracking holds, the release-level response the two Deployment Risk Threshold Evaluation outcomes hold, the vendor and model risk disposition the Manage pillar's AI/ML Vendor/Model Risk Assessment holds, and the program's residual-risk acceptance the Manage pillar's Risk Acceptance Process holds, for eight claimants in all. That last one is materially adjacent and the split from it needs stating as much as the sibling's does: the Manage pillar's outcome is the program's standing process for accepting residual risk against the system's authorization boundary, run by the risk executive and feeding the authorization package, while this log records per-model-version acceptances taken at a fielding gate under a delegation inside that authorization, at a cadence set by how often the program retrains rather than by the authorization cycle, and anything accepted here that moves the system's residual risk position is escalated into that process rather than settled here. The split from the sibling Deployment Risk Threshold Evaluation in this same capability needs stating next, since they are adjacent and both cite the control: that outcome computes a score and responds to it by blocking or promoting one candidate, which is the automated response half, while this one preserves the accepting authority's decisions across every gate here, including the acceptances that never involved a score at all. That separation is why this domain promoted risk acceptance to an outcome of its own rather than carrying it as a threshold-override activity the way the Application domain's Certification to Field does.
- **AU-12 (partial):** claimed for generating audit records over risk-acceptance decision events, a third narrow event class split by subject from the code review and approval events the Application domain's Approver and Reviewer Audit Log covers and the training job execution events Training Job Audit Logging covers, and it is not a claim on the program's audit record generation capability generally, which the Operate pillar owns. The base is the right level rather than AU-12(1) for the reason Training Job Audit Logging records: that enhancement's subject is the compilation of a system-wide audit trail across every source class, which the Operate pillar's SIEM Capabilities holds, and this outcome emits one event class into that trail rather than assembling it.
- **Declined:** AU-9(3) is deliberately not reopened: the decision events are exported into the same program log pipeline those two outcomes already protect, and the cryptographic protection of that store is their claim rather than a third one taken here. CA-6 was considered carefully and is not claimed, extending rather than contradicting the reasoning the Application domain's Deployment Risk Threshold Evaluation recorded; the case for it is real, since the control's discussion describes an official management decision to explicitly accept risk and that is what this log holds, but none of the control's elements is performed here: no authorizing official is assigned, no system is authorized to operate, no inheritance of common controls is accepted, and no authorization is updated on a defined frequency. What is recorded here are decisions taken under a delegation inside an authorization the AO has already granted, and treating a per-model-version acceptance as the authorization act would misstate who authorized what; the consequence is recorded rather than left implicit, that this log is an input the AO's ongoing authorization decision needs and that the reconciliation between it and the program's authorization package belongs to the Manage pillar. CA-2 is likewise not opened, on Red Teaming's reservation of that family to the Manage pillar's assessment capability.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** a decision record exists wherever the gate runs, and the gate runs in every environment the program certifies a model for.
- **Air-Gapped/Isolated:** the case that needs design rather than configuration, since the log has to be maintained inside the boundary and reconciled outward with the program's other reporting.

**Affected Components:**

- **AI/ML System:** the model versions whose fielding each acceptance permits, the entries being written per candidate version rather than per program.
- **Storage/Database:** the store holding the standing log and receiving the audit records of every entry's creation, modification, extension, and expiry.

**Security Impact:** Moderate because the acceptances themselves are made and enforced at the gates that produce them, all of which carry their own mappings, and what is added here is the durable, queryable record those gates would otherwise leave scattered.

#### AI-6.4.1: Risk Acceptance Decision Capture and Approval Routing

**Description:** Route every proposed acceptance arising at this capability's gates to the authority entitled to grant it under the program's delegation, and capture the granted decision as a log entry naming the model version, the specific risk, the compensating controls, the accepting authority, and the expiration.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. The routing rule is what makes the log worth keeping, because an acceptance granted by whoever was available is a decision the program cannot defend later, and the delegation has to name a threshold at which the decision leaves the PMO ISSE and reaches the AO rather than leaving that judgment to the moment.

Entries reference the gate finding that produced them rather than restating it, on the pattern Architecture Risk Register Maintenance established, so a re-tested finding updates one record instead of leaving two accounts to diverge. An entry with no expiration is not an entry, since an acceptance that never comes up for review is indistinguishable from a control the program quietly decided not to implement.

#### AI-6.4.2: Risk Acceptance Log Audit Trail Maintenance

**Description:** Emit every creation, modification, extension, and expiry of a log entry as an audit record into the program's log pipeline, and keep the log's live state reconcilable against that record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-12 (partial) mapping and is tagged Automate because the events are emitted by the system holding the log rather than transcribed by whoever maintains it. Extensions are the event class that matters most and the one a live view will never show, because a risk accepted for thirty days and extended eleven times reads in the log exactly like a risk accepted for a year, and only the event record distinguishes a program that keeps re-deciding from one that decided once.

The destination is the program's existing log pipeline rather than a second store, so retention, protection, and search are inherited on the terms Approval/Review Event Capture and Immutable Logging set rather than rebuilt for this event class. In a disconnected enclave the events are held inside the boundary and reconciled on the program's established transfer cadence, which makes reconciliation frequency the constraint rather than reachability.

### AI-6.5: Deployment Risk Threshold Evaluation

**Description:** Each review in this capability answers about one artifact, and a model can clear every one of them individually while carrying more accumulated weakness than the program ever agreed to field. Combine the results of this domain's jailbreak, injection, adversarial evasion, poisoning, out-of-distribution, and privacy-attack suites with the open red team findings, the card's disclosed limitations, and the rollback readiness result into a single score for the candidate model version, gate promotion on a threshold documented in advance, and send anything above the line through the capability's acceptance log rather than around the gate. The score is a one-time computation about one model version, not a standing view of the program's ML risk.

**NIST Control Mapping:**

- **RA-3 (partial):** claimed as a further slice of the one the Application domain's identically named outcome holds, split by subject rather than by mechanism: that outcome assesses and gates an application release built from source, and this one assesses and gates a trained model version, which is a different deployable unit assembled from different evidence by a different pipeline, and a program fielding both needs the two tracked together before either control is treated as satisfied. What is covered is the risk assessment performed on each candidate model version and updated whenever the candidate changes, at model-release granularity; the base is cited because RA-3's enhancements address supply chain assessment, all-source intelligence, dynamic threat awareness, and predictive analytics rather than the assessment itself, and RA-3(1) is held by Model Selection and Justification for the supply chain question about an externally sourced model rather than for the candidate's own risk.
- **RA-7 (partial):** claimed on the same subject split from the Application domain's identically named outcome, covering the response to the assessment and testing findings in accordance with the program's risk tolerance, and its scope here is the gate's automated block-or-promote response; the acceptance decisions that follow a block are Risk Acceptance and Approval Log's slice, which is the arrangement that distinguishes the two adjacent outcomes and is set out in full under that one. The separation between this outcome and Operations and Continuous Monitoring is deliberate and worth preserving in implementation, in the same terms the Application domain used: this produces a number bound to one candidate and consumed once by the decision to field it, while the drift, canary, and registry reporting that capability maintains, together with the aggregate posture view its Model Health/Performance Dashboard provides, is the continuing account of what is open against models already serving. Building the gate on that capability's data model is sensible and treating its view as the gate is not, because a display that moves as new findings arrive cannot serve as the record of what was known at the moment a model was certified.
- **Declined:** CA-6 is not claimed for the go/no-go decision, on the reasoning recorded under Risk Acceptance and Approval Log.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** follows the design and pipeline-stage basis Jailbreak Testing set out, the evaluation consuming artifacts produced upstream of fielding wherever the program's pipeline runs.
- **Cyber-Physical System (OT/ICS):** included on that basis and carrying particular weight there, since the mission consequence terms the weights encode are the ones Robustness Requirements Definition derived for a model driving a physical process.

**Affected Components:**

- **AI/ML System:** the candidate model version the score is computed about and written against at the moment of promotion.
- **Application/API:** the fielded serving path the candidate is withheld from whenever the score exceeds the documented threshold or a disqualifying condition is present.
- **Compute:** the pipeline and registry infrastructure the gate executes on and blocks promotion at.

**Security Impact:** High

#### AI-6.5.1: Risk Scoring Model Definition

**Description:** Specify how the results of this domain's robustness, jailbreak, injection, poisoning, out-of-distribution, and privacy-attack suites, the open red team findings, and the disclosed model card limitations are normalized and weighted into one score for a candidate model version, and record that scheme alongside the program's other documented gate criteria in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) mapping. Normalization is harder here than for an application release, because the inputs are not severities on a common scale at all: an attacker advantage over chance, an accuracy retained under a perturbation budget, a jailbreak success rate, and a count of open red team findings are four different kinds of quantity, and a model that adds them has produced a number that moves with which suite ran rather than with how risky the candidate is.

The weights are a mission judgment rather than a technical one and follow the consequence framing the robustness and privacy baselines already established, so a privacy-attack result on a model trained on controlled information and an out-of-distribution result on a model driving a physical process dominate the score by design rather than by accident. Where a suite is not applicable to a candidate the model has to distinguish not applicable from passed, since a scheme that scores a missing input as zero rewards the candidate that was never tested. The cadence is event-driven because the scheme changes when the suite set, the mission, or the AO's expectations change rather than on a calendar.

#### AI-6.5.2: Automated Go/No-Go Gate Enforcement

**Description:** Compute each candidate's score at the gate and block its promotion to the registry channel serving traffic whenever the score exceeds the documented threshold or any individually disqualifying condition is present, recording the score and its inputs with the model version.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. An aggregate threshold alone is not a sufficient condition, so the gate also holds a short list of findings that block irrespective of score, and the ones worth naming for a model are a successful injection on a candidate with tool access, a recovered training record from the extraction suite, a robustness result below a threshold tied to a physical process, and an unsigned or unverifiable artifact.

The score, its inputs, and the threshold in force are written with the model version at the moment of promotion, because the certification claim is about what was known then and the same computation run after the next suite refresh will not reproduce it. Promotion is blocked at the registry channel rather than at the serving platform, so a candidate that fails the gate is never reachable by a deployment at all, which is a stronger position than refusing it at deploy time and is available here because the registry is the single path a fielded model takes.

### AI-6.6: Rollback/Kill-Switch Readiness Check

**Description:** A rollback path nobody has exercised is a design assumption, and the moment it is discovered to be one is always the moment it was needed. Exercise the rollback and kill-switch mechanisms against the candidate's own serving configuration before certification, measure the cutover and safe-mode entry against the recovery time the program committed to, and sign the result as a gate condition rather than filing it as a test note. The mechanism was built one capability earlier; what is established here is that it works for this model version.

**NIST Control Mapping:**

- **CP-10(4) (partial):** claimed as the verifying half of the joint claim Model Serving's Rollback/Kill-Switch Mechanism opened from the building side, and the join is stated here as that outcome states it from there: it builds the version cutover and this outcome exercises it against a specific candidate and produces the evidence that the stated recovery time is achievable. What is verified is the restoration of the serving path to the previously validated version within the defined period from configuration-controlled and integrity-protected artifacts. The enhancement's third holder is the Application domain's Application Rollback, Progressive Delivery, and Feature Flag Governance, which restores a fielded application release on the same terms, and all three are tracked together. This is the same construction the domain already uses for Robustness Requirements Definition and Robustness Threshold Validation Against Acceptance Criteria, and it holds for the same reason: a defined recovery time with no exercise is an intention, and an exercise with no defined time is a measurement nobody can act on, so neither outcome is independently sufficient before the control is treated as satisfied.
- **CP-12 (partial):** claimed on the same verifying half of that joint claim, the building outcome defining the safe mode and this one producing the evidence that it is actually entered, verified for the entry into that defined safe mode with the model removed from the inference path; the enhancement-versus-base split between this citation and its companion follows the outcome's two activities exactly as it does upstream.
- **Declined:** CP-4 was examined and is deliberately not claimed: contingency plan testing assesses the effectiveness of a plan and the organization's readiness to execute it, which is the Operate pillar's recovery domain subject, and what is exercised here is one component mechanism against one candidate rather than the program's plan, so citing it would put a control in the mapping an assessor reading its language would not recognize in this outcome. SI-13 is not reopened, having already been considered and declined by the outcome that builds the mechanism.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** follows Model Serving's serving-stage basis rather than the design-stage basis most of this capability uses, since the exercise runs against the real serving configuration wherever that configuration is held, a disconnected boundary included.
- **Cyber-Physical System (OT/ICS):** both included and the environment that constrains the check most, because a control system cannot simply stop receiving inferences and what is being verified there is a defined fallback behavior rather than the absence of one.

**Affected Components:**

- **Self-Hosted Model:** the program-operated version the cutover reverts from and the kill switch removes from the inference path.
- **Application/API:** the serving interface whose restoration and safe-mode entry are timed against the recovery time the program committed to.
- **Compute:** the serving infrastructure the drill is executed against, in the fielded environment or a representative substitute for it.
- **Edge/Embedded AI Device:** the fielded devices whose cutover and safe-mode behavior are the hardest case to exercise directly and the one a sign-off is most likely to record an environment substitution for.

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

**Supplemental Guidance:** This activity carries the outcome's CP-10(4) (partial) and CP-12 (partial) mappings and is tagged Automate because the drill is executed by the pipeline against every candidate rather than scheduled as an occasional exercise. The dependency set is what the drill exists to catch, on the point Model Version Rollback Capability recorded from the building side: reverting the weights while leaving the current feature transformation, prompt template, or input schema in place produces a configuration nobody validated, and that failure is visible only when the rollback is actually performed.

Both invocation paths are exercised, since the manual path is the one that fails in practice, and a switch that turns out to need a platform engineer with production credentials is not a control an operator holds. The reinstatement path out of safe mode is exercised in the same drill, because a kill switch whose recovery is undefined is one an operator will hesitate to use at the moment hesitation costs the most.

#### AI-6.6.2: Rollback Readiness Sign-Off

**Description:** Compare the measured cutover and safe-mode times against the program's committed recovery time, sign the result as a certification condition, and withhold promotion of the candidate when either exceeds it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** A measured time renegotiated after the drill is not a commitment, so a candidate that misses the recovery time is either rejected or fielded under an acceptance recorded through Risk Acceptance and Approval Log, and an adjustment made inside the readiness record is neither.

The measurement is reported against the committed time rather than against the previous candidate's result, because a rollback that has grown steadily slower across versions stays inside a trend and outside the commitment until someone compares it to the number the program actually promised. Where the drill ran in a representative environment rather than the fielded one, the sign-off records that substitution, since an air-gapped or control-system deployment is precisely where the difference between the two is largest.

### AI-6.7: Model Registration and Inventory Logging

**Description:** Certification produces a model version that several other processes have to be able to find: the drift monitor needs to know which version it is watching, the incident responder needs to know where a compromised artifact is serving, and the retirement decision needs to know what is still deployed. Write each certified version into the program's authoritative inventory as a condition of the gate passing, capture the lineage and configuration that identify it unambiguously, and enrich the record with the ownership, criticality, classification, and vendor values downstream processes read. The gate is where these facts are known with certainty and the first place anyone else needs them.

**NIST Control Mapping:**

- **CM-8 (partial):** claimed as a further slice of the one the Application domain's Application Registration and Inventory Logging holds, split by the class of deployable artifact rather than by mechanism: that outcome registers an application, and this one registers a trained model version, which is a component neither the application inventory nor the compute and storage inventory contains and which changes on a retraining cadence entirely independent of any application release. A host inventory that lists the servers and an application inventory that lists the services can both be complete while the program remains unable to answer which model version is answering a given inference request, and that is the gap this slice closes. The base is partial for the model as an inventoried component in its own right, alongside the compute, storage, and platform-service assets Asset Inventory and Discovery holds, the OT and legacy equipment OT/Legacy Passive Protocol-Aware Discovery holds, and the removal side Resource Decommissioning Governance holds.
- **CM-8(1) (partial):** claimed on that same deployable-artifact split, partial for the record being written by the certification gate itself rather than reconstructed on a discovery cycle, which is what makes it current by construction.
- **Declined:** CM-8(2) and CM-8(3) are deliberately not taken here even though the mechanism would support them, because the observed-state and unauthorized-component halves for models belong with Operations and Continuous Monitoring's Trusted Model Registry Source Validation and Model Registry Hygiene Report on the same division the Application domain established between this pattern and its own Deployment Inventory Report, and claiming them at the gate would leave that capability's outcomes with the drift detection and none of the mapping for it. CM-8(4) is held full by Resource Tagging and Ownership Strategy, so the ownership and classification values on a model record reconcile to that taxonomy rather than establishing a competing one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** follows the design and pipeline-stage basis Jailbreak Testing set out and spans every environment, the record being written by the gate wherever the gate runs.
- **Air-Gapped/Isolated:** needs the record maintained inside the boundary and reconciled outward rather than written to a service the enclave cannot reach.

**Affected Components:**

- **Self-Hosted Model:** the certified program-operated version the record identifies, through its registry identifier and artifact digest, the training run and dataset versions behind it, and the serving configuration it was certified with.
- **Database Service:** the authoritative inventory the record is written into and that the drift monitor, the incident responder, and the retirement decision all read.

**Security Impact:** Moderate because the artifact itself is already signed, versioned, and integrity-protected by the registry and serving controls upstream, and what this record adds is attribution and findability rather than protection.

#### AI-6.7.1: Model Registration in Authoritative Inventory

**Description:** Write the certified model version into the program's authoritative inventory as a required condition of the gate passing, capturing its registry identifier and artifact digest, the training run and dataset versions behind it, the serving configuration it was certified with, and the environments it is approved for.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(1) (partial) mapping and is tagged Automate because the record is written by the gate from values it already holds rather than requested from the team that trained the model. The lineage fields are what make the inventory usable under time pressure, since the question asked during an incident is which fielded models were trained on a corpus now known to be contaminated or on a base model now known to be compromised, and only the training run and dataset version links answer it; Dataset Lineage and Version Control and Experiment Tracking and Reproducibility are the sources those fields point at rather than duplicate.

The certified serving configuration is recorded alongside the artifact digest because a model fielded with a different system prompt, tool set, or feature transformation than the one it was certified with is a different system, and an inventory naming only the weights cannot show that.

#### AI-6.7.2: Inventory Record Enrichment

**Description:** Attach to each model record its accountable owner, the mission criticality of the decisions it informs, the classification of both its training corpus and its inference inputs, and the vendor or publisher of the architecture or pretrained checkpoint it derives from, resolving each value to the taxonomy that already defines it rather than restating it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Classification is recorded on two axes for a model where an application needs only one, because a model trained on controlled information and serving unclassified inference requests carries the handling requirements of its corpus into every environment it is fielded in, and a single classification field forces a choice that loses one of the two facts. The owner is the accountable model owner rather than the platform team operating the serving infrastructure, since the decision to retrain, restrict, or retire a model is a mission decision and the record has to point at whoever can make it.

The vendor value resolves to the entry the model's architecture, vendor, or pretrained checkpoint was vetted against in Model Architecture/Vendor Selection Criteria Definition's Approved AI Component Catalog, the same resolve-rather-than-restate pattern the other three fields follow; a model with no catalog entry behind it is a selection-criteria gap surfacing here rather than a field left blank.

Criticality is set from the mission dependency the program has already documented rather than from the owning team's estimate, on the reasoning the Application domain's equivalent recorded, and it drives the kill-switch and rollback expectations as directly as it drives incident prioritization. The cadence is event-driven because ownership, criticality, and classification change on reassignment, mission change, or a change in what data the model handles rather than on a schedule.

### AI-6.8: Model Optimization Governance

**Description:** Quantization and pruning promise a smaller, faster artifact from the same weights, and what they actually deliver is a different artifact whose behavior, robustness, and demographic performance nobody has re-measured, shipped under a version label that still says certified. Maintain a governed catalog of approved optimization techniques stating each one's known trade-offs, quality-impact risks, and security implications, treat every optimized artifact as a new candidate model version that re-enters this domain's threat modeling, robustness, and certification gates rather than being substituted directly into serving, and require a security and behavioral regression assessment against the pre-optimization baseline before the optimized version may be promoted. Record every optimization event, its technique, evaluator, evidence, and approval, against the model's registry entry. Optimization is named as an explicit fourth re-review trigger alongside the training-data, base-model, and inference-interface changes AI Threat Modeling already watches for, since quantization, pruning, and distillation change none of those three named conditions while still producing a materially different artifact.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed as a seventh subject slice of a base control the framework already divides by what is being standardized, joining the Application domain's Secure Coding Standards and Build Hardening, which holds the fifth, and this domain's own sibling Approved AI Component Catalog, which holds the sixth; what this outcome standardizes is the set of optimization techniques the program permits applying to an already-certified model, a subject neither of those two reaches, and all seven are tracked together. It is the outcome's only citation by design: the material-change classification states a routing rule rather than performing a technical control, and it is what closes the gap the domain's own re-review triggers otherwise leave open by stating plainly that Deployment Risk Threshold Evaluation's candidate model version includes an optimized artifact. The regression assessment likewise adds no citation, invoking rather than re-implementing three suites this domain already fields, Adversarial Evasion Robustness Testing, Canary Prompt Testing, and Model Artifact Malware/Unsafe-Deserialization Scanning, each of which carries its own mapping where it is defined.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** spans every environment on the same basis Rollback/Kill-Switch Mechanism records for a fielded model's reach, since an optimized artifact can be substituted into any deployment its pre-optimization version was certified for.

**Affected Components:**

- **Self-Hosted Model:** the program-operated version an approved technique is applied to and the optimized artifact the technique produces, which re-enters the gate as a new candidate.
- **Edge/Embedded AI Device:** included specifically because embedded and resource-constrained deployment is the ordinary reason a program quantizes or prunes a model in the first place.
- **Artifact/Model Registry:** the entry each optimization event is recorded against, carrying the technique, date, operator, rationale, evaluation results, and approval for the model's lifecycle.

**Security Impact:** High rather than the Moderate rating the sibling Approved AI Component Catalog carries, because this outcome's material-change classification is what determines whether an optimized model re-enters the certification gate at all; a program without it can field an optimized artifact that never repeated the jailbreak, injection, robustness, or out-of-distribution testing its pre-optimization version was certified against.

#### AI-6.8.1: Approved Optimization Technique Catalog

**Description:** Document each optimization technique the program permits, quantization, pruning, and distillation among them, stating for each its use cases, known trade-offs, quality-impact risks, and security implications, require ISSO and governance board approval before an unlisted technique may be applied to any candidate, review the catalog at least annually to incorporate new techniques, updated security research, and red team findings, and document the catalog in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) mapping, the published catalog being the standard artifact the control's tool-options element asks for, on the same basis the sibling Approved AI Component Catalog's own catalog activity carries its outcome's SA-15 claim. Trade-offs are written per technique because they are not interchangeable: a quantization scheme that costs little accuracy on one architecture can cost a great deal on another, and a pruning ratio safe for a classification head can be unsafe for a generative one.

Linking the catalog from the model intake SOP is what puts it in front of the team performing the optimization rather than the team that will discover the gap during an audit, and the annual review with its red-team and research triggers is what keeps an approved technique from remaining approved after the security literature has moved past it. Changes to the list are communicated to ML engineering staff through the Manage pillar's Policy and Awareness capability's Role-Based Specialized Training, the same arrangement this domain's own Approved AI Component Catalog uses for its request-process training.

#### AI-6.8.2: Optimization Material-Change Classification and Re-Certification

**Description:** Classify every optimization event as a material model update producing a new candidate model version, and route that version back through AI Threat Modeling's re-review, Robustness Requirements Definition's re-derivation, and the full Certification to Field gate rather than substituting it directly into a serving deployment.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, stating a classification rather than performing a technical control; the technical controls it routes the optimized artifact toward each carry their own citation already.

The failure mode this activity exists to prevent is procedural rather than technical: a team applies an approved technique correctly, produces a smaller and faster artifact, and swaps it into the serving path as a deployment optimization because nothing told them it was a model change, and the artifact never sees the gates its predecessor passed through.

#### AI-6.8.3: Optimization Security and Behavioral Regression Assessment

**Description:** Before an optimized version may be promoted, re-run Adversarial Evasion Robustness Testing against the optimized weights, re-run the certified Canary Prompt Testing suite to compare the optimized artifact's output against the pre-optimization baseline, and re-scan the artifact through Model Artifact Malware/Unsafe-Deserialization Scanning, blocking promotion on any regression and recording a bias evaluation as an available condition for the AI/ML Governance Review Board to attach.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, orchestrating three existing suites against a population, the optimized artifact, none of them currently names as a trigger. Comparing against the pre-optimization baseline rather than against a generic pass threshold is the substantive design decision, since a quantized model can pass every absolute robustness threshold the program set while having moved substantially from the specific behavior the certification gate signed off on.

Where a regression is found and cannot be remediated, the disposition is the sibling capability's Risk Acceptance and Approval Log rather than a decision made inside this checklist, the same boundary Deployment Risk Threshold Evaluation already draws between measuring a candidate and accepting what it measures.

#### AI-6.8.4: Optimization Event Registry Documentation

**Description:** Record each optimization event against the model's registry entry with the technique applied, the date, the operator, the rationale, the evaluation and assessment results, and the approval record, retained for the lifecycle of the model and reviewable by the ISSO and the AI/ML Governance Review Board on demand.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, extending the record the sibling Model Registration and Inventory Logging already writes rather than standing up a second one, the same pattern this domain's Model Decommissioning and Disposal applies to a retired model's disposal inventory and its own System Prompt Governance applies to a governed prompt's version history.

An optimization history with no evaluator, no rationale, and no approval record is a change log rather than a governance artifact, and the three fields matter for the same reason a change-control record does anywhere else in this framework: the question an auditor asks is not only what changed but who decided it should.

## AI-7: Continuous Training

Continuous Training governs what happens to a model after it has been fielded, when production feedback, newly arriving ground truth, and drift signals loop back and the program trains again on data the initial build never saw. The controls the earlier capabilities installed do not carry across unchanged, because the corpus is now written to continuously by the fielded system's own users and downstream systems rather than assembled once by an engineer, and the pipeline that consumes it runs on a schedule rather than on a command. Its outcomes keep that recurring cycle assessed and patched, screen the returning data before it becomes supervision, give the resulting candidate a bounded place to be measured, and hold the feedback channel itself to an authenticated, rate-bounded contract.

### AI-7.1: Automated Retraining Pipeline Security Assessments and Patching

**Description:** A retraining pipeline outlives the project that built it, running unattended for as long as the model it feeds stays in service, while the images, orchestrator, and platform components underneath it age the whole time. Assess that pipeline's infrastructure against current vulnerability data on a defined schedule, and install the resulting fixes through an automated remediation workflow rather than through a maintenance window somebody has to remember to open. What separates this from the scanning the training pipeline already carries is the absence of a person: nobody is preparing a run, so nothing surfaces a stale component unless the schedule does.

**NIST Control Mapping:**

- **RA-5 (partial):** claimed for the operating retraining pipeline as a further scanning surface, alongside Container Scanning's pre-deployment images, Endpoint Detection's live hosts, DAST's deployed applications, Dependency Review's pull-request-time component review, AI Dependency Vulnerability Scanning's resolved training dependency sets, and Vulnerability and Patch Management's prioritization dimension; the base control is cited for the reason each of those slices records, RA-5's enhancements addressing update cadence, breadth and depth, privileged scanning access, and trend analysis rather than the surface a scan establishes. The split from AI Dependency Vulnerability Scanning is by subject and by trigger: that outcome scans the resolved dependency set of a training environment as a step of the pipeline that builds a model, while this one assesses the orchestrator, runner images, scheduler, and registry, feature-store, and feedback-ingestion integrations of a pipeline that keeps executing after the model is fielded, on a cadence that fires whether or not anyone is preparing a run; the two are tracked together. Subject is also what separates the claim from Operations and Continuous Monitoring's Retraining Pipeline Integrity Verification, which detects unauthorized change to the pipeline's own definition, whereas what is assessed here is known flaws in the components that definition executes on.
- **SI-2(5) (partial):** claimed for the automatic installation of updates to those components, an enhancement Patching and Updates (Vulnerability and Patch Management, Device and Infrastructure) expressly declined when it recorded that its staged, tested, and approved rollout rings reach beyond SI-2(5)'s fully automatic install, which leaves the enhancement unclaimed and makes it the precise fit for a pipeline whose runners are rebuilt and redeployed with no human release step.
- **Declined:** SI-2, SI-2(2), and SI-2(3) are not reopened, all three being held by the joint claim between that same Patching and Updates activity and Vulnerability and Patch Management, and setting them aside is consistent with the declination AI Dependency Vulnerability Scanning recorded, which set aside the base control's identify, report, and correct obligation rather than this enhancement's install mechanism.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an unattended retraining pipeline ages the same way wherever the program runs one, and its infrastructure is assessed and patched on that schedule in isolated enclaves as much as in connected ones.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection, which extends to this capability without qualification: a retraining cycle runs on the program's training infrastructure regardless of where the model it produces is fielded, and a model serving a control system is the case where an unpatched pipeline matters most, because the feedback that pipeline consumes originates from the physical process itself.

**Affected Components:**

- **Compute, CI/CD Pipeline:** the orchestrator, runner images, and scheduler the retraining cycle executes on, which are what the scheduled assessment enumerates and what the rebuild-and-redeploy workflow rolls forward.
- **Self-Hosted Model:** the program-operated models the pipeline keeps producing, which inherit the exposure of anything left unpatched underneath them.
- **Fine-Tuned Model:** added because this outcome assesses and patches the infrastructure of a pipeline that exists solely to retrain an already-fielded model, so the candidate it produces each cycle is by definition further trained beyond its base or foundation pretraining rather than a base checkpoint.
- **Storage/Database:** the registry and feature-store integrations that sit in the pipeline's execution path and carry known flaws of their own between cycles.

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

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping and is tagged Automate because the assessment fires from the schedule rather than from a request an engineer files. The cadence is the control here: a retraining pipeline presents no commit or build event to hang a scan on, so a program that inherits its training pipeline's change-triggered scanning and adjusts nothing else is scanning a pipeline nobody is committing to.

Components the program did not author are the ones to enumerate deliberately, since a managed orchestrator, a vendor feature store, and a hosted registry all sit in the execution path and none of them appear in a requirements file.

#### AI-7.1.2: Automated Patching and Remediation Workflow

**Description:** Roll the retraining pipeline's images and components forward through an automated rebuild-and-redeploy workflow that closes the findings this outcome produces without a manual release step, and escalate any finding the workflow cannot close inside the remediation service levels the VPMP sets.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-2(5) (partial) mapping. Fully automatic installation is defensible on this surface in a way it is not on an endpoint fleet, because a rolled-forward pipeline is exercised against a held-out evaluation set before anything it produces is promoted, so the consequence of a bad update is a failed retraining cycle rather than an outage.

The exception to design for is the framework version bump, which changes numerics and therefore obliges the resulting model to be revalidated rather than merely retrained; those updates are routed to the clock Dependency Update/Patch Policy Enforcement governs instead of being installed on sight. Remediation service levels are drawn from the VPMP rather than set here, so this workflow enforces a timetable it does not author.

### AI-7.2: Retraining Data Integrity Checks

**Description:** Feedback returning from a fielded model is the one input to the training process an outsider can write to, and it arrives continuously, in small pieces, from a population the program does not control. Validate every retraining record against the declared schema, value ranges, and label vocabulary the deployed model was built on, and screen the accumulated retraining set for the distributional movement and clustered contributions that a deliberate campaign produces before a cycle consumes it. Data Engineering screened a corpus the program assembled once; what is screened here is a corpus the program never finishes assembling.

**NIST Control Mapping:**

- **SI-7(1) (partial):** claimed for the integrity check performed on an accumulated retraining set before a cycle admits it, the lifecycle-distinct slice Data Poisoning Prevention and Detection reserved when it recorded that its own claim covers the initial corpus while the feedback data of an already fielded model belongs here; the two are tracked together, alongside the enhancement's other disjoint holders, the Device and Infrastructure domain's host-surface claims and Reproducibility Controls' training-environment hash check. Lifecycle position alone would be a thin basis for the split, and the substantive difference is what each screen can assume: an initial corpus is drawn from sources a person selected and can be measured once against a baseline that predates it, while a retraining set is written to continuously by the fielded system's own users, has no clean prior distribution of its own, and has to be measured against the training distribution the deployed model was fitted on.
- **SI-10 (partial):** claimed for checking the validity of the retraining records themselves, a fifth slice of the base control alongside Single Sign on (SSO)'s validity checking of a received federation assertion or token, Web Application Firewall's edge request filtering, API Security Testing's pre-deployment verification, and Label Integrity Verification's label-value checking, all five tracked together; the base is cited because SI-10(5)'s trusted-source-and-approved-format mechanism describes the ingestion path rather than the contents of a record, and it is claimed for that path by the sibling outcome Continuous Authentication of Feedback/Retraining Data.
- **Declined:** SI-7(5) is deliberately not reopened, the automated quarantine and run-halt being held by Data Poisoning Prevention and Detection and executed by that same machinery when these screens fire, and SI-4 is not claimed for the reason that outcome recorded, since what is inspected here is an accumulated set at rest rather than events as they occur; the live-stream half of the feedback problem is the sibling outcome's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a fielded model returns feedback into its next cycle wherever it is deployed, so the schema and distribution screens run on that returning set in isolated enclaves as much as in connected ones.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Self-Hosted Model:** the program-operated models whose next version is fitted on the retraining set these checks admit or reject.
- **Fine-Tuned Model:** added because the records these checks admit or reject become supervision for a retraining cycle that further trains an already-deployed model rather than a base checkpoint trained from scratch.
- **Object/File Storage:** the retraining stores holding the accumulated set the distribution screen runs against and the flagged clusters held out of a cycle.
- **Compute:** the retraining ingestion path itself, where the per-record schema, range, and vocabulary validation is enforced as records arrive.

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

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping and is tagged Automate because the check runs as an enforced condition on the retraining ingestion path rather than as a review of a delivered dataset. Silent coercion is the failure worth naming: a pipeline that clips an out-of-range value or maps an unrecognized label onto a default keeps running and teaches the model something nobody chose, which is indistinguishable from an attack and considerably more common than one.

The schema is versioned with the deployed model rather than with the pipeline, since a record that is valid for the model now in service may be invalid for the one it replaced, and a retraining set spanning a model change will otherwise mix two vocabularies without saying so.

#### AI-7.2.2: Retraining Data Poisoning Detection

**Description:** Screen the accumulated retraining set against the training distribution the deployed model was fitted on for distributional movement, clustered near-duplicate contributions, and label-conditional anomalies, and hold the flagged clusters out of the cycle for adjudication.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping, and its cadence is driven by the close of a retraining window rather than by a calendar. The heading's qualifier is a permanent disambiguation rather than a scope hint: it names the mechanism as content-based, which is what separates this screen from the volume and rate signal Feedback Volume/Rate-Based Skewing Attack Detection watches, and the two are complementary because a campaign spread thinly enough across submitters to sit under a rate threshold can still move the distribution.

Distributional movement is ambiguous by nature, since genuine drift produces the same signal and is the reason the retraining cycle exists at all, so adjudication pairs this screen with Operations and Continuous Monitoring's drift detection rather than treating every deviation as hostile. It is Level 2 for the reason its Data Engineering counterpart records, the detection being probabilistic and meaningful only against a reference distribution already believed clean.

### AI-7.3: Secure Model Evaluation Environment

**Description:** A candidate model that has finished training has earned no trust yet, and the environment where it is measured holds the one data partition whose secrecy the promotion decision depends on. Provision that environment as an isolated, disposable execution domain with no route into fielded systems, and scope its access to the held-out and adversarial evaluation copies the promotion decision needs and nothing further. Evaluation is where a candidate checkpoint first executes code the program did not write, which is a poor reason to run it on the nearest available cluster.

**NIST Control Mapping:**

- **SA-3(1) (partial):** claimed for the post-training evaluation environment as a preproduction environment protected commensurate with risk, and this closes the four-way split the enhancement carries across environment classes in this framework: the Application domain's Ephemeral/Isolated Build Environments holds the conventional software build runner, Experimentation's Secure Experimentation Environment holds the interactive research workspace, Development and Continuous Integration's Ephemeral, Containerized Training Environments holds the automated training runner, and this outcome holds the environment in which an already-trained candidate is measured against held-out and adversarial data before promotion. Both of the prior ML outcomes named this slice as reserved when they took theirs, all four are tracked together, and no further environment class remains to be allocated. What makes it a fourth environment rather than a reuse of the third is what runs in it and what it can reach: the training runner executes the program's own training code against a corpus, while the evaluation environment loads a finished checkpoint, which is executable-equivalent input, and points it at the partition that decides whether the model ships.
- **SC-39 (partial):** claimed on the same split, for maintaining a separate execution domain per evaluation job, cited at the base for the reason the Application domain's claim records, neither the hardware separation nor the per-thread enhancement describing container-level job isolation.
- **AC-6 (partial):** claimed for scoping the evaluation environment's identity to the partitions it requires, an independent slice alongside the base claims the Identity domain holds and those Least-Privilege CI/Build Infrastructure Access, Secure Experimentation Environment, and Least-Privilege Training Infrastructure Access hold for build, research, and training identities. The nearest neighbour is Experimentation Data Access Scoping, which bounds what a person's long-lived workspace may mount among derived working copies: the same entitlement-scoping mechanism pointed at a different consumer. What the scoping is protecting against is leakage of the held-out partition, usually accidental rather than hostile, since an evaluation set reachable from the training environment ends up inside a training set and the promotion metric it then produces is measuring memorization.
- **Declined:** AC-3(11) is not reopened, Access Control on Raw Training Data Stores designating the raw pre-transformation repositories as a restricted information type under that enhancement and evaluation partitions being derived copies rather than raw stores. SC-4 is likewise not reopened, the residual-information claim for reclaimed accelerator capacity being held by Ephemeral, Containerized Training Environments and applying to evaluation nodes drawn from the same fleet.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a candidate is measured before promotion wherever the program retrains, and an isolated enclave needs the bounded evaluation domain as much as a connected one does.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection.

**Affected Components:**

- **Compute:** the disposable execution domains each evaluation job is provisioned onto and destroyed with.
- **Object/File Storage:** the held-out and adversarial evaluation partitions the environment mounts and the training stores it is denied.
- **Self-Hosted Model:** the program-operated models whose promotion decision this environment produces the evidence for.
- **Fine-Tuned Model:** added because every candidate this environment evaluates is the product of a retraining cycle acting on an already-fielded model, never a base checkpoint or an initial from-scratch build.
- **Identity Lifecycle and Governance:** the entitlements scoping the evaluation environment's identity and withholding the evaluation partitions from training identities are issued, revoked, and re-attested through the Identity domain's lifecycle outcomes rather than through a mechanism built here.

**Security Impact:** Moderate, since Model Artifact Malware/Unsafe-Deserialization Scanning and Training Artifact Signing have already screened the candidate before it runs, and the Data domain's access controls protect the held-out partition on their own.

#### AI-7.3.1: Isolated Evaluation Environment Provisioning

**Description:** Provision a disposable, separately scheduled execution domain for each evaluation job from an approved image, deny it any route to fielded systems or to the training data stores, and destroy it with its scratch storage when the job ends.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-3(1) (partial) and SC-39 (partial) mappings, and it is tagged Automate because the environment is stood up and reclaimed by the promotion pipeline rather than requested for each candidate. The economical build reuses the runner machinery Ephemeral, Containerized Training Environments already delivers with a different network and data scope attached, and that is the recommended path rather than a second platform: what has to differ is the egress policy and the mounted partitions, not the provisioning mechanism.

Adversarial evaluation is the case that most needs the edge, since the whole point of the exercise is to feed a candidate inputs constructed to make it behave badly, and the environment has to be one where behaving badly is survivable.

#### AI-7.3.2: Evaluation Data Access Scoping

**Description:** Grant the evaluation environment access only to the held-out and adversarial evaluation partitions a promotion decision requires, withhold those same partitions from every training identity, and re-attest both halves of that separation on a defined cadence.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6 (partial) mapping. The scoping runs in both directions, which is what distinguishes it from Experimentation Data Access Scoping: withholding the raw and full training stores from an evaluation environment is the ordinary least-privilege half, and withholding the evaluation partitions from the training identities is what keeps a promotion metric worth reading.

Retraining makes that second half harder to sustain than it is for a one-time build, because every cycle produces newly labeled data eligible for either partition, and a program without an explicit assignment rule will let its evaluation set migrate into its training set one cycle at a time. Entitlements are issued and revoked through the Identity domain's lifecycle outcomes rather than a mechanism built here, and it is not tagged Automate because the deliverable is scoping configuration on the access control plane rather than a gate that replaces a manual review.

### AI-7.4: Continuous Authentication of Feedback/Retraining Data

**Description:** A fielded model that learns from its own use exposes a write path into its next version, and that path is open to whoever can reach the model. Admit retraining signal only from submitters the program has registered and can authenticate, bind each record to that submitter and to the inference session it responds to, and watch the channel for the submission volumes and rates that mark an attempt to skew what the next cycle learns. The sibling outcome asks whether a record's contents look right; this one asks whether the record had any business arriving at all.

**NIST Control Mapping:**

- **SI-10(5) (partial):** claimed for restricting the feedback ingestion path to registered, authenticated submitters and approved record formats, a fifth input-class slice of the enhancement alongside Single Sign on (SSO)'s federation assertions and protocol messages, Web Application Firewall's schema-validated API requests from a registered client population, Data Poisoning Prevention and Detection's bulk training-dataset ingestion, and Model Artifact Malware/Unsafe-Deserialization Scanning's model-artifact ingestion, all five tracked together; the split is substantive because this path admits single records continuously from principals outside the program rather than datasets or artifacts on a pipeline schedule. The submitter population is deliberately mixed and naming it is what determines the mapping: explicit corrections and ratings from the fielded application's end users, implicit outcome signals the application itself emits, ground truth returned by downstream or partner systems, and automated production pipelines promoting logged inference records into the retraining set. What is contributed locally is the registration of who and what may write to this channel at all, the binding of the resolved identity and the originating inference session to every record, and the refusal of anything that does not resolve, which is the mechanism the enhancement names.
- **SI-4 (partial):** claimed for the monitoring of the live submission stream, a further disjoint scope of a base control the framework already holds at several, and it satisfies the criterion Data Poisoning Prevention and Detection set for when the family applies in this pillar, since the subject is events as they arrive rather than an assembled set inspected at rest. Volume is a separate mechanism from content rather than a variant of it because a skewing campaign need not submit a single invalid or statistically unusual record: every submission can be individually plausible, and the attack is carried by how many of them arrive from how few principals across how short a window, which is a property of the stream and of no sample in it. No SI-4 enhancement is cited: those naming a mechanism name a collection point this outcome does not use, SI-4(2) is held by Identity Platform Threat Detection and Hardening for real-time identity-platform analysis while the analysis here accumulates per submitter and per cohort across a retraining window rather than evaluating each event as it lands, and SI-4(5) and SI-4(13) are held by OT/Legacy Passive Monitoring, which recorded both as clean claims.
- **Declined:** IA-8 is not reclaimed, External PKI Trust and Sponsorship holding it in full for non-organizational user authentication and the human submitters here authenticating to the fielded application through the Identity domain's existing paths rather than through anything this outcome builds. IA-9 is likewise not reopened, service identification and authentication being satisfied by the three-way joint claim across Cloud Workload Identities, Application and Service Account Identities, and Server and Services Authentication, with an automated feedback pipeline authenticating as one of those identities rather than as a fourth class. AU-10(1) is not claimed for the record binding, Dataset Lineage and Version Control holding the enhancement for the producer-to-snapshot association and a feedback record's submitter identity being carried as a field of that same lineage record rather than through a competing claim.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a model that learns from its own use exposes the same write path wherever it is fielded, and an isolated enclave narrows the submitter population without removing the need to register and authenticate it.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Data Poisoning Prevention and Detection, and the feedback channel is where that basis is most concrete, since operator adjudications and process outcomes returned from a control system are precisely the signal a fielded model retrains on.

**Affected Components:**

- **Application/API:** the fielded application and its feedback endpoints, which are the surface submissions arrive on and where the rate and volume baseline is taken.
- **Self-Hosted Model:** the program-operated models whose next version the admitted feedback supervises.
- **Fine-Tuned Model:** added because the feedback this outcome authenticates flows directly into the next retraining cycle, further training the deployed model rather than yielding a base checkpoint.
- **Storage/Database:** the retraining stores each admitted record is written to, carrying its bound submitter identity and originating inference session.
- **Identity Platform:** the registration and authentication of submitters resolves against the Identity domain's existing paths rather than a credential store built here.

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

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping and is tagged Automate because the resolution and the refusal happen in the ingestion path rather than in a review of what accumulated. Anonymous feedback is the case to decide explicitly rather than by default, since a public-facing model accepting corrections from anyone has a retraining channel with no accountable submitter, and the three honest dispositions are to authenticate the submitter, to keep the channel but route its contents to human adjudication instead of to a cycle, or to accept the exposure in writing.

Binding the inference session matters as much as binding the submitter, because a correction that does not name what it corrects cannot be checked against the model output it claims to be about, and that check is the cheapest way to catch fabricated feedback.

Where the program trains federatedly, each participating client is a submitter of exactly this kind, contributing model updates rather than records, and is registered and authenticated on the same terms before its update reaches aggregation. A poisoned update can carry a backdoor into the global model without exposing a single training sample for anyone to inspect, so the aggregation step also bounds how much any one participant can move the result, clipping or rejecting outlying updates rather than averaging them in, the update-level counterpart of the per-submitter contribution cap its sibling sets. Where the program does not train federatedly, record that in the AISP so the absence is a decision rather than an oversight.

#### AI-7.4.2: Feedback Volume/Rate-Based Skewing Attack Detection

**Description:** Baseline the feedback channel's normal submission volume, rate, and per-submitter concentration, and alert on the bursts, sustained high-rate contributors, and coordinated cohorts whose share of a retraining window is large enough to move what the next cycle learns.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and is tagged Automate because the correlation across submitter, rate, and window share is not a judgment an analyst makes by inspection. Influence rather than raw volume is what the threshold has to express: a thousand submissions into a channel receiving a million a day is noise, and fifty into a channel receiving two hundred is control of the cycle, so the alert is written against a submitter's or a cohort's share of the retraining window instead of a fixed count.

Distribution across many low-rate identities is the evasion to expect, which is why this activity depends on its sibling: correlating submissions back to a bounded set of registered principals is what makes a coordinated cohort visible, and an unauthenticated channel offers nothing to correlate. A cap on any one submitter's contribution to a single retraining window is the cheap structural mitigation to pair with the detection, and it is set as a recorded program decision rather than left to the alert to catch after the fact.

## AI-8: Model Serving

Model Serving governs the model once it is actually answering inference requests, which is the broadest and most externally exposed surface anywhere in the ML lifecycle. Every capability before this one protected an artifact, a corpus, or a pipeline the program held end to end, whereas what is protected here is a running system that end users, partner systems, and fielded devices address directly, and an adversary reaching it needs neither the training data nor the pipeline that produced the weights. Its outcomes bound what a caller may ask and how often, screen what crosses the inference path in both directions, hold a model's own tool-call directives to that same account before they reach an executable action, govern the vendor-hosted models and retrieval corpora the serving stack has come to depend on, protect the weights wherever they come to rest, and preserve a way to take the model out of service when any of that fails.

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
```

### AI-8.1: Extraction Abuse Monitoring

**Description:** A model that answers questions teaches its answers, and enough answers reconstruct it: an adversary with no route to the weights can approximate them by querying the endpoint systematically and fitting a substitute to what comes back. Baseline the query behavior of legitimate callers, detect the input-space coverage, synthetic-diversity, and decision-boundary-probing patterns that separate a reconstruction campaign from ordinary use, and throttle or suspend the caller once those patterns pass the threshold the program sets. Request volume alone will not find this, because a patient extraction campaign is indistinguishable by count from a busy customer.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed for the monitoring of live inference traffic for extraction indicators, a further disjoint scope of a base control the framework holds at several, and it meets the criterion Data Poisoning Prevention and Detection set for when the family applies in this pillar, since the subject is requests as they arrive rather than a corpus inspected at rest. It is distinct in subject from the two nearest ML claims: Training Script and Feature-Engineering IP Protection watches repository access and egress for the recipe, and Continuous Authentication of Feedback/Retraining Data watches the write path into the next model, while this outcome watches the read path out of the current one. The split from the sibling API Abuse Protection is a split of mechanism, not of layer: that outcome enforces a per-principal ceiling on consumption and needs no theory of what the caller is doing, while this one is a behavioral detector that will fire on a caller comfortably inside every quota and will not fire on a caller who exceeds them for ordinary reasons. Findings escalate into Operations and Continuous Monitoring's Production Abuse Monitoring, which aggregates the serving-layer abuse signals for the SOC rather than duplicating them.
- **SI-4(7) (partial):** claimed for the automated throttle or suspension a detection drives, a third disjoint slice alongside Endpoint Detection's EDR Blocking/Enforcement Mode and Network Boundary Security's IDPS deny disposition, split by enforcement point and by subject: those two terminate a malicious process or session at a host or a firewall, and this one degrades a caller's service at an inference gateway on evidence accumulated across a query history rather than on a single event.
- **Declined:** no SI-4 enhancement naming a collection point is cited, for the reason Continuous Authentication of Feedback/Retraining Data recorded, and SI-4(2) is not reopened, Identity Platform Threat Detection and Hardening holding it for per-event real-time analysis while the signal here only exists across a window.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an endpoint that answers questions can be mined for its answers wherever the program fields one, so the legitimate-use baseline and the throttle apply in isolated enclaves as much as in connected ones.
- **Cyber-Physical System (OT/ICS):** included, and the basis differs from the one earlier ML capabilities cite: those outcomes are design-time or pipeline work that precedes the hosting decision, whereas serving is where that decision has taken effect, so the environment is listed because a model fielded onto or adjacent to a control system is genuinely answering requests there, from process clients and operator stations rather than from the open internet. Siblings in this capability cite this basis rather than restating it, and the two whose deployment profile genuinely narrows, On-Device Extraction Resistance and Offline/Air-Gapped Model Integrity Verification, record their own.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the serving gateway and the inference endpoint behind it, which are where the query history accumulates and where the throttle, reduced response detail, or suspension is applied.
- **Application and Service Account Identity:** the calling identities the baseline is taken against, since an extraction campaign is only visible once a query history can be attributed to the principal that produced it rather than to a source address.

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

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and is tagged Automate because the correlation across a caller's query history, input coverage, and response confidence is not an inspection an analyst performs. The confidence and probability values returned alongside a prediction are what make extraction cheap, since a substitute fitted on scored outputs needs orders of magnitude fewer queries than one fitted on labels alone, so trimming the response to what the mission actually consumes is the structural mitigation to decide before building the detector.

It is Level 2 because the detection is probabilistic and rests on a legitimate-use baseline the program may not have yet, while the mandatory bound on consumption is held by the sibling outcome's quota enforcement.

#### AI-8.1.2: Rate-Based Extraction Abuse Alerting and Throttling

**Description:** Set the query-budget and pattern-score thresholds at which a caller is throttled, degraded to reduced response detail, or suspended, and wire those thresholds to fire automatically on the detector's output rather than through an analyst's decision.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(7) (partial) mapping and is tagged Automate because the response executes at the gateway on the detector's signal in place of a triage decision. Graduated response is worth more here than a binary block, because the false positive on this detector is a legitimate high-volume consumer whose service the program has just terminated, and reducing response granularity degrades an extraction campaign far more than it degrades a normal caller.

A cumulative per-principal query budget over the model's service life is the cheap structural companion to the detection, since extraction is bounded by total queries answered rather than by their rate, and a campaign slowed to stay under a rate threshold still completes.

### AI-8.2: API Abuse Protection

**Description:** An inference request costs orders of magnitude more compute than an ordinary API call, so a serving endpoint without a ceiling is a resource-exhaustion target that needs no exploit and no malice to bring down. Enforce per-principal rate limits and consumption quotas at the serving gateway sized to what each class of caller is entitled to, and detect and block the clients that repeatedly exhaust or attempt to evade them. What is bounded here is consumption by an identified caller, which is a different question from whether that caller's traffic is hostile.

**NIST Control Mapping:**

- **SC-5 (partial):** claimed as one of three disjoint slices of the base control, alongside the Network and Environment domain's DDoS Protection, which holds it for absorbing anonymous request floods against HTTP and HTTPS endpoints, and that domain's Web Application Firewall, whose Bot Management and Request Rate Limiting holds it for the unauthenticated automated clients that abuse a web application by rate and repetition below any flood threshold. The split is by mechanism and by scope rather than by layer: the first protects availability against volume the program did not authorize and cannot attribute, the second bounds an anonymous automated client's request rate against an application, and this one bounds what an authenticated, entitled caller may consume from a named inference endpoint, which is enforced as a per-principal budget rather than as capacity and bandwidth. Two earlier outcomes recorded that they were not reopening the SC-5 family for rate limiting, API Security Testing and Runtime API Inventory and Governance, and neither allocated the enforcement claim, both being outcomes that test or enumerate an interface rather than bound it; this outcome is the enforcing claimant for that population and the three are consistent, with all of the base's citations tracked together.
- **Declined:** SC-5(2) and SC-5(3) are not reopened, the capacity, bandwidth, and redundancy mechanism and the denial-of-service detection and headroom monitoring both being cleanly held by DDoS Protection's activities. SI-4 is deliberately not claimed, the behavioral detection of an abusive caller's intent being the sibling Extraction Abuse Monitoring's, and what is contributed here is a ceiling that applies without any theory of what the caller wants. AC-3 and AC-6 are likewise not claimed for the entitlement tiers: which principals exist and what class each belongs to is established by the Identity domain, and this outcome consumes that classification to size a quota rather than issuing an authorization decision of its own.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an inference request costs what it costs wherever the endpoint is hosted, so the per-principal ceiling and the block on persistent abusers are enforced at the serving gateway in isolated enclaves as much as in connected ones.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, and the ceiling matters more rather than less there, since an inference endpoint sized for a fixed set of process clients has no elasticity to absorb an unexpected caller at all.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the serving gateway and the inference endpoint whose request path carries the rate, concurrency, and consumption limits and the block on a client that evades them.
- **Compute:** the serving capacity the ceiling exists to protect, which an unbounded generative request consumes at orders of magnitude the surrounding API estate never sees.
- **Application and Service Account Identity:** the authenticated principals the quota is counted against, since a limit keyed to anything other than the caller's identity either throttles a whole shared-gateway population or exempts all of it.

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

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-5 (partial) mapping. It is not tagged Automate for the reason the Network and Environment domain's WAF Policy Configurations and Custom Rules records, the deliverable being a standing rule-enforcement layer in the request path rather than a gate that displaces a manual review.

Counting per authenticated principal rather than per address is the part that decides whether the limit means anything, since callers behind a shared gateway, a proxy, or a NAT boundary all present one address, and an address-keyed limit either throttles the whole population or exempts every one of them. Token or compute cost rather than request count is the right unit for a generative endpoint, because a single request with a very long context consumes what hundreds of ordinary ones do, and it is event-driven because limits are resized as caller classes and capacity change rather than on a calendar.

#### AI-8.2.2: Abusive Client Detection and Blocking

**Description:** Identify the callers that repeatedly exhaust their quota, retry against enforcement, or rotate credentials and endpoints to evade it, and block them automatically at the gateway under a documented reinstatement path.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the persistent-abuser dimension of the outcome's SC-5 (partial) mapping and is tagged Automate because the block is applied by the gateway on accumulated enforcement events rather than by an operator reading a report. Evasion is what distinguishes an abuser from a caller who is merely over budget: a client that spreads the same workload across several issued credentials or several regional endpoints is defeating the quota rather than exceeding it, and correlating consumption back to an owning organization instead of to a key is what makes that visible.

A reinstatement path has to exist and be written down, because the alternative in practice is an engineer removing the block under pressure with no record of why, and the block list is a configuration item the program can be asked to account for.

### AI-8.3: Third-Party/Foundation Model API Dependency Governance

**Description:** Building on a vendor-hosted foundation model relocates part of the system outside the authorization boundary, where the program controls neither the weights, the infrastructure, nor the retention of what it sends. Restrict which data classes may be transmitted to that API and under what residency and retention terms, manage and rotate the credentials that reach it, and monitor the vendor's security posture and incident-notification performance for as long as the dependency lasts. This is the operating discipline around a decision already taken, not the decision itself.

**NIST Control Mapping:**

- **IA-5(6) (partial), IA-5(7) (partial):** claimed for protecting the vendor API credential commensurate with what it grants access to and for keeping it out of serving code, container images, and platform settings, joining the groups tracked jointly against those enhancements with the Identity domain's credential-protection outcomes, the Application domain's Secret Scanning, CI Credential and Secrets Management, and Secrets Management Audit, and this domain's Training Code Secret Scanning and Training Credential Secrets Management; the scope split from that last one is the target set, a training job reaching the program's own data stores and registries versus a serving path reaching an external commercial endpoint whose credential is also a spending instrument.
- **SA-9 (partial):** claimed at the base for the ongoing monitoring of an external service provider's control compliance that the base control's third element requires, one of five populations the framework divides the control between, alongside the general provider population the Manage pillar's Contract Security Requirements holds, the conventional external services an application calls in its request path that the Application domain's External Runtime Service and Client-Side Code Governance holds, and the external tool-providing servers an AI agent's tool-calling loop reaches that the Identity domain's AI Agent Identities holds, and the providers whose controls the authorization inherits that the Governance domain's Inherited Control Validation holds, all five tracked together. The lifecycle split from Model Selection and Justification is the same one the framework draws between a one-time decision and its continuing operation, the pattern Runtime API Inventory and Governance uses against API Security Testing: that outcome performs a bounded selection, records the residual risks accepted, and closes, whereas the obligations here recur for as long as the API is in the serving path and are what a program discovers it never built when a vendor changes a retention term or discloses a breach.
- **SA-9(5) (partial):** claimed for restricting where the vendor processes and stores what the program sends, which is the enhancement's exact mechanism applied to prompts, retrieved context, and completions; it is one of two holders, split by the same population boundary from the Application domain's External Runtime Service and Client-Side Code Governance, which restricts processing and storage location for the conventional external services an application calls, and the two are tracked together.
- **SR-6 (partial):** claimed for the recurring supplier review the posture monitoring performs, a third slice alongside Model Selection and Justification's pre-adoption assessment of a model supplier and Label Integrity Verification's assessment of a labeling supplier, all three tracked together; the base is cited for the reason both of those recorded, SR-6(1) addressing testing and analysis of a delivered element rather than review of the supplier. Contractual flow-down of any of these terms is the Manage pillar's third-party and supply chain governance rather than work performed here.
- **Declined:** SA-9(2) is not claimed: the enhancement obliges an external service provider to identify the functions, ports, protocols, and services their service requires, a disclosure requirement placed on the provider at acquisition rather than the continuing oversight this outcome performs, and the program-side decision about what a provider-managed service is then permitted inside the network is the CM-7 base claim Platform Service Network Integration holds. RA-3(1) is not reopened either, the supply chain risk assessment of the model and its producer belonging to Model Selection and Justification.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a serving path that calls a vendor-hosted model relocates part of the system outside the authorization boundary wherever the program hosts the caller, an on-premises or hybrid deployment reaching the commercial endpoint over the same egress the cloud case does.
- **Air-Gapped/Isolated:** excluded, because a disconnected enclave has no route to a vendor-hosted API.
- **Cyber-Physical System (OT/ICS):** excluded, because a control system's inference path does not reach a commercial endpoint over the open internet; a program that has genuinely placed a vendor API in an OT-adjacent path has a boundary problem the Network and Environment domain's IT/OT Zone and Conduit Segmentation addresses before this outcome applies.

**Affected Components:**

- **Third-Party Runtime Service Dependency:** the vendor-hosted API as a runtime dependency in the serving path, which is what the posture, subprocessor, and incident-notification review is performed against for as long as the dependency lasts.
- **Third-Party API Model, Foundation Model:** the vendor's hosted model itself, whose weights, infrastructure, and retention of what the program sends are all outside program control and are therefore governed by terms rather than by configuration.
- **Application and Service Account Identity:** the service identity the serving path presents to the vendor, whose API key is vaulted, kept out of code and images, and rotated on cadence and on suspected exposure.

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

**Supplemental Guidance:** This activity carries the outcome's SA-9(5) (partial) mapping. Whether the vendor trains on submitted content is the term to settle first and in writing, because a default-on setting turns every prompt into a permanent contribution to a model the program does not control and cannot have anything removed from. Retrieved context is the transmission most often overlooked, since a retrieval-augmented prompt sends document content the classification review never examined as a prompt, which is why the permitted classes are stated against what leaves the boundary rather than against what a user typed.

Enforcement of the decision belongs to the sibling Inference-Time PII Handling and Output Validation controls and to the Data domain's DLP, and what is owned here is the determination itself, recorded against the DMP's retention and disposition schedule rather than in a separate register.

#### AI-8.3.2: Vendor Model API Credential Management and Rotation

**Description:** Retrieve every vendor model API key from the program's vault at request time, prohibit it from appearing in serving code, container images, or platform settings, and rotate it on a defined cadence and immediately on any suspected exposure.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-5(6) (partial) and IA-5(7) (partial) mappings and is tagged Automate because the retrieval and the rotation execute against the vault and the vendor's key API rather than through a ticket someone files. The vault, the workload identity federation, and the rotation machinery are the Identity and Data domains' rather than provisioned here, following the deferral Training Credential Secrets Management recorded, and what is owned locally is the serving path's use of them.

Vendor key models are the constraint to design around, since many providers issue long-lived keys with no short-lived alternative and no scoping beyond an account, which makes rotation cadence and per-workload key separation the only levers available and makes spend alerting a genuine compromise detector rather than only a budget control.

#### AI-8.3.3: Vendor Security Posture Monitoring

**Description:** Review each model API vendor's current SOC 2 or equivalent attestation, published subprocessor and architecture changes, and incident-notification commitments on a defined cadence, and record any lapse as a risk item against the dependency.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-9 (partial) and SR-6 (partial) mappings. An attestation is evidence about a period that has ended, so the review that matters is of the exceptions and the scope statement rather than of the opinion, and a report whose scope excludes the model-serving product the program actually uses is not evidence about that product.

Notification timelines deserve to be checked against observed behavior rather than against the contract, because the failure a program actually experiences is learning about a vendor incident from a news article, and that is a finding this review is positioned to raise. It is Level 2 and rises to Level 1 wherever the tailored baseline includes SA-9 for an external service in the authorization boundary, since the monitoring is then the control rather than an improvement on it.

### AI-8.4: Retrieval-Augmented Generation (RAG) and Vector Store Security

**Description:** Retrieval augmentation lets documents the model was never trained on reach its context at request time, which moves a live document corpus and its embedding index into the inference path with the model's own trust attached to whatever they contain. Define which corpora and sources the retrieval layer may draw from and under what trust assumptions, screen indexed content for the injected instructions and fabricated authority that constitute a poisoned corpus, carry each source document's access restrictions through to its embeddings, and test whether those embeddings disclose the text they were derived from. Retrieved content is attacker-controlled input arriving with the presentation of a program record.

**NIST Control Mapping:**

- **AC-3 (partial):** claimed for enforcing approved authorizations over the retrieval corpora and the vector index built from them, a third base-control slice alongside Third-Party Application and SaaS Access Governance's application-consent scope and Training Script and Feature-Engineering IP Protection's ML source artifact class, and cited at the base for the reason that outcome recorded, no AC-3 enhancement describing read-restriction of a content class more precisely than the base's general intent.
- **AC-16(3) (partial):** claimed as the framework's first AC-16 citation, for the system-maintained association between a source document's access and classification attributes and the embeddings derived from it, which is the enhancement's exact mechanism applied to a derived representation; the general attribute and policy schema, the decision point, and the enforcement points are the Data domain's Attribute-Based Data and Application Access Enforcement (ABAC), which this outcome consumes rather than duplicating, and what is claimed here is the propagation of those attributes across a transformation that ordinarily discards them.
- **SI-7(1) (partial):** claimed for the integrity screen on indexed retrieval content, a third ML lifecycle slice alongside Data Poisoning Prevention and Detection's initial training corpus and Retraining Data Integrity Checks' accumulated feedback set, all tracked together with the enhancement's other disjoint holders; the split is substantive because a poisoned retrieval corpus never touches the weights and takes effect the moment a chunk is retrieved, so a screen run at training time cannot see it and a model that passed every pre-deployment test is compromised by a document edit. Prompt injection delivered through retrieved content is tested rather than defined here, by the Validation and Continuous Delivery capability's Prompt Injection Testing, and the runtime screen on what the retrieved chunk contains is this outcome's while the screen on what the model then emits is Output Validation's.
- **Declined:** AC-3(11) is not reopened, Training Data Privacy Controls holding it for the raw pre-transformation training stores as a designated information type. SI-10(5) is not reopened for the indexing path either, the enhancement's five input-class slices already being allocated to federation messages, schema-validated API requests, training datasets, model artifacts, and feedback records, and the trust boundary defined here being a statement of which sources may be indexed rather than a format-and-registration check on an ingestion mechanism.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a live document corpus reaching the model's context at request time carries the same trust problem wherever the retrieval layer runs, and an isolated enclave's corpora are written to by its own users rather than by nobody.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, the concrete case being a maintenance or diagnostic assistant retrieving from procedure and equipment documentation on an OT-adjacent workstation.

**Affected Components:**

- **Retrieval-Augmented Generation (RAG):** the retrieval layer itself, whose permitted corpora, source trust classification, and pre-retrieval entitlement filter are what this outcome defines.
- **Vector Store/Embedding Index:** the index the retrieved chunks are drawn from, which carries the propagated access attributes and is the store the inversion test measures for disclosure.
- **Embedding Model:** the model that produces the representations, a transformation that ordinarily discards the source document's attributes and whose change is what re-triggers the inversion testing.
- **Application/API:** the indexing path and the serving path either side of the index, where the poisoning screen and the retrieval filter are enforced.
- **Identity Lifecycle and Governance:** the entitlements the retrieval filter evaluates a requesting principal against are issued, revoked, and re-attested through the Identity domain's lifecycle outcomes rather than through a scheme built here.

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

**Supplemental Guidance:** This activity carries the outcome's AC-3 (partial) mapping. Writability is the criterion that decides trust rather than ownership: an internal wiki any employee can edit and a shared drive a partner can deposit into are untrusted sources by this test even though both sit inside the boundary, and treating them as trusted because they are internal is the mistake this classification exists to prevent.

Content retrieved from an untrusted source is marked as such through to the prompt so the model and the surrounding guardrails can treat it as data rather than as instruction, which is the design decision that makes the sibling screening tractable. It is event-driven because sources are added and reclassified as the corpus grows rather than on a calendar, and it is not tagged Automate because the deliverable is a documented boundary and its access configuration rather than a check replacing manual review.

#### AI-8.4.2: Retrieval Corpus Poisoning Detection

**Description:** Screen documents entering the retrieval index for embedded instruction text, invisible or encoded content, implausible authority claims, and near-duplicate chunks crafted to dominate retrieval for a target query, and hold the flagged content out of the index for adjudication.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping and is tagged Automate because the screen runs as an enforced condition on the indexing path rather than as a review of a delivered corpus. Retrieval poisoning is cheaper than training poisoning by a wide margin and that is the reason to build this: an adversary needs one document rather than a meaningful share of a corpus, and needs it only to rank highly for the queries that matter rather than to move a decision boundary.

Documents already in the index deserve rescreening on change, since the ordinary attack is an edit to a page the program indexed years ago rather than a new upload, and the screen runs against the extracted text the chunker actually produces rather than the rendered document, because content hidden from a human reader by styling or layout is exactly what reaches the model.

#### AI-8.4.3: Source-Document-to-Embedding Access Control Preservation

**Description:** Carry each source document's classification and access-control attributes onto the chunks and embeddings derived from it, and filter retrieval results against the requesting principal's entitlements before any chunk reaches the model's context.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-16(3) (partial) mapping. The failure it prevents is structural rather than exotic: an indexing job runs with an identity that can read everything, the resulting vectors carry no attributes at all, and the retrieval layer then answers every user out of one flat index, so a principal who could not open a document receives its contents summarized.

Filtering before retrieval rather than after is what makes the control real, because a post-filter that discards a chunk the model has already been given has protected nothing, and re-indexing on an access-control change has to be part of the design, since an entitlement revoked in the source system stays in the index until something removes it. Attribute definitions and the policy engine come from the Data domain's ABAC outcome rather than a second scheme, and it is not tagged Automate because the deliverable is attribute propagation and filter configuration in the retrieval path rather than a gate displacing a manual review.

#### AI-8.4.4: Embedding Inversion Resistance Testing

**Description:** Attempt to reconstruct source text and identify contributing documents from the stored embeddings using inversion and membership-inference techniques, and record the recoverable content as a disclosure exposure of the vector store against the program's classification requirements.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, and the honest reason is that SP 800-53 Rev 5 has nothing addressing whether a derived numeric representation discloses its source: the SA-11 family's enhancements name static analysis, dynamic analysis, penetration testing, threat modeling, manual review, and attack surface review, none of which describes an inversion attack against an index, and CA-8 is held full by the Application domain's Penetration Testing for the system-level exercise this is not part of.

The finding it produces is nonetheless what determines whether the vector store has been classified correctly, which is the practical value: an index built from controlled documents is frequently stored and backed up at a lower tier than the documents themselves on the assumption that embeddings are opaque, and this test is the evidence for or against that assumption.

It is tagged Automate for the tool-driven reconstruction runs and Level 3 because the exposure it measures is bounded by the access controls the sibling activities establish, and it is scheduled annually or on a change to the embedding model rather than continuously. The closely related attacks against the model's own weights are held by Validation and Continuous Delivery's Privacy-Attack Testing, and the results of the two are read together.

### AI-8.5: Input Validation

**Description:** What arrives at an inference endpoint is untrusted content that a model will attempt to process no matter what shape it is in, and a serving stack has no equivalent of a compiler to reject nonsense before it costs anything. Validate every inference request against the declared input schema, types, dimensions, and value ranges the deployed model expects, and reject the payloads whose size, encoding, or structure is designed to exhaust or destabilize the serving path rather than to be answered. Rejection at the boundary is cheaper than any downstream handling of a malformed request, and considerably cheaper than a prediction produced from one.

**NIST Control Mapping:**

- **SI-10 (partial):** claimed for checking the validity of inference requests at the serving boundary, a sixth slice of the base control tracked together with the five existing ones and distinguished from each by lifecycle position and by input class: Single Sign on (SSO) checks the signature, audience, and validity window of a received federation assertion or token, Web Application Firewall filters HTTP request components at the network edge against malicious patterns, API Security Testing verifies before deployment that an application's own validation rejects malformed input, Label Integrity Verification checks label values entering the training pipeline, and Retraining Data Integrity Checks validates feedback records against the deployed model's schema. The nearest of the four is that last one, and the split from it is the direction of travel: it validates records on their way into the next training cycle against the schema the deployed model was fitted on, while this outcome validates requests on their way into that same deployed model at the moment it is asked to answer them, so one governs what the model learns and the other what it is asked. The base is cited rather than an enhancement for the reason the earlier slices record, SI-10's enhancements addressing manual override, error resolution, predictable behavior, timing interactions, and trusted-source ingestion rather than boundary validation of a request. The claim is structural rather than semantic and does not overlap the sibling Content Filtering, which judges what a well-formed request says, or the Validation and Continuous Delivery capability's adversarial and out-of-distribution testing, which measures how the model behaves on inputs that are valid by every check here.
- **Declined:** SI-10(5) is not reopened, its five input-class slices being allocated to federation messages, schema-validated API requests, training datasets, model artifacts, and feedback records.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an inference endpoint receives whatever a caller sends it wherever it is fielded, so the schema, shape, and payload-bound checks are enforced at the boundary in isolated enclaves as much as in connected ones.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, and the range and dimension checks are the ones that carry weight there, since a sensor reading outside its physically possible range is a fault or a spoof and is not a question to put to a model.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the serving boundary where the request is checked against the deployed model version's declared contract and rejected rather than coerced.
- **Compute:** the serving capacity the payload bounds protect, an oversized context, a deeply nested or compressed body, or an uncapped generation length being consumed there before any validation downstream would see it.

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

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping and is tagged Automate because the check is an enforced condition in the request path rather than a review of what was submitted. Silent coercion is the same failure Retraining Dataset Content Validation names on the training side and it is worse here, because a request padded to the expected shape produces a confident prediction from data the model never saw the real version of, and nothing in the response indicates that.

The schema is bound to the model version rather than to the service, since a request valid for the version now serving may be invalid for the one that replaces it, and a rollback that reverts the weights without reverting the schema leaves the endpoint validating against a contract nothing implements.

#### AI-8.5.2: Adversarial Input Filtering

**Description:** Reject inference payloads whose size, encoding, nesting depth, context length, or content type is outside the bounds the serving path is engineered for, and cap the per-request compute a single caller can demand.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) mapping and is tagged Automate on the same basis as its sibling. It is the structural complement to the sibling's semantic check, catching what is well formed enough to pass a schema and still hostile: a maximum-length context submitted to consume the endpoint's memory, a deeply nested or compressed payload that expands on parse, or a media file whose declared type does not match its contents.

The output-token or generation-length ceiling belongs here rather than with the sibling outcome's quota because it bounds what one request may cost rather than what one caller may consume in aggregate, and an endpoint enforcing only the second can still be stalled by a single request. It is deliberately not a robustness control: an adversarial example that is correctly shaped, correctly typed, and within every range is invisible to this filter by construction, and it is Validation and Continuous Delivery's Adversarial Evasion Robustness Testing that measures what the model does with one.

### AI-8.6: Output Validation

**Description:** Nothing in a model's construction obliges it to return what the calling system expects, and a generative model will return the contents of its context and its training data as readily as an answer. Check every response against the declared output schema, type, and format contract before the calling system receives it, and scan responses for the secrets, internal system detail, verbatim training content, and classified or sensitive markings that must not leave the boundary. A downstream system that parses model output without this check is executing on attacker-influenced content.

**NIST Control Mapping:**

- **SI-15 (partial):** claimed as the framework's first citation of the control, for validating that what the serving path emits is consistent with the expected content, which is the control's exact language; it has no enhancements in SP 800-53 Rev 5, so the base is already the maximum available specificity. The claim is disjoint from the sibling Content Filtering's slice of the same base and the two are tracked together: this outcome asks whether the response conforms to its contract and whether it carries information that must not leave, both answerable against the program's schemas and sensitivity definitions, while that one asks whether the response says something the program's use policy prohibits, which is a judgment about meaning. What is contributed locally is the designation of model output as a monitored egress channel, the detection patterns and sensitivity labels themselves being consumed from the Data domain's Data Loss Prevention (DLP) and Monitoring rather than fielded again here.
- **Declined:** SI-19 is deliberately not claimed for the leakage scanning, the privacy family belonging to the three-way join Inference-Time PII Handling completes, and the split between that outcome and this one is the content class rather than the direction: personal information in a prompt or a log is that outcome's throughout, and this one covers the wider set of things a response should not contain, program secrets, internal hostnames and stack detail, verbatim passages from a controlled corpus, and classification markings. AU-13 is not reopened either, External Attack Surface Management holding it with AU-13(1) for the monitoring of external public sites where the program's information may have surfaced, an outside-in posture with no relation to filtering a response before it is sent.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a model returns the contents of its context as readily as an answer wherever it is served, and an isolated enclave holds the controlled material a response most needs screening against.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, and the schema half is the mandatory one there, since a control-system client acting on a malformed or out-of-range inference has a physical consequence rather than a parsing error.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the response path where the schema and format contract is enforced and the leakage scan runs before the calling system receives anything.
- **Storage/Database:** the indexed controlled corpora the span-similarity check compares a response against, which is what distinguishes verbatim regurgitation from generation.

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

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping and is tagged Automate because the check executes in the response path rather than as a review of sampled outputs. Generative endpoints are where this stops being trivial, since a model asked for structured output produces something close to it most of the time and the surrounding code is usually written against the successful case, and a downstream consumer that renders or executes the response without validation is a stored injection path the model has been persuaded to write into.

Defining the safe default is the substantive part rather than the check itself: refusing, returning a null result, or falling back to a deterministic path are different decisions with different mission consequences, and the choice is recorded with the model's interface contract rather than left to whatever the exception handler happens to do.

#### AI-8.6.2: Sensitive-Data Leakage Output Scanning

**Description:** Scan model responses before release for credentials and keys, internal hostnames and infrastructure detail, classification and handling markings, and verbatim passages from controlled corpora, and block or redact the response when a pattern matches.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping and is tagged Automate because the scan is an enforced condition on the response rather than a sampling review. It runs on the Data domain's DLP detection engine and classification labels rather than a second stack, and the local contribution is the pattern set specific to model output: retrieved context echoed back past the entitlement filter, system prompt and tooling detail recited on request, and long verbatim spans from a controlled corpus, which is the signal that distinguishes regurgitation from generation.

Marking-based detection is the case that behaves differently from ordinary DLP, since a model can reproduce controlled content without reproducing its markings, so span-similarity checking against the indexed corpora is the mechanism rather than a marking match alone. It is High effort because the false-positive cost lands on the mission rather than on the security team, and a scanner tuned without the mission's own output distribution in front of it blocks legitimate answers until somebody turns it off.

### AI-8.7: Agentic Tool-Call/Action Output Validation

**Description:** A model's structured tool-call output is a request to change something outside the conversation, and the serving stack has no assurance that the request's action and parameters match what the invoking task actually authorized or that dispatching it is safe to do without containment. Validate every tool-call or function-call directive's action identifier and parameters against the task's declared action contract before it reaches the tool or API layer, escalate any directive traceable to retrieved or otherwise untrusted content into a human confirmation regardless of whether the action itself sits on a static high-risk list, and execute the dispatched call inside a sandbox that contains its blast radius. Identity's Agent Tool/API Access Scoping (AI Agent Identities) decides which tool classes an agent may ever reach; what this outcome adds is a check that the specific call requested this turn is one the task actually called for, that its origin was trustworthy enough to dispatch without another look, and that it runs inside a boundary that contains it if it is not.

**NIST Control Mapping:**

- **SI-15 (partial):** claimed as a third disjoint slice of the base, tracked together with Output Validation's and Content Filtering's: that first outcome validates a response's text and format against the calling system's contract, and this one extends the same consistent-with-expected-content language from a text response to a structured tool-call or function-call directive, checking that the action identifier and its parameters match the task's declared action contract before the directive is dispatched. The base is already the maximum available specificity for the reason Output Validation recorded, SI-15 having no enhancements in SP 800-53 Rev 5.
- **AC-4 (partial):** claimed for a further disjoint slice of the base, tracked together with the Network and Environment domain's position-based claimants, Network Micro Segmentation, IT/OT Zone and Conduit Segmentation (IEC 62443), and Network Policy Verification, and with the Data domain's content-classification-based claimant, Data Loss Prevention (DLP) and Monitoring; this outcome's slice is neither position-based nor label-based but provenance-based, enforcing that a tool-call directive whose lineage traces to retrieved or otherwise untrusted content may not flow into an executable action's dispatch without the escalation the second activity performs.
- **AC-3(2) (partial):** claimed jointly with the Identity domain's AI Agent Identities, whose High-Risk Action Human Approval Gate holds the enhancement for the dual-authorization mechanism itself, requiring a human approver before an agent executes an enumerated high-risk or irreversible action; this outcome does not build a second gate, it contributes the provenance-based trigger that routes a directive into that same gate when the directive's origin is untrusted content, regardless of whether the action it names sits on the gate's static high-risk list. Neither claimant is independently sufficient: a gate with no provenance trigger only catches an enumerated action class and misses an ordinarily low-risk action that a compromised turn was talked into issuing, and a trigger with no gate to route into has nowhere to send what it finds, so the two are tracked together before the enhancement is treated as addressed for agentic tool-calling.
- **SC-39 (partial):** claimed for Sandboxed Tool-Call Execution Environment, maintaining a separate execution domain for each dispatched tool call, a fifth environment-isolation claim on the control alongside the Application domain's Ephemeral/Isolated Build Environments and this domain's own Isolated/Sandboxed Experimentation Compute Provisioning, Ephemeral, Containerized Training Environments, and Secure Model Evaluation Environment, all five applying the identical process-isolation reasoning to a different unit of concurrent execution, a build job, a researcher workspace, a training job, an evaluation job, and here a single dispatched tool call. The base is cited for the same reason the other four record: neither the hardware-separation enhancement nor the per-thread enhancement describes container-level job isolation more precisely than the base's general intent.
- **Declined:** AC-6 is deliberately not reopened: whether an agent identity may ever reach a given tool class at all is the Identity domain's Agent Tool/API Access Scoping, and what this outcome checks is whether the specific call requested this turn, with these parameters, is one the task actually authorized, a question that outcome does not ask. SI-10 is likewise not reopened, its slices already allocated and the sibling Input Validation holding the structural check on what arrives at the endpoint; this outcome validates what the model emits toward a tool, the same direction of travel as Output Validation rather than Input Validation's. SC-7(21) is not claimed for the sandbox, on the same reasoning the Application domain's Ephemeral/Isolated Build Environments and this domain's own three sibling sandboxing activities already record: the framework's existing claimants isolate components at the network layer, while this activity isolates one concurrently dispatched tool call's execution on shared compute, a different mechanism SC-39 names precisely. AC-4 is not reopened for the sandbox's network egress restriction either, that restriction being enforced by the Network and Environment domain's segmentation outcomes the sandboxed workload is placed inside rather than a second flow-control claim on top of this outcome's own provenance-based AC-4 slice. AU-12 is not claimed for the action-level record a dispatched call leaves behind: instrumenting the agentic tool-calling loop to emit that record is the Detection domain's Application/API Logging, the same allocation that domain's Comprehensive Logging capability already uses for every other application-adjacent event source the program fields, and what this outcome validates, escalates, or contains is what that instrumentation then records rather than a second capture mechanism built here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** these follow the population Identity's AI Agent Identities defines rather than the broader Model Serving basis set out under Extraction Abuse Monitoring, an agent's tool-calling loop dispatching executable actions wherever the agent runs, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** excluded, because AI Agent Identities excludes it for the same reason, OT and legacy device identity being owned by OT/Legacy Device Identity Controls, which has no equivalent tool-call approval gate for this outcome's second activity to escalate into.

**Affected Components:**

- **Application/API:** the tool and API dispatch layer the directive is checked in front of, and the tool interfaces whose own contracts supply the safe default a failed validation falls to.
- **AI Agent:** the agentic loop itself, whose turns produce the directives validated here and whose re-ingested tool returns are traced for provenance through the multi-step case.
- **AI Agent Identity:** the agent identity whose class-level tool entitlements the Identity domain already scopes, which this outcome's per-call check and provenance trigger sit downstream of within the same turn.
- **Container:** the isolated execution domain Sandboxed Tool-Call Execution Environment stands up per dispatched call, distinct from the workload the agent itself runs on.

**Security Impact:** High

#### AI-8.7.1: Tool-Call Schema and Parameter Validation Against Action Contract

**Description:** Validate each tool-call or function-call directive's action identifier and parameters against the task's declared action contract before the directive is dispatched to the tool or API layer, block dispatch to a defined safe default on any directive that fails validation, and log and alert the ISSO on each blocked directive.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping and is tagged Automate because the check is an enforced condition in the tool-dispatch path rather than a review of a sampled transcript, the same allocation Output Schema/Format Validation uses for the text-response case. Identity's Agent Tool/API Access Scoping already answers whether the agent identity may ever reach the tool class named; what this activity answers is narrower and comes later in the same turn, whether the specific action and the parameters attached to it this call are the ones the task actually declared, which a class-level entitlement check cannot see.

Failing to a defined safe default rather than passing a malformed or out-of-contract directive through matters more here than in the text case, since a nonconforming tool call that reaches the dispatch layer does not render oddly, it executes; the safe default is recorded with the tool's own interface contract rather than left to the calling code's exception path, the same discipline Output Schema/Format Validation applies to its own default.

A blocked directive is also the clearest signal an agent's task has drifted or been steered outside its authorized scope, which is why the ISSO alert stands alongside the block rather than trailing it as an afterthought; the alert and the blocked directive itself are written into the record the Detection domain's Agentic AI Tool-Call and Action Logging (Application/API Logging) maintains rather than a separate notification channel this activity stands up on its own.

#### AI-8.7.2: Provenance-Gated Escalation to Human Approval

**Description:** Trace each tool-call directive back to the retrieved, tool-returned, or otherwise untrusted content it originated from, and route any directive so traced into Identity's High-Risk Action Human Approval Gate (AI Agent Identities) for human confirmation regardless of whether the action appears on that gate's static high-risk action list.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4 (partial) and AC-3(2) (partial) mappings and is tagged Automate for the tracing and routing decision, though the confirmation itself is the human step Identity's High-Risk Action Human Approval Gate performs and is not what the tag describes. Provenance is the trigger this activity adds and the gate's static high-risk action list does not by itself catch: an action ordinarily judged low-risk, a routine lookup or a routine write, is exactly what a prompt-injection-to-action escalation is built to hide inside, and gating only on the enumerated list would let a compromised turn issue it unexamined.

Tracing has to reach through a multi-step agentic loop rather than only the immediate request, since a tool's own return value re-ingested as later context is as untrusted as a retrieved document; the trust boundary consumed here is the one Retrieval-Augmented Generation (RAG) and Vector Store Security's Retrieval Corpus Access Control and Source Trust Boundary Definition already marks through to the prompt, so this activity reads that marking forward into the dispatch decision rather than re-classifying sources of its own. A directive that clears this activity without a provenance match proceeds to ordinary dispatch under the first activity's validation; one that does not is held for the gate's disposition rather than dispatched provisionally while approval is pending.

#### AI-8.7.3: Sandboxed Tool-Call Execution Environment

**Description:** Execute every tool call that clears the first two activities inside an isolated sandbox that restricts network egress to the destinations the call's action contract requires, isolates the filesystem and mounted data to the scope that call needs, and bounds process and resource consumption, so that a manipulated or malicious call cannot escalate beyond the action it was dispatched to perform.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-39 (partial) mapping and is tagged Automate because the sandbox is provisioned and torn down by the platform around each call rather than configured by hand, the same allocation Isolated/Sandboxed Experimentation Compute Provisioning and Ephemeral, Containerized Training Environments use for their own per-job environments. What has to differ from those three siblings is the unit of isolation rather than the mechanism: a research workspace or a training job is isolated for the duration of a session or a run, while a tool call is isolated for the duration of a single dispatched action, torn down and rebuilt on the next one, which keeps a compromised or hung execution from carrying state into the call that follows it.

It is distinct from the two validation activities it sits downstream of: Tool-Call Schema and Parameter Validation Against Action Contract and Provenance-Gated Escalation to Human Approval decide whether and how a call is dispatched, while this activity contains what the call can do once dispatch has already been decided, so a directive that passes both earlier checks is still executed inside a boundary rather than trusted outright. It is also distinct from Agent Tool/API Access Scoping (AI Agent Identities), which decides which tool classes an agent may ever reach at the identity layer; this activity constrains what the executing call itself can touch on the network and filesystem once it is already running, a runtime containment layer beneath that entitlement decision rather than a restatement of it.

Network egress policy and mounted filesystem scope are what have to be defined per tool class rather than left to a generic sandbox default, on the same reasoning Secure Model Evaluation Environment's guidance records for its own egress policy and mounted partitions: a sandbox with no egress restriction contains a compromised process's filesystem access while leaving its network access open, which for a tool call is frequently the more damaging half.

### AI-8.8: Inference-Time PII Handling

**Description:** Personal information reaches a fielded model on two paths the training-time controls never touched: a caller puts it in a prompt, and the serving stack writes it into an inference log that will outlive the request by whatever the retention schedule says. Detect and redact the personal information categories the privacy baseline identified from inference inputs before the model processes them, and minimize what is retained in inference logs and telemetry to the elements the program can justify keeping and for no longer than the schedule allows. The privacy baseline that governs both was set during design and applied to the training corpus by data engineering; this outcome is where it takes effect on the live request path.

**NIST Control Mapping:**

- **SI-12(1) (partial):** claimed as the framework's first SI-12 enhancement citation, for limiting the personal information retained in the inference log and telemetry life cycle to the elements the privacy risk assessment identified, distinct from the SI-12 base slice Model Registry Hygiene Report holds for registry housekeeping. The split from the sibling Output Validation is the content class rather than the direction of travel: personal information anywhere on the request path is this outcome's, on the way in and in what is retained, while the wider set of things a response must not contain, secrets, infrastructure detail, and controlled-corpus content, is that outcome's.
- **SI-19 (partial), SI-19(4) (partial):** claimed as the third member of the joint claim Privacy Requirements Definition opened from the deciding side and Training Data Privacy Controls answered from the training-data applying side: that outcome determines which technique and parameters apply to each data category, the Data Engineering outcome executes them against the corpus, and this one executes them against inference inputs, so SI-19's de-identification obligation and SI-19(4)'s removal, masking, or replacement of direct identifiers each now have one deciding and two applying holders, none independently sufficient, all three tracked together.
- **Declined:** SI-19(6) is deliberately not joined and the fit is the reason: differential privacy is a training-time mechanism applied while the weights are fitted, the two-way claim between Privacy Requirements Definition and Training Data Privacy Controls covers it completely, and nothing in the two activities here perturbs a distribution or spends a privacy budget, so extending the join to that enhancement would claim a mechanism this outcome does not implement. AC-3(11) is not reopened either, Training Data Privacy Controls holding it for the raw training stores.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a caller puts personal information in a prompt and the serving stack writes it into a log wherever the model is fielded, so both the input redaction and the retention limit apply in isolated enclaves as much as in connected ones.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, and the retention half is the one that carries there, since a fielded sensor platform's inference log holds imagery and telemetry as identifying as any enterprise record.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the request path where detection and redaction run before the prompt reaches the model or leaves the boundary for a vendor-hosted API.
- **Storage/Database:** the inference logs, traces, and telemetry stores the minimization decision governs and the DMP's retention and disposition schedule is enforced against.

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

**Supplemental Guidance:** This activity carries the outcome's SI-19 (partial) and SI-19(4) (partial) mappings and is the inference-time half of the applying side of the three-way join, the training-time half being Training Data Privacy Controls' PII Detection and Redaction/Anonymization in Training Data. The heading's qualifier stays because it distinguishes this activity from its sibling by lifecycle point rather than by mechanism, and both would otherwise read as PII handling on the serving path.

Redaction has to happen before the request leaves the boundary rather than before it is logged, which is why the vendor API is named explicitly: a prompt sent to an external model and redacted only on the way into the local log has already been disclosed. Free text is the whole problem here in a way it is not for a structured training corpus, since a caller describes a person in prose rather than filling in a field, and the residual is recorded as accepted risk against the privacy baseline rather than reported as full coverage, the same disposition the Data Engineering half records.

#### AI-8.8.2: Inference Log PII Minimization/Retention Controls

**Description:** Limit the personal information written into inference logs, traces, and telemetry to the elements the privacy risk assessment identified as necessary, and enforce the DMP's retention and disposition schedule on those records automatically.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-12(1) (partial) mapping and is tagged Automate because both the field-level minimization and the disposition run as enforced properties of the logging path rather than as periodic cleanup somebody schedules. Full-fidelity prompt and response logging is the default in every serving framework and observability stack in common use, and it is enabled for a legitimate reason, since debugging a model without seeing what it was asked is nearly impossible, which is exactly why the decision has to be made deliberately rather than inherited.

The tension with Continuous Training is real and worth naming: logged inference records are the raw material that capability's feedback path consumes, so the retention decision is taken jointly with it rather than unilaterally, and the honest resolutions are to retain redacted records, to retain full records under a shortened schedule with the access restriction that implies, or to record the exposure. Retention periods are drawn from the DMP rather than set here.

### AI-8.9: Content Filtering

**Description:** A generative model will produce whatever its training and its context make probable, including content the program is prohibited from producing, and the model has no concept of a use policy to consult. Filter inputs and outputs against the harm and policy categories the program has defined for its mission and user population, with the action on a match and the escalation path recorded, and test the filter against the evasion techniques that defeat it in practice. What counts as prohibited is a program decision that no control catalog supplies.

**NIST Control Mapping:**

- **SI-15 (partial):** claimed for the output-channel filtering the control describes, applied to the content categories the program prohibits, and it is the second of the base control's two disjoint slices, tracked together with Output Validation's; that outcome measures a response against a schema and a sensitivity definition, and this one against a harm taxonomy, which is a judgment about meaning rather than a check against a contract. The honest caveat is that SP 800-53 Rev 5 predates generative content policy and has no control for harmful-content moderation: SI-15 is the nearest mechanism and its consistent-with-expected-content language does cover the filtering itself, but nothing in the catalog speaks to the taxonomy, the thresholds, or the disposition, all of which are program decisions recorded with the model's use policy rather than derived from a control.
- **Declined:** SA-11 and CA-8 are not claimed for the bypass testing, the framework's developer-testing and penetration-testing claims being allocated to the Application domain and the pre-deployment ML validation capability, and the testing here validating a filter this outcome installs rather than assessing the system.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a generative model produces whatever its training and context make probable wherever it is served, and an isolated enclave's user population narrows the exposure without removing the program's own prohibited categories.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, though it is the environment where this outcome matters least, since a control-system inference path with no natural-language interface and a bounded set of process clients presents little of the surface the filter addresses; that narrower applicability is noted at both activities.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the request and response path the screen is enforced on in both directions, and the endpoint the evasion suite is exercised against on its cadence.

**Security Impact:** Moderate rather than High, because the exposure is mission, legal, and reputational rather than a path into the system, and because the input side of the filter is one layer among several: the Validation and Continuous Delivery capability's Jailbreak Testing and Prompt Injection Testing measure the model's own resistance before it is fielded, and this outcome is the runtime layer in front of whatever resistance the model turned out to have.

#### AI-8.9.1: Harmful/Policy-Violating Content Filtering

**Description:** Define the harm and policy categories prohibited for this system's mission and user population, screen both inference inputs and model responses against them, and set the action on a match to block, redact, or flag with the escalation path each implies.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-15 (partial) mapping and is tagged Automate because the screen is an enforced condition on the request and response path. A general-purpose moderation service tuned for a consumer product is usually the wrong starting point for a mission system, since the categories that matter to a program are frequently mission-specific and the categories a commercial filter enforces frequently block legitimate analytical work, which makes the taxonomy definition the substantive deliverable and the tool selection the easy part.

Filtering the input as well as the output is what keeps the record useful, because a request that was refused is the evidence of attempted misuse and a system that logs only what it emitted has none of it. It is Level 2 and rises to Level 1 for any system with an open or public-facing natural-language interface, and it applies thinly on a control system for the reason the outcome records.

#### AI-8.9.2: Filter Bypass/Evasion Testing

**Description:** Exercise the deployed filter against encoding, transliteration, role-play framing, multi-turn decomposition, and language-switching evasions on a defined cadence, and feed every successful bypass back into the filter's rules or classifier.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, testing the mechanism its sibling installs rather than establishing one, and it is tagged Automate for the tool-driven test suite rather than for any human-led exercise. The distinction from Validation and Continuous Delivery's Jailbreak Testing is the subject and the moment: that outcome measures the model's own susceptibility before it is certified to field, and this one measures whether the runtime filter in front of the fielded model still holds, which is a different question that has to be re-asked whenever the filter, the model version, or the prompt scaffolding changes.

Its cadence is quarterly with an event-driven trigger on any of those three changes, and the corpus is versioned so a regression is distinguishable from a new technique. A filter that is never tested against evasion is measured only by the attacks that were not trying, which is the most common way this control is fielded and the reason it appears as its own activity.

### AI-8.10: System Prompt Governance

**Description:** A system prompt edited by whoever has console access and redeployed without review is the same failure Asset Lifecycle Change Control exists to prevent, applied to the one configuration artifact that decides what the model believes its own role and limits are. Maintain an authoritative, version-controlled inventory of every production system prompt, route every creation, modification, or retirement through review and documented approval before it reaches production, analyze what a proposed change could grant or expose, and require structural injection hardening, explicit instruction boundaries, context separation, and role-anchoring language, for any prompt whose tier calls for it. Content Filtering and Input Validation still govern what crosses the request and response boundary; this outcome governs the instruction text the model is given before either ever runs.

**NIST Control Mapping:**

- **CM-3 (partial):** claimed as a fourth disjoint asset-class slice of the review, approve, disapprove, document, and test clauses the framework already divides by asset scope: the Device and Infrastructure domain's Asset Lifecycle Change Control holds the slice for compute, storage, and platform-service assets, the Network and Environment domain's Network Resource Configuration Governance holds the slice for network resources, and the Manage pillar's Configuration Control Board holds the coordination-and-oversight clause across all three; what this outcome adds is the same review-and-approval discipline applied to the system prompt as its own asset class, a configuration artifact none of the other three reaches, and the Configuration Control Board's coordination clause extends to this outcome's changes on the same basis it already extends to the other two. The claim is deliberately distinct from the Validation and Continuous Delivery capability's Jailbreak Testing and Prompt Injection Testing: those measure a candidate model's own resistance to instructions that defeat its alignment as a condition of certification, exercised against a maintained technique corpus, while this outcome governs the prompt as a configuration artifact and invokes those same suites, scoped to the specific change, as its own pre-deployment gate rather than re-implementing an attack corpus. It is likewise distinct from Content Filtering and Input Validation, which act on the request and response crossing the serving boundary at runtime; a prompt an adversary never has to bypass because it never constrained the model to begin with is a gap neither of those outcomes can see, which is why the defense this outcome contributes to is multiple layers rather than one.
- **CM-2(2) (partial):** claimed as a disjoint slice of the automated-currency-and-availability enhancement, split by artifact class from Secure Configurations' Infrastructure-as-Code (IaC) Templates, which holds it for infrastructure definitions, and from Experiment Tracking and Reproducibility and Reproducibility Controls, which hold it for training-run configurations; a system prompt is neither infrastructure nor a training-time value, and nothing else in the framework maintains its currency in a version-controlled repository.
- **CM-4 (partial):** claimed as a fourth disjoint slice of the same asset-scope split CM-3 follows, alongside the Device and Infrastructure domain's Asset Lifecycle Change Control, which is revised to partial rather than full now that this outcome opens a disjoint asset class the security-impact-analysis obligation also has to reach; a prompt change's impact is what capability it grants, what boundary it removes, and what it can be talked into disclosing, which is a different analysis from the blast-radius and control-implication questions Change Risk Assessment asks about a provisioned asset, even though both are performed under the same base control. The Authorization Management capability's Security Impact Analysis (SIA) holds the system-level slice above both, and a prompt change's security review is one of its inputs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a production system prompt is an editable configuration artifact wherever the interface it instructs is fielded, and an isolated enclave is where an unreviewed console edit is least likely to be noticed.
- **Cyber-Physical System (OT/ICS):** excluded on the basis Content Filtering records for its own scope: a system prompt is specifically the instruction layer of a conversational or generative interface, and a control-system inference path with a bounded set of process clients and no natural-language interface has no prompt for this outcome to govern.

**Affected Components:**

- **Prompt/Instruction Layer:** the system prompts themselves, which are the asset class this outcome inventories, version-controls, reviews, hardens, and audits.
- **Application/API:** the applications and serving interfaces the prompts are fielded behind, which are what the discovery sweep enumerates and what a change reaches production through.

**Security Impact:** High rather than the Moderate rating Content Filtering carries, because an ungoverned prompt change does not merely fail to catch a harmful output, it can grant the model a capability, remove a constraint, or expose a system instruction nobody approved, and it does so before either input or output filtering ever gets a chance to act.

#### AI-8.10.1: System Prompt Inventory and Version Control

**Description:** Conduct discovery outreach to every application and ML team to identify each system prompt in production use, record it in the authoritative inventory as an extension of the model record the Artificial Intelligence domain's Model Registration and Inventory Logging already maintains, store the prompt text itself in a version-controlled repository with full history and a defined rollback SLA, and flag any prompt discovered outside this inventory for immediate review.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(2) (partial) mapping, version control being what makes the inventory's currency and availability automatic rather than a matter of whether the last editor remembered to update a document. It extends the model record Model Registration and Inventory Logging writes at the certification gate rather than standing up a second inventory, since that record already captures the certified serving configuration's prompt alongside the artifact digest; what this activity adds is the standalone, browsable catalog with author, purpose, and modification history that a digest bound to one certified version does not provide, and the discovery sweep that catches a prompt fielded outside the gate entirely.

Read access to the repository is broad and write access restricted to the authorized application team, enforced through the mechanisms the Identity domain's Non-Privileged Access Control already fields rather than a parallel permission model built for this one repository.

It is tagged Automate for the version-control mechanism itself; the discovery outreach that seeds the inventory is a one-time and then periodic human process rather than a scan, and is not what earns the tag.

#### AI-8.10.2: System Prompt Change Control Workflow

**Description:** Route every proposed creation, modification, or retirement of a production system prompt through documented review and ISSO sign-off before it reaches production, recording the requestor, the rationale, and the approver against the version-controlled record, and define an expedited emergency path for urgent changes that substitutes mandatory retrospective review for prior approval.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3 (partial) mapping, the review-approve-disapprove-document sequence applied to a system prompt on the same terms Change Approval Workflow applies it to a provisioned asset, with standing oversight and escalation routed to the Manage pillar's Configuration Control Board rather than held here.

The emergency path mirrors Emergency Change Process's structure deliberately rather than inventing a second pattern: documented justification at implementation, mandatory retrospective review, and the same after-the-fact routing through this activity's ordinary approval steps once the urgency has passed.

#### AI-8.10.3: System Prompt Security Review and Injection Hardening

**Description:** Review every new or modified system prompt for injection vulnerability patterns, unintended capability grants, and policy violations before it is approved, block a prompt that fails review from reaching production until the finding is resolved, and require injection hardening, explicit instruction boundaries, context separation directives, and role-anchoring language resistant to redefinition, on every prompt whose deployment tier calls for it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-4 (partial) mapping, the security-impact analysis a prompt change gets before it is implemented, applied to what the change could grant or expose rather than to a provisioned asset's blast radius; the hardening requirement is the corrective action that analysis drives where the finding is structural rather than a one-off fix.

Hardening the prompt's own structure is deliberately not a substitute for Content Filtering's runtime enforcement or Prompt Injection Testing's adversarial measurement, the point Prompt Injection Testing's own guidance already makes about remediation by system prompt alone deserving scepticism: an instruction added to the prompt is defeated by a better-framed instruction in the same context window, which is why this activity is one layer in a defense the outcome's own guidance names as multiple, not the layer that closes the question.

It is not tagged Automate, the review being a human judgment about what a prompt grants or exposes rather than a parameterized scan, the same basis the framework excludes penetration testing and threat modeling from the discipline.

#### AI-8.10.4: System Prompt Pre-Deployment Testing and Periodic Audit

**Description:** Require functional correctness testing, output policy compliance checks, and, for a material change, a re-run of the Validation and Continuous Delivery capability's adversarial suites scoped to the modified prompt, before deployment, and conduct an audit at least annually and after any significant model or policy change covering version-control currency, review status, hardening compliance, test currency, and acceptable-use-policy alignment, reporting findings to the ISSO and the AI/ML Governance Review Board.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the audit and test-before-finalizing dimension of the outcome's CM-3 (partial) mapping, the periodic audit being the same discipline Registry Retention Policy Compliance Reporting applies to the model registry, applied here to the prompt inventory instead.

The adversarial suite it invokes is Jailbreak Testing and Prompt Injection Testing, re-run against the specific modified prompt rather than a new corpus built for this outcome, on the reasoning the outcome-level guidance states; a prompt change material enough to alter what the model will do is material enough to re-earn the certification those suites gate.

Findings routed to the Manage pillar's AI/ML Governance Review Board are what let a pattern across many individually-approved prompts, a recurring hardening gap, a team that consistently skips review, surface at the level the individual change-control workflow cannot see.

### AI-8.11: Model Artifact Encryption and Watermarking

**Description:** Trained weights are the most concentrated asset the program produces, embodying the corpus, the compute, and the engineering that went into them in a file that copies in seconds. Require every model artifact to be encrypted at rest under program-controlled keys wherever it comes to rest, including the registry, the serving node's local cache, and any device it is delivered to, and embed a recoverable mark in the artifact so that a copy found outside the program can be attributed to the recipient it was released to. Encryption addresses the copy that has not happened yet, and the mark addresses the one that already has.

**NIST Control Mapping:**

- **SC-28(1) (partial):** claimed for the model artifact class specifically, and the framing follows the artifact-class splits the framework already uses for SI-7(15) and CM-14 rather than reopening the base: the Data domain's Default Data at Rest Encryption holds the SC-28 baseline for the storage services the program operates, and this outcome states the requirement for an artifact whose copies propagate past those services onto serving-node caches, edge devices, and offline transfer media that the storage-tier default does not reach. The enhancement carries four claimants split by the thing encrypted rather than by mechanism: Default Data at Rest Encryption holds the volume, disk, and database tier, Data Rights Management (DRM) the file-bound protection that travels with a released document, Classification-Tied Document/Field-Level Encryption the label-keyed per-item protection, and this outcome the model artifact wherever it comes to rest; all four are tracked together, and Default Data at Rest Encryption names this outcome from its own side. This is a narrower position than the SC-28 declinations Training Data Privacy Controls and Training Script and Feature-Engineering IP Protection recorded, and it is consistent with them: both declined the base for repositories that sit inside the Data domain's storage tier, whereas the propagation of the artifact beyond that tier is what the heading annotation on the first activity commits to as locally distinct.
- **Declined:** the SC-28 base and the remaining enhancements are not reopened. Watermarking carries no citation at all, and the reason is worth stating plainly rather than papering over: SP 800-53 Rev 5 contains no control addressing the marking of an artifact for later attribution of an unauthorized copy. The nearest family is SR-4, whose provenance and genuineness slices are held across the Application domain's build outcomes and this domain's Model Provenance and Integrity Verification, and it is not reopened because every one of those concerns establishing what an artifact received from a supply chain is, while a watermark marks an artifact leaving the program and is read only after control of it has been lost. The gap is recorded here rather than resolved by a citation that would not survive an assessor asking which control language it satisfies.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** trained weights come to rest in a registry, in object storage, and on a serving node's local disk wherever the program operates, and an isolated enclave adds offline transfer media to that list rather than removing anything from it.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring.

**Affected Components:**

- **Self-Hosted Model:** the trained weights themselves, the asset both the encryption requirement and the per-recipient mark are applied to.
- **Artifact/Model Registry, Object/File Storage:** the registry and object stores the artifact is held in, which are also where the release register the watermark's attribution depends on is maintained.
- **Compute:** the serving nodes whose local cache holds a decrypted copy for as long as the pod lives, the copy that most often escapes the storage tier's default.
- **Edge/Embedded AI Device:** listed because a model delivered to a fielded device comes to rest on that device's storage, and a device the program does not physically control is also the case that most justifies the mark.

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

**Supplemental Guidance:** This activity carries the outcome's SC-28(1) (partial) mapping. The heading annotation is permanent and records the relationship precisely: the Data domain's Default Data at Rest Encryption supplies the mechanism and the baseline, and what is added here is the requirement that it follow the artifact past the storage tier, which is where model weights differ from ordinary data.

The serving node's cache is the copy that usually escapes, because a model server pulls the artifact once and holds it decrypted on local disk for as long as the pod lives, and an inventory of where a given version physically exists is the prerequisite to claiming the control at all. Customer-managed keys are worth insisting on for this artifact class even where the program accepts platform-managed keys elsewhere, and that decision is recorded through the Data domain's Encryption Key Ownership and Control rather than made here. It is not tagged Automate because the deliverable is encryption configuration and scope, following the allocation Training Script and Feature-Engineering IP Protection used.

#### AI-8.11.2: Model Watermarking for Provenance/Theft Attribution

**Description:** Embed a recoverable, per-recipient mark in released model artifacts using weight-space or output-space watermarking, and maintain the extraction procedure and the release register needed to attribute a recovered copy to the recipient it was issued to.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no control citation for the reason the outcome records, and it is Level 3 because it deters and attributes rather than prevents, and because nothing in a tailored baseline will require it. It is worth building where the model is released to a partner, a subcontractor, or a fielded device the program does not physically control, and worth skipping where the artifact never leaves an enclave the program operates.

The mark is useless without the register, since attribution requires knowing which mark went to whom, and that register is maintained alongside the model registry rather than as a separate list. Watermark durability against fine-tuning, quantization, and distillation is the property to test rather than assume, since an adversary who can run the model can usually perturb it, and output-space watermarks in particular survive weight modification but disappear when the output is paraphrased.

It is event-driven because a mark is applied at each release rather than on a cadence, and it is not tagged Automate because the deliverable is a marking technique applied at release and a register maintained alongside it rather than a check displacing manual review.

### AI-8.12: On-Device Extraction Resistance

**Description:** Fielding a model onto hardware an adversary can physically hold removes every assumption the rest of this capability rests on, since the host operating system, the filesystem, and the memory the model executes in are all under the holder's control. Deploy on-device inference inside a trusted execution environment or secure enclave so that the weights are decrypted and executed in hardware-isolated memory the host cannot read, and validate that a holder of the device cannot recover them from storage, from memory, or through the debug and side-channel paths the hardware exposes. On a device in an adversary's hands, software isolation is a request rather than a control, and physical protection of the device itself is the PSO's rather than this outcome's, which assumes that protection has already failed.

**NIST Control Mapping:**

- **SC-39(1) (partial):** claimed to close a reservation the framework left open explicitly: Ephemeral/Isolated Build Environments cited SC-39 at the base and recorded that neither the hardware separation enhancement nor the per-thread enhancement describes container-level job isolation, and the three ML outcomes that joined that base claim, Secure Experimentation Environment, Ephemeral, Containerized Training Environments, and Secure Model Evaluation Environment, all took the base on the same reasoning. A trusted execution environment is the hardware separation mechanism that reservation named, so this outcome claims the enhancement rather than adding a fifth voice to the base, and the mechanism is genuinely different in kind from the other four: those maintain execution domains the platform enforces and a sufficiently privileged host can inspect, while this one places the model's memory outside the reach of a host the adversary may already own. The enhancement has exactly two holders, disjoint by environment rather than by mechanism: the Data domain's Confidential Computing and Column Level Encryption activity carries SC-39(1) (partial) under Default Data at Rest Encryption for the cloud analogue and records the same division from its own side, and the two are tracked together before it is treated as satisfied.
- **Declined:** the SC-39 base is not reopened. SC-28(1) is not claimed here either, the sibling Model Artifact Encryption and Watermarking holding it for the artifact at rest including on the device's own storage, and what is added by this outcome is that the decryption and the execution both occur inside the isolated region rather than in host memory after the file is opened.

**Deployment Type:**

- **On-Premises, Hybrid:** retained for edge nodes in physically uncontrolled locations, where the hosting platform is the program's but the physical custody of the node is not.
- **Cyber-Physical System (OT/ICS):** the central case rather than an inherited one, a model fielded onto or beside control-system hardware being exactly the deployment an adversary can put on a bench.
- **Air-Gapped/Isolated:** retained because a fielded disconnected platform is precisely a device nobody is watching.
- **Cloud:** excluded, because a model served from a cloud tenancy is not on a device an adversary can hold, and that confidential-computing case is the Data domain's Confidential Computing and Column Level Encryption rather than a merger of the two.

**Affected Components:**

- **Edge/Embedded AI Device, Mobile Device:** the fielded hardware whose enclave the inference runtime is deployed into and whose storage, memory, debug, and side-channel paths the validation exercises.
- **Compute:** the on-device inference runtime and the hardware-isolated memory region the weights are decrypted and executed in.
- **Self-Hosted Model:** the program-operated weights sealed to the device's hardware, which are what a holder of the device is attempting to recover.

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

**Supplemental Guidance:** This activity carries the outcome's SC-39(1) (partial) mapping. Effort is Extensive because it is a hardware and platform decision rather than a configuration one: the enclave has to exist on the target device, the inference runtime has to be portable into it, and accelerator access from inside an enclave is limited or absent on much of the hardware programs actually field, which frequently forces a smaller or quantized model and makes this a design constraint on the model rather than a wrapper around it.

Sealing the artifact to the hardware is what distinguishes this from encrypting it, since a key held anywhere the host can reach is recoverable by whoever holds the host. Attestation is the part most often skipped and the part that makes the rest meaningful, because an enclave whose measurement nobody checks will happily run a substituted runtime. It is Level 2 rather than Level 1 because it is required only where the deployment is genuinely on uncontrolled hardware, and event-driven because it is settled at platform selection and revisited when the hardware changes.

#### AI-8.12.2: Model Weight Extraction Resistance Validation

**Description:** Attempt to recover the model weights from a representative fielded device through its storage, memory, debug and JTAG interfaces, and the timing and power side channels its hardware exposes, and record what proved recoverable as residual risk against the deployment decision.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity validates the mechanism its sibling deploys and carries no independent citation, following the allocation the framework uses wherever a test verifies a control another activity establishes. It is not tagged Automate because the work is human-led laboratory analysis against physical hardware, which the cross-cutting discipline criteria exclude in the same way they exclude penetration testing and red teaming.

The realistic finding is partial rather than binary, since a determined holder with the device on a bench and unlimited time will usually get something, and the useful output is what it cost them and what fraction of the model it yielded, which is what an accountable authority actually needs to weigh against the mission benefit of fielding it. Where the enclave is a vendor's, the program's leverage is the vendor's own published evaluation and certification rather than an independent teardown, and citing that evidence with its scope stated is the honest position rather than implying an assessment the program did not perform. It is annual and re-run on a hardware revision or a change to the model's format.

### AI-8.13: Offline/Air-Gapped Model Integrity Verification

**Description:** Inside an enclave there is no transparency log to query and no revocation endpoint to reach, so every trust decision about a model has to be made from material that crossed the boundary with it. Assemble each model destined for a disconnected environment as a signed offline package carrying its weights, configuration, tokenizer and preprocessing assets, and a digest manifest, and verify that package at load time inside the enclave against a public key pinned as part of its approved import. This is the pattern Model Provenance and Integrity Verification described as the air-gapped exception, built out as its own mechanism and generalized to every artifact loaded there rather than only externally sourced ones.

**NIST Control Mapping:**

- **SI-7(6) (partial):** claimed for the cryptographic detection of unauthorized change to the composed offline package between the point it is assembled and the point it is loaded, a second slice split by artifact class from the Application domain's Artifact Bundle Integrity Verification, which holds the enhancement for a release bundle of images, manifests, charts, and configuration; the split is substantive because a model package's members are weights, tokenizer, preprocessing assets, and a serving configuration that must match each other exactly, and a package that verifies member by member while pairing a checkpoint with the wrong tokenizer is intact and wrong.
- **Declined:** CM-14 is deliberately not reopened: Training Artifact Signing recorded its claim as the third and final ML slice of that control and the sixth member framework-wide, and reopening it would contradict a closure the framework stated rather than add a distinguishable one. SI-7(15) is likewise not reopened, its five artifact classes being allocated across container images, the hardware and firmware components the Manage pillar's Hardware and Firmware Provenance Verification covers, externally sourced models, experiment checkpoints, and the trained artifacts Training Artifact Signing holds, with that outcome expressly covering verification at admission to serving; this outcome consumes both of those signatures rather than re-signing over them, and what it adds is the package that carries them across a boundary and the pinned key material that lets them be checked where no issuing infrastructure is reachable. Media handling and transport across the boundary belong to the Data domain's Media Protection Policy and Procedures rather than here.

**Deployment Type:**

- **On-Premises:** retained for networks with no route to public transparency infrastructure, where signatures cannot be resolved against a publisher's endpoint even though the network itself is not formally disconnected.
- **Cyber-Physical System (OT/ICS):** retained for the disconnected control-system enclaves where a model reaches a device by hand-carried media.
- **Air-Gapped/Isolated:** the defining case, an enclave with no transparency log to query and no revocation endpoint to reach being the environment the carried-in, pinned-key pattern exists for.
- **Cloud, Hybrid:** excluded, because a connected deployment resolves signatures and revocation against reachable infrastructure through the existing load-time verification, so the carried-in pinned-key pattern is not required there and would add a key-distribution burden with nothing to show for it.

**Affected Components:**

- **Self-Hosted Model:** the program-operated weights the package is composed around and whose load is refused when verification fails.
- **Object/File Storage:** the enclave's local artifact store the package lands in, where a substituted file between imports is what per-load verification exists to catch.
- **Compute:** the serving stack's load path, which is where the signature and manifest digests are checked before any member is opened.
- **Edge/Embedded AI Device:** the fielded disconnected platforms a model reaches by hand-carried media and is verified on before it runs.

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

**Supplemental Guidance:** This activity carries the outcome's SI-7(6) (partial) mapping and is tagged Automate because the package and its manifest are produced by the release pipeline rather than assembled by hand before a transfer. It draws on the ML signing identity Training Artifact Signing's key management activity established rather than provisioning a second one, and it signs the package rather than the weights, since the weights already carry that outcome's signature and re-signing them would assert nothing new.

The manifest is the control for the reason Artifact Bundle Integrity Verification records, that a digest recomputed at load and compared against a value the loading process itself supplied proves only that a file was read twice, so it is produced at build time and travels signed. Public key material and any revocation state the enclave will need are packaged and transferred through the program's approved import process rather than alongside the artifact as ordinary content, since a key carried in the same untrusted package it is meant to authenticate establishes nothing.

#### AI-8.13.2: Air-Gapped Integrity Verification at Load Time

**Description:** Verify the offline package's signature and every manifest digest against the public key pinned during the approved import before the serving stack loads any member, and refuse the load rather than warning when verification fails or the pinned key is absent.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(6) (partial) mapping and is tagged Automate because the verification is an enforced condition in the load path rather than a check an operator performs before starting a service. Refusal has to be the default for the reason every signing outcome in this framework records, and the exception worth designing for is the pinned key's own expiry, since a key that lapses inside an enclave with no route to a renewal service turns a verification control into an outage; the rotation and re-pinning schedule is set as a program decision at import rather than discovered when a load fails.

Verifying at every load rather than once at import is what closes the interval in which a substituted file in the enclave's local artifact store would go unnoticed, the same reasoning Model Provenance and Integrity Verification applied to its own hash check. What the verification cannot establish is that the package was correct when it was signed, which is why the import process that pins the key is a reviewed decision rather than a file copy.

### AI-8.14: Rollback/Kill-Switch Mechanism

**Description:** Every other outcome in this capability assumes the model can be left running while a problem is investigated, and the ones that matter most are the cases where it cannot. Build the capability to cut serving traffic back to a previously validated model version, one that has not since been withdrawn, within a defined recovery time, and wire a kill switch that takes the model out of the inference path entirely, invocable automatically by the monitoring that detects a failure and manually by an accountable operator. A program that discovers during an incident that reverting a model means rerunning a deployment pipeline has no rollback capability, only a deployment process.

**NIST Control Mapping:**

- **CP-10(4) (partial):** claimed for restoring the serving path to a known, operational state within a defined time period from configuration-controlled and integrity-protected information, which is the enhancement's exact language applied to a model version whose artifact is held signed and versioned in the registry; it is one of three holders tracked together, alongside Certification to Field's Rollback/Kill-Switch Readiness Check, which exercises what this outcome builds, and the Application domain's Application Rollback, Progressive Delivery, and Feature Flag Governance, which holds the equivalent restoration for a fielded application release.
- **CP-12 (partial):** claimed for the safe mode the kill switch enters, and it has no enhancements in SP 800-53 Rev 5, so the base is the maximum available specificity; the enhancement-versus-base split between the two citations is deliberate and matches the two activities, one restoring a prior known-good state and one placing the system in a restricted mode of operation with the model removed from the path.
- **Declined:** the CP-10 base is not cited, since the recovery and reconstitution of the system as a whole after a disruption is a contingency-planning obligation the Operate pillar's recovery domain carries and this outcome performs one bounded component-level restoration within it; CP-10(2) and CP-10(6) are not claimed either, transaction recovery and component protection describing mechanisms this outcome does not implement. SI-13 was considered and is deliberately not claimed: predictable failure prevention addresses mean time to failure of components and their substitution before failure occurs, which describes neither a version cutover nor an emergency stop, and citing it would put a control in the mapping that an assessor reading its language would not recognize in this outcome.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a model that has to come out of service has to come out of service wherever it was fielded, and an isolated enclave with no route to a redeployment pipeline is where a warm prior version matters most.
- **Cyber-Physical System (OT/ICS):** included on the basis set out under Extraction Abuse Monitoring, and it is the environment that most constrains the design, since a control system cannot simply stop receiving inferences and the safe mode there has to be a defined fallback behavior rather than an absence of one.

**Affected Components:**

- **Application/API:** the serving endpoint whose traffic is cut back to the prior version or placed into the defined safe mode, and the operator path the manual invocation is exercised through.
- **Self-Hosted Model:** the current and previously validated model versions, the rollback unit being the serving configuration as a set rather than the weights alone.
- **Compute:** the serving platform that holds the prior version loadable and executes the cutover on a single instruction rather than through a redeployment.
- **Edge/Embedded AI Device:** the fielded devices a version cutover or a kill-switch invocation has to reach, which is where both paths are hardest to exercise and most necessary to prove.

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

**Supplemental Guidance:** This activity carries the outcome's CP-10(4) (partial) mapping and is tagged Automate because the cutover is executed by the serving platform on a single instruction rather than through a sequence of manual steps. Blue-green or canary serving is the ordinary way to hold the prior version warm and is what makes the recovery time achievable, since a rollback that has to pull, decrypt, and load an artifact takes as long as a deployment and is a rollback only in name.

The dependencies around the model are what actually break a rollback: a reverted model paired with the current feature transformation, prompt template, or input schema is a configuration nobody validated, so the rollback unit is the serving configuration as a set rather than the weights alone. The recovery time is a documented program decision derived from the mission consequence of a bad model rather than from what the platform happens to achieve, and the exercise that proves it is held by Certification to Field's readiness check.

A rollback path that accepts any earlier version is also a downgrade path, and an adversary who can invoke it can reintroduce a model the program already retired for a security reason. Valid rollback targets are therefore limited to versions whose certification still stands in the authoritative inventory Model Registration and Inventory Logging maintains: a version withdrawn because a vulnerability, a poisoned corpus, or a failed red-team finding was later traced to it is marked as such there, and the serving platform refuses to load it rather than relying on the operator to remember why it was retired.

#### AI-8.14.2: Kill-Switch Trigger Integration

**Description:** Implement a kill switch that removes the model from the inference path and places the serving endpoint in its defined safe mode, and wire both an automated invocation path from the monitoring conditions the program specifies and a manual path an accountable operator can exercise without engineering assistance.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-12 (partial) mapping and is tagged Automate for the monitoring-driven invocation path, though the manual path is deliberately a human decision and is not what the tag describes. Defining the safe mode is the substantive work and it is a mission decision rather than an engineering one: refusing the request, returning a deterministic fallback, or handing the decision to a human operator are different behaviors with different consequences, and a control system frequently cannot take the first, which is where this activity is hardest.

Both paths need to be exercised rather than assumed, because a manual switch that turns out to require a platform engineer with production credentials at three in the morning is not a control an operator holds. The automated triggers are drawn from the conditions Operations and Continuous Monitoring's drift alerting and canary prompt testing already produce rather than defined again here, and the reinstatement path out of safe mode is documented alongside the switch, since a kill switch with no defined way back gets left unused.

## AI-9: Operations and Continuous Monitoring

Operations and Continuous Monitoring closes the artificial intelligence domain's loop, watching a model the program has already certified and fielded for the failures that only appear once it has been serving for a while. A model decays without anyone touching it, because the world its training data described keeps moving, and the pipeline that would retrain it, the registry that stores it, and the callers that query it all remain live surfaces an adversary can reach long after the certification gate closed behind them. Its outcomes measure the movement in what the model sees and what it produces, verify that the retraining path and the registry behind it are still the ones the program approved, exercise the fielded model against a suite whose answers are already known, carry the serving layer's abuse findings to the organization that acts on them, keep the model registry itself clear of the versions nothing references, and close out a retired model deliberately when a model owner decides to retire it rather than lets its assets accumulate unaccounted for.

### AI-9.1: Model Drift Detection and Alerting

**Description:** A model's accuracy is a property of the world it was fitted to, and that world does not hold still, so performance decays quietly without an error, an alert, or a change anyone made. Track the fielded model's output distribution, prediction confidence profile, and, where ground truth returns, its measured accuracy against the baseline recorded with the certified version, alert the model owner when the movement passes the threshold the program set, and drive the retraining decision from that signal rather than from a calendar. Sustained drift is also what a successful poisoning or evasion campaign looks like from the inside, which is why the same signal routes to security review and not only to the owner.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed partial for the monitoring of a fielded model's own output behavior against its certified baseline, a further disjoint scope of a base control the framework holds at several and one no existing claimant reaches: Extraction Abuse Monitoring watches the read path out of the model for a caller's intent, Continuous Authentication of Feedback/Retraining Data watches the write path into the next version, and this outcome watches what the model itself is producing irrespective of who asked.
- **CA-7 (partial):** claimed partial for the ongoing monitoring of program-defined metrics and the security status reporting the dashboard activity delivers, a fifth subject slice alongside the identity and account-management slice AMP Compliance Verification holds, the application vulnerability slice Unified Vulnerability Dashboard holds, and the backup and recovery slice the Operate pillar's Backup Health and Operations Monitoring holds, with the program-wide continuous monitoring strategy, metrics, and frequencies remaining the Manage pillar's Continuous Monitoring Plan (ConMon). The separation from Certification to Field's Deployment Risk Threshold Evaluation is stated from that outcome's side and holds from this one, a score bound to one candidate and consumed once by the fielding decision being a different artifact from a view that moves as measurements arrive.
- **Declined:** no SI-4 enhancement is cited, on grounds each existing claimant has already recorded: those naming a collection point name a mechanism this outcome does not use, SI-4(2) is held by Identity Platform Threat Detection and Hardening for per-event real-time analysis while a drift signal exists only across a window, SI-4(5) and SI-4(13) are held by OT/Legacy Passive Monitoring as clean claims, and SI-4(12) is held by the sibling Production Abuse Monitoring for the security organization's alert path, whereas the alert here is delivered to the model owner and its consequence is a retraining cycle rather than an incident. CA-7(3), CA-7(4), and CA-7(6) are deliberately not extended: the first two are held for STIG finding trend analysis and accepted design risk respectively, and the third addresses the currency of monitoring results as evidence, which is the Manage pillar's repository question rather than this outcome's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** Deployment Type follows Model Serving's serving-stage basis rather than the design and pipeline-stage basis the earlier ML capabilities cite, since everything measured here is a property of a model already answering requests, and the siblings below cite this basis rather than restating it.
- **Cyber-Physical System (OT/ICS):** included on that same serving-stage basis, with the caveat that a control-system deployment frequently returns no labeled ground truth at all, leaving the unsupervised output and confidence measures as the whole of the signal.

**Affected Components:**

- **Self-Hosted Model:** the fielded model version whose output distribution, prediction confidence profile, and measured accuracy are compared against the reference values recorded with the certified version.
- **Application/API:** the serving path producing those predictions, which is where the monitored signal is collected and where the retraining trigger is read from.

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

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping. Ground truth latency is the constraint that shapes the design, because a label that arrives weeks after the prediction it grades makes accuracy the slowest indicator the program has, and a monitor built on accuracy alone will report a problem long after the model started causing it; the unsupervised measures, output class balance, confidence distribution, and rejection rate, are what make the signal timely and are available immediately.

The reference values are read from the artifacts the certification gate preserved rather than recomputed from recent production data, since a baseline that follows the model tracks drift instead of detecting it. Per-segment measurement is worth the extra work, as a model that has degraded badly on one population and improved slightly elsewhere is stable in aggregate and is the case a single number is least able to show.

#### AI-9.1.2: Drift Threshold Alerting and Retraining Trigger

**Description:** Set the drift magnitude and persistence at which the monitor alerts the model owner and opens a retraining cycle, wire the threshold to fire on the monitor's output rather than on a review meeting, and record those thresholds alongside the program's other documented gate criteria.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alerting dimension of the outcome's SI-4 (partial) mapping. Persistence belongs in the threshold alongside magnitude, because a single window's excursion on a low-traffic endpoint is ordinary variance and a smaller deviation held for a month is the thing worth acting on, and a threshold expressed only as a magnitude produces the alert volume that gets the monitor muted.

An automatic retraining trigger is not an automatic fielding decision, and the distinction has to be built in rather than assumed: the candidate a triggered cycle produces re-enters Certification to Field on the same terms as any other, since a model promoted because drift was detected has been validated against nothing. A drift excursion that coincides with an abuse finding or a poisoning alert is escalated as a security event rather than closed as a retraining ticket, which is the routing decision to record in advance instead of leaving to whoever reads the alert.

#### AI-9.1.3: Model Health/Performance Dashboard

**Description:** Present drift trend over time, the retraining triggers that fired and what each produced, and the registry and certification status of every fielded model version in one view scoped to the model owners, the PMO ISSE, and the AO.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping, the status reporting element being what turns a set of measurements into a delivered posture. The view spans this capability rather than this outcome, drawing the registry and source-validation status from the two registry outcomes and the input-side movement from Data Drift Detection and Alerting, because a reader asking whether the program's fielded models are healthy is asking one question and will not visit four consoles to answer it.

Model version is the axis the whole view is keyed to, since a drift trend that silently spans a retraining boundary describes two different models as one and is the most common way this display misleads. Access is scoped rather than open, on the reasoning Dashboard Access and Stakeholder Reporting recorded, and it is Level 2 because the mandatory floor is that drift be detected and acted on, which the sibling activities satisfy without any view at all.

### AI-9.2: Data Drift Detection and Alerting

**Description:** Nothing about the inference requests reaching a fielded model is under the program's control, and a shift in what they contain changes the model's answers before any output measure registers it. Compare the statistical distribution of production inference inputs, feature by feature where the schema permits and in embedding space where it does not, against the training and validation distributions recorded with the certified model version, and raise a finding when the divergence passes the threshold set for that model. What the finding cannot settle on its own is whether the world moved or somebody moved it, which is why the adjudication path rather than the detector is this outcome's substance.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed partial for the monitoring of the production inference input stream's distribution over a window, and the split from the sibling Model Drift Detection and Alerting is by subject rather than by mechanism: that outcome measures what the model emits, this one measures what it is being given, and the two diverge in exactly the case that matters, since a model whose inputs have moved sharply while its outputs still look plausible is the signature of a model confidently answering questions it was never validated to answer. The two are deliberately not merged, because the input-side finding arrives first and the response to it is an investigation rather than a retraining cycle.
- **Declined:** no enhancement is cited and no second citation is taken, which is a narrower claim than the sibling's on purpose: this outcome produces no posture view of its own, its findings surfacing through the sibling's dashboard, so extending CA-7 here would claim a reporting function that lives one outcome over. SI-10 is deliberately not claimed for the distributional check even though the subject is inference input, since Input Validation holds the base control for the per-request schema, type, and range contract and acts on a violation, whereas every input this outcome examines is individually valid and the property being measured belongs to the aggregate stream rather than to any record in it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the serving-stage basis set out under Model Drift Detection and Alerting applies unchanged, the input stream being a property of a model already answering requests.
- **Cyber-Physical System (OT/ICS):** included on that same basis, and where this outcome earns the most, because a sensor or process input stream shifts on equipment replacement, recalibration, and seasonal condition without a single request being anomalous.

**Affected Components:**

- **Self-Hosted Model:** the certified model version whose recorded training and validation distributions are the reference the production stream is measured against.
- **Application/API:** the serving path the production inference requests arrive through, which is where the input stream is sampled.
- **Storage/Database:** the store holding the versioned reference distributions and the distributional summaries retained in place of the raw inference records.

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

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping. The reference distribution has to be versioned and stored with the model rather than derived from the dataset on demand, because a corpus that has since been extended or resampled is not the distribution this model was fitted to, and the comparison silently becomes meaningless at the first retraining.

Retaining raw inference inputs to compute the comparison collides directly with the minimization Inference-Time PII Handling enforces, and the resolution is to compute and retain the distributional summary rather than the records behind it, which is also the only version of this monitor that works where the inputs are controlled. Expected seasonality is declared in advance rather than discovered through alerts, since a model whose traffic legitimately shifts every quarter will otherwise train its owners to dismiss the one shift that was not seasonal.

#### AI-9.2.2: Drift Threshold Alerting and Investigation Workflow

**Description:** Set the divergence threshold at which an input drift finding is raised, route each finding to an adjudicator able to distinguish an environment change from a deliberate manipulation, and record the disposition against the model version it concerns.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alerting dimension of the outcome's SI-4 (partial) mapping and is not tagged Automate, because the threshold firing is a property of the sibling monitor while what is built here is the human adjudication the finding requires, which no tool performs. The three dispositions worth separating are a genuine environment shift that calls for retraining, an upstream data pipeline or sensor fault that calls for a fix outside the model entirely, and a manipulation of the input stream that is an incident, and a workflow offering only the first is how the third gets closed as the first.

The disposition that must never be available is recomputing the reference distribution from recent production data to clear the finding, on the same reasoning inventory drift cannot be closed by updating the authorized record. Where the finding concerns a model whose feedback loop retrains it, the adjudication is taken jointly with Continuous Training's feedback channel monitoring, since the same manipulation shows on both surfaces and two separate investigations of one campaign will each conclude it is small.

### AI-9.3: Retraining Pipeline Integrity Verification

**Description:** A retraining pipeline is a standing instruction to build the program's next model, and it executes unattended on a schedule long after anyone last read it, which makes an edit to that instruction the cheapest durable attack available against an ML system. Verify the fielded pipeline's definition, schedule, trigger conditions, data-source and feature-store bindings, and promotion targets against the approved, signed version of record at every cycle start and on a fixed cadence between cycles, and treat any difference no change request accounts for as an unauthorized change that suspends the next cycle. What is checked here is the instruction itself, not the components it executes on.

**NIST Control Mapping:**

- **SI-7(1) (partial):** claimed partial for the recurring integrity check of the retraining pipeline's configuration against its version of record, a further disjoint surface alongside the host file and registry surface Endpoint File Integrity Monitoring holds, the dataset content Data Poisoning Prevention and Detection checks, the training environment hash Reproducibility Controls verifies at run start, the retraining corpus Retraining Data Integrity Checks screens, and the retrieval corpus RAG and Vector Store Security watches. The distinction from Continuous Training's Automated Retraining Pipeline Security Assessments and Patching is the one that outcome records from its side and is preserved here: known flaws in the components the definition runs on are its subject, and unauthorized change to the definition is this one's.
- **CM-6(2) (partial):** claimed partial for the response to an unauthorized difference, the alert and the suspension of the next cycle, a third slice split by subject alongside Configuration Policy Orchestration's device drift response and Hyperparameter Change Alerting's response to a deviated run configuration.
- **Declined:** CM-14 and SA-10 are deliberately not reopened: Signed/Verified Pipeline Definitions holds both for signing a pipeline definition as it is merged and verifying that signature before the orchestrator executes it, and this outcome adds neither a signature nor a second execution-time check, comparing instead the whole fielded configuration surface, including the schedule, the trigger conditions, and the store and registry bindings that never appear in the definition file, against that same version of record on a cadence that does not depend on a cycle being launched. CM-3(1) and CM-3(4) are likewise not reopened, Privileged Config Change Alerting holding the training platform's control-plane surface, its rule set covering role bindings, service-account grants, store and registry policies, admission rules, and gate thresholds rather than the retraining pipeline's own definition.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five follow the pipeline-stage basis Automated Retraining Pipeline Security Assessments and Patching cites rather than the serving-stage basis this capability's other outcomes use, since a retraining cycle runs on the program's training infrastructure regardless of where the model it feeds is fielded.

**Affected Components:**

- **Compute:** the training infrastructure the retraining cycle executes on, whose schedule and trigger state hold part of the configuration surface being compared.
- **Self-Hosted Model:** the model versions the pipeline produces, every one of which inherits whatever the definition was changed to say.
- **Fine-Tuned Model:** added because a retraining pipeline by definition operates on an already-fielded model receiving further training, which excludes a base or pretrained checkpoint that has had no additional training applied by the program.
- **CI/CD Pipeline:** the retraining pipeline definition itself, which is the instruction this outcome verifies against its signed version of record.
- **Artifact/Model Registry:** the promotion target the definition publishes to, a binding fully sufficient on its own to change where the next model lands.

**Security Impact:** High because an altered retraining pipeline compromises every model version produced after it with no bounded blast radius, and because nothing downstream is positioned to notice, the certification gate measuring the candidate the pipeline produced rather than the pipeline that produced it.

#### AI-9.3.1: Retraining Pipeline Configuration Integrity Check

**Description:** Compare the fielded retraining pipeline's definition, schedule, trigger conditions, data-source and feature-store bindings, and promotion targets against the signed version of record at the start of every cycle and on a fixed cadence between cycles.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) (partial) mapping. Enumerating the surface is most of the work and is where the check is usually left incomplete, because the definition file is the obvious part and the schedule, the trigger predicate, the dataset or feature-view the pipeline resolves at run time, and the registry channel it publishes to are each held in the platform's own state and each fully sufficient on their own to change what the next model learns or where it lands.

Checking between cycles and not only at cycle start is the point of the cadence, since a pipeline retraining monthly gives an adversary a month of undetected residence if the only check runs when it fires. The comparison resolves bindings rather than reading their names, as a data-source reference left textually identical while the object it points at was repointed is the change this check exists to catch and the one a textual diff reports as clean.

#### AI-9.3.2: Unauthorized Retraining Pipeline Change Detection

**Description:** Alert on every difference the integrity check reports that no approved change request accounts for, name the identity and interface that produced it, and suspend the next retraining cycle until the difference has been dispositioned.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(2) (partial) mapping. Suspending the next cycle rather than halting a running one is the proportionate response for this surface, because a retraining run costs real money and hours to reach its current state while the cost of not starting the next one is a delay, and a control that destroys work in progress is a control someone will disable.

The interface the change arrived through is worth recording next to the identity, since a difference introduced through the platform console and one introduced by a deploying service account carry the same evidence and entirely different explanations. Console edits made to unstick a failing cycle are the ordinary source of these findings rather than the exotic case, which makes the alert volume a measurement of how far the reviewed path has been routed around, on the reading Unauthorized Pipeline Modification Detection recorded for the build-side equivalent.

### AI-9.4: Production Abuse Monitoring

**Description:** The serving layer already detects extraction campaigns, enforces its consumption ceilings, screens content, and rejects malformed input, and each of those controls sees only its own signal about its own caller, which is not what someone deciding whether the program is under attack needs to look at. Correlate the abuse findings those controls emit into one production view keyed to the calling principal rather than to the detector that fired, and alert the security organization on the aggregate patterns no single detector's own threshold reaches. Nothing is re-detected here and no incident is worked here: what this outcome adds is the picture and the handoff.

**NIST Control Mapping:**

- **SI-4(12) (partial):** claimed partial for the automated alert raised to the security organization when the correlated activity crosses the program's escalation criteria, scoped to the ML serving surface, and it is the enhancement Model Drift Detection and Alerting declined precisely so it would land here; the program-wide alerting slice this outcome reserved for the Operate pillar is now held by that pillar's SIEM Capabilities, which records the reservation from its side.
- **SI-4(16) (partial):** claimed partial for correlating the information the serving layer's monitoring mechanisms produce, scoped to the ML serving surface rather than to the program's monitoring estate as a whole; it is the first of the enhancement's two slices, the second being the Operate pillar's Correlated Threat Detection and Analytics, which correlates across the endpoint, network, identity, cloud, data-service, and OT surfaces and names this outcome from its own side. Both claims are partial on subject rather than on mechanism, and each is tracked together with its Operate-pillar counterpart before the enhancement is treated as satisfied across the program's monitoring estate.
- **Declined:** no SI-4 base claim is taken, because this outcome performs no monitoring of its own and claiming the base would double-count surfaces its inputs already hold, which is the position Unified Vulnerability Dashboard took toward RA-5 for the same reason. SI-4(7) is not reopened, Extraction Abuse Monitoring holding the automated throttle at the inference gateway, and this outcome triggering no enforcement at all. AU-6 and AU-6(3) are deliberately not claimed, on the reservation Extended Detection and Response (XDR) recorded, that program-wide audit-record correlation is the Operate pillar's SIEM territory. The IR family is the deferral worth stating plainly, in the same terms Certification to Field's Risk Acceptance and Approval Log and Deployment Risk Threshold Evaluation used for the authorization concerns adjacent to them: an escalated abuse finding becomes an incident when the security organization declares it one, and IR-4, IR-5, and IR-6 belong to the Operate pillar's Response domain, which owns handling, tracking, and reporting; what legitimately belongs to this Protect-pillar outcome is the correlation that makes a campaign visible and the trigger that hands it over, and building a second response process here would produce a program with two.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** the serving-stage basis set out under Model Drift Detection and Alerting applies, the findings correlated here being emitted by controls that only run once a model is answering requests.
- **Air-Gapped/Isolated:** included on that same basis, with the correlation maintained inside the boundary and its escalations routed to whatever security organization operates there.

**Affected Components:**

- **Application/API, AI Interface/Inference Endpoint:** the serving surface whose extraction detector, quota enforcement, content filter, and input validation emit the findings this outcome ingests.
- **Application and Service Account Identity:** the calling principal the correlation store is keyed to, since the pattern this outcome exists to surface is visible only when findings are grouped by caller rather than by detector.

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

**Supplemental Guidance:** This activity carries the outcome's SI-4(16) (partial) mapping. Keying to the principal rather than to the detector is the whole design, because the caller who sits at eighty percent of the quota, trips the content filter occasionally, and scores just under the extraction threshold is invisible in all three consoles and obvious in one row.

Correlation continues up to the owning organization rather than stopping at the credential, on the point Abusive Client Detection and Blocking recorded, since a campaign distributed across several issued identities is the normal shape of a competent one. Findings are ingested with the detector's own verdict attached and are not re-scored here, as a second opinion computed from a summary of the first is a disagreement the program will eventually have to adjudicate with no additional evidence to do it with.

#### AI-9.4.2: Abuse Finding Escalation and Response Workflow

**Description:** Define the aggregate patterns and severities that escalate to the security organization, alert on them from the correlation store, and hand each escalated finding to the program's incident process with the serving-layer evidence attached.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(12) (partial) mapping and is not tagged Automate, because the alert itself is emitted by the correlation store its sibling builds while what this activity contributes is the criteria, the routing, and the handoff, none of which a tool decides; this follows Alert Routing and Review Workflow, which carries an automated-notification enhancement on the same footing.

The handoff is the deliverable and the evidence is what makes it one, since an escalation naming a principal and a pattern with none of the query history, filter hits, and quota events behind it arrives at the security organization as a request to start the investigation over. Escalation criteria are written in advance and recorded with the program's other documented thresholds, because a finding that escalates when someone feels strongly about it escalates according to who is on shift. The response the escalation triggers is the Operate pillar's and is deliberately not defined here, which is also why this activity ends at the handoff rather than at a disposition.

### AI-9.5: Canary Prompt Testing

**Description:** Every other control in this capability reads real traffic and can therefore only report on what real traffic happened to exercise, which leaves the program no way to ask the fielded model a question whose answer it already knows. Run a versioned suite of fixed canary inputs against the production serving endpoint on a recurring cadence, compare each response against the behavior recorded for it, and alert and trigger rollback when the comparison fails. A model silently swapped for another version, a guardrail switched off during an outage and never restored, and a system prompt edited in place all present identically to a monitor watching only production requests, and all three fail a canary on the next run.

**NIST Control Mapping:**

- **SI-6 (partial):** the framework's first citation of the control, which fits this outcome element for element: the verification of correct operation of security-relevant functions, the performance of that verification on a defined periodic basis, and the alert and system response when an anomaly is discovered are the three things a canary suite with a rollback trigger does. It is partial because what is verified is the ML serving path's guardrail and behavioral functions rather than the program's security functions generally, and a program whose tailored baseline carries SI-6 across its full estate satisfies it here for the model serving portion only, with that residual recorded under the Control Mapping Methodology's gap identification step. The structural precedent in this domain is Model Serving's Filter Bypass/Evasion Testing, a recurring synthetic check against a live guardrail, and the difference is why this one is an outcome rather than an activity: that activity tests whether the filter its own sibling installed still holds, while this outcome asks whether the fielded system as a whole still behaves the way it was certified to, which no single mechanism's owner is positioned to answer.
- **Declined:** neither enhancement is cited: SI-6(2) addresses automated management of distributed function testing across a system of systems, which is not what a single suite against a single endpoint is, and SI-6(3) addresses reporting verification results to personnel, which describes less of this outcome than the base control's own alert-and-respond element already does, since the primary consumer of a failure here is the rollback mechanism rather than a reader. SI-4 is not claimed, every SI-4 slice in this pillar resting on observation of real traffic and this outcome injecting its own, and CA-8 and SA-11 are not claimed either, on the allocation Content Filtering recorded, the framework's penetration-testing and developer-testing claims belonging to the Application domain and the pre-deployment ML validation capability. CP-10(4) and CP-12 are not reopened for the rollback, which is the mechanism Model Serving's Rollback/Kill-Switch Mechanism built and Certification to Field's readiness check exercised, invoked here rather than rebuilt.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the serving-stage basis set out under Model Drift Detection and Alerting applies, the suite being run against a production endpoint that is already answering requests.
- **Cyber-Physical System (OT/ICS):** included on that same basis, with the canary expressed as a fixture input of known label rather than as a prompt.
- **Air-Gapped/Isolated:** included on that same basis, needing the suite and its expected results maintained inside the boundary, which makes the corpus a transfer item rather than a fetched resource.

**Affected Components:**

- **AI Interface/Inference Endpoint:** the production serving endpoint the canary suite is executed against and whose guardrail and behavioral functions the comparison verifies.
- **Application/API:** the request path the canaries are sent through, since going around it would verify the weights and none of the scaffolding most likely to have changed.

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

**Supplemental Guidance:** This activity carries the outcome's SI-6 (partial) mapping. Going through the production request path rather than invoking the model directly is what makes the result meaningful, because most of what can silently break lives in the scaffolding around the weights, the system prompt, the retrieval configuration, the filter chain, and the routing that decides which version answers, and a canary that bypasses all of it verifies the one component least likely to have changed.

The suite covers three classes deliberately: known-answer functional inputs that detect a swapped or degraded model, inputs that must be refused to detect a disabled guardrail, and inputs carrying a recognizable marker to detect a changed retrieval corpus. Canary traffic is tagged so it is excluded from the drift monitors and the retraining corpus, since a recurring fixed input stream is itself a distributional artifact, and the suite is held with the same access restriction as the guardrail configuration, as a caller who can identify the canaries can arrange to answer them correctly.

#### AI-9.5.2: Canary Test Failure Alerting and Rollback Trigger

**Description:** Define which canary failures raise an alert and which trip the rollback or kill switch, and wire those conditions directly to the mechanism Model Serving built rather than to a notification somebody has to answer.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alert-and-respond element of the outcome's SI-6 (partial) mapping. A generative model is stochastic, so a single failed canary is a sampling outcome rather than a finding, and the trigger condition is expressed as consecutive or repeated failure of the same canary; expectations are written as behavioral properties, a refusal, a format, an absence of a marker, rather than as exact response text, or the suite fails on ordinary variation and is switched off within a month.

The failure classes divide cleanly by response: a refusal canary that now answers is a guardrail failure and trips the rollback, while a functional canary whose accuracy has slipped is a drift signal and routes to the retraining path instead, and a trigger that treats the two alike will roll back a healthy model for aging gracefully. Reaching the rollback and kill switch from an automated trigger is a design decision to settle when that mechanism is built, since a kill switch wired only to a human operator's console cannot be invoked by this activity at all.

### AI-9.6: Trusted Model Registry Source Validation

**Description:** Every gate this domain installs stands between a candidate model and the registry channel that serves it, and all of them are bypassed the moment a serving host loads weights from somewhere else. Resolve the registry and artifact digest behind every model a serving platform has loaded against the program's approved model registries on an ongoing basis, and alert when a model resolves to a source outside that list or to no recorded source at all. A hand-copied checkpoint, a public hub download pulled during a debugging session, and a fine-tune promoted straight out of a notebook are all fully functional models that passed no certification whatever.

**NIST Control Mapping:**

- **SR-4 (partial):** claimed partial for the monitoring verb the base control names alongside documenting and maintaining provenance, applied to the model artifact a serving platform has actually loaded, and it is the ML-artifact-class counterpart of the slice the Application domain's Trusted Registry ConMon Report holds for container images, split by artifact class on the same division Model Registration and Inventory Logging drew against Application Registration and Inventory Logging; the two are tracked together. It does not reopen this domain's other SR-4 slices, Model Provenance and Integrity Verification recording where an externally sourced base model came from and AI-BOM Generation recording what a trained artifact is composed of, both of which describe an artifact at the moment it is produced or admitted while this outcome checks that the thing actually serving still has the provenance recorded for it.
- **CM-8(3) (partial):** claimed partial for the automated detection of an unauthorized component, taking the half Model Registration and Inventory Logging expressly reserved for this capability, and it is a fourth subject-split slice alongside the active discovery Asset Inventory and Discovery performs, the passive fingerprinting its OT sibling performs, and the deployed application versions Deployment Inventory Report compares: a model loaded from an unapproved source onto a fully inventoried, fully compliant, fully patched host is invisible to all three.
- **Declined:** CM-8(2) is not taken here, belonging with the sibling Model Registry Hygiene Report, and CM-8 and CM-8(1) are not reopened, the certification gate's registration holding both. CM-14 is deliberately not claimed, on the reasoning Trusted Registry ConMon Report recorded from its side and which holds more sharply for models: a checkpoint pulled from a public hub that happens to carry a valid signature from its publisher is still exactly the finding this outcome exists to raise, because the question is whose registry it came from rather than whether anyone signed it, and the signature verification itself is Training Artifact Signing's and Offline/Air-Gapped Model Integrity Verification's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** the serving-stage basis set out under Model Drift Detection and Alerting applies, the check reading what a serving platform has loaded rather than anything the pipeline declares.
- **Air-Gapped/Isolated:** retained because the approved registry inside an enclave is a mirror to which the same check applies, with the added failure mode of a checkpoint hand-carried across the transfer boundary and loaded directly, which is precisely the bypass this outcome is placed to catch.

**Affected Components:**

- **Self-Hosted Model:** the loaded model version whose registry host and artifact digest are resolved against the approved list.
- **Artifact/Model Registry:** the approved registries a resolved source is measured against, and the entries a legitimately loaded model has to trace back to.
- **Compute:** the serving hosts and namespaces where the loaded artifact actually resides, which is where resolution has to reach rather than stopping at the deployment manifest.

**Security Impact:** High because a model loaded outside the approved registry has bypassed artifact scanning, signing, validation, and the entire certification capability in one step without failing any of them.

#### AI-9.6.1: Model Registry Source Validation

**Description:** Resolve the registry host and artifact digest behind every model version a serving platform has loaded against the program's list of approved model registries on an ongoing basis, and record each result against the deployment it describes.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. Resolution is by digest rather than by model name and version label, since those are mutable strings a serving configuration can be made to carry while the bytes loaded came from elsewhere, and the digest is the only field that ties a running model back to a registry entry the program can account for.

The check reaches the artifact the process actually loaded rather than the reference in the deployment manifest, which is the harder half on managed serving platforms and the half that matters, because a manifest naming the approved registry and a mount overriding the weights path is a configuration that passes every declarative check. Mirrors, pull-through caches, and vendor-hosted model endpoints each need an explicit decision recorded in the approved list rather than a habit, and where the platform supports admission control on model source the enforcement belongs there with this check standing as the assurance that the enforcement is switched on across every namespace.

#### AI-9.6.2: Non-Trusted Model Source Usage Detection and Alerting

**Description:** Alert the security organization whenever a loaded model resolves to a source outside the approved list or to no recorded source at all, identifying the artifact digest, the serving host or namespace, and the identity that deployed it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(3) (partial) mapping. An unresolvable source is the more common finding and the worse one, because a model whose provenance the program cannot reconstruct at all is not a policy exception to be added to a list, it is an artifact of unknown origin serving production traffic.

The deploying identity determines what happens next on the same reading Non-Trusted Registry Usage Detection and Alerting recorded, a build service account naming a broken promotion path and a person with production access naming something else, and the alert routes into the security organization's handling rather than into an engineering queue, since the model has already bypassed every control the program relies on. Suppressing a repeat alert is a request to add that source to the approved list, decided and recorded there rather than in the alerting rule.

### AI-9.7: Model Registry Hygiene Report

**Description:** Model registries fill faster than container registries do, since a retraining cadence produces a new deployable version whether or not anyone asked for one, and every superseded checkpoint stays loadable indefinitely. Identify the model versions no deployment, rollback target, or open evaluation references and that have passed the program's retention window, remove them together with the signatures, AI-BOMs, and evaluation artifacts bound to them, and report standing conformance against the retention rules. The rollback depth the kill-switch mechanism depends on is a minimum the cleanup has to respect, because the version an operator reverts to is the oldest thing an age-based rule reaches for first.

**NIST Control Mapping:**

- **CM-8(2) (partial):** claimed partial for the automated maintenance of the model inventory's currency and accuracy, taking the half Model Registration and Inventory Logging expressly reserved for this capability: that outcome writes a record at the certification gate and nothing there retires one, so a registry accumulating versions nothing references leaves an inventory that is complete and steadily less accurate about what the program actually holds. It is a third slice alongside the observed runtime state Deployment Inventory Report collects for application releases and the device and platform estate Asset Inventory and Discovery covers through its Asset Discovery activity, split by artifact class rather than by mechanism, and the split from the sibling Trusted Model Registry Source Validation is that the sibling holds CM-8(3) for the unauthorized-component half while this outcome holds the currency half, which is the division Model Registration and Inventory Logging anticipated.
- **CM-2(3) (partial), SI-12 (partial):** both claimed partial as the model-artifact counterparts of the two slices the Application domain's Registry Hygiene Report holds for build artifacts, split by artifact class on the same basis and tracked together with it: CM-2(3) for retaining a defined number of prior deployable model versions to support rollback, and SI-12 for managing, retaining, and removing the registry's stored content in accordance with the program's retention requirements. That pairwise relationship is not the whole of either control. CM-2(3) is held additionally by Device and Infrastructure's Vulnerability and Patch Management for the prior known-good images and configuration versions a patch backout needs and by the Operate pillar's OT/Legacy Configuration and Engineering Backup for archived controller logic and firmware versions, and SI-12 additionally by the Manage pillar's Compliance Evidence Collection and Retention for the program's compliance and assessment evidence and by the Data domain's Data Management Plan (DMP) for the retention and disposition of the program's data holdings. The Application outcome already names this slice from its own side, so the division between the two registries is mutually acknowledged rather than asserted here, and Inference-Time PII Handling anticipated the same arrangement when it distinguished its SI-12(1) inference-log claim from the SI-12 base slice held here.
- **Declined:** SI-12(3) and MP-6 are not cited, for the reason that outcome recorded, sanitization to the point that recovery is infeasible being the Data domain's subject while removal here is ordinary lifecycle deletion.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS):** the serving-stage basis set out under Model Drift Detection and Alerting applies, since the reachability half of the check reads which model versions are actually serving.
- **Air-Gapped/Isolated:** included on that same basis, needing the reachability computed inside the boundary rather than against a record maintained outside it.

**Affected Components:**

- **Self-Hosted Model:** the stored model versions the reachability and retention rules are evaluated against, including the ones an operator's rollback depth has to keep reachable.
- **Artifact/Model Registry:** the registry whose contents are reported against the retention rules and from which a stale version is removed together with the signatures, AI-BOMs, and evaluation artifacts bound to it.

**Security Impact:** Low on the same reasoning, a model version left in the registry not being thereby fielded, with the certification gate and the source validation standing between the two; it is not negligible either, since an orphaned checkpoint carries whatever training data it memorized and whatever unpatched serialization format it was written in for as long as it is retained, and nothing scans what nothing references.

#### AI-9.7.1: Stale/Orphaned Model Version Detection and Cleanup

**Description:** Identify the model versions that no serving deployment, rollback target, or open evaluation references and that have passed the retention window, and delete them on a scheduled basis together with the signatures, AI-BOMs, and evaluation artifacts bound to them.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-8(2) (partial) mapping and the disposal half of its SI-12 (partial) mapping. The check is reference-based before it is age-based, and reachability is computed from what the serving platforms report they have loaded rather than from what the promotion pipeline believes it deployed, since a version still answering somewhere the pipeline has forgotten is the only case where the two answers differ and the only one that matters.

Deleting the artifact does not delete its lineage: the inventory and lineage records that name a removed version are marked rather than dropped, because a training run, an incident timeline, or a contaminated-corpus query that resolves to nothing reads as an absence of history rather than as a deliberate deletion. A model version and the signature, AI-BOM, evaluation report, and model card bound to it are removed as a set, as an attestation whose subject no longer exists is a dangling record somebody will eventually read as evidence.

#### AI-9.7.2: Registry Retention Policy Compliance Reporting

**Description:** Report model registry contents against the program's documented retention rules, showing which model families exceed their window, which have fallen below the minimum rollback depth, and what was removed in the period.

**Control Type:** Documentation

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(3) (partial) mapping, the rollback-depth column being what the enhancement is actually about. The minimum depth is set from the rollback and kill-switch expectations the certification gate signs off on rather than chosen as a registry setting, since the number that matters is how many certified versions back an operator can reach under pressure and it is a program commitment rather than a storage preference.

Retention windows for models are decided per model family rather than globally, because a monthly retrained recommender and an annually revalidated model driving a physical process have nothing in common in how far back a useful version lies. Reporting removals alongside remaining contents is what makes the report a control, as the failure mode of this outcome is deleting something still depended on and it is silent unless the report names it.

### AI-9.8: Model Decommissioning and Disposal

**Description:** A model retired without a closing event leaves its weights loadable, its embeddings queryable, and its service credentials live long after anyone is accountable for them, and the risk that record carries does not end when traffic to the model stops. Define the disposal method required for each asset class a fielded model accumulates by the classification it carries, maintain a per-model inventory of exactly which assets a decommission event has to reach, execute that inventory against the sanitization and teardown mechanisms the program already fields, coordinate the equivalent action with a vendor for a model the program does not itself host, and close the event with a verified, signed completion record rather than a registry entry nobody updates.

**NIST Control Mapping:**

- **SR-12 (partial):** claimed partial as a third slice of the control, disjoint by artifact class from the two already held: the Manage pillar's Hardware and Firmware Provenance Verification holds the physical hardware and firmware component slice through its Component Disposal and Sanitization Verification activity, whose own guidance excludes AI/ML System from its Affected Components as an artifact class with no physical article to inspect, which is the exclusion this outcome fills. What this outcome adds under SR-12 is the disposal decision at the level of a whole retired model, the inventory of every asset class the decision reaches, and the verification that closes it, joining the framework's established pattern of splitting one control by artifact class the way SR-4 is already split eight ways across software, container, build, registry, model, AI-BOM, and dataset artifacts in the Application, Artificial Intelligence, and Data domains. The vendor-hosted case is the ground none of the mechanisms this outcome orchestrates reaches: a third-party API model's weights are never in the program's custody to sanitize, and what this outcome defines instead is the contractual notification, the vendor's own confirmation of deletion, and the retention of that confirmation as the program's evidence of disposition, which is a supply-chain coordination obligation SR-12 contemplates and no sanitization-mechanism claim in this framework performs.
- **Declined:** SI-12(3) and MP-6 are not claimed, the Data domain's Media Sanitization and Destruction Procedures holding both for the physical-media and reuse-generally sanitization technique itself, applied here as the mechanism this outcome invokes rather than a second one it fields. That division is also what makes this outcome deliberately distinct from the sibling Model Registry Hygiene Report: that outcome runs on a schedule against every model version nobody has explicitly asked to keep, deleting what a reachability check and a retention window agree is stale, and its own guidance declines SI-12(3) and MP-6 as the Data domain's subject; this outcome runs on a decommission decision a model owner makes deliberately about a specific registered model, reaches every asset class the model accumulated rather than the registry artifact alone, and is where that declined sanitization work is actually invoked. A model retired through this outcome is removed from the registry through the same mechanism Stale/Orphaned Model Version Detection and Cleanup already performs, rather than a second deletion path being built here.

**Deployment Type:**

- **Cloud:** a model is decommissioned wherever it was fielded, and the vendor-hosted case drives Cloud's inclusion, since a third-party API model is retired by contractual coordination rather than by any teardown the program performs itself.
- **On-Premises, Hybrid:** included on that same decommissioned-wherever-fielded basis, the program holding custody of the weights, media, and serving infrastructure directly.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** included on the same basis the Artificial Intelligence domain's Rollback/Kill-Switch Mechanism records for a fielded model's reach into those environments, and covering the edge or embedded device whose disposal the Manage pillar's hardware outcome would otherwise reach for the physical article alone.

**Affected Components:**

- **AI/ML System:** the retired model as a whole, which is the artifact class the Manage pillar's hardware disposal activity excludes and the level at which this outcome's disposal decision, asset inventory, and completion record are all written.
- **Vector Store/Embedding Index:** the embedding stores a fielded model accumulated, which stay queryable after traffic to the model stops unless the decommission event reaches them.
- **Artifact/Model Registry:** the registry entry the completion record moves to a decommissioned status, and the artifact removed through the cleanup path the sibling hygiene outcome already fields.

**Security Impact:** High rather than the Low rating Model Registry Hygiene Report carries, because what this outcome disposes of is the asset itself rather than a pointer to it still standing behind a certification gate, and a decommissioned model's weights, embeddings, and credentials left intact are indistinguishable from a fielded model's to whoever eventually finds them.

#### AI-9.8.1: Model Disposal Policy and Vendor Coordination Requirements

**Description:** Define the disposal or destruction method required for each asset class a fielded model accumulates, weights, training data, embeddings, inference logs, cryptographic keys, and SBOM records among them, by the classification it carries, define for a vendor-hosted or third-party API model the contractual notification, deletion confirmation, and evidence-retention requirements the program holds its providers to, and document the policy in the AISP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the disposal-decision element of the outcome's SR-12 (partial) mapping. The method-by-classification structure mirrors the Data domain's Media Sanitization and Destruction Procedures rather than inventing a parallel scheme, since a model's weights are ordinarily held on the same media classes that outcome already governs.

The vendor coordination requirement is written against the Manage pillar's Third-Party and Supply Chain Governance capability's Contract Security Requirements rather than as a new contracting mechanism, naming deletion confirmation and evidence retention as terms that capability's contracting activity carries into the agreement rather than a clause this policy negotiates on its own.

#### AI-9.8.2: Per-Model Disposal Asset Inventory

**Description:** Maintain, as a field on each model's record in the authoritative inventory, the specific weights, dataset versions, embedding stores, credentials, log locations, and SBOM references a decommission event for that model would have to reach, and review the field at the model's annual registry review.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity extends the record the Artificial Intelligence domain's Model Registration and Inventory Logging writes at the certification gate rather than standing up a second inventory, adding the disposal-relevant asset list to the ownership, criticality, and classification fields that outcome already attaches; it carries no independent citation, the underlying CM-8 (partial) inventory obligation remaining that outcome's.

A model whose disposal inventory was never populated is discovered incomplete at exactly the moment completeness matters most, during the decommission event itself, which is why the field is reviewed on the same annual cadence as the rest of the record rather than assembled retroactively.

#### AI-9.8.3: Model Decommissioning Execution and Verified Completion Record

**Description:** Execute the disposal inventory against the program's sanitization, key-destruction, and resource-teardown mechanisms for a self-hosted model, or obtain and retain the vendor's deletion confirmation for a vendor-hosted model, verify by storage scan and key-management review that no asset the inventory named survives, and produce a completion record signed by the model owner and the ISSO that updates the registry entry to a decommissioned status.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the verification and closure element of the outcome's SR-12 (partial) mapping, and it is where the mechanisms the outcome's own guidance names are actually invoked: Media Sanitization and Destruction Procedures against the weights and media, Resource Decommissioning Governance against the serving infrastructure, and Key Lifecycle Automation and Secrets and Credentials Protection against the model's keys and service credentials, each triggered against the specific assets the sibling Per-Model Disposal Asset Inventory activity named rather than a general sweep.

Verification by scan rather than by a checklist marked complete is the same discipline Media Sanitization and Destruction Procedures already requires of a sanitization action, applied here at the model level: a residual checkpoint in an unindexed bucket or a service credential still active in the identity platform is what the scan and the key-management review each exist to catch.

The signed completion record is this outcome's evidentiary artifact, and the registry status change is what the sibling Model Registry Hygiene Report's reachability check then reads to confirm no deployment still references a version its own record shows decommissioned.

## AI-10: AI/ML Security Planning

AI/ML Security Planning consolidates the secure-development determinations produced across the domain's other capabilities (Scoping, Requirements, and Design; Development and Continuous Integration; Certification to Field; and Operations and Continuous Monitoring) into a single governing document rather than leaving each capability's standards, criteria, and policy scattered across separate outcomes. It exists because the ML-specific threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse/abuse scenarios, training-infrastructure hardening baseline, certification risk-scoring model, and disposal policy are all secure-development decisions in substance, even though they are made by different capabilities across the model lifecycle; the AI/ML Security Plan (AISP) is where they become one referenceable, AO-facing artifact. Unlike the Identity domain's Account Management Plan, this capability does not need its own compliance-verification outcome: Certification to Field's Model Card, Consolidated Validation Report, and Risk Acceptance and Approval Log already check each candidate model against what the AISP documents before it is certified, so a duplicate verification function here would only re-cover ground those outcomes already own.

### AI-10.1: AI/ML Security Plan (AISP)

**Description:** The AI/ML Security Plan (AISP) is the governing secure-development plan-type deliverable for the Artificial Intelligence domain. Scoping, Requirements, and Design; Development and Continuous Integration; Certification to Field; and Operations and Continuous Monitoring each hand their standards, criteria, and policy determinations to this single authoritative document rather than leaving them scattered across their own outcomes: Approved AI Component Catalog, Robustness Acceptance Criteria and Testing Scope Definition, AI-Specific Threat Taxonomy Adoption, and OT-Adjacent AI Prohibited Use Case Policy from the first; Misconfiguration Policy Baseline and Gating and Misuse/Abuse Case Scenario Definition from the second; Risk Scoring Model Definition and Approved Optimization Technique Catalog from the third; and Model Disposal Policy and Vendor Coordination Requirements from the fourth. It is the concrete artifact that operationalizes the program's secure AI/ML development process, giving the scoping, engineering, certification, and operations activities built around it one referenceable source.

**NIST Control Mapping:**

- **SA-15 (partial):** claimed for the control's periodic-review clause, requiring the documented development process, standards, and tools be reviewed on a defined frequency to determine whether they still satisfy the program's security requirements. This is a genuinely open dimension: AI-Specific Threat Taxonomy Adoption, Approved AI Component Catalog, and Reproducibility Validation each already hold their own SA-15 (partial), for the taxonomy, catalog, and recording-standard dimensions of their own individual determination respectively; Robustness Acceptance Criteria and Testing Scope Definition holds the more specific SA-15(1) (partial) for its testing-scope dimension; and Approved Optimization Technique Catalog holds a further SA-15 (partial) slice for the optimization-technique dimension. None of them reviews the complete documented process as one package on a fixed cadence, which is what only becomes possible once those determinations are consolidated into a single document here. The claim is disjoint by clause from all of them, and disjoint by population from the Application domain's own equivalent claim under its Application Security Plan (ASP), which reviews the conventional-software development process rather than the AI/ML one; both are tracked jointly. SA-15's other clauses are not reopened, AISP Development and Authoring and AISP Review and Approval carrying no independent mapping of their own.
- **Declined:** CM-9 is not claimed: its subject is a configuration management plan, held in full by the Device and Infrastructure domain's Configuration Management Plan (CMP). PL-2 is not claimed: its subject is the System Security Plan, held by the Governance domain's System Security Plan (SSP) outcome, and this plan documents the program's AI/ML development process rather than any one system's control implementation. SA-3 is not reopened here: its risk-management-integration and roles-and-responsibilities dimensions are held partial by the sibling AI Use Case Intake and Onboarding, and the remaining lifecycle stages it names are carried individually by this domain's later capabilities rather than by this plan, which compiles their standards rather than performing the lifecycle stages itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the AISP is a governing document authored, approved, and periodically revised for the program as a whole, so it is produced wherever the program develops or fields AI/ML systems, ahead of and independent of where a given model is hosted.

**Affected Components:**

- **AI/ML System:** the model estate whose secure-development standards, criteria, and policy the plan consolidates.

**Security Impact:** Moderate

#### AI-10.1.1: AISP Development and Authoring

**Description:** Author the AI/ML Security Plan, consolidating the ML-specific threat taxonomy, robustness testing scope, approved-component and approved-optimization criteria, misuse/abuse scenarios, training-infrastructure hardening baseline, certification risk-scoring model, and disposal policy produced across the domain's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the determinations produced across Scoping, Requirements, and Design; Development and Continuous Integration; Certification to Field; and Operations and Continuous Monitoring are captured, including AI-Specific Threat Taxonomy Adoption, Approved AI Component Catalog, Misconfiguration Policy Baseline and Gating, and Risk Scoring Model Definition among others; it is authored once those determinations exist and depends on them rather than defining them from scratch. It carries no independent NIST Control Mapping claim of its own, the outcome's SA-15 (partial) periodic-review claim resting on AISP Periodic Review and Revision instead. Its One-Time issuance is thereafter kept current by AISP Periodic Review and Revision.

#### AI-10.1.2: AISP Review and Approval

**Description:** Route the drafted AISP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent NIST Control Mapping claim beyond the outcome's. Approval matters here for the same reason it does for the sibling Application domain's Application Security Plan: an approved AISP describes the program's approved-component criteria, robustness thresholds, and disposal policy in one place, and is therefore a document whose distribution and modification rights are worth fixing deliberately at approval rather than left implicit.

#### AI-10.1.3: AISP Periodic Review and Revision

**Description:** Review the AISP on a defined cadence and revise it to reflect changes in the program's ML threat landscape, approved-component and approved-optimization criteria, robustness testing scope, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-15 (partial) periodic-review claim: reviewing the complete documented development process, standards, and tools as one package on a fixed cadence is what consolidating them into a single plan makes possible, a review no individual originating outcome performs on its own determination alone. It supersedes the One-Time issuance produced by AISP Development and Authoring, keeping the plan current as the determinations it consolidates across the domain's capabilities change over time.

