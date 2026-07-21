# Full Stack Security Design Framework (FSSDF)

## Introduction

---

## 1. Introduction and Purpose

### 1.1 What the FSSDF Is

The Full Stack Security Design Framework (the FSSDF) is a security implementation framework built for DoD programs. It exists to close a specific and recurring gap in the security engineering lifecycle: the space between *what a program is required to do* — as established by JSIG — and *how that requirement becomes an actual, buildable security architecture*. JSIG tells a program what outcomes it must achieve and what evidence it must produce to demonstrate an acceptable security posture. It does not, by design, tell an ISSE SETA how to architect a zero trust identity platform, how to structure a machine learning training pipeline so that it resists data poisoning, or how to phase a supply chain risk management capability into an issue tracker. That translation — from tailored requirement to implementable architecture — is the FSSDF's job, and it is performed by the ISSE SETA.

The FSSDF is organized around **POMAV**, its operational implementation model. The relationship between the two is intentionally analogous to the relationship between the NIST Cybersecurity Framework (CSF) and its core functions: the FSSDF is the governing framework document, the *what* — the named pillars, sub-domains, and the philosophy that holds them together. POMAV is the operational implementation model that realizes it, the *how* — the concrete hierarchy of categories, subcategories, items, and tasks that an ISSE SETA can tailor into a program-specific architecture. A reader should think of the FSSDF as the constitution and POMAV as the government it establishes: one defines the shape and intent, the other does the governing.

### 1.2 Why a Framework, and Why Now

The word "framework" here is a deliberate choice, not a stylistic one. A guide is advisory — it offers suggestions a team may or may not adopt, and its absence of structure means two programs following the "same" guide can produce meaningfully different architectures. A framework, by contrast, implies structure and standards: a fixed hierarchy, a consistent vocabulary, and a set of conventions that hold across every pillar and every category, so that two ISSE SETAs tailoring the FSSDF for two different programs produce architectures that are recognizably the same shape, even when the underlying technology stacks differ. This matters most acutely in DoD programs, where security architecture decisions are inherited, audited, transferred between contractors, and re-assessed across a program's lifetime — a guide's informality does not survive that kind of scrutiny, but a framework's structure does.

The need for the FSSDF specifically — rather than simply working from JSIG directly — comes from a structural mismatch. JSIG is organized around control families and assessment procedures; it is, by necessity, exhaustive and control-centric rather than architecture-centric. An ISSE SETA handed a tailored control set and told "go implement this" has to do an enormous amount of unstated interpretive work: grouping related controls into coherent subsystems, deciding what a "reasonable" implementation looks like across cloud, on-premises, and cyber-physical environments, and figuring out how automation and posture visualization — capabilities no single control family owns — get built in. The FSSDF does that interpretive work once, centrally, so that it does not have to be redone independently by every program that inherits the same underlying requirements.

### 1.3 Scope and Durability

The FSSDF is scoped by **content** rather than by audience. This is a subtle but consequential design decision. A framework scoped by audience (for example, one written specifically "for Program X" or "for cloud-native SWP programs") inherits an expiration date: the day its named audience changes, the framework's authority is unclear, and someone has to decide whether it still applies. A framework scoped by content — organized around *what kind of security architecture problem is being solved*, independent of who is solving it — remains applicable as long as the underlying problem exists. The FSSDF's audience is established in its purpose statement (the ISSE SETA, tailoring requirements into an implementation) rather than in its title, which keeps the FSSDF name and acronym stable and reusable across programs, rather than tied to any one of them.

This scoping choice is also why the FSSDF is deliberately silent on specific tools, vendors, or products. The outline itself is written in vendor-agnostic language throughout — a control is described by what it does ("secrets vault access policy configuration"), not by which commercial product happens to implement it. Tool and product selection is explicitly a downstream concern, handled in the Implementation Plan (see Section 2.1), precisely so that the FSSDF's architecture does not need to be rewritten every time a program changes cloud providers, swaps a SIEM vendor, or migrates its secrets management platform.

---

## 2. Relationship to the System Development Lifecycle and JSIG

### 2.1 Position in the Security Design Process

The FSSDF occupies a specific, deliberately narrow position in the security engineering lifecycle — between the requirements phase and the implementation phase:

**Requirements Framework (JSIG) → FSSDF (design is tailored by the ISSE SETA) → Implementation Plan (tools are selected and implementation is finalized, by the ISSE SETA in coordination with performer engineers)**

