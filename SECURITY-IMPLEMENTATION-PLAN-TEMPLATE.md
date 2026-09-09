# Security Implementation Plan — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Security Implementation Plan per the SABER framework (`saber-framework` repo, `GV-5.2`). Where the SADD defines *what* must be built, this is RMF Step 3: it works the approved SADD through with performer engineers, choosing the actual tools, cloud services, or products that realize each outcome, tailoring each choice to the environment it lands in, and sequencing rollout against funding, dependency, and schedule constraints. This, not the SADD, is the plan whose outcomes become issue-tracker stories and whose activities become their tasks.
>
> **What this document is, that the SADD is not:** this is where vendor, product, and tool names belong. The SADD is deliberately silent on them ("secrets vault access policy configuration," not the commercial product that implements it); this plan is where that silence ends.
>
> **What this document is not:**
> - **Not the SADD.** Don't restate or re-derive design intent here — reference the SADD outcome ID and pull its NIST Control Mapping by reference, don't re-map controls in this document. This plan has no NIST Control Mapping section of its own: no SP 800-53 control takes product selection and rollout sequencing as its subject (checked and explicitly declined at the framework level — `PL-2` belongs to the SSP, `PL-8` to the SADD, `SA-3` to the Application and Artificial Intelligence domains jointly, `SA-2` to the Application domain alone, `CM-9` to the CMP, and `PM-3` to none of them at all, its subject being capital planning and investment requests made above the program).
> - **Not the SSP.** This records what is *planned*; the SSP records what was actually implemented once this plan executes. Don't write implementation statements here — that's downstream, after the choices below are carried out.
> - **Not a second traceability matrix.** Trace each record back to its SADD outcome ID; don't re-derive control coverage here.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| SIP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[PMO ISSE name/role, with performer engineering leads]` |
| Approving Authority | `[the program authority able to commit engineering, contracting, and budget resources — not the same authority that approved the SADD]` |
| Source SADD Version | `[the exact SADD version this plan implements]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> This is the fastest-moving document in the authorization package family — it tracks procurement and delivery reality, not design intent. Revise it on the cadence Section 8 fixes (quarterly by default), not annually; an annual review of a rollout sequence produces a document describing last year's plan and this year's excuses.

---

## 1. Purpose and Source

`[One paragraph: this plan carries [program name]'s approved SADD (version [x], approved [date]) into RMF Step 3 — the tools, cloud services, or products chosen to implement each SADD outcome, the environment-specific tailoring each choice requires, the team accountable for delivering it, and its position in a rollout sequence built around the program's funding, dependency, and schedule constraints.]`

**Approving authority note:** the SADD's approval lives inside the security organization; this plan's approval does not. A sequence that assumes money and staff can only be approved by whoever controls them — name that authority in Document Control, not the SADD's approving authority by default.

---

## 2. Rollout Phasing Strategy

> Sequence by dependency, not by convenience. Identity is prerequisite to most of Protect; logging is prerequisite to every Operate-pillar detection outcome; a rollout that funds detection before the telemetry it detects on spends twice. GV-5.2 names funding, dependency, and schedule as the three constraints sequencing runs against — work out the dependency graph and each phase's funding status before assigning dates, not schedule alone.

| Phase | Target Timeframe | Dependencies Satisfied / Rationale | Funding Status | Major Outcomes in This Phase |
|---|---|---|---|---|
| Phase 1 | `[e.g., Q1-Q2]` | `[e.g., establishes identity platform, which most later phases assume]` | `[funded / pending approval / unfunded]` | `[outcome IDs or domain summary]` |
| Phase 2 | | | | |

---

## 3. Reusable Implementation Record (copy this pattern into Section 4)

> One record per SADD outcome (or a tightly related cluster of activities under one outcome, where a single tool decision covers all of them). Copy this pattern into the relevant domain subsection in Section 4. Don't restate the SADD's Design Intent, NIST Control Mapping, Deployment Type, or Affected Components fields here — reference the outcome ID and let the SADD remain the single source for those. Do populate the seven Activity-Level metadata fields below: the SADD template explicitly excludes them from its own outcome blocks and assigns them here, once tool and sequencing decisions exist to rate effort, cost, and cadence against.

#### `[SADD Outcome ID, e.g. ID-1.1]`: `[Outcome Title]`

**Selected Tool / Product / Service:** `[the actual vendor, product, or cloud-native service — name it]`

**Environment-Specific Tailoring:** `[how the choice is configured or scoped differently across the program's Cloud/On-Premises/Hybrid/OT-ICS/Air-Gapped footprint, if it varies]`

**Accountable Team:** `[the team or role delivering this]`

**Dependencies:** `[other outcome IDs this depends on, or external dependencies from the SADD's Section 6 rollup]`

**Funding Line:** `[budget line item or "existing budget/no new spend"]`

**Rollout Phase:** `[from Section 2]`

**Target Date / Sprint:** `[date or sprint identifier]`

**Contracting / Procurement Reference:** `[if a new contract or clause is required — see Section 6]`

**Status:** `[Not Started / In Progress / Delivered / Blocked]`

**Activity-Level Metadata** (per the SABER's Outcome and Activity Metadata Methodology — populate once per activity under this outcome, not once per outcome, since these values commonly differ between sibling activities):

| Activity | Control Type | Cross-Cutting Discipline | Maturity Model | ConMon Activity | Level of Effort | Cost (One-Time / Recurring) | Time Estimation |
|---|---|---|---|---|---|---|---|
| `[Activity ID: Title]` | `[Technical / Process / Documentation]` | `[Automate / Visualize / None]` | `[Level 1 / 2 / 3]` | `[One-Time / Periodic (cadence) / Continuous]` | `[Low / Moderate / High / Extensive]` | `[One-Time: Low/Moderate/High/Extensive; Recurring: Low/Moderate/High/Extensive]` | `[Immediate / Short-term / Medium-term / Long-term]` |

---

## 4. Implementation Records by Domain

> Mirror the SADD's own domain structure so each record traces back to its outcome 1:1. Only include domains/outcomes the SADD actually selected into scope — don't re-litigate scope here, that decision was already made and approved in the SADD. Within an in-scope domain, add a `#####` capability heading (one level below the `####` domain heading) per relevant SABER capability, titled exactly as the framework itself titles it and exactly as the SADD's own Section 5 titles it, then one implementation record per outcome underneath it — the same domain→capability→outcome nesting every document in this family reuses, not a structure invented per document.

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

> This is the point at which the SABER's own hierarchy is carried into the program's issue tracker: each outcome becomes a story, each activity becomes that story's task. A plan authored in a form that can't be imported creates a transcription step performed once and never again — decide the mapping before authoring Section 4, not after.

| SABER Level | Issue Tracker Level | Notes |
|---|---|---|
| Outcome | Story | `[e.g., Outcome ID becomes the story's external-ID custom field]` |
| Activity | Task | |

**Metadata field carry-over:** the SADD template deliberately excludes activity-level metadata (Control Type, Cross-Cutting Discipline, Maturity Model, ConMon Activity, Level of Effort, Cost, Time Estimation) from its outcome blocks — those seven fields belong here, once tool and sequencing decisions are made, not in the SADD. Populate them in Section 3's Implementation Record below (this template adds fields for exactly that reason), then carry each one across as a structured issue-tracker field — a label, a custom field, or the tool's equivalent — rather than leaving it embedded in prose. An outcome's own Description (Design Intent) stays with the SADD outcome block; a given activity's own Description and Supplemental Guidance live only in the SABER framework document itself, since the SADD template's outcome block doesn't enumerate individual activities — pull an activity's Description from there when a story needs more than its title to be actionable.

**Issue tracker:** `[name the tool — Jira, Azure DevOps, Linear, GitLab, etc.]`

---

## 6. Contracting and Procurement Cross-References

> A product decision recorded in Section 4 frequently requires a clause the program's Standard Security Clause Library (`GV-3.2.1`, under the Third-Party and Supply Chain Governance capability's Contract Security Requirements outcome — distinct from the Supply Chain Risk Management Plan, `GV-3.5`) already holds. Surface that need here, before award, rather than discovering it after — that's the expensive order to do it in.

| Selected Product / Service | Required Contract Clause(s) | Source | Status |
|---|---|---|---|
| `[product]` | `[clause reference]` | `[Standard Security Clause Library / new clause needed]` | `[Open / Executed]` |

---

## 7. Approval

**Approved By:** `[name, role — the authority able to commit engineering, contracting, and budget resources]`

**Circulated To:** `[engineering leads, contracting, budget stakeholders whose commitments this plan assumes]`

**Approval Date:** `[date]`

**Published To:** `[confirm the approved sequence reached the teams executing it]`

---

## 8. Periodic Review and Revision

**Review Cadence:** `[Quarterly by default — this is the fastest-moving plan in the authorization package family; an annual cadence is too slow to track procurement and delivery reality]`

**Revision Triggers:**
- A selected product is substituted
- A SADD revision adds or removes an outcome
- A dependency slips
- Funding moves

> **Where a substitution changes what a control's implementation actually *is*, not just which product provides it, the change is carried into the SSP and the Security Controls Traceability Matrix (SCTM) — not closed here.** This plan tracks the prospective choice; if the choice materially changes the realized control, that fact belongs in the evidentiary record, not just in this plan's revision history.
