# Configuration Management Plan (CMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Configuration Management Plan per the SABER framework (`saber-framework` repo, `DI-6.1`) — the governing plan-type deliverable shared between the Device and Infrastructure and Network and Environment domains, unique among the framework's governing plans in spanning two domains rather than one. Device and Infrastructure's own text names it as the consolidation point for four of its own capabilities (Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, Endpoint Security); Network and Environment has no configuration-management plan of its own and records its architecture, segmentation, and access-control determinations into this same document instead. This template's seven capability sections (below) run straight from `DI-2` through `NE-3` with no separate domain-level heading in between — they are exactly the CMP Document Outline in `SABER-ARTIFACT-INVENTORY.md`'s seven capability branches, carried over item for item, just flattened by one level since the domain each capability belongs to is already evident from its code (`DI-` or `NE-`) and title. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **What this document is, and is not:**
> - **Not the Security Policy Framework (`GV-1.1`).** A disjoint-by-layer pair, not duplicates: `GV-1.1` issues the family-level `CM-1` *policy*; this plan operationalizes its *procedures* — the actual provisioning, change-control, baseline, compliance, and endpoint-protection determinations. Don't restate the Security Policy Framework's policy statement here, and don't expect this plan to stand alone without it — it's the procedures half of a pairing that needs both halves to satisfy `CM-1` in full.
> - **Not the Vulnerability and Patch Management Plan (VPMP).** The two stand side by side as Device and Infrastructure's pair of governing plans rather than one folded into the other, because they're read by different audiences on different cadences: this plan is the standing configuration baseline an engineer builds and audits against, while the VPMP is the remediation clock an assessor and operations team measure open findings against. Remediation service levels, risk-based prioritization criteria, and the risk-acceptance workflow for an unpatched flaw belong to the VPMP, not here.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the service restriction policy is, what a host-firewall rule baseline permits, which hardening framework the program adopted — not the specific vendor, product, or tool that enforces it. Stay as tool-agnostic here as the AMP and SADD are; tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Device and Infrastructure and Network and Environment domain outcome narratives are written at a higher level and point here for configuration specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.10.1`).
> - **No dedicated compliance-verification section, unlike the AMP.** `DI-6`'s own text is explicit about why: "Unlike the Identity domain's Account Management Plan, this capability does not need its own compliance-verification outcome: Configuration Policy Orchestration's Configuration Monitoring outcomes and Device Compliance already check live configuration against what the CMP documents on an ongoing basis domain-wide, so a duplicate verification function here would only re-cover ground those outcomes already own." Don't add a Compliance Verification Cross-Reference section here on the AMP's pattern — reference those existing monitoring outcomes where relevant instead of building a parallel structure the framework deliberately didn't.
>
> **This document's own NIST Control Mapping:** `CM-1 (partial)` (`DI-6.1`) — this plan operationalizes the configuration-management slice of the policy-and-procedures requirement, paired disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same control, the same split the AMP/`AC-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and the Media Protection Policy/`MP-1` each hold with their own family. `CM-9 (full)` — the on-point control for this outcome, the framework's only citation of it; claimed full rather than partial because no other outcome contributes to the configuration-management-plan obligation, and the Manage pillar's Security Implementation Plan guidance expressly declines `CM-9` and reserves it here. **Declined:** `CM-9(1)` — its subject is assigning development of the configuration-management process to personnel not directly involved in system development, a separation-of-duties arrangement this outcome does not take on.
>
> **A note on citation granularity.** Like the AMP, this document's reusable unit is the activity, cited at that granularity rather than its parent outcome's — `DI-2.2` (Asset Lifecycle Change Control) alone contributes three such items below (`DI-2.2.1`, `DI-2.2.2`, `DI-2.2.5`). Unlike the AMP, every one of the 53 items below traces to an activity whose own text — Description in most cases, Supplemental Guidance in a handful (`NE-2.11.1`, `NE-3.2.4`, `NE-3.5.1`, `NE-3.6.3`) — explicitly directs its determination "into the CMP" by name; none are included on consolidation judgment alone. Several asymmetries the framework itself had (activities that should have routed into this plan and didn't, including a device-compliance-policy activity, a hardening-framework-adoption activity, and — found on a later, independent re-sweep — six more spanning both domains) were found and corrected in `03-saber-device-and-infrastructure.md` and `04-saber-network-and-environment.md` during this outline's construction rather than left as unflagged gaps — see the CMP Document Outline's own "Framework gaps found and fixed" note in `SABER-ARTIFACT-INVENTORY.md`.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| CMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Device and Infrastructure / Network and Environment domain ISSE, with provisioning, compliance, endpoint-security, and network engineering leads]` |
| Approved By | `[the accountable authority per DI-6.1.2 — see Approval, below]` |
| Source SADD Version | `[the SADD version whose Device and Infrastructure and Network and Environment domain outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, but the triggers that actually drive revision are event-driven — see Periodic Review and Revision, below. This is a One-Time issuance (`DI-6.1.1`) kept current by CMP Periodic Review and Revision (`DI-6.1.3`) thereafter, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this CMP consolidates the secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds produced across Device and Infrastructure's four capabilities, together with the network architecture, segmentation, and access-control determinations produced across the whole of Network and Environment, into a single governing document for [program name] — giving provisioning, baseline enforcement, compliance, and endpoint- and network-protection activities one referenceable source.]`

**Note on section identity:** the seven capability sections below (`DI-2` through `DI-5`, then `NE-1` through `NE-3`) are the CMP Document Outline's own seven capability branches (`SABER-ARTIFACT-INVENTORY.md`), carried over by capability code so each heading matches the outcome and activity headings nested beneath it. The outline itself nests these seven under a Device and Infrastructure / Network and Environment domain split; this template omits that extra heading level and lets the `DI-`/`NE-` prefix carry the same information, so a reader never has to open two headings to reach a capability. The other sections in this template — Purpose and Scope above, and Approval and Periodic Review and Revision below — are this template's own front and back matter, not part of the outline, and carry no code for the same reason.

---

## `DI-2`: Asset Lifecycle

> Eight items, grouped under the three outcomes they trace to.

### `DI-2.1`: Secure Resource Provisioning

#### `DI-2.1.1`: Secure-By-Default Provisioning

`[The provisioning mechanisms (infrastructure-as-code modules, hardened base images, and landing-zone guardrails) configured so that every compute, storage, and platform-service resource is created with secure configuration settings applied by default.]`

#### `DI-2.1.2`: Provisioning Approval Workflows

`[The approval workflow that reviews and authorizes a resource provisioning request — confirming the secure-by-default baseline and required tags are in place — before the resource is deployed.]`

### `DI-2.2`: Asset Lifecycle Change Control

#### `DI-2.2.1`: Change Approval Workflow

`[The change approval workflow that routes every proposed change to a provisioned asset through review and documented approval or disapproval before the change is implemented, and the escalation path to the Manage pillar's Configuration Control Board.]`

#### `DI-2.2.2`: Change Risk Assessment

`[The impact-analysis criteria used to determine a proposed change's potential security impact — affected components, blast radius, control implications — and the results of that analysis, so the approval decision rests on an assessed risk.]`

#### `DI-2.2.5`: Emergency Change Process

`[The expedited change path for urgent changes that cannot wait for the standard approval cycle, the documented justification required at implementation, and the mandatory retrospective review and impact analysis afterward.]`

### `DI-2.3`: Resource Decommissioning Governance

#### `DI-2.3.1`: Secure Decommissioning Procedures

`[The procedure that securely retires a resource — sanitizing or wiping its storage, deallocating the resource, and reclaiming the identities, keys, and network access it held — and that tracks, documents, and verifies each retirement.]`

#### `DI-2.3.2`: Orphaned Resource Detection

`[The criteria for what counts as an orphaned resource (stale, unattributed, or long-idle) and the disposition path — reconciliation with an owner, or the decommissioning procedure.]`

#### `DI-2.3.3`: End-of-Life and End-of-Support Refresh Planning

`[For any component authorized to stay in service once vendor support has ended: the justification, the offsetting compensating controls, and the approving authority.]`

---

## `DI-3`: Baseline Configuration Standards

> Four items, grouped under the two outcomes they trace to.

### `DI-3.1`: Secure Configurations

#### `DI-3.1.2`: Configuration Frameworks

`[The configuration-hardening frameworks the program's baselines derive from (such as CIS Benchmarks and DISA STIGs) and the tailoring applied to them — the authoritative source every concrete baseline in this plan and elsewhere in the program points back to.]`

### `DI-3.5`: Secure OT/Legacy Device Baselines

#### `DI-3.5.1`: OT/ICS Vendor Hardening Guide Adoption

`[The OT and ICS device vendors' own published, device- and model-specific hardening guides adopted as the authoritative secure baseline for each OT and legacy device that can be configured directly, in place of the generic CIS/STIG benchmarks the IT-asset baseline derives from.]`

#### `DI-3.5.2`: Compensating Control Baseline Definition

`[For OT and legacy devices that cannot be hardened or configured directly at all, the baseline of compensating controls required around each device — network-layer isolation, gateway-based protection, and passive monitoring — that stands in for the device-level baseline it cannot support.]`

#### `DI-3.5.3`: Firmware Version and Patch-Level Baseline Tracking

`[The approved firmware version and patch level for each OT and legacy device model, as the known-good version standard downstream drift and compliance monitoring checks actual devices against.]`

---

## `DI-4`: Configuration Policy Orchestration

> Six items, grouped under the three outcomes they trace to.

### `DI-4.1`: Device Compliance

#### `DI-4.1.1`: Personally-Owned Device (BYOD) Posture Determination

`[Whether personally-owned devices may connect to the program's systems and networks at all — starting from a posture of prohibition — together with any AO-approved exception, the systems and data it covers, and the conditions attached to it.]`

#### `DI-4.1.3`: Compliance Policy Definitions

`[The compliance policy the UEM platform evaluates each managed device against: disk encryption, passcode and screen-lock complexity, minimum OS and patch level, jailbreak or root status, and required security agents.]`

#### `DI-4.1.5`: Compliance Remediation

`[The remediation actions taken to bring a non-compliant device back into compliance, and the enforcement thresholds — including the point at which a device is quarantined or blocked through conditional access.]`

### `DI-4.2`: Policy Service Restrictions

#### `DI-4.2.1`: Service Restriction Policy Framework

`[The service restriction policy for the program — the permitted set of network-facing and operating-system-level services, ports, and protocols, and the prohibited or nonsecure ones — as the authoritative least-functionality standard.]`

#### `DI-4.2.2`: Policy Scope and Enforcement

`[Which asset classes and environments the service restriction policy binds to, and the enforcement points that apply it — host-based firewalls, service managers, and platform service controls.]`

### `DI-4.3`: Unapproved Service Usage Monitoring and Alerting

#### `DI-4.3.2`: Alert and Response Workflows

`[The severity thresholds and disposition steps for an out-of-policy service the detection tooling flags, and the automated alert and response workflow it's routed into.]`

---

## `DI-5`: Endpoint Security

> Six items, grouped under the four outcomes they trace to.

### `DI-5.1`: Execution and Device Control

#### `DI-5.1.2`: Device Control

`[The permitted removable-media and peripheral device classes (USB mass storage, Bluetooth, other portable I/O) and the exception process for an unauthorized device requiring one.]`

#### `DI-5.1.3`: Application Control

`[The application allowlist enforced on managed endpoints under a deny-by-default, permit-by-exception policy, and the exception process for adding an executable, script, or installer to it.]`

### `DI-5.3`: Host Hardening and Integrity Protection

#### `DI-5.3.3`: Host Firewalls

`[The host-firewall rule baseline enforced on managed endpoints, servers, and mobile devices under a default-deny inbound posture, permitting only the ports and services the service restriction policy authorizes.]`

### `DI-5.4`: Endpoint Detection

#### `DI-5.4.6`: EDR Blocking/Enforcement Mode

`[The EDR sensor's block-mode policy scope and exclusions — which detected malicious processes are automatically killed, quarantined, or blocked without waiting for analyst action, and what's excluded from that automatic action.]`

### `DI-5.5`: Endpoint Response

#### `DI-5.5.2`: Automated Investigation and Response

`[The XDR/EDR platform's automated-response scope and approval boundaries — which alerts it triages and gathers context on automatically, and which remediation actions it may take versus only recommend.]`

#### `DI-5.5.4`: Device Isolation

`[The EDR/XDR platform's isolation scope and release criteria — what a network-isolated host is still permitted (its management channel, for investigation) and the conditions for releasing it back onto the network.]`

---

## `NE-1`: Network Management and Segmentation

> Nine items, grouped under the seven outcomes they trace to.

### `NE-1.1`: Network Centralization and Standardization

#### `NE-1.1.2`: Firewall Standardization and Routing Management

`[The approved firewall ruleset and routing configuration baseline that network devices must conform to — the network-infrastructure standard the enforcement and drift-detection layers measure against.]`

#### `NE-1.1.3`: Network Resource Configuration Governance

`[The governance process that routes every change to network resource configuration through documented review and approval before it is applied.]`

### `NE-1.2`: Network Infrastructure Device Hardening

#### `NE-1.2.1`: Network Device Hardening Baseline Definition

`[The documented hardening baseline for each network device class, derived from the benchmark and STIG content Configuration Frameworks (DI-3.1.2) already adopts, together with its approved deviations.]`

#### `NE-1.2.3`: IPv6 and Dual-Stack Disposition

`[For each network segment, whether IPv6 is enabled or disabled, and — wherever it is enabled — the filtering, logging, and first-hop protections extended to IPv6 at parity with IPv4.]`

### `NE-1.4`: Network Macro Segmentation

#### `NE-1.4.3`: Subnet Allocation and Segmentation Plan

`[The subnet and network segment allocation scheme that realizes the network topology design, and its segment-to-boundary assignments.]`

### `NE-1.5`: Network Micro Segmentation

#### `NE-1.5.1`: Communication Requirements Mapping

`[The workload-to-workload and application-to-application communication each system legitimately requires — the approved-flow baseline the allow and deny rules are derived from.]`

### `NE-1.6`: IT/OT Zone and Conduit Segmentation (IEC 62443)

#### `NE-1.6.1`: Zone and Conduit Model Definition

`[The program's OT and legacy assets grouped into criticality-based security zones, and the conduits that carry the authorized communication between those zones — the resulting zone-and-conduit model.]`

### `NE-1.7`: Network Access Control (NAC/802.1X)

#### `NE-1.7.2`: NAC Device Compliance/Posture Policy Definition

`[The device compliance and posture policy — patch level, endpoint-protection state, configuration criteria — that the NAC admission decision applies alongside authentication, as the admission standard the enforcement points are configured against.]`

### `NE-1.8`: Wireless Network Access Control

#### `NE-1.8.1`: Wireless Access Policy and Authorization

`[Every type of wireless access the program permits, the configuration and connection requirements and implementation guidance governing each, and the requirement that embedded radios on components not authorized for a given type be disabled.]`

---

## `NE-2`: Network Boundary Security

> Twelve items, grouped under the six outcomes they trace to.

### `NE-2.4`: Network Firewall

#### `NE-2.4.1`: Hub and Spoke Cloud Network Topology

`[The hub-and-spoke topology design in which a central hub network hosts the shared firewall and security services and each workload spoke connects only through that hub, consolidating external and inter-spoke connections to a single managed access point.]`

#### `NE-2.4.6`: Firewall Policies and Filtering Rules

`[The firewall's network and application rule collections that permit only the approved source, destination, port, and protocol combinations at the hub boundary, and deny all other traffic.]`

### `NE-2.6`: Web Application Firewall

#### `NE-2.6.2`: WAF Policy Configurations and Custom Rules

`[The managed rule sets (provider's OWASP core rule set, known-exploit signatures) and any application-specific custom rules configured so the WAF blocks SQL injection, cross-site scripting, and other application-layer exploit payloads.]`

#### `NE-2.6.7`: API Protection Policy and Schema Validation

`[Each exposed API's schema loaded into the WAF as an API protection policy — rejecting requests outside what the schema declares, restricting the interface to its registered client population, and the API-specific rule content covering broken object-level authorization, mass assignment, and similar abuse patterns.]`

### `NE-2.7`: Secure Remote Access

#### `NE-2.7.2`: JIT Network Port Access

`[The eligibility and approval criteria for time-bound, just-in-time opening of specific host ports and services — opened only when an authenticated, approved request requires them, and closed automatically when the access window expires.]`

#### `NE-2.7.7`: Split Tunneling Prevention

`[The full-tunnel routing requirement enforced on every remote-access client, and the documented safeguards required for the rare, specifically provisioned split-tunneling exception.]`

### `NE-2.9`: Unidirectional Gateways

#### `NE-2.9.1`: Gateway Placement and Boundary Identification

`[Each point on the IT/OT boundary where telemetry must leave a control environment while no return path may exist, the placement of a unidirectional gateway at each point, and the required data direction.]`

#### `NE-2.9.3`: Allowed Data Flow/Protocol Definition

`[The specific data types, files, and protocols permitted to traverse the gateway in the sanctioned direction — the permitted one-way flows as the required information-type separations the diode enforces, denying everything else.]`

### `NE-2.11`: Industrial Protocol Filtering (DPI)

#### `NE-2.11.1`: Protocol-Aware DPI Deployment

`[The fail-open or fail-closed disposition of each deep-packet-inspection point — decided with the process owner — for the inline DPI deployed at each IT/OT conduit and boundary point carrying industrial traffic.]`

#### `NE-2.11.2`: Allowed Function Code/Command Allow-Listing

`[Per protocol and per source, the function codes and commands each communicating party is sanctioned to issue — the resulting allow-list.]`

#### `NE-2.11.4`: DPI Rule Tuning and False-Positive Management

`[Each tuning decision made when refining the DPI rules against observed legitimate process behavior, to eliminate false positives without widening the sanctioned command scope.]`

### `NE-2.12`: Ports, Protocols, and Services Matrix (PPSM)

#### `NE-2.12.2`: PPS Baseline Documentation and Approval

`[The approved PPS baseline — each registered port, protocol, and service with its boundary, mission justification, and approving authority — as the authoritative statement of what may cross.]`

---

## `NE-3`: Network Visibility

> Eight items, grouped under the six outcomes they trace to.

### `NE-3.2`: IDPS

#### `NE-3.2.4`: IDPS Mode Configuration

`[Per rule set, whether a signature match is alerted or dropped — the promotion path from alert to deny mode once a rule set's alert behavior is understood, and any rule set deliberately left in alert.]`

#### `NE-3.2.5`: Signature Fine-Tuning

`[Each tuning decision made when suppressing or narrowing signatures that fire on known-good application behavior, without surrendering coverage of the underlying threat class.]`

### `NE-3.3`: Trusted DNS Service

#### `NE-3.3.1`: Managed DNS Service Selection

`[The managed DNS service selected for the program's resolution, provisioned redundantly across availability zones or regions, with the externally-reachable authoritative role separated from the internal recursive-resolution role — the resulting resolution architecture.]`

#### `NE-3.3.4`: Secure DNS Deployment Guidelines

`[The secure-DNS deployment standard: signature validation enabled on recursive resolvers, encrypted resolver transport required on supporting paths, and hosts prohibited from bypassing the approved resolver.]`

### `NE-3.4`: Private DNS Service

#### `NE-3.4.3`: Custom DNS for Restricted Resolution

`[The custom resolver configuration for enclaves that can reach no public or cloud-managed resolver — redundant local resolvers with internal root hints and conditional forwarders, and any upstream path off the enclave denied — the resulting resolution architecture.]`

### `NE-3.5`: DNS Advanced Protection

#### `NE-3.5.1`: Managed DNS Threat Protection

`[The exception path for releasing a domain the DNS threat-protection feed has blocked as known-malicious, newly-registered, or algorithmically generated, and the record of every exception granted.]`

### `NE-3.6`: Native Email Messaging Service

#### `NE-3.6.3`: Internal Sender Authentication (DKIM/SPF/DMARC)

`[The DKIM signing, SPF record, and DMARC policy configuration for the internal mail domain, the interim monitor-mode period, and the record of when enforcement (quarantine or reject) was reached.]`

### `NE-3.8`: OT/Legacy Passive Monitoring

#### `NE-3.8.2`: Anomaly Detection Rule/Model Tuning

`[Each tuning decision and its sensitivity setting, made when tuning the passive monitoring platform's detection rules and statistical models against the developed baseline profile.]`

---

## Approval

> Per CMP Review and Approval (`DI-6.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across Device and Infrastructure's four capabilities and Network and Environment whose determinations this plan consolidates]`

**Approval Date:** `[date]`

---

## Periodic Review and Revision

> Per CMP Periodic Review and Revision (`DI-6.1.3`).

**Review Cadence:** Annual, as a floor.

**Revision Triggers (event-driven, not calendar-driven):**
- A change to provisioning mechanisms
- A change to baseline standards
- A change to endpoint protection tooling
- A change to a governing requirement
- A material finding from Configuration Policy Orchestration's Configuration Monitoring outcomes or Device Compliance that this plan cannot reconcile without a plan update
