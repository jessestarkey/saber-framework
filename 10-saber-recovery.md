# RC: Recovery

Recover returns affected systems and capabilities to a known good state after an incident, minimizing mission disruption and preserving continuity of operations. The domain covers backup automation and coverage, backup data protection, recovery readiness, and contingency planning as a connected whole. Backup automation and coverage ensures that in-scope systems, including OT and legacy assets, are backed up on a defined schedule and monitored for health and completeness. Backup data protection secures those backups through access controls, encryption, immutability, and geographic redundancy so that recovery data itself cannot be corrupted or destroyed by an adversary. Recovery readiness validates that the program can actually restore within its defined RTO and RPO objectives, exercising disaster recovery and manual fallback procedures. Contingency planning consolidates the objectives, procedures, and test results the other three areas produce into the contingency plan (CP), the domain's governing document. The domain closes the Operate loop by restoring the defended baseline that the Protect pillar originally established.

## RC-1: Backup Automation and Coverage

A backup nobody scheduled, nobody verified, and nobody noticed had stopped running is the most common cause of a recovery that does not happen, and the failure is almost never in the restore technology. This capability owns the production side of that problem across three populations that behave nothing alike: the services the program's backup platform natively understands and enrolls on its own, the services it cannot enroll and which have to be captured through their own export mechanisms or through purpose-written jobs, and the OT and legacy assets whose configuration is the thing worth saving and whose backup mechanism can itself disturb a running process. Around those three it sets the scope and frequency, binds the schedule and retention standard to every resource that qualifies, and watches the arrangement for jobs that fail and for resources nothing ever covered. What becomes of a copy once it exists is not owned here: the access control, encryption, immutability, and geographic separation of backup data belong to the sibling Backup Data Protection capability, the recovery time and recovery point objectives the frequencies below are set against belong to Recovery Readiness, and the determinations this capability produces are consolidated by Contingency Planning into the contingency plan (CP) rather than restated there.

### RC-1.1: Backup Coverage Strategy

**Description:** Coverage drawn from what the tooling makes easy is a map of the platform rather than of the mission, and it is the map most programs are working from without having decided to. Determine which systems, data classes, and items of system and security documentation require backup and at what frequency, tier them by the consequence of losing what they hold, and record the determination as the standing reference the three execution workstreams and the policy standard are all built against. Re-derive that reference on a defined cycle and whenever the estate changes, since a coverage decision is a statement about an inventory that does not hold still.

**NIST Control Mapping:**

- **CP-9 (partial):** the framework's first citation of the control, claimed partial here and by five siblings as one shared base claim divided by dimension, a convention stated on first use and referred to rather than restated below. The base control obliges backups of user-level information, system-level information, and system documentation including security-related documentation, at a defined frequency consistent with the program's recovery time and recovery point objectives, and no outcome in this capability performs that obligation alone: this one fixes what is in scope and how often, Automated Backup for Supported Services, Backup Unsupported Services, and OT/Legacy Configuration and Engineering Backup execute it across three disjoint asset populations, Backup Policy Enforcement binds the resulting parameters to resources, and Backup Compliance and Coverage Monitoring verifies that the binding held. The six are tracked jointly and none is independently sufficient, which is what distinguishes this arrangement from the per-phase IR-4 convention the Response domain uses, where each phase named in the control's own enumeration is separately demonstrable and the slices are therefore disjoint claims rather than shares of one.
- **Declined:** CP-9(3), CP-9(5), CP-9(7), and CP-9(8) are reserved for the sibling Backup Data Protection capability, which owns separate storage for critical information, transfer to an alternate storage site, dual authorization for backup deletion, and cryptographic protection of backup data; CP-9(6) is reserved separately for Recovery Readiness's Disaster Recovery Capabilities, which owns the redundant secondary system that can be activated without loss of information or disruption to operations. The criticality tiering performed here is the closest tempting fit for CP-9(3) and is deliberately not it, that enhancement addressing the storage treatment of information already backed up rather than the decision about what to back up at all. CP-9(1) is held by this capability's Backup Health and Operations Monitoring, CP-9(2) is reserved for Recovery Readiness's Backup Recovery Testing on the reasoning that outcome's guidance records, and CP-9(4) was withdrawn in SP 800-53 Rev 5 and is not available to cite. CP-1, CP-2, and the rest of the family's policy and planning controls belong to the Contingency Planning capability that owns the CP and to Recovery Readiness, on the same allocation the Response domain records for IR-1 and IR-8 and the Data domain's Cryptographic Management records for SC-1; CP-2(8) in particular is not claimed even though critical-asset identification is nominally its subject, since the Response domain's Asset Criticality and Business Impact Assessment has already declined it on the ground that the Contingency Planning capability owns the CP and the availability-driven business impact analysis behind it, and that the two determinations should be drawn from one shared asset register rather than two; the tiers used here are read from that register rather than rated a third time on a third scale.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the scoping question is asked of the whole estate before any workstream divides it.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API, OT/ICS Device:** every component class is cited at the parent level on the same basis the deployment scope is, the coverage determination being made across the whole estate before any workstream takes a share of it.
- **AI/ML System:** the trained models, checkpoints, and dataset snapshots the Artificial Intelligence domain holds are a data class with its own recovery consequence, and the Model Registry Hygiene Report that governs how long registry content is retained is not a backup of it.

**Security Impact:** Moderate, since the backup jobs and policy objects still run without it, and what is lost is the assurance that coverage follows mission consequence rather than what the tooling makes easy.

#### RC-1.1.1: Backup Scope/Coverage Requirements Definition

**Description:** Determine which systems, data classes, and items of system and security documentation require backup and at what frequency, tier each against the criticality rating the program already holds, and record the result as the coverage baseline the CP consolidates.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the scoping dimension of the outcome's CP-9 (partial) mapping. System documentation is the element the control names explicitly and the one programs most reliably omit, and the omission is only discovered when a rebuilt system has to be reconfigured from memory because the diagrams, baselines, and security documentation lived on the file share that was lost with it.

Frequency is derived from each tier's recovery point objective rather than chosen from the backup platform's default schedule menu, because a nightly job is a decision about how much work the program is willing to redo and should be made as one; where that objective is not yet fixed, this activity states the frequency it needs and Recovery Readiness confirms or revises it rather than the two settling on different numbers.

#### RC-1.1.2: Coverage Gap Analysis across Supported, Unsupported, and OT/Legacy Backup Workstreams

**Description:** Compare the coverage baseline against what each of the three execution workstreams can actually protect, and record every asset that falls between them as a named gap with an owner and a disposition of protect, accept, or retire.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The space between the three workstreams is where assets are lost, and the loss is structural rather than careless: a service the platform will not enroll and nobody wrote a job for is absent from both workstreams' own status views and looks fine from either one. This analysis is deliberately performed at the strategy level rather than inside any workstream, since no workstream can report on what it was never asked to cover.

It is distinct from the continuous reconciliation the sibling Backup Compliance and Coverage Monitoring outcome runs, which compares the inventory against resources holding a policy; this one asks the prior question of whether a mechanism capable of protecting the asset exists anywhere in the program.

#### RC-1.1.3: Backup Coverage Strategy Periodic Review and Update

**Description:** Review the coverage baseline on its defined cycle and revise it whenever a system is added or retired, a criticality tier changes, or a recovery point objective is revised, and reissue it to the workstreams and the policy standard that are built against it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The annual cadence is a floor and the change triggers are what actually keep the baseline true, since a new system reaching production without a coverage decision is the ordinary failure and it does not wait for a review date. Reissuing matters as much as revising: a coverage baseline updated in place and never announced leaves the policy standard and the three workstreams building against the version they last read.

### RC-1.2: Automated Backup for Supported Services

**Description:** Where the backup platform already understands a service, protection should be a property the resource acquires on creation rather than a ticket somebody files afterward. Deploy the platform's backup jobs across every supported service class the coverage baseline names, schedule them at the frequencies that baseline set, and configure each job's retention and capture scope so the copy it produces is the one a recovery would actually need. What this outcome owns is the jobs and their parameters; the policy object deciding which resources receive them belongs to Backup Policy Enforcement.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the execution dimension of the shared CP-9 (partial) claim for the platform-supported population, under the convention Backup Coverage Strategy states. Supported is a property of the backup product the program chose rather than a fixed class of technology, so the boundary against the sibling Backup Unsupported Services outcome moves whenever the platform adds coverage and is re-drawn at each coverage review rather than treated as settled.
- **Declined:** CP-9(8) is not claimed for the encryption these jobs write under, that enhancement belonging to Backup Data Protection's encryption outcome, and the keys involved are drawn from the Data domain's KMP through that capability's Backup Encryption Key Lifecycle Management rather than decided here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the backup platform enrolls its supported service classes wherever those services run, and the jobs and their parameters are the same in each. Cyber-Physical System (OT/ICS) is excluded because no enterprise backup platform enrolls a controller, that population being served by OT/Legacy Configuration and Engineering Backup.
- **Air-Gapped/Isolated:** included because the platform and its jobs run wholly inside an isolated enclave against its own resources, with only the alternate-site question the sibling capability owns crossing the boundary.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure, Self-Hosted Model:** the supported service classes the platform's own jobs enroll and capture, each named by the coverage baseline and scheduled at the frequency its tier sets.
- **Backup/Archive Repository:** listed because the retention and capture scope these jobs write under are properties of the store the copies land in rather than of the source resource.
- **Infrastructure-as-Code (IaC):** listed for the job definitions Automated Backup Job Deployment and Scheduling maintains rather than for anything Backup Schedule/Retention/Scope Parameter Configuration touches.

**Security Impact:** High

#### RC-1.2.1: Automated Backup Job Deployment and Scheduling

**Description:** Deploy and schedule the platform's backup jobs across every supported service class as code, so that a job is reproducible, reviewable, and recreated identically when a region, subscription, or enclave is stood up.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the core of the outcome's CP-9 (partial) mapping and is the capability's first Automate instance, resolving the discipline tag both this heading and the outcome heading previously carried. Deploying the jobs as code rather than through the console is what makes the second environment match the first, and the environment nobody remembered to configure by hand is reliably the disaster recovery region or the newly created enclave.

Job definitions are versioned alongside the policy standard they implement, so a change to a tier's frequency propagates rather than being re-entered per environment.

#### RC-1.2.2: Backup Schedule/Retention/Scope Parameter Configuration

**Description:** Set each job's frequency, retention period, and capture scope from the tier the coverage baseline assigned, and choose application-consistent capture wherever a crash-consistent copy would restore a database nobody can open.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Consistency is the parameter that decides whether a copy is usable and the one most often left at its default, since a crash-consistent snapshot of a running database restores an artifact that has to be repaired before it can be read, and the repair is discovered during the recovery rather than before it.

Retention length is where the recurring cost of this capability actually lives, which is why it is set per tier from the coverage baseline rather than uniformly, and where the program's records-management schedule imposes a longer floor, that floor is read from the Data domain's DMP rather than restated here.

Scope also means what is deliberately excluded, since capturing scratch volumes, caches, and replicas inflates every subsequent restore without adding anything recoverable.

### RC-1.3: Backup Unsupported Services

