# Full Stack Security Design Framework (FSSDF)

## 1. Overview

### 1.1 Purpose

The Full Stack Security Design Framework (FSSDF) is a security design framework for DoW programs that fall under the Joint Special Access Program Implementation Guide (JSIG). It addresses a recurring gap in the security engineering lifecycle: the distance between what a program is required to do, as established by JSIG, and how that requirement becomes a buildable security architecture. The JSIG tells a program which outcomes it must achieve and which evidence it must produce to demonstrate an acceptable security posture. However, it does not tell a SETA ISSE how to architect a zero trust identity platform, how to structure a machine learning training pipeline so that it resists data poisoning, or how to phase a supply chain risk management capability into an issue tracker. That translation, from tailored requirement to implementable architecture, is the SETA ISSE's work, and the FSSDF is the instrument for it.

The choice of the word framework carries weight. A guide is advisory. It offers suggestions a team may or may not adopt, and its looseness means two programs following the same guide can produce meaningfully different architectures. A framework implies structure and standards: a fixed hierarchy, a consistent vocabulary, and a set of conventions that hold across every pillar and category. Two SETA ISSEs tailoring the FSSDF for two different programs will produce architectures of recognizably the same shape, even when the underlying technology stacks differ. That property matters most in DoW programs, where security architecture decisions are inherited, audited, transferred between contractors, and re-assessed across a program's lifetime. A guide's informality does not survive that kind of scrutiny; a framework's structure does. The FSSDF performs the interpretive work of turning a control-centric requirement set into an architecture once, centrally, so that each program inheriting the same underlying requirements does not repeat it.

### 1.2 Scope

This document is scoped by **content** rather than by audience. A framework scoped by audience, written for a named program or a particular class of program, inherits an expiration date. When its named audience changes, its authority becomes unclear, and someone must decide whether it still applies. A framework scoped by content, organized around the kind of security architecture problem being solved and independent of who solves it, remains applicable as long as that problem exists. The FSSDF establishes its audience in its purpose statement, the SETA ISSE tailoring requirements into a design, rather than in its title. The name and acronym therefore stay stable and reusable across programs instead of being tied to any one of them.

For the same reason, the FSSDF names no specific tools, vendors, or products. The outline is written in vendor-agnostic language throughout. A control is described by what it does, such as "secrets vault access policy configuration," not by the commercial product that happens to implement it. Tool and product selection is a downstream concern, handled in the Security Implementation Plan, therefore the FSSDF does not need rewriting when a program changes cloud providers, swaps a SIEM vendor, or migrates its secrets management platform.

Two boundaries define what the FSSDF is not. First, it is **not** the JSIG requirements traceability artifact. Each FSSDF leaf item does record which NIST SP 800-53 control or controls it addresses, but that record expresses design intent rather than compliance evidence. Knowing that a leaf item is meant to satisfy control `AC-2(1)` tells the SETA ISSE and performer engineers what to build. It does not by itself constitute the implementation narrative, assessment result, or continuous monitoring status that demonstrates the control is implemented and operating effectively. Those artifacts, the formal evidentiary record, are produced and maintained separately, and the FSSDF's role ends at the boundary of architecture. Second, the FSSDF is not the Security Implementation Plan. Tool and product selection, environment-specific tailoring, sequencing, and rollout planning all happen downstream, once the SETA ISSE has tailored the framework and defined what needs to be built. That separation lets the FSSDF's architecture stay stable while a program's specific technology choices evolve.

Personnel and physical security fall outside the FSSDF's scope. This includes facility access, environmental controls, background investigation and clearance management, and the insider threat program. Under the JSIG, those control families belong to the Program Security Officer (PSO), a role distinct from the ISSM/ISSE information system security scope the FSSDF covers. The exclusion is a boundary rather than a gap. It keeps the FSSDF focused on the technical and process controls a SETA ISSE is positioned to design, and it avoids duplicating a security discipline that already has its own owner, its own lifecycle, and its own evidentiary requirements.

