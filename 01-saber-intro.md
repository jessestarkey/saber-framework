# Introduction

## Overview

### Purpose

The Security Architecture & Baseline Engineering Reference (SABER) is a security architecture and design framework for DoW programs operating in Impact Level 5 (IL5), Impact Level 6 (IL6), and higher classification environments. It addresses a recurring gap in the security engineering lifecycle: the distance between what a program is required to do, as established by its authorization framework, and how that requirement becomes a buildable security architecture. That framework tells a program which outcomes it must achieve and which evidence it must produce to demonstrate an acceptable security posture. However, it does not tell a Program Management Office Information System Security Engineer (PMO ISSE) how to architect a zero trust identity platform, how to structure an AI training pipeline so that it resists data poisoning, or how to phase a supply chain risk management capability into an issue tracker. That translation, from tailored requirement to implementable architecture, is the PMO ISSE's work, and the SABER is the instrument for it.

Categorizing this document as a framework carries weight. A guide is advisory. It offers suggestions a team may or may not adopt, and its looseness means two programs following the same guide can produce meaningfully different architectures. A framework implies structure and standards: a fixed hierarchy, a consistent vocabulary, and a set of conventions that hold across every pillar and domain. Two PMO ISSEs applying the SABER to two different programs will produce architectures of recognizably the same shape, even when the underlying technology stacks differ. That property matters most in DoW programs, where security architecture decisions are inherited, audited, transferred between contractors, and re-assessed across a program's lifetime. A guide's informality does not survive that kind of scrutiny; a framework's structure does. The SABER performs the interpretive work of turning a control-centric requirement set into an architecture once, centrally, so that each program inheriting the same underlying requirements does not repeat it.

### Scope

This document is scoped by **content** rather than by audience. A framework scoped by audience, written for a named program or a particular class of program, inherits an expiration date. When its named audience changes, its authority becomes unclear, and someone must decide whether it still applies. A framework scoped by content, organized around the kind of security architecture problem being solved and independent of who solves it, remains applicable as long as that problem exists. The SABER establishes its audience in its purpose statement, the PMO ISSE tailoring requirements into a design, rather than in its title. The name and acronym therefore stay stable and reusable across programs instead of being tied to any one of them.

Two boundaries define what the SABER is not. First, it is **not** the requirements traceability artifact. Each SABER leaf outcome does record which NIST SP 800-53 control or controls it addresses, but that record expresses design intent rather than compliance evidence. Knowing that a leaf outcome is meant to satisfy control **AC-2(1)** tells the PMO ISSE and performer engineers what to build. It does not by itself constitute the implementation narrative, assessment result, or continuous monitoring status that demonstrates the control is implemented and operating effectively. Those artifacts, the formal evidentiary record, are produced and maintained separately, and the SABER's role ends at the boundary of architecture.

Second, the SABER is not the Security Implementation Plan. For the same reason it is scoped by content rather than audience, it names no specific tools, vendors, or products: a control is described by what it does, such as "secrets vault access policy configuration," not by the commercial product that happens to implement it. Tool and product selection, environment-specific tailoring, sequencing, and rollout planning all happen downstream, in the Security Implementation Plan, once the PMO ISSE has produced the program's tailored architecture and defined what needs to be built, so the SABER does not need rewriting when a program changes cloud providers, swaps a SIEM vendor, or migrates its secrets management platform. That separation lets the SABER's architecture stay stable while a program's specific technology choices evolve.

Personnel and physical security fall outside the SABER's scope. This includes facility access, SCIF construction and accreditation, TEMPEST and emanations review, environmental controls, background investigation and clearance management, and the insider threat program. Those control families belong to the program's personnel and physical security authority, the Program Security Officer (PSO) under JSIG, the Special Security Officer (SSO) for sensitive compartmented information, or the equivalent under the program's authorization framework, referred to throughout the SABER as the PSO. That role is distinct from the Information System Security Manager (ISSM) and ISSE information system security scope the SABER covers. The SABER does build the technical layer those programs rely on, such as user activity monitoring and behavior analytics in the Detection domain and the identity integration of physical access control; the programs themselves stay with the PSO. The exclusion is a boundary rather than a gap. It keeps the SABER focused on the technical and process controls a PMO ISSE is positioned to design, and it avoids duplicating a security discipline that already has its own owner, its own lifecycle, and its own evidentiary requirements.

The SABER maps to NIST SP 800-53 Revision 5 explicitly, and every control citation in it uses Rev 5 identifiers. Some of the authorization frameworks it serves were written against Revision 4, JSIG among them, so a program's baseline or overlay may name a control that Rev 5 withdrew, renumbered, or relocated into another family. The SABER does not carry Rev 4 identifiers alongside its own; reconciling a Rev 4-based requirement with the Rev 5 control the SABER cites is recorded in the program's separately maintained requirements traceability artifact.

### Audience

The SABER's primary audience is the PMO ISSE. The PMO ISSE reads the framework and maps its pillars, domains, and leaf outcomes against a specific program's requirements as approved by its Authorizing Official (AO), producing the program's Security Architecture and Design Document (SADD). The PMO ISSE then works with performer engineers, the individuals and teams who actually build the systems the program's requirements govern, to carry the SADD forward. Performer engineers are the framework's secondary, downstream audience. They engage with the framework's output, the SADD, in collaboration with the PMO ISSE rather than producing it themselves.

The SADD becomes the Security Implementation Plan once the PMO ISSE and performer engineers finalize the tool, product, and sequencing decisions the SADD defers: the actual tools, cloud services, or on-premises products that implement each outcome, environment-specific tailoring, and the order in which work rolls out. The Security Implementation Plan is a separate artifact from the SABER outline and from the SADD, not another name for the same content. Once it is finalized, its outcomes are imported as stories, and their activities as the stories' tasks, into an issue tracker; once the Outcome and Activity Metadata Methodology has been populated for a given outcome, its metadata fields are carried across as structured issue-tracker fields, whether labels, custom fields, or a given tool's equivalent, rather than left embedded in prose.

---

## Relationship to RMF

The SABER occupies a narrow position in the security engineering lifecycle, between the point where a program's requirements are selected and the point where they are implemented. The NIST Risk Management Framework (RMF) provides the recognizable scaffold for that position, shown in the RMF relationship diagram below:

```mermaid
%%| label: fig-rmf-relationship
%%| caption: Figure 1-1: RMF Relationship
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA["step RMF names"]
        LC["step RMF does not name"]
    end
    style LC stroke-dasharray: 5 5

    A["RMF Step 2: Select<br/>the CCSD, drafted by the PMO ISSE,<br/>reviewed by the SCA, approved by the AO"] --> B["RMF Step 2.5: Design<br/>the SADD, produced by the PMO ISSE using the SABER"]
    B --> C["RMF Step 3: Implement<br/>the Security Implementation Plan, finalized by the PMO ISSE and performer engineers"]

    style B stroke-dasharray: 5 5
```

Step 2.5 is drawn with a dashed border because RMF does not name it; the SABER fills a position RMF leaves open rather than one it defines.

RMF names Step 2 and Step 3 but not the design work between them. The subsections below place the SABER against each of the three stages.

### RMF Step 2: Select