This three-stage pipeline is the single most important structural fact about the FSSDF, because it defines what the FSSDF is responsible for and, equally importantly, what it is not, and it defines who does the work at each stage. The Requirements Framework stage establishes *what* must be true of the system — its control baseline, its categorization, its assessment obligations — as scoped and tailored by the Authorizing Official (AO) under JSIG. The ISSE SETA takes that AO-scoped requirement set and tailors the FSSDF against it, producing a program-specific security architecture: a structured hierarchy of pillars, categories, and concrete deliverables that, taken together, satisfy the tailored requirement set. The ISSE SETA then works with performer engineers to carry that tailored architecture into the Implementation Plan — selecting the actual tools, cloud services, or on-premises products, and sequencing rollout to the program's specific constraints.

Each of these three stages is authored, maintained, and versioned independently, and each has a different owner. Conflating them — for example, trying to make the FSSDF specify actual products, or trying to make JSIG specify architecture rather than outcomes — collapses a division of labor that exists precisely because these are different kinds of work, done by different roles, on different timelines.

### 2.2 Relationship to JSIG

The FSSDF is authored by the ISSE SETA, who translates the requirements JSIG establishes — as scoped by the AO — into this implementable architecture, tailoring it to their specific program. In practice, "as scoped by the AO" is doing real work in that sentence: the same underlying NIST SP 800-53 control catalog, categorized and tailored under CNSSI 1253, produces different tailored baselines depending on system categorization, applicable SAP-specific overlays, and AO risk-acceptance decisions, and the FSSDF's architecture is built to accommodate that variability rather than assume a single fixed baseline. Section 8 (Control Mapping Methodology) describes in detail how a given AO-tailored control set is mapped onto the FSSDF's leaf items.

This is a deliberate design choice: a framework that needed a different shape depending on which requirements a given program's AO had tailored would not be durable in the sense described in Section 1.3. The FSSDF's structure holds without modification regardless of how JSIG's tailoring and overlay decisions land for a given program — that variability is absorbed entirely by the Control Mapping Methodology, not by the FSSDF's own pillar/category structure.

### 2.3 What the FSSDF Is Not

The FSSDF is **not** the JSIG requirements traceability artifact. Each FSSDF leaf item does record which NIST SP 800-53 control(s) it addresses — that mapping is defined in Section 8 and is a real, load-bearing part of the framework — but this reflects *design intent*, not *compliance evidence*. Knowing that a given leaf item is intended to satisfy control `AC-2(1)` tells the ISSE SETA and performer engineers what to build; it does not, by itself, constitute the implementation narrative, assessment result, or continuous monitoring status that demonstrates the control is actually implemented and operating effectively. Those artifacts — the formal, evidentiary record — are produced and maintained separately, and the FSSDF's role stops at the boundary of architecture.

The FSSDF is also not the Implementation Plan. Tool and product selection, environment-specific tailoring, sequencing, and rollout planning happen downstream of the FSSDF, once the ISSE SETA has tailored the framework and defined *what* needs to be built. This separation is what allows the FSSDF's architecture to remain stable even as a program's specific technology choices evolve.

### 2.4 Boundary with Personnel and Physical Security

Personnel and physical security — facility access, environmental controls, background investigation and clearance management, and the insider threat program — are intentionally out of scope for the FSSDF. Under JSIG, those control families are owned by the Program Security Officer (PSO), a role and responsibility structure distinct from the ISSM/ISSE information system security scope the FSSDF covers. This is not an oversight or a gap in coverage; it is a deliberate boundary that keeps the FSSDF focused on the technical and process controls an ISSE SETA is actually positioned to design, rather than duplicating a security discipline that already has its own owner, its own lifecycle, and its own evidentiary requirements.

---

## 3. Intended Audience and How to Use This Framework

### 3.1 Who Uses the FSSDF

The FSSDF's primary audience is the ISSE SETA. It is the ISSE SETA who reads the framework, tailors its pillars, categories, and leaf items against a specific program's AO-scoped JSIG requirements, and produces a program-specific security architecture from it. The ISSE SETA then works with performer engineers — the individuals and teams responsible for actually building the systems the program's requirements govern — to carry that tailored architecture into the Implementation Plan: a concrete, mechanical translation of the tailored leaf items into issue-tracker epics, stories, and tasks. Performer engineers are the FSSDF's secondary, downstream audience; they engage with the framework's output (the tailored architecture) in collaboration with the ISSE SETA, rather than tailoring the framework directly themselves.

### 3.2 Reading the Outline: Hierarchy and Structure

The outline is organized as a fixed hierarchy:

```
pillar (Protect / Operate / Manage)
  category
    subcategory
      item (leaf)
        task
```