**Description:** Every estate holds services the backup platform cannot enroll: SaaS tenants, vendor appliances, niche databases, and systems whose vendor supports one export path and no agent. Cover them by enabling the service's own native backup or export capability where a usable one exists, and by building a purpose-written job where none does, landing the output in the same protected store the supported workstream writes to rather than in the service's own tenant. Give each of these a named owner and a signal the health monitoring can read, because these are the backups most likely to have quietly stopped.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the execution dimension of the shared CP-9 (partial) claim for the population no backup platform enrolls, under the convention Backup Coverage Strategy states, and it is the dimension most likely to be assumed rather than verified: a program can be fully compliant across everything its backup console displays and hold no copy at all of the ticketing system, the network appliance configurations, or the SaaS tenant that runs its engineering workflow.
- **Declined:** no IA-5(7) claim is reopened here for the credentials a custom job authenticates with, that enhancement being tracked jointly by the outcomes which detect, remove, and vault embedded authenticators; those credentials are issued and vaulted through the Identity domain's Secrets and Credentials Protection rather than embedded in the job.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** services no platform will enroll are found in every hosting model, from SaaS tenants to vendor appliances racked on site. Cyber-Physical System (OT/ICS) is excluded because the control-system population has its own workstream, whose constraint is safety rather than the absence of platform support.
- **Air-Gapped/Isolated:** included, and an isolated enclave increases this outcome's weight, since a vendor's cloud-hosted export capability is unavailable inside the boundary and the custom path is more often the only one.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Self-Hosted Third-Party Application (COTS):** the niche databases, vendor appliances, and self-hosted products whose vendor supports one export path and no agent, which is what places them in this workstream rather than the platform-supported one.
- **Backup/Archive Repository:** the protected store both the native and the custom path land their output in, rather than the service's own tenant.
- **Network Infrastructure:** cited at the bare category because appliance configuration export reaches routing, firewall, load balancer, VPN, and DNS device classes alike.
- **Application and Service Account Identity, First-Party/Custom Application Code:** Custom Backups' surfaces rather than the whole outcome's, since a service exporting through its own native capability needs neither a purpose-written job nor a vaulted job credential of the program's own.

**Security Impact:** Moderate, because its gap is limited to the services no backup platform enrolls, and losing one of them is a serious but bounded loss rather than the loss of the program's ability to recover.

#### RC-1.3.1: Native Backups

**Description:** Enable and configure each unsupported service's own backup or export capability at the frequency its tier requires, and route the output into the program's protected backup store rather than leaving it in the service's own storage.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A vendor's own retained copy held inside the vendor's own tenant shares a failure domain with the thing it protects and is not a backup against tenant deletion, account compromise, or the vendor itself, which is why the routing half of this activity matters more than the enabling half. Retention offered natively is usually shorter than the program's standard and is frequently not configurable, so the export lands where the program's own retention applies.

Where a service offers export only through an interactive administrative action, it belongs in the custom path instead, since a backup that depends on someone remembering to click is a manual procedure with a backup-shaped name.

#### RC-1.3.2: Custom Backups

**Description:** Build, schedule, and monitor a purpose-written export job for each in-scope service with no usable native capability, drawing its credentials from the vault and emitting an explicit success or failure signal the health monitoring can consume.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Custom jobs are the least durable component in this capability and fail in the way that is hardest to notice, breaking on a vendor API version change or a rotated credential and continuing to exit cleanly while writing nothing, which is why the emitted signal reports what was actually produced rather than that the job ran. Each job carries a named owner rather than inheriting the backup team's, because the person who understands what the exported object means is the one who can tell whether it is complete.

The output is validated for size and structure at write time, since a zero-byte export and a successful one are the same event to a scheduler.

### RC-1.4: OT/Legacy Configuration and Engineering Backup

**Description:** What is worth saving on a control system is rarely a filesystem: it is the controller logic, the HMI project, the engineering workstation's program files, and the firmware version each device is actually running. Capture those through vendor-supported offline and passive methods that never write to or interrogate a device carrying live process load, archive successive versions so a configuration known to have run correctly can be identified rather than merely possessed, and agree with operations in advance how and when a restoration may take place. The capture mechanism is itself a safety consideration here, which is what separates this workstream from the two beside it.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the execution dimension of the shared CP-9 (partial) claim for the control-system population, under the convention Backup Coverage Strategy states, and the information it conducts backups of is the system-level and configuration information the base control names rather than user data, which most of these devices do not hold.
- **CM-2(3) (partial):** claimed as a fourth slice of the enhancement, split by artifact class from the build-artifact slice the Application domain's Registry Hygiene Report holds, the model-artifact slice the Artificial Intelligence domain's Model Registry Hygiene Report holds, and the patch-rollback slice the Application domain's Vulnerability and Patch Management outcome's Patch Testing, Staged Rollout, and Rollback activity holds, and tracked with them: the enhancement's subject is how many prior versions survive to support rollback, which is precisely what an archive of controller logic and firmware versions exists to provide.
- **Declined:** citing CM-2(3) is not a reopening of CM-2, which the Protect pillar's Device and Infrastructure domain holds at several disjoint scopes including Secure OT/Legacy Device Baselines for this same asset class, that outcome establishing what the configuration should be while this one retains what it actually was. The asset list is read from that domain's OT/Legacy Passive Protocol-Aware Discovery rather than compiled here, and the drift signal that tells the program a captured version has diverged from the baseline is OT Baseline Configuration Drift Detection's; neither is duplicated. MA-2 is not claimed for the maintenance-window coordination, scheduling a restoration around an operational process being a safety agreement rather than the controlled maintenance that control governs.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the control-system and legacy estate this workstream serves sits on the plant floor or inside an isolated enclave. Cloud is excluded because control-system equipment is never cloud-hosted, on the basis Secure OT/Legacy Device Baselines and OT/Legacy Device Identity Controls both record.
- **Hybrid:** included because the archive these captures land in ordinarily sits outside the OT segment.

**Affected Components:**

- **Industrial Controller/SCADA, Legacy IT (Unpatchable, Non-Industrial):** the controller logic, HMI projects, and firmware versions these assets are actually running, which is what is worth saving on a population that rarely holds a filesystem worth capturing.
- **Managed Device (Laptop/Desktop):** listed alongside Industrial Controller/SCADA because the engineering workstation the exports are taken from is a general-purpose managed machine as well as part of the control-system estate.
- **Backup/Archive Repository, OT/ICS Zone-Conduit Segmentation (IEC 62443):** belong to the capture and archival activities, which move a captured version across the segment boundary into the enterprise archive, and not to OT Backup Restoration Coordination with Plant Operations, whose scope is the controller and the physical process it drives.

**Security Impact:** Moderate, since its gap is limited to the control-system population, where the manual fallback and the vendor's own restoration media partially compensate for lost controller logic and configuration.

#### RC-1.4.1: Engineering Workstation/PLC Configuration Backup

**Description:** Export controller logic, HMI projects, and engineering workstation project files through the vendor's supported offline or passive method, never through an agent or poller that writes to or queries a device carrying live process load.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** An active upload or poll against a controller is how a program discovers which of its PLCs stops responding under unexpected traffic, and discovering it during a backup is no better than discovering it during a scan, so the capture is taken from the engineering workstation's own copy or performed within an agreed window rather than opportunistically.

The workstation matters as much as the controller it programs, because the source project that compiled the running logic frequently exists in exactly one place, and a controller's uploaded binary is not equivalent to it: the symbols, comments, and structure an engineer needs to make a change are lost in the compiled form.

The cadence is event-driven on configuration or firmware change rather than calendar-based, since these configurations are stable for long periods and every change to one is significant.

#### RC-1.4.2: OT Asset Firmware and Configuration Version Archival

**Description:** Retain a defined number of prior firmware and configuration versions per asset, each recorded with the date and the change that produced it, so a restoration can target a version known to have run correctly rather than the most recent one captured.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(3) (partial) mapping. The most recent capture is the wrong default precisely when it is needed, since the change that broke the process is the change that was captured, and an archive holding one version is a copy rather than a rollback capability.

How many versions are kept is set from how far back a fault might plausibly have been introduced rather than from what storage happens to allow, which for a slowly changing controller estate is a small number of versions spanning a long period.

Each version records what changed and who made it, because a list of dated binaries with no narrative forces an engineer to diff compiled logic under time pressure to find the one that was good.

#### RC-1.4.3: OT Backup Restoration Coordination with Plant Operations

**Description:** Agree with operations, in advance and in writing, which restorations may be performed only inside a scheduled maintenance window, who may authorize one outside a window, and what state the process must be placed in before a restoration begins.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Reloading a controller mid-process can do more damage than the fault being repaired, so the authority to permit it belongs with the people accountable for the physical process rather than with the team holding the archive, which is the same allocation the Response domain's Human-in-the-Loop Containment makes for containment actions and the Identity domain's Credential Rotation via Maintenance Windows makes for credential changes.

The agreement is written once and revisited when the process, the equipment, or the operating schedule changes, and it names the emergency path explicitly, because an agreement that only describes the planned case leaves the unplanned one to be negotiated during an outage.

This activity is the reason the outcome's control-system deployment carries an operations dependency the other two execution workstreams do not have.

### RC-1.5: Backup Policy Enforcement

**Description:** Enrollment performed by hand is enrollment that stops during the first busy week, and the resource created that week is the one nobody discovers was unprotected until a restore is attempted. Express the coverage baseline as a small set of backup policy objects, each carrying a defined schedule, retention period, and capture scope for one criticality tier, and bind them to in-scope resources automatically from the resource's own tags and placement so that protection attaches at creation rather than after review. A resource that qualifies for a tier and holds no policy is a defect the binding mechanism reports rather than a state that persists quietly. The tags those rules read are the ownership and classification taxonomy the Protect pillar's Device and Infrastructure domain maintains through Resource Tagging and Ownership Strategy rather than a second tagging scheme introduced here, so an untagged resource is a gap in that outcome's taxonomy before it is a gap in this one's coverage.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the enforcement dimension of the shared CP-9 (partial) claim, under the convention Backup Coverage Strategy states, and its boundary against Automated Backup for Supported Services is deliberate and narrow: that outcome stands up and parameterizes the jobs, while this one owns the policy object those parameters are expressed in and the mechanism that decides, without a human, which resources receive it.
- **Declined:** CM-6(1) is not claimed: the automated management, application, and verification of configuration settings is held at several scopes by the Protect pillar's Device and Infrastructure domain for security configuration baselines, and a backup schedule is a data-protection parameter attached to a resource rather than a security setting on it. SI-12 is not claimed either, the retention and disposition schedule these policies must not undercut being the Data domain's DMP, alongside the build-artifact and model-artifact slices the Application and Artificial Intelligence domains hold.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a policy object and the rules that bind it are the same mechanism wherever the program's enrollable estate runs. Cyber-Physical System (OT/ICS) is excluded because a controller presents no policy object to bind, its schedule being agreed within the OT workstream rather than assigned to it.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure:** the enrollable resource classes a tier's policy attaches to at creation and is re-evaluated against continuously.
- **Backup/Archive Repository:** the store whose retention the bound policy governs, retention period being a property of the policy object rather than of the resource it protects.
- **Cloud Account/Subscription/Tenant Boundary:** listed because the binding rules read subscription and placement as well as tags.
- **Infrastructure-as-Code (IaC):** listed because the policy objects and their binding rules are versioned as code alongside the job definitions the sibling outcome deploys.

**Security Impact:** Moderate, because resources can still be enrolled by hand and coverage monitoring reports any resource left unprotected, so what is lost is protection attaching automatically when a resource is created.

#### RC-1.5.1: Automated Backup Policy Assignment/Binding to In-Scope Resources

**Description:** Bind the tier-appropriate backup policy to every in-scope resource automatically from its tags, subscription, and placement, and report as an exception any resource that matches no rule rather than leaving it silently unbound.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the core of the outcome's CP-9 (partial) mapping and resolves the discipline tag its heading previously carried, the binding replacing a manual enrollment step that scales with the estate and is skipped exactly when the estate is growing fastest. Binding by rule rather than by explicit resource list is what makes the mechanism survive growth, and the unmatched-resource report is the part that makes it trustworthy, since a rule set that silently covers ninety percent looks identical from the console to one that covers everything.

Assignment is enforced continuously rather than at creation only, because a resource whose tags change after provisioning changes tier without anything else happening.

#### RC-1.5.2: Backup Policy Definition and Scope/Retention Standards

**Description:** Define the program's backup policy tiers, stating for each the schedule, retention period, and capture scope it guarantees, and record the standard in the CP as the reference the binding mechanism and the compliance monitoring both evaluate against.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Keep the tier count small enough that an engineer can hold the distinctions in mind, since three policies people can tell apart produce better placement than eleven that require a lookup, and a proliferation of near-identical tiers is usually a sign that exceptions are being granted as new policies.

The standard states what each tier guarantees rather than what a platform happens to offer, so that a service which cannot meet its tier surfaces as a gap for the coverage strategy to disposition instead of quietly redefining the tier downward.

### RC-1.6: Backup Health and Operations Monitoring