In the NIST Risk Management Framework, Step 2 selects the security controls for a system and tailors them to its categorization. Which document governs that step depends on the program: DoD RMF under DoDI 8510.01, supplemented by the DoD Cloud Computing Security Requirements Guide's impact-level requirements for cloud-hosted systems at IL5 and IL6; JSIG for special access programs; or ICD 503 for intelligence community systems. Whichever applies, the PMO ISSE drafts the program's Categorization and Control Selection Document (CCSD), recording the information types the system holds, their provisional impact values, and the proposed control selection and tailoring; the Security Control Assessor (SCA) reviews the draft, and the AO approves it. The approved CCSD is the requirement set the PMO ISSE then uses the SABER to translate into the program's SADD. The approval carries real consequences. The same NIST SP 800-53 control catalog, categorized and tailored under CNSSI 1253, yields different tailored baselines depending on system categorization, applicable overlays, cloud impact level, and AO risk-acceptance decisions. The SABER is built to accommodate that variability rather than assume a single fixed baseline.

A framework whose shape changed with each program's tailoring decisions would not hold the durability described earlier. The SABER's structure holds without modification regardless of how tailoring and overlay decisions land for a given program. That variability is absorbed by the Control Mapping Methodology described later, which describes how a given AO-approved control set is mapped onto the SABER's leaf outcomes, rather than by the pillar and domain structure.

### The Missing RMF Step 2.5: Design

RMF moves directly from Step 2, which selects and tailors the controls, to Step 3, which implements them. It has no official step between the two. Yet a tailored control set is not a design. Someone must group related controls into coherent subsystems, decide what a reasonable architecture looks like across cloud, on-premises, and cyber-physical environments, and determine how disciplines that no single control family owns, such as automation and posture visualization, get built in. That design work has to happen somewhere between Select and Implement, and RMF does not name where. When it is skipped, controls tend to be implemented reactively and component by component, each in isolation, with no one having reasoned about how they interact as a system. Security is then assembled after the fact rather than designed in from the outset as a coherent architecture. The SABER exists to fill exactly that gap. It is the missing Step 2.5: the place where a tailored requirement set becomes the program's SADD before any tool is chosen or any control is stood up.

The PMO ISSE takes the AO-approved CCSD produced by Step 2 and applies the SABER against it, producing the SADD, a structured hierarchy of pillars, domains, and concrete deliverables that together satisfy the tailored requirement set. This is the single most important structural fact about the SABER. It defines what the framework is responsible for and what it is not: the design, and only the design, that sits between selected requirements and their implementation.

### RMF Step 3: Implement

RMF's Step 3 implements the selected controls. In the SABER's terms, this is the Security Implementation Plan. The PMO ISSE works with performer engineers to carry the SADD into that plan, selecting the actual tools, cloud services, or on-premises products and sequencing rollout around the program's constraints. Where Step 2.5 defines what must be built, Step 3 decides what to build it with and in what order.

Each of the three stages is authored, maintained, and versioned independently, and each rests on a different authority. Requirement selection belongs to the AO, who approves the CCSD the PMO ISSE drafts after the SCA has reviewed it; the design belongs to the PMO ISSE; and implementation belongs to the PMO ISSE and performer engineers together. The PMO ISSE drafting both the CCSD and the SADD does not merge them: the CCSD records what the AO has decided the program must satisfy and the SADD how the program intends to satisfy it, and a draft CCSD the AO has not yet approved is not a requirement set a SADD can be built against. Conflating them, whether by making the SABER specify actual products or by making the requirement set specify architecture rather than outcomes, collapses a division of labor that exists because these are different kinds of work, done by different roles, on different timelines.

---

## The POMAV Model

This document is organized around **POMAV**, its operational implementation model. The SABER is the governing framework document; it names the pillars and domains and holds them together under a common philosophy. POMAV is the operational model that realizes the framework as a concrete hierarchy of domains, capabilities, outcomes, and activities that a PMO ISSE can apply to produce a program's SADD. One defines the shape and intent; the other does the governing, much as a constitution establishes a government that then governs. This split mirrors the relationship between the NIST Cybersecurity Framework and its core functions: the framework document states the outcomes, and the core functions carry them out.

### Why POMAV

POMAV consists of five elements: three foundational pillars and two cross-cutting disciplines. All five are named as verbs, Protect, Operate, Manage, Automate, and Visualize, rather than as nouns. The verb form keeps the model action-oriented and practitioner-facing, so a PMO ISSE or performer engineer who reads "Protect" or "Automate" understands it as something to do rather than a domain to file work under. The verb form also lets POMAV read coherently at every level of the hierarchy: a pillar is a verb, and the domains beneath it describe how that verb is executed across a lifecycle.

The three-plus-two structure follows from the fact that not every security function fits naturally into a single pillar. Protect, Operate, and Manage are foundational because they map to distinct phases of a security program's operation: building defenses, running real-time defensive operations, and governing the program that does both. Automate and Visualize are different in kind. They are not phases but engineering disciplines that apply across all three foundational pillars at once. Forcing either into one of the three would imply, wrongly, that automation is more relevant to Manage than to Protect or Operate, when a CI/CD pipeline's automated SAST gate (Protect/Application) and a SOAR playbook's automated containment action (Operate/Response) are equally genuine instances of the same underlying engineering discipline.

Each foundational pillar decomposes into a fixed five-level hierarchy that carries the framework from strategic intent down to buildable work:

```mermaid
%%| label: fig-pomav-hierarchy
%%| caption: Figure 1-2: POMAV Hierarchy
flowchart TD
    Pillar["Pillar<br/>(Protect / Operate / Manage)"] --> Domain
    Domain --> Capability
    Capability --> Outcome["Outcome (leaf)"]
    Outcome --> Activity
```

A **pillar** is one of the three foundational verbs. A **domain** is a lifecycle-phase grouping within a pillar, such as Identity within Protect or Detection within Operate. A **capability** groups related outcomes within a domain for organizational purposes only. An **outcome** is a leaf-level control or deliverable, the actual unit of design intent this framework produces, and the unit the Control Mapping Methodology traces to NIST SP 800-53 controls. An **activity** is the atomic, buildable unit of work beneath an outcome, the unit the Outcome and Activity Metadata Methodology rates for effort, cost, and time. This hierarchy maps directly onto a generic issue-tracker structure, initiative, epic, story, task, so that once the Security Implementation Plan is finalized, each outcome becomes a story and each activity becomes that story's task without restructuring. The same hierarchy extends past the issue tracker: a program's System Security Plan or Security Assessment Plan can adopt the same pillar, domain, and capability structure to organize its own content instead of an ad hoc control-family ordering, inheriting the same navigability without the SABER governing or producing either document.

Every domain, capability, outcome, and activity heading also carries a stable identifier, prefixed directly on the heading rather than held as a separate metadata field. A domain carries a bare two-letter code (**ID** for Identity, **DI** for Device and Infrastructure, **NE** for Network and Environment, **AP** for Application, **AI** for Artificial Intelligence, **DA** for Data, **DE** for Detection, **RS** for Response, **RC** for Recovery, **GV** for Governance, **RK** for Risk, **CO** for Compliance), and a capability, outcome, and activity beneath it nest a dotted-decimal number onto that code, for example **AP-1** for a capability, **AP-1.1** for the outcome beneath it, and **AP-1.1.1** for the activity beneath that. Numbers are assigned once, in document order, and are never renumbered or reused: a capability, outcome, or activity added later is appended after the last existing sibling in its parent's sequence regardless of where it reads best narratively, the same discipline NIST SP 800-53 follows for its own control numbering. This gives every leaf outcome and activity a short, stable handle for cross-reference within this document and once carried into an issue tracker or the SCTM, and it is deliberately unrelated to the control IDs the Control Mapping Methodology cites.

