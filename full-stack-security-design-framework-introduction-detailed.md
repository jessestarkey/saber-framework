# Full Stack Security Design Framework (FSSDF)

## Introduction

---

## 1. Introduction and Purpose

### 1.1 What the FSSDF Is

The Full Stack Security Design Framework (FSSDF) is a security design framework for DoW programs that fall under the Joint Special Access Program Implementation Guide (JSIG). It addresses a recurring gap in the security engineering lifecycle: the distance between what a program is required to do, as established by JSIG, and how that requirement becomes a buildable security architecture. The JSIG tells a program which outcomes it must achieve and which evidence it must produce to demonstrate an acceptable security posture. However, it does not tell a SETA ISSE how to architect a zero trust identity platform, how to structure a machine learning training pipeline so that it resists data poisoning, or how to phase a supply chain risk management capability into an issue tracker. That translation, from tailored requirement to implementable architecture, is the SETA ISSE's work, and the FSSDF is the instrument for it.

This document is organized around **POMAV**, its operational implementation model. The FSSDF is the governing framework document; it names the pillars and sub-domains and holds them together under a common philosophy. POMAV is the operational model that realizes the framework as a concrete hierarchy of categories, subcategories, items, and tasks that a SETA ISSE can tailor into a program-specific architecture. One defines the shape and intent; the other does the governing, much as a constitution establishes a government that then governs.

### 1.2 Why a Framework, and Why Now

The choice of the word framework carries weight. A guide is advisory. It offers suggestions a team may or may not adopt, and its looseness means two programs following the same guide can produce meaningfully different architectures. A framework implies structure and standards: a fixed hierarchy, a consistent vocabulary, and a set of conventions that hold across every pillar and category. Two SETA ISSEs tailoring the FSSDF for two different programs will produce architectures of recognizably the same shape, even when the underlying technology stacks differ. That property matters most in DoW programs, where security architecture decisions are inherited, audited, transferred between contractors, and re-assessed across a program's lifetime. A guide's informality does not survive that kind of scrutiny; a framework's structure does.

The case for the FSSDF, rather than working from JSIG directly, rests on a structural mismatch. The JSIG is organized around control families and assessment procedures and is necessarily exhaustive and control-centric rather than architecture-centric. A SETA ISSE handed a tailored control set and told to design it faces a large amount of unstated interpretive work: grouping related controls into coherent subsystems, deciding what a reasonable architecture looks like across cloud, on-premises, and cyber-physical environments, and determining how automation and posture visualization, capabilities that no single control family owns, get built in. The FSSDF performs that interpretive work once, centrally, so that each program inheriting the same underlying requirements does not repeat it.

### 1.3 Scope and Durability

This document is scoped by **content** rather than by audience. A framework scoped by audience, written for a named program or a particular class of program, inherits an expiration date. When its named audience changes, its authority becomes unclear, and someone must decide whether it still applies. A framework scoped by content, organized around the kind of security architecture problem being solved and independent of who solves it, remains applicable as long as that problem exists. The FSSDF establishes its audience in its purpose statement, the SETA ISSE tailoring requirements into a design, rather than in its title. The name and acronym therefore stay stable and reusable across programs instead of being tied to any one of them.

For the same reason, the FSSDF names no specific tools, vendors, or products. The outline is written in vendor-agnostic language throughout. A control is described by what it does, such as "secrets vault access policy configuration," not by the commercial product that happens to implement it. Tool and product selection is a downstream concern, handled in the Security Implementation Plan (see Section 2.1). The FSSDF therefore does not need rewriting when a program changes cloud providers, swaps a SIEM vendor, or migrates its secrets management platform.

---

## 2. Relationship to the System Development Lifecycle and JSIG

### 2.1 Position in the Security Design Process

The FSSDF occupies a narrow position in the security engineering lifecycle, between the requirements phase and the implementation phase:

**JSIG Requirements Framework (requirements are tailored by the AO and/or SCA) → FSSDF (design is tailored by the SETA ISSE) → Security Implementation Plan (tools are selected and implementation is finalized, by the SETA ISSE and performer engineers)**

