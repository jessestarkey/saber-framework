# Introduction

## Overview

### Purpose

The Security Architecture & Baseline Engineering Reference (SABER) is a security architecture and design framework for DoW programs operating in Impact Level 5 (IL5), Impact Level 6 (IL6), and higher classification environments. It exists to close a recurring gap in the security engineering lifecycle, namely the distance between what a program is required to do and how that requirement becomes a buildable architecture. A program's authorization framework tells it which outcomes it must achieve and which evidence it must produce to show an acceptable security posture. However, it does not tell a Program Management Office Information System Security Engineer (PMO ISSE) how to architect a zero trust identity platform, how to protect an AI training pipeline from data poisoning, or how to phase a supply chain risk capability into an issue tracker. That translation, from tailored requirement to implementable architecture, is the PMO ISSE's work, and the SABER is the instrument for it.

Calling the SABER a framework rather than a guide is a deliberate choice. A guide is advisory, and since teams can adopt or ignore its suggestions, two programs following the same guide can still produce very different architectures. A framework, on the other hand, sets a fixed hierarchy, a consistent vocabulary, and a set of conventions that hold across every pillar and focus area. As a result, two PMO ISSEs applying the SABER to two different programs will produce architectures of recognizably the same shape, even when their technology stacks differ. This matters most in DoW programs, where security decisions are inherited, audited, handed between contractors, and reassessed throughout a program's life. Ultimately, the SABER performs the work of turning a control-centric requirement set into an architecture once, so that each program inheriting the same requirements does not have to repeat it.

### Scope

The SABER is scoped by **content** rather than by audience. A framework written for a named program inherits an expiration date, since its authority becomes unclear once that program changes and someone must decide whether it still applies. In contrast, a framework organized around the kind of security architecture problem being solved remains useful for as long as that problem exists. For this reason, the SABER establishes its audience in its purpose statement rather than in its title, which keeps its name stable and reusable across programs.

The SABER describes each control by what it does, such as "secrets vault access policy configuration," and names no tools, vendors, or products. Tool and product selection, environment-specific tailoring, sequencing, and rollout planning happen downstream in the Security Implementation Plan. The program's governing plans then name the products it selected, since a procedure has to say which system to use. As a result, a program can change cloud providers, replace its SIEM, or migrate its secrets management platform without rewriting its architecture.

Personnel and physical security fall outside the SABER's scope. This includes facility access, SCIF construction and accreditation, TEMPEST and emanations review, environmental controls, background investigation and clearance management, and the insider threat program. These control families belong to the program's personnel and physical security authority, which is the Program Security Officer (PSO) under JSIG, the Special Security Officer (SSO) for sensitive compartmented information, or the equivalent under the program's authorization framework. The SABER refers to this role as the PSO throughout, and its scope is distinct from the information system security scope of the Information System Security Manager (ISSM) and ISSE that the SABER covers. Having said that, the SABER does build the technical layer those programs rely on, such as user activity monitoring and behavior analytics in the Detection focus area and the identity integration of physical access control. The programs themselves, however, stay with the PSO. Essentially, this exclusion is a boundary rather than a gap. It keeps the SABER focused on the technical and process controls a PMO ISSE is positioned to design, and it avoids duplicating a discipline that already has its own owner, lifecycle, and evidence requirements.

The SABER maps explicitly to NIST SP 800-53 Revision 5, and every control it cites uses a Rev 5 identifier. However, some of the authorization frameworks it serves, JSIG among them, were written against Revision 4, so a program's baseline or overlay may name a control that Rev 5 withdrew, renumbered, or moved to another family. The SABER does not carry Rev 4 identifiers alongside its own. Instead, the program's separately maintained requirements traceability artifact records how each Rev 4 requirement reconciles with the Rev 5 control the SABER cites.

### Audience

The SABER's primary audience is the PMO ISSE, who maps the framework's pillars, focus areas, and leaf outcomes against the program's requirements as approved by its Authorizing Official (AO). The result is the program's Security Architecture and Design Document (SADD). The PMO ISSE then works with performer engineers, the individuals and teams who actually build the program's systems, to carry the SADD forward. Performer engineers are therefore the framework's secondary, downstream audience, since they work from the SADD alongside the PMO ISSE rather than producing it themselves.

The SADD becomes the Security Implementation Plan once the PMO ISSE and performer engineers finalize the decisions it defers. These decisions include the tools, cloud services, or on-premises products that implement each outcome, the environment-specific tailoring, and the order in which the work rolls out. The Security Implementation Plan is its own artifact, separate from both the SABER and the SADD. Once it is finalized, its outcomes are imported into an issue tracker as stories and their activities as each story's tasks, and the populated metadata fields carry across as labels or custom fields rather than staying embedded in prose.

---

## Relationship to RMF

The SABER occupies a narrow position in the security engineering lifecycle, between the point where a program's requirements are selected and the point where they are implemented. The NIST Risk Management Framework (RMF) provides the recognizable scaffold for that position, as the RMF relationship diagram below shows:

```mermaid
%%| label: fig-rmf-relationship
%%| caption: Figure 1-1: RMF Relationship
flowchart TB
    A["RMF Step 2: Select<br/>the CCSD, drafted by the PMO ISSE,<br/>reviewed by the SCA, approved by the AO"] --> B["RMF Step 2.5: Design<br/>the SADD, produced by the PMO ISSE using the SABER"]
    B --> C["RMF Step 3: Implement<br/>the Security Implementation Plan, finalized by the PMO ISSE and performer engineers"]

    style B stroke-dasharray: 5 5
```

Step 2.5 is drawn with a dashed border because RMF does not name it, which reflects that the SABER fills a position RMF leaves open rather than one it defines. The subsections below place the SABER against each of the three stages.

