# Data Management Plan (DMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Data Management Plan per the SABER framework (`saber-framework` repo, `DA-1.9`) — the Data domain's governing plan-type deliverable for the data itself (as distinct from the cryptographic machinery that protects it, which the KMP governs). Data Awareness and Classification hands most of its determinations to this single document, with one crossing over from the sibling Data Encryption capability; this template's two capability sections (below) are exactly the DMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`, carried over item for item. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **What this document is, and is not:**
> - **Not the KMP.** The two are a disjoint-by-subject pair: this plan governs what data exists, how it is classified, and what handling each class requires; the Key Management Plan governs the algorithms, keys, certificates, and vaults that protect it. A determination about encryption *strength* or *key ownership infrastructure* belongs in the KMP; a determination about which classification requires which encryption *and rights-protection level* belongs here.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the DLP rule set flags, what the retention schedule requires, which datasets need rights protection — not the specific DLP product, discovery scanner, or DRM tool that enforces it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Data domain outcome narratives point here for specifics rather than restating them — "see DMP `DA-1.5`: Data Loss Prevention (DLP) and Monitoring for the full rule set," not a second copy of it. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `SI-12 (partial)`, `SI-12(1) (partial)`, `SI-12(2) (partial)` (`DA-1.9`) — the retention/disposition of the program's data holdings, the deciding half of personal-information minimization (the applying half sitting with the Artificial Intelligence domain's Inference-Time PII Handling), and minimizing personal information in test/training/research data respectively. `SI-12(3)` is explicitly declined — the disposal techniques themselves are held by Media Sanitization and Destruction Procedures, not this plan.
>
> **A note on citation granularity.** This document's reusable unit is the *activity*, not its parent outcome — each item in the two capability sections below traces to one specific activity, cited at that granularity. Most items cite the DMP in their own Description; `DA-1.3.3: Provenance Verification at Consumption/Use Points` and `DA-1.5.2: Insider Risk Behavioral Analytics` carry the citation in Supplemental Guidance instead. See the DMP Document Outline in `SABER-ARTIFACT-INVENTORY.md` for the full methodology, including the one framework gap this template's construction found and fixed (`DA-1.7.1` was reading a technique-to-classification mapping this plan never actually decided; it now decides that mapping itself, on first use, rather than assuming it exists).

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| DMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Data domain ISSE / PMO ISSE, with data owners and the DLP/DRM platform leads]` |
| Approved By | `[the accountable authority per DA-1.9.4 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Data domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`DA-1.9.1`) kept current by Periodic Review and Revision (`DA-1.9.5`) thereafter, not a document rewritten from scratch each cycle. Author this plan only after the discovery sweep (`DA-1.1`) has run — a DMP written before the program knows what it actually holds documents an intended data estate rather than the real one.

---

## Purpose and Scope

`[One paragraph: this DMP consolidates the attribute schema, provenance verification decisions, threat-detection thresholds, DLP rule set, insider-risk monitoring scope, rights-management mapping, de-identification technique mapping, retention/disposition schedule, minimization requirements, and classification-to-encryption-policy mapping produced across the Data domain's Data Awareness and Classification capability (and one item from Data Encryption) into a single governing document for [program name], giving classification, provenance, detection, loss-prevention, and release-review activities one referenceable source.]`

**Note on section identity:** the two capability sections below (`DA-1`, `DA-2`) are the DMP Document Outline's own two capability branches (`SABER-ARTIFACT-INVENTORY.md`), carried over by capability code, so each heading matches the outcome and activity headings nested beneath it — and matches the outline's own headings node for node. The other sections in this template — Purpose and Scope above, and Approval and Periodic Review and Revision below — are this template's own front and back matter, not part of the outline, and carry no code for the same reason.

---

## `DA-1`: Data Awareness and Classification

> Nine items, grouped under the seven outcomes they trace to — two of them (`DA-1.9.2`, `DA-1.9.3`) authored directly within this plan's own governing outcome rather than consolidated in from elsewhere.

### `DA-1.2`: Attribute-Based Data and Application Access Enforcement (ABAC)

#### `DA-1.2.1`: Attribute and Policy Schema Definition

`[The subject, resource, action, and environmental attributes the program's access policies may reference, each attribute's permitted values and authoritative source, and the schema's change process.]`

### `DA-1.3`: Data Provenance and Lineage Verification

#### `DA-1.3.3`: Provenance Verification at Consumption/Use Points

`[Whether an unverifiable provenance record blocks or flags, decided per consumption point — an operational feed's availability cost against a training pipeline reading a historical corpus.]`

### `DA-1.4`: Database and Storage Threat Detection

#### `DA-1.4.2`: Anomalous Query/Access Pattern Alerting

`[The access patterns tuned to alert on for this program's data: bulk reads, unusual export volumes, privilege escalation against the data plane, and connections from unexpected principals or networks.]`

### `DA-1.5`: Data Loss Prevention (DLP) and Monitoring

#### `DA-1.5.1`: DLP Policy/Rule Definition

`[The content patterns, classification labels, and destination conditions that constitute a DLP violation for each data class, the action each violation triggers, and the exception process.]`

#### `DA-1.5.2`: Insider Risk Behavioral Analytics

`[The scope of individual behavioral monitoring — settled with the PSO and program counsel — the retention of the behavioral record, and who may see an individual's score.]`

### `DA-1.6`: Data Rights Management (DRM)

#### `DA-1.6.1`: DRM Policy Classification Mapping

`[Which classification labels and document types require persistent rights protection, and the permitted rights sets — view, print, copy, forward, offline access — for each.]`

### `DA-1.7`: Dataset De-Identification and Disclosure Review

#### `DA-1.7.1`: De-Identification Technique Application for Release Datasets

`[The masking, generalization, or differential-privacy technique and utility floor assigned to each classification tier slated for release or sharing outside the program.]`

### `DA-1.9`: Data Management Plan (DMP)

#### `DA-1.9.2`: Data Retention and Disposition Schedule Definition

`[The retention period and disposition action — including the sanitization method Media Sanitization and Destruction Procedures defines, not a bare "delete" — for each data and classification type the program holds.]`

#### `DA-1.9.3`: Data Minimization Requirement Definition

`[What data the program may collect and retain for each stated purpose, including the limits on personal information in test, training, and research data.]`

---

## `DA-2`: Data Encryption

> One item, under the one outcome it traces to.

### `DA-2.1`: Classification-Tied Document/Field-Level Encryption

#### `DA-2.1.1`: Classification-Label-to-Encryption-Policy Mapping

`[The encryption requirement each classification label carries — the algorithm, the granularity it applies at, and the key ownership tier it draws from.]`

---

## Approval

> Per DMP Review and Approval (`DA-1.9.4`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[data owners, whose programs' collection and sharing practices this plan constrains, and stakeholders across the domain's contributing capabilities]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per DMP Periodic Review and Revision (`DA-1.9.5`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A new data source or a new classification tier
- A change to the enforcement tooling (discovery scanner, DLP platform, DRM product)
- A change to a governing records-retention or regulatory requirement
- A material finding indicating a technique-to-classification mapping, retention schedule, or minimization requirement no longer matches actual data holdings