This three-stage pipeline is the single most important structural fact about this document. It defines what the FSSDF is responsible for, what it is not responsible for, and who does the work at each stage. The Requirements Framework stage establishes what must be true of the system: its control baseline, its categorization, and its assessment obligations, as scoped and tailored by the Authorizing Official (AO) and/or Security Control Assessor (SCA) under JSIG. The SETA ISSE takes that AO-scoped requirement set and tailors the FSSDF against it, producing a program-specific security architecture, a structured hierarchy of pillars, categories, and concrete deliverables that together satisfy the tailored requirement set. The SETA ISSE then works with performer engineers to carry that architecture into the Security Implementation Plan, selecting the actual tools, cloud services, or on-premises products and sequencing rollout around the program's constraints.

Each stage is authored, maintained, and versioned independently, and each has a different owner. Conflating them, whether by making the FSSDF specify actual products or by making JSIG specify architecture rather than outcomes, collapses a division of labor that exists because these are different kinds of work, done by different roles, on different timelines.

### 2.2 Relationship to JSIG

The SETA ISSE uses the FSSDF to translate the requirements JSIG establishes, as scoped by the AO, into an implementable architecture tailored to a specific program. The scoping qualifier carries real consequences. The same NIST SP 800-53 control catalog, categorized and tailored under CNSSI 1253, yields different tailored baselines depending on system categorization, applicable SAP-specific overlays, and AO risk-acceptance decisions. The FSSDF is built to accommodate that variability rather than assume a single fixed baseline. Section 8 (Control Mapping Methodology) describes how a given AO-tailored control set is mapped onto the FSSDF's leaf items.

A framework whose shape changed with each program's tailoring decisions would not hold the durability described in Section 1.3. The FSSDF's structure holds without modification regardless of how the JSIG's tailoring and overlay decisions land for a given program. That variability is absorbed by the Control Mapping Methodology rather than by the pillar and category structure.

### 2.3 What the FSSDF Is Not

The FSSDF is **not** the JSIG requirements traceability artifact. Each FSSDF leaf item does record which NIST SP 800-53 control or controls it addresses, a mapping defined in Section 8 and load-bearing within the framework, but that record expresses design intent rather than compliance evidence. Knowing that a leaf item is meant to satisfy control `AC-2(1)` tells the SETA ISSE and performer engineers what to build. It does not by itself constitute the implementation narrative, assessment result, or continuous monitoring status that demonstrates the control is implemented and operating effectively. Those artifacts, the formal evidentiary record, are produced and maintained separately, and the FSSDF's role ends at the boundary of architecture.

The FSSDF is likewise not the Security Implementation Plan. Tool and product selection, environment-specific tailoring, sequencing, and rollout planning all happen downstream, once the SETA ISSE has tailored the framework and defined what needs to be built. That separation lets the FSSDF's architecture stay stable while a program's specific technology choices evolve.

### 2.4 Boundary with Personnel and Physical Security

Personnel and physical security fall outside the FSSDF's scope. This includes facility access, environmental controls, background investigation and clearance management, and the insider threat program. Under JSIG, those control families belong to the Program Security Officer (PSO), a role distinct from the ISSM/ISSE information system security scope the FSSDF covers. The exclusion is a boundary rather than a gap. It keeps the FSSDF focused on the technical and process controls a SETA ISSE is positioned to design, and it avoids duplicating a security discipline that already has its own owner, its own lifecycle, and its own evidentiary requirements.

---

## 3. Intended Audience and How to Use This Framework

### 3.1 Who Uses the FSSDF

The FSSDF's primary audience is the SETA ISSE. The SETA ISSE reads the framework, tailors its pillars, categories, and leaf items against a specific program's AO-scoped JSIG requirements, and produces a program-specific security architecture from it. The SETA ISSE then works with performer engineers, the individuals and teams who actually build the systems the program's requirements govern, to carry that architecture into the Security Implementation Plan as a concrete translation of the tailored leaf items into issue-tracker epics, stories, and tasks. Performer engineers are the framework's secondary, downstream audience. They engage with the framework's output, the tailored architecture, in collaboration with the SETA ISSE rather than tailoring the framework themselves.

### 3.2 Reading the Outline: Hierarchy and Structure

The outline is organized as a fixed hierarchy:

```
pillar (Protect / Operate / Manage)
  category
    subcategory
      item (leaf)
        task
```