### RMF Step 2: Select

In RMF, Step 2 selects the security controls for a system and tailors them to its categorization. The document that governs this step depends on the program. DoD systems follow DoD RMF under DoDI 8510.01, with the DoD Cloud Computing Security Requirements Guide adding impact-level requirements for cloud-hosted systems at IL5 and IL6, while special access programs follow JSIG and intelligence community systems follow ICD 503. In every case, the PMO ISSE drafts the program's Categorization and Control Selection Document (CCSD), which records the information types the system holds, their provisional impact values, and the proposed control selection and tailoring. The Security Control Assessor (SCA) then reviews the draft, and the AO approves it. The approved CCSD is the requirement set the PMO ISSE translates into the program's SADD using the SABER.

This approval carries real consequences. The same NIST SP 800-53 control catalog, categorized and tailored under CNSSI 1253, yields different baselines depending on the system's categorization, its applicable overlays, its cloud impact level, and the AO's risk-acceptance decisions. For this reason, the SABER does not assume a single fixed baseline, and its pillar and focus area structure holds without modification regardless of how a program's tailoring lands. Instead, the Control Mapping Methodology described later absorbs that variability by mapping each AO-approved control set onto the SABER's leaf outcomes.

### The Missing RMF Step 2.5: Design

RMF moves directly from Step 2, which selects and tailors the controls, to Step 3, which implements them, with no official step in between. Yet a tailored control set is not a design. Someone still has to group related controls into coherent subsystems, decide what a reasonable architecture looks like across cloud, on-premises, and cyber-physical environments, and determine how disciplines that no single control family owns, such as automation and posture visualization, get built in. When this design work is skipped, controls tend to be implemented reactively and component by component, with no one having reasoned about how they interact as a system. Security is then assembled after the fact rather than designed in from the outset.

The SABER exists to fill exactly that gap. It is the missing Step 2.5, the place where a tailored requirement set becomes the program's SADD before any tool is chosen or any control is stood up. Here, the PMO ISSE applies the SABER against the AO-approved CCSD and produces the SADD, a structured hierarchy of pillars, focus areas, and concrete deliverables that together satisfy the tailored requirement set. This is the single most important structural fact about the SABER, since it defines what the framework is responsible for: the design that sits between selected requirements and their implementation, and nothing more.

### RMF Step 3: Implement

RMF's Step 3 implements the selected controls, and in the SABER's terms, this step is the Security Implementation Plan. The PMO ISSE works with performer engineers to carry the SADD into that plan, selecting the actual tools, cloud services, or on-premises products and sequencing the rollout around the program's constraints. In short, Step 2.5 defines what must be built, while Step 3 decides what to build it with and in what order.

Each of the three stages is authored, maintained, and versioned independently, and each rests on a different authority. First, requirement selection belongs to the AO, who approves the CCSD after the PMO ISSE drafts it and the SCA reviews it. Second, the design belongs to the PMO ISSE. Third, implementation belongs to the PMO ISSE and performer engineers together. Though the PMO ISSE drafts both the CCSD and the SADD, the two stay separate, since the CCSD records what the AO has decided the program must satisfy and the SADD records how the program intends to satisfy it. A draft CCSD the AO has not yet approved is therefore not a requirement set a SADD can be built against. Ultimately, conflating these stages collapses a division of labor that exists for a reason, whether the SABER starts specifying products or the requirement set starts specifying architecture. These are different kinds of work, done by different roles, on different timelines.

---

## The POMAV Model

This document is organized around **POMAV**, the SABER's operational implementation model. The SABER is the governing framework document, which names the pillars and focus areas and holds them together under a common philosophy. POMAV, in turn, realizes that framework as a concrete hierarchy of focus areas, capabilities, outcomes, and activities that a PMO ISSE can apply to produce a program's SADD. One defines the shape and intent while the other does the governing, much as a constitution establishes a government that then governs. This split mirrors the NIST Cybersecurity Framework, where the framework document states the outcomes and the core functions carry them out.

### Why POMAV

POMAV consists of five elements, namely three foundational pillars and two cross-cutting disciplines. All five are named as verbs, Protect, Operate, Manage, Automate, and Visualize, rather than as nouns. The verb form keeps the model action-oriented, so a PMO ISSE or performer engineer who reads "Protect" or "Automate" understands it as something to do rather than a category to file work under. Additionally, the verb form lets POMAV read coherently at every level of the hierarchy, since a pillar is a verb and the focus areas beneath it describe how that verb is carried out across a lifecycle.

The three-plus-two structure follows from the fact that not every security function fits into a single pillar. Protect, Operate, and Manage are foundational because each maps to a distinct phase of a security program: building defenses, running real-time defensive operations, and governing the program that does both. Automate and Visualize, on the other hand, are not phases but engineering disciplines that apply to all three pillars at once. Placing either one inside a single pillar would wrongly imply that automation matters more to Manage than to Protect or Operate. For example, a CI/CD pipeline's automated SAST gate (Protect/Application) and a SOAR playbook's automated containment action (Operate/Response) are equally genuine instances of the same engineering discipline.

Each foundational pillar breaks down into a fixed five-level hierarchy that carries the framework from strategic intent down to buildable work, as the POMAV hierarchy diagram below shows:

```mermaid
%%| label: fig-pomav-hierarchy
%%| caption: Figure 1-2: POMAV Hierarchy
flowchart TD
    Pillar["Pillar<br/>(Protect / Operate / Manage)"] --> FocusArea["Focus Area"]
    FocusArea --> Capability
    Capability --> Outcome["Outcome (leaf)"]
    Outcome --> Activity
```

