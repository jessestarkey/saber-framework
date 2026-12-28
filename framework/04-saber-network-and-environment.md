# NE: Network and Environment

Network and Environment controls the flow of data across system boundaries and limits how far a compromise can spread once it occurs. The focus area provides the segmentation and boundary enforcement that keeps an endpoint or identity failure from moving laterally through the environment. Its scope covers three areas, namely network management and segmentation, network boundary security, and network visibility. First, segmentation work ranges from centralized policy enforcement, network device hardening, and the retirement of insecure legacy protocols to macro and micro segmentation, IT and OT zone and conduit models, and network access control, so that both conventional and cyber-physical segments are governed. Second, boundary security assembles private connectivity, firewalls, DDoS protection, web application firewalls, secure remote access, unidirectional gateways, cross domain solutions, and the ports, protocols, and services matrix into a layered perimeter. Third, network visibility centralizes the collection and analysis of network telemetry and the posture view built on it. It also adds intrusion detection and prevention, trusted, private, and threat-protected DNS, native email messaging for programs that host it in-boundary, an outside-in view of the program's internet-facing exposure, and passive monitoring for OT segments. Together, these give the Operate pillar the telemetry it depends on.

## NE-1: Network Management and Segmentation

Network Management and Segmentation establishes how the network is centrally governed and how it is divided, so that a compromise in one segment cannot freely reach another. It spans four complementary concerns. First, it standardizes the configuration of the network infrastructure itself through policy enforcement, an approved firewall and routing baseline, change governance, and drift detection. Second, it hardens the devices carrying that configuration to a documented settings baseline of their own. Third, it discovers and retires the cleartext and cryptographically obsolete protocols still running on that infrastructure. Fourth, it segments the network into progressively finer boundaries, from macro-level subnet design through workload-level micro-segmentation to the zone-and-conduit model IEC 62443 prescribes for IT and OT boundaries, along with the device-level admission control that decides what may join a segment at all. In short, where Device and Infrastructure's Baseline Configuration Standards and Configuration Policy Orchestration set and monitor secure defaults for compute, storage, and platform-service assets, this capability applies the same discipline to the network infrastructure and topology those assets sit behind.

### NE-1.1: Network Centralization and Standardization

**Description:** Network Centralization and Standardization brings the program's network infrastructure, namely its routers, switches, and firewalls along with their configuration, under a single, centrally governed standard. Firewall rules and routing policy are then defined once, applied from one control point, and continuously checked for drift rather than hand-maintained device by device. Stand up the central policy-enforcement platform, define the approved firewall and routing baseline, route every change to network resource configuration through documented review, and detect and alert on drift away from that baseline. This is the network-infrastructure counterpart to the baseline definition and drift monitoring that Device and Infrastructure's Baseline Configuration Standards and Configuration Policy Orchestration perform for compute, storage, and platform-service assets, compressed into one outcome rather than split across separate baseline and monitoring capabilities.

**NIST Control Mapping:**

- **CM-2 (partial):** an independent slice scoped to network infrastructure. Firewall Standardization and Routing Management documents the approved firewall and routing baseline, and Centralized Policy Enforcement applies it centrally. Baseline Configuration Standards holds CM-2 for the compute, storage, and platform-service asset classes.
- **CM-3 (partial):** carried by Network Resource Configuration Governance, which approves changes to network resource configuration. Asset Lifecycle Change Control holds the compute, storage, and platform-service scope, and both defer standing oversight to the Manage pillar's Configuration Control Board.
- **CM-3(2) (partial):** Network Resource Configuration Governance tests each network change in a lab or emulated environment before approval. Pre-Implementation Change Testing and Validation holds the compute, storage, and platform-service slice.
- **CM-6(1) (partial):** carried by Firewall/Routing Configuration Drift Detection and Alerting, which automatically scans live firewall and routing configuration against the documented baseline. The compute, storage, platform-service, and end-user-device slices belong to other outcomes.
- **Declined:** SI-4 is not claimed because network telemetry collection and the posture dashboard belong to Network Telemetry and Security Posture Visualization.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the enforcement platform, baseline, change governance, and drift check each have cloud and physical equivalents.
- **Cyber-Physical System (OT/ICS):** excluded, since IT/OT Zone and Conduit Segmentation and the passive OT monitoring govern OT network segments.

**Affected Components:**

- **Routing/Switching Fabric:** the routers and switches whose routing baseline is defined, applied, and checked for drift here.
- **Network Firewall:** the firewalls whose approved ruleset is documented, enforced centrally, and checked against that baseline.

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

**Supplemental Guidance:** This activity carries the central apply-and-maintain dimension of the outcome's CM-2 (partial) mapping for network infrastructure. It enforces the baseline Firewall Standardization and Routing Management defines. It is a standing platform rather than a pipeline scan or gate, so it is not tagged Automate.

#### NE-1.1.2: Firewall Standardization and Routing Management

**Description:** Define the approved firewall ruleset and routing configuration baseline that network devices must conform to as the network-infrastructure standard the enforcement and drift-detection layers measure against, and document the baseline in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the define-and-document dimension of the outcome's CM-2 (partial) mapping. It is Documentation because its output is the recorded standard that Centralized Policy Enforcement applies and Firewall/Routing Configuration Drift Detection and Alerting verifies. It is event-driven, revised when the approved configuration changes.

#### NE-1.1.3: Network Resource Configuration Governance

**Description:** Establish the governance process that routes every change to network resource configuration through documented review, testing in a lab or emulated environment where one exists, and approval before it is applied, and document the process in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3 (partial) and CM-3(2) (partial) claims, scoped to network resource configuration, and documents its process in the CMP. It is event-driven because approvals and tests happen per change request. It is also the change-control gate for network device patches, which Vulnerability and Patch Management relies on for its SI-2 (partial) claim, though remediation SLAs stay with that outcome.

#### NE-1.1.4: Firewall/Routing Configuration Drift Detection and Alerting

**Description:** Continuously scan live firewall and routing configuration against the documented approved baseline and raise an alert whenever a network device's configuration has drifted from that baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the verify dimension of the outcome's CM-6(1) (partial) mapping for network infrastructure. It is tagged Automate because tool-driven scanning replaces manual device-by-device inspection. Its drift results surface on the Network Security Posture Dashboard, and it checks against the baseline Firewall Standardization and Routing Management maintains.

### NE-1.2: Network Infrastructure Device Hardening

**Description:** Network Infrastructure Device Hardening fixes the security settings of the routers, switches, wireless controllers, and load balancers themselves, which sit underneath whatever firewall rules and routing policy those devices happen to carry. Derive a hardening baseline for each device class from the benchmark and STIG content the program has already adopted, and apply it to the management plane and to the device's own protocol behavior. Additionally, record an explicit disposition for IPv6 and dual-stack operation so that an address family is either governed or switched off rather than left running unattended. This is the network-infrastructure counterpart to the per-asset-class hardened baselines Device and Infrastructure's Baseline Configuration Standards produces for compute, storage, and platform-service assets.

**NIST Control Mapping:**

- **CM-6 (partial):** claimed at the base for the configuration of the network device itself, which Network Device Hardening Baseline Definition documents and the two implementation activities apply. Other CM-6 claims cover other asset classes, such as Baseboard Management Controller (BMC) Hardening. The base is cited because switches and routers are configured through their own management interfaces rather than the automated pipeline CM-6(1) describes.
- **Declined:** CM-7 is not claimed, since Insecure Services and Protocols holds CM-7(1) for disabling nonsecure protocols and the Ports, Protocols, and Services Matrix (PPSM) holds CM-7(3).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every activity applies wherever the program runs its own network devices, cloud virtual appliances included.
- **Cyber-Physical System (OT/ICS):** excluded, since Secure OT/Legacy Device Baselines hardens OT and legacy devices.

**Affected Components:**

- **Routing/Switching Fabric:** the routers and switches whose management plane, adjacency authentication, and address-family disposition are set against the baseline.
- **Wireless/RF Infrastructure:** the wireless controllers covered by the same per-class baseline and hardened management plane.
- **Load Balancer/Reverse Proxy/API Gateway:** the load balancers whose administrative interfaces and protocol behavior the same baseline hardens.

**Security Impact:** High

#### NE-1.2.1: Network Device Hardening Baseline Definition

**Description:** Derive a documented hardening baseline for each network device class from the benchmark and STIG content Device and Infrastructure's Configuration Frameworks activity already adopts, including the layer 2 and first-hop protections, such as DHCP snooping, dynamic ARP inspection, and port security, that IPv6 and Dual-Stack Disposition extends to IPv6, and record each baseline together with its approved deviations in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the establish-and-document dimension of the outcome's CM-6 (partial) mapping. It reuses the framework selection from Configuration Frameworks and extends it to routers, switches, wireless controllers, and load balancers. It is Documentation, and event-driven because baselines are reissued as benchmark and STIG releases land.

#### NE-1.2.2: Device Management Plane Hardening

**Description:** Apply the hardened baseline to each device's management plane by binding administrative authentication to the program's central authentication service, restricting management reachability to the out-of-band network and its authorized source addresses, enforcing SNMPv3 and encrypted administrative transport, authenticating interior routing-protocol adjacencies, and setting idle-session timeouts.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the implement dimension of the outcome's CM-6 (partial) mapping for who can administer a device and over what path. Its reachability restriction depends on Out-of-Band Management Network Isolation, so build the two together. Interior routing adjacency authentication is treated as a device setting here, since Routing Protocol and Control Plane Protection holds the external control plane under SC-7(4).

#### NE-1.2.3: IPv6 and Dual-Stack Disposition

**Description:** Decide for each network segment whether IPv6 is enabled or disabled, switch the address family off wherever the mission does not require it, extend the program's filtering, logging, and first-hop protections to IPv6 at parity with IPv4 wherever it is enabled, and record the disposition in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the implement dimension of the outcome's CM-6 (partial) mapping for the address-family setting. Most devices enable IPv6 by default, so a program writing only IPv4 rules often runs an unfiltered second address family. Where IPv6 is enabled, first-hop protections, boundary rules, and flow logging must reach it, and IPv6-in-IPv4 tunneling stays blocked unless registered in the PPSM baseline.

### NE-1.3: Insecure Services and Protocols

**Description:** Insecure Services and Protocols targets the cleartext and cryptographically obsolete protocols still carrying traffic on the program's network, such as Telnet, FTP, SMBv1, unencrypted LDAP, SNMPv1 and v2c, and deprecated SSL and TLS versions, each of which hands credentials or data to anyone positioned on the path. Find where each one is still in use and retire it in favor of its secure equivalent wherever the system at either end can be moved. Where a legacy system genuinely cannot be migrated, constrain the surviving protocol with compensating controls and register it as a bounded exception. As the retirement arm of the capability, its discovery exists to remove a weakness from the network rather than to watch for an adversary using one.

**NIST Control Mapping:**

- **CM-7(1) (partial):** Insecure Protocol Discovery reviews for nonsecure protocols from the network side, and Insecure Services and Protocols Disabling disables or removes them. The enhancement fits the identify-and-disable work better than the CM-7 base. Unapproved Service Usage Monitoring and Alerting holds the host-side slice, and Runtime API Inventory and Governance and others hold the rest.
- **Declined:** the CM-7 base stays with the Device and Infrastructure outcomes, such as Policy Service Restrictions, whose policy this outcome enforces. SI-4(22) stays with Ports, Protocols, and Services Matrix (PPSM), which finds unauthorized services rather than insecure ones. SC-8 belongs to the Data focus area's encryption outcomes. RA-7 is not claimed, since retained protocols use the existing risk-acceptance workflow.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** obsolete protocols appear in every environment, so discovery, retirement, and compensating controls all apply.
- **Cyber-Physical System (OT/ICS):** included because insecure protocols concentrate in OT, though Insecure Services and Protocols Disabling applies more narrowly where equipment cannot turn them off.

**Affected Components:**

- **Network Infrastructure:** the switches, routers, and appliances whose insecure protocols are observed on the wire and turned off in configuration.
- **Compute:** the servers still answering on unencrypted LDAP, SMBv1, or deprecated TLS until moved to a secure replacement.
- **Device/Workstation:** the end-user devices that use these protocols and are retired off them finding by finding.
- **OT/ICS Device:** the industrial equipment where cleartext protocols concentrate and Compensating Controls Implementation constrains what cannot be retired.
- **Application/API:** the application services whose transport falls back to deprecated SSL or TLS.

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

**Supplemental Guidance:** This activity carries the review-and-identify dimension of the outcome's CM-7(1) (partial) mapping. It works from the network, so devices no host agent can reach are still caught by the protocols they speak. It uses the Centralized Network Telemetry and Analytics Platform rather than new collection, and it scans OT segments passively only.

#### NE-1.3.2: Insecure Services and Protocols Disabling

**Description:** Turn off each discovered insecure service and protocol in the host, service, and network-device configuration once its traffic has been moved onto the secure replacement, and confirm by re-scan that the protocol no longer answers anywhere it was found.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the disable-or-remove dimension of the outcome's CM-7(1) (partial) mapping. Its applicability is narrower than the outcome's Deployment Type, since OT equipment that cannot turn off an insecure protocol passes to Compensating Controls Implementation. It is event-driven because retirements proceed per finding with each system owner.

#### NE-1.3.3: Compensating Controls Implementation

**Description:** Constrain each insecure protocol that a legacy system cannot be moved off to a dedicated segment and its named peers, carry it inside an encrypted tunnel wherever the endpoints permit one, raise monitoring on it, and register the retained protocol as a bounded, approved exception in the PPSM baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it inherits AC-4 and SC-7(5) enforcement from Network Micro Segmentation and transmission protection from the Data focus area's encryption outcomes. Register each retained insecure protocol in the existing PPSM baseline, so the recertification cycle keeps it visible.

### NE-1.4: Network Macro Segmentation

**Description:** Network Macro Segmentation divides the network into large, topology-level boundaries so that broad classes of systems sit behind their own managed interfaces. As a result, a compromise in one class cannot move laterally into another without crossing an enforced boundary. Design the overall segmented topology, isolate high-risk workload classes into their own boundary, and document the subnet and segment allocation that realizes that design. This is the coarse-grained, architecture-level layer of segmentation that the finer Network Micro Segmentation and IT/OT Zone and Conduit Segmentation outcomes build inside.

**NIST Control Mapping:**

- **SC-7 (partial):** claimed at the base because Network Topology Design and Subnet Allocation and Segmentation Plan establish the overall boundary architecture before any enhancement's mechanism applies. The other SC-7 claims in this focus area, such as Network Micro Segmentation's, hold the enhancement level.
- **SC-7(13) (partial):** carried by Out-of-Band Management Network Isolation, which places management and support components on a physically separate subnetwork with a managed interface. It is partial because the enhancement also reaches defensive-analysis and forensics infrastructure, which the Operate pillar sites unless the program hosts it locally.
- **SC-7(21) (partial):** claimed for High-Risk Workload Isolation, which separates mission-differentiated workload classes into distinct subnetworks. Micro-segmentation isolates through flow rules instead, so it maps to AC-4 and SC-7(5). IT/OT Zone and Conduit Segmentation (IEC 62443) and Secrets Vault Network Security Hardening hold other independent slices.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the topology design, subnet allocation, workload isolation, and management-network separation each have cloud and physical equivalents.
- **Cyber-Physical System (OT/ICS):** excluded, since IT/OT Zone and Conduit Segmentation owns OT segmentation.

**Affected Components:**

- **Segmentation Policy:** the macro boundary architecture, subnet allocation, and management-network separation are themselves the segmentation policy.
- **Compute:** the isolated high-risk workloads and the console, jump, and management hosts moved onto the out-of-band network.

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

**Supplemental Guidance:** This activity carries the design dimension of the outcome's SC-7 (partial) mapping. It produces the macro architecture that the other activities build on. It is event-driven, revised when the network architecture changes.

#### NE-1.4.2: High-Risk Workload Isolation

**Description:** Isolate high-risk workload classes, such as internet-facing services, administrative planes, and sensitive data stores, into their own macro boundary so they cannot be reached from lower-trust segments except through an enforced managed interface.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(21) (partial) mapping. Separating a high-risk workload class into its own distinct subnetwork matches the enhancement more precisely than SC-7's general intent. It is event-driven as high-risk classes are identified.

#### NE-1.4.3: Subnet Allocation and Segmentation Plan

**Description:** Allocate the subnets and network segments that realize the topology design, and document the allocation scheme and its segment-to-boundary assignments in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the define-and-document dimension of the outcome's SC-7 (partial) mapping. Document the allocation in the CMP alongside the network configuration baseline rather than a new plan. It is Documentation and event-driven, updated when the topology changes.

#### NE-1.4.4: Out-of-Band Management Network Isolation

**Description:** Build a dedicated management network that carries device administration, console, and infrastructure-monitoring traffic on paths physically separate from the production data planes, reachable only through a managed interface with its own authentication and authorization and with no route to any production segment.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(13) (partial) mapping. It keeps an adversary on a production segment from reaching the control surface of the devices enforcing it. Build it alongside Device Management Plane Hardening, and use Secure Remote Access to broker access across its managed interface. In cloud, the equivalent is a dedicated management virtual network with no peering to workload spokes.

### NE-1.5: Network Micro Segmentation

**Description:** Network Micro Segmentation enforces fine-grained, workload- and application-level boundaries inside the macro segments. Each workload may then communicate only with the specific peers its function requires, and with nothing else by default. Map the communication each workload legitimately needs, express it as allow and deny rules applied against workload security groups, and monitor the resulting flow logs to keep the ruleset tight. This is the fine-grained layer that operates within the macro boundaries Network Macro Segmentation establishes.

**NIST Control Mapping:**

