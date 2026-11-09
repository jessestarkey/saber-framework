# Configuration Management Plan (CMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Configuration Management Plan per the SABER framework (`saber-framework` repo, `DI-6.1`) — the governing plan-type deliverable shared across the Device and Infrastructure, Network and Environment, and Detection domains. Replace every `[bracketed]` placeholder and delete guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 57 activities across three domains route into the CMP — the right unit for tracing NIST control coverage, the wrong unit for a document a person reads. This template groups them into **14 thematic sections** by subject (provisioning, change management, maintenance, hardening baselines, endpoint controls, network segmentation, DNS, detection-data retention, and so on) instead of by which SABER capability produced them. Section 13 is Detection's own contribution — three record-retention determinations (`DE-3.2.1`, `DE-3.2.2`, `DE-3.2.4`) that already named the CMP in their own text but were never picked up here until a later audit of the framework's standalone document list caught the gap. It also pulls **9 activities that are reference data, not policy prose** — rule sets, allow-lists, subnet tables, a firmware-version-per-device-model table — into their own appendix, the same split `AMP-TEMPLATE.md` uses for its role catalogs. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **Four items are flagged, not resolved.** `NE-2.11.4`, `NE-3.2.5`, and `NE-3.8.2` are each phrased as "the tuning decisions made when..." — that reads like a log of individual tuning events rather than a single decided standard, the same shape that got four items pulled from the AMP entirely. `NE-3.5.1` is split: its exception *path* is a genuine policy, but it also cites "the record of every exception granted," which is a log. None of the four have been changed here — they're left in their sections below with a note, the same way three debatable AMP items were left in place rather than resolved by default. Section 11 and Section 12 carry the flags.
>
> **What this document is, and is not:**
> - **Not the Security Policy Framework (`GV-1.1`).** A disjoint-by-layer pair, not duplicates: `GV-1.1` issues the family-level `CM-1` *policy*; this plan operationalizes its *procedures* — the actual provisioning, change-control, baseline, compliance, and endpoint-protection determinations. Don't restate the Security Policy Framework's policy statement here, and don't expect this plan to stand alone without it — it's the procedures half of a pairing that needs both halves to satisfy `CM-1` in full.
> - **Not the Vulnerability and Patch Management Plan (VPMP).** The two stand side by side as Device and Infrastructure's pair of governing plans rather than one folded into the other, because they're read by different audiences on different cadences: this plan is the standing configuration baseline an engineer builds and audits against, while the VPMP is the remediation clock an assessor and operations team measure open findings against. Remediation service levels, risk-based prioritization criteria, and the risk-acceptance workflow for an unpatched flaw belong to the VPMP, not here.
> - **Not the Security Implementation Plan.** This plan states the determination itself — what the service restriction policy is, what a host-firewall rule baseline permits, which hardening framework the program adopted — not the specific vendor, product, or tool that enforces it. Stay as tool-agnostic here as the AMP and SADD are; tool and product selection belongs in the Security Implementation Plan.
> - **Not the SSP.** The SSP's Device and Infrastructure and Network and Environment domain outcome narratives are written at a higher level and point here for configuration specifics rather than restating them. This document is where those specifics actually live; keep them precise and in one place.
> - **Not the SCTM.** No control-by-control classification (System-Specific/Hybrid/Inherited) belongs here — that's the SCTM's own field (`GV-5.9.1`).
> - **No dedicated compliance-verification section, unlike the AMP.** `DI-6`'s own text is explicit about why: "Unlike the Identity domain's Account Management Plan, this capability does not need its own compliance-verification outcome: Configuration Policy Orchestration's Configuration Monitoring outcomes and Device Compliance already check live configuration against what the CMP documents on an ongoing basis domain-wide, so a duplicate verification function here would only re-cover ground those outcomes already own." Don't add a Compliance Verification Cross-Reference section here on the AMP's pattern — reference those existing monitoring outcomes where relevant instead of building a parallel structure the framework deliberately didn't.
>
> **This document's own NIST Control Mapping:** `CM-1 (partial)` (`DI-6.1`) — this plan operationalizes the configuration-management slice of the policy-and-procedures requirement, paired disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same control, the same split the AMP/`AC-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and the Media Protection Policy/`MP-1` each hold with their own family. `CM-9 (full)` — the on-point control for this outcome, the framework's only citation of it; claimed full rather than partial because no other outcome contributes to the configuration-management-plan obligation, and the Manage pillar's Security Implementation Plan guidance expressly declines `CM-9` and reserves it here. **Declined:** `CM-9(1)` — its subject is assigning development of the configuration-management process to personnel not directly involved in system development, a separation-of-duties arrangement this outcome does not take on.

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