### Foundational Pillars

**P (Protect) → Zero Trust Protections.** Protect covers the technical controls and security architecture needed to defend DoW cloud, on-premises, and cyber-physical systems and data. It is named for and aligned with DoW's zero trust strategy. The operating assumption across Protect's domains is that no user, device, or system component is implicitly trusted by virtue of network location, and each of Protect's six domains enforces and verifies that assumption in a different technical dimension.

**O (Operate) → Defensive Cyber Operations.** Operate covers the real-time security functions needed to maintain awareness of and respond to threats once Protect's defenses are in place. Protect concerns prevention and architecture; Operate concerns the ongoing discipline of watching for failure, responding when it occurs, and restoring normal operation afterward.

**M (Manage) → Mission Assurance Management.** Manage covers the governance, risk, and compliance functions needed to design, oversee, and continuously improve the security program as a whole. It answers a different kind of question than Protect or Operate: not how to defend a system or how to respond to an incident, but how to know the whole program is working and who is accountable for deciding what working means. The name draws on DoW's Information Assurance (IA) heritage and institutional weight, treating governance, risk, and compliance as a mission-assurance function rather than bureaucratic overhead.

### Cross-Cutting Disciplines

**A (Automate) → Program Engineering Automation.** Automate applies engineering discipline across all three foundational pillars. It covers scripting, tooling, pipelines, and engineering practices that eliminate manual effort, enforce consistency, and let the program operate at scale. A security program built and maintained as an engineered system is more consistent, more auditable, and more scalable than one run through ad hoc manual processes, whether the system in question is a CI/CD pipeline's SAST gate, a SOAR platform's containment playbook, or a GRC team's policy-as-code repository.

**V (Visualize) → Security Posture Visualization.** Visualize surfaces the status, health, and posture of all three foundational pillars in a consumable, actionable form. Through dashboards, metrics, and reporting, it gives program leadership and stakeholders continuous situational awareness across Zero Trust Protections, Defensive Cyber Operations, and Mission Assurance Management. This supports informed decision-making and the timely identification of gaps before they mature into realized risks.

Automate and Visualize are cross-cutting because they serve all three foundational pillars equally rather than belonging to any one of them. That equal-service property is what keeps them from becoming a fourth and fifth pillar, and it is why POMAV expresses them as tags on, and activities within, existing pillar content rather than as pillars of their own.

---

## Pillar Domains In Depth

Each foundational pillar is composed of core domains. This section describes each domain's purpose and its relationship to its siblings.

### Protect (Zero Trust Protections)

Protect's six domains collectively cover the full technical surface a zero trust architecture must defend:

- **Identity** ensures that only authorized users and devices can access systems and resources. It is the anchor domain of zero trust. Nearly every other Protect domain either consumes an identity assertion (network access control validating device identity, application authentication flows, data access control tied to user entitlement) or exists to protect identity infrastructure itself.
- **Device and Infrastructure** secures the devices, cloud infrastructure, and platforms that users and systems rely on to operate. This is the physical, virtual, and cloud-hosted compute surface where identity assertions are exercised and where attacks most often land first.
- **Network and Environment** controls the flow of data and limits exposure across system boundaries. It provides the segmentation and boundary-enforcement layer that keeps an endpoint or identity compromise from spreading laterally.
- **Application** ensures that software is developed, deployed, and maintained securely, extending zero trust principles into the CI/CD pipeline itself so that the software supply chain producing a system's applications is held to the same trust-verification standard as the runtime environment.
- **Artificial Intelligence** addresses the security of AI and ML systems across their lifecycle, extending the same development-to-deployment discipline established for conventional application software to risks specific to that class of system, such as data poisoning, model extraction, adversarial inputs, prompt injection, and jailbreaking, which a conventional application security program does not natively cover.
- **Data** ensures that sensitive information is protected at rest, in transit, and in use. It is the domain every other Protect domain ultimately exists to defend, since identity, endpoint, network, application, and AI controls all serve, in the end, to prevent unauthorized access to or disclosure of data.

Zero trust replaces a single hardened perimeter with verification repeated at every zone transition, so the diagram below places Identity as a cross-cutting rail alongside the path from an untrusted caller down to the data every other domain ultimately defends, rather than as a single gate at the outer edge, and places Network Visibility alongside it as the telemetry layer watching every zone at once:

```mermaid
%%| label: fig-zero-trust-boundary
%%| caption: Figure 1-3: Zero Trust Boundary
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"zone-to-zone flow"| LB(" ")
        LC(" ") -.->|"cross-cutting, applies to every zone"| LD(" ")
    end

    EXT["Untrusted / External<br/>internet, external users and partners, unmanaged devices"] --> BND

    subgraph BND["Network Boundary Security (NE-2)"]
        direction LR
        FW[Firewall / WAF / DDoS Protection]
        RA[Secure Remote Access]
        CDS[Cross Domain Solution / Unidirectional Gateway]
    end

    BND --> SEG

    subgraph SEG["Network Management and Segmentation (NE-1)"]
        direction LR
        MAC[Macro / Micro Segmentation]
        OT[IT/OT Zone and Conduit Segmentation]
    end

    SEG --> COMP

    subgraph COMP["Device and Infrastructure (DI)"]
        direction LR
        BASE[Baseline Configuration Standards]
        END[Endpoint Security]
    end

    COMP --> WORK

    subgraph WORK["Application (AP) and Artificial Intelligence (AI)"]
        direction LR
        APP[Application secure SDLC]
        AIL[AI/ML secure lifecycle]
    end

    WORK --> DATA["Data (DA)<br/>the asset every other domain ultimately defends"]

    ID["Identity (ID)<br/>verifies every access at every zone transition,<br/>never trusted by network position alone"] -.-> BND
    ID -.-> SEG
    ID -.-> COMP
    ID -.-> WORK
    ID -.-> DATA

    VIS["Network Visibility (NE-3)<br/>telemetry across every zone, feeds the Operate pillar"] -.-> BND
    VIS -.-> SEG
    VIS -.-> COMP
    VIS -.-> WORK
```

### Operate (Defensive Cyber Operations)

Operate's three domains form an ordered operational sequence:

- **Detection** identifies anomalous activity, indicators of compromise, and control failures as they occur. It converts Protect's defensive posture into active situational awareness through telemetry, SIEM correlation, and both signature-based and behavioral detection.
- **Response** executes coordinated actions to contain, investigate, and neutralize threats before they affect mission capability, taking Detection's findings and turning them into concrete containment, eradication, and coordination actions.
- **Recovery** returns affected systems and capabilities to a known good state after a security incident, minimizing mission disruption and ensuring continuity of operations. It closes the loop, restoring the system to the defended baseline Protect originally established.