- **AC-4 (partial):** Communication Requirements Mapping defines the approved workload flows, and Allow and Deny Rules enforce them. The base is cited because general flow enforcement fits better than any narrower enhancement. IT/OT Zone and Conduit Segmentation holds the OT conduit slice.
- **SC-7(5) (partial):** claimed for Allow and Deny Rules, whose deny-by-default, allow-by-exception posture is exactly this enhancement. IT/OT Zone and Conduit Segmentation holds the OT conduit slice.
- **Declined:** SC-7(21) belongs to High-Risk Workload Isolation, while micro-segmentation isolates through AC-4 and SC-7(5). CM-6(1) stays with Firewall/Routing Configuration Drift Detection and Alerting. CA-8 is held by the Application focus area's Penetration Testing outcome. Security grouping is a construct rather than a control, and flow-log monitoring uses the existing SI-4 telemetry platform.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every activity applies wherever the program's workloads run.
- **Cyber-Physical System (OT/ICS):** excluded, since IT/OT Zone and Conduit Segmentation owns OT segmentation.

**Affected Components:**

- **Compute:** the workloads whose peer flows are mapped, enforced, and checked against the approved baseline.
- **Segmentation Policy:** the approved-flow baseline, the ruleset derived from it, and the security grouping model.
- **Application/API:** the application-to-application flows that are mapped and the application-tier groups the ruleset is built around.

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

**Supplemental Guidance:** This activity carries the define dimension of the outcome's AC-4 (partial) mapping. It is Documentation because its output is the approved-flow baseline that Allow and Deny Rules enforce. It is event-driven, revised as applications and their dependencies change.

#### NE-1.5.2: Allow and Deny Rules

**Description:** Express the approved communication baseline as allow and deny rules applied at workload granularity with a default-deny posture, permitting only the flows the mapping authorized and denying all others.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's AC-4 (partial) mapping and its SC-7(5) (partial) claim. It enforces the approved flows from a deny-by-default posture, using the groups Workload/Application-Based Security Grouping provides. It is standing enforcement, so it is not tagged Automate.

#### NE-1.5.3: Workload/Application-Based Security Grouping

**Description:** Group workloads and applications into security groups by role, sensitivity, or application tier so the allow and deny rules can be written against stable group identities rather than individual addresses.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it is the grouping construct the Allow and Deny Rules are written against. It is Level 2 because it improves the manageability of mandatory enforcement rather than meeting it. It is event-driven as workloads are added or reclassified.

#### NE-1.5.4: Flow Logs Monitoring and Optimization

**Description:** Monitor the segmentation flow logs to confirm traffic conforms to the allow and deny model and to identify unused or over-permissive rules, feeding rule tightening back into the ruleset.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it uses the existing Centralized Network Telemetry and Analytics Platform. Its analysis surfaces unused or over-permissive rules to refine the AC-4 ruleset. It is tagged Automate and sits at Level 2, tightening mandatory enforcement rather than meeting it.

#### NE-1.5.5: Security Group and Firewall Rule Drift Detection

**Description:** Compare the security group, network security group, and host-level firewall rules deployed across the estate against the approved-flow baseline on a continuous automated cycle, and alert on any rule that permits a flow the baseline does not authorize or that has been widened beyond the peers and ports it was approved for.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it verifies the approved-flow baseline rather than opening a second CM-6(1) claim. A security group can match the device baseline and still permit a flow no one approved, which is why this check exists. It is tagged Automate and sits at Level 2, keeping enforcement from eroding.

#### NE-1.5.6: Segmentation Enforcement Validation and Exfiltration Testing

**Description:** Test on a recurring cycle that the segmentation actually enforces as designed by attempting lateral movement between segments that should not reach one another and simulated data egress along paths the boundary should refuse, and drive every boundary that does not hold into remediation.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it validates the AC-4 and SC-7(5) enforcement and the macro boundaries. CA-8 stays with the Application focus area's Penetration Testing outcome, so this is a repeatable confirmation that named segments stay unreachable. Record findings as rule and topology defects. It is Process at Level 2 and is not tagged Automate.

### NE-1.6: IT/OT Zone and Conduit Segmentation (IEC 62443)

**Description:** IT/OT Zone and Conduit Segmentation applies IEC 62443's zone-and-conduit model to the program's operational-technology estate. It groups OT and legacy assets into security zones by criticality and controls every conduit, namely the defined communication path between zones, so that traffic crosses a zone boundary only where it is explicitly authorized. Define the zone-and-conduit model, enforce allow-listed communication through the conduits, passively monitor zone-to-zone flows, and validate that the segmentation holds as designed. This OT-specific discipline runs parallel to what Network Macro Segmentation and Network Micro Segmentation do for the IT estate, collapsing macro-level component isolation and micro-level flow enforcement into the single zone-and-conduit construct IEC 62443 prescribes for cyber-physical networks.

**NIST Control Mapping:**

- **SC-7 (partial):** claimed at the base for the zone-and-conduit architecture Zone and Conduit Model Definition establishes, alongside Network Macro Segmentation's IT claim. IT/OT Demilitarized Zone extends the same claim to the IT/OT interface.
- **SC-7(21) (partial):** grouping OT assets into criticality-differentiated zones is the isolation the enhancement describes. This is an independent OT-scoped claim, while High-Risk Workload Isolation holds the IT slice.
- **AC-4 (partial):** claimed for Conduit Access Control and Allow-Listing, which enforces approved zone-to-zone flows. Network Micro Segmentation holds the IT workload slice.
- **SC-7(5) (partial):** claimed for the same activity, since conduit allow-listing denies all unauthorized zone-to-zone traffic by default. IT/OT Demilitarized Zone extends it to the IT/OT interface, and Network Micro Segmentation holds the IT slice. IEC 62443 unifies isolation and flow control, which the framework splits across two outcomes for IT.
- **Declined:** SI-4 is not reopened for Zone-to-Zone Data Flow Monitoring, since its passive feed comes from OT/Legacy Passive Monitoring, which holds SI-4(13) and SI-4(5).

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT equipment runs on plant, cyber-physical, and isolated networks, and this is the OT segmentation the IT siblings defer to.
- **Cloud, Hybrid:** excluded, since OT and legacy equipment is not cloud-hosted.

**Affected Components:**

- **OT/ICS Device:** the controllers, sensors, and legacy assets grouped into zones and reachable only through authorized conduits.
- **OT/ICS Zone-Conduit Segmentation (IEC 62443):** the zone-and-conduit model, its security level targets, conduit allow-lists, the IT/OT demilitarized zone, and its validation.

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

**Supplemental Guidance:** This activity carries the outcome's SC-7 (partial) base claim and its SC-7(21) (partial) claim for criticality-based zone isolation. Document it in the CMP alongside the network segmentation records. It is Documentation, and event-driven as the OT architecture changes.

#### NE-1.6.2: Security Level Target (SL-T) Assignment

**Description:** Assign each defined security zone its target security level following IEC 62443-3-2, derived from the consequence of a compromise in that zone and the threat the program expects it to withstand, and record each target alongside the zone's entry in the zone-and-conduit model.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since the target sizes the SC-7(21) isolation and SC-7(5) conduit posture its siblings claim. It draws on the Manage pillar's risk assessment and gives the reference the achieved security level is measured against. It is Documentation at Level 2.

#### NE-1.6.3: Conduit Access Control and Allow-Listing

**Description:** Enforce allow-listed communication through each conduit so that only the explicitly authorized zone-to-zone flows are permitted and all other traffic between zones is denied by default.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4 (partial) mapping, enforcing approved zone-to-zone flows through the conduits, and its SC-7(5) (partial) mapping, permitting them only by explicit exception. It is the OT counterpart of Allow and Deny Rules. It is standing, continuous enforcement, so it is not tagged Automate.

#### NE-1.6.4: IT/OT Demilitarized Zone

**Description:** Stand up a dedicated demilitarized zone between the IT and OT estates that terminates every IT-to-OT and OT-to-IT conduit, hosts the data historian replicas, patch and update repositories, jump hosts, and protocol brokers both sides need to reach, and permits no flow from one estate into the other unless a component inside it brokers that flow.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the boundary-architecture dimension of the outcome's SC-7 (partial) base mapping and the deny-by-default dimension of its SC-7(5) (partial) mapping at the IT/OT interface. Every conduit terminates on a broker or replica in the demilitarized zone, so no session started on the IT side reaches a controller. Use Unidirectional Gateways where nothing may return, and this zone for bidirectional needs such as patching, historian queries, and engineering access.

#### NE-1.6.5: Zone-to-Zone Data Flow Monitoring

**Description:** Passively observe the traffic traversing zone conduits to confirm it conforms to the allow-listed model and to surface anomalous or unauthorized zone-to-zone flows for operator investigation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since its passive feed comes from OT/Legacy Passive Monitoring rather than the active Centralized Network Telemetry and Analytics Platform. It is tagged Automate because tool-driven flow analysis against the allow-listed model replaces manual inspection. It is Level 2, tightening the enforcement Conduit Access Control and Allow-Listing provides.

#### NE-1.6.6: Zone Segmentation Enforcement Validation

**Description:** Validate automatically that traffic cannot cross zone boundaries except through the authorized conduits by testing the enforced segmentation against the documented zone-and-conduit model, and flag any boundary that does not hold as designed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it validates the SC-7, SC-7(21), AC-4, and SC-7(5) boundaries its siblings establish. It is tagged Automate because tool-driven segmentation testing replaces manual probing. It is Level 2, adding assurance that mandatory enforcement holds.

### NE-1.7: Network Access Control (NAC/802.1X)

**Description:** Network Access Control governs what may join the wired network in the first place, authenticating each device at the point of admission and admitting it only when it both proves its identity and meets the program's posture requirements. Deploy 802.1X port-based authentication for wired admission, define the device compliance and posture policy that admission is gated on, admit OT and legacy devices that cannot run a supplicant through a registered fallback path, and quarantine devices that fail authentication or posture checking into a restricted segment. This device-level admission layer decides which wired endpoints reach a segment at all, upstream of the zone, macro, and micro boundaries that then constrain where an admitted device may communicate. Wireless admission is split out into the sibling outcome Wireless Network Access Control, so that a program with no wireless footprint can drop it entirely without touching these wired obligations.

**NIST Control Mapping:**

- **IA-3 (partial):** 802.1X Port-Based Authentication Deployment authenticates a device before it connects, with posture criteria from NAC Device Compliance/Posture Policy Definition and a fallback in OT and Legacy Device Network Admission. The base is cited because the EAP method is not fixed, so IA-3(1) is not guaranteed. OT/Legacy Device Identity Controls holds the rest, and the two are tracked jointly.
- **SC-7(20) (partial):** claimed for Rogue Device Detection and Quarantine, which moves a device that fails authentication or posture checks into an isolated segment. That is the enhancement's dynamic isolation, and no other outcome claims it.
- **Declined:** IA-3(1) is held by OT/Legacy Device Identity Controls for gateway-proxied device authentication. The SC-7 base is already held elsewhere in this focus area. CM-8(3) gains no slice, since quarantine findings route into the existing discovery process as Unmanaged/Rogue Device Discovery does.

**Deployment Type:**

- **On-Premises, Hybrid, Air-Gapped/Isolated:** port authentication, posture-gated admission, and quarantine apply across the program's own wired network.
- **Cyber-Physical System (OT/ICS):** included for OT and Legacy Device Network Admission, since zone segmentation makes no admission decision at the port.
- **Cloud:** excluded, because 802.1X port admission is a physical-network construct.

**Affected Components:**

- **Network Access Control (NAC):** cited rather than the Network Infrastructure parent because every activity is edge admission control and none touches routing or firewalls.
- **Device/Workstation, OT/ICS Device:** kept at the parent level because the admitted population spans managed endpoints, mobile devices, industrial controllers, and legacy IT.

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

**Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's IA-3 (partial) mapping, authenticating devices before they connect. Effort, cost, and timeline are rated at the top of each scale because a full wired rollout touches every switch port and every device behind one. Printers, cameras, and badge readers that cannot run a supplicant need individually justified and registered MAC authentication bypass exceptions.

#### NE-1.7.2: NAC Device Compliance/Posture Policy Definition

**Description:** Define the device compliance and posture policy that the NAC admission decision applies alongside authentication, covering the patch level, endpoint-protection state, and configuration criteria a device must satisfy, and document it in the CMP as the admission standard the enforcement points are configured against.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the policy dimension of the outcome's IA-3 (partial) mapping, setting the posture criteria NAC admission applies on top of 802.1X. It is Documentation, while the NAC platform enforces the standard. It is event-driven as the compliance baseline changes.

#### NE-1.7.3: OT and Legacy Device Network Admission

**Description:** Admit devices that cannot run an 802.1X supplicant through a registered fallback path that authorizes each port by its device's verified network-layer identity, places the admitted device directly into the zone its zone-and-conduit assignment gives it, and denies any port whose device does not match a registered profile.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the admission-decision dimension of the outcome's IA-3 (partial) mapping for devices 802.1X cannot reach. It takes identity verification from OT/Legacy Device Identity Controls and adds the port enforcement point. Since address-based admission is spoofable, bind each device to a specific port where the switch supports it, place it in a zone that assumes impersonation, and record it as a bounded exception. Effort is High because each profile is built by hand.

#### NE-1.7.4: Rogue Device Detection and Quarantine

**Description:** Detect devices that fail 802.1X authentication or NAC posture checking at the admission layer and automatically quarantine them into a restricted or isolated segment until they are remediated or authorized.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(20) (partial) mapping by isolating a device that fails authentication or posture at the moment of detection. It adds no CM-8(3) slice and routes findings into the existing discovery process, complementing Unmanaged/Rogue Device Discovery. It is tagged Automate and sits at Level 2, strengthening containment of admission failures.

### NE-1.8: Wireless Network Access Control

**Description:** Wireless Network Access Control governs what may join the network over RF, authorizing each type of wireless access the program permits before any device of that type connects and authenticating wireless clients through WPA2/3-Enterprise's per-user credential and encryption model. It also monitors the RF environment for the rogue access points and evil-twin beacons that would offer a path around admission altogether. Enumerate and authorize every wireless access type the program uses, require that embedded radios be disabled on components with no authorized wireless use case, authenticate wireless clients under WPA2/3-Enterprise rather than a shared pre-shared key, set antennas and transmit power so signals carry no farther than the use requires, and deploy wireless intrusion detection sensors and RF spectrum monitoring to identify unauthorized transmitters. As the wireless sibling of Network Access Control (NAC/802.1X)'s wired admission layer, it applies the same device-level admission philosophy to the RF medium, though its governing controls, device population, and RF-specific detection mechanism are distinct enough to warrant tracking it as its own outcome.

**NIST Control Mapping:**

- **AC-18 (partial):** carried by Wireless Access Policy and Authorization, which sets configuration and connection requirements for each wireless type and authorizes it before use. That spans 802.11, point-to-point links, and embedded radios such as Bluetooth, which the enhancement's mechanism does not address. The other activities here hold the enhancements.
- **AC-18(1) (full):** Wireless Network Authentication (WPA2/3-Enterprise) authenticates users and devices and encrypts the link, which is exactly the enhancement's mechanism.
- **AC-18(3) (partial):** claimed for the policy activity's rule that components without a wireless use case carry no enabled radio. It is partial because the asset-class baselines from Baseline Configuration Standards apply the actual disable.
- **AC-18(5) (full):** claimed for Antenna Selection and Transmission Power Calibration, which limits how far each authorized wireless signal carries beyond controlled space.
- **SI-4(14) (full):** claimed for Rogue Access Point Detection, since the enhancement names a wireless intrusion detection system outright. No other outcome claims it, and no SI-4 base claim covers the radio-frequency environment.
- **AC-18(4) (full):** Wireless Access Policy and Authorization names the users explicitly authorized to configure wireless networking, and the Identity focus area's privileged roles enforce it.

**Deployment Type:**

- **On-Premises, Hybrid:** the access points, controllers, and RF sensors sit in the program's own facilities, sometimes with cloud-hosted RADIUS or identity backends.
- **Cyber-Physical System (OT/ICS):** included only because the radio-disable determination reaches OT sensors and management controllers.
- **Air-Gapped/Isolated:** included because RF monitoring catches a wireless bridge that would silently defeat an enclave's isolation.
- **Cloud:** excluded, because wireless authentication is a physical-network construct.

**Affected Components:**

- **Wireless/RF Infrastructure:** cited rather than the Network Infrastructure parent because every activity concerns access points, controllers, or the RF spectrum.
- **Device/Workstation, OT/ICS Device:** kept at the parent level because the governed population spans many sub-values under each.

**Security Impact:** High

#### NE-1.8.1: Wireless Access Policy and Authorization

**Description:** Enumerate every type of wireless access the program permits with the configuration requirements, connection requirements, and implementation guidance governing each, authorize each type before any connection of that type is allowed, require that embedded radios be disabled on components not authorized to use them, name the users authorized to configure wireless networking, and record the resulting wireless policy in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-18 (partial) base mapping, its AC-18(3) (partial) mapping, and its AC-18(4) (full) mapping. Its scope includes embedded radios in printers, sensors, management controllers, and OT devices, which programs most often fail to govern. The asset-class baselines apply the disable, and Rogue Access Point Detection finds radios that appear anyway. It is Documentation and event-driven as the wireless footprint changes.

#### NE-1.8.2: Wireless Network Authentication (WPA2/3-Enterprise)

**Description:** Authenticate wireless network access through WPA2 or WPA3-Enterprise so that devices and users joining over wireless are authenticated via 802.1X/EAP and their traffic is encrypted, rather than admitted through a shared pre-shared key.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-18(1) (full) mapping. It extends the 802.1X admission model to wireless, using per-user enterprise authentication instead of a shared pre-shared key.

#### NE-1.8.3: Rogue Access Point Detection

