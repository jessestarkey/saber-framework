# Key Management Plan (KMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Key Management Plan per the SABER framework (`saber-framework` repo, `DA-3.13`) — the Data domain's second governing plan-type deliverable, covering the cryptographic machinery (algorithms, keys, certificates, vaults) that protects the data the DMP governs. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 12 activities route into the KMP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **5 thematic sections** by subject instead of by which SABER capability produced them. Unlike the other plan templates, **there's no appendix here** — every one of the 12 items is a genuine decision or procedure, not a catalog or rule set a system merely consults. Every section still names the SABER activity IDs it traces to.
>
> **What this document is, and is not:**
> - **Not the DMP.** The two are a disjoint-by-subject pair: the DMP governs what data exists and what handling each class requires; this plan governs the algorithms, keys, certificates, and vaults that implement that protection. A classification-to-encryption-*requirement* mapping belongs in the DMP; the algorithm baseline, key ownership infrastructure, and certificate lifecycle that requirement draws on belong here.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which algorithms are approved, what the key rotation cadence is, which vault tier is selected — not the specific HSM, vault product, or CA platform that implements it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Data domain outcome narratives point here for specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.9.1`).
>
> **This document's own NIST Control Mapping:** `SC-1 (partial)` (`DA-3.13`) — this plan operationalizes the cryptographic and key management slice of the system and communications protection policy-and-procedures requirement, the same disjoint-by-layer split the AMP records for `AC-1`. `SC-1` has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| KMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Data domain ISSE / PMO ISSE, with the key management, PKI, and secrets vault platform leads]` |
| Approved By | `[the accountable authority per DA-3.13.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Data domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`DA-3.13.1`) kept current by Periodic Review and Revision (`DA-3.13.3`) thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this KMP consolidates the TLS enforcement policy, customer-managed-key adoption decision, approved cryptographic algorithm baseline, CNSA 2.0 transition plan, vault service tier selection, key rotation cadences, key hierarchy and BYOK path, key escrow and recovery procedures, certificate profiles and issuance policy, revocation procedures, and secrets vault access policy produced across the Data domain into a single governing document for [program name], giving every outcome across the program that draws a key, certificate, or cryptographic algorithm one referenceable source.]`

---

## 1. TLS and Algorithm Baselines

*Traces to `DA-2.2.1`, `DA-3.1.2`, `DA-3.2.2`.*

`[This section states the minimum TLS version, the permitted cipher suites, and the permitted key exchange and signature algorithms that the program's data services are allowed to negotiate, drawn from the program's approved cryptographic baseline, along with the exception path for a service that cannot yet meet it. It gives the approved algorithms, key lengths, modes, and protocol versions permitted for each cryptographic use — data at rest, data in transit, and key management — and its own exception path. It also lays out the sequence in which the program moves to CNSA 2.0 approved algorithms, ordered against the cryptographic inventory's priorities and the transition guidance's published timelines, and identifies the platform and vendor dependencies that gate each step.]`

---

## 2. Key Ownership and Vault Infrastructure

*Traces to `DA-2.5.1`, `DA-3.1.4`, `DA-3.3.2`.*

`[This section states which workloads and data classes require customer-managed keys and which may use platform-managed keys instead, and the availability, rotation, recovery, and separation-of-duties requirements that attach to each choice. It also names the key management and secrets vault service tier selected, confirms it meets the program's required FIPS 140-3 validation level, hardware protection, availability, and transaction throughput, and gives the rationale for the tier chosen. Where the program protects classified information with NSA-approved cryptography, it states which uses rely on Type 1 products or a Commercial Solutions for Classified (CSfC) layered solution, and that keying material for Type 1 products comes through NSA's key management infrastructure rather than the program's own.]`

---

## 3. Key Lifecycle Management

*Traces to `DA-3.5.1`, `DA-3.5.2`, `DA-3.5.4`.*

`[This section gives the rotation cadence for every key type the program manages, set according to that key's use and the classification tier of the data it protects. It describes the program's key hierarchy — root and key-encryption keys held separate from the data-encryption keys they wrap — and the bring-your-own-key path available for externally generated material. It also details the procedures for retaining, protecting, and recovering escrowed key material when an operational key is lost, destroyed, or otherwise unusable, and states who is authorized to approve a recovery and under what conditions.]`

---

## 4. Certificate Management

*Traces to `DA-3.7.1`, `DA-3.9.3`.*

`[This section defines the certificate profile and issuance policy used for each certificate purpose — validity period, required key usage extensions, subject alternative name constraints, and permitted algorithms. It also states the procedure for revoking a certificate on compromise, decommissioning, or role change, who is authorized to approve a revocation, and the maximum acceptable interval for publishing the update to CRL or OCSP.]`

---

## 5. Secrets Vault Access

*Traces to `DA-3.10.1`.*

`[This section defines the vault's access policy: each principal is granted only the specific secrets, keys, and operations its function requires, the ability to manage a secret is kept separate from the ability to read it, and the ability to use a key is kept separate from the ability to export or delete it.]`

---

## Approval

> Per KMP Review and Approval (`DA-3.13.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across the domain's contributing capabilities, and the outcomes elsewhere in the program whose keys, certificates, and cryptographic algorithms this plan governs]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per KMP Periodic Review and Revision (`DA-3.13.3`).

**Review Cadence:** Annual, as a floor, with an event-driven trigger on any change to the approved algorithm baseline or a post-quantum transition milestone.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to the approved algorithm baseline
- A change to the key and certificate infrastructure
- A post-quantum transition milestone
- A change to a governing requirement
