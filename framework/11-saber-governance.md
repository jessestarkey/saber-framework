# GV: Governance

Governance establishes the policies, organizational structures, and authorization artifacts that determine how the security program is designed and who is accountable for its decisions. It makes the technical choices in Protect and Operate traceable to a named authority rather than to unwritten engineering convention. The domain spans five capabilities. First, the security governance structure and policy and awareness capabilities define the policy hierarchy, roles and responsibilities, steering committee, and training that set expectations across the program. Second, third-party and supply chain governance extends that oversight to vendors and to the software and hardware supply chain, including the supply chain risk management plan. Third, AI/ML governance adds a dedicated approval layer for AI/ML use cases, responsible AI principles, and a governance review board. Lastly, authorization management carries the program toward an Authorization to Operate. It produces the Security Architecture and Design Document, the Security Implementation Plan, the System Security Plan, the categorization, the traceability matrix, and the authorization package an AO adjudicates. Together, these capabilities form one accountable line from policy through authorization.

## GV-1: Security Governance Structure

Security Governance Structure is where the program's authority is constituted rather than exercised. It establishes the tiered policy hierarchy that the policy citations throughout the Protect and Operate pillars resolve to, as well as the security roles the program staffs and the letters that formally confer them. It also establishes the governing body that settles decisions no engineering team can settle alone, and the zero trust maturity baseline and roadmap against which the Protect pillar's architecture is measured. Nothing here is a technical control. Instead, it produces the authority under which technical controls elsewhere are selected, resourced, and enforced. It comes first in the domain because an assessor who follows any other outcome's mapping far enough arrives at a policy, a role, or a decision made here.

### GV-1.1: Security Policy Framework

**Description:** A control citation that defers to the program's overarching policy is worth exactly as much as the document behind it. Establish the tiered policy, standard, and procedure structure that governs the program's security documentation, which sits at the top of the document tree every plan-type deliverable in the Protect and Operate pillars hangs beneath. Map each policy in that structure to the tailored control families it satisfies, and define the taxonomy and scope statements that fix which policy binds which system, enclave, and population. What is recorded here remains design intent, since the policy documents this outcome produces become evidence only through the separately maintained requirements traceability artifact and the SSP.

**NIST Control Mapping:**

- **PM-1 (partial):** claimed for the structure of the organization-wide program plan and its description of the program management and common controls in place, which the policy hierarchy and the control-family mapping below produce together. The remaining clauses are split by design and tracked jointly. The sibling Security Roles and Responsibilities holds the identification and assignment of roles, responsibilities, and coordination among organizational entities, while Policy and Awareness's Policy Lifecycle Management holds the periodic review, update, and protection of the plan. The senior-official approval clause stays inside this claim rather than opening a separate one, since what the sibling Security Governance and Steering Committee supplies there is the forum where that approval is exercised, not a second slice of the control. PM-1 has no enhancements in SP 800-53 Rev 5, so the base citation is already the most specific one available, as is true of every policy-and-procedures control cited here.
- **AC-1 (partial):** the counterpart claim the Identity domain's Account Management Plan (AMP) defers to by name. The pairing is disjoint by layer, since that plan operationalizes the family's procedures while the family-level policy is issued here.
- **CM-1 (partial):** paired the same way with the Device and Infrastructure domain's Configuration Management Plan (CMP).
- **RA-1 (partial), SI-1 (partial):** both paired with the Device and Infrastructure domain's Vulnerability and Patch Management Plan (VPMP), which operationalizes the procedures of both families in one plan.
- **SC-1 (partial):** paired with the Data domain's Key Management Plan (KMP).
- **MP-1 (partial):** paired with the Data domain's Media Protection Policy and Procedures.
- **IR-1 (partial):** paired with the Response domain's Incident Response Plan (IRP).
- **CP-1 (partial):** paired with the Recovery domain's Contingency Plan (CP).
- **AT-1 (partial), AU-1 (partial), CA-1 (partial), IA-1 (partial), PL-1 (partial), SA-1 (partial), SR-1 (partial):** seven further families claimed here for the policy tier alone. Each has its procedures half claimed elsewhere and is tracked jointly with this outcome. AT-1 pairs with the Policy and Awareness capability's Security Awareness and Training Program, AU-1 with the Detection domain's Infrastructure and Identity Logging, and CA-1 with the Compliance domain's Continuous Monitoring Plan (ConMon). IA-1 pairs with the Identity domain's Account Management Plan (AMP), and PL-1 with the Authorization Management capability's System Security Plan (SSP). SA-1 pairs with Third-Party and Supply Chain Governance's Contract Security Requirements, and SR-1 with that capability's Supply Chain Risk Management Plan (SCRM).
- **MA-1 (partial):** the policy tier of the system maintenance policy and procedures requirement, while the Device and Infrastructure domain's Controlled Maintenance and Support holds the procedures half. The two are tracked together.
- **Declined:** three policy controls are deliberately not claimed. PE-1 and PS-1 belong to the PSO, as the introduction's Scope section defines, and the Control Mapping Methodology treats them as addressed outside the SABER's scope rather than as an unsatisfied residual. PT-1 is left to the Compliance domain's Privacy Program Charter and Policy Development, whose subject is the privacy policy itself rather than the hierarchy it sits in.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a policy framework that names only the enterprise IT estate leaves the control-system enclave and the isolated enclave governed by nothing. That is the failure the scope and applicability activity exists to prevent.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, since a hierarchy written around the enterprise IT estate leaves the model estate and the control-system estate governed by nothing.

**Security Impact:** Moderate, since the policy tree governs how controls are documented and bound rather than enforcing any of them, and each plan-type deliverable still states its own requirements without it.

#### GV-1.1.1: Policy Framework Structure Definition

**Description:** Define the tiered structure of the program's security documentation, fixing what a policy, a standard, and a procedure each are, which authority approves each tier, and how a document at one tier cites the tier above it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The distinction that pays off downstream is the one between a standard and a procedure. A standard states a mandatory value the program is assessed against, whereas a procedure states the steps a person follows. Programs that blur the two bury assessable requirements inside step lists no assessor reads.

Machine-enforceable policy is out of scope here and belongs to Policy and Awareness's Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable, which encodes decisions this structure holds rather than restructuring it.

#### GV-1.1.2: Policy-to-Control Mapping

**Description:** Map each policy and standard in the framework to the AO-approved tailored control families and controls it satisfies, and record the mapping so that a change to the tailored control set identifies the policies that must change with it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity is what the outcome's family-level policy claims actually rest on, since a policy nobody has traced to a control family satisfies that family only by assertion. The mapping runs in the opposite direction from the framework's own NIST Control Mapping field. That field starts at an outcome and names the controls it addresses. This one starts at the AO-tailored control set and asks which policy covers each family, so a family with no policy behind it surfaces as a gap rather than staying invisible.

Its Event-Driven cadence is deliberate, since the mapping is re-run when the AO retailors the control set or applies an overlay rather than on a calendar.

#### GV-1.1.3: Policy Taxonomy and Scope/Applicability Definition

**Description:** Classify every document in the framework under a defined taxonomy, and write the scope and applicability statement that names which systems, enclaves, environments, and personnel populations each policy binds.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Applicability statements are where a program's least conventional environments are either covered or quietly lost. A statement written around the enterprise IT estate leaves the control-system enclave and the air-gapped enclave governed by nothing. That is why both populations are named explicitly rather than left to a general clause.

This activity is what makes the breadth recorded in the outcome's Deployment Type and Affected Components real rather than nominal.

### GV-1.2: Security Roles and Responsibilities

**Description:** Security work that is everyone's responsibility is reliably no one's. Name the security functions the program requires, including the ISSO, ISSM, ISSE, SCA, and AO roles its authorization framework uses, and state what each is accountable for and which decisions each may make on its own. Then bind every named function to a specific position through a responsibility matrix that separates who performs the work from who approves it. Review the result on a cadence, since role structures decay through reorganization faster than any other governance artifact.

**NIST Control Mapping:**

- **PM-1 (partial):** claimed for the clause requiring the program plan to identify and assign roles, responsibilities, management commitment, and coordination among organizational entities, which the sibling Security Policy Framework's own PM-1 claim expressly left here. Each policy-and-procedures control also carries a designate-an-official clause. That clause is discharged through the assignment made here and the letter the sibling ISSO/ISSM Appointment Letters issues, which supports the Security Policy Framework's claims on those controls rather than opening a second set of claims on them.
- **PM-2 (partial):** claimed for the definitional and assignment half of the appointment obligation. This outcome establishes that a role exists, what it is accountable for, and which position holds it, while the sibling ISSO/ISSM Appointment Letters issues the instrument that actually confers it. Neither satisfies the control alone, so both are partial and tracked together, and PM-2 has no enhancements in SP 800-53 Rev 5. The role titles here are DoW authorization vocabulary rather than SP 800-53 vocabulary, so the mapping is to the control's roles and senior-official clauses rather than to any title match.
- **Declined:** PS-2 is not claimed, since position risk designation belongs to the PSO, and what this outcome records is the clearance or qualification a role presumes rather than the designation itself.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every deployment type is listed because accountability is assigned across whatever the program operates. The control-system estate is among the surfaces most often left unowned, since its responsible position sits outside the security organization.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, with the model estate joining the control-system estate as the surface whose responsible position most often sits outside the security organization.

**Security Impact:** Moderate, because an unassigned control has no implementer, but the appointment letters and the SSP's named role holders still fix accountability for the core security functions.

#### GV-1.2.1: Role Definition for Security Functions

**Description:** Define each security function the program requires, including the ISSO, ISSM, ISSE, SCA, and AO roles the program's authorization framework names, stating for each its accountabilities, its decision authority, and the clearance or qualification it presumes.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A definition earns its place by saying what the role decides, not by restating its title. For example, a program has to answer which of the ISSM and the ISSE signs off on a design change, and no control text settles it.

Roles the PSO owns, personnel and physical security among them, are named here as interfaces so the boundary is explicit, but they are defined by the PSO rather than in this document.

#### GV-1.2.2: Role Assignment and RACI/Responsibility-Matrix Documentation

**Description:** Bind every defined security function to a named position in a responsibility matrix that separates who performs each activity from who approves, is consulted on, and is informed of it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Bind to positions rather than to individuals wherever the program can. A matrix built on names goes stale the first time someone changes jobs, while one built on positions survives it. The sibling ISSO/ISSM Appointment Letters is where the person currently filling a position is recorded.

A cell in which the same party is both responsible and accountable for a security decision is what an assessor looks for, and resolving it at authoring time costs far less than resolving it at assessment time.

#### GV-1.2.3: Roles and Responsibilities Periodic Review

**Description:** Review the role definitions and the responsibility matrix on the program's defined cadence and after any reorganization, contract change, or boundary change, correcting assignments that no longer match how the program operates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** The review's most useful finding is rarely a corrected name. Instead, it is an unowned activity, namely a responsibility that fell between two positions during a reorganization and stayed invisible until someone read the matrix against the current organization chart.

Some gaps cannot be closed by reassignment, typically because the position no longer exists and has not been refunded. Such a gap goes to the Risk domain's risk register rather than being left open in the matrix.

### GV-1.3: ISSO/ISSM Appointment Letters

**Description:** Formal conferral is what turns a defined role into an accountability someone has accepted in writing. Issue signed appointment letters naming the individual, the role, the systems and boundary the appointment covers, the authority conferred, and the effective date, and maintain a register of every letter in force. Reissue and terminate letters on personnel change so that the register and the responsibility matrix never disagree about who currently holds a role. The letters in force are part of the Authorization Package Compilation the Authorization Management capability assembles.

**NIST Control Mapping:**

- **PM-2 (partial):** this outcome holds the second, disjoint slice of the control. It carries an independent citation rather than being folded into the sibling Security Roles and Responsibilities as a supporting activity, because the control's operative verb is appoint, and no amount of role definition discharges that. The letter is the instrument that performs the appointment, so the two slices divide cleanly by function, with definition and assignment there and conferral and its currency here. PM-2's literal subject is a senior agency information security officer appointed at the organizational level. Where the program operates under such an official appointed above it, that letter is filed in this register rather than reissued, and what the program itself confers is the ISSM and ISSO appointment claimed here. PM-2 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific one available. Additionally, these letters discharge the designate-an-official clause the policy-and-procedures controls carry in support of the Security Policy Framework's claims on those controls, not as a second claim on them.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every letter names the boundary it covers, and each environment the program operates has an ISSO or ISSM accountable for it. Thus, the register spans the whole footprint rather than the enterprise IT estate alone.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** the letters confer accountability over the systems themselves, so every component class the program fields falls under some appointment. A class no letter reaches is a class with no named ISSO behind it.

**Security Impact:** Moderate rather than High, because the accountability itself is established by the sibling outcome and is independently visible in the responsibility matrix, which leaves this outcome contributing the currency and provability of the record. Its activities are nonetheless Level 1, since an authorization package without current appointment letters will not be accepted, which speaks to ATO necessity rather than to posture significance.

#### GV-1.3.1: Appointment Letter Template Development

**Description:** Develop the appointment letter template, fixing the fields every letter must carry, namely the individual, the role, the system or boundary the appointment covers, the authority conferred, the responsibilities accepted, the effective date, and the signatures of both the appointing official and the appointee.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Every letter inherits the template's defects, which makes this worth getting right once. A template that omits the covered boundary produces a file of letters unable to answer which system a given ISSO was appointed over, and that is the question an assessor actually asks.

The appointee's own signature line is not decorative, since a letter the appointee never signed records an intent rather than an acceptance.

#### GV-1.3.2: Appointment Letter Issuance and Tracking

**Description:** Issue a signed letter for every security role the responsibility matrix assigns, and maintain a register recording each letter's holder, role, covered boundary, effective date, and current status.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the conferral half of the outcome's PM-2 (partial) mapping, and the register is what makes the appointments assessable as a set rather than as a drawer of individual documents.

Reconcile it against the sibling Role Assignment and RACI/Responsibility-Matrix Documentation output rather than maintaining two independent lists of who holds what. The two disagreeing is the common failure, and the register governs on the question of who currently holds a role.

#### GV-1.3.3: Appointment Letter Renewal/Update on Personnel Change

**Description:** Reissue or terminate the affected letters whenever an appointee departs, changes position, or has their covered boundary or authority changed, and update the register within the period the program sets.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Termination matters as much as issuance and is the half programs skip. A lapsed letter left in force means the register asserts an accountability nobody holds.

That is why a departure is worth wiring to this activity through the same personnel trigger the Identity domain's Deprovisioning-on-Termination Automation runs on, rather than discovering it at the next periodic review. Where a role would otherwise sit vacant, issue an interim appointment instead of leaving the position unfilled on paper.

### GV-1.4: Security Governance and Steering Committee

**Description:** Decisions that cross team boundaries stall indefinitely when no body has the standing to settle them, so a risk acceptance one program element wants and another objects to, or a control the delivery schedule cannot accommodate, sits unresolved until someone with authority adjudicates it. Charter a governance and steering committee with named membership, a stated decision authority, and a standing meeting cadence, and hold it to a tracked record of every decision and action item it produces. Give leadership a posture view current enough that the committee is deciding against real numbers. In practice, this committee is the program's risk executive function.

**NIST Control Mapping:**

- **PM-29 (partial):** claimed for establishing a risk executive function that views and analyzes risk from an organization-wide perspective and keeps risk management consistent across the program, which the charter, membership, and decision-authority activities produce. The control's other clause requires appointing a Senior Accountable Official for Risk Management. That appointment is made above the program at the organizational level and is recorded in the charter rather than performed here, so the claim stays partial. Where the program does make it, the sibling ISSO/ISSM Appointment Letters supplies the instrument. PM-29 has no enhancements in SP 800-53 Rev 5.
- **PM-6 (partial):** claimed for the leadership-facing measures of performance the dashboard activity develops, monitors, and reports, scoped to the program-level view rather than to the registers behind it. The Risk domain's Enterprise Risk Posture Dashboard, the Compliance domain's Compliance Posture Dashboard, and the sibling AI/ML Governance Review Board produce the feeder views, and each holds its own slice in its own capability. PM-6 has no enhancements in SP 800-53 Rev 5 either.
- **Declined:** three nearby controls are deliberately not claimed. PM-9 is the Risk domain's, produced by Risk Assessment Methodology and Risk Appetite and Tolerance Definition. This committee consumes the appetite and tolerance thresholds those outcomes set rather than setting them, and the acceptances it grants run through Risk Acceptance Process's authority tiers. PM-31 belongs to the Compliance domain's Continuous Monitoring Plan (ConMon), whose reporting clause is discharged against that plan's own cadence. What is reported here is program posture to leadership, which PM-6 describes more precisely. CA-7 is not reopened, since it is held extensively across the Protect and Operate pillars for system-level continuous monitoring and this outcome performs no assessment of its own.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** every deployment type is listed because the committee's remit is the program rather than any one surface. The decisions most likely to reach it, such as an OT containment restriction or an isolated enclave's inability to host a required service, come from exactly the surfaces a narrower list would drop.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, since the committee adjudicates against whatever the program fields rather than against a chosen subset of it.

**Security Impact:** Moderate, since the committee changes how quickly and how defensibly decisions are made rather than closing a technical exposure, and a program without one still has the AO and the ISSM as decision authorities.

#### GV-1.4.1: Committee Charter and Membership Definition

**Description:** Charter the committee, stating its purpose, scope, standing membership by position, quorum, and its relationship to the AO, the ISSM, and the program's other decision forums.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Membership is stated by position on the same reasoning the sibling responsibility matrix records for role assignment.

The charter's most load-bearing clause is the one stating what the committee cannot decide. A body that appears to hold authority the AO actually retains will produce decisions that later have to be unwound, while naming the reserved authorities explicitly costs one paragraph.

#### GV-1.4.2: Meeting Cadence and Decision-Authority Definition

**Description:** Set the committee's standing meeting cadence and the out-of-cycle escalation path, and define which decisions it makes itself, which it recommends to the AO, and what risk-level, cost, or schedule threshold moves a decision from one tier to the other.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the substance of the outcome's PM-29 (partial) mapping, since what makes a body a risk executive function rather than a status meeting is a defined authority to decide.

Its thresholds align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a second, competing set. Where the two would disagree, the risk tolerance statement governs. An escalation path that works between meetings is what keeps the cadence from becoming the program's critical path.

#### GV-1.4.3: Governance Decision/Action Item Tracking

**Description:** Record every committee decision and action item with its owner, due date, and current status, and carry open items forward to each subsequent meeting until they close.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** A decision that was made but never written down is indistinguishable at assessment time from a decision that was never made. This record is what lets an ISSE point at the authority behind an architecture choice years after the meeting.

Items that resolve into accepted risk are handed to the Risk domain's Risk Acceptance Documentation and Expiration Tracking rather than carried in the committee's log indefinitely. As a result, an acceptance inherits an expiration date instead of becoming permanent by inattention.

#### GV-1.4.4: Security Program Metrics/Posture Dashboard for Leadership Reporting

**Description:** Build the leadership-facing dashboard that reports the program's security posture measures, drawing its figures from the risk register, the POA&M, compliance status, the AI/ML governance estate, and the Operate pillar's detection and response feeds rather than recomputing them.

**Control Type:** Technical

**Cross-Cutting Discipline:** Visualize

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** It is tagged Visualize as a dashboard that surfaces program posture in a consumable form. It carries the outcome's PM-6 (partial) mapping, since the measures of performance are what it develops, monitors, and reports.

It aggregates rather than calculates. The Risk domain's Enterprise Risk Posture Dashboard, the Compliance domain's Compliance Posture Dashboard, and the sibling AI/ML Governance Review Board's AI/ML Governance Posture Report hold the register-level, control-level, and AI/ML-estate views. Reproducing their arithmetic here would give leadership two answers to the same question, which is the failure a decision-support view can least afford.

It is Level 2 because PM-6's reporting obligation can be met by a periodic written report. The dashboard form strengthens the committee's ability to decide against current rather than quarter-old figures.

### GV-1.5: Configuration Control Board

**Description:** A change reviewed and approved by whoever happened to be available is not the coordinated oversight CM-3 requires. Device and Infrastructure's Asset Lifecycle Change Control, Network and Environment's Network Resource Configuration Governance, and the Artificial Intelligence domain's System Prompt Governance each perform review, approval, testing, and documentation steps, but those steps still need a standing body behind them. That body convenes on a defined cadence, holds named authority over the changes routed to it, and can be pointed to when an assessor asks who controls the baseline. Charter a configuration control board, distinct from the asset-level review and approval work it oversees, with named membership, a stated decision authority, and a standing meeting cadence, and hold it to a tracked record of the changes and escalations it has coordinated.

**NIST Control Mapping:**

- **CM-3 (partial):** claimed for the control's coordination clause, namely the configuration change control element, a committee or board, that coordinates oversight of configuration change control activities and convenes at a defined frequency. This is a disjoint dimension from the review, approve, disapprove, document, and test clauses the framework holds elsewhere. Device and Infrastructure's Asset Lifecycle Change Control holds them for compute, storage, and platform-service assets, and Network and Environment's Network Resource Configuration Governance holds them for network resources. The Artificial Intelligence domain's System Prompt Governance holds them for the system prompt as its own asset class. Each of the three is scoped to partial rather than full because this outcome opens the coordination clause none of them performs. One board is chartered rather than three, since the coordination-and-oversight function CM-3 describes is a single standing body regardless of how many disjoint asset-scoped review processes route changes to it. A program that stood up a separate board per asset class would be chartering the same clause three times over. The claim sits in Governance rather than in either asset-scoped domain for the same reason the Security Governance and Steering Committee's does. Chartering a body, defining its membership and authority, and keeping its decision record are governance work, while the technical review, testing, and validation the board's decisions set in motion remain where the assets live. The board is narrower and more technical than that committee, which is the program's risk executive function.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the environments listed match the union of the three asset-scoped outcomes this board coordinates rather than the program-wide scope the Steering Committee lists. Cyber-Physical System (OT/ICS) is excluded because none of Asset Lifecycle Change Control, Network Resource Configuration Governance, or System Prompt Governance reaches the OT estate. The first two are governed there instead by their own change discipline under IT/OT Zone and Conduit Segmentation and OT/Legacy Passive Monitoring. The third has no system prompt to govern on a control-system inference path with no natural-language interface, on the reasoning its own guidance records.

**Affected Components:**

- **Compute, Storage/Database, Application/API:** cited at the parent level because Asset Lifecycle Change Control reaches the whole of each, with the union taken across the same three coordinated outcomes rather than across the whole program.
- **Routing/Switching Fabric, Network Firewall:** the network surface is cited at the sub-value level for the same reason the union is taken at all. Network Centralization and Standardization, the outcome Network Resource Configuration Governance sits under, is itself scoped to these two rather than to the whole connectivity fabric, so a board coordinating its changes reaches no further than that.
- **Prompt/Instruction Layer:** the single AI sub-value System Prompt Governance routes here.

**Security Impact:** Moderate on the same basis the Steering Committee records, since the board changes how defensibly and how consistently a change decision is made rather than closing a technical exposure on its own. A program without one still has its individual asset-scoped review processes functioning, only without a coordinating authority behind them.

#### GV-1.5.1: Board Charter and Membership Definition

**Description:** Charter the configuration control board, stating its purpose, scope, standing membership by position, quorum, and the authority threshold above which a change escalates to the Security Governance and Steering Committee or the AO.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Membership is stated by position rather than by name for the same reason the sibling Steering Committee's charter is. It should include the asset owners and technical leads whose changes the board reviews alongside the ISSM or ISSE, so the body has both the authority and the technical standing to adjudicate what it is shown.

The escalation threshold is the clause that keeps the board from rubber-stamping a change with program-wide risk implications. In the other direction, it also keeps the board from referring routine changes upward that it has clear authority to decide itself.

#### GV-1.5.2: Meeting Cadence and Coordination Scope Definition

**Description:** Set the board's standing meeting cadence and the out-of-cycle path for changes routed through the Emergency Change Process, and name the asset-scoped review processes that route their changes through the board's coordination, including Asset Lifecycle Change Control, Network Resource Configuration Governance, and the Artificial Intelligence domain's System Prompt Governance.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the substance of the outcome's CM-3 (partial) mapping, since the defined convening frequency is what the control's coordination clause names explicitly. A cadence set without regard to the volume of changes it has to clear becomes a bottleneck. The emergency path then absorbs that load by default, which defeats the purpose of having a standard path at all.

Naming which processes route through the board is what keeps the coordination real rather than nominal. A board that meets on schedule but that no asset-scoped process actually reports to is chartered in name only.

#### GV-1.5.3: Board Decision and Escalation Log

**Description:** Record every change the board coordinates or escalates, its disposition, and the asset-scoped process it originated from, distinct from the individual change records Asset Lifecycle Change Control and Network Resource Configuration Governance each keep.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Monthly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This log is the board's own oversight record rather than a duplicate of either asset-scoped change log. It shows that the coordination clause is being exercised in fact, not only chartered on paper. That is the distinction an assessor is checking for when a CCB is named in a change-control narrative but nothing behind the name is producible.

It is Level 2 because the mandatory obligation is carried by the charter and cadence activities. This log strengthens the evidence behind them rather than gating ATO on its own.

### GV-1.6: Zero Trust Maturity Assessment and Roadmap

**Description:** The Protect pillar is named for and built against the DoW zero trust strategy, and a program that has adopted that architecture without measuring itself against it holds an aspiration rather than a plan. Assess current maturity across the reference architecture's pillars, and identify the distance between that assessment and the target level the program is required to reach. Then sequence the closure work into a roadmap carrying owners, dependencies, and dates. Reassess on a cadence so the roadmap reflects capability actually delivered rather than capability once projected.

**NIST Control Mapping:** None

- **Declined:** no SP 800-53 Rev 5 control describes maturity self-assessment against an external reference architecture or the development of a roadmap toward a target maturity level. Zero trust is a DoW strategic and architectural initiative this framework is grounded in, as the introduction's References section records, rather than a control family, and the catalog's nearest neighbors were each considered and declined. PM-7 and PL-8 cover developing an enterprise architecture and the system's own security architecture. That is the Authorization Management capability's Security Architecture and Design Document (SADD), not an assessment of an existing estate against someone else's model. CA-2 covers assessing implemented controls against the tailored baseline, which is the Compliance domain's Control Assessment Scheduling and Annual Security Review, and a maturity tier is not a control assessment result. SA-8 is held by the Application domain's Security Requirements Definition and is not reopened for a single architectural property, on the reasoning the Data domain's Post-Quantum Cryptography Readiness recorded when it declined the same control. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped and recorded as strategy alignment work. Its value sits upstream of the control mapping rather than inside it, since the gaps it produces become work in the Protect and Operate pillars' own outcomes, which do carry citations. The roadmap is what tells the PMO ISSE which of those to sequence first.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the reference architecture's pillars assume the identity, device, network, application, and data posture the program's enterprise estate presents in each of these. Cyber-Physical System (OT/ICS) is excluded because a fielded controller does not present that posture, and the equivalent maturity work for that estate is the Network and Environment domain's IT/OT Zone and Conduit Segmentation (IEC 62443).
- **Air-Gapped/Isolated:** retained deliberately, since the reference architecture assumes continuously reachable, cloud-delivered policy decision services, which is exactly the assumption an isolated enclave breaks. Recording that as a scoped deviation is a more useful result there than a permanently unachievable target.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** the surfaces the reference architecture's pillars are written against. OT/ICS Device is excluded for the same reason its deployment type is, since the pillars assume an identity, device, and application posture a fielded controller does not present. AI/ML System is excluded on the same basis, because the model-serving path is assessed against the Artificial Intelligence domain's own outcomes.

