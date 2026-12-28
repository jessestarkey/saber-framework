# Configuration Management Plan (CMP) — Template

> **How to use this template.** This is a fill-in scaffold for producing a program's Configuration Management Plan under the SABER (`DI-6.1`, in [03-saber-device-and-infrastructure.md](../framework/03-saber-device-and-infrastructure.md)). The CMP is the governing plan-type deliverable that the Device and Infrastructure, Network and Environment, and Detection focus areas share. Replace every `[bracketed]` placeholder, and delete the guidance callouts once a section is populated.
>
> **Why this template isn't organized like the SABER outline.** 74 activities across three focus areas route into the CMP. That is the right unit for tracing NIST control coverage, but the wrong unit for a document a person reads. Instead, this template groups them by subject into **15 thematic sections**, such as provisioning, change management, maintenance, hardening baselines, endpoint controls, network segmentation, DNS, detection-data retention, and logging configuration. Sections 13 and 14 hold Detection's contribution, namely three record-retention determinations (`DE-3.2.1`, `DE-3.2.2`, `DE-3.2.4`) and sixteen logging and detection configuration determinations. The template also moves **9 activities that are reference data, not policy prose** into their own appendix, such as rule sets, allow-lists, subnet tables, and a firmware-version-per-device-model table. `AMP-TEMPLATE.md` uses the same split for its role catalogs. Every section and appendix entry still names the SABER activity IDs it traces to.
>
> **Four items are flagged, not resolved.** `NE-2.11.4`, `NE-3.2.5`, and `NE-3.8.2` are each phrased as "the tuning decisions made when...", which reads like a log of individual tuning events rather than a single decided standard. Four items were pulled from the AMP entirely for that same shape. `NE-3.5.1` is split, since its exception *path* is a genuine policy, but it also cites "the record of every exception granted," which is a log. None of the four is changed here. Instead, each stays in its section below with a note, the same way three debatable AMP items stayed in place rather than being resolved by default. Section 11 and Section 12 carry the flags.
>
> **How this document relates to others:**
> - **The Security Policy Framework (`GV-1.1`).** The two form a disjoint-by-layer pair. `GV-1.1` issues the family-level `CM-1` *policy*, while this plan operationalizes its *procedures*, namely the actual provisioning, change-control, baseline, compliance, and endpoint-protection determinations. Don't restate the Security Policy Framework's policy statement here. Also, don't expect this plan to stand alone, since it is the procedures half of a pairing that needs both halves to satisfy `CM-1` in full.
> - **The Vulnerability and Patch Management Plan (VPMP).** The two stand side by side as Device and Infrastructure's pair of governing plans rather than one folded into the other, because different audiences read them on different cadences. This plan is the standing configuration baseline an engineer builds and audits against. The VPMP, on the other hand, is the remediation clock that an assessor and the operations team measure open findings against. Remediation service levels, risk-based prioritization criteria, and the risk-acceptance workflow for an unpatched flaw belong to the VPMP.
> - **The Security Implementation Plan.** It selects the vendor, product, or tool that enforces this plan, and it is the record of that selection. This plan states each determination, such as what the service restriction policy is, what a host-firewall rule baseline permits, and which hardening framework the program adopted, and names the selected product that carries it out, so its procedures can be followed as written.
> - **The SSP.** Its Device and Infrastructure and Network and Environment focus area outcome narratives point here for configuration specifics, so keep them precise and in one place.
> - **The SCTM.** It holds each control's System-Specific, Hybrid, or Inherited classification (`GV-5.9.1`), so don't repeat that classification here.
> - **Compliance verification.** Unlike the Identity focus area's Account Management Plan, this plan has no compliance-verification outcome of its own, and `DI-6`'s text explains why. Configuration Policy Orchestration's Configuration Monitoring outcomes and Device Compliance already check live configuration against the CMP across the focus area, so a separate verification function would only repeat their work. Therefore, don't add a Compliance Verification Cross-Reference section here on the AMP's pattern. Instead, reference those existing monitoring outcomes where relevant rather than building a parallel structure the framework deliberately left out.
>
> **This document's own NIST Control Mapping:** `CM-1 (partial)` (`DI-6.1`). This plan operationalizes the configuration-management slice of the policy-and-procedures requirement. It pairs disjoint-by-layer with `GV-1.1`'s policy-tier claim of the same control. The AMP/`AC-1`, `KMP`/`SC-1`, `IRP`/`IR-1`, and Media Protection Policy/`MP-1` pairs each hold the same split with their own family. `CM-9 (full)` is the on-point control for this outcome and the framework's only citation of it. It is claimed full rather than partial because no other outcome contributes to the configuration-management-plan obligation. In addition, the Manage pillar's Security Implementation Plan guidance expressly declines `CM-9` and reserves it here. **Declined:** `CM-9(1)`, since its subject is assigning development of the configuration-management process to personnel not directly involved in system development. This outcome does not take on that separation-of-duties arrangement.

