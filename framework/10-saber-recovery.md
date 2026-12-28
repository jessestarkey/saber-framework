# RC: Recovery

Recovery returns affected systems and capabilities to a known good state after an incident, minimizing mission disruption and preserving continuity of operations. The focus area covers four connected areas. First, backup automation and coverage ensures that in-scope systems, including OT and legacy assets, are backed up on a defined schedule and monitored for health and completeness. Second, backup data protection secures those backups through access controls, encryption, immutability, and geographic redundancy, so that an adversary cannot corrupt or destroy the recovery data itself. Third, recovery readiness validates that the program can actually restore within its defined RTO and RPO objectives by exercising disaster recovery and manual fallback procedures. Fourth, contingency planning consolidates the objectives, procedures, and test results the other three areas produce into the contingency plan (CP), the focus area's governing document. Ultimately, the focus area closes the Operate loop by restoring the defended baseline the Protect pillar originally established.

## RC-1: Backup Automation and Coverage

A backup nobody scheduled, nobody verified, and nobody noticed had stopped running is the most common cause of a recovery that does not happen, and the failure is almost never in the restore technology. This capability owns the production side of that problem across three very different populations. First, there are the services the program's backup platform natively understands and enrolls on its own. Second, there are the services it cannot enroll, which have to be captured through their own export mechanisms or through purpose-written jobs. Third, there are the OT and legacy assets, whose configuration is what is worth saving and whose backup mechanism can itself disturb a running process. Around those three, the capability sets scope and frequency, binds the schedule and retention standard to every resource that qualifies, and watches for jobs that fail and resources nothing ever covered. However, what happens to a copy once it exists is not owned here. The sibling Backup Data Protection capability owns its access control, encryption, immutability, and geographic separation, while Recovery Readiness owns the recovery time and recovery point objectives the frequencies are set against. The determinations this capability produces are then consolidated by Contingency Planning into the contingency plan (CP).

### RC-1.1: Backup Coverage Strategy

**Description:** Coverage drawn from what the tooling makes easy maps the platform rather than the mission, and most programs work from that map without ever deciding to. Determine which systems, data classes, and items of system and security documentation require backup and at what frequency, then tier them by how long the mission can be without what they hold. Record that determination as the standing reference the three execution workstreams and the policy standard are all built against. Re-derive it on a defined cycle and whenever the estate changes, since a coverage decision describes an inventory that does not hold still.

**NIST Control Mapping:**

- **CP-9 (partial):** This outcome fixes what is in scope and how often, which is one dimension of a CP-9 claim shared across this capability's outcomes. The three execution workstreams back up their populations, Backup Policy Enforcement binds the parameters, and Backup Compliance and Coverage Monitoring verifies the binding. They are tracked jointly, and none is sufficient alone.
- **Declined:** CP-9(3), CP-9(5), CP-9(7), and CP-9(8) belong to Backup Data Protection, and CP-9(6) to Disaster Recovery Capabilities and Alternate Site and Telecommunications Readiness. Tiering here is the closest fit for CP-9(3), but CP-9(3) concerns storage of copies, not what to back up. CP-9(1) sits with Backup Health and Operations Monitoring, and CP-9(2) with Backup Recovery Testing. CP-9(4) was withdrawn in Rev 5. CP-1, CP-2, and the family's planning controls belong to the Contingency Planning capability, matching the allocation of IR-1 and IR-8 in the Response focus area and SC-1 in the Data focus area. CP-2(8) is declined because the Response focus area's Asset Criticality and Business Impact Assessment already declined it, so tiers here are read from that shared asset register.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the scoping question is asked of the whole estate before any workstream divides it.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API, OT/ICS Device:** cited at the parent level, since the coverage determination spans the whole estate.
- **AI/ML System:** trained models, checkpoints, and dataset snapshots are a data class with their own recovery consequence, and registry retention is not a backup of them.

**Security Impact:** Moderate, since the backup jobs and policy objects still run without it. What is lost is the assurance that coverage follows mission consequence rather than what the tooling makes easy.

#### RC-1.1.1: Backup Scope/Coverage Requirements Definition

**Description:** Determine which systems, data classes, and items of system and security documentation require backup and at what frequency, assign each the recovery tier the BIA set, and record the result as the coverage baseline the CP consolidates.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the scoping dimension of the outcome's CP-9 (partial) mapping. System documentation is the element programs most often omit, and the gap surfaces when a rebuilt system has to be reconfigured from memory. Derive frequency from each tier's recovery point objective rather than the platform's default menu. Where that objective is not yet fixed, state the needed frequency and let Recovery Readiness confirm it.

#### RC-1.1.2: Coverage Gap Analysis across Supported, Unsupported, and OT/Legacy Backup Workstreams

**Description:** Compare the coverage baseline against what each of the three execution workstreams can actually protect, and record every asset that falls between them as a named gap with an owner and a disposition of protect, accept, or retire.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Assets are lost in the space between the three workstreams, since a service nobody enrolled is absent from every workstream's status view. That is why this analysis runs at the strategy level. It differs from the reconciliation Backup Compliance and Coverage Monitoring runs, because it asks whether any mechanism able to protect the asset exists at all.

#### RC-1.1.3: Backup Coverage Strategy Periodic Review and Update

**Description:** Review the coverage baseline on its defined cycle, revise it whenever a system is added or retired, a recovery tier changes, or a recovery point objective is revised, and reissue it to the workstreams and the policy standard built against it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The annual cadence is a floor, and the change triggers keep the baseline true, since a new system reaching production will not wait for a review date. Reissue the baseline after each revision, so the policy standard and the three workstreams build against the current version.

### RC-1.2: Automated Backup for Supported Services

**Description:** Where the backup platform already understands a service, protection should be a property the resource acquires on creation rather than a ticket somebody files afterward. Deploy the platform's backup jobs across every supported service class the coverage baseline names, and schedule them at the frequencies that baseline set. Configure each job's retention and capture scope so the copy it produces is the one a recovery would actually need. This outcome owns the jobs and their parameters, while the policy object deciding which resources receive them belongs to Backup Policy Enforcement.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the execution share of the shared CP-9 (partial) claim for the platform-supported population. Supported is a property of the chosen backup product, so the boundary against Backup Unsupported Services is re-drawn at each coverage review.
- **CP-10(2) (partial):** Backup Schedule/Retention/Scope Parameter Configuration captures transaction logs for transaction-based services, so a restore can reach a point in time. System Restoration and Reconstitution replays them.
- **Declined:** CP-9(8) belongs to Backup Data Protection's encryption outcome, with keys managed through Backup Encryption Key Lifecycle Management.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the platform enrolls its supported services wherever they run. Cyber-Physical System (OT/ICS) is excluded because no enterprise backup platform enrolls a controller.
- **Air-Gapped/Isolated:** the platform and its jobs run wholly inside an isolated enclave against its own resources.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure, Self-Hosted Model:** the supported service classes the platform's jobs enroll at the frequency their tier sets.
- **Backup/Archive Repository:** retention and capture scope are properties of the store the copies land in.
- **Infrastructure-as-Code (IaC):** listed for the job definitions Automated Backup Job Deployment and Scheduling maintains.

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

**Supplemental Guidance:** This activity carries the core of the outcome's CP-9 (partial) mapping. Deploying jobs as code makes every environment match, including the disaster recovery region nobody would configure by hand. Version job definitions with the policy standard, so a tier's frequency change propagates everywhere.

#### RC-1.2.2: Backup Schedule/Retention/Scope Parameter Configuration

**Description:** Set each job's frequency, retention period, and capture scope from the tier the coverage baseline assigned, and choose application-consistent capture wherever a crash-consistent copy would restore a database nobody can open, capturing transaction logs for transaction-based services so they recover to a point in time.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-10(2) (partial) mapping through transaction log capture. Consistency decides whether a copy is usable, and a crash-consistent snapshot of a running database needs repair before it can be read. Set retention per tier, since retention drives this capability's recurring cost, and read any longer records-management floor from the Data focus area's DMP. Exclude scratch volumes, caches, and replicas, which slow every restore without adding anything recoverable.