**Security Impact:** Moderate

#### GV-1.6.1: Zero Trust Maturity Self-Assessment

**Description:** Assess the program's current maturity against each pillar of the DoW zero trust reference architecture, evidencing every rating from the Protect and Operate pillars' implemented outcomes rather than from opinion.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A rating sourced from the outcomes the program has actually implemented is defensible, while one sourced from a workshop is not. Therefore, each pillar score should name the outcomes standing behind it.

Ratings covering the isolated enclaves are recorded with the scoped deviation the outcome's guidance describes, rather than scored against a capability the environment structurally cannot host. This keeps a legitimate architectural constraint from reading as neglect.

#### GV-1.6.2: Target-Level Gap Identification and Roadmap Development

**Description:** Compare the current maturity assessment against the target level the program is required to reach, and sequence each resulting gap into a roadmap entry with an owner, its dependencies, and a target date.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Express each gap as a named Protect or Operate pillar outcome that is missing or only partly implemented rather than as a score to be raised. That way, the roadmap entry and the issue-tracker story it becomes are the same unit of work.

A gap whose closure requires funding the program does not hold goes to the Risk domain's risk register as recorded exposure with a review date, rather than sitting on the roadmap as perpetually unstarted.

#### GV-1.6.3: Roadmap Progress Tracking and Reassessment

**Description:** Track roadmap entries to closure and re-run the maturity assessment on the program's defined cadence, updating the roadmap to reflect delivered capability and any revision to the target level.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Reassessment is what separates a roadmap from a one-time briefing slide. The target level itself moves as DoW guidance is revised, and a roadmap measured only against its original target will report success against a standard that no longer applies.

Progress is reported to the sibling Security Governance and Steering Committee through its posture dashboard rather than through a separate reporting line into leadership.

## GV-2: Policy and Awareness

Policy and Awareness puts the governance structure into circulation and keeps it current. Where the preceding capability establishes the policy hierarchy, the roles, and the forum that decides, this one runs the machinery around them. This includes the workflow that drafts, approves, publishes, and retires a policy, and the route by which a requirement that cannot be met is deviated from openly rather than quietly. It also includes the training that puts each policy in front of the people it binds, and the rules of behavior every user acknowledges before receiving access. In short, its outcomes turn a policy into a live obligation rather than an artifact filed for an assessor. One boundary is worth stating up front. An exception granted here is a bounded deviation from a written requirement, while the residual risk that deviation leaves is carried through the Risk domain's Risk Acceptance Process under that domain's tolerance thresholds.

### GV-2.1: Policy Lifecycle Management

**Description:** Every policy the program issues has a date after which it describes a system that no longer exists. Establish the workflow that carries a security policy from draft through review and approval to publication, and hold each document to a review cadence and to the event triggers that force an off-cycle revision. Retire or supersede documents so that only one version of a requirement is ever in force, and publish through a version-controlled repository every bound population can actually reach. Finally, encode into machine-enforceable form the subset of policy statements a system can evaluate on its own.

**NIST Control Mapping:**

- **PM-1 (partial):** claimed for the slice the sibling capability's Security Policy Framework expressly left here, namely the periodic review, update, and protection of the program's security policy. That outcome builds the hierarchy while this one keeps it current and controls the copies in circulation, and the two claims are disjoint and tracked jointly. PM-1 has no enhancements in SP 800-53 Rev 5, so the base citation is already the most specific one available.
- **Declined:** the review-and-update clause every policy-and-procedures control carries is discharged through the cadence set here in support of that outcome's claims on AC-1, AU-1, CA-1, CM-1, CP-1, IA-1, IR-1, MP-1, PL-1, RA-1, SA-1, SC-1, SI-1, and SR-1. This avoids opening a second set of fourteen claims on them, on the same reasoning Security Roles and Responsibilities applied to the designate-an-official clause. SI-12 is not claimed for the repository, since retention of the program's records belongs to the Compliance domain's Compliance Evidence Collection and Retention. CM-3 is not reopened for the approval workflow, because its subject is changes to the system rather than to the documents that govern it. No SP 800-53 Rev 5 control describes the authoring of machine-enforceable policy either, so Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable carries no citation of its own. The enforcement points that consume an encoded rule keep their own mappings, among them the Application domain's pipeline gates and the Network and Environment domain's Network Policy Verification. What is added here is a single authoritative expression of the rule rather than a second enforcement mechanism.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the drafting, review, retirement, and publication activities run identically wherever the program operates, and an isolated enclave changes the distribution path to the repository rather than the obligation to reach it.
- **Cyber-Physical System (OT/ICS):** the control-system estate is bound by the same policy set, and its operators read from the same authoritative repository. However, Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable is narrower in applicability than the outcome as a whole, since a fielded controller presents no policy engine to evaluate a rule. The outcome-level value is the union across activities, and the other four activities apply in every environment listed.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System:** the policy set issued and kept current here governs every estate the program fields, and these are the same surfaces the machine-enforceable subset is expressed against once a statement has a checkable value.
- **OT/ICS Device:** cited because control-system operators are a bound population that has to be able to reach a current copy through their own enclave's distribution path, not because an encoded rule is evaluated on the device itself.

**Security Impact:** Moderate, since a stale policy undermines the claims resting on it without opening a path to compromise, and the technical controls it describes keep running whether or not the document is current.

#### GV-2.1.1: Policy Drafting/Authoring Workflow

**Description:** Define the workflow by which a new or revised security policy is drafted, naming the author, the required contributors, the template each tier uses, and the coordination a draft completes before it enters formal review.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The template is what makes the workflow cheap to run. A drafting process that leaves structure to the author produces a policy set in which no two documents state their scope, their applicability, or their enforcement consequence the same way, and an assessor reads all of them.

Draft against the tier definitions the sibling capability's Policy Framework Structure Definition fixes rather than deciding at authoring time whether a document is a policy, a standard, or a procedure.

#### GV-2.1.2: Policy Review and Approval Cadence

**Description:** Set the review cadence each policy tier is held to and the event triggers that force an off-cycle revision, and fix the approval authority that must sign a document at each tier before it takes effect.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-update half of the outcome's PM-1 (partial) mapping. It is the half an assessor tests directly by asking when a named policy was last reviewed and by whom.

The event triggers matter more than the calendar. A boundary change, a re-categorization, an AO retailoring of the control set, or a serious incident each invalidate policy content faster than an annual cycle will catch it. Therefore, name those triggers explicitly rather than relying on the anniversary.

Approval runs to the authority the sibling capability's structure definition assigns to that tier rather than to whoever is available to sign.

#### GV-2.1.3: Policy Retirement/Supersession Process

**Description:** Establish how a policy is retired or superseded, requiring the superseding document to name what it replaces, the retired version to be withdrawn from circulation, and an archived copy to be retained for the period the program sets.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Two versions of the same requirement in force at once is the failure this prevents, and it is more common than an absent policy because retirement is nobody's deliverable.

Withdrawal has to reach the places users actually read, such as the shared drives and wiki pages a superseded copy tends to survive on, rather than only the authoritative repository.

Retaining the archived version is what later lets the program show which rule was in force on the date an event occurred. That is the question an investigation or an adverse action turns on.

#### GV-2.1.4: Policy Publication and Version Control

**Description:** Publish approved policies to a version-controlled, access-controlled repository every bound population can reach, recording each document's version, effective date, approving authority, and change history.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the protection half of the outcome's PM-1 (partial) mapping. The control requires the plan be protected from unauthorized disclosure and modification, which is a question of who may publish rather than of who may read.

Reachability is the design constraint an enterprise repository usually fails. A policy published only to a network an isolated enclave or a control-system operator cannot reach binds a population with no way to read it. Thus, each enclave needs its own distribution path and a means of showing that the copy it holds is current.

#### GV-2.1.5: Policy-as-Code Implementation for Machine-Enforceable Policies Where Applicable

**Description:** Express the subset of policy statements a system can evaluate, such as required configuration values, permitted regions, and mandatory tagging, as version-controlled code that enforcement points consume directly rather than as prose an engineer transcribes.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Policy-as-code is a named automation-engineering practice, which is the basis for the Automate discipline here, and it carries no independent control citation for the reason the outcome's guidance sets out.

The sibling capability's Policy Framework Structure Definition records the relationship from the other side, namely that this activity encodes decisions the policy structure holds rather than restructuring it. As a result, every rule expressed here traces to an approved policy statement rather than originating in the codebase.

Only a minority of policy is machine-enforceable, and a program that tries to encode judgment-bearing prose produces rules nobody trusts and everybody overrides. Scope it to statements with a checkable value.

Applicability is narrower than the outcome's Deployment Type suggests, since a fielded controller offers no policy engine to evaluate the rule. Instead, the machine-enforceable slice of control-system policy is carried by the Network and Environment domain's IT/OT Zone and Conduit Segmentation (IEC 62443).

### GV-2.2: Policy Exception Management

**Description:** A requirement that cannot be met is met on paper whenever the program offers no honest way to say otherwise. Open a route by which a system owner requests a bounded, time-limited deviation from a specific policy requirement, with each request assessed for the risk it creates and approved at an authority proportionate to that risk. Record every granted exception with its scope, its compensating measures, and the date it expires. Enforce those expirations and report on the population as a whole, since the shape of an exception register is the most direct evidence available of where the program's policy set and its operational reality disagree.

**NIST Control Mapping:** None

- **Declined:** no SP 800-53 Rev 5 control takes exception or waiver management as its subject, because the catalog treats a deviation as a clause inside the control being deviated from rather than as a process in its own right. The nearest neighbors were each considered and declined. CA-5 and PM-4 are the tempting parallel but the wrong one, since both are the plan of action and milestones, reserved by name for the Risk domain's Plan of Action and Milestones (POA&M). The Application domain's STIG Risk Tracking records that reservation from the other side while holding the application-layer STIG finding register as CA-5 (partial). The distinction this framework relies on is between a proactive, approved, time-bound deviation from a written requirement, which is what is granted here, and reactive remediation planning for a control deficiency an assessment discovered, which is what a POA&M item is. An exception that reaches its expiration without the underlying requirement being met stops being a deviation and becomes a deficiency, so it is handed to the POA&M rather than renewed a third time. CM-6 carries the catalog's closest language in its clause on identifying, documenting, and approving deviations from established configuration settings. However, its subject is configuration values, and it is held for that scope by the Identity domain's Identity Platform Threat Detection and Hardening and Directory and Tier 0 Infrastructure Hardening and the Application domain's ASD STIG Compliance. A configuration deviation approved under those claims is recorded in this register rather than re-claimed here. PM-9 is not reopened, since the risk management strategy belongs to the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning the sibling capability's Zero Trust Maturity Assessment and Roadmap recorded when it did the same. Its value to the control mapping is indirect but real, because a well-kept exception register is the fastest way to find the controls whose implementation statements in the SSP no longer describe what is deployed.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** a deviation can be requested against any requirement in the tailored set, so the intake, the approval ladder, and the register have to be open to every system owner regardless of where their system runs.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the requests most likely to arrive come from these two enclaves, where a required control frequently has no implementable form and the honest route is a bounded, compensated deviation rather than an implementation statement nobody can support.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** every component class is listed for the same reason every deployment type is, since the requirement being deviated from can bear on any surface the program operates.
- **AI/ML System, OT/ICS Device:** cited with the rest, though they carry the densest share of the register in practice, because a fielded model or a vendor-supported controller often offers no form of the required control at all.

**Security Impact:** Moderate, since the outcome closes no technical exposure of its own, but without it the deviations still happen and simply become invisible, which is the condition it exists to prevent.

#### GV-2.2.1: Exception Request and Risk-Based Approval Workflow

**Description:** Define the exception intake, requiring each request to cite the specific policy requirement being deviated from along with its justification, scope, proposed compensating measures, and requested duration, and route it to an approval authority tiered by the risk the deviation creates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Requiring a specific requirement rather than a general area is what keeps the register assessable, since an exception written against the hardening standard as a whole can never be checked for closure.

The approval tiers align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a competing ladder. A request whose residual risk exceeds the tolerance that alignment sets goes to Risk Acceptance Process instead of being approved at a lower tier.

A duration is mandatory on every request, because an exception granted with no expiry is a policy change made through the wrong instrument.

#### GV-2.2.2: Exception Tracking and Expiration Enforcement

**Description:** Maintain the register of granted exceptions with each entry's owner, scope, compensating measures, and expiration date, and act at expiry by requiring remediation, re-justification, or escalation rather than letting the entry lapse unnoticed.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Expiration enforcement is the substance of this activity, because an exception register without it is a list of permanent deviations that happen to have dates on them.

Notify the owner and the approving authority ahead of expiry rather than at it, so the choice among remediation, re-justification, and escalation is made deliberately instead of by default.

An exception renewed more than once is evidence that the requirement, the architecture, or the tailoring is wrong, and it belongs in front of the sibling capability's Security Governance and Steering Committee rather than in a third renewal.

#### GV-2.2.3: Exception Trend Reporting

**Description:** Report the exception population on a defined cadence by requirement, control family, owning organization, age, and renewal count, so that concentrations of deviation surface as a design signal rather than as a series of individual approvals.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** Cross-Cutting Discipline is None rather than Visualize because what is delivered is a reported determination rather than a view.

Group the report by requirement rather than by requester, since five teams excepted from the same control is a statement about the control, not about the teams. It is also the one finding this report produces that nothing else in the program will.

Feed the aggregate into the sibling capability's Security Program Metrics/Posture Dashboard for Leadership Reporting rather than opening a second reporting line to leadership.

It is Level 2 because the register and its expirations satisfy the mandatory obligation on their own. The trend report improves the quality of the decisions made against them.

### GV-2.3: Security Awareness and Training Program

**Description:** Most of the program's controls are enforced by a system, and the ones that are not are enforced by people acting on what they were taught. Give every person with access a general literacy curriculum at onboarding and on an annual cycle thereafter, built around the behaviors for which a user is the only available sensor, namely social engineering, insider threat indicators, and anomalous system activity they are expected to recognize and report. Add role-based curricula for the populations whose mistakes carry more consequence than a general audience's. Reconcile completion against the access roster so the obligation is enforceable rather than merely offered.

**NIST Control Mapping:**

- **AT-2 (full):** the only claim of the control in the framework, since this outcome is the only place a general literacy training obligation is discharged.
- **AT-2(1) (full):** carried by Simulated Social Engineering Exercise, which runs a simulated-event exercise as part of literacy training.
- **AT-2(2) (full):** covers recognizing and reporting potential insider threat indicators, which is content the baseline curriculum carries rather than a separate program. The reports it produces are received and worked by the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection under its PM-12 (full) claim.
- **AT-2(3) (full):** covers recognizing and reporting social engineering and social mining, which is likewise a content dimension of the baseline curriculum rather than a program of its own.
- **AT-2(4) (full):** covers suspicious communications and anomalous system behavior, the third such content dimension the baseline curriculum carries alongside the base claim.
- **AT-3 (full):** claimed here by prior reservation. The Response domain's Incident Response Team Structure and Training holds IR-2 for its own population and states that the program's general role-based training obligation sits with this capability, which its team training feeds rather than duplicates. The same relationship holds for the role-specific instruction every other pillar builds.
- **AT-4 (full):** covers the documentation, monitoring, and retention of individual training activity. AT-4 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific one available.
- **AT-1 (partial):** the procedures half of the awareness and training policy and procedures requirement, held through the curricula, cadence, and completion enforcement this outcome documents. The policy tier is held by the sibling Security Policy Framework, and the two are tracked together.
- **Declined:** AT-2(5) and AT-2(6) are unclaimed. Where the AO tailors either in, the threat content is added to this curriculum, drawn from the Risk domain's Threat Landscape Monitoring, rather than given an outcome of its own. AT-3(1) and AT-3(2) are not claimed, since environmental and physical security training belongs to the PSO, as the introduction's Scope section defines, and the Control Mapping Methodology treats it as addressed outside the SABER's scope rather than as an unsatisfied residual. AT-3(3) is not claimed either, because hands-on exercises for the population most in need of them run under the Response domain's IR-3(3) claim. AT-3(5) is left to the Compliance domain's Privacy Program Management, which determines the personnel processing personally identifiable information and the content their instruction requires, delivered through this outcome's curricula.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** the general literacy obligation attaches to every person with access wherever the program operates, and the role-based curricula are written per estate rather than once against an enterprise norm.
- **Cyber-Physical System (OT/ICS):** listed because the populations the role-based curricula name include control-system operators, whose instruction has to be written against the equipment they actually touch.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API:** the baseline curriculum reaches every user of every surface, and the privileged administrator and developer curricula are written against these estates specifically.
- **AI/ML System, OT/ICS Device:** cited on the strength of Role-Based Specialized Training alone, since model developers and control-system operators are the populations a narrower list would drop and the ones whose reporting line most often sits outside the security organization.

**Security Impact:** Moderate, because users are the only sensor for social engineering and insider indicators, but phishing-resistant authentication, mail filtering, and behavioral detection give partial coverage when a user does not recognize what they see.

#### GV-2.3.1: Baseline Security Awareness Training

**Description:** Deliver the general literacy training every person with system access completes at onboarding and annually thereafter, covering the program's rules of behavior, its reporting paths, and the recognition of social engineering, insider threat indicators, and anomalous system behavior.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AT-2, AT-2(2), AT-2(3), and AT-2(4) claims. The content dimensions those three enhancements name are what keep it from being an annual click-through.

Refresh the material on the program's cycle and after any incident whose cause a user could plausibly have recognized, since a curriculum that never changes teaches its audience that the obligation is ceremonial.

Delivery into an isolated enclave needs a locally hosted course rather than a link to an enterprise learning platform, and the annual obligation applies to that population identically.

#### GV-2.3.2: Simulated Social Engineering Exercise

**Description:** Run a simulated phishing or social-engineering exercise against the user population on a defined cadence, and target follow-up training at the individuals and units each round identifies rather than revising the general curriculum alone.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AT-2(1) (full) mapping.

Cross-Cutting Discipline is recorded as None rather than Automate. A phishing-simulation platform may script and deliver the exercise, but what it delivers is a human-crafted pretext assessing human judgment rather than a tool-driven check replacing manual review. This framework applies the same reasoning elsewhere in declining to tag penetration testing and red teaming as Automate, and delivery through a tooled platform does not change the substance being assessed.

Results feed back into Baseline Security Awareness Training's curriculum and into Training Completion Tracking and Enforcement's individual record. As a result, a person who repeatedly fails the exercise receives targeted refresher content rather than being counted alongside a population that passed.

It is Level 2 because the baseline literacy curriculum already satisfies AT-2's mandatory obligation on its own. The simulated exercise strengthens the program's evidence that the training actually changes behavior rather than gating ATO by itself.

#### GV-2.3.3: Role-Based Specialized Training

**Description:** Establish and run the role-based curricula the program's higher-consequence populations complete before their role is authorized and on the cycle thereafter, covering privileged administrators, developers, control-system operators, and the personnel who build and operate the program's models.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's AT-3 (full) mapping and is the general role-based obligation the Response domain's Incident Response Team Structure and Training defers to by name. Specialized instruction other pillars build for their own populations is delivered as curricula under this activity rather than as parallel training programs with their own records.

Before authorizing access is the operative timing. In other words, a curriculum has to exist before the role is filled rather than being assembled after the first cohort is already working.

The populations easiest to miss are those whose reporting line sits outside the security organization, such as control-system operators and model developers. Their instruction has to be written against the equipment and artifacts they actually touch rather than against enterprise systems.

#### GV-2.3.4: Training Completion Tracking and Enforcement

**Description:** Track individual completion of the baseline and role-based curricula against the program's access roster, retain the records for the period the program sets, and apply the access consequence that policy defines when the obligation goes unmet.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's AT-4 (full) mapping, whose obligation is documenting, monitoring, and retaining individual training activity rather than delivering the training itself.

Reconciling against the access roster rather than against the roster the learning platform holds is what turns a record into an enforceable control. The population that never enrolled is invisible in any report the platform can produce on its own.

The consequence for non-completion has to be stated in policy and then actually applied. In practice, that means account suspension executed through the Identity domain's account lifecycle machinery rather than a reminder sequence with no terminus.

### GV-2.4: Rules of Behavior and Acceptable Use Policy

**Description:** Holding a user to a limit presumes the user was told the limit in writing and said so. Author the rules of behavior and the acceptable use provisions stating what a person with access may and may not do. These cover the handling of organizational information, the use of external sites and social media, and the prohibition on using organization-issued identifiers and authenticators to create accounts elsewhere. Collect a documented acknowledgment from every individual before access is authorized, re-collect it on the program's cycle and whenever the rules are revised, and give non-acknowledgment and violation a defined escalation path.

**NIST Control Mapping:**

- **PL-4 (full):** the only claim of the control in the framework, whose elements map onto this outcome's activities almost one for one. Establishing and providing the rules is Rules of Behavior Drafting and Publication, while the documented acknowledgment before access is authorized and the re-acknowledgment on revision are User Acknowledgment Collection and Tracking. The review and update of the rules runs on the cadence Policy Lifecycle Management's review activity sets for this document alongside the rest of the policy set.
- **PL-4(1) (full):** the acceptable use half of this outcome is precisely that enhancement's subject, namely restrictions on social media and external sites, on posting organizational information publicly, and on using organization-provided identifiers and authenticators to create accounts on external applications. A program whose rules stop at system usage and say nothing about external sites should not carry the PL-4(1) claim, and the drafting activity is where that content is either written or knowingly omitted.
- **Declined:** PS-6 is the closest neighbor, since its subject is the access agreements an individual signs. However, the PS family belongs to the PSO, as the introduction's Scope section defines, and the Control Mapping Methodology treats it as addressed outside the SABER's scope. PL-4 is the planning-family control whose subject is the rules themselves, which is what this outcome authors. PS-8 is declined on the same basis for the sanctions a violation draws, while the escalation activity here carries the security-side referral rather than the personnel action that follows it. AC-8 is not claimed here, because the logon banner is a technical notification configured on the system rather than the rules document. It is claimed instead by the Protect pillar's Identity domain, User Authentication Controls outcome, whose System Use Notification Banner Configuration activity implements it. PL-1 is not reopened, since the planning family's policy tier is held by the sibling capability's Security Policy Framework.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** one rules set binds every person with access to anything the program operates, and the acknowledgment gates provisioning identically wherever the systems that access reaches are hosted.
- **Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the acknowledgment most often missing is the control-system operator's or the vendor engineer's, whose access arrived through a path the enterprise onboarding process never touched.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the rules bind the person rather than the surface, and there is no estate whose users the document exempts from acknowledging them.

**Security Impact:** Moderate, since an unacknowledged rule set weakens accountability and adverse action against a user, while technical access enforcement still limits what that user can do.

#### GV-2.4.1: Rules of Behavior Drafting and Publication

**Description:** Write the rules of behavior and their acceptable use provisions, stating the responsibilities and expected behavior for information and system usage, the restrictions on external sites, social media, and public posting, and the prohibition on reusing organization-issued identifiers and authenticators elsewhere, then publish them where every bound population can reach them.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the establish-and-provide element of the outcome's PL-4 (full) mapping and the whole of its PL-4(1) claim.

Write for the reader rather than for the assessor. A user who cannot finish a rules document will acknowledge it without reading, which forfeits the acknowledgment's entire evidentiary value and is the most common defect in the artifact.

Publication and versioning run through Policy Lifecycle Management's repository rather than a separate distribution. That way, the exact version an individual acknowledged can be identified later.

#### GV-2.4.2: User Acknowledgment Collection and Tracking

**Description:** Collect a documented acknowledgment from each individual that they have read, understood, and agree to abide by the rules before their access is authorized, and re-collect it on the program's defined cycle and whenever the rules are revised.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the acknowledgment and re-acknowledgment elements of the outcome's PL-4 (full) mapping. Before authorizing access is a sequencing requirement rather than a preference. It puts the acknowledgment inside the provisioning path the Identity domain's account lifecycle machinery runs, instead of in a parallel process that catches up afterward.

Record which version each individual acknowledged, since a re-acknowledgment obligation triggered by revision is unenforceable against a record that says only that the person once signed something.

Populations onboarded outside the enterprise process, such as vendor engineers and control-system operators, are the ones this record most often misses.

#### GV-2.4.3: Non-Acknowledgment/Violation Escalation Workflow

**Description:** Define the escalation path for an individual who has not acknowledged the rules within the required period or is found to have violated them, naming the access consequence, the security-side referral, and the point at which the matter leaves the security organization.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** The workflow's boundary is the part worth fixing in writing. The security organization withholds or suspends access and refers the matter, while any personnel action or sanction runs through the PSO's own process. That is why the outcome declines PS-8.

A violation indicating deliberate misuse rather than error is handed to the Operate pillar's User/Entity Behavior Analytics (UEBA) / Insider Threat Detection investigation workflow. It is not resolved as an access-administration matter.

Non-acknowledgment is the more common case and needs a terminus. A reminder sequence with no access consequence produces a standing population of unacknowledged users, which is the condition the outcome's PL-4 claim cannot survive.

## GV-3: Third-Party and Supply Chain Governance

Most of what a program fields, it did not build, and every control in the Protect and Operate pillars sits on top of components someone else designed, manufactured, and delivered. This capability governs the parties on the far side of that boundary. These include the vendors whose security posture the program inherits along with their products, and the contracts that are the only way a requirement reaches an organization the program has no authority over. They also include the concentration and provenance exposure the resulting supply chain carries, and the supply chain risk management plan (SCRM) that consolidates all of it, following the practices NIST SP 800-161 sets out for cybersecurity supply chain risk management. This capability works at the organizational and contractual layer rather than the technical one, so the technical supply chain work is deliberately not repeated here. Composition records, component acceptance, build provenance, and artifact signing belong to the Application domain's Development and Continuous Integration capability, through SBOM Generation and Enrichment, Vendor SBOM Intake, Dependency Review, Build Provenance and Attestation (SLSA), and Image Signing. Their model-estate counterparts belong to the Artificial Intelligence domain, through AI-BOM Generation, Model Provenance and Integrity Verification, and Trusted Model Registry Source Validation. However, none of those outcomes can oblige a supplier to disclose anything, qualify the supplier in the first place, or reach hardware that never passes through a build pipeline. That is where this capability begins.

### GV-3.1: Vendor Security Risk Assessment

**Description:** A vendor's security posture becomes the program's the moment its product is fielded, and none of that transfer is visible from inside the boundary. Assess each vendor in the program's general supplier population against a defined security questionnaire, and tier the population so that assessment depth and reassessment frequency follow the consequence of a vendor's compromise rather than the value of its contract. Drive the findings each assessment returns to a tracked disposition. The result is the record that makes a supplier decision reviewable later, when the question is no longer whether to onboard the vendor but why the program ever did.

**NIST Control Mapping:**