### 1.3 Audience

The FSSDF's primary audience is the SETA ISSE. The SETA ISSE reads the framework, tailors its pillars, categories, and leaf items against a specific program's AO-scoped JSIG requirements, and produces a program-specific security architecture from it. The SETA ISSE then works with performer engineers, the individuals and teams who actually build the systems the program's requirements govern, to carry that architecture forward. Performer engineers are the framework's secondary, downstream audience. They engage with the framework's output, the tailored architecture, in collaboration with the SETA ISSE rather than tailoring the framework themselves.

The tailored architecture becomes the Security Implementation Plan when each tailored leaf item is imported as a story, and its tasks as the story's tasks, into an issue tracker. Once the Item Metadata Methodology has been populated for a given item, its metadata fields are carried across as structured issue-tracker fields, whether labels, custom fields, or a given tool's equivalent, rather than left embedded in prose.

---

## 2. Relationship to RMF

The FSSDF occupies a narrow position in the security engineering lifecycle, between the point where a program's requirements are selected and the point where they are implemented. The NIST Risk Management Framework (RMF) provides the recognizable scaffold for that position:

**RMF Step 2: Select (requirements tailored by the AO and/or SCA under JSIG) → RMF Step 2.5: Design (architecture tailored by the SETA ISSE, using the FSSDF) → RMF Step 3: Implement (tools selected and rollout finalized by the SETA ISSE and performer engineers)**

RMF names Step 2 and Step 3 but not the design work between them. The subsections below place the FSSDF against each of the three stages.

### 2.1 RMF Step 2: Select

In the NIST Risk Management Framework, Step 2 selects the security controls for a system and tailors them to its categorization. For DoW special access programs and other national security systems, JSIG is the real-world instantiation of that step. The SETA ISSE uses the FSSDF to translate the requirements JSIG establishes, as scoped by the AO, into an implementable architecture tailored to a specific program. The scoping qualifier carries real consequences. The same NIST SP 800-53 control catalog, categorized and tailored under CNSSI 1253, yields different tailored baselines depending on system categorization, applicable SAP-specific overlays, and AO risk-acceptance decisions. The FSSDF is built to accommodate that variability rather than assume a single fixed baseline.

A framework whose shape changed with each program's tailoring decisions would not hold the durability described earlier. The FSSDF's structure holds without modification regardless of how the JSIG's tailoring and overlay decisions land for a given program. That variability is absorbed by the Control Mapping Methodology described later, which describes how a given AO-tailored control set is mapped onto the FSSDF's leaf items, rather than by the pillar and category structure.

### 2.2 The Missing RMF Step 2.5: Design

RMF moves directly from Step 2, which selects and tailors the controls, to Step 3, which implements them. It has no official step between the two. Yet a tailored control set is not a design. Someone must group related controls into coherent subsystems, decide what a reasonable architecture looks like across cloud, on-premises, and cyber-physical environments, and determine how capabilities that no single control family owns, such as automation and posture visualization, get built in. That design work has to happen somewhere between Select and Implement, and RMF does not name where. The FSSDF exists to fill exactly that gap. It is the missing Step 2.5: the place where a tailored requirement set becomes a program-specific security architecture before any tool is chosen or any control is stood up.

The SETA ISSE takes the AO-scoped requirement set produced by Step 2 and tailors the FSSDF against it, producing a program-specific security architecture, a structured hierarchy of pillars, categories, and concrete deliverables that together satisfy the tailored requirement set. This is the single most important structural fact about the FSSDF. It defines what the framework is responsible for and what it is not: the design, and only the design, that sits between selected requirements and their implementation.

### 2.3 RMF Step 3: Implement

RMF's Step 3 implements the selected controls. In the FSSDF's terms, this is the Security Implementation Plan. The SETA ISSE works with performer engineers to carry the tailored architecture into that plan, selecting the actual tools, cloud services, or on-premises products and sequencing rollout around the program's constraints. Where Step 2.5 defines what must be built, Step 3 decides what to build it with and in what order.