There are five levels to this hierarchy. First, a **pillar** is one of the three foundational verbs. Second, a **focus area** is a lifecycle-phase grouping within a pillar, such as Identity within Protect or Detection within Operate. The SABER avoids calling this level a domain, since a security domain already means an environment under one security policy, the sense a cross domain solution uses. Third, a **capability** groups related outcomes within a focus area and exists for organizational purposes only. Fourth, an **outcome** is a leaf-level control or deliverable, which makes it the actual unit of design intent the framework produces and the unit the Control Mapping Methodology traces to NIST SP 800-53. Lastly, an **activity** is the atomic, buildable unit of work beneath an outcome, as well as the unit the Outcome and Activity Metadata Methodology rates for effort, cost, and time.

This hierarchy maps directly onto a generic issue-tracker structure of initiative, epic, story, and task. Pillars and focus areas become initiatives and epics, while capabilities group the stories within an epic. Once the Security Implementation Plan is finalized, each outcome becomes a story and each activity becomes one of its tasks without any restructuring. The same hierarchy is also useful beyond the issue tracker. For instance, a program's System Security Plan or Security Assessment Plan can adopt the same pillar, focus area, and capability structure in place of an ad hoc control-family ordering, gaining the same navigability without the SABER governing or producing either document.

Every focus area, capability, outcome, and activity heading also carries a stable identifier on the heading itself. Each focus area has a two-letter code: **ID** for Identity, **DI** for Device and Infrastructure, **NE** for Network and Environment, **AP** for Application, **AI** for Artificial Intelligence, **DA** for Data, **DE** for Detection, **RS** for Response, **RC** for Recovery, **GV** for Governance, **RK** for Risk, and **CO** for Compliance. Capabilities, outcomes, and activities then nest a dotted-decimal number onto that code, such as **AP-1** for a capability, **AP-1.1** for an outcome beneath it, and **AP-1.1.1** for an activity beneath that. Numbers are assigned once, in document order, and are never renumbered or reused. A later addition therefore goes after the last existing sibling even when it would read better elsewhere, which is the same discipline NIST SP 800-53 follows for its own controls. As a result, every outcome and activity has a short, stable handle that holds in this document, in an issue tracker, and in the SCTM, and that handle is deliberately unrelated to the control IDs the Control Mapping Methodology cites.

### Foundational Pillars

**P (Protect) → Zero Trust Protections.** Protect covers the technical controls and security architecture needed to defend DoW cloud, on-premises, and cyber-physical systems and data. It is named for, and aligned with, DoW's zero trust strategy. The operating assumption across Protect is that no user, device, or system component is trusted because of its network location, and each of its six focus areas enforces and verifies that assumption in a different technical dimension.

**O (Operate) → Defensive Cyber Operations.** Operate covers the real-time security functions needed to maintain awareness of and respond to threats once Protect's defenses are in place. While Protect concerns prevention and architecture, Operate concerns the ongoing discipline of watching for failure, responding when it occurs, and restoring normal operations afterward.

**M (Manage) → Mission Assurance Management.** Manage covers the governance, risk, and compliance functions needed to design, oversee, and continuously improve the security program as a whole. It answers a different kind of question than Protect or Operate. Rather than asking how to defend a system or respond to an incident, it asks how to know the whole program is working and who is accountable for deciding what working means. The name draws on DoW's Information Assurance (IA) heritage, treating governance, risk, and compliance as a mission-assurance function rather than as bureaucratic overhead.

### Cross-Cutting Disciplines

**A (Automate) → Program Engineering Automation.** Automate applies engineering discipline across all three foundational pillars. It covers the scripting, tooling, pipelines, and engineering practices that eliminate manual effort, enforce consistency, and let the program operate at scale. A security program built and maintained as an engineered system is more consistent, more auditable, and more scalable than one run through ad hoc manual processes. This holds whether that system is a CI/CD pipeline's SAST gate, a SOAR platform's containment playbook, or a GRC team's policy-as-code repository. AI assistance in security work, such as an assistant that drafts a threat model, is an instance of Automate. The Governance focus area's AI Assistance in Security Functions sets the terms every such activity meets.

**V (Visualize) → Security Posture Visualization.** Visualize surfaces the status, health, and posture of all three foundational pillars in a consumable, actionable form. Through dashboards, metrics, and reporting, it gives program leadership and stakeholders continuous awareness across Zero Trust Protections, Defensive Cyber Operations, and Mission Assurance Management. This supports informed decision-making and helps the program identify gaps before they mature into realized risks.

Automate and Visualize are cross-cutting because they serve all three foundational pillars equally rather than belonging to any one of them. That equal service is what keeps them from becoming a fourth and fifth pillar, which is why POMAV expresses them as tags on, and activities within, existing pillar content instead.

---

## Pillar Focus Areas In Depth

Each foundational pillar is composed of core focus areas. This section describes the purpose of each focus area and how it relates to its siblings.

### Protect (Zero Trust Protections)

Protect's six focus areas together cover the full technical surface a zero trust architecture must defend:

- **Identity** ensures that only authorized users and devices can access systems and resources, which makes it the anchor focus area of zero trust. Nearly every other Protect focus area either consumes an identity assertion, such as network access control validating device identity or data access tied to user entitlements, or exists to protect identity infrastructure itself.
- **Device and Infrastructure** secures the devices, cloud infrastructure, and platforms that users and systems rely on to operate. This physical, virtual, and cloud-hosted compute surface is where identity assertions are exercised and where attacks most often land first.
- **Network and Environment** controls the flow of data and limits exposure across system boundaries. Its segmentation and boundary enforcement keep an endpoint or identity compromise from spreading laterally.
- **Application** ensures that software is developed, deployed, and maintained securely. It extends zero trust principles into the CI/CD pipeline itself, so the software supply chain producing a system's applications is held to the same verification standard as the runtime environment.
- **Artificial Intelligence** addresses the security of AI and ML systems across their lifecycle. It extends the development-to-deployment discipline established for conventional software to risks specific to this class of system, such as data poisoning, model extraction, adversarial inputs, prompt injection, and jailbreaking, which a conventional application security program does not natively cover.
- **Data** ensures that sensitive information is protected at rest, in transit, and in use. It is the focus area every other Protect focus area ultimately exists to defend, since identity, endpoint, network, application, and AI controls all serve in the end to prevent unauthorized access to or disclosure of data.