This Detection/Response/Recovery sequence is the SABER's most direct point of alignment with the NIST Cybersecurity Framework, whose own Detect, Respond, and Recover core functions it mirrors, three of the six CSF 2.0 defines. The diagram below traces that sequence as a live incident actually moves through it, standing readiness capabilities shown as dashed inputs rather than steps in the flow, and closes with the lessons-learned loop back into Detection that keeps the sequence from being read as a one-time, linear process:

```mermaid
%%| label: fig-incident-lifecycle
%%| caption: Figure 1-4: Detect/Respond/Recover Incident Lifecycle
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"live incident flow"| LB(" ")
        LC(" ") -.->|"standing input or feedback loop"| LD(" ")
    end

    subgraph DET["Detection"]
        direction TB
        SIEM["SIEM Capabilities<br/>DE-3.1"]
        IDS["Intelligent Detection Systems<br/>DE-1"]
    end

    DET --> CREATE["Automated Incident Creation<br/>and Enrichment<br/>RS-2.1"]
    CREATE --> SEV["Automated Severity Scoring<br/>and Escalation<br/>RS-2.5"]
    SEV --> SCOPE["Incident-Scoped Log Analysis<br/>and Investigation<br/>RS-2.2"]
    SCOPE --> CONTAIN["Containment<br/>SOAR / Human-in-the-Loop<br/>RS-3.1 to RS-3.3"]
    CONTAIN --> ERAD["Eradication and<br/>Threat Removal<br/>RS-3.4"]
    ERAD --> GATE["Recovery and Return-to-<br/>Operations Validation<br/>RS-3.6"]

    GATE --> RESTORE

    subgraph RESTORE["Recovery"]
        direction TB
        RTO["Recovery Objective Definition<br/>RTO/RPO, RC-3.1"]
        DR["Disaster Recovery Capabilities<br/>RC-3.3"]
    end

    RESTORE --> LESSONS["Systemic Lessons Learned Process<br/>RS-3.7"]
    LESSONS -.-> DET

    PREP["Incident Preparation<br/>IRP, team, notification (RS-1, RS-4)"] -.-> CREATE
    CP["Contingency Planning<br/>CP (RC-4)"] -.-> RESTORE
```

### Manage (Mission Assurance Management)

Manage's three domains cover the oversight functions that make Protect and Operate accountable and continuously improving, rather than static:

- **Governance** establishes the policies, architecture, and organizational structures that define how the program is designed and who is accountable for security decisions. It makes Protect and Operate's technical decisions traceable to an accountable authority rather than to implicit engineering convention.
- **Risk** analyzes threats and vulnerabilities, processes findings from across the program, makes informed risk decisions, and drives remediation of identified gaps. It converts the raw findings from Detection and Governance into prioritized, resourced remediation work.
- **Compliance** continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to demonstrate that requirements are met on an ongoing basis. It produces the evidentiary record referenced in the Scope section above and the Design Intent vs. Compliance Evidence section below.

The diagram below summarizes the structure described across this section: the three foundational pillars, each with its domains, and Automate and Visualize spanning all three as cross-cutting disciplines rather than belonging to any one of them.

```mermaid
%%| label: fig-pomav-overview
%%| caption: Figure 1-5: POMAV Pillar and Domain Overview
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"domain sequence within Operate"| LB(" ")
        LC(" ") -.->|"cross-cutting discipline, spans all three pillars"| LD(" ")
    end

    subgraph Protect["Protect (Zero Trust Protections)"]
        direction LR
        ID[Identity]
        DI[Device and Infrastructure]
        NE[Network and Environment]
        AP[Application]
        AI[Artificial Intelligence]
        DA[Data]
    end

    subgraph Operate["Operate (Defensive Cyber Operations)"]
        direction LR
        DE[Detection] --> RS[Response] --> RC[Recovery]
    end

    subgraph Manage["Manage (Mission Assurance Management)"]
        direction LR
        GV[Governance]
        RK[Risk]
        CO[Compliance]
    end

    Aut(["Automate<br/>Program Engineering Automation"]) -.-> Protect
    Aut -.-> Operate
    Aut -.-> Manage
    Vis(["Visualize<br/>Security Posture Visualization"]) -.-> Protect
    Vis -.-> Operate
    Vis -.-> Manage
```

---

## Control Mapping Methodology

### Overview and Rationale

Every leaf outcome in the outline records the NIST SP 800-53 controls it addresses, and most activities' guidance names which of those citations they carry, so the mapping reaches the activity level without being repeated there. The few outcomes whose scope no control describes, a design document or an authorization package among them, are left unmapped and say why. This section defines how that mapping is performed. The methodology complements the separately maintained requirements traceability artifact but does not replace it, and that artifact remains the system of record for compliance evidence. A PMO ISSE tailoring an implementation needs to know which controls a given design decision is meant to satisfy in order to make sound architecture choices. Deferring that knowledge entirely to a separate traceability artifact maintained on a different cadence would leave the SABER's own leaf outcomes without architectural direction, which is why the mapping methodology belongs in the framework.

### The Mapping Process

The mapping proceeds through a defined sequence:

1. **Baseline Selection.** The system's security categorization, established under FIPS 199 and CNSSI 1253 impact-level determination and captured in the program's **security categorization** outcome, determines the applicable NIST SP 800-53 Rev 5 control baseline: Low, Moderate, or High across the Confidentiality, Integrity, and Availability triad.
2. **Tailoring.** The PMO ISSE drafts the tailoring and any applicable overlays, SAP-specific and otherwise (classified information, privacy, intelligence community, cloud computing, cross domain solution, and the like), together with the cloud impact-level requirements that apply at IL5 and IL6, in the program's CCSD. Once the SCA has reviewed the draft and the AO has approved it, the result is the tailored control set the SABER's leaf outcomes must collectively satisfy.
3. **Control-to-Outcome Mapping.** Each control and applicable control enhancement in the tailored set is mapped to one or more outline leaf outcomes that implement it, using standard 800-53 notation (**AC-2**, **AC-2(1)**, **SC-13**, and so on). Where a control has one or more enhancements and a specific enhancement matches what the outcome implements, the mapping cites the enhancement rather than the bare base control, so an AO reading the mapping is not left to guess which enhancement, if any, is satisfied; the base control alone is cited only when it has no enhancements, or when none of its enhancements describe the outcome's scope more precisely than the control's general intent already does. The mapping need not be one-to-one in either direction. A single leaf outcome may satisfy several controls at once, as a centralized secrets vault access policy plausibly touches several access-control and audit-related controls, and a single control may require several leaf outcomes, potentially spanning multiple pillars, to be fully satisfied.
4. **Full vs. Partial Satisfaction.** Each mapping is annotated **(full)** or **(partial)**, indicating whether the leaf outcome on its own fully satisfies the control or only contributes toward it. The distinction carries into downstream traceability: a control satisfied entirely by partial contributions from several leaf outcomes needs all of those outcomes tracked together to demonstrate full satisfaction.
5. **Gap Identification.** A tailored control with no corresponding leaf outcome anywhere in the outline is a framework gap. It is resolved one of two ways: a new leaf outcome is added to the outline to close it, or the control is noted as addressed outside the SABER's scope entirely. The clearest instance of the latter is the personnel and physical controls, which the PSO owns (the Scope section above) rather than any SABER pillar.

### Worked Example