**Description:** Deploy wireless intrusion detection sensors and RF spectrum monitoring across the program's facilities to identify unauthorized access points attached to the wired network, ad hoc and peer-to-peer wireless networks, and evil-twin beacons impersonating the program's own SSIDs, and alert on each detection so the transmitter can be located and removed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(14) (full) mapping. It finds rogue access points and evil twins, which never present themselves to the wired admission layer and so bypass 802.1X entirely. It adds no CM-8(3) slice, since findings route into the existing discovery process. It is tagged Automate and sits at Level 2, closing the path that bypasses mandatory admission.

#### NE-1.8.4: Antenna Selection and Transmission Power Calibration

**Description:** Select antennas and calibrate transmit power for every authorized wireless component, including command, telemetry, and point-to-point links, so its signal carries no farther than its use requires, verify the result with a periodic RF survey of the facility perimeter, and record the settings in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-18(5) (full) mapping, which is in the High baseline only. A link built to reach beyond controlled space, such as an aircraft datalink, cannot meet the enhancement by containment, so calibrate it to the least power the mission range needs and rely on its link encryption for the rest. Where a manufacturer fixes the settings, confirm and record them rather than changing them. Repeat the survey after any change to an antenna, a power setting, or the facility.

## NE-2: Network Boundary Security

Network Boundary Security is the layered perimeter between the segments Network Management and Segmentation establishes internally and the networks a program does not control. That boundary may face the public internet, a connected partner enclave, or an OT/ICS environment with very different data-flow rules than IT. The capability covers cloud-native and platform-managed boundary mechanisms, such as private connectivity, platform service network integration, and each service's native firewall, alongside the traditional stack of network firewalls, DDoS protection, and web application firewalls. It then extends into the access paths and one-way or mediated transfer mechanisms that a program's most sensitive boundaries require. These include secure remote access, unidirectional gateways for the IT/OT boundary, cross domain solution transfer procedures, industrial protocol filtering, and the ports, protocols, and services matrix that governs what may legitimately cross any of these boundaries.

### NE-2.1: Private Connectivity

**Description:** Private Connectivity keeps the program's traffic off the public internet on the two paths where it would otherwise land there, namely the provider-managed services it consumes and the circuit joining its on-premises estate to its cloud or partner environments. Deploy private endpoints that project those services into the program's own address space, disable each service's public network path so the endpoint becomes the only route in, and monitor the endpoints to confirm the private-only posture continues to hold. Additionally, terminate the dedicated circuit on a managed interface at each end and protect the routing control plane that circuit runs on. This is the private-path layer of the boundary, complementing the inspecting managed interfaces the dedicated network firewall and segmentation outcomes enforce for the traffic that does cross.

**NIST Control Mapping:**

- **SC-7(4) (partial):** a private endpoint is the managed interface for an externally reached service, which Private Network Endpoint Deployment builds and Public Network Access Disablement makes the only path. Dedicated Private Circuit Connectivity covers the external telecommunication service, and Routing Protocol and Control Plane Protection covers the enhancement's control plane parts, such as route origin authorization. It is partial because exception review runs through the PPSM baseline, and Authorized Cloud Access Point Integration holds a further slice.
- **Declined:** SC-8 is not claimed for routing-update authentication, since transmission protection is the Data focus area's. Private Network Endpoint Monitoring uses the existing SI-4 telemetry platform rather than a new citation.

**Deployment Type:**

- **Cloud, Hybrid:** private endpoints project provider services into the program's address space, and the circuit and routing activities join the two environments.
- **On-Premises:** included for the circuit and routing activities, though the private-endpoint activities have no pure on-premises equivalent.
- **Air-Gapped/Isolated:** included for disconnected and sovereign cloud regions, though an enclave with no external peering keeps only interior adjacency authentication from Routing Protocol and Control Plane Protection.
- **Cyber-Physical System (OT/ICS):** excluded, since control networks reach outside through IT/OT Zone and Conduit Segmentation and Unidirectional Gateways.

**Affected Components:**

- **Private Connectivity/Dedicated Circuit:** the dedicated circuit terminated on a managed interface at each end and the private paths cross-environment traffic stays on.
- **Routing/Switching Fabric:** the routers whose external adjacencies, prefix filters, and route origin authorizations are governed here.
- **Serverless/Platform Service, Storage/Database:** the provider-managed services the private-endpoint activities project into the address space, while the network-side values apply only to the circuit and routing activities.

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

**Supplemental Guidance:** This activity carries the managed-interface dimension of the outcome's SC-7(4) (partial) mapping. It projects each external service into the program's address space, and Public Network Access Disablement makes that the only path. It is event-driven as services are onboarded.

#### NE-2.1.2: Public Network Access Disablement (private-only enforcement)

**Description:** Disable the public network access setting on each service that has a private endpoint so that the endpoint becomes the only ingress path and the service rejects all connections arriving over its public address.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the traffic-flow-policy dimension of the outcome's SC-7(4) (partial) mapping by removing the public path. Where a service can be private-only, disable public access here. Where public reachability must remain, Service Native Firewall Configurations constrains it under SC-7(11).

#### NE-2.1.3: Private Network Endpoint Monitoring

**Description:** Monitor the deployed private endpoints for connection health, DNS resolution correctness, and any regression that would re-expose a service to the public network, surfacing deviations for investigation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it uses the existing Centralized Network Telemetry and Analytics Platform. It confirms the private-only posture continues to hold. It is tagged Automate and sits at Level 2, guarding against silent regression.

#### NE-2.1.4: Dedicated Private Circuit Connectivity

**Description:** Terminate the dedicated circuit joining the program's on-premises estate to its cloud and partner environments on a managed interface at each end, establish the traffic flow policy that interface enforces, and route the program's cross-environment traffic over that circuit rather than over an internet path.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the external-telecommunications-service dimension of the outcome's SC-7(4) (partial) mapping, since a dedicated circuit is that service and its termination is the managed interface. Cost is High because the circuit is billed as standing capacity, and the timeline is Long-term because of carrier lead times. A dedicated circuit is private but not encrypted, so the Data focus area's transmission protection still applies.

#### NE-2.1.5: Routing Protocol and Control Plane Protection

**Description:** Protect the routing control plane the program's external and hybrid connectivity runs on by authenticating every external routing adjacency, filtering accepted and advertised prefixes against an explicit list with a maximum-prefix limit, publishing route origin authorizations for the address space the program holds, and validating route origin on the announcements it accepts where the upstream supports it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the control plane dimension of the outcome's SC-7(4) (partial) mapping through adjacency authentication, prefix filtering, published route origin authorizations, and origin validation. An accepted bogus announcement can move traffic onto someone else's path without touching a firewall rule. Route origin authorizations apply only where the program holds its own address space, so the activity narrows to adjacency authentication and prefix filtering otherwise.

### NE-2.2: Platform Service Network Integration

**Description:** Platform Service Network Integration brings provider-managed PaaS and serverless services into the program's virtual network topology. These services run outside the program's compute yet operate inside its trust boundary, so integration lets them participate in the same routing, segmentation, and inspection as program-owned workloads. Inject or delegate each managed service into a designated virtual network and subnet, then configure how it communicates across that network so its traffic follows the program's approved paths rather than a default provider route. This complements Private Connectivity, since private endpoints pull a service's inbound path onto the private network while this outcome places the service's own runtime into that network.

**NIST Control Mapping:**

- **CA-9 (partial):** claimed for Service Virtual Network Deployments, which authorizes and documents each managed service's connection into the program's network as an internal connection. Internal Connection Review and Termination holds the rest, namely termination and periodic review.
- **CM-7 (partial):** claimed at the base because Service Communication Configuration and Load Balancer and Edge Listener Configuration permit only the functions, ports, and protocols each service or listener needs. No enhancement fits this scoping better than the base. The Device and Infrastructure focus area and Secure Remote Access hold other disjoint CM-7 slices.
- **Declined:** Neither CA-9 activity reaches CA-3, which the Manage pillar holds full. CA-9(1) is the provisioning-time gate Device and Infrastructure owns. SA-9(2) places a disclosure duty on the provider rather than the program. SC-7(11) belongs to Service Native Firewall Configurations, no SC-7 claim is made, and AC-4 and SC-7(5) stay with Network Micro Segmentation.

**Deployment Type:**

- **Cloud, Hybrid:** virtual-network injection of managed services is a cloud construct, which is why On-Premises and Cyber-Physical System (OT/ICS) are excluded.
- **Air-Gapped/Isolated:** included for disconnected and sovereign cloud regions with the same integration and request-path edge.

**Affected Components:**

- **Managed Service Network Integration, Serverless/Platform Service, Storage/Database:** the managed services injected into the program's network whose permitted communication is configured here.
- **Load Balancer/Reverse Proxy/API Gateway:** the request-path edge, carried by Load Balancer and Edge Listener Configuration alone, which governs the listener's surface rather than the application behind it.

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

**Supplemental Guidance:** This activity carries the outcome's CA-9 (partial) mapping by authorizing and documenting each managed service's connection as an internal connection. It is event-driven as services are onboarded.

#### NE-2.2.2: Service Communication Configuration

**Description:** Configure how each network-integrated service communicates, identifying and permitting only the functions, ports, protocols, and destinations the service requires and recording them alongside the service's network integration.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-7 (partial) mapping by permitting each integrated service only the functions, ports, protocols, and destinations it needs. SA-9(2) is not cited because it obliges the provider to disclose needs, not the program to restrict them. It is event-driven as service dependencies change.

#### NE-2.2.3: Load Balancer and Edge Listener Configuration

**Description:** Configure each load balancer, application gateway, and edge listener in the program's request path to expose only the listeners, ports, and protocol versions its application requires, terminate TLS under the cryptographic standard the program's transmission-protection policy sets, redirect or refuse cleartext, and forward only to the health-checked backend pool the application declares.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the request-path-edge dimension of the outcome's CM-7 (partial) mapping. It applies the Data focus area's TLS standard at the listener without claiming SC-8. The listener's own surface is where a forgotten cleartext port or legacy protocol survives every inspection layer, so Web Application Firewall and Network Firewall do not cover it.

#### NE-2.2.4: Internal Connection Review and Termination

**Description:** Review the continued need for every authorized internal connection on a defined cycle with the system owner it serves, terminate the connections that no longer carry a required flow or whose defined termination conditions have been met, and update the authorization record accordingly.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the terminate-and-review dimensions of the outcome's CA-9 (partial) mapping. It retires integrations that outlived their workload, which the PPSM recertification does not reach since it covers boundary-crossing services only. It is Process because the system owner confirms continued need. Periodic (Annual) is a baseline the AO may shorten for higher-risk integrations.

### NE-2.3: Service Native Firewall Configurations

**Description:** Service Native Firewall Configurations governs the firewall each cloud service exposes on its own resource, such as the storage account, database, key vault, or messaging-service firewall, as opposed to a dedicated network firewall appliance. As a result, a service enforces a boundary at its own edge even for traffic that never traverses the central network path. Turn on the native firewall each in-scope service offers, author the rules that decide which sources reach it, and, where a service must remain reachable over public addresses, pin that access to an explicit allow-list rather than leaving it open to the internet. This is the service-edge layer beneath the dedicated Network Firewall outcome, which governs the shared traffic path while this outcome hardens each service's own boundary.

**NIST Control Mapping:**

- **SC-7 (partial):** claimed at the base for Service Native Firewall Capability Enablement, which turns on the boundary protection each cloud service exposes at its own edge. It sits alongside the network-topology and OT-zone SC-7 claims other outcomes hold.
- **SC-7(11) (partial):** Service Firewall Rules and Service Public Access Allow-List Configuration permit incoming traffic to cloud services only from authorized sources. It is partial because on-premises service edges are restricted by Host Firewalls and the perimeter by Firewall Policies and Filtering Rules.

**Deployment Type:**

- **Cloud, Hybrid:** a service's own resource firewall is a cloud construct, while on-premises service edges fall to Host Firewalls and OT reachability to IT/OT Zone and Conduit Segmentation.
- **Air-Gapped/Isolated:** included for disconnected and sovereign cloud regions with the same resource-level firewalls.

**Affected Components:**

- **Service-Native/Resource-Level Firewall:** the per-resource firewall this outcome enables, rules, and allow-lists.
- **Database Service, Object/File Storage, Secrets Vault, Message Queue/Event Stream:** the storage, database, key vault, and messaging-service firewalls configured here.
- **Serverless/Platform Service:** the managed platform offerings with the same control, while virtual machine edges stay with Host Firewalls.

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

**Supplemental Guidance:** This activity carries the outcome's SC-7 (partial) base claim by enabling the service-edge boundary that the rules and allow-list then constrain. It is event-driven as services are onboarded.

#### NE-2.3.2: Service Firewall Rules

**Description:** Author the native firewall rules for each service that define which networks, private endpoints, and trusted service identities may reach it, denying every source not explicitly permitted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-7(11) (partial) mapping by defining the authorized sources and destinations for each service firewall from a default-deny base. It is standing enforcement, so it is not tagged Automate.

#### NE-2.3.3: Service Public Access Allow-List Configuration

**Description:** Pin the public reachability of any service that must remain reachable over public addresses to an explicit allow-list of authorized source IP ranges, remove any open-to-the-internet access, and document each retained public exception.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the residual-public-access portion of the outcome's SC-7(11) (partial) mapping by pinning retained public reachability to enumerated sources. Public Network Access Disablement removes public access where possible, so the two do not overlap. It is event-driven as authorized sources change.

### NE-2.4: Network Firewall

**Description:** Network Firewall places the program's dedicated, centrally-managed firewall on the shared traffic path, so that traffic between a workload and anything outside it is forced through one inspecting boundary rather than routed directly. In cloud, build the hub-and-spoke topology and its peerings, steer all spoke traffic through the hub with custom routes, and deploy the cloud-native firewall there. On infrastructure the program owns, the same consolidation has to be built from hardware rather than subscribed to, so stand a redundant appliance pair at each on-premises and enclave perimeter. Across both, author the policies, URL filtering, and TLS inspection that decide and inspect what crosses, since this is the shared-path layer the sibling Service Native Firewall Configurations defers to while it hardens each service's own resource edge.

**NIST Control Mapping:**

- **SC-7(3) (partial):** the hub-and-spoke topology reduces external and inter-spoke connections to one managed access point, where the firewall controls traffic. On-Premises Perimeter Firewall Deployment holds the same claim for each physical site. The enhancement fits this mechanism exactly, and citing it avoids a fourth SC-7 base claim.
- **SC-7(8) (partial):** claimed for HTTP/HTTPS Traffic URL Filtering, which routes outbound web traffic through the firewall's filtering proxy to permit or deny by URL and category. Authorized Cloud Access Point Integration holds the cloud enclave's slice.
- **SC-7(10) (partial):** claimed for TLS Inspection Advanced Filtering, which decrypts outbound TLS to inspect for policy violations and exfiltration. Training Cluster Network Segmentation and Egress Control holds a disjoint slice for training-cluster egress.
- **AC-4(4) (partial):** claimed for TLS Inspection Advanced Filtering, which decrypts outbound TLS so the firewall's flow policy applies to its content. Other outcomes hold the remaining encrypted paths.
- **SI-4(10) (partial):** carried by the same activity, which gives monitoring visibility into outbound encrypted traffic at the shared path.
- **SC-7(18) (partial):** On-Premises Perimeter Firewall Deployment fails the pair over without dropping the boundary, so a device failure never opens it. Industrial Protocol Filtering (DPI) holds the OT inspection points.
- **Declined:** SC-8 is not claimed, since TLS inspection terminates encryption rather than protecting it. The peering and routing activities only force traffic to the SC-7(3) access point. CM-2 and CM-6(1) stay with Network Centralization and Standardization, whose baseline the firewall policies build on.

**Deployment Type:**

- **Cloud, Hybrid:** the hub-and-spoke topology, its routing, and the hub firewall are provider-network constructs.
- **On-Premises:** carried by On-Premises Perimeter Firewall Deployment for programs running their mission enclave on owned infrastructure, while the cloud-topology activities are narrower.
- **Air-Gapped/Isolated:** covers disconnected cloud regions and disconnected enclaves, whose interior perimeters use the appliance activity.
- **Cyber-Physical System (OT/ICS):** excluded, since OT boundaries use IT/OT Zone and Conduit Segmentation and Industrial Protocol Filtering (DPI).

**Affected Components:**

- **Network Firewall:** the cloud-native firewall, the on-premises appliance pair, and the policies, URL filtering, and TLS inspection they carry.
- **Routing/Switching Fabric:** the peerings, routes, and site cabling that consolidate traffic onto the boundary, carried by the topology and on-premises activities only.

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

**Supplemental Guidance:** This activity carries the design dimension of the outcome's SC-7(3) (partial) mapping by establishing the single managed access point. Document it in the CMP with the network topology records. It is Documentation and event-driven as the architecture changes.

#### NE-2.4.2: Spoke Cloud Network Peering

**Description:** Peer each workload spoke network to the hub so that spoke traffic transits the hub rather than reaching external or peer destinations directly, realizing the hub-and-spoke topology as concrete network peerings.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it is the plumbing that realizes the hub-and-spoke design. It is event-driven as spokes are onboarded.

#### NE-2.4.3: Custom Routing Configuration

**Description:** Configure user-defined routes that force all spoke egress, ingress, and inter-spoke traffic through the hub firewall, leaving no path that bypasses the inspecting boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it steers traffic to the SC-7(3) access point and the SC-7(8) filtering proxy. Without it, the hub firewall could be bypassed. It is event-driven as spokes and destinations change.

#### NE-2.4.4: Cloud-Native Firewall Deployment

**Description:** Deploy the cloud-native firewall in the hub so that a managed, scalable boundary component sits at the consolidated access point and inspects every flow the routing steers to it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-7(3) (partial) mapping by placing the firewall at the managed access point. Recurring cost is High because a premium cloud firewall bills on inspected throughput, which becomes the whole estate's traffic volume.

#### NE-2.4.5: On-Premises Perimeter Firewall Deployment

