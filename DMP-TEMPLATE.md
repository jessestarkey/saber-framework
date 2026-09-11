# Data Management Plan (DMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Data Management Plan per the SABER framework (`saber-framework` repo, `DA-1.9`) — the Data domain's governing plan-type deliverable for the data itself (as distinct from the cryptographic machinery that protects it, which the KMP governs). Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 10 activities route into the DMP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **5 thematic sections** by subject instead of by which SABER capability produced them. It also pulls **1 activity that is reference data, not policy prose** — the DLP rule set — into its own appendix, the same split the other plan templates use. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **What this document is, and is not:**
> - **Not the KMP.** The two are a disjoint-by-subject pair: this plan governs what data exists, how it is classified, and what handling each class requires; the Key Management Plan governs the algorithms, keys, certificates, and vaults that protect it. A determination about encryption *strength* or *key ownership infrastructure* belongs in the KMP; a determination about which classification requires which encryption *and rights-protection level* belongs here.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the retention schedule requires, which datasets need rights protection — not the specific discovery scanner, DLP product, or DRM tool that enforces it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Data domain outcome narratives point here for specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the Privacy Program Charter and Policy.** This plan classifies and governs data broadly — including PII's technical classification, minimization, retention, and encryption requirements — across every data type the program holds. The Privacy Program Charter and Policy governs PII specifically as a privacy-accountability matter: who's accountable, the correction-request process, the PII System/Collection Inventory itself. Don't restate that plan's privacy-program governance here.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `SI-12 (partial)`, `SI-12(1) (partial)`, `SI-12(2) (partial)` (`DA-1.9`) — the retention/disposition of the program's data holdings, the deciding half of personal-information minimization (the applying half sitting with the Artificial Intelligence domain's Inference-Time PII Handling), and minimizing personal information in test/training/research data respectively. `SI-12(3)` is explicitly declined — the disposal techniques themselves are held by Media Sanitization and Destruction Procedures, not this plan.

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

`[One paragraph: this DMP consolidates the attribute schema, provenance verification decisions, threat-detection thresholds, insider-risk monitoring scope, rights-management mapping, de-identification technique mapping, retention/disposition schedule, minimization requirements, and classification-to-encryption-policy mapping produced across the Data domain into a single governing document for [program name], giving classification, provenance, detection, loss-prevention, and release-review activities one referenceable source.]`

---

## 1. Data Classification and Access Attributes

*Traces to `DA-1.2.1`.*

`[This section defines the subject, resource, action, and environmental attributes that the program's access policies are permitted to reference, the permitted values and authoritative source for each attribute, and the change process by which the schema itself is updated.]`

---

## 2. Provenance and Anomaly Detection

*Traces to `DA-1.3.3`, `DA-1.4.2`.*

`[This section states, for each consumption or use point, whether an unverifiable provenance record blocks the data from being used or merely raises a flag — a determination made per point based on factors like an operational feed's availability cost against a training pipeline reading a historical corpus, where a block is more tolerable. It also lists the specific access patterns the monitoring is tuned to alert on: bulk reads, unusual export volumes, privilege escalation attempts against the data plane, and connections from unexpected principals or networks.]`

---

## 3. Insider Risk Monitoring

*Traces to `DA-1.5.2`.*

`[This section defines the scope of individual behavioral monitoring under the insider risk program, as settled with the Privacy/Security Officer and program counsel, states how long the resulting behavioral record is retained, and names who is authorized to view an individual's risk score.]`

---

## 4. Rights Management and Release Review

*Traces to `DA-1.6.1`, `DA-1.7.1`.*

`[This section maps each classification label and document type to whether it requires persistent rights protection, and states the specific rights permitted for each — view, print, copy, forward, offline access — rather than an all-or-nothing grant. It also assigns, for each classification tier slated for release or sharing outside the program, the specific masking, generalization, or differential-privacy technique required and the minimum utility floor that technique must preserve in the released dataset.]`

---

## 5. Retention, Minimization, and Encryption Requirements

*Traces to `DA-1.9.2`, `DA-1.9.3`, `DA-2.1.1`.*

`[This section gives the retention period and disposition action for each data and classification type the program holds, with the disposition action stated as a specific sanitization method rather than a bare instruction to delete. It defines what data the program may collect and retain for each stated purpose, including explicit limits on the personal information permitted in test, training, and research data. It also maps each classification label to its encryption requirement — the algorithm, the granularity at which it applies (field, record, file, volume), and the key ownership tier the encryption draws its keys from.]`

---

## Appendix: Reference Data

> The item below is a reusable, program-wide determination the same way the five sections above are — but it's a rule set a DLP platform loads and evaluates against, not policy a person reads, so it doesn't belong in the plan's narrative body. Maintain it as living data and reference it from here rather than transcribing it into prose.

**DLP Rule Set and Exception Process** *(`DA-1.5.1`)* — `[the content patterns, classification labels, and destination conditions that constitute a DLP violation for each data class, the action each violation triggers, and the exception process]`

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
