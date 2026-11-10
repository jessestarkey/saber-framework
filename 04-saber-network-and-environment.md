# NE: Network and Environment

Network and Environment controls the flow of data across system boundaries and limits how far a compromise can spread once it occurs. The domain provides the segmentation and boundary enforcement that keeps an endpoint or identity failure from moving laterally through the environment. Its scope covers three areas, namely network management and segmentation, network boundary security, and network visibility. First, segmentation work ranges from centralized policy enforcement, network device hardening, and the retirement of insecure legacy protocols to macro and micro segmentation, IT and OT zone and conduit models, and network access control, so that both conventional and cyber-physical segments are governed. Second, boundary security assembles private connectivity, firewalls, DDoS protection, web application firewalls, secure remote access, unidirectional gateways, cross domain solutions, and the ports, protocols, and services matrix into a layered perimeter. Third, network visibility centralizes the collection and analysis of network telemetry and the posture view built on it. It also adds intrusion detection and prevention, trusted, private, and threat-protected DNS, native email messaging for programs that host it in-boundary, an outside-in view of the program's internet-facing exposure, and passive monitoring for OT segments. Together, these give the Operate pillar the telemetry it depends on.

## NE-1: Network Management and Segmentation

Network Management and Segmentation establishes how the network is centrally governed and how it is divided, so that a compromise in one segment cannot freely reach another. It spans four complementary concerns. First, it standardizes the configuration of the network infrastructure itself through policy enforcement, an approved firewall and routing baseline, change governance, and drift detection. Second, it hardens the devices carrying that configuration to a documented settings baseline of their own. Third, it discovers and retires the cleartext and cryptographically obsolete protocols still running on that infrastructure. Fourth, it segments the network into progressively finer boundaries, from macro-level subnet design through workload-level micro-segmentation to the zone-and-conduit model IEC 62443 prescribes for IT and OT boundaries, along with the device-level admission control that decides what may join a segment at all. In short, where Device and Infrastructure's Baseline Configuration Standards and Configuration Policy Orchestration set and monitor secure defaults for compute, storage, and platform-service assets, this capability applies the same discipline to the network infrastructure and topology those assets sit behind.

### NE-1.1: Network Centralization and Standardization

**Description:** Network Centralization and Standardization brings the program's network infrastructure, namely its routers, switches, and firewalls along with their configuration, under a single, centrally governed standard. Firewall rules and routing policy are then defined once, applied from one control point, and continuously checked for drift rather than hand-maintained device by device. Stand up the central policy-enforcement platform, define the approved firewall and routing baseline, route every change to network resource configuration through documented review, and detect and alert on drift away from that baseline. This is the network-infrastructure counterpart to the baseline definition and drift monitoring that Device and Infrastructure's Baseline Configuration Standards and Configuration Policy Orchestration perform for compute, storage, and platform-service assets, compressed into one outcome rather than split across separate baseline and monitoring capabilities.

**NIST Control Mapping:**

- **CM-2 (partial):** an independent slice scoped to network infrastructure. Firewall Standardization and Routing Management documents the approved firewall ruleset and routing baseline that network devices must conform to, while Centralized Policy Enforcement applies and maintains that baseline centrally rather than device by device. Together, the two establish and maintain the baseline configuration for the network-infrastructure asset class. The claim belongs to no joint-tracking group, and it is distinct from the several CM-2 claims Baseline Configuration Standards makes for the compute, storage, and platform-service asset classes, none of which claim network infrastructure.
- **CM-3 (partial):** carried by Network Resource Configuration Governance, which governs and approves changes to network resource configuration. It is scoped to network resources and deliberately distinct from Asset Lifecycle Change Control's CM-3 (partial) claim, which the framework scopes to compute, storage, and platform-service assets. As a result, the two occupy disjoint asset scopes rather than competing for the same obligation. Both defer the control's coordination and standing-oversight clause to the Manage pillar's Configuration Control Board rather than each chartering a review body of their own.
- **CM-6(1) (partial):** carried by Firewall/Routing Configuration Drift Detection and Alerting, which covers the verify dimension. It is cited at the enhancement level because automatically scanning live firewall and routing configuration against the documented baseline and alerting on divergence is precisely the automated verification the enhancement names. This is an independent, network-infrastructure-scoped claim, separate from the four-way compute/storage/platform-service joint claim and from Device Compliance's end-user-device claim, none of which cover network infrastructure.
- **Declined:** no SI-4-family claim is made here. This outcome is scoped to the configuration management of the network infrastructure. The central platform that collects and analyzes network telemetry, and the posture dashboard where this outcome's detected drift is surfaced, are held by Network Visibility's Network Telemetry and Security Posture Visualization.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every activity here applies across the conventional network estate, since the central enforcement platform, the approved baseline, the change-governance process, and the drift check each have a cloud equivalent as well as a physical one.
- **Cyber-Physical System (OT/ICS):** excluded. Governance of OT network segments is handled by IT/OT Zone and Conduit Segmentation and the passive OT monitoring later in the Network and Environment domain rather than by this conventional-network-infrastructure outcome.

**Affected Components:**

- **Routing/Switching Fabric:** the routers and switches whose routing baseline is defined, centrally applied, and checked for drift by this outcome's activities.
- **Network Firewall:** the firewalls whose approved ruleset is documented, enforced from the central control point, and measured against that baseline by the same activities.

**Security Impact:** Moderate, since each firewall and router still enforces its own rules without central management, and what this outcome adds is consistency, drift detection, and change governance across them.

#### NE-1.1.1: Centralized Policy Enforcement

**Description:** Stand up and operate the central control point that applies firewall, routing, and segmentation policy uniformly across the network estate from a single management plane rather than through per-device configuration.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the central apply-and-maintain dimension of the outcome's CM-2 (partial) mapping for network infrastructure. It enforces the approved baseline that Firewall Standardization and Routing Management defines, so the two together establish and maintain the network-infrastructure baseline configuration.

It is the standing enforcement platform itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate. Instead, Firewall/Routing Configuration Drift Detection and Alerting carries the automated verification of what it enforces.

#### NE-1.1.2: Firewall Standardization and Routing Management

**Description:** Define the approved firewall ruleset and routing configuration baseline that network devices must conform to as the network-infrastructure standard the enforcement and drift-detection layers measure against, and document the baseline in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the define-and-document dimension of the outcome's CM-2 (partial) mapping. It produces the approved firewall and routing baseline that Centralized Policy Enforcement applies and that Firewall/Routing Configuration Drift Detection and Alerting verifies against.

It is Documentation rather than Technical because its entire output is the recorded standard itself, while the enforcement and verification of that standard belong to its two sibling activities. This follows the same typing that PPS Baseline Documentation and Approval (Ports, Protocols, and Services Matrix (PPSM)) carries.

It is event-driven because the standard is revised when the approved firewall or routing configuration changes rather than on a fixed cadence.

#### NE-1.1.3: Network Resource Configuration Governance

**Description:** Establish the governance process that routes every change to network resource configuration through documented review and approval before it is applied, and document the process in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3 (partial) claim, scoped to network resource configuration. It is distinct from Asset Lifecycle Change Control's CM-3 (partial) claim on compute, storage, and platform-service assets, so the two govern disjoint asset scopes. Both defer the coordination and standing-oversight clause to the Manage pillar's Configuration Control Board.

It is event-driven because approvals are exercised per change request, and it documents its process in the CMP rather than deriving a separate network plan. It is also the change-control gate through which a network device's firmware or software patch is applied. Vulnerability and Patch Management (Configuration Policy Orchestration) relies on it for the correct dimension of its SI-2 (partial) claim on the network-infrastructure asset class. However, this activity does not itself track remediation SLAs or patch-compliance status, which remain that outcome's.

#### NE-1.1.4: Firewall/Routing Configuration Drift Detection and Alerting

**Description:** Continuously scan live firewall and routing configuration against the documented approved baseline and raise an alert whenever a network device's configuration has drifted from that baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping lands for network infrastructure. It is tagged Automate because tool-driven configuration scanning evaluates live firewall and routing configuration against its baseline automatically, which replaces manual device-by-device inspection. The drift it detects is surfaced on the Network Security Posture Dashboard that Network Visibility's Network Telemetry and Security Posture Visualization holds. Its check runs against the baseline Firewall Standardization and Routing Management maintains rather than one it derives itself, mirroring Configuration Policy Orchestration's Compute Baseline Drift Detection and Alerting for the network-infrastructure asset class.

### NE-1.2: Network Infrastructure Device Hardening

**Description:** Network Infrastructure Device Hardening fixes the security settings of the routers, switches, wireless controllers, and load balancers themselves, which sit underneath whatever firewall rules and routing policy those devices happen to carry. Derive a hardening baseline for each device class from the benchmark and STIG content the program has already adopted, and apply it to the management plane and to the device's own protocol behavior. Additionally, record an explicit disposition for IPv6 and dual-stack operation so that an address family is either governed or switched off rather than left running unattended. This is the network-infrastructure counterpart to the per-asset-class hardened baselines Device and Infrastructure's Baseline Configuration Standards produces for compute, storage, and platform-service assets.

**NIST Control Mapping:**

- **CM-6 (partial):** claimed at the base for the configuration settings of the network device itself. Network Device Hardening Baseline Definition establishes and documents the most restrictive settings each device class can carry consistent with operational need, and Device Management Plane Hardening and IPv6 and Dual-Stack Disposition implement them. That is the base control's establish-document-implement obligation applied to an asset class no other CM-6 claimant reaches. It is an independent claim split by subject in exactly the way the framework's existing CM-6 claims are split. Its peers are Secure Compute Baselines' Baseboard Management Controller (BMC) Hardening for server management controllers, Identity Platform Threat Detection and Hardening for the identity platform's tenant settings, and Directory and Tier 0 Infrastructure Hardening for directory, certificate-authority, and synchronization servers. It is also deliberately disjoint from the two configuration-management claims the sibling Network Centralization and Standardization outcome holds for this same asset class. That outcome's CM-2 (partial) covers the approved firewall ruleset and routing baseline, namely the traffic policy a device carries, while this outcome covers how the device itself is configured and administered. Its CM-6(1) (partial) covers the automated verification of live configuration against baseline, which is the mechanism that checks this outcome's settings rather than a second claim opened here. The base is cited rather than CM-6(1) for the same reason Baseboard Management Controller (BMC) Hardening cites it. A switch or router is characteristically configured through its own management interface or a vendor template rather than through the automated apply-manage-verify pipeline the enhancement describes. Where a program does drive these settings through that pipeline, the verification dimension is already claimed next door.
- **Declined:** CM-7 is not claimed. Disabling the nonsecure management protocols these devices ship with is the disable-or-remove disposition Insecure Services and Protocols holds under CM-7(1), and what may cross a boundary is the sibling capability's Ports, Protocols, and Services Matrix (PPSM) claim under CM-7(3). Thus, this outcome states the setting and defers the least-functionality obligation to both.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every activity here applies wherever the program operates its own network devices, cloud virtual appliances included.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy device hardening is established by Secure OT/Legacy Device Baselines under its own vendor-hardening approach.

**Affected Components:**

- **Routing/Switching Fabric:** the routers and switches whose per-class hardening baseline is derived here and whose management plane, routing-adjacency authentication, and address-family disposition are set against it.
- **Wireless/RF Infrastructure:** the wireless controllers carried in the same per-device-class baseline and administered through the same hardened management plane.
- **Load Balancer/Reverse Proxy/API Gateway:** the load balancers covered by that same baseline, whose administrative interfaces and protocol behavior this outcome hardens alongside the rest of the network device estate.

**Security Impact:** High

#### NE-1.2.1: Network Device Hardening Baseline Definition

**Description:** Derive a documented hardening baseline for each network device class from the benchmark and STIG content Device and Infrastructure's Configuration Frameworks activity already adopts, and record each baseline together with its approved deviations in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the establish-and-document dimension of the outcome's CM-6 (partial) mapping, and it produces the per-device-class settings standard the two implementation activities apply.

It consumes the hardening-framework selection that Configuration Frameworks (Secure Configurations, Device and Infrastructure) already made rather than choosing benchmark sources of its own. It then extends that selection to the router, switch, wireless controller, and load balancer classes that the outcome's compute, storage, and platform-service baselines do not cover.

It is Documentation rather than Technical because its output is the recorded settings standard, and it is event-driven because baselines are reissued as vendor benchmark and STIG releases land rather than on a fixed cadence.

#### NE-1.2.2: Device Management Plane Hardening

**Description:** Apply the hardened baseline to each device's management plane by binding administrative authentication to the program's central authentication service, restricting management reachability to the out-of-band network and its authorized source addresses, enforcing SNMPv3 and encrypted administrative transport, authenticating interior routing-protocol adjacencies, and setting idle-session timeouts.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the implement dimension of the outcome's CM-6 (partial) mapping for the settings that decide who can administer a network device and over what path. The reachability restriction it enforces is written against the isolated management network that Out-of-Band Management Network Isolation (Network Macro Segmentation) provides, so the two are built together rather than independently. Interior routing-protocol adjacency authentication is treated here as a device setting rather than as a control of its own, since the external and hybrid routing control plane is the sibling capability's Routing Protocol and Control Plane Protection claim under SC-7(4). IA-3 is not reopened for it. That control is held jointly by Network Access Control (NAC/802.1X) and the Identity domain's OT/Legacy Device Identity Controls, and it covers admitting a device to the network rather than the adjacency two infrastructure devices form once both are already on it.

It is the standing device configuration itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-1.2.3: IPv6 and Dual-Stack Disposition

**Description:** Decide for each network segment whether IPv6 is enabled or disabled, switch the address family off wherever the mission does not require it, extend the program's filtering, logging, and first-hop protections to IPv6 at parity with IPv4 wherever it is enabled, and record the disposition in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the implement dimension of the outcome's CM-6 (partial) mapping for the address-family setting. It exists as its own activity because the failure mode is silence rather than misconfiguration. Most network devices and host operating systems enable IPv6 by default, so a program that has only ever written IPv4 rules is commonly running a second, unfiltered and unlogged address family alongside the one it governs. Parity where IPv6 is enabled means the router-advertisement and DHCPv6 first-hop protections, the segmentation and boundary rules, and the flow logging all reach it. It also means the transition and tunneling mechanisms that would carry IPv6 inside IPv4 across a boundary are blocked unless explicitly registered in the PPSM baseline.

It is event-driven because the disposition is revisited as segments are added and as mission requirements introduce IPv6 rather than on a fixed cadence.

### NE-1.3: Insecure Services and Protocols

**Description:** Insecure Services and Protocols targets the cleartext and cryptographically obsolete protocols still carrying traffic on the program's network, such as Telnet, FTP, SMBv1, unencrypted LDAP, SNMPv1 and v2c, and deprecated SSL and TLS versions, each of which hands credentials or data to anyone positioned on the path. Find where each one is still in use and retire it in favor of its secure equivalent wherever the system at either end can be moved. Where a legacy system genuinely cannot be migrated, constrain the surviving protocol with compensating controls and register it as a bounded exception. As the retirement arm of the capability, its discovery exists to remove a weakness from the network rather than to watch for an adversary using one.

**NIST Control Mapping:**

- **CM-7(1) (partial):** the enhancement obliges an organization to review the system to identify unnecessary and nonsecure functions, ports, protocols, software, and services and then to disable or remove them. This outcome is that obligation applied to the nonsecure half at protocol scope, since Insecure Protocol Discovery performs the review from the network side and Insecure Services and Protocols Disabling performs the disable-or-remove disposition. It is cited at the enhancement rather than the CM-7 base for the same reason the Device and Infrastructure claim is, because the identify-and-disable-what-is-nonsecure language matches this work far more precisely than the base's general least-functionality intent. This is a second independent claimant alongside Configuration Policy Orchestration's Unapproved Service Usage Monitoring and Alerting, and the two are disjoint in both scope and dimension. That outcome enumerates running services on agentable hosts against the permitted-service policy and explicitly leaves the terminal disable-or-remove disposition to the workflows it feeds. This outcome, on the other hand, observes protocols on the wire, reaching network devices, appliances, and OT and legacy equipment no host agent can enumerate, and it owns the retirement of the protocol itself. Neither claim reopens the other, following the independent-claim pattern this domain uses for its shared SC-7 and AC-4 bases. A third surface, the undeclared application route no schema ever declared, carries the enhancement's remaining two claimants. The Application domain's Runtime API Inventory and Governance identifies that route and reaches its retire-or-govern determination, while the sibling Network Boundary Security capability's Web Application Firewall refuses traffic to it at the gateway through API Gateway Runtime Policy Enforcement. Those two are one obligation split by function rather than a further split by surface. All four claims are tracked together before the enhancement can be treated as satisfied.
- **Declined:** the CM-7 base is not reopened. The Device and Infrastructure domain holds it at three disjoint scopes for which services may run on a live asset, namely Secure Compute Baselines, Secure Platform Services and Application Baselines, and Policy Service Restrictions. Network Boundary Security's Secure Remote Access holds it at a fourth for the time-bound just-in-time opening of a specific host port. Additionally, Policy Service Restrictions' service restriction policy already names the prohibited and nonsecure protocol set, so this outcome enforces that policy on the network rather than re-deriving it. SI-4(22), held by Ports, Protocols, and Services Matrix (PPSM), is not reopened either. That claim detects services reachable at a boundary that were never authorized, whereas this outcome's discovery finds protocols that are insecure whether or not they are registered. For example, an approved, correctly-registered FTP entry is in scope here and out of scope there. SC-8 is not claimed, because encrypting a surviving legacy flow is the transmission-protection obligation the Data domain's encryption and cryptographic management outcomes carry. Compensating Controls Implementation applies those controls together with the Network and Environment domain's own segmentation rather than re-claiming either, which is the same inheritance convention Device and Infrastructure's Unpatchable/Legacy Asset Compensating Controls uses for its network-facing activities. The residual-risk record for a retained protocol runs through that capability's existing exception and risk-acceptance workflow rather than a new RA-7 claim here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** obsolete protocols surface in every environment a program runs, so discovery, retirement, and compensating controls all apply across the full conventional estate.
- **Cyber-Physical System (OT/ICS):** included because OT and legacy equipment is where these protocols concentrate most. Insecure Services and Protocols Disabling is the one activity whose applicability is narrower than this footprint, since much industrial equipment offers no secure alternative and no way to turn the insecure protocol off. That gap is precisely why Compensating Controls Implementation exists. That exception is noted in the activity's own guidance per the Deployment Type union rule.

**Affected Components:**

- **Network Infrastructure:** the switches, routers, and appliances whose insecure management and transport protocols Insecure Protocol Discovery observes on the wire and whose configuration is where those protocols are turned off, a scope spanning the category broadly rather than concentrating in one sub-value.
- **Compute:** the servers and services still answering on unencrypted LDAP, SMBv1, or a deprecated TLS version, whose configuration carries the disable disposition once traffic has moved to the secure replacement.
- **Device/Workstation:** the workstations and end-user devices that originate or answer these same protocols and are retired off them on the same finding-by-finding basis.
- **OT/ICS Device:** the industrial and legacy equipment where cleartext protocols concentrate, and where a flow that cannot be retired is constrained instead by Compensating Controls Implementation.
- **Application/API:** the application-layer services whose transport falls back to a deprecated SSL or TLS version and must be moved onto the secure equivalent.

**Security Impact:** Moderate, since segmentation limits who can sit on the path of a cleartext protocol, and encryption of data in transit owned elsewhere covers the most sensitive flows.

#### NE-1.3.1: Insecure Protocol Discovery

**Description:** Locate every place a cleartext or cryptographically obsolete protocol is still in use by analyzing the program's network telemetry and running targeted scans across the estate, and record each finding with its endpoints, its owning system, and the secure protocol that should replace it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-identify dimension of the outcome's CM-7(1) (partial) mapping. It deliberately works from the network rather than from the host, so a switch, printer, appliance, or OT device that no service-enumeration agent can reach is still caught by the protocol it speaks.

It draws on the Centralized Network Telemetry and Analytics Platform that Network Visibility's Network Telemetry and Security Posture Visualization established rather than standing up a new collection capability, so it adds no independent SI-4 citation. It is tagged Automate because tool-driven telemetry analysis and scanning replace system-by-system manual inspection. Where a scan would touch OT segments, it is run passively against observed traffic rather than by active probing, consistent with every OT observation path in the framework.

#### NE-1.3.2: Insecure Services and Protocols Disabling

**Description:** Turn off each discovered insecure service and protocol in the host, service, and network-device configuration once its traffic has been moved onto the secure replacement, and confirm by re-scan that the protocol no longer answers anywhere it was found.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the disable-or-remove dimension of the outcome's CM-7(1) (partial) mapping, which is the terminal disposition the Endpoint-scoped CM-7(1) claim explicitly defers rather than closes. Its applicability is narrower than the outcome's Deployment Type. On much OT and legacy equipment, the insecure protocol is the only one the device speaks and cannot be turned off at all, so those cases pass to Compensating Controls Implementation instead of being forced.

It is not tagged Automate because moving a system onto a secure replacement is engineering work coordinated with the system owner rather than a tool-driven gate. It is event-driven because retirements proceed per finding as owners are engaged rather than on a fixed cadence.

#### NE-1.3.3: Compensating Controls Implementation

**Description:** Constrain each insecure protocol that a legacy system cannot be moved off to a dedicated segment and its named peers, carry it inside an encrypted tunnel wherever the endpoints permit one, raise monitoring on it, and register the retained protocol as a bounded, approved exception in the PPSM baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation because every control it applies is owned elsewhere and inherited here. Specifically, the segment-and-named-peer restriction is the AC-4 and SC-7(5) enforcement Network Micro Segmentation performs, and the encrypted tunnel discharges the transmission-protection obligation the Data domain's encryption outcomes hold. Additionally, the heightened watch leans on the Operate pillar's detection apparatus, which is the same inheritance pattern Device and Infrastructure's Unpatchable/Legacy Asset Compensating Controls follows for its network-facing activities. This activity is what makes the Cyber-Physical System (OT/ICS) portion of the outcome's Deployment Type meaningful, since industrial equipment frequently offers no secure protocol at all. The exception it produces is registered in the existing PPSM baseline rather than a separate list, so a retained insecure protocol remains visible to the recertification cycle that baseline already runs.

It is not tagged Automate because it is standing, inherited enforcement rather than a pipeline-integrated gate that replaces manual review.

### NE-1.4: Network Macro Segmentation

**Description:** Network Macro Segmentation divides the network into large, topology-level boundaries so that broad classes of systems sit behind their own managed interfaces. As a result, a compromise in one class cannot move laterally into another without crossing an enforced boundary. Design the overall segmented topology, isolate high-risk workload classes into their own boundary, and document the subnet and segment allocation that realizes that design. This is the coarse-grained, architecture-level layer of segmentation that the finer Network Micro Segmentation and IT/OT Zone and Conduit Segmentation outcomes build inside.

**NIST Control Mapping:**

- **SC-7 (partial):** claimed at the base because Network Topology Design and Subnet Allocation and Segmentation Plan establish the program's overall boundary architecture and the subnet or segment allocation that realizes it. That is the general boundary-protection intent the base control describes before any single enhancement's mechanism applies. This is an independent, macro-topology-scoped claim, distinct from the enhancement-level SC-7 claims the sibling Network Micro Segmentation and Network Boundary Security outcomes make.
- **SC-7(13) (partial):** carried by Out-of-Band Management Network Isolation. The enhancement asks that defined security tools, mechanisms, and support components be isolated from other internal system components through physically separate subnetworks with managed interfaces, which is what a dedicated management network is. Here, the console servers, terminal servers, management controllers, and the administrative and monitoring tooling that reaches network and infrastructure devices are the support components, and the separate management subnetwork with its own managed interface is the isolation. It is partial rather than full because the enhancement also reaches a program's defensive-analysis and forensics infrastructure, which lands in this same isolated subnetwork where the program hosts it locally but is otherwise sited by the Operate pillar. No other outcome claims the enhancement, and it is cited rather than widening this outcome's own macro-topology SC-7 base claim, a control already held independently at three disjoint scopes across this domain.
- **SC-7(21) (partial):** claimed for High-Risk Workload Isolation and deliberately placed here rather than in Network Micro Segmentation. SC-7(21)'s discussion describes isolating system components that perform different missions or business functions by separating them into physically or logically distinct networks or subnetworks, which is precisely what isolating a high-risk workload class into its own macro boundary does. Micro-segmentation's component isolation, by contrast, is delivered through flow-rule enforcement and default-deny posture rather than mission-differentiated subnet separation, so it maps more naturally to AC-4 and SC-7(5) there instead. Placing the enhancement solely at the macro level keeps it out of a split joint claim across the two IT segmentation outcomes. It is held independently elsewhere at scopes this claim does not reach. IT/OT Zone and Conduit Segmentation (IEC 62443) records itself as the second independent claimant for the criticality-differentiated isolation of OT security zones. The Data domain's Secrets Vault Network Security Hardening holds a further subject slice for the isolation of the program's key and secrets infrastructure.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every activity here applies across the conventional network estate, since the topology design, subnet allocation, high-risk workload isolation, and management-network separation each have a cloud equivalent as well as a physical one.
- **Cyber-Physical System (OT/ICS):** excluded. OT segmentation is owned by IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **Segmentation Policy:** the macro boundary architecture, the subnet and segment allocation that realizes it, and the management-network separation drawn on top of it are themselves the segmentation policy this sub-value names.
- **Compute:** the high-risk workload classes placed behind their own managed interface, and the console, jump, management, and monitoring hosts moved onto the separate out-of-band management network.

**Security Impact:** High

#### NE-1.4.1: Network Topology Design

**Description:** Design the program's overall segmented network topology, defining the macro-level boundaries and managed interfaces that separate broad system classes, and record it as the architecture the subnet allocation and downstream micro-segmentation build within.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the design dimension of the outcome's SC-7 (partial) mapping. It produces the macro boundary architecture that High-Risk Workload Isolation places workloads into and that Subnet Allocation and Segmentation Plan records. It is the foundation the other two activities build on, and it is event-driven because the topology is revised when the network architecture changes rather than on a fixed cadence.

#### NE-1.4.2: High-Risk Workload Isolation

**Description:** Isolate high-risk workload classes, such as internet-facing services, administrative planes, and sensitive data stores, into their own macro boundary so they cannot be reached from lower-trust segments except through an enforced managed interface.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(21) (partial) mapping. It is cited at the enhancement level because separating a mission-differentiated, high-risk workload class into its own physically or logically distinct subnetwork is exactly the isolation of system components SC-7(21)'s discussion describes, more precisely than SC-7's general boundary intent. It is event-driven because isolation boundaries are applied and revised as high-risk workload classes are identified rather than on a fixed cadence.

#### NE-1.4.3: Subnet Allocation and Segmentation Plan

**Description:** Allocate the subnets and network segments that realize the topology design, and document the allocation scheme and its segment-to-boundary assignments in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the define-and-document dimension of the outcome's SC-7 (partial) mapping, and it records the concrete subnet and segment allocation that realizes Network Topology Design's architecture. Despite the "Plan" in its name, its output is documented in the CMP alongside the network configuration baseline rather than deriving a new acronymed plan-type deliverable.

It is Documentation rather than Technical because the allocation scheme is a recorded assignment that the provisioning and enforcement layers then build to, not an enforcement mechanism of its own. It is event-driven because the allocation is updated when the topology changes.

#### NE-1.4.4: Out-of-Band Management Network Isolation

**Description:** Build a dedicated management network that carries device administration, console, and infrastructure-monitoring traffic on paths physically separate from the production data planes, reachable only through a managed interface with its own authentication and authorization and with no route to any production segment.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(13) (partial) mapping by isolating the management and support components onto a physically separate subnetwork reached through a managed interface. It is worth the cost because an adversary who reaches a production segment gains no path to the control surface of the devices enforcing that segment, which is precisely the path a flat management VLAN hands over. The administrative reachability restrictions of these devices are written against this network, so it is built alongside Device Management Plane Hardening (Network Infrastructure Device Hardening) rather than after it. Secure Remote Access brokers the access that traverses its managed interface rather than a separate path opened here. In a cloud deployment, the equivalent is a dedicated management virtual network holding the administrative jump and tooling tier with no peering to workload spokes. That is why the activity applies across the outcome's full Deployment Type rather than only to physical estates.

It is the standing isolated network itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

### NE-1.5: Network Micro Segmentation

**Description:** Network Micro Segmentation enforces fine-grained, workload- and application-level boundaries inside the macro segments. Each workload may then communicate only with the specific peers its function requires, and with nothing else by default. Map the communication each workload legitimately needs, express it as allow and deny rules applied against workload security groups, and monitor the resulting flow logs to keep the ruleset tight. This is the fine-grained layer that operates within the macro boundaries Network Macro Segmentation establishes.

**NIST Control Mapping:**

- **AC-4 (partial):** Communication Requirements Mapping defines the approved workload-to-workload flows, and Allow and Deny Rules enforce those approved authorizations at workload granularity, which is the flow-control enforcement the base control names. The base is cited rather than an enhancement because AC-4's general intent of enforcing approved information flows describes allow/deny enforcement between workloads more directly than any single AC-4 enhancement's narrower scope.
- **SC-7(5) (partial):** claimed for Allow and Deny Rules because micro-segmentation's defining posture is to deny traffic between workloads by default and permit it only by explicit exception, which is exactly this enhancement's mechanism. It is cited at the enhancement level because the default-deny posture is more specific than SC-7's general boundary-protection intent.
- **Declined:** SC-7(21) is not claimed here. It is owned by Network Macro Segmentation's High-Risk Workload Isolation, where mission-differentiated component classes are separated into distinct subnetworks, which is the pattern SC-7(21)'s discussion describes. Micro-segmentation's component isolation is instead achieved through the AC-4 and SC-7(5) flow enforcement above rather than through a separate claim, keeping the enhancement out of a split joint claim across the two IT segmentation outcomes. CM-6(1) is not reopened by Security Group and Firewall Rule Drift Detection, which verifies the AC-4 approved-flow baseline against the rules actually deployed. It leaves the device-configuration verify dimension with Network Centralization and Standardization's Firewall/Routing Configuration Drift Detection and Alerting. CA-8 is not reached for by Segmentation Enforcement Validation and Exfiltration Testing, since the Application domain's Penetration Testing outcome holds that control full for adversarial, human-led engagements. Workload/Application-Based Security Grouping adds no citation of its own, because it is the grouping construct the allow and deny rules are written against rather than a control obligation. Flow Logs Monitoring and Optimization adds none either. It consumes the Centralized Network Telemetry and Analytics Platform that Network Visibility's Network Telemetry and Security Posture Visualization already established under its SI-4 claim rather than standing up a new monitoring capability.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** flow mapping, rule enforcement, security grouping, flow-log monitoring, rule drift detection, and enforcement testing all apply across the conventional network estate wherever the program's workloads run.
- **Cyber-Physical System (OT/ICS):** excluded. OT segmentation is owned by IT/OT Zone and Conduit Segmentation.

**Affected Components:**

- **Compute:** the workloads whose legitimate peer communication is mapped, whose traffic is permitted or denied at workload granularity, and whose deployed rules are checked against the approved baseline.
- **Segmentation Policy:** the approved-flow baseline, the allow and deny ruleset derived from it, and the security grouping model the rules are written against.
- **Application/API:** the application-to-application communication Communication Requirements Mapping records and the application-tier grouping Workload/Application-Based Security Grouping builds the ruleset around.

**Security Impact:** Moderate, since Network Macro Segmentation already forces lateral movement between workload classes across an enforced boundary, leaving this outcome to close movement inside a segment.

#### NE-1.5.1: Communication Requirements Mapping

**Description:** Map the workload-to-workload and application-to-application communication each system legitimately requires as the approved-flow baseline the allow and deny rules are derived from, and document the baseline in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the define dimension of the outcome's AC-4 (partial) mapping, producing the approved-flow baseline that Allow and Deny Rules enforce. It is Documentation rather than Technical because its output is the recorded statement of which flows are approved, while the enforcement of that statement belongs entirely to its sibling rule activity. It is event-driven because the mapping is revised as applications and their communication dependencies change rather than on a fixed cadence.

#### NE-1.5.2: Allow and Deny Rules