This maps directly to the generic issue-tracker hierarchy (`initiative > epic > story > task`) common to Jira, Azure DevOps, Linear, GitLab, and comparable tools. The mapping is exact: a pillar becomes an initiative, a category becomes an epic, a subcategory groups related stories, an item (leaf) becomes a story, and its tasks become the story's tasks.

One reading convention governs every category and subcategory name in the outline. These names are **lifecycle-phase labels**, not literal manifests of their contents. A category named "development and continuous integration" mirrors the industry CI/CD lifecycle convention. It does not mean that only CI-tool-sounding items belong underneath it, and a reader should not expect every child item to describe continuous integration. The concrete, implementable controls and deliverables live at the leaf (item and task) level, never in the parent category name. Forcing every category name to summarize its children exhaustively would either produce unreadably long names or fragment related work across categories that belong together for lifecycle coherence. A SETA ISSE who reads too much into category names, assuming for instance that a "continuous training" category in the `model` pillar can hold only retraining-schedule content, will misread the outline. The category name signals when in the lifecycle the work happens, not what the work is.

### 3.3 Annotation Conventions

Two annotation conventions appear throughout the outline, and they are not interchangeable.

The first marks **cross-pillar and cross-layer relationships** through inline narrative parentheticals, such as `data provenance verification (inherited from data pillar)` under the `model` pillar, or `secrets vault monitoring and threat detection (vault-infrastructure layer; complements identity pillar secrets consumption/rotation monitoring)` under the `data` pillar. Many real security capabilities are legitimately layered across more than one pillar. A secrets-vault monitoring capability, for example, has an infrastructure layer owned by the data pillar and a consumption and rotation layer owned by the identity pillar. Without an explicit annotation, a reader who encountered the same-sounding capability twice would reasonably conclude it had been duplicated by mistake. The parenthetical states the relationship outright, whether the item inherits from, complements, or is distinct from a related item elsewhere, so that legitimate layering survives without silent duplication.

The second convention is a **cross-cutting capability tag**, a trailing `[A]` (Automate) or `[V]` (Visualize) appended to the text of leaf items and tasks that embody one of the FSSDF's two cross-cutting capabilities (see Section 4.3). It works differently from the narrative annotations, and the two should not be confused. A narrative annotation describes a relationship between two items; a bracket tag describes a property of one item, namely that the item is an instance of automation or visualization work. Under POMAV's design, Automate and Visualize never receive their own initiatives, epics, or stories. They appear only as tags on existing items or as new tasks added to existing stories. The criteria for `[A]` are broad and substance-based: any pipeline-integrated, tool-driven scan, gate, check, or automated-enforcement action that replaces manual human review or effort qualifies, whether or not the item's wording contains the word automated. A SAST scan wired into a CI pipeline is Automate even though its name is only "SAST tool integration into CI pipeline." Human-led activities are excluded even when they sit adjacent to automated ones. Penetration testing and red-team exercises do not receive `[A]`, because the tag marks where engineering discipline has replaced manual labor, not every security activity that happens inside an automated pipeline. The `[V]` criterion is narrower and wording-based: it applies only where an item explicitly produces a dashboard, view, or visualization artifact.

### 3.4 From Tailored Architecture to Implementation Plan

The workflow the FSSDF supports is direct. The SETA ISSE tailors the relevant pillars and categories against the program's AO-scoped requirements, then works with performer engineers to import each tailored leaf item as a story, and its tasks as the story's tasks, into an issue tracker as part of the Security Implementation Plan. Once the Item Metadata Methodology (Section 9) has been populated for a given item, its metadata fields are carried across as structured issue-tracker fields, whether labels, custom fields, or a given tool's equivalent, rather than left embedded in prose. Several of the schema's design choices support that transfer, and the promotion of the `[A]`/`[V]` tag to a first-class metadata field in particular exists so the tag survives the import step cleanly.

---

## 4. The POMAV Model

### 4.1 Why POMAV

POMAV consists of five domains: three foundational pillars and two cross-cutting capabilities. All five are named as verbs, Protect, Operate, Manage, Automate, and Visualize, rather than as nouns. The verb form keeps the model action-oriented and practitioner-facing, so a SETA ISSE or performer engineer who reads "Protect" or "Detect" understands it as something to do rather than a category to file work under. The verb form also lets POMAV read coherently at every level of the hierarchy: a pillar is a verb, and the categories beneath it describe how that verb is executed across a lifecycle.

