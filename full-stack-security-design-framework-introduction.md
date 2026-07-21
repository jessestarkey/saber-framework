# Full Stack Security Design Framework (FSSDF)

## Introduction

### 1. Purpose and Scope

The Full Stack Security Design Framework (the FSSDF) is a security implementation framework for DoD programs. It provides a structured, implementable security architecture derived from JSIG, organized around **POMAV**, the FSSDF's operational implementation model.

The FSSDF is the governing framework document — the *what*. POMAV is the operational implementation model that realizes it — the *how*. This relationship mirrors the NIST Cybersecurity Framework (CSF) and its core functions.

The FSSDF is scoped by **content** rather than by audience, so it remains durable and extensible beyond any single program. "Framework" is used deliberately in place of "Guide": a framework implies structure and standards; a guide is advisory.

### 2. Relationship to the System Development Lifecycle and JSIG

The FSSDF occupies a specific position in the security design process, between the requirements phase and the implementation phase:

**Requirements Framework (JSIG) → FSSDF (design is tailored by the ISSE SETA) → Implementation Plan (tools are selected and implementation is finalized, by the ISSE SETA in coordination with performer engineers)**

The FSSDF is authored by the ISSE SETA (Systems Engineering and Technical Assistance), who translates the requirements JSIG establishes — as scoped by the Authorizing Official (AO) — into an implementable security architecture, tailored to their specific program.

The FSSDF is **not** the JSIG requirements traceability artifact. Each leaf item records which NIST SP 800-53 control(s) it addresses (see Section 8), but this reflects design intent, not compliance evidence — formal implementation narratives, assessment results, and control status are recorded and maintained in the separately-maintained JSIG traceability artifact. The FSSDF is also not the Implementation Plan: tool/product selection and environment-specific tailoring happen downstream, after the ISSE SETA has tailored the framework and defined what needs to be built.

Personnel and physical security (e.g., facility access, environmental controls, background investigation/clearance management, insider threat program) are intentionally out of scope. Under JSIG, those control families are owned by the Program Security Officer (PSO), separately from the ISSM/ISSE information system security scope this framework covers.

### 3. Intended Audience and Use

The FSSDF's primary audience is the ISSE SETA, who tailors the framework to a specific program and works with performer engineers to derive their issue-tracker Implementation Plan — epics, stories, and tasks — from the tailored architecture.

The outline is organized as a fixed hierarchy:

```
pillar (Protect / Operate / Manage)
  category
    subcategory
      item (leaf)
        task
```

which maps to a generic issue-tracker hierarchy (`initiative > epic > story > task`) common to Jira, Azure DevOps, Linear, GitLab, and similar tools.

Category and subcategory names are lifecycle-phase labels (e.g., "development and continuous integration," "continuous training"), not literal manifests of their contents — they mirror industry lifecycle conventions and should not be read as constraining which controls belong underneath them. The concrete controls and deliverables live at the leaf (item/task) level.

Two annotation conventions appear throughout the outline:

- **Cross-pillar/cross-layer relationships** are called out inline with narrative parenthetical annotations, e.g. `X (complements Y pillar's Z)` or `X (inherited from data pillar)`, to avoid duplicating content that already exists elsewhere.
- **Cross-cutting capability tags** — `[A]` (Automate) and `[V]` (Visualize) — are appended to leaf items/tasks that embody one of the FSSDF's cross-cutting capabilities (see Section 4.2). These capabilities never receive their own initiatives, epics, or stories; they are always expressed as tags on, or tasks within, existing items.

### 4. Framework Model: POMAV

POMAV consists of five domains — three foundational pillars and two cross-cutting capabilities. All five are verbs by design, making the model action-oriented and practitioner-friendly.

#### 4.1 Foundational Pillars

**P — Protect → Zero Trust Protections**
Encompasses the technical controls and security architecture necessary to defend DoD cloud and application systems and data.

**O — Operate → Defensive Cyber Operations**
Encompasses the real-time security functions necessary to maintain awareness and respond to threats across the program.

**M — Manage → Mission Assurance Management**
Encompasses the governance, risk, and compliance functions necessary to design, oversee, and continuously improve the security program.

#### 4.2 Cross-Cutting Capabilities

**A — Automate → Program Engineering Automation**
Applies engineering discipline across all three foundational pillars: scripting, tooling, pipelines, and engineering practices — including GRC engineering, doc-as-code, and policy-as-code — that eliminate manual effort, enforce consistency, and enable the program to operate at scale. Ensures the program is built and maintained as an engineered system rather than a manual process.

**V — Visualize → Security Posture Visualization**
Surfaces the status, health, and posture of all three foundational pillars in a consumable and actionable form. Through dashboards, metrics, and reporting, provides program leadership and stakeholders with continuous situational awareness — enabling informed decision-making and timely identification of gaps before they become risks.

Automate and Visualize are cross-cutting because they serve all three foundational pillars equally rather than belonging to any one.

### 5. Pillar Sub-Domains

