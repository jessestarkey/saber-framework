# DI: Device and Infrastructure

Device and Infrastructure secures the physical, virtual, and cloud-hosted compute surfaces where identity assertions are exercised and where intrusions most often begin. The focus area treats every managed device, image, and platform service as an asset that must be discovered, hardened, monitored, and eventually retired under control. Its scope follows the asset lifecycle, moving from inventory and discovery to secure provisioning and change control, baseline configuration standards, ongoing policy orchestration, and endpoint protection, detection, and response. It closes with the configuration management and vulnerability and patch management planning that documents those decisions. Baseline work establishes secure compute, storage, platform-service, and OT and legacy device configurations, while the monitoring capabilities detect drift away from those baselines and drive remediation. Endpoint protection and endpoint detection and response then provide the active defenses on the device itself, such as behavioral anti-malware, host firewalls, EDR and XDR, and device isolation. Lastly, vulnerability and patch management, together with compensating controls for unpatchable and legacy assets, close the gap where a device cannot be brought fully to standard.

## DI-1: Asset Management

Before any baseline, monitoring, or protective control can be applied to an asset, the program has to know the asset exists. Asset Management builds and maintains that authoritative record for everything this focus area governs, namely compute, storage, platform services, and OT and legacy devices. It splits the work between active discovery for general-purpose assets that can run an agent or tolerate scanning, and passive discovery for the OT and legacy equipment that cannot. It also assigns every discovered asset an accountable owner through its resource tagging and ownership strategy, and it gives the security organization the visibility into that inventory it needs. As a result, every downstream Device and Infrastructure capability, from baseline configuration and policy orchestration to protection, detection, and response, depends on the complete, current inventory this capability produces.

### DI-1.1: Asset Inventory and Discovery

**Description:** Asset Inventory and Discovery is the active half of Asset Management's inventory. It keeps an actively maintained record of the program's non-OT assets, namely compute, storage, platform services, and network infrastructure devices, current through active discovery that surfaces devices the record does not yet account for. It owns the general-purpose asset classes that active scanning, agents, and the cloud provider's own inventory and event interfaces can reach directly, while the OT and legacy equipment those mechanisms cannot safely touch goes to its passive sibling, OT/Legacy Passive Protocol-Aware Discovery. Maintain the record and run active discovery continuously, across the ungoverned cloud accounts a program's footprint sprawls into as readily as across its addressable hosts, so unmanaged or unauthorized assets surface for reconciliation rather than persisting as blind spots.

**NIST Control Mapping:**

- **CM-8 (partial):** cited at the base for the authoritative component inventory. Partial because the OT and legacy assets active discovery cannot safely reach are inventoried by OT/Legacy Passive Protocol-Aware Discovery, and the two track CM-8 jointly.
- **CM-8(1) (partial):** carried by Asset Inventory Record, which is updated as assets are provisioned, changed, and retired. Partial because this slice covers the compute, storage, platform-service, and network device estate, while the Application and Artificial Intelligence focus areas hold their own artifact-class slices.
- **CM-8(2) (partial):** carried by Asset Discovery, whose continuous scanning and agent reporting keep the inventory current. Partial on the same asset-class basis as CM-8(1), and not extended to the passive sibling, whose currency depends on observed traffic.
- **CM-8(3) (partial):** cited for active, automated discovery of unmanaged or unauthorized components. Partial because OT/Legacy Passive Protocol-Aware Discovery carries the OT half. Asset Discovery finds unrecorded assets in governed accounts, while Unsanctioned Cloud Account and Landing-Zone Bypass Detection finds the ungoverned accounts themselves.
- **CM-10 (full):** carried by Software License and Usage Restriction Tracking, which tracks license terms, licensed quantities, and peer-to-peer file sharing.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** active discovery reaches addressable hosts, cloud resources, and managed platform services through scanning, agents, and provider inventory interfaces.
- **Air-Gapped/Isolated:** active discovery and the inventory record operate within an isolated enclave against its own assets.
- **Cyber-Physical System (OT/ICS):** omitted, because OT/Legacy Passive Protocol-Aware Discovery owns OT and legacy discovery through passive sensing.

**Affected Components:**

- **Compute:** the compute estate, ephemeral container and serverless resources included, is the core of what the record holds and discovery enumerates.
- **Storage/Database:** storage and database resources are recorded and enumerated through the provider's resource-inventory interfaces.
- **Device/Workstation:** the addressable hosts that network scanning and agents reach directly.
- **Application/API:** managed platform services, plus the provider resource-inventory and resource-creation event APIs used to see assets with no scannable host.
- **Network Infrastructure:** routers, switches, firewalls, wireless controllers, and load balancers, which hardening and patching both read from this record.

**Security Impact:** High

#### DI-1.1.1: Asset Inventory Record

**Description:** Stand up and continuously maintain the authoritative inventory record of the program's compute, storage, platform-service, and network infrastructure assets, capturing each asset's identifying attributes and keeping the record current as assets are provisioned, changed, and retired.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This record carries the outcome's CM-8 (partial) and CM-8(1) (partial) obligations, and downstream Device and Infrastructure capabilities read from it. Asset Discovery feeds it new assets, and Passive Discovery-to-Inventory Reconciliation lands OT and legacy assets in this same record. Build it as the one inventory that application and model registration also write to, with shared fields for owner, criticality, classification, first-party or third-party origin, and lifecycle state from proposed through retired. Level of Effort is High because one record spanning cloud, on-premises, and platform-service estates usually needs a CMDB and custom integration to each source.

#### DI-1.1.2: Asset Discovery

**Description:** Deploy active discovery across every plane the estate spans, namely network scanning and agent-based reporting for addressable hosts, SNMP or configuration-API polling for routers, switches, firewalls, and wireless controllers, provider resource-inventory and resource-graph APIs or a cloud security posture management platform for cloud-hosted resources, and event-driven subscription to resource-creation events for the ephemeral compute, container, and serverless resources that live and die inside a single scan interval, so any asset absent from the inventory and any unmanaged or unauthorized device surfaces for reconciliation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** These mechanisms carry the outcome's CM-8(3) (partial) and CM-8(2) (partial) mappings, and the devices they surface flow into Asset Inventory Record. Network scanning alone is not enough for a cloud or hybrid estate. Managed services, serverless functions, and short-lived containers are only visible through the provider's resource-inventory API and resource-creation event stream.

#### DI-1.1.3: Unsanctioned Cloud Account and Landing-Zone Bypass Detection

**Description:** Detect cloud subscriptions, accounts, and projects that hold running resources but were never enrolled under the governed landing zone, and route each one for reconciliation into the inventory or for decommissioning, so that no cloud footprint operates outside the program's guardrails.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the cloud slice of the outcome's CM-8(3) (partial) mapping. An unenrolled account is an unauthorized component that Asset Discovery cannot see, since it only queries known accounts. Reconcile the provider's organization or billing hierarchy against the accounts Cloud Landing Zones governs, and secure that organization-level view early. Bring findings under landing-zone governance and into Asset Inventory Record, or drive them into Secure Decommissioning Procedures.

#### DI-1.1.4: Asset Inventory Dashboard

**Description:** Build the dashboard that surfaces inventory coverage, drift between discovered and recorded assets, and the current set of unmanaged or unauthorized devices, giving the security organization an at-a-glance view of inventory completeness.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** It draws on Asset Inventory Record, Asset Discovery, and Discovery Coverage Validation Across OT Segments/Conduits rather than computing anything itself. It is Level 2 because the visualization strengthens rather than establishes ATO posture. Its effort and cost sit a tier below Asset Inventory Record's.

#### DI-1.1.5: Software License and Usage Restriction Tracking

**Description:** Track the software in the asset inventory against its license terms and licensed quantities, prohibit or control peer-to-peer file sharing technology, and remove or license any usage the tracking finds outside its terms.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-10 (full) mapping. Draw the software list from the asset inventory rather than a separate license register. Track open source obligations, such as attribution and source disclosure, alongside commercial entitlements.

### DI-1.2: OT/Legacy Passive Protocol-Aware Discovery

**Description:** OT/Legacy Passive Protocol-Aware Discovery covers the OT and legacy assets Asset Inventory and Discovery cannot. It is the compensating control for equipment that cannot run an agent or safely tolerate active scanning, since active probes can disrupt or crash fragile industrial control systems. Discover these assets passively with network taps and sensors that listen to industrial protocol traffic such as Modbus, DNP3, and EtherNet/IP, fingerprint each device from its communication patterns rather than probing it, and reconcile the results into the same inventory Asset Inventory and Discovery maintains. Validate that passive coverage spans every OT network segment and conduit so no segment remains a discovery blind spot.

**NIST Control Mapping:**

- **CM-8 (partial):** cited at the base and partial because this outcome inventories the OT and legacy assets that active probes could disrupt. Asset Inventory and Discovery holds the rest, and the two track CM-8 jointly.
- **CM-8(3) (partial):** passive fingerprinting and reconciliation detect unmanaged OT components where active detection cannot run. This is the passive half of CM-8(3), with Asset Inventory and Discovery holding the rest.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the passive sensors and taps sit on the networks where the OT and legacy assets actually operate.
- **Cloud:** omitted, because OT and legacy assets are not cloud-hosted.

**Affected Components:**

- **OT/ICS Device:** the industrial and legacy devices that fingerprinting identifies and reconciliation lands in the shared inventory.
- **OT/ICS Passive Network Monitoring:** the taps and sensors Passive Sensor/Tap Deployment fields, whose coverage Discovery Coverage Validation Across OT Segments/Conduits proves.

**Security Impact:** Moderate, since OT segmentation and monitoring of the conduits partly contain an OT asset the inventory does not know about.

#### DI-1.2.1: Passive Sensor/Tap Deployment

**Description:** Deploy passive network taps and monitoring sensors at the OT network segments and conduits, positioned to observe industrial protocol traffic without injecting packets or otherwise interacting with the monitored devices.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The taps and sensors listen without transmitting, so discovery never adds traffic that could disrupt a control system. Place new sensors as OT segments and conduits are added. One-time cost is High because it covers a protocol-aware monitoring platform plus physical tap or SPAN infrastructure at every segment and conduit.

#### DI-1.2.2: Industrial Protocol-Aware Asset Fingerprinting

**Description:** Configure the passive sensors to parse the industrial protocols in use, such as Modbus, DNP3, and EtherNet/IP, and to fingerprint each observed device's identity, type, and firmware revision where the protocol carries it, building an asset record from communication patterns without ever probing the device.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Fingerprint depth varies by protocol. EtherNet/IP exposes vendor, product, and firmware revision, while Modbus exposes no firmware attribute without an active query. Where passive observation cannot get firmware, source it from engineering records, vendor data, or an OT-approved selective active query. Firmware Version and Patch-Level Baseline Tracking and OT Baseline Configuration Drift Detection depend on that field.

#### DI-1.2.3: Passive Discovery-to-Inventory Reconciliation

**Description:** Reconcile the passively discovered and fingerprinted OT and legacy assets into the authoritative inventory Asset Inventory and Discovery maintains, matching to existing records where they exist and flagging observed-but-unrecorded devices as unmanaged.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the outcome's CM-8 (partial) and CM-8(3) (partial) contributions land in the shared inventory. Matching fingerprinted assets to Asset Inventory Record covers the OT inventory share, and flagging unrecorded devices covers OT unauthorized-component detection.

#### DI-1.2.4: Discovery Coverage Validation Across OT Segments/Conduits

**Description:** Continuously compare the documented OT segment and conduit topology against the segments where sensors actually observe traffic, flagging any segment producing no telemetry as a coverage gap so that no OT segment becomes a discovery blind spot.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** It compares the OT topology of record against observed sensor telemetry and flags unmonitored segments, replacing a manual segment-by-segment audit. Gaps drive additional Passive Sensor/Tap Deployment. Establishing the ground-truth topology remains OT-engineering work.

### DI-1.3: Resource Tagging and Ownership Strategy

**Description:** Resource Tagging and Ownership Strategy gives every discovered asset an accountable owner and organizes the inventory through a consistent tagging taxonomy. It layers accountability and classification metadata onto the same inventory that Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery populate. Define how assets are grouped, establish the required-tag taxonomy covering owner, environment, data classification, mission criticality, recovery tier, system boundary, and vendor end-of-life and end-of-support date, and enforce that those tags are applied and kept current as assets are provisioned and changed. This turns a bare component inventory into an accountable one, giving every asset a responsible owner and the classification context downstream Device and Infrastructure controls depend on.

**NIST Control Mapping:**

- **CM-8(4) (full):** assigning every asset an accountable owner and keeping that tag current is the accountability information CM-8(4) requires. No other outcome contributes to it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the tag taxonomy and its enforcement apply wherever the inventory reaches, with cloud tag policies applied as policy-as-code.
- **Cyber-Physical System (OT/ICS):** included, though OT and legacy assets keep their ownership metadata on the reconciled inventory record rather than as device tags.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Device/Workstation, Application/API:** the general-purpose estate whose resources carry tags natively and are checked by Tagging Enforcement.
- **OT/ICS Device:** OT and legacy devices carry the same taxonomy metadata, held on the reconciled inventory record.

**Security Impact:** Moderate

#### DI-1.3.1: Resource Organization

**Description:** Define how discovered assets are grouped and organized, by environment, business unit, and system boundary, so ownership and policy apply to coherent asset groupings rather than to individual assets one at a time.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity gives owners and tags a coherent grouping but does not itself carry the outcome's CM-8(4) obligation, which the Tagging Framework and Tagging Enforcement hold. Revisit the scheme as environments, business units, and boundaries change.

#### DI-1.3.2: Tagging Framework

**Description:** Define the tag taxonomy applied to every asset, with required tags for owner, environment, data classification, mission criticality, recovery tier, system boundary, public exposure, and the vendor end-of-life and end-of-support dates for the asset's hardware, operating system, or platform version, which establishes the accountable-owner metadata that satisfies the inventory's accountability-information requirement.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity defines the owner tag that carries the outcome's CM-8(4) obligation, plus the other tags the Description lists. Recovery tier answers for availability, mission criticality for availability and integrity, and data classification for confidentiality, so keep them as separate tags. Mission criticality and exposure feed Risk-Based Prioritization Criteria, and the recovery tier feeds the backup policy standard. Mark an asset publicly exposed when unauthenticated or untrusted parties can reach it from a public network, and record end-of-life and end-of-support dates separately where the vendor publishes them separately.

#### DI-1.3.3: Tagging Enforcement

**Description:** Deploy tool-enforced controls that verify required tags are present and current on every asset, blocking or flagging untagged resources so ownership and classification metadata does not decay as assets are provisioned and changed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** Tool-driven validation keeps the CM-8(4) accountability information from decaying. Time Estimation is Long-term because enforcement must be negotiated with asset-owning teams, the estate back-tagged, and policy run in audit mode before blocking. OT and legacy assets that cannot carry tags keep this metadata on the inventory record instead.

### DI-1.4: Security Team Visibility

**Description:** Security Team Visibility grants the security organization access into the asset-management tooling, namely the inventory, discovery, and tagging systems that Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery maintain. Grant security personnel least-privilege but sufficient read and audit permissions across that tooling, and feed inventory and tagging data into SOC monitoring, vulnerability management, and incident response so asset context is available where security operations act on it. Essentially, this outcome is the last mile, since without it the inventory the sibling outcomes produce stays siloed in the asset-management plane instead of reaching the security organization's day-to-day operations.

**NIST Control Mapping:**

- **AC-6(1) (partial):** cited for Security Organization Permissions, which authorizes security personnel's access to inventory, discovery, and tagging information. Partial because only this access half of the outcome maps to a control.
- **Declined:** no control is claimed for Operational Security Integration, which routes asset data into Operate pillar workflows that own their own controls. No 800-53 control cleanly fits that interface.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** security personnel need read and audit access to asset tooling wherever the inventory lives, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because the visibility tooling runs in the IT and security-operations management plane, though OT asset data is among what it shows.

**Affected Components:**

- **Identity Lifecycle and Governance:** Security Organization Permissions grants and re-reviews the security organization's access on the identity plane.
- **Application/API:** the inventory, discovery, and tagging systems, and the interfaces that feed their data to security operations.

**Security Impact:** Low, since security operations still see endpoints and workloads through EDR and centralized logging without direct access to the asset tooling.

#### DI-1.4.1: Security Organization Permissions

**Description:** Grant security personnel least-privilege but sufficient read and audit access across the asset inventory, discovery, and tagging tooling, giving the security organization the access it needs to monitor the inventory without over-provisioning administrative rights.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the outcome's AC-6(1) (partial) mapping lands. Rely on the Identity focus area's access-management and RBAC machinery to enforce the grants. Scope access to read and audit without administrative control, and re-review it as roles change.