The three-plus-two structure follows from the fact that not every security function fits naturally into a single pillar. Protect, Operate, and Manage are foundational because they map to distinct phases of a security program's operation: building defenses, running real-time defensive operations, and governing the program that does both. Automate and Visualize are different in kind. They are not phases but engineering disciplines that apply across all three foundational pillars at once. Forcing either into one of the three would imply, wrongly, that automation is more relevant to Manage than to Protect or Operate, when a CI/CD pipeline's automated SAST gate (Protect/Application) and a SOAR playbook's automated containment action (Operate/Respond) are equally genuine instances of the same underlying engineering discipline.

### 4.2 Foundational Pillars

**P (Protect) → Zero Trust Protections.** Protect covers the technical controls and security architecture needed to defend DoW cloud, on-premises, and cyber-physical systems and data. It is named for and aligned with DoW's zero trust strategy. The operating assumption across Protect's sub-domains is that no user, device, or system component is implicitly trusted by virtue of network location, and each of Protect's six sub-domains (Section 5.1) enforces and verifies that assumption in a different technical dimension.

**O (Operate) → Defensive Cyber Operations.** Operate covers the real-time security functions needed to maintain awareness of and respond to threats once Protect's defenses are in place. Protect concerns prevention and architecture; Operate concerns the ongoing discipline of watching for failure, responding when it occurs, and restoring normal operation afterward, the Detect/Respond/Recover cycle described in Section 5.2.

**M (Manage) → Mission Assurance Management.** Manage covers the governance, risk, and compliance functions needed to design, oversee, and continuously improve the security program as a whole. It answers a different kind of question than Protect or Operate: not how to defend a system or how to respond to an incident, but how to know the whole program is working and who is accountable for deciding what working means. The name draws on DoW's Information Assurance (IA) heritage and institutional weight (Section 6.4), treating governance, risk, and compliance as a mission-assurance function rather than bureaucratic overhead.

### 4.3 Cross-Cutting Capabilities

**A (Automate) → Program Engineering Automation.** Automate applies engineering discipline across all three foundational pillars. It covers scripting, tooling, pipelines, and engineering practices, including GRC engineering, doc-as-code, and policy-as-code (Section 7), that eliminate manual effort, enforce consistency, and let the program operate at scale. A security program built and maintained as an engineered system is more consistent, more auditable, and more scalable than one run through ad hoc manual processes, whether the system in question is a CI/CD pipeline's SAST gate, a SOAR platform's containment playbook, or a GRC team's policy-as-code repository.

**V (Visualize) → Security Posture Visualization.** Visualize surfaces the status, health, and posture of all three foundational pillars in a consumable, actionable form. Through dashboards, metrics, and reporting, it gives program leadership and stakeholders continuous situational awareness across Zero Trust Protections, Defensive Cyber Operations, and Mission Assurance Management. This supports informed decision-making and the timely identification of gaps before they mature into realized risks.

Automate and Visualize are cross-cutting because they serve all three foundational pillars equally rather than belonging to any one of them. That equal-service property is what keeps them from becoming a fourth and fifth pillar, and it is why POMAV expresses them as tags on, and tasks within, existing pillar content (Section 3.3).

---

## 5. Pillar Sub-Domains In Depth

Each foundational pillar is composed of core sub-domains that correspond directly to the outline's categories. This section describes each sub-domain's purpose and its relationship to its siblings.

### 5.1 Protect (Zero Trust Protections)

Protect's six sub-domains collectively cover the full technical surface a zero trust architecture must defend:

- **Identity** ensures that only authorized users and devices can access systems and resources. It is the anchor sub-domain of zero trust. Nearly every other Protect sub-domain either consumes an identity assertion (network access control validating device identity, application authentication flows, data access control tied to user entitlement) or exists to protect identity infrastructure itself.
- **Endpoint** secures the devices and platforms that users and systems rely on to operate. This is the physical and virtual compute surface where identity assertions are exercised and where attacks most often land first.
- **Network** controls the flow of data and limits exposure across system boundaries. It provides the segmentation and boundary-enforcement layer that keeps an endpoint or identity compromise from spreading laterally.
- **Application** ensures that software is developed, deployed, and maintained securely, extending zero trust principles into the CI/CD pipeline itself so that the software supply chain producing a system's applications is held to the same trust-verification standard as the runtime environment.
- **Model** ensures that machine learning systems are developed, deployed, and maintained securely. It extends the development-lifecycle security discipline established for conventional application software to ML-specific risks such as data poisoning, model extraction, and adversarial inputs, which a conventional application security program does not natively cover.
- **Data** ensures that sensitive information is protected at rest, in transit, and in use. It is the sub-domain every other Protect sub-domain ultimately exists to defend, since identity, endpoint, network, application, and model controls all serve, in the end, to prevent unauthorized access to or disclosure of data.