`[One paragraph: this CMP consolidates the secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds produced across Device and Infrastructure's four capabilities, together with the network architecture, segmentation, and access-control determinations produced across the whole of Network and Environment, and the record-tiering and retention determinations Detection's Log Retention Strategy outcome produces, into a single governing document for [program name] — giving provisioning, baseline enforcement, compliance, endpoint- and network-protection, and detection-data-retention activities one referenceable source.]`

---

## 1. Provisioning and Secure Defaults

*Traces to `DI-2.1.1`, `DI-2.1.2`.*

`[State which infrastructure-as-code modules, hardened base images, and landing-zone guardrails are in use, and confirm that every compute, storage, and platform-service resource they provision comes up with secure configuration settings applied from the start rather than hardened after the fact. Describe the approval workflow that sits in front of deployment — who reviews a provisioning request, what they check it against (the secure-by-default baseline and the required resource tags), and how that review is documented — so that nothing reaches the environment without having passed that gate.]`

---

## 2. Change Management

*Traces to `DI-2.2.1`, `DI-2.2.2`, `DI-2.2.5`, `NE-1.1.3`.*

`[Describe the standard change workflow: how a proposed change to a provisioned asset is submitted, reviewed, and either approved or disapproved before it's implemented, and the escalation path that sends higher-impact or contested changes to the Configuration Control Board. State the impact-analysis criteria used to size up a change's potential security impact — which components it touches, how far its blast radius extends, what existing controls it affects — and confirm the approval decision rests on that assessed risk rather than on the change alone. State that every proposed change enters the program's Security Impact Analysis (`GV-5.11`) intake before it is approved, and that a change the analysis judges significant goes to the SCA and AO before it is implemented; the analysis itself is recorded per change on `SIA-RECORD-TEMPLATE.md`, not here. Cover the emergency path separately: what qualifies as urgent enough to bypass standard approval, the justification that must be documented at implementation, and the retrospective review required afterward. State that changes to network resource configuration specifically are routed through the same kind of documented review and approval before being applied, regardless of which workflow handles them.]`

---

## 3. Decommissioning and End-of-Life

*Traces to `DI-2.3.1`, `DI-2.3.2`, `DI-2.3.3`.*

`[Describe the procedure for securely retiring a resource — how storage is sanitized or wiped, how the resource itself is deallocated, and how associated identities, keys, and network access are reclaimed — along with how each retirement is tracked, documented, and verified as complete. Define what counts as an orphaned resource (stale, unattributed, or idle beyond a set threshold) and the disposition path once one is found: reconciling it with an owner or decommissioning it outright. For any component the program allows to remain in service past its vendor's end-of-life or end-of-support date, state the justification required, the compensating controls that offset the loss of vendor support, and the authority that must approve the exception.]`

---

## 4. Hardening Baselines and Frameworks

*Traces to `DI-3.1.2`, `DI-3.5.1`, `DI-3.5.2`, `NE-1.2.1`, `NE-1.2.3`.*

`[Identify the configuration-hardening frameworks the program's baselines are built from — CIS Benchmarks, DISA STIGs — and describe how they've been tailored, since every concrete baseline in the program traces back to this source. For OT/ICS devices that can be configured directly, state that the vendor's own published, device- and model-specific hardening guide is adopted as the authoritative baseline in place of generic CIS/STIG content, and for legacy or OT devices that cannot be hardened at all, describe the compensating-control baseline used instead — network-layer isolation, gateway-based protection, passive monitoring. Define the hardening baseline for each class of network device, derived from that same benchmark and STIG content, along with any approved deviations. For each network segment, state whether IPv6 is enabled or disabled, and wherever it's enabled, confirm filtering, logging, and first-hop protections are extended to IPv6 at the same level as IPv4.]`

---

## 5. Device Compliance

*Traces to `DI-4.1.1`, `DI-4.1.3`, `DI-4.1.5`.*

`[Start from the default position that personally-owned devices are prohibited from connecting to program systems, then state whether an AO-approved exception exists, which systems and data it covers, and the conditions attached to it. Define the compliance policy the UEM platform evaluates every managed device against — disk encryption status, passcode and screen-lock complexity, minimum OS and patch level, jailbreak or root status, required security agents. Describe what happens when a device fails that check: the remediation actions used to bring it back into compliance, and the enforcement thresholds that determine when a non-compliant device is quarantined or blocked via conditional access.]`

---

## 6. Service Restriction and Least Functionality

*Traces to `DI-4.2.1`, `DI-4.2.2`, `DI-4.3.2`.*