Consider a control such as **AC-2(1)** (automated system account management). Under the Control Mapping Methodology, the PMO ISSE first confirms that **AC-2(1)** is present in the program's tailored baseline (Steps 1 and 2), then identifies which outline leaf outcomes implement automated account management. In the SABER these are the Identity domain's Account Lifecycle and Identity Data Quality, which automates synchronization with the authoritative source and deprovisioning, and Identity Proofing and Enrollment, which automates provisioning at enrollment. Because each covers part of the control, both are annotated **AC-2(1) (partial)** and tracked jointly; an outcome that covered the whole requirement alone would be annotated **(full)**.

### Design Intent vs. Compliance Evidence

The mapping recorded through this methodology establishes which controls a design decision is intended to address. That is its full purpose. It does not substitute for the formal implementation statements, assessment evidence, or continuous monitoring records that demonstrate a control is implemented and operating effectively. Those remain the responsibility of the separately maintained requirements traceability artifact and the program's own **Security Controls Traceability Matrix (SCTM)** outcome, which reconciles the SABER's design-level mapping against the System Security Plan (SSP) to provide evidentiary traceability. The SSP is where that evidentiary reality is captured: it documents how each control is actually implemented once the Security Implementation Plan's tool and product decisions have been carried out, the realized counterpart to that plan's still-prospective choices. Treating a Control Mapping Methodology entry as compliance evidence in its own right would defeat the purpose of keeping the SABER architectural rather than evidentiary.

---

## Outcome and Activity Metadata Methodology

### Why Structured Metadata

Every leaf outcome and activity, once the Security Implementation Plan is finalized and carried into an issue tracker, an outcome as a story and an activity as one of its tasks, is expected to carry a defined set of metadata fields. Formalizing this schema, rather than leaving each PMO ISSE to invent ad hoc fields, rests on the durability argument from earlier in this document. A consistent, structured schema lets metadata survive the transition from this document's prose into an issue tracker's labels and custom fields, and it keeps two programs' tailored instances of the SABER comparable to each other.

### Outcome-Level and Activity-Level Fields

Each metadata field applies to one level of the outline hierarchy, the outcome or the activity, not both. A field belongs at the outcome level when it describes the outcome as a whole and does not meaningfully vary across that outcome's activities. A field belongs at the activity level when it describes the concrete, buildable unit of work, since its value commonly differs between sibling activities under the same outcome. An outcome with one mandatory, technical activity and one optional, procedural activity illustrates the point: a single outcome-level value for Control Type or Maturity Model would flatten a real distinction between the two activities.

Description applies at both levels, since an outcome needs its own overall statement and an activity's description has to go beyond what its title conveys. Supplemental Guidance applies at the activity level only. At the outcome level, the reasoning behind each value is written into the field it explains, as described for NIST Control Mapping, Deployment Type, Affected Components, and Security Impact below, so a reader finds the justification for a citation or an environment next to the citation or environment itself rather than in a separate paragraph.

NIST Control Mapping stays at the outcome level, since the Control Mapping Methodology maps controls directly to leaf outcomes. Deployment Type, Affected Components, and Security Impact also apply at the outcome level, since they describe the outcome's scope rather than any one activity within it.

Control Type, Cross-Cutting Discipline, Maturity Model, ConMon Activity, Level of Effort, Cost, and Time Estimation apply at the activity level. These fields describe the atomic unit of estimable, buildable work, and an outcome's overall effort, cost, timeline, and maturity are a rollup of its activities rather than an independently assessed value.

### Field-by-Field Discussion

**Description** (outcome and activity) is free text, a concise statement of what the outcome or activity requires beyond what its title alone conveys. At the outcome level it runs two to three sentences and stays close to imperative, since an outcome is a concrete deliverable. At the activity level it is a single imperative sentence, written as the task instruction itself.

**NIST Control Mapping** (outcome) records the controls and control enhancements this outcome addresses, per the Control Mapping Methodology, as a list with one entry per citation. Each entry names the control in standard notation with its satisfaction annotation, such as **AC-2(1) (full)** or **SC-28 (partial)**, followed by the reasoning for that citation: what the outcome does that the control requires, and for a partial claim, which other outcomes hold the rest and are tracked together with it.

Controls that were considered and deliberately not claimed are recorded in a final **Declined** entry with the reason for each, most often that another outcome already holds the control or that its subject lies outside the SABER's scope. Recording what was declined is as useful to an assessor as recording what was claimed, since it shows that the absence of a citation was a decision rather than an oversight. An outcome whose scope no control describes records **None** and keeps the Declined entry explaining why.

**Control Type** (activity) classifies the activity, determining what kind of evidence an assessor should expect to see for it:

- **Technical**: enforced by a system
- **Process**: a workflow or procedure performed by people
- **Documentation**: an artifact or record requirement

**Cross-Cutting Discipline** (activity) is a structured field that records whether the activity is an instance of one of POMAV's cross-cutting disciplines, so the designation survives import into an issue tracker as a proper label rather than staying embedded in prose:

- **Automate**: the activity is an instance of Program Engineering Automation: scripting, tooling, pipelines, or engineering practice that eliminates manual effort and enforces consistency
- **Visualize**: the activity is an instance of Security Posture Visualization: a dashboard, metric, or report that surfaces status, health, or posture in a consumable, actionable form
- **None**: the activity is not an instance of either cross-cutting discipline

**Deployment Type** (outcome) records which environments the outcome applies to, letting the PMO ISSE and performer engineers filter the outline down to what applies to their deployment footprint, since a program is unlikely to need every leaf outcome in every environment it operates:

- **Cloud**: hosted on a commercial or Government cloud service provider's infrastructure
- **On-Premises**: hosted on infrastructure the program owns and operates directly, outside any cloud provider
- **Hybrid**: spans both cloud and on-premises infrastructure, with the outcome applying across the boundary between them
- **Cyber-Physical System (OT/ICS)**: a system that monitors or controls physical processes and equipment, such as SCADA, PLCs, industrial control systems, and aerial or space vehicles
- **Air-Gapped/Isolated**: physically or logically disconnected from external networks, with no routine external connectivity

Each value that applies carries a short rationale, and an environment that does not apply is listed as excluded with its reason. The field is a union across the outcome's activities: an environment is listed if any activity applies there, and an activity whose reach is narrower than its outcome's says so in its own guidance, so filtering by environment never hides an applicable activity.

**Affected Components** (outcome) records which technical surfaces the outcome touches, supporting the same kind of filtering as Deployment Type at a finer grain:

- **Compute**: servers, virtual machines, and containers that execute workloads, together with the administrative control planes and dedicated hardware that provision and support them
    - **Virtual Machine/Server**: traditional server-class compute, including bare-metal and hypervisor hosts, on-premises or cloud-hosted
    - **Container**: containerized workloads and the container runtime that executes them
    - **Container Orchestration Control Plane**: the cluster management and scheduling control plane, such as a Kubernetes API server, distinct from the workloads it schedules
    - **Serverless/Platform Service**: managed platform services, PaaS offerings, and serverless/function-as-a-service compute the provider operates, other than the container orchestration control plane
    - **Cryptographic Hardware/HSM**: dedicated hardware performing cryptographic operations on protected key material, such as a hardware security module
    - **Cloud Account/Subscription/Tenant Boundary**: the administrative and billing container, such as a cloud account, subscription, project, or landing zone, distinct from the workloads and services provisioned inside it