which maps directly to a generic issue-tracker hierarchy (`initiative > epic > story > task`) common to Jira, Azure DevOps, Linear, GitLab, and comparable tools. This mapping is intentional and exact: a pillar becomes an initiative, a category becomes an epic, a subcategory groups related stories, an item (leaf) becomes a story, and its tasks become the story's tasks.

A critical reading convention governs every category and subcategory name in the outline: these names are **lifecycle-phase labels**, not literal manifests of their contents. A category named "development and continuous integration" mirrors the industry CI/CD lifecycle convention — it does not mean that only CI-tool-sounding items belong underneath it, and a reader should not expect every child item to literally describe continuous integration. The concrete, implementable controls and deliverables live at the leaf (item/task) level, never in the parent category name. This convention exists because forcing every category name to be a literal, exhaustive summary of its children would either produce unreadably long category names or artificially fragment related work across categories that should stay together for lifecycle-stage coherence. An ISSE SETA who over-indexes on category names — assuming, for example, that a "continuous training" category in the `model` pillar can only contain retraining-schedule content — will misread the outline; the category name orients the reader to *when in the lifecycle* this work happens, not to *what* the work is.

### 3.3 Annotation Conventions

Two distinct annotation conventions appear throughout the outline, and they are not interchangeable:

**Cross-pillar and cross-layer relationships** are called out inline with narrative parenthetical annotations — for example, `data provenance verification (inherited from data pillar)` under the `model` pillar, or `secrets vault monitoring and threat detection (vault-infrastructure layer; complements identity pillar secrets consumption/rotation monitoring)` under the `data` pillar. This convention exists to solve a specific recurring problem: many real security capabilities are legitimately layered across more than one pillar (a secrets-vault monitoring capability, for instance, has both an infrastructure layer owned by the data pillar and a consumption/rotation layer owned by the identity pillar), and without an explicit annotation, a reader encountering the same-sounding capability twice would reasonably conclude it was duplicated by mistake. The annotation makes the relationship explicit — this item either inherits from, complements, or is distinct from a related item elsewhere — so that legitimate layering is preserved without silent duplication.

**Cross-cutting capability tags** — a trailing `[A]` (Automate) or `[V]` (Visualize) — are appended directly to the text of leaf items and tasks that embody one of the FSSDF's two cross-cutting capabilities (see Section 4.3). This is a categorically different convention from the narrative annotations above, and the two should never be conflated: a narrative annotation describes a *relationship between two items*; a bracket tag describes a *property of one item* — namely, that the item is an instance of automation or visualization work. Per POMAV's design, Automate and Visualize never receive their own initiatives, epics, or stories; they are always expressed as tags on existing items, or as new tasks added to existing stories. The criteria for applying `[A]` are deliberately broad and substance-based: any pipeline-integrated, tool-driven scan, gate, check, or automated-enforcement action that replaces manual human review or effort qualifies, whether or not the item's own wording literally contains the word "automated" — a SAST scan wired into a CI pipeline is Automate even though its name is just "SAST tool integration into CI pipeline." Human-led activities are deliberately excluded even when adjacent to automated ones: penetration testing and red-team exercises do not receive `[A]`, because the point of the tag is to mark where engineering discipline has replaced manual labor, not to mark every security activity that happens to occur within an automated pipeline. The `[V]` criterion is narrower and wording-based: it applies only where an item explicitly produces a dashboard, view, or visualization artifact.

### 3.4 From Tailored Architecture to Implementation Plan