**Description:** Stand a redundant physical or virtual firewall pair at each on-premises and enclave perimeter, cable and route the site so that every flow leaving or entering the perimeter transits that pair with no alternate path around it, and fail the pair over without dropping the boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(3) (partial) and SC-7(18) (partial) mappings in the on-premises and isolated estate, consolidating each site's external connections through physical topology and routing. In a disconnected enclave, it enforces the perimeters between mission segments, laboratories, and authorized peer enclaves. Its rules come from Firewall Policies and Filtering Rules, and device settings from Network Infrastructure Device Hardening. One-time cost is High because the pair is bought per site.

#### NE-2.4.6: Firewall Policies and Filtering Rules

**Description:** Author the firewall's network and application rule collections that permit only the approved source, destination, port, and protocol combinations and deny all other traffic at the hub boundary, and document the resulting rule set in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the traffic-control dimension of the outcome's SC-7(3) (partial) mapping by defining what may cross the access point. It builds on the approved baseline from Firewall Standardization and Routing Management rather than re-claiming CM-2. It is standing enforcement, so it is not tagged Automate.

#### NE-2.4.7: HTTP/HTTPS Traffic URL Filtering

**Description:** Route outbound HTTP and HTTPS traffic through the firewall's filtering proxy and permit or deny each request by URL and site category, blocking access to disallowed and known-malicious web destinations.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(8) (partial) mapping by filtering egress web traffic by URL and category at the managed interface. It is Level 2, strengthening the mandatory boundary control in Firewall Policies and Filtering Rules.

#### NE-2.4.8: TLS Inspection Advanced Filtering

**Description:** Terminate and decrypt outbound TLS at the firewall, inspect the plaintext for policy violations and data exfiltration, and re-encrypt before forwarding, so that content filtering is not blind to encrypted traffic.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(10), AC-4(4), and SI-4(10) (partial) mappings by decrypting TLS so the firewall can inspect for exfiltration before re-encrypting. SC-8 is not claimed because it terminates encryption. It is Level 2, strengthening the boundary control in Firewall Policies and Filtering Rules.

### NE-2.5: DDoS Protection

**Description:** DDoS Protection defends the same boundary against volumetric and application-layer denial-of-service attacks, absorbing or filtering flood traffic before it exhausts the capacity of the services the program depends on, whether those face the public internet or only its own internal networks. Enable network-layer protection sized to absorb volumetric floods, engage application-layer protection against request-flood attacks on HTTP and HTTPS endpoints, and alert operators when denial-of-service activity is detected or under way, whether it arrives at the boundary or arises inside the environment. Additionally, bound what the program's own hosts and segments are able to emit so that the environment cannot become the source of a flood. It sits alongside Network Firewall at the perimeter, guarding availability where the firewall governs what may cross.

**NIST Control Mapping:**

- **SC-5 (partial):** claimed at the base for Application Layer DDoS Protection against request floods, which no capacity-focused enhancement matches. API Abuse Protection and the Web Application Firewall's Bot Management and Request Rate Limiting hold the other two slices, split by mechanism.
- **SC-5(1) (partial):** claimed for Outbound and Internal Flood Containment, which restricts a compromised host from flooding other systems. It is partial because containment bounds rate and reach rather than removing the ability, and it covers only attack classes a network control can act on.
- **SC-5(2) (full):** Network Layer DDoS Protection absorbs layer-3 and layer-4 floods through capacity, bandwidth, and redundancy, which is this enhancement's mechanism.
- **SC-5(3) (partial):** claimed for DDoS Protection Monitoring and Alerts, which detects denial-of-service indicators in both directions and watches utilization headroom. Link-Anomaly and Jamming-Indicator Monitoring and Alerting holds the RF link slice.

**Deployment Type:**

- **Cloud, Hybrid:** mitigation, monitoring, and containment apply wherever services run in a provider network.
- **On-Premises, Air-Gapped/Isolated:** included because internal exhaustion, storms, and compromised hosts degrade enclaves too, though Network Layer DDoS Protection has no volumetric edge to protect in an isolated enclave.
- **Cyber-Physical System (OT/ICS):** excluded, since OT availability comes from IT/OT Zone and Conduit Segmentation and Industrial Protocol Filtering (DPI).

**Affected Components:**

- **DDoS Protection:** the mitigation services, their monitoring, and the egress rate, storm-control, and source-address filtering configured here.
- **Application/API:** the HTTP and HTTPS endpoints Application Layer DDoS Protection defends against sub-volumetric request floods.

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

**Supplemental Guidance:** This activity carries the outcome's SC-5(2) (full) mapping by absorbing volumetric floods through capacity, bandwidth, and redundancy. Its applicability is narrower than the outcome's Deployment Type, since an isolated enclave with no public address space relies on its own architectural headroom. It is tagged Automate because the managed service detects and mitigates attacks automatically.

#### NE-2.5.2: Application Layer DDoS Protection

**Description:** Engage application-layer DDoS protection on the program's HTTP and HTTPS endpoints to detect and rate-limit request-flood attacks that mimic legitimate traffic and would exhaust application resources below the volumetric threshold.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5 (partial) base mapping by protecting application endpoints against request floods the network-layer mechanism misses. It is tagged Automate because it detects and rate-limits anomalous requests automatically.

#### NE-2.5.3: DDoS Protection Monitoring and Alerts

**Description:** Monitor the DDoS mitigation service and the program's own network telemetry for inbound attack detections, protected-resource utilization, and signs of a denial-of-service condition arising inside the environment, such as internal resource exhaustion, broadcast and multicast storms, or a program host generating flood traffic toward an internal or external target, and alert operators on each so the response and availability impact can be tracked through to mitigation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5(3) (partial) mapping. Its detection is bidirectional, covering internal exhaustion, broadcast storms, and outbound floods alongside inbound detections, which gives it value in isolated environments. Alerts feed the Network Security Posture Dashboard. It is tagged Automate and sits at Level 2.

#### NE-2.5.4: Outbound and Internal Flood Containment

**Description:** Bound what the program's own hosts and segments can emit by applying egress rate limits and per-source connection ceilings at the boundary, enabling broadcast, multicast, and unknown-unicast storm control on access switches, and blocking spoofed source addresses at every point where the program's traffic leaves a segment.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5(1) (partial) mapping by restricting a compromised host or insider from flooding other systems. It is the enforcement counterpart to the outbound indicators DDoS Protection Monitoring and Alerts detects, and in an isolated enclave the threat is almost entirely internal. Source-address filtering keeps the program's network from being used for reflected or amplified attacks. It is Level 2, covering the direction the inbound mitigations do not.

### NE-2.6: Web Application Firewall

**Description:** Web Application Firewall inspects the HTTP and HTTPS requests reaching the program's web-facing applications and rejects those carrying exploit payloads, such as SQL injection, cross-site scripting, and the rest of the OWASP Top 10 attack classes that operate at the application layer rather than the network or transport layer. Deploy the WAF service in front of each internet- and enclave-facing application endpoint, configure the managed and custom rule sets that decide which requests are malicious, set each policy to actively block rather than merely log, and attach the policy to the front-facing endpoints it protects. Additionally, stand the equivalent reverse-proxy enforcement point in front of the applications the program hosts on its own infrastructure, separate and throttle the automated clients that abuse an application without ever exploiting it, hold each exposed API to the schema it declares, and refuse traffic to any route the program's runtime interface inventory does not list. This is the application-layer inspection tier of the boundary, distinct from the sibling Network Firewall's network- and transport-layer filtering and from DDoS Protection's availability defense.

**NIST Control Mapping:**

- **SI-10 (partial):** a web application firewall checks the validity of request headers, query strings, cookies, and body at the network edge and rejects malicious or malformed inputs. Other slices are held by API Security Testing and others, split by lifecycle position and input class. The base is cited because SI-10(1) through SI-10(4) do not describe a WAF policy.
- **SI-10(5) (partial):** carried by API Protection Policy and Schema Validation, which holds requests to the operations, parameters, types, and ranges the interface specification declares and refuses unregistered clients. Single Sign on (SSO) and three Artificial Intelligence focus area outcomes hold other input-class slices.
- **SI-10(6) (partial):** carried by WAF Policy Configurations and Custom Rules, whose OWASP core rule set and custom rules reject SQL injection, cross-site scripting, and other injection classes. The Application focus area's API Security Testing holds the other slice.
- **SC-5 (partial):** claimed for Bot Management and Request Rate Limiting, which bounds unauthenticated automated clients that are abusive by rate rather than content, such as credential stuffing and scraping. DDoS Protection and API Abuse Protection hold the other two slices.
- **CM-7(1) (partial):** claimed for API Gateway Runtime Policy Enforcement, which refuses to route any interface absent from the runtime inventory. Runtime API Inventory and Governance identifies those routes and decides their disposition, so the two are assessed as a pair. Insecure Services and Protocols holds a disjoint slice.
- **Declined:** SC-5(2) and SC-5(3) belong to DDoS Protection. The SC-7 base is already held at three scopes in this focus area, and SC-7(5) and SC-7(8) are held by Network Micro Segmentation and Network Firewall. SI-3 stays with the Device and Infrastructure focus area's host anti-malware. WAF Service Selection and WAF Policy and Service Endpoint Associations only deploy and attach the mechanism.

**Deployment Type:**

- **Cloud, Hybrid:** the provider-service activities attach a policy to a cloud front door, application gateway, or load balancer.
- **On-Premises:** included for On-Premises Reverse-Proxy WAF Deployment, which protects applications on owned infrastructure, while the provider-service activities are narrower.
- **Air-Gapped/Isolated:** covers disconnected cloud regions and real enclaves, though Bot Management and Request Rate Limiting falls back on rate ceilings where clients are enumerated.
- **Cyber-Physical System (OT/ICS):** excluded, since OT operator interfaces are reached through authorized conduits rather than a web edge.

**Affected Components:**

- **Web Application Firewall:** the inspection function this outcome deploys, populates, sets to blocking, attaches, and extends with bot, rate, and API policy.
- **Load Balancer/Reverse Proxy/API Gateway:** cited because every deployment activity rides on a gateway, front door, load balancer, or reverse proxy.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the program-written and vendor web applications the policies front, including enclave ticketing, wiki, and console services.
- **API/Interface Contract:** the declared schema and runtime interface record that only the two API activities use, which is why the Application/API parent is not cited.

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

**Supplemental Guidance:** This activity carries no independent control citation, since it stands up the enforcement point the rule set then populates. It is event-driven as web-facing applications are onboarded.

#### NE-2.6.2: WAF Policy Configurations and Custom Rules

**Description:** Configure the managed rule sets, namely the provider's OWASP core rule set and known-exploit signatures, and author any application-specific custom rules so the WAF inspects each HTTP and HTTPS request and blocks SQL injection, cross-site scripting, and other application-layer exploit payloads, then document the resulting rule set and policy configuration in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries both of the outcome's SI-10 (partial) and SI-10(6) (partial) mappings. The base covers validity checks across every request component, and the enhancement covers the injection-prevention subset. It is standing enforcement, so it is not tagged Automate.

#### NE-2.6.3: WAF Policy Mode

**Description:** Set each WAF policy to prevention mode, which actively blocks, once its rules have been tuned, and use detection-only mode solely as a temporary tuning stage so that in steady state malicious requests are rejected rather than merely logged.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SI-10 (partial) and SI-10(6) (partial) mappings, deciding whether failed inputs are blocked or only logged. An injection rule left in detection-only mode prevents nothing. It is event-driven as rules move from tuning into enforcement.

#### NE-2.6.4: WAF Policy and Service Endpoint Associations

**Description:** Associate each configured WAF policy with the specific front-facing service endpoints it protects, such as application gateway listeners, front-door routes, or load-balancer frontends, so every web-facing entry point is bound to an enforcing policy and none is left uncovered.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it binds the SI-10 policy to endpoints in the request path. Without it, a configured policy inspects no traffic. It is event-driven as endpoints are onboarded.

#### NE-2.6.5: On-Premises Reverse-Proxy WAF Deployment

**Description:** Place a reverse proxy running the program's web application firewall rule engine in front of each web application hosted on infrastructure the program owns, terminate client connections there so no request reaches the application server directly, and load it with the same rule content and blocking mode the provider-edge policies carry.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10 (partial) and SI-10(6) (partial) mappings in the on-premises and disconnected estate. An enclave's internal web applications and consoles are reachable by any host there, so an adversary with a foothold attacks them directly. Use the same rule sets WAF Policy Configurations and Custom Rules maintains, and update signatures through the program's existing offline path.

#### NE-2.6.6: Bot Management and Request Rate Limiting

**Description:** Classify the automated clients reaching each web application through the WAF's bot signatures, client fingerprinting, and challenge mechanisms, permit the automation the mission depends on through an explicit allow-list, and apply per-client and per-endpoint request rate ceilings that throttle or block the credential-stuffing, scraping, and enumeration traffic the rest of it generates.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-5 (partial) mapping as the third disjoint slice of that base control. A credential-stuffing run sends well-formed requests at volumes no capacity control notices, so rate and client classification stop it rather than payload inspection. Allow-list search indexing, monitoring probes, and partner integrations before tuning. It is tagged Automate and sits at Level 2.

#### NE-2.6.7: API Protection Policy and Schema Validation

**Description:** Load each exposed API's schema into the WAF as an API protection policy, reject requests whose operation, path, parameters, types, or value ranges fall outside what that schema declares, restrict the interface to its registered client population, enable the API-specific rule content covering broken object-level authorization, mass assignment, and the other abuse patterns generic web rules do not carry, and document the resulting API protection policy in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-10(5) (partial) mapping and is this outcome's one true allow-list, refusing anything the schema does not permit. An inaccurate schema is a defect for the Application focus area's API outcomes to fix, not a reason to relax the policy. It also contributes to the SI-10 (partial) and SI-10(6) (partial) claims. Undocumented APIs are refused by API Gateway Runtime Policy Enforcement instead.

#### NE-2.6.8: API Gateway Runtime Policy Enforcement

**Description:** Admit only the routes recorded in the runtime interface inventory the Application focus area's Runtime API Inventory and Governance maintains, apply each record's authentication, authorization, and rate-limiting policy to the traffic admitted, and refuse traffic to any route with no record.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-7(1) (partial) mapping as the enforcement half of the obligation Runtime API Inventory and Governance identifies. Roll out in report mode first to find legitimate routes the inventory is missing, since default-deny against an incomplete inventory takes production down. Express policies through Policy-as-Code Evaluation rather than gateway-specific configuration. It is Level 2 and tagged Automate, since the gateway evaluates every request.

### NE-2.7: Secure Remote Access

**Description:** Secure Remote Access establishes the mediated, monitored paths by which legitimate human operators reach the internal environment from outside it, without exposing internal systems directly to the operator's own endpoint or to the public network. Provide a private access broker rather than public RDP or SSH, manage the keys and certificates that authenticate those sessions, and interpose an isolated virtual desktop or a clientless browser session so the user endpoint never joins the internal network directly. Monitor and alert on the resulting sessions, and open a target host's port only for the window an approved request requires. This is the human-access concern of the boundary, covering administrators, remote workers, and third-party support personnel, and it is distinct from the machine-traffic filtering the firewall, WAF, and DDoS outcomes perform.

**NIST Control Mapping:**

- **AC-17 (partial):** claimed at the base for Virtual Desktop Isolation and Browser Based Access, each an authorized remote-access type whose restrictions and configuration are set before connections are allowed. Narrower access outcomes elsewhere defer to this general fabric, and the other activities here hold its enhancements.
- **AC-17(1) (partial):** claimed for Virtual Desktop Monitoring and Alerting, which monitors and controls remote sessions automatically. Access Process for Third-Party Support holds the disjoint slice for vendor support sessions.
- **AC-17(2) (partial):** claimed for Remote Access Key Management, which manages the keys and certificates behind encrypted remote sessions.
- **AC-17(3) (partial):** claimed for Private Remote Access, which routes all remote access through a private broker instead of public RDP or SSH. Authorized Cloud Access Point Integration holds the cloud enclave's management-path slice.
- **AC-17(9) (full):** claimed for Remote Session Disconnect Capability, since building the capability and fixing the period is the whole enhancement.
- **SC-7(7) (full):** claimed for Split Tunneling Prevention, which sets the prohibition and its enumerated exception conditions. Its subject is the remote device's connectivity, so it does not reopen the SC-7 base.
- **CM-7 (partial):** claimed at the base for JIT Network Port Access, whose time-bound opening and closing of a host port is a distinct least-functionality dimension. Policy Service Restrictions and Service Communication Configuration hold other disjoint CM-7 slices.
- **SC-10 (full):** carried by Idle Network Connection Termination, which ends a session's network connection at its close or after inactivity. No other outcome claims it.
- **Declined:** AC-17(4) is not claimed, since Privileged Credential Vaulting and Session Brokering governs privileged remote actions.

**Deployment Type:**

- **Cloud, Hybrid:** the broker, session keys, access types, monitoring, split-tunnel prohibition, and disconnect capability all mediate external sessions into provider-hosted environments.
- **On-Premises:** included because virtual-desktop and broker access apply to on-premises targets too.
- **Air-Gapped/Isolated:** included only for JIT Network Port Access, since the other activities govern external sessions an enclave does not have.
- **Cyber-Physical System (OT/ICS):** excluded, since OT remote maintenance uses OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Remote Access/VPN Gateway:** the private broker and the client configuration the split-tunnel and disconnect activities act on.
- **Virtual Desktop Infrastructure (VDI):** the isolated desktop tier and the clientless browser session beside it.
- **Virtual Machine/Server:** the target hosts whose ports are removed from public exposure and opened just in time, with no other compute sub-value touched.
- **Identity Platform:** kept at the parent level because operators, session credentials, and broker authorization span several of its sub-values.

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

**Supplemental Guidance:** This activity carries the outcome's AC-17(3) (partial) mapping by funneling remote access through a managed access control point instead of public listeners. It is a standing broker, so it is not tagged Automate.