### 5.2 Operate (Defensive Cyber Operations)

Operate's three sub-domains form an ordered operational sequence:

- **Detect** identifies anomalous activity, indicators of compromise, and control failures as they occur. It converts Protect's defensive posture into active situational awareness through telemetry, SIEM correlation, and both signature-based and behavioral detection.
- **Respond** executes coordinated actions to contain, investigate, and neutralize threats before they affect mission capability, taking Detect's findings and turning them into concrete containment, eradication, and coordination actions.
- **Recover** returns affected systems and capabilities to a known good state after a security incident, minimizing mission disruption and ensuring continuity of operations. It closes the loop, restoring the system to the defended baseline Protect originally established.

This Detect/Respond/Recover sequence is the FSSDF's most direct point of alignment with the NIST Cybersecurity Framework, mapping to three of its five core functions (Section 6.5).

### 5.3 Manage (Mission Assurance Management)

Manage's three sub-domains cover the oversight functions that make Protect and Operate accountable and continuously improving, rather than static:

- **Governance** establishes the policies, architecture, and organizational structures that define how the program is designed and who is accountable for security decisions. It makes Protect and Operate's technical decisions traceable to an accountable authority rather than to implicit engineering convention. Supply Chain Risk Management (SCRM) sits here, under Manage → Governance, as a sub-domain of third-party and supply chain governance.
- **Risk** analyzes threats and vulnerabilities, processes findings from across the program, makes informed risk decisions, and drives remediation of identified gaps. It converts the raw findings from Detect and Governance into prioritized, resourced remediation work.
- **Compliance** continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to demonstrate that requirements are met on an ongoing basis. It produces the evidentiary record referenced in Section 2.3 and Section 8.4.

---

## 6. DoW Alignment

The FSSDF is positioned to align with, rather than compete against, existing DoW doctrine and initiatives:

### 6.1 JSIG

Section 2 describes the FSSDF's requirements-framework relationship to JSIG in depth. This note places JSIG among the framework's broader DoW alignment points. The FSSDF's scoping carves out the personnel and physical security boundary (Section 2.4) so that JSIG's PSO-owned control families remain separable from the ISSM/ISSE-owned scope the FSSDF covers.

### 6.2 Zero Trust

Protect is named and structured around DoW's zero trust strategy and reference architecture (Section 4.2). Its six sub-domains, Identity, Endpoint, Network, Application, Model, and Data, map directly onto the technical pillars a zero trust architecture must address.

### 6.3 CMMC

The FSSDF's structure, and in particular its Maturity Model metadata field with its tiered mandatory, recommended, and optimal classification (Section 9), is compatible with CMMC's tiered maturity-level philosophy, though the FSSDF's tiers are defined relative to ATO requirements rather than CMMC's specific level definitions.

### 6.4 CSRMC

The framework aligns with CSRMC, DoW's evolution of the RMF process toward continuous authorization in place of point-in-time Authority to Operate (ATO) decisions. The FSSDF's ConMon Activity metadata field (Section 9) classifies every leaf item as One-Time, Periodic, or Continuous. That classification lets a program distinguish which parts of its architecture are amenable to continuous authorization and which remain point-in-time implementation events, a distinction the CSRMC continuous-authorization model depends on.

### 6.5 NIST CSF Mapping

Detect, Respond, and Recover, Operate's three sub-domains, map directly to three of the NIST Cybersecurity Framework's five core functions. The FSSDF/POMAV relationship itself (Section 1.1) is modeled on the CSF and core-functions relationship, which gives stakeholders already fluent in CSF a familiar structural analogy to reason from.

Beyond these specific alignments, Defensive Cyber Operations (DCO), Operate's overarching name, aligns with existing DoW doctrine, and Mission Assurance, Manage's overarching name, carries DoW institutional weight inherited from the Information Assurance (IA) tradition. Both names connect the FSSDF's structure to vocabulary DoW stakeholders already recognize and trust.