**Description:** Two jobs, one failing every night and one that never ran at all, look exactly the same at the moment of recovery, and both are ordinary outcomes when nothing watches. Monitor every backup across the three workstreams for completion, duration, and failure, alert a named owner when one fails or stops reporting, verify that the copies produced are readable and uncorrupted, and surface the resulting posture where the program can see it in one place. Success reported by a backup platform is a claim about the job rather than about the copy, which is why verification is a separate activity from monitoring rather than a property of it.

**NIST Control Mapping:**

- **CP-9(1) (full):** claimed for testing backup information to verify media reliability and information integrity, carried by Backup Integrity/Restorability Verification with the monitoring and alerting activities supplying the detection and notification path around it; the claim is full rather than partial because nothing else in the framework tests a backup copy's soundness, and this outcome does so across all three workstreams.
- **CA-7 (partial):** claimed for the ongoing monitoring of the program's backup and recovery measures and the security status reporting the dashboard delivers, a further subject slice alongside the identity and account-management slice AMP Compliance Verification holds, the application vulnerability slice Unified Vulnerability Dashboard holds, and the fielded-model slice Model Drift Detection and Alerting holds; the program's continuous monitoring strategy and its assessment cadence remain the Manage pillar's Continuous Monitoring Program, on the allocation the Detection domain's Platform-Native Threat Detection records.
- **Declined:** CP-9(2) is deliberately not claimed and is reserved for Recovery Readiness's Backup Recovery Testing: that enhancement places a sampled restoration of selected system functions inside contingency plan testing, and a checksum proving a copy is readable establishes nothing about whether the system it came from can be brought back, so citing it here would put a test in the mapping that this outcome does not run.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because every workstream's output is watched on the same terms, including the OT captures, which report through the engineering path rather than a backup platform console and therefore have to be fed in deliberately, an exception recorded under the health monitoring activity.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure, Industrial Controller/SCADA:** the protected resource classes whose jobs and captures are watched for completion, duration, and failure across all three workstreams.
- **Backup/Archive Repository:** Backup Integrity/Restorability Verification and Backup/DR Posture Dashboard act on the stored copies and the telemetry drawn from them rather than on each protected resource class.
- **First-Party/Custom Application Code:** listed for the success and failure signal the unsupported workstream's purpose-written jobs emit into the health monitoring rather than for any application this outcome configures.

**Security Impact:** Moderate, since periodic recovery testing would eventually expose a failing or silent job, but without this outcome the program may be holding unusable copies for a long time before that test happens.

#### RC-1.6.1: Backup Health Monitoring

**Description:** Collect job outcome, duration, and age of last successful run for every backup across the three workstreams, and treat a job that has stopped reporting as a failure rather than as an absence of news.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The missing signal is the case naive monitoring never catches, because a console that lists failures and shows none is indistinguishable from one whose collector stopped, and age of last successful run is the single field that makes both states visible.

OT captures are the exception this outcome's deployment scope depends on: their signal is a record of the last successful export written by the engineering path rather than a job status the backup platform emits, so it is ingested deliberately, and a program that omits it is monitoring two of its three workstreams.

Duration is worth collecting alongside outcome, since a job whose runtime has doubled is usually the first observable sign that it will soon stop completing inside its window.

#### RC-1.6.2: Alert Configuration

**Description:** Route each failure and stale-backup condition to the owner recorded for the affected resource, with a severity taken from its criticality tier and a defined interval after which an unacknowledged alert escalates.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Alerting uniformly across tiers is how a program teaches its engineers to ignore backup alerts, and the usual working shape is an immediate page for the top tier against a daily digest for everything below it. The owner is resolved through the ownership taxonomy rather than a shared distribution list, since a notice delivered to everyone is acted on by no one.

Escalation needs a stated interval and a named recipient, because the failure worth escalating is the one nobody has looked at, and that is precisely the one no further notification of the same kind will fix.

#### RC-1.6.3: Backup Integrity/Restorability Verification

**Description:** Run the backup platform's own integrity, checksum, and catalog verification against stored copies on a defined cycle, and treat a copy that fails as an open finding against the resource it was meant to protect rather than as a job to rerun and forget.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(1) (full) mapping and resolves the discipline tag its heading previously carried, the verification being a tool-driven pass across the whole copy population that no manual review could ever cover. Silent corruption is the failure this exists to catch, and it is invisible to job monitoring by construction, since the job that wrote a corrupt copy completed successfully.

What is established here is that the copy is readable, catalogued, and internally consistent, which is a narrower claim than restorability in the operational sense: whether the system can actually be brought back from it is proven by Recovery Readiness's Backup Recovery Testing under CP-9(2), and the two are kept separate because this one runs continuously against everything while that one runs occasionally against a sample.

A monthly cycle suits a population verified continuously in part by platforms that check each copy as it is written, and where the platform does that, the cycle covers the older copies it does not revisit.

#### RC-1.6.4: Backup/DR Posture Dashboard

**Description:** Present job success rate, age of the last good copy against each tier's recovery point objective, and outstanding coverage gaps in one view keyed to criticality tier, and scope access to the audiences that act on it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping and resolves the discipline tag its heading previously carried. The view reports rather than determines: the recovery time and recovery point objectives it measures against are Recovery Readiness's, the results proving whether they are achievable come from that capability's testing, and the coverage-gap figures come from the sibling Backup Compliance and Coverage Monitoring, so a number that moves here traces to an owner elsewhere.

Keying the whole view to criticality tier is what makes it readable, since an aggregate success rate of ninety-eight percent conceals whether the two percent is a lab environment or the mission system.

Access is scoped rather than open, on the reasoning the Application domain's Dashboard Access and Stakeholder Reporting recorded, a current and accurate map of what the program cannot recover being at least as useful to an adversary as to the program. It is Level 2 because the mandatory floor is that failures are detected and acted on, which the monitoring and alerting activities satisfy without any view at all.

### RC-1.7: Backup Compliance and Coverage Monitoring

**Description:** Protection decays gradually, one untagged resource and one locally shortened retention setting at a time, and none of those changes announces itself. Compare what is actually protected against what the coverage baseline and the policy standard require, report every resource that qualifies for a tier and holds no policy or holds one weaker than its tier demands, and drive each finding to protection, to a documented exception, or to retirement of the resource. What is measured here is conformance to the program's own standard rather than the health of any individual job. Findings feed Backup Coverage Strategy's gap analysis, and a resource that genuinely cannot be protected leaves an accepted risk recorded through the Manage pillar's risk capabilities rather than a finding carried open indefinitely.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the verification dimension of the shared CP-9 (partial) claim, the last of the six under the convention Backup Coverage Strategy states, and it is what turns the other five from an intention into a demonstrable state. Its boundary against Backup Health and Operations Monitoring is the question each asks: that outcome asks whether the jobs that exist are running and producing sound copies, and this one asks whether the right things have jobs at all and are retained for as long as the standard says.
- **Declined:** CM-8 and CM-8(3) are not reopened, the inventory this reconciliation runs against being maintained by the Protect pillar's Device and Infrastructure domain through Asset Inventory and Discovery and its OT/Legacy Passive Protocol-Aware Discovery sibling, and an unprotected resource is not an unauthorized component; an asset no inventory holds is invisible here and is that domain's discovery problem rather than this outcome's. CA-7 is not claimed either, the status reporting slice for this domain being held by the sibling monitoring outcome, which reports this outcome's findings alongside its own.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because conformance is asked of everything the coverage baseline named, including populations whose evidence arrives from the engineering path rather than from a backup console.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Application/API:** cited at the parent-category level, the reconciliation running against the whole of each rather than against the narrower resource classes any single workstream reaches.
- **AI/ML System, OT/ICS Device:** the model-artifact and control-system classes are held to the same standard as the rest, their evidence arriving from the engineering path rather than from a backup console.

**Security Impact:** Low, because policy enforcement already reports resources that qualify for a tier and hold no policy, which leaves this outcome checking the narrower gap of weakened retention and drift from the standard.

#### RC-1.7.1: Backup Policy/Retention Compliance Monitoring

**Description:** Evaluate each protected resource's bound policy against the schedule, retention period, and capture scope its tier requires, and report every divergence identified by the tier it failed rather than as one undifferentiated list.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Divergence almost always arrives as a local override made for a defensible reason and never reverted, usually to shorten retention during a storage squeeze or to suspend a job during a migration, so the report names the override's author and date and gives the exception process something concrete to act on. Retention shortened below the disposition schedule the Data domain's DMP sets is a records-management finding as much as a recovery one and is routed to both.

Reporting by failed tier rather than by count keeps the output actionable, since a hundred divergences in a development tier and one in the mission tier are not the same finding and should not appear as a number that averages them.

#### RC-1.7.2: Backup Coverage Gap Identification and Remediation

**Description:** Reconcile the asset inventory against the set of resources holding a backup policy, open an owned item for every qualifying resource with none, and close it by binding a policy, recording an approved exception, or retiring the resource.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Three dispositions and no fourth is the whole discipline of this activity, because the state it exists to prevent is an item that stays open across reconciliation cycles while everyone assumes somebody else owns it. The reconciliation inherits the inventory's blind spots and cannot exceed them, which is why an unmanaged asset is escalated to the owning discovery outcome rather than absorbed as a backup finding nobody can close.

A monthly cadence matches the rate at which resources are created in an active environment and is short enough that a gap is found before its first restore is needed, which is the only deadline that matters.

## RC-2: Backup Data Protection

An adversary who reaches the backup platform does not have to defeat the recovery plan, only to delete what it depends on, and ransomware operators arrived at that conclusion well before most programs did. This capability governs each copy the sibling Backup Automation and Coverage capability produces, from the moment it exists until it ages out: who may administer the backup platform and what a single compromised administrator can destroy, whether a copy obtained by whoever holds the storage account or the media is readable, whether a retention lock stands between an operator and an irreversible deletion, and whether every copy of a critical system sits in the same facility as the system itself. The key material these copies are written under is drawn from the Data domain's key management plan (KMP) rather than established here, the recovery time and recovery point objectives that set the transfer timing belong to Recovery Readiness, and the arrangements settled here are consolidated by Contingency Planning into the contingency plan (CP).

### RC-2.1: Backup Access and Operations Security

**Description:** The administrative path into a backup platform can destroy every copy the program keeps in a single session, which makes that console a more valuable target than most of the systems it protects. Restrict backup administration to a small set of named roles held separately from the administrators of the systems being backed up, and require a second authorization before any operation that destroys a copy or shortens the retention protecting one. Treat the platform as production infrastructure in its own right rather than as an operations tool that inherits whatever rights the platform team already carries.

**NIST Control Mapping:**

- **AC-6(1) (partial):** a third disjoint subject slice of an enhancement the framework already holds twice, the Device and Infrastructure domain's Security Team Visibility holding it for the security organization's authorized access to asset inventory, discovery, and tagging information and the Data domain's Secrets Vault Access Controls holding it for the vault's security functions and the key management information it stores; this slice covers authorization of the backup platform's administrative functions and of the backup catalog, which enumerates every system the program judged worth recovering and is security-relevant information on its own terms, and the three are tracked together.
- **CP-9(7) (full):** the framework's only citation of that enhancement, Destructive Backup Operation Protection being exactly the dual authorization for the deletion or destruction of backup information the enhancement describes. It is also this capability's first and governing statement of where CP-9d is carried, the protection of the confidentiality, integrity, and availability of backup information being the element of the base the sibling Backup Automation and Coverage capability's six-way claim deliberately does not reach: that claim divides the obligation to back up defined information at a defined frequency, and none of its six outcomes protects a copy after it has been written. The allocation is stated here on first use and referred to below rather than restated: confidentiality and integrity are carried at enhancement level by Backup Data Encryption's CP-9(8), availability by Backup Immutability and Redundancy's CP-9 (partial) and its two placement enhancements, and the deliberate-destruction path by this outcome's CP-9(7).
- **Declined:** AC-3(7) is not reopened, the program's role model belonging to the Identity domain's Privileged Access Control and Non-Privileged Access Control, and what happens here is that backup platform roles are bound to that model rather than a third one being built. IA-2(1) and IA-2(2) are not remapped here either for the multi-factor requirement Destructive Backup Operation Protection places on the same operations, that authenticator-strength policy being held by the Identity domain's User Authentication Controls, the deferral Just in Time Access and Emergency Access both record for step-up authentication.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a backup platform presents an administrative plane and a catalog worth defending wherever the program operates, an isolated enclave included, where the same small set of named roles administers the copies from inside the boundary.
- **Cyber-Physical System (OT/ICS):** omitted. A controller presents no backup administration plane; the OT captures are governed here as content of the enterprise archive they land in, which OT/Legacy Configuration and Engineering Backup records as sitting outside the OT segment.