#### NE-2.7.2: JIT Network Port Access

**Description:** Implement time-bound, just-in-time opening of specific host ports and services only when an authenticated, approved request requires them, closing them automatically when the access window expires, and document the JIT eligibility and approval criteria in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-7 (partial) claim at the base, keeping host ports closed by default and opening one only for an approved session. It differs from the standing service policy in Policy Service Restrictions and opens no AC-17 claim. It is Level 2, and it is the one activity here that also applies inside an isolated enclave. It is tagged Automate because the broker grants and revokes ports automatically.

#### NE-2.7.3: Remote Access Key Management

**Description:** Manage the SSH keys, client certificates, and other credentials that authenticate remote-access sessions, enrolling them into the program's secret store and binding their generation, rotation, and revocation to the Key Management Plan (KMP).

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(2) (partial) mapping by keeping remote-session keys and certificates managed rather than static or shared. Document algorithms, rotation intervals, and revocation triggers in the KMP. It is event-driven as operators and access paths change.

#### NE-2.7.4: Virtual Desktop Isolation

**Description:** Provision a virtual desktop infrastructure (VDI) tier that remote operators connect into, so the internal network is reached only from the managed virtual desktop and never directly from the operator's own potentially untrusted endpoint, and document its usage restrictions and connection requirements as an authorized remote-access type.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Extensive; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's AC-17 (partial) base mapping by establishing the isolated virtual desktop as an authorized remote-access type. Its cost is the highest in this outcome because the tier is sized to concurrent sessions and carries ongoing per-seat licensing. It is event-driven as the remote-workforce footprint changes.

#### NE-2.7.5: Browser Based Access

**Description:** Offer a clientless, browser-based access option for lower-assurance or unmanaged-endpoint scenarios where a full VDI or installed client is not warranted, and document its permitted scope and connection requirements as a separate authorized remote-access type.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's AC-17 (partial) base mapping as a second authorized remote-access type, mediated entirely through the browser. It is Level 2, extending coverage where a full virtual desktop does not fit. It is event-driven as access needs change.

#### NE-2.7.6: Virtual Desktop Monitoring and Alerting

**Description:** Monitor the remote-access and virtual-desktop sessions for connection activity, anomalous behavior, and policy violations, and alert operators so active remote sessions are observable while under way and reviewable afterward.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(1) (partial) mapping as the general remote-session monitoring fabric the Identity focus area's vendor-session monitoring defers to. It is tagged Automate and sits at Level 2, adding assurance over mandatory access mediation.

#### NE-2.7.7: Split Tunneling Prevention

**Description:** Prevent a remote device from holding a connection into the program's environment and a route to any other network at the same time, enforcing full-tunnel routing on every remote-access client, and permit an exception only where a specific split is securely provisioned under safeguards documented in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(7) (full) mapping. A split-tunneled endpoint bridges the program's environment and a network the program does not control, bypassing every boundary control. Where an exception is required, such as local printing, enumerate the permitted destinations rather than writing a general exclusion.

#### NE-2.7.8: Remote Session Disconnect Capability

**Description:** Build and exercise the capability to disconnect or disable remote access, for a single session or for the whole remote-access path at once, within the time period the program defines, and document that period together with the roles authorized to invoke the disconnect in the IRP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(9) (full) mapping and is the enforcement end of Virtual Desktop Monitoring and Alerting. Build it to cut a single session and the entire remote-access path when the broker is implicated. Document it in the IRP, and test it annually. It is a human decision, so it is not tagged Automate.

#### NE-2.7.9: Idle Network Connection Termination

**Description:** Terminate the network connection behind a remote or management session when the session ends or after a defined period of inactivity, at the gateway or broker that terminates the connection rather than relying on the client to close it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-10 (full) mapping. It closes abandoned VPN or management tunnels whose application session has ended, which neither on-demand disconnect nor the Identity focus area's session termination covers.

### NE-2.8: Telemetry, Tracking, and Command (TT&C) Link Security

**Description:** Telemetry, Tracking, and Command (TT&C) Link Security protects the RF space data link between the ground segment and a fielded spacecraft, which is the one channel in a space vehicle program that reaches directly into a physical platform without crossing the terrestrial network boundaries the rest of this focus area defends. Authenticate and encrypt the command uplink and the telemetry downlink under the CCSDS Space Data Link Security Protocol, so the spacecraft executes only commands from an authenticated ground segment and ground trusts its telemetry as genuinely sourced from its own vehicle. Additionally, monitor the link's own signal-quality indicators for the degradation pattern a jamming, spoofing, or interference event produces. This link is the boundary capability's command-and-control channel onto a cyber-physical platform beyond the reach of every other mechanism it builds, distinct from the ground segment's own IT access paths, which the sibling Secure Remote Access outcome already governs.

**NIST Control Mapping:**

- **IA-3(1) (partial):** claimed for Command Uplink Authentication and Encryption and Telemetry Downlink Authentication and Integrity Protection, since CCSDS SDLS cryptographically authenticates ground and spacecraft to each other before accepting frames. OT/Legacy Device Identity Controls holds the terrestrial slice, split by channel.
- **SC-8 (partial), SC-8(1) (partial):** claimed for the uplink and downlink confidentiality and integrity that SDLS authenticated encryption provides. The Data focus area's TLS Encryption Enforcement and Secure File Transfer and Management Protocols hold the other two slices, split by channel.
- **SC-5(3) (partial):** claimed for Link-Anomaly and Jamming-Indicator Monitoring and Alerting, which watches ground receiver signal-quality telemetry for jamming or spoofing patterns. DDoS Protection holds the network-layer slice. Physical anti-jam engineering belongs to the Program Protection Plan, and no SABER outcome performs it.
- **SC-40 (partial):** the framework's only claim of the control. The uplink and downlink activities defeat imitative and spoofed signals, and Link-Anomaly and Jamming-Indicator Monitoring and Alerting detects interference. It is partial because spread spectrum and frequency hopping belong to the radio design.
- **Declined:** the IA-3 base adds nothing beyond the enhancement. SC-8(2) is unneeded, since protection is re-established after an outage, and SC-8(3) and SC-8(4) are not implemented anywhere. SC-5(1), SC-5(2), and the SC-5 base do not fit RF interference, which SC-5(3) already covers. AC-17 stays with Secure Remote Access for ground segment operator access. SC-12, SC-13, and SC-28(3) belong to the Data focus area's Cryptographic Management capability.

**Deployment Type:**

- **On-Premises:** the ground station antenna and receiver, where SDLS terminates on the ground side, is physical facility infrastructure.
- **Cyber-Physical System (OT/ICS):** the spacecraft itself belongs to this category, and all three activities apply to both included environments.
- **Cloud, Hybrid:** excluded, since frame authentication, encryption, and link monitoring execute at the RF terminal rather than in cloud-hosted ground software.
- **Air-Gapped/Isolated:** excluded, because a TT&C link is by design the program's routine external connectivity.

**Affected Components:**

- **OT/ICS Device:** cited at the parent level, since a spacecraft bus and flight computer do not fit the Industrial Controller/SCADA sub-value.
- **Network Infrastructure:** cited at the parent level, since no sub-value describes a ground station's space-data-link terminal.
- **Cryptographic Hardware/HSM:** the onboard and ground-side hardware holding the SDLS key material, governed by the Data focus area's Cryptographic Management capability.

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

**Supplemental Guidance:** This activity carries part of the outcome's SC-40 (partial) mapping, the ground-to-spacecraft dimension of its IA-3(1) (partial) mapping, and the uplink half of its SC-8 and SC-8(1) (partial) mappings. A spacecraft that executes any frame on its command frequency is commandable by anyone who can reach it. Effort, cost, and timeline are at the top of the scales because the keys and frame logic are built into flight software before launch, so a late start means a costly retrofit.

#### NE-2.8.2: Telemetry Downlink Authentication and Integrity Protection (CCSDS SDLS)

**Description:** Apply the CCSDS Space Data Link Security Protocol to the telemetry downlink so ground authenticates each telemetry frame as genuinely sourced from its own spacecraft and detects any frame altered or injected in transit, and encrypt downlink content whose sensitivity warrants confidentiality under the same approved algorithm baseline the uplink uses.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the spacecraft-to-ground dimension of the outcome's IA-3(1) (partial) mapping and the downlink half of its SC-8 and SC-8(1) (partial) mappings. A spoofed downlink feeds false data into health monitoring and orbit determination, which can push operators into a harmful command decision. It shares the uplink's cost profile because both are engineered as one SDLS implementation.

#### NE-2.8.3: Link-Anomaly and Jamming-Indicator Monitoring and Alerting

**Description:** Monitor the ground receiver's signal-quality telemetry, including carrier lock status, bit error rate, signal-to-noise ratio, and frame-acceptance and frame-reject counts, for the degradation pattern a jamming, spoofing, or interference event produces, and alert operators when an indicator crosses its defined threshold so a link-availability event is investigated as a potential security incident rather than dismissed as routine RF variation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the detection part of the outcome's SC-40 (partial) mapping and its SC-5(3) (partial) mapping by monitoring ground receiver signal-quality indicators and alerting on a link denial-of-service condition. It detects rather than defeats jamming, turning a degraded link into a tracked security event with an owner. It is tagged Automate and sits at Level 2.

### NE-2.9: Unidirectional Gateways

**Description:** Unidirectional Gateways enforce strictly one-way data movement across the IT/OT boundary using hardware data diodes, whose physics permit transmission in a single direction and make return traffic impossible, a stronger guarantee than a firewall rule that could be misconfigured or bypassed. Identify where each diode must sit on the boundary, deploy the diode hardware, define the specific data and protocols permitted to cross in the sanctioned direction, and monitor the gateway's own health and integrity. This is the transfer mechanism used wherever data must leave a protected environment but nothing may flow back into it, and it applies on the same terms to an isolated enclave that has to export its telemetry without accepting a return path. It is named for the IT/OT boundary it most often sits on, where it complements the zone-and-conduit boundaries IT/OT Zone and Conduit Segmentation draws inside the OT estate.

**NIST Control Mapping:**

- **AC-4(21) (partial):** a hardware data diode separates information flows by physical means, making the reverse flow electrically impossible. Data Diode/Gateway Hardware Deployment provides the separation, Allowed Data Flow/Protocol Definition defines it, and One-Way Enclave Telemetry and Audit Export extends it to enclave export, so the claim is shared across those three. It is distinct from the rule-based AC-4 base claims and from Cross Domain Solution (CDS) Transfer Procedures, which inspects content.
- **Declined:** Gateway Placement and Boundary Identification is the design foundation rather than a control, and Gateway Health and Integrity Monitoring is passive observation that stands up no new control.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** diodes are physical hardware sited at the IT/OT boundary or on an isolated enclave's export path.
- **Cloud, Hybrid:** excluded, because a one-way hardware diode has no cloud equivalent.

**Affected Components:**

- **Cross-Domain/Boundary Transfer:** the diode itself and the permitted one-way flows defined across it.
- **OT/ICS Device:** cited at the parent level for the control and legacy estate whose telemetry leaves through the gateway.
- **Virtual Machine/Server:** the transmit and receive proxy tier that reassembles protocols and, for enclave export, buffers and replays records.

**Security Impact:** Moderate, since a stateful firewall rule still enforces direction on the same boundary, and the diode adds a physical guarantee against that rule being misconfigured or bypassed.

#### NE-2.9.1: Gateway Placement and Boundary Identification

**Description:** Identify each point on the IT/OT boundary where telemetry must leave a control environment while no return path may exist, specify the placement of a unidirectional gateway at each such point, and document the boundary and its required data direction in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it is the boundary design the hardware deployment enforces. Document it in the CMP alongside the OT zone-and-conduit records. It is Documentation and event-driven as the OT architecture changes.

#### NE-2.9.2: Data Diode/Gateway Hardware Deployment

**Description:** Deploy the data diode or unidirectional gateway hardware at each identified boundary point so that data is transmitted in the single sanctioned direction and return traffic is physically impossible rather than merely rule-restricted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Extensive; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the physical-separation dimension of the outcome's AC-4(21) (partial) mapping. One-time cost is Extensive because each boundary needs its own purpose-built diode and proxy tier, which puts multi-boundary deployments into program-level capital planning. It is event-driven as boundary points are identified.

#### NE-2.9.3: Allowed Data Flow/Protocol Definition

**Description:** Define the specific data types, files, and protocols permitted to traverse the gateway in the sanctioned direction, deny everything else, record the permitted one-way flows as the required information-type separations the diode enforces, and document the definition in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the definition dimension of the outcome's AC-4(21) (partial) mapping, specifying the permitted flows by information type. It is Documentation, while the hardware denies everything else. It is event-driven as the exported telemetry changes.

#### NE-2.9.4: Gateway Health and Integrity Monitoring

**Description:** Monitor each unidirectional gateway's operational health and hardware integrity from the receiving side, and alert operators if a diode fails, degrades, or shows any indication that its one-way guarantee is compromised.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since its passive observation confirms the AC-4(21) separation still holds. It is tagged Automate and sits at Level 2, guarding against a silent diode failure.

#### NE-2.9.5: One-Way Enclave Telemetry and Audit Export

**Description:** Export the audit records, sensor telemetry, and detection findings an isolated or higher-classification enclave has to deliver to the program's monitoring environment across a unidirectional gateway, buffering and replaying on the transmit side so that no acknowledgement, query, or configuration is ever carried back into the enclave.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4(21) (partial) mapping at an enclave export boundary, so the enclave stays observable from outside without becoming reachable. Since a one-way path carries no acknowledgement, the transmit proxy buffers, sequences, and re-sends, and the receiver detects gaps from the sequence. Permitted record types follow Allowed Data Flow/Protocol Definition. It is Level 2, since not every program has this boundary.

### NE-2.10: Cross Domain Solution (CDS) Transfer Procedures

**Description:** Cross Domain Solution (CDS) Transfer Procedures mediate the movement of data between security domains of differing classification or sensitivity level through accredited cross domain products and a human-governed workflow, so no data crosses a domain boundary without authorization, inspection, and an audit record. Select the product from the accredited baseline the national cross domain authority maintains, route each transfer through a request-and-approval gate, and release the high-volume flows a human queue cannot absorb against explicit type and content rules instead. Inspect and filter content against the domain's transfer policy before release, log the filtering actions and their results for review, reaccredit the CDS itself on a recurring cycle, and run any transfer that cannot use the accredited product through a governed manual procedure performed by appointed transfer agents. This is the multi-level counterpart to the single-direction Unidirectional Gateways mechanism, since a diode enforces direction by physics at the IT/OT boundary while a CDS enforces domain-crossing policy on data whose sensitivity, not just its direction, is the boundary.

**NIST Control Mapping:**

- **SC-46 (partial):** claimed for CDS Transfer Request and Approval Workflow, which operates the accredited CDS as the policy enforcement mechanism between security domains. SC-46 has no enhancements, and no other outcome claims it.
- **SC-7(22) (partial):** the CDS's high-side and low-side interfaces terminate in separate subnets dedicated to each domain, never bridged. It is held as a partial claim at the outcome level because no activity performs the placement, though CDS Accreditation and Periodic Reassessment confirms it.
- **AC-4(8) (partial):** carried by Content Inspection/Filtering Prior to Transfer, which inspects transfer content against security policy filters and blocks or quarantines failures. The other AC-4 enhancements here complete the filter.
- **AC-4(12) (partial):** claimed for Policy-Based Automated Transfer Release, which bases release on verified data type identifiers such as file signatures rather than filenames. No other outcome claims it, and it decides whether a human must be asked rather than whether content passes.
- **AC-4(15) (partial):** carried by the same inspection activity, whose dirty-word and classification-marking checks look for unsanctioned information, one partial slice of the filter.
- **AC-4(17) (partial):** carried by that activity, binding each filter decision to the source and destination domains the request workflow validates, another partial slice of the filter.
- **AC-4(26) (partial):** claimed for Transfer Audit Logging and Review, which records and audits filtering actions and results for cross-domain transfers.
- **AC-4(31) (partial):** carried by the inspection activity, whose block, strip, and quarantine outcomes keep failed content out of the receiving domain, a partial slice of the filter. None of these claims reopens the AC-4 base or the AC-4(21) diode claim.
- **AC-4(20) (full):** CDS Product Selection and Baseline List Compliance selects the solution from the national baseline list and confirms its configuration meets current design requirements.
- **CA-3(6) (partial):** carried by CDS Transfer Request and Approval Workflow, which verifies that the requester and destination domain are authorized before the CDS releases a transfer. The interconnection agreements set the authorizations it checks.
- **Declined:** AC-4(14) is not claimed, since the accredited product's own filter definitions fix the format specifications. CDS Accreditation and Periodic Reassessment carries no citation, since authorization evidence for the SC-46 mechanism belongs in the traceability artifact. SA-4 stays with the Manage pillar and the Application focus area. CA-2(1) is assessment evidence rather than a design-intent control.

**Deployment Type:**

- **On-Premises, Air-Gapped/Isolated:** accredited cross domain solutions bridge classified enclaves on the on-premises and disconnected estate.
- **Cloud, Hybrid:** included because an IL6 cloud enclave still runs the request, approval, audit, and manual transfer procedures.
- **Cyber-Physical System (OT/ICS):** excluded, since Unidirectional Gateways serves the IT/OT boundary.

**Affected Components:**

- **Cross-Domain/Boundary Transfer:** the accredited CDS, its high-side and low-side interfaces, and the transfer path across it.
- **Application/API:** the request, approval, and automated release workflow and the filtering and logging functions the guard runs.
- **Storage/Database:** the queued, quarantined, and released content and the tamper-evident audit records of every filtering action.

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

**Supplemental Guidance:** This activity carries the outcome's AC-4(20) (full) mapping, which DoDI 8540.01 requires of every cross domain solution. A program must choose from the national cross domain authority's baseline list and pass a laboratory assessment before its own accreditation, which sets this outcome's schedule. Engage early, because a requirement found after the architecture is fixed often forces rework. Its Long-term estimate reflects the authority's calendar.

