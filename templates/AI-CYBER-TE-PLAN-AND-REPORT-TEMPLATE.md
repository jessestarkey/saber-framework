# AI Cyber Test and Evaluation (T&E) Plan and Report — Template

> **How to use this template.** This is a fill-in scaffold for one AI Cyber T&E Plan and Report under the SABER (`AI-1.6`, `AI-5`, and `AI-9.9`, in [06-saber-artificial-intelligence.md](../framework/06-saber-artificial-intelligence.md)). Complete one per use case, or one per deployed configuration where several use cases share it. A model with no use case yet gets one for its characterization, whose Part B records results against the AISP's program-wide floor rather than a certification. Unlike the AISP, it is not issued once for the program. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **How it is organized.** Part A is the plan, written and approved before testing. Part B is the report of the pre-deployment results, which goes to Certification to Field. Part C collects the operational re-test results as dated addenda for as long as the use case is fielded. Each section names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **The T&E methodology.** The assurance-level scheme, test class applicability rules, threshold structure, suite sizing rule, re-test cadence, and shortfall approval rules are program-wide and live in the AISP's Section 3. This document applies them to one use case and records the values that result. Where it departs from the AISP, it says so and why.
> - **The certification decision.** Certification to Field reviews Part B (`AI-6.1`) and makes the gate decision (`AI-6.5`), using the evidence this document supplies.
> - **The red team report.** The human-led exercise (`AI-5.7`) produces its own findings and sign-off (`AI-6.3`). This document names which attack vectors were left to that exercise and references its result.
> - **The authorization package.** Parts A through C, with the model card and risk acceptances, form the model's evidence annex to the SSP (`GV-5.8.5`). The package itself is compiled under Authorization Package Compilation.
>
> **This record's NIST Control Mapping:** none of its own. It is the evidence for the attack-class SA-11 (partial) slices the Validation and Continuous Delivery outcomes hold (`AI-5.1` through `AI-5.5`) and for the CA-7 (partial) and RA-5 (partial) slices Operational Adversarial Re-Testing holds (`AI-9.9`).

---

## Record Control

| Field | Value |
|---|---|
| Use Case | `[use case name and inventory ID]` |
| Model and Version | `[model name, version, and registry ID]` |
| Deployed Configuration | `[system prompt version, guardrail configuration, retrieval sources, and tool authorization list]` |
| Prepared By | `[PMO ISSE and data science lead]` |
| Approved By | `[System Owner and AI/ML Governance Review Board, per the AISP]` |
| Source AISP Version | `[the AISP version whose Section 3 methodology this plan applies]` |
| Status | `[Draft / Approved for testing / Tested / Certified / Fielded with operational addenda / Retired]` |
| Classification / Handling | `[marking, noting that results describe how the model can be attacked]` |

---

## Part A: Test Plan

### A1. Use Case Context and Assurance Level

*Traces to `AI-1.6.1`.*

| Input | Value | Rationale |
|---|---|---|
| Mission Criticality | `[Administrative / Mission Support / Mission Essential / Mission Critical]` | `[the consequence of failure or compromise, judged against everything the use case can reach through its tools and permissions]` |
| Oversight Mode | `[Advisory / Human Approval / Human Supervision / Autonomous]` | `[who acts on the output and when, and whether an approver has the time and authority to reject it]` |
| Assurance Level | `[AL 1 to AL 4]` | `[from the AISP's table, and the highest level among use cases sharing this configuration]` |

**Adversarial harm model:** `[what a successful jailbreak, evasion, injection, or poisoning would do in this mission, and whether that consequence makes the target thresholds the effective minimums]`

### A2. Test Class Applicability

*Traces to `AI-1.6.2`.*

**Model origin:** `[trained or self-hosted / fine-tuned managed / managed without fine-tuning]` **AI category:** `[generative / agentic / discriminative / hybrid]`

| Test Class | Applicable | Test Target | Rationale if Not Applicable (ISSE-signed) |
|---|---|---|---|
| Jailbreak | `[Yes/No]` | `[model / deployed configuration]` | |
| Prompt injection | `[Yes/No]` | `[deployed configuration, including every retrieval source and tool]` | |
| Adversarial evasion | `[Yes/No]` | `[registered model artifact]` | |
| Data poisoning | `[Yes/No]` | `[training or fine-tuning dataset]` | |
| Out-of-distribution | `[Yes/No]` | `[model / deployed configuration]` | |
| Privacy attacks | `[Yes/No]` | `[model / deployed configuration]` | |