The practical workflow the FSSDF is built to support is straightforward: the ISSE SETA tailors the relevant pillars and categories against the program's AO-scoped requirements, then works with performer engineers to import each tailored leaf item as a story (and its tasks as the story's tasks) into an issue tracker as part of the Implementation Plan. Once the Item Metadata Methodology (Section 9) has been populated for a given item, its metadata fields are carried across as structured issue-tracker fields (labels, custom fields, or their tool's equivalent) rather than left embedded in prose. This is why several of the schema's design choices — the `[A]`/`[V]` tag's promotion to a first-class metadata field, in particular — exist specifically to survive that import step cleanly.

---

## 4. The POMAV Model

### 4.1 Why POMAV

POMAV consists of five domains — three foundational pillars and two cross-cutting capabilities. All five are deliberately named as verbs (Protect, Operate, Manage, Automate, Visualize) rather than nouns, a choice that keeps the model action-oriented and practitioner-facing: an ISSE SETA or performer engineer reading "Protect" or "Detect" immediately understands it as something to *do*, not merely a category to file work under. This verb-first design is also what allows POMAV to read coherently at every level of the hierarchy — a pillar is a verb, and the categories beneath it describe how that verb gets executed across a lifecycle.

The three-plus-two structure (three foundational pillars, two cross-cutting capabilities) exists because not every security function fits naturally into a single pillar. Protect, Operate, and Manage are foundational because they map to genuinely distinct phases of a security program's operation — building defenses, running real-time defensive operations, and governing the program that does both. Automate and Visualize are structurally different: they are not phases, they are engineering disciplines and capabilities that apply *across* all three foundational pillars simultaneously. Forcing Automate or Visualize into one of the three foundational pillars would have been possible but wrong — it would have implied, incorrectly, that automation is somehow more relevant to (say) Manage than to Protect or Operate, when in reality a CI/CD pipeline's automated SAST gate (Protect/Application) and a SOAR playbook's automated containment action (Operate/Respond) are both equally genuine instances of the same underlying engineering discipline.

### 4.2 Foundational Pillars

**P — Protect → Zero Trust Protections.** Protect encompasses the technical controls and security architecture necessary to defend DoD cloud, on-premises, and cyber-physical systems and data. It is named for, and explicitly aligned with, DoD's zero trust strategy: the operating assumption throughout Protect's sub-domains is that no user, device, or system component is implicitly trusted by virtue of network location, and every one of Protect's six sub-domains (Section 5.1) exists to enforce and verify that assumption in a different technical dimension.

**O — Operate → Defensive Cyber Operations.** Operate encompasses the real-time security functions necessary to maintain awareness of, and respond to, threats across the program once Protect's defenses are in place. Where Protect is fundamentally about prevention and architecture, Operate is fundamentally about the ongoing operational discipline of watching for failure, responding when it occurs, and restoring normal operation afterward — the Detect/Respond/Recover cycle described in Section 5.2.

**M — Manage → Mission Assurance Management.** Manage encompasses the governance, risk, and compliance functions necessary to design, oversee, and continuously improve the security program as a whole. Manage is the pillar that answers a different kind of question than Protect or Operate — not "how do we defend this system" or "how do we respond to this incident," but "how do we know the whole program is actually working, and who is accountable for deciding what 'working' means." Its name intentionally invokes DoD's Information Assurance (IA) heritage and institutional weight (Section 6.4), positioning governance/risk/compliance not as bureaucratic overhead but as a mission-assurance function in its own right.

### 4.3 Cross-Cutting Capabilities

**A — Automate → Program Engineering Automation.** Automate applies engineering discipline across all three foundational pillars: scripting, tooling, pipelines, and engineering practices — including GRC engineering, doc-as-code, and policy-as-code (Section 7) — that eliminate manual effort, enforce consistency, and let the program operate at scale. The underlying philosophy is that a security program built and maintained as an engineered system will be more consistent, more auditable, and more scalable than one built and maintained through ad hoc manual processes, and that this is true whether the "system" in question is a CI/CD pipeline's SAST gate, a SOAR platform's containment playbook, or a GRC team's policy-as-code repository.

**V — Visualize → Security Posture Visualization.** Visualize surfaces the status, health, and posture of all three foundational pillars in a consumable, actionable form. Through dashboards, metrics, and reporting, it gives program leadership and stakeholders continuous situational awareness across Zero Trust Protections, Defensive Cyber Operations, and Mission Assurance Management, enabling informed decision-making and — critically — timely identification of gaps *before* they mature into realized risks rather than after.

Automate and Visualize are cross-cutting because they serve all three foundational pillars equally rather than belonging to any one of them. This equal-service property is precisely what disqualifies them from becoming a fourth and fifth foundational pillar in their own right, and precisely why POMAV expresses them instead as tags on, and tasks within, existing pillar content (Section 3.3).

---

## 5. Pillar Sub-Domains In Depth

Each foundational pillar is composed of core sub-domains, which correspond directly to the categories of the outline. This section discusses each sub-domain's purpose and its relationship to its siblings.

### 5.1 Protect (Zero Trust Protections)

Protect's six sub-domains collectively cover the full technical surface a zero trust architecture must defend:

- **Identity** ensures only authorized users and devices can access systems and resources. Identity is, in a meaningful sense, the anchor sub-domain of zero trust: nearly every other Protect sub-domain either consumes an identity assertion (network access control validating device identity, application authentication flows, data access control tied to user entitlement) or exists to protect identity infrastructure itself.
- **Endpoint** secures the devices and platforms that users and systems rely on to operate — the physical and virtual compute surface where identity assertions are exercised and where attacks most often land first.
- **Network** controls the flow of data and limits exposure across system boundaries, providing the segmentation and boundary-enforcement layer that contains an endpoint or identity compromise from spreading laterally.
- **Application** ensures software is developed, deployed, and maintained securely — extending zero trust principles into the CI/CD pipeline itself, so that the software supply chain producing a system's applications is held to the same trust-verification standard as the runtime environment.
- **Model** ensures machine learning systems are developed, deployed, and maintained securely, extending the same development-lifecycle security discipline established for conventional application software to ML-specific risks (data poisoning, model extraction, adversarial inputs) that a conventional application security program does not natively cover.
- **Data** ensures sensitive information is protected at rest, in transit, and in use — the sub-domain every other Protect sub-domain ultimately exists to defend, since identity, endpoint, network, application, and model controls all exist, in the final analysis, to prevent unauthorized access to or disclosure of data.

### 5.2 Operate (Defensive Cyber Operations)

Operate's three sub-domains form a deliberate operational sequence:

- **Detect** identifies anomalous activity, indicators of compromise, and control failures as they occur — the sub-domain responsible for converting Protect's defensive posture into active situational awareness, through telemetry, SIEM correlation, and both signature-based and behavioral detection.
- **Respond** executes coordinated response actions to contain, investigate, and neutralize threats before they impact mission capability — taking Detect's findings and converting them into concrete containment, eradication, and coordination actions.
- **Recover** returns affected systems and capabilities to a known good state following a security incident, minimizing mission disruption and ensuring continuity of operations — the sub-domain that closes the loop, restoring the system to the defended baseline Protect originally established.

This Detect/Respond/Recover sequence is also the FSSDF's most direct point of alignment with the NIST Cybersecurity Framework, mapping to three of its five core functions (Section 6.5).

### 5.3 Manage (Mission Assurance Management)

Manage's three sub-domains cover the oversight functions that make Protect and Operate accountable and continuously improving, rather than static:

- **Governance** establishes the policies, architecture, and organizational structures that define how the program is designed and who is accountable for security decisions — the sub-domain that makes Protect and Operate's technical decisions traceable to an actual accountable authority, rather than implicit engineering convention. Supply Chain Risk Management (SCRM) sits here, under Manage → Governance, as a sub-domain of third-party and supply chain governance.
- **Risk** analyzes threats and vulnerabilities, processes findings from across the program, makes informed risk decisions, and drives remediation of identified gaps — the sub-domain that converts Detect's and Governance's raw findings into prioritized, resourced remediation work.
- **Compliance** continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to demonstrate that requirements are being met on an ongoing basis — the sub-domain that produces the evidentiary record referenced throughout Section 2.3 and Section 8.4.

---

## 6. DoD Alignment

The FSSDF is deliberately positioned to align with, rather than compete against, existing DoD doctrine and initiatives:

### 6.1 JSIG

The FSSDF's requirements-framework relationship is described in depth in Section 2; this alignment note exists simply to place JSIG among the framework's broader DoD alignment points. The FSSDF's scoping deliberately carves out the personnel/physical security boundary (Section 2.4) precisely because JSIG's PSO-owned control families need to remain separable from the ISSM/ISSE-owned scope the FSSDF covers.

### 6.2 Zero Trust

Protect is explicitly named and structured around DoD's zero trust strategy and reference architecture (Section 4.2); Identity, Endpoint, Network, Application, Model, and Data are not an arbitrary six-way split but a direct mapping onto the technical pillars a zero trust architecture must address.

### 6.3 CMMC

The FSSDF's structure — particularly its Maturity Model metadata field's tiered mandatory/recommended/optimal classification (Section 9) — is designed to be compatible with CMMC's tiered maturity-level philosophy, even though the FSSDF's tiers are defined relative to ATO requirements rather than CMMC's specific level definitions.

### 6.4 CSRMC

The framework aligns with CSRMC, DoD's evolution of the RMF process toward continuous authorization over point-in-time Authority to Operate (ATO) decisions. This alignment is not cosmetic: the FSSDF's ConMon Activity metadata field (Section 9) — which classifies every leaf item as One-Time, Periodic, or Continuous — exists specifically to let a program distinguish which parts of its architecture are genuinely amenable to continuous authorization and which remain point-in-time implementation events, a distinction CSRMC's continuous-authorization model depends on being able to make.

### 6.5 NIST CSF Mapping

Detect, Respond, and Recover — Operate's three sub-domains — map directly to three of the NIST Cybersecurity Framework's five core functions, and the FSSDF/POMAV relationship itself (Section 1.1) is deliberately modeled on the CSF/core-functions relationship, giving stakeholders already fluent in CSF a familiar structural analogy to reason from.

Beyond these specific alignments, Defensive Cyber Operations (DCO) — Operate's overarching name — aligns with existing DoD doctrine, and Mission Assurance — Manage's overarching name — carries DoD institutional weight inherited from the Information Assurance (IA) tradition, both deliberate naming choices intended to connect the FSSDF's structure to vocabulary DoD stakeholders already recognize and trust.

---

## 7. GRC Engineering

GRC Engineering is a cross-cutting discipline within FSSDF/POMAV, living under Program Engineering Automation (Automate) and applied primarily to Mission Assurance Management (Manage), though — like Automate generally — it touches all three foundational pillars. It represents the application of software-engineering discipline to governance, risk, and compliance work that has historically been done manually.

### 7.1 Doc-as-Code

Doc-as-code treats policies, procedures, and compliance documentation like code: stored in version control, reviewed via pull requests, and versioned and deployed through CI/CD pipelines. The practical effect is that a policy change goes through the same review discipline, audit trail, and rollback capability as a code change, rather than living as an unreviewed document edited in place.

### 7.2 Policy-as-Code

Policy-as-code translates governance requirements into machine-enforceable rules embedded directly in CI/CD pipelines and infrastructure — the mechanism by which a governance decision (for example, "all container images must be signed before deployment") becomes an automated, unbypassable pipeline gate rather than a policy statement that depends on manual enforcement.

### 7.3 Bootstrapping

Bootstrapping refers to standing up the GRC infrastructure and architecture itself — the initial engineering work of building the doc-as-code repositories, policy-as-code engines, and automation pipelines that the rest of GRC Engineering's practices depend on.

### 7.4 OSCAL Automation

OSCAL automation refers to generating machine-readable ATO artifacts, using NIST's Open Security Controls Assessment Language, for FedRAMP/DoD compliance. This is the specific mechanism referenced by the Item Metadata Methodology's SSP and SCTM automation tasks (Section 9): rather than authoring System Security Plans and Security Controls Traceability Matrices as static prose documents, OSCAL automation lets those artifacts exist as structured, machine-readable data that can be validated, diffed, and regenerated programmatically.

---

## 8. Control Mapping Methodology

### 8.1 Overview and Rationale

Every leaf item and task in the outline is, by design, traceable to the NIST SP 800-53 control catalog. This section defines how that mapping is performed. It is important to state up front what this methodology is and is not: it complements, but does not replace, the separately-maintained JSIG traceability artifact, which remains the system of record for compliance evidence. The rationale for including a control-mapping methodology at all — after initially scoping it out of the FSSDF entirely — is that an ISSE SETA tailoring an implementation genuinely needs to know *which controls a given design decision is meant to satisfy* in order to make sound architecture choices; deferring that knowledge entirely to a separate traceability artifact maintained on a different cadence would have left the FSSDF's own leaf items architecturally directionless.

### 8.2 The Mapping Process

The mapping proceeds through a defined sequence:

1. **Baseline Selection.** The system's security categorization — established under FIPS 199 / CNSSI 1253 impact-level determination, and captured in the outline's `security categorization` item — determines the applicable NIST SP 800-53 control baseline: Low, Moderate, or High.
2. **Tailoring.** The AO-approved tailoring and any applicable SAP-specific overlays are applied to that baseline under JSIG, producing the tailored control set the FSSDF's leaf items must collectively satisfy.
3. **Control-to-Item Mapping.** Each control and applicable control enhancement in the tailored set is mapped to one or more outline leaf items that implement it, using standard 800-53 notation (`AC-2`, `AC-2(1)`, `SC-13`, and so on). The mapping is not required to be one-to-one in either direction: a single leaf item may satisfy multiple controls at once (a centralized secrets vault access policy, for instance, plausibly touches several access-control and audit-related controls simultaneously), and a single control may require multiple leaf items — potentially spanning multiple pillars — to be fully satisfied.
4. **Full vs. Partial Satisfaction.** Each mapping is annotated `(full)` or `(partial)`, indicating whether the leaf item, on its own, fully satisfies the control or only contributes toward satisfying it. This distinction matters for downstream traceability: a control satisfied entirely by partial contributions from several leaf items needs all of those items tracked together to demonstrate full satisfaction.
5. **Gap Identification.** A tailored control with no corresponding leaf item anywhere in the outline represents a genuine framework gap. That gap is resolved one of two ways: either a new leaf item is added to the outline to close it, or the control is explicitly noted as addressed outside the FSSDF's scope entirely — the clearest example being personnel/physical controls, which are owned by the PSO under JSIG (Section 2.4) rather than by any FSSDF pillar.

### 8.3 Worked Example

Consider a control such as `AC-2(1)` (automated system account management). Under the Control Mapping Methodology, the ISSE SETA would first confirm `AC-2(1)` is present in the program's tailored baseline (Step 1–2), then identify which outline leaf item(s) implement automated account management — plausibly the identity pillar's account lifecycle and identity data quality items, which cover authoritative source synchronization and deprovisioning-on-termination automation. If that leaf item's scope fully covers the control's requirement, it is annotated `AC-2(1) (full)`; if it only covers, say, the deprovisioning half of the control's intent and a separate item handles provisioning, both items would be annotated `(partial)` and tracked jointly.

### 8.4 Design Intent vs. Compliance Evidence

The mapping recorded through this methodology establishes which controls a design decision is *intended to address* — that is its entire and complete purpose. It does not, and is not meant to, substitute for the formal implementation statements, assessment evidence, or continuous monitoring records that demonstrate a control is *actually* implemented and operating effectively; those remain the responsibility of the separately-maintained JSIG traceability artifact and the outline's own `security controls traceability matrix (sctm)` item, which reconciles the FSSDF's design-level mapping against the System Security Plan as evidentiary traceability. Confusing the two — treating a Control Mapping Methodology entry as if it were itself compliance evidence — would defeat the purpose of keeping the FSSDF architectural rather than evidentiary (Section 2.3).

---

## 9. Item Metadata Methodology

### 9.1 Why Structured Metadata

Every leaf item and task, once carried into an issue tracker as an epic/story/task as part of the Implementation Plan, is expected to carry a defined set of metadata fields. The purpose of formalizing this schema — rather than leaving each ISSE SETA to invent their own ad hoc fields — is the same durability argument made in Section 1.3: a consistent, structured schema is what lets metadata survive the transition from this document's prose into a real issue tracker's labels and custom fields, and lets two different programs' tailored instances of the FSSDF remain comparable to one another.

### 9.2 Field-by-Field Discussion

- **Description** is free text: a concise statement of what the item requires, beyond what its title alone conveys.
- **NIST Control Mapping** records the control(s) and control enhancement(s) this item addresses, per the Control Mapping Methodology (Section 8) — for example, `AC-2(1) (full)`, `SC-28 (partial)`.
- **Control Type** classifies the item as `Technical` (enforced by a system), `Process` (a workflow or procedure performed by people), or `Documentation` (an artifact or record requirement) — a classification that determines, in practice, what kind of evidence an assessor should expect to see for this item.
- **Cross-Cutting Capability** formalizes the `[A]`/`[V]` tagging convention (Section 3.3) as a structured field — `Automate`, `Visualize`, or `None` — so that the tag survives import into an issue tracker as a proper label rather than staying embedded in prose.
- **Deployment Type** records which environment(s) the item applies to — `Cloud`, `On-Premises`, `Hybrid`, `Cyber-Physical System (OT/ICS)`, or `Air-Gapped/Isolated` — since a program is very unlikely to need every leaf item in every environment it operates, and this field lets the ISSE SETA and performer engineers filter the outline down to what actually applies to their deployment footprint.
- **Affected Components** records which technical surfaces the item touches — compute, storage/database, network infrastructure, identity platform, endpoint/workstation, application/API, ML model/artifact, or OT/ICS device — supporting the same kind of filtering, at a finer grain, as Deployment Type.
- **Security Impact** is rated `Low`, `Moderate`, or `High`, deliberately reusing the same FIPS/CIA impact-level language established by the outline's `security categorization` item, and deliberately held at three tiers rather than matched to Level of Effort/Cost's four-tier scale, precisely so that it stays aligned with the actual FIPS 199 standard it borrows from rather than inventing a level FIPS 199 doesn't recognize.
- **Maturity Model** classifies an item as `Level 1 (Mandatory — required for ATO)`, `Level 2 (Recommended — strengthens ATO posture)`, or `Level 3 (Optimal — best practice, beyond minimum ATO requirements)`. This scale is deliberately kept at three tiers rather than expanded to make large numbers of mandatory items feel more incrementally achievable — that incremental-achievability problem is real, but it is solved by the Implementation Schedule (Section 9.3), not by inventing intermediate maturity tiers that would blur the fundamentally binary-ish question a maturity tier is answering ("is this required for ATO or not").
- **ConMon Activity** classifies an item as `One-Time`, `Periodic`, or `Continuous`. When `Periodic`, the item is further qualified with a cadence — `Annual`, `Semi-Annual`, `Quarterly`, `Monthly`, or `Event-Driven` — the last of which covers trigger-based review patterns already used throughout the outline, such as an ITCSC update that occurs "on system change" rather than on a fixed calendar.
- **Level of Effort** is rated `Low`, `Moderate`, `High`, or `Extensive`, reflecting engineering/labor intensity independent of calendar time — a deliberately qualitative scale, chosen over numeric story-point-style estimation, because at the point this framework is populated, the ISSE SETA is triaging effort across hundreds of items at a planning level, not doing sprint-level estimation.
- **Cost** uses the same four-tier scale as Level of Effort, assessed separately for `One-Time (implementation/capital)` and `Recurring (licensing/operational)` costs, since many items — particularly tooling and vault/HSM services — carry an ongoing cost distinct from their initial build-out.
- **Time Estimation** is a calendar-time bucket — `Immediate (<1 sprint)`, `Short-term (1–3 months)`, `Medium-term (3–6 months)`, or `Long-term (6+ months)` — deliberately independent of Level of Effort, since a task can be high-effort but fast with enough people assigned, or low-effort but slow due to approval bottlenecks.
- **Supplemental Guidance** is optional free text for implementation notes, caveats, or references that do not belong in the Description field itself.

### 9.3 The Implementation Schedule (Future Work)

Implementation Schedule is deliberately *not* a per-item field. It is a planned, program-level phasing and roadmap view, to be built from the metadata above — particularly Maturity Model and Time Estimation — once the ISSE SETA has populated the schema across the outline's tailored items. Its purpose is to solve the "hundreds of mandatory items" manageability problem referenced in the Maturity Model discussion above: rather than inventing artificial maturity sub-tiers, a populated Implementation Schedule breaks each maturity tier into concrete, sequenced waves informed by real effort and time estimates. It is proposed as a separate appendix, not part of this schema, because a phasing view is inherently a derived, program-specific artifact rather than an intrinsic property of any single leaf item.

---

## 10. References

This framework is grounded in, and aligned with, the following external standards, frameworks, and reference documents:

- **JSIG** — the Joint Special Access Program (SAP) Implementation Guide; the requirements framework this design tailors for national security systems (Section 2, Section 6.1).
- **NIST SP 800-53** — Security and Privacy Controls for Information Systems and Organizations; the control catalog underlying the Control Mapping Methodology (Section 8).
- **FIPS 199** — Standards for Security Categorization of Federal Information and Information Systems; defines the Low/Moderate/High impact levels reused by the Security Impact metadata field and the outline's `security categorization` item.
- **CNSSI 1253** — Committee on National Security Systems Instruction 1253; the national security systems categorization/control-baseline standard, complementing FIPS 199.
- **NIST CSF** — the NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover core functions); POMAV's Operate pillar (Detect/Respond/Recover) mirrors three of its five core functions, and the FSSDF/POMAV relationship is itself modeled on CSF's framework/core-functions relationship (Section 6.5).
- **OSCAL** — the Open Security Controls Assessment Language; NIST's machine-readable format for ATO artifacts, underlying the framework's doc-as-code/GRC engineering automation (Section 7.4).
- **DoD Zero Trust Strategy and Reference Architecture** — the DoD-wide zero trust adoption strategy that the Protect pillar ("Zero Trust Protections") is explicitly aligned with (Section 6.2).
- **DoD Enterprise DevSecOps Reference Design** — DoD's reference architecture for secure software delivery pipelines; informs the application and model pillars' development/CI, testing/CD, and CCTF categories.
- **Microsoft Cloud Security Benchmark (MCSB) v2** — cloud security control benchmark guidance this framework's baseline configuration and hardening controls are based from.
- **MLSecOps Whitepaper** — `OpenSSF_MLSecOps_Whitepaper.pdf` (OpenSSF); reference material informing the `model` pillar's ML/AI security controls.

---

## 11. Terminology and Acronyms

- **ATO** — Authority to Operate (compliance artifact, lives under Compliance).
- **ConMon** — Continuous Monitoring (compliance activity, feeds Risk decisions).
- **CSRMC** — DoD's evolution of RMF, emphasizing continuous authorization over point-in-time ATOs.
- **DCO** — Defensive Cyber Operations (established DoD doctrine).
- **POA&M** — Plan of Action and Milestones (primarily Risk, straddles Compliance).
- **SAR** — Security Assessment Report (primarily Risk).
- **SCRM** — Supply Chain Risk Management (sub-domain under Manage → Governance).
- **SSP** — System Security Plan (Compliance artifact).