#### DI-1.4.2: Operational Security Integration

**Description:** Feed the asset inventory and tagging data into the security organization's operational workflows, namely SOC monitoring, vulnerability management, and incident response, so asset context is available where security operations act on it rather than siloed in the asset-management tooling.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity routes inventory and tagging data into the Operate pillar's SOC, vulnerability-management, and incident-response workflows, which own their own controls. It is the half of the outcome AC-6(1) does not reach. It is Level 2 because it strengthens operations rather than being required for ATO.

## DI-2: Asset Lifecycle

Asset Lifecycle governs an asset from the moment it is provisioned, through every change, until it is decommissioned. It applies secure-by-default provisioning, change approval and risk assessment, and decommissioning governance to the inventory Asset Management established. In doing so, it closes the gap between discovering what exists and controlling how it changes, so that no compute, storage, or platform-service resource is provisioned, modified, or retired outside a documented, approved process. The provisioning, change-control, and decommissioning determinations this capability produces feed into the focus area's Configuration Management Plan (CMP), which is governed separately as its own capability.

### DI-2.1: Secure Resource Provisioning

**Description:** Secure Resource Provisioning applies secure configuration settings by default when a compute, storage, or platform-service resource is provisioned, so it enters the environment already hardened instead of relying on post-deployment remediation. It pairs automated provisioning mechanisms that bake secure defaults into every new resource with an approval gate that confirms the secure baseline before deployment, so no asset is stood up in an insecure default state. As the entry point of the asset lifecycle, it sets the secure starting posture that Asset Lifecycle Change Control and every downstream Device and Infrastructure protective control build on.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement because Secure-By-Default Provisioning applies secure settings through automated mechanisms such as IaC modules, hardened images, and guardrails. Partial because the ongoing manage and verify dimensions belong to Compute Configuration Monitoring and the other Configuration Policy Orchestration drift outcomes.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** resources are provisioned through templates, hardened images, and guardrails wherever the program operates, and the approval gate needs no external connectivity.
- **Cyber-Physical System (OT/ICS):** omitted, because OT and legacy devices are not provisioned through these mechanisms.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure:** the resource classes Secure-By-Default Provisioning creates and Provisioning Approval Workflows reviews.
- **Infrastructure-as-Code (IaC):** the templates and modules encode the secure defaults, so the code that creates a resource is in scope too.

**Security Impact:** Moderate, since a resource deployed without secure defaults is still measured against its baseline and flagged by configuration drift monitoring.

#### DI-2.1.1: Secure-By-Default Provisioning

**Description:** Configure the provisioning mechanisms, namely infrastructure-as-code modules, hardened base images, and landing-zone guardrails, so every compute, storage, and platform-service resource is created with secure configuration settings applied by default, and document the required secure defaults in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is where the outcome's CM-6(1) (partial) mapping lands. The secure defaults it enforces are documented in the CMP. Drift verification after provisioning belongs to Compute Configuration Monitoring and its Configuration Policy Orchestration siblings.

#### DI-2.1.2: Provisioning Approval Workflows

**Description:** Establish the approval workflow that reviews and authorizes each resource provisioning request, confirming the secure-by-default baseline and required tags are in place before the resource is deployed, and document the approval process in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation. It is the human gate that confirms Secure-By-Default Provisioning's CM-6(1) baseline before deployment. It is event-driven and Level 2 because it strengthens rather than establishes the secure baseline.

### DI-2.2: Asset Lifecycle Change Control

**Description:** Asset Lifecycle Change Control governs every modification to a provisioned compute, storage, or platform-service asset after it enters the inventory. Ensure no change reaches a resource without being reviewed, risk-assessed, approved, and validated against the secure baseline. It spans a standard change path of approval, impact analysis, pre-implementation testing, and post-change validation, plus an expedited emergency path that trades pre-approval for mandatory retrospective review so urgent changes still land in the change-control record rather than bypassing it. Ultimately, this keeps the secure posture Secure Resource Provisioning establishes from eroding one undocumented change at a time.

**NIST Control Mapping:**

- **CM-3 (partial):** cited at the base because Change Approval Workflow and Emergency Change Process cover the review, approval, documentation, and expedited clauses for compute, storage, and platform-service assets. Partial because the Manage pillar's Configuration Control Board holds the change control element clause.
- **CM-3(2) (partial):** carried by Pre-Implementation Change Testing and Validation, which tests and documents an approved change in a non-production environment before finalizing it. It is partial because it covers compute, storage, and platform-service changes, while OT/ICS Change Approval holds the OT slice and Network Resource Configuration Governance the network slice. Post-Change Configuration Validation is not the carrier, since it checks a change already implemented.
- **CM-4 (partial):** cited at the base for Change Risk Assessment, which analyzes a change's security impact before implementation. Partial because System Prompt Governance holds the prompt slice and Security Impact Analysis (SIA) holds the system-level slice.
- **CM-4(1) (partial):** cited for Pre-Implementation Change Testing and Validation, since analyzing a change in a separate test environment is this enhancement's subject. Partial because the analytical determination stays with Change Risk Assessment under CM-4.
- **CM-5 (partial):** Change Access Restriction Enforcement limits who can apply changes to provisioned assets to the approved change path. The Application focus area holds the source, build, and feature flag slices, and the Artificial Intelligence focus area's Least-Privilege Training Infrastructure Access holds the training slice.
- **Declined:** CM-4(2) is held by Security Impact Analysis (SIA) through Post-Change Control Verification, while this capability validates against the secure baseline rather than per control.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the change path governs provisioned assets wherever the program runs them, with the change record kept locally in isolated enclaves.
- **Cyber-Physical System (OT/ICS):** omitted, because this capability governs compute, storage, and platform-service assets, not OT and legacy devices.

**Affected Components:**

- **Compute, Storage/Database:** the provisioned resources whose post-provisioning changes run through this outcome's approval, risk, testing, and validation steps.
- **Application/API:** platform-service and application configuration changes follow the same path and baseline validation.

**Security Impact:** Moderate, since post-change drift monitoring against the secure baselines catches an unauthorized or unsafe change after the fact.

#### DI-2.2.1: Change Approval Workflow

**Description:** Establish the change approval workflow that routes every proposed change to a provisioned asset through review and documented approval or disapproval before implementation, send escalations and standing oversight to the Manage pillar's Configuration Control Board, and document the workflow in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is where the outcome's CM-3 (partial) base obligation lands, namely the review, approval, and documentation of changes to provisioned assets. It consumes Change Risk Assessment's analysis as an input. It is event-driven because approvals happen per change request.

#### DI-2.2.2: Change Risk Assessment

**Description:** Analyze each proposed change for its potential security impact, including affected components, blast radius, and control implications, before implementation, and document the impact-analysis criteria and results in the CMP so the approval decision rests on an assessed risk.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity performs the outcome's CM-4 (partial) impact analysis before a change is implemented, scoped to compute, storage, and platform-service assets. Its output feeds Change Approval Workflow and the system-level Security Impact Analysis (SIA). Pre-Implementation Change Testing and Validation then checks the prediction against a real execution, which is why CM-4(1) sits there.

#### DI-2.2.3: Pre-Implementation Change Testing and Validation

**Description:** Exercise each approved change in a non-production or staging environment representative of the target configuration, confirm it produces the intended result without breaking a dependent function or weakening a security control, and record the test evidence in the change record before the change is finalized in production.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's CM-3(2) (partial) mapping and its CM-4(1) (partial) mapping. Hold the staging environment to the same Baseline Configuration Standards definitions as production, or the test predicts nothing. Where a change cannot be tested outside production, record a documented exception with the compensating verification performed. Security patches instead follow Patch Testing, Staged Rollout, and Rollback.

#### DI-2.2.4: Post-Change Configuration Validation

**Description:** Validate after implementation that each change applied as intended and that the asset still conforms to its secure baseline by running post-change configuration and compliance checks, and capture the result in the change record before closing it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's CM-3 (partial) mapping by supplying the evidence that closes a change record. It does not carry CM-3(2), since it runs after the change reaches the asset. It validates against the baseline Secure-By-Default Provisioning establishes and Baseline Configuration Standards maintains.

#### DI-2.2.5: Emergency Change Process

**Description:** Define the expedited change path for urgent changes that cannot wait for the standard approval cycle, requiring documented justification at implementation and mandatory retrospective review and impact analysis afterward, and document the emergency-change criteria and after-the-fact review requirement in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is the emergency variant of change control, carrying part of the outcome's CM-3 (partial) obligation. It cites the base because no CM-3 enhancement covers expedited changes. The retrospective review reuses Change Approval Workflow and Change Risk Assessment after implementation, and the Configuration Control Board's out-of-cycle path brings the change to the board.

#### DI-2.2.6: Change Access Restriction Enforcement

**Description:** Restrict the ability to apply changes to provisioned assets to the approved change path, granting implementation rights only to the roles an approved change names, and record every change applied outside that path as a finding.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-5 (partial) mapping. Where the Identity focus area's Just in Time Access is deployed, elevate change rights against the change record rather than holding them standing. Compare applied changes against approved records to catch the ones that bypassed the path, and leave network device administration to Device Management Plane Hardening.

### DI-2.3: Resource Decommissioning Governance

**Description:** Resource Decommissioning Governance ensures no compute, storage, or platform-service resource leaves the environment without being securely sanitized, deallocated, and stripped of every access path it held, so neither residual data nor a lingering credential survives its retirement. It also continuously finds orphaned resources, namely those still in the inventory that have outlived a valid owner, purpose, or business justification, and reconciles them to an owner or drives them into decommissioning rather than leaving them as unaccountable, unmonitored attack surface. As the terminal stage of the asset lifecycle, it forecasts when an asset's supported life will end and governs how that asset is then retired. Thus, it closes out the secure posture Secure Resource Provisioning establishes and Asset Lifecycle Change Control sustains, so retirement is as governed and as planned for as provisioning and change.

**NIST Control Mapping:**

- **MP-6 (partial):** cited at the base for wiping a retired resource so no residual data survives. Partial because it covers compute, storage, and platform-service resources rather than all physical media, and access reclamation relies on the Identity focus area's deprovisioning controls.
- **MP-6(1) (partial):** covers the governed review, approval, tracking, documentation, and verification of each sanitization, carried by Secure Decommissioning Procedures. Partial for the same two reasons as MP-6.
- **CM-8 (partial):** cited at the base for Orphaned Resource Detection, which clears recorded resources that have outlived their owner or purpose. Partial, and independent of the discovery outcomes' CM-8 claim, which targets unrecorded components instead.
- **SA-22 (partial):** carried by End-of-Life and End-of-Support Refresh Planning for infrastructure, while the Application focus area's Unsupported Dependency and Runtime Detection holds the application components. Partial also because replacement runs through Secure Resource Provisioning and Secure Decommissioning Procedures, while Unpatchable/Legacy Asset Compensating Controls supplies the mitigations a justification record points to.
- **Declined:** CM-8(3) belongs to the Asset Management discovery outcomes, and CM-8(4) belongs in full to Resource Tagging and Ownership Strategy.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** sanitization, orphan detection, and end-of-support forecasting apply to program resources wherever they run.
- **Cyber-Physical System (OT/ICS):** included only for End-of-Life and End-of-Support Refresh Planning, since OT and legacy equipment most often runs past end of support.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Application/API:** the resource classes Secure Decommissioning Procedures retires and Orphaned Resource Detection scans for.
- **OT/ICS Device:** reached only by End-of-Life and End-of-Support Refresh Planning, not by sanitization or orphan detection.

**Security Impact:** Moderate, since the Data focus area's media sanitization procedures and the Identity focus area's deprovisioning partly cover the residual data and access a retired resource could otherwise keep.

#### DI-2.3.1: Secure Decommissioning Procedures

**Description:** Establish the procedure that securely retires a resource by sanitizing or wiping its storage so no residual data remains, deallocating it, and reclaiming the identities, keys, and network access it held, and that tracks, documents, and verifies each retirement, and document the decommissioning and sanitization requirements in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The outcome's MP-6 (partial) and MP-6(1) (partial) mappings land here, covering the sanitization and its governance. Scope is the logical teardown of compute, storage, and platform-service resources, while identity, key, and network access reclamation runs through the Identity focus area's deprovisioning controls. It is event-driven because it runs per retirement.

#### DI-2.3.2: Orphaned Resource Detection

**Description:** Deploy tool-driven detection that continuously scans the inventory for resources that still exist but have lost a valid owner, purpose, or business justification, such as stale, unattributed, or long-idle resources, route each finding to an owner for reconciliation or into the decommissioning procedure, and document the orphaned-resource criteria and disposition in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity delivers the outcome's independent CM-8 (partial) mapping by scanning for unowned, purposeless, or idle resources. Reconcile each finding to an owner using Resource Tagging and Ownership Strategy metadata, or drive it into Secure Decommissioning Procedures. It is Level 2 because it strengthens accountability rather than gating ATO.

#### DI-2.3.3: End-of-Life and End-of-Support Refresh Planning

**Description:** Forecast which assets are nearing the vendor end-of-life and end-of-support dates on their inventory tags, drive each into a refresh, upgrade, or preemptive-isolation workflow early enough for the work to be funded and scheduled, and record in the CMP the justification, offsetting controls, and approving authority for any component authorized to stay in service after support ends.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-22 (partial) mapping. Its input is the end-of-support date the Tagging Framework requires, so watch for assets where that date was never populated. Set the forecast lead time from how long a refresh actually takes, often quarters. Where a component must stay in service unsupported, the justification names the offsetting controls from Unpatchable/Legacy Asset Compensating Controls.

### DI-2.4: Controlled Maintenance and Support

**Description:** Maintenance is the one time someone is expected to open a system up, replace its parts, and run diagnostic tools against it, which is why it needs the same discipline as any other change to the estate. Document the program's maintenance procedures for IT assets, and schedule, approve, and record every maintenance action. Account for and sanitize anything that leaves the facility, and hold support agreements and spare parts sufficient to restore a failed component within the time the mission tolerates. This outcome covers the IT estate, since OT and legacy maintenance runs through the Identity focus area's OT/Legacy Scheduled Maintenance-Window Access and remote vendor support runs through Access Process for Third-Party Support.

**NIST Control Mapping:**

- **MA-1 (partial):** the procedures half of the maintenance policy requirement, with the policy tier held by the Governance focus area's Security Policy Framework.
- **MA-2 (partial):** controlled maintenance for the IT estate, including records, approvals, component removal, media sanitization, and post-maintenance checks. Partial because OT/Legacy Scheduled Maintenance-Window Access holds the OT and legacy slice.
- **MA-3 (full):** carried by Maintenance Tool Approval and Control, which approves, controls, monitors, and periodically reviews maintenance tools across the program.
- **MA-3(1) (partial):** inspecting maintenance tools brought into IT facilities. Partial because OT/Legacy Scheduled Maintenance-Window Access holds the OT and legacy slice.
- **MA-3(2) (partial):** checking diagnostic media for malicious code before use on IT assets.
- **MA-3(3) (full):** preventing removal of maintenance equipment holding program information without sanitization, destruction, or exemption, for every asset class.
- **MA-6 (full):** obtaining maintenance support and spare parts within a defined time of failure.
- **MA-2(2) (partial):** Controlled Maintenance Scheduling, Approval, and Records schedules, conducts, and records maintenance through the service platform, on the same IT-estate basis as MA-2.
- **MA-5 (partial):** Controlled Maintenance Scheduling, Approval, and Records authorizes and lists the personnel who maintain the IT estate, while OT/Legacy Scheduled Maintenance-Window Access holds the OT and legacy slice and the PSO the escort.
- **MA-5(1) (partial):** the system-side half, removing or sanitizing storage before uncleared maintainers work on a component and recording it. The physical escort the enhancement requires is the PSO's.
- **Declined:** MA-4 is held by Access Process for Third-Party Support.

**Deployment Type:**

- **On-Premises, Hybrid, Air-Gapped/Isolated:** the program maintains the hardware it owns, and isolated enclaves need spares and cleared maintainers on hand.
- **Cloud:** included for maintenance on the program's own cloud components, while provider hardware maintenance is inherited.
- **Cyber-Physical System (OT/ICS):** included for Maintenance Tool Approval and Control only, while other OT maintenance runs through OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Device/Workstation:** the IT asset classes whose maintenance, component removal, and repair this outcome governs.
- **OT/ICS Device:** for Maintenance Tool Approval and Control only.

**Security Impact:** Moderate, because the Data focus area's media procedures and Resource Decommissioning Governance also govern sanitization of removed components, which leaves mainly the availability cost of unrecorded maintenance and missing spares.

#### DI-2.4.1: Maintenance Procedures Documentation