---

## 7. GRC Engineering

GRC Engineering is a cross-cutting discipline within FSSDF/POMAV. It lives under Program Engineering Automation (Automate) and applies primarily to Mission Assurance Management (Manage), though, like Automate in general, it touches all three foundational pillars. It applies software-engineering discipline to governance, risk, and compliance work that has historically been done by hand.

### 7.1 Doc-as-Code

Doc-as-code treats policies, procedures, and compliance documentation like code: stored in version control, reviewed through pull requests, and versioned and deployed through CI/CD pipelines. A policy change then goes through the same review discipline, audit trail, and rollback capability as a code change, rather than living as an unreviewed document edited in place.

### 7.2 Policy-as-Code

Policy-as-code translates governance requirements into machine-enforceable rules embedded directly in CI/CD pipelines and infrastructure. It is the mechanism by which a governance decision, for example that all container images must be signed before deployment, becomes an automated, unbypassable pipeline gate rather than a policy statement that depends on manual enforcement.

### 7.3 Bootstrapping

Bootstrapping refers to standing up the GRC infrastructure and architecture itself: the initial engineering work of building the doc-as-code repositories, policy-as-code engines, and automation pipelines that the rest of GRC Engineering's practices depend on.

### 7.4 OSCAL Automation

OSCAL automation refers to generating machine-readable ATO artifacts for FedRAMP and DoW compliance, using NIST's Open Security Controls Assessment Language. It is the mechanism referenced by the Item Metadata Methodology's SSP and SCTM automation tasks (Section 9). Rather than authoring System Security Plans and Security Controls Traceability Matrices as static prose documents, OSCAL automation lets those artifacts exist as structured, machine-readable data that can be validated, diffed, and regenerated programmatically.

---

## 8. Control Mapping Methodology

### 8.1 Overview and Rationale

Every leaf item and task in the outline is traceable to the NIST SP 800-53 control catalog. This section defines how that mapping is performed. The methodology complements the separately maintained JSIG traceability artifact but does not replace it, and that artifact remains the system of record for compliance evidence. A SETA ISSE tailoring an implementation needs to know which controls a given design decision is meant to satisfy in order to make sound architecture choices. Deferring that knowledge entirely to a separate traceability artifact maintained on a different cadence would leave the FSSDF's own leaf items without architectural direction, which is why the mapping methodology belongs in the framework even though it was initially scoped out.

### 8.2 The Mapping Process

The mapping proceeds through a defined sequence:

1. **Baseline Selection.** The system's security categorization, established under FIPS 199 and CNSSI 1253 impact-level determination and captured in the outline's `security categorization` item, determines the applicable NIST SP 800-53 control baseline: Low, Moderate, or High.
2. **Tailoring.** The AO-approved tailoring and any applicable SAP-specific overlays are applied to that baseline under JSIG, producing the tailored control set the FSSDF's leaf items must collectively satisfy.
3. **Control-to-Item Mapping.** Each control and applicable control enhancement in the tailored set is mapped to one or more outline leaf items that implement it, using standard 800-53 notation (`AC-2`, `AC-2(1)`, `SC-13`, and so on). The mapping need not be one-to-one in either direction. A single leaf item may satisfy several controls at once, as a centralized secrets vault access policy plausibly touches several access-control and audit-related controls, and a single control may require several leaf items, potentially spanning multiple pillars, to be fully satisfied.
4. **Full vs. Partial Satisfaction.** Each mapping is annotated `(full)` or `(partial)`, indicating whether the leaf item on its own fully satisfies the control or only contributes toward it. The distinction carries into downstream traceability: a control satisfied entirely by partial contributions from several leaf items needs all of those items tracked together to demonstrate full satisfaction.
5. **Gap Identification.** A tailored control with no corresponding leaf item anywhere in the outline is a framework gap. It is resolved one of two ways: a new leaf item is added to the outline to close it, or the control is noted as addressed outside the FSSDF's scope entirely. The clearest instance of the latter is the personnel and physical controls, which the PSO owns under JSIG (Section 2.4) rather than any FSSDF pillar.

### 8.3 Worked Example