- **PM-30(1) (partial):** claimed for the prioritization and assessment of suppliers of critical or mission-essential products and services, which the tiering and questionnaire activities perform. The identification half of that enhancement, determining which components and services are critical in the first place, is held by the sibling Supply Chain Risk Assessment and Dependency Mapping, and the two are tracked together.
- **SR-6 (partial):** claimed as a fourth slice, disjoint by population from the three the Protect pillar's Artificial Intelligence domain already holds. Model Selection and Justification assesses the supplier of a model or pretrained checkpoint before adoption, Label Integrity Verification assesses an external labeling supplier, and Third-Party/Foundation Model API Dependency Governance performs the recurring review of a foundation-model API vendor. This outcome holds the general supplier population none of them reaches. The relationship is additive rather than alternative, since an AI/ML vendor is assessed here on the same baseline as any other supplier and then receives the model-specific scrutiny those outcomes and the sibling AI/ML Governance capability add on top. All four are partial and tracked together, because the control obliges the program to assess and review supply chain risks associated with suppliers at a defined frequency and no one population discharges that. The base is cited on the reasoning those three outcomes already recorded, namely that SR-6(1) addresses testing and analysis of delivered elements rather than review of the supplier. Testing a delivered element is work the Application and Artificial Intelligence domains perform under their own claims.
- **CM-8 (partial):** claimed as a further disjoint slice of the component-inventory obligation, covering the self-hosted third-party and vendor-hosted application population that the Application domain's Application Registration and Inventory Logging does not reach, since that outcome's own Affected Components scopes it to First-Party/Custom Application Code alone. An application the program acquires rather than builds is still a component CM-8 obliges the program to inventory, and this is where that population is registered.
- **Declined:** SA-9 is not claimed here, because its subject is the external system service specifically rather than the supplier population generally. It is held by the sibling Contract Security Requirements for the compliance obligation and its monitoring, and by the Artificial Intelligence domain's foundation-model API outcome for that vendor. CA-5 and PM-4 are not claimed by the remediation-tracking activity, since both are the plan of action and milestones, reserved by name for the Risk domain's Plan of Action and Milestones (POA&M). A vendor finding the program cannot close through the vendor becomes an accepted risk or a POA&M item there rather than a second plan of action maintained here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the supplier population supplies the whole estate. The vendors most often assessed by nobody are the ones behind the control-system equipment and the isolated enclave, whose procurement frequently runs outside the enterprise vendor process.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because a supplier stands behind every class the program fields, and the questionnaire, tier criteria, and findings register apply to a vendor regardless of which class its product lands in.
- **Self-Hosted Third-Party Application (COTS):** cited specifically for the registration activity's own CM-8 (partial) slice, since this is the population that activity names.

**Security Impact:** Moderate rather than High, because the assessment informs and constrains a supplier decision without preventing anything itself, and the program's compensating position is that anything a vendor delivers still passes the technical acceptance gates the Protect pillar operates.

#### GV-3.1.1: Vendor Security Questionnaire/Assessment Process

**Description:** Establish the security questionnaire and assessment process every vendor completes before onboarding, fixing the questions asked, the evidence and attestations accepted in place of an answer, the reviewer who adjudicates the response, and the disposition that lets an engagement proceed, and record the questionnaire and process in the SCRM.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the assessment element of the outcome's SR-6 (partial) mapping. Accepting an independent audit report or a recognized certification in place of a completed questionnaire is worth building in deliberately. A questionnaire the vendor's sales team answers from a template is the most common form this artifact takes and the least informative. Naming which third-party attestations substitute for which sections is what keeps the process proportionate without making it ceremonial.

Foreign ownership, control, or influence and the vendor's own subordinate suppliers are the two subjects an assessment most often omits and an AO most often asks about. Both belong in the question set from the first version rather than being added after the first finding.

What this activity owns for FOCI is narrower than it sounds. It records a vendor's disclosed FOCI status and the state of any DCSA-issued mitigation instrument, such as a Special Security Agreement, Board Resolution, Voting Trust, or Proxy Agreement, as a risk-tiering input. It does not own the determination or mitigation itself, which is a facility-clearance process the PSO and DCSA own, as the introduction's Scope section states, rather than a technical risk assessment this outcome performs.

#### GV-3.1.2: Vendor Risk Tiering and Periodic Reassessment

**Description:** Define the criteria that place each vendor in a risk tier, covering the sensitivity of the data it handles, the access its products or personnel hold, and the mission consequence of its failure, then set the reassessment frequency each tier carries so the highest-consequence suppliers are revisited on a schedule rather than at renewal, and record the tiering criteria and reassessment frequencies in the SCRM.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the recurring-review element of the outcome's SR-6 (partial) mapping and the prioritization element of its PM-30(1) (partial) mapping.

Tiering by contract value is the failure mode worth naming, since the supplier with the smallest invoice is routinely the one with the widest access. A tier model that produces that inversion will be ignored by the people it is meant to direct.

Reassessment on a tier's cadence rather than at contract renewal is the operative distinction. Renewal cycles are set by procurement for reasons unrelated to risk, and a multi-year agreement otherwise means a vendor is assessed once and then trusted indefinitely.

#### GV-3.1.3: Vendor Assessment Findings Remediation Tracking

**Description:** Record every finding an assessment or reassessment returns with its severity, the vendor commitment and date attached to it, and its current state, and escalate a finding the vendor will not or cannot close to the risk decision that either accepts it or ends the engagement.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control claim beyond the outcome's, on the reasoning the outcome records for CA-5 and PM-4.

It has a terminus the other tracking registers in this framework do not, because the program cannot remediate on a vendor's behalf. An open finding resolves as a vendor fix, a compensating control the program builds around the product, an accepted risk carried through the Risk domain's Risk Acceptance Process, or a decision not to use the vendor. A register whose items simply age is recording the fourth of those without anyone having chosen it.

Findings that recur across several vendors are the ones worth reading as a clause problem rather than a vendor problem, and they belong back in the sibling Contract Security Requirements clause library.

#### GV-3.1.4: Third-Party Application Registration in Authoritative Inventory

**Description:** Register each self-hosted third-party or vendor-hosted application the program adopts in the program's authoritative inventory once its vendor assessment and risk tier are recorded, capturing the vendor, the product name and version, the endpoint or environment it is reached through, its accountable owner, mission criticality, and classification, and linking to its vendor risk tier, its composition record, and its contractual terms rather than restating them.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries a further disjoint slice of the outcome's CM-8 (partial) mapping, namely the self-hosted third-party and vendor-hosted application population. The Application domain's Application Registration and Inventory Logging does not reach it, since its own Affected Components scope it to First-Party/Custom Application Code alone. Device and Infrastructure's Asset Inventory and Discovery does not reach it either, since it registers the compute and platform assets an application runs on rather than the application itself. An application the program did not build is still an application the program cannot name, locate, or attribute to an owner. This activity closes that gap for the vendor population the same way Application Registration and Inventory Logging closes it for the first-party one.

Registration happens once, at the point the vendor assessment and risk tier are recorded, rather than as a second onboarding step a team can independently skip. The sibling Vendor Security Questionnaire/Assessment Process and Vendor Risk Tiering and Periodic Reassessment activities produce that assessment and tier. The record is a byproduct of the assessment being completed, the same relationship Application Registration in Authoritative Inventory holds to the certification gate that triggers it.

The record links to the vendor risk tier Vendor Risk Tiering and Periodic Reassessment already assigns, rather than restating it. It likewise links to the composition record the Application domain's Vendor SBOM Intake already produces and the contractual terms the sibling Standard Security Clause Library already fixes. As a result, a change to any of the three is read from its own source rather than reconciled against a duplicate copy here.

### GV-3.2: Contract Security Requirements

**Description:** Everything else in this capability is advisory until it appears in an executed agreement, because a supplier owes the program only what the contract says it owes. Maintain the library of standard security clauses the program's acquisitions draw from, and verify that each executed contract, and each subcontract beneath it, actually carries the clauses its scope requires. Then monitor supplier performance against those obligations for the life of the agreement. The contract is the single instrument through which any requirement in this framework reaches a party outside the program's authority.

**NIST Control Mapping:**

- **SA-1 (partial):** claimed here by prior reservation. Security Governance Structure's Security Policy Framework holds the acquisition family's policy tier and names this outcome as the counterpart holding the family-specific procedures. This is the same disjoint-by-layer pairing that outcome records for AC-1 with the Account Management Plan (AMP) and CP-1 with the Contingency Plan (CP). SA-1 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific one available.
- **SA-4 (partial):** claimed as a third slice of a base control the framework divides by function. The Application domain's Security Requirements Definition produces the security functional, strength-of-mechanism, and assurance requirements for software the program specifies, and the Artificial Intelligence domain's Model Selection and Justification produces the eligibility criteria a candidate model must satisfy. This outcome holds the contractual instrument that carries either into an acquisition and adds the elements neither produces, namely the documentation requirements, the allocation of responsibility for security, privacy, and supply chain risk management, and the acceptance criteria. Both of those outcomes named this capability from their own side as owning the flow-down, and all three are partial and tracked together. The base is cited for the general clause content because most of SA-4's enhancements name a specific deliverable an acquisition may demand back from a developer. Which of them a given acquisition includes is a tailoring decision recorded in the clause library rather than a separate outcome. SA-4(9) and SA-4(10) are the exceptions and are cited separately below, since the clause library carries both as standing clauses rather than per-acquisition choices. SA-4(1) and SA-4(2), which the Moderate and High baselines include, and SA-4(8), which an AO may add, remain uncited until the clause library carries them on the same standing basis.
- **SA-9 (partial):** claimed for the requirement that external system service providers comply with the program's security requirements and for the definition of provider oversight and user roles, which is clause content, together with the compliance-monitoring element applied to the general provider population. The Protect pillar holds the same monitoring element for three narrower populations. The Artificial Intelligence domain's Third-Party/Foundation Model API Dependency Governance holds it for a foundation-model API vendor, and the Application domain's External Runtime Service and Client-Side Code Governance holds it for the conventional external services an application calls in its request path. The Identity domain's AI Agent Identities holds it for the external tool-providing servers an AI agent's tool-calling loop reaches. The sibling Inherited Control Validation holds it for the providers whose controls the authorization inherits. The five are disjoint by population, and all are tracked together.
- **SR-3(3) (full):** claimed full because sub-tier flow down, which ensures the controls in a prime contractor's contract also appear in its subcontractors' contracts, is precisely the flow-down verification activity below and is unheld elsewhere. The base SR-3 is not reopened here, since it is held by the sibling Supply Chain Risk Assessment and Dependency Mapping and by three Application domain outcomes.
- **SR-5 (partial):** claimed for the contract tools element of employing acquisition strategies, contract tools, and procurement methods against supply chain risk. It is joint with the sibling Hardware and Firmware Provenance Verification, which holds the procurement-methods element for trusted-supplier and authorized-reseller sourcing, and the two are disjoint and tracked together.
- **SR-8 (full):** claimed full as the only claim of the control in the framework, whose subject is establishing agreements and procedures with supply chain entities for notification of supply chain compromises and of assessment or audit results. Both halves are clause content maintained here, with performance monitored below, and SR-8 has no enhancements in Rev 5.
- **PM-17 (full):** the only claim of the control in the framework, carried by CUI Protection Requirements for External Systems, which establishes and maintains the process that ensures external parties protect the program's controlled unclassified information on their own systems.
- **SA-4(9) (full):** claimed full because the clause library requires the developer to identify the functions, ports, protocols, and services intended for organizational use early in the acquisition, which is the whole of the enhancement. The disclosure then informs the program-side CM-7 decision that the Network and Environment domain's Platform Service Network Integration holds, which this claim does not reopen.
- **SA-4(10) (full):** claimed full because the clause library restricts any acquisition that delivers a PIV capability to products on the FIPS 201 approved products list. The Identity domain's Credential Management issues credentials on products bought under that clause rather than holding the restriction itself.
- **SA-15(3) (full):** claimed here rather than under the sibling Supply Chain Risk Assessment and Dependency Mapping because the enhancement obliges the developer to perform the criticality analysis, and the program can impose that only through a contract clause. The clause sets the decision points and the level of rigor the enhancement leaves to the organization. The sibling dependency mapping then reads the developer's results rather than rating criticality again, which keeps it consistent with its own RA-9 position.
- **Declined:** SA-9(2) is not claimed anywhere in the framework. The enhancement obliges an external service provider to identify the functions, ports, protocols, and services their service requires, which is a disclosure requirement written into an acquisition rather than a design activity. The program-side decision about what a provider-managed service is then permitted inside the network is the CM-7 base claim the Network and Environment domain's Platform Service Network Integration holds. Since SA-9(2) is in the Moderate and High baselines, most programs satisfy it through the clause library maintained under this capability and cite it here once that clause is in the library. SR-5(1) and SR-5(2) are not claimed here either, the first being unheld anywhere in the framework and the second belonging to Dependency Review and Model Selection and Justification for their own artifact classes. PS-7 is not claimed here, and the Identity domain's Access Process for Third-Party Support holds only its access-granting slice. The security requirements imposed on external personnel, and the screening and notification obligations that follow them, belong to the PSO, as the introduction's Scope section defines. The Control Mapping Methodology treats them as addressed outside the SABER's scope rather than as an unsatisfied residual. Where a clause in the library carries a personnel requirement, it carries the PSO's language rather than language written here.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because an acquisition can be for anything the program operates. The agreements most often lacking security clauses are the ones for control-system equipment and isolated-enclave hardware, bought through vendors whose contract templates predate the program's security requirements.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the clause library, the flow-down check, and the compliance monitoring attach to the agreement rather than to the asset class it delivers, and no class the program fields is beyond the reach of some contract.

**Security Impact:** Moderate, because the contract is the only way to hold a supplier to an obligation, but what a supplier delivers still has to pass the technical acceptance and provenance gates the Protect pillar operates.

#### GV-3.2.1: Standard Security Clause Library

**Description:** Build and maintain the library of reusable security clauses acquisitions draw from, covering the security functional and assurance requirements, documentation and its protection, allocation of responsibility for security, privacy, and supply chain risk management, acceptance criteria, right-to-audit and assessment access, compromise and audit-result notification obligations, personnel and data handling terms, and the obligation to flow the same clauses down to subcontractors, and record the clause library in the SCRM.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SA-4 (partial), SA-9 (partial), SR-5 (partial), and SR-8 (full) mappings. This activity also carries the outcome's SA-4(9) (full), SA-4(10) (full), and SA-15(3) (full) mappings. The clause it is most often missing is the right to assess. Without it, the sibling Vendor Security Risk Assessment can request a questionnaire response but cannot compel one, and the audit-result notification half of SR-8 has no mechanism behind it.

Clause language is drafted with contracting and legal counsel rather than by the security organization alone. That is a sequencing constraint on the whole outcome and the reason its effort and duration exceed anything else in this capability.

Tier the library so that a clause set matches the acquisition rather than attaching every clause to every purchase, since a template that makes a commodity purchase uneconomic is the template a program routes around.

#### GV-3.2.2: Contract Security Requirement Flow-Down Verification

**Description:** Verify before award, and at each modification, that the executed contract carries the clause set its acquisition tier requires, and that the prime contractor has flowed the same obligations down into its subcontracts.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-3(3) (full) mapping and the verification half of its SA-4 (partial) mapping.

The sub-tier is where the obligation is actually lost, because a prime that accepted a clause has an incentive to accept it and no particular incentive to pass it on. A program that has verified only the prime contract has verified the layer least likely to be the problem.

Verifying before award is the point that matters. After award, the only available remedy is a modification the supplier must agree to, which converts a security requirement into a negotiation the program has already lost leverage in.

#### GV-3.2.3: Contract Security Compliance Monitoring

**Description:** Monitor each supplier's performance against the security obligations its contract carries for the life of the agreement, collecting the attestations, assessment results, and notifications the clauses require and recording non-performance as a finding against the vendor.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the monitoring element of the outcome's SA-9 (partial) mapping and the performance half of its SR-8 (full) mapping.

Its annual cadence covers the attestation and assessment-result collection only. A supplier compromise notification arriving under SR-8 is event-driven and is handled as an incident through the Operate pillar's Response domain rather than absorbed into a compliance review. That distinction is the one most worth building into the intake path before the first notification arrives.

Findings raised here are recorded against the vendor in the sibling Vendor Security Risk Assessment's remediation register rather than in a second register maintained by contracting. That way, assessment history and contract performance resolve to one view of the supplier.

#### GV-3.2.4: CUI Protection Requirements for External Systems

**Description:** Require every contractor and external party that processes, stores, or transmits the program's controlled unclassified information on its own systems to protect it to the applicable federal requirements, flow the obligation into contracts and subcontracts, verify compliance before CUI is shared, and document the requirement and its verification method in the SCRM.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-17 (full) mapping. For DoD contractors, the requirement is set by DFARS clause 252.204-7012 and NIST SP 800-171, and verified through the assessment program the department operates. It is Level 2 because PM-17 is an organization-level control outside the system baselines. However, a program sharing CUI with performers, which most IL5 programs do, treats it as mandatory, since the performer's system is where the CUI actually sits.

### GV-3.3: Supply Chain Risk Assessment and Dependency Mapping

**Description:** Concentration is the exposure a supply chain hides best, because each individual acquisition looks reasonable and only the aggregate shows how much of the mission rests on one supplier, one component, or one country of origin. Run the standing supply chain risk assessment across the software and hardware the program acquires, and map the components, services, and vendors the mission depends on so that single-source and concentration exposure is visible before it is load-bearing. Drive what the assessment finds to a tracked disposition. This assessment is organizational and continuing, which sets it apart from the per-component checks the build pipeline performs on a manifest change.

**NIST Control Mapping:**

- **PM-30(1) (partial):** claimed for the identification of suppliers of critical or mission-essential technologies, products, and services, which the dependency mapping activity performs. The prioritization and assessment of those suppliers is the sibling Vendor Security Risk Assessment's tiering and questionnaire work, and the two are tracked together.
- **RA-3(1) (partial):** claimed as a second slice, disjoint by subject from the Artificial Intelligence domain's Model Selection and Justification, which assesses the supply chain risk of a candidate model, its producer, and its declared training corpus. What is claimed here is the general assessment across the software and hardware the program acquires, together with the update obligation the enhancement attaches on significant supply chain change, and the two are tracked together.
- **SR-3 (partial):** claimed as a fourth slice of a base control the framework divides by altitude rather than by artifact. The Application domain's Dependency Review holds the component acceptance policy enforced at a pull request, Vendor SBOM Intake holds the supplier-manifest intake process, and Trusted Internal Package Repository holds the controlled ingress path a language-ecosystem component enters the program through. All three are pipeline-triggered moments, while this outcome holds the standing organizational process the control's first and third elements describe, namely establishing a process to identify and address weaknesses in supply chain elements and documenting the selected supply chain processes and controls. All four are partial and tracked together. The distinction matters because a program with only the three pipeline checks has a supply chain process that runs when a developer changes a manifest or fetches a package and at no other time, leaving every acquired appliance, service, and piece of equipment unexamined.
- **Declined:** RA-9 is not claimed even though critical-component identification is nominally its subject. The Operate pillar's Asset Criticality and Business Impact Assessment holds the general criticality analysis and states that the rating should be drawn from one shared asset register rather than rated twice on scales that disagree. The Recovery domain's Backup Coverage Strategy and Recovery Objective Definition (RTO/RPO) each honored that position in turn. What this outcome adds is the supplier and component dependency graph laid over that register rather than a fresh criticality rating. SR-3(1) is not claimed, because identifying where the program has no diverse supply base is work performed here, but employing a diverse set of sources is a procurement action this outcome informs rather than executes. It is recorded as a gap in the sense the Control Mapping Methodology's gap identification step describes. SR-5(1) is declined on the same basis for ensuring adequate supply of critical components. SR-7 is not claimed either, since supply chain operations security, which protects information about what the program buys and from whom, runs through the program's OPSEC discipline under the PSO in a SAP context rather than through any SABER outcome. The findings this outcome produces are marked and handled accordingly. CA-5 and PM-4 are not claimed by the remediation-tracking activity, since both are reserved by name for the Risk domain's Plan of Action and Milestones (POA&M).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the assessment covers whatever the program acquires. The dependencies that surface last are the ones underneath the control-system estate, where a single vendor frequently supplies the equipment, its firmware, its engineering software, and its maintenance.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the dependency graph is only useful if it is drawn across the whole acquired estate. A concentration exposure becomes invisible precisely when one of the classes carrying it has been left out of the picture.

**Security Impact:** Moderate, because the assessment produces visibility and prioritization rather than an enforcement mechanism, and the enforcement that acts on it lives in the sibling contract and provenance outcomes.

#### GV-3.3.1: Software/Hardware Supply Chain Risk Assessment

**Description:** Assess the supply chain risk carried by the software, hardware, and services the program acquires, examining each source's origin, ownership and control, development and delivery practices, and support commitments, update the assessment on the program's cadence and whenever the supply chain, the system, or its operating environment changes materially, and record the assessment method and scoring scale in the SCRM.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3(1) (partial) mapping and the process-establishment element of its SR-3 (partial) mapping.

Scope it against the acquisition population rather than the code population. The components a build pipeline already resolves are assessed by Dependency Review on every manifest change and need no second treatment here. On the other hand, the appliance, the managed service, the engineering workstation, and the OT controller reach the program through a purchase order and are otherwise assessed by nobody.

Assessment results are scored on the program's existing scale from the Risk domain's Risk Assessment Methodology rather than on a supply-chain-specific scale. As a result, a supply chain finding is comparable against the rest of the register when it competes for the same remediation budget.

#### GV-3.3.2: Critical Component/Vendor Dependency Mapping

**Description:** Map which components, services, and vendors the program's mission-essential functions actually depend on, reading criticality from the program's shared asset register rather than rating it again, record where a single supplier, component, or country of origin carries more of that dependency than the program has decided to accept, and record the mapping methodology and concentration criteria in the SCRM.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's PM-30(1) (partial) mapping and is the identification half tracked jointly with Vendor Risk Tiering and Periodic Reassessment.

The mapping is worth carrying at least one level below the direct supplier, because concentration usually appears there rather than at the prime. Several independent vendors resolving to one upstream manufacturer, one certificate authority, or one cloud region is the pattern that looks like diversity on a vendor list. In an outage, it behaves like a single point of failure.

Where the program lacks visibility below the prime, the gap itself is the finding, and the clause that would close it belongs in the sibling Contract Security Requirements library.

#### GV-3.3.3: Supply Chain Risk Finding Remediation Tracking

**Description:** Record each supply chain risk finding with its owner, its planned treatment, and its target date, and track it to closure or to an explicit risk decision when the treatment available to the program does not reduce the exposure.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent control claim beyond the outcome's, on the reasoning the outcome records for CA-5 and PM-4.

Supply chain findings resist closure more than most, because the treatments available are slow ones. They include qualifying a second source, migrating off a component, or renegotiating a term at renewal, and a register that only counts open items will show this population as permanently failing.

Recording the treatment path alongside the finding is what makes the difference legible to the AO. A finding whose only honest treatment is acceptance is escalated to the Risk domain's Risk Acceptance Process rather than carried open indefinitely.

### GV-3.4: Hardware and Firmware Provenance Verification

**Description:** Hardware arrives having passed through hands the program never sees, and a component substituted, modified, or counterfeited in transit sits beneath every control layered above it. Restrict procurement to suppliers and resellers the program has qualified, and inspect what arrives and what returns from vendor service for the counterfeit and tamper indicators the program defines. Authenticate firmware cryptographically against its producer before it is installed. The equipment in scope is the program's own, since the hardware underneath a cloud-hosted workload belongs to the provider and is reached through supplier assessment rather than through inspection.

**NIST Control Mapping:**

- **SI-7(15) (partial):** claimed for the cryptographic authentication of firmware prior to installation, which is that enhancement's literal subject. It joins the group tracked jointly with the Application domain's Image Signing and the Artificial Intelligence domain's Model Provenance and Integrity Verification, Signed/Hashed Reference Models, and Training Artifact Signing, and it is split from all of them by artifact class.
- **SR-4 (partial):** claimed for the hardware and firmware artifact class, which is the one the framework's eight existing SR-4 (partial) claimants do not reach. Those cover software packages, container images, build artifacts, registry content, models, AI-BOMs, and datasets across the Application, Artificial Intelligence, and Data domains, and none of them documents or maintains provenance for a physical component or the firmware loaded onto it.
- **SR-5 (partial):** claimed for the procurement-methods element of the control, namely the authorized-reseller and qualified-supplier sourcing requirement. It is joint with the sibling Contract Security Requirements' contract-tools element, and the two are tracked together.
- **SR-9 (partial):** a tamper protection program spans the full life of a component, and what this outcome implements is its delivery, receipt, and in-service inspection portion.
- **SR-10 (full):** claimed full for the inspection of systems and components to detect tampering, covering both the receipt case and the indication-triggered case the control contemplates, equipment returning from vendor service or from travel among them.
- **SR-11 (full):** claimed full, and no other outcome in the framework claims the control. The anti-counterfeit policy and procedures its first element requires are produced across the sourcing and receipt activities below, and reporting a detected counterfeit to its source and to the roles the program names is part of the receipt activity's disposition path.
- **SR-11(1) (full):** claimed full for training the receiving and engineering personnel who perform detection. The instruction itself is delivered as a curriculum under Policy and Awareness's Role-Based Specialized Training rather than as a parallel training program, which is the arrangement that activity states and the same pattern the Compliance domain's Privacy Program Management uses for AT-3(5).
- **SR-11(2) (partial):** claimed for the inspection a serviced or repaired component receives before it returns to service. The custody and configuration record of the component while it is out for service runs through the Device and Infrastructure domain's asset inventory and Configuration Management Plan (CMP) rather than here.
- **SR-11(3) (full):** claimed full and carried by Periodic Counterfeit Component Rescan. The receipt and indication-triggered inspection above covers custody-change moments, and this activity adds the standing, fixed-frequency rescan of the fielded population the enhancement requires. SR-11(3) is not allocated to any SP 800-53B baseline, so a program carries the activity where its AO or a supply chain overlay requires it.
- **SR-12 (partial):** claimed for the physical disposition of a hardware or firmware component retired from service or replaced for a supply-chain reason, carried by Component Disposal and Sanitization Verification. It is disjoint by subject from the Device and Infrastructure domain's Resource Decommissioning Governance, whose MP-6 (partial) claim, by that outcome's own account, wipes and reclaims the data a decommissioned compute, storage, or platform-service resource held rather than covering the full physical-media-disposal breadth MP-6 also spans. What this outcome claims under SR-12 is the adjacent ground neither claim reaches alone, namely dispositioning the physical component itself so it cannot be harvested for counterfeit re-introduction elsewhere in the supply chain or retained for the intelligence value its design and configuration carry. The claim is partial because it covers the disposal decision and its verification rather than every disposal technique and method the control contemplates for every asset class the program holds. It is also the outcome's only physical-disposal claim reaching the OT and legacy device population that Resource Decommissioning Governance's own Deployment Type excludes, since that population retires through vendor and physical processes its Secure Decommissioning Procedures and Orphaned Resource Detection activities do not reach. A third slice is held by the Artificial Intelligence domain's Model Decommissioning and Disposal for the artifact class this outcome's own Affected Components excludes, because a trained model has no physical article for Component Disposal and Sanitization Verification to inspect.
- **Declined:** SR-9(1) is not claimed, since employing anti-tamper technologies throughout the system development life cycle is developmental program protection engineering that no SABER outcome currently performs, and it is recorded as a gap. PE-3 and the rest of the physical protection family are not claimed either. The security of the receiving area and the custody of equipment inside the facility belong to the PSO, as the introduction's Scope section defines, and the Control Mapping Methodology treats them as addressed outside the SABER's scope. What is claimed here is the security inspection performed on the article rather than the physical control of the space it is inspected in.