**Description:** Express the approved communication baseline as allow and deny rules applied at workload granularity with a default-deny posture, permitting only the flows the mapping authorized and denying all others.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries both the enforcement dimension of the outcome's AC-4 (partial) mapping and its SC-7(5) (partial) claim. It enforces the approved flows Communication Requirements Mapping defines, which is the AC-4 portion, and it does so from a deny-by-default posture that permits traffic only by explicit exception, which is the SC-7(5) portion. The rules are written against the security groups Workload/Application-Based Security Grouping provides, and enforcement is continuous.

It is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-1.5.3: Workload/Application-Based Security Grouping

**Description:** Group workloads and applications into security groups by role, sensitivity, or application tier so the allow and deny rules can be written against stable group identities rather than individual addresses.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it is the grouping construct the Allow and Deny Rules are applied against rather than a control obligation of its own. It plays the same supporting role Provisioning Approval Workflows plays elsewhere in the framework. It is Level 2 because Allow and Deny Rules meet the mandatory flow-enforcement obligation, while stable security grouping strengthens the manageability of that enforcement. It is event-driven because groups are revised as workloads are added or reclassified.

#### NE-1.5.4: Flow Logs Monitoring and Optimization

**Description:** Monitor the segmentation flow logs to confirm traffic conforms to the allow and deny model and to identify unused or over-permissive rules, feeding rule tightening back into the ruleset.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation because it consumes the Centralized Network Telemetry and Analytics Platform rather than standing up a new monitoring capability. Network Visibility's Network Telemetry and Security Posture Visualization already established that platform under its SI-4 (partial) claim. The flow analysis performed here is a segmentation-specific use of that platform, and its optimization output refines the AC-4 allow and deny ruleset.

It is tagged Automate because tool-driven, continuous flow-log analysis against the segmentation model replaces manual log inspection to surface unused or over-permissive rules. It is Level 2 because Allow and Deny Rules meet the mandatory enforcement obligation, while this monitoring strengthens the tightness of that enforcement.

#### NE-1.5.5: Security Group and Firewall Rule Drift Detection

**Description:** Compare the security group, network security group, and host-level firewall rules deployed across the estate against the approved-flow baseline on a continuous automated cycle, and alert on any rule that permits a flow the baseline does not authorize or that has been widened beyond the peers and ports it was approved for.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it verifies the AC-4 approved-flow baseline Communication Requirements Mapping defines rather than establishing a control of its own. It also deliberately does not open a second CM-6(1) claim. Network Centralization and Standardization's Firewall/Routing Configuration Drift Detection and Alerting holds the device-configuration verify dimension for network infrastructure, measuring a device's live configuration against the approved firewall and routing baseline. This activity, on the other hand, measures a rule set against the segmentation model it was derived from. The distinction is what makes both worth running, since a security group can be perfectly consistent with the device baseline and still permit a flow no one ever approved.

It is likewise distinct from the compute, storage, and platform-service configuration drift Configuration Policy Orchestration monitors, whose subject is the asset's own settings rather than the rules governing what may reach it.

It is tagged Automate because tool-driven comparison of deployed rules against the baseline replaces rule-by-rule manual review across every subscription and segment. It is Level 2 because Allow and Deny Rules meet the mandatory flow-enforcement obligation, while this detection keeps that enforcement from silently eroding.

#### NE-1.5.6: Segmentation Enforcement Validation and Exfiltration Testing

**Description:** Test on a recurring cycle that the segmentation actually enforces as designed by attempting lateral movement between segments that should not reach one another and simulated data egress along paths the boundary should refuse, and drive every boundary that does not hold into remediation.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it validates rather than establishes an obligation of its own. Specifically, it tests that the AC-4 and SC-7(5) enforcement the sibling activities establish, together with the macro boundaries Network Macro Segmentation draws, holds under test. It has the same standing that IT/OT Zone and Conduit Segmentation's Zone Segmentation Enforcement Validation has for the OT estate, and it exists because the IT segments had no equivalent proof.

CA-8 is deliberately not claimed, since that control is held full by the Application domain's Penetration Testing outcome, whose engagements are where an adversarial, human-led test of these boundaries belongs. What is performed here is the narrower, repeatable confirmation that named segment pairs remain unreachable and named egress paths remain refused. That is why it is Process and is not tagged Automate, even where a breach-and-attack-simulation platform executes the traffic. Its findings are recorded as rule and topology defects for the enforcement activities to close rather than as vulnerabilities. It is Level 2 because the rule and topology activities meet the mandatory enforcement obligations, while this testing evidences that they work.

### NE-1.6: IT/OT Zone and Conduit Segmentation (IEC 62443)

**Description:** IT/OT Zone and Conduit Segmentation applies IEC 62443's zone-and-conduit model to the program's operational-technology estate. It groups OT and legacy assets into security zones by criticality and controls every conduit, namely the defined communication path between zones, so that traffic crosses a zone boundary only where it is explicitly authorized. Define the zone-and-conduit model, enforce allow-listed communication through the conduits, passively monitor zone-to-zone flows, and validate that the segmentation holds as designed. This OT-specific discipline runs parallel to what Network Macro Segmentation and Network Micro Segmentation do for the IT estate, collapsing macro-level component isolation and micro-level flow enforcement into the single zone-and-conduit construct IEC 62443 prescribes for cyber-physical networks.

**NIST Control Mapping:**

- **SC-7 (partial):** claimed at the base for the zone-and-conduit boundary architecture Zone and Conduit Model Definition establishes, which is the general boundary-protection intent the base control describes before any single enhancement's mechanism applies. This is an independent, OT-zone-scoped claim, disjoint from Network Macro Segmentation's IT-topology-scoped SC-7 base claim. IT/OT Demilitarized Zone extends the same claim to the single boundary the model treats specially, the IT/OT interface, where every conduit terminates on a broker or replica rather than traversing into the other estate. It opens no further claim of its own.
- **SC-7(21) (partial):** grouping OT and legacy assets into criticality-differentiated security zones is exactly the isolation SC-7(21)'s discussion describes, namely separating components that perform different missions or functions into distinct networks. Here it is applied to the OT asset class rather than the IT workload classes Network Macro Segmentation's High-Risk Workload Isolation isolates. This outcome is the second independent claimant. Because it is an independent claim scoped to a cleanly distinct asset class rather than a joint claim, Network Macro Segmentation's existing SC-7(21) claim is left unchanged.
- **AC-4 (partial):** claimed for Conduit Access Control and Allow-Listing, which enforces the approved zone-to-zone flows through the conduits. This is the second independent AC-4 claimant after Network Micro Segmentation, scoped to the OT conduit boundary rather than IT workload flows.
- **SC-7(5) (partial):** claimed for that same activity because conduit allow-listing permits only explicitly authorized flows and denies all other zone-to-zone traffic by default. That makes it the second independent claimant after Network Micro Segmentation's Allow and Deny Rules, and IT/OT Demilitarized Zone extends the claim to the IT/OT interface itself. This outcome is the one place in the capability that claims both the isolation control Network Macro Segmentation owns and the flow-enforcement controls Network Micro Segmentation owns. The reason is that IEC 62443's zone-and-conduit model unifies the macro-level component isolation and the micro-level flow control for OT, which the framework splits across two separate outcomes for IT.
- **Declined:** SI-4 is not reopened for Zone-to-Zone Data Flow Monitoring. That activity's monitoring is passive, consistent with every OT observation path in the framework. It is fed by the Network and Environment domain's own OT-specific passive monitoring outcome, OT/Legacy Passive Monitoring under Network Visibility, rather than the active Centralized Network Telemetry and Analytics Platform. As a result, it reaches for neither that outcome's SI-4(13)/SI-4(5) claims nor a further SI-4 claim here.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT and legacy equipment runs on the program's own plant, cyber-physical, and isolated networks. Cyber-Physical System (OT/ICS) is included here, unlike in the three IT-focused sibling outcomes in this capability that each exclude it, because this outcome is the OT segmentation those siblings defer to.
- **Cloud, Hybrid:** excluded. OT and legacy equipment is not cloud-hosted, matching the footprint Secure OT/Legacy Device Baselines and OT/Legacy Passive Protocol-Aware Discovery carry.

**Affected Components:**

- **OT/ICS Device:** the controllers, sensors, and legacy assets grouped into criticality-based zones and reachable across a zone boundary only through a conduit this outcome authorizes.
- **OT/ICS Zone-Conduit Segmentation (IEC 62443):** the zone-and-conduit model itself, its per-zone security level targets, the conduit allow-lists, the IT/OT demilitarized zone that terminates every cross-estate conduit, and the monitoring and validation confirming the model holds as designed.

**Security Impact:** High

#### NE-1.6.1: Zone and Conduit Model Definition

**Description:** Group the program's OT and legacy assets into criticality-based security zones, define the conduits that carry the authorized communication between those zones, and document the resulting zone-and-conduit model in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7 (partial) base claim for the zone-and-conduit boundary architecture and its SC-7(21) (partial) claim for the criticality-based zone isolation. Assigning OT and legacy assets to criticality-differentiated zones is itself the component isolation SC-7(21) names. It is the design foundation the conduit-enforcement and validation activities build on, and it is documented in the CMP alongside the network segmentation records rather than deriving a separate plan.

It is Documentation rather than Technical because the zone-and-conduit model is a recorded architecture the sibling activities are configured against, and it carries no enforcement of its own. It is event-driven because the zone model is revised as the OT architecture changes rather than on a fixed cadence.

#### NE-1.6.2: Security Level Target (SL-T) Assignment

**Description:** Assign each defined security zone its target security level following IEC 62443-3-2, derived from the consequence of a compromise in that zone and the threat the program expects it to withstand, and record each target alongside the zone's entry in the zone-and-conduit model.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because the target it assigns is a design input to the SC-7(21) zone isolation and SC-7(5) conduit posture the sibling activities already claim, not a control obligation of its own. Additionally, the zone-by-zone risk assessment it draws on is the Manage pillar's rather than a second assessment run here. What it adds is an answer the zone model alone does not settle, namely how much protection a given zone is actually meant to have. That answer makes it possible to say whether a conduit's controls are sufficient rather than merely present, and it is the reference the achieved security level is later measured against.

It is Documentation rather than Technical because the target is a recorded engineering decision the enforcement activities are built to. It is Level 2 because the mandatory isolation and flow-enforcement obligations are met without it, while target assignment gives them a defensible sizing.

#### NE-1.6.3: Conduit Access Control and Allow-Listing

**Description:** Enforce allow-listed communication through each conduit so that only the explicitly authorized zone-to-zone flows are permitted and all other traffic between zones is denied by default.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries both the outcome's AC-4 (partial) mapping, by enforcing the approved zone-to-zone flows through the conduits, and its SC-7(5) (partial) mapping, by permitting those flows only by explicit exception from a deny-by-default posture. This is the same pairing Network Micro Segmentation's Allow and Deny Rules carries for IT workload flows, but scoped here to the OT conduit boundary. It is the standing conduit-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate, and enforcement is continuous.

#### NE-1.6.4: IT/OT Demilitarized Zone

**Description:** Stand up a dedicated demilitarized zone between the IT and OT estates that terminates every IT-to-OT and OT-to-IT conduit, hosts the data historian replicas, patch and update repositories, jump hosts, and protocol brokers both sides need to reach, and permits no flow from one estate into the other unless a component inside it brokers that flow.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the boundary-architecture dimension of the outcome's SC-7 (partial) base mapping and the deny-by-default dimension of its SC-7(5) (partial) mapping. It does so at the one boundary the zone model treats differently from every other, namely the IT/OT interface itself. It is the mediation layer the Purdue Model places between enterprise and control networks, and the one IEC 62443's zone-and-conduit language assumes when it describes a conduit terminating rather than traversing a boundary. As a result, no session begun on the IT side ever reaches a control device. Every conduit terminates on a broker or replica in the demilitarized zone, and a second, separately authorized conduit carries the result onward, so a compromise of an enterprise host inherits a session to a replica rather than to a controller.

It differs from the sibling Unidirectional Gateways outcome by the direction problem each solves. A diode is used where nothing may return at all, while this zone carries the bidirectional exchanges an OT estate genuinely needs, such as patch distribution, historian queries, and engineering access.

It is the standing mediation architecture itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-1.6.5: Zone-to-Zone Data Flow Monitoring

**Description:** Passively observe the traffic traversing zone conduits to confirm it conforms to the allow-listed model and to surface anomalous or unauthorized zone-to-zone flows for operator investigation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation because its monitoring is passive and is fed by the Network and Environment domain's own OT-specific passive monitoring outcome, OT/Legacy Passive Monitoring (Network Visibility). It neither stands up a new monitoring capability nor consumes the active Centralized Network Telemetry and Analytics Platform. This keeps it clear of both that outcome's SI-4(13)/SI-4(5) claims and the SI-4 claim Network Telemetry and Security Posture Visualization holds for that platform. It is passive in the same read-only sense as every OT observation path in the framework. It is tagged Automate because the tool-driven flow analysis against the allow-listed model replaces manual inspection. It is Level 2 because Conduit Access Control and Allow-Listing meets the mandatory enforcement obligation, while this monitoring strengthens the tightness of that enforcement.

#### NE-1.6.6: Zone Segmentation Enforcement Validation

**Description:** Validate automatically that traffic cannot cross zone boundaries except through the authorized conduits by testing the enforced segmentation against the documented zone-and-conduit model, and flag any boundary that does not hold as designed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation because it validates that the SC-7, SC-7(21), AC-4, and SC-7(5) boundaries the sibling activities establish are enforced as designed rather than establishing a control obligation of its own.

It is tagged Automate because tool-driven segmentation testing exercises the zone boundaries and conduit rules automatically, which replaces manual boundary probing. It is Level 2 because the definition and conduit-control activities meet the mandatory isolation and flow-enforcement obligations, while this validation strengthens assurance that they hold.

### NE-1.7: Network Access Control (NAC/802.1X)

**Description:** Network Access Control governs what may join the wired network in the first place, authenticating each device at the point of admission and admitting it only when it both proves its identity and meets the program's posture requirements. Deploy 802.1X port-based authentication for wired admission, define the device compliance and posture policy that admission is gated on, admit OT and legacy devices that cannot run a supplicant through a registered fallback path, and quarantine devices that fail authentication or posture checking into a restricted segment. This device-level admission layer decides which wired endpoints reach a segment at all, upstream of the zone, macro, and micro boundaries that then constrain where an admitted device may communicate. Wireless admission is split out into the sibling outcome Wireless Network Access Control, so that a program with no wireless footprint can drop it entirely without touching these wired obligations.

**NIST Control Mapping:**

- **IA-3 (partial):** claimed for the device-admission function this outcome performs. 802.1X Port-Based Authentication Deployment provides the mechanism that uniquely identifies and authenticates a device before it establishes a network connection, which is the base control's core requirement. NAC Device Compliance/Posture Policy Definition defines the compliance criteria the admission decision applies alongside that authentication, and OT and Legacy Device Network Admission carries the admission decision for the population no supplicant can reach. The base control is cited rather than IA-3(1) because the framework does not fix the EAP method, so bidirectional cryptographic authentication is not guaranteed across every deployment. The base's identify-and-authenticate-before-connection intent describes 802.1X admission precisely without overclaiming a specific enhancement's mechanism. The claim splits by device population with the Identity domain's OT/Legacy Device Identity Controls, which holds IA-3 (partial) for the OT and legacy devices that can neither run a supplicant nor present a modern credential. The two are tracked jointly. Identity verification for those devices remains there and serves as this outcome's input, while what is added here is the enforcement point that acts on it.
- **SC-7(20) (partial):** claimed for Rogue Device Detection and Quarantine, which moves a device that fails 802.1X authentication or NAC posture checking into a restricted or isolated segment on detection. That is exactly the enhancement's capability to dynamically isolate components from other components of the system, and no other outcome claims the enhancement. The quarantine is the enforcement consequence of the outcome's IA-3 admission decision and this isolation mechanism together rather than a further discovery obligation.
- **Declined:** IA-3(1) is held by the Identity domain's OT/Legacy Device Identity Controls rather than here, for the gateway-proxied cryptographic device authentication that outcome performs on behalf of devices that can present no credential of their own. The SC-7 base is not reopened for an admission-layer isolation action, since it is already held independently at three disjoint scopes in this domain. CM-8(3) gains no further slice from the quarantine activity. The multi-way discovery split held by Asset Inventory and Discovery, OT/Legacy Passive Protocol-Aware Discovery, the Application domain's Deployment Inventory Report, and the Artificial Intelligence domain's Trusted Model Registry Source Validation stands unchanged. Findings are routed into that existing discovery process exactly as the Device and Infrastructure domain's Unmanaged/Rogue Device Discovery does.

**Deployment Type:**

- **On-Premises, Hybrid, Air-Gapped/Isolated:** port authentication, posture-gated admission, and admission-triggered quarantine apply across the program's own wired network estate wherever it is operated.
- **Cyber-Physical System (OT/ICS):** included on the strength of OT and Legacy Device Network Admission. IT/OT Zone and Conduit Segmentation decides which zone a device sits in and what may cross the conduits between zones, but it makes no admission decision at the port, so a device that can run no supplicant would otherwise be left with no admission layer at all rather than with a different one.
- **Cloud:** excluded, because 802.1X port-based admission is a physical-network construct rather than a cloud access mechanism.

**Affected Components:**

- **Network Access Control (NAC):** cited rather than the bare Network Infrastructure parent because the outcome's entire network-infrastructure scope is exactly the edge admission-control function that sub-value names. That scope covers port authentication, posture-gated admission, the OT/legacy fallback path, and admission-triggered quarantine, and none of the outcome's activities touch routing, switching, firewall, or any other Network Infrastructure sub-value.
- **Device/Workstation, OT/ICS Device:** kept at the parent level because the admitted device population spans multiple sub-values under each rather than concentrating in one. For Device/Workstation it covers managed endpoints and mobile devices behind a wired port, and for OT/ICS Device it covers industrial controllers and unpatchable legacy IT.

**Security Impact:** Moderate, because physical access controls on the facility and authentication at every host and service still stand between an unadmitted device and anything it could reach.

#### NE-1.7.1: 802.1X Port-Based Authentication Deployment

**Description:** Deploy 802.1X port-based authentication across the wired network so that each device is uniquely identified and authenticated at the switch port before it is granted any network connectivity.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Extensive

**Cost:** One-Time: Extensive; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's IA-3 (partial) mapping by performing the device identification and authentication before network connection that the base control requires. NAC Device Compliance/Posture Policy Definition defines the posture criteria it gates admission against. Its effort, cost, and timeline are rated at the top of each scale because a full wired rollout touches every switch port in the estate and every device behind one. That includes the printers, cameras, badge readers, and appliances that cannot run a supplicant and need MAC authentication bypass exceptions individually justified and registered. As a result, it is an organization-wide project with a new authentication infrastructure tier beneath it rather than a scoped platform deployment.

It is the standing authentication enforcement point itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-1.7.2: NAC Device Compliance/Posture Policy Definition

**Description:** Define the device compliance and posture policy that the NAC admission decision applies alongside authentication, covering the patch level, endpoint-protection state, and configuration criteria a device must satisfy, and document it in the CMP as the admission standard the enforcement points are configured against.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the policy dimension of the outcome's IA-3 (partial) mapping by defining the compliance and posture criteria the NAC admission decision applies on top of the 802.1X authentication mechanism. This is the same define-and-enforce split that Firewall Standardization and Routing Management and Centralized Policy Enforcement use elsewhere in this capability. The posture criteria it sets extend the admission decision beyond identity alone.

It is Documentation rather than Technical because its output is the recorded admission standard, while the NAC platform evaluates and enforces that standard under its sibling activities. It is event-driven because the policy is revised as the compliance baseline changes rather than on a fixed cadence.

#### NE-1.7.3: OT and Legacy Device Network Admission

**Description:** Admit devices that cannot run an 802.1X supplicant through a registered fallback path that authorizes each port by its device's verified network-layer identity, places the admitted device directly into the zone its zone-and-conduit assignment gives it, and denies any port whose device does not match a registered profile.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the admission-decision dimension of the outcome's IA-3 (partial) mapping for the population the 802.1X mechanism cannot reach, and it is what makes Cyber-Physical System (OT/ICS) meaningful in this outcome's Deployment Type. It opens no new claim against the Identity domain's OT/Legacy Device Identity Controls, which holds the joint IA-3 slice for verifying these devices' identity from MAC address, protocol fingerprint, and switch-port binding. That verification is this activity's input. What is added here is the enforcement point that authorizes or refuses the port on the strength of it, which is the same define-and-enforce split the outcome uses between NAC Device Compliance/Posture Policy Definition and the 802.1X deployment. A fallback path is a weaker assurance than a supplicant and is treated as one. Since address-based admission is spoofable, each registered device is bound to a specific port wherever the switch supports it. The admitted device also lands in a zone that assumes it may be impersonated rather than in a general segment. Finally, the registration is a bounded exception carried in the same record the 802.1X rollout keeps for its own bypass entries.

It is not tagged Automate because it is standing admission enforcement rather than a gate replacing manual review. Its effort sits at High because every profile is built by hand against equipment that cannot be asked what it is.

#### NE-1.7.4: Rogue Device Detection and Quarantine

**Description:** Detect devices that fail 802.1X authentication or NAC posture checking at the admission layer and automatically quarantine them into a restricted or isolated segment until they are remediated or authorized.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(20) (partial) mapping. Moving a device that fails 802.1X authentication or the NAC posture policy into a restricted or isolated segment at the moment of detection is the dynamic isolation of a system component from the rest of the system that the enhancement names. The outcome's IA-3 admission decision triggers the isolation rather than this activity adding a second voice to it. It also deliberately adds no further slice to the multi-way CM-8(3) discovery split held by Asset Inventory and Discovery, OT/Legacy Passive Protocol-Aware Discovery, the Application domain's Deployment Inventory Report, and the Artificial Intelligence domain's Trusted Model Registry Source Validation. Instead, it routes its findings into that existing discovery process exactly as the Device and Infrastructure domain's Unmanaged/Rogue Device Discovery does. It complements that Device and Infrastructure domain's EDR-based discovery, which surfaces devices lacking an enrolled sensor and feeds this admission-layer quarantine. The two form the network-admission and agent-coverage views of the same unmanaged-device problem without either performing the other's function.

It is tagged Automate because the NAC platform quarantines failed or non-compliant devices automatically on detection, which replaces manual isolation. It is Level 2 because 802.1X Port-Based Authentication Deployment meets the mandatory authenticate-and-deny obligation, while automated quarantine strengthens the containment of admission failures.

### NE-1.8: Wireless Network Access Control

**Description:** Wireless Network Access Control governs what may join the network over RF, authorizing each type of wireless access the program permits before any device of that type connects and authenticating wireless clients through WPA2/3-Enterprise's per-user credential and encryption model. It also monitors the RF environment for the rogue access points and evil-twin beacons that would offer a path around admission altogether. Enumerate and authorize every wireless access type the program uses, require that embedded radios be disabled on components with no authorized wireless use case, authenticate wireless clients under WPA2/3-Enterprise rather than a shared pre-shared key, and deploy wireless intrusion detection sensors and RF spectrum monitoring to identify unauthorized transmitters. As the wireless sibling of Network Access Control (NAC/802.1X)'s wired admission layer, it applies the same device-level admission philosophy to the RF medium, though its governing controls, device population, and RF-specific detection mechanism are distinct enough to warrant tracking it as its own outcome.

**NIST Control Mapping:**

- **AC-18 (partial):** carried by Wireless Access Policy and Authorization, because the base asks for something the enhancement does not. It requires configuration requirements, connection requirements, and implementation guidance for each type of wireless access, and it requires each type to be authorized before connections are allowed. That is a policy and authorization obligation spanning the 802.11 infrastructure, point-to-point and bridged links, and the Bluetooth and other embedded radios, none of which the enhancement's authentication-and-encryption mechanism addresses.
- **AC-18(1) (partial):** claimed for Wireless Network Authentication (WPA2/3-Enterprise). It is cited at the enhancement level rather than the AC-18 base because WPA2/3-Enterprise protects wireless access using both authentication and encryption, which is exactly the enhancement's mechanism rather than the base's general authorize-wireless-access intent.
- **AC-18(3) (partial):** claimed for that same policy activity's requirement that embedded wireless capabilities be disabled on components not intended to use them. It is partial because the enhancement's disable-prior-to-issuance-and-deployment step is executed through the asset-class baselines Device and Infrastructure's Baseline Configuration Standards produces and the OT and legacy device baselines beside them. What is held here is the program-wide determination of which components may carry an enabled radio at all.
- **SI-4(14) (full):** claimed for Rogue Access Point Detection, since the enhancement names a wireless intrusion detection system employed to identify rogue wireless devices and detect wireless attack attempts, which is that activity outright. No other outcome claims the enhancement. It is cited rather than the SI-4 base, a control the framework splits across many monitoring surfaces by the subject each observes, none of them the radio-frequency environment a wireless intrusion detection system watches. It is deliberately separate from the AC-18(1) claim because protecting the program's own wireless access and hunting the wireless infrastructure it never authorized are different obligations.
- **Declined:** AC-18(4) and AC-18(5) are not claimed. The first governs which users may independently configure wireless capabilities, an authorization question the Identity domain's privilege controls already answer. The second is an antenna siting and transmission-power obligation that belongs to the program's physical and facility security rather than to network admission.

**Deployment Type:**

- **On-Premises, Hybrid:** the access points, controllers, and RF monitoring sensors this outcome governs are deployed within the program's own facilities, whether wholly on-premises or spanning a hybrid estate with cloud-hosted RADIUS or identity backends behind them.
- **Cyber-Physical System (OT/ICS):** included on the strength of Wireless Access Policy and Authorization's program-wide determination of which components carry an enabled radio at all, a determination that reaches OT sensors and management controllers exactly as it reaches conventional endpoints. This is the sole source of the outcome's OT/ICS applicability, since the wired OT and legacy device fallback admission activity belongs to the sibling wired outcome, Network Access Control (NAC/802.1X).
- **Air-Gapped/Isolated:** included on the strength of Rogue Access Point Detection. An isolated enclave's defining property is the absence of routine external connectivity, and RF spectrum monitoring is exactly the mechanism that catches a wireless bridge that would silently defeat that isolation, so the activity is, if anything, more essential in an air-gapped environment than in a connected one.
- **Cloud:** excluded, because WPA2/3-Enterprise wireless authentication is a physical-network construct rather than a cloud access mechanism.

**Affected Components:**

- **Wireless/RF Infrastructure:** cited rather than the bare Network Infrastructure parent because the outcome's entire network-infrastructure scope is exactly what that sub-value names, namely the wireless access points and controllers Wireless Network Authentication protects and the RF spectrum Rogue Access Point Detection watches. None of the outcome's activities touch routing, switching, firewall, or any other Network Infrastructure sub-value.
- **Device/Workstation, OT/ICS Device:** kept at the parent level for the same reason they are in the sibling wired outcome. The population authenticating over wireless or governed by the radio-disable policy spans multiple sub-values under each rather than concentrating in one.

**Security Impact:** High

#### NE-1.8.1: Wireless Access Policy and Authorization

**Description:** Enumerate every type of wireless access the program permits with the configuration requirements, connection requirements, and implementation guidance governing each, authorize each type before any connection of that type is allowed, require that embedded radios be disabled on components not authorized to use them, and record the resulting wireless policy in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-18 (partial) base mapping and its AC-18(3) (partial) mapping. The base covers the per-type requirements and the authorization that precedes any connection, while the enhancement covers the determination that a component with no authorized wireless use case carries no enabled radio. Its scope is deliberately wider than the 802.11 infrastructure the sibling authentication activity protects, since the control's own discussion names packet radio, microwave, and Bluetooth alongside it. The wireless a program most often fails to govern is the radio embedded in a printer, a sensor, a management controller, or an OT device rather than the access points it deliberately deployed. The disable itself is applied through the asset-class baselines that Device and Infrastructure's Baseline Configuration Standards and Secure OT/Legacy Device Baselines produce, with this activity supplying the determination those baselines implement. The unauthorized radios that appear anyway are what Rogue Access Point Detection is looking for.

It is Documentation rather than Technical because its output is the recorded policy and the authorization record. It is event-driven because types are added and authorized as the program's wireless footprint changes rather than on a fixed cadence.

#### NE-1.8.2: Wireless Network Authentication (WPA2/3-Enterprise)

**Description:** Authenticate wireless network access through WPA2 or WPA3-Enterprise so that devices and users joining over wireless are authenticated via 802.1X/EAP and their traffic is encrypted, rather than admitted through a shared pre-shared key.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-18(1) (partial) mapping. It is cited at the enhancement level because WPA2/3-Enterprise protects wireless access using authentication and encryption, which is precisely the enhancement's mechanism, rather than the AC-18 base's general authorize-wireless-access intent. It extends the same 802.1X admission model to the wireless medium, using the enterprise mode's per-user authentication in place of a shared pre-shared key.

#### NE-1.8.3: Rogue Access Point Detection

**Description:** Deploy wireless intrusion detection sensors and RF spectrum monitoring across the program's facilities to identify unauthorized access points attached to the wired network, ad hoc and peer-to-peer wireless networks, and evil-twin beacons impersonating the program's own SSIDs, and alert on each detection so the transmitter can be located and removed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(14) (full) mapping, since the enhancement names a wireless intrusion detection system employed to identify rogue wireless devices and detect wireless attack attempts outright. It is cited rather than the SI-4 base, which the framework splits across many monitoring surfaces by the subject each observes, none of them the radio-frequency environment.

It does not reopen the outcome's AC-18(1) (partial) claim, held by Wireless Network Authentication (WPA2/3-Enterprise). That claim protects the program's own wireless access with authentication and encryption, while this activity looks for the wireless infrastructure the program did not authorize and cannot authenticate. Its relationship to the wired outcome's Rogue Device Detection and Quarantine (Network Access Control (NAC/802.1X)) is one of medium rather than function. That activity acts at the wired admission layer on a device that presented itself to a switch port and failed. A rogue access point, however, is dangerous precisely because it never presents itself to that layer, opening an unauthenticated path around 802.1X entirely. Likewise, an evil twin never touches the program's network at all, since it harvests credentials from clients that associate with it. This activity adds no further slice to the multi-way CM-8(3) discovery split held by Asset Inventory and Discovery, OT/Legacy Passive Protocol-Aware Discovery, the Application domain's Deployment Inventory Report, and the Artificial Intelligence domain's Trusted Model Registry Source Validation. The reason is the same one that keeps the wired outcome's Rogue Device Detection and Quarantine from adding one, namely that findings are routed into that existing discovery process rather than establishing a further voice on the control.

It is tagged Automate because continuous RF observation and beacon correlation is enumeration no operator performs by hand. It is Level 2 because the 802.1X and wireless authentication activities meet the mandatory admission obligations, while this monitoring closes the path that bypasses them.

## NE-2: Network Boundary Security

Network Boundary Security is the layered perimeter between the segments Network Management and Segmentation establishes internally and the networks a program does not control. That boundary may face the public internet, a connected partner enclave, or an OT/ICS environment with very different data-flow rules than IT. The capability covers cloud-native and platform-managed boundary mechanisms, such as private connectivity, platform service network integration, and each service's native firewall, alongside the traditional stack of network firewalls, DDoS protection, and web application firewalls. It then extends into the access paths and one-way or mediated transfer mechanisms that a program's most sensitive boundaries require. These include secure remote access, unidirectional gateways for the IT/OT boundary, cross domain solution transfer procedures, industrial protocol filtering, and the ports, protocols, and services matrix that governs what may legitimately cross any of these boundaries.

### NE-2.1: Private Connectivity

**Description:** Private Connectivity keeps the program's traffic off the public internet on the two paths where it would otherwise land there, namely the provider-managed services it consumes and the circuit joining its on-premises estate to its cloud or partner environments. Deploy private endpoints that project those services into the program's own address space, disable each service's public network path so the endpoint becomes the only route in, and monitor the endpoints to confirm the private-only posture continues to hold. Additionally, terminate the dedicated circuit on a managed interface at each end and protect the routing control plane that circuit runs on. This is the private-path layer of the boundary, complementing the inspecting managed interfaces the dedicated network firewall and segmentation outcomes enforce for the traffic that does cross.

**NIST Control Mapping:**