---

## Document Control

| Field | Value |
|---|---|
| Program / System Name | `[program name]` |
| CMP Version | `[e.g., 1.0]` |
| Date | `[YYYY-MM-DD]` |
| Prepared By | `[Device and Infrastructure / Network and Environment focus area ISSE, with provisioning, compliance, endpoint-security, and network engineering leads]` |
| Approved By | `[the accountable authority per DI-6.1.2, see Approval, below]` |
| Source SADD Version | `[the SADD version whose Device and Infrastructure and Network and Environment focus area outcomes this plan operationalizes, where the program maintains a SADD]` |
| Classification / Handling | `[marking]` |

### Version History

| Version | Date | Author | Description of Changes |
|---|---|---|---|
| 0.1 | `[date]` | `[name]` | Initial draft |

> Review at least annually, although the triggers that actually drive revision are event-driven, as Periodic Review and Revision below describes. This is a One-Time issuance (`DI-6.1.1`) that CMP Periodic Review and Revision (`DI-6.1.3`) keeps current afterward, not a document rewritten from scratch each cycle.

---

## Purpose and Scope

`[One paragraph: this CMP gives [program name] a single governing document, so that provisioning, baseline enforcement, compliance, endpoint- and network-protection, and detection-data-retention activities share one referenceable source. It consolidates three sets of determinations. First, it covers the secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds from Device and Infrastructure's four capabilities. Second, it covers the network architecture, segmentation, and access-control determinations from the whole of Network and Environment. Third, it covers the record-tiering and retention determinations that Detection's Log Retention Strategy outcome produces.]`

---

## 1. Provisioning and Secure Defaults

*Traces to `DI-2.1.1`, `DI-2.1.2`.*

`[State which infrastructure-as-code modules, hardened base images, and landing-zone guardrails are in use. Confirm that every compute, storage, and platform-service resource they provision comes up with secure configuration settings applied from the start rather than hardened after the fact. Describe the approval workflow in front of deployment, namely who reviews a provisioning request, what they check it against, and how that review is documented. The reviewer checks each request against the secure-by-default baseline and the required resource tags, so nothing reaches the environment without passing that gate.]`

---

## 2. Change Management

*Traces to `DI-2.2.1`, `DI-2.2.2`, `DI-2.2.5`, `NE-1.1.3`.*

`[Describe the standard change workflow, covering how a proposed change to a provisioned asset is submitted, reviewed, and approved or disapproved before implementation. Include the escalation path that sends higher-impact or contested changes to the Configuration Control Board. State the impact-analysis criteria used to size up a change's potential security impact, such as which components it touches, how far its blast radius extends, and which existing controls it affects. Confirm that the approval decision rests on that assessed risk rather than on the change alone. State that every proposed change enters the program's Security Impact Analysis (`GV-5.11`) intake before approval. A change the analysis judges significant goes to the SCA and AO before it is implemented, while the analysis itself is recorded per change on `SIA-RECORD-TEMPLATE.md`, not here. Cover the emergency path separately, namely what qualifies as urgent enough to bypass standard approval, the justification documented at implementation, and the retrospective review required afterward. Finally, state that changes to network resource configuration go through the same kind of documented review, testing in a lab or emulated environment where one exists, and approval before being applied, whichever workflow handles them.]`

---

## 3. Decommissioning and End-of-Life

*Traces to `DI-2.3.1`, `DI-2.3.2`, `DI-2.3.3`.*

`[Describe the procedure for securely retiring a resource, including how storage is sanitized or wiped, how the resource is deallocated, and how its identities, keys, and network access are reclaimed. Also describe how each retirement is tracked, documented, and verified as complete. Define what counts as an orphaned resource, meaning one that is stale, unattributed, or idle beyond a set threshold. Then give the disposition path once one is found, which is either reconciling it with an owner or decommissioning it outright. Some components may remain in service past their vendor's end-of-life or end-of-support date. For each one, state the justification required, the compensating controls that offset the loss of vendor support, and the authority that must approve the exception.]`