**Description:** Document the program's procedures for maintaining IT assets, covering scheduling, approval, on-site and off-site repair, component removal and sanitization, and post-maintenance checks, and record them in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-1 (partial) mapping for the procedures half. The procedures sit in the Configuration Management Plan (CMP), because maintenance is a change to the estate and runs through the same records.

#### DI-2.4.2: Controlled Maintenance Scheduling, Approval, and Records

**Description:** Schedule, approve, and record every maintenance action on IT assets and the personnel authorized to perform it, approve any removal of a component from the facility and sanitize its media first, and confirm afterward that the controls the maintenance touched still function.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-2 (partial), MA-2(2) (partial), MA-5 (partial), and MA-5(1) (partial) mappings. Sanitize removed media under the Data focus area's Media Protection Policy and Procedures, and destroy failed storage locally in classified environments. Maintenance that changes configuration goes through Security Impact Analysis (SIA) and its Post-Change Control Verification.

#### DI-2.4.3: Support Agreements and Spare Parts

**Description:** Identify the components whose failure the mission cannot absorb, and hold support agreements and spare parts that restore each within a defined time of failure derived from the program's recovery objectives.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-6 (full) mapping. Set restoration times from Recovery Objective Definition (RTO/RPO), and keep a spare on hand where a support agreement cannot meet them. Isolated environments usually need more spares on site.

#### DI-2.4.4: Maintenance Tool Approval and Control

**Description:** Maintain the list of approved maintenance and diagnostic tools, inspect tools and test media brought into IT facilities before use, and prevent any maintenance equipment holding program information from leaving the facility unless it has been sanitized or destroyed or an exemption has been approved.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-3 (full), MA-3(1) (partial), MA-3(2) (partial), and MA-3(3) (full) mappings. A diagnostic laptop is the likeliest thing to cross a classified boundary, so the exit check matters as much as entry inspection. OT entry inspection stays with Maintenance Tool and Diagnostic Equipment Inspection.

## DI-3: Baseline Configuration Standards

Baseline Configuration Standards defines what a secure configuration actually looks like for every class of asset the program operates. It translates architecture and configuration frameworks into concrete, deployable baselines, such as golden images, IaC templates, and cloud landing zones. Asset Lifecycle's Secure Resource Provisioning then applies these baselines at creation, and Configuration Policy Orchestration monitors them for drift afterward. The capability spans compute, storage, platform-service and application, and OT and legacy device baselines, adapting the same secure-by-design discipline to each asset class's constraints. For example, a container golden image and an OT vendor hardening guide look nothing alike, but both express the same underlying intent. In short, where Secure Resource Provisioning answers how a resource gets its secure defaults, this capability answers what those defaults are.

### DI-3.1: Secure Configurations

**Description:** Secure Configurations establishes the framework and methodology layer from which every concrete secure baseline is derived. It adopts the reference architecture and configuration-hardening frameworks the program's baselines are built on, defines the cloud landing zone scaffolding new resources deploy into, and builds the infrastructure-as-code mechanism that encodes those decisions as repeatable, deployable infrastructure. It does not produce any specific asset's golden image or baseline, since that work belongs to Secure Compute Baselines and its sibling outcomes, which consume the frameworks, landing zones, and IaC mechanism established here. Adopt and document the frameworks first, then stand up the landing zones and IaC templates that carry them into every environment, so downstream baselines express one consistent secure-by-design intent rather than each being invented from scratch.

**NIST Control Mapping:**

- **CM-2 (partial):** cited at the base for the baseline framework and methodology, namely the reference architecture, hardening frameworks, landing zones, and IaC. Partial because Secure Compute Baselines and the other sibling outcomes claim CM-2 independently for their own asset classes.
- **CM-2(2) (partial):** carried by Infrastructure-as-Code (IaC) Templates, since a version-controlled repository keeps the baseline current, complete, and available automatically. Partial because it reaches only what the templates express. The IT baseline siblings inherit this enhancement rather than claiming it again.
- **CM-6 (partial):** Configuration Frameworks establishes and documents the hardening settings each IT baseline applies and records approved deviations in the CMP. The monitoring outcomes check the live estate against them.
- **SC-24 (full):** carried by Fail-Secure State Definition, which defines the known failure state for each component class and preserves recovery state information.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the architecture, frameworks, and IaC templates are the derivation point in every environment. Cloud Landing Zones alone applies only to cloud.
- **Cyber-Physical System (OT/ICS):** omitted, because Secure OT/Legacy Device Baselines establishes OT and legacy baselines.

**Affected Components:**

- **Compute:** every compute baseline conforms to the architecture and frameworks set here, and the IaC templates deploy it.
- **Storage/Database:** the same decisions, expressed as IaC, scaffold storage and database resources.
- **Network Infrastructure:** Cloud Landing Zones builds the hardened network scaffolding new resources deploy into.
- **Infrastructure-as-Code (IaC):** this outcome builds the version-controlled template mechanism itself.

**Security Impact:** High

#### DI-3.1.1: Architecture Frameworks

**Description:** Adopt and document the program's secure reference architecture, namely the authoritative set of architectural patterns, trust boundaries, and design standards the program's secure baselines are built to conform to.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity, with Configuration Frameworks, establishes the basis for the outcome's CM-2 (partial) mapping. Cloud Landing Zones and Infrastructure-as-Code (IaC) Templates encode its intent. It is event-driven because the architecture is revised as the technology stack evolves.

#### DI-3.1.2: Configuration Frameworks

**Description:** Select, tailor, and document the configuration-hardening frameworks the program's baselines derive from, such as CIS Benchmarks and DISA STIGs, as the authoritative source of the hardening settings each concrete baseline applies, and record the adopted framework, its tailoring, and any approved deviations in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) mapping and its CM-2 (partial) mapping alongside Architecture Frameworks, supplying the hardening source each baseline outcome applies. Automated application and scanning live in Secure Resource Provisioning and Configuration Policy Orchestration. It is event-driven because new benchmark and STIG versions are adopted on release.

#### DI-3.1.3: Cloud Landing Zones

**Description:** Define and build the cloud landing zone architecture, namely the hardened account, subscription, and network scaffolding with policy-as-code guardrails, so new cloud resources deploy already inside a governed security boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** The guardrails are policy-as-code that continuously enforces the boundary new resources land in, and Secure-By-Default Provisioning applies them at creation. This activity is cloud-only, while its siblings also cover on-premises, hybrid, and air-gapped deployments.

#### DI-3.1.4: Infrastructure-as-Code (IaC) Templates

**Description:** Build the infrastructure-as-code template mechanism that encodes the adopted reference architecture, configuration frameworks, and landing zone decisions as version-controlled, repeatable, deployable infrastructure definitions.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(2) (partial) mapping, and the four IT baseline siblings inherit it. Secure-By-Default Provisioning consumes these modules, and the baseline outcomes produce the images that ride on them. Treat the repository as the authoritative baseline, so any out-of-band change is reconciled back into the templates.

#### DI-3.1.5: Fail-Secure State Definition

**Description:** Define for each component class the known secure state it fails to on the failures the program identifies, configure components to reach that state and preserve the state information needed for recovery, and verify the behavior before relying on it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-24 (full) mapping. It is Level 2 because SC-24 is in the High baseline only. Where failing secure conflicts with failing safe in OT, resolve it with Manual/Fail-Safe Operational Fallback Readiness.

### DI-3.2: Secure Compute Baselines

**Description:** Secure Compute Baselines applies the framework layer Secure Configurations establishes to the program's compute assets, producing the concrete, hardened baseline each compute form factor is built from. These cover virtual desktop and virtual machine golden images, container golden images, the container orchestration platform's secure baseline, physical laptops, desktops, and mobile devices, hypervisor hosts, and the out-of-band management controllers embedded in the physical hardware they all run on. Each baseline conforms to the adopted reference architecture and configuration-hardening frameworks and strips the asset to only its mission-essential functionality, so every desktop, device, VM, host, container, cluster, and management controller starts from a known-hardened state. Secure Resource Provisioning deploys these baselines at creation, while confirming a running asset still matches one afterward is Configuration Policy Orchestration's job.

**NIST Control Mapping:**

- **CM-2 (partial):** the golden images and orchestration baseline for compute assets. Partial because Secure Configurations, Secure Storage Baselines, Secure Platform Services and Application Baselines, and the OT outcome each claim CM-2 independently for their own scope.
- **CM-6 (partial):** carried by Baseboard Management Controller (BMC) Hardening, Managed Endpoint and Mobile Device Baselines, and Hypervisor and Virtualization Host Baselines, which apply documented secure settings. Cited at the base because these baselines set and document the settings, while Compute Configuration Monitoring holds CM-6(1).
- **CM-7 (partial):** hardening each compute baseline to mission-essential services, ports, and software is CM-7's base intent. Partial because Unapproved Service Usage Monitoring and Alerting holds CM-7(1) and Execution and Device Control holds CM-7(2) and CM-7(5).
- **AC-6(10) (partial):** the virtual machine images withhold administrative rights from ordinary accounts, the host-level enforcement of the restriction the Identity focus area's Privileged Access Control defines.
- **IA-5 (partial):** carried by Baseboard Management Controller (BMC) Hardening, for replacing each controller's vendor-default authenticator. Partial and cited at the base since the change-default-authenticators obligation is the base requirement.
- **SC-4 (partial):** Hypervisor and Virtualization Host Baselines keeps one guest's memory and storage from reaching another. The Artificial Intelligence focus area's Ephemeral, Containerized Training Environments and Inference Session and Cache Isolation hold the training and serving slices.
- **Declined:** CM-2(2) is inherited from Infrastructure-as-Code (IaC) Templates rather than claimed twice. CM-6(1) drift checking is Compute Configuration Monitoring's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** image and orchestration baselines apply everywhere the compute estate runs. Baseboard Management Controller (BMC) Hardening and Hypervisor and Virtualization Host Baselines exclude cloud, where the provider holds both layers.
- **Cyber-Physical System (OT/ICS):** omitted, because Secure OT/Legacy Device Baselines covers OT and legacy devices.

**Affected Components:**

- **Virtual Machine/Server:** Virtual Machine Golden Images defines the server image, Baseboard Management Controller (BMC) Hardening covers the physical server's management plane, and Hypervisor and Virtualization Host Baselines covers the virtualization layer.
- **Managed Device (Laptop/Desktop), Mobile Device:** Managed Endpoint and Mobile Device Baselines defines the hardened configuration of physical end-user devices.
- **Container:** Container Golden Images defines the minimal base images containers are built from.
- **Container Orchestration Control Plane:** Container Orchestration Secure Baselines fixes control-plane, node, pod security, network policy, and RBAC defaults.
- **Virtual Desktop Infrastructure (VDI):** Virtual Desktop Golden Image maintains the hardened virtual desktop image.
- **Application/API:** application images are layered on the base container images, so their starting runtime state is fixed here.

**Security Impact:** High

#### DI-3.2.1: Virtual Desktop Golden Image

**Description:** Build and harden the golden image for the program's virtual desktop infrastructure, applying the adopted configuration-hardening framework and removing unnecessary services, software, and ports, and maintain it as the authoritative VDI baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity delivers a hardened, least-functionality baseline for the virtual desktop form factor, contributing to the outcome's CM-2 (partial) and CM-7 (partial) mappings.

#### DI-3.2.2: Virtual Machine Golden Images

**Description:** Build and harden the golden base images for the program's server and workload virtual machines, one per approved OS platform, applying the configuration-hardening framework, stripping each to only mission-essential functionality, withholding administrative rights from ordinary accounts, and maintaining them as the authoritative VM baselines.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** These images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the virtual-machine form factor and carry its AC-6(10) (partial) mapping, and Secure-By-Default Provisioning deploys them. Re-baseline them as OS releases, framework versions, and patches require.

#### DI-3.2.3: Container Golden Images

**Description:** Build and harden the program's base container images as minimal, framework-conformant images with unnecessary packages, shells, and services removed, from which application images are layered, and maintain them as the authoritative container baselines in the trusted registry.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** These base images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for containers, applying least functionality at the image layer. Build-time scanning belongs to the Application focus area and Configuration Policy Orchestration. Provenance comes from the Application focus area's Image Signing outcome, an inheritance that does not extend to the VM or virtual desktop images.

#### DI-3.2.4: Container Orchestration Secure Baselines

**Description:** Define the secure baseline for the container orchestration platform, covering the hardened control-plane and node configuration, Pod Security Standards, default network policies, and RBAC defaults for the program's clusters, and maintain it as the authoritative orchestration baseline, such as a hardened Kubernetes configuration.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the orchestration platform. It defines the cluster baseline, while the Application focus area's Policy-as-Code Evaluation outcome enforces it at admission time.

#### DI-3.2.5: Baseboard Management Controller (BMC) Hardening

**Description:** Bring the out-of-band management controllers in the program's physical compute hardware, namely iDRAC, iLO, IPMI, and Redfish interfaces, under a documented baseline that replaces every vendor-default credential, disables unneeded and legacy network-facing services, and binds each interface to a dedicated management network rather than one carrying production traffic, and maintain that definition as the authoritative BMC baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) and IA-5 (partial) mappings and contributes to CM-2 (partial). A management controller runs below the host OS and can reimage the host, so a default credential there is a whole-host compromise. Isolate the management plane through High-Risk Workload Isolation, and patch controller firmware through Patching and Updates. It does not apply to cloud-hosted compute.

#### DI-3.2.6: Managed Endpoint and Mobile Device Baselines

**Description:** Build the hardened configuration baseline for the program's physical laptops, desktops, and mobile devices from the adopted configuration-hardening framework, covering operating system settings, disk encryption, firmware and boot protections, and mobile device management restrictions, and deliver it through the device management platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's CM-2 (partial), CM-6 (partial), and CM-7 (partial) mappings for physical end-user and mobile devices. Device Compliance checks enrolled devices against this baseline, so define it before compliance policies are written. Use the DISA STIG or SRG for each platform where one exists.

#### DI-3.2.7: Hypervisor and Virtualization Host Baselines

**Description:** Harden the program's hypervisor and virtualization hosts by restricting their management interfaces to the management network, disabling unused services and guest-to-host channels, and enabling the settings that keep one guest's memory and storage from reaching another.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-4 (partial) mapping and contributes to its CM-2 (partial) and CM-6 (partial) mappings. A hypervisor compromise reaches every guest on it, so treat its management interface as tier 0 under the Identity focus area's administrative tiering. In cloud, the provider holds the hypervisor and the program inherits this baseline.

### DI-3.3: Secure Storage Baselines

**Description:** Secure Storage Baselines takes that same framework and defines concrete secure baseline configurations for the program's data repositories wherever they run, namely cloud object and file storage, managed database services, and the on-premises file shares, SAN and NAS volumes, and self-hosted database instances that hold the same data inside an enclave. These baselines govern the repository's own configuration surface rather than encryption of the data it holds, which the Data focus area's Default Data at Rest Encryption outcome owns. Specifically, they constrain who may reach, read, and export a repository, keep it off any network it has no reason to be reachable from, and enable the access and audit logging that makes its use reviewable, so every bucket, share, volume, and database instance starts from a known-hardened, non-exposed state. Provisioning applies these defaults the moment a repository is created, while drift away from them afterward is what Configuration Policy Orchestration watches for.

**NIST Control Mapping:**

- **CM-2 (partial):** covers secure defaults for cloud object, file, and database services, and their on-premises and self-hosted equivalents. Partial because Secure Configurations and the other baseline outcomes claim CM-2 independently for their own scope.
- **Declined:** CM-2(2) is inherited from Infrastructure-as-Code (IaC) Templates. CM-6(1) live conformance belongs to Storage Configuration Monitoring. CM-7 does not fit, since these baselines govern settings and exposure rather than stripping functions.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the cloud activities cover cloud-native services, and the on-premises activities cover file shares, SAN and NAS volumes, and self-hosted engines.
- **Air-Gapped/Isolated:** applies through the on-premises activities, which matters because a classified enclave may hold most of its data on those repositories.
- **Cyber-Physical System (OT/ICS):** omitted, because Secure OT/Legacy Device Baselines covers OT and legacy assets, attached storage included.

**Affected Components:**

- **Database Service:** the cloud and on-premises database activities fix managed and self-hosted engine defaults.
- **Object/File Storage:** the cloud and on-premises storage activities govern exposure, isolation, and audit logging of object stores, file shares, and SAN and NAS volumes.

**Security Impact:** High

#### DI-3.3.1: Cloud Storage Secure Baselines

**Description:** Define and maintain the secure baseline configuration for the program's cloud object and file storage services, which blocks public access by default, enforces private network isolation, and enables access and audit logging, as the authoritative storage-service baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for object and file storage. Data encryption belongs to the Data focus area's Default Data at Rest Encryption. Revise the baseline as provider features and the adopted framework change.