### RC-1.3: Backup Unsupported Services

**Description:** Every estate holds services the backup platform cannot enroll, such as SaaS tenants, vendor appliances, niche databases, and systems whose vendor supports one export path and no agent. Cover them with the service's own native backup or export capability where a usable one exists, and with a purpose-written job where none does. Either way, land the output in the same protected store the supported workstream writes to rather than in the service's own tenant. Give each a named owner and a signal the health monitoring can read, because these are the backups most likely to have quietly stopped.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the execution share of the shared CP-9 (partial) claim for the population no backup platform enrolls. It is the share most often assumed rather than verified, such as the ticketing system or appliance configurations.
- **Declined:** IA-5(7) is not reopened for custom job credentials, which are vaulted through the Identity focus area's Secrets and Credentials Protection.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** services no platform enrolls exist in every hosting model. Cyber-Physical System (OT/ICS) is excluded because control systems have their own workstream.
- **Air-Gapped/Isolated:** the custom path is more often the only option inside an isolated enclave, where vendor cloud export is unavailable.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Self-Hosted Third-Party Application (COTS):** products whose vendor supports one export path and no agent.
- **Backup/Archive Repository:** the protected store both the native and the custom path write to.
- **Network Infrastructure:** cited at the bare category because appliance configuration export reaches every network device class.
- **Application and Service Account Identity, First-Party/Custom Application Code:** applies to Custom Backups only, since a native export needs no purpose-written job or vaulted credential.

**Security Impact:** Moderate, because its gap is limited to the services no backup platform enrolls. Losing one of them is a serious but bounded loss rather than the loss of the program's ability to recover.

#### RC-1.3.1: Native Backups

**Description:** Enable and configure each unsupported service's own backup or export capability at the frequency its tier requires, and route the output into the program's protected backup store rather than leaving it in the service's own storage.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's CP-9 (partial) mapping. A vendor's retained copy inside its own tenant shares a failure domain with what it protects, so routing the export out matters more than enabling it. Native retention is often shorter than the program's standard, so land exports where the program's retention applies. A service that exports only through an interactive action belongs in the custom path.

#### RC-1.3.2: Custom Backups

**Description:** Build, schedule, and monitor a purpose-written export job for each in-scope service with no usable native capability, drawing its credentials from the vault and emitting an explicit success or failure signal the health monitoring can consume.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's CP-9 (partial) mapping. Custom jobs often break on an API change or rotated credential yet still exit cleanly, so the signal reports what was produced rather than that the job ran. Give each job a named owner who understands the exported object. Validate output size and structure at write time, since a scheduler cannot tell a zero-byte export from a good one.

### RC-1.4: OT/Legacy Configuration and Engineering Backup

**Description:** On a control system, what is worth saving is rarely a filesystem but rather the controller logic, the HMI project, the engineering workstation's program files, and the firmware version each device is actually running. Capture those through vendor-supported offline and passive methods that never write to or interrogate a device carrying live process load. Archive successive versions so a configuration known to have run correctly can be identified rather than merely possessed, and agree with operations in advance how and when a restoration may take place. Here, the capture mechanism is itself a safety consideration, which is what separates this workstream from the two beside it.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the execution share of the shared CP-9 (partial) claim for the control-system population, covering system-level and configuration information rather than user data.
- **CM-2(3) (partial):** claimed as a fourth slice, split by artifact class with the build-artifact, model-artifact, and patch-rollback slices held by the Application and Artificial Intelligence focus areas. Its subject, retaining prior versions for rollback, is what this archive provides.
- **Declined:** citing CM-2(3) does not reopen CM-2, since Secure OT/Legacy Device Baselines sets what the configuration should be while this outcome retains what it was. MA-2 is declined because restoration scheduling is a safety agreement, not controlled maintenance.

**Deployment Type:**

- **On-Premises, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the control-system estate sits on the plant floor or in an isolated enclave. Cloud is excluded because control-system equipment is never cloud-hosted.
- **Hybrid:** the archive these captures land in usually sits outside the OT segment.

**Affected Components:**

- **Industrial Controller/SCADA, Legacy IT (Unpatchable, Non-Industrial):** controller logic, HMI projects, and firmware are what is worth saving on this population.
- **Managed Device (Laptop/Desktop):** the engineering workstation the exports come from is a general-purpose managed machine.
- **Backup/Archive Repository, OT/ICS Zone-Conduit Segmentation (IEC 62443):** apply to the capture and archival activities, not to OT Backup Restoration Coordination with Plant Operations.

**Security Impact:** Moderate, since its gap is limited to the control-system population. There, the manual fallback and the vendor's own restoration media partially compensate for lost controller logic and configuration.

#### RC-1.4.1: Engineering Workstation/PLC Configuration Backup

**Description:** Export controller logic, HMI projects, and engineering workstation project files through the vendor's supported offline or passive method, never through an agent or poller that writes to or queries a device carrying live process load.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9 (partial) mapping. Active polling can stop a fragile PLC, so take the capture from the engineering workstation's copy or within an agreed window. The workstation's source project often exists in one place and holds symbols and comments the compiled binary lacks. Trigger captures on configuration or firmware change rather than on a calendar.

#### RC-1.4.2: OT Asset Firmware and Configuration Version Archival

**Description:** Retain a defined number of prior firmware and configuration versions per asset, each recorded with the date and the change that produced it, so a restoration can target a version known to have run correctly rather than the most recent one captured.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-2(3) (partial) mapping. The latest capture is the wrong default when the captured change caused the fault, so a one-version archive is a copy rather than a rollback capability. Set version depth from how far back a fault might plausibly start. Record what changed and who made it for each version.

#### RC-1.4.3: OT Backup Restoration Coordination with Plant Operations

**Description:** Agree with operations, in advance and in writing, which restorations may be performed only inside a scheduled maintenance window, who may authorize one outside a window, and what state the process must be placed in before a restoration begins.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Reloading a controller mid-process can do more damage than the fault, so the authority belongs to the people accountable for the physical process. Write the agreement once, revisit it when the process or equipment changes, and name the emergency path explicitly. This activity is why the control-system deployment carries an operations dependency.

### RC-1.5: Backup Policy Enforcement

**Description:** Enrollment performed by hand stops during the first busy week, and the resource created that week is the one nobody discovers was unprotected until a restore is attempted. Express the coverage baseline as a small set of backup policy objects, one per recovery tier with a defined schedule, retention period, and capture scope, and bind them to in-scope resources automatically from their own tags and placement. Protection then attaches at creation rather than after review, and a qualifying resource with no policy becomes a defect the binding mechanism reports rather than a state that persists quietly. These rules read the ownership and classification tags that the Protect pillar's Device and Infrastructure focus area maintains through Resource Tagging and Ownership Strategy rather than a second scheme, so an untagged resource is a gap in that taxonomy before it is a gap in this coverage.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the enforcement share of the shared CP-9 (partial) claim. Automated Backup for Supported Services parameterizes the jobs, while this outcome owns the policy object and the rule that assigns it.
- **Declined:** CM-6(1) covers security configuration baselines held by the Device and Infrastructure focus area, and a backup schedule is not a security setting. SI-12 is declined because retention schedules belong to the Data focus area's DMP.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a policy object and its binding rules work the same across the enrollable estate. Cyber-Physical System (OT/ICS) is excluded because a controller presents no policy object.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure:** the enrollable resource classes a tier's policy attaches to.
- **Backup/Archive Repository:** retention period is a property of the policy object rather than the resource.
- **Cloud Account/Subscription/Tenant Boundary:** the binding rules read subscription and placement as well as tags.
- **Infrastructure-as-Code (IaC):** the policy objects and binding rules are versioned as code.

**Security Impact:** Moderate, because resources can still be enrolled by hand and coverage monitoring reports any resource left unprotected. What is lost is protection attaching automatically when a resource is created.

#### RC-1.5.1: Automated Backup Policy Assignment/Binding to In-Scope Resources