---

## 4. Hardening Baselines and Frameworks

*Traces to `DI-3.1.2`, `DI-3.5.1`, `DI-3.5.2`, `NE-1.2.1`, `NE-1.2.3`.*

`[Identify the configuration-hardening frameworks the program's baselines are built from, such as CIS Benchmarks and DISA STIGs. Describe how they have been tailored, since every concrete baseline in the program traces back to this source. For OT/ICS devices that can be configured directly, state that the vendor's own published, device- and model-specific hardening guide is the authoritative baseline in place of generic CIS/STIG content. For legacy or OT devices that cannot be hardened at all, describe the compensating-control baseline used instead, such as network-layer isolation, gateway-based protection, and passive monitoring. Define the hardening baseline for each class of network device, derived from the same benchmark and STIG content, along with any approved deviations. For each network segment, state whether IPv6 is enabled or disabled. Wherever it is enabled, confirm that filtering, logging, and first-hop protections cover IPv6 at the same level as IPv4. List any approved deviations from the adopted frameworks, with the approver and reason.]`

---

## 5. Device Compliance

*Traces to `DI-4.1.1`, `DI-4.1.3`, `DI-4.1.5`.*

`[Start from the default position that personally-owned devices may not connect to program systems. Then state whether an AO-approved exception exists, which systems and data it covers, and the conditions attached to it. Define the compliance policy the UEM platform evaluates every managed device against, such as disk encryption status, passcode and screen-lock complexity, minimum OS and patch level, jailbreak or root status, and required security agents. Describe what happens when a device fails that check. This covers the remediation actions that bring it back into compliance and the enforcement thresholds that decide when a non-compliant device is quarantined or blocked through conditional access.]`

---

## 6. Service Restriction and Least Functionality

*Traces to `DI-4.2.1`, `DI-4.2.2`, `DI-4.3.2`.*

`[Define the service restriction policy itself as the program's authoritative least-functionality standard. It sets the permitted network-facing and OS-level services, ports, and protocols, along with those explicitly prohibited as nonsecure. State which asset classes and environments the policy applies to, and the enforcement points that carry it out, such as host-based firewalls, service managers, and platform service controls. Describe how an out-of-policy service gets flagged, the severity thresholds that decide how seriously it's treated, and the automated alert and response workflow it triggers.]`

---

## 7. Endpoint Security Controls

*Traces to `DI-5.1.2`, `DI-5.1.3`, `DI-5.1.5`, `DI-5.4.6`, `DI-5.5.2`, `DI-5.5.4`.*

`[Define device control policy, namely which classes of removable media and peripherals are permitted, such as USB mass storage, Bluetooth, and other portable I/O. Include the exception process for approving a device outside that list. Define application control policy as deny-by-default and permit-by-exception on managed endpoints, along with the exception process for adding a new executable, script, or installer. List the browser and development tool extensions managed endpoints may install, and the process for approving a new one. Describe the EDR sensor's block-mode configuration. This covers the scope of its automatic enforcement, which categories of detected malicious process it kills, quarantines, or blocks without waiting for an analyst, and what's excluded. Describe the XDR/EDR platform's automated investigation and response boundaries, namely which alerts it triages and gathers context on by itself, and which remediation actions it may take automatically versus only recommend. Finally, describe device isolation behavior, including what a network-isolated host may still do and the conditions it must meet before it's released back onto the network.]`

---

## 8. Network Architecture and Segmentation

*Traces to `NE-1.1.2`, `NE-1.6.1`, `NE-2.4.1`, `NE-2.9.1`.*

`[Describe the approved firewall ruleset and routing configuration baseline that network devices are held to, and how enforcement and drift detection against that standard work. Describe the zone and conduit model used for OT and legacy assets. This covers how they're grouped into criticality-based security zones, and which conduits carry the authorized communication paths between zones. Describe the hub-and-spoke cloud network topology in use, where a central hub hosts shared firewall and security services and each workload spoke connects only through that hub. Identify each point on the IT/OT boundary where telemetry must leave the control environment with no path back in. For each one, name the unidirectional gateway placed there and the data direction it enforces.]`