#### DI-3.3.2: Cloud Database Secure Baselines

**Description:** Define and maintain the secure baseline configuration for the program's managed database services, which disables public network exposure, enforces private connectivity and firewall restrictions, and enables native audit and diagnostic logging, as the authoritative database-service baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for managed databases. Enable native audit and diagnostic logging as a default, with the Operate pillar handling analysis. Transparent data encryption belongs to Default Data at Rest Encryption.

#### DI-3.3.3: On-Premises Storage Secure Baselines

**Description:** Harden the program's on-premises file and block storage into a documented baseline that scopes share and export permissions to named hosts and identities, removes anonymous and legacy-protocol access paths, confines the array's management interfaces to the management network, and enables file-access audit logging, and maintain it as the authoritative on-premises storage baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for on-premises file and block storage. Export lists, authentication, and legacy protocol versions are set on the array, so state each explicitly. Volume encryption, owned by Default Data at Rest Encryption, does not substitute for a correct export list.

#### DI-3.3.4: On-Premises Database Secure Baselines

**Description:** Establish the hardening standard for the program's self-hosted database instances, covering removal of default and sample accounts, schemas, and demonstration databases, least-privilege role and object grants, restriction of the listener and its network exposure to authorized application hosts, and enablement of the engine's native audit logging, and maintain it as the authoritative self-hosted database baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for self-hosted databases. Self-hosted engines arrive with permissive defaults, so state audit logging, network restriction, and account hygiene explicitly. Do not defer native audit logging, since the engine alone sees privileged queries. Encryption belongs to Default Data at Rest Encryption.

### DI-3.4: Secure Platform Services and Application Baselines

**Description:** Secure Platform Services and Application Baselines extends the same framework to cloud service categories beyond compute and storage, namely managed platform services, PaaS offerings, and serverless functions, and to the infrastructure- and runtime-configuration surface of the applications the program hosts, whether the program built the application itself or deploys it as a self-hosted third-party or COTS product. These baselines harden how a service or application is deployed and configured on its hosting platform, not how its code is written, which the Application focus area's code-level SDLC security controls govern where the program owns that code. Specifically, they disable unnecessary features and default public endpoints, strip sample content and unneeded management interfaces, and enforce secure default settings so each service and application starts from a known-hardened state. Provisioning bakes these settings in at deployment time, while catching a platform service or application that has since drifted off them is Configuration Policy Orchestration's job.

**NIST Control Mapping:**

- **CM-2 (partial):** covers secure defaults for managed platform services and application-hosting configuration. Partial because Secure Configurations and the other baseline outcomes claim CM-2 independently for their own scope.
- **CM-7 (partial):** disabling unneeded platform features, public endpoints, sample content, and management interfaces is least functionality at the platform layer. Partial alongside Secure Compute Baselines, with CM-7(1) review held by Unapproved Service Usage Monitoring and Alerting.
- **Declined:** CM-2(2) is inherited from Infrastructure-as-Code (IaC) Templates. CM-6(1) live conformance belongs to Platform Services and Application Configuration Monitoring.

**Deployment Type:**

- **Cloud:** Cloud Platform Services Secure Baselines covers managed platform, PaaS, and serverless services.
- **On-Premises, Hybrid, Air-Gapped/Isolated:** Secure Application Baselines also covers application deployments here, including self-hosted COTS products the program operates.
- **Cyber-Physical System (OT/ICS):** omitted, because Secure OT/Legacy Device Baselines covers OT and legacy devices.

**Affected Components:**

- **First-Party/Custom Application Code:** Secure Application Baselines fixes the hosting and runtime configuration of applications the program builds.
- **Self-Hosted Third-Party Application (COTS):** the same activity governs self-hosted COTS products, which share the same hosting configuration surface.
- **Serverless/Platform Service:** Cloud Platform Services Secure Baselines defines defaults for managed, serverless, integration, and messaging services.

**Security Impact:** Moderate, since a weakly configured platform service is still caught by Platform Services and Application Configuration Monitoring and sits behind the landing-zone and identity controls.

#### DI-3.4.1: Cloud Platform Services Secure Baselines

**Description:** Define and maintain the secure baseline configurations for the program's managed cloud platform services, namely PaaS offerings, serverless functions, and managed integration and messaging services, disabling unnecessary features and default public endpoints and enforcing least-privilege service settings and private connectivity, as the authoritative platform-service baselines.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** These baselines contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for managed platform services. This activity is cloud-only, unlike the outcome as a whole. Revise it as provider features and the adopted framework change.

#### DI-3.4.2: Secure Application Baselines

**Description:** Define and maintain the secure infrastructure- and runtime-configuration baseline for how applications are deployed on their hosting platform, covering hardened application-server, web-server, and runtime settings, disabled sample and default content, and restricted management interfaces, as the authoritative application-hosting baseline for both applications the program builds and self-hosted third-party or COTS applications it deploys and operates, distinct from the Application focus area's code-level security controls.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for application hosting. Its scope is deployment and runtime configuration, not code, which the Application focus area governs. It applies equally to self-hosted COTS products and across all four environments.

### DI-3.5: Secure OT/Legacy Device Baselines

**Description:** Secure OT/Legacy Device Baselines carries the same baseline-configuration discipline to operational-technology and legacy devices on the terms the equipment allows. These devices cannot be hardened against the generic CIS and STIG benchmarks the sibling baselines derive from, and many of them cannot be configured directly at all. Adopt the device vendor's own published hardening guidance as the baseline where a device can be configured, define a baseline of compensating controls around the devices that cannot, establish the approved firmware and patch level for each device model as a documented standard, and approve every change to these devices jointly with the operations authority. Build and maintain these baselines so the OT and legacy asset class starts from a known-good, vendor-appropriate posture that Configuration Policy Orchestration can monitor actual devices against, just as the compute, storage, platform-service, and application baselines do for reachable IT assets.

**NIST Control Mapping:**

- **CM-2 (partial):** covers vendor hardening, compensating-control, and firmware baselines for OT and legacy devices. Partial because the other baseline outcomes claim CM-2 independently. For a device that holds no configuration, the baseline is the required controls around it.
- **CM-3 (partial):** OT/ICS Change Approval reviews and approves changes to OT and legacy devices, the population Asset Lifecycle Change Control excludes. The Configuration Control Board holds the coordination clause.
- **CM-3(2) (partial):** OT/ICS Change Approval tests each change on a representative system or simulator where one exists. Asset Lifecycle Change Control and Network Centralization and Standardization hold the IT and network slices.
- **Declined:** CM-2(2) needs an automated mechanism these devices cannot host, which also keeps OT Baseline Configuration Drift Detection at CM-6 rather than CM-6(1). CM-7 is not claimed because the vendor guide is adopted wholesale. CM-8 stays with the discovery outcomes and Orphaned Resource Detection.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT and legacy equipment runs in these environments, and this is the one baseline outcome that covers OT.

**Affected Components:**

- **OT/ICS Device:** OT/ICS Vendor Hardening Guide Adoption hardens configurable devices, and Firmware Version and Patch-Level Baseline Tracking sets approved versions.
- **OT/ICS Zone-Conduit Segmentation (IEC 62443):** Compensating Control Baseline Definition requires network isolation, implemented by the Identity focus area's OT/Legacy Device Identity Controls.
- **OT/ICS Passive Network Monitoring:** the compensating baseline requires passive monitoring, implemented by OT/Legacy Passive Protocol-Aware Discovery.

**Security Impact:** Moderate, since segmentation and the compensating controls placed around OT and legacy equipment partly offset a device left at vendor defaults.

#### DI-3.5.1: OT/ICS Vendor Hardening Guide Adoption

**Description:** Adopt and document the OT and ICS device vendors' own published, device- and model-specific hardening guides as the authoritative secure baseline for each OT and legacy device that can be configured directly, in place of the generic CIS and STIG benchmarks the IT-asset baselines derive from, and record the adopted guides in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping for OT and legacy devices that can be hardened directly. Use the vendor's guide rather than a generic benchmark, which could disable functions the process depends on. Unconfigurable devices go to Compensating Control Baseline Definition.

#### DI-3.5.2: Compensating Control Baseline Definition

**Description:** Define and document the baseline of compensating controls required around each OT and legacy device that cannot be hardened or configured directly at all, namely network-layer isolation, gateway-based protection, and passive monitoring, to stand in for the device-level baseline the device itself cannot support, and record the baseline in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping for devices that cannot be hardened or modified. It documents the required controls around the device, drawing on OT/Legacy Passive Protocol-Aware Discovery and OT/Legacy Device Identity Controls rather than redefining them.

#### DI-3.5.3: Firmware Version and Patch-Level Baseline Tracking

**Description:** Establish and maintain the approved firmware version and patch level for each OT and legacy device model as a documented baseline, separate from applying the patches themselves, so downstream drift and compliance monitoring has a known-good version standard to check actual devices against, and record the baseline in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's CM-2 (partial) mapping, since the approved firmware level is a configuration baseline rather than a CM-8 concern. OT/ICS Vendor-Validated Patch Remediation applies updates toward this target. OT Baseline Configuration Drift Detection confirms devices reached it.

#### DI-3.5.4: OT/ICS Change Approval

**Description:** Route every proposed change to an OT or legacy device's configuration, firmware, or logic through review and documented approval jointly with the operations authority, test it on a representative system or simulator where one exists, and schedule it in an agreed maintenance window.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-3 (partial) and CM-3(2) (partial) mappings for OT and legacy devices. Escalate changes above the board's threshold to the Manage pillar's Configuration Control Board like any other change class. Apply vendor-validated firmware through OT/ICS Vendor-Validated Patch Remediation rather than duplicating its gate here.

## DI-4: Configuration Policy Orchestration

Configuration Policy Orchestration is where the static baselines that Baseline Configuration Standards defines, and that Asset Lifecycle's Secure Resource Provisioning applies at creation, become a continuously enforced posture rather than a one-time snapshot. It manages endpoint device compliance through a unified endpoint management platform, restricts and monitors for unnecessary or unapproved services, and watches every asset class's live configuration for drift away from its documented baseline. It also manages the vulnerability and patch lifecycle for everything that baseline covers. The response to drift depends on the asset. First, where an IT asset can be automatically remediated back to its baseline, this capability closes that loop directly. Second, where an OT or legacy device cannot be remediated the same way, it falls back to passive, read-only drift detection with human notification. Third, where a device cannot be patched at all, compensating controls, largely inherited from the Network and Environment focus area, substitute for the fix that is not possible. Ultimately, this is the capability that keeps "secure by default" from decaying into "secure at creation only."

### DI-4.1: Device Compliance

**Description:** Device Compliance manages the configuration compliance of the program's managed end-user devices, namely laptops, desktops, and mobile devices, through a unified endpoint management platform. It turns the end-user-device baselines that Baseline Configuration Standards defines and Secure Resource Provisioning applies into a continuously verified device posture. Determine and record whether personally-owned devices may connect to program systems at all, stand up the UEM/MDM platform and enroll every managed device under it, define what a compliant device is, scan enrolled devices against that definition, and remediate the ones that fall out of compliance, including issuing a dedicated travel configuration to devices bound for high-risk locations and checking them again on return. As the end-user-device arm of ongoing configuration enforcement, it covers the managed device fleet rather than the server, cloud, and platform-service configuration that later outcomes in this capability watch for drift.

**NIST Control Mapping:**

- **AC-19 (partial):** carried by Unified Endpoint Management and Compliance Remediation, which set mobile configuration requirements and authorize connections. Partial because mobile devices are a subset of the fleet, and the Identity focus area's conditional access enforces the outcome.
- **AC-19(5) (partial):** carried by Compliance Policy Definitions and Configuration Compliance Scanning, whose disk-encryption criterion expresses full-device encryption as a compliance state. Partial on the same grounds as AC-19.
- **AC-20 (partial):** carried by Personally-Owned Device (BYOD) Posture Determination, which sets terms for external systems, usually a documented prohibition. Partial because partner and contractor systems run through the Identity focus area, which with Network and Environment also enforces the decision.
- **AC-20(3) (partial):** cited only where the AO permits non-organizationally-owned devices under restrictions. Partial for AC-20's reason and because it applies only to a conditional allowance.
- **AC-20(1) (partial):** any AO exception admits a device only after its controls are verified and the approval recorded in the CMP. Partial for AC-20's reason, and exercised only when an exception exists.
- **AC-20(2) (partial):** the determination states whether program portable storage may be used on external systems. Partial because it also depends on the Governance focus area's Rules of Behavior and Acceptable Use Policy.
- **CM-2(7) (partial):** carried by High-Risk Travel Device Configuration, which issues minimal configurations for high-risk travel and inspects or reimages devices on return. Partial because the PSO decides which locations are high risk.
- **CM-6(1) (partial):** cited because UEM automatically applies, manages, and verifies device settings. Partial because this is the Device/Workstation share, independent of the server and cloud drift outcomes and Secure Resource Provisioning.
- **CM-6(2) (partial):** cited for Compliance Remediation's automated response to drifted or unauthorized device configuration.
- **Declined:** SC-28(1) stays with the Data focus area's Default Data at Rest Encryption, which holds the disk encryption itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the end-user fleet is managed through UEM wherever the program operates, with the platform running locally in an isolated enclave.
- **Cyber-Physical System (OT/ICS):** excluded, because OT and legacy monitoring is OT Baseline Configuration Drift Detection's.

**Affected Components:**

- **Managed Device (Laptop/Desktop):** the laptops and desktops enrolled in UEM and evaluated against the compliance policy.
- **Mobile Device:** the managed mobile fleet, the sole subject of the AC-19 and AC-19(5) claims.

**Security Impact:** Moderate, since end-user devices are still built from hardened images and watched by EDR when continuous posture checks are missing.

#### DI-4.1.1: Personally-Owned Device (BYOD) Posture Determination

**Description:** Decide whether personally-owned devices may connect to the program's systems and networks at all, starting from a posture of prohibition, and record that determination in the CMP together with any AO-approved exception, the systems and data it covers, and the conditions attached to it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-20 (partial) mapping and, for a conditional allowance, its AC-20(3) (partial) mapping. It also carries the outcome's AC-20(1) (partial) and AC-20(2) (partial) mappings. Record the determination explicitly, since a documented prohibition is assessable while silence is not. Write any AO exception with specific systems, data, and device conditions. Enforcement belongs to Identity conditional access and network admission controls.

#### DI-4.1.2: Unified Endpoint Management

**Description:** Stand up the unified endpoint management (UEM/MDM) platform and enroll the program's managed laptops, desktops, and mobile devices under it, establishing the platform that automatically applies and enforces device configuration policy across the enrolled fleet.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Extensive

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This platform is the substrate the outcome's CM-6(1) (partial) mapping rests on, enforcing Compliance Policy Definitions automatically. It also carries the outcome's AC-19 (partial) mapping alongside Compliance Remediation. Estimates are the heaviest in the capability because it is a new platform touching every user, enrolled in waves with an ongoing per-device subscription.

#### DI-4.1.3: Compliance Policy Definitions

**Description:** Define the compliance policy the UEM platform evaluates each managed device against, namely disk encryption enabled, passcode and screen-lock complexity, minimum OS and patch level, jailbreak or root status, and required security agents present, and document those compliance criteria in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** These definitions are the baseline the outcome's CM-6(1) (partial) mapping enforces, derived from Baseline Configuration Standards. The disk-encryption criterion is where the outcome's AC-19(5) (partial) mapping originates. Revise the policy as approved OS versions and device-security requirements change.

#### DI-4.1.4: Configuration Compliance Scanning

**Description:** Continuously evaluate every enrolled device against the defined compliance policy and flag each non-compliant device, so that drift away from the device baseline surfaces as an actionable compliance state rather than going unnoticed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the verification dimension of the outcome's CM-6(1) (partial) mapping and carries the verification half of the outcome's AC-19(5) (partial) mapping. The UEM platform evaluates each enrolled device against Compliance Policy Definitions automatically, and Compliance Remediation acts on what it flags.

#### DI-4.1.5: Compliance Remediation

**Description:** Remediate non-compliant devices automatically by re-pushing the required configuration, quarantine or block through conditional access any device that cannot be brought back into compliance until it is, and document the remediation actions and enforcement thresholds in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(2) (partial) mapping, since re-enforcing policy or cutting off access is CM-6(2)'s response to unauthorized changes. It also carries the enforcement half of the outcome's AC-19 (partial) mapping alongside Unified Endpoint Management. Conditional-access blocking runs through the Identity focus area, and the remediation thresholds and actions are documented in the CMP.

#### DI-4.1.6: High-Risk Travel Device Configuration