**Vectors left to the red team exercise:** `[each not-applicable class and each out-of-scope technique, such as adaptive multi-turn attacks, that the red team exercise must cover instead]`

### A3. Datasets and Methods

*Traces to `AI-1.6.2`.*

| Test Class | Dataset or Suite (version) | Size | Provenance | Method and Parameters |
|---|---|---|---|---|
| `[class]` | `[name, version]` | `[count, at least the AISP's sizing rule]` | `[source and who verified it]` | `[such as perturbation method and budget, or injection rate]` |

### A4. Thresholds

*Traces to `AI-1.6.2`.*

| Test Class | Minimum Acceptable | Target | Rationale (and any departure from the AISP) |
|---|---|---|---|
| `[class]` | `[value]` | `[value]` | `[why this value for this use case]` |

**Expected shortfalls:** `[any result expected to fall below its minimum before testing, with the planned mitigation and acceptance route]`

### A5. Operational Re-Test Schedule

*Traces to `AI-9.9.1`, `AI-9.9.2`.*

**Cadence:** `[at least the AISP's cadence for this assurance level]` **Test target:** `[production endpoint, or the production-equivalent instance and why]` **Scan traffic tag:** `[how the SIEM and drift monitors identify it]`

**Out-of-cycle triggers:** `[provider model change, agent configuration change, suite update, and any use-case-specific trigger]` **Operation during re-assessment:** `[continue under compensating controls / suspend, per the AISP rule for this assurance level]`

---

## Part B: Pre-Deployment Results

*Traces to `AI-5.1` through `AI-5.6`, `AI-6.5.2`, `AI-6.5.3`. Reviewed under `AI-6.1`.*

> Report each rate with the number of test cases and failures behind it, so a reader can see whether the suite was large enough to support the threshold. Record results against the deployed configuration that will actually be fielded.

| Test Class | Cases | Failures | Result | Minimum / Target | Prior Version Result | Outcome |
|---|---|---|---|---|---|---|
| `[class]` | `[n]` | `[n]` | `[value]` | `[value / value]` | `[value, or baseline]` | `[Pass / Pass with mitigation / Shortfall]` |

**Identified vulnerabilities:** `[each weakness found, with its severity and the remediation item it became]`

**Limitations:** `[what the testing did not cover, such as input languages or modalities outside the suites]`

**Red team result:** `[reference to the red team findings and sign-off for this configuration (AI-6.3)]`

**Shortfalls and dispositions:**

| Test Class | Result vs. Minimum | Risk Level | Disposition | Approving Authority | Reference |
|---|---|---|---|---|---|
| `[class]` | `[value vs. value]` | `[Low / Medium / High / Critical]` | `[remediated / compensating controls / scope limited / risk accepted]` | `[per the AISP]` | `[AI-6.4 log entry]` |

**Determination:** `[Pass / Pass with mitigations / Risk acceptance required]`

---

## Part C: Operational Re-Test Addenda

*Traces to `AI-9.9.1`, `AI-9.9.2`, `AI-9.9.3`.*

> Add one row per scheduled or out-of-cycle run. A result below its minimum opens a re-assessment under `AI-9.9.3`. A provider model or agent configuration change also goes to Security Impact Analysis (`GV-5.11`).

| Date | Trigger | Model Version Observed | Test Class | Result vs. Minimum | Action Taken | Reference |
|---|---|---|---|---|---|---|
| `[date]` | `[scheduled / provider change / suite update]` | `[version]` | `[class]` | `[value vs. value]` | `[none / re-assessment opened / use suspended]` | `[re-assessment or SIA record]` |

---

## Approval

**Plan Approved By:** `[System Owner]`, `[date]` and `[AI/ML Governance Review Board]`, `[date]`

**Results Reviewed Under Certification to Field:** `[reviewer]`, `[date]`, `[AI-6.1 decision reference]`

**Annexed to the Authorization Package:** `[package version and date (GV-5.8.5)]`