**Deployment Type:**

- **On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** each is an environment whose equipment the program procures, receives, inspects, and eventually dispositions itself, and a program with any hybrid footprint carries this outcome for that equipment.
- **Cloud:** excluded, because a cloud-hosted system's underlying hardware belongs to the provider and is never procured, received, or inspected by the program. The provider's hardware supply chain is reached through the sibling Vendor Security Risk Assessment instead.

**Affected Components:**

- **Virtual Machine/Server, Cryptographic Hardware/HSM:** cited rather than bare Compute, since a container, a serverless function, and an account or subscription boundary present nothing to source, receive, or disposition.
- **Object/File Storage, Removable Media:** cited rather than bare Storage/Database, because the physical articles in that category are the SAN and NAS volumes the program racks and the portable media it accepts into and destroys out of an enclave. A database service, a cache, a search index, and a SIEM platform are software the program runs on hardware already counted elsewhere in this list. Removable Media rests on Counterfeit and Tamper Detection at Receipt and Component Disposal and Sanitization Verification rather than on Firmware Provenance and Integrity Verification, since a passive medium carries no firmware image to authenticate against a producer.
- **Network Infrastructure, Device/Workstation, OT/ICS Device:** kept at the parent level, because each spans a device population that arrives through a purchase order and is received, rescanned, firmware-verified, and dispositioned as a physical article across most of its sub-values.
- **Application/API, AI/ML System:** excluded as artifact classes with no physical article to inspect.

**Security Impact:** High, because a counterfeit or tampered component sits beneath every control layered above it, and none of those controls registers a failure.

#### GV-3.4.1: Trusted Supplier and Authorized Reseller Sourcing Requirements

**Description:** Define the sourcing requirement that binds procurement to original manufacturers, authorized resellers, and suppliers the program has qualified, name the evidence a supplier provides to establish that status, state the approval path for the exceptions a sole-source or obsolescence situation forces, and record the sourcing requirement in the SCRM.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the prevention element of the outcome's SR-11 (full) mapping and its SR-5 (partial) mapping. Restricting the path a component can take into the program is the cheapest counterfeit control available.

The exception path is the part that has to exist rather than the part that has to be strict. End-of-life OT and legacy equipment is frequently obtainable only through secondary markets, and a sourcing rule with no sanctioned exception produces undocumented grey-market purchases instead of compliance.

An exception granted here is recorded through Policy and Awareness's Policy Exception Management and carries a heightened inspection requirement at receipt rather than standing on its own.

#### GV-3.4.2: Counterfeit and Tamper Detection at Receipt

**Description:** Inspect incoming hardware and components on receipt, and again when a serviced or repaired component returns, against the program's defined counterfeit and tamper indicators, covering packaging and seal integrity, markings, serial and lot verification against the supplier's record, and physical characteristics, report a detected counterfeit to its source and to the roles the program names, and record the indicator set and reporting path in the SCRM.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-10 (full), SR-11(2) (partial), and SR-11(1) (full) mappings, together with the detection and reporting elements of SR-11 (full). It also carries the receipt and in-service portion of the SR-9 (partial) claim.

Inspection has to happen before the component is placed into service and before its packaging is discarded, which makes it a receiving-dock process rather than an engineering one. The personnel who perform it are frequently logistics staff rather than security staff, which is exactly why SR-11(1)'s training obligation is claimed by this outcome.

Indication-triggered inspection is the other half worth writing down. Equipment returning from vendor service, from a repair depot, or from travel outside program control has left custody, so it is inspected on return whether or not anything looks wrong.

A detected counterfeit is quarantined rather than returned to the seller as a first move, since returning it destroys the only evidence available to the incident and the reporting obligation both.

#### GV-3.4.3: Periodic Counterfeit Component Rescan

**Description:** Rescan the program's fielded hardware and firmware inventory against the defined counterfeit and tamper indicator set on a fixed, standing frequency, independent of the receipt and in-service indication triggers that drive Counterfeit and Tamper Detection at Receipt, and record each rescan's results and disposition in the device inventory.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Moderate

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-11(3) (full) mapping.

Counterfeit and Tamper Detection at Receipt inspects a component only at the moments it changes custody, namely receipt or return from service. This activity adds the standing scan of the fielded population the enhancement requires, regardless of whether any such moment has occurred.

SR-11(3) is not allocated to any SP 800-53B baseline, which is why Maturity Model is recorded as Level 2. A program carries this activity where its AO or a supply chain overlay requires it.

Prioritize the annual rescan against equipment installed in physically less-controlled or higher-risk locations first. A rescan program that reaches the whole fielded estate only once every several years satisfies the letter of a fixed frequency while defeating the enhancement's intent.

#### GV-3.4.4: Firmware Provenance and Integrity Verification

**Description:** Obtain firmware only from the manufacturer or an authorized distribution channel, verify its signature or published hash against the producer before installation, record the verified version, source, and verification result for each device in the device inventory this activity's Supplemental Guidance names so the provenance of what is running is answerable later, and record the sourcing-and-verification requirement itself in the SCRM rather than in that per-device record.

**Control Type:** Technical

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's SI-7(15) (partial) and SR-4 (partial) mappings.

Cross-Cutting Discipline is recorded as None because the verification is procedural wherever the device cannot enforce it. Where the platform supports signed firmware and secure update, the activity is realized as an automated gate in the update path and is properly recorded as Automate at that point. However, the OT and legacy population this outcome exists for largely cannot, and a manual hash check against a manufacturer-published value is the honest form the control takes there.

The version and source record produced here is written into the same device inventory the Device and Infrastructure domain's Secure OT/Legacy Device Baselines tracks approved firmware levels in, rather than a second inventory maintained by this capability. That outcome establishes which version is approved, and this one establishes that the bytes installed are the manufacturer's.

Boot-time verification of the running image is not claimed here, since the Device and Infrastructure domain's Endpoint Detection holds SI-7(9) for the endpoint and compute fleet.

Applicability is narrower than the outcome's Affected Components in one respect. Removable Media carries no firmware image for this activity to authenticate, so that sub-value is reached instead by the receipt inspection and disposal activities beside it.

#### GV-3.4.5: Component Disposal and Sanitization Verification

**Description:** Dispose of a hardware or firmware component retired from service or replaced for a supply-chain reason using the defined destruction or disposal technique its classification requires, verify and record that disposition, confirm the component cannot be recovered for counterfeit re-introduction elsewhere in the supply chain or retained for the intelligence value its design and configuration carry, and record the disposal technique-by-classification policy in the SCRM.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's SR-12 (partial) mapping and closes the loop the sourcing, receipt, and in-service activities above open but do not themselves close. A component qualified at sourcing and inspected at receipt still leaves the program's custody eventually, and what happens to it then is this activity's subject rather than theirs.

It is disjoint by subject from the Device and Infrastructure domain's Resource Decommissioning Governance, whose MP-6 (partial) claim wipes and reclaims the data a decommissioned compute, storage, or platform-service resource held. That outcome's own guidance records that its claim reaches data sanitization rather than the full physical-media-disposal breadth MP-6 also spans. This activity is where that adjacent ground, namely the physical component's own disposition, is actually claimed.

Event-driven cadence follows from the trigger, since disposal is performed per retirement or replacement event rather than on a fixed calendar. It also reaches the OT and legacy device population that Resource Decommissioning Governance's own Deployment Type excludes. That population retires through vendor and physical processes its Secure Decommissioning Procedures and Orphaned Resource Detection activities do not reach.

### GV-3.5: Supply Chain Risk Management Plan (SCRM)

**Description:** Author the supply chain risk management plan (SCRM) as this capability's governing deliverable, since a program that made every determination in this capability and recorded none of them has, from the position an assessor reads from, made none of them. The plan consolidates the vendor assessment questions and tiering criteria, the contract clause standards and flow-down obligations, the supply chain risk assessment method and the critical component and vendor dependency picture, the sourcing, inspection, firmware verification, and disposal and sanitization requirements, and the team that leads the work with the roles it holds. Approve it, distribute it to the elements it names, protect it from unauthorized disclosure and modification, and revise it as the determinations feeding it change. The plan consolidates rather than originates, with each contributing outcome depositing into it from its own side, and it records the SR-8 supplier notification terms Contract Security Requirements produces beside the reporting path the Response domain's IRP holds, so that no responder has to infer which document governs a supplier compromise.

**NIST Control Mapping:**

- **PM-30 (partial):** claimed for the supply chain risk management strategy dimension the SCRM carries at program level, namely the risk appetite for supply chain risk, the mitigation approaches the program will accept, and the roles that own the work. The control's own subject is an organization-wide strategy sitting above any single system. Where the program operates beneath such a strategy, the SCRM implements it rather than replacing it, which is why the claim is partial.
- **SR-1 (partial):** claimed for the supply-chain-family procedures dimension. Security Governance Structure's Security Policy Framework holds SR-1's policy tier and names this outcome as the procedures counterpart, and the pairing is the same disjoint-by-layer arrangement it records for SC-1 with the Key Management Plan (KMP) and IR-1 with the IRP. SR-1 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific one available.
- **SR-2 (full):** claimed full on the clause-by-clause reasoning the Response domain's Incident Response Plan (IRP) applied to IR-8 and the Recovery domain's Contingency Plan (CP) applied to CP-2, rather than by carrying either conclusion across. SR-2's three clauses map onto the three activities below without residue. Developing the plan for managing supply chain risks across research and development, design, manufacturing, acquisition, delivery, integration, operations and maintenance, and disposal is SCRM Development and Authoring. Reviewing and updating it at a defined frequency, or as threat, organizational, or environmental change requires, is SCRM Periodic Review and Revision. Protecting it from unauthorized disclosure and modification is met by holding it under the marking, version control, and access restriction the program applies to its other authorization artifacts. The comparison that decides the claim is the one CP-2 forced, since CP-2 carries seven live enhancements, three of them held by sibling outcomes, which made the base claim a statement about division rather than about completeness.
- **SR-2(1) (full):** SR-2 carries exactly one enhancement. Unlike IR-8(1), whose subject is a breach population the framework does not assume, SR-2(1)'s subject is the SCRM team itself, which this outcome constitutes. It is therefore claimed full alongside the base rather than left to a tailoring decision, and no sibling holds any share of either.
- **Declined:** PM-30(1) is not claimed here, being held jointly by the siblings Vendor Security Risk Assessment and Supply Chain Risk Assessment and Dependency Mapping, which perform the identification, prioritization, and assessment it requires.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the plan governs acquisition for the whole estate. The content that exists in it for no other reason is the OT and legacy sourcing exception path and the isolated enclave's media and equipment transfer terms.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the plan is the capability's governing document rather than a control applied to an asset, and each determination it consolidates reaches whichever classes its originating outcome reached.

**Security Impact:** Moderate, since the plan consolidates determinations made and enforced by the sibling assessment, contract, and provenance outcomes rather than enforcing anything itself.

#### GV-3.5.1: SCRM Development and Authoring

**Description:** Author the supply chain risk management plan, consolidating the vendor assessment and tiering criteria, contract clause and flow-down standards, supply chain risk assessment method and dependency picture, and sourcing, inspection, firmware verification, and disposal and sanitization requirements this capability produced, naming the supply chain risk management team, its members' roles and responsibilities, and the activities it leads, and marking and storing the result at the classification and access restriction its content requires.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the plan-development clause of the outcome's SR-2 (full) mapping, the whole of its SR-2(1) (full) mapping, and the protection clause SR-2c requires. That is why marking and storage are stated in the Description rather than assumed. A document naming the program's critical suppliers, its single-source dependencies, and the components it inspects most closely is a targeting aid for anyone who obtains it, which is the exact concern SR-7's operations security subject describes.

It is authored once the determinations it consolidates exist and does not make them itself.

The team named under SR-2(1) is a standing cross-functional group rather than a new organization, drawing the ISSE, contracting, procurement, logistics, and the engineering owners of the OT estate. Naming its members by position rather than by individual follows the same rule Security Governance Structure's Security Roles and Responsibilities applies to its responsibility matrix.

#### GV-3.5.2: SCRM Review and Approval

**Description:** Route the drafted SCRM through stakeholder review, secure formal approval from the accountable authority, and distribute the approved plan to the contracting, procurement, logistics, and engineering elements it assigns responsibilities to.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Approval fixes the frequency at which the plan must be reviewed again, and that frequency is the cadence SCRM Periodic Review and Revision runs on rather than a separate schedule chosen there.

Distribution matters more for this plan than for most, because the people whose behavior it governs sit largely outside the security organization. A receiving clerk who never received the inspection requirement will not perform it, and a contracting officer who never received the clause library will award without it.

Where the plan's supplier and dependency content is more sensitive than its procedural content, distribute a procedural extract to the operating elements. Hold the full document to the approving authority and the SCRM team, rather than restricting the whole plan to the point where nobody who needs it can read it.

#### GV-3.5.3: SCRM Periodic Review and Revision

**Description:** Review the SCRM on the cadence its approval fixed, and revise it when a threat to the supply chain, a change in the program's supplier base or dependency picture, an organizational or contracting change, or a problem encountered in applying the plan makes any determination it records wrong.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries SR-2b of the outcome's mapping and supersedes the One-Time issuance SCRM Development and Authoring produces.

The annual cadence is a floor, and the trigger that actually drives revision here is external rather than internal. A supplier acquisition, an ownership change, a public compromise, or a component reaching end of support all invalidate plan content without anything inside the program having changed. The framework's other plan-type deliverables do not share that pattern.

Revisions are fed by the two sibling remediation registers and by the dependency mapping refresh, so a finding that could only be closed by changing the plan resolves here rather than staying open against an outcome that cannot close it.

## GV-4: AI/ML Governance

An AI/ML system is settled as a mission decision well before it becomes an engineering one, and every control the Artificial Intelligence domain operates assumes that someone entitled to make that decision made it deliberately. What is governed here sits above those controls rather than inside them. It spans the inventory of what the program is actually doing with AI/ML and how much risk each use carries, the responsible AI principles the program commits to, and the board that admits a use case by tier before data engineering begins. It also spans the crosswalk to the AI-specific frameworks the program answers to, and the escalation path for supplier and model risk that technical assessments can surface but not resolve. Nothing technical is built here. Model registration, robustness and adversarial testing, red teaming, model cards, and drift monitoring all belong to the Artificial Intelligence domain and are referenced by name rather than restated.

### GV-4.1: AI/ML Use Case Inventory

**Description:** A program cannot govern AI it does not know it is running, and the uses that reach a fielded decision path without ever having looked like a project are the ones no control has touched. Maintain the authoritative inventory of the AI/ML use cases the program operates or has proposed, fed both by the engineering intake path and by active discovery of work already underway. Assign each entry a risk tier from documented criteria covering mission consequence, data sensitivity and authority, human oversight, and autonomy. Reassess the inventory and its tiers on a cadence, since a use case's tier moves when its purpose, its data, or its degree of autonomy changes rather than when its code does.

**NIST Control Mapping:**

- **PM-5 (partial):** the only claim of this control in the framework, whose subject is an organization-wide inventory of systems rather than of components. What is held here is the AI/ML portion of that inventory together with the defined-frequency update the control requires, while the program's full system inventory beyond that slice is a deliberate scope decision rather than an open gap. PM-5 is not allocated to any SP 800-53 Rev 5 baseline. In a single-system program, which is the SABER's target context, the organization-wide inventory PM-5 asks for has limited independent value beyond the boundary the SSP already defines. There is ordinarily one system to inventory rather than a portfolio, so a dedicated cross-system inventory outcome would mostly restate the SSP's own system-identification content. A program operating multiple distinct authorization boundaries under one PMO would need to extend this scoping, and the AI/ML slice held here remains the one portion of PM-5 the framework carries. The base is cited because PM-5(1)'s subject is an inventory of personally identifiable information, which belongs to the Compliance domain's Privacy Program Management rather than to this outcome.
- **PM-11 (partial):** claimed for the control's second element, the determination of the information protection needs arising from the program's defined mission and business processes. That is precisely what the tier criteria encode when they fix the review depth and control rigor an AI/ML-enabled mission process requires. It is disjoint by element from the sibling AI/ML Governance Review Board, which holds PM-11c. Both are partial and tracked together, and PM-11 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific one available.
- **RA-3 (partial):** claimed as a third slice of a base control the framework divides by granularity. Both prior claimants are named because the distinction only holds if all three are read together. The Application domain's Deployment Risk Threshold Evaluation assesses a candidate release of the program's own software, and the Artificial Intelligence domain's identically named outcome assesses a candidate trained model version, both being system-level assessments of a specific deployable unit performed at a promotion gate. What is claimed here is the assessment performed on a use case at the business and mission level, before a model has been selected or a system exists to score. This is the perspective RA-3b names when it requires risk assessment results and risk management decisions from the organization and mission and business process perspectives to be integrated with system-level assessments. The two gate outcomes consume the tier this one assigns rather than producing it, and the reassessment activity holds the control's review and update elements here at use-case granularity. A fourth slice is held by the sibling Program-Level AI Threat Assessment for the organization tier of the same three-tier model, an aggregate, architecture-wide assessment of the AI estate as a whole rather than of any one use case or deployable unit within it. All four are tracked together. The Artificial Intelligence domain's Self-Reported AI Risk and Data Profile Questionnaire declined RA-3 on the reasoning that a pre-development declaration reaches neither of the two existing granularities, and that reasoning stands. What that activity collects is an unverified statement from the requesting team, while what is claimed here is the adjudicated determination the governance function makes against documented criteria, which is the difference between an input and an assessment.
- **Declined:** CM-8 and CM-8(1) are deliberately not reopened. The Artificial Intelligence domain's Model Registration and Inventory Logging holds them for the trained model version written at the certification gate, and the Device and Infrastructure domain's Asset Inventory and Discovery holds them for the compute, storage, and platform-service estate underneath it. A use case is neither of those, and the two registers are linked rather than merged. An entry here points at the model versions registered against it, while a registered model version with no use-case entry above it is exactly the finding the discovery activity exists to produce. RA-2 is not claimed, since the impact-level categorization of a system and its information types is the Authorization Management capability's Security Categorization. A governance tier decides how much oversight a use case receives rather than issuing a categorization against the program's information-type definitions, which is the basis the Artificial Intelligence domain's intake questionnaire and the Data domain's Data Discovery, Labeling, and Classification both recorded.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a model is fielded wherever the program operates, and a use case reaching a fielded decision path in any of those environments owes the same inventory entry and the same tier.

**Affected Components:**

- **AI/ML System:** cited at the parent level, since an inventory of use cases reaches every hosting, training-state, retrieval, and interface form the estate holds. The surfaces named beside it are where a use case is realized rather than the register that records it.
- **First-Party/Custom Application Code:** cited at the sub-value level for the program's own application a use case is built into.
- **Self-Hosted Third-Party Application (COTS):** rests on AI/ML System/Use-Case Discovery and Inventory Intake Process alone, since that activity is the one that hunts for a model a vendor switched on inside a product the program bought for another reason, while the tiering and reassessment activities beside it act on use cases already submitted.
- **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category, because an AI use case on the control-system estate is a model fielded on embedded hardware rather than the controller as an asset class.

**Security Impact:** Moderate, because the inventory and its tiers direct where the Artificial Intelligence domain's controls are applied and at what depth without enforcing anything themselves, and the compensating position is that a use case arriving through the engineering path still meets that domain's AI Use Case Intake and Onboarding.

#### GV-4.1.1: AI/ML System/Use-Case Discovery and Inventory Intake Process

**Description:** Establish the inventory's intake path with the Artificial Intelligence domain's AI Use Case Intake and Onboarding submissions as its primary feed, and run periodic discovery across procurement records, cloud AI service usage, and the features vendors have enabled inside products the program already owns, so that AI/ML already in use but never submitted is found rather than assumed absent.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-5 (partial) mapping.

Discovery rather than intake is what earns it, because an intake path only ever sees the teams that used it. The two populations it structurally cannot see are the commercial AI service reachable with a corporate card and an API key, and the model a vendor switched on inside a product the program bought for another reason and never re-reviewed.

Both are found through procurement and egress records rather than through engineering channels, which makes this the one activity in the capability whose sources sit outside the security and engineering organizations.

The unit registered here is the use case rather than the artifact, so an entry persists across retraining and across model substitution. It is linked to the model versions Model Registration and Inventory Logging writes rather than duplicating them.

This activity is the sole basis for the outcome's Self-Hosted Third-Party Application (COTS) citation, since the vendor-enabled model inside an already-owned product is visible to discovery and to nothing else in the capability.

#### GV-4.1.2: Risk Tiering Methodology and Criteria Definition

**Description:** Define the criteria that place each use case in a risk tier, covering the mission consequence of an incorrect or manipulated output, the sensitivity and processing authority of the data involved, whether a person reviews the output before it is acted on, and who can reach the inference interface, and state what each tier buys in review depth, control rigor, and reassessment frequency.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) and PM-11 (partial) mappings. A tier that does not resolve to a stated consequence is a label rather than a criterion, which is why the required review depth and control rigor are written into the criteria themselves.

Tiering on model sophistication is the failure mode worth naming. A small regression model informing a targeting or safety decision outranks a large language model summarizing meeting notes, and a scheme that inverts those two will be overridden by the people it is meant to direct.

Autonomy and human oversight do more work than any other criterion, since the same model recommending an action and taking one are different risks with identical technical properties.

The criteria consume the answers the Artificial Intelligence domain's Self-Reported AI Risk and Data Profile Questionnaire collects and adjudicate them against evidence rather than accepting them. That is what makes the assigned tier a determination rather than a restatement of what the requesting team declared.

#### GV-4.1.3: Inventory Periodic Review and Reassessment

**Description:** Review the inventory on the program's cadence and reassess an entry's tier whenever its purpose, data sources, degree of autonomy, or user population changes, closing out entries for use cases the program no longer runs.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the update elements of the outcome's PM-5 (partial) and RA-3 (partial) mappings. Repurposing is the change most likely to move a tier without producing anything a release process would notice. A model already fielded for one decision and pointed at another has new data authority, a new consequence profile, and frequently a new user population, while its weights and its code are untouched. Therefore, the reassessment trigger is written against purpose and data rather than against deployment.

Closing out entries matters as much as opening them, because an inventory that only grows overstates the estate and dilutes the attention each entry receives. Retiring a use case is a governance act distinct from disposing of the artifacts behind it, which runs through the Artificial Intelligence domain's Model Decommissioning and Disposal.

Where the program's tolerance thresholds are revised by the Risk domain's Risk Appetite and Tolerance Definition, the review is re-run against the new thresholds rather than waiting for the annual cycle.

Where a reassessment raises a use case's tier, the use case is routed back through the sibling AI/ML Governance Review Board's Use-Case Review/Approval Workflow for a fresh board decision rather than carried forward under the approval it already holds.

### GV-4.2: Program-Level AI Threat Assessment

**Description:** An adversary rarely stays inside the boundary of one model, yet a program that only threat-models each system in isolation never asks what its AI estate looks like from the outside, as one architecture with one set of trust zones and external interfaces. Assess the program's AI estate as a whole against the taxonomy the Artificial Intelligence domain's own threat modeling has adopted, mapping system boundaries, data flows, trust zones, and external interfaces drawn from the SADD and ranking the resulting findings by likelihood and impact. Revise the assessment whenever a new data domain, deployment path, or external interface materially changes that architecture. Route the result to the ISSO and the AI/ML Governance Review Board for review, into the AO's evidence package, and to the outcomes that consume it, namely the risk tolerance bands it recalibrates and the per-model test scope it informs.

**NIST Control Mapping:**

- **RA-3 (partial):** claimed as a fourth slice of a base control the framework already divides by granularity. The Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation hold the system tier, a specific deployable unit assessed at a promotion gate. The sibling AI/ML Use Case Inventory holds the mission and business process tier, a use case assessed before a model has been selected or a system exists to score. NIST SP 800-39 names a third tier of the same risk model, the organization tier, which assesses the program's risk posture as a whole rather than any one system or process within it. Neither claimant reaches that tier, and this outcome opens it as an aggregate, architecture-wide view that no per-model or per-use-case assessment produces by construction, however many of either are performed. All four slices are tracked together before RA-3 is treated as satisfied for the AI population.
- **Declined:** the Authorization Management capability's Security Architecture and Design Document (SADD) holds PL-8 (full), and that mapping is not reopened here. The SADD allocates the program's tailored controls to the architecture it describes, while this outcome ranks adversarial threat categories against that same architecture, which is a different question asked of the same map rather than a second map. The Artificial Intelligence domain's AI Threat Modeling is likewise not reopened, and its SA-11(2), SA-15, and SA-15(2) claims remain that outcome's alone, as does the SA-11(5) claim of that domain's Red Teaming. Both are per-model exercises, gated at design review or performed against a fielded configuration. What this outcome adds is the aggregate, program-wide rollup of what they have already found. It also adds the exposure a single model's threat model has no vantage point to see, namely an attack category that scores low against every individual model and high once the same weakness is counted across the whole estate.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** the list matches the sibling AI/ML Use Case Inventory's, since the two outcomes assess the same AI population at different tiers rather than different populations.

**Affected Components:**

- **AI/ML System, First-Party/Custom Application Code, Edge/Embedded AI Device:** the sibling AI/ML Use Case Inventory's components less Self-Hosted Third-Party Application (COTS), which rests on that outcome's discovery activity rather than on anything performed here. What this outcome maps is the architecture the SADD describes, and a vendor-enabled feature enters that map only once the inventory has found it.

**Security Impact:** Moderate on the same reasoning the sibling AI/ML Use Case Inventory records, since this assessment directs where the domain's threat modeling, red teaming, and risk tolerance work concentrate without detecting, containing, or removing anything itself. A program without it still has every per-model and per-use-case assessment functioning, only without an aggregate picture behind them.

#### GV-4.2.1: AI Program Architecture and Trust Zone Mapping

**Description:** Draw the AI program's system boundaries, data flows, trust zones, and external interfaces from the SADD, document them as the assessment's architecture baseline, and update them whenever a new data domain, deployment path, or external interface constitutes a material change.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, drawing its content from the SADD rather than re-deriving it. The SADD's own architecture is authored at the whole-estate level, so this activity is an AI-scoped extract rather than a competing document. It stays current by inheriting the SADD's own revision trigger rather than being reviewed on a separately invented schedule.

The material-change triggers named in the Description are deliberately the same class of event the SADD's own periodic review responds to, applied at the AI-specific grain. As a result, an architecture change significant enough to revise the SADD revises this baseline in the same pass rather than on its own delayed cycle.

