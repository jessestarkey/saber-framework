# System Security Plan (SSP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's System Security Plan per the SABER framework (`saber-framework` repo, `GV-5.3`). "An architecture states what a program intends to build and the SSP records what it did" — this is the realized counterpart to the SADD's prospective design and the Security Implementation Plan's prospective tool choices. It carries `High` Security Impact for two reasons: `PL-2` and `PL-1` are both drawn into every categorization tier's baseline, and it is the single document an assessor reads to learn what the program claims to have done.
>
> **Write every outcome narrative from what the Security Implementation Plan actually delivered, not from what the SADD designed.** A narrative describing an intended product rather than the deployed one is the defect an assessor finds first.
>
> **What this document is, and is not:**
> - **Not the SADD.** The SADD states design intent; this states realized fact. Don't restate Design Intent here — reference the SADD outcome ID and write what was actually built against it.
> - **Not the Security Implementation Plan.** That plan is still prospective (tool chosen, not yet necessarily deployed everywhere); this plan is the record of what's actually in place. Reference the SIP's implementation record by outcome ID rather than re-deriving tool choices here.
> - **Not the SCTM, and not organized like one.** The Security Controls Traceability Matrix is the control-by-control checklist an assessor traverses row by row; this document is deliberately *not* a second rendering of that same list. Section 5's reusable unit is the SADD **outcome**, not the control — a narrative per outcome, listing its related controls without re-arguing them, telling the story of what the system does, doesn't do, or plans to do. `PL-2`'s "every control is implemented or planned" element is still satisfied, but through the outcome→control chain the SCTM makes traceable, not by this document separately enumerating controls one at a time. Citing `PL-2` against both would still count one obligation twice — the SCTM's row-by-row claim and this document's narrative claim stay reconciled (the SCTM's own review activity does this), not duplicated.
> - **Not the program's requirements traceability artifact.** That's a separately maintained evidentiary record outside the SABER's own scope; this plan feeds it, it isn't it.
>
> **This document's own NIST Control Mapping** (the SABER's `GV-5.3` outcome, which this template as a whole exists to satisfy): `PL-2 (full)`, split clause by clause across three activities of authorship — *developing* the plan's content (Sections 1-6, the bulk of this template) and *protecting* it (Section 7's marking and storage restrictions) both happen at authoring time; *approving and distributing* it happens at Section 8; *reviewing and updating* it on an ongoing basis happens at Section 9 — review is Section 9's clause alone, not Section 8's; Section 8's own stakeholder circulation is a different, non-`PL-2` sense of "review." The "every control implemented or planned" element of that same `PL-2` claim is discharged outcome by outcome in Section 5/6, each outcome narrative covering whatever controls its own NIST Control Mapping already cites, with the SCTM as the artifact that proves the chain from outcome to control is complete. `PL-1 (partial)`, the planning-family *procedures* dimension — the *policy* tier is held elsewhere, by the Governance domain's Security Policy Framework, the same disjoint-by-layer split that outcome records for `SC-1`/KMP, `IR-1`/IRP, and `SR-1`/SCRM; this document is the still-missing procedures counterpart. `PL-7 (partial)`, the CONOPS content in Section 2's Operational Context and Security Role Holders fields (how the system is used to accomplish the mission, its operational environment, and the individuals holding its key roles), partial because `PL-7` also covers relationships with other organizations that can extend past what fits here. **Declined:** `PL-4` is not touched — the Governance domain's Rules of Behavior and Acceptable Use Policy holds it in full.
>
> **Organizing principle.** The SABER's own introduction states that "a program's System Security Plan... can adopt the same pillar, domain, and capability structure [as the SABER's own outline] to organize its own content instead of an ad hoc control-family ordering, inheriting the same navigability without the SABER governing or producing either document." This template does exactly that — Section 6 is organized by the same twelve domains SADD-TEMPLATE.md and SECURITY-IMPLEMENTATION-PLAN-TEMPLATE.md use, not by NIST SP 800-53 control family, so a reader can trace one outcome across all three documents without re-sorting. The trailing clause matters: adopting this structure is this program's own choice, not something the SABER itself governs or produces for this document.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SSP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[PMO ISSE name/role]` |
| Approving Authority | `[the authorizing official (AO) or their designated representative]` |
| Security Categorization | `[Low / Moderate / High — see Section 3; recorded here per Security Categorization's own requirement, GV-5.5, that this plan is where the categorization result is documented]` |
| Source SADD Version | `[the SADD this plan's outcome narratives trace to]` |
| Source SIP Version | `[the Security Implementation Plan this plan's statements are written from]` |
| Classification / Handling | `[marking]` |

**This approval is a separate act from the authorization (ATO) decision.** Approving this SSP accepts the plan as the description the system will be assessed against; the ATO Process (`GV-5.7`) separately accepts the risk of operating the system so described. A program that collapses the two discovers the cost when an assessment begins against a plan the AO never actually agreed was the right one — don't let SSP approval stand in for authorization, and don't let authorization stand in for SSP approval.

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review annually at minimum, but the changes that actually drive revision arrive event by event, not on the calendar — see Section 9.

---

## 1. Purpose and Source

`[One paragraph: this SSP records how [program name] has actually implemented the tailored control set the SADD (version [x]) designed and the Security Implementation Plan (version [y]) selected tools and sequencing for. It is written to be read by an assessor without requiring the SADD or SIP open beside it for basic orientation, though full traceability runs back to both.]`

---

## 2. System Identification

**Components and Boundary:** `[describe the system's components and the authorization boundary they sit inside — what's in scope, what isn't, and why]`

**Operational Context:** `[how the system is used to accomplish the mission, and its operational environment — this is the CONOPS content PL-7 covers, held as a section here rather than as a standalone document. Note: PL-7 is only partial here because it also covers the system's relationships with other organizations, which can extend beyond what fits in this section — reference an external CONOPS or interconnection agreement if the program maintains one separately.]`

**Security Role Holders:**

| Role | Named Individual | Contact |
|---|---|---|
| Authorizing Official (AO) | | |
| ISSM | | |
| ISSO | | |
| System Owner | | |
| `[other roles the program designates]` | | |

---

## 3. Information Types and Categorization

> Carry these in from their owning outcomes — don't re-derive them here. The information types come from the Categorization and Control Selection Document (CCSD, `GV-5.4`), which the PMO ISSE drafts for SCA review and AO approval; the categorization and its rationale come from Security Categorization (`GV-5.5`), which also holds the requirement that this result be documented in this plan. An update that moves a provisional CCSD value is handled by Security Categorization's own reassessment, not by editing the table below directly.

| Information Type | Confidentiality | Integrity | Availability | Source |
|---|---|---|---|---|
| `[information type]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | `[Low/Moderate/High]` | CCSD |

**System-Level Impact, computed from the CCSD's per-type values above** (per Security Categorization, `GV-5.5.1`):

| Confidentiality | Integrity | Availability | Resulting Baseline |
|---|---|---|---|
| `[Low / Moderate / High]` | `[Low / Moderate / High]` | `[Low / Moderate / High]` | `[Low / Moderate / High]` |

**Categorization Rationale:** `[carried from Security Categorization's own documented rationale, not re-argued here — including any high-water-mark departure, whether aggregation raised a level above every individual information type or a named, real compensating architectural separation justified a lower one]`

**AO Concurrence on Categorization:** `[name, date — this is a distinct, earlier act from this document's own Approval in Section 8, required before the categorization above is used to select the control baseline. Recording the categorization here without it satisfies only half the requirement: the result must be documented in this plan, and separately, the AO's review and concurrence on it must be verified. Don't conflate this with the SSP-wide approval in Section 8 — that approves the whole plan once it's complete; this concurs in the categorization specifically, upstream of the baseline it selects.]`

---

## 4. Baseline and Overlays in Force

`[Carry this in from the SADD's Section 2, which itself carries the AO-approved CCSD — the authorization framework, the cloud impact level where the system is cloud-hosted, the resulting NIST SP 800-53 Rev 5 baseline (Low/Moderate/High), and every applicable overlay (SAP-specific, classified information, privacy, intelligence community, cloud computing, cross domain solution, or otherwise) that was checked there. Don't re-tailor here; this section states what's already in force. For controls inherited from a cloud or common control provider, name each provider and its authorization, and point to the SCTM's inherited, shared, and program-owned designations that Inherited Control Validation (`GV-5.12`) maintains rather than restating the provider's own narratives.]`

---

## 5. Reusable Outcome Status Narrative (copy this pattern into Section 6)

> One narrative per SADD outcome — **not** per control. This is the structural choice that keeps this document a story someone can actually read start to finish, rather than a second, slower rendering of the SCTM's own control-by-control matrix. List the outcome's related controls so the mapping is visible, but don't describe or re-argue each one here — that reasoning already lives in the SADD's own NIST Control Mapping, and repeating it is exactly the duplication this design avoids. An outcome's status narrative implicitly covers every control on its list; the SCTM is what proves, control by control, that the chain from outcome to control is complete.
>
> **Configuration specifics belong in the governing plan, not here.** If this outcome is satisfied by a program-wide plan (AMP, CMP, KMP, ASP, AISP, etc.), the narrative says *that* and points to the plan's own section — it doesn't restate the plan's content. The AMP's Privileged Access Management section carries the actual GBAC role list; this document just says which system uses it and how. That split is what keeps this document readable at a high level while the specifics stay precise and in one place.

#### `[SADD Outcome ID, e.g. ID-1.1]`: `[Outcome Title]`

**Related NIST Controls:** `[bare list, no elaboration — e.g., AC-2, AC-2(1), IA-2. Carried from the outcome's own NIST Control Mapping in the SADD; don't re-derive or re-argue the citations here.]`

**Status:** `[Currently Does / Partially Does / Does Not / Planned]`

**Narrative:** `[the story, in plain language: what the system currently does for this outcome, what it doesn't do, or what's planned — written from what the SIP actually delivered, not what the SADD designed. If "Does Not," name the gap and reference the POA&M item tracking it. If "Planned," reference the SIP's rollout phase and target date rather than restating it.]`

**Configuration Detail:** `[optional — where the granular specifics live, if a governing plan carries them. E.g., "see AMP ID-4: Privileged Access Management for the full GBAC role list." Point to it; don't restate it.]`

**Source SIP Record:** `[the SIP outcome record naming the actual tool/product/service deployed]`

---

## 6. Outcome Status Narratives by Domain

> Mirror the SADD's and SIP's own domain structure so every outcome traces across all three documents by the same ID. Only include domains/outcomes the SADD actually selected into scope. Within an in-scope domain, add a `#####` capability heading (one level below the `####` domain heading) per relevant SABER capability, titled exactly as the framework itself titles it and exactly as the SADD's and SIP's own Section 5/4 title it, then one outcome status narrative underneath it — the same domain→capability→outcome nesting every document in this family reuses. A domain with many capabilities (Identity has five; Application and AI have five and nine) reads as an unstructured wall of narratives without this level; don't skip it just because Section 5's block doesn't itself carry a capability field.

### Protect (Zero Trust Protections)

#### ID: Identity
`[Outcome status narratives]`

#### DI: Device and Infrastructure
`[Outcome status narratives]`

#### NE: Network and Environment
`[Outcome status narratives]`

#### AP: Application
`[Outcome status narratives]`

#### AI: Artificial Intelligence
`[Outcome status narratives]`

#### DA: Data
`[Outcome status narratives]`

### Operate (Defensive Cyber Operations)

#### DE: Detection
`[Outcome status narratives]`

#### RS: Response
`[Outcome status narratives]`

#### RC: Recovery
`[Outcome status narratives]`

### Manage (Mission Assurance Management)

#### GV: Governance
`[Outcome status narratives]`

#### RK: Risk
`[Outcome status narratives]`

#### CO: Compliance
`[Outcome status narratives]`

---

## 7. Distribution and Protection

> This document, in full, is a targeting aid for anyone who obtains it — its outcome narratives name what's implemented, what isn't, and by implication where the weaknesses are. Bound its distribution deliberately rather than treating it as generally readable.

**Distribution model:** a scoped extract to the operating elements that need it, with the full document held to the approving authority and the security organization. `[name the program's actual extract/full-document split here]`

**Marking:** `[the classification/handling markings this document carries, inherited from the system's own categorization]`

**Storage and Access Restriction:** `[where this document is held and who has access — version-controlled, access-restricted, consistent with how the program protects its other authorization artifacts]`

---

## 8. Approval

**Approved By:** `[the authorizing official or their designated representative — see the Document Control note above distinguishing this from the ATO decision]`

**Package Accuracy Attestation:** `[where the program's authorization framework requires a signed statement that the system was implemented as designed and the package is complete (Package Accuracy Attestation, GV-5.8.4; the System Validation Letter under JSIG), name the signer and where it is filed; under DoD RMF and ICD 503, note that the system owner's approval of this plan carries that accountability]`

**Reviewed By (prior to approval):** `[ISSM and stakeholders circulated for review]`

**Approval Date:** `[date]`

**Distributed To:** `[confirm distribution per Section 7's model]`

---

## 9. Periodic Review and Revision

**Review Cadence:** Annual, as a floor — this is not the document's actual revision trigger.

**Revision Triggers (event-driven, not calendar-driven):** `GV-5.3.3` names four — changes to the system, changes to its environment of operation, problems identified during plan implementation, and problems identified during control assessments. In practice, two feeder mechanisms carry nearly all four:
- **System and environment changes:** the Security Impact Analysis (`GV-5.11`) is the most reliable single source: its significance determination (`GV-5.11.3`) flags each SSP update a change requires, on the per-change record in `SIA-RECORD-TEMPLATE.md`. Connect the two so this plan stays current without anyone having to separately audit it for currency.
- **Problems identified during plan implementation or control assessments:** enters through the Security Assessment Report (SAR) and the Plan of Action and Milestones (POA&M). A finding closable only by correcting an outcome's status narrative closes here, not against an outcome elsewhere that can't close it — this covers both implementation-time problems the program finds itself and assessment-time problems an assessor finds.

---

## 10. Machine-Readable Authoring (Optional — Level 3 / Optimal)

> Author and maintain this SSP as OSCAL source held under version control, generating the human-readable document from that source and validating every change against the OSCAL schema in the same pipeline the program uses for code. This is optional beyond minimum ATO requirements, but it buys real downstream value: an OSCAL-native SSP is consumed without a transcription step by the SCTM's own automation, by the Application domain's Evidence Export Pipeline, and by an assessor's own tooling.
>
> **Settle the direction of authorship before the first generation runs.** A program that generates OSCAL from a document it continues to edit by hand ends up with two sources of truth and a rendering that drifts silently from the record. Pick one direction — OSCAL source generating the prose, never the reverse — and hold to it.

**Authoring format:** `[prose / OSCAL-native / OSCAL-generated-from-source]`

**If OSCAL-native:** `[repository location, validation pipeline, rendering mechanism]`