**Description:** Issue managed laptops and mobile devices traveling to locations the PSO designates as high risk with a dedicated, minimal travel configuration, inspect or reimage each device before it reconnects to program systems on return, and document the travel configuration and return procedure in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(7) (partial) mapping. Assume a device taken to a high-risk location was exposed, so it leaves with only what the trip needs and returns to a fresh image. Most programs use a pool of stripped-down loaner devices. The PSO supplies the high-risk location list and traveler briefing.

### DI-4.2: Policy Service Restrictions

**Description:** Policy Service Restrictions governs which network-facing and operating-system-level services, ports, and protocols may run on the program's assets, and the scope across which that restriction is enforced. Baseline Configuration Standards strips least functionality into each baseline image at build time, while this outcome maintains the ongoing policy for what may run across the live environment. As a result, the permitted-service set is a governed, enforceable standard rather than an implicit property of whatever a host was last imaged from. It is the policy layer the Unapproved Service Usage Monitoring and Alerting outcome checks live assets against.

**NIST Control Mapping:**

- **CM-7 (partial):** cited at the base for the ongoing, environment-wide policy on which services, ports, and protocols may run on live assets. Partial and independent of the definition-time CM-7 claims held by Secure Compute Baselines and Secure Platform Services and Application Baselines.
- **Declined:** CM-7(1) review belongs to Unapproved Service Usage Monitoring and Alerting, and CM-7(2) and CM-7(5) belong to Execution and Device Control.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the policy binds configurable IT assets wherever they run, with host-based and platform-native enforcement points.
- **Cyber-Physical System (OT/ICS):** excluded, because OT and legacy assets rely on vendor-hardening baselines and passive monitoring instead.

**Affected Components:**

- **Compute:** the servers, VMs, and container hosts whose service managers and host firewalls enforce the policy.
- **Device/Workstation:** end-user devices bound by the same standard and host-based enforcement.
- **Application/API:** application and platform-service listeners reached through designated platform service controls.

**Security Impact:** Moderate, because least functionality is already removed at image build time and host firewalls default-deny inbound traffic to whatever service remains.

#### DI-4.2.1: Service Restriction Policy Framework

**Description:** Define the program's service restriction policy, namely the permitted set of network-facing and operating-system-level services, ports, and protocols and the prohibited or nonsecure ones, and document it as the authoritative least-functionality standard in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This framework is the policy the outcome's CM-7 (partial) mapping rests on, derived from the Baseline Configuration Standards service sets. Unapproved Service Detection reviews live assets against it. Revise it as approved services, protocols, and mission needs change.

#### DI-4.2.2: Policy Scope and Enforcement

**Description:** Determine which asset classes and environments the service restriction policy binds to and which enforcement points apply it, namely host-based firewalls, service managers, and platform service controls, and document that scope and enforcement approach in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity completes the outcome's CM-7 (partial) mapping by fixing where the policy applies and through which enforcement mechanisms. Unapproved Service Usage Monitoring and Alerting reviews live assets against that scope. Revise it as the asset footprint and enforcement options change.

### DI-4.3: Unapproved Service Usage Monitoring and Alerting

**Description:** Unapproved Service Usage Monitoring and Alerting is the review-and-detection half of least functionality. It periodically examines the live environment for unnecessary, nonsecure, or unapproved services, ports, protocols, and software still running against the Policy Service Restrictions standard, then alerts on and routes those findings for disposition. This turns the permitted-service policy from a static document into a continuously checked posture, surfacing services that were never approved, were re-enabled after imaging, or have since become nonsecure. Thus, it catches least-functionality drift on live assets, complementing the baseline-time hardening the Baseline Configuration Standards outcomes perform.

**NIST Control Mapping:**

- **CM-7(1) (partial):** cited at the enhancement because reviewing the live environment for unnecessary or nonsecure functions is CM-7(1)'s subject. Partial because this outcome reviews, identifies, and alerts, while disabling flagged services runs through response and patch content. The Network and Environment and Application focus areas hold the other surfaces of this enhancement.
- **Declined:** CM-7(2) and CM-7(5) belong to Execution and Device Control.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the review runs against configurable IT assets wherever they are hosted, without needing an external service.
- **Cyber-Physical System (OT/ICS):** excluded, because OT and legacy unapproved activity is caught by passive protocol-aware monitoring.

**Affected Components:**

- **Compute:** the servers, VMs, and container hosts Unapproved Service Detection enumerates.
- **Device/Workstation:** end-user devices scanned for services and software outside the permitted set.
- **Application/API:** application and platform-service listeners found by the same enumeration and routed through Alert and Response Workflows.

**Security Impact:** Low, since it is the detective layer over a permitted-service policy already enforced at build time, by host firewalls, and by configuration drift monitoring.

#### DI-4.3.1: Unapproved Service Detection

**Description:** Periodically scan the live environment to enumerate running services, listening ports, and installed software on the program's assets and flag any that fall outside the service restriction policy as unnecessary, nonsecure, or unapproved.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the review-and-identify dimension of the outcome's CM-7(1) (partial) mapping. It scans services, ports, and software against the policy Policy Service Restrictions maintains, and Alert and Response Workflows acts on what it flags.

#### DI-4.3.2: Alert and Response Workflows

**Description:** Route the out-of-policy services Unapproved Service Detection flags into automated alerts and a defined response and disposition workflow, and document the severity thresholds and disposition steps in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alerting-and-routing dimension of the outcome's CM-7(1) (partial) mapping. It turns a flagged service into an owned disposition, while responders and remediation content perform the actual removal. Severity thresholds and disposition steps are documented in the CMP.

### DI-4.4: Compute Configuration Monitoring

**Description:** Compute Configuration Monitoring continuously verifies that the program's live compute assets still match the hardened baselines they were provisioned from, catching configuration drift on running virtual desktops, virtual machines, containers, and the orchestration platform before it becomes an exposure. Scan each compute asset against its documented Secure Compute Baseline on an ongoing basis, alert when a running configuration has diverged, and surface the fleet's compliance posture through a compute-configuration dashboard. As the compute-asset arm of ongoing configuration enforcement, it confirms that the compute baseline Secure Resource Provisioning applies at creation has not decayed afterward.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement because automated scanning of live compute against its baseline is CM-6(1)'s manage-and-verify function. Partial because it is the compute member of a joint claim with Secure Resource Provisioning, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring.
- **CM-6 (partial):** Compute Baseline Drift Detection and Alerting monitors live compute against its approved settings, the monitor-and-control clause for the compute estate.
- **Declined:** CM-2 stays with Secure Compute Baselines, and CM-7 stays with that capability and Unapproved Service Usage Monitoring and Alerting, since this outcome only measures against them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** compute assets are scanned locally wherever they run, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** excluded, because OT and legacy drift is handled passively by OT Baseline Configuration Drift Detection.

**Affected Components:**

- **Virtual Machine/Server, Container, Container Orchestration Control Plane, Virtual Desktop Infrastructure (VDI):** the compute form factors Secure Compute Baselines defines, as distinct from the end-user devices Device Compliance watches.
- **Application/API:** the hosted workloads whose runtime configuration is captured in the same drift scan.

**Security Impact:** Moderate, since drifted compute assets are still rebuilt from hardened golden images and watched for compromise by EDR and file integrity monitoring.

#### DI-4.4.1: Compute Baseline Drift Detection and Alerting

**Description:** Continuously scan the program's live virtual desktops, virtual machines, containers, and orchestration platform against their documented Secure Compute Baselines and raise an alert whenever a running asset's configuration has drifted from the baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) mapping and is where the verify dimension of its CM-6(1) (partial) mapping lands for compute. It scans the live fleet against the baseline Secure Compute Baselines maintains, and Compute Configuration Compliance Dashboard/Reporting tracks the drift.

#### DI-4.4.2: Compute Configuration Compliance Dashboard/Reporting

**Description:** Build and maintain a dashboard that surfaces the compute fleet's configuration-compliance posture, namely per-asset baseline conformance, open drift findings, and remediation status, as a single view for the PMO ISSE and asset owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** It reports the drift Compute Baseline Drift Detection and Alerting produces rather than scanning itself. It is Level 2 because the detection activity meets the mandatory obligation. Level of Effort is Low because it is a reporting view over existing findings.

### DI-4.5: Storage Configuration Monitoring

**Description:** Storage Configuration Monitoring keeps the program's cloud object storage, file storage, and managed database services measured against their secure baselines after provisioning. As a result, a bucket, share, or database instance reconfigured into a public or unlogged state is caught rather than silently exposed. Evaluate every storage and database service continuously, alert on any divergence from the non-exposed, access-logged default its documented Secure Storage Baseline sets, and carry the resulting compliance posture onto a dedicated dashboard. It is the storage-asset counterpart to the compute and platform-service drift monitoring in this capability, scoped to the storage and database service's own configuration surface rather than the data it holds.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement because continuous checking of live storage and database services against baseline is CM-6(1)'s manage-and-verify function. Partial as the storage member of the joint claim with Secure Resource Provisioning and the compute and platform monitoring outcomes.
- **CM-6 (partial):** Storage Baseline Drift Detection and Alerting monitors live storage and database services against their approved settings.
- **Declined:** CM-2 stays with Secure Storage Baselines, since this outcome only measures against it.

**Deployment Type:**

- **Cloud, Hybrid:** both activities target cloud-native storage and database services, mirroring Secure Storage Baselines.
- **On-Premises, Air-Gapped/Isolated:** excluded, because these activities cover cloud services only.
- **Cyber-Physical System (OT/ICS):** excluded, because the asset class does not apply to OT equipment.

**Affected Components:**

- **Database Service, Object/File Storage:** the managed databases, object stores, and file shares, scoped to exposure, isolation, and audit logging rather than encryption.

**Security Impact:** Moderate, since the secure storage baselines and encryption at rest still protect a repository whose drift goes unnoticed.

#### DI-4.5.1: Storage Baseline Drift Detection and Alerting

**Description:** Continuously scan the program's cloud object storage, file storage, and managed database services against their documented Secure Storage Baselines and alert whenever a service has drifted toward public exposure, lost network isolation, or had audit logging disabled.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) mapping and is where the verify dimension of its CM-6(1) (partial) mapping lands for storage and database services. It checks each service against the baseline Secure Storage Baselines maintains, excluding encryption. Storage Configuration Compliance Dashboard/Reporting surfaces the drift.

#### DI-4.5.2: Storage Configuration Compliance Dashboard/Reporting

**Description:** Build and maintain a dashboard that surfaces the configuration-compliance posture of the program's storage and database services, namely per-service baseline conformance, public-exposure and logging findings, and remediation status, as a single view for the PMO ISSE and service owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** It reports the findings Storage Baseline Drift Detection and Alerting produces rather than scanning itself. It is Level 2 because the detection activity carries the mandatory verify obligation.

### DI-4.6: Platform Services and Application Configuration Monitoring

**Description:** Platform Services and Application Configuration Monitoring watches the program's managed platform services, PaaS and serverless offerings, and application-hosting configuration for drift from the secure baselines they were deployed with. A re-enabled public endpoint or a loosened platform-service setting therefore surfaces as a finding rather than an unnoticed weakness. Evaluate each platform service and application-hosting configuration continuously against its documented Secure Platform Services and Application Baseline, alert the moment a live configuration drifts off it, and feed the results to a platform and application configuration dashboard for the PMO ISSE and service owners. This outcome covers the platform-service and application-hosting slice of ongoing configuration enforcement, complementing rather than duplicating the Application focus area's code-level SDLC controls.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement because automated evaluation of live platform and hosting configuration against baseline is CM-6(1)'s manage-and-verify function. Partial as the platform member of the joint claim with Secure Resource Provisioning and the compute and storage monitoring outcomes.
- **CM-6 (partial):** Platform/Application Baseline Drift Detection and Alerting monitors live platform and hosting configuration against its approved settings.
- **Declined:** CM-2 and CM-7 stay with Secure Platform Services and Application Baselines and Unapproved Service Usage Monitoring and Alerting, since this outcome only evaluates against them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** platform services and hosting configuration are evaluated wherever the program hosts them, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** excluded, because OT drift is owned by OT Baseline Configuration Drift Detection.

**Affected Components:**

- **Serverless/Platform Service:** the managed, PaaS, and serverless services whose defaults Secure Platform Services and Application Baselines sets.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the hosting and runtime configuration of program and COTS applications, not the code itself.

**Security Impact:** Moderate, since the platform-service baselines and the identity and network boundary still constrain a service whose drift goes unnoticed.

#### DI-4.6.1: Platform/Application Baseline Drift Detection and Alerting

**Description:** Continuously scan the program's managed platform services, PaaS and serverless offerings, and application-hosting configuration against their documented Secure Platform Services and Application Baselines and alert whenever a live configuration has drifted, such as a re-enabled public endpoint or a loosened platform-service setting.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) mapping and is where the verify dimension of its CM-6(1) (partial) mapping lands for platform services and application hosting. It checks against the baseline Secure Platform Services and Application Baselines maintains, excluding application code. Platform/Application Configuration Compliance Dashboard/Reporting surfaces the drift.

#### DI-4.6.2: Platform/Application Configuration Compliance Dashboard/Reporting

**Description:** Build and maintain a dashboard that surfaces the configuration-compliance posture of the program's platform services and application-hosting configuration, namely per-service baseline conformance, open drift findings, and remediation status, as a single view for the PMO ISSE and service owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** It reports the drift Platform/Application Baseline Drift Detection and Alerting produces rather than scanning itself. It is Level 2 because the detection activity meets the mandatory obligation. Level of Effort is Low, matching the compute and storage dashboards.

### DI-4.7: OT Baseline Configuration Drift Detection

**Description:** OT Baseline Configuration Drift Detection is the OT and legacy counterpart to the compute, storage, and platform-service drift monitoring in this capability. It covers the one asset class the active, agent-based monitoring outcomes deliberately exclude, and it is limited to passive, read-only observation because non-agentable OT and legacy devices cannot be actively scanned or automatically remediated. Passively capture each device's live configuration state from the network, compare it against the vendor-hardening and compensating-control baselines Secure OT/Legacy Device Baselines documents, and alert a human operator on drift without ever remediating automatically, drawing on the passive network monitoring Asset Management already established rather than new collection on the devices themselves. The drift signal is also how the program confirms that a device actually reached its approved firmware level after a vendor-validated patch's maintenance window, since no agent on the device reports that result.

**NIST Control Mapping:**

- **CM-6 (partial):** cited at the base because non-agentable OT devices can only be passively observed, never automatically configured, so CM-6(1) would overclaim. Partial and independent, not joined to the CM-6(1) joint claim of the IT monitoring outcomes.
- **Declined:** CM-6(1) is not claimed, for the automated-management reason above.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT and legacy equipment runs in these environments, matching Secure OT/Legacy Device Baselines.
- **Cloud, Hybrid:** omitted, because this asset class is not cloud-hosted.

**Affected Components:**

- **OT/ICS Device:** the OT and legacy devices compared against Secure OT/Legacy Device Baselines.
- **OT/ICS Passive Network Monitoring:** the passive collection OT/Legacy Passive Protocol-Aware Discovery already stood up, reused here.

**Security Impact:** Low, since passive observation only alerts, and segmentation, window-bound maintenance access, and passive network monitoring already contain an OT device whose configuration has drifted.

#### DI-4.7.1: Passive Configuration State Capture

**Description:** Passively capture the live configuration state of the program's OT and legacy devices from the network through the passive protocol-aware monitoring that OT/Legacy Passive Protocol-Aware Discovery already established under Asset Management, without installing agents on or actively scanning the devices.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the observe dimension of the outcome's CM-6 (partial) mapping. It reuses the passive collection from OT/Legacy Passive Protocol-Aware Discovery. It stays strictly read-only, never probing or writing to devices.

#### DI-4.7.2: Drift Alerting and Operator Notification

**Description:** Compare each OT and legacy device's captured configuration state against its documented Secure OT/Legacy Device Baseline and, on detecting drift, raise an alert that notifies a human operator for disposition rather than remediating the device automatically.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the verify dimension of the outcome's CM-6 (partial) mapping. It compares captured state against Secure OT/Legacy Device Baselines and alerts a human operator, never pushing configuration back. That lack of automated response is why the outcome claims CM-6 rather than CM-6(1).

### DI-4.8: Vulnerability and Patch Management