- **Storage/Database**: data-at-rest repositories and the indexes and platforms built on them, including file storage and database systems
    - **Database Service**: managed or self-hosted database systems storing structured, queryable records, such as SQL and NoSQL database instances
    - **Object/File Storage**: unstructured data-at-rest, including cloud object storage, file shares, and SAN/NAS volumes
    - **Artifact/Model Registry**: versioned, immutable registries storing built or trained artifacts, such as container images, packages, and trained models, and their associated metadata, distinct from general object storage and from the CI/CD pipeline that produces and ships them
    - **Removable Media**: portable storage media, such as a USB drive, external disk, or tape, whose data-at-rest protections and handling differ from a fixed repository
    - **Message Queue/Event Stream**: brokers and streaming platforms holding a retained, replayable log of messages passed between services
    - **Cache**: in-memory or ephemeral key-value stores, typically TTL-bound and outside standard at-rest protections
    - **Search Index**: indexed, often denormalized copies of primary data maintained for keyword or document search and analytics, distinct from a vector or embedding index
    - **Analytics/Warehouse Service**: a data warehouse or large-scale analytics platform holding aggregated data for reporting and analysis, distinct from an operational database
    - **Vector Store/Embedding Index**: the index storing vector embeddings and the retrieval corpus behind a retrieval-augmented generation system
    - **Security Information and Event Management (SIEM) Platform**: the centralized log aggregation, correlation, and analysis platform ingesting telemetry across the security estate, distinct from any single source it ingests from
    - **Secrets Vault**: the dedicated data store holding application and workload secrets, distinct from the cryptographic hardware that may back it and from the privileged-credential vault used for human-held shared credentials
    - **Backup/Archive Repository**: backup vaults and long-term archive tiers holding recovery copies and retained records, under retention-lock and dual-authorization controls rather than ordinary storage controls
- **Network Infrastructure**: routers, switches, firewalls, and the connectivity fabric between systems, together with the policies and platforms that govern it
    - **Routing/Switching Fabric**: core routing and switching devices moving traffic between network segments
    - **Wireless/RF Infrastructure**: wireless access points, wireless controllers, and the RF monitoring that watches for unauthorized transmitters
    - **Segmentation Policy**: workload-, subnet-, or zone-level traffic segmentation enforced through security groups, network security groups, VLANs, or equivalent constructs
    - **Network Firewall**: stateful traffic filtering at the network and transport layer
    - **Load Balancer/Reverse Proxy/API Gateway**: the traffic-distribution and edge-listener devices that front application and API traffic, distinct from the inspection or filtering function riding on them
    - **Web Application Firewall**: application-layer traffic inspection and blocking for web applications and APIs
    - **DDoS Protection**: traffic-volume-based denial-of-service mitigation
    - **Intrusion Detection/Prevention System (IDPS)**: signature- and anomaly-based network or host intrusion detection and prevention
    - **Service-Native/Resource-Level Firewall**: the firewall a cloud service exposes on its own resource, such as a storage account, database, or key vault firewall, as opposed to a dedicated network appliance
    - **DNS Infrastructure**: authoritative, resolving, or protective DNS services
    - **Remote Access/VPN Gateway**: the entry point mediating remote user or third-party access into the environment
    - **Network Access Control (NAC)**: endpoint admission control enforced at the network edge
    - **Private Connectivity/Dedicated Circuit**: the private inbound path to a service, via private endpoint or dedicated circuit, keeping traffic off the public internet
    - **Managed Service Network Integration**: a provider-managed platform or serverless service's own runtime injected or delegated into the program's network topology
    - **Cross-Domain/Boundary Transfer**: mechanisms enforcing one-way or classification-boundary-crossing data transfer, such as a unidirectional gateway or cross domain solution
    - **Industrial Protocol Filtering (OT DPI)**: command-layer inspection of industrial protocols, such as Modbus, DNP3, or EtherNet/IP
    - **OT/ICS Zone-Conduit Segmentation (IEC 62443)**: zone-based segmentation and conduit control for the operational-technology estate
    - **OT/ICS Passive Network Monitoring**: passive, non-interactive anomaly detection on operational-technology and legacy network traffic
    - **Network Telemetry/Monitoring Platform**: the collection backbone and posture view aggregating flow logs, device logs, and traffic metadata across the network estate
- **Identity Platform**: the centralized identity, authentication, and access management system
    - **Directory/Platform Core Infrastructure**: the identity provider and directory service itself, including Tier 0 infrastructure
    - **Identity Lifecycle and Governance**: the processes governing an identity's lifecycle, including proofing, enrollment, account and entitlement management, and periodic access review
    - **Human Authentication**: the mechanisms by which a human proves their identity at access time, including MFA, SSO, and adaptive or continuous authentication
    - **Cloud Workload/Native Platform Identity**: keyless identity a cloud platform issues natively to a workload, with no persisted secret
    - **Application and Service Account Identity**: traditional service accounts authenticated with vaulted client secrets or certificates
    - **AI Agent Identity**: identity and credential scoping for autonomous or semi-autonomous AI agents
    - **OT/Legacy Device Identity**: identity and authentication for operational-technology and legacy devices that cannot present standard credentials
    - **Privileged Access Management**: elevated and temporary-access-specific infrastructure, including just-in-time elevation, privileged-credential vaulting and session brokering, emergency break-glass access, and time-boxed third-party support access
    - **PKI/Certificate Authority**: the program's own certificate issuance, renewal, and revocation infrastructure, distinct from trust sponsored by or extended to an external party
    - **External/Federated Trust**: cross-organizational identity trust relationships, including external PKI sponsorship and third-party or SaaS access governance
- **Device/Workstation**: the devices end users directly operate, such as laptops and desktops
    - **Managed Device (Laptop/Desktop)**: general-purpose corporate-managed laptop or desktop
    - **Mobile Device**: phone or tablet under mobile device management, including personally-owned (BYOD) devices
    - **Virtual Desktop Infrastructure (VDI)**: a centrally-hosted, virtualized desktop session a user operates remotely, as distinct from a physical device
    - **Privileged Access Workstation (PAW)**: a dedicated, hardened workstation restricted to privileged administrative use
- **Application/API**: custom or third-party software and the interfaces it exposes, together with the toolchain that builds, defines, and ships it
    - **First-Party/Custom Application Code**: software the program writes and maintains itself
    - **Third-Party Dependency (Embedded Library/Package)**: an external library, package, or component integrated into and shipped as part of the program's own build
    - **Self-Hosted Third-Party Application (COTS)**: a complete, vendor-supplied software product the program deploys and operates as-is, distinct from a library integrated into its own build
    - **API/Interface Contract**: the declared API surface and schema, distinct from the application's internal implementation
    - **Client-Side/Browser-Executed Code**: code executing on infrastructure the program does not control, such as a user's browser
    - **Third-Party Runtime Service Dependency**: an external commercial service or API the fielded application calls at request time, such as an identity provider, payment processor, or analytics endpoint
    - **Infrastructure-as-Code (IaC)**: declarative infrastructure definitions, such as Terraform or CloudFormation templates
    - **CI/CD Pipeline**: the build, release, and version-control systems that produce and ship the program's software, distinct from the code they build and from the registry that stores the resulting artifacts