**Affected Components:**

- **Backup/Archive Repository:** the platform whose administrative roles, job configuration, retention settings, and catalog are what both activities act on.
- **Privileged Access Management:** the destructive roles are elevated into and approved through the program's privileged access machinery rather than held as standing membership on the platform itself.
- **Virtual Machine/Server, Self-Hosted Third-Party Application (COTS):** a self-operated backup product is a program-managed server and a COTS application in its own right, which is where the installation-time local administrative account Access Control Configuration hunts for lives.

**Security Impact:** High, because the backup console can restore or export a complete copy of the program's most sensitive data, a path that immutability does not close and encryption only partly does, which makes its separation as consequential as the secrets vault's access policy.

#### RC-2.1.1: Access Control Configuration

**Description:** Define the backup platform's administrative roles at the least privilege each duty needs, keep the role that manages jobs separate from the role that can delete copies or shorten retention, and bind every one of them to identities the Identity domain issues rather than to accounts local to the platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6(1) (partial) mapping. The separation that does the work is between the backup administrator and the administrator of the system being backed up, because an adversary holding both has no obstacle left: the account that encrypts the production database is then also the account that removes the copy of it.

Backup platforms are unusually prone to a local administrative account created during installation and never retired, and an account that survives the identity platform's own outage is exactly the one an adversary prefers, so enumerating and removing those is part of this activity rather than an afterthought to it.

Elevation into the destructive roles runs through the Identity domain's Just in Time Access rather than through standing membership, which is the relationship the heading annotation records.

#### RC-2.1.2: Destructive Backup Operation Protection

**Description:** Require a second named authorizer and a re-assertion of multi-factor authentication before any operation that deletes a backup copy, shortens a retention period, disables a job, or removes an immutability lock, and record every such request with both identities whether or not it was approved.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(7) (full) mapping, and the dual-authorization and step-up mechanisms its heading previously carried as a parenthetical now sit in the Description. The set of protected operations is worth enumerating rather than left to the platform's default, since the action that empties a program's recovery position is rarely a deletion: it is a retention period edited down to a day, after which the copies remove themselves and nothing destructive ever appears in a log.

The second authorizer has to be someone who could refuse, which means an approver from outside the backup team wherever the platform allows one, and a denied request is recorded as carefully as an approved one because a rejected deletion is a detection signal.

Where the platform offers no native dual authorization, the compensating arrangement is that the destructive permission is not held standing at all and is elevated into under the Identity domain's Just in Time Access with an approver in the path.

### RC-2.2: Backup Data Encryption

**Description:** A backup is a complete and portable copy of a system's data with none of that system's access controls attached to it, sitting on storage that is usually far less defended than its source. Encrypt every copy in transit to the backup store and at rest within it under the algorithms and key strengths the Data domain's approved cryptographic baseline permits, and hold the keys under program control so that a copy separated from the program's key infrastructure yields nothing. What this outcome owns is the encryption of the backup copy and the lifecycle of the keys specific to it; the standards, key infrastructure, and escrow arrangements it applies are the Data domain's.

**NIST Control Mapping:**

- **CP-9(8) (full):** the framework's only citation of that enhancement, whose subject, implementing cryptographic mechanisms to prevent the unauthorized disclosure and modification of backup information, is precisely this outcome's; it carries the confidentiality and integrity elements of the capability-wide CP-9d allocation Backup Access and Operations Security states.
- **Declined:** SC-28 and SC-28(1) are deliberately not reopened, the Data domain's Default Data at Rest Encryption being the framework's single holder of the SC-28 base for the storage tier and the holder of one of four tracked SC-28(1) slices; what happens here is that the backup store is brought under those existing standards rather than a second at-rest encryption regime being defined for it. SC-12 is likewise not reopened by the key lifecycle activity, that control being divided among the Data domain's Encryption Key Ownership and Control, Key Management Policies and Infrastructure, and Key Lifecycle Automation and consolidating into the KMP, whose own guidance names this capability as a consumer of the key material it governs rather than as a further claimant; this is the pattern the sibling capability's Custom Backups activity used for its vaulted credentials.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every copy is written under the Data domain's approved cryptographic baseline wherever it is produced and stored, an isolated enclave's copies included.
- **Cyber-Physical System (OT/ICS):** omitted. Fielded controllers expose no encryption capability to configure and hold no key material the program provisions, the exclusion the Data domain records across its cryptographic outcomes, and the OT captures are encrypted as content of the enterprise archive rather than on the device.

**Affected Components:**

- **Backup/Archive Repository:** the store whose in-transit and at-rest encryption Encryption Configuration sets, and against whose stored copies the property is verified.
- **Cryptographic Hardware/HSM:** Backup Encryption Key Lifecycle Management's surface, the keys protecting backup data being registered, rotated, and escrowed through the program's key management service.
- **First-Party/Custom Application Code:** Encryption Configuration's surface, listed for the purpose-written export jobs whose output is the one most often written in the clear.
- **Self-Hosted Model:** trained models and checkpoints the program holds itself are among the copies this outcome protects, the population Backup Coverage Strategy brought into scope, while the dataset snapshots alongside them are covered as object storage under the sibling capability's jobs.

**Security Impact:** High

#### RC-2.2.1: Encryption Configuration

**Description:** Enable encryption in transit to the backup store and at rest within it for every job across the three backup workstreams, selecting the algorithms and key strengths the Data domain's approved cryptographic baseline permits rather than accepting the backup platform's defaults.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the disclosure-prevention half of the outcome's CP-9(8) (full) mapping. Encryption performed by the backup platform under a key the platform manages for itself defends against a stolen disk and against very little else, which is why the customer-managed-key decision the Data domain's Encryption Key Ownership and Control already made is applied here rather than taken again.

The unsupported workstream is where this is most often missed, since a native export or a purpose-written job frequently writes its output in the clear and relies on the destination store, leaving a copy staged on a jump host or a working share that was never covered at all.

Verify the property against the stored copy rather than against the job definition, because a platform reporting encryption enabled may still hold older copies written before it was.

#### RC-2.2.2: Backup Encryption Key Lifecycle Management

**Description:** Register the keys protecting backup data in the program's key management service, set their rotation cadence against the longest retention period any copy under them carries, and record the escrow and recovery arrangement for each in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the key-material half of the outcome's CP-9(8) (full) mapping and opens no SC-12 claim of its own, drawing generation, rotation, distribution, and destruction from the Data domain's Key Lifecycle Automation and its escrow arrangements from that outcome's Key Escrow and Recovery Procedures, which names this activity by name as a consumer rather than a parallel escrow.

What is specific to backups is the distance between a key's rotation cadence and the retention of the data it protects: a copy kept for seven years has to stay decryptable across every rotation of its key for those seven years, which makes key destruction the single operation most capable of quietly voiding a program's whole recovery position.

The recovery direction deserves a test of its own, since a program whose key material is reachable only from the system it is trying to restore holds an encrypted archive rather than a backup, and that is sharpest in an air-gapped enclave where the key service and the backup store commonly sit inside the same boundary as everything they protect.

### RC-2.3: Backup Immutability and Redundancy

**Description:** Two properties decide whether a copy survives the event it exists for: that nothing, including a fully privileged account, can delete or alter it before its retention expires, and that it does not share a failure domain with the system it protects. Configure write-once retention on the backup store for the period each criticality tier requires, and keep a copy of each critical system in a facility or region that no single event can take out alongside the primary, transferring it within a window the recovery point objective can tolerate. Encryption without immutability still leaves an adversary the option of destroying what they cannot read.

**NIST Control Mapping:**

- **CP-9 (partial):** claimed for the availability element of CP-9d, a disjoint slice of the base rather than a seventh share of the six-way claim the sibling Backup Automation and Coverage capability tracks jointly: those six divide the obligation to back up defined information at a defined frequency, none of them reaches the requirement that the copy still exist when it is called for, and no enhancement in the CP-9 family describes a write-once retention lock. The wider allocation is the one Backup Access and Operations Security states for this capability.
- **CP-9(3) (full):** the storage of backup copies in a facility not collocated with the operational system, which is the placement dimension of Geographic Redundancy.
- **CP-9(5) (full):** the transfer of backup information to that alternate location within a period and at a rate consistent with the recovery time and recovery point objectives, the transit dimension of the same activity and disjoint from the placement CP-9(3) covers.
- **Declined:** CP-9(7) is deliberately not claimed a second time by Immutability Configuration despite the surface parallel: that enhancement requires two authorized individuals to approve a deletion, while immutability retires the approval question by making the operation impossible, and citing dual authorization for a mechanism that authorizes nobody would misdescribe what an assessor would find, the same reasoning the Data domain's Secrets Vault Protection and Monitoring applied when it declined to force a plausible-sounding identifier onto its own Secrets Vault Deletion Protection activity. CP-6 is not claimed by either placement enhancement: establishing the alternate storage site, its agreements, and its accessibility belongs to Recovery Readiness's Alternate Site and Telecommunications Readiness, and what is claimed here is the disposition of backup copies with respect to a site that outcome establishes. CP-9(6) is deliberately not claimed anywhere in this capability, notwithstanding the sibling capability's guidance reserving it here: its subject is a redundant secondary system, not collocated with the primary, that can be activated without loss of information or disruption to operations, which is a live standby capable of resuming the mission rather than a second copy of stored data, and it belongs with Recovery Readiness's Disaster Recovery Capabilities. Claiming it against the geographic placement of copies would put a failover capability into the mapping that no activity in this capability builds.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the retention lock and the second, separately located copy are both properties the storage these environments provide can be configured to hold.
- **Air-Gapped/Isolated:** retained, and the environment where this outcome is hardest, separation there being a second isolated facility or a rotation of offline media rather than a replication target reached over a network, an exception the redundancy activity records.
- **Cyber-Physical System (OT/ICS):** omitted. A controller offers no retention lock and takes part in no replication, its captures being locked and replicated as content of the enterprise archive instead.

**Affected Components:**

- **Backup/Archive Repository:** the store the write-once retention policy is set on and the copies replicate from, the surface both activities act against.
- **Removable Media:** Geographic Redundancy's rather than Immutability Configuration's, covering the offline rotation an air-gapped enclave substitutes for replication.
- **Private Connectivity/Dedicated Circuit:** also Geographic Redundancy's, being the path a replicated copy travels between facilities.
- **Cloud Account/Subscription/Tenant Boundary:** a secondary sharing one tenant and one set of administrative credentials with the primary fails the separation test whatever its physical distance.

**Security Impact:** High

#### RC-2.3.1: Immutability Configuration

**Description:** Lock stored copies under a write-once, read-many retention policy for the period each criticality tier requires, choosing the platform's compliance-mode lock over a governance-mode lock the account that set it can also release, confirm that no administrative role retains a path to shorten or remove it, and record the retention-lock period per tier in the CP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9 (partial) mapping. The governance-versus-compliance distinction is the whole substance of the configuration rather than a vendor detail, on the reasoning the Detection domain's Audit Log Integrity Protection records for the audit repository: a lock a sufficiently privileged account can shorten is a policy, and the account that matters is the one the adversary already holds.

The cost of immutability arrives later rather than at configuration time, since a locked copy cannot be removed to reclaim storage, to satisfy a records-disposition request, or to undo a mistaken write, which makes the lock period a decision to take with the Data domain's DMP open rather than set to the longest value the platform offers.

Prove the property by attempting a deletion with a privileged account against a test scope rather than by reading the configuration back, because the setting and the effective permission disagree more often than anyone expects.

#### RC-2.3.2: Geographic Redundancy