- **SC-7(4) (partial):** claimed for routing provider-managed service traffic through a controlled interface instead of the public internet. It is cited at the enhancement level because a private endpoint is precisely the managed interface for an otherwise externally-reached service that SC-7(4) names, which is more specific than SC-7's general boundary-protection intent. Private Network Endpoint Deployment implements the managed interface that projects each external service into the program's address space. Public Network Access Disablement enforces the traffic flow policy that makes that interface the only path by removing the public alternative. The same claim reaches two further dimensions of the enhancement that the private-endpoint activities do not touch. First, Dedicated Private Circuit Connectivity implements the managed interface and traffic flow policy for the external telecommunication service that a dedicated circuit is. Second, Routing Protocol and Control Plane Protection discharges the enhancement's control plane parts. These oblige a system to prevent the unauthorized exchange of control plane traffic with external networks. They also oblige it to publish the information that lets remote networks detect unauthorized control plane traffic claiming to originate from the program, and to filter unauthorized control plane traffic arriving from external networks. The enhancement's own discussion names Border Gateway Protocol and the resource public key infrastructure as what those parts are about. That is why route origin authorization and route filtering are cited here rather than approximated under a boundary control that does not mention routing. This is an independent SC-7-family claim scoped to the program's private paths, covering the platform-managed service boundary and the dedicated circuit alike. It is deliberately disjoint from Network Macro Segmentation's IT-topology-scoped SC-7 base claim and IT/OT Zone and Conduit Segmentation's OT-zone-scoped SC-7 base claim. It is also distinct from the SC-7(11) restriction Service Native Firewall Configurations makes for residual public access, so no existing claim is reopened. It remains partial because the enhancement's documented-exception and exception-review parts are discharged through the PPSM baseline and its recertification cycle rather than as a separate register here. Authorized Cloud Access Point Integration holds a further slice for the cloud enclave's designated access point, and the two are tracked together.
- **Declined:** SC-8 is not claimed for the routing-update authentication those control plane mechanisms use, since transmission protection is the Data domain's obligation throughout this domain. Private Network Endpoint Monitoring carries no independent citation either. It consumes the Centralized Network Telemetry and Analytics Platform that Network Visibility's Network Telemetry and Security Posture Visualization established under its SI-4 claim rather than standing up a new monitoring capability.

**Deployment Type:**

- **Cloud, Hybrid:** the private-endpoint activities are a cloud and hybrid construct, projecting a provider-managed service into the program's own address space wherever the program consumes one, and the circuit and routing activities join the two environments to each other.
- **On-Premises:** included on the strength of the circuit and routing activities, whose interfaces terminate in the program's own facilities. The three private-endpoint activities are narrower than that union, since private endpoints have no pure on-premises equivalent, and an on-premises service's own edge is instead governed by Device and Infrastructure's Host Firewalls.
- **Air-Gapped/Isolated:** included for the disconnected and sovereign cloud regions that expose the same private-endpoint mechanism. Routing Protocol and Control Plane Protection is the activity narrowest of all in that environment, since an enclave with no external peering has no external control plane to protect and retains only the interior adjacency authentication its device hardening baseline sets.
- **Cyber-Physical System (OT/ICS):** excluded. A control network reaches outside itself through the boundaries IT/OT Zone and Conduit Segmentation and Unidirectional Gateways govern rather than through a private circuit or a service endpoint.

**Affected Components:**

- **Private Connectivity/Dedicated Circuit:** the dedicated carrier or provider circuit Dedicated Private Circuit Connectivity terminates on a managed interface at each end, and the private paths this outcome keeps the program's cross-environment traffic on.
- **Routing/Switching Fabric:** the circuit termination and the routers whose external adjacencies, prefix filters, and route origin authorizations Routing Protocol and Control Plane Protection governs.
- **Serverless/Platform Service, Storage/Database:** the provider-managed services the three private-endpoint activities project into the program's address space. That is why the bare Compute parent is not cited, since no virtual machine, container, orchestration control plane, or cryptographic hardware scope is touched here. The two network-side values apply only to the circuit and routing activities and these two service-side values only to the private-endpoint activities, so no single activity spans the whole list.

**Security Impact:** Moderate, since a managed service left on a public path is still guarded by its own native firewall and by identity-based authentication, though its exposure is materially wider.

#### NE-2.1.1: Private Network Endpoint Deployment

**Description:** Deploy a private endpoint for each in-scope PaaS, serverless, and provider-managed service, projecting the service into the program's private address space so it is reachable over the internal network rather than a public address.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the managed-interface dimension of the outcome's SC-7(4) (partial) mapping by projecting each external service into the program's address space as the controlled interface, while Public Network Access Disablement enforces that it is the only path. It is event-driven because endpoints are provisioned as services are onboarded rather than on a fixed cadence. It is the standing deployment action itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.1.2: Public Network Access Disablement (private-only enforcement)

**Description:** Disable the public network access setting on each service that has a private endpoint so that the endpoint becomes the only ingress path and the service rejects all connections arriving over its public address.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the traffic-flow-policy dimension of the outcome's SC-7(4) (partial) mapping by removing the public path, so the managed interface Private Network Endpoint Deployment provides is the only route into the service. It is deliberately distinct from the residual-public-access allow-listing Service Native Firewall Configurations performs under SC-7(11). Where a service can be made private-only, public access is disabled here, and only where public reachability must remain is it constrained to an allow-list there.

#### NE-2.1.3: Private Network Endpoint Monitoring

**Description:** Monitor the deployed private endpoints for connection health, DNS resolution correctness, and any regression that would re-expose a service to the public network, surfacing deviations for investigation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it consumes the Centralized Network Telemetry and Analytics Platform rather than standing up a new monitoring capability. Network Visibility's Network Telemetry and Security Posture Visualization established that platform under its SI-4 (partial) claim. The focus here is confirming that the private-only posture the other two activities set continues to hold.

It is tagged Automate because tool-driven, continuous endpoint monitoring replaces manual inspection. It is Level 2 because the deployment and disablement activities meet the mandatory private-only obligation, while this monitoring strengthens assurance that the posture is not silently regressed.

#### NE-2.1.4: Dedicated Private Circuit Connectivity

**Description:** Terminate the dedicated circuit joining the program's on-premises estate to its cloud and partner environments on a managed interface at each end, establish the traffic flow policy that interface enforces, and route the program's cross-environment traffic over that circuit rather than over an internet path.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the external-telecommunications-service dimension of the outcome's SC-7(4) (partial) mapping. A dedicated carrier or provider circuit is exactly the external telecommunication service the enhancement is written about, and its termination point is the managed interface the enhancement requires for each one. This activity puts On-Premises into the outcome's Deployment Type, since the interface, the routers behind it, and the traffic flow policy applied there all live in the program's own facilities. Its recurring cost is High rather than Moderate because a dedicated circuit is billed as standing carrier capacity for as long as the program keeps it. Its timeline is Long-term because carrier lead times and cross-connect scheduling bound provisioning rather than engineering effort. Confidentiality and integrity across the circuit are not assumed from its privacy. A dedicated circuit is unshared but not encrypted, so the transmission protection the Data domain's encryption outcomes require applies to what crosses it exactly as it would on any other path.

It is the standing interface itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.1.5: Routing Protocol and Control Plane Protection

**Description:** Protect the routing control plane the program's external and hybrid connectivity runs on by authenticating every external routing adjacency, filtering accepted and advertised prefixes against an explicit list with a maximum-prefix limit, publishing route origin authorizations for the address space the program holds, and validating route origin on the announcements it accepts where the upstream supports it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the control plane dimension of the outcome's SC-7(4) (partial) mapping across all three of the enhancement's control plane parts. First, adjacency authentication and prefix filtering prevent the unauthorized exchange of control plane traffic with external networks. Second, published route origin authorizations are the information that lets remote networks detect an unauthorized announcement of the program's address space. Third, origin validation on accepted announcements filters unauthorized control plane traffic arriving inbound. It is worth stating separately from the circuit it runs over because the circuit is a managed interface only for as long as the routing that steers traffic to it is trustworthy. An accepted bogus announcement moves the program's traffic onto someone else's path without touching a single firewall rule. Interior routing-protocol adjacency authentication is not claimed here, since Device Management Plane Hardening (Network Infrastructure Device Hardening) applies it as a device setting. Additionally, the origin authorizations published here are only meaningful for a program that holds and announces its own address space. That is why the activity narrows to adjacency authentication and prefix filtering where the address space is the provider's.

It is the standing control-plane configuration itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

### NE-2.2: Platform Service Network Integration

**Description:** Platform Service Network Integration brings provider-managed PaaS and serverless services into the program's virtual network topology. These services run outside the program's compute yet operate inside its trust boundary, so integration lets them participate in the same routing, segmentation, and inspection as program-owned workloads. Inject or delegate each managed service into a designated virtual network and subnet, then configure how it communicates across that network so its traffic follows the program's approved paths rather than a default provider route. This complements Private Connectivity, since private endpoints pull a service's inbound path onto the private network while this outcome places the service's own runtime into that network.

**NIST Control Mapping:**

- **CA-9 (partial):** claimed for Service Virtual Network Deployments, which authorizes and documents the connection of each provider-managed service into a designated virtual network and subnet. Once a managed service is injected or delegated into the program's network, it is an internal connection whose interface characteristics and information flows must be authorized and recorded, which is precisely CA-9's obligation. Internal Connection Review and Termination carries the two remaining parts of that same claim, namely terminating an internal connection once its defined conditions are met and reviewing the continued need for each one on a defined frequency. That review is what keeps the authorized-connection record from becoming a list of everything the program ever integrated.
- **CM-7 (partial):** claimed at the base for two activities. Service Communication Configuration restricts each network-integrated service to the functions, ports, protocols, and destinations it actually requires and denies the rest. That is the least-functionality intent the base control names applied to the network communication of a provider-managed service. Load Balancer and Edge Listener Configuration makes the same decision at the request-path edge by permitting only the listeners, ports, and protocol versions an application actually needs and removing the rest. The base is cited rather than an enhancement because none of the enhancements describe the network-communication scoping of a managed service more precisely than the base's general intent. CM-7(1) is the periodic review and disable disposition held by Configuration Policy Orchestration and Insecure Services and Protocols, and CM-7(3) is the boundary-registration requirement held by Ports, Protocols, and Services Matrix (PPSM). This is a fifth independent CM-7 base claim. It is disjoint in scope from the three the Device and Infrastructure domain holds for which services may run on a live asset, namely Secure Compute Baselines, Secure Platform Services and Application Baselines, and Policy Service Restrictions. It is also disjoint from the sibling Secure Remote Access outcome's time-bound opening of a specific host port. This one instead governs the communication a provider-operated service is permitted once it sits inside the program's network. The two claims this outcome makes are themselves disjoint, since CA-9 governs admitting the service into the network while CM-7 governs which of its functions, ports, and protocols are then permitted.
- **Declined:** CA-3 is not reached by either CA-9 activity, because the agreements governing exchanges with systems outside the program's authorization boundary are held full by the Manage pillar. CA-9(1) is not claimed because compliance checking of a component before its connection is established is the provisioning-time gate Device and Infrastructure owns rather than a check performed here. SA-9(2) is deliberately not claimed for Service Communication Configuration even though its wording names the same four items. The enhancement places a disclosure obligation on the external service provider, requiring the provider to identify what its service needs, whereas that activity is the program-side configuration that decides what the service is then permitted. Citing it would therefore record an obligation on a party this outcome does not act for. SC-7(11) is not reached for either activity, because it is a single cleanly-owned claim of Service Native Firewall Configurations for restricting incoming traffic to authorized sources at a service's own edge. This outcome, by contrast, scopes the service's own outbound and functional communication requirements. No SC-7-family claim is made at all. Flow enforcement between these integrated services and other workloads is delivered by Network Micro Segmentation (AC-4, SC-7(5)) once the services sit inside the network, so that claim is not reopened here.

**Deployment Type:**

- **Cloud, Hybrid:** virtual-network injection and delegation of provider-managed services is a cloud and PaaS construct, which is equally why On-Premises and Cyber-Physical System (OT/ICS) are excluded.
- **Air-Gapped/Isolated:** included for disconnected and sovereign cloud regions, which expose the same managed-service network integration and the same request-path edge.

**Affected Components:**

- **Managed Service Network Integration, Serverless/Platform Service, Storage/Database:** the provider-managed compute and data services injected or delegated into the program's virtual network and whose permitted functions, ports, protocols, and destinations are then configured.
- **Load Balancer/Reverse Proxy/API Gateway:** the request-path edge Load Balancer and Edge Listener Configuration governs, a value carried by that one activity alone. The Application/API parent is not cited beside it, because no activity here touches application code, a declared interface contract, or the pipeline that ships either. What this outcome decides is the listener's own exposed surface rather than the application behind it.

**Security Impact:** Moderate, since a managed service outside the virtual network still sits behind Private Connectivity and its native firewall, and loses only the program's shared routing and inspection.

#### NE-2.2.1: Service Virtual Network Deployments

**Description:** Inject or delegate each in-scope PaaS and serverless service into its designated virtual network and subnet, and document the resulting internal connection's interface characteristics and permitted information flows.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CA-9 (partial) mapping by authorizing and documenting each managed service's connection into the program's virtual network as an internal connection. It is event-driven because services are integrated as they are onboarded rather than on a fixed cadence.

#### NE-2.2.2: Service Communication Configuration

**Description:** Configure how each network-integrated service communicates, identifying and permitting only the functions, ports, protocols, and destinations the service requires and recording them alongside the service's network integration.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-7 (partial) mapping by restricting each network-integrated service to the functions, ports, protocols, and destinations it requires and denying the rest. This is the least-functionality decision the base control describes, made on the program's side of the boundary.

SA-9(2) is not cited even though its wording names the same four items. That enhancement obliges the external provider to disclose what its service requires, while this activity is the program permitting what the service may then use.

It is distinct from the workload-to-workload allow and deny enforcement Network Micro Segmentation performs, since it scopes only the managed service's own required communication. It is event-driven because the configuration is revised as a service's communication dependencies change rather than on a fixed cadence.

#### NE-2.2.3: Load Balancer and Edge Listener Configuration

**Description:** Configure each load balancer, application gateway, and edge listener in the program's request path to expose only the listeners, ports, and protocol versions its application requires, terminate TLS under the cryptographic standard the program's transmission-protection policy sets, redirect or refuse cleartext, and forward only to the health-checked backend pool the application declares.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the request-path-edge dimension of the outcome's CM-7 (partial) mapping, because an edge listener is a service surface whose exposed functions, ports, and protocols are decided by configuration exactly as an integrated service's outbound communication is. It claims nothing in the SC-8 family for the TLS termination it performs. The Data domain's transmission-protection and certificate outcomes set which cipher suites, protocol versions, and certificates are acceptable, and this activity applies that standard at the listener rather than restating it.

It is deliberately distinct from the sibling capability's Web Application Firewall, which inspects the requests a listener accepts, and from Network Firewall, which governs the shared traffic path. The concern here is the listener's own surface. That is where a forgotten cleartext port, an unrestricted backend pool, or a legacy protocol version survives every inspection layer by never being looked at.

It is event-driven because listeners are configured as applications are published rather than on a fixed cadence.

#### NE-2.2.4: Internal Connection Review and Termination

**Description:** Review the continued need for every authorized internal connection on a defined cycle with the system owner it serves, terminate the connections that no longer carry a required flow or whose defined termination conditions have been met, and update the authorization record accordingly.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the terminate-and-review dimensions of the outcome's CA-9 (partial) mapping, namely the parts of the control that keep an authorized-connection record honest after the authorization was granted. Its value lies in what it removes rather than what it records. A service integration that outlived the workload it was built for keeps a route, a subnet delegation, and a set of permitted flows standing long after anyone would defend them. Nothing else in the framework retires it, since the PPSM recertification cycle covers boundary-crossing ports, protocols, and services rather than the internal connections a managed service holds inside the network.

It is Process rather than Technical because the judgment is the system owner's confirmation that the connection is still required, which is also why it is not tagged Automate. Periodic (Annual) reflects a baseline cadence the AO may shorten for higher-risk integrations.

### NE-2.3: Service Native Firewall Configurations

**Description:** Service Native Firewall Configurations governs the firewall each cloud service exposes on its own resource, such as the storage account, database, key vault, or messaging-service firewall, as opposed to a dedicated network firewall appliance. As a result, a service enforces a boundary at its own edge even for traffic that never traverses the central network path. Turn on the native firewall each in-scope service offers, author the rules that decide which sources reach it, and, where a service must remain reachable over public addresses, pin that access to an explicit allow-list rather than leaving it open to the internet. This is the service-edge layer beneath the dedicated Network Firewall outcome, which governs the shared traffic path while this outcome hardens each service's own boundary.

**NIST Control Mapping:**

- **SC-7 (partial):** claimed at the base for Service Native Firewall Capability Enablement, which turns on the boundary-protection mechanism each service exposes at its own edge. That is the general boundary-protection intent the base control describes, applied to the platform-managed service boundary. It is the third independent SC-7 base claim in this domain and is deliberately disjoint in scope from the two existing claimants, namely Network Macro Segmentation's IT-network-topology scope and IT/OT Zone and Conduit Segmentation's OT-zone scope. Because it is an independent claim scoped to a cleanly distinct boundary, the individual cloud service's native firewall rather than a network segment or OT zone, neither existing claim is reopened. This follows the independent-claim pattern those two outcomes use to disambiguate their shared SC-7 base.
- **SC-7(11) (partial):** claimed for Service Firewall Rules and Service Public Access Allow-List Configuration, which together permit incoming traffic only from authorized sources. The rules define the authorized sources and destinations at the service edge, and the allow-list pins any residual public reachability to explicitly enumerated addresses. That is exactly the enhancement's restrict-incoming-to-authorized-sources mechanism and more specific than SC-7's general intent. It is a single, cleanly-owned claim held only by this outcome, distinct from the SC-7(4) managed-interface claim Private Connectivity makes. That outcome removes public access where a service can be private-only, while this one constrains public access where it must remain.

**Deployment Type:**

- **Cloud, Hybrid:** a firewall the service itself exposes on its own resource is a cloud and platform-managed construct, which is why On-Premises and Cyber-Physical System (OT/ICS) are excluded. The exclusion is a routing rather than a gap. An on-premises service's own edge is defended by Device and Infrastructure's Host Firewalls under its SC-7(12) claim. The shared on-premises traffic path is defended by the sibling Network Firewall outcome's On-Premises Perimeter Firewall Deployment, and an OT device's reachability by the conduits IT/OT Zone and Conduit Segmentation authorizes. Thus, a program filtering this outline to an on-premises or cyber-physical footprint is not left without a service-edge boundary but is served by a different mechanism than the one this outcome configures.
- **Air-Gapped/Isolated:** included for disconnected and sovereign cloud regions, which expose the same resource-level firewall controls.

**Affected Components:**

- **Service-Native/Resource-Level Firewall:** the per-resource firewall this outcome enables, rules, and allow-lists, the mechanism the whole outcome is written about.
- **Database Service, Object/File Storage, Secrets Vault, Message Queue/Event Stream:** the storage account, database, key vault, and messaging-service firewalls the outcome is written about, each a service class whose own resource firewall is configured here.
- **Serverless/Platform Service:** the managed platform and serverless offerings that expose the same resource-level control. The bare Compute parent is not cited, since a virtual machine's or container host's own edge is Device and Infrastructure's Host Firewalls under its SC-7(12) claim rather than a service-native firewall. The Application/API parent is not cited either, because no activity here reaches application code or a declared interface contract.

**Security Impact:** Moderate, since Private Connectivity and identity-based authentication already constrain who can reach a service, leaving the native firewall as a further boundary at the resource itself.

#### NE-2.3.1: Service Native Firewall Capability Enablement

**Description:** Enable the native firewall capability on each in-scope cloud service so the service enforces a default-deny boundary at its own resource edge before any allow rules are added.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7 (partial) base claim by establishing the service-edge boundary-protection mechanism that Service Firewall Rules and Service Public Access Allow-List Configuration then constrain. It is event-driven because the capability is enabled as services are onboarded rather than on a fixed cadence.

#### NE-2.3.2: Service Firewall Rules

**Description:** Author the native firewall rules for each service that define which networks, private endpoints, and trusted service identities may reach it, denying every source not explicitly permitted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-7(11) (partial) mapping by defining the authorized sources and destinations permitted through each service's native firewall from a default-deny base. It is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.3.3: Service Public Access Allow-List Configuration

**Description:** Pin the public reachability of any service that must remain reachable over public addresses to an explicit allow-list of authorized source IP ranges, remove any open-to-the-internet access, and document each retained public exception.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the residual-public-access portion of the outcome's SC-7(11) (partial) mapping by restricting any retained public reachability to explicitly enumerated authorized sources. It complements Private Connectivity's Public Network Access Disablement. That activity removes public access where a service can be private-only, while this one constrains it where public reachability must remain, so the two do not overlap.

It is event-driven because the allow-list is revised as authorized public sources change rather than on a fixed cadence.

### NE-2.4: Network Firewall

**Description:** Network Firewall places the program's dedicated, centrally-managed firewall on the shared traffic path, so that traffic between a workload and anything outside it is forced through one inspecting boundary rather than routed directly. In cloud, build the hub-and-spoke topology and its peerings, steer all spoke traffic through the hub with custom routes, and deploy the cloud-native firewall there. On infrastructure the program owns, the same consolidation has to be built from hardware rather than subscribed to, so stand a redundant appliance pair at each on-premises and enclave perimeter. Across both, author the policies, URL filtering, and TLS inspection that decide and inspect what crosses, since this is the shared-path layer the sibling Service Native Firewall Configurations defers to while it hardens each service's own resource edge.

**NIST Control Mapping:**

- **SC-7(3) (partial):** claimed because the hub-and-spoke topology reduces the program's external and inter-spoke network connections to a single managed access point, the hub, and the firewall deployed there controls traffic at that consolidated point. Hub and Spoke Cloud Network Topology designs the consolidation, Cloud-Native Firewall Deployment places the boundary component at the access point, and Firewall Policies and Filtering Rules control the traffic crossing it. On-Premises Perimeter Firewall Deployment carries the same claim in the environment the cloud activities cannot reach, consolidating each site's external connections through physical topology and routing rather than through peering and user-defined routes. The enhancement is cited rather than the SC-7 base because limiting external connections to a managed access point is precisely SC-7(3)'s mechanism. A fourth independent SC-7 base claim is also deliberately avoided. The base is already independently held at three disjoint scopes in this domain, namely Network Macro Segmentation's IT topology, IT/OT Zone and Conduit Segmentation's OT zones, and Service Native Firewall Configurations' service edges. Instead, this outcome maps to enhancements that match its mechanisms more precisely, and no other outcome claims SC-7(3).
- **SC-7(8) (partial):** claimed for HTTP/HTTPS Traffic URL Filtering. It is cited at the enhancement level because routing outbound web traffic through the firewall's filtering proxy at the managed interface to permit or deny by URL and site category is exactly this enhancement's mechanism. It is partial alongside the slice Authorized Cloud Access Point Integration holds for the cloud enclave's traffic, and the two are disjoint by boundary and tracked together.
- **SC-7(10) (partial):** claimed for TLS Inspection Advanced Filtering, which decrypts outbound TLS so the firewall can inspect otherwise-opaque encrypted content for policy violations and data exfiltration, the enhancement's core purpose. The Artificial Intelligence domain's Training Cluster Network Segmentation and Egress Control holds it at a second, disjoint scope by inspecting the egress traffic leaving a training cluster. This claim instead inspects the outbound traffic crossing the shared cloud network path at the hub, so neither reopens the other.
- **Declined:** SC-8 is deliberately not claimed for the TLS inspection activity, because that activity terminates and inspects TLS rather than protecting it in transit, and the framework's cryptography controls carry the transmission-protection obligation elsewhere. Spoke Cloud Network Peering and Custom Routing Configuration carry no independent citation, since they realize the hub-and-spoke topology and force traffic through the SC-7(3) access point rather than establishing controls of their own. Firewall Policies and Filtering Rules builds on the approved firewall baseline that Network Centralization and Standardization's Firewall Standardization and Routing Management defines under CM-2 and its sibling Firewall/Routing Configuration Drift Detection and Alerting verifies under CM-6(1). It does not re-claim those configuration-management controls, which govern the network-infrastructure baseline, but instead authors the boundary-enforcement rules that baseline permits.

**Deployment Type:**

- **Cloud, Hybrid:** the hub-and-spoke topology, its peerings and user-defined routes, and the cloud-native firewall standing at the hub are provider-network constructs the three cloud-topology activities build wherever the program runs workloads in a provider network.
- **On-Premises:** carried by On-Premises Perimeter Firewall Deployment, because a classified program frequently runs its mission enclave on infrastructure it owns. A cloud-only footprint would leave that program with no boundary firewall at all rather than with a differently-implemented one. The three cloud-topology activities are narrower than the resulting union, since hub-and-spoke networks and provider-managed firewall services have no on-premises equivalent, while the policy, URL filtering, and TLS inspection activities apply to whichever enforcement point the environment provides.
- **Air-Gapped/Isolated:** covers both the disconnected and sovereign cloud regions that expose these same cloud mechanisms and the genuinely disconnected enclave, whose interior perimeters are held by the appliance activity.
- **Cyber-Physical System (OT/ICS):** excluded. An OT boundary is governed by the conduits IT/OT Zone and Conduit Segmentation authorizes and the command-layer inspection Industrial Protocol Filtering (DPI) performs rather than by a general-purpose perimeter firewall.

**Affected Components:**

- **Network Firewall:** the cloud-native firewall, the on-premises appliance pair, and the policies, URL filtering, and TLS inspection they carry.
- **Routing/Switching Fabric:** the peerings, user-defined routes, and site cabling that consolidate traffic onto that boundary, a value carried by Spoke Cloud Network Peering, Custom Routing Configuration, and On-Premises Perimeter Firewall Deployment rather than by the policy activities. Neither the Compute nor the Application/API parent is cited, because this outcome inspects the traffic reaching a workload or an application without configuring either. The workloads themselves are the subject of Network Micro Segmentation, and the application-layer request surface is that of the sibling Web Application Firewall.

**Security Impact:** High

#### NE-2.4.1: Hub and Spoke Cloud Network Topology

**Description:** Design a hub-and-spoke topology in which a central hub network hosts the shared firewall and security services and each workload spoke connects only through that hub, consolidating the program's external and inter-spoke connections to a single managed access point, and record the design in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the design dimension of the outcome's SC-7(3) (partial) mapping by establishing the single managed access point where Cloud-Native Firewall Deployment sits and which Firewall Policies and Filtering Rules control. It is documented in the CMP alongside the network topology records rather than deriving a separate plan.

It is Documentation rather than Technical because its output is the recorded topology design, while Spoke Cloud Network Peering and Custom Routing Configuration perform the plumbing that realizes it. It is event-driven because the topology is revised when the network architecture changes rather than on a fixed cadence.

#### NE-2.4.2: Spoke Cloud Network Peering

**Description:** Peer each workload spoke network to the hub so that spoke traffic transits the hub rather than reaching external or peer destinations directly, realizing the hub-and-spoke topology as concrete network peerings.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it is the topology plumbing that realizes the hub-and-spoke design Hub and Spoke Cloud Network Topology defines rather than a control obligation of its own. It is event-driven because peerings are added as spokes are onboarded rather than on a fixed cadence.

#### NE-2.4.3: Custom Routing Configuration

**Description:** Configure user-defined routes that force all spoke egress, ingress, and inter-spoke traffic through the hub firewall, leaving no path that bypasses the inspecting boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it steers traffic to the SC-7(3) consolidated access point and the SC-7(8) filtering proxy rather than establishing a control of its own. Without it, the hub firewall could be bypassed. It is event-driven because routes are revised as spokes and destinations change rather than on a fixed cadence.

#### NE-2.4.4: Cloud-Native Firewall Deployment

**Description:** Deploy the cloud-native firewall in the hub so that a managed, scalable boundary component sits at the consolidated access point and inspects every flow the routing steers to it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-7(3) (partial) mapping by placing the boundary-protection component at the single managed access point the topology consolidates traffic to. Its recurring cost is High rather than Moderate because a premium-tier cloud firewall is billed on deployment hours plus inspected throughput. Forcing every spoke's egress, ingress, and inter-spoke flow through it makes that throughput the whole estate's traffic volume, which is a standing budget line rather than a modest subscription.

It is the standing firewall appliance itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.4.5: On-Premises Perimeter Firewall Deployment

**Description:** Stand a redundant physical or virtual firewall pair at each on-premises and enclave perimeter, cable and route the site so that every flow leaving or entering the perimeter transits that pair with no alternate path around it, and fail the pair over without dropping the boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(3) (partial) mapping in the on-premises and isolated-enclave estate. It consolidates each site's external connections to a single managed access point exactly as the hub firewall does in cloud, though the consolidation comes from physical topology and routing rather than from peering and user-defined routes. It is the one activity in this outcome that makes a disconnected enclave's interior boundaries real. An enclave has no internet edge, but it still has perimeters between mission segments, between a laboratory and its production network, and between the program's enclave and any enclave it is authorized to exchange with. Each of those needs the same enforcement point. The rules this pair carries are the same ones Firewall Policies and Filtering Rules authors, while the device's own configuration settings are the responsibility of Network Infrastructure Device Hardening rather than of this deployment. Its one-time cost is High because the pair is bought per site with the interfaces, licensing, and rack and power provisioning behind it. It is the standing appliance itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.4.6: Firewall Policies and Filtering Rules

**Description:** Author the firewall's network and application rule collections that permit only the approved source, destination, port, and protocol combinations and deny all other traffic at the hub boundary, and document the resulting rule set in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the traffic-control dimension of the outcome's SC-7(3) (partial) mapping by expressing what may cross the consolidated access point. It builds on the approved firewall baseline that Network Centralization and Standardization's Firewall Standardization and Routing Management maintains under CM-2 rather than re-claiming that configuration-management control. It is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.4.7: HTTP/HTTPS Traffic URL Filtering

**Description:** Route outbound HTTP and HTTPS traffic through the firewall's filtering proxy and permit or deny each request by URL and site category, blocking access to disallowed and known-malicious web destinations.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(8) (partial) mapping by routing egress web traffic through the firewall's filtering proxy at the managed interface, so requests can be permitted or denied by URL and category. It is the standing content-filtering enforcement layer itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate. It is Level 2 because Firewall Policies and Filtering Rules meets the mandatory boundary-control obligation, while URL-level egress filtering strengthens that control.

#### NE-2.4.8: TLS Inspection Advanced Filtering

**Description:** Terminate and decrypt outbound TLS at the firewall, inspect the plaintext for policy violations and data exfiltration, and re-encrypt before forwarding, so that content filtering is not blind to encrypted traffic.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(10) (partial) mapping by decrypting otherwise-opaque TLS so the firewall can inspect content for exfiltration and policy violations before re-encrypting and forwarding it.

SC-8 is not claimed here because the activity terminates and inspects TLS rather than protecting it in transit. It is the standing inspection enforcement layer rather than a pipeline scan or gate, so it is not tagged Automate. It is Level 2 because it strengthens the mandatory boundary control that Firewall Policies and Filtering Rules provides.

### NE-2.5: DDoS Protection

**Description:** DDoS Protection defends the same boundary against volumetric and application-layer denial-of-service attacks, absorbing or filtering flood traffic before it exhausts the capacity of the services the program depends on, whether those face the public internet or only its own internal networks. Enable network-layer protection sized to absorb volumetric floods, engage application-layer protection against request-flood attacks on HTTP and HTTPS endpoints, and alert operators when denial-of-service activity is detected or under way, whether it arrives at the boundary or arises inside the environment. Additionally, bound what the program's own hosts and segments are able to emit so that the environment cannot become the source of a flood. It sits alongside Network Firewall at the perimeter, guarding availability where the firewall governs what may cross.

**NIST Control Mapping:**