Consider a control such as `AC-2(1)` (automated system account management). Under the Control Mapping Methodology, the SETA ISSE first confirms that `AC-2(1)` is present in the program's tailored baseline (Steps 1 and 2), then identifies which outline leaf items implement automated account management. These are plausibly the identity pillar's account lifecycle and identity data quality items, which cover authoritative source synchronization and deprovisioning-on-termination automation. If that leaf item's scope fully covers the control's requirement, it is annotated `AC-2(1) (full)`. If it covers only the deprovisioning half of the control's intent while a separate item handles provisioning, both items are annotated `(partial)` and tracked jointly.

### 8.4 Design Intent vs. Compliance Evidence

The mapping recorded through this methodology establishes which controls a design decision is intended to address. That is its full purpose. It does not substitute for the formal implementation statements, assessment evidence, or continuous monitoring records that demonstrate a control is implemented and operating effectively. Those remain the responsibility of the separately maintained JSIG traceability artifact and the outline's own `security controls traceability matrix (sctm)` item, which reconciles the FSSDF's design-level mapping against the System Security Plan to provide evidentiary traceability. Treating a Control Mapping Methodology entry as compliance evidence in its own right would defeat the purpose of keeping the FSSDF architectural rather than evidentiary (Section 2.3).

---

## 9. Item Metadata Methodology

### 9.1 Why Structured Metadata

Every leaf item and task, once carried into an issue tracker as an epic, story, or task within the Security Implementation Plan, is expected to carry a defined set of metadata fields. Formalizing this schema, rather than leaving each SETA ISSE to invent ad hoc fields, rests on the durability argument from Section 1.3. A consistent, structured schema lets metadata survive the transition from this document's prose into an issue tracker's labels and custom fields, and it keeps two programs' tailored instances of the FSSDF comparable to each other.

### 9.2 Field-by-Field Discussion

- **Description** is free text, a concise statement of what the item requires beyond what its title alone conveys.
- **NIST Control Mapping** records the control or controls and control enhancements this item addresses, per the Control Mapping Methodology (Section 8), for example `AC-2(1) (full)` or `SC-28 (partial)`.
- **Control Type** classifies the item as `Technical` (enforced by a system), `Process` (a workflow or procedure performed by people), or `Documentation` (an artifact or record requirement). The classification determines what kind of evidence an assessor should expect to see for the item.
- **Cross-Cutting Capability** formalizes the `[A]`/`[V]` tagging convention (Section 3.3) as a structured field, `Automate`, `Visualize`, or `None`, so the tag survives import into an issue tracker as a proper label rather than staying embedded in prose.
- **Deployment Type** records which environments the item applies to: `Cloud`, `On-Premises`, `Hybrid`, `Cyber-Physical System (OT/ICS)`, or `Air-Gapped/Isolated`. A program is unlikely to need every leaf item in every environment it operates, and this field lets the SETA ISSE and performer engineers filter the outline down to what applies to their deployment footprint.
- **Affected Components** records which technical surfaces the item touches: compute, storage/database, network infrastructure, identity platform, endpoint/workstation, application/API, ML model/artifact, or OT/ICS device. It supports the same kind of filtering as Deployment Type, at a finer grain.
- **Security Impact** is rated `Low`, `Moderate`, or `High`. It reuses the FIPS and CIA impact-level language established by the outline's `security categorization` item, and it stays at three tiers rather than matching the four-tier scale used by Level of Effort and Cost, so that it remains aligned with the FIPS 199 standard it borrows from rather than inventing a level FIPS 199 does not recognize.
- **Maturity Model** classifies an item as `Level 1 (Mandatory, required for ATO)`, `Level 2 (Recommended, strengthens ATO posture)`, or `Level 3 (Optimal, best practice beyond minimum ATO requirements)`. The scale stays at three tiers rather than expanding to make large numbers of mandatory items feel more incrementally achievable. That achievability problem is real, but the Implementation Schedule (Section 9.3) solves it, rather than intermediate maturity tiers that would blur the near-binary question a maturity tier answers: is this required for ATO or not.
- **ConMon Activity** classifies an item as `One-Time`, `Periodic`, or `Continuous`. A `Periodic` item is further qualified with a cadence of `Annual`, `Semi-Annual`, `Quarterly`, `Monthly`, or `Event-Driven`. The last covers the trigger-based review patterns already used throughout the outline, such as an ITCSC update that occurs on system change rather than on a fixed calendar.
- **Level of Effort** is rated `Low`, `Moderate`, `High`, or `Extensive`, reflecting engineering and labor intensity independent of calendar time. The scale is qualitative by choice, rather than numeric story-point-style estimation, because when this framework is populated the SETA ISSE is triaging effort across hundreds of items at a planning level, not doing sprint-level estimation.
- **Cost** uses the same four-tier scale as Level of Effort, assessed separately for `One-Time (implementation/capital)` and `Recurring (licensing/operational)` costs, since many items, particularly tooling and vault/HSM services, carry an ongoing cost distinct from their initial build-out.
- **Time Estimation** is a calendar-time bucket: `Immediate (<1 sprint)`, `Short-term (1–3 months)`, `Medium-term (3–6 months)`, or `Long-term (6+ months)`. It is independent of Level of Effort, since a task can be high-effort but fast when enough people are assigned, or low-effort but slow because of approval bottlenecks.
- **Supplemental Guidance** is optional free text for implementation notes, caveats, or references that do not belong in the Description field itself.