**Description:** Vulnerability and Patch Management is the flaw-remediation counterpart to the configuration-drift monitoring before it in this capability, governing the vulnerability and patch lifecycle across the compute, storage, platform-service, endpoint, network-infrastructure, and patchable OT and ICS asset classes. It decides how fast flaws must be remediated, how discovered vulnerabilities are prioritized, when a fix must also be checked for signs of prior compromise, how an update is proven safe before installation and backed out when it is not, how remediation status is tracked, and how un-remediable flaws are formally risk-accepted. Set the remediation service-level policy and risk-based prioritization criteria, establish the pilot rings and rollback path a patch advances through, define the vendor-validated remediation path for the OT and ICS devices that can accept an update at all, deploy updates through an automated patch-management mechanism, track and report patch compliance against that policy, ingest the mandatory security directives issued to the program and track compliance against their own deadlines, and run the exception workflow for vulnerabilities that cannot be remediated on the standard schedule. This outcome owns the governance, deployment, and tracking of that lifecycle for infrastructure and platform flaws, consuming the findings of the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security) rather than scanning itself, and it leaves flaws in code the program writes to the Application focus area's own SAST/DAST testing and remediation SLAs, while a CVE in a self-hosted third-party or COTS product's own code stays here because the vendor's security patch is a vendor-issued update just like an OS or firmware patch and SAST and DAST only ever scan code the program authored.

**NIST Control Mapping:**

- **SI-2 (partial):** Patch/Vulnerability Remediation SLA Policy sets the remediation time period, and this outcome owns identify, report, policy, and tracking. Partial because Patch Testing, Staged Rollout, and Rollback tests before install, and Patching and Updates and OT/ICS Vendor-Validated Patch Remediation apply the fix, all tracked jointly.
- **SI-2(2) (full):** cited for Patch Compliance Tracking and Reporting, which automatically determines whether updates are installed.
- **SI-2(3) (partial):** the same SLA policy sets the tiered benchmarks for corrective action that this enhancement names, partial on the same basis as the SI-2 base.
- **SI-5 (partial):** carried by IAVM/Security Directive Intake and Compliance Tracking, which implements external alerts and directives within their own time frames. Partial because internal alert generation belongs to the Operate pillar.
- **RA-5 (partial):** claimed only for Risk-Based Prioritization Criteria, which ranks findings by organizational risk. Partial because scanning belongs to the Vulnerability Scanning activity in Endpoint Security.
- **RA-7 (partial):** carried by Exception and Risk Acceptance Workflow, which formally accepts the risk of a vulnerability that cannot meet the SLA. Partial because Unpatchable/Legacy Asset Compensating Controls holds the mitigate-in-place slice.
- **CM-2(3) (partial):** carried by Patch Testing, Staged Rollout, and Rollback for retaining prior known-good versions so a backout is possible. Partial because other focus areas hold the build-artifact, model-artifact, and controller-logic slices.
- **Declined:** SI-5(1) needs an automated broadcast, not analyst intake. CM-3 is not re-claimed because network device patches go through Network Resource Configuration Governance, though this outcome still sets their SLA.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the remediation lifecycle applies across the agentable IT estate wherever it is hosted.
- **Cyber-Physical System (OT/ICS):** included only for OT/ICS Vendor-Validated Patch Remediation, which patches vendor-supported OT devices in maintenance windows. Unpatchable devices fall to Unpatchable/Legacy Asset Compensating Controls.
- **Air-Gapped/Isolated:** included, but Patching and Updates needs an internal repository fed by governed offline transfer. Without one, record the patch latency in the risk-acceptance record.

**Affected Components:**

- **Compute, Device/Workstation:** the endpoints and hosts Patching and Updates deploys OS, application, and firmware updates to.
- **Storage/Database:** storage and database services whose vendor updates follow the same lifecycle.
- **Self-Hosted Third-Party Application (COTS):** self-hosted COTS products, such as Confluence or Jira, whose vendor patches follow the same lifecycle.
- **Network Infrastructure:** network devices whose SLA this outcome sets, though updates go through Network Resource Configuration Governance.
- **Industrial Controller/SCADA:** the patchable OT and ICS devices OT/ICS Vendor-Validated Patch Remediation updates.

**Security Impact:** High

#### DI-4.8.1: Patch/Vulnerability Remediation SLA Policy

**Description:** Define the program's remediation service-level policy, namely the maximum time allowed to remediate a flaw in each remediation tier Risk-Based Prioritization Criteria assigns, measured from discovery or the flaw's addition to the CISA Known Exploited Vulnerabilities catalog, whichever comes first, together with the forensic triage that tier requires, and document it as the authoritative remediation-timeframe standard in the vulnerability and patch management plan (VPMP).

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-2 (partial) and SI-2(3) (partial) mappings, setting the remediation period as tiered benchmarks. Recompute a deadline when its inputs change, since removing public exposure lengthens it and a new KEV listing shortens it. For a known exploited flaw that gives total control, require a check for prior compromise alongside the fix, and hand any sign of it to Incident-Scoped Log Analysis and Investigation. An IAVM or KEV due date earlier than the internal tier still governs, as IAVM/Security Directive Intake and Compliance Tracking does for IAVA, IAVB, and IAVT directives.

#### DI-4.8.2: Risk-Based Prioritization Criteria

**Description:** Define the decision criteria that place each discovered vulnerability in a remediation tier from four yes-or-no inputs, namely whether the asset is publicly exposed, whether the flaw is in the CISA Known Exploited Vulnerabilities catalog, whether an adversary can automate its exploitation, and whether exploitation gives total rather than partial control, adjusted by the asset's mission criticality tag, and document the criteria and the tier each combination maps to in the VPMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping for prioritization, while scanning belongs to the Vulnerability Scanning activity. Model the decision on CISA BOD 26-04, which binds civilian agencies but not national security systems, and take the automation and impact values from CISA Vulnrichment, mirrored in the enclave where isolated. Read exposure and criticality from the Tagging Framework, and let a mission-critical asset move up a tier, since the directive weighs no mission impact. Use CVSS and EPSS only to order findings within a tier.

#### DI-4.8.3: Patch Testing, Staged Rollout, and Rollback

**Description:** Designate the pilot and canary population a patch is released to first, sequence the rollout rings it advances through as it proves stable, specify the backout procedure and the prior known-good image or configuration version each ring can be restored from, and document the rings, promotion criteria, and rollback triggers in the VPMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the test-before-install slice of the outcome's SI-2 (partial) mapping and the CM-2(3) (partial) mapping for retained prior versions. Design the pilot ring to represent the estate rather than whoever volunteers, and state promotion criteria. Set the retention depth so a backout is actually executable. Document a deviation path for KEV-listed vulnerabilities under active exploitation.

#### DI-4.8.4: Patching and Updates

**Description:** Deploy and apply security patches and updates to managed endpoints and compute hosts through an automated patch-management mechanism, covering system and device firmware, including UEFI/BIOS, TPM firmware, baseboard management controller firmware, and device and option-ROM firmware, alongside operating-system and application updates and vendor-issued updates for the program's self-hosted third-party and COTS applications, and correct the identified flaws within the remediation SLAs the vulnerability and patch management plan (VPMP) sets.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-2 (partial) mapping as the dimension that actually applies the patch. It executes the tested rings within the SLAs set in the VPMP, which is why it cites the base rather than SI-2(5). Include system, TPM, BMC, and option-ROM firmware, plus self-hosted COTS vendor packages. In an air-gapped enclave, run against an internal repository fed by governed offline transfer.

#### DI-4.8.5: OT/ICS Vendor-Validated Patch Remediation

**Description:** Apply firmware and software updates to the OT and ICS devices that can accept them only after the ICS product vendor has validated the update for that specific device model and configuration, schedule the application into a coordinated maintenance window, re-validate device and process operation before the window closes, and document the vendor-validation requirement and window coordination in the VPMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the correct dimension of the outcome's SI-2 (partial) mapping for patchable OT and ICS devices. The gate is the ICS product vendor's approval of the update for that model. Plan windows through Maintenance Window Scheduling and Change Coordination, target the level Firmware Version and Patch-Level Baseline Tracking documents, and confirm it with OT Baseline Configuration Drift Detection. Devices with no fix go to Unpatchable/Legacy Asset Compensating Controls.

#### DI-4.8.6: Patch Compliance Tracking and Reporting

**Description:** Track and report each asset class's patch-compliance status against the remediation SLAs by consuming vulnerability scan and patch-status data, surfacing which components are within or past their remediation deadline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-2(2) (full) mapping by automatically determining whether updates are installed. It measures Vulnerability Scanning findings against the SLAs Patch/Vulnerability Remediation SLA Policy sets, without scanning or patching itself.

#### DI-4.8.7: Exception and Risk Acceptance Workflow

**Description:** Establish the workflow for formally accepting the risk of a vulnerability or missing patch that cannot be remediated within the standard SLA, capturing the justification, compensating controls, approval authority, and review date, and document it in the VPMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping, formally accepting the risk of flaws that cannot meet the SLA. It ties to Unpatchable/Legacy Asset Compensating Controls where controls offset the accepted risk. It is event-driven because acceptance is raised per flaw or asset.

#### DI-4.8.8: IAVM/Security Directive Intake and Compliance Tracking

**Description:** Establish the channel that receives the Information Assurance Vulnerability Management alerts and security directives issued to the program, such as IAVA, IAVB, and IAVT notices and the equivalent tasking orders, determines which of the program's assets each applies to, and tracks remediation against the directive's own mandated compliance date rather than the program's remediation SLA, and document the intake channel and compliance-tracking procedure in the VPMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-5 (partial) mapping, implementing external directives within their own time frames. It is partial because internal alerts and noncompliance notification run through the Operate pillar. SI-5(1) is not claimed because intake is analyst-performed. Track directives separately from scan findings, and route unmeetable dates through Exception and Risk Acceptance Workflow.

### DI-4.9: Unpatchable/Legacy Asset Compensating Controls

**Description:** Unpatchable/Legacy Asset Compensating Controls is the terminal disposition for any asset that cannot receive a security patch at all, such as an OT or legacy device, an IT system past end-of-life, an unsupported operating-system version, or a legacy application. For these assets the standard remediation SLA can never be met, because no fix exists to apply. Wrap each one in compensating controls that lower its exploitability in place of the patch it cannot take, namely segmentation and isolation to constrain its network reachability, IPS/WAF-based virtual patching to shield its known vulnerabilities, and enhanced monitoring that watches it more closely than a patchable asset. The two network-facing responses are largely inherited from the Network and Environment focus area rather than reinvented here, while this outcome owns the risk-response decision to apply them and the heightened monitoring that compensates for the unfixable exposure.

**NIST Control Mapping:**

- **RA-7 (partial):** cited at the base for the mitigate-in-place slice of risk response for un-remediable flaws. Partial because Exception and Risk Acceptance Workflow holds the formal acceptance slice, which this outcome's compensating controls offset.
- **SI-4 (partial):** claimed for Enhanced Monitoring for Unpatchable Assets, a general elevation of monitoring on these assets. Partial because the program-wide monitoring apparatus lives in the Operate pillar's Detection focus area.
- **Declined:** SC-7 and the IPS and WAF controls belong to the Network and Environment focus area, which these activities inherit. SA-22 belongs to End-of-Life and End-of-Support Refresh Planning, which keeps assets from arriving here unplanned.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an asset can become unpatchable in any environment, and isolation, shielding, and monitoring apply wherever it runs.
- **Cyber-Physical System (OT/ICS):** included because unpatchable assets concentrate in OT, while patchable OT devices go through OT/ICS Vendor-Validated Patch Remediation. Virtual Patching applies more narrowly, as its guidance notes.

**Affected Components:**

- **Compute, Device/Workstation, Application/API:** unpatchable IT assets, such as end-of-life systems and unsupported OS versions, wrapped in compensating controls.
- **OT/ICS Device:** unpatchable OT devices, which also draw baselines and drift monitoring from the OT-specific outcomes.
- **Segmentation Policy, OT/ICS Zone-Conduit Segmentation (IEC 62443):** the Network and Environment focus area's segmentation machinery that Network Segmentation and Isolation Enforcement uses as the mandatory floor.
- **Web Application Firewall, Intrusion Detection/Prevention System (IDPS):** the inherited inspection apparatus on which Virtual Patching maintains signatures.

**Security Impact:** High

#### DI-4.9.1: Network Segmentation and Isolation Enforcement

**Description:** Constrain each unpatchable asset's network reachability by placing it behind the Network and Environment focus area's segmentation and isolation controls, namely dedicated zones and conduits and restrictive allow/deny rules, so a flaw that cannot be fixed cannot be reached from outside the asset's enforced boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. It places an unpatchable asset behind the Network and Environment focus area's segmentation controls, so the outcome claims no SC-7 of its own. It is the mandatory floor of this outcome's response and applies to every unpatchable asset.

#### DI-4.9.2: Virtual Patching

**Description:** Shield the unpatchable asset's known vulnerabilities in transit by deploying the Network and Environment focus area's IPS and WAF signatures to block or neutralize exploit traffic targeting those flaws, standing in for the code-level fix the asset cannot receive.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity maintains virtual patches on the Network and Environment focus area's WAF and IDPS, so the outcome claims no SI-3 or boundary control for it. It is Level 2 because it layers above the isolation floor. It applies less to air-gapped assets and non-IP OT protocols with no inspection point.

#### DI-4.9.3: Enhanced Monitoring for Unpatchable Assets

**Description:** Subject each unpatchable asset to heightened monitoring beyond the fleet baseline, namely tighter alert thresholds, closer traffic and behavior scrutiny, and priority triage, so attempted exploitation of the unfixable flaw is detected quickly even though no patch can prevent it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping, raising monitoring on assets that cannot be fixed. It uses the Operate pillar's Detection apparatus rather than a separate stack. It applies across every environment, including air-gapped and OT.

## DI-5: Endpoint Security

Endpoint Security is the active defense layer that runs on the device itself. While Configuration Policy Orchestration keeps a device's configuration matched to its baseline, this capability defends the device against compromise whether or not that baseline holds, and it detects and responds when it does not. It spans three tiers. First, the preventive tier blocks known attack techniques before they succeed through three outcomes. Execution and Device Control restricts what code may run and what peripherals may attach, Malicious Code Protection blocks malicious code on the paths by which it reaches or executes on the device, and Host Hardening and Integrity Protection defends the running host, the security agent itself, and the host's own inbound network boundary. Second, Endpoint Detection instruments the device to surface what protection alone misses, through vulnerability scanning, file integrity monitoring, EDR telemetry, and threat hunting. Third, Endpoint Response gives the security organization the tools to act on those findings directly on the affected device, without waiting for a broader incident response to mobilize. This capability owns the endpoint agent's own mechanisms, while the Operate pillar's Response focus area owns the process that decides when and how those mechanisms are triggered.

### DI-5.1: Execution and Device Control

**Description:** Execution and Device Control determines what code may run on a managed endpoint and what peripherals may attach to it. Configure the EPP's attack-surface-reduction rules and a deny-by-default application allowlist so only authorized executables, scripts, and installers execute, and allow only approved browser and development tool extensions. Additionally, restrict which removable media and peripheral device classes may connect and move data on the managed endpoint and compute fleet. Here, the runtime program-execution prevention and software allowlisting that the compute and platform-service baselines defer downstream are actually enforced.

**NIST Control Mapping:**

- **CM-7(2) (partial):** Attack Surface Reduction's rule-based blocking of high-risk execution vectors is program-execution prevention. Partial because it covers the agentable endpoint and compute fleet rather than all of least functionality.
- **CM-7(5) (partial):** Application Control's deny-by-default allowlist is this enhancement's method, partial for the same agentable-fleet scope. With CM-7(2), it fulfills what Secure Compute Baselines defers here.
- **MP-7 (partial):** Device Control's restriction on removable media, cited at the base and partial for the EPP-enforced slice rather than all media handling.
- **SC-41 (partial):** Device Control's logical restriction of USB, Bluetooth, and other I/O ports. Partial because it does not cover physical port removal.
- **CM-11 (full):** carried by Application Control, whose allowlist blocks unapproved installs, and by Browser and Development Tool Extension Control for the extensions those allowlists cannot see. The Governance focus area's Rules of Behavior and Acceptable Use Policy states the user policy.
- **SC-18 (partial):** carried by Application Control and Attack Surface Reduction, which define allowed scripts and block macro and obfuscated-script vectors. Partial because the Application focus area covers mobile code the program's own applications serve.
- **SC-15 (full):** carried by Collaborative Computing Device Control, which blocks remote activation of cameras and microphones and shows when they are in use.
- **Declined:** the CM-7 base and CM-7(1) stay with the baseline outcomes and Unapproved Service Usage Monitoring and Alerting.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the EPP controls are enforced on the managed endpoint and compute fleet wherever it runs.
- **Air-Gapped/Isolated:** applies without qualification, since every policy here is evaluated locally on the host.
- **Cyber-Physical System (OT/ICS):** omitted, because non-agentable OT assets rely on Unpatchable/Legacy Asset Compensating Controls.