- **SC-5 (partial):** claimed at the base for Application Layer DDoS Protection, which protects HTTP and HTTPS endpoints against request-flood denial-of-service events. That is the general protect-against-or-limit-the-effects intent the base control names, without matching the capacity-and-bandwidth mechanism of a specific enhancement. The base claim is one of three disjoint slices tracked together, all split by mechanism rather than by layer. This outcome defends availability against flood volume the program did not authorize and cannot attribute. The Artificial Intelligence domain's API Abuse Protection bounds what an authenticated, entitled caller may consume from a named inference endpoint. The sibling Web Application Firewall outcome's Bot Management and Request Rate Limiting bounds what an unauthenticated automated client may attempt against a web application at rates that never reach a flood threshold. That outcome filters application-layer exploit traffic, whereas this one is scoped to flood-based denial of service.
- **SC-5(1) (partial):** claimed for Outbound and Internal Flood Containment. The enhancement obliges a system to restrict the ability of individuals to launch denial-of-service attacks against other systems, and its own discussion names boundary-device protections against malicious egress and limits on excessive resource consumption as the mechanisms. Where the monitoring activity only detects a program host participating in an outbound flood, this activity restricts it. It is partial rather than full because containment bounds the rate and reach of what a compromised host can emit rather than removing the ability outright. It is also partial because the enhancement's attack-type assignment is scoped here to the volumetric, connection-exhaustion, and amplification classes a network control can act on. No other outcome claims the enhancement.
- **SC-5(2) (partial):** claimed for Network Layer DDoS Protection, cited at the enhancement level because absorbing volumetric layer-3 and layer-4 floods by managing capacity, bandwidth, and redundancy is precisely this enhancement's mechanism. It is not shared with any other outcome and remains cleanly this one's.
- **SC-5(3) (partial):** claimed for DDoS Protection Monitoring and Alerts, which employs monitoring tools to detect denial-of-service indicators and alert operators, and watches resource utilization to confirm sufficient headroom remains. That is exactly the enhancement's two-part detection obligation. The enhancement's first part names indicators of attacks directed against the system as well as attacks launched from it, so that activity watches both directions rather than inbound detections alone. It is likewise unshared and cleanly this outcome's.

**Deployment Type:**

- **Cloud, Hybrid:** the volumetric and application-layer mitigation services, the monitoring that watches them, and the egress and storm containment all apply wherever the program's public-facing and internal services run in a provider network.
- **On-Premises, Air-Gapped/Isolated:** included because denial of service is not solely an internet-facing problem. Internal resource exhaustion, broadcast and multicast storms, and a compromised internal host flooding a shared service degrade availability inside a disconnected enclave exactly as they do at a public edge. The mitigation for them is established practice rather than a cloud-only construct, namely on-premises appliance-based scrubbing where an edge exists, and internal rate limiting, detection, and alerting where none does. Network Layer DDoS Protection is the activity whose applicability is narrowest of the four, since an enclave with no public address space and no reachable upstream scrubbing service has no volumetric edge to protect. It falls back on the capacity and redundancy its own architecture provides, an exception noted in that activity's own guidance.
- **Cyber-Physical System (OT/ICS):** excluded. Availability protection for OT segments is delivered by the conduit-level flow and command controls IT/OT Zone and Conduit Segmentation and Industrial Protocol Filtering (DPI) hold rather than by a DoS-mitigation service.

**Affected Components:**

- **DDoS Protection:** the network- and application-layer mitigation services, the attack and utilization monitoring built on them, and the egress rate, storm-control, and source-address filtering this outcome configures.
- **Application/API:** the HTTP and HTTPS endpoints Application Layer DDoS Protection defends against the request floods that stay below the volumetric threshold.

**Security Impact:** Moderate, because its absence threatens availability rather than confidentiality or integrity, and at IL5 and above the designated access point in front of the enclave absorbs much of the volumetric threat.

#### NE-2.5.1: Network Layer DDoS Protection

**Description:** Enable network-layer (layer 3 and 4) DDoS protection on the program's public-facing address space and load balancers, sized with the capacity, bandwidth headroom, and redundancy to absorb volumetric floods without exhausting the protected services.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5(2) (partial) mapping by managing capacity, bandwidth, and redundancy to absorb volumetric layer-3 and layer-4 floods. Its applicability is narrower than the outcome's Deployment Type. An isolated enclave holds no public address space and can reach no upstream scrubbing service, so there the enhancement's capacity and redundancy obligation is met by the architecture's own headroom rather than by a mitigation subscription.

It is tagged Automate because the managed protection continuously detects volumetric attacks and triggers mitigation automatically, which replaces manual traffic scrubbing and response rather than being a one-time configuration.

#### NE-2.5.2: Application Layer DDoS Protection

**Description:** Engage application-layer DDoS protection on the program's HTTP and HTTPS endpoints to detect and rate-limit request-flood attacks that mimic legitimate traffic and would exhaust application resources below the volumetric threshold.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5 (partial) base mapping by protecting application endpoints against request-flood denial-of-service events that the network-layer capacity mechanism does not address.

It is tagged Automate because the protection automatically detects and rate-limits anomalous request patterns, which replaces manual intervention. It is Level 2 because Network Layer DDoS Protection meets the mandatory volumetric-protection obligation, while application-layer protection strengthens that defense against lower-rate, resource-exhausting attacks.

#### NE-2.5.3: DDoS Protection Monitoring and Alerts

**Description:** Monitor the DDoS mitigation service and the program's own network telemetry for inbound attack detections, protected-resource utilization, and signs of a denial-of-service condition arising inside the environment, such as internal resource exhaustion, broadcast and multicast storms, or a program host generating flood traffic toward an internal or external target, and alert operators on each so the response and availability impact can be tracked through to mitigation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5(3) (partial) mapping by employing monitoring tools to detect denial-of-service indicators and alert operators, while watching protected-resource utilization to confirm sufficient headroom remains. The enhancement names indicators of attacks directed against the system and of attacks launched from it, so the detection scope is deliberately bidirectional. For example, an internal host exhausting a shared service, a segment saturated by a broadcast storm, and a program host sourcing flood traffic outbound are each in scope alongside the mitigation service's inbound detections. That is what makes this activity meaningful in the on-premises and isolated environments the outcome's Deployment Type includes. However, detecting an outbound flood is not the same as preventing one, and the SC-5(1) restriction that would prevent it is recorded as a known gap in the outcome's guidance rather than claimed here.

It is tagged Automate because tool-driven detection and alerting replaces manual observation, and its alerts feed the Network Security Posture Dashboard that Network Visibility's Network Telemetry and Security Posture Visualization holds. It is Level 2 because the mitigation activities meet the mandatory protection obligation, while this monitoring strengthens assurance and response.

#### NE-2.5.4: Outbound and Internal Flood Containment

**Description:** Bound what the program's own hosts and segments can emit by applying egress rate limits and per-source connection ceilings at the boundary, enabling broadcast, multicast, and unknown-unicast storm control on access switches, and blocking spoofed source addresses at every point where the program's traffic leaves a segment.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5(1) (partial) mapping by restricting the ability of a compromised host or a hostile insider to launch a denial-of-service attack against another system. The enhancement's discussion describes this in terms of boundary-device protections against malicious egress and limits on excessive resource consumption. It is the enforcement counterpart to the outbound and internal indicators DDoS Protection Monitoring and Alerts already detects. It also gives this outcome substance in an isolated enclave, where there is no upstream scrubbing service to subscribe to and the availability threat is almost entirely internal. Examples include a storm on a shared segment, a runaway host, or a compromised workload saturating the link a mission service depends on. Source-address filtering is included because a spoofed source is what makes a program's own network usable for a reflected or amplified attack on someone else, which is the harm the enhancement is written about.

It is the standing rate and storm enforcement itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate. It is Level 2 because the inbound mitigation activities meet the mandatory protection obligations, while this containment addresses the direction those do not.

### NE-2.6: Web Application Firewall

**Description:** Web Application Firewall inspects the HTTP and HTTPS requests reaching the program's web-facing applications and rejects those carrying exploit payloads, such as SQL injection, cross-site scripting, and the rest of the OWASP Top 10 attack classes that operate at the application layer rather than the network or transport layer. Deploy the WAF service in front of each internet- and enclave-facing application endpoint, configure the managed and custom rule sets that decide which requests are malicious, set each policy to actively block rather than merely log, and attach the policy to the front-facing endpoints it protects. Additionally, stand the equivalent reverse-proxy enforcement point in front of the applications the program hosts on its own infrastructure, separate and throttle the automated clients that abuse an application without ever exploiting it, hold each exposed API to the schema it declares, and refuse traffic to any route the program's runtime interface inventory does not list. This is the application-layer inspection tier of the boundary, distinct from the sibling Network Firewall's network- and transport-layer filtering and from DDoS Protection's availability defense.

**NIST Control Mapping:**

- **SI-10 (partial):** claimed because a web application firewall checks the validity of the HTTP and HTTPS request inputs reaching each protected application, namely headers, query strings, cookies, and body, and rejects those matching known-malicious or malformed patterns. That is exactly SI-10's check-the-validity-of-information-inputs mechanism, applied at the network edge rather than inside application code. It is one of several slices of the base control tracked together across the framework, this one scoped to HTTP and HTTPS request filtering at the network edge. One other slice is the Application domain's API Security Testing for the pre-deployment verification of an application's own validation. Others are the Artificial Intelligence domain's Label Integrity Verification, Retraining Data Integrity Checks, and Input Validation for the label values, feedback records, and inference requests each checks, so the set splits by lifecycle position and by input class. The Identity domain's Single Sign on (SSO) holds a further slice for the validity checks it performs on a received assertion or token. The base is retained for that general edge-filtering scope because four of SI-10's six Rev 5 enhancements do not describe it. SI-10(1) through SI-10(4) address the manual override of automated validation, the review and resolution of input errors, predictable behavior on invalid input, and timing interactions, none of which is what a WAF policy does. The remaining two do bear on it and are each claimed below.
- **SI-10(5) (partial):** carried by API Protection Policy and Schema Validation, and the distinction that would otherwise leave it unclaimed is the distinction that supports it. A general web policy is a deny-list of known-malicious patterns applied to whatever a public client sends, which is not an approved-format posture. An API policy, however, holds requests to the operations, parameters, types, and value ranges the interface's own specification declares, which is exactly the restriction of inputs to approved formats the enhancement names. Rejecting requests that arrive from outside the registered client population is its trusted-sources half. It joins the enhancement's existing claimants as a fifth slice split by input class. The others are the Identity domain's Single Sign on (SSO) for received assertions and tokens and three Artificial Intelligence domain outcomes for the artifact, training-data, and inference input classes each constrains.
- **SI-10(6) (partial):** carried by WAF Policy Configurations and Custom Rules. The enhancement obliges a system to prevent untrusted data injections. The OWASP core rule set and custom rules that activity configures exist specifically to reject SQL injection, cross-site scripting, command injection, and the rest of the injection classes before they reach the application. That is the obligation named rather than approximated. Within this domain no other outcome claims the enhancement, though the Application domain's API Security Testing also claims it, and this claim is disjoint from the base claimed above. The base carries the malformed-and-malicious pattern checks the WAF performs across every request component, while the enhancement carries the injection-prevention subset within them.
- **SC-5 (partial):** claimed for Bot Management and Request Rate Limiting, a third disjoint slice of that base control. It is tracked together with the sibling DDoS Protection outcome, which absorbs anonymous flood volume, and the Artificial Intelligence domain's API Abuse Protection, which bounds an authenticated caller's consumption of an inference endpoint. What is bounded here is the automated, unauthenticated client that never reaches a flood threshold and never sends an exploit payload. Examples include the credential-stuffing, scraping, and enumeration traffic that is abusive by rate and repetition rather than by content.
- **CM-7(1) (partial):** claimed for API Gateway Runtime Policy Enforcement, which declines to route a request to any interface absent from the program's runtime interface inventory. That is the enhancement's disable-or-remove disposition applied to an undeclared application route, which stops being reachable the moment the gateway refuses it. This outcome becomes the fourth claimant of an enhancement three others already hold, and all four are tracked together. The Device and Infrastructure domain's Unapproved Service Usage Monitoring and Alerting enumerates running services on agentable hosts against the permitted-service policy. The sibling Network Management and Segmentation capability's Insecure Services and Protocols observes nonsecure protocols on the wire. The Application domain's Runtime API Inventory and Governance identifies the undeclared route and reaches the retire-or-govern determination on it. The first three are disjoint by surface, but the relationship with that last one is different in kind. It is a single obligation on a single surface split by function, with identification and the disposition decision there and enforcement here, so neither claim stands complete without the other and an assessor reads them as a pair. The split follows the mechanism rather than the paperwork. The gateway that already terminates every request is where a route can actually be refused, while the inventory that decides which routes should be refused belongs with the domain that fields the interfaces.
- **Declined:** SC-5(2) and SC-5(3) are not reached, since the capacity and bandwidth mechanism and the denial-of-service detection and headroom monitoring are cleanly the sibling DDoS Protection outcome's. The SC-7 base is deliberately not reopened. It is already independently held at three disjoint scopes in this domain, namely Network Macro Segmentation's IT topology, IT/OT Zone and Conduit Segmentation's OT zones, and Service Native Firewall Configurations' service edges. Its matching enhancements are also taken, with SC-7(5) held by Network Micro Segmentation and, as its second independent claimant, IT/OT Zone and Conduit Segmentation, and SC-7(8) held by Network Firewall. Nor is the host-level SI-3 malicious-code claim the Device and Infrastructure domain holds reopened, since WAF payload filtering is an application-layer boundary function distinct from host anti-malware. WAF Service Selection and WAF Policy and Service Endpoint Associations carry no independent citation because they deploy and attach the mechanism that WAF Policy Configurations and Custom Rules and WAF Policy Mode then enforce.

**Deployment Type:**

- **Cloud, Hybrid:** the four provider-service activities deploy, configure, mode, and attach a policy riding on a cloud front door, application gateway, or load balancer.
- **On-Premises:** included on the strength of On-Premises Reverse-Proxy WAF Deployment, which puts the same inspection in front of applications the program hosts on infrastructure it owns, using a reverse proxy and rule engine rather than a provider's edge service. A cloud-only footprint would read the mechanism as the control and leave a program running its mission web applications inside its own enclave with no application-layer inspection recorded at all. The four provider-service activities are narrower than the resulting union, while the policy content, blocking mode, bot, and API activities apply to whichever engine the environment provides.
- **Air-Gapped/Isolated:** covers both the disconnected and sovereign cloud regions that expose the same WAF services and the genuinely disconnected enclave the reverse-proxy activity serves. Bot Management and Request Rate Limiting is the activity narrowest there, since an enclave with a known, enumerated client population has little anonymous automated traffic to classify and falls back on the rate ceilings alone.
- **Cyber-Physical System (OT/ICS):** excluded. An OT operator interface is reached through the conduits IT/OT Zone and Conduit Segmentation authorizes rather than through a web edge.

**Affected Components:**

- **Web Application Firewall:** the inspection function this outcome deploys, populates with rules, sets to blocking mode, attaches to endpoints, and extends with bot, rate, and API policy.
- **Load Balancer/Reverse Proxy/API Gateway:** cited alongside it because the enforcement point is a gateway, front door, load-balancer frontend, or reverse proxy in every one of this outcome's deployment activities, and the WAF is the inspection function riding on it rather than the listener itself.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the program-written and vendor-supplied web applications the policies front, including the enclave's own ticketing, wiki, and console services On-Premises Reverse-Proxy WAF Deployment protects.
- **API/Interface Contract:** the declared schema API Protection Policy and Schema Validation holds requests to and the runtime interface record API Gateway Runtime Policy Enforcement admits against, a value applying to those two activities alone. These three sit below the Application/API parent, which the outcome reaches only in part. Nothing here touches an embedded third-party dependency, client-side code, a third-party runtime service, infrastructure-as-code, or the CI/CD pipeline, so those sub-values are excluded.

**Security Impact:** Moderate, since the secure coding, SAST, DAST, and API testing outcomes remove most exploitable flaws before release, leaving the WAF to filter what slips past them.

#### NE-2.6.1: WAF Service Selection

**Description:** Select and deploy the web application firewall service appropriate to each web-facing application's fronting resource (application gateway, load balancer, or content-delivery edge), so a policy-enforcement point exists in the request path ahead of the application.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it stands up the WAF enforcement point that WAF Policy Configurations and Custom Rules then populates with rules. It is event-driven because a WAF is deployed as each web-facing application is onboarded rather than on a fixed cadence.

#### NE-2.6.2: WAF Policy Configurations and Custom Rules

**Description:** Configure the managed rule sets, namely the provider's OWASP core rule set and known-exploit signatures, and author any application-specific custom rules so the WAF inspects each HTTP and HTTPS request and blocks SQL injection, cross-site scripting, and other application-layer exploit payloads, then document the resulting rule set and policy configuration in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries both of the outcome's SI-10 (partial) and SI-10(6) (partial) mappings. The base covers the input-validity checks it applies across every request component, including headers, query strings, cookies, and body alike. The enhancement covers the injection-prevention subset of those checks, since the OWASP core rule set and the custom rules written beside it exist to stop untrusted data being injected into a query, a page, or a shell before the application ever parses it.

It is the standing rule-enforcement layer itself rather than a pipeline-integrated scan or gate, following the sibling Network Firewall's Firewall Policies and Filtering Rules, so it is not tagged Automate.

#### NE-2.6.3: WAF Policy Mode

**Description:** Set each WAF policy to prevention mode, which actively blocks, once its rules have been tuned, and use detection-only mode solely as a temporary tuning stage so that in steady state malicious requests are rejected rather than merely logged.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SI-10 (partial) and SI-10(6) (partial) mappings alike, since it determines whether an input that fails validation is blocked or only recorded. Prevention mode is what makes the rule set an active reject rather than a passive log, and an injection rule left in detection-only mode prevents nothing. It is event-driven because a policy's mode is changed as rules move from tuning into enforcement rather than on a fixed cadence.

#### NE-2.6.4: WAF Policy and Service Endpoint Associations

**Description:** Associate each configured WAF policy with the specific front-facing service endpoints it protects, such as application gateway listeners, front-door routes, or load-balancer frontends, so every web-facing entry point is bound to an enforcing policy and none is left uncovered.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because it binds the SI-10 policy that WAF Policy Configurations and Custom Rules authors to the endpoints in the request path rather than establishing a control of its own. Without it, a configured policy would inspect no traffic. It is event-driven because associations are added as web-facing endpoints are onboarded rather than on a fixed cadence.

#### NE-2.6.5: On-Premises Reverse-Proxy WAF Deployment

**Description:** Place a reverse proxy running the program's web application firewall rule engine in front of each web application hosted on infrastructure the program owns, terminate client connections there so no request reaches the application server directly, and load it with the same rule content and blocking mode the provider-edge policies carry.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) and SI-10(6) (partial) mappings in the on-premises and disconnected estate. It performs the same request-component validity checks and injection prevention as the provider-edge policies, but against an enforcement point the program operates itself. It is why On-Premises appears in this outcome's Deployment Type and why Air-Gapped/Isolated means a real enclave rather than only a sovereign cloud region. An enclave's internal web applications, mission dashboards, ticketing and wiki services, and administrative consoles are reachable by every host on the enclave network. They are attacked by an adversary who has already gained a foothold there, which is the case a cloud-edge WAF was never positioned to cover. Rule content is not authored separately for it, since it uses the same managed and custom rule sets WAF Policy Configurations and Custom Rules maintains. Signature currency in a disconnected enclave depends on the same offline update path the program's other signature-driven controls use.

It is the standing enforcement point itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.6.6: Bot Management and Request Rate Limiting

**Description:** Classify the automated clients reaching each web application through the WAF's bot signatures, client fingerprinting, and challenge mechanisms, permit the automation the mission depends on through an explicit allow-list, and apply per-client and per-endpoint request rate ceilings that throttle or block the credential-stuffing, scraping, and enumeration traffic the rest of it generates.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5 (partial) mapping as the third disjoint slice of that base control. It bounds what an unauthenticated automated client may attempt rather than absorbing a flood or metering an entitled caller. The traffic it addresses is invisible to both of the other slices and to the outcome's own rule sets. For example, a credential-stuffing run sends perfectly well-formed requests at a volume no capacity control notices, and it is abusive only in aggregate. That is why rate and client classification, rather than payload inspection, are what stop it. The allow-list matters as much as the blocking, since search indexing, monitoring probes, and partner integrations are automation the program depends on. A bot policy tuned without them breaks the mission before it stops the adversary.

It is tagged Automate because the engine decides classification and throttling per request against continuously refreshed bot intelligence, which replaces any prospect of manual client review. It is Level 2 because the rule set and policy mode activities meet the mandatory input-validation obligations, while this bounds an abuse class those do not see.

#### NE-2.6.7: API Protection Policy and Schema Validation

**Description:** Load each exposed API's schema into the WAF as an API protection policy, reject requests whose operation, path, parameters, types, or value ranges fall outside what that schema declares, restrict the interface to its registered client population, enable the API-specific rule content covering broken object-level authorization, mass assignment, and the other abuse patterns generic web rules do not carry, and document the resulting API protection policy in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping, and it is the one place in this outcome where the posture is genuinely an allow-list. A schema states what a request is permitted to look like, so anything else is refused without a signature having to describe it first. That is the approved-format restriction the enhancement names, while confining the interface to its registered clients is its trusted-sources half. The activity depends on a schema being accurate. An interface whose specification has drifted from its implementation is therefore a defect for the Application domain's API inventory and testing outcomes to resolve rather than a reason to relax the policy. An undocumented API is outside this activity's reach until it is documented, and the sibling API Gateway Runtime Policy Enforcement closes that gap by refusing a route that carries no inventory record at all.

It contributes to the outcome's SI-10 (partial) and SI-10(6) (partial) claims as well, since its checks apply to the same request components. However, the enhancement claimed here is the one no other activity in this outcome supports.

It is the standing policy enforcement itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.6.8: API Gateway Runtime Policy Enforcement

**Description:** Admit only the routes recorded in the runtime interface inventory the Application domain's Runtime API Inventory and Governance maintains, apply each record's authentication, authorization, and rate-limiting policy to the traffic admitted, and refuse traffic to any route with no record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-7(1) (partial) mapping. It is the enforcement half of an obligation whose identification and disposition-decision half the Application domain's Runtime API Inventory and Governance holds. That outcome discovers the routes no schema declares and reaches the retire-or-govern determination on each. Default-deny at the gateway is what makes the determination take effect, since without it discovery produces a list that grows faster than anyone retires from it. The inventory is consumed as a cross-domain input rather than rebuilt here, so a route missing from it is a gap in this activity's coverage rather than a policy to be written twice, and the two claims are assessed as a pair. It also closes the reach limit the sibling API Protection Policy and Schema Validation records. A schema policy can only constrain an interface that published a schema, whereas an undeclared route is refused here on the absence of a record rather than on the content of a request. Roll out in observe-then-enforce order, running the policy in report mode long enough to find the legitimate routes the inventory is missing. A default-deny switched on against an incomplete inventory takes production down and teaches the program to leave it off. Policies are expressed through the engine the Application domain's Policy-as-Code Evaluation deploys rather than as gateway-specific configuration, which keeps one statement of the rule rather than one per gateway. No AC-3 or AC-6 claim is opened for the policy the gateway applies, because it enforces the authorization the Identity domain establishes rather than establishing any of it. Likewise, no further SC-5 claim is opened for the rate ceilings a record specifies, since the sibling Bot Management and Request Rate Limiting already carries this outcome's slice of that base.

It is Level 2 because the mandatory obligation is that undeclared interfaces be found and dispositioned, which the Application domain's discovery and enrichment activities satisfy, while enforcement is what makes their recurrence structurally difficult. An application reached without a gateway or reverse proxy in front of it records that architectural fact rather than leaving the activity open.

It is tagged Automate because the admission decision is evaluated by the gateway on every request against the inventory rather than by a person reviewing routes.

### NE-2.7: Secure Remote Access

**Description:** Secure Remote Access establishes the mediated, monitored paths by which legitimate human operators reach the internal environment from outside it, without exposing internal systems directly to the operator's own endpoint or to the public network. Provide a private access broker rather than public RDP or SSH, manage the keys and certificates that authenticate those sessions, and interpose an isolated virtual desktop or a clientless browser session so the user endpoint never joins the internal network directly. Monitor and alert on the resulting sessions, and open a target host's port only for the window an approved request requires. This is the human-access concern of the boundary, covering administrators, remote workers, and third-party support personnel, and it is distinct from the machine-traffic filtering the firewall, WAF, and DDoS outcomes perform.

**NIST Control Mapping:**

- **AC-17 (partial):** claimed at the base for Virtual Desktop Isolation and Browser Based Access. Each is a distinct authorized type of remote access whose usage restrictions and configuration requirements must be established, documented, and authorized before connections are allowed, which is exactly AC-17 base's per-type obligation. This outcome is the Network and Environment domain's owner of the general remote-access control fabric, which the narrower, case-bound access outcomes elsewhere in the framework defer to.
- **AC-17(1) (partial):** claimed for Virtual Desktop Monitoring and Alerting, which employs automated mechanisms to monitor and control remote-access sessions. This is the general remote-access-session monitoring fabric, an independent partial claim disjoint in scope from the Identity domain's Access Process for Third-Party Support. That outcome's Vendor Support Access Monitoring and Audit Logging activity cites AC-17(1) partial only for the narrower, case-bound population of vendor support sessions. The two claims cover disjoint session populations under the same enhancement, and neither reopens the other. OT/Legacy Scheduled Maintenance-Window Access (Privileged Access Management) draws on AC-17 as background for its own session-recording activity but does not itself cite AC-17 in its NIST Control Mapping, so it is not a co-claimant here.
- **AC-17(2) (partial):** claimed for Remote Access Key Management, which manages the keys and certificates that establish the encrypted remote-access sessions. The key lifecycle itself, namely generation, rotation, and revocation, is governed by the Key Management Plan (KMP) rather than restated here.
- **AC-17(3) (partial):** claimed for Private Remote Access. It is cited at the enhancement level because routing all remote access through a private broker instead of publicly exposed RDP or SSH is precisely the managed-access-control-point mechanism, which is more specific than the base's general intent. Authorized Cloud Access Point Integration holds the cloud enclave's management-path slice, and the two are tracked together.
- **AC-17(9) (full):** claimed for Remote Session Disconnect Capability and maps onto that activity outright. The enhancement asks for the capability to disconnect or disable remote access within a defined time period and asks for nothing further, so building the capability and fixing the period is the whole of it. No other outcome claims the enhancement.
- **SC-7(7) (full):** claimed for Split Tunneling Prevention on the same reading. The enhancement obliges a system to prevent split tunneling for remote devices unless the split tunnel is securely provisioned using defined safeguards, which is exactly a prohibition plus the enumerated exception conditions that activity establishes. No other outcome claims it either. It does not reopen the SC-7 base held independently at three disjoint scopes in this domain, because its subject is the remote device's own connectivity rather than a boundary the program operates.
- **CM-7 (partial):** claimed at the base for JIT Network Port Access, whose time-bound opening and automatic closing of a specific host port is a distinct least-functionality dimension. It differs from the standing permitted-service policy the Device and Infrastructure domain's Policy Service Restrictions governs and from the boundary-registration scope the Ports, Protocols, and Services Matrix (PPSM) outcome holds under CM-7(3). It is one of this domain's two claims on the CM-7 base. The other is Platform Service Network Integration's Service Communication Configuration, which covers the communication a provider-managed service is permitted once it sits inside the program's network. That scope has nothing to do with opening a host's own port for a session. This claim reopens neither the enhancement-level program-execution and allowlisting claims Execution and Device Control holds nor the CM-7(1) claims held elsewhere.
- **SC-10 (full):** carried by Idle Network Connection Termination, which terminates the network connection associated with a communications session at its end or after a defined period of inactivity. No other outcome in the framework claims this control.
- **Declined:** AC-17(4) is deliberately not claimed here, because privileged remote actions are governed by the Identity domain's Privileged Credential Vaulting and Session Brokering rather than by this network-path outcome.

**Deployment Type:**

- **Cloud, Hybrid:** the private broker, its session keys and certificates, the virtual-desktop and browser access types, the session monitoring, the split-tunnel prohibition, and the disconnect capability all mediate externally-originated operator sessions into the program's provider-hosted environments.
- **On-Premises:** included because virtual-desktop and private-broker access apply to on-premises target systems just as they do to cloud-hosted ones.
- **Air-Gapped/Isolated:** included solely for JIT Network Port Access, whose broker runs inside the environment and governs whether a target host's own port is listening rather than mediating an externally-originated session. The outcome's remaining activities all govern an externally-originated remote session, so they do not apply in an isolated enclave, which has no routine external connectivity for one to traverse. That narrower applicability is the exception recorded here.
- **Cyber-Physical System (OT/ICS):** excluded. Remote maintenance of OT and legacy equipment rides the escorted, window-bound path of the Identity domain's OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Remote Access/VPN Gateway:** the private broker and the client configuration Split Tunneling Prevention and Remote Session Disconnect Capability act on.
- **Virtual Desktop Infrastructure (VDI):** the isolated desktop tier and the clientless browser session offered beside it.
- **Virtual Machine/Server:** the target hosts whose own listening ports Private Remote Access removes from public exposure and JIT Network Port Access opens for a bounded window. Compute is cited at that sub-value rather than at the parent because no activity here reaches a container, an orchestration control plane, a serverless service, cryptographic hardware, or an account boundary.
- **Identity Platform:** kept at the parent level because the operator population, the session credentials Remote Access Key Management enrolls, and the authorization the broker applies span several of its sub-values rather than concentrating in one.

**Security Impact:** High

#### NE-2.7.1: Private Remote Access

**Description:** Stand up a private remote-access broker, such as a bastion or private-link-fronted jump service, as the single managed access control point for administrative and remote-worker access, and remove any publicly exposed RDP or SSH so no internal system is reachable directly from the internet.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(3) (partial) mapping by funneling remote access through a managed access control point instead of publicly exposed listeners. It is the standing broker itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.7.2: JIT Network Port Access

**Description:** Implement time-bound, just-in-time opening of specific host ports and services only when an authenticated, approved request requires them, closing them automatically when the access window expires, and document the JIT eligibility and approval criteria in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Time-bound, just-in-time opening of a specific host port is this activity's least-functionality slice, and it carries the outcome's CM-7 (partial) claim at the base. Closing host ports by default and opening one only for the duration of an authenticated, approved request is a distinct dimension of least functionality. It differs from the standing permitted-service policy that Policy Service Restrictions (Configuration Policy Orchestration, Device and Infrastructure) governs. This is similar in spirit to how that domain's Secure Resource Provisioning holds the apply dimension of CM-6(1) while its baseline capability holds the manage-and-verify dimension of the same control. It is cited at the CM-7 base rather than an enhancement because per-session, time-bound port access is the base control's least-functionality intent applied dynamically rather than any one enhancement's mechanism. It opens no AC-17-family claim of its own. Mediating, authenticating, and monitoring the operator's session is what this outcome's other activities do, whereas the heading's host-port scoping marks this one as governing only whether the target host is listening at the moment a session arrives. It is Level 2 as an advanced reduction of standing exposure above the mandatory service-restriction floor, and it is the one activity here that also applies inside an isolated enclave. It is tagged Automate because the just-in-time broker grants and revokes the port automatically on request and expiry rather than through manual firewall changes.

#### NE-2.7.3: Remote Access Key Management

**Description:** Manage the SSH keys, client certificates, and other credentials that authenticate remote-access sessions, enrolling them into the program's secret store and binding their generation, rotation, and revocation to the Key Management Plan (KMP).

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(2) (partial) mapping by ensuring the keys and certificates that protect remote-session confidentiality and integrity are managed rather than static or shared. The governing lifecycle policy, covering algorithms, rotation intervals, and revocation triggers, is documented in the KMP rather than duplicated here. It is event-driven because keys and certificates are enrolled and revoked as operators and access paths change rather than on a fixed cadence.

#### NE-2.7.4: Virtual Desktop Isolation

**Description:** Provision a virtual desktop infrastructure (VDI) tier that remote operators connect into, so the internal network is reached only from the managed virtual desktop and never directly from the operator's own potentially untrusted endpoint, and document its usage restrictions and connection requirements as an authorized remote-access type.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Extensive; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AC-17 (partial) base mapping by establishing the isolated virtual desktop as a documented, authorized type of remote access whose configuration keeps the user endpoint off the internal network. Its cost sits above the rest of this outcome in both columns for two reasons. First, standing up a virtual desktop tier for the remote workforce is a platform acquisition sized to the concurrent-session count, with the host capacity, brokering, and profile storage behind it. Second, it carries per-seat desktop and application licensing that continues for as long as the tier does.

It is event-driven because the VDI tier and its access requirements are revised as the remote-workforce footprint changes rather than on a fixed cadence.

#### NE-2.7.5: Browser Based Access