#### NE-2.10.2: CDS Transfer Request and Approval Workflow

**Description:** Route every cross-domain transfer through a request-and-approval workflow in which a human authority validates the requester, the data, and the destination domain against the transfer policy and authorizes the transfer before the CDS releases it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-46 (partial) and CA-3(6) (partial) mappings by operating the accredited CDS as the authorization gate every transfer must pass. It is Process and not tagged Automate, because cross-domain release requires human review.

#### NE-2.10.3: Policy-Based Automated Transfer Release

**Description:** Define the release rules the guard applies without human intervention for each high-volume or continuous transfer flow that a per-transfer human queue cannot absorb, expressed as verified data type identifiers, structural conformance to an enumerated format, source and destination pairing, and the marking the content carries, and route every transfer that falls outside those rules into the human approval workflow as an exception.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4(12) (partial) mapping. Per-transfer human approval cannot keep up with streamed telemetry, replicated feeds, or continuous log egress. Write rules as a narrow allow-list on a named source and destination pair, route everything else to the human workflow, and expect the accreditation authority to assess the rule set. Filtering and auditing still apply to every release. It is tagged Automate at Level 2.

#### NE-2.10.4: Content Inspection/Filtering Prior to Transfer

**Description:** Inspect and filter each transfer's content against the domain's transfer policy, including format checks, dirty-word and classification-marking filters, and structure validation, for the uniquely identified and authenticated source and destination domain pair before release, and block, strip, or quarantine any content that fails a filter so that it never reaches the receiving focus area.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Extensive; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries four of the outcome's AC-4-family mappings: AC-4(8) (partial) for policy filters, AC-4(15) (partial) for dirty-word and marking checks, AC-4(17) (partial) for authenticated source and destination binding, and AC-4(31) (partial) for keeping failed content out. An accredited product delivers the filtering, so cost is a program-level acquisition, and the timeline follows accreditation. The filters narrow human review rather than replace it, so it is not tagged Automate.

#### NE-2.10.5: Transfer Audit Logging and Review

**Description:** Record every transfer's filtering actions, results, and disposition in a tamper-evident audit log, and review those logs on a defined cadence to detect policy violations, filter failures, and attempted unauthorized transfers.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4(26) (partial) mapping. Filtering actions are captured automatically, and periodic human review detects violations and filter failures. It is not tagged Automate because that review is human.

#### NE-2.10.6: CDS Accreditation and Periodic Reassessment

**Description:** Accredit the cross domain solution product against the governing cross-domain and connection-approval requirements before it enters operation, and reassess and reaccredit it on the mandated recurring cycle to confirm the CDS remains authorized and effective.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries no independent control citation, since accreditation is assessment of the SC-46 mechanism and belongs in the traceability artifact. It confirms the outcome's SC-7(22) (partial) subnet separation as part of connection approval. It is Process, repeated annually within the authorization period.

#### NE-2.10.7: Manual Cross-Domain Media Transfer

**Description:** Govern every transfer between classification levels that does not pass through the accredited cross domain product by an approved manual procedure performed by appointed, trained transfer agents, requiring a second agent's review of every transfer to a lower classification, scanning and verifying content on a dedicated transfer system, and logging each transfer with its media, content, agents, and approval.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation. The Data focus area's Media Protection Policy and Procedures holds MP-5 and MP-8 for media handling and downgrading. DoD and intelligence community programs often call these agents data transfer agents and the procedure assured file transfer. Use the transfer log to find recurring flows that should move onto the accredited product. A downgrade that skips the second agent's review is a spillage, handled through the Response focus area's spillage response.

### NE-2.11: Industrial Protocol Filtering (DPI)

**Description:** Industrial Protocol Filtering (DPI) reaches past the addresses and ports of an OT flow into the industrial protocol payload itself, so that traffic a conduit already permits is judged on the specific command it carries rather than on where it came from. Deploy inspection that parses the protocols the environment actually runs, such as Modbus, DNP3, EtherNet/IP, and OPC-UA, allow-list the function codes each source is sanctioned to issue, block and alert on every command outside that list, and tune the rules so operators are not buried in false positives. This is the command-layer control operating inside the conduits IT/OT Zone and Conduit Segmentation authorizes, which offers a different guarantee than the one-way physics of Unidirectional Gateways.

**NIST Control Mapping:**

- **SC-7(17) (partial):** the enhancement names deep packet inspection that verifies application-layer protocol adherence, which industrial protocol inspection does. Protocol-Aware DPI Deployment provides the engine, Allowed Function Code/Command Allow-Listing sets the specification, and Unauthorized Command Blocking and Alerting enforces it. No other outcome claims it, and the SC-7 base is not reopened.
- **SC-7(18) (partial):** claimed for the deployment activity's per-point failure disposition, decided and recorded with the process owner. It is partial because a conduit whose loss would endanger the process fails open with compensating monitoring.
- **SI-4(4) (partial):** the function-code allow-list sets the criteria for unauthorized traffic, DPI Rule Tuning and False-Positive Management refines them, and Unauthorized Command Blocking and Alerting monitors and alerts against them. Protocol-Aware DPI Deployment is the monitoring point, and IDPS holds the IT slice.
- **Declined:** the AC-4 base stays with the segmentation outcomes that admit flows to a conduit. AC-4(8), AC-4(21), and AC-4(26) stay with Cross Domain Solution (CDS) Transfer Procedures and Unidirectional Gateways, while this outcome judges commands inside permitted flows.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** industrial protocol traffic exists only on the OT and legacy estate.
- **Cloud, Hybrid:** excluded, since no industrial protocol conduit terminates in a provider network.

**Affected Components:**

- **Industrial Controller/SCADA:** the controllers and supervisory systems whose unsanctioned writes, program downloads, and mode changes are dropped at the conduit.
- **Industrial Protocol Filtering (OT DPI):** the inline engine, its protocol parsers, the allow-list rules, and their tuning.

**Security Impact:** Moderate, since conduit allow-listing already confines which sources may reach each OT asset, leaving this outcome to judge the specific command a permitted source sends.

#### NE-2.11.1: Protocol-Aware DPI Deployment

**Description:** Deploy inline deep packet inspection at each IT/OT conduit and boundary point carrying industrial traffic, loaded with parsers for the specific protocols in use so that every flow can be decoded and evaluated at the application layer rather than by address and port alone.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SC-7(17) (partial) mapping, its SC-7(18) (partial) mapping, and the monitoring point of its SI-4(4) (partial) mapping. Decide each inspection point's fail-open or fail-closed disposition with the process owner and record it in the CMP, since the safe failure mode depends on the process behind it. The timeline is Long-term because each insertion is negotiated against plant outage windows.

#### NE-2.11.2: Allowed Function Code/Command Allow-Listing

**Description:** Enumerate per protocol and per source the function codes and commands each communicating party is sanctioned to issue, for example supervisory polling reads without the write, program-download, and device-mode codes, then permit only those and record the resulting allow-list in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the specification dimension of the outcome's SC-7(17) (partial) mapping and the criteria half of its SI-4(4) (partial) mapping. Derive the sanctioned command set with the control and process engineers, and document it in the CMP. It is Documentation and event-driven as control logic and procedures change.

#### NE-2.11.3: Unauthorized Command Blocking and Alerting

**Description:** Configure the inspection to drop any industrial protocol command falling outside the allow-list and to alert both the security operations team and the control-room operators, so an unsanctioned write, program download, or device-mode change is stopped at the conduit and surfaced while it is happening.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the enforcement dimension of the outcome's SC-7(17) (partial) mapping and the monitoring-and-alert dimension of its SI-4(4) (partial) mapping. It is tagged Automate because the engine decides at line rate. Route alerts to control-room operators as well as security operations, since only they can judge the physical consequence.

#### NE-2.11.4: DPI Rule Tuning and False-Positive Management

**Description:** Review the blocks and alerts the inspection produces against observed legitimate process behavior, refine the rules to eliminate false positives without widening the sanctioned command scope, and record each tuning decision in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the criteria-refinement dimension of the outcome's SI-4(4) (partial) mapping. Because a false positive can halt a physical process, run new rules in detection-only mode before blocking, and fix persistent noise rather than tolerate it. It is Level 2 and not tagged Automate, since tuning needs engineering judgment.

### NE-2.12: Ports, Protocols, and Services Matrix (PPSM)

**Description:** Ports, Protocols, and Services Matrix (PPSM) is the register of record for every port, protocol, and service permitted to cross a program boundary, holding each entry to its DoD Category Assurance List (CAL) assurance category and to a documented, approved justification. Register each boundary-crossing PPS and align it to its CAL category, publish the approved baseline, validate automatically that the firewalls, gateways, and service-edge policies actually deployed agree with that baseline, and recertify the matrix on a recurring cycle. This is the governing layer above the enforcement mechanisms the rest of the capability builds, since those mechanisms decide traffic case by case while the matrix decides what was ever permitted to be reachable at all.

**NIST Control Mapping:**

- **CM-7(3) (partial):** the DoD PPSM process, with its CAL categories and per-boundary registration, is the registration requirement the enhancement names. Its registration, approval, and oversight dimensions are shared by the three PPSM activities. The CM-7 base is held elsewhere for what runs on hosts or services, while this outcome governs what crosses a boundary.
- **SI-4(22) (partial):** claimed for Boundary Enforcement Validation Against PPSM, which detects and alerts on unauthorized services reachable at a boundary. No other outcome claims it.
- **Declined:** CM-7(1) stays with Unapproved Service Usage Monitoring and Alerting and Insecure Services and Protocols, since recertification is registration oversight. The boundary controls this outcome records stay with the enforcement outcomes. CM-2 stays with Network Centralization and Standardization, and the CM-7 base with Platform Service Network Integration.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every boundary has ports, protocols, and services crossing it, so all activities apply.
- **Cyber-Physical System (OT/ICS):** included because industrial protocols crossing IT/OT conduits are registered entries, though not the services on individual OT devices.

**Affected Components:**

- **Network Infrastructure:** the firewalls, gateways, and boundary devices whose rules are compared against the PPS baseline.
- **Application/API:** the application services reachable across a boundary, each registered with its justification and CAL category.
- **Compute:** the hosts and platform services exposing a registered port or protocol across a boundary.
- **OT/ICS Device:** the control estate whose boundary-crossing industrial protocols are registered at the conduit.

**Security Impact:** Moderate, because the firewalls and gateways enforce the boundary whether or not the matrix exists, and what the register adds is the justification and validation that keep that enforcement honest.

#### NE-2.12.1: PPSM Registration and CAL (category assurance list) Alignment

**Description:** Register every port, protocol, and service that crosses a program boundary, record each entry's CAL assurance category together with the mitigation or configuration that category requires, and remediate or retire any entry the CAL restricts or prohibits in the program's usage context.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the registration dimension of the outcome's CM-7(3) (partial) mapping, which DoDI 8551.01 makes a precondition of connection approval, while a non-DoD system follows its network owner's equivalent. It is Process, performed against the enterprise PPSM authority. It is event-driven as boundary crossings are added, changed, or retired.

#### NE-2.12.2: PPS Baseline Documentation and Approval

**Description:** Publish the approved PPS baseline listing each registered port, protocol, and service with its boundary, its mission justification, and its approving authority, route it through the program's approval chain, and maintain it in the CMP as the authoritative statement of what may cross.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the approved-baseline dimension of the outcome's CM-7(3) (partial) mapping, which DoDI 8551.01 requires of every DoD system. Document it in the CMP. It governs what devices may expose across a boundary, while the CM-2 baseline governs how they are configured. It is event-driven as registrations change.

#### NE-2.12.3: Boundary Enforcement Validation Against PPSM

**Description:** Compare the rules actually deployed on the program's firewalls, gateways, and service-edge policies against the approved PPS baseline on a continuous automated cycle, and alert on any port, protocol, or service found reachable at a boundary that the matrix does not authorize.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(22) (partial) mapping. It is tagged Automate because it compares what is actually reachable against the registered entries across every boundary device. Unlike Firewall/Routing Configuration Drift Detection and Alerting, it catches an unregistered service even on a correctly configured device.

#### NE-2.12.4: PPSM Periodic Review and Recertification

**Description:** Revalidate every PPSM entry on the mandated cycle with its owning system or mission stakeholder, confirming the port, protocol, or service remains required, still satisfies its CAL category's mitigation, and still carries current approval, and remove the entries no longer justified.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the oversight dimension of the outcome's CM-7(3) (partial) mapping by retiring entries that no longer reflect the mission, as DoDI 8551.01 requires. It is not a CM-7(1) claim. It needs a stakeholder to confirm each entry, so it is not tagged Automate. Periodic (Annual) is a baseline the AO may shorten for higher-risk boundaries.

### NE-2.13: Authorized Cloud Access Point Integration

**Description:** A cloud enclave at IL5 or IL6 may be reached from the networks around it only through the access point its authorization framework designates for its impact level, and an enclave that also accepts traffic by any other path has a boundary its AO never approved. Route every flow between the enclave and external networks through that designated access point, stand up the mission owner's own boundary security stack between the access point and the workloads, keep administration of the enclave on a separate management path, and register the enclave with the access point's operator before it accepts any traffic. For DoD cloud-hosted systems, the reference architecture is the Secure Cloud Computing Architecture (SCCA), reached at IL5 through a boundary cloud access point. IL6 and intelligence community enclaves instead reach their own classified networks, such as SIPRNet and JWICS, through the gateways those networks designate.

**NIST Control Mapping:**

- **SC-7(4) (partial):** the designated access point is the enclave's only external interface, with its traffic flow policy and documented exceptions. Private Connectivity holds a disjoint slice.
- **SC-7(8) (partial):** the mission owner's boundary stack routes enclave traffic through authenticated proxies at the access point's inner edge. Network Firewall holds the slice for the program's own perimeter.
- **AC-17(3) (partial):** remote administration reaches the enclave through a dedicated management access control point. Secure Remote Access holds the other remote access paths.
- **SC-2 (partial):** Segregated Management Path keeps administration off the mission traffic path. Privileged Access Workstations and Administrative Tiering holds the device and tier slice.
- **Declined:** SC-7(5) and SC-7(21) stay with the segmentation outcomes. Provider and access point operator controls are inherited and verified by Inherited Control Validation.

**Deployment Type:**

- **Cloud, Hybrid:** the access point is the external boundary of a cloud-hosted enclave.
- **On-Premises, Air-Gapped/Isolated, Cyber-Physical System (OT/ICS):** excluded, since those boundaries belong to Network Firewall, do not exist, or run through the zone and conduit model.

**Affected Components:**

- **Network Firewall, Load Balancer/Reverse Proxy/API Gateway, Web Application Firewall, Intrusion Detection/Prevention System (IDPS):** the boundary stack between the access point and the workloads.
- **Private Connectivity/Dedicated Circuit:** the only connection external traffic may take between the enclave and the access point.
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

**Supplemental Guidance:** This activity carries the outcome's SC-7(4) (partial) mapping. In cloud, a direct internet path is usually a convenience configuration, such as a public address on one resource. Check for it in the Device and Infrastructure configuration baselines and in the Security Impact Analysis (SIA) of any routing change.

#### NE-2.13.2: Mission-Owner Boundary Security Stack

**Description:** Deploy the mission owner's boundary security stack between the access point and the workloads, covering traffic inspection, application-layer filtering, proxying of outbound traffic, and intrusion detection, and feed its telemetry to the program's monitoring and to its designated cyber defense service provider.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(8) (partial) mapping. It places the firewall, WAF, and intrusion detection functions defined elsewhere at the access point's inner edge rather than redefining them. Send its telemetry to both the program's detection and the provider from Cyber Defense Service Provider Alignment.

#### NE-2.13.3: Segregated Management Path

**Description:** Administer the enclave only through a dedicated management path that is logically separate from the mission traffic path and reached through a managed access control point, and refuse administrative access arriving by any other route.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(3) (partial) and SC-2 (partial) mappings. Keeping management off the mission path means a compromised workload does not expose the enclave's administrative console. Privileged Credential Vaulting and Session Brokering still brokers and records the privileged sessions.

#### NE-2.13.4: Access Point Registration and Connection Approval

**Description:** Register the enclave with the designated access point's operator, obtain the connection approval its authorization framework requires before the enclave accepts traffic, and keep the registration current as the enclave's addressing, services, and impact level change.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The access point operator enforces connection approval, and the lead time belongs on the schedule before the enclave is built. When the enclave's exposure changes, update the registration and the Ports, Protocols, and Services Matrix (PPSM) together, as flagged by the Security Impact Analysis (SIA).

## NE-3: Network Visibility

Network Visibility supplies the telemetry and detection layer that watches what the rest of the Network and Environment focus area permits, rather than deciding what crosses a boundary in the first place. It spans the central platform that collects and analyzes network telemetry across the estate and the posture view built on it. It also covers intrusion detection and prevention tuned to the traffic that Network Boundary Security's firewalls already inspect, as well as visibility and protection across the trusted, private, and threat-protected DNS tiers. Additionally, it includes native email messaging for programs that operate it in-boundary rather than inheriting it from enterprise IT, an outside-in view of the program's internet-facing exposure that no internal sensor can produce, and passive anomaly detection for the OT and legacy segments a network tap can observe but never touch. Essentially, where Network Management and Segmentation governs the topology and Network Boundary Security governs the perimeter, this capability is the sensing layer that feeds the Operate pillar's detection and response work with what is actually happening on the wire.

### NE-3.1: Network Telemetry and Security Posture Visualization