**Description:** Bind the tier-appropriate backup policy to every in-scope resource automatically from its tags, subscription, and placement, and report as an exception any resource that matches no rule rather than leaving it silently unbound.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the core of the outcome's CP-9 (partial) mapping. Bind by rule rather than by resource list, so coverage survives growth. The unmatched-resource report makes the binding trustworthy, since ninety percent coverage looks the same as full coverage from the console. Enforce assignment continuously, because a tag change can move a resource to a different tier.

#### RC-1.5.2: Backup Policy Definition and Scope/Retention Standards

**Description:** Define the program's backup policy tiers, stating for each the schedule, retention period, and capture scope it guarantees, and record the standard in the CP as the reference the binding mechanism and the compliance monitoring both evaluate against.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Keep the tier count small enough that engineers can tell the policies apart, since a sprawl of near-identical tiers usually means exceptions are becoming policies. State what each tier guarantees rather than what a platform offers. A service that cannot meet its tier then surfaces as a gap for the coverage strategy.

### RC-1.6: Backup Health and Operations Monitoring

**Description:** A job failing every night and a job that never ran at all look exactly the same at the moment of recovery, and both are ordinary outcomes when nothing watches. Monitor every backup across the three workstreams for completion, duration, and failure, and alert a named owner when one fails or stops reporting. Verify that the copies produced are readable and uncorrupted, and surface the resulting posture where the program can see it in one place. Verification is a separate activity from monitoring because success reported by a backup platform is a claim about the job rather than about the copy.

**NIST Control Mapping:**

- **CP-9(1) (full):** Backup Integrity/Restorability Verification tests copies for media reliability and integrity across all three workstreams. The claim is full because nothing else in the framework tests a backup copy's soundness.
- **CA-7 (partial):** claimed for ongoing monitoring of backup and recovery measures and the dashboard's status reporting. The continuous monitoring strategy and other subject slices remain with the Manage pillar's Continuous Monitoring Program and other outcomes.
- **Declined:** CP-9(2) is reserved for Backup Recovery Testing, since a readable checksum proves nothing about restoring a system.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every workstream's output is watched on the same terms, though OT captures must be fed in deliberately.

**Affected Components:**

- **Virtual Machine/Server, Database Service, Object/File Storage, Directory/Platform Core Infrastructure, Industrial Controller/SCADA:** the protected resource classes whose jobs and captures are watched for completion and failure.
- **Backup/Archive Repository:** the verification and dashboard activities act on stored copies and their telemetry.
- **First-Party/Custom Application Code:** listed for the signal the unsupported workstream's custom jobs emit.

**Security Impact:** Moderate, since periodic recovery testing would eventually expose a failing or silent job. However, without this outcome the program may hold unusable copies for a long time before that test happens.

#### RC-1.6.1: Backup Health Monitoring

**Description:** Collect job outcome, duration, and age of last successful run for every backup across the three workstreams, and treat a job that has stopped reporting as a failure rather than as an absence of news.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Track the age of the last successful run, since a console showing no failures looks the same as one whose collector stopped. Ingest the OT path's last-export record deliberately, or the program monitors only two of three workstreams. Collect duration too, since a job whose runtime doubles will soon miss its window.

#### RC-1.6.2: Alert Configuration

**Description:** Route each failure and stale-backup condition to the owner recorded for the affected resource, with a severity taken from its recovery tier and a defined interval after which an unacknowledged alert escalates.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Alert by tier, such as an immediate page for the top tier and a daily digest below it, since uniform alerting teaches engineers to ignore backup alerts. Resolve the owner through the ownership taxonomy rather than a shared list. Give escalation a stated interval and a named recipient.

#### RC-1.6.3: Backup Integrity/Restorability Verification

**Description:** Run the backup platform's own integrity, checksum, and catalog verification against stored copies on a defined cycle, and treat a copy that fails as an open finding against the resource it was meant to protect rather than as a job to rerun and forget.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(1) (full) mapping. It catches silent corruption, which job monitoring cannot see because the job that wrote a corrupt copy succeeded. It proves a copy is readable and consistent, while Backup Recovery Testing proves restorability under CP-9(2). A monthly cycle covers the older copies the platform does not recheck on write.

#### RC-1.6.4: Backup/DR Posture Dashboard

**Description:** Present job success rate, age of the last good copy against each tier's recovery point objective, and outstanding coverage gaps in one view keyed to recovery tier, and scope access to the audiences that act on it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-7 (partial) mapping. The view reports rather than determines, drawing its objectives and test results from Recovery Readiness and its gap figures from Backup Compliance and Coverage Monitoring. Key the view to recovery tier, and scope access, since a map of what the program cannot recover helps an adversary. It is Level 2 because the alerting activities already meet the mandatory floor.

### RC-1.7: Backup Compliance and Coverage Monitoring

**Description:** Protection decays gradually, one untagged resource and one locally shortened retention setting at a time, and none of those changes announces itself. Compare what is actually protected against what the coverage baseline and the policy standard require, which measures conformance to the program's own standard rather than the health of any individual job. Report every resource that qualifies for a tier and holds no policy or one weaker than its tier demands, and drive each finding to protection, to a documented exception, or to retirement of the resource. Findings feed Backup Coverage Strategy's gap analysis, and a resource that genuinely cannot be protected becomes an accepted risk recorded through the Manage pillar's risk capabilities rather than a finding carried open indefinitely.

**NIST Control Mapping:**

- **CP-9 (partial):** carries the verification share of the shared CP-9 (partial) claim, turning the other five into a demonstrable state. Backup Health and Operations Monitoring asks whether existing jobs run, while this outcome asks whether the right things have jobs and correct retention.
- **Declined:** CM-8 and CM-8(3) are not reopened, since the inventory belongs to the Device and Infrastructure focus area's Asset Inventory and Discovery and an unprotected resource is not an unauthorized one. CA-7 is held by the sibling monitoring outcome, which reports these findings.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** conformance is asked of everything the coverage baseline named.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Application/API:** cited at the parent level, since the reconciliation runs against the whole of each category.
- **AI/ML System, OT/ICS Device:** held to the same standard, though their evidence arrives from the engineering path.

**Security Impact:** Low, because policy enforcement already reports resources that qualify for a tier and hold no policy. That leaves this outcome checking the narrower gap of weakened retention and drift from the standard.

#### RC-1.7.1: Backup Policy/Retention Compliance Monitoring

**Description:** Evaluate each protected resource's bound policy against the schedule, retention period, and capture scope its tier requires, and report every divergence identified by the tier it failed rather than as one undifferentiated list.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Divergence usually arrives as a local override never reverted, such as retention shortened during a storage squeeze. Name the override's author and date so the exception process can act. Route retention below the Data focus area's DMP schedule as both a records and a recovery finding. Report by failed tier rather than by count.

#### RC-1.7.2: Backup Coverage Gap Identification and Remediation

**Description:** Reconcile the asset inventory against the set of resources holding a backup policy, open an owned item for every qualifying resource with none, and close it by binding a policy, recording an approved exception, or retiring the resource.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9 (partial) mapping. Give every gap one of three dispositions, so no item stays open while everyone assumes someone else owns it. Escalate an unmanaged asset to the owning discovery outcome rather than absorbing it as a backup finding. Run monthly, so a gap is found before its first restore is needed.

## RC-2: Backup Data Protection

An adversary who reaches the backup platform does not have to defeat the recovery plan, only delete what it depends on, and ransomware operators reached that conclusion well before most programs did. This capability governs each copy that Backup Automation and Coverage produces, from the moment it exists until it ages out. Specifically, it decides who may administer the backup platform and what a single compromised administrator can destroy, and whether a copy is readable by whoever holds the storage account or the media. It also decides whether a retention lock stands between an operator and an irreversible deletion, and whether every copy of a critical system sits in the same facility as the system itself. The key material these copies are written under comes from the Data focus area's key management plan (KMP) rather than being established here, and the recovery time and recovery point objectives that set transfer timing belong to Recovery Readiness. Lastly, Contingency Planning consolidates the arrangements settled here into the contingency plan (CP).

### RC-2.1: Backup Access and Operations Security

