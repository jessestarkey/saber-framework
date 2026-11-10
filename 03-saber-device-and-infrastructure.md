# DI: Device and Infrastructure

Device and Infrastructure secures the physical, virtual, and cloud-hosted compute surfaces where identity assertions are exercised and where intrusions most often begin. The domain treats every managed device, image, and platform service as an asset that must be discovered, hardened, monitored, and eventually retired under control. Its scope follows the asset lifecycle, moving from inventory and discovery to secure provisioning and change control, baseline configuration standards, ongoing policy orchestration, and endpoint protection, detection, and response. It closes with the configuration management and vulnerability and patch management planning that documents those decisions. Baseline work establishes secure compute, storage, platform-service, and OT and legacy device configurations, while the monitoring capabilities detect drift away from those baselines and drive remediation. Endpoint protection and endpoint detection and response then provide the active defenses on the device itself, such as behavioral anti-malware, host firewalls, EDR and XDR, and device isolation. Lastly, vulnerability and patch management, together with compensating controls for unpatchable and legacy assets, close the gap where a device cannot be brought fully to standard.

## DI-1: Asset Management

Before any baseline, monitoring, or protective control can be applied to an asset, the program has to know the asset exists. Asset Management builds and maintains that authoritative record for everything this domain governs, namely compute, storage, platform services, and OT and legacy devices. It splits the work between active discovery for general-purpose assets that can run an agent or tolerate scanning, and passive discovery for the OT and legacy equipment that cannot. It also assigns every discovered asset an accountable owner through its resource tagging and ownership strategy, and it gives the security organization the visibility into that inventory it needs. As a result, every downstream Device and Infrastructure capability, from baseline configuration and policy orchestration to protection, detection, and response, depends on the complete, current inventory this capability produces.

### DI-1.1: Asset Inventory and Discovery

**Description:** Asset Inventory and Discovery is the active half of Asset Management's inventory. It keeps an actively maintained record of the program's non-OT assets, namely compute, storage, and platform services, current through active discovery that surfaces devices the record does not yet account for. It owns the general-purpose asset classes that active scanning, agents, and the cloud provider's own inventory and event interfaces can reach directly, while the OT and legacy equipment those mechanisms cannot safely touch goes to its passive sibling, OT/Legacy Passive Protocol-Aware Discovery. Maintain the record and run active discovery continuously, across the ungoverned cloud accounts a program's footprint sprawls into as readily as across its addressable hosts, so unmanaged or unauthorized assets surface for reconciliation rather than persisting as blind spots.

**NIST Control Mapping:**

- **CM-8 (partial):** cited at the base for the authoritative component-inventory obligation itself. It is partial because this outcome inventories only the general-purpose asset classes that active discovery and agents can reach. The OT and legacy assets those mechanisms cannot safely reach are inventoried by the sibling OT/Legacy Passive Protocol-Aware Discovery, so the two outcomes split CM-8 by asset class and track it jointly.
- **CM-8(1) (partial):** claimed alongside the base rather than left to it, and carried by Asset Inventory Record, whose record is updated as assets are provisioned, changed, and retired rather than reconstructed after the fact on a discovery cycle. It is a subject-split slice of an enhancement the framework already applies to narrower inventories. Namely, the Application domain's Application Registration and Inventory Logging and the Artificial Intelligence domain's Model Registration and Inventory Logging each hold CM-8(1) (partial) for the application and trained-model artifact classes. The slice claimed here is the compute, storage, and platform-service estate that none of those artifact inventories covers and all of them sit on top of. Thus, the enhancement is marked partial on the same asset-class basis as the base.
- **CM-8(2) (partial):** carried by Asset Discovery, whose continuous scanning and agent reporting are the automated mechanism that keeps the inventory current, complete, and accurate. It splits by subject the same way CM-8(1) does, since the Application domain's Deployment Inventory Report and the Artificial Intelligence domain's Model Registry Hygiene Report each hold CM-8(2) (partial) for the application and trained-model artifact classes. Neither this enhancement nor CM-8(1) is extended to the passive sibling outcome, because its reconciliation runs on observed traffic rather than on an installation or removal event. Its currency is also bounded by what a device happens to transmit rather than by an automated mechanism it controls.
- **CM-8(3) (partial):** cited for the active, automated discovery of unmanaged or unauthorized components. It is likewise partial because active scanning cannot reach OT network segments, where that sibling outcome carries the same detection function passively, and the two are tracked jointly on CM-8(3) as well. This share is split internally between two activities working on different surfaces. Asset Discovery finds the asset that exists inside an account the program governs but was never recorded. On the other hand, Unsanctioned Cloud Account and Landing-Zone Bypass Detection finds the account, subscription, or project that was never brought under governance in the first place. That account's entire contents therefore sit outside the reach of any discovery scoped to enrolled accounts. Both are needed, because a discovery mechanism can only enumerate what it has been pointed at. The second failure mode is the one a cloud estate produces on its own as teams provision outside the sanctioned path.
- **CM-10 (full):** carried by Software License and Usage Restriction Tracking, which uses software in accordance with its license terms, tracks licensed quantities, and controls peer-to-peer file sharing. No other outcome in the framework claims this control.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** active discovery reaches the addressable hosts, cloud-hosted resources, and managed platform services of the general-purpose estate wherever it runs, through network scanning, agents, and the provider's own inventory and event interfaces.
- **Air-Gapped/Isolated:** included because active discovery and the inventory record operate within an isolated enclave against its own assets.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy discovery is owned entirely by the sibling OT/Legacy Passive Protocol-Aware Discovery, whose passive sensing replaces the active probing this outcome relies on.

**Affected Components:**

- **Compute:** the compute estate is the core of what Asset Inventory Record records and what Asset Discovery's scanning, agent reporting, and provider resource-inventory queries enumerate, ephemeral container and serverless resources included.
- **Storage/Database:** storage and database resources are among the asset classes the authoritative record carries and the provider's resource-inventory and resource-graph interfaces enumerate.
- **Device/Workstation:** the addressable hosts network scanning and agent-based reporting reach directly.
- **Application/API:** the managed platform services the inventory covers, together with the provider resource-inventory, resource-graph, and resource-creation event APIs Asset Discovery and Unsanctioned Cloud Account and Landing-Zone Bypass Detection query to see asset classes that expose no scannable host.

**Security Impact:** High

#### DI-1.1.1: Asset Inventory Record

**Description:** Stand up and continuously maintain the authoritative inventory record of the program's compute, storage, and platform-service assets, capturing each asset's identifying attributes and keeping the record current as assets are provisioned, changed, and retired.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This record is the authoritative inventory that carries the outcome's CM-8 (partial) and CM-8(1) (partial) obligations, and downstream Device and Infrastructure capabilities read from it. CM-8(1) lands here because the record is written and cleared as assets are installed, changed, and removed, rather than rebuilt from a later discovery pass. Asset Discovery feeds it newly found assets. Passive Discovery-to-Inventory Reconciliation (OT/Legacy Passive Protocol-Aware Discovery) reconciles OT and legacy assets into this same record rather than a separate one.

It is not tagged Automate because it is the inventory record itself rather than a discovery or enforcement mechanism, while the automation that keeps it current lives in Asset Discovery and the passive-discovery activities that feed it.

Level of Effort is High rather than Moderate because a single authoritative record spanning cloud, on-premises, and platform-service estates is a build across multiple systems and owning teams. It commonly requires a CMDB or asset-inventory platform and custom integration to each source of record. That is a materially heavier undertaking than the reporting layer its Asset Inventory Dashboard sibling adds on top of it.

#### DI-1.1.2: Asset Discovery

**Description:** Deploy active discovery across every plane the estate spans, namely network scanning and agent-based reporting for addressable hosts, provider resource-inventory and resource-graph APIs or a cloud security posture management platform for cloud-hosted resources, and event-driven subscription to resource-creation events for the ephemeral compute, container, and serverless resources that live and die inside a single scan interval, so any asset absent from the inventory and any unmanaged or unauthorized device surfaces for reconciliation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Active scanning, agent reporting, and provider-API discovery are the automated discovery the outcome's CM-8(3) (partial) mapping rests on, hence the Automate tag. The unmanaged and unauthorized devices they surface flow into Asset Inventory Record.

The same mechanisms carry the outcome's CM-8(2) (partial) mapping. Because they run continuously against the whole reachable estate, the inventory's currency, completeness, and accuracy become a property of the tooling rather than of how recently someone last audited it by hand.

Network scanning alone is insufficient for a cloud or hybrid estate and should not be planned as though it were. A managed platform service has no scannable host, and a serverless function has no persistent address. A container or autoscaled instance can be created and destroyed between two passes of any scan interval short enough to be operationally tolerable. Thus, the provider's own resource-inventory API and its resource-creation event stream are the only mechanisms that see those asset classes at all. This reliance on active probing is precisely why OT and legacy assets, which cannot safely tolerate it, are covered instead by OT/Legacy Passive Protocol-Aware Discovery.

#### DI-1.1.3: Unsanctioned Cloud Account and Landing-Zone Bypass Detection

**Description:** Detect cloud subscriptions, accounts, and projects that hold running resources but were never enrolled under the governed landing zone, and route each one for reconciliation into the inventory or for decommissioning, so that no cloud footprint operates outside the program's guardrails.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the cloud slice of the outcome's CM-8(3) (partial) mapping. It is the cloud analogue of the rogue-device detection the program already performs for physical hardware through Unapproved Service Detection (Unapproved Service Usage Monitoring and Alerting, Configuration Policy Orchestration) and Rogue Device Detection and Quarantine (Network Access Control (NAC/802.1X), Network and Environment). An account nobody enrolled is an unauthorized component in exactly CM-8(3)'s sense. It is also invisible to Asset Discovery, precisely because that activity queries the accounts the program knows about.

It is tagged Automate because the detection is a tool-driven reconciliation of the cloud provider's organization, tenant, or billing hierarchy against the enrolled-account register, replacing a manual account census.

The authoritative list it reconciles against is the set of accounts, subscriptions, and projects Cloud Landing Zones (Secure Configurations, Baseline Configuration Standards) governs. That is why an unsanctioned account is defined here as one outside that scaffolding rather than one merely absent from a spreadsheet. The organization-level or billing-level view the reconciliation depends on has to be secured early. A subscription created outside the program's tenant entirely is reachable only through procurement and expense records rather than through any API.

Findings are dispositioned by bringing the account under landing-zone governance and enrolling its resources into Asset Inventory Record. Where the footprint should never have existed, the account is instead driven into Secure Decommissioning Procedures (Resource Decommissioning Governance, Asset Lifecycle).

#### DI-1.1.4: Asset Inventory Dashboard

**Description:** Build the dashboard that surfaces inventory coverage, drift between discovered and recorded assets, and the current set of unmanaged or unauthorized devices, giving the security organization an at-a-glance view of inventory completeness.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** It is tagged Visualize as a dashboard that surfaces inventory posture in a consumable form. It draws on the assets recorded by Asset Inventory Record, the unmanaged devices flagged by Asset Discovery, and the OT coverage proven by Discovery Coverage Validation Across OT Segments/Conduits rather than computing any of that itself.

It is Level 2 because the underlying inventory and discovery obligations are mandatory while the consolidated visualization strengthens rather than establishes ATO posture.

It queries records those activities already produce and stands up no collection of its own. As a result, its effort, cost, and calendar time sit a tier below Asset Inventory Record's, matching the reporting-layer estimates the configuration-compliance dashboards in Configuration Policy Orchestration carry.

#### DI-1.1.5: Software License and Usage Restriction Tracking

**Description:** Track the software in the asset inventory against its license terms and licensed quantities, prohibit or control peer-to-peer file sharing technology, and remove or license any usage the tracking finds outside its terms.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-10 (full) mapping. It draws its software list from the asset inventory this outcome maintains rather than from a separate license register, since a license tracker that disagrees with the inventory is tracking a different estate. Open source software has license terms too. The obligations they impose, such as attribution and source disclosure, are tracked here alongside commercial entitlements.

### DI-1.2: OT/Legacy Passive Protocol-Aware Discovery

**Description:** OT/Legacy Passive Protocol-Aware Discovery covers the OT and legacy assets Asset Inventory and Discovery cannot. It is the compensating control for equipment that cannot run an agent or safely tolerate active scanning, since active probes can disrupt or crash fragile industrial control systems. Discover these assets passively with network taps and sensors that listen to industrial protocol traffic such as Modbus, DNP3, and EtherNet/IP, fingerprint each device from its communication patterns rather than probing it, and reconcile the results into the same inventory Asset Inventory and Discovery maintains. Validate that passive coverage spans every OT network segment and conduit so no segment remains a discovery blind spot.

**NIST Control Mapping:**

- **CM-8 (partial):** cited at the base and marked partial because this outcome inventories the OT and legacy asset classes that Asset Inventory and Discovery's active scanning and agents cannot safely reach. Active probes there can disrupt or crash fragile industrial control systems. The two outcomes split CM-8 by asset class and track it jointly.
- **CM-8(3) (partial):** passive protocol-aware fingerprinting and the reconciliation that flags observed-but-unrecorded devices are how unmanaged or unauthorized components are detected on OT segments where active automated detection cannot run. This is the passive half of the CM-8(3) detection function that Asset Inventory and Discovery carries for reachable assets, and the two are tracked jointly.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the passive sensors and taps live on the on-premises, cyber-physical, and air-gapped networks where the OT and legacy assets this outcome discovers actually operate.
- **Cloud:** omitted. OT and legacy assets are not cloud-hosted, so there is no cloud-side traffic for a passive sensor to observe.

**Affected Components:**

- **OT/ICS Device:** the industrial control and legacy devices Industrial Protocol-Aware Asset Fingerprinting identifies from their communication patterns and Passive Discovery-to-Inventory Reconciliation lands in the shared inventory record.
- **OT/ICS Passive Network Monitoring:** the taps and sensors Passive Sensor/Tap Deployment fields are exactly this monitoring infrastructure, and Discovery Coverage Validation Across OT Segments/Conduits proves their segment and conduit coverage complete.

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

**Supplemental Guidance:** Passivity is the entire point, since the taps and sensors listen without transmitting, so discovery never introduces the traffic that could disrupt a fragile control system.

This deployment is the sensing substrate that Industrial Protocol-Aware Asset Fingerprinting analyzes. Its coverage is what Discovery Coverage Validation Across OT Segments/Conduits later proves complete, with new sensors placed as OT segments and conduits are added or discovered.

One-time cost is High rather than Moderate because achieving that coverage means acquiring the protocol-aware monitoring platform and fielding physical tap or SPAN infrastructure at every OT segment and conduit, cabling and rack space included. That is a significant new line item requiring budget approval rather than a modest tool purchase.

#### DI-1.2.2: Industrial Protocol-Aware Asset Fingerprinting

**Description:** Configure the passive sensors to parse the industrial protocols in use, such as Modbus, DNP3, and EtherNet/IP, and to fingerprint each observed device's identity, type, and firmware revision where the protocol carries it, building an asset record from communication patterns without ever probing the device.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** It is tagged Automate because the platform performs protocol parsing and pattern-based fingerprinting, standing in for the manual, probe-based identification that would be unsafe on OT assets. The device records it produces feed Passive Discovery-to-Inventory Reconciliation.

How much a fingerprint actually recovers depends on the protocol and should not be planned for uniformly. EtherNet/IP carries a CIP Identity Object from which a listener can read vendor, product code, and firmware revision directly. Modbus, on the other hand, carries no device identity beyond an IP address and unit ID. It exposes no firmware attribute at all without an active query, which this passive-only design forbids. DNP3 falls between the two.

Where passive observation cannot establish a device's firmware revision, that attribute is not left blank. Instead, it is sourced from the program's engineering records and vendor maintenance data, or from a safe, selective active-query mode that OT engineering explicitly authorizes for the device models that tolerate it. Firmware Version and Patch-Level Baseline Tracking (Secure OT/Legacy Device Baselines) and OT Baseline Configuration Drift Detection both depend on the attribute downstream. Thus, an unpopulated firmware field silently disables their comparison rather than merely thinning the record.

Recurring cost is Moderate because protocol-aware OT monitoring platforms typically carry an ongoing subscription distinct from their initial deployment.

#### DI-1.2.3: Passive Discovery-to-Inventory Reconciliation

**Description:** Reconcile the passively discovered and fingerprinted OT and legacy assets into the authoritative inventory Asset Inventory and Discovery maintains, matching to existing records where they exist and flagging observed-but-unrecorded devices as unmanaged.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the outcome's CM-8 (partial) and CM-8(3) (partial) contributions land in the shared inventory. Matching fingerprinted assets to Asset Inventory Record records satisfies the OT share of the component inventory. Flagging observed-but-unrecorded devices as unmanaged is the OT-side unauthorized-component detection. Automated matching and flagging stand in for the manual cross-referencing of discovered devices against the inventory of record, hence the Automate tag.

#### DI-1.2.4: Discovery Coverage Validation Across OT Segments/Conduits

**Description:** Continuously compare the documented OT segment and conduit topology against the segments where sensors actually observe traffic, flagging any segment producing no telemetry as a coverage gap so that no OT segment becomes a discovery blind spot.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The Automate tag reflects a tool-driven check that compares the OT topology of record against observed sensor telemetry and flags unmonitored segments. It replaces the manual, segment-by-segment audit that would otherwise be needed to prove coverage, and the gaps it surfaces drive additional Passive Sensor/Tap Deployment. Establishing the ground-truth topology it validates against remains OT-engineering work. However, the coverage comparison itself is the automated assurance this activity delivers.

### DI-1.3: Resource Tagging and Ownership Strategy

**Description:** Resource Tagging and Ownership Strategy gives every discovered asset an accountable owner and organizes the inventory through a consistent tagging taxonomy. It layers accountability and classification metadata onto the same inventory that Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery populate. Define how assets are grouped, establish the required-tag taxonomy covering owner, environment, data classification, mission-impact criticality, system boundary, and vendor end-of-life and end-of-support date, and enforce that those tags are applied and kept current as assets are provisioned and changed. This turns a bare component inventory into an accountable one, giving every asset a responsible owner and the classification context downstream Device and Infrastructure controls depend on.

**NIST Control Mapping:**

- **CM-8(4) (full):** assigning every asset an accountable owner and enforcing that the ownership tag stays applied and current is precisely the accountability information CM-8(4) requires the component inventory to carry. It is satisfied in full rather than partially because no other outcome contributes to the accountability-information obligation. The sibling discovery outcomes establish the base CM-8 inventory this metadata sits on, but this outcome owns the accountability enhancement entirely.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the required-tag taxonomy and its enforcement apply to the general-purpose estate wherever the program's inventory reaches, cloud environments enforcing tags natively through tag policies applied as policy-as-code.
- **Cyber-Physical System (OT/ICS):** included even though the enforcement mechanism differs there. Tagging Enforcement cannot be applied on-device to OT and legacy assets that cannot carry such tags, so for those assets the ownership and classification metadata is maintained on the inventory record reconciled by OT/Legacy Passive Protocol-Aware Discovery rather than on the device itself.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Device/Workstation, Application/API:** the general-purpose estate whose resources carry the required tags natively and against which Tagging Enforcement's tool-driven validation of tag presence and currency runs.
- **OT/ICS Device:** included because OT and legacy devices carry the same ownership, classification, criticality, and end-of-life metadata the taxonomy defines, held on the reconciled inventory record rather than as tags on the device.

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

**Supplemental Guidance:** This activity organizes the same inventory the sibling discovery outcomes populate. It supports the outcome's CM-8(4) accountability mapping by giving owners and tags a coherent grouping to attach to, but it does not itself carry that obligation. That is why it is Level 2, while the Tagging Framework and Tagging Enforcement that establish and sustain the accountability information are mandatory. The organizing scheme is revisited as environments, business units, and system boundaries change.

#### DI-1.3.2: Tagging Framework

**Description:** Define the tag taxonomy applied to every asset, with required tags for owner, environment, data classification, mission-impact criticality tier, system boundary, and the vendor end-of-life and end-of-support dates for the asset's hardware, operating system, or platform version, which establishes the accountable-owner metadata that satisfies the inventory's accountability-information requirement.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity defines the owner tag that carries the outcome's CM-8(4) accountability-information obligation. Alongside it sit the environment, data-classification, mission-impact criticality, system-boundary, and end-of-life and end-of-support date tags that give downstream controls their asset context. Tagging Enforcement then keeps those tags applied and current.

The criticality tier is required rather than optional because it is the only place the program records, per asset, how much a compromise of that asset would cost the mission. Several downstream controls read it. Specifically, it is the declared source of the asset-criticality input in Risk-Based Prioritization Criteria (Vulnerability and Patch Management), so a tier assigned loosely here quietly mis-ranks every vulnerability finding on that asset. Define the tier values against the program's own mission-impact language rather than inventing a parallel scale, so a tag value and a categorization statement mean the same thing.

The end-of-life and end-of-support dates are required for the same reason. They are the only per-asset record of when the vendor stops shipping security fixes for that hardware model, operating-system release, or platform version. They are also the input End-of-Life and End-of-Support Refresh Planning (Resource Decommissioning Governance, Asset Lifecycle) forecasts against, so an asset with the field left blank is invisible to that forecast rather than merely under-described.

Record the two dates separately where the vendor publishes them separately, since a product that has stopped being sold is a different problem from one that has stopped receiving patches. The taxonomy is revised as classification schemes and required-tag needs evolve.

#### DI-1.3.3: Tagging Enforcement

**Description:** Deploy tool-enforced controls that verify required tags are present and current on every asset, blocking or flagging untagged resources so ownership and classification metadata does not decay as assets are provisioned and changed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** The Automate tag reflects tool-driven tag validation and enforcement standing in for the manual auditing of tag presence and currency. This is what keeps the CM-8(4) accountability information the Tagging Framework defines from decaying, sustaining the outcome's full satisfaction of that enhancement over time.

Time Estimation is Long-term despite the moderate engineering effort, because the calendar cost here is organizational rather than technical. Enforcement has to be negotiated with every asset-owning team. The existing estate has to be back-tagged before a blocking policy can be turned on without halting legitimate deployments. The policy is also normally rolled out in audit mode first and only then to enforcement, which is a governance change measured in quarters rather than a configuration task.

In cloud environments this is typically native tag policy applied as policy-as-code that blocks or flags non-compliant resources. The OT and legacy assets that cannot carry such tags are the exception. For them, ownership and classification metadata is maintained on the inventory record reconciled by OT/Legacy Passive Protocol-Aware Discovery rather than enforced on the device.

### DI-1.4: Security Team Visibility

**Description:** Security Team Visibility grants the security organization access into the asset-management tooling, namely the inventory, discovery, and tagging systems that Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery maintain. Grant security personnel least-privilege but sufficient read and audit permissions across that tooling, and feed inventory and tagging data into SOC monitoring, vulnerability management, and incident response so asset context is available where security operations act on it. Essentially, this outcome is the last mile, since without it the inventory the sibling outcomes produce stays siloed in the asset-management plane instead of reaching the security organization's day-to-day operations.

**NIST Control Mapping:**

- **AC-6(1) (partial):** cited for the Security Organization Permissions dimension, which authorizes security personnel's access to the security-relevant inventory, discovery, and tagging information. It is marked partial because only that access-authorization half of the outcome maps to a discrete control.
- **Declined:** no control is claimed for the Operational Security Integration half. That half is an organizational and process interface routing asset data into the Operate pillar's SOC, vulnerability-management, and incident-response workflows, and those workflows own their own controls rather than being satisfied here. No 800-53 control cleanly covers that operations-integration interface. Therefore, rather than force a plausible-sounding identifier onto scope it does not match, the framework leaves that dimension to the Operate pillar's content and maps only the access-authorization dimension.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** security personnel need authorized read and audit access into the asset-management tooling, and that tooling's data needs to reach security operations, wherever the program maintains its inventory, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** omitted. The security-visibility tooling runs in the IT and security-operations management plane rather than on OT/ICS systems, though the OT asset data reconciled by OT/Legacy Passive Protocol-Aware Discovery is among the inventory the security organization gains visibility into.

**Affected Components:**

- **Identity Lifecycle and Governance:** Security Organization Permissions grants, scopes, and re-reviews the security organization's read and audit rights across the asset-management tooling, which is an access grant governed on the identity plane rather than configured per tool.
- **Application/API:** the inventory, discovery, and tagging systems the security organization is granted into, and the interfaces through which Operational Security Integration feeds their data to SOC monitoring, vulnerability management, and incident response.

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

**Supplemental Guidance:** This activity is where the outcome's AC-6(1) (partial) mapping lands. It authorizes the security organization's access to the security-relevant inventory, discovery, and tagging information, while relying on the Identity domain's access-management and RBAC machinery to enforce the grants rather than defining its own. Least-privilege scoping keeps read and audit access sufficient for monitoring the inventory without conferring administrative control over the tooling. Access is reviewed and re-granted as security-organization roles change.

#### DI-1.4.2: Operational Security Integration

**Description:** Feed the asset inventory and tagging data into the security organization's operational workflows, namely SOC monitoring, vulnerability management, and incident response, so asset context is available where security operations act on it rather than siloed in the asset-management tooling.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is the organizational and process interface between Asset Management and the Operate pillar. It does not define its own control. Instead, it ensures the inventory and tagging data this capability produces reaches the SOC monitoring, vulnerability-management, and incident-response workflows that own their controls in the Operate pillar. It is the integration half of the outcome that AC-6(1) does not reach, which is why the outcome's AC-6(1) mapping is marked partial. It is Level 2 because the integration strengthens security operations rather than being independently required for ATO the way the access authorization is.

## DI-2: Asset Lifecycle

Asset Lifecycle governs an asset from the moment it is provisioned, through every change, until it is decommissioned. It applies secure-by-default provisioning, change approval and risk assessment, and decommissioning governance to the inventory Asset Management established. In doing so, it closes the gap between discovering what exists and controlling how it changes, so that no compute, storage, or platform-service resource is provisioned, modified, or retired outside a documented, approved process. The provisioning, change-control, and decommissioning determinations this capability produces feed into the domain's Configuration Management Plan (CMP), which is governed separately as its own capability.

### DI-2.1: Secure Resource Provisioning

**Description:** Secure Resource Provisioning applies secure configuration settings by default when a compute, storage, or platform-service resource is provisioned, so it enters the environment already hardened instead of relying on post-deployment remediation. It pairs automated provisioning mechanisms that bake secure defaults into every new resource with an approval gate that confirms the secure baseline before deployment, so no asset is stood up in an insecure default state. As the entry point of the asset lifecycle, it sets the secure starting posture that Asset Lifecycle Change Control and every downstream Device and Infrastructure protective control build on.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement rather than the CM-6 base because Secure-By-Default Provisioning applies secure configuration settings through automated provisioning mechanisms, such as infrastructure-as-code modules, hardened base images, and landing-zone guardrails. That differs from the manual baseline application that keeps Identity Platform Threat Detection and Hardening's CM-6 (partial) citation in the Identity domain at the base level. The two are independent claims on different asset classes and different control levels, and are not tracked jointly. This outcome is partial because it carries only the provisioning-time automated *application* of secure defaults for general compute, storage, and platform-service resources. The ongoing automated *management and verification* dimensions of CM-6(1) are continuous baseline enforcement and drift detection. Those dimensions are carried jointly with this outcome by Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring (Configuration Policy Orchestration). Those three post-provisioning drift-monitoring outcomes complete CM-6(1) across its manage, apply, and verify functions for the compute, storage, and platform-service asset classes.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** resources are stood up through provisioning templates, hardened images, and landing-zone guardrails wherever the program operates, isolated enclaves included, and the approval gate that precedes deployment is a local process requiring no external connectivity.
- **Cyber-Physical System (OT/ICS):** omitted. This capability governs provisioning of compute, storage, and platform-service resources, and the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery are not provisioned through these mechanisms.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure:** the resource classes Secure-By-Default Provisioning creates with secure configuration settings already applied and that Provisioning Approval Workflows reviews before deployment.
- **Infrastructure-as-Code (IaC):** the provisioning templates and modules are where the secure defaults are actually encoded, so the code that creates a resource is as much in scope as the resource itself.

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