**Description:** Network Telemetry and Security Posture Visualization is the collection backbone this capability's other sensors report into, and the single view the resulting picture is read from. As a result, flow logs, device logs, and traffic metadata are gathered and analyzed centrally instead of sitting in per-device consoles, and segmentation coverage, firewall rule health, and denial-of-service and web application firewall alert status are presented together. Stand up the central telemetry and analytics platform across the network estate, and build the posture dashboard that renders what it and the focus area's enforcement outcomes report. What is owned here is the monitoring capability and the view over it, not the detection analytics and response the Operate pillar performs on top of them.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed at the base for Centralized Network Telemetry and Analytics Platform, which establishes central network monitoring rather than a specific detection function. Other monitoring surfaces, such as Endpoint Detection, hold other slices, and the IDPS outcome holds SI-4(1). The dashboard presents posture other outcomes produce, so it adds no citation.
- **Declined:** AU-12 is not claimed, since the Operate pillar's Network Security Logging claims the records this platform carries.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the platform and posture view each have cloud and physical equivalents.
- **Cyber-Physical System (OT/ICS):** excluded, since OT segments are observed through OT/Legacy Passive Monitoring.

**Affected Components:**

- **Network Telemetry/Monitoring Platform:** the central platform for flow logs, device logs, and traffic metadata, plus the posture dashboard built on it.

**Security Impact:** Moderate, since the Detection focus area's central log collection still receives network telemetry, and this outcome's added value is network-specific analysis and a unified posture view.

#### NE-3.1.1: Centralized Network Telemetry and Analytics Platform

**Description:** Deploy the platform that centrally collects and analyzes network telemetry, namely flow logs, device logs, and traffic metadata, across the network estate as the program's network-monitoring capability.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is where the outcome's SI-4 (partial) mapping lands, cited at the base because it establishes the monitoring capability itself. The Operate pillar's SIEM and Detection focus area perform the analytics and response on top of it.

#### NE-3.1.2: Network Security Posture Dashboard

**Description:** Build and maintain a dashboard that surfaces the program's network security posture, including segmentation coverage, firewall rule health, and DDoS/WAF alert status, as a single view for the PMO ISSE and network owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Visualize because it presents posture from drift detection, segmentation, DDoS Protection, and Web Application Firewall rather than producing it, so it claims none of their controls. Effort is Moderate because those inputs arrive on different schemas from cloud and on-premises sources and must be normalized. It is Level 2.

### NE-3.2: IDPS

**Description:** IDPS holds traffic against intrusion signatures rather than judging it only by address, port, URL, and category. In cloud it arrives as the advanced threat protection tier of the firewall the boundary capability already placed at the hub, and in the program's own facilities as sensors positioned at the perimeters and interior segment boundaries it operates itself. Activate that licensed tier on the firewalls already deployed, deploy sensors where no such tier exists, select the signature rule sets the program's exposure actually warrants, decide for each rule set whether a match is alerted or dropped, and tune the signatures against observed traffic so operators can trust what the engine reports. Where the platform offers it, this is a capability tier riding the firewall Network Firewall stood up rather than a separate appliance inserted into the path, though where it does not, the sensor is that appliance.

**NIST Control Mapping:**

- **SI-4(1) (partial):** Cloud-Native Firewall Advanced Threat Protection Deployment connects each hub firewall's detection engine into the central telemetry platform, giving one correlated view. IDPS Signature Rules Selection and Signature Fine-Tuning configure its content. No other outcome claims SI-4(1), and Unpatchable/Legacy Asset Compensating Controls inherits this apparatus for virtual patching.
- **SI-4(4) (partial):** IDPS Signature Rules Selection sets the criteria for unusual or unauthorized IT traffic, and the two sensor deployments monitor inbound and outbound traffic against them. Industrial Protocol Filtering (DPI) holds the OT slice.
- **SI-4(7) (partial):** claimed for IDPS Mode Configuration, since deny mode drops a malicious session and reports it automatically. Endpoint Detection holds the disjoint host-process slice.
- **Declined:** SI-4(13) belongs to OT/Legacy Passive Monitoring's baseline profiling. No SC-7 claim is made, since the tier rides the existing hub firewall at the SC-7(3) access point. SI-3 stays with the Device and Infrastructure focus area's host anti-malware.

**Deployment Type:**

- **Cloud, Hybrid:** the threat protection tier rides the provider's hub firewall, while the rule, mode, and tuning activities apply to any engine.
- **On-Premises:** included for On-Premises IDPS Sensor Deployment, which carries the same SI-4(1) (partial) claim where no provider tier exists.
- **Air-Gapped/Isolated:** covers disconnected cloud regions and real enclaves, where signatures update through the program's offline path.
- **Cyber-Physical System (OT/ICS):** excluded, since Industrial Protocol Filtering (DPI) and OT/Legacy Passive Monitoring cover OT, where active inspection could harm equipment.

**Affected Components:**

- **Intrusion Detection/Prevention System (IDPS):** the detection engine, its signatures, its alert or drop disposition, and the on-premises sensors.
- **Network Firewall:** the hub firewall whose threat protection tier is activated, a value carried by that one activity alone.

**Security Impact:** Moderate, because the network firewall, WAF, and host-based endpoint protection each still stop or detect much of what a signature match would catch.

#### NE-3.2.1: Cloud-Native Firewall Advanced Threat Protection Deployment

**Description:** License and activate the cloud-native firewall's advanced threat protection tier on each hub firewall so the existing boundary gains a signature-based intrusion detection and prevention engine, and connect its detections into the program's central network telemetry platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the IT monitoring dimension of the outcome's SI-4(4) (partial) mapping and the mechanism dimension of its SI-4(1) (partial) mapping by linking each firewall's detection engine into one correlated view. The tier is a licensed add-on, so cost is recurring license and throughput charges. Review throughput before enabling deep inspection on an existing boundary.

#### NE-3.2.2: On-Premises IDPS Sensor Deployment

**Description:** Deploy intrusion detection and prevention sensors at the program's own perimeters and at the interior segment boundaries whose traffic warrants inspection, position each one inline or on a tap according to whether the boundary can tolerate an inline failure, and connect every sensor's detections into the program's central network telemetry platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(4) (partial) and SI-4(1) (partial) mappings in the on-premises and disconnected estate, where independent sensors must be connected into one system-wide capability. Decide inline or tap per boundary, since an inline sensor's failure on mission traffic becomes an outage. Size coverage against the segmentation model, because interior boundaries are where lateral movement shows.

#### NE-3.2.3: IDPS Signature Rules Selection

**Description:** Select the signature rule sets the engine evaluates traffic against, scoping them to the operating systems, application protocols, and threat classes the program actually exposes, and record the enabled set as the detection content the boundary is held to.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the criteria dimension of the outcome's SI-4(4) (partial) mapping and the configuration dimension of its SI-4(1) (partial) mapping. Scope rule sets to the deployed technology stack, since signatures for platforms the program does not run only add noise. It is event-driven as exposure and vendor content change.

#### NE-3.2.4: IDPS Mode Configuration

**Description:** Decide per rule set whether a signature match is alerted or dropped, promoting rule sets into deny mode once their alert behavior is understood, so that in steady state a matching session is blocked and reported rather than only recorded.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(7) (partial) mapping, turning a signature match into an automated session drop. It is tagged Automate because the engine decides at line rate. Keep noisy rule sets in alert until Signature Fine-Tuning settles them, and record the promotion path and any alert-only rule sets in the CMP.

#### NE-3.2.5: Signature Fine-Tuning

**Description:** Work through the engine's alert output on a recurring cycle, suppressing or narrowing the signatures that fire on known-good application behavior without surrendering coverage of the underlying threat class, and record each tuning decision in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the keep-it-accurate dimension of the outcome's SI-4(1) (partial) mapping. Scope suppressions to the specific source, destination, or application rather than the signature globally, so tuning does not turn coverage off. It is Level 2 and not tagged Automate, since tuning is engineering judgment.

### NE-3.3: Trusted DNS Service

**Description:** Trusted DNS Service puts the program's general-purpose name resolution on a managed resolver whose policy the program owns, rather than leaving each host to consult whatever recursive server its network happens to offer. Choose and stand up that service, author the rules deciding which domains it will answer for, host and sign the domains the program is authoritative for, and set the deployment standard covering signature validation and encrypted resolver transport. This is the outward-facing resolution tier of the capability, paired with the internal-name resolution its Private DNS Service sibling provides.

**NIST Control Mapping:**

- **SC-20 (full):** claimed for Managed DNS Hosted Domains, which returns signed authoritative data and publishes delegation-signer records for the chain of trust. The base is cited because SC-20(2) covers internal queries, which Private DNS Service holds.
- **SC-21 (full):** Secure DNS Deployment Guidelines has the resolver verify origin and integrity on responses. SC-21(1) was withdrawn into the base.
- **SC-22 (partial):** claimed for Managed DNS Service Selection, which provisions resolution redundantly and separates authoritative from recursive roles. SC-22 has no enhancements, and Custom DNS for Restricted Resolution holds the enclave slice.
- **Declined:** Managed DNS Firewall Rules opens no control, since DNS Advanced Protection owns malicious-domain blocking and Network Firewall holds SC-7(8). SI-4 is left to DNS Advanced Protection, the IDPS SI-4(1) view, and the Operate pillar. SC-8 is the Data focus area's, and Insecure Services and Protocols finds remaining cleartext resolution.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** every activity applies wherever resolution can reach the public hierarchy and a managed service.
- **Air-Gapped/Isolated:** excluded, since isolated enclaves use Private DNS Service's Custom DNS for Restricted Resolution.
- **Cyber-Physical System (OT/ICS):** excluded, since OT segments resolve locally inside their zones.

**Affected Components:**

- **DNS Infrastructure:** the managed resolvers, the signed and delegated authoritative zones, and the DNS firewall rule set.
- **Compute, Device/Workstation, Application/API:** the servers, devices, and services pointed at the approved resolver and held to the deployment standard.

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

**Supplemental Guidance:** This activity carries the outcome's SC-22 (partial) mapping. Redundant provisioning removes the single point of failure, and internal-only records stay in Private DNS Service's private zones rather than public ones. Document the architecture in the CMP. It is event-driven as the DNS footprint changes.

#### NE-3.3.2: Managed DNS Firewall Rules

**Description:** Author the DNS firewall rule set that decides which focus areas the resolver will answer for, permitting the destinations the mission requires, denying the domain categories and named destinations program policy prohibits, and logging every allow and deny decision for review.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since DNS Advanced Protection owns malicious-domain blocking and Network Firewall holds SC-7(8). SC-7(5) is not reopened because a resolver works from policy lists rather than deny-by-default. It is standing enforcement, so it is not tagged Automate.

#### NE-3.3.3: Managed DNS Hosted Domains

**Description:** Host the domains the program owns as authoritative zones on the managed service, sign each zone so its responses carry data origin authentication and integrity verification artifacts, and publish the delegation-signer records that let a resolver verify the chain of trust from the parent domain into any child zone.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-20 (full) mapping by signing hosted zones and publishing delegation-signer records. The Key Management Plan (KMP) governs zone-signing keys. It is event-driven as zones and delegations change.

#### NE-3.3.4: Secure DNS Deployment Guidelines

**Description:** Enable signature validation on the program's recursive resolvers so every response accepted from an authoritative source is origin-authenticated and integrity-verified, require encrypted resolver transport on the paths that support it, prohibit hosts from bypassing the approved resolver, and record the resulting secure-DNS deployment standard in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-21 (full) mapping through resolver validation of authoritative responses. Encrypted transport is the Data focus area's, not an SC-8 claim here. The bypass prohibition keeps hosts from sidestepping the SC-20 and SC-22 posture through an unapproved resolver.

### NE-3.4: Private DNS Service

**Description:** Private DNS Service answers the names that exist only inside the program's own networks, so an internal hostname or a platform service fronted by a private endpoint resolves to a private address and never to a public one. Stand up the private zones holding those records and link them to the networks allowed to resolve them, and integrate the private-endpoint zones so a service reached through Private Connectivity resolves to its endpoint rather than to the provider's public address. Additionally, build the custom resolver configuration that isolated enclaves depend on where no public or cloud-managed resolver can be reached. Where Trusted DNS Service faces outward, this outcome holds the inward-facing half of the same role separation.

**NIST Control Mapping:**

- **SC-20(2) (partial):** this outcome is the program's internal authoritative source, through private resolution zones and private-endpoint zones. It is partial because managed private zones often cannot be signed, so integrity rests on being resolvable only inside the program's networks. Record any residual gap through the existing risk-acceptance workflow.
- **SC-22 (partial):** claimed for Custom DNS for Restricted Resolution, which builds redundancy from local resolvers in an enclave with no upstream. Managed DNS Service Selection holds the disjoint connected-estate slice.
- **Declined:** the SC-20 base stays with Trusted DNS Service for external queries. Private Connectivity's SC-7(4) claim is inherited, not reopened, since resolution only steers clients to its interface. SI-4 belongs to DNS Advanced Protection and IDPS.

**Deployment Type:**

- **Cloud, Hybrid:** managed private zones and private-endpoint zones exist only where a cloud platform supplies them.
- **On-Premises, Air-Gapped/Isolated:** carried by Custom DNS for Restricted Resolution alone, since the managed-private activities have no equivalent there.
- **Cyber-Physical System (OT/ICS):** excluded, since OT segments use the local static resolution their device baselines set.

**Affected Components:**

- **DNS Infrastructure:** the private zones, their network links, and an enclave's redundant local resolvers.
- **Compute, Storage/Database, Application/API:** the internal hosts, private-endpoint data services, and applications whose names resolve to private addresses.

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

**Supplemental Guidance:** This activity carries the internal-zone dimension of the outcome's SC-20(2) (partial) mapping, scoping each zone to the networks entitled to it. Its applicability is narrower than the outcome's Deployment Type, since managed private zones are cloud and hybrid constructs. It is event-driven as namespaces and networks are onboarded.

#### NE-3.4.2: Managed Private DNS for Private Endpoints

**Description:** Wire each private endpoint into its provider-specific private DNS zone and bind that zone to the resolving networks, so a platform service fronted by a private endpoint resolves to the endpoint's private address rather than to the service's public one.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the private-endpoint dimension of the outcome's SC-20(2) (partial) mapping and completes Private Connectivity's SC-7(4) claim without reopening it, since resolution is what sends clients to the endpoint. Private Network Endpoint Monitoring watches the posture set here. Its applicability is narrower than the outcome's Deployment Type, limited to cloud and hybrid.

#### NE-3.4.3: Custom DNS for Restricted Resolution

**Description:** Build the custom resolver configuration for enclaves that can reach no public or cloud-managed resolver, standing up redundant local resolvers with internal root hints and conditional forwarders, denying any upstream path off the enclave, and documenting the resulting resolution architecture in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-22 (partial) mapping for an enclave with no reachable upstream. Redundant local resolvers give fault tolerance, and internal root hints make the internal role the only one. Document the architecture in the CMP. It is event-driven as the enclave namespace changes.

### NE-3.5: DNS Advanced Protection

**Description:** DNS Advanced Protection treats resolution as a security decision rather than a lookup, refusing to answer for domains a threat-intelligence feed already knows to be hostile and reading the query stream itself as evidence of compromise. Subscribe the program's resolvers to a managed threat-protection feed that blocks known-malicious, newly-registered, and algorithmically-generated domains, and analyze query telemetry for the tunneling, beaconing, and exfiltration patterns that abuse DNS as a covert channel. Additionally, reconcile the program's own records against the resources they point at so a stale entry cannot be reclaimed by someone else. This is the threat-detection tier riding on the resolution infrastructure Trusted DNS Service and Private DNS Service stood up, and it is the layer both of those outcomes deferred their SI-4-family scope to.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed at the base for the resolution layer. Managed DNS Threat Protection matches queries against attack indicators, and Dangling DNS Records Detection watches the program's zones for decommissioning residue. No enhancement describes resolver-level refusal, and no other SI-4 claimant observes name resolution.
- **SI-4(18) (partial):** claimed for Malicious DNS Activity Monitoring, since a resolver watching for tunneling and data in query names is interior analysis of a covert exfiltration channel. Data Loss Prevention (DLP) and Monitoring holds the disjoint egress-content slice.
- **Declined:** Both sibling DNS outcomes decline SI-4 so this one can claim it. SC-7(10) is not reopened, since DNS tunnels never form the TLS session it inspects. SC-20, SC-21, SC-22, and SC-20(2) stay with the sibling DNS outcomes. SI-4(7) does not fit preventive list-based blocking and is held elsewhere. SI-4(24) belongs to Endpoint Detection, and SI-4(1) to IDPS. CM-8 stays with Resource Decommissioning Governance, which Dangling DNS Records Detection feeds.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** every activity applies wherever resolvers have an upstream path and records point at live resources.
- **Air-Gapped/Isolated:** excluded, since an enclave's resolvers have no upstream for a feed to block or a covert channel to reach.
- **Cyber-Physical System (OT/ICS):** excluded, since OT segments resolve locally inside their zones.

**Affected Components:**

- **DNS Infrastructure:** the resolvers carrying the threat feed, their query telemetry, and the zones reconciled against live resources.
- **Compute, Device/Workstation, Application/API:** the servers, devices, and services whose queries are filtered and to which detections are attributed.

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

**Supplemental Guidance:** This activity carries the mechanism dimension of the outcome's SI-4 (partial) mapping by putting a detection decision in front of every query. It is tagged Automate because the feed updates continuously without manual curation. Sinkhole blocked queries so the host, domain, and time are preserved for investigation. Record the exception path for newly registered domains, and every exception granted, in the CMP.

#### NE-3.5.2: Malicious DNS Activity Monitoring

**Description:** Analyze the resolvers' query telemetry for the behavioral signatures of DNS abuse, such as high-entropy or oversized labels, unusual record types, excessive subdomain cardinality beneath a single parent, and fixed-interval query rhythms, and raise an alert into the program's central network telemetry platform on each detection of tunneling, beaconing, or exfiltration.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(18) (partial) mapping, treating the resolver as the interior point and DNS tunneling as the covert channel. It is tagged Automate because query analysis at volume needs tools. Detections go to the Centralized Network Telemetry and Analytics Platform for Operate pillar triage. Suppress noisy detections for content delivery or telemetry services to the specific parent domain only.

