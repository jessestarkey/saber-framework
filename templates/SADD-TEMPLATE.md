# Security Architecture and Design Document (SADD) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Security Architecture and Design Document per the SABER (see [01-saber-intro.md](../framework/01-saber-intro.md)). The SABER defines the SADD as RMF's missing "Step 2.5: Design" artifact. A PMO ISSE produces it by applying the SABER's pillar/focus area/capability/outcome hierarchy against the program's AO-approved Categorization and Control Selection Document (CCSD). Replace every `[bracketed]` placeholder, and delete the guidance callouts (blockquotes like this one) once a section is populated. Also delete any focus area or capability that the program's categorization and tailoring genuinely places out of scope. However, don't leave a focus area section empty without saying so explicitly, as Section 5 explains.
>
> **What this document is, and is not** (carry these boundaries into the populated version, don't just read them here):
> - **Not the program's requirements traceability artifact.** This document records design intent, meaning which outcome is meant to satisfy which control. It does not record implementation narratives, assessment results, or continuous monitoring status. Those live in the separately maintained traceability artifact and, downstream, in the SSP.
> - **Not the Security Implementation Plan.** Name no specific tools, vendors, or products here. Describe a control by what it does ("secrets vault access policy configuration") rather than by the commercial product that happens to implement it. Each activity does carry the SABER framework's own qualitative Level of Effort, Cost, and Time Estimation tiers (Section 4) as a tool-agnostic baseline. Once a tool is selected, the SIP's job is to refine that baseline into tool-specific figures, an actual budget, and a calendar rollout plan, not to invent estimates from nothing.
> - **Not the SSP.** This document states what the program will build, while the SSP records what it built, so per-control implementation statements belong there rather than here.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SADD Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[PMO ISSE name/role]` |
| Approved By | `[approving authority per the program's policy hierarchy]` |
| Classification / Handling | `[marking]` |
| Security Categorization | `[Low / Moderate / High, see Section 2]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Append a new row for every revision significant enough to warrant one, and never edit or renumber a prior row. A SADD is a living document, so revise it whenever the AO retailors the requirement set, an overlay is applied, the categorization changes, or the fielded architecture diverges from what this document describes.

---

## 1. Purpose and Scope

`[One or two paragraphs stating that this SADD translates the requirement set the AO approved in the CCSD for [program name] into an implementable security architecture, applying the SABER framework's POMAV model (Protect, Operate, Manage, Automate, Visualize). It sits between RMF Step 2 (Select), which yields the tailored requirement set, and RMF Step 3 (Implement), which yields the Security Implementation Plan, and its own boundary ends where implementation begins.]`

**Boundary case-outs (if any):** `[Note anything explicitly outside this program's scope, such as personnel and physical security. The SABER itself excludes that area as the focus area of the PSO or equivalent (the SSO for SCI) rather than the PMO ISSE's.]`

---

## 2. System Categorization and Tailoring Basis

| Element | Value |
|---|---|
| Authorization Framework | `[DoD RMF (DoDI 8510.01) / JSIG / ICD 503]` |
| Cloud Impact Level (DoD Cloud Computing SRG) | `[IL5 / IL6 / not cloud-hosted]` |
| FIPS 199 / CNSSI 1253 Impact Level (Confidentiality) | `[Low / Moderate / High]` |
| FIPS 199 / CNSSI 1253 Impact Level (Integrity) | `[Low / Moderate / High]` |
| FIPS 199 / CNSSI 1253 Impact Level (Availability) | `[Low / Moderate / High]` |
| Resulting NIST SP 800-53 Rev 5 Baseline | `[Low / Moderate / High]` |
| Categorization and Control Selection Document (CCSD) | `[version and AO approval date of the CCSD (`CCSD-TEMPLATE.md`) this SADD is built against]` |

`[State how the baseline was determined, namely that the PMO ISSE drafts the CCSD, the SCA reviews it, and the AO approves it, and reference the approved CCSD version. This is the input the Control Mapping Methodology's Baseline Selection step consumes, so this SADD does not re-derive it.]`

**Applicable overlays.** CNSSI 1253 tailoring can stack several overlay types independently of one another. Check every one that applies rather than assuming SAP-specific is the only relevant one. This is the same breadth the SABER's own Control Mapping Methodology tailors against in its Tailoring step (`01-saber-intro.md`):

| Overlay | Applies? | Notes |
|---|---|---|
| SAP Overlay(s) | `[Yes/No]` | `[name the specific SAP overlay(s), where the program is a SAP under JSIG]` |
| Classified Information Overlay | `[Yes/No]` | |
| Privacy Overlay (Low / Moderate / High) | `[Yes/No, and if yes, which tier]` | `[based on PII sensitivity, not the system's own C/I/A categorization]` |
| Intelligence Community (IC) Overlay | `[Yes/No]` | |
| Space Platform Overlay | `[Yes/No]` | |
| Cloud Computing Overlay | `[Yes/No]` | `[for a cloud-hosted DoD system, also record the SRG impact-level requirements above]` |
| Cross Domain Solution (CDS) Overlay | `[Yes/No]` | `[if the program includes a CDS per Network and Environment's Cross Domain Solution Transfer Procedures]` |
| `[other overlay applicable to this program]` | `[Yes/No]` | |

> **Adjacent compliance regimes, not CNSSI overlays.** Accessibility (Section 508 / the Rehabilitation Act) is a real and often mandatory requirement for a fielded system. However, it is not selected through CNSSI 1253's overlay mechanism the way the overlays above are, because it doesn't modify the NIST SP 800-53 control baseline. Track it, and anything similarly adjacent such as environmental, safety, or export control, separately rather than folding it into the overlay table above. That way a reader can't mistake it for a control-baseline tailoring decision: `[note applicable adjacent regimes and who owns them here, or reference where the program tracks them]`

---

## 3. Architecture Overview

`[1–2 paragraphs summarizing the program's architecture at a glance. Cover its cloud/on-premises/hybrid/cyber-physical/air-gapped footprint, its major system boundaries, and a pointer to an architecture diagram if one exists. Detail belongs in Section 5, since this is the orientation a reader gets before descending into it.]`

**Deployment footprint for this program:** `[check all that apply, per the SABER's Deployment Type taxonomy]`
- [ ] Cloud
- [ ] On-Premises
- [ ] Hybrid
- [ ] Cyber-Physical System (OT/ICS)
- [ ] Air-Gapped/Isolated

**Affected Components footprint for this program.** This is the SABER's own finer-grained filter, one level below Deployment Type, and a parent category being in scope does not mean every sub-value under it is. For example, a program can field `AI/ML System` while never fine-tuning anything. In that case, `Fine-Tuned Model` stays unchecked, and every outcome scoped specifically to it drops out of Section 5, even though the AI/ML focus area overall stays in scope. That includes Continuous Training's capability and any activity whose own Affected Components cite `Fine-Tuned Model` rather than the bare parent. Check every sub-value the program actually has, not just the parent category:

- [ ] **Compute**
    - [ ] Virtual Machine/Server
    - [ ] Container
    - [ ] Container Orchestration Control Plane
    - [ ] Serverless/Platform Service
    - [ ] Cryptographic Hardware/HSM
    - [ ] Cloud Account/Subscription/Tenant Boundary
- [ ] **Storage/Database**
    - [ ] Database Service
    - [ ] Object/File Storage
    - [ ] Artifact/Model Registry
    - [ ] Removable Media
    - [ ] Message Queue/Event Stream
    - [ ] Cache
    - [ ] Search Index
    - [ ] Analytics/Warehouse Service
    - [ ] Vector Store/Embedding Index
    - [ ] Security Information and Event Management (SIEM) Platform
    - [ ] Secrets Vault
    - [ ] Backup/Archive Repository
- [ ] **Network Infrastructure**
    - [ ] Routing/Switching Fabric
    - [ ] Wireless/RF Infrastructure
    - [ ] Segmentation Policy
    - [ ] Network Firewall
    - [ ] Load Balancer/Reverse Proxy/API Gateway
    - [ ] Web Application Firewall
    - [ ] DDoS Protection
    - [ ] Intrusion Detection/Prevention System (IDPS)
    - [ ] Service-Native/Resource-Level Firewall
    - [ ] DNS Infrastructure
    - [ ] Remote Access/VPN Gateway
    - [ ] Network Access Control (NAC)
    - [ ] Private Connectivity/Dedicated Circuit
    - [ ] Managed Service Network Integration
    - [ ] Cross-Domain/Boundary Transfer
    - [ ] Industrial Protocol Filtering (OT DPI)
    - [ ] OT/ICS Zone-Conduit Segmentation (IEC 62443)
    - [ ] OT/ICS Passive Network Monitoring
    - [ ] Network Telemetry/Monitoring Platform
- [ ] **Identity Platform**
    - [ ] Directory/Platform Core Infrastructure
    - [ ] Identity Lifecycle and Governance
    - [ ] Human Authentication
    - [ ] Cloud Workload/Native Platform Identity
    - [ ] Application and Service Account Identity
    - [ ] AI Agent Identity
    - [ ] OT/Legacy Device Identity
    - [ ] Privileged Access Management
    - [ ] PKI/Certificate Authority
    - [ ] External/Federated Trust
- [ ] **Device/Workstation**
    - [ ] Managed Device (Laptop/Desktop)
    - [ ] Mobile Device
    - [ ] Virtual Desktop Infrastructure (VDI)
    - [ ] Privileged Access Workstation (PAW)
- [ ] **Application/API**
    - [ ] First-Party/Custom Application Code
    - [ ] Third-Party Dependency (Embedded Library/Package)
    - [ ] Self-Hosted Third-Party Application (COTS)
    - [ ] API/Interface Contract
    - [ ] Client-Side/Browser-Executed Code
    - [ ] Third-Party Runtime Service Dependency
    - [ ] Infrastructure-as-Code (IaC)
    - [ ] CI/CD Pipeline
- [ ] **AI/ML System**
    - [ ] Third-Party API Model
    - [ ] Self-Hosted Model
    - [ ] Base/Pretrained Model
    - [ ] Fine-Tuned Model
    - [ ] Foundation Model
    - [ ] Embedding Model
    - [ ] Retrieval-Augmented Generation (RAG)
    - [ ] AI Agent
    - [ ] Prompt/Instruction Layer
    - [ ] AI Interface/Inference Endpoint
- [ ] **OT/ICS Device**
    - [ ] Industrial Controller/SCADA
    - [ ] Legacy IT (Unpatchable, Non-Industrial)
    - [ ] Edge/Embedded AI Device

**POMAV summary:**

| Element | Role in this program |
|---|---|
| **Protect** (Zero Trust Protections) | `[which of Identity, Device and Infrastructure, Network and Environment, Application, Artificial Intelligence, Data are in scope, and why any are excluded]` |
| **Operate** (Defensive Cyber Operations) | `[scope note for Detection, Response, and Recovery]` |
| **Manage** (Mission Assurance Management) | `[scope note for Governance, Risk, and Compliance]` |
| **Automate** (cross-cutting) | `[how the program applies automation discipline across pillars, as a rollup of `[A]`-tagged / Cross-Cutting Discipline: Automate activities lives in Section 8]` |
| **Visualize** (cross-cutting) | `[how the program surfaces posture, as a rollup of `[V]`-tagged / Cross-Cutting Discipline: Visualize activities lives in Section 8]` |

---

## 4. Reusable Outcome and Activity Block (copy this pattern into Section 5)

> Every SABER leaf outcome selected into this program's architecture gets one of these blocks, and every activity beneath an in-scope outcome gets a nested activity item beneath it. Copy this pattern once per outcome, and once per activity within it, under the relevant focus area or capability heading in Section 5, and then delete this section.
>
> **Outcome-level fields** mirror the SABER's own Outcome-Level Metadata Methodology, so don't invent new fields.
>
> **Activity-level fields** carry forward four design classifications (Control Type, Cross-Cutting Discipline, Maturity Model, ConMon Activity) and three qualitative planning tiers (Level of Effort, Cost, Time Estimation). All seven come directly from the SABER framework's own per-activity metadata. None of them require a tool or vendor to already be selected, since the framework writes its tiers (e.g., "Moderate effort," "Short-term") tool-agnostically, just as it writes the outcome-level fields. Carrying them into the SADD gives the Security Implementation Plan a populated baseline to refine into tool-specific figures, an actual budget, and calendar dates. Otherwise, the SIP would have to re-derive effort, cost, and time estimates from nothing. Sequencing itself still comes from two things this SADD captures. First, the Maturity Model tier sets the order, since Level 1 (mandatory) work precedes Level 2 (recommended), which precedes Level 3 (optimal). Second, the source text's Description or Supplemental Guidance may call out a structural dependency between activities (e.g., "consumes the anchor established by X"). Carry that guidance text forward rather than dropping it, because it is the dependency graph the SIP sequences against.
>
> Markdown heading depth bottoms out at the outcome (`######`), which sits six levels deep once nested under a `###` pillar, `####` focus area, and `#####` capability. As a result, activities are **not** their own heading, so use the bold list-item pattern shown below instead.

###### `[Outcome ID, e.g. ID-1.1]`: `[Outcome Title]`

**Design Intent:** `[State what this outcome requires in this program's terms. Adapt the SABER's own outcome Description to the program's specific context rather than copying it verbatim.]`

**NIST Control Mapping:**
- `[Control ID (full/partial)]`: `[why full or partial, and if partial, what other outcome(s) carry the rest]`

**Deployment Type:** `[which of Cloud / On-Premises / Hybrid / Cyber-Physical System (OT/ICS) / Air-Gapped/Isolated this outcome applies to in this program]`

**Affected Components:** `[which of the SABER's eight top-level Affected Components categories, and sub-values where the scope is narrower than the parent category]`

**External Dependencies:** `[systems, services, or common-control providers this outcome's design assumes, such as an inherited enterprise identity provider, a cloud platform's native control, or another program's common control]`

**Security Impact:** `[Low / Moderate / High, per the SABER's rating criteria]`

**Activities:**

- **`[Activity ID, e.g. ID-1.1.1]`: `[Activity Title]`**
    - **Description:** `[what this activity requires, adapted to the program the same way Design Intent is. Carry forward any dependency on a sibling activity named in the source's Supplemental Guidance, since that is the sequencing signal the SIP needs.]`
    - **Control Type:** `[Technical / Process / Documentation]`
    - **Cross-Cutting Discipline:** `[Automate / Visualize / None]`
    - **Maturity Model:** `[Level 1 (Mandatory, required for ATO) / Level 2 (Recommended) / Level 3 (Optimal)]`
    - **ConMon Activity:** `[One-Time / Periodic (Annual / Semi-Annual / Quarterly / Monthly / Event-Driven) / Continuous]`
    - **Level of Effort:** `[Low / Moderate / High / Extensive]`
    - **Cost:** `[One-Time: Low/Moderate/High/Extensive; Recurring: Low/Moderate/High/Extensive]`
    - **Time Estimation:** `[Immediate (<1 sprint) / Short-term (1–3 months) / Medium-term (3–6 months) / Long-term (6+ months)]`
    - **Supplemental Guidance:** `[optional, so omit the line entirely if the source outcome carries none]`

- `[repeat one item per activity beneath this outcome]`

---

## 5. Pillar, Focus Area, and Capability Design

> Work through each focus area below. For a focus area entirely out of scope for this program, say so explicitly with a one-line rationale rather than deleting the heading. A missing section reads as an oversight, while a scoped-out section reads as a decision. Within an in-scope focus area, add a `#####` capability heading, one level below the `####` focus area heading, for each relevant SABER capability, titled exactly as the framework titles it. Under each capability, add one outcome block (Section 4's pattern, at `######`) per selected outcome, and nest that outcome's in-scope activities inside it as bold list items per Section 4's Activities pattern.
>
> Before adding a block, check the candidate outcome's own Affected Components against Section 3's footprint, not just whether its parent focus area is in scope. A focus area being in scope doesn't mean every outcome inside it applies. For example, an AI/ML program with no `Fine-Tuned Model` in its Section 3 footprint skips Continuous Training's outcomes and any other activity whose own Affected Components cite that sub-value specifically. Likewise, a program with no `Cyber-Physical System (OT/ICS)` deployment skips outcomes scoped to `OT/ICS Device`. When an outcome's Affected Components sit at the bare parent category rather than a sub-value, treat it as in scope whenever any checked sub-value under that category applies. Apply the same scope test to each individual activity beneath an in-scope outcome. An outcome can stay in scope while one of its own activities drops out because it is scoped narrowly to an excluded component or environment.

### Protect (Zero Trust Protections)

#### ID: Identity

`[In scope or out of scope, with a rationale if out of scope]`

`[Capability and outcome blocks]`

#### DI: Device and Infrastructure

`[Capability and outcome blocks]`

#### NE: Network and Environment

`[Capability and outcome blocks]`

#### AP: Application

`[Capability and outcome blocks]`

#### AI: Artificial Intelligence

`[Capability and outcome blocks. If the program fields no AI/ML systems, state that explicitly rather than omitting the focus area.]`

#### DA: Data

`[Capability and outcome blocks]`

### Operate (Defensive Cyber Operations)

#### DE: Detection

`[Capability and outcome blocks]`

#### RS: Response

`[Capability and outcome blocks]`

#### RC: Recovery

`[Capability and outcome blocks]`

### Manage (Mission Assurance Management)

#### GV: Governance

`[Capability and outcome blocks]`

#### RK: Risk

`[Capability and outcome blocks]`

#### CO: Compliance

`[Capability and outcome blocks]`

---

## 6. External System and Service Dependencies

> PL-8 requires the SADD to state its assumptions about and dependencies on external systems and services. This section rolls up every "External Dependencies" field from Section 5 into one traversable list. An assessor or a performer engineer should be able to read this table without hunting through every outcome block for the one dependency that matters to them.

| Dependency | Depended On By (Outcome ID(s)) | Nature of Dependency | Owning Party |
|---|---|---|---|
| `[e.g., enterprise identity provider]` | `[e.g., ID-1.2, ID-2.3]` | `[e.g., inherited common control for federated authentication]` | `[e.g., enterprise IT, not this program]` |

---

## 7. Control Mapping Coverage Summary

> Add one row per control or enhancement in the AO-tailored baseline, regardless of how many outcomes it takes to satisfy it. This table is the traversable index into Section 5, so once the SADD is approved, build the program's Security Controls Traceability Matrix from it rather than re-deriving the mapping a second time.

| Control ID | Full / Partial | Owning Outcome(s) | Pillar / Focus Area |
|---|---|---|---|
| `[e.g., AC-2(1)]` | `[Full / Partial]` | `[e.g., ID-1.1, ID-1.5]` | `[e.g., Protect / Identity]` |

---

## 8. Cross-Cutting Discipline Rollup (Automate / Visualize)

> Per the Control Mapping Methodology, Automate and Visualize are tagged on individual activities rather than structured as their own pillar. This section is optional at the SADD level, since the tagging itself lives at the activity level once the Security Implementation Plan populates full outcome and activity metadata. Include it if the program wants an early architecture-level view of where automation and posture-visualization discipline concentrate.

**Automate:** `[list or summarize the pipeline-integrated/tool-driven scans, gates, or automated-enforcement actions this architecture relies on]`

**Visualize:** `[list or summarize the dashboards/views/reporting this architecture relies on for posture awareness]`

---

## 9. Gap Register

> Per the Control Mapping Methodology's Gap Identification step, a tailored control with no corresponding outcome anywhere in this design is a framework gap. Resolve each gap in one of two ways, either by adding a new outcome to close it or by noting the control as addressed entirely outside this SADD's scope. Personnel and physical controls are the clearest instance of the latter, since the PSO or equivalent owns them rather than any SABER pillar.

| Control ID | Gap Description | Resolution | Status |
|---|---|---|---|
| `[control ID]` | `[why no outcome currently satisfies it]` | `[new outcome added / addressed outside SABER scope, and why]` | `[Open / Closed]` |

---

## 10. Approval and Periodic Review

**Approved By:** `[name, role, date]`

**Review Cadence:** `[the cadence fixed at approval, which this document is held to going forward and which changes only through the triggers below]`

**Revision Triggers:** `[AO retailoring of the requirement set, an overlay applied, a categorization change, or the fielded architecture diverging from what this document describes]`