Each of the three stages is authored, maintained, and versioned independently, and each has a different owner. Requirement selection belongs to the AO and SCA under JSIG, the design belongs to the SETA ISSE, and implementation belongs to the SETA ISSE and performer engineers together. Conflating them, whether by making the FSSDF specify actual products or by making the requirement set specify architecture rather than outcomes, collapses a division of labor that exists because these are different kinds of work, done by different roles, on different timelines.

---

## 3. The POMAV Model

This document is organized around **POMAV**, its operational implementation model. The FSSDF is the governing framework document; it names the pillars and sub-domains and holds them together under a common philosophy. POMAV is the operational model that realizes the framework as a concrete hierarchy of categories, subcategories, items, and tasks that a SETA ISSE can tailor into a program-specific architecture. One defines the shape and intent; the other does the governing, much as a constitution establishes a government that then governs. This split mirrors the relationship between the NIST Cybersecurity Framework and its core functions: the framework document states the outcomes, and the core functions carry them out.

### 3.1 Why POMAV

POMAV consists of five domains: three foundational pillars and two cross-cutting capabilities. All five are named as verbs, Protect, Operate, Manage, Automate, and Visualize, rather than as nouns. The verb form keeps the model action-oriented and practitioner-facing, so a SETA ISSE or performer engineer who reads "Protect" or "Automate" understands it as something to do rather than a category to file work under. The verb form also lets POMAV read coherently at every level of the hierarchy: a pillar is a verb, and the categories beneath it describe how that verb is executed across a lifecycle.

The three-plus-two structure follows from the fact that not every security function fits naturally into a single pillar. Protect, Operate, and Manage are foundational because they map to distinct phases of a security program's operation: building defenses, running real-time defensive operations, and governing the program that does both. Automate and Visualize are different in kind. They are not phases but engineering disciplines that apply across all three foundational pillars at once. Forcing either into one of the three would imply, wrongly, that automation is more relevant to Manage than to Protect or Operate, when a CI/CD pipeline's automated SAST gate (Protect/Application) and a SOAR playbook's automated containment action (Operate/Respond) are equally genuine instances of the same underlying engineering discipline.

### 3.2 Foundational Pillars

**P (Protect) → Zero Trust Protections.** Protect covers the technical controls and security architecture needed to defend DoW cloud, on-premises, and cyber-physical systems and data. It is named for and aligned with DoW's zero trust strategy. The operating assumption across Protect's sub-domains is that no user, device, or system component is implicitly trusted by virtue of network location, and each of Protect's six sub-domains enforces and verifies that assumption in a different technical dimension.

**O (Operate) → Defensive Cyber Operations.** Operate covers the real-time security functions needed to maintain awareness of and respond to threats once Protect's defenses are in place. Protect concerns prevention and architecture; Operate concerns the ongoing discipline of watching for failure, responding when it occurs, and restoring normal operation afterward.

**M (Manage) → Mission Assurance Management.** Manage covers the governance, risk, and compliance functions needed to design, oversee, and continuously improve the security program as a whole. It answers a different kind of question than Protect or Operate: not how to defend a system or how to respond to an incident, but how to know the whole program is working and who is accountable for deciding what working means. The name draws on DoW's Information Assurance (IA) heritage and institutional weight, treating governance, risk, and compliance as a mission-assurance function rather than bureaucratic overhead.

### 3.3 Cross-Cutting Capabilities

**A (Automate) → Program Engineering Automation.** Automate applies engineering discipline across all three foundational pillars. It covers scripting, tooling, pipelines, and engineering practices that eliminate manual effort, enforce consistency, and let the program operate at scale. A security program built and maintained as an engineered system is more consistent, more auditable, and more scalable than one run through ad hoc manual processes, whether the system in question is a CI/CD pipeline's SAST gate, a SOAR platform's containment playbook, or a GRC team's policy-as-code repository.