#### GV-4.2.2: MITRE ATLAS Program-Level Threat Ranking

**Description:** Assess the mapped architecture against the taxonomy the Artificial Intelligence domain's AI Threat Modeling has adopted, ordinarily MITRE ATLAS, ranking each applicable attack category by likelihood and impact at the program level and rolling the findings AI Threat Modeling and Red Teaming have already produced per model into that ranking rather than re-deriving them.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Moderate

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the outcome's RA-3 (partial) mapping, performing the organization-tier assessment the outcome's own guidance describes. A category ranked from the architecture's exposure alone, without the per-model findings AI Threat Modeling and Red Teaming have already produced, double-counts what those outcomes already measured. It also misses what only their aggregate reveals, such as a category that scores low at every individual model and high once the same weakness is counted across the whole estate.

Rank by likelihood and impact rather than by finding count, since the category with the most individual findings is not necessarily the one that would do the most damage if realized. A ranking that conflates the two produces a priority list nobody can defend under review.

#### GV-4.2.3: Assessment Review, Distribution, and Consumption

**Description:** Route the completed assessment through the ISSO and the AI/ML Governance Review Board for review, link it into the AO's evidence package, and deliver its ranked findings to Risk Appetite and Tolerance Definition as a threat-picture input to its tolerance bands and to AI Threat Modeling and Red Teaming as the priority weighting for per-model test scope.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent citation, distributing rather than producing the assessment's findings. Its consumption by the sibling capability's Risk Appetite and Tolerance Definition is the same threat-picture trigger that outcome's own periodic review already names as a revision cause. Thus, a revised ranking here reaches the tolerance bands without either outcome adding a new pathway.

Delivery to AI Threat Modeling and Red Teaming is a priority weighting rather than a scope substitute. Those outcomes still threat-model and test every model their own gates already require. What this activity adds is which attack categories deserve the deepest attention in a given cycle, drawn from a program-wide picture neither of those per-model exercises can see from inside one design review.

Linking into the AO's evidence package is what the Authorization Management capability's Authorization Package Compilation performs from its side. This activity supplies the artifact rather than performing the compilation itself.

### GV-4.3: Responsible AI Policy and Principles

**Description:** Principles a program never wrote down are the ones it will be accused of abandoning and unable to show it held. Author the responsible AI policy stating the program's commitments on fairness and unwanted bias, on transparency about when and how an AI system participates in a decision, on accountability for what a model produces, and on safety and human oversight. Express each commitment specifically enough that a reviewer can tell whether a given design meets it. Trace each commitment to the technical control that enforces it, publish the result through the program's existing policy machinery, and put it in front of the populations whose decisions it constrains.

**NIST Control Mapping:** None

- **Declined:** no SP 800-53 Rev 5 control takes responsible AI principles as its subject. Fairness across affected populations, disclosure that an automated system participated in a decision, and accountability for a model's output are not obligations the catalog expresses anywhere, which is why NIST issued the AI RMF as a separate framework rather than as a control family. The catalog's nearest neighbors were each considered and declined. PM-9 is not opened here even though it is unclaimed, because the risk management strategy is reserved by name for the Risk domain's Risk Assessment Methodology and Risk Appetite and Tolerance Definition. The sibling capability's Security Governance and Steering Committee and Policy Exception Management have both honored that reservation, and a statement of ethical commitments is not a determination of risk tolerance in any case. The policy-and-procedures controls are not reached either. The framework issues family-level policy through Security Governance Structure's Security Policy Framework, and Rev 5 has no AI family for that hierarchy to issue, so the responsible AI policy takes its place in the hierarchy as a program policy with no control family behind it. PT-1 is left to the Compliance domain's Privacy Program Charter and Policy Development, and PT-2, PT-3, and RA-8 to the Artificial Intelligence domain's Privacy Requirements Definition. This outcome's subject is deliberately not privacy, and it neither restates nor competes with those determinations. SA-8 is not reopened, since it is held by the Application domain's Security Requirements Definition and was declined for a single design property by both the Data domain's Post-Quantum Cryptography Readiness and the sibling capability's Zero Trust Maturity Assessment and Roadmap. Its enhancements each name a security engineering principle, and none of them is fairness, transparency, or human oversight. AT-2 and AT-3 are not claimed by the awareness activity, because the Security Awareness and Training Program holds both full. Instruction on this policy is delivered as curriculum content under its Role-Based Specialized Training rather than as a parallel training program, the same arrangement Hardware and Firmware Provenance Verification records for SR-11(1). Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap and Policy Exception Management both recorded when they did the same. Its contribution to the control mapping is indirect but real. The principle-to-control mapping activity converts an unmappable commitment into named Artificial Intelligence domain outcomes that do carry citations, and a principle that survives that activity with nothing behind it is a gap the program can see.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a principle that applies only to the enterprise-hosted model estate leaves the control-system autonomy stack and the isolated enclave's models governed by nothing. That is the same applicability failure the Policy Taxonomy and Scope/Applicability Definition activity exists to prevent for the policy set generally.

**Affected Components:**

- **AI/ML System:** cited at the parent level, since the commitments bind the whole model estate rather than any one hosting, training-state, or interface form within it.
- **First-Party/Custom Application Code:** narrower than its category and cited accordingly, since it is the program's own application that a commitment on disclosure or human oversight is designed into.
- **Edge/Embedded AI Device:** likewise narrower than the bare OT/ICS Device category, standing for the control-system autonomy stack, since a principle binds the model fielded on that equipment rather than the equipment itself.

**Security Impact:** Moderate, since the outcome closes no exposure of its own, and what it prevents is a board and a set of engineers deciding fairness, transparency, and oversight questions case by case with no written commitment to be measured against.

#### GV-4.3.1: Responsible AI Policy Development

**Description:** Author the responsible AI policy, stating the program's commitments on fairness and unwanted bias, on disclosing when and how an AI system participates in a decision, on who is accountable for a model's output, and on safety and human oversight, and write each commitment as something a reviewer can test a design against rather than as an aspiration.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A principle no design could fail is not a principle. The test to apply while drafting is whether a reviewer holding the document could reject a specific proposal with it. A fairness commitment in particular needs a named affected population and a stated measure, or it cannot be evaluated by anyone.

It is Level 2 as written and rises to Level 1 for any program bound by a departmental responsible AI directive, where the policy is an obligation the program already carries rather than an improvement on its posture.

Drafting draws mission owners, legal counsel, and the privacy function alongside the security organization, since most of these commitments constrain what the mission may do rather than how a system is built. A policy written by the security organization alone will be read as advisory by the people whose choices it is meant to bound.

The document takes its place in the tier structure Security Policy Framework defines and is approved, versioned, and reviewed through Policy Lifecycle Management rather than through a workflow of its own.

#### GV-4.3.2: Principle-to-Control Mapping

**Description:** Map each principle in the policy to the specific Artificial Intelligence domain outcomes that enforce it, so that transparency resolves to Model Card Generation, safety resolves to the robustness suites, Red Teaming, and the Rollback/Kill-Switch Mechanism, and a principle with nothing behind it surfaces as a gap rather than standing as a claim.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no control claim of its own and is the reason the outcome carries none either. The enforcement is held entirely by the outcomes it names, each of which brings its own mapping.

The direction of travel is what makes it useful. Running principle to outcome exposes a commitment nothing implements, while running outcome to principle only confirms that the controls the program already built can be described in the policy's vocabulary.

Fairness is the principle most often left mapped to nothing. The Artificial Intelligence domain's validation suites test robustness, jailbreak resistance, poisoning, and privacy leakage rather than disparate performance across populations. A program in that position should record the gap in the sense the Control Mapping Methodology's gap identification step describes, rather than mapping the principle to the nearest available test and calling it covered.

Its cadence is event-driven because the mapping is re-run when the policy is revised or an Artificial Intelligence domain outcome is added or retired, not on a calendar.

#### GV-4.3.3: Policy Publication and Awareness

**Description:** Publish the approved responsible AI policy through the program's existing policy repository, and have its content reach the model developers, data scientists, and mission owners it binds as part of their role-based curriculum rather than as a one-time briefing.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** This activity carries no independent claim. Publication runs through Policy Lifecycle Management's Policy Publication and Version Control, and instruction runs through Security Awareness and Training Program's Role-Based Specialized Training, both of which hold the corresponding mappings.

The audience worth naming explicitly is the mission owner who proposes a use case, not only the engineers who build one. The decisions this policy actually constrains, such as whether to automate a judgment at all and whether a person will review the result, are taken before any engineering starts.

A policy circulated only inside the security organization reaches the population least able to violate it. In an isolated enclave, it needs the locally hosted delivery path Baseline Security Awareness Training already establishes rather than a link to an enterprise platform the enclave cannot reach.

### GV-4.4: AI/ML Governance Review Board

**Description:** An assigned risk tier is an observation until someone is empowered to act on it, and a use case that reaches engineering on an informal nod leaves no record of what the program agreed to. Charter the board that adjudicates AI/ML use cases, with membership drawn from the mission, security, legal, privacy, and data science functions, a stated decision authority, and a committed turnaround fast enough that teams submit rather than route around it. Decide each use case against the responsible AI policy and its assigned tier by approving it, approving it with named conditions, or rejecting it. Track every decision and condition through to verified closure, so that nothing proceeds into the Artificial Intelligence domain's lifecycle on an unrecorded understanding.

**NIST Control Mapping:**

- **PM-11 (partial):** claimed for the control's third element, reviewing and revising the mission and business processes until an achievable set of protection needs is obtained. That is exactly what a board does when it returns a use case with conditions. Inserting a human review step before an output may be acted on, withdrawing a data source, or capping the autonomy of what the model drives are all revisions to an AI/ML-enabled mission process, made because its protection needs were otherwise unachievable. The claim is disjoint by element from the risk tiering in the sibling AI/ML Use Case Inventory, which holds PM-11b. Both are partial and tracked together, and PM-11 has no enhancements in SP 800-53 Rev 5.
- **PM-6 (partial):** claimed for the reporting activity by prior reservation. The Governance domain's Security Governance and Steering Committee, the Risk domain's Risk Register and Tracking, and the Compliance domain's Compliance Evidence Collection and Retention each claimed their own slice. Each also named this outcome's AI/ML Governance Posture Report as the AI/ML-estate feeder view whose slice settles here. The four claims are disjoint by population and tracked together, and PM-6 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CA-6 was examined at length and is deliberately not claimed, and the conclusion is reached independently rather than carried over from the two engineering gates that reached it first. Those two, the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation, declined the control because a per-build or per-model promotion operates inside an authorization the AO has already granted, and treating it as the authorization act would misstate who authorized what. This board sits at the opposite end of the same lifecycle, deciding before any system, model, or boundary exists, and that timing difference does not change the answer. There is nothing yet to authorize, and the control's elements go unperformed either way, since no authorizing official is assigned, no system is authorized to operate, no inheritance of common controls is accepted, and no authorization is updated at a defined frequency. What the board issues is permission to begin engineering work under the authorization the program already holds. The system eventually built from an approved use case still reaches the AO through the Authorization Management capability's Authorization to Operate (ATO) Process, where CA-6 is reserved by name. The Artificial Intelligence domain's Governance Risk-Tier Routing and Review Board Submission recorded the same conclusion from the submitting side, and PM-10 is likewise left to that capability, since the organization's authorization process is its subject rather than this board's. PM-29 is not claimed, because the risk executive function is held partial by the sibling capability's Security Governance and Steering Committee. A program has one such function rather than one per subject area, and this board is a subordinate body whose unresolved decisions escalate to that committee and whose thresholds align to the Risk domain's Tolerance-to-Acceptance-Authority Tier Alignment rather than establishing a competing ladder.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the board adjudicates whatever the program proposes. The submissions that most need it, such as an autonomy or sensor model destined for a control system or a model to be fielded inside an isolated enclave where independent review is scarcest, come from exactly the environments a narrower list would drop.

**Affected Components:**

- **AI/ML System:** cited at the parent level for the same reason, since the board takes whatever the program proposes rather than a bounded slice of the model estate.
- **First-Party/Custom Application Code:** the application a conditioned approval's human-review step or autonomy cap is actually built into.
- **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category for the control-system submission above, since the board decides whether a model may be fielded on that equipment rather than governing the equipment itself.

**Security Impact:** Moderate, because the board changes which use cases exist and on what terms rather than closing a technical exposure, and a program without one still has the Artificial Intelligence domain's intake and certification gates, which constrain how a use case is built without ever asking whether it should be.

#### GV-4.4.1: Review Board Charter and Membership Definition

**Description:** Charter the board, stating its purpose, its standing membership by position across the mission, security, legal, privacy, and data science functions, its quorum, which decisions it makes itself and which it recommends to the AO or the steering committee, and the turnaround it commits to at each risk tier.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** One-Time

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Membership is stated by position on the same reasoning Role Assignment and RACI/Responsibility-Matrix Documentation records. The clause that decides whether the board works is the committed turnaround. The Artificial Intelligence domain's Governance Risk-Tier Routing and Review Board Submission holds every use case out of data engineering until an answer is recorded, and a board that answers in weeks is one teams route around by prototyping first and submitting afterward.

Naming what the board cannot decide costs a paragraph and prevents decisions that later have to be unwound, which is the point Committee Charter and Membership Definition makes for the steering committee.

It is Level 2 rather than Level 1 because a program too small to sustain a separate standing body discharges the function as a named recurring agenda item of the Security Governance and Steering Committee. That committee draws the mission, legal, and data science participants in for it. What is mandatory is the tier-gated decision below, not the existence of a second forum to take it in.

#### GV-4.4.2: Use-Case Review/Approval Workflow

**Description:** Define the review path each risk tier follows, from a recorded desk review by the ISSE for the lowest tier through full board adjudication for the highest, and record an approval, an approval with named conditions, or a rejection for every use case before any data engineering or training work is authorized to begin.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-11 (partial) mapping, since the conditioned approval is where a mission process is revised until its protection needs are achievable.

Tiering the review depth is what keeps the board from becoming the bottleneck the Artificial Intelligence domain's submission activity warns about. Routing every use case through a full quorum guarantees that low-consequence work queues behind high-consequence work and teaches teams to avoid the queue.

Approval with conditions is the decision that does the most work and the one most often lost. A condition recorded in meeting minutes and nowhere else is not a condition. Therefore, each one is written into the intake record that the Artificial Intelligence domain's Routing and Handoff to Scoping, Requirements, and Design opens downstream work from, with a named owner attached.

A rejection needs a stated basis and a route back, because a board that only ever says no to a proposal it could have conditioned will stop receiving proposals.

#### GV-4.4.3: Review Board Decision Tracking and Escalation

**Description:** Record every board decision against its use case with the assigned tier, the conditions imposed, and their owners, verify each condition has been met before the use case reaches certification, and escalate a decision the board cannot reach or a condition a team will not accept to the Security Governance and Steering Committee.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries no independent claim beyond the outcome's, and condition verification is what decides whether the board's decisions mean anything at all.

The natural verification point is the Artificial Intelligence domain's Certification to Field capability, where the model card, the validation report, and the acceptance log are already being reviewed before a version is fielded. As a result, a condition attached at approval is checked by a gate that exists rather than by a follow-up nobody owns.

Escalation follows the pattern Governance Decision/Action Item Tracking sets for the steering committee. A residual the board is asked to carry rather than resolve goes to the Risk domain's Risk Acceptance Process under its authority tiers instead of being accepted at the board's own table. That is the same boundary Policy Exception Management draws between granting a deviation and accepting the risk it leaves.

A decision that was made but never recorded is indistinguishable at assessment time from one that was never made. For this board, the record is also the only evidence that a use case was reviewed before the work began rather than after.

#### GV-4.4.4: AI/ML Governance Posture Report

**Description:** Maintain the AI/ML estate's governance state as a single record in the program's security repository, drawing rather than recomputing the use-case count by risk tier from the sibling AI/ML Use Case Inventory, the board's decision backlog and condition-closure status from Review Board Decision Tracking and Escalation, outstanding findings and the organizational risk tier from AI/ML Vendor/Model Risk Assessment, open items from AI/ML Regulatory Mapping, and the per-model inventory, with each fielded model's registry identifier, vendor, approved deployment environments, accountable owner, mission criticality, and classification, from the Artificial Intelligence domain's Model Registration and Inventory Logging, and export it on a committed cadence as a report the AO can read without standing access to any of the underlying registers.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PM-6 (partial) mapping. It is the activity that the reservations recorded by the Governance domain's Security Governance and Steering Committee, the Risk domain's Risk Register and Tracking, and the Compliance domain's Compliance Evidence Collection and Retention were written for. The slice taken here is the AI/ML governance population's own measures of performance. It is disjoint from the leadership aggregation above it and from the Risk and Compliance domains' slices, and it is tracked with all three.

It is a maintained markdown record in the program's security repository rather than a live system, the same authoring pattern the SABER framework's own source documents use. It is exported to PDF on the committed cadence for delivery to the AO. Cross-Cutting Discipline is None rather than Visualize because what is delivered is a periodic reported determination rather than a queried view, the same distinction the sibling Periodic Authorization Status Reporting draws.

It is Level 2 rather than Level 1 because the program's per-domain gates already carry whatever Level 1 obligation applies. Those gates are the Use Case Inventory's tiering, the board's own decisions, and the Regulatory Mapping's traceability. This report aggregates and externally communicates state those gates already establish rather than closing a gap none of them otherwise leaves open.

Feed the compiled state into the sibling Security Governance and Steering Committee's Security Program Metrics/Posture Dashboard for Leadership Reporting as the AI/ML slice of that view rather than opening a second reporting line to leadership.

The per-model inventory drawn from Model Registration and Inventory Logging carries the fields a governance reader needs to identify and assess a model. These are its registry identifier, vendor, approved deployment environments, owner, criticality, and classification. It deliberately excludes the fields only an engineering or incident-response reader needs, such as the artifact digest, training run and dataset versions, and serving configuration. Those stay in that activity's own technical record rather than being restated in a governance report, and an AO who needs them reads the registry directly rather than through this summary. The organizational risk tier alongside each model's row is read from the sibling AI/ML Vendor/Model Risk Assessment rather than recomputed here, the same source that outcome's own findings draw from.

### GV-4.5: AI/ML Regulatory Mapping (NIST AI RMF, DoD RAI)

**Description:** The obligations an AI system carries arrive through instruments no security control catalog contains, and a program that has mapped only its tailored 800-53 baseline has not answered any of them. Identify which AI-specific frameworks, directives, and departmental policies actually bind the program, decompose each into discrete requirements, and map every requirement to the outcomes and controls that satisfy it, recording what is left over as an owned gap rather than as an assumption. This is the framework's own gap identification step from the Control Mapping Methodology run in the opposite direction, starting from an external requirement and asking which outcome covers it. Keep the resulting traceability current in both directions and re-run the analysis when an instrument is revised or a new one reaches the program, since this is the fastest-moving obligation set the program carries.

**NIST Control Mapping:** None

- **Declined:** no SP 800-53 Rev 5 control has conformance to a framework outside the catalog as its subject. The catalog treats itself as the control set and reaches external obligation only through the clause each policy-and-procedures control carries, which requires policy to be consistent with applicable laws, executive orders, directives, regulations, policies, standards, and guidelines. Security Governance Structure's Security Policy Framework holds that clause at the policy tier for the families it enumerates, and the nearest neighbors were each considered and declined. PM-1 is not reopened, since its clauses are already split three ways across that outcome, Security Roles and Responsibilities, and Policy Lifecycle Management. CA-2 covers assessing implemented controls against the tailored baseline and belongs to the Compliance domain's Control Assessment Scheduling and Annual Security Review. A framework crosswalk is not an assessment result, which is the distinction Zero Trust Maturity Assessment and Roadmap drew when it declined the same control for a maturity rating. SI-5 is not stretched to cover the monitoring activity, because its subject is security alerts, advisories, and directives concerning vulnerabilities, held by the Device and Infrastructure domain's Vulnerability and Patch Management and the Operate pillar's Correlated Threat Detection and Analytics. A revision to an AI policy framework is not a security advisory in that sense. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap and Policy Exception Management recorded. Its relationship to the Compliance domain's Regulatory Compliance Mapping is disjoint by population rather than by method. That outcome holds the program's general obligation set, with CNSSI 1253, DFARS, CMMC, and sector-specific instruments among them, while this one holds the AI-specific instruments only, maintained here because the people able to judge whether a requirement is met are the ones running the model estate. The two should produce one combined requirement register rather than two competing ones, and whatever control position that outcome settles on applies to its own population and does not extend to this one.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because an obligation attaches to what a model does rather than to where it runs. A control-system autonomy model and an isolated enclave's model are both in scope of instruments written without either environment in mind.

**Affected Components:**

- **AI/ML System:** cited at the parent level for the same reason, since an AI framework requirement binds the model estate as a whole rather than any one hosting or training-state form within it.
- **First-Party/Custom Application Code:** cited rather than the bare Application/API category, since it is the program's own application that a disclosure or human-oversight requirement lands in.
- **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category for the control-system autonomy model named above, since neither parent category is something an AI framework requirement reaches except through the model it carries.

**Security Impact:** Low, and the divergence from Zero Trust Maturity Assessment and Roadmap's Moderate is deliberate, because that outcome measures the program against an architecture whose closure work is genuinely absent from the estate. The substantive obligations this crosswalk identifies are instead implemented by outcomes elsewhere that carry their own ratings, including the sibling policy and board outcomes and the Artificial Intelligence domain's card, red team, and robustness work, so what is added here is the ability to answer an external question rather than a change in posture. A program that finds the crosswalk producing large uncovered areas should treat that as a signal to revisit this rating rather than as a property of the outcome.

#### GV-4.5.1: Regulatory/Framework Requirement Mapping and Gap Analysis

**Description:** Determine which AI-specific frameworks, directives, and departmental policies bind the program and on what basis, decompose each into discrete testable requirements, and map every requirement to the outcomes that satisfy it, recording each unmatched requirement as a gap with a named owner.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Establishing which instruments actually bind the program is the step most often skipped and the one that sizes everything after it. A framework the program has voluntarily aligned with and a directive it is obligated by call for very different responses to the same unmet requirement. Recording the basis alongside the instrument is what lets a later reader tell them apart.

Decompose to the requirement rather than to the function or the principle. A mapping drawn at the level of a framework's top-level function is unfalsifiable and will be read as coverage by everyone who did not draw it.

The gaps that recur are governance-side rather than technical. Specifically, documented human oversight, evaluation of disparate performance across populations, and disclosure to the people an automated decision affects are the three an 800-53-derived baseline will never produce. Each belongs back in the outcome that would close it rather than being carried as a compliance item nobody can build.

These three are recorded as owned gaps rather than routed to a new technical or testing outcome, and the distinction is deliberate. SP 800-53 has no control whose subject is algorithmic fairness, explainability, or automated-decision disclosure. Mapping one to this framework's control-mapping methodology would be the same false precision this outcome's own guidance above declines for other subjects. The sibling Responsible AI Policy and Principles is where the program's commitment on each is stated, at the same uncontrolled policy tier and for the same reason. However, a commitment is not the practice that verifies it. No outcome anywhere in the framework tests for disparate performance across populations, implements explainability tooling, or builds the mechanism that discloses an automated decision to the person it affects. That is the gap this activity keeps open rather than one Responsible AI Policy and Principles already closes. The practical lever a program has today is the AI/ML Governance Review Board's conditioned-approval mechanism, which can require a bias evaluation or a disclosure statement as a named condition before a use case is fielded. It is the same mechanism Responsible AI Policy and Principles points to when it traces each commitment to the technical control that enforces it. A program with nothing behind that condition carries these three as permanently open gap items on this outcome's register rather than as a silent absence.

Requirement rows produced here join the combined register the Compliance domain's Regulatory Compliance Mapping maintains rather than a second one kept by this capability.

#### GV-4.5.2: Control-to-Requirement Traceability Maintenance

**Description:** Maintain the traceability record in both directions, so that a change to an outcome identifies the AI framework requirements it affects and a revised requirement identifies the outcomes that must change with it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Bidirectionality is the entire value of the record. A one-way crosswalk answers an auditor's question once and then silently decays as the outcomes underneath it are revised, which is the failure mode Policy-to-Control Mapping records for the policy set.

The record lives with the program's existing traceability tooling rather than in a document maintained by this capability. Where the program authors its System Security Plan in OSCAL through Authorization Management's SSP Machine-Readable Authoring/Maintenance, the AI framework requirements are carried as an additional requirement set against the same control identifiers rather than as a parallel artifact.

Reconciliation against the Security Controls Traceability Matrix (SCTM) is what keeps the two from diverging, and the direction of authority is worth fixing in advance. The SCTM governs on what a control's implementation is, and this record governs only on which external requirement that implementation also answers.

#### GV-4.5.3: AI Regulatory Landscape Monitoring and Update Process

**Description:** Assign a named position responsibility for watching the AI policy and regulatory landscape, and re-run the mapping and gap analysis whenever an instrument the program is bound by is revised, a new one reaches it, or a use case changes in a way that brings it into scope of requirements that did not previously apply.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Immediate (less than one sprint)

**Supplemental Guidance:** The cadence is quarterly rather than annual because AI policy is currently being written faster than the control catalogs that would otherwise absorb it. An annual watch on this population will routinely be a year behind.

An identically named activity sits under the Compliance domain's Regulatory Compliance Mapping for the general obligation set. Run the two as one watch with two subject lists rather than as independent functions, since the person who notices a new AI directive is usually the person who notices a new acquisition rule.

The trigger that matters most is internal rather than external. A use case that becomes autonomous, reaches a public-facing audience, or begins informing a consequential decision moves into scope of requirements that did not apply to it before. This activity takes that signal from the sibling AI/ML Use Case Inventory's reassessment rather than from watching for new publications.

### GV-4.6: AI/ML Vendor/Model Risk Assessment

**Description:** Four assessments already examine the program's AI/ML suppliers, and none of them decides what the program will do about what they returned. Take the findings the Artificial Intelligence domain's Model Selection and Justification, Label Integrity Verification, and Third-Party/Foundation Model API Dependency Governance produce, together with the baseline the sibling Vendor Security Risk Assessment runs on the same vendors. Place each AI/ML supplier and adopted model in an organizational risk tier measured against the program's tolerance. Decide for every open finding whether the program will require a supplier fix, build a compensating control, carry the residual, or stop using the supplier or model, and track that decision through to a recorded disposition.

**NIST Control Mapping:**