**Description:** Offer a clientless, browser-based access option for lower-assurance or unmanaged-endpoint scenarios where a full VDI or installed client is not warranted, and document its permitted scope and connection requirements as a separate authorized remote-access type.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AC-17 (partial) base mapping as a second documented, authorized remote-access type. It differs from Virtual Desktop Isolation in that access is mediated entirely through the browser with no installed client. It is Level 2 because Virtual Desktop Isolation meets the mandatory isolated-access obligation, while clientless browser access strengthens coverage for scenarios a full virtual desktop does not fit. It is event-driven for the same onboarding-driven reason.

#### NE-2.7.6: Virtual Desktop Monitoring and Alerting

**Description:** Monitor the remote-access and virtual-desktop sessions for connection activity, anomalous behavior, and policy violations, and alert operators so active remote sessions are observable while under way and reviewable afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(1) (partial) mapping by employing automated mechanisms to monitor and control remote-access sessions. It is the general remote-session monitoring fabric that the Identity domain's per-case vendor-session monitoring defers to.

It is tagged Automate because tool-driven session monitoring and alerting replaces manual observation. It is Level 2 because the private-broker and isolation activities meet the mandatory access-mediation obligations, while this monitoring strengthens assurance over the sessions.

#### NE-2.7.7: Split Tunneling Prevention

**Description:** Prevent a remote device from holding a connection into the program's environment and a route to any other network at the same time, enforcing full-tunnel routing on every remote-access client, and permit an exception only where a specific split is securely provisioned under safeguards documented in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(7) (full) mapping. The enhancement supports a complete claim because it asks for a prohibition and the conditions under which the prohibition may be relaxed, and this activity establishes both. It is worth enforcing rather than assuming because a split-tunneled endpoint is a bridge. It is simultaneously inside the program's environment and on a network the program neither sees nor controls. That puts an uninspected egress path around every boundary control this domain builds and gives an adversary on the remote network a route in. Where an exception is genuinely required, the permitted destinations are enumerated rather than expressed as a general exclusion. Local printing and a bandwidth-constrained conferencing service are the usual cases.

It is the standing client configuration itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.7.8: Remote Session Disconnect Capability

**Description:** Build and exercise the capability to disconnect or disable remote access, for a single session or for the whole remote-access path at once, within the time period the program defines, and document that period together with the roles authorized to invoke the disconnect in the IRP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(9) (full) mapping, since the enhancement asks for the capability and a defined period and nothing beyond them. It is the enforcement end of the monitoring Virtual Desktop Monitoring and Alerting performs, because a detected hostile session is only contained if someone can actually end it. It is deliberately built at two granularities. The first is a single session, which is what an incident responder needs. The second is the entire remote-access path, which is what the program needs when the broker itself is implicated. It is documented in the IRP rather than the CMP because invoking it is an incident-response action and the responders who invoke it work from that plan. It is Periodic (Annual) because the capability is exercised on a recurring test rather than left to be discovered during an incident.

It is not tagged Automate because the disconnect is a deliberate human decision rather than an automated response, which is what distinguishes it from the session-termination enhancements the framework holds elsewhere.

#### NE-2.7.9: Idle Network Connection Termination

**Description:** Terminate the network connection behind a remote or management session when the session ends or after a defined period of inactivity, at the gateway or broker that terminates the connection rather than relying on the client to close it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-10 (full) mapping. It is distinct from the sibling Remote Session Disconnect Capability, which lets an operator cut a session on demand. It is also distinct from the Identity domain's session termination, which ends the logical session. Instead, it closes the case of an abandoned VPN or management tunnel whose application session has ended.

### NE-2.8: Telemetry, Tracking, and Command (TT&C) Link Security

**Description:** Telemetry, Tracking, and Command (TT&C) Link Security protects the RF space data link between the ground segment and a fielded spacecraft, which is the one channel in a space vehicle program that reaches directly into a physical platform without crossing the terrestrial network boundaries the rest of this domain defends. Authenticate and encrypt the command uplink and the telemetry downlink under the CCSDS Space Data Link Security Protocol, so the spacecraft executes only commands from an authenticated ground segment and ground trusts its telemetry as genuinely sourced from its own vehicle. Additionally, monitor the link's own signal-quality indicators for the degradation pattern a jamming, spoofing, or interference event produces. This link is the boundary capability's command-and-control channel onto a cyber-physical platform beyond the reach of every other mechanism it builds, distinct from the ground segment's own IT access paths, which the sibling Secure Remote Access outcome already governs.

**NIST Control Mapping:**

- **IA-3(1) (partial):** claimed for Command Uplink Authentication and Encryption and Telemetry Downlink Authentication and Integrity Protection together. It is cited at the enhancement level because of how the CCSDS Space Data Link Security Protocol works. It authenticates the ground segment to the spacecraft and the spacecraft to ground using a cryptographically based mechanism before either accepts a command or telemetry frame from the other. That is exactly the enhancement's bidirectional, cryptographically based device authentication, and it is more specific than the base control's general identify-and-authenticate intent. IA-3(1) already has one claimant in this framework, the Identity domain's OT/Legacy Device Identity Controls. Its Gateway-Based Credential Proxying and Constrained-Device Certificate Lifecycle Management activities hold the enhancement for terrestrial OT and legacy devices reachable on the program's own network that authenticate through a proxied gateway credential or a constrained certificate. This is a second, disjoint slice split by channel, namely the cryptographic authentication of command and telemetry frames carried over the RF space data link to a spacecraft that never joins the program's terrestrial network at all. It is likewise disjoint from the IA-3 base claim the Network and Environment domain's Network Access Control (NAC/802.1X) holds for 802.1X and fallback admission of a device onto the program's wired network. This outcome has no equivalent of that admission decision, since there is no port or segment for a spacecraft to join.
- **SC-8 (partial), SC-8(1) (partial):** claimed for the confidentiality and integrity of the uplink and downlink those same two activities protect. This is a third disjoint slice of a pair already split twice in this framework. The Data domain's TLS Encryption Enforcement holds it for the sessions applications and clients open against data services, and that domain's Secure File Transfer and Management Protocols holds it for the file-transfer and interactive-management protocol surface. All three slices are tracked together, and none is independently sufficient. This slice is disjoint by channel from both, since the RF space data link is neither a TLS session over an IP network nor an SSH- or FTP-family protocol. Its confidentiality and integrity are protected by the SDLS authenticated-encryption transform rather than by either mechanism the other two claims cite.
- **SC-5(3) (partial):** claimed for Link-Anomaly and Jamming-Indicator Monitoring and Alerting, a second slice of an enhancement the Network and Environment domain's DDoS Protection already holds one of. That outcome's DDoS Protection Monitoring and Alerts watches the mitigation service and the program's own network telemetry for volumetric and internally-sourced flood indicators. This activity instead watches the ground receiver's own signal-quality telemetry for the degradation pattern a jamming, spoofing, or interference event produces. That telemetry includes carrier lock status, bit error rate, signal-to-noise ratio, and frame-acceptance and frame-reject counts. That is a disjoint channel and a disjoint indicator set from anything a network-layer DDoS mitigation service observes. What is claimed is only the cybersecurity detection-and-alert layer sitting on top of the physical engineering. RF-layer anti-jam engineering, frequency-hopping and spread-spectrum waveform design, antenna directionality, and link budget engineering that would defeat or resist jamming at the physical layer are deliberately out of scope. That work is a physical and RF systems engineering discipline belonging to the Program Protection Plan rather than to a PMO ISSE's architecture-design scope, and no SABER outcome performs it. The Manage pillar's Hardware and Firmware Provenance Verification draws the same boundary when it declines SR-9(1) anti-tamper engineering as developmental program protection engineering.
- **SC-40 (partial):** the only claim of the control in the framework, for protecting the RF space data link against signal parameter attacks. Command Uplink Authentication and Encryption and Telemetry Downlink Authentication and Integrity Protection defeat imitative and spoofed signals, and Link-Anomaly and Jamming-Indicator Monitoring and Alerting detects interference. It is partial because waveform-level protections such as spread spectrum and frequency hopping are properties of the radio design rather than of anything this outcome configures.
- **Declined:** the IA-3 base is not separately claimed alongside the enhancement, because the whole of this outcome's device-authentication scope, in both directions, is the cryptographically based mechanism the enhancement names. No residual scope is left for the base to carry. SC-8(2) is not claimed, since the program has no requirement to preserve confidentiality across a link outage rather than simply re-establishing protection when the link returns. SC-8(3) and SC-8(4) address protecting message externals and concealing communication patterns, neither of which this outcome, or any other in the framework, implements. SC-5(2), the capacity-and-bandwidth absorption mechanism, and SC-5(1), the restriction on a program's own hosts launching a denial-of-service attack outward, are both declined. What threatens link availability is RF interference arriving at the space segment or the ground receiver, not a volumetric flood the program's own infrastructure could absorb or a compromised host of the program's own emitting one. Thus, neither enhancement's mechanism describes this population. The SC-5 base is likewise not claimed, since nothing in this outcome protects against or limits the effects of a denial-of-service condition by a mechanism the base's general intent would capture and the enhancement does not. What this outcome claims is confined to detecting and alerting on the indicator, which SC-5(3) already names precisely. AC-17 is deliberately not reopened, because the Network and Environment domain's Secure Remote Access already governs the human-operator access path by which mission controllers and administrators reach ground segment IT systems. That path, not the RF link to the spacecraft, is where AC-17's remote-access-mediation concept applies. A ground station or mission control access-hardening activity was considered for this outcome and dropped. Operator access to ground segment IT infrastructure has nothing locally distinct to define once Secure Remote Access's private broker, session monitoring, and disconnect capability are named. That dependency is therefore recorded in prose rather than carried as a placeholder activity of its own. SC-12, SC-13, and SC-28(3) are deliberately not claimed, because the requirements-determination, algorithm-baseline, and hardware-root-of-trust obligations behind the SDLS keys the uplink and downlink activities operate under belong to the Data domain's Cryptographic Management capability. Its Key Management Policies and Infrastructure, Approved Cryptographic Algorithm/Protocol Baseline Enforcement, and HSM and Hardware Root-of-Trust Management already hold them. This outcome consumes that infrastructure for its onboard and ground-side key material rather than re-deriving it, which is the same allocation every other domain in this framework makes to that capability.

**Deployment Type:**

- **On-Premises:** the ground station's antenna and receiver equipment, where the SDLS cryptographic endpoint terminates on the ground side, is physical facility infrastructure the program or its contractor operates directly rather than a cloud-hosted service.
- **Cyber-Physical System (OT/ICS):** the spacecraft itself is the system the schema's own Deployment Type definition names as an example of that category. All three activities apply uniformly to both included environments, so no narrower exception is recorded.
- **Cloud, Hybrid:** excluded. A mission operations center's planning, scheduling, and telemetry-archival software may well run in a commercial or Government cloud. However, that is the ground segment's IT posture, which the Device and Infrastructure and Network and Environment domains' cloud-scoped outcomes already govern. The specific mechanisms this outcome defines, namely frame-level authentication, encryption, and link-quality monitoring, execute at the RF terminal rather than in that cloud-hosted software layer.
- **Air-Gapped/Isolated:** excluded, because that deployment type is defined by the absence of routine external connectivity. A TT&C link is, by design, the program's routine external connectivity to its own spacecraft, so the two concepts do not describe the same system.

**Affected Components:**

- **OT/ICS Device:** cited at the parent level rather than at its Industrial Controller/SCADA sub-value, since a spacecraft bus and flight computer are not the PLC, RTU, sensor, HMI, engineering workstation, or historian class that sub-value's examples name. Forcing that sub-value onto a space vehicle would misdescribe the population rather than clarify it, and the taxonomy's own OT/ICS Device definition already names an aerial or space vehicle as an example of the parent category.
- **Network Infrastructure:** likewise cited at the parent level, since no existing sub-value describes a ground station's space-data-link antenna and receiver terminal. Remote Access/VPN Gateway names the entry point mediating a remote user's or third party's access, and Wireless/RF Infrastructure names wireless access points, controllers, and the RF monitoring that watches for unauthorized terrestrial transmitters. As a result, no sub-value is forced onto a component class the taxonomy does not yet name.
- **Cryptographic Hardware/HSM:** the onboard and ground-side hardware holding the SDLS key material the uplink and downlink activities operate under. It is the physical component whose provisioning, generation, and rotation the Data domain's Cryptographic Management capability governs, which is why Compute is cited at this sub-value rather than at the parent.

**Security Impact:** High, because an unauthenticated command uplink is an uncompensated path to unauthorized control of a physical spacecraft. No other mechanism in this framework, or in the program's terrestrial security architecture, reaches the RF link to compensate for its absence.

#### NE-2.8.1: Command Uplink Authentication and Encryption (CCSDS SDLS)

**Description:** Deploy the CCSDS Space Data Link Security Protocol on the command uplink so the spacecraft cryptographically authenticates each command frame's origin and rejects any frame not authenticated as arriving from an authorized ground segment, and encrypt the uplink's content under the algorithm baseline the Cryptographic Management capability approves.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the ground-to-spacecraft dimension of the outcome's IA-3(1) (partial) mapping. That is the cryptographically based authentication that lets the spacecraft refuse a command frame not proven to originate from the authenticated ground segment. It also carries the uplink half of the outcome's SC-8 and SC-8(1) (partial) mappings by protecting the command content's confidentiality and integrity under the SDLS authenticated-encryption transform. An unauthenticated command uplink is the single highest-consequence gap this outcome closes. A spacecraft that executes any frame arriving on its command frequency is fully commandable by whoever can reach that frequency. That is why this activity is rated at the top of the outcome's effort, cost, and timeline scales. The cryptographic material and the frame-processing logic it depends on are typically built into the spacecraft's flight software and ground command system before launch. As a result, a program that did not plan for it at that stage faces a costly retrofit rather than a configuration change.

It is the standing cryptographic enforcement mechanism itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.8.2: Telemetry Downlink Authentication and Integrity Protection (CCSDS SDLS)

**Description:** Apply the CCSDS Space Data Link Security Protocol to the telemetry downlink so ground authenticates each telemetry frame as genuinely sourced from its own spacecraft and detects any frame altered or injected in transit, and encrypt downlink content whose sensitivity warrants confidentiality under the same approved algorithm baseline the uplink uses.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the spacecraft-to-ground dimension of the outcome's IA-3(1) (partial) mapping and the downlink half of its SC-8 and SC-8(1) (partial) mappings. It is the counterpart to Command Uplink Authentication and Encryption's ground-to-spacecraft direction. Its consequence differs in kind from the uplink's rather than being smaller. A spoofed or altered downlink does not hand an adversary control of the vehicle. However, it feeds false data into ground's health monitoring, attitude and orbit determination, and mission-planning decisions, which can drive an operator into a command decision a genuine anomaly would not have warranted. Authenticating the source of telemetry therefore protects the integrity of every decision ground makes from it. It shares the uplink activity's cost and timeline profile because the two are typically engineered and qualified together as one SDLS implementation spanning both link directions. It is likewise the standing cryptographic enforcement mechanism itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-2.8.3: Link-Anomaly and Jamming-Indicator Monitoring and Alerting

**Description:** Monitor the ground receiver's signal-quality telemetry, including carrier lock status, bit error rate, signal-to-noise ratio, and frame-acceptance and frame-reject counts, for the degradation pattern a jamming, spoofing, or interference event produces, and alert operators when an indicator crosses its defined threshold so a link-availability event is investigated as a potential security incident rather than dismissed as routine RF variation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5(3) (partial) mapping by employing monitoring tools against the ground receiver's own signal-quality indicators to detect a denial-of-service condition on the space link and alert operators. Its channel and indicator set are disjoint from the network-layer flood telemetry that the sibling Network and Environment domain's DDoS Protection Monitoring and Alerts watches. It detects rather than defeats. The RF-layer engineering that would resist or defeat jamming at the waveform level is out of this outcome's scope entirely, since the outcome level declines it as physical and RF systems engineering belonging to the Program Protection Plan. What this activity contributes is the cybersecurity observation that turns a degraded link into a tracked security event with an owner and a response rather than an unexplained outage.

It is tagged Automate because continuous, tool-driven comparison of live signal-quality telemetry against defined thresholds replaces manual monitoring of link status. It is Level 2 because the uplink and downlink activities meet the mandatory authentication and encryption obligations, while this monitoring strengthens the program's ability to detect and respond to an availability event affecting either.

### NE-2.9: Unidirectional Gateways

**Description:** Unidirectional Gateways enforce strictly one-way data movement across the IT/OT boundary using hardware data diodes, whose physics permit transmission in a single direction and make return traffic impossible, a stronger guarantee than a firewall rule that could be misconfigured or bypassed. Identify where each diode must sit on the boundary, deploy the diode hardware, define the specific data and protocols permitted to cross in the sanctioned direction, and monitor the gateway's own health and integrity. This is the transfer mechanism used wherever data must leave a protected environment but nothing may flow back into it, and it applies on the same terms to an isolated enclave that has to export its telemetry without accepting a return path. It is named for the IT/OT boundary it most often sits on, where it complements the zone-and-conduit boundaries IT/OT Zone and Conduit Segmentation draws inside the OT estate.

**NIST Control Mapping:**

- **AC-4(21) (partial):** claimed because a hardware data diode accomplishes a required separation of information flows by physical means, permitting transmission in one direction and making the reverse flow electrically impossible. That is exactly the enhancement's separate-information-flows mechanism. Data Diode/Gateway Hardware Deployment provides the physical separation itself, and Allowed Data Flow/Protocol Definition specifies the required separations by information type that the diode enforces, so the two carry the mechanism and definition dimensions of the single claim. One-Way Enclave Telemetry and Audit Export extends that same claim to a second boundary rather than opening a new one. The heading's IT/OT qualifier names the mechanism's most common application rather than its only sound one. An isolated or higher-classification enclave that must deliver its audit records and sensor telemetry to a monitoring enclave, and must accept nothing in return, presents the identical required separation of information flows by physical means. A diode is the same answer to it. The enhancement is cited rather than the AC-4 base because physical one-way separation is precisely AC-4(21)'s mechanism, more specific than the base's general flow-enforcement intent. No other outcome claims AC-4(21), and the claim deliberately does not reopen the AC-4 base already held independently by Network Micro Segmentation for IT workload flows and IT/OT Zone and Conduit Segmentation for OT conduit flows. This keeps the diode's physical-separation guarantee distinct from those rule-based flow controls. It is distinct in the other direction too, from the sibling Cross Domain Solution (CDS) Transfer Procedures outcome. That outcome mediates data whose sensitivity is the boundary and inspects, judges, and can pass content in either direction, whereas this one guarantees a direction and inspects nothing.
- **Declined:** Gateway Placement and Boundary Identification carries no independent citation because it is the boundary-design foundation the hardware deployment then physically enforces rather than a control of its own. Gateway Health and Integrity Monitoring carries none either, because its observation is passive and consistent with the framework's other OT observation paths, confirming the diode continues to operate as designed rather than standing up a new monitoring control.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** data diodes are physical boundary hardware sited on those estates, whether the boundary carrying them is the IT/OT one or the export path out of an isolated enclave.
- **Cloud, Hybrid:** excluded, because there is no cloud-hosted equivalent of a one-way hardware diode, matching IT/OT Zone and Conduit Segmentation's OT-scoped footprint.

**Affected Components:**

- **Cross-Domain/Boundary Transfer:** the diode itself and the permitted one-way flows defined across it.
- **OT/ICS Device:** cited at the parent level for the control and legacy estate whose telemetry leaves through the gateway.
- **Virtual Machine/Server:** the transmit-side and receive-side proxy tier that reassembles the protocols crossing the diode and, in One-Way Enclave Telemetry and Audit Export, buffers, sequences, and replays the exported records. Compute is cited at that sub-value rather than at the parent because no container, orchestration control plane, serverless service, cryptographic hardware, or account boundary is in scope here.

**Security Impact:** Moderate, since a stateful firewall rule still enforces direction on the same boundary, and the diode adds a physical guarantee against that rule being misconfigured or bypassed.

#### NE-2.9.1: Gateway Placement and Boundary Identification

**Description:** Identify each point on the IT/OT boundary where telemetry must leave a control environment while no return path may exist, specify the placement of a unidirectional gateway at each such point, and document the boundary and its required data direction in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation because it is the boundary-design foundation that Data Diode/Gateway Hardware Deployment then physically enforces. It is documented in the CMP alongside the OT zone-and-conduit records rather than deriving a separate plan.

It is Documentation rather than Technical because it produces the recorded boundary and direction map that the hardware deployment is executed from, and it enforces nothing itself. It is event-driven because boundary placements are revised as the OT architecture changes rather than on a fixed cadence.

#### NE-2.9.2: Data Diode/Gateway Hardware Deployment

**Description:** Deploy the data diode or unidirectional gateway hardware at each identified boundary point so that data is transmitted in the single sanctioned direction and return traffic is physically impossible rather than merely rule-restricted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Extensive; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the physical-separation dimension of the outcome's AC-4(21) (partial) mapping by providing the hardware that separates information flows by physical means, so the reverse direction is electrically impossible. Its one-time cost is Extensive because a diode is purpose-built hardware bought per boundary, not a license applied across them. Each installation also carries the transmit-side and receive-side proxy tier that reassembles the protocols crossing it, which puts a multi-boundary deployment into program-level capital planning rather than a single procurement.

It is the standing diode hardware itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate. It is event-driven because diodes are installed as boundary points are identified rather than on a fixed cadence.

#### NE-2.9.3: Allowed Data Flow/Protocol Definition

**Description:** Define the specific data types, files, and protocols permitted to traverse the gateway in the sanctioned direction, deny everything else, record the permitted one-way flows as the required information-type separations the diode enforces, and document the definition in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the definition dimension of the outcome's AC-4(21) (partial) mapping, specifying the required separations by information type that the deployed diode physically enforces.

It is Documentation rather than Technical because the permitted-flow list is a recorded specification the diode and its proxies are configured from, while the hardware rather than this activity delivers the denial of everything else. It is event-driven because the permitted one-way flows are revised as the telemetry a control environment must export changes rather than on a fixed cadence.

#### NE-2.9.4: Gateway Health and Integrity Monitoring

**Description:** Monitor each unidirectional gateway's operational health and hardware integrity from the receiving side, and alert operators if a diode fails, degrades, or shows any indication that its one-way guarantee is compromised.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation because its observation is passive and confirms that the AC-4(21) physical-separation guarantee the other activities establish continues to hold rather than standing up a new control, consistent with the framework's other OT observation paths.

It is tagged Automate because tool-driven, continuous health and integrity monitoring replaces manual inspection. It is Level 2 because the deployment and flow-definition activities meet the mandatory one-way-enforcement obligation, while this monitoring strengthens assurance that the diode has not silently failed.

#### NE-2.9.5: One-Way Enclave Telemetry and Audit Export

**Description:** Export the audit records, sensor telemetry, and detection findings an isolated or higher-classification enclave has to deliver to the program's monitoring environment across a unidirectional gateway, buffering and replaying on the transmit side so that no acknowledgement, query, or configuration is ever carried back into the enclave.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4(21) (partial) mapping at a boundary other than the IT/OT one. It applies the same physical separation of information flows where an enclave must be observable from outside without becoming reachable from outside. It exists because the alternative postures are both bad. An enclave that keeps its telemetry to itself gives the Operate pillar nothing to correlate and no view of the environment most likely to be targeted. On the other hand, an enclave connected bidirectionally to a monitoring platform has traded its isolation for that visibility. The engineering that makes it work is on the transmit side, since a one-way path carries no acknowledgement. The proxy buffers, sequences, and re-sends on a schedule, and the receiving side detects gaps from the sequence rather than having the sender report them. The permitted record types cross under the same specification Allowed Data Flow/Protocol Definition maintains rather than a separate list. It is Level 2 because the deployment and definition activities meet the mandatory one-way enforcement obligations, while this application extends the mechanism to a boundary a program may or may not have.

### NE-2.10: Cross Domain Solution (CDS) Transfer Procedures

**Description:** Cross Domain Solution (CDS) Transfer Procedures mediate the movement of data between security domains of differing classification or sensitivity level through accredited cross domain products and a human-governed workflow, so no data crosses a domain boundary without authorization, inspection, and an audit record. Select the product from the accredited baseline the national cross domain authority maintains, route each transfer through a request-and-approval gate, and release the high-volume flows a human queue cannot absorb against explicit type and content rules instead. Inspect and filter content against the domain's transfer policy before release, log the filtering actions and their results for review, reaccredit the CDS itself on a recurring cycle, and run any transfer that cannot use the accredited product through a governed manual procedure performed by appointed transfer agents. This is the multi-level counterpart to the single-direction Unidirectional Gateways mechanism, since a diode enforces direction by physics at the IT/OT boundary while a CDS enforces domain-crossing policy on data whose sensitivity, not just its direction, is the boundary.

**NIST Control Mapping:**

- **SC-46 (partial):** claimed for CDS Transfer Request and Approval Workflow, which operates the accredited cross domain product as the policy enforcement mechanism between the connecting security domains. It gates every transfer on an authorization decision before data crosses the boundary, which is exactly SC-46's implement-a-policy-enforcement-mechanism-between-security-domains intent. SC-46 has no enhancements in SP 800-53 Rev 5, so the base is cited, and no other outcome claims it, which makes this an independent claim.
- **SC-7(22) (partial):** claimed for the network placement of the accredited CDS. The enhancement requires separate subnets for connecting to systems in different security domains. A cross domain solution is addressed with a high-side and a low-side interface terminating in subnets dedicated to each connected domain, never bridged, which is that requirement made physical. It is recorded at the outcome level rather than under an activity because no activity here performs the placement as a step of its own. CDS Accreditation and Periodic Reassessment confirms it as part of the connection-approval requirements it accredits against, and the claim is held here so the design intent stays visible to an AO reading the boundary. It opens no claim on the SC-7 base, which is already held independently at three disjoint scopes in this domain and is not reopened for a subnet-separation property the enhancement names outright.
- **AC-4(8) (partial):** carried by Content Inspection/Filtering Prior to Transfer, the single activity in this domain that opens a transfer and judges its contents. It covers the general mechanism of inspecting and filtering transfer content against defined security policy filters and blocking or quarantining it on a filter failure. The claim is cited at the enhancement level rather than at the general flow-enforcement intent of the AC-4 base.
- **AC-4(12) (partial):** claimed for Policy-Based Automated Transfer Release. The enhancement obliges a system transferring information between different security domains to use defined data type identifiers to validate the data on which flow decisions rest. It names file signatures, tokens, internal markers, and format specifications as those identifiers, while warning that a filename and extension are not among them. That is precisely what a rule-based release decision is made from, and citing it records that the automated path judges verified type and structure rather than a requester's assertion. No other outcome claims the enhancement, and it is disjoint from the AC-4(8) filter mechanism and the AC-4(15) unsanctioned-content examination that run on every transfer whether its release is automated or human. Those decide whether content passes, while this one decides whether a human has to be asked.
- **AC-4(15) (partial):** carried by the same inspection activity for the specific search for unsanctioned information within the content. The dirty-word lists and classification-marking checks it runs are the enhancement's examination of information for organization-defined unsanctioned information, and the enhancement's own discussion names exactly this cross-domain use.
- **AC-4(17) (partial):** carried by that activity for the identification and authentication of the source and destination points. A cross-domain filter decision is meaningful only when it is bound to which domain the content came from and which it is bound for. That binding is drawn from the requester and destination domain CDS Transfer Request and Approval Workflow validates.
- **AC-4(26) (partial):** claimed for Transfer Audit Logging and Review, which records and audits the content-filtering actions and their results for information transferred between security domains, exactly the enhancement's obligation.
- **AC-4(31) (partial):** carried by the inspection activity for the terminal disposition, namely the enhancement's requirement that content which fails inspection not be transferred to the receiving domain. The block, strip, and quarantine outcomes of a failed filter accomplish exactly that. No other outcome claims these AC-4-family enhancements, the SC-46 base, or SC-7(22) above. They deliberately do not reopen the AC-4 base already held independently by Network Micro Segmentation for IT workload flows and IT/OT Zone and Conduit Segmentation for OT conduit flows. Nor do they reopen the sibling Unidirectional Gateways' AC-4(21) physical-separation claim, because a CDS enforces policy on data of differing sensitivity, which is distinct from the diode's direction-by-physics guarantee.
- **Declined:** AC-4(14) was considered for Policy-Based Automated Transfer Release and is not claimed, since its subject is the fully enumerated format specifications a security policy filter is constrained to, which the accredited product's own filter definitions fix rather than this outcome. CDS Accreditation and Periodic Reassessment carries no independent citation because accreditation and reaccreditation are the authorization and assessment of the SC-46 mechanism the other activities operate. The framework records ATO and authorization evidence in the separately-maintained requirements traceability artifact rather than as a design-intent control mapping here. CDS Product Selection and Baseline List Compliance carries none for the same reason. It is recorded as an activity nonetheless because the constraint it states is the one that most often surprises a program. A cross domain solution is not procured on the open market and then accredited. Instead, it is selected from the baseline list the national cross domain authority maintains and must satisfy that authority's current design requirements. It is then assessed in a laboratory against them before the program's own accreditation begins, which sets the schedule for every activity in this outcome. SA-4 is not claimed for it, because the acquisition-requirements obligation is held by the Manage pillar's supply chain governance and by the Application domain's requirements definition. CA-2(1) is not claimed for the laboratory assessment either, since an independent assessment performed by an external authority is assessment evidence for the traceability artifact rather than a design-intent control this outcome implements.

**Deployment Type:**

- **On-Premises, Air-Gapped/Isolated:** accredited cross domain solutions bridge classified and multi-level enclaves that run on the on-premises and disconnected estate.
- **Cloud, Hybrid:** included because an IL6 cloud enclave meets other classification levels too. The CDS product itself may sit on-premises, but the cloud enclave still runs the request, approval, and audit procedures and any manual transfer.
- **Cyber-Physical System (OT/ICS):** excluded, since the IT/OT boundary is served by Unidirectional Gateways rather than by a differing-classification CDS.

**Affected Components:**

- **Cross-Domain/Boundary Transfer:** the accredited CDS itself, its high-side and low-side interfaces, and the request, release, filtering, and audit path every transfer takes across it.
- **Application/API:** the transfer request, approval, and automated release workflow the guard exposes, together with the filter and logging functions the accredited product runs on each transfer.
- **Storage/Database:** the content queued, quarantined, and released across the boundary, and the tamper-evident audit records Transfer Audit Logging and Review keeps of every filtering action.

**Security Impact:** High

#### NE-2.10.1: CDS Product Selection and Baseline List Compliance

**Description:** Select the cross domain solution from the National Cross Domain Strategy and Management Office (NCDSMO) Cross Domain Baseline List, engage that office at the point the requirement is identified rather than at accreditation, confirm the selected product and the program's intended configuration satisfy the current Raise the Bar (RTB) design requirements, and schedule the Lab-Based Security Assessment (LBSA) the product and its configuration must pass.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries no independent control citation. The selection and laboratory assessment of an accredited product are authorization and assessment evidence that the separately-maintained requirements traceability artifact records rather than a design-intent control mapping, which is the same reason the sibling CDS Accreditation and Periodic Reassessment carries none. It is written down anyway because the sequence it fixes drives this outcome's schedule and is frequently discovered late. A program cannot design a cross domain path around a product of its choosing, since an external authority holds the baseline list that enumerates the acceptable products. That authority's design requirements govern the filters, the separation, and the self-protection the solution must exhibit, and a laboratory assessment against them precedes the program's own accreditation. Engaging early is the whole of the activity's value, because a requirement identified after the architecture is fixed commonly cannot be met by any listed product without rework.

It is Process rather than Documentation because the work is engagement and qualification with an external authority. Its Long-term estimate matches the sibling accreditation activity for the same reason, namely that the calendar belongs to the assessing authority rather than to the program.

#### NE-2.10.2: CDS Transfer Request and Approval Workflow

**Description:** Route every cross-domain transfer through a request-and-approval workflow in which a human authority validates the requester, the data, and the destination domain against the transfer policy and authorizes the transfer before the CDS releases it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-46 (partial) mapping by operating the accredited CDS as the cross-domain policy enforcement mechanism whose authorization gate every transfer must pass before crossing the boundary.

It is not tagged Automate because the cross-domain release decision fundamentally requires human review and approval of the data leaving or entering a classified domain, consistent with how the framework treats other human-led work. It is Process rather than Technical because it is the human governance workflow wrapping the technical CDS product.

#### NE-2.10.3: Policy-Based Automated Transfer Release