**Supplemental Guidance:** This activity is where the outcome's CM-6(1) (partial) mapping actually lands. It is tagged Automate because tool-driven provisioning templates and guardrails apply the secure baseline automatically at creation, replacing the manual post-provisioning hardening that would otherwise be required on every new resource.

The secure defaults it enforces are the design decision documented in the CMP. The continuous verification that those settings do not drift after provisioning is owned by Compute Configuration Monitoring, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring (Configuration Policy Orchestration) rather than here.

#### DI-2.1.2: Provisioning Approval Workflows

**Description:** Establish the approval workflow that reviews and authorizes each resource provisioning request, confirming the secure-by-default baseline and required tags are in place before the resource is deployed, and document the approval process in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation. It is the human approval gate that confirms Secure-By-Default Provisioning's CM-6(1) secure baseline before a resource is deployed. In the same way, Agent Identity Registration (AI Agent Identities, Identity domain) is a governed-provisioning step that relies on the controls around it rather than citing one itself. It is event-driven and Level 2 because the approval is exercised per provisioning request. It strengthens the provisioning gate rather than establishing the secure baseline that the mandatory Secure-By-Default Provisioning activity provides.

### DI-2.2: Asset Lifecycle Change Control

**Description:** Asset Lifecycle Change Control governs every modification to a provisioned compute, storage, or platform-service asset after it enters the inventory. Ensure no change reaches a resource without being reviewed, risk-assessed, approved, and validated against the secure baseline. It spans a standard change path of approval, impact analysis, pre-implementation testing, and post-change validation, plus an expedited emergency path that trades pre-approval for mandatory retrospective review so urgent changes still land in the change-control record rather than bypassing it. Ultimately, this keeps the secure posture Secure Resource Provisioning establishes from eroding one undocumented change at a time.

**NIST Control Mapping:**

- **CM-3 (partial):** cited at the base because Change Approval Workflow and Emergency Change Process together constitute the review, approve, disapprove, document, and expedite-with-retrospective-review clauses of the change-control process for the program's compute, storage, and platform-service assets. Post-Change Configuration Validation supplies the documented evidence that closes a change record, and no other outcome in the framework contributes to that same set of clauses for this asset scope. The clause this outcome does not reach is the coordination and oversight of configuration change control activities through a configuration change control element that convenes at a defined frequency. The Manage pillar's Configuration Control Board holds that clause, coordinating across this outcome's asset scope, Network Resource Configuration Governance's disjoint network-resource scope, and the Artificial Intelligence domain's System Prompt Governance's disjoint prompt scope alike.
- **CM-3(2) (full):** carried by Pre-Implementation Change Testing and Validation, which exercises and documents an approved change in a representative non-production environment before the implementation is finalized, matching the enhancement's own test-validate-document-before-finalizing sequence. Post-Change Configuration Validation is deliberately not the carrier. Confirming after the fact that a change applied as intended and left the asset on its secure baseline is conformance checking against an already-implemented change. That work contributes to the CM-3 base's documentation dimension rather than satisfying an enhancement whose whole point is that the testing precedes the change reaching production.
- **CM-4 (partial):** a distinct base control rather than a CM-3 enhancement, cited at the base for Change Risk Assessment, which analyzes a proposed change's security impact prior to implementation for the program's compute, storage, and platform-service assets. It is partial rather than full because the Artificial Intelligence domain's System Prompt Governance holds a disjoint slice of the same base control over the system prompt as its own asset class. There, a change's impact is what capability it grants or what boundary it removes rather than a blast-radius question about a provisioned resource. The Authorization Management capability's Security Impact Analysis (SIA) holds a third, system-level slice, judging a change's impact on the authorization as a whole, and this outcome's analysis is one of its inputs.
- **CM-4(1) (partial):** cited alongside CM-4 for Pre-Implementation Change Testing and Validation, since analyzing a change in a separate test environment before implementation is that enhancement's literal subject. It is partial because the analytical determination of a change's security impact remains Change Risk Assessment's under the CM-4 base, with the test environment supplying the empirical half rather than replacing the analysis.
- **Declined:** CM-4(2), verification of the controls a change touched, is not claimed here. The Authorization Management capability's Security Impact Analysis (SIA) holds it through its Post-Change Control Verification. Meanwhile, the post-implementation confirmation this capability performs runs against the asset's secure baseline through Post-Change Configuration Validation rather than as a per-control verification of the security functions the change affected.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** approval, impact analysis, pre-implementation testing, post-change validation, and the emergency path govern modifications to provisioned assets wherever the program runs them, isolated enclaves included, where the change record is maintained locally and requires no external connectivity.
- **Cyber-Physical System (OT/ICS):** omitted for the same reason as Secure Resource Provisioning, since this capability governs compute, storage, and platform-service assets rather than the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery.

**Affected Components:**

- **Compute, Storage/Database:** the provisioned resource classes whose every post-provisioning modification is routed through this outcome's approval, risk assessment, testing, and validation steps.
- **Application/API:** platform-service and application configuration changes follow the same change path and are validated against the same secure baseline once implemented.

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

**Supplemental Guidance:** This is where the outcome's CM-3 (partial) base obligation lands, namely the review, approval, and documentation process that governs changes to provisioned assets. That process is distinct from the coordination and standing oversight the Configuration Control Board holds. It also consumes the impact analysis Change Risk Assessment produces as an input to the approval decision. It is event-driven because approvals are exercised per change request rather than on a fixed cadence.

#### DI-2.2.2: Change Risk Assessment

**Description:** Analyze each proposed change for its potential security impact, including affected components, blast radius, and control implications, before implementation, and document the impact-analysis criteria and results in the CMP so the approval decision rests on an assessed risk.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The outcome's CM-4 (partial) mapping is the impact analysis performed before a change is implemented. It is scoped to the program's compute, storage, and platform-service assets and is disjoint from the Artificial Intelligence domain's System Prompt Governance, which performs the same analysis over the system prompt as its own asset class. This activity's output is the risk input Change Approval Workflow weighs when approving or disapproving a change. It is also the asset-level input the Authorization Management capability's Security Impact Analysis (SIA) judges against the authorization as a whole. It is not tagged Automate because the impact analysis is an analytical determination rather than a tool-driven scan or gate, even where dependency-mapping tooling assists it.

Its analysis is a prediction of what a change will do. Pre-Implementation Change Testing and Validation is where that prediction is checked against an actual execution of the change, which is why the CM-4(1) test-environment enhancement sits there rather than here.

#### DI-2.2.3: Pre-Implementation Change Testing and Validation

**Description:** Exercise each approved change in a non-production or staging environment representative of the target configuration, confirm it produces the intended result without breaking a dependent function or weakening a security control, and record the test evidence in the change record before the change is finalized in production.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's CM-3(2) (full) mapping and its CM-4(1) (partial) mapping. Testing, validating, and documenting a change before the implementation is finalized is CM-3(2) verbatim, and doing so in a separate environment is what CM-4(1) names.

It is the empirical counterpart to Change Risk Assessment's analytical impact determination. It is also the mirror image of Post-Change Configuration Validation, which checks conformance after the change has already reached production. A program that runs only the latter has no mechanism by which a bad change is stopped rather than merely detected.

The fidelity of the environment the test runs in determines whether the test is worth anything. Therefore, the staging environment's baseline, patch level, integrations, and security-control configuration are held to the same definitions Baseline Configuration Standards maintains for production rather than allowed to diverge into a convenient approximation.

Sometimes a change cannot be meaningfully tested outside production, which is the ordinary case for a singleton platform service or a hardware-dependent configuration. In that case, record it as a documented exception in the change record with the compensating verification actually performed, rather than leaving it as a silently skipped step.

The estimates are the heaviest in this outcome because the deliverable is a maintained non-production environment rather than a workflow. Standing one up representative enough to be predictive is an infrastructure build. Keeping it in step with production is an ongoing cost the sibling process activities do not carry.

Security patches and updates do not run through this path. Instead, they are tested through Patch Testing, Staged Rollout, and Rollback (Vulnerability and Patch Management, Configuration Policy Orchestration), which handles the volume and cadence of flaw remediation through pilot rings rather than through a per-change staging exercise.

#### DI-2.2.4: Post-Change Configuration Validation

**Description:** Validate after implementation that each change applied as intended and that the asset still conforms to its secure baseline by running post-change configuration and compliance checks, and capture the result in the change record before closing it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's CM-3 (partial) mapping. It supplies the documented evidence that a change was implemented as approved, which closes out the change record. It deliberately does not carry the outcome's CM-3(2) mapping, which belongs to Pre-Implementation Change Testing and Validation. This check runs on an asset the change has already reached, so it cannot satisfy an enhancement whose requirement is that testing precede finalization.

It is tagged Automate because tool-driven post-change configuration and compliance validation replaces the manual verification that a change applied correctly and did not drift the asset off its secure baseline. The baseline it validates against is the one Secure-By-Default Provisioning establishes and the Baseline Configuration Standards capability maintains.

#### DI-2.2.5: Emergency Change Process

**Description:** Define the expedited change path for urgent changes that cannot wait for the standard approval cycle, requiring documented justification at implementation and mandatory retrospective review and impact analysis afterward, and document the emergency-change criteria and after-the-fact review requirement in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is the emergency variant of configuration change control, carrying part of the outcome's CM-3 (partial) obligation. It cites the CM-3 base rather than an enhancement because SP 800-53 Rev 5 provides no CM-3 enhancement specific to expedited or after-the-fact emergency changes. The base control's change-control intent, applied with retrospective rather than prior review, is the most precise available citation. The Configuration Control Board's out-of-cycle path is how an emergency change reaches the board's own coordination and oversight clause without waiting on the standing cadence.

The retrospective review it requires reuses the same Change Approval Workflow and Change Risk Assessment steps applied after implementation rather than before.

### DI-2.3: Resource Decommissioning Governance

**Description:** Resource Decommissioning Governance ensures no compute, storage, or platform-service resource leaves the environment without being securely sanitized, deallocated, and stripped of every access path it held, so neither residual data nor a lingering credential survives its retirement. It also continuously finds orphaned resources, namely those still in the inventory that have outlived a valid owner, purpose, or business justification, and reconciles them to an owner or drives them into decommissioning rather than leaving them as unaccountable, unmonitored attack surface. As the terminal stage of the asset lifecycle, it forecasts when an asset's supported life will end and governs how that asset is then retired. Thus, it closes out the secure posture Secure Resource Provisioning establishes and Asset Lifecycle Change Control sustains, so retirement is as governed and as planned for as provisioning and change.

**NIST Control Mapping:**

- **MP-6 (partial):** cited at the base for the sanitization action itself, which wipes and reclaims a decommissioned resource so no residual data survives. It is partial for two reasons. First, this outcome sanitizes the program's compute, storage, and platform-service resources on retirement rather than the full physical-media-disposal breadth MP-6 also spans. Second, the access-reclamation dimension of decommissioning, which revokes the retired resource's identities, keys, and network access so no access path survives, relies on the Identity domain's deprovisioning controls rather than being independently controlled here.
- **MP-6(1) (partial):** covers the governed procedure that reviews, approves, tracks, documents, and verifies each sanitization action, carried by Secure Decommissioning Procedures alongside the sanitization itself. It is partial for the same two reasons MP-6 is, since the media scope stops short of full physical-media disposal and access reclamation depends on the Identity domain's deprovisioning controls.
- **CM-8 (partial):** cited at the base for Orphaned Resource Detection as an independent claim, distinct from the CM-8/CM-8(3) joint tracking the Asset Management discovery outcomes carry. Those outcomes detect components that are unrecorded or unauthorized, present in the environment but absent from the inventory. An orphaned resource, by contrast, is fully recorded and was authorized but has simply outlived a valid owner, purpose, or justification. Keeping the inventory accurate here means detecting and clearing these stale records rather than surfacing newly found ones. It is the same base control claimed independently by an unrelated, clearly-scoped outcome, in the manner CM-6 is claimed independently by Secure Resource Provisioning and by Identity Platform Threat Detection and Hardening.
- **SA-22 (partial):** cited at the base and carried by End-of-Life and End-of-Support Refresh Planning. It has no enhancements in SP 800-53 Rev 5 and is unclaimed anywhere else in the framework. Thus, leaving it out would leave the program with no owner for the obligation to replace components once vendor support ends and to document the risk mitigation justifying any that cannot be replaced. It sits here rather than in the vulnerability-management content because reaching end of support is a lifecycle event on a specific asset rather than a finding on a scan. The disposition it drives, namely refresh, upgrade, or preemptive retirement, is also this outcome's existing subject. It is partial because this outcome supplies the forecast, the disposition decision, and the continued-use justification record, while the replacement itself is executed through Secure Resource Provisioning and Secure Decommissioning Procedures. The risk-mitigation controls that let an unsupported component keep running safely come from Unpatchable/Legacy Asset Compensating Controls (Configuration Policy Orchestration), which the justification record points to rather than reproduces.
- **Declined:** CM-8(3) is not claimed here. This outcome is not a third voice in the joint claim the Asset Management discovery outcomes hold on it, and it takes no share of the CM-8(4) accountability-tag obligation Resource Tagging and Ownership Strategy owns in full.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** sanitization and deallocation on retirement, orphaned-resource detection against the inventory, and end-of-support forecasting all apply to the program's resources wherever they run, isolated enclaves included.
- **Cyber-Physical System (OT/ICS):** included, though narrowly, and it is the one place this outcome departs from the sibling Asset Lifecycle outcomes' exclusion of it. Secure Decommissioning Procedures and Orphaned Resource Detection still govern compute, storage, and platform-service resources rather than the OT and legacy devices covered by OT/Legacy Passive Protocol-Aware Discovery, which are retired through vendor and physical processes instead. However, End-of-Life and End-of-Support Refresh Planning does apply to that asset class, which is why the environment appears at the outcome level under the Deployment Type union rule. Excluding it would hide the forecast from precisely the population that most often reaches end of support while still in service, since OT and legacy equipment is where an unsupported component is likeliest to be found running.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Application/API:** the provisioned resource classes Secure Decommissioning Procedures sanitizes, deallocates, and strips of access on retirement, and that Orphaned Resource Detection scans the inventory for once they have outlived an owner, purpose, or justification.
- **OT/ICS Device:** reached by End-of-Life and End-of-Support Refresh Planning alone, which forecasts vendor end-of-support dates across OT and legacy equipment as well as the IT estate. The sanitization and orphan-detection activities do not extend to that asset class.

**Security Impact:** Moderate, since the Data domain's media sanitization procedures and the Identity domain's deprovisioning partly cover the residual data and access a retired resource could otherwise keep.

#### DI-2.3.1: Secure Decommissioning Procedures

**Description:** Establish the procedure that securely retires a resource by sanitizing or wiping its storage so no residual data remains, deallocating it, and reclaiming the identities, keys, and network access it held, and that tracks, documents, and verifies each retirement, and document the decommissioning and sanitization requirements in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The outcome's MP-6 (partial) and MP-6(1) (partial) mappings land here, the first covering the sanitization action and the second the review/approve/track/document/verify governance around it.

This activity is scoped to the logical teardown of compute, storage, and platform-service resources. The reclamation of the retired resource's identities, keys, and network access is executed through the Identity domain's deprovisioning controls, which is why the MP-6 mappings are partial rather than full.

It is not tagged Automate because the deliverable is the governed procedure itself rather than a tool-driven enforcement mechanism. That holds even where crypto-erase or automated deprovisioning tooling carries out the sanitization the procedure requires. It is event-driven because sanitization and reclamation are exercised per retirement rather than on a fixed cadence.

#### DI-2.3.2: Orphaned Resource Detection

**Description:** Deploy tool-driven detection that continuously scans the inventory for resources that still exist but have lost a valid owner, purpose, or business justification, such as stale, unattributed, or long-idle resources, route each finding to an owner for reconciliation or into the decommissioning procedure, and document the orphaned-resource criteria and disposition in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity's tool-driven scanning of the inventory for unowned, purposeless, or long-idle resources delivers the outcome's independent CM-8 (partial) mapping. It earns the Automate tag because it replaces the manual audit that would otherwise be needed to find them. The resources it surfaces are recorded and were authorized, which distinguishes this detection from the discovery outcomes' CM-8(3) hunt for unrecorded or unauthorized components.

Findings are dispositioned in one of two ways. The resource is either reconciled back to an accountable owner, drawing on the ownership metadata Resource Tagging and Ownership Strategy maintains, or driven into Secure Decommissioning Procedures for retirement. Either way, the loop between detection and decommissioning is closed.

It is Level 2 because Asset Management already meets the mandatory inventory obligation, while clearing recorded resources that have outlived their purpose strengthens accountability and reduces attack surface rather than independently gating ATO.

#### DI-2.3.3: End-of-Life and End-of-Support Refresh Planning

**Description:** Forecast which assets are nearing the vendor end-of-life and end-of-support dates on their inventory tags, drive each into a refresh, upgrade, or preemptive-isolation workflow early enough for the work to be funded and scheduled, and record in the CMP the justification, offsetting controls, and approving authority for any component authorized to stay in service after support ends.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SA-22 (partial) mapping and is the framework's only claim on that control.

Its input is the vendor end-of-life and end-of-support date the Tagging Framework (Resource Tagging and Ownership Strategy, Asset Management) requires on every asset. Thus, the forecast is a query against the inventory rather than an annual manual survey. An asset whose date was never populated is the failure mode to watch for, rather than a merely incomplete record.

The lead time the forecast triggers on is set from how long a refresh actually takes for that asset class rather than from the date itself. Replacing a fielded server, an OT controller, or a platform version the program's applications are written against is a procurement and engineering cycle measured in quarters. A notice that arrives the month support ends is a notice of a fait accompli.

Sometimes a component genuinely must remain in service unsupported. In that case, the documented justification and approval this activity produces is what SA-22 requires in place of replacement. That record names the specific offsetting controls applied under Unpatchable/Legacy Asset Compensating Controls (Configuration Policy Orchestration) rather than asserting that the risk is accepted in the abstract.

That makes the two the forward and reverse halves of the same problem. This activity is the forecasting and justification layer that should keep assets from arriving at an unsupported state unplanned. That outcome is the reactive compensating-control response for the ones that arrive there anyway.

It is not tagged Automate because the deliverable is the refresh decision and its justification record rather than the query that surfaces the candidates. It is event-driven because a disposition is raised per asset as its support date approaches rather than on a fixed cadence.

Recurring cost is Moderate because the refresh work the forecast triggers is a standing budget line rather than a one-time build, which is the entire reason the forecast has to run early enough to reach a funding cycle.

It applies to the OT and legacy asset class as well as to the IT estate, which is why Cyber-Physical System (OT/ICS) appears in the outcome's Deployment Type even though its sibling activities exclude it.

### DI-2.4: Controlled Maintenance and Support

**Description:** Maintenance is the one time someone is expected to open a system up, replace its parts, and run diagnostic tools against it, which is why it needs the same discipline as any other change to the estate. Document the program's maintenance procedures for IT assets, and schedule, approve, and record every maintenance action. Account for and sanitize anything that leaves the facility, and hold support agreements and spare parts sufficient to restore a failed component within the time the mission tolerates. This outcome covers the IT estate, since OT and legacy maintenance runs through the Identity domain's OT/Legacy Scheduled Maintenance-Window Access and remote vendor support runs through Access Process for Third-Party Support.

**NIST Control Mapping:**

- **MA-1 (partial):** the procedures half of the system maintenance policy and procedures requirement, while the policy tier is held by the Governance domain's Security Policy Framework, and the two are tracked together.
- **MA-2 (partial):** controlled maintenance for the IT estate. That covers scheduling, documenting, and reviewing maintenance records, approving and monitoring maintenance activities, approving removal of components from the facility and sanitizing their media first, and checking the affected controls afterward. It is partial alongside the OT and legacy slice OT/Legacy Scheduled Maintenance-Window Access holds, and the two are disjoint by asset class and tracked together.
- **MA-3 (full):** approving, controlling, and monitoring the maintenance tools used anywhere in the program and periodically reviewing the approved list, carried by Maintenance Tool Approval and Control. The OT slice's inspection of the tools it admits is the MA-3(1) and MA-3(2) work below rather than a second claim on the base.
- **MA-3(1) (partial):** inspecting the maintenance tools brought into IT facilities for improper or unauthorized modification, alongside the OT and legacy slice OT/Legacy Scheduled Maintenance-Window Access holds. The two are disjoint by asset class and tracked together.
- **MA-3(2) (partial):** checking media containing diagnostic and test programs for malicious code before use on IT assets, on the same division as MA-3(1).
- **MA-3(3) (full):** preventing the removal of maintenance equipment containing program information without sanitization, destruction, or an approved exemption, for equipment used on any asset class, since a facility exit check does not depend on what the equipment was connected to.
- **MA-6 (full):** obtaining maintenance support and spare parts for defined components within a defined time period of failure. No other outcome claims it.
- **Declined:** MA-4's nonlocal maintenance is held by Access Process for Third-Party Support, and MA-5's maintenance personnel by OT/Legacy Scheduled Maintenance-Window Access, while the escort of uncleared maintenance personnel is the PSO's.

**Deployment Type:**

- **On-Premises, Hybrid, Air-Gapped/Isolated:** the program maintains the hardware it owns wherever it runs, and an isolated enclave is where the spare parts and cleared maintainers have to be on hand rather than shipped in.
- **Cloud:** included for the maintenance the program performs on its own cloud-hosted components, while the provider's hardware maintenance is an inherited control verified through the Governance domain's Inherited Control Validation.
- **Cyber-Physical System (OT/ICS):** included for Maintenance Tool Approval and Control only, since the tool list and the exit check apply to equipment used on OT assets too. The rest of OT and legacy maintenance runs through OT/Legacy Scheduled Maintenance-Window Access.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Device/Workstation:** the IT asset classes whose maintenance, component removal, and repair this outcome governs.
- **OT/ICS Device:** for Maintenance Tool Approval and Control only, which governs the tools used on OT devices as well as IT assets.

**Security Impact:** Moderate, because the Data domain's media procedures and Resource Decommissioning Governance also govern sanitization of removed components, which leaves mainly the availability cost of unrecorded maintenance and missing spares.

#### DI-2.4.1: Maintenance Procedures Documentation

**Description:** Document the program's procedures for maintaining IT assets, covering scheduling, approval, on-site and off-site repair, component removal and sanitization, and post-maintenance checks, and record them in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-1 (partial) mapping for the procedures half. The procedures sit in the Configuration Management Plan (CMP) because maintenance is a change to the estate and runs through the same records, rather than in a separate maintenance document nobody reconciles with the change log.

#### DI-2.4.2: Controlled Maintenance Scheduling, Approval, and Records

**Description:** Schedule, approve, and record every maintenance action on IT assets, approve any removal of a component from the facility and sanitize its media first, and confirm afterward that the controls the maintenance touched still function.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-2 (partial) mapping. Sanitization of removed media follows the Data domain's Media Protection Policy and Procedures. In classified environments, failed storage media typically never leaves at all, since the program destroys it locally rather than returning it under warranty. Maintenance that changes a configuration is a change like any other and is flagged by the Governance domain's Security Impact Analysis (SIA), whose Post-Change Control Verification performs the check this activity requires.

#### DI-2.4.3: Support Agreements and Spare Parts

**Description:** Identify the components whose failure the mission cannot absorb, and hold support agreements and spare parts that restore each within a defined time of failure derived from the program's recovery objectives.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-6 (full) mapping. The restoration times come from the Recovery domain's Recovery Objective Definition (RTO/RPO) rather than from whatever the vendor's standard support tier happens to offer, and a component whose support agreement cannot meet its recovery objective needs a spare on hand. Classified and isolated environments usually need more spares on site, because cleared maintainers and approved replacement parts cannot be shipped in on a commercial schedule.

#### DI-2.4.4: Maintenance Tool Approval and Control

**Description:** Maintain the list of approved maintenance and diagnostic tools, inspect tools and test media brought into IT facilities before use, and prevent any maintenance equipment holding program information from leaving the facility unless it has been sanitized or destroyed or an exemption has been approved.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MA-3 (full), MA-3(1) (partial), MA-3(2) (partial), and MA-3(3) (full) mappings. A diagnostic laptop is the most likely thing to cross a classified boundary in both directions, which is why the exit check matters as much as the entry inspection. The OT and legacy population's entry inspection stays with the Identity domain's Maintenance Tool and Diagnostic Equipment Inspection. However, the approved list and the exit check here cover OT tools as well.

## DI-3: Baseline Configuration Standards

Baseline Configuration Standards defines what a secure configuration actually looks like for every class of asset the program operates. It translates architecture and configuration frameworks into concrete, deployable baselines, such as golden images, IaC templates, and cloud landing zones. Asset Lifecycle's Secure Resource Provisioning then applies these baselines at creation, and Configuration Policy Orchestration monitors them for drift afterward. The capability spans compute, storage, platform-service and application, and OT and legacy device baselines, adapting the same secure-by-design discipline to each asset class's constraints. For example, a container golden image and an OT vendor hardening guide look nothing alike, but both express the same underlying intent. In short, where Secure Resource Provisioning answers how a resource gets its secure defaults, this capability answers what those defaults are.

### DI-3.1: Secure Configurations

**Description:** Secure Configurations establishes the framework and methodology layer from which every concrete secure baseline is derived. It adopts the reference architecture and configuration-hardening frameworks the program's baselines are built on, defines the cloud landing zone scaffolding new resources deploy into, and builds the infrastructure-as-code mechanism that encodes those decisions as repeatable, deployable infrastructure. It does not produce any specific asset's golden image or baseline, since that work belongs to Secure Compute Baselines and its sibling outcomes, which consume the frameworks, landing zones, and IaC mechanism established here. Adopt and document the frameworks first, then stand up the landing zones and IaC templates that carry them into every environment, so downstream baselines express one consistent secure-by-design intent rather than each being invented from scratch.

**NIST Control Mapping:**