- **RA-7 (partial):** claimed for responding to the technical assessments' findings in accordance with the program's risk tolerance, a slice disjoint by finding population from the six the framework already holds. Those six are remediation prioritization in Vulnerability and Patch Management, compensating-control disposition in Unpatchable/Legacy Asset Compensating Controls, and design-risk disposition in Architecture Risk Tracking. They also include the release-level and model-version-level gate responses in the Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation, and the per-model-version acceptance record in Risk Acceptance and Approval Log. None of the six reaches a supplier or acquired-model finding, and all are partial and tracked together. RA-7 has no enhancements in SP 800-53 Rev 5, so the base citation is the most specific one available.
- **CM-8 (partial):** claimed as a further disjoint slice of the component-inventory obligation, covering the vendor-hosted and supplier-delivered model population that the Artificial Intelligence domain's Model Registration and Inventory Logging does not reach, since that outcome's own Affected Components scopes it to Self-Hosted Model alone. A model the program acquires rather than trains is still a component CM-8 obliges the program to inventory, and this is where that population is registered.
- **Declined:** SR-6 is deliberately not claimed as a fifth slice. The control obliges the program to assess and review supplier risk, and the four slices already tracked jointly perform all the assessing there is to perform. Those four are the Artificial Intelligence domain's Model Selection and Justification, Label Integrity Verification, and Third-Party/Foundation Model API Dependency Governance together with the sibling Vendor Security Risk Assessment's general baseline. What this outcome adds is the disposition of what they found, which is a different verb, and a program that reads this outcome as a fifth questionnaire has built a duplicate of the four. PM-30(1) is not claimed a third time, since its prioritization element is held by Vendor Risk Tiering and Periodic Reassessment and its identification element by Critical Component/Vendor Dependency Mapping. The tier assigned here is an AI/ML overlay folded onto the supplier tier that outcome already assigned rather than a competing rating, because a vendor should carry one tier and what is added are the exposures a general questionnaire does not ask about. CA-5 and PM-4 are not claimed by the tracking activity, since both are the plan of action and milestones and reserved by name for the Risk domain's Plan of Action and Milestones (POA&M). The sibling capability's Vendor Assessment Findings Remediation Tracking and Supply Chain Risk Finding Remediation Tracking honored the same reservation. A finding the program cannot close through the supplier becomes an accepted risk through the Risk domain's Risk Acceptance Process or an item on that POA&M rather than a third register maintained here. The acceptance authority tiers are likewise the Risk domain's, and this outcome routes a decision into them and records the routing rather than operating a parallel ladder, which is the arrangement Policy Exception Management established for deviations.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** the program's mainstream hosting footprint, where a vendor-hosted model endpoint and a supplier-delivered model the program runs itself are both routine and both raise findings that need a disposition.
- **Cyber-Physical System (OT/ICS):** included because an autonomy or sensor model is as likely to be vendor-supplied as an enterprise one and is frequently supplied by the same vendor that built the equipment it runs on, which concentrates the exposure rather than dividing it.
- **Air-Gapped/Isolated:** included, and this is where the outcome's footprint differs from the Artificial Intelligence domain's Third-Party/Foundation Model API Dependency Governance, which excludes it for want of a route to a hosted endpoint. A disconnected enclave still runs models it acquired from a supplier and had delivered on media, and the supplier risk travels with the weights whether or not a network path does.

**Affected Components:**

- **Third-Party API Model, Self-Hosted Model, Foundation Model:** the three acquired-model populations a supplier finding actually attaches to, whether the program calls the model at a vendor's endpoint, runs a supplier-delivered model on its own infrastructure, or builds on a producer's foundation weights.
- **Third-Party Runtime Service Dependency:** cited rather than the bare Application/API category, because the application-layer surface a supplier finding reaches is the vendor-hosted model endpoint a fielded application calls at request time rather than the program's own code.
- **Edge/Embedded AI Device:** cited rather than the bare OT/ICS Device category, because the vendor-supplied autonomy or sensor model above is a model fielded on equipment rather than the equipment as an asset class.

**Security Impact:** Moderate, because the decisions made here direct and bound a supplier relationship without verifying anything themselves. The verification is held by the four assessments upstream and by the Artificial Intelligence domain's Model Provenance and Integrity Verification, while the residual the program elects to carry is recorded and expired in the Risk domain rather than here.

#### GV-4.6.1: Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow

**Description:** Place each AI/ML supplier and adopted model in an organizational risk tier that folds the AI-specific exposures onto the supplier tier the general vendor process already assigned, and route any residual the program elects to carry into the Risk domain's Risk Acceptance Process for an authority-tiered decision rather than granting it here.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the risk-tolerance element of the outcome's RA-7 (partial) mapping.

The exposures that distinguish an AI/ML supplier from any other are the ones a general security questionnaire has no question for. They include what the producer will not attest to about its training corpus, and how often the model behind a stable API endpoint changes without notice or version. They also include whether the program may continue using a model whose license or availability the supplier later restricts, and what the fallback is if it cannot. A tier that reduces to the vendor's general security posture has added nothing, since that tier already exists.

It is Level 2 as written and rises to Level 1 wherever the program's tailored baseline includes SR-6 and the program fields an externally sourced model or a vendor-hosted model API. In that case, the assessments it disposes of are themselves mandatory, and a tier is what makes their output actionable.

The acceptance decision is routed rather than taken here on the outcome's reasoning, and the routing record is what lets an assessor follow a finding from the assessment that raised it to the authority that carried it.

#### GV-4.6.2: Governance-Level Risk Assessment Findings Escalation and Remediation Tracking

**Description:** Record each AI/ML supplier or model finding escalated from the technical assessments with its severity, its decided treatment, its owner, and its target date, and drive it to a closed disposition of a supplier fix, a compensating control, an accepted residual, or a decision to stop using the supplier or model.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the response element of the outcome's RA-7 (partial) mapping and claims neither CA-5 nor PM-4, on the reservation the outcome records and on the terms the sibling capability's two remediation trackers already set.

It is Level 1 where the tiering above it is Level 2 because an assessment finding with no recorded disposition is an unanswered control obligation rather than an unrefined one. It is also the condition an assessor reading the four upstream assessments will look for.

The available termini are narrower here than for a conventional supplier finding and are worth stating before the first one arrives. A model producer will not retroactively fix a training-corpus disclosure gap, and no compensating control removes the exposure of a foundation model whose weights the program cannot inspect. Thus, the honest dispositions for that population are acceptance, substitution for the runner-up the Artificial Intelligence domain's Model Selection and Justification record already names, or withdrawal of the use case through the sibling AI/ML Governance Review Board.

#### GV-4.6.3: Third-Party Model Registration in Authoritative Inventory

**Description:** Register each vendor-hosted or supplier-delivered model the program adopts in the program's authoritative inventory once its organizational risk tier is recorded, capturing the vendor, the model name and version, the endpoint the program reaches it through, its accountable owner, mission criticality, and classification, and linking to its organizational risk tier and its data governance terms rather than restating them.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries a further disjoint slice of a CM-8 (partial) mapping new to this outcome, namely the vendor-hosted and supplier-delivered model population. The Artificial Intelligence domain's Model Registration and Inventory Logging does not reach it, since that outcome's own Affected Components scope it to Self-Hosted Model alone. A model the program calls at a vendor's endpoint or receives delivered on media is still a model the program cannot name, locate, or attribute to an owner without this record. Model Registration and Inventory Logging closes the same gap for the self-hosted population. This is the AI-specific counterpart to the sibling Vendor Security Risk Assessment's own Third-Party Application Registration in Authoritative Inventory, split by population the same way the rest of this outcome splits from that one.

Registration happens once, at the point the organizational risk tier is recorded, rather than as a second onboarding step a team can independently skip. The sibling Vendor AI/ML Risk Tiering and Organizational Risk Acceptance Workflow activity assigns that tier.

The record links to the risk tier that sibling activity assigns and the data governance terms the Artificial Intelligence domain's Third-Party Model API Data Governance activity fixes, rather than restating them. As a result, a change to either is read from its own source rather than reconciled against a duplicate copy here.

A finding that recurs across several model suppliers is a clause problem rather than a supplier problem, and it belongs back in the sibling capability's Standard Security Clause Library. That is the point Vendor Assessment Findings Remediation Tracking records for the general population.

## GV-5: Authorization Management

Everything an AO ever sees of this program arrives through this capability. It carries a tailored requirement set through design, implementation, categorization, and evidence into an adjudicated decision, and it then keeps that decision current rather than letting it decay into a date on a letter. Two of its artifacts describe where the framework itself sits. The Security Architecture and Design Document (SADD) is the design step RMF leaves unnamed between Select and Implement, while the Security Implementation Plan is what Step 3 becomes once tools, products, and sequencing are settled. Nothing technical is enforced here, and that is the point. From where the AO decides, an outcome built elsewhere in the framework but recorded in none of these artifacts is an outcome the program cannot show it built. The authorization package flow diagram below traces that package from the CCSD's information types and the security categorization, through SCA review and AO approval of the tailored baseline, to the ATO decision and the ongoing authorization loop that follows it.

```mermaid
%%| label: fig-authorization-flow
%%| caption: Figure 11-1: Authorization Package Flow
flowchart TB
    subgraph LEGEND["Legend"]
        direction TB
        LA(" ") -->|"authorization package flow"| LB(" ")
        LC(" ") -.->|"supplementary input or feedback loop"| LD(" ")
    end

    CCSD["Categorization and Control<br/>Selection Document (CCSD)<br/>information types, GV-5.4"] --> CAT["Security Categorization<br/>GV-5.5"]
    CAT --> TAILOR["Control Selection and<br/>Tailoring Draft<br/>GV-5.4.4"]
    TAILOR --> REVIEW(["SCA review"])
    REVIEW --> APPROVE(["AO approval of<br/>the tailored baseline"])
    APPROVE --> SADD["Security Architecture and<br/>Design Document (SADD)<br/>GV-5.1"]
    SADD --> SIP["Security Implementation Plan<br/>GV-5.2"]
    SIP --> SSP["System Security Plan (SSP)<br/>GV-5.3"]

    SCTM["Security Controls Traceability<br/>Matrix (SCTM)<br/>GV-5.9"] --> PKG
    SSP --> PKG["Authorization Package<br/>Compilation<br/>GV-5.8"]
    ISA["System Interconnection<br/>Agreements (ISA/MOU/MOA)<br/>GV-5.6"] -.-> PKG

    PKG --> ATO["Authorization to Operate<br/>(ATO) Process<br/>GV-5.7"]

    ATO --> ONGOING["Ongoing Authorization<br/>GV-5.10"]
    ONGOING -.-> CAT
    SIA["Security Impact Analysis<br/>(SIA)<br/>GV-5.11"] -.-> ONGOING
```

### GV-5.1: Security Architecture and Design Document (SADD)

**Description:** RMF moves from Step 2, which selects and tailors the controls, to Step 3, which implements them, and names nothing in between. The SADD is that missing Step 2.5. Apply the SABER against the AO-scoped requirement set to produce it, grouping the tailored controls into coherent subsystems, settling what the architecture looks like across the program's cloud, on-premises, and cyber-physical environments, and building in the automation and posture-visualization disciplines no single control family owns. Approve it, and revise it whenever the requirement set is retailored or the estate stops matching what it describes, because every other artifact in this capability is derived from it.

**NIST Control Mapping:**

- **PL-8 (full):** claimed full on the clause-by-clause reading the Third-Party and Supply Chain Governance capability's Supply Chain Risk Management Plan (SCRM) applied to SR-2, with the elements mapping onto the three activities without residue. SADD Development and Authoring covers developing an architecture that describes the approach to protecting confidentiality, integrity, and availability, describes how it integrates into and supports the enterprise architecture, and states its assumptions about and dependencies on external systems and services. SADD Periodic Review and Revision covers reviewing and updating it at a defined frequency to reflect enterprise architecture change. Reflecting planned architecture changes in the program's security plans and procurements is what that same revision hands to the sibling Security Implementation Plan and System Security Plan (SSP).
- **PL-8(1) (full):** claimed alongside the base rather than left to a tailoring decision. Allocating controls to architectural layers and ensuring the allocated controls operate in a coordinated and mutually reinforcing manner is not an incidental property of the SADD but the reason the introduction gives for the design step existing at all. A tailored control set implemented component by component, each control in isolation, is exactly the result the enhancement forbids.
- **PM-7 (partial):** claimed partial on the reasoning the SCRM recorded for PM-30. The control's subject is an organization-wide enterprise architecture developed with consideration for security, privacy, and the resulting risk, which sits above any one program. Where such an architecture exists, the SADD conforms to it rather than replacing it, and PL-8's enterprise-integration clause is what ties the two together. The sibling capability's Zero Trust Maturity Assessment and Roadmap reserved this claim here by name when it declined both PL-8 and PM-7, and the reservation is honored in the direction it was written.
- **Declined:** PL-8(2) is not claimed, because its subject is the sourcing of allocated controls from different suppliers, which is a supply chain determination held by that capability's Critical Component/Vendor Dependency Mapping rather than an architectural one. PM-7(1) is not claimed, since its subject is the offloading of non-essential functions to other systems or providers. SA-17 is not reopened, because the Application domain's Security Requirements Definition holds it partial for the allocation of controls to application components, and SA-8 is held by that same outcome. The SADD sits above both, allocating across the whole estate rather than inside one application. PL-2 belongs to the sibling SSP and is not touched here, since an architecture states what the program will build and the SSP records what it built.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the SADD spans the whole authorization boundary by construction. A SADD that describes only the enterprise IT estate leaves the control-system enclave and the isolated enclave designed by nobody.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason the deployment field lists every environment, since the design allocates controls across the whole boundary rather than a subset of it. A SADD written against the enterprise IT estate alone leaves the model estate designed by nobody.

**Security Impact:** High, because the Security Implementation Plan and the SSP both derive from it, and without it controls are implemented reactively, component by component, with no one having reasoned about how they interact.

#### GV-5.1.1: SADD Development and Authoring

**Description:** Apply the SABER's pillars, domains, capabilities, and outcomes against the program's AO-scoped requirement set to produce the SADD, recording for each tailored control the outcome or outcomes that satisfy it, the environments it applies in, and the dependencies on external systems and services the design assumes.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the development clause of the outcome's PL-8 (full) mapping together with the whole of its PL-8(1) (full) claim. The allocation of controls to architectural layers is what the framework's hierarchy performs when it is applied.

Effort is High rather than Moderate because the work is interpretive rather than clerical. A control that three domains partly satisfy has to be resolved into a named owner and named contributors before any of them can be assigned, and that resolution is the product.

A tailored control the PMO ISSE cannot place under any outcome is a framework gap in the sense the Control Mapping Methodology's gap identification step describes. It is recorded as one here rather than deferred to the SSP, where it would first surface as an unimplemented control with no explanation attached.

#### GV-5.1.2: SADD Review and Approval

**Description:** Put the drafted SADD in front of the performer engineering leads and the ISSM for review, secure approval from the authority the program's policy hierarchy designates, and issue the approved document to the engineers who will build against it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Approval fixes the frequency the sibling revision activity runs on rather than leaving that frequency to be chosen there, which is the arrangement every plan-type deliverable in the framework uses.

Review by the performer engineering leads is not a courtesy. A design approved without them produces outcomes nobody costed, and the first place that surfaces is the sequencing work the sibling Security Implementation Plan does next.

Where the program routes architectural decisions through the sibling capability's Security Governance and Steering Committee, approval is taken there under its existing decision authority rather than through a workflow invented for this document.

#### GV-5.1.3: SADD Periodic Review and Revision

**Description:** Re-examine the SADD on the cadence its approval fixed, revising it when the AO retailors the requirement set, an overlay is applied, the categorization changes, or the architecture in the field diverges from the one the document describes.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-update and change-propagation clauses of the outcome's PL-8 (full) mapping and supersedes the One-Time issuance the authoring activity produces.

The trigger that fires most often is upstream rather than internal, namely a retailoring or overlay decision taken by the AO that invalidates design content without anything inside the program having changed. That is why the review is written against the requirement set and not against the build.

The change-propagation clause is discharged by pushing each accepted revision into the sibling Security Implementation Plan's sequencing and into the SSP's control-implementation statements. As a result, a design change that reaches neither is caught during the review rather than found during an assessment.

A change arriving through the Device and Infrastructure domain's Asset Lifecycle Change Control that alters the architecture, rather than a configuration inside it, is routed here rather than absorbed as a configuration change.

### GV-5.2: Security Implementation Plan

**Description:** Where the SADD defines what must be built, RMF's Step 3 decides what to build it with and in what order, and in the SABER's terms that step is the Security Implementation Plan. Work the SADD through with the performer engineers, choosing the actual tools, cloud services, or on-premises products that realize each outcome, tailoring each choice to the environment it lands in, and sequencing rollout against the program's funding, dependency, and schedule constraints. Approve the result and keep it current as products are substituted and sequencing slips, since this plan, not the SADD, is the one whose outcomes become issue-tracker stories and whose activities become their tasks. The introduction's Scope section states that the SABER is not the Security Implementation Plan, and this outcome leaves that intact, because it names the plan as a deliverable the program owes and fixes who authors and approves it without the framework absorbing the tool and vendor decisions it exists to keep out.

**NIST Control Mapping:** None

- **Declined:** no SP 800-53 Rev 5 control takes product selection and rollout sequencing as its subject, and the catalog's nearest neighbors were each considered and declined. PL-2 belongs to the sibling System Security Plan (SSP) and describes a different document at a different moment. The SSP records how each control is implemented once these decisions have been carried out, the realized counterpart to the still-prospective choices recorded here, which is the distinction the introduction's Design Intent vs. Compliance Evidence section draws. PL-8 belongs to the sibling SADD, and its clause requiring planned architecture changes to be reflected in procurements is discharged by that outcome's revision activity handing them to this plan rather than by this plan claiming a share of the control. SA-3 is not reached, since its subject is a system development life cycle with security and privacy considerations built into it. That control is held partial across the Application and Artificial Intelligence domains at the granularity of the pipeline that builds software, and a control rollout plan is not an SDLC. SA-2 is likewise held partial by the Application domain's Capability Gap Identification and Planning and Security Requirements Definition for the resource and requirement determinations it names, while PM-3's subject is capital planning and investment requests made above the program. CM-9's subject is a configuration management plan, which is the Device and Infrastructure domain's Configuration Management Plan (CMP), and it is left there rather than opened by a plan whose subject is initial build sequencing. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap, Responsible AI Policy and Principles, and AI/ML Regulatory Mapping each recorded.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the plan sequences the whole SADD. The sequencing most in need of writing down is the environment-specific kind, such as an isolated enclave receiving a capability months after the connected estate does.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the plan carries a product decision and a position in the rollout sequence for every outcome the SADD allocates, and the SADD reaches all of them.

**Security Impact:** Moderate, because the plan chooses and orders rather than defines or enforces, with the SADD above it holding the design and the SSP below it holding the record. A program without one still builds to the SADD, just in whatever order each team reaches its own work.

#### GV-5.2.1: Security Implementation Plan Development and Authoring

**Description:** Take each SADD outcome and record the tool, cloud service, or product that will implement it, the environment-specific tailoring that choice requires, the team accountable for delivering it, and its position in a rollout sequence built around funding, dependencies, and the program's schedule.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Sequencing is where this plan earns its existence, and dependency order is the constraint teams most often discover late. Identity is prerequisite to most of the Protect pillar, and logging is prerequisite to every Operate pillar detection. A rollout that funds detection before the telemetry it detects on will spend twice.

Record the outcome each product decision serves rather than only the product, because a plan listing tools without the outcomes behind them cannot be re-derived when a vendor is dropped.

This is also the point at which the outline's structure is carried into the issue tracker, with each outcome becoming a story and each activity its task. Thus, a plan authored in a form that cannot be imported creates a transcription step that gets performed once and never again.

#### GV-5.2.2: Security Implementation Plan Review and Approval

**Description:** Circulate the plan to the engineering, contracting, and budget stakeholders whose commitments it assumes, obtain approval from the program authority able to commit those resources, and publish the approved sequence to the teams executing it.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The approving authority for this plan is not the same as for the SADD, and the difference matters. A design can be approved inside the security organization, whereas a sequence that assumes money and staff can only be approved by whoever controls them, and a plan approved without them is a schedule nobody is bound to.

Contracting is named alongside engineering because a product decision recorded here frequently requires a clause the Third-Party and Supply Chain Governance capability's Standard Security Clause Library already holds, and discovering that after award is the expensive order to do it in.

#### GV-5.2.3: Security Implementation Plan Periodic Review and Revision

**Description:** Revisit the plan on the cadence its approval fixed, and rework the sequence when a selected product is substituted, a SADD revision adds or removes an outcome, a dependency slips, or funding moves, so what is recorded stays what teams are actually working to.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The cadence is quarterly rather than annual because this is the fastest-moving document in the capability, since it tracks procurement and delivery reality rather than design intent. An annual review of a rollout sequence produces a document describing last year's plan and this year's excuses.

A plan that has silently diverged from what teams are building is worse than none, because the SSP's implementation statements are written from it and will inherit the divergence.

Where a substitution changes what a control's implementation actually is rather than only which product provides it, the change is carried into the SSP and the sibling Security Controls Traceability Matrix (SCTM) rather than closed here.

### GV-5.3: System Security Plan (SSP)

**Description:** An architecture states what a program intends to build, and the SSP records what it did. Author the plan that defines the system's components and operational context, names the individuals holding its security roles, and identifies the information types it processes, stores, and transmits. The plan also carries the categorization and its rationale, names the baseline and overlays in force, and describes how every control in the tailored set is implemented or planned. Have the authorizing official or their designated representative approve it before it governs, distribute it to the people it binds, protect it from unauthorized disclosure and modification, and update it whenever the system, its environment, or an assessment finding makes a statement in it untrue.

**NIST Control Mapping:**

- **PL-2 (full):** claimed full on the clause-by-clause reasoning the SCRM applied to SR-2, rather than by carrying that conclusion across. The control's development elements are the SSP's own contents and are produced by SSP Development and Authoring. SSP Review and Approval takes the authorizing official's approval before the plan is implemented and the distribution of copies, and SSP Periodic Review and Revision takes the review at a defined frequency and the update on system, environment, or assessment-finding change. Protecting the plan from unauthorized disclosure and modification is met by holding it under the marking, version control, and access restriction the program applies to its other authorization artifacts. PL-2 carries no active enhancement in SP 800-53 Rev 5, since its three former enhancements were withdrawn and their content incorporated elsewhere. Thus, the base citation is the most specific one available, and no enhancement is left to a sibling of the kind that made CP-2's base claim a statement about division rather than about completeness. Two of the control's elements are populated rather than determined here, and both are named so an assessor is not left guessing. The information types come from the sibling Categorization and Control Selection Document (CCSD), and the categorization with its supporting rationale comes from the sibling Security Categorization, which holds the RA-2 element requiring that result to be documented in this plan. The sibling Security Controls Traceability Matrix (SCTM) opens no PL-2 claim of its own, because the element requiring the controls in place or planned to be described with a rationale for tailoring decisions is held here. An SCTM is that same statement rendered as a matrix, so citing the control against both would count one obligation twice.
- **PL-1 (partial):** claimed partial for the planning-family procedures dimension. The sibling capability's Security Policy Framework holds PL-1's policy tier and names this outcome as the procedures counterpart, the same disjoint-by-layer arrangement it records for SC-1 with the Key Management Plan (KMP), IR-1 with the Incident Response Plan (IRP), and SR-1 with the SCRM. PL-1 has no enhancements in Rev 5.
- **PL-7 (partial):** claimed partial for the concept of operations content the Description's operational-context clause already carries, namely how the system is used to accomplish the mission, its operational environment, and the individuals holding its key roles. That content is held as a section within this plan rather than as a standalone CONOPS document. The claim is partial because PL-7 also covers the system's relationships with other organizations, which can extend beyond what this outcome documents on its own.
- **Declined:** PL-4 is not touched, the sibling capability's Rules of Behavior and Acceptable Use Policy holding it full.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the SSP covers the whole authorization boundary. The content it carries for no other reason is the isolated enclave's and the control-system estate's own implementation statements, which no enterprise-scoped plan would contain.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the plan defines the system's components and writes an implementation statement for every control in the tailored set, which reaches whatever the boundary contains rather than a chosen subset of it.

**Security Impact:** High, because it is the one record of which controls are in place and how, and without it assessment, change analysis, and incident response all work from memory.

#### GV-5.3.1: SSP Development and Authoring

**Description:** Author the SSP, defining the system's components, boundary, and operational context, naming its security role holders, carrying in the information types and categorization the sibling outcomes determined, identifying the baseline and overlays in force, and writing an implementation statement for every control in the tailored set.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Extensive

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the development and protection clauses of the outcome's PL-2 (full) mapping, which is why marking and storage restrictions belong to it. A document listing every control, its implementation, and by implication its weaknesses is a targeting aid for anyone who obtains it, the same concern the SCRM records for its supplier content.

Effort is Extensive rather than High because the volume is set by the tailored control count rather than by the document. An implementation statement is written per control by whoever actually built it, which makes this the most widely distributed authoring effort in the capability.

Statements are written from what the Security Implementation Plan delivered rather than from what the SADD designed, and a statement describing an intended product rather than the deployed one is the defect an assessor finds first.

Where the program authors in OSCAL, this activity produces the machine-readable source and the human-readable document is rendered from it rather than maintained beside it.

#### GV-5.3.2: SSP Review and Approval

**Description:** Route the drafted SSP through ISSM and stakeholder review, then have the authorizing official or their designated representative approve it before the plan is implemented, and distribute copies to the personnel and roles the program designates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the plan-approval and distribution clauses of the outcome's PL-2 (full) mapping. The approval it obtains is a separate act from the authorization decision the sibling Authorization to Operate (ATO) Process produces. This one accepts the plan as the description the system will be assessed against, while that one accepts the risk of operating the system so described.

Programs that collapse the two discover the cost when an assessment begins against a plan the AO never agreed was the right one.

Distribution is bounded by the plan's own sensitivity, and the workable arrangement is the one the SCRM records, namely a scoped extract to the operating elements with the full document held to the approving authority and the security organization.

#### GV-5.3.3: SSP Periodic Review and Revision

**Description:** Review the SSP on the cadence its approval fixed, and update it to address changes to the system or its environment of operation and problems identified during plan implementation or control assessments.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review and update clauses of the outcome's PL-2 (full) mapping and supersedes the One-Time issuance the authoring activity produces.

The annual cadence is a floor, and the changes that actually drive revision arrive event by event. The sibling Security Impact Analysis (SIA), which flags the SSP update each change requires, is the most reliable single source of them, and a program that connects the two has an SSP staying current without anyone auditing it for currency.

Assessment findings enter by the same route, through the Risk domain's Security Assessment Report (SAR) and Plan of Action and Milestones (POA&M). As a result, a finding closable only by correcting an implementation statement closes here rather than staying open against an outcome that cannot close it.

#### GV-5.3.4: SSP Machine-Readable Authoring/Maintenance

**Description:** Author and maintain the SSP as OSCAL source held under version control, generate the human-readable document from that source, and validate every change against the OSCAL schema in the same pipeline the program uses for code.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** It claims no share of the outcome's mapping, since PL-2 is indifferent to the format its plan is kept in, and what it buys is downstream rather than local. An OSCAL-native SSP is consumed without transcription by the sibling Security Controls Traceability Matrix (SCTM)'s automation, by the Application domain's Evidence Export Pipeline, and by an assessor's own tooling, which is the argument that pipeline records for choosing the format.

It is Level 3 because an authorization is granted against a document rather than a format, and no program has been denied one for authoring in a word processor.

The failure mode to design out is a program that generates OSCAL from a document it continues to edit by hand, which produces two sources of truth and a rendering that drifts silently from the record. Therefore, the direction of authorship has to be settled before the first generation runs.

### GV-5.4: Categorization and Control Selection Document (CCSD)