Zero trust replaces a single hardened perimeter with verification repeated at every zone transition. For this reason, the zero trust boundary diagram below places Identity as a cross-cutting rail alongside every zone, from the untrusted caller down to the data, rather than as a single gate at the outer edge. It also places Network Visibility beside it as the telemetry layer watching every zone at once, and both are drawn with dotted lines:

```mermaid
%%| label: fig-zero-trust-boundary
%%| caption: Figure 1-3: Zero Trust Boundary
flowchart TB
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

    WORK --> DATA["Data (DA)<br/>the asset every other focus area ultimately defends"]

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

Operate's three focus areas form an ordered operational sequence:

- **Detection** identifies anomalous activity, indicators of compromise, and control failures as they occur. It converts Protect's defensive posture into active situational awareness through telemetry, SIEM correlation, and both signature-based and behavioral detection.
- **Response** executes coordinated actions to contain, investigate, and neutralize threats before they affect mission capability, turning Detection's findings into concrete containment, eradication, and coordination actions.
- **Recovery** returns affected systems and capabilities to a known good state after an incident, minimizing mission disruption and ensuring continuity of operations. In doing so, it closes the loop by restoring the defended baseline Protect originally established.

This Detection, Response, and Recovery sequence is the SABER's most direct point of alignment with the NIST Cybersecurity Framework, since it mirrors CSF's Detect, Respond, and Recover functions, three of the six CSF 2.0 defines. The incident lifecycle diagram below traces that sequence as a live incident moves through it, with standing readiness capabilities shown as dashed inputs rather than steps in the flow. It also closes with a lessons-learned loop back into Detection, which keeps the sequence from being read as a one-time, linear process:

```mermaid
%%| label: fig-incident-lifecycle
%%| caption: Figure 1-4: Detect/Respond/Recover Incident Lifecycle
flowchart TB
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
        RECON["System Restoration and<br/>Reconstitution<br/>RC-3.6"]
    end

    RESTORE --> LESSONS["Systemic Lessons Learned Process<br/>RS-3.7"]
    LESSONS -.-> DET

    PREP["Incident Preparation<br/>IRP, team, notification (RS-1, RS-4)"] -.-> CREATE
    CP["Contingency Planning<br/>CP (RC-4)"] -.-> RESTORE
```

### Manage (Mission Assurance Management)

Manage's three focus areas cover the oversight functions that keep Protect and Operate accountable and continuously improving rather than static:

- **Governance** establishes the policies, architecture, and organizational structures that define how the program is designed and who is accountable for security decisions. As a result, Protect and Operate's technical decisions trace back to an accountable authority rather than to implicit engineering convention.
- **Risk** analyzes threats and vulnerabilities, processes findings from across the program, makes informed risk decisions, and drives remediation of identified gaps. In other words, it converts the raw findings from Detection and Governance into prioritized, resourced remediation work.
- **Compliance** continuously collects evidence, assesses control effectiveness, and monitors the program's security posture to show that requirements are met on an ongoing basis. It produces the evidentiary record referenced in the Design Intent vs. Compliance Evidence section below.

The POMAV pillar and focus area overview below summarizes the structure described across this section, showing the three foundational pillars with their focus areas and Automate and Visualize spanning all three as cross-cutting disciplines, drawn with dotted lines.

```mermaid
%%| label: fig-pomav-overview
%%| caption: Figure 1-5: POMAV Pillar and Focus Area Overview
flowchart TB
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

Every leaf outcome in the outline records the NIST SP 800-53 controls it addresses, and most activities' guidance names which of those citations they carry, so the mapping reaches the activity level without being repeated there. The few outcomes whose scope no control describes, such as a design document or an authorization package, are left unmapped and explain why. This section defines how that mapping is performed.

The methodology complements the separately maintained requirements traceability artifact but does not replace it, and that artifact remains the system of record for compliance evidence. Having said that, a PMO ISSE still needs to know which controls a design decision is meant to satisfy in order to make sound architecture choices. If that knowledge lived only in a separate artifact maintained on a different cadence, the SABER's own outcomes would be left without architectural direction. Thus, the mapping methodology belongs in the framework.

### The Mapping Process

The mapping proceeds through five steps:

1. **Baseline Selection.** The system's security categorization, established under FIPS 199 and CNSSI 1253 and captured in the program's **security categorization** outcome, determines the applicable NIST SP 800-53 Rev 5 baseline. That baseline is Low, Moderate, or High across confidentiality, integrity, and availability.
2. **Tailoring.** The PMO ISSE drafts the tailoring in the program's CCSD, including any applicable overlays, such as SAP, classified information, privacy, intelligence community, cloud computing, and cross domain solution overlays, along with the cloud impact-level requirements that apply at IL5 and IL6. Once the SCA has reviewed the draft and the AO has approved it, the result is the tailored control set the SABER's leaf outcomes must collectively satisfy.
3. **Control-to-Outcome Mapping.** Each control and enhancement in the tailored set is mapped to one or more leaf outcomes that implement it, using standard 800-53 notation such as **AC-2**, **AC-2(1)**, or **SC-13**. The mapping cites the most specific enhancement that matches what the outcome implements, so an AO is not left guessing which one is satisfied, and it cites the base control alone only when no enhancement fits better. However, the mapping need not be one-to-one in either direction. A single outcome may satisfy several controls at once, as a secrets vault access policy touches several access-control and audit controls, while a single control may need several outcomes, potentially across pillars, to be fully satisfied.
4. **Full vs. Partial Satisfaction.** Each mapping is annotated **(full)** or **(partial)**, which indicates whether the outcome satisfies the control on its own or only contributes toward it. This distinction carries into downstream traceability, since a control satisfied entirely by partial contributions needs all of those outcomes tracked together.
5. **Gap Identification.** A tailored control with no corresponding outcome anywhere in the outline is a framework gap, and it is resolved one of two ways. Either a new outcome is added to close it, or the control is noted as addressed outside the SABER's scope entirely. The clearest instance of the latter is the personnel and physical controls, which the PSO owns rather than any SABER pillar (the Scope section above).