**Description:** The administrative path into a backup platform can destroy every copy the program keeps in a single session, which makes that console a more valuable target than most of the systems it protects. Restrict backup administration to a small set of named roles held separately from the administrators of the systems being backed up. Require a second authorization before any operation that destroys a copy or shortens the retention protecting one. Treat the platform as production infrastructure in its own right rather than as an operations tool that inherits whatever rights the platform team already carries.

**NIST Control Mapping:**

- **AC-6(1) (partial):** a third disjoint subject slice of this enhancement, tracked with the slices other focus areas hold. It covers authorization of the backup platform's administrative functions and its catalog, which lists every system the program judged worth recovering.
- **CP-9(7) (full):** Destructive Backup Operation Protection is exactly the dual authorization for deleting backup information the enhancement describes. This capability also carries CP-9d, which the Backup Automation and Coverage capability's six-way claim does not reach. Backup Data Encryption's CP-9(8) carries confidentiality and integrity, and Backup Immutability and Redundancy carries availability.
- **Declined:** AC-3(7) is not reopened, since backup roles bind to the Identity focus area's Privileged Access Control role model. IA-2(1) and IA-2(2) stay with the Identity focus area's User Authentication Controls.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a backup platform has an administrative plane and catalog worth defending wherever the program operates.
- **Cyber-Physical System (OT/ICS):** a controller has no backup administration plane, so OT captures are governed as content of the enterprise archive.

**Affected Components:**

- **Backup/Archive Repository:** the platform whose roles, job configuration, retention settings, and catalog both activities act on.
- **Privileged Access Management:** destructive roles are elevated through privileged access machinery rather than held as standing membership.
- **Virtual Machine/Server, Self-Hosted Third-Party Application (COTS):** a self-operated backup product is a server and COTS application holding the installation-time local account Access Control Configuration removes.

**Security Impact:** High, because the backup console can restore or export a complete copy of the program's most sensitive data. Immutability does not close that path and encryption only partly does, which makes the console's separation as consequential as the secrets vault's access policy.

#### RC-2.1.1: Access Control Configuration

**Description:** Define the backup platform's administrative roles at the least privilege each duty needs, keep the role that manages jobs separate from the role that can delete copies or shorten retention, and bind every one of them to identities the Identity focus area issues rather than to accounts local to the platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6(1) (partial) mapping. Separate the backup administrator from the administrator of the protected system, or one account can encrypt production and delete its copy. Find and remove the local administrative account created at installation. Elevate into destructive roles through the Identity focus area's Just in Time Access.

#### RC-2.1.2: Destructive Backup Operation Protection

**Description:** Require a second named authorizer and a re-assertion of multi-factor authentication before any operation that deletes a backup copy, shortens a retention period, disables a job, or removes an immutability lock, and record every such request with both identities whether or not it was approved.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(7) (full) mapping. Enumerate the protected operations, since a retention period edited down to a day empties recovery without any logged deletion. The second authorizer should sit outside the backup team, and denied requests are recorded as detection signals. Where the platform lacks dual authorization, grant the destructive permission only through Just in Time Access with an approver.

### RC-2.2: Backup Data Encryption

**Description:** A backup is a complete and portable copy of a system's data with none of that system's access controls attached, sitting on storage that is usually far less defended than its source. Encrypt every copy in transit to the backup store and at rest within it under the algorithms and key strengths the Data focus area's approved cryptographic baseline permits. Hold the keys under program control so that a copy separated from the program's key infrastructure yields nothing. This outcome owns the encryption of the backup copy and the lifecycle of the keys specific to it, while the standards, key infrastructure, and escrow arrangements it applies are the Data focus area's.

**NIST Control Mapping:**

- **CP-9(8) (full):** the enhancement's subject, cryptographic protection of backup information against disclosure and modification, is this outcome's. It carries the confidentiality and integrity elements of CP-9d.
- **Declined:** SC-28 and SC-28(1) are not reopened, since the backup store falls under the Data focus area's Default Data at Rest Encryption, which holds SC-28 and a tracked SC-28(1) slice. SC-12 belongs to the Data focus area's key management outcomes and the KMP, which names this capability as a consumer.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every copy is written under the Data focus area's approved cryptographic baseline wherever it is stored.
- **Cyber-Physical System (OT/ICS):** controllers expose no encryption to configure, so OT captures are encrypted as content of the enterprise archive.

**Affected Components:**

- **Backup/Archive Repository:** the store whose encryption Encryption Configuration sets and verifies.
- **Cryptographic Hardware/HSM:** Backup Encryption Key Lifecycle Management's surface, since backup keys are managed through the key management service.
- **First-Party/Custom Application Code:** Encryption Configuration's surface, for custom export jobs that most often write in the clear.
- **Self-Hosted Model:** models and checkpoints the program holds are among the protected copies, while dataset snapshots are covered as object storage.

**Security Impact:** High

#### RC-2.2.1: Encryption Configuration

**Description:** Enable encryption in transit to the backup store and at rest within it for every job across the three backup workstreams, selecting the algorithms and key strengths the Data focus area's approved cryptographic baseline permits rather than accepting the backup platform's defaults.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the disclosure-prevention half of the outcome's CP-9(8) (full) mapping. Apply the customer-managed-key decision from the Data focus area's Encryption Key Ownership and Control, since a platform-managed key defends against little beyond a stolen disk. Check the unsupported workstream, whose exports often land in the clear on a staging host. Verify encryption on stored copies, since older copies may predate the setting.

#### RC-2.2.2: Backup Encryption Key Lifecycle Management

**Description:** Register the keys protecting backup data in the program's key management service, set their rotation cadence against the longest retention period any copy under them carries, and record the escrow and recovery arrangement for each in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the key-material half of the outcome's CP-9(8) (full) mapping and opens no SC-12 claim. It draws lifecycle and escrow from the Data focus area's Key Lifecycle Automation and Key Escrow and Recovery Procedures. Keep keys decryptable for the full retention of the data, since key destruction can void the recovery position. Test that keys are reachable without the system being restored, especially in an air-gapped enclave.

### RC-2.3: Backup Immutability and Redundancy

**Description:** A copy survives the event it exists for only if nothing, including a fully privileged account, can delete or alter it before its retention expires, and only if it shares no failure domain with the system it protects. Configure write-once retention on the backup store for the period each recovery tier requires. Keep a copy of each critical system in a facility or region that no single event can take out alongside the primary, and transfer it within a window the recovery point objective can tolerate. Immutability matters even with encryption in place, because encryption alone still leaves an adversary the option of destroying what they cannot read.

**NIST Control Mapping:**

- **CP-9 (partial):** claimed partial for the availability element of CP-9d as a disjoint slice, separate from the six-way claim Backup Automation and Coverage tracks. No CP-9 enhancement describes a write-once retention lock.
- **CP-9(3) (full):** the placement dimension of Geographic Redundancy.
- **CP-9(5) (full):** the transit dimension of Geographic Redundancy, timed against the recovery objectives.
- **Declined:** CP-9(7) is not claimed, since immutability makes deletion impossible rather than requiring two approvers. CP-6 belongs to Alternate Site and Telecommunications Readiness, which establishes the site. CP-9(6) describes a live standby system and belongs to Disaster Recovery Capabilities and Alternate Site and Telecommunications Readiness.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** storage in these environments can hold both the retention lock and a separately located copy.
- **Air-Gapped/Isolated:** separation here means a second facility or offline media rotation, an exception the redundancy activity records.
- **Cyber-Physical System (OT/ICS):** a controller offers no retention lock or replication, so its captures are protected as archive content.

**Affected Components:**

- **Backup/Archive Repository:** the store the retention policy is set on and the copies replicate from.
- **Removable Media:** Geographic Redundancy's surface, for the offline rotation an air-gapped enclave uses.
- **Private Connectivity/Dedicated Circuit:** Geographic Redundancy's path between facilities.
- **Cloud Account/Subscription/Tenant Boundary:** a secondary sharing a tenant and credentials with the primary fails the separation test.

**Security Impact:** High

#### RC-2.3.1: Immutability Configuration