**V (Visualize) → Security Posture Visualization.** Visualize surfaces the status, health, and posture of all three foundational pillars in a consumable, actionable form. Through dashboards, metrics, and reporting, it gives program leadership and stakeholders continuous situational awareness across Zero Trust Protections, Defensive Cyber Operations, and Mission Assurance Management. This supports informed decision-making and the timely identification of gaps before they mature into realized risks.

Automate and Visualize are cross-cutting because they serve all three foundational pillars equally rather than belonging to any one of them. That equal-service property is what keeps them from becoming a fourth and fifth pillar, and it is why POMAV expresses them as tags on, and tasks within, existing pillar content rather than as pillars of their own.

---

## 4. Pillar Sub-Domains In Depth

Each foundational pillar is composed of core sub-domains that correspond directly to the outline's categories. This section describes each sub-domain's purpose and its relationship to its siblings.

### 4.1 Protect (Zero Trust Protections)

Protect's six sub-domains collectively cover the full technical surface a zero trust architecture must defend:

- **Identity** ensures that only authorized users and devices can access systems and resources. It is the anchor sub-domain of zero trust. Nearly every other Protect sub-domain either consumes an identity assertion (network access control validating device identity, application authentication flows, data access control tied to user entitlement) or exists to protect identity infrastructure itself.
- **Endpoint** secures the devices and platforms that users and systems rely on to operate. This is the physical and virtual compute surface where identity assertions are exercised and where attacks most often land first.
- **Network** controls the flow of data and limits exposure across system boundaries. It provides the segmentation and boundary-enforcement layer that keeps an endpoint or identity compromise from spreading laterally.
- **Application** ensures that software is developed, deployed, and maintained securely, extending zero trust principles into the CI/CD pipeline itself so that the software supply chain producing a system's applications is held to the same trust-verification standard as the runtime environment.
- **Model** addresses the security of machine learning systems across their lifecycle, extending the same development-to-deployment discipline established for conventional application software to risks specific to ML, such as data poisoning, model extraction, and adversarial inputs, which a conventional application security program does not natively cover.
- **Data** ensures that sensitive information is protected at rest, in transit, and in use. It is the sub-domain every other Protect sub-domain ultimately exists to defend, since identity, endpoint, network, application, and model controls all serve, in the end, to prevent unauthorized access to or disclosure of data.

### 4.2 Operate (Defensive Cyber Operations)

Operate's three sub-domains form an ordered operational sequence:

- **Detect** identifies anomalous activity, indicators of compromise, and control failures as they occur. It converts Protect's defensive posture into active situational awareness through telemetry, SIEM correlation, and both signature-based and behavioral detection.
- **Respond** executes coordinated actions to contain, investigate, and neutralize threats before they affect mission capability, taking Detect's findings and turning them into concrete containment, eradication, and coordination actions.
- **Recover** returns affected systems and capabilities to a known good state after a security incident, minimizing mission disruption and ensuring continuity of operations. It closes the loop, restoring the system to the defended baseline Protect originally established.

This Detect/Respond/Recover sequence is the FSSDF's most direct point of alignment with the NIST Cybersecurity Framework, mapping to three of its five core functions.

### 4.3 Manage (Mission Assurance Management)

Manage's three sub-domains cover the oversight functions that make Protect and Operate accountable and continuously improving, rather than static:

- **Governance** establishes the policies, architecture, and organizational structures that define how the program is designed and who is accountable for security decisions. It makes Protect and Operate's technical decisions traceable to an accountable authority rather than to implicit engineering convention.
- **Risk** analyzes threats and vulnerabilities, processes findings from across the program, makes informed risk decisions, and drives remediation of identified gaps. It converts the raw findings from Detect and Governance into prioritized, resourced remediation work.
- **Compliance** continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to demonstrate that requirements are met on an ongoing basis. It produces the evidentiary record referenced in Section 1.2 and Section 5.4.

