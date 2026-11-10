# DA: Data

Data ensures that sensitive information is protected at rest, in transit, and in use, and it is the asset every other Protect domain ultimately exists to defend. Since identity, endpoint, network, application, and model controls all serve in the end to prevent unauthorized access to or disclosure of information, this domain underwrites the rest of the pillar. Its scope covers three areas, namely data awareness and classification, data encryption, and cryptographic management. First, awareness work establishes discovery, labeling, and classification, along with provenance and lineage verification, data loss prevention, data rights management, and media protection. Second, encryption applies classification-tied, transport, and at-rest protection, and it records the customer-managed-key decisions that determine who controls the keys. Third, cryptographic management provides the supporting infrastructure, including FIPS-validated modules, key and certificate lifecycle automation, hardware security modules, and secrets vault access, hardening, and monitoring, all governed by a key management plan.

## DA-1: Data Awareness and Classification

Every other part of this domain applies a rule to a piece of data, and none of those rules can be applied selectively until the program knows what it holds, where that data sits, and what handling each class requires. This capability produces that knowledge and then puts it to use. Discovery and labeling assign the classification attributes, while attribute-based enforcement and rights management resolve access and release decisions against them. Provenance verification establishes what a record is before it is trusted, and threat detection and loss prevention watch the query and egress paths by which data is reached and removed. Additionally, de-identification and disclosure review govern the datasets the program releases or shares outside its control, and the media procedures govern the copy that leaves on a physical article rather than over a network. The Data Management Plan (DMP) is where the retention, disposition, minimization, and policy determinations these outcomes make are consolidated into one governing artifact.

### DA-1.1: Data Discovery, Labeling, and Classification

**Description:** Data the program cannot locate cannot be protected at the grain its sensitivity requires, and an unlabeled record is handled at whatever level its store happens to provide. Deploy discovery scanning across the program's file, object, and endpoint storage to find where sensitive information actually resides, then label what it finds according to the program's information-type definitions. Additionally, enable the native classification features of the database platforms so that column- and field-level sensitivity is recorded where the structured data lives. Every classification-driven control downstream reads these labels, and the Artificial Intelligence domain's Scoping, Requirements, and Design capability inherits this outcome rather than restating it, since a model trained on mislabeled data carries the wrong handling requirements for the rest of its service life.

**NIST Control Mapping:**

- **CM-12 (partial):** the only claim of the control in the framework, for identifying and documenting where the program's sensitive information resides and which components process and store it. It is partial because the control also obliges documenting changes to those locations over time, which the DMP's retention and disposition schedule and the domain's own inventory practices carry alongside this outcome.
- **CM-12(1) (full):** the enhancement asks for automated tools that identify information on system components, and the two activities here are exactly that tooling across unstructured and structured stores. Nothing in the enhancement's language is left to another outcome.
- **AC-16 (partial):** provides the means to associate classification attributes with information in storage. This base claim does not reopen any existing one. AC-16(3) is held by the Artificial Intelligence domain's Retrieval-Augmented Generation (RAG) and Vector Store Security for system-maintained attribute associations across an embedding transformation. AC-16(7) and AC-16(10) are held by the sibling Attribute-Based Data and Application Access Enforcement (ABAC) for the schema those attributes are drawn from.
- **AC-16(1) (partial):** associates those attributes dynamically as data is created, ingested, or changed rather than only during a scheduled sweep.
- **Declined:** RA-2 is deliberately not claimed, because categorizing the system and its information types at the impact level is the Manage pillar's Security Categorization. This outcome consumes those information-type definitions to label instances of data rather than issuing the categorization itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** discovery and labeling apply to whatever file, object, endpoint, and database stores the program operates, wherever those stores sit.
- **Cyber-Physical System (OT/ICS):** omitted. Control-system process data reaches conventional stores through the historian and transfer paths the Network and Environment domain governs, and it is labeled there rather than by a scanner deployed onto a controller.

**Affected Components:**

- **Object/File Storage, Self-Hosted Third-Party Application (COTS), Managed Device (Laptop/Desktop):** reached by the discovery scan, which sweeps the program's file, object, collaboration-platform, and endpoint stores.
- **Database Service, Analytics/Warehouse Service:** reached only by the structured-data activity, where the sensitivity attribute attaches to a column definition rather than to a file. The field is the union of the two activities rather than their intersection.

**Security Impact:** High

#### DA-1.1.1: Data Discovery and Classification

**Description:** Deploy discovery scanning across the program's file shares, object storage, collaboration platforms, and endpoints, and apply the program's classification labels to the sensitive information those scans locate.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's CM-12, CM-12(1), and AC-16(1) mappings. It is tagged Automate because the scanner assigns labels at a scale and cadence that no manual review of a file estate reaches.

The first full pass is the expensive one, and its findings are usually wrong at the margins. Thus, the pattern that survives is to run it in report-only mode, tune the detection patterns against what it returns, and only then let it write labels, since a store mislabeled at scale is harder to recover from than one not yet labeled.

Where a store's owner is unknown, the label cannot be adjudicated. As a result, the ownership records the Device and Infrastructure domain maintains are a practical prerequisite rather than an unrelated concern.

#### DA-1.1.2: Database Classification and Integration

**Description:** Enable the native sensitivity-classification features of the program's database and data-warehouse platforms, and feed the column- and field-level labels they produce into the same classification inventory the discovery scanner writes to.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-16 (partial) mapping for structured data, where the attribute attaches to a column definition rather than to a file.

It is Level 2 because the sibling activity meets the mandatory discovery floor, while the value here is granularity. A table classified as a whole forces the strictest column's handling onto every column in it, which drives users toward the unmanaged extracts this capability then has to find.

The integration half is what makes the activity worth doing, since a label held only inside a database engine is invisible to the DLP, rights-management, and access-policy tooling that needs to act on it.

### DA-1.2: Attribute-Based Data and Application Access Enforcement (ABAC)

**Description:** Role membership alone cannot express a rule such as permitting cleared personnel on managed devices to read a specific program's controlled data, and that is the class of rule classification labels exist to support. Stand up the attribute and policy schema, the decision point that evaluates it, and the enforcement points that consult that decision point on the program's data and application access paths, so that an access request resolves against subject, resource, and environmental attributes instead of a static entitlement. Then test real classification-to-attribute cases against the deployed policy before it governs live access. In a classified environment, extend the same decision point to clearance, compartment, and need-to-know attributes and to the flows between compartments.

**NIST Control Mapping:**

- **AC-3(13) (partial):** the second half of the joint claim the Identity domain's Adaptive, Risk-Based Access Control opened. That outcome holds the identity-layer, access-time slice itself, while its guidance expressly reserves attribute-based enforcement at the data and application layers for this outcome. The two are tracked together, and neither is independently sufficient.
- **AC-3(3) (partial):** the only claim of the enhancement in the framework, for the non-discretionary classification and compartment rule Compartment Separation and Flow Enforcement applies, which no user or data owner can override. It is partial because it reaches the data and application access paths this outcome's enforcement points sit on rather than every object on the system.
- **AC-4(1) (partial):** uses the security attributes associated with information, its source, and its destination to enforce flow control between compartments and programs inside a single classification level. This slice is disjoint from the cross-domain flow enhancements Cross Domain Solution (CDS) Transfer Procedures claims for movement between classification levels.
- **AC-16(7) (partial):** the consistent interpretation of those attributes across a distributed decision point and its enforcement points. The failure mode the enhancement exists to address is two enforcement points reading the same clearance attribute differently.
- **AC-16(10) (partial):** the capability to define and change the types and values of attributes available for association, which is what the schema activity produces.
- **AC-24 (partial), AC-24(1) (partial):** the only claims of that control in the framework, for the mechanism that applies an access control decision to each request before enforcement and for the transmission of the resulting authorization information to the components that enforce it. This decision-then-enforce split is the architecture this outcome is, and no other framework outcome describes it.
- **AC-21 (partial):** the only claim of the control in the framework, for the mechanism that checks a sharing partner's clearance, compartment, and need-to-know attributes against the information's labels before the share proceeds. It is partial because it covers sharing inside the program's own systems, while a partner's access outside them is verified through the PSO's channels rather than this decision point.
- **Declined:** AC-16 at the base is held by Data Discovery, Labeling, and Classification for associating attributes with information. AC-16(3) is held by the Artificial Intelligence domain's Retrieval-Augmented Generation (RAG) and Vector Store Security, which consumes this outcome's schema and decision point rather than duplicating them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a decision point and its enforcement points are stood up wherever the program's data and application access paths run, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** omitted. Control-system access is governed by the zone and conduit boundaries the Network and Environment domain defines rather than by a request-time policy engine.

**Affected Components:**

- **First-Party/Custom Application Code, API/Interface Contract:** the application entry points and API gateways the enforcement points are integrated into.
- **Database Service, Object/File Storage:** the data access layers an enforcement point sits in front of, so that no path reaches a protected resource without a decision.
- **Directory/Platform Core Infrastructure:** the source of the subject attributes policies evaluate, read from the Identity domain's authoritative stores rather than maintained here. A policy referencing an attribute with no authoritative source is the most common way an ABAC deployment silently degrades into a permissive default.

**Security Impact:** High

#### DA-1.2.1: Attribute and Policy Schema Definition

**Description:** Define the subject, resource, action, and environmental attributes the program's access policies may reference, fix each attribute's permitted values and authoritative source, and document the schema and its change process in the DMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-16(10) and AC-16(7) mappings. Naming an authoritative source per attribute is what makes consistent interpretation achievable rather than aspirational.

Attributes are worth constraining to those the program can actually populate and keep current. A schema that admits a citizenship or program-access attribute no system maintains produces policies that evaluate against stale values and fail in the permissive direction.

The schema is versioned and its change process stated here because a policy set written against one vocabulary cannot be reasoned about after the vocabulary shifts underneath it.

#### DA-1.2.2: Policy Decision Point/Policy Engine Deployment

**Description:** Deploy the policy decision point that evaluates access requests against the attribute schema, and configure it to return an explicit allow or deny decision, with any accompanying obligations, for every request routed to it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-24 (partial) mapping. Availability and latency are the design constraints that decide whether the deployment holds, because an engine consulted on every data read becomes a dependency of every application that consults it. The failure behavior also has to be chosen deliberately, because failing closed denies access during an engine outage, while failing open makes the outage indistinguishable from an unprotected system.

Decision logging is configured at deployment rather than added later. An ABAC deployment whose decisions are not recorded cannot answer why a specific access was permitted, which is the first question an assessor or an incident asks.

#### DA-1.2.3: Policy Enforcement Point Integration at Data and Application Access Paths

**Description:** Integrate enforcement points into the program's application entry points, API gateways, and data access layers so that every path reaching a protected resource consults the policy decision point before data is returned.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(13) and AC-24(1) mappings. It is tagged Automate because the integrated component executes enforcement on every request rather than a reviewer approving access.

Coverage is the whole control here, because a single path that reaches the data without consulting the decision point makes the policy advisory for anyone who finds it. Typically, that path is a service account holding direct database credentials or a reporting tool connected outside the application tier, which is why enumerating the access paths precedes integrating them.

Application and data enforcement points are integrated as one effort rather than sequentially, since the paths cross. An application-only deployment moves determined access to the data tier rather than preventing it.

#### DA-1.2.4: Classification-to-Attribute Mapping and Policy Testing

**Description:** Map each classification label the discovery outcome assigns to the resource attributes the policy schema defines, and test the resulting policies against known allow and deny cases before they take effect.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Automate for the policy-as-code test suite that runs against a policy change rather than for the mapping decision itself. It is event-driven because the trigger is a change to the policy set, the schema, or the classification scheme rather than a calendar.

Deny cases are the ones worth writing first. A policy set is typically validated by confirming that authorized users still work, and that check passes just as readily when the policy grants everyone access.

Testing runs against the deployed decision point rather than a local evaluator, because the discrepancy that matters is between the policy as written and the attributes the engine can actually resolve at request time.

#### DA-1.2.5: Clearance, Compartment, and Need-to-Know Attribute Integration

**Description:** Integrate each user's clearance level, compartment and program accesses, and need-to-know determinations from their authoritative records as subject attributes the policy decision point evaluates, and withdraw an attribute as soon as the record withdraws the access it represents.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's AC-3(13) (partial) mapping. The authoritative records are the clearance and access records the PSO maintains. Here, the PSO is the Special Security Officer for sensitive compartmented information and the program's security officer for a special access program. The SABER consumes these records rather than managing them, since personnel security is outside its scope. It is Level 2 because AC-3(13) sits outside the system baselines. However, it is mandatory wherever the program holds sensitive compartmented information or special access program data, since compartment separation is the requirement those authorities impose.

Withdrawal latency is the measure that matters. A read-in revoked in the access record but still present as an attribute for a day is a day of access the program can no longer justify. Therefore, the integration is event-driven from the source rather than synchronized on a schedule.

#### DA-1.2.6: Compartment Separation and Flow Enforcement

**Description:** Enforce classification and compartment policy as a non-discretionary rule no user or data owner can override, and block or route for review any flow that would move information into a compartment, program, or classification its labels do not permit.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(3) (partial) and AC-4(1) (partial) mappings. This activity also carries the outcome's AC-21 (partial) mapping, since a share to a recipient whose attributes do not match the information's labels is one of the flows it blocks or routes for review. It is tagged Automate because the decision and enforcement points enforce the rule on every request rather than a reviewer. Movement between classification levels is not handled here, since it goes through the Network and Environment domain's Cross Domain Solution (CDS) Transfer Procedures, while this activity's job inside one classification level is to keep compartments and programs apart. It is Level 2 because AC-3(3) and AC-4(1) sit outside the system baselines. However, it is mandatory wherever the program holds sensitive compartmented information or special access program data, since compartment separation is the requirement those authorities impose.

Aggregation is the case a per-object rule misses, namely a set of individually releasable items that together reveal compartmented information. Where the program's classification guidance identifies such combinations, they are written into the policy rather than left to the judgment of whoever assembles the set.

### DA-1.3: Data Provenance and Lineage Verification

**Description:** A record's trustworthiness depends on where it came from and what happened to it in transit, and neither is recoverable after the fact unless it was captured at ingest. Establish origin tracking for every external and internal feed the program ingests, and capture provenance and transformation metadata as an append-only record the producing pipelines cannot rewrite. Then verify that record at the points where data is consumed, not only where it arrives. Other domains inherit this chain of custody rather than reconstruct it, including the Artificial Intelligence domain's Scoping, Requirements, and Design capability, since a substituted or poisoned training set is an origin problem before it is a model problem.

**NIST Control Mapping:**

- **SR-4 (partial):** the ingested-data slice of provenance, which SP 800-53 Rev 5 places within the control's scope alongside systems and components. The framework holds SR-4 (partial) in nine slices that are all tracked together. The Application domain holds SBOM Generation and Enrichment, Base Image Lineage Report, Build Provenance and Attestation (SLSA), and Trusted Registry ConMon Report, while the Artificial Intelligence domain holds AI-BOM Generation, Model Provenance and Integrity Verification, and Trusted Model Registry Source Validation. The Manage pillar's Hardware and Firmware Provenance Verification adds a hardware/firmware-scoped slice, and this outcome's own dataset slice completes the set. The Artificial Intelligence domain's Dataset Lineage and Version Control declined SR-4 on the express reasoning that a dataset slice would restate a Data domain dependency, and this outcome is that dependency rather than a competing claim.
- **SR-4(2) (partial):** tracing a record through the transformations between its origin and its use, split by subject from the base-image ancestry the Application domain holds under the same enhancement.
- **SR-4(3) (partial):** validating at consumption that a record is genuine and unaltered, split by subject from the model-artifact validation Model Provenance and Integrity Verification holds.
- **AU-9(3) (partial):** the cryptographic protection of the provenance record once written. It is a fourth disjoint slice of the enhancement against the identical threat, namely modification by someone holding administrative rights in the platform that produced the record, which access control alone does not answer. The first two slices are the Application domain's Approver and Reviewer Audit Log for code review and approval records and the Artificial Intelligence domain's Training Job Audit Logging for training-run records, which are tracked together. The third is the Operate pillar's Audit Log Integrity Protection, which holds the general claim over the centrally held records of every other source class. This outcome's slice is the provenance ledger specifically, protected at the point of capture rather than only after it reaches that central pipeline.
- **Declined:** AU-10(1) and AU-10(2) are deliberately not reopened. Dataset Lineage and Version Control holds the binding of a producing identity to produced data for the training-run case, and what is claimed here is the custody record itself rather than its non-repudiable attribution.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every feed the program ingests arrives with an origin worth capturing wherever the ingestion and processing pipelines run.
- **Cyber-Physical System (OT/ICS):** included because sensor and telemetry feeds are ingested data whose declared origin is exactly what an attacker with access to the field device substitutes.

**Affected Components:**

- **Object/File Storage, Database Service:** the stores holding both the ingested records and the append-only provenance metadata written about them.
- **First-Party/Custom Application Code:** the ingestion and processing pipelines that emit provenance metadata as a property of each step and check it at consumption.
- **AI/ML System:** a consumption point where the custody record is read before the data behind it is trusted for training or analysis.
- **Industrial Controller/SCADA:** the sensor and telemetry sources whose declared origin the ingestion register records.