---

## 9. Network Access Control

*Traces to `NE-1.7.2`, `NE-1.8.1`.*

`[Define the device compliance and posture policy that NAC checks alongside authentication before it makes an admission decision, such as patch level, endpoint-protection state, and configuration criteria. Define every type of wireless access the program permits and the configuration and connection requirements attached to each. Also state that embedded radios must be disabled on any component not authorized for wireless, and name the users authorized to configure wireless networking.]`

---

## 10. Boundary and API Protection

*Traces to `NE-2.6.7`, `NE-2.7.2`, `NE-2.7.7`.*

`[Describe how each exposed API's schema is loaded as its protection policy. That policy rejects any request outside the schema, restricts access to registered clients, and covers abuse patterns such as broken object-level authorization and mass assignment. Define the eligibility and approval criteria for just-in-time network port access, namely what qualifies a request for time-bound opening of a specific host port or service. Also state that the opening must close automatically once the window expires. State the full-tunnel routing requirement enforced on every remote-access client, and the documented safeguards required for the rare, specifically provisioned split-tunneling exception.]`

---

## 11. Traffic Inspection Tuning

*Traces to `NE-2.11.1`, `NE-2.11.4`\*, `NE-3.2.4`, `NE-3.2.5`\*, `NE-3.8.2`\*. \*Flagged. The front-matter note explains why these three read as a log of tuning events rather than a decided standard, and they are included here as-is pending review.*

`[For each inline deep-packet-inspection point at IT/OT conduits and at boundary points carrying industrial traffic, state whether it fails open or fails closed. Note that the decision was made jointly with the process owner. Describe the tuning decisions made to DPI rules based on observed legitimate process behavior, which eliminate false positives without widening the sanctioned command scope. For IDPS, state per rule set whether a signature match results in an alert or a drop, and the path used to promote a rule set from alert to deny mode. Identify any rule set deliberately left in alert-only mode, along with the reason. Describe the signature tuning performed to suppress or narrow signatures that fire on known-good application behavior, without giving up detection coverage of the underlying threat class. Finally, describe the tuning decisions and sensitivity settings applied to the passive monitoring platform's anomaly-detection rules and statistical models, measured against the baseline profile developed for the environment.]`

---

## 12. DNS and Email Authentication Architecture

*Traces to `NE-3.3.1`, `NE-3.3.4`, `NE-3.4.3`, `NE-3.5.1`\*, `NE-3.6.3`. \*Flagged, since `NE-3.5.1`'s exception path is genuine policy but also cites "the record of every exception granted," which is a log. See the front-matter note.*

`[Identify the managed DNS service selected for the program's name resolution, and confirm it is provisioned redundantly across availability zones. State that the externally-reachable authoritative role is kept separate from internal recursive resolution. Describe the secure-DNS deployment standard applied to that resolution path. It covers signature validation on recursive resolvers, encrypted resolver transport wherever supported, and a prohibition on hosts bypassing the approved resolver. Some enclaves have no path to a public or cloud-managed resolver. For those, describe the custom resolver configuration used instead, namely redundant local resolvers running internal root hints and conditional forwarders, with no upstream path off the enclave. Describe the exception path used to release a domain that the DNS threat-protection feed has blocked as known-malicious, newly-registered, or algorithmically generated. State the DKIM signing, SPF record, and DMARC policy configuration for the internal mail domain, and the interim monitor-mode period observed before DMARC enforcement is turned on.]`

---

## 13. Detection and Alert Data Retention

*Traces to `DE-3.2.1`, `DE-3.2.2`, `DE-3.2.4`.*

`[State the hot, cold, and archive tier boundaries set for each detection record class, along with their basis. That basis is the reach of a live investigation without an analyst needing a restore, weighed against the rehydration latency and per-query cost measured for the colder tiers before the boundary was drawn. State the long-term/archive retention period each record class must meet and its basis, set against the program's investigation window and its AO-approved and regulatory obligations. Also give the restore-and-read test performed periodically, which keeps the archive's retrievability claim demonstrable rather than assumed. State that alerts, incident records, detection results, and analyst dispositions are kept on a separate, longer clock than the raw telemetry that produced them. Give that period and why it costs little to extend. Then name the context each retained alert record must carry so it can stand on its own once the telemetry behind it has aged out. Note that incident case records are retained on the terms the Incident Response Plan (IRP) sets, and the longer of the two periods governs wherever they differ.]`