`[Define the service restriction policy itself — the permitted set of network-facing and OS-level services, ports, and protocols, and the ones explicitly prohibited as nonsecure — as the program's authoritative least-functionality standard. State which asset classes and environments that policy applies to, and the enforcement points that actually carry it out: host-based firewalls, service managers, platform service controls. Describe how an out-of-policy service gets flagged, the severity thresholds that determine how seriously it's treated, and the automated alert and response workflow it triggers.]`

---

## 7. Endpoint Security Controls

*Traces to `DI-5.1.2`, `DI-5.1.3`, `DI-5.4.6`, `DI-5.5.2`, `DI-5.5.4`.*

`[Define device control policy: which classes of removable media and peripherals (USB mass storage, Bluetooth, other portable I/O) are permitted, and the exception process for approving a device outside that list. Define application control policy as deny-by-default, permit-by-exception on managed endpoints, along with the exception process for adding a new executable, script, or installer. Describe the EDR sensor's block-mode configuration — the scope of its automatic enforcement, which categories of detected malicious process it kills, quarantines, or blocks without waiting for analyst action, and what's excluded. Describe the XDR/EDR platform's automated investigation and response boundaries: which alerts it triages and gathers context on by itself, and which remediation actions it's authorized to take automatically versus only recommend. Describe device isolation behavior — what a network-isolated host is still allowed to do while isolated, and the conditions that must be met before it's released back onto the network.]`

---

## 8. Network Architecture and Segmentation

*Traces to `NE-1.1.2`, `NE-1.6.1`, `NE-2.4.1`, `NE-2.9.1`.*

`[Describe the approved firewall ruleset and routing configuration baseline that network devices are held to, and how enforcement and drift detection against that standard work. Describe the zone and conduit model used for OT and legacy assets — how they're grouped into criticality-based security zones, and which conduits carry the authorized communication paths between zones. Describe the hub-and-spoke cloud network topology in use: the central hub hosting shared firewall and security services, and the requirement that each workload spoke connect only through that hub. Identify each point on the IT/OT boundary where telemetry must leave the control environment with no path back in, the unidirectional gateway placed at each such point, and the data direction it enforces.]`

---

## 9. Network Access Control

*Traces to `NE-1.7.2`, `NE-1.8.1`.*

`[Define the device compliance and posture policy — patch level, endpoint-protection state, configuration criteria — that NAC checks alongside authentication before making an admission decision. Define every type of wireless access the program permits, the configuration and connection requirements attached to each, and the requirement that embedded radios on any component not authorized for wireless be disabled.]`

---

## 10. Boundary and API Protection

*Traces to `NE-2.6.7`, `NE-2.7.2`, `NE-2.7.7`.*

`[Describe how each exposed API's schema is loaded as its protection policy — rejecting any request that falls outside that schema, restricting access to registered clients, and covering abuse patterns such as broken object-level authorization and mass assignment. Define the eligibility and approval criteria for just-in-time network port access: what qualifies a request for time-bound opening of a specific host port or service, and the requirement that it close automatically once the window expires. State the full-tunnel routing requirement enforced on every remote-access client, and the documented safeguards required for the rare, specifically provisioned split-tunneling exception.]`

---

## 11. Traffic Inspection Tuning

*Traces to `NE-2.11.1`, `NE-2.11.4`\*, `NE-3.2.4`, `NE-3.2.5`\*, `NE-3.8.2`\*. \*Flagged — see the front-matter note on the four items whose framework text reads as a log of tuning events rather than a decided standard; included here as-is pending review.*

`[State, for each inline deep-packet-inspection point at IT/OT conduits and boundary points carrying industrial traffic, whether it's set to fail open or fail closed, and note that the decision was made jointly with the process owner. Describe the tuning decisions made to DPI rules based on observed legitimate process behavior — eliminating false positives without widening the sanctioned command scope. For IDPS, state, per rule set, whether a signature match results in an alert or a drop, the path used to promote a rule set from alert to deny mode, and identify any rule set deliberately left in alert-only mode along with the reason. Describe the signature tuning performed to suppress or narrow signatures that fire on known-good application behavior, without giving up detection coverage of the underlying threat class. Describe the tuning decisions and sensitivity settings applied to the passive monitoring platform's anomaly-detection rules and statistical models, measured against the baseline profile developed for the environment.]`

---

## 12. DNS and Email Authentication Architecture

*Traces to `NE-3.3.1`, `NE-3.3.4`, `NE-3.4.3`, `NE-3.5.1`\*, `NE-3.6.3`. \*Flagged — `NE-3.5.1`'s exception path is genuine policy, but it also cites "the record of every exception granted," which is a log; see the front-matter note.*