- **AI/ML System**: the trained model itself, its associated training artifacts such as weights, checkpoints, or datasets, and the interface, retrieval architecture, and agentic behavior built around it, tagged along independent axes of hosting, training state, and scale as each applies
    - **Third-Party API Model**: an externally-hosted, vendor-operated model consumed via API rather than served by the program
    - **Self-Hosted Model**: a model whose weights and artifacts the program itself holds and serves
    - **Base/Pretrained Model**: a model in its as-received form, with no additional training applied by the program
    - **Fine-Tuned Model**: a model the program has further trained on its own data beyond its base or foundation pretraining
    - **Foundation Model**: a large-scale, broadly pretrained model adaptable to many downstream tasks, whether accessed via API or self-hosted
    - **Embedding Model**: the model that produces vector representations for retrieval or similarity search, as distinct from the index that stores them, whether accessed via API or self-hosted
    - **Retrieval-Augmented Generation (RAG)**: the inference-time retrieval and context-augmentation process that brings external documents into a model's context, as distinct from the stored corpus and index behind it
    - **AI Agent**: autonomous or semi-autonomous agent behavior, tool-calling, and action execution
    - **Prompt/Instruction Layer**: the model's instruction and prompt layer, including system prompts and injected context
    - **AI Interface/Inference Endpoint**: the serving-layer interface a client interacts with, including input/output validation and content filtering, distinct from the model artifact itself
- **OT/ICS Device**: a physical device that monitors or controls an operational or industrial process, such as a PLC, sensor, or aerial or space vehicle, together with the legacy and embedded assets governed alongside it
    - **Industrial Controller/SCADA**: embedded industrial control hardware and the general-purpose systems that operate alongside it, such as a PLC, RTU, sensor, HMI, engineering workstation, or historian
    - **Legacy IT (Unpatchable, Non-Industrial)**: an end-of-life IT system, unsupported operating system, or legacy application with no fix available, independent of any industrial-control function
    - **Edge/Embedded AI Device**: physical or embedded hardware fielding a trained model outside a standard compute environment

Each top-level value is divided into finer sub-values, listed above, and an outcome cites the most specific level that is true of its scope: a sub-value such as **Cryptographic Hardware/HSM** rather than bare **Compute** where the outcome touches only that, and the bare category only where the outcome genuinely spans most of it. As with Deployment Type, the field is a union across the outcome's activities, and each cited value carries a short rationale.

**Security Impact** (outcome) is rated, capturing how significant the outcome is to the program's overall security posture so the PMO ISSE and performer engineers can weigh its priority accordingly:

- **Low**: the outcome strengthens defense-in-depth or closes a narrow gap where other controls provide meaningful compensating coverage
- **Moderate**: the outcome closes a real gap that materially increases risk if missing, with only partial compensating coverage elsewhere
- **High**: the outcome addresses a foundational or high-consequence control whose absence creates a largely uncompensated path to compromise

The rating judges the consequence of the outcome's absence only; whether its controls appear in a given baseline is a tailoring question the CCSD answers, not an input to Security Impact. Where the reason for a rating is worth stating, it follows the value on the same line, as in "Moderate, since the outcome closes no technical exposure of its own," rather than in a separate field. A bare value means no more needs saying.

**Maturity Model** (activity) classifies an activity into one of three tiers. The scale stays deliberately narrow rather than expanding to make large numbers of mandatory activities feel more incrementally achievable (that achievability problem is real, but sequencing and phasing mandatory work is the Security Implementation Plan's job, not an additional maturity sub-tier's), rather than intermediate tiers that would blur the near-binary question a maturity tier answers, whether an activity is required for ATO:

- **Level 1**: Mandatory, required for ATO
- **Level 2**: Recommended, strengthens ATO posture
- **Level 3**: Optimal, best practice beyond minimum ATO requirements

Maturity levels are assigned against the NIST SP 800-53B Moderate baseline as a reference, since the SABER cannot know any one program's categorization in advance. An activity is Level 1 only if at least one control it carries is in that baseline; that is a necessary condition rather than a sufficient one, since a broad baseline control such as SI-4 or IR-4 is met by many activities together, and an activity that is one optional way of contributing to it can still sit at Level 2. An activity carrying no control citation of its own, such as the review of a plan, is levelled by judgment. So is an activity whose controls sit outside the system baselines by design: the program management (PM) family and the privacy controls, which NIST allocates organization-wide or to a separate privacy baseline, and controls national policy mandates for classified systems, such as AU-14 under CNSSD 504 and IR-9 for spillage.

A program categorized higher or lower than Moderate, or tailored under CNSSI 1253 and its overlays, should re-derive Maturity against its own baseline as part of tailoring: an activity carrying a control the program's baseline adds becomes Level 1, and one whose controls are tailored out drops accordingly. Several activities say so in their guidance where the difference is common, for controls drawn into the High baseline only.

**ConMon Activity** (activity) classifies an activity as:

- **One-Time**: performed once, with no recurring cadence
- **Periodic**: further qualified with a cadence of **Annual**, **Semi-Annual**, **Quarterly**, **Monthly**, or **Event-Driven**, the last covering trigger-based review patterns already used throughout the document, such as a CCSD update that occurs on system change rather than on a fixed calendar
- **Continuous**: performed on an ongoing, always-on basis rather than at discrete intervals

**Level of Effort** (activity) is rated, reflecting engineering and labor intensity independent of calendar time. The scale is qualitative by choice, rather than numeric story-point-style estimation, because when this framework is populated the PMO ISSE is triaging effort across hundreds of activities at a planning level, not doing sprint-level estimation:

- **Low**: a single, well-understood change executable by one person or a small team using existing tools with no new infrastructure
- **Moderate**: a scoped build requiring some new configuration, integration, or cross-team coordination within an existing platform's capabilities
- **High**: a substantial build spanning multiple systems or teams that may require new tooling or custom integration work
- **Extensive**: a large-scale, multi-team effort requiring new infrastructure, platform adoption, or organization-wide process change

**Cost** (activity) uses the same four-tier scale as Level of Effort, assessed separately for **One-Time (implementation/capital)** and **Recurring (licensing/operational)** costs, since many activities, particularly tooling and vault/HSM services, carry an ongoing cost distinct from their initial build-out:

- **Low**: negligible new spend, reusing existing tooling or budget with no new procurement
- **Moderate**: a modest new line item, such as a small tool subscription or limited-scope services engagement
- **High**: a significant new line item requiring budget approval, such as a new platform license or a meaningful services engagement
- **Extensive**: a major capital or recurring commitment requiring program-level budget planning, such as a new platform acquisition, enterprise licensing, or a sustained staffing commitment

**Time Estimation** (activity) is a calendar-time bucket, independent of Level of Effort, since an activity can be high-effort but fast when enough people are assigned, or low-effort but slow because of approval bottlenecks:

- **Immediate**: less than one sprint
- **Short-term**: 1–3 months
- **Medium-term**: 3–6 months
- **Long-term**: 6+ months

**Supplemental Guidance** (activity) is optional free text for implementation notes, caveats, or references that do not belong in the single-sentence Description, including which of its outcome's control citations the activity carries. It is included only when it adds something the Description does not.

---

## References