**Security Impact:** Moderate, since a substituted or poisoned feed is a real integrity gap, but source authentication, transport encryption, and pipeline integrity controls elsewhere give partial coverage of the same path.

#### DA-1.3.1: Data Source/Origin Tracking

**Description:** Register every feed, dataset, and external source the program ingests along with its owner, transfer mechanism, and authorization basis, and reject ingestion from any source absent from that register.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4 (partial) mapping. It is tagged Automate for the enforced rejection at the ingestion path rather than for maintaining the register.

The register earns its keep by making an unexpected feed visible. Data arriving through a path nobody registered is the normal shape of both an unmanaged integration and a deliberate injection, and the two are indistinguishable until someone asks who owns the source.

The Artificial Intelligence domain's Training Data Source Validation and Trust Boundary Definition consumes this register and decides which registered origins an ML pipeline will additionally accept. That decision narrows this activity's output rather than making a second copy of it.

#### DA-1.3.2: Provenance Metadata Capture and Immutable Logging

**Description:** Capture origin, transfer, and transformation metadata at each ingestion and processing step, and write it to an append-only store the processing pipelines have no permission to modify or delete.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4(2) (partial) mapping. It is tagged Automate because the pipeline emits the metadata as a property of processing rather than an operator recording it.

Immutability is the substance of the activity rather than a storage preference. A provenance record the transforming pipeline can rewrite proves only what that pipeline currently asserts, which is worth nothing in precisely the case where the pipeline is what was compromised.

Retention of these records follows the DMP's disposition schedule, and the schedule for them is set long. Provenance is consulted during an investigation into something discovered much later than it happened.

#### DA-1.3.3: Provenance Verification at Consumption/Use Points

**Description:** Check the provenance record where data is read for analysis, training, or operational use, and block or flag any record whose chain of custody is missing, incomplete, or unverifiable.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-4(3) (partial) mapping and is tagged Automate for the check executed in the consumption path. It is what converts the preceding two activities from documentation into a control, since a custody record nothing ever reads constrains nobody.

Whether an unverifiable record blocks or flags is decided per consumption point and recorded in the DMP. Blocking an operational feed on a provenance gap has an availability cost that a training pipeline reading a historical corpus does not carry.

### DA-1.4: Database and Storage Threat Detection

**Description:** Attacks on data services rarely look like malware and instead look like queries, such as an account reading tables it has never touched, an export at a volume no report needs, or a connection from a network the service has never been reached from. Enable the threat detection capability the program's database and storage platforms provide, and tune it against the query and access patterns that indicate compromise or misuse for this program's data. Then define the workflow by which each finding is triaged and escalated. Scope stays on the data services themselves, so this outcome feeds the program's enterprise monitoring rather than duplicating it.

**NIST Control Mapping:**

- **SI-4 (partial):** an independent claim at the base scoped to the data-service layer. It is disjoint from the other base claims the framework enumerates at the resolution layer, the endpoint, the network, and the secrets-exposure surface, none of which observes what a query asks a database for. This outcome is the data-layer analogue of the network and endpoint detection outcomes and is deliberately not a restatement of them. The signal it acts on is the shape of data access rather than a process, a binary, or a packet.
- **SI-4(2) (partial):** the automated tools performing near-real-time analysis of data-service events, a second slice alongside the identity-platform monitoring that holds the same enhancement.
- **SI-4(5) (partial):** alerting on system-generated indications of compromise, a second slice alongside the OT/Legacy Passive Monitoring claim, split by the class of system generating the indication.
- **Declined:** IR-4 is deliberately not claimed, because the Operate pillar owns incident handling. The investigation activity here defines the triage and handoff that precedes it rather than the response itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the program's managed and self-managed data services are watched wherever it runs them, through native detection where the platform offers it and agent- or log-based detection where it does not.
- **Cyber-Physical System (OT/ICS):** omitted. Process historians and control-system data stores are monitored through the passive, protocol-aware mechanisms the Network and Environment domain fields rather than by a detection service attached to a managed database platform.

**Affected Components:**

- **Database Service, Object/File Storage:** the managed data platforms whose native threat detection this outcome enables and tunes against the program's own access patterns.
- **Virtual Machine/Server:** listed for the self-managed data services the deployment activity reaches with agent- or log-based detection rather than for the compute estate at large.

**Security Impact:** Moderate, since data-plane audit logging and the enterprise correlation surface still see anomalous query and access patterns when the platform-native detector is absent, though later and with less context.

#### DA-1.4.1: Threat Detection Tool Deployment for Data Services

**Description:** Enable the native threat detection service on each managed database and storage platform the program operates, and deploy equivalent agent-based or log-based detection for the self-managed data services those native services do not reach.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 and SI-4(2) mappings. It is tagged Automate because detection runs as a continuous property of the service rather than as a review someone performs against query logs.

The self-managed half is where coverage is actually lost, since a native service enabled with a checkbox on every managed instance leaves the legacy database on a virtual machine watched by nothing, even though that database is frequently the one holding the oldest and most sensitive data.

Enabling detection is separate from routing its findings, and the findings are forwarded to the program's central monitoring so that a data-service alert is correlatable with the identity and network events surrounding it.

#### DA-1.4.2: Anomalous Query/Access Pattern Alerting

**Description:** Tune the detection rules to alert on the access patterns that matter for this program's data, including bulk reads, unusual export volumes, privilege escalation against the data plane, and connections from unexpected principals or networks, and record the thresholds in the DMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4(5) (partial) mapping and is tagged Automate for the rule-driven alerting rather than for the tuning decision behind it.

Default rule sets are written for a generic tenant and alert on the wrong things in both directions. This is why a baseline period precedes enforcement of any volume-based threshold, since otherwise the analytics workload that legitimately reads whole tables nightly will generate the alert that trains everyone to ignore this source.

Thresholds go in the DMP rather than staying in the tool's configuration so that the program can state what it considers anomalous without an assessor having to read a vendor console.

#### DA-1.4.3: Threat Finding Investigation Workflow

**Description:** Define who triages each data-service threat finding, what evidence is collected before the finding is closed, and how a confirmed finding is escalated into the program's incident response process.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The workflow's value is in naming the data owner as a participant. The question that decides most data-service findings, namely whether this account had a business reason to read this data, is one no security analyst can answer alone.

Evidence is collected at triage rather than at escalation, since the query text and session context that make a finding interpretable age out of the platform's own logs on the vendor's retention schedule rather than the program's.

Escalation hands the confirmed finding to the Operate pillar's incident response process, which owns the response from that point and is not restated here.

### DA-1.5: Data Loss Prevention (DLP) and Monitoring

**Description:** Data leaves a program through mail, uploads, removable devices, and pasted text far more often than through a breached perimeter, and each of those paths goes unexamined unless something inspects content against the classification it carries. Define the detection patterns and enforcement actions that make up the program's DLP policy, and deploy them across the egress paths the program actually uses. Additionally, score the access behavior that precedes an exfiltration attempt, and present the resulting posture in a form the PMO ISSE and data owners can act on. Every enforcement decision here rests on the labels Data Discovery, Labeling, and Classification assigns.

**NIST Control Mapping:**

- **AC-4 (partial):** enforcing approved authorizations on information flow by the classification the content carries, a slice disjoint from the position-based flow enforcement the Network and Environment domain's Network Micro Segmentation, IT/OT Zone and Conduit Segmentation (IEC 62443), and Network Policy Verification hold under the same base. It is cited at the base because the enhancements addressing filters and data-type identifiers are written for cross-domain transfer, which is the Cross Domain Solution's subject rather than this outcome's.
- **SI-4(18) (partial):** the analysis of outbound content at the program's egress points, a second slice alongside DNS Advanced Protection's covert-channel claim at the resolution layer. The two are disjoint because a DLP engine reads the content of a session the DNS claim never observes.
- **AC-2(12) (partial):** the monitoring of accounts for atypical data-access usage that feeds the insider risk scoring. It is a second slice alongside the Identity domain's Emergency Access claim over break-glass account usage, split by the population and behavior monitored.
- **Declined:** PM-12 is deliberately not claimed, because the program's insider threat program and its enterprise behavioral layer are the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection. This outcome's analytics activity complements that outcome with a data-centric exfiltration-risk view rather than replacing it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the mail, upload, peripheral, and file-transfer paths this outcome inspects exist in each of these environments, an isolated enclave's internal egress paths included.
- **Cyber-Physical System (OT/ICS):** omitted. Content inspection presumes documents, mail, and file transfers rather than process telemetry, and the removable-media path onto a controller is governed by the sibling Media Protection Policy and Procedures.

**Affected Components:**

- **Managed Device (Laptop/Desktop):** the endpoint agent enforcing the peripheral path and preserving coverage for a device off the program network.
- **Network Infrastructure:** the mail, web, and managed file transfer paths where inspection and blocking are executed inline on a transfer.
- **Application/API, Object/File Storage, Database Service:** the upload destinations and data holdings whose labels the policy is evaluated against and whose access behavior the insider risk scoring reads.

**Security Impact:** Moderate, because exfiltration through mail, uploads, and removable media becomes materially harder to stop without it, while user activity monitoring, behavior analytics, media controls, and boundary enforcement still give partial coverage of those paths.

#### DA-1.5.1: DLP Policy/Rule Definition

**Description:** Define the content patterns, classification labels, and destination conditions that constitute a DLP violation for each data class, state the action each violation triggers, and record the rule set and its exception process in the DMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Rules written against classification labels age better than rules written against content patterns, because a label survives reformatting, compression, and being pasted into a new document in a way a regular expression matching a program identifier does not. However, pattern rules remain necessary for the unlabeled residue the discovery sweep has not reached.

The exception process deserves as much attention as the rules, since a program with no sanctioned path to send a legitimately releasable file trains its users to find an unmonitored one.

Rules for the program's own controlled markings and nicknames are the ones a vendor's out-of-the-box content pack cannot supply and are worth defining first.

#### DA-1.5.2: Insider Risk Behavioral Analytics

**Description:** Score each principal's data-access behavior against its own history and its peer group to surface the staging patterns that precede exfiltration, including bulk collection, off-hours access, and reads outside an assigned scope.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-2(12) (partial) mapping and is tagged Automate for the scoring engine, which replaces a review of access logs nobody performs at this volume.

Its distinction from the Operate pillar's enterprise behavioral layer is the subject rather than the technique. This scoring covers access to the program's classified data holdings and is consumed by the data owners who can adjudicate it, while the enterprise layer correlates a wider set of workforce signals and is consumed by the insider threat program.

Monitoring individuals is a policy decision before it is a tooling decision. Thus, the scope, the retention of the behavioral record, and who may see an individual's score are settled with the PSO and program counsel and recorded in the DMP rather than configured to a vendor default.

#### DA-1.5.3: Monitoring and Response Configuration

**Description:** Deploy the DLP policy across the program's egress paths, covering mail, web and cloud upload, endpoint peripherals, and managed file transfer, and set each rule to monitor, warn, or block according to the action the policy assigns it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-4 and SI-4(18) mappings and is tagged Automate because the inspection and the blocking action are executed inline on every transfer.

Enforcement is introduced in monitor mode and promoted to block per rule once its false-positive rate is known, since a rule that blocks a routine business workflow on its first day generates an exception that outlives the rule.

The endpoint peripheral path is configured against the same policy as the network paths but enforced by the endpoint agent, which preserves coverage for a device off the program network. It complements rather than duplicates the device-class restriction the Device and Infrastructure domain's Device Control enforces.

#### DA-1.5.4: Data Security Posture Dashboard

**Description:** Build a dashboard presenting classification coverage across the program's stores, DLP incident volume and disposition, and encryption compliance as one posture view for the PMO ISSE and data owners.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control citation, since it presents what the capability's other outcomes produce rather than establishing a mechanism of its own. It is Level 2 for the same reason.

Classification coverage is the figure worth putting first, since it is the denominator every other number on the view depends on. For example, a low DLP incident count against forty percent label coverage reports the state of the scanner rather than the state of the data.

The encryption compliance figures are drawn from the Data Encryption capability's compliance monitoring rather than recomputed here.

### DA-1.6: Data Rights Management (DRM)

**Description:** Any control that stops at the boundary stops working the moment a file legitimately crosses it, after which a released document is governed by whatever the recipient's environment chooses to enforce. Decide which data classes warrant protection that stays attached to the file, and bind the rights set and encryption to those files at creation or release so the protection travels with every copy. Keep the revocation and expiration path exercised as well, so a released file can still be withdrawn. In other words, DRM is the persistent-rights complement to DLP, since DLP watches the exits while DRM governs the file that is already through them.

**NIST Control Mapping:**

- **AC-3(8) (partial), AC-3(9) (partial):** the only claims of those enhancements in the framework, for the revocation of access authorizations following a change to an object's or subject's attributes and for the controlled release of information outside the system only where the receiving environment enforces the required protection. Both fit DRM more precisely than the AC-3 base, whose slices are already held elsewhere for consent scope, ML source artifacts, and retrieval corpora.
- **SC-28(1) (partial):** the encryption bound to the file itself, a slice disjoint from the storage-tier claims the sibling Data Encryption capability holds under Default Data at Rest Encryption and Classification-Tied Document/Field-Level Encryption. That second outcome records that its classification-keyed encryption carries no persistent rights or revocation. The slice is also disjoint from the Artificial Intelligence domain's Model Artifact Encryption and Watermarking, and all are tracked together.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** files are encrypted and bound to their rights set at creation or release wherever the program's rights service and its identity dependency operate.
- **Air-Gapped/Isolated:** included on the condition that the rights service and its identity dependency are stood up inside the boundary, since a file bound to a rights service the enclave cannot reach is unreadable to its intended recipients as well as to everyone else.

**Affected Components:**

- **Managed Device (Laptop/Desktop), Application/API:** the clients and services that open a protected file and force a rights evaluation on each attempt.
- **Object/File Storage:** the stores the in-scope files are held in and released from.
- **Human Authentication:** a rights decision resolves against the recipient's authenticated identity, and the recipient's ability to reach the program's rights service and identity platform is the practical limit of the control.

**Security Impact:** Low, because it protects only a file that has already been legitimately released, and DLP, access enforcement, and encryption at rest already cover that narrow case up to the point of release.

#### DA-1.6.1: DRM Policy Classification Mapping

**Description:** Decide which classification labels and document types require persistent rights protection, and record in the DMP the mapping and the permitted rights sets for view, print, copy, forward, and offline access.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Scoping this narrowly is what makes the outcome survive. Applying persistent rights to everything produces a support burden and a user population that routes around it, whereas applying it to the small set of documents genuinely released outside the program's control keeps the protection where the risk is. The offline access window is set here rather than left to the tool's default, because it is both the usability parameter and the revocation gap.

#### DA-1.6.2: Persistent Access Control/Encryption Binding

**Description:** Configure the rights management service to encrypt each in-scope file and bind its assigned rights set to it at creation or release, so that opening the file anywhere requires a rights evaluation against the program's identity platform.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(9) and SC-28(1) mappings. It is tagged Automate because the service applies protection on the classification label rather than an author choosing to apply it, which is the difference between a control and an option.

File-format coverage is the constraint to establish before committing to the approach. Rights binding is strong for office and PDF formats but thin to absent for the engineering, imagery, and archive formats a technical program actually exchanges.

Keys for the rights service are managed under the KMP alongside the program's other key material rather than as a separate arrangement owned by the DRM product.

#### DA-1.6.3: DRM Revocation and Expiration Enforcement

**Description:** Configure the revocation and expiration paths so that a released file's rights can be withdrawn or allowed to lapse, and exercise both on a recurring basis to confirm a revoked file is unreadable at its next rights evaluation.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-3(8) (partial) mapping, since revocation triggered by a change in a subject's or object's attributes is the enhancement's exact subject.

It is exercised rather than assumed because revocation is the feature nobody uses until the day it matters, and its failure modes are quiet. For example, a file cached with a valid offline license stays readable until that license expires, regardless of the revocation. Similarly, a copy opened by an account that has since been deprovisioned reveals nothing about whether the revocation itself works.

Expiration is worth configuring even where revocation exists, since a rights set that lapses on a date does not depend on anyone remembering to withdraw it.

### DA-1.7: Dataset De-Identification and Disclosure Review

**Description:** A dataset de-identified for internal use is not thereby safe to release outside the program's control, and a released dataset's protection has to be evaluated the way an attacker would evaluate it rather than assumed from the technique's name. Apply the masking, generalization, or differential-privacy technique and parameters the Data Management Plan (DMP) assigns to any dataset slated for release or sharing outside the program, and run a motivated-intruder re-identification test against the result before it is released. This outcome governs the released dataset itself, not the models the Artificial Intelligence domain trains on data that never leaves the pipeline. As with attribute-based enforcement, deciding which datasets are release candidates rests on the labels Data Discovery, Labeling, and Classification assigns, since a program cannot judge what is a candidate without first knowing what sensitive content it holds.

**NIST Control Mapping:**