**Affected Components:**

- **Device/Workstation:** the managed end-user devices where the rules, allowlist, and device restrictions are enforced.
- **Virtual Machine/Server:** the compute hosts running the same EPP agent.

**Security Impact:** High

#### DI-5.1.1: Attack Surface Reduction

**Description:** Configure the EPP's attack-surface-reduction rules to block common execution-based attack vectors before they run on the endpoint, namely Office applications spawning child processes, obfuscated or macro-launched scripts, credential-theft attempts against LSASS, and executable content launched from email or removable media.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-7(2) (partial) mapping and part of its SC-18 (partial) mapping, blocking high-risk vectors such as macro-launched and obfuscated scripts. With Application Control, it fulfills the forward reference from Secure Compute Baselines. It complements Malicious Code Protection without claiming SI-3.

#### DI-5.1.2: Device Control

**Description:** Restrict which removable media and peripheral device classes, namely USB mass storage, Bluetooth, and other portable I/O devices, may connect to and transfer data on managed endpoints, blocking or read-only-restricting unauthorized devices per policy, and document the permitted device classes and exception process in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MP-7 (partial) and SC-41 (partial) mappings, for removable media and peripheral ports respectively. Both are partial because they cover the logical, EPP-enforced slice. Document the permitted device classes and exception process in the CMP.

#### DI-5.1.3: Application Control

**Description:** Enforce application allowlisting on managed endpoints so that only explicitly authorized executables, scripts, and installers may run under a deny-by-default, permit-by-exception policy, and document the allowlist and its exception process in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Extensive

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's CM-7(5) (partial) mapping and its SC-18 (partial) mapping, since an allowlist of scripts defines acceptable mobile code. Document the allowlist and exception process in the CMP. Effort is Extensive and Long-term because every business unit's software must be adjudicated, the policy run in audit mode first, and an exception path staffed indefinitely.

#### DI-5.1.4: Collaborative Computing Device Control

**Description:** Prohibit remote activation of cameras, microphones, and other collaborative computing devices, provide users an explicit indication when one is in use, and disable or physically remove them on endpoints used in spaces where they are not permitted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-15 (full) mapping. In classified spaces, procure endpoints without cameras and microphones or disable them in firmware, since an indicator light is not enough. The PSO decides what may enter a secure space.

#### DI-5.1.5: Browser and Development Tool Extension Control

**Description:** Allow managed endpoints to install only approved browser and development tool extensions, blocking all others through managed policy, and document the allowlist and its approval process in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's CM-7(5) (partial) and CM-11 (full) mappings for code that runs inside a browser or development environment, which the executable allowlist does not see. The DISA browser STIGs already require an extension allowlist. Record each approved extension in the authoritative inventory against the browsers or development environments it runs in, and review it again when its publisher or requested permissions change.

### DI-5.2: Malicious Code Protection

**Description:** Malicious Code Protection is the endpoint's anti-malware layer, blocking known and novel malicious code on each path by which it reaches or executes on a device. Deploy the EPP's behavioral and heuristic engine across the managed endpoint and compute fleet as the mandatory floor. Then layer the narrower path-specific protections above it, namely controlled folder access against unauthorized encryption, host-level blocking of malicious network destinations and web content, runtime protection sensors on the containers and cloud workloads a conventional endpoint agent cannot be installed on, and scanning of the files users upload into applications. It is the block-before-execution floor that Endpoint Detection instruments behind and Endpoint Response acts through.

**NIST Control Mapping:**

- **SI-3 (partial):** shared across six activities, each blocking a different malicious-code path, from the core behavioral engine to CWPP for workloads and scanning of uploaded files. Partial and cited at the base because no SI-3 enhancement fits these preventive mechanisms more precisely.
- **Declined:** Network Protection and Web Protection claim no SC-7, which belongs to the Network and Environment focus area. Host-boundary SC-7(12) sits in Host Hardening and Integrity Protection.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the anti-malware engine and its protections run across the managed fleet wherever it runs.
- **Air-Gapped/Isolated:** included, but Network Protection, Web Protection, and Behavioral Anti-Malware need an on-premises management plane and governed offline transfer of definitions and reputation data. Without it, record the residual gap in the risk-acceptance record.
- **Cyber-Physical System (OT/ICS):** omitted, because non-agentable OT assets rely on Unpatchable/Legacy Asset Compensating Controls.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable fleet where the anti-malware engine and host protections run.
- **Container:** the containers and cloud workloads that CWPP sensors reach where a conventional agent cannot be installed.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the applications whose upload paths Application Upload Scanning inspects.
- **Object/File Storage:** the stores where an application keeps uploaded files, which Application Upload Scanning keeps clean.

**Security Impact:** Moderate, since deny-by-default application control and EDR detection and response provide substantial coverage against malicious code the anti-malware layer misses.

#### DI-5.2.1: Behavioral Anti-Malware

**Description:** Deploy and enable the EPP's behavioral and heuristic anti-malware engine across managed endpoints and compute hosts to detect and block known and novel malicious code at execution based on file signatures, runtime behavior, and machine-learning models.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This engine is the core of the outcome's SI-3 mapping and the mandatory floor the other four slices layer above. SI-3 is cited at the base and partial because the five activities share it. Recurring cost is Moderate because of the per-endpoint subscription.

#### DI-5.2.2: Ransomware-Protected Folders

**Description:** Enable controlled folder access on managed endpoints so that only trusted, authorized processes may modify designated protected directories, blocking ransomware and other unauthorized processes from encrypting or altering their contents.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping, letting only trusted processes modify protected folders as a targeted ransomware defense. It is Level 2 because it layers above the mandatory anti-malware floor.

#### DI-5.2.3: Network Protection

**Description:** Enable host-level network protection on the endpoint to block outbound connections to known-malicious IP addresses and focus areas using reputation and threat-intelligence sources, cutting off command-and-control callbacks and malicious downloads at the device before they complete.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping by blocking host connections to malicious IPs and domains. It claims no SC-7, since boundary control belongs to the Network and Environment focus area. It is Level 2 as a reputation layer above the anti-malware floor.

#### DI-5.2.4: Web Protection

**Description:** Enable web protection on the endpoint to block access to known-malicious and phishing URLs and unwanted web content at the browser and network layer, preventing users from reaching sites that deliver malware or harvest credentials.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping, blocking malicious and phishing URLs at the browser layer while Network Protection works at the connection layer. Like Network Protection, it claims no SC-7. It is Level 2 above the anti-malware floor.

#### DI-5.2.5: Container/Workload Runtime Protection (CWPP)

**Description:** Deploy cloud workload protection platform sensors across the program's containers, container hosts, and cloud compute workloads so that malicious processes, container escapes, privilege-escalation attempts, and execution of binaries absent from the deployed image are detected and blocked on the workload itself.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping as its container and cloud-workload slice. Image-immutability enforcement falls under Application Control's existing CM-7(5) claim. Image scanning belongs to the Application focus area and Vulnerability Scanning, so no RA-5 is claimed. It is Level 2 because Behavioral Anti-Malware meets the floor.

#### DI-5.2.6: Application Upload Scanning

**Description:** Scan every file a user uploads into an application with the program's anti-malware engine before the application stores or serves it, and replace or quarantine an infected file and notify its uploader and the application's administrators.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping as the application-content slice, an entry point the endpoint agent never sees because the uploaded file is stored and not executed on the server. Every user who downloads the file is exposed to it, so scan on upload rather than on download. Prefer an engine the program already runs, connected through the application's own scanning hook or an ICAP service, and keep its signatures on the same update path as the rest of the fleet. It is Level 2 because Behavioral Anti-Malware still inspects the file on each downloading endpoint.

### DI-5.3: Host Hardening and Integrity Protection

**Description:** Host Hardening and Integrity Protection defends the running host, and the security tooling installed on it, against an adversary who is already executing code there. Enable the EPP's memory-corruption exploit mitigations and its tamper-protection controls across the agentable endpoint and compute fleet, and enforce a default-deny inbound host-firewall ruleset on endpoints, servers, and mobile devices. These controls keep the rest of the preventive tier enforceable, since an agent that can be trivially disabled leaves every other preventive control on the device unenforced.

**NIST Control Mapping:**

- **SC-7(12) (partial):** Host Firewalls enforces default-deny inbound rules on endpoints, servers, and mobile devices, which is what SC-7(12) was written for. Partial for the host slice, leaving perimeter SC-7 to the Network and Environment focus area.
- **SI-7 (partial):** Tamper Protection keeps the EPP/EDR agent from being disabled or altered. Partial because External Runtime Service and Client-Side Code Governance holds another base slice, and Endpoint Detection holds the SI-7 enhancements.
- **SI-16 (partial):** Exploit Protection enforces DEP, ASLR, and control-flow guard on the agentable fleet. Partial as the enforcement half, tracked with the Application focus area's Secure Coding Standards and Build Hardening.
- **SC-3 (full):** carried by Security Function Isolation, which isolates a host's security functions from its other functions.
- **SC-39 (partial):** the hardened operating systems on the agentable fleet run each process in its own address space, and Exploit Protection keeps that separation from being bypassed. Ephemeral/Isolated Build Environments and the AI training and serving environments hold other slices.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** exploit mitigations, tamper protection, and host firewalls run on the agentable fleet wherever it runs.
- **Air-Gapped/Isolated:** applies without qualification, since all three are enforced locally from in-enclave configuration.
- **Cyber-Physical System (OT/ICS):** omitted, because non-agentable OT assets rely on Unpatchable/Legacy Asset Compensating Controls.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable endpoint and compute fleet on which all three activities operate.

**Security Impact:** Moderate, because it is a defense-in-depth layer behind application control, anti-malware, and EDR against an adversary already executing on the host.

#### DI-5.3.1: Exploit Protection

**Description:** Enable the EPP's exploit-protection mitigations on managed endpoints and compute hosts, namely data execution prevention, address space layout randomization, and control-flow guard, to keep memory-corruption exploitation techniques from succeeding against running processes.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-16 mapping through DEP, ASLR, and control-flow guard, and its SC-39 (partial) mapping. The SI-16 claim is partial because it excludes OT and legacy assets, and the Application focus area's Compiler and Linker Hardening Flag Enforcement holds the build half. It is Level 1 as a baseline defensive floor.

#### DI-5.3.2: Tamper Protection

**Description:** Enable the EPP/EDR agent's tamper-protection controls so that its processes, services, drivers, registry keys, and configuration cannot be disabled, uninstalled, or modified by malware or an unauthorized user, and restrict any change to authenticated management channels.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7 mapping by keeping the EPP/EDR agent's processes, drivers, and configuration from being disabled or altered. It is partial because it covers only the agent's own integrity. It is Level 1 because a disabled agent leaves every other endpoint control unenforced.

#### DI-5.3.3: Host Firewalls

**Description:** Configure and enforce host-based firewall rulesets on managed endpoints, servers, and mobile devices under a default-deny inbound posture, permitting only the ports and services the service restriction policy authorizes, and document the host-firewall rule baseline in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(12) mapping, which Rev 5 wrote for host-based boundary mechanisms. Unlike Network Protection and Web Protection, it enforces a host boundary rather than reputation blocking. Its allowed ports and services follow Policy Service Restrictions and are documented in the CMP.

#### DI-5.3.4: Security Function Isolation

**Description:** Isolate each host's security functions from its non-security functions using hardware-backed or hypervisor-enforced protections, so that compromised application code cannot alter the code and data that enforce security on the same host.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-3 (full) mapping. It is Level 2 because SC-3 is in the High baseline only. Virtualization-based protection is the usual mechanism, and it is what keeps Tamper Protection from being switched off by an administrator-level attacker.

### DI-5.4: Endpoint Detection

**Description:** Endpoint Detection fields the sensors, scanners, and telemetry that surface a compromise, a vulnerability, or an unauthorized change the preventive controls did not stop or were never meant to catch. Deploy and operate the on-device detection mechanisms across the managed endpoint and compute fleet, including vulnerability scanning, file integrity monitoring, EDR telemetry, custom indicator matching, and analyst-driven threat hunting, so what the preventive outcomes cannot block still becomes visible. This tier does not block or contain, since that is the preventive tier's job and Endpoint Response's reactive one. Instead, it produces the findings and telemetry that the security organization, Endpoint Response, and the Operate pillar's Response focus area act on.

**NIST Control Mapping:**

- **RA-5 (partial):** Vulnerability Scanning discovers vulnerabilities on endpoints, compute hosts, network devices, and data and platform services. Partial because Risk-Based Prioritization Criteria holds the prioritization dimension.
- **RA-5(2) (partial):** the same activity keeps the scanned-for vulnerability list current through a continuously updated feed. Partial for the assets this outcome scans.
- **RA-5(5) (partial):** the privileged access the scanner holds, which enables authenticated scanning. Partial for the assets this outcome scans.
- **RA-10 (partial):** Advanced Threat Hunting searches endpoint telemetry for compromise that evades existing controls.
- **SI-4 (partial):** EDR Sensor Deployment covers deploying monitoring across the fleet, and EDR Passive/Audit Mode covers observing and alerting. Partial because the Detection focus area holds program-wide monitoring.
- **SI-4(2) (partial):** carried by EDR Passive/Audit Mode for near-real-time analysis of endpoint events. Partial because other outcomes hold other event classes.
- **SI-4(5) (partial):** carried by EDR Passive/Audit Mode for alerting personnel on indications of compromise, partial on the same event-class basis.
- **SI-4(7) (partial):** carried by EDR Blocking/Enforcement Mode for automatically killing, quarantining, or blocking malicious processes.
- **SI-4(24) (partial):** shared by Custom File Indicators and Custom Network Indicators for file and network IOCs.
- **SI-7(1) (partial):** carried by Endpoint File Integrity Monitoring for detecting unauthorized changes to critical files.
- **SI-7(2) (partial):** carried by the same activity, whose alerts notify personnel automatically when an integrity check finds an unauthorized change.
- **SI-7(5) (partial):** carried by the same activity, which triggers the program's defined automated response when an integrity check fails. Data Poisoning Prevention and Detection holds the training corpus slice.
- **SI-7(7) (partial):** carried by the same activity, which routes change alerts into incident response. Partial because incident handling belongs to Automated Incident Creation and Enrichment.
- **SI-7(9) (partial):** carried by Boot Integrity and Device Health Attestation for measured-boot, TPM-backed verification.
- **SI-7(10) (partial):** carried by the same activity for secure-boot protection of boot firmware.
- **SI-6 (partial):** carried by Boot Integrity and Device Health Attestation, which verifies at startup that a device's security functions are intact and surfaces any that fail. Canary Prompt Testing holds the model-serving slice.
- **Declined:** Unmanaged/Rogue Device Discovery carries no citation, since it feeds the existing CM-8(3) discovery and NAC quarantine rather than re-claiming them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the scanners, sensors, and monitors run across the managed fleet wherever it operates.
- **Air-Gapped/Isolated:** included, but scanning plugins and custom indicators need governed offline transfer, and the EDR management plane must run inside the enclave. Record any feed staleness in the risk-acceptance record.
- **Cyber-Physical System (OT/ICS):** omitted, because OT assets rely on Unpatchable/Legacy Asset Compensating Controls and OT Baseline Configuration Drift Detection.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable fleet that every detection activity here instruments.
- **Network Infrastructure, Storage/Database, Serverless/Platform Service:** reached by Vulnerability Scanning alone, through credentialed or configuration-API scans.

**Security Impact:** High

#### DI-5.4.1: Vulnerability Scanning

**Description:** Deploy and operate the authenticated vulnerability scanning mechanism that discovers and continuously monitors known vulnerabilities and security misconfigurations across managed endpoints, compute hosts, network devices, and storage, database, and platform services, using credentialed or configuration-API scanning where an agent cannot run, feeding its findings to Risk-Based Prioritization Criteria (Vulnerability and Patch Management, Configuration Policy Orchestration) for ranking and remediation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping for scanning, while Risk-Based Prioritization Criteria ranks the findings. RA-5(5) covers the privileged access that enables authenticated scanning, so provision and protect scan credentials. RA-5(2) covers a continuously updated plugin feed, since a stale feed reports a clean fleet by omission.

#### DI-5.4.2: Endpoint File Integrity Monitoring (FIM)

**Description:** Deploy file integrity monitoring on managed endpoints and compute hosts to baseline and continuously watch critical system files, directories, and registry locations, alerting when they are changed in an unauthorized or unexpected way that indicates tampering or compromise.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1), SI-7(2), and SI-7(5) (partial) mappings, checking system file, directory, and registry integrity and alerting when it fails. It surfaces changes outside the authorized process rather than re-claiming Asset Lifecycle Change Control's CM-3. It also carries the outcome's SI-7(7) (partial) mapping by forwarding each change into Automated Incident Creation and Enrichment.