**Description:** Define the release rules the guard applies without human intervention for each high-volume or continuous transfer flow that a per-transfer human queue cannot absorb, expressed as verified data type identifiers, structural conformance to an enumerated format, source and destination pairing, and the marking the content carries, and route every transfer that falls outside those rules into the human approval workflow as an exception.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4(12) (partial) mapping, since the data type identifiers the enhancement names are exactly what an automated release decision is allowed to rest on. It exists because a per-transfer human approval model does not survive contact with the flows a real program runs. Streamed telemetry, replicated situational-awareness feeds, and continuous log egress arrive at rates no reviewer can meet, and a control that cannot be operated is worked around rather than obeyed. The safety of the model lies in its shape rather than in its automation. Rules are written as an allow-list of narrowly typed, structurally validated content on a named source and destination pair. Everything outside them is an exception routed to the human workflow rather than a default release. The rule set itself is also part of what the accreditation authority assesses rather than something the program tunes afterward. Filtering still runs on every transfer regardless of release path, so an automatically released transfer is inspected exactly as a human-approved one is. Its release is recorded in the same audit trail Transfer Audit Logging and Review keeps.

It is tagged Automate because the guard makes the release decision against the rule set in place of a human reviewer, which is precisely the manual effort it replaces. It is Level 2 because the human workflow meets the mandatory release-authorization obligation, while this path makes the control sustainable at volume.

#### NE-2.10.4: Content Inspection/Filtering Prior to Transfer

**Description:** Inspect and filter each transfer's content against the domain's transfer policy, including format checks, dirty-word and classification-marking filters, and structure validation, for the uniquely identified and authenticated source and destination domain pair before release, and block, strip, or quarantine any content that fails a filter so that it never reaches the receiving domain.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Extensive; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries four of the outcome's AC-4-family mappings, one for each part of what a cross-domain filter does. AC-4(8) (partial) covers enforcing flow control through the defined security policy filters. AC-4(15) (partial) covers the dirty-word and classification-marking examination that looks for unsanctioned information inside the content. AC-4(17) (partial) covers binding each decision to an identified and authenticated source and destination point rather than applying it to anonymous data. Finally, AC-4(31) (partial) covers the disposition that keeps content failing a filter out of the receiving domain entirely. Its cost reflects that an accredited cross domain product delivers the filtering rather than the program building it, which is an acquisition sized at the program level. Its timeline reflects that the technical build cannot finish ahead of the accreditation it depends on, which the sibling CDS Accreditation and Periodic Reassessment already carries as Long-term.

It is not tagged Automate because the filters supplement rather than replace the human content review the cross-domain release requires. Automated filtering narrows what a reviewer must examine, but it does not stand in for the human inspection of data moving between classified domains.

#### NE-2.10.5: Transfer Audit Logging and Review

**Description:** Record every transfer's filtering actions, results, and disposition in a tamper-evident audit log, and review those logs on a defined cadence to detect policy violations, filter failures, and attempted unauthorized transfers.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4(26) (partial) mapping by recording and auditing the content-filtering actions and their results for information transferred between security domains. The automated capture of filtering actions produces the audit record, while the periodic human review of that record detects violations and filter failures. It is not tagged Automate because the review that gives the record its value is human, and the logging itself is inherent record generation rather than a gate replacing manual review.

#### NE-2.10.6: CDS Accreditation and Periodic Reassessment

**Description:** Accredit the cross domain solution product against the governing cross-domain and connection-approval requirements before it enters operation, and reassess and reaccredit it on the mandated recurring cycle to confirm the CDS remains authorized and effective.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries no independent control citation because accreditation and reaccreditation are the authorization and assessment of the SC-46 mechanism the sibling activities operate. The framework records authorization and ATO evidence in the separately-maintained requirements traceability artifact rather than as a design-intent control mapping here. The connection-approval requirements it accredits against are where the outcome's SC-7(22) (partial) subnet separation between the CDS's high-side and low-side interfaces is confirmed. However, confirming an architectural property is assessment rather than implementation, so the claim stays at the outcome level rather than moving here.

It is Process rather than Technical because it is the recurring assessment and authorization workflow governing the CDS, and Periodic (Annual) reflects the recurring reassessment cadence within the CDS's authorization period.

#### NE-2.10.7: Manual Cross-Domain Media Transfer

**Description:** Govern every transfer between classification levels that does not pass through the accredited cross domain product by an approved manual procedure performed by appointed, trained transfer agents, requiring a second agent's review of every transfer to a lower classification, scanning and verifying content on a dedicated transfer system, and logging each transfer with its media, content, agents, and approval.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation. The handling, transport, and downgrading of the media involved are governed by the Data domain's Media Protection Policy and Procedures, which holds the MP-5 and MP-8 claims. Additionally, the AC-4 enhancements this outcome claims describe the automated mechanism rather than a person carrying media. DoD and intelligence community programs commonly call the appointed agents data transfer agents and the procedure assured file transfer.

The manual path is slower and depends on individual diligence in a way the accredited product does not. Recurring flows that run through it are therefore candidates to move onto the product, and the transfer log is the evidence of which flows those are. A manual transfer to a lower classification that skips the second agent's review is the spillage this activity exists to prevent. A failure here is handled through the Response domain's spillage response rather than as a procedural note.

### NE-2.11: Industrial Protocol Filtering (DPI)

**Description:** Industrial Protocol Filtering (DPI) reaches past the addresses and ports of an OT flow into the industrial protocol payload itself, so that traffic a conduit already permits is judged on the specific command it carries rather than on where it came from. Deploy inspection that parses the protocols the environment actually runs, such as Modbus, DNP3, EtherNet/IP, and OPC-UA, allow-list the function codes each source is sanctioned to issue, block and alert on every command outside that list, and tune the rules so operators are not buried in false positives. This is the command-layer control operating inside the conduits IT/OT Zone and Conduit Segmentation authorizes, which offers a different guarantee than the one-way physics of Unidirectional Gateways.

**NIST Control Mapping:**

- **SC-7(17) (partial):** claimed because the enhancement's discussion names deep packet inspection firewalls as the component class that verifies adherence to protocol formats and specifications at the application layer, catching what devices operating at the network and transport layers cannot see. That is exactly what protocol-aware inspection of industrial traffic does. Protocol-Aware DPI Deployment provides the parsing engine, Allowed Function Code/Command Allow-Listing expresses the sanctioned specification each conversation must adhere to, and Unauthorized Command Blocking and Alerting enforces it. The enhancement is cited rather than the SC-7 base. That base is already held independently at three disjoint scopes in this domain, namely Network Macro Segmentation's IT topology, IT/OT Zone and Conduit Segmentation's OT zones, and Service Native Firewall Configurations' service edges. The base is deliberately not reopened, following the same discipline the sibling Network Firewall applies, and no other outcome claims SC-7(17).
- **SC-7(18) (partial):** claimed for the other half of that same deployment activity. The enhancement obliges a system to prevent entry into an unsecure state when a boundary protection device fails operationally. An inline inspection appliance sitting in the path of a live physical process is the case the enhancement exists for, since the disposition it takes on failure decides whether a dead appliance blinds the conduit or opens it. Deciding that disposition per inspection point with the process owner, and recording the decision, is what discharges the enhancement here. It is claimed partial rather than full because the answer is not uniformly fail-closed. A conduit whose loss would itself endanger the process is engineered to fail open with compensating monitoring, a judgment the enhancement leaves to the organization. No other outcome claims the enhancement.
- **SI-4(4) (partial):** claimed for the detection dimension. The function-code allow-list is the criteria for unauthorized activity that the enhancement's first part obliges an organization to determine, and DPI Rule Tuning and False-Positive Management refines those criteria as legitimate process behavior is learned. Unauthorized Command Blocking and Alerting then monitors traffic against them and alerts when a command falls outside. This claim does not reopen the SI-4 base or the SI-4(2), SI-4(7), and SI-4(24) enhancements held elsewhere in the framework, none of which address inbound and outbound communications traffic criteria.
- **Declined:** nothing in the AC-4 family is claimed. The AC-4 base is held independently by Network Micro Segmentation and IT/OT Zone and Conduit Segmentation for the flow decisions that admit traffic to a conduit in the first place. AC-4(8), AC-4(21), and AC-4(26) are held by the sibling Cross Domain Solution (CDS) Transfer Procedures and Unidirectional Gateways outcomes, whereas this outcome judges the command carried inside a flow those controls have already permitted. It is also distinct from OT/Legacy Passive Protocol-Aware Discovery (Asset Management), which parses the same industrial protocols to fingerprint devices into the inventory without ever acting on the traffic, while this outcome sits inline and blocks.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** industrial protocol traffic exists only on the OT and legacy estate, matching the footprint of IT/OT Zone and Conduit Segmentation and Unidirectional Gateways.
- **Cloud, Hybrid:** excluded for that same reason, since no industrial protocol conduit terminates in a provider network.

**Affected Components:**

- **Industrial Controller/SCADA:** the controllers, supervisory systems, and their communicating peers whose sanctioned function codes are enumerated and whose unsanctioned writes, program downloads, and device-mode changes are dropped at the conduit.
- **Industrial Protocol Filtering (OT DPI):** the inline inspection engine itself, its protocol parsers, the allow-list rules it enforces, and the tuning that keeps those rules accurate against observed process behavior.

**Security Impact:** Moderate, since conduit allow-listing already confines which sources may reach each OT asset, leaving this outcome to judge the specific command a permitted source sends.

#### NE-2.11.1: Protocol-Aware DPI Deployment

**Description:** Deploy inline deep packet inspection at each IT/OT conduit and boundary point carrying industrial traffic, loaded with parsers for the specific protocols in use so that every flow can be decoded and evaluated at the application layer rather than by address and port alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SC-7(17) (partial) mapping by standing up the application-layer inspection component the enhancement's discussion describes, which the allow-listing and blocking activities then give content to. Since inline inspection sits in the path of a live physical process, the fail-open or fail-closed disposition of each inspection point is decided with the process owner. That decision is recorded in the CMP alongside the zone-and-conduit records, and it is what carries the outcome's SC-7(18) (partial) mapping. The enhancement asks that a boundary protection device's operational failure not leave the system in an unsecure state. Here the answer has to be reached point by point, because the safe failure mode of a conduit is a property of the process behind it rather than a setting applied uniformly. Its timeline is Long-term because the appliances land at every conduit in the OT estate. Each one's insertion and failure disposition is negotiated against a running physical process with its own outage windows, so plant availability rather than the build sets the schedule.

It is the standing inspection component itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate. It is event-driven because inspection points are added as conduits and protocols come into scope rather than on a fixed cadence.

#### NE-2.11.2: Allowed Function Code/Command Allow-Listing

**Description:** Enumerate per protocol and per source the function codes and commands each communicating party is sanctioned to issue, for example supervisory polling reads without the write, program-download, and device-mode codes, then permit only those and record the resulting allow-list in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the specification dimension of the outcome's SC-7(17) (partial) mapping by defining the protocol specification the inspection engine holds each conversation to. It also supplies the criteria half of the SI-4(4) (partial) mapping that the blocking and alerting activity then monitors against. The sanctioned command set is derived with the control and process engineers who know which commands are operationally required. Following the sibling OT boundary outcomes, it is documented in the CMP rather than deriving a separate plan.

It is Documentation rather than Technical because its output is the recorded allow-list itself, while Unauthorized Command Blocking and Alerting enforces that list at the inspection engine. It is event-driven because the allow-list is revised as control logic, devices, and operational procedures change rather than on a fixed cadence.

#### NE-2.11.3: Unauthorized Command Blocking and Alerting

**Description:** Configure the inspection to drop any industrial protocol command falling outside the allow-list and to alert both the security operations team and the control-room operators, so an unsanctioned write, program download, or device-mode change is stopped at the conduit and surfaced while it is happening.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-7(17) (partial) mapping and the monitoring-and-alert dimension of its SI-4(4) (partial) mapping. It rejects commands that violate the sanctioned specification and reports the attempt.

It is tagged Automate because the inspection engine makes the block-and-alert decision at line rate against the allow-list, which replaces any prospect of human review of individual protocol commands. Alerts are routed to control-room operators as well as security operations, because an attempted unsanctioned command carries a physical-process consequence that a security analyst alone cannot assess.

#### NE-2.11.4: DPI Rule Tuning and False-Positive Management

**Description:** Review the blocks and alerts the inspection produces against observed legitimate process behavior, refine the rules to eliminate false positives without widening the sanctioned command scope, and record each tuning decision in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the criteria-refinement dimension of the outcome's SI-4(4) (partial) mapping by keeping the definition of unauthorized activity accurate as the process baseline is learned. A false positive in an OT environment can halt a physical process, so new and revised rules are observed in detection-only mode before they are set to block. Persistent noise is treated as a defect to be fixed rather than tolerated, since operators who learn to work around the inspection defeat it.

It is not tagged Automate because the tuning judgment belongs to engineers who understand the process. It is Level 2 because the sibling activities meet the mandatory allow-listing and blocking obligations, while tuning sustains their effectiveness.

### NE-2.12: Ports, Protocols, and Services Matrix (PPSM)

**Description:** Ports, Protocols, and Services Matrix (PPSM) is the register of record for every port, protocol, and service permitted to cross a program boundary, holding each entry to its DoD Category Assurance List (CAL) assurance category and to a documented, approved justification. Register each boundary-crossing PPS and align it to its CAL category, publish the approved baseline, validate automatically that the firewalls, gateways, and service-edge policies actually deployed agree with that baseline, and recertify the matrix on a recurring cycle. This is the governing layer above the enforcement mechanisms the rest of the capability builds, since those mechanisms decide traffic case by case while the matrix decides what was ever permitted to be reachable at all.

**NIST Control Mapping:**

- **CM-7(3) (partial):** claimed because the enhancement requires compliance with defined registration requirements for functions, ports, protocols, and services, and its discussion describes registration as the process by which an organization manages, tracks, and provides oversight of them. The DoD PPSM process, with its CAL categories and per-boundary registration, is that registration requirement made concrete. As a result, PPSM Registration and CAL Alignment, PPS Baseline Documentation and Approval, and PPSM Periodic Review and Recertification carry the registration, approval, and oversight dimensions of the single claim. The enhancement is cited rather than the CM-7 base, which is held at several other scopes. The Device and Infrastructure domain holds it at three disjoint scopes for which services may run on a live asset, namely Secure Compute Baselines, Secure Platform Services and Application Baselines, and Policy Service Restrictions. The sibling Secure Remote Access outcome holds a fourth for the time-bound just-in-time opening of a specific host port. The sibling Platform Service Network Integration outcome holds a fifth for the communication a provider-managed service is permitted inside the program's network. This outcome, by contrast, governs what may cross a boundary rather than what may run on a host or what a single service may speak.
- **SI-4(22) (partial):** claimed for Boundary Enforcement Validation Against PPSM, which detects services reachable at a boundary that the registration and approval process never authorized and alerts on them, exactly the enhancement's detect-and-alert mechanism. No other outcome claims SI-4(22), and it is disjoint from the SI-4(4) traffic-criteria claim the sibling Industrial Protocol Filtering (DPI) outcome makes.
- **Declined:** CM-7(1) is not claimed. Configuration Policy Orchestration's Unapproved Service Usage Monitoring and Alerting holds it independently for the periodic review of services running on live assets. The sibling Network Management and Segmentation capability's Insecure Services and Protocols holds a second, disjoint boundary-scoped claim for the wire-side discovery of nonsecure protocols. The recertification activity here is the oversight dimension of the registration process, not a third CM-7(1) claim, so neither of those is reopened. This outcome records the boundary-protection controls the capability's enforcement outcomes implement rather than re-claiming them, namely Network Firewall's rule collections, Service Native Firewall Configurations' service rules, Unidirectional Gateways' permitted one-way flows, and Industrial Protocol Filtering's sanctioned commands. Neither CM-2, held by Network Centralization and Standardization for the network-infrastructure baseline, nor the CM-7 base claim Platform Service Network Integration holds for a provider-managed service's own required functions, ports, and protocols is reopened.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every boundary a program operates has ports, protocols, and services crossing it, so registration, baseline approval, enforcement validation, and recertification all apply across the full estate.
- **Cyber-Physical System (OT/ICS):** included because the industrial protocols permitted across the IT/OT conduits are registered entries like any others, though the registration covers the boundary-crossing protocol rather than the services running on an individual OT device.

**Affected Components:**

- **Network Infrastructure:** the firewalls, gateways, and boundary devices whose deployed rules are compared against the approved PPS baseline and whose crossings are what the matrix registers, a scope spanning the category broadly rather than concentrating in one sub-value.
- **Application/API:** the application-layer services and interfaces reachable across a boundary, each registered with its mission justification and its CAL assurance category.
- **Compute:** the hosts and platform services exposing a registered port or protocol across a boundary, likewise spanning the category rather than one sub-value.
- **OT/ICS Device:** the control and legacy estate whose boundary-crossing industrial protocols are registered entries, the registration covering the conduit crossing rather than the services running on the device itself.

**Security Impact:** Moderate, because the firewalls and gateways enforce the boundary whether or not the matrix exists, and what the register adds is the justification and validation that keep that enforcement honest.

#### NE-2.12.1: PPSM Registration and CAL (category assurance list) Alignment

**Description:** Register every port, protocol, and service that crosses a program boundary, record each entry's CAL assurance category together with the mitigation or configuration that category requires, and remediate or retire any entry the CAL restricts or prohibits in the program's usage context.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the registration dimension of the outcome's CM-7(3) (partial) mapping by establishing the tracked, per-boundary record of each port, protocol, and service and the assurance category governing it. It is Process rather than Technical because registration is a governance workflow performed against the enterprise PPSM authority. It is event-driven because entries are registered and amended as boundary crossings are introduced, changed, or retired rather than on a fixed cadence.

#### NE-2.12.2: PPS Baseline Documentation and Approval

**Description:** Publish the approved PPS baseline listing each registered port, protocol, and service with its boundary, its mission justification, and its approving authority, route it through the program's approval chain, and maintain it in the CMP as the authoritative statement of what may cross.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the approved-baseline dimension of the outcome's CM-7(3) (partial) mapping by turning the registered entries into a single authorized document that the validation and recertification activities measure against. It is documented in the CMP rather than deriving a separate plan. It does not restate the CM-2 network-infrastructure baseline that Network Centralization and Standardization maintains. That baseline governs how devices are configured, while this one governs which ports, protocols, and services those devices may expose across a boundary.

It is event-driven because the baseline is reissued as registrations change rather than on a fixed cadence.

#### NE-2.12.3: Boundary Enforcement Validation Against PPSM

**Description:** Compare the rules actually deployed on the program's firewalls, gateways, and service-edge policies against the approved PPS baseline on a continuous automated cycle, and alert on any port, protocol, or service found reachable at a boundary that the matrix does not authorize.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(22) (partial) mapping by detecting services present at a boundary that the registration and approval process never authorized and alerting on them.

It is tagged Automate because tool-driven comparison of live enforcement against the approved baseline replaces rule-by-rule manual review across every boundary device. It complements rather than duplicates Network Centralization and Standardization's Firewall/Routing Configuration Drift Detection and Alerting. That activity compares device configurations against the approved firewall baseline under CM-6(1), while this one compares what is actually reachable against the registered PPS entries. As a result, an unregistered but correctly-configured service is still caught.

#### NE-2.12.4: PPSM Periodic Review and Recertification

**Description:** Revalidate every PPSM entry on the mandated cycle with its owning system or mission stakeholder, confirming the port, protocol, or service remains required, still satisfies its CAL category's mitigation, and still carries current approval, and remove the entries no longer justified.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the oversight dimension of the outcome's CM-7(3) (partial) mapping by keeping the registration current rather than letting the matrix accumulate entries that no longer reflect the mission. It is not a third CM-7(1) claim. Configuration Policy Orchestration's Unapproved Service Usage Monitoring and Alerting owns the periodic review of services running on live assets, and Network Management and Segmentation's Insecure Services and Protocols owns the wire-side discovery of nonsecure protocols. This review covers the boundary-crossing register instead.

It is not tagged Automate because recertification turns on a stakeholder confirming the entry is still mission-required, which is a judgment the automated validation activity cannot supply. Periodic (Annual) reflects the baseline recertification cadence, which the AO may shorten for higher-risk boundaries.

### NE-2.13: Authorized Cloud Access Point Integration

**Description:** A cloud enclave at IL5 or IL6 may be reached from the networks around it only through the access point its authorization framework designates for its impact level, and an enclave that also accepts traffic by any other path has a boundary its AO never approved. Route every flow between the enclave and external networks through that designated access point, stand up the mission owner's own boundary security stack between the access point and the workloads, keep administration of the enclave on a separate management path, and register the enclave with the access point's operator before it accepts any traffic. For DoD cloud-hosted systems, the reference architecture is the Secure Cloud Computing Architecture (SCCA), reached at IL5 through a boundary cloud access point. IL6 and intelligence community enclaves instead reach their own classified networks, such as SIPRNet and JWICS, through the gateways those networks designate.

**NIST Control Mapping:**

- **SC-7(4) (partial):** implementing a managed interface for each external telecommunications service, here the designated access point as the enclave's only external interface, together with the traffic flow policy and its documented exceptions. It is a further slice alongside the claim Private Connectivity holds, and the two are disjoint by interface and tracked together.
- **SC-7(8) (partial):** routing the enclave's traffic to external networks through authenticated proxy servers at the managed interface, which the mission owner's boundary security stack provides at the access point's inner edge, alongside the slice Network Firewall holds for the program's own perimeter.
- **AC-17(3) (partial):** routing remote administrative access to the enclave through a managed access control point dedicated to management traffic, the cloud-enclave counterpart of the slice Secure Remote Access holds for the program's other remote access paths.
- **SC-2 (partial):** separating user functionality from system management functionality, carried by Segregated Management Path, which keeps administration of the enclave off the mission traffic path. The Identity domain's Privileged Access Workstations and Administrative Tiering holds the device and tier slice, and the two are tracked together.
- **Declined:** SC-7(5) and SC-7(21) stay with the segmentation outcomes, which govern separation inside the enclave rather than its external interface. The cloud provider's own boundary protections and the access point operator's controls are inherited rather than implemented here, and verifying that inheritance is the Authorization Management capability's Inherited Control Validation.

**Deployment Type:**

- **Cloud, Hybrid:** the designated access point is the external boundary of a cloud-hosted enclave and of the cloud portion of a hybrid one.
- **On-Premises, Air-Gapped/Isolated, Cyber-Physical System (OT/ICS):** excluded. An on-premises enclave's external boundary is Network Firewall's, an isolated enclave has no external interface to route, and control-system boundaries run through the zone and conduit model.

**Affected Components:**

- **Network Firewall, Load Balancer/Reverse Proxy/API Gateway, Web Application Firewall, Intrusion Detection/Prevention System (IDPS):** the components of the mission owner's boundary security stack standing between the access point and the workloads.
- **Private Connectivity/Dedicated Circuit:** the circuit or virtual connection between the enclave and the designated access point, which is the only path external traffic may take.
- **Remote Access/VPN Gateway:** the separate management path through which the enclave is administered.

**Security Impact:** High, since the designated access point is the boundary the AO authorized, and a second path around it leaves every boundary control in the package describing an enclave that no longer exists.

#### NE-2.13.1: Designated Access Point Routing Enforcement

**Description:** Configure the enclave's routing so every flow to and from external networks traverses the designated access point, and detect and remove any route, public address, or provider-native internet path that would let traffic bypass it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(4) (partial) mapping. Cloud platforms make a direct internet path the easy default, such as a public address on a single resource or a provider-native gateway attached for convenience. The bypass to design against is therefore usually a configuration rather than an attack. Checking for it belongs in the Device and Infrastructure domain's configuration baselines and in the Security Impact Analysis (SIA) of any change that touches routing.

#### NE-2.13.2: Mission-Owner Boundary Security Stack

**Description:** Deploy the mission owner's boundary security stack between the access point and the workloads, covering traffic inspection, application-layer filtering, proxying of outbound traffic, and intrusion detection, and feed its telemetry to the program's monitoring and to its designated cyber defense service provider.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(8) (partial) mapping. The functions this stack performs are already defined elsewhere in this capability, namely Network Firewall, Web Application Firewall, and the intrusion detection the Network Visibility capability operates. This activity therefore places and configures those functions at the access point's inner edge rather than defining them again. Its telemetry has two consumers, the program's own detection and the provider the Response domain's Cyber Defense Service Provider Alignment establishes, and neither should have to ask for it.

#### NE-2.13.3: Segregated Management Path

**Description:** Administer the enclave only through a dedicated management path that is logically separate from the mission traffic path and reached through a managed access control point, and refuse administrative access arriving by any other route.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(3) (partial) and SC-2 (partial) mappings. Keeping management traffic off the mission path means a compromise of an internet-facing workload does not hand an attacker the console that administers the whole enclave. That is why the DoD reference architecture separates the two. The Identity domain's Privileged Credential Vaulting and Session Brokering still brokers and records the privileged sessions themselves.

#### NE-2.13.4: Access Point Registration and Connection Approval

**Description:** Register the enclave with the designated access point's operator, obtain the connection approval its authorization framework requires before the enclave accepts traffic, and keep the registration current as the enclave's addressing, services, and impact level change.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Connection approval is usually a precondition the access point operator enforces rather than a formality. The lead time is long enough that it belongs on the program's schedule before the enclave is built. A change to what the enclave exposes, such as a new service or port reaching the access point, updates the registration and the Ports, Protocols, and Services Matrix (PPSM) at the same time. The Security Impact Analysis (SIA) of the change that introduced it flags both.

## NE-3: Network Visibility

Network Visibility supplies the telemetry and detection layer that watches what the rest of the Network and Environment domain permits, rather than deciding what crosses a boundary in the first place. It spans the central platform that collects and analyzes network telemetry across the estate and the posture view built on it. It also covers intrusion detection and prevention tuned to the traffic that Network Boundary Security's firewalls already inspect, as well as visibility and protection across the trusted, private, and threat-protected DNS tiers. Additionally, it includes native email messaging for programs that operate it in-boundary rather than inheriting it from enterprise IT, an outside-in view of the program's internet-facing exposure that no internal sensor can produce, and passive anomaly detection for the OT and legacy segments a network tap can observe but never touch. Essentially, where Network Management and Segmentation governs the topology and Network Boundary Security governs the perimeter, this capability is the sensing layer that feeds the Operate pillar's detection and response work with what is actually happening on the wire.

### NE-3.1: Network Telemetry and Security Posture Visualization

**Description:** Network Telemetry and Security Posture Visualization is the collection backbone this capability's other sensors report into, and the single view the resulting picture is read from. As a result, flow logs, device logs, and traffic metadata are gathered and analyzed centrally instead of sitting in per-device consoles, and segmentation coverage, firewall rule health, and denial-of-service and web application firewall alert status are presented together. Stand up the central telemetry and analytics platform across the network estate, and build the posture dashboard that renders what it and the domain's enforcement outcomes report. What is owned here is the monitoring capability and the view over it, not the detection analytics and response the Operate pillar performs on top of them.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed for Centralized Network Telemetry and Analytics Platform, which stands up the network-monitoring capability itself by collecting and analyzing flow logs, device logs, and traffic metadata centrally. The base control is cited because this outcome establishes the monitoring capability rather than performing a specific SI-4 enhancement's detection function. It takes its own place in a control the framework splits across many monitoring surfaces by the subject each observes. Among them are Secrets and Credentials Detection, Unpatchable/Legacy Asset Compensating Controls, Endpoint Detection, and the sibling DNS Advanced Protection outcome. It is deliberately distinct from the sibling IDPS outcome's SI-4(1) claim, which connects individual intrusion detection tools into one system-wide intrusion detection system. This one instead establishes the general telemetry substrate those detections and the capability's other sensors are delivered into. Network Security Posture Dashboard carries no independent citation, since it presents posture that other outcomes' controls produce. Firewall rule health comes from Network Management and Segmentation's Firewall/Routing Configuration Drift Detection and Alerting. Segmentation coverage comes from that same capability's Network Macro Segmentation and Network Micro Segmentation, and alert status from Network Boundary Security's DDoS Protection and Web Application Firewall outcomes.
- **Declined:** AU-12 is not claimed. The platform stood up here is protective infrastructure the Operate pillar's SIEM and Detection domain later consume. The Operate pillar's Network Security Logging outcome claims the records it carries under that control rather than the platform itself, so neither claim reopens the other.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** both activities apply across the conventional network estate, since the central collection and analytics platform and the posture view built over it each have a cloud equivalent as well as a physical one.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy segments are observed through the passive taps the sibling OT/Legacy Passive Monitoring outcome operates rather than through this active collection path.

**Affected Components:**

- **Network Telemetry/Monitoring Platform:** the central platform that collects and analyzes flow logs, device logs, and traffic metadata, together with the posture dashboard rendered from what it and the domain's enforcement outcomes report.

**Security Impact:** Moderate, since the Detection domain's central log collection still receives network telemetry, and this outcome's added value is network-specific analysis and a unified posture view.

#### NE-3.1.1: Centralized Network Telemetry and Analytics Platform

**Description:** Deploy the platform that centrally collects and analyzes network telemetry, namely flow logs, device logs, and traffic metadata, across the network estate as the program's network-monitoring capability.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is where the outcome's SI-4 (partial) mapping lands. It establishes the centralized network-monitoring capability itself rather than any single detection function, which is why SI-4 is cited at the base. The telemetry it centralizes is protective infrastructure that the Operate pillar's SIEM and Detection domain later consume. This activity owns standing up and centralizing the collection and analysis capability, not the detection analytics and response the Operate pillar performs on top of it.

#### NE-3.1.2: Network Security Posture Dashboard

**Description:** Build and maintain a dashboard that surfaces the program's network security posture, including segmentation coverage, firewall rule health, and DDoS/WAF alert status, as a single view for the PMO ISSE and network owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Visualize because it presents network security posture as a dashboard view rather than performing the scanning itself. The firewall rule health it shows is the drift Network Management and Segmentation's Firewall/Routing Configuration Drift Detection and Alerting produces. The segmentation coverage it surfaces is fed by that same capability's Network Macro Segmentation and Network Micro Segmentation, and the DDoS/WAF alert status by Network Boundary Security's DDoS Protection and Web Application Firewall outcomes. Its claimed scope therefore stays within what this outcome presents and does not reach for those outcomes' controls. Its Level of Effort is Moderate rather than Low because those inputs arrive from separate cloud and on-premises sources on different schemas. They have to be normalized and correlated into one consistent picture, which is integration work beyond enabling a single platform's native console.

It is Level 2 because the outcomes producing those inputs meet the mandatory verify obligation they discharge, while the dashboard strengthens posture visibility rather than independently gating ATO.

### NE-3.2: IDPS

**Description:** IDPS holds traffic against intrusion signatures rather than judging it only by address, port, URL, and category. In cloud it arrives as the advanced threat protection tier of the firewall the boundary capability already placed at the hub, and in the program's own facilities as sensors positioned at the perimeters and interior segment boundaries it operates itself. Activate that licensed tier on the firewalls already deployed, deploy sensors where no such tier exists, select the signature rule sets the program's exposure actually warrants, decide for each rule set whether a match is alerted or dropped, and tune the signatures against observed traffic so operators can trust what the engine reports. Where the platform offers it, this is a capability tier riding the firewall Network Firewall stood up rather than a separate appliance inserted into the path, though where it does not, the sensor is that appliance.

**NIST Control Mapping:**