`[Identify the managed DNS service selected for the program's name resolution, confirm it's provisioned redundantly across availability zones, and state that the externally-reachable authoritative role is kept separate from internal recursive resolution. Describe the secure-DNS deployment standard applied to that resolution path — signature validation on recursive resolvers, encrypted resolver transport wherever supported, and the requirement that hosts be prohibited from bypassing the approved resolver. For enclaves with no path to a public or cloud-managed resolver, describe the custom resolver configuration used instead — redundant local resolvers running internal root hints and conditional forwarders, with no upstream path off the enclave. Describe the exception path used to release a domain the DNS threat-protection feed has blocked as known-malicious, newly-registered, or algorithmically generated. State the DKIM signing, SPF record, and DMARC policy configuration in place for the internal mail domain, and the interim monitor-mode period observed before DMARC enforcement is turned on.]`

---

## 13. Detection and Alert Data Retention

*Traces to `DE-3.2.1`, `DE-3.2.2`, `DE-3.2.4`.*

`[State the hot, cold, and archive tier boundaries set for each detection record class and their basis — the reach of a live investigation without an analyst needing a restore — weighed against the rehydration latency and per-query cost measured for the colder tiers before the boundary was drawn. State the long-term/archive retention period each record class must meet, its basis against the program's investigation window and its AO-approved and regulatory obligations, and the restore-and-read test performed periodically to keep the archive's retrievability claim demonstrable rather than assumed. State that alerts, incident records, detection results, and analyst dispositions are retained on a separate, longer clock than the raw telemetry that produced them, what that period is and why it costs little to extend, and the context — sufficient to stand on its own — that each retained alert record must carry once the telemetry behind it has aged out. Note that incident case records are retained on the terms the Incident Response Plan (IRP) sets, with the longer of the two periods governing wherever they differ.]`

---

## 14. Maintenance

*Traces to `DI-2.4.1`.*

`[State the program's procedures for maintaining IT assets: how maintenance is scheduled and approved, who may perform it and under what supervision, how on-site and off-site repair is handled, how a component leaving the facility has its media sanitized first, and the post-maintenance check that confirms the controls the work touched still function. Maintenance runs through the change workflow in Section 2 rather than beside it, so a maintenance action and a configuration change share one record. The schedule, approvals, and per-action records themselves are kept as operational records under Controlled Maintenance Scheduling, Approval, and Records (`DI-2.4.2`), not reproduced in this plan.]`

---

## Appendix: Reference Data and Configuration Baselines

> The nine items below are reusable, program-wide determinations the same way the fourteen sections above are — but they're tables, rule sets, and allow-lists a system consults or an enforcement point loads, not policy a person reads, so they don't belong in the plan's narrative body. Maintain each as living data (a firewall/WAF rule export, a spreadsheet, a network diagram) and reference it from here rather than transcribing it into prose.

**Firmware Version and Patch-Level Baseline** *(`DI-3.5.3`)* — `[the approved firmware version and patch level for each OT/legacy device model, as the known-good standard drift and compliance monitoring checks actual devices against]`

**Host Firewall Rule Baseline** *(`DI-5.3.3`)* — `[the host-firewall rule set enforced on managed endpoints, servers, and mobile devices under a default-deny inbound posture]`

**Subnet Allocation and Segmentation Plan** *(`NE-1.4.3`)* — `[the subnet and network segment allocation scheme realizing the network topology design, and its segment-to-boundary assignments]`

**Communication Requirements Mapping** *(`NE-1.5.1`)* — `[the workload-to-workload and application-to-application communication matrix each system legitimately requires — the approved-flow baseline the allow/deny rules derive from]`

**Firewall Policies and Filtering Rules** *(`NE-2.4.6`)* — `[the firewall's network and application rule collections permitting only approved source/destination/port/protocol combinations at the hub boundary]`

**WAF Rule Set / Policy Configuration** *(`NE-2.6.2`)* — `[the managed rule sets and application-specific custom rules the WAF enforces]`

**Allowed Data Flow/Protocol Definition (Diode)** *(`NE-2.9.3`)* — `[the specific data types, files, and protocols permitted to traverse each unidirectional gateway in the sanctioned direction]`

**Allowed Function Code/Command Allow-List** *(`NE-2.11.2`)* — `[per protocol and per source, the function codes and commands each communicating party is sanctioned to issue]`

**Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM)** *(`NE-2.12.2`)* — `[each registered port, protocol, and service with its boundary, mission justification, and approving authority]`

---

## Approval

> Per CMP Review and Approval (`DI-6.1.2`).

**Approved By:** `[name, role — the accountable authority]`

**Circulated To:** `[stakeholders across Device and Infrastructure and Network and Environment whose determinations this plan consolidates]`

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