Each foundational pillar is composed of core sub-domains, which correspond to the categories of the outline:

**Protect (Zero Trust Protections)**
- **Identity** — ensures only authorized users and devices can access systems and resources
- **Endpoint** — secures the devices and platforms that users and systems rely on to operate
- **Network** — controls the flow of data and limits exposure across system boundaries
- **Application** — ensures software is developed, deployed, and maintained securely
- **Model** — ensures machine learning is developed, deployed, and maintained securely
- **Data** — ensures sensitive information is protected at rest, in transit, and in use

**Operate (Defensive Cyber Operations)**
- **Detect** — identifies anomalous activity, indicators of compromise, and control failures as they occur
- **Respond** — executes coordinated response actions to contain, investigate, and neutralize threats before they impact mission capability
- **Recover** — returns affected systems and capabilities to a known good state following a security incident, minimizing mission disruption and ensuring continuity of operations

**Manage (Mission Assurance Management)**
- **Governance** — establishes policies, architecture, and organizational structures
- **Risk** — analyzes threats and vulnerabilities, processes findings, makes informed risk decisions, and drives remediation
- **Compliance** — continuously collects evidence, assesses control effectiveness, and monitors security posture

### 6. DoD Alignment

- **JSIG** aligns the FSSDF's requirements-framework relationship (Section 2) with the personnel/physical security boundary owned by the PSO.
- **Zero Trust** — Protect is explicitly named and structured around DoD's zero trust strategy and reference architecture.
- **CMMC** — the FSSDF's tiered Maturity Model (Section 9) is designed to be compatible with CMMC's tiered maturity-level philosophy.
- **CSRMC** — DoD's evolution of RMF, emphasizing continuous authorization over point-in-time ATOs; the ConMon Activity metadata field supports this alignment.
- Detect / Respond / Recover map to three of the five NIST CSF core functions.
- **Defensive Cyber Operations (DCO)** aligns with existing DoD doctrine.
- **Mission Assurance** carries DoD institutional weight from Information Assurance (IA) heritage.

### 7. GRC Engineering

GRC Engineering is a cross-cutting discipline within FSSDF/POMAV, living under Program Engineering Automation (Automate) and applied primarily to Mission Assurance Management (Manage), though it touches all three pillars. Key concepts:

- **Doc-as-code** — treating policies, procedures, and compliance documentation like code: stored in Git, reviewed via pull requests, versioned and deployed through CI/CD pipelines
- **Policy-as-code** — translating governance requirements into machine-enforceable rules in CI/CD pipelines and infrastructure
- **Bootstrapping** — standing up the GRC infrastructure and architecture
- **OSCAL automation** — generating machine-readable ATO artifacts for FedRAMP/DoD compliance

### 8. Control Mapping Methodology

Every leaf item/task's design is traceable to the NIST SP 800-53 control catalog. This section defines how that mapping is performed; it complements — but does not replace — the separately-maintained JSIG traceability artifact, which remains the system of record for compliance evidence (implementation narratives, assessment results, and continuous monitoring status).

1. **Baseline Selection** — The system's security categorization (FIPS 199 / CNSSI 1253 impact level, established under `security categorization` in the outline) determines the applicable NIST SP 800-53 control baseline (Low, Moderate, or High).
2. **Tailoring** — The AO-approved tailoring and any applicable SAP-specific overlays are applied to the baseline under JSIG, producing the tailored control set the FSSDF's leaf items must collectively satisfy.
3. **Control-to-Item Mapping** — Each control and applicable control enhancement in the tailored set is mapped to one or more outline leaf items that implement it, using standard 800-53 notation (e.g., `AC-2`, `AC-2(1)`, `SC-13`). A single leaf item may satisfy multiple controls; a single control may require multiple leaf items across one or more pillars to be fully satisfied.
4. **Full vs. Partial Satisfaction** — Each mapping is annotated `(full)` or `(partial)` to indicate whether the leaf item, on its own, fully satisfies the control or only contributes toward it.
5. **Gap Identification** — A tailored control with no corresponding leaf item is a framework gap: either a new leaf item is added to the outline, or the control is explicitly noted as addressed outside the FSSDF's scope (e.g., personnel/physical controls owned by the PSO under JSIG).
6. **Design vs. Evidence** — The mapping recorded here establishes which controls a design decision is intended to address. It does not substitute for the formal implementation statements, assessment evidence, or continuous monitoring records maintained in the separately-maintained JSIG traceability artifact.

### 9. Item Metadata Methodology

Every leaf item/task, once carried into an issue tracker as an epic/story/task, is expected to carry the following metadata fields. This section defines the schema and scales; populating these values across existing items in the outline is a separate follow-on effort.