- **SI-19 (partial):** the de-identification decided and applied to a dataset prepared for release. It is a disjoint slice from the framework's three existing SI-19 holders in the Artificial Intelligence domain. Those are Privacy Requirements Definition's deciding half and Training Data Privacy Controls' and Inference-Time PII Handling's applying halves, all of which are scoped to data that stays inside the ML training or inference pipeline. The split is by artifact class rather than by lifecycle stage. This outcome's first activity both decides the technique and applies it, because a release is a bounded, reviewed action taken once against a defined dataset rather than a continuous pipeline stage. Its slice is therefore disjoint from ML's regardless of whether ML's three-way join is read as deciding, training-applying, or inference-applying.
- **SI-19(3) (partial):** the only claimant of that enhancement in the framework, for the release act itself, meaning the decision and documented basis on which a de-identified dataset is disclosed outside the program's control. Nothing elsewhere in the framework claims this enhancement, since ML's outcomes govern data that is trained on or inferred against rather than handed to a recipient outside the program.
- **SI-19(4) (partial):** claimed on the identical split as the base, for the removal, masking, or replacement of direct identifiers in a dataset bound for release rather than in a training corpus or an inference request.
- **SI-19(8) (partial):** the motivated-intruder re-identification test performed against the released dataset. It is disjoint from the Artificial Intelligence domain's Privacy-Attack Testing, which holds the enhancement for the identical mechanism run against a trained model's weights. The split is by subject, a released dataset versus a model's memorized parameters. The two claims are tracked together as the enhancement's complete coverage rather than read as competing, since between them every artifact this framework's programs disclose outside their own control, whether a dataset or a model, is tested against the same standard.
- **AC-22 (full):** carried by Publicly Accessible Content Review, and no other outcome in the framework claims the control. That activity designates who may post information publicly, trains them, reviews content before it is posted, and reviews posted content for nonpublic information.
- **Declined:** SI-19(6) is deliberately not claimed here even though differential privacy is among the available techniques in this outcome's description. Where a program applies masking or generalization instead, no perturbation mechanism exists for the enhancement to attach to. Where a program does produce a released dataset through a differentially-private synthesis or query mechanism, that is a candidate for a future slice of the enhancement rather than one this outcome claims by default. AC-3(9) is not reopened either, because Data Rights Management holds it for a released file where the receiving environment continues to enforce a rights decision after disclosure. A de-identified dataset released under this outcome carries no persistent technical control, since its protection consists entirely of the transformation applied before release. The two are therefore complementary release mechanisms for different classes of data rather than competing claims.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a release candidate is transformed and tested wherever the dataset already resides, including inside an isolated enclave whose recipient sits outside it.
- **Cyber-Physical System (OT/ICS):** omitted. Dataset release for external sharing is a data-management function performed against a dataset already resident in conventional storage rather than against a control-system component directly. A dataset derived from OT telemetry that becomes a release candidate is already in scope of Data Discovery's conventional stores by the time this outcome applies to it.

**Affected Components:**

- **Database Service, Object/File Storage:** the structured and file-based holdings a release candidate is drawn from and the de-identified copy is produced into.

**Security Impact:** Moderate, since its absence exposes only datasets deliberately released outside the program, a narrow path that the release approval and handling rules in the DMP partly constrain.

#### DA-1.7.1: De-Identification Technique Application for Release Datasets

**Description:** For a classification tier with no technique yet on record, decide the masking, generalization, or differential-privacy technique and the utility floor the released dataset has to meet and document that mapping in the DMP, then apply the technique and parameters the DMP assigns to each dataset slated for release or sharing outside the program and document the basis on which the de-identified result is released.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19 (partial), SI-19(4) (partial), and SI-19(3) (partial) mappings. SI-19 and SI-19(4) are disjoint by artifact class from the identical enhancement numbers that Training Data Privacy Controls and Inference-Time PII Handling apply against a training corpus and an inference input respectively. None of the three activities' claims substitutes for another, since each transforms a different dataset for a different purpose and none reads the others' output.

SI-19(3) is carried here rather than by a separate activity because the release act is inseparable in practice from the technique decision that makes the disclosure defensible. That release act means documenting the basis on which a de-identified dataset is disclosed outside the program's control. A program that applies a technique and then releases without recording why that technique and its parameters were judged sufficient for this specific disclosure has performed the transformation without the control.

It is Level 2 as written and rises to Level 1 for any program whose tailored baseline includes SI-19(3) because it releases de-identified datasets outside its own control, since the technique decision is then a precondition of release rather than an improvement on it.

Parameters are drawn from the DMP, including which technique applies to which classification and the utility floor the released dataset has to meet. This mirrors how the Artificial Intelligence domain's Data Engineering activities draw theirs from Privacy Requirements Definition's baseline. A release proceeding on parameters set ad hoc rather than recorded in the DMP is the same failure this outcome's sibling activity exists to catch.

Structured fields degrade far more predictably under masking and generalization than free text, imagery, or geospatial detail does. A release candidate carrying any of the latter is where a technically correct field-level transformation still leaves a re-identification path. Catching that path before release rather than after it is exactly what the sibling testing activity exists to do.

#### DA-1.7.2: Motivated-Intruder Re-Identification Testing

**Description:** Perform a motivated-intruder re-identification test against the de-identified dataset, using publicly available and reasonably obtainable auxiliary information, before the dataset is released.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-19(8) (partial) mapping. It is disjoint from the Artificial Intelligence domain's Privacy-Attack Testing, which holds the enhancement for the identical motivated-intruder mechanism run against a trained model's weights. The split is by subject rather than by technique, namely a released dataset here and a model's memorized parameters there. The two claims are tracked together as what closes SI-19(8)'s coverage across everything this framework's programs disclose outside their own control, though neither is independently sufficient for the enhancement's full scope.

It is Level 2 as written and rises to Level 1 for any program whose tailored baseline includes SI-19(8) for dataset release specifically, mirroring the sibling technique-application activity's rationale.

The test uses the auxiliary information a real intruder could plausibly obtain, such as public records, prior breach corpora, and other released datasets the program does not control. It does not rely on information only the program holds, since testing against an unrealistically weak intruder returns a pass that does not survive contact with an actual recipient of the released data.

It is not tagged Automate, because selecting plausible auxiliary sources and linkage strategies for a specific dataset is an analyst's determination rather than a parameterized job. The same reasoning excludes penetration testing and red teaming from the tag elsewhere in the framework.

A successful re-identification is a release-blocking finding rather than an advisory one, so the dataset is returned to the technique-application activity for a stronger parameter set or a narrower release scope. The finding and its resolution are recorded against the DMP alongside the release basis SI-19(3) requires.

Results are read independently of Privacy-Attack Testing's membership-inference and inversion findings. A released dataset and a trained model fail differently, and a weakness in one is not evidence about the other. Having said that, a program releasing both a dataset and a model derived from the same corpus benefits from running both suites before either is disclosed.

#### DA-1.7.3: Publicly Accessible Content Review

**Description:** Designate the individuals authorized to post information to publicly accessible systems, review proposed content for nonpublic information before it is posted, and review posted content periodically, removing anything nonpublic that is found.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-22 (full) mapping. Many classified programs publish nothing and tailor this activity out, which is the right disposition when it is true. However, a program with any public presence, such as a recruiting page or a released dataset, needs the review, and the release review this outcome already performs for datasets is the natural place for it.

### DA-1.8: Media Protection Policy and Procedures

**Description:** Physical media is the one data path that leaves the program without traversing a network, and it is governed by procedure and marking rather than by anything a policy engine evaluates. Establish marking and labeling conventions that make a piece of media's classification legible on sight, along with handling, storage, and transport controls for removable media moving in and out of controlled areas. Also establish the sanitization and destruction procedures applied when media is reused, transferred, or retired. These procedures attach to the physical article rather than to the data services the rest of this capability addresses, and they define the system-side procedure the ISSE is accountable for, not the physical security and personnel controls the PSO owns around media.

**NIST Control Mapping:**

- **MP-1 (partial):** the media-protection procedures this outcome issues, with the program's overarching policy issuance and review obligations remaining the Manage pillar's governance. MP-1 has no enhancements in SP 800-53 Rev 5, so the base citation is already the maximum available specificity, as is true of MP-2, MP-3, MP-4, and MP-7.
- **MP-3 (partial):** carried by the marking activity.
- **MP-2 (partial), MP-4 (partial), MP-5 (partial), MP-5(3) (partial):** carried by the handling and transport activity, the last for the identified custodian a program employs when media moves outside a controlled area.
- **MP-7 (partial):** the procedural half of media use restriction, whose endpoint-enforced technical half is the Device and Infrastructure domain's Device Control under Execution and Device Control, and the two are tracked together.
- **MP-6 (partial), MP-6(1) (partial):** the physical-media slice of sanitization and of the review, approval, tracking, documentation, and verification around it. It is joint with the logical resource slice Resource Decommissioning Governance holds, which is expressly scoped there to compute, storage, and platform-service teardown rather than the media disposal claimed here.
- **MP-6(2) (partial):** the periodic testing of sanitization equipment and procedures, unheld elsewhere in the framework.
- **MP-8 (partial):** the downgrading process this outcome's downgrading activity establishes, which sanitizes or reclassifies media from a higher classification or sensitivity level for reuse or release at a lower one. This is a distinct action from the disposal and general reuse sanitization MP-6 addresses.
- **MP-8(1) (partial):** documenting that process, its methods, and the tools used, carried by the same activity.
- **MP-8(2) (partial):** the periodic testing of downgrading equipment and procedures, tracked jointly with the MP-6(2) equipment-testing claim above rather than as an independent second claim. The reasoning is that the same physical sanitization equipment ordinarily serves both destruction and downgrading.
- **MP-8(3) (partial):** the controlled unclassified information downgrading case, which an IL5 environment, holding CUI rather than classified information, meets whenever media leaves it for release or reuse at a lower designation.
- **MP-8(4) (partial):** the classified-information downgrading case, the usual driver of this activity on a multi-enclave classified program.
- **SI-12(3) (partial):** the disposal techniques applied to information itself, which both the Application domain's Registry Hygiene Report and the Artificial Intelligence domain's Model Registry Hygiene Report declined and identified as the Data domain's media and data disposal subject.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** media handling is environment-independent, and media enters and leaves the program wherever it operates.
- **Air-Gapped/Isolated:** among the two environments most often assumed exempt and in fact the most consequential, since media is the only transfer path in or out of an isolated enclave.
- **Cyber-Physical System (OT/ICS):** the second such environment, where vendor maintenance laptops and update media reach devices no network control observes.

**Affected Components:**

- **Removable Media:** the physical article every one of these marking, handling, transport, sanitization, and downgrading procedures attaches to.
- **Managed Device (Laptop/Desktop):** the workstations media is written from and read into, and whose own fixed media is sanitized, downgraded, or destroyed at retirement.
- **Virtual Machine/Server:** listed for the fixed internal media removed from server-class hardware at sanitization, downgrading, or destruction rather than for the compute estate as a running surface.
- **Industrial Controller/SCADA:** the devices vendor maintenance and update media are knowingly carried to across a boundary every other control exists to maintain.

**Security Impact:** High

#### DA-1.8.1: Media Marking and Labeling Procedures

**Description:** Define how each class of digital and non-digital media is marked with its classification, handling caveats, and accountability identifier, and state the exemptions permitted within designated controlled areas.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MP-3 (partial) mapping. Marking conventions are drawn from the program's security classification guide and the governing marking requirements rather than invented here. The work is applying them to media types the guide does not enumerate, which is where an unlabeled drive full of exported data comes from.

The exemption for controlled areas is stated explicitly rather than assumed, since an unmarked article inside the area becomes an unmarked article outside it the first time someone carries it out.

#### DA-1.8.2: Removable Media Handling and Transport Controls

**Description:** Specify who may use, store, and transport removable media, under what accountability record, and with what protection in transit, and restrict use to media the program has issued and registered.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MP-2, MP-4, MP-5, MP-5(3), and MP-7 mappings. The custodian enhancement applies wherever media moves outside a controlled area under a person rather than a courier service.

The procedure is what the Device and Infrastructure domain's Device Control enforces technically, and writing the two against each other matters. An allowlist of registered devices with no procedure for issuing them produces standing exceptions, while a procedure with no technical restriction produces personally owned drives.

Media used to bridge into an air-gapped or OT environment is the case to write explicitly, since it is the one where the media is knowingly carried across a boundary every other control exists to maintain.

#### DA-1.8.3: Media Sanitization and Destruction Procedures

**Description:** Define the sanitization or destruction method required for each media type and classification prior to reuse, transfer, or disposal, and require verification and a signed record for every action performed.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MP-6, MP-6(1), MP-6(2), and SI-12(3) mappings. The method is chosen from the media type and the classification together rather than from either alone. For high-classification media, the answer is ordinarily destruction rather than sanitization, because clearing a device relies on the device honestly reporting what it overwrote, and flash translation layers reallocate blocks the command never reaches.

The verification and the signed record are the substance of MP-6(1). A sanitization nobody witnessed and nothing recorded is indistinguishable from a drive that went into a bin.

Equipment used for degaussing or destruction is tested on a defined cadence under MP-6(2). It fails silently, and the failure is only observable on media already believed destroyed. Where that equipment also performs downgrading, the same test cadence carries the sibling Media Downgrading Procedures activity's MP-8(2) claim rather than a second, separately scheduled test.

#### DA-1.8.4: Media Downgrading Procedures

**Description:** Define the downgrading process, methods, and tools required to sanitize media from a higher classification or sensitivity level for reuse or release at a lower one, and require documented approval, tracking, and verification for every downgrading action performed.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's MP-8, MP-8(1), MP-8(2), MP-8(3), and MP-8(4) mappings. Downgrading is a distinct action from the disposal or reuse-generally sanitization that Media Sanitization and Destruction Procedures governs. That activity ends media's usable life inside its current classification, while this one moves media to a lower classification or sensitivity level and returns it to service there. This is the ordinary shape of a transfer between a SAP-unique enclave and a collateral SECRET environment, or between a classified enclave and an unclassified or CUI-designated one on a multi-enclave program.

MP-8(1) is carried by the same documentation requirement as the base claim, since the process, methods, and tools are recorded as one artifact rather than two.

MP-8(2) is claimed jointly with the equipment testing Media Sanitization and Destruction Procedures already performs under MP-6(2), rather than as an independent second claim. The reasoning is that a program's degaussing and wipe equipment is ordinarily the same equipment whether the action taken is destruction or downgrading. Where a program fields dedicated downgrading-only equipment, the test cadence is extended to cover it explicitly rather than assumed to be covered.

MP-8(4) is claimed partial for the classified-information case, which is the usual driver on a multi-enclave classified program. MP-8(3) is claimed for the controlled unclassified information case an IL5 environment meets when media leaves it for release or reuse at a lower designation. The same procedure serves both, which is why neither is claimed in full.

The approval and verification discipline mirrors MP-6(1)'s rather than reinventing one. A downgrading action that fails is functionally a disclosure of the higher classification's content into the lower environment. This is the same failure mode sanitization guards against, only crossing a boundary rather than ending at a bin.

### DA-1.9: Data Management Plan (DMP)

**Description:** The Data Management Plan (DMP) is the governing plan-type deliverable for the Data domain, and it consolidates the handling determinations made across the domain's capabilities rather than leaving them in the outcomes that produced them. Author it to cover the program's classification scheme and data inventory, the retention and disposition schedule for each data and classification type, the minimization requirements limiting what is collected and kept, and the attribute, detection, DLP, and rights-management decisions the preceding capabilities record against it, then route it for approval and keep it current as those determinations change. Specifically, Attribute and Policy Schema Definition contributes the attribute vocabulary, Anomalous Query/Access Pattern Alerting the detection thresholds, DLP Policy/Rule Definition the rule set and its exception process, Insider Risk Behavioral Analytics the behavioral monitoring scope, DRM Policy Classification Mapping the rights-protection mapping, Dataset De-Identification and Disclosure Review's technique-application activity the release technique and parameter decisions, and Provenance Verification at Consumption/Use Points its blocking decision per consumption point. The Artificial Intelligence domain's Inference-Time PII Handling and its third-party AI service determinations also record against this plan's retention and disposition schedule.

**NIST Control Mapping:**

- **SI-12 (partial):** the retention and disposition of the program's data holdings. This slice sits alongside the build-artifact retention the Application domain's Registry Hygiene Report holds and the model-artifact retention the Artificial Intelligence domain's Model Registry Hygiene Report holds, while program-wide records management and compliance-evidence retention remain the Manage pillar's.
- **SI-12(1) (partial):** the deciding half of limiting the personal information the program retains, whose applying half at the inference log and telemetry path is held by Inference-Time PII Handling, and the two are tracked together.
- **SI-12(2) (partial):** minimizing personal information in test, training, and research data, the requirement the Artificial Intelligence domain's Privacy Requirements Definition expressly defers here rather than issuing itself.
- **Declined:** SI-12(3) is not claimed at this outcome, because the disposal techniques are held by Media Sanitization and Destruction Procedures.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the plan governs the program's data wherever it is held.
- **Cyber-Physical System (OT/ICS):** included for the process and telemetry records an OT deployment accumulates, which are holdings the retention and disposition schedule has to cover.
- **Air-Gapped/Isolated:** included for the holdings inside an isolated enclave, which are no less subject to the plan for being unreachable from outside it.