#### NE-3.5.3: Dangling DNS Records Detection

**Description:** Reconcile every record in the program's authoritative and private zones against the resource it resolves to on a continuous cycle, and flag each alias, CNAME, or address record whose target has been deprovisioned or released so the record is retired before someone else can claim that target and answer for the program's name.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the attack-surface dimension of the outcome's SI-4 (partial) mapping and opens no inventory control. Route findings to Resource Decommissioning Governance under its CM-8 (partial) claim. A record pointing at a released resource lets whoever claims that name serve content or obtain a certificate under the program's subdomain. It is tagged Automate and sits at Level 2.

### NE-3.6: Native Email Messaging Service

**Description:** Native Email Messaging Service covers the case where a program operates its own mail transfer agent and mailbox store in-boundary rather than consuming email as an enterprise-inherited service. The most common example is a distributed team collaborating through a single accreditation boundary with no dependency on external DoD365 or service-branch NIPR/SIPR mail. Deploy and harden the mail platform, enforce transport encryption and internal sender authentication, and filter the spam, phishing, and attachment-borne threats that fall to the program itself to catch once it is the one operating the mail service. This outcome does not apply where email remains enterprise-inherited, the ordinary case the framework otherwise assumes.

**NIST Control Mapping:**

- **SI-8 (partial):** claimed across Internal Sender Authentication (DKIM/SPF/DMARC) and Anti-Spam and Anti-Phishing Filtering, the sender-trust and content halves of spam protection. The base is cited because neither SI-8(1) nor SI-8(2) describes sender authentication. No other outcome claims SI-8.
- **SI-8(2) (full):** claimed for Anti-Spam and Anti-Phishing Filtering, whose engine updates its reputation and classification models automatically, which is the whole enhancement.
- **SI-3 (partial):** claimed for Attachment and Content Malware Scanning, which scans attachments at the mail transfer point before delivery. Malicious Code Protection holds the disjoint on-device slice.
- **Declined:** Email Platform Selection and Deployment opens no claim, and its SMTP authentication inherits Single Sign on (SSO). Mail Transport Encryption is not claimed under SC-8, which TLS Encryption Enforcement holds. No SC-7 or AC-4 claim is made, since the service stays within one accreditation boundary.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** all five activities apply wherever the program runs its own mail platform, including a disconnected enclave.
- **Cyber-Physical System (OT/ICS):** excluded, since this is a messaging service and OT engineers use it as ordinary IT users.

**Affected Components:**

- **Self-Hosted Third-Party Application (COTS):** the mail transfer agent and mailbox store, the closest fit since no messaging-service sub-value exists.
- **Virtual Desktop Infrastructure (VDI):** the client tier through which the distributed team reaches the service.

**Security Impact:** Moderate, because host-based Malicious Code Protection still catches attachment-borne malware on execution, the Data focus area's DLP still watches the egress path, and Identity's authentication controls still bound the blast radius of a phished credential. The gap this outcome closes is real once a program takes on running its own mail service, but it is not the sole layer standing between a phishing email and compromise.

#### NE-3.6.1: Email Platform Selection and Deployment

**Description:** Select and deploy the mail transfer agent and mailbox store, size the deployment for the distributed team's expected volume and redundancy needs, and tie SMTP authentication to the program's identity platform rather than a separate mailbox credential store.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity opens no independent NIST Control Mapping citation, since its authentication inherits Identity's Single Sign on (SSO). It is Level 1 as the floor the other activities build on. It is event-driven as the team's footprint changes.

#### NE-3.6.2: Mail Transport Encryption

**Description:** Enforce TLS between every mail transfer agent hop and on client submission connections, and prohibit fallback to an unencrypted transport.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is not claimed under SC-8, since the Data focus area's TLS Encryption Enforcement holds that control and this activity applies its standard to mail transport. It is Level 1 because unencrypted transport exposes message content and credentials.

#### NE-3.6.3: Internal Sender Authentication (DKIM/SPF/DMARC)

**Description:** Sign outbound mail with DKIM, publish an SPF record for the internal mail domain, and set a DMARC policy that quarantines or rejects mail failing both checks, tightening the policy from monitor to enforcement once sender coverage is verified.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries one of the outcome's two SI-8 (partial) slices, letting the filter trust or distrust a message's claimed origin. SI-8 is cited at the base because neither enhancement describes sender authentication, and SI-8(2) belongs to the filtering activity. Tighten DMARC from monitor to quarantine to reject as aggregate reports verify coverage, and record the timeline in the CMP.

#### NE-3.6.4: Anti-Spam and Anti-Phishing Filtering

**Description:** Deploy content- and reputation-based spam and phishing filtering on inbound mail, and quarantine or reject messages that match, so a user is not left to judge a malicious message's legitimacy unaided.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's other SI-8 (partial) slice and its SI-8(2) (full) mapping, since its models update automatically. It is tagged Automate for that reason. Feed blocked and quarantined messages to the Manage pillar's Security Awareness and Training Program as real phishing samples.

#### NE-3.6.5: Attachment and Content Malware Scanning

**Description:** Scan every inbound and outbound attachment for known and novel malicious code before the message is delivered or relayed, and quarantine any message whose attachment fails the scan.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-3 (partial) mapping by scanning attachments at the mail transfer point before delivery. Malicious Code Protection holds the on-device slice. It is an ongoing inspection service, so it is not tagged Automate.

### NE-3.7: External Attack Surface Management

**Description:** External Attack Surface Management looks at the program from the outside, enumerating what an attacker starting with nothing but a domain name and an address range can already see, which is routinely more than the internal inventory records. Discover the internet-facing assets and exposed services attributable to the program, find the shadow IT and unsanctioned cloud resources standing outside its provisioning process, watch the external sources where the program's credentials and secrets surface after a leak, and drive every finding to an owner and a corrective action. This is the only outcome in the capability that observes the program from a position it does not control, which is what lets it reach the exposures the inward-facing telemetry of its siblings is structurally unable to see.

**NIST Control Mapping:**

- **RA-5(4) (full):** the two discovery activities determine what is discoverable from outside, and Exposure Finding Remediation Tracking drives the corrective actions. No other outcome claims it. The RA-5 base is held for inside-out scanning of known assets, while this outcome finds what those scans never targeted.
- **AU-13 (partial), AU-13(1) (partial):** claimed for Leaked Credential and Exposed Secret Monitoring, which watches external public sites with automated mechanisms. It is the external counterpart Secrets and Credentials Detection anticipated. Both are partial because credentials are only one class of disclosed information.
- **Declined:** CM-8(3) and CM-8 are not claimed, since unrecorded assets feed Asset Management's discovery process and resources that should be retired go to Resource Decommissioning Governance.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** an outside-in view reaches whatever the program exposes from any environment.
- **Air-Gapped/Isolated:** excluded, since an isolated enclave has no external surface or external leak sources.
- **Cyber-Physical System (OT/ICS):** excluded, since OT reaches outside only through the boundaries already in scope here.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the internet-facing hosts, storage, and services an uncredentialed observer can enumerate, including shadow resources.
- **Network Infrastructure:** the focus areas, address ranges, and edge devices attributed to the program and reconciled against the inventory.
- **Identity Platform:** the accounts and credentials monitored in breach, paste, and public repository sources.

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

**Supplemental Guidance:** This activity carries the discoverable-information half of the outcome's RA-5(4) (full) mapping. Attribution is the hard part, since any asset under a program domain, certificate, or address block belongs to the program whether recorded or not. Feed unrecorded components to Asset Inventory and Discovery, and retired-but-reachable ones to Resource Decommissioning Governance. It is tagged Automate and sits at Level 2.

#### NE-3.7.2: Shadow IT and Unsanctioned Cloud Resource Discovery

**Description:** Identify the cloud subscriptions, tenants, storage buckets, and internet-facing services that were stood up outside the program's approved provisioning path, and bring each either under the program's inventory and governance or into decommissioning.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the discoverable-information half of the outcome's RA-5(4) (full) mapping for infrastructure. SaaS Application Discovery and Security Posture Management (CASB) finds applications from identity telemetry, while this finds compute and storage no provisioning workflow touched. Route governed resources through Secure Resource Provisioning and unneeded ones to Secure Decommissioning Procedures. It is tagged Automate and sits at Level 2.

#### NE-3.7.3: Leaked Credential and Exposed Secret Monitoring

**Description:** Monitor the external sources where organizational credentials and secrets surface after a leak, such as paste sites, breach and combolist dumps, public code repositories, and criminal marketplaces, for material attributable to the program, and drive every confirmed exposure into immediate revocation and rotation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-13 (partial) and AU-13(1) (partial) mappings. It is the external counterpart to Secrets Exposure Monitoring, which watches internal surfaces. Remediation runs through the Identity focus area's account controls and Secrets and Credentials Protection, so no IA-5 claim is opened. Recurring cost is Moderate because this is usually a subscription service.

#### NE-3.7.4: Exposure Finding Remediation Tracking

**Description:** Track every exposure this outcome surfaces from discovery through closure by assigning it an owner, a corrective action, and a due date drawn from the remediation service levels the VPMP sets, and escalate the findings that pass it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the corrective-action half of the outcome's RA-5(4) (full) mapping. Measure against the timeframes in the Vulnerability and Patch Management Plan (VPMP), and disposition exposures that miss them through Exception and Risk Acceptance Workflow under its RA-7 (partial) claim. It is Process and not tagged Automate.

### NE-3.8: OT/Legacy Passive Monitoring

**Description:** OT/Legacy Passive Monitoring turns the repetitiveness of industrial traffic into a detection, since a process network's conversations are fixed, periodic, and few, which makes a profile of normal achievable there in a way it never is on an IT network. Profile each OT and legacy segment from the taps already listening to it, and tune the platform's rules and models so deviation from that profile, which is meaningful on its own, registers as an anomaly. Alert a human operator when one occurs without ever acting on the traffic or the device, and re-profile after an authorized change so the new normal becomes the baseline. This is the sensing arm the capability reserves for the one asset class that can be observed but never touched, feeding the zone-conduit flow observation IT/OT Zone and Conduit Segmentation defers here.

**NIST Control Mapping:**

- **SI-4(13) (partial):** Passive Network Baseline Profiling develops traffic profiles, Anomaly Detection Rule/Model Tuning uses them to tune monitoring, and Baseline Re-Profiling After Authorized Change keeps them current. GNSS/PNT Spoofing and Jamming Detection holds the PNT slice.
- **SI-4(5) (partial):** claimed for Anomaly Alerting and Operator Notification, which alerts personnel without an automated response. SI-4(7) would require terminating the event, which could itself cause a safety consequence on a live process. Endpoint Detection's EDR Passive/Audit Mode and others hold slices for other system classes.
- **Declined:** SI-4(7) is held elsewhere and would act on a live process. The SI-4 base is not reopened, the same discipline Network Firewall applies to SC-7. SI-4(11) covers outbound traffic at external interfaces rather than interior OT conversations. SI-4(4) stays with Industrial Protocol Filtering (DPI) and IDPS, which enforce inline. CM-6 stays with OT Baseline Configuration Drift Detection, and CM-8 and CM-8(3) with OT/Legacy Passive Protocol-Aware Discovery. AU-6 does not fit an alert raised at detection. This outcome feeds Zone-to-Zone Data Flow Monitoring.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all four activities apply wherever an OT or legacy segment exists.
- **Cloud, Hybrid:** excluded, since no activity has a cloud-hosted equivalent.

**Affected Components:**

- **OT/ICS Device:** the industrial equipment whose conversations are profiled and never queried, probed, or commanded.
- **OT/ICS Passive Network Monitoring:** the taps and sensors reused from OT/Legacy Passive Protocol-Aware Discovery.
- **Device/Workstation:** the control-room and security operations consoles that receive alerts for human disposition.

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

**Supplemental Guidance:** This activity carries the analyze-and-develop dimensions of the outcome's SI-4(13) (partial) mapping. Span a full operational cycle, including shift changes and scheduled maintenance, or a legitimate quarterly pattern will alert every time it recurs. Reuse the existing taps and stay strictly read-only, since active scanning can crash this equipment. It is tagged Automate.

#### NE-3.8.2: Anomaly Detection Rule/Model Tuning

**Description:** Tune the passive monitoring platform's detection rules and statistical models against the developed profile so that departure from the learned normal is what registers as an anomaly, and record each tuning decision and its sensitivity setting in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the third part of the outcome's SI-4(13) (partial) mapping, using the profiles to tune monitoring. It sits at Level 2 because the control is outside the Moderate baseline, but an untuned profile detects nothing, so a program relying on this detection should tune it. Set sensitivity with control engineers, since operators ignore a console that cries wolf.

#### NE-3.8.3: Anomaly Alerting and Operator Notification

**Description:** Alert the control-room operators and the security operations team whenever observed traffic departs from the profiled baseline, carrying the deviating conversation and its process context in the alert, and take no automated action against the traffic, the device, or the process.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(5) (partial) mapping, which ends at notification. No session is dropped, no port shut, and no device isolated. Route alerts to control-room operators as well as security operations, since only they can tell an intrusion from an unrecorded process adjustment. It is tagged Automate for alert generation only.

#### NE-3.8.4: Baseline Re-Profiling After Authorized Change

**Description:** Re-develop the affected segment's profile after each authorized change to the process, control logic, or device population, triggered by the approved change record itself, so that the new normal becomes the baseline instead of a standing source of false anomalies.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the re-development dimension of the outcome's SI-4(13) (partial) mapping. Trigger re-profiling only from an approved CMP change record, never from alert noise, or the profile may absorb an intrusion into normal. It is event-driven and Level 2.

### NE-3.9: GNSS/PNT Spoofing and Jamming Detection

**Description:** GNSS/PNT Spoofing and Jamming Detection is this capability's passive detection layer for the Global Navigation Satellite System (GNSS) signal that a program's aerial, space, or other Positioning, Navigation, and Timing (PNT)-dependent platform relies on. It extends the profile-normal-alert-on-deviation posture that Executive Order 13905's national PNT resilience policy calls for to the receiver's own reported output rather than to the RF signal chain. Profile each platform's normal GNSS receiver-reported signal and solution-quality characteristics, cross-check the GNSS-derived position and time against an independent onboard reference where the platform carries one, and alert the operator and any integrated platform contingency system the moment either check departs from the profiled baseline, without ever commanding the receiver, the antenna, or the navigation system directly. What is owned here is detection and notification, while the receiver hardware, anti-spoofing antenna design, and the platform's own fallback-navigation logic remain systems security engineering and mission engineering the SABER does not perform.

**NIST Control Mapping:**

- **SI-4(13) (partial):** PNT Signal Profiling and Spoofing/Jamming Indicator Detection profiles receiver-reported metrics such as satellite geometry, carrier-to-noise ratio, and gain control. Cross-Source PNT Consistency Validation profiles divergence from an independent inertial reference. OT/Legacy Passive Monitoring holds the separate OT traffic slice.
- **SI-4(5) (partial):** claimed for Spoofing/Jamming Alerting and Operator Notification, which alerts personnel without a response obligation. Endpoint Detection's EDR Passive/Audit Mode and others hold slices for other system classes.
- **Declined:** SI-4(7) is not claimed, since an automated receiver reset or source switchover in flight could cause the harm monitoring exists to prevent. SC-5 does not fit external RF jamming, which SI-4(5) already captures. SA-8 belongs to the platform's design-time engineering. SC-45, SC-45(1), and SC-45(2) stay with Time Synchronization, which trusts its source rather than testing it. CP-12 belongs to whatever outcome builds a PNT-loss safe mode. Anti-spoofing hardware, like SR-9(1) anti-tamper work, is out of scope.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the receiver, reference sensor, and monitoring run on the platform or a fixed ground installation, and a platform in flight is functionally air-gapped.
- **Cloud, Hybrid:** excluded, since no activity runs in a cloud environment.

**Affected Components:**

- **Industrial Controller/SCADA:** the GNSS receiver, treated as a sensor alongside embedded control hardware.
- **OT/ICS Passive Network Monitoring, Network Telemetry/Monitoring Platform:** the platform that collects and correlates receiver and cross-source telemetry.
- **Device/Workstation:** the control-room or mission-operations console the alerting activity notifies.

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

**Supplemental Guidance:** This activity carries the profile-and-tune dimensions of the outcome's SI-4(13) (partial) mapping for receiver output. It reads only the receiver's standard status interface and never reconfigures it. Effort is High and the timeline Medium-term because profiling spans varied receivers across a fleet. It is tagged Automate.

#### NE-3.9.2: Cross-Source PNT Consistency Validation

**Description:** Continuously compare the GNSS-derived position, velocity, and time against the platform's independent onboard reference, such as an inertial navigation system or other non-GNSS sensor, and flag divergence beyond the tolerance the platform's own navigation error model predicts as an additional spoofing or jamming indicator.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the second slice of the outcome's SI-4(13) (partial) mapping for cross-sensor consistency. It is Level 2 because it needs an independent reference sensor, which is a platform design decision. Read the tolerance from the platform's navigation error model rather than deriving it. DOT and DHS/CISA PNT guidance inform the independent-reference concept.

#### NE-3.9.3: Spoofing/Jamming Alerting and Operator Notification

**Description:** Alert the platform operator and any integrated platform contingency system the moment either the signal-profile check or the cross-source consistency check departs from its baseline, carrying the deviating metric and its magnitude in the alert, and take no automated action against the receiver, the antenna, or the navigation system.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(5) (partial) mapping, alerting a person and any integrated contingency system without commanding the receiver or navigation system. It is tagged Automate for alert generation only. Where the platform implements a degraded-navigation mode, validate its readiness the way Rollback/Kill-Switch Readiness Check does.

