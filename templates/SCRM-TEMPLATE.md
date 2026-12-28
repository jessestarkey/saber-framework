# Supply Chain Risk Management Plan (SCRM) — Template

> **How to use this template.** This template is a fill-in scaffold for a program's Supply Chain Risk Management Plan under the SABER (`GV-3.5`, in [11-saber-governance.md](../framework/11-saber-governance.md)). It is the governing plan-type deliverable for the Governance focus area's Third-Party and Supply Chain Governance capability. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 14 activities from `GV-3.1`–`GV-3.5` route into the SCRM, which is the right unit for tracing NIST control coverage but the wrong unit for a document a person reads. Instead, this template groups the content-producing activities into **6 thematic sections** by subject. Each sibling activity under `GV-3.1`–`GV-3.4` that produces content below cites the SCRM in its own text, consistent with the SCRM's own outcome-level guidance. Third-Party Application Registration (`GV-3.1.4`) gives the framework's component-inventory obligation (`CM-8`) a holder for self-hosted third-party and vendor-hosted applications. It closes the same gap the AI/ML Governance Charter closes for vendor-hosted models. Six items are reference data or live registers that a person or system consults rather than narrative policy. These are the clause library's full text, the dependency map itself, two remediation registers, the completed supply chain risk assessment report, and the third-party application registry. They sit in an **appendix**, the same split the AMP, CMP, and IRP templates use.
>
> **How this document relates to others:**
> - **Technical supply-chain artifacts.** This capability's own introduction draws the line explicitly. Composition records, component acceptance, build provenance, and artifact signing belong to the Application focus area's Development and Continuous Integration capability (SBOM Generation, Vendor SBOM Intake, Dependency Review, Build Provenance/SLSA, Image Signing). Their model-estate counterparts belong to the Artificial Intelligence focus area (AI-BOM Generation, Model Provenance and Integrity Verification, Trusted Model Registry Source Validation). This plan's layer is organizational and contractual, covering who the program buys from and what it requires of them, rather than the technical pipeline that verifies what was actually delivered.
> - **The CMP and the device inventory.** The per-device firmware version, source, and verification-result record lives in the Device and Infrastructure focus area's device inventory, which is the same inventory Secure OT/Legacy Device Baselines uses to track approved firmware levels. This plan maintains no second inventory. It states the sourcing-and-verification *requirement*, while the CMP-adjacent device inventory holds the resulting per-device record.
> - **The Security Implementation Plan.** It selects the vendor-risk platform, contract-management tool, or inspection checklist product that implements this plan, and it is the record of that selection. This plan states each determination, such as which suppliers are qualified, what the risk-tiering criteria are, and what the clause library requires, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Governance focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `SR-1 (partial)`, `SR-2 (full)`, `SR-2(1) (full)` (`GV-3.5`). The claim on SR-2 is full, which makes this the fourth and last plan-type document in the framework grounded this way, alongside the CMP (`CM-9`, full), the IRP (`IR-8`, full), and the CP (`CP-2`, full). Each of the four stays a separate document for that reason rather than through a folding choice the SABER made on its own. `SR-2(1)`, SR-2's one enhancement, is the SCRM team itself, which Section 1 of this plan names.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SCRM Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Governance focus area ISSE / PMO ISSE, with the SCRM team, namely contracting, procurement, logistics, and the engineering owners of the OT estate]` |
| Approved By | `[the accountable authority per GV-3.5.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Governance focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking. This document names the program's critical suppliers and single-source dependencies and is a targeting aid for anyone who obtains it]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though the triggers that actually drive revision are external more often than internal, as Periodic Review and Revision below describes. This is a One-Time issuance (`GV-3.5.1`) that Periodic Review and Revision (`GV-3.5.3`) keeps current thereafter, not a document rewritten from scratch each cycle. The plan's supplier and dependency content may be more sensitive than its procedural content. In that case, consider distributing a procedural extract to the operating elements, such as receiving and contracting, and holding the full document to the approving authority and the SCRM team.

---

## Purpose and Scope

`[One paragraph. This SCRM consolidates what the Third-Party and Supply Chain Governance capability produces into a single governing document for [program name]. It covers the SCRM team and its roles, the vendor assessment process and risk-tiering criteria, and the contract clause standards. It also covers the supply chain risk assessment methodology and critical-dependency mapping approach, the sourcing, inspection, and firmware-verification requirements, and the component disposal and sanitization policy. As a result, the contracting, procurement, receiving, and engineering elements outside the security organization have one referenceable source for what the program requires of them.]`

---

## 1. SCRM Team and Roles

*Traces to `GV-3.5.1`.*

`[This section names the supply chain risk management team, which is a standing, cross-functional group drawing members from information systems security engineering, contracting, procurement, logistics, and the engineering owners of the OT estate. It identifies members by position rather than by individual name, and lists the activities this team leads.]`

---

## 2. Vendor Assessment and Risk Tiering

*Traces to `GV-3.1.1`, `GV-3.1.2`.*

`[This section defines the security questionnaire and assessment process every vendor completes before onboarding. The questionnaire includes questions on foreign ownership, control, or influence (FOCI) and on the vendor's own subordinate suppliers. The section also names the evidence or third-party certifications accepted in place of a direct answer, who reviews and adjudicates responses, and the disposition that allows an engagement to proceed. It then defines the criteria that place each vendor into a risk tier, namely data sensitivity, access held, and mission consequence of failure. Finally, it assigns a reassessment frequency to each tier, so higher-consequence vendors are revisited on a set schedule rather than only at contract renewal.]`

---

## 3. Contract Security Requirements

*Traces to `GV-3.2.1`, `GV-3.2.4`, `DA-3.2.3`.*

`[This section describes the library of reusable security clauses that acquisitions draw from. The clauses cover security functional and assurance requirements, documentation and its protection, and allocation of responsibility for security, privacy, and supply chain risk. They also cover acceptance criteria, right-to-audit and assessment access, notification obligations for compromises and audit results, developer security training and personnel screening, personnel and data handling terms, and the requirement to flow the same clauses down to subcontractors. The section explains how the library is tiered, so the clause set applied matches the size and risk of the acquisition rather than attaching every clause to every purchase. The clause text itself is not reproduced here, since it lives in an appendix. Contractors or other external parties may process, store, or transmit the program's controlled unclassified information on their own systems. Where they do, this section states the requirement they must meet, namely DFARS 252.204-7012 and NIST SP 800-171 for DoD contractors. It also states how that requirement is flowed into contracts and subcontracts, and how compliance is verified before CUI is shared. Finally, it states how suppliers of products that use public-key cryptography answer the post-quantum readiness questions ASD's ACSC, CISA, and NSA published, and where those answers are recorded against the cryptographic inventory in the KMP.]`

---

## 4. Supply Chain Risk Assessment and Dependency Mapping

*Traces to `GV-3.3.1`, `GV-3.3.2`.*

`[This section gives the method for assessing the supply chain risk carried by acquired software, hardware, and services. The method examines each source's origin, ownership and control, development and delivery practices, and support commitments. The section states the scoring scale used, which is the program's existing risk-assessment scale rather than a separate one. It also sets the trigger for updating an assessment, whether a fixed cadence or a material change to the supply chain, system, or operating environment. Additionally, it gives the method for mapping which components, services, and vendors the program's mission-essential functions depend on, drawing criticality from the existing asset register rather than re-rating it. Finally, it sets the concentration criteria that flag when a single supplier, component, or country of origin carries more dependency than the program accepts, including a check at least one tier below the direct supplier.]`

---

## 5. Sourcing, Inspection, and Firmware Provenance

*Traces to `GV-3.4.1`, `GV-3.4.2`, `GV-3.4.4`.*

`[This section requires procurement to source hardware only from original manufacturers, authorized resellers, and qualified suppliers. It names the evidence a supplier must provide to establish that status, and gives the approval path for exceptions forced by sole-source or obsolescence situations. It excludes sources that statute or a federal exclusion order prohibits and states how suppliers are re-screened when a new order issues. It defines the counterfeit and tamper indicators used to inspect incoming hardware at receipt and again when a serviced or repaired component returns. These indicators include packaging and seal integrity, markings, serial or lot verification, and physical characteristics. The section also gives the path for reporting a detected counterfeit to its source and to the named program roles. Finally, it requires firmware to come only from the manufacturer or an authorized distribution channel, with its signature or published hash verified before installation. The per-device verification record itself is kept in a separate device inventory, not in this plan.]`

---

## 6. Component Disposal and Sanitization

*Traces to `GV-3.4.5`.*

`[This section states the destruction or disposal technique required for a hardware or firmware component that is retired from service or replaced for a supply-chain reason, tied to the component's classification. The technique ensures nobody can recover the component for counterfeit re-introduction elsewhere in the supply chain, or retain it for the intelligence value its design and configuration carry.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations, just as the six sections above are. However, each is either a large reference document a reader consults by section rather than reads start to end, or a continuous tracking register, rather than narrative policy. Maintain each as living data, and reference it from here rather than transcribing it into the narrative.

**Standard Security Clause Library, full text** *(`GV-3.2.1`)*: `[the full text of every standard security clause the library defines, organized by acquisition tier, kept current with contracting and legal counsel]`

**Critical Component/Vendor Dependency Map** *(`GV-3.3.2`)*: `[the current dependency map itself, meaning the concentration findings for suppliers, components, and countries of origin flagged by the mapping methodology's criteria]`

**Vendor Assessment Findings Register and Supply Chain Risk Finding Register** *(`GV-3.1.3`, `GV-3.3.3`)*: `[two tracking registers kept current: every vendor assessment finding with its severity, the vendor's commitment, and its current state, escalated to a risk decision if the vendor cannot or will not close it, and every supply chain risk finding with its owner, planned treatment, and target date, tracked to closure or to an explicit risk decision]`

**Software/Hardware Supply Chain Risk Assessment, completed report** *(`GV-3.3.1`)*: `[the current output of the assessment methodology Section 4 defines, applied to the program's actual supplier and component population]`

**Third-Party Application Registry** *(`GV-3.1.4`)*: `[the per-application record for each self-hosted third-party or vendor-hosted product the program has adopted: vendor, product name and version, endpoint or environment, owner, criticality, and classification, linked to (not restating) that product's vendor risk tier, composition record, and contractual terms. Written once vendor assessment and tiering are recorded. These are entries in the program's authoritative inventory (`DI-1.1.1`), beside the first-party application records, not a separate register.]`

> **Note:** the per-device Firmware Provenance Record (`GV-3.4.4`'s output) is not tracked here. It lives in the Device and Infrastructure focus area's device inventory, alongside approved firmware levels. This plan states the sourcing-and-verification requirement (Section 5) but does not hold the resulting per-device record.

---

## Approval

> Per SCRM Review and Approval (`GV-3.5.2`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[the contracting, procurement, logistics, and engineering elements the plan assigns responsibilities to, and the SCRM team]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per SCRM Periodic Review and Revision (`GV-3.5.3`).

**Review Cadence:** Annual, as a floor. Unlike the framework's other plan-type deliverables, the trigger that actually drives revision here is more often external than internal.

**Revision Triggers (event-driven, not calendar-driven):**
- A supplier acquisition, ownership change, or public compromise
- A component reaching end of support
- A change in the program's supplier base or dependency picture
- An organizational or contracting change
- A finding from either remediation register, or from the dependency mapping refresh, that could only be closed by changing the plan
- A product substitution recorded in the Security Implementation Plan, for any product this document names