- **SI-4(1) (partial):** the enhancement obliges an organization to connect and configure individual intrusion detection tools into a system-wide intrusion detection system. Cloud-Native Firewall Advanced Threat Protection Deployment activates the detection engine on each hub firewall and connects its findings into the Centralized Network Telemetry and Analytics Platform the sibling Network Telemetry and Security Posture Visualization outcome stands up. As a result, the program holds one correlated detection view rather than per-firewall islands. IDPS Signature Rules Selection configures the detection content that engine holds traffic to, and Signature Fine-Tuning keeps that configuration accurate. The enhancement is cited rather than the SI-4 base because SI-4(1) names the network intrusion detection system specifically. The base is also a control the framework splits across many monitoring surfaces by the subject each observes. These include Secrets and Credentials Detection, Unpatchable/Legacy Asset Compensating Controls, Endpoint Detection, and this capability's own Network Telemetry and Security Posture Visualization, none of which is an intrusion detection system. No other outcome claims SI-4(1). This outcome owns the IPS signature apparatus that Device and Infrastructure's Unpatchable/Legacy Asset Compensating Controls inherits and drives for a specific unfixable flaw through its Virtual Patching activity, per the cross-pillar inheritance convention.
- **SI-4(7) (partial):** claimed for IDPS Mode Configuration, since placing a rule set in deny mode makes the engine drop the matching session and report it without waiting for an analyst. That is exactly the notify-and-take-the-least-disruptive-action-to-terminate mechanism the enhancement describes. This outcome is therefore the second independent SI-4(7) claimant alongside Endpoint Detection's EDR Blocking/Enforcement Mode, at a cleanly disjoint scope. That claim terminates a malicious process on a host, while this one terminates a malicious session at the network boundary, and neither reopens the other.
- **Declined:** SI-4(13) is deliberately not claimed here even though Signature Fine-Tuning reduces false positives. The enhancement's profile-development mechanism belongs to the sibling OT/Legacy Passive Monitoring outcome in this same capability, whose baseline profiling is that mechanism outright, so it is left for that outcome rather than consumed here for signature tuning. The outcome makes no SC-7-family claim. The tier rides the same firewall Network Firewall already positioned at the SC-7(3) consolidated access point. The SC-7 base is held independently at three disjoint scopes in this domain, so nothing is reopened for an inspection function layered on an existing boundary. It likewise does not touch SI-3, which the Device and Infrastructure domain holds for host malicious-code protection, since signature matching on network flows is a boundary function rather than on-host anti-malware.

**Deployment Type:**

- **Cloud, Hybrid:** the licensed advanced threat protection tier rides the provider's hub firewall wherever the program runs cloud infrastructure, and the rule selection, mode, and tuning activities apply to whichever engine is deployed. Cloud-Native Firewall Advanced Threat Protection Deployment is the one activity narrower than the resulting union, because it is a licensed capability of a provider's firewall.
- **On-Premises:** included on the strength of On-Premises IDPS Sensor Deployment, which carries the same SI-4(1) (partial) claim where no provider tier exists to license. The enhancement's obligation is to connect and configure individual intrusion detection tools into a system-wide capability. A program running its mission on infrastructure it owns has the tools and the obligation without having the provider's tier, so a cloud-only footprint would record a deployment mechanism where a control belongs.
- **Air-Gapped/Isolated:** covers the disconnected and sovereign cloud regions that expose the same firewall tier and the genuinely disconnected enclave the sensor activity serves. There, signature currency depends on the offline update path the program's other signature-driven controls use rather than on a live vendor feed.
- **Cyber-Physical System (OT/ICS):** excluded. Inline OT inspection is owned by Industrial Protocol Filtering (DPI) and OT observation by OT/Legacy Passive Monitoring, both of which are built for equipment that signature matching on general-purpose traffic would not help and active inspection could harm.

**Affected Components:**

- **Intrusion Detection/Prevention System (IDPS):** the detection engine, its signature content, its alert or drop disposition, and the on-premises sensors.
- **Network Firewall:** the hub firewall whose licensed advanced threat protection tier Cloud-Native Firewall Advanced Threat Protection Deployment activates, a value applying to that one activity rather than to the sensor, selection, mode, and tuning activities beside it. Neither the Compute nor the Application/API parent is cited, because signature matching on network flows inspects the traffic reaching a host or an application without configuring either. Host malicious-code protection is the Device and Infrastructure domain's, and the application-layer request surface belongs to the sibling capability's Web Application Firewall.

**Security Impact:** Moderate, because the network firewall, WAF, and host-based endpoint protection each still stop or detect much of what a signature match would catch.

#### NE-3.2.1: Cloud-Native Firewall Advanced Threat Protection Deployment

**Description:** License and activate the cloud-native firewall's advanced threat protection tier on each hub firewall so the existing boundary gains a signature-based intrusion detection and prevention engine, and connect its detections into the program's central network telemetry platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SI-4(1) (partial) mapping by standing up the detection engine and linking its findings into one correlated, system-wide view rather than leaving each firewall to detect in isolation. The tier is a licensed add-on to firewalls the program already runs, so its cost is recurring license and inspected-throughput charges rather than new hardware. Enabling deep inspection on an existing boundary warrants a throughput review before it is switched on.

It is the standing inspection engine itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-3.2.2: On-Premises IDPS Sensor Deployment

**Description:** Deploy intrusion detection and prevention sensors at the program's own perimeters and at the interior segment boundaries whose traffic warrants inspection, position each one inline or on a tap according to whether the boundary can tolerate an inline failure, and connect every sensor's detections into the program's central network telemetry platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(1) (partial) mapping in the on-premises and disconnected estate. The enhancement's own wording is why it is a separate activity rather than a footnote to the tier activation. Connecting individual intrusion detection tools into a system-wide intrusion detection system is precisely what a fleet of independently deployed sensors requires and what a single provider-managed tier delivers by construction. The inline or tap decision is made per boundary rather than as a policy, on the same reasoning Protocol-Aware DPI Deployment applies to its own insertion points. An inline sensor at a boundary carrying mission-critical traffic converts its own failure into an outage, so the placement follows what the boundary can tolerate. Sensor coverage is sized against the segmentation model rather than against the perimeter alone, since an enclave's interior boundaries are where lateral movement would show. The rule content these sensors evaluate against and the alert or drop disposition they take belong to the sibling selection and mode activities rather than being decided here. It is the standing sensor deployment itself rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-3.2.3: IDPS Signature Rules Selection

**Description:** Select the signature rule sets the engine evaluates traffic against, scoping them to the operating systems, application protocols, and threat classes the program actually exposes, and record the enabled set as the detection content the boundary is held to.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the configuration dimension of the outcome's SI-4(1) (partial) mapping by determining what the system-wide detection capability is actually looking for. Enabling every available rule set is not the goal. Signatures for platforms and protocols the program does not run produce the alert volume Signature Fine-Tuning then has to unwind, so selection is scoped to the deployed technology stack and revisited as it changes.

It is event-driven because the enabled set is revised as exposure and vendor rule content change rather than on a fixed cadence. The vendor's own signature updates flow into the engine continuously without a selection decision.

#### NE-3.2.4: IDPS Mode Configuration

**Description:** Decide per rule set whether a signature match is alerted or dropped, promoting rule sets into deny mode once their alert behavior is understood, so that in steady state a matching session is blocked and reported rather than only recorded.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(7) (partial) mapping, since the deny disposition is what makes a signature match an automated termination of a suspicious session rather than a log entry awaiting triage.

It is tagged Automate for the same reason Endpoint Detection's EDR Blocking/Enforcement Mode is, since the engine makes the drop-and-report decision at line rate in place of analyst review. This distinguishes it from the sibling capability's WAF Policy Mode, where switching a standing input-validation rule set into enforcement carries no automated-response claim. Rule sets that are noisy on first deployment stay in alert until Signature Fine-Tuning has settled them. The promotion path from alert to deny, and any rule set deliberately left in alert, is therefore recorded in the CMP.

#### NE-3.2.5: Signature Fine-Tuning

**Description:** Work through the engine's alert output on a recurring cycle, suppressing or narrowing the signatures that fire on known-good application behavior without surrendering coverage of the underlying threat class, and record each tuning decision in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the keep-it-accurate dimension of the outcome's SI-4(1) (partial) mapping, since a detection capability that floods operators with false positives stops functioning as one in practice. Suppression is scoped as narrowly as the platform allows, namely to the specific source, destination, or application that generates the benign match rather than to the signature globally. That way, tuning does not quietly turn coverage off.

It is not tagged Automate because deciding whether a match reflects legitimate application behavior is an engineering judgment the platform cannot make. It is Level 2 because the deployment, selection, and mode activities meet the mandatory detection and enforcement obligations, while tuning sustains their usefulness.

### NE-3.3: Trusted DNS Service

**Description:** Trusted DNS Service puts the program's general-purpose name resolution on a managed resolver whose policy the program owns, rather than leaving each host to consult whatever recursive server its network happens to offer. Choose and stand up that service, author the rules deciding which domains it will answer for, host and sign the domains the program is authoritative for, and set the deployment standard covering signature validation and encrypted resolver transport. This is the outward-facing resolution tier of the capability, paired with the internal-name resolution its Private DNS Service sibling provides.

**NIST Control Mapping:**

- **SC-20 (partial):** claimed for Managed DNS Hosted Domains, which covers the control's two parts. First, it returns authoritative data for the program's own domains together with the origin authentication and integrity verification artifacts zone signing produces. Second, it publishes the delegation-signer records that indicate a child zone's security status and let a resolver verify the chain of trust down the hierarchy. The base is cited because SC-20's only live Rev 5 enhancement, SC-20(2), extends the obligation to internal queries, which is the sibling Private DNS Service's scope rather than this outcome's, and SC-20(1) was withdrawn into the base. SC-20 is one of the three Rev 5 controls written specifically for name and address resolution. No outcome outside this capability claims any of them, so this outcome and its Private DNS Service sibling hold the claims across them.
- **SC-21 (partial):** claimed for Secure DNS Deployment Guidelines, which has the resolver request and verify origin authentication and integrity on the responses it accepts from authoritative sources, precisely the control's requirement. The base is cited because SC-21(1) was withdrawn and incorporated into it, leaving no live enhancement to cite instead.
- **SC-22 (partial):** claimed for Managed DNS Service Selection, which provisions the resolution service redundantly and separates the externally-reachable authoritative role from the internal recursive role. Publicly answerable servers therefore carry no internal-only records, which matches the fault tolerance and the internal and external role separation the control names. SC-22 has no enhancements in Rev 5, so the base is cited.
- **Declined:** Managed DNS Firewall Rules carries no independent citation. The threat-intelligence-driven blocking of known-malicious domains and the monitoring of what the resolver catches are owned by the sibling DNS Advanced Protection outcome in this same capability. Filtering egress destinations by URL and site category at the boundary is Network Firewall's SC-7(8) claim. Thus, that activity expresses the resolution policy those mechanisms sit around rather than opening a control of its own. The outcome makes no SI-4-family claim, leaving query telemetry and malicious-activity detection to DNS Advanced Protection, to the sibling IDPS outcome's SI-4(1) system-wide detection view, and to the Operate pillar's DNS query collection. SC-8 is not claimed for the encrypted resolver transport the deployment standard requires, since the transmission-protection obligation is the Data domain's. Cleartext resolution still running where that standard has not reached is found by Network Management and Segmentation's Insecure Services and Protocols outcome's discovery rather than here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the managed resolver, its rule set, the program's authoritative zones, and the secure-deployment standard all apply wherever general-purpose resolution can reach the public hierarchy and an internet-reachable managed service.
- **Air-Gapped/Isolated:** excluded. An isolated enclave can reach neither the public DNS hierarchy nor an internet-reachable managed resolver, so its resolution is served instead by Private DNS Service's Custom DNS for Restricted Resolution.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy segments resolve locally inside the zones IT/OT Zone and Conduit Segmentation governs rather than through the program's general-purpose outbound resolver.

**Affected Components:**

- **DNS Infrastructure:** the managed resolvers, the authoritative zones the program signs and delegates, and the DNS firewall rule set those resolvers answer under.
- **Compute, Device/Workstation, Application/API:** the servers, end-user devices, and application services whose resolution is pointed at the approved resolver and held to the validation posture and bypass prohibition the deployment standard sets.

**Security Impact:** Moderate, since TLS certificate validation still exposes most redirection a hostile resolver would attempt, though resolution integrity underlies a great deal of other traffic.

#### NE-3.3.1: Managed DNS Service Selection

**Description:** Select the managed DNS service the program's resolution will run on, provision it redundantly across availability zones or regions, separate the externally-reachable authoritative role from the internal recursive-resolution role so that publicly answerable servers hold no internal-only records, and record the resulting resolution architecture in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-22 (partial) mapping in both of its parts. Redundant provisioning removes the single point of failure the control's fault-tolerance requirement targets. Splitting the authoritative role from the recursive role is the internal and external role separation it names, realized concretely by keeping internal-only records out of the publicly answerable zones and in the sibling Private DNS Service's private zones instead. The architecture is documented in the CMP alongside the network topology records rather than deriving a separate plan. It is event-driven because the resolution design is revised when the estate's DNS footprint changes rather than on a fixed cadence.

#### NE-3.3.2: Managed DNS Firewall Rules

**Description:** Author the DNS firewall rule set that decides which domains the resolver will answer for, permitting the destinations the mission requires, denying the domain categories and named destinations program policy prohibits, and logging every allow and deny decision for review.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation. The threat-intelligence-fed blocking of known-malicious domains and the monitoring of what the resolver catches belong to the sibling DNS Advanced Protection outcome. Destination filtering by URL and site category at the egress boundary is Network Firewall's SC-7(8) claim. As a result, the rule set here states the program's resolution policy without opening a control of its own.

SC-7(5) is not reopened either, because a recursive resolver answers from a global hierarchy by default and is constrained by policy lists rather than standing on the deny-by-default boundary posture that enhancement describes.

It is the standing rule-enforcement layer at the resolution point rather than a pipeline-integrated scan or gate, so it is not tagged Automate.

#### NE-3.3.3: Managed DNS Hosted Domains

**Description:** Host the domains the program owns as authoritative zones on the managed service, sign each zone so its responses carry data origin authentication and integrity verification artifacts, and publish the delegation-signer records that let a resolver verify the chain of trust from the parent domain into any child zone.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-20 (partial) mapping across both parts of the control. Signing each hosted zone supplies the origin authentication and integrity verification artifacts returned alongside the authoritative answer. Publishing delegation-signer records indicates the security status of child zones and enables chain-of-trust verification within the hierarchy. The Key Management Plan (KMP) governs the zone-signing key material rather than this activity restating it. It is event-driven because zones and their delegations are added, re-signed, and rolled as the program's domain footprint changes rather than on a fixed cadence.

#### NE-3.3.4: Secure DNS Deployment Guidelines

**Description:** Enable signature validation on the program's recursive resolvers so every response accepted from an authoritative source is origin-authenticated and integrity-verified, require encrypted resolver transport on the paths that support it, prohibit hosts from bypassing the approved resolver, and record the resulting secure-DNS deployment standard in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-21 (partial) mapping. The control's obligation is to request and perform data origin authentication and integrity verification on responses received from authoritative sources, which is what validation on the recursive resolver does. The base is cited because SC-21(1) was withdrawn and incorporated into it in Rev 5. The encrypted transport the standard requires is not claimed under SC-8, since that obligation belongs to the Data domain's encryption outcomes. The bypass prohibition is what keeps the SC-20 and SC-22 posture the sibling activities set from being sidestepped by a host pointed at an unapproved resolver.

It is event-driven because the standard is revised as resolver capability and transport support change rather than on a fixed cadence.

### NE-3.4: Private DNS Service

**Description:** Private DNS Service answers the names that exist only inside the program's own networks, so an internal hostname or a platform service fronted by a private endpoint resolves to a private address and never to a public one. Stand up the private zones holding those records and link them to the networks allowed to resolve them, and integrate the private-endpoint zones so a service reached through Private Connectivity resolves to its endpoint rather than to the provider's public address. Additionally, build the custom resolver configuration that isolated enclaves depend on where no public or cloud-managed resolver can be reached. Where Trusted DNS Service faces outward, this outcome holds the inward-facing half of the same role separation.

**NIST Control Mapping:**

- **SC-20(2) (partial):** the enhancement extends the authoritative-source obligation to internal name and address resolution queries, and this outcome is the program's internal authoritative source. Managed Private DNS for Private Resolution holds the internal-only records in zones bound to the networks permitted to resolve them. Managed Private DNS for Private Endpoints holds the provider-specific zones that resolve a private-endpoint-fronted service to its private address. The claim is partial in one respect an AO should see plainly, since managed private zone services commonly offer no signing capability. The integrity-artifact dimension is satisfied where the platform supports it. Otherwise, it rests on a private zone being resolvable only from inside the program's own networks, which leaves no off-network position from which a response could be spoofed. Where a program's categorization will not accept that, the residual gap is recorded through the framework's existing exception and risk-acceptance workflow.
- **SC-22 (partial):** claimed for Custom DNS for Restricted Resolution, the second independent claimant of that control alongside Trusted DNS Service's Managed DNS Service Selection. It is cleanly disjoint from that claim in scope. That claim architects the connected estate's managed resolver service, while this one architects resolution for an enclave with no upstream at all. There, redundancy has to be built from local resolvers and the internal role is the only role present. Because this is an independent claim scoped to a distinct environment rather than a joint claim, the sibling's SC-22 claim is left unchanged, following the independent-claim pattern this domain uses for its shared SC-7 and AC-4 bases.
- **Declined:** the SC-20 base is not reopened, because the sibling Trusted DNS Service holds it for the external queries against the domains the program publishes, and the base and the enhancement cover disjoint query populations by their own wording. Managed Private DNS for Private Endpoints does not reopen Private Connectivity's SC-7(4) claim either. That outcome projects each service into the program's address space and removes its public path, while this activity is what makes a client actually take that interface, an inherited dependency rather than a second claim on the same control. The outcome makes no SI-4-family claim, since resolution telemetry and malicious-activity detection belong to DNS Advanced Protection and the sibling IDPS outcome.

**Deployment Type:**

- **Cloud, Hybrid:** the managed private zones and the private-endpoint zones both activities provision are cloud and hybrid constructs, existing only where a cloud platform supplies them.
- **On-Premises, Air-Gapped/Isolated:** carried on the strength of Custom DNS for Restricted Resolution alone, because the two managed-private activities have no disconnected or purely on-premises equivalent. That exception is noted in each of their own guidance per the Deployment Type union rule.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy segments resolve within the zone boundaries IT/OT Zone and Conduit Segmentation governs, using the local, statically-configured resolution their device baselines establish rather than this outcome's managed and custom resolver constructs.

**Affected Components:**

- **DNS Infrastructure:** the private zones, their network links, and the redundant local resolvers an enclave's restricted resolution is built from.
- **Compute, Storage/Database, Application/API:** the internal hosts, private-endpoint-fronted data services, and application services whose names these zones answer for, so a client reaches a private address rather than a public one.

**Security Impact:** Moderate, since disabling each service's public network path under Private Connectivity keeps a misresolved name from reaching a public endpoint at all.

#### NE-3.4.1: Managed Private DNS for Private Resolution

**Description:** Provision the managed private DNS zones that hold the program's internal-only records and link each zone to the virtual networks permitted to resolve it, so internal names are answered from inside the program's own networks and are never published to the public hierarchy.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the internal-zone dimension of the outcome's SC-20(2) (partial) mapping by standing up the authoritative source for the program's internal name and address resolution queries and scoping each zone to the networks entitled to it. Its applicability is narrower than the outcome's Deployment Type, since managed private zones are a cloud and hybrid construct and an enclave with no cloud platform beneath it is served by Custom DNS for Restricted Resolution instead.

It is event-driven because zones and network links are created as internal namespaces and networks are onboarded rather than on a fixed cadence.

#### NE-3.4.2: Managed Private DNS for Private Endpoints

**Description:** Wire each private endpoint into its provider-specific private DNS zone and bind that zone to the resolving networks, so a platform service fronted by a private endpoint resolves to the endpoint's private address rather than to the service's public one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the private-endpoint dimension of the outcome's SC-20(2) (partial) mapping and completes, without reopening, Private Connectivity's SC-7(4) claim. That outcome provides the managed interface and removes the public path, while resolution is what actually sends a client to the endpoint instead of to an address it can no longer use. The DNS resolution correctness that Private Network Endpoint Monitoring watches for is the posture set here. Like its sibling zone activity, its applicability is narrower than the outcome's Deployment Type because private endpoints and their zones are cloud and hybrid constructs. It is event-driven because zones are wired as endpoints are provisioned rather than on a fixed cadence.

#### NE-3.4.3: Custom DNS for Restricted Resolution

**Description:** Build the custom resolver configuration for enclaves that can reach no public or cloud-managed resolver, standing up redundant local resolvers with internal root hints and conditional forwarders, denying any upstream path off the enclave, and documenting the resulting resolution architecture in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-22 (partial) mapping as the second independent claimant of that control, scoped to an enclave with no reachable upstream. Redundant local resolvers supply the fault tolerance the control requires, while internal root hints with no off-enclave path make the internal role the only role the architecture has, which is the same role separation Trusted DNS Service's Managed DNS Service Selection reaches from the opposite direction. It is what makes the Air-Gapped/Isolated and On-Premises entries in the outcome's Deployment Type meaningful, since neither managed private zone activity applies there. The architecture is documented in the CMP alongside the network topology records rather than deriving a separate plan.

It is event-driven because the resolver configuration is revised as the enclave's internal namespace changes rather than on a fixed cadence.

### NE-3.5: DNS Advanced Protection

**Description:** DNS Advanced Protection treats resolution as a security decision rather than a lookup, refusing to answer for domains a threat-intelligence feed already knows to be hostile and reading the query stream itself as evidence of compromise. Subscribe the program's resolvers to a managed threat-protection feed that blocks known-malicious, newly-registered, and algorithmically-generated domains, and analyze query telemetry for the tunneling, beaconing, and exfiltration patterns that abuse DNS as a covert channel. Additionally, reconcile the program's own records against the resources they point at so a stale entry cannot be reclaimed by someone else. This is the threat-detection tier riding on the resolution infrastructure Trusted DNS Service and Private DNS Service stood up, and it is the layer both of those outcomes deferred their SI-4-family scope to.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed at the base as an independent claim scoped to the resolution layer. Managed DNS Threat Protection deploys the detection-and-blocking mechanism at the resolver so that queries are matched against indicators of potential attack as they are asked. Dangling DNS Records Detection watches the program's own zones for the attack surface an incomplete decommissioning leaves behind. The base is cited because no enhancement describes threat-intelligence-driven refusal at a name resolver. The claim takes its own place in a control the framework splits across many monitoring surfaces by the subject each observes. Among them are the ones the sibling IDPS outcome enumerates, namely Secrets and Credentials Detection, Unpatchable/Legacy Asset Compensating Controls, Endpoint Detection, and this capability's Network Telemetry and Security Posture Visualization. None of those observes name resolution.
- **SI-4(18) (partial):** claimed for Malicious DNS Activity Monitoring. It is cited at the enhancement level because the enhancement obliges analysis of traffic at interior points within the system to detect covert exfiltration of information. A resolver watching for tunneling, beaconing, and data smuggled inside query names is that interior point analyzing that covert channel. The Data domain's Data Loss Prevention (DLP) and Monitoring holds SI-4(18) at a second, disjoint scope by analyzing outbound content at the program's egress points. The two are disjoint because a DLP engine reads the content of a session this outcome's query-stream analysis never observes.
- **Declined:** Network Firewall's SC-7(10) claim is not reopened, because that claim decrypts outbound TLS at the boundary to inspect otherwise-opaque content. A DNS covert channel carries its payload in the query name itself and never forms the session that claim inspects, so the two cover different exfiltration paths. SC-20, SC-21, SC-22, and SC-20(2) are deliberately untouched, since Trusted DNS Service and Private DNS Service hold them for the integrity and architecture of resolution itself, whereas this outcome judges what is being resolved and by whom. Both of those outcomes state that they make no SI-4-family claim precisely so this one can. The monitoring here spans the public and private tiers alike, since a stale record and an abused query stream occur in an internal zone as readily as an authoritative one. SI-4(7) is not claimed for the blocking action, because a threat-protection feed refuses a curated list of destinations preventively rather than terminating an event it has itself detected as suspicious. The enhancement is also already held at three disjoint scopes by IDPS Mode Configuration, Endpoint Detection's EDR Blocking/Enforcement Mode, and the Artificial Intelligence domain's Extraction Abuse Monitoring. SI-4(24) is likewise not claimed, since this outcome consumes a vendor's indicator feed rather than discovering, collecting, and distributing indicators, which is Endpoint Detection's obligation. SI-4(1) is left with the sibling IDPS outcome, whose system-wide detection view these DNS detections are connected into rather than duplicated beside. Dangling DNS Records Detection opens no CM-8 claim of its own, because a record pointing at a released resource is the residue of an incomplete decommissioning. The obligation to clear it belongs to Device and Infrastructure's Resource Decommissioning Governance CM-8 (partial) claim, which this activity feeds in the same way Orphaned Resource Detection feeds Secure Decommissioning Procedures.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** threat-intelligence-driven refusal, query-stream analysis, and zone reconciliation all apply wherever the program's resolvers carry an upstream path and answer for records pointing at live resources.
- **Air-Gapped/Isolated:** excluded. An enclave's resolvers answer only internal names with no upstream path, leaving nothing for a threat-intelligence feed to reach or block and no external destination a covert channel could carry data to.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy segments resolve locally inside the zones IT/OT Zone and Conduit Segmentation governs, matching the exclusions both sibling DNS outcomes make.

**Affected Components:**

- **DNS Infrastructure:** the resolvers the threat-protection feed is attached to, the query telemetry read for abuse, and the authoritative and private zones reconciled against the resources their records point at.
- **Compute, Device/Workstation, Application/API:** the servers, end-user devices, and application services whose queries are held to the feed's refusal decision and whose behavior a tunneling, beaconing, or exfiltration detection is attributed to.

**Security Impact:** Low, because egress firewall policy, URL filtering, and IDPS already constrain and inspect the outbound traffic a malicious domain or DNS tunnel depends on.

#### NE-3.5.1: Managed DNS Threat Protection

**Description:** Subscribe the program's resolvers to a managed DNS threat-protection feed and configure it to refuse resolution for the domains that feed classifies as known-malicious, newly-registered, or algorithmically generated, returning a sinkhole response rather than a silent failure so every blocked attempt stays attributable to the host that made it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SI-4 (partial) mapping by putting a detection decision in front of every query the program asks.

It is tagged Automate, unlike the sibling Trusted DNS Service's Managed DNS Firewall Rules, because the feed adds and retires malicious domains continuously without a human curating the list, which replaces the manual blocklist maintenance that hand-authored resolution policy would otherwise require. The hand-authored policy remains that activity's, and this one layers threat intelligence over it. Sinkholing rather than returning a bare failure is what makes a blocked attempt investigable, since the querying host, the domain, and the time are all preserved. Newly-registered-domain blocking is the category most likely to catch legitimate business destinations, so the exception path for releasing one, and every exception granted, is recorded in the CMP alongside the resolution policy.

#### NE-3.5.2: Malicious DNS Activity Monitoring

**Description:** Analyze the resolvers' query telemetry for the behavioral signatures of DNS abuse, such as high-entropy or oversized labels, unusual record types, excessive subdomain cardinality beneath a single parent, and fixed-interval query rhythms, and raise an alert into the program's central network telemetry platform on each detection of tunneling, beaconing, or exfiltration.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(18) (partial) mapping, because the resolver is the interior point the enhancement asks an organization to analyze and DNS tunneling is the covert exfiltration channel it names. It is the query-telemetry and malicious-activity detection that both Trusted DNS Service and Private DNS Service declined in favor of this outcome.

It is tagged Automate because behavioral analysis of a query stream at production volume is tool-driven by necessity, since no manual log review reaches it. Detections are delivered into the Centralized Network Telemetry and Analytics Platform that the sibling Network Telemetry and Security Posture Visualization outcome established, where they join the correlated view the sibling IDPS outcome's SI-4(1) claim maintains. Their triage and response belong to the Operate pillar rather than being performed here. A detection that fires on legitimate high-cardinality behavior, such as content delivery and telemetry services, is suppressed to the specific parent domain rather than to the technique.

#### NE-3.5.3: Dangling DNS Records Detection

**Description:** Reconcile every record in the program's authoritative and private zones against the resource it resolves to on a continuous cycle, and flag each alias, CNAME, or address record whose target has been deprovisioned or released so the record is retired before someone else can claim that target and answer for the program's name.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the attack-surface dimension of the outcome's SI-4 (partial) mapping and opens no inventory control of its own. A record left pointing at a released storage account, load balancer, or platform endpoint is the residue of an incomplete decommissioning. Findings are therefore routed into Device and Infrastructure's Resource Decommissioning Governance for disposition under the CM-8 (partial) claim that outcome already holds, exactly as Orphaned Resource Detection routes its own findings into Secure Decommissioning Procedures. The exposure is serious because the released target is usually re-claimable by anyone, so whoever next allocates that name in the provider's namespace inherits the program's subdomain and can serve content, receive credentials, or obtain a certificate under it.

It is tagged Automate because reconciling a zone's records against live resource state is enumeration no operator performs by hand. It is Level 2 because the threat-protection and monitoring activities meet the mandatory detection obligations, while this reconciliation removes an exposure rather than independently gating ATO.

### NE-3.6: Native Email Messaging Service

**Description:** Native Email Messaging Service covers the case where a program operates its own mail transfer agent and mailbox store in-boundary rather than consuming email as an enterprise-inherited service. The most common example is a distributed team collaborating through a single accreditation boundary with no dependency on external DoD365 or service-branch NIPR/SIPR mail. Deploy and harden the mail platform, enforce transport encryption and internal sender authentication, and filter the spam, phishing, and attachment-borne threats that fall to the program itself to catch once it is the one operating the mail service. This outcome does not apply where email remains enterprise-inherited, the ordinary case the framework otherwise assumes.

**NIST Control Mapping:**

- **SI-8 (partial):** claimed across two slices, Internal Sender Authentication (DKIM/SPF/DMARC) and Anti-Spam and Anti-Phishing Filtering, which are the sender-trust and content/reputation halves of one spam-protection function. This follows the same shared-control pattern Device and Infrastructure's Malicious Code Protection uses across its own five activities. The base is cited for the sender-authentication slice because neither of SI-8's two live Rev 5 enhancements, SI-8(1) Central Management and SI-8(2) Automatic Updates, describes sender-authentication-based filtering more precisely than the base control's detect-and-act-on-unsolicited-messages intent. No other outcome claims SI-8.
- **SI-8(2) (full):** claimed for Anti-Spam and Anti-Phishing Filtering, whose filtering engine updates its reputation and content-classification models automatically without a human curating each rule. That automatic updating of the spam protection mechanism is the whole of the enhancement, which is why the claim is full rather than partial.
- **SI-3 (partial):** claimed for Attachment and Content Malware Scanning, a second independent claim disjoint from Device and Infrastructure's Malicious Code Protection. That outcome blocks malicious code at on-device execution across the endpoint and compute fleet. This activity instead inspects attachment content at the mail transfer point before a message is ever delivered to a host, a pre-delivery content-layer scan rather than an on-execution device-layer block.
- **Declined:** Email Platform Selection and Deployment opens no independent claim, because it is architecture and stand-up work whose security properties land in the sibling activities' claims and in Identity's Single Sign on (SSO), which its SMTP authentication inherits rather than reopens. Mail Transport Encryption is likewise not claimed under SC-8, matching the sibling Trusted DNS Service capability's Secure DNS Deployment Guidelines. Transmission confidentiality and integrity is the Data domain's TLS Encryption Enforcement outcome's claim, and this activity enacts that standard for the mail transport protocol rather than reopening it. No SC-7 or AC-4 claim is made anywhere in this outcome, since it is scoped to a single accreditation boundary with no external mail exchange or cross-boundary relay. A deployment that did cross a boundary would pull in Network Boundary Security's cross domain solution and boundary-protection outcomes instead, which this outcome does not attempt to cover.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** all five activities apply wherever a program stands up its own mail platform, including a fully disconnected enclave. A native, self-hosted service requires no path to the public internet or to an enterprise mail relay the way the excluded enterprise-inherited case would.
- **Cyber-Physical System (OT/ICS):** excluded. This is a messaging and collaboration service, not a control-system function. An OT engineer who uses it does so as an ordinary IT user through the endpoint and VDI tier Device and Infrastructure already covers, not as part of the OT environment itself.

**Affected Components:**

- **Self-Hosted Third-Party Application (COTS):** the mail transfer agent and mailbox store, a complete self-hosted software product the program deploys and operates as-is. No dedicated messaging-service sub-value exists elsewhere in the Affected Components taxonomy, so this is the closest true fit rather than a forced generic Network Infrastructure citation.
- **Virtual Desktop Infrastructure (VDI):** the client tier the distributed team reaches the service through in the scenario this outcome is written for, namely the consuming endpoint rather than the mail platform itself. Trusted DNS Service draws the same distinction when it cites the endpoints that consume resolution separately from the resolver.

**Security Impact:** Moderate, because host-based Malicious Code Protection still catches attachment-borne malware on execution, the Data domain's DLP still watches the egress path, and Identity's authentication controls still bound the blast radius of a phished credential. The gap this outcome closes is real once a program takes on running its own mail service, but it is not the sole layer standing between a phishing email and compromise.