---

## 14. Logging and Detection Configuration

*Traces to `DE-1.1.4`, `DE-1.3.5`, `DE-1.6.2`, `DE-2.1.4`, `DE-2.1.5`, `DE-2.2.1`, `DE-2.2.3`, `DE-2.2.5`, `DE-2.2.6`, `DE-2.5.2`, `DE-2.6.1`, `DE-2.7.1`, `DE-2.8.1`, `DE-3.3.2`, `DE-3.3.3`, `DE-3.4.5`.*

`[State the logging scope decided for each source class. Name the data stores whose data-plane and database audit streams are enabled, and the classification basis that selected them. List any service or identity change class that emits no audit record, with its compensating record. State the Windows script-block logging scope, the bound on web request payload capture, the network flow sampling decisions, and any OT protocol that cannot be decoded. State the identity audit retention period and its basis. Give the detection tuning rules: alert suppressions with their reason and expiry, indicator confidence tiers and aging rules, and the behavioral alerting thresholds, signal weights, and escalation tiers. Then state the logging platform's integrity decisions. Name the administrative role separated from system administration and its break-glass exception, whether a full log overwrites or halts, and the clock drift tolerance correlation depends on, with its basis.]`

---

## 15. Maintenance

*Traces to `DI-2.4.1`.*

`[State the program's procedures for maintaining IT assets. Cover how maintenance is scheduled and approved, who may perform it and under what supervision, and how on-site and off-site repair is handled. Also cover how a component leaving the facility has its media sanitized first, and the post-maintenance check that confirms the controls the work touched still function. Maintenance runs through the change workflow in Section 2 rather than beside it, so a maintenance action and a configuration change share one record. The schedule, approvals, and per-action records themselves are kept as operational records under Controlled Maintenance Scheduling, Approval, and Records (`DI-2.4.2`), not reproduced in this plan.]`

---

## Appendix: Reference Data and Configuration Baselines

> The nine items below are reusable, program-wide determinations, just like the fifteen sections above. However, they are tables, rule sets, and allow-lists that a system consults or an enforcement point loads, not policy a person reads, so they do not belong in the plan's narrative body. Maintain each as living data, such as a firewall or WAF rule export, a spreadsheet, or a network diagram, and reference it from here rather than transcribing it into prose.

**Firmware Version and Patch-Level Baseline** *(`DI-3.5.3`)*: `[the approved firmware version and patch level for each OT/legacy device model, as the known-good standard drift and compliance monitoring checks actual devices against]`

**Host Firewall Rule Baseline** *(`DI-5.3.3`)*: `[the host-firewall rule set enforced on managed endpoints, servers, and mobile devices under a default-deny inbound posture]`

**Subnet Allocation and Segmentation Plan** *(`NE-1.4.3`)*: `[the subnet and network segment allocation scheme realizing the network topology design, and its segment-to-boundary assignments]`

**Communication Requirements Mapping** *(`NE-1.5.1`)*: `[the workload-to-workload and application-to-application communication matrix each system legitimately requires, which is the approved-flow baseline the allow/deny rules derive from]`

**Firewall Policies and Filtering Rules** *(`NE-2.4.6`)*: `[the firewall's network and application rule collections permitting only approved source/destination/port/protocol combinations at the hub boundary]`

**WAF Rule Set / Policy Configuration** *(`NE-2.6.2`)*: `[the managed rule sets and application-specific custom rules the WAF enforces]`

**Allowed Data Flow/Protocol Definition (Diode)** *(`NE-2.9.3`)*: `[the specific data types, files, and protocols permitted to traverse each unidirectional gateway in the sanctioned direction]`

**Allowed Function Code/Command Allow-List** *(`NE-2.11.2`)*: `[per protocol and per source, the function codes and commands each communicating party is sanctioned to issue]`

**Approved PPS Baseline / Ports, Protocols, and Services Matrix (PPSM)** *(`NE-2.12.2`)*: `[each registered port, protocol, and service with its boundary, mission justification, and approving authority]`

---

## Approval

> Per CMP Review and Approval (`DI-6.1.2`).

**Approved By:** `[name and role of the accountable authority]`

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
- A product substitution recorded in the Security Implementation Plan, for any product this document names