---

## 5. Control Mapping Methodology

### 5.1 Overview and Rationale

Every leaf item and task in the outline is traceable to the NIST SP 800-53 control catalog. This section defines how that mapping is performed. The methodology complements the separately maintained JSIG traceability artifact but does not replace it, and that artifact remains the system of record for compliance evidence. A SETA ISSE tailoring an implementation needs to know which controls a given design decision is meant to satisfy in order to make sound architecture choices. Deferring that knowledge entirely to a separate traceability artifact maintained on a different cadence would leave the FSSDF's own leaf items without architectural direction, which is why the mapping methodology belongs in the framework.

### 5.2 The Mapping Process

The mapping proceeds through a defined sequence:

1. **Baseline Selection.** The system's security categorization, established under FIPS 199 and CNSSI 1253 impact-level determination and captured in the program's `security categorization` item, determines the applicable NIST SP 800-53 control baseline: Low, Moderate, or High across the Confidentiality, Integrity, and Availability triad.
2. **Tailoring.** The AO-approved tailoring and any applicable SAP-specific overlays are applied to that baseline under the JSIG, producing the tailored control set the FSSDF's leaf items must collectively satisfy.
3. **Control-to-Item Mapping.** Each control and applicable control enhancement in the tailored set is mapped to one or more outline leaf items that implement it, using standard 800-53 notation (`AC-2`, `AC-2(1)`, `SC-13`, and so on). The mapping need not be one-to-one in either direction. A single leaf item may satisfy several controls at once, as a centralized secrets vault access policy plausibly touches several access-control and audit-related controls, and a single control may require several leaf items, potentially spanning multiple pillars, to be fully satisfied.
4. **Full vs. Partial Satisfaction.** Each mapping is annotated `(full)` or `(partial)`, indicating whether the leaf item on its own fully satisfies the control or only contributes toward it. The distinction carries into downstream traceability: a control satisfied entirely by partial contributions from several leaf items needs all of those items tracked together to demonstrate full satisfaction.
5. **Gap Identification.** A tailored control with no corresponding leaf item anywhere in the outline is a framework gap. It is resolved one of two ways: a new leaf item is added to the outline to close it, or the control is noted as addressed outside the FSSDF's scope entirely. The clearest instance of the latter is the personnel and physical controls, which the PSO owns under JSIG (Section 1.2) rather than any FSSDF pillar.

### 5.3 Worked Example

Consider a control such as `AC-2(1)` (automated system account management). Under the Control Mapping Methodology, the SETA ISSE first confirms that `AC-2(1)` is present in the program's tailored baseline (Steps 1 and 2), then identifies which outline leaf items implement automated account management. These are plausibly the identity pillar's account lifecycle and identity data quality items, which cover authoritative source synchronization and deprovisioning-on-termination automation. If that leaf item's scope fully covers the control's requirement, it is annotated `AC-2(1) (full)`. If it covers only the deprovisioning half of the control's intent while a separate item handles provisioning, both items are annotated `(partial)` and tracked jointly.

### 5.4 Design Intent vs. Compliance Evidence

The mapping recorded through this methodology establishes which controls a design decision is intended to address. That is its full purpose. It does not substitute for the formal implementation statements, assessment evidence, or continuous monitoring records that demonstrate a control is implemented and operating effectively. Those remain the responsibility of the separately maintained JSIG traceability artifact and the program's own `Security Controls Traceability Matrix (SCTM)` item, which reconciles the FSSDF's design-level mapping against the System Security Plan (SSP) to provide evidentiary traceability. Treating a Control Mapping Methodology entry as compliance evidence in its own right would defeat the purpose of keeping the FSSDF architectural rather than evidentiary.

---

## 6. Item Metadata Methodology

### 6.1 Why Structured Metadata