#### DI-5.4.3: Advanced Threat Hunting

**Description:** Conduct proactive, analyst-driven hunts across endpoint telemetry to search for indicators of compromise and adversary tradecraft that evade automated detection, and route confirmed findings to Endpoint Response and the incident-response process.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-10 mapping. It is partial because the hunt covers endpoint telemetry only. It is not tagged Automate because it is human-led and hypothesis-driven. It is Level 3 and event-driven, launched on new intelligence and hypotheses.

#### DI-5.4.4: Custom File Indicators

**Description:** Define and deploy custom file-based indicators of compromise, namely cryptographic hashes, YARA rules, and file attributes, to the EDR platform so it detects and alerts on known-malicious files specific to the program's threat model.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-4(24) mapping for file-based IOCs, such as hashes and YARA rules, while Custom Network Indicators carries network IOCs. Loading indicator content is a definition task, so it is not tagged Automate.

#### DI-5.4.5: Custom Network Indicators

**Description:** Define and deploy custom network-based indicators of compromise, namely malicious IP addresses, domains, URLs, and traffic signatures, to the EDR platform so it detects and alerts on adversary command-and-control and exfiltration infrastructure specific to the program's threat model.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the other half of the outcome's SI-4(24) mapping, the network-based IOCs. It alerts on adversary infrastructure, while Network Protection blocks connections under SI-3. It does not re-claim SC-7.

#### DI-5.4.6: EDR Blocking/Enforcement Mode

**Description:** Configure the EDR sensor in blocking mode so it automatically kills, quarantines, or blocks a detected malicious process on the endpoint without waiting for analyst action, and document the block-mode policy scope and exclusions in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(7) mapping, letting the sensor kill, quarantine, or block a malicious process automatically. It differs from preventive blocking and from Endpoint Response's analyst-driven containment. It is Level 2 because blocking is usually enabled after audit-mode tuning. Document block-mode scope and exclusions in the CMP.

#### DI-5.4.7: EDR Passive/Audit Mode

**Description:** Run the EDR sensor in passive audit mode to observe, log, and alert on suspicious and malicious activity without automatically blocking it, supporting sensor tuning, staged rollout, and environments where automatic blocking carries unacceptable operational risk.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the observe-and-alert slice of the outcome's SI-4 base, plus SI-4(2) for near-real-time analysis and SI-4(5) for alerting personnel. Other outcomes hold SI-4(2) and SI-4(5) for other event classes and surfaces. It provides the non-blocking posture for tuning and risky environments. It is Level 1 as the mandatory detection floor.

#### DI-5.4.8: EDR Sensor Deployment

**Description:** Install and enroll the EDR sensor agent across the managed endpoint and compute fleet through automated deployment tooling so that every reachable host reports telemetry to the EDR platform, establishing the coverage the outcome's other EDR detection and response activities depend on.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the deploy-coverage slice of the outcome's SI-4 base, shared with EDR Passive/Audit Mode. One-time cost is High because this is where the EDR platform is acquired, and recurring cost is Moderate for the per-endpoint subscription. Level of Effort stays Moderate since the rollout is a tool-driven push.

#### DI-5.4.9: Unmanaged/Rogue Device Discovery

**Description:** Use the EDR platform's network-visibility data to identify devices communicating on the network that lack an enrolled EDR sensor, surfacing EDR coverage gaps as a detection signal for reconciliation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent mapping. It flags devices without an enrolled EDR sensor, giving an agent-coverage view of unmanaged devices. It feeds the existing CM-8(3) discovery claims and the Network and Environment focus area's NAC quarantine rather than claiming either. It is Level 2 above the primary discovery mechanisms.

#### DI-5.4.10: Boot Integrity and Device Health Attestation

**Description:** Enable and verify secure boot, measured boot, and TPM-backed health attestation on managed endpoints and compute hosts so that each device's boot process integrity is validated and unattested or failing devices are surfaced for reconciliation.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries SI-7(9) for measured-boot attestation, SI-7(10) for secure-boot firmware protection, and SI-6 for verifying security functions at startup, all partial for the TPM-capable fleet. They stay distinct from Endpoint File Integrity Monitoring's SI-7(1) and Tamper Protection's SI-7 base. It is Level 2 because it depends on TPM-capable hardware.

### DI-5.5: Endpoint Response

**Description:** Once Endpoint Detection surfaces a threat, something has to act on it where it lives, and Endpoint Response supplies that. It provides the on-device mechanisms the security organization or an automated system invokes to contain and remediate a compromised endpoint directly. Operate the response actions the EDR/XDR platform exposes across the managed endpoint and compute fleet, including cross-source detection correlation, automated investigation and remediation, remote device and file remediation actions, network isolation of a compromised host, and interactive live-response forensic sessions. This capability owns the endpoint agent's own response mechanisms, while the process and orchestration that decide when and how to trigger them, along with the broader incident lifecycle, belong to the Operate pillar's Response focus area.

**NIST Control Mapping:**

- **IR-4 (partial):** Device Response handles device-level remediation, and File Response handles quarantine, deletion, and restore of files. Partial because the Response focus area holds planning, coordination, and program-wide execution.
- **IR-4(1) (partial):** Automated Investigation and Response performs on-device automated triage and remediation. Partial because the Response focus area's SOAR Capabilities holds the program-wide orchestration slice, tracked jointly.
- **IR-4(4) (partial):** Extended Detection and Response correlates endpoint, network, identity, and cloud detections into one incident view.
- **IR-4(5) (partial):** Device Isolation network-quarantines a compromised host automatically or on analyst request, keeping its management channel open.
- **IR-4(12) (partial):** Live Response gives analysts an interactive session on the live device. Partial because Evidence Preservation and Forensic Capabilities holds offline examination and chain of custody.
- **Declined:** AU-6 correlation is the Operate pillar's SIEM territory and is not re-claimed.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** response actions run against the managed fleet wherever it runs.
- **Air-Gapped/Isolated:** included, but XDR correlation must run on-premises and only reaches in-enclave sources, a limit Automated Investigation and Response inherits. The other four activities apply unmodified.
- **Cyber-Physical System (OT/ICS):** omitted, because OT containment runs through the Operate pillar's human-in-the-loop path.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable fleet all six response activities act on.

**Security Impact:** Moderate, since a detected compromise can still be contained through network-level isolation and the Response focus area's incident handling when on-device response actions are missing.

#### DI-5.5.1: Extended Detection and Response (XDR)

**Description:** Deploy and operate the XDR platform so it correlates detections and telemetry across endpoint, network, identity, and cloud sources into a unified, prioritized incident view from which the endpoint response actions in this outcome are triggered.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(4) mapping, partial for the endpoint-anchored slice. It is the correlation layer the other response activities trigger from. It claims no AU-6, which belongs to the Operate pillar's SIEM. It is Level 2 above single-source EDR.

#### DI-5.5.2: Automated Investigation and Response

**Description:** Configure the XDR/EDR platform's automated investigation capability to triage incoming alerts, gather related context and evidence, and take or recommend remediation actions with minimal analyst involvement, and document the automated-response scope and approval boundaries in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(1) mapping, partial for the endpoint slice. The Response focus area's SOAR content decides which automated actions are authorized. Document the endpoint automation scope and approval boundaries in the CMP. It is Level 3.

#### DI-5.5.3: Device Response

**Description:** Use the EDR/XDR platform to take remote remediation actions on a compromised device, including killing a malicious process, deleting a malicious registry key or dropped artifact, and running an approved remediation script, without physically accessing the host.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IR-4 base mapping for device-level remediation, such as killing processes and running approved scripts. File Response holds the file-level slice, and Device Isolation quarantines rather than remediates. It is analyst-invoked per incident.

#### DI-5.5.4: Device Isolation

**Description:** Configure and use the EDR/XDR platform's network-isolation capability to quarantine a compromised host from the network on demand or by automated trigger, blocking its lateral communication while preserving it and its management channel for investigation, and document the isolation scope and release criteria in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(5) mapping, quarantining a compromised host while keeping its management channel. Document isolation scope and release criteria in the CMP. The Response focus area's playbooks decide when automatic isolation fires.

#### DI-5.5.5: File Response

**Description:** Use the EDR/XDR platform to act on malicious files across the fleet, quarantining or deleting a confirmed-malicious file wherever it is found and restoring a file from quarantine when a detection is determined to be a false positive.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IR-4 base mapping for file-level response, quarantining, deleting, or restoring malicious files across the fleet. It is the after-detection counterpart to Malicious Code Protection's SI-3 blocking and does not re-claim it.

#### DI-5.5.6: Live Response

**Description:** Establish an interactive live-response session capability that gives an authorized analyst a real-time remote shell on a compromised endpoint for hands-on forensic collection, examination, and remediation, and restrict session initiation to authenticated, authorized responders.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(12) mapping for the live on-device session. Evidence Preservation and Forensic Capabilities holds the offline slice and chain of custody, tracked jointly. Restrict session initiation to authenticated, authorized responders. It is Level 3.

## DI-6: Configuration Management Planning

Configuration Management Planning consolidates the configuration-management determinations produced across the focus area's other capabilities, namely Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security, into a single governing document. Without it, each capability's policies, thresholds, and procedures would stay scattered across separate outcomes. Secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds are all configuration-management decisions in substance, even though different capabilities make them. The Configuration Management Plan (CMP) is where they become one referenceable, AO-facing artifact. However, unlike the Identity focus area's Account Management Plan, this capability does not need its own compliance-verification outcome. Configuration Policy Orchestration's Configuration Monitoring outcomes and Device Compliance already check live configuration against the CMP across the focus area, so a separate verification function here would only repeat their work.

### DI-6.1: Configuration Management Plan (CMP)

**Description:** The Configuration Management Plan (CMP) is the Device and Infrastructure focus area's governing configuration-management plan-type deliverable. Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security each hand their provisioning, hardening-standard, change-control, decommissioning, policy, and response-threshold determinations to this single authoritative document rather than leaving them scattered across their own outcomes. Specifically, the first contributes Secure-By-Default Provisioning and Provisioning Approval Workflows (Secure Resource Provisioning) together with Change Approval Workflow and Emergency Change Process (Asset Lifecycle Change Control), the second Configuration Frameworks (Secure Configurations), the third Compliance Policy Definitions (Device Compliance) and Service Restriction Policy Framework (Policy Service Restrictions), and the fourth Application Control (Execution and Device Control) and Host Firewalls (Host Hardening and Integrity Protection). It is the concrete artifact that operationalizes the program's configuration-management policy and procedures, giving provisioning, baseline enforcement, compliance, and endpoint protection and response activities one referenceable source.

**NIST Control Mapping:**

- **CM-1 (partial):** the configuration-management slice of the policy-and-procedures requirement. Partial because other focus areas and governance outcomes hold the wider CM policy.
- **CM-9 (full):** this is the framework's only configuration management plan. CMP Development and Authoring writes the plan, CMP Review and Approval secures approval and sets distribution limits, and CMP Periodic Review and Revision keeps it current.
- **Declined:** CM-9(1) is a separation-of-duties arrangement this outcome does not take on.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the CMP governs the whole program, isolated enclaves included.

**Affected Components:**

- **Compute, Storage/Database:** the lifecycle and hardening determinations it records govern servers, VMs, storage, and databases.
- **Device/Workstation:** it records the compliance policy and endpoint-protection thresholds for the end-user fleet.
- **Application/API:** its service-restriction and application-control determinations decide what may run.

**Security Impact:** Moderate

#### DI-6.1.1: CMP Development and Authoring

**Description:** Author the Configuration Management Plan, consolidating the secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds produced across the focus area's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the bulk of the outcome's CM-9 (full) mapping and the procedures clause of its CM-1 (partial) mapping. It captures determinations from Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security, so author it once they exist. State configuration roles, responsibilities, and item identification explicitly rather than implying them.

#### DI-6.1.2: CMP Review and Approval

**Description:** Route the drafted CMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-approval clause of the outcome's CM-9 (full) mapping. The approved CMP is useful to an adversary, so set its distribution list, storage location, and modification rights at approval.

#### DI-6.1.3: CMP Periodic Review and Revision

**Description:** Review the CMP on a defined cadence and revise it to reflect changes in provisioning mechanisms, baseline standards, endpoint protection tooling, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-update clause of the outcome's CM-1 (partial) mapping. It supersedes the One-Time issuance from CMP Development and Authoring, keeping the plan current as its determinations change.

## DI-7: Vulnerability and Patch Management Planning

Where Configuration Management Planning gathers the focus area's configuration-management determinations, this capability does the same for its flaw-remediation ones. These include the remediation service levels, prioritization criteria, directive-compliance channel, and risk-acceptance workflow that Configuration Policy Orchestration and Endpoint Security each set while designing their own work. The Vulnerability and Patch Management Plan (VPMP) is where those determinations become one referenceable, AO-facing artifact instead of policy embedded in the activities that produced it. Two other focus areas also route into this plan rather than keeping one of their own. Specifically, the Application focus area's Fielded Dependency Vulnerability Monitoring and the Artificial Intelligence focus area's AI Dependency Vulnerability Scanning each add their dependency-patch timeframe policy here, covering populations that neither this capability nor Application's build-time gates otherwise reach. As with the CMP, no separate compliance-verification outcome is needed, since Patch Compliance Tracking and Reporting already measures live remediation status against what the plan documents.

### DI-7.1: Vulnerability and Patch Management Plan (VPMP)

**Description:** The Vulnerability and Patch Management Plan (VPMP) is the Device and Infrastructure focus area's second governing plan-type deliverable, standing alongside the CMP rather than folded into it because the two are consumed by different readers on different cadences. The CMP is the standing configuration baseline an engineer builds and audits against, whereas the VPMP is the remediation clock an assessor and an operations team measure open findings against, so merging them would bury the second inside the first. It records the maximum time allowed to remediate a flaw in each remediation tier, the criteria by which discovered vulnerabilities are ranked for remediation, and the workflow through which a flaw that cannot be fixed on that schedule is formally risk-accepted, giving the scanning, patching, and compliance-tracking activities one authoritative source to be measured against, such as Patching and Updates (Vulnerability and Patch Management), which applies patches within the service levels this plan records. Two other focus areas route their own dependency-patch timeframe policies into this same plan rather than each maintaining one, namely the Application focus area's Fielded Dependency Vulnerability Monitoring, for a newly-disclosed vulnerability in an already-fielded application's own open-source dependency, and the Artificial Intelligence focus area's AI Dependency Vulnerability Scanning, for a known-vulnerable ML framework or library version pinned in a training environment.

**NIST Control Mapping:**

- **RA-1 (partial):** the plan's prioritization and risk-acceptance content. Partial because other focus areas and Manage pillar outcomes hold the wider RA policy.
- **SI-1 (partial):** the plan's remediation timeframes and procedures. Partial because other focus areas and Manage pillar outcomes hold the wider SI policy.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the VPMP governs the whole program, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted, because OT assets are governed through Unpatchable/Legacy Asset Compensating Controls.

**Affected Components:**

- **Compute, Storage/Database:** servers, VMs, storage, and databases ranked and remediated under the plan.
- **Device/Workstation:** end-user devices follow the same timeframes and risk-acceptance path.
- **Network Infrastructure:** network device flaws follow the same clock, and exception-path compensating controls come largely from the Network and Environment focus area.
- **Application/API:** application and service vulnerabilities, including those named in directives, follow the same criteria.

**Security Impact:** Moderate

#### DI-7.1.1: VPMP Development and Authoring

**Description:** Author the Vulnerability and Patch Management Plan, consolidating the remediation service levels, risk-based prioritization criteria, security-directive intake and compliance-tracking procedure, and exception and risk-acceptance workflow produced across the focus area's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the procedures clause of the outcome's RA-1 (partial) and SI-1 (partial) mappings. It captures determinations from the Vulnerability and Patch Management activities and Unpatchable/Legacy Asset Compensating Controls, so author it once they are settled. VPMP Periodic Review and Revision keeps it current.

#### DI-7.1.2: VPMP Review and Approval

**Description:** Route the drafted VPMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The plan's timeframes are what assessors measure findings against and what exceptions are granted from. Therefore, they need the accountable authority's signature.

#### DI-7.1.3: VPMP Periodic Review and Revision

**Description:** Review the VPMP on a defined cadence and revise it to reflect changes in the program's threat environment, risk tolerance, scanning and patching tooling, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-update clause of the outcome's RA-1 (partial) and SI-1 (partial) mappings and supersedes the One-Time issuance from VPMP Development and Authoring. Use accumulated exceptions as a standing input, since a tier routinely risk-accepted signals an unrealistic SLA to correct in the plan.