- **CM-2 (partial):** cited at the base because this outcome owns only the baseline-configuration framework and methodology, namely the reference architecture, configuration-hardening frameworks, landing zones, and IaC mechanism from which baselines are built. Establishing what a baseline configuration is derived from is the base control's own intent. It is partial because Secure Compute Baselines and the other sibling outcomes in this capability produce the concrete, per-asset-class baselines CM-2 also requires. Each of them claims CM-2 (partial) independently for its own asset class, whether compute, storage, platform services and applications, or OT and legacy devices. These are independent claims scoped to clearly different work rather than a single jointly-tracked obligation, in the same manner CM-6 is claimed independently by Secure Resource Provisioning and by Identity Platform Threat Detection and Hardening.
- **CM-2(2) (partial):** carried by Infrastructure-as-Code (IaC) Templates. The enhancement's subject is maintaining the baseline configuration's currency, completeness, accuracy, and ready availability through automated mechanisms, and a version-controlled IaC repository is precisely that mechanism. The baseline is the committed definition rather than a document updated after the fact, the commit history records what changed and when, and any engineer or assessor can retrieve the authoritative current definition on demand. It is partial because that automated-maintenance guarantee reaches only what the templates actually express, so a setting changed outside them is caught by the CM-6(1) drift monitoring in Configuration Policy Orchestration rather than by this enhancement. The claim is a third subject-split slice of CM-2(2), alongside the Artificial Intelligence domain's Experiment Tracking and Reproducibility and Reproducibility Controls, which hold it for the exploratory-run and training-run configurations respectively. The slice claimed here is the infrastructure definition those runs and every other workload execute on. This is also why the four IT-asset-class baseline siblings in this capability open no CM-2(2) claim of their own. Their baselines are expressed as, or deployed through, the version-controlled definitions this outcome's IaC mechanism maintains, so they inherit the automated-maintenance dimension from here rather than re-establishing it per asset class.
- **SC-24 (full):** the only claim of the control in the framework, carried by Fail-Secure State Definition, which defines the known state each component class fails to and preserves the state information recovery needs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the reference architecture, configuration frameworks, and IaC templates this outcome establishes are the derivation point for baselines in every environment the program operates. Cloud Landing Zones is the one activity narrower than this union, applying only to cloud environments.
- **Cyber-Physical System (OT/ICS):** omitted. The framework layer here targets the general compute, storage, platform-service, and application asset classes, while OT and legacy device baselines are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

**Affected Components:**

- **Compute:** the reference architecture and configuration-hardening frameworks adopted here are what every compute form factor's baseline is subsequently built to conform to, and the IaC templates are how those compute resources are defined and deployed.
- **Storage/Database:** the same architecture and framework decisions, expressed as IaC definitions, scaffold the program's storage and database resources before any storage-specific baseline is written against them.
- **Network Infrastructure:** Cloud Landing Zones builds the hardened account, subscription, and network scaffolding, with its policy-as-code guardrails, that new resources deploy into.
- **Infrastructure-as-Code (IaC):** Infrastructure-as-Code (IaC) Templates builds the version-controlled template mechanism itself, which is this sub-value exactly.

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

**Supplemental Guidance:** This activity, together with Configuration Frameworks, establishes the framework basis that carries the outcome's CM-2 (partial) mapping. It sets the architectural intent that Cloud Landing Zones and Infrastructure-as-Code (IaC) Templates then encode and that every downstream baseline conforms to. It is event-driven because the reference architecture is revised as the program's technology stack and approved patterns evolve rather than on a fixed cadence.

#### DI-3.1.2: Configuration Frameworks

**Description:** Select, tailor, and document the configuration-hardening frameworks the program's baselines derive from, such as CIS Benchmarks and DISA STIGs, as the authoritative source of the hardening settings each concrete baseline applies, and record the adopted framework and its tailoring in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping alongside Architecture Frameworks, providing the hardening-standard source Secure Compute Baselines and the sibling baseline outcomes each apply to their own asset class.

It is not tagged Automate because selecting and tailoring the framework is a definition activity, while the automated application and scanning of these settings live downstream in Secure Resource Provisioning and Configuration Policy Orchestration. It is event-driven because new benchmark and STIG versions are adopted as they are released rather than on a fixed calendar.

#### DI-3.1.3: Cloud Landing Zones

**Description:** Define and build the cloud landing zone architecture, namely the hardened account, subscription, and network scaffolding with policy-as-code guardrails, so new cloud resources deploy already inside a governed security boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** It is tagged Automate because the landing zone's guardrails are policy-as-code that continuously constrains and enforces the security boundary new resources land in, rather than a one-time manual configuration. These are the landing-zone guardrails Secure-By-Default Provisioning applies at resource creation.

This activity is cloud-only, which is why the outcome's Deployment Type is broader than this single activity. The reference architecture, configuration frameworks, and IaC templates it sits alongside also cover on-premises, hybrid, and air-gapped deployments.

#### DI-3.1.4: Infrastructure-as-Code (IaC) Templates

**Description:** Build the infrastructure-as-code template mechanism that encodes the adopted reference architecture, configuration frameworks, and landing zone decisions as version-controlled, repeatable, deployable infrastructure definitions.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** It is tagged Automate because infrastructure-as-code is a named automation-engineering practice that replaces manual, click-through infrastructure builds with repeatable, version-controlled definitions.

These are the IaC modules Secure-By-Default Provisioning consumes to bake secure defaults into every new resource at creation. This activity builds the mechanism, while Secure Compute Baselines and its sibling outcomes produce the concrete golden images and baselines that ride on it.

This activity carries the outcome's CM-2(2) (partial) mapping. Holding the baseline in a version-controlled repository makes its currency, accuracy, and ready availability automatic rather than a matter of whether anyone remembered to update a document. The four IT-asset-class baseline siblings in this capability inherit that same property instead of claiming the enhancement separately.

Realizing that claim means treating the repository as the authoritative baseline rather than one representation of it. Thus, an out-of-band change is an exception to be reconciled back into the templates rather than a new de facto baseline.

#### DI-3.1.5: Fail-Secure State Definition

**Description:** Define for each component class the known secure state it fails to on the failures the program identifies, configure components to reach that state and preserve the state information needed for recovery, and verify the behavior before relying on it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-24 (full) mapping. It is Level 2 because SC-24 is drawn into the High baseline only, and where the program's baseline is High, the activity is mandatory. Failing secure and failing safe can conflict, since a security gateway that fails closed can stop a control system that has to keep running. Where they do conflict, the OT case is resolved with the Recovery domain's Manual/Fail-Safe Operational Fallback Readiness rather than by defaulting to the security answer.

### DI-3.2: Secure Compute Baselines

**Description:** Secure Compute Baselines applies the framework layer Secure Configurations establishes to the program's compute assets, producing the concrete, hardened baseline each compute form factor is built from. These cover virtual desktop and virtual machine golden images, container golden images, the container orchestration platform's secure baseline, and the hardened configuration of the out-of-band management controllers embedded in the physical hardware they all run on. Each baseline conforms to the adopted reference architecture and configuration-hardening frameworks and strips the asset to only its mission-essential functionality, so every desktop, VM, container, cluster, and management controller starts from a known-hardened state. Secure Resource Provisioning deploys these baselines at creation, while confirming a running asset still matches one afterward is Configuration Policy Orchestration's job.

**NIST Control Mapping:**

- **CM-2 (partial):** the compute-specific slice this outcome owns is the golden images and orchestration baseline for the program's compute assets. It is scoped independently from Secure Configurations' claim on the framework and methodology and from the storage, platform services and applications, and OT and legacy device baseline outcomes. Each of those outcomes claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. Storage, database, platform-service, and application baselines are correspondingly out of scope here, belonging to the sibling Secure Storage Baselines and Secure Platform Services and Application Baselines outcomes. It is cited at the base rather than an enhancement because defining what a compute asset's baseline consists of is the base control's intent.
- **CM-6 (partial):** carried by Baseboard Management Controller (BMC) Hardening, the one activity here whose subject is a live device configuration rather than an image definition, for establishing and applying the controller's documented secure settings. It is cited at the base rather than CM-6(1) because a management controller is generally configured through its own interface or a vendor utility rather than through the automated apply-manage-verify pipeline the enhancement describes. Secure Resource Provisioning claims that pipeline for provisioned resources. Pairing CM-6 with IA-5 on one hardening activity follows the same reasoning the Identity domain's Directory and Tier 0 Infrastructure Hardening, under Identity Platform and Management, uses for domain infrastructure. It is an independent claim rather than a share of that outcome's, split cleanly by subject, since that outcome hardens the directory and certificate-authority tier while this activity hardens the server hardware's management plane.
- **CM-7 (partial):** hardening each compute baseline down to mission-essential services, ports, and software is exactly CM-7's least-functionality concern. It is cited at the base rather than an enhancement because building least functionality into the baseline image is the base control's intent, while CM-7's enhancements describe downstream runtime enforcement. Periodic review of functions under CM-7(1) is owned by Unapproved Service Usage Monitoring and Alerting (Configuration Policy Orchestration), and program-execution prevention and software allowlisting under CM-7(2) and CM-7(5) by Execution and Device Control (Endpoint Security). Those siblings carry the rest of the least-functionality obligation.
- **IA-5 (partial):** also carried by Baseboard Management Controller (BMC) Hardening, for replacing the vendor-default authenticator every such controller ships with. It is cited at the base because the obligation here is the change-default-authenticators requirement itself rather than any one enhancement's mechanism, the same level the Identity domain's OT/Legacy Device Identity Controls cites for its own default-credential remediation.
- **Declined:** CM-2(2) is not separately claimed here, though not because it fails to apply. Its automated maintenance of a baseline's currency, accuracy, and ready availability is delivered for these images by the version-controlled build and template definitions Secure Configurations' Infrastructure-as-Code (IaC) Templates maintains. That activity holds the CM-2(2) (partial) claim for this capability as a whole, so this outcome inherits that dimension rather than opening a duplicate claim on the same mechanism. CM-6(1) is likewise not claimed, because confirming that a fielded asset is still true to the baseline is distinct from both the definition work here and that enhancement, and is Compute Configuration Monitoring's drift scanning.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the four image and orchestration baselines apply across all four environments, since a golden image or cluster baseline is defined the same way wherever the compute estate runs. Cloud remains listed on the union rule even though Baseboard Management Controller (BMC) Hardening does not apply there. A cloud tenant has no reachable management controller on the provider's hardware, so that activity alone is scoped to the on-premises, hybrid, and air-gapped estate.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy device baselines are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

**Affected Components:**

- **Virtual Machine/Server:** Virtual Machine Golden Images defines the hardened base image for every server and workload virtual machine, and Baseboard Management Controller (BMC) Hardening covers the management plane of the physical server hardware those machines run on.
- **Container:** Container Golden Images defines the minimal, framework-conformant base images the program's containers are built from.
- **Container Orchestration Control Plane:** Container Orchestration Secure Baselines fixes the hardened control-plane and node configuration, Pod Security Standards, default network policies, and RBAC defaults for the program's clusters.
- **Virtual Desktop Infrastructure (VDI):** Virtual Desktop Golden Image maintains the authoritative hardened image for the virtual desktop form factor.
- **Application/API:** application images are layered onto the base container images Container Golden Images defines, so an application's runtime starting state is fixed by this outcome even though the application's own code remains the Application domain's concern.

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

It is not tagged Automate because the deliverable is the baseline image definition itself, a configuration artifact. Secure-By-Default Provisioning owns the automated application of this image at provisioning, and Configuration Policy Orchestration owns the automated drift scanning against it. It is event-driven because the image is re-baselined as framework versions, approved software, and security patches change.

#### DI-3.2.2: Virtual Machine Golden Images

**Description:** Build and harden the golden base images for the program's server and workload virtual machines, one per approved OS platform, applying the configuration-hardening framework, stripping each to only mission-essential functionality, and maintaining them as the authoritative VM baselines.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** These images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the virtual-machine form factor and are the hardened base images Secure-By-Default Provisioning deploys. They are re-baselined as OS releases, framework versions, and security patches require, which is why the ConMon cadence is event-driven rather than fixed.

#### DI-3.2.3: Container Golden Images

**Description:** Build and harden the program's base container images as minimal, framework-conformant images with unnecessary packages, shells, and services removed, from which application images are layered, and maintain them as the authoritative container baselines in the trusted registry.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** These base images contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the container form factor. A minimal base image stripped of unnecessary packages, shells, and services is least functionality applied at the image layer.

The build-time image scanning that gates images is owned elsewhere rather than by this baseline-definition activity, namely by the Application domain's pipeline security and Configuration Policy Orchestration's compliance scanning.

Provenance is likewise not established here. The assurance that an image running in the environment is the one this activity defined comes from the Application domain's Image Signing outcome (Development and Continuous Integration). Its Automated Image Signing in Build Pipeline binds a signature to every image the pipeline produces. Its Signature Verification Enforcement at Deploy refuses any image that is unsigned, invalidly signed, or signed by an unrecognized identity. As a result, a hardened base image is only as trustworthy as that signing chain makes it.

That inheritance is specific to the container form factor and does not extend to this outcome's Virtual Desktop Golden Image and Virtual Machine Golden Images activities, which have no equivalent Application-domain signing and verification path to draw on.

#### DI-3.2.4: Container Orchestration Secure Baselines

**Description:** Define the secure baseline for the container orchestration platform, covering the hardened control-plane and node configuration, Pod Security Standards, default network policies, and RBAC defaults for the program's clusters, and maintain it as the authoritative orchestration baseline, such as a hardened Kubernetes configuration.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the orchestration platform. It is a hardened control-plane, node, Pod Security, network-policy, and RBAC configuration that constrains the cluster to only necessary functions.

It is not tagged Automate because the deliverable is the baseline definition. The admission-controller and policy-engine enforcement that applies it at runtime belongs to the Application domain's Policy-as-Code Evaluation outcome (Development and Continuous Integration). Within that outcome, Admission/Policy-as-Code Engine Deployment places the engine in the cluster admission path. Policy Rule Authoring and Version Control expresses rules such as the Pod Security Standards and default network policies named here as version-controlled policy. Policy Violation Blocking and Exception Workflow decides how a violation blocks and how an exception is granted.

This outcome fixes what the cluster's baseline is, while that outcome is where it is enforced against a workload at admission time.

#### DI-3.2.5: Baseboard Management Controller (BMC) Hardening

**Description:** Bring the out-of-band management controllers in the program's physical compute hardware, namely iDRAC, iLO, IPMI, and Redfish interfaces, under a documented baseline that replaces every vendor-default credential, disables unneeded and legacy network-facing services, and binds each interface to a dedicated management network rather than one carrying production traffic, and maintain that definition as the authoritative BMC baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6 (partial) and IA-5 (partial) mappings and contributes to its CM-2 (partial) mapping as the baseline for the hardware management plane.

It is scoped narrowly on purpose, to a surface the rest of this domain's controls cannot see. A management controller runs its own processor, network stack, and web service below and independent of the host operating system. It stays powered whenever the chassis has power, and it can mount virtual media and reset or reimage the host. Thus, an EPP agent, a UEM policy, and a host firewall rule all sit above it, and none of them constrain it.

That combination of remote and total control over a server reachable on the network is why an unchanged vendor-default credential on a controller is a whole-host compromise rather than a hygiene finding. It is also why the credential replacement is called out here rather than folded into general hardening.

The network isolation this baseline requires is specified here but enforced elsewhere. Placing the management plane on a boundary that production traffic cannot cross is done through High-Risk Workload Isolation (Network Macro Segmentation, Network and Environment), whose own scope names administrative planes as a high-risk class. This activity states the requirement and the interface binding rather than reproducing that segmentation machinery.

Firmware for the controller itself is patched through Patching and Updates (Vulnerability and Patch Management, Configuration Policy Orchestration) alongside the host's other firmware rather than on a separate track.

It is not tagged Automate because the deliverable is the baseline definition and its application to the controller. It is event-driven because the baseline is revised as controller firmware versions, the vendor's own hardening guidance, and the adopted configuration framework change.

It does not apply to cloud-hosted compute, where the provider owns the hardware and no management controller is exposed to the tenant, which is the Deployment Type exception recorded at the outcome level.

### DI-3.3: Secure Storage Baselines

**Description:** Secure Storage Baselines takes that same framework and defines concrete secure baseline configurations for the program's data repositories wherever they run, namely cloud object and file storage, managed database services, and the on-premises file shares, SAN and NAS volumes, and self-hosted database instances that hold the same data inside an enclave. These baselines govern the repository's own configuration surface rather than encryption of the data it holds, which the Data domain's Default Data at Rest Encryption outcome owns. Specifically, they constrain who may reach, read, and export a repository, keep it off any network it has no reason to be reachable from, and enable the access and audit logging that makes its use reviewable, so every bucket, share, volume, and database instance starts from a known-hardened, non-exposed state. Provisioning applies these defaults the moment a repository is created, while drift away from them afterward is what Configuration Policy Orchestration watches for.

**NIST Control Mapping:**

- **CM-2 (partial):** what this outcome owns is the storage- and database-specific slice of the baseline-configuration obligation. That slice covers the secure default configurations for the program's cloud object storage, file storage, and managed database services. It also covers the on-premises file and block storage and self-hosted database instances that serve the same function where a managed service is unavailable or disallowed. The claim is scoped independently to the storage and database asset class, separate from Secure Configurations' claim on the framework and methodology and from the compute, platform services and applications, and OT and legacy device baseline outcomes. Each of those outcomes claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. The base is cited rather than an enhancement because writing down what a secure storage or database configuration must be is the base control's intent.
- **Declined:** CM-2(2) is not separately claimed, on the same basis as the other IT-asset-class baseline siblings. These storage and database baselines are expressed as the version-controlled service definitions Secure Configurations' Infrastructure-as-Code (IaC) Templates maintains. That activity holds the capability's CM-2(2) (partial) claim for the automated currency, accuracy, and ready availability of those definitions. Thus, the dimension is inherited here rather than re-claimed. CM-6(1) is separate from both the definition work and that enhancement, covering the ongoing confirmation that a live service still matches this baseline, which is Storage Configuration Monitoring's work. CM-7 is not claimed because these baselines govern secure default settings and exposure rather than stripping installed functions down to a least-functionality set.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the outcome covers both service classes wherever the program's repositories run. The two cloud activities target cloud-native storage and database services. Meanwhile, On-Premises Storage Secure Baselines and On-Premises Database Secure Baselines cover the file shares, SAN and NAS volumes, and self-hosted database engines that carry the same data.
- **Air-Gapped/Isolated:** applies through the on-premises activities specifically, and covering that class is not an optional extension for this framework's audience. A program operating a classified or air-gapped enclave may hold most of its data on exactly those repositories. A storage baseline scoped only to cloud services would leave its largest data concentration with no documented configuration standard at all.
- **Cyber-Physical System (OT/ICS):** omitted. Baselines for the OT and legacy asset class, storage attached to it included, are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

**Affected Components:**

- **Database Service:** Cloud Database Secure Baselines and On-Premises Database Secure Baselines fix the secure default configuration of the managed and self-hosted database engines respectively.
- **Object/File Storage:** Cloud Storage Secure Baselines and On-Premises Storage Secure Baselines govern the access exposure, network isolation, and audit logging of the program's object stores, file shares, and SAN and NAS volumes.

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

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the object- and file-storage service class.

It is not tagged Automate because the deliverable is the baseline configuration definition itself. Secure-By-Default Provisioning owns the automated application of these settings at provisioning, and Configuration Policy Orchestration owns the drift scanning against them. Encryption of the objects and files the service holds is out of scope here and is owned by the Data domain's Default Data at Rest Encryption outcome. It is event-driven because the baseline is revised as the provider's storage-service features and the adopted configuration framework change.

#### DI-3.3.2: Cloud Database Secure Baselines

**Description:** Define and maintain the secure baseline configuration for the program's managed database services, which disables public network exposure, enforces private connectivity and firewall restrictions, and enables native audit and diagnostic logging, as the authoritative database-service baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the managed-database service class.

It enables the database service's own native audit and diagnostic logging as a secure default. The Operate pillar owns aggregation and analysis of those logs rather than defining them here. Encryption of the stored data, including transparent data encryption, belongs to the Data domain's Default Data at Rest Encryption outcome. It is event-driven because the baseline is revised as the managed-database offering's features and the adopted configuration framework change.

#### DI-3.3.3: On-Premises Storage Secure Baselines

**Description:** Harden the program's on-premises file and block storage into a documented baseline that scopes share and export permissions to named hosts and identities, removes anonymous and legacy-protocol access paths, confines the array's management interfaces to the management network, and enables file-access audit logging, and maintain it as the authoritative on-premises storage baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the on-premises file and block storage class. It exists because the exposure it governs has no cloud analogue to inherit from. A file share's permitted-host export list, its authentication requirements, and whether it still answers to a legacy protocol version are decisions made on the array and the file server. They are not settings a provider defaults for the program.

Legacy protocol versions deserve explicit treatment rather than being folded into a general hardening statement, since an unauthenticated or downgraded share protocol left enabled for one application's benefit is reachable by everything else on the same segment.

Encryption of the data these volumes hold is out of scope here and is owned by the Data domain's Default Data at Rest Encryption outcome. However, volume encryption is not a substitute for a correct export list, because an authorized-but-wrong reader is authenticated to the decrypted view.

It is not tagged Automate because the deliverable is the baseline definition itself, with automated application owned by Secure-By-Default Provisioning and drift scanning by Configuration Policy Orchestration. It is event-driven because the baseline is revised as array firmware, supported protocol versions, and the adopted configuration framework change.

#### DI-3.3.4: On-Premises Database Secure Baselines

**Description:** Establish the hardening standard for the program's self-hosted database instances, covering removal of default and sample accounts, schemas, and demonstration databases, least-privilege role and object grants, restriction of the listener and its network exposure to authorized application hosts, and enablement of the engine's native audit logging, and maintain it as the authoritative self-hosted database baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) mapping for the self-hosted database class.

A managed database service arrives with audit logging, network restriction, and account hygiene available as service-level switches. A self-hosted engine, on the other hand, arrives with permissive defaults and a documented installation that nobody is obliged to depart from. Therefore, the baseline here has to state each of those decisions explicitly rather than assume a secure starting point.

Native audit logging is the item most often deferred and the most consequential to defer. The engine is the only vantage point from which a privileged query against sensitive tables is visible at all. Aggregation and analysis of those records is owned by the Operate pillar rather than defined here.

Transparent data encryption and any other encryption of the stored data belongs to the Data domain's Default Data at Rest Encryption outcome and is deliberately not duplicated. It is event-driven because the baseline is revised as engine versions, the vendor's own security guidance, and the adopted configuration framework change.

### DI-3.4: Secure Platform Services and Application Baselines

**Description:** Secure Platform Services and Application Baselines extends the same framework to cloud service categories beyond compute and storage, namely managed platform services, PaaS offerings, and serverless functions, and to the infrastructure- and runtime-configuration surface of the applications the program hosts, whether the program built the application itself or deploys it as a self-hosted third-party or COTS product. These baselines harden how a service or application is deployed and configured on its hosting platform, not how its code is written, which the Application domain's code-level SDLC security controls govern where the program owns that code. Specifically, they disable unnecessary features and default public endpoints, strip sample content and unneeded management interfaces, and enforce secure default settings so each service and application starts from a known-hardened state. Provisioning bakes these settings in at deployment time, while catching a platform service or application that has since drifted off them is Configuration Policy Orchestration's job.

**NIST Control Mapping:**

- **CM-2 (partial):** cited for the platform-service- and application-configuration slice of the baseline-configuration obligation this outcome owns, namely the secure default configurations for managed cloud platform services and for how applications are deployed and configured on their hosting platform. That claim is independent and scoped to this asset class, distinct from Secure Configurations' claim on the framework and methodology and from the compute, storage, and OT and legacy device baseline outcomes. Each of those outcomes claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. It is cited at the base rather than an enhancement because fixing what a platform service or application-hosting configuration must look like is the base control's intent.
- **CM-7 (partial):** disabling unnecessary platform-service features, default public endpoints, and default integrations, and stripping application-hosting runtimes of sample content and unneeded management interfaces, is exactly CM-7's least-functionality concern applied at the platform and application-hosting layer. That makes this outcome a second independent CM-7 (partial) claimant alongside Secure Compute Baselines. It is cited at the base rather than an enhancement because building least functionality into the baseline is the base control's intent. Meanwhile, CM-7(1)'s periodic review of enabled functions is owned by Unapproved Service Usage Monitoring and Alerting (Configuration Policy Orchestration).
- **Declined:** CM-2(2) is not separately claimed, for the reason its sibling baseline outcomes give. The mechanism that keeps these definitions current, accurate, and readily available is the version-controlled template repository Secure Configurations' Infrastructure-as-Code (IaC) Templates maintains, which carries the capability's CM-2(2) (partial) claim. Thus, this outcome inherits that dimension instead of duplicating it. CM-6(1) is a further, distinct concern, namely the live conformance check against these baselines, and belongs to Platform Services and Application Configuration Monitoring.

**Deployment Type:**

- **Cloud:** Cloud Platform Services Secure Baselines is cloud-only, covering the managed platform services, PaaS offerings, and serverless functions that exist only in a provider's environment.
- **On-Premises, Hybrid, Air-Gapped/Isolated:** Secure Application Baselines also applies to application deployments in these environments. That includes a self-hosted third-party or COTS application the program deploys and operates on its own infrastructure, such as a self-hosted Confluence or Jira instance. This baseline governs that application's hosting-platform configuration on the same terms as an application the program built itself.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy device baselines are established by Secure OT/Legacy Device Baselines under their own vendor-hardening approach.

**Affected Components:**

- **First-Party/Custom Application Code:** Secure Application Baselines fixes the deployment and runtime configuration of the applications the program builds, the hardened application-server, web-server, and runtime settings they are hosted on rather than the code itself.
- **Self-Hosted Third-Party Application (COTS):** the same activity governs a self-hosted third-party or COTS product on identical terms, since it presents the same hosting-platform configuration surface even though it offers no program-owned code path at all.
- **Serverless/Platform Service:** Cloud Platform Services Secure Baselines defines the secure defaults for the managed platform, serverless, integration, and messaging services this sub-value names.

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

**Supplemental Guidance:** These baselines contribute to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the managed-platform-service class. Disabling unnecessary service features and default public endpoints is least functionality applied at the platform-service layer. This activity is cloud-only, which is why the outcome's Deployment Type is broader than this single activity. It is event-driven because the baselines are revised as the provider's platform-service features and the adopted configuration framework change.

#### DI-3.4.2: Secure Application Baselines

**Description:** Define and maintain the secure infrastructure- and runtime-configuration baseline for how applications are deployed on their hosting platform, covering hardened application-server, web-server, and runtime settings, disabled sample and default content, and restricted management interfaces, as the authoritative application-hosting baseline for both applications the program builds and self-hosted third-party or COTS applications it deploys and operates, distinct from the Application domain's code-level security controls.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This baseline contributes to the outcome's CM-2 (partial) and CM-7 (partial) mappings for the application-hosting configuration surface. A hardened runtime, disabled default content, and restricted management interfaces are least functionality applied at the hosting layer.

Its scope is the application's deployment and runtime configuration, not its code, since SAST, dependency and container-image scanning, and the rest of the SDLC-focused controls are owned by the Application domain and are not repeated here.

This holds regardless of who wrote the application's code. A self-hosted third-party or COTS product the program deploys and operates has the same hosting-platform configuration surface as an application the program built. That is true even though it has no program-owned code path for the Application domain's SDLC controls to govern at all.

Unlike the cloud-only Cloud Platform Services Secure Baselines, this activity applies across on-premises, hybrid, and air-gapped application deployments as well, which is why the outcome-level Deployment Type spans all four environments. It is event-driven because the baseline is revised as runtime versions, the adopted configuration framework, and approved application-platform settings change.

### DI-3.5: Secure OT/Legacy Device Baselines

**Description:** Secure OT/Legacy Device Baselines carries the same baseline-configuration discipline to operational-technology and legacy devices on the terms the equipment allows. These devices cannot be hardened against the generic CIS and STIG benchmarks the sibling baselines derive from, and many of them cannot be configured directly at all. Adopt the device vendor's own published hardening guidance as the baseline where a device can be configured, define a baseline of compensating controls around the devices that cannot, and establish the approved firmware and patch level for each device model as a documented standard. Build and maintain these baselines so the OT and legacy asset class starts from a known-good, vendor-appropriate posture that Configuration Policy Orchestration can monitor actual devices against, just as the compute, storage, platform-service, and application baselines do for reachable IT assets.

**NIST Control Mapping:**