#### NE-3.6.1: Email Platform Selection and Deployment

**Description:** Select and deploy the mail transfer agent and mailbox store, size the deployment for the distributed team's expected volume and redundancy needs, and tie SMTP authentication to the program's identity platform rather than a separate mailbox credential store.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity opens no independent NIST Control Mapping citation of its own, because standing up the platform and wiring its authentication to the identity platform inherits Identity's Single Sign on (SSO) and authentication controls rather than reopening them. The security properties an AO would look for land in the sibling transport, authentication, and filtering activities instead.

It is Level 1 as the floor the other four activities build on. It is event-driven because the deployment's sizing and redundancy posture is revised as the distributed team's footprint changes rather than on a fixed cadence.

#### NE-3.6.2: Mail Transport Encryption

**Description:** Enforce TLS between every mail transfer agent hop and on client submission connections, and prohibit fallback to an unencrypted transport.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is not claimed under SC-8, matching the sibling Trusted DNS Service capability's Secure DNS Deployment Guidelines. Transmission confidentiality and integrity is the Data domain's TLS Encryption Enforcement outcome's claim, and this activity enacts that standard for the mail transport protocol specifically rather than reopening it.

It is Level 1 because unencrypted mail transport would leave message content and credentials readable in transit. It is not tagged Automate because enforcing a transport configuration is a standing enforcement setting rather than a pipeline-integrated scan or gate.

#### NE-3.6.3: Internal Sender Authentication (DKIM/SPF/DMARC)

**Description:** Sign outbound mail with DKIM, publish an SPF record for the internal mail domain, and set a DMARC policy that quarantines or rejects mail failing both checks, tightening the policy from monitor to enforcement once sender coverage is verified.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries one of the outcome's two SI-8 (partial) slices. Sender authentication is the mechanism that lets the sibling Anti-Spam and Anti-Phishing Filtering activity's spam-protection decision trust or distrust a message's claimed origin rather than filtering on content signals alone, which is why the two are cited under the same control as distinct slices of one spam-protection function. SI-8 is cited at the base for this slice because neither of its two live Rev 5 enhancements, SI-8(1) Central Management and SI-8(2) Automatic Updates, describes sender-authentication-based filtering more precisely than the base control's detect-and-act-on-unsolicited-messages intent. SI-8(2) is claimed instead by the sibling Anti-Spam and Anti-Phishing Filtering activity, since its filters are the mechanism that updates automatically.

It is event-driven because the DMARC policy is tightened from monitor to quarantine to reject as sender coverage is verified through aggregate reports rather than on a fixed cadence. The interim monitor-mode period, along with the record of when enforcement was reached, is recorded in the CMP.

#### NE-3.6.4: Anti-Spam and Anti-Phishing Filtering

**Description:** Deploy content- and reputation-based spam and phishing filtering on inbound mail, and quarantine or reject messages that match, so a user is not left to judge a malicious message's legitimacy unaided.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's other SI-8 (partial) slice, namely the content- and reputation-based half of the spam-protection function that the sibling Internal Sender Authentication (DKIM/SPF/DMARC) activity's sender-trust signal feeds into. It also carries the outcome's SI-8(2) (full) mapping, because its reputation and content-classification models update automatically rather than waiting on a manual definition push.

It is tagged Automate because the filtering engine's reputation and content-classification models update continuously without a human curating each rule, which is the same reasoning the sibling capability's Managed DNS Threat Protection carries for its own threat-intelligence feed. Messages this activity blocks or quarantines feed the Manage pillar's Security Awareness and Training Program as real-world phishing samples rather than being discarded once actioned.

#### NE-3.6.5: Attachment and Content Malware Scanning

**Description:** Scan every inbound and outbound attachment for known and novel malicious code before the message is delivered or relayed, and quarantine any message whose attachment fails the scan.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-3 (partial) mapping, a second independent claim of that control disjoint from Device and Infrastructure's Malicious Code Protection. That outcome blocks malicious code at on-device execution across the endpoint and compute fleet, while this activity inspects attachment content at the mail transfer point before a message is ever delivered to a host. In other words, it is a pre-delivery content-layer scan rather than an on-execution device-layer block. SI-3 is cited at the base for the same reason Malicious Code Protection's own claim is, since none of its Rev 5 enhancements describes attachment scanning at a messaging gateway more precisely than the base control's malicious-code-protection intent.

It is not tagged Automate, matching every activity in the sibling Malicious Code Protection outcome, because it is an ongoing content-inspection service rather than a pipeline-integrated gate that replaces a manual review step.

### NE-3.7: External Attack Surface Management

**Description:** External Attack Surface Management looks at the program from the outside, enumerating what an attacker starting with nothing but a domain name and an address range can already see, which is routinely more than the internal inventory records. Discover the internet-facing assets and exposed services attributable to the program, find the shadow IT and unsanctioned cloud resources standing outside its provisioning process, watch the external sources where the program's credentials and secrets surface after a leak, and drive every finding to an owner and a corrective action. This is the only outcome in the capability that observes the program from a position it does not control, which is what lets it reach the exposures the inward-facing telemetry of its siblings is structurally unable to see.

**NIST Control Mapping:**

- **RA-5(4) (full):** maps onto this outcome part for part. Internet-Facing Asset and Exposure Discovery and Shadow IT and Unsanctioned Cloud Resource Discovery determine what information about the system is discoverable from outside it, and Exposure Finding Remediation Tracking drives the corrective actions the enhancement's second half requires. No other outcome claims the enhancement. It is cited rather than the RA-5 base, which is already held as a two-way partial by Vulnerability Scanning (Endpoint Detection) and Risk-Based Prioritization Criteria (Vulnerability and Patch Management) for the authenticated, inside-out scanning of known assets. This outcome's discovery takes the opposite posture, unauthenticated and outside-in, and finds assets those scans never had a target for.
- **AU-13 (partial), AU-13(1) (partial):** claimed for Leaked Credential and Exposed Secret Monitoring. This is the claim the Identity domain's Secrets and Credentials Detection anticipated when it scoped its own SI-4 citation to internal organizational systems, specifically because AU-13 addresses the external open-source and public information sites it does not watch. The base carries the monitoring of those sites, and AU-13(1) carries the automated mechanisms that determine whether the program's information has been disclosed there. Both are partial because credentials and secrets are one class of the organizational information AU-13 spans rather than all of it.
- **Declined:** this outcome routes rather than re-claims wherever its findings land in someone else's territory. An internet-facing asset absent from the inventory is fed into the CM-8(3) discovery process Asset Management holds jointly. A resource still reachable after it should have been retired goes to Resource Decommissioning Governance's CM-8 (partial) claim, and a name resolving to a released target belongs to the sibling Dangling DNS Records Detection, which already feeds that same claim. This is the same deference those activities practice toward each other. It keeps an outside-in view that necessarily rediscovers everything from adding a second voice to every inventory control in the framework.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** an outside-in view reaches whatever the program exposes from a provider's platform, from its own facilities, or across both, and the external sources leaked credentials and secrets surface in are the same wherever the estate sits.
- **Air-Gapped/Isolated:** excluded. An isolated enclave presents no external attack surface to observe and has no external sources its credentials could surface in.
- **Cyber-Physical System (OT/ICS):** excluded. OT and legacy segments reach the outside only through the boundaries Network Boundary Security governs, which are themselves in scope here as the program's internet-facing surface.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the internet-facing hosts, exposed storage, and reachable services and interfaces an observer holding no credentials can enumerate, including the shadow resources standing outside the program's provisioning path.
- **Network Infrastructure:** the domains, address ranges, and edge devices the outside-in enumeration attributes to the program and reconciles against the authoritative inventory.
- **Identity Platform:** the accounts and credentials whose appearance in external breach, paste, and public repository sources is monitored and driven into revocation and rotation.

**Security Impact:** High, because an asset the program does not know is internet-facing receives none of its other controls by definition. It sits outside the patching schedule, the baseline, the monitoring, and the boundary, so it lacks precisely the compensating coverage that would ordinarily soften a discovery gap.

#### NE-3.7.1: Internet-Facing Asset and Exposure Discovery

**Description:** Continuously enumerate, from outside the program's own networks, the domains, subdomains, address ranges, certificates, and exposed services attributable to the program, and reconcile that outside-in view against the authoritative inventory so that anything present externally but unrecorded internally is investigated.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the discoverable-information half of the outcome's RA-5(4) (full) mapping by determining what the system exposes to an observer who holds no credentials and no inventory. Attribution rather than scanning is the hard part. An asset registered under a program domain, presenting a certificate naming one, or sitting in an address block the program was allocated is the program's whether or not anyone recorded it, and the reconciliation against the authoritative inventory is what turns a list of hosts into a list of unaccounted-for exposures. Findings that resolve to an unrecorded component are fed into the CM-8(3) discovery process that Asset Inventory and Discovery (Asset Management) holds jointly. Findings that resolve to a resource which should already have been retired go to Resource Decommissioning Governance, in the same way Dangling DNS Records Detection routes its own, and no inventory control is re-claimed here.

It is tagged Automate because outside-in enumeration at internet scale is tool-driven by necessity. It is Level 2 because Asset Management meets the mandatory inventory obligation, while this view corrects it from a position that inventory cannot occupy.

#### NE-3.7.2: Shadow IT and Unsanctioned Cloud Resource Discovery

**Description:** Identify the cloud subscriptions, tenants, storage buckets, and internet-facing services that were stood up outside the program's approved provisioning path, and bring each either under the program's inventory and governance or into decommissioning.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the discoverable-information half of the outcome's RA-5(4) (full) mapping and is scoped to infrastructure specifically. That scope separates it from SaaS Application Discovery and Security Posture Management (CASB) in the Identity domain's Third-Party Application and SaaS Access Governance. That activity discovers which applications the program's own identities sign in to, working inward from identity and traffic telemetry, while this one works inward from the outside to find compute and storage that the program is paying for or is attributable for and that no provisioning workflow ever touched. The two are complementary views of the same shadow-IT problem. A resource found here is expected to appear in neither the inventory nor the identity telemetry, which is precisely why an external vantage point is needed to see it. Disposition is not this activity's to perform. A resource brought under governance enters through Secure Resource Provisioning (Asset Lifecycle) and Resource Tagging and Ownership Strategy (Asset Management), and one that should not exist goes to Secure Decommissioning Procedures, so neither CM-8 claim in that domain is reopened.

It is tagged Automate because the discovery runs continuously against provider and internet-wide data rather than through a periodic manual audit. It is Level 2 for the same reason as its sibling discovery activity.

#### NE-3.7.3: Leaked Credential and Exposed Secret Monitoring

**Description:** Monitor the external sources where organizational credentials and secrets surface after a leak, such as paste sites, breach and combolist dumps, public code repositories, and criminal marketplaces, for material attributable to the program, and drive every confirmed exposure into immediate revocation and rotation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-13 (partial) and AU-13(1) (partial) mappings. The base covers monitoring the open-source and public information sites where unauthorized disclosure shows up, while the enhancement covers the automated mechanisms that determine whether the program's information is among what has been disclosed. The heading's qualifier is a permanent scope boundary against the Identity domain's Secrets Exposure Monitoring, which watches the program's own chat, ticketing, logs, object storage, and container images under its SI-4 claim. That outcome's guidance cites AU-13 by name as the control it is not claiming precisely because its surfaces are internal, and this activity is the external counterpart it was pointing at. Remediation is executed elsewhere, so no IA-5-family claim is opened. A leaked person-entity credential runs through the Identity domain's account and authenticator controls, and a leaked secret runs through Secrets and Credentials Protection.

It is tagged Automate because attribution against continuously refreshed external corpora is not work an analyst can perform by hand. Its Recurring cost is Moderate because the capability is characteristically bought as a subscription to those corpora rather than built.

#### NE-3.7.4: Exposure Finding Remediation Tracking

**Description:** Track every exposure this outcome surfaces from discovery through closure by assigning it an owner, a corrective action, and a due date drawn from the remediation service levels the VPMP sets, and escalate the findings that pass it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the corrective-action half of the outcome's RA-5(4) (full) mapping, since the enhancement is satisfied only when what is found to be discoverable is actually acted on rather than merely catalogued. It measures against the timeframes the Vulnerability and Patch Management Plan (VPMP) already establishes rather than setting its own, so no SI-2-family claim is reopened. An exposure that cannot be closed within them is dispositioned through Exception and Risk Acceptance Workflow (Vulnerability and Patch Management) under the RA-7 (partial) claim that activity holds.

It is Process rather than Technical because the work is ownership assignment and escalation over findings the sibling activities produce. For that reason it is not tagged Automate, even where the tracking is recorded in the same issue tracker the Implementation Plan uses.

### NE-3.8: OT/Legacy Passive Monitoring

**Description:** OT/Legacy Passive Monitoring turns the repetitiveness of industrial traffic into a detection, since a process network's conversations are fixed, periodic, and few, which makes a profile of normal achievable there in a way it never is on an IT network. Profile each OT and legacy segment from the taps already listening to it, and tune the platform's rules and models so deviation from that profile, which is meaningful on its own, registers as an anomaly. Alert a human operator when one occurs without ever acting on the traffic or the device, and re-profile after an authorized change so the new normal becomes the baseline. This is the sensing arm the capability reserves for the one asset class that can be observed but never touched, feeding the zone-conduit flow observation IT/OT Zone and Conduit Segmentation defers here.

**NIST Control Mapping:**

- **SI-4(13) (partial):** maps onto this outcome part for part, which is why the sibling IDPS outcome explicitly declined it for signature tuning and reserved it here. Passive Network Baseline Profiling analyzes the segments' communications traffic and event patterns and develops the profiles representing common patterns that the enhancement's first two parts require. Anomaly Detection Rule/Model Tuning uses those profiles to tune the monitoring devices, which is its third part outright, and Baseline Re-Profiling After Authorized Change keeps the profile true to the process it represents.
- **SI-4(5) (partial):** claimed for Anomaly Alerting and Operator Notification, and it is the precise enhancement for this path rather than a convenient one. It obliges the system to alert defined personnel on indications of potential compromise and stops there, imposing no response obligation, whereas SI-4(7) would require an automated action to terminate the event. That action is what an OT network cannot accept, since dropping a session or isolating a controller on a live process can itself produce the safety consequence the monitoring exists to prevent. Thus, the heading's human-in-the-loop qualifier is a design constraint rather than a caveat. The enhancement is split by the class of system generating the indication. Endpoint Detection's EDR Passive/Audit Mode holds it for endpoint telemetry, drawing the same alert-without-response distinction from its own blocking-mode sibling. The Data domain's Database and Storage Threat Detection holds it for the data services, the Operate pillar's Identity Threat Detection holds it for the identity platform, and this outcome holds it for OT segment traffic.
- **Declined:** SI-4(7) is held at three disjoint scopes by IDPS Mode Configuration, Endpoint Detection's EDR Blocking/Enforcement Mode, and the Artificial Intelligence domain's Extraction Abuse Monitoring, and is not reopened. The SI-4 base is deliberately not reopened either, because the framework splits it across many monitoring surfaces by the subject each observes, none of them the OT segment traffic this outcome profiles. Instead, this outcome maps to enhancements that name its mechanisms exactly, the same discipline Network Firewall applies to SC-7. SI-4(11) is not claimed because it is written around outbound traffic at external interfaces, while this outcome profiles interior process-network conversations in both directions inside the OT zones. SI-4(4), held by the sibling capability's Industrial Protocol Filtering (DPI), is disjoint in both mechanism and posture. That claim determines an explicit sanctioned function-code allow-list and enforces it inline at a conduit, while this outcome learns a behavioral profile from a tap and never enters the traffic path. Nor does this outcome reopen the CM-6 (partial) claim Configuration Policy Orchestration's OT Baseline Configuration Drift Detection holds, which compares a device's captured configuration state against its hardening baseline, whereas this outcome profiles how devices talk to one another. It also leaves alone the CM-8 and CM-8(3) claims OT/Legacy Passive Protocol-Aware Discovery (Asset Management) holds, whose taps and sensors serve as the collection substrate here rather than being rebuilt or extended into an inventory function. AU-6 is not claimed either, because the alert here is generated by the monitoring mechanism at the moment of detection rather than produced by a review of audit records. This outcome is what IT/OT Zone and Conduit Segmentation's Zone-to-Zone Data Flow Monitoring was written to be fed by. The profiling and anomaly analysis performed here surfaces an anomalous or unauthorized zone-to-zone flow to that activity, which is why that activity correctly carries no citation of its own.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT and legacy equipment runs on those networks rather than being cloud-hosted, matching every other OT-scoped outcome in the framework, and all four activities apply wherever an OT or legacy segment exists.
- **Cloud, Hybrid:** excluded, since no activity under this outcome has a cloud-hosted equivalent.

**Affected Components:**

- **OT/ICS Device:** the industrial and legacy equipment whose conversations are profiled and whose departures from that profile register as anomalies, and which nothing here ever queries, probes, or commands.
- **OT/ICS Passive Network Monitoring:** the taps and sensor platform the profiling, tuning, and alerting all run on, reused from OT/Legacy Passive Protocol-Aware Discovery rather than newly placed.
- **Device/Workstation:** the control-room and security operations consoles the anomaly alerts are delivered to for human disposition.

**Security Impact:** Moderate, since conduit allow-listing and industrial protocol filtering already prevent most unauthorized OT traffic, leaving this outcome to detect what those preventive layers miss.

#### NE-3.8.1: Passive Network Baseline Profiling

**Description:** Observe each OT and legacy segment from the passive taps already listening to it across a full operational cycle, and develop a profile of the traffic and event patterns that segment normally exhibits, covering its conversing pairs, protocols and function codes, message rates, and periodicity.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the analyze-and-develop dimensions of the outcome's SI-4(13) (partial) mapping by producing the profile of common traffic and event patterns the enhancement requires before any tuning against it is possible. The observation window has to span a full operational cycle, including shift changes, batch or campaign transitions, and scheduled maintenance, because a legitimate pattern that occurs only quarterly will otherwise be learned as an anomaly and alert every time the plant runs correctly. It reuses the taps and sensors that OT/Legacy Passive Protocol-Aware Discovery (Asset Management) deployed rather than placing new collection on the segments. It is also strictly read-only, so nothing is queried, probed, or written, which is what makes profiling safe on equipment that active scanning can crash.

It is tagged Automate because the platform derives the profile from observed traffic at volume, which replaces a manual characterization of the process network that no engineer could sustain.

#### NE-3.8.2: Anomaly Detection Rule/Model Tuning

**Description:** Tune the passive monitoring platform's detection rules and statistical models against the developed profile so that departure from the learned normal is what registers as an anomaly, and record each tuning decision and its sensitivity setting in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the third part of the outcome's SI-4(13) (partial) mapping literally, namely the enhancement's obligation to use the traffic and event profiles in tuning the monitoring devices. It sits at Level 2 with the framework's other tuning activities, IDPS's Signature Fine-Tuning and Industrial Protocol Filtering's DPI Rule Tuning and False-Positive Management, because the control it carries lies outside the Moderate reference baseline. However, it differs from them in a way worth weighing at tailoring. Those refine a detection that already functions on vendor content, whereas a profile that has not been tuned into the platform produces no detection at all, so a program that relies on this detection treats the tuning as mandatory. Sensitivity is set with the control engineers who know which deviations carry process meaning, since operators learn to dismiss an anomaly console that cries wolf, and that dismissal is indistinguishable from having no detection.

It is not tagged Automate because the platform cannot judge what deviation matters on a given process. It is event-driven because tuning follows a profile revision rather than a fixed cadence.

#### NE-3.8.3: Anomaly Alerting and Operator Notification

**Description:** Alert the control-room operators and the security operations team whenever observed traffic departs from the profiled baseline, carrying the deviating conversation and its process context in the alert, and take no automated action against the traffic, the device, or the process.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(5) (partial) mapping by alerting defined personnel on system-generated indications of potential compromise. That obligation ends at the notification and asks for no response, which is why it is the right enhancement for a path that must not act. The disambiguation qualifier in the heading is literal, in the same sense as Configuration Policy Orchestration's OT Baseline Configuration Drift Detection and its Drift Alerting and Operator Notification. The anomaly routes to a person who decides the disposition, and no session is dropped, no port is shut, and no device is isolated. Alerts reach control-room operators as well as security operations, because judging whether a deviation reflects an intrusion or an unrecorded process adjustment requires knowledge of the process that a security analyst alone does not hold.

It is tagged Automate for the comparison and alert generation that replaces manual review of the traffic, never for a response, which is the same distinction the endpoint-side OT drift alerting draws.

#### NE-3.8.4: Baseline Re-Profiling After Authorized Change

**Description:** Re-develop the affected segment's profile after each authorized change to the process, control logic, or device population, triggered by the approved change record itself, so that the new normal becomes the baseline instead of a standing source of false anomalies.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the re-development dimension of the outcome's SI-4(13) (partial) mapping by keeping the profile representative of the process it describes as that process legitimately changes. The trigger matters as much as the work. Re-profiling runs from an approved change record produced by the CMP-governed change process, never from alert noise alone, because a profile rebuilt to quiet an unexplained anomaly would silently absorb an intrusion into the definition of normal. It is a defined step of an authorized change rather than a periodic exercise, which is why it is event-driven. It is Level 2 because the sibling activities meet the mandatory profiling, tuning, and alerting obligations, while re-profiling sustains their accuracy over the life of the plant.

### NE-3.9: GNSS/PNT Spoofing and Jamming Detection

**Description:** GNSS/PNT Spoofing and Jamming Detection is this capability's passive detection layer for the Global Navigation Satellite System (GNSS) signal that a program's aerial, space, or other Positioning, Navigation, and Timing (PNT)-dependent platform relies on. It extends the profile-normal-alert-on-deviation posture that Executive Order 13905's national PNT resilience policy calls for to the receiver's own reported output rather than to the RF signal chain. Profile each platform's normal GNSS receiver-reported signal and solution-quality characteristics, cross-check the GNSS-derived position and time against an independent onboard reference where the platform carries one, and alert the operator and any integrated platform contingency system the moment either check departs from the profiled baseline, without ever commanding the receiver, the antenna, or the navigation system directly. What is owned here is detection and notification, while the receiver hardware, anti-spoofing antenna design, and the platform's own fallback-navigation logic remain systems security engineering and mission engineering the SABER does not perform.

**NIST Control Mapping:**

- **SI-4(13) (partial):** claimed on the same basis OT/Legacy Passive Monitoring claims it for OT process-network traffic. PNT Signal Profiling and Spoofing/Jamming Indicator Detection analyzes the platform's GNSS receiver-reported signal and solution-quality metrics and develops the profile of common patterns the enhancement's first two parts require. Those metrics include satellite count and geometry, carrier-to-noise ratios, automatic gain control level, and position, velocity, and clock-bias jump magnitude. Cross-Source PNT Consistency Validation extends that same profile-and-tune mechanism to a second, independent data class, namely the divergence between the GNSS solution and the platform's onboard inertial or other independent reference. This is the enhancement's second disjoint holder in the framework. OT/Legacy Passive Monitoring holds it for OT process-network traffic, and this outcome holds it for GNSS/PNT receiver-output and cross-sensor consistency, two subjects neither profiling mechanism reaches. The two are tracked as separate slices rather than jointly, on the same subject-split basis the framework already applies to SI-4(5).
- **SI-4(5) (partial):** claimed for Spoofing/Jamming Alerting and Operator Notification, which alerts defined personnel on an indication of potential compromise and stops there, imposing no response obligation. This is the fifth disjoint holder of the enhancement. It joins Endpoint Detection's EDR Passive/Audit Mode for endpoint telemetry and the Data domain's Database and Storage Threat Detection for data services. It also joins the Operate pillar's Identity Threat Detection for the identity platform, and this same capability's OT/Legacy Passive Monitoring for OT segment traffic. This outcome adds GNSS/PNT signal and receiver-output telemetry as a fifth class of system generating the indication.
- **Declined:** SI-4(7) is deliberately not claimed, for the same reason OT/Legacy Passive Monitoring declines it. Consider an automated corrective action against a live PNT input on a vehicle or spacecraft in flight, such as forcing a receiver reset or a navigation-source switchover without a human or the platform's own validated contingency logic in the loop. Such an action risks producing the safety consequence the monitoring exists to prevent. Thus, the heading's human-in-the-loop qualifier is a design constraint rather than a caveat. The enhancement is already held at three disjoint scopes, namely IDPS Mode Configuration, Endpoint Detection's EDR Blocking/Enforcement Mode, and the Artificial Intelligence domain's Extraction Abuse Monitoring, and it is not reopened here. SC-5 was considered for the jamming half of this outcome, framing RF jamming as a denial-of-service attack against the PNT input, and is deliberately declined. SC-5 and its enhancements are written around safeguards the system employs to protect its own resources, bandwidth, and attack-launching capability, the pattern DDoS Protection, Input Validation, and Model Serving's API Abuse Protection all share. Jamming, however, denies an external RF signal upstream of any interface this outcome's controls reach. The symptom jamming produces at the receiver, namely loss of lock and degraded signal-to-noise ratio, is exactly what SI-4(5)'s alert-on-indication-of-compromise already captures. Citing SC-5 alongside it would map the same detection twice under a control whose safeguards this outcome does not implement. SA-8 was considered for a design-principle framing and is likewise declined. The security-engineering-principles work relevant to PNT resilience, such as designing in a redundant or independent PNT source at all, is exercised during the platform's own systems engineering. That is the same design-time activity Security Requirements Definition claims SA-8 for at the application layer. This outcome detects against whatever PNT architecture the platform's engineering already settled on rather than shaping that architecture, so the principle-derivation claim stays with that design work and is not reopened here. SC-45, SC-45(1), and SC-45(2) were considered for the timing half of PNT and are declined. The Operate pillar's Time Synchronization outcome already claims all three in full for disciplining the program's internal clocks against an authoritative source, including a GPS-backed appliance per that outcome's Custom NTP Servers activity. That claim assumes the authoritative source is trustworthy and disciplines internal clocks to it. This outcome asks the different question of whether the GNSS signal such a source depends on has itself been spoofed or jammed, a question SC-45 has no mechanism to ask. As a result, the two outcomes are complementary rather than overlapping, and neither claim is reopened by the other. CP-12 was considered for the degraded-mode handoff Spoofing/Jamming Alerting and Operator Notification feeds, on the same reasoning the Artificial Intelligence domain's Rollback/Kill-Switch Mechanism claims it for the safe mode a kill switch enters, and is declined here. That outcome builds the mechanism that executes a safe-mode transition. This outcome's alerting activity, by contrast, stops at declaring PNT trust status and notifying the operator and any integrated contingency system, without building or owning the platform's own logic that decides and executes a fallback. Where a program's platform contingency plan implements an actual PNT-loss safe mode, CP-12 belongs to whatever outcome builds that mechanism, tracked jointly with the Rollback/Kill-Switch Mechanism's own claim on the same reasoning. This outcome supplies the trigger condition rather than the safe mode itself. The receiver autonomous integrity monitoring algorithm, anti-spoofing antenna array design, and chip-scale atomic clock hardware that could otherwise compensate for or resist spoofing and jamming at the RF and receiver layer are deliberately out of scope. This is developmental program protection and systems security engineering that no SABER outcome currently performs, the same boundary the framework already draws for SR-9(1) anti-tamper technologies. It is likewise recorded as a gap rather than as a citation this outcome does not back with real activity.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** matching OT/Legacy Passive Monitoring's own list. The GNSS receiver, the independent reference sensor, and the monitoring logic run on the platform itself or on the fixed ground installation of a program whose PNT dependency is not airborne. An aerial or space vehicle is the Cyber-Physical System (OT/ICS) case that Deployment Type's own definition names. A platform in flight or on orbit is functionally air-gapped from enterprise networks for the duration of its mission. All three activities apply wherever a GNSS/PNT-dependent platform of this kind operates.
- **Cloud, Hybrid:** excluded, since no activity in this outcome runs in a cloud-hosted environment.

**Affected Components:**

- **Industrial Controller/SCADA:** the GNSS receiver itself, the taxonomy's own sensor example applied to a receiver operating alongside embedded industrial control hardware.
- **OT/ICS Passive Network Monitoring, Network Telemetry/Monitoring Platform:** the monitoring platform that collects and correlates receiver-reported and cross-source telemetry, even though what is collected here is signal-derived solution telemetry rather than Modbus or DNP3 traffic.
- **Device/Workstation:** the control-room or mission-operations console the alerting activity notifies, the same operator-facing surface OT/Legacy Passive Monitoring's own Affected Components lists for the same reason.

**Security Impact:** High

#### NE-3.9.1: PNT Signal Profiling and Spoofing/Jamming Indicator Detection

**Description:** Observe each platform's GNSS receiver-reported signal and solution-quality metrics (satellite count and geometry, carrier-to-noise ratios, automatic gain control level, and position, velocity, and clock-bias jump magnitude) across normal operation, develop a profile of what those metrics look like when the signal is genuine, and tune detection thresholds so a departure consistent with spoofing or jamming registers as an indicator.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the profile-and-tune dimensions of the outcome's SI-4(13) (partial) mapping for the GNSS receiver-output data class, which are the same two dimensions OT/Legacy Passive Monitoring's Passive Network Baseline Profiling and Anomaly Detection Rule/Model Tuning carry for OT process-network traffic. It reads only what the receiver already reports through its standard status and quality interface rather than probing or reconfiguring the receiver, which keeps this activity inside cybersecurity detection rather than crossing into receiver firmware or RF engineering.

It is tagged Automate because the platform derives and tunes the profile from observed telemetry at a rate no analyst could sustain by hand. Level of Effort is High and Time Estimation is Medium-term because standing up profiling across a fleet of platforms and their varied receiver models is a build spanning the platforms' telemetry architecture and a new anomaly-detection capability. This matches the effort OT/Legacy Passive Monitoring's own baseline-profiling activity carries for the same reason.

#### NE-3.9.2: Cross-Source PNT Consistency Validation

**Description:** Continuously compare the GNSS-derived position, velocity, and time against the platform's independent onboard reference, such as an inertial navigation system or other non-GNSS sensor, and flag divergence beyond the tolerance the platform's own navigation error model predicts as an additional spoofing or jamming indicator.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the second, disjoint slice of the outcome's SI-4(13) (partial) mapping by applying the same profile-and-tune mechanism to cross-sensor consistency rather than to the GNSS receiver's own reported metrics. It is Level 2 rather than the Level 1 the sibling profiling activity carries because it depends on the platform carrying an independent reference sensor in the first place, which is a design decision belonging to the platform's own systems engineering rather than to this outcome. Signal profiling, on the other hand, is achievable on any GNSS-dependent platform from the receiver's own output alone and is therefore the mandatory floor. This activity is a consistency check against an existing sensor's output, not the sensor fusion or navigation algorithm itself. The tolerance it flags against is read from the platform's own published navigation error model rather than derived here, and building or tuning that model is the same systems-engineering territory the outcome's Supplemental Guidance declines. The DOT's Report on PNT Backup and Complementary Capabilities to GPS and DHS/CISA PNT guidance inform the independent-reference concept this activity applies as a detection technique.

#### NE-3.9.3: Spoofing/Jamming Alerting and Operator Notification

**Description:** Alert the platform operator and any integrated platform contingency system the moment either the signal-profile check or the cross-source consistency check departs from its baseline, carrying the deviating metric and its magnitude in the alert, and take no automated action against the receiver, the antenna, or the navigation system.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(5) (partial) mapping by alerting defined personnel on an indication of potential compromise and stopping there, which is why it is the right enhancement for a path that must not act. The heading's qualifier is literal, in the same sense as OT/Legacy Passive Monitoring's Anomaly Alerting and Operator Notification. The alert routes to a person, and to the platform's own contingency system if one is integrated, while no command is issued to the receiver, the antenna, or the navigation system.

It is tagged Automate for the comparison and alert generation that replaces manual review of receiver and cross-source telemetry, never for a response, which is the same distinction every human-in-the-loop alerting activity in this framework draws. What the alert triggers downstream, whether a platform enters a defined degraded-navigation mode or an operator makes the call manually, is the platform's own contingency logic and is outside what this activity builds. Where a program's platform implements that mechanism, its readiness is validated the way the Artificial Intelligence domain's Rollback/Kill-Switch Readiness Check validates its own kill switch. That cross-reference is worth making at tailoring time rather than being a mechanism this activity re-implements.