**Description:** Lock stored copies under a write-once, read-many retention policy for the period each recovery tier requires, using the platform's compliance-mode lock rather than a governance-mode lock the account that set it can also release, confirm that no administrative role can shorten or remove it, and record the retention-lock period per tier in the CP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9 (partial) mapping. Use compliance mode rather than governance mode, since a lock a privileged account can shorten is only a policy. Set the lock period with the Data focus area's DMP in view, because locked copies cannot be removed later. Prove the lock by attempting a privileged deletion against a test scope.

#### RC-2.3.2: Geographic Redundancy

**Description:** Replicate each critical system's backup to a facility or region far enough from the primary that no single fire, flood, power event, or regional platform outage reaches both, set the transfer window so the secondary copy is never staler than its tier's recovery point objective, and record the placement and transfer-window arrangements in the CP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(3) (full) and CP-9(5) (full) mappings, through placement and transfer timing. Separation concerns shared failure domains, including a shared tenant and credentials, not distance. Fix the replication scope to the coverage baseline's tiers rather than the bill. In an air-gapped enclave, offline media under the Data focus area's Media Protection Policy and Procedures replaces replication, and rotation bounds the recovery point.

## RC-3: Recovery Readiness

A copy is not a recovery, and the distance between the two is measured in hours the mission does not have. This capability fixes the recovery time and recovery point objectives that every backup frequency, retention period, and replication window in the two preceding capabilities was sized against. It then spends the rest of its effort showing that those figures are achievable rather than aspirational. Specifically, it restores from real copies on a defined cycle, fails systems and sites over in a full-scale exercise, stands up the alternate site and telecommunications a recovery would actually run from, keeps current the manual procedures for disruptions no failover answers, and finally restores and validates the affected systems when a disruption is real. The mission consequence the objectives come from is the Manage pillar's Business Impact Analysis (BIA), and the recovery tiers used throughout are the ones the coverage baseline already assigned rather than a third rating on a third scale. Mission criticality, which also counts a wrong or compromised output, never sets a recovery tier. However, the plan document is not owned here. The sibling Contingency Planning capability consolidates the objectives, procedures, exercise results, and site arrangements produced here into the contingency plan (CP), which holds the CP-1 and CP-2 obligations no outcome below claims.

### RC-3.1: Recovery Objective Definition (RTO/RPO)

**Description:** Every backup frequency and replication window the program has set encodes an assumption about how much downtime and redone work the mission can absorb. In most programs, that assumption has never been written down anywhere it can be argued with. Set a recovery time objective and a recovery point objective for each recovery tier, derived from mission consequence rather than from what current tooling happens to deliver, and publish them as the figures the backup, replication, and failover designs are measured against. Hold each figure against what recovery testing actually achieved, so the published objectives describe the program's capability rather than its preference.

**NIST Control Mapping:**

- **CP-2(3) (full):** the enhancement's subject, resuming essential functions within a defined period, is the recovery time objective set here. The plan section recording it belongs to the Contingency Planning capability.
- **CP-9 (partial):** no Rev 5 enhancement covers the recovery point objective, so the base is claimed as a further disjoint slice. The other CP-9 holders back up at a frequency consistent with the objective, while this outcome sets it.
- **Declined:** CP-2(8) is held by Contingency Plan (CP).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** an objective is owed to every tier wherever its systems run.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Application/API:** the surfaces tiered systems occupy, each measured against a published recovery time and point.
- **AI/ML System, OT/ICS Device:** named because they most often lack an objective, and OT downtime is a safety question.

**Security Impact:** Moderate, because backups and failover still exist without published objectives. What is lost is a defensible measure of whether they are fast and current enough for the mission.

#### RC-3.1.1: RTO/RPO Determination per Recovery Tier

**Description:** Derive a recovery time objective and a recovery point objective for each recovery tier from the outage consequence the Manage pillar's BIA established, and record both per tier in the CP as the reference the backup frequencies, replication windows, and failover designs are built against.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-2(3) (full) and CP-9 (partial) mappings. Set objectives per tier, since per-system figures are unmaintainable and the tier is the unit backup and failover designs use. Derive figures from outage consequence rather than current capability or mission criticality. Where the enterprise BIA has not reached a process, state the needed objective and its assumption for the BIA to confirm. Price a zero objective as a continuously replicated standby.

#### RC-3.1.2: RTO/RPO Validation against Actual Recovery Test Results

**Description:** Compare each tier's published objective against the elapsed time and data loss the restoration tests and disaster recovery exercises actually produced, and close the difference either with a funded engineering change or with a revised objective, recording which was chosen and who approved it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the verification side of the outcome's CP-2(3) (full) mapping. Every gap gets one of two dispositions, namely invest until the result meets the objective or lower the objective and accept the exposure through the Manage pillar's risk capabilities. Take measurements from Backup Recovery Testing and Disaster Recovery Capabilities. Propagate a revised figure back to backup frequencies, transfer windows, and the Backup/DR Posture Dashboard.

### RC-3.2: Backup Recovery Testing

**Description:** Job success tells the program that something was written, and an integrity check tells it that the something is readable. Neither establishes that an engineer holding only the written procedure can turn it back into a running system inside the tier's recovery time. Restore from real stored copies on a defined cycle against a sample drawn across all three backup workstreams, measuring the elapsed time and the data actually lost against that tier's objective. Count a restoration that succeeded because someone improvised around a missing procedure step as a failed test, since recording it as a pass is how a program arrives at an outage holding a procedure nobody can follow.

**NIST Control Mapping:**

- **CP-9(2) (full):** Backup Health and Operations Monitoring reserved this enhancement for this outcome, whose sampled restoration inside contingency plan testing matches it element for element. A checksum proves a copy is readable, while this outcome proves a system can be restored.
- **CP-4 (partial):** one of three slices divided by test method, with this outcome covering component-level restoration and Disaster Recovery Capabilities holding the other two. The three are tracked jointly.
- **Declined:** CP-4(1) and CP-4(2) are held by Disaster Recovery Capabilities. CP-10 is declined because Contingency Plan (CP) and System Restoration and Reconstitution hold it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a restoration is proved against the stored copy wherever it was written.
- **Cyber-Physical System (OT/ICS):** the narrower case, since OT restorations use spare hardware or an agreed window, an exception the validation activity records.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the surfaces a sampled restoration is performed and measured against.
- **Identity Platform:** a restoration that depends on the identity platform must include it in scope.
- **AI/ML System:** model artifacts and serving stack are restored on the same terms, since they are least often rehearsed.
- **OT/ICS Device:** included on the narrower terms the Deployment Type records.

**Security Impact:** Moderate, since integrity verification already confirms the copies are readable. What remains unproven without this outcome is whether an engineer can restore them within the tier's recovery time.

#### RC-3.2.1: Recovery Testing Strategy

**Description:** Define which systems are restore-tested, on what cadence, from which copy population, and against what success criterion, rotating the sample so every tier and all three workstreams are reached across a full cycle, and record the schedule in the CP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the scoping and cadence dimension of the outcome's CP-4 (partial) mapping. Design the sample so it rotates across the estate rather than repeating the easiest database. State the success criterion in advance in elapsed time to service and data lost. Include prerequisites such as the identity platform, key management service, and network path in the test's scope.

#### RC-3.2.2: Recovery Procedure Validation

**Description:** Execute the sampled restoration using only the written procedure, record the elapsed time and the data lost against the tier's objectives, and raise every improvised step as a defect against the procedure rather than repairing it in the moment and moving on.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CP-9(2) (full) mapping and the execution half of its CP-4 (partial) mapping. Have someone other than the procedure's author perform the restoration. Restore into an isolated environment and compare against the original. Hand results to RTO/RPO Validation against Actual Recovery Test Results as measurements, with OT restorations run on spare hardware or in an agreed window.

### RC-3.3: Disaster Recovery Capabilities

**Description:** Bringing one system back from a copy and standing the mission back up somewhere else are different problems, and only the second is answered by a disaster recovery capability. Prove that the secondary instance Alternate Site and Telecommunications Readiness maintains for each mission-critical system can be activated without losing information or interrupting operations. Exercise that activation on a graduated cycle, with a discussion-based walkthrough of the CP run cheaply and often and a full-scale system-and-site exercise run less often at far higher cost. Each exercise produces a list of things that do not work, and its value is realized only when each of them is driven to a tracked change in a procedure, an architecture, or the CP.