- **CM-2 (partial):** cited for the OT- and legacy-device slice of the baseline-configuration obligation this outcome owns, namely the vendor hardening baselines, compensating-control baselines, and firmware/patch-level baselines for the program's OT and legacy asset class. This is the fifth independent CM-2 (partial) claimant in this capability, scoped to that asset class and distinct from Secure Configurations' claim on the framework and methodology and from the compute, storage, and platform services and applications baseline outcomes. Each of those outcomes claims CM-2 (partial) on its own asset class rather than as part of one jointly-tracked obligation. The base is cited rather than an enhancement because a vendor hardening guide, a compensating-control baseline, and an approved firmware level are the baseline configuration itself, which is the base control's intent. The OT-specific twist is that a non-agentable device that cannot itself be configured still receives a documented baseline under CM-2. That baseline is realized as the compensating controls required around the device rather than as settings applied on it, which is the honest reading of "baseline configuration" for hardware that cannot hold one natively.
- **Declined:** CM-2(2) is doubly inapplicable to this asset class, since the automated mechanism it requires for maintaining a baseline's currency and accuracy is exactly what a non-agentable device cannot host. That same non-agentability keeps OT Baseline Configuration Drift Detection at CM-6 rather than CM-6(1). CM-7 is not separately claimed as it is by the compute and platform-service baseline siblings, because the vendor's hardening guide is adopted wholesale as the device's baseline configuration rather than the program conducting its own least-functionality stripping. CM-8 is not reopened for the firmware/patch baseline because that is a configuration-baseline concern rather than the component-existence concern already carried jointly by Asset Management's OT/legacy discovery outcomes and by Resource Decommissioning Governance's Orphaned Resource Detection.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** OT and legacy equipment runs in these environments rather than being cloud-hosted. This is the one outcome in Baseline Configuration Standards whose Deployment Type includes Cyber-Physical System (OT/ICS), the named destination for the OT/legacy baseline exclusions the four sibling outcomes each defer here.

**Affected Components:**

- **OT/ICS Device:** OT/ICS Vendor Hardening Guide Adoption sets the authoritative configuration for each device that can be hardened directly, and Firmware Version and Patch-Level Baseline Tracking sets the approved version standard for every device model in the class.
- **OT/ICS Zone-Conduit Segmentation (IEC 62443):** Compensating Control Baseline Definition requires network-layer isolation around the devices that can hold no configuration of their own. The mechanism itself, namely network-based device identity verification and gateway-based credential proxying, is owned by the Identity domain's OT/Legacy Device Identity Controls under Non-Person Entity Identity Protection. This outcome states what the compensating-control baseline requires rather than re-implementing it.
- **OT/ICS Passive Network Monitoring:** the same compensating-control baseline requires passive protocol-aware monitoring of those devices. That mechanism is owned by OT/Legacy Passive Protocol-Aware Discovery under Asset Management in the Device and Infrastructure domain, and it is formalized here into a documented standard rather than re-defined.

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

**Supplemental Guidance:** This activity does for OT and legacy devices what Configuration Frameworks does for IT assets. It carries the outcome's CM-2 (partial) mapping for the OT and legacy devices that can be hardened directly. It is sourced from the device vendor rather than a generic industry benchmark because OT devices' safe configuration options are vendor- and model-specific in a way IT assets' are not. Applying a generic benchmark could disable functions the process depends on.

It covers only the configurable subset of the asset class. Devices that can carry no vendor-hardenable configuration at all are handled by Compensating Control Baseline Definition instead. It is event-driven because vendor hardening guides are adopted and revised as the vendor publishes new versions rather than on a fixed cadence.

#### DI-3.5.2: Compensating Control Baseline Definition

**Description:** Define and document the baseline of compensating controls required around each OT and legacy device that cannot be hardened or configured directly at all, namely network-layer isolation, gateway-based protection, and passive monitoring, to stand in for the device-level baseline the device itself cannot support, and record the baseline in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2 (partial) mapping for the non-agentable devices that no vendor hardening guide reaches or that are too fragile or constrained to modify. For these devices the baseline still exists, but it is expressed as the required controls around the device rather than settings on it.

It draws on compensating-control mechanisms other outcomes already implement and formalizes them into a documented standard rather than re-defining them. Namely, it uses passive protocol-aware monitoring from OT/Legacy Passive Protocol-Aware Discovery (Asset Management), along with network-based device identity verification and gateway-based credential proxying from OT/Legacy Device Identity Controls (Non-Person Entity Identity Protection). Its deliverable is what the compensating-control baseline requires for a given device class, which is why the control type is Documentation.

#### DI-3.5.3: Firmware Version and Patch-Level Baseline Tracking

**Description:** Establish and maintain the approved firmware version and patch level for each OT and legacy device model as a documented baseline, separate from applying the patches themselves, so downstream drift and compliance monitoring has a known-good version standard to check actual devices against, and record the baseline in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's CM-2 (partial) mapping. The approved firmware and patch level is a configuration-baseline concern, which is why it maps to CM-2 rather than reopening CM-8.

Component-existence inventory for the OT and legacy asset class is already carried jointly by Asset Management's discovery outcomes and by Resource Decommissioning Governance's Orphaned Resource Detection. This activity baselines the version each device should be at rather than tracking whether the device exists.

It owns knowing and documenting what the correct baseline version should be. Actually applying firmware and patches to reach it is a separate vulnerability- and patch-management concern. Specifically, it is owned by the OT/ICS Vendor-Validated Patch Remediation activity of the Vulnerability and Patch Management outcome later in Configuration Policy Orchestration. That activity applies a vendor-validated update inside a coordinated maintenance window and treats the version documented here as the target it is applying toward.

Checking live devices against this documented baseline is in turn the job of the OT Baseline Configuration Drift Detection outcome's passive drift monitoring. That monitoring is also how the program confirms a device actually reached the approved level after a window. It is event-driven because the approved baseline version is revised as vendors release new firmware and the program approves it.

## DI-4: Configuration Policy Orchestration

Configuration Policy Orchestration is where the static baselines that Baseline Configuration Standards defines, and that Asset Lifecycle's Secure Resource Provisioning applies at creation, become a continuously enforced posture rather than a one-time snapshot. It manages endpoint device compliance through a unified endpoint management platform, restricts and monitors for unnecessary or unapproved services, and watches every asset class's live configuration for drift away from its documented baseline. It also manages the vulnerability and patch lifecycle for everything that baseline covers. The response to drift depends on the asset. First, where an IT asset can be automatically remediated back to its baseline, this capability closes that loop directly. Second, where an OT or legacy device cannot be remediated the same way, it falls back to passive, read-only drift detection with human notification. Third, where a device cannot be patched at all, compensating controls, largely inherited from the Network and Environment domain, substitute for the fix that is not possible. Ultimately, this is the capability that keeps "secure by default" from decaying into "secure at creation only."

### DI-4.1: Device Compliance

**Description:** Device Compliance manages the configuration compliance of the program's managed end-user devices, namely laptops, desktops, and mobile devices, through a unified endpoint management platform. It turns the end-user-device baselines that Baseline Configuration Standards defines and Secure Resource Provisioning applies into a continuously verified device posture. Determine and record whether personally-owned devices may connect to program systems at all, stand up the UEM/MDM platform and enroll every managed device under it, define what a compliant device is, scan enrolled devices against that definition, and remediate the ones that fall out of compliance, including issuing a dedicated travel configuration to devices bound for high-risk locations and checking them again on return. As the end-user-device arm of ongoing configuration enforcement, it covers the managed device fleet rather than the server, cloud, and platform-service configuration that later outcomes in this capability watch for drift.

**NIST Control Mapping:**

- **AC-19 (partial):** held nowhere else across the Protect, Operate, or Manage pillars. This is the only outcome whose subject is the managed mobile-device fleet, so leaving it unclaimed would leave a mobile-device control family with no owner at all. It is carried at the base by Unified Endpoint Management together with Compliance Remediation. Establishing the configuration requirements and connection conditions for mobile devices and then authorizing, or refusing, a device's connection on that basis is what enrollment plus conditional-access enforcement does. It is partial because the control's mobile-device scope is a subset of the laptop, desktop, and mobile fleet this outcome manages as a whole. It is also partial because the access consequence of a failed check is enforced through the Identity domain's conditional-access machinery rather than redefined here.
- **AC-19(5) (partial):** likewise held nowhere else in the framework, carried by Compliance Policy Definitions and Configuration Compliance Scanning. Their disk-encryption criterion and its continuous evaluation are the enhancement's full-device encryption requirement expressed as a compliance state, while the jailbreak and root-status criterion alongside it guards the platform integrity that encryption rests on. It is partial on the same two grounds as the base control.
- **AC-20 (partial):** held nowhere else in the framework, carried by Personally-Owned Device (BYOD) Posture Determination, which establishes the terms on which any system outside the program's control may be used to access program systems. For most programs at the classification levels the SABER serves, that determination resolves to a documented prohibition rather than a set of permitted conditions. It is partial because the control's scope also covers organization-external systems the program does not own in any form, including partner and contractor infrastructure. Their authorization runs through the Identity domain's external-access content rather than through a device-posture determination. It is claimed here rather than in the Identity domain because the subject is which physical devices may be present on program systems, which is this outcome's fleet question. Enforcement of the resulting decision, however, is carried out by the Identity domain's conditional-access machinery and the Network and Environment domain's network-admission controls rather than redefined here.
- **AC-20(3) (partial):** also held nowhere else, cited on the same activity but only for the narrower case where the AO permits non-organizationally-owned devices under restricted conditions. It is partial for AC-20's reason and because the enhancement is exercised at all only if the determination lands on a conditional allowance.
- **AC-20(1) (partial):** carried by the same activity, since any exception the AO grants permits an external device only after its required controls are verified against the compliance policy and the approval is retained in the CMP. It is partial for AC-20's reason and because, like AC-20(3), it is exercised only when the determination permits an external device at all.
- **AC-20(2) (partial):** also carried by Personally-Owned Device (BYOD) Posture Determination, whose record states whether program-controlled portable storage may be used on any external system, and for most programs states that it may not. It is partial because keeping program media off external systems in practice also depends on the media-handling rules users accept through the Governance domain's Rules of Behavior and Acceptable Use Policy.
- **CM-2(7) (partial):** held nowhere else in the framework, carried by High-Risk Travel Device Configuration. That activity issues dedicated, minimal configurations to managed laptops and mobile devices traveling to high-risk locations and inspects or reimages them before they reconnect on return. It is partial because deciding which locations count as high risk, and briefing the traveler, belongs to the PSO rather than to device management.
- **CM-6(1) (partial):** cited rather than the CM-6 base control because the UEM platform automatically applies, manages, and verifies configuration settings on managed end-user devices. That is the automated triad the enhancement names, which the base does not capture as precisely. It is marked partial because this is the Device/Workstation share of a program-wide CM-6(1) obligation. That share is an independent claim scoped to managed end-user devices via UEM, deliberately not tracked jointly with the server, cloud, and platform-service configuration-drift outcomes later in this capability. Those outcomes carry their own asset classes' ongoing configuration monitoring. It is also distinct from Secure Resource Provisioning's CM-6(1) (partial) claim, which covers only the provisioning-time application dimension for compute, storage, and platform-service resources, a different asset class and a narrower dimension.
- **CM-6(2) (partial):** cited at the enhancement level for the Compliance Remediation activity's automated response to non-compliant devices, since responding to a device's drifted or unauthorized configuration is precisely CM-6(2)'s scope, more so than the CM-6 base.
- **Declined:** SC-28(1) is deliberately not reopened for the same device encryption, since the Data domain's Default Data at Rest Encryption holds the volume and disk tier. What is claimed here is the mobile-device-specific requirement and its verification rather than the cryptography beneath it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the managed end-user device fleet is enrolled, evaluated, and remediated through the UEM platform wherever the program operates, an isolated enclave included, where the platform runs locally against the devices it manages.
- **Cyber-Physical System (OT/ICS):** excluded. These are managed end-user devices rather than OT or legacy equipment. Ongoing configuration monitoring for the non-agentable OT and legacy asset class is handled by the passive, read-only OT Baseline Configuration Drift Detection outcome later in this capability rather than through UEM enrollment.

**Affected Components:**

- **Managed Device (Laptop/Desktop):** the laptops and desktops enrolled under the UEM platform and continuously evaluated against the compliance policy this outcome defines.
- **Mobile Device:** the managed mobile fleet, which is the sole subject of the outcome's AC-19 and AC-19(5) claims and of the full-device encryption and jailbreak and root-status criteria that carry them.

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

**Supplemental Guidance:** This activity carries the outcome's AC-20 (partial) mapping and, where the determination lands on a conditional allowance, its AC-20(3) (partial) mapping. It also carries the outcome's AC-20(1) (partial) and AC-20(2) (partial) mappings, since any exception permits an external device only after its controls are verified, and the same record states whether program-controlled portable storage may be used on external systems at all.

Its purpose is to force the determination to be made and recorded rather than to assume an answer. For the classified and program-controlled environments this framework is written for, the answer is almost always that personally-owned devices are prohibited from connecting to program systems and networks outright. However, a prohibition that exists only as an unwritten assumption is one nobody can be held to and that cannot be assessed against. It also quietly erodes the first time an unclassified collaboration tool is stood up and someone asks whether a phone can reach it.

Documenting the prohibition is what AC-20 actually asks for, since the control's subject is the terms and conditions under which external systems may be used. In other words, "none are permitted" is a valid and assessable answer to that question, while an undocumented silence is not.

Where the AO does permit a narrow exception, it is typically for an unclassified administrative or collaboration system rather than for anything holding program data. The exception is written with the same specificity as the prohibition it departs from. It states which systems, which data, which device conditions, and what happens when a device stops meeting them, which is the restricted-use posture AC-20(3) describes.

Enforcement of either answer is not performed here. A prohibition is realized through the Identity domain's conditional-access requirement that a device be enrolled and compliant, and through the Network and Environment domain's network-admission controls. This activity supplies the determination those mechanisms are configured to carry out. It is a Documentation activity for that reason, and it is event-driven because the posture is revisited when the program's system inventory, classification footprint, or AO guidance changes rather than on a fixed cadence.

#### DI-4.1.2: Unified Endpoint Management

**Description:** Stand up the unified endpoint management (UEM/MDM) platform and enroll the program's managed laptops, desktops, and mobile devices under it, establishing the platform that automatically applies and enforces device configuration policy across the enrolled fleet.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Extensive

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This platform is the management-and-application substrate the outcome's CM-6(1) (partial) mapping rests on. It continuously pushes and enforces the device configuration policy Compliance Policy Definitions specifies, standing in for manual, device-by-device configuration, which is why it is tagged Automate.

It also carries the outcome's AC-19 (partial) mapping alongside Compliance Remediation, since enrollment is the mechanism by which a mobile device's configuration requirements and connection conditions are established and its connection authorized.

Compliance state for the devices it enrolls is evaluated by Configuration Compliance Scanning and acted on by Compliance Remediation.

The estimates here are the heaviest in the capability by design. Standing up a UEM/MDM platform is a new platform adoption rather than configuration within an existing one. Enrolling every managed laptop, desktop, and mobile device also touches every user in the program. That puts Level of Effort at Extensive and one-time cost at High as a budget-approved platform line item. Time Estimation is Long-term because enrollment proceeds in waves across user populations and device types rather than as a single cutover. Recurring cost is Moderate because UEM/MDM platforms typically carry an ongoing per-device subscription distinct from that initial deployment.

#### DI-4.1.3: Compliance Policy Definitions

**Description:** Define the compliance policy the UEM platform evaluates each managed device against, namely disk encryption enabled, passcode and screen-lock complexity, minimum OS and patch level, jailbreak or root status, and required security agents present, and document those compliance criteria in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** These definitions are the device-configuration baseline the outcome's CM-6(1) (partial) mapping enforces. They are derived from the end-user-device baselines Baseline Configuration Standards establishes and expressed as the concrete compliance rules the UEM platform checks.

The disk-encryption criterion among them is also where the outcome's AC-19(5) (partial) mapping originates. The enhancement's full-device encryption requirement for mobile devices is stated here as a compliance rule and then evaluated continuously by Configuration Compliance Scanning.

It is not tagged Automate because defining the compliance criteria is a definition activity, while the automated evaluation and enforcement of those criteria live in Configuration Compliance Scanning and Compliance Remediation. It is event-driven because the policy is revised as approved OS versions, patch levels, and device-security requirements change.

#### DI-4.1.4: Configuration Compliance Scanning

**Description:** Continuously evaluate every enrolled device against the defined compliance policy and flag each non-compliant device, so that drift away from the device baseline surfaces as an actionable compliance state rather than going unnoticed.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the verification dimension of the outcome's CM-6(1) (partial) mapping. It is tagged Automate because the UEM platform evaluates device compliance state automatically, replacing manual per-device inspection. The non-compliant devices it flags are what Compliance Remediation acts on.

It carries the verification half of the outcome's AC-19(5) (partial) mapping as well, since the encryption requirement Compliance Policy Definitions states is only a claim until this scan confirms it holds on each enrolled device. Its check is against the compliance policy Compliance Policy Definitions maintains rather than a baseline it derives itself.

#### DI-4.1.5: Compliance Remediation

**Description:** Remediate non-compliant devices automatically by re-pushing the required configuration, quarantine or block through conditional access any device that cannot be brought back into compliance until it is, and document the remediation actions and enforcement thresholds in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-6(2) (partial) mapping. Responding to a device's drifted or unauthorized configuration by re-enforcing policy or cutting off access is precisely CM-6(2)'s respond-to-unauthorized-changes function. It is cited as an enhancement because it describes the automated response more precisely than the CM-6 base.

It also carries the enforcement half of the outcome's AC-19 (partial) mapping alongside Unified Endpoint Management. Quarantining or blocking a device that cannot be brought back into compliance is the condition on a mobile device's connection that the control requires be applied rather than merely stated.

It is tagged Automate because the UEM platform drives remediation and conditional-access enforcement rather than manual intervention, acting on the non-compliant devices Configuration Compliance Scanning flags. The conditional-access blocking it invokes is enforced through the Identity domain's machinery rather than redefined here. The remediation thresholds and the actions taken at each are the policy decision documented in the CMP.

#### DI-4.1.6: High-Risk Travel Device Configuration

**Description:** Issue managed laptops and mobile devices traveling to locations the PSO designates as high risk with a dedicated, minimal travel configuration, inspect or reimage each device before it reconnects to program systems on return, and document the travel configuration and return procedure in the CMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(7) (partial) mapping. A device that travels to a high-risk location should be assumed exposed to inspection, imaging, or tampering while it is out of the program's control. Thus, it leaves with only the data and applications the trip requires and comes back to a fresh image rather than to the network it left.

In practice, most programs meet this with a pool of loaner devices built from the standard end-user baseline and then stripped further for travel. Reimaging a loaner is cheaper than forensically clearing a primary device. The list of high-risk locations and the traveler's briefing come from the PSO, while this activity supplies the device configuration and the return check those decisions call for. It is event-driven because it runs once per trip rather than on a fixed cadence.

### DI-4.2: Policy Service Restrictions

**Description:** Policy Service Restrictions governs which network-facing and operating-system-level services, ports, and protocols may run on the program's assets, and the scope across which that restriction is enforced. Baseline Configuration Standards strips least functionality into each baseline image at build time, while this outcome maintains the ongoing policy for what may run across the live environment. As a result, the permitted-service set is a governed, enforceable standard rather than an implicit property of whatever a host was last imaged from. It is the policy layer the Unapproved Service Usage Monitoring and Alerting outcome checks live assets against.

**NIST Control Mapping:**

- **CM-7 (partial):** cited at the base and marked partial because this outcome owns a distinct dimension of least functionality. That dimension is the ongoing, environment-wide policy governing which services, ports, and protocols are allowed to run on live assets, along with the enforcement scope for that policy. That claim is independent of the CM-7 (partial) claims Secure Compute Baselines and Secure Platform Services and Application Baselines carry in Baseline Configuration Standards. Those outcomes build least functionality into each baseline image and configuration at definition time. This outcome instead maintains the runtime policy those baselines are measured against once assets are live. The split mirrors how Secure Resource Provisioning's CM-6(1) provisioning-time apply dimension is distinct from this capability's ongoing manage-and-verify dimension of the same control. The base is the right level rather than an enhancement because defining the permitted-service policy and its enforcement scope is the base control's least-functionality intent.
- **Declined:** CM-7(1) is not claimed here. The periodic review of the live environment against this policy is that enhancement's subject and is owned by the complementary Unapproved Service Usage Monitoring and Alerting outcome. CM-7(2) and CM-7(5), program-execution prevention and software allowlisting, are likewise not claimed, since both are owned later by Execution and Device Control (Endpoint Security).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the permitted-service policy and its enforcement scope are defined once and bind the program's configurable IT assets wherever they run, an isolated enclave included, since the enforcement points are host-based and platform-native rather than dependent on external connectivity.
- **Cyber-Physical System (OT/ICS):** excluded. This policy targets the configurable IT asset classes whose services can be governed directly. The OT and legacy asset class is handled through its own vendor-hardening baselines and passive monitoring rather than a service-restriction policy applied on the device.

**Affected Components:**

- **Compute:** the servers, virtual machines, and container hosts whose running services, ports, and protocols the policy governs and whose service managers and host-based firewalls are named as enforcement points by Policy Scope and Enforcement.
- **Device/Workstation:** end-user devices bound by the same permitted-service standard and its host-based enforcement mechanisms.
- **Application/API:** the application and platform-service listeners the policy reaches through the platform service controls Policy Scope and Enforcement designates.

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

**Supplemental Guidance:** This framework is the least-functionality policy the outcome's CM-7 (partial) mapping rests on. It is derived from the mission-essential service sets the Baseline Configuration Standards outcomes establish and expressed as the environment-wide standard for what may run on live assets.

It is not tagged Automate because defining the permitted-service policy is a definition activity, while Unapproved Service Detection owns the automated review of live assets against it. It is event-driven because the permitted-service set is revised as approved services, protocols, and mission needs change.

#### DI-4.2.2: Policy Scope and Enforcement

**Description:** Determine which asset classes and environments the service restriction policy binds to and which enforcement points apply it, namely host-based firewalls, service managers, and platform service controls, and document that scope and enforcement approach in the CMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity completes the outcome's CM-7 (partial) mapping by fixing where the permitted-service policy applies and through which enforcement mechanisms. As a result, the policy is a bounded, enforceable standard rather than an abstract list. It defines the enforcement scope, while Unapproved Service Usage Monitoring and Alerting carries the continuous review of live assets against that scope. It is event-driven because scope and enforcement points are revised as the asset footprint and available enforcement mechanisms change.

### DI-4.3: Unapproved Service Usage Monitoring and Alerting

**Description:** Unapproved Service Usage Monitoring and Alerting is the review-and-detection half of least functionality. It periodically examines the live environment for unnecessary, nonsecure, or unapproved services, ports, protocols, and software still running against the Policy Service Restrictions standard, then alerts on and routes those findings for disposition. This turns the permitted-service policy from a static document into a continuously checked posture, surfacing services that were never approved, were re-enabled after imaging, or have since become nonsecure. Thus, it catches least-functionality drift on live assets, complementing the baseline-time hardening the Baseline Configuration Standards outcomes perform.

**NIST Control Mapping:**

- **CM-7(1) (partial):** cited at the enhancement level rather than the CM-7 base because reviewing the live environment to identify unnecessary and nonsecure functions, ports, protocols, software, and services is exactly what the enhancement names. The enhancement fits more precisely than the base control's general least-functionality intent. This outcome is the concrete fulfillment of the CM-7(1) forward reference made by Secure Compute Baselines and Secure Platform Services and Application Baselines (Baseline Configuration Standards). Those outcomes build least functionality into their baselines under CM-7 at the base and defer the periodic-review dimension here. It is marked partial because this outcome owns the review-identify-and-alert dimension. The terminal disable-or-remove disposition of a flagged service is executed through the response routing it feeds and this capability's later vulnerability and patch content rather than closed automatically here. It is the first of the enhancement's four claimants, all tracked together. The Network and Environment domain's Insecure Services and Protocols holds the nonsecure protocols observed on the wire, reaching network devices, appliances, and OT and legacy equipment no host agent can enumerate. Meanwhile, the Application domain's Runtime API Inventory and Governance and the Network and Environment domain's Web Application Firewall divide a third surface, namely the undeclared application route. The first identifies that route and reaches its retire-or-govern determination, while the second refuses traffic to it at the gateway. The first three are disjoint by surface and the last two are one obligation split by function, and no claim in the group reopens another. The review runs against the permitted-service policy Policy Service Restrictions maintains rather than a set this outcome derives for itself.
- **Declined:** CM-7(2) and CM-7(5), program-execution prevention and software allowlisting, are deliberately not claimed, since both are owned later by Execution and Device Control (Endpoint Security).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the review enumerates running services, listening ports, and installed software on the program's configurable IT assets wherever they are hosted, an isolated enclave included, since the scan runs against the assets themselves rather than through an external service.
- **Cyber-Physical System (OT/ICS):** excluded. This review targets configurable IT assets whose running services can be enumerated directly. Unapproved-activity detection for the non-agentable OT and legacy asset class is handled by passive protocol-aware monitoring elsewhere rather than through this review.

**Affected Components:**

- **Compute:** the servers, virtual machines, and container hosts Unapproved Service Detection enumerates running services and listening ports on.
- **Device/Workstation:** end-user devices scanned on the same terms for services and installed software outside the permitted set.
- **Application/API:** the application and platform-service listeners surfaced by the same enumeration and dispositioned through Alert and Response Workflows.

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

**Supplemental Guidance:** This activity is the review-and-identify dimension of the outcome's CM-7(1) (partial) mapping. It is tagged Automate because tool-driven service, port, and software scanning enumerates the live environment automatically, replacing manual host-by-host inspection. The out-of-policy services it flags are what Alert and Response Workflows acts on. Its check is against the permitted-service policy Policy Service Restrictions maintains rather than a standard it derives itself.

#### DI-4.3.2: Alert and Response Workflows

**Description:** Route the out-of-policy services Unapproved Service Detection flags into automated alerts and a defined response and disposition workflow, and document the severity thresholds and disposition steps in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the alerting-and-routing dimension of the outcome's CM-7(1) (partial) mapping. It moves a detected unapproved service from a flagged finding to a routed, owned disposition. The terminal disable-or-remove action is executed by the responders and remediation content the workflow feeds rather than closed within this activity.

It is tagged Automate because the detection tooling and alert pipeline drive the alerting and routing rather than manual triage. The severity thresholds and disposition steps are the policy decision documented in the CMP.

### DI-4.4: Compute Configuration Monitoring

