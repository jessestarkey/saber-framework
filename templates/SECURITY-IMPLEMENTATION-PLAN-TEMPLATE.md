# Security Implementation Plan — Template

> **How to use this template.** This is a fill-in scaffold for a program's Security Implementation Plan under the SABER (`GV-5.2`, in [11-saber-governance.md](../framework/11-saber-governance.md)). Where the SADD defines *what* must be built, this plan is RMF Step 3, working the approved SADD through with performer engineers to choose the actual tools, cloud services, or products that realize each outcome. It also tailors each choice to the environment it lands in and sequences rollout against funding, dependency, and schedule constraints. This plan, not the SADD, is the one whose outcomes become issue-tracker stories and whose activities become their tasks.
>
> **How this document relates to others:**
> - **Vendor, product, and tool names.** The SADD is deliberately silent on them, naming "secrets vault access policy configuration" rather than the commercial product that implements it, and this plan is where that silence ends. The governing plans then name the products selected here, since their procedures have to say which system to use, and they cite this plan as the record of each selection.
> - **The SADD.** Don't restate or re-derive design intent here, but reference the SADD outcome ID and pull its NIST Control Mapping by reference instead of re-mapping controls. This plan has no NIST Control Mapping section of its own, because no SP 800-53 control takes product selection and rollout sequencing as its subject, and the framework checked and declined each candidate. `PL-2` belongs to the SSP, `PL-8` to the SADD, `SA-3` jointly to the Application and Artificial Intelligence focus areas, `SA-2` to the Application focus area alone, and `CM-9` to the CMP. `PM-3` belongs to none of them, since its subject is capital planning and investment requests made above the program.
> - **The SSP.** This plan records what is *planned*, while the SSP records what was actually implemented once this plan executes. Don't write implementation statements here, since they come downstream, after the choices below are carried out.
> - **Traceability.** Trace each record back to its SADD outcome ID, and don't re-derive control coverage here.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SIP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[PMO ISSE name/role, with performer engineering leads]` |
| Approving Authority | `[the program authority able to commit engineering, contracting, and budget resources, which is not the authority that approved the SADD]` |
| Source SADD Version | `[the exact SADD version this plan implements]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> This is the fastest-moving document in the authorization package family, since it tracks procurement and delivery reality rather than design intent. Revise it on the cadence that Periodic Review and Revision, below, fixes, which is quarterly by default rather than annually. An annual review of a rollout sequence produces a document describing last year's plan and this year's excuses.

---

## 1. Purpose and Source

`[One paragraph: this plan carries [program name]'s approved SADD (version [x], approved [date]) into RMF Step 3. It records the tools, cloud services, or products chosen to implement each SADD outcome and the environment-specific tailoring each choice requires. It also names the team accountable for delivering each one and its position in a rollout sequence built around the program's funding, dependency, and schedule constraints.]`

**Approving authority note:** the SADD's approval lives inside the security organization, but this plan's approval does not. Only whoever controls money and staff can approve a sequence that assumes them. Therefore, name that authority in Document Control rather than defaulting to the SADD's approving authority.

---

## 2. Rollout Phasing Strategy

> Sequence by dependency, not by convenience. Identity is a prerequisite to most of Protect, and logging is a prerequisite to every Operate-pillar detection outcome. A rollout that funds detection before the telemetry it detects on spends twice. GV-5.2 names funding, dependency, and schedule as the three constraints that sequencing runs against. Thus, work out the dependency graph and each phase's funding status before assigning dates, rather than sequencing on schedule alone.
>
> Phase each activity, not each outcome, since the activities under one outcome often differ in urgency. Let each activity's Maturity Model level set its default: Level 1 lands by the phase that ends in the authorization decision, Level 2 waits until the baseline is in place, and Level 3 waits for a phase that tunes a fielded system. Move an activity away from its default only where the design depends on it from the start, where building it in costs far less than retrofitting it, or where the work cannot begin until something it acts on exists, and record that reason in the activity's record. An outcome then starts in the phase of its earliest activity and stays open until its last one lands, so it remains one story in the tracker. Check dependencies activity by activity, since an outcome can start on time while one of its activities waits on work scheduled after it.

| Phase | Target Timeframe | Dependencies Satisfied / Rationale | Funding Status | Major Outcomes in This Phase |
|---|---|---|---|---|
| Phase 1 | `[e.g., Q1-Q2]` | `[e.g., establishes identity platform, which most later phases assume]` | `[funded / pending approval / unfunded]` | `[outcome IDs or focus area summary]` |
| Phase 2 | | | | |

---

## 3. Reusable Implementation Record (copy this pattern into Section 4)

> Write one record per SADD outcome, or per tightly related cluster of activities under one outcome where a single tool decision covers all of them. Copy this pattern into the relevant focus area subsection in Section 4. Don't restate the SADD's Design Intent, NIST Control Mapping, Deployment Type, or Affected Components fields here, but reference the outcome ID and let the SADD remain their single source. Do populate the seven Activity-Level metadata fields below. The SADD template explicitly excludes them from its own outcome blocks and assigns them here, once tool and sequencing decisions exist to rate effort, cost, and cadence against.

#### `[SADD Outcome ID, e.g. ID-1.1]`: `[Outcome Title]`

**Selected Tool / Product / Service:** `[the actual vendor, product, or cloud-native service, named]`

**Environment-Specific Tailoring:** `[how the choice is configured or scoped differently across the program's Cloud/On-Premises/Hybrid/OT-ICS/Air-Gapped footprint, if it varies]`

**Accountable Team:** `[the team or role delivering this]`

**Dependencies:** `[other outcome IDs this depends on, or external dependencies from the SADD's Section 6 rollup]`

**Funding Line:** `[budget line item or "existing budget/no new spend"]`

**Rollout Phase:** `[the phase the outcome's earliest activity starts in, and the phase its last activity lands in, from Section 2]`

**Target Date / Sprint:** `[date or sprint identifier]`

**Contracting / Procurement Reference:** `[if a new contract or clause is required, per Section 6]`

**Status:** `[Not Started / In Progress / Delivered / Blocked]`

**Activity-Level Metadata** (per the SABER's Outcome and Activity Metadata Methodology). Populate it once per activity under this outcome rather than once per outcome, since these values commonly differ between sibling activities.

| Activity | Phase | Control Type | Cross-Cutting Discipline | Maturity Model | ConMon Activity | Level of Effort | Cost (One-Time / Recurring) | Time Estimation |
|---|---|---|---|---|---|---|---|---|
| `[Activity ID: Title]` | `[Technical / Process / Documentation]` | `[Automate / Visualize / None]` | `[Level 1 / 2 / 3]` | `[One-Time / Periodic (cadence) / Continuous]` | `[Low / Moderate / High / Extensive]` | `[One-Time: Low/Moderate/High/Extensive; Recurring: Low/Moderate/High/Extensive]` | `[Immediate / Short-term / Medium-term / Long-term]` |

---

## 4. Implementation Records by Focus Area

> Mirror the SADD's own focus area structure so each record traces back to its outcome 1:1. Only include the focus areas and outcomes the SADD actually selected into scope, and don't re-litigate that decision, which was already made and approved in the SADD. Within an in-scope focus area, add a `#####` capability heading, one level below the `####` focus area heading, for each relevant SABER capability. Title it exactly as the framework and the SADD's own Section 5 title it, and then add one implementation record per outcome beneath it. This is the same focus area→capability→outcome nesting every document in this family reuses, rather than a structure invented per document.

### Protect (Zero Trust Protections)

#### ID: Identity
`[Implementation records]`

#### DI: Device and Infrastructure
`[Implementation records]`

#### NE: Network and Environment
`[Implementation records]`

#### AP: Application
`[Implementation records]`

#### AI: Artificial Intelligence
`[Implementation records]`

#### DA: Data
`[Implementation records]`

### Operate (Defensive Cyber Operations)

#### DE: Detection
`[Implementation records]`

#### RS: Response
`[Implementation records]`

#### RC: Recovery
`[Implementation records]`

### Manage (Mission Assurance Management)

#### GV: Governance
`[Implementation records]`

#### RK: Risk
`[Implementation records]`

#### CO: Compliance
`[Implementation records]`

---

## 5. Issue Tracker Mapping

> This is the point where the SABER's own hierarchy is carried into the program's issue tracker, with each outcome becoming a story and each activity becoming that story's task. A plan authored in a form that can't be imported creates a transcription step performed once and never again. Therefore, decide the mapping before authoring Section 4, not after.

| SABER Level | Issue Tracker Level | Notes |
|---|---|---|
| Outcome | Story | `[e.g., Outcome ID becomes the story's external-ID custom field]` |
| Activity | Task | `[e.g., the task carries its own phase as the tracker's fix version, so one story can span phases]` |

**Metadata field carry-over:** the SADD template deliberately excludes activity-level metadata (Control Type, Cross-Cutting Discipline, Maturity Model, ConMon Activity, Level of Effort, Cost, Time Estimation) from its outcome blocks. Those seven fields belong here, once tool and sequencing decisions are made. Populate them in Section 3's Implementation Record, which adds fields for exactly that reason. Then carry each one across as a structured issue-tracker field, such as a label, a custom field, or the tool's equivalent, rather than leaving it embedded in prose. An outcome's own Description (Design Intent) stays with the SADD outcome block, while an activity's own Description and Supplemental Guidance live only in the SABER framework document. Since the SADD template's outcome block doesn't list individual activities, pull an activity's Description from there when a story needs more than its title to be actionable.

**Issue tracker:** `[name the tool, such as Jira, Azure DevOps, Linear, or GitLab]`

---

## 6. Contracting and Procurement Cross-References

> A product decision recorded in Section 4 often requires a clause the program's Standard Security Clause Library (`GV-3.2.1`) already holds. That library sits under the Third-Party and Supply Chain Governance capability's Contract Security Requirements outcome, and it is distinct from the Supply Chain Risk Management Plan (`GV-3.5`). Surface that need here, before award, rather than discovering it afterward, which is the expensive order.

| Selected Product / Service | Required Contract Clause(s) | Source | Status |
|---|---|---|---|
| `[product]` | `[clause reference]` | `[Standard Security Clause Library / new clause needed]` | `[Open / Executed]` |

---

## Approval

**Approved By:** `[name and role of the authority able to commit engineering, contracting, and budget resources]`

**Circulated To:** `[engineering leads, contracting, budget stakeholders whose commitments this plan assumes]`

**Approval Date:** `[date]`

**Published To:** `[confirm the approved sequence reached the teams executing it]`

---

## Periodic Review and Revision

**Review Cadence:** `[Quarterly by default, since this is the fastest-moving plan in the authorization package family and an annual cadence is too slow to track procurement and delivery reality]`

**Revision Triggers:**
- A selected product is substituted, which also revises each governing plan that names it
- A SADD revision adds or removes an outcome
- A dependency slips
- Funding moves

> **Where a substitution changes what a control's implementation actually *is*, not just which product provides it, the change is carried into the SSP and the Security Controls Traceability Matrix (SCTM) rather than closed here.** This plan tracks the prospective choice. If the choice materially changes the realized control, that fact belongs in the evidentiary record, not just in this plan's revision history.
