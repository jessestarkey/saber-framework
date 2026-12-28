# Key Management Plan (KMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Key Management Plan per the SABER (`DA-3.13`, in [07-saber-data.md](../framework/07-saber-data.md)). The KMP is the Data focus area's second governing plan-type deliverable, and it covers the algorithms, keys, certificates, and vaults that protect the data the DMP governs. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 19 activities route into the KMP. Activities are the right unit for tracing NIST control coverage, but they are the wrong unit for a document a person reads. Instead, this template groups them into **6 thematic sections** by subject rather than by the SABER capability that produced them. Unlike the other plan templates, **there is no appendix here**, because every one of the 19 items is a genuine decision or procedure rather than a catalog or rule set a system merely consults. Every section still names the SABER activity IDs it traces to.
>
> **How this document relates to others:**
> - **The DMP.** The two form a pair that is disjoint by subject. The DMP governs what data exists and what handling each class requires, while this plan governs the algorithms, keys, certificates, and vaults that implement that protection. Thus, a mapping from classification to encryption *requirement* belongs in the DMP. The algorithm baseline, key ownership infrastructure, and certificate lifecycle that the requirement draws on belong here.
> - **The Security Implementation Plan.** It selects the HSM, vault product, or CA platform that implements this plan, and it is the record of that selection. This plan states each determination, such as which algorithms are approved, what the key rotation cadence is, and which vault tier is selected, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Data focus area outcome narratives point here for specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
>
> **This document's own NIST Control Mapping:** `SC-1 (partial)`, `CM-3(6) (partial)` (`DA-3.13`). `CM-3(6)` is claimed because each change to the program's cryptographic mechanisms revises this plan through configuration control. It is partial because changes to the mechanisms themselves follow the general change process under `CM-3`. This plan operationalizes the cryptographic and key management slice of the system and communications protection policy-and-procedures requirement. It follows the same disjoint-by-layer split the AMP records for `AC-1`. Since `SC-1` has no control enhancements defined in SP 800-53 Rev 5, the base-control citation is already as specific as the catalog allows.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| KMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Data focus area ISSE / PMO ISSE, with the key management, PKI, and secrets vault platform leads]` |
| Approved By | `[the accountable authority per DA-3.13.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Data focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, though the triggers that actually drive revision are event-driven, as Periodic Review and Revision below describes. This is a One-Time issuance (`DA-3.13.1`) that Periodic Review and Revision (`DA-3.13.3`) keeps current, rather than a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this KMP consolidates the program's key management decisions into a single governing document for [program name]. These decisions are the TLS enforcement policy, customer-managed-key adoption decision, approved cryptographic algorithm baseline, CNSA 2.0 transition plan, and vault service tier selection. They also include the key rotation cadences, key hierarchy and BYOK path, key escrow and recovery procedures, key compromise response and destruction procedures, signing and remote-access key arrangements, certificate profiles and issuance policy, revocation procedures, and secrets vault access policy. As a result, every outcome across the program that draws a key, certificate, or cryptographic algorithm has one referenceable source.]`

---

## 1. TLS and Algorithm Baselines

*Traces to `DA-2.2.1`, `DA-3.1.2`, `DA-3.2.1`, `DA-3.2.2`, `DA-3.2.3`.*

`[This section states the minimum TLS version, permitted cipher suites, and permitted key exchange and signature algorithms the program's data services may negotiate, drawn from the program's approved cryptographic baseline. It also gives the exception path for a service that cannot yet meet that baseline. It lists the approved algorithms, key lengths, modes, and protocol versions for each cryptographic use, namely data at rest, data in transit, and key management, along with their own exception path. Finally, it lays out the sequence in which the program moves to CNSA 2.0 approved algorithms, ordered against the cryptographic inventory's priorities and the transition guidance's published timelines. It also identifies the platform and vendor dependencies that gate each step. It points to the cryptographic inventory, which records each use of quantum-vulnerable public-key cryptography with its owner, the data it protects, and whether the system is long-lived, mission critical, internet facing, or widely depended on. For each use that cannot yet be upgraded, it records a mitigation naming the product, algorithm, criticality, migration path, and POA&M item. Finally, it states the crypto-agility requirements levied on every design and acquisition, including when hybrid key exchange is accepted as an interim step, and that an upgraded product runs only the approved profile.]`

---

## 2. Key Ownership and Vault Infrastructure

*Traces to `DA-2.5.1`, `DA-3.1.4`, `DA-3.3.2`.*

`[This section states which workloads and data classes require customer-managed keys and which may use platform-managed keys instead. It also sets the availability, rotation, recovery, and separation-of-duties requirements that attach to each choice. It names the key management and secrets vault service tier selected and gives the rationale for that choice. It also confirms the tier meets the program's required FIPS 140-3 validation level, hardware protection, availability, and transaction throughput. Where the program protects classified information with NSA-approved cryptography, it states which uses rely on Type 1 products or a Commercial Solutions for Classified (CSfC) layered solution. In that case, it also states that keying material for Type 1 products comes through NSA's key management infrastructure rather than the program's own.]`

---

## 3. Key Lifecycle Management

*Traces to `DA-3.5.1`, `DA-3.5.2`, `DA-3.5.4`, `DA-3.5.5`, `RC-2.2.2`.*

`[This section gives the rotation cadence for every key type the program manages, set by that key's use and the classification tier of the data it protects. It describes the program's key hierarchy, in which root and key-encryption keys stay separate from the data-encryption keys they wrap. It also describes the bring-your-own-key path available for externally generated material. It details how the program retains, protects, and recovers escrowed key material when an operational key is lost, destroyed, or otherwise unusable. It states who may approve a recovery and under what conditions. It gives the procedure for a suspected or confirmed key compromise, covering revocation, re-keying, re-encryption, and assessment of what the key exposed, and states how keys are destroyed at the end of their life. For the keys protecting backup data, it gives the rotation cadence set against the longest retention period any copy under them carries, and the escrow and recovery arrangement for each, since a backup is unreadable without its key.]`

---

## 4. Certificate Management

*Traces to `DA-3.7.1`, `DA-3.9.3`.*

`[This section defines the certificate profile and issuance policy for each certificate purpose, namely the validity period, required key usage extensions, subject alternative name constraints, and permitted algorithms. It also states the procedure for revoking a certificate on compromise, decommissioning, or role change. It names who may approve a revocation and the maximum acceptable interval for publishing the update to CRL or OCSP.]`

---

## 5. Secrets Vault Access

*Traces to `DA-3.10.1`.*

`[This section defines the vault's access policy, under which each principal receives only the specific secrets, keys, and operations its function requires. The ability to manage a secret stays separate from the ability to read it, and the ability to use a key stays separate from the ability to export or delete it.]`

---

## 6. Signing and Remote-Access Keys

*Traces to `NE-2.7.3`, `AP-2.13.1`, `AI-4.14.1`.*

`[This section records the keys other focus areas draw from the program's key management infrastructure. For remote access, it covers the algorithms permitted for the SSH keys and client certificates that authenticate sessions and how those keys are generated, rotated, and revoked. For container image signing and ML artifact signing, it names each signing identity, how its key is protected, where signatures and attestations are stored, and how the key is issued, rotated, and revoked.]`

---

## Approval

> Per KMP Review and Approval (`DA-3.13.2`).

**Approved By:** `[name and role of the accountable authority]`

**Circulated To:** `[stakeholders across the focus area's contributing capabilities, and the outcomes elsewhere in the program whose keys, certificates, and cryptographic algorithms this plan governs]`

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
- A product substitution recorded in the Security Implementation Plan, for any product this document names