- **Description** — free text; a concise statement of what the item requires, beyond its title.
- **NIST Control Mapping** — the NIST SP 800-53 control(s) and control enhancement(s) this item addresses (e.g., `AC-2(1) (full)`, `SC-28 (partial)`), per the Control Mapping Methodology (Section 8).
- **Control Type** — `Technical` (enforced by a system) / `Process` (a workflow/procedure performed by people) / `Documentation` (an artifact/record requirement).
- **Cross-Cutting Capability** — `Automate` / `Visualize` / `None` — formalizes the `[A]`/`[V]` tagging convention (Section 3) as a structured field so it survives import into an issue tracker as a proper label rather than staying embedded in prose.
- **Deployment Type** — which environment(s) the item applies to (multi-select): `Cloud` / `On-Premises` / `Hybrid` / `Cyber-Physical System (OT/ICS)` / `Air-Gapped/Isolated`.
- **Affected Components** — which technical surfaces the item touches (multi-select): `Compute (VM/container/serverless)` / `Storage/Database` / `Network Infrastructure` / `Identity Platform` / `Endpoint/Workstation` / `Application/API` / `ML Model/Artifact` / `OT/ICS Device`.
- **Security Impact** — `Low` / `Moderate` / `High` — reuses FIPS/CIA impact-level language for consistency with the outline's `security categorization` item. Kept at three tiers to stay aligned with the FIPS 199 standard it borrows from.
- **Maturity Model** — `Level 1 (Mandatory — required for ATO)` / `Level 2 (Recommended — strengthens ATO posture)` / `Level 3 (Optimal — best practice, beyond minimum ATO requirements)`. Kept at three tiers; making progress across large numbers of items within a tier manageable is the job of the Implementation Schedule (below), not additional maturity tiers.
- **ConMon Activity** — `One-Time (implemented once)` / `Periodic (reviewed/repeated on a defined cadence)` / `Continuous (ongoing, automated or standing capability)`. When `Periodic`, qualify with a cadence: `Annual` / `Semi-Annual` / `Quarterly` / `Monthly` / `Event-Driven` (the last covering trigger-based patterns used in the outline, e.g. "system change-driven" reviews).
- **Level of Effort** — `Low` / `Moderate` / `High` / `Extensive` — engineering/labor intensity, independent of calendar time.
- **Cost** — `Low` / `Moderate` / `High` / `Extensive` — assessed separately for `One-Time (implementation/capital)` and `Recurring (licensing/operational)`.
- **Time Estimation** — calendar-time bucket, independent of Level of Effort: `Immediate (<1 sprint)` / `Short-term (1–3 months)` / `Medium-term (3–6 months)` / `Long-term (6+ months)`.
- **Supplemental Guidance** — optional free text; implementation notes, caveats, or references that don't belong in the description itself.

**Implementation Schedule** is not a per-item field — it is a planned, program-level phasing/roadmap view built from the metadata above (particularly Maturity Model and Time Estimation), proposed as a separate appendix once the schema is populated.

### 10. Terminology and Acronyms

- **ATO** — Authority to Operate (compliance artifact, lives under Compliance)
- **ConMon** — Continuous Monitoring (compliance activity, feeds Risk decisions)
- **CSRMC** — DoD's evolution of RMF, emphasizing continuous authorization over point-in-time ATOs
- **DCO** — Defensive Cyber Operations (established DoD doctrine)
- **POA&M** — Plan of Action and Milestones (primarily Risk, straddles Compliance)
- **SAR** — Security Assessment Report (primarily Risk)
- **SCRM** — Supply Chain Risk Management (sub-domain under Manage → Governance)
- **SSP** — System Security Plan (Compliance artifact)

### 11. References

This framework is grounded in, and aligned with, the following external standards, frameworks, and reference documents:

- **JSIG** — Joint Special Access Program (SAP) Implementation Guide; the requirements framework this design tailors for national security systems
- **NIST SP 800-53** — Security and Privacy Controls for Information Systems and Organizations; the control catalog underlying the Control Mapping Methodology (Section 8)
- **FIPS 199** — Standards for Security Categorization of Federal Information and Information Systems; defines the Low/Moderate/High impact levels reused by the Security Impact field and the outline's `security categorization` item
- **CNSSI 1253** — Committee on National Security Systems Instruction 1253; the national security systems categorization/control-baseline standard, complementing FIPS 199
- **NIST CSF** — NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover core functions); POMAV's Operate pillar (Detect/Respond/Recover) mirrors three of its five core functions
- **OSCAL** — Open Security Controls Assessment Language; NIST's machine-readable format for ATO artifacts, underlying the framework's doc-as-code/GRC engineering automation
- **DoD Zero Trust Strategy and Reference Architecture** — the DoD-wide zero trust adoption strategy that the Protect pillar ("Zero Trust Protections") aligns with
- **DoD Enterprise DevSecOps Reference Design** — DoD's reference architecture for secure software delivery pipelines; informs the application and model pillars' development/CI, testing/CD, and CCTF categories
- **Microsoft Cloud Security Benchmark (MCSB) v2** — cloud security control benchmark guidance this framework's baseline configuration/hardening controls are based from
- **MLSecOps Whitepaper** — `OpenSSF_MLSecOps_Whitepaper.pdf` (OpenSSF); reference material informing the `model` pillar's ML/AI security controls