**Description:** Compute Configuration Monitoring continuously verifies that the program's live compute assets still match the hardened baselines they were provisioned from, catching configuration drift on running virtual desktops, virtual machines, containers, and the orchestration platform before it becomes an exposure. Scan each compute asset against its documented Secure Compute Baseline on an ongoing basis, alert when a running configuration has diverged, and surface the fleet's compliance posture through a compute-configuration dashboard. As the compute-asset arm of ongoing configuration enforcement, it confirms that the compute baseline Secure Resource Provisioning applies at creation has not decayed afterward.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement level rather than the CM-6 base because automatically scanning live compute assets against their documented baseline and alerting on deviation is precisely the automated management and verification the enhancement names. The enhancement fits more precisely than the base control's general configuration-settings intent. It is marked partial because this outcome owns only the ongoing manage-and-verify dimension for the compute asset class. It is one member of a four-way joint claim that together completes the enhancement across its three functions of manage, apply, and verify. Secure Resource Provisioning (Asset Lifecycle) carries the provisioning-time apply dimension for compute, storage, and platform-service resources. Meanwhile, this outcome, Storage Configuration Monitoring, and Platform Services and Application Configuration Monitoring each carry the post-provisioning manage-and-verify dimension for their own asset class. Those four are tracked jointly to satisfy CM-6(1), distinct from Device Compliance's separate, independently-tracked CM-6(1) claim on the UEM-managed end-user device fleet.
- **Declined:** this outcome deliberately does not reopen the CM-2 baseline-definition obligation carried by Secure Compute Baselines (Baseline Configuration Standards), nor the CM-7 least-functionality obligation carried by that capability and by Unapproved Service Usage Monitoring and Alerting. It measures live assets against a baseline others define rather than defining one or setting the permitted-service standard.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** compute assets are scanned against their documented baseline wherever they run, an isolated enclave included, because the evaluation is performed locally against the asset rather than through an external service.
- **Cyber-Physical System (OT/ICS):** excluded. The non-agentable OT and legacy asset class cannot be actively scanned this way, so its drift detection is handled by the passive, read-only OT Baseline Configuration Drift Detection outcome later in this capability rather than here.

**Affected Components:**

- **Virtual Machine/Server, Container, Container Orchestration Control Plane, Virtual Desktop Infrastructure (VDI):** the compute form factors whose golden images and hardened configurations Secure Compute Baselines (Baseline Configuration Standards) establishes and Compute Baseline Drift Detection and Alerting scans against, spanning the compute infrastructure rather than the physical laptops, desktops, and mobile devices Device Compliance watches through UEM.
- **Application/API:** the workloads those compute assets host, whose runtime configuration is observed as part of the same asset-level drift scan and reported alongside it on the compute-configuration dashboard.

**Security Impact:** Moderate, since drifted compute assets are still rebuilt from hardened golden images and watched for compromise by EDR and file integrity monitoring.

#### DI-4.4.1: Compute Baseline Drift Detection and Alerting

**Description:** Continuously scan the program's live virtual desktops, virtual machines, containers, and orchestration platform against their documented Secure Compute Baselines and raise an alert whenever a running asset's configuration has drifted from the baseline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping concretely lands for compute assets. It is tagged Automate because tool-driven configuration scanning evaluates the live fleet against its baseline automatically, replacing manual host-by-host inspection. The drift it detects is surfaced for tracking by Compute Configuration Compliance Dashboard/Reporting. Its check is against the baseline Secure Compute Baselines (Baseline Configuration Standards) maintains rather than one it derives itself.

#### DI-4.4.2: Compute Configuration Compliance Dashboard/Reporting

**Description:** Build and maintain a dashboard that surfaces the compute fleet's configuration-compliance posture, namely per-asset baseline conformance, open drift findings, and remediation status, as a single view for the PMO ISSE and asset owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Visualize because it presents the compute-configuration compliance posture as a dashboard view rather than performing the scanning itself, and it reports the drift Compute Baseline Drift Detection and Alerting produces.

It is Level 2 because the mandatory verify obligation is met by that detection activity, while the dashboard strengthens posture visibility and remediation tracking rather than independently gating ATO.

Level of Effort is Low, matching the storage and platform-service compliance dashboards in this capability. All three are a reporting view configured over findings a sibling detection activity already produces, on a scanning platform the program has already stood up, with no new infrastructure of their own.

### DI-4.5: Storage Configuration Monitoring

**Description:** Storage Configuration Monitoring keeps the program's cloud object storage, file storage, and managed database services measured against their secure baselines after provisioning. As a result, a bucket, share, or database instance reconfigured into a public or unlogged state is caught rather than silently exposed. Evaluate every storage and database service continuously, alert on any divergence from the non-exposed, access-logged default its documented Secure Storage Baseline sets, and carry the resulting compliance posture onto a dedicated dashboard. It is the storage-asset counterpart to the compute and platform-service drift monitoring in this capability, scoped to the storage and database service's own configuration surface rather than the data it holds.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement level because continuously checking live storage and database services against their documented baseline and alerting on divergence is the automated management-and-verification the enhancement describes, which the CM-6 base does not capture as precisely. It is marked partial as the storage-and-database member of the four-way CM-6(1) joint claim that completes the enhancement's three functions of manage, apply, and verify across the asset classes. Secure Resource Provisioning (Asset Lifecycle) owns the provisioning-time apply dimension. This outcome sits alongside Compute Configuration Monitoring and Platform Services and Application Configuration Monitoring. Those two carry the post-provisioning manage-and-verify dimension for the compute and platform-service asset classes respectively, while this outcome carries it for storage and managed-database services. The four are tracked jointly rather than independently, separate from Device Compliance's own independently-tracked CM-6(1) claim on end-user devices.
- **Declined:** this outcome does not reopen the CM-2 baseline-definition obligation Secure Storage Baselines (Baseline Configuration Standards) carries, measuring services against that baseline rather than defining it.

**Deployment Type:**

- **Cloud, Hybrid:** scoped this way to mirror Secure Storage Baselines, because both of this outcome's activities target cloud-native storage and database services.
- **On-Premises, Air-Gapped/Isolated:** excluded. Storage that exists only on-premises or inside an isolated enclave is a separate concern outside these cloud-service activities.
- **Cyber-Physical System (OT/ICS):** excluded. The asset class does not apply to OT or legacy equipment.

**Affected Components:**

- **Database Service, Object/File Storage:** the managed database instances, object stores, and file shares Storage Baseline Drift Detection and Alerting evaluates. The scope is each service's own configuration surface, meaning public-access exposure, network isolation, and audit logging, the same surface Secure Storage Baselines defines, rather than encryption of the stored data, which remains the Data domain's Default Data at Rest Encryption concern.

**Security Impact:** Moderate, since the secure storage baselines and encryption at rest still protect a repository whose drift goes unnoticed.

#### DI-4.5.1: Storage Baseline Drift Detection and Alerting

**Description:** Continuously scan the program's cloud object storage, file storage, and managed database services against their documented Secure Storage Baselines and alert whenever a service has drifted toward public exposure, lost network isolation, or had audit logging disabled.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping lands for storage and database services. It is tagged Automate because cloud-native configuration scanning evaluates each service against its baseline automatically, replacing manual per-service review. The drift it flags is surfaced by Storage Configuration Compliance Dashboard/Reporting. It checks against the baseline Secure Storage Baselines (Baseline Configuration Standards) maintains rather than one it derives. Its scope is the service's configuration surface rather than the encryption of the data it holds.

#### DI-4.5.2: Storage Configuration Compliance Dashboard/Reporting

**Description:** Build and maintain a dashboard that surfaces the configuration-compliance posture of the program's storage and database services, namely per-service baseline conformance, public-exposure and logging findings, and remediation status, as a single view for the PMO ISSE and service owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Visualize because it presents storage- and database-configuration compliance as a dashboard view rather than performing the scanning. It reports the findings Storage Baseline Drift Detection and Alerting produces. It is Level 2 because that detection activity carries the mandatory verify obligation, while the dashboard strengthens exposure visibility and remediation tracking rather than gating ATO on its own.

### DI-4.6: Platform Services and Application Configuration Monitoring

**Description:** Platform Services and Application Configuration Monitoring watches the program's managed platform services, PaaS and serverless offerings, and application-hosting configuration for drift from the secure baselines they were deployed with. A re-enabled public endpoint or a loosened platform-service setting therefore surfaces as a finding rather than an unnoticed weakness. Evaluate each platform service and application-hosting configuration continuously against its documented Secure Platform Services and Application Baseline, alert the moment a live configuration drifts off it, and feed the results to a platform and application configuration dashboard for the PMO ISSE and service owners. This outcome covers the platform-service and application-hosting slice of ongoing configuration enforcement, complementing rather than duplicating the Application domain's code-level SDLC controls.

**NIST Control Mapping:**

- **CM-6(1) (partial):** cited at the enhancement level because automatically evaluating live platform services and application-hosting configuration against their documented baseline and alerting on drift is exactly the enhancement's automated management-and-verification, more precise than the CM-6 base. It is marked partial as the platform-service-and-application member of the four-way CM-6(1) joint claim. Secure Resource Provisioning (Asset Lifecycle) holds the provisioning-time apply dimension for compute, storage, and platform-service resources. Meanwhile, this outcome, Compute Configuration Monitoring, and Storage Configuration Monitoring each hold the post-provisioning manage-and-verify dimension for their own asset class. Together the four complete CM-6(1) across its three functions of manage, apply, and verify. Those four are jointly tracked, distinct from Device Compliance's independently-tracked CM-6(1) claim on the UEM-managed end-user device fleet.
- **Declined:** this outcome does not reopen the CM-2 baseline obligation or the CM-7 least-functionality obligation that Secure Platform Services and Application Baselines (Baseline Configuration Standards) and Unapproved Service Usage Monitoring and Alerting carry. It evaluates live configuration against a baseline and a permitted-service standard those outcomes define.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** managed platform services and application-hosting configuration are evaluated against their baseline wherever the program hosts them, an isolated enclave included, because the scan runs against the service's own configuration rather than through an external service.
- **Cyber-Physical System (OT/ICS):** excluded. These are configurable platform-service and application-hosting assets rather than OT or legacy equipment, whose passive drift detection is owned by OT Baseline Configuration Drift Detection later in this capability.

**Affected Components:**

- **Serverless/Platform Service:** the managed platform services and PaaS and serverless offerings whose secure default configurations Secure Platform Services and Application Baselines (Baseline Configuration Standards) establishes and Platform/Application Baseline Drift Detection and Alerting measures against.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the application-hosting configuration of the program's own and self-hosted third-party applications, scoped to the hosting-runtime and infrastructure-configuration surface rather than the application code itself, which the Application domain owns.

**Security Impact:** Moderate, since the platform-service baselines and the identity and network boundary still constrain a service whose drift goes unnoticed.

#### DI-4.6.1: Platform/Application Baseline Drift Detection and Alerting

**Description:** Continuously scan the program's managed platform services, PaaS and serverless offerings, and application-hosting configuration against their documented Secure Platform Services and Application Baselines and alert whenever a live configuration has drifted, such as a re-enabled public endpoint or a loosened platform-service setting.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity is where the verify dimension of the outcome's CM-6(1) (partial) mapping lands for platform services and application-hosting configuration. It is tagged Automate because configuration scanning evaluates each live service against its baseline automatically, replacing manual review. The drift it flags is surfaced by Platform/Application Configuration Compliance Dashboard/Reporting. It checks against the baseline Secure Platform Services and Application Baselines (Baseline Configuration Standards) maintains, scoped to the infrastructure- and runtime-configuration surface rather than application code.

#### DI-4.6.2: Platform/Application Configuration Compliance Dashboard/Reporting

**Description:** Build and maintain a dashboard that surfaces the configuration-compliance posture of the program's platform services and application-hosting configuration, namely per-service baseline conformance, open drift findings, and remediation status, as a single view for the PMO ISSE and service owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Visualize because it presents platform-service and application-hosting configuration compliance as a dashboard view rather than performing the scanning, and it reports the drift Platform/Application Baseline Drift Detection and Alerting produces.

It is Level 2 because the mandatory verify obligation is met by that detection activity, while the dashboard strengthens posture visibility and remediation tracking rather than independently gating ATO.

Its Low Level of Effort matches the compute and storage compliance dashboards in this capability. All three are the same reporting-layer build over findings their sibling detection activities already produce, rather than three differently-sized efforts.

### DI-4.7: OT Baseline Configuration Drift Detection

**Description:** OT Baseline Configuration Drift Detection is the OT and legacy counterpart to the compute, storage, and platform-service drift monitoring in this capability. It covers the one asset class the active, agent-based monitoring outcomes deliberately exclude, and it is limited to passive, read-only observation because non-agentable OT and legacy devices cannot be actively scanned or automatically remediated. Passively capture each device's live configuration state from the network, compare it against the vendor-hardening and compensating-control baselines Secure OT/Legacy Device Baselines documents, and alert a human operator on drift without ever remediating automatically, drawing on the passive network monitoring Asset Management already established rather than new collection on the devices themselves. The drift signal is also how the program confirms that a device actually reached its approved firmware level after a vendor-validated patch's maintenance window, since no agent on the device reports that result.

**NIST Control Mapping:**

- **CM-6 (partial):** cited at the base rather than the CM-6(1) enhancement that the compute, storage, and platform-service monitoring outcomes carry. CM-6(1) requires automated management, application, and verification of configuration settings, and the non-agentable OT and legacy asset class supports none of the automated management-and-application dimension. This outcome can only passively observe and alert, never automatically apply or remediate settings, so claiming the enhancement would overclaim a capability the devices cannot provide. This mirrors how Secure OT/Legacy Device Baselines (Baseline Configuration Standards) claims CM-2 alone rather than CM-2 plus CM-7 for the same non-agentability reason. It is marked partial and tracked as an independent claim, deliberately not joined to the four-way CM-6(1) joint claim that Compute, Storage, and Platform Services and Application Configuration Monitoring share with Secure Resource Provisioning. That group's obligation is the automated triad this outcome cannot satisfy. Instead, the OT and legacy asset class receives the honest, base-level configuration verification this passive path can actually deliver.
- **Declined:** CM-6(1) is considered and not claimed, for the automated-management-and-application reason above.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** scoped to match Secure OT/Legacy Device Baselines because OT and legacy equipment runs in those environments rather than being cloud-hosted. This is one of three outcomes in Configuration Policy Orchestration whose Deployment Type includes Cyber-Physical System (OT/ICS), alongside Unpatchable/Legacy Asset Compensating Controls and Vulnerability and Patch Management, whose inclusion is narrow and covers only its OT/ICS Vendor-Validated Patch Remediation activity.
- **Cloud, Hybrid:** omitted, since this asset class is not cloud-hosted. Every active drift-monitoring sibling excludes Cyber-Physical System (OT/ICS) precisely because it defers the asset class here.

**Affected Components:**

- **OT/ICS Device:** the non-agentable OT and legacy devices whose captured configuration state is compared against the vendor hardening, compensating-control, and firmware and patch-level baselines Secure OT/Legacy Device Baselines (Baseline Configuration Standards) establishes.
- **OT/ICS Passive Network Monitoring:** the passive protocol-aware collection OT/Legacy Passive Protocol-Aware Discovery (Asset Management) already stood up, which Passive Configuration State Capture reuses rather than deploying new agents or scanners on the devices.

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

**Supplemental Guidance:** This activity carries the observe dimension of the outcome's CM-6 (partial) mapping. It is tagged Automate because the passive sensors capture device configuration state automatically, rather than through the manual, device-by-device inspection that the fragility of OT and legacy equipment often forbids. It reuses the passive collection OT/Legacy Passive Protocol-Aware Discovery (Asset Management) stands up rather than redefining that mechanism. It is also strictly read-only, never querying, probing, or writing to the devices, which is what keeps it safe for the non-agentable asset class.

#### DI-4.7.2: Drift Alerting and Operator Notification

**Description:** Compare each OT and legacy device's captured configuration state against its documented Secure OT/Legacy Device Baseline and, on detecting drift, raise an alert that notifies a human operator for disposition rather than remediating the device automatically.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the verify dimension of the outcome's CM-6 (partial) mapping. It is tagged Automate for the automated comparison and alert generation that replaces manual baseline review, not for any automated response. Drift routes to a human operator who decides the disposition, and no configuration is ever pushed back to the device.

It checks captured state against the baseline Secure OT/Legacy Device Baselines (Baseline Configuration Standards) maintains rather than one it derives. The absence of the automated management-and-application response is exactly why the outcome claims CM-6 at the base rather than CM-6(1).

### DI-4.8: Vulnerability and Patch Management

**Description:** Vulnerability and Patch Management is the flaw-remediation counterpart to the configuration-drift monitoring before it in this capability, governing the vulnerability and patch lifecycle across the compute, storage, platform-service, endpoint, network-infrastructure, and patchable OT and ICS asset classes. It decides how fast flaws must be remediated, how discovered vulnerabilities are prioritized, how an update is proven safe before installation and backed out when it is not, how remediation status is tracked, and how un-remediable flaws are formally risk-accepted. Set the remediation service-level policy and risk-based prioritization criteria, establish the pilot rings and rollback path a patch advances through, define the vendor-validated remediation path for the OT and ICS devices that can accept an update at all, deploy updates through an automated patch-management mechanism, track and report patch compliance against that policy, ingest the mandatory security directives issued to the program and track compliance against their own deadlines, and run the exception workflow for vulnerabilities that cannot be remediated on the standard schedule. This outcome owns the governance, deployment, and tracking of that lifecycle for infrastructure and platform flaws, consuming the findings of the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security) rather than scanning itself, and it leaves flaws in code the program writes to the Application domain's own SAST/DAST testing and remediation SLAs, while a CVE in a self-hosted third-party or COTS product's own code stays here because the vendor's security patch is a vendor-issued update just like an OS or firmware patch and SAST and DAST only ever scan code the program authored.

**NIST Control Mapping:**

- **SI-2 (partial):** the anchor for the program's flaw-remediation policy, with Patch/Vulnerability Remediation SLA Policy setting the organization-defined time period within which flaws must be corrected, which is the base control's core parameter. The base is itself a three-way joint claim split by the dimension of the control each holder performs. This outcome's policy and tracking activities own the identify, report, remediation-policy, and status-tracking dimensions, meaning the SLA they set, the prioritization they apply, and the compliance they track. Patch Testing, Staged Rollout, and Rollback owns the test-before-install dimension the control states at SI-2(b), testing an update for effectiveness and side effects before it is installed. Neither this outcome's governance scope nor the deployment mechanism performs that step. The correct dimension, namely the automated mechanism that actually deploys and applies a patch or update to an endpoint, is carried by Patching and Updates. OT/ICS Vendor-Validated Patch Remediation extends that same dimension to the patchable OT and ICS devices the automated push does not reach. None of the three satisfies SI-2's identify-test-report-and-correct obligation alone, so all are tracked jointly on the base control.
- **SI-2(2) (partial):** cited at the enhancement level for Patch Compliance Tracking and Reporting, because automatically determining whether components have applicable updates installed is precisely what the enhancement describes, more so than the base.
- **SI-2(3) (partial):** cited alongside the base because the same Patch/Vulnerability Remediation SLA Policy that sets the correction timeframe also establishes the severity-tiered benchmarks for corrective actions this enhancement names, a split explained in that activity's own guidance.
- **SI-5 (partial):** carried by IAVM/Security Directive Intake and Compliance Tracking, the channel through which externally issued vulnerability alerts and security directives are received and implemented within the time frames those directives themselves set. That compliance clock is imposed from outside the program and is therefore distinct from the SLAs this outcome's other activities define and measure against. It is partial because the internal generation and dissemination of alerts and advisories belong to the Operate pillar.
- **RA-5 (partial):** claimed only for the Risk-Based Prioritization Criteria activity, which ranks discovered vulnerabilities in accordance with an organizational assessment of risk, the obligation RA-5(d) states. The scanning-and-monitoring dimension of RA-5 is deliberately not claimed here, since the scan itself is owned by the Vulnerability Scanning activity under Endpoint Detection in Endpoint Security, whose results this outcome consumes as an input.
- **RA-7 (partial):** carries the Exception and Risk Acceptance Workflow, since formally accepting the risk of a vulnerability that cannot be remediated on the standard SLA is a risk response taken in accordance with organizational risk tolerance, exactly RA-7's scope. It is cited at the base because the control has no enhancements in SP 800-53 Rev 5.
- **CM-2(3) (partial):** carried by Patch Testing, Staged Rollout, and Rollback for the retention of prior known-good images and configuration versions that makes a backout possible at all. A documented rollback procedure with nothing to roll back to is a plan rather than a capability, and how many prior versions survive is the enhancement's own subject. It is a further subject-split slice of the enhancement. The others are the build-artifact slice the Application domain's Registry Hygiene Report holds, the model-artifact slice the Artificial Intelligence domain's Model Registry Hygiene Report holds, and the controller-logic slice the Operate pillar holds for the control-system population. This slice is tracked with them. Citing it does not reopen CM-2, which Baseline Configuration Standards holds at several disjoint scopes for defining what the baseline is, whereas this claim is about how far back a prior one can be recovered.
- **Declined:** SI-5(1) is left unclaimed because the directive intake is an analyst-performed process rather than the automated broadcast mechanism that enhancement names. CM-3 is not re-claimed for network-infrastructure patching, because Patching and Updates does not reach switches, routers, and firewalls. Instead, the correct dimension for a network device's firmware or software update runs through Network Centralization and Standardization's Network Resource Configuration Governance change-control gate, which is the vehicle a network-device patch is applied through. This outcome still sets the SLA it must be applied within.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the remediation SLA, prioritization criteria, staged rollout, automated patch deployment, and compliance tracking apply across the program's agentable IT estate wherever it is hosted.
- **Cyber-Physical System (OT/ICS):** included solely for OT/ICS Vendor-Validated Patch Remediation, and that inclusion draws a distinction between two OT populations. An HMI, an engineering workstation, or a controller whose vendor still issues validated updates is patchable. Its remediation runs through that activity on the vendor's validation and a coordinated maintenance window rather than on the automated push and standard SLA the IT estate uses. By contrast, a device for which no fix exists, or which cannot be taken out of service to receive one, is genuinely unpatchable and falls to Unpatchable/Legacy Asset Compensating Controls. Drift on both populations is surfaced by OT Baseline Configuration Drift Detection regardless of which path a device sits on. This outcome's other activities remain scoped to the agentable IT asset classes, which is the applicability exception the Deployment Type union rule requires be recorded here.
- **Air-Gapped/Isolated:** included, but Patching and Updates is qualified there rather than applying unmodified. An isolated enclave has no route to a vendor update service, so the activity requires an internal patch repository standing in for the vendor's. That repository is supplied by a governed offline transfer that stages vendor updates across the air gap on a defined cadence. Where no such transfer is established, the resulting patch latency belongs in the risk-acceptance record rather than going unstated.

**Affected Components:**

- **Compute, Device/Workstation:** the managed endpoints and compute hosts Patching and Updates deploys operating-system, application, and system and device firmware updates to within the remediation SLA.
- **Storage/Database:** the storage and database services whose vendor-issued updates are prioritized, scheduled, and tracked through this same lifecycle.
- **Self-Hosted Third-Party Application (COTS):** the program's self-hosted third-party and COTS products, such as a self-hosted Confluence or Jira instance. A vendor's security patch for such a product is conceptually identical in mechanism to an OS or firmware patch, so it is remediated through this same SLA, prioritization, staged-rollout, and tracking lifecycle rather than through a mechanism of its own. This component class therefore covers it without a separate control claim.
- **Network Infrastructure:** the switches, routers, and firewalls whose remediation SLA this outcome sets even though the automated push does not reach them, since their updates are applied through the Network Resource Configuration Governance change-control gate instead.
- **Industrial Controller/SCADA:** the patchable OT and ICS devices OT/ICS Vendor-Validated Patch Remediation updates on the product vendor's validation and a coordinated maintenance window.

**Security Impact:** High

#### DI-4.8.1: Patch/Vulnerability Remediation SLA Policy

**Description:** Define the program's remediation service-level policy, namely the maximum time allowed to remediate a flaw at each severity tier measured from discovery, and document it as the authoritative remediation-timeframe standard in the vulnerability and patch management plan (VPMP).

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-2 (partial) and SI-2(3) (partial) mappings, split between them. It sets the organization-defined time period within which flaws must be corrected, which is the SI-2 base parameter. By expressing that period as severity-tiered benchmarks for corrective actions, it also satisfies SI-2(3). The enhancement is cited because establishing those benchmarks is more precise than the base's general remediation obligation.

It is a definition activity, so it is not tagged Automate, while the automated status tracking against these timeframes lives in Patch Compliance Tracking and Reporting.

The policy has to state that a vulnerability listed in the CISA Known Exploited Vulnerabilities catalog carries that catalog's own externally-set remediation due date. That date supersedes whatever the internal severity tier would otherwise allow. IAVM/Security Directive Intake and Compliance Tracking describes the same relationship for IAVA, IAVB, and IAVT directives. In both cases the clock is set outside the program, and a severity-tier SLA that silently overrides it produces a finding that is compliant internally and overdue externally. It is event-driven because the remediation SLAs are revised as the program's risk tolerance and threat environment change.

#### DI-4.8.2: Risk-Based Prioritization Criteria

**Description:** Define the criteria for ranking discovered vulnerabilities for remediation and the concrete inputs each criterion is computed from, namely CVSS base scores adjusted by their temporal and environmental metrics for severity, CISA Known Exploited Vulnerabilities catalog membership and EPSS scores for exploitability, the asset's mission-impact criticality tag for criticality, and its network reachability for exposure, so scan findings are prioritized by an organizational assessment of risk, and document the criteria in the VPMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping. Specifically, it covers the prioritization dimension RA-5 requires when it calls for legitimate vulnerabilities to be remediated in accordance with an organizational assessment of risk. It ranks the findings rather than producing them.

The scanning-and-monitoring dimension of RA-5 is owned by the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security), whose output feeds these criteria, which is why RA-5 is claimed only in part here.

Naming the inputs matters more than the ranking formula, because "severity" and "exploitability" left undefined resolve to whatever a scanner's default column happens to say. CVSS supplies severity. However, the base score alone describes the vulnerability rather than the program's exposure to it, so the temporal and environmental metrics are what make a ranking specific to this system.

Exploitability is carried by two inputs that answer different questions. CISA KEV membership is the observed fact that a vulnerability is being exploited in the wild. It is treated as an overriding trigger rather than one weighted factor, since a KEV entry also brings the externally-set remediation deadline recorded in Patch/Vulnerability Remediation SLA Policy. EPSS, on the other hand, supplies a probabilistic exploitation forecast for the far larger set of vulnerabilities KEV does not list.

Asset criticality is not judged case by case here either. It is read from the mission-impact criticality tag the Tagging Framework (Resource Tagging and Ownership Strategy, Asset Management) requires on every asset. That keeps the criticality input consistent across findings and auditable back to the inventory. It is a definition activity rather than an automated one, and it is event-driven because the prioritization criteria are revised as scoring systems and mission-impact judgments change.

#### DI-4.8.3: Patch Testing, Staged Rollout, and Rollback

**Description:** Designate the pilot and canary population a patch is released to first, sequence the rollout rings it advances through as it proves stable, specify the backout procedure and the prior known-good image or configuration version each ring can be restored from, and document the rings, promotion criteria, and rollback triggers in the VPMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the test-before-install slice of the outcome's SI-2 (partial) mapping, the third of the control's three jointly-tracked dimensions. It also carries the CM-2(3) (partial) mapping for the prior versions retained to roll back to.

SI-2's base text requires that software and firmware updates related to flaw remediation be tested for effectiveness and potential side effects before installation. That obligation is easy to leave unowned, because it belongs to neither the policy that sets the deadline nor the mechanism that pushes the bits, and this activity is where it lands.

Staged rings are how that testing is done at fleet scale, rather than certifying every update in a lab. The first ring is a deliberately chosen population that represents the estate's platforms and applications but is small and non-critical enough that a regression there is recoverable. The promotion criteria state what has to hold, and for how long, before the patch moves outward.

The rings are worth designing rather than accepting as a tool default, since a pilot population drawn from whoever volunteered is usually the least representative group in the program.

The retained prior version the CM-2(3) claim covers is what makes the rollback half real. A backout procedure is only executable if the previous image, package version, or configuration is still on hand. Thus, the retention depth is set here alongside the procedure rather than left to whatever a repository happens not to have pruned.

