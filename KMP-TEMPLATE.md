# Key Management Plan (KMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Key Management Plan per the SABER framework (`saber-framework` repo, `DA-3.13`) — the Data domain's second governing plan-type deliverable, covering the cryptographic machinery (algorithms, keys, certificates, vaults) that protects the data the DMP governs. Cryptographic Management hands most of its determinations to this single document, with two crossing over from the sibling Data Encryption capability; this template's two capability sections (below) are exactly the KMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`, carried over item for item. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **What this document is, and is not:**
> - **Not the DMP.** The two are a disjoint-by-subject pair: the DMP governs what data exists and what handling each class requires; this plan governs the algorithms, keys, certificates, and vaults that implement that protection. A classification-to-encryption-*requirement* mapping belongs in the DMP; the algorithm baseline, key ownership infrastructure, and certificate lifecycle that requirement draws on belong here.
> - **Not the Security Implementation Plan.** This plan states the determination itself — which algorithms are approved, what the key rotation cadence is, which vault tier is selected — not the specific HSM, vault product, or CA platform that implements it. Tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Data domain outcome narratives point here for specifics rather than restating them — "see KMP `DA-3.5`: Key Lifecycle Automation for the rotation cadences," not a second copy of them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
>
> **This document's own NIST Control Mapping:** `SC-1 (partial)` (`DA-3.13`) — this plan operationalizes the cryptographic and key management slice of the system and communications protection policy-and-procedures requirement, the same disjoint-by-layer split the AMP records for `AC-1`. `SC-1` has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.
>
> **A note on citation granularity.** This document's reusable unit is the *activity*, not its parent outcome — each item in the two capability sections below traces to one specific activity, cited at that granularity, and every one of them carries the citation in its own Description. This plan is also the resolution destination for outcomes across other domains that consume rather than contribute — Remote Access Key Management, Trusted DNS Service's zone-signing key material, the Application and Artificial Intelligence domains' artifact-signing key arrangements, and the Operate pillar's Backup Encryption Key Lifecycle Management among them — none of which are included below, since they read this plan's determinations rather than producing new ones. See the KMP Document Outline in `SABER-ARTIFACT-INVENTORY.md` for the full methodology, including the four framework gaps this template's construction found and fixed.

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

`[One paragraph: this KMP consolidates the TLS enforcement policy, customer-managed-key adoption decision, approved cryptographic algorithm baseline, CNSA 2.0 transition plan, vault service tier selection, key rotation cadences, key hierarchy and BYOK path, key escrow and recovery procedures, certificate profiles and issuance policy, revocation procedures, and secrets vault access policy produced across the Data domain's Data Encryption and Cryptographic Management capabilities into a single governing document for [program name], giving every outcome across the program that draws a key, certificate, or cryptographic algorithm one referenceable source.]`

**Note on section identity:** the two capability sections below (`DA-2`, `DA-3`) are the KMP Document Outline's own two capability branches (`SABER-ARTIFACT-INVENTORY.md`), carried over by capability code, so each heading matches the outcome and activity headings nested beneath it — and matches the outline's own headings node for node. The other sections in this template — Purpose and Scope above, and Approval and Periodic Review and Revision below — are this template's own front and back matter, not part of the outline, and carry no code for the same reason.

---

## `DA-2`: Data Encryption

> Two items, grouped under the two outcomes they trace to.

### `DA-2.2`: TLS Encryption Enforcement

#### `DA-2.2.1`: Minimum TLS Version/Cipher Suite Enforcement Policy

`[The minimum TLS version, permitted cipher suites, and permitted key exchange and signature algorithms the program's data services may negotiate, drawn from the approved cryptographic baseline, and the exception path.]`

### `DA-2.5`: Encryption Key Ownership and Control

#### `DA-2.5.1`: Customer-Managed-Key Adoption Decision and Requirements Definition

`[Which workloads and data classes require customer-managed keys and which may use platform-managed keys, and the availability, rotation, recovery, and separation-of-duties requirements each choice carries.]`

---

## `DA-3`: Cryptographic Management

> Nine items, grouped under the six outcomes they trace to.

### `DA-3.1`: FIPS 140 / Approved Cryptographic Module Baseline

#### `DA-3.1.2`: Approved Cryptographic Algorithm/Protocol Baseline Enforcement

`[The approved algorithms, key lengths, modes, and protocol versions permitted for each of the program's cryptographic uses — data at rest, data in transit, and key management — and the exception path.]`

### `DA-3.2`: Post-Quantum Cryptography Readiness

#### `DA-3.2.2`: CNSA 2.0 Algorithm Transition Planning

`[The sequence of the program's move to CNSA 2.0 approved algorithms against the cryptographic inventory's priorities and the transition guidance's timelines, and the platform/vendor dependencies gating each step.]`

### `DA-3.3`: Key Management Policies and Infrastructure

#### `DA-3.3.2`: Vault Service Tier Selection

`[The key management and secrets vault service tier selected — meeting the program's required FIPS 140 validation level, hardware protection, availability, and transaction throughput — and the rationale.]`

### `DA-3.5`: Key Lifecycle Automation

#### `DA-3.5.1`: Automated Key Rotation

`[The rotation cadence for every key the program manages, set by its key use and classification tier.]`

#### `DA-3.5.2`: Key Hierarchy and BYOK

`[The program's key hierarchy — root and key-encryption keys separated from the data-encryption keys they wrap — and the bring-your-own-key path for externally generated material.]`

#### `DA-3.5.4`: Key Escrow and Recovery Procedures

`[The procedures by which escrowed key material is retained, protected, and recovered when an operational key is lost, destroyed, or rendered unusable, and who may authorize a recovery and under what conditions.]`

### `DA-3.7`: Certificate Policies and Integration

#### `DA-3.7.1`: Certificate Management Infrastructure

`[The certificate profiles and issuance policy each certificate purpose uses — validity period, key usage extensions, subject alternative name constraints, and permitted algorithms.]`

### `DA-3.9`: Certificate Lifecycle and Revocation

#### `DA-3.9.3`: Revocation Procedures

`[The procedures for revoking a certificate on compromise, decommissioning, or role change, who may authorize a revocation, and the maximum acceptable CRL/OCSP publication interval.]`

### `DA-3.10`: Secrets Vault Access Controls

#### `DA-3.10.1`: Secrets Vault Access Policy Configuration

`[The vault's access policy — each principal granted only the specific secrets, keys, and operations its function requires, with secret management separated from secret reading and key use separated from key export/deletion.]`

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