**Description:** Replicate a copy of each critical system's backup to a facility or region far enough from the primary that no single fire, flood, power event, or regional platform outage reaches both, set the transfer window so the secondary copy is never staler than the recovery point objective its tier was assigned, and record the placement and transfer-window arrangements in the CP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(3) (full) and CP-9(5) (full) mappings, placement satisfying the first and transfer timing the second. Separation is a question about shared failure domains rather than about distance, and a second availability zone inside one region, a second rack in one building, and a second subscription under one tenant and one set of administrative credentials each fail it for a different reason; the credential case is the one that catches programs whose physical separation is genuinely adequate.

Egress and secondary-storage charges are where this activity's recurring cost sits, and a program that meets them unprepared usually responds by quietly narrowing what replicates, so the scope stays fixed against the coverage baseline's tiers rather than against the bill.

Applicability is narrowest in an air-gapped enclave, where the secondary copy travels as offline media under the Data domain's Media Protection Policy and Procedures on a rotation schedule and the achievable recovery point is bounded by that rotation rather than by a transfer rate, which is the exception the outcome's Deployment Type records.

## RC-3: Recovery Readiness

A copy is not a recovery, and the distance between the two is measured in hours the mission does not have. This capability fixes the recovery time and recovery point objectives that every backup frequency, retention period, and replication window in the two capabilities before it was sized against, then spends the rest of its effort establishing that those figures are achievable rather than aspirational: restoring from real copies on a defined cycle, failing systems and sites over in a full-scale exercise, standing up the alternate site and the telecommunications a recovery would actually run from, and keeping current the manual procedures for the disruptions no failover answers. The mission consequence the objectives are derived from comes from the Manage pillar's Business Impact Analysis (BIA), and the criticality tiers used throughout are the ones the coverage baseline already assigned rather than a third rating on a third scale. What is not owned here is the plan document: the objectives, procedures, exercise results, and site arrangements this capability produces are consolidated by the sibling Contingency Planning capability into the contingency plan (CP), which holds the CP-1 and CP-2 obligations no outcome below claims.

### RC-3.1: Recovery Objective Definition (RTO/RPO)

**Description:** Every backup frequency and replication window the program has already set encodes an assumption about how much downtime and how much redone work the mission can absorb, and in most programs that assumption has never been written down anywhere it can be argued with. Set a recovery time objective and a recovery point objective for each system and data criticality tier, derived from mission consequence rather than from what the current tooling happens to deliver, and publish them as the figures the backup, replication, and failover designs are all measured against. Hold each figure against what recovery testing actually achieved, so that what the program publishes describes its capability rather than its preference.

**NIST Control Mapping:**

- **CP-2(3) (full):** the enhancement's subject is the resumption of essential mission and business functions within a defined time period of contingency plan activation, which is the recovery time objective stated in the catalog's own words; it is claimed here rather than by the Contingency Planning capability because the enhancement's substance is the time period itself, which is determined here, while the plan section recording it belongs there.
- **CP-9 (partial):** Rev 5 offers no counterpart enhancement whose subject is the recovery point objective: that value appears only as a parameter inside CP-9a through CP-9c, CP-6(2), CP-9(5), and CP-10(4), each held by an outcome that consumes it rather than sets it. The base is therefore claimed as a further disjoint slice, alongside the six-way execution claim the sibling Backup Automation and Coverage capability's Backup Coverage Strategy states and the availability slice Backup Data Protection's Backup Immutability and Redundancy holds: those seven divide the obligation to back up defined information at a frequency consistent with the recovery time and recovery point objectives, and none of them establishes the objective that frequency is meant to be consistent with. The base is the maximum available specificity for that half rather than a failure to look for an enhancement.
- **Declined:** CP-2(8) is deliberately not claimed even though tiering by criticality is nominally its subject, the Response domain's Asset Criticality and Business Impact Assessment having already declined it on the ground that one shared asset register should serve both determinations and having reserved it for the capability that owns the CP; the tiers used here are read from that register rather than rated again.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** an objective is owed to every tier the coverage baseline named, wherever the systems and data in that tier happen to run.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API:** the surfaces the tiered systems and data occupy, each of which carries a published recovery time and recovery point figure the backup, replication, and failover designs are measured against.
- **AI/ML System, OT/ICS Device:** named explicitly because they are the two populations most often left without an objective, the trained models a program would otherwise have to retrain and the control systems whose tolerable downtime is a safety question rather than a service-level one.

**Security Impact:** Moderate, because backups and failover still exist without published objectives, and what is lost is a defensible measure of whether they are fast and current enough for the mission.

#### RC-3.1.1: RTO/RPO Determination per System/Data Criticality Tier

**Description:** Derive a recovery time objective and a recovery point objective for each criticality tier from the mission consequence the Manage pillar's BIA established, and record both figures per tier in the CP as the reference the backup frequencies, replication windows, and failover designs are all built against.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-2(3) (full) and CP-9 (partial) mappings. Objectives are set per tier rather than per system, both because a per-system figure is unmaintainable across an estate that changes weekly and because the tier is the unit the backup policy standard and the failover design already work in.

Deriving the figures from consequence rather than from current capability is the discipline that makes them useful, since an objective read off what the platform delivers today is a description of the status quo that no engineering decision can ever fail.

Where the enterprise BIA has not yet reached a mission process, state the objective this activity needs together with the assumption behind it and let the BIA confirm or revise it on arrival, so the program carries one figure under review instead of two that disagree.

A requested objective of zero on either axis is a request for a continuously replicated standby and is priced as one, because an RTO approaching zero is satisfied by architecture rather than by backups.

#### RC-3.1.2: RTO/RPO Validation against Actual Recovery Test Results

**Description:** Compare each tier's published objective against the elapsed time and data loss the restoration tests and disaster recovery exercises actually produced, and close the difference either with a funded engineering change or with a revised objective, recording which was chosen and who approved it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the verification side of the outcome's CP-2(3) (full) mapping, and it is what keeps the published figures from becoming a statement of preference that every design document cites and no test has ever met. Two dispositions and no third is the whole of the discipline: invest until the measured result meets the objective, or lower the objective and accept the resulting exposure through the Manage pillar's risk capabilities.

A gap that has been measured, recorded, and left unowned is worse than one nobody looked for, since it leaves the program holding a document that promises recovery in four hours beside evidence that it took nineteen.

The measurements come from Backup Recovery Testing and Disaster Recovery Capabilities rather than being taken again here, and a revised figure propagates back to the frequencies and transfer windows the two preceding capabilities set and to the age-of-last-good-copy comparison their Backup/DR Posture Dashboard renders.

### RC-3.2: Backup Recovery Testing

**Description:** Job success tells the program that something was written and an integrity check tells it the something is readable, but neither establishes that an engineer holding only the written procedure can turn it back into a running system inside the tier's recovery time. Restore from real stored copies on a defined cycle against a sample drawn across all three backup workstreams, measure the elapsed time and the data actually lost, and compare both against the objective that tier carries. Count a restoration that succeeded because someone improvised around a missing procedure step as a failure of the test, since recording it as a pass is how a program arrives at an outage holding a procedure nobody can follow.

**NIST Control Mapping:**

- **CP-9(2) (full):** the framework's only citation of that enhancement, which the sibling Backup Automation and Coverage capability's Backup Health and Operations Monitoring reserved for this outcome by name: the enhancement places a sample of backup information in the restoration of selected system functions inside contingency plan testing, and that is this outcome element for element. The boundary against the CP-9(1) claim that outcome holds is the one it recorded from its own side, a checksum establishing that a copy is readable and this outcome establishing that a system can be brought back from it.
- **CP-4 (partial):** claimed as one of three slices of the base divided by test scope and method, this one covering component-level restoration testing while the sibling Disaster Recovery Capabilities covers the other two, the full-scale system and site exercise and the discussion-based CP Tabletop Exercise Facilitation; the three are tracked jointly, none is independently sufficient, and the split exists because CP-9(2) places its sampled restoration inside contingency plan testing rather than beside it, so leaving CP-4 wholly with the sibling outcome would leave a contingency plan test running here that no CP-4 claim reached.
- **Declined:** CP-4(1) and CP-4(2) are held by that sibling outcome and are not divided here. CP-10 is not claimed, the Response domain's Recovery and Return-to-Operations Validation having recorded CP-2 and CP-10 as reserved for the capability that owns the CP and its restoration procedures.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every workstream's output is tested on the same terms, a restoration being proved against the stored copy wherever that copy was written.
- **Cyber-Physical System (OT/ICS):** listed, but the narrower case: control-system restorations are performed against spare hardware or inside a window agreed under the sibling capability's OT Backup Restoration Coordination with Plant Operations rather than against a device carrying live process load, an exception the validation activity records.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the surfaces a sampled restoration is performed against and measured on, the test being scoped to bringing a system back to service rather than to reading a file.
- **Identity Platform:** reached because a restoration that cannot proceed without the identity platform is not a tested recovery path, so the prerequisite is inside the test's scope rather than assumed available.
- **AI/ML System:** the model artifacts and serving stack are restored and timed on the same terms as any other tier, a retrainable model being the population whose restoration is least often rehearsed.
- **OT/ICS Device:** included on the narrower terms the Deployment Type records, its restorations proved against spare hardware or inside an agreed window rather than against a device carrying live process load.

**Security Impact:** Moderate, since integrity verification already confirms the copies are readable, and what is left unproven without this outcome is whether an engineer can restore them within the tier's recovery time.

#### RC-3.2.1: Recovery Testing Strategy

**Description:** Define which systems are restore-tested, on what cadence, from which copy population, and against what success criterion, rotating the sample so that every tier and each of the three workstreams is reached across a full cycle, and record the schedule in the CP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the scoping and cadence dimension of the outcome's CP-4 (partial) mapping. Sampling design is what decides whether the test schedule means anything, because a sample chosen for convenience converges on the same well-understood database every quarter and leaves the SaaS export and the controller archive untested for years.

The success criterion is stated in advance and in the units the objectives use, elapsed time to service and data actually lost, since a test with no stated criterion is passed by any restoration that eventually finishes.

Scope the test to include the prerequisites rather than the copy alone: a restoration that cannot proceed without the identity platform, the key management service, or the network path that the same disruption would have taken down is not a tested recovery path, and that dependency is better discovered on a schedule than during the event.

#### RC-3.2.2: Recovery Procedure Validation

**Description:** Execute the sampled restoration using only the written procedure, record the elapsed time and the data lost against the tier's objectives, and raise every improvised step as a defect against the procedure rather than repairing it in the moment and moving on.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(2) (full) mapping and the execution half of its CP-4 (partial) mapping. Who performs the restoration is part of the test rather than a staffing detail, because a procedure exercised by its own author demonstrates the author's memory, and the person available at three in the morning is rarely that author.

Restore into an isolated environment rather than over the running system, both so a failed test damages nothing and so the recovered copy can be compared against the original before anything is trusted.

Results are handed to RTO/RPO Validation against Actual Recovery Test Results as measurements rather than as assurances, and the control-system population is the exception the outcome's Deployment Type records, its restorations performed on spare hardware or inside an agreed maintenance window under the sibling capability's operations agreement.

### RC-3.3: Disaster Recovery Capabilities

**Description:** Bringing one system back from a copy and standing the mission back up somewhere else are different problems, and only the second is answered by a disaster recovery capability. Maintain a secondary instance of each mission-critical system, sited away from the primary and kept current enough to be activated without losing information or interrupting operations, and exercise that activation on a graduated cycle: a discussion-based walkthrough of the CP run cheaply and often, and a full-scale system-and-site exercise run less often at far higher cost. What each exercise produces is a list of things that do not work, and its value is realized only when each of them is driven to a tracked change in a procedure, an architecture, or the CP.

**NIST Control Mapping:**