This framework is grounded in, and aligned with, the following external standards, frameworks, and reference documents, grouped by the part of the SABER they inform.

**Authorization and categorization**

- **NIST SP 800-37 Rev 2**: Risk Management Framework for Information Systems and Organizations, the RMF itself, whose Select and Implement steps frame the introduction's Relationship to RMF section and the Design step the SABER supplies between them.
- **DoDI 8510.01**: Risk Management Framework for DoD Systems, the authorization framework for DoD systems outside the special access and intelligence communities, including those hosted at IL5 and IL6.
- **DoD Cloud Computing SRG**: the DoD Cloud Computing Security Requirements Guide, defining the cloud impact levels, IL5 and IL6 among them, and the additional requirements a cloud-hosted DoD system carries at each.
- **JSIG**: the Joint Special Access Program (SAP) Implementation Guide, the authorization framework for special access programs. It is written against NIST SP 800-53 Revision 4, while the SABER cites Revision 5 (the Scope section).
- **ICD 503**: Intelligence Community Directive 503, the authorization framework for intelligence community information systems.
- **FIPS 199**: Standards for Security Categorization of Federal Information and Information Systems, defining the Low, Moderate, and High impact levels reused by the Security Impact metadata field and this document's **security categorization** outcome.
- **NIST SP 800-60**: Guide for Mapping Types of Information and Information Systems to Security Categories, the information type catalog the Governance domain's Categorization and Control Selection Document (CCSD) draws its provisional impact levels from.
- **CNSSI 1253**: Committee on National Security Systems Instruction 1253, the national security systems categorization and control-baseline standard, complementing FIPS 199.
- **NIST SP 800-171**: Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations, the requirement set the Governance domain's contract security requirements flow down to suppliers handling CUI.

**Controls and assessment**

- **NIST SP 800-53 Rev 5**: Security and Privacy Controls for Information Systems and Organizations, Revision 5, the control catalog underlying the Control Mapping Methodology.
- **NIST SP 800-53B**: Control Baselines for Information Systems and Organizations, the Low, Moderate, and High baselines the Maturity Model field is calibrated against.
- **NIST SP 800-53A**: Assessing Security and Privacy Controls in Information Systems and Organizations, NIST's control assessment methodology, informing the Manage pillar's Risk domain's Security Assessment Plan and Security Assessment Report (SAR) and the Compliance domain's Control Assessment Scheduling and Annual Security Review (examine, interview, and test assessment methods).
- **NIST CSF 2.0**: the NIST Cybersecurity Framework 2.0 (Govern, Identify, Protect, Detect, Respond, Recover core functions). POMAV's Operate pillar, whose Detection, Response, and Recovery domains mirror CSF's own Detect, Respond, and Recover functions, covers three of the six, the Manage pillar's Governance domain corresponds to the Govern function CSF 2.0 added, and the SABER/POMAV relationship is itself modeled on CSF's framework and core-functions relationship.
- **OSCAL**: the Open Security Controls Assessment Language, NIST's machine-readable format for ATO artifacts, underlying the framework's doc-as-code and GRC engineering automation.

**Risk and monitoring**

- **NIST SP 800-30**: Guide for Conducting Risk Assessments, NIST's risk assessment methodology, informing the Manage pillar's Risk domain's risk assessment methodology, likelihood/impact scoring, and threat-source characterization.
- **NIST SP 800-39**: Managing Information Security Risk, NIST's guidance for organization-wide risk management, informing the Manage pillar's Risk domain's risk framing, its risk appetite and risk tolerance distinction, and its three-tiered (organization, mission, system) risk management approach.
- **NIST SP 800-137**: Information Security Continuous Monitoring (ISCM) for Federal Information Systems and Organizations, NIST's continuous monitoring guidance, informing the Manage pillar's Compliance domain's Continuous Monitoring Program capability's ISCM strategy, metrics, and monitoring and assessment frequencies.
- **DoDI 8530.01**: Cybersecurity Activities Support to DoD Information Network Operations, the source of the cyber defense service provider alignment the Response domain carries.
- **CNSSD 504**: Directive on Protecting National Security Systems from Insider Threat, the basis for the Detection domain's User Activity Monitoring.
- **MITRE ATT&CK**: the adversary tactics and techniques knowledge base the Detection domain measures detection coverage against.

**Architecture, engineering, and supply chain**

- **DoW Zero Trust Strategy and Reference Architecture**: the DoW-wide zero trust adoption strategy that the Protect pillar ("Zero Trust Protections") is aligned with.
- **NIST SP 800-63**: Digital Identity Guidelines, the identity proofing, authenticator, and federation assurance levels the Identity domain's proofing and authentication outcomes are written to.
- **DISA STIGs and SRGs**: the Security Technical Implementation Guides and Security Requirements Guides that are the configuration hardening basis for the baselines, checklists, and drift monitoring across the Protect pillar, and the source of the Application Security and Development STIG the Application domain assesses against.
- **DoW Enterprise DevSecOps Reference Design**: DoW's reference architecture for secure software delivery pipelines, informing the application and artificial intelligence domains' development/CI, testing/CD, and CtF capabilities.
- **NIST SP 800-218**: Secure Software Development Framework (SSDF), NIST's set of secure software development practices, informing the application domain's planning, development, build, and delivery capabilities.
- **SLSA**: Supply-chain Levels for Software Artifacts (OpenSSF), the supply chain integrity specification whose Build track levels and provenance format the application domain's build provenance and attestation outcome is written to, at v1.0.
- **OWASP ASVS and SAMM**: the Application Security Verification Standard, the requirements catalog the application domain's non-functional security requirements are derived from at a program-selected verification level, and the Software Assurance Maturity Model, a software assurance maturity reference available to the application security capability assessment and gap analysis that domain's planning capability performs.
- **NIST SP 800-161 Rev 1**: Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations, informing the Governance domain's Supply Chain Risk Management capability and its supply chain risk management plan (SCRM).

**Cryptography**

- **FIPS 140-3**: Security Requirements for Cryptographic Modules, the module validation standard the Data domain's approved cryptographic module baseline selects against.
- **CNSSP 15**: the national policy on the use of public standards for protecting national security systems, which sets the NSA-approved algorithms and key sizes classified data requires beyond FIPS 140-3 validation.

**Domain-specific**

- **IEC 62443**: the industrial automation and control system security series, whose zone-and-conduit model the OT/legacy segmentation, filtering, and device outcomes across the Protect and Operate pillars are written to.
- **CCSDS SDLS**: the Consultative Committee for Space Data Systems Space Data Link Security protocol, protecting the confidentiality and integrity of the uplink and downlink the Network and Environment domain's space link outcomes cover.
- **NIST AI RMF**: the NIST Artificial Intelligence Risk Management Framework (AI 100-1), informing the Governance domain's Responsible AI Policy and Principles and its AI/ML regulatory mapping.
- **MITRE ATLAS**: the adversarial threat landscape for AI systems, the attack technique taxonomy the Artificial Intelligence domain's threat modeling and component vetting and the Governance domain's program-level AI threat assessment draw from.
- **MLSecOps Whitepaper**: **OpenSSF_MLSecOps_Whitepaper.pdf** (OpenSSF), reference material informing the Artificial Intelligence domain's AI/ML security controls, whose stage order the domain's capabilities follow.