Every leaf item and task, once carried into an issue tracker as an epic, story, or task within the Security Implementation Plan, is expected to carry a defined set of metadata fields. Formalizing this schema, rather than leaving each SETA ISSE to invent ad hoc fields, rests on the durability argument from earlier in this document. A consistent, structured schema lets metadata survive the transition from this document's prose into an issue tracker's labels and custom fields, and it keeps two programs' tailored instances of the FSSDF comparable to each other.

### 6.2 Story-Level and Task-Level Fields

Each metadata field applies to one level of the outline hierarchy, the story or the task, not both. A field belongs at the story level when it describes the capability as a whole and does not meaningfully vary across that story's tasks. A field belongs at the task level when it describes the concrete, buildable unit of work, since its value commonly differs between sibling tasks under the same story. A story with one mandatory, technical task and one optional, procedural task illustrates the point: a single story-level value for Control Type or Maturity Model would flatten a real distinction between the two tasks.

Description and Supplemental Guidance apply at both levels. A story needs its own overall description and can carry guidance beyond it, and a task's description and guidance can likewise go beyond what its title conveys.

NIST Control Mapping stays at the story level, since the Control Mapping Methodology maps controls directly to leaf items. Deployment Type, Affected Components, and Security Impact also apply at the story level, since they describe the capability's scope rather than any one task within it.

Control Type, Cross-Cutting Capability, Maturity Model, ConMon Activity, Level of Effort, Cost, and Time Estimation apply at the task level. These fields describe the atomic unit of estimable, buildable work, and a story's overall effort, cost, timeline, and maturity are a rollup of its tasks rather than an independently assessed value.

### 6.3 Field-by-Field Discussion

- **Description** (story and task) is free text, a concise statement of what the item or task requires beyond what its title alone conveys.
- **NIST Control Mapping** (story) records the control or controls and control enhancements this item addresses, per the Control Mapping Methodology, for example `AC-2(1) (full)` or `SC-28 (partial)`.
- **Control Type** (task) classifies the task as `Technical` (enforced by a system), `Process` (a workflow or procedure performed by people), or `Documentation` (an artifact or record requirement). The classification determines what kind of evidence an assessor should expect to see for the task.
- **Cross-Cutting Capability** (task) formalizes the `[A]`/`[V]` tagging convention (Section 3.3) as a structured field, `Automate`, `Visualize`, or `None`, so the tag survives import into an issue tracker as a proper label rather than staying embedded in prose.
- **Deployment Type** (story) records which environments the item applies to: `Cloud`, `On-Premises`, `Hybrid`, `Cyber-Physical System (OT/ICS)`, or `Air-Gapped/Isolated`. A program is unlikely to need every leaf item in every environment it operates, and this field lets the SETA ISSE and performer engineers filter the outline down to what applies to their deployment footprint.
- **Affected Components** (story) records which technical surfaces the item touches: compute, storage/database, network infrastructure, identity platform, endpoint/workstation, application/API, ML model/artifact, or OT/ICS device. It supports the same kind of filtering as Deployment Type, at a finer grain.
- **Security Impact** (story) is rated `Low`, `Moderate`, or `High`. It reuses the FIPS and CIA impact-level language established by the outline's `security categorization` item, and it stays at three tiers rather than matching the four-tier scale used by Level of Effort and Cost, so that it remains aligned with the FIPS 199 standard it borrows from rather than inventing a level FIPS 199 does not recognize.
- **Maturity Model** (task) classifies a task as `Level 1 (Mandatory, required for ATO)`, `Level 2 (Recommended, strengthens ATO posture)`, or `Level 3 (Optimal, best practice beyond minimum ATO requirements)`. The scale stays at three tiers rather than expanding to make large numbers of mandatory tasks feel more incrementally achievable. That achievability problem is real, but the Implementation Schedule (Section 6.4) solves it, rather than intermediate maturity tiers that would blur the near-binary question a maturity tier answers: is this required for ATO or not.
- **ConMon Activity** (task) classifies a task as `One-Time`, `Periodic`, or `Continuous`. A `Periodic` task is further qualified with a cadence of `Annual`, `Semi-Annual`, `Quarterly`, `Monthly`, or `Event-Driven`. The last covers the trigger-based review patterns already used throughout the outline, such as an ITCSC update that occurs on system change rather than on a fixed calendar.
- **Level of Effort** (task) is rated `Low`, `Moderate`, `High`, or `Extensive`, reflecting engineering and labor intensity independent of calendar time. The scale is qualitative by choice, rather than numeric story-point-style estimation, because when this framework is populated the SETA ISSE is triaging effort across hundreds of tasks at a planning level, not doing sprint-level estimation.
- **Cost** (task) uses the same four-tier scale as Level of Effort, assessed separately for `One-Time (implementation/capital)` and `Recurring (licensing/operational)` costs, since many tasks, particularly tooling and vault/HSM services, carry an ongoing cost distinct from their initial build-out.
- **Time Estimation** (task) is a calendar-time bucket: `Immediate (<1 sprint)`, `Short-term (1–3 months)`, `Medium-term (3–6 months)`, or `Long-term (6+ months)`. It is independent of Level of Effort, since a task can be high-effort but fast when enough people are assigned, or low-effort but slow because of approval bottlenecks.
- **Supplemental Guidance** (story and task) is optional free text for implementation notes, caveats, or references that do not belong in the Description field itself.