**Affected Components:**

- **Storage/Database, Application/API, Compute, AI/ML System, Device/Workstation:** the plan's classification, retention, disposition, and minimization determinations govern data wherever the program holds or processes it, which is every component class rather than any narrower slice.

**Security Impact:** Moderate

#### DA-1.9.1: DMP Development and Authoring

**Description:** Author the Data Management Plan, consolidating the classification scheme, provenance requirements, detection thresholds, DLP and rights-management policy, retention and disposition schedules, and minimization requirements produced across the domain's capabilities into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is authored once the determinations it consolidates exist, and it depends on them rather than defining them from scratch. Its sequencing is therefore worth stating, because a DMP written before the discovery sweep reports what the program actually holds documents an intended data estate rather than the real one. After its One-Time issuance, DMP Periodic Review and Revision keeps it current.

#### DA-1.9.2: Data Retention and Disposition Schedule Definition

**Description:** Set the retention period and the disposition action for each data and classification type the program holds, aligned to the governing records schedule, and document the result in the DMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-12 (partial) mapping. The schedule states a disposition action and not only a period. That action names the sanitization method Media Sanitization and Destruction Procedures defines rather than saying delete, since the two mean different things for a classified holding.

Provenance and audit records are scheduled deliberately long, and inference and telemetry records deliberately short. Both are decisions with a cost, since the first costs storage, while the second costs the investigation that finds the retention window closed before the question was asked.

#### DA-1.9.3: Data Minimization Requirement Definition

**Description:** Determine what data the program is permitted to collect and retain for each stated purpose, and state in the DMP the resulting minimization requirements, including the limits on personal information in test, training, and research data.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-12(1) and SI-12(2) mappings and is the framework's single holder of the data minimization determination. The Artificial Intelligence domain's Privacy Requirements Definition names this determination and defers to it rather than issuing a competing one.

Test and training copies are where minimization is most often lost, since a production extract copied into a lower environment carries the full record set into a place with weaker access control and a longer effective retention.

The requirement is stated as what may be collected and kept for a purpose rather than as what must be deleted later, because the second framing accumulates a backlog the first never creates.

#### DA-1.9.4: DMP Review and Approval

**Description:** Route the drafted DMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The data owners are stakeholders in this review in a way they are not for most plan-type deliverables. The retention, minimization, and rights-protection determinations the plan carries constrain what their programs may keep and share.

#### DA-1.9.5: DMP Periodic Review and Revision

**Description:** Review the DMP on a defined cadence and revise it to reflect changes in the program's data holdings, classification scheme, retention obligations, or the tooling that enforces them.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity supersedes the One-Time issuance produced by DMP Development and Authoring, and it keeps the plan current as the determinations it consolidates across the domain's capabilities change. A new data source, a new classification tier, or a change in the enforcement tooling is a revision trigger in its own right rather than something held until the annual review.

## DA-2: Data Encryption

Every other control in this domain decides who may reach a record, while encryption decides what that record is worth to someone who reaches it anyway. This capability applies that protection at four levels. First, it protects the individual document or field according to its classification label. Second, it protects the session carrying data between services. Third, it protects the transfer and management protocols administrators move data on. Fourth, it protects the disk and database where data comes to rest. As a result, no single misconfigured layer leaves data readable to whoever is positioned to read it. The capability also settles the question all four mechanisms depend on but none of them answers, namely whether the program or the platform holds the key. The infrastructure that generates and rotates that key material, however, is left to Cryptographic Management.

### DA-2.1: Classification-Tied Document/Field-Level Encryption

**Description:** A store encrypted as a whole protects everything in it at exactly one level, namely whatever its least sensitive record justified paying for. Bind an encryption requirement to each classification label the discovery outcome assigns, and apply it to individual documents and database fields as they are created, ingested, or relabeled rather than to the volume beneath them. Then scan the result so that any item carrying a label whose encryption never took effect becomes visible. The protection is applied automatically from the label and stops there, and nothing here travels with the file or can be withdrawn once the file has been released.

**NIST Control Mapping:**

- **SC-28(1) (partial):** the label-keyed, per-item slice of cryptographic protection at rest. It is one of four slices of that enhancement the framework holds rather than a reopening of any of them. Data Rights Management (DRM) holds the rights-bound protection that stays attached to a released file and can be revoked, while the Artificial Intelligence domain's Model Artifact Encryption and Watermarking holds the model artifact class as it propagates past the storage tier. The sibling Default Data at Rest Encryption holds the volume, disk, and database tier beneath everything. What is added here is protection whose scope is a single document or a single column and whose trigger is the classification label rather than the store. Encryption applied under this claim is keyed to a label and carries no persistent rights or revocation, which is precisely the property Data Rights Management (DRM) exists to add and the boundary its own guidance names.
- **Declined:** the SC-28 base is deliberately not claimed and stays with Default Data at Rest Encryption, the allocation both the Artificial Intelligence domain's Training Data Privacy Controls and its Training Script and Feature-Engineering IP Protection recorded when they declined it. The AC-16 family is likewise not reopened. The labels this outcome reads are produced by Data Discovery, Labeling, and Classification, and the attribute vocabulary is Attribute-Based Data and Application Access Enforcement (ABAC)'s. What is contributed here is the encryption consequence of an attribute rather than the attribute itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** labeled documents and database records exist wherever the program stores data, and the mapped encryption is applied by the document platform and database engine rather than by anything environment-specific.
- **Cyber-Physical System (OT/ICS):** omitted. Per-document and per-field encryption presumes documents and database columns rather than process telemetry, matching the exclusion the sibling capability's classification and loss-prevention outcomes make.

**Affected Components:**

- **Object/File Storage, Database Service:** the document stores and database columns the mapped encryption is applied to at creation, ingestion, or relabeling, and the same surfaces the compliance scan evaluates afterward.
- **Application/API:** an encrypted column cannot be indexed, joined, or range-queried the way a plaintext one can, so the applications reading those fields are constrained by the policy as much as the database is.
- **Managed Device (Laptop/Desktop):** documents carry their label-derived protection on the workstations where authors create and relabel them, not only in the platform stores they are filed into.

**Security Impact:** Low, because default encryption at rest and attribute-based access enforcement already protect the same records, which leaves per-item encryption as a finer-grained layer of defense in depth.

#### DA-2.1.1: Classification-Label-to-Encryption-Policy Mapping

**Description:** Assign each classification label an encryption requirement naming the algorithm, the granularity it applies at, and the key ownership tier it draws from, and record the resulting mapping in the DMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The mapping is worth writing as a small number of tiers rather than one rule per marking. A policy carrying a distinct algorithm and key tier for every label the program uses produces exceptions faster than it produces coverage.

The key tier each row names is taken from the sibling Encryption Key Ownership and Control decision rather than chosen here, which keeps one answer to who holds the key instead of two.

What the mapping deliberately does not state is any right, expiration, or revocation condition, since those belong to Data Rights Management (DRM).

#### DA-2.1.2: Document/Field-Level Encryption Enforcement at Creation/Ingestion

**Description:** Configure the program's document platforms and database engines to apply the mapped encryption to an item at the moment it is created, ingested, or relabeled, so that protection does not wait for a scheduled sweep to find it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-28(1) (partial) mapping. It is tagged Automate because the platform applies the protection from the label rather than an author choosing to apply it, which is the difference between a control and an option.

Field-level encryption inside a database is the half that constrains the application rather than the platform. An encrypted column cannot be indexed, joined, or range-queried the way a plaintext one can. Therefore, the columns chosen for it are settled with the application owners before the policy is enabled rather than discovered during an outage.

Relabeling is the trigger most often missed, because an item downgraded or upgraded after creation keeps whatever protection it was given at creation unless the change itself re-invokes the policy.

#### DA-2.1.3: Encryption Compliance Scanning

**Description:** Scan the program's document stores and database columns against the label-to-encryption mapping, and report each item whose applied encryption does not match what its classification tier requires.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is what converts the mapping from a statement into a measurement. It is tagged Automate for the tool-driven inspection that replaces any per-store manual check.

Its findings divide into two populations worth reporting separately. Items predating the policy are a remediation backlog, while items created after it are an enforcement failure, which is a defect in the sibling activity rather than in the estate.

Scanning content in place requires the scanner to read what it inspects, so its own access is scoped and logged like any other privileged read of the program's classified holdings.

### DA-2.2: TLS Encryption Enforcement

**Description:** Data passing between any two components is readable by whatever sits on the path unless the session itself is encrypted. A service that still accepts a plaintext connection when one is offered is effectively unencrypted, whatever its documentation says. Set the minimum TLS version and cipher suites the program's data services may negotiate, deploy the certificates that let those services present a validatable identity, and refuse connections arriving without TLS rather than downgrading to serve them. Here, the refusal is the control, not the availability of an encrypted option alongside a plaintext one.

**NIST Control Mapping:**

- **SC-8 (partial):** claimed for the confidentiality and integrity of the program's data-service sessions. It is split by subject from the sibling Secure File Transfer and Management Protocols, which carries the same pair for the file-transfer and interactive-management protocol surface, and all four claims are tracked together with none independently sufficient. It lands here by prior allocation rather than by default. The Network and Environment domain's Insecure Services and Protocols expressly declined SC-8 and recorded that the transmission-protection obligation belongs to the Data domain's encryption and cryptographic management outcomes. Its Network Firewall outcome declined it again for TLS inspection, reasoning that terminating a session is not protecting one. The Identity domain's Server and Services Authentication holds TLS only for its endpoint-authentication use and states that the encryption of the resulting channel is not its claim. The estate-wide retirement of deprecated TLS versions runs through Insecure Services and Protocols under least functionality rather than through this claim.
- **SC-8(1) (partial):** claimed for the cryptographic mechanism providing that confidentiality and integrity, namely the negotiated version, cipher suite, and server certificate this outcome's activities set and deploy. It carries the same subject split from Secure File Transfer and Management Protocols that the base does. The approved algorithm and module baseline the version and suite policy selects from is issued by the sibling Cryptographic Management capability's Approved Cryptographic Algorithm/Protocol Baseline Enforcement rather than derived here.
- **Declined:** SC-8(2) is not claimed, because the program has no requirement to maintain confidentiality across a transmission interruption. SC-8(3) and SC-8(4) address cryptographic protection of message externals and concealment of communication patterns, which no outcome in this framework implements and which a tailored baseline is unlikely to select.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a session is readable by whatever sits on its path in every environment the program operates, an isolated enclave included. Inside an enclave, only the issuing certificate authority changes, not the requirement to negotiate TLS at all.
- **Cyber-Physical System (OT/ICS):** omitted. Control-system protocols largely predate TLS and cannot negotiate it at all, and the flows that cannot be encrypted are constrained instead by the zone and conduit boundaries and compensating controls the Network and Environment domain owns.

**Affected Components:**

- **Application/API, Database Service, Object/File Storage, Message Queue/Event Stream:** the data services that terminate client connections, present the deployed certificate on them, and refuse the plaintext and downgraded ones.
- **Virtual Machine/Server:** the hosts those services run on, where the version and suite floor is applied to the service configuration itself.
- **Load Balancer/Reverse Proxy/API Gateway:** the terminating tier in front of those services, which negotiates on their behalf and is where a permitted downgrade most often survives an otherwise compliant back end.

**Security Impact:** High

#### DA-2.2.1: Minimum TLS Version/Cipher Suite Enforcement Policy

**Description:** Set the minimum TLS version, permitted cipher suites, and permitted key exchange and signature algorithms the program's data services may negotiate, drawn from the approved cryptographic baseline, and record the policy and its exception path in the KMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The exception path determines whether the policy holds, because there is always one appliance or vendor-supplied service that cannot negotiate the minimum. A policy with no bounded way to record that case is quietly amended by whoever needs to keep the service running.

Setting the floor above what the platform's default profile offers is the normal outcome rather than an aggressive one, since cloud and appliance defaults are chosen for interoperability with old clients rather than for a program's threat model.

The annual review carries an event-driven trigger on any change to the approved algorithm baseline, since a suite deprecated centrally has to reach the services that enforce it.

#### DA-2.2.2: TLS Certificate Deployment Across Data Services

**Description:** Issue and install a valid server certificate from the program's certificate authority on every database, storage, messaging, and API endpoint that terminates a client connection, and configure each to present it on all inbound sessions.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-8(1) (partial) mapping. A session encrypted under a certificate no client will validate is an encrypted session nobody has reason to trust.

Renewal, binding, and revocation of these certificates belong to Cryptographic Management's Automated Certificate Renewal and Certificate Lifecycle and Revocation rather than to this activity. This is why it is not tagged Automate, since what is delivered here is coverage across the data-service estate, while the machinery keeping that coverage current is built once for the program.

Self-signed certificates left in place on internal data services are the residue to look for, since they satisfy a configuration check for TLS while training every client that connects to them to skip validation.

#### DA-2.2.3: Non-TLS Connection Detection and Blocking

**Description:** Configure each data service to refuse plaintext and downgraded connections outright, and monitor the connection logs for clients still attempting them so the dependency can be found and moved before the refusal breaks it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-8 (partial) mapping. It is tagged Automate for the enforcement the service executes on every connection rather than for the policy decision behind it.

Detection precedes blocking in practice, because turning off plaintext acceptance on a shared database is the change most likely to break an unrelated system nobody knew was connected. The connection log names that system before the outage does.

A service that accepts TLS but permits a downgrade is in scope here as much as one accepting plaintext, since an attacker on the path selects the weaker option and the client will not object.

### DA-2.3: Secure File Transfer and Management Protocols

**Description:** Bulk file movement and interactive administration of the systems holding those files are the two paths where a single cleartext session hands over an entire data set or the credentials that reach it. Require an encrypted transfer protocol on every path files move along, and turn off the plaintext listeners that would otherwise still answer. Additionally, harden the SSH and RDP services administrators use to reach the program's data and infrastructure hosts, and log transfers so that what moved, by whom, and to where remains answerable afterward. A general transport policy tends to skip these protocol surfaces, because administrators and scheduled jobs operate them rather than applications.

**NIST Control Mapping:**

- **SC-8 (partial), SC-8(1) (partial):** claimed for the file-transfer surface, the second of the two slices the sibling TLS Encryption Enforcement opened, split by subject. That outcome governs the sessions applications and clients open against data services, while this one governs the transfer and interactive-management protocols administrators and batch jobs use, and all four claims are tracked together.
- **AC-17(2) (partial):** claimed for the cryptographic hardening of the SSH and RDP services themselves. It is a second slice alongside the Network and Environment domain's Secure Remote Access, whose Remote Access Key Management activity holds the enhancement for the keys and certificates that establish a remote session. The split is by subject, since that claim covers the credential material and this one covers the ciphers, key exchanges, message authentication codes, and authentication methods the service will negotiate. Neither is independently sufficient.
- **AU-12 (partial):** claimed for the file-transfer event class, a fourth subject slice alongside the code review and approval events, the training job execution events, and the risk acceptance records the framework already holds under the same base.
- **Declined:** the AC-17 base, AC-17(1), and AC-17(3) are not reopened, since Secure Remote Access owns the remote-access path, its broker, and its session monitoring. This outcome instead hardens the protocol carried over that path once it reaches a data or infrastructure host. CM-7(1) is deliberately not claimed for the plaintext-listener disabling. The Network and Environment domain's Insecure Services and Protocols holds that enhancement for the estate-wide review and retirement of nonsecure protocols on the wire. What is added here is the requirement that the program's file transfer paths use an encrypted protocol in the first place, which is a transmission-protection obligation rather than a least-functionality one. When that outcome's discovery finds a cleartext listener, disabling it still falls under that outcome's claim rather than this one's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** bulk file movement and interactive administration of the hosts holding those files occur in every environment the program runs, an isolated enclave included. Inside an enclave, a transfer path being internal does not make a cleartext session on it any less readable.
- **Cyber-Physical System (OT/ICS):** omitted. Vendor and maintenance access to control-system equipment runs through the escorted, window-bound path the Identity domain's OT/Legacy Scheduled Maintenance-Window Access governs rather than through a hardened SSH or RDP service.

**Affected Components:**

- **Virtual Machine/Server:** the data and infrastructure hosts whose SSH and RDP services are hardened to the approved algorithm baseline and whose plaintext listeners are disabled.
- **Object/File Storage:** the source and destination of the bulk transfers migrated onto SFTP, FTPS, or HTTPS.
- **Network Infrastructure:** network devices administered over the same protocol surface, which ship with the same plaintext management listeners the migration and hardening work reaches.
- **Application/API:** the transfer services and scheduled jobs that initiate the movement and emit the per-transfer records forwarded to the central log store.

**Security Impact:** Moderate, since a cleartext transfer or administrative session is a real exposure, but the TLS enforcement policy, network-layer encryption, and privileged access controls partially cover those sessions.

#### DA-2.3.1: SFTP/FTPS/HTTPS Enforcement