**Description:** Nothing downstream of a categorization is any better than the information-type list it was computed from. Enumerate every information type the system processes, stores, and transmits, working from the NIST SP 800-60 catalog and the values CNSSI 1253 establishes for national security systems, and record for each type a provisional confidentiality, integrity, and availability impact value with the rationale behind it. Then draft the control selection and tailoring the document's name promises for SCA review and AO approval. Refresh the document, which under JSIG is the Information Technology Categorization and Selection Checklist (ITCSC), when the system takes on a new data source, mission, or user population, since a type that entered without being recorded is a type the system-level determination above it never saw.

**NIST Control Mapping:**

- **RA-2 (partial):** claimed partial for the information half of the control's first element, categorizing the information the system processes, stores, and transmits, together with the provisional impact values that categorization produces per type. It is disjoint by lifecycle stage from the sibling Security Categorization, which holds the system half of that element and the whole of the documentation and authorizing-official approval elements. Both claims are partial and tracked together, since the values recorded here are inputs rather than the system's categorization, and a program that stops at this document has a list of types and no baseline. Four outcomes declined RA-2 by name and reserved it for this capability, namely the Application domain's Self-Reported Data Sensitivity, Exposure, and Regulatory Scope Questionnaire, the Artificial Intelligence domain's Self-Reported AI Risk and Data Profile Questionnaire, the Data domain's Data Discovery, Labeling, and Classification, and the sibling capability's AI/ML Use Case Inventory. Each recorded that an expectation, a declaration, or a governance tier is not a categorization issued against the program's information-type definitions. This outcome is where those definitions are issued.
- **PL-11 (partial):** claimed for drafting the tailoring of the selected baseline, meaning the overlays applied and each tailoring action with its rationale, which the PMO ISSE prepares in this document. It is partial because the act that makes the draft the program's baseline is the AO's approval after the SCA's review, which no outcome in the framework performs. The approved actions are then recorded in the SSP and per control in the sibling Security Controls Traceability Matrix (SCTM).
- **Declined:** RA-2(1) is not claimed, because its subject is an impact-level prioritization conducted across organizational systems to obtain additional granularity between them. That is a portfolio act performed above any single system's categorization record, and forcing it here would put a comparison in the mapping that this outcome does not make. CM-12 is not opened either, and the relationship to the Data domain's claim on it is disjoint and worth stating in the direction that keeps the two from merging. That outcome discovers where sensitive information physically resides and on which components, while this one enumerates the types the system is authorized to hold at all, so a discovery result with no corresponding entry in this document is a finding rather than a new row.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because information types attach to the system rather than to a hosting choice. The entries most often missed are the control-system estate's process and telemetry data, which no connected-estate survey reaches.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because the document enumerates what the system processes, stores, and transmits wherever inside the boundary that happens. The entries most often missed are the model estate's training corpora and the control-system estate's process and telemetry data, neither of which resembles a document.

**Security Impact:** High, because every categorization and control selection the program makes is computed from the information types this document enumerates.

#### GV-5.4.1: Information Type Identification and Inventory

**Description:** Enumerate every information type the system processes, stores, and transmits, mapping each to the NIST SP 800-60 catalog and to the national security system information types CNSSI 1253 defines, and record its source, its owner, and where inside the boundary it is held.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the identification half of the outcome's RA-2 (partial) mapping.

Completeness is the whole difficulty, and the types that go missing are predictable. They are the security telemetry and audit records the system generates about itself, backup and archive copies held under a different retention rule than the live data, and information the system merely transits for another party without ever storing.

The Data domain's Data Discovery, Labeling, and Classification is the check on this list rather than its source, and running it against a completed inventory is what turns an assertion of completeness into a tested one.

Where mission data does not map cleanly to a catalog type, record the closest match and the deviation rather than inventing a type, because a locally invented type cannot be compared against any other program's categorization.

#### GV-5.4.2: Provisional Impact Value Assignment per Information Type

**Description:** Assign each information type a provisional confidentiality, integrity, and availability impact value using the FIPS 199 levels as qualified by CNSSI 1253 for national security systems, and write down the rationale for every value departing from the catalog's recommended provisional value.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the provisional-value half of the outcome's RA-2 (partial) mapping.

Recording the rationale is what makes an adjustment reviewable. Adjustment is normal rather than exceptional in a special access program, where the aggregation of otherwise unremarkable types and the consequence of their disclosure both routinely push a value above the catalog's default.

Integrity and availability are the values most often assigned carelessly. A program reasoning only about disclosure will set both low and then find at contingency planning time that the recovery objectives it needs are not supportable under the baseline it selected.

The values are provisional by name because the system-level determination is made in the sibling Security Categorization and may depart from the highest value here on a documented basis.

#### GV-5.4.3: CCSD Periodic Update

**Description:** Update the document whenever the system takes on a new data source, mission, interconnection, or user population, and when a type is retired, so that the inventory and its provisional values describe the system as it now operates.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The trigger is change rather than a calendar, because an information type arrives with a system change and never with the passage of time. The changes that introduce one are usually not recognized as categorization events by the people making them. For example, a connection agreed under the sibling System Interconnection Agreements (ISA/MOU/MOA), a new feed into a training corpus, or a mission taking on a new customer each admit a type without any component changing.

Connect the trigger to the sibling Security Impact Analysis (SIA), which flags a CCSD update whenever a change admits an information type, rather than relying on someone remembering to run it.

An update that moves a provisional value is handed to the sibling Security Categorization for reassessment rather than being applied to the system categorization here.

#### GV-5.4.4: Control Selection and Tailoring Draft

**Description:** Draft the program's control selection from the NIST SP 800-53 Rev 5 baseline the sibling Security Categorization selects, applying each overlay and cloud impact-level requirement that binds the program and recording every tailoring action with its rationale, then route the draft to the SCA for review and to the AO for approval and record the approved set in the CCSD.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's PL-11 (partial) mapping. The rationale recorded against each tailoring action is what the SCA's review and the AO's approval actually examine, so a control removed or a parameter set without one is a decision the program will be asked to reconstruct later, usually at assessment.

Drafting the tailoring with the SABER in hand lets the PMO ISSE see which outcomes each proposed action would remove before proposing it. However, the SADD is built against the approved set rather than the draft, since an action the AO declines puts its outcomes back in scope.

Where the program's authorization framework publishes its baselines or overlays against NIST SP 800-53 Revision 4, the draft still cites Rev 5 identifiers, and the reconciliation between the two is recorded in the program's requirements traceability artifact rather than here. The draft is re-run on the same triggers as CCSD Periodic Update, since a new information type that moves the categorization moves the baseline under it.

Where the system answers to more than one authorizing authority, as a system holding both sensitive compartmented information and special access program data does, the draft has to satisfy each authority's overlays at once. The terms on which each accepts the other's decisions are recorded in the sibling Inherited Control Validation.

### GV-5.5: Security Categorization

**Description:** The impact levels fixed here are inherited, unexamined, by every control selection the program makes afterward. Determine the system-level confidentiality, integrity, and availability impact levels from the provisional values the CCSD assigned, applying the aggregation rule the program is bound by and documenting any departure from a straight high-water mark. Record the result and its supporting rationale in the System Security Plan (SSP), obtain the authorizing official's review and concurrence, and reassess when a change to the system's information, mission, or exposure would move a level.

**NIST Control Mapping:**

- **RA-2 (partial):** claimed partial for the system half of the control's first element, the categorization of the system itself, together with the whole of its second and third elements. Those are documenting the categorization result and its supporting rationale in the security plan and verifying that the authorizing official or their designated representative reviews and approves the decision. The information half of the first element belongs to the sibling Categorization and Control Selection Document (CCSD), and the two are disjoint by lifecycle stage and tracked together. The four outcomes that reserved RA-2 by name are recorded in that sibling's guidance rather than repeated here.
- **PL-10 (partial):** claimed partial as the only claim of the control in the framework, on the strength of the framework's own Control Mapping Methodology, whose first step states that the categorization this outcome issues determines the applicable control baseline. The claim is partial because the selection is recorded in the SSP rather than in an artifact this outcome maintains, and because for a national security system the baseline is drawn from CNSSI 1253 against the categorization rather than assembled here.
- **Declined:** RA-2(1) is declined at the sibling CCSD on reasoning that applies equally here. PL-11 is claimed at the sibling CCSD rather than here, because categorization selects the baseline and tailoring adjusts it. That is exactly the methodology's own boundary between its baseline-selection and tailoring steps, so the two controls land on opposite sides of it rather than being divided by judgment. The approved tailoring actions are recorded in the SSP and per control in the sibling Security Controls Traceability Matrix (SCTM).

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because a categorization is issued against the system as a whole. Where a program operates enclaves at different impact levels, each is separately categorized, and the boundary between them is a concern of the sibling System Interconnection Agreements (ISA/MOU/MOA) rather than a reason to narrow this field.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, since an impact level attaches to the system rather than to any one class inside it, and the baseline it selects reaches all of them at once.

**Security Impact:** High, because the impact levels fixed here pass unexamined into every control selection, so a categorization set wrong spreads into every control the program does or does not implement.

#### GV-5.5.1: System-Level CIA Impact Determination

**Description:** Compute the system's confidentiality, integrity, and availability impact levels from the CCSD's provisional per-type values under the aggregation rule the program is bound by, and write down the reasoning for any level set above or below the highest provisional value.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the system half of the outcome's RA-2 (partial) mapping and the whole of its PL-10 (partial) claim, since the baseline follows directly from the levels determined here.

A high-water mark across types is the default rather than the rule, and both directions of departure need writing down. Aggregation can raise a level above every individual type when the combined holding is more sensitive than its parts, while a compensating architectural separation can justify a lower one, but only where that separation is real and named.

Availability is the level a program is most tempted to understate and the one the Recovery domain will hold it to, since the recovery time and recovery point objectives the Contingency Plan (CP) commits to have to be supportable under the baseline this determination selects.

#### GV-5.5.2: Categorization Documentation and AO Concurrence

**Description:** Record the determination and its supporting rationale in the System Security Plan (SSP), and route it to the authorizing official or their designated representative for review and concurrence before it is used to select the control baseline.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the documentation and approval elements of the outcome's RA-2 (partial) mapping, which are two obligations rather than one. The control requires the result to be documented in the security plan and separately requires verification that the authorizing official reviewed and approved it. Thus, a categorization recorded in the SSP that no AO ever concurred in satisfies half the control.

Concurrence taken here is what makes the baseline defensible later, because the expensive moment to learn that an AO disagrees with a categorization is after a year spent building to the baseline it selected.

The record goes into the SSP rather than into a standalone memorandum, which is where the control requires it and where the sibling SSP outcome expects to find it.

#### GV-5.5.3: Categorization Periodic Reassessment

**Description:** Reassess the categorization when the CCSD changes, a new interconnection or mission alters what the system holds or supports, or a threat or consequence assumption behind a level stops holding, and re-route any changed determination for AO concurrence.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A categorization that rises is the case programs handle badly, because the new baseline brings controls that were never designed. The honest response is to treat the increase as a SADD revision feeding a Security Implementation Plan revision rather than as a documentation change.

The annual review is a floor, and the real triggers arrive from the sibling CCSD's change-driven update and from the sibling System Interconnection Agreements (ISA/MOU/MOA), where a new connection to a higher-impact system is the classic uncaptured cause.

Where a reassessment moves a level, whether the change is significant enough to require reauthorization is decided by the sibling Ongoing Authorization rather than judged here.

### GV-5.6: System Interconnection Agreements (ISA/MOU/MOA)

**Description:** A system's risk stops being entirely its own the moment it exchanges information with another. Identify every external system the program exchanges information with, document each connection's interface characteristics, the security and privacy requirements and controls on either side, the responsibilities each party holds, and the impact level of what crosses. Put every exchange under a signed instrument, whether an interconnection security agreement, a memorandum of understanding, or a memorandum of agreement, and review and renew them on a fixed cadence so that no exchange keeps running under terms neither party has looked at since it was stood up.

**NIST Control Mapping:**

- **CA-3 (full):** claimed full, and the control appears nowhere else in the framework. Its three elements map onto the three activities without residue. Approving and managing the exchange of information through agreements of the selected type is ISA/MOU/MOA Development and Signatory Approval. Documenting the interface characteristics, security and privacy requirements, controls, responsibilities, and the impact level of the information communicated is what Interconnecting System Identification and Boundary Documentation produces and the agreement then carries. Reviewing and updating the agreements at a defined frequency is Interconnection Agreement Periodic Review and Renewal. CA-3's first five enhancements were withdrawn in SP 800-53 Rev 5, leaving two.
- **CA-3(7) (partial):** claimed partial for its identification element, namely the transitive downstream exchanges reachable through the systems this outcome documents, which the identification activity records. Its second element, ensuring those exchanges cease when the downstream controls cannot be verified or validated, is a boundary enforcement act held in substance by the Network and Environment domain rather than by an agreement, which keeps the claim partial.
- **Declined:** CA-3(6) is declined on the same reasoning applied at the base level. Verifying that an individual or system transferring data holds the requisite authorization before that data is accepted is a runtime check performed at the boundary, closest to that domain's Cross Domain Solution (CDS) Transfer Procedures. An agreement outcome claiming it would be claiming an enforcement it does not perform. CA-9 is not touched, since the Network and Environment domain's Platform Service Network Integration holds it partial for internal system connections. The two controls divide cleanly on whether the connected system sits inside the authorization boundary or outside it, and an outcome claiming both would erase that line.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid:** an exchange with an external system is documented and put under a signed instrument wherever the program's connected estate runs.
- **Cyber-Physical System (OT/ICS):** listed because the IT/OT boundary is an exchange between differently governed estates whether or not the two are separately authorized.
- **Air-Gapped/Isolated:** the environment worth defending on this list, because a disconnected enclave still exchanges information by accredited cross domain transfer and by physical media. An exchange conducted by courier needs an agreement for the same reasons a network one does.

**Affected Components:**

- **Remote Access/VPN Gateway:** the vendor support tunnel and third-party entry point the identification activity hunts for.
- **Private Connectivity/Dedicated Circuit:** the private inbound path a routine system-to-system exchange runs over.
- **Cross-Domain/Boundary Transfer:** the accredited mechanism an isolated enclave's exchanges depend on.
- **Object/File Storage:** the file drop that same identification activity names as the connection a program is most likely to have forgotten.
- **Removable Media:** narrower than its siblings, resting on the courier and physical-media exchange an isolated enclave conducts rather than on every agreement the program signs.
- **External/Federated Trust:** the cross-organizational identity relationship an agreement establishes.
- **API/Interface Contract:** the declared interface an agreement's terms are written against.
- **Industrial Controller/SCADA:** the IT/OT boundary the outcome's Deployment Type already defends. Everything on this list is cited at the sub-value level rather than at its parent, since an agreement attaches to a specific path, interface, store, and trust relationship rather than to the estate behind any of them. This is also why Compute is dropped outright rather than narrowed, because an agreement documents the interface and the responsibilities on either side of it, and no activity under this outcome reaches the workloads behind either. Device/Workstation and AI/ML System are excluded on the same principle. An interconnection terminates on a system's interfaces and the stores behind them rather than on a user's device, and a model shared with an external party travels as data across one of the listed interfaces rather than constituting an interconnection of its own.

**Security Impact:** Moderate, because an undocumented exchange leaves responsibilities and terms across the boundary unsettled, while the Network and Environment domain's boundary protection and cross-domain controls still technically enforce what crosses.

#### GV-5.6.1: Interconnecting System Identification and Boundary Documentation

**Description:** Identify every external system the program exchanges information with, document each connection's interface characteristics, the information types and impact level crossing it, the controls each side relies on and the responsibilities each party holds, and record the downstream systems that information can reach through those connections.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the documentation element of the outcome's CA-3 (full) mapping and the identification element of its CA-3(7) (partial) claim.

Discovery matters more than documentation here, because the connections a program knows about are already documented. The ones that will surprise it are the file drop stood up for a one-time data pull and never torn down, the vendor support tunnel, and the interface inherited with a system the program absorbed.

Reconcile the list against what the network actually carries, using the Network and Environment domain's boundary and flow records rather than a survey of system owners.

Transitive exchange is where documentation most often stops early. Knowing which system the program hands data to is not the same as knowing where that system forwards it, and the second question is the one the enhancement asks.

#### GV-5.6.2: ISA/MOU/MOA Development and Signatory Approval

**Description:** Develop the agreement instrument appropriate to each exchange, carry the documented interface, requirements, controls, responsibilities, and impact level into its terms, and obtain signature from the authority on each side empowered to bind their organization.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the approval and management element of the outcome's CA-3 (full) mapping.

Time Estimation is Medium-term rather than Short-term because the schedule belongs to the other party's approval chain rather than to the program's, and an agreement with an organization that categorizes its systems differently will spend most of its calendar on that difference.

Name the terms that will be needed under pressure rather than only the ones needed to sign. These include what each side owes the other on notification of a compromise, which is the path the Response domain's Incident Response Plan (IRP) has to be able to follow outward, and what happens to the exchange when one side's authorization lapses.

Signature authority is the clause most often got wrong, since a technical lead on either side can agree to an interface but cannot bind the organization whose risk it changes.

#### GV-5.6.3: Interconnection Agreement Periodic Review and Renewal

**Description:** Revalidate every agreement on the program's review cycle and on any change to either system's categorization, controls, or authorization status, and renew, revise, or terminate the exchange rather than letting an expired agreement carry live traffic.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the review-and-update element of the outcome's CA-3 (full) mapping.

The condition to design for is the expired agreement whose traffic never stopped, which is the normal result of a review that produces a finding but no enforcement point. Pairing each expiry date with the boundary rule permitting the flow is what makes termination a real option rather than a recommendation.

Renewal is also the natural moment to re-run the transitive question, since a partner's own downstream connections change without any notification obligation to this program.

A partner whose authorization has lapsed is a decision for the sibling Ongoing Authorization and, where the residual is carried rather than resolved, for the Risk domain's Risk Acceptance Process, not one to be taken inside the review.

### GV-5.7: Authorization to Operate (ATO) Process

**Description:** This is the outcome the rest of the framework is ultimately read against. Submit the authorization package the sibling Authorization Package Compilation assembles from the artifacts this capability and the Risk and Compliance domains produce, and drive it through the authorizing official's risk determination to a recorded decision. Track every condition the AO attaches and every plan of action item the decision rests on through to verified closure, so that what the program is permitted to do and on what terms stays legible without being reconstructed from correspondence.

**NIST Control Mapping:**

- **CA-6 (partial):** claimed partial for its first four elements. The first is assigning a senior official as the authorizing official for the system and for the common controls available for inheritance. The others are the AO's acceptance of inherited common controls and authorization of the system to operate before it commences operations, and the common control authorizing official's authorization of those controls for inheritance. The remaining element, updating the authorizations at an organization-defined frequency, belongs to the sibling Ongoing Authorization, and the two claims are partial, disjoint by lifecycle stage, and tracked together. Three outcomes reserved this claim here by name. The Application domain's Deployment Risk Threshold Evaluation and the Artificial Intelligence domain's Model Deployment Risk Threshold Evaluation each declined CA-6 because a per-release or per-model promotion operates inside an authorization the AO has already granted. The sibling capability's AI/ML Governance Review Board declined it because permission to begin engineering work is not an authorization to operate.
- **PM-10 (partial):** claimed partial for managing the security and privacy state of the system through an authorization process and integrating that process into the organization-wide risk management program. The assembly and adjudication activities perform that work, and the Risk domain's registers and acceptance tiers receive it. Its remaining element, designating individuals to fulfill roles and responsibilities in the risk management process, belongs to the sibling capability's Security Roles and Responsibilities and ISSO/ISSM Appointment Letters, and PM-10 has no enhancements in SP 800-53 Rev 5.
- **Declined:** CA-6(1) is not claimed, because it describes a joint authorization taken by multiple authorizing officials within one organization, an arrangement the framework does not assume any program holds. That is the same basis on which the SCRM left IR-8(1)'s breach population to a tailoring decision. CA-6(2)'s joint authorization across organizations is claimed by the sibling Inherited Control Validation for the systems that answer to more than one authority. CA-5 and PM-4 are not claimed by the condition and closure activity, since both are the plan of action and milestones and reserved by name for the Risk domain's Plan of Action and Milestones (POA&M). Four sibling remediation trackers in the Third-Party and AI/ML Governance capabilities have honored that reservation, and the Application domain's STIG Risk Tracking records it from the other side while holding CA-5 partial for the application-layer register. What this outcome tracks is whether the items the authorization was conditioned on have closed, read from that POA&M rather than from a second one. CA-2 is the Compliance domain's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because an authorization is granted over the whole boundary at once rather than environment by environment.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, since the decision covers whatever the boundary contains rather than the classes the package happened to describe well.

**Security Impact:** High, because it is where the residual risk is weighed and accepted, and a system that runs without that decision runs risks no one with the authority to accept them has accepted.

#### GV-5.7.1: ATO Package Submission

**Description:** Submit the versioned package the sibling Authorization Package Compilation assembled on the program's established path, confirming first that it matches the AO's stated package requirements and that no artifact in it has been superseded since it was packaged.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the state-management element of the outcome's PM-10 (partial) mapping.

Assemble against the AO's own stated package requirements rather than a generic list, since the fastest way to lose a cycle is to submit a package complete by the program's definition and short by the reviewer's.

The mechanical work of collecting and packaging belongs to the sibling Authorization Package Compilation and is not repeated here. What this activity adds is the confirmation that the package as submitted is the one the AO asked for and that its artifacts agree with one another, since a categorization stated one way in the SSP and another in the CCSD is the inconsistency reviewers find first.

#### GV-5.7.2: AO Risk Determination and Adjudication Tracking

**Description:** Track the package through the authorizing official's review to a recorded determination, logging every request for information, every clarification returned, and the terms of the decision including its type, its duration, and any inherited common controls accepted.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** This activity carries the whole of the outcome's CA-6 (partial) mapping. The acceptance of inherited common controls is the element programs most often leave unrecorded, and it is the one deciding what the program is and is not responsible for assessing.

Time Estimation reflects the AO's calendar rather than the program's exertion, which is why a Moderate Level of Effort sits against a Medium-term estimate.

Record the decision's terms and not only its outcome. An authorization carrying a duration, a scope limitation, or a set of conditions is a different grant from an unqualified one, and a program that files only the letter cannot answer what it is permitted to change without reauthorizing.

Where the determination rests on a residual the AO elects to carry, the acceptance is recorded through the Risk domain's Risk Acceptance Process under its authority tiers rather than as a note in this log.

#### GV-5.7.3: ATO Condition/POA&M Closure Tracking

**Description:** Track each condition the authorization imposed and each plan of action item it rests on to verified closure against the Risk domain's Plan of Action and Milestones (POA&M), escalating any item whose slip would reach the authorization's terms.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity claims neither CA-5 nor PM-4, on the reservation the outcome records and on the terms the framework's other remediation trackers already set. It consumes the POA&M rather than constituting one, and a program building a second register here will maintain two answers to the question of whether an item closed.

What it adds over the POA&M is the authorization view. Most items on a program's plan of action affect posture, while a small subset are the ones the AO's decision was conditioned on, so that distinction has to be carried as an attribute rather than inferred at the moment it matters.

A condition approaching its date without closure is escalated before it lapses and not after, because a lapsed condition is a change in authorization status the sibling Ongoing Authorization has to act on.

#### GV-5.7.4: Interim Authorization to Test

**Description:** Where testing in the operational environment or with live data must begin before the authorization decision, request an interim authorization to test from the AO that states the test's scope, duration, connections, data, and the conditions on which it ends, and hold the test within those terms.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's CA-6 (partial) mapping for a bounded case of its authorization element, where the AO authorizes a test rather than operation, on narrower terms and for a fixed period. DoD RMF calls this an interim authorization to test (IATT), and other frameworks provide equivalent bounded test authorizations under their own names.

It is Level 2 because many programs never need one, since they test entirely in an isolated environment with synthetic data. An interim authorization ends with the authorization decision or at its expiry, whichever comes first, and it does not carry forward into operation. In other words, a test that quietly becomes production has operated without an authorization.

### GV-5.8: Authorization Package Compilation

**Description:** An AO adjudicates a package rather than a program, and an artifact that existed but was not included did not exist that day. Inventory the artifacts the authorization package must contain, which under JSIG is the Body of Evidence (BOE), and collect each from the outcome that owns it. Check the set for completeness, currency, and internal consistency, have a named security authority attest to its accuracy before it is packaged, and version the result as a single reviewable submission so that what was sent, when, and against which revision of each artifact stays recoverable afterward. The Compliance domain's Compliance Evidence Collection and Retention operates the program's continuing evidence repository and its retention rules, and this outcome draws a dated, versioned subset from it for a specific submission rather than duplicating it, since a program that stands up a second repository here has built a copy that will eventually disagree with the original.

**NIST Control Mapping:** None

- **Declined:** this outcome collects and packages rather than assesses or authors, and no SP 800-53 Rev 5 control takes that verb as its subject. Every artifact in the package carries its own citation from the outcome that produced it. PL-2 comes from the sibling System Security Plan (SSP), RA-2 from the sibling Categorization and Control Selection Document (CCSD) and Security Categorization, CA-3 from the sibling System Interconnection Agreements (ISA/MOU/MOA), and PL-8 from the sibling Security Architecture and Design Document (SADD). The assessment, risk, and remediation citations come from the Risk domain's Security Assessment Report (SAR), Risk Assessment Report (RAR), and Plan of Action and Milestones (POA&M). Claiming a control here would be claiming those contents a second time. CA-2 is reserved for the Compliance domain's Control Assessment Scheduling and Annual Security Review and is unreachable by a compilation activity in any case, since nothing is assessed here. SA-5's subject is administrator and user documentation obtained from a developer rather than an authorization package. The accuracy attestation the package carries does not open CA-6 either, since that control belongs to the sibling Authorization to Operate (ATO) Process and the attestation is an input the AO weighs rather than the authorization act itself. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap recorded.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the package covers the whole boundary, and an artifact belonging to one environment left out of it is an artifact the AO adjudicates without.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, since the inventory reaches whatever artifact each contributing outcome produces regardless of which part of the estate it describes.

**Security Impact:** Moderate, because no exposure is closed here and every fact in the package is evidenced elsewhere, but an incomplete or internally inconsistent package is the most common reason an authorization decision is delayed, and the compensating position is only ever as good as the artifact owners' own discipline.

#### GV-5.8.1: Authorization Package Artifact Inventory and Collection

**Description:** Maintain the list of artifacts the package must contain, naming the outcome and the position accountable for each, and collect the current approved revision of every one ahead of a submission.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Naming the owning outcome rather than only the artifact is what makes a missing item actionable, since a package short one document needs a person to chase and not a gap to note.

The list is derived from the AO's package requirements rather than invented, and it is worth holding open the distinction between an artifact the AO requires and one the program produces for its own use, because a package padded with the second obscures the first.

Collection pulls from the Compliance domain's Compliance Evidence Collection and Retention wherever the artifact already lives there rather than asking its author for it a second time.

#### GV-5.8.2: Authorization Package Completeness/Quality Review