### 9.3 The Implementation Schedule (Future Work)

Implementation Schedule is not a per-item field. It is a program-level phasing and roadmap view, built from the metadata above, particularly Maturity Model and Time Estimation, once the SETA ISSE has populated the schema across the outline's tailored items. It addresses the "hundreds of mandatory items" manageability problem raised in the Maturity Model discussion above. Rather than artificial maturity sub-tiers, a populated Implementation Schedule breaks each maturity tier into concrete, sequenced waves informed by real effort and time estimates. It is proposed as a separate appendix rather than part of this schema, because a phasing view is a derived, program-specific artifact rather than an intrinsic property of any single leaf item.

---

## 10. References

This framework is grounded in, and aligned with, the following external standards, frameworks, and reference documents:

- **JSIG**: the Joint Special Access Program (SAP) Implementation Guide, the requirements framework this design tailors for national security systems (Section 2, Section 6.1).
- **NIST SP 800-53**: Security and Privacy Controls for Information Systems and Organizations, the control catalog underlying the Control Mapping Methodology (Section 8).
- **FIPS 199**: Standards for Security Categorization of Federal Information and Information Systems, defining the Low, Moderate, and High impact levels reused by the Security Impact metadata field and the outline's `security categorization` item.
- **CNSSI 1253**: Committee on National Security Systems Instruction 1253, the national security systems categorization and control-baseline standard, complementing FIPS 199.
- **NIST CSF**: the NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover core functions). POMAV's Operate pillar (Detect, Respond, Recover) mirrors three of its five core functions, and the FSSDF/POMAV relationship is itself modeled on CSF's framework and core-functions relationship (Section 6.5).
- **OSCAL**: the Open Security Controls Assessment Language, NIST's machine-readable format for ATO artifacts, underlying the framework's doc-as-code and GRC engineering automation (Section 7.4).
- **DoW Zero Trust Strategy and Reference Architecture**: the DoW-wide zero trust adoption strategy that the Protect pillar ("Zero Trust Protections") is aligned with (Section 6.2).
- **DoW Enterprise DevSecOps Reference Design**: DoW's reference architecture for secure software delivery pipelines, informing the application and model pillars' development/CI, testing/CD, and CCTF categories.
- **Microsoft Cloud Security Benchmark (MCSB) v2**: cloud security control benchmark guidance that this framework's baseline configuration and hardening controls are based on.
- **MLSecOps Whitepaper**: `OpenSSF_MLSecOps_Whitepaper.pdf` (OpenSSF), reference material informing the `model` pillar's ML/AI security controls.

---

## 11. Terminology and Acronyms

- **ATO**: Authority to Operate (compliance artifact, lives under Compliance).
- **ConMon**: Continuous Monitoring (compliance activity, feeds Risk decisions).
- **CSRMC**: DoW's evolution of RMF, emphasizing continuous authorization over point-in-time ATOs.
- **DCO**: Defensive Cyber Operations (established DoW doctrine).
- **POA&M**: Plan of Action and Milestones (primarily Risk, straddles Compliance).
- **SAR**: Security Assessment Report (primarily Risk).
- **SCRM**: Supply Chain Risk Management (sub-domain under Manage → Governance).
- **SSP**: System Security Plan (Compliance artifact).