**Description:** Require SFTP, FTPS, or HTTPS on every path files move along, migrate the transfers still running over plaintext FTP, Telnet, or TFTP onto one of them, and disable those listeners once nothing depends on them.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-8 and SC-8(1) (partial) mappings. The transfers that resist migration are the scheduled, scripted ones nobody currently owns, where the credential sits embedded in a job definition written years earlier. Here, finding the owner is the work rather than changing the protocol.

It is not tagged Automate because moving a transfer path onto an encrypted protocol is engineering coordinated with the system owner rather than a tool-driven gate. This matches the allocation Insecure Services and Protocols Disabling uses for the same kind of work.

#### DA-2.3.2: SSH/RDP Hardening for Remote Management Access

**Description:** Harden the SSH and RDP services on the program's data and infrastructure hosts to the approved algorithm baseline by permitting only key or certificate authentication and network-level authentication and by disabling the legacy ciphers, key exchanges, and message authentication codes each service still offers by default.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-17(2) (partial) mapping. The hardened settings belong in the host baseline the Device and Infrastructure domain's Baseline Configuration Standards maintains rather than being applied host by host. That way, drift is caught by the mechanism already watching that baseline instead of by a separate sweep fielded here.

Password authentication over SSH is the setting worth naming explicitly, because disabling it is what makes the key management the Network and Environment domain's Remote Access Key Management performs load-bearing rather than optional.

#### DA-2.3.3: File Transfer Audit Logging

**Description:** Log every file transfer with its initiating identity, source and destination, file name and size, and completion status, and forward those records to the program's central log store under the retention the DMP sets.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AU-12 (partial) mapping. It is tagged Automate because the transfer service emits the records rather than an operator compiling them.

The destination field is what makes the log usable in an exfiltration investigation, and it is also the field most transfer services omit by default in favor of recording only that a session occurred.

These records are an input to the sibling capability's Data Loss Prevention (DLP) and Monitoring rather than a second detection stack. What is built here is the record, while whether a given transfer was anomalous is answered there.

### DA-2.4: Default Data at Rest Encryption

**Description:** Encryption that has to be requested is encryption some workload will forget to request, so the useful form of this control is a default the platform applies to a resource whether or not anyone asked for it. Turn on at-rest encryption for every virtual machine disk, storage service, and database the program operates, and monitor for any resource created without it. Where the data warrants staying unreadable to the platform operator and the database administrator as well, extend that protection into hardware-isolated execution and column-level protection. This is the floor the rest of the capability builds on, and it is the first thing an assessor checks.

**NIST Control Mapping:**

- **SC-28 (partial):** claimed at the base as the framework's single holder of the general at-rest protection obligation for the storage tier. This is the allocation the Artificial Intelligence domain's Training Data Privacy Controls and Training Script and Feature-Engineering IP Protection both recorded when they declined the control and named this outcome. It is partial because the label-keyed per-item case and the rights-bound case are held elsewhere in the domain.
- **SC-28(1) (partial):** claimed for the cryptographic mechanism applied at the volume, disk, and database tier. It is one of four slices of that enhancement, alongside Data Rights Management (DRM)'s file-bound protection, the sibling Classification-Tied Document/Field-Level Encryption's label-keyed per-item protection, and the Artificial Intelligence domain's Model Artifact Encryption and Watermarking. All four are tracked together, and Data Rights Management (DRM)'s own guidance already anticipates this split by naming both of this capability's outcomes.
- **SC-39(1) (partial):** claimed for the confidential-computing half, taking up a split the Artificial Intelligence domain's On-Device Extraction Resistance named expressly. That outcome holds the enhancement for a device an adversary can physically hold, and it excludes Cloud from its own footprint on the stated reasoning that the cloud analogue is this outcome's activity. The two are therefore disjoint by environment rather than competing.
- **Declined:** SC-28(2) is not claimed, because offline storage of information is a media-handling disposition the sibling capability's Media Protection Policy and Procedures governs. SC-28(3) is deliberately left to Cryptographic Management's HSM and Hardware Root-of-Trust Management, since protected storage for key material is that capability's infrastructure rather than this outcome's default. The SC-39 base is not reopened, being held at four disjoint execution-isolation scopes across the Application domain and the Artificial Intelligence domain.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every environment runs disks, storage services, and databases whose at-rest encryption is a default to be set and monitored. Confidential Computing and Column Level Encryption is narrower than this listing, because hardware-isolated execution exists only where the platform offers it, and that activity's own guidance notes the exception per the Deployment Type union rule.
- **Cyber-Physical System (OT/ICS):** omitted. Fielded controllers and embedded storage generally expose no at-rest encryption capability to enable, and what they hold is protected physically under the PSO's controls or, for a model delivered onto such a device, by On-Device Extraction Resistance.

**Affected Components:**

- **Storage/Database:** the object and file storage services and database instances the default is applied to, and the columns always-encrypted and column-level features protect from a privileged administrator.
- **Virtual Machine/Server:** the virtual machine disks encrypted by default and the confidential-computing instance families the workloads needing hardware isolation are placed on.
- **Application/API:** the workloads that must attest to the enclave they run in and absorb the query and indexing constraints an encrypted column imposes.

**Security Impact:** High

#### DA-2.4.1: Encryption for VMs and Storage

**Description:** Enable at-rest encryption by default on every virtual machine disk, object and file storage service, and database instance the program operates, and set the platform policy so that a resource created without it is either encrypted automatically or refused.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-28 and SC-28(1) (partial) mappings. It is not tagged Automate because the deliverable is encryption configuration and its scope rather than a check displacing manual review. This matches the allocation the Artificial Intelligence domain's Model Artifact Encryption at Rest used for the same kind of work.

Backups, snapshots, replicas, and temporary and swap volumes are the copies that fall outside a default set on the primary resource. Each of them is a full copy of the data sitting on storage the original's setting never reached.

The key each service encrypts under is drawn from the tier the sibling Encryption Key Ownership and Control assigns rather than left at the platform default. This is where that outcome's decision takes physical effect.

#### DA-2.4.2: Confidential Computing and Column Level Encryption

**Description:** Deploy confidential-computing instances for the workloads whose data must stay unreadable to the platform operator while it is being processed, and apply column-level or always-encrypted database features to the specific fields that warrant protection from a privileged database administrator.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-39(1) (partial) mapping for its hardware-isolated execution half, while the column-level half sits under the outcome's SC-28(1) claim.

Its applicability is narrower than the outcome's Deployment Type. Confidential computing exists only where the platform and the processor generation offer it, which in practice means particular cloud instance families and particular on-premises hardware. It is unavailable in most isolated enclaves running older equipment.

The two halves answer the same question about different adversaries, since the enclave removes the platform operator's view of memory, and column encryption removes the database administrator's view of a field. Both carry a performance and functionality cost worth measuring against the real workload before committing.

Attestation is what makes the enclave a control rather than a claim, since a workload that never verifies it is running inside the hardware it expects gains nothing from that hardware being present.

#### DA-2.4.3: Encryption Compliance Monitoring and Enforcement

**Description:** Continuously evaluate the program's compute and storage resources against the required encryption configuration, alert on any resource found unencrypted or encrypted under the wrong key ownership tier, and apply the platform policy that remediates or blocks it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Automate for the policy-as-code evaluation and the automatic remediation it drives, both of which displace a periodic manual inventory of resource settings.

Its results are the encryption compliance figures the sibling capability's Data Security Posture Dashboard presents rather than a second view assembled here.

The wrong key tier is as much a finding as no encryption at all. A resource may hold data the classification mapping assigns to a customer-managed key while running on a platform-managed one. That resource is compliant with the setting and not with the policy, and only a check reading both catches it.

### DA-2.5: Encryption Key Ownership and Control

**Description:** Each mechanism in this capability reduces to a question it cannot answer on its own, namely who holds the key and can therefore decrypt the data without asking the program. Decide which workloads and data classes require keys the program generates, holds, and can destroy on its own authority, and which may run on keys the platform manages. Then tie that answer to the classification tiers, so the determination is made once per data class rather than repeatedly by whoever provisions the next resource. This outcome produces the requirement, while the infrastructure that generates, stores, rotates, and destroys the keys belongs to the sibling Cryptographic Management capability.

**NIST Control Mapping:**

- **SC-12 (partial):** claimed for the requirements-determination half. The control obliges keys to be established and managed in accordance with requirements for generation, distribution, storage, access, and destruction, and what this outcome produces is the access and control requirement itself, stated per data class. The establishing and managing half is Cryptographic Management's Key Management Policies and Infrastructure and its Key Lifecycle Automation, including the CMK Provisioning and Configuration activity that implements what is decided here, all governed by the Key Management Plan (KMP). The two halves are tracked together, and neither is independently sufficient. The key tiers the sibling Classification-Tied Document/Field-Level Encryption and Default Data at Rest Encryption draw on are the tiers set under this claim.
- **Declined:** the base is cited rather than an enhancement because none of them describes an ownership determination. SC-12(1) addresses availability and recovery, SC-12(2) and SC-12(3) the production of symmetric and asymmetric keys, and SC-12(6) physical control of key material. Each of these is a property of the infrastructure rather than of the decision setting its requirements, and each is left available to the capability that will implement it. SC-13 is deliberately not claimed, because the determination of cryptographic uses and the type of cryptography required for each belongs to Cryptographic Management's Approved Cryptographic Algorithm/Protocol Baseline Enforcement. SC-28(3) is likewise left to that capability's HSM and Hardware Root-of-Trust Management.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** wherever the program runs on a platform whose operator holds a key capable of decrypting its data, the determination of whether the program supplies its own instead is live.
- **Air-Gapped/Isolated:** retained because the decision still has content inside an enclave, where the choice runs between the program's own key infrastructure and the internal key stores appliances and storage arrays manage for themselves.
- **Cyber-Physical System (OT/ICS):** omitted. Fielded control equipment holds no key material the program provisions under this determination.

**Affected Components:**

- **Storage/Database, Compute:** the resources whose encryption draws its key from the tier this determination assigns, which is where the ownership decision takes physical effect rather than remaining a statement in the KMP.
- **Application/API:** the workloads whose availability becomes dependent on the program's own key infrastructure once a customer-managed tier is assigned to the data they hold.
- **Self-Hosted Model:** the Artificial Intelligence domain's Model Artifact Encryption and Watermarking names this outcome as the source of its customer-managed-key decision rather than making a separate one for model artifacts.

**Security Impact:** Moderate

#### DA-2.5.1: Customer-Managed-Key Adoption Decision and Requirements Definition

**Description:** Determine which workloads and data classes require customer-managed keys and which may use platform-managed keys, state the availability, rotation, recovery, and separation-of-duties requirements each choice carries, and record the decision in the KMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-12 (partial) mapping. The decision is a trade rather than a maximum. Customer-managed keys remove the platform operator's ability to decrypt and give the program a unilateral destruction path, but they buy that with an availability dependency on the program's own key infrastructure and with a set of managed services that will not work with them at all.

Which services those are is established before the requirement is written rather than after. A blanket customer-managed-key requirement that a needed platform service cannot honor produces a standing exception on the day it takes effect.

#### DA-2.5.2: Data Classification-to-Key-Ownership-Tier Mapping

**Description:** Map each classification tier to the key ownership tier its data must use, and publish that mapping so the provisioning policy and the encryption compliance checks evaluate against one source rather than two.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Expressing the requirement by classification tier rather than by named system is what lets it survive. A system list is stale by the next resource provisioned, while a tier mapping is evaluated against a label Data Discovery, Labeling, and Classification already assigns.

This mapping is the input Encryption Compliance Monitoring and Enforcement reads when it reports a resource encrypted under the wrong tier. This is why it is published as data a check can consume rather than as prose in the plan alone.

A tier with no classification assigned to it is worth removing, since an unused ownership tier accumulates the resources whose data class nobody wanted to decide.

## DA-3: Cryptographic Management

Encryption is only as trustworthy as the module that performs it, the key it runs on, and the certificate or vaulted secret that delivers that key to the workload. This capability builds and operates that supporting infrastructure. It covers the FIPS 140-3-validated modules and approved algorithm baseline every cryptographic use in the program draws from, along with the readiness work that will carry those algorithms through the post-quantum transition. It also covers the key management platform and hardware roots of trust that generate and hold key material, the lifecycle automation and duty separation governing how that material is used, the certificate issuance and revocation the program's PKI runs on, and the secrets vault those credentials live in. In short, where the sibling Data Encryption capability decides what must be encrypted and who must hold the key, this capability supplies the machinery those answers depend on. The Key Management Plan (KMP) then consolidates the determinations made across it into one governing artifact.

### DA-3.1: FIPS 140 / Approved Cryptographic Module Baseline

**Description:** Left to their own defaults, platforms negotiate whatever their oldest client still understands, and a library nobody constrained will happily sign with an algorithm deprecated a decade ago. Select the validated cryptographic modules the program is permitted to use, and publish the approved algorithms, key lengths, and protocols for each of its cryptographic uses, namely data at rest, data in transit, and key management. Include the NSA-approved cryptography classified data requires, then find and retire the usages that fall outside the baseline. Every other outcome that encrypts, signs, or authenticates draws its algorithm choices from this single baseline rather than deciding for itself.

**NIST Control Mapping:**

- **SC-13 (full):** the framework's only citation of that control, claimed full as the allocation the Data Encryption capability's Encryption Key Ownership and Control recorded when it declined the control and named this outcome. The control obliges the organization to determine its cryptographic uses and to implement the type of cryptography required for each. The three activities here do exactly that by enumerating the uses, binding each to an approved algorithm set and a validated module, and measuring the estate against the result. SC-13 has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity. Outcomes elsewhere consume this baseline rather than reopening the control. TLS Encryption Enforcement's Minimum TLS Version/Cipher Suite Enforcement Policy and Secure File Transfer and Management Protocols' SSH/RDP Hardening for Remote Management Access both draw their permitted suites from here. Likewise, the Application and Artificial Intelligence domains' signing outcomes draw their signature algorithms from the same place.
- **Declined:** IA-7 is deliberately not claimed at this outcome. That control governs authentication of an operator to a cryptographic module rather than the selection or inventory of modules, so it is claimed by the sibling HSM and Hardware Root-of-Trust Management, where operator authentication to the module actually occurs.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the approved module, algorithm, and protocol baseline governs every cryptographic use the program has wherever it runs, and an isolated enclave needs its own published baseline and its own conformance scanning as much as a connected one does.
- **Cyber-Physical System (OT/ICS):** omitted. Fielded controllers and embedded devices generally expose no selectable algorithm set to configure against a baseline, matching the exclusion the Data Encryption capability's outcomes make for the same reason.

**Affected Components:**

- **Compute:** the hosts and their cryptographic libraries, whose modules are what the validated-module inventory is built from.
- **Storage/Database:** the data-at-rest cryptographic use the baseline names, held to the approved algorithms and key lengths rather than to the service's defaults.
- **Application/API:** the applications and services that would otherwise select their own algorithms, modes, and protocol versions.
- **Network Infrastructure:** the endpoints and devices whose negotiated protocol versions and cipher suites the data-in-transit half of the baseline governs.

**Security Impact:** High

#### DA-3.1.1: FIPS 140-Validated Module Selection and Inventory

**Description:** Identify every cryptographic module the program relies on, select those carrying a current FIPS 140-3 validation at the level the program's categorization requires, and maintain an inventory recording each module's certificate number, validated version, and the systems depending on it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-13 (full) mapping. A validation certificate covers a specific module version in a specific operational configuration, so a product that ships with a validated module but runs it outside FIPS mode, or that has been patched past the validated version, is not validated in the sense an assessor means. The inventory is more useful when it records that operating state alongside the certificate number.

Validations also lapse on their own schedule as modules move to the historical list. This is why the annual review carries an event-driven trigger on any change to a module's validation status rather than waiting for the next cycle.

#### DA-3.1.2: Approved Cryptographic Algorithm/Protocol Baseline Enforcement

**Description:** Publish the approved algorithms, key lengths, modes, and protocol versions permitted for each of the program's cryptographic uses in data at rest, data in transit, and key management, record the baseline and its exception path in the KMP, and configure the platform, service, and application settings that hold each use to it.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the substance of the outcome's SC-13 (full) mapping. It is the authoritative baseline the rest of the framework cites rather than a restatement of vendor guidance.

Writing the baseline by cryptographic use rather than as one estate-wide algorithm list is what keeps it applicable. The key-wrapping algorithm a key management service supports and the cipher suites a web tier can negotiate are not the same decision.

It is not tagged Automate because what is produced is the baseline and its configuration. The tool-driven inspection that measures conformance to it belongs to the sibling Non-Compliant Cryptographic Usage Detection and Remediation.

#### DA-3.1.3: Non-Compliant Cryptographic Usage Detection and Remediation

**Description:** Scan the program's services, endpoints, certificates, and key stores for algorithms, key lengths, and protocol versions outside the approved baseline, and drive each finding to either remediation or a recorded, time-bounded exception.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is what turns the baseline from a published statement into a measured one. It is tagged Automate for the tool-driven inspection that replaces a per-service manual configuration review.

Its highest-yield findings are rarely the services someone configured deliberately. Instead, they are the vendor appliance, the embedded library, and the internal test endpoint that were never in anyone's scope, which is why the scan runs against the estate rather than against a maintained list of in-scope systems.