### 6.4 The Implementation Schedule (Future Work)

Implementation Schedule is not a per-item field. It is a program-level phasing and roadmap view, built from the metadata above, particularly Maturity Model and Time Estimation, once the SETA ISSE has populated the schema across the outline's tailored items. It addresses the "hundreds of mandatory items" manageability problem raised in the Maturity Model discussion above. Rather than artificial maturity sub-tiers, a populated Implementation Schedule breaks each maturity tier into concrete, sequenced waves informed by real effort and time estimates. It is proposed as a separate appendix rather than part of this schema, because a phasing view is a derived, program-specific artifact rather than an intrinsic property of any single leaf item.

---

## 7. References

This framework is grounded in, and aligned with, the following external standards, frameworks, and reference documents:

- **JSIG**: the Joint Special Access Program (SAP) Implementation Guide, the requirements framework this design tailors for national security systems (Section 2, Section 5.1).
- **NIST SP 800-53**: Security and Privacy Controls for Information Systems and Organizations, the control catalog underlying the Control Mapping Methodology (Section 5).
- **FIPS 199**: Standards for Security Categorization of Federal Information and Information Systems, defining the Low, Moderate, and High impact levels reused by the Security Impact metadata field and the outline's `security categorization` item.
- **CNSSI 1253**: Committee on National Security Systems Instruction 1253, the national security systems categorization and control-baseline standard, complementing FIPS 199.
- **NIST CSF**: the NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover core functions). POMAV's Operate pillar (Detect, Respond, Recover) mirrors three of its five core functions (Section 4.2), and the FSSDF/POMAV relationship is itself modeled on CSF's framework and core-functions relationship (Section 3).
- **OSCAL**: the Open Security Controls Assessment Language, NIST's machine-readable format for ATO artifacts, underlying the framework's doc-as-code and GRC engineering automation.
- **DoW Zero Trust Strategy and Reference Architecture**: the DoW-wide zero trust adoption strategy that the Protect pillar ("Zero Trust Protections") is aligned with (Section 3.2).
- **DoW Enterprise DevSecOps Reference Design**: DoW's reference architecture for secure software delivery pipelines, informing the application and model pillars' development/CI, testing/CD, and CCTF categories.
- **Microsoft Cloud Security Benchmark (MCSB) v2**: cloud security control benchmark guidance that this framework's baseline configuration and hardening controls are based on.
- **MLSecOps Whitepaper**: `OpenSSF_MLSecOps_Whitepaper.pdf` (OpenSSF), reference material informing the `model` pillar's ML/AI security controls.