**NIST Control Mapping:**

- **CP-4 (partial):** a three-way split by test method, with this outcome holding the full-scale and discussion-based slices. Backup Recovery Testing holds the component-level slice, and the three are tracked jointly.
- **CP-4(1) (full):** coordinating contingency plan testing with related plan owners, which pairs with the Response focus area's IR-3(2) claim. CP-2(1) covers coordination during plan development, while testing is run here.
- **CP-4(2) (full):** testing the plan at the alternate processing site, which Alternate Site and Telecommunications Readiness establishes.
- **CP-9(6) (partial):** claimed on the reservation Backup Immutability and Redundancy recorded. The exercise demonstrates that the standby activates without loss or disruption, and Alternate Site and Telecommunications Readiness maintains it.
- **CP-4(4) (full):** the full-scale exercise fails over, operates from the secondary, and fails back to a known state, which is the full recovery and reconstitution the enhancement tests.
- **Declined:** CP-4(3) and CP-4(5) describe automated testing and fault injection this human-led exercise does not build, the same ground on which the Response focus area declined IR-3(1). CP-10 is held by Contingency Plan (CP) and System Restoration and Reconstitution.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a separate secondary and the exercise that activates it apply to every mission-critical system.
- **Cyber-Physical System (OT/ICS):** exercised in simulator or discussion form rather than live failover.
- **Air-Gapped/Isolated:** the secondary is a second accredited facility, making this the costliest and most deferred exercise.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Application/API:** cited at the bare category because a standby reproduces those surfaces whole.
- **Directory/Platform Core Infrastructure:** the secondary stands up the directory and platform core, not every identity service.
- **Industrial Controller/SCADA:** reached in simulator or discussion form rather than live failover.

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

**Supplemental Guidance:** This activity carries the outcome's CP-4 (partial), CP-4(1) (full), CP-4(2) (full), and CP-4(4) (full) mappings and its CP-9(6) (partial) mapping for demonstrating activation. Include failback, the half most often cut and most often failing. Run the exercise from the alternate site with the people who would staff it, which surfaces badge, image, and license problems. Include incident response and external providers, and exercise control systems in simulator or discussion form.

#### RC-3.3.2: CP Tabletop Exercise Facilitation

**Description:** Facilitate a discussion-based walkthrough of the CP against a realistic disruption scenario, without failing over any live system, that exercises who holds authority to declare activation, the order in which systems and sites are restored, and the handoffs and communication paths between roles, and record every decision the group could not reach as a finding.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries one of the outcome's two locally-held CP-4 (partial) slices, namely the discussion-based method. Run it often and cheaply between full-scale exercises, following the graduated pattern of NIST SP 800-84. Work the scenario against the CP itself, testing activation authority, recovery order, and handoffs. CP-4(1) is held by Full-Scale Disaster Recovery/Failover Exercise, and control systems are walked through in discussion form.

#### RC-3.3.3: DR Exercise Findings Remediation and Plan Update

**Description:** Log every defect either exercise exposed against the procedure, architecture element, or CP section responsible for it, assign an owner and a due date to each, and close them before that exercise's next cycle rather than carrying them forward as known limitations.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-corrective-action clause of the outcome's CP-4 (partial) mapping. It stays separate from the Response focus area's Exercise Findings and Plan Update Tracking, since the two feed different plans and owners. Route each finding by what it changes, such as a missed objective to RTO/RPO Validation against Actual Recovery Test Results. Close findings before the next exercise.

### RC-3.4: Alternate Site and Telecommunications Readiness

**Description:** A recovery plan naming a site nobody has contracted for, walked through, or provisioned bandwidth to is a diagram rather than a capability. Designate the alternate storage, processing, and work sites the program would operate from, and put the agreements, equipment, replicated systems, access, and controls in place so each site can carry essential mission functions inside the tier's recovery time. Provision telecommunications to it over paths and providers that do not fail together with the primary. Verify that capacity, protection, and priority of service at the alternate are equivalent to the primary rather than nominally present, because the difference is discovered on the day it cannot be fixed.

**NIST Control Mapping:**

- **CP-2(2) (full):** capacity planning for processing, telecommunications, and environmental support, which spans both activities.
- **CP-9(6) (partial):** the replicated secondary instance staged at the alternate site is the standby the enhancement names. Disaster Recovery Capabilities demonstrates its activation.
- **CP-6 (full):** the alternate storage site and its agreements, taken on the reservation Backup Immutability and Redundancy recorded with CP-9(3) and CP-9(5).
- **CP-6(1) (full):** separation of the alternate storage site from the primary.
- **CP-6(2) (full):** configuring the storage site to meet the recovery objectives. CP-9(5) covers how fast copies arrive, while this covers serving them back in time.
- **CP-6(3) (full):** the accessibility analysis for the storage site and the mitigations against an area-wide disruption.
- **CP-7 (full):** the alternate processing site, its agreements, equipment, and controls equivalent to the primary's. The Protect pillar's controls apply at the alternate unchanged, closing the most common failover gap.
- **CP-7(1) (full):** separation of the alternate processing site from the primary.
- **CP-7(2) (full):** accessibility of the processing site under the disruptions that would make it necessary.
- **CP-7(3) (full):** priority-of-service provisions written into the site agreements.
- **CP-7(4) (full):** preparing the site to be used as the operational site rather than merely reserved.
- **CP-8 (full):** the alternate telecommunications service supporting essential mission and business functions.
- **CP-8(1) (full):** priority-of-service provisions in the telecommunications agreements.
- **CP-8(2) (full):** elimination of single points of failure across the paths.
- **CP-8(3) (full):** separation of the primary and alternate providers.
- **CP-8(4) (full):** the providers' own contingency plans, written into an agreement this outcome negotiates.
- **CP-8(5) (full):** a periodic circuit-level failover test, distinct from Disaster Recovery Capabilities' site-level exercise.
- **Declined:** CP-7(6), CP-2(6), and CP-2(7) are plan elements the Contingency Planning capability owns. PE-17 is declined because physical security belongs to the PSO and sits outside the SABER's scope.

**Deployment Type:**

- **Cloud:** the alternate is a second region in a separate failure and administrative domain, not a second availability zone.
- **On-Premises, Hybrid:** the alternate is a second facility with its own power, carriers, and administrative boundary.
- **Cyber-Physical System (OT/ICS):** the alternate is a backup control room or engineering workstation able to operate the process.
- **Air-Gapped/Isolated:** the alternate is a second accredited facility with no commercial carrier between the sites.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** the surfaces the alternate must carry for essential functions to actually run there.
- **Directory/Platform Core Infrastructure:** the site must stand up the directory and platform core that essential functions authenticate against.
- **Network Infrastructure:** the site needs the whole connectivity stack, not only the alternate circuit.
- **Managed Device (Laptop/Desktop):** Alternate Processing/Work Site Designation and Agreement's surface, for staged workstation images, licenses, and access.
- **Industrial Controller/SCADA:** the alternate control room or engineering workstation the process would run from.

**Security Impact:** Moderate, since its absence extends an outage whenever the primary site is lost, while restoration from offsite copies still provides partial compensating coverage.

#### RC-3.4.1: Alternate Processing/Work Site Designation and Agreement

**Description:** Select and contract the alternate storage, processing, and work sites with priority-of-service provisions and a stated activation window, stage the equipment, connectivity, capacity, access, and a replicated secondary instance of each mission-critical system the essential functions require so operations can begin there rather than be arranged there, analyze what would make the site unreachable during an area-wide event, and record the site and agreement arrangements in the CP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's CP-6, CP-6(1), CP-6(2), CP-6(3), CP-7, CP-7(1), CP-7(2), CP-7(3), and CP-7(4) (full) mappings, its CP-9(6) (partial) mapping, and the processing and environmental portion of its CP-2(2) mapping. Judge separation by shared failure domains, such as power grid, carrier footprint, provider control plane, and administrative credentials. Match site readiness to the recovery time objective, and raise any mismatch with the AO. Stage images, licenses, and credentials that work when the primary identity platform is down.

