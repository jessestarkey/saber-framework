# Data Management Plan (DMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Data Management Plan per the SABER (`DA-1.9`, in [07-saber-data.md](../framework/07-saber-data.md)). The DMP is the Data focus area's governing plan-type deliverable for the data itself, as distinct from the cryptographic machinery that protects it, which the KMP governs. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 10 activities route into the DMP. Activities are the right unit for tracing NIST control coverage, but they are the wrong unit for a document a person reads. Instead, this template groups them into **5 thematic sections** by subject rather than by the SABER capability that produced them. It also pulls **1 activity that is reference data, not policy prose**, namely the DLP rule set, into its own appendix, which is the same split the other plan templates use. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **The KMP.** The two form a pair that is disjoint by subject. This plan governs what data exists, how it is classified, and what handling each class requires, while the Key Management Plan governs the algorithms, keys, certificates, and vaults that protect it. Thus, a determination about encryption *strength* or *key ownership infrastructure* belongs in the KMP. A determination about which classification requires which encryption *and rights-protection level* belongs here.
> - **The Security Implementation Plan.** It selects the discovery scanner, DLP product, or DRM tool that enforces this plan, and it is the record of that selection. This plan states each determination, such as what the retention schedule requires and which datasets need rights protection, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Data focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The Privacy Program Charter and Policy.** This plan classifies and governs data broadly across every data type the program holds, including the technical classification, minimization, retention, and encryption requirements for PII. The Privacy Program Charter and Policy governs PII specifically as a matter of privacy accountability, covering who is accountable, the correction-request process, and the PII System/Collection Inventory itself. Don't restate that plan's privacy-program governance here.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `SI-12 (partial)`, `SI-12(1) (partial)`, `SI-12(2) (partial)`, `SA-8(33) (full)`, `PM-25 (partial)`, `SA-15(12) (partial)` (`DA-1.9`). `SA-8(33)` is the minimization principle, which this plan's minimization determination applies. These cover, respectively, the retention and disposition of the program's data holdings, the deciding half of personal-information minimization, and minimizing personal information in test, training, and research data. The applying half of minimization sits with the Artificial Intelligence focus area's Inference-Time PII Handling. `PM-25` and `SA-15(12)` are claimed because the plan sets the limits on personal information in test, training, and research data, which the Application focus area's Test Data Management and Preproduction Data Controls applies. `SI-12(3)` is explicitly declined, because Media Sanitization and Destruction Procedures holds the disposal techniques themselves rather than this plan.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| DMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Data focus area ISSE / PMO ISSE, with data owners and the DLP/DRM platform leads]` |
| Approved By | `[the accountable authority per DA-1.9.4, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Data focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though the triggers that actually drive revision are event-driven, as Periodic Review and Revision below describes. This is a One-Time issuance (`DA-1.9.1`) that Periodic Review and Revision (`DA-1.9.5`) keeps current, rather than a document rewritten from scratch each cycle. Author this plan only after the discovery sweep (`DA-1.1`) has run. Otherwise, a DMP written before the program knows what it actually holds documents an intended data estate rather than the real one.

---

## Purpose and Scope

`[One paragraph: this DMP consolidates the Data focus area's data governance decisions into a single governing document for [program name]. These decisions are the attribute schema, provenance verification decisions, threat-detection thresholds, insider-risk monitoring scope, and rights-management mapping. They also include the de-identification technique mapping, retention and disposition schedule, minimization requirements, and classification-to-encryption-policy mapping. As a result, the classification, provenance, detection, loss-prevention, and release-review activities share one referenceable source.]`

---

## 1. Data Classification and Access Attributes

*Traces to `DA-1.2.1`.*

`[This section defines the subject, resource, action, and environmental attributes that the program's access policies may reference, along with each attribute's permitted values and authoritative source. It also states the change process for updating the schema itself.]`

---

## 2. Provenance and Anomaly Detection

*Traces to `DA-1.3.3`, `DA-1.4.2`.*

`[This section states, for each consumption or use point, whether an unverifiable provenance record blocks the data from use or merely raises a flag. The program makes that determination per point, weighing factors such as the availability cost to an operational feed against a training pipeline reading a historical corpus, where a block is more tolerable. It also lists the specific access patterns the monitoring is tuned to alert on, namely bulk reads, unusual export volumes, privilege escalation attempts against the data plane, and connections from unexpected principals or networks.]`

---

## 3. Insider Risk Monitoring

*Traces to `DA-1.5.2`.*

`[This section defines the scope of individual behavioral monitoring under the insider risk program, as settled with the Privacy/Security Officer and program counsel. It also states how long the resulting behavioral record is retained and names who may view an individual's risk score.]`

---

## 4. Rights Management and Release Review

*Traces to `DA-1.6.1`, `DA-1.7.1`.*

`[This section maps each classification label and document type to whether it requires persistent rights protection. Rather than an all-or-nothing grant, it states the specific rights permitted for each, such as view, print, copy, forward, and offline access. For each classification tier slated for release or sharing outside the program, it also assigns the required masking, generalization, or differential-privacy technique. It then sets the minimum utility floor that technique must preserve in the released dataset.]`

---

## 5. Retention, Minimization, and Encryption Requirements

*Traces to `DA-1.9.2`, `DA-1.9.3`, `DA-2.1.1`.*

`[This section gives the retention period and disposition action for each data and classification type the program holds. It states each disposition action as a specific sanitization method rather than a bare instruction to delete. It defines what data the program may collect and retain for each stated purpose, including explicit limits on the personal information permitted in test, training, and research data. It also maps each classification label to its encryption requirement, namely the algorithm, its granularity (field, record, file, or volume), and the key ownership tier its keys come from.]`

---

## Appendix: Reference Data

> The item below is a reusable, program-wide determination just as the five sections above are. However, it is a rule set a DLP platform loads and evaluates against rather than policy a person reads, so it doesn't belong in the plan's narrative body. Maintain it as living data, and reference it from here rather than transcribing it into prose.

**DLP Rule Set and Exception Process** *(`DA-1.5.1`)*: `[the content patterns, classification labels, and destination conditions that constitute a DLP violation for each data class, the action each violation triggers, and the exception process]`

---

## Approval

> Per DMP Review and Approval (`DA-1.9.4`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[data owners, whose programs' collection and sharing practices this plan constrains, and stakeholders across the focus area's contributing capabilities]`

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
- A product substitution recorded in the Security Implementation Plan, for any product this document names