Emergency and actively-exploited cases need a stated exception path, because a KEV-listed vulnerability under exploitation can justify compressing or skipping rings, and that decision should be a documented deviation rather than an informal one.

This activity is distinct from Pre-Implementation Change Testing and Validation (Asset Lifecycle Change Control, Asset Lifecycle), which tests a discretionary change to a specific asset in a staging environment. Patches arrive continuously and in volume. Therefore, they are proven in production rings against real workloads rather than through a per-change staging exercise.

It is not tagged Automate because the deliverable is the ring design, promotion criteria, and backout procedure. The mechanism that executes the staged deployment is owned by its sibling Patching and Updates. It is event-driven because the ring definitions and retention depth are revised as the estate and its platforms change.

#### DI-4.8.4: Patching and Updates

**Description:** Deploy and apply security patches and updates to managed endpoints and compute hosts through an automated patch-management mechanism, covering system and device firmware, including UEFI/BIOS, TPM firmware, baseboard management controller firmware, and device and option-ROM firmware, alongside operating-system and application updates and vendor-issued updates for the program's self-hosted third-party and COTS applications, and correct the identified flaws within the remediation SLAs the vulnerability and patch management plan (VPMP) sets.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Deploying and applying patches is the correct dimension of flaw remediation. It carries part of the outcome's SI-2 (partial) mapping at the base as one of three jointly-tracked dimensions. First, this outcome's policy and tracking activities own the identify, report, remediation-policy, and status-tracking dimensions, namely the SLA they set, the prioritization they apply, and the automated status they track. Second, its sibling Patch Testing, Staged Rollout, and Rollback owns the test-before-install dimension SI-2(b) states. Third, this activity owns the mechanism that actually pushes and applies the patch or update to an endpoint. Together the three satisfy SI-2's identify-test-report-and-correct obligation, which none of them satisfies alone.

Its sibling OT/ICS Vendor-Validated Patch Remediation carries this same correct dimension for the patchable OT and ICS devices this automated mechanism does not reach.

It is cited at the SI-2 base rather than SI-2(5) because the deployment executes the staged, tested, and approved rollout rings that sibling designs. That is broader than SI-2(5)'s fully-automatic install, and it is marked partial for this correct slice.

Firmware is named explicitly in the Description rather than left implicit under "updates." SI-2's own text covers software and firmware alike, while patch-management practice routinely stops at the operating system. System firmware, TPM firmware, baseboard management controller firmware, and device and option-ROM firmware sit below the operating system and are not enumerated by an OS package manager. They are also exactly where a persistent implant survives a reimage. Thus, an SI-2 claim that silently excludes them overstates what the mechanism corrects.

The BMC's own hardened configuration, as distinct from its firmware level, is owned by Baseboard Management Controller (BMC) Hardening (Secure Compute Baselines, Baseline Configuration Standards).

It applies patches within the remediation SLAs its sibling Patch/Vulnerability Remediation SLA Policy sets and documents in the VPMP. It is tagged Automate because a patch-management mechanism deploys and applies updates across the fleet automatically, replacing manual per-host patching.

Application updates are not limited to packages an OS package manager enumerates. A self-hosted third-party or COTS product's own vendor-issued upgrade or patch package is covered on the same terms, even where its update mechanism is the vendor's own installer rather than the OS-level tooling used for the rest of the fleet.

In an air-gapped enclave it has no route to a vendor update service, so it runs instead against an internal patch repository supplied by a governed offline transfer, the outcome-level exception recorded above.

#### DI-4.8.5: OT/ICS Vendor-Validated Patch Remediation

**Description:** Apply firmware and software updates to the OT and ICS devices that can accept them only after the ICS product vendor has validated the update for that specific device model and configuration, schedule the application into a coordinated maintenance window, re-validate device and process operation before the window closes, and document the vendor-validation requirement and window coordination in the VPMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the correct dimension of the outcome's SI-2 (partial) mapping for the patchable OT and ICS asset class. It extends to that population the slice its sibling Patching and Updates holds for the agentable IT fleet. It is also the reason Cyber-Physical System (OT/ICS) appears in this outcome's Deployment Type.

The population it serves has no other path. An HMI, an engineering workstation, a historian, or a controller whose vendor still ships updates is patchable, but it cannot be patched the way a server is. Without this activity, it would match neither the automated push nor the unpatchable-asset compensating-control path.

Vendor validation is the substantive requirement and is stronger than the generic pre-install testing its sibling Patch Testing, Staged Rollout, and Rollback defines. An operating-system or application update applied to an ICS host can void the product vendor's support or break the vendor's own certified configuration. It can also interact with the control application in ways the platform vendor never tested. Thus, the gate is the ICS product vendor's own approval of that update for that model, not the program's confidence that it installed cleanly.

Scheduling reuses the vocabulary and mechanism the framework already establishes for this equipment rather than inventing a parallel one. The window is planned through Maintenance Window Scheduling and Change Coordination (OT/Legacy Scheduled Maintenance-Window Access, Privileged Access Management, Identity domain). That activity already coordinates windows with change management and with the device-credential rotation riding the same outage. As a result, a patch application becomes one more item on a planned outage rather than a separate disruption to the operational process.

The target version is the approved level Firmware Version and Patch-Level Baseline Tracking (Secure OT/Legacy Device Baselines, Baseline Configuration Standards) documents. The post-application check that the device actually reached it runs through OT Baseline Configuration Drift Detection.

A vendor may issue no fix, or the process may not tolerate the outage the update requires. In either case the device is unpatchable in practice, and its disposition is Unpatchable/Legacy Asset Compensating Controls rather than an indefinitely deferred entry in this queue.

It is not tagged Automate because vendor validation, window coordination, and post-application process re-validation are human-led engineering and safety judgments. Level of Effort is High because each application is a coordinated outage involving operations and safety stakeholders rather than a scheduled push.

#### DI-4.8.6: Patch Compliance Tracking and Reporting

**Description:** Track and report each asset class's patch-compliance status against the remediation SLAs by consuming vulnerability scan and patch-status data, surfacing which components are within or past their remediation deadline.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-2(2) (partial) mapping. It is tagged Automate because it uses automated mechanisms to determine whether system components have applicable security-relevant updates installed, which is exactly what SI-2(2) names and what replaces manual, per-asset patch auditing. It consumes the findings the Vulnerability Scanning activity (Endpoint Detection, Endpoint Security) produces and measures them against the SLAs the Patch/Vulnerability Remediation SLA Policy sets. It does not perform the scan or the patch push itself.

#### DI-4.8.7: Exception and Risk Acceptance Workflow

**Description:** Establish the workflow for formally accepting the risk of a vulnerability or missing patch that cannot be remediated within the standard SLA, capturing the justification, compensating controls, approval authority, and review date, and document it in the VPMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-7 (partial) mapping. Formally accepting the risk of an un-remediable flaw in accordance with organizational risk tolerance is a risk response, which is RA-7's scope. RA-7 is cited at the base because it has no enhancements in SP 800-53 Rev 5.

It is the disposition path for flaws whose Patch/Vulnerability Remediation SLA Policy timeframe cannot be met. It ties into the compensating-control content of Unpatchable/Legacy Asset Compensating Controls for the assets whose accepted risk is offset by controls around them rather than by a fix. It is event-driven because a risk-acceptance decision is raised per flaw or per asset as exceptions arise rather than on a fixed cadence.

#### DI-4.8.8: IAVM/Security Directive Intake and Compliance Tracking

**Description:** Establish the channel that receives the Information Assurance Vulnerability Management alerts and security directives issued to the program, such as IAVA, IAVB, and IAVT notices and the equivalent tasking orders, determines which of the program's assets each applies to, and tracks remediation against the directive's own mandated compliance date rather than the program's remediation SLA, and document the intake channel and compliance-tracking procedure in the VPMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-5 (partial) mapping. It receives security alerts, advisories, and directives from external organizations on an ongoing basis and implements each directive within the time frame it establishes. It is partial because two things run through the Operate pillar's detection and response content rather than being performed here. These are the internal generation and dissemination of the program's own alerts and advisories, and the notification of an issuing organization when compliance cannot be met.

SI-5(1) is not claimed, because the intake is a governed process performed by people rather than the automated broadcast mechanism the enhancement describes.

It is the government-directive channel specifically, and it is deliberately distinct from Patch Compliance Tracking and Reporting, which measures scan-derived findings against the SLAs the VPMP sets under SI-2(2). A directive arrives with its own externally-imposed compliance date that supersedes the program's severity-tiered timeframes. It may also mandate a configuration change or a mitigation with no corresponding scan finding at all, so it cannot be tracked as one more entry in the standard queue.

Where a directive's date genuinely cannot be met, the deviation is dispositioned through Exception and Risk Acceptance Workflow and reported back to the issuing organization rather than silently absorbed. It is not tagged Automate because the applicability determination is an analyst judgment against the program's asset inventory, and it is event-driven because directives arrive on the issuing organization's schedule rather than the program's.

### DI-4.9: Unpatchable/Legacy Asset Compensating Controls

**Description:** Unpatchable/Legacy Asset Compensating Controls is the terminal disposition for any asset that cannot receive a security patch at all, such as an OT or legacy device, an IT system past end-of-life, an unsupported operating-system version, or a legacy application. For these assets the standard remediation SLA can never be met, because no fix exists to apply. Wrap each one in compensating controls that lower its exploitability in place of the patch it cannot take, namely segmentation and isolation to constrain its network reachability, IPS/WAF-based virtual patching to shield its known vulnerabilities, and enhanced monitoring that watches it more closely than a patchable asset. The two network-facing responses are largely inherited from the Network and Environment domain rather than reinvented here, while this outcome owns the risk-response decision to apply them and the heightened monitoring that compensates for the unfixable exposure.

**NIST Control Mapping:**

- **RA-7 (partial):** cited at the base, since the control has no enhancements in SP 800-53 Rev 5, because this outcome carries the mitigate-in-place slice of risk response for un-remediable flaws. Where a fix cannot be applied, compensating controls are the risk response taken in accordance with organizational risk tolerance that RA-7 names. This slice is distinct from the RA-7 (partial) that Vulnerability and Patch Management's Exception and Risk Acceptance Workflow carries. That activity formally accepts the residual risk of an un-remediable flaw, while this outcome supplies the compensating controls that offset it. The two close a loop, since that workflow names this outcome as where accepted risk is offset by controls around the asset rather than by a fix, and this outcome is that offset.
- **SI-4 (partial):** claimed for Enhanced Monitoring for Unpatchable Assets, the heightened monitoring that watches an asset which cannot be fixed more closely than a patchable one. It is cited at the base rather than an enhancement because the compensating measure is a general elevation of monitoring attention on this asset subset rather than any one enhancement's specific mechanism, and it is partial because the program-wide monitoring apparatus lives in the Operate pillar's Detection domain, which this activity leans on rather than reproduces.
- **Declined:** the outcome deliberately claims no boundary-protection or malicious-code control of its own for its two network-facing activities. Network Segmentation and Isolation Enforcement applies the Network and Environment domain's segmentation controls and Virtual Patching applies that domain's WAF and IDPS controls. Thus, SC-7 and the IPS and WAF shielding those activities rely on are owned by the Network and Environment domain's own outcomes and inherited here rather than re-claimed, consistent with the cross-pillar convention. SA-22 is likewise not claimed, because End-of-Life and End-of-Support Refresh Planning, under Resource Decommissioning Governance in Asset Lifecycle, holds it for forecasting which assets are about to lose vendor support and justifying any that must stay in service unsupported. Its purpose is to keep assets from arriving in this outcome's population unplanned, whereas this outcome's scope begins once an asset is already unfixable. The offsetting controls that outcome's continued-use justification names are the ones defined here, so the two are read together rather than separately.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** an asset can become unpatchable in any of these environments, whether through end-of-life hardware, an unsupported operating-system version, or a legacy application, and the isolation, shielding, and heightened monitoring responses apply wherever it runs.
- **Cyber-Physical System (OT/ICS):** included, making this one of three outcomes in Configuration Policy Orchestration to include it, alongside OT Baseline Configuration Drift Detection and Vulnerability and Patch Management, whose inclusion is narrow and covers only its OT/ICS Vendor-Validated Patch Remediation activity. The reason is that unpatchable assets concentrate in exactly the OT, legacy, and air-gapped environments the active, SLA-driven remediation siblings exclude. What is not covered here is the OT or ICS device that can still be patched. An HMI, engineering workstation, historian, or controller whose vendor still issues validated updates is remediated through OT/ICS Vendor-Validated Patch Remediation (Vulnerability and Patch Management). Such a device only arrives here once no fix exists or the process cannot tolerate the outage a fix would require. Virtual Patching is the one activity whose applicability is narrower than this footprint, as noted in its own guidance.

**Affected Components:**

- **Compute, Device/Workstation, Application/API:** the IT assets that cannot be patched, such as an end-of-life system, an unsupported operating-system version, or a legacy application, which this outcome wraps in compensating controls in place of the fix they cannot take.
- **OT/ICS Device:** the non-agentable OT and legacy devices in the same position. An unpatchable OT device falls under this outcome and the OT-specific ones together, drawing its baseline and passive drift monitoring from Secure OT/Legacy Device Baselines (Baseline Configuration Standards) and OT Baseline Configuration Drift Detection, which own those for the OT and ICS asset class regardless of whether a given device is patchable, and its compensating-control response from here.
- **Segmentation Policy, OT/ICS Zone-Conduit Segmentation (IEC 62443):** the Network and Environment domain's zone, conduit, and micro-segmentation machinery that Network Segmentation and Isolation Enforcement places an unpatchable asset behind as the mandatory floor of this outcome's response.
- **Web Application Firewall, Intrusion Detection/Prevention System (IDPS):** the inherited inspection apparatus Virtual Patching authors and maintains signatures on to shield a specific unfixable vulnerability in transit.

**Security Impact:** High

#### DI-4.9.1: Network Segmentation and Isolation Enforcement

**Description:** Constrain each unpatchable asset's network reachability by placing it behind the Network and Environment domain's segmentation and isolation controls, namely dedicated zones and conduits and restrictive allow/deny rules, so a flaw that cannot be fixed cannot be reached from outside the asset's enforced boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity applies the Network and Environment domain's segmentation and isolation controls to the unpatchable asset rather than defining new ones, which is why the outcome claims no independent SC-7 boundary-protection citation for it. The zone, conduit, and micro-segmentation machinery it leans on is owned by the Network and Environment domain's own outcomes. This activity is the act of placing an unpatchable asset behind that machinery as its primary compensating control.

It is the mandatory floor of this outcome's response, since isolation applies to every unpatchable asset regardless of environment, and it is not tagged Automate because it is ongoing boundary enforcement rather than a pipeline-integrated gate that replaces a manual review step.

#### DI-4.9.2: Virtual Patching

**Description:** Shield the unpatchable asset's known vulnerabilities in transit by deploying the Network and Environment domain's IPS and WAF signatures to block or neutralize exploit traffic targeting those flaws, standing in for the code-level fix the asset cannot receive.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity applies the Network and Environment domain's WAF and IDPS controls to shield an unpatchable flaw at the network layer rather than defining new signature machinery. That is why the outcome claims no independent SI-3 or boundary-protection citation for it, since the IPS and WAF apparatus it drives is owned by the Network and Environment domain's own outcomes. This activity is the act of authoring and maintaining a virtual patch for a specific unfixable vulnerability on that apparatus.

It is Level 2 rather than Level 1 because it is an additional shielding layer above the mandatory isolation floor Network Segmentation and Isolation Enforcement provides. Its applicability is also narrower than the outcome's Deployment Type. Virtual patching requires a network chokepoint with an IPS or WAF in the traffic path, so it applies less to fully air-gapped assets and non-IP OT protocols where no such inspection point exists. That exception is called out at the outcome level per the Deployment Type union rule. It is not tagged Automate because it is ongoing inherited network enforcement rather than a pipeline-integrated gate that replaces a manual review step.

#### DI-4.9.3: Enhanced Monitoring for Unpatchable Assets

**Description:** Subject each unpatchable asset to heightened monitoring beyond the fleet baseline, namely tighter alert thresholds, closer traffic and behavior scrutiny, and priority triage, so attempted exploitation of the unfixable flaw is detected quickly even though no patch can prevent it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping and is the compensating control this outcome owns outright rather than inherits. It elevates monitoring on an asset that cannot be fixed, so that exploitation is caught in detection when it cannot be stopped by remediation.

It is not tagged Automate because, like the domain's other ongoing runtime monitoring, the heightened watch observes and alerts rather than taking an automated enforcement action or serving as a pipeline gate. It leans on the Operate pillar's Detection apparatus to do so rather than standing up a separate monitoring stack. Unlike Virtual Patching, it applies across the outcome's full Deployment Type including air-gapped and OT environments, since an asset can be watched more closely wherever it runs.

## DI-5: Endpoint Security

Endpoint Security is the active defense layer that runs on the device itself. While Configuration Policy Orchestration keeps a device's configuration matched to its baseline, this capability defends the device against compromise whether or not that baseline holds, and it detects and responds when it does not. It spans three tiers. First, the preventive tier blocks known attack techniques before they succeed through three outcomes. Execution and Device Control restricts what code may run and what peripherals may attach, Malicious Code Protection blocks malicious code on the paths by which it reaches or executes on the device, and Host Hardening and Integrity Protection defends the running host, the security agent itself, and the host's own inbound network boundary. Second, Endpoint Detection instruments the device to surface what protection alone misses, through vulnerability scanning, file integrity monitoring, EDR telemetry, and threat hunting. Third, Endpoint Response gives the security organization the tools to act on those findings directly on the affected device, without waiting for a broader incident response to mobilize. This capability owns the endpoint agent's own mechanisms, while the Operate pillar's Response domain owns the process that decides when and how those mechanisms are triggered.

### DI-5.1: Execution and Device Control

**Description:** Execution and Device Control determines what code may run on a managed endpoint and what peripherals may attach to it. Configure the EPP's attack-surface-reduction rules and a deny-by-default application allowlist so only authorized executables, scripts, and installers execute. Additionally, restrict which removable media and peripheral device classes may connect and move data on the managed endpoint and compute fleet. Here, the runtime program-execution prevention and software allowlisting that the compute and platform-service baselines defer downstream are actually enforced.

**NIST Control Mapping:**

- **CM-7(2) (partial):** Attack Surface Reduction's rule-based blocking of high-risk execution vectors is program-execution prevention in accordance with rules of authorized and unauthorized behavior. It is cited at the enhancement level because CM-7(2) describes it more precisely than the base. It is marked partial because the activity owns that mechanism on the agentable endpoint and compute fleet rather than the whole least-functionality obligation.
- **CM-7(5) (partial):** Application Control's deny-by-default, permit-by-exception software allowlist is exactly the authorized-software, allow-by-exception method this enhancement names, partial for the same agentable-fleet scope. Together with CM-7(2), it is the concrete fulfillment of the runtime program-execution-prevention and software-allowlisting forward reference that Secure Compute Baselines (Baseline Configuration Standards) defers to this outcome. Program execution and software allowlisting are compute-host concerns, which is why Secure Platform Services and Application Baselines' own guidance never claims to defer them here.
- **MP-7 (partial):** Device Control's restriction on the use of removable and portable storage media is this control's media-use concern. It is cited at the base because MP-7 has no SP 800-53 Rev 5 enhancement that more precisely describes endpoint device control, and partial for the logical, EPP-enforced slice rather than program-wide media handling.
- **SC-41 (partial):** Device Control's logical disabling and restriction of peripheral device classes and I/O ports, such as USB, Bluetooth, and other portable I/O, is this control's port-and-I/O-device-access concern. It is likewise cited at the base for want of a more precise Rev 5 enhancement, and partial because it covers the EPP-enforced slice rather than physical port removal.
- **CM-11 (full):** the only claim of the control in the framework, carried by Application Control, whose allowlisting is the enforcement method that keeps users from installing software outside the approved set. The policy users are held to is stated in the Governance domain's Rules of Behavior and Acceptable Use Policy, and the allowlist's own block-and-alert record is how compliance is monitored.
- **SC-18 (partial):** held nowhere else in the framework, carried by Application Control together with Attack Surface Reduction. The allowlist defines which scripts and other mobile code may run and authorizes and monitors their use, while the attack-surface-reduction rules block the macro and obfuscated-script vectors the policy deems unacceptable. It is partial because enforcement covers the agentable endpoint and compute fleet only, while mobile code the program's own applications serve to users falls under the Application domain's secure development content.
- **SC-15 (full):** the only claim of the control in the framework, carried by Collaborative Computing Device Control, which prohibits remote activation of cameras, microphones, and similar devices and indicates to users when they are in use.
- **Declined:** the CM-7 base and CM-7(1) are not claimed here. The baseline-definition and periodic-review dimensions of least functionality remain with Secure Compute Baselines, Secure Platform Services and Application Baselines, and Unapproved Service Usage Monitoring and Alerting, while this outcome holds only the runtime enforcement mechanisms.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the EPP's execution and peripheral controls are configured and enforced on the managed endpoint and compute fleet wherever that fleet runs.
- **Air-Gapped/Isolated:** applies to all three activities without qualification, since an allowlist, a rule set, and a device-control policy are evaluated locally on the host and depend on no external reputation, verdict, or definition service, unlike several of the sibling Malicious Code Protection outcome's activities.
- **Cyber-Physical System (OT/ICS):** omitted. These EPP agent mechanisms require an agentable endpoint or compute host, so the non-agentable OT and legacy asset class is protected through the compensating controls of Unpatchable/Legacy Asset Compensating Controls rather than an on-device EPP agent.

**Affected Components:**

- **Device/Workstation:** the managed end-user devices on which the attack-surface-reduction rules, the application allowlist, and the removable-media and peripheral restrictions are enforced.
- **Virtual Machine/Server:** the compute hosts carrying the same EPP agent, where execution control and device control apply alongside the end-user fleet.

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

**Supplemental Guidance:** This activity carries the outcome's CM-7(2) (partial) mapping, since rule-based blocking of high-risk execution vectors is program-execution prevention in accordance with rules of authorized and unauthorized behavior. It is cited at the enhancement level because CM-7(2) describes it more precisely than the CM-7 base.

With Application Control's CM-7(5) allowlisting, it fulfills the runtime program-execution-prevention forward reference Secure Compute Baselines defers here. It is not tagged Automate because it is ongoing on-device preventive enforcement rather than a pipeline-integrated gate that replaces a manual review step, and it complements the behavioral malicious-code protection the sibling Malicious Code Protection outcome provides without independently claiming SI-3.

This activity also carries part of the outcome's SC-18 (partial) mapping, since blocking macro-launched and obfuscated scripts is how the program stops mobile code it has judged unacceptable.

#### DI-5.1.2: Device Control

**Description:** Restrict which removable media and peripheral device classes, namely USB mass storage, Bluetooth, and other portable I/O devices, may connect to and transfer data on managed endpoints, blocking or read-only-restricting unauthorized devices per policy, and document the permitted device classes and exception process in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MP-7 (partial) and SC-41 (partial) mappings, split by mechanism. Restricting the use of removable and portable storage media is MP-7's media-use concern, while logically disabling or restricting peripheral device classes and I/O ports such as USB, Bluetooth, and other portable I/O is SC-41's port-and-I/O-device-access concern.

Both are cited at the base because neither control has an enhancement in SP 800-53 Rev 5 that better fits endpoint-enforced device control. Both are partial because this activity covers the logical, EPP-enforced slice rather than physical port removal or program-wide media handling. The permitted device classes and the exception process are the policy decision documented in the CMP.

#### DI-5.1.3: Application Control

**Description:** Enforce application allowlisting on managed endpoints so that only explicitly authorized executables, scripts, and installers may run under a deny-by-default, permit-by-exception policy, and document the allowlist and its exception process in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Extensive

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's CM-7(5) (partial) mapping, cited at the enhancement level rather than the CM-7 base, because enforcing a deny-by-default, permit-by-exception software allowlist is exactly CM-7(5)'s authorized-software, allow-by-exception method.

With Attack Surface Reduction's CM-7(2) rule-based prevention, it is the other half of the runtime program-execution-prevention and software-allowlisting forward reference that Secure Compute Baselines defers to this outcome.

This activity also carries the outcome's SC-18 (partial) mapping. Scripts are mobile code, so an allowlist that names which scripts may run is the program's definition of acceptable mobile code, and its block-and-alert record is how that code's use is monitored.

It is marked partial because the allowlist is enforced on the agentable endpoint and compute fleet, with the non-agentable OT and legacy asset class excluded, and the allowlist contents and exception process are documented in the CMP.

Level of Effort is Extensive and Time Estimation Long-term because an accurate allowlist is an organization-wide process change rather than a configuration task. Every business unit's software has to be discovered and adjudicated, and the policy runs in audit mode long enough to find what a deny-by-default posture would have broken before it can be enforced. An exception path also has to be staffed for the life of the control, so the calendar cost is dominated by that adjudication rather than by deploying the mechanism.

#### DI-5.1.4: Collaborative Computing Device Control

**Description:** Prohibit remote activation of cameras, microphones, and other collaborative computing devices, provide users an explicit indication when one is in use, and disable or physically remove them on endpoints used in spaces where they are not permitted.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-15 (full) mapping. In classified spaces the requirement is usually stricter than indication, since an indicator light protects nobody from a device that should not be there. Thus, endpoints are procured without cameras and microphones or have them disabled in firmware. What may enter a secure space physically is the PSO's decision, and this activity configures the endpoints to match it.

### DI-5.2: Malicious Code Protection

**Description:** Malicious Code Protection is the endpoint's anti-malware layer, blocking known and novel malicious code on each path by which it reaches or executes on a device. Deploy the EPP's behavioral and heuristic engine across the managed endpoint and compute fleet as the mandatory floor. Then layer the narrower path-specific protections above it, namely controlled folder access against unauthorized encryption, host-level blocking of malicious network destinations and web content, and runtime protection sensors on the containers and cloud workloads a conventional endpoint agent cannot be installed on. It is the block-before-execution floor that Endpoint Detection instruments behind and Endpoint Response acts through.

**NIST Control Mapping:**

- **SI-3 (partial):** claimed in part and shared across this outcome's five activities, each of which blocks a different malicious-code delivery or execution path. Behavioral Anti-Malware is the core behavioral and heuristic anti-malware engine and the primary malicious-code-protection floor, while Ransomware-Protected Folders adds controlled folder access against unauthorized encryption. Network Protection performs host-level blocking of connections to malicious IPs and domains at the host's network entry and exit points, and Web Protection blocks malicious and phishing URLs at the browser layer. Finally, Container/Workload Runtime Protection (CWPP) extends the same sensor-based runtime protection to containers and cloud workloads the endpoint agent cannot be installed on. It is cited at the base because none of SI-3's Rev 5 enhancements describe these preventive mechanisms more precisely than the base control's malicious-code-protection intent.
- **Declined:** the two network-facing reputation-blocking activities, Network Protection and Web Protection, deliberately claim no SC-7 citation. Host-level reputation blocking on the endpoint itself is the endpoint's own malicious-code protection. Perimeter and internal boundary protection is owned by the Network and Environment domain's own outcomes and is not re-claimed here, consistent with the cross-pillar convention. The host-boundary enforcement that does cite SC-7(12) sits in the sibling Host Hardening and Integrity Protection outcome rather than here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the anti-malware engine and the path-specific protections layered above it are deployed across the managed endpoint, compute, and workload fleet wherever that fleet runs.
- **Air-Gapped/Isolated:** included per the Deployment Type union rule, but three of this outcome's activities are qualified there rather than applying unmodified, and an air-gapped deployment has to design for that rather than assume it. Network Protection and Web Protection resolve destinations against vendor reputation and threat-intelligence services, and Behavioral Anti-Malware depends on cloud-delivered machine-learning verdicts and a current definition set. Each of the three requires an on-premises management plane inside the enclave plus a governed offline transfer mechanism that stages definitions and reputation data across the air gap on a defined cadence. Where no such transfer is established, these activities degrade to their locally-held content, and the residual gap belongs in the risk-acceptance record rather than going unstated.
- **Cyber-Physical System (OT/ICS):** omitted. These EPP agent mechanisms require an agentable endpoint or compute host, so the non-agentable OT and legacy asset class is protected through the compensating controls of Unpatchable/Legacy Asset Compensating Controls rather than an on-device EPP agent.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable fleet where the behavioral anti-malware engine, controlled folder access, and the host's network and web protections run.
- **Container:** the containers, container hosts, and cloud compute workloads Container/Workload Runtime Protection (CWPP) reaches with sensors precisely because a conventional endpoint agent cannot be installed on them.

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