Findings it cannot remediate become the exception population the baseline's exception path governs, and that population is also the starting inventory the sibling Post-Quantum Cryptography Readiness works from.

#### DA-3.1.4: NSA-Approved Cryptography for Classified Data

**Description:** Identify every cryptographic use that protects classified information and require NSA-approved cryptography for each in place of validated commercial modules alone, whether a Type 1 product or a Commercial Solutions for Classified (CSfC) layered solution built to an NSA-published capability package.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity contributes to the outcome's SC-13 (full) mapping. The control requires the type of cryptography each use demands. For classified information, national policy such as CNSSP 15 makes that NSA-approved cryptography, which FIPS 140-3 validation alone does not satisfy. The sibling activities still govern controlled unclassified information, including an IL5 enclave's data, where validated commercial modules are the requirement.

A CSfC solution is approved only as built to its capability package. Thus, a deviation in layering, component selection, or key management is a change requiring approval rather than an implementation choice. Keying material for Type 1 products comes through NSA's key management infrastructure under the Key Management Plan (KMP) rather than from the program's own key infrastructure.

### DA-3.2: Post-Quantum Cryptography Readiness

**Description:** Public-key cryptography protecting data today is exposed to an adversary willing to capture that traffic now and decrypt it once a cryptographically relevant quantum computer exists, which makes the transition a present design obligation rather than a future one. Inventory where the program depends on quantum-vulnerable public-key algorithms and the useful life of the data each one protects. Then plan the sequenced move to CNSA 2.0 algorithms against that inventory, and require new systems to be built so an algorithm can be replaced without rebuilding the system around it. Ultimately, the deliverable is a program that can change algorithms on notice, not one that has already changed them.

**NIST Control Mapping:** None

- **Declined:** no SP 800-53 Rev 5 control cleanly covers post-quantum transition planning. The catalog predates NIST's post-quantum standards and the CNSA 2.0 timeline, and none of its controls describes an algorithm-migration program, an inventory of quantum-vulnerable dependencies, or a crypto-agility design requirement. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped and recorded as forward-looking practice. SC-13 is not re-cited because the sibling FIPS 140 / Approved Cryptographic Module Baseline holds it full and this outcome changes what that baseline will say rather than adding a second determination of cryptographic uses. What is produced here is the migration sequence and the agility requirement, and the approved baseline is where each completed step becomes enforceable. SA-8 is not cited because the security-engineering-principles claim is held by the Application domain's system and services acquisition outcomes rather than reopened for one design property.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** quantum-vulnerable public-key cryptography is in use wherever the program runs, and the inventory, transition sequence, and agility requirement this outcome produces are planning work that does not depend on connectivity.
- **Cyber-Physical System (OT/ICS):** omitted for the same reason the sibling excludes it, since fielded equipment offers no algorithm substitution path. Even so, long-lived OT platforms are exactly the population a migration plan should record as unable to transition.

**Affected Components:**

- **Application/API:** the applications and services whose key exchange, signature verification, and certificate handling are where hardcoded algorithm identifiers foreclose agility.
- **Compute:** the hosts and cryptographic libraries the quantum-vulnerable dependency inventory is taken across.
- **Network Infrastructure:** the key exchange and handshake negotiation on the wire, which the transition changes and whose larger keys and signatures constrained links have to tolerate.
- **Storage/Database:** the long-lived data whose confidentiality lifetime decides how urgent the migration of the algorithm protecting it is.

**Security Impact:** Moderate

#### DA-3.2.1: Cryptographic Inventory for PQC Migration

**Description:** Inventory every place the program depends on quantum-vulnerable public-key cryptography, including key exchange, digital signatures, certificate chains, code signing, and key wrapping, and record for each the data it protects and how long that data must stay confidential.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This inventory answers a different question from FIPS 140-Validated Module Selection and Inventory (FIPS 140 / Approved Cryptographic Module Baseline) and should not be merged into it. That one records which modules the program may use, while this one records where quantum-vulnerable algorithms are actually in use and what depends on them.

The confidentiality lifetime recorded against each entry is what makes the inventory a prioritization tool rather than a list. Data whose sensitivity expires in months is not the harvest-now-decrypt-later target that data classified for decades is.

Third-party and vendor-embedded cryptography belongs in scope even though the program cannot change it, because those entries become the vendor engagements the transition plan has to open earliest.

#### DA-3.2.2: CNSA 2.0 Algorithm Transition Planning

**Description:** Sequence the program's move to CNSA 2.0 approved algorithms against the inventory's priorities and the timelines the transition guidance sets, identify the platform and vendor dependencies that gate each step, and record the resulting plan and milestones in the KMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Most of the plan's content is dependency management rather than cryptography. A program rarely gets to choose when its hardware security modules, identity platform, and certificate authorities will support the new algorithms, so the sequence has to follow what those suppliers deliver.

Hybrid and dual-algorithm modes are worth planning for explicitly as the interoperability bridge between transitioned and untransitioned components. The size and performance effects the new signature and key encapsulation algorithms bring to certificates, handshakes, and constrained links are worth planning for as well.

Symmetric cryptography and hashing move on a simpler path, generally a key-length and digest-size increase the approved baseline can carry directly. Separating that work from the public-key migration keeps the plan from stalling on its hardest part.

#### DA-3.2.3: Crypto-Agility Design Requirements

**Description:** Require that systems the program builds or acquires reference cryptographic algorithms through configuration rather than hardcoded identifiers, keep trust anchors and algorithm choices replaceable without a code change, and record the requirement so it is levied at design and acquisition rather than discovered at migration.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Agility is cheap when it is a design requirement and expensive when it is a retrofit. This is why the requirement is levied through the program's design reviews and acquisition language rather than raised as a finding against systems already built.

Four properties are worth naming concretely. First, algorithm identifiers are negotiated rather than fixed. Second, certificate and trust-anchor stores can hold more than one chain at a time. Third, protocol implementations tolerate larger keys and signatures. Fourth, nothing anywhere assumes that a key or signature fits a fixed-width field.

This requirement outlives the post-quantum transition that motivates it, since the next algorithm deprecation will use the same path.

### DA-3.3: Key Management Policies and Infrastructure

**Description:** Key material spread across per-service key stores gives the program as many key management practices as it has services, and none of them can be audited, rotated, or revoked centrally. Stand up the centralized key management service the program's workloads draw their keys from, and select the service tier that meets the protection level, availability, and throughput the program's key uses require. This outcome establishes and operates the key management infrastructure itself, leaving what runs on top of it to the sibling Key Lifecycle Automation.

**NIST Control Mapping:**

- **SC-12 (partial):** claimed for the establishment half of the control. This is the allocation the Data Encryption capability's Encryption Key Ownership and Control set out when it claimed the base partial for the requirements-determination half and named this outcome and the sibling Key Lifecycle Automation as holding the establishing and managing half. The three claims are tracked together, and none is independently sufficient. The two claims made in this capability are split by subject. What is established here is the infrastructure keys are generated in, stored in, and served from, while the generation, rotation, distribution, and destruction that run against that infrastructure over a key's life are Key Lifecycle Automation's.
- **Declined:** the base is cited alongside, rather than in place of, the enhancements this capability claims elsewhere, so none of them is reopened here. SC-12(1) belongs to Key Lifecycle Automation's Key Escrow and Recovery Procedures, and SC-12(2), SC-12(3), and SC-12(6) belong to HSM and Hardware Root-of-Trust Management. Each describes a property of the key material rather than the standing up of the service that holds it.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** workloads need a central key service wherever they run, and an enclave that cannot reach an external one stands up its own under a documented boundary rather than going without.
- **Cyber-Physical System (OT/ICS):** omitted. Fielded control equipment holds no key material the program provisions through this service, the same exclusion Encryption Key Ownership and Control records.

**Affected Components:**

- **Secrets Vault:** the key management service this outcome stands up and selects a tier for.
- **Compute:** the hosts and dedicated capacity the service runs on, whose regional or enclave-level redundancy decides whether a key service outage becomes a data outage.
- **Application/API:** the workloads that obtain and use keys through the central service rather than through local key stores.
- **Directory/Platform Core Infrastructure:** the identity platform the service authenticates against and the logging pipeline its key-operation records are written to.

**Security Impact:** High

#### DA-3.3.1: Centralized Key Management Infrastructure

**Description:** Deploy the program's central key management service, integrate it with the identity platform for authentication and with the program's logging pipeline for key-operation records, and make it the single source workloads obtain and use keys through rather than local key stores.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-12 (partial) mapping. Availability is the design constraint that decides the deployment rather than an operational afterthought. A key management service that every workload calls on every read is a dependency whose outage is indistinguishable from a total data outage, and the regional or enclave-level redundancy that prevents it is far cheaper to build in than to add later.

Programs spanning multiple environments should settle early whether a single service serves all of them or each environment runs its own with a documented boundary. An air-gapped enclave cannot reach an external key service at all, and it will otherwise acquire an undocumented second key management practice by necessity.

#### DA-3.3.2: Vault Service Tier Selection

**Description:** Select the key management and secrets vault service tier that meets the program's required FIPS 140-3 validation level, hardware protection, availability, and transaction throughput, and record the selection and its rationale in the KMP.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: High

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Tier is the decision with the longest tail in this outcome, because it fixes the hardware protection level, the availability guarantee, and the per-operation throughput ceiling. Migrating key material between tiers after the fact is a re-encryption exercise across every resource holding a key from the old one.

Its recurring cost is rated High because dedicated and hardware-backed tiers are priced as standing capacity rather than per use. The program pays this cost continuously, and it should size the tier against the protection level the FIPS 140 / Approved Cryptographic Module Baseline requires rather than against current transaction volume.

Where that required protection level implies a dedicated hardware module, the tier decision made here is what commits the program to the sibling HSM and Hardware Root-of-Trust Management.

### DA-3.4: HSM and Hardware Root-of-Trust Management

**Description:** A key generated in software can be copied by anyone who reaches the memory holding it, and no policy above that layer changes the fact. Deploy the hardware security modules that generate and hold the program's most consequential keys, so the private material never exists outside the module's boundary. Where the platform provides hardware roots of trust, use them to generate and attest keys, and control and record who is authenticated to those modules and what they did there. This is the hardware floor beneath the rest of the capability's key management.

**NIST Control Mapping:**

- **SC-28(3) (full):** the framework's only citation of that enhancement, which the Data Encryption capability allocated here twice. Default Data at Rest Encryption declined it on the stated reasoning that protected storage for key material is this capability's infrastructure rather than that outcome's default, and Encryption Key Ownership and Control repeated the reservation by name. It is full because the hardware-protected key store this outcome deploys is the protected storage the enhancement asks for. The sibling Key Management Policies and Infrastructure's software key stores derive their protection from it through the tier selected in Vault Service Tier Selection rather than constituting a second, separately-claimed store.
- **SC-12(2) (partial), SC-12(3) (partial):** claimed for the production of symmetric and asymmetric keys inside validated hardware, the enhancements Encryption Key Ownership and Control left available to the capability implementing them. They are partial because the control and distribution those enhancements also require are exercised over a key's life by the sibling Key Lifecycle Automation, and the claims are tracked together.
- **SC-12(6) (partial):** claimed for the program's physical retention of key material used by externally provided services. Encryption Key Ownership and Control decides which data held by an external provider requires program-controlled keys under its own SC-12 (partial) claim, and the two are tracked together.
- **IA-7 (partial):** the framework's only citation of that control, claimed because HSM Access Control and Audit Logging implements exactly the authentication of an operator to a cryptographic module and the verification that the operator holds the role being assumed. It is partial because the program's software cryptographic modules authenticate their callers through the identity platform and the key management service's own access policy rather than through a module-level operator role. The sibling FIPS 140 / Approved Cryptographic Module Baseline expressly declined the control for that reason.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the program's most consequential keys need a hardware boundary wherever they are generated and held, whether that is an appliance in a rack or a dedicated cloud HSM instance.
- **Cyber-Physical System (OT/ICS):** omitted. Fielded equipment does not participate in the program's hardware key infrastructure.

**Affected Components:**

- **Cryptographic Hardware/HSM:** the modules and platform roots of trust this outcome deploys, provisions through a witnessed ceremony, and controls operator access to.
- **Secrets Vault:** the key management service bound to those modules so keys designated for hardware protection are generated and retained inside the module boundary.
- **Application/API:** the workloads that consume hardware-held keys and the attestation evidence that a given key was generated in, and remains resident in, that hardware.

**Security Impact:** High

#### DA-3.4.1: HSM Deployment and Provisioning

**Description:** Deploy the program's hardware security modules or dedicated cloud HSM instances, complete the initial provisioning ceremony that establishes their administrative roles and partitions, and bind the key management service to them so keys designated for hardware protection are generated and retained inside the module boundary.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: High

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-28(3) (full) and SC-12(6) (partial) mappings. The provisioning ceremony is the part most often underestimated, since it is a scheduled, witnessed event with named role holders, split administrative credentials, and a written record. Redoing it after the fact because the roles were assigned informally means re-keying whatever the module has already protected.

Backup and disaster recovery for the module deserve a decision at the same time. A module whose key material cannot be cloned to a peer is a single point of total data loss. On the other hand, a module whose backup can be restored anywhere weakens the physical control the outcome claims. The balance between those belongs in the KMP alongside the escrow arrangements the sibling Key Lifecycle Automation defines.

#### DA-3.4.2: Hardware Root-of-Trust Key Generation and Attestation

**Description:** Generate the program's designated symmetric and asymmetric keys inside the hardware module or platform root of trust so private material is never exported in the clear, and require attestation evidence that a given key was generated in and remains resident in that hardware.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SC-12(2) and SC-12(3) (partial) mappings. Attestation is what separates a key that is hardware-protected from a key that is merely asserted to be. Without it, the program has a configuration setting where it believes it has a control, which is the same distinction the Data Encryption capability's Confidential Computing and Column Level Encryption draws for enclave workloads.

Non-exportability is a property set at key creation and cannot be added afterward. A key generated exportable for convenience during integration stays exportable for its whole life unless it is regenerated, which makes the creation-time attribute worth verifying rather than assuming.

The algorithms and key lengths generated here are the ones the sibling FIPS 140 / Approved Cryptographic Module Baseline permits rather than the module's defaults.

#### DA-3.4.3: HSM Access Control and Audit Logging

**Description:** Authenticate every operator to the module in a defined administrative or cryptographic-user role, require quorum authorization for the module operations that would alter its configuration or its key material, and forward the module's own audit log to the program's central log store.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's IA-7 (partial) mapping, since the module authenticating its operators and verifying the role each is entitled to assume is precisely what that control requires.

Quorum, or M-of-N, authorization for destructive and configuration-changing operations is the mechanism worth insisting on. A module whose administrative role one person can exercise alone reintroduces, at the hardware layer, exactly the concentration the sibling Key Access Separation of Duties exists to remove. The split credentials that quorum depends on are established during the provisioning ceremony rather than added later.

The module's log is exported rather than read in place because an HSM's internal log has finite capacity and no independent retention. Once forwarded, it becomes an input to the sibling Key Access Monitoring rather than a second detection surface maintained here.

### DA-3.5: Key Lifecycle Automation

**Description:** Rotation performed by hand happens late, happens inconsistently, and eventually stops happening altogether, while key material nobody can recover is a data loss waiting for the day it is needed. Automate rotation on the cadence each key's use requires, and structure the program's keys into a hierarchy with a defined path for customer-supplied key material. Then provision and configure the customer-managed keys the encryption decisions call for, and establish the escrow and recovery procedures that keep encrypted information reachable when key material is lost. This outcome covers the operational life of the key material the sibling infrastructure outcomes create and hold.

**NIST Control Mapping:**

- **SC-12 (partial):** claimed for the managing half of the control, the second of the two claims the Data Encryption capability's Encryption Key Ownership and Control assigned to this capability. That outcome named this outcome, its CMK Provisioning and Configuration activity, and the sibling Key Management Policies and Infrastructure as holding the establishing and managing side. The sibling holds the infrastructure, while this outcome holds the rotation, distribution, and destruction that run against it. All three claims are tracked together with the requirements-determination claim that outcome retains.
- **SC-12(1) (full):** the framework's only citation of that enhancement, which Encryption Key Ownership and Control's guidance left available by name. Key Escrow and Recovery Procedures is exactly the maintenance of information availability in the event of key loss the enhancement describes, and no part of that obligation is held elsewhere.
- **Declined:** IA-5(6) is not claimed here. The rotation this outcome performs is deliberately distinct from the Identity domain's Automated Secret Rotation (Secrets and Credentials Protection), which rotates non-person-entity authenticators stored in the vault under that enhancement. What is rotated here is cryptographic key material, and the two run on separate cadences against separate objects even where they share a vault.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** rotation cadences, key hierarchy, customer-managed key provisioning, and escrow attach to key material wherever the program holds it.
- **Cyber-Physical System (OT/ICS):** omitted on the same basis as the sibling outcomes, since fielded equipment holds no key material this lifecycle runs against.

**Affected Components:**

- **Storage/Database:** the stores and databases bound to a customer-managed key by data class, and the population a re-encryption has to be scheduled across when a key rotates.
- **Compute:** the workloads encrypting under the keys this outcome provisions, rotates, and escrows.
- **Application/API:** the applications that must resolve a key by identifier rather than by pinned version for rotation to be safe.