### Worked Example

Consider **AC-2(1)**, automated system account management. First, the PMO ISSE confirms that **AC-2(1)** is present in the program's tailored baseline (Steps 1 and 2). Next, the PMO ISSE identifies which outcomes implement automated account management, and in the SABER there are two. The Identity focus area's Account Lifecycle and Identity Data Quality automates synchronization with the authoritative source and deprovisioning, while Identity Proofing and Enrollment automates provisioning at enrollment. Because each covers only part of the control, both are annotated **AC-2(1) (partial)** and tracked jointly, whereas an outcome that covered the whole requirement alone would be annotated **(full)**.

### Design Intent vs. Compliance Evidence

The mapping recorded through this methodology establishes which controls a design decision is intended to address, and that is its entire purpose. It does not substitute for the implementation statements, assessment evidence, or continuous monitoring records that show a control is implemented and operating effectively. Those remain the responsibility of the separately maintained requirements traceability artifact and the program's **Security Controls Traceability Matrix (SCTM)** outcome, which reconciles the SABER's design-level mapping against the System Security Plan (SSP). The SSP, in turn, documents how each control is actually implemented once the Security Implementation Plan's tool and product decisions have been carried out. Ultimately, treating a mapping entry as compliance evidence in its own right would defeat the purpose of keeping the SABER architectural rather than evidentiary.

---

## Outcome and Activity Metadata Methodology

### Why Structured Metadata

Once the Security Implementation Plan is finalized and carried into an issue tracker, with each outcome as a story and each activity as one of its tasks, every outcome and activity carries a defined set of metadata fields. Formalizing this schema, rather than leaving each PMO ISSE to invent ad hoc fields, follows from the durability argument made earlier in this document. A consistent schema lets metadata survive the move from this document's prose into an issue tracker's labels and custom fields, and it keeps two programs' tailored instances of the SABER comparable to each other.

### Outcome-Level and Activity-Level Fields

Each metadata field applies to one level of the hierarchy, either the outcome or the activity. A field belongs at the outcome level when it describes the outcome as a whole and does not meaningfully vary across its activities. On the other hand, a field belongs at the activity level when it describes the buildable unit of work, since its value often differs between sibling activities. For example, an outcome with one mandatory technical activity and one optional procedural activity would lose a real distinction if Control Type or Maturity Model were recorded once at the outcome level.

Description applies at both levels, since an outcome needs its own overall statement and an activity's description has to go beyond what its title conveys. Supplemental Guidance, however, applies at the activity level only. At the outcome level, the reasoning behind each value is written into the field it explains, as described below for NIST Control Mapping, Deployment Type, Affected Components, and Security Impact. As a result, a reader finds the justification for a citation or an environment right next to it.

NIST Control Mapping stays at the outcome level because the Control Mapping Methodology maps controls directly to leaf outcomes. Deployment Type, Affected Components, and Security Impact also apply at the outcome level, since they describe the outcome's scope rather than any one activity within it.

Control Type, Cross-Cutting Discipline, Maturity Model, ConMon Activity, Level of Effort, Cost, and Time Estimation apply at the activity level. These fields describe the atomic unit of estimable, buildable work, and an outcome's overall effort, cost, timeline, and maturity are simply a rollup of its activities rather than an independently assessed value.

### Field-by-Field Discussion

**Description** (outcome and activity) is free text stating what the outcome or activity requires beyond what its title conveys. At the outcome level, it runs two to four sentences and stays close to imperative, since an outcome is a concrete deliverable. At the activity level, it is a single imperative sentence written as the task instruction itself.

**NIST Control Mapping** (outcome) records the controls and enhancements the outcome addresses, per the Control Mapping Methodology, as a list with one entry per citation. Each entry names the control in standard notation with its satisfaction annotation, such as **AC-2(1) (full)** or **SC-28 (partial)**, and then gives the reasoning for that citation. Specifically, it states what the outcome does that the control requires and, for a partial claim, which other outcomes hold the rest and are tracked together with it.

Controls that were considered and deliberately not claimed are recorded in a final **Declined** entry with the reason for each, which is most often that another outcome already holds the control or that its subject lies outside the SABER's scope. Recording what was declined is as useful to an assessor as recording what was claimed, since it shows that a missing citation was a decision rather than an oversight. An outcome whose scope no control describes records **None** and keeps the Declined entry explaining why.

**Control Type** (activity) classifies the activity, which tells an assessor what kind of evidence to expect:

- **Technical**: enforced by a system
- **Process**: a workflow or procedure performed by people
- **Documentation**: an artifact or record requirement

**Cross-Cutting Discipline** (activity) is a structured field recording whether the activity is an instance of one of POMAV's cross-cutting disciplines, so the designation carries into an issue tracker as a proper label rather than staying embedded in prose:

- **Automate**: the activity is an instance of Program Engineering Automation: scripting, tooling, pipelines, or engineering practice that eliminates manual effort and enforces consistency
- **Visualize**: the activity is an instance of Security Posture Visualization: a dashboard, metric, or report that surfaces status, health, or posture in a consumable, actionable form
- **None**: the activity is not an instance of either cross-cutting discipline

**Deployment Type** (outcome) records which environments the outcome applies to. This lets the PMO ISSE and performer engineers filter the outline down to their actual deployment footprint, since a program is unlikely to need every outcome in every environment it operates:

- **Cloud**: hosted on a commercial or Government cloud service provider's infrastructure
- **On-Premises**: hosted on infrastructure the program owns and operates directly, outside any cloud provider
- **Hybrid**: spans both cloud and on-premises infrastructure, with the outcome applying across the boundary between them
- **Cyber-Physical System (OT/ICS)**: a system that monitors or controls physical processes and equipment, such as SCADA, PLCs, industrial control systems, and aerial or space vehicles
- **Air-Gapped/Isolated**: physically or logically disconnected from external networks, with no routine external connectivity

Each value that applies carries a short rationale, and an environment that does not apply is listed as excluded with its reason. The field is a union across the outcome's activities, meaning an environment is listed if any activity applies there, while an activity whose reach is narrower than its outcome's says so in its own guidance. As a result, filtering by environment never hides an applicable activity.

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

Each top-level value is divided into the finer sub-values listed above, and an outcome cites the most specific level that is true of its scope. For example, an outcome that touches only key hardware cites **Cryptographic Hardware/HSM** rather than bare **Compute**, while the bare category is cited only when the outcome genuinely spans most of it. As with Deployment Type, the field is a union across the outcome's activities, and each cited value carries a short rationale.

**Security Impact** (outcome) rates how significant the outcome is to the program's security posture, so the PMO ISSE and performer engineers can weigh its priority accordingly:

- **Low**: the outcome strengthens defense-in-depth or closes a narrow gap where other controls provide meaningful compensating coverage
- **Moderate**: the outcome closes a real gap that materially increases risk if missing, with only partial compensating coverage elsewhere
- **High**: the outcome addresses a foundational or high-consequence control whose absence creates a largely uncompensated path to compromise

The rating judges only the consequence of the outcome's absence, since whether its controls appear in a given baseline is a tailoring question the CCSD answers rather than an input to Security Impact. Where the reason for a rating is worth stating, it follows the value on the same line, as in "Moderate, since the outcome closes no technical exposure of its own." A bare value means nothing more needs saying.

**Maturity Model** (activity) classifies an activity into one of three tiers. The scale stays at three tiers because a maturity tier answers a near-binary question, namely whether the activity is required for ATO. Though a large set of mandatory activities can feel hard to achieve all at once, phasing that work is the Security Implementation Plan's job rather than a reason to add intermediate tiers:

- **Level 1**: Mandatory, required for ATO
- **Level 2**: Recommended, strengthens ATO posture
- **Level 3**: Optimal, best practice beyond minimum ATO requirements

Maturity levels are assigned against the NIST SP 800-53B Moderate baseline as a reference, since the SABER cannot know any one program's categorization in advance. An activity is Level 1 only if at least one control it carries is in that baseline. However, this is a necessary condition rather than a sufficient one. A broad baseline control such as SI-4 or IR-4 is met by many activities together, so an activity that is one optional way of contributing to it can still sit at Level 2. An activity carrying no control citation of its own, such as the review of a plan, is levelled by judgment. The same is true of an activity whose controls sit outside the system baselines by design, which includes the program management (PM) family and the privacy controls that NIST allocates organization-wide or to a separate privacy baseline. It also includes controls that national or DoD policy mandates, such as AU-14 under CNSSD 504, IR-9 for spillage, CM-7(3) for PPSM registration under DoDI 8551.01, and AC-4(20) for cross domain solutions under DoDI 8540.01.

A program categorized higher or lower than Moderate, or tailored under CNSSI 1253 and its overlays, should re-derive Maturity against its own baseline as part of tailoring. Here, each Level 2 activity carrying a control the program's baseline adds is re-levelled against it, and most become Level 1, while an activity whose controls are tailored out drops accordingly. A program at the High baseline does this for each activity carrying a control only the High baseline selects, and an overlay-driven baseline does the same for the controls it adds.

**ConMon Activity** (activity) classifies how often an activity is performed:

- **One-Time**: performed once, with no recurring cadence
- **Periodic**: further qualified with a cadence of **Annual**, **Semi-Annual**, **Quarterly**, **Monthly**, or **Event-Driven**, the last covering trigger-based review patterns already used throughout the document, such as a CCSD update that occurs on system change rather than on a fixed calendar
- **Continuous**: performed on an ongoing, always-on basis rather than at discrete intervals

**Level of Effort** (activity) rates engineering and labor intensity independent of calendar time. The scale is qualitative rather than numeric, story-point-style estimation, because a PMO ISSE populating this framework is triaging effort across hundreds of activities at a planning level rather than estimating sprints:

- **Low**: a single, well-understood change executable by one person or a small team using existing tools with no new infrastructure
- **Moderate**: a scoped build requiring some new configuration, integration, or cross-team coordination within an existing platform's capabilities
- **High**: a substantial build spanning multiple systems or teams that may require new tooling or custom integration work
- **Extensive**: a large-scale, multi-team effort requiring new infrastructure, platform adoption, or organization-wide process change

**Cost** (activity) uses the same four-tier scale as Level of Effort, assessed separately for **One-Time (implementation/capital)** and **Recurring (licensing/operational)** costs. The split matters because many activities, particularly tooling and vault or HSM services, carry an ongoing cost distinct from their initial build-out:

