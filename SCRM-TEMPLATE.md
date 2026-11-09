# Supply Chain Risk Management Plan (SCRM) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Supply Chain Risk Management Plan per the SABER framework (`saber-framework` repo, `GV-3.5`) — the Governance domain's Third-Party and Supply Chain Governance capability's governing plan-type deliverable. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 14 activities from `GV-3.1`–`GV-3.5` route into the SCRM — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups the content-producing activities into **6 thematic sections** by subject. Unlike the SCRM's own outcome-level guidance, this framework's exhaustive citation search found that none of the fourteen sibling activities under `GV-3.1`–`GV-3.4` cited the SCRM anywhere in their own text before this template's construction — every content item below required that fix at the source first. A later audit closed a further gap: `GV-3.1.4` (Third-Party Application Registration), added as a new activity once the framework's own component-inventory obligation (`CM-8`) turned out to have no holder for self-hosted third-party/vendor-hosted applications, the same gap the AI/ML Governance Charter closed for vendor-hosted models. Six items are reference data or live registers a person or system consults rather than narrative policy — the clause library's full text, the dependency map itself, two remediation registers, the completed supply chain risk assessment report, and the third-party application registry — pulled into an **appendix**, the same split the AMP, CMP, and IRP templates use.
>
> **What this document is, and is not:**
> - **Not a technical supply-chain artifact.** This capability's own introduction draws the line explicitly: composition records, component acceptance, build provenance, and artifact signing belong to the Application domain's Development and Continuous Integration capability (SBOM Generation, Vendor SBOM Intake, Dependency Review, Build Provenance/SLSA, Image Signing) and their model-estate counterparts to the Artificial Intelligence domain (AI-BOM Generation, Model Provenance and Integrity Verification, Trusted Model Registry Source Validation). This plan's layer is organizational and contractual — who the program buys from and what it requires of them — not the technical pipeline that verifies what was actually delivered.
> - **Not the CMP.** The per-device firmware version, source, and verification-result record is written into the Device and Infrastructure domain's device inventory, the same one Secure OT/Legacy Device Baselines tracks approved firmware levels in — not a second inventory this plan maintains. This plan states the sourcing-and-verification *requirement*; the CMP-adjacent device inventory holds the resulting per-device record.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which suppliers are qualified, what the risk-tiering criteria are, what the clause library requires — not the specific vendor-risk platform, contract-management tool, or inspection checklist product that implements it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Governance domain outcome narratives point here for specifics rather than restating them.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.9.1`).
>
> **This document's own NIST Control Mapping:** `SR-1 (partial)`, `SR-2 (full)`, `SR-2(1) (full)` (`GV-3.5`) — claimed full on SR-2, the fourth and last plan-type document in the framework grounded this way, alongside the CMP (`CM-9`, full), the IRP (`IR-8`, full), and the CP (`CP-2`, full) — each of the four stays a separate document for that reason, not a folding choice SABER made on its own. `SR-2(1)`, SR-2's one enhancement, is the SCRM team itself, which this plan's Section 1 names.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SCRM Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Governance domain ISSE / PMO ISSE, with the SCRM team — contracting, procurement, logistics, and the engineering owners of the OT estate]` |
| Approved By | `[the accountable authority per GV-3.5.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Governance domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking — this document names the program's critical suppliers and single-source dependencies and is a targeting aid for anyone who obtains it]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are external more often than internal — see Periodic Review and Revision, below. This is a One-Time issuance (`GV-3.5.1`) kept current by Periodic Review and Revision (`GV-3.5.3`) thereafter, not a document rewritten from scratch each cycle. Where the plan's supplier and dependency content is more sensitive than its procedural content, consider distributing a procedural extract to the operating elements (receiving, contracting) and holding the full document to the approving authority and the SCRM team.

---

## Purpose and Scope

`[One paragraph: this SCRM consolidates the SCRM team and its roles, the vendor assessment process and risk-tiering criteria, the contract clause standards, the supply chain risk assessment methodology and critical-dependency mapping approach, the sourcing/inspection/firmware-verification requirements, and the component disposal and sanitization policy produced across the Third-Party and Supply Chain Governance capability into a single governing document for [program name], giving contracting, procurement, receiving, and engineering elements outside the security organization one referenceable source for what the program requires of them.]`

---

## 1. SCRM Team and Roles

*Traces to `GV-3.5.1`.*

`[This section names the supply chain risk management team — a standing, cross-functional group drawing members from information systems security engineering, contracting, procurement, logistics, and the engineering owners of the OT estate — identifying members by position rather than by individual name, and lists the activities this team leads.]`

---

## 2. Vendor Assessment and Risk Tiering

*Traces to `GV-3.1.1`, `GV-3.1.2`.*

`[This section defines the security questionnaire and assessment process every vendor completes before onboarding, including questions on foreign ownership, control, or influence (FOCI) and on the vendor's own subordinate suppliers, the evidence or third-party certifications accepted in place of a direct answer, who reviews and adjudicates responses, and the disposition that allows an engagement to proceed. It also defines the criteria — data sensitivity, access held, and mission consequence of failure — that place each vendor into a risk tier, and the reassessment frequency assigned to each tier so higher-consequence vendors are revisited on a set schedule rather than only at contract renewal.]`

---

## 3. Contract Security Requirements

*Traces to `GV-3.2.1`, `GV-3.2.4`.*

`[This section describes the library of reusable security clauses acquisitions draw from — covering security functional and assurance requirements, documentation and its protection, allocation of responsibility for security, privacy, and supply chain risk, acceptance criteria, right-to-audit and assessment access, notification obligations for compromises and audit results, personnel and data handling terms, and the requirement to flow the same clauses down to subcontractors — and explains how the library is tiered so the clause set applied matches the size and risk of the acquisition rather than attaching every clause to every purchase. The clause text itself is not reproduced here; it lives in an appendix. Where contractors or other external parties process, store, or transmit the program's controlled unclassified information on their own systems, this section also states the requirement they must meet (DFARS 252.204-7012 and NIST SP 800-171 for DoD contractors), how it is flowed into contracts and subcontracts, and how compliance is verified before CUI is shared.]`

---

## 4. Supply Chain Risk Assessment and Dependency Mapping

*Traces to `GV-3.3.1`, `GV-3.3.2`.*

`[This section gives the method for assessing the supply chain risk carried by acquired software, hardware, and services — examining each source's origin, ownership and control, development and delivery practices, and support commitments — states the scoring scale used (the program's existing risk-assessment scale, not a separate one), and sets the trigger for updating an assessment, whether a fixed cadence or a material change to the supply chain, system, or operating environment. It also gives the method for mapping which components, services, and vendors the program's mission-essential functions depend on, drawing criticality from the existing asset register rather than re-rating it, and the concentration criteria used to flag when a single supplier, component, or country of origin carries more dependency than the program accepts, including checking at least one tier below the direct supplier.]`

---

## 5. Sourcing, Inspection, and Firmware Provenance

*Traces to `GV-3.4.1`, `GV-3.4.2`, `GV-3.4.4`.*

`[This section states the requirement that procurement source hardware only from original manufacturers, authorized resellers, and qualified suppliers, names the evidence a supplier must provide to establish that status, and gives the approval path for exceptions forced by sole-source or obsolescence situations. It defines the counterfeit and tamper indicators used to inspect incoming hardware at receipt and again when a serviced or repaired component returns — packaging and seal integrity, markings, serial or lot verification, and physical characteristics — and the path for reporting a detected counterfeit to its source and to the named program roles. It also states the requirement to obtain firmware only from the manufacturer or an authorized distribution channel and to verify its signature or published hash before installation; the per-device verification record itself is kept in a separate device inventory, not in this plan.]`

---

## 6. Component Disposal and Sanitization

*Traces to `GV-3.4.5`.*

`[This section states the destruction or disposal technique required for a hardware or firmware component that is retired from service or replaced for a supply-chain reason, tied to the component's classification, so that the component cannot be recovered for counterfeit re-introduction elsewhere in the supply chain or retained by others for the intelligence value its design and configuration carry.]`

---

## Appendix: Reference Data and Live Registers

> The items below are reusable, program-wide determinations the same way the six sections above are — but each is either a large reference document a reader consults by section rather than reads start to end, or a continuous tracking register, not narrative policy. Maintain each as living data and reference it from here rather than transcribing it into the narrative.

**Standard Security Clause Library, full text** *(`GV-3.2.1`)* — `[the full text of every standard security clause the library defines, organized by acquisition tier, kept current with contracting and legal counsel]`

**Critical Component/Vendor Dependency Map** *(`GV-3.3.2`)* — `[the current dependency map itself — the concentration findings for suppliers, components, and countries of origin flagged by the mapping methodology's criteria]`

**Vendor Assessment Findings Register and Supply Chain Risk Finding Register** *(`GV-3.1.3`, `GV-3.3.3`)* — `[two tracking registers kept current: every vendor assessment finding with its severity, the vendor's commitment, and its current state, escalated to a risk decision if the vendor cannot or will not close it; and every supply chain risk finding with its owner, planned treatment, and target date, tracked to closure or to an explicit risk decision]`

**Software/Hardware Supply Chain Risk Assessment, completed report** *(`GV-3.3.1`)* — `[the current output of the assessment methodology Section 4 defines, applied to the program's actual supplier and component population]`

**Third-Party Application Registry** *(`GV-3.1.4`)* — `[the per-application record for each self-hosted third-party or vendor-hosted product the program has adopted: vendor, product name and version, endpoint or environment, owner, criticality, and classification, linked to (not restating) that product's vendor risk tier, composition record, and contractual terms. Written once vendor assessment and tiering are recorded — the third-party counterpart to the Application domain's own first-party application registry, which this plan does not duplicate.]`

> **Note:** the per-device Firmware Provenance Record (`GV-3.4.4`'s output) is not tracked here. It lives in the Device and Infrastructure domain's device inventory, alongside approved firmware levels — this plan states the sourcing-and-verification requirement (Section 5) but does not hold the resulting per-device record.

---

## Approval

> Per SCRM Review and Approval (`GV-3.5.2`).

**Approved By:** `[name, role — the accountable authority]`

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