#### RC-3.4.2: Alternate Telecommunications Service Agreement and Redundancy

**Description:** Contract an alternate telecommunications service sized for the essential functions, confirm that its physical path, carrier, and building entry share no failure domain with the primary, require both providers to hold their own contingency plans, fail production traffic onto it on a defined cycle to prove it carries the load, and record the agreement and circuit arrangements in the CP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Long-term (6+ months)

**Supplemental Guidance:** This activity carries the outcome's CP-8, CP-8(1), CP-8(2), CP-8(3), CP-8(4), and CP-8(5) mappings and the telecommunications portion of its CP-2(2) mapping. Verify path diversity against circuit and facility records rather than the order form, and re-verify after provider changes. Write priority-of-service into contracts and enroll in national priority programs in advance. In an air-gapped enclave, the obligation covers transport between facilities, or media courier where none exists.

### RC-3.5: Manual/Fail-Safe Operational Fallback Readiness

**Description:** Some disruptions have no failover to invoke, such as when the alternate site is down as well, the automation itself is the fault, or the safest state for a physical process is a person at the panel. Document how each critical mission process runs without the systems that normally carry it, and train the people who would have to run it that way. Settle in advance the conditions that trigger the fallback and the role authorized to call it. Degraded operation nobody has practiced is only a paragraph in a plan, and the moment it is needed is the worst available moment to find out which steps were never written down.

**NIST Control Mapping:**

- **CP-2(5) (full):** continuing essential functions until full restoration is exactly what manual and degraded-mode operation provides. The plan section describing it belongs with the CP.
- **CP-3 (full):** role-based contingency training on assignment, on system change, and at a defined frequency, with content reviewed on its own cycle.
- **CP-3(1) (full):** the simulated events the degraded-mode drills supply.
- **Declined:** CP-3(2) concerns realism mechanisms for a constructed training environment, while these drills use the real procedures. IR-4(3) stays with the Response focus area's Human-in-the-Loop Containment, which owns the isolation decision while this outcome owns the operator's procedure. CP-13 is held by the Identity focus area's Emergency Access.

**Deployment Type:**

- **Cloud:** a cloud-hosted application outage is answered by a process fallback the program cannot fail over itself.
- **On-Premises, Hybrid, Air-Gapped/Isolated:** every critical process carried by a system that can be lost needs a practiced way to run without it.
- **Cyber-Physical System (OT/ICS):** the case with a safety dimension, where the safest state is sometimes a person at the panel.

**Affected Components:**

- **Compute:** a fallback is invoked by the loss of any compute form carrying the process.
- **First-Party/Custom Application Code, Self-Hosted Third-Party Application (COTS):** a manual procedure substitutes for the mission application itself, not the code around it.
- **Managed Device (Laptop/Desktop):** the workstation that hand-captured inputs and substitute approvals stand in for.
- **Industrial Controller/SCADA:** the process equipment an operator runs by hand, with degraded mode defined jointly with operations.

**Security Impact:** Moderate, because failover and restoration cover most disruptions. That leaves this outcome the gap where they are themselves unavailable or are the fault.

#### RC-3.5.1: Manual Operational Procedure Documentation

**Description:** Write the procedure that carries each mission-critical process without its supporting systems, naming the inputs to be captured by hand, the approvals that substitute for automated ones, the limits of what can be done in that mode, and the reconciliation that returns the manual record to the system when it comes back, and record the procedures in the CP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the documentation half of the outcome's CP-2(5) (full) mapping. Include reconciliation on return, so hand-recorded transactions rejoin the system of record. State how long each mode can be sustained. Have the people who perform the work author the procedure, keep it reachable while systems are down, and define physical-process modes jointly with the operations authority.

#### RC-3.5.2: Fail-Safe/Degraded-Mode Operational Training and Drills

**Description:** Train every person holding a contingency role in the manual and degraded-mode procedures within a defined period of taking that role, refresh the training on the program's cycle and whenever the procedure or the underlying system changes, and run drills that exercise the procedures under simulated disruption conditions.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-3 (full) and CP-3(1) (full) mappings. Train people within a defined period of assuming a role rather than at the next annual cycle. Draw drill scenarios from disruptions the program has seen or credibly faces, and review content after each drill or real activation. In control-system environments, run drills under the operations authority in an agreed window or on a simulator.

#### RC-3.5.3: Fallback Trigger Criteria and Activation Authority Definition

**Description:** Fix the observable conditions that place a process into its manual or degraded mode, name the role authorized to declare the fallback and the role authorized to end it, and record both in the CP so that the decision is not improvised by whoever noticed the outage first.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the activation half of the outcome's CP-2(5) (full) mapping. Write criteria as observable conditions, such as an outage exceeding a stated duration. Name the authority to return to normal operations, since resuming too early can re-enter the fault. For a security incident, state which Response focus area severity levels invoke a fallback, and for a physical process, assign authority to the operations authority.

### RC-3.6: System Restoration and Reconstitution

**Description:** Every other outcome in this focus area prepares for a recovery, and this one performs it. Where the disruption is a security incident, wait for Pre-Restoration Clean-State Verification to release the source. Then restore the affected systems in the order the CP assigns their recovery tiers, and bring transaction-based services back to their latest consistent point. Before handing any system back to its mission owner, confirm it matches the known state the CP defines, with its controls enabled, its configuration on baseline, and its data reconciled. A system returned to service without that check can carry a missing control or a silent data gap into production for weeks.

**NIST Control Mapping:**

- **CP-10 (partial):** recovery and reconstitution to a known state, performed against a real disruption. Contingency Plan (CP) holds the plan content that defines the known state and the restoration sequence.
- **CP-10(2) (partial):** the recovery half, replaying captured transaction logs onto the restored service. Automated Backup for Supported Services holds the capture half.
- **Declined:** CP-10(4) is held by the Artificial Intelligence and Application focus areas for component-level restoration, and CP-10(6) describes component protection this outcome does not build. IR-4 stays with the Response focus area, whose Recovery and Return-to-Operations Validation gates this outcome's start.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** restoration runs wherever a protected system can be lost.
- **Cyber-Physical System (OT/ICS):** controller and configuration restores run inside the window OT Backup Restoration Coordination with Plant Operations agreed.

**Affected Components:**

- **Compute, Application/API:** the systems and mission applications restored and returned to service.
- **Storage/Database:** the data stores restored and reconciled, including transaction-based databases.
- **Industrial Controller/SCADA:** the controllers and engineering configurations restored under the operations authority.

**Security Impact:** High, because the backups, tests, and plans the rest of this focus area builds return nothing to the mission until a restoration actually runs and is validated.

#### RC-3.6.1: Prioritized System Restoration

**Description:** Restore each affected system from the source the CP designates, which for a security incident is the one Pre-Restoration Clean-State Verification released, in the order the CP assigns its recovery tier, and record each restoration's start and completion against its recovery time objective.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the recovery half of the outcome's CP-10 (partial) mapping. After a security incident, do not start until the Response focus area's gate releases the source, since restoring in parallel with eradication can return the intrusion to production. A missed recovery time objective is a finding for the next CP revision, not only an incident note.

#### RC-3.6.2: Reconstitution Validation and Return to Service

**Description:** Validate each restored system against the known state the CP defines, confirming its security controls are enabled, its configuration matches the approved baseline, and its data is reconciled to the recovery point, then record the return-to-service decision and the role that made it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the reconstitution half of the outcome's CP-10 (partial) mapping. Check the controls a restore most often drops, such as audit forwarding, endpoint agents, and account restrictions applied after the backup was taken. Hand control-system segments back jointly with the operations authority.

#### RC-3.6.3: Transaction-Level Recovery

**Description:** Bring each transaction-based service to the latest consistent point its captured transaction logs support by replaying them onto the restored database, and reconcile any transactions committed after that point against their source records.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CP-10(2) (partial) mapping. Practice the replay during Backup Recovery Testing, since a log chain with a gap is usually found during the first real recovery. Record any transactions that cannot be reconciled for the mission owner to resolve.