- **CP-4 (partial):** claimed as a three-way split of the base divided by test scope and method: this outcome holds two of the three slices, the full-scale system-and-site method carried by Full-Scale Disaster Recovery/Failover Exercise and the discussion-based method carried by CP Tabletop Exercise Facilitation, with the sibling Backup Recovery Testing holding the third, component-level restoration slice; the three are tracked jointly on the reasoning that outcome states.
- **CP-4(1) (full):** coordinating contingency plan testing with the organizational elements responsible for related plans, which closes a loop the Response domain opened from the other side: Incident Preparation's Incident Response Plan Testing and Exercises claimed IR-3(2) for coordinating incident response testing with the contingency and disaster recovery owners and recorded that the contingency side of the same relationship was the CP family's to claim once this capability was populated. It is claimed here rather than by Contingency Planning because CP-2(1) covers coordination during plan development while CP-4(1) covers coordination of testing, and the testing is run here.
- **CP-4(2) (full):** testing the plan at the alternate processing site, both to familiarize contingency personnel with the facility and to evaluate its ability to support contingency operations, the site itself being established by the sibling Alternate Site and Telecommunications Readiness and exercised by this outcome.
- **CP-9(6) (full):** claimed here on the reclaim the sibling Backup Data Protection capability's Backup Immutability and Redundancy recorded when it declined the enhancement and named this outcome: its subject is a redundant secondary system, not collocated with the primary, that can be activated without loss of information or disruption to operations, which is a standby capable of resuming the mission rather than a second copy of stored data. The enhancement's verb is maintaining, so the standing secondary sits in this outcome's Description as the capability both activities presuppose, while the exercise activity demonstrates the clause about activation without loss or disruption, which is the only element of the enhancement an assessor can observe rather than be told.
- **Declined:** CP-4(3) and CP-4(5) are deliberately not claimed: automated contingency testing and deliberate self-inflicted disruption describe mechanisms this outcome does not build, its exercise being human-led on the same basis the Response domain declined IR-3(1), and a program that later adds automated failover verification or fault injection would open those enhancements rather than stretch this exercise to cover them. CP-4(4) was withdrawn in SP 800-53 Rev 5 and folded into CP-10, and is not available to cite. CP-10 is likewise not claimed, on the reservation recorded by Recovery and Return-to-Operations Validation.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a secondary instance sited away from the primary, and the graduated exercise that activates it, apply to every mission-critical system wherever it runs.
- **Cyber-Physical System (OT/ICS):** listed with the qualification the exercise activity records, a control-system segment being exercised in simulator or discussion form rather than by failing a live process over.
- **Air-Gapped/Isolated:** the secondary is a second accredited facility rather than a second region, which makes the exercise the most expensive one the program runs and the one most often deferred.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Application/API:** cited at the bare category because a standby capable of resuming the mission reproduces those surfaces whole.
- **Directory/Platform Core Infrastructure:** narrower than the identity platform as a whole, what is stood up secondary being the directory and platform core rather than every identity service built on it.
- **Industrial Controller/SCADA:** reached in simulator or discussion form by the two exercise activities rather than by a live failover.

**Security Impact:** Moderate, because restoration from the protected, geographically redundant backups is still possible, only slower, when no secondary instance is maintained and exercised.

#### RC-3.3.1: Full-Scale Disaster Recovery/Failover Exercise

**Description:** Fail the mission-critical systems over to their secondary instances at the alternate site under exercise conditions, operate the mission from there for a defined period, then fail back, recording the actual time to service and the data lost against each tier's objectives.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CP-4 (partial), CP-4(1) (full), and CP-4(2) (full) mappings and the demonstration clause of its CP-9(6) (full) mapping. Failback is the half most often cut for time and the half that most often fails, because the changes made at the secondary while the mission ran there have to return to the primary and nothing was designed to move in that direction.

Running the exercise from the alternate site with the people who would actually staff it, rather than driving the failover from the primary console, is precisely what CP-4(2) asks for, and it is where the mundane obstacles surface: the badge that does not open the door, the workstation image that has no mission application on it, the license bound to a hostname that no longer exists.

Bring the owners of the plans a real event would run alongside into the exercise, including incident response and the external service providers the failover depends on, which is the coordination CP-4(1) requires and the mirror of the invitation the Response domain's functional exercise extends in the opposite direction.

A control-system segment is exercised in simulator or discussion form rather than by live failover, the same limit that domain places on its own functional exercise and that the sibling capability's operations agreement places on OT restorations.

#### RC-3.3.2: CP Tabletop Exercise Facilitation

**Description:** Facilitate a discussion-based walkthrough of the CP against a realistic disruption scenario that exercises who holds authority to declare activation, the sequence in which systems and sites are restored, and the handoffs and communication paths between roles, without failing over any live system, and capture as a finding every decision the group could not reach.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries one of the outcome's two locally-held CP-4 (partial) slices, the discussion-based method, distinct from Full-Scale Disaster Recovery/Failover Exercise's full-scale system-and-site method and from the sibling Backup Recovery Testing's component-level restoration method; all three are tracked jointly on the reasoning the outcome's NIST Control Mapping CP-4 (partial) sub-bullet states. Its purpose is the graduated, cheap-to-expensive exercise pattern NIST SP 800-84 describes and that the Response domain already applies to the IRP through Incident Response Plan Testing and Exercises' Tabletop Exercise Planning and Facilitation: a discussion-based rehearsal run often and at low cost ahead of, and between cycles of, the full-scale exercise's expensive annual run.

The scenario is worked against the CP itself rather than against any one system, testing who holds the authority to declare activation, the order in which systems and sites are brought back, and the handoffs and communication paths between the roles that would carry each step, all of which a full-scale exercise also tests but only once a year and only after the harder mechanical failures have already consumed the room's attention.

CP-4(1) is not claimed here, Full-Scale Disaster Recovery/Failover Exercise already holding it in full for coordinating testing with the owners of related plans; inviting those owners into this activity's scenario is good practice but is not a second claim on an enhancement already fully held. A control-system segment is walked through in discussion form on the same basis the full-scale exercise reserves for it, which for this activity is not an exception but the whole of its method.

#### RC-3.3.3: DR Exercise Findings Remediation and Plan Update

**Description:** Log every defect either exercise exposed against the procedure, architecture element, or CP section responsible for it, assign an owner and a due date to each, and close them before that exercise's next cycle rather than carrying them forward as known limitations.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-corrective-action clause of the outcome's CP-4 (partial) mapping, which obliges the program not merely to test but to review the results and initiate corrective action, and an exercise report filed without owned items satisfies the first half of that obligation and none of the second.

The Response domain runs a structurally similar loop in Exercise Findings and Plan Update Tracking, and the two are kept apart because they run over different exercises, feed different plans, and are closed by different owners; merging them would put recovery defects in front of a response team with no authority to fix them.

Findings route by what they change rather than all into the CP: a missed objective goes to RTO/RPO Validation against Actual Recovery Test Results, a site or circuit deficiency to Alternate Site and Telecommunications Readiness, and a broken restoration step to Backup Recovery Testing's procedures. The cadence is event-driven on each exercise rather than annual, since the useful deadline is the next exercise and a finding that survives to meet itself again has become a program characteristic.

### RC-3.4: Alternate Site and Telecommunications Readiness

**Description:** A recovery plan naming a site nobody has contracted for, walked through, or provisioned bandwidth to is a diagram rather than a capability. Designate the alternate processing and work sites the program would operate from, put the agreements, equipment, access, and controls in place so the site can carry essential mission functions inside the tier's recovery time, and provision telecommunications to it over paths and providers that do not fail together with the primary. Verify that capacity, protection, and priority of service at the alternate are equivalent to the primary rather than nominally present, because the difference is discovered on the day it cannot be fixed.

**NIST Control Mapping:**

- **CP-2(2) (full):** capacity planning covering information processing, telecommunications, and environmental support during contingency operations, which sits at outcome level rather than under either activity because the question spans both.
- **CP-6 (full):** the alternate storage site and the agreements permitting storage and retrieval of backup information, taken on the reservation the sibling Backup Data Protection capability's Backup Immutability and Redundancy recorded when it took CP-9(3) and CP-9(5) for the placement and transfer of copies and stated that establishing the site, its agreements, and its accessibility belongs here.
- **CP-6(1) (full):** separation of the alternate storage site from the primary.
- **CP-6(2) (full):** configuring the storage site so recovery operations can meet the recovery time and recovery point objectives; the boundary against CP-9(5) is direction of travel, that enhancement fixing how quickly copies reach the site and this one asking whether the site can serve them back inside the recovery time.
- **CP-6(3) (full):** the accessibility analysis for the storage site and the mitigations against an area-wide disruption.
- **CP-7 (full):** the alternate processing site, the agreements permitting transfer and resumption of essential functions within a defined period, the equipment and supplies made available there, and controls equivalent to the primary's. That equivalent-controls clause means the Protect pillar's controls apply at the alternate exactly as at the primary and are not restated here, which is the single most common gap in a real failover: a site that can run the mission under a security posture the program would never have accredited.
- **CP-7(1) (full):** separation of the alternate processing site from the primary.
- **CP-7(2) (full):** accessibility of the processing site under the disruptions that would make it necessary.
- **CP-7(3) (full):** priority-of-service provisions written into the site agreements.
- **CP-7(4) (full):** preparing the site to be used as the operational site rather than merely reserved.
- **CP-8 (full):** the alternate telecommunications service supporting essential mission and business functions.
- **CP-8(1) (full):** priority-of-service provisions in the telecommunications agreements.
- **CP-8(2) (full):** elimination of single points of failure across the paths.
- **CP-8(3) (full):** separation of the primary and alternate providers.
- **CP-8(4) (full):** the providers' own contingency plans, claimed as the telecommunications-specific case of coordination with external providers because it is a requirement written into an agreement this outcome negotiates.
- **CP-8(5) (full):** the periodic test of the alternate service, which is a circuit-level failover distinct from the site-level exercise the sibling Disaster Recovery Capabilities runs.
- **Declined:** CP-7(6) is not claimed, planning for circumstances that preclude a return to the primary site being a plan element the Contingency Planning capability owns. CP-2(6) and CP-2(7) are likewise not claimed, the plan for transferring functions to the alternate sites and coordination with external providers generally being plan elements that capability owns. PE-17 is not claimed for the alternate work site, physical and facility security being the Program Security Officer's discipline and outside the SABER's scope on the basis the Identity domain's Physical and Logical Access Convergence records; what is owned here is the site's designation, agreements, and readiness to carry the mission rather than the physical protections applied within it.

**Deployment Type:**

- **Cloud:** the alternate is a second region under a separate failure and administrative domain, and a second availability zone does not satisfy CP-6(1) or CP-7(1) for the reasons the sibling capability records for its replication targets.
- **On-Premises, Hybrid:** the environment changes what an alternate site is rather than whether one is needed, and here it is a second facility whose power, carrier footprint, and administrative boundary are not the primary's.
- **Cyber-Physical System (OT/ICS):** the alternate is an alternate control room or a backup engineering workstation capable of operating the process.
- **Air-Gapped/Isolated:** the alternate is a second accredited facility with no commercial carrier between them, which is what the telecommunications obligations have to be read against.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the surfaces the alternate has to carry for essential mission functions to run there rather than merely be planned for.
- **Directory/Platform Core Infrastructure:** cited rather than the identity platform whole, what the site must be able to stand up being the directory and platform core the essential functions authenticate against.
- **Network Infrastructure:** stays at the bare category because the site needs the whole connectivity stack rebuilt at it, not the alternate circuit alone.
- **Managed Device (Laptop/Desktop):** Alternate Processing/Work Site Designation and Agreement's surface, the workstation images, licenses, and access staged so the work site can be operated from rather than arranged at, and is not touched by the telecommunications activity.
- **Industrial Controller/SCADA:** the alternate control room or backup engineering workstation a control-system program would operate the process from.

**Security Impact:** Moderate, since its absence extends an outage whenever the primary site is lost, while restoration from offsite copies still provides partial compensating coverage.

#### RC-3.4.1: Alternate Processing/Work Site Designation and Agreement

**Description:** Select and contract the alternate processing and work sites with priority-of-service provisions and a stated activation window, stage the equipment, connectivity, capacity, and access the essential functions require so that operations can begin there rather than be arranged there, analyze what would render the site unreachable during an area-wide event, and record the site and agreement arrangements in the CP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's CP-6, CP-6(1), CP-6(2), CP-6(3), CP-7, CP-7(1), CP-7(2), CP-7(3), and CP-7(4) mappings and the processing and environmental portion of its CP-2(2) mapping. Separation is a shared-failure-domain question rather than a mileage figure, and the domains that matter are the power grid, the flood plain, the carrier's regional footprint, the cloud provider's control plane, and the administrative credentials that reach both sites.