**Supplemental Guidance:** The behavioral and heuristic detection engine is the core of the outcome's SI-3 mapping and the primary of its five SI-3 slices. Ransomware-Protected Folders, Network Protection, and Web Protection each block one narrower malicious-code delivery or execution path, while Container/Workload Runtime Protection (CWPP) carries the same runtime protection onto the container and cloud-workload form factors this engine's agent cannot be installed on. This activity, on the other hand, is the general anti-malware engine that detects and blocks known and novel malicious code at execution across the fleet. It is the mandatory malicious-code-protection floor the other four layer above.

SI-3 is cited at the base and marked partial because none of its SP 800-53 Rev 5 enhancements describe the engine more precisely than the base's malicious-code-protection intent and because the five SI-3 activities share the control as distinct slices.

It is Level 1 as that mandatory floor, and it is not tagged Automate because it is ongoing on-device runtime protection rather than a pipeline-integrated gate that replaces a manual review step. Recurring cost is Moderate because the next-generation anti-malware engine typically carries an ongoing per-endpoint subscription.

#### DI-5.2.2: Ransomware-Protected Folders

**Description:** Enable controlled folder access on managed endpoints so that only trusted, authorized processes may modify designated protected directories, blocking ransomware and other unauthorized processes from encrypting or altering their contents.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping, since controlled folder access that permits only trusted processes to modify protected directories is a targeted malicious-code protection against ransomware. It is cited at the SI-3 base because none of its Rev 5 enhancements describe controlled folder access more precisely.

It is Level 2 because it is an additional protective layer above the mandatory malicious-code-protection floor rather than the anti-malware engine itself, and it is not tagged Automate because it is ongoing on-device preventive enforcement rather than a pipeline gate replacing manual review.

#### DI-5.2.3: Network Protection

**Description:** Enable host-level network protection on the endpoint to block outbound connections to known-malicious IP addresses and domains using reputation and threat-intelligence sources, cutting off command-and-control callbacks and malicious downloads at the device before they complete.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping. Host-level blocking of connections to known-malicious IP addresses and domains is malicious-code protection applied at the host's network entry and exit points, which cuts off command-and-control and malicious-download paths on the device.

It deliberately claims no SC-7 citation because this is the endpoint's own on-device blocking rather than perimeter or internal boundary control, which the Network and Environment domain owns and this activity does not re-claim, consistent with the cross-pillar convention. It is Level 2 as a reputation-based layer above the mandatory anti-malware floor and complementary to the Network and Environment domain's perimeter filtering. It is not tagged Automate because it is ongoing runtime enforcement rather than a pipeline gate.

#### DI-5.2.4: Web Protection

**Description:** Enable web protection on the endpoint to block access to known-malicious and phishing URLs and unwanted web content at the browser and network layer, preventing users from reaching sites that deliver malware or harvest credentials.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping and shares SI-3 with Network Protection as a distinct slice. Network Protection blocks malicious IPs and domains at the connection layer, while this activity blocks malicious and phishing URLs and unwanted web content at the browser layer. Both prevent malicious-code delivery and credential harvesting from the web.

Like Network Protection it deliberately claims no SC-7 citation, since URL filtering on the endpoint is the device's own malicious-content protection rather than the Network and Environment domain's boundary protection. It is Level 2 as a layer above the mandatory anti-malware floor and is not tagged Automate because it is ongoing runtime enforcement rather than a pipeline gate.

#### DI-5.2.5: Container/Workload Runtime Protection (CWPP)

**Description:** Deploy cloud workload protection platform sensors across the program's containers, container hosts, and cloud compute workloads so that malicious processes, container escapes, privilege-escalation attempts, and execution of binaries absent from the deployed image are detected and blocked on the workload itself.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-3 (partial) mapping as its container and cloud-workload slice. It is the same agent-and-sensor runtime protection model the rest of this outcome applies to the endpoint and compute fleet, extended to the compute form factors a conventional EPP agent cannot be installed on. It is cited at the SI-3 base for the same reason its siblings are, since none of the control's Rev 5 enhancements describe workload runtime protection more precisely than the base's malicious-code-protection intent.

It opens no CM-7-family claim for its image-immutability enforcement. Blocking a binary that was not in the deployed image is the same deny-by-default allowlisting Application Control (Execution and Device Control) already claims under CM-7(5) (partial) for the fleet, realized here through the image as the allowlist rather than through a separately maintained one, so that claim is not reopened.

It likewise claims no RA-5, because the vulnerability scanning of container images is owned pre-deployment by the Application domain's Container Image Vulnerability Scanning Integration and at runtime by Endpoint Detection's Vulnerability Scanning. This sensor's runtime view complements those findings rather than reproducing them. It is not tagged Automate, matching every other preventive activity in this outcome, because it is ongoing on-workload runtime enforcement rather than a pipeline-integrated gate that replaces a manual review step. It is Level 2 because Behavioral Anti-Malware meets the mandatory malicious-code-protection floor on the agentable fleet, while this activity extends that protection to workloads that fleet's agent never reaches.

### DI-5.3: Host Hardening and Integrity Protection

**Description:** Host Hardening and Integrity Protection defends the running host, and the security tooling installed on it, against an adversary who is already executing code there. Enable the EPP's memory-corruption exploit mitigations and its tamper-protection controls across the agentable endpoint and compute fleet, and enforce a default-deny inbound host-firewall ruleset on endpoints, servers, and mobile devices. These controls keep the rest of the preventive tier enforceable, since an agent that can be trivially disabled leaves every other preventive control on the device unenforced.

**NIST Control Mapping:**

- **SC-7(12) (partial):** Host Firewalls enforces the default-deny inbound ruleset on endpoints, servers, and mobile devices, cited deliberately at this enhancement because Rev 5 wrote SC-7(12) specifically for host-based boundary mechanisms on servers, workstations, and mobile devices. It does not collide with the Network and Environment domain's own SC-7 base and perimeter-focused enhancements, which remain that domain's territory, and it is partial for the host-enforced slice.
- **SI-7 (partial):** Tamper Protection protects the integrity of the EPP/EDR agent itself against being disabled, uninstalled, or modified. It is cited at the base because none of SI-7's Rev 5 enhancements describe runtime self-protection of the security agent more precisely than the base's integrity intent. It stays distinct from the SI-7(1), SI-7(9), and SI-7(10) claims Endpoint Detection holds for the host's file, directory, registry, and boot surfaces. It is also one of two base slices alongside the Application domain's External Runtime Service and Client-Side Code Governance, which holds the integrity verification of externally hosted client-side code, and the two are tracked together.
- **SI-16 (partial):** Exploit Protection enforces the memory-corruption exploit mitigations, namely data execution prevention, address space layout randomization, and control-flow guard, on the agentable fleet. It is cited at the base because SI-16 has no enhancements in SP 800-53 Rev 5. It is the enforcement half of the control and is tracked together with the production half, the Application domain's Secure Coding Standards and Build Hardening. That outcome's compiler and linker settings determine whether a binary the program builds can benefit from these mitigations at all.
- **SC-3 (full):** the only claim of the control in the framework, carried by Security Function Isolation, which isolates the security functions on a host from its non-security functions.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** exploit mitigations, agent tamper protection, and the host-firewall ruleset are enforced across the agentable endpoint and compute fleet wherever that fleet runs.
- **Air-Gapped/Isolated:** applies to all three activities without qualification, each being enforced locally on the host from configuration the management plane inside the enclave supplies rather than from an external reputation or verdict service.
- **Cyber-Physical System (OT/ICS):** omitted. These EPP agent mechanisms require an agentable endpoint or compute host, so the non-agentable OT and legacy asset class is protected through the compensating controls of Unpatchable/Legacy Asset Compensating Controls rather than an on-device EPP agent.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable endpoint and compute fleet on which all three activities operate, the exploit mitigations and the agent's tamper protection running in the host's own runtime and the default-deny inbound firewall ruleset at its network edge.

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

**Supplemental Guidance:** Memory-corruption exploit mitigations are this activity's slice of the outcome, carrying the SI-16 mapping. Data execution prevention, address space layout randomization, and control-flow guard protect running process memory from unauthorized code execution, which is exactly SI-16's concern. SI-16 is cited at the base because it has no enhancements in SP 800-53 Rev 5.

It is marked partial for two reasons. First, these mitigations are enforced on the agentable endpoint and compute fleet, with the non-agentable OT and legacy asset class excluded and protected instead through Unpatchable/Legacy Asset Compensating Controls. Second, it is the enforcement half of a control whose production half is held by the Application domain's Compiler and Linker Hardening Flag Enforcement. No host setting can retrofit these protections onto a binary built without position-independent code, relocation read-only, stack protectors, or control-flow instrumentation, so the two are tracked together. It is not tagged Automate because it is ongoing on-device preventive enforcement rather than a pipeline-integrated gate that replaces a manual review step. It is Level 1 because memory protection is a baseline defensive floor rather than an optional hardening layer.

#### DI-5.3.2: Tamper Protection

**Description:** Enable the EPP/EDR agent's tamper-protection controls so that its processes, services, drivers, registry keys, and configuration cannot be disabled, uninstalled, or modified by malware or an unauthorized user, and restrict any change to authenticated management channels.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Protecting the integrity of the security tooling itself is this activity's contribution, carrying the SI-7 mapping. Preventing the EPP/EDR agent's processes, drivers, and configuration from being disabled, uninstalled, or altered by malware or an unauthorized user protects the software that delivers every preventive and detective control this capability fields on the device.

SI-7 is cited at the base and marked partial because none of its SP 800-53 Rev 5 enhancements describe runtime self-protection of the security agent more precisely than the base's software-integrity intent. The claim is also scoped to the EPP/EDR agent's own integrity rather than the program-wide software and firmware integrity SI-7 can span. It is not tagged Automate because it is ongoing on-device enforcement rather than a pipeline gate replacing a manual review step, and it is Level 1 because an agent that can be trivially disabled would leave the endpoint's other preventive controls unenforced.

#### DI-5.3.3: Host Firewalls

**Description:** Configure and enforce host-based firewall rulesets on managed endpoints, servers, and mobile devices under a default-deny inbound posture, permitting only the ports and services the service restriction policy authorizes, and document the host-firewall rule baseline in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Host-based boundary enforcement is this activity's role, carrying the SC-7(12) mapping. It is cited deliberately at the enhancement level rather than the SC-7 base because Rev 5 wrote SC-7(12) specifically for host-based boundary mechanisms on servers, workstations, and mobile devices, which is exactly what an endpoint host firewall is.

This is why Host Firewalls cites SC-7 where the sibling Malicious Code Protection outcome's Network Protection and Web Protection activities deliberately declined it. Those two perform host-level reputation blocking as malicious-code protection, whereas this activity enforces a host boundary. The host-based enhancement does not collide with the Network and Environment domain's own SC-7 base and perimeter-focused enhancements, which remain that domain's territory. It is marked partial for the host-enforced slice on the agentable fleet, and it is not tagged Automate because it is ongoing on-device boundary enforcement rather than a pipeline gate. The permitted ports and services its default-deny ruleset allows are governed by the service restriction policy Policy Service Restrictions (Configuration Policy Orchestration) maintains and documented in the CMP.

#### DI-5.3.4: Security Function Isolation

**Description:** Isolate each host's security functions from its non-security functions using hardware-backed or hypervisor-enforced protections, so that compromised application code cannot alter the code and data that enforce security on the same host.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-3 (full) mapping. It is Level 2 because SC-3 is drawn into the High baseline only, and where the program's baseline is High, the activity is mandatory. Virtualization-based protection of credentials and kernel integrity is the usual mechanism on modern endpoints and servers, and it is the platform feature that makes the sibling Tamper Protection more than a setting an administrator-level attacker can turn off.

### DI-5.4: Endpoint Detection

**Description:** Endpoint Detection fields the sensors, scanners, and telemetry that surface a compromise, a vulnerability, or an unauthorized change the preventive controls did not stop or were never meant to catch. Deploy and operate the on-device detection mechanisms across the managed endpoint and compute fleet, including vulnerability scanning, file integrity monitoring, EDR telemetry, custom indicator matching, and analyst-driven threat hunting, so what the preventive outcomes cannot block still becomes visible. This tier does not block or contain, since that is the preventive tier's job and Endpoint Response's reactive one. Instead, it produces the findings and telemetry that the security organization, Endpoint Response, and the Operate pillar's Response domain act on.

**NIST Control Mapping:**

- **RA-5 (partial):** Vulnerability Scanning is the scanning-and-monitoring mechanism that discovers vulnerabilities on endpoints and compute hosts, cited at the base for that general scanning obligation. It is a two-way partial claim on the RA-5 base with Risk-Based Prioritization Criteria, under Vulnerability and Patch Management in Configuration Policy Orchestration, which owns the prioritization dimension and consumes this scan's output.
- **RA-5(2) (partial):** claimed by that same activity rather than left to the base, for keeping the vulnerabilities to be scanned for current, which a continuously-updated plugin and signature feed satisfies. No other outcome in the framework claims the enhancement, and it is partial because it is scoped to the endpoint and compute-host fleet this outcome instruments rather than to every scanned surface in the program.
- **RA-5(5) (partial):** also claimed by Vulnerability Scanning, for the privileged access the scanner is granted on the components it examines, which is what makes the authenticated scanning that activity's own Description specifies possible at all and is the enhancement's entire subject. No other outcome claims it either, and it is likewise partial for this outcome's fleet.
- **RA-10 (partial):** Advanced Threat Hunting delivers the endpoint-scoped cyber threat hunting capability that searches for indicators of compromise evading existing controls, cited at the base because RA-10 has no enhancements in SP 800-53 Rev 5.
- **SI-4 (partial):** a two-way claim on the base shared by EDR Sensor Deployment and EDR Passive/Audit Mode. EDR Sensor Deployment establishes the monitoring coverage by enrolling the sensor across the fleet, which is SI-4's deploy-monitoring-devices-across-the-system dimension, while EDR Passive/Audit Mode is the observe, log, and alert operating dimension of that monitoring.
- **SI-4(2) (partial):** carried by EDR Passive/Audit Mode alongside its share of the base, for the platform's automated near-real-time analysis of endpoint events. It is split from the framework's other holders of the enhancement by the event class analyzed, namely the endpoint's own process, file, and behavioral telemetry.
- **SI-4(5) (partial):** also carried by EDR Passive/Audit Mode, for the alert it raises to defined personnel when that analysis produces an indication of compromise, split from the framework's other holders on the same event-class basis.
- **SI-4(7) (partial):** carried by EDR Blocking/Enforcement Mode for the sensor's automatic kill, quarantine, or block of a detected malicious process.
- **SI-4(24) (partial):** shared as distinct slices by Custom File Indicators and Custom Network Indicators for the file-based and network-based custom IOCs deployed to the EDR platform.
- **SI-7(1) (partial):** carried by Endpoint File Integrity Monitoring for detecting unauthorized changes to critical system files.
- **SI-7(7) (partial):** held nowhere else in the framework, carried by the same activity, whose unauthorized-change alerts are routed into the program's incident response capability rather than left in a standalone console. It is partial because the incident handling those alerts feed belongs to the Response domain's Automated Incident Creation and Enrichment rather than to this outcome.
- **SI-7(9) (partial):** carried by Boot Integrity and Device Health Attestation for the measured-boot and TPM-backed verification of the device's boot integrity.
- **SI-7(10) (partial):** carried by the same activity for the secure-boot protection of boot firmware. All four SI-7 enhancements are kept distinct from Host Hardening and Integrity Protection's Tamper Protection, which claims the SI-7 base for the security agent's own runtime self-protection.
- **Declined:** Unmanaged/Rogue Device Discovery deliberately carries no independent citation. Its EDR-based detection of unenrolled devices is a coverage-gap signal that feeds Asset Management's existing joint CM-8(3) discovery process and the Network and Environment domain's NAC quarantine action rather than re-claiming either control. This is consistent with how other supporting activities in this domain contribute without an independent mapping.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the scanners, sensors, and integrity monitors this outcome fields are deployed across the managed endpoint and compute fleet wherever that fleet operates.
- **Air-Gapped/Isolated:** included per the Deployment Type union rule, but the activities that depend on externally-sourced content are qualified there and have to be designed for rather than assumed. Vulnerability Scanning is only as current as its plugin and signature feed, which in an isolated enclave has to arrive through a governed offline transfer on a defined cadence rather than from the vendor directly. The same transfer path is what keeps Custom File Indicators and Custom Network Indicators supplied with externally-derived indicator content. The EDR platform's management and analysis plane must likewise be deployed on-premises inside the enclave rather than consumed as a vendor-hosted service. That is a different deployment of EDR Sensor Deployment's platform than the connected case and should be scoped as such. Where an offline feed cannot be established, the resulting staleness in scanning and indicator coverage belongs in the risk-acceptance record rather than being left implicit.
- **Cyber-Physical System (OT/ICS):** omitted. These detection mechanisms require an agentable endpoint or compute host, so the non-agentable OT and legacy asset class is covered through Unpatchable/Legacy Asset Compensating Controls and OT Baseline Configuration Drift Detection rather than an on-device detection agent.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable endpoint and compute-host fleet that the vulnerability scanner, file integrity monitor, EDR sensor, custom indicators, and boot attestation all instrument, each activity operating on the same fleet from the device side.

**Security Impact:** High

#### DI-5.4.1: Vulnerability Scanning

**Description:** Deploy and operate the authenticated vulnerability scanning mechanism that discovers and continuously monitors known vulnerabilities and security misconfigurations across managed endpoints and compute hosts, feeding its findings to Risk-Based Prioritization Criteria (Vulnerability and Patch Management, Configuration Policy Orchestration) for ranking and remediation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-5 (partial) mapping for the scanning-and-monitoring dimension specifically. It is the mechanism that produces the vulnerability findings, cited at the base for that general scanning obligation.

Two enhancements are claimed alongside it rather than folded into the base, because each names a property of this scanner that a base-only citation would leave an assessor guessing about.

RA-5(5) is the privileged access the scanner holds on the components it examines. Authenticated scanning is what separates a credentialed view of installed packages, patch levels, and local misconfigurations from a network-visible guess, so an unauthenticated scan against the same fleet would produce a materially thinner finding set. Thus, provisioning and protecting those scan credentials is part of building the activity rather than an afterthought.

RA-5(2) is keeping the vulnerability list the scanner checks for current, satisfied by a plugin and signature feed that updates continuously, since a scanner running a stale plugin set reports a clean fleet by omission. Both are marked partial for the endpoint and compute-host fleet this activity covers.

It fulfills the forward reference that Risk-Based Prioritization Criteria (Vulnerability and Patch Management, Configuration Policy Orchestration) records in its own guidance, where that activity's RA-5 (partial) prioritization claim names this scanning activity as the owner of the scan whose output it consumes. The two together form a two-way partial split on the RA-5 base, with this activity producing the findings and that activity ranking them. It is tagged Automate because the scanner runs on a schedule and continuously across the fleet, replacing manual per-host vulnerability inspection.

#### DI-5.4.2: Endpoint File Integrity Monitoring (FIM)

**Description:** Deploy file integrity monitoring on managed endpoints and compute hosts to baseline and continuously watch critical system files, directories, and registry locations, alerting when they are changed in an unauthorized or unexpected way that indicates tampering or compromise.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(1) mapping, cited at the enhancement level because performing an integrity check on system files and alerting on unexpected changes is exactly what SI-7(1) describes, more precisely than the SI-7 base.

It is scoped to detecting unauthorized or unexpected changes as a security-monitoring function. It deliberately does not re-claim the governed IT change-management process that Asset Lifecycle Change Control (Asset Lifecycle) owns under CM-3, since FIM surfaces changes that fall outside that authorized process rather than administering the process itself.

Its SI-7(1) enhancement claim is also distinct from Host Hardening and Integrity Protection's Tamper Protection, which claims the SI-7 base for the EPP/EDR agent's own runtime self-protection, whereas this activity checks the integrity of the host's broader file, directory, and registry surface. It is not tagged Automate because, like the outcome's other ongoing on-device runtime monitoring, it is continuous detection rather than a pipeline-integrated gate that replaces a manual review step.

This activity also carries the outcome's SI-7(7) (partial) mapping. Each unauthorized change it detects is forwarded as an event into the Response domain's Automated Incident Creation and Enrichment, so an integrity violation opens an incident rather than waiting in the FIM console for someone to notice it.

#### DI-5.4.3: Advanced Threat Hunting

**Description:** Conduct proactive, analyst-driven hunts across endpoint telemetry to search for indicators of compromise and adversary tradecraft that evade automated detection, and route confirmed findings to Endpoint Response and the incident-response process.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-10 mapping, since establishing and exercising a capability that searches endpoint telemetry for indicators of compromise and disrupts threats evading existing controls is precisely RA-10's scope. It is cited at the base because RA-10 has no enhancements in SP 800-53 Rev 5.

It is marked partial because the hunt here is scoped to endpoint telemetry, while a program-wide hunt capability also spans the network, data, and identity telemetry those pillars own.

It is deliberately not tagged Automate because it is a human-led, hypothesis-driven analytical practice rather than a tool-driven scan or gate that replaces manual review, the same exclusion the framework applies to penetration testing and red teaming. The EDR tooling it draws on is instrumented by the outcome's other activities. It is Level 3 as a mature capability beyond the mandatory detection floor, and it is event-driven because hunts are launched in response to new threat intelligence, tradecraft, and hypotheses rather than on a fixed calendar.

#### DI-5.4.4: Custom File Indicators

**Description:** Define and deploy custom file-based indicators of compromise, namely cryptographic hashes, YARA rules, and file attributes, to the EDR platform so it detects and alerts on known-malicious files specific to the program's threat model.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SI-4(24) mapping, cited at the enhancement level rather than the SI-4 base because deploying and matching against defined IOCs is exactly what SI-4(24) describes, more precisely than the base's general system-monitoring intent.

It shares SI-4(24) with Custom Network Indicators as a distinct slice, mirroring how the Malicious Code Protection outcome splits SI-3 across activities by mechanism. This activity carries the file-based IOCs, such as hashes, YARA rules, and file attributes, while that activity carries the network-based IOCs. It is not tagged Automate because defining and loading indicator content is a configuration and definition activity rather than a scan or gate, even though the EDR then matches against it continuously. The base system-monitoring dimension of SI-4 is claimed by the EDR sensor and mode activities, namely EDR Sensor Deployment and EDR Passive/Audit Mode.

#### DI-5.4.5: Custom Network Indicators

**Description:** Define and deploy custom network-based indicators of compromise, namely malicious IP addresses, domains, URLs, and traffic signatures, to the EDR platform so it detects and alerts on adversary command-and-control and exfiltration infrastructure specific to the program's threat model.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the other half of the outcome's SI-4(24) mapping, the network-based IOCs, sharing the enhancement with Custom File Indicators as a distinct slice by mechanism.

It is a detection-and-alert capability and is deliberately kept separate from Malicious Code Protection's Network Protection, which blocks connections to malicious IPs and domains as SI-3 malicious-code protection. That activity prevents the connection on the device, while this activity surfaces and alerts on adversary infrastructure the program specifically cares about, so the two claim different controls for different jobs. Like Custom File Indicators, it is not tagged Automate because loading indicator content is a definition activity rather than a scan or gate, and it does not re-claim the SC-7 boundary protection the Network and Environment domain owns.

#### DI-5.4.6: EDR Blocking/Enforcement Mode

**Description:** Configure the EDR sensor in blocking mode so it automatically kills, quarantines, or blocks a detected malicious process on the endpoint without waiting for analyst action, and document the block-mode policy scope and exclusions in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Automatic response to a detected threat is this activity's slice, carrying the outcome's SI-4(7) mapping. Configuring the sensor to kill, quarantine, or block a malicious process the moment monitoring flags it is exactly the monitoring-driven automated response SI-4(7) describes. It is cited at the enhancement level rather than the SI-4 base because it is a response action rather than the observe-and-alert function.

It is deliberately distinct from the preventive tier's blocking, which stops known techniques by signature and rule before execution under the SI-3, CM-7-family, and related controls Malicious Code Protection and Execution and Device Control hold. It is also distinct from Endpoint Response's analyst-driven containment, since this is the detection sensor's own automated reaction to a suspicious event it surfaced.

It complements EDR Passive/Audit Mode, which carries the SI-4 base observe-and-alert dimension. It is Level 2 because automatic blocking is typically staged on after audit-mode tuning and carries operational risk that a base monitoring posture does not. It is tagged Automate because the sensor takes the containment action itself without an analyst in the loop, replacing manual per-alert response, and the block-mode scope and exclusions are the policy decision documented in the CMP.

#### DI-5.4.7: EDR Passive/Audit Mode

**Description:** Run the EDR sensor in passive audit mode to observe, log, and alert on suspicious and malicious activity without automatically blocking it, supporting sensor tuning, staged rollout, and environments where automatic blocking carries unacceptable operational risk.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The observe, log, and alert operating dimension is this activity's slice of the outcome's SI-4 base, shared with EDR Sensor Deployment. That activity establishes the monitoring coverage by enrolling the sensor across the fleet, while this activity is the base's detect-and-alert function that watches endpoint activity and raises alerts on suspicious and malicious behavior.

SI-4 is cited at the base for that coverage-and-operating share and marked partial because it carries only this operating-mode slice of the outcome's broader SI-4 family. Two enhancements land here alongside it.

SI-4(2) is claimed for the automated near-real-time analysis the EDR platform performs on the process, file, and behavioral telemetry the sensor streams, which is the mechanism that turns raw endpoint events into a verdict without an analyst reading them. It is a slice split by event class from the framework's other SI-4(2) holders. These are Identity Platform Threat Detection and Hardening's identity events, Third-Party Application and SaaS Access Governance's SaaS events, Database and Storage Threat Detection's data-service events, Industrial Protocol Filtering (DPI)'s OT protocol events, and the Operate pillar's Platform-Native Threat Detection for provider control-plane events.

SI-4(5) is claimed for the alert this mode raises to defined personnel when that analysis produces an indication of compromise. It is the precise enhancement for this activity rather than a convenient one, because it obliges an alert and stops there without imposing any response obligation. That is exactly what separates audit mode from the sibling EDR Blocking/Enforcement Mode's SI-4(7) automated termination. The Network and Environment domain's OT/Legacy Passive Monitoring draws the same distinction in holding SI-4(5) for its own human-in-the-loop path, and the two claims are disjoint by monitored surface, endpoint telemetry here and OT segment traffic there.