**Security Impact:** Moderate, because lapsed rotation and unrecoverable keys materially raise risk, while the key management infrastructure, the HSM boundary, and the manual procedures recorded in the KMP give partial coverage.

#### DA-3.5.1: Automated Key Rotation

**Description:** Configure automatic rotation for every key the program manages at the cadence its key use and classification tier require, so that a new key version is issued and adopted without an operator initiating it, and record the cadences in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-12 (partial) mapping. It is tagged Automate because the key service executes the rotation on a schedule rather than an operator who has to remember it.

Rotation is only safe where the consumers of a key follow it. Thus, the prior condition is that applications resolve a key by its identifier rather than by a pinned version, and that data encrypted under a superseded version stays decryptable until it is re-encrypted. A rotation policy enabled without checking both produces an outage on the first cycle rather than on the first incident.

Rotation cadence and re-encryption of existing data are separate decisions worth recording separately. Rotating the key that wraps a data key is fast, while re-encrypting the data itself is a bulk operation that has to be scheduled.

#### DA-3.5.2: Key Hierarchy and BYOK

**Description:** Define the program's key hierarchy, separating root and key-encryption keys from the data-encryption keys they wrap, establish the bring-your-own-key (BYOK) path for importing externally generated key material under that hierarchy where the program must originate its own keys, and document the hierarchy and BYOK path in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-12 (partial) mapping. A hierarchy is what makes rotation affordable, because rotating a key-encryption key re-wraps a small number of data keys, while rotating a data-encryption key directly touches everything it ever encrypted. A flat key structure forecloses that difference permanently.

The bring-your-own-key path carries a real obligation of its own. The program becomes responsible for generating that material securely, transporting it under an approved wrapping key, and retaining a copy. A program that imports key material without a tested recovery path has taken on the availability risk of customer-managed keys without the recovery half that offsets it.

#### DA-3.5.3: CMK Provisioning and Configuration

**Description:** Provision the customer-managed keys the classification-to-key-ownership mapping calls for, and configure each storage service, database, and workload to encrypt under the key its data class requires rather than under the platform default.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is the implementation the Data Encryption capability's Encryption Key Ownership and Control names by name. That outcome decides which data classes require program-held keys, and this one provisions those keys and binds resources to them.

Its results are what the Encryption Compliance Monitoring and Enforcement activity reads when it reports a resource encrypted under the wrong key ownership tier. Therefore, the key naming and tagging scheme used here is chosen to be machine-readable by that check rather than for operator convenience.

Granularity is the decision to make deliberately, since one key per data class is auditable and one key per resource is precise. The cost, rotation burden, and blast radius of a compromised or destroyed key all move with that choice.

#### DA-3.5.4: Key Escrow and Recovery Procedures

**Description:** Establish and test the procedures for retaining, protecting, and recovering escrowed key material when an operational key is lost, destroyed, or rendered unusable, define who may authorize a recovery and under what conditions, and record the procedures in the KMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-12(1) (full) mapping. Escrow is the control most likely to be documented and never exercised, and an untested recovery procedure has the same value as no procedure on the day it is needed. This is why the annual cadence is a rehearsal against real escrowed material rather than a re-read of the document.

Escrow also runs directly against the reason customer-managed keys were adopted, since key material a second party can recover is key material a second party can use. The resolution lies in the authorization conditions rather than in the storage. Specifically, recovery requiring multiple named authorities under the separation the sibling Key Access Separation of Duties enforces preserves the property the escrow would otherwise give away.

The Operate pillar's Backup Encryption Key Lifecycle Management draws its arrangements from these procedures rather than defining a parallel escrow for backup keys.

### DA-3.6: Key Access Separation of Duties

**Description:** Concentrating the ability to authorize a key operation and the ability to perform it in one person makes every other key control conditional on that person's intent. Separate the roles that manage keys, use keys, and audit key use so no single identity holds more than one of them. Then monitor key operations so that use of those privileged functions leaves a record independent of whoever performed it. The separation is what makes that record meaningful, since an operator who can also alter the logging configuration has not been audited.

**NIST Control Mapping:**

- **AC-5 (partial):** claimed for one specific separation, namely that the identity authorizing or requesting a cryptographic key operation is neither the identity that performs it nor the identity that audits it. This is a further, distinct slice of a control the framework has already split by subject. The Application domain's Approver and Reviewer Audit Log holds AC-5 (partial) for the separation of the approving identity from the authoring identity on a code change. Its guidance records that the Identity domain's administrative role separations are claimed there under AC-6 rather than under AC-5. What is added here is the key custodian separation, which neither of those covers, and the claims are tracked together. The role definitions this outcome binds to key permissions are drawn from the Identity domain's Privileged Access Control rather than defined again, and elevation into a key custodian role runs through Just in Time Access on that domain's existing terms.
- **AC-6(9) (partial):** the framework's only citation of that enhancement, claimed for the logging of privileged key operations specifically, the estate-wide logging of privileged function execution across the program's other administrative surfaces being an Operate pillar obligation rather than one satisfied here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the manage, use, and audit roles are separated in whichever key management service and identity platform the program operates, an isolated enclave included.
- **Cyber-Physical System (OT/ICS):** omitted. The key roles this outcome separates exist only in the program's key management infrastructure.

**Affected Components:**

- **Privileged Access Management:** the role assignments and elevation path through which the custodian, user, and auditor separations are held.
- **Secrets Vault:** the key management service whose permissions carry the separation and whose operations and administrative actions are logged.
- **Cryptographic Hardware/HSM:** the modules whose own audit records are folded into the same monitoring, so administrative action taken at the hardware layer is visible alongside action taken through the service.

**Security Impact:** Moderate, since one identity holding every key role weakens every other key control, but HSM access logging and audit log integrity protection still leave an independent record of what that identity did.

#### DA-3.6.1: Separation of Duties Enforcement

**Description:** Define the key management, key usage, and key audit roles, assign each to distinct identities in the key management service and the identity platform, and configure the permissions so that no identity can both authorize and perform a key operation.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-5 (partial) mapping. The separation has to survive the platform's own escape hatches, since a subscription or tenant owner who can rewrite the key service's access policy holds every role at once, regardless of what the role assignments say. Closing that path is usually the substantive work rather than defining the roles.

A program too small to staff three distinct roles records that condition and its compensating arrangement rather than collapsing the roles silently. This is the same disposition the Application domain's Separation-of-Duties Validation takes for a change with no eligible second approver, because the exception is a staffing fact the AO should see.

#### DA-3.6.2: Key Access Monitoring

**Description:** Log every key operation and administrative action against the key management service and its modules with the initiating identity, the key and operation invoked, and the result, and alert on the operations that indicate misuse, including bulk decryption, key export attempts, policy changes, and deletion.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6(9) (partial) mapping. Key use is high-volume and mostly uninteresting, so the alerting is written against changes in pattern and against the small set of operations that are rare by nature, rather than against the operation count. The operations worth naming individually are the ones that are irreversible or that would precede exfiltration.

The records land in the program's central log store and are correlated by the Operate pillar rather than in a monitoring stack built here. They include the module-level records the sibling HSM Access Control and Audit Logging forwards, so administrative action taken at the hardware layer is visible alongside action taken through the service.

### DA-3.7: Certificate Policies and Integration

**Description:** Every mutual TLS handshake, signed artifact, and certificate-authenticated service account in the program presupposes an issuer that can be trusted to have checked who was asking. Stand up the certificate management infrastructure that issues, stores, and distributes the program's certificates, and integrate it with the internal and external certificate authorities that anchor them, defining which authority issues for which purpose. This outcome is the source of the certificates other domains consume, and it establishes the issuance side of the program's PKI rather than any one relying party's trust configuration.

**NIST Control Mapping:**

- **SC-17 (partial):** claimed for the issuance and certificate-authority integration slice of the control, one of three the framework splits by subject. The Identity domain's Server and Services Authentication holds SC-17 (partial) through its Client Application Certificate Trust activity for the relying party's selection of trust anchors and acceptable client certificates. The sibling Certificate Lifecycle and Revocation holds it for revocation and status publication, and this outcome holds the issuing infrastructure and the authority relationships behind it. The three are tracked together, and none is independently sufficient. The Identity domain set that allocation rather than leaving it to be assumed here. Server and Services Authentication's guidance states that the issuance, distribution, and lifecycle of those certificates are owned by the Data domain's key management, and Certificate-Based Credentials (Application and Service Account Identities) makes the same statement for the service-account certificates it issues under IA-5(2).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** every environment running mutual TLS, signed artifacts, or certificate-authenticated service accounts needs an issuing authority and a certificate service behind it, an enclave operating its own rather than chaining to an external one.
- **Cyber-Physical System (OT/ICS):** omitted. The constrained certificate lifecycle for OT and legacy devices is owned by the Identity domain's OT/Legacy Device Identity Controls, which adapts issuance to what those devices can hold.

**Affected Components:**

- **PKI/Certificate Authority:** the issuing and chained-to authorities, the trust relationships between them, and the certificate profiles and issuance policy this outcome defines.
- **Application/API:** the certificate management service itself and the applications and service accounts it issues to.
- **Cryptographic Hardware/HSM:** the private keys this infrastructure's certificate authorities sign with are held here under the sibling HSM and Hardware Root-of-Trust Management rather than in the certificate service's own software store. The signature algorithms and key lengths it issues under come from the approved cryptographic baseline rather than the service's defaults.
- **Network Infrastructure:** the endpoints and gateways that present the certificates this infrastructure issues and distributes.

**Security Impact:** High

#### DA-3.7.1: Certificate Management Infrastructure

**Description:** Deploy the certificate management service that requests, issues, stores, and distributes the program's certificates, integrate it with the key management service so private keys are generated and held under program key infrastructure, and define and document in the KMP the certificate profiles and issuance policy each certificate purpose uses.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: High; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the issuance half of the outcome's SC-17 (partial) mapping. Certificate profiles are where the security properties actually live, since the validity period, key usage extensions, subject alternative name constraints, and permitted algorithms are all set there. A program with one permissive profile serving every purpose has no meaningful issuance policy, no matter how well its authorities are protected.

Short validity periods are the design choice that makes the sibling Certificate Lifecycle and Revocation's job smaller. A certificate that expires in weeks limits the damage of a compromise the revocation infrastructure never learns about. However, short validity periods are only practical once the sibling Automated Certificate Renewal is running.

#### DA-3.7.2: Certificate Authorities Integration

**Description:** Establish the program's trust relationships with its internal issuing authority and with the enterprise, Government, or commercial authorities it chains to or relies on, and define which authority issues for which certificate purpose.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the certificate-authority half of the outcome's SC-17 (partial) mapping. The purpose-to-authority assignment is worth settling explicitly rather than by habit, since internal service certificates, externally presented endpoints, code signing, and person-entity credentials each have a different correct answer. For example, the enterprise PKI the program's person credentials come from through the Identity domain's External PKI Trust and Sponsorship is generally not the authority that should be issuing short-lived workload certificates.

An offline or hardware-protected root with online issuing authorities beneath it is the arrangement worth building. A root whose key is reachable from a running service is a root whose compromise invalidates every certificate the program has issued.

### DA-3.8: Automated Certificate Renewal

**Description:** Certificate outages are almost never caused by a decision, but by a renewal nobody was assigned and a binding nobody updated. Automate the renewal of the program's certificates ahead of expiry and the rebinding of each renewed certificate into the services presenting it, so that neither step depends on an operator noticing a date. This is the mechanism that makes the short validity periods the program's issuance policy sets operationally survivable.

**NIST Control Mapping:** None

- **Declined:** this outcome does not independently satisfy a distinct NIST control. SC-17 is held partial by the sibling Certificate Policies and Integration for issuance and certificate-authority integration and by the sibling Certificate Lifecycle and Revocation for revocation and status publication. Renewal is the mechanism that carries out what those two outcomes decide rather than a further slice of the control's substance. Under the Full vs. Partial Satisfaction rule in the introduction's Control Mapping Methodology, an outcome that delivers an already-claimed control's decisions rather than contributing new control satisfaction is not re-cited, the same disposition the Identity domain's Single Sign on (SSO) records. The Data Encryption capability's TLS Certificate Deployment Across Data Services names this outcome as owning the renewal and binding machinery for the certificates it installs, which is the relationship this outcome exists to serve.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** certificates expire on the same schedule in every environment, and an enclave without an external renewal path runs the certificate service's native renewal against its own authority.
- **Cyber-Physical System (OT/ICS):** omitted. Certificate lifecycle for OT and legacy devices is bound to the maintenance windows the Identity domain's OT/Legacy Device Identity Controls governs rather than to an automated renewal agent.

**Affected Components:**

- **Application/API:** the services whose certificates are renewed and which have to pick up and present the renewed copy rather than the expired one still in memory.
- **Virtual Machine/Server:** the hosts carrying the renewal agent and the certificate stores it writes to.
- **Load Balancer/Reverse Proxy/API Gateway:** the terminating tier where the renewed certificate most often fails to be rebound, and where a reload cannot always be taken without dropping connections.

**Security Impact:** Low, because its absence causes availability outages rather than a path to compromise, and certificate expiry monitoring and alerting already catch the renewal a missing automation would miss.

#### DA-3.8.1: Automated Renewal Configuration

**Description:** Configure automated renewal for every certificate the program issues, triggered at a defined interval ahead of expiry through the certificate service's native renewal or an ACME-style agent, so that renewal completes without an operator initiating it.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Automate for the renewal the certificate service executes on schedule in place of an operator tracking expiry dates.

The renewal lead time is set as a multiple of the certificate's validity period rather than as a fixed number of days, so that a certificate valid for weeks is not renewed on the same schedule as one valid for a year. The lead time is also set wide enough that a failed renewal has room for several retries before expiry becomes an outage.

Certificates the program does not issue itself, and certificates on appliances that accept no renewal agent, are the residual population this activity cannot reach. They are handed to the sibling Certificate Lifecycle and Revocation's monitoring rather than left assumed covered.

#### DA-3.8.2: Automatic Certificate Binding

**Description:** Configure each service, load balancer, and gateway to pick up its renewed certificate and reload without manual intervention, so that a certificate renewed by the service is also the certificate actually presented on the wire.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Automate for the rebinding and reload the platform performs on renewal. It is separated from the renewal itself because the two fail independently. The classic certificate outage is a certificate that renewed correctly and was never rebound, which leaves the expired copy in the service's memory while the valid one sits unread on disk.

Verification belongs to this activity rather than to monitoring, meaning the binding is confirmed by observing what the endpoint actually presents after a reload rather than by the renewal job reporting success.

Services that cannot reload without dropping connections are the ones to identify first, since their binding has to be sequenced through the program's change process rather than triggered on renewal.

### DA-3.9: Certificate Lifecycle and Revocation

**Description:** A certificate is trusted until something authoritative says otherwise, and a program that cannot see what it has issued cannot know what it needs to withdraw. Watch the program's certificates for approaching expiry, unexpected issuance, and configuration that will fail validation, and maintain an inventory and view of that estate showing what exists and what is at risk. Additionally, operate the procedures that revoke a certificate and publish its status where relying parties will actually check. Revocation is the half of the lifecycle that only matters after something has gone wrong, which is why it is built before it is needed.

**NIST Control Mapping:**

- **SC-17 (partial):** claimed for the revocation and status-publication slice, the third of the three subject slices the framework splits that control into. The other two are the sibling Certificate Policies and Integration's issuance and certificate-authority claim and the Identity domain's Server and Services Authentication claim for a relying party's trust-anchor configuration. The three are tracked together, and none is independently sufficient. The status infrastructure this outcome publishes is what the Identity domain's Credential Status Checking (OCSP/CRL) queries and what External Credential Validation and Revocation Checking checks externally issued credentials against. As a result, a revocation performed here is only effective to the extent those checks are enabled at the relying parties.
- **Declined:** IA-5(2) is not claimed. The public key-based authentication enhancement is held by the Identity domain's credential outcomes, and what is contributed here is the revocation state their validation consumes rather than a second claim on the authentication itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the certificate estate is watched and revocation status published wherever the program issues and presents certificates, an enclave distributing that status through offline CRLs or locally cached data.
- **Cyber-Physical System (OT/ICS):** omitted on the same basis as the sibling issuance outcome, OT and legacy certificate lifecycle being owned by OT/Legacy Device Identity Controls.

**Affected Components:**

- **Application/API:** the services whose presented certificates are watched for approaching expiry, weak or non-compliant profiles, and chain or hostname faults.
- **Virtual Machine/Server:** the hosts carrying self-signed, vendor-supplied, and directly obtained certificates the issuing service has no record of, which are the unmanaged population the inventory measures.
- **Network Infrastructure:** the endpoints scanned for what they actually present rather than for what the issuing service believes they hold.
- **PKI/Certificate Authority:** the authorities that perform a revocation and the CRL and OCSP responders that publish its status within the defined interval.

**Security Impact:** Moderate, since a compromised certificate stays trusted without a working revocation path, but short validity periods and the issuance controls in the certificate infrastructure limit how long that trust lasts.