How ready the site is kept is the decision the whole activity turns on, because a cold site cannot meet a short recovery time objective and pairing one with an aggressive figure is the most common internal contradiction in a contingency plan; where the two disagree, one of them is wrong and the disagreement belongs in front of the AO rather than in the plan.

The accessibility analysis is about people as much as equipment, since the event that closes the primary facility often closes the roads to the alternate at the same time, and the mitigation is usually a staffing arrangement rather than an engineering one.

Preparation for use extends to the things nobody inventories: workstation images carrying the mission applications, licenses not bound to primary-site hostnames, and credentials that resolve when the primary identity platform is the thing that is down.

#### RC-3.4.2: Alternate Telecommunications Service Agreement and Redundancy

**Description:** Contract an alternate telecommunications service sized for the essential functions, confirm that its physical path, carrier, and building entry share no failure domain with the primary, require both providers to hold their own contingency plans, fail production traffic onto the alternate on a defined cycle to prove it carries the load, and record the agreement and circuit arrangements in the CP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's CP-8, CP-8(1), CP-8(2), CP-8(3), CP-8(4), and CP-8(5) mappings and the telecommunications portion of its CP-2(2) mapping. Diversity purchased is not diversity delivered, and the finding waiting in most programs is that two contracted carriers resell capacity on one fiber, or that both circuits enter the building through a single conduit, so the separation is verified against circuit path and facility records rather than against the order form and is re-verified after any provider merger or grooming change.

Priority-of-service provisions have to exist in the contract before the event rather than be requested during it, and a program eligible for a national priority telecommunications assignment enrolls in advance, since the queue forms exactly when the service is needed.

The failover test is what separates a redundant path from a second invoice: an alternate circuit never carrying production traffic is untested at the routing, the firewall policy, and the bandwidth at once.

In an air-gapped enclave the obligation applies to the transport between the primary and alternate facilities rather than to a commercial carrier service, and where no such transport exists the alternate path is physical movement of media under the Data domain's Media Protection Policy and Procedures, with the achievable recovery point bounded by that courier schedule.

### RC-3.5: Manual/Fail-Safe Operational Fallback Readiness

**Description:** Some disruptions have no failover to invoke: the alternate site is down as well, the automation itself is the fault, or the safest state for a physical process is a person at the panel. Document how each critical mission process runs without the systems that normally carry it, train the people who would have to run it that way, and settle in advance the conditions that trigger the fallback and the role authorized to call it. Degraded operation nobody has practiced is a paragraph in a plan, and the moment it is needed is the worst available moment to find out which steps were never written down.

**NIST Control Mapping:**

- **CP-2(5) (full):** the continuance of essential mission and business functions with little or no loss of operational continuity, sustained until full restoration at the primary site, which is exactly what manual and degraded-mode operation exists to provide; it is claimed here rather than by the Contingency Planning capability on the same boundary Recovery Objective Definition (RTO/RPO) draws for CP-2(3), the enhancement's substance being the operating capability itself while the plan section describing it belongs with the CP.
- **CP-3 (full):** contingency training provided to personnel consistent with their assigned roles, within a defined period of assuming the role, when system changes require it, and at a defined frequency thereafter, with the training content reviewed and updated on its own cycle.
- **CP-3(1) (full):** the simulated events the degraded-mode drills supply.
- **Declined:** CP-3(2) is not claimed, its subject being mechanisms drawn from operations to make a constructed training environment more realistic, and the drills here run against the operational procedures themselves; a program that stands up a control-system simulator or a mission rehearsal environment for training would open it rather than absorb it into these drills. IR-4(3) is not reopened or extended even though the Response domain's Human-in-the-Loop Containment uses closely related fallback-to-manual and orderly-degradation language under it: what that outcome governs is a security containment action taken against a specific asset class during an incident, while this outcome governs the mission continuing through any disruption, most of which are not security events at all; the two meet where an operator drops a process to manual, and the division is that the decision to isolate is that outcome's while the procedure the operator then works from is this one's. CP-13 is claimed partial by the Identity domain's Emergency Access break-glass path rather than by the operational fallback governed here, that outcome supplying the alternative means of satisfying the access-control security function when the primary identity platform is unavailable.

**Deployment Type:**

- **Cloud:** included because the outage of a cloud-hosted mission application is answered by a process fallback rather than by anything the program can fail over on its own.
- **On-Premises, Hybrid, Air-Gapped/Isolated:** every critical mission process carried by a system that can be lost needs a documented, practiced way of running without it.
- **Cyber-Physical System (OT/ICS):** the most concrete case and the one with a safety dimension, the safest state for a physical process sometimes being a person at the panel rather than any automated response.

**Affected Components:**

- **Compute:** stays at the bare category because a fallback is invoked by the loss of whatever carries the process, in any compute form and often without the program knowing which one failed.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** the narrower application surfaces, what a manual procedure substitutes for being the mission application the work is performed in, not the pipeline, contract, or client-side code around it.
- **Managed Device (Laptop/Desktop):** the workstation the work is normally performed at, and the surface the hand-captured inputs and substitute approvals stand in for when it or what it reaches is unavailable.
- **Industrial Controller/SCADA:** the process equipment an operator falls back to running by hand, and the population whose degraded mode is defined jointly with the operations authority.

**Security Impact:** Moderate, because failover and restoration cover most disruptions, which leaves this outcome the gap where they are themselves unavailable or are the fault.

#### RC-3.5.1: Manual Operational Procedure Documentation

**Description:** Write, for each mission-critical process, the procedure that carries it without its supporting systems, naming the inputs to be captured by hand, the approvals that substitute for automated ones, the limits of what can be done in that mode, and the reconciliation that returns the manual record to the system when it comes back, and record the procedures in the CP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the documentation half of the outcome's CP-2(5) (full) mapping. Reconciliation on return is the step most often omitted and the one that decides whether the outage leaves a data-integrity problem behind it, because a week of hand-recorded transactions that never rejoin the system of record is a reconstruction project rather than a recovery.

Each procedure states how long its mode can be sustained, since staffing a manual process for one shift and for three weeks are different commitments and only the first is usually what anyone imagined.

The procedure is authored by the people who perform the work rather than by a continuity team writing about them, and it is held in a form reachable while the systems are down: a procedure that exists only in the wiki the outage took offline does not exist. Where the process is a physical one, the degraded mode is defined jointly with the operations authority, on the same allocation the sibling capability's OT Backup Restoration Coordination with Plant Operations makes.

#### RC-3.5.2: Fail-Safe/Degraded-Mode Operational Training and Drills

**Description:** Train every person holding a contingency role in the manual and degraded-mode procedures within a defined period of taking that role, refresh the training on the program's cycle and whenever the procedure or the underlying system changes, and run drills that exercise the procedures under simulated disruption conditions.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-3 (full) and CP-3(1) (full) mappings. The timing element is the part programs quietly drop: training is owed within a defined period of someone assuming the role, not at whenever the annual cycle next comes around, and a contingency role filled in March by a person trained in the following January is unfilled for ten months.

The drill is what distinguishes this from a briefing, and its scenarios are drawn from the disruptions the program has actually seen or credibly faces rather than from the ones easiest to stage. Training content is reviewed after each drill and after any real activation, so that what is taught tracks what the procedure now says.

In a control-system environment the drill runs under the operations authority inside an agreed window or on a simulator, the same constraint the domain applies to live containment and to OT restoration.

#### RC-3.5.3: Fallback Trigger Criteria and Activation Authority Definition

**Description:** Fix the observable conditions that place a process into its manual or degraded mode, name the role authorized to declare the fallback and the role authorized to end it, and record both in the CP so that the decision is not improvised by whoever noticed the outage first.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the activation half of the outcome's CP-2(5) (full) mapping. Criteria are written as conditions someone can observe, an outage exceeding a stated duration or a system returning results that fail a stated sanity check, rather than as judgments about severity, because a threshold expressed as a judgment is argued about during the event it was meant to resolve.

Naming the authority to return to normal operations matters more than naming the authority to leave it: the decision to resume automated processing on a system that has just been restored carries the risk of re-entering the fault, and it is the decision most likely to be made by default when the pressure to look recovered is highest.

Where the trigger is a security incident, this activity states which of the Response domain's severity levels invoke a fallback rather than defining a second declaration path beside that domain's, and where the process is a physical one, the authority sits with the operations authority accountable for it, the allocation Human-in-the-Loop Containment and OT Backup Restoration Coordination with Plant Operations both record.

## RC-4: Contingency Planning

A determination nobody can find during the outage was not really made, and the three capabilities before this one have produced an estate's worth of them: what gets copied and how often, how those copies are kept beyond an adversary's reach, what recovery time and recovery point each tier is owed, which procedures were tested and what they actually achieved, where the alternate site and its circuits are, and how the mission runs by hand when nothing fails over. This capability gathers that record into the contingency plan (CP), the document an operator works from during a disruption and an assessor reads afterward, and keeps it current through approval, distribution, and a revision cycle fed by every exercise, test, and change of estate the domain generates. Almost nothing is decided here for the first time: what the capability owns is the plan itself, the coordination with related plan owners and external providers a recovery depends on, and the restoration and reconstitution sequence no single sibling outcome was positioned to set.

### RC-4.1: Contingency Plan (CP)

**Description:** A disruption in progress is the worst available moment to discover that the restoration order was never agreed, that the contingency contact list predates two reorganizations, or that the alternate site agreement says nothing about who declares it activated. Author the contingency plan (CP) as the Recovery domain's governing plan-type deliverable, consolidating the essential mission functions and the critical assets supporting them, the recovery objectives and restoration priorities per tier, the contingency roles and their contact information, the coverage baseline and backup policy standard, the tested restoration procedures and manual fallbacks with the conditions that trigger them, the alternate storage, processing, and telecommunications arrangements and the terms for transferring functions to them, the coordination with related plans and external service providers, the terms under which contingency information may be shared with an external party during a disruption, and the circumstances under which the program would not return to the primary site at all. Approve it, distribute it to the contingency personnel and organizational elements it names, hold it under the marking and access restriction its content requires, and revise it as the determinations feeding it change: it is where every outcome in this domain that recorded a figure, a schedule, or a procedure in the CP has been depositing it.

**NIST Control Mapping:**