- **Low**: negligible new spend, reusing existing tooling or budget with no new procurement
- **Moderate**: a modest new line item, such as a small tool subscription or limited-scope services engagement
- **High**: a significant new line item requiring budget approval, such as a new platform license or a meaningful services engagement
- **Extensive**: a major capital or recurring commitment requiring program-level budget planning, such as a new platform acquisition, enterprise licensing, or a sustained staffing commitment

**Time Estimation** (activity) is a calendar-time bucket independent of Level of Effort, since an activity can be high-effort but fast when enough people are assigned, or low-effort but slow because of approval bottlenecks:

- **Immediate**: less than one sprint
- **Short-term**: 1–3 months
- **Medium-term**: 3–6 months
- **Long-term**: 6+ months

**Supplemental Guidance** (activity) is optional free text for implementation notes, caveats, or references that do not belong in the single-sentence Description, including which of the outcome's control citations the activity carries. It is included only when it adds something the Description does not.

---

## References

The SABER is grounded in, and aligned with, the following standards, frameworks, and reference documents, which are grouped by the part of the SABER they inform.

**Authorization and categorization**

- **NIST SP 800-37 Rev 2**: Risk Management Framework for Information Systems and Organizations. This is the RMF itself, whose Select and Implement steps frame the Relationship to RMF section and the Design step the SABER supplies between them.
- **DoDI 8510.01**: Risk Management Framework for DoD Systems, the authorization framework for DoD systems outside the special access and intelligence communities, including those hosted at IL5 and IL6.
- **DoD Cloud Computing SRG**: the DoD Cloud Computing Security Requirements Guide, which defines the cloud impact levels, IL5 and IL6 among them, and the additional requirements a cloud-hosted DoD system carries at each.
- **DoD Secure Cloud Computing Architecture (SCCA)**: the DoD reference architecture for connecting cloud enclaves through a boundary cloud access point, which the Network and Environment focus area's Authorized Cloud Access Point Integration is written to.
- **JSIG**: the Joint Special Access Program (SAP) Implementation Guide, the authorization framework for special access programs. It is written against NIST SP 800-53 Revision 4, while the SABER cites Revision 5 (the Scope section).
- **ICD 503**: Intelligence Community Directive 503, the authorization framework for intelligence community information systems.
- **DoDM 8140.03**: Cyberspace Workforce Qualification and Management Program, which sets the qualification each DoD cyber work role requires and which Security Roles and Responsibilities applies.
- **FIPS 199**: Standards for Security Categorization of Federal Information and Information Systems, which defines the Low, Moderate, and High impact levels the **security categorization** outcome assigns and the Control Mapping Methodology's Baseline Selection step starts from.
- **NIST SP 800-60**: Guide for Mapping Types of Information and Information Systems to Security Categories, the information type catalog the CCSD draws its provisional impact levels from.
- **CNSSI 1253**: Committee on National Security Systems Instruction 1253, the categorization and control baseline standard for national security systems, which complements FIPS 199.
- **NIST SP 800-171**: Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations, the requirement set the Governance focus area's contract security requirements flow down to suppliers handling CUI.
- **DFARS 252.204-7012**: Safeguarding Covered Defense Information and Cyber Incident Reporting, the contract clause that binds DoD contractors to NIST SP 800-171 and that the Governance focus area's CUI flow-down requirement applies.

**Controls and assessment**

- **NIST SP 800-53 Rev 5**: Security and Privacy Controls for Information Systems and Organizations, Revision 5, the control catalog underlying the Control Mapping Methodology.
- **NIST SP 800-53B**: Control Baselines for Information Systems and Organizations, whose Moderate baseline is the reference the Maturity Model field is calibrated against.
- **NIST SP 800-53A**: Assessing Security and Privacy Controls in Information Systems and Organizations. Its examine, interview, and test methods inform the Risk focus area's Security Assessment Plan and Security Assessment Report (SAR) and the Compliance focus area's Control Assessment Scheduling and Security Control Assessment.
- **NIST SP 800-84**: Guide to Test, Training, and Exercise Programs for IT Plans and Capabilities, which informs the graduated plan testing and exercises the Response and Recovery focus areas run for the IRP and the contingency plan.
- **NIST CSF 2.0**: the NIST Cybersecurity Framework 2.0, with its Govern, Identify, Protect, Detect, Respond, and Recover core functions. The Operate pillar's Detection, Response, and Recovery focus areas mirror three of the six, the Governance focus area corresponds to the Govern function CSF 2.0 added, and the relationship between the SABER and POMAV is itself modeled on the relationship between CSF and its core functions.
- **OSCAL**: the Open Security Controls Assessment Language, NIST's machine-readable format for ATO artifacts, which underlies the framework's doc-as-code and GRC engineering automation.

**Risk and monitoring**

- **NIST SP 800-30**: Guide for Conducting Risk Assessments, which informs the Risk focus area's risk assessment methodology, likelihood and impact scoring, and threat-source characterization.
- **NIST SP 800-39**: Managing Information Security Risk, which informs the Risk focus area's risk framing, its risk tolerance, and its three-tiered approach across organization, mission, and system.
- **NIST SP 800-137**: Information Security Continuous Monitoring (ISCM) for Federal Information Systems and Organizations, which informs the Compliance focus area's ISCM strategy, metrics, and monitoring and assessment frequencies.
- **DoDI 8530.01**: Cybersecurity Activities Support to DoD Information Network Operations, the source of the cyber defense service provider alignment the Response focus area carries.
- **CNSSD 504**: Directive on Protecting National Security Systems from Insider Threat, the basis for the Detection focus area's User Activity Monitoring.
- **CISA BOD 26-04**: Prioritizing Security Updates Based on Risk, the model for the Device and Infrastructure focus area's vulnerability prioritization. It binds civilian agencies, not national security systems, so the SABER adopts its method rather than its mandate.
- **MITRE ATT&CK**: the adversary tactics and techniques knowledge base the Detection focus area measures its detection coverage against.