#### DA-3.9.1: Certificate Monitoring and Alerting

**Description:** Monitor the program's certificate estate for approaching expiry, unexpected or unauthorized issuance, weak or non-compliant profiles, and chain or hostname configurations that will fail validation, and alert the owning team with enough lead time to act.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries part of the outcome's SC-17 (partial) mapping. Monitoring runs against what endpoints actually present rather than against the issuing service's records. The certificates that cause outages and findings are disproportionately the ones the program did not issue, such as self-signed certificates left on internal data services, vendor-supplied appliance certificates, and certificates a team obtained directly from a public authority.

Unexpected issuance is worth alerting on independently of expiry, since a certificate issued for a program hostname by an authority the program did not authorize is a finding of a different kind entirely.

#### DA-3.9.2: Certificate Inventory and Dashboard Maintenance

**Description:** Maintain the authoritative inventory of the program's certificates with their owner, purpose, issuing authority, expiry, and binding location, and present it as a dashboard showing coverage, upcoming expirations, and non-compliant or unmanaged certificates.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is tagged Visualize for the estate view it presents to the certificate owners and the security organization. Recorded ownership is the field that determines whether the dashboard produces action, since an expiry alert routed to a distribution list nobody reads has the same effect as no alert, and ownership is also the field most likely to be stale after a reorganization.

The unmanaged population is the most useful single number the view can carry. It counts certificates observed on endpoints that the issuing service has no record of, and so it measures the gap between what the program manages and what it actually runs on.

#### DA-3.9.3: Revocation Procedures

**Description:** Establish and exercise the procedures for revoking a certificate on compromise, decommissioning, or role change, define who may authorize a revocation, publish the resulting status through the program's CRL and OCSP responders within a defined time, and document the revocation procedures in the KMP.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the substance of the outcome's SC-17 (partial) mapping. Publication latency is the number that decides whether revocation is a control or a record. A relying party caching a certificate revocation list for a day will accept a revoked certificate for that day, so the procedures state the maximum acceptable interval rather than leaving it at the responder's default.

The procedure is exercised on decommissioning and role change as well as on compromise. A program that only revokes during incidents accumulates valid certificates for systems that no longer exist, and those are the credentials an incident later uses.

Revocation is coordinated with the sibling Automated Certificate Renewal so that a revoked certificate is replaced rather than simply withdrawn. It is also coordinated with the Operate pillar's incident response where the revocation is part of a containment action.

### DA-3.10: Secrets Vault Access Controls

**Description:** The vault is where the program concentrates the credentials and key material that reach everything else, which makes its own access policy the highest-leverage authorization decision in the domain. Configure that access policy so each principal reaches only the secrets and key operations its function requires. Additionally, give workloads a path to the vault based on platform-native identity and time-bounded elevation rather than a standing credential that has to be stored somewhere first. A vault reached by a long-lived credential in a configuration file has relocated the problem rather than solved it.

**NIST Control Mapping:**

- **AC-6(1) (partial):** claimed for the authorization of access to the vault's security functions and to the cryptographic key management information it holds, which the control names expressly as security-relevant information. This is a further subject slice of an enhancement the framework already claims once, since the Device and Infrastructure domain's Security Team Visibility holds it for the security organization's authorized access to asset inventory, discovery, and tagging information. The two are disjoint by subject and tracked together.
- **Declined:** AC-3(7) is deliberately not claimed. The Identity domain's Non-Privileged Access Control and Privileged Access Control hold that enhancement jointly for the two halves of the program's role model and state that they are tracked together to satisfy it, and what this outcome does is bind vault resources to roles that model already defines rather than establish a third role model.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the vault concentrates the credentials and key material that reach everything else in every environment it is deployed to, and its access policy is the authorization decision that has to be right in each of them.
- **Cyber-Physical System (OT/ICS):** omitted. OT and legacy devices do not authenticate to the program's vault.

**Affected Components:**

- **Cloud Workload/Native Platform Identity:** the platform-native identity a workload presents to the vault, established by the Identity domain's Cloud Workload Identities rather than by a parallel local identity store the vault maintains itself.
- **Privileged Access Management:** the time-bounded elevation through which human access to vault secrets and key operations is obtained, which is Just in Time Access's on that domain's existing terms rather than a standing assignment held here.
- **Application/API:** the workloads whose reach into the vault is scoped to the specific secrets, keys, and operations their function requires.
- **Secrets Vault:** the service whose access policy, layout, and permission granularity this outcome configures.

**Security Impact:** High

#### DA-3.10.1: Secrets Vault Access Policy Configuration

**Description:** Configure the vault's access policy to grant each principal only the specific secrets, keys, and operations its function requires, separate managing a secret from reading it and using a key from exporting or deleting it, and document the access policy in the KMP.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AC-6(1) (partial) mapping. The distinction that matters most is between managing a secret and reading it, because the two are commonly bundled into a single administrative permission, yet an operator who needs to rotate a credential rarely needs to see its value.

Scope granularity is decided at the same time as the vault layout, since a policy can only be as precise as the boundaries the vault offers. A single vault holding every secret in the program forces every policy to be written at that vault's granularity. Separate vaults per environment and per trust boundary are what make the policy expressible.

Where the same permission also grants a key operation, the duty separations the sibling Key Access Separation of Duties defines take precedence over convenience.

#### DA-3.10.2: Secrets Vault Workload Identity and JIT Access

**Description:** Configure workloads to authenticate to the vault using their platform-native identity rather than a stored credential, and require human access to vault secrets and key operations to be obtained through time-bounded elevation rather than held as a standing assignment.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity consumes rather than rebuilds the Identity domain's mechanisms. The native workload identity a workload presents is established by Cloud Workload Identities, and the time-bounded elevation a human obtains comes from Just in Time Access. What is delivered here is the vault-side configuration that will accept the first and require the second.

It closes the bootstrapping problem the vault otherwise creates, where the credential used to reach the vault is itself a stored secret with nowhere protected to live. This is the same condition Native/Local Credential Elimination works to remove elsewhere in the estate.

Standing human access to a production vault is the assignment to eliminate first, since it is both the most valuable target and the one least often exercised.

### DA-3.11: Secrets Vault Network Security Hardening

**Description:** A vault with a correct access policy but a management endpoint that answers from the public internet leaves an attacker free to attempt authentication continuously from anywhere. Place the vault behind a private endpoint and restrict its firewall to the networks and services with a reason to reach it. Then disable the public path entirely, so the private route is the only route rather than the preferred one. Here, network isolation is defense in depth beneath the access policy, not a substitute for it.

**NIST Control Mapping:**

- **SC-7(21) (partial):** claimed for the isolation of the program's key and secrets infrastructure as a system component, which is what the enhancement describes, namely employing boundary protection to isolate a defined component supporting a defined function. It is a second subject slice of an enhancement the Network and Environment domain's Network Topology Design and Subnet Allocation and Segmentation Plan already claims partial for the mission-differentiated isolation of high-risk workload classes into their own macro boundaries. That claim governs how the program's network is divided, while this one governs the isolation of a single named service whose compromise reaches every other, and the two are tracked together.
- **Declined:** the general boundary-protection base SC-7 is not reopened, being held by that same outcome for the program's overall boundary architecture, and what is added here is specific to the vault rather than a further statement about the network.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the vault is placed behind a private endpoint and its firewall restricted to the networks and services with a reason to reach it wherever the service is hosted, with the public path then disabled entirely.
- **Air-Gapped/Isolated:** retained rather than excluded, because a vault inside an enclave is still reachable from more of that enclave than it should be until its firewall says otherwise.
- **Cyber-Physical System (OT/ICS):** omitted. OT network isolation is governed by the IT/OT zone and conduit segmentation the Network and Environment domain owns.

**Affected Components:**

- **Private Connectivity/Dedicated Circuit:** the private endpoint and its private name resolution, which become the only route to the vault once public network access is disabled.
- **Application/API:** the vault's own service and management endpoints, and the workloads and pipelines whose sources the firewall has to admit by exception rather than by default.
- **Identity Platform:** the platform services the vault is integrated with, whose trusted-services exemptions in the vault firewall deserve individual scrutiny rather than a broad allowance.

**Security Impact:** Moderate, since an exposed vault endpoint invites continuous authentication attempts, but the vault access policy and the program's external boundary still stand between that endpoint and the secrets it holds.

#### DA-3.11.1: Secrets Vault Private Endpoint and Firewall

**Description:** Provision a private endpoint for the vault inside the program's network and configure its firewall to accept traffic only from the subnets, services, and administrative networks with an established need, denying all other sources by default.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SC-7(21) (partial) mapping. Private name resolution is the part that silently fails, because a client resolving the vault's hostname to its public address will route around the private endpoint while every firewall rule reads as correct. Thus, the private DNS integration is verified from an actual client rather than assumed from the endpoint's provisioning state.

Platform service exemptions in the vault firewall deserve individual scrutiny, since a broad trusted-services allowance is frequently wide enough to admit any tenant of that platform rather than only the program's own instances of it.

#### DA-3.11.2: Public Network Access Disablement

**Description:** Disable the vault's public network access entirely once private connectivity is verified, so the private endpoint is the only path to the service rather than an additional one, and confirm that the public endpoint no longer answers.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A private endpoint added while the public one stays enabled changes nothing about the vault's exposure. This is why this activity stands on its own, with its own verification, rather than as a step inside the previous one.

The administrative and break-glass path is established over the private network before the public path is disabled, since otherwise the operator who needs to re-enable it will be locked out by the same change. That path is recorded in the KMP alongside the emergency access arrangements the Identity domain governs.

Sequencing matters more than difficulty here. The setting itself is a single toggle, and every complication comes from a client or pipeline nobody knew was reaching the vault from outside.

### DA-3.12: Secrets Vault Protection and Monitoring

**Description:** The vault can be lost as completely by deletion as by compromise, and either loss takes with it the key material every encrypted store depends on. Enable the recovery window and purge protection that make deletion of the vault or its contents reversible for a defined period and resistant to an attacker or an operator acting alone. Additionally, monitor the vault service itself for the access patterns, configuration changes, and threat signals that indicate it is under attack. The scope here is the vault infrastructure, not the behavior of the non-person entities consuming secrets from it.

**NIST Control Mapping:**

- **SI-4 (partial):** claimed for monitoring of the vault and key management infrastructure, a further subject slice of a control the framework splits across many domains by the surface each monitors rather than claiming once at the base. It completes a division the Identity domain stated in advance. Secrets and Credentials Protection's guidance assigns the monitoring of the vault infrastructure itself to the Data domain. Its Secrets Continuous Monitoring activity records that it is deliberately scoped to how non-person entities consume and rotate vaulted secrets rather than to the health and integrity of the vault and HSM system itself. That activity describes this as a cross-pillar outcome, and this outcome is that one.
- **Declined:** no control claim is made for Secrets Vault Deletion Protection, because SP 800-53 Rev 5 has no control describing an anti-purge or recovery-window safeguard on a service. CP-9 obliges backups of information and protection of the backup copies rather than a reversible-deletion property of the store itself. SC-12(1) is the availability of information when keys are lost and is claimed full by the sibling Key Lifecycle Automation's Key Escrow and Recovery Procedures. Forcing either onto this scope would misstate what the activity does. Following the practice the Device and Infrastructure domain's Security Team Visibility established for an unmappable dimension, that activity is left unmapped rather than assigned a plausible-sounding identifier.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the vault can be deleted as completely as it can be compromised in any environment it runs in, so the recovery window, purge protection, and service monitoring apply to every instance the program operates.
- **Cyber-Physical System (OT/ICS):** omitted. The vault infrastructure is not fielded on OT and ICS equipment.

**Affected Components:**

- **Secrets Vault:** the service whose deletion protection is enabled and whose retrieval patterns, policy changes, and purge attempts are watched.
- **Application/API:** the vault's own service endpoints and the provider threat-detection signals raised against them.
- **Identity Platform:** the authentication records that make an anomalous enumeration or retrieval run attributable to an identity rather than to an address.

**Security Impact:** Moderate, because losing the vault would be severe, but key escrow and recovery procedures and the vault access policy give partial coverage against both deletion and compromise.

#### DA-3.12.1: Secrets Vault Deletion Protection

**Description:** Enable soft delete with a defined recovery window and purge protection on the vault and its secrets, keys, and certificates, so that a deletion is reversible for that period and cannot be made permanent within it by any single identity.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Purge protection is the setting that carries the control weight rather than soft delete. Soft delete alone can be reversed by the same identity that performed the deletion, and therefore it stops an accident rather than an adversary.

It is also generally irreversible once enabled, which is the point. That is also the reason it is enabled deliberately, with the recovery window chosen up front. A window long enough to survive a weekend and a holiday is the practical floor, and the deleted material stays billable for that period and, in a soft-deleted state, name-reserved.

This activity carries no NIST control claim of its own, for the reasons the outcome's Declined entry records, and it is nonetheless Level 1 because losing the program's key material is an unrecoverable event rather than a finding.

#### DA-3.12.2: Secrets Vault Monitoring and Threat Detection

**Description:** Monitor the vault service for anomalous authentication and retrieval patterns, permission and policy changes, deletion and purge attempts, and provider threat-detection signals, and route the alerts into the program's security operations workflow.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SI-4 (partial) mapping, and it marks a real division of labor. What is watched here is the vault as a system, namely who authenticated to it, what changed in its configuration, and whether anything attempted to delete or exfiltrate its contents. On the other hand, whether a given non-person entity is consuming and rotating its secrets as intended belongs to Secrets Continuous Monitoring under Secrets and Credentials Protection.

The event worth alerting on above all others is an identity enumerating or reading many secrets in a short interval. That is the shape of a credential-harvesting run, and it is otherwise indistinguishable from ordinary use at the level of any single request.

Alerts are correlated in the Operate pillar's monitoring rather than in a detection stack built here, and they are correlated alongside the key-operation records the sibling Key Access Monitoring produces.

### DA-3.13: Key Management Plan (KMP)

**Description:** The Key Management Plan (KMP) is the governing plan-type deliverable for this capability and the destination for the cryptographic determinations made across the Data domain and beyond it. Approved algorithm baselines and exception paths, key ownership and hierarchy decisions, rotation cadences, escrow and recovery procedures, certificate and revocation policy, and vault tier and access arrangements all record their determinations in this single authoritative document rather than in the outcomes that produced them. It is the artifact an assessor reads to understand how the program manages cryptography, and the reference every outcome citing "the KMP" resolves to. Those outcomes include Remote Access Key Management, the zone-signing key material Trusted DNS Service depends on, the Application and Artificial Intelligence domains' artifact-signing key arrangements, and the Operate pillar's Backup Encryption Key Lifecycle Management.

**NIST Control Mapping:**

- **SC-1 (partial):** mapped partial because this outcome operationalizes the cryptographic and key management slice of the system and communications protection policy-and-procedures requirement. The broader SC-family policy is satisfied across the Network and Environment domain's boundary and transmission outcomes and the program's governance outcomes. SC-1 has no control enhancements defined in SP 800-53 Rev 5, so the base-control citation is already the maximum available specificity, the same reasoning the Identity domain's Account Management Plan (AMP) records for AC-1.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the plan governs the program's cryptography in every environment it operates, and an enclave running its own key and certificate infrastructure records those arrangements in the same document.
- **Cyber-Physical System (OT/ICS):** omitted on the basis set out across this capability's outcomes, since fielded control equipment holds none of the key material, certificates, or vaulted secrets whose determinations the plan consolidates.

**Affected Components:**

- **Storage/Database, Compute, Application/API:** the surfaces the determinations recorded in the plan govern, being where the program's data is encrypted at rest, where its keys are held and used, and where its applications draw algorithms, keys, and certificates from.

**Security Impact:** Moderate

#### DA-3.13.1: KMP Development and Authoring

**Description:** Author the Key Management Plan, consolidating the approved algorithm baseline, key ownership and hierarchy decisions, rotation cadences, escrow and recovery procedures, certificate and revocation policy, and vault tier and access arrangements produced across the capability into a single governing document.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity captures determinations made both inside this capability and in the sibling Data Encryption capability. These include Approved Cryptographic Algorithm/Protocol Baseline Enforcement, Vault Service Tier Selection, Key Escrow and Recovery Procedures, and Customer-Managed-Key Adoption Decision and Requirements Definition, among others. It is authored once those determinations exist and depends on them rather than deciding them itself.

Its One-Time issuance is thereafter kept current by KMP Periodic Review and Revision.

#### DA-3.13.2: KMP Review and Approval

**Description:** Route the drafted KMP through stakeholder review and secure formal approval from the accountable authority before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

#### DA-3.13.3: KMP Periodic Review and Revision

**Description:** Review the KMP on a defined cadence and revise it to reflect changes in the approved algorithm baseline, the key and certificate infrastructure, the post-quantum transition plan, or governing requirements.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity supersedes the One-Time issuance produced by KMP Development and Authoring, and it keeps the plan current as the determinations it consolidates change. Its annual cadence carries an event-driven trigger on any change to the approved algorithm baseline or to a post-quantum transition milestone. An algorithm deprecated centrally has to reach the plan before it can reach the services enforcing it.