- **CP-1 (partial):** claimed partial on the reasoning the Data domain's Key Management Plan (KMP) records for SC-1, the Identity domain's Account Management Plan (AMP) for AC-1, and the IRP for IR-1: this outcome operationalizes the contingency-specific procedures slice while the family-level policy hierarchy sits with the Manage pillar's Security Policy Framework, and CP-1's dissemination and review clauses run alongside the CP-2 clauses in the second and third activities rather than in an activity of their own. CP-1 has no enhancements in Rev 5, so the base is already the maximum available specificity.
- **CP-2 (full):** claimed full on the reasoning the Response domain's Incident Response Plan (IRP) recorded for IR-8, and the comparison is worth making explicitly because the two controls are not shaped alike: IR-8's subject is the plan and nothing beyond it, and its single enhancement is scoped to breaches involving personally identifiable information, so the full claim there met no competing claimant, whereas CP-2 carries seven live enhancements in SP 800-53 Rev 5, CP-2(4) having been withdrawn into CP-2(3), and three of them are already held by sibling outcomes: CP-2(2) by Alternate Site and Telecommunications Readiness for capacity planning, CP-2(3) by Recovery Objective Definition (RTO/RPO) for the resumption time period, and CP-2(5) by Manual/Fail-Safe Operational Fallback Readiness for continued operation until restoration. That division is a reason to state the base claim carefully rather than a reason to weaken it, because an enhancement adds an element to the plan rather than removing one from the base, and each of those three outcomes recorded from its own side that what it holds is the determination while the plan section carrying it belongs here. The base's own clauses are performed end to end by the five activities below: development and authoring produce the plan and the elements CP-2a.1, CP-2a.2, CP-2a.4, and CP-2a.5 enumerate, together with the coordination with incident handling activities CP-2c requires and the protection from unauthorized disclosure and modification CP-2h requires; the contingency roster satisfies CP-2a.3; the information-sharing determination satisfies CP-2a.6; review and approval satisfy CP-2a.7 and the distribution obligation in CP-2b; and periodic review and revision satisfy CP-2d through CP-2g, including the incorporation of lessons learned from testing, training, and real activations back into contingency testing and training. What CP-2a enumerates the plan consolidates rather than originates, each contributing outcome naming its deferral from its own side: from Backup Automation and Coverage, Backup Scope/Coverage Requirements Definition records the coverage baseline and Backup Policy Definition and Scope/Retention Standards records the tier schedule, retention period, and capture scope; from Backup Data Protection, the storage placement, immutability, and geographic separation arrangements that capability settles are consolidated here rather than restated there; and from Recovery Readiness, RTO/RPO Determination per System/Data Criticality Tier records both objectives per tier, Recovery Testing Strategy records the restore-test schedule and success criteria, Manual Operational Procedure Documentation supplies the degraded-mode procedures, Fallback Trigger Criteria and Activation Authority Definition records the conditions that invoke them and the roles that declare and end the fallback, Alternate Site and Telecommunications Readiness supplies the site, agreement, and circuit arrangements, and DR Exercise Findings Remediation and Plan Update drives exercise defects to named plan sections. CP-2a.3 and CP-2a.6 are the exception to that consolidation pattern: no sibling outcome anywhere in the domain was positioned to name the contingency roster or settle the terms of external information sharing, so both are decided directly within this capability on the same reservation the restoration sequence and CP-7(6) below record. CP-2c is also where the boundary against the IRP sits, the one that outcome states from its side, the IRP governing response to an adversary and the CP governing restoration of the mission: its mirror is the IR-4 slice Recovery and Return-to-Operations Validation holds for coordinating incident handling with contingency planning, that outcome deciding whether a restoration may begin and this domain performing it under the plan written here.
- **CP-2(1) (full):** claimed for coordinating contingency plan development with the organizational elements responsible for related plans, on the boundary Disaster Recovery Capabilities drew when it took CP-4(1): coordination during plan development is claimed here and coordination of testing is claimed there, because the testing is run there.
- **CP-2(6) (full), CP-2(7) (full):** claimed for the plan elements covering transfer of essential functions to the alternate processing and storage sites and coordination with external service providers, both reserved here by Alternate Site and Telecommunications Readiness, which negotiates the agreements those elements describe and claimed only the telecommunications-specific provider case, CP-8(4), because that one is a requirement written into an agreement it signs; CP-2(6) is distinct from the CP-2(5) claim Manual/Fail-Safe Operational Fallback Readiness holds, since CP-2(5) plans for continuity by whatever means remain available while CP-2(6) plans for the continuity obtained specifically by moving the functions to the alternate sites.
- **CP-2(8) (full):** claimed for identifying the critical system assets supporting essential mission and business functions, and claiming it here closes the framework's longest-running deferral: the Response domain's Asset Criticality and Business Impact Assessment declined it and named the capability that owns the CP, and this domain's Backup Coverage Strategy and Recovery Objective Definition (RTO/RPO) each declined it again on the same ground, that one shared asset register should serve both the response and the availability determinations rather than two scales that disagree. What is claimed is accordingly the identification recorded in the plan, read from that register and from the Manage pillar's Business Impact Analysis (BIA), not a fourth rating of the same assets on a fourth scale.
- **CP-7(6) (full):** claimed for planning and preparing for circumstances that preclude a return to the primary site, reserved here by Alternate Site and Telecommunications Readiness, and it is the plan element most often missing outright, a program that has planned its failover having rarely planned for never failing back.
- **CP-10 (full):** claimed full at the base on the reservation Recovery and Return-to-Operations Validation recorded when it declined the CP family and named this capability as owning the CP and its restoration procedures, repeated from the Recovery side by Backup Recovery Testing. The control obliges the program to provide for the recovery and reconstitution of the system to a known state within a period consistent with the recovery time and recovery point objectives, and provide for is a planning verb: the mechanisms that perform the restoration are built across the domain's other three capabilities, none of which claimed the control, and what stays unperformed until this document exists is the definition of the known state, the priority and sequence in which systems return, and the reconstitution steps that carry a restored system from running back to fully operational. A partial claim would leave a share of the base sitting with outcomes that have already refused it by name, which serves an assessor worse than a full claim on the document all of them point at.
- **Declined:** CP-10(4) is held three times in the Protect pillar, twice by the Artificial Intelligence domain for component-level restoration of a model-serving path and once by the Application domain's Application Rollback, Progressive Delivery, and Feature Flag Governance for restoration of a fielded application release, and is not reopened here. CP-10(2) and CP-10(6) stay unclaimed on the same ground that domain gave when it declined them: transaction recovery and the protection of components used for recovery and reconstitution describe implemented mechanisms rather than planning work, and this outcome implements neither. The nearest work to CP-10(6) is the sibling Backup Data Protection capability's access, encryption, and immutability outcomes, which discharge that protection for backup data through the CP-9 enhancements written specifically for it, so a program wanting the enhancement cited would open it there rather than stretch a plan-authoring outcome over it; CP-10(1), CP-10(3), and CP-10(5) were withdrawn in Rev 5 and are not available to cite.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the plan covers whatever the coverage baseline named, so it is authored, approved, and kept current wherever the program's estate operates.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the OT fallback procedures and the air-gapped alternate facility are content that exists in the plan for no other reason.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** every component class the coverage baseline named carries a recovery objective, a restoration priority, and a procedure recorded in the plan, so no asset class the program fields sits outside it.
- **AI/ML System:** the trained models and dataset snapshots the Artificial Intelligence domain holds are a recovery population with a restoration priority of their own.
- **OT/ICS Device:** the manual fallback procedures and the plant operations authority that runs them exist in the plan for this class alone.

**Security Impact:** Moderate, since the backup, replication, and failover mechanisms it consolidates are built and rated in this domain's other outcomes, and what is lost without it is an agreed restoration order and contact path during the disruption, the same reasoning that rates the Response domain's Incident Response Plan (IRP) Moderate.

#### RC-4.1.1: CP Development and Authoring

**Description:** Consolidate the coverage baseline, recovery objectives and restoration priorities, critical assets and the essential functions they support, tested restoration procedures, manual fallbacks, alternate site, telecommunications, and external provider arrangements the domain's other capabilities produced, the known-state definition and reconstitution criteria that validate a restored system before it returns to normal operations, and the circumstances under which the program would not return to the primary site at all, into a single contingency plan, and mark, store, and restrict access to it at the level its content requires.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the plan-development clauses of the outcome's CP-2 (full) mapping, CP-2a.1, CP-2a.2, CP-2a.4, and CP-2a.5 together with CP-2c and CP-2h, and its CP-2(1), CP-2(6), CP-2(7), CP-2(8), CP-7(6), and CP-10 (full) mappings, plus the procedures half of its CP-1 (partial) mapping. CP-2a.3 and CP-2a.6 are carried by the sibling Contingency Roster and Contact Information and Contingency Information Sharing and Disclosure Procedures activities rather than by this one. Marking, storage, and access restriction appear in the Description rather than being assumed because CP-2h is an obligation in its own right and this is a document worth obtaining: it names where the standby sits, how long the mission can run degraded, which assets are critical, and which systems come back first.

Coordination under CP-2(1) happens while the plan is being written rather than after it is issued, and the elements to bring in are the ones whose own plans a real event would activate alongside this one, the incident response plan owner, the organization's continuity of operations and occupant emergency plans, the alternate site operator, the plant operations authority for any control-system segment, and the external service providers CP-2(7) covers.

The restoration priority and sequence that CP-10 turns on is the element most often left implicit, and it is a mission decision rather than an engineering one: settle the order with the mission owners in advance, since every owner believes their system is first and that argument is unwinnable while the outage is running. The One-Time issuance produced here is thereafter kept current by CP Periodic Review and Revision.

#### RC-4.1.2: CP Review and Approval

**Description:** Circulate the drafted CP to the stakeholders who would have to execute it, secure formal approval from the accountable authority, and put a current copy in the hands of every person, organizational element, and external party the plan assumes will act on it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries CP-2a.7 and CP-2b of the outcome's mapping and the dissemination clause of its CP-1 (partial) mapping. Distribution shares the activity with approval because the two fail separately, and programs that would never skip the approval routinely stop there.

The CP's distribution list also reaches further than most: the alternate site operator, the telecommunications provider, and the plant operations authority all hold roles in it, and each needs the portion naming them, extracted and marked appropriately rather than withheld because the whole document cannot be released to them.

Copies have to be reachable while the systems are down, the same constraint Manual Operational Procedure Documentation records for its procedures and the one an intranet-only distribution quietly fails. Approval also fixes the review frequency CP-2d requires, and CP Periodic Review and Revision runs on that cadence rather than choosing one of its own.

#### RC-4.1.3: CP Periodic Review and Revision

**Description:** Revisit the CP on the cadence its approval fixed, revise it for changes to the organization, the systems it covers, or the environment of operation and for problems encountered during its execution or testing, and communicate each revision to everyone holding a copy.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries CP-2d through CP-2g of the outcome's mapping and the review clause of its CP-1 (partial) mapping, and it supersedes the One-Time issuance CP Development and Authoring produced. CP-2f is the clause most often dropped, since a plan revised without telling the holders of the previous version leaves stale copies in circulation at exactly the sites and providers least able to notice that a newer one exists.

CP-2g routes what was learned back into contingency testing and training rather than only into the plan text, so a finding that a procedure could not be followed belongs in Recovery Testing Strategy's next sample and in the scenarios Fail-Safe/Degraded-Mode Operational Training and Drills runs, not only in a revised paragraph.

Annual review is the floor and is rarely what actually triggers a revision: DR Exercise Findings Remediation and Plan Update, RTO/RPO Validation against Actual Recovery Test Results, and the procedure defects Recovery Procedure Validation raises all aim tracked items at named plan sections, and a system that has just entered the coverage baseline carries no restoration priority until someone revises the plan to give it one.

#### RC-4.1.4: Contingency Roster and Contact Information

**Description:** Name the recovery coordinator, the disaster recovery execution team, the alternate site and telecommunications liaisons, and the plant operations authority for any control-system segment, the contact information that reaches each on a channel outside business hours, and a backup for any role a single point of failure would otherwise leave unfilled, and record the roster in the CP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the CP-2a.3 clause of the outcome's CP-2 (full) mapping, a determination no sibling outcome in this domain was positioned to make: Fail-Safe/Degraded-Mode Operational Training and Drills trains people who hold a contingency role and Fallback Trigger Criteria and Activation Authority Definition names the role authorized to declare and end a fallback, but neither activity names who actually fills either role, which is the gap this one closes.

Contact information is kept reachable the same way Manual Operational Procedure Documentation's procedures are, since a roster that resolves only through the identity platform a disruption may have just taken down is a roster the program does not actually have.

Name a backup for every role the roster carries, the same single-point-of-failure discipline Alternate Site and Telecommunications Readiness applies to circuits and facilities, applied here to the people instead.

#### RC-4.1.5: Contingency Information Sharing and Disclosure Procedures

**Description:** Determine what contingency-plan information may be shared with a mutual aid partner, another agency, or an external service provider during an active disruption, at what classification or handling restriction, and who is authorized to release it, consistent with the program's legal and regulatory disclosure obligations, and record the determination in the CP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the CP-2a.6 clause of the outcome's CP-2 (full) mapping, made with program counsel and the PSO on the same reasoning the Response domain's Compliance and Legal Requirements activity records for evidence disclosure: what may be told to an external party is a classification and legal determination before it is a communications one.

It is distinct from the coordination CP-2(1), CP-2(6), and CP-2(7) already claim under CP Development and Authoring, which negotiate the agreements and coordinate the plan's own development with related plan owners and providers; what this activity adds is the disclosure boundary for the plan's content and for disruption-specific information once an event is underway, not the existence of the relationship itself.

Where the disruption is also a reportable security incident, this activity states which of the Response domain's external notification procedures governs rather than creating a second disclosure path beside the IRP's, the same deference Fallback Trigger Criteria and Activation Authority Definition records for a security-triggered fallback.