## RC-4: Contingency Planning

A determination nobody can find during an outage was not really made. The three capabilities before this one have produced a great many of them, such as what gets copied and how often, how those copies are kept beyond an adversary's reach, and what recovery time and recovery point each tier is owed. They also settled which procedures were tested and what they achieved, where the alternate site and its circuits are, and how the mission runs by hand when nothing fails over. This capability gathers that record into the contingency plan (CP), the document an operator works from during a disruption and an assessor reads afterward. It keeps the plan current through approval, distribution, and a revision cycle fed by every exercise, test, and change the focus area generates. Almost nothing is decided here for the first time. Instead, what the capability owns is the plan itself, the coordination with related plan owners and external providers a recovery depends on, and the restoration and reconstitution sequence no single sibling outcome was positioned to set.

### RC-4.1: Contingency Plan (CP)

**Description:** A disruption in progress is the worst available moment to discover that the restoration order was never agreed, that the contingency contact list predates two reorganizations, or that the alternate site agreement never says who declares it activated. Author the contingency plan (CP) as the Recovery focus area's governing plan-type deliverable, consolidating the essential mission functions and their critical assets, the recovery objectives and restoration priorities per tier, the contingency roles and their contact information, the coverage baseline and backup policy standard, and the tested restoration procedures and manual fallbacks with the conditions that trigger them. The CP also covers the alternate storage, processing, and telecommunications arrangements and the terms for transferring functions to them, the coordination with related plans and external service providers, the terms for sharing contingency information with an external party during a disruption, and the circumstances under which the program would not return to the primary site at all. Approve it, distribute it to the contingency personnel and organizational elements it names, hold it under the marking and access restriction its content requires, and revise it as the determinations feeding it change, since it is where every outcome in this focus area records its figures, schedules, and procedures.

**NIST Control Mapping:**

- **CP-1 (partial):** this outcome holds the partial slice of contingency-specific procedures, while the family-level policy sits with the Manage pillar's Security Policy Framework. CP-1 has no enhancements in Rev 5.
- **CP-2 (full):** the five activities below perform the base's clauses end to end, and the plan consolidates the determinations sibling outcomes record. Sibling outcomes hold CP-2(2), CP-2(3), and CP-2(5), which add elements without weakening the base claim. Here, CP-2a.3 and CP-2a.6 are decided directly. CP-2c marks the boundary with the IRP, which governs response to an adversary while the CP governs restoration of the mission.
- **CP-2(1) (full):** coordination during plan development is claimed here, while Disaster Recovery Capabilities holds CP-4(1) for testing coordination.
- **CP-2(6) (full), CP-2(7) (full):** the plan elements for transfer to the alternate sites and coordination with external providers, reserved here by Alternate Site and Telecommunications Readiness. CP-2(6) covers continuity by moving to alternate sites, unlike the broader CP-2(5).
- **CP-2(8) (full):** claimed for identifying critical assets in the plan, closing the deferral the Response focus area and this focus area's earlier outcomes recorded. Assets are read from the shared register and the Manage pillar's Business Impact Analysis (BIA) rather than rated again.
- **CP-7(6) (full):** planning for circumstances that preclude return to the primary site, reserved here by Alternate Site and Telecommunications Readiness and often missing outright.
- **CP-10 (partial):** the plan content, defining the known state, the restoration sequence, and the reconstitution steps. System Restoration and Reconstitution performs them.
- **Declined:** CP-10(4) is held by the Artificial Intelligence and Application focus areas for component-level restoration. CP-10(2) is held by Automated Backup for Supported Services and System Restoration and Reconstitution, and CP-10(6) describes an implemented mechanism this plan does not build. The nearest work to CP-10(6) is Backup Data Protection's CP-9 enhancements. CP-10(1), CP-10(3), and CP-10(5) were withdrawn in Rev 5.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the plan covers whatever the coverage baseline named, wherever the estate operates.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the OT fallback procedures and air-gapped alternate facility exist in the plan for these environments.

**Affected Components:**

- **Compute, Storage/Database, Identity Platform, Network Infrastructure, Device/Workstation, Application/API:** every component class carries a recovery objective, restoration priority, and procedure in the plan.
- **AI/ML System:** trained models and dataset snapshots have their own restoration priority.
- **OT/ICS Device:** the manual fallback procedures and plant operations authority exist in the plan for this class.

**Security Impact:** Moderate, since the backup, replication, and failover mechanisms it consolidates are built and rated in this focus area's other outcomes. What is lost without it is an agreed restoration order and contact path during the disruption, the same reasoning that rates the Response focus area's Incident Response Plan (IRP) Moderate.

#### RC-4.1.1: CP Development and Authoring

**Description:** Consolidate into a single contingency plan what the focus area's other capabilities produced, namely the coverage baseline, recovery objectives and restoration priorities, critical assets and the essential functions they support, tested restoration procedures, manual fallbacks, and alternate site, telecommunications, and external provider arrangements, along with the known-state definition and reconstitution criteria that validate a restored system before it returns to normal operations and the circumstances under which the program would not return to the primary site at all, and mark, store, and restrict access to it at the level its content requires.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the plan-development clauses of the outcome's CP-2 (full) mapping, namely CP-2a.1, CP-2a.2, CP-2a.4, CP-2a.5, CP-2c, and CP-2h. It also carries the outcome's CP-2(1), CP-2(6), CP-2(7), CP-2(8), and CP-7(6) (full) mappings, its CP-10 (partial) mapping, and the procedures half of its CP-1 (partial) mapping. Under CP-2(1), coordinate with related plan owners, the alternate site operator, plant operations, and external providers while writing. Settle restoration order with mission owners in advance, and protect the plan as sensitive.

#### RC-4.1.2: CP Review and Approval

**Description:** Circulate the drafted CP to the stakeholders who would have to execute it, secure formal approval from the accountable authority, and put a current copy in the hands of every person, organizational element, and external party the plan assumes will act on it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries CP-2a.7 and CP-2b of the outcome's mapping and the dissemination clause of its CP-1 (partial) mapping. Distribute after approval, giving the alternate site operator, telecommunications provider, and plant operations the portions that name them. Keep copies reachable while systems are down. Approval also fixes the review frequency CP Periodic Review and Revision follows.

#### RC-4.1.3: CP Periodic Review and Revision

**Description:** Revisit the CP on the cadence its approval fixed, revise it for changes to the organization, the systems it covers, or the environment of operation and for problems encountered during its execution or testing, and communicate each revision to everyone holding a copy.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries CP-2d through CP-2g of the outcome's mapping and the review clause of its CP-1 (partial) mapping, superseding the One-Time issuance. Notify every holder of a revision, so stale copies do not circulate. Route lessons into Recovery Testing Strategy and the training drills as well as the plan text. Annual review is the floor, and exercise findings, validation gaps, and new systems drive most revisions.

#### RC-4.1.4: Contingency Roster and Contact Information

**Description:** Name the recovery coordinator, the disaster recovery execution team, the alternate site and telecommunications liaisons, and the plant operations authority for any control-system segment, along with contact information that reaches each of them outside business hours and a backup for any role a single point of failure would otherwise leave unfilled, and record the roster in the CP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the CP-2a.3 clause of the outcome's CP-2 (full) mapping. It names who fills the contingency roles that the training and fallback activities define. Keep contacts reachable without the identity platform, and name a backup for every role.

#### RC-4.1.5: Contingency Information Sharing and Disclosure Procedures

**Description:** Determine what contingency-plan information may be shared with a mutual aid partner, another agency, or an external service provider during an active disruption, at what classification or handling restriction, and who is authorized to release it, consistent with the program's legal and regulatory disclosure obligations, and record the determination in the CP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the CP-2a.6 clause of the outcome's CP-2 (full) mapping. Decide with program counsel and the PSO, since external disclosure is a classification and legal question first. It sets the disclosure boundary for plan content and event information, not the provider relationships CP Development and Authoring covers. For a reportable incident, defer to the Response focus area's external notification procedures.