**Architecture, engineering, and supply chain**

- **DoW Zero Trust Strategy and Reference Architecture**: the DoW-wide zero trust adoption strategy that the Protect pillar, Zero Trust Protections, is aligned with.
- **NIST SP 800-63**: Digital Identity Guidelines, whose identity, authenticator, and federation assurance levels the Identity focus area's proofing and authentication outcomes are written to.
- **NIST SP 800-157**: Guidelines for Derived Personal Identity Verification (PIV) Credentials, which the Identity focus area's credential issuance follows for derived credentials on mobile devices.
- **CNSSI 1300**: the certificate policy for the National Security Systems Public Key Infrastructure, which governs the NSS PKI hardware tokens the Identity focus area issues to users of SECRET networks.
- **DoDI 8540.01**: Cross Domain (CD) Policy, which requires a cross domain solution to come from the national baseline list and which CDS Product Selection and Baseline List Compliance applies.
- **DoDI 8551.01**: Ports, Protocols, and Services Management (PPSM), which the Network and Environment focus area's Ports, Protocols, and Services Matrix (PPSM) registers against.
- **DISA STIGs and SRGs**: the Security Technical Implementation Guides and Security Requirements Guides that serve as the configuration hardening basis for the Protect pillar's baselines, checklists, and drift monitoring. They also include the Application Security and Development STIG the Application focus area assesses against.
- **DoW Enterprise DevSecOps Reference Design**: DoW's reference architecture for secure software delivery pipelines, which informs the continuous integration, continuous delivery, and CtF capabilities of the Application and Artificial Intelligence focus areas.
- **NIST SP 800-218**: the Secure Software Development Framework (SSDF), NIST's set of secure software development practices, which informs the Application focus area's planning, development, build, and delivery capabilities.
- **SLSA**: Supply-chain Levels for Software Artifacts (OpenSSF), the supply chain integrity specification whose v1.0 Build track levels and provenance format the Application focus area's build provenance and attestation outcome is written to.
- **OWASP ASVS and SAMM**: the Application Security Verification Standard and the Software Assurance Maturity Model. The Application focus area derives its non-functional security requirements from ASVS at a program-selected verification level, while SAMM serves as a maturity reference for that focus area's capability assessment and gap analysis.
- **NIST SP 800-161 Rev 1**: Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations, which informs the Governance focus area's Supply Chain Risk Management capability and its supply chain risk management plan (SCRM).

**Cryptography**

- **FIPS 140-3**: Security Requirements for Cryptographic Modules, the module validation standard the Data focus area's approved cryptographic module baseline selects against.
- **CNSSP 15**: the national policy on using public standards to protect national security systems, which sets the NSA-approved algorithms and key sizes that classified data requires beyond FIPS 140-3 validation.
- **NSA Cybersecurity Advisory PP-26-4956**: the December 2026 advisory on immediate actions toward post-quantum cryptography, whose inventory, mitigation, supplier readiness, and weak cryptography detection actions the Data focus area's Post-Quantum Cryptography Readiness outcome carries.
- **NSA CSfC Capability Packages**: the Commercial Solutions for Classified (CSfC) capability packages, the published designs a layered commercial solution must follow to protect classified data, as the Data focus area's NSA-approved cryptography requirement allows.

**Focus-area-specific**

- **IEC 62443**: the industrial automation and control system security series, whose zone-and-conduit model the OT segmentation, filtering, and device outcomes across the Protect and Operate pillars are written to.
- **CCSDS SDLS**: the Consultative Committee for Space Data Systems Space Data Link Security protocol, which protects the confidentiality and integrity of the uplinks and downlinks the Network and Environment focus area's space link outcomes cover.
- **NIST AI RMF**: the NIST Artificial Intelligence Risk Management Framework (AI 100-1), which informs the Governance focus area's Responsible AI Policy and Principles and its AI/ML regulatory mapping.
- **MITRE ATLAS**: the adversarial threat landscape for AI systems, whose attack technique taxonomy the Artificial Intelligence focus area's threat modeling and component vetting and the Governance focus area's program-level AI threat assessment draw on.
- **OWASP Machine Learning Security Top 10 and Top 10 for LLM Applications**: the OWASP risk lists the Artificial Intelligence focus area's threat taxonomy adoption can draw on alongside MITRE ATLAS.
- **OWASP Securing Agentic Applications Guide and Agentic AI Threats and Mitigations**: the OWASP GenAI Security Project's builder and defender guide (version 2.0) and its companion threat list, which inform the Identity focus area's AI Agent Identities and the Artificial Intelligence focus area's agentic serving controls.
- **NIST AI 600-1**: the Generative AI Profile of the NIST AI RMF, which asks for go/no-go deployment thresholds without prescribing their values, the position the Artificial Intelligence focus area's Robustness Requirements Definition takes.
- **DoD Developmental Test and Evaluation of AI-Enabled Systems Guidebook**: the DoD guidance on mapping model metrics to mission effect and characterizing worst-case performance, which informs how the Artificial Intelligence focus area sets a use case's assurance level.
- **DoD Artificial Intelligence Cybersecurity Risk Management Tailoring Guide**: the DoD guidance that authorizes the hosting system through RMF and assesses each model on its own evidence ("Assess Only"), the pattern the Governance focus area's Model Assessment Evidence Annex follows.
- **OpenSSF MLSecOps Whitepaper**: *Visualizing Secure MLOps (MLSecOps): A Practical Guide for Building Robust AI/ML Pipeline Security* (OpenSSF, 2025), reference material informing the Artificial Intelligence focus area's AI/ML security controls, whose stage order that focus area's capabilities follow.