**Description:** Review the assembled set for missing artifacts, superseded revisions, unsigned approvals, and statements that contradict each other across documents, returning each defect to the outcome that owns the artifact rather than correcting it inside the package.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity has to be designed against correcting a defect inside the package, because a package edited downstream and a source artifact edited upstream will disagree, and the disagreement will be found during an assessment. That is the one-way rule the Application domain's Evidence Export Pipeline records for its own exports.

Cross-document consistency is where the real findings are and where a checklist review will not reach them. A categorization, a boundary description, and an interconnection list each appear in several artifacts written by different people at different times, and the version reaching the AO has to agree with itself.

Run the review far enough ahead of submission that a returned defect can actually be fixed, since a review whose findings land in the submission week produces a decision to submit anyway.

#### GV-5.8.3: Authorization Package Version Control and Submission Packaging

**Description:** Package the reviewed set as a single versioned submission recording the revision of every artifact it contains and the date it was assembled, and retain it so that any past submission can be reproduced exactly as the AO received it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Reproducibility is the requirement that justifies the activity, because an AO's question six months after a decision is about what the package said at the time, and a program holding only current artifacts cannot answer it.

The retained submission is a snapshot rather than a second copy of the live documents, and it is the record of record for nothing in it, since each artifact stays with its owning outcome.

Package sensitivity is the aggregate of its contents rather than the maximum of them, which usually places the assembled submission above every individual artifact inside it, and that is a marking decision worth taking deliberately rather than inheriting.

#### GV-5.8.4: Package Accuracy Attestation

**Description:** Have the program's designated security authority sign a statement that the system was implemented in accordance with its approved design and that the assembled package is complete and accurate, tying each assertion to a named artifact in the package and disclosing any control whose evidence is not yet produced along with the date it will be.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The attestation's value is accountability, since it is the point at which a named individual answers for the package's accuracy. It is not an assessment, and the distinction is worth preserving in implementation. The Risk domain's Security Assessment Report (SAR) is where an assessor reports what they found, while this statement records what the program asserts, and the two have different authors for that reason.

Under JSIG this attestation takes the form of the System Validation Letter, submitted with the package to the AO or the AO's designated representative as a separately signed document wherever the AO requires one, which makes this activity mandatory for that program. DoD RMF and ICD 503 programs carry the same accountability through the package submission itself and the system owner's approval of the SSP, and record it in whatever form their authorization framework prescribes.

Disclosing an evidence gap with a date costs less than an attestation later found inaccurate, since the AO is entitled to rely on what was signed. The statement is reissued on the sibling Ongoing Authorization's trigger criteria rather than on a set of its own, and a change significant enough to require reauthorization brings a new package and a new attestation with it.

#### GV-5.8.5: Model Assessment Evidence Annex

**Description:** Attach each fielded model's certification evidence to the authorization package as a model-specific annex to the SSP, namely its AI Cyber T&E Plan, validation report with operational addenda, model card, red team sign-off, and risk acceptances, and replace the annex whenever Certification to Field certifies a new version.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** A model changes far more often than the system hosting it, so authorizing the two on one cycle either freezes the model or reopens the whole authorization for every release. The usual answer is two paths. The hosting system is authorized in the ordinary way, while each model is assessed on its own evidence and that evidence is annexed to the package, so the AO adjudicates the combination without issuing a separate authorization for the model. The DoD Artificial Intelligence Cybersecurity Risk Management Tailoring Guide calls the model path "Assess Only". JSIG and ICD 503 programs carry the same annex in whatever package form their authorization framework prescribes.

The annex is assembled from artifacts the Artificial Intelligence domain already produces, so nothing is authored here. What this activity adds is the rule that a newly certified version does not reach the field until its annex is in the package, and that Ongoing Authorization's trigger criteria decide whether a new annex is a notification to the AO or a reauthorization.

### GV-5.9: Security Controls Traceability Matrix (SCTM)

**Description:** A control set the program can only discuss in prose cannot be checked control by control by anybody. Build the matrix carrying every control in the tailored set to the implementation that satisfies it, the component or outcome providing it, its inheritance status, and the evidence behind it, so that a reviewer can traverse the set row by row. Validate it against the System Security Plan (SSP) so the two never disagree, and update it whenever the tailored set or an implementation changes. This is the program's own matrix rather than the separately maintained requirements traceability artifact the introduction's Scope section keeps outside the SABER, and the implementation narratives, assessment results, and control status constituting the evidentiary record stay in that artifact.

**NIST Control Mapping:** None

- **Declined:** PL-2 is deliberately not claimed here, and the reasoning is stated rather than assumed because the temptation is real. The control's element requiring the plan to describe the controls in place or planned for meeting the security and privacy requirements, with a rationale for any tailoring decisions, is the SCTM's substance. That element is held inside the sibling System Security Plan (SSP)'s full claim. An SCTM and an SSP's control-implementation section are one obligation rendered twice, as narrative and as a matrix. Citing PL-2 against both would count a single control against two artifacts and leave an AO unable to tell which of them satisfies it. What this outcome contributes beyond that rendering is the reconciliation the introduction's Design Intent vs. Compliance Evidence section names, which checks the framework's own design-level mapping against the SSP's implementation record so the two stay in agreement, and no Rev 5 control takes that reconciliation as its subject. CA-2 belongs to the Compliance domain's Control Assessment Scheduling and Annual Security Review and is not reachable here, since a traceability matrix records what is implemented rather than testing whether it works. PL-11 is not claimed either, because the matrix records the approved tailoring actions and their rationale without performing them, and the drafting of those actions is claimed at the sibling CCSD. Rather than force a plausible-sounding identifier onto scope it does not match, this outcome is left unmapped, on the reasoning Zero Trust Maturity Assessment and Roadmap recorded.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the matrix spans the entire tailored set, and a control implemented only inside one environment still needs the row that says so.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, since each row names the outcome or component providing the implementation, which can be any of them.

**Security Impact:** Moderate, because it makes the program's control coverage checkable without implementing or verifying anything itself, and the compensating position is the SSP, which carries the same information in a form that is complete but far slower to traverse.

#### GV-5.9.1: SCTM Development

**Description:** Build a row for every control and enhancement in the tailored set, recording the implementation that satisfies it, the outcome or component providing it, whether it is system-specific, inherited, or hybrid, and the evidence artifact supporting it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** One-Time

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Inheritance status is the field that repays the most attention and the one most often left blank. Sometimes the program believes it inherits a control from a hosting provider or a common control provider that the provider does not believe it offers. That is a gap nobody is working, and the row is where that disagreement becomes visible.

Seed the matrix from the framework's own outcome-level NIST Control Mapping rather than from a blank template, since that mapping is the design intent the implementations were built to. However, treat a row ending there as unfinished, because a design-intent citation names what an outcome was meant to satisfy, while this matrix has to record what was actually built.

A control in the tailored set with no row is the gap the Control Mapping Methodology's gap identification step describes, surfacing here at per-control granularity rather than at the outcome granularity the SADD works in.

#### GV-5.9.2: SCTM Review and Validation against SSP

**Description:** Compare every row against the corresponding implementation statement in the SSP, and reconcile any control where the matrix and the plan describe the implementation, its provider, or its inheritance status differently.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Semi-Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This is the activity the outcome's whole contribution rests on, and the direction of authority has to be fixed before the first reconciliation rather than argued at each one. The SSP is the authoritative statement of how a control is implemented. Where the two disagree, the matrix is corrected unless the review finds the SSP itself wrong, in which case the correction goes to the sibling SSP Periodic Review and Revision.

That is the rule the sibling capability's Control-to-Requirement Traceability Maintenance records from its own side.

Semi-annual is a floor rather than the working cadence, since most reconciliation happens on change through the sibling update activity, and the scheduled pass exists to catch the changes that reached one document and not the other.

#### GV-5.9.3: SCTM Periodic Update

**Description:** Update the matrix when the AO retailors the control set, an overlay is applied, the categorization moves the baseline, or an implementation is replaced, and carry the same change into the SSP so the two move together.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** The trigger is a change to the control set or to an implementation rather than a calendar, and the two sources differ in how they announce themselves. A retailoring arrives as a decision from the AO and is easy to notice, while a replaced implementation arrives as a Security Implementation Plan revision or a change ticket and is not. That is why the second path needs a connection to the Device and Infrastructure domain's Asset Lifecycle Change Control rather than a reminder.

A control removed by retailoring keeps its row with its disposition recorded rather than being deleted, because an assessor comparing this year's matrix against last year's will ask what became of it.

#### GV-5.9.4: SCTM Automation via Machine-Readable Format (OSCAL) for Tool-Based Control Traceability

**Description:** Maintain the matrix as OSCAL rather than as a spreadsheet, generating it from the same machine-readable source the SSP is authored in so that a control's implementation is stated once and rendered into both artifacts.

**Control Type:** Technical

**Cross-Cutting Discipline:** Automate

**Maturity Model:** Level 3 (Optimal, best practice beyond minimum ATO requirements)

**ConMon Activity:** Continuous

**Level of Effort:** High

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Medium-term (3–6 months)

**Supplemental Guidance:** Generating both artifacts from one source makes the sibling validation activity's reconciliation unnecessary for the fields it covers, which is a stronger result than automating the comparison would be, since two documents that cannot disagree need no reconciling.

It pairs with the sibling SSP Machine-Readable Authoring/Maintenance and is not worth attempting alone, since a machine-readable matrix generated from a hand-edited plan reintroduces the divergence it was built to remove.

It is Level 3 for the reason that activity records, namely that an authorization is granted against content rather than format. The return is largest for a program carrying a large tailored set or several systems sharing common controls, where the manual alternative is a spreadsheet nobody can diff.

### GV-5.10: Ongoing Authorization

**Description:** An authorization granted on a Tuesday describes a system that changes on Wednesday. Feed the program's continuous monitoring output into a maintained view of authorization posture, agree in advance which changes and findings are significant enough to require the authorizing official to act rather than merely be informed, and report status to the AO on a committed cadence. Update the authorization on that basis, so the decision reflects the system as it now runs rather than the package submitted once.

**NIST Control Mapping:**

- **CA-6 (partial):** claimed partial for the element requiring authorizations to be updated at an organization-defined frequency, which is the whole of what ongoing authorization means in the control's terms. The other four elements belong to the sibling Authorization to Operate (ATO) Process, and the two claims are partial, disjoint by lifecycle stage, and tracked together.
- **Declined:** CA-6(1) is declined at the sibling ATO Process on grounds that apply equally here, and CA-6(2) is held by the sibling Inherited Control Validation. CA-7 was examined at length and is deliberately not claimed. This is the hardest judgment in the capability, so the three considerations that decide it are recorded in full. First, the control's strategy, metrics, and monitoring-frequency elements are reserved by name for the Compliance domain's Continuous Monitoring Plan (ConMon), a reservation the sibling capability's Security Governance and Steering Committee and the Recovery domain's Backup Health and Operations Monitoring have each recorded. Second, its ongoing-assessment and ongoing-monitoring elements are already held as disjoint subject-matter slices tracked jointly. AMP Compliance Verification holds them for the identity and account-management surface, Unified Vulnerability Dashboard for the application portfolio's vulnerability posture, Model Drift Detection and Alerting for the fielded model estate, and Backup Health and Operations Monitoring for the backup and recovery measures. STIG Risk Tracking, Architecture Risk Tracking, and Compliance Evidence Collection Automation hold CA-7(3), CA-7(4), and CA-7(6). Third, this outcome performs no monitoring of its own and consumes what those produce, which is why its first activity's heading names that consumption rather than asserting it. What it does with the result, deciding whether the authorization still holds and updating it when it does not, is CA-6's subject rather than CA-7's. Opening a sixth CA-7 slice at the authorization altitude would put an assessment in the mapping that this outcome does not run, while adding nothing the CA-6 claim does not already carry. A program whose ConMon is not yet built should read that as a dependency rather than as licence to claim the control here. PM-31 is likewise the Compliance domain's ConMon, whose reporting clause is discharged against that plan's own cadence, and CA-5 and PM-4 remain the Risk domain's Plan of Action and Milestones (POA&M)'s.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** all five are listed because the authorization covers the whole boundary, and a posture view narrower than the authorization cannot answer whether the authorization still holds.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed for the same reason, since a change or finding on any of them can reach a control the decision rested on.

**Security Impact:** Moderate, because a decision that has drifted from the running system is a real exposure, but continuous monitoring and Security Impact Analysis still bring significant changes and findings to the authorizing official's attention.

#### GV-5.10.1: Continuous Monitoring Data Feed into Authorization Posture

**Description:** Take the control status, assessment results, drift findings, and remediation state the Compliance domain's continuous monitoring program produces, and maintain them as a current view of whether each authorization condition and each control the decision rested on still holds.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Continuous

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity consumes continuous monitoring rather than performing it, which is the basis on which the outcome declines CA-7. Its dependency runs to the Compliance domain's Continuous Monitoring Plan (ConMon), Control Assessment Scheduling, and Automated Technical Control Compliance Monitoring rather than to any collection this capability stands up.

The translation is the work. A failed benchmark check is a compliance finding, and what has to be produced here is the judgment of whether it touches a control the authorization decision rested on, which most findings do not.

Build the view from the sources the program already has rather than waiting for all of them, since a posture view covering four control families honestly is worth more than one covering every family by assumption.

#### GV-5.10.2: Risk-Based Reauthorization Trigger Criteria

**Description:** Agree with the authorizing official in advance which system changes, categorization changes, findings, and elapsed intervals require reauthorization, which require notification only, and which require nothing, and publish the criteria where the people making changes will encounter them.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Annual)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** Criteria agreed with the AO in advance are what make ongoing authorization a process rather than a run of individual negotiations. The ones that pay are written against changes an engineer would recognize, such as a new interconnection, a categorization increase, a change of hosting environment, a control implementation replaced by a materially different one, or an authorization condition that lapsed. A program fielding AI models adds the changes that alter what a model's annex attests to, namely a new model version, including one a provider changes without any program release, a change to a deployed model's system prompt, guardrails, retrieval sources, or tool authorizations, a new use case, and an operational adversarial re-test that falls below its minimum threshold.

Publish them where the change arrives, in the Device and Infrastructure domain's Asset Lifecycle Change Control path and its Configuration Management Plan (CMP), because criteria held only inside the security organization get applied only when the security organization happens to hear about a change. The sibling Security Impact Analysis (SIA) is where they are applied, since every analyzed change is tested against them before it is implemented.

The same criteria drive the reissue of Authorization Package Compilation's Package Accuracy Attestation and the sibling Security Categorization's reassessment, so they are written once and referenced rather than restated in three places.

#### GV-5.10.3: Periodic Authorization Status Reporting

**Description:** Report authorization posture to the authorizing official on the committed cadence, covering the standing of each condition, the changes assessed against the trigger criteria since the last report, and any control whose status has moved in a way that bears on the decision.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the practical half of the outcome's CA-6 (partial) claim, since an authorization is updated at a frequency only where something reaches the AO on that frequency to update it against.

Report against the trigger criteria rather than as a general posture summary, which keeps the report short and makes an absence of escalations meaningful. An AO who receives a dashboard learns the program's state, while an AO who receives an exception report learns whether their own decision still holds.

It draws its content from the sibling posture view and from the Compliance domain's reporting rather than computing figures of its own, on the reasoning the sibling capability's Security Program Metrics/Posture Dashboard for Leadership Reporting records for aggregation. Cross-Cutting Discipline is None rather than Visualize because what is delivered is a reported determination rather than a view.

### GV-5.11: Security Impact Analysis (SIA)

**Description:** A change can be safe for the asset it touches and still move the authorization, since a new interconnection, a replaced control implementation, or a newly admitted information type can each leave every configuration baseline intact while invalidating what the AO approved. Bring every proposed change, from every change process in the framework, through one security impact analysis that determines its security and privacy impact on the authorized system and records that determination as a per-change SIA record. That analysis also decides whether the change is significant enough to require the AO's action before it is implemented, and verifies afterward that the controls it touched still work. The asset-level analyses performed inside individual change processes, the Device and Infrastructure domain's Change Risk Assessment and the Artificial Intelligence domain's System Prompt Governance among them, remain where they are as inputs, and this outcome is where their results are judged against the authorization.

**NIST Control Mapping:**

- **CM-4 (partial):** claimed as the system-level slice of the control, alongside the asset-level slices held by the Device and Infrastructure domain's Asset Lifecycle Change Control and the Artificial Intelligence domain's System Prompt Governance, and all three are tracked together. Those two analyze a change's impact on the asset class it touches, while this outcome analyzes its impact on the authorized system as a whole. That includes its boundary, interconnections, information types, categorization, and the control implementations the sibling Security Controls Traceability Matrix (SCTM) records, which is the dimension neither asset-scoped slice reaches and the one the reauthorization decision turns on. It also reaches the change classes that have no asset-level analysis of their own, such as network configuration, identity platform, and OT/ICS maintenance changes. Additionally, it covers the base control's privacy dimension, which routes a change touching personally identifiable information to the Compliance domain's Privacy Impact Assessments (PIA).
- **CM-4(2) (full):** carried by Post-Change Control Verification, which verifies after implementation that the controls the analysis identified as affected are implemented correctly, operating as intended, and producing the desired outcome, as the enhancement requires. Asset Lifecycle Change Control declines it because its post-change step checks conformance to a configuration baseline rather than control function, and no other outcome claims it.
- **Declined:** CM-4(1) stays with Asset Lifecycle Change Control's Pre-Implementation Change Testing and Validation, since the separate test environment is an asset-level mechanism this outcome draws on rather than operates. CM-3 and its enhancements stay with the change processes that review and approve changes and with the Configuration Control Board that oversees them, because this outcome informs an approval rather than granting it. CA-6 is held by the sibling Authorization to Operate (ATO) Process and Ongoing Authorization, because a significance determination tells the AO that a decision is needed while the decision itself remains the AO's.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Air-Gapped/Isolated:** a change anywhere inside the boundary can reach a control the authorization rests on, and an isolated enclave's changes are analyzed against the same criteria with the SIA record held locally.
- **Cyber-Physical System (OT/ICS):** included deliberately, since OT and legacy maintenance changes are the one change class no asset-level analysis in the framework reaches, and a control-system change is the most likely to carry a safety consequence the configuration baseline cannot express.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because a change to any of them can move a control, an interconnection, or an information type the authorization rests on, and the classes most often missed are the network and identity configurations no asset-level change analysis covers.

**Security Impact:** High, because it is the single gate that keeps individually approved changes from moving the system out of what the AO authorized.

#### GV-5.11.1: SIA Intake and Change Classification

**Description:** Route every proposed change from each change process in the framework, including asset, network, identity, application release, model and prompt, and OT/ICS maintenance changes, into a single SIA intake, and classify each by the components, interconnections, and controls it touches before any of them is approved.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the intake half of the outcome's CM-4 (partial) mapping. It does not replace the analyses change processes already perform. The Device and Infrastructure domain's Change Risk Assessment, System Prompt Governance's security review, the two Certification to Field capabilities' Deployment Risk Threshold Evaluation and Model Deployment Risk Threshold Evaluation, and Model Optimization Governance's material-change classification each analyze impact on what they govern and hand their result here. On the other hand, network configuration, identity platform, and OT/ICS maintenance changes have no such analysis of their own, so they are analyzed here directly.

Routine changes the Configuration Control Board has classified in advance as standard, such as a patch applied within an approved baseline, can be recorded against that standing classification rather than analyzed one by one. This keeps the intake from becoming the bottleneck that teaches engineers to route around it. A change class missing from the intake is the failure to design against, since a change that never reaches the analysis is approved with no one having asked what it does to the authorization.

#### GV-5.11.2: Security and Privacy Impact Determination and SIA Record

**Description:** Determine each change's security and privacy impact on the boundary, interconnections, information types, categorization, and control implementations the authorization rests on, and record the determination, its rationale, and the analyst in a per-change SIA record the SCA and AO can request.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the analytical core of the outcome's CM-4 (partial) mapping, and the question it asks differs from the asset-level one. It asks not what the change does to the resource, but whether it changes anything the authorization was granted against. A change touching personally identifiable information is routed to the Compliance domain's Privacy Impact Assessments (PIA) through that outcome's trigger criteria rather than assessed for privacy here.

The SIA record is the artifact assessors and AOs ask for by name under DoD RMF and JSIG alike. Therefore, it is kept per change, retained with the change record, and written so that someone who was not in the room can see what was considered and why the conclusion followed.

#### GV-5.11.3: Significance Determination and Authorization Routing

**Description:** Decide each analyzed change's significance against the sibling Ongoing Authorization's reauthorization trigger criteria, route every significant change to the SCA and AO before it is implemented, and flag the SSP, SCTM, CCSD, and authorization package updates each change requires.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity applies the criteria Ongoing Authorization's Risk-Based Reauthorization Trigger Criteria publishes rather than defining its own. It decides that the AO needs to act without acting for them, which is why the outcome declines CA-6. Changes judged not significant are recorded and reach the AO in the sibling Periodic Authorization Status Reporting, so the absence of an escalation is itself visible.

An emergency change implemented through the Device and Infrastructure domain's Emergency Change Process is analyzed retrospectively on the same terms, and one found significant after the fact is reported to the AO as such rather than quietly absorbed. The documentation updates flagged here are made by the outcomes that own those artifacts, which is how the SSP, the SCTM, and the CCSD stay current without being audited for currency.

#### GV-5.11.4: Post-Change Control Verification

**Description:** After a change is implemented, verify that the controls its SIA record identified as affected are implemented correctly, operating as intended, and still meeting their security and privacy requirements, and record the result against that SIA record.

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CM-4(2) (full) mapping. It is distinct from the Device and Infrastructure domain's Post-Change Configuration Validation, which confirms that an asset still matches its secure baseline. A firewall rule change can leave the device perfectly on baseline while opening a path the boundary protection control was meant to close, and only checking the control itself finds that.

Where the affected control is already covered by the Compliance domain's Automated Technical Control Compliance Monitoring, the verification can draw on that result rather than repeating it. The verification scope is set by the SIA record rather than by the whole control set, which keeps it proportionate to the change.

### GV-5.12: Inherited Control Validation

**Description:** A control inherited from a provider is only as authorized as the provider's own authorization, and an SCTM row marked inherited is an assertion until someone has checked what stands behind it. Before the program inherits any control from a cloud service provider, an enterprise common control provider, or a cyber defense service provider, verify that the provider's offering holds a current authorization at the impact level the program requires. Bring the provider's customer responsibility matrix into the SCTM so every affected control is recorded as inherited, shared, or program-owned, and keep watching that authorization for as long as the inheritance stands. Where the system answers to more than one authorizing authority, as a system holding both sensitive compartmented information and special access program data does, record how each authority accepts the other's decisions so the inheritance and the authorization rest on terms both have agreed.

**NIST Control Mapping:**

- **SA-9 (partial):** covers requiring external service providers to meet the program's security requirements, defining oversight and the division of responsibilities, and monitoring the providers' control compliance, applied to the providers whose controls the program's own authorization leans on. It is a further slice alongside those held elsewhere in the framework for identity, external runtime service, model API, and contractual relationships, and all are tracked together.
- **CA-6(2) (partial):** covers a joint authorization involving authorizing officials from more than one organization, claimed for the systems that answer to more than one authority, as a system holding sensitive compartmented information and special access program data does. It is partial because the authorization acts remain the authorities' own, and this outcome records the reciprocity and joint-authorization terms they agree.
- **Declined:** CA-2(3) is held in full by the Compliance domain's Control Assessment Scheduling, which decides whether an external organization's assessment results substitute for the program's own. This outcome verifies a provider's authorization and responsibility split rather than adopting its assessment results. The AO's acceptance of inherited common controls is an element of CA-6 held by the sibling Authorization to Operate (ATO) Process, and this outcome supplies what that acceptance rests on.

**Deployment Type:**

- **Cloud, On-Premises, Hybrid, Cyber-Physical System (OT/ICS), Air-Gapped/Isolated:** inheritance from a cloud provider applies to the cloud and hybrid estate, but enterprise common controls and the cyber defense provider's services reach every environment, including an isolated enclave and a control-system segment.

**Affected Components:**

- **Compute, Storage/Database, Network Infrastructure, Identity Platform, Device/Workstation, Application/API, AI/ML System, OT/ICS Device:** every component class is listed because an inherited control can sit beneath any of them, and the inheritance most often left unverified is the cloud provider's physical and infrastructure layer beneath the program's compute and storage.

**Security Impact:** High, since an inheritance nobody verified is a control nobody implements. The program assumes the provider covers it, the provider's responsibility matrix says otherwise, and the gap surfaces at assessment.

#### GV-5.12.1: Provider Authorization Verification

**Description:** Before inheriting any control, verify that the provider's offering holds a current authorization at the impact level the program requires, covering the specific services the program uses rather than the provider as a whole, and record the authorization, its level, and its expiry.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's SA-9 (partial) mapping. Authorizations attach to service offerings and impact levels rather than to providers, so a provider authorized at IL5 for its compute service may have no authorization for the analytics service an engineer added later. Thus, the verification is done per service. For DoD cloud services this is the DoD provisional authorization at the required impact level, while other frameworks name their own equivalents.

#### GV-5.12.2: Customer Responsibility Matrix Integration into the SCTM

**Description:** Bring each provider's customer responsibility matrix into the SCTM, recording every affected control as inherited, shared, or program-owned, and assign each shared and program-owned responsibility to the outcome that implements it.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Moderate; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's SA-9 (partial) mapping. Shared controls are where inheritance fails, since the provider implements part and the program the rest, and each side tends to read the matrix as placing the hard part on the other. Assigning every shared responsibility to a named SABER outcome turns the matrix from a reference document into work the program has actually planned.

#### GV-5.12.3: Provider Authorization Status Monitoring

**Description:** Monitor each provider's authorization status, responsibility matrix revisions, and significant changes for as long as the program inherits from it, and route any change that affects an inherited control to the Security Impact Analysis (SIA).

**Control Type:** Process

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 1 (Mandatory, required for ATO)

**ConMon Activity:** Periodic (Quarterly)

**Level of Effort:** Low

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity contributes to the outcome's SA-9 (partial) mapping for the monitoring element. A provider's authorization can lapse, be reduced in scope, or carry new conditions without anything changing inside the program. The program's own authorization silently inherits whatever happened, which is why the change goes through the same significance determination an internal change would.

#### GV-5.12.4: Reciprocity and Joint Authorization Terms

**Description:** Where the program accepts another authority's authorization or the system answers to more than one authority, record the terms on which each authority accepts the other's decisions, which overlays and conditions each imposes, and how a change approved by one reaches the other.

**Control Type:** Documentation

**Cross-Cutting Discipline:** None

**Maturity Model:** Level 2 (Recommended, strengthens ATO posture)

**ConMon Activity:** Periodic (Event-Driven)

**Level of Effort:** Moderate

**Cost:** One-Time: Low; Recurring: Low

**Time Estimation:** Short-term (1–3 months)

**Supplemental Guidance:** This activity carries the outcome's CA-6(2) (partial) mapping. It is Level 2 because most programs answer to one authority, but for a system holding both sensitive compartmented information and special access program data it is mandatory, since each authority can otherwise approve a change the other never saw. Recording the terms once, before the first change tests them, is what keeps reciprocity from being renegotiated with every package.