This activity is the complementary counterpart to EDR Blocking/Enforcement Mode's SI-4(7) automated response, providing the non-blocking posture used for tuning, staged rollout, and environments where automatic blocking is too risky. It is Level 1 because continuous endpoint monitoring is the mandatory detection floor. It is not tagged Automate because, like the outcome's other ongoing runtime monitoring, it observes and alerts rather than taking an automated enforcement action or serving as a pipeline gate.

#### DI-5.4.8: EDR Sensor Deployment

**Description:** Install and enroll the EDR sensor agent across the managed endpoint and compute fleet through automated deployment tooling so that every reachable host reports telemetry to the EDR platform, establishing the coverage the outcome's other EDR detection and response activities depend on.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Establishing monitoring coverage across the fleet is this activity's contribution to the outcome's SI-4 base, which it shares with EDR Passive/Audit Mode. SI-4's base language explicitly includes deploying monitoring devices strategically across the system, and enrolling the sensor on every reachable endpoint and compute host is exactly that deploy-monitoring-coverage dimension. EDR Passive/Audit Mode provides the observe-and-alert operating dimension of the same base.

It carries an independent citation rather than standing as an uncited prerequisite precisely because SI-4's deploy-monitoring-devices requirement is a distinct, control-bearing dimension the sensor rollout satisfies, unlike a pure governance step.

SI-4 is cited at the base and marked partial for this coverage slice, and together with EDR Blocking/Enforcement Mode's SI-4(7) and the custom-indicator activities' SI-4(24) it makes up the outcome's SI-4 family.

It is tagged Automate because the sensor is pushed and enrolled across the fleet through automated deployment tooling, replacing manual per-host installation.

One-time cost is High rather than Moderate because this activity is where the EDR platform itself is acquired and stood up, not merely configured, which is a significant new line item requiring budget approval. Recurring cost is Moderate because the platform then carries an ongoing per-endpoint subscription. Level of Effort stays Moderate despite that, since the rollout itself is a scoped, tool-driven push rather than the organization-wide adjudication that makes Execution and Device Control's Application Control expensive in labor.

#### DI-5.4.9: Unmanaged/Rogue Device Discovery

**Description:** Use the EDR platform's network-visibility data to identify devices communicating on the network that lack an enrolled EDR sensor, surfacing EDR coverage gaps as a detection signal for reconciliation.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity deliberately carries no independent NIST Control Mapping of its own. Its EDR-based detection of devices that lack an enrolled sensor is a coverage-gap signal, not a component-inventory or detection control in its own right. CM-8(3) is already claimed four ways. Asset Inventory and Discovery and OT/Legacy Passive Protocol-Aware Discovery (Asset Management) hold the jointly-tracked active and passive halves of device discovery. Deployment Inventory Report (Application domain) holds a third independent slice covering unauthorized application versions running on otherwise compliant hosts. Trusted Model Registry Source Validation (Artificial Intelligence domain) holds a fourth subject-split slice covering models loaded from an unapproved source. This activity feeds that existing detection process rather than adding a fifth claimant to it, mirroring how other supporting activities such as Provisioning Approval Workflows contribute without an independent mapping.

Its signal is distinct from Asset Management's active scanning and passive protocol-aware fingerprinting because it keys on EDR enrollment state rather than on the presence of the device itself, giving a second, agent-coverage-oriented view of the same unmanaged-device problem.

It complements the Network and Environment domain's NAC quarantine action, which it feeds but does not perform, so it claims neither Asset Management's CM-8(3) nor the Network and Environment domain's NAC control. It is tagged Automate because the EDR platform correlates enrollment state against observed network participants continuously, replacing manual coverage auditing, and it is Level 2 as a coverage-assurance layer above the mandatory primary discovery mechanisms.

#### DI-5.4.10: Boot Integrity and Device Health Attestation

**Description:** Enable and verify secure boot, measured boot, and TPM-backed health attestation on managed endpoints and compute hosts so that each device's boot process integrity is validated and unattested or failing devices are surfaced for reconciliation.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Boot-time integrity is this activity's slice, carrying two SP 800-53 Rev 5 enhancements split by dimension. SI-7(9) covers the measured-boot and TPM-backed attestation that verifies the integrity of the device's boot process. SI-7(10) covers the secure-boot enforcement that protects boot firmware integrity by permitting only trusted, signed boot components to execute.

Both are cited at the enhancement level as separate scoped entries because this activity genuinely spans both the verification/attestation and firmware-protection dimensions, rather than forcing one onto scope it does not match, and both are marked partial for the TPM-capable, agentable fleet.

These are kept distinct from the outcome's SI-7(1), carried by Endpoint File Integrity Monitoring for the host's file, directory, and registry surface, and from Host Hardening and Integrity Protection's Tamper Protection, which claims the SI-7 base for the security agent's own runtime self-protection. Each is a different SI-7 concern at a different layer. It is Level 2 because hardware-root-of-trust attestation strengthens posture above the mandatory detection floor and depends on TPM-capable hardware. It is not tagged Automate because it is device-level boot verification and enforcement rather than a pipeline-integrated gate that replaces a manual review step.

### DI-5.5: Endpoint Response

**Description:** Once Endpoint Detection surfaces a threat, something has to act on it where it lives, and Endpoint Response supplies that. It provides the on-device mechanisms the security organization or an automated system invokes to contain and remediate a compromised endpoint directly. Operate the response actions the EDR/XDR platform exposes across the managed endpoint and compute fleet, including cross-source detection correlation, automated investigation and remediation, remote device and file remediation actions, network isolation of a compromised host, and interactive live-response forensic sessions. This capability owns the endpoint agent's own response mechanisms, while the process and orchestration that decide when and how to trigger them, along with the broader incident lifecycle, belong to the Operate pillar's Response domain.

**NIST Control Mapping:**

- **IR-4 (partial):** Device Response and File Response both carry the base as distinct scoped slices split by target. Device Response owns the device-level remediation actions, such as killing a malicious process, deleting a malicious registry key or dropped artifact, or running an approved remediation script. File Response owns the file-level actions, namely quarantining, deleting, and restoring malicious files. This is the same distinct-slice pattern by which Malicious Code Protection splits the SI-3 base and Endpoint Detection shares the SI-4 base. Both are cited at the base because neither action matches a more precise IR-4 enhancement. The partial marking here, as on every citation below, reflects that each activity owns its specific endpoint-mechanism slice of incident handling rather than the whole IR-4 obligation. The Operate pillar's Response domain holds that obligation's planning, coordination, and program-wide execution dimensions.
- **IR-4(1) (partial):** Automated Investigation and Response carries the automation-driven triage, context-gathering, and remediation the platform performs with minimal analyst involvement. The Response domain's Incident Containment, Recovery, and Lessons Learned capability holds a second IR-4(1) (partial) slice in its SOAR Capabilities outcome, disjoint by scope from this one. This outcome owns the automation one platform's own agent performs on the device, while that outcome owns the program-wide orchestration reaching the endpoint, identity, network, cloud, and ticketing mechanisms at once. The two are tracked jointly to demonstrate the enhancement in full. That capability's SOAR playbooks and automated containment procedures are what call the isolation, device, and file response actions defined here.
- **IR-4(4) (partial):** Extended Detection and Response correlates detections across endpoint, network, identity, and cloud telemetry into a single incident view, cited at this enhancement because unified cross-source incident correlation is exactly IR-4(4)'s concern.
- **IR-4(5) (partial):** Device Isolation provides the configurable capability to network-quarantine a compromised host, cutting off its connectivity while preserving it and its management channel for investigation. It is cited at this enhancement because the on-device isolation mechanism provides exactly the automatic-disabling capability IR-4(5) names while also remaining invocable manually by an analyst.
- **IR-4(12) (partial):** Live Response provides the interactive remote-shell session that supports real-time analyst-driven forensic examination and remediation of malicious code and residual artifacts on the live device. The Evidence Preservation and Forensic Capabilities outcome of the Response domain's Incident Detection, Analysis, and Investigation capability holds a second slice disjoint by setting, and the two are likewise tracked jointly. This side covers the on-device interactive session against the live host, while that one covers the offline examination of images, memory captures, and artifacts. The forensic-process and chain-of-custody territory around that evidence belongs to that outcome rather than being claimed here.
- **Declined:** the AU-6 audit-record-correlation family is not claimed for Extended Detection and Response's cross-source correlation. Program-wide audit-record correlation is the Operate pillar's SIEM monitoring territory and is not re-claimed here, consistent with the cross-pillar convention.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the EDR/XDR platform's response actions are invoked against the managed endpoint and compute fleet wherever that fleet runs.
- **Air-Gapped/Isolated:** included per the Deployment Type union rule, with one activity qualified there. Extended Detection and Response (XDR) is ordinarily consumed as a vendor-hosted correlation plane, and an isolated enclave has no path to one. Therefore, an air-gapped deployment has to field the correlation layer on-premises inside the boundary and accept that its cross-source reach ends at the telemetry sources that also live inside it. Automated Investigation and Response depends on that same correlated view and inherits the constraint. The four remaining activities, Device Response, Device Isolation, File Response, and Live Response, act through the local management server and the sensor already on the host, so they apply unmodified once the management plane is inside the enclave.
- **Cyber-Physical System (OT/ICS):** omitted. These EDR/XDR response mechanisms require an agentable endpoint or compute host, so containment of the non-agentable OT and legacy asset class is handled through the Operate pillar's human-in-the-loop, operations-coordinated containment path rather than an on-device response agent.

**Affected Components:**

- **Device/Workstation, Virtual Machine/Server:** the agentable endpoint and compute fleet the correlation, automated investigation, device and file remediation, network isolation, and live-response session all act on.

**Security Impact:** Moderate, since a detected compromise can still be contained through network-level isolation and the Response domain's incident handling when on-device response actions are missing.

#### DI-5.5.1: Extended Detection and Response (XDR)

**Description:** Deploy and operate the XDR platform so it correlates detections and telemetry across endpoint, network, identity, and cloud sources into a unified, prioritized incident view from which the endpoint response actions in this outcome are triggered.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(4) mapping, since correlating detections and telemetry across endpoint, network, identity, and cloud sources into a single incident view is exactly the incident-information correlation IR-4(4) describes. It is cited at the enhancement level rather than the IR-4 base and marked partial for the endpoint-anchored correlation slice.

It is the aggregation layer the outcome's other five response activities are triggered from, extending beyond single-source EDR without owning the response actions themselves.

It deliberately claims no AU-6 citation, including AU-6(3), because program-wide audit-record correlation is the Operate pillar's SIEM territory and is not re-claimed here. It is not tagged Automate because it is an ongoing correlation and aggregation layer rather than a pipeline-integrated gate or an automated-enforcement action. It is Level 2 because cross-source XDR correlation strengthens posture above the mandatory single-source EDR detection floor.

#### DI-5.5.2: Automated Investigation and Response

**Description:** Configure the XDR/EDR platform's automated investigation capability to triage incoming alerts, gather related context and evidence, and take or recommend remediation actions with minimal analyst involvement, and document the automated-response scope and approval boundaries in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(1) mapping, since automation-driven triage that gathers context and takes or recommends remediation with minimal analyst involvement is precisely the automated support for the incident-handling process IR-4(1) describes. It is cited at the enhancement level rather than the IR-4 base and marked partial for the endpoint slice.

It draws on the correlated incident view Extended Detection and Response produces and drives the device, isolation, and file response mechanisms this outcome defines. However, the program-wide orchestration that decides which automated actions are authorized in which conditions belongs to the Operate pillar's Response domain, in its SOAR and approval-workflow content. The automated-response scope and approval boundaries applied on the endpoint are the policy decision documented in the CMP. It is tagged Automate because the platform performs the investigation and remediation itself with minimal analyst involvement, replacing manual per-alert triage, and it is Level 3 as an AI- and automation-driven capability beyond the mandatory detection-and-response floor.

#### DI-5.5.3: Device Response

**Description:** Use the EDR/XDR platform to take remote remediation actions on a compromised device, including killing a malicious process, deleting a malicious registry key or dropped artifact, and running an approved remediation script, without physically accessing the host.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IR-4 base mapping for the device-level remediation slice. Killing a malicious process, deleting a malicious registry key or dropped artifact, and running an approved remediation script are the containment and eradication actions taken on the device itself. They are cited at the IR-4 base because none of the control's Rev 5 enhancements describe general remote device remediation more precisely.

It shares the IR-4 base with File Response as a distinct slice split by target, with this activity owning the device-level actions and File Response owning the file-level ones. This mirrors how Malicious Code Protection splits the SI-3 base by mechanism.

It is deliberately distinct from Device Isolation, which network-quarantines the host under IR-4(5) rather than remediating on it. It is Event-Driven and not tagged Automate because it is an analyst-invoked response action taken per incident rather than an always-on automated enforcement or a pipeline gate.

#### DI-5.5.4: Device Isolation

**Description:** Configure and use the EDR/XDR platform's network-isolation capability to quarantine a compromised host from the network on demand or by automated trigger, blocking its lateral communication while preserving it and its management channel for investigation, and document the isolation scope and release criteria in the CMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(5) mapping, since the configurable capability to network-quarantine a compromised host is exactly the automatic-disabling capability IR-4(5) names. It cuts off the host's lateral connectivity while preserving it and its management channel for investigation. It is cited at the enhancement level rather than the IR-4 base and marked partial for the network-isolation slice.

It is distinct from Device Response, which remediates on the host under the IR-4 base rather than isolating it, and the isolation scope and release criteria are the policy decision documented in the CMP.

It is tagged Automate because the mechanism can quarantine the host automatically on trigger, replacing manual network quarantine, while remaining invocable manually by an analyst. The Operate pillar's Response domain owns the orchestration and playbooks that decide when an automatic isolation fires. It is Level 2 because on-demand and automated host isolation strengthens containment posture above the mandatory response floor.

#### DI-5.5.5: File Response

**Description:** Use the EDR/XDR platform to act on malicious files across the fleet, quarantining or deleting a confirmed-malicious file wherever it is found and restoring a file from quarantine when a detection is determined to be a false positive.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's IR-4 base mapping for the file-level response slice, sharing the IR-4 base with Device Response as a distinct slice split by target. Device Response acts on the device through processes, registry keys, and remediation scripts. This activity, on the other hand, acts on malicious files, quarantining or deleting a confirmed-malicious file across the fleet and restoring it from quarantine on a false positive.

It is cited at the IR-4 base because malicious-file quarantine and restore is a per-incident response action rather than a more precise IR-4 enhancement's mechanism.

It is the reactive-eradication counterpart to Malicious Code Protection's preventive blocking and deliberately does not re-claim that outcome's SI-3 mapping. SI-3 there is the block-before-execution layer, while this is the after-detection response action, so the two claim different controls for different jobs. It is Event-Driven and not tagged Automate because it is an analyst-invoked response action taken per incident rather than an automated enforcement or a pipeline gate.

#### DI-5.5.6: Live Response

**Description:** Establish an interactive live-response session capability that gives an authorized analyst a real-time remote shell on a compromised endpoint for hands-on forensic collection, examination, and remediation, and restrict session initiation to authenticated, authorized responders.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IR-4(12) mapping, since an interactive remote-shell session for real-time collection, examination, and remediation of malicious code and residual artifacts on the live device is precisely the forensic-analysis dimension IR-4(12) describes. It is cited at the enhancement level rather than the IR-4 base and marked partial for the on-device session slice.

It is the endpoint mechanism the Operate pillar's Response domain uses for on-device evidence collection, named as such by that domain's Evidence Preservation and Forensic Capabilities outcome (Incident Detection, Analysis, and Investigation). That outcome holds a second IR-4(12) (partial) slice disjoint by setting from this one. This activity owns the interactive session examining malicious code and residual artifacts on the live device, while that outcome owns the offline examination of images, memory captures, and artifacts once they have been taken off the system. The two are tracked jointly to demonstrate the enhancement in full.

The forensic-process and chain-of-custody territory around the evidence this session collects belongs to that outcome and is not claimed here. It is deliberately not tagged Automate because it is a human-led, interactive analyst session rather than a tool-driven scan, gate, or automated-enforcement action, the same exclusion the framework applies to threat hunting and penetration testing. It is Level 3 as a mature, hands-on forensic capability beyond the mandatory response floor, and session initiation is restricted to authenticated, authorized responders.

## DI-6: Configuration Management Planning

Configuration Management Planning consolidates the configuration-management determinations produced across the domain's other capabilities, namely Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security, into a single governing document. Without it, each capability's policies, thresholds, and procedures would stay scattered across separate outcomes. Secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds are all configuration-management decisions in substance, even though different capabilities make them. The Configuration Management Plan (CMP) is where they become one referenceable, AO-facing artifact. However, unlike the Identity domain's Account Management Plan, this capability does not need its own compliance-verification outcome. Configuration Policy Orchestration's Configuration Monitoring outcomes and Device Compliance already check live configuration against the CMP across the domain, so a separate verification function here would only repeat their work.

### DI-6.1: Configuration Management Plan (CMP)

**Description:** The Configuration Management Plan (CMP) is the Device and Infrastructure domain's governing configuration-management plan-type deliverable. Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security each hand their provisioning, hardening-standard, change-control, decommissioning, policy, and response-threshold determinations to this single authoritative document rather than leaving them scattered across their own outcomes. Specifically, the first contributes Secure-By-Default Provisioning and Provisioning Approval Workflows (Secure Resource Provisioning) together with Change Approval Workflow and Emergency Change Process (Asset Lifecycle Change Control), the second Configuration Frameworks (Secure Configurations), the third Compliance Policy Definitions (Device Compliance) and Service Restriction Policy Framework (Policy Service Restrictions), and the fourth Application Control (Execution and Device Control) and Host Firewalls (Host Hardening and Integrity Protection). It is the concrete artifact that operationalizes the program's configuration-management policy and procedures, giving provisioning, baseline enforcement, compliance, and endpoint protection and response activities one referenceable source.

**NIST Control Mapping:**

- **CM-1 (partial):** this outcome operationalizes the configuration-management slice of the policy-and-procedures requirement, while the broader CM-family policy is satisfied across other domains and the program's governance outcomes.
- **CM-9 (full):** the on-point control for this outcome, since its subject is a configuration management plan and this is the framework's only one. Its clauses land across the outcome's three activities without remainder. First, CMP Development and Authoring produces the plan that addresses roles, responsibilities, and configuration management processes and procedures, and that establishes how configuration items are identified and their configuration managed through the system development life cycle. That is what consolidating the domain's provisioning, hardening-standard, change-control, decommissioning, policy, and response-threshold determinations into one document amounts to. Second, CMP Review and Approval secures the accountable authority's approval the control requires. It is also where the plan's handling and distribution restrictions are set, discharging the clause obliging the plan be protected from unauthorized disclosure and modification. Third, CMP Periodic Review and Revision keeps it current as the determinations beneath it change. It is claimed full rather than partial because no other outcome contributes to the configuration-management-plan obligation, and the Manage pillar's Security Implementation Plan guidance expressly declines CM-9 and reserves it here.
- **Declined:** CM-9(1) is deliberately not claimed. Its subject is assigning development of the configuration management process to personnel not directly involved in system development, a separation-of-duties arrangement this outcome does not take on. Thus, the base control rather than the enhancement is the precise citation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the CMP is a governing document authored, approved, and periodically revised for the program as a whole, so it is produced wherever the estate whose provisioning, baseline, and endpoint-protection determinations it records operates, an isolated enclave included.

**Affected Components:**

- **Compute, Storage/Database:** the provisioning criteria, change-control workflows, and decommissioning requirements Asset Lifecycle contributes, together with the hardening framework Baseline Configuration Standards contributes, govern the program's server, virtual-machine, storage, and database resources, so the plan's determinations reach both categories.
- **Device/Workstation:** the compliance policy Configuration Policy Orchestration contributes and the endpoint-protection and response thresholds Endpoint Security contributes are recorded here for the managed end-user device fleet.
- **Application/API:** the service-restriction and application-control determinations the plan consolidates decide which services and executables are permitted to run, which is an application-layer configuration decision rather than a host one.

**Security Impact:** Moderate

#### DI-6.1.1: CMP Development and Authoring

**Description:** Author the Configuration Management Plan, consolidating the secure-provisioning criteria, adopted hardening frameworks, change-control workflows, decommissioning requirements, compliance and service-restriction policy, and endpoint-protection and response thresholds produced across the domain's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is where the determinations produced across Asset Lifecycle, Baseline Configuration Standards, Configuration Policy Orchestration, and Endpoint Security are captured. These include Secure-By-Default Provisioning (Secure Resource Provisioning), Configuration Frameworks (Secure Configurations), Change Approval Workflow (Asset Lifecycle Change Control), Compliance Policy Definitions (Device Compliance), and Application Control (Execution and Device Control), among others. It is authored once those determinations exist and depends on them rather than defining them from scratch.

It carries the bulk of the outcome's CM-9 (full) mapping, so the plan has to state the configuration-management roles and responsibilities and how configuration items are identified and managed across the life cycle explicitly, not merely imply them through the determinations it consolidates. Its One-Time issuance is thereafter kept current by CMP Periodic Review and Revision.

#### DI-6.1.2: CMP Review and Approval

**Description:** Route the drafted CMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-approval clause of the outcome's CM-9 (full) mapping.

The same step is where the plan's handling is fixed. An approved CMP describes the program's baselines, permitted services, and enforcement thresholds in one place and is therefore useful to an adversary. Thus, set its distribution list, storage location, and modification rights at approval, so the control's requirement that the plan be protected from unauthorized disclosure and modification is discharged by an actual restriction rather than left as an aspiration in the document's front matter.

#### DI-6.1.3: CMP Periodic Review and Revision

**Description:** Review the CMP on a defined cadence and revise it to reflect changes in provisioning mechanisms, baseline standards, endpoint protection tooling, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity supersedes the One-Time issuance produced by CMP Development and Authoring, keeping the plan current as the determinations it consolidates across Asset Lifecycle, Configuration Policy Orchestration, and Endpoint Security change over time.

## DI-7: Vulnerability and Patch Management Planning

Where Configuration Management Planning gathers the domain's configuration-management determinations, this capability does the same for its flaw-remediation ones. These include the remediation service levels, prioritization criteria, directive-compliance channel, and risk-acceptance workflow that Configuration Policy Orchestration and Endpoint Security each set while designing their own work. The Vulnerability and Patch Management Plan (VPMP) is where those determinations become one referenceable, AO-facing artifact instead of policy embedded in the activities that produced it. Two other domains also route into this plan rather than keeping one of their own. Specifically, the Application domain's Fielded Dependency Vulnerability Monitoring and the Artificial Intelligence domain's AI Dependency Vulnerability Scanning each add their dependency-patch timeframe policy here, covering populations that neither this capability nor Application's build-time gates otherwise reach. As with the CMP, no separate compliance-verification outcome is needed, since Patch Compliance Tracking and Reporting already measures live remediation status against what the plan documents.

### DI-7.1: Vulnerability and Patch Management Plan (VPMP)

**Description:** The Vulnerability and Patch Management Plan (VPMP) is the Device and Infrastructure domain's second governing plan-type deliverable, standing alongside the CMP rather than folded into it because the two are consumed by different readers on different cadences. The CMP is the standing configuration baseline an engineer builds and audits against, whereas the VPMP is the remediation clock an assessor and an operations team measure open findings against, so merging them would bury the second inside the first. It records the maximum time allowed to remediate a flaw at each severity tier, the criteria by which discovered vulnerabilities are ranked for remediation, and the workflow through which a flaw that cannot be fixed on that schedule is formally risk-accepted, giving the scanning, patching, and compliance-tracking activities one authoritative source to be measured against, such as Patching and Updates (Vulnerability and Patch Management), which applies patches within the service levels this plan records. Two other domains route their own dependency-patch timeframe policies into this same plan rather than each maintaining one, namely the Application domain's Fielded Dependency Vulnerability Monitoring, for a newly-disclosed vulnerability in an already-fielded application's own open-source dependency, and the Artificial Intelligence domain's AI Dependency Vulnerability Scanning, for a known-vulnerable ML framework or library version pinned in a training environment.

**NIST Control Mapping:**

- **RA-1 (partial):** the plan's prioritization criteria and risk-acceptance workflow are the risk-assessment slice of the policy-and-procedures requirement this control covers, and the citation remains partial because the wider RA-family policy is satisfied across other domains and the Manage pillar's governance outcomes. RA-1 has no enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity.
- **SI-1 (partial):** the plan's remediation timeframes and flaw-correction procedures are the system-and-information-integrity slice of the same policy-and-procedures requirement, split from RA-1 by subject rather than by activity. It is partial for the same reason, since the wider SI-family policy is satisfied across other domains and the Manage pillar's governance outcomes. SI-1 likewise has no enhancements in SP 800-53 Rev 5, making the base control the most specific citation available.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the VPMP is a governing document authored, approved, and periodically revised for the program as a whole, so it is produced wherever the estate it sets remediation timeframes and prioritization criteria for operates, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** omitted on the same grounds as the Vulnerability and Patch Management outcome whose determinations it records, since the non-agentable OT and legacy asset class is governed through Unpatchable/Legacy Asset Compensating Controls rather than a standard remediation schedule.

**Affected Components:**

- **Compute, Storage/Database:** the server, virtual-machine, storage, and database resources whose discovered flaws are ranked by the plan's prioritization criteria and remediated within the service levels it fixes.
- **Device/Workstation:** the managed end-user device fleet is patched against the same severity-tiered timeframes, and a device that cannot meet them takes the plan's risk-acceptance path.
- **Network Infrastructure:** network device firmware and software flaws are scheduled and tracked under the same remediation clock as the compute estate, and the compensating controls the plan's exception path relies on for unpatchable assets are largely inherited from the Network and Environment domain.
- **Application/API:** application-layer and service-level vulnerabilities, including those a security directive names, are prioritized and remediated under the plan's criteria alongside platform ones.

**Security Impact:** Moderate

#### DI-7.1.1: VPMP Development and Authoring

**Description:** Author the Vulnerability and Patch Management Plan, consolidating the remediation service levels, risk-based prioritization criteria, security-directive intake and compliance-tracking procedure, and exception and risk-acceptance workflow produced across the domain's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity captures determinations that already exist rather than making them. It draws on Patch/Vulnerability Remediation SLA Policy, Risk-Based Prioritization Criteria, IAVM/Security Directive Intake and Compliance Tracking, and Exception and Risk Acceptance Workflow (Vulnerability and Patch Management), and on the compensating-control dispositions Unpatchable/Legacy Asset Compensating Controls establishes for assets no patch can reach. It is authored once those determinations are settled and depends on them. Its One-Time issuance is thereafter kept current by VPMP Periodic Review and Revision.

#### DI-7.1.2: VPMP Review and Approval

**Description:** Route the drafted VPMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Approval matters more here than for a purely internal standard, because the remediation timeframes the plan fixes are what an assessor measures every open finding against. They are also what the risk-acceptance workflow grants exceptions from, so they must carry the accountable authority's signature rather than an engineering team's preference.

#### DI-7.1.3: VPMP Periodic Review and Revision

**Description:** Review the VPMP on a defined cadence and revise it to reflect changes in the program's threat environment, risk tolerance, scanning and patching tooling, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity supersedes the One-Time issuance produced by VPMP Development and Authoring, keeping the plan current as the determinations it consolidates change. Accumulated exceptions are a standing input to the review. A severity tier whose SLA is routinely risk-accepted rather than met is evidence the timeframe was set against an operational reality the program does not have, and the review is where that is corrected in the plan instead of absorbed case by case.

